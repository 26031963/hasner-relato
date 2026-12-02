# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 19:44** · publicado em **02/12/2026 19:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 19:44 · sessao 65f50c5dbd59 · RAMO2-HERANCA-VAO · construtor · origem=Code

Cura c18 aplicada no diff da WT sobre `c41ef452d`. A entrega ficou sem commit pela vedação explícita a `git commit` no brief. [regras.py:471](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/regras.py:471)

No recorte sem banco, as duas lavras produziram `(4, 0, 0)` em 01/11 e `(0, 0, 4)` em 02/11. O controle da cauda que cruza a meia-noite conservou os 420 minutos no dia de origem. [test_feriado_um_juiz_porta.py:461](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:461) [test_feriado_um_juiz_porta.py:1281](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:1281)

Os códigos de retorno abaixo seguem a ordem **c17b / cura / mutante**. Medi os recortes em memória, os selos de fonte e o Ruff. A suíte Django e a persistência em banco ficam **[nao verificado]**. O comando local parou no import de `django.core`. [manage.py:11](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/manage.py:11) [nao verificado]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 | [regras.py:471](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/regras.py:471) | A lavra motor concentra `(4, 0, 4)` na véspera. [fechamento.py:1424](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/fechamento.py:1424) | Suprimir a publicação do dia do turno fechado em `dia_da_jornada`. | `1 / 0 / 1` |
| 2 | [alimentacao.py:353](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/alimentacao.py:353) | O oráculo concentra as mesmas horas na véspera. O RED também exige as duas datas na projeção. [test_ramo2_heranca_vao.py:82](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:82) | Suprimir a mesma gravação no mapa compartilhado. | `1 / 0 / 1` |
| 3 | [test_ramo2_heranca_vao.py:104](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:104) | Ruff acusa `B023` na captura de `feriado`. [test_contract_esmeril.py:22](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/tests/test_contract_esmeril.py:22) | Retirar `feriado=feriado` da `lambda`. | `1 / 0 / 1` |
| 4 | [juizes.py:909](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/juizes.py:909) | O selo encontra a impressão antiga ausente do espelho. [test_contract_juiz_tela.py:34](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/tests/test_contract_juiz_tela.py:34) | Restaurar a impressão `resultados_por_entrada[p.entrada] = p`. | `1 / 0 / 1` |
| 5 | [alimentacao.py:189](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/escala/alimentacao.py:189) · [fechamento.py:311](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/fechamento.py:311) | O censo conta um tomador em `fechamento.py`. `vinculo_do_dia` segue como decisor. [test_contract_juiz_escala.py:232](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/escala/tests/test_contract_juiz_escala.py:232) | Voltar a extrair `geradora` em `carregar_dono` e passá-la em `mais=`. | `1 / 0 / 1` |
| 7 | [pdf_espelho.py:290](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/relatorios/pdf_espelho.py:290) | O selo acusa ausência da lápide. [test_chave_sem_leitor_nao_volta.py:100](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:100) | Apagar o comentário `trab_feriado/trab_normal morrem`. | `1 / 0 / 1` |
| 8 | [test_ramo2_heranca_vao.py:464](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:464) | A geometria entrega 300 min e o PDF recebe `0.0` no lugar de 5 h. [test_ramo2_heranca_vao.py:519](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:519) | Trocar o `side_effect` que chama `somar_periodos` por `return_value=[]`. | `1 / 0 / 1` |
| 11 | [test_feriado_um_juiz_porta.py:1277](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:1277) | C2 calcula `(0, 0, 4)` e o decorador registra sucesso inesperado. | Repor `@unittest.expectedFailure` nesse caso. | `1 / 0 / 1` |

**FILA**

1. **Code e Opus verificador** — certificar a suíte, os motivos dos REDs e os mutantes, incluindo a lavra integral das duas versões. [test_feriado_um_juiz_porta.py:543](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:543) [nao verificado]
2. **Cópia de integração** — medir `LINHAS_REGISTRADAS` e regenerar MAPA/ARQUITETURA. [test_medida_turno_do_par.py:568](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/tests/test_medida_turno_do_par.py:568) [gerar_diagrama.py:921](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/management/commands/gerar_diagrama.py:921)

## 02/12 19:43 · sessao 6cb4d7d795d9 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 1

**#2 do c17 — O executor ainda aceita morte pelo motivo errado.** O c18 distingue as cinco falhas reproduzidas no anexo quando aparece a marca de preparo, a mensagem de recusa antecipada, o `Traceback` ou um rastro de falha diferente do controle. Espécie e classe ajudam a distinguir `OSError` de `RuntimeError`, mas duas falhas de mesma espécie e classe na mesma posição ficam iguais para o executor. A comparação usa apenas o campo `crash` e descarta o detalhe da exceção. [bin/tests/test_b3_solta_sozinho.sh:1265](/home/ronald/codex_ws/5bcea9bf3d8c4ac338838a98f3e3995acb47d0b0/bin/tests/test_b3_solta_sozinho.sh:1265) [bin/tests/test_b3_solta_sozinho.sh:1299](/home/ronald/codex_ws/5bcea9bf3d8c4ac338838a98f3e3995acb47d0b0/bin/tests/test_b3_solta_sozinho.sh:1299)

- **(a) `registros-da-foto-lida`.** Em memória, o mutante devolveu `0` com W gravada. A cópia intacta devolveu `0` com W ausente quando simulei falha na publicação final. Com as linhas `FALHA`, o executor recusou essa morte. Quando simulei também a perda da escrita na trilha, ele aceitou o passo 4. `trilha()` engole a exceção de escrita. `bin/disjuntor.py:209` `bin/disjuntor.py:388` `bin/disjuntor.py:1457` `bin/disjuntor.py:1477` `bin/tests/test_b3_solta_sozinho.sh:1148`
- **(b) `nova-incompleta`.** A falha de `_ag` deixa marca e `mensagem ilegivel` produz `antecipada`. Com a aprovação montada e um `git log --all` devolvendo `124` na prova da solta, a cópia intacta manteve X parada, devolveu `3` sem rastro de falha e foi aceita no passo 2, como o mutante. `bin/tests/test_b3_solta_sozinho.sh:72` `bin/tests/test_b3_solta_sozinho.sh:131` `bin/disjuntor.py:1131` `bin/disjuntor.py:1900` `bin/disjuntor.py:3649`
- **(c) `fase3-so-com-amarra`.** A entrada intercalada agora tem instrumentação. Após gravar W, simulei `SystemExit(1)` na decisão final. O `rc 1` sem `Traceback` ficou com `crash=` vazio e o executor aceitou o passo 4. Na outra entrada, `_pretool_oserror`, um `OSError` antes de gravar Y produziu o mesmo `crash` do `OSError` esperado do fork, que ocorre depois de gravar Y. O merge de Y caiu no passo 3 e o executor também aceitou essa morte. `bin/tests/test_b3_solta_sozinho.sh:375` `bin/tests/test_b3_solta_sozinho.sh:1042` `bin/tests/test_b3_solta_sozinho.sh:1269` `bin/disjuntor.py:1461` `bin/disjuntor.py:1552`

**Mordida.** Os três mutantes nomeados chegaram aos passos esperados, 4, 2 e 4, nas sondas em memória. O executor acusa sobrevivência quando o caso retorna `0`. O falso verde demonstrado foi contar uma falha alheia como morte. Execução integral do selo e resultado dos demais mutantes [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:1312` `bin/tests/test_b3_solta_sozinho.sh:1432` `bin/tests/test_b3_solta_sozinho.sh:1478` `bin/tests/test_b3_solta_sozinho.sh:1497`

**Quem lê o rastro.** O shim Python lê `stderr` e as linhas novas de `disjuntor.log`, depois grava `crash=` em `portas.log`. `_mutante` guarda o controle e lê esse campo por posição. O painel também lê `disjuntor.log`, mas seu contador `FALHA` só contabiliza `relato_negacao`. `bin/tests/test_b3_solta_sozinho.sh:1258` `bin/tests/test_b3_solta_sozinho.sh:1270` `bin/tests/test_b3_solta_sozinho.sh:1296` `bin/disjuntor.py:3248` `bin/disjuntor.py:3267` `bin/gerar_estado.py:297`

## 02/12 19:42 · sessao fb001ac33dad · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

1. **Veto de OOM no pouso vermelho — curado na origem.** Com `espera` efetivo não zero, a exigência de `oom=0` ficou restrita às rotas sem pouso. O pouso busca o log, confere a identidade do job e entrega as provas brutas ao certificador. Se o juiz devolve `1`, a repetição pela trava exige `FAILED`, `Ran` positivo e o SHA pedido. Sem essa prova, sai `71`. `bin/suite.sh:610–672`
2. **Selos anteriores — bloqueio mantido.** O selo de pouso passou a exigir que o juiz receba OOM ausente ou duplicado e que histórico ambíguo siga à VM quando falta medida. O selo de rota ainda exige uma ida à trava para as duas recusas `71` após aceite, que hoje terminam em infra. Também há âncoras removidas, como `recusa_com_imagem`. A régua aborta antes da suíte se esse selo falhar. `bin/tests/test_suite_pouso_na_pista.sh:487–498,559–562,609–624` · `bin/tests/test_suite_rota_pista.sh:327–339,379–380,407–408,430–446` · `bin/suite.sh:602–617` · `bin/regua.sh:138–145`

**RED e mutantes**

- **OOM vermelho.** Executei em memória a guarda c17, a guarda c16 do anexo e `veto_oom_vermelho`. OOM ausente, duplicado ou `1` passa pela guarda c17. A guarda c16 e o mutante saem `71` antes de `log`, exatamente onde o selo exige `nao buscou o log`. `bin/suite.sh:618–627` · `bin/tests/test_suite_pista_c16.sh:115–121,201–215,250–254,312–315`
- **Segundo escritor.** Nos três casos, `reescreve_recibo_vermelho` perde a linha vazia final. Confirmei a diferença de bytes em memória. O dublê rejeita no `cmp` com `2`, antes de chamar o juiz real. O RED pega essa mutação pela ausência de `rc do processo nao e 0`. Essa asserção também aceitaria outra falha que silenciasse o juiz. `bin/suite.sh:578–595` · `bin/tests/test_suite_pista_c16.sh:51–59,120,208–212,316–322`
- **Selo de rota sem mordida.** Mesmo entre as âncoras que ainda existem, `recusa_qualquer_71` sobrevive por leitura. Ele ignora a divergência entre SSH `255` e recibo `71`, mas a fixture segue sem `imagem=` e cai na próxima guarda com `71`. O caso usado pelo mutante aceita qualquer `ERRO-INFRA` para esse job. `bin/tests/test_suite_rota_pista.sh:72–74,276–285,368,424–425` · `bin/suite.sh:611–617`

**Quem escreve e quem lê**

- **Recibo.** O contrato atribui `espera` e `oom=` ao lançador remoto. Na cópia, `suite.sh` grava a resposta em `espera`, recorta em `espera.leitura` e publica `espera.job` por `mv`. A própria suíte relê o arquivo para a coleta e entrega o original ao certificador. O juiz copia a entrada uma vez para seu diretório privado e lê `id`, `sha`, `rc` e `oom` dessa cópia. Implementação e bytes do lançador em produção [nao verificado]. `bin/pista_certifica.sh:9–16,22–30,59–72` · `bin/suite.sh:559–595,656`
- **Log.** O teste de ambiente imprime `AMBIENTE job/sha/imagem_camadas/argv`, e o runner imprime os podados. A suíte grava o retorno de `pista3 log` e lê job, `Ran`, veredito e SHA. O certificador lê sua cópia privada para julgar camadas, identidade, rótulos e contagens. `app/core/tests/test_ambiente_do_run.py:50–56` · `app/core/runner_quarentena.py:86–90` · `bin/suite.sh:625–667` · `bin/pista_certifica.sh:26–49,66–72,79–104`
- **Campos e relógio.** Em `ROTA PISTA: fim`, `rc` vem de `erc` efetivo. No ramo vermelho, ele já foi conferido contra `rc=` do recibo. `certifica_rc` é do juiz, e `ROTA VM: fim` leva o código da rodada local. A frase do juiz «a suite do pouso roda na pista da VM» pode aparecer antes de um `71` quando falta prova de vermelho. A volta intermediária decide pelo código de saída. A estimativa usa a hora do `ping` e compara o dobro da espera com `2 * lim`. Um `rodando desde` posterior ao `ping` ainda pode inflar o restante. `bin/suite.sh:462–470,505–512,574–582,611–613,654–672,820–821` · `bin/pista_certifica.sh:106–112` · `bin/volta_intermediaria.sh:32–46`

Execução integral dos selos, `--red-base` e comportamento na pista real [nao verificado].

## 02/12 19:39 · sessao 88324d8998c0 · TURNO-ABERTO-CLASSE · leitura · origem=Code

O BO-719 usou a **hora prevista da saída** em `marcos_faltantes`. A `S` real prova que aquele turno fechou. Na ata, `hora` identifica o marco previsto e `luz` registra a hora batida. Para chamado sem marco nomeado, a porta é `renovar_contexto` com o `hf` do dia-turno, seguido de `julgar_celula`. Se o contexto já nomeia esse marco, basta `julgar_celula`. O cartório consulta todos os marcos nomeados antes de tirar a cobrança e pode entrar no ciclo de lavrar, retratar a pergunta e reconciliar o chamado. (`app/docs/RELATO.md:16842`, `app/docs/RELATO.md:16861`, `app/ponto/services/lastro.py:82`, `app/ponto/services/lastro.py:153`, `app/ponto/services/cartorio.py:730`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:1498`)

**Referência de 02/12 às 19:24:** `turno_aberto` / `saida_pendente` = emp2 `46 / 77`, emp3 `13 / 20`, emp4 `1 / 1`, total `158`. A referência vem do raspado. A reprodução em produção, os dez pares e o resultado do dry estão [nao verificado].

Os três scripts estão abaixo em texto. Para montar o S2, use a linha `ETAPA = 2`, o bloco S1 e o bloco S2, nessa ordem. Para montar o S3, use `ETAPA = 3`, S1, S2 e S3. Em ambos, preencha `ALVOS` com `{pk_do_chamado: pk_da_batida_s}` das linhas `LOTE` do S1. A composição deixa cada script em um único arquivo para o respectivo envelope. (`bin/sonda_leitura.sh:240`, `bin/sombra.sh:481`, `bin/sombra.sh:490`)

## S1 — `universo.py`

Rode pelo envelope de sonda de produção. `VIVOS` é o conjunto de estados do **chamado**. `pergunta_viva` julga a **pergunta**. O script mede as duas populações e usa o estado do chamado como filtro do lote. O emissor de `saida_pendente` grava também `categoria` e `modulo_origem` como `turno_aberto`, por isso o subtipo tem precedência na contagem. A definição exata da sonda das 19:24, inclusive a escolha de campos e o recuo do legado, está [nao verificado]. (`app/chamados/catalogo/motor.py:24`, `app/chamados/juizes.py:914`, `app/chamados/juizes.py:1502`, `app/chamados/services/fio.py:97`, `app/ponto/management/commands/processar_alertas_turno.py:335`, `bin/sonda_leitura.sh:54`)

O recorte abaixo usa `dia_do_fato`, a entrada declarada quando disponível e uma única entrada do pareador naquele dia no legado sem instante. A janela é `E < S ≤ E + 20 h`, no universo de `batidas_apuraveis`. Quando há várias saídas candidatas, prefere a que o pareador atribui àquela entrada. Se o pareador não confirmar nenhuma, conserva a primeira `S` candidata para mostrar a diferença entre proximidade e pareamento. As contagens `com_pg_viva`, `pareadas` e `EXCLUIDO` ajudam a localizar uma divergência. A causa de qualquer diferença real para 158 está [nao verificado]. (`app/chamados/juizes.py:89`, `app/chamados/reconciliador.py:118`, `app/ponto/turnos.py:1850`, `app/ponto/turnos.py:2005`, `app/ponto/turnos.py:2941`, `app/ponto/services/fechamento.py:1747`)

```python
from collections import Counter
from datetime import datetime, timedelta
from typing import NamedTuple
import logging

from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import ChamadoColaborador, PerguntaDisputa
from ponto.services.fechamento import competencia_do_fato
from ponto.turnos import batidas_apuraveis, turnos_do_colab

ETAPA = globals().get("ETAPA", 1)
TIPOS = ("turno_aberto", "saida_pendente")
ESPERADO = {(2, TIPOS[0]): 46, (2, TIPOS[1]): 77,
            (3, TIPOS[0]): 13, (3, TIPOS[1]): 20,
            (4, TIPOS[0]): 1, (4, TIPOS[1]): 1}
CLASSE = (Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
          | Q(subcategoria="saida_pendente"))
UM_DIA = timedelta(days=1)
VINTE_H = timedelta(hours=20)
CH = ChamadoColaborador
PG = PerguntaDisputa


class Fora(Exception):
    pass


class Linha(NamedTuple):
    ch: object
    dia: object
    entrada: object
    saida: object
    comp: tuple
    pareada: bool


def tipo(ch):
    campos = (ch.modulo_origem, ch.categoria, ch.subcategoria)
    return TIPOS[1] if TIPOS[1] in campos else TIPOS[0]


def hora(ts):
    return timezone.localtime(ts).strftime("%H:%M")


def comp_txt(comp):
    return f"{comp[0]:02d}/{comp[1]}"


def chamados():
    return CH.objects.select_related("colaborador__empresa", "celula")


def perguntas(ch_pk, incluir=()):
    return (PG.objects.filter(
        Q(chamado_destino_id=ch_pk)
        | Q(chamado_destino__isnull=True, disputa__chamado_id=ch_pk)
        | Q(pk__in=incluir))
        .select_related("disputa__colaborador__empresa", "chamado_destino", "celula")
        .prefetch_related("decisoes").order_by("pk"))


def turnos_janela(ch, dia):
    return turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)


def linha(ch, agora, saida_pk=None):
    if ch.status_local not in VIVOS:
        raise Fora("chamado_nao_vivo")
    dia = dia_do_fato(ch)
    if dia is None:
        raise Fora("dia_sem_ancora")
    turnos = turnos_janela(ch, dia)
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    raw = (ch.contexto_json or {}).get("entrada_timestamp")
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
        except (TypeError, ValueError):
            raise Fora("entrada_invalida") from None
        if timezone.is_naive(instante):
            raise Fora("entrada_sem_fuso")
        entradas = list(batidas.filter(tipo="E", timestamp=instante)[:2])
    else:
        ids = {t.entrada.pk for t in turnos if t.data_turno == dia and t.entrada}
        entradas = list(batidas.filter(tipo="E", pk__in=ids)[:2])
    if len(entradas) != 1:
        raise Fora("entrada_ausente_ou_ambigua")
    entrada = entradas[0]
    saidas = batidas.filter(tipo="S", timestamp__gt=entrada.timestamp,
                           timestamp__lte=min(agora, entrada.timestamp + VINTE_H))
    pares = {t.saida.pk for t in turnos
             if t.data_turno == dia and not t.aberto and t.entrada and t.saida
             and t.entrada.pk == entrada.pk}
    if saida_pk is None:
        saida = (saidas.filter(pk__in=pares).order_by("timestamp", "pk").first()
                 or saidas.order_by("timestamp", "pk").first())
    else:
        saida = saidas.filter(pk=saida_pk).first()
    if saida is None:
        raise Fora("sem_S_apuravel_em_20h" if saida_pk is None
                   else "S_do_recibo_fora_da_janela_ou_retratada")
    return Linha(ch, dia, entrada, saida, competencia_do_fato(ch.colaborador, dia),
                 saida.pk in pares)


def universo():
    agora = timezone.now()
    conta, excluidos = Counter(), Counter()
    print(f"SONDA em={timezone.localtime(agora).isoformat()}")
    for ch in chamados().filter(CLASSE, status_local__in=VIVOS).order_by("pk").iterator():
        grupo = (ch.colaborador.empresa_id, tipo(ch))
        conta[(*grupo, "vivos")] += 1
        try:
            item = linha(ch, agora)
        except Fora as exc:
            excluidos[(*grupo, str(exc))] += 1
            continue
        conta[(*grupo, "lote")] += 1
        conta[(*grupo, "pareadas")] += item.pareada
        conta[(*grupo, "com_pg_viva")] += any(
            pergunta_viva(p, agora=agora) for p in perguntas(ch.pk))
        print(f"LOTE ch={ch.pk} emp={grupo[0]} colab={ch.colaborador_id}"
              f" tipo={grupo[1]} dia={item.dia} entrada={hora(item.entrada.timestamp)}"
              f" saida={hora(item.saida.timestamp)} batida_s={item.saida.pk}"
              f" comp={comp_txt(item.comp)}")

    grupos = set(ESPERADO) | {(emp, tp) for emp, tp, _ in conta}
    total = 0
    for emp, tp in sorted(grupos):
        n = conta[emp, tp, "lote"]
        total += n
        ref = ESPERADO.get((emp, tp), 0)
        print(f"CONTA emp={emp} tipo={tp} vivos={conta[emp,tp,'vivos']} lote={n}"
              f" ref={ref} delta={n-ref:+d} pareadas={conta[emp,tp,'pareadas']}"
              f" com_pg_viva={conta[emp,tp,'com_pg_viva']}")
    for (emp, tp, motivo), n in sorted(excluidos.items()):
        print(f"EXCLUIDO emp={emp} tipo={tp} motivo={motivo} n={n}")
    print(f"TOTAL lote={total} ref=158 delta={total-158:+d}")


logging.disable(logging.CRITICAL)
if ETAPA == 1:
    universo()
```

## S2 — `amostra10.py`

A prova exige o mesmo `data_turno`, o PK exato da entrada e o PK exato da `S` no **mesmo objeto de turno fechado** retornado pelo pareador. A amostra percorre os estratos empresa × tipo em rodadas. A grade usa o vínculo do dia e o DNA da célula, com a virada de meia-noite na cadeia prevista. O script imprime os minutos corridos após `hf`. (`app/ponto/turnos.py:1850`, `app/ponto/turnos.py:2005`, `app/escala/alimentacao.py:289`, `app/escala/models.py:1109`, `app/escala/utils.py:330`, `app/escala/utils.py:353`, `app/ponto/janela_he.py:139`)

