# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 08:38** · publicado em **23/12/2026 08:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 08:38 · sessao e7836f1f88ca · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado | proximo: rodar | onde: app/folha/export.py:388

### Roteiro

A geração atual utiliza o fechamento em memória, passa pela classificação e monta o TXT. Outubro ainda aplica a regra de feriado pelo vínculo do fim da janela. Novembro introduz a classificação mensal por fatia. `app/folha/views.py:203-210,254-260`; `app/folha/export.py:383-397,1192-1197`.

```python
import logging
from datetime import timedelta
from decimal import Decimal
from collections import defaultdict

from django.db import connection
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo,
    vinculo_cobre_a_data, vinculo_do_dia,
)
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import recalcular_fechamento_mes
from folha.export import (
    competencia_entregue, hash_do_txt, partes_da_linha,
    validar_layout_dominio, montar_linhas_export, classificar_export,
    eventos_do_fechamento, montar_linha_10, montar_bloco_falta,
    datas_falta, codigo_no_sistema_dominio, STATUS_NO_TXT,
    _rubricas_map,
)
from folha.services.vigia_txt import _desmontar
from folha.porta_export import estado_da_porta


def codigo_interno(codigo):
    # app/folha/export.py:843; app/colaboradores/services/cadastro.py:53
    codigo = (codigo or "").strip()
    if not codigo_dominio_e_numerico(codigo) or len(codigo) > 10:
        return None
    return codigo.zfill(10)


def perfil(linhas, codigo, mes):
    # app/folha/export.py:224-255,266-307
    # app/folha/services/vigia_txt.py:53-95
    if validar_layout_dominio(linhas):
        raise ValueError("layout")
    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("registro")
        if p["reg"] == "10" and p["competencia"] != f"2026{mes:02d}":
            raise ValueError("competencia")

    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        raise ValueError("desmontagem")

    return {
        rub: (valor, tuple(sorted(datas.get((mat, rub), ()))))
        for (mat, rub), valor in valores.items()
        if mat == codigo
    }


def vinculos(c, ini, fim):
    # app/escala/alimentacao.py:165-188,213-224,281-298
    celulas = celulas_do_periodo([c.pk], ini, fim)
    escalas = escalas_do_periodo(
        c.pk, ini, fim,
        mais=[cel.escala_geradora_id for cel in celulas.values()],
    )
    cobertos = set()
    sobrepostos = []

    dia = ini
    while dia <= fim:
        candidatos = [e for e in escalas if vinculo_cobre_a_data(e, dia)]
        cobertos.update(e.pk for e in candidatos)
        if len(candidatos) > 1:
            dono = vinculo_do_dia(c.pk, dia, escalas, celulas)
            sobrepostos.append((
                dia, sorted(e.pk for e in candidatos),
                dono.pk if dono else None,
            ))
        dia += timedelta(days=1)

    for e in sorted(escalas, key=lambda e: e.pk):
        print(
            "VINCULO", e.pk, e.data_inicio, e.data_fim,
            "ativa=", e.ativa,
            "ciclo=", e.tipo_escala.tipo_ciclo,
            "cobre_janela=", e.pk in cobertos,
        )

    for dia, candidatos, dono in sobrepostos:
        print("SOBREPOSICAO", dia, candidatos, "vale=", dono)

    print("DIAS_SOBREPOSTOS", len(sobrepostos))


def potencial(mensal, codigo, mapa, incluir_faltas):
    # Leitura dos campos mensais antes da supressao do emissor.
    # app/folha/export.py:34-45,419-475,1156-1163
    empresa = mensal.colaborador.empresa
    sistema = codigo_no_sistema_dominio(empresa)
    comp = f"{mensal.ano:04d}{mensal.mes:02d}"
    linhas = []

    for evento, valor in eventos_do_fechamento(mensal):
        if not valor:
            continue
        rub = mapa.get(evento)
        if rub is None:
            raise LookupError("rubrica sem cadastro")
        linhas.append(montar_linha_10(
            codigo, comp, rub.codigo_fopag.zfill(4),
            rub.tipo, valor, sistema,
        ))

    # As datas de falta sao lidas das decisoes da janela.
    # app/folha/export.py:169-185,215-221
    if incluir_faltas:
        faltas = datas_falta(
            mensal.colaborador, empresa, mensal.mes, mensal.ano,
        )
        if faltas:
            rub = mapa["falta_diurna"]
            linhas.extend(montar_bloco_falta(
                codigo, comp, faltas, sistema,
                rub.codigo_fopag, rub.tipo,
            ))

    return perfil(linhas, codigo, mensal.mes)


def diferente(a, b):
    return {
        rub for rub in a.keys() | b.keys()
        if a.get(rub) != b.get(rub)
    }


def lista(rubricas):
    return ",".join(sorted(rubricas)) or "0"


def formato(dados, rub, tipo):
    if dados is None:
        return "[nao verificado]"
    if rub not in dados:
        return "0 (sem linha)"
    valor, datas = dados[rub]
    if tipo == "horas":
        return f"{Decimal(valor) / 100:.2f}h"
    if tipo == "dias":
        return f"{valor}d datas={','.join(datas) or '-'}"
    raise ValueError("unidade")


def rodar(mes):
    comp = f"{mes:02d}/2026"
    entregue = "[nao verificado]"

    try:
        c = Colaborador.objects.select_related("empresa").get(pk=859)
        empresa = c.empresa
        agora = timezone.now()

        # app/folha/export.py:670-708; app/folha/models.py:75-86
        reg = competencia_entregue(empresa.pk, mes, 2026, registro=True)
        entregue = "sim" if reg is not None else "nao"
        print("COMP", comp, "empresa=", empresa.pk,
              "regime=", empresa.regime_trabalhista,
              "entregue=", entregue,
              "data=", reg.gerado_em.isoformat() if reg else "-")

        ini, fim = janela_fechamento(mes, 2026, empresa)
        print("JANELA", ini, fim)
        vinculos(c, ini, fim)

        codigo = codigo_interno(c.codigo_dominio)
        codigos = Colaborador.objects.filter(
            empresa_id=empresa.pk,
        ).values_list("codigo_dominio", flat=True)

        if codigo is None or sum(
            codigo_interno(x) == codigo for x in codigos
        ) != 1:
            raise ValueError("identificacao ambigua")

        vigente = None
        if reg is not None:
            if hash_do_txt(reg.conteudo) != reg.hash_sha256:
                raise ValueError("hash")
            linhas = reg.conteudo.splitlines()
            if len(linhas) != reg.total_linhas:
                raise ValueError("quantidade de linhas")
            vigente = perfil(linhas, codigo, mes)
            print("LINHAS_COL859_ENTREGUE", bool(vigente))

        mapa = _rubricas_map(empresa)
        tipos = defaultdict(set)
        for r in mapa.values():
            tipos[r.codigo_fopag.zfill(4)].add(r.tipo)

        # app/ponto/models.py:403-432,490
        gravado = FechamentoMensal.objects.filter(
            colaborador=c, mes=mes, ano=2026,
        ).first()
        pg = None
        if gravado is None:
            print("GRAVADO ERRO DoesNotExist")
        else:
            pg = potencial(gravado, codigo, mapa, False)
            print("GRAVADO", "status=", gravado.status,
                  "falta_h=", gravado.horas_falta,
                  "dsr_h=", gravado.horas_reflexo_dsr)

        # Caminho real da geracao, incluindo o universo da empresa.
        # app/folha/views.py:179-210,254-260
        # app/folha/porta_export.py:1377-1417
        abertos = dict(FechamentoMensal.objects.filter(
            colaborador__empresa=empresa, mes=mes, ano=2026,
            status__in=STATUS_NO_TXT,
        ).values_list("colaborador_id", "turnos_abertos"))

        print("PORTA_EMPRESA",
              estado_da_porta(empresa, mes, 2026)["codigo"],
              "tem_mensais_para_gerar=", bool(abertos))

        fechs = list(recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa.pk,
            somente_leitura=True, retornar_objeto=True,
            lavrar_dias_pagos=False, propagar_falha=True,
            agora=agora,
        ).values())

        itens = classificar_export(
            empresa, mes, 2026, fechamentos=fechs,
            abertos_gravados=abertos,
        )
        item = next(
            (i for i in itens if i["colaborador_id"] == c.pk), None,
        )
        print("CLASSIFICACAO_HOJE",
              item["status"] if item else "fora_universo",
              item["motivo"] if item else "-")

        linhas, _ = montar_linhas_export(
            empresa, mes, 2026, itens=itens, fechamentos=fechs,
        )
        hoje = perfil(linhas, codigo, mes)

        # Escritor canonico em leitura, passando por apurar_por_fatia.
        # app/ponto/services/fechamento.py:654-679,1007-1011,1389-1395
        devido = recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa.pk,
            colaborador_ids=[c.pk], somente_leitura=True,
            retornar_objeto=True, calcular_devido=True,
            lavrar_dias_pagos=False, propagar_falha=True,
            agora=agora,
        ).get(c.pk)

        if devido is None:
            raise LookupError("sem apuracao por fatia")

        pf = potencial(devido, codigo, mapa, True)
        print("FATIA", "falta_h=", devido.horas_falta,
              "dsr_h=", devido.horas_reflexo_dsr)

        # Braco B do roteiro de 17/12, pela porta real do TXT.
        # app/folha/export.py:804-859
        linhas_b, _ = montar_linhas_export(
            empresa, mes, 2026, fechamentos=[devido],
        )
        txt_b = perfil(linhas_b, codigo, mes)

        rubricas = (
            set(vigente or {}) | set(pg or {}) |
            set(hoje) | set(pf) | set(txt_b)
        )

        rub_falta = mapa.get("falta_diurna")
        cod_falta = rub_falta.codigo_fopag.zfill(4) if rub_falta else None

        print("RUBRICA | ENTREGUE | GRAVADO | HOJE | FATIA(apurado / TXT_B)")
        for rub in sorted(rubricas):
            if len(tipos[rub]) != 1:
                raise ValueError("unidade desconhecida ou ambigua")
            tipo = next(iter(tipos[rub]))

            g = formato(pg, rub, tipo)
            if rub == cod_falta and gravado is not None:
                g = f"{gravado.horas_falta}h (datas [nao verificado])"

            print(
                rub, "|", formato(vigente, rub, tipo),
                "|", g,
                "|", formato(hoje, rub, tipo),
                "|", formato(pf, rub, tipo),
                "/", formato(txt_b, rub, tipo),
            )

        referencia = vigente if reg is not None else hoje
        print("REFERENCIA", "entregue" if reg is not None else "hoje")
        print("DIF_X_FATIA_APURADA", lista(diferente(referencia, pf)))
        print("DIF_X_TXT_B", lista(diferente(referencia, txt_b)))

        dif = diferente(referencia, pf) | diferente(referencia, txt_b)
        print(f"RESUMO col859 comp={comp} entregue={entregue} "
              f"rubricas_diferentes={lista(dif)}")

    except Exception as exc:
        classe = type(exc).__name__
        print("ERRO", classe)
        print(f"RESUMO col859 comp={comp} entregue={entregue} "
              f"rubricas_diferentes=ERRO {classe}")


# bin/sonda_leitura.sh:225-241
# Evita mensagens internas com identificacao nominal.
logging.disable(logging.CRITICAL)
try:
    if connection.schema_name != "juliani":
        raise RuntimeError("tenant")
    for mes in (10, 11):
        rodar(mes)
except Exception as exc:
    print("ERRO", type(exc).__name__)
finally:
    print("FIM")
```

### Competência paga fora do sistema

O CORTE-LU2-06-PAGA declara que **outubro de 2026 das empresas 2, 3 e 4 foi pago fora do sistema**. A pertinência de col859 depende do `empresa` impresso pela sonda. `app/docs/CORTES.md:706`.

### Qual coluna vale pela regra

A referência de cálculo é a **apuração por fatia**, aplicando o regime CLT/CCT cadastrado e o vínculo que responde por cada dia, conforme L-034, L-035 e L-110. Na sobreposição, vale a geradora da célula dentro da sua vigência. Sem geradora, aplica-se a precedência existente dos vínculos elegíveis. `app/docs/LEIS.md:84-85,138`; `app/escala/alimentacao.py:281-298`; `app/ponto/services/fechamento.py:977-1011`.

A coluna FATIA mostra também o TXT B para expor eventual diferença introduzida pelo emissor histórico. Em outubro, até esse TXT pode suprimir feriado pelo ciclo do fim da janela. A rubrica juridicamente devida no caso concreto depende dos fatos e da régua aplicável. `app/folha/export.py:388-397,419-440`; `app/ponto/tests/test_feriado_um_juiz.py:757-776`. Resultado concreto de col859 [nao verificado].

