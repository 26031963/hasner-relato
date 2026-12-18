# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 15:36** · publicado em **18/12/2026 15:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 15:36 · sessao aeba72bdb707 · ORFAS-VOLTOU · censo · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a sonda do complemento antes do construtor da fatia 2 | onde: app/chamados/reconciliador.py:1842

## 1. Universo

O contador do vigia exige simultaneamente quatro condições de `PerguntaDisputa`.

- Destino nulo.
- Disputa aberta.
- Materialização nula.
- Motivo pertencente a `MOTIVOS_DO_DIA_SEM_FECHAR`.

A definição está em `app/chamados/reconciliador.py:1842-1863`. O contador efetivamente publicado utiliza essa função em `app/chamados/management/commands/reconciliar_chamados.py:113-114`.

O complemento deve ser partido pela seguinte precedência, escolhida para que cada pergunta entre exatamente uma vez.

| Classe de exclusão | Pode conter pergunta ainda exigível? | Fundamento |
|---|---|---|
| Disputa fechada | Sim | O fio administrativo admite perguntas vivas de disputas fechadas. `app/chamados/services/fio.py:323-345` |
| Materializada | Sim | A resposta pode vencer o carimbo e o juiz pode reconhecer materialização sem lastro. `app/chamados/juizes.py:1656-1732` |
| Destino vivo | Sim | A existência do destino não garante formulário de validação. `app/chamados/services/fio.py:405-445` |
| Destino terminal | Sim | C6 pode conservar a pergunta viva, embora a consulta de formulários exclua chamados terminais. `app/chamados/juizes.py:1633-1732`, `app/chamados/services/fio.py:415-417` |
| Motivo fora do conjunto | Sim | O conjunto reatável contém somente quatro motivos. A publicação no app lê C6 e a resposta. `app/chamados/models.py:4659`, `app/chamados/services/pergunta_no_app.py:48-80,107-119` |

**Nenhuma dessas cinco classes constitui, por si, encerramento da pergunta.** Quem resolve a vitalidade é C6, que reconhece validação, vias terminais, concordância com a luz e materialização efetiva. C7 ainda protege respostas sem veredito. `app/chamados/juizes.py:1633-1732`, `app/chamados/models.py:2082-2146`.

A tranca é reversível e deve aparecer como classe própria, inclusive quando a competência ainda não foi entregue. `app/chamados/juizes.py:1130-1142`.

O dado fornecido mede 4.762 perguntas **dentro** do contador. A quantidade de falsos negativos no complemento permanece [nao verificado].

## 2. Sonda

A sonda conserva o contador oficial, mede todo o seu complemento e usa `q_vivas()` como pré-filtro de contenção do C6. Preserva também as perguntas sem carimbo que ainda podem estar trancadas ou sem veredito. `app/chamados/models.py:2082-2146,4231-4280`.

Há uma adaptação necessária para conversas. Elas possuem data civil de emissão, mas nenhum dia de turno. Para respondidas desse grupo, a sonda consulta diretamente o leitor do cartão e a mesma guarda do formulário utilizada por `alvos_disponiveis_no_fio`. `app/chamados/juizes.py:351`, `app/chamados/services/fio.py:380-445,448-602`.

```python
# ORFAS-VOLTOU — complemento do contador.
# Django shell, SELECT, PostgreSQL READ ONLY.
# Derivada de x_1. Nenhum identificador ou texto na saida.

from collections import defaultdict
from itertools import groupby
import logging

from django.db import connection, transaction
from django.db.models import Exists, OuterRef, Q
from django.utils import timezone

from chamados import reconciliador as R
from chamados import juizes as J
from chamados.catalogo.motor import VIVOS, TERMINAIS
from chamados.models import (
    DisputaSupervisao as DS,
    PerguntaDisputa as PD,
    DecisaoPergunta as DP,
    MOTIVOS_DO_DIA_SEM_FECHAR,
)
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.fio import (
    chamado_que_lista,
    alvos_disponiveis_no_fio,
    montar_chamados_fio,
    pode_validar_pergunta_no_fio,
)
from chamados.services.apresentacao_resposta import RespostaParaTela
from chamados.services.tarefa_do_dia import (
    carga_da_tarefa,
    tarefa_do_dia,
    porta_da_tarefa,
)
from chamados.services.carga_pergunta_viva import carga_da_vida
from chamados.services.vigia_fio import (
    ListaDoAdmin,
    dono_fora_do_fio,
    competencia_do_dia_entregue,
)
from core.observ import engolidos
from escala.models import CelulaDia


class FalhaInternaDeLeitura(Exception):
    pass


def executar():
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    lista = ListaDoAdmin(hoje, agora=agora)
    memo_comp = {}

    identidades = {}
    causas = {}
    vigia_ids = set()
    fora_ids = set()
    particao = {}
    medidas = defaultdict(set)

    def numeros(ids):
        pares = [identidades[pk] for pk in ids]
        return {
            "perguntas": len(ids),
            "colaboradores": len({cid for cid, _ in pares}),
            "dias": len({(cid, dia) for cid, dia in pares if dia}),
        }

    def conta(pk, estado, classe, detalhe=()):
        if pk in particao:
            raise RuntimeError("pergunta_repetida")
        chave = (causas[pk], estado, classe, detalhe)
        particao[pk] = chave
        medidas[chave].add(pk)

    def causa_exclusao(destino, status, fechada, materializada, motivo):
        # Particao do complemento; nao julga vitalidade.
        if fechada is not None:
            return "disputa_fechada"
        if materializada is not None:
            return "materializada"
        if destino is not None:
            if status in VIVOS:
                return "destino_vivo"
            if status in TERMINAIS:
                return "destino_terminal"
            return "destino_status_desconhecido"
        if motivo not in MOTIVOS_DO_DIA_SEM_FECHAR:
            return "motivo_fora"
        raise RuntimeError("complemento_inconsistente")

    # Autoridade do contador, sem reproduzir seu filtro.
    # app/chamados/reconciliador.py:1842-1863
    base = PD.objects.annotate(
        no_vigia=Exists(
            R.perguntas_orfas_reatavies(
                OuterRef("disputa__colaborador_id")
            ).filter(pk=OuterRef("pk"))
        )
    ).order_by()

    # Leitura leve de todo o acervo para conferir a particao.
    linhas = base.values_list(
        "pk",
        "disputa__colaborador_id",
        "data_evento",
        "chamado_destino_id",
        "chamado_destino__status_local",
        "disputa__fechada_em",
        "materializada_em",
        "motivo",
        "no_vigia",
    )

    for linha in linhas.iterator(chunk_size=2000):
        pk, cid, dia, dest, status, fechada, mat, motivo, no_vigia = linha
        identidades[pk] = (cid, dia)

        if no_vigia:
            vigia_ids.add(pk)
        else:
            fora_ids.add(pk)
            causas[pk] = causa_exclusao(
                dest, status, fechada, mat, motivo
            )

    # Face SQL oficial, mais o estoque sem veredito materializado
    # e sem validacao vigente.
    # app/chamados/models.py:2082-2146,4225-4280
    candidatas = (
        base.filter(no_vigia=False)
        .filter(
            PD.q_vivas()
            | (
                Q(materializada_em__isnull=True)
                & PD.q_nao_validada_pelo_ato()
            )
        )
        .select_related(
            "disputa__colaborador__empresa",
            "disputa__chamado",
            "chamado_destino",
            "celula",
        )
        .prefetch_related("decisoes")
        .order_by("disputa__colaborador_id", "pk")
    )

    lidas = set()

    for cid, grupo in groupby(
        candidatas.iterator(chunk_size=512),
        key=lambda p: p.disputa.colaborador_id,
    ):
        ps = list(grupo)
        colab = ps[0].disputa.colaborador

        ps = list(J.um_colaborador_por_identidade(
            ps, {cid: colab}
        ))

        lidas.update(p.pk for p in ps)

        # Dia do turno pela autoridade; conversa nao tem turno.
        # app/chamados/juizes.py:351
        dia_por_pk = {
            p.pk: J._dia_de_turno_da_pergunta(p) for p in ps
        }

        fatos = [p for p in ps if dia_por_pk[p.pk] is not None]
        dias = sorted({dia_por_pk[p.pk] for p in fatos})

        carga = (
            carga_da_tarefa([colab], dias[0], dias[-1], agora)
            if dias else None
        )
        vida = carga_da_vida(carga, fatos) if dias else None

        ativos = []
        estados = {}
        respostas = {}

        # Tranca e C6 pelas autoridades, com alimentacao em lote.
        # app/chamados/juizes.py:974,1346,1633
        with J.tranca_da_consulta(ps):
            sem_veredito = {
                p.pk for p in DS.sem_veredito_entre(
                    ps, agora=agora
                )
            }

            for p in ps:
                lido = DP.composta(p)
                respostas[p.pk] = J.pergunta_respondida(lido)

                viva = J.pergunta_viva(
                    p,
                    agora=agora,
                    carga=vida if dia_por_pk[p.pk] else None,
                )

                if viva:
                    estado = "viva"
                elif p.pk in sem_veredito:
                    estado = "resposta_sem_veredito_C7"
                elif lido.validada_em is not None:
                    conta(p.pk, "validada", "encerrada_C6")
                    continue
                elif J.dia_da_pergunta_trancado(p):
                    estado = (
                        "trancada_sem_carimbo"
                        if lido.materializada_em is None
                        else "trancada_com_carimbo"
                    )
                else:
                    conta(p.pk, "morta", "encerrada_C6")
                    continue

                estados[p.pk] = (
                    estado,
                    "respondida" if respostas[p.pk] else "muda",
                )
                ativos.append(p)

        if not ativos:
            continue

        # Porta propria do colaborador: exatamente x_1.
        # app/chamados/services/pergunta_no_app.py:70-119
        app_ids = {
            p.pk for p in consulta_do_app(
                colab, agora=agora
            )["pendentes"]
        }

        # Porta propria do administrador: chave dia + pergunta.
        # app/chamados/services/fio.py:405-445
        consultas = []

        for p in ativos:
            dia = dia_por_pk[p.pk]
            chamado_id = chamado_que_lista(p)

            if dia and chamado_id is not None and respostas[p.pk]:
                consultas.append((
                    (dia, p.pk),
                    {
                        "colab_id": cid,
                        "chamado_id": chamado_id,
                        "pergunta_id": p.pk,
                    },
                    "validar",
                ))

        formularios = alvos_disponiveis_no_fio(
            cid, consultas, agora=agora
        ) if consultas else {}

        validaveis = {
            chave[1]
            for chave, (_ch, tem_formulario) in formularios.items()
            if tem_formulario
        }

        # Conversa/legado sem dia de turno: a autoridade de alvos
        # exige uma data. Le o proprio cartao e o mesmo guarda
        # de formulario, sem fabricar uma data de fato.
        # app/chamados/services/fio.py:380-387,448-602
        sem_turno = {
            p.pk for p in ativos
            if dia_por_pk[p.pk] is None
            and respostas[p.pk]
            and estados[p.pk][0] == "viva"
        }

        if sem_turno:
            for ch in montar_chamados_fio(colab):
                if ch.status_local in TERMINAIS or not ch.disputa_obj:
                    continue
                for q in ch.perguntas_disputa:
                    if q.pk in sem_turno and pode_validar_pergunta_no_fio(
                        q, RespostaParaTela(q), q.estado_aplicacao
                    ):
                        validaveis.add(q.pk)

        residual = [
            p for p in ativos
            if p.pk not in app_ids and p.pk not in validaveis
        ]
        dias_residuais = {
            dia_por_pk[p.pk] for p in residual
            if dia_por_pk[p.pk] is not None
        }

        # DIA INTEIRO: todas as perguntas, inclusive as ja
        # validadas, materializadas e pertencentes ao vigia.
        # Inclui tambem as perguntas datadas sem FK de celula.
        # app/chamados/services/vigia_fio.py:252-279,616-620
        todas = defaultdict(dict)

        if dias_residuais:
            celulas = dict(CelulaDia.objects.filter(
                colaborador=colab, data__in=dias_residuais
            ).values_list("pk", "data"))

            qs = PD.objects.filter(
                Q(celula_id__in=celulas)
                | Q(
                    disputa__colaborador=colab,
                    data_evento__in=dias_residuais,
                    conversa=False,
                )
            ).select_related(
                "disputa", "celula", "chamado_destino"
            ).prefetch_related("decisoes")

            for q in J.um_colaborador_por_identidade(qs, {cid: colab}):
                dia_q = J._dia_de_turno_da_pergunta(q)
                if dia_q in dias_residuais:
                    todas[dia_q][q.pk] = q
                if q.celula_id in celulas:
                    todas[celulas[q.celula_id]][q.pk] = q

        por_dia = {}

        for dia in sorted(dias_residuais):
            pt = porta_da_tarefa(
                tarefa_do_dia(colab, dia, agora, carga=carga)
            ) or {}

            no_dia = lista.dia_na_lista(cid, dia.isoformat())

            balde, _papel = dono_fora_do_fio(
                colab,
                dia,
                list(todas[dia].values()),
                lista,
                com_papel=True,
            )

            if no_dia is None:
                raise FalhaInternaDeLeitura("lista_sem_resposta")

            if not no_dia[0]:
                dono = "fora_da_lista"
            elif no_dia[1] in ("BATIDA", "CADASTRO", "ESTRUTURA"):
                dono = no_dia[1]
            elif no_dia[1] is None:
                dono = "lista_sem_dono"
            else:
                dono = "lista_dono_desconhecido"

            por_dia[dia] = (
                pt.get("rota"),
                bool(pt.get("nao_sei")),
                dono,
                balde,
            )

        for p in ativos:
            pk = p.pk
            dia = dia_por_pk[pk]
            estado, resp = estados[pk]

            entregue = competencia_do_dia_entregue(
                dia, colab.empresa, memo_comp
            )
            comp = (
                "sem_dia" if entregue is None
                else "entregue" if entregue
                else "aberta"
            )

            if pk in app_ids or pk in validaveis:
                classe = (
                    "app_e_validacao"
                    if pk in app_ids and pk in validaveis
                    else "app" if pk in app_ids
                    else "validacao"
                )
                conta(pk, estado, classe, (comp, resp))
                continue

            if dia is None:
                conta(
                    pk, estado, "sem_porta_sem_dia_de_turno",
                    (comp, resp)
                )
                continue

            rota, nao_sei, dono, balde = por_dia[dia]

            # Rotulos das respostas das autoridades.
            # A rota do dia nao prova alcance da pergunta.
            if rota:
                classe = "sem_porta_propria_com_porta_do_dia"
            elif dono in ("BATIDA", "CADASTRO"):
                classe = "sem_porta_propria_dono_admin_na_lista"
            elif dono == "ESTRUTURA":
                classe = "sem_porta_propria_dono_sistema_na_lista"
            elif balde in ("aguarda_decisao_de_ausencia", "pauta_dp"):
                classe = "sem_porta_propria_outra_mesa"
            elif nao_sei or dono == "lista_dono_desconhecido":
                classe = "alcance_indeterminado"
            elif comp == "entregue":
                classe = "entregue_sem_dono_publicado"
            elif estado == "trancada_sem_carimbo":
                classe = "passivo_trancado_sem_dono"
            elif estado == "trancada_com_carimbo":
                classe = "trancada_carimbada_sem_dono"
            else:
                classe = "falso_negativo"

            conta(
                pk, estado, classe,
                (comp, resp, rota or "sem_rota", dono,
                 balde or "sem_balde"),
            )

    # Fora do pre-filtro oficial de vida e do estoque nao
    # materializado/nao validado. Encerramento de leitura.
    for pk in fora_ids - lidas:
        conta(pk, "fora_da_face_viva", "encerrada_C6")

    # Conferencia independente de disjuncao e cobertura.
    soma = sum(len(ids) for ids in medidas.values())
    if (
        set(particao) != fora_ids
        or soma != len(fora_ids)
        or vigia_ids.intersection(fora_ids)
        or len(vigia_ids) + len(fora_ids) != len(identidades)
    ):
        raise RuntimeError("particao_inconsistente")

    # Observacoes internas que as autoridades registraram
    # como falhas de leitura nao podem virar falsos negativos.
    if engolidos()["total"] != engolidos_antes:
        raise FalhaInternaDeLeitura("autoridade_registrou_falha")

    if connection.needs_rollback:
        raise FalhaInternaDeLeitura("transacao_marcada_para_rollback")

    for chave, ids in sorted(
        medidas.items(), key=lambda item: repr(item[0])
    ):
        print("PARTICAO", chave, numeros(ids))

    por_classe = defaultdict(set)
    por_causa = defaultdict(set)

    for pk, (causa, estado, classe, detalhe) in particao.items():
        por_classe[classe].add(pk)
        por_causa[causa].add(pk)

    for classe, ids in sorted(por_classe.items()):
        print("TOTAL_CLASSE", classe, numeros(ids))

    for causa, ids in sorted(por_causa.items()):
        print("TOTAL_CAUSA", causa, numeros(ids))

    print("RESULTADO_FALSO_NEGATIVO",
          numeros(por_classe["falso_negativo"]))

    print("RESULTADO_PASSIVO_TRANCADO_SEM_DONO",
          numeros(por_classe["passivo_trancado_sem_dono"]))

    print("UNIVERSO_COMPLEMENTO", numeros(fora_ids))
    print("CONTADOR_VIGIA", numeros(vigia_ids))
    print("INTERSECAO", numeros(fora_ids & vigia_ids))
    print("CONFERENCIA_PARTICAO_OK", numeros(set(particao)))
    print("TOTAL_ACERVO", numeros(set(identidades)))


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    engolidos_antes = engolidos()["total"]

    if connection.in_atomic_block:
        raise RuntimeError("transacao_externa_ativa")

    if connection.vendor != "postgresql":
        raise RuntimeError("conexao_nao_postgresql")

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
        executar()

except Exception as exc:
    print("ERRO", type(exc).__name__)

else:
    print("FIM")

finally:
    logging.disable(nivel_anterior)
```

