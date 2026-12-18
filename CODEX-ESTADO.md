# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 08:38** · publicado em **18/12/2026 08:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 08:38 · sessao bc2275ba4f7a · - · - · origem=Ronald (tmux)

**Origem comprovada.** Há dois caminhos de alimentação do pareador. A chave da pausa usa o mapa produzido antes da montagem dos períodos, enquanto os períodos efetivamente pagos podem incorporar respostas posteriores da ata. `app/ponto/motor_calculo_v2.py:944-970,505-559,586-740,2717-2727,2783-2944`.

- O fechamento carrega batidas apuráveis, excluindo retratadas, recorta pela vigência e passa o lote à fatia. `app/ponto/services/fechamento.py:833-844,252-254,294-394,397-418`.
- `_turnos_do_juiz` usa `turnos_de_batidas`, que marca ecos e pareia sem o papel da ata. `_dia_do_turno` publica somente batidas gravadas com tipo E pertencentes a turnos com entrada e dia. A chave é o timestamp cru localizado. `app/ponto/turnos.py:1526-1544`, `app/ponto/motor_calculo_v2.py:944-970`.
- `turnos_via_autoridade` fornece papel da ata, parâmetros do motor e DNA pela extensão das batidas. `_periodos_pelo_marco` ainda pode substituir os pares pela resposta de `periodos_do_dia`, recuperando as marcas reais. `app/ponto/motor_calculo_v2.py:505-559,641-740`.
- Assim, uma S gravada reconhecida como entrada pela ata fica fora do mapa. Uma E consumida pelo juiz como intervalo ou eco quando nenhum turno está aberto também pode ficar fora. A simples divergência quanto ao fechamento do turno é insuficiente, pois o mapa inclui as E de turnos abertos. `app/ponto/motor_calculo_v2.py:961-970`, `app/ponto/turnos.py:1369-1408`.
- A rejeição também pode ocorrer com a chave presente, quando o par herda data de origem civil. A virada pode estabelecer origem julgada, mas a pausa ainda exige chave própria. `app/ponto/motor_calculo_v2.py:2783-2830`.
- Retratadas ficam fora da carga. Inclusão ou edição somente constituem causas indiretas quando mudam alguma condição acima. O instante arredondado da ata serve para buscar a marca real e as duas pontas precisam ser encontradas. `app/ponto/turnos.py:2993-3024`, `app/ponto/motor_calculo_v2.py:649-695`.

**Lavra.** O período recebe `data_jornada` do laço, que admite atribuição civil, herança e virada. Essa data é publicada em `resultado.dia_da_jornada[id(periodo)]`, composta entre fatias e passada à lavra. `app/ponto/motor_calculo_v2.py:2795-2830,2959,3188`, `app/ponto/services/fechamento.py:124,435,1435-1451`. A lavra consulta o mapa e escreve `data=d`. `app/ponto/services/dia_pago.py:109-131,198,250,262,276,377`. A existência da data não comprova procedência julgada. Os testes c1 e c62 protegem justamente essa diferença. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

**Cura proposta.** Publicar a resposta julgada do par no mapa existente na mesma operação que aceita a resposta da ata. Alimentar a porta do juiz pelo papel já disponível em `atas_no_ato`, sem consulta adicional, e publicar a entrada reconhecida mesmo se seu tipo gravado for S. Tratar a prova da virada e a entrada posicional R3 no ramo produtor, caso a sonda confirme essas causas. `app/ponto/motor_calculo_v2.py:666-740,944-970,2811-2828,2919-2941`, `app/ponto/turnos.py:1583-1591`, `app/ponto/services/fechamento.py:397-413`. A causa concreta de cada alvo permanece [nao verificado].

Os leitores potencialmente afetados incluem filtro de substituição da ata, janela de HE L-097, L-084 diária, acusação Cadastro x Realidade, feriado, folga, competência, DSR, pontualidade, HE diária e lavra. `app/ponto/motor_calculo_v2.py:734-739,1013-1028,1693-1785,2181,2367,2795-2874,3049,3109,3164-3189,3249,3385,3610,3676`.

**Limitação da sonda anterior.** O x4 agrupa todas as chamadas sem dia por competência e colaborador. Consequentemente, o mesmo par aparece repetidamente sob diferentes datas-alvo, como pk922. A sonda seguinte precisa associar cada chamada sem dia à `data_jornada` efetivamente atribuída em `pares_atribuidos` ou `trechos_abertos_por_dia`, registrar `entradas_com_dia_civil` e comparar os turnos produzidos pelos dois caminhos. `app/ponto/motor_calculo_v2.py:2829-2830,2884-2885,2940-2944`. A correspondência individual dos 22 alvos permanece [nao verificado].

## 18/12 08:38 · sessao e76d341399d1 · - · - · origem=Ronald (tmux)

## Cura na origem

A cópia contém as decisões c1 e c62, expressamente testadas em `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

O mapa nasce de turnos pareados sem a alimentação dos papéis da ata, enquanto o motor monta seus períodos por meio da autoridade alimentada com esses papéis. O adaptador recebe `Turno.data_turno`, mas entrega apenas os instantes dos pares. A substituição pelo juiz da ata também entrega o par sem publicar seu dia no mapa. `app/ponto/motor_calculo_v2.py:505-561,734-745,944-971`, `app/ponto/adaptador_motor.py:36-75`.

A cura deve publicar no mapa existente a procedência da entrada efetivamente julgada:

- Para os pares emitidos pelo adaptador, transportar o `data_turno` já declarado pela autoridade. `app/ponto/adaptador_motor.py:36-75`.
- Para os pares substituídos pelo juiz da ata, publicar a entrada real e o dia da célula conjuntamente à substituição. `app/ponto/motor_calculo_v2.py:642-697,734-745`.
- Preservar as entradas internas julgadas, utilizadas inclusive na cauda R3, e a guarda contra procedência civil de c62. `app/ponto/motor_calculo_v2.py:965-971,2783-2787,2924-2941`.

Arquivos candidatos são `motor_calculo_v2.py`, `adaptador_motor.py` e `tests/test_intervalo_pre_assinalado.py`. A necessidade de tocar o adaptador depende da causa observada pela sonda [nao verificado].

A correção repercute potencialmente no filtro pelo marco, janela de HE, L-084 individual e do dia, feriado, atribuição à competência, classificação da folga, DSR e diagnóstico cadastro × realidade. `app/ponto/motor_calculo_v2.py:734-737,1013-1028,1693-1760,2367,2795-2830,2879-2961,3040-3054,3249,3610`.

## Contrato c63

1. **Procedência julgada da entrada.** RED pelo caminho real de montagem dos períodos, com a ata atribuindo papel E a uma batida gravada S. A data julgada deve chegar à pausa, descontando os 60 minutos integralmente alcançados, com zero HE atribuível à própria pausa. Conferir o mesmo dia no motor e DiaPago. `app/ponto/motor_calculo_v2.py:505-561,642-697,944-971`, `app/docs/LEIS.md:79-82`, `app/ponto/tests/test_intervalo_pre_assinalado.py:648-705`.

2. **Ausência genuína de dia julgado.** Preservar c1 e c62, incluindo a herança de data civil que não autoriza cadastro. Os respectivos testes já são as guardas. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

3. **Turno curto sem oportunidade de pausa.** RED com pausa fixa 12–13, flag True, turno de 34, 180 ou 240 minutos terminado antes das 12, resultado devido/desconto/indenização zero. Repetir com flag False e início após a pausa. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.

4. **Pausa realmente batida.** Preservar os déficits 60/20→40 e 30/20→10 em ambas as flags e a distribuição 0/0/30 após o último vão. `app/docs/LEIS.md:80,154`, `app/ponto/tests/test_intervalo_pre_assinalado.py:427-444,480-500`.

5. **Pausa parcialmente alcançada.** A proporcionalidade permanece dependente de decisão de alcance. O teste atual impõe desconto de 30 para janela de 75 com cruzamento de 30, em `app/ponto/tests/test_intervalo_pre_assinalado.py:599-616`. A L-032 e o corte de turno curto estabelecem as duas restrições, sem resolver expressamente essa geometria. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:708`.

Não há mudança numérica determinada nos testes c1/c62. A integralidade de pausa False inclusive em jornada curta está testada em `app/ponto/tests/test_intervalo_pre_assinalado.py:267-281`. Acrescentar REDs de procedência e turno curto com janela fixa. O caso parcial de `:599-616` continua sujeito à lacuna, sem substituir seu gabarito por um desconto integral sem decisão. Nenhum teste executado [nao verificado].

## 18/12 08:38 · sessao 3aa0899951ee · - · - · origem=Ronald (tmux)

## 5. Flag True e turno curto

O gabarito é **indenização zero** para dia interrompido em até 240 minutos, sem pausa batida e sem oportunidade de gozar a pausa cadastrada. O piso é zero, inclusive aos 240 minutos, e a flag indeniza somente o suprimido. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

| Classe A/True | Dias | Gabarito sob essas condições |
|---|---:|---|
| Entrou depois | 1 | I = 0 |
| Entrou no meio | 1 | I = 0, se somente alcançou fração sem oportunidade de gozo da pausa devida |
| Saiu antes | 3 | I = 0 |
| Sem par fechado | 1 | I = 0 |

Fonte das quantidades: anexo x_2. A ausência de pausa batida, o bruto efetivo e a indenização individual dos seis dias estão [nao verificado]. O histograma `desc` informa desconto, não indenização.

A ausência de casos com a janela inteira dentro das quatro horas é informada pelo usuário. As classes exibidas somam 232 dias, ante `vistos=259`, portanto o anexo isolado não demonstra exaustividade.

A c62 protege apenas a duração sem horário no predicado `dia_curto_sem_batida`, calcula o devido para janela fixa e pode indenizar 60 minutos pelo cadastro mesmo em turno curto. `app/ponto/motor_calculo_v2.py:2033-2059,2139-2140,2165-2176`.

## 6. Pausa parcialmente alcançada

**LACUNA quanto ao quantum do desconto sem batida. DECIDIDO PELA LEI L-031 e L-032 quanto à vedação de produzir HE pela própria pausa.** Cada candidata:

- L-032 e O49 exigem deduzir a pausa cadastrada. O corte posterior ressalva a impossibilidade de gozo, sem definir o efeito quantitativo da oportunidade parcial. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:1507`, `app/docs/CORTES.md:708`.
- V2 e L031-E-PARADAS reafirmam desconto cadastrado, flag False sem HE e indenização. A geometria parcial não é especificada. `app/docs/PROMPTS.md:2901,3419`, `app/docs/BACKLOG.md:2903`.
- L-031 complemento responde à **pausa batida a menor**, cujo déficit independe da flag. `app/docs/LEIS.md:80`.
- L-031 SDF responde à remuneração fixa específica da escala. `app/docs/LEIS.md:81`.
- ORACULO-E6-R1-NOTURNO-L032-0712-1040 posiciona a pausa não batida no horário cadastrado, sem definir desconto diante de interseção parcial. `app/docs/PROMPTS.md:3629`.
- L-020 fixa a origem cadastral, L-093 limita pontualidade, L-097 disciplina HE das pontas e L-131 atribui o período destinatário da indenização. Nenhuma define proporcionalidade da pausa. `app/docs/LEIS.md:71,113,117,154`.
- INTERVALO-LEIS-1-4-2611 registra resposta às quatro leis, cujos conteúdos literais estão [nao verificado]. `app/docs/PROMPTS.md:3026`.

O teste atual que cristaliza a escolha da c62 é `test_comercial_desconta_so_a_intersecao_com_a_janela`, com desconto 30 de uma pausa de 75. Seu gabarito parcial requer decisão específica antes de uma alteração. `app/ponto/tests/test_intervalo_pre_assinalado.py:599-616`.

## REDs decididos

- Acrescentar turno curto fixo/True sem pausa batida e sem oportunidade de gozo, incluindo saída anterior, entrada posterior e fronteira de 240 minutos. Preservar duração sem horário e janela fixa integral/False. `app/docs/CORTES.md:708`, `app/ponto/tests/test_intervalo_pre_assinalado.py:267-314`.
- Preservar déficit de pausa efetivamente batida nas duas flags, pelo cadastrado e sem tolerância. `app/docs/LEIS.md:80`, `app/ponto/tests/test_intervalo_pre_assinalado.py:427-444`.
- Verificar separadamente que o componente atribuível à pausa pre-assinalada nunca aparece em HE, preservando excedente efetivo. O mecanismo atual recompõe o limite exclusivamente quando existe intra indenizada. `app/docs/LEIS.md:79,82`, `app/ponto/motor_calculo_v2.py:1992-2031`.
- Preservar atribuição do déficit ao sucessor do último vão reconhecido, incluindo I = 0/0/30 do caso 15. `app/docs/LEIS.md:154`, `app/ponto/motor_calculo_v2.py:2169-2176`.

Nenhum arquivo criado, alterado ou apagado.

## 18/12 08:34 · sessao 993b7cffe26a · O156 · leitura · origem=Code

RESUMO: achado | proximo: medir as quatro competencias na sombra | onde: app/docs/BACKLOG.md:1605

**A entrada da O156 continua pendente.** A medida histórica é de 325/520 colaboradores, com 1.757,97 h de divergência. O impacto atual está [nao verificado]. `CLAUDE.md:233-239`, `app/docs/BACKLOG.md:1605`.

Três detalhes da sonda:

- O rodapé físico do PDF contém dados de auditoria. O total historicamente chamado de rodapé corresponde ao badge Trabalhadas. A saída explicita ambos. `app/relatorios/pdf_base.py:65-89`, `app/relatorios/pdf_espelho.py:438`, `app/relatorios/tests/test_janela_exata.py:40`.
- O universo será o da competência inteira, pela função oficial do fechamento, incluindo os colaboradores retidos no TXT. `app/ponto/services/fechamento.py:505-566`.
- O coletor já teve custo registrado de 599 consultas por colaborador. Estimativa operacional de 1–3 segundos por colaborador [nao verificado]. Recomendo executar uma competência por vez, alterando `MESES`. `app/relatorios/lote_espelho.py:9-12`.

**Proteção:** o script exige settings, servidor, banco e schema da sombra, além de transação PostgreSQL `READ ONLY`. A própria infraestrutura `--rodar` grava seus logs e importa a lavra na sombra antes de executar o script. `app/config/settings/sombra.py:29-62`, `bin/sombra.sh:149-167`, `bin/sombra.sh:619-628`.

Script para `logs/sombra/o156_medida.py`, acionado por `bin/sombra.sh --rodar o156_medida.py`. `AMOSTRA = 0` é válida e mede somente o tamanho do universo. O script está [nao verificado] em execução.

```python
import sys

sys.dont_write_bytecode = True

import logging
from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from math import fsum
from time import monotonic

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

ANO = 2026
MESES = (9, 10, 11, 12)
AMOSTRA = None          # None = universo inteiro; 0 = somente universo
TETO_SEGUNDOS = 900    # por competencia; None = sem teto entre colabs

# Recusa antes de qualquer consulta ORM.
# app/config/settings/sombra.py:29-62
if (
    settings.SETTINGS_MODULE != "config.settings.sombra"
    or not getattr(settings, "HASNER_SOMBRA", False)
    or connection.settings_dict["NAME"] != "sombra"
    or connection.settings_dict["HOST"] != "sombra_db"
    or connection.schema_name != "juliani"
    or set(settings.DATABASES) != {"default"}
    or connection.in_atomic_block
):
    raise SystemExit("RECUSA: fora da sombra juliani")

# Guardar exclusivamente a saida numerica da sonda.
# O fechamento pode registrar excecao contendo nome:
# app/ponto/services/fechamento.py:1539-1548
SAIDA = sys.stdout
falhas = set()


class Mudo:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


class CapturaFalhas(logging.Handler):
    def emit(self, registro):
        if registro.levelno >= logging.ERROR or registro.exc_info:
            falhas.add("falha_registrada")


captura = CapturaFalhas()

# Handlers originais incluem arquivos:
# app/config/settings/saas.py:119-183
raiz = logging.getLogger()
raiz.handlers[:] = [captura]

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True

logging.lastResort = captura


def emitir(texto):
    print(texto, file=SAIDA, flush=True)