### Desfechos

| Resultado | Decisão |
|---|---|
| Sem TXT entregue | Se confirmado abaixo de dez afetados, lista ao DP e encerra. `CLAUDE.md:263-271`. |
| Empresa 2, 3 ou 4, outubro | Conferir com o pagamento externo pelo DP. `app/docs/CORTES.md:706`; `app/ponto/services/fechamento.py:46-49`. |
| TXT entregue e concordante com o devido | Sem dinheiro exportado errado e abaixo de dez afetados, lista ao DP e encerra. `CLAUDE.md:268-271`. |
| TXT entregue com rubrica comprovadamente indevida | A exceção monetária exige prosseguir pelo rito da entrada. Pauta DP com os valores e `!` antes de tocar o gravado exportado ou o vínculo. `CLAUDE.md:193-196,250-253`; `app/docs/LEIS.md:127,160`. |
| Erro ou comparação inconclusiva | Completar a medida da pergunta (2). `CLAUDE.md:263-269`. |

O anexo x_2 compara duas simulações. A existência de TXT vigente, a alteração efetivamente entregue, a eventual quitação incorreta e os valores de outubro e novembro permanecem [nao verificado].

Roteiro entregue em texto, conforme a restrição de somente leitura. Execução na sombra [nao verificado].

## 23/12 08:37 · sessao fb2de3d5ddd5 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: verde | proximo: rodar | onde: app/chamados/services/disputa_emissao.py:170

```python
import datetime as dt
import io
import logging
import signal
import sys
from contextlib import redirect_stdout, redirect_stderr
from itertools import zip_longest

from django.db import connection

from chamados.models import DisputaSupervisao, PerguntaDisputa
from chamados.catalogo.query import pergunta_para_motivo, texto_pergunta_com_data
from chamados.services.disputa_emissao import (
    _derivar_chamado_destino,
    _data_furo_da_grade,
    MOTIVOS_DATADOS_SET,
    MOTIVOS_DO_DIA_SEM_FECHAR,
    MOTIVOS_QUE_PRECISAM_CHAMADO_DESTINO_SET,
)
from ponto.models import Batida
from ponto.turnos import dia_do_turno_da_batida

necessarios = MOTIVOS_QUE_PRECISAM_CHAMADO_DESTINO_SET
motivos = sorted(
    necessarios
    | ((MOTIVOS_DATADOS_SET - necessarios) & set(MOTIVOS_DO_DIA_SEM_FECHAR))
)
vias_excluidas = (
    *PerguntaDisputa.VIAS_FORA_DO_FATO,
    PerguntaDisputa.VIA_DESLIGAMENTO,
)

saida = sys.stdout
cont = dict(derivacoes=0, com_destino=0, consultas=0, erros=0)
grupos = dict(orfas=0, vivas=0, encerradas=0)
encerradas = [0, 0]
erros_preparo = 0


class Teto(BaseException):
    pass


def alarme(*args):
    raise Teto()


def emitir(linha):
    print(linha, file=saida, flush=True)


def data_iso(valor):
    return valor.isoformat() if valor is not None else "-"


def registrar_erro(disputa, motivo, exc):
    cont["erros"] += 1
    emitir(f"ERRO p{disputa.pk} {motivo} {type(exc).__name__}")


def parse_data(valor):
    try:
        return dt.date.fromisoformat(str(valor)[:10]) if valor else None
    except Exception:
        return None


def preparar_emissao(disputa, motivo):
    # disputa_emissao.py:333-437
    if pergunta_para_motivo(motivo) is None:
        return False, None

    ctx = disputa.contexto or {}
    dia = None
    texto = texto_pergunta_com_data(motivo, ctx)
    if texto is None:
        grade = _data_furo_da_grade(disputa)
        if grade:
            temporario = dict(ctx)
            temporario[motivo] = {
                **(ctx.get(motivo) or {}),
                "data": grade,
            }
            texto = texto_pergunta_com_data(motivo, temporario)
            dia = parse_data(grade)
        if texto is None:
            return False, None

    if dia is None:
        dia = parse_data((ctx.get(motivo) or {}).get("data"))

    if dia is None:
        bid = (ctx.get("ultima_batida") or {}).get("id")
        if bid:
            batida = Batida.objects.filter(
                pk=bid, colaborador=disputa.colaborador
            ).first()
            dia = dia_do_turno_da_batida(disputa.colaborador, batida)

    # Deduplicacao anterior a chamada do ramo de intervalo.
    if motivo in MOTIVOS_DATADOS_SET and motivo not in necessarios:
        if dia is None:
            return False, None
        if PerguntaDisputa.objects.filter(
            disputa=disputa, motivo=motivo,
            data_evento=dia, conversa=False,
        ).exclude(via_resolucao__in=vias_excluidas).exists():
            return False, None

    return True, dia


def derivar(disputa, motivo, dia, grupo):
    consultas = 0

    def contar(execute, sql, params, many, context):
        nonlocal consultas
        consultas += 1
        return execute(sql, params, many, context)

    cont["derivacoes"] += 1
    grupos[grupo] += 1

    try:
        with connection.execute_wrapper(contar):
            chamado, data_devolvida = _derivar_chamado_destino(
                disputa, motivo, data_pergunta=dia
            )

        destino = chamado.pk if chamado is not None else "-"
        cont["com_destino"] += int(chamado is not None)
        emitir(
            f"DEST p{disputa.pk} {motivo} {data_iso(dia)} "
            f"-> {destino} {data_iso(data_devolvida)} "
            f"consultas={consultas}"
        )
    except (Exception, Teto) as exc:
        registrar_erro(disputa, motivo, exc)
        if isinstance(exc, Teto):
            raise
    finally:
        cont["consultas"] += consultas


def sondar_emissao(disputa, grupo):
    global erros_preparo

    for motivo in motivos:
        try:
            passa, dia = preparar_emissao(disputa, motivo)
        except (Exception, Teto) as exc:
            erros_preparo += 1
            registrar_erro(disputa, motivo, exc)
            if isinstance(exc, Teto):
                raise
            continue

        if passa:
            derivar(disputa, motivo, dia, grupo)


def rodar():
    # Limite por comando SQL, exclusivamente nesta sessao.
    with connection.cursor() as cursor:
        cursor.execute("SET statement_timeout = '20s'")

    orfas = PerguntaDisputa.objects.filter(
        chamado_destino__isnull=True,
        materializada_em__isnull=True,
    ).select_related(
        "disputa__colaborador", "disputa__chamado"
    ).order_by("pk")

    for p in orfas.iterator(chunk_size=100):
        derivar(p.disputa, p.motivo, p.data_evento, "orfas")

    disputas = DisputaSupervisao.objects.select_related(
        "colaborador", "chamado"
    ).order_by("pk")

    vivas = disputas.filter(fechada_em__isnull=True)
    for d in vivas.iterator(chunk_size=100):
        sondar_emissao(d, "vivas")

    if cont["derivacoes"] < 300:
        novembro = disputas.filter(
            fechada_em__date__gte=dt.date(2026, 11, 1),
            fechada_em__date__lt=dt.date(2026, 12, 1),
        )
        dezembro = disputas.filter(
            fechada_em__date__gte=dt.date(2026, 12, 1),
            fechada_em__date__lt=dt.date(2027, 1, 1),
        )
        for par in zip_longest(
            novembro.iterator(chunk_size=100),
            dezembro.iterator(chunk_size=100),
        ):
            for mes, disputa in enumerate(par):
                if disputa is not None:
                    encerradas[mes] += 1
                    sondar_emissao(disputa, "encerradas")
            if cont["derivacoes"] >= 300:
                break


logging.disable(logging.CRITICAL)
signal.signal(signal.SIGALRM, alarme)
signal.alarm(870)

try:
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        rodar()
except (Exception, Teto) as exc:
    emitir(f"INCOMPLETO {type(exc).__name__}")
finally:
    signal.alarm(0)
    emitir(
        f"UNIVERSO orfas={grupos['orfas']} "
        f"emissao_vivas={grupos['vivas']} "
        f"encerradas_11={encerradas[0]} "
        f"encerradas_12={encerradas[1]} "
        f"derivacoes_encerradas={grupos['encerradas']} "
        f"erros_preparo={erros_preparo}"
    )
    emitir(
        f"RESUMO derivacoes={cont['derivacoes']} "
        f"com_destino={cont['com_destino']} "
        f"consultas={cont['consultas']} erros={cont['erros']}"
    )
    emitir("FIM")
```

**Fundamento no código**

- Órfãs selecionadas pelos dois campos nulos solicitados. A data passada é `p.data_evento`, exatamente como no reatamento. `app/chamados/models.py:4303` e `app/chamados/reconciliador.py:2022`.
- Disputa viva significa `fechada_em IS NULL`. `app/chamados/models.py:2079`.
- Os cinco motivos possíveis da emissão são `orfao_14h`, `saida_sem_entrada`, `ancora_ausente`, `intervalo_saida` e `intervalo_volta`. O roteiro considera os cinco por disputa, aplicando as guardas anteriores às duas chamadas. `app/chamados/models.py:4617`, `app/chamados/models.py:4660` e `app/chamados/services/disputa_emissao.py:416-437`.
- A data reproduz `_data_fallback`, incluindo a consulta à grade, o contexto do motivo e o dia do turno da última batida. Usa o contexto persistido disponível na disputa. O envelope de uma futura emissão é [nao verificado]. `app/chamados/services/disputa_emissao.py:323-326` e `app/chamados/services/disputa_emissao.py:365-413`.
- A medição usa `execute_wrapper`, abrangendo exclusivamente as consultas executadas dentro do derivador real. `app/pautas/tests/test_atomicidade_contador.py:33`.
- O complemento histórico alterna novembro e dezembro, por PK, até atingir 300 derivações ou esgotar o período. Critério adotado para a sonda. Campo de encerramento em `app/chamados/models.py:1991`.

**Aceite:** comparar todas as linhas `DEST` das duas execuções, desconsiderando apenas `consultas=`, exigindo universos iguais, zero erros e ausência de `INCOMPLETO`. Equivalência, volumes efetivos e duração real [nao verificado].

Conteúdo de `r.md` entregue nesta resposta, sob a regra de leitura exclusiva.

## 23/12 08:36 · sessao ea8ba8bea74d · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: verificar concorrencia e concluir sombra/volta | onde: app/chamados/services/disputa_emissao.py:235

1. **Mesma resposta — verde com dados estáveis.** Os filtros permanecem equivalentes. Destinos nulos não entram, destinos repetidos são absorvidos pelo conjunto e o dicionário preserva a ordem de inserção. A consulta dos chamados não tem junção multiplicadora. O desempate, o aviso e o dia devolvido permanecem iguais. `app/chamados/services/disputa_emissao.py:195–266` · `app/chamados/models.py:120`

2. **Instante da leitura — verde sequencialmente.** O juiz do dia percorre caminhos de leitura. Nenhuma gravação de pergunta foi encontrada dentro da derivação. A ocupação renasce a cada chamada, e a emissão grava a primeira pergunta antes da próxima iteração. `app/chamados/juizes.py:51–174` · `app/chamados/services/disputa_emissao.py:208–243,341,479–506`

3. **Concorrência — BLOQUEIA.** A janela de desatualização cresceu para os candidatos posteriores ao primeiro compatível. A emissão principal trava o colaborador antes de derivar. Já o reatamento pela batida deriva antes da trava da costura. Os índices únicos protegem identidades de marco e episódio, sem garantir unicidade por destino e motivo pendente. A costura relê a pergunta e o estado do chamado, sem reconferir essa ocupação. `app/chamados/services/disputa_emissao.py:712–779` · `app/chamados/reconciliador.py:1987–2023,2133` · `app/chamados/services/fio.py:1262–1273,1308–1314` · `app/chamados/models.py:4434–4447`. Duplicação efetiva em produção [nao verificado].

4. **Quem mais lê — verde.** Reatamento e emissão continuam recebendo o par. Dependência externa da quantidade antiga de consultas [nao verificado]. `app/chamados/reconciliador.py:2022` · `app/chamados/services/disputa_emissao.py:442–445`

