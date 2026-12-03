# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 17:58** · publicado em **03/12/2026 17:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 17:58 · sessao 2a971f733afa · RAZAO-DA-SOBRA · leitura · origem=Code

As referências `saída anexada:N` contam a partir de `sonda_leitura` como linha 1, incluindo a linha em branco. No resumo, as contagens de `FechamentoMensal` somam as sete empresas, e `FECHADA` e `GUARDA_COMPETENCIA` refletem os valores das sete linhas por empresa.

| Competência | Empresa | EXPORTADA | FECHADA | Linha na GUARDA_COMPETENCIA | Total | Aberto | Aprovado | Exportado | Outros | Fonte |
|---|---|:---:|:---:|:---:|---:|---:|---:|---:|---:|---|
| 11/2026 | 1 | N | N | N | 3 | 3 | 0 | 0 | 0 | `saída anexada:3` |
| 11/2026 | 2 | N | N | N | 479 | 479 | 0 | 0 | 0 | `saída anexada:4` |
| 11/2026 | 3 | N | N | N | 116 | 116 | 0 | 0 | 0 | `saída anexada:5` |
| 11/2026 | 4 | N | N | N | 23 | 23 | 0 | 0 | 0 | `saída anexada:6` |
| 11/2026 | 20 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:7` |
| 11/2026 | 21 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:8` |
| 11/2026 | 29 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:9` |
| **11/2026** | **Resumo** | **N (0/7)** | **N** | **N** | **621** | **621** | **0** | **0** | **0** | `saída anexada:3–10` |
| 12/2026 | 1 | N | N | N | 1 | 1 | 0 | 0 | 0 | `saída anexada:11` |
| 12/2026 | 2 | N | N | N | 397 | 397 | 0 | 0 | 0 | `saída anexada:12` |
| 12/2026 | 3 | N | N | N | 93 | 93 | 0 | 0 | 0 | `saída anexada:13` |
| 12/2026 | 4 | N | N | N | 17 | 17 | 0 | 0 | 0 | `saída anexada:14` |
| 12/2026 | 20 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:15` |
| 12/2026 | 21 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:16` |
| 12/2026 | 29 | N | N | N | 0 | 0 | 0 | 0 | 0 | `saída anexada:17` |
| **12/2026** | **Resumo** | **N (0/7)** | **N** | **N** | **508** | **508** | **0** | **0** | **0** | `saída anexada:11–18` |

VEREDITO: comp11 exportada=N guardada=N; comp12 exportada=N guardada=N

## 03/12 17:53 · sessao d8caafc323eb · RAZAO-DA-SOBRA · leitura · origem=Code

## r.md

| Competência | EXPORTADA em produção |
|---|---|
| 11/2026 | [nao verificado] |
| 12/2026 | [nao verificado] |

O anexo fornecido é o código de uma sonda parametrizada para 10/2026. A execução em produção da sonda abaixo está [nao verificado].

- **EXPORTADA S/N.** Por empresa e competência, `S` se `competencia_entregue(..., registro=True)` devolver um registro e `N` se devolver `None`. O juiz considera o registro mais recente por `(gerado_em, pk)`. Se ele estiver invalidado, o juiz devolve `None`. O resumo mensal dá `S` quando pelo menos uma empresa deu `S`. [app/folha/export.py:661](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/folha/export.py:661) · [app/folha/models.py:203](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/folha/models.py:203) · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:94`
- **FECHADA S/N.** A sonda chama `competencia_trancada`, que verifica se há `PeriodoFechado` sem reabertura. As contagens de `FechamentoMensal` usam a empresa do cadastro do colaborador e os estados gravados `aberto`, `aprovado` e `exportado`. `outros` conta registros fora dessas opções. [app/ponto/services/fechamento.py:1600](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/services/fechamento.py:1600) · [app/ponto/services/fechamento.py:1663](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/services/fechamento.py:1663) · [app/ponto/models.py:401](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/models.py:401) · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:46`
- **Guarda.** Na cópia, 11/2026 e 12/2026 não têm linha em `GUARDA_COMPETENCIA`. A sonda consulta o dicionário importado no ambiente de execução. [app/ponto/services/fechamento.py:37](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/app/ponto/services/fechamento.py:37) · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:61`

**Formato esperado**

- `COMPETENCIA <JSON>` por empresa cadastrada, inclusive inativa, em cada mês. Inclui os três indicadores `S/N`, o ID retornado pelo juiz ou `null`, as contagens de exportações e de fechamentos e as listas de metadados. Cada item das listas contém somente `id`, `gerado_em` em ISO 8601 e `hash_sha256`. A lista `vigentes` inclui o registro aceito pelo juiz quando `substituida_por_id` é nulo. `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:22` · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:30` · `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:80`
- `RESUMO <JSON>` por mês, com `exportada`, a contagem de empresas consultadas, a contagem de empresas exportadas e os pares de IDs de empresa e exportação. Se novembro der `S`, sai também `PAREI: ! RAZAO-DA-SOBRA <JSON>` com a contagem e os IDs de novembro. A saída bem-sucedida termina em `FIM-DA-SONDA`. `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:86`
- A sonda valida banco, schema e papel dentro da transação `REPEATABLE READ, READ ONLY`. Um erro aborta a sonda e o wrapper devolve `rc=4` se o envelope falhar. O wrapper exige que o caminho passado a `--sonda` já aponte para um arquivo. `logs/RAZAO-DA-SOBRA/exp_c2/sonda.py:70` · [bin/sonda_leitura.sh:235](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/bin/sonda_leitura.sh:235) · [bin/codex_pergunta.sh:793](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/bin/codex_pergunta.sh:793) · [bin/codex_pergunta.sh:147](/home/ronald/codex_ws/743de014ff3ee821f18c097990ced1fc85b9c663/bin/codex_pergunta.sh:147)

ARQUIVO: logs/RAZAO-DA-SOBRA/exp_c2/sonda.py

```python
import json

from django.db import connection, transaction
from django.db.models import Count, Q

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.models import FechamentoMensal
from ponto.services.fechamento import GUARDA_COMPETENCIA, competencia_trancada


ANO = 2026
MESES = (11, 12)
ESTADOS_MENSAL = tuple(valor for valor, _ in FechamentoMensal.STATUS_CHOICES)


def emitir(tag, dados):
    print(tag, json.dumps(dados, separators=(",", ":")), flush=True)