def vigiar_sql(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        falhas.add(type(exc).__name__)
        raise


def minutos_impresso(texto):
    # Decodifica a string efetivamente formatada pelo PDF.
    # app/relatorios/pdf_espelho.py:327-338
    if texto == "—":
        return 0
    horas, _, minutos = texto.partition("h")
    return int(horas) * 60 + int(minutos or 0)


def hm(minutos):
    sinal = "-" if minutos < 0 else ""
    h, m = divmod(abs(minutos), 60)
    return f"{sinal}{h}h{m:02d}"


def medir(colab, mes, agora):
    from relatorios.pdf_espelho import (
        _coletar_dados_espelho_mes,
        _h,
    )
    from ponto.services.dia_pago import pago_do_dia

    # Exatamente o coletor chamado pelo PDF por competencia.
    # app/relatorios/pdf_espelho.py:314-323, 800
    dados = _coletar_dados_espelho_mes(
        colab, mes, ANO, agora=agora
    )

    resumo = dados["resumo"]
    dias = dados["dias"]

    # Badge Trabalhadas.
    # app/relatorios/pdf_espelho.py:438
    badge = minutos_impresso(_h(resumo["total_trabalhadas"]))

    fonte = resumo.get("fonte_dos_totais")
    fonte_normal = fonte in ("folha", "lavratura")

    exibido = 0
    pagos = []
    normais = []
    dias_arred = set()
    dias_folga = set()
    dias_traco = 0

    for dia in dias:
        data = dia["data"]

        # Valor e formatador reais da ultima coluna do PDF.
        # app/relatorios/pdf_espelho.py:604, 674-677
        valor = dia["pago_h"]
        impresso = minutos_impresso(_h(valor))
        exibido += impresso

        # A mesma linha lavrada que alimentou a projecao.
        # app/ponto/services/espelho.py:836-843
        linha = dia["dia_pago"]

        # Derivacao real do pago, anterior ao arredondamento.
        # app/ponto/services/dia_pago.py:913-944
        bruto = pago_do_dia(linha)

        if bruto is None:
            dias_traco += 1
            if valor is not None:
                raise ValueError("projecao_incoerente")
            continue

        if valor is None:
            raise ValueError("projecao_incoerente")

        pagos.append(bruto)
        normais.append(float(linha.horas_trabalhadas or 0))

        if abs(impresso - bruto * 60) > 1e-7:
            dias_arred.add(data)

        # Le os campos que identificam as parcelas de folga.
        # app/ponto/services/dia_pago.py:940-944
        if (
            linha.horas_folga_trabalhada
            or (linha.detalhe or {}).get("folga_feriado_min")
        ):
            dias_folga.add(data)

    agregado = minutos_impresso(_h(fsum(pagos)))
    normal = minutos_impresso(_h(fsum(normais)))

    # Decomposicao do delta de apresentacao, em minutos.
    # A inclui as duas etapas atuais de arredondamento.
    # app/ponto/services/espelho.py:842-843
    # app/relatorios/pdf_espelho.py:327-338
    a = exibido - agregado

    # B: badge de folha/lavratura publica a parcela normal.
    # app/relatorios/cartao_pela_celula.py:105-109, 146-166
    # No fallback, o motor inclui folga trabalhada:
    # app/ponto/services/espelho.py:96-100
    b = agregado - normal if fonte_normal else 0

    delta = exibido - badge
    c = delta - a - b

    if delta == 0:
        causa = "igual"
    elif c:
        causa = "c"
    elif b:
        causa = "b"
    else:
        causa = "a"

    dias_identificados = (
        (dias_arred if a else set())
        | (dias_folga if b else set())
    )

    return {
        "exibido": exibido,
        "badge": badge,
        "delta": delta,
        "a": a,
        "b": b,
        "c": c,
        "causa": causa,
        "dias": len(dias),
        "dias_a": len(dias_arred) if a else 0,
        "dias_b": len(dias_folga) if b else 0,
        "dias_identificados": len(dias_identificados),
        "dias_traco": dias_traco,
        "fonte": {
            "folha": "folha",
            "lavratura": "lavratura",
            "sem apuracao ainda": "motor",
        }.get(fonte, "outra"),
    }


def caso(comp, cid, resultado, pertence):
    r = resultado

    # Referencia historica:
    # app/relatorios/tests/test_janela_exata.py:33-44
    ref = (
        " historico=153h58/153h56"
        if comp == "09/2026" and cid == 37 else ""
    )

    emitir(
        f"CASO {comp} col{cid}"
        f" universo={int(pertence)}"
        f" coluna={hm(r['exibido'])}"
        f" rodape_historico={hm(r['badge'])}"
        f" rodape_pdf=NA badge={hm(r['badge'])}"
        f" delta={r['delta']:+d}"
        f" causa={r['causa']}"
        f" a={r['a']:+d} b={r['b']:+d} c={r['c']:+d}"
        f" dias_a={r['dias_a']} dias_b={r['dias_b']}"
        f" dias_traco={r['dias_traco']}"
        f" fonte={r['fonte']}{ref}"
    )


def competencia(mes, agora, limite_casos):
    from colaboradores.models import Colaborador
    from ponto.services.fechamento import universo_da_competencia

    comp = f"{mes:02d}/{ANO}"
    inicio = monotonic()
    cont = Counter()
    erros = []
    casos = 0
    referencia_feita = False

    with transaction.atomic():
        with connection.cursor() as cursor:
            # Guarda no proprio PostgreSQL.
            # Precedente: bin/sombra.sh:256-260
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ"
            )
            cursor.execute("SET TRANSACTION READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '20s'")
            cursor.execute("""
                SELECT current_database(),
                       current_schema(),
                       current_setting('transaction_read_only')
            """)
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise SystemExit("RECUSA: banco/schema/transacao")

        # Universo oficial, sem filtro por entrada no TXT.
        # app/ponto/services/fechamento.py:505-566
        falhas.clear()
        with connection.execute_wrapper(vigiar_sql):
            ids = list(
                universo_da_competencia(mes, ANO)
                .order_by("pk")
                .values_list("pk", flat=True)
            )

        if falhas or connection.needs_rollback:
            raise RuntimeError("falha_universo")

        universo = len(ids)

        # Prioriza o RED historico, inclusive em amostra pequena.
        if mes == 9 and 37 in ids:
            ids.remove(37)
            ids.insert(0, 37)

        alvos = [(cid, True) for cid in ids[:AMOSTRA]]

        # Se saiu do universo, ainda mede a referencia separadamente.
        if mes == 9 and 37 not in ids and AMOSTRA != 0:
            alvos.insert(0, (37, False))

        inicio_medicao = monotonic()

        for cid, pertence in alvos:
            if (
                TETO_SEGUNDOS is not None
                and monotonic() - inicio >= TETO_SEGUNDOS
            ):
                break

            if pertence:
                cont["tentados"] += 1

            falhas.clear()

            try:
                # Savepoint individual. Falha nao invalida os demais.
                with transaction.atomic():
                    with connection.execute_wrapper(vigiar_sql):
                        colab = (
                            Colaborador.objects
                            .select_related("empresa", "posto")
                            .get(pk=cid)
                        )
                        r = medir(colab, mes, agora)

                        if falhas or connection.needs_rollback:
                            raise RuntimeError("falha_interna")

            except Exception as exc:
                tipo = type(exc).__name__
                erros.append((cid, tipo, pertence))

                if pertence:
                    cont["erros"] += 1

                continue

            if pertence:
                cont["medidos"] += 1

                if r["delta"]:
                    cont["divergentes"] += 1
                    cont["causa_" + r["causa"]] += 1
                    cont["dias_cartoes_div"] += r["dias"]
                    cont["dias_a"] += r["dias_a"]
                    cont["dias_b"] += r["dias_b"]
                    cont["dias_identificados"] += (
                        r["dias_identificados"]
                    )
                    cont["dias_traco_div"] += r["dias_traco"]

                    for k in ("a", "b", "c"):
                        cont[k] += r[k]
                        cont[k + "_abs"] += abs(r[k])

                    cont["delta"] += r["delta"]
                    cont["delta_abs"] += abs(r["delta"])

            referencia = mes == 9 and cid == 37

            if referencia or (r["delta"] and casos < limite_casos):
                caso(comp, cid, r, pertence)
                casos += 1

                if referencia:
                    referencia_feita = True

        # Encerra a fotografia de leitura com rollback explicito.
        transaction.set_rollback(True)

    if mes == 9 and not referencia_feita:
        emitir(
            "REF 09/2026 col37 historico=153h58/153h56"
            " medicao_atual=NA"
        )

    pendentes = universo - cont["tentados"]
    elapsed = monotonic() - inicio
    tempo_medio = (
        (monotonic() - inicio_medicao) / cont["tentados"]
        if cont["tentados"] else 0
    )

    completa = pendentes == 0 and not cont["erros"]

    emitir(
        f"COMP {comp}"
        f" universo={universo}"
        f" medidos={cont['medidos']}"
        f" pendentes={pendentes}"
        f" divergentes={cont['divergentes']}"
        f" colabs_a={cont['causa_a']}"
        f" colabs_b={cont['causa_b']}"
        f" colabs_c={cont['causa_c']}"
        f" min_a={cont['a']:+d}/{cont['a_abs']}"
        f" min_b={cont['b']:+d}/{cont['b_abs']}"
        f" min_c={cont['c']:+d}/{cont['c_abs']}"
        f" delta={cont['delta']:+d}/{cont['delta_abs']}"
        f" dias_cartoes_div={cont['dias_cartoes_div']}"
        f" dias_a={cont['dias_a']}"
        f" dias_b={cont['dias_b']}"
        f" dias_identificados={cont['dias_identificados']}"
        f" dias_traco_div={cont['dias_traco_div']}"
        f" dias_c=NA"
        f" tempo_s={elapsed:.2f}"
        f" s_por_colab={tempo_medio:.3f}"
        f" completa={int(completa)}"
    )

    detalhes = ",".join(
        f"col{cid}/{tipo}/universo={int(pertence)}"
        for cid, tipo, pertence in erros
    )

    emitir(
        f"ERROS {comp} total={len(erros)}"
        f" no_universo={cont['erros']}"
        f" casos={detalhes or '-'}"
    )


def principal():
    agora = timezone.now()

    emitir(f"O156 agora={agora.isoformat()}")

    # Distribui ate 20 casos pelas competencias selecionadas.
    limite = 20 // len(MESES)

    for mes in MESES:
        try:
            competencia(mes, agora, limite)
        except Exception as exc:
            emitir(
                f"COMP {mes:02d}/{ANO}"
                " universo=NA completa=0"
            )
            emitir(
                f"ERROS {mes:02d}/{ANO}"
                f" competencia={type(exc).__name__}"
            )


with redirect_stdout(Mudo()), redirect_stderr(Mudo()):
    principal()
```

**Leitura da saída**

- `a` — diferença provocada pelo arredondamento individual dos valores pagos. `app/ponto/services/espelho.py:842-843`, `app/relatorios/pdf_espelho.py:327-338`.
- `b` — parcela de folga trabalhada e folga-feriado ausente do badge cuja fonte é folha ou lavratura. `app/ponto/services/dia_pago.py:944`, `app/relatorios/cartao_pela_celula.py:105-109,164-166`.
- `c` — diferença residual entre as autoridades, após descontar as parcelas anteriores. Sua atribuição a dias específicos permanece [nao verificado].

Os campos `min_a`, `min_b`, `min_c` apresentam minutos **líquidos/absolutos**, evitando que diferenças de sinais opostos escondam impacto. `dias_identificados` conta a união dos dias-colaborador com evidência de arredondamento ou folga nos cartões divergentes. [nao verificado — execução da sonda].

Para considerar medida integralmente a entrada da O156, são necessárias as quatro competências com `completa=1`, `ERROS=0` e cobertura atual confirmada pelo `--cobre`. `CLAUDE.md:233-239`, `app/core/sombra_cobertura.py:32-52`.

## 18/12 08:33 · sessao 37e4a167c4ba · - · - · origem=Ronald (tmux)

Outras abertas no trecho final do BACKLOG, com casos concretos:

- MOTOR-PAGA-DIA-DE-TURNO-ABERTO-COMO-DIA-CHEIO — CASO-DE-ORIGEM: col882, 19/10/2026, 10/2026 -> remunerar somente os pares provados do turno aberto, pela BUG-144, sem fabricar saída. Valor devido [nao verificado]. BACKLOG:3308.
- LAVRA-DAS-04H-NAO-ALCANCA-TODO-COLAB-DA-COMPETENCIA-ABERTA — CASO-DE-ORIGEM: col882, 20/10/2026, 10/2026 -> projeção mensal atualizada pela autoridade única. Causa da omissão do cron [nao verificado]. BACKLOG:3309; LEIS:60,65.
- CASO-07-10-VALIDADA-13H42-X-ESPELHO-15H00 — [caso nao escrito] falta colNNN. Dia 07/10 no ID, competência 10 pela L-026. Validar e materializar pela porta com trilha, resultado visível coerente com a validação. BACKLOG:3310; LEIS:65,77.
- REABRIR-QUESTIONARIO-DESTRUTIVO — [caso nao escrito] faltam pessoa, dia e competência do relato de 20/10. Preservar respostas e cobrar somente a pendente com trilha. BACKLOG:3311; LEIS:65.
- PORTA-DE-[nome]-LE-A-TRANCA — [caso nao escrito] col51, col37 e col43, 58 perguntas nascidas meses depois do fato; faltam dias e competências. Emissão consulta o juiz da tranca antes de nascer. BACKLOG:3405.
- JORNADA-FORA-DA-ESCALA — [caso nao escrito] cadastro de teste 5x2, 15/11/2026, falta colNNN. Regra em decisão. BACKLOG:3446; LEIS:140. [nao verificado]

IDs encerrados adicionais — BEST-EFFORT-DA-PORTA-ENGOLE-DIVERGENCIA-DE-MARCO (3320), AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO (3334), O143-SALDO (3339), PAR-PELO-TURNO (3340–3343), ANCORA-GUARDA-E-DIA-FILA (3350), BUG-CADASTRO-NAO-ALCANCA-O-FUTURO-RESIDUO (3411).

## 18/12 08:33 · sessao d41d932386dd · - · - · origem=Ronald (tmux)

Concluída a leitura das sete obras prioritárias e da faixa 2405–2969. Enviei as linhas de origem, lacunas e exclusões ao agente principal, com referências aos registros e leis.

Principais recuperações adicionais:

- E3-COL962-C6-X-LAMPADA, col962 em 25/10, comp. 11 (RELATO-ARQUIVO.md:46947).
- BO-0611-07-E4B-COBRE, col836 em 14/10, comp. 10 (RELATO-ARQUIVO.md:46989).
- JUSTIFICATIVA-PAGA-O-PERIODO, col789 em 11/10, comp. 10 (BACKLOG.md:2534, CORTES.md:591).

Nenhum arquivo alterado.

## 18/12 08:33 · sessao 83b1bc6aa14e · - · - · origem=Ronald (tmux)

Concluída a leitura do recorte x_1, linhas 740–1286, com os casos, as lacunas e os IDs encerrados enviados para consolidação.

O dia informado no caso col298, #5209 × #5210, coincide com a data do aval. O período efetivo das ausências permanece [nao verificado] (app/docs/CORTES.md:514).

O HJ-093 foi decidido e encaminhado à JUSTIFICATIVA-PAGA-O-PERIODO (app/docs/BACKLOG.md:809,2534).

Nenhum arquivo foi alterado.

## 18/12 08:30 · sessao f2bc08d49606 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: curar as clausulas decididas, sondar a chegada à pausa e fechar a lacuna do desconto parcial | onde: app/docs/CORTES.md:708

## 0. Caso de origem

O corte `CASO-DE-ORIGEM-1812-0825` não consta da cópia disponível. A identificação exata da pessoa, do dia e da competência que motivaram a abertura da obra permanece [nao verificado].

O antecedente nominal comprovável é **col638, 13/08 e 18/08/2026**, escala 187, intervalo fixo de 90 minutos, flag False. O gabarito histórico é 451 e 448 minutos trabalhados, respectivamente, com zero HE e zero indenização. Competência individual [nao verificado]. `app/ponto/tests/test_juiz_batida.py:4-12,35-41,81-104`, `app/docs/BACKLOG.md:1507`.

A c62 tende a corrigir esse antecedente quando a janela cadastrada está integralmente dentro do par efetivo. A melhora individual na sombra permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2).

**Sonda necessária:** recuperar o caso nomeado no corte, ler o DNA do dia, vínculo, flag, pausa cadastrada, batidas reconhecidas, pares efetivos e comparar trabalhado, HE50, HE100, intra e pontualidade antes/depois, pela função real. `app/docs/LEIS.md:79-82,113,154`, `app/docs/BACKLOG.md:2903`.

## 1. Flag True, até 4 h, intervalo com horário

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710 + L-031: indenização zero quando o dia foi interrompido antes de chegar à pausa.** O piso legal é zero e nenhuma pausa exigível naquele dia foi suprimida. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

**LACUNA residual:** pausa contratual com horário efetivamente alcançado dentro das quatro horas.

- L-031 manda indenizar somente o suprimido, mas não determina expressamente o devido nesse caso.
- O complemento da L-031 estabelece o devido cadastrado para pausa **batida a menor**.
- O corte de 17/12 responde expressamente à pausa sem horário e protege o dia interrompido que não chegou à pausa.

`app/docs/LEIS.md:79-80`, `app/docs/CORTES.md:708`.

**Motor:** a cópia anterior não indenizava esses pares curtos. A c62 restringe `dia_curto_sem_batida` à duração sem horário e pode calcular 60 minutos devidos mesmo com apenas 34 minutos trabalhados. `app/ponto/motor_calculo_v2.py:3068-3089,3530-3556` (cópia), `app/ponto/motor_calculo_v2.py:2033-2041,2123-2176` (x_2).

O anexo registra seis dias, dois colaboradores e 360 minutos acrescidos em intra. A possibilidade concreta de gozar a pausa nesses dias está [nao verificado]. `x_1_laudo_e1.md:14-22`.

**Cura mínima e RED:** garantir devido e indenização zero nos dias interrompidos antes da pausa, incluindo 34, 180 e exatamente 240 minutos, com cadastro fixo e flag True. Preservar o cálculo do déficit quando houve pausa batida. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`.