5. **Testes — fila 1.** M6 morre pelo motivo certo, pois antecipa uma exceção que a guarda evitava. P5 também falha pelo destino indevido, independentemente do dublê. O contraexemplo faltante combina dois chamados compatíveis, primeiro livre e segundo ocupado, exigindo o par exato. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69–88,110–119,213–230` · `x_5_placar.txt:8,14`

6. **Dinheiro.** O diff introduz somente leitura. A costura existente grava a pergunta e acorda células. Divergência financeira ou em competência exportada decorrente da concorrência [nao verificado]. `app/chamados/services/disputa_emissao.py:235–241` · `app/chamados/services/fio.py:1342–1354`

7. **Pouso — BLOQUEIA pelo PRONTO pendente.** RED correto, 273 testes de controle verdes e 12 mutantes mortos (`x_5_placar.txt:1–14`). Falta confirmar a volta, resolver a dúvida concorrente e comprovar na sombra resultados idênticos com pelo menos 7.041 consultas a menos [nao verificado]. `CLAUDE.md:166–177` [nao verificado]

## 23/12 08:34 · sessao dd7a3f1407a0 · INTERVALO-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: medir e fechar contrato de cadastro | onde: app/docs/BACKLOG.md:3003

A INTERVALO-PRE-ASSINALADO-CONTRATO fechou em 23/12. `app/docs/BACKLOG.md:2955`  
A identificação Git da cópia como main está [nao verificado].

### Entrada de obra

| Item | Ainda existe? | Quem sente e efeito | Saída 7b | Cruzamento |
|---|---|---|---|---|
| 1. Dia 0/00 | Sim. `app/escala/models.py:705` | Cadastro. 0/407 tipos com colisão na medida anterior. Sem dinheiro errado. `app/docs/RELATO.md:8988` | Nada agora. | Entrada da célula. |
| 2. Personalizada | Sim. `app/escala/models.py:781` | Tela/DP. Recusa jornada fictícia. Pessoas [nao verificado]. | Validação pelo horário real do dia. | Modelo hospeda juiz da célula. `app/core/juizes.py:192` |
| 3. Minutos divergentes | Sim. `app/ponto/juiz_batida.py:153-185` | Folha. Pode alterar indenização. Pessoas e valores [nao verificado]. `app/docs/RELATO.md:6829` | Caso na bateria v3 e medida. | `app/ponto/turnos.py:1583`. DIA-DA-BATIDA-JUIZ-UNICO, `app/docs/BACKLOG.md:1943`. |
| 4. Legado impede edição | Sim. `app/escala/models.py:356`, `app/chamados/services/limbo_folgas.py:76-87` | DP. Impede aceite. Dois colabs ligados a tipo irregular na medida anterior. Edições recusadas [nao verificado]. `app/docs/RELATO.md:6466,8268` | Lista ao DP e correção cadastral. | Aceite também consta na O121 F2. `app/docs/BACKLOG.md:1415` |
| 5. Lista só piso 60 | Sim. `app/relatorios/pendencias.py:138` | DP. Omissão na lista, sem escrita financeira direta. Pessoas [nao verificado]. | Lista ao DP. Escopo de 60 deliberado. `app/docs/RELATO.md:9400` | Validação existente. |
| 6. Ajuste automático | Sim. `app/escala/management/commands/ajustar_escalas_auto.py:95` | DP. Recusa interrompe lote; ajustes anteriores podem permanecer aplicados. Pessoas [nao verificado]. | Lista ao DP pelo DRY. | Derivação e regeneração da célula. `app/escala/services/escala_auto_executor.py:101-114` |
| 7. Cópia perde indenizável | Sim. `app/escala/services/cadastro_tipo.py:391-413` | Cadastro e folha. Pode alterar dinheiro futuro. Pessoas [nao verificado]. `app/docs/LEIS.md:79` | Preservar a escolha na origem. | Entrada do juiz da ata. `app/ponto/juiz_batida.py:438` |
| 8. ERROR como prova | Histórico confirmado. Erro atual [nao verificado]. `app/docs/RELATO.md:6747` | Certificação. Efeito no produto [nao verificado]. | Nada próprio. RED pela regra. `CLAUDE.md:169-176` | [nao verificado] |
| 9. Smoke de 1 s | Sim. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:78,145` | Teste. Sem efeito financeiro. | Nada. Saldo já aceito. `app/docs/BACKLOG.md:3005` | Instrumento. |
| x₂. Aviso da base | Ausente. `app/escala/services/cadastro_tipo.py:302-309` | Tela/DP. 36/242 tipos, 41 colabs nas comps 10/11. Efeito financeiro [nao verificado]. `app/docs/RELATO.md:9135` | Aviso que permite salvar. `app/docs/RELATO.md:15305` | Juiz existente `app/escala/servico_jornada.py:159`. |

### 1. Fatia escolhida — cadastro (2, 7 e x₂)

| Arquivo | Regra e RED | Mutante |
|---|---|---|
| `app/escala/models.py:758-835` | Personalizada seg. 06–10, ter. 15–19, pausa zero: aceita. Dia real acima de 6 h com pausa 59: recusa. | Restaurar piso sobre envelope fictício ou dispensar piso do HPD. |
| `app/escala/services/cadastro_tipo.py:391-413` | Cópia preserva `True` e `False`, inclusive indenizável com pausa inferior a 60. | Omitir a flag. |
| `app/escala/views_wizard.py:110-126` | Avisar divergência nos dois sentidos pelo juiz existente. Vão 120/121, concordância, noturno legítimo e legado. | Omitir aviso, inverter comparação ou recusar noturno legítimo. |

**Teto proposto:** uma fatia, duas voltas. Mão única por `models.py`. `bin/mao_unica.py:31-34`. Sem necessidade de editar os três arquivos da O121 pelo recorte acima.

### 2. Medida antes do construtor

- **Cadastro:** todos os tipos e vínculos vigentes, `TipoEscala.violacoes_intervalo_piso_legal()` e `piso_intervalo_art71()`. Contar falsas recusas da personalizada, legado e piso 15. `app/escala/models.py:6,830`, `app/escala/alimentacao.py:227`.
- **Ajustes e cópias:** `dry_da_frota()`, propostas automáticas e tipos indenizáveis vinculados. A cópia histórica não registra diretamente o original. Perda efetiva [nao verificado]. `app/escala/services/escala_auto.py:163`, `app/escala/services/cadastro_tipo.py:406`.
- **Dinheiro:** universo inteiro das comps 12 e 11, por `universo_da_competencia()`, `janela_fechamento()`, `intervalo_cadastrado()` e `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Colabs, dias, minutos por rubrica e competência. `app/ponto/services/fechamento.py:511,654`, `app/ponto/janelas.py:66`, `app/ponto/juiz_batida.py:136`. Aplicar o limite da entrada. `CLAUDE.md:262-276`.

### 3. Lei

**Nenhuma pergunta nova.** L-031 decide a flag, L-032 a autoridade do intervalo cadastrado e L-091 a geometria. A saída simples já está decidida pela MENOS-E-MAIS. `app/docs/LEIS.md:79,82,126`, `CLAUDE.md:179-183`.

## 23/12 08:33 · sessao c2d617b9da6c · - · - · origem=Ronald (tmux)

| Item | Estado e efeito | Saída e cruzamento |
|---|---|---|
| 0/00 | Existe. Aceita chaves não canônicas. Medida de 0/407 tipos com duplicidade, POST artesanal, sem dinheiro errado. `app/escala/models.py:676–711`, `app/docs/RELATO.md:8988`. | Validação na origem, dispensável como obra isolada. |
| Personalizada | Existe. Menor entrada e maior saída produzem jornada escalar fictícia e recusa indevida. Pessoas [nao verificado]. `app/escala/services/cadastro_tipo.py:63–71,208–221`, `app/escala/models.py:781–789,998–1003`. | Validação pelo HPD real. A mesma cura beneficia a lista DP (`models.py:830–835`). |
| Minutos divergentes | Existe. Uma pausa HPD cai indevidamente no escalar/duração. Pode alterar indenização. Pessoas e dinheiro exportado [nao verificado]. `app/ponto/juiz_batida.py:153–185`, `app/ponto/motor_calculo_v2.py:940–956,2155,3214–3232`. | Caso na bateria v3 e medida. Eventual fatia da DIA, que recebeu os sítios do motor (`BACKLOG.md:1943`). |
| Legado recusando edição | Existe. `full_clean` barra save, aceite devolve recusa ao DP. Dois colaboradores com tipo irregular anteriormente medidos, quantidade de edições impedidas [nao verificado]. `app/escala/models.py:356–360,934–935`, `app/chamados/services/limbo_folgas.py:76–87`, `app/docs/RELATO.md:6466,8268`. | Lista DP e correção do cadastro. O121 F2 também trata aceite de folga (`BACKLOG.md:1415`). |

**RED sugerido para personalizada:** HPD segunda 06–10, terça 15–19, duração zero deve salvar. Dia realmente superior a seis horas, pausa 59, deve recusar. Padrão regular e plantão integral conservam validação. Mutante restaura piso sobre envelope fictício. `cadastro_tipo.py:63–71,208–221`, `models.py:758–835`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:282–321`.

O aviso x2 deve permitir salvar, conforme decisão expressa em `app/docs/RELATO.md:15305`.

**Sonda:** universo completo de tipos com vínculos, competências 12 e 11 via `universo_da_competencia` e `janela_fechamento`, comparar pausas do vínculo com `intervalo_cadastrado`; derivar rubricas por `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)`. `app/ponto/services/fechamento.py:511,654–684`, `app/ponto/janelas.py:66`, `app/escala/alimentacao.py:240`.

L-032 já resolve a autoridade do cadastro e o aval registrado determina que, com dia, sejam lidas as pausas daquele dia. Nenhuma pergunta de lei necessária para esses quatro itens. `app/docs/LEIS.md:82`, `app/docs/RELATO.md:8015`.

## 23/12 08:33 · sessao 701756efc076 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: completar o DIFF do Esmeril na main de 23/12 | onde: app/ponto/services/esmeril_espelho.py:186

**1. Medida de 17/12**

| Competência | Pessoas A1/A6 | Colab-dias | Minutos |
|---|---:|---:|---|
| 10 | 0 | 0 | [nao verificado] |
| 11 | 1 | 1 | [nao verificado] |
| 12 | 0 | 0 | [nao verificado] |
| Lavra efetiva | 3 | 33 | [nao verificado] |

Fonte: `x_3_medida_da_sombra.txt:2-6`. Leitor: `assinaturas_do_colab`, A1/A6, `app/ponto/services/esmeril_espelho.py:186-225`.

Na folha, a geradora vencida atinge 44/57/20 pessoas. Há mudanças de DSR em 38/52/57 pessoas conforme o BACKLOG. O anexo apresenta `exportada None` e registra mudança de rubricas TXT em uma pessoa na comp 10. Dinheiro efetivamente exportado errado [nao verificado]. `app/docs/BACKLOG.md:1830`; `x_3_medida_da_sombra.txt:18,29,35-37`.

**2. Leitores restantes**

- Esmeril e export resolvem pelo **fim da janela**. `app/ponto/services/esmeril_espelho.py:186`; `app/folha/export.py:359`.
- Vigia resolve por **hoje**. `app/ponto/management/commands/vigiar_motor_autoridade.py:51`.
- Diff conserva `ativa=True` deliberadamente como comparador histórico. `app/ponto/management/commands/diff_espelho_alimentacao.py:95`; `app/ponto/tests/test_regua_do_periodo_vem_da_janela.py:187-194`.
- Espelho e PDF migraram. Triagem e reconciliação consultam o dia pertinente. `app/ponto/services/espelho.py:1231`; `app/relatorios/pdf_espelho.py:243`; `app/ponto/services/triagem_batida.py:147,414-415`; `app/ponto/management/commands/reconciliar_grade.py:195`.

**3. ENTRADA-DE-OBRA**

1. **Já faz?** O escritor apura por fatia. O Esmeril ainda usa um motor para toda a janela. `app/ponto/services/fechamento.py:1007`; `app/ponto/services/esmeril_espelho.py:193-198`.
2. **Quanto?** A1/A6 abaixo de dez pessoas na medida antiga. Minutos, cobertura integral da classe e impacto atual [nao verificado].
3. **Saída existente?** Lista ao DP para A1/A6, admin para geradora vencida, O69 para DSR. Troca de vínculo entra como caso do v3. `CLAUDE.md:265-273`; `app/docs/BACKLOG.md:1830`.
4. **Dependência?** A causa A da DIA ainda altera os cálculos consumidos pelo Esmeril. Espera medida e `!`. O121 tem as fatias 2/3 e 3/3 pendentes sobre atos de cadastro. Sobreposição direta com uma cura exclusiva do Esmeril [nao verificado]. `app/docs/CORTES.md:1220,1228`; `app/docs/BACKLOG.md:1943,1414-1416`.
5. **Teto?** Obra encerrada após c6. Teto contratual disponível [nao verificado]. Nova abertura exige teto escrito. `app/docs/BACKLOG.md:1830`; `CLAUDE.md:277-280`.