def metadados(exportacao):
    return {
        "id": exportacao.pk,
        "gerado_em": exportacao.gerado_em.isoformat(),
        "hash_sha256": exportacao.hash_sha256,
    }


def competencia(empresa_id, mes):
    exportacoes = list(
        ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=mes, ano=ANO)
        .only("id", "empresa_id", "mes", "ano", "gerado_em", "hash_sha256",
              "invalidada_em", "substituida_por_id")
        .order_by("-gerado_em", "-pk")
    )
    # app/folha/export.py:661-699; app/folha/models.py:192-226
    registro = competencia_entregue(
        empresa_id, mes, ANO, registro=True, exportacoes=anotar_vigencia(exportacoes),
    )
    vigentes = []
    if registro is not None and registro.substituida_por_id is None:
        vigentes.append(metadados(registro))

    # app/ponto/services/fechamento.py:1600-1607; app/ponto/models.py:401-413
    fechada = competencia_trancada(empresa_id, mes, ANO)
    mensal = FechamentoMensal.objects.filter(
        colaborador__empresa_id=empresa_id, mes=mes, ano=ANO,
    )
    contagens = mensal.aggregate(
        total=Count("pk"),
        **{estado: Count("pk", filter=Q(status=estado)) for estado in ESTADOS_MENSAL},
    )
    contagens["outros"] = contagens["total"] - sum(contagens[e] for e in ESTADOS_MENSAL)
    return {
        "empresa_id": empresa_id,
        "competencia": f"{mes:02d}/{ANO}",
        "exportada": "S" if registro is not None else "N",
        "exportacao_do_juiz_id": registro.pk if registro is not None else None,
        "fechada": "S" if fechada else "N",
        "linha_na_guarda": "S" if (mes, ANO) in GUARDA_COMPETENCIA else "N",
        "exportacoes_total": len(exportacoes),
        "exportacoes": [metadados(e) for e in exportacoes],
        "vigentes_total": len(vigentes),
        "vigentes": vigentes,
        "fechamentos": contagens,
    }


def sondar():
    if connection.vendor != "postgresql" or not connection.get_autocommit():
        raise RuntimeError("A sonda requer PostgreSQL e uma transacao propria.")

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema(), current_user")
            if cursor.fetchone() != ("saas_hasner", "juliani", "leitor"):
                raise RuntimeError("Banco, schema ou papel fora do envelope de producao.")
        empresa_ids = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        por_mes = {
            mes: [competencia(empresa_id, mes) for empresa_id in empresa_ids]
            for mes in MESES
        }

    exportadas_novembro = []
    for mes, linhas in por_mes.items():
        for linha in linhas:
            emitir("COMPETENCIA", linha)
        exportadas = [
            {"empresa_id": linha["empresa_id"], "exportacao_id": linha["exportacao_do_juiz_id"]}
            for linha in linhas if linha["exportada"] == "S"
        ]
        emitir("RESUMO", {
            "competencia": f"{mes:02d}/{ANO}",
            "exportada": "S" if exportadas else "N",
            "empresas_total": len(linhas),
            "empresas_exportadas": len(exportadas),
            "exportacoes": exportadas,
        })
        if mes == 11:
            exportadas_novembro = exportadas

    if exportadas_novembro:
        emitir("PAREI: ! RAZAO-DA-SOBRA", {
            "competencia": f"11/{ANO}",
            "empresas_exportadas": len(exportadas_novembro),
            "exportacoes": exportadas_novembro,
        })
    print("FIM-DA-SONDA", flush=True)


sondar()
```

## 03/12 17:52 · sessao 69e0d5232cc0 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 17:51 · sessao 2a178458f1fe · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — A D1 decide a correção pelas perguntas da disputa eleita para o chamado. A checagem em memória passou com a cura. A suíte Django e o RED-CERTO de integração seguem [nao verificado]. [app/chamados/models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) · [app/manage.py:11](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/manage.py:11) [nao verificado]

| Sítio | Antes → depois | Prova |
|---|---|---|
| Disponibilidade na D1 | Perguntas do cartão inteiro → só as perguntas com `p.disputa_id == self.pk`. | [models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) |
| Guarda e reabertura | Uma resposta de outra disputa podia autorizar `_corrig(self)` → a guarda consulta a eleita antes e sob a trava, exige que ela seja `self` e só então reabre. | [models.py:2493](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2493) · [models.py:2547](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2547) · [models.py:2569](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2569) |
| Destino misto, eleita sem container | O teste esperava botão `True` e simulava a reabertura → exige `False` na Web e na API, recusa real da D1, validação e resposta de B intactas e zero reaberturas gastas. | [test_chamados_v2_destino.py:103](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:103) | [nao verificado]
| Destino misto, eleita com resposta | A pendência de outra disputa bloqueava a correção → o teste exige botão `True`, POST real, uma reabertura só na eleita e preservação da validada da outra disputa. Os testes c20 usam pendência da própria eleita. | [test_e4c_f5_82c3c_cartao_misto.py:409](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409) · [test_e4c_f5_82c3c_cartao_misto.py:447](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:447) | [nao verificado]

**Censo feito antes da edição.** `permite_correcao_no_cartao` é lida pela guarda da D1 e pelo leitor comum dos botões Web e API. `_correcao_disponivel_no_fio` é lida duas vezes por `reabrir_por_colab`. As outras ocorrências são o teste do botão e a lista de nomes do selo das cascas. As cascas POST chamam `reabrir_por_colab`. [models.py:2495](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2495) · [models.py:2547](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2547) · [models.py:2569](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2569) · [fio.py:256](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:256) · [fio.py:526](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:526) · [api/views.py:1164](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1164) · [test_e4c_f5_82c3c_cartao_misto.py:513](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:513) · [test_porta_disputa_ciclo.py:218](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_porta_disputa_ciclo.py:218) · [api/views.py:2712](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2712) · [chamados/views.py:1343](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:1343) [nao verificado]

**Execuções.** Todos os grupos Django abaixo retornaram `rc 1` no carregamento, com `ModuleNotFoundError: No module named 'django.core'`. Nenhum teste Django chegou às asserções. [app/manage.py:11](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/manage.py:11) [nao verificado]

| Módulos tentados | rc |
|---|---:|
| `api.tests.test_chamados_v2_destino` | 1 |
| `chamados.tests` — `test_e4c_f5_82c3c_cartao_misto`, `test_e4c_f5_82_render_le_o_juiz`, `test_porta_disputa_ciclo`, `test_e3_leitores_fio_disputa`, `test_meu_atendimento_caracterizacao` | 1 |
| `chamados.tests` — `test_e1_v13_cadeia`, `test_e4_expand_orm`, `test_e4c_f5_guarda_par_s143`, `test_e4c_f5_guarda_reconciliador`, `test_f5_v4_guarda_sob_trava`, `test_f5_v5_guarda_sob_trava`, `test_f7_validada_conservada` | 1 |

Sintaxe e `git diff --check` retornaram `rc 0`. Na checagem em memória, com carga e pendências simuladas, a base e o mutante retornaram `rc 1` por inverterem os dois casos mistos na guarda e no leitor do botão. A cura retornou `rc 0`. A escrita real e a certificação seguem [nao verificado]. [models.py:2468](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2468) · [fio.py:254](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:254)

**Mutante para o RED-CERTO**

| Nome | Âncora única | Troca | Testes que devem cair | [nao verificado]
|---|---|---|---|
| `cartao_inteiro` | `perguntas_da_disputa = [p for p in perguntas if p.disputa_id == self.pk]` em [models.py:2472](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/models.py:2472) | `perguntas_da_disputa = list(perguntas)` | O negativo espera `False` e recusa da D1. O positivo espera `True` e POST `200`. [test_chamados_v2_destino.py:127](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:127) · [test_e4c_f5_82c3c_cartao_misto.py:430](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:430) |

**Mensagem de commit** — Entregue em texto conforme a proibição de `git commit` no brief. A segunda linha `LEI-AKITA:` cobre a tradução de ID da c21 `c17149aa5`. [test_chamados_v2_destino.py:140](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:140)

```text
OBRA: E4C-F5-82-FALTA

