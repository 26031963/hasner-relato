# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 12:05** · publicado em **17/12/2026 12:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 12:05 · sessao 600e5cb5d629 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | sondas 4 | proximo: medir na sombra antes de abrir vaga | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94

A cópia está no diretório do hash informado. A identidade do commit, a execução das sondas na sombra e a existência de dinheiro errado já exportado ficam [nao verificado]. A entrada pede colaboradores e dias afetados. Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. O BACKLOG já registra o mapa de furos como obra, com `~750` consultas adicionais ainda por medir. `CLAUDE.md:233–238` · `app/docs/BACKLOG.md:1186`

### 1. BACKFILL-ATO-DO-DIA-REABRIR

**Confirmado.** `ato_do_dia` lê a tarefa no `agora` da rodada, mas chama a porta de reabertura só com `hoje`. Põe toda resposta diferente de `None` em `reabrir_credor`, inclusive recusa, e monta esse plano sem consultar a oferta de Responder da mesma pergunta. O executor também omite `agora`. A porta usa esse argumento na leitura composta e no juízo de vitalidade. As 911 ofertas de Responder e as 716 recusas registradas no BACKLOG ainda não dão o total de pessoas nem de dias-pessoa [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–117,213–226` · `app/chamados/services/disputa_emissao.py:1961–1988,2021–2023` · `app/chamados/services/tarefa_do_dia.py:808–835` · `app/docs/BACKLOG.md:786`

**Em voo.** O x_2 lista o comando em **API-RETIDOS-ROTULO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. Também lista a tarefa na primeira e a porta de reabertura em **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** e **DESLIGADO-PORTA-DO-CHAMADO**. O BACKLOG registra API-RETIDOS-ROTULO como fechada, com a parte do backfill sem pouso. A reserva efetiva desse arquivo pela API fica [nao verificado]. `x_2_em_voo.md:17–19,46–60,101–109` · `app/docs/BACKLOG.md:809`

**Universo da sonda.** Alvos do plano de `--aplicar` na competência corrente de cada empresa visível, usando a guarda, o censo e o complemento do comando. Conta dias-pessoa com pelo menos uma pergunta que seria reaberta e que tem Responder no app, recusas do plano e divergências ao passar o instante da rodada. `bloqueados_no_plano` conta dias barrados antes do executor. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,241–285,386–399,407–448` · `app/chamados/services/tarefa_do_dia.py:672–684,814–815`

BACKFILL-ATO-DO-DIA-REABRIR
```python
import logging
import signal
from collections import Counter, defaultdict
from datetime import date
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from chamados.management.commands import backfill_fio_morto_e4b as B
from chamados.services import disputa_emissao as D, tarefa_do_dia as T
from chamados.services.vigia_fio import PAPEL_LISTA_SEM_RESPOSTA
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from ponto.janelas import janela_atual
from ponto.services.fechamento import empresas_com_competencia_guardada

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
pares = defaultdict(set)

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def medir_dia(colab, dia, papel, agora, hoje):
    julgar_porta = T._portas_da_tarefa
    reabrir = D.reabrir_credor_de_pergunta_viva
    tarefas, respostas = {}, {}

    def ler_porta(saida, alimentacao, *args, **kw):
        julgar_porta(saida, alimentacao, *args, **kw)
        tarefas[saida["colaborador_id"], saida["dia_do_turno"]] = (
            saida, kw["pendentes_app"]
        )

    def ler_reabertura(pergunta, **kw):
        resposta = reabrir(pergunta, **kw)
        respostas[pergunta.pk] = resposta, reabrir(pergunta, **dict(kw, agora=agora))
        return resposta

    with patch.object(T, "_portas_da_tarefa", ler_porta), \
         patch.object(D, "reabrir_credor_de_pergunta_viva", ler_reabertura):
        _, pids, _ = B.ato_do_dia(colab, dia, agora, hoje=hoje, pela_guarda=True)

    tarefa, pendentes = tarefas[colab.pk, dia]
    porta = T.porta_da_tarefa(tarefa) or {}
    planejadas = set(pids.get("reabrir_credor", ()))
    com_responder = {
        i["pergunta_id"] for i in tarefa["instancias"]
        if i["pergunta_id"] in pendentes
        and any(a["acao"] == T.RESPONDER and a["de"] == T.COLABORADOR for a in i["acoes"])
    } if porta.get("rota") == "porta_app" else set()
    bloqueado = bool(pids.get("limbo") or pids.get("bang")
                     or papel == PAPEL_LISTA_SEM_RESPOSTA)
    recusas = sum((respostas[p][0] or "").startswith("recusa:") for p in planejadas)
    reabriria = any(respostas[p][0] == "reabriria" for p in planejadas & com_responder)
    return recusas, {
        "medidos": True,
        "tarefa_nao_sei": tarefa["nao_sei"],
        "bloqueados_no_plano": bloqueado,
        "recusa_no_plano": recusas > 0,
        "reabriria_com_responder": reabriria and not bloqueado,
        "diverge_com_agora": any(a != b for a, b in respostas.values()),
    }

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    agora = timezone.localtime()
    hoje = agora.date()
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '30s'")
        with connection.execute_wrapper(contar):
            for empresa in empresas_visiveis():
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        _, fim = janela_atual(hoje, empresa)
                        comp = (fim.month, fim.year)
                        if empresas_com_competencia_guardada(*comp, empresa_id=empresa.pk):
                            n["empresas_guardadas"] += 1
                            continue
                        rel, linhas = B._alcance([empresa.pk], hoje, agora, competencia=comp)
                        no_censo = {tuple(x[1:3]) for x in rel["alcance_dias"]}
                        complemento = B._complemento_classe_e([empresa.pk], hoje, competencia=comp)
                        linhas += [x for x in complemento if tuple(x[1:3]) not in no_censo]
                        alvos = {(x[1], date.fromisoformat(x[2])): x[7] for x in linhas}
                        colabs = Colaborador.objects.in_bulk({cid for cid, _ in alvos})
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_universo"] += 1
                    continue
                for (cid, dia), papel in sorted(alvos.items()):
                    pares["universo"].add((cid, dia))
                    falhas = n["erros_sql"]
                    try:
                        with transaction.atomic():
                            recusas, resultado = medir_dia(colabs[cid], dia, papel, agora, hoje)
                            if n["erros_sql"] != falhas:
                                raise RuntimeError()
                    except Exception:
                        n["erros_caso"] += 1
                        continue
                    n["perguntas_recusadas"] += recusas
                    for chave, vale in resultado.items():
                        if vale:
                            pares[chave].add((cid, dia))
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, anterior)
    logging.disable(nivel)

for chave in ("universo", "medidos", "tarefa_nao_sei", "bloqueados_no_plano",
              "recusa_no_plano", "reabriria_com_responder", "diverge_com_agora"):
    n[chave + "_colaboradores"] = len({cid for cid, _ in pares[chave]})
    n[chave + "_dias"] = len(pares[chave])
print(dict(n))
```

### 2. ANEXO-ORFAO-REABRIR-SOB-ATOMIC / LOTE7-ATOMIC-ENGOLIR-SEM-SAVEPOINT

**Confirmado o defeito transacional.** A reabertura salva dentro de `_ato_com_anexo`, a decisão roda sob `atomic` e a rejeição de ausências de férias também salva dentro de `atomic`. Os três caminhos chegam ao `post_save` que chama `_julgar_dias` sem `usando_savepoint`. Assim, uma falha SQL antes do isolamento interno do cartório pode abortar a transação do ato e ser capturada por `engolir`. O nome “anexo órfão” exige prova adicional. `_ato_com_anexo` já tenta apagar o arquivo recém-gravado se uma exceção escapar, e a existência de órfão real fica [nao verificado]. `app/ponto/services/ausencia.py:301–317,1132,1194–1198,1266,1484–1512,1669–1683` · `app/ponto/signals.py:97–114,179–183` · `app/ponto/services/cartorio.py:2397–2416` · `app/core/observ.py:86–91`

**Em voo.** O receiver em `app/ponto/signals.py` está livre na lista fornecida. As portas chamadoras em `app/ponto/services/ausencia.py` cruzam **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, que também lista o cartório. `x_2_em_voo.md:1–250`, especialmente `x_2_em_voo.md:20–25,149–153`

**Menor prova.** Leitura de linhas atuais não recupera o erro SQL de um ato desfeito. Em teste descartável com PostgreSQL, injetar um `SELECT 1/0` antes do primeiro isolamento do julgamento, fazer um ato por cada uma das três portas reais e conferir o estado persistido após sair do `atomic`. Na reabertura, usar um anexo novo e conferir também o storage. A incidência histórica exigiria o registro da falha correlacionado ao ato e aos respectivos dias-pessoa [nao verificado]. `app/ponto/signals.py:102–114,151–164,179–183` · `app/ponto/services/ausencia.py:286–317,1484–1512` · `app/core/observ.py:73–91`

### 3. LOTE7-RELOGIO-LINHA-SEM-FIM

**Confirmado o custo.** `_acordar_projecao` lê o relógio e pergunta pelo último fechamento derivado quando encontra insumo alterado com `data_fim=None`. Só depois chama `dias_da_ausencia`, que devolve um único dia para tipos sem alcance em aberto. O conjunto de dias sai certo nesse caso. `app/ponto/services/ausencia.py:180–189,215–233` · `app/ponto/turnos.py:2922–2935`

**Em voo.** `ausencia.py` cruza **AVISO-ABONO-EM-DIA-TRABALHADO** e **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. O juiz de alcance em `turnos.py` cruza **ACORDA-NA-PORTA-USO**. `x_2_em_voo.md:4–5,20–25,149–153`

**Universo da sonda.** Ausências sem fim explícito iniciadas nos últimos 45 dias, incluindo hoje, em empresas visíveis. A sonda usa o insumo real da folha, testa o alcance pelo juiz real e simula a retirada de uma linha por vez. Executa `_acordar_projecao` e o teto real. Intercepta só a escrita final, registrando o intervalo que receberia a invalidação. As consultas do teto são as dispensáveis nessa simulação de uma linha, e a frequência de atos reais fica [nao verificado]. `app/ponto/services/ausencia.py:164–189,215–233,1283–1286,1693–1695`

LOTE7-RELOGIO-LINHA-SEM-FIM
```python
import logging
import signal
from collections import Counter
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.queries import empresas_visiveis
from ponto.models import Ausencia
from ponto.services import ausencia as A, fechamento as F
from ponto.turnos import dias_da_ausencia

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, consultas_teto=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
medidos, afetados = set(), set()
teto_real = A._teto_da_linha_aberta
em_teto = False

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    n["consultas_teto"] += int(em_teto)
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def teto(*args, **kw):
    global em_teto
    em_teto = True
    try:
        return teto_real(*args, **kw)
    finally:
        em_teto = False

def medir(a):
    insumo = A._insumo_da_folha([a.pk])
    if a.pk not in insumo:
        return False, False
    tipo, dia, fim, *_ = insumo[a.pk]
    if dias_da_ausencia(tipo, dia, fim, dia, dia + timedelta(days=1)) != [dia]:
        return True, False
    trechos = []

    def observar(_colab, inicio, *, ate, motivo):
        trechos.append((inicio, ate))
        return 0

    antes = n["consultas_teto"]
    with patch.object(A, "_teto_da_linha_aberta", teto), \
         patch.object(F, "invalidar_fechamento", observar):
        A._acordar_projecao(a.colaborador, insumo, {}, motivo="sonda")
    if trechos != [(dia, dia)]:
        raise RuntimeError()
    return True, n["consultas_teto"] > antes

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    hoje = timezone.localdate()
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '20s'")
        with connection.execute_wrapper(contar):
            qs = Ausencia.objects.filter(
                colaborador__empresa__in=empresas_visiveis(), data_fim__isnull=True,
                data__range=(hoje - timedelta(days=44), hoje),
            ).select_related("colaborador__empresa").order_by("pk")
            for a in qs.iterator(chunk_size=200):
                n["linhas_visitadas"] += 1
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        entra_na_folha, custo = medir(a)
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_caso"] += 1
                    continue
                par = (a.colaborador_id, a.data)
                if entra_na_folha:
                    medidos.add(par)
                if custo:
                    afetados.add(par)
                    n["linhas_afetadas"] += 1
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, anterior)
    logging.disable(nivel)

n.update(colaboradores_medidos=len({c for c, _ in medidos}), dias_medidos=len(medidos),
         colaboradores_afetados=len({c for c, _ in afetados}), dias_afetados=len(afetados))
print(dict(n))
```

### 4. VETO-IMPRESSAO-NUNCA-BATEU

**Confirmada a omissão no hash.** No ramo sem adesão, a impressão é montada sem veto e a igualdade com a impressão gravada bloqueia a lavra. O ramo normal passa o motivo do veto. Uma mudança só nesse insumo passa despercebida pela guarda do primeiro ramo. Mudança efetiva de veredito, cobrança ou valor exportado fica [nao verificado]. `app/ponto/services/cartorio.py:500–518,1417–1429,1474–1488,1498–1521,1549–1557,1631–1637`

**Em voo.** `cartorio.py` cruza **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**. A régua consultada pelo juiz de veto está em **DESLIGADO-PORTA-DO-CHAMADO**. `x_2_em_voo.md:46–78,149–153` · `app/ponto/services/furos_vetados.py:30–47`

**Universo da sonda.** Células dos 30 dias anteriores a hoje, em empresas visíveis, com carimbo e veredito gravado `nunca_bateu`, na competência que o juiz de entrega declara não entregue. Mede a exposição atual: a rodada comum pula, o controle forçado entra no ramo e acrescentar o veto atual aos mesmos argumentos muda o hash real. A menor prova histórica é um par de fotos do mesmo dia com mudança isolada de veto e os demais insumos preservados. Se a questão for o efeito no veredito, comparar também duas lavras reais em teste descartável, com competência aberta. `app/chamados/services/vigia_fio.py:839–860` · `app/ponto/services/cartorio.py:1474–1495,1513–1521,2397–2403,2488–2501`

VETO-IMPRESSAO-NUNCA-BATEU
```python
import logging
import signal
from collections import Counter
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.queries import empresas_visiveis
from escala.models import CelulaDia
from ponto.services import cartorio as C
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor

class Prazo(BaseException):
    pass

def expirar(*_):
    raise Prazo()

n = Counter(consultas=0, erros_sql=0, erros_caso=0, erros_universo=0, prazo=0)
medidos, expostos = set(), set()
imprimir = C.impressao_insumos
entregues = {}

def contar(execute, sql, params, many, context):
    if sql.lstrip().upper().startswith(("SAVEPOINT ", "RELEASE ", "ROLLBACK TO ")):
        return execute(sql, params, many, context)
    n["consultas"] += 1
    try:
        return execute(sql, params, many, context)
    except Exception:
        n["erros_sql"] += 1
        raise

def medir(cel, agora):
    colab, dia = cel.colaborador, cel.data
    if competencia_do_dia_entregue(dia, colab.empresa, memo=entregues) is not False:
        return False, False
    chamadas = []

    def observar(*args, **kw):
        imp = imprimir(*args, **kw)
        chamadas.append((args, kw, imp))
        return imp

    with patch.object(C, "impressao_insumos", observar):
        normal = C.julgar_celula(colab, dia, agora=agora, apply_=False)
    if normal is None:
        raise RuntimeError()
    if not normal["pulados"] or normal["nunca_bateu"]:
        return True, False
    motivo = motivo_do_veto(colab, vinculo_do_emissor(colab, dia), dia)
    if not motivo:
        return True, False
    controle = C.julgar_celula(colab, dia, agora=agora, apply_=False, forcar=True)
    if controle is None:
        raise RuntimeError()
    if not controle["nunca_bateu"]:
        return True, False
    (args, kw, imp), = chamadas
    return True, imprimir(*args, **dict(kw, veto=motivo)) != imp

anterior = signal.signal(signal.SIGALRM, expirar)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 1100)
try:
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    with transaction.atomic(durable=True), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
        cursor.execute("SET LOCAL statement_timeout = '20s'")
        with connection.execute_wrapper(contar):
            qs = CelulaDia.objects.filter(
                colaborador__empresa__in=empresas_visiveis(),
                data__gte=hoje - timedelta(days=30), data__lt=hoje,
                julgada_em__isnull=False, veredito="nunca_bateu",
            ).select_related("colaborador__empresa").order_by("pk")
            for cel in qs.iterator(chunk_size=200):
                n["dias_visitados"] += 1
                falhas = n["erros_sql"]
                try:
                    with transaction.atomic():
                        medido, exposto = medir(cel, agora)
                        if n["erros_sql"] != falhas:
                            raise RuntimeError()
                except Exception:
                    n["erros_caso"] += 1
                    continue
                par = (cel.colaborador_id, cel.data)
                if medido:
                    medidos.add(par)
                if exposto:
                    expostos.add(par)
except Prazo:
    n["prazo"] = 1
except Exception:
    n["erros_universo"] += 1
finally:
    

[truncado em 20000 de 27434 caracteres]

## 17/12 12:03 · sessao d7d76912e3e4 · REGUA-DO-PERIODO · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: abrir os REDs do Esmeril e preparar o pouso próprio do vigia | onde: app/docs/BACKLOG.md:1809

## 1. Mapa

- **Esmeril. Defeito confirmado.** `assinaturas_do_colab` resolve o vínculo em `fim`, fabrica o motor CCT na data `ini` com o tipo desse vínculo e entrega o mesmo vínculo à janela inteira. A1 sinaliza atraso ou saída antecipada acima de 180 minutos em pelo menos três datas distintas. A6 pega o maior grupo de períodos com HE de pelo menos 10 minutos, agrupados por `round(minutos_extra / 10)`, e exige três ocorrências. A6 pode repetir uma data. Ambos usam a data civil local da entrada para listar a ocorrência. Uma exceção do motor deixa A1 e A6 ausentes do retrato. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/services/esmeril_espelho.py:172`, `app/ponto/services/esmeril_espelho.py:178`.
- **Quem lê A1 e A6.** O copiloto com pessoa calcula na hora. Para a frota, lê o agregado da lavra. O cron diário das 08:52, depois do cartório, roda `esmeril_espelho --apply` e grava os sinais no `MetricaSnapshot`, com cópia JSON para inspeção. A tela e o PDF **Cadastro x Realidade** leem a lavra, apresentam as assinaturas e suas contagens. A prévia de validação do DP mostra os códigos no bloco **sem marco**, quando há vínculo e a linha chega a esse ramo. O placar de operação lê o agregado pelo comando do Esmeril. `mensageria/nucleo/ferramentas.py:1043`, `app/api/views_mensageria.py:1808`, `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:323`, `app/ponto/services/esmeril_espelho.py:344`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1141`, `app/chamados/views_cobrar.py:386`, `app/chamados/services/validacao.py:1356`, `bin/placar_code.sh:381`.
- **Efeitos do Esmeril.** A1 e A6 são sinais de `juiz`, guardados na foto. As duas rotas de pauta da supervisão selecionam assinaturas de cadastro. O cron das 09:05 está em DRY. No caminho de dinheiro da folga trabalhada, `so_escala=True` retorna A2/A8 antes do motor de A1/A6. Há um efeito indireto de tela: qualquer assinatura pode colocar a pessoa na foto e disparar o cálculo de uma proposta de escala. Aplicar a proposta exige um POST de gestor pela porta do vínculo. `app/ponto/services/esmeril_espelho.py:14`, `app/ponto/services/esmeril_espelho.py:107`, `app/ponto/services/esmeril_espelho.py:241`, `app/ponto/services/esmeril_espelho.py:383`, `app/ponto/services/pautas_do_esmeril.py:14`, `app/config/crons.py:695`, `app/escala/services/escala_certa.py:27`, `app/escala/views.py:495`, `app/escala/regua_defesa.py:283`.
- **Vigia. Defeito confirmado nos dois lados da comparação.** Resolve o vínculo em `hoje`, usa `get_motor` com o tipo dele para toda a janela e reaproveita esse motor para parametrizar `turnos_via_autoridade`. Compara a soma dos minutos trabalhados em `periodos` e `periodos_ft` com a união da cobertura dos turnos fechados, descontados os intervalos reconhecidos. O cron de domingo às 08:35, após `reconciliar_vinculo`, encaminha o total e os 15 piores para `vigia_motor.log`. Acima do teto, o comando escreve o alerta e sai com **RC 2**, apesar da docstring antiga dizer 1. O placar lê o RC do envelope e marca `ALARME`. Esse RC não abre pauta de cron quebrado. O corpo do vigia só emite saída e código de retorno. Leitor do **total numérico** em tela, copiloto, lista DP ou no “cron de alertas” citado pela docstring [nao verificado]. `app/ponto/management/commands/vigiar_motor_autoridade.py:1`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `app/ponto/management/commands/vigiar_motor_autoridade.py:75`, `app/ponto/management/commands/vigiar_motor_autoridade.py:98`, `app/config/crons.py:643`, `bin/cron_run.sh:11`, `bin/cron_run.sh:27`, `app/core/management/commands/pipeline_placar.py:78`, `app/core/management/commands/pipeline_placar.py:132`.

## 2. A porta existente

**`apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas, montar_motor, *, competencia=None, celulas_da_geometria=None, batidas_da_geometria=None, carregar_bordas_da_geometria=False)`**. É a extração do escritor que os dois leitores podem consumir em memória. A porta resolve os dias por vínculo, chama `montar_motor(esc, fatia_ini, fatia_fim)` e compõe o resultado. Entrega `dias_cobertos`, `regua_por_dia`, `regua_por_fatia`, `dia_da_jornada` no resultado e contexto por período FT. O `motor` devolvido é o da última fatia executada. `app/ponto/services/fechamento.py:85`, `app/ponto/services/fechamento.py:167`, `app/ponto/services/fechamento.py:201`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:440`.

- **Alimentação e custo.** Batidas, células e vínculos chegam carregados. A carga ordinária custa uma consulta de batidas, uma de células e uma de vínculos, com uma segunda se faltar geradora pedida em `mais=`. O mapa de células evita a consulta por dia dentro da fatia. Com `carregar_bordas_da_geometria=True`, a porta pode consultar as duas pontas externas sob demanda e memoriza o dono encontrado. Feriados, ausências e memos pertencem à montagem do chamador. `dias_falta` é **saída somada** e `datas_falta` é **saída concatenada**. Faltas por dia previsto exigem alimentar previsto e justificativas. O total de SQL e a duração dos dois leitores após a troca [nao verificado]. `app/ponto/turnos.py:3014`, `app/escala/alimentacao.py:54`, `app/escala/alimentacao.py:150`, `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:335`, `app/ponto/motor_calculo_v2.py:2886`.
- **Montagem pronta para espelho.** `autoridade_do_periodo(colaborador, ini, fim, *, competencia=None)` já chama a porta e carrega feriados pelo vínculo de cada dia, inclusive no dia de margem de cada lado, folgas, previstos, justificativas, ausências que suprimem previsto e abonos de dia inteiro. Alimenta `_previsto_min` e `_intervalo_desc_min` para a janela toda, com uma consulta de folgas e uma carga adicional de todos os vínculos por pessoa, fora do laço. Feriados e ausências têm cargas próprias, e `get_motor_cct` consulta o switch a cada montagem. O ramo do espelho sem nenhuma vigência também tem comportamento próprio. `app/ponto/services/espelho.py:1021`, `app/ponto/services/espelho.py:1070`, `app/ponto/services/espelho.py:1115`, `app/ponto/services/espelho.py:1140`, `app/ponto/services/espelho.py:1179`, `app/ponto/services/espelho.py:1212`, `app/ponto/services/efeito_ausencia.py:28`, `app/escala/alimentacao.py:83`, `app/core/regua_cct.py:442`.
- **Encaixe proposto.** Os dois chamam `apurar_por_fatia` com a alimentação do próprio leitor. No Esmeril, a data da CCT passa a ser `fatia_ini`, com o vínculo da fatia e a cobertura de ausência inteira já usada pelo sinal. No vigia, fica `get_motor`, e a comparação usa os mesmos vínculos e a mesma geometria de cada lado, com consolidação por colaborador. Passar o motor final devolvido pela porta à janela inteira repetiria o defeito no lado da autoridade do vigia. `app/ponto/services/esmeril_espelho.py:167`, `app/ponto/services/espelho.py:1150`, `app/ponto/services/fechamento.py:201`, `app/ponto/services/fechamento.py:208`, `app/ponto/management/commands/vigiar_motor_autoridade.py:57`, `app/ponto/motor_calculo_v2.py:501`, `app/docs/BACKLOG.md:1809`.

## 3. Censo fechado das chamadas na cópia