**4. Decisão — medida**

Manter o encerramento enquanto se completa a pergunta (2) da entrada. `CLAUDE.md:251-271`.

Medir, somente em leitura, nas comps 10/11/12 e lavra efetiva, todo o universo do Esmeril. Comparar `assinaturas_do_colab` atual com a apuração pela porta existente `apurar_por_fatia`, contando pessoas, jornadas, datas publicadas e minutos de atraso, antecipada e HE, com diferenças positivas e negativas separadas. Estratificar por vínculo divergente, testar o filtro no universo inteiro e na competência anterior. Conferir TXT vigente contra devido e identificar casos sem resposta. `app/ponto/services/esmeril_espelho.py:186-225`; `app/ponto/services/fechamento.py:167`; `CLAUDE.md:265-271`.

Abaixo de dez pessoas e sem dinheiro exportado errado, lista ao DP e fecha. `CLAUDE.md:252-253`.

Identidade Git da cópia [nao verificado].

## 23/12 08:32 · sessao ec692ca15c48 · - · - · origem=Ronald (tmux)

| Item | Existe e efeito | Saída e dependência |
|---|---|---|
| Piso 60 na lista | Sim. DP/tela, sem escrita financeira direta. `relatorios/pendencias.py:138–168` | Lista ao DP, conforme escopo deliberado em `RELATO.md:9400`. |
| Recusa no ajuste automático | Sim. Interrompe comando manual após ajustes anteriores; atomicidade por vínculo. `ajustar_escalas_auto.py:93–100`, `escala_auto_executor.py:101–114` | Lista DRY ao DP. Derivação e regeneração de células. |
| Cópia perde flag | Sim. Pode alterar dinheiro futuro. `cadastro_tipo.py:391–413`, `models.py:107`, `LEIS.md:79–80` | Preservar flag na origem; entrada do juiz `juiz_batida.py:438`. |
| ERROR como prova | Causas específicas [nao verificado]. | RED pela regra, `CLAUDE.md:169–176`. |
| Smoke com teto de 1 s | Sim, somente teste. `test_smoke_feriado_chromium_encerramento.py:78,145` | Nada. Risco já registrado e aceito em `RELATO.md:8623–8627`. | [nao verificado]

Pessoas efetivamente atingidas pelos cinco itens [nao verificado].

A cópia pode ser corrigida na mesma porta do aviso x₂. RED preserva `True` e `False`, incluindo intervalo inferior a 60 com flag `True`. Mutante omite a flag e restaura o defeito. A decisão registrada para x₂ é **aviso sem impedir salvar** (`RELATO.md:15305`).

Nenhuma pergunta de lei demonstrada. O piso está em `models.py:6–20`, a flag em `LEIS.md:79–80`.

## 23/12 08:32 · sessao 22f747bd2f7c · - · - · origem=Ronald (tmux)

**x2 — aviso do tipo de escala:** permanece ausente. São 36 de 242 tipos em uso, ligados a 41 colaboradores (BACKLOG.md:841). A ausência do aviso incomoda o DP e a tela, com efeito financeiro dos tipos divergentes [nao verificado]. O motor ainda consulta a base no sentido inverso da divergência (motor_calculo_v2.py:4089-4150).

**Saída:** aviso simples na origem, conforme decisão explícita de RELATO.md:15305. A recusa impediria cadastro legítimo de noturno contínuo (test_jm_derivado.py:77-85). L-091 (LEIS.md:126) responde à geometria existente.

Fatia de uma volta em cadastro_tipo.py:302-309 e views_wizard.py:110-126, reaproveitando `eh_turno_partido_do_tipo` (servico_jornada.py:159-164), sem cruzar os arquivos da O121. RED nos dois sentidos da divergência, acordo sem aviso, noturno e legado salvos com aviso e base preservada. Mutantes de supressão, inversão da comparação e recusa indevida. A base personalizada sob pai vem de `tipo_base_ref` (cadastro_tipo.py:166-173). Nenhuma pergunta adicional de lei.

## 23/12 08:30 · sessao 08fc0562432b · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code roda o controle de 31 módulos, Ruff e mutantes | onde: app/core/tests/test_selo_performance.py:568

### Acertos

- **D-1:** `precedencia.py` está byte a byte igual a `8c1318dc6`. O calendário deixou de fornecer `folgas_lancadas`. (`app/ponto/precedencia.py:333`, `app/colaboradores/services/calendario.py:754`)
- **D-2:** a segunda foto mensal é lida pela autoridade do espelho, chamada uma vez por abertura, fora dos candidatos. Sua assinatura não recebe a carga. O teste exige `(2, 2)` para 1, 5 e 31 candidatos, preservando os tetos de consultas dentro dos ensaios. (`app/ponto/services/espelho.py:396`, `app/ponto/services/espelho.py:1031`, `app/ponto/services/espelho.py:1128`, `app/core/tests/test_selo_performance.py:568`)
- **D-3:** o dublê ganhou os três métodos consumidos pelo calendário. As asserções permanecem intactas. (`app/ponto/tests/test_resolver_f1a_grade.py:176`)
- **D-4:** a inserção atualiza as células existentes em caso de conflito. A asserção de 420 minutos permanece. (`app/ponto/tests/test_veredito_view.py:669`, `app/ponto/tests/test_veredito_view.py:687`)

### Verificação

- 44 testes sem banco passaram em `app/ponto/tests/test_resolver_f1a.py:62`.
- Sintaxe dos cinco arquivos alterados e `git diff --check` passaram.
- Os seis testes de apresentação encontraram `ModuleNotFoundError: django.template`. (`app/ponto/tests/test_resolver_f1a_grade.py:25`)
- Controle de 408 testes, Ruff, mutantes e abertura de col926 abaixo de 3 s: [nao verificado]. [nao verificado]

### Mutantes

As definições de M1 a M6 da entrega anterior não constam dos anexos. Aplicabilidade individual: [nao verificado].

Seguem patches independentes para os pontos alcançados pelo acerto.

**Retorno do parâmetro proibido.** RED esperado no selo de assinatura (`app/ponto/tests/test_grade_folga_juiz_sitios.py:182`).

```diff
--- a/app/ponto/precedencia.py
+++ b/app/ponto/precedencia.py
@@ -331,7 +331,7 @@
 
 
 def fatos_do_periodo(colab, data_ini, data_fim, *, feriados=None, vinculos=None, folgas_foto=None,
-                     celulas_geradoras=None, diagnosticar=False):
+                     celulas_geradoras=None, diagnosticar=False, folgas_lancadas=None):
     """A MESMA lei de `fatos_do_dia`, para a janela inteira. -> {data: fatos}
 
     `diagnosticar=True` conserva a janela para apresentacao: um dia recusado
```

**Remoção do reúso da foto mensal.** RED esperado por crescimento das leituras (`app/core/tests/test_selo_performance.py:568`).

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3418,10 +3418,8 @@
 
     def folgas_foto(self, colab):
         from escala.alimentacao import folgas_do_periodo
-        if colab.pk not in self._folgas_foto:
-            self._folgas_foto[colab.pk] = folgas_do_periodo(
-                [e.pk for e in self.vinculos_de(colab.pk)], self.ini - datetime.timedelta(days=1), self.fim)
-        return self._folgas_foto[colab.pk]
+        return folgas_do_periodo(
+            [e.pk for e in self.vinculos_de(colab.pk)], self.ini - datetime.timedelta(days=1), self.fim)
 
     def folgas_lancadas(self, colab):
         from ponto.precedencia import folgas_lancadas_do_periodo
```

**Remoção do reúso das folgas lançadas.** RED esperado pelo mesmo controle de custo constante (`app/core/tests/test_selo_performance.py:568`).

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3425,9 +3425,7 @@
 
     def folgas_lancadas(self, colab):
         from ponto.precedencia import folgas_lancadas_do_periodo
-        if colab.pk not in self._folgas_lancadas:
-            self._folgas_lancadas[colab.pk] = folgas_lancadas_do_periodo(colab, self.ini, self.fim)
-        return self._folgas_lancadas[colab.pk]
+        return folgas_lancadas_do_periodo(colab, self.ini, self.fim)
 
     def cobertura_folha(self, colab):
         if colab.pk not in self._ausencias_folha:
```

**Retorno da consulta da reserva intermitente por candidato.** RED esperado pela consulta de `CelulaDia` (`app/ponto/tests/test_veredito_view.py:688`).

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1632,9 +1632,7 @@
         _inicio_reserva = min(_pre_ini, _d_min_locs) - datetime.timedelta(days=1)
         _pad_reserva, _ = _janela_com_pad(_inicio_reserva, ref)
         _fim_reserva = _pad_ini - datetime.timedelta(days=1)