Restringe a correção às perguntas da disputa eleita para o chamado

A guarda e os botões leem a disponibilidade da mesma disputa que a D1
reabre. Completa a linha de conduta da c21 c17149aa5, que traduziu o ID
do cartão nas cascas REST e Web.

LEI-AKITA: origem=app/chamados/models.py:2468, testemunha=DisputaSupervisao.permite_correcao_no_cartao na disputa eleita por carga_dos_cartoes_do_fio, RED=app/api/tests/test_chamados_v2_destino.py:103 + app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:409, quem-mais-le=app/chamados/models.py:2495 + :2547 + :2569 + app/chamados/services/fio.py:256 + :526 + app/api/views.py:1164 + app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:513 + app/chamados/tests/test_porta_disputa_ciclo.py:218, juizes novos=0, padrao=juiz unico
LEI-AKITA: origem=app/chamados/models.py:2499, testemunha=DisputaSupervisao.reabrir_por_colab com o ID do chamado visto pelo colaborador, RED=app/api/tests/test_chamados_v2_destino.py:140 + :152, quem-mais-le=app/api/views.py:2712 + app/chamados/views.py:1343, juizes novos=0, padrao=juiz unico
```

## 03/12 17:47 · sessao a6ed8715248e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

RESUMO A=0 B=1 C=1; próximo passo único: recompor `c0b36e571` e `faec7515f` sobre a `main`, corrigindo na reaplicação de `c0b36e571` a montagem do retorno para emitir `chamados_acusadores` só com `com_lastro=True`. `app/folha/export.py:1352` `app/folha/export.py:1410`

| Teste | Classe | Prova | [nao verificado]
|---|---|---|
| `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | **C — Chromium/CDP** | O anexo registra `Invalid InterceptionId.` enquanto a sonda aguardava o GET após o clique. O helper repassa a rejeição da interceptação em `motivo`, e o teste falha nesse campo antes das asserções sobre efeito e chips. `app/core/tests/smoke_feriado_chromium.js:51` `app/core/tests/smoke_feriado_chromium.js:58` `app/core/tests/test_smoke_clique_ausencia_efeito.py:168` `app/core/tests/test_smoke_clique_ausencia_efeito.py:177`. A requisição exata que perdeu o ID e a intermitência são [nao verificado]. |
| `CMP_12_desligado_no_dia_20_vai_para_rescisao_com_informativo` | **B — preexistente em `c0b36e571`** | O teste exige igualdade com um dicionário de cinco chaves. A base já acrescenta `chamados_acusadores: ()` mesmo com `com_lastro=False`, que é o padrão usado pelo informativo. A `main` consultada conserva os cinco campos. `app/folha/tests/test_inventario_competencia.py:453` `c0b36e571:app/folha/export.py:1352` `c0b36e571:app/folha/export.py:1377` `c0b36e571:app/folha/export.py:1410` `743de014f:app/folha/export.py:1397`. A linha exata da asserção na execução é [nao verificado] porque o anexo termina antes dela. |

**Regra da correção:** `LEI-DESLIGADO-NAO-TRAVA` manda levar a pendência do desligado ao informativo do DP. O contrato do informativo enumera cinco campos, então o ajuste é no retorno de produção. `app/docs/CORTES.md:522` `app/folha/export.py:1343` `app/folha/tests/test_inventario_competencia.py:452`

**Recompor antes da próxima inteira: sim.** Na `main` consultada (`743de014f`), o `git log c0b36e571..main -- <10 arquivos do diff>` veio vazio. A simulação de merge em leitura, com ancestral comum `7fdaec9a3`, apontou zero conflitos textuais. A série reaplicada inclui o hunk da base que introduziu a chave extra, por isso a correção precisa entrar na recomposição. `.git/refs/heads/main:1` `c0b36e571:app/folha/export.py:1410`

## 03/12 17:45 · sessao 334c51c081a5 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 17:34 · sessao 8711ba86ca3d · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

NAO CONCILIA falta medir o abono efetivamente somado por dia, antes e na obra, nos 34 pares com delta. `r.md:1` · `app/ponto/services/fechamento.py:1181–1183`

Os **−8.167,66 min** são do fechamento mensal. Os 28 candidatos tiveram delta zero em `carimbar`; a seleção da relavra só inclui dias com abono **positivo na grade da obra**. Um dia que contribuía antes e passou a zero pode ficar fora dessa seleção. `r.md:1` · `sonda.out:1–30` · `app/ponto/services/cartorio.py:1215–1223`

