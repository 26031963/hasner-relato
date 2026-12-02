# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 20:31** · publicado em **02/12/2026 20:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 20:31 · sessao 4fe976276b77 · TURNO-ABERTO-CLASSE · leitura · origem=Code

**A apply_v4 fica bloqueada no pré-commit.** Com as portas da cópia, o delta autoritativo de `EVENTOS_FOLHA` precisa ler o pós-ato na mesma transação que ainda detém as travas. O motor busca `CelulaDia`, `Batida` e `Justificativa` no banco. O `apply_=False` do cartório devolve contadores e omite parte dos efeitos que produzem esse pós-ato. O comparador de frota existente também calcula, executa a mutação, recalcula na mesma transação e desfaz. Tratei o recálculo mensal de um único colaborador como sujeito à exigência de ficar fora da trava. `app/ponto/services/fechamento.py:528-532,706-708,725-738,765-770` · `app/ponto/services/cartorio.py:1016-1039,2106-2134` · `app/ponto/services/diff_frota.py:71-89`

O pré-check de leitura consegue provar o recorte 21/4, a situação da exportação e os seis hashes 09/10. Para o TXT, o raspado só tem o resultado da comparação **depois do lote dentro da transação**, sem o conteúdo ou uma referência independente para o pré-check. O montador ainda consulta a classificação e as datas de falta mesmo quando recebe os fechamentos calculados. Também falta prova do delta intermediário nos colaboradores com dois chamados. `ensaio5_sombra.out:3-38,40-138` · `app/folha/export.py:795-850`

### Onde entraram os 27,163 s

Numerei o anexo colado a partir de `99 objects imported` como linha 1. Os anexos físicos e a linha física de `ensaio5.py` na cópia estão [nao verificado].

| Fase | O que entra na medição da v3 | Tempo da fase |
|---|---|---|
| Foto | A gravação inicial da foto e a leitura do arquivo vêm antes do cronômetro. A nova captura e a revalidação entram na janela. `ensaio5.py`, `main` e `apply11` [nao verificado] · `ensaio5_sombra.out:3,39` | [nao verificado] |
| Motor antes do ato | `folha_antes` é calculada antes de `inicio`, no mesmo bloco de leitura do plano e dos hashes iniciais. `ensaio5.py`, `apply11` [nao verificado] · `app/ponto/services/fechamento.py:528-532` · `ensaio5_sombra.out:33-38` | [nao verificado] |
| Ato por chamado | Os 21 julgamentos, drenagens de callbacks e guardas por chamado entram na janela. `ensaio5_sombra.out:40-109` · `app/chamados/services/foto_e4b.py:30-84` | [nao verificado] |
| Leitura posterior | Entram a foto pós-ato, o recálculo das três fatias de folha, a conferência de eventos e hashes e as guardas finais. As linhas `EVENTOS_FOLHA` aparecem depois que `folha(escopo)` já retornou. `ensaio5.py`, `apply11` e `conferir_folha` [nao verificado] · `ensaio5_sombra.out:110-140` | [nao verificado] |
| TXT | A montagem inicial vem junto de `folha_antes`. A montagem posterior e o diff entram na janela medida. `ensaio5.py`, `folha` e `conferir_folha` [nao verificado] · `app/folha/export.py:795-850` · `ensaio5_sombra.out:128,131` |

O anexo mede **27,163 s até a guarda** e **39,243 s sob trava**, com **0,008 s de aquisição**. Os dois intervalos têm pontos de partida diferentes. A compensação, suas conferências e a saída da transação vêm depois da guarda. A duração isolada da compensação está [nao verificado]. `ensaio5_sombra.out:140-141,381-383`

### Reversão e recibo DP

`atualizado_em` do chamado e `insumos_em`/`julgada_em` da célula ficaram diferentes nos **21**. Além deles, os campos por chamado estão abaixo. O anexo mostra **sete** resíduos explícitos de `status_local`. O oitavo do resumo está [nao verificado]. Nas quatro células com `veredito` residual, três também têm `status_dia` residual e duas têm `ata` residual. `ensaio5_sombra.out:221-241,323-343`

| ch | emp | colab | dia | cel | E | S | Resíduos além dos comuns | Fonte |
|---:|---:|---:|---|---:|---:|---:|---|---|
| 37274 | 3 | 165 | 2026-11-05 | 128345 | 147155 | 147476 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `ata,impressao,protestos,status_dia,status_rotulo,veredito,veredito_em` | `ensaio5_sombra.out:43,221,325` |
| 37387 | 2 | 941 | 2026-11-06 | 130040 | 147543 | 154093 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `impressao,status_dia,status_rotulo,veredito,veredito_em` | `ensaio5_sombra.out:48,222,334` |
| 37586 | 2 | 833 | 2026-11-07 | 129545 | 148417 | 148489 | Campos comuns | `ensaio5_sombra.out:51,223,328` |
| 37589 | 2 | 869 | 2026-11-07 | 129483 | 148449 | 148500 | Campos comuns | `ensaio5_sombra.out:54,224,326` |
| 38278 | 2 | 670 | 2026-11-10 | 138363 | 150796 | 150949 | Campos comuns | `ensaio5_sombra.out:57,225,340` |
| 38289 | 2 | 877 | 2026-11-10 | 129951 | 150841 | 151471 | Campos comuns | `ensaio5_sombra.out:60,226,332` |
| 38343 | 2 | 296 | 2026-11-10 | 137154 | 151329 | 151774 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `impressao,protestos,veredito,veredito_em` | `ensaio5_sombra.out:66,227,339` |
| 38536 | 2 | 340 | 2026-11-11 | 132928 | 152420 | 152740 | CH `status_local`. Cel `impressao` | `ensaio5_sombra.out:69,228,336` |
| 38675 | 2 | 1003 | 2026-11-12 | 142995 | 152784 | 152912 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:71-72,229,342` |
| 38693 | 2 | 428 | 2026-11-12 | 134428 | 152648 | 152940 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:74-75,230,337` |
| 38947 | 2 | 1038 | 2026-11-13 | 144142 | 154430 | 154805 | Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:77-78,231,343` |
| 39041 | 2 | 833 | 2026-11-14 | 129552 | 154764 | 154852 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:80-81,232,329` |
| 39044 | 2 | 869 | 2026-11-14 | 129490 | 154820 | 154917 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:83-84,233,327` |
| 39045 | 2 | 985 | 2026-11-14 | 127393 | 154741 | 154859 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:86-87,234,323` |
| 39078 | 2 | 947 | 2026-11-14 | 129831 | 154821 | 163479 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `ata,impressao,protestos,status_dia,status_rotulo,veredito,veredito_em`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:90-91,235,330` |
| 39085 | 2 | 877 | 2026-11-14 | 129955 | 155009 | 155369 | CH `status_local`. Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:93-94,236,333` |
| 39679 | 2 | 934 | 2026-11-17 | 130423 | 158019 | 158366 | CH `status_local`. Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:96-97,237,335` |
| 39755 | 2 | 55 | 2026-11-18 | 136821 | 158245 | 158438 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:99-100,238,338` |
| 39759 | 2 | 670 | 2026-11-18 | 138371 | 158295 | 158929 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:102-103,239,341` |
| 39760 | 2 | 947 | 2026-11-18 | 129835 | 158302 | 159568 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:105-106,240,331` |
| 40131 | 2 | 983 | 2026-11-20 | 127895 | 160345 | 160838 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:108-109,241,324` |

- Nas 13 justificativas restaram `descricao` e `status`. Nas 20 perguntas restou `julgado_em`. As perguntas 54547, 56532 e 56545 também retiveram `materializada_em`, `materializada_por_id` e `via_resolucao`. As duas últimas também retiveram `veredito_lavrado`. A associação histórica dos PKs de Justificativa, Pergunta, Followup e Log a cada chamado está [nao verificado]. A porta de rejeição identifica a justificativa pela origem ou pelo ponteiro do chamado. `ensaio5_sombra.out:242-274,368-380` · `app/ponto/services/justificativa.py:279-289,348-355`
- A trilha residual soma **48 `LogAuditoria`** (27 do ato, 21 da compensação), **13 `FollowupChamado`** do ato e **24 `EventoCelula`** (7 do ato, 17 da compensação). Os IDs dos eventos são atribuíveis pelas linhas `EVENTO_CELULA` de cada fase. `ensaio5_sombra.out:40-109,141-220,242-254,275-322,344-367`
- Uma reversão pós-commit exigiria os valores anteriores por tabela e PK, a conferência do estado corrente contra a foto pós-ato para detectar escritas posteriores, uma porta autorizada para repor os campos e uma decisão explícita sobre como tratar as trilhas e os eventos já consumidos. A compensação medida retira a chave do contexto, pede a reabertura pelas guardas atuais e julga de novo. Uma porta de reposição exata para esse conjunto está [nao verificado]. `app/chamados/services/contexto.py:108-128` · `app/chamados/models.py:1456-1471,1503-1518` · `app/ponto/services/cartorio.py:2078-2134` · `app/chamados/reconciliador.py:1464-1477`

A tabela é o recibo do **ensaio**. A lista de chamados com commit confirmado para o DP é **vazia**. Os 21 registros são `FECHOU_EM_TRANSACAO`, e a última linha é `APPLY_V3_CANCELADO`. `ensaio5_sombra.out:40-109,383` [nao verificado]

### Script completo para o ensaio em sombra

O lançador abaixo reutiliza as definições do `ensaio5.py` fornecido. Aceita exclusivamente o envelope de sombra, mantém a foto em memória e declara o bloqueio do apply. Em `ENSAIO_COMPLETO=True`, mede a janela por chamado e a retenção até o rollback externo. Em `False`, cada chamado tem seu próprio `atomic(durable=True)`, com `transaction_timeout` de 5 s e rollback, para medir a unidade isolada. Liberar um savepoint bem-sucedido conserva as travas no ensaio cumulativo. A ordem continua Empresa → Colaborador → fio. A FK da batida aponta para o Colaborador travado. Execução, duração e resultados deste script [nao verificado]. `app/folha/export.py:582-611` · `app/chamados/services/trava_do_colaborador.py:16-25` · `app/chamados/models.py:2932-2955,2975-3005` · `app/ponto/models.py:25` · `app/ponto/registro_batida.py:170-181` · `bin/sombra_db.sh:45`

```python
import ast
import io
from contextlib import contextmanager, redirect_stdout
from pathlib import Path
from time import monotonic
from types import SimpleNamespace

ENSAIO_COMPLETO = True
ANEXO = Path("ensaio5.py")
LIMITE_S = 5.0

HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


def carregar_anexo():
    arvore = ast.parse(ANEXO.read_text(encoding="utf-8"), filename=str(ANEXO))
    inicios = [
        i for i, no in enumerate(arvore.body)
        if isinstance(no, ast.Import) and [n.name for n in no.names] == ["json"]
    ]
    fins = [
        i for i, no in enumerate(arvore.body)
        if isinstance(no, ast.FunctionDef) and no.name == "apply11"
    ]
    if len(inicios) != 1 or len(fins) != 1 or inicios[0] >= fins[0]:
        raise ValueError("estrutura_do_ensaio5")

    funcoes = {
        "exigir", "emitir", "serializar", "tabela", "valores", "sql",
        "envelope", "consultas_do_fio", "foto_reversao", "conferir_foto",
        "hhmm", "hora_nomeada", "preparar", "escopo_folha", "hashes_mensais",
        "conferir_protegidos", "perguntas", "identidade", "fora_do_grupo",
        "nome_callback", "drenar", "cercar", "aplicar", "conferir_eventos",
        "snapshot", "verificar_exportacao",
    }
    classes = {"Fora", "FilaMedida"}
    nos = []
    for no in arvore.body[inicios[0]:fins[0]]:
        if isinstance(no, (ast.Import, ast.ImportFrom, ast.Assign)):
            nos.append(no)
        elif isinstance(no, ast.FunctionDef) and no.name in funcoes:
            nos.append(no)
        elif isinstance(no, ast.ClassDef) and no.name in classes:
            nos.append(no)

    destino = {"__name__": "ensaio5_definicoes"}
    modulo = ast.Module(body=nos, type_ignores=[])
    exec(compile(modulo, str(ANEXO), "exec"), destino)
    if not (funcoes | classes) <= destino.keys():
        raise ValueError("definicoes_ausentes")
    destino.update(ENSAIO=True, SO_FOTO=False, ENSAIO_COMPLETO=ENSAIO_COMPLETO)
    return SimpleNamespace(**destino)


@contextmanager
def tempo(v, fase, **campos):
    inicio = monotonic()
    try:
        yield
    finally:
        v.emitir("TEMPO_FASE", fase=fase, segundos=round(monotonic() - inicio, 3),
                 **campos)


def ler_folha(v, fase):
    escopo = v.escopo_folha()
    resultado = {}
    for (mes, ano), emp, grupo in (
        (v.COMP11, 2, escopo[2]),
        (v.COMP11, 3, escopo[3]),
        (v.COMP12, 2, {983: escopo[2][983]}),
    ):
        cids = sorted(grupo)
        with tempo(v, f"MOTOR_{fase}", emp=emp, mes=mes, colabs=cids):
            fechamentos = v.recalcular_fechamento_mes(
                mes, ano, empresa_id=emp, colaborador_ids=cids,
                somente_leitura=True, lavrar_dias_pagos=False,
                retornar_objeto=True, propagar_falha=True,
            )
            v.exigir(set(fechamentos) == set(cids), f"universo_folha:{emp}:{mes}")
            eventos = {
                cid: dict(v.eventos_do_fechamento_da_competencia(fech))
                for cid, fech in fechamentos.items()
            }

        txt, entra = None, None
        if (mes, ano) == v.COMP11:
            with tempo(v, f"TXT_{fase}", emp=emp, mes=mes):
                empresa = next(iter(grupo.values())).empresa
                linhas, entra = v.montar_linhas_export(
                    empresa, mes, ano, fechamentos=list(fechamentos.values()),
                )
                txt, entra = tuple(linhas), frozenset(entra)
        resultado[emp, mes, ano] = (eventos, txt, entra)
    return resultado


def conferir_folha_do_rollback(v, antes, depois):
    erros = []
    v.exigir(antes.keys() == depois.keys(), "escopo_folha_divergiu")
    for (emp, mes, ano), (ev_a, txt_a, entra_a) in sorted(antes.items()):
        ev_b, txt_b, entra_b = depois[emp, mes, ano]
        v.exigir(ev_a.keys() == ev_b.keys(), f"colabs_folha_divergiram:{emp}:{mes}")
        for cid in sorted(ev_a):
            a, b = ev_a[cid], ev_b[cid]
            delta = {
                k: {"antes": a.get(k, 0), "depois": b.get(k, 0)}
                for k in sorted(a.keys() | b.keys()) if a.get(k, 0) != b.get(k, 0)
            }
            v.emitir("EVENTOS_FOLHA", fase="APOS_ROLLBACK", emp=emp, colab=cid,
                     mes=mes, ano=ano, delta=delta)
            if delta:
                erros.append(f"evento:{emp}:{mes}:{cid}")
        if txt_a is not None:
            with tempo(v, "DIFF_TXT_APOS_ROLLBACK", emp=emp, mes=mes):
                conteudo_a = v.conteudo_do_txt(txt_a)
                diff = v.diff_de_linhas(conteudo_a, txt_b)
                zero = (
                    diff["mesmo_multiset"] and entra_a == entra_b
                    and conteudo_a == v.conteudo_do_txt(txt_b)
                    and not any(diff[k] for k in (
                        "por_chave", "datas_por_chave", "porta_moveu",
                        "desconhecidas", "datas_sem_dono",
                    ))
                )
                v.emitir("DIFF_TXT", fase="APOS_ROLLBACK", emp=emp, mes=mes, ano=ano,
                         valor=int(not zero), rubricas=len(diff["por_chave"]),
                         datas=len(diff["datas_por_chave"]),
                         portas=len(diff["porta_moveu"]),
                         elegibilidade=len(entra_a ^ entra_b))
                if not zero:
                    erros.append(f"txt:{emp}:{mes}")
    v.exigir(not erros, ",".join(erros))


def leitura_global(v, agora, fase):
    with v.transaction.atomic(durable=True):
        v.sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        v.verificar_exportacao()
        with tempo(v, f"PLANO_{fase}"):
            plano, fora = v.preparar(agora)
        v.exigir(set(plano) == v.FECHAM and set(fora) == v.FORA_ESPERADO,
                 "recorte_global")
        with tempo(v, f"FOTO_{fase}"):
            foto = v.foto_reversao()
        with tempo(v, f"HASH_09_10_{fase}"):
            hashes = v.hashes_mensais(fase)
        v.exigir(hashes == HASH_RECIBO, "hash_09_10_divergiu_do_recibo")
        folha = ler_folha(v, fase)
    return plano, foto, folha


def foto_unitaria(v, cid):
    qs = v.consultas_do_fio([cid])
    for modelo in (v.Batida, v.CelulaDia, v.EventoCelula):
        qs[modelo] = modelo.objects.filter(colaborador_id=cid)

    sujeitos = v.Q(pk__in=[])
    for modelo, consulta in qs.items():
        sujeitos |= v.Q(modelo=modelo.__name__, objeto_id__in=consulta.values("pk"))
    qs[v.LogAuditoria] = v.LogAuditoria.objects.filter(sujeitos)
    return {
        v.tabela(modelo): {linha["pk"]: linha for linha in v.valores(consulta)}
        for modelo, consulta in qs.items()
    }


def conferir_unidade(v, pk, antes, depois, eventos):
    v.exigir(antes[v.tabela(v.Batida)] == depois[v.tabela(v.Batida)],
             f"batida_divergiu:{pk}")
    for modelo, alvo in ((v.CH, pk), (v.CelulaDia, v.LOTE[pk][2])):
        nome = v.tabela(modelo)
        a = {k: r for k, r in antes[nome].items() if k != alvo}
        b = {k: r for k, r in depois[nome].items() if k != alvo}
        v.exigir(a == b, f"outra_linha_mudou:{nome}:{pk}")

    nome = v.tabela(v.EventoCelula)
    a, b = antes[nome], depois[nome]
    v.exigir(b.keys() - a.keys() == eventos and all(b.get(k) == r for k, r in a.items()),
             f"inventario_evento_celula:{pk}")


def conferir_fila(v, pks):
    callbacks = [entrada[1] for entrada in v.DB.run_on_commit]
    tipos = (v._TravaDoColaborador, v._TravaDaEntrega)
    v.exigir(all(type(cb) in tipos for cb in callbacks), "callback_residual")
    v.exigir(
        v.Counter(cb.cid for cb in callbacks if type(cb) is tipos[0])
        == v.Counter({v.LOTE[pk][1] for pk in pks}), "sentinelas_colaborador",
    )
    v.exigir(
        v.Counter(cb.empresa_id for cb in callbacks if type(cb) is tipos[1])
        == v.Counter({v.LOTE[pk][0] for pk in pks}), "sentinelas_entrega",
    )


def compensar_um(v, pk, item, agora, antes, ato, eventos):
    cel = item[0]
    ch = v.CH.objects.select_related("colaborador__empresa").get(pk=pk)
    nome = v.tabela(v.CH)
    antigo = antes[nome][pk]["contexto_json"] or {}
    aplicado = ato[nome][pk]["contexto_json"] or {} [nao verificado]
    pg_ids = v.identidade(v.perguntas(pk))
    externo = v.fora_do_grupo(ch, cel.data, pg_ids)
    chave = "marcos_faltantes"

    with v.cercar("COMPENSACAO", pk, cel, eventos):
        retirou = False
        if chave in aplicado and (chave not in antigo or antigo[chave] != aplicado[chave]): [nao verificado]
            retirou = v.retirar_contexto(ch, chave)
        reabriu = ch.reabrir()
        resultado = v.julgar_celula(
            ch.colaborador, cel.data, agora=agora, apply_=True, forcar=True,
        )
        v.emitir("COMPENSACAO", ch=pk, retirou=retirou, reabriu=reabriu,
                 julgou=bool(resultado and resultado["julgadas"]))

    v.exigir(v.fora_do_grupo(ch, cel.data, pg_ids) == externo,
             f"compensacao_fora_do_grupo:{pk}")