-        _cels_gr.update(celulas_do_periodo([colab.id], _pad_reserva, _fim_reserva)
-                        if not getattr(carga, '_ensaio', False)
-                        else carga.celulas_de(colab.id, _pad_reserva, _fim_reserva))
+        _cels_gr.update(celulas_do_periodo([colab.id], _pad_reserva, _fim_reserva))
 
     _turnos_pre = {}
     for _t_pre in _parear({_dk: _c for (_cc, _dk), _c in _cels_gr.items()}, inicio=_inicio_reserva,
```

Motivo efetivo dos REDs e morte dos mutantes: [nao verificado].

LEI-AKITA: origem=app/colaboradores/services/calendario.py:733, testemunha=app/ponto/turnos.py:3419, RED=app/core/tests/test_selo_performance.py:495, juizes novos=0, padrao=Identity Map.

## 23/12 08:29 · sessao 315752cdcff8 · PAR-NAO-ADJACENTE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/escala/utils.py:480

```python
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import datetime, time, timedelta
from types import SimpleNamespace
from unittest.mock import patch
import signal

from django.db import transaction  # app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:16
from django.utils import timezone  # app/ponto/turnos.py:39

from escala.alimentacao import vinculo_do_dia  # app/escala/alimentacao.py:240
from escala.utils import (
    _papeis_do_turno,                 # app/escala/utils.py:450
    montar_grade_prevista_periodo,   # app/escala/utils.py:2278
)
from folha.export import (
    competencia_entregue,           # app/folha/export.py:670
    grade_do_fechamento,            # app/folha/export.py:329
)
from ponto import turnos as pt
from ponto.janelas import janela_fechamento  # app/ponto/janelas.py:66
from ponto.models import DiaPago             # app/ponto/models.py:286
from ponto.services.dia_pago import por_dia_da_grade  # app/ponto/services/dia_pago.py:386
from ponto.services.fechamento import universo_da_competencia  # app/ponto/services/fechamento.py:511

COMPS = [(m, 2026) for m in range(8, 13)] + [(1, 2027)]
EMPRESAS = (1, 2, 3, 4)
LOTE = 80
UM_DIA = timedelta(days=1)
AGORA = timezone.now()

contas = {comp: Counter() for comp in COMPS}
erros = Counter()
realizado_original = pt.realizado_do_dia       # app/ponto/turnos.py:757
intervalos_original = pt.intervalos_do_turno   # app/ponto/turnos.py:485


class PrazoSonda(BaseException):
    pass


class SemObservacaoDoJuiz(Exception):
    pass


class ConvocacaoIndeterminada(Exception):
    pass


def prazo(signum, frame):
    raise PrazoSonda()


def comp_txt(comp):
    return f"{comp[0]:02d}/{comp[1]}"


def numero(valor):
    return "NA" if valor is None else f"{valor:g}"


def erro(comp, empresa, cid, etapa, exc):
    tipo = type(exc).__name__
    erros[etapa, tipo] += 1
    contas[comp]["erros"] += 1
    print("ERRO", comp_txt(comp), empresa,
          f"col{cid:03d}" if cid is not None else "-",
          etapa, tipo, flush=True)


@contextmanager
def leitura():
    # Defesa adicional ao role leitor do envelope.
    # bin/sonda_leitura.sh:10-16
    # app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:205-229
    with transaction.atomic():
        try:
            yield
        finally:
            transaction.set_rollback(True)


def pares(turno):
    # Leitores complementares das marcas do mesmo juiz.
    # app/ponto/turnos.py:485-549
    return set(intervalos_original(turno)) | set(pt.pausas_abaixo_do_piso(turno))


def conflitos(conjunto):
    return {
        (s, e) for s, e in conjunto
        if any(s < a < e < z or a < s < z < e
               for a, z in conjunto)
    }


def aninhados(conjunto):
    # LEI-PAR-ANINHADO: a externa absorve a interna.
    # Preserva os conflitos segundo app/docs/PROMPTS.md:2003.
    cruzados = conflitos(conjunto)
    return {
        (s, e) for s, e in conjunto - cruzados
        if any(a <= s < e <= z and (a, z) != (s, e)
               for a, z in conjunto - cruzados)
    }


def intervalos_regra(turno):
    # O somatorio real desconta cada intervalo devolvido pelo leitor.
    # Absorcao somente na avaliacao da regra, em memoria.
    # app/ponto/turnos.py:739-742; app/docs/PROMPTS.md:2003
    return [p for p in intervalos_original(turno)
            if p not in aninhados(pares(turno))]


def par_txt(turnos):
    conjunto = {p for turno in turnos for p in pares(turno)}
    return ",".join(
        f"{timezone.localtime(s).isoformat()}>{timezone.localtime(e).isoformat()}"
        for s, e in sorted(conjunto)
    ) or "-"


def peneira(turno, obs):
    # Reproduz o criterio de x_3 sobre o consumidor REAL.
    # app/escala/utils.py:450-487
    locais = sorted(
        (timezone.localtime(b.timestamp), b.tipo)
        for b in turno.batidas
    )
    pos = {instante: i for i, (instante, _) in enumerate(locais)}

    internos = {
        (s, e) for s, e in pares(turno)
        if s in pos and e in pos
        and 0 < pos[s] < pos[e] < len(locais) - 1
    }
    if not internos:
        return False

    cruzados = conflitos(internos)
    obs["pares_conflitantes"] += len(cruzados)
    internos -= cruzados

    papeis = _papeis_do_turno(turno, locais, [False] * len(locais))
    if papeis is None:
        obs["turnos_sem_papeis"] += 1
        return False

    publicados = defaultdict(dict) [nao verificado]
    for indice, papel in papeis:
        if isinstance(papel, tuple) and papel[0] == "par":
            publicados[papel[1]][papel[2]] = locais[indice][0] [nao verificado]

    pares_publicados = {
        (p["S"], p["E"]) for p in publicados.values() [nao verificado]
        if "S" in p and "E" in p
    }

    filtro = {(s, e) for s, e in internos if pos[e] - pos[s] > 1}
    omitidos = internos - pares_publicados
    obs["fp"] += len(filtro - omitidos)
    obs["fn"] += len(omitidos - filtro)
    obs["pares_omitidos"] += len(filtro & omitidos)
    return bool(filtro & omitidos)


def minuto_folha(linha):
    # Exatamente a derivacao do realizado que alimenta FechamentoMensal
    # e DiaPago, incluindo teto diario e SUPRIME.
    # app/ponto/services/fechamento.py:1338-1342
    # app/ponto/services/dia_pago.py:386-421
    if linha is None or linha.get("tipo_dia") in (
        "sem_celula", "indefinido"
    ):
        return None

    _, _, real = por_dia_da_grade({"dias": [linha]})
    return real.get(linha["data"], 0)


def montar_hoje(colab, ini, fim, dias_achados):
    observacoes = {}

    def observar(colaborador, data, *args, **kwargs):
        # Observador da chamada REAL posterior a realimentacao da ata.
        # Os parametros de janela, intervalo livre e previsto sao os
        # mesmos que a grade passou ao juiz. [nao verificado]
        # app/escala/utils.py:2059-2078,2233-2246
        resultado = realizado_original(colaborador, data, *args, **kwargs)
        if data in dias_achados:
            observacoes[data] = (
                dict(kwargs),
                [t for t in kwargs["turnos"] if t.data_turno == data],
            )
        return resultado

    # Mesmo envelope do julgamento do cartorio. Chamamos somente
    # o montador em memoria, uma vez por pessoa e competencia.
    # app/ponto/services/cartorio.py:1378-1396
    inicio = timezone.make_aware(datetime.combine(ini - UM_DIA, time.min))
    limite = timezone.make_aware(
        datetime.combine(fim + timedelta(days=3), time.min)
    )
    batidas = list(pt.batidas_apuraveis(
        colab, inicio, limite - timedelta(microseconds=1)
    ))  # app/ponto/turnos.py:2997

    ref = fim + UM_DIA
    with patch.object(pt, "realizado_do_dia", observar):
        grade = montar_grade_prevista_periodo(
            colab, batidas, dias=(fim - ini).days + 2,
            ref=ref, agora=AGORA,
        )

    # O montador devolve dias em ordem decrescente, sem chave data.
    # app/escala/utils.py:1949-1990; app/ponto/services/cartorio.py:1404-1406
    linhas = {
        ref - timedelta(days=i): dict(linha, data=ref - timedelta(days=i))
        for i, linha in enumerate(grade["dias"])
        if ini <= ref - timedelta(days=i) <= fim
    }
    return linhas, observacoes


def regra_do_dia(colab, dia, turnos_dia, observacao, linha, carga):
    argumentos, turnos_ata = observacao

    # Conserva os turnos JA julgados na primeira passagem do censo.
    # Assim realizado_do_dia nao consulta novamente a ata para parear.
    # app/ponto/turnos.py:757-779
    argumentos = dict(argumentos, turnos=turnos_dia)
    with patch.object(pt, "intervalos_do_turno", intervalos_regra):
        regra = realizado_original(colab, dia, **argumentos)

    bruto_regra = regra.minutos
    bruto_hoje = linha["minutos_realizados"]
    if bruto_regra is None:
        return None, bruto_hoje, None

    referencia = dict(linha, minutos_realizados=bruto_regra)

    # No intermitente convocado, o previsto deriva do realizado.
    # Conservar um previsto produzido pelo minuto errado mascararia
    # o efeito da omissao. app/escala/utils.py:2250-2258
    esc = vinculo_do_dia(
        colab.pk, dia, carga.vinculos_de(colab.pk),
        celulas=carga.celulas_de(colab.pk, dia, dia),
    )
    if (esc and esc.tipo_escala
            and esc.tipo_escala.tipo_ciclo == "intermitente"):
        if linha["tipo_dia"] == "trabalho":
            referencia["minutos_previstos"] = bruto_regra
        elif linha["tipo_dia"] == "ausencia":
            if bruto_hoje > 0 and linha["minutos_previstos"] == bruto_hoje:
                referencia["minutos_previstos"] = bruto_regra
            elif bruto_regra != bruto_hoje:
                raise ConvocacaoIndeterminada()

    return bruto_regra, bruto_hoje, minuto_folha(referencia)


def medir_pessoa(comp, empresa, exportada, colab, ini, fim, achados, carga):
    obs = contas[comp]
    cid = colab.pk
    mes, ano = comp
    gravados = {}
    vigentes = {}
    linhas = {}
    observacoes = {}

    try:
        with leitura():
            # Campo diario gravado em MINUTOS, somente versao motor.
            # app/ponto/models.py:316-329,345-356,391-392
            gravados = dict(DiaPago.objects.filter(
                colaborador_id=cid, mes=mes, ano=ano,
                tipo=DiaPago.TIPO_DIA, versao="motor",
                data__in=list(achados),
            ).values_list("data", "minutos_realizados"))
    except Exception as exc:
        erro(comp, empresa, cid, "gravado", exc)

    try:
        with leitura():
            linhas, observacoes = montar_hoje(colab, ini, fim, achados)
            obs["apuracoes"] += 1
    except Exception as exc:
        erro(comp, empresa, cid, "apuracao", exc)

    try:
        with leitura():
            # Leitura adicional do insumo que a folha tem HOJE no banco.
            # Nao remonta a grade nem chama motor.
            # app/folha/export.py:329-338
            # app/escala/services/leitor_celula.py:494-559
            g = grade_do_fechamento(SimpleNamespace(
                colaborador=colab, mes=mes, ano=ano
            ))
            vigentes = {linha["data"]: linha for linha in g["dias"]}
    except Exception as exc:
        erro(comp, empresa, cid, "ata_vigente", exc)

    for dia, turnos_dia in sorted(achados.items()):
        min_regra = min_hoje = min_vigente = None
        par_juiz = par_ata = "NA"
        n_aninhado = None
        min_gravado = gravados.get(dia)

        try:
            with leitura():
                par_juiz = par_txt(turnos_dia)
                n_aninhado = sum(len(aninhados(pares(t))) for t in turnos_dia)
                obs["aninhados"] += n_aninhado

                if dia not in observacoes or dia not in linhas:
                    raise SemObservacaoDoJuiz()

                par_ata = par_txt(observacoes[dia][1])
                min_hoje = minuto_folha(linhas[dia])

                bruto_regra, bruto_hoje, min_regra = regra_do_dia(
                    colab, dia, turnos_dia, observacoes[dia],
                    linhas[dia], carga,
                )
                if bruto_regra is not None:
                    delta_bruto = bruto_hoje - bruto_regra
                    obs["bruto_div_dias"] += int(delta_bruto != 0)
                    obs["bruto_dif_min"] += delta_bruto
                    obs["bruto_abs_min"] += abs(delta_bruto)

                min_vigente = minuto_folha(vigentes.get(dia))

        except Exception as exc:
            erro(comp, empresa, cid, "dia", exc)

        dif = None
        if min_regra is not None and min_hoje is not None:
            dif = min_hoje - min_regra
            obs["comparados"] += 1
            obs["div_dias"] += int(dif != 0)
            obs["dif_min"] += dif
            obs["abs_min"] += abs(dif)

        if min_gravado is None:
            obs["sem_gravado"] += 1

        if min_regra is not None and min_vigente is not None:
            delta = min_vigente - min_regra
            obs["vigente_comparados"] += 1
            obs["vigente_div_dias"] += int(delta != 0)
            obs["vigente_dif_min"] += delta

        if exportada is True:
            obs["exportados_dias"] += 1
            if min_regra is None or min_gravado is None:
                obs["exportados_inconclusivos"] += 1
            else:
                delta = min_gravado - min_regra
                obs["exportados_comparados"] += 1
                obs["exportados_gravado_div"] += int(delta != 0)
                obs["exportados_gravado_dif_min"] += delta
                obs["exportados_gravado_abs_min"] += abs(delta)

        print(
            "DIA", comp_txt(comp),
            "NA" if exportada is None else int(exportada),
            empresa, f"col{cid:03d}", dia.isoformat(),
            par_juiz, par_ata, numero(n_aninhado),
            numero(min_regra), numero(min_hoje),
            numero(min_gravado), numero(dif),
            flush=True,
        )
        obs["emitidos"] += 1


def medir_empresa(empresa):
    contextos = {}
    pessoas = {}

    for comp in COMPS:
        mes, ano = comp
        try:
            with leitura():
                # Mesmo universo e corte da competencia que o escritor usa.
                # app/ponto/services/fechamento.py:511-572
                # app/ponto/janelas.py:66-69
                ini, fim = janela_fechamento(mes, ano, empresa)
                colabs = list(
                    universo_da_competencia(mes, ano, empresa)
                    .select_related("empresa").order_by("pk")
                )
            ids = {c.pk for c in colabs}
            for colab in colabs:
                pessoas[colab.pk] = colab
            contas[comp]["universo"] += len(ids)
            contas[comp]["empresas_lidas"] += 1
        except Exception as exc:
            erro(comp, empresa, None, "universo", exc)
            continue

        try:
            with leitura():
                # Juiz de existencia de TXT vigente entregue.
                # app/folha/export.py:670-708
                exportada = competencia_entregue(empresa, mes, ano)
        except Exception as exc:
            erro(comp, empresa, None, "exportada", exc)
            exportada = None

        contextos[comp] = (ini, fim, ids, exportada)

    if not contextos or not pessoas:
        return

    # A carga julga o historico e depois recorta pela data_turno.
    # Usar um envelope para as seis competencias evita repetir
    # seis vezes a leitura da vida das mesmas pessoas.
    # app/ponto/turnos.py:3154-3247,3318-3387
    primeira = min(ctx[0] for ctx in contextos.values())
    ultima = max(ctx[1] for ctx in contextos.values())
    cids = sorted(pessoas)

    for offset in range(0, len(cids), LOTE):
        lote = cids[offset:offset + LOTE]
        try:
            with leitura():
                carga = pt.CargaDaJanela(
                    [pessoas[cid] for cid in lote], primeira, ultima
                )  # app/ponto/turnos.py:3318
                turnos_lote = {
                    cid: carga.turnos(cid) for cid in lote
                }  # app/ponto/turnos.py:3384
        except Exception as exc:
            for comp, (_, _, ids, _) in contextos.items():
                faltaram = len(ids.intersection(lote))
                if faltaram:
                    contas[comp]["universo_sem_varrer"] += faltaram
                    erro(comp, empresa, None, "carga_lote", exc)
            continue

        for cid in lote:
            por_dia = defaultdict(list)
            for turno in turnos_lote[cid]:
                por_dia[turno.data_turno].append(turno)

            for comp, (ini, fim, ids, exportada) in contextos.items():
                if cid not in ids:
                    continue

                obs = contas[comp]
                achados = {}
                for dia, turnos_dia in por_dia.items():
                    if not ini <= dia <= fim:
                        continue

                    for turno in turnos_dia:
                        try:
                            if peneira(turno, obs):
                                achados[dia] = turnos_dia
                        except Exception as exc:
                            erro(comp, empresa, cid, "peneira", exc)
                            obs["turnos_erro"] += 1

                obs["varridos"] += 1
                if achados:
                    obs["colabs"] += 1
                    obs["dias"] += len(achados)
                    medir_pessoa(
                        comp, empresa, exportada, pessoas[cid],
                        ini, fim, achados, carga,
                    )


def main():
    # Limite de seguranca de 19 minutos. Tempo integral da VM
    # e comportamento do temporizador sob I/O [nao verificado].
    anterior = signal.signal(signal.SIGALRM, prazo)
    signal.alarm(19 * 60)

    try:
        for empresa in EMPRESAS:
            medir_empresa(empresa)
    except PrazoSonda as exc:
        erros["prazo", type(exc).__name__] += 1
        print("ERRO", "PRAZO", type(exc).__name__, flush=True)
    except Exception as exc:
        erros["geral", type(exc).__name__] += 1
        print("ERRO", "GERAL", type(exc).__name__, flush=True)
    finally:
        signal.alarm(0)
        signal.signal(signal.SIGALRM, anterior)

        campos = (
            "empresas_lidas", "universo", "varridos",
            "universo_sem_varrer", "colabs", "dias", "emitidos",
            "pares_omitidos", "pares_conflitantes", "aninhados",
            "turnos_sem_papeis", "turnos_erro", "fp", "fn",
            "apuracoes", "comparados", "div_dias", "dif_min", "abs_min",
            "bruto_div_dias", "bruto_dif_min", "bruto_abs_min",
            "vigente_comparados", "vigente_div_dias", "vigente_dif_min",
            "sem_gravado", "exportados_dias", "exportados_comparados",
            "exportados_inconclusivos", "exportados_gravado_div",
            "exportados_gravado_dif_min", "exportados_gravado_abs_min",
            "erros",
        )
        for comp in COMPS:
            obs = contas[comp]
            print("COMP", comp_txt(comp),
                  *(f"{k}={numero(obs[k])}" for k in campos),
                  flush=True)

        for (etapa, tipo), quantidade in sorted(erros.items()):
            print("EXCECAO", etapa, tipo, quantidade, flush=True)

        completo = not erros and all(
            o["empresas_lidas"] == len(EMPRESAS)
            and o["varridos"] == o["universo"]
            and o["emitidos"] == o["dias"]
            and o["comparados"] == o["dias"]
            for o in contas.values()
        )
        print("ESTADO", "COMPLETO" if completo else "PARCIAL", flush=True)
        print("FIM", flush=True)


# O envelope executa o texto pelo shell Django.
# bin/sonda_leitura.sh:239-240
main()
```

- `par_juiz` vem da primeira passagem de x_3. `par_ata` vem do juiz após a realimentação da ata montada em memória. `app/escala/utils.py:2059-2078`
- `min_regra` e `min_hoje` recebem o mesmo tratamento de minutos exigíveis da folha. `dif` negativo significa perda de minutos. `app/ponto/services/dia_pago.py:386-421`
- `bruto_*` mede também a divergência anterior ao teto diário. `vigente_*` confronta a regra com a ata atualmente disponível à folha. `app/folha/export.py:329-338`
- `exportados_gravado_div` conta divergências encontradas no DiaPago das competências entregues. `NA` indica medida indisponível. `app/ponto/models.py:356`
- A regra conserva o julgamento inicial alimentado pela ata existente, sem repetir seu pareamento. Defeitos anteriores a essa primeira passagem ficam fora da medida. `app/ponto/turnos.py:1908-1910`
- Rubricas, valores monetários e conteúdo histórico do TXT efetivamente entregue ficam [nao verificado].
- Execução, duração integral e resultados da sonda na sombra [nao verificado].

## 23/12 08:25 · sessao 707590ba2eab · - · - · origem=Ronald (tmux)

A porta correta do campo `minutos_realizados` da folha é `grade_do_fechamento` seguida de `por_dia_da_grade`. O fechamento soma esse mapa e o entrega à lavra do DiaPago. `app/folha/export.py:329-338`, `app/ponto/services/fechamento.py:1310-1342,1482`.

```python
from types import SimpleNamespace
from folha.export import grade_do_fechamento
from ponto.services.dia_pago import por_dia_da_grade

grade = grade_do_fechamento(
    SimpleNamespace(colaborador=colab, mes=mes, ano=ano)
)
_, previstos, realizados = por_dia_da_grade(grade)
min_hoje = realizados.get(dia)
```

Para medir o cenário de novo julgamento pelo código atual, a porta pura utilizada pelo cartório é:

```python
from datetime import datetime, time, timedelta
from django.utils import timezone
from escala.utils import montar_grade_prevista_periodo
from ponto.turnos import batidas_apuraveis

lo = timezone.make_aware(datetime.combine(ini - timedelta(days=1), time.min))
hi = timezone.make_aware(datetime.combine(fim + timedelta(days=3), time.min))
bs = list(batidas_apuraveis(colab, lo, hi - timedelta(microseconds=1)))
ref = fim + timedelta(days=1)
g = montar_grade_prevista_periodo(
    colab, bs, dias=(fim - ini).days + 2, ref=ref, agora=agora
)
g["dias"] = [
    dict(d, data=ref - timedelta(days=i))
    for i, d in enumerate(g["dias"])
    if ini <= ref - timedelta(days=i) <= fim
]
_, _, realizado_reapurado = por_dia_da_grade(g)
```

Essa montagem reproduz a entrada do cartório, sem chamar a lavra. `app/ponto/services/cartorio.py:1376-1397`, `app/escala/utils.py:1949-1986,2230-2246,2278`.

O teto do previsto é aplicado por `por_dia_da_grade`. Convém reaplicar essa função à grade em memória com os minutos da regra. O campo `DiaPago.minutos_realizados` é desse mesmo mapa, enquanto `resultado.periodos[].minutos_trabalhados` responde à conta do motor. `app/ponto/services/dia_pago.py:305-310,386-421`, `app/ponto/motor_calculo_v2.py:213,324-329`.

O marcador de exportação usa `competencia_entregue(empresa_id, mes, ano)`. `app/folha/export.py:670-705`.

## 23/12 08:25 · sessao bffa26ecd784 · - · - · origem=Ronald (tmux)

- `realizado_do_dia(colab, dia, turnos=turnos_da_carga).minutos` usa o julgamento já obtido pelo censo, sem novo pareamento. `app/ponto/turnos.py:757-779`.
- Para aninhados, absorver os intervalos internos numa avaliação em memória, conforme `app/docs/PROMPTS.md:2003`. O somatório atual admite desconto duplicado. `app/ponto/turnos.py:735-742`.
- A grade monta uma ata em memória, reaplica o juiz e calcula o realizado. `app/escala/utils.py:2059-2078`, `app/escala/utils.py:2233-2246`.
- A folha lê a ata lavrada e aplica o limite diário pelo previsto. Portanto, usar `por_dia_da_grade` para obter minutos comparáveis ao DiaPago. `app/folha/export.py:329-339`, `app/ponto/services/fechamento.py:1339-1342`, `app/ponto/services/dia_pago.py:386-420`.
- O montador real pode ser chamado diretamente, uma vez por pessoa afetada, reproduzindo o envelope do cartório. `app/ponto/services/cartorio.py:1374-1396`.

Tempo de execução e resultados em produção [nao verificado].

## 23/12 08:24 · sessao f97da43f9755 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes, volta e sombra | onde: app/chamados/services/disputa_emissao.py:235

## Entrega

- Leitura única dos destinos ocupados, iniciada no primeiro candidato compatível. O conjunto é local à derivação. `app/chamados/services/disputa_emissao.py:202–241`
- Chamados carregados por PK, preservando a ordem de leitura e reutilizando as chaves na consulta de ocupação. `app/chamados/services/disputa_emissao.py:202–209`
- Ordem motivo → ocupação → dia → desempate preservada. `app/chamados/services/disputa_emissao.py:219–249`
- RED escrito antes da alteração do derivador. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69`

**LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:235, testemunha=app/chamados/juizes.py:90 e :2443, RED=app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69, quem-mais-le=app/chamados/reconciliador.py:2022 e app/chamados/services/disputa_emissao.py:442 e :444, juizes novos=0, padrao=Identity Map**

## RED de volume

O teste semeia oito chamados vivos em oito dias distintos e exige o par exato do quarto chamado, acompanhado de no máximo uma consulta de ocupação. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69–88`

A identificação do SQL usa a tabela obtida de `PerguntaDisputa._meta.db_table` e a presença dos campos `chamado_destino_id`, `motivo` e `materializada_em` no `WHERE`. A contagem independe da posição da consulta. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:61–67`

O caso de categoria incompatível exige zero consultas de ocupação. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:110–119`

## Paridade

| Caso | Selo |
|---|---|
| Ocupado por pergunta de outra disputa | `test_selo_mapa_motivos_do_dia.py:157` |
| Dois motivos pendurados e terceiro livre | `test_selo_mapa_motivos_do_dia.py:141` |
| Pergunta materializada | `test_selo_mapa_motivos_do_dia.py:167` |
| Terminal, outro colaborador e disputa_supervisao | `test_selo_mapa_motivos_do_dia.py:180` |
| Categoria incompatível | `test_selo_mapa_motivos_do_dia.py:110` |
| Dois candidatos do mesmo dia | `test_selo_desempate_destino.py:97,109` |
| Candidato único sem dia | `test_selo_mapa_motivos_do_dia.py:201` |
| Data da pergunta diferente do contexto | `test_selo_derivacao_pela_data_da_pergunta.py:80` |
| Ocupado ou incompatível com juiz de dia que levanta exceção | `test_selo_mapa_motivos_do_dia.py:213` |

O último caso também exige que uma nova derivação enxergue o destino recém-liberado e propague a exceção do juiz. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:224–230`

## Mutantes

Os patches abaixo passaram individualmente por `git apply --check` sobre a cópia. A morte de cada mutante pela execução do selo está [nao verificado].

### M1 — Voltar ao `exists()` dentro do laço

Teste que deve matar: `test_MORDE_oito_chamados_uma_consulta_de_ocupacao`, `test_selo_mapa_motivos_do_dia.py:69`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -200,12 +200,9 @@
         or ctx.get('data')
     cands = []
-    vivos = {
-        ch.pk: ch for ch in ChamadoColaborador.objects.filter(
-            colaborador=disputa.colaborador,
-            status_local__in=VIVOS,
-        ).exclude(categoria='disputa_supervisao')
-    }
-    ocupados = None
-    for ch in vivos.values():
+    vivos = ChamadoColaborador.objects.filter(
+        colaborador=disputa.colaborador,
+        status_local__in=VIVOS,
+    ).exclude(categoria='disputa_supervisao')
+    for ch in vivos:
         cat = (ch.categoria or '').lower().strip()
         sub = (ch.subcategoria or '').lower().strip()
@@ -231,12 +228,7 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
-        # So na primeira passagem que casa com o motivo, usando os IDs ja
-        # carregados. A ocupacao e local a esta derivacao.
-        if ocupados is None:
-            ocupados = set(PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
-            ).order_by().values_list('chamado_destino_id', flat=True))
-        if ch.pk in ocupados:
+        if PerguntaDisputa.objects.filter(
+                chamado_destino=ch, motivo=motivo,
+                materializada_em__isnull=True).exists():
             continue
         # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