**Antes (`a7db5c67a`)** — segundo o registro da cópia, `por_dia_da_grade` incluía o saldo `previsto − min(realizado, previsto)` para `tipo_dia='ausencia'` com `cobertura_parcial` e sem `minutos_abonados` na ata. Linha exata no SHA anterior [nao verificado]. `app/docs/RELATO.md:29`

**Obra** — o leitor transporta o abono explícito da ata. Sem esse valor, `por_dia_da_grade` só incorpora o saldo de ausência **integral**. A ata parcial antiga deixa de contribuir mesmo intacta, e o FM soma esse mapa diário. `app/escala/services/leitor_celula.py:397–399,418–440` · `app/ponto/services/dia_pago.py:423–440` · `app/ponto/services/fechamento.py:1134–1135,1181–1183`

**ID 42, 11/2026** — os **−307 min** cabem nessa classe se os saldos antes pagos por essas atas somarem 307. A empresa 4 teve zero candidatos e zero relavrados nessa competência. As datas e a causa efetiva do −307 seguem [nao verificado]. `r.md:28` · `sombra.out:9,19` · `app/ponto/services/dia_pago.py:429–434`

**Escopo** — limitar o abono ao saldo previsto coberto pela parcial é o desenho. Zerar o saldo pela falta do campo na ata, sem verificar a cobertura da saída, tem alcance a mais: o aval exige relavrar o passado pela mesma fonte e fecha o escopo em C1–C6. Quanto do DIFF caiu nesse caminho [nao verificado]. `app/escala/utils.py:2145–2161` · `app/ponto/services/dia_pago.py:429–434` · `app/docs/PROMPTS.md:3411`

**Sonda mínima na sombra, só leitura**

1. Em `sombra/juliani`, use `BEGIN READ ONLY`. Consulte `FechamentoMensal` e `CelulaDia` dos 34 pares pela `janela_competencia`, começando pelo ID 42 em 11/2026. Use os estados que alimentaram os dois dumps. `r.md:1,28` · `app/folha/export.py:329–338`
2. Por empresa, ID, competência e data, leia `tipo_dia`, `cobertura_parcial`, `periodo_parcial`, presença e valor de `ata.minutos_abonados`, previsto e realizado. `app/escala/services/leitor_celula.py:375–440`
3. Rode `grade_do_fechamento` → `por_dia_da_grade` nos dois SHAs. Compare também com a mesma ata anterior nos dois leitores para isolar a mudança de leitura. Emita abono antes, obra, delta e indicador de candidato. `app/ponto/services/fechamento.py:1134–1135,1181–1183` · `app/ponto/services/cartorio.py:1215–1217`
4. Nos dias com delta, leia o período aprovado por jornada, inclusive D+1, a saída contada no realizado e os minutos cobertos na ponta. Some os deltas por ID e competência e confronte com **−307** e **−8.167,66**, exibindo qualquer resíduo. `app/ponto/services/credito_parcial.py:68–87` · `app/escala/utils.py:2126–2161` · `r.md:1,28`

## 03/12 17:30 · sessao 6ae61f400578 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

**ESPERADO**. O zero de carimbos é o resultado idempotente do único ramo observado nos 28 candidatos. `sonda.out:1–30`, `app/ponto/portas/celula.py:1227–1230`

| Ramo | Candidatos | `antes != obra` | Fonte |
|---|---:|---:|---|
| `carimbar` | 28 | 0 | `app/ponto/portas/celula.py:1227`, `sonda.out:1–30` |

O ramo é esperado porque a célula já estava julgada, a relavra devolveu zero campos e a impressão, a ausência e os indicadores de entrada e saída conferiam. Se os minutos mudam na ata, a relavra inclui `ata` nos campos a gravar e a guarda deixa passar a gravação. `app/ponto/portas/celula.py:1090–1116`, `app/ponto/portas/celula.py:1227–1238`, `app/ponto/services/cartorio.py:784–789`

A grade limita o abono ao trecho autorizado e ao saldo da jornada. O motor desconta da saída antecipada apenas os minutos cobertos pelo período aprovado. A correção do valor de cada par, inclusive dos cinco `0 → 0`, é [nao verificado]. `app/escala/utils.py:2145–2161`, `app/ponto/motor_calculo_v2.py:1264–1269`, `app/ponto/motor_calculo_v2.py:1286–1290`, `sonda.out:1–28`

Para fechar a volta22, falta publicar o DIFF de frota 10/11/12 na sombra com cada dia explicado, registrar a reversão com SHA e os hashes das exportadas, e confirmar a suíte inteira para o novo opus final. `app/docs/RELATO.md:11`, `app/docs/RELATO.md:85`, `app/docs/RELATO.md:102`, `app/docs/PROMPTS.md:3411`

## 03/12 17:27 · sessao 5fbcbb946274 · ESCALA-NAO-DESCREVE · construtor · origem=Code

Corrigi a fixture de `TipoEscala` e a origem do caso 5b. A Pauta DP agora recebe o valor devido calculado em memória para comparar com o pago. [Causa e diff](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:3)

Os 19 testes estruturais passaram em execução isolada. No ensaio em memória, o caso **5a** acusou a supressão do TXT substituto e o **5b** acusou a supressão da Pauta. A suíte integrada parou antes da coleta por falta de `django.core`. Resultado integrado [nao verificado]. [Veredito e mutantes](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:8) [nao verificado]

A proibição de `git commit` impediu a criação de um SHA para a c2. A linha `LEI-AKITA` está no relatório. [Registro do commit](/home/ronald/wt-codex-escala-nao-descreve-144940/app/r.md:24) [nao verificado]

## 03/12 17:24 · sessao f48e63336f7c · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c14 corrige a corrida no dublê. O EOF do fd 3 agora dispara a resposta tardia de `Fetch.failRequest` ou o evento de perda da sessão antes de fechar o fd 4. Os testes de `Inspector.targetCrashed`, `Inspector.detached` e saída 2 por EOF têm casos independentes. [Dublê](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:326) · [Testes](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:484) [nao verificado]

A simulação em memória passou 12 de 12 checagens. Ao remover `exitCode = 2` apenas do ramo de EOF, o filho e o lançador retornaram 0 e a medição saiu `pronto: true`. [r.md](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/r.md:27) [nao verificado]

As cinco rodadas da suite seguem **[nao verificado]**. O recorte usa SSH ou Docker, ambos vetados no brief, e a tentativa local parou por falta de `node`. O commit ficou pendente pelo veto a `git commit`. O relatório inclui as causas por teste, os mutantes e a linha `LEI-AKITA`. [r.md](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/r.md:15) [nao verificado]