**Volume estimado.** O acervo inteiro passa por uma leitura estreita. A carga completa concentra-se nas candidatas do juiz. Há uma consulta do app, um lote de formulários e uma carga da tarefa por colaborador candidato, com consultas administrativas residuais por dia distinto. A lista é carregada uma vez na rodada. `app/chamados/services/pergunta_no_app.py:48-80`, `app/chamados/services/fio.py:405-445`, `app/chamados/services/tarefa_do_dia.py:542-600`, `app/chamados/services/vigia_fio.py:166-248`.

Como referência de ordem de grandeza, houve 13.910 emissões em 30 dias numa medida histórica registrada em `app/docs/RELATO-ARQUIVO.md:45107`. O volume atual, a amplitude das janelas e o tempo de execução da nova sonda estão [nao verificado].

## 3. Como ler a saída

- **`RESULTADO_FALSO_NEGATIVO`** — pergunta viva ou resposta sem veredito, em competência aberta, sem porta própria, sem porta publicada do dia e sem dono reconhecido pelas autoridades da lista e das outras mesas. É o falso negativo confirmado pelo critério de alcance solicitado. `app/chamados/models.py:2082-2146`, `app/chamados/services/vigia_fio.py:210-279`.

- **`RESULTADO_PASSIVO_TRANCADO_SEM_DONO`** — complemento adicional que

[truncado em 20000 de 25202 caracteres]

## 18/12 15:33 · sessao e5819505d729 · INVENTARIO-PELA-REGRA · censo · origem=Code

RESUMO: bloqueia 1 | proximo: rodar sonda FOLGA e registrar impossibilidade de censo retroativo da P14 | onde: app/chamados/services/validacao.py:177, app/colaboradores/services/calendario.py:892.

## 1. P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO

**JÁ FAZ? Não.**

- `validar_pergunta` recebe a confirmação booleana e prossegue sem exigir motivo escrito quando o juiz retorna implausibilidade. `app/chamados/services/validacao.py:705-707,794-809`.
- O carimbo grava autor, instante e resposta validada. O registro `val_perg_disp` também omite o resultado do juiz, a confirmação e o motivo. `app/chamados/services/validacao.py:172-180,872-875`.

Portas conferidas:

| Porta | Permissão e confirmação |
|---|---|
| Detalhe do chamado | Gestor e permissão contextual antes da validação. `app/chamados/views.py:388-394,455,516`. |
| Fio e modal | Gestor na view, `pode_agir_chamado` antes da ação. `app/chamados/views.py:697,907`, `app/chamados/services/fio.py:826,882`. |
| Declaração em texto | Gestor na view. Confirmação passada como `True` fixo pelo serviço. `app/chamados/views.py:511-513`, `app/chamados/services/declaracao_texto.py:747-748`. |
| Resolver horário | Permissão `regularizar_batida` na view e confirmação booleana encaminhada ao escritor. `app/ponto/views.py:3605,3638`, `app/ponto/services/veredito_celula.py:310-314`. |
| Inline | Permissão `gerir_chamados` e guarda de área. Encaminha à mesma ação de validação. `app/chamados/views_cobrar.py:149-159,226`. |

**QUANTO AFETA? Bloqueado.**

A contagem histórica exata é irrecuperável pelos registros identificados no código:

- `DecisaoPergunta.VALIDACAO` registra o texto validado, porém não registra o resultado da implausibilidade nem a porta que confirmou. `app/chamados/services/validacao.py:177-180`.
- O juiz consulta o chamado de destino e, quando necessário, a escala ativa. Executá-lo retrospectivamente sobre o registro atual pode produzir classificação diferente daquela do ato original. `app/chamados/juizes.py:2303-2323,2128-2154`.
- A trilha de auditoria da validação não recebe os atributos necessários para reconstruir esse julgamento. `app/chamados/services/validacao.py:872-875`, `app/core/auditoria.py:8-22`.

| Competência | Colaboradores | Dias | Porta |
|---|---|---|---|
| 10/2026 | [nao verificado] | [nao verificado] | [nao verificado] |
| 11/2026 | [nao verificado] | [nao verificado] | [nao verificado] |
| 12/2026 | [nao verificado] | [nao verificado] | [nao verificado] |

Sem sonda quantitativa para esta obra, pela impossibilidade de reconstruir fielmente a confirmação histórica. `app/chamados/services/validacao.py:794-809,872-875`.

**CABE NA ORIGEM?** Sim. Exige ampliar o contrato da porta existente com motivo obrigatório quando houver implausibilidade confirmada, recusa antes do carimbo e trilha do ato. Um aviso isolado é insuficiente, pois a escrita já prossegue após a confirmação booleana. `app/chamados/services/validacao.py:794-809,872-875`.

## 2. FOLGA-TRABALHADA-RESOLVE

**JÁ FAZ? Não.**

- O juiz da oferta admite `falta`, `irregular`, `aberto` e `sem_certidao`. O status `folga_trabalhada` fica fora dessa lista. `app/colaboradores/services/calendario.py:93-103`.
- Mesmo alcançando diretamente o ramo `trabalhou`, a porta recusa dias cuja grade não indique trabalho. `app/ponto/services/veredito_celula.py:385-401`.
- O escritor único de inversão já existe e registra autor, motivo e tipos anterior e posterior. `app/ponto/services/flip_batida.py:10-26,46-54`.

**QUANTO AFETA?** [nao verificado]. Sonda abaixo.

Critérios da medição:

- Natureza do dia pela autoridade A2, com `folga` e `feriado` discriminados conforme a faixa vencedora. `app/ponto/precedencia.py:379-405`.
- Batidas apuráveis atribuídas ao dia pelo mapa oficial, contando cada PK uma vez. `app/ponto/turnos.py:2992-3024,3380-3383`.
- Oferta pelo próprio calendário, que chama `resolver_dia_oferecido`. Uma oferta desconhecida permanece desconhecida. `app/colaboradores/services/calendario.py:889-893`.
- Competência conforme o corte empresarial e entrega pelo juiz K6. `app/ponto/janelas.py:66-75`, `app/chamados/services/vigia_fio.py:839-861`.