```

### M2 — Retirar o filtro de motivo

Teste que deve matar: `test_MORDE_pendente_de_OUTRO_motivo_nao_tranca_a_porta`, `test_selo_mapa_motivos_do_dia.py:141`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -235,5 +235,5 @@
         if ocupados is None:
             ocupados = set(PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
+                chamado_destino_id__in=vivos.keys(),
                 materializada_em__isnull=True,
             ).order_by().values_list('chamado_destino_id', flat=True))
```

### M3 — Retirar o filtro de carimbo nulo

Teste que deve matar: `test_MORDE_pendente_MATERIALIZADA_do_mesmo_motivo_nao_barra`, `test_selo_mapa_motivos_do_dia.py:167`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -236,5 +236,4 @@
             ocupados = set(PerguntaDisputa.objects.filter(
                 chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
             ).order_by().values_list('chamado_destino_id', flat=True))
         if ch.pk in ocupados:
```

### M4 — Filtrar também pela disputa

Teste que deve matar: `test_MORDE_pendente_do_MESMO_motivo_SEGUE_barrando`, `test_selo_mapa_motivos_do_dia.py:157`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -236,5 +236,5 @@
             ocupados = set(PerguntaDisputa.objects.filter(
                 chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
+                materializada_em__isnull=True, disputa=disputa,
             ).order_by().values_list('chamado_destino_id', flat=True))
         if ch.pk in ocupados:
```

