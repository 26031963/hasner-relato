# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 09:42** · publicado em **06/12/2026 09:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 09:42 · sessao 7119da5476bf · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c8 usa `Turno.data_turno` fornecido pelo pareador e o `hf` dos marcos já carregados. No ensaio em memória, o `hf` exato fechou a presença, e `hf ± 1s` e `hf ± 1µs` ficaram abertos no singular e em lote. [ponto/turnos.py:2325](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:2325)

Os 54 testes estáticos passaram no recorte sem Django. `derivacoes_de_dia` voltou a **71**, e o registro por sítio ficou sem diferenças. O mutante que restaura `data_local(entrada)` volta a 72 e reintroduz o sítio. [r.md:11](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:11) [nao verificado]

O RED novo cobre a consulta no dia seguinte. Ele falha ao trocar `turno.data_turno` por `hoje` ou ao apagar o bloco de presença, pois a marca solta volta a aparecer como turno aberto. [ponto/tests/test_colabs_em_turno_stored.py:204](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/tests/test_colabs_em_turno_stored.py:204)

O `r.md` reúne os rótulos `--only`, os mutantes e o bloco `MSG:` com a linha LEI-AKITA. Execução Django com banco e certificação pelo Code e pelo opus [nao verificado]. [r.md:15](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:15)

## 06/12 09:34 · sessao 15c2298afe00 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a mesma sonda nas duas arvores e comparar o veredito por chave CEL | onde: app/docs/PROMPTS.md:3570

- **Fechamento nas duas pernas.** A c81 chama `folha.export.competencia_fechada_para_celula` com a competência do fim de `ponto.janelas.janela_atual` e o ID do colaborador. `fontes=True` devolve `exportacao`, `holerite` ou ambas. O relato registra que esse juiz já havia pousado em 24/10, por isso a sonda procura a mesma API na base. O código exato de `219043aa4` está [nao verificado]. Se a API divergir, a sonda registra `SEM-RESPOSTA` para as células afetadas. `app/ponto/services/cartorio.py:1216` · `app/ponto/janelas.py:72` · `app/folha/export.py:661` · `app/folha/export.py:702` · `app/docs/RELATO.md:10275`
- **Universo comum.** O recorte cadastral inclui toda `CelulaDia` anterior à admissão, no dia da demissão ou posterior a ela. Situação, batidas e ata ficam como insumos do julgamento. Na c81, a sonda observa a classe que `_fora` devolve ao próprio cartório com a ata da passagem. O mesmo juiz alimenta E1. O hash usa as chaves das células fechadas, inclusive as que tiverem erro de julgamento. `app/colaboradores/models.py:321` · `app/escala/models.py:1846` · `app/escala/services/leitor_celula.py:38` · `app/ponto/services/cartorio.py:1353` · `app/ponto/services/cartorio.py:1481` · `app/ponto/supra_juiz.py:155` · `app/ponto/supra_juiz.py:204`
- **Veredito.** A entrada pública é `cartorio.julgar_celula`, com `apply_=False` e `forcar=True`. A sonda observa o retorno da porta `veredito_que_a_lavra_escreve`, que incorpora a decisão do admin e o `cobrado` calculado pelo cartório. Quando K9 declara bloqueio, o veredito efetivo é o que a célula já guarda. No ramo sem adesão, o modo de leitura pode devolver apenas o contador. Esse caso sai como `SEM-RESPOSTA`. A medida cobre a passagem de leitura, e o fluxo aplicado pode ter outras passagens após reconciliar ou emitir. `app/ponto/services/cartorio.py:2163` · `app/ponto/services/cartorio.py:1227` · `app/ponto/services/cartorio.py:1371` · `app/ponto/services/cartorio.py:1601` · `app/ponto/services/cartorio.py:1631` · `app/ponto/portas/celula.py:1070` · `app/ponto/services/cartorio.py:1083` · `app/ponto/services/cartorio.py:1091`
- **Conferência do A/B.** Use o mesmo `md5` de `lavra_de_prod=OK` no terminal e confira o mesmo `universo_sha256`, `TOTAL` e contagens nas duas pernas. Nas linhas `CEL`, a chave está nos campos 2 a 5 e a troca de veredito está no campo 6. O relógio do juiz foi fixado no instante do aval para as duas pernas. O wrapper inicializa Django em `juliani`, importa a lavra na sombra antes da sonda e grava o `.out`. A transação `READ ONLY` cobre a sonda. Execução em sombra, lista de produção e DINHEIRO 1 estão [nao verificado]. `bin/sombra.sh:136` · `bin/sombra.sh:182` · `bin/sombra.sh:615` · `app/chamados/management/commands/medir_ramo_slot_celula.py:264` · `app/docs/PROMPTS.md:3570`

```python
# lista_fechadas.py — TRES-DA-MANHA-0612-0905, item 3 (app/docs/PROMPTS.md:3570).
# Entrada: tenant_command shell --schema=juliani, via bin/sombra.sh:615.
# O wrapper emite lavra_de_prod=OK antes do processo da sonda (bin/sombra.sh:164).
import io
import json
import logging
import sys
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from functools import lru_cache
from hashlib import sha256
from inspect import signature
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.db.models import F, Q
from freezegun import freeze_time

AGORA = datetime.fromisoformat("2026-12-06T09:05:00-03:00")
OPCOES = dict(agora=AGORA, apply_=False, forcar=True)
FONTES_K9 = ("exportacao", "holerite")
BLOQUEIO_K9 = "lavras_o66_bloqueadas_competencia_fechada"


class FimLeitura(Exception):
    pass


def json_estavel(valor):
    return json.dumps(valor, sort_keys=True, separators=(",", ":"))


def aceita(funcao, *args, **kwargs):
    if not callable(funcao):
        return False
    try:
        signature(funcao).bind(*args, **kwargs)
    except (TypeError, ValueError):
        return False
    return True


def consultar(funcao, *args, **kwargs):
    """Isola a falha SQL e conserva na saída só o tipo do erro."""
    tipos = set()
    saida, avisos = io.StringIO(), io.StringIO()

    def registrar(_logger, registro):
        if registro.exc_info and registro.exc_info[0] is not None:
            tipos.add(registro.exc_info[0].__name__)
        elif registro.levelno >= logging.ERROR:
            tipos.add("ErroRegistrado")

    resultado = None
    try:
        with transaction.atomic(), patch.object(logging.Logger, "callHandlers", registrar):
            with redirect_stdout(saida), redirect_stderr(avisos):
                resultado = funcao(*args, **kwargs)
    except Exception as exc:
        tipos.add(type(exc).__name__)
    if saida.getvalue() or avisos.getvalue():
        tipos.add("SaidaInterna")
    return resultado, sorted(tipos)


def observar_julgamento(julgar, cel, corpo, porta, fora, tipo_classe):
    # Observação de retorno do juiz real, como em
    # app/chamados/tests/test_cortes_f2_f9_m18.py:55.
    par = codigo_vinculo = None
    classe = "-"

    def observar(frame, evento, retorno):
        nonlocal par, codigo_vinculo, classe
        if evento != "return" or frame.f_back is None or frame.f_back.f_code is not corpo:
            return
        if frame.f_code is porta:
            par = retorno
        elif fora is not None and frame.f_code is fora and callable(retorno):
            codigo_vinculo = retorno.__code__
        elif frame.f_code is codigo_vinculo and isinstance(retorno, tipo_classe):
            classe = retorno.value

    anterior = sys.getprofile()
    sys.setprofile(observar)
    try:
        out = julgar(cel.colaborador, cel.data, **OPCOES)
    finally:
        sys.setprofile(anterior)

    if out is None:
        return "-", "-", classe, "cartorio_sem_retorno"
    if out.get(BLOQUEIO_K9):
        return cel.veredito or "sem_veredito", "K9_FECHADA", classe, None
    if par is None:
        motivo = "sem_adesao_sem_veredito_em_leitura" if out.get("nunca_bateu") else "sem_par_de_lavra"
        return "-", "-", classe, motivo

    veredito, via = par
    codigos = (out.get("cods") or {}).get(cel.data, ())
    motivo = "ADMIN" if via == "admin" else "+".join(sorted(set(codigos))) or "SEM_PROTESTO"
    return veredito or "sem_veredito", motivo, classe, None


def medir(banco, schema):
    from chamados.models import ChamadoColaborador
    from escala.models import CelulaDia
    from escala.services import leitor_celula
    from folha import export
    from ponto import janelas
    from ponto.portas import celula as porta_celula
    from ponto.services import cartorio

    def contagens():
        return {
            "CelulaDia": CelulaDia.objects.count(),
            "ata": CelulaDia.objects.filter(ata__isnull=False).exclude(ata=None).count(),
            "chamado": ChamadoColaborador.objects.count(),
        }

    janela = getattr(janelas, "janela_atual", None)
    fecha = getattr(export, "competencia_fechada_para_celula", None)
    julgar = getattr(cartorio, "julgar_celula", None)
    corpo = getattr(getattr(cartorio, "_julgar_colab_corpo", None), "__code__", None)
    porta = getattr(getattr(porta_celula, "veredito_que_a_lavra_escreve", None), "__code__", None)
    classe_tipo = getattr(leitor_celula, "ClasseVinculo", None)
    fora = getattr(getattr(leitor_celula, "_fora", None), "__code__", None) if classe_tipo else None

    tem_janela = aceita(janela, AGORA.date(), None)
    tem_fecha = aceita(fecha, 1, 11, 2026, colaborador_id=1, fontes=True)
    tem_julgar = aceita(julgar, None, AGORA.date(), **OPCOES) and corpo is not None
    arvore = "obra" if fora is not None else "base"
    print(
        f"API {arvore}: "
        f"{'ponto.janelas.janela_atual' if tem_janela else 'janela_indisponivel'} "
        f"{'folha.export.competencia_fechada_para_celula(fontes=True)' if tem_fecha else 'fechamento_indisponivel'} "
        f"{'cartorio.julgar_celula(apply_=False,forcar=True)' if tem_julgar else 'cartorio_indisponivel'} "
        f"{'porta.veredito_que_a_lavra_escreve' if porta else 'par_de_lavra_indisponivel'} "
        f"{'leitor_celula._fora' if fora else 'classe_indisponivel'}"
    )
    print(f"SONDA banco={banco} schema={schema} agora={AGORA.isoformat()}")
    antes = contagens()
    print("CONTAGENS antes=" + json_estavel(antes))

    @lru_cache(maxsize=None)
    def janela_lida(dia, empresa):
        return consultar(janela, dia, empresa)

    @lru_cache(maxsize=None)
    def fontes_lidas(empresa_id, mes, ano, colaborador_id):
        return consultar(fecha, empresa_id, mes, ano, colaborador_id=colaborador_id, fontes=True)

    candidatos = (
        CelulaDia.objects.filter(
            Q(data__lt=F("colaborador__data_admissao"))
            | Q(data__gte=F("colaborador__data_demissao"))
        )
        .select_related("colaborador__empresa")
        .defer("dna", "ata")
        .order_by("colaborador__empresa_id", "colaborador_id", "data")
    )
    fechado, pendencias = [], []
    cadastro = abertas = 0
    for cel in candidatos.iterator(chunk_size=1000):
        cadastro += 1
        col = cel.colaborador
        comp = "-"
        erros = []
        falta = None
        if not tem_janela:
            falta = "janela_indisponivel"
        else:
            janela_do_dia, erros = janela_lida(cel.data, col.empresa)
            if not erros:
                fim = janela_do_dia[1]
                comp = f"{fim.year:04d}-{fim.month:02d}"

        chave = (col.empresa_id, comp, col.pk, cel.data.isoformat())
        if not erros and falta is None:
            if not tem_fecha:
                falta = "juiz_fechamento_indisponivel"
            else:
                fontes, erros = fontes_lidas(col.empresa_id, fim.month, fim.year, col.pk)
                if not erros:
                    if not isinstance(fontes, (list, tuple)) or any(f not in FONTES_K9 for f in fontes):
                        falta = "retorno_fontes_incompativel"
                    elif fontes:
                        fechado.append((chave, cel, "+".join(sorted(set(fontes)))))
                        continue
                    else:
                        abertas += 1
                        continue
        pendencias.append((chave, falta, erros))

    n_erros = n_sem_resposta = 0
    for chave, falta, erros in sorted(pendencias):
        if erros:
            n_erros += 1
            print("ERRO", *chave, "+".join(erros))
        else:
            n_sem_resposta += 1
            print("SEM-RESPOSTA", falta, *chave)

    por_comp, erros_comp, sem_comp = Counter(), Counter(), Counter()
    universo_hash = sha256()
    for chave, cel, fonte in sorted(fechado, key=lambda item: item[0]):
        comp = chave[1]
        por_comp[comp] += 1
        universo_hash.update((" ".join(map(str, chave)) + "\n").encode("ascii"))
        if tem_julgar:
            resposta, erros = consultar(observar_julgamento, julgar, cel, corpo, porta, fora, classe_tipo)
        else:
            resposta, erros = ("-", "-", "-", "cartorio_indisponivel"), []

        if erros:
            n_erros += 1
            erros_comp[comp] += 1
            print("CEL", *chave, "-", "ERRO", "-", fonte)
            print("ERRO", *chave, "+".join(erros))
            continue
        veredito, motivo, classe, falta = resposta
        print("CEL", *chave, veredito, motivo if falta is None else "SEM_RESPOSTA", classe, fonte)
        if falta is not None:
            n_sem_resposta += 1
            sem_comp[comp] += 1
            print("SEM-RESPOSTA", falta, *chave)

    for comp in sorted(por_comp):
        ano, mes = map(int, comp.split("-"))
        print("JSONDUMP " + json_estavel({
            "banco": banco, "schema": schema, "ano": ano, "mes": mes,
            "universo": por_comp[comp], "erros": erros_comp[comp],
            "sem_resposta": sem_comp[comp],
        }))
    depois = contagens()
    print("CONTAGENS depois=" + json_estavel(depois))
    if antes != depois:
        raise RuntimeError("contagens divergentes")
    print(
        f"COBERTURA cadastro={cadastro} abertas={abertas} "
        f"fechamento_indeterminado={len(pendencias)} erros={n_erros} "
        f"sem_resposta={n_sem_resposta} universo_sha256={universo_hash.hexdigest()}"
    )
    print(f"TOTAL universo={len(fechado)} por_comp={json_estavel(dict(por_comp))}")


try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema, settings.SETTINGS_MODULE) != ("sombra", "juliani", "config.settings.sombra"):
            raise RuntimeError("alvo da sonda divergente")
        with freeze_time(AGORA):
            medir(banco, schema)
        raise FimLeitura
except FimLeitura:
    print("FIM-DA-SONDA")
except Exception as exc:
    print("ERRO SONDA", type(exc).__name__)
    raise SystemExit(1) from None
```