```python
# Sonda FOLGA-TRABALHADA-RESOLVE — Django shell.
# Somente leitura. Saída de classes e contagens.

from collections import defaultdict
import logging

from django.db import connection, transaction
from django.db.models import Exists, OuterRef
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.services.vigia_fio import competencia_do_dia_entregue
from ponto.janelas import janela_fechamento
from ponto.precedencia import fatos_do_periodo
from ponto.turnos import CargaDaJanela, batidas_apuraveis


def executar():
    agora = timezone.now()
    ano = 2026
    meses = (10, 11, 12)
    medidas = defaultdict(set)
    memo_comp = {}

    # Baldes principais, inclusive quando a contagem for zero.
    for mes in meses:
        for comp in ("aberta", "exportada"):
            for natureza in ("folga", "feriado"):
                for paridade in ("par", "impar"):
                    medidas[
                        (mes, comp, natureza, paridade, "sem_oferta")
                    ]

    # Universo apurável pelo juiz único.
    # app/ponto/turnos.py:2992-3024
    marcas = batidas_apuraveis(None).filter(
        colaborador_id=OuterRef("pk"),
        timestamp__lte=agora,
    )
    colabs = Colaborador.objects.filter(
        Exists(marcas)
    ).select_related("empresa").order_by("pk")

    for colab in colabs.iterator(chunk_size=100):
        # Competências da empresa.
        # app/ponto/janelas.py:66-69
        janelas = {
            mes: janela_fechamento(mes, ano, colab.empresa)
            for mes in meses
        }
        ini = janelas[10][0]
        fim = janelas[12][1]

        # Dia de cada batida apurável.
        # app/ponto/turnos.py:3341-3361,3380-3383
        carga = CargaDaJanela(
            [colab], ini, fim, dias_anteriores=1
        )
        por_dia = defaultdict(set)

        for pk, dia in carga.dia_das_batidas(
            colab, ate=agora
        ).items():
            if ini <= dia <= fim:
                por_dia[dia].add(pk)

        if not por_dia:
            continue

        # Natureza pela A2.
        # app/ponto/precedencia.py:328-416
        fatos = fatos_do_periodo(
            colab,
            ini,
            fim,
            celulas_geradoras=carga.celulas_de(
                colab.pk, ini, fim
            ),
        )

        for mes, (inicio, termino) in janelas.items():
            candidatos = {
                dia: pks
                for dia, pks in por_dia.items()
                if inicio <= dia <= termino
                and fatos[dia]["faixa"] in ("folga", "feriado", None)
            }
            if not candidatos:
                continue

            # Mesmo modo de competência do calendário.
            # O serviço chama resolver_dia_oferecido internamente.
            # app/colaboradores/services/calendario.py:308-313,889-893
            contexto = contexto_calendario(
                colab,
                {
                    "modo": "competencia",
                    "mes": str(mes),
                    "ano": str(ano),
                },
                agora=agora,
            )
            ofertas = {
                d["data"]: d["resolver_dia_oferecido"]
                for d in contexto["dias"]
            }

            for dia, pks in candidatos.items():
                oferta = ofertas[dia]

                if oferta is True:
                    continue

                natureza = fatos[dia]["faixa"]
                if natureza is None:
                    natureza = "natureza_nao_verificada"

                classe = (
                    "sem_oferta" if oferta is False
                    else "oferta_nao_verificada"
                )

                # Autoridade de entrega da competência do dia.
                # app/chamados/services/vigia_fio.py:839-861
                entregue = competencia_do_dia_entregue(
                    dia, colab.empresa, memo_comp
                )
                comp = {
                    True: "exportada",
                    False: "aberta",
                    None: "competencia_nao_verificada",
                }[entregue]

                paridade = "par" if len(pks) % 2 == 0 else "impar"
                medidas[
                    (mes, comp, natureza, paridade, classe)
                ].add((colab.pk, dia))

    for chave, pares in sorted(medidas.items()):
        mes, comp, natureza, paridade, classe = chave
        print(
            "%02d/%d" % (mes, ano),
            comp,
            natureza,
            paridade,
            classe,
            {
                "colaboradores": len({cid for cid, _ in pares}),
                "dias": len(pares),
            },
        )


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    if connection.in_atomic_block:
        print("ERRO", "transacao_externa_ativa")
    elif connection.vendor != "postgresql":
        print("ERRO", "conexao_nao_postgresql")
    else:
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
            executar()

except Exception as exc:
    print("ERRO", type(exc).__name__)

finally:
    logging.disable(nivel_anterior)
    print("FIM")
```

A classe `sem_oferta` corresponde à negativa do juiz, inclusive sua guarda temporal para o dia corrente. `app/colaboradores/services/calendario.py:102-103`. A execução em produção permanece [nao verificado].

**CABE NA ORIGEM?** Exige uma nova capacidade da porta humana existente. O caminho é ampliar a oferta de Resolver dia e o ramo `trabalhou`, reutilizando `flip_tipo` para efetivar a decisão do administrador. Uma validação de cadastro ou aviso não efetiva essa decisão. `app/colaboradores/services/calendario.py:96-103`, `app/ponto/services/veredito_celula.py:385-401`, `app/ponto/services/flip_batida.py:10-26`.

## 18/12 15:32 · sessao 71008fc8f280 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

F4 implementada. A leitura estática do registro indica a redução de **46 para 44 sítios J**. [Catraca](ponto/tests/test_contract_no_batida_date.py:436)

O [r.md](r.md:1) contém os três REDs esperados, duas caracterizações, custos de consulta e os mutantes aplicáveis:

- `f4_diff_civil` — restaura a data civil no DIFF.
- `f4_autopsia_civil` — restaura a data civil na autópsia.
- `f4_sem_dia_calado` — elimina os contadores da parcela omitida.

**Bloqueio identificado:** o selo `CLASSIFICAR` ainda exige os dois sítios retirados. Foi preservado conforme solicitado. [Selo](core/tests/test_medida_turno_do_par.py:635)

Execução Django, RED-CERTO e certificação pelo Code e pelo opus permanecem [nao verificado].

## 18/12 15:31 · sessao 8be452abcdb9 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: aplicar diff e repetir controle e mutantes | onde: app/api/tests/test_dia_da_batida_f2.py:142

## 1. Origem da primeira chamada

A emissão com `origem='julgamento_celula'` ocorre **antes da retratação**.

O caminho é:

- As duas rotas chamam `registrar_batida` (`app/api/views.py:660`, `app/api/views_core.py:648`).
- `registrar_batida` executa `Batida.objects.create` (`app/ponto/registro_batida.py:223`).
- O `post_save` aciona `_julgar_dias`, que chama `cartorio.julgar_celula` (`app/ponto/signals.py:167`, `app/ponto/signals.py:114`).
- O cartório chama `perguntar_pela_celula`, que emite com `origem='julgamento_celula'` (`app/ponto/services/cartorio.py:1171`, `app/chamados/services/fabrica_da_celula.py:221`, `app/chamados/services/fabrica_da_celula.py:174`).
- Depois da gravação, a rota chama o detector interceptado pelo teste. Nesse momento ocorre a retratação (`app/api/views.py:701`, `app/api/views_core.py:689`, `app/api/tests/test_dia_da_batida_f2.py:125-129`).

A emissão da célula é legítima naquele instante. A saída ainda é apurável e falta o marco de entrada vencido. A fábrica lê os marcos faltantes da ata, conforme `app/chamados/services/fabrica_da_celula.py:35-74` e `app/chamados/services/declaracao_texto.py:44`.

**A chamada já existe no controle**, conforme `x_1_falha_controle.txt:13-15`. Sua presença independe da mutação da F2. A correspondência exata do controle com o commit `4f401acdf` é [nao verificado], pois a cópia veio sem histórico Git.

A retratação artificial do teste usa `QuerySet.update`. A porta real de retratação passa por `save(update_fields=...)`, acionando novamente o julgamento. Portanto, o teste não permite concluir que exista um defeito do produto na reconciliação após a retratação real (`app/api/tests/test_dia_da_batida_f2.py:128`, `app/ponto/registro_batida.py:380`, `app/ponto/registro_batida.py:392-401`).

## 2. O que R5 deve exigir

HTTP 200, batida preservada no banco e ausência da emissão de `saida_sem_entrada` pela rota após a retratação. Esse comportamento está expresso em `app/api/tests/test_dia_da_batida_f2.py:78-87`, `app/api/views.py:733-746` e `app/api/views_core.py:721-734`.

Conferência das afirmações:

| Linha do teste | Veredito | Fundamentação | [nao verificado]
|---|---|---|
| 142 | Corrigir | Contar somente chamadas da rota, cuja origem é explícita (`app/api/views.py:759`). |
| 143 | Manter | A rota continua emitindo `foto_ausente` (`app/api/views.py:459`). |
| 144 | Manter | O contexto da rota deve excluir `saida_sem_entrada` (`app/api/views.py:742`). |
| 145 | Manter | `_postar` relê a batida no banco após o POST (`app/api/tests/test_dia_da_batida_f2.py:81`). |
| 146 | Manter | O juiz exclui marcas retratadas (`app/ponto/turnos.py:3017`). |
| 147 | Manter | A resposta utiliza os motivos locais da rota (`app/api/views.py:812`, `app/api/views_core.py:800`). |
| 148-149 | Corrigir | O emissor agrega contextos na disputa aberta, preservando chaves das emissões anteriores (`app/chamados/services/disputa_emissao.py:560-600`). |

O último assert merece atenção especial. A emissão da célula contém `saida_sem_entrada` com `data`. A emissão posterior da rota acrescenta `ultima_batida` ao contexto agregado. Filtrar também pelo ID da batida continuaria sujeito à mesma contaminação. O campo `hora_tentativa` identifica o contexto de saída sem entrada produzido pelas rotas neste cenário (`app/chamados/services/fabrica_da_celula.py:174`, `app/api/views.py:631-633`, `app/api/views_core.py:619-621`).

O conteúdo efetivamente persistido no controle permanece [nao verificado]. O anexo termina na falha da linha 142.

## 3. Patch

```diff
diff --git a/app/api/tests/test_dia_da_batida_f2.py b/app/api/tests/test_dia_da_batida_f2.py
--- a/app/api/tests/test_dia_da_batida_f2.py
+++ b/app/api/tests/test_dia_da_batida_f2.py
@@ -139,11 +139,20 @@
                     batida, resposta = self._postar(kernel, colab, instante(D + UM, 6, 50))
                 intercalamento.assert_called_once()
                 # A foto ausente do PWA ainda leva o contexto ao emissor real.
-                emissor.assert_called_once()
-                self.assertIn('foto_ausente', emissor.call_args.args[1])
-                self.assertNotIn('saida_sem_entrada', emissor.call_args.args[2])
+                chamadas_rota = [
+                    chamada for chamada in emissor.call_args_list
+                    if chamada.kwargs.get('origem') == 'api_bater_ponto'
+                ]
+                self.assertEqual(len(chamadas_rota), 1)
+                motivos, contexto = chamadas_rota[0].args[1:]
+                self.assertIn('foto_ausente', motivos)
+                self.assertNotIn('orfao_14h', motivos)
+                self.assertNotIn('saida_sem_entrada', motivos)
+                self.assertNotIn('saida_sem_entrada', contexto)
                 self.assertEqual(batida.retratada_em, recebimento)
                 self.assertNotIn(batida.pk, dia_das_batidas(colab, D, D + UM))
                 self.assertNotIn('orfao_14h', resposta.data['motivos_disputa'])
+                # A celula grava a data; a rota acrescenta hora_tentativa.
                 self.assertFalse(DisputaSupervisao.objects.filter(
-                    colaborador=colab, contexto__has_key='saida_sem_entrada').exists())
+                    colaborador=colab,
+                    contexto__saida_sem_entrada__has_key='hora_tentativa').exists())
```

**Qual afirmação morde:** `self.assertNotIn('saida_sem_entrada', contexto)` captura diretamente a regressão da emissão pela rota. A afirmação sobre `orfao_14h` também captura a permanência do motivo correspondente (`app/api/views.py:738-746`, `app/api/views_core.py:726-734`).

R1 a R4 permanecem íntegros (`app/api/tests/test_dia_da_batida_f2.py:78-119`).

`git apply --check` do diff retornou código 0. Nenhum arquivo foi alterado. Resultado dos testes após o patch [nao verificado]. [nao verificado]

## 18/12 15:29 · sessao ba4e2db530ff · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir registro legado e executar RED-CERTO | onde: app/core/tests/test_medida_turno_do_par.py:204

## 1. Cura construída

- **Sítio 05:** agrupamento por dia julgado de cada PK, com minutos contados desde a meia-noite da jornada. O recuo de 180 minutos saiu. Os colegas são carregados em lote após a medição do titular. `app/chamados/services/desvio_escala.py:38–130`
- **Sítio 12:** `_eh_abertura` exige `data_turno`. O reconciliador transmite `t.data_turno`. Os dois chamadores diretos em testes foram atualizados. `app/escala/utils.py:174–205`, `app/ponto/management/commands/reconciliar_fantasmas.py:105`, `app/escala/tests/test_abertura_dna.py:48`, `app/escala/tests/test_ancora_retroativa.py:128`
- **Sítio 21:** uma única linha alterada, lendo `_abertos[-1].data_turno`. O corte de 72 horas continua pelo timestamp real e a criação pela porta de ausência. `app/ponto/management/commands/marcar_abandono_provisorio.py:46–84`

**Registro da catraca**, conferido pela contagem dos ordinais.

| Classe | BASE | F3 |
|---|---:|---:|
| J | 46 | 43 |
| P | 85 | 85 |
| E | 55 | 55 |

As duas linhas P do diagnóstico passaram ao escopo `_batidas_do_periodo`, que compartilha a consulta entre titular e colegas. Suas expressões e motivos foram preservados. `app/ponto/tests/test_contract_no_batida_date.py:176–178,439`

Juízes novos = 0. Perguntas de lei = 0.

## 2. RED-CERTO

Os resultados abaixo são esperados pela leitura do código. Execução em Django [nao verificado].

| Caso | Resposta da regra e motivo do RED na BASE | Teste | [nao verificado]
|---|---|---|
| R1 | E22:00, S01:00, E02:00 e S06:00 pertencem a D. A volta vale 1560 minutos. O cadastro mais recente às 04:00 fazia o recuo antigo separar as marcas em dois dias. | `app/chamados/tests/test_desvio_escala.py:94` |
| R2 | Entrada 00:50 do turno das 04:00 pertence a D, minuto 50, desvio −190. A BASE enviava essa marca para D−1. | `app/chamados/tests/test_desvio_escala.py:106` |
| R4 | Entrada 00:50 pertence ao turno de segunda-feira. Pelos marcos de segunda é abertura. Pelos de terça, a BASE classificava como retorno e devolvia `sem abertura`. | `app/ponto/tests/test_completude_marcos_do_dia.py:70` |
| R5 | Turno de 19/10, entrada física em 20/10 às 00:50. Aos 71h59, nenhuma falta. Aos 72h, faltas em 20, 21 e 22/10. A BASE calculava três dias de ausência e abortava. | `app/ponto/tests/test_abandono_nucleo.py:83` |
| D2 | Dois colegas compartilham uma carga histórica. A BASE executava zero consultas ao mapa do juiz. | `app/chamados/tests/test_desvio_escala.py:40–62` |

