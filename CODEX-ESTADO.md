# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 18:14** · publicado em **20/12/2026 18:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 18:14 · sessao 14c20919d728 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: executar as tres medidas na sombra com a arvore f21f | onde: app/docs/CORTES.md:717

## 1. Condições da medida

As três sondas medem comportamentos específicos da obra. A correspondência com a main `52c5cb239` está [nao verificado].

O envelope aceita `SONDA_ARVORE=<copia>/app` juntamente com `--sombra`, permitindo consultar o banco de ensaio pelo código da f21f. `bin/sonda_leitura.sh:227-240`.

Cada sonda tem limite de 240 segundos no Python, transação somente leitura, rollback obrigatório e saída agregada. O tempo necessário para completar a frota está [nao verificado]. Uma execução parcial impede concluir que o impacto está abaixo do limite legal. `app/docs/CORTES.md:717`.

A competência é determinada pela janela da empresa. A entrega é determinada pelo TXT vigente, pela função `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)`. `app/folha/export.py:47,668-707`.

## 2. Proteção legada

**Onde roda:** sombra f21f. A reprodução legada que interessa à medida está na guarda específica da obra. `app/ponto/services/cartorio.py:1467-1494`.

**Autoridade:** `julgar_celula(colaborador, data, *, agora=None, apply_=True, write=None, forcar=False, teto_de_hoje=False, toque=False)`. A sonda observa a guarda real durante o julgamento forçado, em modo leitura. `app/ponto/services/cartorio.py:2533-2624`.

A trilha da reversão registra o DNA anterior e o restaurado, permitindo distinguir exposição de alteração comprovada. `app/ponto/portas/celula.py:1366,1381-1386`.

SONDA i1:

```python
import io
import logging
import signal
import sys
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr

from django.db import connection, transaction
from django.db.models import F, Q
from django.utils import timezone

from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia, EscalaColaborador
from escala.services.regeneracao import reescrita_da_celula
from folha.export import janela_competencia
from chamados.services.vigia_fio import competencia_do_dia_entregue
from ponto.janelas import janela_atual
from ponto.services import cartorio

MESES = (10, 11, 12)
S = defaultdict(set)
memo = {}
agora = timezone.now()


def dna_anterior(cel, reescrita):
    if reescrita == cel.editada_em:
        qs = LogAuditoria.objects.filter(
            acao="editar_dia",
            modelo="CelulaDia",
            objeto_id=cel.pk,
        )
        origem = "edicao"
    elif cel.dna_anterior:
        return cel.dna_anterior, "regeneracao"
    else:
        qs = LogAuditoria.objects.filter(
            acao="regenerar_celulas_vinculo",
            modelo="EscalaColaborador",
            objeto_id__in=EscalaColaborador.objects.filter(
                colaborador_id=cel.colaborador_id
            ).values("pk"),
            descricao__startswith=f"celula {cel.data} REVERTIDA ",
            valor_depois__revertida=True,
        )
        origem = "reversao"

    antes = qs.filter(
        criado_em__gte=reescrita,
        valor_depois__dna=cel.dna,
    ).order_by(
        "criado_em", "pk"
    ).values_list("valor_antes", flat=True).first()

    return (antes or {}).get("dna"), origem


def consultar_guarda(cel):
    resultado = set()

    def tracer(frame, event, arg):
        if (
            event != "call"
            or frame.f_code.co_name != "_proteger_ata_entregue"
            or frame.f_globals is not vars(cartorio)
        ):
            return None

        entrou_reproducao_legada = False

        def local(f, evento, valor):
            nonlocal entrou_reproducao_legada

            # cartorio.py:1486
            if evento == "line" and f.f_lineno == 1486:
                entrou_reproducao_legada = not f.f_locals["reproduz"]

            if evento == "return":
                resultado.add("guarda_examinada")
                if valor is True:
                    if entrou_reproducao_legada:
                        resultado.add("pulo_mesma_versao")
                    elif (
                        f.f_locals.get("reproduz") is True
                        and "comum" not in f.f_locals
                    ):
                        resultado.add("pulo_versao_anterior")
            return local

        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)
    try:
        cartorio.julgar_celula(
            cel.colaborador,
            cel.data,
            agora=agora,
            apply_=False,
            forcar=True,
        )
    finally:
        sys.settrace(anterior)

    return resultado


def medir():
    janelas = [
        janela_competencia(e, m, 2026)
        for e in Empresa.objects.all()
        for m in MESES
    ]
    if not janelas:
        return

    qs = CelulaDia.objects.filter(
        data__gte=min(j[0] for j in janelas),
        data__lte=max(j[1] for j in janelas),
        julgada_em__isnull=False,
        dna__intervalo_livre=True,
        impressao__regex=r"^[0-9a-f]{64}$",
    ).filter(
        Q(regenerada_em__gt=F("julgada_em"))
        | Q(editada_em__gt=F("julgada_em"))
    ).select_related("colaborador__empresa").order_by("pk")

    alvos = []

    for cel in qs.iterator(chunk_size=500):
        emp = cel.colaborador.empresa
        fim = janela_atual(cel.data, emp)[1]

        if fim.year != 2026 or fim.month not in MESES:
            continue

        ata = cel.ata or {}
        if any(ata.get(x) for x in (
            "batida_sem_par",
            "marcos_intervalo_faltantes",
            "marcos_intervalo_acesos",
        )):
            continue

        reescrita = reescrita_da_celula(
            cel.regenerada_em, cel.editada_em
        )
        if reescrita is None or reescrita <= cel.julgada_em:
            continue

        k = (fim.month, cel.colaborador_id, cel.data)
        S["universo"].add(k)

        entregue = competencia_do_dia_entregue(
            cel.data, emp, memo=memo
        )
        if entregue:
            S["entregues"].add(k)

        versao = cartorio.versao_para(cel.data, emp) or 0
        if versao < cartorio.VERSAO_INTERVALO_ESCALAR:
            S["fora_horizonte"].add(k)
            continue

        if entregue:
            S["alvos"].add(k)
            alvos.append((cel, reescrita, k))

    for cel, reescrita, k in alvos:
        observacao = consultar_guarda(cel)
        S["julgados"].add(k)

        for rotulo in observacao:
            S[rotulo].add(k)

        if "guarda_examinada" not in observacao:
            S["sem_guarda_examinada"].add(k)

        if not observacao.intersection({
            "pulo_mesma_versao",
            "pulo_versao_anterior",
        }):
            continue

        S["pulos_legados"].add(k)

        antes, origem = dna_anterior(cel, reescrita)

        if not isinstance(antes, dict):
            S["trilha_inconclusiva"].add(k)
            continue

        atual = cel.dna
        if (
            antes != atual
            and antes.get("dna_versao") == atual.get("dna_versao")
            and antes.get("marcos") == atual.get("marcos")
        ):
            S["afetados"].add(k)
            S["afetados_" + origem].add(k)

            if "pulo_mesma_versao" in observacao:
                S["afetados_mesma_versao"].add(k)
        else:
            S["trilha_sem_contraexemplo"].add(k)


class Prazo(BaseException):
    pass


def interromper(*_):
    raise Prazo()


estado = "completo"
logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, interromper)
signal.setitimer(signal.ITIMER_REAL, 240)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '10000ms'")

            with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
                medir()
        finally:
            transaction.set_rollback(True)
except Prazo:
    estado = "parcial_prazo"
except Exception:
    estado = "parcial_erro"
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)

print(f"S1 estado={estado} universo_execucoes=1")

bases = {
    "entregues": "universo",
    "fora_horizonte": "universo",
    "alvos": "universo",
    "julgados": "alvos",
    "guarda_examinada": "alvos",
    "sem_guarda_examinada": "alvos",
    "pulos_legados": "guarda_examinada",
    "pulo_mesma_versao": "guarda_examinada",
    "pulo_versao_anterior": "guarda_examinada",
    "afetados": "alvos",
    "afetados_mesma_versao": "alvos",
    "afetados_reversao": "alvos",
    "afetados_regeneracao": "alvos",
    "afetados_edicao": "alvos",
    "trilha_inconclusiva": "pulos_legados",
    "trilha_sem_contraexemplo": "pulos_legados",
}

for mes in (*MESES, "total"):
    def recorte(nome):
        return {k for k in S[nome] if mes == "total" or k[0] == mes}

    for rotulo, base in bases.items():
        a, b = recorte(rotulo), recorte(base)
        print(
            f"S1 comp={mes} medida={rotulo} universo={base} "
            f"colabs={len({k[1] for k in a})}/{len({k[1] for k in b})} "
            f"dia_colab={len(a)}/{len(b)}"
        )
```

### O que os números respondem

| Medida | Resposta ao LAÇO |
|---|---|
| `alvos` | Universo entregue exposto à reprodução legada após reescrita. `cartorio.py:1476-1494` |
| `afetados_mesma_versao` | Bloqueio específico da f21f com mudança de DNA comprovada. `cartorio.py:1486` |
| `afetados_reversao` | Casos com testemunha da reversão registrada. `portas/celula.py:1381-1386` |
| `trilha_inconclusiva` | Pulos observados cuja alteração anterior precisa de comprovação. |
| Dinheiro errado exportado | [nao verificado]. |

O `total` deduplica colaboradores entre as três competências. A proteção medida responde pela relavratura impedida. O efeito financeiro exige comprovação adicional. `app/ponto/services/cartorio.py:1742-1746`.

## 3. Reconciliador de cobranças escalares antigas

**Onde roda:** sombra f21f. A sobreposição da ata antiga, o CREATE escalar e a inibição da retratação pertencem ao comportamento examinado da obra. `app/ponto/management/commands/reconciliar_grade.py:193-201,242-247,308-323`.

**Autoridades conferidas:**

- `Command.handle(self, *a, **o)` e `_relavrar_orfa(self, ch, marks, apply)`. `app/ponto/management/commands/reconciliar_grade.py:73,449`.
- `classificar_falta(colaborador, data_evento, celulas=None, *, carga=None, agora=None)`. `app/escala/servico_jornada.py:280`.
- `periodos_do_dia(celula, tipo_escala, *, com_intervalo=True, vinculos_por_id=None, ata_recusada=False, conferir_tipo_nominal=False, contexto_intervalo=None, batidas_para_perguntas=None, turnos_para_perguntas=())`. `app/ponto/juiz_batida.py:1305-1307`.

A sonda usa o comando real em shadow. A seleção em memória, após colher seu universo, restringe o processamento às pessoas com ata escalar no período. A presença dessa ata é condição necessária da sobreposição investigada. `app/ponto/management/commands/reconciliar_grade.py:82-105,193-201`.

SONDA i2:

```python
import io
import logging
import signal
import sys
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from types import SimpleNamespace

from django.db import connection, transaction

from colaboradores.models import Empresa
from escala.alimentacao import celulas_do_periodo
from escala.servico_jornada import classificar_falta
from folha.export import competencia_entregue, janela_competencia
from ponto.marcos import marco_escalar
from ponto.juiz_batida import periodos_do_dia
from ponto.services import cartorio
from ponto.management.commands import reconciliar_grade as RG

MESES = (10, 11, 12)
S = defaultdict(set)
U = set()
UCAND = set()
UGRADE = set()
UENTREGUE = set()
entregues = set()


def identidade(m):
    return (m.get("marco"), m.get("motivo"), m.get("tipo"), m.get("hora"))


def julgar_atual(colab, data, agora):
    atual = None

    def tracer(frame, event, arg):
        if (
            event == "call"
            and frame.f_code is cartorio._julgar_colab_corpo.__code__
        ):
            return local
        return None

    def local(frame, event, arg):
        nonlocal atual

        # Ata atual, imediatamente antes da guarda de entrega.
        # cartorio.py:1701
        if event != "line" or frame.f_lineno != 1701:
            return local

        l = frame.f_locals
        cel, dia = l["cel"], l["dia"]

        if cel.data != data or dia is None:
            return local

        # Condições da publicação escalar real, cartorio.py:1773-1776.
        if (
            l["classe_vinculo"].dispensa_falta_de_batida
            or l["_isento"]
            or cel.trabalha is not True
            or (cel.dna or {}).get("intervalo_livre") is not True
            or dia.get("tipo_dia") != "trabalho"
            or dia.get("justificado")
            or not l["_turno_encerrado"](data)
            or (l["_regra_do_dia"](data) or 0)
                < cartorio.VERSAO_INTERVALO_ESCALAR
        ):
            atual = set()
            return local

        ec = l["vinculo_da_lavra"](data)
        if ec is None:
            return local

        n_bat = sum(
            isinstance(x, dict)
            and not x.get("missing")
            and not x.get("dispensada")
            for x in (dia.get("celulas") or [])
        ) + len(dia.get("orfas") or [])

        turnos = (
            tuple(t for t in l["_turnos_para_intervalo"]()
                  if t.data_turno == data)
            if n_bat > 2 else ()
        )

        testemunha = SimpleNamespace(
            data=data,
            dna=cel.dna,
            ata=l["ata"],
            colaborador_id=colab.pk,
            escala_geradora_id=cel.escala_geradora_id,
        )

        resposta = periodos_do_dia(
            testemunha,
            ec.tipo_escala,
            vinculos_por_id={ec.pk: ec},
            batidas_para_perguntas=(
                n_bat, tuple(b.timestamp for b in l["bs"])
            ),
            turnos_para_perguntas=turnos,
        )

        atual = {
            identidade(m)
            for m in resposta.get("marcos_intervalo_faltantes", []) or []
            if marco_escalar(m)
        }
        return local

    anterior = sys.gettrace()
    sys.settrace(tracer)
    try:
        cartorio.julgar_celula(
            colab, data, agora=agora, apply_=False, forcar=True
        )
    finally:
        sys.settrace(anterior)

    return atual


def medir_competencia(emp, mes):
    ini, fim = janela_competencia(emp, mes, 2026)
    entregue = competencia_entregue(emp.pk, mes, 2026)

    overlays = {}
    acoes = {}
    existentes = {}
    retratados = set()
    instante = None

    def tracer(frame, event, arg):
        if event != "call":
            return None
        if frame.f_code is RG.Command.handle.__code__:
            return comando
        if frame.f_code is RG.Command._relavrar_orfa.__code__:
            return orfa
        return None

    def orfa(frame, event, arg):
        if event == "return":
            pai = frame.f_back
            if pai.f_code is RG.Command.handle.__code__:
                l = pai.f_locals
                k = (mes, l["c"].pk, l["dt"])
                acoes[k] = arg or "KEEP"
        return orfa

    def comando(frame, event, arg):
        nonlocal instante

        if event != "line":
            return comando

        l = frame.f_locals
        linha = frame.f_lineno

        # Universo original do comando, antes da carga histórica, :105.
        if linha == 105:
            instante = l["_agora_do_ato"]
            colabs = l["colabs"]
            ids = [c.pk for c in colabs]

            U.update((mes, cid) for cid in ids)
            if entregue:
                UENTREGUE.update((mes, cid) for cid in ids)

            carga = celulas_do_periodo(ids, ini, fim)
            candidatos = set()

            for (cid, dt), cel in carga.items():
                if (
                    dt < l["hoje"]
                    and cel.trabalha is True
                    and (cel.dna or {}).get("intervalo_livre") is True
                    and any(
                        marco_escalar(m)
                        for m in (cel.ata or {}).get(
                            "marcos_intervalo_faltantes", []
                        )
                    )
                ):
                    k = (mes, cid, dt)
                    S["atas_escalares"].add(k)
                    candidatos.add(cid)
                    if entregue:
                        entregues.add(k)

            UCAND.update((mes, cid) for cid in candidatos)

            # Poda em memória. Os demais não podem entrar no ramo :200.
            colabs[:] = [c for c in colabs if c.pk in candidatos]

        elif linha == 193:
            UGRADE.add((mes, l["c"].pk))

        elif linha == 200:
            k = (mes, l["c"].pk, l["dt"])
            overlays[k] = (
                l["c"],
                list(l["escalares"]),
                list(l["furo"].get(l["dt"], [])),
            )
            S["sobreposicao"].add(k)

        elif linha == 227:
            ck = (mes, l["c"].pk)
            existentes.setdefault(
                ck,
                (list(l["existing"]), dict(l["por_dia"])),
            )

        elif linha == 229:
            k = (mes, l["c"].pk, l["dt"])
            acoes[k] = "SUPPRESS_SUBST"

        elif linha == 244:
            k = (mes, l["c"].pk, l["dt"])
            acoes[k] = "CREATE"

        elif linha == 337:
            retratados.update(r[3] for r in l["retracts"])

        return comando

    cmd = RG.Command(stdout=io.StringIO(), stderr=io.StringIO())
    anterior = sys.gettrace()

    sys.settrace(tracer)
    try:
        cmd.handle(
            apply=False,
            empresa=str(emp.pk),
            ref=fim.isoformat(),
            dias=(fim - ini).days + 1,
            limit=0,
            so_retratar=False,
            verbosity=0,
        )
    finally:
        sys.settrace(anterior)

    for k, (colab, antigos, nominais) in overlays.items():
        dt = k[2]
        acao = acoes.get(k)
        if acao is None:
            S["acao_indeterminada"].add(k)
            continue

        if acao == "SUPPRESS_SUBST":
            S["cobertos"].add(k)
            continue

        S["acoes_observadas"].add(k)

        tipo, motivo, _ = classificar_falta(
            colab, dt, agora=instante
        )
        isento = RG.isento_art62(colab)

        if not motivo:
            S["lei_nominal_cala"].add(k)

        if nominais:
            S["nominal_descartado_grade"].add(k)
            if not isento and any(
                m[0] == motivo and m[1] == tipo for m in nominais
            ):
                S["nominal_descartado_confirmado"].add(k)

        vigentes = (
            set() if isento else julgar_atual(colab, dt, instante)
        )

        if vigentes is None:
            S["juizo_atual_indeterminado"].add(k)
            continue

        S["juizo_atual_obtido"].add(k)
        anteriores = {identidade(m) for m in antigos}
        obsoletas = anteriores - vigentes

        if not obsoletas:
            S["escalares_conservados_legitimos"].add(k)
            continue

        S["escalares_obsoletos"].add(k)

        if acao == "CREATE":
            S["create_com_escalar_obsoleto"].add(k)

            if not vigentes and (isento or motivo is None):
                S["create_falso"].add(k)

            if isento:
                S["create_falso_isento"].add(k)

        if acao.startswith("ORFA_"):
            S[acao.lower() + "_obsoleta"].add(k)

        existentes_colab, por_dia = existentes.get(
            (mes, colab.pk), ([], {})
        )

        ch = por_dia.get(dt)
        if (
            ch is not None
            and ch.pk not in retratados
        ):
            ctx = ch.contexto_json or {}
            cobradas = {
                identidade(m)
                for m in ctx.get("marcos_faltantes", []) or []
            

[truncado em 20000 de 41617 caracteres]

## 20/12 18:13 · sessao 90e022dcbd6a · MAPA-TRAVAS · sonda · origem=Code

RESUMO: obra | proximo: corrigir a ordem Colaborador → User na porta de credenciais | onde: app/core/credenciais.py:55

**Sonda f4 completa: 1/1**, conforme dado raspado. Execução independente [nao verificado].

### 1. JÁ FAZ?

- **Normalização:** já valida o formato de CPF/CNPJ e aborta diante de identificadores inválidos. Ainda escreve Colaborador antes de Empresa, ordem inversa à do fechamento mensal. `app/colaboradores/management/commands/normalizar_identificadores.py:89-112`, `app/ponto/services/fechamento.py:2323-2325`.
- **Credenciais:** falta ordenar as escritas. O reset grava User antes de Colaborador. O desligamento trava Colaborador antes de bloquear User. O reset também executa `u.save()` integral, permitindo sobrescrever um estado de acesso anteriormente lido. `app/core/credenciais.py:53-57`, `app/colaboradores/services/desligamento.py:158,230-231`.

### 2. QUANTO AFETA?

Números do dado raspado, segundo os seletores indicados.

| População | Colabs distintos | Dia-colab | Colabs / dia-colab exportados |
|---|---:|---:|---:|
| CPF candidato | 0 | 0 | 0 / 0 |
| CNPJ candidato | 0 | 0 | 0 / 0 |
| Mesmo par C-E | 0 | 0 | 0 / 0 |
| Senha padrão | 264 | 3.819 | 0 / 0 |
| Senha force | 1.016 | 54.034 | 0 / 0 |
| Padrão já desligado | 220 | 702 | 0 / 0 |
| Force já desligado | 443 | 9.076 | 0 / 0 |

Seletores: `app/colaboradores/management/commands/normalizar_identificadores.py:31-55`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-48`, `app/colaboradores/services/desligamento.py:27-54`, `app/folha/export.py:668-707`.

- CPF planejados/inválidos: 0/1.016. CNPJ planejados/inválidos: 0/7.
- Reset, desligamento consumado, coincidência entre ambos e carimbos mensais: todos 0/0 no dado raspado.
- Dinheiro errado efetivamente exportado e colaboradores prejudicados por corrida [nao verificado].

### 3. CABE NA ORIGEM?

- **Normalização — saída simples.** Aviso de cadastro já normalizado, com zero candidatos atuais. `app/colaboradores/management/commands/normalizar_identificadores.py:99-102`.
- **Credenciais — obra.** Pela exposição medida, inclusive 220 desligados aptos no modo padrão. A correção cabe na porta existente, adquirindo Colaborador antes de User e relendo sob a trava. Um aviso isolado não resolve a concorrência. `app/chamados/models.py:3239-3282`, `app/core/credenciais.py:47-64`. Critério `CLAUDE.md:233-238`.

### Limites da sonda