## 06/12 09:29 · sessao 8524b79a77c1 · UI-RESCISAO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO, mutantes e suite | onde: app/ponto/services/espelho.py:1336

### Hunks

- O espelho repassa à folha `lavratura_parcial` e o dia civil recebido do cartão. As horas previstas e o saldo chegam ao PDF pelo resumo do espelho. O caminho visual conserva a distinção entre dia civil e teto de exibição. app/ponto/services/espelho.py:1305, app/ponto/services/espelho.py:1336.
- A posição e a prévia da rescisão recebem os totais publicados pelo espelho. O PDF mostra `Faltas decididas` e `Abonos` com os dias e as horas disponíveis. A falta de publicação omite o contador. O selo da main e a chamada que ele verifica para o cartão comum foram preservados. app/folha/services/rescisao.py:104, app/relatorios/pdf_espelho.py:217, app/relatorios/pdf_espelho.py:237, app/relatorios/pdf_espelho.py:454, app/relatorios/tests/test_falta_um_significado.py:163.

### RED e mutantes

| Caso | RED na base `e97c187b4` | Mutante |
|---|---|---|
| Competência pedida na rescisão | O ensaio local retornou 73 h da competência em vez de 7,25 h da janela. | Remover `lavratura_parcial=lavratura_parcial` no espelho reproduziu `73 != 7.25`. Remover `hoje` no mesmo repasse fez o conversor ser chamado mesmo com a data injetada. app/relatorios/tests/test_lavratura_parcial.py:73, app/ponto/services/espelho.py:1336. |
| Horas e fonte da posição e da prévia | A base não aciona a lavratura parcial. O RED esperado é faltar a publicação do recorte efetivo ou o rótulo `sem lavratura` quando há fechamento sem linha diária. | Remover `lavratura_parcial` no espelho. app/folha/tests/test_rescisao.py:215, app/folha/tests/test_rescisao.py:233, app/folha/tests/test_rescisao.py:248, app/folha/tests/test_rescisao.py:668. Execução com banco [nao verificado]. |
| Falta decidida, furo e abono | A base não imprime `0 dia(s) Faltas decididas` com `1 dia(s) / 2,00 h Abonos`, nem imprime a falta decidida de 3,50 h separada do furo. | Remover o repasse de `lavratura_parcial` ou restaurar a leitura dos contadores do motor no PDF. app/folha/tests/test_rescisao.py:287, app/folha/tests/test_rescisao.py:322, app/relatorios/pdf_espelho.py:454. Execução com banco [nao verificado]. |
| Ausências sem publicação | A base entrega valores numéricos no resumo quando a folha fica silenciosa. O teste exige `None` nos quatro campos e ausência dos rótulos. | Restaurar os zeros iniciais do resumo da rescisão. app/folha/tests/test_rescisao.py:353, app/relatorios/pdf_espelho.py:217. Execução com banco [nao verificado]. |
| Dia civil na posição, no avulso e no lote por período livre | O RED esperado é a segunda conversão na posição e no avulso, e uma conversão extra por emissão no lote. O teste do lote atravessa a meia-noite com dois colaboradores. | Remover `hoje` no repasse espelho → folha. app/folha/tests/test_rescisao.py:407, app/folha/tests/test_rescisao.py:549, app/folha/tests/test_rescisao.py:563, app/relatorios/cartao_pela_celula.py:318. Execução com banco [nao verificado]. |
| PDF volta a chamar a folha diretamente | O selo da main já passa na base. | Reintroduzir `_folha_manda(` no coletor do PDF. O selo rejeitou o mutante em memória. app/relatorios/tests/test_falta_um_significado.py:163. |

Passaram 17 casos locais sem banco e os seis de lavratura parcial com dublês de dependências. No C11, 31 casos passaram e dois ficaram bloqueados pelo import de `django.template`. A certificação da suíte e do RED-CERTO fica com Code e opus. app/ponto/tests/test_razao_sobra_porta_pdf.py:174, app/relatorios/tests/test_lavratura_parcial.py:11, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:717, app/docs/LEIS.md:147.

### `--only` para a sessão

Recorte focal e apps dependentes, conforme bin/suite.sh:223 e bin/regua.sh:23.

```sh
--only "folha.tests.test_rescisao folha.tests.test_rescisao_periodo relatorios.tests.test_lavratura_parcial relatorios.tests.test_falta_um_significado relatorios.tests.test_ramo2_c15_pdf relatorios.tests.test_cartao_pela_celula relatorios.tests.test_fonte_dos_totais_tem_leitor relatorios.tests.test_selo_job_lote_espelho ponto.tests.test_razao_sobra_c11_sem_banco ponto.tests.test_razao_sobra_porta_pdf ponto.tests.test_razao_sobra_leitores core.tests.test_espelho_tela_le_a_folha core.tests.test_smoke_clique_rescisao"
--only "api chamados colaboradores core escala folha inteligencia ponto relatorios"
```

```text
MSG:
UI-RESCISAO c2z9 — publicar o recorte e o dia civil pelo espelho

LEI-AKITA: origem=app/ponto/services/espelho.py:1336, testemunha=app/relatorios/cartao_pela_celula.py:332 e app/ponto/services/dia_pago.py:798, RED=app/relatorios/tests/test_lavratura_parcial.py:73 e app/folha/tests/test_rescisao.py:353 e app/folha/tests/test_rescisao.py:560 e app/folha/tests/test_rescisao.py:588, quem-mais-le=app/folha/services/rescisao.py:104 e app/relatorios/pdf_espelho.py:237 e app/ponto/views.py:162, juizes novos=0, padrao=fonte unica
```

## 06/12 09:24 · sessao bf1376166bed · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

Cura c81 implementada na cópia. O T4.2 distingue CURA de DP e é consultado por K9, pela dispensa O66 e pelo supra-juiz. K9 preserva a lavra fechada nas duas classes, inclusive com batida no dia. Em aberta, DP segue sem dispensa O66. A recomposição preserva a RAZAO-DA-SOBRA. [Código do T4.2](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/escala/services/leitor_celula.py:38) · [Recomposição e censo](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:4)

**RED e testes.** A base deu `FAILED (failures=18)` na matriz. A rodada local em memória deu `Ran 71 tests` / `OK`. Os três mutantes pedidos falharam por asserção e foram revertidos. [Matriz RED](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:11) · [Vereditos](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:42) [nao verificado]

- **A** devolveu a K9 o predicado próprio de data, estado e batida. A lavra DP fechada perdeu a proteção. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:399)
- **B** fez a dispensa ignorar a classe DP. O caso com batida distante virou `concorde`. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:272)
- **C** fez o supra ler D diretamente. E1 calou para o ativo com demissão cadastrada. [Assert](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/chamados/tests/test_o66_classe_c_memoria.py:299)

**Pouso bloqueado.** A rodada com `config.settings.ci` parou no import de `django.core`, antes de executar `test_o66_cartorio_desligado`. DINHEIRO 1 e a lista de células fechadas de produção candidatas a `furo → concorde` estão **[nao verificado]**. [Bloqueios](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/r.md:66) · [Selo LEI-AKITA](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-090843/app/msg_c81.txt:1) [nao verificado]

## 06/12 09:21 · sessao 5ae682ac44da · B3-POR-DELTA · censo · origem=Code

RESUMO: achado | proximo: opus construtor prova GRADE e recomposicao nos selos existentes | onde: bin/disjuntor.py:2163

LEITORES:

- **Porta do commit.** `commit_msg.sh` detecta `MERGE_HEAD`, obtém a árvore efetiva do índice com `git write-tree` e passa a mensagem limpa e a árvore a `--merge-obra`. Qualquer retorno diferente de zero recusa o commit. O PreToolUse também recusa pedido explícito de fast-forward e exige que a varredura tenha gravado as reprovações do transcript antes do commit. `bin/commit_msg.sh:19–41` `bin/disjuntor.py:3938–3949` `bin/disjuntor.py:3354–3369`
- **Decisão do merge.** `merge_obra` lê `OBRA:`, consulta `aprovacao_do_guardado` e classifica a união de `HEAD...MERGE_HEAD` com `HEAD → árvore do índice`, incluindo a resolução. `mao_unica` também consulta os registros de juízes da casa e da candidata. Hoje a mão dupla retorna `0` com aviso antes de ler o B3. A mão única consulta `estado_b3`, compara a árvore efetiva com `arvore_solta`, relê histórico e `reps_solta`, aplica `_solta_vale` e, quando há amarra ou várias obras, confere conjuntamente se os registros mudaram. `bin/disjuntor.py:2151–2220` `bin/disjuntor.py:1829–1868` `bin/mao_unica.py:165–187` `bin/mao_unica.py:220–278`
- **Fontes do B3.** `_reprovacoes_finais` lê papel, obra e handbacks do transcript da sessão. `_veredito_e_obra` lê abertura, veredito e ocorrências de reprovação. `_selo_do_handback` extrai modelo, horário, classe e `arvore=`. `decide_b3` consome esses selos, a triagem Codex e o topo do RELATO. `_candidata_solta` consulta `DESENHO` respondido quando aplicável e `_prova_solta` chama `_solta_vale`. PreToolUse varre nas bordas de Git, Codex verificador e Agent final. O commit-msg chega ao estado sem transcript. `bin/disjuntor.py:456–460` `bin/disjuntor.py:681–746` `bin/disjuntor.py:964–1038` `bin/disjuntor.py:1115–1158` `bin/disjuntor.py:1410–1448` `bin/disjuntor.py:1538–1586` `bin/disjuntor.py:1671–1688` `bin/disjuntor.py:1731–1790` `bin/disjuntor.py:2174` `bin/disjuntor.py:3364–3398`
- **Recibo guardado.** `_aprovacoes_da_obra` lê `APROVA-DIFF` em arquivos regulares de `logs/<OBRA>/final/`; `aprovacao_do_guardado` exige digest correspondente para cada obra declarada quando o efeito toca `bin/` ou `migrations/`. O digest cobre `HEAD → índice` fora de `app/docs/`. A escolha é por correspondência do digest, sem ordenação temporal. `bin/disjuntor.py:2235–2255` `bin/disjuntor.py:2286–2332`
- **Stop, colheita e handoff.** O Stop chama `julga_b3` com transcript e publica avisos de parada e `NAO SEI`. `rc_sem_colher.py` lê a faixa e a primeira linha do topo para reconhecer `PAREI` da obra, inclusive `B3 <OBRA>`, ao calcular `OBRA OCIOSA`. `handoff_sessao.sh` lê o topo e exibe os vereditos do Stop para item em curso e devolução de turno. A decisão do commit fica em `merge_obra`. `bin/hook_stop_fila1.py:1625–1636` `bin/hook_stop_fila1.py:1851–1866` `bin/rc_sem_colher.py:551–567` `bin/rc_sem_colher.py:634–651` `bin/handoff_sessao.sh:101–153` `bin/commit_msg.sh:33–41`
- **Selos.** `test_disjuntor.sh` cobre estado e merge real. `test_mao_unica.sh` cobre classificação, porta e índice alternativo. `test_b3_solta_sozinho.sh` cobre handbacks, soltura, histórico e releitura concorrente. `test_wrapper2_lista_fechada.sh` cobre `APROVA-DIFF`, inclusive por obra e pelo caminho resolvido. `test_hook_stop_borda.sh` e `test_rc_sem_colher.sh` leem os efeitos de aviso e `PAREI`. `test_hook_mensagem_em_toda_copia.sh` cobre a delegação ao commit-msg e `test_codex_pergunta.sh` cobre a fronteira de `final/`. `bin/tests/test_disjuntor.sh:1279–1363` `bin/tests/test_mao_unica.sh:128–203` `bin/tests/test_b3_solta_sozinho.sh:65–140` `bin/tests/test_b3_solta_sozinho.sh:923–980` `bin/tests/test_wrapper2_lista_fechada.sh:101–205` `bin/tests/test_hook_stop_borda.sh:244–266` `bin/tests/test_rc_sem_colher.sh:569–574` `bin/tests/test_hook_mensagem_em_toda_copia.sh:24–52` `bin/tests/test_codex_pergunta.sh:505`