### M5 — Ler a ocupação antes do motivo

Teste que deve matar: `test_MORDE_batida_espuria_NAO_responde_por_orfao_14h`, `test_selo_mapa_motivos_do_dia.py:110`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -206,5 +206,8 @@
         ).exclude(categoria='disputa_supervisao')
     }
-    ocupados = None
+    ocupados = set(PerguntaDisputa.objects.filter(
+        chamado_destino_id__in=vivos.keys(), motivo=motivo,
+        materializada_em__isnull=True,
+    ).order_by().values_list('chamado_destino_id', flat=True))
     for ch in vivos.values():
         cat = (ch.categoria or '').lower().strip()
@@ -231,11 +234,4 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
-        # So na primeira passagem que casa com o motivo, usando os IDs ja
-        # carregados. A ocupacao e local a esta derivacao.
-        if ocupados is None:
-            ocupados = set(PerguntaDisputa.objects.filter(
-                chamado_destino_id__in=vivos.keys(), motivo=motivo,
-                materializada_em__isnull=True,
-            ).order_by().values_list('chamado_destino_id', flat=True))
         if ch.pk in ocupados:
             continue
```

### M6 — Perguntar o dia antes da ocupação

Teste que deve matar: `test_MORDE_dia_so_depois_do_motivo_e_da_ocupacao`, `test_selo_mapa_motivos_do_dia.py:213`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -231,4 +231,7 @@
         # desta funcao, e trocar por `pergunta_viva` custaria o juiz inteiro
         # por candidato num caminho que roda por emissao.
+        # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
+        _dia_ch = dia_do_fato(ch)
+        dt_ch = _dia_ch.isoformat() if _dia_ch else None
         # So na primeira passagem que casa com o motivo, usando os IDs ja
         # carregados. A ocupacao e local a esta derivacao.
@@ -240,7 +243,4 @@
         if ch.pk in ocupados:
             continue
-        # C5-FABRICA (16/09): o dia do chamado e o do juiz (chamados/juizes.py::dia_do_fato), nao o data_turno cru
-        _dia_ch = dia_do_fato(ch)
-        dt_ch = _dia_ch.isoformat() if _dia_ch else None
         if data_ctx and dt_ch and str(dt_ch) != str(data_ctx):
             continue
```

### M7 — Escolher o primeiro candidato

Teste que deve matar: `test_MORDE_sem_turno_aberto_segue_None`, `test_selo_desempate_destino.py:109`. [nao verificado]

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -247,5 +247,5 @@
         cands.append((ch, dt_ch))
     if len(cands) > 1:
-        cands = _desempatar_pelo_turno(disputa.colaborador, data_ctx, motivo, cands)
+        cands = cands[:1]
     if len(cands) != 1:
         if len(cands) > 1:
```

## Mutantes complementares de paridade

### P1 — Admitir chamado terminal

Deve morrer em `test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -203,5 +203,4 @@
         ch.pk: ch for ch in ChamadoColaborador.objects.filter(
             colaborador=disputa.colaborador,
-            status_local__in=VIVOS,
         ).exclude(categoria='disputa_supervisao')
     }