- **Superestima:** aptidão para reset e células existentes medem exposição potencial. Necessidade real de reset e dano consumado [nao verificado]. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-62`.
- **Subestima:** auditoria best effort e transações abortadas podem escapar da contagem. `app/core/auditoria.py:17-27`.
- **Subestima:** normalizações anteriores e derivações mensais substituídas ou invalidadas escapam da fotografia atual. `app/colaboradores/services/colaborador.py:164-173`, `app/ponto/services/fechamento.py:1384,1434,2069`.
- A exportação é julgada pela competência da empresa atual e pela vigência do TXT. Histórico de transferências e valores efetivamente entregues [nao verificado]. `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-707`.

**Parecer:** obra para credenciais pelo alcance potencial superior ao corte de dez colaboradores. Saída simples para normalização. Ocorrência efetiva da corrida [nao verificado]. `CLAUDE.md:233-238`.

## 20/12 18:10 · sessao 0a106a9ef48e · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar f3 como inventário sem lacunas atuais | onde: CLAUDE.md:233-238

**Sonda f3 concluída 1/1.** Recorte desde 21/09/2026 até a execução (`mede.py:18-20,155`, anexo).

### 1. JÁ FAZ?

Sim, parcialmente. O `save()` já calcula a próxima matrícula, trava o colaborador de maior matrícula e relê o máximo (`app/colaboradores/models.py:427-439`).

Persistem duas fragilidades:

- A edição completa pode adquirir a trava do colaborador editado antes da trava do alocador (`app/colaboradores/services/colaborador.py:84-92,152-160`).
- A edição parcial pode calcular uma matrícula sem persistir esse campo (`app/colaboradores/services/colaborador.py:126-148`, `app/colaboradores/models.py:419-439`).

### 2. QUANTO AFETA?

| Medida | Colabs distintos | Dia-colab | Colabs em entregue | Fonte |
|---|---:|---:|---:|---|
| Matrícula ausente atual | 0/1016 | — | — | `mede.py:99-101` |
| Atos com trilha | 538 | 624 | 0 | `mede.py:103` |
| Última atualização | 532 | 532 | 0 | `mede.py:105-116` |
| Edição genérica | 171 | 176 | 0 | `mede.py:105-116` |
| Adição ao posto | 20 | 21 | 0 | `mede.py:105-116` |
| Transferência | 80 | 100 | 0 | `mede.py:105-116` |
| Adição e transferência no mesmo dia | 0/99 | 0/121 | 0 | `mede.py:118-121` |
| Adição e edição no mesmo dia | 0/190 | 0/197 | 0 | `mede.py:127-130` |
| Adição e última atualização no mesmo dia | 1/537 | 1/552 | 0 | `mede.py:131-134` |
| Atos de atualmente sem matrícula | 0 | 0 | 0 | `mede.py:136-139` |

Todos os dia-colab em competência entregue também resultaram em zero (`mede.py:89-97`, anexo).

Os 538 colaboradores representam alcance observado das trilhas. O número comprovado de vítimas de corrida permanece [nao verificado].

Dinheiro errado já exportado [nao verificado]. O identificador utilizado no TXT é `codigo_dominio` (`app/folha/export.py:838-850`).

### 3. CABE NA ORIGEM?

Sim. A alocação está concentrada no `Colaborador.save()` e as operações passam pela porta existente de colaborador (`app/colaboradores/models.py:415-439`, `app/colaboradores/services/colaborador.py:126-160`).

Para a população atualmente medida, basta registrar a ausência de pendências cadastrais, conforme o critério da ENTRADA-DE-OBRA (`CLAUDE.md:233-238`, `mede.py:99-101`).

### O que a sonda subestima ou superestima

- **Subestima** episódios históricos porque usa a matrícula atual, o último carimbo de atualização e trilhas selecionadas. Transações abortadas e matrículas posteriormente preenchidas permanecem [nao verificado] (`mede.py:37-84`).
- **Superestima** possíveis conflitos ao considerar edições genéricas e coincidências por dia civil como aproximação de concorrência (`mede.py:57-66,118-134`).
- **Pode subestimar ou superestimar** a exposição a competências entregues ao usar a empresa atual e o dia do ato. A transferência pode mudar a empresa do colaborador (`mede.py:22-35,90`, `app/colaboradores/views.py:1514-1529`).

**Veredito:** saída simples pelo dano cadastral observado de zero colaboradores, sem ocorrência medida em competência entregue. A dimensão histórica do risco de concorrência permanece [nao verificado] (`CLAUDE.md:233-238`, `mede.py:99-139`).

## 20/12 18:09 · sessao 1d7ea0aae488 · - · - · origem=Ronald (tmux)

**Sonda 2 — sombra f21f.** O comportamento escalar introduzido em `reconciliar_grade.py:193-201,242-247,308-312` é específico da obra. Correspondência com main 52c5cb239 [nao verificado].

O `Command.handle` com `apply=False` permite capturar o comportamento real, mantendo o universo e a janela do comando, com saída absorvida em memória. Pontos de captura:

| Linha em `app/ponto/management/commands/reconciliar_grade.py` | Informação |
|---|---|
| 98–105 | Universo real e histórico para piso |
| 119 | Falha da grade |
| 200 | Escalares antigos e marcas nominais que serão descartadas |
| 227 | Cobranças existentes, datas reivindicadas e índice das órfãs |
| 229 | Cobertura que suprime a cobrança |
| 240 | `KEEP` ou resultado real de `_relavrar_orfa(..., False)` |
| 244 | CREATE escalar contado |
| 323 | Chamado que seria retratado |

A comparação vigente deve reconstruir a testemunha antes da proteção da competência em `app/ponto/services/cartorio.py:1701`, dentro de `julgar_celula(..., apply_=False, forcar=True)`. A chamada a `periodos_do_dia` precisa receber a ata recém-construída e `batidas_para_perguntas`, de acordo com `cartorio.py:1759-1787` e `juiz_batida.py:1305`. Sem essa testemunha, o juiz relê os escalares antigos. `juiz_batida.py:796-799`.

A classificação nominal usa `classificar_falta(colaborador, data_evento, celulas=None, *, carga=None, agora=None)` em `app/escala/servico_jornada.py:280`. Sua resposta isolada não demonstra invalidez do escalar antigo, pois um dia nominalmente limpo pode dever a pausa escalar. `app/escala/servico_jornada.py:420-487`.

Contar distintos colaboradores e dias-colaborador com escalar obsoleto, CREATE falso, `ORFA_DRY`, `ORFA_JA_CONFERE`, `ORFA_FIO_PRESO`, cobrança vigente sem RETRACT e marca nominal descartada ainda devida. Cobranças cobertas e respostas indeterminadas devem ter contadores próprios. `reconciliar_grade.py:227-247,284-323,449-494`.

A ausência de atas escalares persistidas mede o estado capturado. A incidência futura sob a obra permanece [nao verificado]. A medida não estabelece dinheiro errado exportado, e o fechamento da regra do laço depende da sonda financeira. `app/docs/CORTES.md:717`.

Nenhuma sonda executada. Nenhum arquivo alterado.

## 20/12 18:08 · sessao 9356e81c3e42 · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar aviso de universo auditado vazio no RELATO e BACKLOG | onde: CLAUDE.md:233-238

### Saída da f2

`f2 sonda completa / pedida 1/1`. Todos os indicadores retornaram `0/0` no dado raspado, cujo universo inicial é a auditoria `regul_retorno` desde 21/09/2026. `mede.py:25-78` (anexo).

### ENTRADA-DE-OBRA

**1. JÁ FAZ? Parcialmente.**

A regularização já usa o pareador oficial para verificar se o turno está aberto. Entretanto, realiza essa verificação antes da transação e escreve a justificativa antes de tratar os chamados. A aprovação do DP já adquire os donos antes de travar a justificativa. `app/ponto/services/regularizacao.py:60-104`, `app/ponto/services/justificativa.py:319-335`.

**2. QUANTO AFETA?**

| Indicador | Resultado |
|---|---:|
| Atos auditados | 0 |
| Justificativas referidas | 0 |
| Colaboradores distintos | 0 |
| Dia-colab | 0 |
| Colaboradores em competência entregue | 0 |
| Dia-colab em competência entregue | 0 |
| Justificativas comparadas nos dois TXT | 0 |

Fonte dos números: dado raspado da f2. Universo definido em `mede.py:25-78` (anexo).

Dinheiro errado já exportado permanece [nao verificado]. O universo vazio deixou a comparação financeira sem casos.

**3. CABE NA ORIGEM? Sim.**

A própria regularização dispõe do pareador, e a aprovação oferece o molde existente de aquisição dos donos. Pelo alcance observado, cabe um aviso simples. `app/ponto/services/regularizacao.py:60-104`, `app/ponto/services/justificativa.py:319-335`, `CLAUDE.md:233-238`.

### Limitações da sonda

- **Subestima:** a auditoria admite falhas sem desfazer o ato de negócio. Regularizações sem trilha ficam fora da população medida. `app/core/observ.py:94-154`.
- **Subestima:** ausências intermediárias e estados históricos posteriormente alterados ficam fora da contagem dos dias atuais das justificativas. `app/ponto/services/regularizacao.py:98-121`.
- **Superestima potencialmente:** a auditoria também registra regularizações que encontraram justificativas com saída já informada. Coincidência de atos no mesmo dia civil pode incluir operações sucessivas sem corrida. `app/ponto/services/regularizacao.py:98-104,143-151`.
- **Limite financeiro:** a comparação usa fechamentos gravados, sem reapuração. Dinheiro incorreto atribuível à concorrência permanece [nao verificado]. `app/folha/export.py:802-821`.

**Veredicto:** saída simples para o universo observado, com alcance real em produção [nao verificado]. `CLAUDE.md:233-238`.

Uma janela de leitura excedeu a dieta, com 143 linhas em `app/ponto/services/justificativa.py:281-423`.

## 20/12 18:08 · sessao ff6cd5b1f871 · - · - · origem=Ronald (tmux)

A sonda 3 deve usar a **sombra com a árvore f21f**. A publicação mista depende de `he_publicada`, introduzida pela obra segundo o anexo x_2. A presença desse comportamento na main 52c5cb239 permanece [nao verificado].

A captura segura consiste em interceptar em memória `particionar_ft`, preservar seu resultado original e chamar `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)`. O caminho chama `apurar_por_fatia` e conserva o resultado e os insumos usados pela lavra real. `app/ponto/services/fechamento.py:648-672,746,991-994,1222-1227`.

A captura anteriormente empregada no DIFF, com `lavrar_dias_pagos=True`, ativa o ramo escritor. Deve permanecer desativada nesta sonda. `app/ponto/management/commands/diff_calculador.py:137-158`; `app/ponto/services/fechamento.py:746,774-790,1453-1543`.

Os indicadores necessários são:

- Cobertura da avaliação por competência, usando `universo_da_competencia(mes, ano, empresa_id=None)`. `app/ponto/services/fechamento.py:505-566`.
- Dias normais sobreviventes, dias mistos e dias efetivamente publicados, pelas funções `periodos_bloqueados_do_motor` e `tem_decisao_do_dia`. `app/ponto/calculador/alimentacao.py:45-64,612-619,720-731`.
- Contribuição das parcelas sem decisão, por rubrica, e diferença em minutos entre a chamada real de `do_dia` e a mesma chamada com `he_publicada=None`, registrando valores sem autoridade como incomparáveis. `app/ponto/calculador/regras.py:697-708,905-919`.
- Colaboradores afetados em competências entregues e com matrícula efetivamente presente no TXT, usando `competencia_entregue(..., registro=True)` e `partes_da_linha(linha)`. `app/folha/export.py:224-256,668-705`.
- Comparação das versões gravadas de `DiaPago` por dia e das linhas exportadas pelo `diff_de_linhas`. `app/ponto/models.py:286-350`; `app/folha/services/vigia_txt.py:120-195`.

O resultado financeiro do oráculo permanece distinto da fonte efetiva do TXT, constituída pelo mensal gravado. Uma divergência contemporânea do TXT, isoladamente, não comprova erro exportado causado pela publicação mista. `app/ponto/services/fechamento.py:1216-1221,1517-1543`; `app/folha/export.py:802-856`.

O trecho de código completo da captura central e as referências foram enviados ao agente principal. A duração integral na frota permanece [nao verificado]. A execução deve ter limite temporal inferior a cinco minutos e indicar explicitamente qualquer cobertura parcial. Nenhum arquivo foi alterado e nenhuma sonda foi executada.

## 20/12 18:07 · sessao c51670ce288d · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: fechar as corridas restantes da célula, a cobertura da pauta e certificar novamente | onde: app/ponto/portas/celula.py:272

## 1. Achados bloqueantes

### BLOQUEIA 1 — A guarda da regeneração composta continua sem proteção contra pagamento concorrente

`ato_autonomo` é falso dentro de atomic externo. Sem cobrança viva, a regeneração consulta K9 sem adquirir Empresa nem Colaborador. Com Colaborador anteriormente registrado, também pode consultar K9 sem Empresa. `app/ponto/portas/celula.py:272–294`.

Contraexemplo pela porta de produção

1. O administrador altera um calendário de folgas. A porta trava o vínculo e as células futuras. `app/escala/views.py:589–591`, `app/escala/folgas.py:668–688`.
2. A regeneração consulta K9 e encontra a competência aberta.
3. Outra transação confirma a marca de pagamento, adquirindo somente Empresa. `app/folha/services/competencia_paga.py:101–119`.
4. A primeira transação reescreve o DNA usando `_exp` anterior ao pagamento. `app/ponto/portas/celula.py:351–374`.

A lei ferida é o contrato de K10, que exige Empresa travada quando sua resposta decide uma escrita. D3 permanece incompleta. `app/folha/services/competencia_paga.py:40–46`.

### BLOQUEIA 2 — A competência corrente paga pode perder dias das duas superfícies

Contraexemplo

1. A competência corrente de A é paga e recebe uma pauta com um colaborador.
2. Outro colaborador com beco válido é transferido para A, mantendo um corte compatível.
3. C11 exclui a competência paga. `app/escala/services/cadastro_realidade.py:648–650`.
4. Nova execução da pauta encontra o segundo colaborador, mas a cabeça anterior impede qualquer nova escrita para aquela âncora, inclusive quando já feita pelo DP. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:152–156`.

O segundo colaborador fica fora da lista aberta e das filhas gravadas. Na m5, o universo da competência corrente ainda permitia sua presença no C11. `app/ponto/services/he_pendente_lavrado.py:341–346`, `x_2_diff_so_m7.patch` [nao verificado: numeração do anexo].

A lei ferida é a destinação do beco ao admin ou ao DP, declarada em `app/escala/services/cadastro_realidade.py:492–498`.

### BLOQUEIA 3 — Transferência concorrente pode derrubar a edição pela tela

Considere A e B com competências abertas.

- A edição identifica A antes da aquisição das travas. `app/ponto/portas/celula.py:727–734`.
- O cadastro transfere o colaborador para B por `salvar_inteiro`. `app/colaboradores/services/colaborador.py:152–160`.
- A edição adquire C, relê B e exige que B esteja registrada como travada. A exceção `EntregaNaoTravada` sobe. `app/ponto/portas/celula.py:735–737`, `app/folha/export.py:650–659`.
- A tela de feriado chama diretamente a porta e trata seus retornos, sem tratamento dessa exceção. `app/ponto/views.py:3649–3666`.

A mesma estrutura aparece na regeneração autônoma e na reversão. `app/ponto/portas/celula.py:285–291`, `:1389–1395`.

É regressão da m6 em uma operação válida com produtor cadastral existente. A borda precisa resolver a mudança de empresa antes de prosseguir. `CLAUDE.md:162–167`.

### BLOQUEIA 4 — A publicação de holerite pode vencer a guarda K9 depois da leitura protegida

Mesmo na operação autônoma com Empresa e Colaborador travados, a publicação do holerite pode confirmar entre a consulta K9 e a escrita da célula.

O publicador trava `LoteHolerite` e grava `publicado_em`. A proteção da célula utiliza outras linhas. `app/holerite/management/commands/processar_lote_holerite.py:125–147`, `app/ponto/portas/celula.py:732–778`.

Contraexemplo concreto. O lote já contém o holerite individual, ainda sem publicação. A edição lê K9 aberta. O publicador confirma o lote. A edição grava o dia usando a resposta anterior, embora K9 já o considere lavrado. `app/folha/export.py:731–740`.

É uma corrida anterior à m6 que permanece no caminho de produção abrangido pela entrega da guarda. A lei ferida é a proteção da competência lavrada, expressa em `app/ponto/portas/celula.py:157–165`.

A incidência dos quatro contraexemplos em produção está [nao verificado].

## 2. Novos achados de fila

| Fila | Contraexemplo e contrato afetado |
|---|---|
| 1 — Lista admin | Uma marca confirma depois da seleção das janelas e antes da carga das células. O C11 ainda pode apresentar o dia como pertencente ao universo aberto. A releitura da filiação não reconfirma K10. `app/escala/services/cadastro_realidade.py:648–656`, `:539–560`. |
| 2 — Manifesto da reata | A primeira execução registra P, mas descarta sua reata por pagamento. Depois do desfazimento da marca, outra execução reata P ao mesmo pai. Reverter o primeiro manifesto tenta desfazer o ato da segunda execução. O critério identifica o destino atual, sem identificar qual execução o escreveu. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:98–102`, `:128–137`, `:148–155`. A efetivação dessa reversão depende da porta de costura [nao verificado]. |
| 3 — Troca e permuta | Uma marca confirma depois da leitura aberta de um lado da troca e antes da edição. C já está travado, E não é adquirida. O mesmo vale para a permuta composta. `app/ponto/portas/celula.py:897–933`, `:1186–1263`, `:727–739`. Chamador produtivo externo dessas portas [nao verificado]. |
| 4 — Cadastro anterior à trava | A extensão do horizonte é calculada antes da aquisição de Empresa. Um corte que muda de 15 para 21 pode deixar a extensão no dia 14, enquanto a guarda posterior utiliza o corte novo. O restante da regeneração ainda recebe o vínculo original. `app/ponto/portas/celula.py:231–240`, `:290–294`, `:357–374`. |
| 5 — Ampliação de travas | Uma regeneração autônoma futura, sem cobrança e até com `apesar_da_lavra`, espera Empresa. O lote do fechamento também passou a travar empresas do escopo sem colaboradores elegíveis. `app/ponto/portas/celula.py:272–294`, `app/ponto/services/fechamento.py:748–765`. Contrato de escala da decisão LIBERA-E4B-0612-1550, `app/docs/RELATO.md:467`. |
| 6 — Recusa pelo corte sem motivo na tela | Se o corte mudar durante a apuração avulsa, o serviço devolve `empresa_alterada`, mas o botão apresenta apenas “Recalculo concluido: 0 colaboradores processados.” A trilha genérica também enquadra a recusa como guarda. `app/ponto/services/fechamento.py:1137–1142`, `:1587–1598`, `app/ponto/views.py:1275–1276`. |
| 7 — Contrato textual desatualizado | `fonte_da_lavra` ainda descreve somente exportação e holerite, embora já tenha terceira fonte. A documentação de `_competencias_exportadas` conserva descrição equivalente. `app/ponto/management/commands/gerar_celulas.py:135–159`, `:194–218`. |

## 3. Parte A — m7 e m7d

### A1. Bloqueio da m5

**A troca de filiação entre as duas cargas foi curada nas três escritas.** A assinatura conserva a empresa esperada, e o corpo comum confere a empresa e a situação do colaborador. `app/escala/services/cadastro_realidade.py:548–560`.

| Fronteira | Transferência ou inativação | Pagamento ou desfazimento |
|---|---|---|
| Cabeça da pauta | Antes da trava C, o cadastro divergente é descartado. Depois dela, o escritor cadastral espera. | A fonte K10 é consultada sob E. |
| Filhas | As mesmas travas protegem a lista definitiva e todas as filhas. | E permanece travada até terminar o atomic. |
| Reata | Confere novamente dono, atividade, fila, dia e pergunta. | K10 é consultado novamente sob E e C. |
| Admin | Detecta a transferência ou inativação entre as cargas. Uma mudança posterior à releitura ainda pode envelhecer a resposta. | Permanece a FILA 1. |

Fontes das quatro fronteiras. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–169`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112–139`, `app/escala/services/cadastro_realidade.py:539–560`.

### A2. Ordem de travas

- Pauta: E, depois C por PK crescente. O atomic é individual por empresa. Na execução ordinária, as travas são liberadas antes da empresa seguinte. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:103–128`.
- Reata: E, C, Chamado. A costura readquire o mesmo C e o mesmo destino, de forma reentrante. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:115–118`, `app/chamados/services/fio.py:1183–1190`, `:1040–1046`.
- Chamador produtivo desses comandos com atomic ancestral e travas anteriores [nao verificado].

### A3. Custo, instante e dias

A releitura ocorre por pai, mas filtra a empresa e o único colaborador antes de alimentar as portas. O custo adicional cresce com a quantidade de pais e suas janelas. Uma nova varredura integral da frota por pai não aparece nesse caminho. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112–131`, `app/escala/services/cadastro_realidade.py:539–546`.

O `agora` é o mesmo. As janelas são reconstruídas pelo cadastro atual, portanto uma mudança de corte pode modificar a janela concreta. A reata exige que a pergunta permaneça associada ao mesmo dia e pai em competência aberta. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:53–54`, `:128–132`.

Uma pergunta possui uma única FK `celula`, e `alimentar_portas` a indexa por essa FK. A hipótese de uma mesma pergunta aparecer simultaneamente em dois dias não se confirma nesse produtor. `app/chamados/models.py:3013`, `app/chamados/juizes.py:1864–1873`.

### A4 e A5. Cobertura e reversão

A pauta aceita a competência corrente paga quando chamada para seu mês e ano. Sua execução é um ato avulso por competência. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:75–81`, `:110–123`, `app/config/crons.py:914–921`.

A cobertura de novos dias após a primeira pauta permanece bloqueada pelo achado 2.

O manifesto de uma pergunta descartada é inofensivo enquanto ela não aponta para o pai registrado. A possibilidade de confundir uma reata posterior permanece na FILA 2. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:148–155`.

### A6. REDs e mutantes

| Caso | Asserção discriminante na cópia |
|---|---|
| T6d | Zero cabeça, filha e arquivo. `app/folha/tests/test_consumidores_competencia_paga.py:708–722` |
| T6f | Dois pontos de espera comprovados por PID e duas pautas gravadas. `app/folha/tests/test_consumidores_competencia_paga.py:788–794` |
| T6f releitura | Ausência de pauta após retirada do protesto. `app/folha/tests/test_consumidores_competencia_paga.py:796–815` |
| T6g | Destino original conservado e motivo específico contado. `app/folha/tests/test_consumidores_competencia_paga.py:840–858` |
| T6h | Exclusão do transferido, exclusão no lote multiempresa e exclusão do inativo antes da alimentação. `app/folha/tests/test_consumidores_competencia_paga.py:876–910` |

Os nove REDs e os oito mutantes possuem correspondência entre o nome do teste que caiu e a asserção esperada. `x_7_placares.txt:13–21`. A identificação da linha que efetivamente encerrou cada teste está [nao verificado]. [nao verificado]

Os dublês da m7 receberam os atributos e as portas necessários, preservando inclusive as contagens do relógio e da fila. As travas reais são testemunhadas pelo teste concorrente específico. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:235–257`, `app/folha/tests/test_consumidores_competencia_paga.py:744–794`.

A m7d mantém as duas asserções de conteúdo do card, com a frase da tela atualizada. `app/ponto/tests/test_tela_gestao_he_filtros.py:392`, `:397`, `app/templates/relatorios/index.html:129–130`.

## 4. Parte B — m6

### B1. D1 e D2 — K9 e consumidores

| Leitor | Resultado |
|---|---|
| `_competencias_exportadas` | Usa o booleano de K9 e inclui marcas no universo candidato. `app/ponto/management/commands/gerar_celulas.py:172–191` |
| `fonte_da_lavra` | Reconhece as três fontes. `app/ponto/management/commands/gerar_celulas.py:213–218` |
| Cartório | Usa o booleano para impedir a lavra fora do vínculo em competência fechada. `app/ponto/services/cartorio.py:1296–1314` |
| `aplicar_col900` | Usa o booleano para preparar a reversão. `app/ponto/management/commands/aplicar_col900.py:59–79` |