ESCRITORES:

- **Estado e disparo.** `_com_estado` lê e grava `disjuntor_estado.json` por troca atômica sob `flock`. Em `decide_b3`, a migração inicial arquiva contagens antigas, a varredura registra reprovações, histórico e completude, a triagem recalcula `codex`, e o limiar arma `disparado`. `_fotografa` grava instante e a fotografia do topo. `_anota_sem_obra` mantém a observação de finais sem obra. `bin/disjuntor.py:136` `bin/disjuntor.py:358–409` `bin/disjuntor.py:1046–1093` `bin/disjuntor.py:1583–1645` `bin/disjuntor.py:1692–1719` `bin/disjuntor.py:3734–3755`
- **Soltura automática e manual.** `decide_b3` prova a candidata fora da trava e, na segunda transação, arquiva as pendências, baixa `disparado` e grava `arvore_solta`, `reps_solta` e o selo consumido. O `DESENHO` literal do Ronald é consumido pelo mesmo escritor e limpa as amarras. `--rearma-b3` arquiva pendências, limpa a amarra e marca o `PAREI` como `RESPONDIDA` depois de gravar o estado. `LIBERA`, `DISJUNTOR` e `REARMA` saem pela trilha existente. `bin/disjuntor.py:1646–1719` `bin/disjuntor.py:1882–1974` `bin/disjuntor.py:3950–3953` `.claude/skills/paradas-e-avais/SKILL.md:20–31`
- **Fontes de aprovação e triagem.** O opus final independente entrega o `SubagentHandback` com `APROVADO` e `ERRO-BOBO … arvore=`. O harness grava o transcript; a implementação do gravador do harness está [nao verificado]. O contrato atribui ao opus final o `APROVA-DIFF` em `final/`; o RELATO também registra colheita de laudo pela sessão. Para Codex, o wrapper grava o sidecar `.id`, `--triagem` acrescenta o veredito e o contador, e `--triagem-nasce-vazia` inicializa a trilha vazia e alinha o contador. `.claude/agents/verificador.md:18–21` `bin/disjuntor.py:456–460` `bin/disjuntor.py:729–745` `bin/disjuntor.py:2231` `.claude/skills/codex-e-agentes/SKILL.md:28–33` `app/docs/RELATO.md:108` `bin/codex_pergunta.sh:1170–1181` `bin/disjuntor.py:1355–1405` `bin/disjuntor.py:1452–1480`
- **Escritas dos selos.** As fixtures geram `.jsonl` e `.meta.json` de handback, plantam JSON de estado ou forçam `PARADA`, e escrevem recibos em `final/`. São as entradas de teste para a mesma porta. `bin/tests/test_b3_solta_sozinho.sh:56–89` `bin/tests/test_disjuntor.sh:345` `bin/tests/test_mao_unica.sh:153–173` `bin/tests/test_wrapper2_lista_fechada.sh:121–142`

DECISOES:

1. **Encaixe no ramo existente.** Substituir o passe incondicional em `if not unica`, logo depois de `mao_unica(...)`. Para cada `OBRA:` sujeita ao B3, julgar a evidência de delta no próprio `merge_obra`, com a árvore do commit e releitura conjunta do estado após a prova Git. Obra armada sem aprovação aplicável retorna `3`. Prova inconclusiva retorna `4`. Dados ilegíveis seguem a classificação atual. `APROVA-DIFF` continua antes dessa decisão. `app/docs/PROMPTS.md:3557` `bin/disjuntor.py:2151–2220` `bin/mao_unica.py:220–237`
2. **Fixar o delta aprovado.** Na varredura existente, vincular o handback à obra e à composição identificável, com `M0` para o commit da main usado na leitura, `T0` para a ponta da obra e `X` para a árvore aprovada. Usar `merge-base(M0,T0) → T0` para identificar os caminhos da obra e `M0 → X` para provar o efeito aprovado, incluindo edições da composição atribuíveis à obra. Ler caminhos com `-z --no-renames` e comparar conteúdo, modos, adições e exclusões. No pouso, conferir `HEAD...MERGE_HEAD` e `HEAD → índice` para detectar efeito novo ou sem atribuição. Em comboio, cada obra precisa de vínculo com a sua parte do efeito. O estado atual grava o tree e o vínculo por `%T` e `OBRA:`, sem identificar a base aprovada. Uma amarra legada por tree, sozinha, deixa a prova de delta inconclusiva. `bin/selo_proporcao.py:141–157` `bin/mao_unica.py:240–278` `bin/disjuntor.py:1322–1334` `bin/disjuntor.py:1646–1659` `bin/disjuntor.py:2243–2255`
3. **Provar a recomposição.** Com `M1 = HEAD` do pouso, usar `git merge-tree` para verificar conflitos da composição e obter a recomposição esperada do efeito aprovado sobre `M1`. Para reaplicar uma composição que já inclui edição de resolução, usar o commit aprovado de árvore `X` quando o vínculo com `M0` estiver provado. Comparar o efeito previsto com `M1 → árvore efetiva do índice`, cobrindo também caminhos novos. Arquivo comum com auto-merge limpo e efeito conferido mantém a soltura, inclusive quando o blob combinado difere de `X`. Conflito novo em caminho da obra exige novo opus sobre a composição resolvida. A comparação direta `X → árvore efetiva` restrita aos caminhos da obra cobre o caso registrado de avanço disjunto. `app/docs/PROMPTS.md:3557` `app/docs/PROMPTS.md:3569` `app/docs/RELATO.md:6` `bin/tests/test_wrapper2_lista_fechada.sh:111` `bin/mao_unica.py:261–278`
4. **Escolher pelo relógio do handback.** No ramo de delta, usar papel, modelo, abertura e entrega registrados pelo harness para provar opus final novo e independente. Ordenar os vereditos da obra pelo horário da entrega. Só a aprovação mais recente aplicável ao delta autoriza o pouso, com abertura e entrega posteriores à reprovação relevante e ao aval de `DESENHO`, quando aplicável. Reprovação posterior barra e laudo mais antigo deixa de servir como alternativa ao mais novo. Empate contraditório ou relógio ilegível deixa a prova inconclusiva. Hoje `sorted(selos)` ordena IDs e `_prova_solta` aceita a primeira prova válida, embora já exista corte temporal para as reprovações ativas. Persistir identidade, horários e prova da composição pelo escritor e pela trava existentes. `app/docs/PROMPTS.md:3557` `bin/disjuntor.py:681–745` `bin/disjuntor.py:1709–1727` `bin/disjuntor.py:1744–1790`
5. **Preservar a mão única.** Manter `_solta_vale`, `_reprovada_veta`, `_difere_da_solta`, as amarras por árvore e a exigência de opus a cada recomposição na mão única. Gravar a evidência de delta no estado da obra de modo que ela só libere pelo ramo de mão dupla. Em GRADE, a reprovação histórica na mesma árvore deixa de vetar a aprovação posterior em mão dupla. O vínculo obra–composição continua exigido. O RELATO registra também uma falha de vínculo de GRADE, que precisa de controle próprio na fixture. `app/docs/PROMPTS.md:3557` `app/docs/RELATO.md:131` `app/docs/RELATO.md:557` `bin/disjuntor.py:1203–1215` `bin/disjuntor.py:1259–1289` `bin/disjuntor.py:2183–2219`
6. **Fechar a medida pelo RELATO.** Usar a trilha existente e os registros de soltura literal para identificar obra, mão do merge e origem da liberação em 24 h. O contador atual agrega `LIBERA` por `desenho` e `erro-bobo`, sem distinguir a mão nem contar `REARMA` nessa soma. O aceite pede zero liberação manual de mão dupla. Janela observada, execução dos selos e confirmação do hash Git da cópia [nao verificado]. `app/docs/PROMPTS.md:3557` `app/docs/PROMPTS.md:3569` `bin/disjuntor.py:1965` `bin/disjuntor.py:3525–3558`

RED propostos

| cadastro | ato | resposta da regra |
| --- | --- | --- |
| (a) Mão dupla armada, opus novo aprova o delta em `M0`. | Outra obra pousa fora dos caminhos aprovados. Repor o merge em `M1`, com árvore global diferente. | Solta, `rc 0`. `app/docs/PROMPTS.md:3557` `app/docs/RELATO.md:6` `bin/tests/test_disjuntor.sh:1344–1363` |
| (b) Mão dupla com delta aprovado. | Main altera o mesmo trecho de arquivo da obra. Resolver e tentar o commit com a aprovação anterior. | Barra, `rc 3`. Controle positivo: novo opus aprova a composição resolvida e ela solta. `app/docs/PROMPTS.md:3557` `bin/tests/test_mao_unica.sh:141–144` `bin/tests/test_b3_solta_sozinho.sh:404–412` |
| (c) Mão única por caminho em `app/ponto/`, soltura por árvore. | Main avança fora da obra e muda a árvore efetiva fora de `app/docs/`. | Barra, `rc 3`. Controle com a árvore aprovada passa. `app/docs/PROMPTS.md:3557` `bin/disjuntor.py:2183–2193` `bin/tests/test_b3_solta_sozinho.sh:379–412` |
| (d) Mão dupla com aprovação válida, seguida por reprovação mais nova do mesmo delta. IDs em ordem inversa à entrega. | Varrer pelo PreToolUse e chamar o commit-msg. | Barra, `rc 3`. Com duas aprovações e IDs invertidos, conferir a identidade da mais nova na prova gravada. `bin/disjuntor.py:1758–1790` `bin/disjuntor.py:3364–3369` `bin/tests/test_b3_solta_sozinho.sh:130–140` |
| (e) GRADE `5ca94a81`, caso modelado em mão dupla com vínculo comprovado e recibo guardado válido quando exigido. | Reprovar e depois aprovar a mesma árvore com opus final novo e independente. | Solta, `rc 0`. Controle com vínculo inválido recusa. `app/docs/PROMPTS.md:3557` `app/docs/RELATO.md:557` `bin/tests/test_b3_solta_sozinho.sh:291–302` `bin/tests/test_wrapper2_lista_fechada.sh:121–142` |
| (f) Mão dupla armada sem aprovação. | Tentar merge real com `OBRA:` válida. | Barra, `rc 3`. Atualizar as expectativas atuais de passe com aviso. `bin/disjuntor.py:2163–2178` `bin/tests/test_disjuntor.sh:1360–1362` `bin/tests/test_mao_unica.sh:170–177` |
| (g) Mão dupla com delta aprovado e arquivo comum. | Main altera outro trecho do arquivo, o Git recompõe limpo e o índice recebe exatamente o resultado previsto. Em segunda tentativa, editar o índice além do previsto. | Primeiro solta. A edição extra barra. `app/docs/PROMPTS.md:3557` `bin/mao_unica.py:261–278` `bin/tests/test_mao_unica.sh:187–203` |