A catraca com o registro atualizado deve acusar as derivações restauradas pelos três mutantes. `app/ponto/tests/test_contract_no_batida_date.py:460–466`

**Caracterizações**

- R3 preserva os desvios diurnos de 10, 15, 20 e 25 minutos, marco a marco. `app/chamados/tests/test_desvio_escala.py:116`
- R6 preserva as faltas de 20, 21 e 22/10 para o turno aberto diurno de 19/10. `app/ponto/tests/test_abandono_nucleo.py:97`

Os casos novos utilizam relógio congelado, vínculos, células e batidas persistidas. As testemunhas são os turnos julgados pela autoridade real. `app/chamados/tests/test_desvio_escala.py:8,64–92`, `app/ponto/tests/test_completude_marcos_do_dia.py:70–99`, `app/ponto/tests/test_abandono_nucleo.py:52–105`

## 3. Achado de catraca legada

O selo quantitativo anterior ainda registra:

- `medir_desvio` e `marcar_abandono_provisorio` como B1. `app/core/tests/test_medida_turno_do_par.py:204,221,269,286`
- `_eh_abertura` como B2 menos B1. `app/core/tests/test_medida_turno_do_par.py:388`
- `assinaturas_do_colab`, já curada na F1 da própria BASE, com duas ocorrências B1. `app/core/tests/test_medida_turno_do_par.py:240,305`, `app/ponto/services/esmeril_espelho.py:181–191`

A leitura AST desses sítios confirma a baixa de duas ocorrências B1 e três B2 pela F3. Os testes de quantidade, ocorrência e classificação exigem atualização do registro correspondente. `app/core/tests/test_medida_turno_do_par.py:537–569,635`

O arquivo está fora do escopo de edição autorizado nesta fatia. Registrei o achado para a sessão. Resultado da suite legada [nao verificado]. [nao verificado]

## 4. Quem mais lê

| Leitor | Consumo |
|---|---|
| Explicador | Texto do diagnóstico de cadastro. `app/chamados/services/explicador.py:200–205` |
| Flip automático | Causa `escala_deslocada` e explicação registrada nos chamados. `app/ponto/management/commands/flip_automatico.py:67–82` |
| Reconciliar fantasmas | Diagnóstico de completude. `app/ponto/management/commands/reconciliar_fantasmas.py:98–132,186–195` |
| Vigia | Comando de reconciliação em modo alarme. `app/config/crons.py:427` |
| Porta de ausência | Lançamento idempotente de faltas provisórias. `app/ponto/services/ausencia.py:714–723` |
| Comando sob ordem | Abandono provisório. `app/config/crons.py:1520` |

## 5. Custo em consultas

Estimativa pela estrutura das consultas. Medição efetiva [nao verificado].

| Caminho | BASE | F3 |
|---|---|---|
| `medir_desvio` individual | Uma consulta de candidatas | Uma consulta de candidatas e uma carga histórica |
| `texto_desvio`, N colegas mensuráveis | 1 + N consultas de candidatas | Duas consultas de candidatas e duas cargas históricas, uma do titular e uma dos colegas |
| `_eh_abertura` | Consulta dos marcos | Mesma consulta, com o dia fornecido pelo turno |
| Abandono | Turnos já carregados | Zero consultas adicionais ao juiz |

`app/chamados/services/desvio_escala.py:38–78,110–130`, `app/escala/utils.py:185–195`, `app/ponto/management/commands/marcar_abandono_provisorio.py:46–56`

Cada carga histórica não vazia tem a consulta das batidas, das células e dos vínculos, com uma consulta suplementar quando faltam vínculos geradores. O DNA utiliza as células carregadas. `app/ponto/turnos.py:3158–3164,3200–3226`, `app/escala/alimentacao.py:150–162`, `app/escala/utils.py:97–109`

## 6. Marca sem resposta

O mapa do juiz começa pelo dia físico de todas as marcas apuráveis e substitui esse dia quando um turno reclama a PK. Assim, sobra apurável continua tendo resposta. `app/ponto/turnos.py:3105–3114,3185–3226`

Uma marca retratada entre a seleção das candidatas e a carga histórica pode ficar sem resposta. A BASE ainda a agrupava pela data própria da seleção original. A F3 descarta essa candidata sem dia julgado. `app/ponto/turnos.py:3014–3024,3057–3061`, `app/chamados/services/desvio_escala.py:70–78`

Os outros dois sítios recebem turnos com entrada e dia publicado. `app/ponto/turnos.py:319–331,1958–1961`

## 7. Mutantes

Os três patches passaram pela conferência de aplicabilidade com `git apply --check`. A execução dos mutantes cabe ao Code [nao verificado].

### f3_desvio_civil

Restaura o agrupamento civil, o recuo próprio da madrugada e a carga individual anterior. Deve morrer em R1, R2, D2 e na catraca.

```diff
diff --git a/app/chamados/services/desvio_escala.py b/app/chamados/services/desvio_escala.py
--- a/app/chamados/services/desvio_escala.py
+++ b/app/chamados/services/desvio_escala.py
@@ -2,7 +2,7 @@
 Andar (a)+(c) do detector-desvio-escala, plugado no explicador: quando o veredito e'
 "escala deslocada, corrigir cadastro", diz O QUE esta deslocado (template x real, medianas
 das batidas de 84d por marco) e a solucao (realocar so o colab x corrigir o template).
-FONTE = batidas nao retratadas pelo dia de ponto.turnos x EscalaColaborador.marcos_do_dia.
+FONTE = batidas nao retratadas x EscalaColaborador.marcos_do_dia (autoridade viva).
 So leitura, sem escritor. Sem marco (limbo/intermitente) => None."""
 import datetime
 from statistics import median
@@ -35,17 +35,10 @@
     return out
 
 
-def _batidas_do_periodo(colab_ids, hoje):
-    from ponto.models import Batida
-    ini = hoje - datetime.timedelta(days=DIAS)
-    return Batida.objects.filter(colaborador_id__in=colab_ids, retratada_em__isnull=True,
-                                 timestamp__date__gte=ini, timestamp__date__lte=hoje)
-
-
-def medir_desvio(colab, hoje=None, *, batidas=None, dias_por_pk=None):
+def medir_desvio(colab, hoje=None):
     """{'template':{nome:min}, 'real':{nome:min}, 'ndias':n, 'desvios':{nome:min}} ou None."""
     from escala.models import EscalaColaborador
-    from ponto.turnos import dias_das_batidas_identificadas
+    from ponto.models import Batida
     from django.utils import timezone as _tz
     hoje = hoje or _tz.localdate()
     ec = EscalaColaborador.objects.filter(colaborador=colab, ativa=True).order_by('-data_inicio').first()
@@ -62,19 +55,16 @@
             break
     if not marcos:
         return None
-    if batidas is None:
-        batidas = list(_batidas_do_periodo([ec.colaborador_id], hoje))
-    if dias_por_pk is None:
-        dias_por_pk = dias_das_batidas_identificadas(batidas)
+    ini = hoje - datetime.timedelta(days=DIAS)
     por_dia = {}
-    for b in batidas:
-        d = dias_por_pk.get(b.pk)
-        if d is None:
-            # A marca pode ter sido retratada entre a selecao e a carga historica.
-            continue
-        t = _tz.localtime(b.timestamp).replace(tzinfo=None)
-        meia_noite = datetime.datetime.combine(d, datetime.time.min)
-        m = int((t - meia_noite).total_seconds() // 60)
+    for ts in Batida.objects.filter(colaborador=colab, retratada_em__isnull=True,
+                                    timestamp__date__gte=ini, timestamp__date__lte=hoje).values_list('timestamp', flat=True):
+        t = _tz.localtime(ts)
+        m = t.hour * 60 + t.minute
+        base = marcos[0][1]
+        d = t.date()
+        if m < base - 180:          # madrugada = fim do turno do dia anterior
+            m += 1440; d = d - datetime.timedelta(days=1)
         por_dia.setdefault(d, []).append(m)
     if len(por_dia) < MIN_DIAS:
         return None
@@ -110,24 +100,14 @@
 def texto_desvio(colab, hoje=None):
     """Uma linha seca pro admin, ou '' se nao ha desvio mensuravel."""
     from escala.models import EscalaColaborador
-    from ponto.turnos import dias_das_batidas_identificadas
-    from django.utils import timezone as _tz
-    hoje = hoje or _tz.localdate()
     r = medir_desvio(colab, hoje)
     if not r or not r['deslocado']:
         return ''
     outros = EscalaColaborador.objects.filter(tipo_escala_id=r['tipo_escala_id'], ativa=True,
                                               colaborador__situacao='ativo').exclude(colaborador=colab)
-    outros = list(outros.select_related('colaborador'))
-    batidas = list(_batidas_do_periodo({ec.colaborador_id for ec in outros}, hoje))
-    dias_por_pk = dias_das_batidas_identificadas(batidas)
-    batidas_por_colab = {}
-    for b in batidas:
-        batidas_por_colab.setdefault(b.colaborador_id, []).append(b)
     n_ok = n_desl = 0
-    for ec in outros:
-        ro = medir_desvio(ec.colaborador, hoje, batidas=batidas_por_colab.get(ec.colaborador_id, ()),
-                          dias_por_pk=dias_por_pk)
+    for ec in outros.select_related('colaborador'):
+        ro = medir_desvio(ec.colaborador, hoje)
         if ro is None:
             continue
         if ro['deslocado']:
```

### f3_abertura_civil

Restaura os marcos do dia civil da entrada, preservando a assinatura atual para o RED ser comportamental. Deve morrer em R4 e na catraca.

```diff
diff --git a/app/escala/utils.py b/app/escala/utils.py
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -185,7 +185,7 @@
     _marcos = getattr(esc, 'marcos_do_dia', None) or getattr(te, 'marcos_do_dia', None)
     if callable(_marcos):
         try:
-            _mhi, _mhf, _mhii, _mhfi = _marcos(data_turno)
+            _mhi, _mhf, _mhii, _mhfi = _marcos(dt_local.date())
             if _mhi is not None:
                 _hi = _mhi
                 _hfi = _mhfi
```

### f3_abandono_civil

Restaura a data civil como início da contagem de faltas. Deve morrer em R5 e na catraca.

```diff
diff --git a/app/ponto/management/commands/marcar_abandono_provisorio.py b/app/ponto/management/commands/marcar_abandono_provisorio.py
--- a/app/ponto/management/commands/marcar_abandono_provisorio.py
+++ b/app/ponto/management/commands/marcar_abandono_provisorio.py
@@ -53,7 +53,7 @@
                 continue
 
             candidatos += 1
-            data_e = _abertos[-1].data_turno
+            data_e = timezone.localtime(ult_e.timestamp).date()
             dias_ausente = (hoje - data_e).days
 
             if dias_ausente < 4:
```

**Entrega:** alterações disponíveis na cópia indicada. Sintaxe AST e `git diff --check` conferidos. Certificação dos REDs, mutantes e suite inteira pendente [nao verificado]. [nao verificado]

## 18/12 15:25 · sessao 8acaa2c9ab1b · ORFAS-VOLTOU-REABRE-1812-1410 · verificador · origem=Code

RESUMO: verde | proximo: instrumentar o nascimento pela porta existente | onde: app/chamados/services/disputa_emissao.py:466

**A. Conferência**

- BACKLOG.md:2247 confere. O escritor único admite destino nulo e tenta reatar após a gravação. `app/chamados/models.py:3674–3685`; `app/chamados/services/disputa_emissao.py:466–501`.
- Os 44 foram corretamente reclassificados em x_2. A função reúne pai ausente e pai em `ENCERRADOS`. `app/chamados/services/disputa_emissao.py:2223–2228`.
- Os 353 eram contagem por instante. A correção pela L-130 confere. O dado final registra 293 respondidas, 84 sem texto e somente 2 elegíveis à devolução. `app/chamados/juizes.py:1783`; `app/chamados/services/validacao.py:415`; `x_5_saida_por_pergunta.txt:11–15,57–64`.
- A partição fecha: 4075 + 188 + 499 = 4762. A ausência dos 499 na lista foi medida pela autoridade correta. `x_5_saida_por_pergunta.txt:7–9,31–40`; `app/chamados/services/vigia_fio.py:210`.
- Ressalva: as quatro exportadas no balde de aceite de folga pertencem a dias com aceite validado. A identidade individual da pergunta validada permanece [nao verificado]. `app/chamados/services/vigia_fio.py:266–268`.
- Os números originais de produção, inclusive os mensais, as quatro validadas, os 209, os 99 e a cronologia das 24 respostas adicionais, ficam [nao verificado]. Essas limitações não alteram a decisão sobre o plano.

**B. Escopo**

X_2 cabe no aval. Preserva os PROIBIDOS, a batida de chão, as conversas legítimas, a cobrança de intervalo e a elegibilidade à C11. `app/docs/LEIS.md:78,83,122`; `app/chamados/models.py:3443`; `app/escala/services/cadastro_realidade.py:549`.

**C. Lei viva**