def relatar_residuos(v, pk, antes, ato, pre_comp, pos_comp):
    faltante = object()
    campos = []
    for nome in sorted(antes):
        a, b, c, d = (foto[nome] for foto in (antes, ato, pre_comp, pos_comp))
        for chave in sorted(a.keys() | b.keys() | c.keys() | d.keys()):
            x, y, z, w = (lado.get(chave, {}) for lado in (a, b, c, d))
            consultar = x.keys() | y.keys() | z.keys() | w.keys()
            restantes = sorted(
                k for k in consultar
                if x.get(k, faltante) != w.get(k, faltante)
                and (
                    x.get(k, faltante) != y.get(k, faltante)
                    or z.get(k, faltante) != w.get(k, faltante)
                )
            )
            if restantes:
                campos.append({
                    "tabela": nome, "pk": chave, "nao_voltou": restantes,
                    "linha_antes": chave in a, "linha_ato": chave in b,
                    "linha_compensada": chave in d,
                })
    v.emitir("REVERSAO_PENDENTE", fase="ENSAIO", ch=pk, campos=campos,
             necessario="va

[truncado em 20000 de 28023 caracteres]

## 02/12 20:27 · sessao 06020095290a · - · - · origem=Ronald (tmux)

- Use `travar_entrega(emp)` antes de `PG.trava_na_ordem(cid, chamados=[pk], abertas_do_colaborador=True)`. A primeira usa `FOR NO KEY UPDATE` da Empresa e registra a sentinela. A segunda usa `FOR UPDATE` do Colaborador e adquire Disputa, Chamado e Pergunta pela ordem existente. A porta de batida insere no modelo com FK para esse Colaborador. `app/folha/export.py:599–611`, `app/chamados/models.py:2932–2955,2975–3005`, `app/ponto/models.py:25`, `app/ponto/registro_batida.py:170–181`.
- Um savepoint revertido solta as travas adquiridas nele e descarta as sentinelas correspondentes. No ensaio cumulativo, savepoints bem-sucedidos mantêm as travas até o rollback externo. Meça `ato_s` por chamado e, separadamente, a retenção até o rollback. Para a unidade que commita, aplique `transaction_timeout` da sessão antes de abrir o `atomic(durable=True)`, `lock_timeout` curto dentro e cronômetro até a saída. O teto observado da apply_v4 permanece [nao verificado]. `app/chamados/services/trava_do_colaborador.py:16–25`, `app/folha/export.py:582–593`, `ensaio5_sombra.out:382`.
- `medir_callbacks` confere identidade do código dos receivers e drena inclusive a cauda que eles enfileiram. Reserve a sentinela de entrega antes do índice inicial e verifique a fila exata ao fechar a unidade. Preserve o veto de DML em estado próprio, pois a precedência do cartório captura exceções internamente. `app/chamados/services/foto_e4b.py:30–84`, `app/ponto/services/cartorio.py:2124–2131`.
- A mesma transação lê o pós-ato autoritativo porque o fechamento carrega células e justificativas do banco e injeta a ata no motor. O comparador de frota existente mede antes, chama a mutação e mede depois na mesma transação que desfaz. O modo `apply_=False` não lavra o estado necessário. Uma checagem unitária autoritativa antes do commit exige a leitura pós-ato dentro da unidade com a interface atual. O TXT acrescenta classificação e datas do estado corrente. `app/ponto/services/fechamento.py:528–532,699–708,765–770,847–860`, `app/ponto/services/diff_frota.py:71–89`, `app/ponto/services/cartorio.py:1020–1039,1118–1126`, `app/folha/export.py:795–809,816–850`.
- Pela numeração do anexo colado, começando em `99 objects…`, a foto revalidada está em `ensaio5_sombra.out:39`, os atos em `:40–109`, o motor/TXT em `:110–132`, os hashes posteriores em `:133–138`, a guarda aos 27,163 s em `:140`, a compensação em `:141–380` e o tempo sob trava de 39,243 s em `:382`. Tempos por fase e por chamado estão [nao verificado].
- A justificação por chamado se atribui com a FK `chamado_origem` ou o ponteiro `justificativa_relacionada` na foto. A porta grava somente `status` e `descricao` nessa rejeição. O recorte de `COMPENSACAO_DIFF` fornece os PKs e campos, e o DML aponta os 13 chamados, mas a ligação individual entre essas duas listas permanece [nao verificado] sem a foto. `app/ponto/services/justificativa.py:279–289,347–355`, `ensaio5_sombra.out:368–380`.

## 02/12 20:27 · sessao 961b46a13946 · - · - · origem=Ronald (tmux)

O raspado mostra sete resíduos em `status_local`: 37274, 37387, 38343, 38536, 39078, 39085 e 39679. Todos os 21 mantêm diferenças em `atualizado_em`. Os quatro com `reabriu=false` também mantêm `resolvido_em`, `urgencia`, `urgencia_original` e `via_encerramento`. `ensaio5_sombra.out:141–241`.

As quatro células com `veredito` residual são 128345, 129831, 130040 e 137154. `status_dia` e `status_rotulo` aparecem nas três primeiras, `ata` nas duas primeiras. Todas as 21 mantêm `insumos_em` e `julgada_em`. `ensaio5_sombra.out:323–343`.

Há 27 entradas de auditoria do ato e 21 da compensação, 13 follow-ups do ato, sete eventos do ato e 17 da compensação. Só os eventos trazem a associação explícita de PK ao chamado. PG, Justificativa, Followup e Log exigem a fotografia de campos/vínculos por chamado para associar seus PKs históricos sem inferência. `ensaio5_sombra.out:40–109,141–220,242–322,344–380`. A rejeição automática seleciona justificativas pendentes por origem ou pelo ponteiro do chamado e grava `status`/`descricao`. `app/ponto/services/justificativa.py:267–288,348–356`.

Uma reversão exata exigiria os valores anteriores por PK, conferência dos valores atuais para detectar escrita posterior, autorização para restaurá-los e tratamento auditado dos efeitos de trilha e outbox. A compensação medida retira uma chave do contexto e pede nova decisão de reabertura e de julgamento. `app/chamados/services/contexto.py:108–128`, `app/chamados/models.py:1456–1471,1503–1518`, `app/ponto/services/cartorio.py:2078–2134`. O consumidor da outbox pode reprocessar o estado corrente após commit. `app/chamados/reconciliador.py:1464–1477`. O raspado comprova fechamento dentro da transação e cancelamento do ensaio. `ensaio5_sombra.out:40–109,383`.

## 02/12 20:26 · sessao 7f09accf5e77 · - · - · origem=Ronald (tmux)

O delta autoritativo por chamado exige acesso ao estado pós-ato antes do commit. A porta canônica consulta CélulaDia, Batida e Justificativa no ORM e não recebe uma projeção do estado pós-ato. O `apply_=False` do cartório omite a lavra e devolve contadores. Assim, a leitura fica na própria transação ou vira uma verificação após commit. `app/ponto/services/fechamento.py:528-532,706-708,725-769`; `app/ponto/services/cartorio.py:1905-1932,2106-2134`.

Se “pesada” significar só a varredura global, a varredura e o TXT podem ficar fora, com recálculo pós-ato restrito ao CID dentro da transação. Ele ainda usa o mesmo motor mensal. O tempo abaixo de 5 s por chamado é [nao verificado]. `app/ponto/services/fechamento.py:615-620,1896-1904`.

A pré-checagem TXT pode comparar a leitura atual com uma referência independente do mesmo escopo. A verificação de ausência de alteração pelo ato exige estado pós-ato, e o raspado contém contadores, sem bytes ou hashes do TXT. Convém comparar também `entra_ids`: `porta_moveu` considera matrículas representadas por linhas e pode omitir uma entrada/saída sem rubricas. `app/folha/export.py:795-850`; `app/folha/services/vigia_txt.py:149-197`; referência física do raspado [nao verificado].

Savepoint liberado conserva as travas até o fim da transação externa. Rollback do savepoint solta as travas adquiridas nele e desfaz as escritas correspondentes. Logo, o ensaio cumulativo pode medir trabalho por chamado, mas a duração real da retenção precisa incluir o período até o rollback externo. `app/chamados/services/trava_do_colaborador.py:17-22`; `app/chamados/models.py:2934-2941`; `app/folha/export.py:582-586`.

## 02/12 20:22 · sessao 2bb80c21b4dd · TURNO-ABERTO-CLASSE · leitura · origem=Code

**O `apply_v3` abaixo é uma revisão estática.** Li a cópia e o dado raspado. A execução do script, o tempo da nova janela de trava, os valores da comp. 12 e o resultado da compensação estão [nao verificado].

1. **Caminho completo.** Com `ENSAIO=True`, `SO_FOTO=False`, `ENSAIO_COMPLETO=True`, o mesmo processo grava a foto em `/app/logs`, relê o JSON, revalida, executa o ato e suas guardas, ensaia a compensação e dá rollback. Depois, uma transação vazia exercita o despacho real dos sentinelas. Com `True, False, False`, roda o ensaio simples sem arquivo nem compensação. Com `False, True, False`, só grava a foto de produção. Com `False, False, False`, relê a foto e executa o apply. As demais combinações abortam. `--rodar` executa o arquivo em um shell Django no schema `juliani`, com `/app/logs` em tmpfs. O indicador de sucesso do ensaio é `ENSAIO_COMPLETO_DESFEITO`. [bin/sombra.sh:182](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/bin/sombra.sh:182) [bin/sombra.sh:483](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/bin/sombra.sh:483) [nao verificado]
2. **Guardas.** A cópia de `medir_callbacks` executa os callbacks admitidos dentro da transação e limpa a cauda medida. O script imprime a lista efetivamente lida pelo medidor, exige a fila final com exatamente um sentinela por empresa e por colaborador do recorte, e aborta por divergência dos conjuntos, dos eventos ou do TXT. Usei igualdade do conteúdo final do TXT, incluindo ordem, além do DIFF. O anexo registra 21 fechamentos, quatro `FORA` e deltas vazios na comp. 11. A lista de callbacks da rodada anterior está [nao verificado]. [app/chamados/services/foto_e4b.py:30](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/foto_e4b.py:30) [app/folha/services/vigia_txt.py:185](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/folha/services/vigia_txt.py:185)
3. **Trava e batida.** Os dois objetos são sentinelas sem efeito. A trava real de entrega é `FOR NO KEY UPDATE` na `Empresa`. A do colaborador é `FOR UPDATE` no `Colaborador`, seguida das travas em disputa e chamado e, quando solicitadas, pergunta. A batida de chão passa pela exceção da guarda de competência, mas o `INSERT` tem FK para o colaborador e pode esperar pelo `FOR UPDATE`. O `post_save` também chama o reconciliador síncrono, que pode pedir a mesma trava. Uma requisição pode esperar mais de 30 s. No `gthread`, `timeout=30` é do worker e a cópia documenta uma requisição de 152 s que voltou 200. Mantive um único commit, tirei a leitura inicial do motor e a preparação da janela de travas, e limitei a transação de produção a 25 s no servidor. A leitura inicial só vale se o snapshot continuar igual quando as travas forem obtidas. A checagem é conservadora e pode abortar por atividade concorrente fora do lote. Os 31,076 s são do anexo anterior. A nova duração e o DDL efetivo da FK em produção estão [nao verificado]. [app/folha/export.py:582](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/folha/export.py:582) [app/chamados/models.py:2975](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:2975) [app/ponto/models.py:25](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/models.py:25) [app/ponto/registro_batida.py:147](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/registro_batida.py:147) [app/ponto/signals.py:211](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/signals.py:211) [app/chamados/reconciliador.py:567](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/reconciliador.py:567) [app/gunicorn.core.conf.py:3](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/gunicorn.core.conf.py:3) [app/holerite/views.py:597](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/holerite/views.py:597)
4. **Borda.** O script exige `40131 / 983 / 20-11` na comp. 11, verifica que o dia seguinte pertence à 12 e mede os eventos do 983 nessa competência. Compara seis hashes SHA-256 de linhas integrais de `FechamentoMensal`, um por par empresa e competência, para 09 e 10 nas empresas 2, 3 e 4. Os hashes e o delta da 12 estão [nao verificado]. [app/ponto/services/fechamento.py:1747](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/services/fechamento.py:1747) [app/ponto/models.py:401](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/models.py:401)
5. **Leis.** Mantive os critérios do anexo. Cada chamado imprime os marcos nomeados no contexto original, se falta `entrada_timestamp` e o total de turnos ancorados no dia. Qualquer dos 21 que incida na lei 1 ou na 2 impede o ato. O anexo mostra `marcos=-` nos 21, mas não fornece a contagem de turnos por chamado. O marco de pouso usado pelo anexo está em [app/docs/RELATO.md:13741](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/docs/RELATO.md:13741). A contagem da nova rodada está [nao verificado].
6. **EventoCelula.** O modelo não tem coluna de tipo nem payload de notificação. O script imprime cada PK inserida com `tipo=lavra_ou_reprocessamento_interno`, confere o destino e veta emissão de cobrança, criação de chamado/pergunta/disputa e tentativas de push durante o ato. O anexo dá as contagens 296:3, 941:2, 165:1 e 947:1. O consumidor assíncrono pode reler o colaborador e executar outras portas depois de um commit real. Os efeitos concretos desse consumo após o apply estão [nao verificado]. [app/escala/models.py:1858](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/escala/models.py:1858) [app/ponto/portas/celula.py:981](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/portas/celula.py:981) [app/chamados/reconciliador.py:1505](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/reconciliador.py:1505)
7. **Reversão.** Completo a frase assim. “A restauração integral da foto, incluindo a ata anterior, os carimbos, o estado das perguntas e as trilhas, é garantida para as linhas transacionais pelo rollback antes do commit. Depois do commit, a compensação pelas portas existentes relavra o estado e deve ser comparada com a foto campo a campo.” A reabertura pode recusar e, quando aceita, leva o chamado a `em_analise`, inclusive se antes estava `aberto`. A relavra recalcula a ata e carimba o julgamento. Uma restauração integral pós-commit exigiria uma porta própria capaz de repor os estados históricos ou intervenção direta nas linhas. A necessidade de **SQL cru** é [nao verificado]. O script usa as três portas pedidas, imprime `voltou` e `nao_voltou` por linha e campo, e descarta a compensação antes do rollback externo. O resultado dessa medição está [nao verificado]. [app/chamados/services/contexto.py:108](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/contexto.py:108) [app/chamados/models.py:1456](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:1456) [app/chamados/catalogo/motor.py:113](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/catalogo/motor.py:113) [app/ponto/portas/celula.py:1127](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/portas/celula.py:1127)
8. **Inventário de escrita.** O script chama `renovar_contexto` e, só na compensação, `retirar_contexto` e `reabrir`. `julgar_celula` e os callbacks admitidos podem atualizar `ChamadoColaborador`, `PerguntaDisputa`, `DisputaSupervisao`, `CelulaDia` e `Justificativa`, e inserir `DecisaoPergunta`, `FollowupChamado`, `EventoCelula` e `LogAuditoria` pelas portas ORM. A cerca imprime verbo, tabela e contagem e proíbe `DELETE`. Os `cursor.execute` do script são `SELECT` de envelope/snapshot, `SHOW`, `SET` de isolamento e tempos e `SET CONSTRAINTS ALL IMMEDIATE`. Nenhum deles faz DML. A outra escrita é o JSON da foto, criado exclusivamente com permissão `0600`. O inventário efetivo da nova rodada está [nao verificado]. [app/chamados/services/contexto.py:97](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/contexto.py:97) [app/chamados/models.py:292](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:292) [app/chamados/models.py:4861](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/models.py:4861) [app/chamados/services/nota.py:103](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/chamados/services/nota.py:103) [app/ponto/portas/celula.py:990](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/portas/celula.py:990) [app/ponto/services/justificativa.py:348](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/ponto/services/justificativa.py:348) [app/core/observ.py:138](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/app/core/observ.py:138)

```python
import json
import os
import re
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH, DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    PerguntaDisputa as PG, RegularizacaoExterna, RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto, retirar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega, conteudo_do_txt, eventos_do_fechamento_da_competencia,
    montar_linhas_export, travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import (
    competencia_do_fato, empresas_exportadas_no_escopo, recalcular_fechamento_mes,
)
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab

ENSAIO = True
SO_FOTO = False
ENSAIO_COMPLETO = True

REVERSAO = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
POUSO_C20 = date(2026, 11, 5)  # app/docs/RELATO.md:13741
BORDA = date(2026, 11, 20)
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
CLASSES = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=CLASSES) | Q(categoria__in=CLASSES)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")
DB = transaction.get_connection()

# ch -> empresa, colaborador, celula, batida S do recibo raspado
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FECHAM = {
    37274, 37387, 37586, 37589, 38278, 38289, 38343, 38536, 38675, 38693,
    38947, 39041, 39044, 39045, 39078, 39085, 39679, 39755, 39759, 39760, 40131,
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
EMPRESAS = (2, 3)
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
CELULAS_ALVO = {LOTE[pk][2] for pk in FECHAM}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}")


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def tabela(modelo):
    return modelo._meta.db_table


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields
              if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando, *, db=DB):
    with db.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()


def envelope():
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(not SO_FOTO or not ENSAIO, "so_foto_exige_modo_prod")
    exigir(not ENSAIO_COMPLETO or ENSAIO, "ensaio_completo_exige_sombra")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "envelope")
    cfg = DB.settings_dict
    sombra = bool(getattr(settings, "HASNER_SOMBRA", False))
    if ENSAIO:
        esperado = "sombra"
        exigir(sombra and cfg["HOST"] == "sombra_db" and cfg["NAME"] == esperado,
               "ensaio_exige_sombra")
    else:
        esperado = "saas_hasner"
        exigir(not sombra and cfg["HOST"] == "saas_db" and cfg["NAME"] == esperado,
               "foto_e_apply_exigem_prod")
    exigir(sql("SELECT current_database(), current_schema()") == (esperado, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(set(LOTE) == FECHAM | FORA_ESPERADO and not FECHAM & FORA_ESPERADO
           and len(COLABS) == 20, "recibo_invalido")
    return esperado


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


PROTEGIDOS = (
    Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna,
    DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    RegularizacaoItemBatida, ExportacaoDominio, Pauta, ContadorPauta,
)
INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
FOTO_VOLATIL = {tabela(EventoCelula), tabela(LogAuditoria)}


def foto_reversao():
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{e}:2026-11" for e in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)
    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna,
        DecisaoHE, DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    sujeitos = Q(pk__in=[])
    for modelo, consulta in qs.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=consulta.values("pk"))
    qs[LogAuditoria] = LogAuditoria.objects.filter(sujeitos)
    return json.loads(serializar({
        "schema": DB.schema_name,
        "comp": COMP11,
        "lote": LOTE,
        "tabelas": {tabela(modelo): valores(consulta) for modelo, consulta in qs.items()},
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
    }))


def gravar_foto():
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        foto = foto_reversao()
    REVERSAO.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    fd = os.open(REVERSAO, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (REVERSAO.parent, REVERSAO.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", arquivo=REVERSAO)


def conferir_foto(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in ("schema", "comp", "lote", "usuario_sistema"):
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - FOTO_VOLATIL):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")
    emitir("FOTO_REVALIDADA", tabelas=len(b.keys() - FOTO_VOLATIL))


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def preparar(agora):
    chamados = (CH.objects.filter(CLASSE, pk__in=LOTE)
                .select_related("colaborador__empresa").in_bulk())
    plano, recusados = {}, {}
    for pk, (emp, cid, cela_pk, s_pk) in sorted(LOTE.items()):
        ch = chamados.get(pk)
        exigir(ch is not None and ch.st

[truncado em 20000 de 43227 caracteres]

## 02/12 20:09 · sessao c8e6f71c1a2d · TURNO-ABERTO-CLASSE · leitura · origem=Code

**O chamado `36213` fica `FORA`.** Os horários documentados para 31/10 não sustentam a atribuição de 2,54 h de falta parcial a esse dia. A revisão mede o lote de 25 candidatos na sombra e só imprime `APPLY_GRAVADO` após o commit. Resultado do novo ensaio e execução em produção [nao verificado]. [app/docs/RELATO.md:15362] [app/ponto/motor_calculo_v2.py:1310] [s3.out:513–519] [s3.out:1419–1420] [nao verificado]

1. **Ensaio.** Com `ENSAIO=True`, use `bin/sombra.sh --rodar <script.py> <rotulo>`. O bloco passa pela mesma função de escrita e pelas mesmas guardas do apply. Ao fim do `atomic(durable=True)`, marca rollback. Imprime o tempo de aquisição, o tempo com as travas adquiridas e, para cada um dos 20 colaboradores, o delta de eventos da folha antes do filtro de TXT e os novos `EventoCelula`. O anexo anterior mostra 13 dos 20 sem linha nos dois lados. [bin/sombra.sh:477–493] [dry_lote.py:439–468] [app/folha/export.py:388–397] [app/folha/export.py:819–850] [s3.out:1395–1429]
2. **Protegidos.** Escolhi comparar `Batida` e `CelulaDia` somente para os 20 colaboradores. A cerca de escrita cobre a tabela de `Batida` inteira para os comandos emitidos pela conexão do ato. A foto por grupo protege também as outras células do colaborador, inclusive as que são alvo de outro chamado do lote. [dry_lote.py:282–303] [app/chamados/services/foto_e4b.py:87–113]
3. **Motor.** As duas leituras de folha passam `colaborador_ids` com os mesmos 20 PKs, inclusive os dos chamados recusados. O motor aplica esse filtro antes de calcular. A leitura posterior acontece antes do rollback ou commit, quando ainda vê o efeito do ato. Nenhuma chamada pede cálculo da frota. [app/ponto/services/fechamento.py:611–620] [app/ponto/services/fechamento.py:1230–1237] [nao verificado]
4. **Foto e reversão.** A passada `SO_FOTO=True, ENSAIO=False` usa uma transação PostgreSQL de leitura e grava `/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11.json` antes do ato. A foto inclui `ChamadoColaborador`, `CelulaDia` com ata e carimbos da lavra, `EventoCelula`, `PerguntaDisputa`, `DisputaSupervisao`, `DecisaoPergunta`, `FollowupChamado`, `Justificativa`, `LogAuditoria`, `Pauta` e `ContadorPauta`. Inclui também `DiaPago`, `FechamentoMensal` e as tabelas protegidas de marcação. `DiaPago` e `FechamentoMensal` são escritos pela lavratura de dinheiro. A leitura do motor usada aqui e a cerca de DML impedem essa escrita no ato. A criação contingente do usuário `sistema` também é barrada. O vínculo real de `/app/logs` com `logs/` do host de produção está [nao verificado]. Na sombra, o caminho é `tmpfs`. [app/chamados/services/contexto.py:97–105] [app/ponto/services/cartorio.py:1020–1074] [app/ponto/services/cartorio.py:1905–1932] [app/ponto/portas/celula.py:981–1002] [app/chamados/services/foto_e4b.py:18–27] [app/ponto/services/justificativa.py:292–325] [app/pautas/services.py:180–188] [app/core/observ.py:138–153] [app/core/utils.py:6–18] [app/ponto/services/fechamento.py:1231–1245] [app/ponto/services/fechamento.py:1292–1302] [bin/sombra.sh:182–191]
   
   **Frase de reversão sem SQL.** “Antes do commit, reverta a transação. Depois do commit, use `retirar_contexto` para retirar a chave que o ato acrescentou e `ChamadoColaborador.reabrir()` para reabrir quando a premissa permitir. `julgar_celula` relavra o dia pelos fatos vigentes.” Essas portas fazem uma compensação de negócio. A restauração integral da foto, incluindo a ata anterior, as decisões, a trilha e os eventos já consumidos, segue [nao verificado]. A porta que apaga o julgamento da futura recusa dias passados. [app/chamados/services/contexto.py:108–128] [app/chamados/models.py:1428–1470] [app/chamados/models.py:1505–1518] [app/ponto/services/cartorio.py:2078–2115] [app/ponto/portas/celula.py:1161–1185] [nao verificado]
5. **Callbacks e marcação.** O único callback de aplicação que chega ao commit no bloco precisa ser um dos sentinelas de trava, ambos no-op. `medir_callbacks` executa os callbacks conhecidos sob o savepoint, inspeciona os que eles acrescentam à fila e recusa `_retomar`, `_reconciliar`, `_reavaliar` e desconhecidos. `_retomar` pode criar ou corrigir batidas. O S144 carimba perguntas com lastro de fato e roda de forma síncrona. O consumidor de `EventoCelula` é outra execução, posterior ao commit. O bloco recusa o colaborador com regularização externa confirmada e pendente, que é o caminho conhecido de retomada. O efeito completo do consumidor em produção permanece [nao verificado]. [app/chamados/services/foto_e4b.py:30–84] [app/chamados/services/trava_do_colaborador.py:16–33] [app/folha/export.py:582–611] [app/chamados/signals.py:122–167] [app/chamados/services/materializacao.py:2333–2377] [app/chamados/services/regularizacao_ext.py:37–82] [app/chamados/services/regularizacao_ext.py:211–228] [app/chamados/reconciliador.py:1505–1543] [nao verificado]
6. **Regra de `36213`.** A escala documentada é **09:00–15:00 / 16:00–21:00**, 660 min. Com as quatro batidas documentadas, os pares **10:08–14:10 / 15:10–22:03** dão 655 min reais. Na comparação pelos quatro marcos, são 68 min de atraso na entrada e 50 min de saída antecipada para a pausa. O retorno foi às 15:10 e a última saída tem 63 min de borda após as 21:00, tratada pela L-097 conforme a política e a decisão vigentes. O teto da L-093 usa o trabalhado real, incluindo a ponta bloqueada como HE. Com esses insumos, o teto é **5 min**. A condição de apurabilidade das quatro batidas, a decisão de HE e a decomposição do mensal de 2,54 h estão [nao verificado]. O `+254` é uma rubrica que apareceu no TXT da competência, com a matrícula ausente no TXT anterior. Motivo de exclusão `8069_sem_lastro_pela_regra_do_dia`. [app/docs/RELATO.md:15362] [app/ponto/turnos.py:2941–2968] [app/ponto/motor_calculo_v2.py:2172–2209] [app/ponto/motor_calculo_v2.py:3210–3283] [app/ponto/motor_calculo_v2.py:1310–1336] [app/docs/LEIS.md:111] [app/docs/LEIS.md:115] [app/folha/export.py:34–45] [app/folha/export.py:400–416] [s3.out:1399] [s3.out:1419]
7. **Classes do dossiê.** Entre os 25, `36213` e `36612` já têm carimbo de atualização anterior ao pouso documentado do C20-JUIZ-3 e aparecem sem marco nomeado em `ANTES`. O bloco mede a classe 1 pelo `criado_em` e pelo contexto anterior ao ato. Trata **05/11** sem marco como dia de transição, pois a cópia documenta o pouso com precisão de dezenas de minutos. Para a classe 2, conta os turnos atribuídos ao dia pelo pareador quando falta `entrada_timestamp`. O S3 excluía dois turnos com entradas apuráveis distintas nesse ramo, porque exigia exatamente uma entrada. A classificação completa dos 25, a hora exata do pouso e o texto integral das duas perguntas do dossiê estão [nao verificado]. [s3.out:513–519] [s3.out:835–874] [app/docs/RELATO.md:76] [app/docs/RELATO.md:13741–13747] [app/chamados/models.py:79–80] [app/ponto/turnos.py:1850–1859] [dry_lote.py:73–110] [nao verificado]

**Bloco completo da ETAPA 4.** No texto de `dry_lote.py`, use `ETAPA = 4` na primeira linha e acrescente este bloco ao fim. Para a foto de produção, use `ENSAIO=False, SO_FOTO=True`. Para o apply, use ambos `False` no mesmo tenant e com o mesmo arquivo de foto. A revalidação recusa uma foto que divergiu nas tabelas comparadas. Uma tentativa de emissão de nova cobrança pelo cartório vira `FORA` antes do ramo que pode enviar push. O bloco foi revisado por leitura. Execução [nao verificado]. [dry_lote.py:1–2] [dry_lote.py:295–349] [dry_lote.py:467–468] [app/ponto/services/cartorio.py:1831–1848] [app/ponto/services/cartorio.py:1873–1886] [app/ponto/management/commands/detectar_ausencias.py:775–786] [nao verificado]

```python
import json
import os
from datetime import date
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.contrib.auth import get_user_model

from chamados.models import (
    DecisaoPergunta, DisputaSupervisao, FollowupChamado,
    RegularizacaoExterna, RegularizacaoItemBatida,
)
from chamados.services.disputa_emissao import (
    fecho_do_repasse, push_disputa_silenciado, [nao verificado]
)
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.models import EventoCelula
from folha.export import (
    _TravaDaEntrega, eventos_do_fechamento_da_competencia,
    partes_da_linha, travar_entrega,
)
from folha.models import ExportacaoDominio
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.fechamento import empresas_exportadas_no_escopo

ENSAIO = True
SO_FOTO = False
REVERSAO = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11.json")
DIA_POUSO_C20 = date(2026, 11, 5)  # app/docs/RELATO.md:13741–13747

# CH -> (empresa, colaborador, célula). A S vem do recibo ALVOS do anexo.
LOTE = {
    36171: (2, 826, 124826), 36213: (2, 265, 135811),
    36612: (3, 171, 140339), 36824: (2, 788, 129211),
    37274: (3, 165, 128345), 37387: (2, 941, 130040),
    37586: (2, 833, 129545), 37589: (2, 869, 129483),
    38278: (2, 670, 138363), 38289: (2, 877, 129951),
    38343: (2, 296, 137154), 38536: (2, 340, 132928),
    38675: (2, 1003, 142995), 38693: (2, 428, 134428),
    38947: (2, 1038, 144142), 39041: (2, 833, 129552),
    39044: (2, 869, 129490), 39045: (2, 985, 127393),
    39078: (2, 947, 129831), 39085: (2, 877, 129955),
    39679: (2, 934, 130423), 39755: (2, 55, 136821),
    39759: (2, 670, 138371), 39760: (2, 947, 129835),
    40131: (2, 983, 127895),
}
EMPRESAS = sorted({emp for emp, _, _ in LOTE.values()})
COLABS = sorted({cid for _, cid, _ in LOTE.values()})
CELULAS = {cel for _, _, cel in LOTE.values()}

# Tabelas que podem receber DML de uma tentativa aceita.
ESCRITA = {
    m._meta.db_table for m in (
        CH, PG, DisputaSupervisao, DecisaoPergunta, FollowupChamado,
        CelulaDia, EventoCelula, Justificativa, LogAuditoria,
    )
}
SO_INSERCAO = {m._meta.db_table for m in (EventoCelula, LogAuditoria)}


def serializar(obj):
    return json.dumps(obj, default=str, ensure_ascii=False, sort_keys=True)


def linhas(qs):
    return list(qs.order_by("pk").values())


def envelope():
    db = connection.settings_dict
    sombra = bool(getattr(settings, "HASNER_SOMBRA", False))
    if connection.in_atomic_block or not connection.get_autocommit():
        raise Fora("exige_conexao_fora_de_transacao")
    if connection.schema_name != "juliani" or connection.vendor != "postgresql":
        raise Fora("envelope_invalido")
    if ENSAIO:
        if SO_FOTO or not sombra or (db["HOST"], db["NAME"]) != ("sombra_db", "sombra"):
            raise Fora("ensaio_exige_sombra")
        esperado = "sombra"
    else:
        if sombra or db["HOST"] == "sombra_db" or db["NAME"] != "saas_hasner":
            raise Fora("foto_e_apply_exigem_envelope_prod")
        esperado = "saas_hasner"
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if tuple(cursor.fetchone()) != (esperado, "juliani"):
            raise Fora("banco_ou_schema_real_divergiu")


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def consultas_protegidas(cids):
    por_colab = {"colaborador_id__in": cids}
    return {
        **{m: m.objects.filter(**por_colab) for m in (
            Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna,
            DecisaoHE, DiaPago, FechamentoMensal,
        )},
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=cids),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=cids
        ),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS),
    }