## 03/12 17:18 · sessao c5d28dfcce71 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

**O assert novo é legítimo.** O diff `8a6e82432..9e540b73a` acrescentou `self.assertIn('carga', parametros)`. Ele verifica que o dublê de backfill declara `carga`, assim como o resolvedor real. A chamada seguinte passa `carga=object()` e confere que o dublê preserva a resposta. O mutante `duble_e4_sem_carga` retirou `carga=None` da assinatura em memória e falhou nessa asserção, com 1 falha e 0 erros. [Assert e chamada](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e3_degrau_dono_e_porta.py:710) · [Dublê](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4_backfill.py:36) · [Assinatura real](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:158) · [Mutante](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/e3_degrau_mutantes.py:183)

**O selo exige igualdade exata** entre a contagem AST de `assert` e chamadas `self.assert*` de cada módulo migrado e a referência em `ASSERTS_MAIN`. O `136` vinha de 134 no main `eb1e49c1e`, mais um assert da F8 c2 e um da F8 c4. O mesmo arquivo também sela os campos e sua ordem, a assinatura de `composta` e os valores dos atos do dublê. [Referência e contador](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4c_f5_duble_conforme.py:14) · [Contrato](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4c_f5_duble_conforme.py:41)

**Diff.** Só alterei a entrada do módulo em `ASSERTS_MAIN`, seguindo o precedente do selo de registrar a origem do acréscimo junto à contagem. A comparação continua exata. [Declaração](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4c_f5_duble_conforme.py:19) · [Comparação](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4c_f5_duble_conforme.py:50)

```diff
-    'test_e3_degrau_dono_e_porta': 136,
+    # RESOLVER-PASSA-NA-FRENTE c8: +1 self.assertIn para 'carga' na assinatura do dublê de backfill.
+    'test_e3_degrau_dono_e_porta': 137,
```

**Veredito local.** A execução direta travou no ambiente: o selo não importou `django.test`, e o módulo de degrau teve 74 testes passando e 1 erro por falta de `django.utils`. Com `unittest.TestCase` e as definições relevantes extraídas dos fontes por AST, o selo passou **6/6** e o módulo passou **75/75**. Nesse recorte, o selo deu `137 != 136` antes da cura e `136 != 137` ao remover só o assert novo em memória. A execução com Django completo fica [nao verificado]. [Import do selo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4c_f5_duble_conforme.py:8) · [Import de `timezone`](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:8) · [Teste de contagem](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e4c_f5_duble_conforme.py:78) [nao verificado]

**Commit.** O HEAD permanece em `9e540b73a19ae36cd2bb3b8bca70c7694a36eee6`. Não há SHA novo: a regra do construtor proíbe `git commit` e os metadados Git ficam fora da área gravável. [Regra do construtor](/home/ronald/wt-codex-resolver-passa-na-frente-130357/bin/codex_pergunta.sh:809)