| Classe | Resultado do censo |
|---|---|
| Escritor | `recalcular_fechamento_mes` chama a porta por vigência, com vínculo por fatia. O segundo `calcular_mes` do escritor é o ramo O85 sem vínculo, cuja soma fica restrita aos dias órfãos. `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1039`. |
| Leitor de rotina | Os dois alvos são os chamadores que passam um vínculo para uma janela que pode ter mais de um. O espelho já fatia quando há vigência e só chama direto no ramo sem vigência. O PDF lê o espelho. O `folha/export.py` ainda escolhe um ciclo pelo fim da competência para eventos do TXT e está fora do recorte. Esse sítio lê o ciclo diretamente, sem chamada a `calcular_mes`. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/management/commands/vigiar_motor_autoridade.py:51`, `app/ponto/services/espelho.py:1212`, `app/relatorios/pdf_espelho.py:240`, `app/folha/export.py:341`, `app/folha/export.py:388`. |
| Comando de obra | `diff_espelho_alimentacao` tem braços A/B com um vínculo, como controle do DIFF. Seu braço C amplia a lista usada na alimentação, mas `_motor` ainda faz uma chamada única com `esc`/`te`. `diff_extrato_parcial` reproduz o lado histórico, com a escala ativa, para comparar com `DiaPago`. São comandos por ato. `diff_reclassificar_partido`, `plano_b_no_dinheiro`, `folga_que_sumiu` e `desvio_o68b` instrumentam as chamadas do escritor. `app/ponto/management/commands/diff_espelho_alimentacao.py:41`, `app/ponto/management/commands/diff_espelho_alimentacao.py:107`, `app/relatorios/management/commands/diff_extrato_parcial.py:68`, `app/config/crons.py:1009`, `app/config/crons.py:1110`, `app/ponto/management/commands/diff_reclassificar_partido.py:139`, `app/ponto/management/commands/plano_b_no_dinheiro.py:80`, `app/ponto/management/commands/folga_que_sumiu.py:55`, `app/ponto/management/commands/desvio_o68b.py:79`. |
| Teste | Há chamadas diretas com vínculo único em fixtures de motor, como a de virada e a de intermitente. O selo atual do Esmeril tem assertivas para A4/A8, e a bateria de herança já tem casos por fatia e de vínculo único. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:213`, `app/ponto/tests/test_intermitente.py:44`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/tests/test_ramo2_heranca_vao.py:326`. |

## 4. Contrato de entrada

| | Esmeril | Vigia |
|---|---|---|
| Fonte, janela e unidade | Células e turnos do colaborador. Para A1/A6, batidas apuráveis com um dia de margem de cada lado e motor CCT. Janela da competência mais antiga ainda aberta com lastro de célula até ontem. Saída por **colaborador × assinatura**, em ocorrências e datas. `app/ponto/services/esmeril_espelho.py:38`, `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/services/esmeril_espelho.py:101`, `app/ponto/services/esmeril_espelho.py:165`. | Batidas apuráveis de `hoje - --dias` até hoje, datas inclusivas. O padrão `31` alcança 32 datas civis. Motor de classe escolhida pelo vínculo, sem injeção CCT. Unidade do DIF é **minuto líquido por colaborador**, com classificação por classe do motor e um colaborador por entrada do total. `app/ponto/management/commands/vigiar_motor_autoridade.py:25`, `app/ponto/management/commands/vigiar_motor_autoridade.py:40`, `app/ponto/management/commands/vigiar_motor_autoridade.py:90`. |
| Universo e exclusões atuais | Na frota, ativos em empresa ativa e em rollout, com login no formato exigido e vigência hoje, excluídos os isentos. A consulta individual passa direto ao serviço e não reaplica esse filtro de frota. A1/A6 exigem célula na janela e vínculo com tipo no fim. Não há filtro de intermitente. Um buraco interno não tem guarda de vínculo por dia no cálculo antigo. Quem já está desligado fica fora da varredura de frota. `app/colaboradores/queries.py:24`, `app/colaboradores/queries.py:50`, `app/ponto/services/esmeril_espelho.py:101`, `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/services/esmeril_espelho.py:231`, `app/api/views_mensageria.py:1815`. | `situacao='ativo'` e `isento_ponto=False`, sem o filtro de rollout do Esmeril. Pula se no fim falta vínculo ou tipo, se o `tipo_ciclo` final é intermitente ou se faltam batidas. Quem já está desligado fica fora, mesmo se trabalhou no começo da janela. Buracos internos e intermitência histórica ficam sujeitos à escala final no cálculo atual. `app/ponto/management/commands/vigiar_motor_autoridade.py:40`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `app/ponto/management/commands/vigiar_motor_autoridade.py:58`. |
| Escala da sonda | **538 medidos**, **122 colaboradores / 4.581 dias** com outro vínculo, **84 / 3.278** com outro tipo. `x_medida.txt:3`. | **497 medidos**, **41 colaboradores / 610 dias** com outro vínculo, **26 / 385** com outro tipo. `x_medida.txt:3`. |

A fonte de batidas apuráveis exclui as retratadas e inclui as pendentes de DP. A sonda conta exposição à escolha de vínculo ou tipo. Delta real de A1/A6, novo total DIF e efeito monetário da troca [nao verificado]. `app/ponto/turnos.py:2992`, `x_medida.txt:3`.

## 5. Matriz de REDs

São casos para o construtor escrever pela regra antes da mudança, exercitando a entrada dos dois leitores. Execução e resultado dos novos REDs [nao verificado]. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:52`.

| Caso | Resposta da regra e assertiva do RED |
|---|---|
| **Troca no meio, tipos diferentes** | Cada jornada usa vínculo, tipo e marcos vigentes no seu dia. No Esmeril, apurar as duas fatias e só depois aplicar os limiares de recorrência à janela. No vigia, somar os minutos dos dois lados por colaborador após comparar a mesma cobertura por fatia. O RED precisa pegar o tipo final emprestado aos primeiros dias, inclusive se o contador agregado coincidir. `app/docs/BACKLOG.md:1809`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/esmeril_espelho.py:181`, `app/ponto/management/commands/vigiar_motor_autoridade.py:60`. |
| **Troca no meio, mesmo tipo** | Dois vínculos com o mesmo tipo e fases diferentes continuam respondendo por seus próprios dias. Monte um dia que é trabalho na fase antiga e folga na nova. O RED confere o vínculo por identidade e preserva a classificação desse dia pela fase antiga, mesmo com a mesma classe de motor. `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:358`, `app/ponto/motor_calculo_v2.py:2613`. |
| **Turno cruza meia-noite na troca** | Pela L-085, `19:00–04:30` e `05:30–07:00`, com uma hora de pausa, dão **660 min na jornada iniciada na véspera**, uma vez. A volta da pausa fica nessa jornada mesmo se coincidir com o início do vínculo novo. O RED confere o dia publicado, a cobertura líquida do vigia e a ausência de duplicação nos períodos que alimentam A1/A6. `app/docs/LEIS.md:119`, `app/ponto/services/fechamento.py:350`, `app/ponto/tests/test_ramo2_heranca_vao.py:559`. |
| **Buraco entre vínculos** | Um par isolado de duas horas dentro do buraco fica fora de A1/A6 e de ambos os lados da comparação do vigia. O dia fica fora de `dias_cobertos` e sem falta prevista criada pelos leitores. As **120 min** continuam no tratamento O85 do escritor, em `horas_trabalhadas`. O RED inclui batida no buraco para distinguir a regra de uma janela simplesmente vazia. `app/ponto/services/fechamento.py:213`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:979`. |
| **Vínculo único** | Com vigência cobrindo a janela e a mesma alimentação, a composição de uma única fatia conserva A1/A6, minutos, DIF e RC. Um turno `08:00–17:00` com pausa `12:00–13:00` dá **480 min** em ambos os lados do vigia e **DIF 0**. Este é o controle de invariância da matriz. `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:421`, `app/ponto/management/commands/vigiar_motor_autoridade.py:65`, `app/ponto/management/commands/vigiar_motor_autoridade.py:75`, `app/ponto/tests/test_ramo2_heranca_vao.py:326`. |
| **Uma fatia intermitente** | No Esmeril, a fatia usa `MotorIntermitente`. Trabalho realizado continua apurável sem virar folga trabalhada pela ausência de previsão. Para o vigia, a decisão técnica proposta preserva o filtro de entrada pelo vínculo final. Se ele for regular, a fatia intermitente anterior fica fora **dos dois lados** da comparação e a regular permanece. Se o vínculo final for intermitente, a pessoa segue fora da rodada. O RED cobre os dois sentidos. `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/motor_calculo_v2.py:2613`, `app/ponto/motor_calculo_v2.py:3949`, `app/ponto/management/commands/vigiar_motor_autoridade.py:46`, `.claude/skills/paradas-e-avais/SKILL.md:40`. |

## 6. Leis herdadas, pouso e teto [nao verificado]

- **Forma da cura.** L-001/L-002 e LEI-AKITA mandam consumir a autoridade existente. L-099 põe a divergência estrutural no Code e o cadastro faltante na lista do admin. L-085/O85 respondem às bordas. L-095 protege a lavra de dinheiro e L-110/L-114 separam RED pela regra da medida de exposição. A obra é mão única pelo caminho `ponto/`, com motor em zona inviolável e `!` para tocar o gravado de exportada. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:115`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `app/docs/CORTES.md:646`, `CLAUDE.md:118`, `CLAUDE.md:158`, `CLAUDE.md:189`.
- **Vigia tem pouso próprio.** A linha da obra o classifica expressamente como instrumento. L-105 e o corte `RAIA-VERDE-POUSA` põem o produto primeiro e o instrumento em outro pouso. L-107 rege merge e deploy no mesmo ato. `app/docs/BACKLOG.md:1809`, `app/docs/LEIS.md:133`, `app/docs/LEIS.md:135`, `app/docs/CORTES.md:50`.
- **Teto 20.** A cura abre com `--limiar-min=15` e `--max-dif=20`. O limite é **mais de 20 colaboradores** com **`abs(DIF) > 15 min`**. Os 41 da sonda contam vínculos divergentes e não respondem a esse alarme. Manter o limiar e o teto é a decisão técnica proposta. Se a medição pela função real trouxer motivo para recalibrar o instrumento, o Code decide o ajuste técnico com a medida registrada. Regra nova exige corte literal do Ronald. `app/ponto/management/commands/vigiar_motor_autoridade.py:28`, `app/ponto/management/commands/vigiar_motor_autoridade.py:90`, `x_medida.txt:3`, `.claude/skills/paradas-e-avais/SKILL.md:40`, `app/docs/LEIS.md:140`.

## 7. Arquivos e obras em voo

**Duas fatias, dois pousos.** A primeira toca `app/ponto/services/esmeril_espelho.py` e os REDs de A1/A6, aproveitando `app/ponto/tests/test_esmeril_espelho.py`. A segunda toca `app/ponto/management/commands/vigiar_motor_autoridade.py` e os REDs do comando. Os dois alvos diretos estão livres no mapa fornecido. A porta de fechamento é dependência de leitura e consta em **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO**, **PAR-PELO-TURNO** e **PREVISTO-ZERADO-SEM-GUARDA**. O adaptador do espelho está em **HJ-071**. `folha/export.py` cruza **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** e sua pergunta de lei pertence ao recorte do TXT. A decisão de desenho deste dossiê é concentrar o diff nos consumidores e seus REDs. `app/ponto/services/esmeril_espelho.py:79`, `app/ponto/tests/test_esmeril_espelho.py:48`, `app/ponto/management/commands/vigiar_motor_autoridade.py:25`, `app/docs/BACKLOG.md:1809`, `x_arquivos_em_voo.md:1`, `x_arquivos_em_voo.md:137`, `x_arquivos_em_voo.md:157`, `x_arquivos_em_voo.md:164`, `x_arquivos_em_voo.md:206`, `x_arquivos_em_voo.md:224`.

## 8. Perguntas de lei

**0. Abre.** A autoridade da fatia, a jornada na virada, o buraco e o pouso têm resposta escrita. O encaixe do vigia e a manutenção do teto são decisões técnicas no recorte atual. A pergunta do TXT fica na linha que já a registra. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:119`, `app/ponto/services/fechamento.py:979`, `app/docs/LEIS.md:133`, `CLAUDE.md:199`, `.claude/skills/paradas-e-avais/SKILL.md:40`, `app/docs/BACKLOG.md:1809`.

## 9. Padrão

`padrao=single source of truth / um juiz por pergunta`. O mesmo laço de vigências que serve ao escritor responde pela régua do período para os dois consumidores. Cada leitor mantém a finalidade da sua saída. **Zero juízes novos.** `app/docs/PLANO-PADROES.md:53`, `app/docs/LEIS.md:146`, `app/ponto/services/fechamento.py:182`, `app/ponto/services/fechamento.py:201`.

O dossiê é de leitura estática. Hash Git da cópia, execução dos REDs e resultados pós-cura [nao verificado].

## 17/12 12:01 · sessao 163fb964ac0f · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: anexar os patches RED com três linhas de contexto | onde: x_3_brief_s2.txt:22

**O bloqueio de código foi corrigido.** `m5` e `m6` registram os vermelhos pedidos em s2. O bloqueio de entrega continua: o recorte traz as saídas dos testes, e os patches unificados exigidos em s1 e s2 ficam [nao verificado]. `x_4_laudo_anterior.txt:3–4`, `x_2_brief.txt:26–32`, `x_3_brief_s2.txt:22–26`, `x_9_red.txt:16–25`. [nao verificado]

### 1. O que a varredura colhe hoje

Colhe as **16 causas distintas** do classificador. As constantes produzidas no parcial também aparecem no legado, então a igualdade com `TIPO_POR_CAUSA`, sozinha, passa mesmo se a coleta das atribuições locais for retirada. `app/folha/causas.py:13–19`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/tests/test_retrato_folha_quadros.py:369–379`.

| Forma | Sítios |
|---|---|
| Dicionário literal | `app/folha/causas.py:33` `indeterminado`, `app/folha/causas.py:36` `sem_furo`. |
| Keyword com literal | `app/folha/causas.py:70` `sem_previsao_escala`, `:73` `sem_escala`, `:85` `orfa_isolada`, `:89` `indeterminado`, `:95` `realizado_zero`, `:98` `sem_furo`, `:102` `adesao_zero`, `:105` `escala_fase_nao_declarada`, `:112` `dias_trocados`, `:115` `falta_real`. |
| Valores de `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`, `:15` `escala_fase_deslocada`, `:16` `escala_horario_errado`, `:17` `escala_ciclo_errado`, `:18` `escala_intervalo_errado`, `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`, `:154` `indeterminado`, `:156` `orfa_isolada`, `:160` `sem_furo`, `:162` `indeterminado`. |
| Repasses | `app/folha/causas.py:79` keyword com `DA_REGUA[cls]`, `:150` atribuição com `DA_REGUA[cls]`, `:183` dicionário com o nome `causa`. |

Ficam fora da coleta a docstring, os textos de evidência, a comparação de `causa` e a condição `orfas` do ternário. A atribuição anotada é coberta com fonte sintética. `app/folha/causas.py:29–37`, `app/folha/causas.py:148`, `app/folha/causas.py:164–183`, `app/folha/tests/test_retrato_folha_quadros.py:327–329`.

### 2. Isenções e outras portas

- **As duas isenções são seguras na cópia.** O nome `causa` devolvido no dicionário vem dos ramos locais já colhidos. Os dois acessos a `DA_REGUA[cls]` têm guarda de pertinência e repassam os seis valores do literal. `app/folha/causas.py:13–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:147–162`, `app/folha/causas.py:183`.
- **O fechamento persiste e a lista exibe.** O fechamento atribui ao atributo `causa_espelho` o retorno do classificador ou `None` em caso de exceção, com persistência por `save()` ou `update()`. A lista repassa o JSON na chave `'causa'`, e o template lê `r.causa.causa`. O selo deve cobrar os valores no classificador. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`.
- **O retrato lê por tupla e escreve por chave.** Desempacota `(colaborador_id, causa_espelho)`, lê `.get('causa')`, grava por colaborador em `_out[_cid]` e usa o valor em `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. As tuplas de previsto cego e faltas do dia e a chave `'causa'` do chamado de régua degenerada pertencem a outros diagnósticos, fora desse selo. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/escala/regua_defesa.py:72–76`.
- **Fila 1.** Se o classificador passar a criar valores por atributo, desempacotamento ou escrita em chave, inclusive mutação de `DA_REGUA`, o filtro de alvos `ast.Name` pode deixar essa escrita passar. São formas fora do escopo de s2. `app/folha/tests/test_retrato_folha_quadros.py:259–269`, `x_3_brief_s2.txt:19–20`.

### 3. Testes, ordem de visita e RED [nao verificado]

| Teste ou regra | O que o recorte e o código demonstram | [nao verificado]
|---|---|
| Atribuição simples e anotada | `m6` derruba o teste de `nova_simples`. `m2` derruba o de `nova_anotada` e o caso anotado de valor desconhecido. `app/folha/tests/test_retrato_folha_quadros.py:324–329`, `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `x_9_red.txt:6–8`, `x_9_red.txt:19–25`. |
| Duas pontas e exclusão da condição | `m1` derruba a coleta da segunda ponta e as duas variantes do teste aninhado, que exige as três pontas. `m5` derruba as variantes de dict e keyword. O mesmo teste exige dict e keyword colhidos em ternário fora de valor de causa. `app/folha/tests/test_retrato_folha_quadros.py:331–350`, `x_9_red.txt:2–5`, `x_9_red.txt:16–18`. |
| Texto solto na condição | Esse teste isolado passa com a visita indevida à condição, pois a visita geral já ignora um literal solto. Seu vermelho em `m6` vem da perda da atribuição. O teste com dict e keyword é o que demonstra a correção de s2. `app/folha/tests/test_retrato_folha_quadros.py:253–269`, `app/folha/tests/test_retrato_folha_quadros.py:335–350`, `x_9_red.txt:16–25`. |
| Erro com linha e selo fonte → mapa | `m3` derruba os quatro casos que exigem `linha 2: Call`. `m4` derruba o selo que exige mapear a causa nova do parcial. O recorte registra 118 testes e `rc=0` na candidata. `app/folha/tests/test_retrato_folha_quadros.py:353–358`, `app/folha/tests/test_retrato_folha_quadros.py:369–374`, `x_9_red.txt:1`, `x_9_red.txt:9–15`. |

**A ordem preserva a visita fora das condições excluídas.** A fila começa na raiz e acrescenta todos os filhos na ordem de `ast.iter_child_nodes`. Ao processar a atribuição, o dict ou a keyword, `_colher` marca a raiz da condição e percorre recursivamente as duas pontas antes de a fila avançar. A condição, inclusive a de ternário aninhado, é descendente do nó que dispara a coleta e fica marcada antes de sair da fila. O `continue` impede enfileirar seus filhos. Fora dessas subárvores, a visita segue em largura como antes, até eventual erro de valor desconhecido previsto pelo contrato. `app/folha/tests/test_retrato_folha_quadros.py:230–269`, `x_2_brief.txt:18–19`, `x_3_brief_s2.txt:16`.

Reexecução local, identidade da cópia pelo hash e comportamento em produção [nao verificado].

## 17/12 11:55 · sessao f2faa538bc5f · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suíte e conferir os mutantes | onde: app/chamados/tests/test_rotulo_do_estado_um_nome.py:213

O render simulado agora repassa `request` ao `render_to_string`, como fazem as duas views. As asserções seguem cobrando “Falta a sua resposta” para o titular e “Com o DP” para o gestor, com o `title` do estado, nas duas views. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:213`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:219`, `app/chamados/views.py:273`, `app/chamados/views.py:566`

Segui os dois templates, o `base.html`, os includes e os context processors. Para os GETs do teste, as mensagens são opcionais, a leitura da sessão tem fallback e a navbar consulta o schema da conexão. Simulei o cache do processor de IA como indisponível para evitar que uma falta no cache dispare a consulta HTTP. `app/templates/chamados/detalhe.html:10`, `app/templates/chamados/detalhe_local.html:12`, `app/templates/base.html:334`, `app/config/settings/base.py:77`, `app/core/utils.py:52`, `app/core/context_processors.py:16`, `app/core/context_processors_ia.py:22`, `app/core/views_ia.py:32`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:216`

O ensaio isolado com dublês reproduziu os dois `AttributeError` na tag real ao retirar `request=req`. Com o repasse, verificou as quatro combinações de view e usuário. A suíte Django e as falhas comportamentais dos seis mutantes ficam **[nao verificado]**. Nenhum dos 15 mutantes da c3 mudou de contexto no patch. Os dois mutantes de detalhe seguem mirando a asserção do titular. `app/core/templatetags/url_perfil.py:15`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:213`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:223`, `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/detalhe.html:38`

A busca nas três telas e nos testes localizou `get_status_local_display` em duas expectativas de desfecho. Fora dos testes, a ocorrência encontrada é a anotação do backlog. Nenhuma asserção encontrada cobra o texto cru como rótulo nessas três telas. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:95`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:148`, `app/chamados/tests/test_ui_fatia2_taxonomia.py:60`, `app/docs/BACKLOG.md:2709`

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Cartão | `app/templates/chamados/partials/_card_atendimento.html:24` | `test_cartao_mostra_rotulo_e_title` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` | As duas abas de Meu Atendimento em `app/templates/chamados/meu_atendimento.html:127` e `:144` |
| Painel da justificativa | `app/templates/ponto/partials/painel_justificativa.html:80` | `test_painel_da_justificativa_mostra_rotulo_e_title` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:72` | View da justificativa em `app/ponto/views.py:1764` |
| Linha do histórico | `app/templates/relatorios/historico_chamados.html:123` | `test_linha_do_historico_mostra_rotulo_e_title` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:79` | View do histórico em `app/relatorios/views.py:820` |
| Filtro do histórico | `app/templates/relatorios/historico_chamados.html:57` | `test_filtro_do_historico_usa_rotulo_da_linha`, `test_filtro_do_historico_distingue_os_encerrados_pelo_title` e `test_filtro_recebe_palavra_da_fonte` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:113`, `:120` e `:129` | A busca lê os mesmos valores em `app/relatorios/views.py:767` e `:800` |
| Pauta tardia | `app/chamados/services/resposta_tardia.py:64` | `test_pauta_tardia_diz_o_desfecho_do_chamado` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:140` | A resposta pelo fio chama o serviço em `app/chamados/views.py:1069` |
| Detalhes local e GLPI | `app/templates/chamados/detalhe_local.html:45` e `app/templates/chamados/detalhe.html:38` | `test_detalhes_mostram_a_pendencia_so_para_o_titular` em `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` | Ambas usam o filtro `espera` de `app/chamados/templatetags/chamados_tags.py:72` |

### Patches RED

Os seis patches passaram individualmente em `git apply --check`. Na ordem abaixo, eles restauram o rótulo cru no cartão, na justificativa e na linha do histórico, escrevem as opções do filtro à mão, igualam os textos de `resolvido` e `fechado` e restauram o rótulo cru na pauta. `app/templates/chamados/partials/_card_atendimento.html:24`, `app/templates/ponto/partials/painel_justificativa.html:80`, `app/templates/relatorios/historico_chamados.html:123`, `app/templates/relatorios/historico_chamados.html:57`, `app/chamados/services/verbos.py:181`, `app/chamados/services/resposta_tardia.py:64`

```diff
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -21,7 +21,7 @@
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
         {% elif chamado.status_local == 'resolvido' %}background:#dbeafe;color:#1e40af;
         {% else %}background:#f1f5f9;color:#64748b;{% endif %}">
-        {{ esp.0 }}
+        {{ chamado.get_status_local_display }}
       </span>
       {% endwith %}
     </div>
```

```diff
--- a/app/templates/ponto/partials/painel_justificativa.html
+++ b/app/templates/ponto/partials/painel_justificativa.html
@@ -77,7 +77,7 @@
     <div style="background:#f0f6ff;border-radius:8px;padding:10px 12px;margin-bottom:12px;font-size:12px;">
       <div style="font-weight:600;color:#0f172a;">Chamado #{{ chamado.pk }} — {{ chamado.assunto|default:chamado.titulo }}</div>
       {% with esp=chamado.status_local|estado_no_registro %}
-      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ esp.0 }}</span> · {{ chamado.get_urgencia_display }}</div>
+      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ chamado.get_status_local_display }}</span> · {{ chamado.get_urgencia_display }}</div>
       {% endwith %}
       <a href="{% url 'chamados:painel_gestao' %}?colab={{ colab.pk }}" target="_blank"
          style="font-size:11px;color:#0078d4;text-decoration:none;display:inline-block;margin-top:6px;">
```

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -120,7 +120,7 @@
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
               {% with esp=c.status_local|estado_no_registro %}
-              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
+              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ c.get_status_local_display }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
             </div>
```

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -54,10 +54,10 @@
         <label style="font-size:11px;color:#64748b;font-weight:600;display:block;margin-bottom:4px;">Status</label>
         <select name="status" style="width:100%;padding:6px 10px;border-radius:8px;border:1px solid #e2e8f0;font-size:12px;background:white;">
           <option value="">Todos</option>
-          {% opcoes_status_historico as opcoes_status %}
-          {% for status, texto in opcoes_status %}
-            <option value="{{ status }}" {% if f_status == status %}selected{% endif %}>{{ texto }}</option>
-          {% endfor %}
+          <option value="aberto"     {% if f_status == 'aberto' %}selected{% endif %}>Aberto</option>
+          <option value="em_analise" {% if f_status == 'em_analise' %}selected{% endif %}>Em análise</option>
+          <option value="resolvido"  {% if f_status == 'resolvido' %}selected{% endif %}>Resolvido</option>
+          <option value="fechado"    {% if f_status == 'fechado' %}selected{% endif %}>Fechado</option>
         </select>
       </div>
 
```

```diff
--- a/app/chamados/services/verbos.py
+++ b/app/chamados/services/verbos.py
@@ -178,8 +178,6 @@
     """No registro, o desfecho terminal também aparece no texto visível."""
     st = (status_local or '').strip()
     texto, title = rotulo_para_pessoa(st)
-    if st in TERMINAIS:
-        texto = f'{texto} · {title.split(maxsplit=1)[0]}'
     return texto, title
 
 
```

```diff
--- a/app/chamados/services/resposta_tardia.py
+++ b/app/chamados/services/resposta_tardia.py
@@ -61,7 +61,7 @@
         from chamados.services.verbos import rotulo_de_registro
         from pautas.services import escrever
         autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-        rotulo, _ = rotulo_de_registro(chamado.status_local)