## 2. Pausa cadastrada fora do par ou parcialmente dentro dele

**DECIDIDO PELA LEI L-032: a parcela correspondente à pausa cadastrada nunca pode gerar HE por si mesma.** O excedente efetivo continua sendo apurado. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:1507`, `app/ponto/motor_calculo_v2.py:2018-2056`.

### (a) O dia alcançou a pausa

**DECIDIDO PELA LEI L-032: descontar o cadastro integral quando a pausa era aplicável e havia possibilidade de gozá-la**, mesmo sem batida completa. `app/docs/LEIS.md:82`, `app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:708`.

**LACUNA:** quando o par começa depois da janela ou alcança somente parte dela, a geometria por si só não estabelece essa possibilidade.

- L-032 determina o desconto cadastrado, mas não define proporcionalidade.
- O corte de turno curto proíbe descontar a pausa impossível de gozar, mas não define a oportunidade parcial.
- L-093 limita a pontualidade, sem arbitrar a duração descontável.
- L-131 estabelece o destinatário do déficit, sem arbitrar a duração descontável.

`app/docs/LEIS.md:82,113,154`, `app/docs/CORTES.md:708`.

A c62 escolhe exclusivamente a interseção. Para intervalo cadastrado de 60 minutos e interseção de 30, desconta 30. Com intra zero, `_limite_com_suprimido` deixa de recompor o limite, permitindo HE indevida. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2), `app/ponto/motor_calculo_v2.py:2018-2056` (cópia).

### (b) A pessoa saiu antes da pausa

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710: não descontar a pausa que a pessoa não teve como tirar.** `app/docs/CORTES.md:708`.

A c62 já devolve interseção zero nesse caso. A eventual indenização da flag True segue a exigibilidade do intervalo naquele dia, conforme a resposta 1. `app/ponto/motor_calculo_v2.py:2150-2176` (x_2).

**RED:** entrada 08h, saída 11h, pausa 12h–13h, flag False: 180 minutos trabalhados, zero desconto de intervalo e zero indenização. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`.

### (c) Dois pares com pausa no vão

**DECIDIDO PELA LEI L-031 + L-032 + L-131: quando o juiz reconhece o vão como pausa, contabilizar o gozo uma única vez e lançar eventual déficit no período sucessor ao último vão reconhecido.** `app/docs/LEIS.md:79-82,154`.

A c62 já utiliza os vãos reconhecidos para calcular o gozo e atribuir a indenização. A pausa situada em um vão que o juiz não reconheceu exige estabelecer sua natureza [nao verificado]. `app/ponto/motor_calculo_v2.py:2123-2176` (x_2).

**REDs:**

- 08–12 e 13–17, devido 60, vão reconhecido de 60: trabalhado 480, indenização zero.
- 08–12 e 12:20–16:20, devido 60, vão reconhecido de 20: trabalhado 480, indenização 40 no segundo período.
- Caso 15 da matriz: indenização distribuída em `0/0/30`.

`app/docs/LEIS.md:79-82,154`.

### Cura mínima de B2

Aplicar a regra da pausa no dia julgado, pelo escritor existente, conciliando desconto, previsto e realizado. O recorte geométrico existente continua necessário para pausas efetivamente batidas. `app/ponto/motor_calculo_v2.py:2098-2120,2018-2056`, `app/docs/LEIS.md:82`.

O anexo relata sete dias com aumento de HE50, 299 minutos, e 23 dias com desconto parcial, 897 minutos. A classificação individual entre pausa alcançada, saída precoce, vão e ausência de declaração permanece [nao verificado]. `x_1_laudo_e1.md:27-36`.

## 3. Flag False, até 4 h, pausa com horário

**DECIDIDO PELA LEI L-032 + INTERVALO-TURNO-CURTO-1712-1710:** se o dia terminou antes da pausa, conta inteiro. Se alcançou a pausa cadastrada e pôde gozá-la, desconta o cadastro. A oportunidade parcial permanece na lacuna da pergunta 2(a). `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

A c62 desconta a interseção independentemente das quatro horas quando existe horário fixo. O corte de quatro horas foi implementado exclusivamente para duração sem horário. `app/ponto/motor_calculo_v2.py:2123-2150` (x_2).

**REDs:**

- 09–13, pausa 13–14: 240 minutos.
- 09–13, pausa 10–11 aplicável: 180 minutos.
- Ambos com flag False e indenização zero.

`app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.

## Fecho pela LEI-PELO-CODEX

A política da flag e do desconto cadastrado está decidida pelo V2 e pelo L031-E-PARADAS-0312-1150. `app/docs/PROMPTS.md:2901,3419`, `app/docs/BACKLOG.md:2903`.

O registro INTERVALO-LEIS-1-4-2611 confirma que as quatro perguntas foram respondidas, mas suas respostas literais estão [nao verificado]. `app/docs/PROMPTS.md:3026`.

Restam duas escolhas de alcance para decisão humana:

- Pausa fixa alcançada em jornada de até quatro horas com flag True: devido zero ou devido contratual. Dos seis dias apontados, quantos pertencem a essa hipótese [nao verificado].
- Pausa fixa parcialmente alcançada: desconto integral ou proporcional, preservada a proibição de HE decorrente da própria pausa. Custo individual de cada opção [nao verificado].

`app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`, `app/docs/PROMPTS.md:3719`.

Nenhum arquivo criado, editado ou apagado.

## 18/12 08:29 · sessao 67568ee3632d · ORDEM-VIVA-1712-1320 · leitura · origem=Code

RESUMO: achado | proximo: medir a entrada da O156 | onde: app/docs/BACKLOG.md:1605

**Uma candidata de produto com arquivos livres, mas nenhuma com entrada integralmente comprovada pelo dado recebido.** A O156 tem corte anterior e defeito ainda identificável. Falta confirmar o impacto atual exigido pela regra de entrada. `CLAUDE.md:233-239`.

## O156 — CARTÃO SOMA O EXIBIDO

1. **JÁ FAZ?** Parcialmente. A coluna Trabalhado inclui trabalho normal, folga trabalhada e folga-feriado. O badge Trabalhadas lê somente a parcela normal. A apresentação ainda arredonda cada linha separadamente. `app/ponto/services/dia_pago.py:944`, `app/relatorios/cartao_pela_celula.py:105`, `app/relatorios/pdf_espelho.py:438`, `app/relatorios/pdf_espelho.py:677`.

2. **QUANTO AFETA?** Medida registrada de 325/520 colaboradores, com diferença de 1.757,97 horas. Impacto atual [nao verificado]. `app/docs/BACKLOG.md:1605`.

3. **CABE NA ORIGEM?** Sim. Publicar os minutos de apresentação e sua soma na projeção do espelho, usando `pago_do_dia`, conforme o corte existente. `app/ponto/services/espelho.py:842`, `app/docs/PROMPTS.md:667`.

4. **ARQUIVOS:** `app/ponto/services/espelho.py`, `app/relatorios/pdf_espelho.py`, `app/relatorios/services.py` e `app/relatorios/tests/test_pdf_realizado_do_dia.py`. Nenhuma coincidência pelo x_2 recebido. Estado vivo das raias [nao verificado].

5. **! OU LEI NOVA?** Dispensáveis para o escopo de apresentação já autorizado. A condição de preservar os números existentes exige conferência antes da construção. `app/docs/BACKLOG.md:1605`, `app/docs/LEIS.md:67`.

6. **CENSO dos valores de apresentação envolvidos:**

Escritores da projeção:

- app/ponto/services/dia_pago.py:944 — composição do pago diário.
- app/ponto/services/espelho.py:842 — publicação de `pago_h`.
- app/ponto/services/espelho.py:940 — soma do relógio.
- app/relatorios/cartao_pela_celula.py:105 — total da folha.
- app/relatorios/cartao_pela_celula.py:165 — parcela de folga trabalhada.

Leitores:

- app/relatorios/pdf_espelho.py:438
- app/relatorios/pdf_espelho.py:677
- app/relatorios/services.py:167
- app/templates/ponto/espelho.html:50
- app/ponto/management/commands/e6_oraculo.py:266
- app/folha/porta_export.py:254
- app/folha/porta_export.py:557
- app/folha/porta_export.py:572

Consumidores do coletor:

- app/folha/services/rescisao.py:104
- app/relatorios/management/commands/cartao_x_txt_divergentes.py:63
- app/relatorios/management/commands/pdf_x_espelho_divergentes.py:73
- app/relatorios/management/commands/diff_pdf_x_espelho.py:75

Censo textual dos sítios identificados. Consumidores dinâmicos externos à cópia [nao verificado].

**RED pela regra**, derivados do corte `app/docs/CORTES.md:386` e de `app/docs/PROMPTS.md:667`:

- Dois dias de 1h01 exibidos devem totalizar 2h02.
- 8h normais, 2h de folga e 1h de folga-feriado devem totalizar 11h exibidas, preservando a classificação das parcelas.
- Dia sem lavratura sustentada conserva o traço. `app/ponto/services/dia_pago.py:935-938`.
- Conferir arredondamento único, igualdade entre PDF e drill e preservação dos números gravados. `app/relatorios/tests/test_pdf_realizado_do_dia.py:126`.

## Candidatas anteriores descartadas

| Obra | Motivo |
|---|---|
| HJ-091-REJEITADA-SOBREVIVE-A-JANELA | 18 candidatos, zero sequências comprovadas. Exclusão ainda ignora o estado. `app/docs/BACKLOG.md:743`, `app/ponto/services/ausencia.py:1641` |
| RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | Informação incompleta, mas a origem consta no x_2. `app/ponto/services/ausencia.py:573` |
| COPIAR-TIPO-PERDE-HORARIO | Defeito persiste, zero perdas comprovadas nas 11 cópias. `app/escala/services/cadastro_tipo.py:391`, `app/docs/BACKLOG.md:828` |
| COBPARC-FILA-V8-PARCIAL-JUSTIF | Defeito persiste, impacto [nao verificado]. `app/escala/utils.py:1331`, `app/ponto/supra_juiz.py:419` |
| E3-GRADE-SUBTIPO-FOLGA | Subtipo ainda achatado, impacto [nao verificado]. `app/escala/utils.py:1342`, `app/ponto/status_dia.py:141` |

**JA FEITAS — baixáveis:** LEI-DESLIGADO-NAO-TRAVA (`app/folha/export.py:1341`) · RC1-3-FRACAO-14, texto (`app/templates/ferias/agendar.html:10`) · LANCAR-AUSENCIA-AFASTA-DESLIGADO (`app/ponto/views.py:2637`) · TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA (`app/escala/views_wizard.py:108`) · UI-EDITOR-CAL-REPETIR-CONFIRMA (`app/templates/escala/folga_calendario_editar.html:124`) · BUG-PAR-F6-EXPORTADO (`app/ponto/janelas.py:102`) · UI-VINCULO-MOSTRA-O-CALENDARIO (`app/colaboradores/views.py:311`) · AUSENCIA-EFEITO-PELO-ESTADO (`app/ponto/views.py:2420`) · TERMOMETRO-GRAVA-SEM-TRILHA (`app/colaboradores/services/vinculo.py:1094`) · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA (`app/ponto/admin.py:19`) · E4CAL-CARD-LE-NUCLEO (`app/templates/colaboradores/partials/_calendario_grade.html:176`) · GRUPO-1-DATA-SAIDA-ESPERADA (`app/escala/utils.py:1001`) · FASE-12X36-SEM-PAPEL-DA-ATA (`app/ponto/management/commands/censo_fase_12x36.py:180`) · API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE (`app/api/views.py:3109`) · O101 (`app/colaboradores/views.py:208`) · O12 (`app/relatorios/pdf_espelho.py:256`) · O13 (`app/ponto/services/espelho.py:483`) · O14 (`app/api/views.py:1418`) · O22 (`app/ponto/services/ausencia.py:1480`) · O25 (`app/ponto/services/espelho.py:45`) · O108 (`app/ponto/services/espelho.py:1165`) · O154 (`app/escala/views.py:241`) · O169 (`app/ponto/services/cluster_espurio.py:78`) · UI-PILULAS-QUEBRAM-LINHA (`app/templates/colaboradores/partials/_calendario_grade.html:84`).

**Decisão:** reservar a O156 como próxima candidata. Liberar o construtor após confirmar a medida de entrada. `CLAUDE.md:233-239`.

## 18/12 08:29 · sessao 0c76f7499af6 · CASO-DE-ORIGEM-1812-0825 · verificador · origem=Code

RESUMO: verde | proximo: Codex leitura das obras abertas de BO e DEPENDENCIA-PUXA para a frase da petrea | onde: CLAUDE.md:303 [nao verificado]

## 1. Compatibilidade com a lei viva

O corte complementa a LEI-AKITA 13, que já exige escrever o caso com a resposta pela regra antes do código. É autorizado pela L-117 por ser corte literal do Ronald. `CLAUDE.md:39-45`, `app/docs/LEIS.md:140`.

A ressalva é a L-114, que reserva à bateria pela regra a certificação do cálculo. A sonda específica do caso na sombra pode ser exigida como portão adicional de conduta, preservando a certificação pela bateria e pelas propriedades fixas. `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`.

A ordem passa a ser:

1. **PRONTO** — escrever o `CASO-DE-ORIGEM` com pessoa, dia, competência e resultado esperado pela regra, antes da construção. Nas obras abertas de BO, preencher agora por Codex leitura e listar no RELATO. `x_1_aval.txt:1` (anexo), `CLAUDE.md:39-45`.
2. **LACO (c)** — começar pela sonda do caso na sombra, medir se melhorou, medir QUANTO AFETA e então decidir entre continuar, reduzir ou redesenhar. Sem melhora, voltar ao caso antes de outra volta. `CLAUDE.md:212-221`, `app/docs/CORTES.md:706`.
3. **PERGUNTA DE DESENHO** — começar pela mesma sonda e depois formular a pergunta com números no topo do RELATO. `.claude/skills/paradas-e-avais/SKILL.md:20-28`, `x_1_aval.txt:1` (anexo).
4. **Opus final** — inteira verde primeiro. O opus começa pela sonda e prossegue com a conferência exigida. `.claude/skills/cura-e-selos/SKILL.md:50-57`, `x_1_aval.txt:1` (anexo).

## 2. Quem constrói a frase hoje

**O construtor designado é o Codex, mas a construção precisa esperar o pouso da PETREA-CODEX-1212-0945.** A VIGÊNCIA determina expressamente essa dependência. O opus confere pelo rito de mão única, com opus final completo e APROVA-DIFF. `CLAUDE.md:297-305`. [nao verificado]

A recusa ainda existe nesta cópia:

- `bin/codex_pergunta.sh:285` — `CLAUDE.md` consta em `PROIBIDOS`, tag `p_claudemd`.
- `bin/codex_pergunta.sh:355-366` — o inventário retorna rc 3 diante de caminho proibido.
- `bin/codex_pergunta.sh:1133-1139` — o wrapper recusa a volta.
- `app/docs/BACKLOG.md:2966` — a fatia do wrapper continua registrada como aberta.

Aplica-se `DEPENDENCIA-PUXA` à escrita da frase. O levantamento das obras abertas de BO pode andar imediatamente, conforme o aval. `.claude/skills/fila-e-dossie/SKILL.md:35`, `x_1_aval.txt:1` (anexo).

**Selos envolvidos**

| Selo | Risco |
|---|---|
| `bin/tests/test_claude_md_regras_preservadas.sh` | Vermelho se desaparecer nome ou linha de lei congelada. Atualizar as referências existentes no mesmo commit da nova regra. Linhas 10-11, 116-128. |
| `bin/tests/test_lei_akita.sh` | Vermelho se a seção deixar de ter 13 itens numerados ou perder a linha de conduta. Linhas 44-47. |
| Teto de tamanho | Há registro da meta de 45.500 bytes em `app/docs/BACKLOG.md:3383`. O selo de tamanho vigente é [nao verificado]. O ODOMETRO-DE-REGRAS consta como encerrado em `app/docs/BACKLOG.md:967`. |

Resultado de execução dos selos [nao verificado].

## 3. Frase proposta

Inserir **depois de `CLAUDE.md:45`**, dentro do item 13, antes do bloco L-110 literal para a troca de motor.

> Toda obra nascida de BO, laudo ou caso concreto tem no PRONTO a linha `CASO-DE-ORIGEM: <pessoa, dia, comp> -> <resultado pela regra>`, portao ate o pouso. O LACO (c), toda PERGUNTA DE DESENHO e todo opus final comecam pela sonda do caso de origem na sombra: melhorou? Se nao melhorou, a obra se afastou do problema e, antes de mais uma volta, volta-se ao caso. [nao verificado]

Fonte da redação — `x_1_aval.txt:1` (anexo).

## 4. Skills

Nenhuma das três exige duplicar a frase.

- **cura-e-selos** já remete ao LACO e ao PRINCIPIO. `.claude/skills/cura-e-selos/SKILL.md:50-57`.
- **paradas-e-avais** disciplina o registro e a liberação da pergunta de desenho. `.claude/skills/paradas-e-avais/SKILL.md:20-39`.
- **fila-e-dossie** disciplina a abertura do dossiê e seus pré-requisitos. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

O CLAUDE.md e as skills constituem um único texto de lei, cuja regra é atualizada onde mora. `CLAUDE.md:312-315`.

**Pronto efetivo:** frase pousada e casos registrados nas obras abertas de BO [nao verificado], conforme `x_1_aval.txt:1` (anexo).

Conferência somente em leitura. Uma janela de leitura do selo de regras preservadas excedeu o limite solicitado, alcançando 153 linhas.

## 18/12 08:25 · sessao 1dede19fa1bf · - · - · origem=Ronald (tmux)

Na faixa 924–1249, nenhuma obra de produto demonstrou simultaneamente defeito atual, impacto suficiente e liberdade de arquivos, conforme CLAUDE.md:233-239.