**Mutantes sugeridos.** Restaurar o passe antecipado mata (b), (d) e (f). Vetar qualquer arquivo comum mata (g). Ignorar o conflito mata (b). Comparar árvore global mata (a) e (g). Julgar só a árvore prevista e ignorar o índice mata o negativo de (g). Escolher por ID ou ignorar reprovação posterior mata os controles de (d). Reaplicar o veto histórico por árvore à mão dupla mata (e). Deixar a prova de delta liberar mão única mata (c). Retirar a releitura sob trava deve cair com reprovação intercalada entre a prova e a decisão final. `bin/disjuntor.py:2163–2219` `bin/disjuntor.py:1758–1790` `bin/tests/test_mao_unica.sh:270–277` `bin/tests/test_b3_solta_sozinho.sh:953–979` `bin/tests/test_b3_solta_sozinho.sh:1742–1749`

perguntas de lei: 0

## 06/12 09:14 · sessao 88d7a3058c84 · UI-RESCISAO · construtor · origem=Code

Recompus os hunks compatíveis em 7 dos 8 arquivos, preservando o juiz da RAZÃO-DA-SOBRA como fonte dos dias em aberto. O [r.md](/home/ronald/wt-codex-ui-rescisao-090537/app/r.md:1) registra o destino de cada hunk, os rótulos `--only` e o bloco `MSG:`.

**Dois bloqueios** ficaram no serviço do espelho, fora dos oito arquivos: encaminhar a lavratura parcial para a posição e o PDF, e repassar à folha o dia civil já calculado na borda. Mantive a leitura publicada pela main nesses pontos. [Bloqueios e trechos dos dois lados](/home/ronald/wt-codex-ui-rescisao-090537/app/r.md:5) [nao verificado]

Passaram 17 testes locais. O mutante que apaga a leitura de `fonte_dos_totais` no template falhou na igualdade do censo. Os mutantes que retiram `hoje` da grade de isenção e do turno vivo estão descritos no relatório. A execução com Django e banco segue [nao verificado]. [RED-CERTO e checagem local](/home/ronald/wt-codex-ui-rescisao-090537/app/r.md:50) [nao verificado]

## 06/12 09:14 · sessao 090925e0c8c8 · B3-POR-DELTA · leitura · origem=Code

RESUMO: achado | proximo: opus construtor prova GRADE e recomposicao nos selos existentes | onde: bin/disjuntor.py:2163  
leis lidas: LEI-AKITA 5/9 (CLAUDE.md:22 e :31), 7b e cláusula pétrea (CLAUDE.md:152 e :239), PARADA 4 (.claude/skills/paradas-e-avais/SKILL.md:19), B3-POR-EFEITO (app/docs/PROMPTS.md:3439), B3-POR-DELTA e SOLTA-POS-JANELA (app/docs/PROMPTS.md:3557 e :3569), recibo APROVA-DIFF (.claude/skills/codex-e-agentes/SKILL.md:28).

### 1. Como o B3 decide hoje