+        rotulo = chamado.get_status_local_display()
         rotulo = rotulo[:1].lower() + rotulo[1:]
         pauta = escrever(
             autor_user=autor, destinatario_departamento='dp', ancora_tipo='chamado', ancora_id=str(chamado.pk),
```

## 17/12 11:55 · sessao 123e806140cb · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: medir dias-colab no Esmeril do espelho e no vigia do motor | onde: app/docs/BACKLOG.md:1809

Percorri da **O298 até TRAVA-FILA1-STRING-E-TRUTHY**, linhas **1779–1821 do anexo** e **1778–1820 do BACKLOG da cópia**. Usei a ordem e as baixas mais novas do anexo e completei os trechos cortados pelo BACKLOG. Identidade Git da cópia com o hash informado [nao verificado]. `x_lista_1712ab.md:3` · `x_backlog_vivo.md:1779–1821` · `app/docs/BACKLOG.md:1778–1820`

A moratória geral de instrumento caiu. O placar **19/20** mantém as condições POS-20, e o B3 incide por obra no **merge de mão única**. Estado individual de B3 para as linhas abaixo [nao verificado]. `app/docs/RELATO.md:4469` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/LEIS.md:140` · `bin/disjuntor.py:2374–2382,2400–2418`

| Linha | Julgamento |
|---|---|
| **O298–O305** | **O298/O299/O301/O302/O303** têm baixa. **O300** espera o passo 5 da O280 e a troca do v2. A medida é de **28 dias de cálculo**; total de colaboradores [nao verificado]. **O304** espera o `!` da reâncora. O único par duplicado relatado é de **1 colaborador** e já cai pela guarda do invertido; alcance após a reâncora [nao verificado]. **O305** espera o próximo toque em `periodo.py` para corrigir a referência, que ainda aponta para o offset antigo. `app/docs/BACKLOG.md:1778–1785` · `app/ponto/calculador/periodo.py:663` |
| **O306–O310** | **O306/O307/O309/O310** têm baixa. A **O308** também já faz o que foi aprovado: a tela mostra início e âncora do vínculo gravado e rotula a edição como proposta. O smoke registrou **15 vínculos iguais ao gravado, 0 erro**; dias [nao verificado]. O saldo do Raio-X está na linha própria. `app/docs/BACKLOG.md:1786–1790,1799` · `app/docs/RELATO.md:4321` · `app/templates/colaboradores/partials/_fase_12x36.html:8–18` |
| **O311** | A recobrança já renova prazo, registra trilha e chama o FCM. O código marca `enviou=True` mesmo quando o FCM devolve `ok=False` sem lançar exceção. A sombra tinha o canal mascarado; recebimento no aparelho, colaboradores e dias [nao verificado]. A recobrança cruza `disputa_emissao.py` de **DESLIGADO** e **FOLHA-ONLINE**. `app/docs/BACKLOG.md:1791` · `app/docs/RELATO.md:8390` · `app/chamados/services/disputa_emissao.py:1866–1893` · `app/chamados/fcm_utils.py:49–56,85–87` · `x_arquivos_em_voo.md:60,109` |
| **O312–O314** | **O312** é o insumo sintético do smoke da O214. **O313** já pousou. **O314** fechou sem fatia: **122 dias em 46 colaboradores** no recorte da sombra, com um único desconto no emissor do TXT. `app/docs/BACKLOG.md:1792–1794` · `app/folha/export.py:215–221,842–855` |
| **O315** | Cruza `dia_decidido.py` de **A4-HISTORICO-UMA-ESPERA** e **HJ-071**. O recorte da mudança são **7 casos de par quebrado** dos 34 medidos; colaboradores e dias distintos [nao verificado]. `app/docs/BACKLOG.md:1795` · `app/ponto/services/dia_decidido.py:217–246` · `x_arquivos_em_voo.md:3,163` |
| **O316** | **I14/B21** têm baixa, **I16b** tem veto expresso e **I17** espera a troca por causa da zona inviolável. **B13/B14** já está no pareador da cópia. O `!` posterior autorizou a 09 pela porta de regeneração, com DIFF e reversão. A execução desse apply [nao verificado]. A medida nomeia **6 dias-colab na 10** e **1 dia com +925 min na 09**. `app/docs/BACKLOG.md:1796` · `app/docs/PENDENTES_RONALD.json:2854–2857,2864–2865` · `app/ponto/turnos.py:1488` |
| **O140-FURO-COMPOSTO** | A composição já inclui `datas_falta`, com teste de dois dias em fatias distintas. Os **289 colaboradores e 1.574 dias** são a medida do defeito antigo. O saldo do gravado está em linha própria e `fechamento.py` segue reservado. `app/docs/BACKLOG.md:1797,1819` · `app/ponto/services/fechamento.py:120–124` · `app/ponto/tests/test_composicao_de_fatias_e_total.py:76–90` · `x_arquivos_em_voo.md:157,206,224` |
| **CARIMBO-POR-ORIGEM** | A reabertura ainda salva só os três campos listados. O BACKLOG mede **23 modelos e 105 sítios** e exige censo fechado no brief, atrás de ESPELHO-VERDADE. A lista anterior já julgou ESPELHO-VERDADE. Colaboradores e dias afetados [nao verificado]. Os caminhos nomeados cruzam `chamados/models.py` e `fechamento.py` em voo. `app/docs/BACKLOG.md:1798` · `app/ponto/services/fechamento.py:1616–1622` · `x_lista_1712ab.md:35` · `x_arquivos_em_voo.md:54,107,157,206` |
| **O310-RAIOX · L7-AJUDA · EMPATES-SEM-VIGENCIA** | **RAIOX** foi absorvida e pousou; a história segue para corte. **L7** ainda tem ajuda no template; a própria tela registra que o texto explica a regra e que falta mover a origem da ajuda. Colaboradores e dias afetados [nao verificado]. **EMPATES** tem divergência confirmada: a tela conta linhas ativas e o juiz filtra vigência. Cabe o aviso simples já indicado, com competência de referência a decidir. Colaboradores e dias [nao verificado]. `views_config.py` e `aplicacao_convencao.py` estão em **FOLHA-ONLINE**. `app/docs/BACKLOG.md:1799–1801` · `app/templates/core/config/aplicacoes.html:27–39` · `app/core/views_config.py:373–385` · `app/core/services/aplicacao_convencao.py:51–64` · `app/core/regua_cct.py:253–274` · `x_arquivos_em_voo.md:125,127` |
| **CITACAO-POR-LINHA · EXPIRA-EM · NOME-EM-COMENTARIO · FIO-MORTO-DIA-21** | **CITACAO**, **EXPIRA** e **FIO-MORTO** têm baixa. **NOME-EM-COMENTARIO** mede **1 sítio** e cabe em edição pontual na origem, com `chamados/juizes.py` em **DESLIGADO**. Identidade e censo atual [nao verificado]. `app/docs/BACKLOG.md:1802–1805` · `x_arquivos_em_voo.md:50` |
| **O317 · O318 · O318-DIA-MISTO** | **O317** segue pela porta existente, com **381 plantáveis e 638 recusas** no ensaio. O apply autorizado recorta **4 pares exportados** e a 09 segue no O269. `materializacao.py` está em voo. **O318** pousou. A cópia já tem a projeção da **O318-DIA-MISTO** no fio, no card e na API v2. O exemplo mede **1 colaborador, 1 dia e 4 marcos**, dos quais 3 aceitos. `app/docs/BACKLOG.md:1806–1808` · `app/docs/PENDENTES_RONALD.json:2910` · `app/chamados/services/declaracao_texto.py:489–507` · `app/chamados/services/fio.py:633–636` · `app/templates/chamados/partials/_card_atendimento.html:288–298` · `app/api/views.py:1147–1149` · `x_arquivos_em_voo.md:64,114` |
| **REGUA-DO-PERIODO** | **Export** ainda escolhe o vínculo pelo fim da janela e cruza `folha/export.py` de **FOLHA-ONLINE**, além da pergunta de lei registrada na linha. **Esmeril** e **vigia** também passam um vínculo à janela inteira. O censo histórico de data fixa registra **84 colaboradores na 09 e 38 na 10** para export/Esmeril. O vigia tem recorte próprio de **500 medidos, 74 com dia de outro vínculo e 62 com outro tipo**. Total de dias-colab [nao verificado]. Cadastro ou aviso simples deixam a janela inteira sob a mesma entrada; a porta por fatias já existe. O vigia tem pouso próprio pela L-105. `app/docs/BACKLOG.md:1809` · `app/folha/export.py:357–359` · `app/ponto/services/esmeril_espelho.py:164–177` · `app/ponto/management/commands/vigiar_motor_autoridade.py:46–59` · `app/ponto/services/fechamento.py:167–175` · `app/docs/LEIS.md:133` · `x_arquivos_em_voo.md:137` |
| **TELA-MENOR-QUE-O-GRAVADO** | No recorte de competência inteira o espelho já chama `folha_manda`, que aplica as horas do fechamento gravado. O achado histórico é **269,57 h em 9 colaboradores**; dias e divergência atual [nao verificado]. O corte de 27/09 continua expresso na linha, e `espelho.py` e `fechamento.py` estão em voo. `app/docs/BACKLOG.md:1810` · `app/ponto/services/espelho.py:1353–1362` · `app/relatorios/cartao_pela_celula.py:105,349–351,376–384` · `x_arquivos_em_voo.md:157,164,206` |
| **CARIMBO-QUE-A-CELULA-DESMENTE** | **86 perguntas em 41 colaboradores** no achado; dias distintos e dono [nao verificado]. Hoje o seletor exclui veredito nulo e vazio, e o escritor passa pela porta de carimbo. A ordem dos timestamps ajuda a separar os casos, mas o veredito na hora do carimbo [nao verificado]. A L-099 condiciona a cura ao dono, e `reconciliador.py` e `passivo_validado.py` estão reservados. `app/docs/BACKLOG.md:1811` · `app/docs/LEIS.md:124` · `app/chamados/reconciliador.py:749–753,798–821` · `x_arquivos_em_voo.md:108,115` |
| **O319 · A2 · CARD-SEM-DIA · API-V2 · I28 · O320 · O322** | **O319** é smoke de persistência e fila do supervisor, após o passivo da O317. O contador já existe; **1.479 perguntas** é a medida histórica, colaboradores e dias [nao verificado]. **A2**, **CARD-SEM-DIA**, **API-V2**, **O320** e **O322** têm baixa. **I28-NO-V2** foi revogada e o pino fica até a troca. `app/docs/BACKLOG.md:1812–1818` · `app/chamados/services/vigia_carimbo.py:130–140` |
| **FURO-APURADO-FALSO · TRAVA-FILA1** | **FURO-APURADO** mede **0 dias** de `False → True` na 10 e **14 dias em 3 colaboradores** na 09 exportada. O saldo é recarimbo pela porta existente, com `!` no escopo da 09. **TRAVA-FILA1** tem baixa; o exemplo documentado já está respondido. `app/docs/BACKLOG.md:1819–1820` · `app/ponto/management/commands/apurar_furo_da_exportada.py:1–14` · `app/docs/PENDENTES_RONALD.json:2859–2861` |

### Sonda única de leitura

A contagem pendente é de **dias-colab com vínculo ou tipo diferente do escolhido para a janela inteira**. A sonda usa a janela de cada leitor e o juiz diário da escala. Mudança nas assinaturas A1/A6, no alarme ou em rubrica [nao verificado]. Execução da sonda [nao verificado]. `app/docs/BACKLOG.md:1809` · `app/escala/alimentacao.py:54–79,165–176,240–259,301–306` · `app/ponto/services/esmeril_espelho.py:38–63,164–191,231–237` · `app/ponto/management/commands/vigiar_motor_autoridade.py:34–59`

```python
from collections import Counter
from datetime import datetime, time, timedelta
from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.queries import colaboradores_em_operacao
from core.constants import isento_ponto
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia, vinculo_do_dia_carregado,
)
from ponto.services.esmeril_espelho import janela
from ponto.turnos import batidas_apuraveis

def contar(t, c, ini, fim, vigia=False):
    fixo = vinculo_do_dia_carregado(c, fim)
    if not fixo or not fixo.tipo_escala:
        return
    celulas = celulas_do_periodo([c.pk], ini, fim)
    if vigia:
        if fixo.tipo_escala.tipo_ciclo == 'intermitente':
            return
        de, ate = (timezone.make_aware(datetime.combine(d, h))
                    for d, h in ((ini, time.min), (fim, time.max)))
        if not batidas_apuraveis(c, de, ate).exists():
            return
    elif not celulas:
        return
    escalas = escalas_do_periodo(c.pk, ini, fim, mais={
        x.escala_geradora_id for x in celulas.values() if x.escala_geradora_id
    })
    dias = tipos = 0
    t['medidos'] += 1
    for n in range((fim - ini).days + 1):
        ec = vinculo_do_dia(c.pk, ini + timedelta(days=n), escalas, celulas=celulas)
        if ec:
            dias += ec.pk != fixo.pk
            tipos += ec.tipo_escala_id != fixo.tipo_escala_id
    t.update(colabs=bool(dias), dias_colab=dias,
             colabs_tipo=bool(tipos), dias_colab_tipo=tipos)

hoje = timezone.localdate()
esmeril, vigia = Counter(), Counter()
with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION READ ONLY")
    for c in colaboradores_em_operacao().select_related('empresa').iterator():
        if not isento_ponto(c):
            contar(esmeril, c, *janela(c, hoje))
    for c in Colaborador.objects.filter(situacao='ativo', isento_ponto=False).iterator():
        contar(vigia, c, hoje - timedelta(days=31), hoje, vigia=True)
print({'esmeril_espelho': dict(esmeril), 'vigiar_motor_autoridade': dict(vigia)})
```

## 17/12 11:53 · sessao f355e66364fd · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte PostgreSQL, os REDs e os 12 mutantes | onde: app/ponto/tests/test_par_escritor_unico.py:147

**A leitura correta é a (1).** As duas declarações reutilizam a disputa aberta. A fixture legada apaga `data_evento` e grava a data em `disputa.contexto[motivo]['data']`, então a segunda montagem sobrescreve a data usada para derivar o slot da primeira. No x_1, o slot de 07/07 às 08:03 ficou com a âncora de 08/07, e a guarda recusou a divergência. O teste agora declara um dia por pergunta, em D e D−2, como no teste das PARTES. As asserções continuam exigindo dois plantios, uma lavra da competência-alvo e uma da vizinha. [disputa_emissao.py:545](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/disputa_emissao.py:545) · [fixture legada:156](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/tests/test_o317_passivo_pela_porta.py:156) · [materializacao.py:634](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/materializacao.py:634) · [materializacao.py:666](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/materializacao.py:666) · [PARTES:308](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/tests/test_o317_passivo_pela_porta.py:308) · [asserções:119](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:119) [nao verificado]

| Defeito da f9 | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A montagem dos dois plantios provocava `DATA_EM_DISPUTA` | Datas próprias e dias não vizinhos. [test_par_escritor_unico.py:49](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:49) | Dois plantios e uma lavra por competência. [test_par_escritor_unico.py:147](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:147) | Selo do TXT e calendário leem a diária. [porta_export.py:624](/home/ronald/wt-codex-par-pelo-turno-114743/app/folha/porta_export.py:624) · [calendario.py:395](/home/ronald/wt-codex-par-pelo-turno-114743/app/colaboradores/services/calendario.py:395) |
| A chamada direta do passivo aberto elevava o censo a 13 | O passivo aberto entra pela porta já censada em `regen_exportada.py`. A porta exige exatamente uma lavra no `atomic` do plantio, antes de consumir o efeito. O veto sai do `atomic` e desfaz o par. A REGEN entrega o resultado da lavra que já fez à mesma guarda. [passivo_validado.py:427](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/passivo_validado.py:427) · [passivo_validado.py:545](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/passivo_validado.py:545) · [regen_exportada.py:286](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:286) · [regen_exportada.py:326](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:326) | Passivo aberto, veto e teto de 12. Removi do censo a entrada do passivo pedida no item b. [test_par_escritor_unico.py:150](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:150) · [test_s4_ninguem_recalcula_para_ler.py:43](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:43) · [teto:143](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:143) | Leitura do mensal por `fechamento_lido`. [fechamento.py:2129](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/fechamento.py:2129) |

**Verificação.** Passaram 25 testes sem banco. Em memória, com `unittest.TestCase` no lugar da base Django, passaram os três testes do censo. A base reproduziu o RED de 13 para o teto de 12, e recolocar a chamada direta fez o selo acusar o passivo. `git diff --check` passou. O recorte PostgreSQL, os REDs transacionais e a morte dos mutantes ficam **[nao verificado]**. [test_cadastro_futuro_c5e.py:135](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_cadastro_futuro_c5e.py:135) · [test_dia_batida_c1.py:33](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/tests/test_dia_batida_c1.py:33) · [test_s4_ninguem_recalcula_para_ler.py:106](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:106) [nao verificado]

Uma lavra futura admitida pode alterar as cifras de `FechamentoMensal` aberto ou aprovado, as rubricas e os minutos das linhas diárias de `DiaPago`, e o reflexo de DSR e saldo de banco de horas da linha de ajuste, quando o plantio traz fato novo ou o par era admitido em duas fatias. A incidência em produção fica **[nao verificado]**. [passivo_validado.py:537](/home/ronald/wt-codex-par-pelo-turno-114743/app/chamados/services/passivo_validado.py:537) · [fechamento.py:432](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/fechamento.py:432) · [fechamento.py:1432](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/fechamento.py:1432) · [dia_pago.py:382](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/services/dia_pago.py:382)

### Mutantes

Os mutantes **1, 2, 5, 6, 7, 8, 9, 10, 11 e 12** do anexo x_3 seguem aplicando sem alteração. `git apply --check` também passou para os dois patches reancorados abaixo. [regen_exportada.py:286](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:286) · [regen_exportada.py:336](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/portas/regen_exportada.py:336) [nao verificado]

**3. Aceita zero lavras.** O RED de veto exige a recusa e a reversão do par. [test_par_escritor_unico.py:153](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:153)

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -333,7 +333,7 @@
             motivo_exportada=motivo, propagar_falha=True, retornar_barrados=True,
         )
     lavrados, barrados = resultado
-    if lavrados != 1:
+    if lavrados > 1:
         raise RegenRecusada('Sem lavra de col%s em %02d/%s: %s' %
                             (colaborador.pk, mes, ano, barrados.get(colaborador.pk, 'sem resultado')))
 
```

**4. Consome o efeito antes da lavra.** O RED de veto exige que o escritor ainda encontre o pedido do plantio. [test_par_escritor_unico.py:159](/home/ronald/wt-codex-par-pelo-turno-114743/app/ponto/tests/test_par_escritor_unico.py:159)

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -283,13 +283,13 @@
             _n += regenerar_celulas_vinculo(_ec, _de, _ate, autor=autor, motivo=motivo, hoje=hoje,
                                             apesar_da_lavra=motivo, estender_horizonte=bool(_ec.ativa),
                                             apos_julgar=entregar_dias, competencias_no_outbox=no_outbox)
+        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         lavrados, barrados = recalcular_fechamento_mes(
             mes, ano, empresa_id=colaborador.empresa_id, colaborador_ids=[colaborador.pk],
             motivo_exportada=motivo, pauta_dp_propria=pauta_dp_propria,
             propagar_falha=True, retornar_barrados=True,
         )
         exigir_lavra_do_ato(colaborador, mes, ano, motivo=motivo, resultado=(lavrados, barrados))
-        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         _regua_depois = regua_das_linhas(colaborador, mes, ano)
```

## 17/12 11:47 · sessao 745ab30b58b0 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED, suite e mutantes | onde: app/relatorios/tests/test_furos_pdf_vocabulario.py:7

A cura está nos dois arquivos da cópia. As paletas passaram a cobrir os 11 estados do dono, com as cores da grade para `ausencia` e `escala_suspeita` e as do resumo da tela para `sem_certidao`. A legenda usa o trecho inicial dos rótulos oficiais, uma vez por estado presente nos cartões. Ela pode quebrar linha conforme a largura disponível. [Paletas](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/furos_pdf.py:14) · [Legenda](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/furos_pdf.py:98) · [Vocabulário](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/ponto/status_dia.py:30)

A comparação estática confirmou as três chaves ausentes e a sobra `sem_marcos` nas duas paletas da base. Na base, `ausencia` e `sem_certidao` caem no fundo branco `#ffffff`, enquanto `sem_dados` tem fundo `#f8fafc`. Os três usam texto `#94a3b8`. `73f009e:app/relatorios/furos_pdf.py:10`, `:21`, `:56`.

A tentativa com `unittest` parou na importação de `pypdf` tanto na base quanto na cura. Os dois arquivos compilaram e os quatro patches de mutação passaram em `git apply --check`. PDF renderizado, RED por asserção, resultado dos mutantes e suite [nao verificado]. [Importação](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:7) [nao verificado]

### Diff da cura sobre `73f009e`

```diff
diff --git a/app/relatorios/furos_pdf.py b/app/relatorios/furos_pdf.py
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -1,5 +1,7 @@
 """PDF do mapa de furos — 4 mini-calendarios por A4 (grid 2x2)."""
 from io import BytesIO
+from xml.sax.saxutils import escape
+
 from reportlab.lib.pagesizes import A4
 from reportlab.lib.units import mm
 from reportlab.lib import colors
@@ -7,17 +9,21 @@
                                 Paragraph, Spacer)
 from reportlab.lib.styles import ParagraphStyle
 
-# Espelha a legenda de _calendario_legenda.html (fonte unica de vocabulario).
+from ponto.status_dia import ROTULO_STATUS
+
+# Cores da grade e do resumo em _calendario_grade.html.
 _C = {'ok': colors.HexColor('#f0fdf4'), 'irregular': colors.HexColor('#fffbeb'),
       'folga_trabalhada': colors.HexColor('#fff7ed'), 'falta': colors.HexColor('#fef2f2'),
       'aberto': colors.HexColor('#fefce8'), 'previsto': colors.HexColor('#eff6ff'),
-      'folga': colors.HexColor('#f8fafc'), 'sem_dados': colors.HexColor('#f8fafc'),
-      'sem_marcos': colors.HexColor('#f8fafc')}
+      'ausencia': colors.HexColor('#f3e8ff'), 'escala_suspeita': colors.HexColor('#f5f3ff'),
+      'sem_certidao': colors.HexColor('#f1f5f9'),
+      'folga': colors.HexColor('#f8fafc'), 'sem_dados': colors.HexColor('#f8fafc')}
 _T = {'ok': colors.HexColor('#16a34a'), 'irregular': colors.HexColor('#d97706'),
       'folga_trabalhada': colors.HexColor('#ea580c'), 'falta': colors.HexColor('#c2410c'),
       'aberto': colors.HexColor('#ca8a04'), 'previsto': colors.HexColor('#2563eb'),
-      'folga': colors.HexColor('#64748b'), 'sem_dados': colors.HexColor('#94a3b8'),
-      'sem_marcos': colors.HexColor('#94a3b8')}
+      'ausencia': colors.HexColor('#6d28d9'), 'escala_suspeita': colors.HexColor('#6d28d9'),
+      'sem_certidao': colors.HexColor('#475569'),
+      'folga': colors.HexColor('#64748b'), 'sem_dados': colors.HexColor('#94a3b8')}
 _FB_BG, _FB_TX = colors.HexColor('#ffffff'), colors.HexColor('#94a3b8')
 _DOM = colors.HexColor('#7c3aed')
 
@@ -77,10 +83,11 @@
                             title='Auditoria de espelhos - %s' % empresa.razao_social)
     st_h = ParagraphStyle('h', fontName='Helvetica-Bold', fontSize=11, leading=13)
     flow = [Paragraph('Auditoria de espelhos - %s - %s a %s' % (
-        empresa.razao_social, data_ini.strftime('%d/%m/%Y'), data_fim.strftime('%d/%m/%Y')), st_h),
-        Spacer(1, 6)]
+        empresa.razao_social, data_ini.strftime('%d/%m/%Y'), data_fim.strftime('%d/%m/%Y')), st_h)]
+    estados = set()
     celulas, linha = [], []
     for card in cards:
+        estados.update(cel[1] for semana in card['semanas'] for cel in semana if cel and cel[0])
         linha.append(_card_flow(card, data_ini, data_fim))
         if len(linha) == 2:
             celulas.append(linha)
@@ -88,6 +95,16 @@
     if linha:
         linha.append('')
         celulas.append(linha)
+    legenda = []
+    for estado, rotulo in ROTULO_STATUS.items():
+        if estado in estados:
+            curto = rotulo.partition(' — ')[0].partition(': ')[0]
+            fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
+            legenda.append(f'<span backColor="{fundo.hexval()}" color="{texto.hexval()}">{escape(curto)}</span>')
+    if legenda:
+        st_legenda = ParagraphStyle('legenda', fontSize=7, leading=9)
+        flow.append(Paragraph('<b>Legenda</b> · ' + ' · '.join(legenda), st_legenda))
+    flow.append(Spacer(1, 6))
     if celulas:
         grade = Table(celulas, colWidths=[91 * mm, 91 * mm])
         grade.setStyle(TableStyle([
diff --git a/app/relatorios/tests/test_furos_pdf_vocabulario.py b/app/relatorios/tests/test_furos_pdf_vocabulario.py
new file mode 100644
--- /dev/null
+++ b/app/relatorios/tests/test_furos_pdf_vocabulario.py
@@ -0,0 +1,78 @@
+from datetime import date, timedelta
+from io import BytesIO
+from types import SimpleNamespace
+from unittest import TestCase
+from unittest.mock import patch
+
+from pypdf import PdfReader
+from reportlab.lib.units import mm
+
+from ponto.status_dia import ROTULO_STATUS, STATUS_DO_DIA
+from relatorios.furos_pdf import _C, _T, gerar_pdf_furos_bytes
+
+
+_INICIO = date(2026, 9, 7)
+_FIM = _INICIO + timedelta(days=6)
+
+
+def _pagina(*cartoes):
+    cards = [
+        {
+            'colab': SimpleNamespace(nome=f'col{indice:02}', matricula_hasner=None, posto_id=None),
+            'telefone': None,
+            'semanas': [[
+                (_INICIO + timedelta(days=dia), estado, dia == 6)
+                for dia, estado in enumerate(estados)
+            ] + [None] * (7 - len(estados))],
+            'nfuro': 0,
+            'furos': [],
+        }
+        for indice, estados in enumerate(cartoes, start=1)
+    ]
+    empresa = SimpleNamespace(razao_social='Empresa teste') [nao verificado]
+    pdf = gerar_pdf_furos_bytes(cards, empresa, _INICIO, _FIM)
+    return PdfReader(BytesIO(pdf)).pages[0]
+
+
+class FurosPdfVocabularioTest(TestCase):
+    def test_paletas_cobrem_o_vocabulario_do_dono(self):
+        for nome, paleta in [('fundo', _C), ('texto', _T)]:
+            with self.subTest(paleta=nome):
+                self.assertSetEqual(set(STATUS_DO_DIA), set(paleta))
+
+    def test_pdf_pinta_fundo_e_numero_dos_dias_com_as_cores_da_grade(self):
+        pagina = _pagina(('ausencia', 'sem_certidao', 'sem_dados', 'escala_suspeita', 'previsto'))
+        # No PDF, rg define a cor de preenchimento usada pelo retângulo (re) e pelo texto (Tj).
+        fundos, numeros = [], {}
+        cores = ['000000']
+        for valores, operador in pagina.get_contents().operations:
+            if operador == b'q':
+                cores.append(cores[-1])
+            elif operador == b'Q':
+                cores.pop()
+            elif operador == b'rg':
+                cores[-1] = ''.join(f'{round(float(canal) * 255):02x}' for canal in valores)
+            elif operador == b're' and abs(float(valores[2]) - 11.5 * mm) < 0.001:
+                fundos.append(cores[-1])
+            elif operador == b'Tj' and str(valores[0]) in {'7', '8', '9', '10', '11'}:
+                numeros[str(valores[0])] = cores[-1]
+
+        self.assertEqual(fundos, ['f3e8ff', 'f1f5f9', 'f8fafc', 'f5f3ff', 'eff6ff'])
+        self.assertEqual(numeros, {
+            '7': '6d28d9', '8': '475569', '9': '94a3b8', '10': '6d28d9', '11': '2563eb',
+        })
+
+    def test_legenda_reune_so_os_estados_presentes_no_topo(self):
+        pagina = _pagina(('ausencia', 'ausencia', 'sem_dados', None), ('sem_certidao',))
+        topo, primeiro_cartao, _ = ' '.join(pagina.extract_text().split()).partition('col01')
+        self.assertTrue(primeiro_cartao)
+        _, legenda, itens = topo.partition('Legenda ·')
+        self.assertTrue(legenda)
+        self.assertCountEqual([item.strip() for item in itens.split('·')], [
+            'Ausencia registrada', 'Situacao do dia nao certificada', 'Sem dados',
+        ])
+
+    def test_legenda_le_a_versao_atual_do_rotulo_do_dono(self):
+        with patch.dict(ROTULO_STATUS, {'ausencia': 'Rótulo de teste & revisão — explicação'}): [nao verificado]
+            texto = _pagina(('ausencia',)).extract_text()
+        self.assertIn('Rótulo de teste & revisão', texto) [nao verificado]
```