```text
LEI-AKITA: origem=app/chamados/tests/test_e4c_f5_duble_conforme.py::ASSERTS_MAIN, testemunha=_contar_asserts sobre a fonte do módulo, RED=test_contagem_dos_asserts_igual_ao_main (137 != 136), quem-mais-le=test_contagem_dos_asserts_igual_ao_main, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 17:18 · sessao 178931508a35 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 17:08 · sessao 75d797661263 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 17:00 · sessao 18c6d8ea428d · PISTA3-NA-ESTEIRA · leitura · origem=Code

RESUMO: efeito=ainda nao [nao verificado] | proximo=primeira inteira de pouso real pela pista3 com o código de `d7c36fda1` (`app/docs/RELATO.md:148`)

1. **Trilha.** No aceite, a suite imprime `ROTA PISTA: job=<id> sha=<sha>`. Recortes e inteiras pre-opus já usavam essa linha. Na inteira de pouso, a saída distintiva é `ROTA PISTA: fim job=<id> sha=<sha> rc=<rc> certifica_rc=<rc>`, com `rc=0 certifica_rc=0` quando certificada. [bin/suite.sh:566](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:566) · [bin/tests/test_suite_rota_pista.sh:5](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/tests/test_suite_rota_pista.sh:5) · [bin/suite.sh:675](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:675)

   No recorte/pre-opus, recibo inconsistente sai como `ERRO-INFRA PISTA` com rc 71. Um 71 com recibo e log validados pode fechar como `ROTA PISTA: fim job=<id> rc=71 -> 71`. Na borda da fila, `ROTA ESTIMATIVA` preserva o `.5` e manda à VM se passar do limite, inclusive por meio segundo. O diff exato de `a0b0eae83` contra a base está [nao verificado], pois a cópia veio sem histórico Git. [bin/suite.sh:358](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:358) · [bin/suite.sh:631](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:631) · [bin/tests/test_suite_rota_pista.sh:395](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/tests/test_suite_rota_pista.sh:395) · [bin/suite.sh:528](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:528)

2. **Primeira ocorrência após 16:35:49.** A cópia veio sem `logs/`. Arquivo, linha e hora da primeira ocorrência em produção seguem [nao verificado]. O RELATO registra **NO AR SEM EFEITO** às 16:38. Os `r.rc` de FIO-DUP às 16:36 e de SITUACAO às 16:50 encerram jobs relançados às 16:07, antes do pouso. [app/docs/RELATO.md:148](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:148) · [app/docs/RELATO.md:144](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:144) · [app/docs/RELATO.md:137](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:137) · [app/docs/RELATO.md:101](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:101)

3. **Próximo ato.** A próxima inteira real com `--dir <cópia-limpa> --motivo "pouso <OBRA>"` que for aceita pela pista3 usando o código pousado. A `inteira_c4` da ROTA-PISTA-PRIMEIRO consta como pre-opus em voo. A `inteira_pouso2_p2` de INSTRUMENTO-SO-COM-EFEITO consta na pista 2. Qual obra fará primeiro o pouso pela pista3 e a que hora segue [nao verificado]. [bin/suite.sh:31](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/bin/suite.sh:31) · [app/docs/RELATO.md:148](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:148) · [app/docs/RELATO.md:14](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:14) · [app/docs/RELATO.md:10](/home/ronald/codex_ws/91d38bfb93509995bc54ac439d981318679a0ff0/app/docs/RELATO.md:10)

## 03/12 17:00 · sessao f6df32a7e8b7 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: delta=nao medido | exportada=nao sei | proximo=validar as contagens da sombra e relançar `dia_c1/lanca_sombra.sh` (`app/docs/RELATO.md:126–128,147`)

1. **Dumps de `dia_c3`.** A cópia não contém `logs/ABONO-X-SAIDA-ANTECIPADA/dia_c3/`. O lançador guarda `antes` e `obra` em variáveis e entrega as duas saídas ao comparador por substituição de processo. A existência de arquivos salvos fora da cópia fica [nao verificado]. O anexo registra 28 candidatos e 0 carimbos, sem os valores de `minutos_abonados`. Pares alterados, somas por competência e exportadas no delta ficam [nao verificado]. `lanca_sombra.sh:74–84` · `sonda.err:1`

2. **Comando exato**, na raiz da árvore da sombra que contém os scripts do anexo. Ele gera as duas saídas e chama o comparador existente. `lanca_sombra.sh:2,5–21,74–84`

   ```bash
   bash logs/ABONO-X-SAIDA-ANTECIPADA/dia_c1/lanca_sombra.sh
   ```

   Com o mesmo resultado de `dia_c3`, a guarda volta a rejeitar `(5,0)` onde espera `(5,5)`. Um modo existente que emita o delta nessas condições fica [nao verificado]. A `obra` pula competências entregues e confere os hashes de `DiaPago` e `FechamentoMensal` das exportadas após a coleta. `sonda.err:1` · `app/docs/RELATO.md:126–128,147` · `logs/sombra/abono_dia1_obra.py:40–66,125–128`

3. **Veredito — sim, o delta mede a variação do abono entre as duas coletas.** O `DiaPago` recebe os minutos por dia e o `FechamentoMensal` soma o mesmo mapa. No fluxo comum, uma ata divergente entra em `lavrados` e segue ao `save`. Se os 28 pares passaram pela guarda anterior à lavra ou chegaram ao carimbo sem campos alterados fica [nao verificado]. `app/ponto/services/dia_pago.py:316–323` · `app/ponto/services/fechamento.py:1181–1183` · `app/ponto/services/cartorio.py:1443–1449,1905–1913,1930–1932` · `app/ponto/portas/celula.py:1086–1104,1127–1142,1226–1239`

## 03/12 16:59 · sessao 3bbc170ab5d9 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 03/12 16:59 · sessao 8d8b9e2eb2a4 · SITUACAO-LEITOR-CRU · construtor · origem=Code

O piso I6s passou a usar `esta_desligado`. Entre as perguntas sem célula, ele conta as de colaborador desligado ou sem vínculo que cubra a data. [auditar_invariantes_chamados.py:363](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/management/commands/auditar_invariantes_chamados.py:363) [nao verificado]

Na base, o teste com data fixa falhou para afastado e férias com vínculo vigente. Com a cura, os cinco testes locais passaram, incluindo os casos de desligado e de ativo sem vínculo. [test_auditor_desligamento.py:70](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_auditor_desligamento.py:70) · [r.md:31](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:31) [nao verificado]

- **Mutante A** restaura `!= 'ativo'`. O teste falha porque afastado e férias voltam a contar. [r.md:16](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:16) [nao verificado]
- **Mutante B** usa apenas `situacao == 'desligado'`. O teste falha porque o ativo sem vínculo deixa de contar. [r.md:22](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:22) [nao verificado]

A cobertura do I6s ficou no teste comportamental. Estender o selo exigiria rastrear o contador entre o retorno da função auxiliar e a linha do relatório. A mensagem de commit e o censo da LEI-AKITA estão no `r.md`. [r.md:7](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:7) · [r.md:38](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:38) [nao verificado]

Suíte integral, certificação pelo Code, verificação pelo Opus e impacto em produção [nao verificado]. [nao verificado]

## 03/12 16:56 · sessao 86cbfe55e527 · FIO-DUP · construtor · origem=Code

RESUMO — Removi a guarda externa dos dois fechos FIO-DUP. Ambos chamam `reconciliar` pela pauta, e a guarda de conversa continua restrita a `disputa_supervisao`. `condicao_do_ato` ficou sem chamadores na cópia. `app/ponto/services/cartorio.py:1706-1723` · `app/chamados/models.py:713-750` · `app/chamados/services/fecho_runtime.py:146-174`

O `rc` da sondagem vem da execução em memória dos dois ramos e do gate, com dublês para o ORM. A suíte ORM ficou pendente pela proibição de acesso a banco nesta volta. O RED-CERTO dos testes Django segue [nao verificado]. `app/config/settings/ci.py:6-16`

| item | sitio | RED | rc |
|---|---|---|---|
| FIO-DUP `x` | `app/ponto/services/cartorio.py:1706` | `Ausencia` ficou viva em c8 e fechou em c9. O mutante de `x` restaurou a recusa. `app/ponto/tests/test_fechar3_troca_escala_gate.py:463` | Sonda `1 → 0`, mutante `1` |
| FIO-DUP-C8 `y` | `app/ponto/services/cartorio.py:1722` | O irmão `Ausencia` ficou vivo em c8 e fechou em c9. O mutante de `y` restaurou a recusa. `app/ponto/tests/test_fechar3_troca_escala_gate.py:477` | Sonda `1 → 0`, mutante `1` |
| Espelhos da c7 | `app/ponto/tests/test_fechar3_troca_escala_gate.py:495` e `:528` | O pai ficou vivo nos dois ramos em c8 e c9. Sem a guarda, fechou. Sem o filtro de categoria, o `reconciliar` direto de `Ausencia` foi recusado. `app/chamados/models.py:721-750` | Espelhos na sonda `0 → 0`, mutantes `1` |
| Selos sem banco | `app/chamados/tests/test_e4b_c12_selo.py:21` · `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:19` · `app/ponto/tests/test_os6_turno_aberto_saida.py:90` | 24 testes passaram. O manifesto atualiza o texto das chamadas S37 e S38. `app/chamados/tests/e4b_c12_sitios.json:294-307` | `0` |
| Catraca O168 | `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:169` | 9 testes passaram com `unittest.TestCase` no lugar de `SimpleTestCase`, em memória. | `0` |
| Suíte ORM | `app/ponto/tests/test_fechar3_troca_escala_gate.py:30` · `app/chamados/tests/test_laco_hx_x_bug31.py:45` · `app/chamados/tests/test_fio_disputa_resolvido.py:22` · `app/ponto/tests/test_selo_chokepoint_escrita.py:322` | Inclui os dois REDs novos e os dois REDs da c7. | [nao verificado] |
| Compilação e lint | `app/ponto/services/cartorio.py:1690` · `app/ponto/tests/test_fechar3_troca_escala_gate.py:436` | `py_compile` em memória e Ruff `--no-cache` passaram nos dois arquivos Python alterados. | `0` |

As descrições da guarda externa da c8 ficaram desatualizadas com a remoção. `app/chamados/juizes.py:2717-2719` · `app/docs/JUIZES.md:113`

```json
[
  {
    "nome": "repor_guarda_sem_filtro_em_x",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "Em 1706-1707, a chamada termina com ato=x.reconciliar.",
    "depois": "Reinsira a função _liberar_fecho_fio_dup de eb11c4691:app/ponto/services/cartorio.py:1690-1702 antes de _tem_resposta_do_colab. Passe condicao_do_ato=_liberar_fecho_fio_dup somente na chamada de x.",
    "deve_cair": "test_RED_fio_dup_c9_fecha_ausencia_com_resposta_so_na_origem, no contador esperado 1. app/ponto/tests/test_fechar3_troca_escala_gate.py:472"
  },
  {
    "nome": "repor_guarda_sem_filtro_em_y",
    "arquivo": "app/ponto/services/cartorio.py",
    "antes": "Em 1722-1723, a chamada termina com ato=y.reconciliar.",
    "depois": "Reinsira a função _liberar_fecho_fio_dup de eb11c4691:app/ponto/services/cartorio.py:1690-1702 antes de _tem_resposta_do_colab. Passe condicao_do_ato=_liberar_fecho_fio_dup somente na chamada de y.",
    "deve_cair": "test_RED_fio_dup_c9_fecha_irmao_ausencia_com_resposta_so_na_origem, no contador esperado 1. app/ponto/tests/test_fechar3_troca_escala_gate.py:487"
  },
  {
    "nome": "remover_filtro_de_categoria_do_gate",
    "arquivo": "app/chamados/models.py",
    "antes": "if not self.pk or self.categoria != 'disputa_supervisao':",
    "depois": "if not self.pk:",
    "deve_cair": "test_RED_fio_dup_preserva_resposta_sem_veredito_so_na_origem, no assertTrue do reconciliar direto de Ausencia. app/ponto/tests/test_fechar3_troca_escala_gate.py:511"
  },
  {
    "nome": "pular_guarda_do_pai",
    "arquivo": "app/chamados/models.py",
    "antes": "if not self._gate_conversa_do_pai(registrar=registrar, perguntas=perguntas, **corte):",
    "depois": "if False:",
    "deve_cair": "Os dois REDs da c7, no contador esperado 0 para o pai. app/ponto/tests/test_fechar3_troca_escala_gate.py:520 e :545"
  }
]
```

```text
FIO-DUP c9: restringe a guarda de conversa ao gate do pai