**L-097.** Minuto após `hf` passa pela regra de HE da empresa e pela decisão aplicável. A emenda RAMO2 preserva trabalhado e noturno no cenário que o código reconhece quando a saída atravessa a meia-noite de um turno cujo marco vinha antes dela. A cópia ainda aplica o recorte da janela nos demais ramos habilitados, conforme piso, teto e decisão. Feriado elegível tem o tratamento próprio do ciclo, e a trava de export lê a pendência e a configuração da empresa. `alem_min` na amostra é uma distância em minutos. A repercussão em rubrica vem do motor. (`app/docs/LEIS.md:115`, `app/ponto/janela_he.py:181`, `app/ponto/motor_calculo_v2.py:1635`, `app/ponto/motor_calculo_v2.py:1908`, `app/folha/porta_export.py:696`)

```python
from collections import defaultdict, deque

from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia
from escala.utils import cadeia_do_dia
from ponto.janela_he import minutos_apos_o_marco

ALVOS = globals().get("ALVOS", {})  # Preencha com {ch_pk: batida_s_pk} do S1.


def alvos():
    if not ALVOS:
        raise SystemExit("RECIBO_S1_VAZIO")
    por_pk = chamados().filter(CLASSE, pk__in=ALVOS).in_bulk()
    return [(pk, por_pk.get(pk), ALVOS[pk]) for pk in sorted(ALVOS)]


def prova(item):
    if not item.pareada:
        raise Fora("S_nao_pareada_a_E_no_dia_do_chamado")
    ch, dia = item.ch, item.dia
    cela = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=dia).first()
    if cela is None:
        raise Fora("sem_celula")
    vinculo = vinculo_do_dia_carregado(ch.colaborador_id, dia)
    if vinculo is None or cela.trabalha is not True:
        raise Fora("sem_grade_de_trabalho")
    mapa = {(ch.colaborador_id, dia): cela}
    cadeia = cadeia_do_dia(dia, vinculo.marcos_do_dia(dia, celulas=mapa),
                           vinculo.pausas_do_dia(dia, celulas=mapa))
    if not cadeia:
        raise Fora("sem_hi_hf")
    return cela, vinculo.pk, cadeia[0][1], cadeia[-1][1]


def amostra10():
    agora = timezone.now()
    grupos = defaultdict(deque)
    for pk, ch, s_pk in alvos():
        if ch is None:
            print(f"FORA ch={pk} batida_s={s_pk} motivo=ausente_ou_fora_da_classe")
            continue
        grupos[ch.colaborador.empresa_id, tipo(ch)].append((ch, s_pk))

    fila = deque(sorted(grupos))
    n = 0
    while fila and n < 10:
        emp, tp = chave = fila.popleft()
        ch, s_pk = grupos[chave].popleft()
        if grupos[chave]:
            fila.append(chave)
        try:
            item = linha(ch, agora, s_pk)
            cela, escala_pk, hi, hf = prova(item)
        except Fora as exc:
            print(f"FORA ch={ch.pk} emp={emp} batida_s={s_pk} motivo={exc}")
            continue
        n += 1
        e = timezone.localtime(item.entrada.timestamp)
        s = timezone.localtime(item.saida.timestamp)
        alem = max(0, minutos_apos_o_marco(s, hf))
        print(f"PAR ch={ch.pk} emp={emp} colab={ch.colaborador_id} tipo={tp}"
              f" dia_turno={item.dia} cel={cela.pk} escala={escala_pk}"
              f" batida_e={item.entrada.pk} entrada={e.isoformat()}"
              f" batida_s={item.saida.pk} saida={s.isoformat()}"
              f" hi={timezone.localtime(hi).isoformat()}"
              f" hf={timezone.localtime(hf).isoformat()} alem_min={alem:.2f}")
    print(f"AMOSTRA provados={n} alvo=10")


if ETAPA == 2:
    amostra10()
```

## S3 — `dry_lote.py`

Rode com `bash bin/sombra.sh --rodar logs/sombra/dry_lote.py turno_aberto_dry`. O script usa um savepoint por célula, agrupa os chamados que compartilham aquela lavra e termina com `raise Desfaz` no atomic externo. A recusa de uma célula devolve seu grupo ao estado anterior. O dry exige desfecho em `ENCERRADOS`, perguntas associadas sem vida e lastro do marco de saída. Registra o veredito final da célula, que pode ainda apontar outro fato. A conferência de escopo existe porque o cartório chama a retratação e o reconciliador de cluster com alcance por colaborador. (`bin/sombra.sh:483`, `app/config/settings/sombra.py:29`, `app/config/settings/sombra.py:47`, `app/chamados/catalogo/motor.py:30`, `app/chamados/juizes.py:1502`, `app/ponto/services/cartorio.py:1026`, `app/ponto/services/cartorio.py:1066`, `app/ponto/services/cartorio.py:1560`)

```python
import io
import re
from contextlib import redirect_stdout, redirect_stderr

from django.conf import settings
from django.db import connection, transaction

from chamados.catalogo.motor import ENCERRADOS
from chamados.services.contexto import renovar_contexto
from folha.export import conteudo_do_txt, montar_linhas_export
from folha.services.vigia_txt import diff_de_linhas
from ponto.models import Batida
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos

COMP_DIFF = (11, 2026)


class Desfaz(Exception):
    pass


def foto(tag, ch, dia, incluir=()):
    ch = chamados().get(pk=ch.pk)
    pg = list(perguntas(ch.pk, incluir=incluir))
    agora = timezone.now()
    vivas = {p.pk for p in pg if pergunta_viva(p, agora=agora)}
    cel = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=dia).first()
    ctx = ch.contexto_json or {}
    marcos = ctx.get("marcos_faltantes")
    horas = []
    for m in marcos if isinstance(marcos, list) else ():
        tp = m.get("tipo") if isinstance(m, dict) else None
        hh = m.get("hora") if isinstance(m, dict) else None
        horas.append(f"{tp}@{hh}" if tp in ("E", "S") and isinstance(hh, str)
                     and re.fullmatch(r"\d{2}:\d{2}", hh) else "?")
    print(f"{tag} CH ch={ch.pk} emp={ch.colaborador.empresa_id} colab={ch.colaborador_id}"
          f" dia={dia} status={ch.status_local} via={ch.via_encerramento or '-'}"
          f" resolvido_em={ch.resolvido_em} atualizado_em={ch.atualizado_em}"
          f" tem_chave={int('marcos_faltantes' in ctx)}"
          f" marcos_nulos={int(marcos is None)} marcos={','.join(horas) or '-'}")
    for p in pg:
        print(f"{tag} PG ch={ch.pk} pg={p.pk} disputa={p.disputa_id}"
              f" pai={p.disputa.chamado_id} dest={p.chamado_destino_id}"
              f" dia={p.data_evento} viva={int(p.pk in vivas)}"
              f" via={p.via_resolucao or '-'} materializada_em={p.materializada_em}"
              f" validada_em={p.validada_em}")
    if cel:
        print(f"{tag} CE ch={ch.pk} cel={cel.pk} dia={cel.data}"
              f" veredito={cel.veredito or '-'} via={cel.veredito_via or '-'}"
              f" julgada_em={cel.julgada_em} veredito_em={cel.veredito_em}")
    else:
        print(f"{tag} CE ch={ch.pk} cel=0")
    return ch, cel, pg, vivas


def estado_externo(colab_pk, cel_pk, ch_ids, pg_ids):
    return (
        list(Batida.objects.filter(colaborador_id=colab_pk).order_by("pk").values_list()),
        list(CH.objects.filter(colaborador_id=colab_pk).exclude(pk__in=ch_ids)
             .order_by("pk").values_list("pk", "atualizado_em", "status_local", "via_encerramento")),
        list(PG.objects.filter(disputa__colaborador_id=colab_pk).exclude(pk__in=pg_ids)
             .order_by("pk").values_list("pk", "chamado_destino_id", "materializada_em",
                                        "validada_em", "via_resolucao")),
        list(CelulaDia.objects.filter(colaborador_id=colab_pk).exclude(pk=cel_pk)
             .order_by("pk").values_list("pk", "julgada_em", "veredito_em", "ata")),
    )


def tentar(grupo):
    item, cela, _ = grupo[0]
    ce_pk, dia, colab = cela.pk, item.dia, item.ch.colaborador
    fotos = {l.ch.pk: foto("ANTES", l.ch, dia) for l, _, _ in grupo}
    pg_ids = {p.pk for _, _, ps, _ in fotos.values() for p in ps}
    pais = {p.disputa.chamado_id for _, _, ps, _ in fotos.values() for p in ps}
    ch_ids = set(fotos) | (pais - set(ALVOS))
    escopo = (colab.pk, ce_pk, ch_ids, pg_ids)
    antes_externo = estado_externo(*escopo)
    marcos = {}

    with transaction.atomic():
        com_dia = {c.pk for c in chamados_que_falam_de_batida(colab).get(dia.isoformat(), ())}
        agora = timezone.now()
        for l, _, hf in grupo:
            ch = fotos[l.ch.pk][0]
            if ch.pk not in com_dia:
                raise Fora("cartorio_nao_le_o_chamado_neste_dia")
            marco = {"tipo": "S", "hora": hora(hf)}
            marcos[ch.pk] = marco
            atuais = (ch.contexto_json or {}).get("marcos_faltantes")
            if not atuais:
                renovar_contexto(ch, marcos_faltantes=[marco])
            elif not isinstance(atuais, list) or not any(
                isinstance(m, dict) and m.get("tipo") == "S"
                and str(m.get("hora", ""))[:5] == marco["hora"] for m in atuais
            ):
                raise Fora("contexto_cobra_outro_marco")

        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            resultado = julgar_celula(colab, dia, agora=agora, apply_=True, forcar=True)

        depois = {pk: foto("DEPOIS", anterior[0], dia, [p.pk for p in anterior[2]])
                  for pk, anterior in fotos.items()}
        depois_externo = estado_externo(*escopo)
        if depois_externo[0] != antes_externo[0]:
            raise Fora("batida_mudou_na_tentativa")
        if depois_externo[1:] != antes_externo[1:]:
            raise Fora("efeito_fora_do_grupo")
        if not resultado or not resultado["julgadas"]:
            raise Fora("cartorio_nao_julgou")
        for l, _, _ in grupo:
            ch, ce, _, vivas = depois[l.ch.pk]
            marco = marcos[ch.pk]
            lampadas = ((ce.ata or {}).get("lampadas") or []) if ce else []
            luz = any(m.get("tipo") == "S" and m.get("hora") == marco["hora"]
                      and m.get("acesa") is True and m.get("luz") == hora(l.saida.timestamp)
                      for m in lampadas)
            if not luz or marcos_acesos(ch, ce) is not True:
                raise Fora(f"marco_sem_lastro_ch_{ch.pk}")
            if vivas:
                raise Fora(f"pergunta_segue_viva_ch_{ch.pk}")
            if ch.status_local not in ENCERRADOS:
                raise Fora(f"porta_deixou_chamado_{ch.status_local}_ch_{ch.pk}")


def foto_folha(empresa, colabs):
    mes, ano = COMP_DIFF
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        calculados = recalcular_fechamento_mes(
            mes, ano, empresa_id=empresa.pk, colaborador_ids=sorted(colabs),
            somente_leitura=True, retornar_objeto=True, propagar_falha=True)
        linhas, entram = montar_linhas_export(
            empresa, mes, ano, fechamentos=list(calculados.values()))
    return linhas, entram, set(calculados)


def diff11(escopo, antes, aceitos):
    for emp, (empresa, colabs) in sorted(escopo.items()):
        depois = foto_folha(empresa, colabs)
        velho, entra_antes, calc_antes = antes[emp]
        novo, entra_depois, calc_depois = depois
        por_matricula = {}
        for pk, c in colabs.items():
            codigo = (c.codigo_dominio or "").strip()
            if codigo:
                mat = codigo.zfill(10)
                if mat in por_matricula:
                    raise Fora("matricula_ambigua_no_diff")
                por_matricula[mat] = pk

[truncado em 20000 de 28526 caracteres]

## 02/12 19:37 · sessao 8182341df548 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

**C7 c10 — BLOQUEIA 1 corrigido na wt.** O I23 conta e amostra cada `PerguntaDisputa` uma vez, mesmo quando várias linhas da mesma pergunta satisfazem o filtro. A amostra agora mostra os PKs das perguntas. [auditar_invariantes_chamados.py:1125](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1125)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Dois `SILENCIO` adiantados na mesma pergunta | [teste:192](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:192) | Base retorna `2`, esperado `1` | Retorna `2` | Base `1`, cura `0`, mutante `1` | [nao verificado]
| `SILENCIO` histórico adiantado e carimbo atual adiantado | [teste:199](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:199) | Base retorna `2`, esperado `1` | Retorna `2` | Base `1`, cura `0`, mutante `1` | [nao verificado]
| Dois RED da c9 | [teste:175](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:175) | Ambos passam | Ambos passam | Cura `0` | [nao verificado]

O mutante entrega `_atos_i23.order_by('pk')` ao contador, retirando a seleção por PK de pergunta. Os RCs são da simulação em memória, com dublês para as consultas. Suíte Django e certificação [nao verificado]. [auditar_invariantes_chamados.py:1136](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1136) [nao verificado]

O delta fica na wt, conforme a vedação de `git commit` no brief. [nao verificado]

**FILA**

- Leituras de último ato e predicado de admin. [models.py:4868](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/models.py:4868), [models.py:4896](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/models.py:4896), [views_disputa_admin.py:38](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/views_disputa_admin.py:38)
- Efeito em folha do `ADMIN_DECIDIU` na competência 11 [nao verificado].

## 02/12 19:36 · sessao 73a396dced94 · PISTA3-NA-ESTEIRA · construtor · origem=Code

O pouso com `espera` igual a `0` ou diferente de `0` agora entrega o log e o mesmo arquivo de recibo bruto ao certificador. A guarda de OOM anterior ao log ficou restrita à rota sem pouso. Um vermelho remoto comprovado segue para uma repetição pela trava. [`bin/suite.sh:620`](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:620) [`bin/suite.sh:654`](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:654)

| Item | Sítio | RED observado | Mutante | RC do selo |
|---|---|---|---|---|
| A | `bin/suite.sh:620,656` e `bin/tests/test_suite_pista_c16.sh:201,251,312` | Na base `be171d723`, os três recibos com `espera=1` pararam antes do `log`: OOM ausente, duplicado e `oom=1`. A reescrita do recibo também impediu o diagnóstico do certificador. | Reaplica a exigência de `oom=0` ao pouso vermelho. Em separado, substitui o recibo bruto pelo texto normalizado antes de chamar o certificador. | c16 `0`, `--red-base` `0` |
| A | `bin/tests/test_suite_pouso_na_pista.sh:694,1130` | O vermelho remoto perdeu sua única repetição pela trava. | Substitui `_rota_vm` por `return "$jrc"`. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:487,1059,1080` | OOM ausente ou duplicado devolveu `71` em vez de chegar ao certificador e repetir pela VM, que devolve `7` na fixture. | Reintroduz `oom` nos campos comparados pelo coletor ou restaura o recibo guardado quando a releitura perde `oom=`. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:609,1092` | Cabeçalho, `inicio=` ou `fim=` repetido provocou pedido remoto indevido (`0`) ou infra (`71`). Descartar a única amostra leva à VM (`7`). | Lê o cabeçalho por `$1`, aceita a data repetida ou troca o descarte por `_rota_infra`. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:417,1035,1061,1103,1151` | Releituras perderam os bytes ou o status do recibo guardado, esconderam contradição, ou tomaram a imagem de outro job. | Sobrescrevem com leitura vazia, guardam sem `rc` efetivo zero, ignoram a publicação mais nova, confundem o `rc` do SSH com o efetivo, descartam a comparação de `sha` ou `rc`, ou leem fora do bloco isolado. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:730,1136` e `bin/tests/test_suite_rota_pista.sh:327,379,423` | A recusa incompleta após aceite pegou a trava, buscou log ou repetiu `espera`. Os casos de identidade e transporte também acusaram o aceite indevido de recibos. | Restaura `_rota_vm` no `71`, adianta `log`, retira o `break`, relaxa o cotejo do status SSH ou aceita ID, SHA ou recibo incompleto. O diff abaixo contém as substituições. | Rota `0` nos casos e mutantes do patch com Git dublado. Integral [nao verificado]. |

### Patch do selo protegido

Apliquei `git apply --check` ao texto com `rc 0`. O selo original referencia o certificador da lista fechada e cria um repositório com `git commit` na fixture. A execução parcial usou os casos e mutantes do patch com Git dublado. `bin/tests/test_suite_rota_pista.sh:35,143`

```diff
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -8,5 +8,4 @@
 # antes do aceite, recusa do certificador e vermelho remoto ficam no selo test_suite_pouso_na_pista.sh); o RECORTE de pouso, [nao verificado]
-# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel) e na
-# recusa sem execucao (71) a porta cai na VM pela trava com `ROTA VM: <motivo>`; DEPOIS do aceite nunca cai: o veredito
-# e o do job, e a falha de transporte e `ERRO-INFRA PISTA` (rc 71).
+# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite, vale a rota pela trava.
+# Depois do aceite no recorte e no pre-opus, vale o veredito do job. Recusa 71 sem recibo completo e infra.
 #
@@ -326,6 +325,6 @@
   /bin/grep -q '^ROTA ESTIMATIVA: ' "$a/out" || { echo "  fila cheia: o calculo da estimativa nao foi ao log"; ok=1; }
-  _caso_vm "$a" recusa 'recusa' 1 --dir "$c" --only appA || ok=1
+  _caso_infra_recusa "$a" || ok=1
   _caso_vermelho "$a" || ok=1
   _caso_cai "$a" || ok=1
-  _caso_infra "$a" recusa255 || ok=1
+  _caso_infra_recusa255 "$a" || ok=1
   _caso_infra_parcial "$a" || ok=1
@@ -338,3 +337,3 @@
   _caso_infra_ran0 "$a" || ok=1
-  _caso_vm_recusa_nua "$a" || ok=1
+  _caso_infra_recusa_nua "$a" || ok=1
   _caso_infra_recusa_nua_ran "$a" || ok=1
@@ -359,3 +358,3 @@
   _caso_rc "$a" curto_verm 1 || ok=1
-  _caso_rc "$a" recusa_img 71 || ok=1
+  _caso_rc_recusa_img "$a" || ok=1
   _caso_pouso "$a" || ok=1
@@ -367,3 +366,3 @@
 