### Mutantes independentes sobre a cura

**1. Remove `ausencia` da paleta de fundo.** Na base, a comparação encontra três chaves ausentes e uma excedente em cada paleta. No mutante, ela deve acusar `ausencia` no fundo. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:38) · [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -17,3 +17,3 @@
       'aberto': colors.HexColor('#fefce8'), 'previsto': colors.HexColor('#eff6ff'),
-      'ausencia': colors.HexColor('#f3e8ff'), 'escala_suspeita': colors.HexColor('#f5f3ff'),
+      'escala_suspeita': colors.HexColor('#f5f3ff'),
       'sem_certidao': colors.HexColor('#f1f5f9'),
```

**2. Usa as cores de `sem_dados` em `sem_certidao`.** Na base, o teste de pintura deve encontrar os fundos brancos do fallback. No mutante, deve encontrar `#f8fafc` no dia 8, onde espera `#f1f5f9`. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:60) · [nao verificado] [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -18,3 +18,3 @@
       'ausencia': colors.HexColor('#f3e8ff'), 'escala_suspeita': colors.HexColor('#f5f3ff'),
-      'sem_certidao': colors.HexColor('#f1f5f9'),
+      'sem_certidao': colors.HexColor('#f8fafc'),
       'folga': colors.HexColor('#f8fafc'), 'sem_dados': colors.HexColor('#f8fafc')}
@@ -24,3 +24,3 @@
       'ausencia': colors.HexColor('#6d28d9'), 'escala_suspeita': colors.HexColor('#6d28d9'),
-      'sem_certidao': colors.HexColor('#475569'),
+      'sem_certidao': colors.HexColor('#94a3b8'),
       'folga': colors.HexColor('#64748b'), 'sem_dados': colors.HexColor('#94a3b8')}
```

**3. Inclui `ok` na legenda com o estado ausente dos cartões.** Na base, o teste deve acusar a falta da legenda. No mutante, deve acusar o quarto rótulo. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:65) · [nao verificado] [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -99,3 +99,3 @@
     for estado, rotulo in ROTULO_STATUS.items():
-        if estado in estados:
+        if estado in estados or estado == 'ok':
             curto = rotulo.partition(' — ')[0].partition(': ')[0]
```

**4. Fixa à mão o rótulo de `ausencia`.** Na base e no mutante, o teste deve falhar pela ausência de `Rótulo de teste & revisão` no PDF. [Asserção](/home/ronald/wt-codex-cal-rodape-e-pdf-sem-certidao-114117/app/relatorios/tests/test_furos_pdf_vocabulario.py:75) · [nao verificado] [nao verificado]

```diff
--- a/app/relatorios/furos_pdf.py
+++ b/app/relatorios/furos_pdf.py
@@ -101,2 +101,4 @@
             curto = rotulo.partition(' — ')[0].partition(': ')[0]
+            if estado == 'ausencia':
+                curto = 'Ausencia registrada'
             fundo, texto = _C.get(estado, _FB_BG), _T.get(estado, _FB_TX)
```

## 17/12 11:45 · sessao 9741e5b0f51b · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar a suíte e os REDs | onde: app/chamados/tests/test_rotulo_do_estado_um_nome.py:177

O cartão e os dois detalhes mostram **Falta a sua resposta** ao titular quando o juiz da fila atribui a pendência à pilha `colab`. O cartão reutiliza o lote de créditos que o fio já carregava. Os detalhes consultam os chamados vivos do titular em lote para preservar a atribuição entre o chamado pai e o destino da pergunta. `app/chamados/services/verbos.py:162` `app/chamados/services/fio.py:649` `app/chamados/views.py:212`

Histórico, filtro, painel da justificativa e pauta tardia leem o desfecho da mesma função. A linha do histórico mostra **Encerrado em:** para a data gravada nos quatro estados terminais. O filtro conserva os quatro `value`s e a comparação por `status_local`. `app/chamados/services/verbos.py:177` `app/chamados/templatetags/chamados_tags.py:89` `app/templates/relatorios/historico_chamados.html:130` `app/chamados/models.py:258` `app/relatorios/views.py:800`

| Item | Arquivo | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Cartão e créditos em lote | `app/templates/chamados/partials/_card_atendimento.html:18` `app/chamados/services/fio.py:649` | Rótulo e botão antes e depois da resposta, contagem de consultas com 1 e 5 chamados. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` `:50` `:177` | Titular nas abas Pendências e Solicitações. A fila também usa `creditos_perguntas`. `app/templates/chamados/meu_atendimento.html:127` `:144` `app/chamados/services/verbos.py:35` |
| Detalhe local | `app/templates/chamados/detalhe_local.html:45` | Compara o titular e o gestor com a mesma pergunta pendente. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` | Titular e gestão, conforme a verificação de acesso da view. `app/chamados/views.py:370` |
| Detalhe GLPI | `app/templates/chamados/detalhe.html:38` | Compara o titular e o gestor com GLPI simulado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:201` | Titular e gestão, conforme a verificação de acesso da view. `app/chamados/views.py:225` |
| Fio do colaborador | `app/templates/chamados/fio_colaborador.html:192` | Cobertura anterior do filtro. `app/chamados/tests/test_o137_esmeril_chamado.py:115` | A view exige perfil gestor. O texto atual permanece nessa tela. `app/chamados/views.py:675` |
| Modal do fio | `app/templates/chamados/partials/modal_fio.html:103` | Cobertura anterior do filtro. `app/chamados/tests/test_o137_esmeril_chamado.py:115` | O GET exige perfil gestor e o contexto do fragmento é administrativo. A resposta de recusa da reabertura também pode renderizar esse fragmento. Alcance desse ramo em produção [nao verificado]. `app/chamados/views.py:885` `:1421` `:1428` `app/chamados/services/fio.py:731` |
| Painel de turno | `app/templates/chamados/partials/painel_chamado_turno.html:19` | Cobertura anterior do filtro. `app/chamados/tests/test_o137_esmeril_chamado.py:115` | A view exige perfil gestor. O texto atual permanece nessa tela. `app/chamados/views.py:358` |
| Linha e data do histórico | `app/templates/relatorios/historico_chamados.html:122` `:130` | Rótulo e `title` em todos os estados, com desfecho e data nos quatro terminais. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:79` `:87` | Público com `ver_relatorios`. `app/relatorios/views.py:750` |
| Opções do histórico | `app/templates/relatorios/historico_chamados.html:57` `app/chamados/templatetags/chamados_tags.py:89` | Valores, seleção, distinção dos encerrados e delegação à fonte. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:101` `:113` `:120` `:129` | A busca HTTP lê o código escolhido. `app/relatorios/views.py:800` |
| Painel da justificativa | `app/templates/ponto/partials/painel_justificativa.html:79` | Texto e `title` em todos os estados. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:72` | Público com `ver_justificativas`. `app/ponto/views.py:1741` |
| Pauta tardia | `app/chamados/services/resposta_tardia.py:64` | Frase entregue à escrita da pauta em cada terminal. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:140` | DP, destinatário explícito da pauta. `app/chamados/services/resposta_tardia.py:66` |

O `rg` retornou zero usos de `get_status_local_display` fora dos testes. Entre os selos anteriores, a cobrança encontrada de `Fechado` pertence ao seletor de movimento, e a cobertura de `Com o DP` testa o filtro sem indicação de pendência. `app/chamados/tests/test_bo_rotulo_encerrado.py:95` `app/chamados/tests/test_o137_esmeril_chamado.py:122` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:95`

Conferi a base `978660ecebc649498aaaa3fa44f8573644f6ea6d`, a sintaxe dos seis arquivos Python, `git diff --check` e a aplicabilidade individual dos 15 patches. O contrato de status passou isolado e acusou M12 na linha esperada. O Python local retornou `ModuleNotFoundError: No module named 'django.test'`. Renderização Django, igualdade da contagem de consultas e demais REDs [nao verificado]. A certificação cabe ao Code e ao opus. `app/requirements.txt:13` `app/chamados/tests/test_contract_status_literal.py:50` `app/chamados/templatetags/chamados_tags.py:94`

### Mutantes independentes sobre a candidata

- **M1–M3** repõem o rótulo cru no cartão, no painel e na linha do histórico. O RED esperado é a divergência no texto do `span`, com o `title` preservado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:44` `:72` `:79`
- **M4–M7** repõem as opções antigas, apagam o sufixo dos terminais, repõem o texto cru da pauta e retiram `fechado`. Os REDs esperados são texto de opção divergente, terminais indistintos, frase sem desfecho e lista incompleta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:101` `:113` `:120` `:140`
- **M8–M10** ignoram a pendência no cartão, escondem o desfecho da linha e repõem `Resolvido:`. Os REDs esperados são o rótulo divergente junto de **Enviar resposta**, a ausência do sufixo e a ausência de **Encerrado em:**. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:50` `:87`
- **M11–M12** copiam as opções corretas e repõem a tupla literal. O primeiro perde a resposta simulada da fonte. O segundo foi detectado pelo contrato isolado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:129` `app/chamados/tests/test_contract_status_literal.py:50`
- **M13–M15** consultam os créditos por cartão e ignoram a pendência em cada detalhe. Os REDs esperados são a diferença na contagem de consultas e o texto divergente para o titular em cada rota. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:177` `:201`

```diff
# M1
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -21,7 +21,7 @@
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
         {% elif chamado.status_local == 'resolvido' %}background:#dbeafe;color:#1e40af;
         {% else %}background:#f1f5f9;color:#64748b;{% endif %}">
-        {{ esp.0 }}
+        {{ chamado.get_status_local_display }}
       </span>
       {% endwith %}
     </div>
# M2
--- a/app/templates/ponto/partials/painel_justificativa.html
+++ b/app/templates/ponto/partials/painel_justificativa.html
@@ -77,7 +77,7 @@
     <div style="background:#f0f6ff;border-radius:8px;padding:10px 12px;margin-bottom:12px;font-size:12px;">
       <div style="font-weight:600;color:#0f172a;">Chamado #{{ chamado.pk }} — {{ chamado.assunto|default:chamado.titulo }}</div>
       {% with esp=chamado.status_local|estado_no_registro %}
-      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ esp.0 }}</span> · {{ chamado.get_urgencia_display }}</div>
+      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ chamado.get_status_local_display }}</span> · {{ chamado.get_urgencia_display }}</div>
       {% endwith %}
       <a href="{% url 'chamados:painel_gestao' %}?colab={{ colab.pk }}" target="_blank"
          style="font-size:11px;color:#0078d4;text-decoration:none;display:inline-block;margin-top:6px;">
# M3
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -120,7 +120,7 @@
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
               {% with esp=c.status_local|estado_no_registro %}
-              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
+              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ c.get_status_local_display }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
             </div>
# M4
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -54,10 +54,10 @@
         <label style="font-size:11px;color:#64748b;font-weight:600;display:block;margin-bottom:4px;">Status</label>
         <select name="status" style="width:100%;padding:6px 10px;border-radius:8px;border:1px solid #e2e8f0;font-size:12px;background:white;">
           <option value="">Todos</option>
-          {% opcoes_status_historico as opcoes_status %}
-          {% for status, texto in opcoes_status %}
-            <option value="{{ status }}" {% if f_status == status %}selected{% endif %}>{{ texto }}</option>
-          {% endfor %}
+          <option value="aberto"     {% if f_status == 'aberto' %}selected{% endif %}>Aberto</option>
+          <option value="em_analise" {% if f_status == 'em_analise' %}selected{% endif %}>Em análise</option>
+          <option value="resolvido"  {% if f_status == 'resolvido' %}selected{% endif %}>Resolvido</option>
+          <option value="fechado"    {% if f_status == 'fechado' %}selected{% endif %}>Fechado</option>
         </select>
       </div>
 
# M5
--- a/app/chamados/services/verbos.py
+++ b/app/chamados/services/verbos.py
@@ -178,8 +178,6 @@
     """No registro, o desfecho terminal também aparece no texto visível."""
     st = (status_local or '').strip()
     texto, title = rotulo_para_pessoa(st)
-    if st in TERMINAIS:
-        texto = f'{texto} · {title.split(maxsplit=1)[0]}'
     return texto, title
 
 
# M6
--- a/app/chamados/services/resposta_tardia.py
+++ b/app/chamados/services/resposta_tardia.py
@@ -61,7 +61,7 @@
         from chamados.services.verbos import rotulo_de_registro
         from pautas.services import escrever
         autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-        rotulo, _ = rotulo_de_registro(chamado.status_local)
+        rotulo = chamado.get_status_local_display()
         rotulo = rotulo[:1].lower() + rotulo[1:]
         pauta = escrever(
             autor_user=autor, destinatario_departamento='dp', ancora_tipo='chamado', ancora_id=str(chamado.pk),
# M7
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -91,7 +91,7 @@
     from chamados.catalogo.motor import COBRANCA, ENCERRADOS
     from chamados.services.verbos import rotulo_de_registro
 
-    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS]
+    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS[:-1]]
 
 
 @register.simple_tag
# M8
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -15,7 +15,7 @@
     {% if chamado.disputa_obj %}background:{% cor_disputa chamado.disputa_obj.pk cor_disputas_map 'fundo' chamado.disputa_obj.aberta %};{% endif %}">
     <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;">
       <span style="font-size:10px;font-weight:700;color:#64748b;text-transform:uppercase;letter-spacing:.03em;margin-right:4px;">{{ chamado|rotulo }}</span><span style="font-size:12px;font-weight:600;color:#0f172a;">{{ chamado.assunto|default:chamado.titulo|truncatechars:60 }}</span>
-      {% with esp=chamado|espera %}
+      {% with esp=chamado.status_local|espera %}
       <span title="{{ esp.1 }}" style="font-size:10px;padding:2px 8px;border-radius:999px;font-weight:600;
         {% if chamado.status_local == 'aberto' %}background:#dcfce7;color:#166534;
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
# M9
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -119,7 +119,7 @@
             <div style="font-size:13px;font-weight:700;color:#0f172a;">#{{ c.pk }} — {{ c.assunto|default:c.titulo|default:"(sem assunto)" }}</div>
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
-              {% with esp=c.status_local|estado_no_registro %}
+              {% with esp=c.status_local|espera %}
               <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
# M10
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -127,7 +127,7 @@
           </div>
           <div style="font-size:11px;color:#64748b;text-align:right;">
             Criado: {{ c.criado_em|date:"d/m/Y H:i" }}<br>
-            {% if c.resolvido_em %}Encerrado em: {{ c.resolvido_em|date:"d/m/Y H:i" }}{% endif %}
+            {% if c.resolvido_em %}Resolvido: {{ c.resolvido_em|date:"d/m/Y H:i" }}{% endif %}
           </div>
         </div>
 
# M11
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -88,10 +88,12 @@
 @register.simple_tag
 def opcoes_status_historico():
     """Lista os filtros do histórico com os rótulos da própria listagem."""
-    from chamados.catalogo.motor import COBRANCA, ENCERRADOS
-    from chamados.services.verbos import rotulo_de_registro
-
-    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS]
+    return [
+        ('aberto', 'Com o DP'),
+        ('em_analise', 'Em apuracao'),
+        ('resolvido', 'Encerrado · Resolvido'),
+        ('fechado', 'Encerrado · Fechado'),
+    ]
 
 
 @register.simple_tag
# M12
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -91,7 +91,7 @@
     from chamados.catalogo.motor import COBRANCA, ENCERRADOS
     from chamados.services.verbos import rotulo_de_registro
 
-    return [(status, rotulo_de_registro(status)[0]) for status in COBRANCA + ENCERRADOS]
+    return [(status, rotulo_de_registro(status)[0]) for status in ('aberto', 'em_analise', 'resolvido', 'fechado')]
 
 
 @register.simple_tag
# M13
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -649,7 +649,7 @@
         _resp, _viva = _cred(_vivos)
         if so_janela:
             for ch in chamados:
-                ch.bola_com_a_pessoa = bola_com_a_pessoa(ch, _resp, _viva)
+                ch.bola_com_a_pessoa = bola_com_a_pessoa(ch, *_cred(_vivos.filter(pk=ch.pk)))
         # HX-PAI-MUDO: mapa pai-de-disputa -> filhos VIVOS que estao na lista.
         from chamados.models import PerguntaDisputa as _PD
         _vivo_ids = {c.id for c in _vivos}
# M14
--- a/app/templates/chamados/detalhe_local.html
+++ b/app/templates/chamados/detalhe_local.html
@@ -42,7 +42,7 @@
       {% endif %}
     </div>
     <div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px;flex-shrink:0;">
-      {% with esp=chamado|espera %}
+      {% with esp=chamado.status_local|espera %}
       {% if chamado.status_local == "aberto" %}
         <span title="{{ esp.1 }}" class="hx-badge" style="background:#dcfce7;color:#166534;">{{ esp.0 }}</span>
       {% elif chamado.status_local == "em_analise" %}
# M15
--- a/app/templates/chamados/detalhe.html
+++ b/app/templates/chamados/detalhe.html
@@ -35,7 +35,7 @@
       {% endif %}
     </div>
     <div style="display:flex;flex-direction:column;align-items:flex-end;gap:4px;flex-shrink:0;">
-      {% with esp=chamado|espera %}
+      {% with esp=chamado.status_local|espera %}
       {% if chamado.status_local == "aberto" %}
         <span title="{{ esp.1 }}" class="hx-badge" style="background:#dcfce7;color:#166534;">{{ esp.0 }}</span>
       {% elif chamado.status_local == "em_analise" %}
```

## 17/12 11:45 · sessao 36cd5626fe23 · A4-HISTORICO-UMA-ESPERA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: encaminhar c1 para revisão | onde: app/ponto/services/dia_decidido.py:675

## BLOQUEIO

Nenhum no recorte verificado. A mudança de produção do diff troca a montagem do rótulo apenas para lançamentos abertos. Os quatro arquivos da cópia conferem com os blobs do diff anexado. O hash do commit inteiro fica [nao verificado], pois a cópia é entregue por `git archive`. `app/ponto/services/dia_decidido.py:671`, `bin/codex_pergunta.sh:34`

**Quem escreve e quem lê.** `do_dia` passa `ESPERA[status]` ao compositor. `linha_do_tempo` passa a mesma espera, com `get_status_display()` como fallback. `palavra_do_dia` lê `espera` só no ramo `PENDENTE` e junta o nome do tipo à frase recebida. A chamada direta sem `espera` continua coberta pelo teste da frase padrão. O significado da espera é o mesmo nos dois caminhos. O veredito do dia continua descrevendo o dia, inclusive `TRABALHOU` com pedido pendente. O veredito da linha do tempo descreve o lançamento. `app/ponto/services/dia_decidido.py:259`, `app/ponto/services/dia_decidido.py:476`, `app/ponto/services/dia_decidido.py:500`, `app/ponto/services/dia_decidido.py:675`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:146`

| Saída | Como lê |
|---|---|
| Histórico do drawer e lightbox | A view passa as linhas prontas. O template imprime `h.rotulo` na linha e acrescenta a data no título. O JS atribui o título a `textContent`. `app/ponto/views.py:2104`, `app/templates/ponto/partials/painel_ausencia.html:198`, `app/templates/ponto/partials/painel_ausencia.html:228`, `app/templates/core/_drawer_generico.html:65` |
| Prévia, “Documentos faltando” e CSV | Os três imprimem o rótulo pronto. `status` viaja em coluna própria. Os abertos aparecem com `status=todos`. `app/templates/relatorios/atestados_lote.html:79`, `app/templates/relatorios/atestados_lote.html:94`, `app/ponto/services/atestados_lote.py:128`, `app/relatorios/views.py:380` |
| Espelho, cartão PDF e API do app | Leem `palavra_dia` produzida pelo caminho de `do_dia`. O lote oferece CSV e ZIP. O botão PDF do drawer leva ao histórico anual descrito na fila. `app/ponto/services/espelho.py:327`, `app/relatorios/pdf_espelho.py:625`, `app/api/views.py:1374`, `app/relatorios/views.py:385`, `app/ponto/views.py:2125` |

A busca local examina as linhas da lista de ausências, que têm tipo, efeito e status próprios. O lote filtra por datas, tipo e status. A cor vem do veredito, a exclusão de filhas usa `documento_referencia` e a resolução de nomes duplicados no ZIP usa o nome do arquivo. Nesses leitores, nenhum filtro, regex, cor ou dedupe depende do parêntese antigo. As duas asserções exatas do texto anterior eram os selos históricos invertidos pelo diff. Leitor de e-mail e consumidor externo do CSV [nao verificado]. `app/templates/ponto/ausencias.html:97`, `app/templates/ponto/ausencias.html:160`, `app/static/js/hasner-filter.js:37`, `app/ponto/services/atestados_lote.py:57`, `app/ponto/services/atestados_lote.py:150`, `app/ponto/services/dia_decidido.py:654`, `app/ponto/services/dia_decidido.py:674`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`

**Matriz e fechados.** Os 17 tipos da semente têm os 136 casos cobertos, dois estados × com ou sem anexo × 0 ou 90 minutos. A frase segue o estado gravado e preserva minutos e anexo como campos. `Exame (tr.)` chega inteiro como rótulo curto. O fallback está coberto removendo `ESPERA` no teste, pois hoje as duas entradas de `ABERTAS` estão no mapa. `do_dia` mantém acesso estrito ao mapa. Aprovadas e rejeitadas passam pelo cartão da base porque os dois vereditos coincidem e a troca de rótulo fica fora desse caminho. R5 fixa `Atestado (abonado)` e `Atestado rejeitado, sem anexo`, com suas cores. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:106`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:127`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:140`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:148`, `app/ponto/services/ausencia.py:1030`, `app/ponto/services/dia_decidido.py:146`, `app/ponto/services/dia_decidido.py:481`, `app/ponto/services/dia_decidido.py:508`, `app/ponto/services/dia_decidido.py:671`

**RED e selos.** O anexo registra 124 testes verdes e os cinco mutantes mortos. As falhas listadas batem com as asserções na árvore. Tracebacks integrais e execução independente [nao verificado]. `x_9_red.txt:1`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:112`

| Mutante | O que faz o teste falhar | [nao verificado]
|---|---|
| M1 | Volta a frase dupla. Caem as duas matrizes, a linha e o título no drawer e as duas saídas da prévia mais o CSV. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:146`, `app/relatorios/tests/test_atestados_lote_tela.py:184` |
| M2 | O mapa copiado ignora as duas sentinelas e continua respondendo quando o mapa real é esvaziado. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:131`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:142` |
| M3 | A espera pelo documento vira espera pelo DP. A matriz, o drawer e o lote cobram a diferença. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:141`, `app/relatorios/tests/test_atestados_lote_tela.py:157` |
| M4 | O corte volta a reduzir `Exame (tr.)` a `Exame`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:137` |
| M5 | O rejeitado perde `rejeitado, sem anexo`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:159` |

O dublê entrega o queryset já ordenado e filtrado, fixa `tipo_real` e usa a semente como catálogo. O drawer passa pela rota com ORM real, duas raízes e uma filha, usando storage em memória e um cabeçalho PNG. Isso cobre o HTML entregue, inclusive as URLs e os títulos. Serviço real de arquivos, renderização da imagem e catálogo de produção [nao verificado]. A antiga asserção direta de `PENDENTE` sobre `aguardando_documento` persistido perdeu a equivalente no ORM. A matriz ainda cobra o valor diretamente, o drawer cobra as duas linhas amarelas e o selo de ORM para `aguardando_decisao` continua. A cardinalidade da asserção antiga segue coberta pelo desempacotamento unitário e pela contagem no drawer. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:86` (base, diff anexado), `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:84`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:100`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:111`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:120`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:136`, `app/ponto/tests/test_linha_do_tempo.py:86`

## FILA

1. **Nome completo do cadastro.** A composição preserva o nome que recebe do catálogo. O catálogo ainda encurta nomes cadastrados a 12 caracteres e usa `Licença` tanto para maternidade quanto para paternidade. O parêntese além do limite continua sujeito a corte. `app/ponto/catalogo/ausencias.py:132`, `app/ponto/catalogo/ausencias.py:175`, `app/ponto/services/dia_decidido.py:249`
2. **PDF do rodapé.** O componente L9 está correto, mas o destino é uma tela HTML com consulta anual própria, só de aprovadas. O selo cobra a URL e a classe `hx-btn`. O formato prometido fica fora da asserção. `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:3100`, `app/ponto/views.py:3145`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:137`
3. **L7 no bloco de decisão.** O drawer ainda escreve “Aguardando o documento” diretamente no template. A ação de aprovar é condicionada por `a.pode_aprovar`. `app/docs/LEIS-UI.md:77`, `app/templates/ponto/partials/painel_ausencia.html:322`, `app/templates/ponto/partials/painel_ausencia.html:341`, `app/ponto/models.py:745`
4. **Push ao DP.** O aviso ainda escreve “Aguarda validacao do DP.” fixo, inclusive quando o lançamento recém-criado aguarda documento. A API chama o aviso após a criação, e o corpo ignora o estado que a criação atribuiu. `app/api/views.py:1792`, `app/api/views.py:1827`, `app/ponto/services/ausencia.py:591`, `app/ponto/services/ausencia.py:945`, `app/ponto/services/ausencia.py:1060`
5. **L10 no histórico anual.** O alerta da tela vinculada pelo botão PDF ainda imprime `🚨`. `app/docs/LEIS-UI.md:120`, `app/templates/ponto/historico_atestados.html:12`

No recorte alterado, L1 segue contando as mesmas linhas e L2 segue com um compositor. `rotulo`/`situacao` serve à exibição, `status` guarda o estado e `veredito` fornece a classe da linha. A troca preserva essa divisão. A contagem de 21 lançamentos de 12 pessoas fica [nao verificado] com o material recebido. `app/ponto/services/dia_decidido.py:675`, `app/ponto/services/dia_decidido.py:691`, `app/ponto/services/atestados_lote.py:76`, `app/ponto/services/atestados_lote.py:128`

## 17/12 11:42 · sessao 2739b720599c · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code validar suíte, REDs e mutantes | onde: app/ponto/tests/test_folha_online_defasagem.py:1029, app/chamados/tests/test_e4c_f5_duble_conforme.py:40

- A segunda aprovação agora exige `EstadoDaAusenciaMudou`. O teste compara a foto gravada da competência 10 e relê o atestado para conferir o status `aprovada` e os mesmos carimbos. [test_folha_online_defasagem.py:1024](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/tests/test_folha_online_defasagem.py:1024) [nao verificado]
- O AST confirmou a conta **122 da `main` + 1 do S128 + 4 da c93 = 127**, com todos os asserts da `main` preservados. Os quatro do DRY conferem o `atomic` interno, a saída `-> resolvido`, o rollback e o estado final `fechado`. [S128:409](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/chamados/tests/test_e4b_classe_e_memoria.py:409) · [DRY:780](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/chamados/tests/test_e4b_classe_e_memoria.py:780)
- Na busca por repetições, o Lote 7 já cobra a recusa da segunda aprovação simples e aceita repetir a edição de período, que tem regra própria. Nenhuma outra expectativa incompatível apareceu no recorte revisado. [Lote 7:389](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:389) · [Lote 7:405](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:405) · [ausencia.py:1202](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/services/ausencia.py:1202)