```

### P2 — Admitir chamado de outro colaborador

Deve morrer em `test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -202,5 +202,4 @@
     vivos = {
         ch.pk: ch for ch in ChamadoColaborador.objects.filter(
-            colaborador=disputa.colaborador,
             status_local__in=VIVOS,
         ).exclude(categoria='disputa_supervisao')
```

### P3 — Admitir disputa_supervisao

Deve morrer em `test_selo_mapa_motivos_do_dia.py:180`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -204,5 +204,5 @@
             colaborador=disputa.colaborador,
             status_local__in=VIVOS,
-        ).exclude(categoria='disputa_supervisao')
+        )
     }
     ocupados = None
```

### P4 — Exigir dia do chamado

Deve morrer em `test_selo_mapa_motivos_do_dia.py:201`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -243,5 +243,5 @@
         _dia_ch = dia_do_fato(ch)
         dt_ch = _dia_ch.isoformat() if _dia_ch else None
-        if data_ctx and dt_ch and str(dt_ch) != str(data_ctx):
+        if not dt_ch or (data_ctx and str(dt_ch) != str(data_ctx)):
             continue
         cands.append((ch, dt_ch))
```

### P5 — Admitir motivo incompatível

Deve morrer em `test_selo_mapa_motivos_do_dia.py:110`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -217,6 +217,4 @@
         # (o `par_relampago` denuncia batidas coladas, nao dia sem fechar).
         from chamados.juizes import motivos_atendidos as _motivos_atendidos
-        if motivo not in _motivos_atendidos(cat, sub):
-            continue
         # BUG-UMA-PERGUNTA-POR-CHAMADO (06/09, corte Ronald ITEM 6d). A guarda
         # existia para nao pendurar duas perguntas no mesmo chamado -- mas o
```

## Estado da volta

- Sintaxe Python, `git diff --check` e aplicabilidade individual dos 12 patches conferidas. `app/chamados/services/disputa_emissao.py:170`, `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:69`.
- RED executado na base, verde dos selos, morte dos mutantes, Ruff, volta intermediária e aprovação do verificador [nao verificado]. [nao verificado]
- Economia prevista de pelo menos 7.041 consultas nas 68 batidas, conforme x_1, seção 4. Economia efetiva e identidade dos resultados na sombra [nao verificado].
- Equivalência sob escritas concorrentes e falhas SQL intercaladas [nao verificado].

A construção está entregue nos dois arquivos autorizados. A certificação permanece com o Code e o opus verificador, conforme `bin/codex_pergunta.sh:965`.

## 23/12 08:24 · sessao 2542e294c960 · - · - · origem=Ronald (tmux)

- `DiaPago.objects.filter(mes=mes, ano=ano, colaborador_id__in=ids, tipo=DiaPago.TIPO_DIA, versao='motor').values_list('colaborador_id', 'data', 'minutos_realizados')`. Campo em minutos, unicidade por colaborador, competência, dia e versão. Ausência de linha deve sair como `NA`. `app/ponto/models.py:316-329,356,391-392`.
- `competencia_entregue(empresa_id, mes, ano)` responde se existe TXT vigente entregue para a empresa. `app/folha/export.py:670-706`.
- `por_dia_da_grade(grade)[2]` devolve o realizado diário que o fechamento lavra, com limite pelo previsto e efeito da ausência. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/fechamento.py:1339-1342`.
- `grade_da_celula(colab, ini, fim, *, celulas=None, escalas=None)` é a porta usada pela folha, lendo o realizado da ata existente. `app/escala/services/leitor_celula.py:494-559`, `app/folha/export.py:329-338`.
- Divergência do DiaPago atual em competência exportada não comprova divergência histórica do TXT. Existe porta de retrato posterior à exportação. `app/ponto/services/dia_pago.py:478-510`.

## 23/12 08:21 · sessao 03477b599758 · PAR-NAO-ADJACENTE · leitura · origem=Code

RESUMO: achado | decisao: medida | proximo: medir minutos e rubricas por competencia | onde: app/escala/utils.py:480

**1. JÁ FAZ?** Parcialmente. A exigência `_iz == _i + 1` continua. A ata ainda realimenta o juiz por `periodos_do_dia(com_intervalo=False)`, antes da valoração do intervalo. `app/escala/utils.py:480`, `app/ponto/turnos.py:1645`, `app/ponto/juiz_batida.py:371`.

Os pousos C, E, G, O121 e INTERVALO não eliminaram o defeito. D encerrou com lista ao DP. O circuito permanece funcionalmente igual ao dossiê nesse ponto. Diff textual entre os hashes [nao verificado]. `app/docs/BACKLOG.md:1943`, `:2955`, `:1414`.

**2. QUANTO AFETA?** Outubro 3 pessoas/4 dias, novembro 3/3, dezembro 0/0. A sonda mediu papéis omitidos. Minutos e rubricas dessas competências [nao verificado]. `x_2/d2.out:12,18,24`.

Existe prova histórica de efeito em minutos: 211, 03/09, regra 660 contra código 599, diferença de 61 minutos. Competência exportada, gravado correto de 660. Valor incorreto efetivamente exportado [nao verificado]. `app/docs/BACKLOG.md:936`, `app/docs/RELATO-ARQUIVO.md:47282`.

**3. CABE EM SAÍDA EXISTENTE?** Sim, lista ao DP e caso na bateria v3. A lei do par aninhado já responde o caso. Solução pela porta do admin [nao verificado]. `CLAUDE.md:270`, `app/docs/BACKLOG.md:1779`, `app/docs/PROMPTS.md:2003`.

**4. DEPENDE DE JUIZ EM OBRA?** O121 segue viva na fatia 2/3. A causa A da DIA espera medida e `!`. Sobreposição efetiva com o mesmo juiz ou sua entrada na cópia O121 [nao verificado]. Se confirmada, cabe fatia da dona. `app/docs/RELATO.md:1489`, `app/docs/BACKLOG.md:1943`, `CLAUDE.md:273`.

**5. DECIDIDO PELA LETRA — medida antes de abrir.** A peneira de 19/12 classificou como obra pelos 13 de agosto. Falta medir o efeito financeiro e o alcance acionável hoje. Nenhuma volta autorizada nesta entrada. `app/docs/BACKLOG.md:1378`, `CLAUDE.md:263-282`.

**Sonda, somente leitura:**

- Universo inteiro das competências 08–12/2026, por `universo_da_competencia` e `janela_fechamento`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`.
- Repetir a estratificação pelos pares de `turnos_do_colab`, `intervalos_do_turno`, `pausas_abaixo_do_piso` e `_papeis_do_turno`, com a mesma carga da grade. `app/ponto/turnos.py:1864,485,532`, `app/escala/utils.py:450`.
- Conferir o realizado antes e depois da leitura da ata em memória, pelas funções reais `realizado_do_dia` e `apurar_por_fatia`. Confrontar com o gravado e o TXT vigente, preservando as exportadas. `app/escala/utils.py:2078`, `app/ponto/turnos.py:757`, `app/ponto/services/fechamento.py:167,654`, `app/docs/LEIS.md:127`.
- Colunas propostas — `competencia`, `colaborador_id`, `dia_turno`, `exportada`, `par_juiz`, `par_ata`, `aninhado`, `minutos_regra`, `minutos_codigo`, `minutos_gravados`, `delta_rubricas`, `erro_exportado`, `fn`, `fp`. `CLAUDE.md:263-269`.

Confirmados menos de dez afetados por competência acionável e ausência de dinheiro errado exportado, lista ao DP e encerramento. `CLAUDE.md:268-282`.

## 23/12 08:19 · sessao d6f430d0ad49 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado | decisao: lista | proximo: lista ao DP e encerra | onde: CLAUDE.md:270-273

**1. TRAVA.** A entrada única ainda não pousou. `turnos_de_batidas` e `turnos_do_colab` continuam alimentando diferentemente o pareador. O acusador independe da correção da causa A, mas a equivalência entre os pares da sonda e os recebidos pelo motor segue [nao verificado]. (`app/ponto/turnos.py:1526-1544`, `:1963`, `app/docs/CORTES.md:1216`)

**2. AVAL.** O `!` da ATA continua válido para o acusador, condicionado a 10/10 explicados e dinheiro igual no DIFF. O V3 preserva esse aval específico. (`app/docs/CORTES.md:579`, `:1228`)

O contrato permanece tecnicamente aplicável, com âncoras atualizadas:

- Turnos do juiz: `app/ponto/motor_calculo_v2.py:2791`.
- Predicado das duas pontas: `app/ponto/motor_calculo_v2.py:2321-2337`.
- Publicação: `app/ponto/motor_calculo_v2.py:3148`.
- Transporte e apresentação: `app/ponto/services/cxr_na_lista.py:30-31`, `app/escala/services/cadastro_realidade.py:447-466`.

**3. ENTRADA-DE-OBRA.** A medida de hoje dá:

| Competência aberta | Pessoas | Dias |
|---|---:|---:|
| 10/2026 | 5 | 5 |
| 11/2026 | 7 | 14 |
| 12/2026 | 5 | 20 |
| 01/2027 | 2 | 2 |

41 dias abertos, envolvendo entre 15 e 19 pessoas distintas. Número exato de pessoas distintas nas abertas [nao verificado]. Total geral: 19 pessoas, 56 dias ausentes de 94. (`x_4_medida_de_hoje.txt:72-83`)

A sonda demonstra ausência do aviso. Dinheiro ou minutos errados [nao verificado]. O limite de dez pessoas foi superado, mas a pergunta (3) permite resolver pela lista existente. **Lista ao DP e fecha**, pela MENOS-E-MAIS. (`app/docs/PROMPTS.md:4160`, `CLAUDE.md:259-273`, `:179-183`)

**4. LISTA.** ID numérico do colaborador, empresa, competência, dia do turno, pausa real, pausa cadastrada, delta de ida, delta de volta. Destino: DP da empresa, com encaminhamento ao administrador responsável pelo cadastro. (`app/ponto/services/cxr_na_lista.py:84-101`, `app/docs/LEIS.md:124`)

Relação individual completa dos 56 dias [nao verificado].

## 23/12 08:19 · sessao c8117327a1b0 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar Ruff e teste | onde: app/core/tests/test_selo_performance.py:555

LEI-AKITA: n/a (instrumento)

- Alterada somente a assinatura para `def abertura(params=params):`.
- Asserções e tetos preservados (linhas 549–579).
- Sintaxe e `git diff --check` verdes.
- Mutante: restaurar `def abertura():` reintroduz B023 (linha 555). [nao verificado]
- Ruff indisponível na cópia. Teste pendente por depender de banco (`app/config/settings/ci.py:8`). [nao verificado]

## 23/12 08:15 · sessao 15e693f4af2f · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e medir T1 na sombra | onde: app/colaboradores/services/calendario.py:211

## O121-GERAR-TXT-F2 — T1

Construção entregue na cópia. A carga da abertura chega ao simulador, com histórico integral, células, vínculos e overlays compartilhados. Cada candidato conserva seus dois pareamentos e suas próprias atas. `app/ponto/services/veredito_celula.py:388`, `app/ponto/turnos.py:3451`, `app/escala/utils.py:2093`.

Acrescentei `app/ponto/precedencia.py:333` aos arquivos inicialmente previstos para permitir que a precedência e a grade consumam o mesmo mapa integral de folgas lançadas.

**Relatório completo, incluindo os seis patches independentes:** [r.md](/tmp/tmp.8yLX7YQUYg/r.md).

## Consultas por fonte

Contagem estrutural do percurso T1. Medição efetiva depois da cura [nao verificado].

| Fonte | Antes/grade | Depois/abertura | Onde |
|---|---:|---:|---|
| Vínculos próprios | 1 | 1 | `app/ponto/turnos.py:3355` |
| Células, histórico e reserva | 1 | 1 compartilhada | `app/ponto/turnos.py:3345` |
| Marcos DNA | 1 | 0 adicional | `app/escala/utils.py:1575` |
| Pausas DNA | 1 | 0 adicional | `app/escala/utils.py:1576` |
| Foto mensal | 1 | 1 | `app/ponto/turnos.py:3419` |
| Células históricas, primeiro par | 1 | 0 adicional | `app/ponto/turnos.py:3218` |
| Vínculos históricos, primeiro par | 1–2 | 1–2 compartilhadas | `app/ponto/turnos.py:3400` |
| Folgas lançadas | 1 | 1 | `app/ponto/turnos.py:3426` |
| Ausência de folha | 1 | 1 | `app/ponto/turnos.py:3432` |
| Catálogo | 0–1 | 0–1 | `app/ponto/turnos.py:3437` |
| Justificativas | 1 | 1 | `app/ponto/turnos.py:3443` |
| Células históricas, segundo par | 1 | 0 adicional | `app/escala/utils.py:2093` |
| Vínculos históricos, segundo par | 1–2 | 0 adicional | `app/ponto/turnos.py:3451` |

O percurso mapeado passa de 12–15 consultas por grade para 7–9 consultas compartilhadas por abertura, quando todas essas fontes são necessárias. Atendimento efetivo ao teto de 3 segundos [nao verificado].

## col278

A sonda informa 969 consultas, 9.575 ms e um dia pendente. `x_3_frota_2312.txt:4`.

Se esse dia corresponde a uma chamada de Trabalhou, existem até dois ramos de candidato e cinco montagens de grade. A parcela bruta removível pelo T1 nesse percurso é de até 75 consultas. `app/ponto/services/veredito_celula.py:412-490`.

As quantidades efetivas de candidatos, grades e consultas removidas de col278 permanecem [nao verificado].

Há custo potencial fora do T1 na testemunha das perguntas, na composição de fechos e na derivação dos pares. A atribuição específica das consultas de col278 a esses caminhos está [nao verificado].

- `app/colaboradores/services/calendario.py:107-141`
- `app/chamados/services/materializacao.py:893-1100`
- `app/chamados/services/validacao.py:214-229`

## RED e mutantes

| Caso | Prova | Mutante |
|---|---|---|
| 1, 5 e 31 dias, igualdade das duas telas | `app/core/tests/test_selo_performance.py:495` | M1, M4 |
| Histórico integral, retratada e marca posterior | `app/ponto/tests/test_veredito_view.py:485` | M1, M2, M3, M4 |
| Dia perfeito e flip com eco | `app/ponto/tests/test_resolver_f1a.py:880`, `:909` | M4 |
| Noturno na virada e veto da competência seguinte | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748` | M1, M4 |
| Foto mensal, ausência parcial e justificativa | `app/ponto/tests/test_veredito_view.py:556` | M5, M6 |
| Duas pausas | `app/ponto/tests/test_veredito_view.py:604` | M4 |
| Reserva intermitente | `app/ponto/tests/test_veredito_view.py:644` | M4 |

Os patches estão também disponíveis individualmente:

- [M1.patch](/tmp/tmp.8yLX7YQUYg/M1.patch) — retira a propagação da carga.
- [M2.patch](/tmp/tmp.8yLX7YQUYg/M2.patch) — usa o histórico cortado por agora.
- [M3.patch](/tmp/tmp.8yLX7YQUYg/M3.patch) — introduz o lote cru no histórico.
- [M4.patch](/tmp/tmp.8yLX7YQUYg/M4.patch) — reutiliza os turnos de um candidato nos demais.
- [M5.patch](/tmp/tmp.8yLX7YQUYg/M5.patch) — trunca a foto mensal à janela.
- [M6.patch](/tmp/tmp.8yLX7YQUYg/M6.patch) — troca cobertura de folha por cobrança.

Os seis passaram em `git apply --check`. A morte de cada mutante na execução dos selos permanece [nao verificado].

## LEI-AKITA

LEI-AKITA: origem=`app/colaboradores/services/calendario.py:201`, testemunha=`app/ponto/services/veredito_celula.py:388`, RED=`app/core/tests/test_selo_performance.py:495`, quem-mais-le=calendário, gaveta, cartório, espelho, flip automático, fio, explicador e validação, juizes novos=0, padrao=Identity Map (`app/docs/GLOSSARIO.md:31`).

## Execução

- 83 testes sem banco passaram, incluindo os casos de flip e dia perfeito. `app/ponto/tests/test_resolver_f1a.py:880-955`
- AST dos dez arquivos modificados e `git diff --check` passaram.
- Seis testes de formulário ficaram bloqueados pela indisponibilidade de `django.template`. `app/ponto/tests/test_resolver_f1a_grade.py:24`
- Teto anterior de 20 consultas por dia preservado. `app/core/tests/test_selo_performance.py:288`
- RED em banco, suite integral, paridade com a base e desempenho da frota [nao verificado]. [nao verificado]

**Próximo passo da obra:** certificação do Code e medida de T1 isoladamente, conforme o apetite informado.

## 23/12 08:12 · sessao 5e0834978234 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | decisao: bloqueia | proximo: encerrar a fatia sem pouso | onde: app/ponto/services/fechamento.py:281-335

**1. Mesmo defeito de origem.** A1 e x_2 compartilham a admissão do mesmo par em duas fatias sobrepostas quando `_julgados` está vazio. A diferença está no efeito: A1 identifica crédito duplicado na folha; x_2 deduz duas pendências de 240 minutos na HE. A execução do contraexemplo permanece [nao verificado]. (`app/docs/CORTES.md:801`, `app/ponto/services/fechamento.py:281-335`, `app/ponto/services/espelho.py:771-773`).

**2. Alcance do corte.**

- **A favor da fila:** a volta aproxima a janela da lavra daquela utilizada pela folha. A causa é preexistente e tem destino expresso na O69. A nova sonda encontrou 98 dias sobrepostos, todos com célula, e zero casos. (`app/ponto/services/fechamento.py:1007-1009`, `app/ponto/services/espelho.py:1315-1323`, `app/docs/BACKLOG.md:1568`, `x_4_sonda_frota.txt:3-14`).
- **A favor do bloqueio:** o recorte passa a expor à Gestão de HE uma duplicação que a janela anterior excluía. É alinhamento da janela de apuração, com regressão deduzida na publicação. (`app/ponto/services/fechamento.py:281-335`, `app/ponto/services/espelho.py:1315-1323`, `CLAUDE.md:166-171`).

**3. Consequência persistente.**

- CXR elimina itens idênticos e contabiliza a repetição. (`app/ponto/services/cxr_na_lista.py:105-111`).
- HE soma as pontas. O admin pode gravar os 480 minutos como `minutos_na_decisao`, com trilha e recálculo. A recusa automática exige célula julgada, mas a revogação de recusa existente também consome o total apurado. (`app/ponto/services/he_pendente_lavrado.py:60-74,165-173`, `app/ponto/services/ponta_pequena.py:55-60`, `app/ponto/portas/he.py:66-85,228-250,542-550`).
- O retrato pode ser atualizado e a decisão pode ser trocada com trilha. A próxima lavra, por si só, não desfaz a decisão. Dinheiro efetivamente errado ou alteração de exportada [nao verificado]. (`app/ponto/services/he_pendente_lavrado.py:288-311`, `app/ponto/portas/he.py:72-95`).

**4. Decisão: mantenho x_1.** O corte preserva A1 como fatia latente da O69. A exposição nova de um número duplicado a uma porta de decisão continua sujeita ao PRINCIPIO, inclusive à cláusula «Dúvida bloqueia». Encerrar esta fatia sem pouso é compatível com manter A1 na fila, sem construtor. (`app/docs/CORTES.md:797,801`, `CLAUDE.md:166-171`).

## 23/12 08:08 · sessao 0bf9995d6fbe · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | decisao: bloqueia | proximo: encerrar a fatia sem pouso | onde: app/ponto/services/fechamento.py:286-335

1. **Produtor.** Nas portas rotineiras examinadas, nenhum produtor foi identificado. A manutenção sob ordem permite criar o vínculo inativo e pular a regeneração. No uso padrão, regenera os dias, salvo competência protegida. O cron não recupera dias passados de vínculos inativos. (`app/colaboradores/services/vinculo.py:244-287,1065-1072`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:223-245`, `app/config/crons.py:1521`, `app/ponto/portas/celula.py:354-366,1511-1524`).

2. **Folha: DEPOIS.** O recorte aproxima a lavra do fechamento, expondo uma ambiguidade preexistente, expressamente registrada em fila. A igualdade financeira efetiva permanece [nao verificado]. (`app/ponto/services/fechamento.py:281-335,875-885,1007-1009`).

3. **Bloqueia pela cláusula “Dúvida bloqueia”.** Existe uma porta de manutenção capaz de produzir o estado. A exceção que permite enfileirar reprodução exclusivamente em memória exige ausência demonstrada de produtor. Dinheiro errado, alteração de exportada e corrupção efetiva [nao verificado]. (`CLAUDE.md:166-171`).

4. **Teto esgotado.** Encerrar a fatia sem pouso. Redução que preserve D-1 e D-2 e elimine o achado [nao verificado]. (`x_5_contrato.md:3,14-15`, `CLAUDE.md:277-283`). [nao verificado]

5. **Impacto atual.** 98 dias sobrepostos, zero pessoas no contraexemplo e zero minutos atribuíveis aos casos encontrados. A sonda não apura minutos trabalhados, dinheiro, exportadas nem validade da geradora. (`x_3_sonda_frota.txt:3-14`, `x_4_codigo_da_sonda.txt:8-29`, anexos).

_6746 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