1. `commit_msg.sh` obtém a árvore **do índice** com `git write-tree`. Se existe `MERGE_HEAD`, chama `--merge-obra` com a mensagem limpa e essa árvore. Qualquer retorno diferente de zero recusa o commit. `merge_obra` valida `OBRA:` e o recibo guardado antes de classificar o merge. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:3938–3949`, `bin/disjuntor.py:2151–2162`.
2. **A mão dupla retorna `0` com aviso antes de consultar o estado do B3**, inclusive para obra armada. A mão única lê o estado de cada obra: `PARADA` dá `3`, `NAO_SEI` dá `4`. Para uma obra livre com `arvore_solta`, `_difere_da_solta` faz `git diff-tree -r -z --no-renames --name-only` entre a árvore aprovada e a árvore efetiva do índice, exclui `app/docs/` e recusa diferença com `3` ou leitura inconclusiva com `4`. `bin/disjuntor.py:2163–2193`, `bin/disjuntor.py:1203–1215`, `bin/tests/test_disjuntor.sh:1357–1362`.
3. Se a comparação passa, o merge revalida o histórico, o alcance `reps_solta` e `_solta_vale`. Esse predicado veta árvore equivalente a uma reprovada e prova o vínculo das árvores com a obra via `git log --all`. Havendo amarra ou várias obras, o merge faz nova leitura conjunta sob trava e recusa se alguma parou ou mudou de registro. A liberação manual por `DESENHO` limpa a amarra. `bin/disjuntor.py:2194–2220`, `bin/disjuntor.py:1259–1289`, `bin/disjuntor.py:1322–1334`, `bin/disjuntor.py:1671–1687`.

**Como a aprovação chega ali.** `_aprovacao_que_solta` é o nome citado no comentário. O caminho executado é `_selo_do_handback` → `_candidata_solta` → `_prova_solta`. O leitor extrai `APROVADO` e `ERRO-BOBO … arvore=`, usando modelo e horário do transcript. A candidatura exige opus final independente, aberto e entregue depois da última reprovação ativa e, quando aplicável, da resposta de `DESENHO`. Hoje percorre IDs ordenados e aceita a primeira prova válida. A prova roda fora da trava e a segunda transação grava `arvore_solta` e `reps_solta` se a candidata continuar válida. A varredura com transcript ocorre no PreToolUse e no Stop. O hook de commit lê o estado sem transcript. `bin/disjuntor.py:681–745`, `bin/disjuntor.py:1646–1674`, `bin/disjuntor.py:1709–1727`, `bin/disjuntor.py:1744–1790`, `bin/disjuntor.py:2174`, `bin/disjuntor.py:3364–3369`, `bin/hook_stop_fila1.py:1627`.

### 2. Qual diff classifica a mão

`mao_unica(caminhos_do_merge(...), arvore=...)` recebe a união de **`HEAD...MERGE_HEAD`** (base comum → ponta da raia) e **`HEAD → árvore do índice`** (efeito efetivo, incluindo resolução). A leitura usa `--name-status -z --no-renames`, então renomeação entra como exclusão e adição. O classificador também consulta a união dos registros de juízes da casa e da árvore candidata. Diff ou registro ilegível cai em mão única. `bin/disjuntor.py:2159–2162`, `bin/mao_unica.py:165–187`, `bin/mao_unica.py:220–278`.

### 3. Delta e menor ponto de encaixe

O B3 ainda não tem um delta aprovado por obra. Já existem dois insumos: a primeira perna de `caminhos_do_merge` dá os caminhos desde a base comum, e `selo_proporcao.py` explicita o intervalo `merge-base(main, head) → head` e extrai os caminhos com `--name-only -z`. Para o **delta que pousa**, o encaixe é reutilizar a leitura `main → árvore efetiva` em `merge_obra`, logo após o classificador, e usar a transição existente de `decide_b3` para conservar a evidência que o hook consome. Alterar só o comparador deixaria o atalho de mão dupla e o veto prévio da mesma árvore. `bin/mao_unica.py:261–278`, `bin/selo_proporcao.py:141–157`, `bin/disjuntor.py:1646–1659`, `bin/disjuntor.py:1787–1790`, `bin/disjuntor.py:2161–2186`.

Para operacionalizar, sejam `M0` o commit da main usado na aprovação, `X` a árvore aprovada, `M1` o `HEAD` do pouso e `Y` o `write-tree` atual. A proposta é fixar os caminhos da obra na aprovação e comparar **`M0 → X` com `M1 → Y`** nesses caminhos, conferindo conteúdo e modos e detectando caminhos novos no delta efetivo. Hoje o estado guarda `X`, e o vínculo por árvore lê `%T` e a mensagem, sem identificar `M0`. A base precisa vir da composição aprovada identificável. O filtro de `app/docs/` existente é explícito na comparação por árvore e no recibo. O aval de 09:00 pede a comparação restrita aos caminhos da obra. `bin/disjuntor.py:1203–1215`, `bin/disjuntor.py:1325–1334`, `bin/disjuntor.py:1652–1659`, `bin/mao_unica.py:261–278`, `app/docs/PROMPTS.md:3569`.

### 4. Como detectar a recomposição

- `git merge-tree --write-tree M1 <ponta-da-raia>` já é usado para obter a árvore prevista. Um auto-merge limpo pode ter arquivo em comum. Para o caso **(b)**, confira a interseção entre os caminhos da obra e `diff --name-only -z M0 M1`: qualquer caminho comum exige novo opus, mesmo com auto-merge limpo. `bin/tests/test_wrapper2_lista_fechada.sh:111`, `app/docs/RELATO-ARQUIVO.md:433`, `app/docs/PROMPTS.md:3557 e :3569`.
- Confira também a árvore **efetiva**: `diff-tree X Y` restrito aos caminhos da obra deve vir vazio, como na conferência pós-JANELA. Isso captura edição na resolução que a árvore prevista deixaria passar. Sem base ou árvore verificável, a prova fica inconclusiva. `app/docs/PROMPTS.md:3569`, `app/docs/RELATO.md:6`, `bin/mao_unica.py:266–277`, `bin/disjuntor.py:2183–2189`.

### 5. Selos e REDs mínimos

- **Mudar as expectativas do atalho.** `b3_codex` usa o hook real e exige passe com aviso para mão dupla armada. `casos_merge` força `PARADA` e exige o mesmo, inclusive no mutante do aviso. Atualizar essas expectativas para a obra armada sem aprovação válida e preservar os controles de classificação e índice. `bin/tests/test_disjuntor.sh:1344–1363`, `bin/tests/test_mao_unica.sh:128–148`, `bin/tests/test_mao_unica.sh:153–180`, `bin/tests/test_mao_unica.sh:270–277`.
- **(a)** Mão dupla, opus novo aprova `X`, main avança fora dos caminhos da obra, `Y ≠ X` e o merge solta. Para o verde ter valor, parear com **(b)**: main altera outro trecho de um arquivo da obra, Git recompõe limpo e B3 barra. Hoje o atalho pode deixar ambos passarem. **(c)** Repetir (a) com `app/ponto/` e exigir recusa pela diferença de árvore fora de docs. Esse é controle do comportamento atual. `app/docs/PROMPTS.md:3569`, `bin/disjuntor.py:2163–2193`, `bin/tests/test_b3_solta_sozinho.sh:379–412`.
- **(d)** Mesmo delta, aprovação válida e depois reprovação mais nova: varrer pelo PreToolUse e exigir recusa real no merge. Ordenar IDs ao contrário dos timestamps para que o teste detecte escolha por ID. Cobrir também **GRADE** no sentido inverso: reprovação antiga e aprovação independente mais nova sobre a mesma árvore soltam em mão dupla. Isolar o veto histórico do problema adicional de vínculo relatado em GRADE. Preservar os controles de mesma árvore, docs e reprovação posterior do selo atual. `bin/disjuntor.py:1761–1790`, `bin/disjuntor.py:3364–3369`, `bin/tests/test_b3_solta_sozinho.sh:130–140`, `bin/tests/test_b3_solta_sozinho.sh:291–302`, `bin/tests/test_b3_solta_sozinho.sh:459–466`, `app/docs/RELATO.md:553`, `app/docs/BACKLOG.md:1519`.

### 6. APROVA-DIFF

O recibo usa a árvore do merge para calcular **o SHA-256 do diff `HEAD → árvore do índice`**, excluindo `app/docs/`. Havendo `bin/` ou `migrations/` no diff coberto, exige um recibo correspondente de cada `OBRA:`. Um avanço da main fora do diff que pousa pode preservar o digest mesmo com outro OID de árvore. O leitor aceita qualquer recibo correspondente e não ordena laudos por data. `bin/disjuntor.py:2235–2255`, `bin/disjuntor.py:2286–2332`.

O aval cobre a **soltura do B3 em mão dupla** e mantém mão única por árvore. Ele não altera gatilho, cálculo, cobertura ou exigência de `APROVA-DIFF`. A guarda do recibo roda antes do B3 e os casos de recibo ausente, divergente, por obra e por caminho resolvido seguem como controles. `app/docs/PROMPTS.md:3557 e :3569`, `bin/disjuntor.py:2151–2162`, `bin/tests/test_wrapper2_lista_fechada.sh:101–205`.

Hash Git da cópia e resultados de execução dos selos [nao verificado].

## 06/12 09:13 · sessao efe3d668f4fc · - · - · origem=Ronald (tmux)

- Hoje o `commit_msg` passa ao B3 a árvore que o índice vai gravar. O B3 valida `OBRA` e `APROVA-DIFF` antes de classificar. Mão dupla sai `rc 0` com aviso, sem consultar o estado. Mão única consulta todas as obras, recusa `PARADA` ou `NAO_SEI` e, havendo `arvore_solta`, compara a árvore aprovada com a staged fora de `app/docs/`. Depois re-prova histórico e vínculo e relê os registros sob a trava. `bin/commit_msg.sh:20-41`, `bin/disjuntor.py:2151-2220`, `bin/disjuntor.py:1203-1215`.
- A varredura do Stop ou PreToolUse lê o transcript. `_selo_do_handback` extrai o veredito, os tempos, o modelo e `ERRO-BOBO … arvore=…`. `_candidata_solta` exige outro opus final aberto e entregue depois da última reprovação ou aval de resposta. `_prova_solta` usa o primeiro candidato que passa, em ordem de ID e sem ordenar entregas por data. A prova por árvore e o veto da reprovada equivalente precedem a gravação de `arvore_solta` e `reps_solta`. `_aprovacao_que_solta` é nome residual em comentário. O commit lê estado sem transcript. `bin/hook_stop_fila1.py:1627`, `bin/disjuntor.py:3364-3369`, `bin/disjuntor.py:681-746`, `bin/disjuntor.py:1731-1790`, `bin/disjuntor.py:1278-1289`, `bin/disjuntor.py:1646-1659`, `bin/disjuntor.py:1673`, `bin/disjuntor.py:2174`.
- O conjunto de caminhos da obra já existe como primeira perna de `caminhos_do_merge`, `HEAD...MERGE_HEAD`, equivalente a base comum → ponta da obra. A segunda perna, `HEAD → árvore staged`, acrescenta caminhos de resolução ao classificador. O registro de juízes da casa é unido ao da candidata. Há definição explícita do intervalo em `selo_proporcao`. O B3 atual persiste árvore e alcance das reprovações, sem persistir a main de origem ou o delta. `bin/mao_unica.py:165-187`, `bin/mao_unica.py:220-278`, `bin/selo_proporcao.py:141-157`, `bin/disjuntor.py:1657-1659`.
- Para o construtor, os pontos existentes são seleção/gravação em `_candidata_solta` e `decide_b3`, e validação no ramo mão dupla de `merge_obra`. O crivo de (b) é a interseção dos caminhos da obra com os caminhos alterados da main usada no laudo até `HEAD`, distinguindo toque de conflito efetivo. `git merge-tree --write-tree` já aparece nos selos como composição. A comparação da árvore aprovada com a staged restrita aos caminhos da obra é a conferência literal do reforço, inclusive para resolução manual. Uma árvore isolada gravada hoje não identifica a main de origem. `bin/disjuntor.py:1646-1659`, `bin/disjuntor.py:1731-1777`, `bin/disjuntor.py:2159-2166`, `bin/tests/test_wrapper2_lista_fechada.sh:111`, `app/docs/PROMPTS.md:3569`.
- Trocar os controles que esperam passe com aviso de mão dupla armada em `bin/tests/test_disjuntor.sh:1354-1363` e `bin/tests/test_mao_unica.sh:153-176`. Manter os controles de mão única para árvore diferente, índice e exclusão de `app/docs/`, mais a releitura de reprovação durante a prova. Acrescentar mão dupla por porta real para main disjunta, main tocando caminho da obra e reprovação posterior. GRADE é caso adicional com a mesma árvore aprovada após reprovação, e seu relato também acusa commit sem `OBRA`. `bin/tests/test_b3_solta_sozinho.sh:291-302`, `bin/tests/test_b3_solta_sozinho.sh:379-412`, `bin/tests/test_b3_solta_sozinho.sh:1060-1072`, `app/docs/BACKLOG.md:1519`, `app/docs/RELATO.md:553`.
- `APROVA-DIFF` cobre o diff `HEAD → árvore staged`, com SHA-256 de metadados e caminhos crus de todo o diff fora de `app/docs/` se houver `bin/` ou `migrations/`. Uma main nova fora desse diff pode preservar o digest. O recibo aceita qualquer digest coincidente por obra, sem ordenar laudos por data. Os avais mudam a soltura do B3 para mão dupla e preservam a de mão única por árvore. O recibo segue seu contrato próprio. `bin/disjuntor.py:2154-2156`, `bin/disjuntor.py:2235-2255`, `bin/disjuntor.py:2286-2343`, `app/docs/PROMPTS.md:3557`, `app/docs/PROMPTS.md:3569`.

## 06/12 09:13 · sessao e5efb8cbb249 · - · - · origem=Ronald (tmux)

- **Delta existente.** `bin/mao_unica.py:240-278` lê `git diff -z --no-renames --name-status HEAD...MERGE_HEAD`, da base comum até a ponta da raia, e une com `HEAD → árvore do índice`, que inclui resoluções. `bin/selo_proporcao.py:142-157` usa explicitamente `merge-base(main, head)` e o diff de caminhos dessa base até `head`. O B3 guarda a árvore aprovada e o alcance das reprovações, sem a base da aprovação. Seu vínculo de árvore por `git log --all` não usa os pais do commit. `bin/disjuntor.py:1322-1334`, `bin/disjuntor.py:1652-1659`.

- **Menor encaixe.** A ramificação de mão dupla em `merge_obra` já tem o classificador, as pontas do merge e a árvore real. A soltura no escritor também precisa acomodar a aprovação posterior na mesma árvore, pois `_solta_vale` hoje veta qualquer árvore equivalente a uma reprovada. `bin/disjuntor.py:1259-1289`, `bin/disjuntor.py:1646-1659`, `bin/disjuntor.py:1780-1790`, `bin/disjuntor.py:2159-2166`.

- **Recomposição.** Seja `M0` a main comprovada na aprovação, `X` a árvore aprovada, `M1` o `HEAD` do pouso, `Y` a árvore do índice e `W` os caminhos do diff `M0 → X`. Compare o delta de `M0 → X` com `M1 → Y` e exija que `paths(M0 → M1) ∩ W` seja vazio para o caso solicitado de toque no mesmo arquivo. A conferência documentada de RAZÃO/UI foi `diff-tree X Y` restrito aos caminhos da obra, vazio. `git merge-tree` pode devolver merge limpo com alteração no mesmo arquivo. Um conflito ainda aberto já impede o `write-tree`. `app/docs/PROMPTS.md:3569`, `app/docs/RELATO.md:6`, `app/docs/RELATO-ARQUIVO.md:433`, `bin/commit_msg.sh:19-20`, `bin/tests/test_wrapper2_lista_fechada.sh:111`.

- **Cronologia.** A candidatura hoje compara os horários de abertura e aprovação com a última reprovação ativa, mas percorre agentes por ID. O hook de commit julga o estado com transcript `None`. O RED da reprovação mais nova precisa ingressar pelo fluxo que grava o handback antes do merge. `bin/disjuntor.py:456-460`, `bin/disjuntor.py:1139-1142`, `bin/disjuntor.py:1596-1621`, `bin/disjuntor.py:1758-1789`, `bin/disjuntor.py:2174`.

- **Recibo.** `APROVA-DIFF` cobra o SHA-256 do diff bruto inteiro `HEAD → árvore efetiva` fora de `app/docs/` quando há `bin/` ou migrations. Uma mudança da árvore global pode preservar o recibo quando esse diff continua idêntico. A porta do recibo antecede o classificador. Os dois avais tratam da soltura B3 e o de 00:15 preserva o contrato anterior B3-POR-EFEITO. `bin/disjuntor.py:2154-2162`, `bin/disjuntor.py:2243-2255`, `bin/disjuntor.py:2313-2329`, `app/docs/PROMPTS.md:3557`, `app/docs/PROMPTS.md:3569`, `app/docs/BACKLOG.md:1519`.

- **Leituras de referência.** LEI-AKITA e princípio 7b em `CLAUDE.md:8-57` e `CLAUDE.md:147-164`, PARADA item 4 em `.claude/skills/paradas-e-avais/SKILL.md:19-34`, L-126 em `app/docs/LEIS.md:147`. Hash do instantâneo e execução dos selos [nao verificado].

## 06/12 09:13 · sessao 5865614f54ad · - · - · origem=Ronald (tmux)

- `b3_codex` integra o `commit_msg.sh` em merge real. Hoje o caso de mão dupla armada sem laudo exige passagem e aviso. É essa expectativa que muda. A recusa de mão única serve de controle. [bin/tests/test_disjuntor.sh:1344](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_disjuntor.sh:1344)
- `casos_merge` força `PARADA` e espera rc 0 para mão dupla. Atualizar essa expectativa e o mutante do aviso. Preservar as provas do diff de três pontos, da resolução no índice alternativo e de diff ilegível. [bin/tests/test_mao_unica.sh:128](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:128) [bin/tests/test_mao_unica.sh:170](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:170) [bin/tests/test_mao_unica.sh:187](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:187) [bin/tests/test_mao_unica.sh:277](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_mao_unica.sh:277)
- A fixture de `test_b3_solta_sozinho.sh` cria `MERGE_HEAD` sintético sem base comum e cai em mão única por diff ilegível. Usar o grafo real de `b3_codex` para os casos de mão dupla. Manter os controles de vínculo à árvore, comparação do índice e veto a laudo do mesmo agente. [bin/tests/test_b3_solta_sozinho.sh:105](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_b3_solta_sozinho.sh:105) [bin/mao_unica.py:261](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/mao_unica.py:261) [bin/tests/test_b3_solta_sozinho.sh:291](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_b3_solta_sozinho.sh:291) [bin/tests/test_b3_solta_sozinho.sh:379](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_b3_solta_sozinho.sh:379)
- Casos do novo fluxo: (a) após reprovação e aprovação independente em X, `main` muda outro caminho e o merge volta rc 0 com árvore diferente, (b) edição da `main` em outro trecho do mesmo arquivo produz merge textual limpo, mas B3 barra, (c) o arranjo de (a) em `app/ponto/` preserva rc 3, (d) o PreToolUse grava reprovação mais nova e o merge barra sem novo APROVA. O bypass atual faria (a) passar sem exercer a soltura, por isso parear com (b)/(d). Acrescentar o caso GRADE de reprovação e aprovação independente na mesma árvore. [app/docs/PROMPTS.md:3557](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/app/docs/PROMPTS.md:3557) [app/docs/PROMPTS.md:3569](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/app/docs/PROMPTS.md:3569) [bin/disjuntor.py:2163](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/disjuntor.py:2163) [bin/tests/test_disjuntor.sh:454](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_disjuntor.sh:454)
- Os selos do APROVA-DIFF cobrem digest certo e errado, ausência, obra distinta, recibo por obra, exclusão de `app/docs/`, bytes dos nomes, identidade com cauda e `final/` resolvido. São controles da porta anterior ao B3. [bin/tests/test_wrapper2_lista_fechada.sh:101](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_wrapper2_lista_fechada.sh:101) [bin/tests/test_wrapper2_lista_fechada.sh:135](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_wrapper2_lista_fechada.sh:135) [bin/tests/test_wrapper2_lista_fechada.sh:176](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/tests/test_wrapper2_lista_fechada.sh:176) [bin/disjuntor.py:2154](/home/ronald/codex_ws/52419ffaf78f4f3ed7ca60fc0a1443343821f6a6/bin/disjuntor.py:2154)

## 06/12 09:11 · sessao 56bf8594ed03 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

C7 entregue na worktree, sem commit. `_data_do_turno` voltou ao `<` e está idêntica à função do `main` local. A saída solta no `hf` noturno exato fecha a presença no singular e no lote, com precisão de microssegundos e sem tolerância. A borda usa os marcos já carregados da escala vigente. [Data do turno](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:308) · [Presença](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:2317) [nao verificado]

- **M1–M3** apagam a guarda ou truncam o instante ao minuto ou ao segundo. **M5–M6** desligam a guarda em uma das duas entradas públicas. O teste com batidas persistidas distingue esses casos. [Teste de presença](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/core/tests/test_expiracao_aberta_leitores.py:194) [nao verificado]
- **M4** restaura `<=` e desloca a entrada exata para a véspera. **M7** fixa `hf=07:00` e deixa aberta a saída do noturno que termina às 05:30. [Teste do histórico](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/core/tests/test_expiracao_aberta_leitores.py:221) · [Teste das 05:30](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/tests/test_colabs_em_turno_stored.py:192) [nao verificado]

As sondas sem banco distinguiram a c6, a c7 e os mutantes. A suíte Django e o efeito em produção seguem [nao verificado]. O `r.md` reúne os rótulos `--only`, o `MSG` com o censo dos leitores e os achados sobre 07:00:17, 07:03, férias, afastamentos, níveis 8h/13h e polling. [r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:15) [nao verificado]

## 06/12 09:11 · sessao fa10681f6dee · - · - · origem=Ronald (tmux)

Rótulos diretos para `--only` são `relatorios.tests.test_falta_um_significado relatorios.tests.test_fonte_dos_totais_tem_leitor relatorios.tests.test_ramo2_c15_pdf`. Os dependentes diretos abrangem `api chamados colaboradores core escala folha inteligencia ponto relatorios`. A sintaxe e a origem dos rótulos estão em `bin/suite.sh:223-231` e `bin/regua.sh:23`.

A incompatibilidade principal está em `ponto/services/espelho.py:1237,1319-1320`. O PDF da main reaproveita os totais que o espelho publica. O espelho não recebe a indicação de lavratura parcial nem encaminha `hoje` a `folha_manda`. A chamada direta exigida pelo lado UI contradiz `relatorios/tests/test_falta_um_significado.py:163-165` e `core/tests/test_espelho_tela_le_a_folha.py:115-117`. Os testes de posição e relógio já aplicados em `folha/tests/test_rescisao.py:384-410,528-565` precisam ser considerados no bloqueio.

Preliminares em memória passaram 3 testes de porta do PDF e extrato, 14 de C15N e contagem gravada e 3 de catraca sem Django. O c11 terminou com 37 erros na sandbox, com imports ausentes de Django e um dublê de `folha` sem subpacotes. A lavratura parcial teve 4 casos verdes e 2 erros de import ao entrar em consultas preservadas da main. Os testes que exigem banco e a certificação seguem [nao verificado]. [nao verificado]

## 06/12 09:09 · sessao c4091df41961 · - · - · origem=Ronald (tmux)

O conflito está na passagem da lavratura parcial ao PDF. O espelho chama `folha_manda` uma vez e publica os totais, as datas e a palavra do dia. Seu contrato não recebe `lavratura_parcial`. A UI chamava a folha diretamente no coletor, e o selo da main veda essa chamada. O encaixe exige autorização para editar `app/ponto/services/espelho.py`. Até lá, o rótulo “Faltas decididas” também fica bloqueado, pois o coletor pode receber o contador do motor. `app/ponto/services/espelho.py:1237,1318–1336`, `app/relatorios/pdf_espelho.py:240–246,268`, `app/relatorios/tests/test_falta_um_significado.py:163`.

Marcação crua, saldo de banco do último fechamento e emissão informacional comportam recomposição independente. O PDF pode identificar a sobra pela PK publicada no espelho e continuar a desenhá-la com a razão lavrada. `app/ponto/services/espelho.py:700–701,763–767`, `app/relatorios/pdf_espelho.py:527–540`, `app/folha/services/rescisao.py:71–86`, `app/relatorios/services.py:101–113`.

O módulo C11 rodou na base, com 31 testes concluídos e 2 erros ao importar `django.template`. O módulo de lavratura parcial traz um mock da chamada antiga `totais_da_folha`, que a main substituiu por `_ler_folha`. O resultado desse teste após a recomposição está [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:718,739–751`, `app/relatorios/tests/test_lavratura_parcial.py:36–44`, `app/relatorios/cartao_pela_celula.py:328–331`.