Na checagem isolada, o teste antigo recebeu a exceção do anexo. Admitir `aprovada` entre as origens da aprovação simples fez o novo `assertRaises` falhar. O selo passou com 127, reproduziu `127 != 123` com o valor antigo e falhou com `126 != 127` ao apagar, um por vez, cada um dos quatro asserts. As checagens rodaram em memória. Suíte com banco [nao verificado]. [ausencia.py:1215](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/ponto/services/ausencia.py:1215) · [test_e4c_f5_duble_conforme.py:93](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-113905/app/chamados/tests/test_e4c_f5_duble_conforme.py:93) [nao verificado]

## 17/12 11:41 · sessao 6b2dd25ea99e · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o RED | onde: app/chamados/tests/test_desligado_porta_do_chamado.py:282

Após a readmissão, o repasse de um chamado pelo mesmo marco do mesmo dia passa pelas guardas porque o dia está sem ausência de cobertura e a disputa nova ainda está sem perguntas. `PerguntaDisputa.abrir` busca o fato em todas as disputas do colaborador e devolve a pergunta antiga encerrada pelo desligamento. [Reativação](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/colaboradores/services/desligamento.py:308), [guarda de ausência](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/materializacao.py:83), [dedup da disputa](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/disputa_emissao.py:1542), [busca pelo fato](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/models.py:3394), [retorno da pergunta antiga](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/models.py:3580).

O teste usa desligamento, reativação e repasse reais, com datas fixas. Cobra que a disputa nova fique sem perguntas e que o chamado continue `aberto`. [Teste](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/tests/test_desligado_porta_do_chamado.py:282). [nao verificado]

O mutante `x_i14` troca o retorno por `return motivos, True`. Com isso, o repasse chama `analisar()` e a asserção final recebe `em_analise` onde espera `aberto`. [Mutação](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/disputa_emissao.py:922), [repasse por ata](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/services/disputa_emissao.py:1295), [asserção](/home/ronald/wt-codex-desligado-porta-do-chamado-113710/app/chamados/tests/test_desligado_porta_do_chamado.py:336).

Sintaxe validada. Execução do teste com banco, RED e ocorrência em produção [nao verificado]. [nao verificado]

## 17/12 11:40 · sessao 273e8dd846bf · AVAIS-1712 · leitura · origem=Code

RESUMO: achado | proximo: BACKFILL-ATO-DO-DIA-REABRIR, PILHA-DA-BATIDA-RECALCULO-INLINE, ANEXO-ORFAO-REABRIR-SOB-ATOMIC (provisórios) | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94, app/ponto/registro_batida.py:228, app/ponto/signals.py:183

**Vagas liberadas [nao verificado].** O x_2 recebido termina no meio de um caminho e o x_3 não consta do dado recebido. A ordem abaixo é a das linhas vivas do x_1 entre as candidatas analisadas. A ausência de colisões, a ordem definitiva das dez e as travas que dependem dos anexos faltantes ficam [nao verificado].

### Dez candidatas para triagem

A PARADA 3 pede colaboradores e dias afetados. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. As estimativas e os REDs abaixo são propostas. A mão considera os arquivos de mudança propostos e precisa ser confirmada no diff. `CLAUDE.md:159–160,233–238` · `bin/mao_unica.py:220–237` · [nao verificado]

| Linha viva e defeito | Origem, leitores e padrão | RED pela regra, tamanho e falta |
|---|---|---|
| **786 · BACKFILL-ATO-DO-DIA-REABRIR.** O comando pode planejar uma reabertura apesar de a tarefa oferecer Responder, e calcula a reabertura sem o instante da rodada. O x_1 registra 911 com Responder e 716 recusas, sem total de pessoas distintas. `x_1_obras_sem_palavra_de_fecho.txt:786` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–100,213–226` · `app/chamados/services/tarefa_do_dia.py:790–815` | Origem em `ato_do_dia` e `_rodar`, no comando manual. Leitores são o plano e o executor. Dá para reaproveitar a tarefa e passar o mesmo instante no comando. Relógio da borda, mão dupla se a mudança ficar no comando e no teste. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–100,213–226` · `app/docs/GLOSSARIO.md:20` | RED com Responder acessível e recusa registrada como diagnóstico, sem entrar nos atos de reabertura. Pequena. **Sonda `reabrir_com_responder`** — contar pessoas, dias e recusas em `ato_do_dia`, cruzando com `tarefa_do_dia` no mesmo instante. `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–106` · [nao verificado] |
| **818 · PILHA-DA-BATIDA-RECALCULO-INLINE.** A batida registra um `on_commit` que ainda executa o recálculo no processo da requisição. O x_1 registra 234–258 consultas e cerca de 250–320 ms por batida na medida anterior. `x_1_obras_sem_palavra_de_fecho.txt:818` · `app/ponto/registro_batida.py:221–229,254–262` · `app/ponto/services/fechamento.py:2178–2216` | Origem na fronteira `registrar_batida` → `recalcular_por_evento`. O app chama a primeira e o callback chama `recalcular_fechamento_mes`. Transactional Outbox, mão única. `app/api/views.py:660` · `app/ponto/services/fechamento.py:2195–2196` · `app/docs/PLANO-PADROES.md:10` | RED em que o commit confirma a batida, o recálculo fica a cargo do consumidor e uma reentrega não duplica o efeito. Média. **Dossiê** — medir latência, consultas e pessoas por `registrar_batida` e pelo `_rodar` real de `recalcular_por_evento`, e conferir a fronteira com FOLHA-ONLINE. `app/docs/BACKLOG.md:2613` · `app/ponto/tests/test_selo_chokepoint_escrita.py:301–305` · [nao verificado] |
| **901 e 906 · ANEXO-ORFAO-REABRIR-SOB-ATOMIC / LOTE7-ATOMIC-ENGOLIR-SEM-SAVEPOINT.** O mesmo receiver pode capturar erro SQL sem isolar a transação da reabertura, da decisão ou do cancelamento de férias. `app/ponto/signals.py:97–114,151–164,179–183` · `app/ponto/services/ausencia.py:301–317,1194–1198,1484–1509,1669–1683` | Uma fatia na origem, `_cartorio_post_save_ausencia`, que já dispõe do isolamento opcional em `_julgar_dias`. Leitores do efeito são o cartório e as portas de ausência e férias. Invariante no escritor, mão única. `app/ponto/signals.py:97–114,179–183` · `app/ponto/views.py:86–89` · `app/ferias/services.py:700` · `app/docs/PLANO-PADROES.md:49` | RED de falha SQL no receiver para cada uma das três portas, com o ato principal consistente após a falha. Pequena. **Dossiê** — contar atos, colaboradores e dias que chegam a `_cartorio_post_save_ausencia`, e apurar falhas atribuíveis a `_julgar_dias`. A incidência não consta do dado. `app/ponto/signals.py:97–114,179–183` · [nao verificado] |
| **907 · LOTE7-RELOGIO-LINHA-SEM-FIM.** Uma ausência de dia único com `data_fim=None` pode consultar relógio e fechamento, embora o juiz devolva apenas aquele dia. `app/ponto/services/ausencia.py:180–189,221–233` · `app/ponto/turnos.py:2922–2933` | Origem em `_acordar_projecao`. A decisão de ausência e o cancelamento de férias passam por ela. Juiz único e relógio da borda, mão única. `app/ponto/services/ausencia.py:1283–1286,1693–1695` · `app/docs/GLOSSARIO.md:12,20` | RED com o mesmo dia invalidado e zero consultas ao teto no caso de dia único, mantendo a cobertura da ausência realmente aberta. Pequena. **Sonda `teto_sem_alcance`** — contar pessoas, dias e consultas dispensáveis pelo insumo de `_insumo_da_folha` e pela resposta de `dias_da_ausencia`. `app/ponto/services/ausencia.py:164,221–233` · `app/ponto/turnos.py:2922–2933` · [nao verificado] |
| **1057 · BUGPAR103-PAUTA-RELE-A-LINHA.** Após a recusa da porta, a Pauta DP calcula a competência com a instância lida antes do ato. `app/chamados/management/commands/bug_par_103.py:54,110–128` | Origem na emissão da Pauta do próprio comando. O leitor é o DP, e a fonte continua sendo `competencia_do_fato` sobre a linha relida. Fonte única, mão dupla se restrita à saída do comando e ao teste. `app/chamados/management/commands/bug_par_103.py:118–128` · `app/docs/GLOSSARIO.md:11` | RED com mudança de competência entre a seleção e a recusa, exigindo da Pauta o valor relido. Pequena. **Sonda `pauta_k6_foto_x_releitura`** — contar divergências, pessoas e dias comparando `competencia_do_fato` na foto e na releitura, pelo caminho de diagnóstico, sem `--apply`. `app/chamados/management/commands/bug_par_103.py:54–58,87–95,118–128` · [nao verificado] |
| **1129 · REVERTER-REGEN-TRIESTADO.** A reversão transforma DNA sem marcos em `trabalha=False`, perdendo a distinção quando o valor anterior era `None`. `app/ponto/portas/celula.py:923–925,939–945` | Origem em `reverter_regeneracao_dia`. Leitores são a célula restaurada e os consumidores do evento. Célula soberana e estado explícito, mão única. `app/ponto/portas/celula.py:939–948` · `app/docs/GLOSSARIO.md:11,34` | RED de reversão que restaura `None` e preserva `False` no controle de folga. Média. **Dossiê** — verificar quantos valores anteriores são recuperáveis e se a fatia cabe na célula de competência aberta sem mudança de dado de escala ou vínculo. A guarda e sua exceção estão na porta. `app/ponto/portas/celula.py:914–928` · [nao verificado] |
| **1162 · VETO-IMPRESSAO-NUNCA-BATEU.** O ramo sem batida pula a lavra com hash igual mesmo quando só muda o veto, que ficou fora da impressão. `app/ponto/services/cartorio.py:1417–1429,1474–1486,1631–1637` | Origem na impressão do ramo `nunca_bateu`. O leitor é o portão de idempotência do cartório. Cabe testar com o juiz já usado no ramo normal. Fonte única, mão única. `app/ponto/services/cartorio.py:1549–1557` · `app/ponto/services/furos_vetados.py:21,30` · `app/docs/GLOSSARIO.md:11` | RED com dois julgamentos em competência aberta, insumos iguais e veto diferente. Pequena. **Sonda `veto_nb_sem_relavra`** — contar pessoas e dias em que `motivo_do_veto` varia e `impressao_insumos` do ramo permanece igual, distinguindo mudança de veredito de mudança só de hash. `app/ponto/services/cartorio.py:500,1474–1486` · `app/ponto/services/furos_vetados.py:30` · [nao verificado] |
| **1186 · CAL-CUSTO-NO-MAPA-DE-FUROS.** O mapa carrega a frota uma vez para o status e volta a montar uma carga por cartão. O `~750` do x_1 é estimativa. `x_1_obras_sem_palavra_de_fecho.txt:1186` · `app/relatorios/furos.py:144–149,184–188` · `app/colaboradores/services/calendario.py:350–355` | Origem em `dataset_furos`, na alimentação de `contexto_calendario`. Leitores são tela e PDF. Projeção pela mesma fonte, mão única se a mudança alcançar `CargaDaJanela`; mão dupla se ficar no relatório e no serviço de calendário. `app/relatorios/views.py:1603–1625` · `app/docs/PLANO-PADROES.md:55–57` · `bin/mao_unica.py:22–28` | RED com vários cartões, mesmos estados e teto de consultas que morda a carga repetida. Média. **Sonda `carga_por_cartao`** — contar pessoas, cartões e consultas de `dataset_furos` nos modos padrão e Todos. `app/relatorios/furos.py:122,144–188` · [nao verificado] |
| **1189 · CAL-RODAPE-E-PDF-SEM-CERTIDAO.** O rodapé já conta `sem_certidao`; o PDF ainda desenha o estado com a aparência genérica. `app/colaboradores/services/calendario.py:914–918` · `app/templates/colaboradores/partials/_calendario_grade.html:208–210` · `app/relatorios/furos_pdf.py:10–21,53–57` | Saldo em `_card_flow`; o PDF já recebe o status do mesmo calendário. Fonte única para a apresentação, mão dupla. `app/relatorios/views.py:1611–1625` · `app/relatorios/furos_pdf.py:25–57` · `app/docs/GLOSSARIO.md:11` | RED com `sem_certidao` distinguível de `sem_dados` no PDF, sem alterar as contagens. Pequena. **Sonda `pdf_sem_certidao`** — contar pessoas e dias desse estado nos cartões de `dataset_furos` que a rota entrega ao PDF. `app/relatorios/furos.py:146–165` · `app/relatorios/views.py:1611–1625` · [nao verificado] |
| **1341 · BO-PILULA-DISSONANTE-FALLBACK.** Se a leitura do placar e o cálculo ao vivo falham, a navbar rotula o total da fila como “pra decidir”. `app/core/context_processors.py:78–93` · `app/chamados/services/painel.py:158–175` · `app/templates/base.html:173` | Origem em `navbar_context` → `_badge_staff`. A navbar é a leitora e `exige_o_admin(particionar_verbos(...))` já dá o significado esperado. Fonte única, mão dupla. `app/core/context_processors.py:59,87–93,154–156` · `app/chamados/services/verbos.py:25–30` · `app/docs/GLOSSARIO.md:11` | RED com falha nas duas fontes e totais diferentes, em que o badge não usa a fila como número de decisões. Pequena. **Sonda `badge_fallback_diverge`** — contar ocorrências do ramo e pessoas e dias nos conjuntos divergentes, comparando `qs_na_fila` com `particionar_verbos` e `exige_o_admin`. O dado não traz a frequência desse ramo. `app/core/context_processors.py:85–93` · `x_1_obras_sem_palavra_de_fecho.txt:1341` · [nao verificado] |

Na frente dessas candidatas, a **746** já cruza `fora_da_folha.py` com o primeiro bloco do x_2, e a **781** espera lei. A **795** traz chaves residuais e prosa em comentário, sem efeito demonstrado. Nas **862–864**, há texto fixo, lacuna de teste e docstring divergente, sem defeito de execução demonstrado para ocupar vaga. `app/docs/BACKLOG.md:746,781,795,862–864` · `x_2_em_voo.txt:1–6` · `app/colaboradores/services/calendario.py:854–856` · `app/templates/colaboradores/partials/_calendario_grade.html:125–126` · `app/templates/core/_dialogo.html:159` · `app/escala/tests/test_editor_calendario_tres_grades.py:17` · [nao verificado]

### Fechar a linha

| Linha viva | Prova na cópia |
|---|---|
| **770 · RC1-3-FRACAO-14** | O texto já diz “ao menos uma com 14 dias ou mais”. `app/templates/ferias/agendar.html:10` |
| **810 · LANCAR-AUSENCIA-AFASTA-DESLIGADO** | O POST procura o colaborador na mesma lista da tela e recusa antes de lançar. `app/ponto/views.py:2605–2610` |
| **826 · TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA** | A grade inclui domingo e é exibida no 6x1. O POST passa os horários por dia à porta, que os grava no tipo. `app/templates/escala/wizard_tipo_escala.html:229–234,274–285` · `app/escala/views_wizard.py:53–59,98–109` · `app/escala/services/cadastro_tipo.py:267–269` |
| **860 · BUG-PAR-F6-EXPORTADO** | A guarda da escrita cobre `aprovado` e `exportado` no mesmo ramo. Baixa da cura funcional, com a lacuna de selo específico já anotada. `app/ponto/registro_batida.py:205–210` · `app/ponto/janelas.py:96–104` · `app/docs/BACKLOG.md:860` |
| **948 · TRAVA-COLAB-X-DISPUTA** | A retratação pega a ordem antes do ato. A porta trava Colaborador, Disputa, Chamado e Pergunta nessa sequência. `app/chamados/reconciliador.py:570–580` · `app/chamados/models.py:3201–3229` |
| **1013 · E4CAL-P3-ULTIMO-RECURSO-ENGOLE** | A exceção marca a oferta como desconhecida, o campo publicado fica `None` e a grade só oferece a ação quando ele é verdadeiro. `app/colaboradores/services/calendario.py:612–614,889–896` · `app/templates/colaboradores/partials/_calendario_grade.html:149` |
| **1014 · E4CAL-P3-CENSO-HOJE-PORTA-CURTA** | O censo exige que `hoje` corresponda a `agora` e usa esse instante na carga que alimenta `porta_da_tarefa`. `app/chamados/services/vigia_fio.py:296–315,385–391` |
| **1048 · LENVIVOS-CHAVE-DO-DIA** | Emissor, cartório e comando supra já chaveiam por `dia_do_fato(..., fortes=True)`. `app/ponto/management/commands/emitir_furo_retroativo.py:75–82` · `app/ponto/services/cartorio.py:155` · `app/ponto/management/commands/supra_juiz.py:167` |
| **1096 · CODS-DO-ATO** | O cartório tira `cods` do lote na entrada do ato e só agrega os códigos do ato na saída. Há selo de regressão para dois colaboradores. `app/ponto/services/cartorio.py:1052,1255–1262` · `app/ponto/tests/test_cods_do_ato.py:5,105` |
| **1172 · DIAS-ENCERRADOS-CHAVE-DO-CARTORIO** | O mapa com chave composta fica no encerramento. `turnos_do_colab` recebe a janela sem esse mapa, e o selo compara as duas portas com células fornecidas. `app/ponto/turnos.py:2094–2124` · `app/ponto/tests/test_c1_dias_encerrados.py:53–77` |
| **1187 · CAL-DOIS-RELOGIOS** | `contexto_calendario` resolve `agora` uma vez e deriva `hoje` do mesmo instante. `app/colaboradores/services/calendario.py:286–297` |
| **1308 · DASHBOARD-V2-ROTULO-A-MAO** | A view lê `projecao_do_app` e o cartão usa seu rótulo, cor e contagem. O selo injeta valores distintos da projeção. `app/core/views.py:248–251` · `app/templates/core/dashboard_colaborador_v2.html:79–80` · `app/core/tests/test_dashboard_badge.py:116–122` |
| **1616 · O168** | O cartório consulta `pode_executar_csf` antes de retratar pelo evento. `app/ponto/services/cartorio.py:1335–1345` |
| **1618 · O169** | O seletor dos chamados vivos de cluster consulta a premissa na célula e só seleciona para fechar quando a premissa morreu. `app/ponto/services/cluster_espurio.py:60–80` |
| **1684 · O260** | Com `com_dias=True`, a saída vazia é `([], [])` e a saída normal também devolve uma dupla. `app/folha/export.py:1339–1347` |

## 17/12 11:38 · sessao fc72ca3c6913 · O10-D-PERMUTA-RECIPROCA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 17/12 11:36 · sessao ef558444f8bd · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: verde | proximo: confirmar o pouso de competencia_ja_paga e fechar o PREPARA da origem | onde: app/docs/BACKLOG.md:1507

**Verde de lei para a origem recortada.** O gerador e o regenerador já respeitam o início e o fim inclusivos da EC. A brecha é uma EC que **ainda cobre** o dia depois da demissão efetiva. A origem pode fechar essa brecha nos dois escritores automáticos. A abertura do construtor continua condicionada ao PREPARA. `app/escala/alimentacao.py:213–224`, `app/ponto/portas/celula.py:281–307`, `app/ponto/portas/celula.py:1033–1044`, `app/docs/LEIS.md:59`, `app/docs/BACKLOG.md:1507`, `x_2_aval.txt:1–2`.

## As cinco perguntas

**1. Aviso prévio e desligado sem D — DECISÃO TÉCNICA (PARADA 5): usar D declarada após a efetivação.** O BUG 96 mantém a escala viva durante o aviso e consuma a saída no ato efetivo. O corte do juiz e sua docstring confirmam quando `esta_desligado` vira verdadeiro. O O66 usa o mesmo estado para julgar exigibilidade pós-D. LU-13 dá a fronteira `dia > D` para o passivo. Essas fontes sustentam o recorte efetivo. O horizonte pós-D enquanto o aviso segue agendado fica fora desta fatia. O juiz bitemporal responde pela vigência da EC e o glossário identifica essa autoridade. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:1–14`, `app/colaboradores/services/desligamento.py:26–38`, `app/colaboradores/services/desligamento.py:140–187`, `app/docs/CORTES.md:446`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/GLOSSARIO.md:27`, `app/escala/services/leitor_celula.py:38–67`.

- **D vazia:** o campo é anulável e o backfill existente pula e relata o caso. A origem pode adotar esse recorte: aplicar o veto temporal só com D conhecida e deixar a falta de data para conferência cadastral. `data_fim` segue dizendo até onde aquela EC cobre. Uma fonte substituta para D está [nao verificado]. O x_5 tem **zero dias e pessoas observados** sem D ou no estado agendado no momento da leitura. O alcance de antecipar o corte desde o agendamento está [nao verificado]. **A origem pode abrir em lei com esse recorte.** `app/colaboradores/models.py:323–325`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:33–47`, `app/escala/alimentacao.py:213–224`, `x_5_censo.txt:3`.

**2. Readmissão versus EC futura órfã — RESPONDIDA PELA LEI `app/docs/BACKLOG.md:1509`: preservar a readmissão pela porta própria e a vigência do vínculo que o admin declarar.** A porta `executar_reativacao` volta a pessoa a ativo, limpa a demissão e registra `HistoricoVinculo(motivo='reativacao', data=localdate())`. A data do evento comprova a reativação pela UI. O início da cobertura vem da EC que o admin vincula. A porta comum exige readmissão para vincular quem está desligado, e um salvamento explícito pode reaproveitar uma EC da mesma data de início. Logo, o PK ou uma data de início posterior a D, isoladamente, são insuficientes. `app/docs/PROMPTS.md:2220`, `app/docs/BACKLOG.md:1506–1509`, `app/colaboradores/services/colaborador.py:21–29`, `app/colaboradores/services/desligamento.py:273–297`, `app/colaboradores/services/historico_vinculo.py:20–27`, `app/colaboradores/services/vinculo.py:92–104`, `app/colaboradores/services/vinculo.py:250–262`.

- **Limite dos juízes:** `vinculo_do_dia` e `_outro_vinculo_cobre` respondem por cobertura. A L-021 impede `fim < início`, e `fechar_vinculos_ativos` deixa a EC futura recusada. Isso explica como surge a órfã. A reconstrução do intervalo **anterior** à reativação segue registrada como pergunta própria. A origem pode abrir sem reconstruí-lo nem gravar EC. O x_5 mostra **199 dias** de EC iniciada após D, com **4–15 pessoas** possíveis. Readmissões confirmadas nesse grupo estão [nao verificado]. `app/docs/LEIS.md:72`, `app/docs/GLOSSARIO.md:27`, `app/docs/BACKLOG.md:3397`, `app/escala/alimentacao.py:281–298`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/colaboradores/services/vinculo.py:663–669`, `app/colaboradores/services/vinculo.py:853–863`, `x_5_censo.txt:3`.

**3. Guarda de batida — LACUNA REAL no passivo: a proteção adicional vale por dia ou pela pessoa inteira, e inclui a retratada?** LU-13 formula a ressalva sobre a célula. O O66 encaminha a pessoa com batida pós-D ao DP, e T4.2 faz essa triagem uma vez por pessoa, pela primeira batida apurável a partir da meia-noite civil de D+1. A L-025 exclui retratada da apuração e preserva o cru na apresentação. A L-085 atribui a cauda a D, a L-132 separa uma jornada nova após troca real de vínculo, e o juiz de apresentação atribui a órfã ao dia civil e reapresenta a retratada. Essas fontes dão os universos e o dono da marca. A direção da LU-13 e o contrato retirado deixam em aberto qual universo veta **a reescrita**. A L-030 preserva a batida de chão. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:2421`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:78`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/docs/GLOSSARIO.md:28`, `app/escala/services/leitor_celula.py:38–59`, `app/ponto/turnos.py:2992–3024`, `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`, `app/docs/RELATO-ARQUIVO.md:45457`.

- **A — guardar o dia da marca**, pela atribuição existente, incluindo a órfã civil e a retratada se a guarda for pelo cru. Custo: apurar o mapa por dia e manter a triagem da pessoa para o DP. Na 11, sobra um teto de **1.123 dias / 81 pessoas** para o passivo após a guarda de batida. Incluir retratada ou usar o civil como proteção adicional muda **0 dias / 0 pessoas observados** no x_5. `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`, `x_5_censo.txt:3`.
- **B — guardar também a pessoa inteira** quando o O66 a classifica para DP. Custo: deixar para o DP inclusive dias sem marca própria. Na 11, o teto cai a **1.057 dias / 75–77 pessoas**. A proteção adicional retira **66 dias de 4 pessoas** da seleção de A. Esses tetos antecedem a triagem de afastamento e o DIFF. **A origem pode abrir sem escolher a guarda do passivo.** `app/docs/PROMPTS.md:3551`, `app/escala/services/leitor_celula.py:45–59`, `x_5_censo.txt:3`.

**4. Remover com trilha — DECISÃO TÉCNICA (PARADA 5) para a forma; LACUNA REAL para o alcance retroativo do passivo.** Para a célula além da vigência, o corte de 05/09 documentado na porta já dá a forma: conservar a linha, pôr `trabalha=False` e retirar os marcos. Apagar a linha também desancoraria a FK da pergunta. L-020, L-007 e o ADR exigem denúncia na célula e trilha do ato, com anterior, posterior, autor e motivo. A porta hoje grava `dna_anterior`, `regenerada_em` e `regeneracoes` nesse ramo só para futura ou dia com cobrança viva. LU-13 aponta para depois de D e LU-14 para remoção com trilha. O BACKLOG mantém a pergunta da LU-14 e exige `!` retroativo. O contrato retirado e o alcance estritamente futuro do suplemento atual deixam sem fecho a passagem de **D+1 até hoje** no apply da O50. `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:171`, `app/docs/ADR/0003-celula-tres-naturezas.md:20–30`, `app/docs/GLOSSARIO.md:11`, `app/docs/CORTES.md:563–564`, `app/docs/PROMPTS.md:2179`, `app/docs/PROMPTS.md:2421`, `app/docs/BACKLOG.md:1507`, `app/docs/RELATO-ARQUIVO.md:45454–45457`, `app/ponto/portas/celula.py:281–327`, `app/chamados/models.py:2930–2932`, `app/ponto/services/cadastro_futuro.py:8–27`.

- **A — só depois do dia civil do ato.** Reaproveita o alcance do suplemento atual. Custa deixar o estoque histórico para decisão posterior. Tomando 17/12 como dia do ato, o x_5 tem **0 dias / 0 pessoas** nesse alcance, pois as janelas terminam em novembro. `app/ponto/services/cadastro_futuro.py:8–27`, `app/ponto/janelas.py:22–33`, `x_5_censo.txt:3`.
- **B — de D+1 em diante, incluindo o passado elegível.** Custa demonstrar reversão e denúncia por linha, tratar separadamente a EC órfã que ainda cobre e obter o `!` sobre o DIFF. Na 11, os tetos são **1.123 dias / 81 pessoas** por A da pergunta 3 ou **1.057 / 75–77** por B, antes da pergunta 5. Quantos dias estão entre D+1 e o dia de cada ato individual está [nao verificado]. **A origem pode abrir sem esse fechamento.** `app/docs/CORTES.md:563–564`, `app/docs/BACKLOG.md:1507`, `app/ponto/portas/celula.py:281–357`, `x_2_aval.txt:1`, `x_5_censo.txt:3`.

**5. Afastamento no dia — RESPONDIDA PELA LEI para a origem; LACUNA REAL para o passivo.** `11-SEM-CELULA` manda gerar célula para afastado com EC vigente. O afastamento cobre a célula, e `AFASTADO-NAO-SE-COBRA` governa emissão. `afastado_hoje(colab, dia=..., para=...)` responde pelo afastamento no dia, inclusive para consulta em contexto de cobrança. Nenhuma dessas regras define o afastamento como veto adicional do passivo pós-D. Esse veto apareceu na revisão do contrato retirado. LU-13 e LU-14 não o enumeram. **A origem pode abrir:** continua gerando para o afastado com EC vigente. `app/docs/PROMPTS.md:1276`, `app/docs/PROMPTS.md:1328`, `app/docs/PROMPTS.md:2421`, `app/docs/BACKLOG.md:1818`, `app/docs/BACKLOG.md:1859`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563–564`, `app/docs/RELATO-ARQUIVO.md:45457`, `app/core/juizes.py:281–285`, `app/ponto/turnos.py:2857–2864`, `app/ponto/portas/celula.py:995–1001`.