- **COBPARC-FILA-V8-PARCIAL-JUSTIF** — defeito presente, arquivos livres, impacto [nao verificado]. A cobertura impede o ramo da justificativa em `app/escala/utils.py:1331-1387`, e `app/ponto/supra_juiz.py:419-424` mantém a cobrança do restante.
- **E3-GRADE-SUBTIPO-FOLGA** — defeito presente, impacto [nao verificado]. `app/escala/utils.py:1342-1344` achata a ausência, `app/ponto/status_dia.py:141-142` devolve ausência, embora `app/ponto/precedencia.py:62-63` classifique ambos os subtipos como folga.

**JA FEITAS:** JUSTIFICATIVA-ADMIN-FORA-DA-PORTA (`app/ponto/admin.py:19`, `app/core/admin.py:59-65`); E4CAL-CARD-LE-NUCLEO (`app/templates/colaboradores/partials/_calendario_grade.html:176-212`); V-FASE-AS-OF-UNIVERSO (`app/ponto/management/commands/censo_fase_12x36.py:109-111`); FASE-12X36-SEM-PAPEL-DA-ATA (`app/escala/services/fase_12x36.py:68-75`, `app/ponto/management/commands/censo_fase_12x36.py:180`); GRUPO-1-DATA-SAIDA-ESPERADA (`app/escala/utils.py:1001-1004`, `app/escala/servico_jornada.py:508-509`); API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE (`app/api/urls.py:83`, `app/api/views.py:3109-3117`).

## 18/12 08:25 · sessao 0b7a6d0da3bc · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: obter ! complementar para B e D | onde: CLAUDE.md:189-192

## 1. Alcance do aval

O trecho decisivo do aval é **“HE de jornada longa nasce pendente pela janela da HE (motor_calculo_v2.py:1748 e :1927, janela_he.py:173)”**. (`x_1_aval_literal.txt:1`)

| Sítio da t10 | Autorizado? | Fundamento |
|---|---|---|
| B — `janela_he.py:375` | **Não** | O aval nomeia `janela_he.py:173`. |
| D — Comercial `motor_calculo_v2.py:3636` | **Não** | O aval nomeia `:1748` e `:1927`. |
| D — Comercial `motor_calculo_v2.py:3712` | **Não** | Mesma delimitação literal. |
| D — Partido `motor_calculo_v2.py:3263` | **Não** | Mesma delimitação literal. |
| D — Partido `motor_calculo_v2.py:3440` | **Não** | Mesma delimitação literal. |

A LEI-AKITA 9 determina alcance literal. A PARADA 2 exige `!` para intervenção no motor e regra de negócio fora do pedido. (`CLAUDE.md:31-32`, `:119`, `:189-192`)

A expressão “(B) proibida” do aval refere-se à opção apresentada ao Ronald. O caso de teste B tem sua própria questão contratual. (`x_1_aval_literal.txt:1`, `x_2_diff_t10.txt`, teste `test_B_saida_desligada`) [nao verificado]

## 2. B — Saída desligada

**A ausência de pendência é o contrato escrito do cadastro.**

- O cadastro prevê ativação independente da janela de saída. (`app/colaboradores/models.py:94-107`)
- O leitor da célula atribuída e `pontas_do_relato` respeitam a saída desligada. (`app/ponto/janela_he.py:252-253`, `:284`, `:343-344`, `:368-369`)
- O teste existente exige ausência de pendência de saída quando desligada. (`app/ponto/tests/test_janela_he_saida.py:377-384`)

A L-097 estabelece que nenhuma HE nasce sozinha e corrige o padrão cadastral para piso zero e saída ligada. Registra expressamente o problema histórico dos 9 minutos de antecipação somados aos 6 de prorrogação. A janela continua sendo cadastro por empresa. (`app/docs/LEIS.md:117`)

A t10 cria uma incompatibilidade entre cálculo e publicação.

| Minutos | Caso B da t10 |
|---|---:|
| Trabalhados | 780 |
| Base da HE | 660 |
| HE paga | 0 |
| Pendência publicada | 0 | [nao verificado]
| **Excedente indisponível para decisão** | **120** |

Fonte: `x_3_r_construtor_t10.md:11`.

**Sim, os 120 minutos somem da vista do admin como HE decidível.** O trabalhado permanece registrado. O aviso CADASTRO x REALIDADE é insuficiente para alimentar os consumidores da pendência. (`app/ponto/services/espelho.py:746-762`, `:810`, `app/folha/porta_export.py:543-556`)

Também perdem essa informação:

- Retrato lavrado da HE pendente e Gestão de HE. (`app/ponto/services/he_pendente_lavrado.py:71`, `:96-115`, `app/ponto/services/gestao_he.py:9`)
- Contador `he_pendente`, classificação dos dias acima do limite sem decisão e portão do export, conforme seu cadastro. (`app/folha/porta_export.py:190-201`, `:556`, `:717-727`, `:781-788`, `:894-905`)

O x_5 informa zero minutos simulados pela causa janela desligada. A incidência efetiva dessa regressão na frota permanece [nao verificado].

## 3. D — Agregação diária do Comercial

**Sim. O Comercial compara a soma das bases dos dois pares com o previsto de um único dia.** (`app/ponto/motor_calculo_v2.py:3625`, `:3676-3701`)

A herança já atribui os dois pares ao dia 16. A candidata corrige a data consultada para autorização, mas cada par continua recebendo sua própria base de jornada. A classificação mensal recalcula a HE sobre a soma. (`app/ponto/motor_calculo_v2.py:2663-2691`, `:2742-2744`, `:3619-3633`)

Na fixture do x_3:

| Operação | Minutos |
|---|---:|
| Base do primeiro par | 480 |
| Base do segundo par | 480 |
| Soma das bases | 960 |
| Limite diário | 480 |
| **HE paga indevidamente** | **480** |

A divisão resultante é 120 HE50 e 360 HE100. (`x_3_r_construtor_t10.md:12`, `app/ponto/motor_calculo_v2.py:3701-3715`)

**Col879 passa pelo Comercial?** [nao verificado]. O x_5 descreve 480 + 1.287 = 1.767 minutos trabalhados, enquanto a fixture tem 1.707. O dado fornecido omite o `tipo_base` e a classe efetivamente instanciada. A fábrica determina o motor pelo cadastro e pela geometria. (`x_1_sonda.jsonl:1`, conforme x_5 fornecido, `app/ponto/motor_calculo_v2.py:3928-3994`)

### Cura mínima

A origem da duplicação está no acumulador diário e na comparação com o limite único, respectivamente `:3636` e `:3712` da t10 (`:3625` e `:3701` na cópia).

Com janela vigente e sem autorização do dia pago, a contribuição da base herdada deve consumir somente o saldo disponível da jornada diária. No exemplo, a primeira base já consumiu os 480 minutos. O saldo para a segunda é zero. (`app/ponto/motor_calculo_v2.py:3625`, `:3701`)

A cura precisa publicar também os 480 minutos excluídos adicionalmente. A pendência total da fixture passa de 747 para 1.227 minutos. Deve manter coerentes os minutos e o instante da base, pois existem leitores além das rubricas mensais, inclusive o banco de horas. (`app/ponto/motor_calculo_v2.py:1976-1992`, `:3734-3747`)

**Muda dias sem par herdado?** O predicado restrito à diferença entre dia do juiz e dia pago exclui esses dias da intervenção direta. Reflexos em totais semanais, DSR e banco precisam ser conferidos [nao verificado].

O Partido exige conferência própria, pois soma trabalhado integral e tem ramo semanal que também consome essa soma. (`app/ponto/motor_calculo_v2.py:3252`, `:3429`, `:3446-3476`)

## 4. D cabe integralmente nos sítios autorizados?

**Não**, preservando os contratos atuais.

A janela classifica cada par contra seus marcos. A duplicação nasce posteriormente, quando o Comercial agrega as bases pelo dia remunerado. (`app/ponto/motor_calculo_v2.py:1715-1737`, `:3625`, `:3701`)

Três alterações aparentemente pequenas seriam insuficientes:

- Trocar o marco geométrico pelo dia pago violaria a L-097, que fixa o marco no dia do turno do juiz. (`app/docs/LEIS.md:117`)
- Zerar toda base herdada poderia excluir minutos necessários para completar uma jornada cujo primeiro par foi parcial. (`app/ponto/motor_calculo_v2.py:3625`, `:3701`)
- Acumular a jornada dentro do clipador duplicaria o cálculo diário existente. (`CLAUDE.md:11-16`)

É necessário ampliar o `!` para alcançar a agregação na origem. (`CLAUDE.md:189-192`)

## 5. A, C, E e F podem pousar sozinhos?

**Não há fundamento para liberar o pouso parcial da t10.** [nao verificado]

O diff compartilhado cria a regressão demonstrada em B. Retira 120 minutos da HE paga sem disponibilizá-los para decisão. D continua pagando 480 minutos na fixture mensal. (`x_3_r_construtor_t10.md:11-12`)

Mesmo restaurando especificamente a guarda da saída desligada, há um contraexemplo de C a conferir:

- Marco às 23h50, saída às 01h30, janela ligada, teto cadastrado de 180 minutos. A cauda tem 100 minutos, abaixo do teto de jornada longa.
- A candidata recorta a base, preserva o trabalhado e pode deixar de emitir o relato necessário à publicação caso a célula de saída esteja fora do raio da grade.

Isso decorre do predicado de aviso da t10 e da exigência de uma célula ou relato para publicar a pendência. (`x_2_diff_t10.txt`, `motor_calculo_v2.py:1950-1957` da candidata, `app/escala/utils.py:660-668`, `:692-696`, `app/ponto/janela_he.py:279-280`, `:355-369`). Execução desse contraexemplo e sua incidência na frota [nao verificado].

O diagnóstico verde de A, C, E e F isoladamente não satisfaz o portão de pouso. O princípio bloqueia regressão criada pela volta, dinheiro errado e dúvida pendente. (`CLAUDE.md:162-174`) [nao verificado]

## 6. Pergunta ao Ronald

Ronald, B e D exigem ampliação do !. (`CLAUDE.md:189-192`)  
Opção 1 — Autoriza mudar o contrato da saída desligada, seus leitores e as agregações Comercial/Partido? Custo de novos REDs, censo e medição de impacto.  
Opção 2 — Mantém o aval literal e estaciona a t10 sem pouso? Custo de adiar a cura dos casos pendentes. [nao verificado]

---

**Conferência:** referências da cópia lida, com os deslocamentos da t10 identificados quando pertinentes. Hash Git da cópia, inteira, impacto em produção e competências exportadas [nao verificado].

## 18/12 08:24 · sessao 8f61de127069 · - · - · origem=Ronald (tmux)

Entre as linhas 825–923, nenhuma obra de produto comprovadamente livre para construção.