## 06/12 09:08 · sessao 3e8f1a41b27a · - · - · origem=Ronald (tmux)

- `grade_espelho_janela` pode receber o conversor da UI e preservar a carga da RAZÃO. [app/escala/utils.py:2464]
- A recomposição de `turnos.py` mantém a leitura crua reapresentada em histórico próprio e preserva os caches da apuração e das células. [app/ponto/turnos.py:3009]
- O extrato passou a pedir cobertura na competência e segue lendo os abertos do espelho. O selo sem banco passou em uma execução. [app/relatorios/views.py:557] [app/relatorios/tests/test_razao_sobra_extrato_sem_banco.py:13] [nao verificado]
- O teste pré-aplicado da posição exige a chamada direta de `pdf_espelho._folha_manda` e a grade direta, em choque com o selo da main e a publicação pelo espelho. [app/folha/tests/test_rescisao.py:384] [app/relatorios/tests/test_falta_um_significado.py:163] [nao verificado]

## 06/12 09:06 · sessao 0867bccec22c · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: unificar a classe no T4.2 e inverter o RED da lavra fechada | onde: app/chamados/tests/test_o66_classe_c_memoria.py:291-317

leis lidas: LEI-AKITA 2/5/9/11 `CLAUDE.md:14-36`, O66-CURA e GRADE-E-O66 item 2 `app/docs/PROMPTS.md:3550-3551`, LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO `app/docs/BACKLOG.md:732-733`, juiz `esta_desligado` `app/docs/CORTES.md:524`, GRADE-SEM-VÍNCULO (b) `app/docs/PROMPTS.md:1437-1438`, DINHEIRO 1 `.claude/skills/dinheiro-e-exportacao/SKILL.md:15-29`, REGEN `app/ponto/portas/regen_exportada.py:2-19`, TRES-DA-MANHA-0612-0905 item 3 no enunciado, localização na cópia [nao verificado].

### 1. T4.2 hoje

`_fora` é uma variável local de `grade_da_celula(colab, ini, fim, *, celulas=None, escalas=None)`. Com `d` = dia, `D` = demissão, `A` = admissão e `F` = `_teve_fato`, o predicado exato é `(D and (d > D or (d == D and not F))) or (A and d < A and not F)`. `F` é `bool(ata.get('minutos_realizados')) or int(n_celulas or 0) - int(n_missing or 0) > 0`. Lâmpada dispensada lavrada pode satisfazer `F`. O predicado dispensa `esta_desligado` e `n_bat`. Depois de `D`, dá `fora_vinculo` mesmo com fato e devolve a base com minutos zerados. `app/escala/services/leitor_celula.py:350-393`

Quem executa `_fora` é o próprio laço da grade. O cartório chama a grade para um dia com a ata **desta lavra**. Folha, tarefa do dia e supra-juiz de comando também leem a porta pública. `app/ponto/services/cartorio.py:1459-1466` · `app/folha/export.py:329-338` · `app/chamados/services/tarefa_do_dia.py:696` · `app/ponto/management/commands/supra_juiz.py:129`

### 2. GRADE-E-O66-LEI-0512-2045, item 2 literal

> (2) Resposta a lei O66 das 20:23: DECIDIDO PELA LEI-DESLIGADO-NAO-TRAVA + DESLIGAR-LIQUIDA-TUDO (13/11): a demissao manda, lida pelo juiz esta_desligado; dia depois da demissao SEM batida nao e exigivel (col970: 0 batidas depois de 18/10). Desligado COM batida depois da demissao e cadastro errado, nao codigo: col510 emp4 tem 237 batidas depois de 06/02 -> nenhuma cura por codigo nele, linha para o DP (readmissao) e medir se as horas dele estao fora do TXT. Medir a comp 11 (78 sem canal) separando: desligado sem batida (cura) x desligado com batida (DP) x outros. Proibido: mexer em vinculo ou demissao (! e do DP), barrar batida. Segue a fila; PAREI so em lei ou !.

`app/docs/PROMPTS.md:3551` · `app/docs/BACKLOG.md:1521`

A classe DP é do desligado com batida posterior. Uma célula sem batida própria pode pertencer à classe DP, como a fixture que julga `D+1` com batida em `D+6`. `app/docs/PROMPTS.md:3551` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-310`

### 3. Os três predicados e seus consumidores

| Sítio | Predicado e diferença exata | Consumo |
|---|---|---|
| K9 | Retorna `False` em D5, sem dispensa, em `d >= D` com `esta_desligado=False`, em aberta ou em `d > D` com alguma batida apurável desde 00h civil de `D+1`, sem limite superior. Nos demais casos retorna `True`. Assim, um `fora_vinculo` do T4.2 só congela se passar por todos esses filtros. A batida posterior pode estar fora da janela julgada. `app/ponto/services/cartorio.py:1170-1203` | O `continue` pula julgamento e carimbo. A guarda conta o bloqueio mesmo na relavra forçada. `app/ponto/services/cartorio.py:1172-1175,1200-1203,1468-1469,1952-1975` |
| `:1467` | Dispensa = `fora_vinculo and not n_bat`. Diverge do `fora_vinculo` exatamente quando este é verdadeiro e `n_bat > 0`. `n_bat` conta marcas da grade do turno sem `missing` nem `dispensada`, mais órfãs. A ata do T4.2 conta dispensadas como fato e seu `_teve_fato` não testa órfãs diretamente. `app/ponto/services/cartorio.py:1433-1467` · `app/escala/services/leitor_celula.py:380-389` | Alimenta K9, `falta_batida_exigivel` no classificador e o ramo `cobrado` com chamado vivo. O `fora_vinculo` bruto entra na impressão. `app/ponto/services/cartorio.py:1468,1492,1553-1563` |
| Supra | Só com `ec is None`, `_apos_demissao = D is not None and d > D`. Nesse ramo coincide com o pós-demissão do T4.2, inclusive com fato ou estado ativo. Deixa de fora os outros dois casos do T4.2, `d == D` sem fato e pré-admissão sem fato. Com `ec` presente, nem faz a comparação. `app/ponto/supra_juiz.py:194-214` · `app/escala/services/leitor_celula.py:385-393` | Veta somente `sem_vinculo_em_dia_de_trabalho`. `sem_vinculo_no_dia` segue verdadeiro quando `ec is None`. O insumo chega aos ramos de `PREVISTO_COM_DIA_INDEFINIDO` e ao oráculo E6. `app/ponto/supra_juiz.py:208-210,259-268,421-424,466-471` · `app/ponto/management/commands/e6_oraculo.py:98,187-188` |

### 4. Censo fora dos quatro sítios

| Sítio | Perguntar ao T4.2? |
|---|---|
| `raiox_export` recorta os dias de furo em `D`, inclusive. `app/folha/views.py:595,632-647` | **Sim**, para exigibilidade diária. `furos_por_dia` já lê `grade_da_celula`. `app/relatorios/furos.py:200` |
| `prontidao` compara `D` com o início para rotular rescisão e encurta `fim` no caminho sem resumo. O acumulador já lê a grade da janela inteira. `app/folha/export.py:1187-1229` | **Sim** para o previsto por dia, que já vem da grade. A classificação mensal de rescisão continua na folha. `app/folha/export.py:54-60,1219-1232` |
| `_dias_sem_decisao` recorta `[ini, fim]` por `A/D` para retenção e informativo de rescisão. Tem também isenção específica de `sem_celula` em `d == D`. `app/folha/export.py:1335-1351,1376-1400,1417-1434` | **Sim** para exclusão por exigibilidade diária, em revisão própria de folha. Retenção pelo veredito lavrado e a exceção de rescisão têm contratos próprios. `app/folha/export.py:1300-1327,1422-1432` |
| Outros comparadores de data encontrados: rescisão do TXT, universo mensal, disponibilidade para cobertura, efetivação agendada e contagem diagnóstica de células posteriores. `app/folha/export.py:54-60` · `app/ponto/services/fechamento.py:550-562` · `app/ponto/utils.py:141-181` · `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:39-41` · `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:35-47` | **Não.** São perguntas sobre roteamento, seleção, execução cadastral ou posição no calendário. A vigência da escala geradora também tem autoridade própria. `app/escala/alimentacao.py:213-224,240-245,281-297` |

### 5. Contrato da c81 e portão de pouso [nao verificado]

O mesmo T4.2 precisa entregar uma resposta que distinga **pós-demissão em cura** de **pós-demissão classe DP**, além da dispensa diária que `:1467` consome. Para classificar DP, perguntar a `esta_desligado` e à fonte `batidas_apuraveis` no recorte pós-`D` do colaborador, inclusive fora da janela. Preservar o fato da ata nas bordas de admissão e no próprio dia da demissão. O supra lê a condição pós-demissão dessa mesma resposta para a restrição E1. `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25-39` · `app/ponto/turnos.py:2908-2939` · `app/escala/services/leitor_celula.py:380-393` · `app/ponto/supra_juiz.py:194-214`

K9 precisa decidir o congelamento da célula fechada **antes da lavra**, tanto para a cura quanto para DP, inclusive com `n_bat > 0`. A dispensa O66 da classe DP fica desligada também na aberta. Prova da falha atual: o teste fechado com batida em outro dia espera `concorde`, contador de bloqueio zero e carimbos novos. O RED deve exigir `furo`, ata, impressão e carimbos preservados. `app/ponto/services/cartorio.py:1174-1203,1465-1469,1553-1563,1947-1975` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-317` · `app/docs/PROMPTS.md:3551`