- **A — manter os dias afastados na triagem comum.** Custo: provar no DIFF os efeitos sobre cobertura, ata e cobrança. O teto da 11 continua o da pergunta 3. **B — excluir dia coberto por afastamento.** Custo: cruzar a célula com `afastado_hoje` no dia e declarar a finalidade da consulta. O x_5 não traz ausência ou afastamento por dia. Dias e pessoas excluídos por B estão [nao verificado]. `app/ponto/turnos.py:2857–2890`, `app/docs/ADR/0003-celula-tres-naturezas.md:59–62`, `x_5_censo.txt:3`.

## Menor fatia da origem

**Regra:** a escrita automática só pode criar ou promover um dia para `trabalha=True` com EC vigente e, se `esta_desligado` confirmar a saída e houver D declarada, até D inclusive. As autoridades existentes são `vinculo_cobre_a_data` para a EC e `esta_desligado` para o estado. T4.2 responde por exigibilidade e triagem DP, inclusive pela ata no próprio D. A decisão de escrita cabe na porta da célula, nos dois sítios abaixo. `app/docs/LEIS.md:59–60`, `app/docs/GLOSSARIO.md:11–12`, `app/escala/alimentacao.py:213–224`, `app/colaboradores/services/desligamento.py:26–38`, `app/escala/services/leitor_celula.py:38–67`.

1. `gerar_celulas_periodo`, antes do `create` automático. `app/ponto/portas/celula.py:1033–1044`.
2. `regenerar_celulas_vinculo`, no ramo de EC que cobre o dia, antes de criar ou promover para trabalho. Células já verdadeiras depois de D ficam para o DIFF. `app/ponto/portas/celula.py:332–357`, `x_2_aval.txt:1`.

**Sim, vale esperar a efetivação para usar D nessa fatia.** A geração está declarada às 05:50 e a efetivação às 06:06. Assim, previsão pós-D feita enquanto a pessoa ainda está no aviso pode virar estoque. O veto começa com o estado efetivado, e o estoque segue para a porta do passivo. `app/config/crons.py:467`, `app/config/crons.py:478–482`, `app/colaboradores/services/desligamento.py:140–187`, `x_2_aval.txt:1`.

| RED, com a resposta escrita antes do código | Resposta pela regra |
|---|---|
| D−1 e D cobertos, com trabalho pelo ciclo | Geram normalmente. D sem batida segue a regra de retenção da saída. `app/escala/alimentacao.py:222–224`, `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`. |
| D+1 efetivo, EC aberta, fim posterior a D ou EC futura órfã | Nas duas portas, zero criação ou promoção para `True`. Comparar cadastro e a célula preexistente já verdadeira antes/depois. `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/ponto/portas/celula.py:332–357`, `app/ponto/portas/celula.py:1033–1044`, `x_2_aval.txt:1`. |
| Fim da EC sem demissão, aviso ainda ativo, D ausente, afastado e retorno com EC vigente | A EC vencida segue recusada. Aviso e D ausente seguem a vigência declarada. Afastado com cobertura e readmitido com EC legítima seguem gerando seus dias. `app/escala/alimentacao.py:213–224`, `app/colaboradores/services/desligamento.py:140–164`, `app/colaboradores/services/desligamento.py:273–297`, `app/docs/PROMPTS.md:1328`. |
| Turno começa em D e sai após meia-noite. Caso separado com marca própria pós-D | A cauda pertence a D. Preservar a marca e a célula existente, com a triagem DP do O66 para o segundo caso. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:3027–3054`, `app/docs/PROMPTS.md:3551`. |

O RED que deve morder na cópia é a EC ainda vigente produzindo `True` depois de D efetiva. Os demais casos fixam as bordas. A resposta vem antes do código, conforme L-110. Execução de testes [nao verificado]. `app/docs/LEIS.md:138`, `app/ponto/portas/celula.py:332–357`, `app/ponto/portas/celula.py:1033–1044`.

## Fila, entrada e árvore

**Fila — a condição escrita vale para o PREPARA da O50, inclusive para abrir a origem.** Tecnicamente, `competencia_ja_paga` é dependência da triagem do passivo. Documentalmente, o COMPLEMENTO-3 condicionou o **PREPARA** ao pouso. O aval novo ordena origem → DIFF por empresa e competência → `!` próprio → apply pela porta → O155. Ele manda seguir a fila. Pouso do juiz, dispensa literal e recibo do PREPARA [nao verificado]. K6/K9 medem TXT e holerite. A 10 das empresas 2/3/4 tem corte de pago fora, e a 09 tem veto próprio. O selo da 09 fica nomeado fora do zero, com o gravado comparado e `previsto_em` conferido à parte se incluído no selo, pois o hash existente o exclui. `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2526`, `app/docs/PROMPTS.md:2421`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:589`, `app/folha/export.py:668–740`, `app/ponto/portas/regen_exportada.py:62–74`, `CLAUDE.md:223–226`, `x_2_aval.txt:1–2`.

**ENTRADA-DE-OBRA — a vigência declarada já funciona; o veto pós-demissão efetiva ainda falta.** Cabe na origem pelos dois sítios acima. Cadastro individual pode resolver casos do DP. O defeito comum é reproduzível estaticamente nos dois escritores quando recebem EC que cobre o dia indevido. O x_5 mede o estoque, suficiente para mostrar mais de 10 pessoas no problema observado. A quantidade de novos nascimentos que a cura evitaria e o efeito em dinheiro estão [nao verificado]. `CLAUDE.md:233–238`, `app/docs/LEIS.md:59`, `app/ponto/portas/celula.py:332–357`, `app/ponto/portas/celula.py:1033–1044`, `x_5_censo.txt:3`.

| Caminho no x_5 | 09 | 10 | 11 | Dias-colaborador | Pessoas distintas possíveis |
|---|---:|---:|---:|---:|---:|
| Fora da vigência **atual** | 279 | 1.047 | 1.055 | **2.381** | **79–179** |
| EC começa após D | 61 | 62 | 76 | **199** | **4–15** |
| Sem geradora, vínculo sem fim, vínculo com fim posterior | 0 | 0 | 0 | **0** | **0** |
| **Total** | **340** | **1.109** | **1.131** | **2.580** | **81–194** |

Os dias vêm da soma dos estratos de `x_5_censo.txt:3`. Para pessoas, a soma das contagens por estrato dá o teto. O piso usa apenas grupos comprovadamente distintos pela empresa, pela presença de batida apurável pós-D da pessoa e, na mesma competência, pelo holerite. O total deduplicado está [nao verificado]. Os **340 dias da 09** estão guardados. Outros **146 dias** têm holerite publicado na 10. Todos os **2.580** têm `gerada_em` anterior ao lançamento correspondente. Portanto, o x_5 comprova **zero nascimentos depois do lançamento**. O valor de `trabalha` na data do ato e a causa de cada linha estão [nao verificado]. Para o total deste anexo, o número reproduzível é **2.580**. A correspondência com os **2.111** mencionados no dossiê está [nao verificado]. `x_5_censo.txt:3`, `app/folha/export.py:717–737`, `app/escala/models.py:1841–1846`, `app/escala/models.py:1862–1868`.

**Árvore — DECISÃO TÉCNICA (PARADA 5): cópia própria da `main` certificada, com a PAR já incorporada se ela tiver pousado quando chegar a vaga.** O x_4 lista `app/ponto/portas/celula.py` na PAR, na O10-D, na FOLHA-ONLINE-DEFASAGEM e na FOLHA-MAIS-FERIADO. A PAR tem prioridade de pouso e a volta 21 está em parada no RELATO da cópia. O arquivo comum exige coordenação em série. Dependência dos dois sítios da O50 em algum trecho novo da PAR, conflito textual e HEAD atual de cada árvore estão [nao verificado]. A candidata da PAR fica para a integração certificada da própria PAR. `x_4_em_voo.txt` (seções das quatro obras), `app/docs/LEIS.md:63`, `app/docs/BACKLOG.md:2006`, `app/docs/BACKLOG.md:2160`, `app/docs/RELATO.md:5`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `.claude/skills/raias-e-pouso/SKILL.md:35–46`.

## 17/12 11:35 · sessao 71fd3758a6d0 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte PostgreSQL, os REDs e os 12 mutantes | onde: app/ponto/services/fechamento.py:1200

A aprovação individual volta a reler o mensal sob trava. O recálculo da exportada volta a adquirir a trava no `atomic` do adquirente, com `savepoint=False`, e o censo inclui a lavra síncrona do passivo aberto. `app/ponto/services/fechamento.py:1198` · `app/ponto/services/fechamento.py:1622` · `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:52`

Passaram 65 testes sem banco, incluindo os de publicação da batida retroativa e da regeneração. Em verificações em memória, passaram também o censo e os dois selos de leitura. O erro técnico injetado em `rubricas_por_dia` chegou ao chamador como a instância original em `__cause__`. A sintaxe dos arquivos editados, `git diff --check` e a aplicação do patch do mutante 7 passaram. O recorte integral, os REDs transacionais, a classe `FeriadoUmJuizLavraturaSemBancoTest` no ambiente Django e a morte dos mutantes ficam **[nao verificado]**. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:189` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:267` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:35` · `app/ponto/services/fechamento.py:1501` · `app/ponto/services/fechamento.py:1549`

### Causas das 50 ocorrências do x_1

| Classe e casos | Causa e garantia preservada |
|---|---|
| `PortaFolhaIdempotenteTest`, aprovação e reabertura 2×. `ParMensalTest`, aprovação primeiro e recálculo primeiro. **3 erros.** | **Defeito do código novo.** `aprovar` referenciava `FechamentoMensal` sem import no seu escopo. O import local permite chegar à releitura travada e à proteção do `save` que recusa a segunda aprovação individual. O teste antigo da Folha permanece com as mesmas asserções. `app/ponto/services/fechamento.py:1622` · `app/ponto/models.py:499` · `app/folha/tests/test_porta_folha.py:57` · `app/ponto/tests/test_par_escritor_unico.py:343` |
| `ParPassivoTest`, um plantio, dois com vizinha, passivo aberto, veto e falha na diária ou na Pauta. **5 erros.** | **RED novo mal montado.** `EventoCelula.colaborador_id` é `IntegerField`, sem FK `colaborador`. O pedido financeiro é identificado pelo JSON presente. A comparação de rollback agora inclui também os eventos sem pedido e confere a identidade da exceção da diária ou da Pauta. `app/escala/models.py:2001` · `app/ponto/portas/celula.py:1103` · `app/ponto/tests/test_par_escritor_unico.py:67` · `app/ponto/tests/test_par_escritor_unico.py:163` |
| `NinguemRecalculaParaLerTest`, chamada fora do censo. **1 falha.** | **Omissão da obra no censo.** A chamada nova é **porta de escrita do passivo aberto**, no `atomic` do plantio e com sucesso exigido. A entrada nomeia essa porta. O selo continua recusando chamadas de escrita fora do censo. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:546` · `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:52` · `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:106` |
| `RegenPrevistoExatoORMTest`, recálculo exportado no `atomic` do adquirente. **1 falha.** | **Defeito do código novo.** A f7 removeu o `atomic(savepoint=False)` do ramo que lê o pago para publicar sua própria Pauta. O ponto da consulta passou de `[(None,)]` para `[()]`. Restaurei esse contexto, com a releitura sob `FOR UPDATE`. A asserção original fica no lugar. `app/ponto/services/fechamento.py:1198` · `app/ponto/tests/test_regen_previsto_exato_orm.py:114` |
| `FechamentoComoLeituraTest`, ramo de leitura não persiste. **1 erro.** | **Âncora do teste antigo.** O selo cortava o fonte no `elif fechamento.status` que a unificação das cifras substituiu. O recorte agora termina no `else` correspondente. Continua exigindo coleta e vetando `save`, `update` e `create` no ramo de leitura. `app/ponto/services/fechamento.py:1393` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:48` |
| `FormaDaPortaTest`, `reparar` e `_trabalhar_o_par` com `hoje=None`. **2 erros.** | **Dublês antigos nos controles com data válida.** A extração fornece corpos selecionados, enquanto o módulo real importa `travar_entrega` e `AtoDoPlantioMudou`. A ausência do primeiro dispara o erro e a do segundo o mascara ao avaliar o `except`. O `transaction` sintético também carecia de `get_connection`. Completei o ambiente do controle e preservei a recusa antes de classificar, escrever ou mexer no placar quando a data é `None`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:30` · `app/chamados/services/passivo_validado.py:42` · `app/chamados/services/passivo_validado.py:46` · `app/chamados/services/passivo_validado.py:448` · `app/ponto/tests/test_cadastro_futuro_c5e.py:205` |
| `DiaDoPassivoValidadoTest`, saída overnight sem origem, faixa anterior sem `data_evento`, primeira entrada exportada, recusa de slot do outro lado do corte e saída com dia forte. **5 erros.** | **Dublê antigo.** O executor por fonte deixa imports e classes fora do ambiente. Faltava `travar_entrega`, e a avaliação do `except` com `RegenRecusadaDoPar` ausente mascarava esse primeiro erro. Os nomes existem no módulo real. Atualizei o ambiente e a chamada esperada da REGEN com `inicio_efeitos=0`. As asserções de dia, competência, recusa, plantio e Pauta continuam. `app/chamados/tests/e4_apoio.py:52` · `app/chamados/services/passivo_validado.py:46` · `app/chamados/services/passivo_validado.py:518` · `app/chamados/tests/test_dia_batida_c1.py:44` · `app/chamados/tests/test_dia_batida_c1.py:120` |
| `PassivoReleituraTest`, mudança do corte da Empresa. **1 erro.** | **Intercalação antiga do teste.** O escritor concorrente tentava alterar Empresa no gancho de Colaborador, enquanto o passivo já segurava Empresa e esperava o concorrente. Nesse caso, o teste agora confirma a atualização na outra sessão antes da trava de Empresa, depois da classificação. Mantém o PID distinto, a recusa pela releitura e a verificação de ausência de plantio. `app/chamados/services/passivo_validado.py:428` · `app/chamados/tests/test_e4c_f5_passivo_releitura.py:82` · `app/chamados/tests/test_e4c_f5_passivo_releitura.py:158` |
| `RazaoSobraC6TxtTest`, carimbo lê turnos gravados nos dois sentidos. **1 erro.** | **Âncora do teste antigo.** O recorte até `if _n_auto` passou a incluir os `return` da validação do TXT, compilados fora de função. O teste extrai até a importação do montador e continua cobrando os três vereditos e a lista exata de candidatos ao carimbo. `app/folha/views.py:226` · `app/folha/views.py:231` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:46` |
| `FeriadoUmJuizLavraturaSemBancoTest`, C10 R1/R2/R3/R5/R7, falha SQL da alimentação, falha no `bulk_create` do oráculo, C13 alimentação, `ValueError` genérico, recusa de procedência e falha de escrita nas versões motor/oráculo, C14 resumo zero/duas falhas, C5 falha na primeira lavra e C7 par sem procedência. **14 falhas e 2 erros.** | **Dublê comum antigo.** O par `(mensal, criado)` estava configurado no gerente direto. A consulta travada recebia um `Mock` impossível de desempacotar, antes das cifras, das duas lavras e das falhas injetadas. A fixture agora oferece a consulta travada, os atributos reais da linha, `save(update_fields=...)` e a resposta em memória do leitor de retenções. As asserções de valores, contadores, savepoint, procedência, rollback e causa original foram preservadas. `app/ponto/services/fechamento.py:1201` · `app/ponto/tests/test_feriado_um_juiz.py:285` · `app/ponto/tests/test_feriado_um_juiz.py:365` · `app/ponto/tests/test_feriado_um_juiz.py:608` |
| `EventoDoMensalTest`, anotação que destroca tipo, entrada após recálculo, saída após gravar três, batida agrupada, retroativas em exportada e trancada/guardada, geração, lavra isolada e as duas regenerações de frota. `RazaoSobraC11Test`, batida sem foto. `RazaoSobraFechamentoTest`, exportada com mudança, exportada igual e sobra parcial. **7 falhas e 7 erros.** | **Dublê compartilhado antigo.** A lista única de cifras passou a ler `motivos_espelho` e `causa_espelho` também no aberto. O mensal real tem esses campos. A falha do dublê saía diretamente nos sete erros e era registrada pelo callback nos sete casos de publicação vazia. Completei o mensal em memória e a assinatura de `save`. Permanecem as contagens por competência, os controles de retroativa e GUARDA, a leitura pelo ID e as asserções de sobra, aviso e foto. `app/ponto/models.py:455` · `app/ponto/services/fechamento.py:1427` · `app/ponto/services/fechamento.py:2229` · `app/ponto/tests/test_razao_sobra_fechamento.py:32` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:189` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` |

O montador e o validador reais, executados em memória, produziram e recusaram um registro de **44 caracteres** com matrícula de 11 dígitos. O `zfill(10)` conserva o dígito excedente e o layout exige 43 caracteres. O campo `codigo_dominio` comporta 20. Em outro ensaio em memória, uma causa de Pauta de 600 caracteres excedeu o teto de 500, levantou `RegenRecusadaDoPar` com `ValueError` como causa e chegou a zero chamadas de escrita. Ocorrência desse estouro de Pauta no x_1 **[nao verificado]**. `app/colaboradores/models.py:311` · `app/folha/export.py:34` · `app/folha/export.py:266` · `app/pautas/models.py:89` · `app/pautas/services.py:148` · `app/chamados/services/passivo_validado.py:236`

### Cura e provas

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Dupla lavra do passivo | Empresa antes de Colaborador. O ato exige uma lavra bem-sucedida antes de consumir o pedido do alvo. A vizinha mantém encaminhamento. `app/chamados/services/passivo_validado.py:428` · `app/chamados/services/passivo_validado.py:546` · `app/ponto/portas/regen_exportada.py:286` · `app/ponto/services/efeito_mensal.py:23` | Um e dois plantios, vizinha, aberto, veto, rollback e batida de chão após commit. `app/ponto/tests/test_par_escritor_unico.py:137` · `app/ponto/tests/test_par_escritor_unico.py:163` · `app/ponto/tests/test_par_escritor_unico.py:189` | Selo do TXT, calendário e cartão. `app/folha/porta_export.py:624` · `app/colaboradores/services/calendario.py:395` · `app/relatorios/cartao_pela_celula.py:418` |
| Recálculo × aprovação | Os dois atos releem sob trava. O escritor usa a lista única de cifras. A aprovação individual grava o carimbo e `atualizado_em`. `app/ponto/services/fechamento.py:1198` · `app/ponto/services/fechamento.py:1432` · `app/ponto/services/fechamento.py:1622` | Duas conexões em ambas as ordens, lote e segunda individual recusada. `app/ponto/tests/test_par_escritor_unico.py:343` · `app/ponto/tests/test_par_escritor_unico.py:376` · `app/ponto/tests/test_par_escritor_unico.py:391` | Leitura do mensal. `app/ponto/services/fechamento.py:2129` |
| Crédito dobrado | A admissão do par usa o vínculo do dia antes das rubricas. A REGEN ainda registra os dias ambíguos. `app/ponto/services/fechamento.py:265` · `app/ponto/services/fechamento.py:432` · `app/escala/alimentacao.py:240` · `app/ponto/portas/regen_exportada.py:242` | 240 min nas duas ordens, com controles de geradora, cobertura única e virada. `app/ponto/tests/test_par_escritor_unico.py:258` · `app/ponto/tests/test_par_escritor_unico.py:286` · `app/ponto/tests/test_par_escritor_unico.py:296` | Espelho, Gestão HE e selo do TXT. `app/ponto/services/espelho.py:1213` · `app/ponto/services/gestao_he.py:256` · `app/folha/porta_export.py:624` |
| TXT carimbado antes da recusa | Montagem com os objetos já lidos, validações de vazio e layout, carimbo, trilha e registro no mesmo `atomic`. O montador admite aberto e aprovado. `app/folha/views.py:226` · `app/folha/views.py:247` · `app/folha/export.py:799` | Lote misto, vazio, falha no registro e controle válido com o crivo do turno aberto. `app/folha/tests/test_txt_carimba_depois_do_layout.py:61` · `app/folha/tests/test_txt_carimba_depois_do_layout.py:76` · `app/folha/tests/test_txt_carimba_depois_do_layout.py:90` | Histórico e download. `app/folha/views.py:504` · `app/folha/views.py:538` |
| Pauta da 09 comparava o pago consigo | Pago da foto. Devido do escritor com `somente_leitura=True` e `calcular_devido=True`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` | Dois valores na Pauta e hashes do mensal, da diária e do TXT antes e depois. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413` | DP pela Pauta e leitores da foto guardada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:194` · `app/ponto/services/fechamento.py:814` |

**Retrato parcial.** A lavra oficial cobre `minutos_abonados`, `minutos_previstos` e `minutos_realizados` com os mesmos três mapas de `por_dia_da_grade`. Cobre `horas_reflexo_dsr` e `saldo_banco_horas` na linha de ajuste, a partir do mensal. A substituição das linhas da versão elimina os valores antigos. O carimbo da diária passa a descrever a própria lavra. A REGEN fica com o plano de células, a comparação antes/depois e a trilha. O retrato parcial segue na porta de manutenção. `app/ponto/services/fechamento.py:1342` · `app/ponto/services/fechamento.py:1457` · `app/ponto/services/dia_pago.py:382` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:497` · `app/ponto/services/dia_pago.py:537` · `app/ponto/portas/regen_exportada.py:293` · `app/ponto/management/commands/lavrar_dias_pagos.py:125`

Uma lavra futura admitida pode mudar cifras do mensal aberto ou aprovado, rubricas e minutos das linhas `DiaPago` e valores da linha de ajuste onde havia dupla admissão ou onde o plantio trouxe fato novo. Quantidade e magnitude em produção **[nao verificado]**. A Pauta da 09 pede o devido em memória e o RED confere a integridade das três fotos. `app/ponto/services/fechamento.py:432` · `app/ponto/services/fechamento.py:1432` · `app/ponto/services/dia_pago.py:382` · `app/chamados/services/passivo_validado.py:539` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413`

### Mutante com âncora nova

**7. Trava sem releitura.** O escritor obtém a instância antes da trava e descarta a linha lida pelo `FOR UPDATE`. O RED de aprovação primeiro cobra a escolha do ramo aprovado. Os outros onze conservam as âncoras da f7. A execução do mutante fica **[nao verificado]**. `app/ponto/services/fechamento.py:1198` · `app/ponto/tests/test_par_escritor_unico.py:376`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1198,9 +1198,10 @@
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
                     # Conserva a trava do pago no atomic do adquirente e relê o ramo também nos demais atos.
                     with transaction.atomic(savepoint=False) if avisar_dp else nullcontext():