A busca estática não revelou leitor produtivo de K9 que compare a lista com `['exportacao']` ou interprete a frase para decidir a escrita. Os comparadores encontrados são testes de fontes específicas. `app/folha/tests/test_k6_fechada_para_celula.py:71`, `app/ponto/tests/test_contract_competencia_lavrada.py:385–403`.

O ciclo de importação na carga dos módulos é evitado pela importação local de K10 dentro de K9. `app/folha/export.py:728`, `app/folha/services/competencia_paga.py:20`.

A ampliação do veto aos dias exclusivamente marcados alcança também o cartório. É consequência da composição solicitada de K9. `app/ponto/services/cartorio.py:1305–1314`.

### B2. D3 — Proteção real de cada ato

`get_autocommit()` distingue o estado da conexão. Uma regeneração chamada dentro de atomic recebe `False`, independentemente de possuir ou não as travas necessárias. Isso inclui `ATOMIC_REQUESTS`, `TestCase` transacional e comandos que abram atomic externo. Configuração produtiva de `ATOMIC_REQUESTS` [nao verificado]. `app/ponto/portas/celula.py:272–291`, `app/ponto/management/commands/gerar_celulas.py:349–353`.

| Ato composto | Classificação | Corrida e borda necessária |
|---|---|---|
| Cadastro futuro | BLOQUEIA 1 | A célula fica travada, pagamento confirma após K9. Adquirir E e C antes da seleção travada das células. `app/ponto/services/cadastro_futuro.py:30–65` |
| Calendário | BLOQUEIA 1 | Vínculo e células precedem a regeneração. Proteger a empresa e os donos na borda do calendário. `app/escala/folgas.py:648–688` |
| Restauração de vínculo | BLOQUEIA 1 | Referências travadas antes do suplemento futuro. Proteger antes de selecionar e restaurar vínculos. `app/colaboradores/services/vinculo.py:1061–1071` |
| Template | BLOQUEIA 1 | Cada propagação entra por atomic externo da invalidação mensal. A proteção deve abranger a seleção do lote antes das travas dos colaboradores. `app/escala/services/cadastro_tipo.py:342–372`, `app/ponto/portas/celula.py:118–133` |
| Gerador em lote | BLOQUEIA 1 | O command compartilha um atomic. Pode reler K9 aberta e reescrever após a confirmação do pagamento. `app/ponto/management/commands/gerar_celulas.py:327–353` |
| Troca e permuta | FILA 3 | Adquirir as empresas antes dos donos, cartas e células. `app/ponto/portas/celula.py:897–933`, `:1186–1263` |
| Desligamento | BLOQUEIA 1 | A cascata já possui C e as linhas de atendimento. A regeneração futura pode concorrer com a marcação. A borda é anterior à aquisição dos donos da cascata. `app/colaboradores/services/desligamento.py:158–184`, `:232`, `app/colaboradores/services/vinculo.py:685–691` |
| Plano de Folgas | Ordem prevista presente | Adquire E antes de C e dos vínculos, com abertura motivada da guarda. `app/escala/views_plano_folgas.py:115–123`, `app/escala/folgas.py:393–414` |

Quem chega com C registrado e sem E recebe uma leitura atualizada da filiação, mas continua exposto à marcação concorrente. Na regeneração com cobrança, a mudança também retirou a aquisição tardia de E anteriormente existente. A corrida anterior à guarda permanece aberta, enquanto a inversão por aquisição tardia foi evitada nesse ramo. `app/ponto/portas/celula.py:278–294`, `:727–739`, `:1387–1399`.

A guarda usa `_emp_id` relido. O horizonte anterior e partes do restante do ato ainda utilizam as instâncias originais, conforme a FILA 4. `app/ponto/portas/celula.py:231–240`, `:410–427`, `:477–483`, `:807–815`, `:1441–1446`.

### B3. Escala e ordem

Nas entradas autônomas examinadas, a aquisição nova precede a trava da célula. A reversão conserva o UPDATE condicional que protege contra DNA alterado desde a leitura inicial. `app/ponto/portas/celula.py:732–762`, `:1382–1415`.

A regeneração composta evita aquisição indiscriminada porque `get_autocommit()` retorna falso. Assim, a frota sem cobrança continua no ramo anterior. Toda regeneração autônoma, entretanto, passou a adquirir Empresa, inclusive quando dispensa a guarda. A ampliação desnecessária está na FILA 5. `app/ponto/portas/celula.py:272–294`, `app/docs/RELATO.md:467`.

Ausência universal de inversão envolvendo travas adquiridas por chamadores fora dos caminhos examinados [nao verificado].

### B4. D4 e D5 — Exportação e fechamento

A exportação usa a Empresa relida para abertura da porta, integração, classificação e montagem posterior. O corte anterior à trava saiu dessa decisão. `app/folha/views.py:157–210`.

O lote adquire Empresa antes de materializar o universo quando escreve em competência da GUARDA e chega sem colaboradores travados. O escopo passou a incluir empresas sem colaboradores elegíveis, conforme FILA 5. `app/ponto/services/fechamento.py:748–765`, `:789–796`.

No avulso, a janela calculada é comparada à janela relida. A divergência impede a gravação. `app/ponto/services/fechamento.py:1137–1142`.

Os consumidores do veto são:

- Trilha com `motivos_por_colaborador`. `app/ponto/services/fechamento.py:1597–1598`.
- Efeito financeiro no atomic, que levanta falha para veto diferente de `competencia_entregue`. `app/ponto/services/fechamento.py:2245–2250`.
- Outbox da regeneração, que conserva o pedido para nova tentativa. `app/chamados/reconciliador.py:1772–1782`.
- Tela que retorna a quantidade processada, conforme FILA 6. `app/ponto/views.py:1275–1276`.

**GUARDA-10-B-2511 preservada.** A proteção do mensal continua consultando a exportação vigente por K6. `app/ponto/services/fechamento.py:1872–1896`, `:1916`, `:1937–1949`, `app/docs/PROMPTS.md:2967`.

### B5. D6 e D7 — Migration e vocabulário

A migration tem dois caminhos coerentes. Em banco novo delega a criação ao `CreateModel`. Na tabela preexistente, confere as três colunas de FK e seus destinos declarados no modelo histórico. `app/folha/migrations/0014_competenciapagaforadosistema.py:11–45`.

A reaplicação independente sobre uma tabela preexistente correta está [nao verificado].

Os leitores produtivos localizados da recusa automática e do card acompanham `paga`, `MOTIVO_PAGA` e `todas_pagas`. `app/ponto/portas/he.py:411`, `app/ponto/services/ponta_pequena.py:35–64`, `app/ponto/services/gestao_he.py:519`, `app/templates/relatorios/index.html:129–130`.

Os usos residuais de `entregue` encontrados referem-se, entre outros, à entrega de cobrança e à exportação real. `app/chamados/services/cobranca.py:194–206`, `app/escala/folgas.py:755–808`.

Persistência histórica do motivo e consumidores em aplicativos móveis distribuídos [nao verificado].

### B6. REDs e mutantes da m6

| Caso | Mordida identificada |
|---|---|
| L1 / M1 e M2 | Fonte K9, retorno da operação e identidade integral da célula antes/depois. `app/folha/tests/test_competencia_paga_lote2.py:67–91` |
| L2 / M3, M4 e M5 | Marca confirmada entre leitura e escrita, precedência E→C, retorno barrado e foto intacta. `app/folha/tests/test_competencia_paga_lote2.py:100–141` |
| L3 / M6 | Linha de falta produzida pelo corte confirmado. `app/folha/tests/test_competencia_paga_lote2.py:168–187` |
| L4 / M7 | Mensal, DiaPago e janela da lavra. `app/folha/tests/test_competencia_paga_lote2.py:189–208` |
| L4b / M8 | Motivo `empresa_alterada` e mensal intacto. `app/folha/tests/test_competencia_paga_lote2.py:210–220` |
| L5 | Controle de recálculo em competência paga exclusivamente por marca. `app/folha/tests/test_competencia_paga_lote2.py:222–231` |
| L6 / M9 | Exige exceção específica para cada FK retirada. `app/folha/tests/test_competencia_paga_lote2.py:235–259` |

O placar registra 12 falhas esperadas na base e mortes nos nove mutantes. A numeração do placar desdobra L4 e L4b, enquanto o relato do construtor agrupava suas mutações. `x_7_placares.txt:2–11`, `x_4_construtor_m6.md` [nao verificado: numeração do anexo].

Os tracebacks e os diffs efetivamente executados dos mutantes da m6 estão [nao verificado].

Os dublês ajustados conservam as asserções anteriores. O selo da frota sem cobrança passa explicitamente pelo ambiente composto, com `get_autocommit=False`. Sua mordida permanece nesse regime

[truncado em 20000 de 21532 caracteres]

## 20/12 18:07 · sessao 4beb9857d6a7 · - · - · origem=Ronald (tmux)

Sonda 1 deve rodar **na sombra f21f**. A reprodução da impressão legada específica da obra é testada pelo próprio `julgar_celula(..., apply_=False, forcar=True)`, observando o retorno verdadeiro de `_proteger_ata_entregue` após executar a comparação da linha 1486. O contador genérico `pulados` também inclui outras guardas. `app/ponto/services/cartorio.py:1467-1493,1742-1753,2533-2624`.

O código e as referências foram enviados ao consolidador. A sonda distingue colaboradores, dias-colaborador, competência entregue, pulo pela reprodução legada, DNA anterior comprovado e trilha inconclusiva. A versão escalar alcança as competências 11 e 12, conforme `app/ponto/services/cartorio.py:162-165,291-310`.

