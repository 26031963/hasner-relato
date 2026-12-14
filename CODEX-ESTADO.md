# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 23:51** · publicado em **13/12/2026 23:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 23:51 · sessao 23ff683b0f5b · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir as portas de escrita e reproduzir os seis casos pela entrada real | onde: app/ponto/services/fechamento.py:1122,1432 · app/folha/porta_export.py:647,1460

**BLOQUEIA**

1. **Falha de consulta vira dinheiro.** No C9 de 540 min com dobra autorizada, a lavra anterior tem **8 h de HE100**. Se a consulta falha, a regra manda preservar as 8 h e avisar o DP. A cópia converte a falha em `sem_decisao`, retém a HE e segue para gravar **0 h** no mensal e no `DiaPago`. Reproduzi em memória a mudança de estado. `x_aval.txt:3` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:468–489` · `app/ponto/motor_calculo_v2.py:1718,3313–3315,3403` · `app/ponto/services/fechamento.py:1432–1441,1476–1508`
2. **Testemunha pode carimbar ausência como medida.** Colaborador elegível com alguma lavra diária e período sem dia/base/estado publicado deve produzir `NÃO MEDIDO` e vetar o TXT. Em memória, o ramo publica `[]` quando a consulta está ausente (`None`), pois só acusa `False`. Com carimbo verde, linhas iguais à lavra passam. O modelo também aceita uma linha válida sem o `CRLF` final exigido pela forma canônica. `app/folha/porta_export.py:647–656,1473–1476,1552–1559` · `app/folha/export.py:551–565`
3. **TXT certo recusado por falta.** Uma falta aprovada com previsto zero, ao lado de HE medida, gera **8792 = 1 dia** pela regra de emissão. O conferente espera **0 dias**, pois consulta `DiaPago.horas_falta > 0`. Reproduzi a recusa em memória. A main montava o bloco pela ausência aprovada e seguia ao registro. `app/ponto/models.py:891–901` · `app/folha/export.py:169–185,851–855` · `app/folha/porta_export.py:1521–1533` · main `app/folha/views.py:265–269`
4. **Regressão no cron da Gestão.** Na 11 aberta, recusa automática vigente de 30 min acima de limite 20 deve resultar em **1 revogação com relavra**. Sai **0**, com rollback por `ordem_travas`. Reproduzi em memória: a porta toma Colaborador primeiro e o fechamento novo exige Empresa primeiro. Na main, a exigência se limitava à guarda da 09. `app/docs/CRONS.md:56–57` · `app/ponto/portas/he.py:151–167,460–461,542–550` · `app/ponto/services/fechamento.py:39–44,1122–1141,2249–2256` · main `app/ponto/services/fechamento.py:1119`
5. **Retrato da Gestão relavra a entregue.** Na 11 entregue, duas pontas de 10 min 24 s são um vetor em que a foto anterior soma **20 min** e a v6 publica **21 min** pelo arredondamento consolidado. Pelo veto do acervo, devem ficar os 20. O cron recalcula e sobrescreve o snapshot sem consultar entrega ou pagamento. A main já sobrescrevia a foto. `x_aval.txt:3` · `app/ponto/janela_he.py:203–225` · `app/ponto/services/he_pendente_lavrado.py:68–73,228–261` · `app/ponto/management/commands/lavrar_he_pendente.py:34–38`
6. **Aprovação individual pode repor mensal velho após a entrega.** A tela carrega **1,25 h**, outro ato grava e entrega **2 h**, e a aprovação salva o objeto inteiro carregado antes. Devem ficar **2 h** no mensal, mas o `save()` pode repor **1,25 h**, deixando TXT e `DiaPago` em 2 h. O furo já existia na main. Corrida em banco [nao verificado]. `app/ponto/views.py:1494–1504,1538–1539` · `app/ponto/services/fechamento.py:1650–1656`

**Portas, versão e prova**

- O veto cobre recálculo mensal e lavra avulsa elegíveis, retrato/backfill de `DiaPago`, cartório, retificação antes da primeira célula, `RetratoFolha` e as três entradas do TXT. Fora do recorte seguem as portas legadas, inclusive o backfill da 10. `app/ponto/services/fechamento.py:756,1005–1007,1155–1157` · `app/ponto/services/dia_pago.py:572–585,722–737` · `app/ponto/services/cartorio.py:1306–1324` · `app/ponto/portas/regen_exportada.py:266–286` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/ponto/tests/test_par_pelo_turno_acervo.py:231–249`
- O TXT exige tentativa vigente verde, versão HE igual à declarada e lista explicitamente vazia. Compara registros 10/11 por matrícula/rubrica com a lavra, usando a classificação do mensal gravado. O POST monta pelo recalculado e aprova o subconjunto gravado sem travas. Mover a montagem antes da aprovação conserva os objetos usados, mas **não garante o mesmo universo**. `ExportacaoRecusada` no registro marca rollback da aprovação e da auditoria. O POST segura Empresa da leitura ao registro. No comando, `--aplicar` também trava, mas o `NOVO` já está em disco se o segundo veto recusar. `app/folha/porta_export.py:1428–1457,1495–1559` · `app/folha/views.py:104,137,190–240,267–285` · `app/folha/management/commands/regerar_txt_dominio.py:65–68,102–133`
- **Reexportação:** com porta verde, a main registrava outra cópia e avisava na tela. A v6 recusa nova geração elegível se entregue ou paga. O histórico ainda baixa a cópia gravada. Ata usa a versão do cartório na impressão, com ausência omitida. HE aceita `>=6` quando a versão foi declarada para HE. Carimbo ausente, desconhecido ou mais novo que a declaração local recusa. main `app/folha/views.py:265–278` · `app/folha/views.py:138–145,554–568` · `app/ponto/services/cartorio.py:301–321,540–547,1431–1434` · `app/folha/porta_export.py:1552–1559`
- C37 tem conta manual **240 + 240 − 120 = 360 min**, repartidos em **120/240**. O teste TXT fixa o registro 10 em **125**, mas injeta a classificação e simula a aprovação. Falta prova da recusa **no segundo veto** com rollback real. O teste da ata chama `plano_b_no_dinheiro` sem congelar o relógio desse comando. Suíte Django, concorrência real e impacto 11/12 por empresa e colaborador [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81–100` · `app/folha/tests/test_porta_do_export.py:692–702,768–800` · `app/ponto/tests/test_ata_com_par_disjunto.py:97–105` · `app/ponto/management/commands/plano_b_no_dinheiro.py:125–128` · `app/ponto/services/fechamento.py:860`

**FILA**

1. `restaurar_fechamento` ainda repõe valores do snapshot fora da guarda, inclusive em entregue. Reabertura e invalidação ainda alteram status ou carimbos. São rotas legadas. `app/ponto/management/commands/desvio_o68b.py:184–199` · `app/ponto/services/fechamento.py:1659–1669,1723–1746,2041–2047,2086–2094`
2. Publicação do holerite usa a trava do lote. Pode cruzar a janela protegida pela trava da empresa. A publicação ficou fora do brief. `app/holerite/management/commands/processar_lote_holerite.py:124–147` · `x_brief_v6_4.md:33`
3. `diff_extrato_parcial` recalcula HE com um motor para a janela inteira, sem resolver por fatia. O extrato da tela lê `DiaPago`, o painel soma o mensal e a API usa o espelho. Outro leitor financeiro recalculando pela regra antiga [nao verificado]. `app/relatorios/management/commands/diff_extrato_parcial.py:60–75` · `app/relatorios/views.py:552–557` · `app/inteligencia/views.py:113–126` · `app/api/views.py:1298–1305`

## 13/12 23:51 · sessao 9d51059c64a3 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 8 | fila 1 | proximo: corrigir a perda na virada e repetir pela porta do fechamento | onde: app/ponto/motor_calculo_v2.py:2896

### BLOQUEIA

1. **Duas jornadas no mesmo dia.** Com previsto de 240 min, `08–12` e `16–20` fecham separados pelo juiz. Devido **HE50/100 = 0/0**. Sai **120/120** e, na janela de dois dias da sonda, **4 h de DSR** em vez de zero. O agrupamento usa a data como chave. `app/docs/PROMPTS.md:2852` · `app/ponto/motor_calculo_v2.py:3097–3104,3175–3192`
2. **Virada perde 240 min.** Corte 21, `20/10 20h → 21/10 05h`, seguido de `08h30–12h30`. A comp. 10 usa v4 e separa o primeiro par pelo teto. A 11 usa v6, fecha esse par de contexto e faz o segundo herdar 20/10. Devido na 11 **240 min** pelo segundo par. Sai **0**. Repeti a perda na troca Comercial → 12x36 dentro da 11, com os dois juízos. `app/ponto/services/cartorio.py:162–167,301–321` · `app/ponto/services/fechamento.py:382–395,980` · `app/ponto/motor_calculo_v2.py:2896–2916,2943–2946`
3. **As 26 h cabem no juiz, mas a saída fica fora da carga.** `20/11 23h30 → 22/11 01h30`, janela de HE desligada. Devido **1.560 min**, C9 e **HE 0/0**. Com o lote completo o motor confirma. Com a carga do fechamento, sai **0 min**, turno aberto. `app/ponto/janelas.py:9–18` · `app/ponto/services/fechamento.py:323,415–417,878–880` · `app/ponto/turnos.py:1513–1519`
4. **Prorrogação noturna se perde entre pares.** CCT com prorrogação, `22–05` e `06–09` no mesmo grupo financeiro. Devido **600 min noturnos de relógio**, dos quais **120/60** nas faixas de HE. Sai **420**, com **0/0 noturnos nas faixas**. `app/docs/LEIS.md:85` · `app/ponto/motor_calculo_v2.py:107–118,1184–1188,1224–1246`
5. **C9 some da Gestão em dia de dobra.** Com marco `20–00` e batidas `20–05`, o par fica fechado com **540 min trabalhados e HE 0/0**. Devidos **300 min de pendência** após o marco. A publicação sai **vazia**, e a Gestão omite o dia. `app/docs/PROMPTS.md:3668` · `app/ponto/motor_calculo_v2.py:1832–1833,2132–2151,3315–3329` · `app/ponto/services/he_pendente_lavrado.py:100–107`
6. **Falha na consulta vira valor gravável.** Par de **240 min**, previsto **210**, foto da decisão indisponível. Devido **preservar a lavra e encaminhar ao DP**. Sai **HE50 de 30 min** com a consulta marcada como falha, e o fechamento consome a rubrica. `x_aval.txt:3` · `app/ponto/motor_calculo_v2.py:2145,2158–2175` · `app/ponto/services/fechamento.py:1234–1240,1407–1409`
7. **Hunk fora do aval no feriado.** O aval preserva o a6 da main, mas o C38 da candidata introduz uma exceção para vão de **6 h exatas**. Com dobra, `20–00` e `06–10`, deviam ficar **480 min em D**. A candidata põe **240 em D e 240 em D+1**, retirando **240 min da HE100 de feriado** no vetor. Censo integral dos demais avais [nao verificado]. `x_aval.txt:2` · `app/docs/PROMPTS.md:3481,3609` · `app/ponto/motor_calculo_v2.py:2914–2915,3405–3408`
8. **Trecho fechado de turno aberto perde noturno.** `19h E, 01h S, 02h E`, pausa declarada e saída final ausente. Devido no trecho fechado **360 trabalhados e 180 noturnos de relógio**. Sai **360 e 0**. O crédito do aberto copia trabalhado e base, deixando o noturno no período temporário. `app/docs/LEIS.md:85,158` · `app/ponto/motor_calculo_v2.py:3063–3089`

### FILA

- **Pausa curta.** Cadastro de **60 min**, pausa batida de **50**. Devidos **10 min de indenização**, sai **0** pela tolerância legada. A lei encaminha essa correção para INTERVALO. `app/docs/LEIS.md:80` · `app/ponto/motor_calculo_v2.py:3363–3370`

Em memória, um par deu **30/0**. O C37 com dois deu **120/240** e **6 h de DSR**. Três pares julgados injetados deram **120/90** nas duas rodadas. A pausa sem batida no vetor de 12 h deu **HE 0/0 e intra 60 min**. `app/ponto/motor_calculo_v2.py:2158–2175,2219,3175–3192,3348–3370`

Mensal e DiaPago leem as faixas do motor. O espelho lê o pago da lavra e ainda consulta o juiz legado para o realizado. Igualdade com a ata e a Gestão, repetição das escritas, paridade integral de 08–10 e dos demais motores, e impacto real de 11–12 [nao verificado]. `app/ponto/services/fechamento.py:1234–1240` · `app/ponto/services/dia_pago.py:202–216` · `app/ponto/services/espelho.py:620,829–837`

## 13/12 23:49 · sessao 9f11f40ca002 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a valoração da HE da 09 sobre os pares históricos antes do DSR | onde: app/ponto/motor_calculo_v2.py:3097

## 1. O que a medida antiga mediu

A sonda antiga rodou o serviço real três vezes por competência. Passou `versao_he=0` para `por_par`, `None` para `declarada` e `VERSAO_HE_POR_JORNADA` para `por_jornada`. Usou `somente_leitura=True`, `calcular_devido=True`, `lavrar_dias_pagos=False` e rollback por passagem. O script também gravava o JSON em `/sombra/impacto_he_c2.json`. `x_sonda_que_mediu.py:8,18–32,53–55` [nao verificado]

Na 09, os três retornos tinham 712 colaboradores. `declarada` e `por_par` coincidiram nos campos comparados. `por_jornada` mudou `col570`, `col820` e `col876`, com **+18,03 h de HE** e **+23,6846 h de reflexo no DSR**. A comparação operou sobre os campos mensais devolvidos. A igualdade dos pares, dias de jornada, pausas e decisões entre as passagens antigas está **[nao verificado]**. Esses números valem como diferença entre duas execuções completas da medida antiga. O delta isolado da valoração sobre o mesmo pareamento está **[nao verificado]**. `x_medida.txt:9–14` · `x_sonda_que_mediu.py:33–52`

**Nesta cópia, a chamada antiga deixou de caber na assinatura do serviço.** `recalcular_fechamento_mes` já não recebe `versao_he`. A fábrica tira a versão da competência empresarial. A 09 resolve para a versão 1, e a versão 6 começa na 11 e habilita a passagem para a classe exata `Motor12x36ComEscala` no ciclo `12x36`. `app/ponto/services/fechamento.py:663–668,971–988` · `app/core/regua_cct.py:428–444` · `app/ponto/services/cartorio.py:161–167,304–321` · `app/ponto/motor_calculo_v2.py:899–905`

Um patch em memória que antecipasse o horizonte da versão 6 para `2026-09` faria a fábrica aceitar a passagem nova. Ele também mudaria a leitura dos papéis da ata, o tratamento do teto no pareamento, a atribuição de dia na virada, a leitura das decisões de HE e o tratamento de pausas e noturno. O DSR dessa execução completa seria calculado **depois** da valoração nova. A versão 6 continuaria excluída da consulta padrão de versão do cartório. Esse patch serve para comparar as passagens completas. Quais desses efeitos apareceriam nos três casos raspados nesta árvore está **[nao verificado]**. `app/ponto/services/cartorio.py:304–321` · `app/ponto/motor_calculo_v2.py:1049–1066,1184–1190,2705–2717,2801–2810,2896–2916,3097–3112,3182–3199`

O item 2 do laudo procede. No ramo histórico, o par pode ter segmento e base de HE sem `particao_do_par`. `_apurar_he_por_jornada` exige `particao_do_par['autorizadas']` para valorar o par. Chamá-la depois de `calcular_mes` deixaria o reflexo semanal com os valores de HE que o DSR já somou. Para o terceiro lado falta uma entrada na passagem mensal que entregue à função a partição autorizada, com lastro nos mesmos pares, dias, pausas e decisões da 09, e aplique a valoração antes do DSR. `app/ponto/motor_calculo_v2.py:310,2132–2151,2158–2175,3097–3112,3182–3199,3327–3383`

## 2. Sonda de leitura para 09/2026

Execute o bloco a partir de `app/` desta cópia, em ambiente já conectado à rede da sombra e com a credencial `leitor` provisionada. O comando recebe o código em memória e imprime JSON por linha. O lançador `bin/sonda_leitura.sh` altera a role, reaplica concessões e copia a sonda para um arquivo, por isso o bloco entra diretamente no Django. A inicialização suprime a criação do diretório e dos arquivos de log dos settings. `bin/sonda_leitura.sh:111–160,217–240` · `app/config/settings/sombra.py:29–51` · `app/config/settings/saas.py:118–139,161–163`

O universo é o do serviço para **cada empresa da sombra**, com uma linha por colaborador e os campos canônicos, excluídos mês e ano. Zero sai como zero, e a ausência de valor sai como `null` com motivo. O terceiro lado também sai como `null` com o motivo do bloqueio. A sonda imprime parciais por empresa, compara o SHA-256 de todo o `FechamentoMensal` e do `DiaPago` da 09 antes e depois, e usa uma nova transação de leitura para o hash final, que também pode acusar mudança concorrente. O `rc` é `3` quando os dois lados disponíveis e os hashes fecham, `2` em falha de leitura, ausência ou diferença de hash, e `124` no corte. O limite externo encerra o processo em até 60 minutos. Sintaxe e emissão parcial com falhas simuladas conferidas em memória. Execução na sombra, duração real e hashes resultantes **[nao verificado]**. `app/ponto/services/fechamento.py:541–603,663–691,756–762,802–815,1402–1408,2184–2188` · `app/ponto/portas/regen_exportada.py:77–84` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78` · `app/ponto/models.py:319–324`

```bash
timeout --kill-after=5s 3595s python -B -u -c '
import hashlib
import json
import logging
import os
import time
from collections import Counter
from contextlib import contextmanager
from importlib import import_module
from unittest.mock import patch

ANO, MES, LOTE = 2026, 9, 64
PRAZO = time.monotonic() + 55 * 60
CORTE = "prazo da apuracao esgotado"
TERCEIRO = "sem porta de HE por jornada sobre os pares historicos antes do DSR"


class PrazoAtingido(BaseException):
    pass


class FalhaSQL(Exception):
    pass


def emitir(tipo, **dados):
    print(json.dumps({"tipo": tipo, **dados}, cls=DjangoJSONEncoder,
                     ensure_ascii=True, sort_keys=True), flush=True)


@contextmanager
def foto():
    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = 45000")
            cursor.execute("SELECT current_database(), current_user, current_schema()")
            identidade = cursor.fetchone()
            cursor.execute("SHOW transaction_read_only")
            if identidade != ("sombra", "leitor", "juliani") or cursor.fetchone() != ("on",):
                raise RuntimeError("conexao inesperada")
        yield


def hash_linhas(qs):
    digest = hashlib.sha256()
    total = 0
    for linha in qs.order_by("pk").values_list().iterator(chunk_size=2000):
        serial = json.dumps(linha, default=str, sort_keys=True, ensure_ascii=True)
        digest.update((serial + "\n").encode("utf-8"))
        total += 1
    return {"linhas": total, "sha256": digest.hexdigest()}


def hashes():
    return {"FechamentoMensal": hash_linhas(FechamentoMensal.objects.all()),
            "DiaPago_09": hash_linhas(DiaPago.objects.filter(mes=MES, ano=ANO))}


def tentativa(ler):
    falha_sql = False

    def observar(execute, sql, params, many, context):
        nonlocal falha_sql
        if time.monotonic() >= PRAZO:
            raise PrazoAtingido()
        try:
            return execute(sql, params, many, context)
        except Exception:
            falha_sql = True
            raise

    try:
        if time.monotonic() >= PRAZO:
            raise PrazoAtingido()
        with transaction.atomic():
            with connection.execute_wrapper(observar):
                valor = ler()
            if falha_sql:
                raise FalhaSQL()
        return valor, None
    except PrazoAtingido:
        return None, CORTE
    except Exception as exc:
        return None, f"falha em SQL ({type(exc).__name__})" if falha_sql else type(exc).__name__


def devido(empresa, ids, agora):
    valores, erro = tentativa(lambda: recalcular_fechamento_mes(
        MES, ANO, empresa_id=empresa, colaborador_ids=ids, agora=agora,
        somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False,
        propagar_falha=True,
    ))
    if erro is None:
        return {cid: (valores.get(cid), None) for cid in ids}
    if len(ids) == 1 or erro == CORTE:
        return dict.fromkeys(ids, (None, erro))
    meio = len(ids) // 2
    return devido(empresa, ids[:meio], agora) | devido(empresa, ids[meio:], agora)


def motivo_ausencia(valores, erro, motivo_sem_linha):
    if erro:
        return erro
    if valores is None:
        return motivo_sem_linha
    faltam = [r for r in RUBRICAS if valores.get(r) is None]
    return "sem valor em " + ", ".join(faltam) if faltam else None


def medir_empresa(empresa, pessoas, agora):
    chave = {"empresa": empresa, "competencia": "2026-09"}
    emitir("universo_empresa", **chave, universo=len(pessoas))
    ausencias = Counter()
    cortou = False
    for inicio in range(0, len(pessoas), LOTE):
        lote = pessoas[inicio:inicio + LOTE]
        respostas = devido(empresa, [c.pk for c in lote], agora)
        for colab in lote:
            g, erro_g = tentativa(lambda: valores_do_gravado(colab, MES, ANO))
            d, erro_d = respostas[colab.pk]
            motivo_g = motivo_ausencia(g, erro_g, "sem FechamentoMensal gravado")
            motivo_d = motivo_ausencia(d, erro_d, "servico sem resposta para o colaborador")
            ausencias["gravado"] += int(motivo_g is not None)
            ausencias["devido_09"] += int(motivo_d is not None)
            cortou |= CORTE in (erro_g, erro_d)
            emitir("colaborador", **chave, colaborador=f"col{colab.pk}",
                   rubricas={r: {"gravado": (g or {}).get(r),
                                 "devido_09": (d or {}).get(r),
                                 "devido_he_jornada": None} for r in RUBRICAS},
                   motivos={k: v for k, v in {
                       "gravado": motivo_g, "devido_09": motivo_d,
                       "devido_he_jornada": TERCEIRO}.items() if v})
        emitir("parcial_empresa", **chave, universo=len(pessoas),
               linhas=min(inicio + LOTE, len(pessoas)), sem_resposta=dict(ausencias))
    emitir("fim_empresa", **chave, universo=len(pessoas), linhas=len(pessoas),
           sem_resposta={**ausencias, "devido_he_jornada": len(pessoas)})
    return bool(sum(ausencias.values())), cortou


def rodar():
    agora = timezone.now()
    antes = None
    falhou = cortou = False
    try:
        with foto():
            antes = hashes()
            emitir("hash_antes", **antes)
            empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
            emitir("escopo", competencia="2026-09", empresas=empresas, instante=agora)
            if not empresas:
                raise RuntimeError("sombra sem empresas")
            for eid in empresas:
                try:
                    with transaction.atomic():
                        pessoas = list(universo_da_competencia(MES, ANO, eid)
                                       .only("pk").order_by("pk"))
                except Exception as exc:
                    emitir("fim_empresa", empresa=eid, universo=None,
                           motivo=f"universo indisponivel ({type(exc).__name__})")
                    falhou = True
                    continue
                falha_empresa, corte_empresa = medir_empresa(eid, pessoas, agora)
                falhou |= falha_empresa
                cortou |= corte_empresa
    finally:
        if antes is not None:
            try:
                with foto():
                    depois = hashes()
                emitir("hash_depois", **depois, iguais=(antes == depois))
                falhou |= antes != depois
            except Exception as exc:
                emitir("hash_depois", estado="[nao verificado]", motivo=type(exc).__name__)
                falhou = True
    if cortou:
        return 124
    return 2 if falhou else 3


def sem_criar_diretorio(caminho, *args, **kwargs):
    if os.fspath(caminho) != "/app/logs":
        raise RuntimeError("criacao de diretorio recusada")


os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
with patch.object(os, "makedirs", sem_criar_diretorio):
    cfg = import_module("config.settings.sombra")
cfg.LOGGING_CONFIG = None
logging.disable(logging.CRITICAL)
db = cfg.DATABASES["default"]
if (db["NAME"], db["USER"], db["HOST"]) != ("sombra", "leitor", "sombra_db"):
    raise SystemExit("configuracao de leitura da sombra esperada")
opcoes = db.setdefault("OPTIONS", {})
opcoes["options"] = (opcoes.get("options", "") +
                      " -c default_transaction_read_only=on").strip()
opcoes["connect_timeout"] = 10

import django
django.setup()

from django.core.serializers.json import DjangoJSONEncoder
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from colaboradores.models import Empresa
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.models import DiaPago, FechamentoMensal
from ponto.portas.regen_exportada import valores_do_gravado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

RUBRICAS = tuple(r for r in CAMPOS if r not in ("mes", "ano"))
try:
    rc = rodar()
except Exception as exc:
    emitir("falha", estado="[nao verificado]", motivo=type(exc).__name__)
    rc = 2
emitir("fim", rc=rc, motivo_terceiro=TERCEIRO)
raise SystemExit(rc)
'
```

## 3. Reexportação do TXT

- **Nesta cópia, sim, para empresa e competência com fatia elegível à HE por jornada.** A view recusa se a competência já foi entregue ou paga, antes de abrir a conferência. `conferir_emissao_he` repete a guarda, e `ExportacaoDominio.registrar` a chama sob transação antes de criar o registro. Fora da elegibilidade, a conferência de HE devolve vazio. A 09 fica fora desse veto novo pelo horizonte da versão 6. `app/folha/views.py:133–145,227–236` · `app/folha/porta_export.py:1537–1559` · `app/folha/models.py:178–198` · `app/ponto/services/fechamento.py:1915–1941` · `app/ponto/services/cartorio.py:161–167`
- **Na cópia identificada no RELATO como `main` `96ad814d3`, a entrega anterior por si só não barrava a emissão.** A porta liberava pelo estado `PRONTA`. Depois disso, o registrador criava outro registro com `reexportacao=True` se já houvesse um, e a view devolvia o TXT com aviso. A ponta atual da referência `main` está **[nao verificado]**. `app/docs/RELATO.md:4269` · `96ad814d3:app/folha/porta_export.py:847–859,1393–1429` · `96ad814d3:app/folha/models.py:174–188` · `96ad814d3:app/folha/views.py:133–140,264–279`

## 13/12 23:48 · sessao cd170a42095c · ESPURIA-TELA-RETRATADA-UM-JEITO · leitura · origem=Code

RESUMO: verde (pousa como está, com a linha de fila) | proximo: registrar o achado no ESMERIL e seguir pelos portões de pouso | onde: app/colaboradores/legenda_calendario.py:48

1. **Vai para a fila.** A classificação já existia na main, conforme o dado fornecido. O diff corrigiu o texto e conservou o agrupamento. O c6 aponta uma categoria enganosa no JSON consultivo, fora dos gatilhos do PRINCÍPIO: dinheiro, exportada, corrupção ou mistura silenciosa de dado, irreversibilidade, regressão da volta, bug provado no caminho da fatia ou entrega obrigatória pendente. Resposta efetiva do Copiloto em produção e suíte inteira da candidata [nao verificado]. `x_diff_legenda.txt:5` `x_laudo_c6.md:3` `app/api/views_mensageria.py:1784` `CLAUDE.md:162–172`

2. **O contrato é a exibição da marcação crua.** A volta cobre calendário, espelho e PDF. O app do colaborador fica na fatia 2. Alinhar a classificação recebida pelo Copiloto fica fora da entrega obrigatória desta fatia. `x_backlog.txt:2268` `app/docs/BACKLOG.md:2268` `app/docs/RELATO.md:7841`

3. **Cura para a fila, na fonte.** Renomear a chave altera o JSON e exige ajustar os dois testes que a leem. Qualificar só a descrição já foi feito e conserva a categoria. Mover o verbete genérico para outra lista e reservar em `DECISOES` um verbete para o **ícone e tooltip da retratação humana** resolve toda a classe apontada pelo c6. O selo de sinais deve conferir os verbetes humanos em vez de contar a frase no HTML. O selo do veredito continua cobrando `Dia decidido` na chave, e o de colaboradores deve incluir a nova lista na paridade de rótulos e buscar nela a hora riscada. A grade já aplica a lei: riscado para toda retratada, sinal de decisão somente com `b.decisao`. `app/colaboradores/legenda_calendario.py:28–48` `app/core/tests/test_selo_espelho_sinais.py:97–112` `app/core/tests/test_selo_marca_do_veredito.py:132–143` `app/colaboradores/tests/test_legenda_calendario.py:14–35` `app/colaboradores/tests/test_e4cal_l1_r8_rodape_le_o_nucleo.py:74` `app/templates/colaboradores/partials/_calendario_grade.html:140` `app/docs/TICKETS.md:1257`

A ponte, o cliente e o contexto repassam o JSON ao prompt. O teste de mensageria cobra o bloco, e o golden usa o payload inteiro. Na fila, um RED na rota real deve exigir o riscado genérico fora de `decisoes_humanas` e o sinal humano dentro. Isso cobre a classificação que escapou ao teste de texto e dispensa uma terceira volta desta obra por esse achado. `app/api/views_mensageria.py:1783–1786` `mensageria/nucleo/core_client.py:311–313` `mensageria/nucleo/ferramentas.py:430` `mensageria/nucleo/ferramentas.py:750–765` `mensageria/nucleo/copiloto.py:379` `mensageria/nucleo/tests/test_ferramenta_legenda.py:16–27` `eval/oraculo.py:73` `eval/golden.py:169–172` `app/colaboradores/tests/test_legenda_calendario.py:40–45` `CLAUDE.md:168–172`

## 13/12 23:47 · sessao bcc080035f37 · O143 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar RED-CERTO e suíte com Django | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:451

### Entrega

- **K1.** Quando a C3 está gravada e a C14 falha, a lista vazia conserva o retrato e exibe `C14 sem medida` no HTML e no PDF. O teste também cobre o retorno `None` antes da lavra e depois de uma lavra completa com as duas medidas vazias. `app/escala/services/cadastro_realidade.py:1062` · `app/templates/escala/cadastro_x_realidade.html:17` · `app/escala/views.py:539` · `app/escala/tests/test_o143_batida_sem_vinculo.py:451`
- **K2.** Todo dia com C14 consulta o juiz. A lista reaproveita a cobertura do próprio carregador de `InsumosDoDono`, retira a C14 dos dias corrigidos e publica na C13 a resposta atual do juiz. Os testes cobrem C14 isolada, correção parcial e C14 com C13. `app/escala/services/cadastro_realidade.py:1230` · `app/escala/services/cadastro_realidade.py:1254` · `app/escala/tests/test_o143_batida_sem_vinculo.py:485` · `app/escala/tests/test_o143_batida_sem_vinculo.py:512`
- **K3.** O escritor e o seletor usam a mesma definição do texto. O formato completo identifica a pauta nova na deduplicação e na contagem do vigia, inclusive após perda de privilégio do autor. A prévia consulta esse seletor sem resolver o autor. O E4 voltou ao filtro só por argumentos nomeados e conserva `AmbienteDaFonte` para carregar a definição compartilhada. `app/chamados/services/fabrica_da_celula.py:306` · `app/chamados/services/fabrica_da_celula.py:326` · `app/chamados/services/fabrica_da_celula.py:390` · `app/chamados/management/commands/vigiar_fio_morto.py:205` · `app/escala/management/commands/lavrar_previsto_cego.py:84` · `app/chamados/tests/test_e4_c20.py:56` · `app/chamados/tests/test_e4_c20.py:89`
- **K4.** O teste de falha na escrita da pauta voltou a conferir `data_ref == HOJE`. `app/escala/tests/test_o143_batida_sem_vinculo.py:380`

### RED e validação

Os seis testes E4 passaram. A checagem AST da ordem trava, consulta e escrita passou com `SimpleTestCase` substituído em memória. O teste de integração de O143 parou na importação de `django.contrib`. Sua execução com banco, a renderização real de HTML/PDF, a suíte integral e os efeitos em produção ficam **[nao verificado]**. `app/chamados/tests/test_e4_c20.py:18` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:265` · `app/escala/tests/test_o143_batida_sem_vinculo.py:5`

As sondas executaram os serviços da cópia com dublês em memória. Cada sonda falhou na base, passou na candidata e voltou à mesma falha com seu mutante. Os cinco patches passaram em `git apply --check`. `app/escala/services/cadastro_realidade.py:1062` · `app/escala/services/cadastro_realidade.py:1230` · `app/escala/services/cadastro_realidade.py:1256` · `app/chamados/services/fabrica_da_celula.py:312`

| Regra | Falha observada na base e no mutante | Asserção correspondente |
|---|---|---|
| K1 | A lista retornou `None` apesar de a C3 estar gravada | `app/escala/tests/test_o143_batida_sem_vinculo.py:462` |
| K2 isolada | A C14 de 07/10 continuou na lista após corrigir somente aquele dia | `app/escala/tests/test_o143_batida_sem_vinculo.py:503` |
| K2 com C13 | A C13 ficou `CADASTRO` onde o juiz respondeu `BATIDA` | `app/escala/tests/test_o143_batida_sem_vinculo.py:530` |
| K3 texto | A pauta manual foi contada e bloqueou a entrega. Resultado `(1, False)` em vez de `(0, True)` | `app/escala/tests/test_o143_batida_sem_vinculo.py:584` |
| K3 prévia | O dublê registrou `INSERT INTO auth_user` com o usuário `sistema` ausente | `app/escala/tests/test_o143_batida_sem_vinculo.py:308` |

### Mutantes

**K1.** Recoloca o retorno antecipado quando a lista está vazia. `app/escala/services/cadastro_realidade.py:1062`

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1060,7 +1060,7 @@
     d = ler_lavra() or {}
     por_colab = d.get('por_colab') or {}
     c14_sem_medida = not cego_meta['sem_medida'] and cego_meta['c14_sem_medida']
-    if not por_colab and not cad and not c14_sem_medida:
+    if not por_colab and not cad:
         return None
     ids = {int(k) for k in por_colab} | set(cad)
     vinc = _vinculos(sorted(ids), hoje)
```

**K2, C14 isolada.** Restringe a consulta obrigatória aos dias com mais de uma assinatura. `app/escala/services/cadastro_realidade.py:1230`

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1227,7 +1227,7 @@
     resp, col, ins, cxr_do = {}, {}, {}, None
     for (cid, k), assinaturas in sorted(por_dia.items()):
         itens = [a for a in assinaturas if a['codigo'] in DONO_PELO_JUIZ]
-        tem_c14 = any(a['codigo'] == 'C14' for a in itens)
+        tem_c14 = len(assinaturas) > 1 and any(a['codigo'] == 'C14' for a in itens)
         if not tem_c14 and len({a.get('dono_do_dia') for a in itens}) <= 1:
             if itens:
                 dono_lavrado = _dono_resolvido([(i['codigo'], i.get('dono_do_dia')) for i in itens])
```

**K2, C14 com C13.** Faz a C13 herdar o dono que a C14 trouxe da lavra. `app/escala/services/cadastro_realidade.py:1256`

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1256,6 +1256,8 @@
         for a in assinaturas:
             if a['codigo'] == 'C14' and not cadastro_do_dia(cid, dia)['sem_vinculo_no_dia']:
                 cad[cid].remove(a)
+            elif tem_c14 and a['codigo'] == 'C13':
+                a['dono_do_dia'] = next(i['dono_do_dia'] for i in itens if i['codigo'] == 'C14')
             else:
                 a['dono_do_dia'] = dono
         if not cad[cid]:
```

**K3, texto.** Volta a reconhecer a pauta nova só pelo prefixo. `app/chamados/services/fabrica_da_celula.py:319`

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -316,14 +316,10 @@
 
     from pautas.models import ANCORA_COLAB, Pauta
 
-    data = r'[0-9]{2}/[0-9]{2}/[0-9]{4}'
-    batida_sem_vinculo = (re.escape(PAUTA_BATIDA_SEM_VINCULO)
-                         .replace(r'\{nome\}', '.*')
-                         .replace(r'\{dia\}', data)
-                         .replace(r'\{prazo\}', data))
+    batida_sem_vinculo = re.escape(PAUTA_BATIDA_SEM_VINCULO.partition('. ')[0] + '.')
     q = Pauta.objects.vivas() if vivas else Pauta.objects.all()
     return q.filter(
-        texto__regex=rf'\A(?:{re.escape(PAUTA_SEM_TURNO)}|{batida_sem_vinculo}\Z)',
+        texto__regex=rf'\A(?:{re.escape(PAUTA_SEM_TURNO)}|{batida_sem_vinculo})',
         ancora_tipo=ANCORA_COLAB, destinatario_departamento='dp', pai__isnull=True,
     )
 
```

**K3, prévia.** Reintroduz no seletor a resolução de autor que pode criar o usuário `sistema`. `app/chamados/services/fabrica_da_celula.py:312` · `app/core/utils.py:18`

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -315,7 +315,9 @@
     import re
 
     from pautas.models import ANCORA_COLAB, Pauta
-
+    from pautas.services import autor_sistema
+
+    autor_sistema('ti')
     data = r'[0-9]{2}/[0-9]{2}/[0-9]{4}'
     batida_sem_vinculo = (re.escape(PAUTA_BATIDA_SEM_VINCULO)
                          .replace(r'\{nome\}', '.*')
```

## 13/12 23:45 · sessao 184bc72f2c5c · ESPURIA-TELA-RETRATADA-UM-JEITO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: retirar a hora riscada genérica de `decisoes_humanas` e testar o JSON entregue ao Copiloto | onde: app/colaboradores/legenda_calendario.py:48

1. **O texto foi corrigido. A classificação no Copiloto ainda bloqueia.** O `quer_dizer` e o tooltip da legenda coincidem. A grade risca toda retratada e mostra o ícone e o tooltip de autoria, data e motivo somente quando `b.decisao` vem da retratação humana vigente. A apuração exclui as retratadas. O JSON, porém, ainda agrupa o verbete genérico `hora riscada` em `decisoes_humanas`, e essa chave chega ao prompt. Assim, a descrição distingue os casos, mas a categoria ainda apresenta o riscado como sinal humano. A resposta efetiva do Copiloto em produção fica [nao verificado]. `app/colaboradores/legenda_calendario.py:31` `app/templates/colaboradores/partials/_calendario_legenda.html:27` `app/templates/colaboradores/partials/_calendario_grade.html:140` `app/ponto/services/retratar_humano.py:98` `app/ponto/turnos.py:3026` `app/colaboradores/legenda_calendario.py:48` `app/api/views_mensageria.py:1784` `mensageria/nucleo/ferramentas.py:765` `mensageria/nucleo/copiloto.py:379`

2. **Outro texto.** O procedimento que o Copiloto consulta fala de autoria e motivo no caso específico de correção validada pelo administrador. A seção de ponto do Manual do Administrador tampouco atribui toda retratação a uma pessoa. `mensageria/nucleo/cards/procedimento_corrigir_batida.md:26` `mensageria/nucleo/cards/procedimento_corrigir_batida.md:29` `app/templates/core/manual.html:142` `app/templates/core/manual.html:148`

3. **Testes.** Os dois ajustes de montagem preservaram as asserções. A caracterização mantém o mesmo dublê e passa a aceitar o atributo ausente com `create=True`. A sondagem só acrescenta `timestamp` ao dublê. O `c6_01-texto-antigo` teve uma única falha, no teste novo que compara os textos e exige a distinção. A asserção exata registrada no traceback fica [nao verificado]. `app/ponto/tests/test_caracterizacao_espelho_unit.py:36` `app/ponto/tests/test_caracterizacao_espelho_unit.py:48` `app/ponto/tests/test_resolver_f1a_grade.py:87` `app/ponto/tests/test_resolver_f1a_grade.py:102` `app/colaboradores/tests/test_legenda_calendario.py:32` `x_red.txt:20` `x_red.txt:21`

4. **Mutantes 01 e 02.** Sim, na rodada anexada. A candidata passou os 183 testes. O 01 teve 14 falhas, incluindo os casos de madrugada na borda. O 02 teve uma falha, no caso das duas marcas no mesmo minuto. Os dois resumos registram falhas sem erros de montagem. `x_red.txt:2` `x_red.txt:3` `x_red.txt:10` `x_red.txt:16` `x_red.txt:18` `x_red.txt:19` [nao verificado]

## 13/12 23:43 · sessao 1d35a75d5746 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde 2 | proximo: certificação pelo Code e pelo opus verificador | onde: app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:67

- **K1.** Renomeei o auxiliar para `lavrar_testemunha` e atualizei as três chamadas. Na inspeção dos testes alterados pela volta 4, ele era o único auxiliar com prefixo `test`. Execução da classe e do restante da suíte [nao verificado]. [Definição](folha/tests/test_porta_do_export.py:677) · [Chamadas](folha/tests/test_porta_do_export.py:734), [753](folha/tests/test_porta_do_export.py:753), [772](folha/tests/test_porta_do_export.py:772)
- **K2.** Reproduzi o `SyntaxError: 'return' outside function` na base. O teste agora executa o recorte real dentro de uma função, passa pela conferência com um dublê e preserva as três asserções originais. **Sem banco, 2 de 2 passaram.** [Retorno que causava o erro](folha/views.py:236) · [Recorte executado](ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:49) · [Testes](ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:67)
- **RED-CERTO.** O mutante remove a chamada de `conferir_emissao_he` e o retorno de recusa. Em memória, o teste novo falhou porque `count()` foi chamado uma vez. O teste original passou. `git apply --check` aceitou o patch abaixo. [Conferência removida pelo mutante](folha/views.py:231) · [Asserção que matou o mutante](ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:76)

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -228,12 +228,6 @@
 
         linhas, _ = montar_linhas_export(empresa, mes, ano, itens=_itens, fechamentos=_fechs_lido)
         conteudo = conteudo_do_txt(linhas)
-        recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
-        if recusa:
-            from core.respostas import resposta_acao
-            from django.urls import reverse
-
-            return resposta_acao(request, ok=False, msg=recusa, redirect_url=reverse('folha:exportar'))
         _n_auto = _apv.count()
         if _n_auto:
             from ponto.services.fechamento import aprovar_lote
```

## 13/12 23:42 · sessao ceeb5cd3fcc2 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 1 | proximo: medir os dois lados da 09 e habilitar a valoração por jornada antes do DSR | onde: app/ponto/motor_calculo_v2.py:3097

### 1. O que a medida antiga provou

O anexo registra 712 colaboradores em cada lado na 09, com três diferenças entre `por_jornada` e `por_par`: `col570`, `col820` e `col876`. O total mudou em **+18,03 h de HE**, com **+23,6846 h de reflexo no DSR**. O hash informado do mensal ficou igual. O relato confirma que a simulação usou a função real. O script `x_sonda_que_mediu.py`, o patch exato e a identidade dos pares em cada lado da execução antiga estão [nao verificado]. `x_medida.txt:9–14,27` · `app/docs/RELATO.md:4795–4797`

Nesta cópia, há um caminho demonstrável para **rodar a versão 6 inteira em memória**. Antecipar apenas o horizonte da versão 6 para `2026-09` faz a fábrica mensal escolher HE v6 no lugar de v1 na 09. A v6 continua excluída da seleção da versão do cartório. A ativação alcança apenas a classe exata `Motor12x36ComEscala` no ciclo `12x36`. A sonda anexa da 11/12 demonstra a troca de versão na fábrica, no sentido inverso. `app/ponto/services/cartorio.py:161–168,304–321` · `app/ponto/services/fechamento.py:971–988` · `app/core/regua_cct.py:428–444` · `app/ponto/motor_calculo_v2.py:899–905` · `x_sonda_l110.py:70–76`

Esse caminho ativa também a leitura dos papéis de batida da ata, muda o teto de fechamento de pares e pode mudar o dia atribuído à jornada. Ele ainda muda a partição de base, pausa e cauda, o tratamento de C9 e a contribuição de banco por par. Portanto, **um delta obtido pela troca de horizonte nesta árvore inclui os efeitos que a troca produzir no pareamento e na valoração**. Se os três casos antigos mantiveram os mesmos pares, dias e decisões, ou quanto dos `+18,03 h` veio de cada efeito, está [nao verificado]. `app/ponto/motor_calculo_v2.py:1049–1066,2884–2916,3097–3111,3306–3317,3327–3383` · `app/ponto/turnos.py:1117–1136,1513–1524` · `x_medida.txt:9–14`

O item 2 do laudo procede para a Pauta. A v6 completa apura a HE **antes** do DSR, mas pode mudar os pares. A chamada direta sobre o par histórico carece de `particao_do_par['autorizadas']`. Uma chamada depois de `calcular_mes` tampouco refaz o DSR semanal já acumulado. Falta uma passagem que reuse os pares, os dias, as pausas e as decisões históricos, publique a partição com lastro e chame a valoração existente antes do DSR. `app/ponto/motor_calculo_v2.py:310,2132–2175,3097–3112,3182–3199,3327–3383`

### 2. Sonda da 09

O universo são as sete empresas do anexo, com os colaboradores selecionados pelo leitor canônico da competência de cada empresa. A sonda imprime JSON por colaborador, com as rubricas canônicas, o delta entre devido e gravado e o motivo da ausência do terceiro lado. O devido usa a fábrica da própria competência e `lavrar_dias_pagos=False`. O tamanho do universo atual e os valores dos dois lados estão [nao verificado]. `x_medida.txt:3,9` · `app/ponto/services/fechamento.py:587–602,663–687,754–763,802–815,971–988` · `app/ponto/portas/regen_exportada.py:77–84` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

Execute no ambiente da sombra já provisionado, com esta cópia montada em `/app` somente leitura, `/app/logs` já existente e as credenciais de `leitor` no ambiente. O comando desativa o logging em arquivo antes do bootstrap. Ele mede o hash de todo o `FechamentoMensal` e do `DiaPago` da 09, com uma nova transação para a verificação final. A saída é incremental por empresa. O RC é `1` ao terminar com o terceiro lado ausente, `2` em falha geral e diferente de zero no corte externo de 60 minutos. Se houver corte forçado, o hash final fica [nao verificado]. Validei a sintaxe em memória. A execução na sombra e o tempo efetivo estão [nao verificado]. `app/config/settings/sombra.py:13–16,27–51` · `app/config/settings/saas.py:83–95,117–139,160–164` · `app/ponto/models.py:319–327,402–414` · `bin/sonda_leitura.sh:214–219,223–240`

```bash
cd /app &&
DJANGO_SETTINGS_MODULE=config.settings.sombra \
PGOPTIONS="-c default_transaction_read_only=on -c statement_timeout=15000" \
timeout --signal=KILL 60m python3 -B -c '
import hashlib
import json
import logging
import os
import re
import time
from collections import Counter
from contextlib import contextmanager
from decimal import Decimal

import django
from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

ANO, MES = 2026, 9
EMPRESAS = (1, 2, 3, 4, 20, 21, 29)
LOTE = 32
LIMITE = time.monotonic() + 55 * 60
TRANSACAO = "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
BLOQUEIOS = re.compile(
    r";|--|/\*|\b(?:INTO|NEXTVAL|SETVAL|SET_CONFIG|PG_ADVISORY_\w+)\b"
    r"|\bFOR (?:UPDATE|NO KEY UPDATE|SHARE|KEY SHARE)\b", re.I
)
SAVEPOINT = re.compile(
    r"""(?:SAVEPOINT|RELEASE SAVEPOINT|ROLLBACK TO SAVEPOINT) "[A-Za-z0-9_]+"$"""
)
SEM_JORNADA = "sem porta para valorar a HE nos pares historicos antes do DSR"


class SQLRecusado(BaseException):
    pass


class PrazoDeApuracao(BaseException):
    pass


class FalhaSQL(RuntimeError):
    pass


class Vigia:
    no_calculo = False
    falhas = 0

    def __call__(self, execute, sql, params, many, context):
        comando = " ".join(sql.strip().split()) if isinstance(sql, str) else ""
        if not many and (comando == TRANSACAO or SAVEPOINT.fullmatch(comando)):
            return execute(sql, params, many, context)
        if many or not comando.upper().startswith("SELECT ") or BLOQUEIOS.search(comando):
            raise SQLRecusado()
        if self.no_calculo and time.monotonic() >= LIMITE:
            raise PrazoDeApuracao()
        try:
            return execute(sql, params, many, context)
        except Exception:
            self.falhas += 1
            raise


def emitir(tipo, **dados):
    print(json.dumps(dict(tipo=tipo, competencia="2026-09", **dados),
                     ensure_ascii=True), flush=True)


@contextmanager
def retrato():
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(TRANSACAO)
            cursor.execute(
                "SELECT current_user, current_database(), current_schema(), "
                "current_setting(%s)", ["transaction_read_only"]
            )
            if cursor.fetchone() != ("leitor", "sombra", "juliani", "on"):
                raise RuntimeError("conexao inesperada")
        yield


def hash_tabela(modelo, competencia=False):
    tabela = connection.ops.quote_name(modelo._meta.db_table)
    pk = connection.ops.quote_name(modelo._meta.pk.column)
    filtro = " WHERE t.ano = %s AND t.mes = %s" if competencia else ""
    h = hashlib.sha256()
    n = 0
    with connection.cursor() as cursor:
        cursor.execute(f"SELECT to_jsonb(t)::text FROM {tabela} AS t{filtro} ORDER BY t.{pk}",
                       [ANO, MES] if competencia else [])
        while linhas := cursor.fetchmany(512):
            for (linha,) in linhas:
                h.update(linha.encode("utf-8"))
                h.update(b"\n")
            n += len(linhas)
    return dict(linhas=n, sha256=h.hexdigest())


def leitura(funcao, vigia):
    if time.monotonic() >= LIMITE:
        raise PrazoDeApuracao()
    falhas = vigia.falhas
    vigia.no_calculo = True
    try:
        with transaction.atomic():
            dados = funcao()
            if vigia.falhas != falhas:
                raise FalhaSQL()
            return dados
    finally:
        vigia.no_calculo = False


def devidos(empresa, ids, agora, vigia, recalcular):
    try:
        dados = leitura(lambda: recalcular(
            MES, ANO, empresa_id=empresa, colaborador_ids=ids, agora=agora,
            somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False,
            propagar_falha=True,
        ), vigia)
        return {pk: (dados[pk], None) if pk in dados else (None, "servico_sem_mensal")
                for pk in ids}
    except PrazoDeApuracao:
        return dict.fromkeys(ids, (None, "limite_de_apuracao"))
    except (Exception, SQLRecusado) as erro:
        if len(ids) == 1:
            return {ids[0]: (None, type(erro).__name__)}
        meio = len(ids) // 2
        return (devidos(empresa, ids[:meio], agora, vigia, recalcular)
                | devidos(empresa, ids[meio:], agora, vigia, recalcular))


def medir(empresa, universo, agora, vigia, rubricas, recalcular, ler_gravado):
    contagem = Counter()
    for inicio in range(0, len(universo), LOTE):
        lote = universo[inicio:inicio + LOTE]
        apurados = devidos(empresa, [c.pk for c in lote], agora, vigia, recalcular)
        for colab in lote:
            motivos = {"por_jornada": SEM_JORNADA}
            try:
                gravado = leitura(lambda: ler_gravado(colab, MES, ANO), vigia)
                if gravado is None:
                    motivos["gravado"] = "sem_fechamento_mensal"
            except (Exception, SQLRecusado, PrazoDeApuracao) as erro:
                gravado = None
                motivos["gravado"] = type(erro).__name__
            devido, motivo = apurados[colab.pk]
            if motivo:
                motivos["devido_09"] = motivo

            pares = {}
            mudou = False
            for campo in rubricas:
                g = (gravado or {}).get(campo)
                d = (devido or {}).get(campo)
                delta = None if g is None or d is None else Decimal(str(d)) - Decimal(str(g))
                mudou |= delta is not None and delta != 0
                pares[campo] = dict(
                    gravado=None if g is None else str(g),
                    devido_09=None if d is None else str(d),
                    delta_09=None if delta is None else str(delta),
                    por_jornada=None,
                )
            nulos = {lado: [r for r in rubricas if fonte.get(r) is None]
                     for lado, fonte in (("gravado", gravado), ("devido_09", devido))
                     if fonte is not None}
            contagem.update(emitidos=1, com_gravado=gravado is not None,
                            com_devido=devido is not None, mudam_rubricas_medidas=mudou)
            emitir("colaborador", empresa=empresa, colab=f"col{colab.pk}",
                   motivos=motivos, nulos={k: v for k, v in nulos.items() if v}, rubricas=pares)
        emitir("parcial", empresa=empresa, universo=len(universo), por_jornada=0,
               **contagem)
    emitir("fim_empresa", empresa=empresa, universo=len(universo), por_jornada=0, **contagem)


def executar():
    if not (os.statvfs("/app").f_flag & os.ST_RDONLY) or not os.path.isdir("/app/logs"):
        emitir("falha", motivo="bootstrap exige /app somente leitura e /app/logs existente")
        return 2
    settings.LOGGING_CONFIG = None
    logging.disable(logging.CRITICAL)
    django.setup()

    from colaboradores.models import Empresa
    from ponto.management.commands.aplicar_09_corte_b import CAMPOS
    from ponto.models import DiaPago, FechamentoMensal
    from ponto.portas.regen_exportada import valores_do_gravado
    from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

    if (connection.vendor != "postgresql"
            or connection.settings_dict["NAME"] != "sombra"
            or connection.settings_dict["USER"] != "leitor"):
        raise RuntimeError("configuracao inesperada")
    connection.set_schema("juliani")
    vigia = Vigia()
    rubricas = tuple(c for c in CAMPOS if c not in ("mes", "ano"))

    def hashes():
        return dict(fechamento_mensal=hash_tabela(FechamentoMensal),
                    dia_pago_09=hash_tabela(DiaPago, competencia=True))

    antes = None
    agora = timezone.now()
    with connection.execute_wrapper(vigia):
        try:
            with retrato():
                antes = hashes()
                emitir("hash_antes", **antes)
                emitir("escopo", empresas=EMPRESAS, instante=agora.isoformat(),
                       rubricas=rubricas, por_jornada=SEM_JORNADA)
                cadastradas = set(Empresa.objects.filter(pk__in=EMPRESAS)
                                 .values_list("pk", flat=True))
                universos = {}
                for empresa in EMPRESAS:
                    if empresa not in cadastradas:
                        emitir("fim_empresa", empresa=empresa, motivo="empresa_ausente")
                        continue
                    try:
                        universos[empresa] = leitura(lambda: list(
                            universo_da_competencia(MES, ANO, empresa).only("pk").order_by("pk")
                        ), vigia)
                        emitir("universo", empresa=empresa, total=len(universos[empresa]))
                    except (Exception, SQLRecusado, PrazoDeApuracao) as erro:
                        emitir("fim_empresa", empresa=empresa, motivo=type(erro).__name__)
                for empresa, universo in universos.items():
                    medir(empresa, universo, agora, vigia, rubricas,
                          recalcular_fechamento_mes, valores_do_gravado)
        finally:
            if antes is not None:
                with retrato():
                    depois = hashes()
                emitir("hash_depois", igual=antes == depois, **depois)
    emitir("fim", estado="incompleta", motivo=SEM_JORNADA)
    return 1


try:
    rc = executar()
except (Exception, SQLRecusado, PrazoDeApuracao) as erro:
    emitir("falha", motivo=type(erro).__name__)
    rc = 2
raise SystemExit(rc)
'
```

### 3. Reexportação do TXT

**Nesta árvore, sim, para empresa e competência com fatia elegível à HE por jornada.** A conferência recusa se a competência já foi entregue **ou** paga. A tela aplica a guarda antes de abrir a conferência, o registro repete a checagem dentro da transação e o comando de regeração também consulta a guarda. Na **09/2026**, a função passa direto pela guarda nova, pois a versão 6 começa na 11. `app/folha/porta_export.py:1537–1551` · `app/folha/views.py:133–145,229–236` · `app/folha/models.py:177–198` · `app/folha/management/commands/regerar_txt_dominio.py:101–105` · `app/ponto/services/fechamento.py:1915–1942` · `app/ponto/services/cartorio.py:161–168`

**Na main local (`e44400dfe64f`), a entrega anterior por si só permitia reexportar.** O registro criava outra linha com `reexportacao=True` e a tela devolvia o arquivo com um aviso. No comando de regeração, se o conteúdo fosse diferente e `--aplicar` estivesse presente, registrava o novo TXT e invalidava o anterior. `main:app/folha/models.py:174–188` · `main:app/folha/views.py:264–279` · `main:app/folha/management/commands/regerar_txt_dominio.py:118–129`

## 13/12 23:41 · sessao 00b998b0de0f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 4 | proximo: corrigir o filtro da sonda J2 e medir as divergencias de reabertura e validacao | onde: app/chamados/services/materializacao.py:603

Os quatro achados do resumo são quatro recortes interrompidos pelo mesmo diagnóstico. Pela entrada de obra, o número que vale é o de colaboradores e dias atingidos pelo comportamento descrito. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. Aviso ou validação na origem encerram o item quando resolvem o caso. `CLAUDE.md:233–238`

## 1. Decisão por item

**HJ-093 — obra já registrada para o pagamento da justificativa. Caso nominal da pergunta para admin e DP.** A J2 encontrou 181 colaboradores em 405 dias-colaborador com justificativa aprovada, 135 colaboradores com alguma divergência em 277 dias e três colaboradores com resposta pendente. O rótulo `caso` reúne sinais diferentes. Só em outubro, na empresa 2, **24 dias de 22 colaboradores** combinam dispensa por justificativa na ata, realizado zero e abono divergente. Os dois dias com desconto coexistente formam outra contagem. A saída não registrou falta do motor ou perda de DSR atribuível pelo predicado da sonda. O recorte não exige `esqueci_saida`, saída informada vazia ou vínculo com a batida de entrada. A frota exata da sequência da JUST 3331 é [nao verificado]. A pergunta #50873 tem outro desfecho: resposta sem veredito segue viva para decisão humana, e `isento_ponto` é cadastro do DP. `x_saida_j2.txt` (`HJ-093`), `x_sonda_j2.py` (`hj093`), `app/docs/BACKLOG.md:808`, `app/escala/services/leitor_celula.py:127`, `app/chamados/juizes.py:1654`

A menor forma da obra é completar o corte existente nos leitores de `app/ponto/services/dia_pago.py:399`, `app/ponto/services/fechamento.py:1301` e na porta de HE de `app/ponto/services/he_pendente_lavrado.py:58`, com o motor e o espelho consumindo a mesma conta. **Vermelho:** `esqueci_saida` aprovada sem saída informada, previsto 480 e realizado zero, deve abonar 480 sem fabricar batida, falta ou perda de DSR. Controle com realizado 300 deve abonar 180. **Mutante:** voltar a abonar somente quando `tipo_dia == 'ausencia'`, ou pagar o previsto inteiro mesmo com 300 minutos realizados. O corte exige zero falta ou DSR a mais e exportada intacta. **Dinheiro:** abono e HE são candidatos a mudar a conta. Valor errado no TXT ou holerite já entregue, por pessoa, é [nao verificado]. `app/docs/CORTES.md:574`, `app/ponto/services/dia_pago.py:421–435`, `app/ponto/services/justificativa.py:173–175`, `app/folha/export.py:743–764`

**API-RETIDOS-ROTULO — saída simples na API.** São **140 colaboradores distintos de 704**, em 166 ocorrências colaborador–competência, sem unidade diária. Aqui a sonda marca o defeito exato ao vivo: `fora` no classificador e `modulo_proprio` no retrato. Os snapshots são outra evidência, agregada. Em outubro, na empresa 2, há 59 ressalvas no snapshot contra 61 ao vivo e 11 `retidos` a mais no snapshot. Isso não identifica as pessoas do snapshot nem mede pagamento. Usar a separação que o retrato já faz, nos três retornos da API: empresa ao vivo, empresa por snapshot e frota. **Dinheiro:** a classificação que gera o TXT vem antes do rótulo JSON. O erro de rótulo não muda o valor nem a inclusão no TXT. `x_saida_j2.txt` (`API-RETIDOS-ROTULO`), `x_sonda_j2.py` (`api_retidos`), `app/api/views_mensageria.py:215–238`, `app/api/views_mensageria.py:257–302`, `app/folha/retrato_folha.py:124–130`

**BACKFILL-ATO-DO-DIA-REABRIR — medir antes de abrir obra.** O desacordo estrutural existe. A tarefa forma `_pendentes_app` no instante da carga. A prévia do backfill e a execução da reabertura omitem `agora`, e a prévia põe até uma recusa em `pids['reabrir_credor']`. O recorte pretendia contar resposta que muda quando se fixa o relógio, oferta acionável no app coexistindo com `reabriria` e recusa listada como ato. A terceira classe, sozinha, é divergência de plano, sem reabertura consumada. Colaboradores e dias de cada classe são [nao verificado]. **Dinheiro:** a reabertura relê a pergunta e a cascata e recusa competência entregue ou guardada conforme o modo. Mudança de dinheiro já exportado é [nao verificado]. `x_saida_j2.txt` (`perguntas_datadas`), `x_sonda_j2.py` (`backfill`), `app/chamados/services/tarefa_do_dia.py:667–685`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–100`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:213–219`, `app/chamados/services/disputa_emissao.py:1980–2027`

**RAIZ-DA-DISPUTA-FILA — decidir por letra.**

| Letra | Leitura e decisão | Dinheiro já exportado |
|---|---|---|
| **K9** | **13.024 dias de 501 colaboradores**, em outubro nas empresas 2 e 3, passaram em `_recusa_do_dia` e tinham holerite publicado. Isso mede o universo em que a declaração passa pela prévia. A cópia já aplica K9 à **relavra da célula**: `lancar_folga` perdeu o parâmetro `respeitar_k9` e delega à porta que pula a janela fechada. A declaração ainda pode gravar `FolgaDia`, informar a relavra barrada e fechar o fio. Para a declaração, cabe a saída simples na origem que já informa a recusa da relavra. O recorte não mediu foto gravada nem fio fechado. `x_saida_j2.txt` (`K9`), `x_sonda_j2.py` (`raiz_k9`), `app/escala/folgas.py:305–319`, `app/escala/folgas.py:353–361`, `app/ponto/portas/celula.py:244–247`, `app/ponto/portas/celula.py:332–336`, `app/ponto/services/declarar_dia.py:191–209` | Os positivos trazem `holerite`, sem o marcador `exportacao` do K6. Nenhuma diferença de valor foi medida. Efeito da foto ou do fecho do fio sobre dinheiro entregue é [nao verificado]. `app/folha/export.py:709–740` |
| **(a)** | **Já faz a recusa segura.** Arquivo antigo sem `gravada=True` só lista candidatas e não prova escrita na ida. O comando recusa a reversão dessas linhas. Quantos arquivos ou colaboradores existem nesse passivo é [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:525–548` | A reversão também veta os grupos que tocam competência exportada. Mudança de dinheiro por essa recusa não decorre do caminho lido. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:549–555` |
| **(b), (e)** | **Sem obra pelo recorte.** Quatro perguntas/dias com FK nula: três fora do alcance ou sem vida, uma sem célula, zero no ramo discriminante. A divergência de código existe: o evento exige o próprio marco aceso, e a costura no fio exige dia exato e vida em competência aberta, sem essa prova adicional de lâmpada. A FK nula é permitida. O recorte testa candidatas atuais, sem reproduzir a execução dos dois escritores ou reconstituir o passivo. `x_saida_j2.txt` (`b_e`), `x_sonda_j2.py` (`raiz_be`), `app/chamados/models.py:2931`, `app/chamados/rejuncao.py:131–153`, `app/chamados/services/fio.py:1235–1245` | A religação pode mudar o que o fio lê da célula. Valor entregue alterado é [nao verificado]. `app/chamados/services/fio.py:1089–1106`, `app/chamados/juizes.py:1055–1074` |
| **(c)** | **Saída simples de observação, se precisar do número.** O lote soma o retorno da rejunção geral e chama a rejunção por evento sem somar seu resultado. A costura já deixa trilha. A J2 não tem recorte para essa letra. Colaboradores e dias são [nao verificado]. `app/chamados/reconciliador.py:1669–1674`, `app/chamados/rejuncao.py:149–153`, `app/chamados/services/fio.py:1093–1106` | A lacuna é no contador. A gravação da costura acontece antes de qualquer contagem proposta. `app/chamados/rejuncao.py:151–153` |
| **(d)** | **Medir antes de abrir obra.** `validavel_no_fio` nasce de critérios de passivo, âncora e resposta. A porta de escrita lê ainda resposta vigente, espera declarado × gravado, confirmação e K6. A sonda interrompeu antes do resultado. Mesmo corrigida, ela confirma as recusas que de fato consulta e deixa as demais ofertas indeterminadas, inclusive a porta própria de aceite de folga. `x_saida_j2.txt` (`d`), `x_sonda_j2.py` (`raiz_d`), `app/chamados/services/tarefa_do_dia.py:457–482`, `app/chamados/services/validacao.py:776–812` | O `Validar` comum consulta K6 antes do carimbo. O aceite de folga tem porta própria. Valor exportado alterado é [nao verificado]. `app/chamados/services/validacao.py:801–812` |

Os **501** da união de RAIZ vêm inteiramente do cruzamento K9. O **668** é o universo dos recortes publicados, com `(d)` faltando. Nenhum dos dois é um total de colaboradores afetados pela linha inteira do BACKLOG. `x_saida_j2.txt` (`RAIZ-DA-DISPUTA-FILA`), `x_sonda_j2.py` (`raiz_k9`, `rodar`), `app/docs/BACKLOG.md:858`

**VINCULO-DE-UM-DIA — lista ao DP.** Há **30 vínculos de um dia em 26 colaboradores**. Quinze colaboradores, em 15 unidades, têm lacuna, sobreposição ou candidato sem eleição em pelo menos um dia de D−1, D ou D+1. Só três das unidades marcadas têm problema no próprio D, duas com sobreposição e uma com candidato sem eleito. A sonda guarda D como unidade. Ela não soma os dias vizinhos afetados nem mostra que alguma lacuna seja indevida. A vigência é inclusiva e o modelo admite início igual ao fim. **Dinheiro:** um vínculo eleito diferente pode mudar a escala que alimenta o fechamento. O recorte não compara o previsto nem o valor entregue. Casos com dinheiro exportado alterado são [nao verificado]. `x_saida_j2.txt` (`VINCULO-DE-UM-DIA`), `x_sonda_j2.py` (`vinculo_unitario`), `app/docs/BACKLOG.md:870`, `app/escala/alimentacao.py:213–224`, `app/escala/models.py:1178–1179`, `app/ponto/services/fechamento.py:852–868`

**E3-RESTO-I3a — saída simples no texto do comando.** `medir` lê empresas ativas, inclusive diagnóstico, e o recorte da UI exclui diagnóstico. A sonda mediria presença fora do recorte visível ou em operação, distinguindo alvo de alvo sem canal. Colaboradores e dias são [nao verificado]. Para declarar “empresas ativas, inclusive diagnóstico”, o código já decide. Igualar escopos depende do corte registrado. **Dinheiro:** o universo é de um contador de diagnóstico. Sua saída não decide o TXT. `x_sonda_j2.py` (`e3a`), `app/docs/BACKLOG.md:772`, `app/chamados/services/furo_sem_canal.py:59–89`, `app/colaboradores/queries.py:78–87`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:30–43`

**E3-RESTO-I3b — declarar a unidade nas saídas.** O Vigia conta colaborador-dia que segura folha, a Folha exibe datas por colaborador retido e o furo conta células com veredito que cobra. A sonda pretendia cruzar presença por `(colaborador, dia)` em quatro fontes. Uma diferença ali provaria diferença de conjuntos, além da diferença de unidade, e não provaria retenção indevida. Contagens são [nao verificado]. O código já decide a saída de texto. **Dinheiro:** declarar a unidade não altera `classificar_export`. Retenção ou dinheiro errado atribuível a esse contraste é [nao verificado]. `x_sonda_j2.py` (`e3b`), `app/docs/BACKLOG.md:773`, `app/chamados/services/vigia_fio.py:572–591`, `app/folha/fora_da_folha.py:129–169`, `app/chamados/services/furo_sem_canal.py:82–112`

**HJ-091-REJEITADA-SOBREVIVE-A-JANELA — aviso ao DP na edição de férias.** A sonda viu **18 colaboradores em 20 dias**, zero sequências completas comprovadas e 18 colaboradores indeterminados. Três dias de um colaborador ainda têm a rejeitada com FK própria. A prova exigia edições de ida e volta, rejeição da linha anterior, desaparecimento daquela linha e nascimento de outra aprovada com a mesma FK. Anomalia de espelho ou rejeição atual sozinha não satisfaz essa prova. O código confirma o caminho possível: dentro da janela o espelho respeita a rejeitada existente, ao sair a exclusão remove pela FK sem filtro de status, e ao voltar o dia pode nascer aprovado se passar pelo veto. O aviso pode dizer isso na edição. Preservar a rejeição após a saída da janela depende do corte já apontado no BACKLOG. **Dinheiro:** a ausência aprovada alimenta o fechamento e a exclusão aciona a projeção. A sequência em competência já exportada e seu valor são [nao verificado]. `x_saida_j2.txt` (`HJ-091-REJEITADA-SOBREVIVE-A-JANELA`), `x_sonda_j2.py` (`provas_hj091`, `hj091`), `app/docs/BACKLOG.md:742`, `app/ferias/services.py:738–746`, `app/ponto/services/ausencia.py:1384–1403`, `app/ponto/services/ausencia.py:1451–1464`

**FRAC5-FILA — aviso e lista ao DP pelo juiz atual.** São **40 colaboradores em 854 dias de agendamento**, com zero ocorrências dos predicados medidos: mínimo de cinco, `caput`, `par1` ou duração incoerente. A sonda lê o estado atual dos agendamentos que espelham e as frações irmãs dos períodos alcançados. Ela não reconstitui remarcações, cancelamentos, versões históricas ou escritores que foram acionados. O código confirma as diferenças de porta: `clean` verifica o agregado e a duração, `save` não chama `clean`, o histórico valida duração e saldo antes de salvar, a remarcação vai pelo saldo e pela troca de janela, e cancelar pode retirar a única fração de 14. Os dois leitores consultam as irmãs separadamente. **Dinheiro:** datas e cancelamento podem mudar as ausências que o motor lê. Erro em competência já exportada é [nao verificado]. `x_saida_j2.txt` (`FRAC5-FILA`), `x_sonda_j2.py` (`frac5`), `app/docs/BACKLOG.md:797`, `app/ferias/models.py:264–273`, `app/ferias/models.py:357–394`, `app/ferias/models.py:444–449`, `app/ferias/services.py:540–558`, `app/ferias/services.py:661–674`, `app/ferias/services.py:729–746`, `app/ferias/situacao.py:115–122`

## 2. Os quatro erros na linha 606

`_tipo_pelo_marco` leu um tipo E/S nos marcos faltantes do chamado-destino e o tipo oposto na lâmpada da ata mais próxima da hora respondida. A linha 606 **registra** uma `Exception` construída como diagnóstico. O registrador normal incrementa o contador e escreve no log. A função então devolve o tipo do marco cobrado e o sinal de divergência. Para metade de intervalo, o derivador usa esse sinal para devolver a resposta à correção. Esse diagnóstico tem caminho real de leitura e de materialização na cópia. Quem produziu a discordância de dados e se ela ocorreu em produção são [nao verificado]. `app/chamados/services/materializacao.py:575–611`, `app/chamados/services/materializacao.py:741–776`, `app/core/observ.py:73–82`

A interrupção dos quatro recortes veio do `patch` da J2, que levanta `FalhaDeLeitura` a cada chamada do registrador. A mensagem fornecida é a dessa substituição. Um erro de SQL passaria pelo tratamento distinto de `sql_de_leitura`. A correção abaixo mantém o modo somente leitura e a parada para as demais falhas. `x_sonda_j2.py` (`sql_de_leitura`, `falha_engolida`, `rodar`), `x_saida_j2.txt` (`perguntas_datadas`, `d`, `alvo_do_medidor_por_escopo`, `dias_no_escopo_comum`), `app/chamados/services/materializacao.py:603–611`

```python
def falha_engolida(logger, operacao, exc, **_contexto):
    if (logger, operacao) == ("chamados.materializacao", "tipo_marco_divergente"):
        return
    raise FalhaDeLeitura("O leitor registrou uma falha interna.") from exc
```

Dos três itens, **BACKFILL e RAIZ(d) ainda precisam da medida** para decidir entrada de obra. **E3-I3a/I3b** já têm saída simples decidida pelo código. Só precisam repetir a leitura se o objetivo for publicar o tamanho das diferenças de escopo ou de conjuntos. `CLAUDE.md:233–238`, `app/docs/BACKLOG.md:772–773`, `app/docs/BACKLOG.md:786`, `app/docs/BACKLOG.md:858`

## 3. C6-TETO-MARCO-PENDENTE

**A guarda do carimbo automático já existe para o caso descrito. A oferta no app é observável por outro caminho.** O cartório grava `acesa=None, pendente=True`. O C6 trata o veredito que não acusa como provisório enquanto houver pendência na ata e o marco cobrado não estiver comprovadamente aceso. Sem carimbo, a pergunta pode seguir viva. Para as pontas de entrada e saída, a leitura preserva `None`. O leitor booleano das pausas agrega por `all(bool(...))`, mas nesse degrau o C6 só encerra pelo marco se o resultado for `True`. `app/ponto/services/cartorio.py:970–983`, `app/chamados/juizes.py:1071–1107`, `app/chamados/juizes.py:1689–1714`

- **App e tarefa.** O app usa C6 e põe a viva sem resposta de disputa aberta em `pendentes`, sem consultar o teto nominal nessa partição. Na tarefa, a instância nominal em dia de trabalho para em `lampada_nao_sabe` ou `nao_venceu`, antes de emitir ação para o marco. Portanto, uma oferta no app antes do teto é possível pelo código. Sua frequência é [nao verificado]. `app/chamados/services/pergunta_no_app.py:45–79`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/services/tarefa_do_dia.py:303–327`
- **Escritores automáticos.** O consumidor da célula chama E2, que pula a pergunta viva e só depois chama `carimbar`. A porta volta a consultar C6 com o carimbo em memória. O gancho S143 de chamado resolvido também pula as vivas, inclusive no ramo sem credor. A via de órfã exige lâmpada acesa e fim do turno. O fecho de CSF barra a ata com marco pendente. Esses caminhos não sustentam o carimbo antecipado alegado para uma pergunta aberta cujo próprio marco segue pendente. `app/chamados/reconciliador.py:749–753`, `app/chamados/reconciliador.py:842–855`, `app/chamados/models.py:3764–3791`, `app/chamados/signals.py:114–121`, `app/chamados/services/disputa_emissao.py:2192–2219`, `app/chamados/services/disputa_emissao.py:2265–2282`, `app/chamados/reconciliador.py:1285–1301`, `app/ponto/supra_juiz.py:666–684`
- **Decisão humana.** Há escritor que pode encerrar uma pergunta ainda viva antes do teto: `Resolver dia` captura as abertas, exige motivo e registra `fechar_por_admin` com ato de silêncio. Isso é uma decisão explícita sobre o dia. Ocorrência na frota é [nao verificado]. **Dinheiro entregue:** C6 lê estado e os carimbos automáticos examinados não demonstram mudança de valor. Uma decisão humana pode ter efeitos próprios no dia. Valor exportado alterado neste recorte é [nao verificado]. `app/ponto/services/veredito_celula.py:369–383`, `app/ponto/services/veredito_celula.py:204–236`, `app/chamados/models.py:3604`

**Onde os 27 minutos foram gastos.** A saída só localiza o prazo em `medir(empresa 2, outubro)` inteiro. `colaboradores_lidos=0` significa que nenhuma medição voltou e foi consolidada, mesmo se consultas e cálculos internos já haviam ocorrido. A sonda seleciona perguntas de marco de toda a janela sem exigir que estejam abertas, que sejam noturnas ou que tenham o marco pendente. Depois carrega e lê grades mensais, cria até três cortes por pergunta mais o corte atual quando aplicável, e repete carga da tarefa e consulta do app por instante. `CargaDaTarefa` lê fatos e fio antes de publicar tarefa. A fração dos 1.620,39 segundos em cada etapa é [nao verificado]. `x_saida_c6.txt` (empresa 2, `10/2026`), `x_sonda_c6.py` (`medir`, `rodar`), `app/ponto/turnos.py:3313–3335`, `app/chamados/services/tarefa_do_dia.py:563–599`

**Decisão:** já faz a guarda do carimbo automático examinado, sem necessidade de censo para decidir esse ponto. Para quantificar a exposição restante no app, a medida é indispensável. A sonda abaixo mede o retrato atual dos turnos noturnos com o próprio marco pendente e ainda abaixo do teto. Chama o C6 real, a partição real do app e o seletor real de E2, sem acionar o escritor. O prazo interrompe a leitura em até 19 minutos e publica parciais por colaborador. Completar a frota nesse tempo e reconstituir atas substituídas no passado são [nao verificado]. `app/chamados/juizes.py:971`, `app/chamados/models.py:4085–4103`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/reconciliador.py:798–849`, `app/ponto/turnos.py:3394–3407`

```python
import sys

sys.dont_write_bytecode = True

import signal
from itertools import groupby
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import juizes
from chamados.models import PerguntaDisputa
from chamados.reconciliador import (
    perguntas_absolvidas_pela_celula,
    qs_perguntas_absolviveis,
)
from chamados.services.pergunta_no_app import particao_do_app
from chamados.services.tarefa_do_dia import _casar_teto, _pos_da_pergun

[truncado em 20000 de 25415 caracteres]

## 13/12 23:37 · sessao 8aa8cd089799 · O143 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir autoria, dry e leitura da C14 | onde: app/chamados/services/fabrica_da_celula.py:319

**Bloqueios da c2**

1. **Selo resolvido por decisão da sessão.** A lavra consta como chamadora da porta existente. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:27`
2. **C3 preservada.** A falha da C14 sobe depois de gravar a C3 de hoje e antes de criar pauta. Falta sinalizar o caso da lista vazia. `app/escala/management/commands/lavrar_previsto_cego.py:45` · `app/escala/services/cadastro_realidade.py:1062`
3. **Precedência removida no conflito entre donos do juiz.** Vínculo ainda ausente dá `CADASTRO`. Com vínculo corrigido e juiz respondendo `BATIDA`, a ação muda. A C14 isolada e o encontro com C13 escapam desse desempate. `app/escala/services/cadastro_realidade.py:1223` · `app/ponto/supra_juiz.py:217` · `app/ponto/management/commands/e6_oraculo.py:98`
4. **Filtro parcial.** Escritor e seletor chamam `autor_sistema('ti')`. A função pode devolver uma pessoa e o resultado pode mudar entre escrita e leitura. `app/chamados/services/fabrica_da_celula.py:319` · `app/chamados/services/fabrica_da_celula.py:386` · `app/pautas/services.py:89`

**BLOQUEIA**

- **G1, criado pela obra.** Entre as gravações ou após falha da C14, a lista mostra `C14 sem medida` se chegar ao resumo. Sem outras assinaturas, retorna antes e o HTML diz que o retrato ainda não foi lavrado, apesar da C3 de hoje. O PDF também fica indisponível. `app/escala/services/cadastro_realidade.py:1062` · `app/escala/services/cadastro_realidade.py:1180` · `app/templates/escala/cadastro_x_realidade.html:14` · `app/escala/views.py:540`
- **G2, criado pela obra.** Após corrigir o vínculo pela tela, uma C14 isolada segue oferecendo **Conferir vínculo** até nova lavra. Com C13, a C14 antiga ainda troca `BATIDA` por `CADASTRO` antes de pular a consulta ao juiz. `app/colaboradores/views.py:449` · `app/escala/services/cadastro_realidade.py:1124` · `app/escala/services/cadastro_realidade.py:1223`
- **G3, criado para o prefixo novo.** Se `sistema` estiver fora do TI e sem privilégio de superusuário, o primeiro superusuário ativo pode escrever pela tela uma pauta manual que conta e cala as duas entregas. Se esse autor perder o privilégio e o resolvedor passar a escolher outro, uma pauta automática anterior some da deduplicação. `app/pautas/services.py:89` · `app/pautas/views.py:76` · `app/core/views_usuarios.py:82` · `app/chamados/services/fabrica_da_celula.py:334`
- **Dry com escrita, criado pela obra.** Com candidato nominal e sem usuário `sistema`, a prévia executa `get_or_create`. Na main, a prévia só media e imprimia. O contador do vigia também alcança essa escrita. O HTML/PDF do Cadastro e a aba DP usam outros leitores. `app/escala/management/commands/lavrar_previsto_cego.py:84` · `app/core/utils.py:18` · `x_diff.txt:1` · `app/chamados/management/commands/vigiar_fio_morto.py:205` · `app/escala/views.py:539` · `app/pautas/views.py:33`

**FILA**

- **Guarda por carimbo, criada pela obra.** Com carimbos distintos, a primeira lavra cede e não pauta. Com carimbos iguais, reproduzi em memória a sobrescrita do detalhe, inclusive a divergência com o numerador da outra lavra, e a expedição. Ocorrência em produção [nao verificado]. O teste só cobre diferença de um segundo. `app/escala/management/commands/lavrar_previsto_cego.py:45` · `app/escala/tests/test_o143_batida_sem_vinculo.py:401`
- **Prova RED incompleta na obra.** O recorte traz `volta rc=0`, candidata verde e os mutantes c3/c4 com sintomas esperados. `noturno` e `retratada` mostram primeiro contagem de consultas. `lista` e `snapshot` mostram `KeyError`. A morte de cada mutante pela asserção-alvo fica [nao verificado]. K2 devolveu as duas asserções ao teste da pauta, que perdeu a checagem explícita de `data_ref=HOJE`. Rodei os seis E4, cujo dublê ignora o `Q`. `x_red.txt:1` · `x_red.txt:5` · `x_red.txt:26` · `x_red.txt:31` · `app/escala/tests/test_o143_batida_sem_vinculo.py:365` · `app/chamados/tests/test_e4_c20.py:56`

`medir(..., incluir_batida_sem_vinculo=False)` só omite a chave nova, com os mesmos campos e contas da C3 sob dados estáveis. Cadastro lê o nominal e `c14_sem_medida`. A mensageria omite o nominal. Ambos leem `medido_em`, que agora marca a última escrita do snapshot. A ordem segue `data_ref` e depois `calculado_em`. `app/escala/services/previsto_cego.py:255` · `app/escala/services/previsto_cego.py:277` · `app/escala/services/previsto_cego.py:286` · `app/escala/services/cadastro_realidade.py:719` · `app/api/views_mensageria.py:647`

O vigia usa o dono publicado pela lista para a mesa do admin. O encaminhamento à Pauta DP em `dias_da_pauta_dp` é o do C13. O seletor por prefixo lê vivas e histórico para deduplicar, enquanto o contador conta só vivas por colaborador e a aba DP lista por destinatário. Suíte integral e efeitos em produção [nao verificado]. `app/chamados/services/vigia_fio.py:197` · `app/escala/services/cadastro_realidade.py:1291` · `app/chamados/services/fabrica_da_celula.py:334` · `app/chamados/services/fabrica_da_celula.py:352` · `app/pautas/services.py:327`

## 13/12 23:34 · sessao f76347318d84 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: pedir aval para valorar a HE da Pauta da 09 antes do DSR | onde: app/ponto/motor_calculo_v2.py:2158–2169

**1. O que os avais deixam na fatia 1.** O 1945 reduz o alcance da regra em produção. Os oito casos de 08 a 10 ficam na regra da competência e vão ao DP como aviso. O 2005 mantém esse corte, restringe o desenho aos leitores do `Motor12x36ComEscala` no ciclo `12x36` desde a competência 11 e manda a lei de 23/11 e o C9 do Partido e do Comercial para a fatia 2. A Pauta da 09 continua devida pelo 1530 e consta expressamente na decisão 4 da volta 4. O horizonte da regra em produção e a simulação em memória da 09 são obrigações distintas. `x_aval_1945.txt:1–4` · `x_aval_2005.txt:1` · `x_aval_1530.txt:1` · `x_brief_v6_4.md:27` · `app/docs/LEIS.md:147`

A Pauta deve trazer, por colaborador e rubrica, **gravado → devido pela regra da 09 → devido com HE por jornada sobre os mesmos pares, dias e decisões**. A primeira diferença registra a divergência que já existia. A segunda isola o efeito da cura. Sem resposta, sai uma linha com motivo e os demais seguem. A prova exige repetição sem duplicata e mensal e `DiaPago` idênticos antes e depois. O PRONTO da fatia inclui v6 conferido com os 19 itens classificados, RED por motor nas seções 4d e 5, inteira verde e certificação pelo Code/opus. A medida por colaborador e rubrica na 09 e a de HE, noturno e banco na 11 e 12 são entregas de impacto. As decisões 1, 2, 3 e 5 foram declaradas entregues. A certificação e a execução integrada continuam [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1945.txt:4–5` · `x_brief_v6_4.md:24–28` · `x_entrega_v6_4.md:3,25,31` · `app/docs/LEIS.md:138,159`

**2. O que cabe sem tocar o motor.** O comando pode ler o gravado por `valores_do_gravado` e obter o devido histórico por `recalcular_fechamento_mes(..., somente_leitura=True, calcular_devido=True)`, sem pedir lavra de `DiaPago`. A fábrica continua resolvendo a versão da própria competência. Isso entrega o aviso de dois lados pela autoridade existente, sem criar uma segunda fórmula de HE. `app/ponto/portas/regen_exportada.py:77–84` · `app/ponto/services/fechamento.py:663–687,756,802–815,971–988` · `app/core/regua_cct.py:428–444`

Para o terceiro lado, a função existente é `_apurar_he_por_jornada`. Reutilizá-la em memória preserva uma só fórmula. A chamada direta sobre par legado falha em `particao_do_par['autorizadas']`, pois o ramo histórico publica segmento e base, mas deixa a partição ausente. Forçar a versão 6 desde a entrada muda o pareamento. Chamar a função depois de `calcular_mes` deixa o DSR semanal com a HE anterior. A cópia não mostra uma porta existente que entregue os três lados com as mesmas entradas e todos os reflexos. Completar essa saída com fórmulas no comando criaria um segundo cálculo, vedado pela L-002 e pela L-003. `app/ponto/motor_calculo_v2.py:1049–1066,2158–2175,3097–3112,3175–3199,3327–3383` · `x_entrega_v6_4.md:25` · `app/docs/LEIS.md:60–61`

**3. Menor mudança a pedir.** Autorizar `app/ponto/motor_calculo_v2.py:2158–2175` a receber os insumos históricos para a valoração e `:3097–3112` a chamá-la em modo explícito de simulação, depois de fixar os pares e antes do DSR. Reusar a base, a pausa e a decisão da passagem histórica. Se faltar prova da partição que a HE precisa, devolver ausência com motivo. Tratar toda partição ausente como `autorizadas=()` pode inventar uma resposta. A entrada mensal é de `MotorBase`. Partido e Comercial passam pelo `super()`, e Plantão e Intermitente compartilham `Motor12x36.calcular_periodo`. A simulação precisa ficar cercada por classe exata, ciclo e chamada em memória da Pauta. O `!` geral vale no escopo da obra, e o 1530 autoriza a finalidade da medida. Nenhum dos avais fornecidos libera literalmente esse ponto histórico além da âncora da volta 4. `app/ponto/motor_calculo_v2.py:899–905,1213–1252,2158–2175,2705–2717,3097–3112,3203–3208,4115–4118,4152–4161` · `app/docs/PROMPTS.md:3700,3840–3841` · `x_brief_v6_4.md:32` · `app/docs/LEIS.md:62`

De 08 a 10, o delta da PAR no cálculo oficial deve ser zero. Na 09, só o terceiro lado pode mostrar o efeito da HE por jornada. Na 11 e 12, o caminho elegível pode mudar HE50/100, suas parcelas noturnas, reflexo no DSR e contribuição por par ao banco. Essa contribuição é um campo distinto do saldo mensal gravado. No dado raspado, se os dois pares de `col570` da 09 compuserem uma jornada com a base e o limite exibidos, o exemplo passa de **0/0 para 120/590,5384 min de HE50/100**. Os valores mensais dos três lados e os deltas efetivos de 11 e 12 estão [nao verificado]. `app/ponto/services/cartorio.py:162–167,304–321` · `app/ponto/motor_calculo_v2.py:2158–2175,3106–3111,3182–3199` · `app/ponto/services/fechamento.py:1393–1396` · `x_gabarito_e_limites_do_motor.md:17,28,32–39`

**4. O comando atual induz o DP a erro na 09.** O texto promete “cálculo de hoje”, mas a chamada sem `calcular_devido=True` lê o próprio mensal gravado para a empresa guardada. A comparação pode sair como `sem_movimento` e deixar de gerar a Pauta sem ter apurado o devido. O defeito é anterior à PAR. A guarda da 09 é de 23/10, o comando foi registrado em 06/11 e o primeiro aval da PAR é de 23/11. Emissão efetiva desse resultado ao DP na 09 [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54–63,121–132,160–166,222–227` · `app/ponto/services/fechamento.py:39–45,802–815` · `app/docs/LEIS.md:188` · `app/docs/PROMPTS.md:2817`

**5. Decisão.** A Pauta da 09 **segura o pouso da fatia 1** por entrega obrigatória pendente. A EMENDA-V3-1212-2015 manda bloquear nesse caso. A lista do DP recebe os oito casos históricos e as ausências com motivo. Mover a própria Pauta para outra fatia exige corte explícito do Ronald. `CLAUDE.md:157–170` · `app/docs/LEIS.md:62,124,159` · `x_aval_1945.txt:2–4` · `x_brief_v6_4.md:27`

A conferência foi estática. As janelas iniciais de 142, 150 e 129 linhas excederam o limite de leitura pedido. Ancestralidade Git e execução da suíte [nao verificado]. [nao verificado]

**Ronald, qual corte você dá para a Pauta da 09?** `x_brief_v6_4.md:27,32`  
**A — Recomendada.** Liberar `app/ponto/motor_calculo_v2.py:2158–2175,3097–3112` só para a simulação. Custo: nova volta com RED, mutantes, medição e conferência antes do pouso. `x_aval_1530.txt:1` · `x_brief_v6_4.md:27`  
**B.** Autorizar aviso de dois lados na fatia 1 e mover a simulação para fatia própria. Custo: o DP recebe o aviso agora e fica sem o delta isolado da cura até a entrega seguinte. `app/docs/LEIS.md:62` · `CLAUDE.md:162–170`

## 13/12 23:34 · sessao 712ff945c037 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte com Postgres e conferir o encaixe de `sem_ata` antes do pouso | onde: app/folha/causas.py:102

**Cura.** Em janela com parcial, a contagem nominal continua sendo um furo por dia. Cada uma das três frases usa a mesma seleção de dias furados. Realizado positivo, batida casada, órfã ou pendência lavrada retiram da frase apenas o dia que traz o sinal. No cenário noturno, a ata com **240 minutos**, E apagada e S desconhecida dá **1/1, `indeterminado`**, com o realizado na evidência. Na janela mista, o dia comum sem sinal sustenta sozinho **“1 de 2 dia(s) previsto(s) sem batida”**. `app/folha/causas.py:53–83,113–120,171–181` · `app/folha/tests/test_causas.py:312–350,478–523`

**RED e guardas.** Em memória, passaram **33 testes** e as asserções de **11 casos** com persistência simulada. O RED contra a base deu **9 falhas de asserção**, sem erros. Os quatro mutantes abaixo falharam por asserção. Reexecutei as guardas de lâmpada antiga, pendência antes e no teto inclusivo, órfã, casada, dispensa, CADASTRO, integral, isenção e ata agregada. Comparei também **50.000 janelas sem parcial** com a base, com igualdade do JSON. `app/folha/tests/test_causas.py:95–194,215–397,478–630,719–744` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/folha/causas.py:50–83`

**Porta noturna.** Rodei o pareador, a montagem da grade, a produção da ata e a leitura em memória. A prova de zero batidas casadas usa o juiz que exige hora. O agregado `n_casadas` conta a S desconhecida por ela não estar `missing`. O teste com banco chama `julgar_celula` e recarrega a ata. A consulta da célula, a gravação real e a suíte em Postgres estão **[nao verificado]**. `app/ponto/supra_juiz.py:104–111` · `app/escala/services/leitor_celula.py:141–167` · `app/folha/tests/test_causas.py:472–523` · `app/ponto/services/cartorio.py:2418,2178–2214`

**Encaixe com `sem_ata`.** Em memória, o encaixe literal da guarda da raia `a73c61dd4` produziu a evidência correta de realizado sem apuração em janela sem parcial. Em janela mista com **2/0**, o retorno anterior de `zero_realizado_parcial` ainda registrou **“zero minuto realizado”**. Esse é o ponto a resolver no encaixe antes do pouso. A integração das raias e a certificação pelo Code e pelo Opus estão **[nao verificado]**. `app/folha/causas.py:102–106,152–169` · `app/folha/causas.py:86–94` na raia `a73c61dd4`

**ESMERIL.** O traço de `sem_furo` na lista e no lote continua como item de fila. O teste confere o JSON completo **1/0**, com **0 dispensadas / 1 pendente**, e a precedência da régua sobre a fase. `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/tests/test_causas.py:369–397`

**Mutantes anteriores.** Os patches que dependiam de `furos_parciais_sem_batida`, do `pendentes_no_dia` no filtro anterior ou da soma antiga de `furos_para_causa` perderam essas âncoras. Reexecutei variantes das guardas a partir das descrições fornecidas. A correspondência nominal e a aplicação dos **28 patches originais** estão **[nao verificado]**. `app/folha/causas.py:53–83` · `x_laudo_c4.md:17`

### Patches dos mutantes novos

**C5a.** Ignorar o realizado permite novamente adesão, falta e troca sem lastro. Foram seis falhas no recorte em memória. `app/folha/tests/test_causas.py:312–367`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -75,6 +75,4 @@
                 orfas_trabalho += orfa
                 pendentes_trabalho += pendencia
-        elif (d.get('minutos_realizados') or 0) > 0:
-            com_realizado += 1
         else:
             sem_batida.append(d)
```

**C5b.** Retirar a saída comum de `sem_furo` apaga a casada e a pendência do JSON. `app/folha/tests/test_causas.py:394–397`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -167,5 +167,5 @@
                         evidencia='%d dia(s) previsto(s) com celulas ok e zero minuto realizado'
                                   % n_prev)
-        return resultado(causa='sem_furo', evidencia='nenhuma celula missing')
+        return dict(base, causa='sem_furo', evidencia='nenhuma celula missing')
 
     # 4. furo real, sem veredito de escala
```

**C5c.** Fazer a régua perder para a fase só com zero furos derruba o caso **1/0** de `FASE_INVERTIDA`. `app/folha/tests/test_causas.py:389–393`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -138,5 +138,5 @@
     # 2. a REGUA manda quando ja tem veredito de escala
     cls = (regua or {}).get('classe')
-    if cls in DA_REGUA:
+    if cls in DA_REGUA and (n_furo or not any(d.get('sem_ancora') for d in parciais)):
         return resultado(causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
 
```

**C5d.** Dispensar o filtro no dia comum derruba os quatro casos de janela mista, um para cada sinal. `app/folha/tests/test_causas.py:353–367`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -65,5 +65,6 @@
     sem_batida = []
     com_realizado = casadas_trabalho = orfas_trabalho = pendentes_trabalho = 0
-    for d in furos if parciais else ():
+    sem_batida.extend(furos_trabalho)
+    for d in furos_parciais:
         celulas = d.get('celulas') or []
         casada = bool(_celulas_com_hora(celulas))
```

## 13/12 23:28 · sessao 543be008b5eb · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: liberar a âncora da Pauta da 09 e executar o RED-CERTO no Code | onde: app/ponto/motor_calculo_v2.py:2169

Entreguei as decisões **1, 2, 3 e 5**. A **Pauta da 09** ficou pendente por depender de um ponto do motor fora da âncora autorizada. Os 16 arquivos alterados compilaram em memória e `git diff --check` passou. A suíte Django, Ruff, mypy e a certificação pelo Code e pelo opus ficam [nao verificado]. `app/manage.py:10` · `app/ponto/motor_calculo_v2.py:905,2169` · `app/folha/porta_export.py:1537`

### 1. Quatro provas da volta 3

O CNPJ saiu do prefixo excluído. Os três cenários protegidos exigem a mensagem do veto e preservam a foto. A competência aberta exige a gravação do retrato com o carimbo de uma rodada distinta. A prova da pausa entrega `_PapeisDaAta`, fixa as capturas por iteração e conserva os dois gabaritos. A fixture da sobra C11 expõe o leitor consumido pelo adaptador. `app/ponto/tests/test_par_pelo_turno_acervo.py:51,159,184` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:211` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:36` · `app/ponto/adaptador_motor.py:82`

**RED.** Os quatro casos C11 passaram com `_hoje` da fonte e o fuso injetado. Retirar o leitor da fixture reproduziu quatro erros de importação. Nessa rodada isolada, 31 dos 33 casos C11 passaram e os dois casos de HTML pararam na ausência de `django.template`. A matriz do retrato, a prova da pausa e o Ruff B023 ficam [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:637,741,751,868` · `app/ponto/tests/test_par_pelo_turno_acervo.py:159` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:211`

### 2. Versão da HE

Motor, pré-teste do fechamento e lista do teto leem a mesma decisão cumulativa. A tabela preserva o formato de pares versão–horizonte, com adesão explícita das versões exclusivas da HE. O motor continua exigindo a classe exata e o ciclo `12x36`. `app/ponto/services/cartorio.py:162,288,320` · `app/ponto/motor_calculo_v2.py:899` · `app/ponto/services/fechamento.py:1920` · `app/ponto/services/teto_na_lista.py:81`

**RED e contraprova.** Em memória, as versões HE 5, 6 e 7 deram falso, verdadeiro e verdadeiro no motor e no pré-teste. Cada igualdade derrubou a versão 7 no leitor alterado. Na lista do teto, a versão 7 publicou o par fechado e a igualdade deixou a lista vazia. Passaram 23 selos O219 isolados. A base deixou a versão 7 do cartório entrar na HE de setembro e outubro. A candidata preservou as respostas `None`, `1` e `4` para 08 a 10. O selo com `freezegun` e a prova integrada ficam [nao verificado]. `app/ponto/tests/test_o219_versao_da_regra.py:84,143,220` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:65,490`

### 3. Veto do acervo

O backfill devolve o motivo antes de alterar `furo_apurado` ou `lavrado_em`, e o comando publica a recusa. A retificação usa `RegenRecusada` antes da primeira escrita de célula. Esse é o sinal que o consumidor do passivo validado já converte em recusa com reversão do ato. Quando o chamador já tomou a trava do colaborador, a retificação verifica a ordem antes de tentar adquirir a trava da empresa. `app/ponto/services/dia_pago.py:725` · `app/ponto/management/commands/apurar_furo_da_exportada.py:131,172` · `app/ponto/portas/regen_exportada.py:268` · `app/chamados/services/passivo_validado.py:449,534`

**RED e contraprova.** Com uma linha nula na sonda, novembro foi recusado e outubro atualizou os dois campos. O mutante atualizou os dois em novembro. Na retificação, a candidata recusou e o mutante alcançou o escritor da primeira célula. Os testes Django cobram exportada, paga sem TXT e ambas, com competência aberta como controle do backfill. Persistência e concorrência pela porta real ficam [nao verificado]. O furo é consumido pelo espelho e pela testemunha da folha. `app/ponto/tests/test_par_pelo_turno_acervo.py:220,251` · `app/ponto/services/espelho.py:450` · `app/folha/porta_export.py:479`

### 4. Pauta da 09

O comando atual omite `calcular_devido=True`. Na competência guardada, esse ramo devolve o próprio gravado. Para completar os três lados, o ponto que precisa de aval é o **tratamento da partição histórica na valoração por jornada**, em `app/ponto/motor_calculo_v2.py:2158`, com a chamada antes do reflexo semanal. A apuração antiga conserva o segmento e a base, mas não publica `particao_do_par`. A chamada direta sobre um par legado reproduziu `TypeError` ao ler `['autorizadas']`. Forçar a versão 6 na apuração inteira também muda o despacho do pareamento. Calcular as faixas após a composição deixaria o reflexo semanal com a HE anterior. Deixei a Pauta sem alteração parcial. Seus REDs, mutantes, deduplicação e os valores dos três colaboradores da 09 ficam [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121,184` · `app/ponto/services/fechamento.py:802` · `app/ponto/motor_calculo_v2.py:1066,2169,3104,3182,3382` · `app/pautas/services.py:334`

### 5. Emissão do TXT

A testemunha registra a versão e os casos sem medida. POST, modelo e regerador consultam a mesma função. O POST consulta antes da aprovação, e o regerador consulta antes de `NOVO` também no ensaio. Nas entradas que registram o TXT, a consulta toma a trava do pedido vigente. A comparação usa o `DiaPago` e os formatadores Domínio para conferir as rubricas do candidato. A montagem do arquivo continua nas portas existentes. O download lê os bytes registrados. `app/folha/porta_export.py:537,844,1187,1460,1537` · `app/folha/views.py:228,240,567` · `app/folha/models.py:185` · `app/folha/management/commands/regerar_txt_dominio.py:102`

**RED e contraprova.** A sonda da função comum recusou lista ausente, lista não vazia, versão ausente e HE divergente. Os quatro mutantes correspondentes aceitaram. O registro válido da rubrica `0150` trouxe `125` centésimos, e a competência histórica passou pela saída legada. Os testes Django cobram a falta de medida ao lado de um apto, a recusa nas três entradas e a igualdade entre o registro `10` do ensaio, do POST e do modelo. Essas execuções ficam [nao verificado]. `app/folha/porta_export.py:1543,1554` · `app/folha/tests/test_porta_do_export.py:715,740,768`

### Mutantes independentes

Os blocos passaram por `git apply --check --unidiff-zero` a partir da raiz. As mortes observadas foram nas sondas descritas acima. A execução dos demais mutantes pelo Code fica [nao verificado].

**1. Repor o CNPJ excluído.** `app/ponto/tests/test_par_pelo_turno_acervo.py:51`

```diff
diff --git a/app/ponto/tests/test_par_pelo_turno_acervo.py b/app/ponto/tests/test_par_pelo_turno_acervo.py
--- a/app/ponto/tests/test_par_pelo_turno_acervo.py
+++ b/app/ponto/tests/test_par_pelo_turno_acervo.py
@@ -51 +51 @@
-                razao_social=f'PAR acervo {situacao}', cnpj=f'[cpf]{numero:03d}',
+                razao_social=f'PAR acervo {situacao}', cnpj=f'[cpf]{numero:03d}',
```

**1. Repor o `dict` na fixture da ata.** `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:213`

```diff
diff --git a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
--- a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
+++ b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
@@ -213 +212,0 @@
-        from ponto.turnos import _PapeisDaAta
@@ -221,3 +220,2 @@
-                papeis = _PapeisDaAta()
-                papeis.update((b.timestamp.replace(tzinfo=None), papel)
-                              for b, papel in zip(lote, ('E', 'Xi', 'Xi', 'S'), strict=True))
+                papeis = {b.timestamp.replace(tzinfo=None): papel
+                          for b, papel in zip(lote, ('E', 'Xi', 'Xi', 'S'), strict=True)}
```

**1. Recapturar as variáveis do laço.** `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:226`

```diff
diff --git a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
--- a/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
+++ b/app/ponto/tests/test_par_pelo_turno_v6_volta2.py
@@ -226 +226 @@
-                def observar(*args, transportadas=transportadas, entrada=lote[0].timestamp, **kwargs):
+                def observar(*args, **kwargs):
@@ -228 +228 @@
-                    transportadas.append(trio[2][entrada])
+                    transportadas.append(trio[2][lote[0].timestamp])
```

**1. Retirar o leitor do módulo falso C11.** `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:38`

```diff
diff --git a/app/ponto/tests/test_razao_sobra_c11_sem_banco.py b/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
--- a/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
+++ b/app/ponto/tests/test_razao_sobra_c11_sem_banco.py
@@ -38 +37,0 @@
-             pausas_batidas_do_turno=lambda _: (),
```

**2. Admitir na HE a versão de outro assunto.** `app/ponto/services/cartorio.py:313`

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -313 +313 @@
-            (v < VERSAO_HE_POR_JORNADA or v in VERSOES_EXCLUSIVAS_HE) if assunto == 'he'
+            True if assunto == 'he'
```

**2. Exigir igualdade no motor.** `app/ponto/motor_calculo_v2.py:905`

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -905 +905 @@
-            self.he_por_jornada = versao_he_por_jornada(versao_he)
+            self.he_por_jornada = versao_he_por_jornada(versao_he) and versao_he == 6
```

**2. Exigir igualdade no pré-teste.** `app/ponto/services/fechamento.py:1934`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1934 +1934 @@
-    if not versao_he_por_jornada(versao):
+    if not versao_he_por_jornada(versao) or versao != 6:
```

**2. Exigir igualdade na lista do teto.** `app/ponto/services/teto_na_lista.py:81`

```diff
diff --git a/app/ponto/services/teto_na_lista.py b/app/ponto/services/teto_na_lista.py
--- a/app/ponto/services/teto_na_lista.py
+++ b/app/ponto/services/teto_na_lista.py
@@ -81 +81 @@
-                    if versao_he_por_jornada(versao):
+                    if versao_he_por_jornada(versao) and versao == 6:
```

**3. Ignorar o veto no backfill do furo.** `app/ponto/services/dia_pago.py:733`

```diff
diff --git a/app/ponto/services/dia_pago.py b/app/ponto/services/dia_pago.py
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -733 +733 @@
-                if competencia_entregue_ou_paga(colab.empresa_id, mes, ano):
+                if competencia_entregue_ou_paga(colab.empresa_id, mes, ano) and False:
```

**3. Ignorar o veto na retificação.** `app/ponto/portas/regen_exportada.py:270`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -270 +270 @@
-        if (empresa
+        if (False and empresa
```

**5. Omitir `cadastro_zero` da testemunha.** `app/folha/porta_export.py:540`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -540,2 +539,0 @@
-        if versao_he is not None and it.get('motivo') == 'cadastro_zero':
-            sem_medida_he.append({'colab': it['colaborador_id'], 'motivo': it['detalhe']})
```

**5. Ler lista ausente como lista vazia.** `app/folha/porta_export.py:1556`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1556 +1556 @@
-    sem_medida = detalhe.get('sem_medida_he')
+    sem_medida = detalhe.get('sem_medida_he', [])
```

**5. Aceitar lista não vazia.** `app/folha/porta_export.py:1557`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1557 +1557 @@
-    if sem_medida != []:
+    if sem_medida is None:
```

**5. Presumir a versão quando ausente.** `app/folha/porta_export.py:1554`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1554 +1554 @@
-    if not versao_he_por_jornada(versao) or detalhe.get('versao_he') != versao:
+    if not versao_he_por_jornada(versao) or detalhe.get('versao_he', versao) != versao:
```

**5. Omitir a comparação com a lavra.** `app/folha/porta_export.py:1559`

```diff
diff --git a/app/folha/porta_export.py b/app/folha/porta_export.py
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1559 +1559 @@
-    return _conferir_valores_do_txt(empresa, mes, ano, conteudo)
+    return ''
```

**5. Pular a consulta no POST.** `app/folha/views.py:231`

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -134 +133,0 @@
-    from folha.porta_export import conferir_emissao_he
@@ -231 +230 @@
-        recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
+        recusa = ''
```

**5. Pular a consulta no modelo.** `app/folha/models.py:186`

```diff
diff --git a/app/folha/models.py b/app/folha/models.py
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -183 +182,0 @@
-        from folha.porta_export import conferir_emissao_he
@@ -186 +185 @@
-            recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
+            recusa = ''
```

**5. Pular a consulta no regerador.** `app/folha/management/commands/regerar_txt_dominio.py:102`

```diff
diff --git a/app/folha/management/commands/regerar_txt_dominio.py b/app/folha/management/commands/regerar_txt_dominio.py
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -50 +49,0 @@
-        from folha.porta_export import conferir_emissao_he
@@ -102 +101 @@
-                recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
+                recusa = ''
```

## 13/12 23:22 · sessao e08402ff5892 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: CONTINUAR com uma volta curta para corrigir a inferência de “sem batida” | onde: app/folha/causas.py:68

## 1. Realizado positivo, entrada apagada e saída desconhecida

**Há caminho de produção capaz de lavrar essa combinação.** A c4 reproduziu o resultado pelo produtor da ata e pelo leitor em memória. A composição abaixo mostra como a grade de produção pode fornecer os insumos. A execução ponta a ponta e a ocorrência na base real ficam [nao verificado]. `x_laudo_c4.md:5` · `app/escala/utils.py:1849–1895,2031–2049,2198–2218` · `app/ponto/services/cartorio.py:1365–1371,1604–1608`

- **Parcial e dispensa.** A grade escreve `tipo_dia='ausencia'`, `cobertura_parcial` e `periodo_parcial` para a ausência aprovada que cobre parte do dia. Com período declarado, dispensa a posição ainda `missing` cujo marco previsto cai dentro do período. O cartório leva a dispensa à lâmpada e copia os carimbos da parcial para a ata. `app/escala/utils.py:1309–1313,1341–1378` · `app/ponto/services/cartorio.py:623–627,744–748,801–806`
- **Realizado.** O juiz soma os trechos fechados dos turnos atribuídos ao dia, inclusive o trecho já fechado de um turno ainda aberto. A grade escreve zero quando recebe `sem_turno` e leva o número nos demais casos. O cartório copia esse número. **Pode haver minutos positivos sem par casado nas lâmpadas da mesma ata** porque o pareamento do turno e a atribuição às posições da régua são operações distintas. `app/ponto/turnos.py:592–605,690–754` · `app/escala/utils.py:2198–2218` · `app/ponto/services/cartorio.py:770–780`
- **Apagada, desconhecida e pendente.** `lampadas_do_dia` grava a E como `acesa=False` se sua chave está na régua e a posição está vazia ou `missing`. Para a S do DNA sem posição na régua, com realizado positivo e sem hora conhecida nas posições ou órfãs da linha, grava `acesa=None, luz=None`. `_ata_ate_o_teto` só acrescenta `pendente=True` a uma lâmpada **apagada** cujo marco ainda não venceu. A S já desconhecida passa intacta. O vencimento é inclusivo em `marco + 30 min`. `app/ponto/services/cartorio.py:658–714,744–748,945–955,970–983`
- **Gravação e leitura.** Em `apply_`, o cartório chama `lavrar_veredito` e `carimbar` persiste a ata. A grade mensal lê essa ata e projeta o realizado, o `missing` e os carimbos. Só projeta `pendente` quando a lâmpada o traz. `app/ponto/services/cartorio.py:2178–2214,2480–2485` · `app/ponto/portas/celula.py:1281–1289,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:173–205,543–567`

**Cenário para o RED pela porta.** No último dia D da competência, o DNA congelado prevê **23h–07h30**, mas a régua dos templates tem E às **23h** e S às **06h**, sem S às **07h30**. D+1 prevê **03h–07h**, sem intervalo, e recebe as duas batidas nesses horários. A grade percorre as datas em ordem inversa e pode consumir as duas batidas na linha de D+1. O pareador pode fechar o mesmo par na véspera D, pois a entrada antecede o fim noturno e a saída cabe no envelope. D fica com **240 minutos**, sem hora casada ou órfã na linha. Uma parcial aprovada fora dos marcos conserva a E apagada. A S sem coluna sai desconhecida, sem `pendente`. O caso é derivado do código. Sua execução integral está [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:73–103` · `app/escala/utils.py:258–296,1470–1497,1533–1546,1849–1895,1961–1983,2114–2119` · `app/ponto/turnos.py:223–238,292–331,1283–1290,1493–1499,3230–3234` · `app/escala/utils.py:1341–1378` · `app/ponto/services/cartorio.py:658–714`

## 2. Contrato e comparação com a main

A comparação usa a main reconstruída do diff fornecido. O hash Git da cópia e a versão implantada ficam [nao verificado]. Em cada linha, a mesma ata é o único dia candidato a previsto, sem isenção, órfã ou veredito da régua. `x_diff.txt:45` · `x_dossie.md:13–17` · `app/folha/causas.py:32–76,114–132`

| Achado | Main do diff | C4 e efeito para o DP |
|---|---|---|
| **1. Realizado positivo, E apagada, S desconhecida** | **0/0**, `sem_escala`. Omite a parcial. | **1/1**, `adesao_zero`, com **“nunca bateu”** na lista. A omissão já existia na main. A acusação é regressão da obra e pior para o DP porque contradiz a própria ata. O erro está reproduzido em memória e o caminho de lavra está identificado pelo código. **Bloqueia.** `x_diff.txt:45` · `x_laudo_c4.md:5` · `app/folha/causas.py:55–76,125–127` · `app/templates/ponto/_fech_linha.html:29–32` · `app/docs/LEIS.md:122` · `CLAUDE.md:162–167` |
| **2. E casada, realizado positivo, S pendente, fase declarada** | **0/0**, `sem_escala`, com tooltip genérico. | **1/0**, `sem_furo`, com **0 dispensadas / 1 pendente** no JSON. Lista e lote mostram traço. “Sem escala” é pior para o diagnóstico do DP porque contradiz a previsão lavrada. Acrescentando um dia comum completo, ambas mostram o mesmo traço de `sem_furo`, com **1/0** na main e **2/0** na c4. A condição do template é anterior à obra. **Fila, sem bloqueio.** `x_diff.txt:45` · `x_laudo_c4.md:6` · `app/folha/causas.py:92–112,137–151` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8` |

O **dossiê** contrata o diagnóstico mensal sobre a ata e descreve como a lista lê palavra e evidência. O brief limita a edição ao classificador e aos testes. A decisão 2 do brief c3 exige os fatos nos retornos aplicáveis do classificador, inclusive no JSON de `sem_furo`. O **BACKLOG** nomeia a divergência de `folha/causas.py` e pede medição do leitor. O tooltip de `sem_furo` fica fora desse aceite e segue para ESMERIL. `x_dossie.md:9,25` · `x_decisao_laco_c2.md`, brief c3, decisão 2 · `app/docs/BACKLOG.md:929` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:162–170`

## 3. Forma menor

Conte pela lista de **dias com furo nominal** e filtre essa mesma lista uma vez para sustentar “sem batida”. Em janela com parcial, aplique o filtro a cada dia que entraria na frase, inclusive o dia comum. Uma guarda global seria mais curta, mas silenciaria um dia comum comprovadamente sem batida se outro previsto da janela tivesse minutos, batida ou pendência. O filtro por dia conserva a resposta útil da janela mista. `app/folha/causas.py:50–76,125–163` · `app/folha/tests/test_causas.py:302–310` · `app/ponto/supra_juiz.py:104–111`

```python
furos = [d for d in prev if d not in cadastro and _miss(d)]
sem_batida = [
    d for d in furos if not parciais or not (
        minutos_positivos(d) or _celulas_com_hora(d["celulas"])
        or d.get("orfas") or tem_carimbo_pendente(d)
    )
]
```

Os nomes do esboço representam leituras dos campos existentes. `len(furos)` dá a contagem nominal. Só `sem_batida` sustenta as frases de adesão, troca e falta. A régua mantém a precedência, a fase lavrada pode decidir em **1/0** e a evidência usa o mesmo `resultado`, inclusive em `sem_furo`. Assim o diagnóstico deixa de afirmar ausência de batida quando a ata traz sinal em contrário, conserva a pendência expressa e pode dizer **“marco apagado e realizado positivo lavrado”** sem atribuir uma batida à ponta desconhecida. `app/escala/services/leitor_celula.py:173–205,549–567` · `app/ponto/services/lastro.py:150–162` · `app/folha/causas.py:92–112,120–163` · `app/docs/LEIS.md:97,122`

**Só contar a parcial é insuficiente.** Trocar os contadores e conservar as frases pode produzir `sem_furo` com furo positivo ou “sem batida” em desacordo com a ata. Um subtotal factual deixaria o diagnóstico mensal por corrigir. A entrada da obra segue demonstrada no recorte relatado no dossiê, com **52 dias previstos omitidos**, **23 com furo nominal omitido** e **10 colaboradores distintos** com furo omitido na empresa 2 em novembro. A origem já publica os fatos, e o ajuste cabe no leitor. `x_dossie.md:5` · `app/folha/causas.py:41–76,137–163` · `app/escala/services/leitor_celula.py:543–567` · `app/docs/BACKLOG.md:929` · `CLAUDE.md:175–179,233–238`

## 4. Minutos, valores, retenção e exportada

**Com as mesmas entradas, o efeito do diff é zero em minutos, valores, retenção e linhas de TXT pelo código.** O fechamento deriva os minutos e a coluna mensal de previstos à parte. A retenção lê seus próprios motivos, o TXT seleciona os itens `entra` e monta rubricas, e o ranking usa `FuroDiario`. Depois de nova lavra, o Retrato pode mudar o tipo e o recorte de linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–855,1093–1098,1448–1454` · `app/escala/services/furos_diarios.py:171–179` · `app/folha/retrato_folha.py:416–427,1171–1175,1254`

**Exportada.** O dossiê relata zero cruzamentos com TXT vigente no recorte da sonda. Escrita efetiva em exportada [nao verificado]. Fora da guarda, um recálculo futuro pode regravar o JSON inclusive em mensal aprovado e mudar o hash. A emissão de um novo TXT é outro ato. A causa isolada fica fora do comparador numérico que aciona o aviso automático da Pauta DP. Na guarda da cópia, **09/2026**, a porta genérica veta a empresa com TXT vigente e reconfirma sob trava. `x_dossie.md`, §§6 e 8 · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415,1867–1879` · `app/ponto/portas/regen_exportada.py:56–90`

**DECIDIDO PELA LEI 7b, PARADA 3(c): CONTINUAR com uma volta curta | contestavel.** Resta uma regressão no leitor mensal. Uma seleção única dos furos que sustentam a frase resolve a classe com os fatos já lavrados. `CLAUDE.md:162–179,212–219` · `app/docs/LEIS.md:60,97,122`

## Brief da volta

**CENSO FECHADO**

Escritores

- app/ponto/management/commands/gerar_celulas.py:73 — congela o DNA do dia.
- app/ponto/turnos.py:690 — calcula o realizado dos turnos pareados.
- app/escala/utils.py:1341 — escreve parcial, período e dispensa na grade.
- app/escala/utils.py:1890 — guarda posições, órfãs e fase.
- app/escala/utils.py:2198 — escreve o realizado na grade.
- app/ponto/services/cartorio.py:630 — monta as lâmpadas.
- app/ponto/services/cartorio.py:763 — monta a ata com os fatos da grade.
- app/ponto/services/cartorio.py:970 — carimba a pendência no teto.
- app/ponto/services/cartorio.py:2178 — entrega a ata à porta.
- app/ponto/portas/celula.py:1281 — atribui `CelulaDia.ata`.
- app/ponto/portas/celula.py:1374 — persiste a lavra.
- app/folha/causas.py:28 — monta o JSON do diagnóstico.
- app/ponto/services/fechamento.py:1323 — atribui a causa mensal.
- app/ponto/services/fechamento.py:1363 — persiste o mensal aberto ou já gravado.
- app/folha/management/commands/lavrar_retrato_folha.py:77 — materializa o Retrato.

Leitores

- app/folha/export.py:329 — delimita a janela mensal.
- app/escala/services/leitor_celula.py:170 — projeta as lâmpadas e seus carimbos.
- app/escala/services/leitor_celula.py:543 — transporta realizado, órfãs, fase e parcial.
- app/ponto/services/lastro.py:150 — lê a pendência lavrada para conferência.
- app/chamados/juizes.py:494 — reconhece a parcial carimbada.
- app/ponto/supra_juiz.py:104 — lê a batida casada e exclui a isenção sintética.
- app/folha/causas.py:89 — lê previsão diária e aplica a régua recebida.
- app/ponto/services/fechamento_lista.py:126 — entrega o JSON à lista.
- app/templates/ponto/_fech_linha.html:29 — renderiza palavra, tooltip ou traço.
- app/templates/ponto/fechamento.html:268 — inclui a linha na lista inicial.
- app/templates/ponto/_fech_lote.html:8 — inclui a mesma linha no lote.
- app/folha/retrato_folha.py:1171 — lê a palavra gravada.
- app/ponto/portas/regen_exportada.py:56 — inclui o JSON no hash.

**DECISÕES**

1. Preserve isenção, `_preve`, integral fora, parcial carimbada dentro e um furo por dia com `missing`. `sem_periodo` soma previsto e vai à evidência de CADASTRO. Preserve a saída integral de janelas sem parcial e o tratamento de atas agregadas sem carimbo. `app/folha/causas.py:32–89` · `app/escala/services/leitor_celula.py:205–233,560–567` · `app/docs/CORTES.md:478`
2. Em janela com parcial, use uma seleção por dia para as três frases. Com furo nominal e sem dia que sustente a frase, use `indeterminado` com os fatos, salvo decisão da régua ou da fase lavrada. Preserve os fatos de marco apagado, casada, órfã, dispensa, pendência e CADASTRO na saída comum. Registre o realizado positivo já lavrado quando ele for o fato que impede a frase. `app/folha/causas.py:92–163` · `app/docs/LEIS.md:97,122`
3. Preserve a prioridade da régua reconhecida sobre a fase **inclusive em 1/0** e a evidência no JSON de `sem_furo`. Encaminhe o traço da lista e do lote para ESMERIL. `app/folha/causas.py:108–151` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:168–170`

**RED e mutantes**

1. **Realizado positivo pela porta.** Monte o cenário noturno, julgue D passado, recarregue a ata e leia a grade. Afirme **240 minutos**, E apagada, S desconhecida, zero pendentes, zero casadas e órfãs em D, e **1/1, `indeterminado`**, com realizado positivo na evidência. Na janela mista, outro dia comum furado e sem sinal ainda sustenta a frase sozinho. Mate o mutante que ignora o realizado nos três caminhos de adesão, falta e troca. `app/ponto/services/cartorio.py:658–714,770–780,2397–2485` · `app/folha/causas.py:55–76,125–163`
2. **Dois sobreviventes da c4.** Com **1/0, `sem_furo`**, E casada, realizado positivo e S pendente, afirme o JSON completo com **0 dispensadas / 1 pendente**. Mate o mutante que retira os fatos de `sem_furo`. Com **1/0** e `sem_ancora` lavrado, afirme fase sem régua e vitória da régua reconhecida com os mesmos fatos quando fornecida. Mate o mutante que faz a régua perder só para fase com zero furos. `x_laudo_c4.md:17` · `app/folha/causas.py:92–112,120–151` · `app/folha/tests/test_causas.py:312–330`
3. **Guardas anteriores.** Reexecute lâmpada antiga desconhecida, só pendência com furo antes e no teto inclusivo, órfã no dia furado, casada com furo, dispensa, CADASTRO, integral, isenção e igualdade integral sem parcial. Mate os mutantes que inventam pendência pelo estado, só a mostram junto de dispensa ou com zero furos, ignoram casada ou órfã, escondem fase sem furo, restauram o filtro só por `trabalho` ou contam CADASTRO como furo de batida. `app/folha/tests/test_causas.py:95–194,215–330,412–489,601–627` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/docs/LEIS.md:99`

**Limites.** A futura edição fica em `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Use a ata como fonte única, com os juízes e portas existentes. A volta fica no diagnóstico mensal, sem relavra histórica, escrita em exportada ou alteração de template, grade, ata, emissão, retenção, ranking ou TXT. Confira o encaixe com a guarda `sem_ata` de JUSTIFICATIVA-PAGA-O-PERIODO antes do pouso. Esta revisão foi somente leitura. RED novo, suíte em banco e integração com `sem_ata` [nao verificado]. `app/docs/GLOSSARIO.md:11–12` · `app/docs/BACKLOG.md:2527` · `app/docs/RELATO-ARQUIVO.md:45894` · `CLAUDE.md:171–178,189–192`

## 13/12 23:20 · sessao e08402ff5892 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: CONTINUAR com uma volta curta em folha/causas.py para corrigir a inferência de “sem batida” | onde: app/folha/causas.py:68

## 1. Realizado positivo com entrada apagada e saída desconhecida

**Há caminho de produção capaz de lavrar essa ata.** O laudo c4 reproduziu a combinação pelo produtor da ata e pelo leitor em memória. A leitura da cópia mostra como a grade de produção pode fornecer os insumos. A execução ponta a ponta e a ocorrência em produção ficam [nao verificado]. `x_laudo_c4.md:5` · `app/escala/utils.py:1849–1895,2031–2049,2198–2218` · `app/ponto/services/cartorio.py:1365–1371,1604–1608`

- **Parcial e período.** A grade marca `tipo_dia='ausencia'`, `cobertura_parcial` e `periodo_parcial` para a ausência aprovada que cobre parte do dia. Com período declarado, só dispensa a posição ainda `missing` cujo marco previsto cai dentro dele. `ata_do_dia` copia os carimbos da parcial. `app/escala/utils.py:1309–1313,1341–1378` · `app/ponto/turnos.py:2682–2699` · `app/ponto/services/cartorio.py:801–806`
- **Minutos.** `realizado_dos_turnos` soma os trechos fechados pelo pareador na data do turno, inclusive um trecho já fechado de turno ainda aberto. A grade escreve zero quando a autoridade devolve `sem_turno` e leva o número nos demais casos. O cartório copia esse número: **pode haver realizado positivo sem par casado nas lâmpadas da mesma ata**, pois o par do juiz e a atribuição nominal à régua são duas operações. `app/ponto/turnos.py:592–605,690–754` · `app/escala/utils.py:2198–2218` · `app/ponto/services/cartorio.py:770–780`
- **Entrada apagada, saída desconhecida e pendência.** `lampadas_do_dia` escreve `acesa=False` para a E presente na régua cuja posição está vazia ou `missing`. Para uma S do DNA sem posição na régua, sem hora real atribuível e com realizado positivo sem hora conhecida na linha, grava `acesa=None, luz=None`. Em outra operação, `_ata_ate_o_teto` acrescenta `pendente=True` somente a uma lâmpada **apagada** cujo marco ainda não venceu. O vencimento é inclusivo em `marco + 30 min`. A S já desconhecida passa intacta. `app/ponto/services/cartorio.py:658–714,744–748,945–955,970–983`
- **Persistência e leitura.** `julgar_celula` chama o julgamento do lote para uma célula. Com `apply_`, o cartório entrega a ata a `lavrar_veredito` e `carimbar` a persiste. O leitor mensal projeta `missing`, hora, minutos e carimbos da ata. Ele só publica `pendente` quando a lâmpada traz esse carimbo. `app/ponto/services/cartorio.py:2178–2214,2480–2485` · `app/ponto/portas/celula.py:1281–1289,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:173–205,543–567`

**Cenário para provar pela porta.** Em D, o DNA noturno congelou **23h–07h30**, mas a régua dos templates ainda tem a E das **23h** e já usa **06h** como saída, sem coluna S às **07h30**. Em D+1, a previsão é **03h–07h**, sem intervalo, com essas duas batidas apuráveis. A grade percorre as datas em ordem inversa e pode consumir ambas em D+1. O pareador pode atribuir o par à véspera D porque a entrada cai antes do fim noturno e a saída cabe no envelope. Assim D recebe **240 minutos**, com a E apagada e sem hora ou órfã naquela linha. Uma parcial aprovada em D, fora dos marcos, preserva a E apagada. A S ausente da régua sai desconhecida, sem `pendente`. É um cenário derivado do código para o RED, com passagem integral [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:73–103` · `app/escala/utils.py:258–296,1470–1497,1533–1546,1849–1895,1961–1983,2114–2119` · `app/ponto/turnos.py:223–238,292–331,1283–1290,1493–1499,3230–3234` · `app/escala/utils.py:1341–1378` · `app/ponto/services/cartorio.py:658–714`

## 2. Comparação com a main e contrato

A comparação usa o lado removido do diff fornecido. O hash Git da cópia e a versão implantada ficam [nao verificado]. Nas duas linhas abaixo, a mesma ata é o único dia candidato a previsto, sem isenção, órfã ou veredito da régua. `x_diff.txt:45` · `x_dossie.md:13–17` · `app/folha/causas.py:32–76,114–132`

| Achado | Main do diff | C4 e efeito para o DP |
|---|---|---|
| **1. Realizado positivo, E apagada, S desconhecida** | **0/0**, `sem_escala`. A parcial fica fora da previsão. | **1/1**, `adesao_zero`, com **“nunca bateu”** na lista. A omissão da main já era um defeito. A acusação é regressão da obra e pior para o DP, pois contradiz o realizado da própria ata. O erro do classificador está reproduzido em memória, há caminho de lavra pelo código e a execução completa segue [nao verificado]. **Bloqueia.** `x_diff.txt:45` · `x_laudo_c4.md:5` · `app/folha/causas.py:55–76,125–127` · `app/templates/ponto/_fech_linha.html:29–32` · `app/docs/LEIS.md:122` · `CLAUDE.md:162–167` |
| **2. E casada, realizado positivo, S pendente, fase declarada** | **0/0**, `sem_escala`, com tooltip genérico. | **1/0**, `sem_furo`, com **0 dispensadas / 1 pendente** no JSON. Lista e lote mostram traço sem tooltip. Para o diagnóstico do DP, “sem escala” é pior porque contradiz a previsão lavrada. Com um dia normal completo junto, a main dá **1/0** e a c4 **2/0**, ambas `sem_furo` e com o mesmo traço. A regra de exibição é anterior à obra. **Fila, sem bloqueio.** `x_diff.txt:45` · `x_laudo_c4.md:6` · `app/folha/causas.py:92–112,137–151` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8` |

O **dossiê**, §§1–2 e 6, contrata o diagnóstico mensal sobre a ata e descreve a lista como leitora da palavra e da evidência. O brief limita a edição a `causas.py` e seus testes. A decisão 2 do brief c3 exige que os fatos cheguem às saídas aplicáveis do classificador, o que inclui o JSON de `sem_furo`. O **BACKLOG** registra a divergência de `folha/causas.py` e a medição desse leitor. O tooltip de `sem_furo` fica fora desse aceite e segue para ESMERIL. `x_dossie.md:9,25` · `x_decisao_laco_c2.md`, brief c3, DECISÕES 2 · `app/docs/BACKLOG.md:929` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:162–170`

## 3. Forma menor

Use a lista dos **dias com furo nominal** para contar e filtre essa mesma lista uma vez para saber quais dias sustentam “sem batida”. Nas janelas com parcial, faça a mesma pergunta para cada dia candidato à frase, inclusive o dia comum. Assim outro dia genuinamente sem batida continua sustentando a frase numa janela mista. A guarda em toda a janela seria mais curta, mas silenciaria esse outro dia ao encontrar qualquer batida ou minuto em um previsto. `app/folha/causas.py:50–76,125–163` · `app/folha/tests/test_causas.py:302–310` · `app/ponto/supra_juiz.py:104–111`

```python
furos = [d for d in prev if d not in cadastro and _miss(d)]
sem_batida = [
    d for d in furos if not parciais or not (
        minutos_positivos(d) or _celulas_com_hora(d["celulas"])
        or d.get("orfas") or tem_carimbo_pendente(d)
    )
]
```

Os nomes no esboço representam leituras diretas dos campos já projetados. `len(furos)` dá a contagem nominal, e só `sem_batida` alimenta as três frases de adesão, troca e falta. A régua mantém a precedência, a fase lavrada pode decidir mesmo em **1/0**, e a evidência passa pelo mesmo `resultado`, inclusive em `sem_furo`. Isso deixa de afirmar ausência de batida quando há realizado, casada, órfã ou pendência no dia, e reserva “pendente” para o carimbo efetivo. A evidência pode dizer **“marco apagado e realizado positivo lavrado”** sem atribuir uma batida a uma ponta. `app/escala/services/leitor_celula.py:173–205,549–567` · `app/ponto/services/lastro.py:150–162` · `app/folha/causas.py:92–112,120–163` · `app/docs/LEIS.md:97,122`

**Só contar a parcial é insuficiente para o contrato.** Ampliar os contadores oficiais e conservar a palavra pode produzir `sem_furo` com furo positivo, ou “sem batida” em desacordo com a ata. Um subtotal factual seria uma entrega menor, com a divergência do diagnóstico ainda aberta. A entrada da obra segue demonstrada no recorte relatado pelo dossiê: **52 dias previstos omitidos**, **23 com furo nominal omitido** e **10 colaboradores distintos** com furo omitido na empresa 2 em novembro. A origem já publica os fatos, e o ajuste cabe no leitor mensal. `x_dossie.md:5` · `app/folha/causas.py:41–76,137–163` · `app/escala/services/leitor_celula.py:543–567` · `app/docs/BACKLOG.md:929` · `CLAUDE.md:175–179,233–238`

## 4. Minutos, valores, retenção e exportada

**Com as mesmas entradas, o diff muda o diagnóstico, com efeito zero sobre minutos, valores, retenção e linhas de TXT pelo código.** Minutos e coluna mensal de previstos são calculados à parte, a retenção lê seus próprios motivos, e o TXT seleciona os itens `entra` e monta rubricas. O ranking usa `FuroDiario`. O Retrato pode mudar a palavra e o recorte após nova lavra de linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–855,1093–1098,1448–1454` · `app/escala/services/furos_diarios.py:171–179` · `app/folha/retrato_folha.py:416–427,1171–1175,1254`

**Exportada.** O dossiê relata **zero cruzamentos com TXT vigente** no recorte da sonda. Escrita efetiva em exportada [nao verificado]. Fora da guarda, um recálculo futuro pode regravar o JSON até em mensal aprovado e mudar o hash, sem emitir TXT nesse ato. A causa isolada fica fora do comparador numérico que aciona o aviso automático da Pauta DP. Na guarda da cópia, **09/2026**, a porta genérica veta a empresa com TXT vigente e reconfirma sob trava. A volta fica restrita à cópia e ao diagnóstico. `x_dossie.md`, §§6 e 8 · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415,1867–1879` · `app/ponto/portas/regen_exportada.py:56–90` · `CLAUDE.md:189–192`

**DECIDIDO PELA LEI 7b, PARADA 3(c): CONTINUAR com uma volta curta | contestavel.** Resta uma regressão no leitor mensal. Uma única seleção dos furos que sustentam a frase resolve a classe usando a ata já lavrada. `CLAUDE.md:162–179,212–219` · `app/docs/LEIS.md:60,97,122`

## Brief da volta

**CENSO FECHADO**

Escritores

- app/ponto/management/commands/gerar_celulas.py:73 — congela o DNA do dia.
- app/ponto/turnos.py:690 — calcula o realizado do turno pareado.
- app/escala/utils.py:1341 — escreve parcial, período e dispensa.
- app/escala/utils.py:1890 — guarda posições, órfãs e fase da grade.
- app/escala/utils.py:2198 — publica o realizado por dia na grade.
- app/ponto/services/cartorio.py:630 — monta as lâmpadas.
- app/ponto/services/cartorio.py:763 — monta a ata com os fatos da grade.
- app/ponto/services/cartorio.py:970 — carimba a pendência no teto.
- app/ponto/services/cartorio.py:2178 — entrega a ata à porta de persistência.
- app/ponto/portas/celula.py:1281 — atribui `CelulaDia.ata`.
- app/ponto/portas/celula.py:1374 — persiste a lavra.
- app/folha/causas.py:28 — monta o JSON do diagnóstico.
- app/ponto/services/fechamento.py:1323 — atribui a causa mensal.
- app/ponto/services/fechamento.py:1363 — persiste o mensal aberto ou já gravado.
- app/folha/management/commands/lavrar_retrato_folha.py:77 — materializa o Retrato.

Leitores

- app/folha/export.py:329 — delimita a janela de leitura mensal.
- app/escala/services/leitor_celula.py:170 — projeta o estado e os carimbos das lâmpadas.
- app/escala/services/leitor_celula.py:543 — transporta realizado, órfãs, fase e parcial.
- app/ponto/services/lastro.py:150 — lê a pendência lavrada para a conferência.
- app/chamados/juizes.py:494 — reconhece a parcial pelos carimbos existentes.
- app/ponto/supra_juiz.py:104 — lê a batida casada e exclui a isenção sintética.
- app/folha/causas.py:89 — lê previsão diária e aplica a régua recebida.
- app/ponto/services/fechamento_lista.py:126 — entrega o JSON à lista.
- app/templates/ponto/_fech_linha.html:29 — renderiza palavra, tooltip ou traço.
- app/templates/ponto/fechamento.html:268 — inclui a linha na lista inicial.
- app/templates/ponto/_fech_lote.html:8 — inclui a mesma linha no lote.
- app/folha/retrato_folha.py:1171 — lê a palavra gravada para o Retrato.
- app/ponto/portas/regen_exportada.py:56 — inclui o JSON gravado no hash.

**DECISÕES**

1. Preserve isenção, `_preve`, integral fora, parcial carimbada dentro e um furo por dia com `missing`. `sem_periodo` soma previsto e vai à evidência de CADASTRO. Preserve a saída integral de janelas sem parcial, incluindo atas agregadas sem o carimbo. `app/folha/causas.py:32–89` · `app/escala/services/leitor_celula.py:205–233,560–567` · `app/docs/CORTES.md:478`
2. Nas janelas com parcial, derive as três frases de uma só seleção por dia. Com furo nominal e sem dia que sustente a frase, use `indeterminado` com os fatos, salvo decisão da régua ou da fase lavrada. Preserve os fatos de marco apagado, casada, órfã, dispensa, pendência e CADASTRO na saída comum. Use o realizado positivo já lavrado como evidência quando ele impedir a frase. `app/folha/causas.py:92–163` · `app/docs/LEIS.md:97,122`
3. Preserve a prioridade da régua reconhecida sobre fase **inclusive em 1/0**. Preserve a evidência no JSON de `sem_furo`. O traço da lista e do lote segue para ESMERIL. `app/folha/causas.py:108–151` · `app/templates/ponto/_fech_linha.html:29–32` · `CLAUDE.md:168–170`

**RED e mutantes**

1. **Novo RED pela porta.** Monte o cenário noturno com DNA histórico, template atual, batidas apuráveis e parcial aprovada. Julgue D passado pela porta, recarregue a ata e leia a grade. Afirme **240 minutos**, E apagada, S desconhecida, zero pendentes, ausência de casada e órfã em D, e **1/1, `indeterminado`** com realizado positivo na evidência. Em janela mista, um dia comum furado e sem sinal ainda sustenta a frase sozinho. Mate o mutante que ignora o realizado, inclusive nos retornos de falta e troca. `app/ponto/services/cartorio.py:658–714,770–780,2397–2485` · `app/folha/causas.py:55–76,125–163`
2. **Dois sobreviventes da c4.** Com **1/0, `sem_furo`**, E casada, realizado positivo e S pendente, afirme o JSON completo com **0 dispensadas / 1 pendente**. Mate o mutante que retira os fatos de `sem_furo`. Em **1/0** com `sem_ancora` lavrado, afirme fase sem régua e vitória da régua reconhecida com os mesmos fatos quando fornecida. Mate o mutante que faz a régua perder apenas para fase com zero furos. `x_laudo_c4.md:17` · `app/folha/causas.py:92–112,120–151` · `app/folha/tests/test_causas.py:312–330`
3. **Guardas anteriores.** Reexecute lâmpada antiga de estado desconhecido, só pendência com furo antes e no teto inclusivo, órfã no dia furado, casada com furo, dispensa, CADASTRO, integral, isenção e igualdade integral sem parcial. Mate os mutantes que inventam pendência pelo estado, só a mostram junto de dispensa ou com zero furos, ignoram casada ou órfã, escondem fase sem furo, restauram o filtro só por `trabalho` ou contam CADASTRO como furo de batida. `app/folha/tests/test_causas.py:95–194,215–330,412–489,601–627` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/docs/LEIS.md:99`

**Limites.** A futura edição fica em `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Reuse a ata como **Single Source of Truth**, com os juízes e portas existentes. O escopo é o diagnóstico mensal, sem relavra histórica, escrita em exportada ou alteração de template, grade, ata, emissão, retenção, ranking ou TXT. Confira o encaixe com a guarda `sem_ata` de JUSTIFICATIVA-PAGA-O-PERIODO antes do pouso. Esta revisão foi somente leitura. RED novo, suíte em banco e integração com `sem_ata` [nao verificado]. `app/docs/GLOSSARIO.md:11–12` · `app/docs/BACKLOG.md:2527` · `app/docs/RELATO-ARQUIVO.md:45894` · `CLAUDE.md:171–178,189–192`

## 13/12 23:19 · sessao 5243f9f841fc · - · - · origem=Ronald (tmux)

O primeiro bloqueio permanece. A c4 demonstrou `1/1, adesao_zero` pelo produtor da ata e pelo leitor em memória. O caminho de produção tem condições para lavrar a combinação. A ocorrência na base real e a execução integrada do exemplo abaixo estão [nao verificado]. `x_laudo_c4.md:5` · `app/ponto/services/cartorio.py:658–714,770–780,1596–1608,2178–2214`

- A grade grava o rótulo de ausência, a parcialidade e o período após ler a ausência aprovada. O número vem de `realizado_do_dia`, sobre os turnos pareados pelo juiz, e a grade declara zero quando o juiz retorna `sem_turno`. Um par real contado pelo juiz pode existir sem duas luzes casadas na ata do mesmo dia. `app/escala/utils.py:1310–1313,1341–1378,2031–2049,2198–2216` · `app/ponto/turnos.py:690–754,757–778`
- O cartório grava a E `False` quando a chave do DNA está na régua e a coluna é `missing` ou não é um dicionário. Grava a S `None`, sem `pendente`, quando a chave do DNA falta na régua, há realizado positivo e o dia montado não tem horas casadas nem órfãs conhecidas. O teto tem outro escritor. `_ata_ate_o_teto` só converte apagadas ainda não vencidas em `None, pendente=True`. `app/ponto/services/cartorio.py:658–714,744–748,770–780,945–955,970–983`
- Um caminho estático usa o último dia da competência D, DNA congelado `E23:00/S07:30`, template com `E23:00/S06:00`, D+1 com previsão `E03:00/S07:00`, duas batidas exatamente nesses horários de D+1 e parcial declarada em D fora do marco E. A união dos templates contém a E de D e omite a S do DNA. O alinhamento visita D+1 primeiro e consome as duas batidas. O juiz do par ainda pode atribuir as 03h–07h à véspera noturna pelo DNA e pelo envelope, e a reconciliação só move bordas órfãs quando dispõe dos slots das duas pontas. Assim D pode chegar ao cartório com 240 minutos, E apagada e S desconhecida. `app/config/settings/base.py:160–166` · `app/escala/utils.py:85–109,258–286,660–704,1496–1497,1542–1545,1755–1766,1849–1858,2115–2118,2146–2161` · `app/ponto/turnos.py:62,223–238,292–315,1283–1290,1497–1498,3230–3234`
- Em `apply_`, `lavrar_veredito` recebe a ata e `carimbar` persiste os campos pela porta. A grade de fechamento recorta a competência e conserva `missing`, `acesa_lavrada`, `pendente` expresso e realizado. Para uma janela cujo único previsto seja D, sem régua e sem fase, a main produz `0/0 sem_escala`. A c4 devolve `1/1 adesao_zero`. A acusação **nunca bateu** é pior para o DP porque contradiz o realizado da mesma ata. `app/ponto/services/cartorio.py:1352–1371,1596–1608,2178–2214` · `app/ponto/portas/celula.py:1281–1287,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:173–205,514–526,543–567` · `x_diff.txt:45` · `app/folha/causas.py:55–73,125–127` · `app/templates/ponto/_fech_linha.html:31`

## 13/12 23:18 · sessao b5b79af0bd56 · - · - · origem=Ronald (tmux)

A classificação grava somente `causa_espelho`. Minutos e coluna mensal têm derivação própria. Retenção lê o veredito da célula e o TXT seleciona `entra` e monta rubricas pelos valores do fechamento. O Retrato pode mudar de tipo e recorte após nova lavra, pois usa a palavra gravada nas linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–855,1093–1098,1448–1454` · `app/folha/retrato_folha.py:416–427,1171–1175,1254`

A sonda registra zero cruzamentos com TXT vigente. Um recálculo futuro fora da guarda pode gravar o JSON inclusive em mensal aprovado e mudar o hash. O comparador numérico da Pauta deixa a causa de fora. A guarda de 09/2026 veta a escrita genérica para a empresa com TXT vigente e reconfirma sob trava. Escrita efetiva e produção [nao verificado]. `x_medida.txt:17–39` · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415` · `app/ponto/portas/regen_exportada.py:56–90`

Para o primeiro bloqueio, há um cenário de alcance pela composição das portas. O DNA congelado de um noturno pode trazer S `07:50` enquanto a régua-uniao dos templates vivos traz outra saída. No dia seguinte a grade pode consumir as duas batidas nas colunas do dia seguinte, pois enumera em ordem reversa, enquanto o pareador atribui seu turno completo à véspera quando a entrada está antes do fim noturno e a saída cabe no envelope. Os minutos são então da véspera. Sem hora real nem órfã em D, o cartório mantém a E da régua apagada e escreve a S presente só no DNA como desconhecida. O teto carimba pendência apenas quando a lâmpada era apagada. Passagem integral em banco e ocorrência real [nao verificado]. `app/escala/models.py:1238–1273` · `app/escala/utils.py:1469–1497,1536–1546,1849–1895,2199–2216` · `app/ponto/turnos.py:295–318,702–753,1283–1290,1493–1499` · `app/ponto/services/cartorio.py:657–712,770–780,970–983`

## 13/12 23:18 · sessao 3f59d36cbc6d · - · - · origem=Ronald (tmux)

**Bloqueio 2 fica em fila.** A regra do traço sem tooltip para `sem_furo` já existia na base do diff e é compartilhada pela lista inicial e pelo lote. O JSON da c4 conserva a pendência verdadeira. O dossiê delimita a obra ao diagnóstico mensal e descreve como o template exibe palavra e evidência. O BACKLOG registra a divergência de `folha/causas.py`, sem exigir tooltip para `sem_furo`. A comparação usa a main reconstruída do diff. Main implantada [nao verificado]. `x_dossie.md:9,25` · `app/docs/BACKLOG.md:929` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8`

Para a mesma parcial como único dia previsto, com E casada, realizado positivo, S pendente e sem órfã, régua ou fase, a main dá **0/0, sem escala** com tooltip genérico. A c4 dá **1/0, sem_furo** com pendência no JSON e traço na tela. Para o DP, **sem escala** é pior porque indica ausência de previsão quando a ata a fornece. Acrescentando um dia normal completo, ambos mostram traço, com **1/0** na main e **2/0** na c4. `x_diff.txt:45` · `x_dossie.md:14,16` · `app/folha/causas.py:43–76,92–112,114–123,137–151` · `app/templates/ponto/_fech_linha.html:29–32`

Uma volta por outro bloqueio deve matar os dois mutantes sobreviventes com asserções na saída completa. Para `sem_furo`, exigir evidência com **0 dispensadas / 1 pendente**. Para fase lavrada com **1/0**, exigir que a classe reconhecida da régua ganhe e preserve os fatos da parcial. Isso mantém o aceite no JSON e cabe nos dois arquivos da fatia. `x_laudo_c4.md:17` · `app/folha/causas.py:92–112,120–132,151` · `CLAUDE.md:162–179`

## 13/12 23:16 · sessao c88909f461b9 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e reproduzir o RED e o mutante | onde: app/colaboradores/tests/test_legenda_calendario.py:32

- **L1.** A tela e o Copiloto dizem que a marcação retratada continua registrada, aparece riscada e fica fora do cálculo (Portaria 671). Só a retratação por decisão humana tem ícone e tooltip com autoria, data e motivo. A chave `decisoes_humanas` e os demais verbetes foram preservados. A ponte devolve o payload de `legenda()` inteiro, e a ferramenta do Copiloto o inclui em `legenda_do_calendario`. `app/colaboradores/legenda_calendario.py:31` `app/colaboradores/legenda_calendario.py:48` `app/templates/colaboradores/partials/_calendario_legenda.html:27` `app/api/views_mensageria.py:1784` `mensageria/nucleo/ferramentas.py:765`
- **L2.** O teste lê `legenda()['decisoes_humanas']`, compara o significado de `hora riscada` com o tooltip da tela e exige a distinção da decisão humana. Na base, falhou por `AssertionError` na igualdade dos textos. Com a cura, passaram o teste novo, o teste de rótulos e a verificação isolada do selo de contagem. `app/colaboradores/tests/test_legenda_calendario.py:14` `app/colaboradores/tests/test_legenda_calendario.py:23` `app/colaboradores/tests/test_legenda_calendario.py:32` `app/core/tests/test_selo_espelho_sinais.py:111`
- **L3.** O dublê da sondagem ganhou `timestamp`, e a montagem da caracterização aceita a ausência de `retratadas_por_dia`. As asserções ficaram iguais à base. A sondagem e os quatro casos de geometria passaram sem banco. A montagem com o atributo ausente foi conferida em memória. `app/ponto/tests/test_resolver_f1a_grade.py:84` `app/ponto/tests/test_resolver_f1a_grade.py:87` `app/ponto/tests/test_caracterizacao_espelho_unit.py:36` `app/ponto/tests/test_caracterizacao_espelho_unit.py:48`
- **L4.** O mutante abaixo restaura somente o texto antigo do payload. Aplicado em memória, caiu na mesma comparação que falhou na base. `app/colaboradores/legenda_calendario.py:31` `app/colaboradores/tests/test_legenda_calendario.py:32`

```diff
--- a/app/colaboradores/legenda_calendario.py
+++ b/app/colaboradores/legenda_calendario.py
@@ -31,3 +31,3 @@
-    ('hora riscada', 'Marcação retratada', 'A marcação retratada continua registrada, aparece riscada e fica fora do '
-                                          'cálculo (Portaria 671). Decisão humana é o único caso com ícone e tooltip. '
-                                          'O tooltip informa autoria, data e motivo.'),
+    ('hora riscada', 'Marcação retratada', 'decisao humana: a marcacao nao foi trabalho. Ela continua REGISTRADA, '
+                                           'riscada, e fora do calculo (Portaria 671); o tooltip diz por quem, quando '
+                                           'e o motivo'),
```

A validação local usou `unittest` com dublês mínimos de Django onde necessário. A suíte Django, o endpoint HTTP, a rodada contra a main e o efeito em produção ficam [nao verificado]. [nao verificado]

## 13/12 23:15 · sessao 0c35eb66cc4a · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a inferência de “sem batida” e publicar a evidência de `sem_furo` | onde: app/folha/causas.py:60

**BLOQUEIA**

1. **A parcial pode virar “nunca bateu” com realizado positivo na própria ata.** Reproduzi em memória pelo produtor e pelo leitor reais. Com 240 minutos lavrados, E apagada na régua e S sem atribuição nominal, a ata conserva S como desconhecida. O classificador devolve **1 previsto / 1 furo**, `adesao_zero`, “nenhuma batida”. A conta residual ignora o realizado lavrado e a lista acusa **nunca bateu**. A ocorrência desse formato em produção está [nao verificado]. `app/ponto/services/cartorio.py:657–712,770–780` · `app/folha/causas.py:55–73,125–127` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:122`
2. **A lista esconde pendência real quando o mês sai `sem_furo`.** Reproduzi E casada, realizado positivo, S pendente e fase declarada. O JSON sai **1/0** e registra **0 dispensadas / 1 pendente**, mas a lista inicial e o lote mostram um traço sem tooltip. A cura da c2 chega ao JSON e ainda perde o fato no leitor do DP. `app/folha/causas.py:92–112,137–151` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/fechamento.html:268` · `app/templates/ponto/_fech_lote.html:8`

**FILA**

- Dois itens já registrados. Acrescento o atalho anterior à obra no cartório para quem nunca bateu. Com E dispensada das 08h às 09h, às 10h o vigia pode chegar ao ramo que grava S apagada antes das 17h30. Reproduzi a diferença na classificação da ata, **1/1** nesse ramo e **1/0** com o recorte do teto. A execução ponta a ponta está [nao verificado]. `x_laudo_c2.md:19` · `app/ponto/services/vigia_de_hora.py:163–183` · `app/ponto/services/cartorio.py:1420–1425,1466,1537–1546,1596–1608`

**Conferência**

- **Contagem e origem.** Após a isenção, entram `trabalho` e a parcial reconhecida por `ausencia_parcial_cobra_o_resto`. Cada dia com `missing` soma um furo. Dispensa e pendência lavradas somam zero por ponta. `sem_periodo` soma só previsto e vai a CADASTRO. Casada e órfã conservam o furo nominal e retiram a parcial da frase “sem batida”. O cartório tem ainda as condições de cobrança, fato novo e lista do admin. A grade escreve período, dispensa, fase e células. A ata lavra os fatos e o leitor projeta `hora_prevista`, `acesa_lavrada` e `pendente`. Ata antiga sem carimbo de parcial fica no legado, com `missing` anônimo quando agregado. Os imports reutilizam os predicados e a contagem de pendência lê o mesmo carimbo de `lastro`. Ciclo novo [nao verificado]. `app/chamados/juizes.py:494–504` · `app/escala/utils.py:1341–1381,1951–1956` · `app/ponto/services/cartorio.py:424–455,763–809,970–983,2076–2100` · `app/escala/services/leitor_celula.py:170–234,543–567` · `app/ponto/services/lastro.py:150–162`
- **Legado e variantes.** Comparei 50 mil janelas sem parcial com a main reconstruída do diff. Causa, contagens e evidência coincidiram. Sem parcial, previsão e régua ainda vêm primeiro, adesão exige todos os previstos furados e fase exige algum furo. Os retornos sem furo e os residuais conservam suas condições. A pendência com órfã em outra data e a órfã no dia furado com fase lavrada conservaram os fatos no JSON. Em janela mista, o dia **comum** furado ainda entra inteiro na frase, mesmo com batida casada, órfã ou pendência. Dia sem `missing` e parcial de CADASTRO ficam fora dessa conta. `x_diff.txt:45` · `app/folha/causas.py:32–76,113–163`
- **Leitores.** Lista e lote leem causa e evidência. O hash mensal lê o JSON inteiro, inclusive os dois contadores. O Retrato lê só a palavra e pode mudar tipo e recorte em tela, PDF e Raio‑X após nova lavra. **Fase não declarada** com zero furos aparece na linha mensal do DP e só vira **Escala** no Retrato em linha já retida por `furo_espelho`. Nenhum desses leitores exige furo positivo para a fase. Espelho, PDF e API usam campos selecionados da célula. As comparações integrais encontradas são de teste. Minutos, valores, status, retenção, ranking, coluna mensal e linhas do TXT seguem fontes próprias. `app/ponto/services/fechamento_lista.py:126` · `app/ponto/portas/regen_exportada.py:56–73` · `app/folha/retrato_folha.py:276,416–427,1173,1254` · `app/folha/views_retrato.py:260,394,520` · `app/escala/utils.py:1182–1208` · `app/api/views.py:1296` · `app/relatorios/pdf_espelho.py:174` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:1093–1105` · `app/escala/services/furos_diarios.py:178`
- **C4 e testes.** A batida posterior fecha a pausa sem volta. A ata relavrada já traz 12:02 na saída das 17h, sem dispensa, e a grade conserva esse resultado. No caso irmão, 12:02 ainda ocupa a pausa. O teto continua **17h30**. O histórico acrescentado alcança o ramo correto e as asserções ficaram mais fortes. No recorte em memória, passaram **31 testes**, o RED c2 reconstruído falhou por asserção e os **28 mutantes fornecidos** morderam. Sobreviveram duas mutações adicionais, retirar os fatos de `sem_furo` e fazer a régua perder só para fase com zero furos. O anexo registra **176 verdes**. Postgres nesta revisão, merge de `sem_ata`, identidade Git e efeito em produção [nao verificado]. `app/ponto/turnos.py:1153–1173,3286` · `app/ponto/signals.py:101–105,159–162` · `app/escala/utils.py:581–582,1372–1378` · `app/ponto/services/cartorio.py:925–983` · `app/folha/tests/test_causas.py:254–330,412–460,562–599` · `app/folha/causas.py:121–151` · `x_red.txt:1–2`

_3222 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