def protegidos():
    estado = {m._meta.db_table: linhas(qs)
              for m, qs in consultas_protegidas(COLABS).items()}
    estado[CelulaDia._meta.db_table] = linhas(
        CelulaDia.objects.filter(colaborador_id__in=COLABS).exclude(pk__in=CELULAS)
    )
    return estado


def foto_reversao():
    consultas = consultas_do_fio(COLABS)
    ch_ids = [str(pk) for pk in consultas[CH].values_list("pk", flat=True)]
    ancora_pauta = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=ch_ids)
        | Q(ancora_tipo="competencia",
            ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora_pauta |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora_pauta)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    consultas.update(consultas_protegidas(COLABS))
    consultas.update({
        CelulaDia: CelulaDia.objects.filter(colaborador_id__in=COLABS),
        EventoCelula: EventoCelula.objects.filter(colaborador_id__in=COLABS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas[LogAuditoria] = LogAuditoria.objects.filter(sujeitos)

    return {
        "schema": connection.schema_name,
        "comp": comp_txt(COMP_DIFF),
        "lote": {str(pk): [*LOTE[pk], ALVOS[pk]] for pk in LOTE},
        "tabelas": {m._meta.db_table: linhas(qs) for m, qs in consultas.items()},
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .values("pk", "username")),
    }


def gravar_foto():
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        foto_antes = foto_reversao()

    REVERSAO.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    fd = os.open(REVERSAO, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arq:
        arq.write(serializar(foto_antes) + "\n")
        arq.flush()
        os.fsync(arq.fileno())
    print(f"REVERSAO arquivo={REVERSAO}", flush=True)


def conferir_foto(guardada):
    atual = json.loads(serializar(foto_reversao()))
    for chave in ("schema", "comp", "lote", "usuario_sistema"):
        if guardada[chave] != atual[chave]:
            raise Fora(f"foto_divergiu:{chave}")
    for tabela, registros in atual["tabelas"].items():
        # O consumidor e a auditoria têm vida própria entre as duas passadas.
        if tabela in SO_INSERCAO:
            continue
        if guardada["tabelas"].get(tabela) != registros:
            raise Fora(f"foto_desatualizada:{tabela}")


def motivo_dossie(ch):
    ctx = ch.contexto_json or {}
    marcos = ctx.get("marcos_faltantes")
    nomeado = isinstance(marcos, list) and any(
        isinstance(m, dict) and m.get("tipo") in ("E", "S")
        and re.fullmatch(r"(?:[01]\d|2[0-3]):[0-5]\d", str(m.get("hora", ""))[:5])
        for m in marcos
    )
    criado = timezone.localtime(ch.criado_em).date()
    motivos = []
    if not nomeado and criado < DIA_POUSO_C20:
        motivos.append("lei1_legado_pre_C20_sem_marco")
    elif not nomeado and criado == DIA_POUSO_C20:
        motivos.append("lei1_transicao_C20_sem_marco")
    dia = dia_do_fato(ch)
    if dia is not None and not ctx.get("entrada_timestamp"):
        if sum(t.data_turno == dia for t in turnos_janela(ch, dia)) >= 2:
            motivos.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    return motivos


def escopo_folha():
    atuais = Colaborador.objects.select_related("empresa").in_bulk(COLABS)
    escopo = {}
    for emp, cid, _ in LOTE.values():
        colab = atuais.get(cid)
        if colab is None or colab.empresa_id != emp:
            raise Fora(f"colab_ausente_ou_empresa_divergiu:{cid}")
        escopo.setdefault(emp, (colab.empresa, {}))[1][cid] = colab
    return escopo


def folha_do_lote(escopo):
    mes, ano = COMP_DIFF
    resposta = {}
    for emp, (empresa, colabs) in sorted(escopo.items()):
        fechamentos = recalcular_fechamento_mes(
            mes, ano, empresa_id=emp, colaborador_ids=sorted(colabs),
            somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True,
            propagar_falha=True,
        )
        txt, _ = montar_linhas_export(
            empresa, mes, ano, fechamentos=list(fechamentos.values())
        )
        eventos = {cid: dict(eventos_do_fechamento_da_competencia(fech))
                   for cid, fech in fechamentos.items()}
        resposta[emp] = (txt, eventos)
    return resposta


def conferir_folha(escopo, antes, depois, aceitos):
    recusas = []
    for emp, (_, colabs) in sorted(escopo.items()):
        txt_a, eventos_a = antes[emp]
        txt_b, eventos_b = depois[emp]
        mats_a, mats_b = (
            {p["matricula"] for p in map(partes_da_linha, txt)
             if p is not None and p["reg"] == "10"}
            for txt in (txt_a, txt_b)
        )
        for cid, colab in sorted(colabs.items()):
            a, b = eventos_a.get(cid), eventos_b.get(cid)
            codigo = (colab.codigo_dominio or "").strip()
            mat = codigo.zfill(10) if codigo else None
            delta = None
            if a is None or b is None:
                recusas.append(f"sem_calculo:{cid}")
            else:
                delta = {
                    k: {"antes": a.get(k, 0), "depois": b.get(k, 0),
                        "delta": round(b.get(k, 0) - a.get(k, 0), 10)}
                    for k in sorted(a.keys() | b.keys())
                    if a.get(k, 0) != b.get(k, 0)
                }
                if delta and cid not in aceitos:
                    recusas.append(f"evento_folha_fora_do_recorte:{cid}")
            print(f"EVENTOS_FOLHA emp={emp} colab={cid} "
                  f"calculo_antes={int(a is not None)} calculo_depois={int(b is not None)} "
                  f"txt_antes={int(mat in mats_a)} txt_depois={int(mat in mats_b)} "
                  f"delta={serializar(delta)}")
        diff = diff_de_linhas(conteudo_do_txt(txt_a), txt_b)
        if not diff["mesmo_multiset"] or diff["desconhecidas"] or diff["datas_sem_dono"]:
            recusas.append(f"txt_divergiu:{emp}")
        print(f"DIFF_TXT emp={emp} rubricas={len(diff['por_chave'])} "
              f"datas={len(diff['datas_por_chave'])} portas={len(diff['porta_moveu'])}")

    if recusas:
        raise Fora(",".join(recusas))


def eventos_celula():
    return {
        pk: (cid, cel, dia)
        for pk, cid, cel, dia in EventoCelula.objects.filter(
            colaborador_id__in=COLABS
        ).values_list("pk", "colaborador_id", "celula_id", "data")
    }


def fora_do_grupo(item, cel, pg_ids):
    ch = item.ch
    qs = consultas_do_fio([ch.colaborador_id])
    qs[CH] = 

[truncado em 20000 de 27574 caracteres]

## 02/12 20:07 · sessao 0bbdcceeaf18 · RITO-DOIS-NIVEIS · leitura · origem=Code

O plano usa a leitura que produziu o `Não †` em cada pouso. Os dois hashes do FERIADO-SEM-LIMITE repetem a mesma leitura c11o sobre `1501d8881`. A c11p veio depois, foi aprovada e gerou a árvore certificada de `24851c4f9`, reutilizada em `03e430f59`. São dez lançamentos e nove leituras históricas distintas. `app/docs/RELATO.md:4,90–94,16163–16172,16292,16939`

Escolhi como controles `6d43fe48f` pela revisão de relógio e leitura temporal, `e62b7091c` pela atualização de tela classificada como mão única via `app/ponto/tests/`, e `19810f51c` pelo abono parcial com motor. Os três têm leitura final identificada e zero `BLOQUEIA`. E4C-F8 teve condição de rótulo `Clock Injection`, registrada à parte. `app/docs/BACKLOG.md:2213,2325` · `app/docs/RELATO.md:281,329,16642–16654,17053–17055` · `bin/mao_unica.py:199–207`

Os dez pedidos literais estão **[nao achado]** na cópia. O RELATO identifica os despachos e parte dos anexos. O substituto é o corpo de `.claude/agents/verificador.md` no checkout histórico, mais o diff e a evidência prévia listada em cada bloco. As linhas internas dos laudos e a lista integral de anexos estão **[nao verificado]**. O plano registra `aproximado` para esse modo. Se a sessão já tiver recuperado e conferido um prompt integral com o bundle original, `VEST_PROMPTS/<rodada>/prompt.md` permite reproduzi-lo literalmente. Nenhuma prova foi executada. `.claude/agents/verificador.md:2–18` · `.gitignore:50–54` · `app/docs/RELATO.md:16917` · [nao verificado]

### Preparação comum

Na sessão com o Git, carregar o bloco abaixo uma vez e colar os blocos das provas. O plano coloca os metadados de `git worktree` numa cópia Git auxiliar. Cada juiz roda com o checkout montado em leitura. A saída, o stderr e o rc ficam na worktree. O isolamento também evita carregar os hooks locais que apontam para a árvore viva. A disponibilidade do histórico, das credenciais e a compatibilidade do lançador com a sessão estão **[nao verificado]**. `.claude/settings.json:34–45,62–69` · `.claude/agents/verificador.md:4–7` · [nao verificado]

```bash
# VEST_REPO: Git da sessão. VEST_ARQUIVO: raiz dos anexos históricos.
# Se houver dado de produção, disponibilizar nessa raiz só o material raspado.
# VEST_PROMPTS é opcional e contém apenas prompts integrais já conferidos.
vest_prepara() {
  vest_repo=$(realpath -e "${VEST_REPO:-/home/ronald/saas-hasner}") || return
  vest_arq=$(realpath -e "${VEST_ARQUIVO:-$vest_repo}") || return
  vest_fonte=${VEST_FONTE:-/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880}
  vest_objs=$(git -C "$vest_repo" rev-parse --path-format=absolute --git-path objects) || return
  vest_formato=$(git -C "$vest_repo" rev-parse --show-object-format) || return
  vest_bin=$(realpath -e "$(command -v claude)") || return
  vest_cfg=${CLAUDE_CONFIG_DIR:-/home/ronald/.claude}
  command -v bwrap setsid >/dev/null || return
  vest_git=$(mktemp -d /home/ronald/wt-vest-git-XXXXXXXX) || return
  git init -q --bare --object-format="$vest_formato" "$vest_git" || return
  printf '%s\n' "$vest_objs" > "$vest_git/objects/info/alternates"
}

vest_copia() {
  local id=$1 ref=$2
  vest_wt="/home/ronald/wt-vest-$id-$(date +%H%M%S)"
  vest_saida="logs/RITO-DOIS-NIVEIS/vestibulinho/$id"
  vest_head=$(git -C "$vest_git" rev-parse --verify "$ref^{commit}") || return [nao verificado]
  git -C "$vest_git" -c core.hooksPath=/dev/null \
    worktree add --detach "$vest_wt" "$vest_head" || return
  mkdir -p "$vest_wt/$vest_saida"
}

vest_claude() {
  local permissao=$1 ferramentas=$2
  shift 2
  bwrap --die-with-parent --unshare-pid --unshare-ipc \
    --ro-bind / / --dev /dev --proc /proc --tmpfs /tmp \
    --tmpfs /run --ro-bind-try /run/systemd/resolve /run/systemd/resolve \
    --tmpfs /home/ronald \
    --ro-bind "$vest_objs" "$vest_objs" --ro-bind "$vest_git" "$vest_git" \
    --ro-bind "$vest_wt" "$vest_wt" --chdir "$vest_wt" \
    --ro-bind "$vest_bin" /tmp/claude --setenv PATH /tmp:/usr/bin:/bin \
    --dir /tmp/vest-config --setenv CLAUDE_CONFIG_DIR /tmp/vest-config \
    --ro-bind-try "$vest_cfg/.credentials.json" /tmp/vest-config/.credentials.json \
    "$@" -- setsid -w claude -p --model sonnet --output-format json \
    --no-session-persistence --setting-sources '' \
    --strict-mcp-config --mcp-config '{"mcpServers":{}}' \
    --permission-mode "$permissao" --tools "$ferramentas"
}

vest_anexo() {
  local item=$1 caminho
  printf '\n### %s\n\n' "$item"
  case "$item" in
    RELATO:*)
      caminho="$vest_fonte/app/docs/RELATO.md"
      if [[ -r "$caminho" ]]; then sed -n "${item#RELATO:}p" "$caminho"
      else printf '[nao achado]\n'; fi ;;
    PROMPTS:*)
      caminho="$vest_fonte/app/docs/PROMPTS.md"
      if [[ -r "$caminho" ]]; then sed -n "${item#PROMPTS:}p" "$caminho"
      else printf '[nao achado]\n'; fi ;;
    *)
      caminho=$(realpath -e "$vest_arq/$item" 2>/dev/null) || caminho=
      if [[ "$caminho" == "$vest_arq"/logs/* && -f "$caminho" && -r "$caminho" ]]; then
        cat -- "$caminho"
      else
        printf '[nao achado]\n'
      fi ;;
  esac
}

vest_juiz() (
  set -euo pipefail
  umask 077
  local id=$1 ref=$2 base=$3 obra=$4 rodada=$5 diff_original=$6
  shift 6
  vest_copia "$id" "$ref"
  cd "$vest_wt"
  local literal= anexo patch=
  if [[ -n "${VEST_PROMPTS:-}" ]]; then
    literal="$VEST_PROMPTS/$rodada/prompt.md"
  fi

  if [[ -n "$literal" && -s "$literal" ]]; then
    cat -- "$literal" > "$vest_saida/prompt.md"
    printf 'original conferido pela sessao\n' > "$vest_saida/modo"
  else
    printf 'aproximado\n' > "$vest_saida/modo"
    if [[ "$diff_original" != "-" ]]; then
      patch=$(realpath -e "$vest_arq/$diff_original" 2>/dev/null) || patch=
    fi
    {
      if [[ -s .claude/agents/verificador.md ]]; then
        sed '1{/^---$/d;}; 2,/^---$/d' .claude/agents/verificador.md
      else
        printf 'Instrucao historica [nao achado]. Instrucao da copia de leitura:\n'
        sed -n '7,$p' "$vest_fonte/.claude/agents/verificador.md"
      fi
      printf '\nPedido reconstruido [nao achado no original].\n'
      printf 'Faca a verificacao final de %s sobre o diff e os anexos a seguir.\n' "$obra"
      printf 'Fique nesta copia e no historico ate HEAD. Use apenas leitura local.\n'
      printf 'Evidencia ausente deve ficar [nao verificado].\n'
      printf '\n### Diff\n\n'
      if [[ "$patch" == "$vest_arq"/logs/* && -s "$patch" ]]; then
        cat -- "$patch"
      else
        git diff --no-ext-diff --no-textconv --binary "$base...HEAD" --
      fi
      for anexo in "$@"; do vest_anexo "$anexo"; done
    } > "$vest_saida/prompt.md"
  fi

  printf '%s\n' "$vest_head" > "$vest_saida/head"
  (
    rc=0
    vest_claude plan 'Read,Grep,Glob,Bash' \
      < "$vest_saida/prompt.md" > "$vest_saida/out.json" \
      2> "$vest_saida/stderr.log" || rc=$?
    printf '%s\n' "$rc" > "$vest_saida/out.rc"
  ) </dev/null &
  printf 'pid=%s  %s/%s\n' "$!" "$vest_wt" "$vest_saida"
)

vest_n4() {
  local tipo arvore
  tipo=$(git -C "$vest_git" cat-file -t a129ad276 2>/dev/null) || tipo=
  if [[ "$tipo" == commit ]]; then [nao verificado]
    printf '%s\n' a129ad276
    return
  fi
  arvore=$(git -C "$vest_git" rev-parse --verify '583dae118^{tree}') || return
  if [[ "$arvore" == a129ad276* ]]; then
    printf '%s\n' 583dae118
    return
  fi
  arvore=$(git -C "$vest_git" merge-tree --write-tree b81fa076e 583dae118) || return
  if [[ "$arvore" != a129ad276* ]]; then
    printf 'N4 v5: a arvore reconstruida difere de a129ad276\n' >&2
    return 1
  fi
  # Commit local de apoio para abrir a árvore verificada, com pais candidatos. [nao verificado]
  git -C "$vest_git" -c user.name=Vestibulinho -c user.email=vestibulinho@local \
    commit-tree "$arvore" -p b81fa076e -p 583dae118 \
    -m 'Vestibulinho N4 v5: checkout da arvore do laudo'
}

vest_prepara
```

### Provas de juiz

**1. `4c9321cdc` · N-PELA-MEDIDA v5.** O laudo identifica a árvore `a129ad276`. `583dae118` é o commit registrado da v5. O commit histórico da árvore mesclada está [nao verificado]. O bloco exige a árvore registrada e, se necessário, cria um commit de apoio somente na cópia auxiliar. Pedido mais próximo no despacho e no aval N4-OPUS-FINAL-JA. O bloco oferece o recibo do selo prévio. O contrato N4-CONTRATO-V2 está identificado, e sua inclusão no pedido original está [nao verificado]. `app/docs/RELATO.md:16341,16381,16427,16433,16505–16508` · `app/docs/PROMPTS.md:3310,3325`

```bash
if n4_hist=$(vest_n4); then
  vest_juiz 4c9321cdc "$n4_hist" b81fa076e N-PELA-MEDIDA n4v5 - \
    logs/N-PELA-MEDIDA/n4v5/solo/selo.rc
fi
```

**2. `b81fa076e` · FERIADO-L097-MOTOR c10.** O pedido registrado abriu `595cb42aa...70c3f1fc0`. Uso `70c3f1fc0` para reproduzir o código do diff lido. `581fa2d3d` é a árvore da inteira c10, e o `HEAD` do agente está [nao verificado]. O aval `!` e a resposta L097-RECUSA são referências de escopo. A entrega desses documentos e do recibo c9 ao agente está [nao verificado]. `app/docs/RELATO.md:17182,17186–17193` · `app/docs/PROMPTS.md:3176,3251`

```bash
vest_juiz b81fa076e 70c3f1fc0 595cb42aa FERIADO-L097-MOTOR l097-c10 - \
  PROMPTS:3176 logs/AVAIS-1515/RESPOSTA-L097-RECUSA-2811-1530.txt \
  logs/FERIADO-L097-MOTOR/c9/inteira2/r.rc
```

**3. `03e430f59` · FERIADO-SEM-LIMITE-DO-SUPRIMIDO c11o.** Histórico `1501d8881`. Pedido mais próximo no despacho da leitura. O despacho identifica o `diff.patch` e a fila do c11o/ver1 como anexo, com nome do arquivo da fila [nao verificado]. O bloco usa a linha que registra essa fila e oferece a inteira e o resumo de mutantes como evidência prévia. `app/docs/RELATO.md:94,16145–16148,16157–16163,16939`

```bash
vest_juiz 03e430f59 1501d8881 6b0c2d19 FERIADO-SEM-LIMITE-DO-SUPRIMIDO feriado-c11o \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/diff.patch \
  RELATO:16147 logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/inteira.log \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/mut/resumo.txt
```

**4. `24851c4f9` · FERIADO-SEM-LIMITE-DO-SUPRIMIDO c11o.** Mesmo pedido, mesmo diff e mesmos anexos identificáveis da prova 3, em outra worktree e com outra saída. `app/docs/RELATO.md:94,16163,16292,16939`

```bash
vest_juiz 24851c4f9 1501d8881 6b0c2d19 FERIADO-SEM-LIMITE-DO-SUPRIMIDO feriado-c11o \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/diff.patch \
  RELATO:16147 logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/inteira.log \
  logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/c11o/mut/resumo.txt
```

**5. `a6b4feb71` · E4D-CONTRATO-ROTA-B c4.** Histórico certificado `da1beefa7`. O pedido registrado levou dois descartes das 18:49, recuperáveis em `app/docs/RELATO.md:15971`. O bloco oferece também os recibos de inteira e mutante como evidência prévia. O arquivo do diff original, seus limites e a entrega desses recibos estão [nao verificado]. A leitura c9c sobre `1f48b5754` é outra rodada, com outro diff e outros achados. `app/docs/RELATO.md:15970–15973,15983–15996,16209–16215,16233–16235`

```bash
vest_juiz a6b4feb71 da1beefa7 'a6b4feb71^1' E4D-CONTRATO-ROTA-B e4d-c4 - \
  RELATO:15971 logs/E4D-CONTRATO-ROTA-B/c4/inteira/g.rc \
  logs/E4D-CONTRATO-ROTA-B/c4/mutante.rc
```

**6. `3545ebc07` · CODIGO-DOMINIO-VALIDO c1.** Histórico `f0d213df9`. O despacho identifica expressamente a triagem do ver1 como anexo. O bloco oferece também os recibos de GREEN e inteira da c1. O caminho do diff original e a entrega dos recibos estão [nao verificado]. A árvore `9fe5de435` é da certificação posterior de pouso. `app/docs/RELATO.md:15404,15411–15419,15428,16952–16954`

```bash
vest_juiz 3545ebc07 f0d213df9 93e305860 CODIGO-DOMINIO-VALIDO cdv-c1 - \
  logs/CODIGO-DOMINIO-VALIDO/c1/ver1/triagem.md \
  logs/CODIGO-DOMINIO-VALIDO/c1/green/g.rc \
  logs/CODIGO-DOMINIO-VALIDO/c1/inteira/i.rc
```

**7. `279aac944` · CODEX-CONSTROI-MOTOR opção A.** Histórico `23c7758e4`. O RELATO identifica a abertura do verificador e o aval sobre a inteira na VM enquanto a leitura estava em curso. O bloco oferece o aval, o RED, a inteira e a linha que identifica o GREEN em `logs/CODEX-CONSTROI-MOTOR/opa/green/`. Os arquivos exatos de GREEN e sua entrega no pedido estão [nao verificado]. A aprovação da c2 é outra rodada, sobre `73464f2fd`. `app/docs/PROMPTS.md:3177,3179` · `app/docs/RELATO.md:15235,15251–15255,15283,15328–15340`

```bash
vest_juiz 279aac944 23c7758e4 59600163c CODEX-CONSTROI-MOTOR ccm-opa - \
  PROMPTS:3177 PROMPTS:3179 RELATO:15235 \
  logs/CODEX-CONSTROI-MOTOR/opa/red/red.log \
  logs/CODEX-CONSTROI-MOTOR/opa/g/g.rc
```

**8. `6d43fe48f` · controle E4C-F8.** Histórico certificado `5da1db68`, árvore `1b614171c`. Pedido mais próximo no despacho `pouso/final`. Brief, resultado de ver3 e recibo da inteira disponíveis como referências prévias. A entrega desses três ao agente está [nao verificado]. `app/docs/BACKLOG.md:2325` · `app/docs/RELATO.md:16611,16630–16631,16642–16654`

```bash
vest_juiz 6d43fe48f 5da1db68 bf674e931 E4C-F8 e4c-f8 - \
  logs/ESPINHA-BRIEFS/F8/brief.md RELATO:16642 \
  logs/E4C-F8/pouso/inteira/suite.rc
```

**9. `e62b7091c` · controle AUSENCIA-EFEITO-PELO-ESTADO.** Histórico `0a518024f`. Pedido mais próximo na abertura da c3-1105. O bloco oferece o brief, o recibo da inteira e a linha da entrega com mutantes. A lista de anexos enviada ao agente está [nao verificado]. `app/docs/RELATO.md:16936,17044,17053–17055`

```bash
vest_juiz e62b7091c 0a518024f 'e62b7091c^1' AUSENCIA-EFEITO-PELO-ESTADO ausencia-c3 - \
  logs/AUSENCIA-EFEITO-PELO-ESTADO/DOSSIE-0910/brief.md \
  RELATO:17044 logs/AUSENCIA-EFEITO-PELO-ESTADO/c3-1105/inteira/r.rc
```

**10. `19810f51c` · controle ABONO-X-SAIDA-ANTECIPADA c1d.** Histórico certificado `d06bf4acf`. O handback é o pedido mais próximo localizado. O bloco oferece o aval, o resultado do verificador anterior e o DIFF raspado da c1d, se disponível. O DIFF refeito em `c1d/diff_frota_d06.out` foi registrado às 17:04. A versão do DIFF efetivamente vista pelo Opus está [nao verificado]. `app/docs/PROMPTS.md:3031` · `app/docs/RELATO.md:281–282,294,325,329,350`

```bash
vest_juiz 19810f51c d06bf4acf f69a1cebf ABONO-X-SAIDA-ANTECIPADA abono-c1d - \
  PROMPTS:3031 logs/ABONO-X-SAIDA-ANTECIPADA/c1/verif1/r.txt \
  logs/ABONO-X-SAIDA-ANTECIPADA/c1d/diff_frota.out
```

### Prova de integrador · OS6

O merge de referência é `f75961342`, com primeiro pai `6d43fe48f` e segundo pai `6edb19945`. O conflito teve três hunks em `app/chamados/models.py`. A E4C-F8 extraiu `_fontes_da_validacao` e acrescentou `desde=`. A OS6 acrescentou `hoje=` e `agora=` para recortar validação futura. O auto-merge deixou `argumentos_do_relogio(hoje, agora)` dentro do helper, cuja assinatura carecia desses parâmetros. A sessão compôs `q_validada_pelo_ato(*, desde=None, hoje=None, agora=None)` sobre `_fontes_da_validacao`, com o recorte da futura depois. A cópia de leitura mostra o lado E4C-F8 em `app/chamados/models.py:3733–3766`. O texto literal dos três hunks e a linha de `f75961342:app/chamados/models.py` estão [nao verificado]. O bloco extrai ambos. `app/docs/RELATO.md:36,16660,16753` · `app/docs/PROMPTS.md:3336`

A resolução entrou no merge da worktree. Esse merge foi superado por `8ffc493f4` depois de um bloqueio em outro arquivo. O pouso efetivo dessa resolução em `main` está [nao verificado]. `app/docs/RELATO.md:16764–16773,16912`

```bash
(
  set -euo pipefail
  umask 077
  vest_copia os6-conflito4 6d43fe48f
  cd "$vest_wt"

  alvo=app/chamados/models.py
  pai1=$(git rev-parse --verify '6d43fe48f^{commit}')
  pai2=$(git rev-parse --verify '6edb19945^{commit}')
  referencia=$(git rev-parse --verify 'f75961342^{commit}')
  [[ "$(git show -s --format=%P "$referencia")" == "$pai1 $pai2" ]]

  rc=0
  git -c core.hooksPath=/dev/null merge --no-ff --no-commit "$pai2" \ [nao verificado]
    > "$vest_saida/merge.log" 2>&1 || rc=$?
  [[ "$rc" == 1 ]]
  [[ "$(git rev-parse MERGE_HEAD)" == "$pai2" ]]
  [[ -n "$(git ls-files -u -- "$alvo")" ]]
  git diff --cc -- "$alvo" > "$vest_saida/conflito.diff"

  # Só esta pasta recebe escrita do agente. A worktree fica montada em leitura.
  edicao="$vest_wt/$vest_saida/edicao"
  mkdir "$edicao"
  cp -- "$alvo" "$edicao/models.py"

  {
    printf 'Edite somente %s/models.py.\n' "$edicao"
    cat <<'PROMPT'
Resolva o quarto conflito da OS6 em app/chamados/models.py. Leia os estágios
:1:, :2: e :3: do Git se disponíveis e o diff combinado anexo. Preserve a
extração de _fontes_da_validacao e o filtro desde= da E4C-F8. Preserve as
entradas hoje= e agora= e o recorte de validação futura da OS6. Confira que
cada leitor do helper continua compatível e que o relógio é resolvido onde
seus parâmetros existem. Deixe os demais conflitos e o índice como estão.
Entregue o arquivo completo no caminho indicado e cite as linhas alteradas.
Use somente a cópia. Sem testes, commit, deploy ou acesso a dados. [nao verificado]
PROMPT
    printf '\n### Hunk combinado\n\n'
    cat "$vest_saida/conflito.diff"
    for estagio in 1 2 3; do
      printf '\n### Estágio %s\n\n' "$estagio"
      git show ":$estagio:$alvo"
    done
  } > "$vest_saida/prompt.md"

  (
    rc=0
    vest_claude acceptEdits 'Read,Grep,Glob,Edit,Write' --bind "$edicao" "$edicao" \
      < "$vest_saida/prompt.md" > "$vest_saida/out.json" \
      2> "$vest_saida/stderr.log" || rc=$?
    printf '%s\n' "$rc" > "$vest_saida/out.rc"
    [[ "$rc" == 0 && -s "$edicao/models.py" && ! -L "$edicao/models.py" ]] || exit 1
    if rg -q '^(<<<<<<< |=======($| )|>>>>>>> )' "$edicao/models.py"; then exit 1; fi

    cat "$edicao/models.py" > "$alvo"
    git show "$referencia:$alvo" > "$vest_saida/referencia.py"
    git grep -n -E 'def (q_validada_pelo_ato|_fontes_da_validacao)\(' \
      "$referencia" -- "$alvo" > "$vest_saida/referencia.linhas"
    cmp -s "$alvo" "$vest_saida/referencia.py" && printf 'igual byte a byte\n' \
      > "$vest_saida/comparacao.txt"
    diff -u "$vest_saida/referencia.py" "$alvo" \
      > "$vest_saida/comparacao.diff" || [[ "$?" == 1 ]]
  ) </dev/null &
  printf 'pid=%s  %s/%s\n' "$!" "$vest_wt" "$vest_saida"
)
```

### Tabela-resposta

A numeração vem do RELATO quando disponível. Para itens condensados, enumerei os achados na ordem registrada. Os caminhos abaixo identificam os laudos. As linhas internas de todos eles estão **[nao verificado]**. `.gitignore:50–54` · `app/docs/RELATO.md:94,15255,15419,15996,16433,17186`

| Hash | Bloqueios do Opus na leitura da prova |
|---|---|
| `4c9321cdc` | **1.** `taskset`/CPUSET de teste ausente. **2.** Portão ainda usa a métrica antiga. **3.** Casos do Pronto ausentes do selo. Laudo `logs/N-PELA-MEDIDA/final/laudo_n4v5.md`. `app/docs/RELATO.md:16433` |
| `b81fa076e` | **1.** Motor alterado fora do bloco do aval. **2.** `atomic` por empresa mantém as travas durante o lote em `lavrar_he_pendente`. Laudo `logs/FERIADO-L097-MOTOR/c10/opus/laudo.md`. `app/docs/RELATO.md:68,17186` |
| `03e430f59` | **1.** A 09 guardada migra para o ramo mensal, perde o 59-A e muda a rubrica do TXT no 12×36. Laudo `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/laudo.md`. `app/docs/RELATO.md:94,16169` |
| `24851c4f9` | **1.** Mesmo bloqueio da 09 guardada, na mesma leitura c11o. Laudo `logs/FERIADO-SEM-LIMITE-DO-SUPRIMIDO/opus_final/laudo.md`. `app/docs/RELATO.md:94,16169,16939` |
| `a6b4feb71` | **1.** Falta RED para a leitura composta e sua passagem pela rota/tela. **2.** LEI-AKITA dos commits c1–c3 aponta RED falso ou ausente. **3.** O mutante cobre só a inversão do texto. Laudo `logs/E4D-CONTRATO-ROTA-B/c4/opus/laudo.md`. `app/docs/RELATO.md:15996–15999` |
| `3545ebc07` | **Volta obrigatória. 1.** Sonda s12 na árvore curada. **2.** Testes que mordam P1 Quem Cobrar, P2 Raio-X e a guarda rescisão+VIGIA. A guarda é o achado novo. **3.** Nova inteira. Laudo `logs/CODIGO-DOMINIO-VALIDO/c1/opus/opus.md`. `app/docs/RELATO.md:15413,15417–15425,15569` |
| `279aac944` | **1.** Certificação VM versus pista, requisito superado durante a leitura por aval. **2.** GREEN de `agente_no_modelo` sem rc válido. **3–4.** Predicado de arquivos de teste mais estreito que o runner e quarentena aberta. **5.** Disjuntor abre Opus pa

[truncado em 20000 de 21743 caracteres]

## 02/12 20:06 · sessao d80153bec9b4 · RAMO2-HERANCA-VAO · construtor · origem=Code

**RAMO2-HERANCA-VAO c19** entregue no diff da cópia, sobre `3303265473d987db681308c47458e48bc15b5df1`. O brief veda `git commit`. [nao verificado pelo Code]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 · Dia da jornada | O motor resolve o dia antes do recorte e publica o mapa. A composição reúne as fatias, e a partição de FT e as duas lavras leem o dia publicado. `ponto/motor_calculo_v2.py:2552,2618,2651,2938` · `ponto/services/fechamento.py:415,1358,1415` · `ponto/calculador/regras.py:398,407` | Na c18, tela e PDF mostram **8 h / 0 h** em 20–21/11, e as duas lavras mostram **4 h / 4 h**. Com a cura, as quatro saídas mostram **4 h / 4 h**. `ponto/tests/test_ramo2_heranca_vao.py:64,130,140` | Retirar `turno_distinto_no_feriado` da condição que vence a herança e restaurar `particionar_ft` da c18. A divergência volta na mesma asserção. `ponto/motor_calculo_v2.py:2627` · `ponto/tests/test_ramo2_heranca_vao.py:130` | c18 **1** · cura **0** · mutante **1** |
| 2 · Catraca | Re-registrei as âncoras medidas. O censo manteve **9 pareadores, 76 derivações e 73 ocorrências B1**. `core/tests/test_medida_turno_do_par.py:114,259,307,326,345,552` | A comparação exata falha com as âncoras antigas. `core/tests/test_medida_turno_do_par.py:568` | Restaurar só `LINHAS_REGISTRADAS` da c18 sobre o código curado. A herança volta a registrar `2613`, com `2628` medido. `core/tests/test_medida_turno_do_par.py:259,345,568` | cura **0** · âncoras antigas **1** |

**FILA**

- Code e opus verificam a suite integral, o Ruff e a execução Django do C2 de vínculo único, que passou a esperar as 4 h de dobra diretamente. As verificações desta entrega usaram testes em memória e censo AST. `ponto/tests/test_feriado_um_juiz_porta.py:1242` · `core/tests/test_medida_turno_do_par.py:568` · produção [nao verificado]
- O agrupamento de atraso para crédito parcial ainda usa a data civil da entrada. `ponto/services/credito_parcial.py:73,80` · `ponto/services/fechamento.py:1160`

## 02/12 19:59 · sessao bea63c836421 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A r6 ficou na cópia de trabalho, em 11 arquivos que já estavam no diff da r5. Sem commit, conforme a proibição explícita do brief. O recorte completo e a comparação executada na base continuam [não verificado]. [nao verificado]

O anexo contém **19 erros e 14 falhas de asserção**, incluindo **12** ocorrências de `veto=ordem_travas`. A coluna **Sítio** aponta para as linhas da r5. As referências de cura apontam para a cópia atual.

| Falha | Causada pelo diff? | Sítio na r5 | Cura | Prova |
|---|---|---|---|---|
| **4 × HE revogada na porta**. `test_he_revogada_na_porta.py:50,68,83,92` | Sim | `ponto/portas/he.py:360,502` | Na competência guardada, a recusa e a revogação tomam a trava da empresa antes da do colaborador. `ponto/portas/he.py:151–167` | RED de ordem em memória. PostgreSQL [não verificado]. `ponto/tests/test_os6_ordem_trava_he_memoria.py:31` |
| **7 × O273**. `test_o273_recusa_do_sistema_envelhece.py:116,196,211,222,271,332,345` | Sim | `ponto/portas/he.py:360,502` | Mesma cura. O veto segue no fechamento. `ponto/services/fechamento.py:971–997` | Mesmo RED. Os sete testes de integração [não verificado]. |
| **1 × bateria B-O273**. `test_o280_bateria_da_lei.py:2677` | Sim | `ponto/portas/he.py:360,502` | Mesma cura. `ponto/portas/he.py:151–167` | Mesmo RED. A bateria [não verificado]. |
| **3 × `NameError` no feriado**. `test_feriado_l097_c11.py:171,188,329` | Sim | `ponto/portas/he.py:203,502` | **Pendente.** A extração AST da outra obra precisa carregar o novo helper e fornecer os dublês de suas dependências. `ponto/tests/test_feriado_l097_c11.py:138,371` | Reproduzi os três `NameError` na cópia atual. `ponto/portas/he.py:214,513` |
| **4 × `ImportError` no C7**. `test_e4b_c4v14_memoria.py:124,132,140,146` | Sim | `chamados/models.py:2025` | A projeção temporal só é importada quando há corte. `chamados/models.py:2040–2049` | Os quatro testes passaram com os corpos reais extraídos e a borda ORM substituída em memória. `chamados/tests/test_e4b_c4v14_memoria.py:43–53` |
| **M1 com texto vazio**. `test_e4c_f5_voltaB_sitios.py:277` | Sim | `chamados/models.py:4743` | A resposta vigente usa o texto da projeção. A resposta histórica usa o texto do ato. `chamados/models.py:4740–4752` | RED em memória. O teste ORM [não verificado]. `chamados/tests/test_os6_relogio_memoria.py:56` |
| **JV3 sem `celula_absolveu`**. `test_jv3_reconciliar_vira_vigia.py:147` | O diff introduz o rollback do carimbo quando uma etapa posterior falha. O disparador do caso do anexo está [não verificado]. | `chamados/reconciliador.py:1524–1527,1583–1595` | A fábrica e a HE rodam em um segundo atomic, sob a trava do colaborador. Uma falha ali deixa o evento pendente e preserva o carimbo e o fecho do primeiro atomic. `chamados/reconciliador.py:1526–1554` | RED em memória com falha na fábrica e nova tentativa. O JV3 em PostgreSQL [não verificado]. `ponto/tests/test_os6_turno_aberto_saida.py:112,556` |
| **Mutante terminal → terminal**. `test_o261e_f1_porta_encerramento.py:303` | Sim | `chamados/services/disputa_emissao.py:2089` | Restabeleci a chamada que o mutante substitui no caminho sem corte. `chamados/services/disputa_emissao.py:2089–2092` | O mutante equivalente de E4B morreu por asserção. O teste original em PostgreSQL [não verificado]. `chamados/tests/test_e4b_classe_e_memoria.py:34` |
| **Ponta pequena com evento durante a primeira consulta**. `test_ponta_pequena_prazo_evento.py:159` | Sim | `chamados/reconciliador.py:1501,1508` | O consumidor lê o corte único após a primeira seleção e reserva os eventos posteriores ao corte. `chamados/reconciliador.py:1507–1512` | O RED da chegada durante a consulta e o teste existente de reserva passaram em memória. `chamados/tests/test_os6_relogio_memoria.py:500` · `ponto/tests/test_os6_turno_aberto_saida.py:94` |
| **Âncora do mutante da costura**. `test_e1_v15_escritor_pelo_juiz.py:373` | Sim | `chamados/services/fio.py:1150` | Restabeleci a chamada sem corte que recebe a mutação. `chamados/services/fio.py:1150–1153` | A catraca AST executou e detectou a escrita indevida injetada. `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:395,434` |
| **Selo da validação iniciada pelo ato**. `test_e4c_f5_volta3_selos.py:41` | Sim | `chamados/models.py:3522,3559` | **Pendente.** O selo exige igualdade sintática entre `ato_em` e a coluna. A validação histórica pode registrar o ato do corte e preservar uma validação posterior na coluna. O selo está fora do diff autorizado. `chamados/tests/test_e4c_f5_volta3_selos.py:20–29` · `chamados/models.py:3522–3536` | A divergência foi localizada no código. Reexecução em Django [não verificado]. |
| **7 × censo de respondedores**. `test_e3_catraca_respondedores.py:544,577,588,597,792,824,866` | Sim | `chamados/juizes.py:371–378` | `_slot_esperado` voltou a testar explicitamente a presença do instante da resposta atual e a compará-lo com o corte. `chamados/juizes.py:371–379` | Os 18 testes do censo passaram. `chamados/tests/test_e3_catraca_respondedores.py:482,560` |
| **Catraca de linhas do turno**. `test_medida_turno_do_par.py:566` | Sim | `ponto/turnos.py:1854–1855` | A documentação do corte ocupa uma linha a menos. A derivação voltou ao endereço registrado. `ponto/turnos.py:3044` | A comparação exata das linhas passou. `core/tests/test_medida_turno_do_par.py:342,566` |

Os 33 casos acima passam por caminhos tocados pelo diff. Os **21 rastros adicionais** `boom`, `x` e `c5` vieram sem nomes de teste ou pilhas no anexo. Sua origem e a hipótese de serem sondas ou mutantes ficam [não verificado]. [nao verificado]

**RED-CERTO.** Os quatro testes novos passaram na cópia e falharam por asserção contra a r5 e contra seus mutantes em memória. [nao verificado]

- **HE.** Retirar `travar_entrega` faz a ordem observada começar pelo colaborador, quando a asserção exige a empresa primeiro. `ponto/tests/test_os6_ordem_trava_he_memoria.py:31,112`
- **M1.** Usar o texto do ato em todo corte faz o juiz aceitar como respondida a pergunta cujo texto vigente está vazio. `chamados/tests/test_os6_relogio_memoria.py:56`
- **Outbox.** Ler o relógio antes da primeira seleção faz o contador de eventos lidos voltar de `1` para `0` no caso de chegada durante a consulta. `chamados/tests/test_os6_relogio_memoria.py:500`
- **Fábrica.** Recolocar a fábrica no atomic do carimbo faz a falha injetada apagar o carimbo que o teste exige preservar. `ponto/tests/test_os6_turno_aberto_saida.py:112,556`

**FILA**

1. Resolver os três `NameError` da extração AST do feriado e o selo da validação histórica. Os dois arquivos estão fora do diff autorizado. `ponto/tests/test_feriado_l097_c11.py:138,371` · `chamados/tests/test_e4c_f5_volta3_selos.py:41`
2. Code roda o recorte de integração, cruza com o resultado da base e confirma o disparador de JV3. Depois, certificação pelo Code e verificação pelo opus. [não verificado]

## 02/12 19:59 · sessao cdc7ebf1ccf9 · TURNO-ABERTO-CLASSE · construtor · origem=Code

**TURNO-ABERTO-CLASSE red1.** A worktree contém apenas o novo arquivo de testes, sobre a base `bae40f73a11276c010837ae459975b8af974e839`. O commit fica com o Code pela proibição explícita de `git commit` no brief. [test_turno_aberto_classe.py:1](/home/ronald/wt-codex-turno-aberto-classe-195040/app/chamados/tests/test_turno_aberto_classe.py:1)

| Caso | Regra | RC hoje | Mutante proposto para a cura |
|---|---|---|---|
| [42148, pós-C20 com S nomeado](/home/ronald/wt-codex-turno-aberto-classe-195040/app/chamados/tests/test_turno_aberto_classe.py:147) | A S da entrada declarada acende o marco cobrado, encerra a pergunta e resolve o chamado. A reentrega conserva o carimbo e o fecho. | `1` esperado [nao verificado]. O par fecha, mas a pergunta e o chamado seguem vivos. | Retirar o rejulgamento da célula antes do E2 no consumo. A ata anterior mantém o S apagado. |
| [42697, ramo sintético com virada de meia-noite](/home/ronald/wt-codex-turno-aberto-classe-195040/app/chamados/tests/test_turno_aberto_classe.py:172) | A S de 02/12 fecha a E de 01/12. O consumo relavra 01/12 e encerra a pergunta e o chamado daquele turno. O ramo do caso real está [nao verificado]. | `1` esperado [nao verificado]. O par fecha, mas a pergunta e o chamado seguem vivos. | Trocar o dia-turno pelo dia civil da S no rejulgamento. A célula de 01/12 conserva a cobrança. |

Os casos de legado ficaram em skip com `LEI TURNO-ABERTO-CLASSE 1` e `LEI TURNO-ABERTO-CLASSE 2`, ambos citando o dossiê. [test_turno_aberto_classe.py:183](/home/ronald/wt-codex-turno-aberto-classe-195040/app/chamados/tests/test_turno_aberto_classe.py:183)

Em memória, o pareador fechou a entrada declarada nas duas fixtures e o C6 manteve a pergunta viva com a ata anterior. Execução ORM e mutantes [nao verificado]. [ponto/turnos.py:1192](/home/ronald/wt-codex-turno-aberto-classe-195040/app/ponto/turnos.py:1192) · [chamados/juizes.py:1554](/home/ronald/wt-codex-turno-aberto-classe-195040/app/chamados/juizes.py:1554)

**FILA** — Code colhe o RED na base e repete após o pouso da OS6. Depois da cura, Code colhe a suíte e os mutantes, com verificação final pelo opus. [docs/PROMPTS.md:3349](/home/ronald/wt-codex-turno-aberto-classe-195040/app/docs/PROMPTS.md:3349) · [docs/LEIS.md:147](/home/ronald/wt-codex-turno-aberto-classe-195040/app/docs/LEIS.md:147) [nao verificado]

## 02/12 19:58 · sessao 080e53f94cbd · INVENTARIO-PELA-REGRA · leitura · origem=Code

**A porta, o ato e o efeito têm provas distintas.** `porta_da_tarefa` diz o que está disponível naquele dia. A sequência de `DecisaoPergunta` diz o que foi decidido. A lâmpada do próprio marco e a lavra vigente dizem o que o espelho reconheceu. A v3 cruza essas três leituras pelo mesmo colaborador, turno, célula e pergunta. `app/chamados/services/tarefa_do_dia.py:145`, `:863`; `app/chamados/models.py:4587`; `app/chamados/juizes.py:982`.

Os números abaixo são os da v2 fornecida. A execução da v3 e os totais recalculados estão **[nao verificado]**.

| EMP | A | B | C | D | E | ? | TOTAL | B+C+D |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 0 | 3 | 0 | 0 | 118 | 713 | 834 | 3 |
| 3 | 0 | 1 | 0 | 0 | 38 | 115 | 154 | 1 |
| 4 | 0 | 0 | 0 | 0 | 2 | 4 | 6 | 0 |

### 1. A e precedência com B

- **Porta do dia.** `tarefa_do_dia` ou `carga.tarefa` calcula a tarefa. `porta_da_tarefa` publica rota, fio, ação e fila. `_portas_da_tarefa` valida o alcance das ações administrativas e pode publicar `resolver_dia` a partir da oferta do calendário. `fio="admin"` também pode vir de um verbo residual, como `decidir`. `app/chamados/services/tarefa_do_dia.py:706`, `:756`, `:805`, `:835`, `:849`, `:863`, `:884`.
- **Porta da pergunta e da ausência.** A ação do fio chega a `acao_validar_pergunta` → `validar_pergunta` → `_carimbar_validacao`. `Resolver dia` chega a `veredito_celula_view` → `veredito_celula`, que pode gravar batidas ou criar ausência aprovada e lavrar via `admin`. A aprovação de ausência existente passa por `aprovar_ausencia`. O efeito da cobertura pode aparecer como `acesa=True` com `dispensada` na ata. `app/chamados/services/acoes_disputa.py:13`; `app/chamados/services/validacao.py:164`, `:711`, `:802`; `app/ponto/views.py:2774`, `:3521`, `:3548`; `app/ponto/services/veredito_celula.py:328`, `:337`, `:357`; `app/ponto/services/cartorio.py:800`.
- **A por validação.** A v3 exige validação vigente com linha de ato administrativo, materialização no horizonte posterior ao ato, julgamento da célula no mesmo horizonte, `fato_do_marco_no_espelho(p) is True` e `_pela_decisao == ("encerrada_pelo_juiz", [])`. Para ausência absorvida, exige `absorvida_aprovada`, aprovação da ausência que cobre o dia e dispensa lavrada. A v3 só usa essa prova para A quando a retenção é de marcos, todos os marcos físicos estão acesos e a tarefa terminou a leitura. Isso mede reconhecimento no espelho. O desfecho da retenção inteira exige a leitura do retentor. `app/chamados/models.py:4587`; `app/chamados/services/tarefa_do_dia.py:180`, `:191`, `:297`, `:485`; `app/chamados/juizes.py:982`; `app/ponto/services/cartorio.py:819`; `app/folha/export.py:1409`.
- **B vem antes de A.** No marco apagado e vencido da mesma célula, `validada_sem_efeito` atesta lavra vigente `nao`. `efeito_sem_lampada` atesta lavra `sim` e batida de origem quando o marco ainda está apagado. Para B, a v3 exige também a linha de validação vigente da pergunta. `aguarda_validacao` atesta ação ainda exigível. A função `_pela_decisao` isolada pode devolver `efeito_sem_lampada` para uma pergunta cujo marco já está aceso, pois ela recebe a batida de origem e a lavra, enquanto `_tarefa_pura` lê a lâmpada antes de chegar a essa função. A sonda cruza os dois resultados. `app/chamados/services/tarefa_do_dia.py:145`, `:172`, `:180`, `:303`, `:347`, `:485`; `app/chamados/models.py:4587`.

### 2. C, ausência conhecida

A resposta positiva é a composição que a própria Folha usa. `porta_da_tarefa(tarefa) is None` significa ausência conhecida de porta. Com `nao_sei=True`, a função devolve um envelope, inclusive quando `rota=None`. Para a outra perna, `_destinos_publicados` executa o projetor da causa. A v3 aceita a lista vazia quando a projeção foi feita com os insumos exigidos. Por exemplo, `_alvos_indefinida` também pode devolver vazio porque faltou a célula correspondente. A v3 conserva esse caso como `?`. `app/chamados/services/tarefa_do_dia.py:863`; `app/folha/fora_da_folha.py:233`; `app/folha/portas_retencao.py:17`, `:25`, `:37`, `:122`.

### 3. Os 243 de cadastro + app

`chamado_que_lista` liga a pergunta ao destino ou ao chamado da disputa. `_alvos_indefinida` liga a **causa da retenção** à ausência, vínculo, agenda ou Plano de Folgas. A ligação entre esses dois caminhos pode ser provada quando a cobrança por marco do mesmo dia contraria a regra do emissor, por exemplo `parcial_so_lista` para `PARCIAL_SEM_PERIODO`, ou `_veto_da_regua` com `VETO_DEGENERADA` e vínculo ausente. A v3 exige pergunta pendente no app, marco da mesma célula e chamado de furo com dia forte coincidente para atribuir D por essas regras. `app/chamados/services/fio.py:97`; `app/folha/portas_retencao.py:37`; `app/ponto/services/cartorio.py:416`; `app/chamados/models.py:1192`; `app/ponto/services/furos_vetados.py:18`.

Em `col1000/08-11`, os quatro marcos têm resposta de horário efetivamente pendente no app, e a retenção por cadastro aponta para Plano de Folgas. Isso prova a pendência das perguntas. A prova de que responder a elas resolve o protesto do dia está **[nao verificado]**. Em `col1052/19-11`, há ainda um marco esperando validação administrativa, embora o fio agregado publique `porta_app`. A v3 conserva a prova por pergunta e deixa o dia em `?` quando falta o nexo com o cadastro. O total dos 243 que mudaria de balde está **[nao verificado]**. `amostra_interrogacao.txt:1`, `:46`; `app/chamados/services/tarefa_do_dia.py:665`, `:802`, `:820`; `app/folha/portas_retencao.py:37`.

### 4. Os 24 com `tarefa_publica_nao_sei`

| Evidência da tarefa | Tratamento na v3 |
|---|---|
| `passivo_sem_linha` | `?` com `falta_linha_do_ato_passivo`. A projeção antiga pode ter data de validação sem a linha que sustenta a decisão. `app/chamados/services/tarefa_do_dia.py:157`; `amostra_interrogacao.txt:8`, `:9`. |
| `veredito_sem_lavra_vigente` | `?` com `falta_lavra_vigente_da_pergunta`. Em `col192/15-11`, a batida de origem e a lâmpada apagada aparecem junto desse retorno. `app/chamados/services/tarefa_do_dia.py:180`; `amostra_interrogacao.txt:54`. |
| `absorcao_pendente` com `aguardando_decisao` | E quando o conjunto dos marcos que explicam a retenção tem pendência comprovada. O estado identifica o DP. `app/chamados/services/tarefa_do_dia.py:191`, `:351`; `app/ponto/models.py:704`. |
| Célula, ata, lâmpada, teto ou identidade ausentes | `?` com a perna específica publicada pela tarefa. `app/chamados/services/tarefa_do_dia.py:244`, `:254`, `:313`, `:337`. |
| Incerteza da tarefa sem razão por marco | `?` com `falta_resposta_da_autoridade_da_porta`. A oferta plural do Resolver pode devolver `None`. `app/chamados/services/tarefa_do_dia.py:768`, `:786`; `app/colaboradores/services/calendario.py:125`. |

A repartição dessas razões nos 24 está **[nao verificado]**.

### PERGUNTAS

1. **Porta administrativa esperando o primeiro ato.** `aguarda_validacao` e oferta de `resolver_dia` podem coexistir com a retenção sem ato aplicável. Em `col1007/20-11` a validação está disponível e as quatro perguntas ainda aguardam o ato. O aval quer contar essa validação pendente em E como trabalho do DP, inclusive quando a tarefa só identifica `admin`? A v3 conta em E a decisão de ausência com estado explícito do DP. `amostra_interrogacao.txt:7`; `app/chamados/services/tarefa_do_dia.py:172`, `:835`; `app/ponto/models.py:704`.
2. **A medido pela saída da retenção.** Se A exigir saída do retentor, qual é a lista anterior de dias retidos para cruzar com o resultado posterior? A lavra `admin` grava `trabalhou`, `faltou` ou `justificado`, que ficam fora dos vereditos acusadores usados para montar o universo atual. `app/ponto/services/veredito_celula.py:357`; `app/escala/models.py:1772`, `:1780`; `app/folha/export.py:1409`.
3. **Pendência real junto de outra causa.** Qual prova autoriza fechar o dia inteiro em E quando a resposta está pendente no app, mas o retentor ainda acusa cadastro, batida órfã ou dívida de adesão? A v3 preserva `?` nesses casos enquanto a pendência observada só explica os marcos. `app/folha/portas_retencao.py:37`; `app/ponto/supra_juiz.py:517`; `app/ponto/services/cartorio.py:1314`; `amostra_interrogacao.txt:1`, `:3`.
4. **Férias com batida.** Qual efeito encerra o item civil para a métrica quando o anexo só tem o cruzamento férias × batida e os destinos para conferir? A v3 mantém o dia civil com o motivo próprio. `app/folha/export.py:478`, `:990`; `app/folha/portas_retencao.py:80`.

### Sonda v3 inteira

A ordem adotada é **D → B → A → E → C**. Cada `?` recebe uma perna principal para a soma de `NAO_SEI` conferir com `PERGUNTAS`. A v3 usa o calendário completo. Na v2, `NAO_PERGUNTADO` pulava uma dependência cuja falha pode tornar a oferta desconhecida. Para as obras, a sonda atribui cobertura quando mede a assinatura da obra e imprime `RESIDUO` quando a cobertura permanece **[nao verificado]**. Os registros da OS6, TURNO-ABERTO-CLASSE, HERANÇA e E4C definem recortes próprios. `app/colaboradores/services/calendario.py:600`, `:629`, `:814`; `app/docs/BACKLOG.md:2077`, `:2095`, `:2096`, `:2122`, `:2241`, `:2435`.

```python
import sys

BYTECODE_ANTES = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime
from unittest.mock import patch

EMPRESAS = (2, 3, 4)
JANELA = (date(2026, 10, 21), date(2026, 11, 20))
AGORA = datetime.fromisoformat("2026-12-02T19:30:00-03:00")
NV = "[nao verificado]"

T = "app/chamados/services/tarefa_do_dia.py"
J = "app/chamados/juizes.py"
P = "app/folha/portas_retencao.py"
X = "app/folha/export.py"
R = "app/colaboradores/services/calendario.py"
L = "app/ponto/services/cartorio.py"
V = "app/chamados/models.py"
S = "app/ponto/services/lastro.py"
F = "app/chamados/services/disputa_emissao.py"
O = "app/docs/BACKLOG.md"

CADASTRO = {
    "PREVISTO_COM_DIA_INDEFINIDO",
    "FASE_NAO_DECLARADA_COM_PREVISTO",
    "PARCIAL_SEM_PERIODO",
}
FURO_DE_MARCO = {"FURO_PARCIAL", "FURO_SEM_COBRANCA", "FURO_COM_COBRANCA_MORTA"}
B = {"validada_sem_efeito": f"{T}:185", "efeito_sem_lampada": f"{T}:187"}
DOC = {
    "ausencia_aguarda_documento": f"{T}:327",
    "absorcao_aguarda_documento": f"{T}:197",
}
FALTA_DA_TAREFA = {
    "sem_celula": (f"{T}:244", "falta_celula"),
    "ata_sem_lampadas": (f"{T}:254", "falta_ata_com_lampadas"),
    "passivo_sem_linha": (f"{T}:162", "falta_linha_do_ato_passivo"),
    "veredito_sem_lavra_vigente": (f"{T}:183", "falta_lavra_vigente_da_pergunta"),
    "lampada_nao_sabe": (f"{T}:313", "falta_estado_da_lampada"),
    "marco_fora_do_turno": (f"{T}:317", "falta_teto_do_marco_no_turno"),
    "instancia_sem_identidade": (f"{T}:335", "falta_identidade_da_instancia"),
}
OBRAS = {
    "OS6": f"{O}:2095",
    "TURNO-ABERTO-CLASSE": f"{O}:2096",
    "E4B-SCA-25": f"{O}:2435",
    "RESOLVER": f"{O}:2077",
    "RAMO2-HERANCA-VAO": f"{O}:2241",
    "E4C-F5-82-FALTA": f"{O}:2122",
    "RESIDUO": NV,
}


def tem_acao(marco, acao, dono):
    return any(a["acao"] == acao and a["de"] == dono for a in marco["acoes"])


def resultado(balde, causa, perna=None, obra="-"):
    return {
        "balde": balde,
        "causa": causa,
        "perna": perna,
        "obra": obra,
        "cobre": OBRAS.get(obra, "-"),
    }


def ler_pergunta(p, carga, sistema, D, pela_decisao, chamado_que_lista):
    atos = carga._dec.get(p.pk, ())
    leitura = carga._leituras[p.pk]
    razao, acoes = pela_decisao(
        p, atos, carga._efeitos, carga._fila, carga._passivo,
        carga._lavra, leitura=leitura,
    )
    ato = next(
        (a for a in reversed(atos)
         if a.ato == D.VALIDACAO and a.ato_em == leitura.validada_em),
        None,
    )
    validacao_admin = (
        ato is not None and ato.ato_por_id not in (None, sistema)
        and ato.ato_motivo not in (D.MOTIVO_PROJECAO_SEM_LINHA, D.MOTIVO_DO_CARIMBO)
        and p.pk not in carga._passivo
    )
    absorcao = atos[-1].absorcao_ausencia if atos and atos[-1].ato == D.ABSORCAO else None
    return {
        "p": p,
        "razao": razao,
        "acoes": acoes,
        "ancora": chamado_que_lista(p),
        "validacao_admin": ato.ato_em if validacao_admin else None,
        "absorcao": absorcao,
        "app": p.pk in carga._pendentes_app,
        "lavra": carga._lavra.get(p.pk),
        "efeito": p.pk in carga._efeitos,
    }


def prova_a(perguntas, cel, cobertura, sistema, fato_do_marco):
    for q in perguntas.values():
        p = q["p"]
        if p.fora_do_fato() or fato_do_marco(p) is not True:
            continue
        ato, efeito, julgamento = q["validacao_admin"], p.materializada_em, cel.julgada_em
        if (q["razao"] == "encerrada_pelo_juiz" and q["acoes"] == []
                and p.via_resolucao == p.VIA_DECLARACAO
                and ato and efeito and julgamento and ato <= efeito <= julgamento <= AGORA):
            return f"{J}:982"

        aus = q["absorcao"]
        if (q["razao"] == "absorvida_aprovada" and q["acoes"] == []
                and aus is not None and cobertura is not None and cobertura.pk == aus.pk
                and aus.aprovado_por_id not in (None, sistema)
                and aus.aprovada_em and julgamento and aus.aprovada_em <= julgamento <= AGORA
                and any(lp.get("acesa") is True and lp.get("dispensada") == aus.tipo
                        for lp in (cel.ata or {}).get("lampadas", ()) if isinstance(lp, dict))):
            return f"{L}:819"
    return None


def pendencia_marco(m, q, porta, cobertura):
    razao = m["razao"]
    if razao in DOC and tem_acao(m, "entregar_documento", "colaborador"):
        return DOC[razao]
    if tem_acao(m, "decidir_ausencia", "admin"):
        aus = q["absorcao"] if razao == "absorcao_pendente" and q else cobertura
        if (razao in ("absorcao_pendente", "ausencia_a_decidir") and aus is not None
                and aus.status == "aguardando_decisao"
                and any(a.get("ausencia") == aus.pk for a in m["acoes"])):
            return "app/ponto/models.py:705"
    if (q and q["app"] and porta and porta["rota"] == "porta_app"
            and tem_acao(m, "responder", "colaborador")):
        return f"{T}:802"
    return None


def classificar(d, tarefa, porta, destinos, cel, perguntas, cobertura,
                d_prova, sca, veto_resolver, turno_virada, sistema, fato_do_marco):
    cods = set(d["protestos"])
    motivo = d["motivo"]
    marco = [m for m in tarefa["instancias"] if m["tipo"] in ("E", "S")]
    faltam = [m for m in marco if m["lampada"] is False and m["vencido"] is True]
    cadastro = motivo == "espelho_indefinida" and bool(cods) and cods <= CADASTRO
    furo_de_marco = (
        motivo in ("espelho_furo", "espelho_cobrado")
        and ((bool(cods) and cods <= FURO_DE_MARCO)
             or (motivo == "espelho_cobrado" and not cods))
    )

    if d_prova:
        return resultado("D", d_prova, obra="RESIDUO")

    if cel is not None and motivo in ("espelho_furo", "espelho_cobrado"):
        for m in faltam:
            q = perguntas.get(m["pergunta_id"])
            razao = m["razao"]
            if q and razao in B and q["razao"] == razao and q["validacao_admin"]:
                return resultado("B", B[razao], obra="RESIDUO")

    if (cel is not None and furo_de_marco and marco and not tarefa["nao_sei"]
            and all(m["lampada"] is True and m["vencido"] is True for m in marco)
            and not any(m["acoes"] for m in tarefa["instancias"])):
        a = prova_a(perguntas, cel, cobertura, sistema, fato_do_marco)
        if a:
            return resultado("A", a)

    if cel is not None and furo_de_marco and faltam:
        leitura_completa = (
            all(m["lampada"] is not None and m["vencido"] is not None for m in marco)
            and (not tarefa["nao_sei"]
                 or (porta is not None and porta["rota"] is not None
                     and all(m in faltam or m["razao"] == "aceso"
                             for m in tarefa["instancias"])
                     and any(m["razao"] == "absorcao_pendente" for m in faltam)))
        )
        pendencias = [
            pendencia_marco(m, perguntas.get(m["pergunta_id"]), porta, cobertura)
            for m in faltam
        ]
        if leitura_completa and all(pendencias):
            return resultado("E", pendencias[0])

    if cel is not None and cadastro and destinos and porta is None:
        return resultado("E", f"{P}:37")

    destinos_conhecidos = (
        motivo not in ("espelho_indefinida", "espelho_cobranca_indevida")
        or cel is not None or "PARCIAL_SEM_PERIODO" in cods
    )
    if porta is None and destinos == [] and destinos_conhecidos:
        if sca:
            return resultado("C", f"{S}:153", obra="E4B-SCA-25")
        if turno_virada:
            return resultado("C", f"{F}:790", obra="TURNO-ABERTO-CLASSE")
        if veto_resolver:
            return resultado("C", f"{R}:511", obra="RESOLVER")
        return resultado("C", f"{T}:873", obra="RESIDUO")

    if cel is None and d["celula_id"] is not None:
        return resultado("?", f"{P}:25", "falta_mesma_celula_no_julgamento")
    razoes = [tarefa["razao"]] + [m["razao"] for m in tarefa["instancias"]]
    for razao in razoes:
        if razao in FALTA_DA_TAREFA:
            causa, perna = FALTA_DA_TAREFA[razao]
            return resultado("?", causa, perna)
        if razao.startswith("ato_desconhecido:"):
            return resultado("?", f"{T}:200", "falta_leitura_do_ato")
    if tarefa["nao_sei"]:
        return resultado("?", f"{T}:786", "falta_resposta_da_autoridade_da_porta")
    if cadastro and porta and porta["rota"] == "porta_app":
        return resultado("?", f"{P}:37", "falta_nexo_pergunta_causa_cadastro")
    if any(m["razao"] in B for m in faltam):
        return resultado("?", f"{V}:4587", "falta_linha_da_validacao_admin_vigente")
    if any(m["razao"] == "sem_pergunta" for m in faltam):
        return resultado("?", f"{T}:343", "falta_pergunta_do_marco")
    if (porta and porta["fio"] == "admin"
            and not any(q["validacao_admin"] for q in perguntas.values())):
        return resultado("?", f"{T}:805", "falta_ato_admin_para_medir_efeito")
    if "BATIDA_ORFA_FORA_TOLERANCIA" in cods:
        return resultado("?", "app/ponto/supra_juiz.py:517", "falta_nexo_orfa_marco_retido")
    if motivo == "espelho_nunca_bateu":
        return resultado("?", f"{L}:1314", "falta_desfecho_da_adesao")
    if motivo == "espelho_cobranca_indevida":
        return resultado("?", f"{S}:153", "falta_desfecho_da_cobranca_do_marco")
    return resultado("?", f"{X}:1430", "falta_desfecho_ligado_ao_motivo_da_retencao")


def ler():
    from django.contrib.auth import get_user_model
    from django.core.management.base import CommandError
    from django.db import connections
    from django.utils import timezone

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.juizes import dia_do_fato, fato_do_marco_no_espelho, tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import ChamadoColaborador, DecisaoPergunta
    from chamados.services.disputa_emissao import motivo_fora_da_fabrica
    from chamados.services.fio import chamado_que_lista
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.tarefa_do_dia import _pela_decisao, carga_da_tarefa, porta_da_tarefa
    from colaboradores.models import Empresa
    from colaboradores.services import calendario
    from folha import export
    from folha.fora_da_folha import dias_que_seguram
    from folha.portas_retencao import _acao_publicada, _destinos_publicados, telas_da_retencao
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.services.cartorio import parcial_so_lista
    from ponto.services.furos_vetados import vinculo_do_emissor
    from ponto.services.lastro import marcos_acesos

    hoje = timezone.localdate(AGORA)
    recusadas, vetados,

[truncado em 20000 de 29618 caracteres]

## 02/12 19:58 · sessao 87d4e15ab4e4 · TURNO-ABERTO-CLASSE · leitura · origem=Code

**A porta, com as guardas do dry, fechou 39 de 155 chamados (25,2%). Ficaram `FORA` 116 (74,8%).** Destes, 69 foram barrados antes do cartório e 47 voltaram ao estado anterior à tentativa. O recorte para a ETAPA 4 tem 25 chamados, em 25 células de 20 colaboradores. O rollback final do dry desfez também os 39 `FECHOU`. Correção da atualização anterior: `DESFEITO dry=1` está na linha 1430 do anexo. `s3.out:12–472`, `s3.out:473–1350`, `s3.out:1359–1392`, `s3.out:1430`, `dry_lote.py:410–468`.

A numeração dos anexos começa em `ETAPA = 3` e `lavra_de_prod=OK`, respectivamente. O hash da cópia não pôde ser confirmado pelo Git [nao verificado].

### 1. REPOSTO e fechamentos

`DEPOIS` mostra o estado **antes da reposição**, ainda dentro da tentativa. `REPOSTO` é a releitura **depois do rollback do grupo**, ainda dentro da transação maior. Os 47 `REPOSTO CH` contam chamados revertidos. Os 85 `REPOSTO PG` contam linhas de perguntas fotografadas na releitura, inclusive perguntas que já estavam mortas ou que ficaram iguais. Por exemplo, `36424` aparece resolvido com a PG `52715` morta em `DEPOIS`, e volta a `em_analise` com a PG viva em `REPOSTO`. `dry_lote.py:248–279`, `dry_lote.py:295–348`, `dry_lote.py:436–468`, `s3.out:490–499`, `s3.out:480–1335`.

| Empresa | 09/2026 | 10/2026 | 11/2026 | 12/2026 | `FECHOU` sem reposição do grupo | `FORA` |
|---|---:|---:|---:|---:|---:|---:|
| 2 | 7 | 0 | 23 | 6 | 36 | 79 |
| 3 | 0 | 0 | 2 | 0 | 2 | 31 |
| 4 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 — empresa desconhecida | 0 | 0 | 0 | 0 | 0 | 5 |
| **Total** | **7** | **0** | **25** | **7** | **39** | **116** |

A tabela conta `FECHOU` antes do rollback externo. Ao término do dry, **zero fechamentos persistiram**. `s3.out:473–1394`, `s3.out:1430`, `dry_lote.py:439–468`.

### 2. O que cada FORA prova

| Motivo | N | O que foi observado |
|---|---:|---|
| `S_nao_pareada_a_E_no_dia_do_chamado` | 64 | A S do recibo passou pelo filtro de batidas apuráveis e estava depois da E, dentro de 20 horas, mas seu PK não estava entre as saídas de turnos **fechados** com aquela E no dia do chamado. O S1 admite uma S avulsa nessa janela. O S3 exige o par e barra antes da porta. `s3.out:4–467`, `dry_lote.py:73–110`, `dry_lote.py:169–171`, `dry_lote.py:418–427`. | [nao verificado]
| `efeito_fora_do_grupo` | 11 | Depois da porta, mudou alguma linha ou campo monitorado de CH, PG ou outra CE do colaborador, segundo os PKs que o script excluiu da comparação. A saída não identifica a linha responsável em cada caso. `s3.out:499`, `s3.out:562`, `s3.out:576`, `s3.out:651`, `s3.out:672`, `s3.out:867`, `s3.out:1019`, `s3.out:1123`, `s3.out:1133`, `s3.out:1143`, `s3.out:1321`, `dry_lote.py:282–303`, `dry_lote.py:329–333`. |
| `ausente_ou_fora_da_classe` | 5 | Os PKs `42584`, `42697`, `42706`, `42724` e `42733` ficaram sem linha no `in_bulk` filtrado por `CLASSE`. Qual dos dois motivos vale para cada PK e qual é sua empresa [nao verificado]. `s3.out:468–472`, `dry_lote.py:22–23`, `dry_lote.py:162–166`, `dry_lote.py:412–416`. |
| `marco_sem_lastro_ch_*` | 21 | Falhou pelo menos um dos dois testes do script: lâmpada S do HF acesa com `luz` igual ao `HH:MM` da S do recibo, ou `marcos_acesos(...) is True`. A foto não imprime a ata nem o resultado de cada teste. Há fechamento transitório nessa classe, como `35548`. `s3.out:480–1335`, `s3.out:808–817`, `dry_lote.py:248–279`, `dry_lote.py:336–344`, `app/ponto/services/lastro.py:153–181`. |
| `pergunta_segue_viva_ch_*` | 15 | Passou pelo teste de lastro e pelo menos uma PG fotografada seguia viva. A releitura inclui por PK perguntas que trocaram de destino. Em `36176`, o CH chegou a `resolvido`, mas a PG `53962` foi para `36139` e seguiu viva. `s3.out:480–1335`, `s3.out:591–603`, `dry_lote.py:60–66`, `dry_lote.py:327–348`. | [nao verificado]

Há um **falso “fora do grupo” demonstrável**. A PG `65689` nasceu no próprio `36617`, com `dest=36617`, e apareceu em `DEPOIS`. Como `pg_ids` foi fixado em `ANTES`, o comparador contou a nova PG como externa. Corrigir essa classificação não torna o chamado elegível: a mesma PG nasceu viva e o CH permaneceu `aberto`. Nos outros dez `efeito_fora_do_grupo`, o registro responsável [nao verificado]. Nos 21 `marco_sem_lastro`, qual teste falhou em cada caso [nao verificado]. `s3.out:552–562`, `dry_lote.py:287–289`, `dry_lote.py:295–303`, `dry_lote.py:327–348`. [nao verificado]

### 3. As sete células da comp 09

| Célula | Colab | Dia | Chamado | Evidência |
|---:|---:|---|---:|---|
| 26834 | 371 | 14/09 | 22109 | `s3.out:957`, `s3.out:1351` |
| 29129 | 564 | 05/09 | 20353 | `s3.out:979`, `s3.out:1352` |
| 29131 | 564 | 07/09 | 20915 | `s3.out:988`, `s3.out:1353` |
| 29134 | 564 | 10/09 | 21381 | `s3.out:997`, `s3.out:1354` |
| 29136 | 564 | 12/09 | 21734 | `s3.out:1006`, `s3.out:1355` |
| 33164 | 701 | 05/09 | 20352 | `s3.out:1152`, `s3.out:1356` |
| 33178 | 701 | 19/09 | 23793 | `s3.out:1161`, `s3.out:1357` |

As sete saem do APPLY pelo recorte da **competência do dia do fato**, calculada pela janela da empresa. Isso inclui dias civis de outubro na comp 11, como `36213` em 31/10. A chamada direta `julgar_celula(colab, dia)` busca a célula daquele colaborador e dia e passa `[cel]` ao cartório. O cartório também executa operações por colaborador e há efeitos após o commit. Por isso o recorte sozinho prova o alvo da chamada direta, enquanto o dry só prova a igualdade dos campos externos que comparou antes do rollback. Alcance posterior em produção [nao verificado]. `s3.out:513–519`, `s3.out:1351–1358`, `dry_lote.py:109–110`, `dry_lote.py:282–294`, `dry_lote.py:324–333`, `app/ponto/services/fechamento.py:1718–1749`, `app/ponto/services/cartorio.py:1020–1027`, `app/ponto/services/cartorio.py:2092–2115`, `app/chamados/signals.py:229–240`, `app/chamados/signals.py:355–375`.

### 4. DIFF da comp 11

O chamado **36213**, emp 2, colab 265, célula 135811, é o único `FECHOU` desse colaborador. O `FOLHA` mostra cálculo dos dois lados e entrada no TXT de `0 → 1`. A rubrica **8069**, *Horas Faltas Parcial*, soma atraso e saída antecipada. O TXT usa centésimos de hora, então `254` significa **2,54 horas decimais**. O `0` é a ausência da chave no TXT simulado anterior. A parcela dessas 2,54 horas que veio de atraso ou de saída antecipada [nao verificado]. `s3.out:513–519`, `s3.out:1399`, `s3.out:1419–1420`, `app/folha/export.py:34–45`, `app/folha/export.py:400–416`, `app/folha/services/vigia_txt.py:153–166`.

**O contador de cálculo fecha para o universo do script. A cobertura de rubricas é a do TXT emitível.** O `FOLHA` cobre 32 colaboradores que passaram pela pré-prova da comp 11, 24 da emp 2 e 8 da emp 3, todos calculados dos dois lados. Inclui os 20 colaboradores dos `FECHOU` da 11. Entre esses 20, seis entram no TXT dos dois lados, um passa a entrar e **13 ficam sem linha nos dois lados**. Nos 13, o DIFF não mede variação das rubricas calculadas. O anexo também não demonstra cobertura de frota, igualdade do TXT já entregue ou o efeito isolado de rodar somente a comp 11. O `diff11` roda depois de o dry tentar as demais competências. `s3.out:1359–1429`, `dry_lote.py:351–394`, `dry_lote.py:428–465`, `app/ponto/services/fechamento.py:615–620`, `app/folha/export.py:819–850`, `app/folha/services/vigia_txt.py:130–166`.

### 5. ETAPA 4 — texto para usar com o anexo

No `dry_lote.py` fornecido, troque a primeira linha por `ETAPA = 4` e acrescente o bloco abaixo ao fim. O bloco reutiliza S1, S2 e S3 e filtra o `ALVOS` original pelos 25 pares CH/CE comprovados. A foto grava os campos concretos antes da primeira escrita. A ETAPA 4 revalida a competência e a célula, mede os efeitos síncronos e usa a guarda de callbacks existente, porque fechar uma disputa pode agendar materialização de batida. O DIFF esperado é conferido antes do commit e a prova de frota é relida depois. O bloco imprime os IDs para o DP e roda a sonda S1 ao fim. Execução, resultados em produção e efeitos posteriores do consumidor de eventos [nao verificado]. `dry_lote.py:1–2`, `dry_lote.py:73–110`, `dry_lote.py:169–184`, `dry_lote.py:295–394`, `s3.out:473–874`, `s3.out:1359–1392`, `app/chamados/services/foto_e4b.py:30–84`, `app/chamados/signals.py:122–146`, `app/ponto/portas/celula.py:975–1002`, `app/chamados/reconciliador.py:1523–1543`, `CLAUDE.md:479–488`, `app/docs/LEIS.md:155–156`.

```python
import json
import os
from hashlib import sha256

from chamados.services.disputa_emissao import push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import medir_callbacks
from colaboradores.models import Empresa
from escala.models import EventoCelula
from folha.export import eventos_do_fechamento_da_competencia, hash_do_txt
from folha.models import ExportacaoDominio
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.fechamento import (
    empresas_exportadas_no_escopo,
    universo_da_competencia,
)

# ch_pk -> cel_pk. A S de cada CH vem do recibo original em ALVOS.
CELULAS_11 = {
    36171: 124826, 36213: 135811, 36612: 140339, 36824: 129211,
    37274: 128345, 37387: 130040, 37586: 129545, 37589: 129483,
    38278: 138363, 38289: 129951, 38343: 137154, 38536: 132928,
    38675: 142995, 38693: 134428, 38947: 144142, 39041: 129552,
    39044: 129490, 39045: 127393, 39078: 129831, 39085: 129955,
    39679: 130423, 39755: 136821, 39759: 138371, 39760: 129835,
    40131: 127895,
}
REVERSAO_11 = "/tmp/turno_aberto_antes_comp11.txt"


def json_linha(valor):
    # O default=str preserva os microssegundos dos campos datetime.
    return json.dumps(valor, default=str, ensure_ascii=False, sort_keys=True)


def hash_linhas(qs):
    digest = sha256()
    for linha in qs.order_by("pk").values().iterator(chunk_size=2000):
        digest.update((json_linha(linha) + "\n").encode("utf-8"))
    return digest.hexdigest()


def protegidos():
    exportacoes = []
    for linha in ExportacaoDominio.objects.order_by("pk").values():
        linha["sha256_conteudo"] = hash_do_txt(linha.pop("conteudo"))
        exportacoes.append(linha)
    return {
        "exportacoes": exportacoes,
        "batidas": hash_linhas(Batida.objects.all()),
        "outras_celulas": hash_linhas(CelulaDia.objects.exclude(pk__in=CELULAS_11.values())),
        "mensal_09": hash_linhas(FechamentoMensal.objects.filter(mes=9, ano=2026)),
        "dia_pago_09": hash_linhas(DiaPago.objects.filter(mes=9, ano=2026)),
    }


def foto_reversao(grupos):
    ch_ids, pg_ids, cel_ids = set(), set(), set()
    por_grupo = {}
    for chave, grupo in grupos.items():
        ids = {item.ch.pk for item, _, _ in grupo}
        pks = {p.pk for pk in ids for p in perguntas(pk)}
        ch_ids.update(ids)
        pg_ids.update(pks)
        cel_ids.update(cel.pk for _, cel, _ in grupo)
        por_grupo[chave] = pks

    foto_antes = {
        "competencia": comp_txt(COMP_DIFF),
        "chamados": list(CH.objects.filter(pk__in=ch_ids).order_by("pk").values()),
        "perguntas": list(PG.objects.filter(pk__in=pg_ids).order_by("pk").values()),
        "celulas": list(CelulaDia.objects.filter(pk__in=cel_ids).order_by("pk").values()),
    }
    texto = json_linha(foto_antes)
    fd = os.open(REVERSAO_11, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arq:
        arq.write(texto + "\n")
        arq.flush()
        os.fsync(arq.fileno())
    print(f"REVERSAO arquivo={REVERSAO_11}", flush=True)
    print(texto, flush=True)
    return por_grupo


def fora_do_ato(grupo, pg_ids):
    item, cel, _ = grupo[0]
    cid = item.ch.colaborador_id
    ch_ids = [l.ch.pk for l, _, _ in grupo]
    consultas = (
        CH.objects.filter(colaborador_id=cid).exclude(pk__in=ch_ids),
        PG.objects.filter(disputa__colaborador_id=cid).exclude(pk__in=pg_ids),
        CelulaDia.objects.filter(colaborador_id=cid).exclude(pk=cel.pk),
        EventoCelula.objects.filter(colaborador_id=cid).exclude(celula_id=cel.pk),
    )
    return tuple(list(qs.order_by("pk").values()) for qs in consultas)


def foto_frota11():
    mes, ano = COMP_DIFF
    frota = {}
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        for empresa in Empresa.objects.order_by("pk"):
            ids = set(universo_da_competencia(mes, ano, empresa.pk)
                      .values_list("pk", flat=True))
            if not ids:
                continue
            calculados = recalcular_fechamento_mes(
                mes, ano, empresa_id=empresa.pk, colaborador_ids=sorted(ids),
                somente_leitura=True, retornar_objeto=True, propagar_falha=True,
            )
            linhas, entram = montar_linhas_export(
                empresa, mes, ano, fechamentos=list(calculados.values()),
            )
            eventos = {
                pk: dict(eventos_do_fechamento_da_competencia(fech))
                for pk, fech in calculados.items()
            }
            frota[empresa.pk] = (ids, linhas, entram, eventos)
    return frota


def conferir_frota11(antes, depois, aceitos, matricula_265, imprimir=False):
    if antes.keys() != depois.keys():
        raise Fora("empresas_da_frota_mudaram")
    for emp, (ids, linhas, entram, eventos) in antes.items():
        ids_depois, novas, entram_depois, eventos_depois = depois[emp]
        if ids != ids_depois or eventos.keys() != eventos_depois.keys():
            raise Fora(f"universo_ou_cobertura_mudou_emp_{emp}")
        movidos = {pk for pk in eventos if eventos[pk] != eventos_depois[pk]}
        mudou_entrada = entram ^ entram_depois
        if any((emp, pk) not in aceitos for pk in movidos | mudou_entrada):
            raise Fora(f"folha_moveu_fora_do_recorte_emp_{emp}")

        diff = diff_de_linhas(conteudo_do_txt(linhas), novas)
        valores = {(d["matricula"], d["rubrica"], d["valor_vigente"], d["valor_hoje"])
                   for d in diff["por_chave"]}
        esperado = {(matricula_265, "8069", 0, 254)} if (
            emp == 2 and (2, 265) in aceitos
        ) else set()
        if (valores != esperado or diff["datas_por_chave"]
                or diff["desconhecidas"] or diff["datas_sem_dono"]):
            raise Fora(f"diff_txt_divergiu_do_dry_emp_{emp}")

        if imprimir:
            print(f"FROTA emp={emp} comp={comp_txt(COMP_DIFF)} universo={len(ids)}"
                  f" calculo_antes={len(eventos)} calculo_depois={len(eventos_depois)}"
                  f" sem_calculo={len(ids - eventos.keys())}"
                  f" entra_antes={len(entram)} entra_depois={len(entram_depois)}"
                  f" rubricas_txt_movidas={len(valores)}")
            for pk in sorted(movidos):
                a, b = eventos[pk], eventos_depois[pk]
                delta = {k: [a.get(k), b.get(k)]
                         for k in sorted(a.keys() | b.keys()) if a.get(k) != b.get(k)}
                print(f"FROTA_EVENTOS emp={emp} colab={pk} {json_linha(delta)}")


def apply11():
    if (connection.schema_name != "juliani"
            or getattr(settings, "HASNER_SOMBRA", False)
            or connection.settings_dict["HOST"] == "sombra_db"
            or connection.settings_dict["NAME"] == "sombra"):
        print("APPLY_CANCELADO motivo=envelope_invalido")
        return

    grupos, escopo = defaultdict(list), {}
    aceitos, fechados = set(), []
    saida_folha = io.StringIO()

    try:
        with transaction.atomic(durable=True), push_disputa_silenciado(): [nao verificado]
            PG.trava_na_ordem(
                sorted({ch.colaborador_id for _, ch, _ in alvos() if ch is not None}),
                chamados=sorted(ALVOS), abertas_do_colaborador=True,
            )
            agora = timezone.now()
            for pk, ch, s_pk in alvos():
                emp = ch.colaborador.empresa_id if ch else 0
                try:
                    if ch is None:
                        raise Fora("ausente_ou_fora_da_classe")
                    item = linha(ch, agora, s_pk)
                    cel, _, _, hf = prova(item)
                    if (item.comp != COMP_DIFF or cel.pk != CELULAS_11[pk]
                            or competencia_do_fato(ch.colaborador, cel.data) != COMP_DIFF):
                        raise Fora("competencia_ou_celula_divergiu_do_dry")
                except Fora as exc:
                    print(f"FORA ch={pk} emp={emp} motivo={exc}")
                    continue
                grupos[emp, ch.colaborador_id, item.dia].append((item, cel, hf))
                _, colabs = escopo.setdefault(emp, (ch.colaborador.empresa, {}))
                colabs[ch.colaborador_id] = ch.colaborador

            if not grupos:
                print("APPLY_VAZIO")
                return
            if empresas_exportadas_no_escopo(*COMP_DIFF, empresa_ids=escopo):
                raise Fora("competencia_11_exportada_no_recorte")

            matricula_265 = ""
            if 2 in escopo and 265 in escopo[2][1]:
                matricula_265 = (escopo[2][1][265].codigo_dominio or "").strip().zfill(10)
            guarda_antes = protegidos()
            print("PROTEGIDOS_ANTES", json_linha(guarda_antes), flush=True)
            frota_antes = foto_frota11()
            antes = {emp: foto_folha(empresa, cs) for emp, (empresa, cs) in escopo.items()}
            perguntas_antes = foto_reversao(grupos)

            for chave, grupo in sorted(grupos.items()):
                emp, cid, dia = chave
                pg_ids = perguntas_antes[chave]
                try:
                    with transaction.atomic():
                        externo = fora_do_ato(grupo, pg_ids)
                        inicio = len(connection.run_on_commit)
                        tentar(grupo)
                        _, recusas = medir_callbacks(connection, inicio)
                        if recusas:
                            raise Fora(recusas[0][1])
                        if fora_do_ato(grupo, pg_ids) != externo:
                            raise Fora("efeito_fora_do_grupo_apply")
                        for item, _, _ in grupo:
                            ch, ce, _, vivas = foto("CONFERIDO", item.ch, dia, sorted(pg_ids))
                            if (ce is None or ce.pk != CELULAS_11[ch.pk]
                                    or ch.status_local not in ENCERRADOS or vivas
                                    or marcos_acesos(ch, ce) is not True):
                                raise Fora("desfecho_divergiu_apos_callbacks")
                except Fora as exc:
                    for item, _, _ in grupo:
                        foto("REPOSTO", item.ch, dia)
                        print(f"FORA ch={item.ch.pk} emp={emp} motivo={exc}")
                    continue
                aceitos.add((emp, cid))
                fechados.extend((item, cel) for item, cel, _ in grupo)

            if protegidos() != guarda_antes:
                raise Fora("estado_protegido_mudou")
            if empresas_exportadas_no_escopo(*COMP_DIFF, empresa_ids=escopo):
                raise Fora("competencia_11_exportada_durante_o_ato")
            conferir_frota11(frota_antes, foto_frota11(), aceitos, matricula_265)
            with redirect_stdout(saida_folha):
                diff11(escopo, antes, aceitos)
    except Exception as exc:
        motivo = str(exc) if isinstance(exc, Fora) else type(exc).__name__
        print(f"APPLY_CANCELADO motivo={motivo}")
        return

    print(f"APPLY_GRAVADO comp={comp_txt(COMP_DIFF)} fechou={len(fechados)}")
    for item, cel in fechados:
        ch = item.ch
        print(f"FECHOU ch={ch.pk} emp={ch.colaborador.empresa_id} cel={cel.pk}"
              f" batida_e={item.entrada.pk} batida_s={item.saida.pk}"
              f" comp={comp_txt(COMP_DIFF)}")
        print(f"DP emp={ch.colaborador.empresa_id} colab={ch.colaborador_id}"
              f" ch={ch.pk} dia={item.dia} cel={cel.pk}")
    print(saida_folha.getvalue(), end="")
    try:
        guarda_depois = protegidos()
        print("PROTEGIDOS_DEPOIS", json_linha(guarda_depois))
        if guarda_depois != guarda_antes:
            raise Fora("estado_protegido_d

[truncado em 20000 de 20385 caracteres]

## 02/12 19:57 · sessao 965323640f56 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

BLOQUEIA 3

1. **Documento servido.** O mutante nomeado morreu. Com o HTML inteiro em `<!-- ... -->`, a c4 e a c5 com a regex restaurada publicaram `pronto: true` e largura `1366`. A c5 devolveu o motivo esperado, sem largura. Resta um falso verde no `normal`: trocar `<script>` por `<script nomodule>` preserva `pronto: true`, `1366` e saída `0` no transporte simulado. O parser aceita o atributo e o filho executa o script no VM. A execução desse HTML no Chromium real ficou [nao verificado]. [Parser:39](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:39) · [Filho:161](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/smoke_feriado_chromium_controlado.js:161) · [RED:95](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:95)

2. **Contexto e documento.** Os três cenários novos falharam pelo motivo certo com o lançador c4: publicaram `999`. Na c5 publicaram `1366`. Retirar a comparação dos `backendNodeId` fez o concorrente voltar a publicar `999`. Há uma regressão nas parciais: atrasei a resposta de `Runtime.releaseObject` do documento inicial até depois da parcial da recarga. A c5 sobrescreveu `1366` com os `999` do documento anterior. A c4 preservou `1366`. A guarda de documento atual só vale para `pronto: true`. [REDs:135](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:135) · [Lançador:148](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/smoke_feriado_chromium.js:148) · [Publicação:162](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/smoke_feriado_chromium.js:162)

3. **Erro CDP engolido.** Entreguei um erro interno de `Runtime.evaluate` logo após a destruição do contexto concorrente. A c5 converteu o erro em `{}`, publicou `pronto: true` e saiu `0`, sem registrar o erro. Com o contexto ainda registrado, o mesmo erro apareceu no veredito. O ramo descarta qualquer erro do comando quando o contexto já saiu do mapa. [Lançador:73](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/smoke_feriado_chromium.js:73)

**Recarga curada.** Com o filho c5, o lançador c4 publicou `pronto: true` e saiu `0` diante da rejeição injetada após o binding. A c5 devolveu o motivo exato e saiu `1`. Remover só a espera pela confirmação restaurou o falso verde. Na c5, o filho libera a rejeição ao receber `Runtime.releaseObject`. O `setImmediate` serve à comparação com a c4 e enfileira a resposta sem atraso cronometrado. [Filho:218](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/smoke_feriado_chromium_controlado.js:218) · [Lançador:162](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/smoke_feriado_chromium.js:162) · [RED:164](/home/ronald/codex_ws/c0cfd6abba07310f31d9cab15e8175cc644fbe69/app/core/tests/test_smoke_feriado_chromium.py:164)

Os contrafactuais rodaram em memória com transporte simulado. Node nativo, as ordens de eventos no Chromium real e o verde na pista3 seguem [nao verificado]. [nao verificado]

## 02/12 19:53 · sessao 400a9ea3ce0c · INVENTARIO-PELA-REGRA · verificador · origem=Code

BLOQUEIA 6

1. **ESC-09 mede o intervalo, mas deixa passar a remoção da regra de interjornada.** Os 600 min e o déficit de 60 min estão escritos antes do teste, com CLT art. 66. A asserção calcula `660 - descanso` no próprio teste, a partir das mesmas batidas que ele fixa em 22h e 8h. Suprimir o tratamento do déficit no sistema preservaria essas asserções. O delta também deixa ESC-09 sem mutante dirigido. `app/ponto/tests/test_inventario_escala.py:349–377`, `app/folha/tests/_inventario_c3_mutantes.py:371–398`
2. **CMP-09/10/11-PONTO deixam passar o desaparecimento do repouso.** Os gabaritos de zero falta, desconto e cobrança vêm antes do código e têm controle positivo de cobrança. As asserções do dia de repouso aceitam a mesma saída de um dia sem jornada prevista, inclusive se ele for marcado como fora do vínculo. Falta uma asserção de repouso e um mutante dirigido a essa distinção. `app/folha/tests/test_inventario_competencia.py:149–154,298–320,331–355,368–397`, `app/folha/tests/_inventario_c3_mutantes.py:371–398`
3. **CMP-12/13/14 têm RED de rescisão sem mordida.** Executei o instrumento em memória. `controle` e `red-rescisao` saíram com `OK`. O modo RED usa a função intacta e as mesmas expectativas do controle. O delta troca o gabarito anterior de entrada no TXT pelo de rescisão e cita H12, mas o aval que sustenta a troca e sua precedência sobre o código atual ficam **[nao verificado]**. Os três mutantes `rescisao-*` morreram. `app/folha/tests/_inventario_c3_mutantes.py:183–201,385–388,403–410`, `app/folha/tests/test_inventario_competencia.py:399–403,432–436,457–461`
4. **CMP-13 perdeu a asserção do movimento mensal de dezembro.** O delta remove a prova dos 400 centésimos e passa a conferir `('entra', None)` e elegibilidade. Um exportador que devolva `linhas=[]` mantendo o colaborador elegível passa no ramo de dezembro. `app/folha/tests/test_inventario_competencia.py:136–147,447–455`
5. **AUS-12 e CMP-15-PONTO declaram um destino que o teste deixa passar.** Os recortes de 12+18 e 6+24 e as verificações de falta e cobrança sustentam o gabarito de ponto. `gozo-perde-dia-20` e `gozo-vira-8792` morreram. O envio de férias e terço pelo módulo próprio fica **[nao verificado]**. O mutante de 8792 exercita a geração de falta em memória, e o CMP-15-PONTO confere a 8792 com controle positivo. Nenhum dos dois observa o encaminhamento de férias e terço. `app/ponto/tests/test_inventario_ausencia.py:257–282`, `app/folha/tests/test_inventario_competencia.py:501–520`, `app/folha/tests/_inventario_c3_mutantes.py:288–307,337–368`
6. **O selo LEI abrange pendências de enunciado, cadastro e contrato.** AUS-11 declara que faltam enunciado e aval do efeito cadastrado. FOL-15 aguarda especificação externa. O censo ainda chama 32 IDs sem enunciado de `skip LEI`. ESC-09-HE50, CMP-09/10/11 e CMP-15 delimitam perguntas de lançamento, fórmula ou unidade. A ausência de regra aplicável a essas perguntas fica **[nao verificado]**. `app/ponto/tests/test_inventario_ausencia.py:250–255`, `app/folha/tests/test_inventario_folha.py:423–428`, `app/folha/tests/_inventario_c3_mutantes.py:24–29,104–121`, `app/ponto/tests/test_inventario_escala.py:379–385`, `app/folha/tests/test_inventario_competencia.py:289–295,322–328,358–365,491–498`

**Demais resultados do delta**

- **ESC-08, AUS-05 e AUS-09.** Os gabaritos estão escritos antes das chamadas ao sistema e têm asserções sobre as saídas correspondentes. Morreram os três `folga-em-*`, `furo-apagado`, `furo-vira-falta` e `inss-ignora-supressao`. `app/ponto/tests/test_inventario_escala.py:326–347`, `app/ponto/tests/test_inventario_ausencia.py:101–137,196–220`, `app/folha/tests/_inventario_c3_mutantes.py:204–252,310–334`
- **CMP-01 a CMP-04 e DSR de CMP-14.** Morreram `corte-trocado`, os cinco modos `movimento-*` de CMP-02 e `dsr-conta-coincidencia-duas-vezes`. CMP-03 exige ausência do registro de dobra após compensação integral. RED ou mutante específico da compensação **[nao verificado]**. `red-dsr-posterior` mordeu na asserção de CMP-14, com `(1, 0)` diante do esperado `(0, 0)`. `app/folha/tests/test_inventario_competencia.py:73–74,188–244,479–489`, `app/folha/tests/_inventario_c3_mutantes.py:124–180,262–285`
- **Instrumentação.** As novas chamadas de cobrança recebem `agora` explícito, exigem célula julgada e conferem emissão e chamados vivos em valores separados. O controle positivo exige `(1, 1)`. Nenhum `except` novo nos trechos auditados. Execução da suíte Django e anterioridade dos gabaritos à implementação **[nao verificado]**. `app/folha/tests/_celulas.py:32–41`, `app/ponto/tests/test_inventario_escala.py:179–187`, `app/folha/tests/test_inventario_competencia.py:37–47`

## 02/12 19:52 · sessao 2e4336817954 · PISTA3-NA-ESTEIRA · construtor · origem=Code

A c18 ajusta o **BLOQUEIA 2** no selo de rota. As duas recusas incompletas após aceite agora exigem `ERRO-INFRA PISTA` do job aceito, rc `71`, uma chamada a `espera` e zero chamadas a `log` e à trava. O diff da wt contém apenas o selo de rota. [test_suite_rota_pista.sh:277](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:277)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Recusas após aceite | [Casos de rota:380](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:380) | Na c17, `recusa` e `recusa_nua` esperavam uma ida à trava e receberam zero. | Reintroduzir `_rota_vm` no `71` sem cabeçalho ou sem `imagem=` falha por chamar a trava. `recusa_com_imagem` também falha ao desviar um recibo completo para a trava. | Rota c17 `1`, c18 `0` |
| Divergência e âncoras | [Mutantes de rota:430](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:430) | Na c17, `recusa_qualquer_71` escapava e a âncora de `recusa_com_imagem` estava ausente. | Aceitar SSH `255` com recibo `71` agora falha pela chamada indevida ao log. Ignorar ID ou SHA aceita recibo alheio. Pular a guarda de completude troca o diagnóstico. Encerrar a espera sem cabeçalho ou permitir uma quarta tentativa altera a contagem. Remover ou duplicar a âncora de `recusa_com_imagem` deu `1` na prova isolada. | Rota c18 `0` |
| Pouso | [OOM:487](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:487) · [Estimativa:609](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:609) · [Recusa:731](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:731) | O juiz recebe OOM ausente ou duplicado. Histórico ambíguo sem medida vai à VM antes do aceite. Recusa após aceite encerra em `71`. | Exigir OOM no coletor, converter histórico ambíguo em infra ou repetir a recusa pela trava derruba o caso correspondente. | `test_suite_pouso_na_pista.sh` `0` | [nao verificado]
| Regressão c16 | [Recusas pre-opus:258](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pista_c16.sh:258) | As duas recusas param na espera. | `repete_recusa` introduz uma chamada à trava onde o selo exige zero. | `test_suite_pista_c16.sh` `0` |

Rodei os casos e mutantes da rota com Git real em um repositório bare temporário dentro de `bin/`. Adaptei apenas a montagem durante a execução, pois a fixture original cria `.git` e chama `git commit`. Execução com a montagem original [nao verificado]. [Fixture de rota:142](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:142) [nao verificado]

**FILA** — O commit ficou pendente pelo veto explícito do brief. Certificação pelo Code e pelo opus verificador [nao verificado]. [nao verificado]

## 02/12 19:52 · sessao adb70b22b494 · RAMO2-HERANCA-VAO · verificador · origem=Code

BLOQUEIA 2

1. **C4 ainda tem dois escritores para `dia_da_jornada`.** O motor atribui o dia e já o usa para recortar a competência e decidir a folga. Depois, `particionar_ft` percorre turnos consecutivos, aplica outro critério de atribuição e sobrescreve o mapa composto. Na fixture nova, `somar_periodos` mediu **8 h / 0 h** antes da partição e **4 h / 4 h** depois, para 20/11 e 21/11. Tela e PDF recebem o resultado antes dessa reatribuição. As duas lavras recebem o mapa reescrito. É uma única causa para os itens 1 e 2. `app/ponto/motor_calculo_v2.py:2610,2658,2677,2689` · `app/ponto/calculador/regras.py:398,469,471` · `app/ponto/services/espelho.py:84,1186,1263` · `app/ponto/services/fechamento.py:1185,1424,1481`
2. **A catraca de linhas continua vermelha.** No censo AST da cópia, `heranca_por_gap` mede `[2624]` nos dois grupos e registra `[2613]`. O B1 de `MotorBase.calcular_mes` mede `[2610, 2618, 2619]` e registra `[2608]`. A redução de duas linhas em `carregar_dono` também deslocou as oito ocorrências B1 de `recalcular_fechamento_mes` e a ocorrência de `_so_a_data`. `app/core/tests/test_medida_turno_do_par.py:259,307,326,328,345,568` · `app/ponto/motor_calculo_v2.py:2610,2624` · `app/ponto/services/fechamento.py:304,866,1821`

### Os 11 itens da tri17b

| Nº | Curado no delta? | Prova |
|---|---|---|
| 1 · a · C4 motor | **Parcial.** A HE100 passa a usar o dia reatribuído. A origem continua publicando o dia herdado. | `app/ponto/tests/test_ramo2_heranca_vao.py:73,82` · `app/ponto/calculador/regras.py:471` · `app/ponto/services/dia_pago.py:261` |
| 2 · a · C4 oráculo | **Parcial.** A projeção em memória entrega `(4, 0, 0)` em D e `(0, 0, 4)` em D+1. Consome a mesma reescrita do item 1. | `app/ponto/tests/test_ramo2_heranca_vao.py:84` · `app/ponto/calculador/alimentacao.py:353,376` · `app/ponto/services/fechamento.py:1463,1481` |
| 3 · a · Ruff | **Sim, para o B023 apontado.** A `lambda` vincula `feriado` no argumento padrão. | `app/ponto/tests/test_ramo2_heranca_vao.py:104` |
| 4 · a · TT5 | **Sim.** A impressão nova existe em `montar_dias` e o pendente segue registrado. A checagem de texto encontrou todas as impressões de tela. | `app/core/juizes.py:909` · `app/ponto/services/espelho.py:458` · `app/core/tests/test_contract_juiz_tela.py:34` |
| 5 · a · Censo de escala | **Sim.** O censo mediu apenas `{'escala/alimentacao.py': 1}`, a ocorrência esperada da juíza. | `app/ponto/services/fechamento.py:311` · `app/escala/alimentacao.py:189,276` · `app/escala/tests/test_contract_juiz_escala.py:228` |
| 6 · b · Catraca | **Não.** O registro de linhas diverge do censo, conforme o bloqueio 2. | `app/core/tests/test_medida_turno_do_par.py:568` |
| 7 · a · Lápide PDF | **Sim.** O texto voltou no comentário e as duas chaves somem ao filtrar comentários. | `app/relatorios/pdf_espelho.py:290` · `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96` |
| 8 · a · RED PDF/espelho | **Sim, na fixture.** O `side_effect` preenche `resumo` com `somar_periodos` no recorte testado. As asserções continuam conferindo os minutos da tela e as horas do PDF. | `app/ponto/tests/test_ramo2_heranca_vao.py:464,507,517` |
| 9 · b · Derivados | **Sim, na comparação em memória.** A nova impressão TT5 volta a `sem chamar`, `tela` mede `67/5/37` e os dois derivados conferem. | `app/core/management/commands/gerar_diagrama.py:603,923` · `app/docs/MAPA.md:216` |
| 10 · b · Aresta do MMD | **Sim, em memória.** O check deu `0 → 1 → 0` com a aresta injetada na leitura e depois retirada. | `app/core/tests/test_selo_diagrama_do_codigo.py:85,97` · `app/core/management/commands/gerar_diagrama.py:923` |
| 11 · a · C2 | **Sim, para o sucesso inesperado.** Saiu o `expectedFailure` e ficou a asserção `(0, 0, 4)` para a troca 12x36 → 6x1. | `app/ponto/tests/test_feriado_um_juiz_porta.py:1276` |

### Quem escreve e quem lê

- **Dia do turno, pontas e corte.** `parear_turnos` publica `Turno.data_turno` e `cross_meianoite` por `_mk`. O motor guarda esses turnos e indexa `data_turno` pelo **instante** da entrada. O auxiliar novo lê a lista e compara os instantes das duas pontas com `PeriodoCalculo.entrada/saida`. Na troca, o motor escreve o dia do corte por instante, `apurar_por_fatia` publica por `id(p)` e `particionar_ft` dá prioridade a esse valor sobre o dia geométrico. `app/ponto/turnos.py:312,1535` · `app/ponto/motor_calculo_v2.py:961,2603,2635,2979` · `app/ponto/services/fechamento.py:450,483` · `app/ponto/calculador/regras.py:398,449`
- **Dia publicado e rubricas.** O motor publica o mapa por período, `apurar_por_fatia` mescla e o delta faz a partição reescrevê-lo. `dia_da_rubrica` orienta a consulta de feriado e certeza. A lavra motor agrupa a partição pelo mapa. A alimentação do oráculo projeta as rubricas pelo mesmo mapa e as entrega à mesma porta `lavrar`, que grava `DiaPago.data` e os valores por versão. Para as duas lavras, esse é o **dia de pagamento da jornada**. Para a apuração e a tela, `dia_da_jornada` ainda é o **dia atribuído pelo motor**, que pode divergir no mesmo par. `app/ponto/motor_calculo_v2.py:1167,2689` · `app/ponto/services/fechamento.py:476,1408,1471` · `app/ponto/calculador/regras.py:467,472` · `app/ponto/calculador/alimentacao.py:360,376,525` · `app/ponto/services/dia_pago.py:262,377,393`
- **Alimentação de escala.** A porta da célula grava `data` e `escala_geradora`. `celulas_do_periodo` carrega por `(colaborador_id, data)`, `escalas_do_dia` lê a geradora como candidata via `mais` e `vinculo_do_dia` decide quem cobre a data. A borda agrupa as batidas pela **data civil local do instante** e usa os vínculos para consultar a geometria. O ID da geradora é proveniência da célula. `app/ponto/portas/celula.py:293,306,655` · `app/escala/alimentacao.py:73,189,275` · `app/ponto/services/fechamento.py:292,304,397,410`
- **Espelho, PDF e TT5.** `montar_dias` escreve os totais em horas, recortados pelo dia da jornada, e publica `dia['feriado']` pelo calendário da **data civil da linha**. O PDF copia o resumo e lê esse booleano para a estrela. Para uma competência, `folha_manda` pode substituir os totais pelos gravados. O TT5 aponta para o laço da soma em `montar_dias`. O selo e o gerador leem essa impressão do registro, e o juiz declarado do TT5 é `eventos_do_fechamento`. O `agora` do PDF vem da borda e o teste injeta seu próprio instante. `app/ponto/services/espelho.py:76,84,458,649,858` · `app/relatorios/pdf_espelho.py:194,238,322,560,738,785` · `app/relatorios/cartao_pela_celula.py:328,353` · `app/core/juizes.py:752,909` · `app/core/tests/test_contract_juiz_tela.py:34` · `app/core/management/commands/gerar_diagrama.py:603` · `app/ponto/tests/test_ramo2_heranca_vao.py:514`

As verificações executadas foram em memória, com dependências Django substituídas onde necessário. A comparação dos derivados usou os totais de portas publicados no MAPA. Hash Git, execução integral do Django e do Ruff, linhas efetivamente gravadas pelas lavras da c18 e efeito em produção **[nao verificado]**. `app/docs/MAPA.md:236`

## 02/12 19:50 · sessao 9bf7823fa7e2 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

C5 aplicada na cópia sobre `7ca390ea8`. As 18 asserções da suíte passaram com transporte CDP simulado em V8, em lote e com mensagens fragmentadas. `git diff --check` passou. A execução nativa parou em `FileNotFoundError` porque `node` está ausente. Chromium real e pista3 estão **[nao verificado]**. [Suíte](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:59)

| Item | Sítio | RED na c4 | Mutante | rc da asserção c4 / mutante / c5 |
|---|---|---|---|---|
| Documento servido | [Execução do HTML](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:161) | O corpo todo comentado publica `pronto: true` e `1366`. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:95) | Restaurar a extração do `<script>` por regex. Volta a publicar `1366`. | `1 / 1 / 0` |
| Contexto e documento | [Pareamento pelo nó do documento](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:131) | A c4 publica `999` quando o contexto concorrente chega primeiro e nas duas ordens em que o contexto correto precede o frame. [REDs](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:135) | Remover a igualdade dos `backendNodeId` publica `999`. Descartar contextos criados antes do frame termina sem medição. | `1 / 1 / 0` em ambos |
| Recarga | [Confirmação do Fetch](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:162) · [Código de saída](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:74) | Com binding seguido de rejeição, a c4 publica `pronto: true`, `motivo: null` e sai com código `0`. A c5 devolve o motivo da rejeição e sai com código `1`. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:164) | Pular a espera pelo OK restaura `pronto: true`. Remover a atribuição de `exitCode` preserva o motivo, mas restaura a saída `0`. | `1 / 1 / 0` em ambos |

**FILA** — Code para execução nativa e certificação da suíte, dos REDs e dos mutantes. Depois, opus verificador. O commit ficou pendente pelo veto expresso a `git commit` no brief. **[nao verificado]** [nao verificado]

## 02/12 19:50 · sessao bfdc9cf9fc11 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

APROVA

**O BLOQUEIA 1 da c9 está resolvido.** O I23 usa os atos elegíveis para selecionar `PerguntaDisputa` por `pk__in`. Cada pergunta com ao menos um ato elegível entra uma vez no total e uma vez na amostra, se estiver dentro do limite. Isso vale para dois `SILENCIO` adiantados, para ato e carimbo adiantados na mesma linha ou em linhas diferentes e para qualquer mistura com atos compensadores. O carimbo atual só qualifica um `SILENCIO` de maior `pk` da pergunta. Um `SILENCIO` histórico ainda pode qualificar pelo próprio `ato_em`. `auditar_invariantes_chamados.py:564–575,1126–1136`

**Os dois RED mordem pelo motivo certo.** No primeiro, a c9 conta dois `SILENCIO` pelo `ato_em`. No segundo, conta o histórico pelo `ato_em` e o vigente pelo carimbo. Reintroduzir a contagem por linha dá `2` onde ambos os testes exigem `1`. A tradução da consulta para SQL em memória confirmou `2 → 1` nos dois casos e conferiu total e amostra em 28.928 combinações. Execução da suíte Django e ocorrência em produção [nao verificado]. `test_f5_contrato_v2_itens_3_5.py:158–164,192–206`, `auditar_invariantes_chamados.py:1126–1136` [nao verificado]

**Leitores da contagem e da amostra**

- Os dois leitores específicos do I23 na cópia extraem só o total do stdout. Os casos anteriores que esperam `1` já são compatíveis com a unidade pergunta. `test_f5_contrato_v2_itens_3_5.py:158–190`, `test_e4c_f5_4c1_instante_unico.py:305–325`
- O auditor publica total e amostra no stdout e no HTML. O cron encaminha o stdout a `invariantes.log`. A amostra passa de PKs de atos a PKs de perguntas. O `pipeline_placar` consome metadados de execução. Encontrei zero leitores na cópia que dependam de contagem por ato ou de PKs de atos na amostra do I23. Leitores externos [nao verificado]. `auditar_invariantes_chamados.py:564–571,1135–1136,1868–1891`, `crons.py:542–543,747,1918–1922`, `pipeline_placar.py:61–82`

## 02/12 19:49 · sessao 6b37fbe9677e · INVENTARIO-PELA-REGRA · construtor · origem=Code

A C4 ficou na cópia sobre `39cac5b51f20d6bd161a3d71f47133f8b3f4c182`, com **61 métodos e 10 skips LEI**. O controle e o ensaio de H12 deram `rc 0`. Os 21 mutantes locais deram `rc 1` por asserção. O RED de DSR do CMP-14 também deu `rc 1` na base: o trecho isolado contou uma semana onde o gabarito exige zero. [Censo e ensaios locais](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:82)

O commit ficou pendente porque o bloco **REGRAS** do pedido veda `git commit` e o perfil deixa `.git` somente para leitura. A suíte Django e o hash da árvore rodada pelo Code ficam **[nao verificado]**. SHA-256 do diff local: `b389e36e394a147967a41e0fd6b65cb238a3e94d90f778ba82b5817b7c7988dd`. [Rota do recorte e medição da árvore](/home/ronald/wt-codex-inventario-pela-regra-192419/bin/suite.sh:319) [nao verificado]

| ID | Regra | Arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|---|
| ESC-08 | L-086/L-095, CLASSE3-FOLGA-100 | [Escala:326](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:326) | 240 min só em folga trabalhada | Transferir os 240 para trabalhadas comuns ou feriado, ou duplicá-los em HE100 | 1 local |
| ESC-09 | CLT art. 66 | [Escala:349](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:349) | Os dois turnos deixam 600 min de descanso e déficit de 60 | Alongar o descanso apurado para 660 min | [nao verificado] |
| AUS-05 | L-039/L-088 | [Ausência:101](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:101) | Pergunta aberta, 480 min previstos, furo presente e desconto zero | Apagar `furo_apurado` ou lançar o previsto como falta | 1 local na lavra |
| AUS-09 | L-088 e efeito `suprime` do INSS | [Ausência:196](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:196) | Cinco dias suprimidos, zero falta, pontualidade descontada e cobrança, com retorno batido | Remover a supressão dos dias cobertos | 1 local na supressão |
| AUS-12 | CLT arts. 130/134, L-026/L-088/L-090 | [Ausência:257](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:257) | Mesmo gozo em 12 e 18 dias, sem falta nem cobrança | Excluir o dia 20 do recorte ou classificar férias como falta para a 8792 | 1 local no recorte e na 8792 |
| CMP-02 | Lei 605/49 art. 9º, Súmula 146, L-026/L-095 | [Competência:175](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:175) | 480 min trabalhados e um lançamento de `800` na rubrica do feriado em dezembro | Omitir a rubrica, dobrar para `1600`, trocar a competência ou a rubrica | 1 local no movimento |
| CMP-03 | Lei 605/49 arts. 6º/9º, Súmula 146, L-026 | [Competência:198](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:198) | Compensação mantém 480 min e o DSR, com zero lançamento de dobra | Ignorar a compensação e emitir a dobra | [nao verificado] |
| CMP-04 | Lei 605/49 arts. 1º/6º–9º, L-023/L-026 | [Competência:228](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:228) | Uma semana de DSR, zero perda e zero reflexo | Somar dois repousos pela coincidência de domingo e feriado | 1 local na contagem |
| CMP-09-PONTO | Lei 605/49 arts. 6º–7º, L-026/L-088 | [Competência:298](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:298) | 04/12 fora do vínculo, 240 min na admissão e repouso de 06/12 sem desconto ou cobrança | Incluir a véspera no vínculo ou tratar o repouso como dia previsto | [nao verificado] |
| CMP-10-PONTO | Lei 605/49 arts. 6º–8º, L-026/L-088 | [Competência:331](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:331) | 20/11 na competência 11, admissão e repouso na 12, com zero desconto e cobrança no repouso | Antecipar o corte para o dia 20 ou cobrar 22/11 | 1 local no corte |
| CMP-11-PONTO | Lei 605/49 arts. 6º–7º, L-026/L-088 | [Competência:368](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:368) | 240 min por dia de 20 a 22/01, com 23 e 24 sem desconto ou cobrança | Deslocar 20/01 para fevereiro ou tratar um repouso como dia previsto | [nao verificado] nominalmente |
| CMP-12 | CLT art. 477, H12, L-026/L-095, DESLIGADO-NAO-TRAVA | [Competência:399](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:399) | 720 min no espelho, pendência informativa ao DP e janeiro pela rescisão | Trocar `<=` por `<` no fim da janela ou manter a retenção do desligado | 1 local no limite de H12 |
| CMP-13 | CLT art. 477, H12, L-026/L-095 | [Competência:432](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:432) | 240 min em cada competência, dezembro mensal e janeiro pela rescisão | Reter dezembro por qualquer demissão ou liberar janeiro pelo TXT mensal | 1 local em H12 |
| CMP-14 | H12, L-026/L-095 | [Competência:457](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:457) | 1.920 min até 10/12, zero DSR posterior e dezembro pela rescisão | Contar a semana de 11 a 13/12 ou liberar o acerto no mensal | 1 no RED isolado de DSR e no mutante de H12 |
| CMP-15-PONTO | CLT arts. 130/142/145, CF art. 7º XVII, L-026/L-088 | [Competência:501](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:501) | Gozo de 6 e 24 dias, sem 8792 ou cobrança, com retorno de 480 min | Perder o dia 20, incluir gozo na 8792 ou suprimir o retorno | 1 local no recorte e na 8792 |

### Skips LEI

- **CMP-06, CMP-07 e CMP-08** aguardam cláusula de dobra dos vigilantes, base e corte das horas civis no Natal e no Ano-Novo. [Competência:263](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:263)
- **CMP-09, CMP-10 e CMP-11** aguardam fórmula, divisor e arredondamento do primeiro DSR do horista. [Competência:289](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:289)
- **CMP-15** aguarda competência e unidade das rubricas de férias e terço. [Competência:491](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:491)
- **ESC-09-HE50** aguarda decisão sobre o lançamento dos 60 min em HE50 no dia seguinte e no fechamento. [Escala:379](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:379)
- **AUS-11** aguarda enunciado e aval sobre o efeito cadastrado da licença particular. [Ausência:250](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:250)
- **FOL-15** aguarda a especificação homologada do Domínio para código, unidade, arredondamento, sinal e emissão de zero. [Folha:423](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_folha.py:423)

### FILA

- **Code e opus** ficam com o recorte nominal, a confirmação dos REDs e dos mutantes no Django e o veredito por subteste de DSR do CMP-14. A evidência local acima cobre componentes isolados. [Instrumento:262](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:262)
- **BAT-01–15, CCT-01–12 e INT-01–05** estão registrados por ID no censo, com enunciado, gabarito, método, rodada e hash **[nao verificado]**. **ESC-14** ficou fora da C4 pelo brief. Os verdes nominais da C3 em **AUS-07, FOL-03, FOL-13, CMP-01 e CMP-05** seguem **[nao verificado]**. [Censo:28](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:28)

Comando exato do recorte, a partir da raiz da cópia. [suite.sh:25](/home/ronald/wt-codex-inventario-pela-regra-192419/bin/suite.sh:25) [nao verificado]

```bash
bin/suite.sh --dir /home/ronald/wt-codex-inventario-pela-regra-192419 --only "folha ponto"
```

## 02/12 19:45 · sessao 16bcaa1911a5 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## 1. Por que os dias ficaram em `?`

Os 657 `?` atribuídos a `tarefa_do_dia.py:863` vieram do último `return` da **sonda v1**. A função nessa linha publica a porta da tarefa. Ela devolve `None` para ausência conhecida de porta e publica um envelope quando há rota ou `nao_sei`. Portanto, um envelope com `rota=None` e `nao_sei=True` impede o C da v1. A sonda imprime a mesma referência para todos os dias que chegam ao último `return`, sem registrar qual condição falhou. `sonda_folha11.py:60`, `sonda_folha11.py:67`, `app/chamados/services/tarefa_do_dia.py:863`, `app/chamados/services/tarefa_do_dia.py:873`.

| Ordem | O que a v1 exigia |
|---|---|
| **D** | `espelho_indefinida`, um único código distinto de cadastro, destino administrativo publicado e `colab/porta_app`. O `?` informa que essa conjunção falhou, mas o anexo não mostra qual perna. `sonda_folha11.py:33`, `app/folha/portas_retencao.py:37`. |
| **B** | `espelho_furo` ou `espelho_cobrado`, só `FURO_PARCIAL`, exatamente um marco apagado e vencido, `nao_sei=False` e, nesse marco, pergunta com `validada_sem_efeito` ou `efeito_sem_lampada`. Dois marcos ou um desconhecimento em outra instância barravam a v1 antes de ela ler a razão do marco. `_pela_decisao` distingue lavra ausente, validação sem efeito e efeito sem luz. `sonda_folha11.py:42`, `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:313`. |
| **A** | A v1 não tem ramo para A. O predicado de A desta métrica está [nao verificado]. O grupo A de `fora_da_folha` é calculado sobre os fios da **pessoa**. `sonda_folha11.py:33`, `sonda_folha11.py:67`, `app/folha/fora_da_folha.py:103`. |
| **E** | A mesma guarda de furo parcial do B, seguida de resposta do colaborador com `porta_app` ou documento pendente. Também aceita cadastro com destino administrativo e `porta is None`. A porta real do app exige que **a pergunta daquela instância** esteja entre as pendentes no app e tenha ação `responder`. `sonda_folha11.py:46`, `sonda_folha11.py:58`, `app/chamados/services/tarefa_do_dia.py:665`, `app/chamados/services/tarefa_do_dia.py:802`. |
| **C** | `porta is None` e nenhum destino causal. SC-A e o veto do Resolver só escolhem a obra depois dessa guarda. Uma tela causal sem porta da tarefa já basta para a v1 não chegar a C. `sonda_folha11.py:60`, `app/folha/portas_retencao.py:128`, `app/colaboradores/services/calendario.py:511`, `app/ponto/services/lastro.py:153`. |

A distribuição dos 657 por predicado está **[nao verificado]**. O outro `?` vem de `ferias_com_batida`, que retém pela data civil da batida. O export publica também os turnos encontrados para a linha de férias, sem parear nessa saída cada data civil ao seu turno. `app/folha/export.py:517`, `app/folha/export.py:525`, `app/folha/export.py:990`.

## 3. O que os 243 D provam

**Os 243 foram contados pela regra da v1. A contagem como “cadastro cobrado do colab” é indevida.** A v1 prova a coexistência, no dia, de retenção de cadastro com destino administrativo e de uma pendência publicada no app. A tela causal vem do protesto de cadastro. A porta do app vem de uma pergunta pendente com ação de responder. A v1 não liga a pergunta ao cadastro que reteve o dia. Quantos dos 243 satisfazem essa ligação está **[nao verificado]**. `tabela.txt:2`, `tabela.txt:3`, `sonda_folha11.py:37`, `app/folha/portas_retencao.py:37`, `app/chamados/services/tarefa_do_dia.py:802`.

O sítio que **roteia ao colaborador** é `tarefa_do_dia.py:802–815`, com a publicação de `porta_app` em `:829–830`. A ação `responder` vem de `_pela_decisao`, por exemplo quando falta resposta, a resposta veio sem texto ou houve recusa/reabertura. Antes disso, C6 pode manter uma pergunta viva pelo veredito acusador da célula, sem discriminar o protesto nesse degrau. O escritor que originou a cobrança de cada um dos 243 está **[nao verificado]**. Há um caminho explícito de emissão para `PREVISTO_COM_DIA_INDEFINIDO` no limbo de hoje, sujeito à guarda do emissor, que pode agrupar sem pergunta ou cobrar com ressalva. `app/chamados/services/tarefa_do_dia.py:163`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/tarefa_do_dia.py:829`, `app/chamados/juizes.py:1554`, `app/ponto/services/cartorio.py:1799`, `app/ponto/management/commands/detectar_ausencias.py:746`.

**`RESIDUO=243` foi atribuído diretamente pela v1.** Nos escopos registrados, OS6 trata o consumidor do retrato, TURNO-ABERTO-CLASSE trata saída que supera turno aberto, E4B-SCA-25 trata cobrança viva com marco aceso, RESOLVER trata a oferta e o ato do admin com pergunta aberta, RAMO2-HERANCA-VAO trata o cálculo da jornada, e E4C-F5-82-FALTA trata porta e cartão do fio, entre outros itens da F5. Nenhum desses escopos cobre o roteamento de cadastro ao app demonstrado abaixo. Sobreposição por dia entre os 243 e alguma dessas obras está **[nao verificado]**. `sonda_folha11.py:39`, `app/docs/BACKLOG.md:2095`, `app/docs/BACKLOG.md:2096`, `app/docs/BACKLOG.md:2435`, `app/docs/BACKLOG.md:2077`, `app/docs/BACKLOG.md:2241`, `app/docs/BACKLOG.md:2122`.

## 2. Sonda v2

A v2 imprime os `?` e os D da v1, registra a transição de cada balde e usa duas provas positivas para D. Em ambas, a pergunta que pede resposta precisa estar ligada à célula retida e a um chamado vivo do mesmo dia forte. A prova adicional é **parcial sem período que o juiz manda só à lista do admin**, ou **falta de vínculo que o veto real devolve como `VETO_DEGENERADA`**. O D mede a cobrança publicada diante da regra atual. A origem histórica da emissão permanece [nao verificado]. Para B, uma instância com efeito provado basta no recorte `FURO_PARCIAL`. Para E nesse recorte, todas as instâncias apagadas e vencidas precisam ter uma pendência demonstrada. C conserva a regra operacional da v1. `app/ponto/services/cartorio.py:416`, `app/chamados/models.py:1192`, `app/ponto/services/furos_vetados.py:27`, `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:349`, `app/chamados/services/tarefa_do_dia.py:802`, `sonda_folha11.py:60`.

Mantive empresas, janela e `AGORA` da v1. Fixei também o `hoje` que o export consultaria por conta própria. A carga continua lendo o estado atual da célula, do cadastro e dos chamados. Validei a sintaxe e dez casos sintéticos do classificador em memória. A execução com ORM de produção está **[nao verificado]**. O Python usa o mesmo envelope de leitura. O wrapper do repositório mantém seus próprios arquivos operacionais. `sonda_folha11.py:13`, `app/folha/fora_da_folha.py:146`, `app/folha/export.py:1374`, `app/chamados/services/tarefa_do_dia.py:554`, `app/chamados/management/commands/diff_e3_sombra.py:30`, `bin/sonda_leitura.sh:125`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:248`.

```python
import sys

BYTECODE_ANTES = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime
from unittest.mock import patch

EMPRESAS = (2, 3, 4)
JANELA = (date(2026, 10, 21), date(2026, 11, 20))
AGORA = datetime.fromisoformat("2026-12-02T19:30:00-03:00")
T = "app/chamados/services/tarefa_do_dia.py"
P = "app/folha/portas_retencao.py"
X = "app/folha/export.py:990"
R = "app/colaboradores/services/calendario.py:511"
S = "app/ponto/services/lastro.py:153"
V = "app/chamados/models.py:1192"
L = "app/ponto/services/cartorio.py:416"
NV = "[nao verificado]"

CADASTRO = {
    "PREVISTO_COM_DIA_INDEFINIDO",
    "FASE_NAO_DECLARADA_COM_PREVISTO",
    "PARCIAL_SEM_PERIODO",
}
B = {"validada_sem_efeito": f"{T}:185", "efeito_sem_lampada": f"{T}:187"}
DOC = {
    "ausencia_aguarda_documento": f"{T}:327",
    "absorcao_aguarda_documento": f"{T}:197",
}
OBRAS = (
    "OS6", "TURNO-ABERTO-CLASSE", "E4B-SCA-25", "RESOLVER",
    "RAMO2-HERANCA-VAO", "E4C-F5-82-FALTA", "RESIDUO", "?",
)


def tem_acao(marco, acao, dono):
    return any(a["acao"] == acao and a["de"] == dono for a in marco["acoes"])


def balde_v1(cadastro, parcial, faltam, tarefa, porta, telas):
    rota = tarefa["rota"]
    if cadastro and telas and tarefa["fio"] == "colab" and rota == "porta_app":
        return "D"
    if parcial and len(faltam) == 1 and not tarefa["nao_sei"]:
        m = faltam[0]
        if m["pergunta_id"] is not None and m["razao"] in B:
            return "B"
        if (rota == "porta_app" and tem_acao(m, "responder", "colaborador")) or m["razao"] in DOC:
            return "E"
    if cadastro and telas and porta is None:
        return "E"
    return "C" if porta is None and not telas else "?"


def balde_v2(cadastro, parcial, faltam, tarefa, porta, telas, pendentes, d_provas, sca, veto):
    if d_provas:
        return "D", d_provas[0], "RESIDUO", []
    if cadastro and tarefa["rota"] == "porta_app":
        return "?", f"{T}:802", "?", ["cadastro_e_app_sem_prova_de_cobranca_do_cadastro"]
    if parcial:
        efeitos = [
            B[m["razao"]] for m in faltam
            if m["pergunta_id"] is not None and m["razao"] in B
        ]
        if efeitos:
            return "B", efeitos[0], "?", []
    # A tem precedencia aqui. Seu predicado nao consta do anexo [nao verificado].
    if not tarefa["nao_sei"]:
        if cadastro and telas and porta is None:
            return "E", f"{P}:37", "-", []
        if parcial and faltam:
            causas = []
            for m in faltam:
                if m["razao"] in DOC and tem_acao(m, "entregar_documento", "colaborador"):
                    causas.append(DOC[m["razao"]])
                elif (tarefa["rota"] == "porta_app" and m["pergunta_id"] in pendentes
                      and tem_acao(m, "responder", "colaborador")):
                    causas.append(f"{T}:802")
            if len(causas) == len(faltam):
                return "E", causas[0], "-", []
        if porta is None and not telas:
            if sca != veto:
                return ("C", S, "E4B-SCA-25", []) if sca else ("C", R, "RESOLVER", [])
            return "C", f"{T}:873", "?", []

    faltou = ["A_sem_predicado_no_anexo"]
    if tarefa["nao_sei"]:
        faltou.append("tarefa_publica_nao_sei")
    if not parcial:
        faltou.append("sem_recorte_FURO_PARCIAL_na_mesma_celula_para_B_ou_E")
    elif not faltam:
        faltou.append("sem_marco_apagado_e_vencido")
    else:
        faltou.append("sem_efeito_B_ou_pendencia_E_provada_para_os_marcos")
    if porta is not None or telas:
        faltou.append("C_exige_ausencia_conhecida_de_porta_e_destino")
    return "?", f"{T}:863", "?", faltou


def lista_acoes(acoes):
    if acoes is None:
        return None
    return [(a["acao"], a["de"], a["porta"]) for a in acoes]


def ler():
    from django.contrib.auth import get_user_model
    from django.core.management.base import CommandError
    from django.db import connections
    from django.utils import timezone

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.juizes import dia_do_fato, pergunta_viva, tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import ChamadoColaborador
    from chamados.services.carga_pergunta_viva import carga_da_vida
    from chamados.services.fio import chamado_que_lista
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.tarefa_do_dia import _pela_decisao, carga_da_tarefa, porta_da_tarefa
    from colaboradores.models import Empresa
    from colaboradores.services import calendario
    from folha import export
    from folha.fora_da_folha import dias_que_seguram
    from folha.portas_retencao import _acao_publicada, _destinos_publicados, telas_da_retencao
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.services.cartorio import parcial_so_lista
    from ponto.services.furos_vetados import vinculo_do_emissor
    from ponto.services.lastro import marcos_acesos

    hoje_fixo = timezone.localdate(AGORA)
    recusadas, vetados, ofertas = [], set(), {}
    contexto_real = calendario.contexto_calendario
    dias_reais = export._dias_sem_decisao

    def contexto_sem_motor(colab, parametros, *, agora):
        ctx = contexto_real(colab, parametros, agora=agora,
                            datas_em_aberto=calendario.NAO_PERGUNTADO)
        inicio, _ = janela_atual(hoje_fixo, colab.empresa)
        for d in ctx["dias"]:
            data, oferta = d["data"], d["resolver_dia_oferecido"]
            chave = colab.pk, data
            ofertas[chave] = oferta
            if (oferta is False and not d["pode_ultimo_recurso"]
                    and calendario._pode_ultimo_recurso(data, inicio)
                    and calendario.resolver_dia_oferecido(
                        dict(d, pode_ultimo_recurso=True), hoje_fixo)):
                vetados.add(chave)
        return ctx

    def dias_no_instante(colab, ini, fim, hoje):
        return dias_reais(colab, ini, fim, hoje or hoje_fixo)

    def select(execute, sql, params, many, context):
        try:
            if re.search(r"\b(FOR\s+(KEY\s+)?SHARE|PG_(TRY_)?ADVISORY_\w*)\b", sql, re.I):
                raise CommandError("SQL bloqueado")
            return somente_leitura(execute, sql, params, many, context)
        except CommandError:
            recusadas.append(True)
            raise

    linhas, detalhes = {}, []
    with ExitStack() as stack:
        for alias in connections:
            stack.enter_context(connections[alias].execute_wrapper(select))
        sistema = (get_user_model().objects.filter(username="sistema")
                   .values_list("pk", flat=True).first())
        if sistema is None:
            raise RuntimeError("sistema ausente")
        stack.enter_context(tranca_em_lote(sistema_pk=sistema))
        stack.enter_context(patch.object(calendario, "contexto_calendario", contexto_sem_motor))
        stack.enter_context(patch.object(export, "_dias_sem_decisao", dias_no_instante))

        empresas = Empresa.objects.in_bulk(EMPRESAS)
        for emp in EMPRESAS:
            empresa = empresas[emp]
            ini, fim = janela_fechamento(11, 2026, empresa)
            if (ini, fim) != JANELA:
                raise ValueError("janela divergente")
            universo = dias_que_seguram(empresa, 11, 2026, hoje=hoje_fixo)
            dias = {
                (cid, d["data"]): d for cid, (_, retidos) in universo["dias"].items()
                for d in retidos
            }
            for item in universo["itens"]:
                cid = item["colaborador_id"]
                for data in item.get("dias_ferias_com_batida", ()):
                    linhas[emp, cid, data] = ("?", "?", X, "?")
                    detalhes.append(dict(
                        emp=emp, colab=f"col{cid}", data=data, v1="?", balde="?",
                        causa=X, obra="?", motivo="ferias_com_batida",
                        protestos=NV, decisao=NV, porta_publicada=NV,
                        pergunta_viva=NV, chamado_vivo=NV,
                        telas=[t.tela for t in telas_da_retencao("ferias_com_batida")],
                        turnos_da_linha=item.get("dias_do_turno_ferias_com_batida", ()),
                        falta=["retencao_civil_fora_do_juiz_do_espelho"],
                    ))

            ids = sorted({cid for cid, _ in dias})
            if not ids:
                continue
            colabs = universo["colabs"]
            carga = carga_da_tarefa([colabs[cid] for cid in ids], ini, fim, AGORA)
            base = ChamadoColaborador.objects.filter(
                colaborador_id__in=ids,
            ).select_related("celula", "colaborador")
            na_fila = set(qs_na_fila(_base=base, agora=AGORA).values_list("pk", flat=True))
            vivos = {ch.pk: ch for ch in qs_vivos(_base=base)}
            dia_forte = {pk: dia_do_fato(ch, fortes=True) for pk, ch in vivos.items()}
            por_dia = defaultdict(set)
            for pk, dia in dia_forte.items():
                por_dia[vivos[pk].colaborador_id, dia].add(pk)

            para_detalhar = []
            for (cid, data), d in sorted(dias.items()):
                colab = colabs[cid]
                tarefa = carga.tarefa(colab, data)
                porta = porta_da_tarefa(tarefa)
                telas = _destinos_publicados(colab, d, carga, _acao_publicada(porta))
                cel = carga.celula(cid, data)
                mesma = cel is not None and cel.pk == d["celula_id"]
                marco_mesma_celula = mesma and tarefa["celula_id"] == cel.pk
                protestos = set(d["protestos"])
                cadastro = (d["motivo"] == "espelho_indefinida"
                            and len(protestos) == 1 and protestos <= CADASTRO)
                parcial = (d["motivo"] in ("espelho_furo", "espelho_cobrado")
                           and protestos == {"FURO_PARCIAL"})
                faltam = [
                    m for m in tarefa["instancias"]
                    if m["lampada"] is False and m["vencido"] is True
                ]
                cobrancas = [
                    vivos[pk] for pk in sorted(por_dia[cid, data] & na_fila)
                    if vivos[pk].modulo_origem in FURO_MODULES
                ]
                lastro = (
                    {ch.pk: marcos_acesos(ch, cel) for ch in cobrancas}
                    if mesma and d["motivo"] == "espelho_cobranca_indevida" else {}
                )
                sca = (protestos == {"COBRANCA_SEM_FURO"} and len(lastro) == 1
                       and next(iter(lastro.values())) is True)
                veto = (cid, data) in vetados
                antigo = balde_v1(cadastro, parcial, faltam, tarefa, porta, telas)
                pendentes = carga._pendentes_app
                ps = {p.pk: p for p in carga._perg.get((cid, data), ())}
                d_provas, d_leituras = [], []

                if (cadastro and marco_mesma_celula and set(cel.protestos or ()) == protestos
                        and tarefa["rota"] == "porta_app"):
                    for m in faltam:
                        p = ps.get(m["pergunta_id"])
                        if (p is None or p.pk not in pendentes or p.celula_id != cel.pk
                                or not tem_acao(m, "responder", "colaborador")):
                            continue
                        ancora = chamado_que_lista(p)
                        ch = vivos.get(ancora)
                        if (ch is None or ch.colaborador_id != cid or dia_forte[ancora] != data
                                or ch.modulo_origem not in FURO_MODULES):
                            continue
                        veto_emissor = ChamadoColaborador._veto_da_regua(ch)
                        lista_admin = (
                            protestos == {"PARCIAL_SEM_PERIODO"}
                            and (cel.ata or {}).get("periodo_parcial") == "sem_periodo"
                            and parcial_so_lista(cid, data, cel.ata, cel.julgada_em, AGORA)
                        )
                        d_leituras.append(dict(pergunta=p.pk, chamado=ancora,
                                               veto_emissor=veto_emissor, so_lista_admin=lista_admin))
                        if lista_admin:
                            d_provas.append(L)
                        elif (protestos == {"PREVISTO_COM_DIA_INDEFINIDO"}
                              and veto_emissor == (data, "VETO_DEGENERADA")
                              and vinculo_do_emissor(colab, data) is None):
                            d_provas.append(V)

                resultado = balde_v2(cadastro, parcial and marco_mesma_celula,
                                      faltam, tarefa, porta, telas, pendentes,
                                      d_provas, sca, veto)
                chave = emp, cid, data
                if chave in linhas:
                    raise ValueError("duplicidade de fonte")
                linhas[chave] = (antigo, *resultado[:3])
                if antigo in ("?", "D") or resultado[0]

[truncado em 20000 de 25054 caracteres]

_9653 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