A equivalência com a main, o tempo efetivo de execução e o valor financeiro eventualmente exportado permanecem [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 18:06 · sessao 5c70a872577c · MAPA-TRAVAS · sonda · origem=Code

RESUMO: vermelho | proximo: medir divergencia exata e dano efetivo aos colabs | onde: app/pautas/services.py:382-398

**Sonda f6 — ORDEM-GLOBAL-CONTADORPAUTA**

Execução completa (1/1), conforme dado raspado. A insuficiência está na medida de impacto exigida pela entrada de obra. `CLAUDE.md:233-238`.

### 1. JÁ FAZ?

Parcialmente. O E4B trava antecipadamente o contador do DP. As demais portas escrevem a pauta antes de chamar `lavrar`, que calcula os totais antes da atualização do contador. `app/chamados/services/fecho_runtime.py:130-142`, `app/pautas/services.py:203-211,295-299,382-398`.

Existe também um cron de reconciliação dos contadores. `app/pautas/management/commands/lavrar_pautas.py:1-9`.

### 2. QUANTO AFETA?

Resultados do dado raspado, segundo os seletores das pautas e os marcadores das operações. `app/pautas/models.py:57-58`, `app/chamados/services/fecho_runtime.py:73-84`, `app/ponto/services/cobertura.py:312-347`.

| Recorte | Colabs distintos | Dia-colab | Colabs em entregue | Dia-colab em entregue |
|---|---:|---:|---:|---:|
| Pautas vivas — 920 | 145 | 46 | 24 | 46 |
| Contadores certamente divergentes | 0 | 0 | 0 | 0 |
| E4B — 34 pautas | 12 | 34 | 12 | 34 |
| E4B × outras — mesmo contador e dia civil | 17 | 34 | 12 | 34 |
| E4B × outras — mesmo contador no intervalo integral | 88 | 34 | 12 | 34 |
| Donos efetivamente comuns no intervalo integral | 3 | 0 | 0* | 0 |
| Cobertura, todos os cruzamentos | 0 | 0 | 0 | 0 |

\* Colaboradores com dia-colab comum em competência entregue, conforme o dado raspado.

- **Contadores:** 0/4 certamente divergentes por excesso. Excesso mínimo de não lidas 0/919 e atrasadas 0/64. Nenhum destinatário vivo sem contador. `app/pautas/services.py:382-405`.
- **Coincidência:** oito chaves contador/dia civil e um contador no intervalo integral. Zero pautas comuns e zero dia-colab comuns. `app/pautas/services.py:407-411` — dado raspado.
- **Dano efetivo, deadlocks e dinheiro errado já exportado:** [nao verificado].

### 3. CABE NA ORIGEM?

Sim, estruturalmente. Existe a porta `travar_contador`. A ordenação pode ser examinada nas próprias portas de escrita e na sequência de cobertura, respeitando a ordem global já existente do atendimento. `app/pautas/services.py:367-398`, `app/ponto/services/cobertura.py:292-347`, `app/chamados/models.py:3239-3250`.

Resolução suficiente por cadastro ou aviso simples [nao verificado].

### Limites da sonda

- **Subestima divergências:** detecta somente excessos sobre todas as pautas vivas. Os predicados exatos de leitura e atraso são mais restritos. `app/pautas/services.py:386-395`.
- **Subestima população identificável:** 728/920 pautas vivas ficaram sem colab e 874/920 sem dia-colab. Existem também âncoras de posto e competência. `app/pautas/models.py:27-41`.
- **Subestima corridas:** a trilha registra eventos individuais, com auditoria best effort. Transações abortadas e esperas permanecem [nao verificado]. `app/core/observ.py:94-113`.
- **Superestima impacto** quando a união de 17 ou 88 colaboradores é tomada como população lesada. O próprio dado registra somente três donos comuns no intervalo integral.
- Competência entregue identifica a existência de TXT vigente. Erro financeiro decorrente da corrida [nao verificado]. `app/folha/export.py:668-707`.

**Parecer:** o corte de dez colaboradores efetivamente atingidos e a ausência de dinheiro errado exportado permanecem [nao verificado]. A f6 ainda não autoriza a classificação definitiva pela ENTRADA-DE-OBRA. `CLAUDE.md:233-238`.

## 20/12 18:06 · sessao 9d4daf5f6080 · BO-ROTULO-FILA-DO-LAUDO-J1 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar controle, RED e M6 na suite | onde: app/folha/tests/test_dono_cadastral_do_dia.py:46

## D1 — M6 não equivalente

O retorno antecipado preserva `Hoje` quando o estado é `hoje` e não existe aviso cadastral. Sua retirada permite que dois donos publicados substituam esse rótulo. `app/folha/retrato_folha.py:643-648`

Conferência isolada dos três casos, com o estado `hoje` e sem aviso cadastral.

| Caso | Controle | M6 |
|---|---|---|
| Dono único | Hoje | Hoje |
| Dois donos | Hoje | Sem porta (1) / Colab (1) |
| Sem dia publicado | Hoje | Hoje | [nao verificado]

A diferença decorre da condição `len(por_dono) > 1`. `app/folha/retrato_folha.py:612-648`

O contraexemplo utiliza uma foto parcial sintética, sem o campo agregado `dono`, aceita pelo caminho de leitura legado. A lavra atual de furo agrupa os fios publicados antes de gravar o dono agregado. A ocorrência dessa combinação em produção está [nao verificado]. `app/folha/retrato_folha.py:489-492`, `app/folha/fora_da_folha.py:98-116,263-293`

## D2 e D3 — Entrega

Acrescentei um único teste em [test_dono_cadastral_do_dia.py:46](folha/tests/test_dono_cadastral_do_dia.py).

- Confirma ausência de aviso, estado `hoje` e dois donos publicados. [nao verificado]
- Exige literalmente o rótulo `Hoje`.
- Utiliza datas fixas e o ajudante `_datas_por_dono` real.

`app/folha/tests/test_dono_cadastral_do_dia.py:45-61`

O diff contém exclusivamente o novo teste e seu import, com 20 linhas acrescentadas e uma substituída. Todas as afirmações anteriores foram preservadas. `app/folha/tests/test_dono_cadastral_do_dia.py:12,45-61`

## RED e mutante

**Mutante M6:** retirar a condição e o retorno antecipado das linhas 643–644 de `_rotulo_do_dono_publicado`.

Executei isoladamente o corpo do novo teste com `unittest.TestCase` e as funções reais da produção. A mutação foi aplicada em memória. [nao verificado]

| Execução | Resultado |
|---|---|
| Controle | 1 teste passou | [nao verificado]
| M6 | 1 falha de afirmação |

O RED ocorreu pelo motivo esperado, pois o mutante devolveu `Sem porta (1)\nColab (1)` onde o teste exige `Hoje`. `app/folha/tests/test_dono_cadastral_do_dia.py:61`

## LEI-AKITA

- **Origem:** `app/folha/retrato_folha.py:643`.
- **Testemunha:** `_datas_por_dono`, conferida em `app/folha/tests/test_dono_cadastral_do_dia.py:60`.
- **Leitores:** resumo, PDF, raio-X e gaveta. `app/folha/views_retrato.py:287,444,536`, `app/colaboradores/views.py:1088-1092`.
- **Juízes novos:** 0. `app/folha/tests/test_dono_cadastral_do_dia.py:45-61`.

## Verificação

- `py_compile` passou nos três arquivos autorizados e em `retrato_folha.py`. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Suite Django e certificação RED-CERTO pendentes. O ambiente apresentou `ModuleNotFoundError` para `django.conf`, e a configuração de testes utiliza PostgreSQL, cujo acesso está vedado nesta volta. `app/config/settings_test.py:4`

except/fallback novos no diff: 0, esperado 0. `app/folha/tests/test_dono_cadastral_do_dia.py:45-61`

Certificação final pelo Code e pelo Opus verificador [nao verificado].

## 20/12 18:06 · sessao b5316192601b · MAPA-TRAVAS · sonda · origem=Code

RESUMO: obra | proximo: corrigir a ordem das travas e a releitura na regeneração | onde: app/ponto/portas/celula.py:267-357

**F1 concluída 1/1**, conforme a saída fornecida. `mede.py:402-420` (anexo).

## 1. JÁ FAZ?

Parcialmente.

- O sistema já possui juiz do vínculo, cálculo de trabalho, produtor único do DNA, regeneração e julgamento A2. `app/escala/alimentacao.py:240`, `app/escala/models.py:1399`, `app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/precedencia.py:333`.
- A edição humana trava o colaborador e a célula antes de escrever. A regeneração adquire a trava do colaborador somente quando há cobrança, utilizando células carregadas por consulta comum. Existe uma janela para escrita baseada em estado ultrapassado. `app/ponto/portas/celula.py:271-357,727-759`.
- Ocorrência efetiva dessa corrida em produção [nao verificado].

## 2. QUANTO AFETA?

Saída da sonda fornecida, com numeradores e denominadores originais. `mede.py:220-248` (anexo).

| Medida | Colabs distintos | Dia-colab | Colabs/dias em entregue |
|---|---:|---:|---:|
| Geradas examinadas | 723/723 | 55.165/55.165 | 0/0 |
| Geradora sem cobertura | 160/723 | 3.807/55.165 | 0/0 |
| Juiz sem dono | 156/723 | 4.760/55.165 | 0/0 |
| Dono diferente sem célula | 10/723 | 160/55.165 | 0/0 |
| DNA comparável | 693/723 | 50.623/55.165 | 0/0 |
| DNA divergente até hoje | 17/693 | 186/49.468 | 0/0 |
| DNA divergente futuro | 2/88 | 22/1.155 | 0/0 |
| Previsto mudaria | 17/17 | 119/208 | 0/0 |
| A2 comparável | 17/17 | 208/208 | 0/0 |
| A2 mudaria | **15/17** | **106/208** | 0/0 |

Delta absoluto de previsto de **70.120 minutos**, em 208 dia-colab comparados. Zero minutos em competência entregue. `mede.py:235-248` (anexo).

### Cruzamento das portas

| Coincidência | Colabs distintos | Dia-colab |
|---|---:|---:|
| Cadastro C × regeneração | 60/475 | 61/987 |
| Cadastro C × edição | 0/183 | 0/192 |
| Cadastro V × regeneração | 337/505 | 550/2.406 |
| Cadastro V × edição | 4/472 | 4/2.096 |
| Cadastro Posto × regeneração | 31/600 | 31/1.239 |
| Cadastro Posto × edição | 0/405 | 0/414 |
| Edição × regeneração | 3/394 | 3/885 |
| Reescritas com alteração cadastral | 282/311 | 7.598/9.029 |
| DNA divergente entre reescritas | 5/282 | 47/7.598 |

Todos os cruzamentos apresentaram zero colaboradores e zero dia-colab em entregue. `mede.py:260-318` (anexo).

**Dinheiro exportado:** zero competências-colaborador alvo, zero comparáveis, zero movimentos de rubrica e de porta. O universo da comparação financeira ficou vazio. Dinheiro incorreto já exportado [nao verificado]. `mede.py:323-399` (anexo).

## 3. CABE NA ORIGEM?

**Sim.** A lacuna de serialização cabe na própria porta de regeneração, utilizando a trava existente e relendo os insumos sob ela, conforme o contrato da ordem global. `app/ponto/portas/celula.py:267-357`, `app/chamados/models.py:3239-3248`.

Os defeitos de vigência dispõem de tratamento cadastral próprio. `app/escala/services/cadastro_realidade.py:355-364`.

## O que a sonda superestima

- DNA histórico divergente pode representar irretroatividade legítima. `app/ponto/management/commands/tripwire_celulas.py:1-8`.
- Coincidências no mesmo dia civil medem exposição das portas. Concorrência efetiva [nao verificado]. `mede.py:268-318` (anexo).
- Os 15 colaboradores com mudança A2 incluem alterações de `era_dia_previsto`, mesmo quando a faixa vencedora permanece igual. `mede.py:208-215` (anexo).

## O que a sonda subestima

- 4.542 dia-colab ficaram fora da comparação de DNA. Células ausentes e editadas também ficaram fora desse universo. `mede.py:57-64,140-144,220-228` (anexo).
- Uma regeneração concorrente pode sobrescrever o DNA de uma célula editada, preservando sua origem `editada`. A sonda de DNA exclui essa população. `app/ponto/portas/celula.py:349-357,755-759`.
- A trilha usa vínculos atuais, carimbos da última reescrita e um conjunto limitado de ações auditadas, deixando alterações diretas de folga fora do cruzamento cadastral. `mede.py:260-295` (anexo), `app/escala/folgas.py:318-374`.

**Decisão: obra.** O alcance contrafactual de 15 colaboradores e 106 dia-colab supera o corte de 10, acompanhado de lacuna estrutural identificada na porta. A quantidade de colaboradores efetivamente prejudicados pela corrida permanece [nao verificado]. `CLAUDE.md:233-238`, `app/ponto/portas/celula.py:271-357`.

## 20/12 18:05 · sessao 46ddc4cbbf60 · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar aviso no RELATO e BACKLOG | onde: CLAUDE.md:233-238

### Saída da sonda f5

- Execução completa: **1/1**, conforme dado raspado. Execução independente [nao verificado].
- Arquivamentos em lote: **0/0** registros identificados. `app/chamados/services/arquivo.py:130-139`.
- Revalidações: **0/1** sem carimbo temporal utilizável no acervo integral. Existe uma revalidação com carimbo utilizável fora da janela medida. Sua data exata [nao verificado].
- Coortes com dois ou mais colaboradores: **0/0** nas duas portas. `app/chamados/views_arquivar.py:146-159`, `app/colaboradores/signals.py:71-82`.

### ENTRADA-DE-OBRA

**1. JÁ FAZ?** Parcialmente. A ordem de travamento já existe e é adquirida por item. A aquisição coletiva antecipada ainda falta nessas duas portas. `app/chamados/services/arquivo.py:170-175`, `app/chamados/models.py:2516-2524,3277-3282`.

**2. QUANTO AFETA?** Dado raspado, na janela iniciada em 21/09/2026.

| Recorte | Colabs distintos | Dia-colab | Colabs em competência entregue | Dia-colab entregue |
|---|---:|---:|---:|---:|
| Arquivamento | 0 | 0 | 0 | 0 |
| Revalidação | 0 | 0 | 0 | 0 |
| Desligamento | 0 | 0 | 0 | 0 |
| União das duas portas | 0 | 0 | 0 | 0 |
| Interseções com desligamento | 0 | 0 | 0 | 0 |

Todos os recortes retornaram `0/0`, tanto pelo dia do ato quanto pelo dia do fato. Juízes utilizados em `app/chamados/juizes.py:177-236,346-350` e `app/folha/export.py:668-707`.

Dinheiro errado efetivamente exportado [nao verificado]. A população observada está abaixo do corte de dez colaboradores. Cabe aviso simples pelo resultado medido. `CLAUDE.md:235-238`.

**3. CABE NA ORIGEM?** Sim. A aquisição coletiva pode ocorrer antes do primeiro item de cada lote, pela porta existente `trava_na_ordem`, que aceita conjuntos de colaboradores. `app/chamados/views_arquivar.py:146-159`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:3277-3282`.

### Limites da sonda

- **Subestima:** operações abortadas, falhas de auditoria e fatos que deixaram de ser recuperáveis. `app/core/observ.py:94-139`, `app/chamados/juizes.py:177-236`.
- **Superestima potencialmente:** coortes reconstruídas podem reunir invocações independentes. Coincidência de colaborador e dia civil pode incluir operações sem concorrência efetiva. `app/chamados/views_arquivar.py:141-159`, `app/colaboradores/signals.py:71-82`.
- **Pode distorcer a exposição exportada:** utiliza empresa e corte atuais. A situação histórica em caso de transferência [nao verificado].

Deadlocks efetivos e prejuízo financeiro [nao verificado].

**Parecer:** saída simples, sem abertura de obra pelos números observados. `CLAUDE.md:233-238`.

## 20/12 18:03 · sessao 6ef462c2e300 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: achado | proximo: Code confirmar o hash do ar e executar RED-CERTO | onde: app/chamados/templatetags/chamados_tags.py:12

### D1 — Cura na origem

Extraí os dois seletores para `chamados.services.reabrir_questionario`, módulo inexistente na base. A comparação por AST confirmou que ambos conservaram integralmente seus corpos.

O anúncio, a recobrança e a releitura sob a trava consultam esse mesmo módulo.

- `app/chamados/services/reabrir_questionario.py:8,24`
- `app/chamados/templatetags/chamados_tags.py:259,268`
- `app/chamados/services/acoes_disputa.py:118`
- `app/chamados/services/disputa_emissao.py:2008`

### D2 — Censo

O hash literal `52c5cb23938` não está disponível na cópia. Usei a referência local `main`, `52c5cb239f`, e o ancestral comum `90bcd7bdb`. Ambas as comparações encontraram os mesmos três imports problemáticos. A correspondência com o hash efetivamente publicado permanece [nao verificado].

| Import na base ed8173d1d | Símbolo ausente | Cura |
|---|---|---|
| `chamados_tags.py:258` | `respostas_que_o_reabrir_retira` | `chamados_tags.py:259` |
| `chamados_tags.py:265` | `pendentes_a_cobrar` | `chamados_tags.py:268` |
| `disputa_emissao.py:2007` | `pendentes_a_cobrar` | `disputa_emissao.py:2008` |

Os três sítios foram tratados.

### D3 — RED e mutante

Novo teste `test_RED_tags_novas_com_acoes_disputa_do_worker_antigo`, em `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:131`.

O teste simula a superfície de símbolos do serviço antigo em `sys.modules`, carrega as tags novas e verifica HTTP 200 e os campos `disputa_anunciada` e `corrigiveis_anunciadas` no modal e no detalhe, com contagens 1 e 0. O relógio está congelado pela classe (`:97,134-167`). [nao verificado]

**Mutante:** substituir a linha `app/chamados/templatetags/chamados_tags.py:12`

```python
from chamados.services import reabrir_questionario
```

por

```python
from chamados.services import acoes_disputa as reabrir_questionario
```

Mordida esperada no HTTP por `AttributeError` no acesso a `pendentes_a_cobrar` (`chamados_tags.py:268`).

### D4 — Preservação do contrato

As asserções existentes foram preservadas. Três testes tiveram seus pontos de instrumentação atualizados para acompanhar a extração dos seletores (`test_e4c_f5_voltaC3_reabrir.py:117`, `test_reabrir_cobra_so_a_pendente.py:439,460`, `test_saida_noturna_c45_sem_banco.py:345-373`). [nao verificado]

### Provas locais

| Prova | Resultado |
|---|---|
| RED isolado sobre ed8173d1d | `ImportError` em `pendentes_a_cobrar` |
| Controle isolado após cura | Passou nos estados respondida, mista e pendente, com contagem anunciada igual à releitura | [nao verificado]
| Mutante isolado | `AttributeError` no símbolo ausente |
| `py_compile` | 8 arquivos compilados, sem gravação de bytecode |
| `git diff --check` | Passou | [nao verificado]

Os ensaios isolados exercitaram os corpos reais em memória (`chamados_tags.py:252-278`, `acoes_disputa.py:106-118`, `reabrir_questionario.py:8-36`).

**except/fallback novos no diff: 0, esperado 0**

### Pendências de certificação

- RED-CERTO via HTTP e suíte completa [nao verificado]. [nao verificado]
- O teste sem banco parou na importação de `django.template` (`test_saida_noturna_c45_sem_banco.py:10`). [nao verificado]
- Mordida do congelamento da recobrança da rq7 [nao verificado] (`test_recobrar_questionario.py:42,96`).

LEI-AKITA: origem=app/chamados/templatetags/chamados_tags.py:265 (base), testemunha=app/chamados/services/reabrir_questionario.py:8,24, RED=chamados.tests.test_e4d_contrato_rota_b_deploy:131, quem-mais-le=censo D2, juizes novos=0, padrao=juiz unico.

## 20/12 18:03 · sessao 1f0434e8319c · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | proximo: corrigir a entrega ao DP, a revalidacao da C14 e o custo dos leitores | onde: app/chamados/services/fabrica_da_celula.py:386

## 1. Achados bloqueantes

### B1 — BLOQUEIA — Pauta com informação falsa

Contraexemplo: desligado em 06/10, vínculo vigente em 07/10 e batida apurável em 07/10.

- A lavra inclui corretamente o dia e o juiz responde CADASTRO. `app/escala/services/previsto_cego.py:152-160`
- A C14 apresenta corretamente o motivo posterior ao desligamento. `app/escala/services/cadastro_realidade.py:757-760`
- A pauta afirma que nenhum vínculo cobre esse dia, embora exista vínculo. `app/chamados/services/fabrica_da_celula.py:308-311,392`

O próprio cenário de T4 admite essa falsidade, porque verifica a existência da pauta e seu prazo, sem conferir seu texto. `app/escala/tests/test_o143_batida_sem_vinculo.py:240-250,283-318`

Há uma segunda manifestação na tela. O agrupador da C14 conserva o rótulo “Batida sem vínculo”, apresentado no tooltip, mesmo quando todas as ocorrências têm vínculo. `app/escala/services/cadastro_realidade.py:136,1263`; `app/templates/escala/cadastro_x_realidade.html:20`

**É bloqueio desta fatia.** A ampliação introduz um quadro produtivo em que a entrega obrigatória comunica ao DP um diagnóstico falso. A D6 exclui a fábrica da construção autorizada, portanto a correção exige ajustar esse recorte. `app/escala/management/commands/lavrar_previsto_cego.py:75-83`; `CLAUDE.md:162-169`

O dado fornecido registra 25 dias posteriores com vínculo nas competências 10 e 11. Quantos receberiam a pauta falsa, considerando pautas preexistentes, [nao verificado].

### B2 — BLOQUEIA — Pauta preexistente pode impedir a entrega com prazo

Contraexemplo:

1. Enquanto ativo, o colaborador tem um dia passado sem turno e recebe uma pauta cadastral sem prazo pela fábrica. `app/chamados/services/fabrica_da_celula.py:203-207,370`
2. O desligamento é efetivado e existe batida posterior. `app/colaboradores/services/desligamento.py:230-232`; `app/escala/services/previsto_cego.py:139-160`
3. A O143 tenta entregar a nova ocorrência com prazo. `app/escala/management/commands/lavrar_previsto_cego.py:80-83`
4. A pauta antiga viva impede a entrega. Nenhum prazo é acrescentado à pauta existente. `app/chamados/services/fabrica_da_celula.py:333-349,382-397`

O produtor da pauta sem prazo existe em produção, e o campo `prazo` admite nulo. `app/chamados/services/fabrica_da_celula.py:206`; `app/pautas/models.py:90`

A guarda antiga está selada para ocorrências ordinárias pelo teste que exige conservar as pautas dos dois textos. A nova obrigação precisa contemplar o fato posterior, preservando a idempotência da porta. `app/escala/tests/test_o143_batida_sem_vinculo.py:178-192`

T8 cobre duas lavras começando sem pauta preexistente. O quadro acima continua descoberto. `app/escala/tests/test_o143_batida_sem_vinculo.py:386-397`

### B3 — BLOQUEIA — C14 promovida a posterior pode sobreviver à retração

Contraexemplo concreto:

1. Pessoa ativa, sem vínculo, com batida em 07/10. A lavra grava C14 ordinária, sem `data_desligamento`. `app/escala/services/previsto_cego.py:162-168`
2. O DP efetiva desligamento retroativo em 06/10. `app/colaboradores/services/desligamento.py:57-103,230-232`
3. Antes da próxima lavra, a lista transforma a assinatura em posterior ao desligamento, acrescentando a data e o detalhe somente ao dicionário da resposta. `app/escala/services/cadastro_realidade.py:1357-1360`
4. O DP retrata a única batida pela porta existente. `app/ponto/views.py:3450-3460`; `app/ponto/services/retratar_humano.py:159-195`
5. Na próxima leitura, a assinatura volta a nascer da lavra ordinária, sem `data_desligamento`. O carregador deixa de fornecer o fato posterior. Como ainda inexiste vínculo, a condição de retirada é falsa e a C14 permanece. `app/escala/services/cadastro_realidade.py:800-807,1355-1366`

A lista volta a apresentar uma ocorrência sem batida apurável. T6 cobre a retração de uma C14 originalmente lavrada como posterior, deixando descoberta a transição acima. `app/escala/tests/test_o143_batida_sem_vinculo.py:353-366`

### B4 — BLOQUEIA — O fato posterior usa horizontes temporais diferentes

A lavra nominal consulta batidas com `ate=agora`. O carregador unitário consulta `dia_das_batidas` sem esse limite. O `agora` recebido por `InsumosDoDono` não chega à nova leitura. `app/escala/services/previsto_cego.py:149`; `app/ponto/supra_juiz.py:233-239`; `app/ponto/management/commands/e6_oraculo.py:186-199`

Contraexemplo:

- Enquanto ativo, o colaborador registra uma batida às 08h e tem regularização externa confirmada para outra batida às 16h do mesmo dia.
- Às 09h, efetiva-se desligamento retroativo ao dia anterior. A lavra inclui a batida das 08h.
- Às 10h, retrata-se essa batida. A medida nominal exclui a das 16h pelo horizonte temporal. O carregador da lista encontra a das 16h e conserva a C14.

Existe produtor para o cenário. A regularização externa aceita data e hora, materializa o timestamp informado e utiliza `registrar_batida`, cujo caminho de gravação admite esse instante. `app/chamados/views_regularizacao.py:91-134,220-221`; `app/chamados/services/regularizacao_ext.py:61-73`; `app/ponto/registro_batida.py:171-230`

A diferença entre os horizontes está explícita na autoridade de carga. `app/ponto/turnos.py:3027-3053,3158-3160,3380-3383`

A ocorrência desse quadro na frota está [nao verificado]. O defeito de composição temporal é demonstrável pelo código.

### B5 — BLOQUEIA — D5 cumprida na medida nominal, violada nas novas leituras por dia

O carregador unitário acrescenta consulta ao colaborador em todo dia com vínculo. Para o desligado posterior, acrescenta ainda a consulta de existência de batida e a carga histórica usada para atribuir seu dia. `app/ponto/supra_juiz.py:203-211,226-239`; `app/escala/services/leitor_celula.py:44-54`

A lista utiliza esse carregador em cada chave `(colaborador, dia)`. Seu cache evita repetir a pergunta do mesmo dia, mas dias distintos repetem as consultas. `app/escala/services/cadastro_realidade.py:1319-1325,1351-1357`

O selo de D5 mede `medir()`. A construção da lista por `lista()` ficou fora da comparação de consultas. O acréscimo de consultas individuais viola a cláusula literal da D5. `app/escala/tests/test_o143_batida_sem_vinculo.py:523-563`

## 2. Decisões D1–D7

| Decisão | Parecer |
|---|---|
| D1 | Cumprida na lavra nominal. Inclui desligados efetivados, inclusive isentos e de empresa inativa, pela batida atribuída a dia estritamente posterior. `app/escala/services/previsto_cego.py:139-160,179-185` |
| D2 | Cumprida quanto à seleção da competência e à preservação direta do acervo. O ramo posterior utiliza as três competências, independentemente de entrega ou tranca. `app/escala/services/previsto_cego.py:130-167`; `app/escala/tests/test_o143_batida_sem_vinculo.py:320-351` |
| D3 | Cumprida na autoridade do dono. Há divergência na alimentação temporal, B4. `app/ponto/management/commands/e6_oraculo.py:101-115`; `app/ponto/supra_juiz.py:226-244` |
| D4 | Parcial. Funciona para a C14 posterior originalmente lavrada, inclusive com vínculo. Falha nas transições de B3 e B4. `app/escala/services/cadastro_realidade.py:1355-1366` |
| D5 | Cumprida no ramo nominal selado. Falha nas novas consultas individuais, B5. `app/ponto/supra_juiz.py:203-244`; `app/escala/tests/test_o143_batida_sem_vinculo.py:544-563` |
| D6 | O diff fornecido respeita os arquivos de produção autorizados e adapta os dois dublês. A fábrica excluída apresenta os impedimentos B1 e B2. `app/chamados/services/fabrica_da_celula.py:386-397` |
| D7 | Cumprida. O desligado do teste antigo carece de data de demissão, portanto continua excluído. As asserções existentes foram preservadas. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-235` |

Para quem segue ativo, em férias ou com desligamento apenas agendado, a seleção ordinária conserva as guardas e o juiz recebe os insumos anteriores. Muda o custo da leitura unitária quando existe vínculo. `app/escala/services/previsto_cego.py:137-138,162-168`; `app/colaboradores/services/desligamento.py:27-41,94-101`; `app/ponto/supra_juiz.py:203-211`

## 3. Contrato dos campos

| Campo | Escritor e leitor | Significado |
|---|---|---|
| `data_desligamento_com_batida` | `_insumos_do_vinculo` escreve. `dono_da_divergencia` e `um_dono_por_dia` leem. `app/ponto/supra_juiz.py:239`; `app/ponto/management/commands/e6_oraculo.py:101`; `app/escala/services/cadastro_realidade.py:1357` | Data de demissão, tipo `date`, presente quando existe fato atribuído a dia posterior. |
| `data_desligamento` | Medida nominal escreve no item. O comando grava o snapshot. A lista lê e atualiza a assinatura em memória. `app/escala/services/previsto_cego.py:159-160`; `app/escala/management/commands/lavrar_previsto_cego.py:49-53`; `app/escala/services/cadastro_realidade.py:800-807,1359` | A mesma data, serializada em ISO. |
| `dono` | Juiz responde, lavra grava, lista converte em `dono_do_dia` e reconsulta o juiz. `app/ponto/management/commands/e6_oraculo.py:101-115`; `app/escala/services/previsto_cego.py:158-160`; `app/escala/services/cadastro_realidade.py:803,1353-1366,1211-1219` | Responsabilidade pela divergência daquele dia. |
| `detalhe` | `_detalhe_c14` produz, lista atualiza, HTML e PDF leem. `app/escala/services/cadastro_realidade.py:757-760,1360,1461-1465`; `app/templates/escala/cadastro_x_realidade.html:31` | Descrição da ocorrência, com as duas datas quando posterior. |
| `o_que_se_repete` | A composição da lista escreve. HTML e PDF leem. `app/escala/services/cadastro_realidade.py:1212-1219,1461`; `app/templates/escala/cadastro_x_realidade.html:31` | Rótulo da assinatura. O agrupador conserva o rótulo antigo, B1. |

O dia relevante é o atribuído pelo turno, com dia civil local para a marca sem turno reclamante. A demissão é uma data civil e a comparação é exclusiva (`dia > data_demissao`). O último turno iniciado no dia da demissão fica fora. `app/ponto/turnos.py:3027-3053,3105-3114`; `app/escala/services/previsto_cego.py:156`

O significado dos campos é compatível. A inconsistência comprovada está no horizonte temporal do fato e na revalidação de assinaturas antigas, B3 e B4. `app/ponto/supra_juiz.py:226-244`; `app/escala/services/cadastro_realidade.py:1355-1366`

## 4. Os dois caminhos de pós-demissão

Com fotografia idêntica do colaborador e das batidas, os predicados têm a seguinte equivalência:

| Quadro | `_fora(...).apos_demissao` | Ramo nominal |
|---|---|---|
| Desligado, dia posterior, com ata | Verdadeiro | Verdadeiro |
| Desligado, dia posterior, sem veredito ou sem célula | Verdadeiro | Verdadeiro |
| Dia igual à demissão | Falso | Falso |
| Demissão agendada, pessoa ativa | Falso | Falso |
| Readmitido/reativado | Falso | Falso |
| Desligado sem data | Falso | Falso |

Fontes: `app/escala/services/leitor_celula.py:29-32,38-67`; `app/ponto/supra_juiz.py:226-232`; `app/colaboradores/services/desligamento.py:315-326`.

Embora `_fora` diferencie CURA e DP pela existência de batida após a meia-noite civil, ambas as classes respondem verdadeiro a `apos_demissao`. A ata interfere na borda da demissão e da admissão. O fato específico exigido pela O50 depende depois do mapa de dias atribuídos. `app/escala/services/leitor_celula.py:29-32,51-65`; `app/ponto/supra_juiz.py:233-239`

**A classe 8 foi curada quanto à autoridade do dono.** Os dois consumidores chamam `dono_da_divergencia`, que recebe o novo insumo e responde CADASTRO. A duplicação do predicado de pós-demissão permanece, mas a divergência concreta encontrada decorre do horizonte da batida, B4. `app/escala/services/previsto_cego.py:158`; `app/ponto/management/commands/e6_oraculo.py:101-115,186-199`; `app/escala/services/cadastro_realidade.py:1353`

## 5. Censo dos chamadores

| Chamador produtivo | Efeito |
|---|---|
| Cartório, dois ramos | Usa `cadastro_do_dia` com default `para_dono=False`; classificação e protestos conservados. `app/ponto/services/cartorio.py:1336,1392-1394` |
| `emitir_furo_retroativo` | Mesma classificação. `app/ponto/management/commands/emitir_furo_retroativo.py:79,106-115` |
| Comando `supra_juiz` | Mesma classificação. `app/ponto/management/commands/supra_juiz.py:155,193-204` |
| C5 e C11 | Recebem carregador ampliado. Seus universos excluem desligados. `app/escala/services/cadastro_realidade.py:172,202,240,539,592` |
| `InsumosDoDono` | Aceita `**kw` com o campo novo. Posterior com fato tem prioridade sobre paridade, batida fora de turno e estrutura. `app/ponto/management/commands/e6_oraculo.py:101-115,186-199` |
| E6 | Pode mudar dono, contadores e coluna do CSV diagnóstico. `app/ponto/management/commands/e6_oraculo.py:382-385,405,448-455` |
| `pautas_discordantes` | A consulta preliminar conserva os argumentos antigos. A final usa o juiz ampliado; universo produtivo seleciona ativos. `app/ponto/management/commands/pautas_discordantes.py:102-118`; `app/ponto/services/pautas_dos_discordantes.py:79-84` |
| Retenção | Pergunta somente pelo defeito de folga. Resposta preservada. `app/folha/portas_retencao.py:378-389` |
| Teto / C9 | Pode publicar CADASTRO para ocorrência posterior alcançada. `app/ponto/services/teto_na_lista.py:72-86,113` |
| CXR / C12 | Pode mudar o dono do item já publicado pelo motor. `app/ponto/services/cxr_na_lista.py:99-103,145` |
| Censo de fase 12x36 | Pode mudar o dono dos dias alcançados. `app/ponto/management/commands/censo_fase_12x36.py:288-290` |
| Férias com batida | Pode mudar o dono exibido no relatório. `app/ferias/management/commands/listar_ferias_com_batida.py:53-64` |
| O143 | O novo universo lê o juiz; guarda ordinária preservada. `app/escala/services/previsto_cego.py:152-168` |
| `um_dono_por_dia` | Atualiza C14 e demais assinaturas do mesmo dia quando exige nova resposta. Pode conservar A11 quando o juiz passa a responder CADASTRO. `app/escala/services/cadastro_realidade.py:1328-1366` |

O argumento novo de `classificar_dia` permite receber o dicionário ampliado, sem alterar seus protestos. `app/ponto/supra_juiz.py:255-261,298-305`

**Dinheiro e exportação:** os caminhos examinados alteram diagnósticos, a lista e seus relatórios. O PDF da lista e o CSV do E6 podem mudar de conteúdo. O selo T5 compara integralmente fechamento, exportação TXT e células antes e depois da lavra. Alteração monetária ou do TXT entregue na frota [nao verificado]. `app/escala/views.py:756-765`; `app/ponto/management/commands/e6_oraculo.py:405,454-455`; `app/escala/tests/test_o143_batida_sem_vinculo.py:320-339`

Os fechadores que consomem a lista selecionam C7 e C8, respectivamente. O vigia do fio também lê seus dias e donos. `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27-35`; `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-40`; `app/chamados/services/vigia_fio.py:192-207`

## 6. Consultas e alcance na frota

### Medida nominal

A carga histórica, as células e os vínculos são carregados por empresa. O ramo posterior reaproveita os mapas em memória e evita consultar folga por vínculo/mês. `app/ponto/turnos.py:3304-3355`; `app/ponto/supra_juiz.py:240-244`

O selo novo compara um e sete colaboradores desligados com vínculo 6x1. M8 demonstra sensibilidade à consulta individual de folga. `app/escala/tests/test_o143_batida_sem_vinculo.py:544-563`; `x_4_placar.txt:10`

### Carregador unitário e lista

| Acréscimo | Consultas por dia |
|---|---:|
| Colaborador, quando havia vínculo | 1 |
| Existência de batida posterior pelo T4.2 | 1, quando ainda não consultada |
| Histórico apurável, células históricas e vínculos do mapa atribuído | 3, com possível consulta adicional de geradoras |

Fontes: `app/ponto/supra_juiz.py:203-239`; `app/escala/services/leitor_celula.py:44-54`; `app/ponto/turnos.py:3158,3202,3215`; `app/escala/alimentacao.py:149-161`.

O dado de x_7 informa:

| Competência | Pessoas por competência | Dias posteriores | Dias com vínculo |
|---|---:|---:|---:|
| 10 | 4 | 21 | 18 |
| 11 | 2 | 8 | 7 |
| 12 | 1 | 1 | 0 |
| Soma | 7 | 30 | 25 |

A soma representa exposições por competência. A sonda está incompleta, conforme x_7, seção 1. Confirmação independente [nao verificado].

Se os mesmos 30 dias forem reconsultados individualmente, a comparação com os mesmos dias perguntados pela BASE acrescenta aproximadamente **140 a 175 consultas somente nas operações enumeradas acima**. O custo da construção das novas linhas, dos demais leitores e das consultas na frota inteira está [nao verificado]. `app/escala/services/cadastro_realidade.py:1319-1357`; `app/ponto/supra_juiz.py:203-244`

## 7. C14 e pauta — demais quadros

- **Continua desligado e possui fato atual no mesmo dia:** a C14 posterior lavrada permanece, inclusive com vínculo e célula sem veredito. `app/escala/services/cadastro_realidade.py:1355-1366`
- **Continua desligado, mas o fato foi retratado ou deixou de pertencer àquele dia:** a retirada é adequada para assinatura originalmente posterior. B3 e B4 demonstram exceções na transição e no horizonte temporal. `app/ponto/supra_juiz.py:233-239`; `app/escala/services/cadastro_realidade.py:1361-1363`
- **Demissão desfeita:** a C14 originalmente posterior some. Uma assinatura originalmente ordinária pode continuar como ordinária se inexiste vínculo; poderá ser novamente elegível pela regra antiga. `app/colaboradores/services/desligamento.py:315-326`; `app/escala/services/cadastro_realidade.py:1361-1363`; `app/escala/services/previsto_cego.py:137-138,162-168`

Desaparecimento indevido, em fotografia estável, de C14 posterior originalmente lavrada e com batida atual válida [nao verificado].

**F1 — FILA — Pauta residual após desfazer demissão ou retratar batida.** A C14 pode sair e a pauta continuar viva. A próxima lavra com lista vazia retorna sem atuar sobre pautas anteriores. A D4 exige a retirada imediata da C14 e a D6 conserva a fábrica existente. `app/escala/management/commands/lavrar_previsto_cego.py:60-65`; `app/escala/services/cadastro_realidade.py:1361-1363`

## 8. Selos, RED e mutantes

O placar fornecido informa controle de 306 testes verdes, RED com 11 falhas e oito mutantes com `FAIL`. A volta informa 21.089 testes verdes e Ruff zero. `x_4_placar.txt:1-10`; `x_5_volta.txt:1` [nao verificado]

### RED e testes [nao verificado]

| Teste | Asserção que deve falhar na BASE | [nao verificado]
|---|---|
| T1 | Lista posterior vazia pela exclusão do desligado. `app/escala/tests/test_o143_batida_sem_vinculo.py:252-259` |
| T2 | Isento excluído. `app/escala/tests/test_o143_batida_sem_vinculo.py:261-269` |
| T3 | Empresa inativa excluída. `app/escala/tests/test_o143_batida_sem_vinculo.py:271-281` |
| T4/T4b | Ausência da chamada esperada ao juiz para o fato posterior com vínculo. Controle ativo conserva BATIDA. `app/escala/tests/test_o143_batida_sem_vinculo.py:283-318` |
| T5/T5b | Fato posterior ausente da medida em entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:320-339` |
| Complementar T5 | Tranca elimina as competências. `app/escala/tests/test_o143_batida_sem_vinculo.py:341-351` |
| T6 | Ocorrência positiva inicial ausente. `app/escala/tests/test_o143_batida_sem_vinculo.py:353-366` |
| T7 | Controle positivo ausente. O teste também protege saída noturna e limite das três competências. `app/escala/tests/test_o143_batida_sem_vinculo.py:368-384` |
| T8 | Ocorrências posteriores ausentes. `app/escala/tests/test_o143_batida_sem_vinculo.py:386-397` |
| T9 | C14 inicial ausente, antes mesmo de desfazer a demissão. `app/escala/tests/test_o143_batida_sem_vinculo.py:399-406` |
| D5 | Primeira ocorrência nominal posterior ausente. `app/escala/tests/test_o143_batida_sem_vinculo.py:544-563` |

### Mutantes

| Mutante | Falha informada e correspondência com o selo |
|---|---|
| M1 | 11 falhas. Exclusão do desligado, coerente com T1 e demais ocorrências positivas. `app/escala/tests/test_o143_batida_sem_vinculo.py:252-259` |
| M2 | 2 falhas. T2 e T3 atingem as duas barreiras restauradas. `app/escala/tests/test_o14

[truncado em 20000 de 24171 caracteres]

## 20/12 18:02 · sessao 5c74e892cb7e · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar as sondas f4 a f6 e aplicar o criterio de ENTRADA-DE-OBRA | onde: CLAUDE.md:233-238

# MAPA-TRAVAS — Sondas de entrada de obra

Hash informado: `72b4c4691afdf64a6b251ba2bb031d450b4493fe`. Identidade Git independente [nao verificado].

**Condições das três sondas**

- Janela histórica de 21/09/2026 até o instante da execução. A seleção de candidatos atuais e a fotografia dos contadores abrangem o cadastro integral pertinente.
- O envelope inicia o Django no tenant configurado. Cada sonda percorre todas as empresas desse tenant. `bin/sonda_leitura.sh:234-241`.
- As competências são identificadas pelo corte efetivo da empresa, usando `janela_atual(data, empresa=None)` e `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)`. `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-707`.
- Configuração proposta de custo de execução de 235 segundos, com timeout SQL de 30 segundos e rollback obrigatório. Tempo efetivo na frota [nao verificado]. O indicador `sonda completa = 1/1` certifica que a execução chegou ao fim da medição.
- Todos os resultados de produção permanecem [nao verificado].

## Fatia 4 — Normalização e credenciais

SONDA f4:
```python
from collections import defaultdict, Counter
from datetime import date, datetime, time
from functools import lru_cache
import logging
import signal
import sys

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from colaboradores.management.commands.normalizar_identificadores import (
    Command as Normalizar,
)
from colaboradores.management.commands.regerar_senhas_iniciais import (
    Command as Senhas,
)
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from core.observ import ator_do_processo
from escala.models import CelulaDia
from ponto.models import FechamentoMensal
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


class SaidaNula:
    def write(self, s):
        return len(s)

    def flush(self):
        pass

    def isatty(self):
        return False


def ler_dry_run(cls, opcoes, extrair):
    comando = cls(
        stdout=SaidaNula(),
        stderr=SaidaNula(),
        no_color=True,
    )
    codigo = comando.handle.__func__.__code__
    achado = []

    def perfil(frame, evento, arg):
        if evento == 'return' and frame.f_code is codigo:
            achado.append(extrair(frame.f_locals))

    anterior = sys.getprofile()
    sys.setprofile(perfil)
    try:
        comando.handle(**opcoes)
    finally:
        sys.setprofile(anterior)

    return achado[0]


def medir():
    linhas = []

    def conta(rotulo, n, universo):
        linhas.append(f'f4 {rotulo} = {n}/{universo}')

    inicio = date(2026, 9, 21)
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    desde = timezone.make_aware(datetime.combine(inicio, time.min))

    empresas = Empresa.objects.in_bulk()
    donos = dict(
        Colaborador.objects.order_by().values_list('pk', 'empresa_id')
    )
    todos = set(donos)

    # Selecao REAL, ramo dry-run.
    # app/colaboradores/management/commands/normalizar_identificadores.py:26-97
    cpfs, cnpjs, err_c, err_e = ler_dry_run(
        Normalizar,
        {'dry_run': True},
        lambda l: (
            {r[0] for r in l['plano_colab']},
            {r[0] for r in l['plano_emp']},
            len(l['erros_colab']),
            len(l['erros_emp']),
        ),
    )

    # Selecao REAL, apply=False.
    # app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-62
    def senhas(force):
        return ler_dry_run(
            Senhas,
            {'force': force, 'matricula': None, 'apply': False},
            lambda l: (
                {r[0].pk for r in l.get('ok', ())},
                l['total'],
            ),
        )

    padrao, alvo_padrao = senhas(False)
    forca, alvo_forca = senhas(True)

    dono_cnpj = {c for c, e in donos.items() if e in cnpjs}
    inversao = cpfs & dono_cnpj

    conta('CPF planejado, colaboradores atuais', len(cpfs), len(todos))
    conta('CPF invalido, colaboradores atuais', err_c, len(todos))
    conta('CNPJ planejado, empresas atuais', len(cnpjs), len(empresas))
    conta('CNPJ invalido, empresas atuais', err_e, len(empresas))

    conta(
        'senhas modo padrao aptos, alvos do comando',
        len(padrao), alvo_padrao,
    )
    conta(
        'senhas modo force aptos, alvos do comando',
        len(forca), alvo_forca,
    )

    # Juiz de desligamento.
    # app/colaboradores/services/desligamento.py:27-54
    grupos = {
        'CPF candidato': cpfs,
        'empresa CNPJ candidata': dono_cnpj,
        'mesmo par C-E candidato': inversao,
        'senha padrao apta': padrao,
        'senha force apta': forca,
        'senha padrao apta e ja desligado': esta_desligado(lote=padrao),
        'senha force apta e ja desligado': esta_desligado(lote=forca),
        'CPF ou senha padrao candidata': cpfs | padrao,
        'CPF ou senha force candidata': cpfs | forca,
    }

    @lru_cache(None)
    def entregue(e, mes, ano):
        # app/folha/export.py:668-707
        return competencia_entregue(e, mes, ano)

    @lru_cache(None)
    def exportada_dia(e, d):
        # app/ponto/janelas.py:72-75
        _, fim = janela_atual(d, empresas[e])
        return entregue(e, fim.month, fim.year)

    rotulos_por_c = defaultdict(list)
    for nome, grupo in grupos.items():
        for c in grupo:
            rotulos_por_c[c].append(nome)

    dias = Counter()
    exp = Counter()
    colabs_exp = defaultdict(set)
    total_dias = 0

    # CelulaDia: app/escala/models.py:1841-1846,1994.
    celulas = CelulaDia.objects.filter(
        data__range=(inicio, hoje)
    ).order_by().values_list('colaborador_id', 'data')

    for c, d in celulas.iterator(chunk_size=5000):
        total_dias += 1
        rotulos = rotulos_por_c.get(c, ())
        if not rotulos:
            continue

        exportada = exportada_dia(donos[c], d)
        for nome in rotulos:
            dias[nome] += 1
            if exportada:
                exp[nome] += 1
                colabs_exp[nome].add(c)

    for nome, grupo in grupos.items():
        conta(nome + ' colab distintos atuais', len(grupo), len(todos))
        conta(
            nome + ' dia-colab de celulas existentes na janela',
            dias[nome], total_dias,
        )
        conta(
            nome + ' dia-colab em competencia entregue',
            exp[nome], dias[nome],
        )
        conta(
            nome + ' colabs com celulas em competencia entregue',
            len(colabs_exp[nome]), len(grupo),
        )

    # Trilha: app/core/models.py:285-314.
    trilha = LogAuditoria.objects.filter(
        criado_em__gte=desde,
        criado_em__lte=agora,
    )

    # Ator: app/core/observ.py:22-32.
    # Reset: app/core/credenciais.py:47-64.
    rst = list(trilha.filter(
        modelo='User',
        acao='reset_senha_adm',
        ator=ator_do_processo(
            ['manage.py', 'regerar_senhas_iniciais']
        ),
        valor_depois__mecanismo='cpf',
    ).order_by().values_list(
        'valor_depois__colaborador_id', 'criado_em',
    ))

    # Desligamento consumado.
    # app/colaboradores/services/desligamento.py:260-267
    off = list(trilha.filter(
        modelo='Colaborador',
        acao='editar',
        valor_depois__situacao='desligado',
        valor_depois__has_key='efetivado_em',
    ).order_by().values_list('objeto_id', 'criado_em'))

    def dia_pares(registros):
        return {
            (c, timezone.localdate(t))
            for c, t in registros if isinstance(c, int)
        }

    r, o = dia_pares(rst), dia_pares(off)
    uniao = r | o

    cr = {c for c, _ in r}
    co = {c for c, _ in o}
    coinc = cr & co

    conta(
        'registros reset do comando com dono identificado',
        sum(isinstance(c, int) for c, _ in rst), len(rst),
    )
    conta(
        'registros desligamento com dono identificado',
        sum(isinstance(c, int) for c, _ in off), len(off),
    )

    def historia(nome, pares, base):
        cs = {c for c, _ in pares}
        conhecidos = {(c, d) for c, d in pares if c in donos}
        e = {
            (c, d) for c, d in conhecidos
            if exportada_dia(donos[c], d)
        }

        conta(
            nome + ' colabs distintos',
            len(cs), len({c for c, _ in base}),
        )
        conta(nome + ' dia-colab de acao', len(pares), len(base))
        conta(
            nome + ' dia-colab com empresa atual conhecida',
            len(conhecidos), len(pares),
        )
        conta(
            nome + ' dia-colab em competencia entregue',
            len(e), len(conhecidos),
        )
        conta(
            nome + ' colabs com acao em competencia entregue',
            len({c for c, _ in e}), len(cs),
        )

    historia('reset comando', r, uniao)
    historia('desligamento consumado', o, uniao)

    historia(
        'mesmo dono nas duas portas durante o intervalo integral',
        {(c, d) for c, d in uniao if c in coinc},
        uniao,
    )
    historia(
        'mesmo dono e mesmo dia de registro nas duas portas',
        r & o, uniao,
    )

    conta(
        'candidatos atuais padrao com desligamento na janela',
        len(padrao & co), len(padrao),
    )
    conta(
        'candidatos atuais force com desligamento na janela',
        len(forca & co), len(forca),
    )

    # Ultimo carimbo mensal preservado.
    # app/ponto/models.py:469
    # app/ponto/services/fechamento.py:1384,1434,2069
    f = list(FechamentoMensal.objects.filter(
        colaborador_id__in=inversao,
        derivado_em__range=(desde, agora),
    ).order_by().values_list(
        'colaborador_id', 'derivado_em', 'mes', 'ano',
    ))

    fp = {(c, timezone.localdate(t)) for c, t, _, _ in f}
    fe = {
        (c, timezone.localdate(t))
        for c, t, m, a in f if entregue(donos[c], m, a)
    }

    conta(
        'pares C-E candidatos atuais com ultima derivacao mensal, colabs',
        len({c for c, _ in fp}), len(inversao),
    )
    conta(
        'carimbos mensais, dia-colab distintos',
        len(fp), len(f),
    )
    conta(
        'dia-colab de carimbo mensal com competencia entregue',
        len(fe), len(fp),
    )
    conta(
        'colabs de carimbo mensal com competencia entregue',
        len({c for c, _ in fe}), len({c for c, _ in fp}),
    )

    return linhas


def limite(*args):
    raise TimeoutError()


antigo = signal.signal(signal.SIGALRM, limite)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.alarm(235)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    'SET TRANSACTION ISOLATION LEVEL '
                    'REPEATABLE READ, READ ONLY'
                )
                cursor.execute("SET LOCAL statement_timeout = '30s'")

            linhas = medir()
        finally:
            transaction.set_rollback(True)

    for linha in linhas:
        print(linha)

    print('f4 sonda completa = 1/1')
except Exception:
    print('f4 sonda completa = 0/1')
finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, antigo)
    logging.disable(nivel)
```

### Autoridades conferidas

| Função e assinatura | Autoridade |
|---|---|
| `Normalizar.handle(self, *args, **opts)` | `app/colaboradores/management/commands/normalizar_identificadores.py:26-97` |
| `Senhas.handle(self, *args, **opts)` | `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-62` |
| `esta_desligado(colaborador=None, *, lote=None, filtro=False, relacao='')` | `app/colaboradores/services/desligamento.py:27-54` |
| `ator_do_processo(argv=None)` | `app/core/observ.py:22-32` |
| `janela_atual(data, empresa=None)` | `app/ponto/janelas.py:72-75` |
| `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)` | `app/folha/export.py:668-707` |

A instrumentação do retorno dos dois dry-runs recolhe os conjuntos produzidos pelos próprios comandos. É necessária porque as seleções estão dentro de `handle` e a apresentação dos comandos inclui dados pessoais. Toda essa apresentação é descartada. `app/colaboradores/management/commands/normalizar_identificadores.py:31-97`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:38-62`.

### Respostas da ENTRADA-DE-OBRA

| Pergunta | O que os números respondem |
|---|---|
| **Já faz?** | Os candidatos, erros de identificador e aptos dos dois modos de senha medem o universo que as validações atuais dos comandos alcançam. A normalização veta sua execução quando encontra identificadores inválidos. `app/colaboradores/management/commands/normalizar_identificadores.py:89-112`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-70`. |
| **Quanto afeta?** | O par C-E candidato delimita a população atual da primeira inversão. A interseção histórica reset/desligamento mede donos comuns registrados, por intervalo integral e dia civil. Os dia-colab das células e sua parcela entregue medem exposição. Dano efetivo e dinheiro errado [nao verificado]. |
| **Cabe na origem?** | A ordenação do ato pode ser tratada na entrada dos próprios comandos, antes das escritas dos identificadores e das credenciais. `app/colaboradores/management/commands/normalizar_identificadores.py:106-112`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`, `app/core/credenciais.py:55-57`. |

**Limite da corrida:** colaboradores com reset e desligamento registrados no mesmo intervalo são o universo observável de coincidência entre as duas portas. A trilha de reset é best effort. A população real de transações abortadas permanece [nao verificado]. `app/core/credenciais.py:58-64`, `app/core/auditoria.py:8-25`, `app/colaboradores/services/desligamento.py:260-267`.

A normalização escreve sem trilha individual específica do comando. O cruzamento entre candidatos atuais e `derivado_em` do mensal é uma medida de exposição, pois o carimbo guarda a última derivação e pode ser zerado. `app/colaboradores/services/colaborador.py:164-173`, `app/colaboradores/services/estrutura.py:25-28`, `app/ponto/services/fechamento.py:1384,1434,2069`.

Custo previsto de uma passagem integral pelo cadastro para normalização, duas seleções de senha, uma leitura projetada das células do intervalo e consultas de entrega cacheadas por competência. Tempo efetivo [nao verificado].

## Fatia 5 — Lotes de atendimento

SONDA f5:
```python
from collections import defaultdict
from datetime import date, datetime, time
from functools import lru_cache
import logging
import signal

from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from core.models import LogAuditoria
from chamados.models import (
    ChamadoColaborador,
    DisputaSupervisao,
    PerguntaDisputa,
    DecisaoPergunta,
)
from chamados.catalogo.motor import EVENTO_VIA
from chamados.juizes import dias_do_fato, _dia_de_turno_da_pergunta
from colaboradores.models import Colaborador
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


def medir():
    linhas = []

    def emitir(rotulo, n, universo):
        linhas.append(f'f5 {rotulo} = {n}/{universo}')

    inicio = timezone.make_aware(
        datetime.combine(date(2026, 9, 21), time.min)
    )
    fim = timezone.now()

    logs = LogAuditoria.objects.filter(
        criado_em__gte=inicio,
        criado_em__lt=fim,
    ).order_by()

    grupos_a = defaultdict(set)
    grupos_r = defaultdict(set)

    arquivo, reval, deslig = set(), set(), set()

    # Registro do arquivo em lote.
    # app/chamados/views_arquivar.py:121-159
    # app/chamados/services/arquivo.py:121-139,164-175
    ar = logs.filter(
        modelo='ChamadoColaborador',
        acao='arquivar_chamado',
        valor_depois__lote='arquivar_lote',
    ).values_list(
        'objeto_id', 'criado_em', 'usuario_id', 'valor_depois'
    )

    total_ar = 0
    atribuiveis = 0

    for chid, ts, ator, foto in ar.iterator(chunk_size=2000):
        total_ar += 1
        cid = foto.get('colaborador_id')

        if not isinstance(cid, int):
            continue

        atribuiveis += 1
        dia = timezone.localdate(ts)
        arquivo.add((cid, dia, chid, ts))

        grupos_a[(
            ator,
            foto.get('silenciado_ate'),
            foto.get('corte_dias'),
        )].add(cid)

    emitir(
        'registros de arquivo com colaborador identificado',
        atribuiveis, total_ar,
    )

    # Registro da revalidacao de posto.
    # app/colaboradores/signals.py:71-82
    # app/chamados/models.py:2516-2550,2565-2571
    ds = DisputaSupervisao.objects.filter(
        contexto__revalidacoes__contains=[
            {'evento': 'posto_reativado'}
        ],
    ).order_by().values_list(
        'pk', 'colaborador_id', 'contexto'
    )

    registros_r, sem_data_r = 0, 0

    for did, cid, contexto in ds.iterator(chunk_size=1000):
        for item in contexto.get('revalidacoes', []):
            if item.get('evento') != 'posto_reativado':
                continue

            registros_r += 1
            bruto = item.get('em')

            try:
                ts = parse_datetime(bruto) if isinstance(bruto, str) else None
            except ValueError:
                ts = None

            if ts is None or timezone.is_naive(ts):
                sem_data_r += 1
                continue

            if inicio <= ts < fim:
                dia = timezone.localdate(ts)
                reval.add((cid, dia, did, ts))

                if item.get('posto_id') is not None:
                    grupos_r[(item['posto_id'], dia)].add(cid)

    emitir(
        'revalidacoes sem carimbo temporal utilizavel, acervo integral',
        sem_data_r, registros_r,
    )

    # Desligamento consumado.
    # app/colaboradores/services/desligamento.py:260-267
    dl = logs.filter(
        modelo='Colaborador',
        acao='editar',
        valor_depois__situacao='desligado',
        valor_depois__has_key='efetivado_em',
    ).values_list('objeto_id', 'criado_em')

    for cid, ts in dl.iterator(chunk_size=2000):
        if cid is not None:
            deslig.add((cid, timezone.localdate(ts), cid, ts))

    # Dia do fato pelo juiz real em lote.
    # app/chamados/juizes.py:177-236
    ids_a = {x[2] for x in arquivo}

    chs = list(
        ChamadoColaborador.objects.filter(
            pk__in=ids_a
        ).select_related('celula')
    )

    dias_ch = dias_do_fato(chs)
    donos_ch = {ch.pk: ch.colaborador_id for ch in chs}

    def fatos_a(rows):
        return {
            (cid, dias_ch[chid])
            for cid, _, chid, _ in rows
            if donos_ch.get(chid) == cid
            and dias_ch.get(chid) is not None
        }

    # Retratacoes persistidas pela revalidacao.
    # app/chamados/models.py:2554-2563,4816-4857
    # Dia real da pergunta: app/chamados/juizes.py:346-350
    dias_r = defaultdict(set)

    decisoes = DecisaoPergunta.objects.filter(
        ato=DecisaoPergunta.RETRATACAO,
        ato_em__gte=inicio,
        ato_em__lt=fim,
        ato_motivo__startswith=(
            'posto_reativado: motivo posto_desativado removido'
        ),
    ).select_related('pergunta').order_by()

    for dec in decisoes.iterator(chunk_size=1000):
        p = dec.pergunta
        dia = _dia_de_turno_da_pergunta(p)

        if dia is not None:
            dias_r[(p.disputa_id, dec.ato_em)].add(
                (p.colaborador_id, dia)
            )

    def fatos_r(rows):
        return {
            f for _, _, did, ts in rows
            for f in dias_r[(did, ts)]
        }

    # Perguntas encerradas especificamente pelo desligamento.
    # app/colaboradores/services/desligamento.py:235-246
    ids_pd = set(logs.filter(
        model

[truncado em 20000 de 51474 caracteres]

## 20/12 18:02 · sessao bab5ba938e6c · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: reduzir | proximo: medir o impacto e fechar as tres guardas de origem antes de abrir a f21g | onde: app/docs/CORTES.md:717

## 1. Julgamento dos três bloqueios da f21f

Os três bloqueios se sustentam pela leitura do código. Dois são regressões introduzidas entre f21c e f21f. O terceiro já aparecia como suspeita na f21c e ganhou demonstração pela porta real na f21f.

### A. Proteção legada da ata entregue — CONFIRMADO

**Contraexemplo, passo a passo**

1. Uma célula ordinária recebe uma ata versão 6 com impressão legada. Essa impressão contém `dna_versao` e marcos, mas omite a identidade integral do DNA. `app/ponto/services/cartorio.py:518-523`.
2. Uma regeneração autorizada modifica o DNA, conservando as pontas horárias. O gerador inclui dimensões como vínculo, tipo de escala e ciclo. `app/ponto/management/commands/gerar_celulas.py:104-112`.
3. A porta `reverter_regeneracao_dia` restaura o DNA anterior e a geradora, conserva a impressão e registra a regeneração. Existe chamador de produção com autorização expressa para a reversão. `app/ponto/portas/celula.py:1341-1373` e `app/ponto/management/commands/aplicar_col900.py:173-189`.
4. A reversão chama a relavratura com `forcar=True`. `app/ponto/portas/celula.py:547,1393-1396`.
5. O carimbo composto distingue os dois DNAs. Entretanto, a guarda reproduz o carimbo legado, que coincide justamente porque omite os campos alterados. `app/ponto/services/cartorio.py:596-608,1480-1486`.
6. Confirmada a entrega, o cartório pula a relavratura autorizada. `app/ponto/services/cartorio.py:1489-1494,1742-1746`.

**Origem:** regressão da f21f. Na f21c, a igualdade da impressão fazia a proteção ordinária devolver `False`, permitindo a lavra forçada. O delta fornecido modifica essa condição e acrescenta a reprodução legada. `x_4_delta_f21c_f21f.patch`, hunk de `cartorio.py:1437` na versão anterior.

**Enquadramento no PRINCÍPIO:** regressão criada pela volta e bug no caminho da fatia demonstrado por porta de produção. `CLAUDE.md:162-167`.

Alteração financeira efetiva, violação do TXT exportado e equivalência com a main [nao verificado]. O efeito demonstrado é impedir uma relavratura expressamente autorizada.

### B. Reconciliador subordinado à ata escalar antiga — CONFIRMADO

**Contraexemplo, passo a passo**

1. Cadastro comercial 07:00–12:00, batidas E07:00/S11:50 e duração60. A presença290 permite desconto60 e publicação das duas faltas escalares. O T1 atravessa a lavra ordinária. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-101`.
2. O administrador altera a duração para295 pela porta `salvar_tipo`. A alteração é persistida. O T1 demonstra que modificar a duração pode conservar DNA e impressão anteriores até nova lavra. `app/escala/services/cadastro_tipo.py:309-355` e `app/ponto/tests/test_intervalo_identidade_f21d.py:88-93`.
3. Para os fatos atuais, duração295 diante de presença290 produz desconto zero. A ata antiga ainda contém as duas faltas. `app/ponto/juiz_batida.py:262-273,844-854`.
4. O reconciliador lê a ata antiga, substitui `furo[dt]` pelas identidades escalares anteriores e retira o dia de `avaliado_limpo`. `app/ponto/management/commands/reconciliar_grade.py:193-201`.
5. Se houver cobrança órfã, pode relavrá-la contra essas identidades. Se houver cobrança viva, pode conservá-la. A presença dos escalares impede consultar a lei que autorizaria sua retratação. `app/ponto/management/commands/reconciliar_grade.py:228-247,308-337`.

Há outras duas manifestações da mesma origem.

- Uma falta nominal externa pode desaparecer quando `furo[dt]` é substituído integralmente. `app/ponto/management/commands/reconciliar_grade.py:200,468-502`.
- Uma mudança de isenção pela porta administrativa pode deixar a ata escalar anterior diante de um colaborador agora isento. O ramo escalar conta CREATE antes da guarda de isenção. `app/colaboradores/views.py:154-184` e `app/ponto/management/commands/reconciliar_grade.py:242-250`.

O CREATE desse ramo é contagem, sem criação efetiva de chamado nessa passagem. `app/ponto/management/commands/reconciliar_grade.py:242-247`.

**Origem:** a sobreposição da ata antiga e a inibição da retratação são introduzidas pelo delta f21c → f21f. A janela efetiva entre a alteração cadastral e a relavratura na frota permanece [nao verificado].

**Enquadramento no PRINCÍPIO:** regressão da volta, com possibilidade de conservação ou mistura silenciosa de identidades de cobrança. `CLAUDE.md:162-167`.

Existe uma dificuldade importante para a cura. `classificar_falta` também pode considerar completo um dia com falta escalar legítima, pois sua leitura nominal trabalha com os marcos externos. Retirar isoladamente o ramo novo pode voltar a retratar cobranças corretas. `app/escala/servico_jornada.py:420-487`.

### C. Publicação financeira mista — CONFIRMADO

Este é o contraexemplo mais diretamente demonstrado por um teste existente. [nao verificado]

1. O cadastro contém duas vigências sobrepostas, comercial e partido, sem célula geradora. As quatro batidas são E07:00/S12:00/E15:00/S19:00. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-459`.
2. A apuração real utiliza os dois motores. Sem geradora, ambas as fatias recebem as batidas. `app/ponto/services/fechamento.py:297-334` e `app/ponto/tests/test_intervalo_identidade_f21d.py:460-468`.
3. O resultado possui períodos normais com decisão e períodos normais sem decisão. Estes últimos contribuem HE50 positiva. `app/ponto/tests/test_intervalo_identidade_f21d.py:469-478`.
4. `tem_decisao_do_dia` verifica a existência de alguma decisão relevante. Ativada a publicação, `rubricas_por_dia` soma as cinco rubricas de todos os períodos normais sobreviventes. `app/ponto/calculador/alimentacao.py:59-64,612-619,720-731`.
5. `do_dia` substitui as rubricas e retira suas indicações de ausência de autoridade. O fechamento pode lavrar essa resposta na versão oráculo. `app/ponto/calculador/regras.py:905-919` e `app/ponto/services/fechamento.py:1504-1542`.

**Origem:** a duplicação das fatias sem geradora é histórica, registrada na O69. A publicação financeira mista já existia na f21c. O delta da f21f acrescenta a demonstração pelo teste, sem alterar os consumidores financeiros. `app/docs/BACKLOG.md:1552` e `app/ponto/tests/test_intervalo_identidade_f21d.py:437-478`.

**Enquadramento no PRINCÍPIO:** mistura silenciosa de procedências financeiras e bug provado no caminho da fatia pela porta de produção. `CLAUDE.md:162-167`.

O fechamento possui versões motor e oráculo, e a exportação utiliza a versão motor. Dinheiro efetivamente exportado errado por esse contraexemplo [nao verificado]. `app/ponto/services/fechamento.py:1504-1542`.

O texto integral de D8 está ausente dos anexos recebidos. A incompatibilidade com a condição descrita no x_1 é demonstrável pelo código. A conferência literal independente de D8 permanece [nao verificado].

## 2. Comparação com os bloqueios da f21c

| Bloqueio atual | Mesma classe causal de bloqueio anterior? | Fundamentação |
|---|---|---|
| Proteção legada | **SIM** | O x_3 descrevia «duração alterada sem invalidar a impressão». O x_1 descreve «compatibilidade legada aceita alteração de outros insumos como se fosse somente duração». Nos dois casos, a impressão usada como prova omite insumo relevante. `app/ponto/services/cartorio.py:518-523,596-608,1486`. |
| Reconciliador | **NÃO** | O x_3 descrevia «leitor residual na materialização da pergunta», que perdia o tipo da identidade escalar. O x_1 descreve a prevalência da ata antiga sobre fatos atuais. A identidade agora sobrevive, mas ganha autoridade indevida sobre a cobrança vigente. `app/chamados/services/materializacao.py:556-562` e `app/ponto/management/commands/reconciliar_grade.py:193-201,308-309`. |
| Publicação mista | **NÃO** | O bloqueio financeiro do x_2 era «HE noturna no portador aberto comercial», situado no escritor do motor. A mistura era sua **FILA 1**, descrita como «HE publicada soma todos os períodos normais sobreviventes». A f21f comprova essa segunda classe pela composição real. `app/ponto/motor_calculo_v2.py:1148-1153,3899-3908` e `app/ponto/tests/test_intervalo_identidade_f21d.py:437-478`. |

Portanto, há reincidência causal na impressão, regressão na migração do reconciliador e promoção de uma fila financeira a bloqueio demonstrado.

A comparação integral com a main permanece [nao verificado]. O delta fornecido compara f21c com f21f.

## 3. Quanto afeta — LACO-MEDE-IMPACTO

| Classe | Colaboradores | Dias |
|---|---:|---:|
| Proteção legada | [nao verificado] | [nao verificado] |
| Reconciliação de cobranças escalares antigas | [nao verificado] | [nao verificado] |
| Publicação financeira mista | [nao verificado] | [nao verificado] |

A O69 registra **zero casos de duplicação sem célula e 303 sobreposições com célula**, medidos em 17/12. Esse número tem universo e data próprios. `app/docs/BACKLOG.md:1552`.

### Contagem somente leitura que responderia

Executar nas competências 10, 11 e 12, pela função real, conforme L-003 e o corte LACO-MEDE-IMPACTO. `app/docs/LEIS.md:61` e `app/docs/CORTES.md:717,767`.

| Classe | Universo e função |
|---|---|
| Legada | Células ordinárias com impressão legada, competência entregue, DNA livre e reescrita posterior à lavra. Conferir o DNA anterior pela trilha da reversão. Chamar `julgar_celula(..., apply_=False, forcar=True)` e identificar a reprodução que indevidamente autoriza o pulo. Contar colaboradores e pares colaborador/data distintos. `app/ponto/services/cartorio.py:2533-2624` e `app/ponto/portas/celula.py:1381-1386`. |
| Reconciliador | Mesmo universo e janela do comando. Confrontar atas com faltas escalares contra `periodos_do_dia`, `classificar_falta`, cobertura e isenção atuais. Contar cobranças vivas conservadas indevidamente, órfãs e CREATE falso. `app/ponto/management/commands/reconciliar_grade.py:73-115,186-208,410-429`, `app/escala/servico_jornada.py:420` e `app/ponto/services/cartorio.py:1773-1800`. |
| Financeira | Usar a captura existente do fechamento em modo leitura e agrupar o resultado de `apurar_por_fatia` pelo dia da jornada. Excluir os bloqueados pela função real. Contar dias com períodos normais simultaneamente dotados e desprovidos de decisão relevante. Confrontar as rubricas e somar o delta em minutos. `app/ponto/management/commands/diff_calculador.py:50-57,137-158` e `app/ponto/calculador/alimentacao.py:45-64,720-731`. |

Para a competência entregue, utilizar a leitura existente do espelho e confrontar o gravado, sem regravação. `app/ponto/services/espelho.py:1031,1224` e `app/docs/LEIS.md:127`.

**Abaixo de 10 colaboradores e sem dinheiro errado exportado**, a lei manda reduzir a obra a correção de cadastro, lista ao DP ou aviso simples. A partir de 10, segue o rito do laço. `CLAUDE.md:233-238` e `app/docs/CORTES.md:717`.

Isso exige medir também o problema original da obra, incluindo col1023 de 06/11 e os sete casos citados pelo corte da refatoração. O resultado atual desses casos está [nao verificado]. `app/docs/CORTES.md:728,767`.

## 4. Decisão pela lei viva

**DECIDIDO PELA LEI — REDUZIR O ESCOPO | contestável.** `CLAUDE.md:162-180,212-238` e `app/docs/CORTES.md:717,767`.

É a direção técnica sustentada pelos contraexemplos, condicionada à medida de impacto exigida antes da abertura de novo construtor.

| Caminho | A favor | Contra |
|---|---|---|
| Continuar integralmente | D e M da f21c tiveram curas substantivas. | A correção da impressão abriu outra exceção incompleta, e a migração de leitores escalares criou uma regra concorrente de cobrança. `app/ponto/services/cartorio.py:1486` e `app/ponto/management/commands/reconciliar_grade.py:193-201`. |
| **Reduzir** | Preserva o julgamento da pausa, sua identidade e os consumidores homogêneos, fechando as três fronteiras demonstradas. | Exige conservar os REDs financeiros e as cobranças escalares legítimas. Retirar simplesmente as alterações dos leitores voltaria a quebrar esses contratos. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-108,256-285,370-400`. |
| Redesenhar | Teria fundamento se a autoridade declarada fosse incapaz de responder à família. | O corte vigente já definiu o redesenho para `periodos_do_dia`. Os três achados concentram-se em compatibilidade e consumo de respostas existentes. `app/docs/CORTES.md:767` e `app/ponto/juiz_batida.py:342-361,844-854`. |

### O que fica

- A decisão da pausa no juiz declarado e o motor consumindo sua resposta. `app/docs/CORTES.md:767`.
- A invalidação da impressão por duração, com proteção entregue corrigida. `app/ponto/services/cartorio.py:596-608,1476-1494`.
- A identidade escalar até a materialização e a conservação das rubricas quando a cobertura da decisão é integral. `app/chamados/services/materializacao.py:556-562` e `app/ponto/calculador/alimentacao.py:720-731`.

### O que sai

- A publicação de HE como se houvesse decisão integral em dia misto. A eventual composição financeira parcial fica sujeita a fatia própria, com impacto medido. `app/ponto/calculador/alimentacao.py:720-731` e `CLAUDE.md:168-180,233-238`.
- A ampliação do reconciliador como autoridade autônoma sobre faltas escalares. Fica a compatibilidade mínima com o julgamento vigente. Qualquer ampliação estrutural adicional passa pela ENTRADA-DE-OBRA. `app/docs/JUIZES.md:137` e `CLAUDE.md:233-238`.
- A cura histórica da duplicação sem célula permanece na O69, que exige caso medido para reabrir. `app/docs/BACKLOG.md:1552`.

**MENOS-E-MAIS:** as três curas cabem em guardas e autoridades existentes. A sobreposição cadastral deve ter seu dono identificado antes de justificar mecanismo financeiro adicional. `CLAUDE.md:175-180` e `app/docs/LEIS.md:124`.

## 5. Menor conjunto de mudanças e REDs

As falhas abaixo são previstas pela leitura, com execução dos novos REDs [nao verificado].

### A. Proteção legada

**Cura na origem**

Subordinar as reproduções legadas, inclusive de versões anteriores, à evidência existente de reescrita posterior à lavra. O cartório já utiliza os carimbos `regenerada_em` e `editada_em` confrontados com `julgada_em`. `app/ponto/services/cartorio.py:1478-1486,2574-2584`.

Preservar a proteção da fotografia quando os insumos comuns estão comprovadamente iguais, além das guardas especiais existentes. `app/ponto/services/cartorio.py:1467-1494`.

**RED**

Combinar R1 e R4. Produzir carimbo legado na ida da regeneração, conservar os mesmos marcos com DNA distinto, entregar a competência, executar reversão autorizada e exigir avanço de `julgada_em` e impressão correspondente ao DNA restaurado. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-151,173-194`.

**Outros leitores da classe**

- Lavra sem adesão. `app/ponto/services/cartorio.py:1562-1571`.
- Lavra ordinária e idempotência. `app/ponto/services/cartorio.py:1728-1751`.
- Proteção especial posterior. `app/ponto/services/cartorio.py:1789-1793`.
- Escritor do carimbo. `app/ponto/portas/celula.py:1827-1831`.

### B. Reconciliador

**Cura na origem**

1. Subordinar a identidade escalar ao julgamento vigente da cobrança.
2. Conservar as faltas nominais externas que continuem devidas.
3. Aplicar as guardas de cobertura e isenção antes da relavratura e da contagem CREATE.
4. Fazer a retratação consumir a mesma autoridade de cobrança.

`app/ponto/management/commands/reconciliar_grade.py:193-201,227-267,308-337,468-502` e `app/docs/JUIZES.md:137`.

A retirada isolada do bypass quebraria a cobrança escalar legítima. `app/escala/servico_jornada.py:420-487`.

**RED**

Executar a alteração inversa do T1, duração60 para295, e chamar `reconciliar_grade --apply` antes da relavratura explícita. Exigir extinção da cobrança indevida e zero CREATE falso. O controle mantém as duas identidades do T3 enquanto legítimas. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-108,305-354`.

Acrescentar o adversarial com falta nominal externa e o de isenção, ambos passando pelo comando real. `app/ponto/management/commands/reconciliar_grade.py:200,242-250,468-502`.

**Censo dos leitores encontrados da identidade escalar**

| Leitor | Onde |
|---|---|
| Juízes do chamado | `app/chamados/juizes.py:570,618,1029,1071,1562,2114` |
| Materialização | `app/chamados/services/materializacao.py:556-562` |
| Lastro | `app/ponto/services/lastro.py:95,157,201` |
| Emissão | `app/chamados/services/disputa_emissao.py:990` |
| Cartório | `app/ponto/services/cartorio.py:1469,1748,1787,1800,1867,2259,2270,2441,2582` |
| Regeneração e órfãs | `app/ponto/management/commands/gerar_celulas.py:260` e `app/escala/services/regeneracao.py:198` |
| Badge e espelho | `app/escala/utils.py:1172,1194-1204` |
| Texto de retratação | `app/ponto/supra_juiz.py:148` |
| Exportação | `app/folha/export.py:1335` |

O badge merece o adversarial de coexistência de falta nominal externa com cobrança escalar antiga, pois pode recorrer ao primeiro chamado disponível. `app/escala/utils.py:1194-1204`.

A exaustividade dos leitores transitivos permanece [nao verificado].

### C. Publicação financeira mista

**Cura na origem**

- Exigir cobertura integral dos períodos normais sobreviventes antes de afirmar `he_publicada`. Preservar o zero do bloqueio total e a régua diária existente quando a publicação integral estiver ausente. `app/ponto/calculador/alimentacao.py:612-619,720-731`.
- Subordinar à mesma cobertura as substituições de valoração e déficit que podem perder a parcela sem decisão. `app/ponto/calculador/alimentacao.py:646-674,756-759` e `app/ponto/calculador/regras.py:815-834`.
- Corrigir o outro consumidor da mesma classe, `reler`, que também usa a condição existencial e conserva a HE de todos os normais. `app/ponto/calculador/periodo.py:622-637,821-844,891-896`.

**RED**

Inverter o teste `test_T4_ACHADO_sobreposicao_sem_celula_publica_he_mista`, exigindo `he_publicada is None` no dia misto. Conferir trabalhado, déficit e rubricas reais, preservando os controles de cobertura integral, ausência integral de decisão e bloqueio total. `app/ponto/tests/test_intervalo_identidade_f21d.py:370-400,437-478` e `app/ponto/tests/test_intervalo_regressoes_f21.py:133-145`.

**Outros leitores da classe**

- `reler`, com a mesma condição existencial. `app/ponto/calculador/periodo.py:637`.
- `do_dia`, consumidor das cinco rubricas. `app/ponto/calculador/regras.py:905-919`.
- Fechamento e medidor. `app/ponto/services/fechamento.py:1517` e `app/ponto/management/commands/diff_calculador.py:466,482,578`.

## 6. As cinco filas do x_1

| Fila | Obrigatoriedade antes do pouso | [nao verificado]
|---|---|
| 1. HE noturna do crédito aberto | Cura no motor condicionada ao recorte autorizado e à comprovação do caso pela porta real. Se o caminho financeiro mantido pela obra agravar o erro, bloqueia. `app/ponto/motor_calculo_v2.py:1148-1153,3899-3908` e `CLAUDE.md:162-167`. |
| 2. Duplicação sem geradora | **Fila O69.** O defeito histórico tem condição expressa de reabertura mediante caso medido. `app/docs/BACKLOG.md:1552`. |
| 3. Partido reduzido a um período | Antes de pousar, demonstrar conservação da geometria com ata concorde. O T4 atual usa o cenário sem célula. Há antecedente na O281, mas equivalência com a main [nao verificado]. `app/ponto/tests/test_intervalo_identidade_f21d.py:423-435` e `app/docs/BACKLOG.md:1764`. |
| 4. Identidade do bloqueio | Exige esclarecer a dúvida sobre os dois produtores possíveis, colisão no mesmo minuto e divergência de fuso. Caso produtivo [nao verificado]. `app/ponto/calculador/alimentacao.py:45-56` e `app/ponto/motor_calculo_v2.py:1693-1712`. |
| 5. Significado de `extra_min` | A mudança semântica existe. O diagnóstico ainda descreve a conta diária anterior. Deve ser coerente com a publicação mantida pela fatia. `app/ponto/calculador/regras.py:903-921` e `app/ponto/management/commands/diff_calculador.py:556-575`. |

Uma correção adicional ao x_2 é necessária quanto à fila 5. O exemplo B2 com HE igual a zero não entra no relatório `--abrir-he50`, pois esse leitor exige HE50 positiva. A ocorrência de uma explicação incorreta efetivamente exibida em caso positi

[truncado em 20000 de 21059 caracteres]

## 20/12 18:01 · sessao d5dd3e4509c6 · O38 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir os desfechos e avisos pelo estado final do clique e completar o leitor do Copiloto | onde: app/chamados/services/validacao.py:1242

## 1. Bloqueios

### B1 — BLOQUEIA — A validação é relida, mas o desfecho pode continuar desatualizado

**Mesma classe do B1 de x_7.** O recibo diverge do estado vigente da pergunta.

`recolher_validacoes_do_clique` percorre exclusivamente o mapa `validacoes`. Se uma chamada posterior materializar uma irmã anteriormente validada, o novo desfecho dessa irmã estará em `desfechos`, mas será descartado pelo agregador. `app/chamados/services/validacao.py:1242–1245`.

A leitura final confere a identidade e a permanência da validação, porém devolve o desfecho anteriormente armazenado. `app/chamados/services/validacao.py:1268–1273`.

Contraexemplo pelo inline:

1. A pergunta A, de escolha, tem divergência de data. A validação fica, mas a materialização é recusada. A devolução automática está restrita às respostas de hora. `app/chamados/services/materializacao.py:2170–2189`, `app/chamados/services/validacao.py:202–212,297–302`.
2. Entre dois itens do clique, outro administrador confirma a data de A pela porta real. Essa porta grava a conferência e libera a materialização. `app/chamados/views.py:1324–1350`, `app/chamados/services/validacao.py:1189–1214`.
3. A validação de B percorre novamente as perguntas validadas ainda não materializadas, aceita A e devolve seu desfecho `resolvida_sem_batida`. `app/chamados/services/materializacao.py:1871–1890,2401–2409,2493–2521`.
4. A permanece no recibo com `desfecho='recusada'` e o motivo anterior. A conferência da PK da validação passa, pois o ato de validar A permanece vigente. `app/chamados/services/validacao.py:1242–1245,1270–1273`.
5. O toast apresenta uma recusa que já foi superada e continua amarelo. `app/chamados/views_cobrar.py:244–252`, `app/templates/chamados/partials/_lista_chamados.html:171–177`.

No lote, existe a mesma lacuna de agregação. Uma âncora `data_hora` em competência aprovada oferece o caso de validação que fica sem batida, inclusive na classe A. `app/chamados/tests/test_validar_diz_o_desfecho.py:219–235`.

Se a competência for reaberta e uma chamada posterior materializar a âncora mantendo sua validação, a entrada antiga permanecerá em `nao_gravados`. A porta de reabertura existe. A conservação do ato pela cascata completa dessa sequência e sua execução pelo POST permanecem [nao verificado]. `app/ponto/services/fechamento.py:1803–1822`, `app/chamados/services/validacao.py:1360–1365`.

### B2 — BLOQUEIA — O aviso pode conservar uma recusa que já deixou de existir

**Mesma classe do B2 de x_7.**

O inline e o lote acumulam erros das irmãs de todas as iterações. Nenhum dos dois confronta esses erros com os desfechos posteriores antes de emitir o aviso. `app/chamados/views_cobrar.py:233–252`, `app/chamados/services/validacao.py:1349–1374`.

Contraexemplo:

- A validação de A encontra a irmã C anteriormente validada, mas bloqueada por divergência de data.
- A supervisão confirma a data de C entre os itens.
- A validação de B consegue materializar C.
- O erro de C recolhido na primeira iteração continua produzindo a frase `seguem sem gravar`.

O bloqueio, seu desbloqueio pela porta administrativa e a nova tentativa estão implementados. `app/chamados/services/materializacao.py:2170–2189,2506–2521`, `app/chamados/services/validacao.py:1189–1214`. Reprodução independente da sequência [nao verificado].

Há também perda da causa vigente. Se C estiver simultaneamente com datas divergentes e competência aprovada, a primeira tentativa devolve `DATA_EM_DISPUTA`. Depois da conferência, a tentativa seguinte pode devolver `COMPETENCIA_APROVADA`. A segunda causa é descartada porque o dono já está em `donos`. O administrador continua recebendo a instrução de conferir uma data já conferida. `app/chamados/services/materializacao.py:2170–2189,1810–1832`, `app/chamados/services/validacao.py:1002–1008`.

O RED de duas irmãs com causas distintas cobre donos diferentes. Ele não reproduz a mudança de causa do mesmo dono entre iterações. `app/chamados/tests/test_validar_diz_o_desfecho.py:474–537`.

### B3 — BLOQUEIA — O botão de lote do Copiloto omite os avisos

**Mesma classe do B2 de x_7.**

O lote JSON entrega `avisos`, mas existe um consumidor de produção adicional. `app/chamados/views_cobrar.py:303–308`.

O botão do Copiloto executa esse POST e constrói sua mensagem exclusivamente com `validadas` e `recusados`. `app/templates/core/_copiloto.html:248–256`.

Contraexemplo concreto com o cenário do teste `test_RED_lote_conta_gravada_com_irma_recusada`: [nao verificado]

| Campo retornado | Valor |
|---|---|
| `validadas` | 1 |
| `recusados` | [] |
| `nao_gravados` | [] |
| `avisos` | Recusa da irmã por competência aprovada |

`app/chamados/tests/test_validar_diz_o_desfecho.py:193–218`.

O Copiloto apresenta `1 caso(s) validados no seu nome. Todos entraram.` e omite a recusa da irmã. `app/templates/core/_copiloto.html:254–256`.

A porta do chat por confirmação textual está corrigida. O botão que chama diretamente o JSON permanece incompleto. `app/core/views_ia.py:191–207`, `app/templates/core/_copiloto.html:269`.

Esse leitor já estava identificado em x_8, seção 6. A entrega obrigatória da apresentação do motivo continua incompleta.

## 2. Os dois bloqueios originais de x_7

| Contraexemplo original | Veredito |
|---|---|
| Par pelo inline | **Curado.** O ato da irmã entra em `validacoes`, e ambas as PKs selecionadas podem integrar a contagem final. `app/chamados/services/validacao.py:690–715`, `app/chamados/views_cobrar.py:209,239–246`. |
| Par pelo lote | **Curado.** A segunda iteração pode encontrar a validação existente sem apagar o recibo produzido pela primeira. `app/chamados/services/validacao.py:1338–1343,1354–1370`. |
| Reabertura entre itens | **Curado no caso original.** Uma validação desfeita sai da contagem. Outra validação, inclusive no mesmo instante, exige a PK correspondente ao ato do clique. `app/chamados/services/validacao.py:1270–1273`. |
| Mesma irmã recusada duas vezes pela mesma causa | **Curado no caso original.** A deduplicação ocorre por dono antes da apresentação. `app/chamados/services/validacao.py:1000–1024`. |

O placar anexado é coerente com a cura desses exemplos, incluindo as duas portas reais do par. `x_4_placar.txt:1–6`, `app/chamados/tests/test_bug_par_projetado.py:164–184`.

Os bloqueios B1–B3 deste laudo são contraexemplos adicionais das mesmas classes.

## 3. Identidade do ato e consistência do recibo

### Conferência do escritor

- `_carimbar_validacao` acrescenta a validação nova depois das eventuais linhas da projeção antiga. `app/chamados/services/validacao.py:172–180`.
- `_no_ultimo_ato` preserva a ordem do lote. `app/chamados/models.py:5250–5266`.
- `registrar` devolve as instâncias resultantes do `bulk_create`. `app/chamados/models.py:5342–5359`.
- `_recibo_do_carimbo` toma a última instância. Portanto, pelo lote construído nesse chamador, mesmo havendo várias linhas, identifica a validação nova. `app/chamados/services/validacao.py:184–186`.

A fonte SQL elimina validações compensadas e desempata pela PK. A composta confirma a permanência da validação. `app/chamados/models.py:4182–4204`, `app/chamados/models.py:5059–5077`, `app/chamados/services/validacao.py:1256–1273`.

A confirmação da PK efetivamente devolvida pelo banco em cada execução [nao verificado].

### Caminhos examinados

| Caminho | Resultado |
|---|---|
| Par com duas validações novas | As duas identidades são recolhidas depois do sucesso do savepoint. `app/chamados/services/validacao.py:690–715`. |
| Par com irmã previamente validada | A irmã não ganha identidade nova atribuída ao clique. `app/chamados/services/validacao.py:692–693,713–715`. |
| Par desfeito | A validação indireta não entra no mapa. `app/chamados/services/validacao.py:695–715`. |
| Pergunta validada por outra pessoa | A validação de outra PK fica fora das atribuídas ao clique. `app/chamados/services/validacao.py:1271`. |
| Folga já declarada | Produz o ato próprio e `resolvida_sem_batida`. `app/chamados/services/validacao.py:569–585`. |
| Folga nova | Produz o ato próprio. A recusa posterior desfaz a transação e retorna mapa vazio. `app/chamados/services/validacao.py:601–634,648–651`. |
| Pergunta sem cartório | A validação continua passando pelo mesmo escritor. O dia do plantio possui os fallbacks existentes, e a ausência de dia exigido pode impedir o plantio. `app/chamados/services/validacao.py:834`, `app/chamados/services/materializacao.py:623–650,887–889`. |
| Posto | A validação pode permanecer sem batida e sem pendência. No lote, posto pertence à classe C. `app/chamados/services/materializacao.py:2204–2226`, `app/chamados/juizes.py:1603–1606`, `app/chamados/services/validacao.py:1465–1466`. |

**Escritor sem linhas.** `registrar([])` efetivamente pode devolver lista vazia, mas o `_carimbar_validacao` em produção sempre fornece pelo menos a linha de validação nova. `app/chamados/models.py:5305–5310`, `app/chamados/services/validacao.py:177–180`.

Existe um fallback que aceita `ato is None` e atribui ao clique qualquer validação vigente. Ele também é acionado por um retorno antigo sem `validacoes`. `app/chamados/services/validacao.py:1238–1241,1271`. Chamador de produção que alcance esse fallback após uma validação sem identidade [nao verificado].

## 4. Ordem das travas

A aquisição final do lote usa a autoridade existente. `trava_na_ordem` normaliza os colaboradores e trava por PK crescente, antes de Disputa, Chamado e Pergunta. `app/chamados/models.py:3272–3337`.

| Porta | Fronteira observada |
|---|---|
| Inline | Atomic por item, seguido de atomic próprio da leitura final. `app/chamados/views_cobrar.py:218–241`. |
| Lote JSON | Chama o lote diretamente, que encerra cada atomic antes da leitura final. `app/chamados/views_cobrar.py:299`, `app/chamados/services/validacao.py:1329–1359`. |
| Prévia | Chamada direta ao lote. `app/chamados/views_cobrar.py:427`. |
| IA | Chamada direta ao lote pelo despachante da confirmação. `app/core/views_ia.py:154–181,887–897`. |

As configurações examinadas não estabelecem `ATOMIC_REQUESTS` para os bancos apresentados. `app/config/settings/saas.py:83–92`, `app/config/settings/prod.py:9–18`.

Não encontrei inversão nova nas portas examinadas. Um chamador externo que envolva todo o lote em uma transação poderia conservar travas adquiridas na ordem das referências antes da aquisição final ordenada. Existência de tal chamador em produção [nao verificado].

### D8 — Reconferência da decisão

- Validação individual, detalhe e fio passam pela reconferência da principal, da irmã e da resposta. `app/chamados/services/materializacao.py:2372–2393`, `app/chamados/services/validacao.py:775–800`.
- Folga entra após essa reconferência e possui a segunda chamada de admissão da declaração. `app/chamados/services/validacao.py:821–823,598–604`.
- Inline reelege a disputa e reconfere C6 e L-130 antes da ação. `app/chamados/views_cobrar.py:222–230`.
- Lote reconfere validação e classe A sob a trava. `app/chamados/services/validacao.py:1332–1346`.

## 5. Compatibilidade e leitores

### Página velha e página nova

- Página dz4 com recibo dz7 apresenta a contagem e os avisos. A deduplicação pelas frases completas permanece compatível. `x_1_diff_dz7.patch`, `app/templates/chamados/partials/_lista_chamados.html:168–177`.
- Página dz7 com recibo antigo sem `desfecho` apresenta o motivo e usa amarelo para a entrada de `nao_gravados`. `app/templates/chamados/partials/_lista_chamados.html:171–177`.
- Página anterior à dz4 que conserva o handler antigo pode omitir avisos no sucesso, conforme x_7, seção 6. Coexistência efetiva durante publicação [nao verificado].

### Censo dos consumidores

A busca encontrou os leitores diretos de `validar_pergunta` enumerados no brief. `app/chamados/services/acoes_disputa.py:21,458`, `app/chamados/services/declaracao_texto.py:747`, `app/ponto/services/veredito_celula.py:310`, `app/api/foto_recebida.py:96`, `app/chamados/management/commands/validar_classe_a.py:132`.

Os quatro consumidores de `acao_validar_pergunta` também correspondem ao censo. `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`, `app/chamados/views_cobrar.py:230`, `app/chamados/services/validacao.py:1346`.

A chave opcional `avisos` é preservada no JSON, apresentada na prévia e incorporada à resposta textual da IA. Sem aviso, o lote conserva as chaves anteriores. `app/chamados/services/validacao.py:1371–1375`, `app/chamados/views_cobrar.py:303–308`, `app/templates/chamados/partials/_lote_preview.html:9–10`, `app/core/views_ia.py:206`.

O consumidor adicional do JSON é o bloqueio B3.

## 6. D7 — Frase antiga e frase nova

**Curada.** A nova frase descreve o rollback do ato de materialização, inclusive para reaproveitamento. `app/chamados/services/materializacao.py:609–610`.

A busca encontrou as asserções pelo prefixo conservado. `app/chamados/tests/test_validar_diz_o_desfecho.py:621,695,705`.

O catálogo não depende da expressão removida. As duas frases seguem pelo ramo `OUTRO`, que conserva o texto original. `app/chamados/catalogo/recusa.py:95–105`.

O teste verifica os casos criada e reaproveitada, o rollback, o motivo persistido e a tradução da frase antiga. `app/chamados/tests/test_validar_diz_o_desfecho.py:580–607`.

Ocorrências reais da frase antiga persistidas no banco [nao verificado].

## 7. RED, mutantes e selos

O placar declara o controle verde, o RED vermelho e os 14 mutantes mortos. As falhas nomeadas correspondem aos sítios e testes apresentados. [nao verificado]

| Mutante | Asserção atingida |
|---|---|
| M1 | Contagem das duas metades nos POSTs. `app/chamados/tests/test_bug_par_projetado.py:164–184`. |
| M1b | Igualdade do mapa de desfechos do par. `app/chamados/tests/test_bug_par_projetado.py:149`. |
| M2 | Duas validadas e nenhuma recusa no lote. `app/chamados/tests/test_bug_par_projetado.py:173–184`. |
| M3 | Ocorrência única da irmã no recibo e no toast. `app/chamados/tests/test_validar_diz_o_desfecho.py:387–404`. |
| M4 | Exclusão da validação desfeita. `app/chamados/tests/test_validar_diz_o_desfecho.py:449–454`. |
| M4b | Exclusão do ato posterior no mesmo instante. `app/chamados/tests/test_validar_diz_o_desfecho.py:434–454`. |
| M5 | Associação correta entre irmã e causa. `app/chamados/tests/test_validar_diz_o_desfecho.py:507–516,525–537`. |
| M5b | Aviso quando a principal é recusada no detalhe e no fio. `app/chamados/tests/test_validar_diz_o_desfecho.py:497–516`. |
| M5c | Presença da chave opcional e de seu conteúdo. `app/chamados/tests/test_validar_diz_o_desfecho.py:211–213,485–516`. |
| M5d | Aviso no JSON. `app/chamados/tests/test_validar_diz_o_desfecho.py:485–487,509–516`. |
| M5e | Aviso na resposta HTML. `app/chamados/tests/test_validar_diz_o_desfecho.py:213,512–514`. |
| M5f | Aviso no texto do chat. `app/chamados/tests/test_validar_diz_o_desfecho.py:493–516`. |
| M6 | Acesso e igualdade do mapa obrigatório. `app/chamados/tests/test_validar_diz_o_desfecho.py:545–550`. |
| M7 | Nova frase na criação e no reaproveitamento. `app/chamados/tests/test_validar_diz_o_desfecho.py:580–607`. |

`x_4_placar.txt:2–16`.

Em M6, o placar declara `ERROR`, compatível com a tentativa de acessar uma chave removida. M5c também apresenta um `ERROR` compatível com a ausência da chave obrigatória naquele cenário. A linha exata das exceções e as asserções efetivamente atingidas em cada execução permanecem [nao verificado].

O RED apresenta os testes esperados de T1–T7, mas o placar agregado não fornece tracebacks nem o conteúdo dos mutantes efetivamente aplicados. `x_4_placar.txt:2`. [nao verificado]

### F1 — FILA — Mutantes históricos sem âncora válida

**Classe selo sem mordida. Diferente dos bloqueios de x_7.**

- `lote_entrada` procura a condição seguida de `recusados.append`. O sítio atual utiliza `motivos_recusa`. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:33–35`, `app/chamados/services/validacao.py:1314–1318`.
- `lote_releitura` procura a condição seguida de `validadas += 1`. A releitura foi transferida para `validacoes_que_ficaram`. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:36–38`, `app/chamados/services/validacao.py:1262–1273`.
- `lote_entrada_sem_prefetch` procura uma ocorrência única de `.select_related('disputa').prefetch_related('decisoes')`. Existem duas ocorrências no corpo atual. Seu acionamento encontra a asserção de âncora antes de aplicar a mutação. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:44–57`, `app/chamados/services/validacao.py:1305–1306,1333–1334`.

Os testes funcionais históricos conservam suas asserções sobre validação, recusa e releitura do ato. `app/chamados/tests/test_e4c_f5_voltaD_portas.py:325–380`.

A certificação efetiva desses mutantes históricos não está demonstrada pelo novo placar. `x_4_placar.txt:3–16`.

### F2 — FILA — A catraca nominal ficou no sítio anterior

**Classe órfão e selo sem mordida. Diferente dos bloqueios de x_7.**

A ALLOWLIST ainda nomeia `_validacao_ficou`, função removida pela volta. `app/chamados/tests/test_contract_leitores_vitalidade.py:300–301`, `x_1_diff_dz7.patch`.

A catraca nominal de leituras compostas inclui `validar_lote_classe_a`, mas não inclui o novo sítio compartilhado `validacoes_que_ficaram`. `app/chamados/tests/test_e4c_f5_selo_catraca.py:17–29`.

A troca localizada da composta por leitura crua nessa função exige conferência de mordida dos demais selos. Resultado desse mutante adicional [nao verificado].

### F3 — FILA — Limitação dos dublês já registrada em x_7

**Classe selo sem mordida. Diferente dos bloqueios de x_7.**

A limitação do dublê sem `criada_neste_toque` e do backfill que despacha diretamente ao ramo permanece registrada em x_7, seção 9. Os arquivos não recebem alterações no diff fornecido. Novas consequências ou regressões desses dublês [nao verificado].

## 8. Classes de reprovação e decisão

| Classe | Veredito |
|---|---|
| Segundo juiz | O recibo consulta a composta e a fonte SQL existente. `app/chamados/services/validacao.py:1256–1271`. |
| Derivação paralela | A origem do desfecho continua sendo o materializador. Seu consumo incompleto produz B1. `app/chamados/services/validacao.py:891,1242–1245`. |
| Campo com dois significados | A contagem deixa de depender de `ok`, mas validação vigente e materialização final continuam podendo divergir no recibo. B1. `app/chamados/services/validacao.py:1270–1273`. |
| Ordem de trava | Aquisição final ordenada pela autoridade existente. `app/chamados/models.py:3272–3337`. |
| Órfão | Referência nominal à função removida. F2. `app/chamados/tests/test_contract_leitores_vitalidade.py:300`. |
| Selo sem mordida | F1 e F2. |
| Texto que diz mais que o código | D7 corrigida. Permanecem B1, B2 e B3 na apresentação do resultado. `app/chamados/services/materializacao.py:609`, `app/chamados/services/validacao.py:1373`, `app/templates/core/_copiloto.html:254–256`. |

A volta anexada declara 21.011 testes verdes e Ruff verde no hash solicitado. `x_5_volta.txt:1`. [nao verificado]

A execução independente, o impacto por colaborador e competência e a reconferência do caso 25092 permanecem [nao verificado]. O dado fornecido contém o diff, os relatos e os placares, sem a sonda nominal desse caso.

**Decisão de pouso: bloqueia.** A nova identidade resolve os contraexemplos originais de atribuição da validação, mas falta acompanhar os desfechos posteriores e conservar somente os avisos pertinentes até o fim do clique. `app/chamados/services/validacao.py:1242–1245,1270–1273,1373`.

Laudo entregue na resposta, sem escrita na cópia, sem subagentes e dentro do limite de 60 comandos. Houve uma janela de leitura de 139 linhas em `app/chamados/juizes.py:1580–1718`, acima da dieta solicitada. A suíte não foi reexecutada.

## 20/12 18:01 · sessao 9a08a42bd530 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar f1, f2 e f3 pelo envelope de leitura | onde: app/ponto/portas/celula.py:341; app/ponto/services/regularizacao.py:87; app/colaboradores/models.py:427

## Condições das três sondas

- Janela de atos desde 21/09/2026 até a execução. A f1 inclui também células futuras existentes.
- Competência determinada pela janela efetiva da empresa e entrega verificada pelo juiz vigente. `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-706`.
- Cada sonda tem prazo defensivo de 240 segundos e timeout de 15 segundos por consulta SQL. O tempo necessário para completar a frota permanece [nao verificado].
- A associação histórica entre colaborador e empresa usa o cadastro atual. Transferências anteriores podem limitar essa associação. [nao verificado]

Nenhuma sonda executada.

## Fatia 1 — Vínculo, folga e célula

SONDA f1:
```python
from collections import defaultdict, Counter
from copy import copy
from datetime import date
from functools import lru_cache
import signal

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.feriados import carregar, feriados_de, lugar_do_vinculo
from escala.models import EscalaColaborador, CelulaDia, FolgaDia
from escala.alimentacao import vinculo_do_dia, vinculo_cobre_a_data
from escala.utils import minutos_previstos_do_dia
from ponto.management.commands.gerar_celulas import montar_dna
from ponto.precedencia import fatos_do_periodo
from ponto.janelas import janela_atual
from ponto.models import FechamentoMensal
from folha.export import (
    competencia_entregue, classificar_export, montar_linhas_export,
)
from folha.services.vigia_txt import diff_de_linhas, _desmontar


def prazo(*args):
    raise TimeoutError()


def medir():
    inicio = date(2026, 9, 21)
    agora = timezone.now()
    hoje = timezone.localdate(agora)

    cs = Colaborador.objects.select_related('empresa').in_bulk()
    vinculos = defaultdict(list)
    donos_v = {}
    donos_p = defaultdict(set)

    for v in EscalaColaborador.objects.select_related(
        'tipo_escala', 'posto__municipio'
    ).iterator(chunk_size=1000):
        vinculos[v.colaborador_id].append(v)
        donos_v[v.pk] = v.colaborador_id
        donos_p[v.posto_id].add(v.colaborador_id)

    folgas = defaultdict(set)
    for vid, dia in FolgaDia.objects.order_by().values_list(
        'escala_colaborador_id', 'data'
    ).iterator(chunk_size=2000):
        folgas[vid].add(dia)

    mapas = defaultdict(dict)
    por_celula = {}
    universo = set()

    # CelulaDia — escala/models.py:1843-1889.
    for cel in CelulaDia.objects.filter(
        data__gte=inicio
    ).iterator(chunk_size=1000):
        k = (cel.colaborador_id, cel.data)
        mapas[k[0]][k] = cel
        por_celula[cel.pk] = k
        if cel.origem == 'gerada':
            universo.add(k)

    fim = max((d for _, d in por_celula.values()), default=hoje)

    # Autoridades do alcance do feriado — core/feriados.py:70,96,124.
    feriados = carregar(inicio, fim)
    por_lugar = {}

    @lru_cache(None)
    def competencia(cid, dia):
        c = cs[cid]
        fim_janela = janela_atual(dia, c.empresa)[1]
        return c.empresa_id, fim_janela.month, fim_janela.year

    @lru_cache(None)
    def entrega(tripla):
        # folha/export.py:668-706.
        return competencia_entregue(*tripla, registro=True)

    def mostrar(rotulo, grupo, base):
        def colabs(pares):
            return {c for c, _ in pares}

        exportados = {
            k for k in grupo if entrega(competencia(*k)) is not None
        }
        print(
            rotulo,
            'C', len(colabs(grupo)), '/', len(colabs(base)),
            'dia-colab', len(grupo), '/', len(base),
            'C em entregue', len(colabs(exportados)), '/', len(colabs(grupo)),
            'dia-colab em entregue', len(exportados), '/', len(grupo),
        )

    examinadas = set()
    sem_dono = set()
    geradora_invalida = set()
    dono_diferente = set()
    dna_diferente = set()
    comparadas = set()
    delta_minutos = {}
    propostas = defaultdict(dict)

    for cid, mapa in mapas.items():
        c = cs[cid]
        ecs = vinculos[cid]

        for k, cel in mapa.items():
            if k not in universo:
                continue

            d = k[1]

            # Juiz real e contrafactual sem célula.
            # escala/alimentacao.py:240-299.
            real = vinculo_do_dia(cid, d, ecs, celulas=mapa)
            cadastro = vinculo_do_dia(cid, d, ecs, celulas={})
            examinadas.add(k)

            if getattr(real, 'pk', None) != getattr(cadastro, 'pk', None):
                dono_diferente.add(k)

            # Juiz da cobertura — escala/alimentacao.py:213.
            if cel.escala_geradora_id and (
                real is None or not vinculo_cobre_a_data(real, d)
            ):
                geradora_invalida.add(k)

            if real is None:
                sem_dono.add(k)

            if real is not None and vinculo_cobre_a_data(real, d):
                ec = real
            else:
                ec = cadastro

            # Contrafactual de cadastro para comparação do DNA.
            if ec is None:
                if d <= hoje:
                    continue
                trabalha = False
            else:
                lugar = lugar_do_vinculo(ec)
                lid = getattr(lugar, 'pk', None)
                if lid not in por_lugar:
                    por_lugar[lid] = feriados_de(
                        lugar, inicio, fim, carregados=feriados
                    )

                # escala/models.py:1399-1521.
                trabalha = ec.eh_dia_trabalho_calculado(
                    d, folgas=folgas, feriados=por_lugar[lid]
                )

            # Produtor real — ponto/management/commands/gerar_celulas.py:73.
            dna = montar_dna(ec, d, trabalha)
            vid = getattr(ec, 'pk', None)
            comparadas.add(k)

            if (cel.escala_geradora_id, cel.trabalha, cel.dna) == (
                vid, trabalha, dna
            ):
                continue

            dna_diferente.add(k)

            # Alimentação contrafactual exclusivamente em memória.
            nova = copy(cel)
            nova.escala_geradora_id = vid
            nova.trabalha = trabalha
            nova.dna = dna
            propostas[cid][k] = nova

            # escala/utils.py:2395 — leitor dos minutos previstos.
            anterior = minutos_previstos_do_dia(
                c, d, celulas=mapa, folgas=folgas, escalas=ecs
            )
            atual = minutos_previstos_do_dia(
                c, d, celulas={k: nova}, folgas=folgas, escalas=ecs
            )
            delta_minutos[k] = atual - anterior

    a2_comparadas = set()
    a2_diferentes = set()

    for cid, alteradas in propostas.items():
        c = cs[cid]
        mapa = mapas[cid]
        dias = [d for _, d in alteradas]
        a, b = min(dias), max(dias)

        # Mesmo juiz A2 — ponto/precedencia.py:333-502.
        reais = fatos_do_periodo(
            c, a, b, vinculos=vinculos[cid],
            folgas_foto=folgas, celulas_geradoras=mapa,
            diagnosticar=True,
        )
        simulados = fatos_do_periodo(
            c, a, b, vinculos=vinculos[cid],
            folgas_foto=folgas,
            celulas_geradoras={**mapa, **alteradas},
            diagnosticar=True,
        )

        for k in alteradas:
            x, y = reais[k[1]], simulados[k[1]]
            if x.get('recusa') or y.get('recusa'):
                continue
            a2_comparadas.add(k)
            campos = ('tipo_do_dia', 'faixa', 'era_dia_previsto')
            if tuple(x[f] for f in campos) != tuple(y[f] for f in campos):
                a2_diferentes.add(k)

    passado = {k for k in comparadas if k[1] <= hoje}
    futuro = comparadas - passado

    mostrar('geradas examinadas', examinadas, universo)
    mostrar('geradora sem cobertura atual', geradora_invalida, universo)
    mostrar('juiz sem dono atual', sem_dono, universo)
    mostrar('dono difere do contrafactual sem celula', dono_diferente, universo)
    mostrar('DNA comparavel', comparadas, universo)
    mostrar('DNA diverge do cadastro atual ate hoje',
            dna_diferente & passado, passado)
    mostrar('DNA futuro diverge do cadastro atual',
            dna_diferente & futuro, futuro)
    mostrar('previsto mudaria',
            {k for k, v in delta_minutos.items() if v},
            set(delta_minutos))
    mostrar('A2 comparavel', a2_comparadas, dna_diferente)
    mostrar('A2 mudaria decisao', a2_diferentes, a2_comparadas)

    print(
        'delta absoluto de minutos previstos',
        sum(abs(v) for v in delta_minutos.values()),
        'universo dia-colab', len(delta_minutos)
    )
    minutos_entregues = {
        k: v for k, v in delta_minutos.items()
        if entrega(competencia(*k)) is not None
    }
    print(
        'delta absoluto de minutos previstos em entregue',
        sum(abs(v) for v in minutos_entregues.values()),
        'universo dia-colab entregue', len(minutos_entregues)
    )

    # Trilhas — core/models.py:285-316;
    # colaboradores/services/vinculo.py:402-409;
    # ponto/portas/celula.py:443-464,761-770;
    # colaboradores/services/feriado_do_posto.py:340-343.
    cadastro_c = set()
    cadastro_v = set()
    cadastro_p = set()
    edicao = set()
    regen = set()

    logs = LogAuditoria.objects.filter(
        criado_em__date__gte=inicio,
        criado_em__lte=agora,
        modelo__in=('Colaborador', 'EscalaColaborador', 'Posto', 'CelulaDia'),
    ).order_by().values_list(
        'modelo', 'objeto_id', 'acao', 'criado_em'
    )

    for modelo, oid, acao, t in logs.iterator(chunk_size=2000):
        dia = timezone.localdate(t)
        if modelo == 'Colaborador' and oid in cs and acao == 'editar':
            cadastro_c.add((oid, dia))
        elif modelo == 'EscalaColaborador' and oid in donos_v:
            if acao in ('criar', 'editar'):
                cadastro_v.add((donos_v[oid], dia))
            elif acao == 'regenerar_celulas_vinculo':
                regen.add((donos_v[oid], dia))
        elif modelo == 'Posto' and acao in (
            'marcar_feriado_do_posto', 'editar'
        ):
            cadastro_p.update((cid, dia) for cid in donos_p[oid])
        elif modelo == 'CelulaDia' and oid in por_celula:
            if acao == 'editar_dia':
                edicao.add((por_celula[oid][0], dia))

    reescritas = {}
    for cid, mapa in mapas.items():
        for k, cel in mapa.items():
            if cel.regenerada_em:
                dia = timezone.localdate(cel.regenerada_em)
                if inicio <= dia <= hoje:
                    regen.add((cid, dia))
                    reescritas[k] = dia
            if cel.editada_em:
                dia = timezone.localdate(cel.editada_em)
                if inicio <= dia <= hoje:
                    edicao.add((cid, dia))

    cadastro = cadastro_c | cadastro_v | cadastro_p
    for rotulo, atos in (
        ('cadastro C', cadastro_c),
        ('cadastro V', cadastro_v),
        ('cadastro Posto por vinculos atuais', cadastro_p),
    ):
        mostrar(rotulo + ' x regeneracao no mesmo dia do ato',
                atos & regen, atos | regen)
        mostrar(rotulo + ' x edicao no mesmo dia do ato',
                atos & edicao, atos | edicao)

    mostrar('edicao x regeneracao no mesmo dia do ato',
            edicao & regen, edicao | regen)

    cruzadas = {
        k for k, d in reescritas.items()
        if (k[0], d) in cadastro
    }
    mostrar('celulas reescritas com alteracao cadastral no dia do ato',
            cruzadas, set(reescritas))
    mostrar('DNA divergente entre essas reescritas',
            cruzadas & dna_diferente, cruzadas)

    # Comparação do TXT entregue com o gravado atual.
    # folha/export.py:802-856,879-911;
    # folha/services/vigia_txt.py:53-98,120-197.
    alvos = {
        k for k in dna_diferente | geradora_invalida | dono_diferente
        if entrega(competencia(*k)) is not None
    }
    grupos = defaultdict(set)
    for k in alvos:
        grupos[competencia(*k)].add(k[0])

    comparavel = set()
    valor_movido = set()
    porta_movida = set()
    rubricas_movidas = 0

    for tripla, ids in grupos.items():
        eid, mes, ano = tripla
        reg = entrega(tripla)
        if not reg.conteudo:
            continue

        empresa = cs[next(iter(ids))].empresa
        fechs = list(FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=mes, ano=ano
        ).select_related('colaborador'))

        itens = classificar_export(empresa, mes, ano, fechamentos=fechs)
        try:
            linhas, _ = montar_linhas_export(
                empresa, mes, ano, itens=itens, fechamentos=fechs
            )
        except ValueError:
            continue

        resultado = diff_de_linhas(reg.conteudo, linhas, itens=itens)
        vv, _, _, _ = _desmontar(
            [l for l in reg.conteudo.split('\r\n') if l]
        )
        vh, _, _, _ = _desmontar(linhas)
        ambos = {m for m, r in vv} & {m for m, r in vh}

        codigos = Counter(
            (c.codigo_dominio or '').strip().zfill(10)
            for c in cs.values() if c.empresa_id == eid
        )
        por_codigo = {
            cs[c].codigo_dominio.strip().zfill(10): c
            for c in ids
            if (cs[c].codigo_dominio or '').strip()
            and codigos[cs[c].codigo_dominio.strip().zfill(10)] == 1
        }

        comparavel.update((tripla, por_codigo[m]) for m in ambos & por_codigo.keys())

        for x in resultado['valor_moveu']:
            if x['matricula'] in por_codigo:
                valor_movido.add((tripla, por_codigo[x['matricula']]))
                rubricas_movidas += 1

        for x in resultado['porta_moveu']:
            if x['matricula'] in por_codigo:
                porta_movida.add((tripla, por_codigo[x['matricula']]))

    universo_comp = {(t, c) for t, ids in grupos.items() for c in ids}
    print('colab-competencia alvo', len(universo_comp), '/', len(universo_comp))
    print('colab-competencia com codigo comparavel nos dois TXT',
          len(comparavel), '/', len(universo_comp))
    print('colab-competencia com valor de rubrica movido',
          len(valor_movido), '/', len(comparavel))
    print('colab-competencia com porta movida',
          len(porta_movida), '/', len(universo_comp))
    print('rubricas com valor movido', rubricas_movidas,
          'universo colab-competencia comparavel', len(comparavel))

    mostrar(
        'dias alvo em colab-competencia com valor de rubrica movido',
        {k for k in alvos if (competencia(*k), k[0]) in valor_movido},
        alvos,
    )


anterior = signal.signal(signal.SIGALRM, prazo)
signal.alarm(240)
try:
    with transaction.atomic():
        try:
            with connection.cursor() as cur:
                cur.execute(
                    'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
                )
                cur.execute("SET LOCAL statement_timeout = '15s'")
            medir()
        finally:
            transaction.set_rollback(True)
    print('f1 sonda completa / pedida 1/1')
except Exception:
    print('f1 sonda completa / pedida 0/1')
finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, anterior)
```

### O que responde à ENTRADA-DE-OBRA

| Pergunta | Resposta da sonda |
|---|---|
| Já faz? | Divergências entre geradora, vínculo vigente, DNA produzido hoje, minutos previstos e decisão A2. `app/escala/alimentacao.py:240`, `app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/precedencia.py:333`. |
| Quanto afeta? | Colaboradores distintos, dia-colab, delta absoluto de minutos previstos, interseções das portas e divergências nas rubricas entregues. `app/escala/utils.py:2395`, `app/folha/services/vigia_txt.py:120`. |
| Cabe na origem? | A regeneração já dispõe das funções de vigência e produção de DNA. A aquisição antecipada e a releitura podem ser examinadas nessa própria porta. `app/ponto/portas/celula.py:267-357`. |

**Limitação decisiva.** A divergência do DNA passado perante o cadastro de hoje pode decorrer da irretroatividade prevista pelo sistema. A comparação futura tem interpretação diferente. `app/ponto/management/commands/tripwire_celulas.py:1-8`, `app/ponto/portas/celula.py:294-329`.

A diferença de rubrica entre TXT entregue e gravado atual indica movimento financeiro a investigar. Dinheiro incorreto em reais atribuível à concorrência [nao verificado]. `app/folha/services/vigia_txt.py:120-197`.

## Fatia 2 — Regularização e justificativa

SONDA f2:
```python
from collections import defaultdict, Counter
from datetime import date, datetime, time
from functools import lru_cache
import signal

from django.db import connection, transaction
from django.db.models import Subquery
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from ponto.models import Justificativa, Batida, FechamentoMensal
from ponto.turnos import dia_do_turno_da_batida
from ponto.services.fechamento import competencia_do_fato
from folha.export import (
    competencia_entregue, classificar_export, montar_linhas_export,
)
from folha.services.vigia_txt import diff_de_linhas, _desmontar


def prazo(*args):
    raise TimeoutError()


def medir():
    inicio = timezone.make_aware(datetime.combine(date(2026, 9, 21), time.min))
    fim = timezone.now()

    # Auditoria da porta real — regularizacao.py:143-151.
    atos = defaultdict(list)
    logs = LogAuditoria.objects.filter(
        modelo='Justificativa', acao='regul_retorno',
        criado_em__range=(inicio, fim),
    ).order_by().values_list('objeto_id', 'criado_em')

    for jid, t in logs.iterator(chunk_size=1000):
        atos[jid].append(t)

    n_atos = sum(map(len, atos.values()))
    print('atos de regularizacao auditados', n_atos, '/', n_atos)

    js = list(Justificativa.objects.filter(pk__in=atos).select_related(
        'colaborador__empresa', 'batida_entrada'
    ).order_by('pk'))

    ids = {j.pk for j in js}
    pares = {j.pk: (j.colaborador_id, j.data_turno) for j in js}
    tripla = {}
    entregues = set()

    @lru_cache(None)
    def entrega(eid, mes, ano):
        # folha/export.py:668-706.
        return competencia_entregue(eid, mes, ano, registro=True)

    for j in js:
        # ponto/services/fechamento.py:1979.
        mes, ano = competencia_do_fato(j.colaborador, j.data_turno)
        tripla[j.pk] = j.colaborador.empresa_id, mes, ano
        if entrega(*tripla[j.pk]) is not None:
            entregues.add(j.pk)

    def conta(rotulo, grupo, universo):
        dias = {pares[p] for p in grupo}
        base = {pares[p] for p in universo}
        de = {pares[p] for p in grupo & entregues}

        print(
            rotulo,
            'J', len(grupo), '/', len(universo),
            'C', len({c for c, d in dias}), '/', len({c for c, d in base}),
            'dia-colab', len(dias), '/', len(base),
            'C em entregue', len({c for c, d in de}), '/', len({c for c, d in dias}),
            'dia-colab em entregue', len(de), '/', len(dias),
        )

    print('J existentes referidas nos atos', len(ids), '/', len(atos))
    conta('J dos atos auditados', ids, ids)

    # Estado primário da J — ponto/models.py:143-185.
    conta(
        'J auditada com saida informada hoje',
        {j.pk for j in js if j.saida_informada is not None},
        ids,
    )

    for estado in ('pendente', 'aprovada', 'rejeitada'):
        conta('estado atual ' + estado,
              {j.pk for j in js if j.status == estado}, ids)

    donos = Justificativa.objects.filter(
        colaborador_id__in={j.colaborador_id for j in js}
    ).order_by()
    donos_dp = dict(donos.values_list('pk', 'colaborador_id'))

    # justificativa.py:396-423,491-504,757-760.
    dp = defau

[truncado em 20000 de 37727 caracteres]

## 20/12 17:59 · sessao a1f7404fc89a · - · - · origem=Ronald (tmux)

**Publicação financeira mista confirmada.** O teste atual passa por `apurar_por_fatia`, com quatro batidas e dois vínculos sobrepostos, sem célula. Demonstra contribuição positiva de HE50 de períodos sem decisão escalar. A expectativa presente consagra o defeito. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-478`.

A publicação ativada por qualquer decisão relevante soma indistintamente todos os períodos normais sobreviventes. O consumidor substitui as rubricas e remove a declaração de ausência de autoridade. `app/ponto/calculador/alimentacao.py:59-64,612-619,720-731`; `app/ponto/calculador/regras.py:905-919`.

**Classe bloqueante:** mistura silenciosa de procedência e bug provado pela porta de produção no caminho da fatia. A gravação de dinheiro exportado errado permanece [nao verificado]. O fechamento grava o oráculo separadamente, enquanto a exportação lê a versão motor. `app/ponto/services/fechamento.py:1504-1542`; `app/ponto/services/dia_pago.py:354-366,394-395`.

A classe já aparecia como FILA 1 em x_2, seção 3. A f21f acrescentou a prova pela composição real. A duplicação histórica em fatias sobrepostas é anterior e a O69 registrava zero casos produtivos em 17/12, com 303 sobreposições todas com célula. O alcance atual permanece [nao verificado]. `app/docs/BACKLOG.md:1552`.

**Cura mínima:** exigir autoridade integral dos períodos normais sobreviventes antes da publicação das cinco rubricas. Preservar o zero do dia integralmente bloqueado e o caminho anterior em dia misto. Subordinar à mesma condição os caminhos de substituição da valoração diária, inclusive a decisão isolada que elimina a contribuição de outro período. `app/ponto/calculador/alimentacao.py:646-674,720-759`.

O leitor residual `reler` emprega o mesmo predicado existencial e conserva a HE de todos os períodos normais, inclusive diante de decisão proveniente de FT. Precisa consumir a mesma condição de cobertura. `app/ponto/calculador/periodo.py:622-637,821-844,891-906`.

O RED deve inverter a expectativa do teste existente, exigir ausência da publicação parcial e aferir rubricas, trabalhado e déficit pela porta real. Deve preservar os controles de publicação homogênea, ausência integral de decisão e bloqueio total. `app/ponto/tests/test_intervalo_identidade_f21d.py:370-400,437-478`.

**Medida:** aproveitar a captura já existente do fechamento em modo leitura em `diff_calculador.py:50-57,137-158`. Contar colaboradores e dias distintos cujo resultado composto, excluídos os bloqueados identificados por `periodos_bloqueados_do_motor`, tenha simultaneamente períodos normais com e sem autoridade relevante. Somar minutos das cinco rubricas e confrontar o consumidor real. O comando pula competências guardadas (`diff_calculador.py:119-125`), cujo estoque pode ser examinado pela autoridade de leitura do espelho (`espelho.py:1031,1224`) e confrontação com o gravado. Resultado atual [nao verificado].

Abaixo de dez colaboradores e sem dinheiro errado exportado, reduzir a lista ao DP ou aviso. `app/docs/CORTES.md:717`. A O69 determina aguardar caso medido antes de reabrir o defeito histórico de sobreposição. `app/docs/BACKLOG.md:1552`.

## 20/12 17:59 · sessao fa28898f2340 · - · - · origem=Ronald (tmux)

**Reconciliador — bloqueio confirmado por regressão da f21f.** O delta x_4 introduz a substituição de faltas vigentes pela identidade escalar antiga e impede a consulta à autoridade da retratação. `app/ponto/management/commands/reconciliar_grade.py:193-201,308-309`.

O contraexemplo aproveita o T1 existente:

1. Cadastro 07:00–12:00, batidas E07:00/S11:50, duração60. A lavra publica duas faltas escalares. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-101`.
2. `salvar_tipo` altera a duração para295, acima da presença290. A duração muda sem alterar o DNA, como demonstrado no sentido inverso pelo T1. `app/escala/services/cadastro_tipo.py:309-355`; `app/ponto/tests/test_intervalo_identidade_f21d.py:88-93`.
3. Antes da nova lavra, o reconciliador pode consumir as duas faltas antigas, apesar de o juiz atual determinar desconto zero. `app/ponto/juiz_batida.py:262-273,844-854`; `app/ponto/management/commands/reconciliar_grade.py:193-201`.
4. Com chamado vivo, mantém ou relavra a cobrança antiga. Sem chamado vivo, conta CREATE antes da isenção e da autoridade de cobrança. `app/ponto/management/commands/reconciliar_grade.py:228-267,308-337`.

A ocorrência e a duração dessa janela em produção permanecem [nao verificado].

**Cuidado na cura:** `classificar_falta` também absolve dias nominalmente completos com uma falta escalar legítima. Retirar isoladamente o bypass voltaria a retratar cobranças legítimas. A identidade escalar precisa acompanhar o julgamento vigente, subordinada às guardas existentes. `app/escala/servico_jornada.py:420-487`.

O RED deve executar a edição inversa do T1 e chamar o reconciliador real antes da relavra explícita, exigindo a extinção da cobrança agora indevida. O T3 deve continuar comprovando a conservação das duas identidades enquanto legítimas. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-108,305-354`.

Contagem somente leitura pelo mesmo universo de `reconciliar_grade` e sua carga de grade e células, confrontando as faltas antigas com `periodos_do_dia`, `classificar_falta`, isenção e cobertura atuais. Contar colaboradores distintos e pares colaborador/data divergentes, discriminando chamados vivos, órfãs e CREATE falso. A incidência permanece [nao verificado]. `app/ponto/management/commands/reconciliar_grade.py:73-115,186-208,410-429`; `app/ponto/services/cartorio.py:1773-1800`.

_5849 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