-                        fechamento, criado = FechamentoMensal.objects.select_for_update().get_or_create(
+                        fechamento, criado = FechamentoMensal.objects.get_or_create(
                             colaborador=colab, mes=mes, ano=ano, defaults={'status': 'aberto'},
                         )
+                        FechamentoMensal.objects.select_for_update().get(pk=fechamento.pk)
                     if avisar_dp:
                         from ponto.portas.regen_exportada import hash_do_gravado, valores_do_gravado
 
```

## 17/12 11:34 · sessao 82d3060cf537 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir a indicação de quem deve responder e tornar o desfecho visível no histórico | onde: app/templates/chamados/partials/_card_atendimento.html:18

## BLOQUEIO

1. **O cartão atribui ao DP uma pendência do colaborador.** Na aba **Pendências**, o mesmo cartão pode mostrar `Com o DP` para um chamado `aberto` e oferecer `Enviar resposta` para uma pergunta que o colaborador ainda precisa responder. A regra da fila chama esse caso de `cobrar`, com a ação do lado do colaborador. O diff troca o antigo `Aberto` por uma indicação de responsabilidade que o código do cartão pode contradizer. O selo precisa renderizar uma pendência real de resposta e conferir a mensagem junto do botão. `app/templates/chamados/meu_atendimento.html:126` `app/templates/chamados/partials/_card_atendimento.html:18` `app/templates/chamados/partials/_card_atendimento.html:165` `app/chamados/services/verbos.py:114` `app/chamados/catalogo/natureza.py:50` `app/chamados/catalogo/natureza.py:60`
2. **O histórico forense perde o desfecho no texto visível.** `cancelado` e `superado` passam de `Cancelado` e `Superado` para `Encerrado`. A distinção fica no `title` do `span`. Logo abaixo, a linha pode dizer `Resolvido:` porque o escritor preenche `resolvido_em` para todo terminal, inclusive cancelamento e duplicata. Antes, o rótulo visível ainda identificava o desfecho. A mesma perda de distinção chega ao painel da justificativa e ao corpo da pauta do DP. No histórico, o selo precisa conferir o desfecho no texto da linha, com um terminal que tenha data de encerramento. `app/chamados/models.py:41` `app/chamados/models.py:247` `app/chamados/models.py:258` `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:114` `app/templates/relatorios/historico_chamados.html:123` `app/templates/relatorios/historico_chamados.html:130` `app/templates/ponto/partials/painel_justificativa.html:80` `app/chamados/services/resposta_tardia.py:64`

## FILA

| # | Achado |
|---|---|
| 1 | **API do app.** `GET /api/chamados/v2/` entrega o código em `status` e mantém um mapa próprio em `status_display`. Entrega `Aberto`, `Resolvido` e `Fechado` para esses três códigos. O mapa conhece `em_atendimento` enquanto o modelo usa `em_analise`, então `em_analise`, `registrado`, `cancelado` e `superado` saem crus. Os três primeiros rótulos coincidiam com os do cartão antigo. A renderização do cliente nativo fica [nao verificado]. `app/api/urls.py:73` `app/api/views.py:955` `app/api/views.py:1113` `app/chamados/models.py:41` |
| 2 | **PDF do histórico.** O leitor do relatório vê o código literal após `status:`, inclusive `em_analise`. O PDF tem gerador próprio. `app/relatorios/views.py:926` `app/relatorios/views.py:1006` `app/relatorios/pdf_chamados.py:116` |
| 3 | **Mensageria e trilha.** Os JSONs levam `status_local`, `situacao` e `estado` crus. A linha do tempo também leva a descrição da transição com os códigos de origem e destino. A ferramenta do copiloto repassa `chamados_vivos`. A frase que chega à pessoa pelo copiloto fica [nao verificado]. `app/api/views_mensageria.py:430` `app/api/views_mensageria.py:1101` `app/api/views_mensageria.py:2189` `app/chamados/models.py:306` `app/chamados/services/historico.py:85` `mensageria/nucleo/ferramentas.py:702` |
| 4 | **Erro de transição na tela do gestor.** Algumas recusas interpolam os códigos e a view repassa a mensagem, como `Transicao aberto -> … nao permitida.` `app/chamados/catalogo/motor.py:154` `app/chamados/models.py:141` `app/chamados/views.py:548` `app/chamados/services/acoes_chamado.py:330` |
| 5 | **URL fora do seletor e L6.** HTML e PDF têm aplicadores separados. Uma URL com `registrado`, `cancelado`, `superado` ou outro valor não vazio chega à comparação exata no banco. Sem opção correspondente, o seletor aparece em `Todos` e um novo envio pelo formulário perde o filtro da URL. Esse comportamento já existia com as opções escritas à mão. `app/docs/LEIS-UI.md:68` `app/relatorios/views.py:766` `app/relatorios/views.py:799` `app/relatorios/views.py:944` `app/relatorios/views.py:977` `app/templates/relatorios/historico_chamados.html:55` |
| 6 | **L10 no histórico.** Permanecem os emojis na ação `Filtrar` e no aviso inicial. O botão PDF usa o partial previsto pela L9. `app/docs/LEIS-UI.md:95` `app/docs/LEIS-UI.md:120` `app/templates/relatorios/historico_chamados.html:77` `app/templates/relatorios/historico_chamados.html:80` `app/templates/relatorios/historico_chamados.html:89` |
| 7 | **Dois usos de “arquivar”.** `Encerrar e arquivar` é a opção de movimento para `fechado`. A ação de arquivar do painel silencia o chamado por prazo e preserva `status_local`. `app/chamados/services/verbos.py:135` `app/chamados/templatetags/chamados_tags.py:102` `app/chamados/views_arquivar.py:24` |

## Escritores, leitores e filtro

- **`status_local`** é o código persistido. `abrir` e `criar` gravam o nascimento. `transicionar` consulta o motor e chega a `_gravar_estado`, que persiste a mudança. A atribuição em `_vivas_entre` simula o destino em memória e restaura o valor no `finally`. As migrações de backfill são escritores históricos. Motor, sinais, fila, histórico, serializadores e pauta leem esse mesmo código para finalidades diferentes. `app/chamados/models.py:65` `app/chamados/models.py:137` `app/chamados/models.py:242` `app/chamados/models.py:313` `app/chamados/models.py:383` `app/chamados/models.py:398` `app/chamados/models.py:477` `app/chamados/models.py:1037` `app/chamados/models.py:1162` `app/chamados/migrations/0038_a3_registrado_backfill.py:10` `app/chamados/migrations/0039_a3_via_backfill.py:24` `app/chamados/signals.py:79` `app/chamados/services/painel.py:384` `app/relatorios/views.py:800` `app/api/views.py:1113` `app/chamados/services/resposta_tardia.py:64`
- **`ESPERA_COLAB` e `ESTADO_TITLE`** são definidos em `verbos.py`. `rotulo_para_pessoa` lê os dois e abastece `|espera`, as opções do histórico e a pauta. A fila administrativa e o seletor de movimento também leem `ESTADO_TITLE`, junto do verbo de ação. Os significados são diferentes: código de fluxo, frase de situação, descrição do estado e ação do gestor. A volta não acrescenta outro escritor de estado nem outro mapa de rótulos. `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:114` `app/chamados/services/verbos.py:140` `app/chamados/services/verbos.py:149` `app/chamados/services/verbos.py:162` `app/chamados/templatetags/chamados_tags.py:72` `app/chamados/templatetags/chamados_tags.py:87` `app/chamados/services/resposta_tardia.py:64`
- **`status` na URL** sai do `value` do `<select>` e entra em `status_local=f_status`. Os quatro valores mantêm a ordem e o mesmo conjunto de resultados por valor. `aberto` e `em_analise` exibem o mesmo texto da linha. `resolvido` e `fechado` exibem `Encerrado · Resolvido` e `Encerrado · Fechado`; a linha exibe `Encerrado` e põe a segunda parte no `title`. A tag lê `COBRANCA + ENCERRADOS` do catálogo. `app/templates/relatorios/historico_chamados.html:55` `app/templates/relatorios/historico_chamados.html:123` `app/relatorios/views.py:799` `app/chamados/templatetags/chamados_tags.py:89` `app/chamados/catalogo/motor.py:29`

O `data-status` da Central serve à comparação no JS. A célula visível usa `item.rotulo_linha`. O outro mapa encontrado na tabela GLPI traduz o estado do ticket externo. Nos caminhos de push conferidos, o título fala da resposta do DP ou da regularização. Outro e-mail ou push que imprima o código local fica [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:34` `app/templates/chamados/partials/_lista_chamados.html:80` `app/templates/chamados/painel_gestao.html:392` `app/chamados/glpi_client.py:126` `app/chamados/services/acoes_chamado.py:310` `app/chamados/services/fio.py:952`

## Público, templates e pauta

| Superfície | Quem lê e como é renderizada |
|---|---|
| Cartão | Colaborador logado, nas abas **Pendências** e **Solicitações**. O partial carrega `chamados_tags` por conta própria. `app/chamados/views.py:560` `app/templates/chamados/meu_atendimento.html:127` `app/templates/chamados/meu_atendimento.html:144` `app/templates/chamados/partials/_card_atendimento.html:4` |
| Painel da justificativa | DP ou gestor com `ver_justificativas`. A fila busca o partial por AJAX. A view passa `j.chamado_origem` e o partial carrega `tz` e `chamados_tags`. `app/ponto/views.py:1741` `app/ponto/views.py:1762` `app/templates/ponto/fila_justificativas.html:148` `app/templates/ponto/partials/painel_justificativa.html:1` |
| Histórico | Público administrativo com `ver_relatorios`. A view renderiza a página, que estende `base.html` e carrega sua biblioteca. O `with` lê o estado atual de cada chamado, assim como no painel da justificativa. Uma reabertura muda a leitura na próxima renderização. O rótulo da linha descreve o estado atual; a data de criação e o fio são dados históricos. `app/relatorios/views.py:749` `app/relatorios/views.py:820` `app/templates/relatorios/historico_chamados.html:1` `app/templates/relatorios/historico_chamados.html:119` `app/templates/relatorios/historico_chamados.html:137` `app/templates/ponto/partials/painel_justificativa.html:79` `app/chamados/models.py:262` |

Na pauta, `receber` volta ao fluxo normal se conseguiu reabrir. No ramo tardio, a porta `escrever` guarda uma frase sobre o momento da resposta. Uma mudança posterior no chamado não recalcula esse texto. A aba do DP imprime o corpo, a ferramenta de mensageria o repassa e o selo lê `p.estado`. A busca procura a âncora, e o agrupamento usa destinatário, âncora e estado da pauta. Nos leitores encontrados, nenhum dedupe, regex ou selo procura a palavra antiga da resposta tardia. O teste anterior procura `[RESPOSTA-TARDIA]`. `app/chamados/services/resposta_tardia.py:44` `app/chamados/services/resposta_tardia.py:64` `app/pautas/services.py:204` `app/pautas/services.py:334` `app/pautas/services.py:355` `app/pautas/views.py:40` `app/templates/core/_copiloto.html:406` `app/templates/core/_copiloto.html:508` `app/api/views_mensageria.py:1351` `app/chamados/tests/test_resposta_tardia.py:66`

## Selos

| Mutantes | O que os vermelhos conferem |
|---|---|
| 1–3 | Seis falhas em cada teste da tela correspondente. Os patches preservam o `title` e trocam o texto do `span`. `Registrado` coincide nos dois vocabulários. `x_9_red.txt:2` `x_9_red.txt:9` `x_9_red.txt:16` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:25` `app/chamados/models.py:47` `app/chamados/services/verbos.py:117` |
| 4–5 | Quatro falhas ao repor os textos antigos, duas ao tirar os sufixos de `resolvido` e `fechado`. `x_9_red.txt:23` `x_9_red.txt:28` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:67` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:74` |
| 6–7 | Quatro falhas ao repor o rótulo cru na pauta. Tirar `fechado` derruba os quatro subcasos pela asserção comum da lista de `value`s. `x_9_red.txt:31` `x_9_red.txt:36` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:60` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:88` |

O modelo dos testes é real e está sem persistência. O cartão recebe `ticket_id_glpi=1`, sem pergunta carregada, e deixa de fora o ramo de resposta que expõe o primeiro bloqueio. O histórico recebe `f_status` pronto e não exercita a URL nem o queryset. A pauta tem o juiz do dia e a escrita simulados, portanto o teste verifica a frase entregue à porta. Nenhum teste antigo encontrado exige o rótulo anterior nessas superfícies. O teste de movimento cobra `Encerrar` e `Encerrar e arquivar` em outro seletor. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:19` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:55` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:83` `app/templates/chamados/partials/_card_atendimento.html:75` `app/templates/chamados/partials/_card_atendimento.html:215` `app/chamados/tests/test_bo_rotulo_encerrado.py:95` `app/chamados/tests/test_resposta_tardia.py:66`

**Mutante que faltou:** copiar na tag os rótulos corretos de hoje, com os mesmos `value`s e sufixos. As asserções por texto continuariam satisfeitas mesmo com uma fonte paralela. Mudar provisoriamente o retorno da autoridade e exigir que a mudança chegue ao `<select>` testaria a delegação. Também faltou, na rodada anexada, repor as tuplas literais de c1 para demonstrar o vermelho específico do contrato estático. A L7 é atendida pelos rótulos e `title`s do diff. A contradição entre rótulo e ação do primeiro bloqueio fica exposta pelo critério da L2. O campo com dois sentidos visíveis no segundo bloqueio é `resolvido_em`. `app/chamados/templatetags/chamados_tags.py:87` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:67` `app/chamados/tests/test_contract_status_literal.py:50` `app/docs/LEIS-UI.md:23` `app/docs/LEIS-UI.md:77` `app/templates/relatorios/historico_chamados.html:130`

O anexo registra 68 testes verdes na candidata e os sete vermelhos acima. A cópia não contém metadados Git para confirmar o hash. Execução independente da suíte, comportamento em produção e quantidade de chamados afetados ficam [nao verificado]. `x_9_red.txt:1` [nao verificado]

## 17/12 11:28 · sessao c64d838abd9b · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | obra abre nao | proximo: fechar as perguntas de lei e medir o estoque em leitura | onde: app/docs/BACKLOG.md:1507

O dossiê pode seguir. A vaga de construtor continua condicionada ao pouso de `competencia_ja_paga`, que a cópia ainda registra na fila. O aval novo determina a ordem de execução: origem, DIFF do passivo pela porta e `!` próprio antes do apply. A dispensa da condição de fila está [nao verificado]. O `RELATO.md:2` desta cópia trata da O10-D. A instrução de estacionar a O155 e preservar a 09 guardada vem do aval colado. `app/docs/GRADE-MESTRA.md:911`, `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:2006`, `app/docs/RELATO.md:5306`, `x_2_aval.txt:1–2`.

## 1. Mapa

**O gerador da cópia respeita `EscalaColaborador.data_fim`. A brecha é `Colaborador.data_demissao` ficar fora da decisão de nascimento.** O gerador e o regenerador chamam `vinculo_cobre_a_data` antes de calcular e criar. Esse juiz aceita o início e o fim declarados inclusive e exclui o inativo sem fim. O hash foi fornecido como identificação da cópia. A correspondência com a `main` de hoje está [nao verificado]. [app/escala/alimentacao.py:197](/home/ronald/codex_ws/73f009e4d5c9fd536c3526a7921adae86fb7ffd0/app/escala/alimentacao.py:197), [app/ponto/portas/celula.py:1033](/home/ronald/codex_ws/73f009e4d5c9fd536c3526a7921adae86fb7ffd0/app/ponto/portas/celula.py:1033), `app/ponto/portas/celula.py:281–307`, `app/ponto/portas/celula.py:332–352`.

| Caminho | O que a cópia permite |
|---|---|
| Demissão com vínculo sem fim | Um vínculo ainda ativo continua cobrindo o dia. A porta comum já recusa **novo** vínculo de pessoa desligada e pede readmissão. `app/escala/alimentacao.py:197–224`, `app/colaboradores/services/vinculo.py:92–99`. |
| Vínculo começa depois de D | Se já estava cadastrado, `fechar_vinculos_ativos` passa só os ativos e `fechar_vigencia` recusa fechar com `fim < início`. O vínculo futuro pode continuar cobrindo seus dias. `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`. |
| A célula já existia no lançamento da saída | O cron preserva o bit passado e vigia as futuras existentes. O suplemento do desligamento alcança as geradas posteriores ao dia civil do ato, a partir do início do efeito. Num desligamento retroativo, pode sobrar célula entre D+1 e o dia do ato. Guardas de lavra e de outra cobertura também podem preservar a linha. `app/ponto/portas/celula.py:303–327`, `app/ponto/portas/celula.py:1047–1064`, `app/ponto/management/commands/gerar_celulas.py:303–325`, `app/colaboradores/services/vinculo.py:650–662`, `app/ponto/services/cadastro_futuro.py:8–34`. |
| Outros | Uma EC com fim declarado posterior a D ainda pode cobrir a célula. No aviso prévio, D já está gravada e a efetivação vem depois. O cron de geração roda às 05:50 e o de efetivação às 06:06. Geradora ausente ou hoje fora de vigência é diagnóstico do estado atual. `app/escala/alimentacao.py:213–224`, `app/ponto/portas/celula.py:1033–1037`, `app/colaboradores/services/desligamento.py:140–187`, `app/config/crons.py:467`, `app/config/crons.py:478–482`, `app/escala/models.py:1831–1841`. |

**O que já está curado.** O evento efetivo encerra vínculos ativos já iniciados e passou a alcançar futuras geradas existentes pela porta. Quando a geradora perdeu cobertura e nenhuma outra cobre, a porta conserva a linha, tira os marcos e o trabalho e, no futuro, limpa a geradora com trilha. A LEI-DESLIGADO já pousou e `esta_desligado` isenta a retenção em qualquer dia da competência. A migração de leitores crus tem entrega própria. O invalidador geral ainda existe no `save` de `encerrar_vinculo`: zera todo `previsto_em` do colaborador sem recorte de competência. O evento em lote usa `update`, que passa por outro caminho. `app/colaboradores/services/desligamento.py:166–187`, `app/colaboradores/services/vinculo.py:639–662`, `app/colaboradores/services/vinculo.py:824–843`, `app/ponto/portas/celula.py:303–327`, `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:747`, `app/folha/export.py:1331–1362`, `app/escala/signals.py:137–151`, `app/ponto/services/fechamento.py:1954–1960`.

**Medidas.** Em 11/11, o registro tem **2.546 células de trabalho, 108 colaboradores, todas geradas**, com 2.110 até aquele dia e 436 futuras. Em 17/12, a entrada informa **2.111 dias nas janelas 09–11/2026 da sombra** [nao verificado]. A distribuição por caminho, a interseção entre os dois recortes e o bit que cada linha tinha no momento da saída estão [nao verificado]. `gerada_em` permite datar a linha, e `regenerada_em` e `dna_anterior` só registram a última reescrita. `app/docs/BACKLOG.md:1507`, `app/escala/models.py:1841–1868`, `app/colaboradores/models.py:577–584`.

## 2. Censo de escrita e leitura

**Escrita do bit.** Quatro operações na porta: geração periódica, regeneração de vínculo ou dia, edição humana ou troca de plantão e reversão de regeneração. A reescrita fora da vigência passa por `salvar_e_emitir`. Enriquecer DNA, lavrar e carimbar escrevem outros campos. O modelo também declara deleção em cascata com o colaborador e `SET_NULL` da geradora. A cópia incremental repõe a janela na sombra por `DELETE` e `COPY`. `app/core/censo_escritas.py:720`, `app/ponto/portas/celula.py:315–352`, `app/ponto/portas/celula.py:725–734`, `app/ponto/portas/celula.py:812`, `app/ponto/portas/celula.py:872`, `app/ponto/portas/celula.py:940–945`, `app/ponto/portas/celula.py:1041–1054`, `app/ponto/portas/celula.py:1114`, `app/ponto/portas/celula.py:1203`, `app/ponto/portas/celula.py:1374–1430`, `app/escala/models.py:1821–1834`, `bin/sombra_incremental.sh:32–82`.

| Quem lê | O que muda se a célula deixar de nascer |
|---|---|
| Precedência, status, calendário e diagnóstico | Perdem o `True` materializado. Sem célula, a precedência cai para a resposta do vínculo ou `None`. Com EC que ainda cobre o dia, o fallback pode continuar devolvendo trabalho e previsto. Semana do posto e vigia de entrada podem perder o dia ou a lâmpada, conforme suas guardas. `app/ponto/precedencia.py:348–414`, `app/ponto/status_dia.py:298–304`, `app/colaboradores/services/calendario.py:642`, `app/ponto/services/dia_do_colab.py:89–141`, `app/escala/models.py:1226–1235`, `app/escala/utils.py:2417–2435`, `app/escala/services/semana_do_posto.py:71–87`, `app/ponto/services/vigia_entrada.py:124–143`. |
| Grade lavrada e seus consumidores | Para desligado efetivo, T4.2 já devolve `fora_vinculo` depois de D antes de ler o bit. Esse ramo alimenta folha, espelho, furos e materialização. O retentor já isenta o desligado e o informativo de rescisão recorta até D. O dinheiro só pode mudar onde o cálculo recebe o dia e as guardas o admitem. `app/escala/services/leitor_celula.py:38–67`, `app/escala/services/leitor_celula.py:513–527`, `app/folha/export.py:338`, `app/folha/export.py:1340–1444`, `app/ponto/services/espelho.py:543`, `app/relatorios/furos.py:155`, `app/relatorios/furos.py:220`, `app/chamados/services/materializacao.py:535`, `app/chamados/services/materializacao.py:585`, `app/ponto/services/fechamento.py:935–951`. |
| Cobrança, fio e vigias | O cartório guarda emissão de falta e parcial pelo juiz do desligado. Fábrica, reconciliação de grade, frota e diagnóstico têm filtros próprios. Célula ausente, `False` e `None` têm consequências distintas: ausência deixa o veto de folga sem resposta, `False` o aciona, e `None` pode cair no limbo que cobra. Uma folga relavrada pode passar ao CSF pelas guardas existentes. `app/ponto/services/cartorio.py:2067`, `app/ponto/services/cartorio.py:2132`, `app/chamados/services/fabrica_da_celula.py:112`, `app/ponto/management/commands/reconciliar_grade.py:106`, `app/relatorios/dia_da_frota.py:37–53`, `app/escala/services/cadastro_realidade.py:291–297`, `app/ponto/services/vigia_de_hora.py:29`, `app/ponto/services/vigia_de_hora.py:167`, `app/ponto/marcos.py:202–210`, `app/chamados/juizes.py:507–522`, `app/chamados/reconciliador.py:1220–1234`, `app/chamados/reconciliador.py:1710–1734`. |
| Contadores | Vigias e diagnósticos mudam quando o dia entra na seleção e perde o bit ou a linha. A O155 continua estacionada até a saída do passivo. O efeito em números por leitor está [nao verificado]. `app/ponto/services/vigia_cadastro_futuro.py:85–88`, `app/ponto/management/commands/tripwire_celulas.py:30`, `app/docs/BACKLOG.md:1601`, `x_2_aval.txt:1`. |

O censo estático fecha em **38 módulos Python de `app`** com consumo literal do campo ou do insumo, incluindo as comparações feitas pelos escritores. Os demais sítios, além da tabela, são os seguintes. Consumidores externos ou acessos dinâmicos fora da cópia [nao verificado].

- **Turno, escala, telas e DP.** `app/escala/models.py:1984`, `app/escala/utils.py:1056`, `app/escala/servico_jornada.py:272`, `app/escala/folgas.py:756`, `app/escala/services/furos_diarios.py:314`, `app/escala/services/propositor.py:474`, `app/colaboradores/services/calendario.py:871`, `app/colaboradores/services/feriado_do_posto.py:429`, `app/pautas/services.py:457`. A prévia lê o payload em `app/templates/escala/plano_folgas.html:162`. As APIs expõem resultados derivados em `app/api/views.py:266`, `app/api/views.py:914`, `app/api/views.py:1551`, `app/api/views_core.py:252`, `app/api/views_mensageria.py:1843`.
- **Fio, auditoria e diagnóstico.** `app/chamados/juizes.py:731`, `app/chamados/services/fila_por_causa.py:202`, `app/ponto/supra_juiz.py:219`, `app/ponto/services/cartorio.py:1375`, `app/ponto/services/flip_auto.py:218`, `app/ponto/services/passivo_s84.py:96`, `app/ponto/services/esmeril_espelho.py:71`, `app/chamados/management/commands/auditar_invariantes_chamados.py:379`, `app/chamados/management/commands/medir_ramo_slot_celula.py:219`.
- **Comandos e selos.** `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118`, `app/escala/management/commands/celulas_contra_o_template.py:29`, `app/ponto/management/commands/censo_fase_12x36.py:393`, `app/ponto/management/commands/dna_x_batida_real.py:59`, `app/ponto/management/commands/plano_b_no_dinheiro.py:142`, `bin/r5_idempotencia_frota.py:53`.

## 3. Lei do fim e perguntas em aberto

| Questão | Resposta escrita |
|---|---|
| `data_fim`, `data_demissao` ou os dois | `data_fim` limita a vigência da EC. A demissão efetiva governa a **exigibilidade** pós-D pelo O66. LU-13 dá a direção para a célula depois de D. São duas autoridades com perguntas próprias. `app/docs/CORTES.md:446`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/escala/alimentacao.py:213–224`. |
| Inclusão de D | A vigência inclui seu último dia. LU-13 recorta **depois de D**. O complemento preserva o último dia trabalhado. D sem batida não retém folha e segue o pagamento do dia e da rescisão. `app/escala/alimentacao.py:222–224`, `app/docs/CORTES.md:563`, `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`. |
| Readmissão | O complemento manda preservá-la. A porta de reativação limpa a demissão atual, registra o evento e deixa o novo vínculo para o admin. `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273–297`. |
| Plantão noturno | L-085 atribui a cauda ao dia de início. A saída depois da meia-noite fica no turno de D. L-132 separa jornada nova após uma troca real de vínculo. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:3027–3054`. |
| Dia com batida própria depois da saída | O O66 manda encaminhar cadastro/readmissão ao DP e preservar a batida. LU-13 exclui célula com batida na direção do passivo. `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:563`, `app/docs/LEIS.md:78`. |

1. **No aviso ainda ativo, a previsão deve parar em D desde o agendamento ou só após a efetivação? E qual fonte dá D quando o cadastro já diz desligado e a data está vazia?** O BUG 96 mantém a escala durante o aviso. `esta_desligado` responde pelo estado atual. T4.2 resolve exigibilidade, e o filtro da EC resolve vigência declarada. Nenhum deles fornece a resposta temporal completa para o nascimento. `app/colaboradores/services/desligamento.py:26–53`, `app/colaboradores/services/desligamento.py:140–164`, `app/colaboradores/models.py:325`, `app/escala/services/leitor_celula.py:38–67`, `app/escala/alimentacao.py:213–224`.
2. **Qual evento e qual data distinguem readmissão real de EC futura órfã?** O histórico registra os eventos e a reativação limpa a data atual. `vinculo_do_dia` responde qual EC cobre o dia, e `_outro_vinculo_cobre` aceita outra cobertura declarada. Cobertura, sozinha, também pode vir de uma EC futura que o desligamento recusou fechar. Para a fatia do evento, ainda cabe decidir como cancelar essa EC sem criar `fim < início`; desativá-la mantendo fim declarado pode deixar vigência. `app/colaboradores/models.py:548–584`, `app/colaboradores/services/desligamento.py:273–297`, `app/escala/alimentacao.py:281–298`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/colaboradores/services/vinculo.py:663–669`, `app/colaboradores/services/vinculo.py:754–797`, `app/docs/LEIS.md:72`.
3. **A guarda “com batida” protege o dia ou o colaborador inteiro? Inclui retratada e órfã civil?** L-025 limita a apuração às não retratadas. T4.2 usa qualquer batida apurável após a meia-noite civil de D+1 para classificar a pessoa. O juiz de apresentação mapeia a jornada, a órfã civil e a reapresentação da retratada. LU-13 deixa a escolha do universo da guarda em aberto. `app/docs/CORTES.md:563`, `app/docs/LEIS.md:76`, `app/escala/services/leitor_celula.py:45–59`, `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`.
4. **“Remover com trilha” admite `False` sem marcos ou exige apagar a linha? O passivo alcança D+1 até hoje em desligamento retroativo, com qual trilha?** LU-14 dá a direção. L-020 permite a exceção pela porta e exige que a célula denuncie a reescrita. O ramo atual conserva a linha e só carimba a denúncia por linha se for futura ou houver cobrança viva. O contrato de novembro que tratava dessas bordas foi retirado. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281–327`, `app/docs/PROMPTS.md:2421`, `app/docs/RELATO-ARQUIVO.md:45457`.
5. **O passivo deve excluir também afastamento no dia?** Para a origem, afastado com vínculo vigente deve ter célula e a ausência cobre o dia. Existe `afastado_hoje(colab, dia=..., para=...)`. A revisão registrou a opção de contexto de cobrança, mas a exclusão adicional do passivo ficou no contrato retirado. Para pago fora, o pré-requisito escrito é `competencia_ja_paga`; K6/K9 cobrem TXT e holerite, e a 09 guardada tem veto explícito no aval. `app/docs/PROMPTS.md:1328`, `app/ponto/turnos.py:2857`, `app/docs/RELATO-ARQUIVO.md:45461`, `app/docs/PROMPTS.md:2421`, `app/docs/PROMPTS.md:2328`, `app/folha/export.py:668–740`, `x_2_aval.txt:1`.

## 4. Contrato de entrada e matriz RED

**Unidade** é `(colaborador, dia do turno)`, única em `CelulaDia`. **Fonte** é a vigência da EC, a demissão e o estado do colaborador, a proveniência da célula e a batida atribuída pelos juízes existentes. A competência é a janela da empresa. **Universo diagnóstico da sonda** é toda célula `trabalha=True` com `data > data_demissao` atual nas competências 09–11/2026, incluindo editadas e agendas ainda não efetivadas para contagem separada. Ficam fora do numerador D, `False`, `None`, vínculo encerrado sem demissão no cadastro e a lacuna histórica de uma readmissão que já limpou D. **Universo de aplicação** fica menor: preservar editadas, com batida, exportadas e 09 guardada, e resolver as bordas acima antes de fechar a lista elegível. `app/escala/models.py:1820–1841`, `app/escala/models.py:1975`, `app/ponto/turnos.py:3099–3103`, `app/ponto/janelas.py:66–75`, `app/colaboradores/services/desligamento.py:145–164`, `app/colaboradores/services/desligamento.py:273–295`, `app/docs/CORTES.md:563–564`, `x_2_aval.txt:1`.

| Transição | RED pela regra |
|---|---|
| D−1 e D cobertos, dia de trabalho pelo ciclo | Preservar o último dia, o DNA e o realizado. D sem marca continua sem retenção. `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`, `app/escala/alimentacao.py:222–224`. |
| D+1 só com cauda de turno iniciado em D | Marca e minutos ficam em D. Zero trabalho novo em D+1 por causa da cauda. `app/docs/LEIS.md:119`. |
| D+1 efetivo, sem batida, EC aberta ou futura órfã | Zero nascimento `trabalha=True` nas duas entradas automáticas. Cadastro de escala e vínculo igual no antes/depois. `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:563`, `app/ponto/portas/celula.py:337–352`, `app/ponto/portas/celula.py:1033–1044`, `x_2_aval.txt:1`. |
| Dia fora do `data_fim` sem demissão ou depois de readmissão comprovada | Zero nascimento pela geradora vencida. O sucessor legítimo gera os próprios dias. `app/escala/alimentacao.py:213–224`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/docs/BACKLOG.md:1509`. |
| Agendado ainda ativo e afastado com EC vigente | Preservar o trecho vigente do aviso e as células do afastado. O RED do horizonte pós-D agendado depende da pergunta 1. `app/colaboradores/services/desligamento.py:140–164`, `app/docs/PROMPTS.md:1328`, `app/docs/CORTES.md:563`. |
| Célula editada, com batida própria, exportada ou 09 guardada | Após o passivo, zero alteração desses registros e da marca. Para a 09, incluir o gravado no selo de igualdade. Caso com marca pós-D segue para DP. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:161`, `x_2_aval.txt:1`. |
| Gerada existente, elegível no contrato final | Primeiro a origem. Depois, dry e apply devem concordar no conjunto de transições. Segunda passagem dá zero alteração. Trilha e reversão seguem a forma decidida na pergunta 4. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:144`, `x_2_aval.txt:1`. |

## 5. Menor cura na origem

- **Sítio:** uma decisão de nascimento compartilhada pelos dois ramos de `app/ponto/portas/celula.py`, antes do `True` automático do cron e da regeneração. No gerador, `vinculo_cobre_a_data` já responde pela vigência. `esta_desligado` já responde pelo estado. T4.2 `_fora` já responde pela exigibilidade pós-D, porém consulta batida, classifica a pessoa inteira e trata D por fato na ata. A decisão de nascimento pode reutilizar essas autoridades nos seus respectivos sentidos. Um juiz pronto para a combinação temporal com agenda e readmissão está [nao verificado]. Evitar trocar a cobertura geral da EC sem fechar o efeito no SQL e nos leitores de fallback. `app/ponto/portas/celula.py:337–352`, `app/ponto/portas/celula.py:1033–1044`, `app/escala/alimentacao.py:213–237`, `app/escala/alimentacao.py:281–298`, `app/escala/services/leitor_celula.py:38–67`.
- **Tamanho e rito:** dois pontos de chamada e uma decisão compartilhada. Estimativa de **10–20 linhas de produção** para a origem, fora REDs e dry [nao verificado]. O desenho usa os campos existentes e dispensa migration. É **mão única**. A L-126 reserva a porta de célula fora do construtor Codex. A constraint de vigência `NOT VALID` já está na migration 0041 da cópia. `app/escala/models.py:1820–1841`, `CLAUDE.md:159–160`, `bin/mao_unica.py:200–229`, `app/docs/LEIS.md:149`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:14`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:46`.
- **Absorção pelo mesmo sítio:** de DESLIGAR-ENCERRA-TUDO(a) e COMPLEMENTO-LAUDO entram o bloqueio de nascimento pela EC futura órfã e, depois, o passivo da célula já gerada pela porta. Fechar ou cancelar EC, sanear os 62 vínculos, zerar carimbo de previsto, migrar os leitores crus de (b)/(c) e liquidar disputas, perguntas e chamados de (d) têm outros escritores ou aval próprio. `app/docs/BACKLOG.md:1505–1509`, `app/docs/BACKLOG.md:2346`, `app/colaboradores/services/vinculo.py:639–669`, `app/escala/signals.py:137–151`, `x_2_aval.txt:1`.
- **Arquivos em comum, pelo anexo x_3:** `app/ponto/portas/celula.py` cruza **FOLHA-ONLINE-DEFASAGEM**, **FOLHA-MAIS-FERIADO**, **O10-D-PERMUTA*

[truncado em 20000 de 28579 caracteres]

## 17/12 11:27 · sessao 0fe85f29057a · LASTRO-PARTE-2-FILA-OPUS · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e o opus verificar os REDs | onde: app/ponto/services/dia_do_colab.py:154

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A saída civil de `00:00`, casada na véspera, virava órfã na frase | A frase conta `orfas` na ata da célula do dia consultado. [dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/dia_do_colab.py:154) | A saída continua na lista civil com todos os marcos isentos. Uma órfã lavrada aparece na frase mesmo quando outro marco recebeu batida. [test_dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:204) · [teste da órfã lavrada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:238) | A API do dia e a ficha do copiloto. [views_mensageria.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/views_mensageria.py:1993) · [ficha.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/colaboradores/services/ficha.py:282) | [nao verificado]
| Dois serviços decidiam a resposta por lâmpada | `leitura_da_lampada` publica `bateu`, `acendeu_por` e `marcou_as` com a mesma regra nos dois serviços. [lastro.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/lastro.py:401) | Compara as duas saídas e verifica que ambos chamam a função para dispensa, isenção, luz `00:00` e ata legada sem `acesa`. [test_diagnostico_escala.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:194) | Dia do colaborador e diagnóstico da escala. [dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/dia_do_colab.py:40) · [diagnostico_escala.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/diagnostico_escala.py:162) |
| `DuasAutoridadesDiscordandoTest` usava o relógio real | A classe congela o relógio em 19/11/2026 e fixa a data da fixture em 14/11/2026, preservando os cinco dias de diferença. [relógio da classe](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:253) · [data da fixture](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:279) | O teste existente cobra a frase da discordância. A data fixa foi conferida por AST. [teste da discordância](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:294) | A outra classe do arquivo usa o mesmo relógio congelado e uma data explícita. [DiaDoColabTests](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:39) | [nao verificado]

**Padrão literal do GLOSSÁRIO** — `Single Source of Truth / Aggregate Root`, alias `celula soberana / fonte unica`. A frase lê as órfãs lavradas pelo cartório. [GLOSSARIO.md](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/docs/GLOSSARIO.md:11) · [cartorio.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/cartorio.py:780)

**RED local** — Executei os corpos de oito métodos com carga simulada em memória. Os oito passaram na cópia. Na base `50db719b6bb668bc94cc9361d379050fde85870c`, o teste da véspera encontrou a frase indevida, o da órfã lavrada encontrou a frase ausente e o de paridade encontrou zero chamadas à leitura compartilhada. Os 15 mutantes falharam nas asserções indicadas abaixo e passaram individualmente em `git apply --check`. Suíte Django com banco, execução do teste de discordância e produção [nao verificado]. [RED da véspera](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:236) · [RED da órfã lavrada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:250) · [RED da leitura compartilhada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:220)

### Mutantes

Cada bloco é um patch independente sobre a cópia final, com caminhos relativos à raiz do Git.

**`c3_condicao_anterior.patch`** volta à lista civil quando nenhum marco foi batido. Cai no teste da saída da véspera. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:236) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -153,6 +153,5 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    orfas = (cel.ata or {}).get('orfas')
-    if orfas:
+    if batidas and not batidos:
         partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.'