A leitura de fechada usa o mês/ano do **fim da janela da empresa**, com cache por competência no ato. `competencia_fechada_para_celula` responde verdadeiro com TXT vigente ou holerite do próprio colaborador em lote publicado. Antes do pouso, o aval do enunciado exige DINHEIRO 1 e a lista de células fechadas candidatas a `furo → concorde`, com mudança só pela REGEN mediante `!` do Ronald. Resultado de DINHEIRO 1, lista, contagem e impacto no TXT de produção [nao verificado]. `app/ponto/services/cartorio.py:1166-1168,1180-1189` · `app/ponto/janelas.py:71-74` · `app/folha/export.py:695-733` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:15-36` · `app/ponto/portas/regen_exportada.py:87-121`

### 6. Matriz RED para a c81

Usar o ramo normal com adesão anterior, célula previamente em `furo` nos casos de cura/DP e turno encerrado. No supra, exercitar também `ec=None` com `cel.trabalha=True` para alcançar a guarda E1. `app/chamados/tests/test_o66_classe_c_memoria.py:38-47,291-317` · `app/ponto/supra_juiz.py:194-214,466-471`

| Caso | T4.2 | K9 / `:1467` | Supra |
|---|---|---|---|
| Desligado sem batida pós-`D`, **aberta** | Fora, elegível à cura | K9 deixa passar, dispensa ativa, `furo → concorde` na fixture de furo puro | Sem furo por falta e sem acusação E1 pelo pós-`D`. `app/docs/PROMPTS.md:3551` · `app/ponto/supra_juiz.py:347-385,466-471` |
| Mesmo caso, **fechada** | Mesma classe | K9 congela mesmo com `forcar=True`, dispensa fica como insumo | O cartório sai antes de classificar. `app/ponto/services/cartorio.py:1170-1203,1465-1469` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-314` |
| Desligado com batida pós-`D`, **aberta** | DP. Testar marca no dia e só em outro dia | K9 sem bloqueio de competência, dispensa inativa e sem cura O66 | Lê pós-`D` do T4.2, preserva a restrição E1 e encaminha a classe ao DP. `app/docs/PROMPTS.md:3551` · `app/ponto/supra_juiz.py:206-210` |
| Mesmo caso, **fechada** | DP nas duas variantes | K9 congela nas duas, dispensa inativa e gravado íntegro | O cartório sai antes de classificar. `app/ponto/services/cartorio.py:1465-1469,1947-1975` · `app/chamados/tests/test_o66_classe_c_memoria.py:291-317` |
| Pré-admissão | Fora sem fato. Com fato de ata, conserva o dia | Com EC vigente na fixture, dispensa no primeiro caso, K9 congela a fechada elegível. Com fato, sem dispensa O66 | Pré-admissão por si só não aciona a restrição **pós**-`D` do E1. `app/escala/services/leitor_celula.py:380-393` · `app/ponto/supra_juiz.py:194-214` · `app/chamados/tests/test_o66_classe_c_memoria.py:175-187,291-314` |
| Férias integrais, dentro do vínculo | Conserva `ausencia` | Sem dispensa O66 e sem bloqueio K9 por O66 | Cobertura integral cala falta. Férias com fato mantêm o ramo próprio. `app/escala/utils.py:1195-1203` · `app/escala/services/leitor_celula.py:389-398` · `app/ponto/supra_juiz.py:282-283,327-330,415-420` |
| Ativo, dia de trabalho encerrado, sem cobertura e sem batida | Dentro. Incluir `d > D` com data cadastrada e desligamento ainda não efetivado | Sem dispensa O66 e sem bloqueio K9 por O66 | Continua elegível a `FURO_SEM_COBRANCA` com os demais insumos satisfeitos. `app/docs/PROMPTS.md:3551` · `app/colaboradores/services/desligamento.py:25-39,95-98` · `app/ponto/supra_juiz.py:327-330,375-385` |

RED de borda adicional: no próprio dia `D`, preservar a distinção entre zero fato, batida e lâmpada dispensada. O aval transcrito fala de **depois** de `D`. `app/docs/PROMPTS.md:3551` · `app/chamados/tests/test_o66_classe_c_memoria.py:156-173,189-219`

### 7. Arquivos e obras em voo

Núcleo da c81: `app/escala/services/leitor_celula.py:350-393`, `app/ponto/services/cartorio.py:1170-1203,1459-1469`, `app/ponto/supra_juiz.py:155-214` e o RED em `app/chamados/tests/test_o66_classe_c_memoria.py:291-317`. Se mudar a assinatura dos carregadores do supra, os demais chamadores estão em `app/escala/services/cadastro_realidade.py:201`, `app/ponto/management/commands/emitir_furo_retroativo.py:70-73`, `app/ponto/management/commands/supra_juiz.py:175-178` e `app/ponto/management/commands/e6_oraculo.py:187-188`.

Interseção direta com os quatro arquivos de EXPIRAÇÃO informados no enunciado: **nenhuma no núcleo**. Há dependência de leitura de `batidas_apuraveis` em `turnos.py`. A lista efetiva de arquivos modificados pelas outras obras em voo [nao verificado]. `app/docs/BACKLOG.md:1220` · `app/ponto/services/cartorio.py:1242-1244` · `app/ponto/turnos.py:2908-2939`

### 8. Lateral de custo

**Uma chamada de grade por célula do ramo normal, zero consultas extras a `EscalaColaborador` por essa chamada no caminho atual.** O cartório fornece `celulas=` e `ata_do_dia` sempre põe `minutos_previstos` como inteiro, inclusive zero. A dispensa e o teto preservam a chave. A consulta citada no laudo só roda se a célula trabalha, o previsto da ata é `None` e a lista de escalas ainda não foi alimentada. Nesse caminho do leitor, é uma carga por chamada, reutilizada pelos demais dias da mesma janela. Tempo e custo de frota [nao verificado]. `app/ponto/services/cartorio.py:753-763,823-836,930-940,1459-1465` · `app/escala/services/leitor_celula.py:361-374,399-412`

## 06/12 07:46 · sessao 986deb419df2 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Corrigi o driver CDP para descartar apenas a interceptação cancelada do auxiliar do documento anterior. O sucesso exige o aceite do GET esperado e a medição do novo documento. Falhas do GET ou de recursos necessários trazem o `requestId`, e o driver emite um único resultado. [Driver CDP](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/core/tests/smoke_feriado_chromium.js:38)

No ensaio auxiliar em V8, a base devolveu a foto antiga com `Invalid InterceptionId.` e a cura devolveu a lista recarregada com `pronto:true`. A ordem inversa passou nas duas versões. O mutante que remove o registro da rejeição em `rejeicoes` restaurou a falha original. Os mutantes que removem a comparação do contexto ou a guarda de encerramento devolveram, respectivamente, a foto antiga e dois resultados. [RED](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/core/tests/test_smoke_chromium_interceptacao.py:135) · [Mutantes e censo](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:9) [nao verificado]

**Bloqueio de ambiente.** O `unittest` parou por falta de `node` na cópia. Chromium e `django.core` também estavam indisponíveis. O RED em Node, o recorte com Chromium e a certificação seguem [nao verificado]. [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:21)

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_smoke_chromium_interceptacao
PYTHONDONTWRITEBYTECODE=1 TMPDIR="$PWD" python3 manage.py test --settings=config.settings.ci --noinput core.tests.test_smoke_clique_ausencia_efeito core.tests.test_smoke_clique_feriado_vira_trabalho
```

## 06/12 07:35 · sessao 44a589c7c563 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 1 | proximo: tratar no driver o ID cancelado e provar a corrida com RED deterministico | onde: app/core/tests/smoke_feriado_chromium.js:62

**O c36 falhou no driver CDP.** Nenhuma mudança funcional dos cinco diffs alcança o POST ou o GET dessa fixture de modo a alterar as requisições do Chromium, o HTML medido ou o resultado HTTP do Django. O c36 chegou à asserção de `motivo` após o POST `204` com toast de sucesso, a confirmação de `falta/aprovada` e a preparação do GET `200`. A execução parou antes das asserções sobre a lista recarregada. A existência de algum erro apenas registrado no servidor fica [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`, `app/core/observ.py:85`.

## 1. Alcance do diff

O POST Django salva a ausência e dispara o cartório síncrono. A fixture cria um colaborador novo e uma ausência aprovada, sem célula para o dia. `julgar_celula` consulta a célula e retorna antes de `julgar_colab`. O outro receiver registra `_depois` em `on_commit`. O smoke usa `TestCase` e deixa esse callback na fila, sem executá-lo. `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/ponto/services/ausencia.py:659`, `app/ponto/signals.py:97`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:2162`, `app/ponto/services/cartorio.py:2181`, `app/ponto/signals.py:277`, `app/ponto/signals.py:299`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301`.

| Mudança do diff | Roda no caminho do smoke? |
|---|---|
| `silencio_ausencia`: import local, guarda de perguntas e passagem de `agora` no fecho | **Não.** A chamada viria do callback pendente. `app/chamados/services/silencio_ausencia.py:59`, `app/chamados/services/silencio_ausencia.py:102`, `app/chamados/services/silencio_ausencia.py:105`, `app/ponto/signals.py:290`. |
| `chamados/signals`: filtro de chamados vivos com célula, emissão no nascimento com lastro e emissão na volta a vivos | **Não.** É `post_save` de `ChamadoColaborador`. O save da fixture é de `Ausencia`, e o cartório retorna antes de poder gravar um chamado. `app/chamados/signals.py:195`, `app/chamados/signals.py:202`, `app/chamados/signals.py:217`, `app/ponto/services/cartorio.py:2162`. |
| `detectar_ausencias`: `select_related`, dia forte, consulta de lastro para fecho e passagem de `agora`; guarda da cobertura e alteração de `_fechar_chamado` | **Não.** O cartório importa `Command`, mas retorna antes de instanciá-lo. Os trechos alterados pertencem ao `handle` e aos métodos que ele chama. `app/ponto/services/cartorio.py:2150`, `app/ponto/services/cartorio.py:2162`, `app/ponto/services/cartorio.py:2181`, `app/ponto/management/commands/detectar_ausencias.py:61`, `app/ponto/management/commands/detectar_ausencias.py:345`, `app/ponto/management/commands/detectar_ausencias.py:382`, `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/management/commands/detectar_ausencias.py:415`, `app/ponto/management/commands/detectar_ausencias.py:836`, `app/ponto/management/commands/detectar_ausencias.py:851`. |
| `ausencia`: `_campos_do_ato`, união dos campos no save e reordenação dos carimbos em `_decidir_no_ato` | **Não.** A edição salva diretamente. O rejulgamento por tipo retorna porque `aprovada` está fora de `ABERTAS`, e a edição segue sem chamar `decidir`. `app/ponto/services/ausencia.py:659`, `app/ponto/services/ausencia.py:674`, `app/ponto/services/ausencia.py:687`, `app/ponto/services/ausencia.py:912`, `app/ponto/services/ausencia.py:955`, `app/ponto/services/ausencia.py:989`, `app/ponto/services/ausencia.py:1077`, `app/ponto/services/ausencia.py:1087`, `app/ponto/services/ausencia.py:1102`. |
| `cartorio`: import de `conversas_csf_em_lote` no topo | **Sim, no carregamento do módulo.** O símbolo existe e o import só o disponibiliza. A primeira carga pode ter ocorrido no save inicial da fixture. O instante efetivo da carga no c36 fica [nao verificado]. `app/ponto/services/cartorio.py:39`, `app/ponto/supra_juiz.py:685`, `app/ponto/signals.py:100`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:105`. |
| `cartorio`: consulta de chamados por dia forte, FK, prefetch e opção `somente_vivos`; import local e fechos adiados com trava, guarda, `agora` e lastro | **Não.** O retorno por falta de célula antecede esses caminhos. `app/ponto/services/cartorio.py:132`, `app/ponto/services/cartorio.py:143`, `app/ponto/services/cartorio.py:989`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:1031`, `app/ponto/services/cartorio.py:2162`. |
| `cartorio`: cache das janelas, motivo do fim do turno, execução de CSF e classificador compartilhado; consulta, classificação e lavra do ramo `nunca_bateu` | **Não.** O corpo do julgamento fica fora do caminho da fixture. `app/ponto/services/cartorio.py:1162`, `app/ponto/services/cartorio.py:1188`, `app/ponto/services/cartorio.py:1197`, `app/ponto/services/cartorio.py:1235`, `app/ponto/services/cartorio.py:1274`, `app/ponto/services/cartorio.py:1333`, `app/ponto/services/cartorio.py:1361`, `app/ponto/services/cartorio.py:2162`. |
| `cartorio`: fila pós-lavra, import de lastro, classificação normal e reserva de candidatos; fechos por marco, remoção do fecho direto por códigos, restrição à ressurreição e deduplicação | **Não.** São mudanças do corpo do julgamento. `app/ponto/services/cartorio.py:1425`, `app/ponto/services/cartorio.py:1516`, `app/ponto/services/cartorio.py:1544`, `app/ponto/services/cartorio.py:1593`, `app/ponto/services/cartorio.py:1617`, `app/ponto/services/cartorio.py:1632`, `app/ponto/services/cartorio.py:1658`, `app/ponto/services/cartorio.py:1678`, `app/ponto/services/cartorio.py:1699`, `app/ponto/services/cartorio.py:1744`, `app/ponto/services/cartorio.py:1752`, `app/ponto/services/cartorio.py:1762`, `app/ponto/services/cartorio.py:2162`. |
| `cartorio`: carimbo de folga, E2 antes dos fechos, CSF pós-lavra e helper de reescrita da folga | **Não.** A fixture retorna antes da lavra. `app/ponto/services/cartorio.py:1960`, `app/ponto/services/cartorio.py:1985`, `app/ponto/services/cartorio.py:1988`, `app/ponto/services/cartorio.py:1997`, `app/ponto/services/cartorio.py:2205`, `app/ponto/services/cartorio.py:2162`. |