- UI-EDITOR-CAL-L7-TEXTO-FIXO ainda existe em `app/templates/escala/folga_calendario_editar.html:48,131,153`. A L7 exige texto proveniente da fonte do juiz (`app/docs/LEIS-UI.md:77`), envolvendo `app/escala/folgas.py:43` e `app/escala/views.py:330`, ambos no x_2.
- RECUSA-DO-ADMIN ainda devolve informação incompleta (`app/ponto/services/ausencia.py:573,756`), mas conflita com x_2 e aguarda outras obras (`app/docs/BACKLOG.md:826`).
- COPIAR-TIPO ainda perde campos (`app/escala/services/cadastro_tipo.py:391`), porém tem zero perdas comprovadas em 11 cópias e está absorvida (`app/docs/BACKLOG.md:828`).
- PENDENCIA-SEM-JUIZ-3 permanece parcialmente aberta (`app/chamados/services/painel.py:316,333`), dependente de QUARENTENA (`app/docs/BACKLOG.md:919-921`).

**JÁ FEITAS:** TELA-6X1 (`app/templates/escala/wizard_tipo_escala.html:263,482`, `app/escala/views_wizard.py:80,108`); UI-EDITOR-CAL-REPETIR-CONFIRMA (`app/templates/escala/folga_calendario_editar.html:124`, `app/templates/core/_dialogo.html:123`); BUG-PAR-F6-EXPORTADO (`app/ponto/janelas.py:102`, `app/ponto/registro_batida.py:208`, `app/chamados/services/validacao.py:689`); UI-VINCULO-MOSTRA-O-CALENDARIO (`app/colaboradores/views.py:311`, `app/templates/colaboradores/partials/painel_vinculo.html:198`); AUSENCIA-EFEITO-PELO-ESTADO (`app/ponto/services/dia_decidido.py:520`, `app/ponto/views.py:2271,2379,2420`); TERMOMETRO-GRAVA-SEM-TRILHA (`app/colaboradores/services/vinculo.py:1094,1102`).

## 18/12 08:24 · sessao 7565203ddcd0 · - · - · origem=Ronald (tmux)

B é um contrato cadastral expresso. A saída desligada impede a publicação tanto na célula atribuída quanto no relato do motor. `app/ponto/janela_he.py:252-253,284,343-344,368-369` e `app/ponto/tests/test_janela_he_saida.py:377-384`.

O t10 rompe esse contrato ao retirar 120 minutos da HE paga sem publicá-los como pendência. A perda alcança o retrato lavrado, a Gestão de HE e o portão de exportação. `app/ponto/services/espelho.py:746-762,810`, `app/ponto/services/he_pendente_lavrado.py:71,96-115`, `app/folha/porta_export.py:556,717-727`.

Mesmo restaurando a guarda da saída desligada, C pode ocultar pendência quando a cauda excede o raio da grade, mas fica abaixo do teto de saída cadastrado e do teto de jornada longa. O leitor também conserva uma única ponta por sentido, podendo descartar a segunda cauda de um dia com dois pares. `app/escala/utils.py:660-668,692-696`, `app/ponto/turnos.py:73-91`, `app/ponto/janela_he.py:397-410`, diff x_2, `motor_calculo_v2.py:1950-1957`. Execução desses casos adicionais [nao verificado].

## 18/12 08:23 · sessao c9b5b64daf05 · - · - · origem=Ronald (tmux)

- **D permanece vermelho.** O Comercial agrega 480 + 480 na mesma data remunerada, zera a HE individual e recalcula 960 − 480 = 480 min de HE, distribuídos em 120 HE50 e 360 HE100. `app/ponto/motor_calculo_v2.py:3619-3633,3676-3715`, `x_3_r_construtor_t10.md`, teste D mensal.
- A cura começa no acumulador da base por dia e no limite diário, `app/ponto/motor_calculo_v2.py:3625,3701` (candidata `:3636,:3712`). Com janela vigente e decisão não autorizada, limitar a base herdada ao saldo da jornada ainda disponível. Preservar a autorização, a dobra e os demais dias. Os 480 min excedentes também precisam da testemunha e do recorte correspondente da base para evitar crédito indevido em banco e divergência com o oráculo. `app/ponto/motor_calculo_v2.py:1976-1992,3734-3747`, `app/ponto/calculador/alimentacao.py:169-175`.
- **Não existe cura integral apenas nos sítios nomeados**, preservando a lei e os contratos atuais. A L-097 manda situar o marco no dia do juiz. A janela trabalha por par e o Comercial recalcula a HE sobre a soma diária. Transferir o marco para a véspera alteraria essa autoridade, enquanto acumular a jornada nos clipadores duplicaria o juiz diário. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1715-1737,2659-2691,2742-2744,3625,3701`, `CLAUDE.md:11-16,31-32,189-192`.
- O Partido soma trabalhado integral e dispõe de classificação semanal que pula o limite diário. Uma alteração exclusivamente nas rubricas diárias deixaria esse caminho vivo. `app/ponto/motor_calculo_v2.py:3250-3252,3405-3429,3446-3476`.
- Col879 tem 1.767 min na sonda, enquanto a fixture tem 1.707 min. A passagem do caso real pelo Comercial permanece [nao verificado]. A fábrica distingue geometria (`tipo_base`) de ciclo, inclusive redirecionando partidos contínuos que cruzam a meia-noite ao `Motor12x36ComEscala`. `x_1_sonda.jsonl:1` conforme x5 fornecido, `app/ponto/motor_calculo_v2.py:3928-3994`.

## 18/12 08:23 · sessao a05110465aa4 · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: examinar a fila a partir da linha 825 | onde: app/docs/BACKLOG.md:824

**Nenhuma candidata livre entre as linhas 739 e 824.**

- HJ-091-REJEITADA-SOBREVIVE-A-JANELA: defeito potencial persiste. A exclusão por FK ignora o estado da ausência. São 18 colaboradores candidatos, zero sequências provadas. Preservar rejeição exige lei. `app/ponto/services/ausencia.py:1641`, `app/ferias/services.py:742`, `app/docs/BACKLOG.md:743`.
- CAL09-FILA: chaves sem consumidor de produção e comentário antigo. Impacto de produto [nao verificado]. `app/colaboradores/services/calendario.py:855`, `app/templates/colaboradores/partials/_calendario_grade.html:126`.
- FRAC5-MINIMO-5 aguarda corte Ronald. `app/docs/BACKLOG.md:799`.
- RC1-4, RC1-6 e JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO cruzam arquivos em voo, conforme x_2 e `app/docs/BACKLOG.md:801`, `app/docs/BACKLOG.md:803`, `app/docs/BACKLOG.md:784`.

**JA FEITAS:** LEI-DESLIGADO-NAO-TRAVA (`app/folha/export.py:1341`); RC1-3-FRACAO-14, texto (`app/templates/ferias/agendar.html:10`); LANCAR-AUSENCIA-AFASTA-DESLIGADO (`app/ponto/views.py:2610`, `app/ponto/views.py:2637`, `app/colaboradores/services/colaborador.py:67`); O-OUTBOX (`app/ponto/portas/celula.py:1499`, `app/chamados/reconciliador.py:1545`, `app/config/crons.py:429`); CONTRATO-20-LASTRO-E-ORFAS (`app/config/crons.py:781`, `app/config/crons.py:1662`).

PARIDADE-ABSOLVIDAS-168 tem comando de devolução pela porta (`app/chamados/management/commands/bug_par_103.py:53`, `app/chamados/management/commands/bug_par_103.py:106`). A execução efetiva do passivo permanece [nao verificado].

## 18/12 08:19 · sessao 3ef99ca23570 · MOTOR-LE-O-TURNO · construtor · origem=Code

**PAREI: ! MOTOR-LE-O-TURNO — t10**

A candidata está parcial. Dois bloqueios exigem ampliação do aval:

- **B:** HE paga zerada, mas o leitor descarta a pendência de 120 minutos com a janela de saída desligada (`app/ponto/janela_he.py:375`).
- **D:** a classificação mensal do Comercial ainda gera 120 min de HE50 e 360 min de HE100 na linha herdada (`app/ponto/motor_calculo_v2.py:3636`, `:3712`).

A herança de seis horas foi preservada (`app/ponto/motor_calculo_v2.py:2702`).

### Resultado diagnóstico

| Execução | Resultado |
|---|---|
| BASE | 10 falhas por asserção, controles E/F verdes |
| Candidata | 9 testes verdes, 2 vermelhos | [nao verificado]
| Mutantes | 16 falhas por asserção |
| Selos vizinhos | Bloqueados pela ausência de Django |

Evidências e diffs nomeados em [r.md](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:47).

Os mutantes restauram o pagamento automático pela L-084, as pontas cruas, o corte do trabalhado, a ausência do aviso, a base crua após a meia-noite, a autorização de D+1 sobre D e a alteração indevida do feriado. Também exercitam a propagação do dia remunerado, a pendência e a vigência. [Lista completa](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:121).

A proibição de `git commit` foi respeitada. Os hashes dos arquivos e a linha LEI-AKITA estão registrados em [r.md](/home/ronald/wt-codex-motor-le-o-turno-080141/app/r.md:26). [nao verificado]

**Certificação pelo Code e impacto em produção:** [nao verificado].

## 18/12 08:01 · sessao 17a838f9bc1c · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: localizar saída individualizada já existente da rodada 4, se houver [nao verificado] | onde: x_1_saida_rodada4.txt:3

**Bloqueio:** falta a chave individual `(competência, PK do colaborador)` nos objetos `2026-10.r4_residuo` e `2026-12.r4_residuo`. O JSON apresenta contagens, minutos e atributos agregados, sem identificação individual dos colaboradores ou respectivas empresas. (`x_1:3`)

| Comp. | ID do colaborador | Empresa | Minutos absolutos por campo (agregados) | Atributos presentes | Causa |
|---|---|---|---|---|---|
| 2026-10 — 13 FN (`x_1:3`) | [nao verificado] | [nao verificado] | `horas_trabalhadas`: 1.565,4 · `minutos_abonados`: 1.014 · `saldo_banco_horas`: 610,2 · `horas_saida_antecipada`: 570,6 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`: 236,4 cada · `horas_atraso`: 60,6 · `horas_intra_indenizada`: 60 · `horas_noturnas`: 0,6 | `regua_classe_do_vinculo_alterada`: 9 · `foto_de_vinculo_fora_dos_campos_comparados`: 9 · `ramo_executado_pontualidade_no_motor_comercial`: 9 · demais conforme contagens em `atributos_dos_falsos_negativos` | em aberto |
| 2026-12 — 4 FN (`x_1:3`) | [nao verificado] | [nao verificado] | `horas_trabalhadas`: 3.259,2 · `horas_intra_indenizada`: 14,4 | `regua_classe_do_vinculo_alterada`: 4 · `foto_de_vinculo_fora_dos_campos_comparados`: 4 · `ramo_executado_folga_trabalhada_sem_marco_da_janela`: 3 · `jornada_fechada_ate_4h_sem_pausa_batida`: 2 · demais conforme contagens em `atributos_dos_falsos_negativos` | em aberto |