OBRA: FIO-DUP

Remove a condição externa dos dois fechos do cartório.
app/ponto/services/cartorio.py:1706 e :1722

Cobre o fecho de Ausencia e a retenção de disputa_supervisao com
resposta sem veredito cujo destino é outro chamado.
app/ponto/tests/test_fechar3_troca_escala_gate.py:463-548

LEI-AKITA: origem=app/ponto/supra_juiz.py:561, testemunha=app/chamados/models.py:721-750, RED=app/ponto/tests/test_fechar3_troca_escala_gate.py:463-548, quem-mais-le=app/ponto/supra_juiz.py:588, juizes novos=0, padrao=juiz unico
```

## 03/12 16:55 · sessao a5c9282ea5de · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: zero=nao sei | prova=sonda.err:1 | proximo=conferir o delta diário e mensal de abono no comparador existente

1. **O que foi contado.** No modo `--abono-parcial` descrito pelo tri_c4, o DRY lista os pares `(id, dia)` com `minutos_abonados > 0` na grade. O critério da lista se esgota nesse valor. A comparação com a ata gravada ocorre em `lavrar_veredito`. O APPLY conta o retorno não vazio de `carimbar`, que grava quando há campos lavrados ou quando o carimbo está ausente ou mudou. O roteiro confere essa contagem contra os pares observados e só depois desfaz a transação. O resultado foi **28 candidatos e 0 carimbos**. `r.md:3,7` · `logs/sombra/abono_dia1_obra.py:64–104,127–140` · `app/ponto/portas/celula.py:1086–1104,1226–1239` · `sonda.err:1`

2. **O que pode ter rodado antes.** No trecho visível da corrida, o lançador chama o dump `antes` e depois a `obra`, que faz DRY → APPLY. A execução interna do dump e uma gravação anterior dos mesmos 28 pares ficam [nao verificado]. O `sonda.err` de `dia_c3` traz as contagens, sem o histórico das atas. `lanca_sombra.sh:74–84` · `logs/sombra/abono_dia1_obra.py:20,114–140` · `dia_c3/sonda.err:1`

   O cron da sombra encadeia `--refazer && --bloco`. O `--refazer` restaura as linhas do dump, que podem trazer `ata`, `julgada_em` e `impressao` de prod. O `--bloco` executa `processar_cartorio --apply` por empresa no banco da sombra. No fluxo da cópia, é o bloco que publica o `SOMBRA_STATUS=OK` exigido pelo lançador. Isso sustenta uma passada anterior do Cartório no fluxo normal. Quais dos 28 pares ela julgou, e se suas atas já eram iguais às calculadas no APPLY medido, ficam [nao verificado]. `app/config/crons.py:350–352,616,1951–1965` · `bin/sombra.sh:236–260,302–305,378–406` · `app/escala/models.py:1756–1757,1791` · `lanca_sombra.sh:25–35`

3. **Medida da cura e caminho do save.** Se as atas já estavam iguais, a medida é o delta de `minutos_abonados` entre `antes` e `obra`, por `(id, dia)` no `DiaPago` e no total mensal por ID e competência no `FechamentoMensal`, usando a coleta e o comparador existentes. O delta desta corrida fica [nao verificado]. `logs/sombra/abono_dia1_obra.py:127–142` · `r.md:9` · `app/ponto/services/dia_pago.py:316–323` · `app/ponto/services/fechamento.py:1181–1183`

   Se havia ata divergente, o ponto exato da perda fica [nao verificado]. Na cópia, ao receber uma ata diferente, `lavrar_veredito` inclui `ata` nos campos alterados e `carimbar` passa esses campos ao `save`. A cópia local expõe o comando comum, sem a opção `--abono-parcial` descrita no tri_c4. A execução desse ramo na corrida é sustentada pelo anexo, e o módulo efetivamente importado fica [nao verificado]. `app/ponto/portas/celula.py:994–1002,1086–1104,1127–1142,1226–1239` · `app/ponto/management/commands/processar_cartorio.py:25–31` · `r.md:3–5`

## 03/12 16:52 · sessao aa3f6d6b09e0 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

Migrei **12 das 70 portas** para `resposta_acao`, incluindo as 11 com validação insuficiente no censo. A porta valida o destino e recompõe colaborador, período, filtros, âncora e posição na rota padrão quando o destino é recusado. O `r.md` nomeia as **58 pendências** com arquivo e linha. A catraca AST permite até **47 exceções HTTP**, por identidade de view. [respostas.py:38](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/core/respostas.py:38) · [r.md:107](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:107) · [selo AST:167](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/core/tests/test_selo_volta_ao_contexto.py:167)

**RED local.** O selo AST na base deu **rc 1**, com 1 teste e 1 falha pelas saídas fora do contrato. Na cópia, deu **rc 0**, com 1 teste. Os dois mutantes de desvio, um em ramo irmão e outro em serviço delegado, deram **rc 1** cada, com 1 falha de asserção. O parser da cópia aceitou a forma do `CENSO`. [r.md:5](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:5) · [r.md:182](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:182) [nao verificado]

**Recorte `--only "core chamados ponto"`.** Pré-checagem local **rc 1**, com **0 testes Django executados**, por ausência de `django.core`. O teste de navegador deu **rc 1** na pré-condição de Chromium. A suíte da pista, os cliques, os demais mutantes, a identidade Git da cópia e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [r.md:185](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:185) [nao verificado]

**Commit pendente** pela proibição expressa no brief. A mensagem para `-F` está no `r.md`, com `LEI-AKITA: padrao=Single Writer Principle` e `OBRA: TELA-VOLTA-AO-CONTEXTO`. [r.md:191](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:191) · [GLOSSARIO.md:12](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/docs/GLOSSARIO.md:12) [nao verificado]

As 20 âncoras abaixo foram conferidas como únicas. Os dois mutantes do selo AST foram executados em memória. A execução dos demais fica **[nao verificado]**. [r.md:201](/home/ronald/wt-codex-tela-volta-ao-contexto-155630/app/r.md:201)

```json MUTANTES
[
  {"arquivo":"app/core/respostas.py","ancora":"allowed_hosts={request.get_host()}","troca":"allowed_hosts={urlsplit(alvo).netloc}","teste":"test_host_externo_cai_no_padrao"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"and not alvo.replace('\\\\', '/').startswith('//')","troca":"and True","teste":"test_url_sem_esquema_cai_no_padrao_mesmo_no_host_proprio"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"and url_has_allowed_host_and_scheme(\n            alvo, allowed_hosts={request.get_host()}, require_https=request.is_secure(),\n        )","troca":"and True","teste":["test_javascript_cai_no_padrao_da_resposta_e_do_link","test_outro_esquema_cai_no_padrao"]}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"require_https=request.is_secure()","troca":"require_https=False","teste":"test_https_nao_volta_para_http"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"origem = dados.get('destino', '') if candidato is None else candidato","troca":"origem = request.path if candidato is None else candidato","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"query[nome_colab] = dados['colab']","troca":"pass","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"for chave in ('mes', 'ano', 'competencia'):","troca":"for chave in ():","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"query.update(_parametros_url(dados.get('filtros', '')))","troca":"pass","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"fragment=dados.get('ancora') or url.fragment","troca":"fragment=url.fragment","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"query[_POSICAO_VOLTA] = dados['posicao']","troca":"pass","teste":"test_origem_e_contexto_sobrevivem_ao_post"}, [nao verificado]
  {"arquivo":"app/core/respostas.py","ancora":"    url = urlsplit(destino)","troca":"    if not permitida:\n        dados = {}\n    url = urlsplit(destino)","teste":"test_recusa_recompoe_contexto_no_fallback"}, [nao verificado]
  {"arquivo":"app/ponto/views.py","ancora":"'contexto_volta': contexto_volta(request)","troca":"'contexto_volta': ''","teste":"test_previa_repassa_contexto_ate_confirmacao"}, [nao verificado]
  {"arquivo":"app/templates/core/_posicao_volta.html","ancora":"if (contexto !== null) evento.formData.set(nome, contexto);","troca":"void contexto;","teste":"test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll"}, [nao verificado]
  {"arquivo":"app/templates/core/_posicao_volta.html","ancora":"if (contexto !== null) evento.detail.parameters[nome] = contexto;","troca":"void contexto;","teste":"test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll"}, [nao verificado]
  {"arquivo":"app/templates/core/_posicao_volta.html","ancora":"requestAnimationFrame(restaurarPosicao);","troca":"requestAnimationFrame(function(){});","teste":"test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll"}, [nao verificado]
  {"arquivo":"app/chamados/views.py","ancora":"return resposta_acao(request, ok=r['ok'], msg=r['msg'], volta_padrao=volta_padrao)","troca":"return redirect(volta_padrao)","teste":"test_catraca_por_identidade_e_ramo"}, [nao verificado]
  {"arquivo":"app/chamados/services/acoes_chamado.py","ancora":"    return resp('aviso', 'Nada a enviar.')","troca":"    from django.shortcuts import redirect\n    return redirect('/')","teste":"test_catraca_por_identidade_e_ramo"}, [nao verificado]
  {"arquivo":"app/core/portas_da_tela.py","ancora":"verbos = {'POST', 'DELETE'}","troca":"verbos = {'POST'}","teste":"test_censo_inclui_as_75_identidades"}, [nao verificado]
  {"arquivo":"app/core/portas_da_tela.py","ancora":"if _e_post(fonte, funcao, vistos | {alvo, delegado}):","troca":"if False:","teste":"test_censo_inclui_as_75_identidades"}, [nao verificado]
  {"arquivo":"app/core/portas_da_tela.py","ancora":"no.id.lstrip('_') == 'require_POST'","troca":"no.id == 'require_POST'","teste":"test_censo_inclui_as_75_identidades"} [nao verificado]
]
```

_10008 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