-                      % len(orfas))
+                      % len(batidas))
     vivas = [p for p in perguntas if p['ainda_viva']]
```

**`c3_sem_frase.patch`** cala sempre a frase. Cai no teste da órfã lavrada. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:250) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -153,6 +153,2 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    orfas = (cel.ata or {}).get('orfas')
-    if orfas:
-        partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.'
-                      % len(orfas))
     vivas = [p for p in perguntas if p['ainda_viva']]
```

**`c3_leitura_propria_dia.patch`** troca a chamada compartilhada por uma leitura própria de `acesa` no dia. Cai na contagem de chamadas do dia. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:220)

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -37,5 +37,9 @@
             vistos.add(hora)
+            from ponto.services.lastro import como_acendeu
+            motivo, luz = como_acendeu(lamp, None) if lamp.get('acesa') else (None, None)
+            campos = {'bateu': motivo == 'batida', 'acendeu_por': motivo,
+                      'marcou_as': luz if motivo == 'batida' else None}
             marcos.append({
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **campos})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`c3_leitura_propria_diagnostico.patch`** faz a mesma troca no diagnóstico. Cai na contagem de chamadas do diagnóstico. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:221)

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -160,4 +160,8 @@
                     continue
+                from ponto.services.lastro import como_acendeu
+                motivo, luz = como_acendeu(lamp, None) if lamp.get('acesa') else (None, None)
+                campos = {'bateu': motivo == 'batida', 'acendeu_por': motivo,
+                          'marcou_as': luz if motivo == 'batida' else None}
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **campos})
         turnos, batidas, tipo_trocado = [], [], []
```

**`c3_hora_dispensa.patch`** publica o motivo da dispensa em `marcou_as` nos dois serviços. Cai no valor esperado da dispensa. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:216)

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -404,3 +404,3 @@
     bateu = acendeu_por == 'batida'
-    return {'bateu': bateu, 'acendeu_por': acendeu_por, 'marcou_as': luz if bateu else None}
+    return {'bateu': bateu, 'acendeu_por': acendeu_por, 'marcou_as': luz if bateu or acendeu_por == 'dispensa' else None}
 
```

#### Mutantes de c2 reescritos

**`d1_bateu.patch`** publica `acesa` como `bateu` no dia. A dispensa sai como batida. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -39,3 +39,3 @@
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **leitura_da_lampada(lamp), 'bateu': bool(lamp.get('acesa'))})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`d2_marcou.patch`** publica `justificativa` em `marcou_as` na dispensa do dia. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:152)

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -37,5 +37,8 @@
             vistos.add(hora)
+            campos = leitura_da_lampada(lamp)
+            if campos['acendeu_por'] == 'dispensa':
+                campos['marcou_as'] = lamp['dispensada']
             marcos.append({
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **campos})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`d3_faltou.patch`**, **`d4_dispensa.patch`** e **`d5_isencao.patch`** incluem a dispensa em `Faltou`, omitem a contagem de dispensas e omitem a contagem de isenções, respectivamente. [Teste de dispensa](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) · [teste de isenção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:169) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -148,3 +148,3 @@
     batidos = [m for m in marcos if m['bateu'] is True]
-    apagados = [m for m in marcos if m['bateu'] is False and m['acendeu_por'] is None]
+    apagados = [m for m in marcos if m['bateu'] is False]
     partes = ['%s. Eram %d marca(s) previstas e %d foi(ram) batida(s).%s'
```

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -124,3 +124,3 @@
                 'esperava nem cobrou marca nenhuma.' % manda)
-    dispensados = sum(m['acendeu_por'] == 'dispensa' for m in marcos)
+    dispensados = 0
     isentos = sum(m['acendeu_por'] == 'isencao' for m in marcos)
```

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -125,3 +125,3 @@
     dispensados = sum(m['acendeu_por'] == 'dispensa' for m in marcos)
-    isentos = sum(m['acendeu_por'] == 'isencao' for m in marcos)
+    isentos = 0
     dispensas_e_isencoes = ''
```

**`d6_apagada.patch`** força `acesa=True` na leitura do dia. A lâmpada legada com apenas `luz` sai como batida. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -39,3 +39,3 @@
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **leitura_da_lampada(dict(lamp, acesa=True))})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`e1_bateu.patch`**, **`e2_marcou.patch`**, **`e3_motivo.patch`** e **`e4_apagada.patch`** alteram o diagnóstico, respectivamente, para publicar `acesa` em `bateu`, publicar `justificativa` em `marcou_as`, apagar `acendeu_por` ou forçar `acesa=True` e voltar a sugerir **Corrigir tipo** para a lâmpada legada. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:147) [nao verificado]

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(lamp), 'bateu': bool(lamp.get('acesa'))})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -160,4 +160,7 @@
                     continue
+                campos = leitura_da_lampada(lamp)
+                if campos['acendeu_por'] == 'dispensa':
+                    campos['marcou_as'] = lamp['dispensada']
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **campos})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(lamp), 'acendeu_por': None})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(dict(lamp, acesa=True))})
         turnos, batidas, tipo_trocado = [], [], []
```

## 17/12 11:25 · sessao 8b924c347efd · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o Retrato com Django e certificar o RED | onde: app/folha/tests/test_retrato_porta_pelo_motivo.py:263

O cadastro passou a devolver os donos por data e os pais LIMBO-FOLGAS vivos. A Folha chama essa resposta e grava a orientação na publicação do dia. A comparação em memória reproduziu as mesmas publicações e gavetas em quatro cenários da base e da cópia. `app/escala/services/cadastro_realidade.py:206` · `app/folha/fora_da_folha.py:224` · `app/folha/fora_da_folha.py:260` · `app/folha/tests/test_bo_deise_destrava.py:185`

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A montagem na Folha importava `pais_limbo_vivos` e rompia a L-129 | `app/escala/services/cadastro_realidade.py:206` e `app/folha/fora_da_folha.py:224` | `test_o_leitor_so_le_a_tarefa` e `test_MORDE`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79` e `:90` | O beco lê os pais em `app/escala/services/cadastro_realidade.py:591`. O Retrato lê a orientação gravada em `app/folha/retrato_folha.py:1042`. |
| A lavra dublada do Retrato chegava ao ORM da escala | `app/folha/tests/test_retrato_porta_pelo_motivo.py:139` | Vínculo, editor, Plano de Folgas, gaveta e parcial, `app/folha/tests/test_retrato_porta_pelo_motivo.py:235`, `:241`, `:248`, `:263`, `:310`, `:313` e `:514` | Botão e fio único compartilham o dublê em `app/folha/tests/test_os6_botao_do_dia.py:19`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:110` e `:524`. O BO executa o cadastro real com fontes em memória em `app/folha/tests/test_bo_deise_destrava.py:138`. |

**Rodada sem banco.** BO 6/6, botão 4/4 e fio único 24/24. Na L-129, o selo executado via `unittest` passou de 2 falhas em 3 testes na base para 3/3 na cópia. `app/folha/tests/test_bo_deise_destrava.py:185` · `app/folha/tests/test_os6_botao_do_dia.py:116` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:202` · `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78`

**Retrato.** A sonda em memória reproduziu os nove REDs da base ao interceptar a tentativa de consulta ao ORM. Na cópia, oito cenários passaram e o nono chegou à renderização do fragmento. No módulo completo com dublês de Django, foram 18/20. A renderização do fragmento e o teste da view do PDF ficaram `[nao verificado]` porque faltam os componentes de Django neste ambiente. A suíte de 1.393 testes ficou `[nao verificado]`. `app/escala/alimentacao.py:75` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:263` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:412`

**Censo de dublês.** Os pontos adicionais que exercitam a mesma resposta são o botão e as duas lavras do fio único indicados na tabela. Os controles vizinhos de C5 e C6 usam `espelho_furo`, fora do recorte de folga indefinida. A relavra do acervo usa `espelho_cobrado` no caso examinado e ficou `[nao verificado]` em execução. `app/folha/tests/test_os6_botao_do_dia.py:87` · `app/folha/tests/test_os6_botao_do_dia_c5.py:155` · `app/folha/tests/test_os6_botao_do_dia_c6.py:41` · `app/chamados/tests/test_raiz_disputa_acervo.py:444`

### Mutantes

Os sete passaram por `git apply --check` individualmente. Na rodada de 34 testes por mutante, os resultados foram os seguintes. [nao verificado]

| Mutante | Alteração e resultado |
|---|---|
| m1 | Apaga a gravação da orientação. 6 falhas. `app/folha/tests/test_bo_deise_destrava.py:189` |
| m2 | Recoloca a instrução de responder na própria data da folga. 6 falhas. `app/folha/retrato_folha.py:1061` · `app/folha/tests/test_bo_deise_destrava.py:219` |
| m3 | Inclui a parcial e trata todas as candidatas como folga indefinida. 1 falha. `app/folha/tests/test_bo_deise_destrava.py:229` |
| m4 | Abre o Plano de Folgas sem consultar a permissão da tela. 1 falha. `app/folha/retrato_folha.py:1056` · `app/folha/tests/test_bo_deise_destrava.py:210` |
| m5 | Relê o cadastro ao abrir a gaveta. 6 falhas do BO e 4 erros adicionais por ausência de `django.core`. `app/folha/portas_retencao.py:249` · `app/folha/tests/test_bo_deise_destrava.py:253` · `app/folha/tests/test_os6_botao_do_dia.py:116` |
| m6 | Grava a orientação mesmo com folga definida. 2 falhas. `app/folha/tests/test_bo_deise_destrava.py:241` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:245` |
| m7 | Esvazia a resposta de folgas indefinidas, tratando todas como definidas. 6 falhas. `app/escala/services/cadastro_realidade.py:218` · `app/folha/tests/test_bo_deise_destrava.py:189` |

Patches deslocados e m7, para aplicar **um por vez** a partir da raiz da cópia.

**m1**

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -257,10 +257,6 @@
             _data, _f, _acao = (_publicacao[k] for k in ('data', 'fio', 'acao'))
             _datas.append(_data)
             if com_motivos_por_dia:
-                dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
-                    _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
-                        dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
             if _f == 'nao_sei':
```

**m3**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -205,8 +205,7 @@
 
 def folgas_indefinidas_do_mes(colabs, por_colab):
     """Devolve os donos por data de folga indefinida e os pais LIMBO-FOLGAS vivos por colaborador."""
-    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida'
-                       and 'PARCIAL_SEM_PERIODO' not in (d.get('protestos') or ())]
+    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida']
                   for cid, (_, dias) in por_colab.items()}
     candidatas = {cid: dias for cid, dias in candidatas.items() if dias}
     if not candidatas:
@@ -215,8 +214,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = candidatas
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

**m6**

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -258,7 +258,7 @@
             _datas.append(_data)
             if com_motivos_por_dia:
                 dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
+                if True:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
                         dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
```

**m7**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -215,8 +215,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = {}
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

## 17/12 11:25 · sessao ae7d07584b7a · - · - · origem=Ronald (tmux)

**Censo estático do bit `CelulaDia.trabalha`.** O varredor AST da cópia atribuiu oito escritas ORM ao modelo, todas em `app/ponto/portas/celula.py:341,352,725,734,940,1041,1054,1430`. A inspeção encontrou também a escrita indireta `315 → 323 → 1114`. Quatro operações gravam o bit: geração periódica (`1041`), regeneração (`315,341,352`, com delegação do dia em `872`), edição humana e troca de plantão (`725,734,812`) e reversão (`940`). O gerador enriquece apenas DNA no ramo histórico (`1054`). Lavra, carimbos e desfazer julgamento escrevem outros campos (`1203,1303,1374,1398,1413`). A cascata de exclusão de colaborador e o `SET_NULL` de geradora são declarados em `app/escala/models.py:1821,1832`. A cópia incremental lê o campo e repõe a janela só na sombra via `DELETE` e `COPY` (`bin/sombra_incremental.sh:32–37,51–68,70–82`). Procedimento do varredor em `app/core/censo_escritas.py:720–740`.

**Quem pode mudar.** A precedência usa o bit mesmo quando a geradora perdeu a vigência. Se a célula deixar de nascer, a precedência usa o vínculo que responder ou passa a `None`, com efeitos no fato trabalho, status, calendário e diagnóstico (`app/ponto/precedencia.py:348–368,376–414`, `app/ponto/status_dia.py:298,304`, `app/colaboradores/services/calendario.py:642`, `app/ponto/services/dia_do_colab.py:89,95–100,123–141`). A semana do posto perde o dia previsto se a pessoa integrar a semana (`app/escala/services/semana_do_posto.py:71–87,132–144`). Vigia de entrada perde candidatos cujas lâmpadas preenchiam as guardas (`app/ponto/services/vigia_entrada.py:124–143`). `EC.eh_dia_trabalho` cai na aritmética quando falta célula, logo vínculo aberto ou sucessor ainda pode gerar resposta de trabalho nos leitores dessa família; previsto e dinheiro só mudam se a fatia/vínculo e demais guardas os alcançarem (`app/escala/models.py:1226–1235`, `app/escala/utils.py:2417–2435`, `app/ponto/services/fechamento.py:232–241,935–951`). O150 não altera o contador do O155 neste passo; o cadastro do contador registra a opção (b) em `app/docs/BACKLOG.md:1601`; instrução de estacionar está no aval fornecido [nao verificado no disco].

**Quem já recorta.** A grade lavrada testa T4.2 antes do bit e dá `fora_vinculo` nas duas classes pós-demissão quando o cadastro diz desligado. Esse ramo atende folha, espelho, relatórios e consumidores do fio (`app/escala/services/leitor_celula.py:38–60,515–526`, `app/folha/export.py:338`, `app/ponto/services/espelho.py:543`, `app/relatorios/furos.py:155,220`, `app/chamados/services/materializacao.py:535,585`). Retenção e informativo de rescisão separam os públicos e recortam fim em D inclusivo (`app/folha/export.py:1340–1361,1395–1403,1433–1444`). O protesto de cadastro sem vínculo em dia de trabalho já exclui as duas classes (`app/ponto/supra_juiz.py:212–224`). A emissão de falta/parcial no cartório e o vigia de hora guardam com juiz de desligado; fábrica, reconciliação de grade, frota e diagnóstico de jornada filtram ativos nas respectivas entradas (`app/ponto/services/cartorio.py:2067,2132`, `app/ponto/services/vigia_de_hora.py:29,167`, `app/chamados/services/fabrica_da_celula.py:112,201`, `app/ponto/management/commands/reconciliar_grade.py:106`, `app/relatorios/dia_da_frota.py:37,50`, `app/escala/services/cadastro_realidade.py:291,297`). O estado atual é o critério desses filtros. Distribuição entre dados consistentes, inconsistentes e reativados [nao verificado].

**Ausente, `False` e `None` são contratos diferentes.** Veto compartilhado não veta se ausente, veta folga com `False`; falta de célula não absolve no reconciliador, enquanto `False` relavrado é candidato ao CSF, sujeito a guardas; `None` é limbo e pode cobrar (`app/ponto/marcos.py:202–210`, `app/chamados/reconciliador.py:1220–1234,1710–1734`, `app/chamados/juizes.py:507–522`).

**Inventário complementar.** Foram 38 módulos Python de `app` com leitura/consumo literal do campo ou seu insumo, incluindo escritores que comparam, excluindo comentários, testes, migrações e falsos positivos. Os demais sítios do levantamento, além dos acima: [nao verificado]

- Tela, turno e cadastro: `app/escala/models.py:1984`, `app/escala/folgas.py:90,756,766,824`, `app/escala/servico_jornada.py:272,310`, `app/escala/utils.py:1056`, `app/escala/services/furos_diarios.py:314–315`, `app/escala/services/propositor.py:474,485`, `app/colaboradores/services/calendario.py:871–873`, `app/colaboradores/services/feriado_do_posto.py:98,429,457–458`, `app/pautas/services.py:457`. A prévia do plano exibe o valor em JS em `app/templates/escala/plano_folgas.html:162`. A API expõe resultados das autoridades em `app/api/views.py:266,914,1551`, `app/api/views_core.py:252`, `app/api/views_mensageria.py:1843–1844,1992–1993,2096–2100`.
- Fio, mérito e diagnóstico: `app/chamados/juizes.py:731`, `app/chamados/services/fabrica_da_celula.py:228`, `app/chamados/services/fila_por_causa.py:202–210`, `app/ponto/supra_juiz.py:91,345,621,638`, `app/ponto/services/cartorio.py:1375,1469,1609,2451,2510`, `app/ponto/services/flip_auto.py:218–223`, `app/ponto/services/passivo_s84.py:96`, `app/ponto/services/esmeril_espelho.py:71,128,130`, `app/ponto/services/vigia_cadastro_futuro.py:85–88`, `app/ponto/services/vigia_entrada.py:81`.
- Auditoria e medidores: `app/chamados/management/commands/auditar_invariantes_chamados.py:379,1468,1567`, `app/chamados/management/commands/medir_ramo_slot_celula.py:219`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118`, `app/escala/management/commands/celulas_contra_o_template.py:29,46`, `app/ponto/management/commands/censo_fase_12x36.py:393`, `app/ponto/management/commands/dna_x_batida_real.py:59,65`, `app/ponto/management/commands/plano_b_no_dinheiro.py:142–144`, `app/ponto/management/commands/tripwire_celulas.py:30,98,259,340`, `bin/r5_idempotencia_frota.py:53–56`. Cada medida só muda se o dia integrar sua seleção, e contagens por leitor [nao verificado]. Cobertura de acessos externos ou dinâmicos fora da cópia [nao verificado].

_3744 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