O Django prepara o POST e o HTML de depois antes de iniciar o Chromium. No clique, a sonda entrega o painel inicial e o `204` em memória. O JS chama `location.reload()` uma vez, e o driver serve o GET da URL esperada com o HTML já preparado. A lista e os chips medidos saem de tipo, status e efeito da ausência. No recorte `abona`, a falta sai da lista e a ausência da linha impede o GET de reabertura do painel. A ordem efetiva dos recursos auxiliares no c36 fica [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:68`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:154`, `app/templates/ponto/ausencias.html:214`, `app/templates/ponto/ausencias.html:261`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/smoke_feriado_chromium.js:83`, `app/ponto/views.py:2314`, `app/ponto/services/dia_decidido.py:511`.

## 2. Corrida, cura de origem e RED

O driver pausa todas as requisições e envia `Fetch.fulfillRequest` ou `Fetch.failRequest` com o `requestId` da pausa. Se um recurso auxiliar ainda pendente do documento anterior for cancelado pelo `location.reload()`, o Chromium pode rejeitar o comando referente àquele ID. Um candidato é o favicon da página inicial. O `requestId`, a URL, o comando e o motivo da invalidação no c36 ficam [nao verificado]. O POST do clique é respondido em memória. `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:110`, `app/templates/base.html:9`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:68`.

A corrida está entre dois emissores de `fim`. A medição `pronto:true` emite pela linha 56. A rejeição de qualquer interceptação cai no `.catch`, que chama `falha`, limpa todos os comandos pendentes e emite a última medição com `motivo`. O primeiro `fim` resolve o `once`. O c36 devolveu a foto antiga com `pronto:false`, que é o resultado esperado quando o erro ganha essa corrida. A URL já estava no histórico, e `recargaSolicitada` é marcada na pausa do GET, antes do aceite de `fulfillRequest`. A chegada desse GET no c36 fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:67`.

**Cura de origem.** Associar cada comando de interceptação à sessão, ao `requestId`, à URL, ao tipo de recurso e ao documento. Para `Invalid InterceptionId.` de um recurso auxiliar identificado como cancelado do documento anterior, retirar só aquela interceptação e continuar aguardando a medição. Se a identificação ainda estiver pendente, manter o erro associado ao ID até poder classificá-lo. O GET principal esperado precisa ter seu `fulfillRequest` aceito e produzir a medição do documento certo. Falhas desse GET e de outras requisições necessárias devem sair com o contexto do ID. Selecionar o resultado uma única vez. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:70`, `app/core/tests/smoke_feriado_chromium.js:83`.

**RED determinístico.** Usar um transporte CDP controlado para entregar a foto antiga, pausar um recurso auxiliar daquele documento e pausar o GET esperado da recarga. Manter pendente a confirmação do GET. Injetar `Invalid InterceptionId.` na resposta ao comando do recurso antigo, marcado como cancelado. Usar uma barreira que deixe o `.catch` rodar antes de liberar, em outra entrega, a confirmação do GET e o `smokeRegistra` com `pronto:true`. A barreira importa porque o `bindingCalled` é processado no laço síncrono do pipe e pode ganhar se os dois quadros chegarem na mesma entrega. Pelo código atual, a ordem forçada encerra com a foto antiga e `motivo`. Com a cura, deve devolver a medição pronta e satisfazer as asserções originais de `abona`. Repetir com a ordem inversa e usar a rejeição do próprio GET esperado como controle de falha real. Execução do RED [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`.

## 06/12 07:35 · sessao b62a05a1a704 · - · - · origem=Ronald (tmux)

Nenhum dos blocos que examinei roda no POST efetivo ou no GET recarregado. A mudança em `silencio_ausencia` depende do callback `_depois`, registrado pelo `post_save` via `on_commit`. Este smoke usa `TestCase` e chama o POST sem executar o callback. O gancho alterado em `chamados/signals.py` requer o save de um `ChamadoColaborador`. A fixture só cria usuário, empresa, colaborador e ausência aprovada, e o cartório retorna antes do julgamento por falta de célula. `app/ponto/signals.py:281`, `app/ponto/signals.py:290`, `app/ponto/signals.py:299`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:99`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301`, `app/chamados/services/silencio_ausencia.py:59`, `app/chamados/services/silencio_ausencia.py:102`, `app/chamados/services/silencio_ausencia.py:105`, `app/chamados/signals.py:195`, `app/chamados/signals.py:202`, `app/ponto/services/cartorio.py:2162`.

O cartório importa `Command`, mas as alterações na busca e nos fechos estão em `handle` e nos seus dois auxiliares. Para a ausência aprovada, editar chama o `save()` e o rejulgamento retorna pelo estado antes de `mudar_estado`. O ato `decidir` fica fora da rota. `app/ponto/services/cartorio.py:2150`, `app/ponto/management/commands/detectar_ausencias.py:61`, `app/ponto/management/commands/detectar_ausencias.py:345`, `app/ponto/management/commands/detectar_ausencias.py:382`, `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/management/commands/detectar_ausencias.py:415`, `app/ponto/management/commands/detectar_ausencias.py:836`, `app/ponto/management/commands/detectar_ausencias.py:851`, `app/ponto/services/ausencia.py:659`, `app/ponto/services/ausencia.py:674`, `app/ponto/services/ausencia.py:687`, `app/ponto/services/ausencia.py:912`, `app/ponto/services/ausencia.py:955`, `app/ponto/services/ausencia.py:989`, `app/ponto/services/ausencia.py:1078`, `app/ponto/services/ausencia.py:1102`.

A sonda já tinha obtido o `204`, o toast de sucesso, a falta aprovada persistida e a renderização do GET antes de iniciar o Chromium. O GET mede campos derivados da ausência e do catálogo. A navbar também pode contar chamados, por um caminho de leitura próprio, sem chamar os hunks examinados. O anexo c36 chegou à asserção de `motivo`, antes do HTML final. `app/core/tests/test_smoke_clique_ausencia_efeito.py:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/ponto/views.py:2314`, `app/ponto/views.py:2324`, `app/ponto/services/dia_decidido.py:511`, `app/templates/base.html:173`, `app/core/context_processors.py:59`, `app/core/context_processors.py:88`.

O erro de uma interceptação pendente entra numa continuação assíncrona, enquanto o `Runtime.bindingCalled` emite o resultado imediatamente. Um RED determinístico entrega o erro do ID comprovadamente cancelado da página anterior em um turno, espera a continuação do erro rodar e só então libera a medição da recarga. Pode usar o favicon como subrecurso acessório. O controle deve manter fatal o erro do `Document` ativo. A cura é vincular cada erro à interceptação e à navegação correspondente, encerrar só a operação cancelada antiga e preservar a medição corrente. A identidade do ID de c36 fica [nao verificado]. `app/templates/base.html:9`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:84`, `app/core/tests/smoke_feriado_chromium.js:113`.

## 06/12 07:34 · sessao 7552291bff6e · - · - · origem=Ronald (tmux)

A corrida está no driver. Um `Fetch.requestPaused` é respondido com `Fetch.fulfillRequest` ou `Fetch.failRequest` pelo `requestId` da pausa. Qualquer rejeição dessas operações durante a recarga chama `falha`, limpa todos os comandos pendentes e emite `fim` com a última medição e o erro. A medição pronta também emite `fim`, e o `once` aceita a primeira emissão. No c36, o resultado ainda era o da página antiga. O ID, a URL e o comando que falhou ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:48`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `falha_c36.txt:20`.

Um candidato é o `requestId` da pausa do favicon da página anterior, se a recarga cancelou a requisição antes de o Chromium aceitar o `fulfillRequest`. É uma hipótese [nao verificado]. O POST do clique é respondido em memória pela sonda. A URL já estava no histórico e a flag de recarga é marcada na pausa do documento, antes da confirmação do protocolo. `app/templates/base.html:9`, `app/templates/ponto/ausencias.html:272`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:66`, `app/core/tests/smoke_feriado_chromium.js:83`.

A cura proposta é vincular cada operação CDP à sessão, ao `requestId`, ao documento e à função da requisição. Para `Invalid InterceptionId.` confirmado em uma requisição cancelada ou superada do documento anterior, descartar só aquela operação e continuar aguardando a medição do documento atual. As falhas do GET necessário e erros de transporte seguem como diagnóstico. A saída terminal deve ser decidida uma vez, no ponto em que aceita a medida ou uma falha relevante. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:70`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/smoke_feriado_chromium.js:128`.

RED proposto [nao verificado]. Usar transporte CDP controlado para emitir uma pausa auxiliar da página antiga, iniciar o GET esperado e responder `Invalid InterceptionId.` à operação auxiliar. Drenar o callback do pipe e a rejeição da promessa por barreira de eventos antes de entregar o binding `pronto:true` da lista. No driver atual, o caminho da rejeição emite `fim` com a medida antiga. O driver corrigido deve preservar as asserções da lista recarregada. Fazer o controle que atribui o erro ao GET necessário para detectar supressão indiscriminada. `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184`.

## 06/12 07:34 · sessao 0fdb9e1f3ef0 · - · - · origem=Ronald (tmux)

O POST Django salva a ausência e chama `julgar_celula`. A fixture cria um colaborador e uma ausência aprovada, sem criar célula para o dia. O cartório retorna na consulta de `CelulaDia`, antes de `julgar_colab` e antes de instanciar o emissor. O import de `conversas_csf_em_lote` é alcançável no primeiro carregamento do módulo. As mudanças no julgamento, na lavra e nos fechos ficam depois do retorno. `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/ponto/services/ausencia.py:659`, `app/ponto/signals.py:97`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:39`, `app/ponto/services/cartorio.py:2162`, `app/ponto/services/cartorio.py:2181`.

O segundo receiver apenas registra o callback de chamados no `TestCase`, que não captura nem executa os callbacks. A guarda da ausência já aprovada impede `mudar_estado`. O import de `Command` precede a guarda de célula, mas os hunks do comando pertencem ao `handle` e aos dois auxiliares de fecho. `app/ponto/signals.py:277`, `app/ponto/signals.py:299`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:97`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/chamados/tests/test_pvmuda_carimbo_em_voo.py:17`, `app/ponto/services/ausencia.py:687`, `app/ponto/services/cartorio.py:2150`, `app/ponto/management/commands/detectar_ausencias.py:345`, `app/ponto/management/commands/detectar_ausencias.py:402`, `app/ponto/management/commands/detectar_ausencias.py:836`, `app/ponto/management/commands/detectar_ausencias.py:851`.

No c36, chegar à asserção de `motivo` implica que o POST retornou `204`, a ausência estava `falta/aprovada` e o GET Django retornou `200` antes de iniciar o Chromium. Uma exceção absorvida pelo cartório permanece [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/ponto/signals.py:100`, `app/core/observ.py:85`.

O RED determinístico entrega ao driver um erro de interceptação de recurso acessório cancelado do documento anterior, deixa a reação da promessa rodar, e só então entrega a medição pronta do documento esperado. O erro e a medição precisam chegar em entregas separadas do pipe, pois o laço processa todos os quadros de uma entrega antes da reação de `.catch`. O driver atual encerra com a medição antiga. A cura trata o erro na interceptação cancelada e conserva as validações para o GET de documento e recursos indispensáveis à medição. O ID efetivo do c36 permanece [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:43`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/templates/ponto/ausencias.html:272`.

_10887 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