Compatível com L-099, L-129, L-130 e C7. As 54 trancadas devem permanecer sem carimbo definitivo. A publicação dos residuais depende do dono efetivamente reconhecido. A competência guardada exige autorização própria. `app/docs/LEIS.md:94,124,151,153,161`; `app/docs/CORTES.md:448,648`; `app/chamados/reconciliador.py:850`.

**D. PRONTO**

Verificável por três provas:

- Mesmo contador do vigia antes e depois, acompanhado do RED de nascimento com destino e preservação da ação do dia. `app/chamados/reconciliador.py:1842`; `app/chamados/services/tarefa_do_dia.py:347`.
- GET das quatro perguntas e POST da validação existente em teste. A referência do GET deve ser `app/chamados/views.py:904`; o leitor de disponibilidade é `app/chamados/services/fio.py:405`.
- DIFF monetário antes do pouso, conforme o aval. `app/ponto/services/diff_frota.py:45`; `app/docs/LEIS.md:159`.

Execução dos testes, DIFF e identidade Git da cópia [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 15:25 · sessao b46f765b5490 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar R10 com a cura e o mutante | onde: bin/registro_job.py:259

**Cura**

- `reservado_em` passa a usar `CLOCK_REALTIME_COARSE`. `bin/registro_job.py:259`
- R10 acrescenta 200 jobs curtos com recibos distintos, exigindo zero descobertos e preservando as asserções anteriores. `bin/tests/test_registro_job.sh:320`
- D3: o relógio fino lido após o recibo é igual ou posterior à amostra grossa do mtime, enquanto o relógio de parede não retroceder. Por isso, `terminado_em` conserva `time.time()`. Retrocessos do relógio [nao verificado]. `bin/registro_job.py:333`

**Mutante RED-CERTO**

Restaura o relógio fino na reserva. Deve derrubar a asserção de zero descobertos em `bin/tests/test_registro_job.sh:330`.

```diff
diff --git a/bin/registro_job.py b/bin/registro_job.py
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -256,7 +256,7 @@
             pai_valido = pai if pai is not None else os.environ.get(ID_ENV)
             dados = {'id': _id(novo), 'id_pai': _id(pai_valido) if pai_valido else None,
                      'obra': _rotulo(obra), 'tipo': _rotulo(tipo), 'dono': dono,
-                     'estado': 'reservado', 'reservado_em': time.clock_gettime(CLOCK_REALTIME_COARSE),
+                     'estado': 'reservado', 'reservado_em': time.time(),
                      'nascimento': 'nao_nascido' if nao_nascido else 'incerto',
                      'recursos': {'paralelo': paralelo, 'espera_s': espera},
                      'insumo': _referencia(raiz, insumo),
```

**Conferência**

- Sintaxe Bash e Python conferida. `bin/tests/test_registro_job.sh:318`, `bin/registro_job.py:259`
- Mutante aceito por `git apply --check`. `bin/registro_job.py:259`
- RED, resultado da cura e duração do R10 aguardam a execução pela sessão [nao verificado].

## 18/12 15:23 · sessao f0a2ffe6e7e8 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: aplicar o patch | onde: app/core/tests/test_medida_turno_do_par.py:131

### 1. Patch

```diff
diff --git a/app/core/tests/test_medida_turno_do_par.py b/app/core/tests/test_medida_turno_do_par.py
--- a/app/core/tests/test_medida_turno_do_par.py
+++ b/app/core/tests/test_medida_turno_do_par.py
@@ -128,8 +128,8 @@
 from core import medida_turno_do_par as m
 
 
-NUMEROS_REGISTRADOS = {'pareadores': 9, 'derivacoes_de_dia': 54}
-CRITERIOS_REGISTRADOS = {'A1': 6, 'B1': 51}
+NUMEROS_REGISTRADOS = {'pareadores': 9, 'derivacoes_de_dia': 53}
+CRITERIOS_REGISTRADOS = {'A1': 6, 'B1': 50}
 COMPOSICAO_REGISTRADA = [
     'escala/alimentacao.py::celulas_do_periodo',
     'escala/alimentacao.py::escalas_do_periodo_por_colab',
@@ -237,7 +237,6 @@
                        ('ponto/services/cartorio.py::_julgar_colab_corpo', 'B1'),
                        ('ponto/services/credito_parcial.py::dia_do_periodo', 'B1'),
                        ('ponto/services/dia_pago.py::_dia_de', 'B1'),
-                       ('ponto/services/esmeril_espelho.py::assinaturas_do_colab', 'B1'),
                        ('ponto/services/espelho.py::autoridade_do_periodo', 'B1'),
                        ('ponto/services/fechamento.py::_so_a_data', 'B1'),
                        ('ponto/services/fechamento.py::apurar_por_fatia', 'B1'),
@@ -302,7 +301,6 @@
                        ('ponto/services/cartorio.py::_julgar_colab_corpo', 'B1'): 2,
                        ('ponto/services/credito_parcial.py::dia_do_periodo', 'B1'): 1,
                        ('ponto/services/dia_pago.py::_dia_de', 'B1'): 1,
-                       ('ponto/services/esmeril_espelho.py::assinaturas_do_colab', 'B1'): 2,
                        ('ponto/services/espelho.py::autoridade_do_periodo', 'B1'): 4,
                        ('ponto/services/fechamento.py::_so_a_data', 'B1'): 2,
                        ('ponto/services/fechamento.py::apurar_por_fatia', 'B1'): 2,
```

`git apply --check` retornou 0. Execução da catraca após aplicação e confirmação do hash [nao verificado].

### 2. Outros congelamentos

**Nenhum outro congelamento dos mesmos números ou do par `(assinaturas_do_colab, B1)` encontrado.** Referências conferidas:

- `app/chamados/tests/test_e3_c8c_sem_banco.py:158` — carrega o próprio registro da catraca.
- `bin/turno_do_par_estado.py:36` — mede dinamicamente.
- `bin/tests/test_turno_do_par_estado.sh:34` — verifica coerência da medição.
- `app/ponto/tests/test_regua_do_periodo_vem_da_janela.py:211` e `:300` — registra a função pelo critério de leitura do vínculo.
- `bin/esmeril_vinculo_censo.py:66` — identifica a função no censo de vínculos.

### 3. Derivação residual

**Nenhuma derivação própria de dia identificada.**

- A2, A3 e A8 leem `data_turno`. `app/ponto/services/esmeril_espelho.py:104-115`.
- A1 e A6 consultam o mapa do juiz por PK. `app/ponto/services/esmeril_espelho.py:182-191`.
- A10 delega a `dia_do_fato`. Seu fallback de contexto fraco já possui registro B1 próprio. `app/ponto/services/esmeril_espelho.py:197`, `app/chamados/juizes.py:143`, `app/core/tests/test_medida_turno_do_par.py:200`.

## 18/12 15:22 · sessao c24200235ca8 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

**RESUMO: achado** | próximo: Code executar RED, suíte e mutantes | onde: [r.md](r.md:1) [nao verificado]

- Publicação diária unificada pelo dono cadastral e vínculo histórico. `app/folha/portas_retencao.py:353`
- Lista do admin com assinatura C15 datada, extraída do Retrato lavrado. Predicado C11 preservado. `app/escala/services/cadastro_realidade.py:646`
- Onze REDs novos, teste BO Deise ajustado e os seis mutantes solicitados, com três complementares. [Relatório](r.md:23) [nao verificado]

Sintaxe conferida e nove patches passaram em `git apply --check`.

A preservação na leitura da competência exportada está contemplada nos testes. A relavra automática de competência exportada permanece [nao verificado]. [nao verificado]

Django, RED efetivo, suíte e morte dos mutantes aguardam certificação pelo Code. [nao verificado]

## 18/12 15:21 · sessao 50b8dca55690 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**F2 construída. Dívida reduzida de 46 para 44 sítios J.** `app/ponto/tests/test_contract_no_batida_date.py:442`

- As duas APIs passaram a escrever a data exclusivamente pela resposta do juiz após a gravação. `app/api/views.py:746`, `app/api/views_core.py:734`
- R1–R5 foram cobertos pelas duas rotas reais, incluindo a retratação efetiva da batida. `app/api/tests/test_dia_da_batida_f2.py:99`
- Os quatro mutantes solicitados restauram o relógio provisório ou apagam a atribuição do juiz. Dois mutantes complementares verificam a retirada da suspeita em R5. `app/r.md:50`

[Relato completo — r.md](r.md)

Sintaxe Python, contagem estática e contexto dos diffs conferidos. Execução da suite, RED e morte dos mutantes **[nao verificado]**, conforme o rito de certificação solicitado. [nao verificado]

## 18/12 15:18 · sessao e24211ce2194 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os tres selos | onde: bin/tests/test_volta_intermediaria_rc.sh:179

**Cura entregue**

- Consulta da pasta por `registro_job.pasta(raiz)`, preservando a conferência dos 40 jobs terminados e do destino único. `bin/tests/test_volta_intermediaria_rc.sh:33,179-187`
- Guarda `${T:?}` aplicada exclusivamente em `bin/tests/test_registro_job.sh:7`.

**RED-CERTO — mutantes**

- Restaurar o nome literal da pasta em `bin/tests/test_volta_intermediaria_rc.sh:179` deve derrubar R9.
- Restaurar `$T` em `bin/tests/test_registro_job.sh:7` deve derrubar `test_rm_com_guarda.sh`.

**Verificação**

- `bash -n` passou nos dois arquivos alterados. [nao verificado]
- Os selos e mutantes não rodaram porque `/tmp` estava somente para leitura. [nao verificado]
- `git status` mostrou exclusivamente os dois arquivos autorizados. Nenhum arquivo novo.

LEI-AKITA: origem=portas de lancamento, testemunha=registro do job, RED=bin/tests/test_registro_job.sh, quem-mais-le=ninguem na fatia a, juizes novos=0, padrao=n/a (instrumento)

## 18/12 15:16 · sessao b92ec1af0af1 · DIAL-CODEX-4-1812-1510 · censo · origem=Code

RESUMO: achado | proximo: nenhuma obra liberada | onde: CLAUDE.md:233

**Nenhuma obra passa pelos três critérios.** A ENTRADA-DE-OBRA exige medição de colaboradores e dias e estabelece o limite de dez colaboradores, salvo dinheiro errado já exportado. (CLAUDE.md:233-238)

### Obras liberadas

| Obra | Sítio do defeito | Conserto | Arquivos tocados |
|---|---|---|---|
| Nenhuma | — | — | — |

### Obras que quase passam

| Obra | Conferência no código | Trava restante |
|---|---|---|
| RC1-6-EXPORT-FILTRO-NO-JUIZ | O filtro continua em `folha/export.py:830`. | Toca o ocupado `folha/views.py`. (BACKLOG.md:803) |
| PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA | A porta continua condicionada às ações alcançáveis. (`chamados/juizes.py:1951`) | 2.333 colab-dias. Falta decisão de lei. (BACKLOG.md:782) |
| IA-DOMINIO-POR-FERRAMENTA | A autorização continua pela união das permissões. (`core/ia_acoes.py:63-69`, `core/views_ia.py:875`) | Espera contrato 20/20. Quantos afetados [nao verificado]. (BACKLOG.md:825) |
| SILENCIO-VENCIDO-VOLTA | O vencido vira HISTORICO, embora o juiz da fila o inclua. (`chamados/services/verbos.py:51`, `chamados/services/painel.py:190`) | 12 vencidos. Espera QUARENTENA-DO-COLAB. Colabs distintos [nao verificado]. (BACKLOG.md:920) |
| RECONCILIAR-SEM-GATILHO | 112 chamados que fechariam. Sítio atual do gatilho [nao verificado]. | Falta definir o responsável pelo disparo. (BACKLOG.md:935) |
| P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO | A confirmação booleana ainda permite validar sem motivo escrito. (`chamados/services/validacao.py:705`, `:794-806`) | Falta medir colaboradores e dias. (BACKLOG.md:1139) |
| FOLGA-TRABALHADA-RESOLVE | A porta recusa o dia cujo `tipo_dia` difere de trabalho. (`ponto/services/veredito_celula.py:400`) | Um caso nominal, col502 em 10/10. Frota [nao verificado]. (BACKLOG.md:1156) |
| CONTRATO-20-E2-QUAL-ATO | O emissor ainda consulta especificamente a faixa feriado. (`ponto/management/commands/detectar_ausencias.py:623-625`) | 16 cobranças, 10 pessoas, zero em entregue. Espera O-OUTBOX. (BACKLOG.md:1231) |

### Achados já curados na cópia

- **AUSENCIA-EFEITO-PELO-ESTADO** — a lista já consulta o veredito considerando o estado da ausência. (`ponto/views.py:2419`, `templates/ponto/ausencias.html:161`)
- **VETO-TRILHA-CICLO** — a trilha já verifica se houve passagem posterior à recusa anterior. (`chamados/models.py:1274-1285`)
- **DONO-NAO-VE-FASE-DESLOCADA** — o juiz já recebe a fase deslocada e devolve CADASTRO. (`ponto/management/commands/e6_oraculo.py:108-109`)

### Contagem do censo

275 linhas de obra do x₁, correspondentes ao trecho de `app/docs/BACKLOG.md:739` a `app/docs/BACKLOG.md:1245`, e 13 registros de andamento do x₂.

| Motivo principal do descarte | Linhas |
|---|---:|
| Instrumento, medição, teste ou registro | 108 | [nao verificado]
| Fechada ou achado principal curado | 16 |
| Saída simples ou impacto insuficiente | 20 |
| Arquivo ocupado ou motor | 17 |
| Lei, desenho ou aval pendente | 20 |
| Pré-requisito pendente | 42 |
| Competência exportada, escala ou vínculo | 27 |
| Medição ou comprovação do defeito insuficiente | 25 |
| **Total descartado** | **275** |

Contagem por motivo principal, sem duplicar obras com múltiplas travas. Houve releitura pontual de três linhas do BACKLOG no cruzamento das dependências.

## 18/12 15:16 · sessao 8346fa7a121c · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: colher a4 e atualizar o quadro com a prova | onde: x_4_PROXIMO.md:1 [nao verificado]

**A. Referências conferidas.**

- **276 turnos e 1,208 ponto de cota:** correspondem a 99 min, equivalentes a 167,27 turnos/h e 0,732 ponto/h. Comparar pela mesma janela. `fatia3b_contrato/r.md:51`, `app/docs/BACKLOG.md:2965`.
- **341 e 166 min:** referências de perdas por ambiente em sete dias. O contrato do rc71 confere. `mapa_runner/r.md:67-68`, `bin/volta_intermediaria.sh:10-13`, `bin/suite.sh:377-391`.
- **1.236 linhas X:** soma do inventário histórico. A cópia atual tem oito linhas adicionais no disjuntor. `mapa_runner/r.md:313`, `bin/disjuntor.py:4955`.
- **42%:** 393 de 942 registros classificados com causa. O universo agregado de 987 permanece inconciliado. `mapa_runner/r.md:75`.

As medidas originais de produção ficam [nao verificado]. Isso não muda o aval, pois x_2:2 as identifica corretamente como referências históricas.

**B.** A execução cabe no escopo literal. O quadro contém as sete etapas e a última linha, com atualização manual e prova junto ao estado. Nenhum PROIBIDO é contrariado pelo plano. `x_1_aval.txt:2-4`, `x_2_texto_da_sessao.md:1-5`, `x_3_RUNNER.md:5-12`.

**C.** Nenhuma oposição encontrada. Aplicam-se a leitura da autoridade, a medição na fonte, o escopo literal e a continuidade da fila. `app/docs/LEIS.md:60-62`, `CLAUDE.md:193-204`. A fatia pétrea permanece sujeita ao rito próprio. `CLAUDE.md:293-307`.

**D.** PRONTO verificável por conferência do quadro a cada colheita. Para ✅, exigir efeito real medido e caminho da prova. Após o pouso da etapa 1, calcular o percentual pelas causas registradas no próprio registro do job, declarando janela e universo. `x_1_aval.txt:2-3`, `.claude/skills/raias-e-pouso/SKILL.md:67-72`. A execução efetiva dessa atualização permanece [nao verificado].

perguntas de lei: 0

## 18/12 15:15 · sessao 58b51744a81f · ORFAS-VOLTOU-REABRE-1812-1410 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a medicao de dono e lista do residual | onde: app/chamados/services/vigia_fio.py:252

**A. Conferência**

- BACKLOG.md:2247 confirma a obra. O universo do vigia confere com `reconciliador.py:1842–1863`.
- Os 44 foram corretamente reinterpretados em x_2. `disputa_emissao.py:2223–2228`; `catalogo/motor.py:30–31`.
- A correção de 353 para 269 respondidas, posteriormente 293, respeita L-130. `juizes.py:1783`; `LEIS.md:153`.
- Os números de produção, inclusive 4.758, 215, 1.454, 964, 4 validadas, 209 e 99, são [nao verificado]. Os anexos sustentam a necessidade da obra.
- **Divergência restante:** `dono_fora_do_fio` classifica residuais. Seu retorno vazio pode incluir dia publicado com dono ESTRUTURA. Portanto, as contagens de “nenhuma lista” e os quatro casos com suposto dono fora da lista carecem de prova. Conferir `dia_na_lista` e a tarefa com todas as perguntas do dia. `vigia_fio.py:252–278,662–711`. [nao verificado]
- O PROXIMO consta em x_6. Sua existência no caminho declarado está [nao verificado].

**B. Escopo**

As quatro fatias cabem no aval, inclusive a instrumentação do nascimento, desde que reutilizem as autoridades existentes. `models.py:3455–3469`; `disputa_emissao.py:480–501`.

O encaminhamento das 54 mudas depende do dono efetivamente reconhecido, conforme o próprio item 14 de x_2. `LEIS.md:124,151`.

**C. Leis**

L-030, L-051, L-099, L-129, L-130 e C7 são respeitadas pelo desenho. L-033 exige preservar a pergunta de intervalo aberta no mesmo pouso. A proteção da competência guardada permanece obrigatória. `LEIS.md:78,83,94,124,151,153,161`; `CORTES.md:448`. [nao verificado]

**D. PRONTO**

Verificável mediante:

- RED do nascimento, preservando a batida, a ação exigível e C11. `models.py:3674–3685`; `tarefa_do_dia.py:347`; `cadastro_realidade.py:549`.
- GET real das quatro perguntas e POST administrativo em teste. `views.py:904–924`; `fio.py:845–882`. `fio.py:405` é o leitor de disponibilidade. [nao verificado]
- Remedição do mesmo universo do vigia e DIFF financeiro antes do pouso. `reconciliar_chamados.py:113–142`; `diff_frota.py:45`; `LEIS.md:159`. [nao verificado]

perguntas de lei: 0 — para o plano conferido. A divergência restante é de medição, conforme CLAUDE.md:196–204.

## 18/12 15:13 · sessao f25bc1c396a8 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Bloqueia 1 — parada obrigatória por D2.**

O juiz pode devolver `None` para uma batida gravada e retratada (`app/ponto/turnos.py:3094-3096`).

D1 demonstrada. A BASE já corrige a data provisória antes da emissão (`app/api/views.py:747`, `app/api/views_core.py:735`).

Entreguei o [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-150948/app/r.md) com as provas, os casos R1–R4 e o RED esperado. A dívida permanece em 46.

Cura, testes e mutantes pendentes por D2. Execução da suíte [nao verificado]. [nao verificado]

## 18/12 15:05 · sessao 1e5b63b543b9 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED na BASE, suite e mutantes | onde: app/folha/views.py:88

## Cura entregue

- Folha e Exportar resolvem empresa, mês e ano pela função comum `_seletores_folha`, utilizando `empresas_visiveis`, `mes_ou` e `ano_ou`. (`app/folha/views.py:88-124,480-492`)
- Os seletores refletem o recorte recebido e carregam a prévia existente via HTMX. (`app/templates/folha/index.html:93-128`, `app/templates/folha/exportar.html:26-46`)
- O menu Folha/Exportação transporta o recorte do Fechamento, inclusive após mudança do filtro. (`app/templates/base.html:259`, `app/templates/ponto/fechamento.html:3,296-305`)
- A ida e a volta preservam a seleção no envelope existente. (`app/templates/folha/index.html:17-57`, `app/folha/views.py:408-409,740-741`)

Adotei a competência civil quando não há empresa válida e a degradação individual de mês e ano inválidos. (`app/folha/views.py:93-105`)

## RED esperado na BASE

Módulo `folha.tests.test_fechamento_para_folha`.

| Teste | Motivo do RED esperado | Mutante | [nao verificado]
|---|---|---|
| `test_atalho_abre_previa_e_post_do_txt_no_recorte` | Empresa vazia e competência civil na chegada. N1, N3. (`app/folha/tests/test_fechamento_para_folha.py:65`) | `f2_chegada_ignora_empresa` |
| `test_competencia_valida_e_fallback_em_ambas_as_chegadas` | Competência explícita descartada. N4, N5. (`app/folha/tests/test_fechamento_para_folha.py:101`) | `f2_chegada_ignora_mes` |
| `test_empresa_visivel_e_empresas_invalidas` | A empresa visível recebida pelo GET também é descartada na BASE. N4. (`app/folha/tests/test_fechamento_para_folha.py:123`) | `f2_aceita_empresa_oculta` |
| `test_menu_preserva_e_atualiza_recorte_so_no_fechamento` | O href do menu chega sem o trio. N2, N6, N7. (`app/folha/tests/test_fechamento_para_folha.py:136`) | `f2_menu_sem_recorte` |

### Testes existentes revistos [nao verificado]

- Seleção direta pelo GET. (`app/folha/tests/test_volta_do_fechamento.py:125`)
- Retorno pela prévia e pelo Raio-X, com os filtros efetivos. (`app/folha/tests/test_volta_do_fechamento.py:196,220,228`)
- Ida e volta pelo href e pelo clique executado no Chromium. (`app/core/tests/test_setas_voltar_origem.py:153,211`)
- Mantida a prova de descarte da seleção inválida. (`app/folha/tests/test_volta_do_fechamento.py:236`)

Todos os resultados de execução RED e verde permanecem [nao verificado]. [nao verificado]

## Quem mais lê

| Consumidor | Referência |
|---|---|
| Prévia | `app/folha/views.py:341-360` |
| Raio-X | `app/folha/views.py:610-626` |
| Formulário POST do TXT | `app/folha/views.py:465-471` |
| Retrato, com regra própria | `app/templates/base.html:153`, `app/folha/views_retrato.py:149-184` |

## Smoke de clique

1. Fechamento em E, 11/2026 → Folha / Exportar → conferir trio, prévia e campos do TXT. (`app/templates/ponto/fechamento.html:87`)
2. Fechamento → Gestão → Folha/Exportação → conferir o mesmo trio. (`app/templates/base.html:259`)
3. Trocar empresa no filtro sem recarregar → abrir novamente pelo menu → conferir o novo recorte. (`app/templates/ponto/fechamento.html:296-305`)
4. Folha → Fechamento → Voltar → conferir seleção preservada. (`app/templates/folha/index.html:17-57`)

## Mutantes

Os quatro diffs passaram em `git apply --check` sobre a cópia curada. A execução dos mutantes fica [nao verificado].

### f2_chegada_ignora_empresa

Descarta a empresa recebida pela URL.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -93,9 +93,7 @@
     agora = timezone.now()
     empresas = empresas_visiveis()
     empresa_id = int_ou(request.GET.get('empresa'), minimo=1)
-    empresa_selecionada = (
-        empresas.filter(pk=empresa_id).values_list('pk', flat=True).first() if empresa_id else None
-    )
+    empresa_selecionada = None
     anos = range(2024, agora.year + 2)
     mes, ano = agora.month, agora.year
     if empresa_selecionada:
```

### f2_chegada_ignora_mes

Substitui o mês recebido pelo mês civil.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -99,7 +99,7 @@
     anos = range(2024, agora.year + 2)
     mes, ano = agora.month, agora.year
     if empresa_selecionada:
-        mes = mes_ou(request.GET.get('mes'), agora.month)
+        mes = agora.month
         ano = ano_ou(request.GET.get('ano'), agora.year)
         if ano not in anos:
             ano = agora.year
```

### f2_aceita_empresa_oculta

Contorna o filtro de visibilidade na resolução da empresa.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -94,7 +94,7 @@
     empresas = empresas_visiveis()
     empresa_id = int_ou(request.GET.get('empresa'), minimo=1)
     empresa_selecionada = (
-        empresas.filter(pk=empresa_id).values_list('pk', flat=True).first() if empresa_id else None
+        Empresa.objects.filter(pk=empresa_id).values_list('pk', flat=True).first() if empresa_id else None
     )
     anos = range(2024, agora.year + 2)
     mes, ano = agora.month, agora.year
```

### f2_menu_sem_recorte

Retira tanto o recorte inicial do menu quanto sua atualização ao trocar o filtro.

```diff
--- a/app/templates/ponto/fechamento.html
+++ b/app/templates/ponto/fechamento.html
@@ -1,6 +1,5 @@
 {% extends 'base.html' %}
 {% block title %}Fechamento — {{ mes_nome }} {{ ano }}{% endblock %}
-{% block menu_folha_recorte %}?empresa={{ empresa_id|default:'' }}&amp;mes={{ mes }}&amp;ano={{ ano }}{% endblock %}
 {% block content %}
 {% load hasner_filters %}
 {% load nav_extras %}
@@ -293,16 +292,6 @@
 </div>
 
 <script>
-var menuFolha = document.getElementById('menu-folha-exportacao');
-if (menuFolha) {
-  var filtroCompetencia = document.getElementById('fc-filtro-competencia');
-  filtroCompetencia.addEventListener('change', function () {
-    var url = new URL(menuFolha.href);
-    url.search = new URLSearchParams(new FormData(filtroCompetencia)).toString();
-    menuFolha.href = url.href;
-  });
-}
-
 var MES = '{{ mes }}', ANO = '{{ ano }}', EMP = '{{ empresa_id|default:"" }}';
 var fcStatusAtivo = '';
 
```

## Conferência pendente

Análise sintática dos quatro arquivos Python e `git diff --check` concluídos. Certificação da suíte, dos RED, dos mutantes e das duas cascas [nao verificado]. [nao verificado]

O Code recebe a cura e os testes na cópia, sem commit. [nao verificado]

## 18/12 15:01 · sessao b9ff50a909e1 · ORFAS-VOLTOU-REABRE-1812-1410 · verificador · origem=Code

RESUMO: vermelho | proximo: comprovar o fecho das 54 mudas e o alcance das quatro respostas | onde: app/chamados/juizes.py:1633

**A. Conferência**

- Conferem a referência da obra, o universo do vigia, o escritor único e a brecha do nascimento. `app/docs/BACKLOG.md:2247`; `app/chamados/reconciliador.py:1842`; `app/chamados/models.py:3674`; `app/chamados/services/disputa_emissao.py:490`.
- 4.758, 215, novembro 1.454, dezembro 964, quatro validadas, 209 indefinidas e 99 furos [nao verificado]. Sustentam a investigação, mas a evolução do contador e o cruzamento corrigido pela L-130 permanecem pendentes.
- x_2 corrige corretamente o conceito de respondida. Entretanto, x_5 implica 293 respondidas (188+105), frente às 269 anteriores. São sondas de horários distintos; a diferença de 24 está [nao verificado]. `app/chamados/juizes.py:1783`.
- Os 44 retornos significam pai inexistente ou resolvido/fechado. A função exclui `ENCERRADOS`, que difere de `TERMINAIS`. A correção de x_2 é aproximada. `app/chamados/services/disputa_emissao.py:2228`; `app/chamados/catalogo/motor.py:30`.
- A existência do PROXIMO é apresentada em x_6. Sua presença no disco e a alegação de que 72012–72015 já são validáveis em produção estão [nao verificado]. Existe a porta correspondente. `app/chamados/services/fio.py:405`.

**B. Escopo**

- F1–F4 cabem no aval, preservadas as guardas e as conversas legítimas. `app/chamados/models.py:3443`; `app/chamados/services/validacao.py:777`; `app/chamados/models.py:2137`.
- **Divergência decisiva:** x_2 transforma 54 mudas mortas pelo C6 em casos de encerramento. C6 também retira vitalidade por validação ou tranca. São candidatas, cuja resolução precisa ser comprovada individualmente. `app/chamados/juizes.py:1633`.
- As 499 carecem das duas portas pesquisadas. x_4 não comprova a publicação na lista administrativa nem o dono de cada residual. A entrega precisa consultar a autoridade existente. `app/chamados/services/vigia_fio.py:252`; `app/escala/services/cadastro_realidade.py:827`.

**C. Leis**

- L-033 e L-088 exigem preservar a cobrança do furo. A condição de preservar ação e elegibilidade C11 é indispensável no mesmo pouso. `app/docs/LEIS.md:83,122`; `app/escala/services/cadastro_realidade.py:549`.
- L-099, L-129 e C7 sustentam o encaminhamento por dono e o fechamento conjunto. `app/docs/LEIS.md:124,151`; `app/docs/CORTES.md:448,648`.
- A retenção das 82 pela L-130 é coerente com a guarda existente. Para as demais exportadas, distinguir competência entregue de competência guardada. `app/chamados/services/validacao.py:415`; `app/docs/LEIS.md:153,161`.

**D. PRONTO**

Verificável mediante:

- RED dos quatro motivos, destino obrigatório, batida preservada e nenhuma perda de ação; medição do mesmo vigia e do alcance geral. `app/chamados/tests/test_emissao_reata_orfa.py:102`; `app/chamados/services/vigia_fio.py:524`.
- GET administrativo das quatro perguntas nominais e POST pela validação existente em teste. `app/chamados/services/fio.py:405,845`.
- DIFF antes do pouso, acompanhado da bateria pela regra. `app/ponto/services/diff_frota.py:45`; `app/docs/LEIS.md:144,159`.

**perguntas de lei: 0** nesta conferência. As cinco lacunas de x_7 ainda dependem de demonstrar casos concretos sem solução pelas leis existentes. `CLAUDE.md:193–205`; `app/docs/CORTES.md:567,648,664`.

## 18/12 14:56 · sessao d7dc3ad48f4b · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a regressao fora da classe e satisfazer o PRONTO financeiro | onde: app/ponto/turnos.py:1439

## 1. CLASSE

**BLOQUEIA 1 — A troca do dia consultado altera o pareamento fora da classe autorizada**, inclusive com marcos iguais. `app/ponto/turnos.py:85,307,1438-1468`.

Contraexemplo pela leitura do código, com `cont_max_s=14h`, sem pausa e sem intervenção da ata.

- Véspera com marcos 23:00–23:00.
- Dia D com marcos 04:00–06:00.
- Batidas em D: 00:00 E, 08:00 S, 11:30 E, 12:30 S.

| Resultado | Main | Cópia |
|---|---|---|
| Teto consultado no primeiro fecho | 360 min | 1.560 min |
| Primeiro par | Separado, recuperado pelo O68b | Fechado diretamente |
| Dia do primeiro par | D−1 | D−1 |
| Dia do segundo par | D | D−1 |

Na main, o primeiro turno aberto ocupa a véspera enquanto o segundo par é julgado. Na cópia, o primeiro turno já está fechado, com saída em D. A guarda de ocupação permite atribuir também o segundo par à véspera. São **60 minutos que mudam de dia fora da exceção autorizada**. `app/ponto/turnos.py:85-89,237,307-330,1070-1088,1282-1288,1438-1468`.

O produtor existe no caminho normal de `turnos_do_colab` e do motor. Ocorrência efetiva desse contraexemplo na frota [nao verificado]. `app/ponto/turnos.py:1969-1972`, `app/ponto/motor_calculo_v2.py:551,2630-2657`.

### Alcance restante

- Os pares com teto diário efetivo excedido, vão de até 1.560 min, classe cruzada e L-084 inaplicável passam pela exceção, sujeitos às guardas posteriores. Isso alcança os onze casos de origem, os três representativos da comp. 10 e o col879 sintético. `app/ponto/turnos.py:1443-1466,1482-1509`, `app/ponto/tests/test_teto_vira_aviso.py:22-40`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.
- Com o mesmo dia consultado, os diurnos continuam sujeitos ao corte diário. Dias sem marcos e com marcos iguais continuam recebendo o envelope. `app/ponto/turnos.py:85-89,1457-1468`.
- Para a classe positiva que efetivamente chega ao ramo autorizado, não encontrei guarda adicional injustificada impedindo a conversão do teto em aviso. Absorção e papéis da ata continuam podendo impedir que a candidata chegue a esse ramo. `app/ponto/turnos.py:1348-1386,1457-1509`.
- A cobertura integral dos pares reais das três competências, inclusive os dois de 29/11, permanece [nao verificado].

## 2. ORDEM

**Conforme no fechamento normal.** `_vespera` consulta a entrada, os turnos já produzidos e os marcos. O `append(b)` em `cur["batidas"]` não altera esses insumos. Entre a captura de `_vespera_fecho` e o `_mk` final, os ramos intermediários que consomem a candidata terminam em `continue`. `app/ponto/turnos.py:1240-1289,1482-1509`.

Consequentemente, para a mesma trajetória de execução, o valor reutilizado corresponde ao que a main obteria naquele ponto. A regressão demonstrada no BLOQUEIA 1 decorre da trajetória modificada pelo novo teto consultado. `app/ponto/turnos.py:1438-1468,1506`.

## 3. LIMITES

| Guarda | Conferência |
|---|---|
| L-084 | Predicado preservado. A mudança dos marcos consultados pode mudar sua resposta. `app/ponto/turnos.py:1440-1455` |
| 732/733 min, previsto de 492 | 732 fecha sem aviso. 733 fecha com aviso. `app/ponto/tests/test_teto_vira_aviso.py:105-119` |
| 1.560/1.561 min, previsto de 492 | 1.560 fecha com aviso. 1.561 separa. `app/ponto/turnos.py:1457-1468` |
| O68b e O95 | Conservam os próprios tetos, pisos e guardas. Podem receber uma lista diferente em decorrência da alteração anterior. `app/ponto/turnos.py:1070-1088,1153-1173,1518-1519` |
| Absorção | Conserva o envelope e a guarda de proximidade. `app/ponto/turnos.py:1358-1383` |
| Par degenerado | Conserva o julgamento e a manutenção da entrada aberta. `app/ponto/turnos.py:1501-1504` |

**Previsto de 23 h:** confirmado pela leitura. E 08:00 → S 10:01 de D+1 produz 1.561 min, abaixo do teto diário de 1.620. A L-084 não devolve o teto ao envelope porque a entrada coincide com o marco. Main e cópia fecham diretamente no fluxo E→S, sem precisar do O68b. `app/ponto/turnos.py:85-89,1450-1468,1506`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

O teste corrigido preserva o comportamento anterior. O limite absoluto descrito em `x_4_conferencia.md` já possui essa exceção na main. [nao verificado]

## 4. CARIMBO

O escritor único é `_declara_excesso_do_teto`. Tem dois pontos de chamada, após a decisão de separar e após o fechamento efetivo. A candidata consumida como pausa não recebe o aviso de fechamento. `app/ponto/turnos.py:176-180,1465,1494-1509`.

O leitor valida o resultado final.

- Separado exige entrada aberta e saída órfã.
- Fechado exige as duas pontas do próprio turno.
- Deduplicação pela identidade do par, usando PK ou identidade de instância.
- Repareamento limpa o carimbo da saída antes de julgá-la novamente.

`app/ponto/turnos.py:183-220,1293-1294`.

As cópias por segmento recebem seus próprios carimbos e conservam os PKs. A lavra lê o resultado de `turnos_do_colab`. `app/ponto/turnos.py:1959-1973`, `app/ponto/services/teto_na_lista.py:61`.

**FILA 1 — Resultado anterior perde o aviso quando suas instâncias são repareadas.** Fechar E 17:30 → S 06:30, conservar a lista devolvida e reparear as mesmas instâncias com marcos corrigidos faz desaparecer também o aviso da lista anterior. O atributo pertence à saída compartilhada. O N8 verifica apenas o resultado novo após o repareamento. `app/ponto/turnos.py:199,1293-1294`, `app/ponto/tests/test_teto_vira_aviso.py:145-164`.

Não encontrei consumidor C9 em produção que conserve o resultado anterior nessas condições. Ocorrência real [nao verificado].

A busca na cópia não encontrou leitor remanescente de `_separada_pelo_teto`. O nome histórico da chave do snapshot permanece propositalmente. `app/ponto/services/teto_na_lista.py:18`, `app/ponto/turnos.py:183-220`.

## 5. DINHEIRO

**BLOQUEIA 2 — O PRONTO financeiro não está garantido, inclusive em configurações válidas com janela ativa.** O aval proíbe o aumento de HE paga sem decisão, excetuada a dobra pelo ciclo. `x_5_aval.txt:3-4`.

### N9 corrigido

**`None` é o valor correto. E o caso ainda morde.**

Com a janela desligada, as pontas efetivas são as batidas. Como `s_he == s`, `_gravar_base_da_he` escreve ambos os campos da base como `None`. `_trabalhado_da_base_da_he` interpreta esse estado lendo `minutos_trabalhados`, portanto 780 min. `app/ponto/motor_calculo_v2.py:281-285,1876-1878,1928-1930,1984-1992`.

A asserção corrigida preserva o contraexemplo financeiro de 288 min de HE, sendo 120 HE50 e 168 HE100. O RED fornecido registra falha do N9 e o controle corrigido registra 41 testes OK. `app/ponto/tests/test_teto_vira_aviso.py:387-399`, `x_6_red_mutantes.txt:14-36`.

### Configurações da janela

Para o dia comum da fixture, E 17:30 → S 06:30, previsto líquido de 432 min e 60 min de intrajornada suprimida:

| Configuração | Base efetiva da HE | HE paga |
|---|---:|---:|
| Janela ativa, ambas as pontas, piso zero, extra declarada zero | 492 | 0 |
| Janela ativa, saída desligada | 540 | 48 HE50 |
| Janela desligada | 780 | 120 HE50 + 168 HE100 |
| Sem cadastro aplicável ou vigência | 780 | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3053-3089,3147-3162`.

O piso cadastrado e a extra declarada também permitem minutos na base sem `DecisaoHE` individual. O teto da janela determina a acusação cadastral, enquanto o piso e a extra declarada governam o recorte. `app/ponto/janela_he.py:72-100,127-136`.

### Contraexemplo adicional com a janela integralmente ativa

Mesmos marcos 21:30–05:42, pausa declarada 01:00–02:00, dia comum, sem véspera apta e sem papel de ata que substitua as bordas. Batidas E 00:00 e S 22:00, ambas em D.

- Vão de 1.320 min, acima de 732 e dentro de 1.560.
- O pareador mede a entrada a 150 min da instância mais próxima do marco. A L-084 do pareador não afasta o teto.
- A main separa. A cópia fecha com aviso.
- O motor mede a entrada a 1.290 min do marco de D e a saída a 462 min do marco de D+1. Ambas excedem 180 min, pelo que a L-084 do motor desativa a janela.
- Com os mesmos 432 min previstos e 60 min suprimidos, a conta resulta em **828 min de HE**, sendo 120 HE50 e 708 HE100.

`app/ponto/turnos.py:332-345,1358-1383,1450-1468`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202,3147-3162`.

É um contraexemplo estático da interação entre os dois critérios de distância já existentes. Execução dessa fixture e existência de caso equivalente em produção [nao verificado].

### Caminho até a escrita

| Etapa | Sítio |
|---|---|
| Pareamento consumido pelo motor | `app/ponto/motor_calculo_v2.py:551,578` |
| Conversão do turno em período | `app/ponto/adaptador_motor.py:36-87` |
| Cálculo das rubricas | `app/ponto/motor_calculo_v2.py:3053-3162` |
| Publicação da pendência no espelho | `app/ponto/services/espelho.py:741-768,817` |
| Apuração de HE sem decisão | `app/ponto/services/he_pendente_lavrado.py:101-110` |
| Soma mensal | `app/ponto/motor_calculo_v2.py:345-355` |
| Escrita mensal | `app/ponto/services/fechamento.py:1217-1222,1417-1430` |
| Escrita diária pelo mesmo resultado | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:202-210,394-395` |

A retenção do exportador lê as pendências lavradas. No N9, a lista de pendências está vazia, pelo que essa porta não intercepta os 288 minutos por esse motivo. `app/ponto/tests/test_teto_vira_aviso.py:395-399`, `app/folha/export.py:1124-1145`.

A dobra da fixture N4, de 432 min, decorre da base de 492 menos 60 min suprimidos. O componente feriado integra a HE100 e é somado uma vez. `app/ponto/tests/test_teto_vira_aviso.py:332-339`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`.

### Exportadas

A guarda protege a competência 09/2026 nas empresas que efetivamente exportaram. O escritor mensal pula essas empresas e a porta de retrato diário também consulta a guarda. `app/ponto/services/fechamento.py:39-53,773-775,855-857`, `app/ponto/services/dia_pago.py:484-493`.

Fora da guarda, o recálculo genérico pode atingir o gravado de competência exportada, inclusive por evento, conforme L-113. `app/ponto/services/fechamento.py:759-765,1417,2266`, `app/docs/LEIS.md:160-161`.

O aval específico permite recalcular 10 e 11. A diferença da 10 vai ao DP. `app/docs/CORTES.md:714`, `x_5_aval.txt:2`.

Movimento efetivo do gravado, configurações reais das janelas e DIFF integral das competências 10, 11 e 12 [nao verificado]. O PRONTO financeiro continua pendente.

## 6. LISTA C9

- **Contador:** a medição usa `len(itens)` e a lista soma uma ocorrência por item efetivamente apresentado. A igualdade vale para o mesmo universo apresentado. `app/ponto/services/teto_na_lista.py:86-93`, `app/escala/services/cadastro_realidade.py:1136-1138,1165-1168`.
- **Dono:** a lavra monta `InsumosDoDono` por competência do dia do turno e consulta o juiz existente. O vínculo também é o do dia. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193`.
- **Snapshot antigo:** ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123`.
- **Idempotência sequencial:** chave histórica, escopo e data de referência preservados no `update_or_create`. O N8 cobra uma única linha após duas lavras. `app/ponto/services/teto_na_lista.py:101-108`, `app/ponto/tests/test_teto_vira_aviso.py:365-368`.
- **Texto:** as duas situações aparecem individualmente em português, com horários reais, cadastrados, duração e teto. `app/escala/services/cadastro_realidade.py:432-440`.

**FILA 2 — Cobertura parcial da lavra pode substituir o retrato anterior.** Se dois colaboradores forem medidos e um levantar exceção, a medição descarta seus itens, incrementa `erros` e prossegue. Com `--apply`, o comando grava o retrato parcial antes de sair com erro. A lista C9 consome seus itens normalmente. Comportamento herdado da main. `app/ponto/services/teto_na_lista.py:81-93,101-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`, `app/escala/services/cadastro_realidade.py:431-440`.

A idempotência concorrente de duas lavras iniciadas sem snapshot existente permanece [nao verificado]. A chave emprega `escopo_id=None`, campo anulável no modelo. `app/inteligencia/models.py:89,103-105`.

## 7. CLASSES DE REPROVAÇÃO E SELOS

| Classe | Resultado |
|---|---|
| Segundo juiz | Classe consultada no juiz existente. O leitor C9 valida o carimbo. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:199-218,1461-1462` |
| Segundo escritor | Carimbo e snapshot conservam suas respectivas portas. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A fatia não acrescenta leitura de relógio no pareador. `app/ponto/turnos.py:1438-1468` |
| Derivação paralela | A nova consulta usa `_data_do_turno` existente. `app/ponto/turnos.py:1439,324` |
| Dia civil × dia do turno | **BLOQUEIA 1**, demonstrado acima. `app/ponto/turnos.py:1439-1440` |
| Selo sem mordida | N9 corrigido mantém a mordida financeira. Os 12 mutantes apresentam mortes reportadas, excluído N9. `app/ponto/tests/test_teto_vira_aviso.py:387-399`, `x_6_red_mutantes.txt:2-14` |

### Último commit dos selos [nao verificado]

A retirada do registro civil corresponde ao sítio realmente retirado do fecho. O código atual consulta `_data_do_turno` e a projeção civil interna dessa função continua registrada. `app/ponto/turnos.py:1439-1440,294`, `app/ponto/tests/test_contract_no_batida_date.py:391,397-400`.

A troca de nome no registro de composição corresponde ao escritor existente. A composição já abrangia `_data_do_turno` e `turno_cruza_meia_noite`. Não identifiquei nova derivação civil independente escondida nessas alterações. `app/core/tests/test_medida_turno_do_par.py:140,157-159`, `app/core/medida_turno_do_par.py:380-389`.

**FILA 3 — Comentários desatualizados.** O cron ainda descreve a C9 como lavra exclusivamente dos separados. O comentário do fecho ainda afirma que o julgamento não muda decisão. A documentação de item por dia também precisa acompanhar a cardinalidade por par. `app/config/crons.py:556-558`, `app/ponto/turnos.py:1441-1442`, `app/escala/services/cadastro_realidade.py:78,107-112`.

A composição e a catraca por sítio após o último commit ainda não possuem execução demonstrada no anexo. A identidade Git também permanece [nao verificado], pois a cópia disponível não contém metadados Git. [nao verificado]

**Conclusão:** a mordida do N9 está correta. Os dois bloqueios são a regressão fora da classe e a possibilidade de aumento de HE sem decisão pelo escritor existente. O DIFF integral exigido pelo aval permanece [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 14:50 · sessao 04fe7e1e0599 · ORFAS-VOLTOU-REABRE-1812-1410 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a estratificacao e restringir o passivo L-130 antes do construtor | onde: app/chamados/services/validacao.py:415

**A. Conferência das premissas**

- BACKLOG.md:2247 confere. A brecha de nascimento e o universo do vigia estão comprovados em `app/chamados/models.py:3674` e `app/chamados/reconciliador.py:1842`.
- Os anexos sustentam 4.758 perguntas, 215 colaboradores, 353 carimbos, 269 respostas pelo juiz e quatro validadas. Em `indefinida`, são 127 respostas pelo juiz. A correção dos 44 também procede, pois o leitor exclui pais encerrados. Contagens efetivas em produção e quantidade de pais distintos [nao verificado]. `app/chamados/juizes.py:1783`, `app/chamados/services/disputa_emissao.py:2223`.
- Crescimento do contador, 1.454 em novembro e 964 em dezembro [nao verificado]. Isso não invalida a cura da origem.
- **Divergência nos 84:** x_4 cruza instante da coluna com resposta composta. A composta lê o instante do ato. Falta medir diretamente `respondida_sem_texto` para confirmar esse passivo. `app/chamados/models.py:5149`, `app/chamados/juizes.py:1770`.
- **Divergência nos 4.427:** a rota publicada é do colab-dia. Os 331 representam o residual detectado pela sonda. O complemento não comprova alcance individual de cada pergunta. `app/chamados/services/tarefa_do_dia.py:1198`.
- Existência do PROXIMO.md e conteúdo de `contrato_f1` [nao verificado].

**B. Escopo**

F1–F4 cabem no aval, incluindo a distribuição pelos donos conforme L-099 e L-129. Os três PROIBIDOS estão preservados no plano. A devolução indiscriminada das 84 amplia o alcance permitido pela L-130, que exige pergunta viva, competência aberta e ausência de validação e materialização. `app/docs/LEIS.md:124,151,153`, `app/chamados/services/validacao.py:415`.

**C. Lei viva**

- Corrigir o item 7 de x_2 pelas guardas da L-130.
- F4 deve respeitar C7 e a guarda de competência. `app/docs/CORTES.md:448`, `app/docs/LEIS.md:161`.
- A recusa de nascimento precisa preservar a ação do dia exigível. Hoje ela pode retirar também a elegibilidade à C11. `app/chamados/services/tarefa_do_dia.py:347`, `app/escala/services/cadastro_realidade.py:549`.

**D. PRONTO**

Verificável mediante:

- RED de nascimento com destino e preservação da ação do dia. `app/chamados/tests/test_emissao_reata_orfa.py:102`.
- Teste das quatro respostas 72012–72015 pela tela e POST existentes. `app/chamados/views.py:516`. Alcance efetivo em produção [nao verificado].
- Remedida do vigia pelo mesmo predicado, com conferência dos destinos terminais. `app/chamados/reconciliador.py:1842`.
- Bateria pela regra e DIFF monetário publicado antes do pouso. `app/docs/LEIS.md:159`, `app/ponto/services/diff_frota.py:45`.

perguntas de lei: 0

As divergências identificadas são de medição e aplicação de leis existentes. `CLAUDE.md:193`.

## 18/12 14:48 · sessao 9b072a2f9caa · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar selo e RED-CERTO, conferir demais selos | onde: bin/tests/test_suite_impacto.py:1021

## Entrega

- A raiz falsa recebe o `registro_job.py` real, com acesso às dependências da cópia julgada. (`bin/tests/test_volta_intermediaria_rc.sh:14-22`)
- O registro é direcionado para a pasta temporária, com conferência do destino antes das chamadas. (`bin/tests/test_volta_intermediaria_rc.sh:31-35`)
- A nova asserção exige os 40 registros terminados no destino temporário. (`bin/tests/test_volta_intermediaria_rc.sh:170-186`)
- Preservados os RCs, a igualdade exata do diagnóstico e os mutantes existentes. (`bin/tests/test_volta_intermediaria_rc.sh:84-169`)

## RED-CERTO

Mutantes propostos para certificação pela sessão.

| Mutante | Falha esperada |
|---|---|
| Substituir a abertura do registro por `if _JOB_ID=''; then` (`bin/volta_intermediaria.sh:31`) | Registros ausentes |
| Retirar o desvio de `REGISTRO_JOB_RAIZ` (`bin/tests/test_volta_intermediaria_rc.sh:14`) | Guarda recusa antes da escrita |
| Substituir o trap de fechamento por `:` (`bin/volta_intermediaria.sh:33`) | Registros sem estado terminado |

Execução dos mutantes [nao verificado].

## Censo dos demais selos

| Selo | Cópia da porta | Julgamento |
|---|---|---|
| `bin/tests/test_suite_impacto.py` | 112-115, 1044, 1075 | 1021, igualdade integral do stderr |
| `bin/tests/test_suite_motivo.sh` | 54 | 112, stderr |
| `bin/tests/test_suite_rota_pista.sh` | 41 | 351, stderr |
| `bin/tests/test_rm_com_guarda.sh` | 114 | 186, stderr |
| `bin/tests/test_suite_impacto_host_mundo.sh` | 170 | 354-355, saída combinada |
| `bin/tests/test_suite_pista_c16.sh` | 319 | 180, 200, saída combinada |
| `bin/tests/test_acorda.sh` | 359 | 424, 476, saída combinada e linha exata |
| `bin/tests/test_suite_pouso_na_pista.sh` | 1009 | 357, 635, trecho exato do stdout |

O caso de `test_suite_impacto.py:1021` apresenta a mesma vulnerabilidade à mensagem adicional do registro. Resultado em execução [nao verificado].

Há também cópias destinadas à extração de funções ou importação de código em `test_sombra_captura_teste.sh:15`, `test_sombra_bloco_falhou_rc.sh:15`, `test_pista_certifica.sh:66` e `test_rc_sem_colher.sh:90-91`.

## Conferência

- `bash -n`, compilação em memória dos blocos Python e `git diff --check` passaram. (`bin/tests/test_volta_intermediaria_rc.sh:1-188`)
- `/tmp` retornou sistema de arquivos somente leitura. Execução do selo e isolamento efetivo [nao verificado].
- A varredura final encontrou somente `app/.git` e `bin/.git`. O único arquivo modificado é `bin/tests/test_volta_intermediaria_rc.sh`.

LEI-AKITA: origem=volta intermediaria, testemunha=registro do job, RED=bin/tests/test_volta_intermediaria_rc.sh, quem-mais-le=ninguem na fatia a, juizes novos=0, padrao=n/a (instrumento).

_4311 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