**Conferência dos totais**

| Comp. | FN confirmados | Individualizados | Pendentes de identificação |
|---|---:|---:|---:|
| 10 (`x_1:3`) | 13 | 0 | 13 |
| 12 (`x_1:3`) | 4 | 0 | 4 |
| **Total** | **17** | **0** | **17** |

Os totais fecham quantitativamente. A lista individual ao DP permanece inviável com os anexos fornecidos, pois faltam as PKs e a associação dos minutos e atributos a cada pessoa-competência. (`x_1:3`, `x_2_le_estrat_4.md:8`, `x_2_le_estrat_4.md:10`)

## 18/12 08:00 · sessao aae67f435681 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: registrar os DESENHOS, ensaiar os dois pousos e despachar a opcao A ao Codex construtor | onde: .claude/skills/paradas-e-avais/SKILL.md:35

## (1) UI-SETAS-CLASSE — verde [nao verificado]

- **Solta o B3.** A linha literal `DESENHO` satisfaz o reconhecedor quanto à obra, à lei `juiz unico`, à pergunta e ao sítio existente. Deve entrar no topo do RELATO, com a parada marcada RESPONDIDA. (`bin/disjuntor.py:1122-1145`, `.claude/skills/paradas-e-avais/SKILL.md:35-38`)
- O juiz `destino_volta` existe, está declarado e recebe o Referer quando solicitado, submetendo-o à validação. A tag `voltar` consulta esse juiz. (`app/core/respostas.py:80-93`, `app/core/juizes.py:763-764`, `app/core/templatetags/nav_extras.py:41-45`, `app/docs/CORTES.md:689`)
- A explicação sobre a reprovação anterior ao CLEAR é compatível com a leitura dos verificadores da sessão pelo disjuntor. A cura efetiva de s4 a s11 permanece [nao verificado]. (`bin/disjuntor.py:1436-1454`)

## (2) PORTA-DO-EXPORT-SEM-BECO — verde [nao verificado]

- **Solta o B3 pelo DESENHO do Ronald.** A aprovação automática de árvore anteriormente reprovada sofre veto, enquanto a liberação literal por DESENHO dispensa a vinculação à árvore. (`bin/disjuntor.py:1595-1604`, `bin/disjuntor.py:1993-2013`)
- O sítio `app/docs/LEIS.md:117` existe. Seu item 2 ainda contém a redação anterior. O corte posterior determina expressamente a retenção exclusiva do colaborador com HE acima do limite e sem decisão. A emenda F8 deve entrar com o pouso. (`app/docs/CORTES.md:703`, `app/docs/BACKLOG.md:2513`)
- Os juízes indicados pelo corte existem. `classificar_export` decide a entrada no TXT e `dias_acima_do_limite_sem_decisao` identifica os dias pendentes. (`app/folha/export.py:876-885`, `app/folha/porta_export.py:205-239`)
- Aprovação c9b, identidade da árvore e os 18 dias retidos constam do dado fornecido [nao verificado].

### Rito de pouso dos itens (1) e (2) [nao verificado]

- Registrar as liberações no topo, observando a condição de linha nova e posterior ao disparo. A soltura efetiva do estado do B3 permanece [nao verificado]. (`bin/disjuntor.py:1993-2013`)
- Ensaiar sobre a main, resolver conflitos e certificar a árvore resultante pela inteira do pouso, com comparação antes do commit. (`.claude/skills/raias-e-pouso/SKILL.md:18-19`, `:41-50`, `.claude/skills/suite-e-pistas/SKILL.md:18`)
- Fazer o opus final da UI-SETAS após a inteira, por ser mão única segundo o escopo informado em `folha/`. (`CLAUDE.md:159-174`, `.claude/skills/cura-e-selos/SKILL.md:50-57`)
- Exigir `APROVA-DIFF` se o diff final alcançar caminhos guardados ou a pétrea. A incidência concreta depende dos diffs das duas raias [nao verificado]. (`bin/disjuntor.py:2567`, `:2578-2590`, `CLAUDE.md:301-307`)
- Cumprir o smoke de clique do Ronald nas duas cascas quando incidente a L-072, e registrar o smoke após o deploy. (`app/docs/LEIS.md:101`, `.claude/skills/front-ui/SKILL.md:15-16`, `.claude/skills/raias-e-pouso/SKILL.md:74-77`)

## (3) MOTOR-LE-O-TURNO — verde para a opção A [nao verificado]

O `!` é explícito e cobre os três sítios nomeados. A opção A cumpre a L-097 e o corte que transforma jornada longa em aviso. O novo aval autoriza a intervenção no motor dentro desse escopo. (`CLAUDE.md:119`, `:189-192`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:710`)

**Cura mínima por sítio**

| Sítio | O que deve fazer |
|---|---|
| `app/ponto/motor_calculo_v2.py:1748-1758` | Impedir que a saída da janela pela L-084 transforme jornada longa em HE automática. Preservar trabalhado, dispensa de penalidade de pontualidade e aviso CADASTRO x REALIDADE. Conferir também a saída equivalente em `:1790-1813`. |
| `app/ponto/motor_calculo_v2.py:1927-1934` | Impedir o escape das pontas cruas pela janela de saída desligada e assegurar que a autorização corresponda ao dia da jornada efetivamente remunerada. Preservar as decisões válidas e a vigência do cadastro. |
| `app/ponto/janela_he.py:173-191` | Preservar a saída real após a meia-noite para trabalhado e noturno, classificando como pendente a HE excedente sem decisão. A base da HE precisa respeitar essa separação no chamador (`app/ponto/motor_calculo_v2.py:1944-1948`, `:1975-1992`). |

A cura cabe na MENOS-E-MAIS mediante correção dos caminhos existentes da janela, aproveitando a base de HE, as decisões e os avisos existentes. (`CLAUDE.md:175-180`, `app/ponto/motor_calculo_v2.py:1825-1837`, `:1975-1992`)

**Alcance sobre as causas de x_4**

| Causa informada [nao verificado] | Alcance da opção A |
|---|---|
| L-084 — col988, 1.185,43 min | Coberta pelo caminho `motor_calculo_v2.py:1746-1758`. |
| RAMO2 (b) — col924 e col934, 1.443,51 min | Coberta pela separação de trabalhado e HE em `janela_he.py:183-191` e `motor_calculo_v2.py:1944-1948`. |
| DecisaoHE — col879, 747 min | Coberta pelo objetivo do aval, com ressalva obrigatória sobre o dia da decisão. |
| Dobra de feriado — col129, 1.296 min | Fora da cura. A L-097 tem emenda expressa para pagamento direto do feriado pelo ciclo. (`app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1037`, `:2002-2016`) |

**Ressalva do col879:** a janela consulta a decisão pelo dia do juiz, enquanto o cálculo mensal pode mudar o dia remunerado pela herança de até seis horas. O RED precisa provar a coerência entre autorização e dia remunerado. Corrigir apenas os retornos das pontas cruas pode deixar essa causa viva. Se a cura exigir ampliar o escopo para a herança do dia, cabe delimitar o `!`. (`app/ponto/motor_calculo_v2.py:1719`, `:1837`, `:2663-2691`, `:2742-2744`, `CLAUDE.md:189-192`, `app/docs/BACKLOG.md:2538`)

A sonda informa zero minutos pela causa janela desligada. Os minutos de x_4 são simulados e sua condição de minutos efetivamente novos permanece [nao verificado].

**Quem constrói:** Codex construtor, em cópia própria, com RED, mutantes, verificação, inteira e opus final independente. O motor saiu expressamente dos proibidos do wrapper. Eventual correção de `app/config/crons.py` pertence ao opus. (`CLAUDE.md:278-284`, `:293-307`, `bin/codex_pergunta.sh:270-292`, `app/docs/LEIS.md:149`)

A opção B é incompatível com o princípio que bloqueia pouso com dinheiro errado. (`CLAUDE.md:162-167`) [nao verificado]

## (4) FOLHA-ESTRATIFICA — verde [nao verificado]

O corte literal novo autoriza encerrar a investigação com os 17 resíduos explicitamente registrados. A L-117 reconhece a autoridade do corte do Ronald, e o rito do LAÇO admite decisão dele sobre o escopo. (`app/docs/LEIS.md:140`, `CLAUDE.md:204-210`, `app/docs/CORTES.md:706`)

- **L-099:** os resíduos devem permanecer identificados como causa em aberto. As causas conhecidas conservam suas respectivas donas. (`app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2619`)
- **L-117:** a decisão é do Ronald e resolve a lacuna deixada pelo aval anterior, que mandava investigar os 17 FN. (`app/docs/PROMPTS.md:3982`, `app/docs/LEIS.md:140`)
- **Dinheiro:** encaminhar a lista ao DP atende ao destino previsto. A competência 09 segue guardada e qualquer alteração nela exige `!`. (`app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-45`, `CLAUDE.md:189`)

O encerramento deve registrar os 17 FN históricos, seus minutos, a causa incompleta e o controle da 09 indeterminado. A dispensa do PRONTO anterior de FP/FN zero decorre deste corte específico. (`app/docs/CORTES.md:713`, `app/docs/LEIS.md:140`) Os números da R4, a perda da fotografia histórica e a entrega efetiva da lista ao DP permanecem [nao verificado].

**Correção de referência:** nesta cópia, TETO-VIRA-AVISO-1712-1805 está em `app/docs/CORTES.md:710`.

## 18/12 07:37 · sessao bec68e0ce0e9 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

Entregue em [app/r.md](./r.md:1).

- Caso (j) atualizado para `lampadas.[].hora`, preservando ambas as condições (`bin/tests/test_leitores_de_chave.sh:112-121`).
- Bateria completa **verde**, rc 0 em 139 segundos. [nao verificado]
- **DG = `[]`, DL = `1`** (`app/r.md:33`).
- Os dois mutantes falharam como esperado, ao remover a leitura de `hora` e ao introduzir a leitura de `entrada` (`app/r.md:18-19`).

Sem commit. Certificação pelo Code e opus verificador [nao verificado]. [nao verificado]

_4128 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