-_caso_infra_recusa255() { _caso_infra "$1" recusa255; }
+_caso_infra_recusa255() { _caso_infra "$1" recusa255 'status do ssh (255) diverge do rc do recibo (71)'; }
 _caso_infra_parcial() { local ok=0; _caso_infra "$1" parcial 'recibo incompleto' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
@@ -372,3 +371,8 @@
 _caso_rc_curto() { _caso_rc "$1" curto 0; }
-_caso_rc_recusa_img() { _caso_rc "$1" recusa_img 71; }
+_caso_rc_recusa_img() {
+  local ok=0
+  _caso_rc "$1" recusa_img 71 || ok=1
+  _chamadas "$1" log 1 || ok=1
+  return "$ok"
+}
 # o log responde pelo recibo (suite.sh: 'o log nao e o do recibo') e o rc 0 se prova no log ('rc 0 sem prova no log') [nao verificado]
@@ -378,13 +382,20 @@
 _caso_infra_ran0() { _caso_infra "$1" ran0 'rc 0 sem prova no log'; }
-# 71 SEM cabecalho depois do aceite: so e recusa (VM) se nada rodou; com Ran ou com o recibo de outro job e ERRO-INFRA [nao verificado]
-_caso_vm_recusa_nua() { _caso_vm "$1" recusa_nua 'sem recibo nem Ran' 1 --dir "$1_copia" --only appA; }
-_caso_infra_recusa_nua_ran() { _caso_infra "$1" recusa_nua_ran 'espera sem o recibo'; }
-_caso_infra_recusa_outro_id() { _caso_infra "$1" recusa_outro_id 'espera sem o recibo'; }
-# o cabecalho e o do job pedido pelos DOIS campos (id e sha), cada um sozinho
+# Recusa 71 incompleta apos aceite encerra na espera.
+_caso_recusa_incompleta() {
+  local a="$1" modo="$2" motivo="$3" ok=0
+  _caso_infra "$a" "$modo" "$motivo" || ok=1
+  _chamadas "$a" espera 1 || ok=1
+  _chamadas "$a" log 0 || ok=1
+  return "$ok"
+}
+_caso_infra_recusa() { _caso_recusa_incompleta "$1" recusa 'recibo incompleto'; }
+_caso_infra_recusa_nua() { _caso_recusa_incompleta "$1" recusa_nua 'espera sem o recibo'; }
+_caso_infra_recusa_nua_ran() { _caso_recusa_incompleta "$1" recusa_nua_ran 'espera sem o recibo'; }
+_caso_infra_recusa_outro_id() { _caso_recusa_incompleta "$1" recusa_outro_id 'espera sem o recibo'; }
+# O cabecalho precisa do id e do sha pedidos.
 _caso_infra_outro_id() { local ok=0; _caso_infra "$1" outro_id 'espera sem o recibo' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
-_caso_infra_outro_sha() { _caso_infra "$1" outro_sha 'espera sem o recibo'; }
-# 71 que chegou ao ambiente (imagem=) ou a teste (Ran/veredito) nao e recusa: sem cabecalho ou com ele, e ERRO-INFRA [nao verificado]
-_caso_infra_recusa_nua_img() { _caso_infra "$1" recusa_nua_img 'espera sem o recibo'; }
-_caso_infra_recusa_nua_so_ran() { _caso_infra "$1" recusa_nua_so_ran 'espera sem o recibo'; }
-_caso_infra_recusa_nua_so_ver() { _caso_infra "$1" recusa_nua_so_ver 'espera sem o recibo'; }
+_caso_infra_outro_sha() { local ok=0; _caso_infra "$1" outro_sha 'espera sem o recibo' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
+_caso_infra_recusa_nua_img() { _caso_recusa_incompleta "$1" recusa_nua_img 'espera sem o recibo'; }
+_caso_infra_recusa_nua_so_ran() { _caso_recusa_incompleta "$1" recusa_nua_so_ran 'espera sem o recibo'; }
+_caso_infra_recusa_nua_so_ver() { _caso_recusa_incompleta "$1" recusa_nua_so_ver 'espera sem o recibo'; }
 _caso_infra_rc0_failed() { _caso_infra "$1" rc0_failed 'rc 0 sem prova no log'; }
@@ -395,4 +406,4 @@
 _caso_rc_pede_rc255() { _caso_rc "$1" pede_rc255 0; }
-_caso_infra_recusa_cab_ran() { local ok=0; _caso_infra "$1" recusa_cab_ran 'recibo incompleto' || ok=1; _chamadas "$1" espera 1 || ok=1; return $ok; }
-_caso_infra_recusa_cab_ver() { _caso_infra "$1" recusa_cab_ver 'recibo incompleto'; }
+_caso_infra_recusa_cab_ran() { _caso_recusa_incompleta "$1" recusa_cab_ran 'recibo incompleto'; }
+_caso_infra_recusa_cab_ver() { _caso_recusa_incompleta "$1" recusa_cab_ver 'recibo incompleto'; }
 # as tentativas: o recibo parcial se espera de novo, e o log que cai se pede de novo (3 vezes, depois ERRO-INFRA)
@@ -423,9 +434,11 @@
 _mutante foto_do_head "  if [ -z \"\$(/bin/grep -E '^[^!][^!] '" "  if true || [ -z \"\$(/bin/grep -E '^[^!][^!] '" _caso_foto 'o arquivo APAGADO segue na foto'
-_mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
-  "_caso_infra_recusa255" 'caiu na VM depois do aceite'
-# (o recibo parcial sem imagem= cai em DUAS guardas, completo e oom=0: o mutante oom_ignorado prova a segunda)
-_mutante veredito_de_outro_job '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro 'rc 0 (esperado 71)'
+_mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' \
+  '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
+  _caso_infra_recusa255 "o ERRO-INFRA nao nomeia 'status do ssh (255) diverge do rc do recibo (71)'"
+_mutante veredito_de_outro_job 'esp=$(_rp_recorta_recibo "$faixa" <<< "$resposta")' \
+  'esp=$(sed "1s/^id=[^ ]* sha=[^ ]*/id=$id sha=$sha/" <<< "$resposta")' _caso_infra_outro 'rc 0 (esperado 71)'
 _mutante oom_ignorado "-oE 'oom=[^ ]*')\" = oom=0 ]" "-oE 'oom=[^ ]*')\" != oom=X ]" _caso_infra_oom1 'rc 0 (esperado 71)'
 _mutante ran_so_do_recibo '{ [ -z "$ran_r" ] || [ "$ran_r" = "$ran_l" ]; }' '[ "$ran_r" = "$ran_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
-_mutante recusa_com_imagem '[ "$jrc" = 71 ] && [ -z "$completo" ] && [ -z "$ran_r" ]' '[ "$jrc" = 71 ] && [ -z "$ran_r" ]' \
+_mutante recusa_com_imagem '    completo=$(_rp_linhas_imagem <<< "$esp")' \
+  $'    completo=$(_rp_linhas_imagem <<< "$esp")\n    if [ "$erc" = 71 ] && [ -n "$completo" ]; then _rota_vm "recusa com imagem"; return; fi' \
   _caso_rc_recusa_img 'caiu na VM depois do aceite'
@@ -437,12 +450,16 @@
 _mutante rc0_com_ran0_no_log ' && [[ "$ran_l" =~ ^Ran\ [1-9] ]]' '' _caso_infra_ran0 'rc 0 (esperado 71)'
-_mutante recusa_nua_vira_infra '&& { _rota_vm "recusa sem execucao (job=$id: espera rc 71 sem recibo nem Ran)"; return; }' '&& :' \
-  _caso_vm_recusa_nua 'esperado 1 ida a trava, veio 0'
-_mutante recusa_nua_com_ran '[ -z "$ran_r$ver_r" ] && ' '' _caso_infra_recusa_nua_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_de_outro_id " && ! /bin/grep -q '^id=' <<< \"\$esp\"" '' _caso_infra_recusa_outro_id 'caiu na VM depois do aceite'
-_mutante id_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' _caso_infra_outro_id 'rc 0 (esperado 71)'
-_mutante sha_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=$id sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
-_mutante recusa_nua_com_imagem '[ -z "$ran_r$ver_r" ] && [ -z "$completo" ] && ' '[ -z "$ran_r$ver_r" ] && ' _caso_infra_recusa_nua_img 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_ran '[ -z "$ran_r" ] && [ -z "$ver_r" ] && { _rota_vm' '[ -z "$ver_r" ] && { _rota_vm' _caso_infra_recusa_cab_ran 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_veredito '[ -z "$ver_r" ] && { _rota_vm' '{ _rota_vm' _caso_infra_recusa_cab_ver 'caiu na VM depois do aceite'
-_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra' 'true || { _rota_infra' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+for recusa in recusa recusa_nua recusa_nua_ran recusa_outro_id recusa_nua_img recusa_cab_ran recusa_cab_ver recusa_nua_so_ran recusa_nua_so_ver; do
+  _mutante "recusa_apos_aceite_$recusa" '    [ "$erc" = 71 ] && break' \
+    '    [ "$erc" != 71 ] || { _rota_vm "recusa apos aceite"; return; }' \
+    "_caso_infra_$recusa" 'caiu na VM depois do aceite'
+done
+_mutante id_do_recibo_frouxo 'esp=$(_rp_recorta_recibo "$faixa" <<< "$resposta")' \
+  'esp=$(cat <<< "$resposta")' _caso_infra_outro_id 'rc 0 (esperado 71)'
+_mutante sha_do_recibo_frouxo '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=[^ ]+ rc=[0-9]+( |\$)"' \
+  _caso_infra_outro_sha 'rc 0 (esperado 71)'
+_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra "job=$id recibo incompleto' \
+  'true || { _rota_infra "job=$id recibo incompleto' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+_mutante log_apos_recusa_incompleta '    [ "$erc" = 71 ] && break' \
+  '    if [ "$erc" = 71 ]; then "${_RP_SSH[@]}" pista3 log "$id" 1000000; break; fi' \
+  _caso_infra_recusa 'log chamado 1 vez(es) (esperado 0)'
 _mutante veredito_so_do_recibo '{ [ -z "$ver_r" ] || [ "$ver_r" = "$ver_l" ]; }' '[ "$ver_r" = "$ver_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
@@ -453,6 +470,4 @@
 _mutante espera_sai_sem_cabecalho '{ [ -n "$cab" ] && [ -n "$completo" ]; } && break' '{ [ -n "$completo" ]; } && break' \
-  _caso_infra_outro_id 'espera chamado 1 vez(es) (esperado 3)'
+  _caso_infra_outro_sha 'espera chamado 1 vez(es) (esperado 3)'
 _mutante espera_71_sem_break '[ "$erc" = 71 ] && break' ':' _caso_infra_recusa_cab_ran 'espera chamado 3 vez(es) (esperado 1)'
-_mutante recusa_nua_ignora_ran '[ -z "$ran_r$ver_r" ]' '[ -z "$ver_r" ]' _caso_infra_recusa_nua_so_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_ignora_veredito '[ -z "$ran_r$ver_r" ]' '[ -z "$ran_r" ]' _caso_infra_recusa_nua_so_ver 'caiu na VM depois do aceite'
 _mutante rc0_com_qualquer_veredito '[[ "$ver_l" == OK* ]]' '[ -n "$ver_l" ]' _caso_infra_rc0_failed 'rc 0 (esperado 71)'
```

### FILA

- Aplicação do patch protegido e execução integral da rota pelo Code, seguidas da verificação do Opus. `bin/tests/test_suite_rota_pista.sh:35,143`
- Commit pendente pela proibição explícita de `git commit` nesta volta. `HEAD` conferido em `be171d7239d630538c772e9281a0bcdae15e02c7`.
- Pista real [nao verificado].

## 02/12 19:36 · sessao 6d11b9494024 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

APROVA

- **(a) Guarda de instantes fechada na origem.** `carimbar` monta um lote com a validação legada e o ato do corte. A guarda lê esse lote e `registrar` grava o mesmo lote, no mesmo `atomic` da projeção. No RED, a validação posterior e seu autor ficam preservados. Ao retirar só o legado da guarda, o resultado volta a `(0, 'par_ato_coluna')`. `app/chamados/models.py:3511–3543,3558–3560,4770–4772,4898–4905` · `app/chamados/tests/test_os6_relogio_memoria.py:222–248`
- **(b) Dia civil fechado na prova direta.** `_gravar_estado` põe `agora` em `_agora_do_fecho`, o receiver S143 o repassa, e o resolver fornece `hoje=_hoje(agora)` ao juiz existente. `_hoje` converte o instante para o dia local. Ao retirar só `hoje` da chamada, o RED detecta a consulta à máquina no dia 20 e um carimbo indevido no dia 21, com o corte fixo. Usar a data UTC também reprova. `app/chamados/models.py:309–314` · `app/chamados/signals.py:118–121` · `app/chamados/services/disputa_emissao.py:2032–2046,2122–2130` · `app/chamados/veredito_lavrado.py:95–104` · `app/chamados/juizes.py:643–650,841–852` · `app/chamados/tests/test_os6_relogio_memoria.py:250–260,295–305`

**Escritores e leitores do lote**

- `carimbar` escreve e limpa `_atos_do_carimbo`. A foto do legado lê `respondida_em`, `resposta_colab`, `validada_em` e `validada_por_id`. A porta de resposta escreve o instante e o texto, e as portas de validação e de carimbo escrevem o instante e o autor da validação. `registrar` persiste as linhas. A redução lê `ato`, `ato_em`, `ato_texto` e o efeito sobre a validação. A foto de ressuscitação lê o autor da linha, e a chave de estoque lê autor e motivo. `app/chamados/services/disputa_emissao.py:1531–1546` · `app/chamados/services/validacao.py:164–179` · `app/chamados/models.py:3511–3532,3558–3576,4535–4544,4578–4596,4619–4669,4898–4905,4948–4952`
- No caso do RED, muda o resultado da guarda de instantes. A presença segue `(True, True)` e a leitura composta devolve os mesmos valores no corte e na leitura corrente, usados por C6 e pela prova da lavra. `VistaNoHorizonte` também lê os pendentes e aplica `ato_em <= agora`. `app/chamados/models.py:4635–4649,4742–4772` · `app/chamados/juizes.py:1506–1511,1575–1596` · `app/chamados/veredito_lavrado.py:260–265` · `app/chamados/services/tarefa_do_dia.py:426–443`

Hash do commit, execução com ORM/PostgreSQL e efeito nos seis casos em produção [nao verificado]. [nao verificado]

## 02/12 19:35 · sessao aff76668e7bd · PISTA3-CHROMIUM-SAI · verificador · origem=Code

BLOQUEIA 3

1. **Documento servido.** O `normal` agora depende do corpo de `Fetch.fulfillRequest`. Mudar o script para `innerWidth - 1` publica `1365`, e restaurar o JSON fixo faz o RED receber `1366`. O RED de URL também morde pelo motivo certo. Sem a guarda de URL, `about:blank` com o loader esperado publica `999`. Sobrou um falso verde no `normal`. Envolver todo o corpo servido em `<!-- ... -->` ainda passa os dois testes, pois a regex extrai e executa o script dentro do comentário. Os smokes de feriado e ausência chamam o Chromium e julgam as medidas da página. [lançador:125](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:125) · [filho:133](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium_controlado.js:133) · [REDs:53](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:53) · [REDs:79](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:79) · [feriado:598](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598) · [ausência:148](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_clique_ausencia_efeito.py:148)
2. **Contexto e documento.** Os três REDs passam na c4 e recebem `999` quando se restaura a retenção ou a sobrescrita indevida do contexto que cada um cobre. O pareamento ainda aceita o primeiro contexto padrão do frame. Em memória, `frame autorizado → contexto concorrente → binding concorrente → contexto correto` publicou `999`. Na ordem `contexto correto → frame autorizado → binding correto`, a c4 descartou o contexto e terminou sem medição. [lançador:79](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:79) · [lançador:118](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:118) · [REDs:82](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:82)
3. **Recarga.** O cruzamento de IDs fechou. O RED recebe `1366` com a correlação e `999` quando qualquer pausa elegível passa a autorizar o GET. O atendimento ainda é marcado antes da resposta de `Fetch.fulfillRequest`. Com IDs iguais, entreguei em memória o binding seguido da rejeição do comando. Saiu `pronto: true`, `motivo: null`, código `0`, e a rejeição ficou no stderr. O filho dos REDs deixa o comando sem resposta, então o teste atual não acusa essa falha. [lançador:114](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:114) · [lançador:155](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:155) · [filho:179](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium_controlado.js:179) · [RED:109](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:109)

Executei os contrafactuais em memória com transporte simulado. Node nativo, ocorrência dessas ordens no Chromium real e verde na pista3 **[nao verificado]**. [nao verificado]

## 02/12 19:34 · sessao 2a0d0468dd54 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## 1. Universo e baldes

**O juiz do dia é `folha.export.motivos_retencao_celula(..., com_dias=True)`.** Ele chama `_dias_sem_decisao`, que devolve a data, o motivo, o veredito, a célula e os protestos. O fechamento usa esse mesmo juiz para gravar `motivos_espelho`, e a folha o usa para excluir por `furo_espelho`. `app/folha/export.py:1300`, `app/folha/export.py:1367`, `app/folha/export.py:1395`, `app/folha/export.py:1438`, `app/ponto/services/fechamento.py:1187`, `app/folha/export.py:1086`.

A sonda mede **os dias com retenção publicada pelo Retrato sobre o fechamento gravado**. Usa `dias_que_seguram` para `furo_espelho` e acrescenta as datas que `classificar_export` publica para `ferias_com_batida`. Confere `21/10–20/11` pelo juiz da janela de cada empresa. O gerador do TXT injeta fechamentos recalculados em memória, e os demais bloqueios de competência podem vir sem data. A igualdade do universo gravado com o do TXT da avaliação fica na pergunta 2. `app/folha/fora_da_folha.py:134`, `app/folha/export.py:478`, `app/folha/export.py:990`, `app/folha/retrato_folha.py:1215`, `app/ponto/janelas.py:54`, `app/folha/views.py:207`, `app/folha/views.py:215`.

**Precedência da medida: D → B → A → E → C.** A primeira prova conclusiva decide o dia. `?` é pergunta aberta, fora dos cinco baldes. A unidade é `(empresa, colab.pk, data)`. As letras internas de `fora_da_folha._grupo` são rótulos por pessoa e têm outro significado. `app/folha/fora_da_folha.py:48`, `app/folha/fora_da_folha.py:103`, `app/chamados/services/tarefa_do_dia.py:863`.

| Balde | Predicado sobre as funções reais |
|---|---|
| **D — rota errada** | O motivo diário projeta uma pendência inequívoca de cadastro ou ausência para o DP por `_destinos_publicados`, e `porta_da_tarefa` publica `porta_app` para o colaborador naquele mesmo dia. A sonda exige `espelho_indefinida`, um único protesto de cadastro entre os reconhecidos por `_alvos_indefinida` e destino publicado. Dias mistos exigem ligar a cobrança ao fato errado. `app/folha/portas_retencao.py:37`, `app/folha/portas_retencao.py:87`, `app/folha/portas_retencao.py:128`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/tarefa_do_dia.py:829`. |
| **B — decisão sem efeito reconhecido** | Para o fato que retém, `_pela_decisao` devolve `validada_sem_efeito` ou `efeito_sem_lampada`. A sonda só fecha B quando há um único marco vencido e apagado no dia cujo único protesto é `FURO_PARCIAL`. `materializacao_recusada` requer identificar a recusa e seu nexo com a retenção. `veredito_sem_lavra_vigente` abre pergunta. `app/chamados/services/tarefa_do_dia.py:145`, `app/chamados/services/tarefa_do_dia.py:178`, `app/chamados/services/tarefa_do_dia.py:485`, `app/ponto/supra_juiz.py:410`. |
| **A — porta administrativa com efeito** | A ação é alcançável para o administrador, o ato pertinente é aceito, e o mesmo juiz diário confirma que seu efeito elimina a retenção. Para Resolver dia, o POST chama `veredito_celula`, que pode recusar antes da lavra ou devolver erros. Na validação, o serviço pode devolver a decisão depois da tentativa de materializar. A oferta sozinha deixa A em aberto. `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/ponto/views.py:3521`, `app/ponto/services/veredito_celula.py:314`, `app/ponto/services/veredito_celula.py:348`, `app/chamados/services/validacao.py:828`, `app/folha/export.py:1409`. |
| **E — pendência real do colaborador ou DP** | O juiz exige resposta ao marco que retém e a publica no app, exige documento para esse fato, ou a retenção de cadastro tem destino DP publicado e a tarefa confirma ausência de cobrança ao colaborador. A sonda aplica os recortes de causa única descritos acima. Para cadastro sem turno, `pauta_cadastro_existente` responde se houve encaminhamento ao DP. `app/chamados/services/tarefa_do_dia.py:191`, `app/chamados/services/tarefa_do_dia.py:324`, `app/chamados/services/tarefa_do_dia.py:802`, `app/folha/portas_retencao.py:37`, `app/chamados/services/fabrica_da_celula.py:317`. |
| **C — sem porta** | `porta_da_tarefa` devolve `None` e `_destinos_publicados` fica vazio para a causa do dia, depois de testar a oferta do calendário. Um envelope `nao_sei` sem rota mantém a pergunta aberta. O Retrato também pode publicar destino causal quando a tarefa não oferece ação. `app/chamados/services/tarefa_do_dia.py:756`, `app/chamados/services/tarefa_do_dia.py:863`, `app/folha/portas_retencao.py:128`, `app/folha/retrato_folha.py:1025`. |

## 2. Sonda Django shell

Cole o bloco em um **shell já iniciado**, no schema da fotografia e com conexão de leitura. O perfil `saas` padrão configura log em arquivo no arranque. A sonda reaproveita o guardião SQL do diff E3, instala-o em todos os aliases e lê o PK de `sistema` para a tranca em lote. Usa uma carga de tarefa por empresa. `app/manage.py:9`, `app/config/settings/saas.py:83`, `app/config/settings/saas.py:118`, `app/config/settings/saas.py:137`, `app/chamados/management/commands/diff_e3_sombra.py:30`, `app/chamados/management/commands/diff_e3_sombra.py:109`, `app/chamados/services/tarefa_do_dia.py:879`.

A consulta plural do calendário usa a opção existente `NAO_PERGUNTADO` para pular a geometria que chama o motor. A oferta continua lendo o status D4 e a pergunta viva respondida. Uma falha da geometria no caminho completo poderia deixar a oferta desconhecida na tela. A sonda usa a variante para localizar o veto e mantém uma oferta positiva sem prova de efeito em `?`. Validei a sintaxe e cinco ramos em memória. Execução com Django e dados da avaliação **[nao verificado]**. `app/colaboradores/services/calendario.py:125`, `app/colaboradores/services/calendario.py:188`, `app/colaboradores/services/calendario.py:509`, `app/colaboradores/services/calendario.py:600`, `app/colaboradores/services/calendario.py:644`, `app/colaboradores/services/calendario.py:817`, `app/ponto/services/espelho.py:1225`.

```python
import sys

BYTECODE_ANTES = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime
from unittest.mock import patch

EMPRESAS = (2, 3, 4)
JANELA = (date(2026, 10, 21), date(2026, 11, 20))
AGORA = datetime.fromisoformat("2026-12-02T19:30:00-03:00")
INDEFINIDO, SEM_OBRA = "?", "-"
E4B = "E4B-SCA-25"

CADASTRO = {
    "PREVISTO_COM_DIA_INDEFINIDO", "FASE_NAO_DECLARADA_COM_PREVISTO",
    "PARCIAL_SEM_PERIODO",
}
EFEITOS_B = {
    "validada_sem_efeito": "app/chamados/services/tarefa_do_dia.py:185",
    "efeito_sem_lampada": "app/chamados/services/tarefa_do_dia.py:187",
}
DOCUMENTO_E = {
    "ausencia_aguarda_documento": "app/chamados/services/tarefa_do_dia.py:327",
    "absorcao_aguarda_documento": "app/chamados/services/tarefa_do_dia.py:197",
}


def balde(d, tarefa, porta, telas, resolver_vetado, sca25):
    fio = (porta or {}).get("fio")
    rota = (porta or {}).get("rota")
    protestos = set(d["protestos"])
    cadastro = (d["motivo"] == "espelho_indefinida" and len(protestos) == 1
                and protestos <= CADASTRO and bool(telas))
    if cadastro and fio == "colab" and rota == "porta_app":
        return "D", "app/folha/portas_retencao.py:37", "RESIDUO"

    faltam = [i for i in tarefa["instancias"]
              if i["lampada"] is False and i["vencido"] is True]
    furo_parcial = (d["motivo"] in ("espelho_furo", "espelho_cobrado")
                    and protestos == {"FURO_PARCIAL"} and len(faltam) == 1)
    if furo_parcial and not tarefa["nao_sei"]:
        marco = faltam[0]
        razao = marco["razao"]
        if marco["pergunta_id"] is not None and razao in EFEITOS_B:
            return "B", EFEITOS_B[razao], INDEFINIDO
        if (rota == "porta_app" and any(a["acao"] == "responder"
                                       and a["de"] == "colaborador"
                                       for a in marco["acoes"])):
            return "E", "app/chamados/services/tarefa_do_dia.py:802", SEM_OBRA
        if razao in DOCUMENTO_E:
            return "E", DOCUMENTO_E[razao], SEM_OBRA

    if cadastro and porta is None:
        return "E", "app/folha/portas_retencao.py:37", SEM_OBRA
    if porta is None and not telas:
        donas = [o for o, cobre in ((E4B, sca25), ("RESOLVER", resolver_vetado)) if cobre]
        if len(donas) == 1:
            causa = ("app/ponto/services/lastro.py:153" if sca25
                     else "app/colaboradores/services/calendario.py:511")
            return "C", causa, donas[0]
        return "C", "app/chamados/services/tarefa_do_dia.py:873", INDEFINIDO
    return INDEFINIDO, "app/chamados/services/tarefa_do_dia.py:863", INDEFINIDO


def ler():
    from django.contrib.auth import get_user_model
    from django.core.management.base import CommandError
    from django.db import connections
    from django.utils import timezone

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.juizes import dia_do_fato, tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import ChamadoColaborador
    from chamados.services.painel import qs_na_fila
    from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa
    from colaboradores.models import Empresa
    from colaboradores.services import calendario
    from folha.fora_da_folha import dias_que_seguram
    from folha.portas_retencao import _acao_publicada, _destinos_publicados
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.services.lastro import marcos_acesos

    vetados, recusadas = set(), []
    contexto_real = calendario.contexto_calendario

    def contexto_sem_motor(colab, parametros, *, agora):
        ctx = contexto_real(colab, parametros, agora=agora,
                            datas_em_aberto=calendario.NAO_PERGUNTADO)
        hoje = timezone.localdate(agora)
        inicio, _ = janela_atual(hoje, colab.empresa)
        for dia in ctx["dias"]:
            data = dia["data"]
            if (dia["resolver_dia_oferecido"] is False
                    and not dia["pode_ultimo_recurso"]
                    and calendario._pode_ultimo_recurso(data, inicio)
                    and calendario.resolver_dia_oferecido(
                        dict(dia, pode_ultimo_recurso=True), hoje)):
                vetados.add((colab.pk, data))
        return ctx

    def select(execute, sql, params, many, context):
        try:
            if re.search(r"\b(FOR\s+(KEY\s+)?SHARE|PG_ADVISORY_UNLOCK\w*)\b", sql, re.I):
                raise CommandError("SQL bloqueado")
            return somente_leitura(execute, sql, params, many, context)
        except CommandError:
            recusadas.append(True)
            raise

    linhas = {}
    with ExitStack() as stack:
        for alias in connections:
            stack.enter_context(connections[alias].execute_wrapper(select))
        sistema = (get_user_model().objects.filter(username="sistema")
                   .values_list("pk", flat=True).first())
        if sistema is None:
            raise RuntimeError("sistema ausente")
        stack.enter_context(tranca_em_lote(sistema_pk=sistema))
        stack.enter_context(patch.object(calendario, "contexto_calendario", contexto_sem_motor))

        empresas = Empresa.objects.in_bulk(EMPRESAS)
        hoje = timezone.localdate(AGORA)
        for emp in EMPRESAS:
            empresa = empresas[emp]
            ini, fim = janela_fechamento(11, 2026, empresa)
            if (ini, fim) != JANELA:
                raise ValueError("janela divergente")
            universo = dias_que_seguram(empresa, 11, 2026, hoje=hoje)
            for item in universo["itens"]:
                for dia in item.get("dias_ferias_com_batida", ()):
                    linhas[emp, item["colaborador_id"], dia] = (
                        INDEFINIDO, "app/folha/export.py:990", INDEFINIDO)

            dias = {(cid, d["data"]): d for cid, (_, retidos) in universo["dias"].items()
                    for d in retidos}
            if not dias:
                continue
            ids = {cid for cid, _ in dias}
            carga = carga_da_tarefa([universo["colabs"][cid] for cid in sorted(ids)], ini, fim, AGORA)
            ids_sca = {cid for (cid, _), d in dias.items()
                       if d["motivo"] == "espelho_cobranca_indevida"}
            cobrancas = defaultdict(list)
            if ids_sca:
                base = ChamadoColaborador.objects.filter(
                    colaborador_id__in=ids_sca, modulo_origem__in=FURO_MODULES,
                ).select_related("celula")
                for ch in qs_na_fila(_base=base, agora=AGORA):
                    chave = (ch.colaborador_id, dia_do_fato(ch, fortes=True))
                    if chave in dias:
                        cobrancas[chave].append(ch)

            for (cid, data), d in dias.items():
                colab = universo["colabs"][cid]
                tarefa = carga.tarefa(colab, data)
                porta = porta_da_tarefa(tarefa)
                telas = _destinos_publicados(colab, d, carga, _acao_publicada(porta))
                cel = carga.celula(cid, data)
                sca25 = (d["motivo"] == "espelho_cobranca_indevida"
                         and set(d["protestos"]) == {"COBRANCA_SEM_FURO"}
                         and cel is not None and cel.pk == d["celula_id"]
                         and len(cobrancas[cid, data]) == 1
                         and marcos_acesos(cobrancas[cid, data][0], cel) is True)
                chave = emp, cid, data
                if chave in linhas:
                    raise ValueError("duplicidade de fonte")
                linhas[chave] = balde(d, tarefa, porta, telas, (cid, data) in vetados, sca25)
        if recusadas:
            raise RuntimeError("SQL bloqueado na dependencia")
    return linhas


def sonda():
    anterior = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        linhas = ler()
    except Exception:
        print("SONDA_INTERROMPIDA [nao verificado]")
        return
    finally:
        sys.dont_write_bytecode = BYTECODE_ANTES
        logging.disable(anterior)

    empresas, obras = Counter(), Counter()
    for (emp, cid, dia), (b, causa, obra) in sorted(linhas.items()):
        print(f"DIA emp={emp} colab={cid} data={dia} balde={b} causa={causa} obra={obra}")
        empresas[emp, b] += 1
        if b in ("B", "C", "D"):
            obras[obra] += 1
    print("EMP A B C D E PERGUNTAS TOTAL")
    for emp in EMPRESAS:
        ns = [empresas[emp, b] for b in "ABCDE?"]
        print(emp, *ns, sum(ns))
    print("OBRA DIAS_BCD")
    for obra in ("OS6", "TURNO-ABERTO-CLASSE", E4B, "RESOLVER", "RAMO2-HERANCA-VAO",
                 "E4C-F5-82-FALTA", "RESIDUO", INDEFINIDO):
        print(obra, obras[obra])


sonda()
```

`PERGUNTAS` fecha a soma dos dias com `balde=?`. Na tabela de obras, `?` é dono ainda indeterminado de um B/C/D já classificado. `RESIDUO` é a causa demonstrada fora das seis obras. A sonda atribui automaticamente só os recortes estreitos de E4B, RESOLVER e cadastro puro cobrado do colaborador. A coluna A conta provas de efeito, que a leitura de uma única fotografia não fornece. `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:863`, `app/folha/portas_retencao.py:37`, `app/docs/BACKLOG.md:2077`, `app/docs/BACKLOG.md:2435`, `app/ponto/services/veredito_celula.py:348`.

## 3. Obra dona de B/C/D

| Obra | Quando cobre o dia e qual é o limite |
|---|---|
| **OS6** | Falha demonstrada no **consumidor** de `EventoCelula`, no trecho de rejunção, retratação, orfandade ou baixa que mantém o dia preso, dentro do corte reduzido. CSF e relógio do ato têm outro encaminhamento. A ausência de evento antigo é insuficiente, pois o consumidor expurga processados. `app/docs/BACKLOG.md:2095`, `app/docs/PROMPTS.md:3348`, `app/chamados/reconciliador.py:1513`, `app/chamados/reconciliador.py:1547`, `app/chamados/reconciliador.py:1564`. |
| **TURNO-ABERTO-CLASSE** | Saída apurável do **mesmo episódio**, posterior à varredura, que superou a premissa do chamado e deixou a retenção. `_veredito_premissa` e `turno_do_chamado_aberto` julgam a premissa. Para atribuir a classe, ainda é preciso provar a saída e sua cronologia. A fronteira com o RED da OS6 e o legado sem marco nomeado está registrada como questão. `app/chamados/reconciliador.py:118`, `app/chamados/reconciliador.py:248`, `app/docs/PROMPTS.md:3346`, `app/docs/PROMPTS.md:3347`, `app/docs/RELATO.md:76`. |
| **E4B-SCA-25** | Cobrança indevida ainda na fila, com os marcos **daquele chamado** acesos. A sonda exige `COBRANCA_SEM_FURO` como único protesto e uma única cobrança candidata do dia com `marcos_acesos(...) is True`. A guarda de `_absolvido_pela_celula` explica um caminho de sobrevivência. Identificar o ramo que ocorreu exige testemunho do caso. `app/docs/BACKLOG.md:2435`, `app/chamados/services/painel.py:158`, `app/ponto/services/lastro.py:153`, `app/chamados/reconciliador.py:1140`. |
| **RESOLVER** | A ação pertinente fica bloqueada pela pergunta aberta, ou o ato humano deixa pendente justamente o que deveria liquidar. A sonda identifica o veto pela pergunta **viva e respondida** usando o campo do calendário e o próprio `resolver_dia_oferecido` para confirmar que as demais condições oferecem a ação. Um link genérico para o calendário, sozinho, deixa o nexo em aberto. `app/colaboradores/services/calendario.py:97`, `app/colaboradores/services/calendario.py:117`, `app/colaboradores/services/calendario.py:491`, `app/docs/BACKLOG.md:2077`, `app/docs/PROMPTS.md:3337`. |
| **RAMO2-HERANCA-VAO** | Só quando a atribuição de período à jornada errada na herança do vão causa a retenção. A obra trata a atribuição de períodos, minutos e rubricas. A presença de 12×36, virada ou turno aberto, por si, deixa o nexo em aberto. `app/docs/BACKLOG.md:2241`, `app/docs/PROMPTS.md:3328`, `app/docs/PROMPTS.md:3341`, `app/ponto/motor_calculo_v2.py:3134`. |
| **E4C-F5-82-FALTA** | Divergência demonstrada entre a ação publicada no cartão e a porta, corrida GET→POST ou eleição divergente de disputa na API. `validar_pergunta` confere o cartão esperado sob trava. O endpoint do app também marca leitura, por isso a sonda usa os leitores de tarefa e deixa a divergência do endpoint como pergunta. `app/docs/BACKLOG.md:2122`, `app/docs/BACKLOG.md:2249`, `app/chamados/services/fio.py:588`, `app/chamados/services/validacao.py:724`, `app/chamados/services/validacao.py:762`, `app/api/views.py:1016`, `app/api/views.py:1042`. |
| **RESIDUO** | A causa está demonstrada e fica fora dos escopos acima. No recorte automático de D, o próprio juiz da tarefa publica cobrança ao colaborador sobre um dia cuja causa única é cadastro e cujo destino é do DP. A evidência aponta para o encaminhamento da causa na origem. `app/folha/portas_retencao.py:37`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/fabrica_da_celula.py:199`, `app/docs/BACKLOG.md:2247`. |

### Rótulos H01–H07

A busca encontrou `H06-FALTA-PELA-GRADE`, sobre minutos de falta, `TRAVA-H03-TRILHA-POR-BLOQUEIO`, sobre auditoria de travas, e uma referência a triagem `H-02`. A equivalência desses rótulos com os do pedido, e a localização de `H01`, `H04`, `H05` e `H07` com o sentido do laudo, ficam **[nao verificado]**. O repositório registra os dois anexos da auditoria como ausentes e aponta para uma tabela em `logs/`. `app/chamados/services/materializacao.py:1056`, `app/docs/BACKLOG.md:1994`, `app/docs/BACKLOG.md:3101`, `app/docs/PROMPTS.md:1861`, `app/docs/RELATO.md:1011`, `app/docs/RELATO.md:14167`.

### Perguntas numeradas

1. **Qual é a fotografia raspada dos dias às 19:30?** `JUIZES.md` fornece endereços de funções. Linhas `DIA`, totais por empresa×balde, totais por obra e a identidade Git da cópia ficam **[nao verificado]**. Passar `agora=19:30` a uma base posterior ainda deixa ata, cadastro, ausência e status do chamado no estado da base lida. `

[truncado em 20000 de 21953 caracteres]

## 02/12 19:33 · sessao b2197ff262f3 · TURNO-ABERTO-CLASSE · censo · origem=Code

# TURNO-ABERTO-CLASSE — dossiê antes do construtor

**A saída pode fechar o par e ainda deixar a cobrança viva.** A cópia tem um caminho para resolver esse descompasso quando o chamado nomeia o marco e a ata acende a lâmpada correspondente. Para o legado sem marco nomeado, o RELATO registra o ciclo do 36403: o próprio chamado entra como protesto, a célula lavra `cobranca_indevida`, a pergunta fica viva e a porta recusa fechar o chamado. `app/ponto/services/cartorio.py:1498`, `app/ponto/services/cartorio.py:1019`, `app/chamados/juizes.py:1554`, `app/chamados/models.py:429`, `app/docs/RELATO.md:76`.

**Base da leitura.** A medição fornecida de 02/12 às 19:24 registra **158** retidos com saída batida, **98** nascidos depois da C20 e quatro novos IDs, **42733, 42724, 42706 e 42697**. O BACKLOG registra uma sonda anterior de **160** com S não retratada. A equivalência dos seletores, o motivo de retenção de cada linha, a execução com ORM/PostgreSQL e o hash Git da cópia `bae40f73a11276c010837ae459975b8af974e839` ficam **[nao verificado]**. `app/docs/BACKLOG.md:2096`.

## Mapa curto

| Pergunta | Quem responde hoje na cópia |
|---|---|
| **Há turno aberto vivo agora?** | `ponto/turnos.py::turno_aberto_de`, registrado em `core/juizes.py`. A geometria vem de `parear_turnos`. A presença expira depois do fim previsto + 4 h, quando há fim previsto. `app/core/juizes.py:219`, `app/ponto/turnos.py:2013`, `app/ponto/turnos.py:2037`, `app/ponto/turnos.py:2320`. |
| **O turno deste chamado ainda está aberto?** | `_veredito_premissa` entrega o fato ao catálogo. `turno_do_chamado_aberto` procura `TurnoMaterializado` com entrada e sem saída em D−1/D, com veto se todos os candidatos forem posicionalmente completos. Seleciona pela entrada declarada, ou pelo dia quando a entrada não foi declarada. Sem dia apurável, a consulta é global para o colaborador. `app/chamados/reconciliador.py:83`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:162`, `app/chamados/reconciliador.py:265`. |
| **A pergunta, o chamado e a folha soltam?** | O **C6** (`pergunta_viva`) lê o ato, a resposta, o marco e a célula. `ChamadoColaborador.reconciliar()` consulta o motor e os gates de premissa, conversa do pai e pergunta viva. O **C7** fecha a disputa sem pergunta viva nem resposta sem veredito. A folha lê `classificar_export`, que expõe tanto a trava de aprovação `turno_aberto` do fechamento quanto a retenção do espelho pela célula. `app/core/juizes.py:298`, `app/chamados/juizes.py:1502`, `app/chamados/models.py:683`, `app/chamados/models.py:2038`, `app/folha/export.py:938`, `app/folha/export.py:1086`. |

**Por que bater S pode não fechar.** Primeiro, a S precisa ser a saída **daquela entrada** pela geometria. Uma S de intervalo ou de outro turno não prova essa saída. Mesmo com o par fechado, a rota de premissa morta chama `reconciliar()` **antes** do resolvedor S143. Se o C6 ainda deixa uma pergunta viva sem destino elegível para reaponte, o fechamento para antes do S143. Uma recusa normal pode resultar em zero retratações e evento baixado, pois a cópia mantém pendência por falha registrada ou adiamento. `app/chamados/juizes.py:426`, `app/ponto/services/triagem_batida.py:550`, `app/chamados/reconciliador.py:602`, `app/chamados/models.py:429`, `app/chamados/reconciliador.py:1612`, `app/chamados/reconciliador.py:1548`.

**Quanto se usa pela função real.** `retratar_premissa_morta_colab` percorre os chamados `VIVOS` do colaborador, em ordem de PK, e só tenta escrever depois de `_veredito_premissa`. Entra pelo pós-save de batida e pelo consumidor do outbox, agendado a cada minuto. O consumidor lê lotes de até **500 eventos**, agrupa por colaborador, tem teto de **45 s** por execução e tira da fila de pendentes eventos com **5 tentativas**. `reconciliar_chamados --alarme` consulta a premissa e a porta em leitura a cada **15 min**. Frequência efetiva, vazão e contagem por motivo em produção **[nao verificado]**. `app/ponto/signals.py:211`, `app/chamados/reconciliador.py:1352`, `app/chamados/reconciliador.py:1464`, `app/chamados/reconciliador.py:1601`, `app/config/crons.py:394`, `app/chamados/management/commands/reconciliar_chamados.py:64`.

## Censo fechado do caminho da retenção na cópia

| Estado | Escritores e portas | Leitores e gatilhos |
|---|---|---|
| **Batida e par materializado** | `registrar_batida`, `anotar`, `retratar_batida` e `restaurar_batida` escrevem o insumo. `recompute_turnos` é o escritor de `TurnoMaterializado`: troca o recorte em um `atomic` e emite pela entrada que deixou de estar aberta, se existe célula. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:255`, `app/ponto/registro_batida.py:287`, `app/ponto/registro_batida.py:305`, `app/core/portas.py:118`, `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:86`. | Receivers de batida acordam núcleo, cartório e reconciliador. Leitores do par na cobrança: reconciliador, alertas normal/avançado e auditoria A4. A saída da jornada também é lida pelo lastro da pergunta e pelo F4 da batida web. `app/ponto/signals.py:34`, `app/ponto/signals.py:136`, `app/ponto/signals.py:211`, `app/chamados/reconciliador.py:83`, `app/ponto/management/commands/processar_alertas_turno.py:76`, `app/ponto/management/commands/processar_alertas_avancados.py:58`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1400`, `app/chamados/juizes.py:426`, `app/ponto/services/triagem_batida.py:522`. |
| **Chamado vivo ou encerrado** | Nascimento por `abrir`/`criar`: alerta normal, 24h, retroativo, bloqueio web e emissão de disputa. Fecho pela porta `reconciliar` → `_gravar_estado`. Entram por ela o cartório, a retratação S128, o alerta de turno, o F4 web e a Defesa 1 do pai. O reparo S141 usa `retratar_com_motivo` e pode chamar o resolvedor cercado se a transição não ocorreu. `app/ponto/management/commands/processar_alertas_turno.py:335`, `app/ponto/management/commands/processar_alertas_avancados.py:121`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151`, `app/ponto/views.py:294`, `app/chamados/services/disputa_emissao.py:648`, `app/chamados/models.py:661`, `app/ponto/services/cartorio.py:1034`, `app/chamados/reconciliador.py:602`, `app/ponto/management/commands/processar_alertas_turno.py:203`, `app/ponto/services/triagem_batida.py:589`, `app/chamados/signals.py:20`, `app/ponto/management/commands/reconciliar_fantasmas.py:281`. | Motor `VIVOS`/`COBRANCA`, cartório (`vivos`, `_com_fio`, `_protesta`), vigia de premissa, S143 no encerramento e worklist do DP. `app/chamados/catalogo/motor.py:19`, `app/ponto/services/cartorio.py:1423`, `app/ponto/services/cartorio.py:1498`, `app/chamados/management/commands/reconciliar_chamados.py:64`, `app/chamados/signals.py:91`, `app/ponto/worklist.py:30`. |
| **Pergunta, disputa e recusa** | E2 carimba `celula_absolveu`; o ramo de órfãs carimba pela lâmpada ou tenta `sem_turno_aberto` com as guardas do C6. S143/S128 resolve pelo fato e S144 tenta carimbar pendentes ao fechar a disputa. `PerguntaDisputa.carimbar` confere C6, par ato/coluna e veto antes de `DecisaoPergunta.registrar`; reaponte passa pelo `fio`. `DisputaSupervisao.fechar` é a porta do C7. `app/chamados/reconciliador.py:696`, `app/chamados/reconciliador.py:1236`, `app/chamados/reconciliador.py:1775`, `app/chamados/services/disputa_emissao.py:1991`, `app/chamados/services/materializacao.py:2333`, `app/chamados/models.py:3502`, `app/chamados/models.py:452`, `app/chamados/models.py:2046`. | C6, gates do chamado e da disputa, cartório, app, vigia e tarefa do dia. Para a **recusa da retratação**, `retencao_da_retratacao` lê irmã respondida sem consumo e justificativa alheia no ato aplicável. `retratar_com_motivo` também lê a cerca K6. `registrar_retencao` grava a trilha por chamado/item; vigia, justificativa e auditoria leem o predicado ou a trilha. `app/chamados/juizes.py:1502`, `app/chamados/models.py:429`, `app/chamados/models.py:2038`, `app/chamados/services/pergunta_no_app.py:45`, `app/chamados/services/tarefa_do_dia.py`, `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:466`, `app/chamados/reconciliador.py:588`, `app/chamados/management/commands/reconciliar_chamados.py:79`, `app/ponto/services/justificativa.py:344`, `app/chamados/management/commands/auditar_invariantes_chamados.py:115`. |
| **Célula, outbox e folha** | Cartório julga e usa `lavrar_veredito`/`salvar_e_emitir`. Há uma porta de INSERT do `EventoCelula`, chamada por lavra/edição, nascimento de chamado de turno, recompute, mudança de pergunta, prazo e semeadura. O consumidor escreve baixa, tentativa/erro e expurgo. O serviço de fechamento grava `turnos_abertos` e `motivos_espelho`. `app/ponto/portas/celula.py:873`, `app/ponto/portas/celula.py:981`, `app/ponto/portas/celula.py:1069`, `app/chamados/reconciliador.py:1548`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1187`. | O consumidor relê estado atual, rejunta, passa por E2, absolvição e premissa, depois órfãs, lastro e fábrica. Vigia lê pendentes, mortos e ausência de evento. DP lê ata pela worklist. Folha lê a retenção pelo export e publica os dias e a porta do fio em `fora_da_folha`. Espelho, calendário, API e PDF também publicam aberto pela geometria. `app/chamados/reconciliador.py:1389`, `app/chamados/reconciliador.py:1513`, `app/chamados/services/fabrica_da_celula.py:288`, `app/ponto/worklist.py:7`, `app/folha/export.py:1300`, `app/folha/fora_da_folha.py:124`, `app/folha/fora_da_folha.py:282`, `app/ponto/services/espelho.py:443`, `app/colaboradores/services/calendario.py:612`, `app/api/views.py:1512`, `app/relatorios/pdf_espelho.py:619`. |

## Leis herdadas e contrato de entrada

- **Célula soberana, L-020.** O vínculo gerador e o DNA congelado dão dia e marcos. A ata diz o que aconteceu. A correção de cadastro no passado usa a porta de regeneração com trilha. **Teto temporal, L-073.** Comparar instante ou exigir fato encerrado, inclusive na virada da meia-noite. `CLAUDE.md:152`, `CLAUDE.md:173`, `CLAUDE.md:192`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:100`.
- **Universo, L-025.** `batidas_apuraveis` exclui retratadas, inclui pendentes de DP e aceita limites de instante inclusivos. `turnos_do_colab` aplica a exclusão de retratadas no carregamento da janela com dois dias antes e um depois; a saída pertence ao dia-turno que o par identifica. `app/docs/LEIS.md:76`, `CLAUDE.md:162`, `app/ponto/turnos.py:1834`, `app/ponto/turnos.py:1867`, `app/ponto/turnos.py:2941`.
- **L-099 e L-114.** Divergência comprovada entre leitores do mesmo fato é `ESTRUTURA`. Cadastro errado e batida furada vão para a lista com dono. A bateria é a prova da regra, o DIFF mede impacto e a sonda mede a classe. **L-121/L-113.** Reconstituir pela porta, com DIFF e reversão no recorte aplicável, consultando a guarda da competência e preservando a versão anterior do TXT se houver substituição. `app/docs/LEIS.md:122`, `app/docs/LEIS.md:142`, `app/docs/LEIS.md:154`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `CLAUDE.md:479`.
- **Fonte, unidade e universo da sonda.** Partir dos chamados `VIVOS` cuja classe do catálogo é `FATO_TURNO_ABERTO`. São `turno_aberto`, `turno_aberto_24h`, `entrada_bloqueada_turno_aberto` e `disputa_supervisao/orfao_14h`. O agregador manual de mesmo rótulo responde por filhos vivos. Contar chamado por PK para confrontar a sonda, guardar a identidade **empresa/colaborador/dia-turno/entrada** para deduplicar fatos e publicar à parte dia-colab e colaborador para a folha. A data de nascimento serve para estratificar antes/depois da **C20-JUIZ-3**, registrada em 05/11, e o dia do fato serve para recortar a competência. `app/chamados/catalogo/premissa.py:43`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:1344`, `app/ponto/janelas.py:54`, `app/docs/BACKLOG.md:2159`.
- **Exclusões e escala.** Da prova de saída, excluir S retratada, posterior ao corte, de pausa ou de outro par. Dia/entrada sem identificação suficiente fica como sem prova. Da aplicação automática, preservar resposta sem veredito, justificativa alheia quando aplicável, tranca e cerca K6. Carregar por empresa e em lote por colaborador/dia usando a geometria e os juízes existentes. Vazão e custo na pilha da batida **[nao verificado]**. `app/ponto/turnos.py:2941`, `CLAUDE.md:192`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:785`, `app/chamados/reconciliador.py:592`, `app/docs/PLANO-PADROES.md:15`.

**Padrão nomeado:** **Transactional Outbox** para entregar a mudança do fato, **Single Writer Principle** para o estado e o carimbo, e **Projection Rebuild (CQRS)** para o passivo. O corte do outbox põe o INSERT na porta e no mesmo `atomic` da lavra. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:17`, `app/docs/GLOSSARIO.md:24`, `app/docs/CORTES.md:494`, `app/docs/PLANO-PADROES.md:28`.

## Matriz de transições — REDs descritos

| Caso | Cadastro e batidas para a fixture | Resposta da regra antes do código |
|---|---|---|
| **36403 — legado sem marco nomeado** | `col719`, dia **01/11**, célula **138912**, pergunta **52689**, saída **143572**. O RELATO registra que o chamado é pré-C20 e sem marco nomeado. DNA, entrada, horas, pausa, estado da resposta e ordem dos instantes **[nao verificado]**. `app/docs/PROMPTS.md:3342`, `app/docs/RELATO.md:76`. | Reproduzir primeiro o vermelho: `_protesta` conserva a cobrança sem marco, E2 pula a célula acusadora e o C6 segura a pergunta. Para o aceite, dado o fechamento provado **da mesma entrada** e resolvida a pergunta de lei 1, a cobrança de saída deixa de protestar, a pergunta encerra pela porta e a célula é relavrada. Assertar que um furo independente continua visível. `app/ponto/services/cartorio.py:1498`, `app/ponto/services/lastro.py:153`, `app/chamados/reconciliador.py:740`, `app/chamados/juizes.py:1554`, `app/docs/PROMPTS.md:3346`. |
| **42148 — pós-C20, marco S nomeado** | O RELATO confirma o marco nomeado e registra verde em memória na OS6 reduzida. Capturar célula/DNA, entrada, saída, horário do marco, ata anterior e depois da saída e eventual resposta. Os valores e a prova em PostgreSQL **[nao verificado]**. `app/docs/RELATO.md:76`, `app/docs/RELATO.md:16912`. | No corte sem saída, a pergunta continua exigível quando vencida. Depois que a saída apurável do par acende o **S cobrado**, a respectiva cobrança deixa de protestar, E2 pode carimbar, o chamado encerra e a célula é rejulgada. A disputa só fecha se C7 liberar. Reentrega do evento confirma o mesmo estado sem novo carimbo. `app/ponto/services/cartorio.py:1498`, `app/ponto/services/cartorio.py:1019`, `app/chamados/reconciliador.py:696`, `app/chamados/models.py:2038`. |
| **42697 — amostra de 02/12** | Escolhido por ser o **menor PK** dos quatro, seguindo o desempate por PK do laço real de premissa para uma seleção reproduzível. Cadastro, empresa, dia-turno, marcos, entrada, saída, pergunta e evento **[nao verificado]**. `app/chamados/reconciliador.py:1607`. | Reproduzir **nascimento → varredura → saída → consumo/rejulgamento** com os instantes reais. Se a saída apurável fechar a entrada cobrada e as guardas permitirem, desaparece a retenção por aquela saída. Se a S for de outro par, intervalo, futura no corte ou houver veto, assertar a recusa específica e a trilha cabível. O dado fornecido ainda não determina qual ramo 42697 exercita **[nao verificado]**. `app/ponto/nucleo.py:57`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:588`, `CLAUDE.md:192`, `app/docs/PROMPTS.md:3346`. |

## Arquivos candidatos × obras em voo

- **Sobreposição direta com a OS6:** `app/chamados/reconciliador.py::consumir_eventos_celula`. É o ponto compartilhado de ordem E2 → absolvição → premissa → baixa. A ordem registrada põe a OS6 reduzida antes desta obra. Repetir os REDs sobre a árvore do pouso da OS6 antes de escolher o delta da classe. `app/chamados/reconciliador.py:1464`, `app/chamados/reconciliador.py:1513`, `app/docs/PROMPTS.md:3348`, `app/docs/PROMPTS.md:3349`.
- **Sobreposição pelo fecho síncrono:** `app/chamados/models.py` (gate/carimbo), `app/chamados/juizes.py` (C6/lastro), `app/chamados/services/disputa_emissao.py` (S143), `app/chamados/services/materializacao.py` (S144) e `app/ponto/turnos.py` (prova do par). O anexo `r.md` atribui à r4 correções no S144, no teto, nas irmãs e na trilha K6, e aponta dois resíduos em S143: par ato/coluna com validação legada posterior e fallback dependente do dia da máquina. A cópia registra o despacho da r4; seu diff integrado e pouso **[nao verificado]**. `app/docs/RELATO.md:21`, `app/chamados/models.py:3502`, `app/chamados/juizes.py:715`, `app/chamados/services/disputa_emissao.py:2118`, `app/chamados/services/materializacao.py:2361`, `app/ponto/turnos.py:1850`.
- **Outros cruzamentos:** `app/ponto/services/cartorio.py` é o sítio do protesto do 36403 e cruza a composição CSF enviada à **E4C-F1-B2b** e o relógio do ato enviado à **E4C**. `app/chamados/reconciliador.py` também consta na interseção registrada com **E4B-SCA-25**. Se o delta alcançar `app/ponto/turnos.py` ou a projeção de dias abertos, conferir o encaixe com **RAMO2-HERANCA-VAO** e **RAZAO-DA-SOBRA**. A lista final de arquivos editados depende dos REDs e da lei do legado **[nao verificado]**. `app/docs/RELATO.md:74`, `app/docs/RELATO.md:76`, `app/docs/RELATO.md:16592`, `app/docs/BACKLOG.md:2097`, `app/docs/BACKLOG.md:2098`, `app/docs/PROMPTS.md:3349`.

## Roteiro pós-pouso [nao verificado]

1. **Sonda em leitura.** Fixar a árvore e o corte. Por chamado, publicar par e saída, lâmpada e protesto, C6, `reconciliaria()`, recusa específica, evento e competência. Contar os estágios **S encontrada → mesma entrada fechada → pergunta liberada → chamado encerrado → célula/folha atualizadas**. Assim se distingue evento ausente, evento baixado sem resolução e recusa legítima. O vigia existente dá a contraprova de premissa morta e porta recusada. `app/chamados/management/commands/reconciliar_chamados.py:64`, `app/chamados/reconciliador.py:1548`, `app/chamados/models.py:677`, `app/docs/BACKLOG.md:2096`.
2. **Amostra de 10 `com_saida`.** Conferir os três REDs e completar a amostra com sete PKs da sonda, cobrindo legado e pós-C20, marco nomeado e sem marco, e virada de dia se houver. Conferir saída e entrada do par, ata, pergunta, motivo e destino na folha. A composição efetiva dos dez **[nao verificado]**. `app/docs/PROMPTS.md:3346`, `app/ponto/turnos.py:1834`, `app/chamados/reconciliador.py:140`, `app/folha/fora_da_folha.py:134`.
3. **Dry → DIFF 11/2026 → apply pela porta.** Recortar os elegíveis por `janela_fechamento(11, 2026, empresa)` do **dia do fato**. `julgar_celula(..., apply_=False/True, forcar=True)` dá o recorte por célula; `processar_cartorio --forcar` abrange todo o passado da empresa. Para o DIFF de dinheiro, comparar o gravado com `recalcular_fechamento_mes(..., somente_leitura=True)` na sombra antes do apply. O CLI sem `--apply` só fotografa o gravado. Publicar DIFF por empresa/colaborador/rubrica e reversão, aplicar o lote nominal pela porta e repetir sonda, `dias_que_seguram` e `classificar_export`. `app/ponto/janelas.py:54`, `app/ponto/services/cartorio.py:2078`, `app/ponto/management/commands/processar_cartorio.py:25`, `app/ponto/management/commands/processar_cartorio.py:49`, `app/ponto/services/fechamento.py:529`, `app/ponto/management/commands/recalcular_fechamento.py:117`, `app/docs/BACKLOG.md:2096`.
4. **Lista ao DP.** Entregar empresa, `colNN`, dia-turno, IDs, decisão da porta, motivo do resíduo, dono L-099 e antes/depois onde houve efeito na folha. Conferir o critério documentado `com_saida=0` junto da lista de exceções da sonda. `worklist_dp` serve de conferência de lâmpadas e cobre o subconjunto `MODULOS_ALVO` do S141. `app/docs/BACKLOG.md:2096`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:156`, `app/ponto/worklist.py:30`, `app/ponto/management/commands/reconciliar_fantasmas.py:46`.

## Perguntas de lei

1. **Legado sem marco nomeado.** Se a geometria prova 

[truncado em 20000 de 21135 caracteres]

## 02/12 19:33 · sessao 09d1fcbba976 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

**Sim para acordar a sessão, com uma condição:** o Claude Code documenta a retomada por `asyncRewake` e por conclusão de trabalho em background. A chegada de um `.rc` externo a `logs/` ainda precisa ser detectada por um processo da ACORDA. Uma inscrição nativa do Claude Code para esse evento é **[nao documentado]**. `hooks.md:4211`, `changelog.md:13996`, `bin/disjuntor.py:2149`.

## 1. O que o anexo diz

| Mecanismo | Literal do anexo |
|---|---|
| **`asyncRewake`** | **Command hook fields:** “If `true`, runs in the background and wakes Claude on exit code 2.” A mesma entrada diz que o lembrete usa `stderr`, ou `stdout` se `stderr` estiver vazio. **Run hooks in the background → Limitations:** “Exception: an `asyncRewake` hook that exits with code 2 wakes Claude immediately even when the session is idle.” `hooks.md:408`, `hooks.md:4211`. |
| **`async: true`** | **Run hooks in the background → Limitations:** “Hook output is delivered on the next conversation turn. If the session is idle, the response waits until the next user interaction.” Em **Configure an async hook:** “Claude Code still enforces `timeout` on a hook you run with `asyncRewake`.” Exigir os dois campos juntos é **[nao documentado]**. `hooks.md:4211`. |
| **Bash em background** | **Changed:** “Agents and bash commands can run asynchronously and send messages to wake up the main agent”. Outra entrada registra que as tarefas “already notify on completion”. A entrada sobre `run_in_background` dá o limite de **30 min por padrão, 2 h no máximo** e diz “Claude is notified when one is stopped”. `changelog.md:13996`, `changelog.md:10470`, `changelog.md:5150`. |
| **Monitor** | A correção de VS Code diz “Fixed the chat showing no notice when a background command, agent, workflow or monitor finished while Claude was idle”. Isso documenta o aviso no chat do VS Code. Um novo turno do agente principal por conclusão de `Monitor`, sua configuração e seus limites são **[nao documentado]**. `changelog.md:740`. |

**Versão de entrada de `asyncRewake`, da notificação de conclusão do Bash e do `Monitor`: [nao documentado].** Os recortes com essas entradas não trazem seus cabeçalhos de versão. Os de `asyncRewake` registram correções posteriores, entre elas o limite de oito despertares seguidos no caso de saídas rápidas com código 2. Execução local na versão informada, `2.1.334`, **[nao verificado]**. `changelog.md:437`, `changelog.md:4960`, `changelog.md:5150`, `changelog.md:740`, `changelog.md:13996`.

## 2. O que a cópia faz hoje

- A sessão principal chama `ESPERA_UNICA`. O comando cria a marca antes de chamar `rc_sem_colher.py`. O juiz faz uma passagem por `logs/` e usa a mesma foto para `RC SEM COLHER`, `RC SEM PROXIMA` e `OBRA OCIOSA`. A saída `3` entrega a lista na hora, `0` entra no laço e `1` faz a espera terminar com erro. [bin/disjuntor.py:2144](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2144) · [bin/rc_sem_colher.py:441](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/rc_sem_colher.py:441)
- O laço roda `find` a cada **5 s**, por até **300 s**. A varredura procura qualquer `*.rc` a partir do segundo nível de `logs/`, sem reaplicar o filtro de obra viva do juiz. Usa `ctime` para pegar publicação por `rename`, como a do wrapper. O teto cobre o laço. O status final vem do juiz inicial, então expirar com juiz `0` também termina com status `0`. [bin/disjuntor.py:2144](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2144) · [bin/rc_sem_colher.py:135](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/rc_sem_colher.py:135) · [bin/codex_pergunta.sh:723](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/codex_pergunta.sh:723)
- `.claude/settings.json` registra `Stop`, `PreCompact`, `SessionStart` para `compact`/`clear` e `PreToolUse`. O `Stop` trata fila pendente como aviso em trilha. O `PreToolUse` aplica a guarda da espera e recusa a terceira consulta do mesmo alvo em dez minutos no Bash da sessão principal. A configuração da cópia tem zero hooks assíncronos registrados. [.claude/settings.json:2](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/.claude/settings.json:2) · [bin/hook_stop_fila1.py:1772](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/hook_stop_fila1.py:1772) · [bin/disjuntor.py:2393](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2393) · [bin/disjuntor.py:2434](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2434)

## 3. Próxima volta proposta

Usaria **uma tarefa Bash com `run_in_background`** para entregar o despertar nativo. A tarefa espera eventos do sistema de arquivos e termina quando chega um `.rc`. Isso troca o laço de cinco segundos e mantém uma única espera para resultados de qualquer produtor. O piloto precisa provar a retomada na sessão ociosa da versão instalada. `changelog.md:13996`, `changelog.md:10470`, `bin/disjuntor.py:2149` · **[nao verificado]**.

1. **Quem chama.** A sessão principal arma uma tarefa por vez, na raiz, no ponto da espera atual. O processo abre a observação antes de rodar o juiz inicial e considera os eventos recebidos durante a leitura. O selo cobre `.rc` publicado por `rename` e pasta criada depois de armar. `CLAUDE.md:339`, `bin/disjuntor.py:2144`, `bin/codex_pergunta.sh:723` · **[nao verificado]**.
2. **Quem espera.** O processo espera. Ao receber a conclusão, a sessão recolhe todos os resultados já disponíveis e decide o próximo passo. O despacho fica com a sessão. O RELATO registra por que isso importa: o despacho síncrono da c7c levou 27,5 min frente ao teto de 5 min. `CLAUDE.md:344`, `app/docs/RELATO.md:34`, `changelog.md:13996`.
3. **Falha e limite.** Teto de **300 s para a tarefa inteira**, com resultados distintos para chegada, prazo e erro. No prazo, o juiz pode reavaliar `SEM PROXIMA` e `OBRA OCIOSA`, que amadurecem pelo relógio. Se o observador perder eventos, a tarefa termina com erro explícito e a sessão reconcilia os resultados com o juiz. O rearme exige trabalho vivo ou um prazo pendente. `bin/disjuntor.py:2144`, `bin/rc_sem_colher.py:198`, `bin/rc_sem_colher.py:355`, `app/docs/PISTA.md:174` · **[nao verificado]**.
4. **Medida.** Comparar antes e depois a latência da publicação do `.rc` até o primeiro turno de colheita, os `.rc` perdidos, as retomadas duplicadas e os turnos sem trabalho. Aceite do piloto: zero perdas e duplicatas nos casos de publicação durante o armamento e após ociosidade. Medidas reais **[nao verificado]**. `bin/tests/test_rc_sem_colher.sh:835`, `app/docs/RELATO.md:16918`, `app/docs/PISTA.md:174`.
5. **Quem desliga.** Ronald encerra o piloto por reversão do pouso de instrumento se houver perda, duplicata ou aumento de turnos vazios. O processo em voo tem o teto de 300 s. `app/docs/PISTA.md:174`, `bin/disjuntor.py:2144` · **[nao verificado]**.

**Arquivos da volta:** `app/docs/RELATO.md` para registrar as cinco linhas e mandar o contrato uma vez ao Codex verificador antes de construir, `bin/disjuntor.py` para a entrada e a guarda da nova espera, `CLAUDE.md` para a chamada da sessão, e os selos `bin/tests/test_rc_sem_colher.sh` e `bin/tests/test_agente_no_modelo.sh`, que exercitam e conferem a forma atual. `app/docs/PISTA.md:174`, `bin/disjuntor.py:2373`, `bin/disjuntor.py:2963`, `CLAUDE.md:339`, `bin/tests/test_rc_sem_colher.sh:835`, `bin/tests/test_agente_no_modelo.sh:313`.

## 02/12 19:32 · sessao c1676c61db78 · E4C-F5-82-FALTA · leitura · origem=Code

1. **Ausência no filtro Abona — (b), erro do DevTools do Chromium confirmado.** O teste já havia validado o POST `204` e a ausência gravada como `('falta', 'aprovada')`. Depois do clique, a sonda ainda estava em `aguardando o GET após o clique` quando o DevTools devolveu `Invalid InterceptionId.`. O teste parou na checagem de `motivo`, antes de verificar se a linha saiu do filtro Abona. `falhas.txt:21`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:186`.

   O driver propaga a rejeição de um comando `Fetch` para `motivo`. A requisição específica, a causa da invalidação do ID e a intermitência dessa assinatura ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:51`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`.

2. **Feriado, `test_MORDE_excecao_na_medicao` — (b) documentado em outras obras, causa no red12 [nao verificado].** O anexo termina no cabeçalho do subteste `base.html / página / feriado / 1366`. A cópia registra esse mesmo subteste falhando com `Chromium encerrou (0)` em C7 c2/c5, RETRATO item2 e FERIADO c11p. A repetição de FERIADO c11p no mesmo SHA ficou verde. O código espera a mensagem da exceção simulada e tem um tratamento próprio para a saída do navegador. `falhas.txt:55`, `app/docs/RELATO.md:16173`, `app/docs/RELATO.md:16175`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619`, `app/core/tests/smoke_feriado_chromium.js:41`.

**Para as duas falhas**, o delta fornecido altera a eleição de disputas e a proposta de validação em lote da IA, além dos testes desses caminhos. Vínculo causal **(a)** com uma linha do delta [nao verificado]. Reprodução da mesma falha no `main` **(c)** [nao verificado]. `app/chamados/services/fio.py:136`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016`, `app/core/views_ia.py:124`.

**Reprodução isolada**, a partir de `app/`, no ambiente de CI com PostgreSQL de teste, Node e Chromium. Execução dos comandos [nao verificado]. `bin/suite.sh:569`, `app/config/settings/ci.py:6`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  core.tests.test_smoke_clique_ausencia_efeito.SmokeCliqueAusenciaEfeitoTest.test_salvar_atestado_como_falta_retira_linha_do_filtro_abona \
  --settings=config.settings.ci --noinput --parallel 1

PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_MORDE_excecao_na_medicao \
  --settings=config.settings.ci --noinput --parallel 1
```

## 02/12 19:31 · sessao 1358d8b5b194 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c4 está em diff na cópia. A proibição explícita de `git commit` no brief foi preservada. [nao verificado]

Os RCs da tabela são do `unittest` fora do Django, com o lançador e o filho executados em V8 e transporte CDP simulado. A suíte da c4 passou os 14 testes. [Teste Python](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:25) [nao verificado]

| Item | Sítio | RED na c3 | Mutante | RC |
|---|---|---|---|---|
| 1. URL e documento alvo | O lançador exige a URL do frame para o loader aceito. O filho `normal` executa a sonda do HTML servido. [Lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:118) · [Filho](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:133) | `about:blank` com o loader autorizado publica `999`. A sonda alterada para retornar `1365` recebe o `1366` fixo da c3. [RED da URL](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:79) · [RED do HTML](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:53) | Retirar a igualdade da URL volta a publicar `999`. Substituir a execução do HTML pelo binding fixo volta a publicar `1366`. | c3 `1` · c4 `0` · mutantes `1` e `1` |
| 2. Par contexto e documento | Cada navegação abre um novo par, preenchido pelo primeiro contexto padrão do frame. [Lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:79) | O contexto anterior ao frame, o contexto inicial na recarga e o contexto concorrente após o pareamento publicam `999`. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:82) | Voltar a guardar o contexto separadamente do loader publica `999` nos três casos. | c3 `1` · c4 `0` · mutante `1` |
| 3. Identidade do GET de recarga | O `networkId` da pausa Fetch precisa corresponder ao `requestId` do primeiro GET elegível. [Lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:114) | O pedido Network A e a pausa Fetch B liberam `999` para o loader de A. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:109) | Trocar `has(pedidoRecarga.requestId)` por `size > 0` volta a liberar `999`. | c3 `1` · c4 `0` · mutante `1` |

**FILA**

- `bash -n bin/node_check.sh` deu `rc 0`. O `node_check` completo depende de Docker e fica **[nao verificado]**. [Script](/home/ronald/wt-codex-pista3-chromium-sai-175520/bin/node_check.sh:37)
- O smoke Python nativo deu `rc 1` por `FileNotFoundError` ao iniciar `node`. A ordem dos eventos no Chromium real, o resultado na pista3, a causa da saída original e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [Chamada do teste](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:26) · [Critério da obra](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/docs/BACKLOG.md:2702) [nao verificado]

## 02/12 19:31 · sessao 6713fc68b90e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A cura dos dois pontos do S143 está na cópia. O commit ficou pendente pela proibição de `git commit` no brief e pela permissão de somente leitura dos metadados Git. [nao verificado]

| Item | Sítio | RED na r4 | Mutante em memória | rc |
|---|---|---|---|---|
| (a) Par ato–coluna | A guarda confere o mesmo lote enviado a `registrar`, com o ato do corte e a validação legada. `chamados/models.py:3525–3539,3559` | Zero carimbos e recusa `par_ato_coluna`. Com a cura, carimba uma vez, envia as duas validações e preserva o instante e o autor da coluna posterior. `chamados/tests/test_os6_relogio_memoria.py:167,230–247` | Prévia da guarda volta a receber só `_do_carimbo`. Reproduz a mesma recusa. `chamados/models.py:3527` | r4 **1**, cura **0**, mutante **1** |
| (b) Dia civil do lastro | A prova direta recebe `agora` e `hoje=_hoje(agora)`, como no S144. `chamados/services/disputa_emissao.py:2043–2046,2122–2123`, `chamados/services/materializacao.py:2361–2365` | Com corte fixo no dia civil 20, a r4 consulta o relógio da máquina e permite um carimbo quando ele chega ao dia 21. Com a cura, são zero carimbos nos dois dias. `chamados/tests/test_os6_relogio_memoria.py:250,295–305` | A chamada do lastro volta a receber só `**corte`. Reproduz a leitura do relógio e o carimbo no dia 21. `chamados/services/disputa_emissao.py:2123` | r4 **1**, cura **0**, mutante **1** |

Cada mutante derrubou apenas seu RED. O recorte OS6 passou com **19 testes em memória, rc 0**. `chamados/tests/test_os6_relogio_memoria.py:55`, `ponto/tests/test_os6_turno_aberto_saida.py:90`

**Fora do fecho.** Comparei as fontes com a r4 e rodei o pareador em memória pelas chamadas sem `ate`. A saída do turno para a API, a contagem do PDF e o dia atribuído à batida reapresentada pelo C13 deram os mesmos valores. Na porta usada pela materialização comum, quatro casos sem `agora` deram os mesmos retornos, recusas, instantes, atos e campos de gravação. `api/views.py:1447`, `relatorios/pdf_espelho.py:451`, `ponto/turnos.py:1850,2999,3015–3026`, `chamados/services/materializacao.py:1124,2116–2117`, `chamados/models.py:3525–3527`

**FILA**

- A carga do C6 ainda recorta por dia e pode divergir da leitura avulsa com `agora`. `chamados/juizes.py:450–453`, `chamados/services/carga_pergunta_viva.py:165–184`
- E4C-F1-B2b segue pendente no E2 do cartório ordinário e da batida. `ponto/services/cartorio.py:1019–1027`, `chamados/reconciliador.py:1614–1619`, `chamados/services/fio.py:1702–1704`
- O selo adicional do par parou na importação de `django.test`. Suite do Code, verificação pelo Opus, ORM/PostgreSQL e efeito nos seis casos em produção [nao verificado]. `chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:7`

## 02/12 19:30 · sessao 55bcd6105b7b · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

`wrapper.out` é o marcador comum aos dois lançadores documentados e ao executor do juiz. A foto também usa `lanca.sh` regular para reconhecer a volta ainda preparada. A busca em `bin/` encontrou referências a `lanca.sh` no juiz e no selo. A busca em `logs/` ficou sem dados porque o diretório não veio na cópia. A cobertura de todos os lançadores vivos é [nao verificado]. `app/docs/MODO-CHAT-CODEX.md:24`, `app/docs/MODO-CHAT-CODEX.md:43`, `bin/rc_sem_colher.py:75`, `bin/rc_sem_colher.py:173`, `bin/tests/test_rc_sem_colher.sh:1279`

| Bloqueio | Sítio na base | RED | Mutante descrito e asserção |
|---|---|---|---|
| 1 · Selo | `bin/tests/test_rc_sem_colher.sh:829`, `:1209`, `:1551`, `:1650` | T1 distingue Stop normal de falha aberta. R2 fixa uma única parada e confere o horário de OB-B. D16 confere stdout e stderr em `wrapper.out`. | Em `bin/hook_stop_fila1.py:1728`, inserir `raise RuntimeError('controle T1')` dentro do `try` antes da leitura do BACKLOG. Cai a ausência de `ALLOW hook falhou aberto:`. Em `bin/rc_sem_colher.py:569`, apagar o `max`. Cai `parada(o, 'OB-B', 'v2', '11:44')` com a contagem preservada. Em `bin/rc_sem_colher.py:177`, trocar `"$d/wrapper.out"` por `/dev/null`. Cai a asserção de `saida_wrapper`. |
| 3 · Papel e `.rc` | `bin/rc_sem_colher.py:254`, `:636`, `bin/codex_pergunta.sh:534`, `bin/tests/test_rc_sem_colher.sh:1095`, `:1233` | R20 enfrenta `suite.rc` mais novo. R20-historica troca o plano para `v3`. R20-saida usa `wrapper.out` sem `lanca.sh`. Os três exigem `v2/r.rc`. R20-fora conserva o `.rc` avulso. D10-papel exige o motivo exato e os dois casos de divergência entre papel e flag exercitam o wrapper real em fixture. | Na guarda da foto, trocar `fn != 'r.rc'` por `fn == 'r.md.rc'` para R20, restringir `volta_wrapper` a `r == pasta_lanca` para R20-historica e retirar `'wrapper.out'` dos marcadores para R20-saida. Cai a linha `v2/r.rc 11:56 rc=7` no caso correspondente. Em `:636`, trocar a condição por `False`. D10-papel perde `CODEX_PAPEL=leitura nao e papel do passo verificador`. |
| 4 · Reserva | `bin/rc_sem_colher.py:773`, `:782`, `bin/tests/test_rc_sem_colher.sh:1089` | D17-colisao acrescenta `h1 v2` após `h1 v1` e consulta as duas voltas com outra chave. D17-baixa conserva o teste de `-<hash>`. | Trocar `reservas.setdefault(identificador, set()).add(qual_volta)` por `reservas[identificador] = {qual_volta}`. Cai `J._cobre(reservas, 'h9', 'logs/OB-B/v1')`, depois de passar a cobertura de `v2`. |
| 6 · Prova de processo | `bin/hook_stop_fila1.py:826`, `:873`, `bin/rc_sem_colher.py:517`, `bin/tests/test_rc_sem_colher.sh:1066` | O1-origem substitui a função no módulo comum e exige que ambas as entradas a chamem com a raiz e os papéis correspondentes. O1 e R19 exercitam wrapper vivo. | Na saída de `prova_parei_censo`, trocar a chamada ao módulo por `return ''`. A primeira checagem de `prova.call_args_list` cai mesmo com liberação. Em `_ocupada`, trocar a condição da prova por `False`. O1 passa a listar OB-A. |

As mortes descritas são [nao verificado]. O diff move cinco cláusulas `except` do hook ao módulo comum, com `+5/-5` e zero cláusulas novas. A extração não acrescenta chamadas de relógio. A sonda exige assinatura exata nas três `QUEDA` e linha exata nos casos nomeados. Nos casos legados sem nome, ainda é possível um `rc=1` do shell sem exceção Python passar como morte. O caminho de `caso_prosa` agora distingue falha de preparo ou do juiz da ausência da linha esperada. `bin/hook_stop_fila1.py:617`, `:674`, `:826`, `bin/rc_sem_colher.py:951`, `bin/tests/test_rc_sem_colher.sh:829`, `:1650`

`git apply --check --whitespace=error` retornou **0** na cópia, e a análise de sintaxe do Bash e dos trechos Python retornou **0**. A confirmação do hash pelo Git e os RCs observados do selo na base e com o diff ficam [nao verificado]. O selo cria diretórios e arquivos de fixture e os remove ao sair, o que conflita com a regra de leitura. `bin/tests/test_rc_sem_colher.sh:60`, `:80`, `:233`

Em uma cópia gravável, os comandos abaixo chamam somente o selo tocado, uma vez por estado e sem mutantes. RC esperado **0** em cada etapa. `bin/tests/test_rc_sem_colher.sh:1633`, `:1981`

```bash
# Base, conservando os casos e o resumo.
awk '
  /^# c12 \(ver_c11 achado 1\): a MORTE/ { pula=1 }
  /^if \[ "\$falhas" = 0 \]; then/ { pula=0 }
  !pula { if ($0 ~ /^R=/) print "R=$PWD"; else print }
' bin/tests/test_rc_sem_colher.sh | bash

git apply --check --whitespace=error cura.patch && git apply cura.patch

# Com a cura.
SELO_SEM_MUTANTES=1 bash bin/tests/test_rc_sem_colher.sh
```

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -95,3 +95,3 @@
   stdin/stdout/stderr desligados) SEM esperar: a saida e o .rc sao os da forma (wrapper.out, r.rc). CODEX_PAPEL=
-  construtor exige --construtor e so ele o aceita (o wrapper recusa o resto); na pasta do lanca.sh o rc e SO o r.rc
+  construtor exige --construtor e so ele o aceita (o wrapper recusa o resto); na pasta com lanca.sh ou wrapper.out o rc e SO o r.rc
   (o r.md.rc do wrapper e saida). A reserva so acrescenta e NUNCA se solta (rc 2/75 do wrapper chega como rc novo a colher, e a sessao decide). A pausa e
@@ -121,3 +121,3 @@
   o relogio e a ULTIMA ESCRITA na obra (`v.outro`; lista `- desde=<HH:MM>` depois de 900 s); o PROXIMO.md nao adia;
-  sem escrita nenhuma, `- desde=?`. Wrapper vivo da obra (`hook_stop_fila1._prova_censo` com qualquer papel) = ocupada,
+  sem escrita nenhuma, `- desde=?`. Wrapper vivo da obra (`prova_processo.prova_wrapper` com qualquer papel) = ocupada,
   na PARADA e na OCIOSA (o MESMO `_ocupada`). As listas OCIOSA e PARADA saem da foto ANTES do laco de despacho.
@@ -144,2 +144,3 @@
 import hook_stop_fila1 as H      # noqa: E402  (os juizes de item pousado, id na linha e topo do RELATO)
+import prova_processo as P       # noqa: E402  (a prova de wrapper vivo tambem usada pelo Stop)
 
@@ -262,2 +263,5 @@
             dirs[:] = [x for x in dirs if os.path.getmtime(os.path.join(r, x)) >= lim]
+            # lanca.sh marca o preparo; wrapper.out marca o executor, inclusive sem o script na pasta.
+            volta_wrapper = any(nome in files and not os.path.islink(os.path.join(r, nome))
+                                and os.path.isfile(os.path.join(r, nome)) for nome in ('lanca.sh', 'wrapper.out'))
             for fn in files:
@@ -268,5 +272,5 @@
                     continue
-                if fn.endswith('.rc') and not (r == pasta_lanca and fn == 'r.md.rc'):
-                    # c12 (item 3): na pasta do lanca.sh o rc e SO o r.rc da FORMA EXATA; o `r.md.rc` que o wrapper
-                    # publica no papel construtor (codex_pergunta.sh:723-735) e saida do produtor, nao rc da volta
+                if fn.endswith('.rc'):
+                    if volta_wrapper and fn != 'r.rc':
+                        continue  # sidecars e rc de suite nao datam nem concluem a volta do wrapper [nao verificado]
                     com_rc.add(r)
@@ -421,3 +425,3 @@
     com ou sem espaco). A linha `PAREI: censo-<OBRA> | espera Codex` nao nomeia por texto (`censo-<OBRA>` e outro id
-    na fronteira `-`): a obra em censo esta ocupada pelo wrapper VIVO dela (`_ocupada`, `H._prova_censo` com qualquer
+    na fronteira `-`): a obra em censo esta ocupada pelo wrapper VIVO dela (`_ocupada`, `P.prova_wrapper` com qualquer
     papel), a mesma prova que o reconhecedor do Stop faria -- c12 (ver_c11 achado 6, L-111): o ramo proprio do censo
@@ -518,6 +522,6 @@
     """True (ESPERANDO ligado, PAREI proprio, wrapper vivo da obra ou lease viva) | False | None (a meta-trava presa:
-    lease nao sondada). Wrapper vivo = o reconhecedor UNICO do hook (`H._prova_censo`) com QUALQUER papel (c10 item 7b)."""
+    lease nao sondada). Wrapper vivo = a mesma prova usada pelo Stop com QUALQUER papel."""
     if oid == ligada or any(_parei_nomeia(oid, p) for p in pareis):
         return True
-    if H._prova_censo(oid, None, raiz) == '':
+    if P.prova_wrapper(oid, raiz) == '':
         return True
@@ -777,3 +781,4 @@
         identificador, _, qual_volta = linha.strip().partition(' ')
-        reservas[identificador] = qual_volta    # c12 (item 4): a reserva so acrescenta; linha nenhuma a solta
+        if identificador and not identificador.startswith('-'):
+            reservas.setdefault(identificador, set()).add(qual_volta)
     return reservas
@@ -783,3 +788,3 @@
     """A UNICA regra de reserva: o mesmo PROXIMO (chave) ou o relance da mesma volta ja reservados."""
-    return chave in reservas or (volta != '-' and volta in reservas.values())
+    return chave in reservas or (volta != '-' and any(volta in registradas for registradas in reservas.values()))
 
diff --git a/bin/hook_stop_fila1.py b/bin/hook_stop_fila1.py
--- a/bin/hook_stop_fila1.py
+++ b/bin/hook_stop_fila1.py
@@ -604,106 +604,4 @@
 ESPERA = os.path.join(RAIZ, 'logs', 'hook_stop_espera.json')
-# INTERPRETADOR E EMBRULHO nao identificam produtor: `bash` casa qualquer script, `sleep` e `timeout` so seguram
-# o relogio. O nome se normaliza tirando a versao (`python3.12` -> `python`).
-_INTERPRETADOR = {'bash', 'sh', 'dash', 'zsh', 'ksh', 'python', 'node', 'perl', 'ruby'}
-_EMBRULHO = {'env', 'sleep', 'timeout', 'nohup', 'tail', 'watch', 'nice', 'ionice', 'stdbuf', 'setsid', 'flock',
-             'cat', 'true', 'yes'}
 
 
-def _nome_normal(caminho):
-    """basename sem sufixo de versao: `/usr/bin/python3.12` -> `python`."""
-    return re.sub(r'[0-9][0-9.]*$', '', os.path.basename(caminho)) or os.path.basename(caminho)
-
-
-def _ancestrais():
-    """Os PIDs da cadeia de pais deste processo ate o init (o 1 incluido), ele incluido. -> set | None
-
-    None = a cadeia NAO foi lida ate o fim (stat ilegivel ou profundidade esgotada): quem pergunta trata como
-    sem prova. Cadeia parcial devolvida como inteira deixaria um ancestral passar por produtor.
-    """
-    out, pid = {1}, os.getpid()
-    for _ in range(256):
-        out.add(pid)
-        try:
-            with open('/proc/%d/stat' % pid, encoding='utf-8') as fh:
-                pai = int(fh.read().rsplit(')', 1)[1].split()[1])
-        except (OSError, ValueError, IndexError):
-            return None
-        if pai <= 1:
-            return out
-        pid = pai
-    return None
-
-
-def _stat_do_pid(pid):
-    """-> (estado, starttime) de /proc/<pid>/stat. Levanta OSError/ValueError/IndexError."""
-    with open('/proc/%d/stat' % pid, encoding='utf-8') as fh:
-        campos = fh.read().rsplit(')', 1)[1].split()
-    return campos[0], int(campos[19])
-
-
-def _processo_casa(produtor, cwd, exe, argv):
-    """O processo e o <produtor> declarado? -> a identidade MEDIDA (str nao vazia) ou FALSO (None/False): quem pergunta
-    (`_prova_pid`) recusa todo falso -- `False` e o interpretador sem script (laudo c5 B3). Identidade pelo EXECUTAVEL do kernel,
-    nao so pelo argv. A identidade devolvida e a do LADO DO PROCESSO que casou (o caminho resolvido do script ou do
-    executavel; a palavra, no produtor sem `/`): e a UNICA que o vigia `bin/rc_sem_colher.py` usa para ligar a obra
-    (laudo c4 BLOQUEANTE 3: o texto declarado nao liga -- um alias em OB-A do script de OB-B nao e OB-A).
-
-    - executavel e INTERPRETADOR: o produtor e o SCRIPT, e o script tem de ser o argv[1] EXATO -- sem pular
-      opcao nenhuma (`python3 -X produtor.sh -c ...` tem `-X` no argv[1] e NAO casa). Produtor real com opcao
-      de interpretador (`python3 -W ignore p.py`) bloqueia: e o lado seguro, e a declaracao usa outro processo.
-    - executavel e binario: o produtor e o binario, e casa o EXECUTAVEL e o argv[0] (`exec -a produtor sleep`
-      tem argv[0] forjado e executavel `sleep`: NAO casa).
-    Produtor com `/` tem de ser ABSOLUTO e casa o caminho resolvido inteiro, nunca sufixo. `cwd` e o texto de
-    `/proc/<pid>/cwd` lido DENTRO da janela dos dois starttime (laudo c5 B3): o argv[1] relativo se junta a ele, nunca ao
-    `/proc/<pid>/cwd` de agora, que depois da janela pode ser de um PID reciclado.
-    """
-    if _nome_normal(exe) in _INTERPRETADOR:
-        if len(argv) < 2:
-            return False
-        alvo = argv[1]
-        if '/' in produtor:
-            real = os.path.realpath(os.path.join(cwd, alvo))
-            return real if real == os.path.realpath(produtor) else None
-        return produtor if os.path.basename(alvo) == produtor else None
-    if '/' in produtor:
-        real = os.path.realpath(exe)
-        return real if real == os.path.realpath(produtor) else None
-    return produtor if argv and os.path.basename(exe) == produtor and os.path.basename(argv[0]) == produtor else None
-
-
-def _prova_pid(produtor, pid, medido=None):
-    """-> '' (provado) ou o motivo de nao ter prova. `medido` (lista) recebe, SO no provado, a identidade que o casamento
-    mediu (`_processo_casa`)."""
-    if _nome_normal(produtor) in _INTERPRETADOR | _EMBRULHO:
-        return 'produtor generico (%s)' % produtor
-    if '/' in produtor and not os.path.isabs(produtor):
-        return 'produtor com / tem de ser absoluto (%s)' % produtor
-    anc = _ancestrais()
-    if anc is None:
-        return 'ancestrais ilegiveis'
-    if pid in anc:
-        return 'pid %d e ancestral do hook' % pid
-    try:
-        estado, inicio = _stat_do_pid(pid)
-        exe = os.readlink('/proc/%d/exe' % pid)
-        with open('/proc/%d/cmdline' % pid, 'rb') as fh:
-            argv = [a.decode('utf-8', 'replace') for a in fh.read().split(b'\0') if a]
-        cwd = os.readlink('/proc/%d/cwd' % pid)      # DENTRO da janela: o cwd e do processo do argv (laudo c5 B3)
-        estado2, inicio2 = _stat_do_pid(pid)          # o MESMO processo antes e depois do exe, cmdline e cwd
-    except FileNotFoundError:
-        return 'pid morto (%d)' % pid
-    except (OSError, ValueError, IndexError) as e:
-        return 'pid ilegivel (%d: %s)' % (pid, e.__class__.__name__)
-    if inicio != inicio2:
-        return 'pid trocou de processo durante a leitura (%d)' % pid
-    if estado in ('Z', 'X') or estado2 in ('Z', 'X'):
-        return 'pid morto (%d, %s)' % (pid, estado2)
-    ident = _processo_casa(produtor, cwd, exe.removesuffix(' (deleted)'), argv)
-    if not ident:                                    # None e False: nenhum dos dois e identidade (laudo c5 B3)
-        return 'cmdline nao casa %s (pid %d)' % (produtor, pid)
-    if medido is not None:
-        medido.append(ident)
-    return ''
-
-
 def _abre_regular(caminho, flags, modo=0o600):
@@ -825,49 +723,2 @@
 
-def _prova_censo(obra, papeis=_PAPEL_CENSO, raiz=None):
-    """`PAREI: censo-<OBRA> | espera Codex` (CENSO-ANTES-DA-VAGA, aval Ronald 08/11 10:3x; a linha que
-    `disjuntor._censo_nega` manda escrever). -> '' (provado) ou motivo.
-
-    O hook PROCURA o produtor, nenhum pid declarado entra: processo VIVO do wrapper DESTA raiz
-    (`<RAIZ>/bin/codex_pergunta.sh`, casado por `_prova_pid` -- nao ancestral, nao zumbi, script no argv[1] do
-    interpretador) do MESMO uid, com `CODEX_OBRA=<OBRA>` EXATO e papel censo|leitura no environ de nascimento. Outra
-    obra, prefixo, wrapper de outra arvore, argumento inerte ou papel construtor = sem prova. O censo acabou = o
-    wrapper saiu = bloqueia. O ID e o MESMO reconhecedor do censo (`disjuntor.OBRA_CENSO_ID`), o que o wrapper aceita.
-    `papeis` (c10 item 7b da CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA): o conjunto de `CODEX_PAPEL=` aceitos; None = QUALQUER
-    papel -- e a pergunta "ha wrapper vivo da obra?" do `rc_sem_colher._ocupada`, que le POR AQUI (reconhecedor unico,
-    nenhuma 2a copia). `raiz` = a arvore do wrapper (default RAIZ).
-    """
-    sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
-    import disjuntor as DJ
-    if not re.fullmatch(DJ.OBRA_CENSO_ID, obra):
-        return 'obra do censo ilegivel (%s)' % obra[:40]
-    wrapper = os.path.join(raiz or RAIZ, 'bin', 'codex_pergunta.sh')
-    alvo = ('CODEX_OBRA=%s' % obra).encode()
-    uid = os.getuid()
-    for nome in os.listdir('/proc'):
-        if not nome.isdigit():
-            continue
-        pid = int(nome)
-        try:
-            if os.stat('/proc/%d' % pid).st_uid != uid:
-                continue
-            with open('/proc/%d/cmdline' % pid, 'rb') as fh:
-                argv = [a for a in fh.read().split(b'\0') if a]
-            if not any(os.path.basename(a) == b'codex_pergunta.sh' for a in argv[:2]):
-                continue
-            _e, inicio = _stat_do_pid(pid)
-            with open('/proc/%d/environ' % pid, 'rb') as fh:
-                env = fh.read().split(b'\0')
-        except (OSError, ValueError, IndexError):
-            continue
-        papel = (any(e.startswith(b'CODEX_PAPEL=') for e in env) if papeis is None else bool(papeis & set(env)))
-        if alvo not in env or not papel or _prova_pid(wrapper, pid):
-            continue
-        try:
-            if _stat_do_pid(pid)[1] == inicio:            # o MESMO processo do environ lido
-                return ''
-        except (OSError, ValueError, IndexError):
-            continue
-    return 'nenhum codex_pergunta.sh vivo com CODEX_OBRA=%s' % obra
-
-
 def prova_parei_censo(linha):
@@ -882,5 +733,7 @@
     import disjuntor as DJ
+    from prova_processo import prova_wrapper
+
     if s != DJ.PAREI_CENSO % m.group(1):     # o literal mora SO em `disjuntor.PAREI_CENSO` (volta 5, achado 4)
         return 'forma do censo e `%s`' % (DJ.PAREI_CENSO % '<OBRA>')
-    return _prova_censo(m.group(1))
+    return prova_wrapper(m.group(1), RAIZ, _PAPEL_CENSO)
 
@@ -921,3 +774,3 @@
     `arquivo=` sem grava-la: o vigia julga a linha que leu, e prova nenhuma escreve (laudo c2, achado 1: TOCTOU).
-    `medido` (lista) recebe a identidade que CADA prova provada mediu (`_prova_pid`, `_prova_arquivo`): o vinculo do
+    `medido` (lista) recebe a identidade que CADA prova provada mediu (`prova_pid`, `_prova_arquivo`): o vinculo do
     vigia e o que a prova mediu, numa resolucao so (laudo c4 B1/B3); vale so com motivo ''.
@@ -947,3 +800,6 @@
         if pid is not None:
-            motivos.append(_prova_pid(produtor, pid, medido))
+            sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
+            from prova_processo import prova_pid
+
+            motivos.append(prova_pid(produtor, pid, medido))
         if arq is not None:
diff --git a/bin/prova_processo.py b/bin/prova_processo.py
new file mode 100644
--- /dev/null
+++ b/bin/prova_processo.py
@@ -0,0 +1,146 @@
+"""Provas de identidade e de vida dos produtores no /proc."""
+import os
+import re
+
+
+# INTERPRETADOR E EMBRULHO nao identificam produtor: `bash` casa qualquer script, `sleep` e `timeout` so seguram
+# o relogio. O nome se normaliza tirando a versao (`python3.12` -> `python`).
+_INTERPRETADOR = {'bash', 'sh', 'dash', 'zsh', 'ksh', 'python', 'node', 'perl', 'ruby'}
+_EMBRULHO = {'env', 'sleep', 'timeout', 'nohup', 'tail', 'watch', 'nice', 'ionice', 'stdbuf', 'setsid', 'flock',
+             'cat', 'true', 'yes'}
+
+
+def _nome_normal(caminho):
+    """basename sem sufixo de versao: `/usr/bin/python3.12` -> `python`."""
+    return re.sub(r'[0-9][0-9.]*$', '', os.path.basename(caminho)) or os.path.basename(caminho)
+
+
+def _ancestrais():
+    """Os PIDs da cadeia de pais deste processo ate o init (o 1 incluido), ele incluido. -> set | None
+
+    None = a cadeia NAO foi lida ate o fim (stat ilegivel ou profundidade esgotada): quem pergunta trata como
+    sem prova. Cadeia parcial devolvida como inteira deixaria um ancestral passar por produtor.
+    """
+    out, pid = {1}, os.getpid()
+    for _ in range(256):
+        out.add(pid)
+        try:
+            with open('/proc/%d/stat' % pid, encoding='utf-8') as fh:
+                pai = int(fh.read().rsplit(')', 1)[1].split()[1])
+        except (OSError, ValueError, IndexError):
+            return None
+        if pai <= 1:
+            return out
+        pid = pai
+    return None

[truncado em 20000 de 56126 caracteres]

## 02/12 19:30 · sessao b159d64387aa · - · - · origem=Ronald (tmux)

- **OS6** cobre falha demonstrada no consumidor de `EventoCelula`. A redução conserva o consumidor e os REDs delimitados. A guarda CSF e o relógio do ato foram encaminhados a E4C/F8 e B2b. Um evento velho ausente é insuficiente para atribuição, pois o consumidor expurga eventos processados. `app/docs/PROMPTS.md:3348`, `app/docs/BACKLOG.md:2095`, `app/chamados/reconciliador.py:1518`, `app/chamados/reconciliador.py:1547`, `app/chamados/reconciliador.py:1564`.
- **TURNO-ABERTO-CLASSE** cobre o chamado retido após saída apurável do mesmo episódio que venceu a premissa de turno aberto. A premissa é julgada por `_veredito_premissa` e `turno_do_chamado_aberto`. A fronteira do caso legado sem marco nomeado segue como pergunta de obra. `app/chamados/reconciliador.py:118`, `app/chamados/reconciliador.py:248`, `app/docs/PROMPTS.md:3346`, `app/docs/PROMPTS.md:3347`, `app/docs/RELATO.md:76`.
- **E4B-SCA-25** cobre cobrança indevida viva na fila com os marcos cobrados acesos. `marcos_acesos` compara o chamado à ata, e `_absolvido_pela_celula` barra um veredito em `VEREDITOS_ACUSAM`, conjunto que inclui `cobranca_indevida`. Exigir vínculo com a retenção retornada. `app/docs/BACKLOG.md:2435`, `app/ponto/services/lastro.py:153`, `app/chamados/reconciliador.py:1140`, `app/escala/models.py:1780`, `app/folha/portas_retencao.py:92`.
- **RESOLVER** cobre a falta da ação pertinente com pergunta aberta e o ato humano sem a liquidação que lhe cabe. O juiz da oferta veta pergunta viva. O POST despacha `veredito_celula`, que pode recusar ou falhar; a oferta ou um link de calendário não provam efeito. `app/docs/BACKLOG.md:2077`, `app/docs/PROMPTS.md:3337`, `app/colaboradores/services/calendario.py:97`, `app/colaboradores/services/calendario.py:117`, `app/ponto/views.py:3521`, `app/ponto/services/veredito_celula.py:314`.
- **RAMO2-HERANCA-VAO** cobre a atribuição de períodos e rubricas à jornada de origem na herança do vão. Atribuição exige nexo demonstrado com a retenção. `app/docs/BACKLOG.md:2241`, `app/docs/PROMPTS.md:3328`, `app/docs/PROMPTS.md:3341`, `app/ponto/motor_calculo_v2.py:3134`.
- **E4C-F5-82-FALTA** cobre seleção de porta versus cartão e corrida GET→POST. O fio apresenta um contexto e `validar_pergunta` pode recusar por `mudou_de_cartao` sob trava. O segundo consumidor é a projeção da API, cujo endpoint também escreve marca de leitura e deve ficar fora da sonda. `app/docs/BACKLOG.md:2122`, `app/docs/BACKLOG.md:2249`, `app/docs/HANDOFF-SESSAO.md:25`, `app/chamados/services/fio.py:588`, `app/chamados/services/validacao.py:762`, `app/api/views.py:1016`, `app/api/views.py:1042`.

`dias_que_seguram` seleciona pessoas bloqueadas por `furo_espelho` e lê `motivos_retencao_celula(com_dias=True)`. Para todos os dias com retenção datada no TXT, incluir também `dias_ferias_com_batida` retornados por `classificar_export`. Os outros motivos de competência e as travas agregadas não autorizam criar datas. `app/folha/fora_da_folha.py:124`, `app/folha/fora_da_folha.py:134`, `app/folha/export.py:1300`, `app/folha/export.py:990`, `app/folha/retrato_folha.py:1215`, `app/folha/export.py:945`.

`exigencia_das_perguntas` oferece leitura pública em lote das razões `validada_sem_efeito`, `efeito_sem_lampada` e `materializacao_recusada`. `veredito_sem_lavra_vigente` sinaliza leitura indeterminada. A `CargaDaTarefa` também declara quais fatos lê do estado atual, ainda que receba `agora` histórico. `app/chamados/services/tarefa_do_dia.py:145`, `app/chamados/services/tarefa_do_dia.py:178`, `app/chamados/services/tarefa_do_dia.py:506`, `app/chamados/services/tarefa_do_dia.py:554`.

O H06 de código é **falta pela grade**, e o H03 nominal é uma trava de instrumento. Há um ponteiro de triagem `H-02`, sem tabela correspondente. O registro da FOLHA11 nomeia os anexos de auditoria ausentes e referencia a tabela em logs. Correspondência H01–H07 com a taxonomia do pedido [nao verificado]. `app/chamados/services/materializacao.py:1056`, `app/docs/BACKLOG.md:3101`, `app/docs/PROMPTS.md:1861`, `app/docs/RELATO.md:1011`, `app/docs/RELATO.md:14167`.

## 02/12 19:30 · sessao bbc010711691 · - · - · origem=Ronald (tmux)

A função que julga o dia é `motivos_retencao_celula(colab, ini, fim, hoje=..., com_dias=True)`. Ela entrega as datas e causas retidas pelo mesmo laço que `classificar_export` usa para `furo_espelho` e que o fechamento consulta ao gravar `motivos_espelho`. [app/folha/export.py:1086] [app/folha/export.py:1300] [app/folha/export.py:1367] [app/folha/export.py:1438] [app/ponto/services/fechamento.py:1187]

A leitura oficial em lote, `dias_que_seguram`, mede o universo gravado cujo motivo primário é `furo_espelho`. O gerador real do TXT usa o mesmo juiz com fechamentos recalculados em memória. Os gates anteriores ao espelho podem mascarar dias e `ferias_com_batida` publica uma lista diária própria. `turno_aberto` em `travas_aprovacao` tem âmbito mensal e pode impedir o carimbo sem impedir a emissão no TXT. [app/folha/fora_da_folha.py:134] [app/folha/export.py:974] [app/folha/export.py:990] [app/folha/export.py:1077] [app/folha/views.py:215] [app/folha/views.py:224] [app/folha/export.py:938]

A sonda pode reutilizar `somente_leitura` em todos os aliases e abrir `tranca_em_lote` com o PK de `sistema` obtido por SELECT. Para as portas, uma carga da janela por empresa atende o laço, inclusive a consulta plural da oferta Resolver dia. O calendário lê `DiaPago` e a geometria em lote pode usar `CargaDaJanela.turnos`. [app/chamados/management/commands/diff_e3_sombra.py:30] [app/chamados/management/commands/diff_e3_sombra.py:109] [app/chamados/services/tarefa_do_dia.py:748] [app/colaboradores/services/calendario.py:293] [app/ponto/turnos.py:3112]

`validada_sem_efeito`, `efeito_sem_lampada` e `materializacao_recusada` são sinais positivos de B entregues pelo juiz da tarefa. `veredito_sem_lavra_vigente` é desconhecimento. Para C, conferir também os destinos do motivo publicados pelo Retrato. Uma oferta Resolver dia só garante retirada da retenção quando o ato autorizado realmente grava um veredito administrativo na célula. A escrita pode recusar por falta de marcos, ambiguidade ou ausência inválida. [app/chamados/services/tarefa_do_dia.py:145] [app/chamados/services/tarefa_do_dia.py:178] [app/folha/portas_retencao.py:80] [app/folha/portas_retencao.py:128] [app/ponto/services/veredito_celula.py:247] [app/ponto/services/veredito_celula.py:314] [app/ponto/services/veredito_celula.py:337] [app/ponto/services/veredito_celula.py:356] [app/escala/models.py:1772] [nao verificado]

Para D, existe o juiz `dono_da_divergencia`, acessível pelo montador `InsumosDoDono(sem_motor=True, cxr=...)`. Ausência de cobertura da lavra pode deixar o dono sem resposta. Cadastro sem turno tem uma face própria para comprovar encaminhamento ao DP. A data da avaliação requer uma fotografia do estado daquele momento, pois várias entradas da tarefa continuam lendo o estado atual mesmo quando se passa `agora`. [app/ponto/management/commands/e6_oraculo.py:53] [app/ponto/management/commands/e6_oraculo.py:182] [app/ponto/services/cxr_na_lista.py:165] [app/chamados/services/fabrica_da_celula.py:317] [app/chamados/services/tarefa_do_dia.py:554]

## 02/12 19:30 · sessao d74eb68b46c7 · - · - · origem=Ronald (tmux)

O retentor diário é `motivos_retencao_celula(..., com_dias=True)`. Para o universo dos dias que efetivamente explicam uma exclusão do TXT por espelho, `dias_que_seguram` aplica primeiro `classificar_export` e só abre os dias dos colaboradores com `furo_espelho`. O classificador também devolve motivos mensais e tem precedência própria. `app/folha/export.py:1086`, `app/folha/export.py:1300`, `app/folha/export.py:1438`, `app/folha/fora_da_folha.py:134`.

Precedência sugerida para evidência conclusiva:

1. **D** quando o mesmo dia tem destino causal inequívoco de cadastro/ausência e a tarefa publica cobrança ao colaborador. Os destinos por cadastro vêm de `_alvos_indefinida`; o app e `chamados_do_colab` são resultados da mesma carga. Há um segundo instrumento específico para chamadas de furo/turno em dia vetado. `app/folha/portas_retencao.py:37`, `app/chamados/services/tarefa_do_dia.py:741`, `app/chamados/services/tarefa_do_dia.py:802`, `app/ponto/services/furos_vetados.py:84`.
2. **B** para o mesmo fato que a tarefa apresenta como `materializacao_recusada`, `validada_sem_efeito` ou `efeito_sem_lampada`. `veredito_sem_lavra_vigente` exige pergunta. Uma recusa ou validação de um marco pode coexistir com outro motivo no mesmo dia. `app/chamados/services/tarefa_do_dia.py:178`, `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:485`.
3. **E** para `RESPONDER` efetivamente publicado no app, documentação exigida ou cadastro/ausência que o destino identifica como tarefa legítima do DP. A pauta de cadastro entregue pode estar fechada e não prova leitura. `app/chamados/services/tarefa_do_dia.py:191`, `app/chamados/services/tarefa_do_dia.py:324`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/fabrica_da_celula.py:317`.
4. **A** exige a porta, permissões, fato a decidir e evidência de que o ato remove a retenção pelo mesmo juiz. O código demonstra a cadeia, inclusive guardas e retornos de erro, mas uma foto do dia ainda retido não prova o resultado do ato. `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/ponto/views.py:3521`, `app/ponto/services/veredito_celula.py:247`, `app/ponto/services/veredito_celula.py:328`, `app/chamados/services/validacao.py:760`, `app/chamados/services/validacao.py:870`.
5. **C** exige ausência conhecida de rota da tarefa e de destino causal utilizável no retrato. Envelope com `nao_sei` e rota ausente é desconhecimento; tarefa vazia também não elimina destinos causais. `app/chamados/services/tarefa_do_dia.py:863`, `app/folha/retrato_folha.py:1025`.

`CargaDaTarefa.tarefa` lê a oferta do calendário até uma vez por colaborador. Essa oferta cai em `autoridade_do_periodo` e `motor.calcular_mes`. O opt-out existente `datas_em_aberto=NAO_PERGUNTADO` evita a chamada e preserva os insumos normais do predicado D4/C6. Ele também suprime a possibilidade de a falha desse leitor marcar a oferta desconhecida. Deve ser declarado na sonda, sem usar a variante para provar um resultado positivo real. `app/chamados/services/tarefa_do_dia.py:748`, `app/colaboradores/services/calendario.py:125`, `app/colaboradores/services/calendario.py:600`, `app/colaboradores/services/calendario.py:640`, `app/colaboradores/services/calendario.py:814`, `app/ponto/services/espelho.py:1225`.

`RESOLVER` cobre a oferta bloqueada por pergunta viva respondida no horizonte e a ordem entre decisão administrativa e encerramento do fio. `E4B-SCA-25` cobre a cobrança indevida com marco aceso e chamado vivo na fila, com `lastro.marcos_acesos` como evidência estreita. `OS6` tem escopo reduzido ao consumidor e ao RED delimitado, e o passivo sem marco nomeado está remetido a `TURNO-ABERTO-CLASSE`, com a questão de desenho ainda registrada. `app/colaboradores/services/calendario.py:491`, `app/docs/BACKLOG.md:2077`, `app/docs/BACKLOG.md:2435`, `app/ponto/services/lastro.py:153`, `app/docs/PROMPTS.md:3346`, `app/docs/RELATO.md:76`.

O `manage.py shell` padrão configura `saas`, que cria diretório e abre arquivos de log. A sonda deve entrar em shell já configurado para leitura ou inicializar com o perfil base, conexão e schema explícitos, sem bytecode e sem handlers em arquivo. `app/manage.py:9`, `app/config/settings/saas.py:83`, `app/config/settings/saas.py:118`, `app/config/settings/saas.py:137`.

## 02/12 19:27 · sessao 4a8e9adeb6c2 · RAMO2-HERANCA-VAO · leitura · origem=Code

# RAMO2-HERANCA-VAO · triagem de `bf2c373fc`

O anexo registra **10 falhas e 1 sucesso inesperado**. São **7 falhas e o sucesso inesperado ligados ao diff da c17b (a)**, mais **3 falhas de registro ou derivado desatualizado (b)**. A catraca e o MAPA já divergem na própria `c41ef452d`. Nenhum dos 11 resultados exigiu atribuição a uma falha preexistente no main (c) ou à interação do merge (d). `falhas.txt:8154`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/management/commands/gerar_diagrama.py:921`

Comparei as três árvores exportadas com `git diff --no-index`. A ancestralidade Git e a execução integral da suíte nos dois pais ficam **[nao verificado]**. As reproduções locais foram em memória e só leitura. Para conferir o MAPA localmente, mantive o total de portas da URLconf igual ao publicado e recalculei a cobertura pelo código. `bin/suite.sh:109`, `app/core/management/commands/gerar_diagrama.py:799`, `app/docs/MAPA.md:236`

## Resultado por falha

| Nº | Resultado | Classe e prova |
|---|---|---|
| 1 | `c4_lavras_separam…` · `motor` | **(a).** A HE100 de 4 h do turno de 02/11 foi parar na linha de 01/11. A c17b separa o dia usado para decidir a rubrica do dia publicado que a lavra usa para gravá-la. Ver o RED abaixo. `app/ponto/tests/test_feriado_um_juiz_porta.py:550`, `app/ponto/calculador/regras.py:433`, `app/ponto/services/dia_pago.py:261` |
| 2 | `c4_lavras_separam…` · `oraculo` | **(a).** A mesma partição chega ao oráculo, que também projeta as rubricas por `dia_da_jornada`. O anexo mostra `(4, 0, 4)` na véspera nas duas versões. `app/ponto/tests/test_feriado_um_juiz_porta.py:546`, `app/ponto/services/fechamento.py:1465`, `app/ponto/calculador/alimentacao.py:353` |
| 3 | `test_ruff_zero` | **(a).** `B023` no teste introduzido pela c17b. A `lambda` captura `feriado` do laço sem vinculá-lo na definição. `app/ponto/tests/test_ramo2_heranca_vao.py:93`, `app/ponto/tests/test_ramo2_heranca_vao.py:96`, `app/core/tests/test_contract_esmeril.py:22` |
| 4 | `test_MORDE_pendente_curado_sai_da_lista` | **(a).** O main contém `resultados_por_entrada[p.entrada] = p`. A c17b passa a agrupar pelo dia publicado, e a impressão antiga continua em `PENDENTES`. A checagem de texto passou no main e falhou na c17b e no pouso. `308f897ca/app/ponto/services/espelho.py:442`, `app/ponto/services/espelho.py:441`, `app/core/juizes.py:909`, `app/core/tests/test_contract_juiz_tela.py:34` |
| 5 | `test_o_censo_que_IMPEDE…` | **(a).** `carregar_dono` liga o carimbo a `geradora` e usa o nome em `escalas_do_periodo(…, mais=…)`. O AST do contrato só isenta o uso direto em `vinculo_do_dia` ou em teste com `None`. O censo externo deu `{}` no main e `{'ponto/services/fechamento.py': 1}` na c17b e no pouso. O código ainda chama `vinculo_do_dia` para decidir. `app/ponto/services/fechamento.py:304`, `app/escala/tests/test_contract_juiz_escala.py:97`, `app/escala/tests/test_contract_juiz_escala.py:228` |
| 6 | `test_CATRACA_linhas_reais…` | **(b).** O censo AST bate integralmente no main. Na c17b e no pouso, `heranca_por_gap` está registrada como `[2613]`, mas mede `[2624]` nos dois grupos. O B1 de `MotorBase.calcular_mes` está registrado como `[2608]`, mas mede `[2610, 2618, 2619]`. A entrada de `flip_automatico` já acompanha o main em `[65]` no pouso. `app/core/tests/test_medida_turno_do_par.py:259`, `app/core/tests/test_medida_turno_do_par.py:294`, `app/core/tests/test_medida_turno_do_par.py:307`, `app/core/tests/test_medida_turno_do_par.py:345`, `app/ponto/motor_calculo_v2.py:2610` |
| 7 | `test_MORDE_o_selo_nao_morde_a_propria_lapide` | **(a).** A reescrita do coletor suprimiu o comentário `trab_feriado/trab_normal morrem`. A checagem de texto passou no main e falhou na c17b e no pouso. O PDF ainda marca feriado lendo `dia['feriado']`. `308f897ca/app/relatorios/pdf_espelho.py:521`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96`, `app/relatorios/pdf_espelho.py:558` |
| 8 | `test_RED_pdf_e_espelho_leem_o_mesmo_corte…` | **(a).** O teste da c17b substitui a função que preenche o resumo. A geometria da tela passa na primeira asserção e o PDF recebe `0.0` na segunda. Ver o RED abaixo. `app/ponto/tests/test_ramo2_heranca_vao.py:493`, `app/ponto/tests/test_ramo2_heranca_vao.py:504`, `app/relatorios/pdf_espelho.py:238` |
| 9 | `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | **(b).** O selo confere os dois derivados. A divergência é no **MAPA**. A impressão do item 4 migra de `sem chamar` para `nao sei / impressao nao achada`. Na cobertura de `tela`, `67/5/37` vira `66/5/38`. O main bate na comparação local, e a c17b já apresenta a mesma diferença. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/management/commands/gerar_diagrama.py:603`, `app/core/management/commands/gerar_diagrama.py:921`, `app/docs/MAPA.md:216` |
| 10 | `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | **(b).** A asserção que caiu é o segundo check, depois de restaurar o MMD. Ele ainda retorna `1` pelo mesmo MAPA desatualizado. `app/core/tests/test_selo_diagrama_do_codigo.py:88`, `app/core/tests/test_selo_diagrama_do_codigo.py:95`, `app/core/management/commands/gerar_diagrama.py:923` |
| 11 | C2 `troca_12x36_para_6x1…` · **sucesso inesperado** | **(a).** O teste ainda tem `@expectedFailure`, e o anexo mostra que passou com `(0, 0, 4)`. Com as quatro batidas da fixture, os dois juízos confirmam os pares nos dias distintos. No recorte executado em memória, a c17b e o pouso publicaram o par `03:00–07:00` em D+1 e a L-097 preservou os 240 min na fatia 6x1. O laço do main herdou D, deixando o par fora da fatia nova. `app/ponto/tests/test_feriado_um_juiz_porta.py:1219`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1277`, `app/ponto/services/fechamento.py:399`, `app/ponto/motor_calculo_v2.py:2626`, `app/ponto/motor_calculo_v2.py:1645`, `308f897ca/app/ponto/motor_calculo_v2.py:2603` |

## RED dos dois testes de domínio [nao verificado]

- **C4, lavras dos dois turnos.** A fixture cria um único vínculo 6x1 com folgas em 01/11 e 02/11 e batidas `18:00–22:00` e `03:00–07:00`. O juiz separa os turnos. O vão de **5 h** ativa a herança no `MotorBase`, e o segundo par conserva 01/11 como dia publicado porque a exceção de cobertura é do Partido e a fixture tem um único vínculo. `particionar_ft` usa 02/11 para decidir a dobra, mas preserva 01/11 no mapa. O main reatribuía o mapa para 02/11 nesse ramo. Reproduzi a partição em memória nas três árvores: o main põe as 4 h normais em 01/11 e as 4 h de HE100 em 02/11, enquanto c17b e pouso põem as duas parcelas em 01/11. No anexo, ambas as versões param na asserção da véspera. O valor da linha de 02/11 naquela execução fica **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz_porta.py:29`, `app/ponto/tests/test_feriado_um_juiz_porta.py:461`, `app/ponto/tests/test_feriado_um_juiz_porta.py:550`, `app/ponto/services/fechamento.py:399`, `app/ponto/motor_calculo_v2.py:2583`, `app/ponto/motor_calculo_v2.py:2613`, `app/ponto/calculador/regras.py:450`, `308f897ca/app/ponto/calculador/regras.py:441`
- **PDF e espelho.** No subteste `22:00`, DNA `06:00–11:00`, a tela entrega os **300 min** na asserção sobre `tela['resultado']`. Para a asserção seguinte, o PDF chama `espelho_do_colab(periodo_exato=True)` e copia seu `resumo`. O resumo começa com `total_trabalhadas=0.0`, e `montar_dias` é quem o preenche com `somar_periodos`. O teste troca `montar_dias` por um mock que só devolve `[]` e também neutraliza `_folha_manda` do PDF. O `0.0` decorre dessa montagem da fixture. A asserção do anexo mede o resumo, e a geometria interna do PDF nessa execução fica **[nao verificado]**. `app/ponto/tests/test_ramo2_heranca_vao.py:455`, `app/ponto/tests/test_ramo2_heranca_vao.py:493`, `app/ponto/tests/test_ramo2_heranca_vao.py:501`, `app/ponto/services/espelho.py:458`, `app/ponto/services/espelho.py:1266`, `app/ponto/services/espelho.py:1298`, `app/relatorios/pdf_espelho.py:238`, `app/relatorios/pdf_espelho.py:320`

## CURA

- **Codex construtor na `wt-codex-ramo2-heranca-vao-000938`** — corrigir o c4 na origem do dia usado pelas duas lavras. Os dois turnos fechados da fixture devem produzir `(4, 0, 0)` na véspera e `(0, 0, 4)` no feriado. Preservar a herança das caudas reais cobertas pelo teste de turno que cruza a meia-noite. `app/ponto/tests/test_feriado_um_juiz_porta.py:543`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1282`, `app/ponto/services/fechamento.py:1426`, `app/ponto/services/fechamento.py:1483`
- **Mesmo construtor** — no teste do PDF, usar um `side_effect` de `montar_dias` que preencha o resumo via `somar_periodos`, como já faz o RED vizinho. No Ruff, vincular `feriado` na definição da `lambda`. No C2 da troca, retirar o `expectedFailure` desse caso ao fechar o verde. `app/ponto/tests/test_ramo2_heranca_vao.py:96`, `app/ponto/tests/test_ramo2_heranca_vao.py:517`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1277`
- **Mesmo construtor** — atualizar a impressão da dívida de `tela` para o cálculo de resumo que permanece em `montar_dias`. Encaminhar a carga de candidatos da borda pela alimentação de escala, mantendo `vinculo_do_dia` como decisor. Restaurar a lápide como comentário no PDF. `app/core/juizes.py:909`, `app/ponto/services/espelho.py:455`, `app/ponto/services/fechamento.py:304`, `app/escala/alimentacao.py:163`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96`
- **Na cópia de integração, após as correções de origem** — medir novamente e registrar `LINHAS_REGISTRADAS` no mesmo commit que muda as linhas. Regenerar os derivados com `python -B manage.py gerar_diagrama --settings=config.settings.ci`, a partir de `app/`, e conferir com `--check`. O anexo aponta somente o MAPA, e o gerador escreve os dois arquivos. `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/management/commands/gerar_diagrama.py:921`, `app/core/management/commands/gerar_diagrama.py:931`

## Comandos de reprodução

A partir de `app/`, em um ambiente de teste com as dependências e o banco descartável da suíte. O caso da aresta escreve e restaura o MMD e requer uma cópia gravável. Execução Django destes comandos nesta triagem **[nao verificado]**. `bin/suite.sh:564`, `bin/suite.sh:569`, `app/core/tests/test_selo_diagrama_do_codigo.py:85`

```bash
t() { python -B manage.py test "$@" --settings=config.settings.ci --noinput; }

# 1 e 2
t ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_c4_lavras_separam_os_dois_turnos_de_datas_distintas

# 3
t core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero

# 4
t core.tests.test_contract_juiz_tela.JuizTelaContratoTest.test_MORDE_pendente_curado_sai_da_lista

# 5
t escala.tests.test_contract_juiz_escala.JuizEscalaContratoTest.test_o_censo_que_IMPEDE_a_declaracao_e_MEDIDO_a_cada_run

# 6
t core.tests.test_medida_turno_do_par.CatracaTurnoDoParTest.test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit

# 7
t relatorios.tests.test_chave_sem_leitor_nao_volta.ChaveSemLeitorNaoVoltaTest.test_MORDE_o_selo_nao_morde_a_propria_lapide

# 8
t ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera

# 9 e 10
d=core.tests.test_selo_diagrama_do_codigo.DiagramaSaiDoCodigoTest
t "$d.test_MORDE_o_mmd_commitado_bate_com_o_codigo"
t "$d.test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo"

# 11
t ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_regra_c2_troca_12x36_para_6x1_feriado_em_D1_paga_o_feriado_6x1
```

## 02/12 19:25 · sessao dc583a34f89b · CLAUDE-MD-ENXUTO-2 · verificador · origem=Code

BLOQUEIA 16

O corte de 02/12 exige que as regras de todo turno fiquem no `CLAUDE.md`. O núcleo do rascunho mantém o escopo literal do aval, o RED primeiro, a suíte verde antes de todo pouso e o deploy exclusivo por `bin/deploy.sh`. As listas abaixo somam 16 achados. `app/docs/PROMPTS.md:3353`, `CLAUDE.md:28–29,37–38,90,255–264`.

## PERDIDAS

1. **Painel e respostas em português.** `IDIOMA-2611` está registrado como conduta aplicada no ato. Falta no núcleo e nas 16 skills do anexo. A regra está fora do inventário das 540 linhas. `app/docs/PROMPTS.md:3036`.
2. **Pergunta de lei exige ler e citar cada candidata, explicando por que ela não responde.** O anexo mantém a busca de lei existente e o rito de registrar a lacuna, mas omite a justificativa por candidata exigida por `LEI-SO-QUANDO-NOVA-2611`. `app/docs/PROMPTS.md:3028`, `CLAUDE.md:25–27,282–287`.

## REBAIXADAS

1. **Zonas invioláveis de ponto e escala.** O núcleo só cita o nome da guarda. Os limites do motor v2, da batida de chão, da identificação, do fuso, da grade, da célula e do universo de apuração ficam em `ponto-e-escala`. `CLAUDE.md:145–172,261–262`.
2. **Escrita em produção e dado pessoal.** A regra de que POST de smoke em produção conta como escrita e a proibição de exportar dado pessoal ficam em `infra-operacional`. `CLAUDE.md:209–210`.
3. **Atos que exigem `!`.** O núcleo cita «os `!`» e o escopo literal. A enumeração que permite reconhecer um ato vedado fica em `paradas-e-avais`, e o limite da competência guardada fica em `dinheiro-e-exportacao`. `CLAUDE.md:37–38,261–262,278–281,489–498`, `app/docs/LEIS.md:156`.
4. **PAREI, pergunta de lei e devolução do turno.** A regra fica em `paradas-e-avais`. A lacuna de lei vai ao topo do RELATO e a esteira segue pelo próximo item independente. Só o `!` devolve o turno. `CLAUDE.md:72–73,270–287,293–299`, `bin/hook_stop_fila1.py:73–79,1611–1627`.
5. **Espera única da sessão.** Acordar no primeiro `.rc` de qualquer obra viva ou em cinco minutos, colher os retornos e evitar espera por alvo único e polling ficam em `codex-e-agentes`. A retomada de 02/12 reafirma a espera única. `CLAUDE.md:339–353`, `bin/disjuntor.py:2129–2133,2144–2151`, `app/docs/PROMPTS.md:3355`.
6. **Um run por banco, contando o push.** O núcleo mantém «um run por banco». A cláusula operativa «push conta como run» fica em `suite-e-pistas`. `CLAUDE.md:135–137,261–262`, `bin/trava_teste.sh:2–9`.
7. **Proibição de editar a árvore viva.** O núcleo mantém «construir em cópia». A proibição explícita e o requisito de partir do HEAD ficam em `raias-e-pouso`. `CLAUDE.md:39–40,261,324–328`. [nao verificado]

## ALTERADAS

1. **Alcance da LEI-AKITA.** «Fatia que fura qualquer linha abaixo não fecha» abrangia os 13 itens. No núcleo do rascunho há sete abaixo desse enunciado. Os itens 6, 7 e 10–13 foram para três skills sem uma remissão que estenda a condição de fecho aos seis. O patch conta a numeração distribuída. `CLAUDE.md:14–51`, `bin/tests/test_lei_akita.sh:37–47`.
2. **Escalonamento após três voltas.** No anexo raspado de `cura-e-selos`, `[nome] ao opus sem esperar` virou `[nome] ao opus sem esperar`. A ação também consta em PISTA. O texto do rascunho antes da raspagem está [nao verificado]. `CLAUDE.md:456–460`, `app/docs/PISTA.md:105–116`.
3. **Alvo da manutenção.** «Manutenção deste arquivo» passa a titular `relato-e-pendentes/SKILL.md`. O texto mandava atualizar o `CLAUDE.md` quando mudassem infra, comando de teste, juiz, zona inviolável ou cron. O destino precisa ser nomeado após a mudança de arquivo. `CLAUDE.md:537–539`.
4. **Remissões para conteúdo movido.** `validacao-do-calculo` ainda manda buscar as três condições de dinheiro «logo abaixo na seção 7b» e aponta para o item 13 da seção 0. As condições estão em `dinheiro-e-exportacao` e o item 13 na própria skill de validação. `paradas-e-avais` ainda remete o motor à seção 4, agora em `ponto-e-escala`. `CLAUDE.md:45–60,145–146,278–281,484–488,504–505`.
5. **Nome inexato de teste, herdado do texto vivo.** `front-ui` conserva `::test_MORDE_as_DUAS_cascas`. O método no HEAD se chama `test_MORDE_as_DUAS_cascas_carregam_o_dialogo`. `CLAUDE.md:207`, `app/core/tests/test_selo_modal_nao_nasce_vazio.py:115`, `app/docs/LEIS.md:98`.

## LEITORES ORFAOS

1. **Publicação raspada do RELATO.** `relato.sh` entrega à raspagem apenas o `CLAUDE.md` da raiz. O comentário identifica as antigas seções 2 e 6 como motivo da publicação, e o selo continua cobrando só o arquivo raiz nas três etapas. A publicação proposta deixa de levar os trechos transferidos às skills. `bin/relato.sh:113–142,147,156–157`, `bin/raspar_publico.py:23–40`, `bin/tests/test_relato_publica_claude_md.sh:10–31`, `app/docs/PROMPTS.md:1774`.
2. **Anexo do Codex e guarda de volta.** `--anexo CLAUDE.md` incorpora apenas o arquivo indicado. O disjuntor reconhece o basename `CLAUDE.md` como anexo cheio e deixa `SKILL.md` fora desse conjunto. Os seis diffs não atualizam essa via. `bin/codex_pergunta.sh:148–151,787–799`, `bin/disjuntor.py:1622–1625,1753–1759`.

A busca em `bin/`, `.claude/` e `app/` também encontrou guardas de caminho e referências às seções em mensagens e docstrings. Outro leitor de conteúdo em `app/` ou `.claude/` está [nao verificado]. `bin/raia_agente.sh:29`, `bin/codex_pergunta.sh:270,810`, `.claude/settings.json:14–76`, `app/ponto/management/commands/supra_juiz.py:19`.

## Selos

Os seis diffs do anexo passaram no `git apply --check` contra a cópia. A execução integral dos selos, a ativação dos hooks, o carregamento das skills e o vínculo Git da cópia com o HASH informado estão [nao verificado]. `bin/tests/test_lei_akita.sh:44–47`, `bin/tests/test_suite_sh.sh:15–53`, `bin/tests/test_segredo_fora_do_argv.sh:31–36`, `bin/tests/test_agente_no_modelo.sh:26–28,290–345,355–400`, `bin/tests/test_teto_construtores_fonte_unica.sh:13–18,43–48`, `bin/tests/test_claude_md_regras_preservadas.sh:55–117`.

| Selo | Regra que o patch continua cobrando |
|---|---|
| LEI-AKITA | Cabeçalho na raiz, itens 1 a 13 uma vez cada nos blocos da raiz e das skills do mesmo alvo Git, literal de conduta no conjunto. O teste do literal continua textual. `bin/tests/test_lei_akita.sh:19–47,60–73`. |
| Suíte | Título canônico único em `suite-e-pistas`, mesmo recorte do comando e mesmo juiz para um único `--motivo` válido. Os casos negativos continuam passando pelo recortador. `bin/tests/test_suite_sh.sh:22–53,92–137`. |
| Segredo fora do argv | A mesma varredura passa pelo núcleo e pelas skills. Conserva a exceção existente para linhas com crase. O par de mutantes do HEAD cobre código e comentário em shell. `bin/tests/test_segredo_fora_do_argv.sh:19–36,51–57`. |
| Modelo de agente | Os blocos em `codex-e-agentes` continuam comparados ao disjuntor. Oito mutantes de texto passaram a apontar para a skill. `bin/tests/test_agente_no_modelo.sh:293–345,355–400`. |
| Teto de construtores | Compara a frase em `paradas-e-avais` e o recorte em `codex-e-agentes` à fonte única. Conserva os oito mutantes e impede que um recorte atravesse arquivos. `bin/tests/test_teto_construtores_fonte_unica.sh:13–18,32–75`. |
| Regras preservadas | A união passa a incluir as skills. Continua cobrando nomes, ponteiros, hashes de PISTA e os quatro mutantes. Conferi as 17 âncoras e hashes na cópia. O selo mede esses marcadores. `bin/tests/test_claude_md_regras_preservadas.sh:43–117`, `bin/tests/claude_md_regras.ref:1–115`, `bin/tests/pista_blocos.ref:1–17`. |

## Cobertura do inventário

Os números são do `CLAUDE.md` vivo. Cada nome de skill indica `.claude/skills/<nome>/SKILL.md`. Os desvios de alcance, texto e referência estão nas listas acima. `CLAUDE.md:1–540`, `app/docs/PROMPTS.md:3353`.

| Destino no rascunho | Linhas do `CLAUDE.md` vivo |
|---|---|
| `CLAUDE.md` | 1, 10–29, 35–38, 193, 255–264 até «a criterio.» |
| `mapa-sistema` | 2, 7–8, 74–83, 93–94, 186–189 |
| `front-ui` | 9, 206–207 |
| `raias-e-pouso` | 3–6, 39–40, 90–91, 131, 202–203, 315–328, 354–363, 371–376, 506–509 | [nao verificado]
| `cura-e-selos` | 30–34, 41–44, 62–71, 190–191, 194–201, 364–370, 444–469 |
| `validacao-do-calculo` | 45–61, 205, 504–505 |
| `infra-operacional` | 84–89, 92, 204, 208–210 |
| `suite-e-pistas` | 95–129, 132–144 | [nao verificado]
| `ponto-e-escala` | 145–172, 192, 510–511 |
| `crons-e-tabuleiro` | 173–179, 211–212, 243–254, 532–536 |
| `estrutural` | 180–185 |
| `cct-vigilantes-londrina` | 213–242 |
| `paradas-e-avais` | 72–73, 264 a partir de «VIRA AVISO», 265–312, 329–330 |
| `codex-e-agentes` | 331–353, 377–438 |
| `fila-e-dossie` | 313–314, 439–443, 470–474 |
| `dinheiro-e-exportacao` | 475–503 |
| `relato-e-pendentes` | 512–531, 537–539 até «Compacto e a funcao.» |
| `app/docs/LAPIDES.md` | 130 já tem a lápide 42 e `holerite` consta em `LABELS`. O plano antigo em 539–540 aponta para o mandato por família, com gatilho 20/20. `app/docs/LAPIDES.md:491–497`, `bin/regua.sh:23`, `app/docs/BACKLOG.md:1621`. |

## FILA

- **Duas filas.** As redações antigas de PARADA 6 e DINHEIRO 1 foram copiadas. Elas mandam lançar «aplicado, revise» em PENDENTES. A regra DUAS FILAS e o selo destinam a trilha do ato executado ao `FABRICANTE.md`. `CLAUDE.md:300–305,484–488,525–527`, `app/docs/FABRICANTE.md:96–99`, `app/core/tests/test_selo_pendentes_so_decisao.py:30–47`.
- **Roteamento e contador de raias.** A cópia ainda roteia a inteira de pouso para a VM por essa porta e já contém o medidor de raias. O pouso da rota nova em produção e a efetivação do portão da fila 2 com selo de pre-push estão [nao verificado]. `CLAUDE.md:99–103,321–323`, `bin/suite.sh:501–507`, `app/docs/BACKLOG.md:1944–1947`, `bin/raias_estado.py:117–124`, `bin/gerar_estado.py:213–224`.
- **Cron SUPRA_JUIZ.** A redação herdada «9 entradas, 1 por empresa» diverge da configuração da cópia, que declara três entradas por empresa e nove no total. A instalação em produção está [nao verificado]. `CLAUDE.md:250–252`, `app/config/crons.py:17,29–33,599–604`.
- **Gerador de contexto do Codex.** `bin/gerar_agents_md.py` aparece no BACKLOG como instrumento pendente dependente das antigas seções 2, 4, 4a e 4b. O arquivo não apareceu na cópia. `app/docs/BACKLOG.md:1102`, `app/docs/PROMPTS.md:1716`.

_9633 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
