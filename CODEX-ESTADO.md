# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 22:11** · publicado em **13/12/2026 22:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 22:11 · sessao 5299d516b987 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o RED pela porta real e conferir o transporte da pausa declarada no 12x36 elegível | onde: app/ponto/adaptador_motor.py:80–85

## 1. O primeiro par chega à publicação?

**Se o juiz elegível devolver os fechados mostrados nos anexos, os três primeiros pares passam pela montagem e chegam à lista de períodos da apuração.** O adaptador conserva as pontas e o veredito de cada turno com entrada que não esteja recusada. O motor lê esse veredito, resolve o dia financeiro e publica cada período em `periodos` ou `periodos_ft`. A composição das fatias concatena as duas listas. Nos anexos, os três primeiros pares estão em dias interiores das respectivas janelas e nenhum dos três juízos apresentados tem ata recusada. A execução ponta a ponta na candidata é **[nao verificado]**. `app/ponto/motor_calculo_v2.py:630–638,2781–2793,2850–2921,2946–2991` · `app/ponto/adaptador_motor.py:55–85` · `app/ponto/services/fechamento.py:121,450–470` · `x_caso_442.txt:14–23` · `x_caso_820.txt:19–34` · `x_caso_992.txt:13–22`

| Transposto | O que o anexo permite afirmar |
|---|---|
| **col442 · comp. 11** | O juiz mostra `77139/77279`, com **130,318 min brutos**, e a publicação observada só mostra o segundo par. Na candidata, se a janela de entrada aplicar o marco `17:30` sem autorização ou extra declarada que altere o recorte, o primeiro par termina antes desse marco. Pode sair publicado com as duas pontas e **zero trabalhado**. O crédito efetivo na candidata é [nao verificado]. `x_caso_442.txt:17–23` · `app/ponto/motor_calculo_v2.py:1836–1875,1992–2015,3294–3303,2117–2141` |
| **col820 · comp. 11** | O juiz do vínculo 949 mostra `90818/90946`, com **151,441 min brutos**. Os dois fechados contados no dia financeiro observado são o segundo par e `91597/91718`, julgado no dia seguinte. A presença desse terceiro par explica por que contar simplesmente **dois fechados** deixaria o defeito passar. Os juízos de comparação dos vínculos e a publicação candidata são observações distintas. `x_caso_820.txt:24–34` · `app/ponto/services/fechamento.py:354–403,432–445` |
| **col992 · comp. 12** | O juiz mostra `128616/129119`, com **485,156 min brutos**. A publicação observada tem só o segundo par, com sua pausa. Se ambos chegarem fechados ao adaptador elegível, passam como dois períodos. Crédito e rubricas da candidata [nao verificado]. `x_caso_992.txt:13–22` · `app/ponto/adaptador_motor.py:72–85` · `app/ponto/motor_calculo_v2.py:2946–2991` |

**Onde ainda pode cair.** Antes da montagem, o juiz elegível já recebe os papéis da ata. Por isso, o juízo do anexo, com `papel_ata: null`, é insuficiente para afirmar que o novo juiz devolverá as mesmas pontas. Na montagem, uma data em `atas_recusadas` ainda suprime as entradas daquele turno. Depois da montagem, a herança de até seis horas ou a virada confirmada pode mudar o dia financeiro, e a guarda de início/fim pode excluir o par antes de `calcular_periodo`. Na leitura financeira, o par também pode ficar sem segmento útil por recorte, bloqueio de dia sem previsto, falta de dia no mapa ou efetivos colapsados. A lavra recebe os períodos e agrega suas rubricas por dia. `app/ponto/motor_calculo_v2.py:1050–1065,2853–2921,1729–1787,3294–3303` · `app/ponto/adaptador_motor.py:55–85` · `app/ponto/calculador/alimentacao.py:87–106,127–154` · `app/ponto/services/fechamento.py:1452–1465` · `app/ponto/services/dia_pago.py:195–206`

A porta da cópia exige classe **exata** `Motor12x36ComEscala`, ciclo `12x36` e versão HE a partir de 6. A fábrica obtém a versão pela competência empresarial, com horizonte `2026-11`. O ramo legado permanece na montagem das comps. 08–10 e dos demais motores. A paridade executada com a main fica [nao verificado]. `app/ponto/services/fechamento.py:967–984` · `app/core/regua_cct.py:428–444` · `app/ponto/services/cartorio.py:162–165,286–306` · `app/ponto/motor_calculo_v2.py:630–638,900–906`

## 2. O que deixou de vir de `_periodos_pelo_marco`

**O juiz já recebe o papel por minuto.** `apurar_por_fatia` monta `papel_por_minuto_da_ata` com as células e o lote antes do corte de batidas da fatia e entra em `atas_no_ato`. `_turnos_do_juiz` reutiliza o mapa do ato ou o obtém das células alimentadas, depois o encaminha para `parear_turnos`. O minuto local identifica o papel. A aritmética conserva o instante da `Batida`. `app/ponto/services/fechamento.py:412–436` · `app/ponto/motor_calculo_v2.py:1050–1065` · `app/ponto/turnos.py:917–938,1584–1610`

| Entrega do legado | Quem responde agora e qual é o delta |
|---|---|
| **Tipo invertido, 23/09** | Com as quatro luzes admitidas, o mapa fornece `E`, duas internas `Xi` e `S`. O juiz pode fechar `07:01–14:59`, com pausa de 59 min e **419 min líquidos** nessa geometria. A figura elegível executada é [nao verificado]. Há diferença de cobertura: o mapa pode se abster por minuto ambíguo, L-084 ou sobra interna. O legado usava o primeiro registro por minuto e sua própria guarda `_dentro <= _acesas`. Uma ata que o legado aceitava pode perder os papéis nessa passagem. `app/ponto/motor_calculo_v2.py:644–650,700–716,767–795` · `app/ponto/turnos.py:1735–1781,1812–1848,1884–1911,1434–1439` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104–118` |
| **Intervalo da ata** | As duas pernas declaradas chegam como `Xi` e escapam do **teto máximo** de pausa. O adaptador, porém, pega `intervalos_do_turno`, que aplica **piso de 15 min** inclusive à pausa declarada. O legado transportava a janela da ata com instantes reais, sem esse filtro. Vetor que expõe o delta pelo código: `19:00 E, 01:00 S, 01:10 E, 07:00 S`, quatro luzes exatas, sem outras marcas. O legado entrega a pausa de **10 min**, e o trio elegível a omite. Em par integral dentro da janela, isso pode acrescentar **10 min ao trabalhado** e mudar a intra. Execução e incidência ficam [nao verificado]. `app/ponto/juiz_batida.py:374–399` · `app/ponto/motor_calculo_v2.py:776–828,3314–3361` · `app/ponto/turnos.py:526,569–573,825–843,1887–1911` · `app/ponto/adaptador_motor.py:80–85` |
| **Dia desalinhado ou em aberto** | O legado já conservava o trio nesses casos. O leitor de papéis também se abstém. O juiz de turno responde pela geometria nas marcas sem papel, produzindo aberto ou órfã quando cabível. A abstinência foi preservada. A igualdade integral da geometria fica [nao verificado], pois a montagem elegível passou a usar o próprio juízo, com o teto diário sinalizado. `app/ponto/motor_calculo_v2.py:718–745,1050–1065` · `app/ponto/juiz_batida.py:290–299,321–329,351–360` · `app/ponto/turnos.py:1735–1738,1763–1768,1434–1439` · `app/ponto/adaptador_motor.py:62–79` |
| **`_dias_pelo_marco` e `_dias_tipo_divergente`** | Ambos nascem em zero e só são incrementados depois que `_periodos_pelo_marco` aceita a substituição. No elegível, zero descreve a ausência daquela substituição. O diagnóstico `plano_b_no_dinheiro` apresenta o primeiro contador como dias que **a ata explica**, e passa a subcontar a cobertura. É regressão de observabilidade. Efeito financeiro desses contadores [nao verificado]. `app/ponto/motor_calculo_v2.py:630–638,783–785,1020–1021` · `app/ponto/management/commands/plano_b_no_dinheiro.py:65,119–128,157–161` |
| **Célula sem ata ou sem célula alimentada** | O legado deixava o trio seguir. Hoje a geometria continua respondendo, com DNA para os marcos onde disponível. Uma ata vazia fica sem lâmpadas legíveis. Não há perda específica de uma resposta da ata nesse caso. Paridade numérica da geometria elegível [nao verificado]. `app/ponto/motor_calculo_v2.py:678–683,718–742,1042–1065` · `app/ponto/juiz_batida.py:290–299` · `app/ponto/turnos.py:1709–1716,1434–1439` |

## 3. O que a sonda da main contou

Os **39 dias-pessoa** são dias com pelo menos um par julgado cujas duas pontas exatas não aparecem juntas na publicação. Os **4 pares** são ausências que o instrumento também observou entrar no trio de `_periodos_pelo_marco` e sair da seleção. Subtrair os contadores não dá uma terceira contagem. A distribuição do restante na frota é [nao verificado]. `x_sonda_frota.txt:7` · `x_laudo_par_que_some.md` (§ 6) · `app/ponto/motor_calculo_v2.py:767–829`

- **Só pontas:** um par pode sair dividido, fundido ou com uma borda diferente. Se a união dos pares publicados cobre todo o trecho julgado, faltou a chave exata e faltaram **zero minutos de cobertura**. O legado compara duas receitas de pareamento, com alimentação e limites próprios, e ainda pode substituir as pontas pela ata. Uma mudança apenas de dia financeiro já era tolerada pela busca global das pontas. `app/ponto/motor_calculo_v2.py:553–607,637–638,791–829,1035–1065` · `x_laudo_par_que_some.md` (§ 6)
- **Lacuna real na publicação de pares:** sobra duração julgada fora da união publicada. Pode nascer no segundo pareamento, na substituição da ata ou no corte por dia de jornada. O crédito parcial em um aberto pode levar dinheiro sem publicar um novo par de pontas fechadas. O85 pode somar trabalhadas fora da lista de períodos da fatia. A lacuna geométrica sozinha não identifica perda líquida de folha nem sua causa. `app/ponto/motor_calculo_v2.py:2853–2921,2992–3073` · `app/ponto/services/fechamento.py:1019–1024,1074–1090`
- **Crédito efetivo:** a janela ou uma pausa pode retirar minutos com as pontas brutas intactas. Tanto a igualdade de pontas quanto a união de envelopes podem deixar esse delta passar. O leitor de segmentos efetivos usa os carimbos e, quando presente, a partição de base e cauda. `app/ponto/motor_calculo_v2.py:3294–3361` · `app/ponto/calculador/alimentacao.py:87–106,127–157`

A sonda abaixo mede a união dos fechados do juiz do **12x36 exato e ciclo 12x36**, descontadas as pausas que esse juiz reconheceu. Subtrai a união dos envelopes brutos publicados por qualquer fatia da mesma pessoa, incluindo folga e outro dia financeiro. A coluna suplementar do O85 mede cobertura pelo envelope interno que entrou na sua seleção, com o mesmo corte pela data local da entrada. A unidade é minuto fracionário calculado pelos instantes. `app/ponto/turnos.py:529–573` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/services/fechamento.py:330–335,432–471,1074–1090`

Invocação em ensaio, a partir da árvore da **main**, `bin/sonda_leitura.sh --sombra sonda.py`. `--sombra` escolhe o banco. A árvore vem do `app/` da raiz ou de `SONDA_ARVORE`. O Python abre uma transação somente leitura. O wrapper usa arquivo temporário e grava trilha operacional, por isso a entrega aqui é em texto. Execução [nao verificado]. `bin/sonda_leitura.sh:63–86,93–104,216–251`

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.motor_calculo_v2 import Motor12x36ComEscala, localizar
from ponto.services.fechamento import (
    apurar_por_fatia, recalcular_fechamento_mes, universo_da_competencia,
)
from ponto.turnos import intervalos_do_turno

ANO = 2026
CAMPOS = (
    "pessoas_com_julgamento",
    "pessoas_com_minutos_sem_par",
    "dias_pessoa_com_minutos_sem_par",
    "dias_pessoa_so_pontas",
    "minutos_julgados_sem_par_publicado",
    "minutos_sem_envelope_inclusive_o85",
)


def uniao(trechos):
    unidos = []
    for inicio, fim in sorted((e, s) for e, s in trechos if e < s):
        if unidos and inicio <= unidos[-1][1]:
            unidos[-1] = (unidos[-1][0], max(fim, unidos[-1][1]))
        else:
            unidos.append((inicio, fim))
    return unidos


def menos(trechos, cobertura):
    for inicio, fim in uniao(trechos):
        for esquerda, direita in cobertura:
            if direita <= inicio:
                continue
            if esquerda >= fim:
                break
            if inicio < esquerda:
                yield inicio, esquerda
            inicio = max(inicio, direita)
            if inicio >= fim:
                break
        if inicio < fim:
            yield inicio, fim


def minutos(trechos):
    return sum((s - e).total_seconds() for e, s in uniao(trechos)) / 60


def publicados(resultado): [nao verificado]
    for periodo in periodos_do_resultado(resultado):
        if periodo.turno_aberto or periodo.entrada is None or periodo.saida is None:
            continue
        entrada, saida = localizar(periodo.entrada), localizar(periodo.saida)
        if entrada < saida:
            yield entrada, saida


def medir(empresa, mes, pessoa, agora):
    julgados = defaultdict(list)
    pontas_julgadas = defaultdict(set)
    fatias, orfaos = set(), set()
    composto = False
    codigo_fechamento = recalcular_fechamento_mes.__code__
    codigo_fatia = apurar_por_fatia.__code__

    def observar(frame, evento, retorno):
        nonlocal composto
        pai = frame.f_back
        if evento != "return" or retorno is None or pai is None:
            return
        if frame.f_code is codigo_fatia and pai.f_code is codigo_fechamento:
            fatias.update(publicados(retorno.resultado)) [nao verificado]
            composto = True
            return
        if frame.f_code.co_name != "calcular_mes":
            return
        motor = frame.f_locals.get("self")
        if (pai.f_code is codigo_fechamento and motor is not None
                and pai.f_locals.get("_motor_orfa") is motor):
            alvo = pai.f_locals["_alvo"]
            orfaos.update((e, s) for e, s in publicados(retorno) if e.date() in alvo) [nao verificado]
            return
        if pai.f_code is not codigo_fatia or type(motor) is not Motor12x36ComEscala:
            return
        if getattr(frame.f_locals["tipo_escala"], "tipo_ciclo", None) != "12x36":
            return
        dias = pai.f_locals["_dias_da_fatia"]
        for turno in motor._turnos_juiz_calc:
            dia = turno.data_turno
            if dia not in dias or turno.aberto or turno.entrada is None or turno.saida is None:
                continue
            entrada = localizar(turno.entrada.timestamp)
            saida = localizar(turno.saida.timestamp)
            if entrada >= saida:
                continue
            pontas_julgadas[dia].add((entrada, saida))
            pausas = uniao(
                (localizar(e), localizar(s)) for e, s in intervalos_do_turno(turno)
            )
            julgados[dia].extend(menos([(entrada, saida)], pausas))

    perfil_anterior = sys.getprofile()
    try:
        sys.setprofile(observar)
        leitura = recalcular_fechamento_mes(
            mes, ANO, empresa_id=empresa, colaborador_ids=[pessoa],
            somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True,
            propagar_falha=True, agora=agora,
        )
    finally:
        sys.setprofile(perfil_anterior)
    if pessoa not in leitura or not composto:
        raise LookupError("apuracao_sem_resposta")

    cobertura = uniao(fatias)
    por_dia = {dia: list(menos(ts, cobertura)) for dia, ts in julgados.items()}
    lacunas = [trecho for sobras in por_dia.values() for trecho in sobras]
    dias_com_lacuna = sum(bool(sobras) for sobras in por_dia.values())
    return {
        "pessoas_com_julgamento": int(bool(pontas_julgadas)),
        "pessoas_com_minutos_sem_par": int(bool(dias_com_lacuna)),
        "dias_pessoa_com_minutos_sem_par": dias_com_lacuna,
        "dias_pessoa_so_pontas": sum(
            not por_dia[dia] and bool(pontas - fatias)
            for dia, pontas in pontas_julgadas.items()
        ),
        "minutos_julgados_sem_par_publicado": minutos(lacunas),
        "minutos_sem_envelope_inclusive_o85": minutos(menos(lacunas, uniao(orfaos))),
    }


nivel = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("fora_da_sombra")
        agora = timezone.now()
        for empresa in Empresa.objects.order_by("pk").values_list("pk", flat=True):
            for mes in (10, 11, 12):
                pessoas = list(
                    universo_da_competencia(mes, ANO, empresa)
                    .order_by("pk").values_list("pk", flat=True)
                )
                totais = Counter(dict.fromkeys(CAMPOS, 0))
                erros = Counter()
                for pessoa in pessoas:
                    try:
                        with transaction.atomic(), redirect_stdout(StringIO()), redirect_stderr(StringIO()):
                            medidas = medir(empresa, mes, pessoa, agora)
                    except Exception as erro:
                        erros[type(erro).__name__] += 1
                    else:
                        totais.update(medidas)
                print(json.dumps({
                    "empresa": empresa,
                    "competencia": f"{ANO}-{mes:02d}",
                    "motor": "Motor12x36ComEscala",
                    "pessoas_no_universo": len(pessoas),
                    "erros": sum(erros.values()),
                    "classes_erro": erros,
                    **{chave: round(valor, 3) for chave, valor in totais.items()},
                }, sort_keys=True))
        transaction.set_rollback(True)
finally:
    logging.disable(nivel)
print("SONDA_COMPLETA")
```

## 4. RED pela porta real

**Gabarito antes do código.** No dia de teste, a ata reconhece `14:00–18:00`. O juiz fecha também `08:00–10:00`. O vão de quatro horas ultrapassa o separador de três horas, os pares são disjuntos e o previsto é **240 min**. Com janela HE desligada, na comp. 11 elegível a apuração deve publicar **2 pares**, **360 min trabalhados**, **120 min HE50** e **0 min HE100**. Os primeiros 120 min consomem parte do previsto e as 2 h de HE50 saem no segundo par. Na comp. 10 e no Comercial da comp. 11, a expectativa legada é **1 par**, **240 min trabalhados**, **0/0 de HE**. `app/docs/PROMPTS.md:2852,3840–3841` · `app/ponto/motor_calculo_v2.py:885,767–795,2143–2160,3075–3082,3758–3760`

**Falha esperada na main e no mutante:** `AssertionError` na igualdade de `publicado` da comp. 11, com o primeiro par ausente. O teste usa os modelos e leitores existentes e observa o retorno da apuração chamada pelo fechamento, sem substituir o juiz ou a fábrica. A sintaxe foi conferida em memória. O resultado da execução Django nas duas árvores é [nao verificado]. `app/ponto/services/fechamento.py:659–687,967–1000` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:220–247` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/motor_calculo_v2.py:767–795`

```diff
diff --git a/app/ponto/tests/test_ata_com_par_disjunto.py b/app/ponto/tests/test_ata_com_par_disjunto.py
new file mode 100644
--- /dev/null
+++ b/app/ponto/tests/test_ata_com_par_disjunto.py
@@ -0,0 +1,104 @@
+from datetime import date, datetime, time
+from unittest.mock import patch
+
+from django.test import TestCase
+from django.utils import timezone
+
+from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import CelulaDia, EscalaColaborador, TipoEscala
+from ponto.calculador.nucleo import periodos_do_resultado
+from ponto.juiz_batida import periodos_do_dia
+from ponto.management.commands.gerar_celulas import montar_dna
+from ponto.models import Batida
+from ponto.motor_calculo_v2 import Motor12x36ComEscala, MotorComercial
+from ponto.services import fechamento
+
+
+class AtaComParDisjuntoTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        cls.empresa = Empresa.objects.create(
+            razao_social='PAR disjunto', cnpj='11222333000900',
+            ativa=True, dia_inicio_competencia=21, regime_trabalhista='clt',
+            janela_he_ativa=False, janela_he_saida_ativa=Fal

[truncado em 20000 de 27050 caracteres]

## 13/12 22:09 · sessao 8b2176b78f20 · - · - · origem=Ronald (tmux)

Entreguei o RED de 104 linhas e o mutante isolado ao agente principal. O teste observa `apurar_por_fatia` dentro de `recalcular_fechamento_mes`, confere a ata real e os IDs julgados e exige a publicação dos dois pares. A sintaxe do RED foi validada por AST. Execução Django e paridade com a main ficam [nao verificado]. `app/ponto/services/fechamento.py:659–687,967–1000` · `app/ponto/calculador/nucleo.py:367–405`

O gabarito elegível é **2 pares, 360 min trabalhados, HE50/HE100 de 120/0**. Nos controles, espera-se apenas o segundo par, **240 min trabalhados e HE50/HE100 de 0/0**. A main e o mutante devem falhar na asserção da lista publicada da competência 11. O seletor legado aceita as duas luzes do segundo par, remove todos os pares do dia e repõe o da ata. `app/ponto/motor_calculo_v2.py:767–795,2143–2160,3758–3760`

## 13/12 22:09 · sessao 5c379b4513ad · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte com Postgres e conferir os RED com o Opus | onde: app/folha/tests/test_causas.py:412

**J1.** Corrigi a evidência esperada e acrescentei a conferência da ata antes e depois da batida na folga. No caso irmão, a batida das 12:02 ainda ocupa a saída para a pausa, e a parcial dispensa o marco das 17h. No caso com folga, a batida posterior encerra o turno do dia 14 às 12:02 e aciona sua relavra. A batida passa a ocupar a saída das 17h, e os marcos das 12h e 13h ficam apagados. A ata relavrada já vem sem dispensa, e a grade reproduz esse estado. O diagnóstico segue `indeterminado`, com **2 previstos e 1 furo**. `app/folha/tests/test_causas.py:561–599` · `app/ponto/turnos.py:1153–1173,3286` · `app/ponto/signals.py:101–105,159–162` · `app/escala/utils.py:581–582,1372–1378` · `app/escala/services/leitor_celula.py:193–205,543`

**J2.** O teto real de 14/10/2026 é **08:30 para E** e **17:30 para S**, no horário local. O código soma 30 minutos a cada marco e compara com `<= agora`. A fixture anterior caía em `nunca_bateu`, que gravava a ata e retornava antes do recorte do vigia. Acrescentei um turno fechado em 09/10 para alcançar esse recorte. Às **17:29:59.999999**, E está apagada e S está pendente, com a mesma contagem de `lastro.marcos_pendentes`. Às **17:30:00**, as duas estão apagadas e o diagnóstico continua contando **1 previsto e 1 furo**. `app/folha/tests/test_causas.py:412–460` · `app/escala/servico_jornada.py:69–89` · `app/ponto/services/cartorio.py:925–956,970–983,1420–1425,1466,1546,1596–1608` · `app/ponto/services/lastro.py:150–162`

**J3.** Conferi os 11 casos da classe com insumos em memória. No caso da órfã no próprio dia, a ata e a grade registram E apagada, S dispensada e a órfã das 04h. A parcial isolada dá `indeterminado`, com **1/1**. Na janela mista, só o dia comum sustenta “sem batida”, com **2/2**. Reforcei a asserção da dispensa publicada e congelei o relógio também durante a criação dos dados da classe. A correção ficou em `test_causas.py`. `app/folha/tests/test_causas.py:334–355,462–489,490–634` · `app/folha/causas.py:53–74,96–112,153–163`

**RED e mutantes.** Em memória, reproduzi as duas falhas do anexo com a fixture e a expectativa anteriores. Passaram 31 testes do recorte sem banco e as 11 rotinas da classe com persistência e chamada externa do cartório simuladas. Os oito mutantes `c3a` a `c3h` falharam por asserção nesse recorte. Nenhum patch de `x_entrega_c3.md` perdeu o contexto de aplicação nesta volta. Postgres e certificação pelo Code e pelo Opus estão **[nao verificado]**. `x_falhas.txt:1–7` · `app/folha/tests/test_causas.py:28–330,334–634` · `app/escala/tests/test_t41_leitor_celula.py:279` · `app/folha/causas.py:53–163`

- Suprimir o fechamento da pausa sem volta conserva a dispensa e derruba a asserção que exige 12:02 na saída das 17h. Usar todos os furos como “sem batida” faz o mesmo caso sair `dias_trocados` em vez de `indeterminado`. `app/ponto/turnos.py:1153–1173` · `app/folha/causas.py:74,153–161` · `app/folha/tests/test_causas.py:585–599`
- Suprimir `_ata_ate_o_teto` deixa S apagada antes da hora. Trocar `<=` por `<` deixa S pendente no instante inclusivo. Cada mutante derrubou a asserção correspondente. `app/ponto/services/cartorio.py:955,970–983` · `app/folha/tests/test_causas.py:431,450–456`
- Publicar a contagem só quando há pendências suprime a evidência de **1 dispensada e 0 pendentes** no caso da órfã e derruba a asserção acrescentada. `app/folha/causas.py:105–106` · `app/folha/tests/test_causas.py:483`

## 13/12 22:09 · sessao cf40cac1709a · - · - · origem=Ronald (tmux)

A sonda anterior mediu a ausência das duas pontas exatas. Os 39 dias-pessoa e os 4 pares retirados pela ata têm denominadores distintos. Os outros desencontros podem nascer no segundo pareamento, no corte da jornada após montagem ou na publicação agregada de trechos de turno aberto. O recorte financeiro pode reduzir trabalhad​o com as pontas brutas intactas. A contribuição de cada mecanismo para o total da frota fica [nao verificado]. `x_sonda_frota.txt:7` · `app/ponto/motor_calculo_v2.py:553–607,1035–1065,2856–2921,2992–3071,3269–3322`

Enviei ao agente principal a sonda em texto. Ela observa o fechamento em leitura, subtrai da união de trechos julgados a união de pares fechados publicados, descontando apenas as pausas reconhecidas pelo juiz do lado julgado. O numerador usa a classe exata e o ciclo 12x36. A cobertura inclui todos os pares normais e de folga publicados para a pessoa, mesmo com outro dia financeiro ou motor. O85 tem medida própria porque contribui ao fechamento fora da lista publicada de períodos. `app/ponto/services/fechamento.py:415–471,997–1025,1076–1091` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/turnos.py:529–578`

A sonda imprime agregados por empresa e competência, contabiliza uma exceção por pessoa por classe e termina com `SONDA_COMPLETA`. A execução fica [nao verificado]. O wrapper usa o `app/` da raiz ou `SONDA_ARVORE`, monta a árvore para leitura e escreve arquivos operacionais e trilha. `bin/sonda_leitura.sh:111–174,216–245`

## 13/12 22:08 · sessao 20d917d6ae68 · - · - · origem=Ronald (tmux)

- O juiz elegível já recebe os papéis da ata. O fechamento prepara o mapa com o lote e entra no contexto da ata. `_turnos_do_juiz` reutiliza esse mapa ou o calcula com as células alimentadas. `parear_turnos` usa o papel por minuto e conserva o instante da batida. O caso de 23/09 continua representável como `07:01–14:59`, com pausa de 59 min e 419 min líquidos. A execução dessa figura pela porta elegível fica [nao verificado]. `app/ponto/services/fechamento.py:416–436` · `app/ponto/motor_calculo_v2.py:1050–1065` · `app/ponto/turnos.py:917–938,1342–1364,1434–1439,1584–1610` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104–118`
- O mapa por minuto tem guardas próprias. Ele se abstém quando uma luz corresponde a mais de uma batida, quando as duas pontas ultrapassam a distância da L-084 ou quando sobras internas tornam a leitura ambígua. O legado recuperava a primeira batida por minuto e usava a guarda `_dentro <= _acesas`. Há diferença de cobertura possível mesmo com ata alinhada. Incidência e impacto [nao verificado]. `app/ponto/turnos.py:1682–1695,1735–1781,1812–1848` · `app/ponto/motor_calculo_v2.py:703–716,739–752,776–795`
- A pausa declarada viaja como `Xi` sem teto máximo e é pareada primeiro. O adaptador elegível aplica o piso de 15 min de `intervalos_do_turno`. O leitor legado copiava a pausa da ata com os instantes das batidas sem esse piso. Uma pausa lavrada de 10 min num 12x36 de 19h a 07h, com todas as quatro luzes e sem outras marcas, expõe o delta de transporte. O cálculo desconta os intervalos recebidos em par integral de mais de 360 min. A execução e a incidência ficam [nao verificado]. `app/ponto/turnos.py:522–529,569–573,825–843,1899–1911` · `app/ponto/adaptador_motor.py:80–85` · `app/ponto/juiz_batida.py:375–399` · `app/ponto/motor_calculo_v2.py:796–832,3314–3351`
- Ata desalinhada, aberta ou vazia já deixava a geometria responder. O mapa segue se abstendo quando não há papel admissível. O DNA pode continuar alimentando os marcos de geometria mesmo sem ata. A igualdade das geometrias integralmente fica [nao verificado], pois o ramo elegível usa a receita do juiz com sinalização do teto do dia. `app/ponto/motor_calculo_v2.py:678–683,718–745,1042–1065` · `app/ponto/juiz_batida.py:240–246,290–299,321–329,351–360` · `app/ponto/turnos.py:1735–1738,1763–1768,1434–1439`
- `_dias_pelo_marco` e `_dias_tipo_divergente` inicializam em zero e o bypass suprime os incrementos. O comando de diagnóstico imprime `_dias_pelo_marco` como dias que a ata explica, então perde visibilidade de cobertura no elegível. Efeito financeiro desses contadores [nao verificado]. `app/ponto/motor_calculo_v2.py:630–638,783–785,1020–1021` · `app/ponto/management/commands/plano_b_no_dinheiro.py:104–124,157–161`
- A preservação do par, papel e pausa já julgados cabe no v6 §§ 0, 1a e 2, P9 e item 17. Curas no transporte e no diagnóstico cabem nesse recorte. O piso monetário de pausa curta tem regra escrita própria, inclusive a confirmação do caso `01:00–01:02`. Uma preferência nova para vereditos realmente incompatíveis exige corte próprio. Para o primeiro fechado disjunto, conservar o veredito do juiz com os papéis da ata atende o transporte contratado sem impor que um par do dia apague o outro. Li L-031/L-032, L-084, L-085, L-087, L-095, L-097, L-132, L-115, R1-A-i, R2b, regra de 23/11, QUATRO item 3, DOIS-BANG-V3 e a versão de HE desde 2026-11. `x_contrato_v6.md:9–12,48–52,78,130,259` · `app/docs/LEIS.md:79–82,115,117–121,155,158,184` · `app/docs/PROMPTS.md:193,1491,2852,3659,3668,3675,3718,3840–3841`

## 13/12 21:58 · sessao 7a62b575dea0 · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code verificar as corridas e os três mutantes no PostgreSQL | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:522

- **D1.** O import de `PerguntaDisputa` foi movido para `_travar_justificativas`. Executei a asserção do A16 sem banco. Ela passou com o import local e falhou ao recolocar o import no topo em memória. `app/ponto/admin.py:28` · `app/core/tests/test_contract_direcao_a16.py:123`
- **D2.** O segundo colaborador do admin recebeu CPF próprio. A mesma fixture é usada nos testes de troca de dono e exclusão em massa. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:591` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:603` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:617`
- **D3.** Mantive a fixture com a lavra real para cobrir a auto-rejeição vista no anexo. As corridas exigem duas gravações da mesma justificativa pelo vencedor, em ordem. A primeira é do admin ou do POST. A segunda é do cartório e grava `status` e `descricao`. A espera é observada só na primeira gravação. Os demais usos continuam exigindo exatamente uma. `x_falhas.txt:7585` · `app/ponto/services/cartorio.py:1858` · `app/ponto/services/justificativa.py:317` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:247` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:522`
- **D4.** Pela leitura do código, a ordem muda o resultado. Com o admin primeiro, a original fica `rejeitada` e o POST devolve o ID de uma nova `pendente`. Com o POST primeiro, ele devolve o ID da original e a edição do admin a deixa `pendente`. Os testes conferem esses estados, o carimbo da célula e a ausência de erros engolidos. Os estados finais no PostgreSQL estão **[nao verificado]**. `app/api/views.py:1952` · `app/ponto/admin.py:47` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:540`

**D5. Mutantes e asserções esperadas**

| Mutante | Teste e asserção que devem derrubá-lo | [nao verificado]
|---|---|
| `01-sem-trava-admin.patch` remove a chamada à trava do admin. `app/mutantes_c9/01-sem-trava-admin.patch:16` | As duas corridas exigem espera no `FOR NO KEY UPDATE` do Colaborador. Os testes de inclusão, troca de dono e exclusão exigem a trava antes da primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:300` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:558` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:578` |
| `02-trava-admin-depois-da-escrita.patch` move a trava para depois de `save_model`. `app/mutantes_c9/02-trava-admin-depois-da-escrita.patch:8` | As duas corridas exigem espera no Colaborador. Inclusão e troca de dono exigem `travou` já na primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:300` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:578` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:596` |
| `03-lavra-falha-na-corrida.patch` injeta `RuntimeError` no registro da ocorrência, depois do save real da auto-rejeição. O sinal absorve a exceção. `app/mutantes_c9/03-lavra-falha-na-corrida.patch:9` · `app/ponto/signals.py:104` | Nas duas corridas, `engolido.assert_not_called()` deve falhar mesmo com as duas chamadas de `save` observadas. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:538` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:540` |

Os três patches passaram em `git apply --check` na raiz da cópia. A verificação sem banco do auxiliar cobriu a espera única, a contagem e a ordem dos saves. A execução das corridas, os testes de troca e exclusão com o CPF corrigido e a morte dos mutantes no PostgreSQL estão **[nao verificado]**. `app/mutantes_c9/01-sem-trava-admin.patch:1` · `app/mutantes_c9/02-trava-admin-depois-da-escrita.patch:1` · `app/mutantes_c9/03-lavra-falha-na-corrida.patch:1` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:247`

## 13/12 21:55 · sessao 38d00861fbe2 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte com banco e conferir a raia a73c61dd4 | onde: app/folha/causas.py:51

- **H1.** Mantive os dias previstos, a contagem de um furo por dia com `missing`, a exceção de CADASTRO para `sem_periodo`, a isenção e `_preve`. A régua reconhecida continua prioritária e a fase lavrada da parcial continua alcançável com zero furos. `app/folha/causas.py:32–73` · `app/folha/causas.py:89–135`
- **H2.** `resultado` acrescenta os fatos da parcial à evidência da causa escolhida. A saída registra **0 dispensadas / 1 pendente** quando só há pendência, distingue batida casada de órfã e conserva CADASTRO e zero realizado quando aplicáveis. A lâmpada antiga sem carimbo continua com zero pendências. `app/folha/causas.py:55–62` · `app/folha/causas.py:92–112` · `app/folha/tests/test_causas.py:215–234`
- **H3.** `adesao_zero`, `dias_trocados` e `falta_real` usam a mesma conta. Pendência, batida casada ou órfã no próprio dia retiram o furo parcial da inferência de “sem batida”. Na janela mista, a saída conserva **2 previstos / 2 furos** e atribui “sem batida” ao único dia que sustenta a frase. `app/folha/causas.py:64–74` · `app/folha/causas.py:125–163` · `app/folha/tests/test_causas.py:274–310`

### RED e verificação

- **Pendência.** Na base, a asserção de **0 dispensadas / 1 pendente** falhou tanto no diagnóstico heurístico quanto no retorno da régua. A asserção de fase com **1 previsto / 0 furos** encontrou a causa correta e falhou pela evidência ausente. Em memória, a releitura no teto inclusivo passou de E apagada e S pendente para E e S apagadas, com **1 previsto / 1 furo** nos dois instantes. `app/folha/tests/test_causas.py:254–272` · `app/folha/tests/test_causas.py:312–330` · `app/folha/tests/test_causas.py:416–457` · `app/ponto/services/cartorio.py:945–983`
- **Órfã.** Na base, a parcial isolada saiu `falta_real` com **1/1**. Com órfã também na folga, saiu `dias_trocados` com **1/1**. Nas duas janelas com outro furo, a frase contou dois dias sem batida. O caso com sinais coexistentes falhou pela ausência da evidência do marco apagado. `app/folha/tests/test_causas.py:274–310`
- **Recorte sem banco.** O RED deu **8 falhas de asserção em 4 testes**, sem erros. Com a cura, **31 testes passaram em memória**, incluindo projeção de chave única, lâmpada antiga, CADASTRO, batida casada, zero realizado e igualdade integral sem parcial. Comparei também **50 mil janelas sem parcial** com a base, com igualdade do resultado inteiro. O recorte executou as funções de lavra, projeção e classificação com os insumos de ORM substituídos em memória. `app/folha/tests/test_causas.py:109–194` · `app/folha/tests/test_causas.py:215–330` · `app/escala/tests/test_t41_leitor_celula.py:279`
- **Pendências de verificação.** Os dois testes de persistência pela porta do vigia e a suíte com banco estão **[nao verificado]**. O trecho que recebe a guarda `sem_ata` coincide com a base. O merge efetivo com `a73c61dd4` está **[nao verificado]**. `app/folha/tests/test_causas.py:409–485` · `app/folha/causas.py:145–151` · `app/docs/RELATO-ARQUIVO.md:45894`

### Mutantes

Cada bloco é um patch independente, aplicável com `git apply` na raiz da cópia. Os **8 mutantes c3** e os **20 herdados**, com os ajustes abaixo, falharam por asserção no recorte em memória. `app/folha/tests/test_causas.py:109–194` · `app/folha/tests/test_causas.py:215–330` · `app/escala/tests/test_t41_leitor_celula.py:279`

| Mutante c3 | Regra retirada e asserção que falha |
|---|---|
| `c3a` | Exige dispensa para publicar pendência. Falha a evidência de **0/1**. `app/folha/tests/test_causas.py:268` |
| `c3b` | Publica pendência apenas com zero furos. Falha a evidência de **0/1** com um furo. `app/folha/tests/test_causas.py:268` |
| `c3c` | Retorna a palavra e o texto da régua sem passar por `resultado`. Falha a evidência de pendência. `app/folha/tests/test_causas.py:268` |
| `c3d` | Ignora a órfã na conta residual. Falham `indeterminado` no caso isolado e a frase de um dia sem batida nos casos mistos. `app/folha/tests/test_causas.py:293–295` |
| `c3e` | Ignora a pendência na conta residual. Sai `adesao_zero` onde se espera `indeterminado`. `app/folha/tests/test_causas.py:270` |
| `c3f` | Soma pontas apagadas em vez de dias. Falha a contagem **2/2** com duas pontas apagadas na mesma parcial. `app/folha/tests/test_causas.py:305` |
| `c3g` | Suprime a evidência da órfã. Falha a asserção que a distingue da batida casada. `app/folha/tests/test_causas.py:299` |
| `c3h` | Suprime a evidência do marco apagado. Falha a asserção do furo na saída com pendência. `app/folha/tests/test_causas.py:269` |

**`c3a`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -102,3 +102,3 @@
         fatos.append('%d dia(s) de parcial com batida orfa.' % com_batida_orfa)
-    if dispensadas or pendentes:
+    if dispensadas:
         fatos.append('Nas parciais, %d ponta(s) dispensada(s) e %d pendente(s).' % (dispensadas, pendentes))
```

**`c3b`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -102,2 +102,3 @@
         fatos.append('%d dia(s) de parcial com batida orfa.' % com_batida_orfa)
+    pendentes = pendentes if not n_furo else 0
     if dispensadas or pendentes:
```

**`c3c`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -122,3 +122,3 @@
     if cls in DA_REGUA:
-        return resultado(causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
+        return dict(base, causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
 
```

**`c3d`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -67,3 +67,3 @@
             furos_parciais += 1
-            if not (pendentes_no_dia or casada or orfa):
+            if not (pendentes_no_dia or casada):
                 furos_parciais_sem_batida += 1
```

**`c3e`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -67,3 +67,3 @@
             furos_parciais += 1
-            if not (pendentes_no_dia or casada or orfa):
+            if not (casada or orfa):
                 furos_parciais_sem_batida += 1
```

**`c3f`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -66,3 +66,3 @@
         elif _miss(d):
-            furos_parciais += 1
+            furos_parciais += _miss(d)
             if not (pendentes_no_dia or casada or orfa):
```

**`c3g`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -100,4 +100,2 @@
         fatos.append('%d dia(s) de parcial com batida casada.' % com_batida_casada)
-    if com_batida_orfa:
-        fatos.append('%d dia(s) de parcial com batida orfa.' % com_batida_orfa)
     if dispensadas or pendentes:
```

**`c3h`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -96,4 +96,2 @@
         fatos.append('%d dia(s) previsto(s), %d com cobertura parcial e zero minuto realizado.' % (n_prev, len(parciais)))
-    if furos_parciais:
-        fatos.append('%d dia(s) de parcial com marco apagado.' % furos_parciais)
     if com_batida_casada:
```

### Patches c2 refeitos

Continuam aplicáveis `m01`, `m04`, `m05`, `m11`, `m14`, `m15` e `n1` do anexo. Entre eles, `m11` retira a prioridade da régua, `m15` altera `realizado_zero` no legado e `n1` suprime a chave projetada. `app/folha/causas.py:35–49` · `app/folha/causas.py:121–123` · `app/folha/causas.py:145–150` · `app/escala/services/leitor_celula.py:203–204`

Os 13 abaixo deixaram de aplicar e foram refeitos. `m02` a `m08` exercitam previsão, `missing`, CADASTRO e zero realizado. `m09` e `m10` exercitam o juiz de batida casada. `m12`, `m13` e `n3` exercitam a fase, inclusive com zero furos. `n2`, `n4` e `n5` exercitam respectivamente a lâmpada antiga, o retorno com todos os furos sustentados por fatos da parcial e a contagem de pendência. `app/folha/tests/test_causas.py:109–179` · `app/folha/tests/test_causas.py:215–249` · `app/folha/tests/test_causas.py:312–330`

**`m02`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -89,3 +89,3 @@
     _preve = any((d.get('minutos_previstos') or 0) or (d.get('celulas') or [])
-                 for d in prev)
+                 for d in trabalho)
 
```

**`m03`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -65,3 +65,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        elif any(not c.get('hora') for c in celulas):
             furos_parciais += 1
```

**`m06`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -65,3 +65,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        if _miss(d):
             furos_parciais += 1
```

**`m07`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -133,3 +133,3 @@
 
-    if zero_realizado_parcial or (not n_furo and furos_cadastro):
+    if zero_realizado_parcial:
         return resultado(causa='indeterminado')
```

**`m08`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -133,3 +133,3 @@
 
-    if zero_realizado_parcial or (not n_furo and furos_cadastro):
+    if not n_furo and furos_cadastro:
         return resultado(causa='indeterminado')
```

**`m09`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,3 @@
         dispensadas += sum(bool(c.get('dispensada')) for c in celulas)
-        casada = bool(_celulas_com_hora(celulas))
+        casada = False
         orfa = bool(d.get('orfas'))
```

**`m10`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,3 @@
         dispensadas += sum(bool(c.get('dispensada')) for c in celulas)
-        casada = bool(_celulas_com_hora(celulas))
+        casada = any(c.get('hora') for c in celulas)
         orfa = bool(d.get('orfas'))
```

**`m12`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -124,3 +124,3 @@
 
-    fase_parcial = any(d.get('sem_ancora') for d in parciais)
+    fase_parcial = False
     if furos_para_causa == n_prev and not com_orfa and not fase_parcial:
```

**`m13`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -128,3 +128,3 @@
     if n_furo or fase_parcial:
-        n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
+        n_sem_ancora = sum(1 for d in trabalho if d.get('sem_ancora'))
         if n_sem_ancora:
```

**`n2`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -56,3 +56,3 @@
         celulas = [c for c in d.get('celulas') or [] if isinstance(c, dict)]
-        pendentes_no_dia = sum(bool(c.get('pendente')) for c in celulas)
+        pendentes_no_dia = sum(1 for c in celulas if c.get('hora_prevista') and c.get('acesa_lavrada', False) is None)
         pendentes += pendentes_no_dia
```

**`n3`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -127,3 +127,3 @@
         return resultado(causa='adesao_zero', evidencia='nenhuma batida em %d dia(s) previsto(s)' % n_prev)
-    if n_furo or fase_parcial:
+    if n_furo:
         n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
```

**`n4`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -153,4 +153,2 @@
     # 4. furo real, sem veredito de escala
-    if not furos_para_causa:
-        return resultado(causa='indeterminado')
     _folga_bat = [d for d in uteis if d.get('tipo_dia') == 'folga' and d.get('orfas')]
```

**`n5`**

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -57,3 +57,3 @@
         pendentes_no_dia = sum(bool(c.get('pendente')) for c in celulas)
-        pendentes += pendentes_no_dia
+        pendentes += 0
         dispensadas += sum(bool(c.get('dispensada')) for c in celulas)
```

## 13/12 21:49 · sessao 59dc101ae478 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: conferir os REDs e a lavra em base de teste | onde: app/ponto/tests/test_par_pelo_turno_v6_volta2.py:32

Escrevi a candidata na cópia a partir de `f07a836191c62838bf8cea66199bc2f39836bcb2`. A versão HE 6 entra na competência empresarial 11/2026. A fábrica exige classe exata `Motor12x36ComEscala` e ciclo `12x36`. A impressão do cartório continua lendo a versão pelo assunto `cartorio`. Os dois testes da volta 1 conservam suas expectativas. [Fábrica](/home/ronald/wt-codex-par-pelo-turno-212600/app/core/regua_cct.py:428) · [Cartório](/home/ronald/wt-codex-par-pelo-turno-212600/app/ponto/services/cartorio.py:162) · [Fronteira](/home/ronald/wt-codex-par-pelo-turno-212600/app/ponto/tests/test_par_pelo_turno_fronteira.py:473) · [Acervo](/home/ronald/wt-codex-par-pelo-turno-212600/app/ponto/tests/test_par_pelo_turno_acervo.py:123)

A sonda em memória observou **C37 HE 120/240**, **C28 N 1.500 com prorrogação e 480 sem**, **C9 fechado em 540**, corte em **26 h + 1 s** e base de banco de **244 min** na figura sem C9. Executou também a pausa declarada da ata e os dois fechos auxiliares. Os 17 arquivos passaram na análise sintática e o `git diff --check` passou. As execuções Django ficaram **[nao verificado]**. `manage.py:11` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:60,81,117,161,172,184`

### Casos e resultados

| Caso | Caminho | Etiqueta | Esperado na raia | Esperado na main | Candidata |
|---|---|---|---|---|---|
| D1 · porta e corte 21–20 | Régua → fábrica → juiz. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:32` | `regra_vigente` | A versão é fornecida como consulta por dia. Ordem e virada [nao verificado]. `raia/app/core/regua_cct.py:437,462` | Outubro em v4. Os dois caminhos elegíveis ainda sem v6. `app/ponto/services/cartorio.py:162` | Asserções escritas para as duas entradas da fábrica, simples, 6x1, versão ausente e corte. Execução [nao verificado]. |
| D2 · P12 e falha | Espelho → duas fatias com a mesma instância → Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:201,275` | `regra_vigente` | Foto tardia descrita no anexo. `x_casos_e_itens.md:54` | O carregador é acionado pela janela do par. `app/ponto/motor_calculo_v2.py:1828` no hash-base | Teste cobra `240/0/30 → 270/30/0` nas duas fatias e recusa automática somente com consulta respondida. Execução [nao verificado]. |
| D3 · C9, 26 h e pausa da ata | Juiz e adaptador. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81,172,184` | `regra_vigente` | Fechado com C9 em 540. `raia/app/ponto/turnos.py:1613` | Em memória, 540 separado pelo teto diário. `app/ponto/turnos.py:1453` no hash-base | Em memória, 540 fechado com C9, 26 h fecha e 26 h + 1 s separa. Pausa declarada e fechos auxiliares observados. |
| D4 · C04, C05, C38 e vão de 345 | Juiz → dia financeiro. `app/ponto/tests/test_par_pelo_turno_fronteira.py:426` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:101,148` | `regra_vigente` | Borda exata de feriado [nao verificado]. | Borda legada inclusiva. `app/ponto/motor_calculo_v2.py:2667` no hash-base | Teste cobra feriado em `359:59`, `360:00` e `360:01`, além de `23:30 → 05:15` com saída financeira às 23h. Execução [nao verificado]. |
| D5 · C28 e fragmentação | Partição → noturno → Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:117,130` | `regra_vigente` | União prevista pela implementação da raia. `raia/app/ponto/motor_calculo_v2.py:105,117` | Em memória, a soma com prorrogação dá N1.560. `app/ponto/motor_calculo_v2.py:82` no hash-base | Em memória, N1.500 ou N480, com fatores 1 e 8/7. Teste da ponta cobra 70 s consolidados em 1 min. Execução Django [nao verificado]. |
| D6 · C37 e banco 244 | Fábrica → pares → HE → mensal e `DiaPago`. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:60,161,249` | `regra_vigente` | HE120/240 se a raia conservar os dois pares e alimentar a versão. `raia/app/ponto/motor_calculo_v2.py:3315,3331` | Em memória, HE240/0 por par. `app/ponto/motor_calculo_v2.py:3147` no hash-base | Em memória, HE120/240, N360 e T244 na figura sem C9. Lavra e idempotência [nao verificado]. |
| D7 · C9 com dobra | CCT → mensal, calculador, `DiaPago`, lista e snapshot. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:323` | `regra_vigente` | A lista ainda apresenta o fechado como separado. `x_casos_e_itens.md:66` | Separação legada pelo teto. `app/ponto/turnos.py:1453` no hash-base | Fixture cobra T540, HE100 zero antes do `sim`, HE100 540 após a decisão e os mesmos IDs no snapshot. Execução [nao verificado]. |
| D8 · 4d, O85 e acervo | Fronteira, lavra e portas de leitura. `app/ponto/tests/test_par_pelo_turno_fronteira.py:179` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:362` | `compatibilidade_temporaria` | REDs e controles comparativos [nao verificado]. | Expectativas existentes da volta 1. | Teste novo cobra crédito único do par atribuído à véspera elegível. Execução comparativa [nao verificado]. |

### Bloqueios para a conferência

1. **Django indisponível na cópia.** O comando parou ao importar `django.core`, antes de alcançar as fixtures. Ficam pendentes a sequência raia → main → candidata, o RED-CERTO pela porta real e a persistência de mensal, `DiaPago` e snapshot. O caso de dobra em folga precisa de prova própria pelo caminho de `particionar_ft`. `manage.py:11` · `app/ponto/calculador/regras.py:398` · `app/ponto/services/dia_pago.py:139,394` · [nao verificado]
2. **Selo anterior fora da lista de escrita.** `test_o219_versao_da_regra.py` exige que `REGRA_VERSOES` seja exatamente a tupla de cinco versões. A declaração exigida pelo brief acrescenta a sexta e preserva a seleção da versão 5 para o cartório. O selo precisa conferir o conteúdo por assunto. `app/ponto/tests/test_o219_versao_da_regra.py:79` · `app/ponto/services/cartorio.py:162,305`
3. **Gabaritos combinados e pontos do motor pendentes.** Para col278 falta confirmar o grupo, a partição e a decisão aplicada. Para col442 falta o destino financeiro do primeiro fechado. Para col570 faltam envelope, C9 e split noturno. Para col820 faltam o crédito do primeiro par e a composição por vínculo. Para col876 falta confirmar a foto e o grupo da candidata. Para col599, col788 e col992 faltam as publicações completas de destino, incluindo o terceiro fechado de col788 e a partição de col992. No motor, a linha **3073 do hash-base** ainda precisa de conferência para o caso de pausa na entrada autorizada com fim da base igual ao fim creditado. A extensão posicional de dois abertos e a publicação completa do trecho fechado em turno aberto também ficam pendentes. `x_gabarito_e_limites_do_motor.md: seção 1` · `x_saida_casos.txt:161` · `app/ponto/motor_calculo_v2.py:3073,2783–2857` no hash-base · [nao verificado]

### Mutantes

Os trechos abaixo estão em formato `git apply --unidiff-zero`, a partir da raiz da cópia. Cada hunk é uma mutação independente e foi conferido com `git apply --check`. A sonda em memória observou os efeitos dos mutantes de **26 h + 1 s**, **união noturna** e **faixa de 120**. A execução dos outros mutantes pelos testes Django está [nao verificado]. `app/ponto/turnos.py:1504` · `app/ponto/motor_calculo_v2.py:123,2157`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -123 +123 @@
-    return _uniao_de_trechos(janelas)
+    return tuple(janelas)
@@ -903 +903 @@
-        if type(self) is Motor12x36ComEscala and getattr(tipo_escala, 'tipo_ciclo', None) == '12x36':
+        if isinstance(self, Motor12x36):
@@ -906 +906 @@
-            self.he_por_jornada = versao_he is not None and versao_he >= VERSAO_HE_POR_JORNADA
+            self.he_por_jornada = True
@@ -2157 +2157 @@
-            saldo_50 -= p.minutos_extra_50
+            saldo_50 = 120.0
@@ -2697 +2697 @@
-            foto = getattr(self, '_foto_he_da_passagem', Ellipsis)
+            foto = Ellipsis
@@ -2891 +2891 @@
-                        data_jornada = dia_da_virada
+                        data_jornada = _prev_dj
@@ -2892,2 +2892 @@
-                    elif not cobertura and not (
-                            self.he_por_jornada and _gap_h == 6 and self.eh_feriado(_prev_dj)):
+                    elif not cobertura:
@@ -2912 +2912,2 @@
-            _prev_fim = localizar(saida_julgada) if saida_julgada else None
+            _prev_fim = (self._janela_do_par(entrada_local, localizar(saida))[1]
+                         if self.he_por_jornada and saida else localizar(saida_julgada))
@@ -3082 +3082 @@
-                self._apurar_he_por_jornada(dia, pares)
+                pass
@@ -3086 +3086 @@
-                    saldo = p.minutos_trabalhados - p.minutos_extra
+                    saldo = _trabalhado_da_base_da_he(p) - p.minutos_extra
@@ -3293 +3293 @@
-            periodo.he_retida_c9 = periodo.c9 is not None and estado != 'autorizado'
+            periodo.he_retida_c9 = False
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -443 +443 @@
-    kwargs['versao_he'] = versao_para(competencia_he or competencia,
+    kwargs['versao_he'] = versao_para((competencia_he or competencia).replace(day=1),
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1116 +1116 @@
-        teto_s = ENVELOPE_FECHO_SEGUNDOS if teto_do_dia_sinaliza else _teto_s_da_jornada(marcos, cont_max_s)
+        teto_s = _teto_s_da_jornada(marcos, cont_max_s)
@@ -1210 +1210 @@
-        teto_s = ENVELOPE_FECHO_SEGUNDOS if teto_do_dia_sinaliza else _teto_s_da_jornada(marcos, cont_max_s)
+        teto_s = _teto_s_da_jornada(marcos, cont_max_s)
@@ -1503 +1503 @@
-                if teto_do_dia_sinaliza:
+                if False:
@@ -1504 +1504 @@
-                    _teto_fecho, _do_dia_fecho = ENVELOPE_FECHO_SEGUNDOS, False
+                    _teto_fecho, _do_dia_fecho = ENVELOPE_FECHO_SEGUNDOS + 1, False
@@ -1610 +1610 @@
-                         papel_por_minuto=papel_por_minuto, teto_do_dia_sinaliza=teto_do_dia_sinaliza)
+                         papel_por_minuto=None, teto_do_dia_sinaliza=teto_do_dia_sinaliza)
--- a/app/ponto/janela_he.py
+++ b/app/ponto/janela_he.py
@@ -219 +219 @@
-            ponta['segundos'] += segundos
+            ponta['segundos'] += round(segundos / 60) * 60
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -100,2 +100 @@
-            tot['consulta de HE indisponível'] += 1
-            continue
+            _m = 25
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -637 +637 @@
-            rubricas_motor=rubricas_motor.get(k),
+            rubricas_motor=None,
--- a/app/ponto/services/teto_na_lista.py
+++ b/app/ponto/services/teto_na_lista.py
@@ -114 +114 @@
-                        **({'estado': p['estado'], 'entrada_id': p['entrada'].pk, 'saida_id': p['saida'].pk}
+                        **({'estado': 'separado', 'entrada_id': p['entrada'].pk, 'saida_id': p['saida'].pk}
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -460,0 +461,2 @@
+            if _campo == 'periodos':
+                _ja.extend(_valores)
@@ -1062 +1062 @@
-            if marcas_he:
+            if False:
```

Pauta, quatro vetos de escrita, portão TXT, registros do pouso e impacto das competências 11 e 12 seguem para a volta 3. A guarda existente continua restrita e a leitura do acervo é a prova prevista nesta volta. `x_contrato_v6.md: seção Voltas` · `app/ponto/services/fechamento.py:39` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123`

## 13/12 21:49 · sessao 395a34b11b02 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado 1 | proximo: medir os rastros na sombra | onde: app/chamados/reconciliador.py:1976

**1. Estoque vazio.** Não prova que ninguém foi atingido. O seletor só vê pergunta sem destino, sem carimbo e com disputa aberta. A emissão e o caminho da batida chamam a mesma porta. Uma costura bem-sucedida ou um carimbo c1 já tira a pergunta desse estoque. O anexo mostrou vazio para as empresas 2, 3 e 4 de 10 a 12/2026. Setembro e o total de escritas passadas ficam [nao verificado]. (`app/chamados/reconciliador.py:1755`, `app/chamados/reconciliador.py:1857`, `app/chamados/services/disputa_emissao.py:469`, `app/ponto/signals.py:242`, `x_saida_5.txt:3`)

**2. Rastros gravados.**

| Ramo | O que fica |
|---|---|
| Destino vivo | FK `chamado_destino`, `data_evento` se a pergunta estava sem dia, e `veredito_lavrado`, `julgado_em`, `janela_expira_em`. A mudança acorda o outbox da célula. A auditoria `religar_celula_da_pergunta` aparece quando a FK da **célula** passa de nula a preenchida. O save comum do destino fica sem auditoria própria. (`app/chamados/services/fio.py:1088`, `app/chamados/services/fio.py:1172`, `app/chamados/services/fio.py:1252`, `app/chamados/signals.py:267`) |
| HIST | A mesma costura, seguida do S128. O laço do destino pula a pergunta que o C7 dá por trancada. Quando carimba, grava a via do fato, o instante e o autor, relavra o veredito e, se houver texto e couber, grava resposta/validação e seus atos em `DecisaoPergunta`. O S128 também pode fechar disputa ou carimbar pergunta sem credor em outro laço, com trilha própria. A cerca da entregue pode desfazer a costura junto com o fecho. (`app/chamados/reconciliador.py:2002`, `app/chamados/services/disputa_emissao.py:2196`, `app/chamados/services/disputa_emissao.py:2265`, `app/chamados/services/disputa_emissao.py:2312`, `app/chamados/models.py:3740`, `app/chamados/models.py:3783`) |
| c1 | `via_resolucao='sem_turno_aberto'`, `materializada_em` e `materializada_por`. Essa chamada só grava o carimbo. Se a disputa fechar, ficam `fechada_em`, autor, resolução e auditoria `disputa_fechada`. O C6 dá a pergunta por morta quando lê a tranca, e o c1 usa essa resposta para seguir até o carimbo. (`app/chamados/reconciliador.py:402`, `app/chamados/juizes.py:1634`, `app/chamados/models.py:3665`, `app/chamados/models.py:3753`, `app/chamados/models.py:2333`) |
| c2 | No nascimento ficam `criado_em`, `contexto_json.data_turno`, `origem='reconciliador_c2'` e a trilha `nascimento_chamado`. No renascimento, a transição e a nota datada são da porta genérica, compartilhada com outros emissores. Se a costura passar, grava os campos do primeiro ramo e pode religar a célula. O chamado pode já ter sido gravado quando a costura retorna recusa. (`app/chamados/reconciliador.py:879`, `app/chamados/reconciliador.py:1100`, `app/chamados/reconciliador.py:1144`, `app/chamados/models.py:80`, `app/chamados/models.py:306`, `app/chamados/models.py:1038`, `app/chamados/models.py:1088`, `app/chamados/models.py:1840`) |

**Tranca no instante.** Dá para confirmar casos com assinatura do ramo, dia identificável e carimbo dentro do último intervalo de tranca preservado. Para a costura simples, a FK pode vir do nascimento da pergunta e `julgado_em` pode ser sobrescrito por outra lavra. Retrancar também sobrescreve `fechado_em` e limpa `reaberto_em`. O melhor teto **do acervo rastreável** é a união dos pares pessoa–dia compatíveis com os rastros e com uma competência que conserva registro de tranca, incluindo as reabertas. Pessoas com dia indeterminado entram à parte. O teto histórico de toda a produção fica [nao verificado]. (`app/chamados/services/disputa_emissao.py:454`, `app/chamados/veredito_lavrado.py:283`, `app/ponto/services/fechamento.py:1714`, `app/ponto/services/fechamento.py:1743`, `app/ponto/views.py:1567`)

**3. Entrada de obra.**

- **Já faz?** Parcialmente. O S128 protege o carimbo no laço do destino. O C7 limita o alcance novo, mas o HIST em dia trancado volta ao casamento antigo por igualdade, e o c1 ainda pode carimbar. A guarda de alcance novo do c2 só é exigida para os motivos fora de `MOTIVOS_C1`. (`CLAUDE.md:233`, `app/chamados/reconciliador.py:1000`, `app/chamados/reconciliador.py:1098`, `app/chamados/reconciliador.py:1950`, `app/chamados/reconciliador.py:1964`, `app/chamados/services/disputa_emissao.py:2198`)
- **Quanto afeta?** Pessoas, dias e efeito em dinheiro exportado [nao verificado]. O número de pessoas e dias fica para a sonda. (`CLAUDE.md:235`, `app/docs/BACKLOG.md:954`)
- **Cabe na origem?** Sim. A emissão e a batida convergem em `reatar_pergunta_orfa`. O encaixe é reaproveitar o juiz de tranca antes da primeira escrita de cada ramo, com o dia do fato daquele ramo. No HIST isso precisa ocorrer antes da costura, pois o S128 vem depois. (`CLAUDE.md:236`, `app/chamados/services/disputa_emissao.py:469`, `app/chamados/reconciliador.py:1883`, `app/chamados/reconciliador.py:2002`, `app/chamados/juizes.py:1161`)

**4. Sonda.** O bloco emite só agregados. `certo` exige assinatura direta de c1 ou nascimento c2, instante dentro do último intervalo gravado e ausência de toque reconhecido pelo juiz. `incerto` inclui o restante do teto rastreável. A competência usa o corte e a empresa do cadastro da foto. A atribuição histórica em caso de transferência ou mudança de corte fica [nao verificado]. O executável `bin/sonda_leitura.sh --sombra <arquivo.py>` cria temporário e registra a execução em log local. A sonda ficou no chat e sua execução está [nao verificado]. (`app/ponto/janelas.py:72`, `app/colaboradores/views.py:1467`, `app/chamados/juizes.py:1243`, `app/chamados/juizes.py:1413`, `bin/sonda_leitura.sh:56`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:248`)

```python
import logging
from collections import Counter, defaultdict
from datetime import date

from django.db import connection, transaction
from django.db.models import Case, CharField, Exists, OuterRef, Q, When
from django.db.models.fields.json import KeyTextTransform, KeyTransform

from chamados.catalogo.modulos import MOTIVOS, MOTIVOS_APOSENTADOS
from chamados.juizes import _admin_tocou_os_dias_depois, dias_trancados
from chamados.models import ChamadoColaborador, FollowupChamado, PerguntaDisputa
from chamados.reconciliador import _MOTIVOS_REATAVEIS
from chamados.services.fio import ACAO_RECHAVEAR
from colaboradores.models import Colaborador, Empresa
from core.models import LogAuditoria
from escala.models import CelulaDia
from ponto.janelas import janela_atual
from ponto.models import PeriodoFechado

ANO, MESES = 2026, (9, 10, 11, 12)
C1 = PerguntaDisputa.VIA_SEM_TURNO_ABERTO
C2 = "reconciliador_c2"
RELIGAR = "religar_celula_da_pergunta"
erros = Counter()


def data(raw):
    if raw in (None, "", "None"):
        return None
    try:
        return raw if isinstance(raw, date) else date.fromisoformat(str(raw)[:10])
    except (TypeError, ValueError) as exc:
        erros[type(exc).__name__] += 1
        return None


def consultar(juiz, itens):
    respostas = []
    for inicio in range(0, len(itens), 500):
        lote = itens[inicio:inicio + 500]
        try:
            with transaction.atomic():
                resultado = juiz(lote)
        except Exception as exc:
            erros[type(exc).__name__] += 1
            resultado = [None] * len(lote)
        respostas.extend(resultado)
    return respostas


def medir():
    empresas = Empresa.objects.only("pk", "dia_inicio_competencia").in_bulk()
    colabs = Colaborador.objects.only("pk", "empresa").in_bulk()
    for c in colabs.values():
        if c.empresa_id in empresas:
            c.empresa = empresas[c.empresa_id]

    periodos = {
        (p.empresa_id, p.mes): p
        for p in PeriodoFechado.objects.filter(ano=ANO, mes__in=MESES).only(
            "empresa", "mes", "fechado_em", "reaberto_em"
        )
    }
    pares, provas, sem_dia = defaultdict(set), defaultdict(set), defaultdict(set)

    def registrar(cid, datas, dia_forte=None, instante=None):
        c = colabs[cid]
        dias = {d for raw in datas if (d := data(raw)) is not None}
        if not dias:
            for mes in MESES:
                chave = (c.empresa_id, mes)
                if chave in periodos:
                    sem_dia[chave].add(cid)
        for dia in dias:
            fim = janela_atual(dia, c.empresa)[1]
            chave = (c.empresa_id, fim.month)
            if fim.year != ANO or chave not in periodos:
                continue
            par = (cid, dia)
            pares[chave].add(par)
            pf = periodos[chave]
            if (dia == dia_forte and instante and pf.fechado_em < instante
                    and (pf.reaberto_em is None or instante < pf.reaberto_em)):
                provas[chave].add(par)

    # fio.py:1103 e :1374. A auditoria da célula é compartilhada.
    mudancas, religacoes = defaultdict(set), defaultdict(set)
    trilha = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa", objeto_id__isnull=False,
        acao__in=(ACAO_RECHAVEAR, RELIGAR),
    ).order_by()
    for pid, acao, antes, depois in trilha.values_list(
        "objeto_id", "acao", "valor_antes", "valor_depois"
    ).iterator(chunk_size=2000):
        if acao == ACAO_RECHAVEAR:
            mudancas[pid].update(((antes or {}).get("data_evento"),
                                  (depois or {}).get("data_evento")))
        elif isinstance((depois or {}).get("celula_id"), int):
            religacoes[pid].add(depois["celula_id"])
    celulas = dict(CelulaDia.objects.filter(
        pk__in={pk for ids in religacoes.values() for pk in ids}
    ).values_list("pk", "data"))

    ref = Case(*(When(motivo=m, then=KeyTextTransform(
        "data", KeyTransform(m, "disputa__contexto")
    )) for m in _MOTIVOS_REATAVEIS), output_field=CharField())
    prefixo = "chamado_destino__"
    data_catalogo = Case(*(When(
        **{prefixo + "modulo_origem": modulo},
        then=KeyTextTransform(spec["chave_data"], prefixo + "contexto_json"),
    ) for modulo, spec in {**MOTIVOS_APOSENTADOS, **MOTIVOS}.items()
        if spec.get("chave_data")), output_field=CharField())
    perguntas = PerguntaDisputa.objects.filter(
        motivo__in=_MOTIVOS_REATAVEIS, conversa=False,
    ).filter(
        Q(chamado_destino__isnull=False)
        | Q(via_resolucao__in=(C1, "completude_turno", "adesao", "chamado_encerrado",
                               PerguntaDisputa.VIA_CADASTRO_FOLGA,
                               PerguntaDisputa.VIA_AUSENCIA_DIA))
        | Q(disputa__resolucao__startswith="Reconciliador: sem turno aberto no dia;")
        | Q(pk__in=trilha.values("objeto_id"))
    ).annotate(ref_sonda=ref, data_catalogo_sonda=data_catalogo).order_by()
    for pid, cid, dia, cel, destino, via, em, ref_dia, cel_dest, cat, ctx in (
        perguntas.values_list(
            "pk", "disputa__colaborador_id", "data_evento", "celula__data",
            "chamado_destino_id", "via_resolucao", "materializada_em", "ref_sonda",
            "chamado_destino__celula__data", "data_catalogo_sonda",
            "chamado_destino__contexto_json__data_turno",
        ).iterator(chunk_size=2000)
    ):
        dias_auditados = [celulas.get(pk) for pk in religacoes.get(pid, ())]
        dia_c1 = dia if via == C1 and not destino and pid not in mudancas else None
        registrar(cid, [dia, cel, ref_dia, cel_dest, cat, ctx,
                       *mudancas.get(pid, ()), *dias_auditados], dia_c1, em)

    # reconciliador.py:880 e models.py:1088. A nota de renascimento é genérica.
    nota = FollowupChamado.objects.filter(
        chamado_id=OuterRef("pk"), autor_tipo="sistema",
        conteudo__startswith="Reaberto: a premissa que originou este chamado voltou a ser",
    )
    chamados = ChamadoColaborador.objects.filter(modulo_origem="batida_ausente").filter(
        Q(contexto_json__origem=C2) | Q(Exists(nota))
    ).order_by()
    for cid, origem, ctx, cel, em in chamados.values_list(
        "colaborador_id", "contexto_json__origem", "contexto_json__data_turno",
        "celula__data", "criado_em",
    ).iterator(chunk_size=2000):
        dia_ctx = data(ctx)
        dia_c2 = dia_ctx if origem == C2 and (cel is None or cel == dia_ctx) else None
        registrar(cid, [dia_ctx, cel], dia_c2, em)

    def totais(conjunto, pessoas_sem_dia=()):
        return {
            "pessoas": len({cid for cid, _ in conjunto} | set(pessoas_sem_dia)),
            "dias": len({dia for _, dia in conjunto}),
            "pessoa_dia": len(conjunto),
            "pessoas_sem_dia": len(pessoas_sem_dia),
        }

    for empresa_id in sorted(empresas):
        for mes in MESES:
            chave = (empresa_id, mes)
            universo = sorted(pares[chave])
            hoje = {
                par for par, sim in zip(universo, consultar(
                    dias_trancados, [(colabs[cid], dia) for cid, dia in universo]
                )) if sim is True
            }
            pf = periodos.get(chave)
            certos = provas[chave] & hoje
            if pf is not None and pf.reaberto_em is not None:
                historicos = sorted(provas[chave])
                tocados = consultar(_admin_tocou_os_dias_depois, [
                    (colabs[cid], dia, pf.fechado_em) for cid, dia in historicos
                ])
                certos = {par for par, tocou in zip(historicos, tocados) if tocou is False}
            print({
                "empresa_id": empresa_id, "competencia": f"{mes:02d}/{ANO}",
                "certo": totais(certos),
                "incerto": totais(pares[chave] - certos, sem_dia[chave]),
                "teto_rastreavel": totais(pares[chave], sem_dia[chave]),
                "trancado_hoje_C7": totais(hoje),
            })


nivel = logging.root.manager.disable
try:
    logging.disable(logging.CRITICAL)
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        medir()
except Exception as exc:
    erros[type(exc).__name__] += 1
    print({"medicao_interrompida": True})
finally:
    logging.disable(nivel)
    print({"erros_por_classe": dict(sorted(erros.items()))})
    print("SONDA_COMPLETA")
```

## 13/12 21:43 · sessao 2743ea680a22 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: CONTINUAR com uma volta curta em folha/causas.py | onde: app/folha/causas.py:96

## 1. O que a c2 curou da c1

- **Pendência inventada: curou a falsa pendência.** O leitor agora transporta `pendente=True` da lâmpada, e o classificador lê esse carimbo. O teste preserva a hora da lâmpada antiga de estado desconhecido e confirma zero pendentes pelo juiz e pela evidência. A entrega de G1 ficou incompleta na direção inversa: a pendência verdadeira ainda some da evidência em outros retornos. `app/escala/services/leitor_celula.py:193–205` · `app/folha/causas.py:96–113` · `app/folha/tests/test_causas.py:212–248`
- **Fase invisível sem furo: curou a seleção da causa.** Parcial prevista com `sem_ancora` chega a `escala_fase_nao_declarada` com `1/0` e realizado positivo. A régua reconhecida continua ganhando. O teste passa o sinal pela lavra e pela leitura da ata, com o `sem_ancora` fornecido pelo cenário de teste. `app/folha/causas.py:83–103` · `app/ponto/services/cartorio.py:763–776` · `app/escala/services/leitor_celula.py:549–554` · `app/folha/tests/test_causas.py:250–268`

## 2. Quem produz e grava as duas atas

**Entrada apagada e saída pendente. Há produtor no código de produção.** A grade escreve `tipo_dia='ausencia'`, `cobertura_parcial` e `periodo_parcial` para a ausência aprovada que cobre parte do dia. Uma parcial no meio de um turno de duas pontas pode deixar os dois marcos fora do período de dispensa. O vigia roda com `--apply` e chama `julgar_celula(..., teto_de_hoje=True)` quando há marco vencido e o dia passa pelo filtro de candidatas. Um colaborador em atividade, com histórico de batida e sem batida apurável naquele turno, passa pelo caminho normal. Com E às 08:00 e S às 17:00, às 10:00 a E já venceu e a S ainda está antes do teto. O cartório lavra a E sem luz como `acesa=False` e `_ata_ate_o_teto` troca apenas a S apagada e ainda não vencida por `acesa=None, pendente=True`. O limite é inclusivo em `marco + 30 min`. `app/escala/utils.py:1309–1313,1341–1378` · `app/config/crons.py:402` · `app/ponto/services/vigia_de_hora.py:23–31,70–85,163–183` · `app/ponto/services/cartorio.py:713–748,925–955,970–983,1417–1425,1596–1615,2480–2485`

**Entrada apagada, saída dispensada e órfã. Há produtor no código de produção.** A grade guarda como órfã a batida apurável que ficou sem marco. Um cenário para a prova é um turno de 12:00 a 19:00, sem intervalo, com uma E solta às 09:32 fora do envelope de alinhamento e ausência parcial aprovada das 18:00 às 19:00. A entrada prevista fica apagada. A grade escreve `dispensada=<tipo da ausência>` na saída sem batida porque o marco previsto cai na borda inclusiva do período. O cartório copia a dispensa para uma lâmpada acesa sem luz e lavra a hora da órfã em `orfas`. A primeira lavra do dia passado pode entrar pelo `processar_cartorio --apply`. `app/escala/utils.py:660–704,1371–1381,1958–1999,2097–2100,2245–2251` · `app/ponto/turnos.py:2713–2740` · `app/ponto/services/cartorio.py:623–627,744–748,773–782` · `app/config/crons.py:671` · `app/ponto/management/commands/processar_cartorio.py:61–70`

**A gravação é comum aos dois caminhos.** O cartório entrega a ata a `lavrar_veredito` e `carimbar` persiste o campo pela porta da célula. O fechamento lê `CelulaDia.ata` pela grade da competência. O leitor projeta `missing`, `dispensada`, `pendente` e `orfas`, e `lastro.marcos_pendentes` lê o carimbo diretamente da mesma ata. Isso demonstra os produtores pelo código. A ocorrência dessas duas combinações em produção e a execução ponta a ponta nesta revisão estão [nao verificado]. `app/ponto/services/cartorio.py:2178–2215` · `app/ponto/portas/celula.py:1114–1123,1281–1287,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:170–205,543–567` · `app/ponto/services/lastro.py:150–162`

## 3. Qual resposta é pior para o DP

Comparação para a mesma janela cujo único dia previsto seria a parcial, sem isenção nem veredito da régua. A coluna **main** deriva do lado removido do diff fornecido. O HEAD implantado e o hash Git da cópia estão [nao verificado]. `x_diff.txt:45` · `app/folha/causas.py:39–64` na base do diff.

| Ata | Main do diff | C2 e enquadramento |
|---|---|---|
| E apagada, S pendente | **0 previstos / 0 furos**, `sem_escala` — “sem marcos ou sem dia previsto na janela”. A main omite o dia. `app/folha/causas.py:39–64` na base do diff. | **1/1**, `adesao_zero` — “nenhuma batida”, com **1 pendente** omitida. **G1 obrigatório incompleto** e bug no caminho da fatia. O rótulo novo **nunca bateu** é pior para o DP porque transforma uma ata provisória em conclusão sobre a adesão. `app/folha/causas.py:96–113` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:97,102` |
| E apagada, S dispensada, órfã lavrada | **0/0**, `sem_previsao_escala` — “bate em 1 dia(s) e a escala nao preve nada”. A main omite a previsão e reconhece a batida. `app/folha/causas.py:39–64` na base do diff. | **1/1**, `falta_real` — “1 de 1 dia(s) previsto(s) sem batida”. **Regressão criada pela obra** e bug no caminho da fatia. **Falta** é pior para o DP porque contradiz a batida que a própria ata registra e converte um marco em aberto em acusação. `app/folha/causas.py:59–61,97–98,134–149` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:122` |

## 4. Cura da classe

Os quatro achados têm a mesma causa de desenho: o classificador passa a contar a parcial como prevista, mas cada ramo escolhe sozinho quais fatos da ata considera. Na c1 isso permitiu inventar pendência e esconder fase sem furo. Na c2 o carimbo certo ficou restrito ao ramo de zero realizado e zero furos, enquanto a órfã só barrou `adesao_zero` e ficou fora da conta que sustenta `falta_real`. `x_laudo_c1.md:5–6` · `x_laudo_c2.md:5–6` · `app/folha/causas.py:60–70,96–113,134–149`

A cura cabe em **`classificar_causa`**. Leia uma vez os fatos lavrados da parcial. Use o `resultado` já existente para levar a evidência a toda saída diagnóstica aplicável, inclusive régua e fase. Para as três frases que afirmam dia sem batida, use uma só contagem dos furos que sustentam essa afirmação. Uma parcial com batida casada, órfã no próprio dia ou ponta ainda pendente mantém seu furo nominal e sai dessa contagem. Se nenhum furo sustentar a afirmação e a régua ou a fase não decidirem, publique `indeterminado` com os fatos. A simplificação é concreta: sai a montagem de pendência de dentro de um ramo, sai o sufixo de batida casada montado em separado e as três frases passam a usar o mesmo conjunto de dias. O padrão é **Single Source of Truth**, com a ata como fonte e zero juiz novo. `app/folha/causas.py:49–70,91–149` · `app/ponto/supra_juiz.py:104–111` · `app/docs/GLOSSARIO.md:11` · `app/docs/LEIS.md:60,97,122,146` · `CLAUDE.md:175–179`

## 5. Impacto e competência exportada

- **Minutos, valores e linhas do TXT:** pelo código, zero mudança atribuível ao diff com as mesmas entradas. O fechamento apura minutos, coluna mensal de previstos e retenção separadamente. O TXT seleciona por status de exportação e monta rubricas pelos campos financeiros. O ranking conta `FuroDiario`. A lista e o lote podem mudar de rótulo e evidência, e o hash inclui o JSON inteiro. Após nova lavra, o Retrato também pode mudar o tipo e o recorte de linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–845,1093–1105,1448–1454` · `app/escala/services/furos_diarios.py:176–179` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_lote.html:8` · `app/ponto/portas/regen_exportada.py:56–73` · `app/folha/retrato_folha.py:416–427,1171–1174,1254`
- **Exportada:** a sonda fornecida registra zero dias cruzados com competência entregue no recorte. Fora da guarda, um recálculo posterior pode regravar `causa_espelho` e mudar o hash de uma exportada, inclusive com o mensal aprovado. Dentro da guarda, **09/2026** nesta cópia, o recálculo genérico veta a empresa com TXT vigente e reconfirma sob trava. Uma mudança só no JSON fica fora do comparador numérico que publica a Pauta DP. Escrita efetiva em exportada e efeito em produção estão [nao verificado]. `x_brief_c1.md:7` · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415,1867–1879` · `app/ponto/portas/regen_exportada.py:77–90`

**DECIDIDO PELA LEI 7b, PARADA 3(c): CONTINUAR | contestavel.** Os dois achados ainda bloqueiam, e uma volta curta no classificador corrige a origem da divergência usando os carimbos e a saída existentes. `CLAUDE.md:162–178,212–219` · `app/docs/LEIS.md:59–60,97,122`

## Brief c3 — COBPARC-FUROS-LEITOR-PARCIAL

**PAPEL:** construir. **BASE:** cópia da c2 indicada como `5cccd3eddfddbaab014e8c72901c479b877e3670`, identidade Git [nao verificado]. **ARQUIVOS:** `app/folha/causas.py` e `app/folha/tests/test_causas.py`. **Juízes novos:** 0. D1–D8 e G1–G5 seguem como contrato desta volta. `x_brief_c1.md:20–27` · `x_brief_c2.md:20–24` · `app/folha/causas.py:28`

### CENSO FECHADO

leitores:

- `app/folha/causas.py:28` — diagnóstico sobre a grade lavrada.
- `app/escala/services/leitor_celula.py:170,489` — projeção da ata, inclusive carimbos e órfãs.
- `app/ponto/services/lastro.py:150` — referência da contagem de pendências no RED.
- `app/ponto/services/fechamento_lista.py:126` e `app/templates/ponto/_fech_linha.html:29` — JSON, palavra e evidência da lista.
- `app/folha/retrato_folha.py:1173` e `app/ponto/portas/regen_exportada.py:56` — palavra para o Retrato e JSON para o hash.

escritores:

- `app/escala/utils.py:1341–1378` — parcial, período e dispensa na grade.
- `app/ponto/services/cartorio.py:763–809,970–983,2178–2215` — ata, órfãs, pendência e chamada da porta de gravação.
- `app/ponto/portas/celula.py:1374–1395` — persistência da ata.
- `app/folha/causas.py:28,65` — conteúdo de `causa_espelho`.
- `app/ponto/services/fechamento.py:1323–1328,1363–1415` — gravação de `causa_espelho`.
- `app/folha/management/commands/lavrar_retrato_folha.py:77–79` — materialização das linhas do Retrato.

### DECISÕES

1. Preserve o universo de previstos, a contagem por dia com `missing` e a exceção de CADASTRO para `sem_periodo`. Preserve a isenção, `_preve`, a prioridade da régua e a fase lavrada mesmo com zero furos. `app/folha/causas.py:32–63,83–103` · `app/docs/CORTES.md:478`
2. Por `resultado`, publique os fatos da parcial independentemente da causa escolhida. Conte dispensa e pendência pelos respectivos carimbos, inclusive com **zero dispensadas e pendência positiva**. Preserve a evidência de CADASTRO, de zero realizado quando aplicável e de batida lavrada, distinguindo casada de órfã. Uma lâmpada antiga de estado desconhecido continua sem pendência na evidência. `app/folha/causas.py:65–70,105–115,134–149` · `app/escala/services/leitor_celula.py:193–205` · `app/ponto/services/lastro.py:150–162`
3. Faça `adesao_zero`, `dias_trocados` e `falta_real` compartilharem a conta dos furos que sustentam “sem batida”. Exclua dessa conta a parcial com pendência, batida casada ou órfã no próprio dia. Conte o dia uma vez em `dias_furo`, mesmo quando coexistirem os sinais. Em janela mista, outro furo pode sustentar a causa e a evidência deve mostrar quais fatos pertencem à parcial. Preserve a resposta inteira de janela sem parcial. `app/folha/causas.py:53–63,96–149` · `app/ponto/supra_juiz.py:104–111` · `app/docs/LEIS.md:97,102,122` · `x_brief_c1.md:24–26`

### RED

1. **Só pendência, sem dispensa.** Com relógio fixo, grave pela porta do vigia/cartório a parcial com E vencida e apagada e S pendente. Releia a ata persistida e a grade. Exija **1 previsto / 1 furo**, `indeterminado`, evidência de marco apagado e **0 dispensadas / 1 pendente**, com igualdade a `len(lastro.marcos_pendentes(celula))`. No instante inclusivo do teto da S, confirme que o carimbo some e que a segunda ponta apagada continua somando um só dia de furo. O RED deve matar tanto o mutante que exige dispensa para mostrar pendência quanto o que só mostra pendência com zero furos. `x_laudo_c2.md:5,13` · `app/ponto/services/cartorio.py:945–983` · `app/folha/causas.py:105–113`
2. **Órfã no mesmo dia do furo.** Grave pelo cartório a parcial com E apagada, S dispensada e órfã. Releia e afirme os três fatos na ata e na grade, depois **1/1**, `indeterminado`, com evidência da órfã e do marco apagado. Em janela mista, acrescente um dia comum furado sem batida e afirme **2/2**, com apenas esse dia sustentando a frase “sem batida”. Mate o mutante que volta a ignorar a órfã na conta residual. `app/ponto/services/cartorio.py:623–627,773–782,2178–2215` · `app/escala/services/leitor_celula.py:543–554` · `app/folha/causas.py:134–149`
3. **Retornos antes da heurística.** Pela mesma ata com pendência, prove que a régua reconhecida ganha e conserva a evidência. No caso com fase lavrada e zero furos, prove `escala_fase_nao_declarada` com a contagem de pendência. Reexecute as guardas de lâmpada antiga, projeção de chave única, CADASTRO, todos os furos com batida casada, zero realizado e igualdade integral sem parcial. Registre RED por asserção e mutantes que mordem. `app/folha/causas.py:83–115,134–138` · `app/folha/tests/test_causas.py:151–194,212–268` · `app/escala/tests/test_t41_leitor_celula.py:279`

**Limites da volta.** Edite só os dois arquivos declarados. Use a grade, a ata, os juízes e a porta de teste já existentes. A volta fica no diagnóstico mensal, com os dois itens de fila da c1 fora do aceite. Sem alteração em grade, ata, emissão, retenção, ranking, coluna mensal ou TXT. Sem relavrar histórico ou aplicar em competência exportada. Confira o encaixe com a guarda `sem_ata` da outra raia antes do pouso. Suíte com banco, mutantes desta volta e merge com `a73c61dd4` estão [nao verificado]. `x_brief_c1.md:27` · `x_brief_c2.md:24` · `x_laudo_c1.md:10–13` · `app/docs/BACKLOG.md:2527` · `CLAUDE.md:171–178,189–192`

## 13/12 21:41 · sessao fe2f5fb71521 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir em ensaio e confirmar a selecao pela ata no 12x36 elegivel | onde: app/ponto/motor_calculo_v2.py:733

### 1. Apuração e GRAVADO

Os três primeiros pares estão ausentes da publicação financeira observada. Em col992, o `DiaPago` confirma a perda na rubrica de trabalhadas do dia. Em col442 e col820, os gravados têm evidência insuficiente para atribuir a diferença histórica àquele par. É um achado com três ocorrências. A dúvida sobre a preservação do par no caminho elegível bloqueia o aceite da fatia. `x_caso_442.txt:2,6–13` · `x_caso_820.txt:1,5,9–18` · `x_caso_992.txt:2,6–12` · `CLAUDE.md:162–167`

| Caso | Comparação com o GRAVADO |
|---|---|
| **col442 · 19/08** | O juiz fecha `77139/77279`, de **130,318 min**, e `PAR` publica `77280/77594`. `DiaPago` veio vazio. O mensal gravado tem **122,34 h** contra **120,17 h** no devido, diferença de **2,17 h**, próxima da duração ausente. Os realizados são **7.195** e **7.196 min**. A origem dos 2,17 h do mensal gravado fica [nao verificado]. `x_caso_442.txt:2,6–13` |
| **col820 · 03/09** | Falta `90818/90946`, de **151,441 min**. Os **dois** fechados que `APURACAO` conta são `90990/91453` e `91597/91718`. Este último foi julgado em **04/09**, aparece financeiramente em **03/09** e mede **69,011 min**. Há também um aberto. O `DiaPago` gravado traz **12 h**, **660 min realizados** e ajuste zero. O mensal tem **67,20 h** contra **96,40 h** no devido, ambos com **4.319 min realizados**. O gravado não discrimina a contribuição de cada par. `x_caso_820.txt:1,5,9–18` |
| **col992 · 16/10** | Falta `128616/129119`, de **485,156 min**. O segundo par publica **656,342617 min** trabalhados e **359,844933 min** noturnos. Divididos por 60, são exatamente as **10,939044 h** e **5,997416 h** do `DiaPago` motor e oráculo, com os dois ajustes zerados. O mensal é **33,02 h** gravado e **33,03 h** devido. `x_caso_992.txt:2,6–12` |

A sonda histórica chama o fechamento da **competência da empresa** em leitura. O lote de **D−1 a D+1** filtra a **exibição** de `JUIZ` e `PAR`. Um `PAR` passa pelo dia financeiro **ou** por qualquer uma das pontas no lote. Como as duas pontas dos três pares ausentes estão no próprio dia, esses pares passariam pelo filtro mesmo se publicados com outro dia financeiro. A chave por instante exato pode deixar o **ID** ou o casamento com o juiz como `[nao verificado]`, mas a linha `PAR` ainda é emitida. Já `GRAVADO` lê apenas o `DiaPago` do dia e os ajustes da competência, além do mensal. Os juízos `modo=2` de col820 servem à comparação de vínculos e não são a apuração publicada. `x_sonda_casos.py.txt:90–116,192–215,261–279,354–449` · `app/ponto/janelas.py:66–75` · `app/ponto/services/fechamento.py:835–844,965–968` · `x_caso_820.txt:5–7`

### 2. Onde o par cai

O ponto de descarte na cópia é **`_periodos_pelo_marco`**, na seleção pela ata. `MotorBase.calcular_mes` monta o mapa de dias com `_turnos_do_juiz` e chama `montar_periodos`. No 12x36, essa montagem chama `turnos_via_autoridade`, adapta os turnos e passa o trio à seleção pela ata. O adaptador inclui cada fechado com entrada, salvo recusa da ata para a entrada. O cálculo financeiro recebe a lista **depois** da seleção. `app/ponto/motor_calculo_v2.py:557–582,970–997,2596–2609,2739–2746,3033–3042,3839–3847` · `app/ponto/adaptador_motor.py:54–82`

Quando a ata responde com entrada e saída válidas, ambas recuperadas no lote, e `_dentro <= _acesas`, a função mantém apenas os períodos para os quais `_dmap.get(localizar(e), localizar(e).date()) != dia`. Em seguida, acrescenta **um** par, o da ata. A guarda `_dentro` conta batidas **dentro do intervalo desse par**. Um fechado inteiramente anterior fica fora dessa guarda, embora o filtro seguinte possa apagá-lo pelo dia. `app/ponto/motor_calculo_v2.py:619–625,641–665,680–693,708–736`

| Caso | Valor do filtro para a entrada do primeiro par | Guarda de cobertura, se a ata devolveu o segundo par |
|---|---|---|
| **col442** | `19/08 != 19/08` → **falso**. A saída `77279` antecede a entrada `77280` em **23,592 s**. | **2 batidas** dentro de `77280/77594` no anexo. Para passar, `_acesas >= 2`. `x_caso_442.txt:1,4,6,9` |
| **col820** | `03/09 != 03/09` → **falso** para o vínculo publicado **949**. A saída `90946` antecede a entrada `90990` em **61,258 min**. | **3 marcas** no envelope `90990/91453`, incluindo `91211`. Para passar, `_acesas >= 3`. `x_caso_820.txt:3,5,8–12,20` | [nao verificado]
| **col992** | `16/10 != 16/10` → **falso**. A saída `129119` antecede a entrada `129133` em **74,518 s**. | **4 batidas** dentro de `129133/129438`, incluindo `129317/129334` da pausa. Para passar, `_acesas >= 4`. `x_caso_992.txt:1,4,6,8` |

O filtro explica o padrão dos três casos. A passagem por esse ramo em cada apuração fica [nao verificado]. Faltam o trio **antes** da seleção e o retorno efetivo de `periodos_do_dia`, incluindo `_acesas`. `envelope=true` na sonda significa que as duas pontas publicadas casaram com um turno julgado, informação que não identifica o ramo da ata. A cópia tem duas chamadas de pareamento, por isso a lista de `_turnos_do_juiz` também não prova sozinha o conteúdo do trio anterior ao filtro. `x_sonda_casos.py.txt:321–350,419–436` · `app/ponto/motor_calculo_v2.py:501–554,578–579,662–665,970–984`

### 3. Para onde vão os minutos e quem vê

- **Financeiro.** Nas linhas fornecidas, os três pares faltantes não reaparecem em outro dia nem como folga trabalhada. O segundo fechado de col820 contado em 03/09 tem **outras pontas**. O O85 soma apenas dias com batida **sem cobertura de fatia**. Os três dias têm vínculo e par publicado. O crédito parcial de turno aberto é outro ramo, e os anexos não mostram crédito das pontas faltantes por ele. O caso col992 fecha a conferência com a linha diária e os ajustes zerados. Crédito histórico fora dos registros fornecidos fica [nao verificado]. `x_caso_442.txt:4,6–13` · `x_caso_820.txt:1,3,5,9–18` · `x_caso_992.txt:2,4,6–12` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/services/fechamento.py:1004–1009,1039–1055` · `app/ponto/motor_calculo_v2.py:2799–2857`
- **Realizado e espelho.** O juiz pode contar o par no realizado de ponto, e o espelho tem essa leitura. O `minutos_realizados` do fechamento vem da grade e é limitado ao previsto do próprio dia. Assim, ver as marcas, ver o realizado ou ver **660/660** no `DiaPago` não confirma crédito em `horas_trabalhadas`. A tela efetivamente exibida à pessoa fica [nao verificado]. `app/ponto/turnos.py:690–754` · `app/ponto/services/espelho.py:659,683–684,787,827–837` · `app/ponto/services/fechamento.py:1305–1310` · `app/ponto/services/dia_pago.py:202,399–436`
- **Admin, Gestão e DP.** A lista C9 da cópia lê o sinal de **separação pelo teto**. Os juízos dos três casos trazem essa lista vazia. O C12 lê `dias_cadastro_x_realidade`, e a Gestão lê as pontas mostradas pelo espelho. Nenhum desses leitores compara os pares julgados com os pares publicados. As **12 anomalias** de col820 são um total, sem atribuição ao par. O `nao` de **1 min** de col992 é uma decisão do dia e não comprova tratamento dos **485 min**. O v6 prevê aviso histórico ao DP, mas envio, ciência da pessoa e pendência específica pelo par perdido ficam [nao verificado]. `app/ponto/services/teto_na_lista.py:39–68` · `app/escala/services/cadastro_realidade.py:430–467` · `app/ponto/services/espelho.py:727–755` · `app/ponto/services/he_pendente_lavrado.py:96–115` · `x_caso_442.txt:6,11–12` · `x_caso_820.txt:5,16–17` · `x_caso_992.txt:6,10–11` · `x_contrato_v6.md:114–116`

### 4. V6, volta 2 e limite do aval

**Cura ainda sem prova.** Os transpostos repetem a ausência em **11, 11 e 12**, com `versao_he` sem medida. Na cópia, `Motor12x36.calcular_periodo` ainda desconta o previsto **por par** e `cartorio.versao_para` tem a assinatura sem `assunto='he'`. Os transpostos demonstram a falha observada, sem atestar a execução da candidata da volta 2. `x_caso_442.txt:14,19–23` · `x_caso_820.txt:19,24–34` · `x_caso_992.txt:13,18–22` · `app/ponto/motor_calculo_v2.py:3141–3165` · `app/ponto/services/cartorio.py:162–164,284–301`

**Cabe provar a preservação do par no recorte escrito.** A volta 2 remete ao **§1a**, que exige transportar o mesmo par, dia, pausa e C9, e conservar a identidade recebida quando a ata participa. **P9** e o **item 17** cobram identidade e rubricas pela porta real. O **§4b** já traz esses transpostos, com o resultado combinado em aberto. HE por jornada soma os pares que chegaram ao cálculo. O **item 18** trata da publicação de C9 acima do teto. Nenhum desses dois mecanismos recupera um par já removido na montagem. `x_contrato_v6.md:48–52,78,130,160–177,259–260,285`

O RED da volta 2 cabe na **classe exata `Motor12x36ComEscala`, ciclo `12x36`, desde a competência 11**. Se ele confirmar perda de um par que o veredito elegível mandava transportar, o próprio §1a dá o enquadramento. Se a solução exigir decidir uma preferência nova entre ata e juiz ou criar seleção geral de envelope e fragmento, essa decisão exige corte próprio. A fatia 2 já tem destino específico, **lei de 23/11 e C9 do Partido e do Comercial**. O acervo exportado ou pago segue o veto do aval. `x_contrato_v6.md:9–12,18–19,28–38,51–52,78` · `x_aval.txt:2–4` · `x_aval_b_2005.txt:1` · `CLAUDE.md:165–168`

### 5. Lei escrita

A **L-084** diz expressamente que, quando **as duas pontas** ficam a mais de 3 h dos marcos, o cadastro não descreve aquele horário e **as horas trabalhadas contam normalmente**. Medindo o primeiro par sozinho contra a janela noturna do dia julgado, as distâncias de entrada e saída são **134,50 / 724,18 min** em col442, **297,46 / 866,02 min** em col820 e **487,21 / 722,06 min** em col992. A condição isolada dá **falso, verdadeiro, verdadeiro**. Na leitura pelas pontas **do dia inteiro**, a última saída fica a menos de 5 min de `hf` nos três casos. A condição do dia dá **falso** nos três. A L-084 responde ao corte por horário, e o código chega a essa pergunta depois de montar os períodos. `app/docs/LEIS.md:118` · `app/ponto/janela_he.py:41–63` · `app/ponto/motor_calculo_v2.py:1737–1790,2184–2202,2739–2746` · `x_caso_442.txt:4,6` · `x_caso_820.txt:3,5` · `x_caso_992.txt:4,6`

A regra exata de **qual par prevalece quando a ata reconhece um envelope e o juiz fecha outro par disjunto no mesmo dia** fica [nao verificado]. A **L-087** dá à ata o papel das marcas e à `Batida` o instante. O **R1-A-i** manda filtrar pelo dia da jornada e protege o parcial da véspera. A **L-085** atribui o dia, a **L-132** decide a troca confirmada de vínculo e a **L-115** decide a saída posicional após pausa fechada. A **L-097** e o aval de **23/11** disciplinam pontas, separador e teto, e a **HE-12X36-1212-1530** disciplina o consumo do previsto. A **L-095** exige uma lavra financeira comum aos leitores. Essas linhas dão critérios de interpretação, classificação e publicação, sem autorizar expressamente apagar o primeiro fechado porque o segundo casou com a ata. `app/docs/LEIS.md:115,117–121,155,158` · `app/docs/PROMPTS.md:1491,2852,3668,3837–3841`

### 6. Sonda de leitura

O bloco chama o fechamento real e observa seus motores, inclusive a passada O85 quando usada. Conta por motor uma pessoa uma vez e um dia por pessoa. Compara as duas pontas exatas contra **todos** os períodos publicados da pessoa na competência, inclusive folgas e períodos com outro dia financeiro. `minutos_brutos` mede a duração dos pares ausentes por identidade. O campo `pares_retirados_na_selecao_da_ata` confirma quais apareceram no trio de entrada e desapareceram na seleção. A medida é de ausência do **par** e, sozinha, não calcula diferença líquida de folha em casos de fusão ou crédito parcial. Execução no banco de ensaio [nao verificado]. `app/ponto/models.py:106–110` · `app/ponto/services/fechamento.py:330–333,411–418,505–567,627–655,1039–1055` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/motor_calculo_v2.py:733–736,2799–2857`

A invocação é `bin/sonda_leitura.sh --sombra <arquivo.py>`. O Python só imprime os agregados e o marcador. O próprio wrapper exige um arquivo de entrada, faz uma cópia temporária e grava a trilha de execução. Se “sem salvar nada” incluir a trilha do wrapper, a porta atual é incompatível com essa exigência. `bin/sonda_leitura.sh:62–86,216–240,245–251`

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.motor_calculo_v2 import (
    MotorBase, MotorComercial, MotorTurnoPartido, _periodos_pelo_marco, localizar,
)
from ponto.services.fechamento import (
    apurar_por_fatia, recalcular_fechamento_mes, universo_da_competencia,
)

ANO = 2026
CODIGOS_MOTOR = {
    cls.calcular_mes.__code__
    for cls in (MotorBase, MotorComercial, MotorTurnoPartido)
}


def chave(entrada, saida):
    return localizar(entrada), localizar(saida)


def medir_pessoa(empresa, mes, pessoa, agora):
    passagens = []
    descartes = defaultdict(set)

    def observar(frame, evento, retorno):
        if evento != "return" or retorno is None:
            return
        codigo = frame.f_code
        if codigo is _periodos_pelo_marco.__code__:
            motor = frame.f_locals["motor"]
            antes = frame.f_locals["trio"][0]
            descartes[motor].update(
                {chave(e, s) for e, s in antes if s is not None}
                - {chave(e, s) for e, s in retorno[0] if s is not None}
            )
        if codigo not in CODIGOS_MOTOR or frame.f_back is None:
            return
        pai = frame.f_back
        if pai.f_code is apurar_por_fatia.__code__:
            dias = pai.f_locals["_dias_da_fatia"]
            orfa = False
        elif pai.f_code is recalcular_fechamento_mes.__code__:
            dias = pai.f_locals["_alvo"]
            orfa = True
        else:
            return
        motor = frame.f_locals["self"]
        passagens.append((
            motor, frozenset(dias), orfa, retorno, tuple(motor._turnos_juiz_calc),
        ))

    perfil_anterior = sys.getprofile()
    try:
        sys.setprofile(observar)
        leitura = recalcular_fechamento_mes(
            mes, ANO, empresa_id=empresa, colaborador_ids=[pessoa],
            somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True,
            propagar_falha=True, agora=agora,
        )
    finally:
        sys.setprofile(perfil_anterior)
    if pessoa not in leitura:
        raise LookupError("fechamento_sem_resposta")

    publicados = set() [nao verificado]
    julgados = defaultdict(dict)
    for motor, dias, orfa, resultado, turnos in passagens:
        por_par = julgados[type(motor).__name__]
        for p in periodos_do_resultado(resultado):
            if p.entrada is not None and p.saida is not None and not p.turno_aberto:
                par = chave(p.entrada, p.saida)
                if not orfa or par[0].date() in dias:
                    publicados.add(par) [nao verificado]
        for t in turnos:
            if t.data_turno in dias and t.entrada is not None and t.saida is not None and not t.aberto:
                par = chave(t.entrada.timestamp, t.saida.timestamp)
                k = (t.data_turno, par)
                por_par[k] = por_par.get(k, False) or par in descartes[motor]

    saida = {}
    for nome_motor, pares in julgados.items():
        ausentes = {k: pela_ata for k, pela_ata in pares.items() if k[1] not in publicados} [nao verificado]
        pontas_ausentes = {par for _, par in ausentes}
        saida[nome_motor] = {
            "pessoas": int(bool(ausentes)),
            "dias_pessoa": len({dia for dia, _ in ausentes}),
            "minutos_brutos": sum((s - e).total_seconds() / 60 for e, s in pontas_ausentes),
            "pares_retirados_na_selecao_da_ata": sum(ausentes.values()),
        }
    return saida


nivel = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("fora_do_banco_de_ensaio")
        agora = timezone.now()
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        for empresa in empresas:
            for mes in (10, 11, 12):
                pessoas = list(universo_da_competencia(mes, ANO, empresa).order_by("pk")
                               .values_list("pk", flat=True))
                totais = defaultdict(Counter)
                erros = 0
                for pessoa in pessoas:
                    try:
                        with transaction.atomic(), redirect_stdout(StringIO()), redirect_stderr(StringIO()):
                            medido = medir_pessoa(empresa, mes, pessoa, agora)
                    except Exception:
                        erros += 1
                        continue
                    for motor, medidas in medido.items():
                        totais[motor].update(medidas)
                for medidas in totais.values():
                    medidas["minutos_brutos"] = round(medidas["minutos_brutos"], 3)
                print(json.dumps({
                    "empresa": empresa, "competencia": f"{ANO}-{mes:02d}",
                    "pessoas_no_universo": len(pessoas), "erros": erros, "motores": totais,
                }, sort_keys=True))
        transaction.set_rollback(True)
finally:
    logging.disable(nivel)
print("SONDA_COMPLETA")
```

## 13/12 21:37 · sessao 0561a94beb53 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir o diagnóstico da parcial com pendência ou órfã | onde: app/folha/causas.py:96

**BLOQUEIA**

1. **G1 incompleto.** Reproduzi pela lavra e pela leitura da ata uma parcial com entrada vencida e apagada e saída pendente. O juiz devolve **1 pendente**. O JSON devolve **1 previsto, 1 furo**, `adesao_zero`, e omite a pendência. O carimbo chega à grade, mas a evidência só o lê no ramo de zero realizado **e** zero furos. Também some quando a fase ganha com `1/0`. `app/ponto/services/cartorio.py:970` · `app/ponto/services/lastro.py:150` · `app/escala/services/leitor_celula.py:203` · `app/folha/causas.py:96–113`
2. **A parcial com órfã pode virar “sem batida”.** Reproduzi uma parcial com entrada apagada, saída dispensada e órfã lavrada às 09:32. Sai **1/1**, `falta_real`, com “1 de 1 dia(s) previsto(s) sem batida”. A órfã barra `adesao_zero`, mas o retorno final ignora a batida que a ata registrou. A lista mostra **falta**. `app/ponto/services/cartorio.py:777–780` · `app/folha/causas.py:61,97,134–149` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:122`

**Conferência**

- **Contagem e origem.** Após a isenção entram `trabalho` e parcial carimbada pelo juiz existente. Cada dia com `missing` soma um furo. Dispensa e pendência somam zero. `sem_periodo` soma só previsto e vai à evidência de CADASTRO. Batida casada conserva o furo e o retira da inferência de falta. O cartório usa o teto inclusivo e decide emissão pelo fato novo. A grade escreve período, dispensa e fase. A ata lavra a lâmpada, o leitor projeta `hora_prevista`, `acesa_lavrada` e células. Ata agregada sem carimbo conserva `missing` anônimo e a ausência fica fora. Os imports reutilizam os juízes sem ciclo novo identificado. `app/chamados/juizes.py:494` · `app/folha/causas.py:32–70,134` · `app/escala/utils.py:1353–1377,1951` · `app/ponto/services/cartorio.py:424,763,945,2076` · `app/escala/services/leitor_celula.py:170–234,549–567`
- **Legado e fase.** Comparei 50 mil entradas sem parcial com a lógica da main reconstruída do diff. Causa, contagens e evidência coincidiram. Sem parcial, adesão e fase continuam após previsão e régua, restritas a janelas com furo. Os retornos de grade ausente/isenta, sem previsão, régua, órfãs, zero realizado, sem furo, troca e falta coincidiram. A fase com `1/0` chegou ao diagnóstico mesmo com dispensa e pendência. `x_diff.txt:1` · `app/folha/causas.py:32–149`
- **Leitores e efeitos.** A lista mensal e o lote exibem a causa e o tooltip, inclusive **fase não declarada** com zero furos. O Retrato, PDF e Raio-X só refletem a palavra como tipo **Escala** em linha já retida por `furo_espelho`. O hash mensal lê o JSON inteiro, inclusive os dois contadores. Espelho, PDF e API usam campos projetados, e as comparações integrais encontradas são testes. Pelo código, minutos, valores, status, coluna mensal, ranking e linhas do TXT seguem suas fontes próprias. `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_lote.html:8` · `app/templates/ponto/_fech_linha.html:29–31` · `app/folha/retrato_folha.py:276,416–427,1173,1254` · `app/folha/views_retrato.py:260,394,520` · `app/ponto/portas/regen_exportada.py:56–73` · `app/escala/utils.py:1178–1208` · `app/api/views.py:1296` · `app/relatorios/pdf_espelho.py:178` · `app/escala/tests/test_t41_leitor_celula.py:287` · `app/ponto/services/fechamento.py:1309–1331` · `app/escala/services/furos_diarios.py:178` · `app/folha/export.py:828–845,1448`
- **RED e mutantes.** Em memória, 33 testes passaram, o RED c2 deu quatro falhas de asserção e os 20 mutantes morreram pelos efeitos esperados. O nº 13 refeito passou em `git apply --check`. Sobreviveu um mutante adicional que suprime a evidência quando há **só pendência**, pois as asserções de pendência também usam uma dispensa. Suíte com banco, merge com `a73c61dd4` e efeito em produção **[nao verificado]**. `x_red.txt:1–7` · `app/folha/causas.py:99–112` · `app/folha/tests/test_causas.py:157–170,212–269,373–393` · `app/docs/RELATO-ARQUIVO.md:45894`

**FILA** — Dois itens já registrados. `x_laudo_c1.md:10–13`

## 13/12 21:36 · sessao 95811b41e898 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: SEGUIR COMO ESTA | onde: app/colaboradores/views.py:349

1. **Sim.** A c3 lê o vínculo antes da gravação nas quatro portas. Se a leitura falhar, posto e histórico ficam intactos. Na transferência, a montagem do aviso depois da gravação só usa dados já carregados. `app/colaboradores/views.py:350`, `app/colaboradores/views.py:694`, `app/colaboradores/views.py:722`, `app/colaboradores/views.py:1498`, `app/colaboradores/views.py:1523`, `app/colaboradores/services/aviso_posto.py:12`

2. **Ausência de produtor demonstrada nas portas da cópia.** O SaaS herda `USE_TZ=True` e `America/Sao_Paulo` fixos. A busca por ativação de fuso por usuário, empresa, middleware ou configuração de banco ficou sem caminho de produção. A falha do relógio foi injetada com dublê e segue para a fila pela emenda. Ambiente implantado [nao verificado]. `app/config/wsgi.py:14`, `app/config/settings/base.py:54`, `app/config/settings/base.py:94`, `app/config/settings/saas.py:10`, `app/config/settings/saas.py:67`, `x_laudo_c3.md:5`, `CLAUDE.md:165`

3. **O carregador pode falhar em consultas reais de célula e escala.** A main fazia a troca sem essas consultas. A captura ampla de `vincular_posto` cobria a busca do destino e a gravação. A de `transferir_posto` tratava `DesligadoSemReadmissao`. Na c3, a falha do leitor dá toast genérico no vínculo HTMX, toast `Falha ao vincular/desvincular: HTTP 500` no painel por `fetch` e página 500 no POST comum. As quatro portas deixam posto e histórico intactos, assim como a empresa na transferência. Ocorrência real [nao verificado]. `app/escala/alimentacao.py:367`, `x_brief_c3.md:21`, `app/colaboradores/views.py:368`, `app/colaboradores/views.py:1498`, `app/colaboradores/views.py:1517`, `app/templates/core/_dialogo.html:61`, `app/templates/colaboradores/postos.html:97`, `app/templates/colaboradores/postos.html:131`

4. **Item 4 fica na fila.** O E5 exige teste sem HTMX para inclusão e retirada. A transferência da tela usa POST comum e recebe o aviso na confirmação. A asserção do aviso na transferência cobre só HTMX. Brief original c1 [nao verificado]. `x_brief_c3.md:25`, `app/templates/colaboradores/editar.html:216`, `app/colaboradores/views.py:1523`, `app/core/respostas.py:164`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:162`

**DECIDIDO PELA LEI 7b: SEGUIR COMO ESTÁ**, com os achados na fila e o pouso sujeito aos demais portões. `CLAUDE.md:162`, `CLAUDE.md:166`, `CLAUDE.md:170`, `CLAUDE.md:212` [nao verificado]

## 13/12 21:32 · sessao a28c325334ec · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: preservar a resposta de erro do relógio em vincular_posto | onde: app/colaboradores/views.py:349

**BLOQUEIA**

- **Criado pela c3.** Em `vincular_posto`, injetei falha em `localdate()` com duplos, nos dois modos. Na main e na c2, o erro caía na resposta da porta e o `atomic` desfazia a escrita. Na c3, a exceção escapa antes da escrita. Posto e histórico ficam intactos, mas a pessoa perde a mensagem específica e recebe o erro genérico do servidor. Ocorrência em produção [nao verificado]. Destino inválido preserva o 200 com a linha relida e toast de erro em HTMX, e o 302 com mensagem fora dele. `x_diff_obra.txt`, `app/colaboradores/views.py:343`, `app/colaboradores/views.py:368`, `app/core/respostas.py:164`, `app/templates/core/_dialogo.html:61`

**E1–E5**

- **E1 ✓** Nas quatro portas, o carregador roda após as recusas de entrada e permissão da escrita, antes do `atomic`. Se falhar, propaga com posto e histórico intactos. Em HTMX a tela mostra erro genérico, no `fetch` mostra `Falha ao vincular/desvincular: HTTP 500`, e no POST comum segue a página de erro. `app/colaboradores/views.py:349`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:721`, `app/colaboradores/views.py:1497`, `app/templates/core/_dialogo.html:61`, `app/templates/colaboradores/postos.html:102`, `app/templates/colaboradores/postos.html:131`
- **E2 ✓** Os nomes usados no aviso estão carregados antes da escrita. A retirada usa `None`. O formatador só compara IDs e monta texto. `app/colaboradores/services/aviso_posto.py:4`, `app/colaboradores/views.py:351`, `app/colaboradores/views.py:695`, `app/colaboradores/views.py:732`, `app/colaboradores/views.py:1499`
- **E3 ✓** O carregador usa o PK do colaborador, a célula do dia e os vínculos candidatos. Lê o posto pelo FK do vínculo. A escala grava esse FK ao criar ou reaproveitar o vínculo, e a geração grava o dia e a geradora na célula. Escala e feriado usam esse vínculo. `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:328`, `app/escala/alimentacao.py:362`, `app/colaboradores/services/vinculo.py:277`, `app/ponto/portas/celula.py:341`, `app/core/feriados.py:124`
- **E4 parcial.** Uma `localdate()` por porta seleciona o dia da escala. Só `vincular_posto` reutiliza o valor como data do evento no histórico. Inclusão, retirada e transferência mantêm `date.today()`, que pode dar outro dia. O painel de vínculo exibe a data do evento. A resposta à falha do relógio é o bloqueio acima. `app/colaboradores/views.py:349`, `app/colaboradores/views.py:366`, `app/colaboradores/views.py:701`, `app/colaboradores/views.py:728`, `app/colaboradores/views.py:1512`, `app/templates/colaboradores/partials/painel_vinculo.html:60`
- **E5 ✓ no código.** Há testes das quatro falhas, da ordem e do relógio congelado, e dos dois POSTs sem HTMX. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:25`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:173`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:206`

As quatro portas escrevem o posto do cadastro e o histórico. A retirada zera o primeiro e registra o posto retirado. Só a transferência altera também a empresa. A linha e o painel leem o cadastro. Frente à main, o aviso acrescenta **2–3 consultas** antes de gravar. As permissões por ação, os filtros existentes e o escopo por tenant seguem iguais. O texto pode citar outro CNPJ do mesmo tenant. O painel mantém o fragmento e ganha alerta escapado por `format_html` no `fetch`. Em HTMX, o aviso vai em JSON e aparece via `textContent`. `app/colaboradores/views.py:357`, `app/colaboradores/views.py:638`, `app/colaboradores/views.py:696`, `app/colaboradores/views.py:723`, `app/colaboradores/views.py:1501`, `app/escala/alimentacao.py:301`, `app/colaboradores/mixins.py:322`, `app/config/settings/saas.py:68`, `app/core/respostas.py:182`, `app/templates/core/_dialogo.html:37`

**FILA**

1. **Preexistente.** Após gravar, `vincular_posto` HTMX ainda pode falhar nas consultas de escala, geo ou na renderização. Inclusão e retirada ainda podem falhar ao reconsultar e renderizar o painel. A escrita fica feita e a pessoa vê erro genérico. O painel também mantém seu redirect ou 404 por permissão. Vínculo comum e transferência seguem para a confirmação, 302 no POST comum e 204 com toast na transferência HTMX. Uma falha nessa resposta também ocorre após a escrita. `app/colaboradores/views.py:393`, `app/colaboradores/views.py:640`, `app/colaboradores/views.py:707`, `app/colaboradores/views.py:732`, `app/colaboradores/views.py:1527`, `app/core/respostas.py:159`
2. **Preexistente.** A confirmação comum já podia aparecer no corpo e no toast. O aviso acompanha ambos. `app/templates/base.html:334`, `app/templates/colaboradores/vincular.html:97`, `app/templates/colaboradores/editar.html:17`
3. **Preexistente.** Salvamentos integrais podem recolocar um posto antigo numa edição, desligamento ou reativação concorrente. `app/colaboradores/views.py:1448`, `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/desligamento.py:285`, `app/colaboradores/services/colaborador.py:152`
4. **Lacuna dos testes da obra.** A transferência poderia montar o aviso só em HTMX e passar. A tela usa POST comum, e a confirmação com aviso é testada só em HTMX. O RED relata 15 testes, mas a classe na cópia tem 13 métodos de teste. A composição da execução [nao verificado]. `app/templates/colaboradores/editar.html:216`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:162`, `x_red.txt:1`

O RED é coerente com a leitura do código. Na main faltam aviso e chamada ao leitor. Na c2 as nove falhas são de ordem ou estado já gravado. Os mutantes E1–E5 atingem, respectivamente, leitura tardia, nome tardio, fonte errada, segunda leitura da data e aviso ausente no `fetch`. E3, a data isolada de E4 e o `fetch` de E5 já funcionavam na c2. Os cinco patches passaram em `git apply --check`. Reexecução HTTP, asserções completas do RED, navegador e produção [nao verificado]. `x_red.txt:2`, `x_red.txt:22`, `x_red.txt:35`, `x_red.txt:39`, `x_red.txt:41`, `x_red.txt:53`, `x_red.txt:55`

## 13/12 21:30 · sessao c675240f2630 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: conferir na sonda v6 o crédito do aberto, o fecho C9 e os membros do grupo de HE | onde: x_caso_599.txt:19,22–23; x_caso_788.txt:21,27; x_caso_992.txt:18,20–21

Li até a última linha dos três anexos colados, contando cada registro JSON como uma linha: **25** em `x_caso_599.txt:1–25`, **29** em `x_caso_788.txt:1–29` e **23** em `x_caso_992.txt:1–23`. Todos terminam em `DECISAO` no destino. `GRAVADO` e `DEVIDO` só aparecem na origem. `x_caso_599.txt:2,13,25` · `x_caso_788.txt:2,15,29` · `x_caso_992.txt:2,12,23`

As contas abaixo estão em **minutos**. O teto C9 mede o vão bruto entre entrada e saída contra os marcos externos do **dia julgado**, mais 4 h. Até 26 h, ultrapassar o teto diário sinaliza o par fechado e zera a HE automática enquanto pendente. A HE do 12x36 consome o previsto e a faixa de 120 uma vez por jornada. `B` é a contribuição calculada `T − HE50 − HE100` nos trechos creditados sem dobra. O saldo da apuração é outro campo. As três réguas transpostas informam fator **1** e ausência de prorrogação após as 05h. A `versao_he` efetivamente executada fica `[nao verificado]` em `REGUA`. `app/ponto/turnos.py:73–89,389–390` · `app/docs/PROMPTS.md:2852,3619,3635,3841` · `app/ponto/motor_calculo_v2.py:3147–3166` · `x_gabarito_e_limites_do_motor.md:7` · `x_caso_599.txt:20,24` · `x_caso_788.txt:22,28` · `x_caso_992.txt:19,22`

## 4b · Linhas corrigidas da competência 12

### col599 · 18/12

- **Juiz e C9.** Publica `128637→129010` fechado e `129054→∅` aberto, ambos em **18/12**, no vínculo **932**. O vão entre eles é `18:04:33.384561 − 17:04:25.902348 = 60,1247`. O trecho aproveitável do aberto pertence à mesma jornada de 18/12. `129272`, às `23:42:16.755918`, está dentro do segundo turno como marca interna, sem papel de saída. O fechado mede **335,7264**. Mesmo tomando a marca interna como fim do trecho parcial, o segundo trecho mede **337,7229** e o envelope inteiro **733,5740**, abaixo de `720 + 240 = 960`. C9 ausente pela geometria. `x_caso_599.txt:15,17,19` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:73–89,592–606`
- **Pela regra, com o recorte de entrada às 19h.** O primeiro trecho dá **335,7264**. O crédito parcial do segundo vai de `19:00` a `23:42:16.755918`, ou **282,2793**, após retirar **55,4436** da entrada. Logo `T = 335,7264 + 282,2793 = 618,0057`, **HE50/100 = 0/0** frente a **660**, `N = 23:42:16.755918 − 22:00 = 102,2793/102,2793` e `B = 618,0057`. Se a janela elegível admitir a entrada integral e os dois trechos compuserem a base, a conta passa a `T = 673,4493`, **HE50/100 = 13,4493/0** e `B = 660`, com o mesmo noturno. Essa é a condição da conta antiga de 4b. `x_caso_599.txt:15,17,19–20,23,25` · `app/docs/LEIS.md:85–86,117–119` · `app/ponto/motor_calculo_v2.py:2783–2789,2826–2854,3147–3166`
- **Sonda de hoje.** Publica **335,7264 + 282,2793** de T e **0/0** de HE, mas **0/0** de noturno. A diferença demonstrável é **102,2793** de noturno de relógio e legal no trecho creditado do aberto. O ramo de crédito parcial da cópia transporta T, recorte e base, e deixa o noturno fora dessa publicação. O banco por par e o grupo efetivo da v6 ficam `[nao verificado]`. Faltam `particao`, `fim_base` e `banco` em `PAR`, `membros` em `GRUPO` e o motivo pelo qual `129272` ficou interna em `JUIZ`. `x_caso_599.txt:19,21–25` · `app/ponto/motor_calculo_v2.py:2833–2857`

### col788 · 01 a 03/12

- **Juiz e vãos.** Hoje publica `114128→∅` em **01/12**, `114223→∅` e `∅→115065` em **02/12**, e `115160→115166` e `115181→116019` em **03/12**, todos no vínculo **1301**. Entre as duas primeiras entradas decorrem **392,6390**, com a saída de 01/12 `[nao verificado]`. Entre `115065` e `115160` são **349,6144**, acima do separador de pausa de **180**. Entre os fechados de 03/12 são **74,0229**. O juiz mantém dois turnos nesse dia e não registra pausa entre eles. A composição do grupo financeiro fica `[nao verificado]` em `GRUPO`. A herança financeira de até 6 h da cópia torna necessário conferir o dia também em `PAR` depois do novo fecho de 02/12. `x_caso_788.txt:17–21,23–27` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:2852` · `app/ponto/motor_calculo_v2.py:2660–2707`
- **02/12 pela regra.** `114223→115065` é o par que deve fechar com **C9**, mantendo a pausa `114245→114417`. O vão é `21:59:13.789 − 05:17:43.921 = 1.001,4978`, acima de `480 + 240 = 720` e abaixo de `1.560`. HE automática **0/0**. Sem recorte de entrada, `T = 1.001,4978 − 113,8636 = 887,6343`, `N = 0/0` e `B = 887,6343`. Se a janela aplicar o marco de **14:00**, a pausa fica toda antes do início creditado e `T = 21:59:13.789 − 14:00 = 479,2298`, `N = 0/0` e `B = 479,2298`. O valor efetivo fica `[nao verificado]`. Faltam a vigência e os limites da janela em `REGUA`, a decisão aplicada e a entrada efetiva em `PAR`, e o par fechado sinalizado em `JUIZ`. Hoje a sonda separa as pontas e publica só **53,5743** pelo trecho `05:17:43.921→06:11:18.380`, com **HE 0/0** e **N 0/0**. `x_caso_788.txt:17,19,21–23,28–29` · `app/docs/PROMPTS.md:2852,3619,3635` · `app/docs/LEIS.md:117` · `app/ponto/janela_he.py:107–136`
- **03/12 pela regra.** Os pares medem **57,4258** e **1.018,0106**. A célula julgada é de folga, sem `hi/hf`. O teto aplicável nesse dia é **1.560**, portanto nenhum dos dois é C9. Aplicar o teto de **720** do dia anterior ao par longo foi o erro da linha antiga. A geometria dá `T = 57,4258 + 1.018,0106 = 1.075,4363` e `N = 57,4258 + 58,3035 = 115,7292/115,7292` antes da classificação da folga. Com folga de escala certa, janela ativa e sem autorização, **T, HE50/100, N e B são zero**. Se o dia ficar fora desse bloqueio por escala incerta, os trechos integrais dão **T e B de 1.075,4363**, **HE50/100 de 0/0** e **N de 115,7292/115,7292**, mantendo o dia de folga julgado e a régua dada. Hoje a sonda publica o cenário zerado, com **57,4258** e **1.018,0106** em `fora_janela`. Para fechar pela regra faltam `escala_certa`, dia financeiro e partição em `PAR`, vigência da janela em `REGUA` e membros em `GRUPO`. `x_caso_788.txt:17,20–22,25–29` · `app/ponto/turnos.py:73–89,389–390` · `app/ponto/motor_calculo_v2.py:1594–1663,3147–3155` · `app/escala/services/escala_certa.py:22–51`

### col992 · 18/12

- **Juiz e C9.** Publica `128616→129119` e `129133→129438`, ambos no dia julgado **18/12**, vínculo **1428**. O segundo termina em **19/12** e contém a pausa `129317→129334`. O vão entre os pares é `18:59:11.078 − 18:57:56.560 = 1,2420`. Pela regra, são dois pares da mesma jornada para consumir o previsto uma vez. Medem **485,1560** e **717,3131** brutos, ambos abaixo de `720 + 240 = 960`. Os **1.203,7110** da linha antiga medem da primeira entrada à última saída. Esse envelope não é um par publicado. `x_caso_992.txt:14,16,18,21` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:2852,3841` · `app/ponto/turnos.py:73–89`
- **Pela regra, com os dois pares creditados e entrada do segundo às 19h.** No primeiro, as duas pontas estão longe dos marcos, então vale o trecho integral pela L-084: **485,1560**. No segundo, `717,3131 − 60,1551 de pausa − 0,8154 de entrada = 656,3426`. A pausa julgada já cobre os **60** declarados, logo o limite é **660**. `T = 1.141,4986`; `1.141,4986 − 660 = 481,4986`, daí **HE50/100 = 120/361,4986** e `B = 660`. A pausa inteira cai no noturno: `N = (05:00 − 22:00) − 60,1551 = 359,8449/359,8449`. Sem o recorte de entrada, `T = 1.142,3140` e **HE50/100 = 120/362,3140**, com N e B iguais. `x_caso_992.txt:14,16,18–19,23` · `app/docs/LEIS.md:79–86,117–119` · `app/ponto/motor_calculo_v2.py:1760–1814,2018–2056,3147–3166`
- **Sonda de hoje.** Publica só `129133→129438` em `PAR`, com **T 656,3426**, **HE 0/0**, **N 359,8449/359,8449** e **0,8154** fora da janela. Se o crédito financeiro ficar restrito a esse par, a própria regra por jornada dá **HE 0/0** e `B = 656,3426` para ele. A diferença frente ao gabarito com os dois pares começa nos **485,1560** do primeiro, que o juiz fecha e `PAR` não publica. O motivo da exclusão fica `[nao verificado]`. Faltam o resultado da seleção, a partição e o banco por par em `PAR`, e os membros em `GRUPO`. A cópia tem um ramo que substitui os períodos de um dia pelo período reconhecido pela ata, mas o anexo não identifica se esse foi o ramo usado aqui. `x_caso_992.txt:18–23` · `app/ponto/motor_calculo_v2.py:557–579,723–740`

## 4a · Linhas históricas

| Linha | Redação corrigida |
|---|---|
| **10 · col599 · 16/10** | Confirma a linha anterior. Dois fechados `128637→129010` e `129054→129272`, vão **60,1247**. Pelas marcas, `T = 335,7264 + 337,7229 = 673,4493`. Na regra antiga, **HE 0/0** por par frente a **660**, `N = 102,2793/102,2793` e `B = 673,4493` calculado. O `DiaPago` `oraculo` traz **0,224154 h** de HE50 e o `motor` traz zero. `x_caso_599.txt:1–2,4,6–9,11–13` |
| **10 · col788 · 29/09 a 01/10** | Em **29/09**, `114128→∅`. Em **30/09**, `114223→∅` e `∅→115065`, separados pelo teto, com **zero fechados no dia** e `T = 53,5743` de crédito parcial, **HE 0/0**, **N 0/0**. Em **01/10**, os dois fechados são `115160→115166` e `115181→116019`, com vão **74,0229**, `T = 1.075,4363`, **HE 0/0** nas linhas `PAR`, `N = 115,7292/115,7292` e `B = 1.075,4363` pela conta dos dois trechos publicados. O `DiaPago` de **30/09** tem **0,892905 h** de T. A linha anterior atribuía a 30/09 os fechados de 01/10 e lançava **120/418,0106** de HE onde os `PAR` publicam zero. `x_caso_788.txt:1–2,4–13` | [nao verificado]
| **10 · col992 · 16/10** | O juiz publica `128616→129119` e `129133→129438` em **16/10**, com vão **1,2420**. Só o segundo aparece financeiramente. Seus **60,9704** a menos que o bruto são **60,1551** de pausa e **0,8154** de recorte. `T = 656,3426`, **HE 0/0**, `N = 359,8449/359,8449` e `B = 656,3426` calculado para esse par. O primeiro mede **485,1560** pelas marcas. Seu crédito e o motivo da ausência ficam `[nao verificado]` em `PAR`. A decisão `nao` é da origem. O `DiaPago` motor mostra **10,939044 h** de T e **5,997416 h** de noturno. `x_caso_992.txt:1–2,4,6–11` |

Os três `APURACAO` transpostos publicam `saldo_banco_motor_h = 0`. A contribuição efetivamente publicada por par fica `[nao verificado]`, pois `banco` está sem medida em `PAR` e os membros estão sem medida em `GRUPO`. `x_caso_599.txt:21–24` · `x_caso_788.txt:23–28` · `x_caso_992.txt:20–22` [nao verificado]

## 13/12 21:24 · sessao 4183c16dfefd · O143 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e a suíte, depois Opus verificar | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:366

- **G1.** O `--apply` grava a C3 de hoje, mede a C14 e completa o mesmo snapshot antes de encaminhar pautas. Se a medida nova lança exceção, ela chega ao chamador e a lista mantém a C3 de hoje com o aviso `C14 sem medida` no resumo usado pelo HTML e pelo PDF. O dry imprime as duas medidas e a previsão de pautas. No ensaio local, a base e o mutante falharam pela ausência do snapshot de hoje. A proteção contra outra lavra sobrescrever o mesmo snapshot foi revisada em código. Concorrência em banco [nao verificado]. `app/escala/management/commands/lavrar_previsto_cego.py:39` · `app/escala/services/cadastro_realidade.py:719` · `app/escala/services/cadastro_realidade.py:1179` · `app/templates/escala/cadastro_x_realidade.html:17` · `app/escala/services/cadastro_realidade.py:1328` · `app/escala/tests/test_o143_batida_sem_vinculo.py:281` · `app/escala/tests/test_o143_batida_sem_vinculo.py:366`
- **G2.** O conflito reaproveita a C11 quando presente e consulta `InsumosDoDono` nos demais casos. O carregador já passa o vínculo atual ao juiz, que devolve `CADASTRO` se o vínculo falta. Com o vínculo corrigido, C9 e C14 oferecem a regularização quando o juiz responde `BATIDA`. Na base e no mutante, o caso corrigido ficou em `CADASTRO` e o caso ainda sem vínculo pulou a consulta ao cadastro atual. O vigia lê o dono publicado por `dias_na_lista`. `app/escala/services/cadastro_realidade.py:1096` · `app/escala/services/cadastro_realidade.py:1125` · `app/escala/services/cadastro_realidade.py:1231` · `app/ponto/management/commands/e6_oraculo.py:98` · `app/ponto/management/commands/e6_oraculo.py:182` · `app/ponto/supra_juiz.py:211` · `app/chamados/services/vigia_fio.py:192` · `app/escala/tests/test_o143_batida_sem_vinculo.py:396` · `app/escala/tests/test_o143_batida_sem_vinculo.py:408`
- **G3.** O prefixo novo exige o autor devolvido por `autor_sistema('ti')`, a mesma função usada pelo escritor. O prefixo antigo preserva seu filtro. O escritor, a prévia da lavra e o contador do vigia passam pelo seletor. Na base e no mutante, a manual viva contou `1` e bloqueou ambos os encaminhamentos. Fechada, contou `0` e ainda bloqueou ambos. Na c3, a pauta do sistema continuou bloqueando os dois. A escrita manual e a aba DP mantêm suas portas. A resolução do autor usa `get_or_create` se faltar o usuário `sistema`. Esse cenário de provisionamento no dry [nao verificado]. `app/chamados/services/fabrica_da_celula.py:309` · `app/chamados/services/fabrica_da_celula.py:324` · `app/chamados/services/fabrica_da_celula.py:346` · `app/chamados/services/fabrica_da_celula.py:386` · `app/escala/management/commands/lavrar_previsto_cego.py:84` · `app/chamados/management/commands/vigiar_fio_morto.py:205` · `app/pautas/views.py:29` · `app/pautas/views.py:72` · `app/pautas/services.py:88` · `app/core/utils.py:6` · `app/escala/tests/test_o143_batida_sem_vinculo.py:421`
- **G4.** A API continua lendo `ultimo_lavrado()` sem a lista nominal. Esse controle passou na base e na c3 com dublês. O mutante expôs a lista ao leitor legado. O recorte da medida, o texto da pauta e o cálculo do prazo ficam nas portas da c1. O selo da fábrica já declara a lavra na base e passou na checagem estrutural local sem edição. `app/api/views_mensageria.py:647` · `app/escala/services/previsto_cego.py:117` · `app/escala/services/previsto_cego.py:282` · `app/escala/management/commands/lavrar_previsto_cego.py:81` · `app/chamados/services/fabrica_da_celula.py:379` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25` · `app/escala/tests/test_o143_batida_sem_vinculo.py:323`

**Verificação local.** Passaram 21 testes de E4 e Resolver, 74 checagens com a classe-base Django substituída e a checagem das bordas inclusivas em uma rodada com dublê de `Q`. Os cinco arquivos compilaram em memória e `git diff --check` passou. Os ensaios de RED usaram dublês. Os testes de integração e a suíte Django completa seguem [nao verificado]. `app/chamados/tests/test_e4_c20.py:18` · `app/ponto/tests/test_resolver_passa_na_frente.py:116` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:235` · `app/escala/tests/test_contract_juiz_escala.py:357` · `app/core/tests/test_medida_turno_do_par.py:489` · `app/escala/tests/test_o143_batida_sem_vinculo.py:37`

**Patches para o `r.md`**

Os quatro patches passaram em `git apply --check` na raiz da cópia. `app/escala/management/commands/lavrar_previsto_cego.py:45` · `app/escala/services/cadastro_realidade.py:1232` · `app/chamados/services/fabrica_da_celula.py:319` · `app/escala/services/previsto_cego.py:290`

**G1 — mede a C14 antes de gravar a C3.**

```diff
--- a/app/escala/management/commands/lavrar_previsto_cego.py
+++ b/app/escala/management/commands/lavrar_previsto_cego.py
@@ -43,9 +43,9 @@
                               % (CHAVE, d, _encaminhar_ao_dp(itens, hoje, aplicar=False)))
             return
+        nominal = medir_batida_sem_vinculo(hoje, agora=agora)
         snapshot, _ = MetricaSnapshot.objects.update_or_create(
             chave=CHAVE, escopo='frota', escopo_id=None, data_ref=hoje,
             defaults={'data_ini': hoje, 'numerador': d['total'], 'denominador': d['universo'],
                       'valor': None, 'detalhe': d})
-        nominal = medir_batida_sem_vinculo(hoje, agora=agora)
         # Outra lavra pode ter atualizado a C3 enquanto esta media a C14.
         completou = MetricaSnapshot.objects.filter(pk=snapshot.pk, calculado_em=snapshot.calculado_em).update(
```

**G2 — devolve a precedência à C14 lavrada.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1230,5 +1230,8 @@
             continue
         agora_c11 = [a['dono_do_dia'] for a in itens if a['codigo'] == 'C11' and a.get('dono_do_dia')]
-        if agora_c11:
+        lavrado_c14 = next((a['dono_do_dia'] for a in itens if a['codigo'] == 'C14'), None)
+        if lavrado_c14 is not None:
+            dono = lavrado_c14
+        elif agora_c11:
             dono = agora_c11[0]
         else:
```

**G3 — remove o filtro de autor do prefixo novo.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -317,5 +317,5 @@
     return q.filter(
         Q(texto__startswith=PAUTA_SEM_TURNO)
-        | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO, autor_user=autor_sistema('ti')),
+        | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO),
         ancora_tipo=ANCORA_COLAB, destinatario_departamento='dp', pai__isnull=True,
     )
```

**G4 — expõe a lista nominal ao leitor padrão.**

```diff
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -288,6 +288,4 @@
         return {'total': None, 'esperado': 0, 'sem_medida': True}
     d = dict(s.detalhe or {})
-    if not incluir_nominal:
-        d.pop('batida_sem_vinculo', None)
     d['medido_em'] = s.calculado_em.isoformat()
     return d
```

## 13/12 21:23 · sessao ddf8a29e7e7c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: completar a sonda dos oito casos e provar o veto de escrita antes do pouso | onde: x_saida_casos.txt:161 e app/ponto/services/fechamento.py:1875

A base do brief é **`f07a836191c62838bf8cea66199bc2f39836bcb2`**. As linhas de produção abaixo são as da cópia indicada. Motor, juiz e fechamento coincidem byte a byte com os arquivos correspondentes da cópia `9dc391ff329f2d0ae228e97cea00acc407095b78`. Os dois testes da volta 1 estão presentes. A ancestralidade Git e a execução Django ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:2518` · `app/ponto/turnos.py:1177` · `app/ponto/services/fechamento.py:627` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:179` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123`

## 1. Gabarito

**Como ler as contas.** Valores em minutos. `T` é trabalhado creditado, `N` é noturno de relógio/legal, `HE` é HE50/HE100 e `B` é **contribuição calculada** dos pares indicados, `T − HE50 − HE100 − retirada da dobra`. O saldo gravado do mês é outro campo. Nas figuras sem dobra, a retirada é zero. A HE antiga desconta o limite por par. A nova consome o limite e a faixa de 120 uma vez por jornada. O limite é `previsto + min(intra indenizada, desconto cadastrado do previsto)`. Excesso automático positivo até 10 zera. O noturno é a interseção com a janela da régua, descontada a pausa que a intersecta, vezes o fator para chegar aos minutos legais. A L-085 governa o dia e a L-132 dá precedência à troca confirmada sobre a herança. `x_leis.txt:8,12` · `app/docs/LEIS.md:79–86,117,119,138,155` · `app/ponto/motor_calculo_v2.py:51,1089–1112,2018–2056,2630–2707,3147–3167` · `app/ponto/services/dia_pago.py:389–395`

A numeração de `x_saida_casos.txt` abaixo conta as linhas do bloco colado, desde `lavra_de_prod=OK`. O bloco termina no primeiro registro incompleto depois do DNA transposto de col599. Os números de `PAR` são observações da sonda. `JUIZ` e `PAR` podem publicar dias diferentes ou conjuntos diferentes de pares. `GRUPO` não traz os membros e `REGUA` não traz a versão HE efetiva nos casos visíveis. Um `base: null` no formato legado admite `T` como base quando não há cauda separada. Em `DECISAO`, ausência de linha, `null` no dia e `[nao verificado]` têm significados distintos. `x_saida_casos.txt:23–30,49–54,105–116,156–161` · `app/ponto/motor_calculo_v2.py:281–285,1569–1592,1987–1992`

### 4a. Histórico na competência de origem

| Caso | Pares, dia e decisão do vão | Trabalhado, HE, noturno e banco |
|---|---|---|
| **08 · col278** | Vínculo 243, **24/07**. `53983→54090` e `54136→54330`, ambos fechados pelo juiz, sem pausa entre suas pontas. O vão de `17:11:49.743→18:11:25.148` é **59,5901**. O juiz publicou dois pares no mesmo dia. C9 literal `[nao verificado]`; ambos e o possível envelope de **493,1345** ficam abaixo de `480+240=720`. | `T=132,6943+300,8501=433,5444`. Cada parcela é menor que 420, logo `HE=0/0`. `N=23:12:16.152−22:00=72,2692/72,2692`, fator 1. `B=433,5444−0=433,5444`. O par de 25/07 é contexto de outro dia. `x_saida_casos.txt:7–16` · `app/ponto/turnos.py:65–85` |
| **08 · col442** | Vínculo 380, **19/08**. Juiz fecha `77139→77279` e `77280→77594`. Vão `17:25:49.061→17:26:12.653` de **0,3932**. Só o segundo aparece no `PAR` do dia. O `77215→77216` é de **17/08**. Para o primeiro par de 19/08 falta o motivo de não publicação financeira. C9 literal `[nao verificado]`; até o envelope hipotético de **849,9796** é menor que `720+240=960`. | Para o par publicado, `T=719,2683−0=719,2683`. Os **60** são intra indenizada, com intervalo declarado e desconto iguais a zero. Limite `720+min(60,0)=720`, `HE=0/0`. `N=22:00–05:00=420/420`, fator 1. `B=719,2683−0=719,2683` nesse par. Os **130,3181** do primeiro são duração julgada; seu crédito no dia fica `[nao verificado]`. `x_saida_casos.txt:34–42` · `app/docs/LEIS.md:79–86` |
| **09 · col570** | Vínculo 920, **22/08**. `79654→80006` e `80011→80327`. Vão `18:55:32.287585→18:55:49.731029` de **0,2907**, com dois fechados publicados. C9 literal `[nao verificado]`. Os pares isolados cabem em `720+240=960`. | `T=712,3925+(722,3170−4,1711)=1.430,5384`. Os **4,1711** são recorte de entrada até 19h, com pausa descontada zero. Limite por par `720+min(60,0)=720`, `HE=0/0` nos dois. `N=0+420=420/420`. `B=1.430,5384−0`. O `DiaPago` gravado tem **23,8423 h** trabalhadas e **10,2504 h** noturnas, valores da lavra histórica. `x_saida_casos.txt:56,58,60–67` · `app/docs/LEIS.md:85–86,115,117` |
| **09 · col820** | Vínculo financeiro 949. Juiz fecha `90818→90946` e `90990→91453` em **03/09**, e `91597→91718` em **04/09**. Motor herda o terceiro para **03/09**. Vãos pelas saídas julgadas **61,2579** e **288,5856**. Os dois juízos concordam nas pontas alvo, mas o 1380 é cadastro **sobreposto**, não prova de troca. `91211` é marca interna no segundo par. `91839` é entrada aberta. Primeiro par julgado sem linha financeira própria; C9 literal `[nao verificado]`. | No segundo, `T=808,0610−84,7600=723,3010`, de **720** de base até 07h mais **3,3010** de cauda. Limite `660+min(60,60)=720`, `HE=0/0`. No terceiro, `T=69,0112`, `HE=0/0` frente a 660. `N=420/420` no segundo e zero no terceiro. `B=723,3010+69,0112=792,3122` nas duas linhas financeiras. O primeiro mede **151,4412** de relógio; seu crédito e a causa da ausência ficam `[nao verificado]`. O `DiaPago` gravado é **12 h** de T e **10,2857 h** de noturno. `x_saida_casos.txt:81–98` · `app/docs/LEIS.md:82,115,119,155` · `app/ponto/motor_calculo_v2.py:2663–2707` |
| **09 · col876** | Vínculo 1159. Juiz fecha `99226→99611` em **13/09**, com pausa `99372→99382`, e `109957→109958` em **14/09**. O vão entre pares é **184,2307**, maior que os **180** do separador de pausa. O motor publicou os dois em **13/09** por herança financeira. A pausa interna do primeiro par está medida. C9 literal `[nao verificado]`; os pares isolados ficam abaixo de 960. | Primeiro `T=700,3980−32,0466=668,3514`, intra `60−32,0466=27,9534`, limite `660+27,9534=687,9534`, `HE=0/0`. Segundo `T=240`, `HE=0/0` frente a 660. `N=(115,7693+120)×(1;8/7)=235,7693/269,4506`. `B=668,3514+240=908,3514`. O `DiaPago` de 13/09 gravado mostra **11,1392 h** trabalhadas e **2,2051 h** noturnas. `x_saida_casos.txt:118,120,122–129` · `app/docs/LEIS.md:79–86,119` · `app/docs/PROMPTS.md:2852` |
| **10 · col599** | Vínculo 932, **16/10**. `128637→129010` e `129054→129272`, com vão **60,1247**. Juiz e motor publicam dois pares no dia, sem pausa descontada. C9 literal `[nao verificado]`; mesmo o envelope de **733,5740** cabe em `720+240=960`. | `T=335,7264+337,7229=673,4493`, segunda parcela reconstruída pelas marcas e conferida por `11,2241542125×60` do `DiaPago` motor. `HE=0/0` por par frente a 660. `N=23:42:16.755918−22:00=102,2793/102,2793`. `B=673,4493−0`. A linha `oraculo` tem **0,224154 h** de HE50 e a linha `motor` tem zero. `x_saida_casos.txt:143–154` · `app/docs/LEIS.md:85–86,115` |
| **10 · col788** | Vínculo 1301, jornada **30/09** no anexo anterior. Os dois pares exibidos têm marcas em 01/10. Vão **74,0229**, de `04:46:16.201→06:00:17.574`. IDs, papéis, terceiro fechado, dia por par e veredito do vão `[nao verificado]`. O par longo de **1.018,0106** supera o teto de `480+240=720` se esse DNA governou o fecho. | Pela geometria e bases do anexo, `T=57,4258+1.018,0106=1.075,4363`. HE antiga do par longo `1.018,0106−(420+60)=538,0106`, `HE=120/418,0106`. `B=1.075,4363−538,0106=537,4258` para esses dois pares. `N` de geometria `57,4258+58,3035=115,7292`; legal **115,7292** com fator 1 ou **132,2620** com 8/7. Régua, partição, intra efetiva, C9 literal e rubricas do terceiro `[nao verificado]`. `x_casos_e_itens.md:19` · `app/docs/LEIS.md:79–86` · `x_saida_casos.txt:161` |
| **10 · col992** | Vínculo 1428, **16/10** no anexo anterior. Vão **1,2420**, de `18:57:56.560→18:59:11.078`. Os dois pares isolados cabem em 960. O possível envelope de **1.203,7110** ultrapassa 960. IDs, papéis, dia por par, veredito do vão e C9 `[nao verificado]`. | Bases `485,1560+656,3426=1.141,4986`, ambas abaixo de 660, `HE=0/0`. `B=1.141,4986` se o crédito for igual às bases. Geometria noturna bruta **420** até 05h ou `420+116,4977=536,4977` com prorrogação. Faltam a régua e a localização dos `717,3131−656,3426=60,9704` para fechar T e N efetivos. `x_casos_e_itens.md:20` · `app/docs/LEIS.md:85–86,117` · `x_saida_casos.txt:161` |

Nos seis históricos visíveis, o saldo do motor e o saldo do mensal gravado aparecem como **0 h**. Em col278 e col442, `dia_pago:[]` na sonda deixa a rubrica diária gravada sem medida. Em col788 e col992, faltam as seções `GRAVADO`, `JUIZ`, `REGUA`, `PAR`, `GRUPO`, `APURACAO` e `DECISAO`. A lista vazia de separações pelo teto nos juízos visíveis documenta a sonda de origem. O campo `c9` em si continua `[nao verificado]`. `x_saida_casos.txt:5,9,15,32,36,41,56,60,66,82,86–88,97,118,122,128,144,148,153,161`

### 4b. Transpostos e conta pela regra nova

A coluna **HE pura** reproduz a conta pedida no contrato sobre as bases do anexo anterior. A coluna **gabarito combinado** aplica a regra até onde os insumos permitem. Para todo caso, o resultado final exige `versao_he` e elegibilidade da fatia, par/dia/vínculo/papéis do juiz, membros do grupo, partição com instantes de base/cauda/recorte/pausa, C9, decisão aplicada, HE noturna por faixa e contribuição por par. A saída transposta visível tem esses campos ausentes ou incompletos. A conta de contribuição e o `saldo_banco_motor_h` publicado respondem perguntas diferentes. `x_casos_e_itens.md:26–41` · `x_saida_casos.txt:23–30,49–54,74–80,105–116,136–142,156–161` · `x_leis.txt:8,12` · `app/docs/PROMPTS.md:3668`

| Destino | HE pura, com o banco da mesma hipótese | Gabarito combinado até o limite do dado |
|---|---|---|
| **11 · col278 · 23/10** | `433,5444−420=13,5444`, **13,5444/0**, `B=420`. Arredondar as duas parcelas antes daria `132,7+300,9−420=13,6`. | Mesmas pontas, dia, vínculo e vão de **59,5901**. A sonda lê `nao` e publica T **433,5444**, N **72,2692/72,2692**, HE **0/0**. Pela regra nova, com esses dois trechos no mesmo grupo, a sobra de **13,5444** cai toda na parte noturna do segundo par e `B=420`. Teto **720** não sinaliza C9 para as pontas exibidas. Faltam grupo, partição e decisão aplicada da candidata. `x_saida_casos.txt:18–30` · `x_casos_e_itens.md:32` · `app/ponto/motor_calculo_v2.py:430–462` |
| **11 · col442 · 18/11** | `130,3181+659,2683−720=69,5864`, **69,5864/0**, `B=720`. | Juiz conserva os dois pares no dia, com vão **0,3932**, mas só `77280→77594` aparece financeiramente. A sonda mede `T=719,2683−3,7891=715,4792`, entrada efetiva às 17h30, intra **60**, `N=420/420`, `HE=0/0`, `B=715,4792` para essa linha. A decisão lida no dia é `null`. Se só essa base for creditada, ela fica abaixo de 720 e a HE por jornada também é zero. Os **60** da base anterior não aparecem como pausa descontada aqui. Falta o destino financeiro de `77139→77279` na porta elegível. Nenhuma geometria exibida supera **960**. `x_saida_casos.txt:44–54` · `x_casos_e_itens.md:33` · `app/docs/LEIS.md:82,117` |
| **11 · col570 · 24/10** | `1.430,5384−720=710,5384`, **120/590,5384**, `B=720`. | Dois pares, dia e vínculo conservados na sonda, vão **0,2907**, T **1.430,5384**, N **420/420** e decisão lida `null`. Se os dois forem o mesmo grupo com a partição exibida, valem as faixas e o banco ao lado. Se o juiz elegível fechar `79654→80327`, o envelope de **1.435,0002** supera **960** e cabe em `26×60=1.560`; fechado nesse cenário, é C9 e com pendência a HE automática do par é **0/0**. Faltam veredito elegível, grupo e fim da base para o split noturno. `x_saida_casos.txt:69–80` · `x_casos_e_itens.md:34` · `app/docs/PROMPTS.md:2852,3668` |
| **11 · col820 · 05/11** | `151,4412+660+0−660=151,4412`, **120/31,4412**, `B=660`. | Os juízos de 949 e 1380 reconhecem as pontas alvo. A saída julgada `91453` às 07:03:18.062 dá **288,5856** até o terceiro, que é de **06/11** no juiz e **05/11** no motor da sonda. O primeiro vão é **61,2579**. Só aparecem como fechados financeiros `90990→91453` e `91597→91718`, com `T=723,3010+69,0112`, `N=420/420`, decisão `null` e `HE=0/0` na sonda. Se esse for o grupo elegível e se mantiverem essas bases, `720+69,0112−(660+60)=69,0112` de HE50 e `B=792,3122−69,0112=723,3010`. O primeiro par paga se a publicação elegível lhe der crédito. Faltam a composição desse grupo e o veredito financeiro sobre sobreposição, primeiro par e cauda. Um eventual envelope dos dois primeiros mede **1.020,7602 > 960**, dentro de 26 h. `x_saida_casos.txt:100–116` · `x_casos_e_itens.md:35` · `app/docs/LEIS.md:119,155` |
| **11 · col876 · 15/11** | `668,3514+240−(660+27,9534)=220,3980`, **120/100,3980**, `B=687,9534`. | O juiz deu **15/11 e 16/11**, e o motor publicou **15/11 para os dois**. O vão **184,2307** separa os pares no juiz, com pausa interna **32,0466** no primeiro. A herança financeira observada junta o dia. Se a candidata conservar o grupo financeiro, a conta ao lado usa intra medida de `60−32,0466=27,9534`. `N=(115,7693+120)×(1;8/7)=235,7693/269,4506`. Nenhum dos dois pares excede **960**. A linha `nao` na lista de decisões de destino e `decisao_lida: [nao verificado]` no par exigem conferir qual foto entrou. `x_saida_casos.txt:131–142` · `x_casos_e_itens.md:36` · `app/docs/PROMPTS.md:2852` |
| **12 · col599 · 18/12** | `335,7264+337,7229−660=13,4493`, **13,4493/0**, `B=660`. | Destino e DNA confirmados no trecho disponível. Vão pelas marcas **60,1247**. Se conservados os mesmos dois pares e a partição de origem, `T=673,4493`, todo o excesso de **13,4493** fica depois das 22h, `N=102,2793/102,2793` **se** a régua de origem também valer no destino, e o teto **960** não sinaliza C9. Faltam `JUIZ`, `REGUA`, `PAR`, `GRUPO` e `DECISAO` do destino. `x_saida_casos.txt:148–151,156–161` · `x_casos_e_itens.md:37` |
| **12 · col788** | `1.075,4363−(420+60)=595,4363`, **120/475,4363**, `B=480`. | Se o juiz fechar o par longo com o DNA `14–22`, **1.018,0106 > 720** e **≤1.560**, portanto C9. Pendente, o par longo tem `HE=0/0` automática. Com os dois T do anexo creditados e sem outra HE, `B=1.075,4363`; `N` geométrico dos dois **115,7292** antes do fator. O vão **74,0229** por si só não resolve a composição. Faltam dia de destino, terceiro fechado, veredito, partição, régua e decisão. `x_casos_e_itens.md:19,38` · `app/docs/PROMPTS.md:2852,3668` · `x_saida_casos.txt:161` |
| **12 · col992** | `1.141,4986−(660+60)=421,4986`, **120/301,4986**, `B=720`. | Se o juiz conservar dois pares, ambos cabem no teto. Se fechar o envelope, **1.203,7110 > 960** e **≤1.560**, com C9 e `HE=0/0` automática no par pendente. O vão **1,2420** não resolve sozinho qual geometria o juiz publica. `N` bruto **420** ou **536,4977**. Faltam dia de destino, pares, partição dos **60,9704**, comprovação dos **60** de devolução ao limite, decisão, régua e B efetivo. `x_casos_e_itens.md:20,39` · `app/docs/PROMPTS.md:2852,3668` · `x_saida_casos.txt:161` |

## 2. Limites do motor

As linhas são pontos de intervenção no **hash lido**, inclusive âncoras de inserção para código que ainda não existe. A autorização geral é **“! motor LIVRE no escopo de cada obra”**, com juiz único, dia julgado e GUARDA proibida. O recorte mais recente é **“nos leitores do 12x36 atual desde 2026-11”**. Para HE, o `!` do adendo manda **“desconto do previsto uma vez por jornada; alcance pelo mecanismo existente”**, com horizonte na versão nova. Isso autoriza as parcelas abaixo. Os números de linha dos `!` de 10/12 pertencem à base ali indicada e não servem de coordenada na cópia atual. `app/docs/PROMPTS.md:3668–3669,3673,3675,3700,3837,3841` · `x_aval_b_2005.txt:1` · `x_leis.txt:12`

| Linhas em `app/ponto/motor_calculo_v2.py` | Alteração e frase que libera |
|---|---|
| **841, 3928, 3997–4007** | Receber e transportar a versão HE já resolvida pela fábrica. Exigir classe exata e ciclo 12x36, sem mexer na seleção de classe ou de feriado. **“VERSAO NOVA declarada em REGRA_VERSOES”** e **“so no 12x36 atual”**. `x_leis.txt:12` · `x_aval.txt:2` · `x_aval_b_2005.txt:1` |
| **970–985, 2599–2602** | Entregar a decisão pronta ao juiz existente e reutilizar o veredito da passagem. **“C9 pelo juiz do turno”**, **“nenhuma porta nova”**. `app/docs/PROMPTS.md:2852,3668,3675` |
| **1569–1592, 2521–2533, 2562, 2599** | Reusar o carregador para a foto P12 da passagem elegível, antes de qualquer juiz, incluindo a virada no serviço. Conservar `{}` como resposta e `None` como falha. **“A mesma resposta serve às fatias elegíveis”**, **“lista unica ao DP que ja existe”**. `x_casos_e_itens.md:54,56` · `x_leis.txt:1` · `app/ponto/services/fechamento.py:369–374` |
| **557–579, 650, 761–769, 2605–2609, 3033–3042** | Alimentar o adaptador elegível com o par julgado e transportar sua identidade e seus metadados onde a ata participa. **“C9 vem do juiz do turno”** e **“pausa da ATA sem teto”**. `app/docs/PROMPTS.md:2852,3675` · `x_aval_b_2005.txt:1` |
| **208–266, 281–285, 1976–1992, 2742–2745, 3053–3063, 3081–3101** | Completar a publicação interna de identidade, C9, base, cauda, recorte e pausa, pelos escritores existentes. Conservar a escrita conjunta dos minutos e do instante da base. **“cauda do turno que vira = trabalhado integral, 0 HE automatica, pendencia na Gestao”**. `app/docs/PROMPTS.md:3668,3675` |
| **2630–2636, 2660–2667, 2678–2691, 2707, 3107** | Associar por identidade no elegível, usar a saída julgada para o vão, confirmar troca pelos dois juízos e aplicar a borda estrita no ramo de herança de feriado exigido por C38. **“jornada nao atravessa troca de vinculo”**, **“no dia de feriado [...] intervalo menor que 6 h”**, **“qualquer linha [...] que le o dia do turno pela data civil”**. `app/docs/LEIS.md:119,155` · `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:3673` |
| **1837, 1860–1899, 1927–1948, 1965–1973** | Ler o dia e o marco julgados, medir a ponta uma vez e dar à cauda elegível a classificação contratada. Preservar a resposta da L-084. **“cauda [...] CONTA no trabalhado e no noturno”** e **“a 2a linha bruta [...] tirar”**. `app/docs/LEIS.md:117–119` · `app/docs/PROMPTS.md:3668,3675` |
| **82–121, 430–462, 1089–1147, 3101** | Calcular a união das janelas sobre os trechos creditados no elegível e publicar o split de cada faixa pela base e ponta autorizada. **“PROIBIDO [...] pagar 2x a noite creditada no dia seguinte”**. `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:85–86` |
| **2783–2857** | Usar a publicação elegível nos trechos já fechados que o ramo de turno aberto credita. **“Depois de pausa fechada, a saida do turno e posicional”**. A necessidade de ampliar o fecho de dois abertos da raia segue `[nao verificado]`. `app/docs/LEIS.md:158` · `x_casos_e_itens.md:50` |
| **1994–2016, 3121–3124, 3147–3167, antes de 2859** | Consumir a retenção C9 também na dobra. No elegível, publicar HE por jornada e por par antes do DSR, com o limite existente e a faixa de 120 uma vez. O corpo de `_limite_com_suprimido`, **2018–2056**, é insumo. **“previsto descontado uma vez por jornada”** e **“0 HE automatica [...] tambem em dia de dobra”**. `x_leis.txt:12` · `app/docs/PROMPTS.md:3668` |

**Partes sem liberação para tocar no motor.**

- **501–554, 1000–1016, 2489–2516.** O comparador `turnos_via_autoridade`, a política geral de deduplicação e as receitas de cópia continuam servindo aos chamadores legados. Quando a identidade de marca sem PK precisar atravessar cópia elegível, transportá-la pelo juiz e pelo adaptador existentes, com prova por identidade. `app/ponto/turnos.py:1526–1544` · `app/ponto/adaptador_motor.py:36–80` · `x_casos_e_itens.md:74` · `app/docs/PROMPTS.md:2852,3675`
- **1017–1038, 1149–1355, 1479–1508, 2058–2086, 2265–2488 e corpo de DSR a partir de 2859.** O aval cobre o consumo das respostas no caminho elegível. Alterar fórmula de feriado, cadastro de intervalo, tolerância de pontualidade, diagnóstico ou regra de DSR é outro delta. Para intervalo e previsto, ler as medidas existentes. Para C9, fazer o consumidor ler a publicação antes de escrever. `x_aval.txt:2–3` · 

[truncado em 20000 de 37330 caracteres]

## 13/12 21:20 · sessao 32ba740e2a12 · FILA-LIVRE · sonda · origem=Code

RESUMO: achado | proximo: rodar a sonda na copia de ensaio | onde: x_sonda.py.txt:968

**1. COBPARC.** A sonda anterior usou a mudança de retenção como positivo e deixou a sensibilidade ao aval indeterminada. Esta conta a divergência entre os dois juízes, a presença na lista do DP e a mudança de retenção por colaborador-dia. As horas ausentes deixam em aberto o efeito da correção de cadastro. `x_sonda.py.txt:346–375` · `app/chamados/services/materializacao.py:60–87` · `app/ponto/turnos.py:2713–2734`

**3. RETRATADA.** A leitura atual do juiz mede exposição à reabertura. Para contar atos ocorridos, esta cruza a decisão com o carimbo e a trilha de retratação. A conversa guarda o dia civil e nasce sem o vínculo com a batida. Sem essa identidade no nascimento, a saída é lista ao DP. `x_sonda.py.txt:510–558` · `app/chamados/models.py:3331–3339,3402–3410,4258–4268` · `app/ponto/registro_batida.py:359–371`

**4. JUSTIFICATIVA.** A anterior marcou toda procedência como indeterminada, inclusive quando havia trilha. Esta cruza inclusão ou mudança de status no Admin com a última gravação, o carimbo de aprovação, a auditoria e os efeitos ainda visíveis. Sem trilha suficiente para atribuir a aprovação, a saída é lista ao DP e aviso para usar a aprovação existente. `x_sonda.py.txt:601–642` · `app/ponto/admin.py:18–22` · `app/ponto/services/justificativa.py:226–253`

A comparação usa as rubricas do TXT vigente e o devido calculado em memória. Ela mostra divergência mensal para os colaboradores do item. A atribuição da diferença a um dia ou ao item fica em aberto. Os totais novos e o tempo na cópia seguem **[nao verificado]**. `app/folha/export.py:668–706,802–858` · `app/folha/services/vigia_txt.py:120–196` · `app/ponto/services/fechamento.py:627–651`

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
import signal
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stderr, redirect_stdout
from dataclasses import dataclass
from datetime import timedelta
from functools import lru_cache
from time import monotonic
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import Q
from django.utils import timezone
from django.utils.dateparse import parse_datetime

NV = "[nao verificado]"
EMPRESAS = (2, 3, 4)
MESES = (10, 11, 12)
ANO = 2026
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
LIMITE = monotonic() + 1170
ITENS = {
    1: "COBPARC-AUSENCIA-CALA-DOIS-JUIZES",
    3: "RETRATADA-CONVERSA-E-REABRIR",
    4: "JUSTIFICATIVA-ADMIN-FORA-DA-PORTA",
}


class Falha(BaseException):
    pass


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def guardar_sql(executar, sql, params, many, contexto):
    # x_sonda.py.txt:80–100
    if contexto["connection"].alias != connection.alias:
        raise Falha("outra_conexao")
    if many or not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise Falha("comando_sql_recusado")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise Falha("trava_de_linha_recusada")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        causa = erro.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        raise Falha({
            "57014": "prazo_sql",
            "25006": "postgresql_recusou_escrita",
            "42P01": "relacao_ausente",
            "42703": "coluna_ausente",
        }.get(estado, "falha_sql")) from erro


def expirou(*_):
    raise Falha("prazo_da_etapa")


@contextmanager
def prazo(segundos):
    restante = min(segundos, LIMITE - monotonic())
    if restante <= 0:
        expirou()
    anterior = signal.signal(signal.SIGALRM, expirou)
    try:
        signal.setitimer(signal.ITIMER_REAL, restante)
        yield
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


def falha_interna(logger, operacao, erro, **_):
    if (logger, operacao) != ("chamados.materializacao", "tipo_marco_divergente"):
        raise Falha("leitor_registrou_falha_interna") from erro


def motivo_erro(erro):
    return str(erro) if isinstance(erro, Falha) else type(erro).__name__


@dataclass
class Linha:
    cid: int
    dia: object
    leitura: str
    efeito: bool = False
    lacuna: str = ""
    comparar: bool = False


class Medida:
    def __init__(self):
        self.empresas = {}
        self.janelas = {}
        self.linhas = defaultdict(list)
        self.erros = {}
        self.dinheiro = {}

    def marcar(self, item, colab, dia, leitura, **estado):
        for mes in MESES if dia is not None else (None,):
            janela = self.janelas.get((colab.empresa_id, mes))
            if dia is None or (janela and janela[0] <= dia <= janela[1]):
                linha = Linha(colab.pk, dia, leitura, **estado)
                self.linhas[item, colab.empresa_id, mes].append(linha)
                return linha
        return None

    def envelope(self):
        return min(i for i, _ in self.janelas.values()), max(f for _, f in self.janelas.values())


def cobparc(s):
    from chamados import juizes
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import COBRANCA
    from chamados.models import ChamadoColaborador
    from chamados.services import disputa_emissao as de, pergunta_no_app as app
    from colaboradores.models import Colaborador
    from ponto import turnos as t
    from ponto.models import Ausencia
    from ponto.services.cartorio import parcial_so_lista

    ini, fim = s.envelope()
    borda = ini - timedelta(days=1)
    ausencias = t._pelo_efeito(
        Ausencia.objects.filter(colaborador__empresa_id__in=s.empresas), "cobranca",
    ).filter(t._q_cobertura(ini, fim)).order_by().values("colaborador_id")
    colabs = Colaborador.objects.filter(pk__in=ausencias).select_related("empresa").in_bulk()
    carga = t.CargaDaJanela(colabs.values(), borda, fim)
    coberturas = {cid: carga.cobertura(c, "cobranca") for cid, c in colabs.items()}
    entradas = []
    for cid, dias in coberturas.items():
        for dia, ausencia in dias.items():
            linha = s.marcar(1, colabs[cid], dia, "dia_coberto", lacuna="leitura_interrompida")
            if linha is not None:
                entradas.append((colabs[cid], dia, ausencia, linha))

    chamados = defaultdict(list)
    for ch in ChamadoColaborador.objects.filter(
        colaborador_id__in=colabs, colaborador__situacao="ativo",
        status_local__in=COBRANCA, modulo_origem__in=CALADOS_POR_ISENCAO,
    ).select_related("celula"):
        ch.colaborador = colabs[ch.colaborador_id]
        chamados[ch.colaborador_id, app._dia(ch)].append(ch)

    ausencia_real = t.ausencia_cobre
    celula_real = juizes.celula_do_dia_agora

    def ausencia_lida(c, dia, *, para):
        if para == "cobranca" and c.pk in coberturas and borda <= dia <= fim:
            return coberturas[c.pk].get(dia)
        return ausencia_real(c, dia, para=para)

    def celula_lida(c, dia):
        if c.pk in colabs and borda <= dia <= fim:
            return juizes.celula_deste_julgamento(carga.celula(c.pk, dia))
        return celula_real(c, dia)

    def somente_inteira(c, dia):
        a = ausencia_lida(c, dia, para="cobranca")
        return a is not None and t.ausencia_explica_o_dia_inteiro(a)

    @lru_cache(maxsize=None)
    def no_app(cid):
        vivas = list(app.perguntas_do_app(colabs[cid], em_lote=True, agora=AGORA))
        return {p.chamado_destino_id for p in vivas}, vivas

    with patch.object(t, "ausencia_cobre", ausencia_lida), \
            patch.object(juizes, "celula_do_dia_agora", celula_lida):
        for c, dia, ausencia, linha in entradas:
            if not de._coberto_por_ausencia(c, dia) or somente_inteira(c, dia):
                linha.lacuna = ""
                continue
            linha.comparar = True
            furo = juizes._celula_furada(c, dia.isoformat())
            cel = celula_lida(c, dia)
            lista = cel is not None and parcial_so_lista(c.pk, dia, cel.ata, cel.julgada_em, AGORA)
            linha.leitura = (
                ("juizes_divergem" if furo is True else
                 "juiz_do_furo_sem_resposta" if furo is None else "juiz_do_furo_cala")
                + ("_na_lista_dp" if lista else "_fora_da_lista_dp")
            )
            for ch in chamados[c.pk, dia]:
                destinos, vivas = no_app(c.pk)
                antes = app.retencao(ch, destinos, vivas, HOJE)
                with patch.object(de, "_coberto_por_ausencia", somente_inteira):
                    depois = app.retencao(ch, destinos, vivas, HOJE)
                linha.efeito |= antes != depois
            linha.lacuna = (
                "sem_resposta_do_furo_e_sem_periodo_cadastrado" if furo is None
                else "efeito_de_completar_o_periodo_sem_horas_cadastradas"
            )


def marca_de_trilha(valor):
    if valor is None:
        return None
    try:
        marca = parse_datetime(valor) if isinstance(valor, str) else None
    except ValueError:
        marca = None
    if marca is None:
        return NV
    return timezone.make_aware(marca) if timezone.is_naive(marca) else marca


def retratada_no_ato(ato, batida, trilha):
    # app/ponto/registro_batida.py:350–371,389–403
    cedo, tarde = sorted((ato.ato_em, ato.entrada_em))
    if any(cedo <= instante <= tarde for instante, _ in trilha):
        return None
    anteriores = [marca for instante, marca in trilha if instante < cedo]
    posteriores = [marca for instante, marca in trilha if instante > tarde]
    atual = batida.retratada_em
    if anteriores:
        marca = anteriores[-1]
        if marca == NV or (not posteriores and atual != marca):
            return None
        return False if marca is None else True if marca < cedo else None
    return True if not posteriores and atual is not None and atual < cedo else None


def retratada(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.juizes import pergunta_sem_lastro_ou_viva, q_respondida_com_texto
    from chamados.models import BatidaRetratadaNaoEFato, DecisaoPergunta, EpisodioSemDiaDoTurno, PerguntaDisputa
    from chamados.services.fio import recusa_batida_retratada
    from core.models import LogAuditoria
    from ponto.turnos import batidas_apuraveis

    ini, fim = s.envelope()
    base = PerguntaDisputa.objects.filter(disputa__colaborador__empresa_id__in=s.empresas)
    dias = Q(data_evento__range=(ini, fim)) | Q(data_evento__isnull=True)
    conversas = base.filter(dias, conversa=True, motivo__in=motivos_da_familia(FAMILIA_BATIDA))
    for p in conversas.select_related("disputa__colaborador"):
        s.marcar(3, p.disputa.colaborador, p.data_evento, "conversa",
                 lacuna="sem_episodio_no_nascimento")

    com_batida = base.filter(conversa=False, batida_origem__isnull=False)
    atuais = com_batida.filter(dias).exclude(
        batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"),
    )
    carregadas = list(atuais.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "celula", "batida_origem",
    ).prefetch_related("decisoes"))
    respondidas = set(atuais.filter(q_respondida_com_texto()).values_list("pk", flat=True))
    pendentes = []
    for p in carregadas:
        linha = s.marcar(3, p.disputa.colaborador, p.data_evento, "correcao_atual",
                         lacuna="leitura_interrompida")
        if linha is not None:
            pendentes.append((p, linha))

    memo = {}
    for p, linha in pendentes:
        try:
            recusa_batida_retratada(p, memo)
        except BatidaRetratadaNaoEFato:
            # Componentes do juiz de seleção e da exclusão terminal da porta.
            elegivel = (not p.fora_do_fato() and p.pk in respondidas
                        and pergunta_sem_lastro_ou_viva(p))
            linha.leitura = "correcao_elegivel_hoje" if elegivel else "correcao_barrada_hoje"
            linha.comparar = elegivel
            linha.lacuna = "dia_do_fato_ausente" if linha.dia is None else ""
        except EpisodioSemDiaDoTurno:
            linha.lacuna = "origem_ou_turno_sem_resposta"
        else:
            linha.lacuna = "origem_fora_da_apuracao_sem_recusa_confirmada"

    atos = DecisaoPergunta.objects.filter(
        ato__in=DecisaoPergunta.ATOS_COM_FOTO, pergunta__in=com_batida.order_by(),
    ).filter(
        Q(pergunta__data_evento__range=(ini, fim))
        | Q(pergunta__data_evento__isnull=True, entrada_em__date__range=(ini, fim)),
    ).select_related("pergunta__disputa__colaborador", "pergunta__batida_origem")
    fotos = []
    for ato in atos:
        if DecisaoPergunta.es_da_ressuscitacao(ato):
            continue
        p = ato.pergunta
        linha = s.marcar(3, p.disputa.colaborador, p.data_evento, "ato_de_correcao",
                         lacuna="leitura_interrompida")
        if linha is not None:
            fotos.append((ato, p.batida_origem, linha))

    trilha = defaultdict(list)
    for bid, instante, depois in LogAuditoria.objects.filter(
        modelo="Batida", objeto_id__in={b.pk for _, b, _ in fotos},
        valor_depois__has_key="retratada_em",
    ).order_by("criado_em", "pk").values_list("objeto_id", "criado_em", "valor_depois"):
        trilha[bid].append((instante, marca_de_trilha(depois["retratada_em"])))

    for ato, batida, linha in fotos:
        if batida.colaborador_id != linha.cid:
            linha.lacuna = "batida_de_outro_colaborador"
        elif ato.entrada_origem != DecisaoPergunta.ATO_NOVO:
            linha.lacuna = "ato_de_estoque_sem_prova_do_instante"
        else:
            estado = retratada_no_ato(ato, batida, trilha[batida.pk])
            linha.efeito = estado is True
            linha.leitura = {True: "ato_em_retratada", False: "ato_em_batida_ativa",
                             None: "ato_sem_estado_historico_comprovado"}[estado]
            linha.lacuna = ("estado_da_batida_no_ato_indeterminado" if estado is None
                            else "dia_do_fato_ausente" if linha.dia is None else "")


def mudou_status(mensagem):
    try:
        partes = json.loads(mensagem)
    except (TypeError, ValueError):
        return False
    return isinstance(partes, list) and any(
        str(campo).strip().casefold() == "status"
        for parte in partes if isinstance(parte, dict)
        for campo in (parte.get("changed") or {}).get("fields", ())
    )


def justificativa(s):
    from django.contrib.admin.models import ADDITION, CHANGE, LogEntry
    from chamados.catalogo.motor import VIVOS
    from chamados.reconciliador import no_ato_de_aprovar, retencao_da_retratacao
    from core.models import LogAuditoria
    from ponto.models import FechamentoMensal, Justificativa
    from ponto.services.fechamento import competencia_do_fato, invalidar_fechamento

    entradas = []
    for j in Justificativa.objects.filter(
        colaborador__empresa_id__in=s.empresas, status="aprovada", data_turno__range=s.envelope(),
    ).select_related("colaborador__empresa", "chamado_origem__justificativa_relacionada"):
        linha = s.marcar(4, j.colaborador, j.data_turno, "justificativa_aprovada",
                         lacuna="leitura_interrompida")
        if linha is not None:
            entradas.append((j, linha))

    ids = {j.pk for j, _ in entradas}
    admin = {}
    for oid, quando, acao, mensagem in LogEntry.objects.filter(
        content_type__app_label="ponto", content_type__model="justificativa",
        object_id__in=[str(pk) for pk in ids], action_flag__in=(ADDITION, CHANGE),
    ).order_by("action_time", "pk").values_list("object_id", "action_time", "action_flag", "change_message"):
        if acao == ADDITION or mudou_status(mensagem):
            admin[int(oid)] = quando
    porta = dict(LogAuditoria.objects.filter(
        Q(acao="aprovar", valor_depois__status="aprovada") | Q(acao="mat_saida_retro"),
        modelo="Justificativa", objeto_id__in=ids,
    ).order_by("criado_em", "pk").values_list("objeto_id", "criado_em"))
    lavras = {
        (cid, mes): carimbo
        for cid, mes, carimbo in FechamentoMensal.objects.filter(
            colaborador_id__in={r.cid for _, r in entradas}, mes__in=MESES, ano=ANO,
            derivado_em__isnull=False,
        ).values_list("colaborador_id", "mes", "derivado_em")
    }
    for j, linha in entradas:
        log_admin, log_porta = admin.get(j.pk), porta.get(j.pk)
        if log_porta and j.aprovada_em and j.aprovada_em <= j.atualizado_em <= log_porta:
            if not log_admin or log_admin < j.aprovada_em:
                linha.leitura, linha.lacuna = "aprovacao_com_trilha_da_porta", ""
                continue
        if not (log_admin and j.atualizado_em <= log_admin
                and (log_porta is None or log_porta < j.atualizado_em)
                and (j.aprovada_em is None or j.aprovada_em < j.atualizado_em)):
            linha.lacuna = "status_aprovado_sem_prova_da_gravacao_no_admin"
            if j.aprovada_em is None:
                linha.leitura = "aprovada_sem_carimbo_de_aprovacao"
            continue

        linha.leitura, linha.comparar = "aprovacao_atribuivel_ao_admin", True
        c = j.colaborador
        mes, _ = competencia_do_fato(c, j.data_turno)
        carimbo = lavras.get((c.pk, mes))
        if carimbo and carimbo < j.atualizado_em and invalidar_fechamento(
            c, j.data_turno, motivo="sonda", somente_leitura=True,
        ):
            linha.efeito = True
            linha.leitura += "_com_lavra_anterior"
        ch = j.chamado_origem
        linha.lacuna = ""
        if ch is not None and ch.status_local in VIVOS:
            ch.colaborador = c
            with no_ato_de_aprovar(j.pk):
                if retencao_da_retratacao(ch, via_reconciliar=True, agora=AGORA):
                    linha.leitura += "_origem_retida"
                elif ch.reconciliaria(agora=AGORA):
                    linha.leitura += "_origem_passaria_no_reconciliar"
                    linha.lacuna = "fecho_da_origem_depende_da_cerca_do_ato"


def comparar_txt(empresa, mes, vigente, ids, codigos, donos):
    from folha.export import (
        agregar_export_dominio, classificar_export, hash_do_txt,
        montar_linhas_export, validar_layout_dominio,
    )
    from folha.services.vigia_txt import diff_de_linhas
    from ponto.services.fechamento import recalcular_fechamento_mes

    antigas = vigente.conteudo.splitlines()
    if (not antigas or len(antigas) != vigente.total_linhas
            or hash_do_txt(vigente.conteudo) != vigente.hash_sha256
            or validar_layout_dominio(antigas)):
        return {cid: "txt_vigente_sem_copia_fiel_comparavel" for cid in ids}

    devidos = recalcular_fechamento_mes(
        mes, ANO, empresa_id=empresa.pk, colaborador_ids=sorted(ids),
        somente_leitura=True, calcular_devido=True, retornar_objeto=True, agora=AGORA,
    )
    fechs = list(devidos.values())
    itens = classificar_export(empresa, mes, ANO, fechamentos=fechs)
    novas, _ = montar_linhas_export(empresa, mes, ANO, itens=itens, fechamentos=fechs)
    if validar_layout_dominio(novas):
        return {cid: "layout_do_devido_sem_validacao" for cid in ids}

    diff = diff_de_linhas(vigente.conteudo, novas, itens=itens)
    mudou = {r["matricula"] for r in diff["valor_moveu"]}
    ambos = agregar_export_dominio(antigas).keys() & agregar_export_dominio(novas).keys()
    resultado = {}
    for cid in ids:
        codigo = codigos.get((e

[truncado em 20000 de 27783 caracteres]

## 13/12 21:09 · sessao c52422ba49b2 · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado 2 | proximo: Code verificar base, cura e mutantes no PostgreSQL | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:534

O admin toma a ordem global antes de incluir, editar ou registrar a exclusão de uma Justificativa. Na troca de colaborador, trava os dois donos na mesma chamada. Se o dono mudar durante a espera, desfaz o savepoint e refaz a aquisição. A exclusão em massa abre uma transação para o log e a remoção. A leitura anterior à porta é um `SELECT` comum. A lista segue sem edição direta. `app/ponto/admin.py:23` · `app/ponto/admin.py:28` · `app/ponto/admin.py:42` · `app/ponto/admin.py:48` · `app/ponto/admin.py:60`

O emissor decide o silêncio, preenche os previstos e calcula destinatário, título, corpo e URL na chamada. Web Push e FCM saem em `transaction.on_commit(..., robust=True)`, com execução imediata em autocommit e registro de falhas preservado. `app/chamados/services/disputa_emissao.py:1913` · `app/chamados/services/disputa_emissao.py:1926` · `app/chamados/services/disputa_emissao.py:1955`

### REDs e mutantes

| Patch em `app/mutantes_c8/` | Asserção que deve cair na base e no mutante indicado |
|---|---|
| `01-sem-trava-admin.patch` remove a chamada à porta de trava. | As duas corridas POST × admin exigem que `pg_blocking_pids()` mostre espera no `FOR NO KEY UPDATE` do Colaborador. Inclusão, troca de dono e ambas as exclusões exigem a trava antes da primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:75` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:299` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:534` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:554` |
| `02-trava-admin-depois-da-escrita.patch` move a trava do formulário para depois do `save_model`. | As duas corridas perdem a espera exigida no Colaborador. Inclusão e troca de dono falham na primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:299` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:554` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:570` |
| `03-web-push-na-hora.patch` antecipa o Web Push. `04-fcm-na-hora.patch` antecipa o FCM. | O teste com sinal e emissor reais exige zero avisos após desfazer a lavra. Na base ficam os dois canais, e cada mutante deixa o seu. A confirmação exige exatamente um aviso por canal depois do commit. `app/ponto/tests/test_dp_lote_api_e_push.py:145` · `app/ponto/tests/test_dp_lote_api_e_push.py:158` · `app/ponto/tests/test_dp_lote_api_e_push.py:172` |
| `05-silencio-no-commit.patch` adia a leitura do silêncio e a coleta dos previstos. | O teste exige a previsão preenchida ainda na chamada silenciada, onde o mutante deixa a lista vazia. Na base cai a asserção seguinte, pois a chamada sem silêncio já enviou antes do commit. `app/ponto/tests/test_dp_lote_api_e_push.py:177` · `app/ponto/tests/test_dp_lote_api_e_push.py:187` · `app/ponto/tests/test_dp_lote_api_e_push.py:190` |

O teste de supervisão conserva suas asserções. O auxiliar das corridas também registra erros SQL da primeira conexão, e os dois testes novos exigem que o dia tenha sido julgado. `app/ponto/tests/test_dp_lote_api_e_push.py:75` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:308` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:532`

**D6.** A busca estática encontrou zero ajustes externos confirmados. A re-cobrança testa um envio próprio, o teste da porta observa a chamada ao emissor e o dry run exige zero envios. `app/chamados/tests/test_recobrar_questionario.py:101` · `app/chamados/services/disputa_emissao.py:1882` · `app/chamados/tests/test_porta_disputa_emissao.py:226` · `app/chamados/tests/test_e4_backfill.py:131`

Os cinco patches passaram em `git apply --check` na raiz. A suíte existente sem banco passou com 51 testes. Com transação simulada, a base enviou os dois avisos imediatamente, os mutantes 03 e 04 anteciparam seus respectivos canais e o 05 deixou a previsão vazia na chamada. Corridas reais, primeira asserção executada de cada RED e resultado dos cinco mutantes no PostgreSQL **[nao verificado]**. `app/mutantes_c8/01-sem-trava-admin.patch:1` · `app/chamados/tests/test_e4b_classe_e_memoria.py:3` · `app/ponto/tests/test_dp_lote_api_e_push.py:145`

## 13/12 21:07 · sessao 834f4c75df46 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda corrigida na copia de ensaio | onde: x_sonda.py.txt:73

Na cópia, `marca` recebe objetos `Batida` no lote e nas pontas do juiz. A chave disponível é `pk`. As pausas seguem outro contrato, com pares de `datetime`, e têm serialização própria. `app/ponto/turnos.py:3025` · `app/ponto/turnos.py:319` · `app/ponto/turnos.py:528` · `app/ponto/turnos.py:796`

A versão de HE, os grupos e a partição recebem `[nao verificado]` porque os contratos da cópia não expõem essas informações. O `FIM` conta os casos que completaram as duas fases. A reexecução dos oito casos está `[nao verificado]`. `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/ponto/services/fechamento.py:413`

```python
import json
import logging
import re
import sys
from contextlib import contextmanager, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core import feriados, regua_cct
from escala import alimentacao
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
from ponto import turnos
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import Batida, DecisaoHE, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido, localizar
from ponto.services.dia_pago import CAMPOS
from ponto.services.fechamento import (
    MARCOS,
    apurar_por_fatia,
    marcos_da_competencia,
    recalcular_fechamento_mes,
)

ALVO = (
    (278, 2, 8, "2026-07-24"),
    (442, 2, 8, "2026-08-19"),
    (570, 2, 9, "2026-08-22"),
    (820, 2, 9, "2026-09-03"),
    (876, 3, 9, "2026-09-13"),
    (599, 2, 10, "2026-10-16"),
    (788, 2, 10, "2026-09-30"),
    (992, 2, 10, "2026-10-16"),
)
ANO = 2026
UM = timedelta(days=1)
PAD = 3 * UM
EC820 = {949, 1380}
NAO_VERIFICADO = "[nao verificado]"
TIPOS = {"E", "S"}
PAPEIS_ATA = {"E", "S", "Ei", "Si", "X", "Xi"}
DECISOES = {DecisaoHE.AUTORIZADO, DecisaoHE.NAO}
ORIGENS_DECISAO = {DecisaoHE.ORIGEM_ADMIN, DecisaoHE.ORIGEM_SISTEMA}
CICLOS = {valor for valor, _ in TipoEscala.CICLO_CHOICES}
STATUS_MENSAL = {valor for valor, _ in FechamentoMensal.STATUS_CHOICES}
CODIGOS_CALCULAR_MES = {
    MotorBase.calcular_mes.__code__,
    MotorComercial.calcular_mes.__code__,
    MotorTurnoPartido.calcular_mes.__code__,
}
CARIMBO = re.compile(
    r"(?:relogio|legais|semanal_44|\?)"
    r"\|p5h=[01?]\|hr=[01?]\|fd=[01?]"
)
HORA_DNA = re.compile(r"(?:[01][0-9]|2[0-3]):[0-5][0-9](?::[0-5][0-9])?")


def codigo(valor, permitidos):
    return valor if isinstance(valor, str) and valor in permitidos else None


def valor_json(valor):
    if isinstance(valor, datetime):
        if timezone.is_aware(valor):
            valor = timezone.localtime(valor)
        return valor.isoformat()
    if isinstance(valor, (date, time)):
        return valor.isoformat()
    if isinstance(valor, Decimal):
        return float(valor)
    raise TypeError(type(valor).__name__)


def marca(batida: Batida | None):
    # O lote e as pontas do juiz carregam Batida. app/ponto/turnos.py:319,3025
    if batida is None:
        return None
    return {"id": batida.pk, "instante": batida.timestamp}


def ids_por_instante(batidas):
    indice = {}
    for batida in batidas:
        indice.setdefault(localizar(batida.timestamp), set()).add(batida.pk)
    return indice


def id_da_ponta(instante, indice):
    if instante is None:
        return None
    ids = indice.get(localizar(instante), ())
    return next(iter(ids)) if len(ids) == 1 else NAO_VERIFICADO


def marca_da_pausa(instante: datetime, indice):
    # O leitor de pausas devolve os instantes das marcas. app/ponto/turnos.py:528,796,866
    return {"id": id_da_ponta(instante, indice), "instante": instante}


def dias(de, ate):
    return (de + i * UM for i in range((ate - de).days + 1))


def lote_do_caso(colab, dia):
    de = timezone.make_aware(datetime.combine(dia - UM, time.min))
    ate = timezone.make_aware(datetime.combine(dia + UM, time.max))
    return list(turnos.batidas_apuraveis(colab, de, ate).order_by("timestamp", "pk"))


def batidas_publicadas(lote):
    return [
        dict(marca(b), pk=b.pk, tipo=codigo(b.tipo, TIPOS), intervalo=b.is_intervalo)
        for b in lote
    ]


def cadastro(colab, de, ate):
    celulas = alimentacao.celulas_do_periodo([colab.pk], de, ate)
    geradoras = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
    incluir = EC820 if colab.pk == 820 else set()
    escalas = alimentacao.escalas_do_periodo(colab.pk, de, ate, mais=geradoras | incluir)
    # Os leitores do previsto e do intervalo pedem todos os vínculos. app/escala/utils.py:2303,2358,2391
    todos = list(
        EscalaColaborador.objects.filter(colaborador_id=colab.pk)
        .select_related("tipo_escala", "posto")
        .order_by("-ativa", "-data_inicio", "pk")
    )
    return celulas, sorted(escalas, key=lambda e: e.data_inicio), todos


def hora_do_dna(valor):
    if valor is None:
        return None
    if isinstance(valor, str) and HORA_DNA.fullmatch(valor):
        return valor
    return NAO_VERIFICADO


def dna_do_dia(colab, dia, celulas, escalas, folgas=None):
    cel = celulas.get((colab.pk, dia))
    dna = (cel.dna or {}) if cel is not None else {}
    dono = alimentacao.vinculo_do_dia(colab.pk, dia, escalas, celulas=celulas)
    marcos = dna.get("marcos") or {}
    versao = dna.get("dna_versao")
    livre = dna.get("intervalo_livre")
    return dict(
        dia=dia,
        celula=cel.pk if cel is not None else None,
        trabalha=cel.trabalha if cel is not None else None,
        geradora=cel.escala_geradora_id if cel is not None else None,
        vinculo=dono.pk if dono is not None else None,
        dna_versao=versao if versao is None or type(versao) is int else NAO_VERIFICADO,
        dna_intervalo_livre=livre if livre is None or type(livre) is bool else NAO_VERIFICADO,
        dna_marcos={k: hora_do_dna(marcos.get(k)) for _, k in CelulaDia.chaves_do_turno()},
        previsto=minutos_previstos_do_dia(
            colab, dia, celulas=celulas, folgas=folgas, escalas=escalas,
        ),
        intervalo_declarado=intervalo_declarado_do_dia(
            colab, dia, celulas=celulas, folgas=folgas, escalas=escalas,
        ),
        cadastros=[
            dict(
                vinculo=ec.pk,
                tipo_escala=ec.tipo_escala_id,
                ciclo=codigo(ec.tipo_escala.tipo_ciclo, CICLOS),
                vigencia=[ec.data_inicio, ec.data_fim],
                cobre=alimentacao.vinculo_cobre_a_data(ec, dia),
                marcos_hi_hf_hii_hfi=ec.marcos_do_dia(dia, celulas=celulas),
            )
            for ec in escalas
            if (colab.pk == 820 and ec.pk in EC820)
            or alimentacao.vinculo_cobre_a_data(ec, dia)
        ],
    )


def linha_financeira(obj, extras=()):
    if obj is None:
        return None
    return {k: getattr(obj, k) for k in ("pk", *CAMPOS, *extras)}


def gravado(colab, mes, dia):
    consulta = DiaPago.objects.filter(colaborador_id=colab.pk, mes=mes, ano=ANO)
    consulta = consulta.filter(Q(data=dia, tipo=DiaPago.TIPO_DIA) | Q(tipo=DiaPago.TIPO_AJUSTE))
    linhas = [
        dict(
            linha_financeira(linha, ("data", "lavrado_em", "furo_apurado")),
            tipo=codigo(linha.tipo, {DiaPago.TIPO_DIA, DiaPago.TIPO_AJUSTE}),
            versao=codigo(linha.versao, {"motor", "oraculo"}),
            versao_motor=linha.versao_motor if CARIMBO.fullmatch(linha.versao_motor or "") else None,
        )
        for linha in consulta.order_by("tipo", "versao", "pk")
    ]
    mensal = FechamentoMensal.objects.filter(
        colaborador_id=colab.pk, mes=mes, ano=ANO,
    ).first()
    valor = linha_financeira(
        mensal,
        ("horas_extras", "turnos_abertos", "semanas_dsr_ok",
         "semanas_dsr_perdido", "derivado_em", "atualizado_em"),
    )
    if valor is not None:
        valor["status"] = codigo(mensal.status, STATUS_MENSAL)
    marcos = marcos_da_competencia(colab.empresa_id, mes, ANO)
    return dict(dia_pago=linhas, mensal=valor, marcos_competencia={k: marcos[k] for k in MARCOS})


def decisoes_vigentes(colab, de, ate):
    qs = DecisaoHE.objects.vigentes().filter(colaborador_id=colab.pk, data__range=(de, ate))
    return [
        dict(
            pk=d.pk, dia=d.data, estado=codigo(d.estado, DECISOES),
            origem=codigo(d.origem, ORIGENS_DECISAO), minutos=d.minutos_na_decisao,
            decidida_em=d.decidida_em, atualizada_em=d.atualizada_em,
        )
        for d in qs.order_by("data", "pk")
    ]


class Observacao:
    def __init__(self):
        self.juizos = []
        self.fatias = []
        self.reguas = {}
        self.convencoes = {}
        self.apuracao = None

    def perfil(self, frame, evento, retorno):
        if evento != "return":
            return
        codigo_frame = frame.f_code
        pai = frame.f_back

        if codigo_frame is regua_cct.get_motor_cct.__code__:
            # O caminho CLT pode retornar de regua_para antes de consultar sindicato.
            # app/core/regua_cct.py:350,362,428
            convencao = self.convencoes.pop(id(frame), None)
            if retorno is not None:
                locais = frame.f_locals
                self.reguas[retorno] = (locais["competencia"], bool(locais["ativa"]), convencao)
            return

        if retorno is None:
            return

        codigo_pai = pai.f_code if pai is not None else None
        if codigo_frame is regua_cct.regua_para.__code__:
            if codigo_pai is regua_cct.get_motor_cct.__code__:
                sind = frame.f_locals.get("sind")
                self.convencoes[id(pai)] = sind.pk if sind is not None else None
        elif codigo_frame is MotorBase._turnos_do_juiz.__code__:
            locais = frame.f_locals
            modo = {
                apurar_por_fatia.__code__: 1,
                perguntar_820.__code__: 2,
            }.get(codigo_pai, 0)
            self.juizos.append((
                locais["self"], locais["escala_colaborador"], locais["data_ini"],
                locais["data_fim"], retorno, modo,
            ))
        elif codigo_pai is apurar_por_fatia.__code__ and codigo_frame in CODIGOS_CALCULAR_MES:
            # Captura o retorno direto da fatia, incluindo os ajustes dos overrides.
            # app/ponto/services/fechamento.py:413
            locais = frame.f_locals
            self.fatias.append((
                locais["self"], locais["escala_colaborador"], locais["data_ini"],
                locais["data_fim"], retorno, ids_por_instante(pai.f_locals["batidas_fatia"]),
            ))
        elif codigo_frame is apurar_por_fatia.__code__:
            self.apuracao = retorno

    @contextmanager
    def ativo(self):
        anterior = sys.getprofile()
        try:
            sys.setprofile(self.perfil)
            yield
        finally:
            sys.setprofile(anterior)


def par_do_juiz(turno):
    return (
        turno.entrada.pk if turno.entrada is not None else None,
        turno.saida.pk if turno.saida is not None else None,
    )


def juizo_publicado(turno, vinculo):
    # Turno declara seis campos. O leitor de pausas recebe só turno. app/ponto/turnos.py:43,485
    indice = ids_por_instante(turno.batidas)
    return dict(
        dia=turno.data_turno, vinculo=vinculo, par=par_do_juiz(turno),
        entrada=marca(turno.entrada), saida=marca(turno.saida),
        aberto=turno.aberto, cruza_meia_noite=turno.cross_meianoite,
        fecho_posicional=NAO_VERIFICADO, saida_posicional=NAO_VERIFICADO, c9=NAO_VERIFICADO,
        pausas=[
            (marca_da_pausa(a, indice), marca_da_pausa(z, indice))
            for a, z in turnos.intervalos_do_turno(turno)
        ],
        marcas=[
            dict(
                marca(b), entrada=b is turno.entrada, saida=b is turno.saida,
                papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                interna_pelo_juiz=bool(getattr(b, "_intra_dur", False)),
            )
            for b in turno.batidas
        ],
    )


def par_publicado(motor, esc, periodo, dia, par, julgado):
    # O período carrega instantes e rubricas. app/ponto/motor_calculo_v2.py:208,2093
    # O mapa de decisões é lazy e carrega estados por data. app/ponto/motor_calculo_v2.py:1569
    decisoes = getattr(motor, "_he_decisoes", None)
    return dict(
        dia=dia, vinculo=esc.pk, par=par, entrada=periodo.entrada, saida=periodo.saida,
        aberto=periodo.turno_aberto, folga=periodo.folga_trabalhada,
        c9=NAO_VERIFICADO, estado=NAO_VERIFICADO,
        dia_juiz=julgado.data_turno if julgado is not None else NAO_VERIFICADO,
        par_juiz=par_do_juiz(julgado) if julgado is not None else NAO_VERIFICADO,
        saida_juiz=marca(julgado.saida) if julgado is not None else NAO_VERIFICADO,
        envelope=True if julgado is not None else NAO_VERIFICADO,
        grupo_he=NAO_VERIFICADO,
        previsto=motor._jornada_do_dia(dia) if dia is not None else None,
        intervalo_declarado=motor._intervalo_descontado_no_dia(dia) if dia is not None else None,
        decisao_lida=codigo(decisoes.get(dia), DECISOES) if decisoes is not None else NAO_VERIFICADO,
        decisao_aplicada=NAO_VERIFICADO,
        pausa_julgada=NAO_VERIFICADO, pausa_descontada=periodo.intra_descontada,
        intervalos_do_motor=periodo.intervalos_do_motor,
        intra_devida=NAO_VERIFICADO, intra_indenizada=periodo.minutos_intrajornada_indenizada,
        trabalhado=periodo.minutos_trabalhados, base=periodo.minutos_base_da_he,
        fim_base=periodo.saida_da_base_da_he, fora_janela=periodo.minutos_fora_janela,
        noturno_relogio=periodo.minutos_noturnos_relogio,
        noturno_legal=periodo.minutos_noturnos_legais,
        he50=periodo.minutos_extra_50, he100=periodo.minutos_extra_100,
        he100_feriado=periodo.minutos_extra_100_feriado,
        he50_noturna=periodo.minutos_extra_50_noturna,
        he100_noturna=periodo.minutos_extra_100_noturna,
        cauda_autorizada=NAO_VERIFICADO, cauda_autorizada_noturna=NAO_VERIFICADO,
        retirada_dobra=NAO_VERIFICADO, banco=NAO_VERIFICADO,
        pontas=NAO_VERIFICADO, particao=NAO_VERIFICADO,
    )


def publicar(obs, colab, dia, lote, emitir):
    if obs.apuracao is None or not obs.fatias:
        raise LookupError("apuracao_sem_fatias")
    ids = {b.pk for b in lote}
    instantes = set(ids_por_instante(lote))
    dias_decisao = {dia - UM, dia, dia + UM}

    for motor, esc, de, ate, julgados, modo in obs.juizos:
        selecionados = [
            t for t in julgados if t.data_turno == dia or any(b.pk in ids for b in t.batidas)
        ]
        consulta_820 = colab.pk == 820 and esc is not None and esc.pk in EC820 and modo == 2
        if not selecionados and not consulta_820:
            continue

        usadas = {b.pk for t in selecionados for b in t.batidas}
        # Este leitor publica separações pelo teto carimbadas no pareamento. app/ponto/turnos.py:190
        separacoes = [
            dict(
                data_turno=p["data_turno"], entrada=marca(p["entrada"]), saida=marca(p["saida"]),
                hi=p["hi"], hf=p["hf"], teto_min=p["teto_min"], vao_min=p["vao_min"],
            )
            for p in turnos.pares_separados_pelo_teto(julgados)
            if p["data_turno"] == dia or p["entrada"].pk in ids or p["saida"].pk in ids
        ]
        vinculo = esc.pk if esc is not None else None
        emitir(
            "JUIZ", modo=modo, fatia=[de, ate], vinculo=vinculo,
            motor=type(motor).__name__, envelope_max_s=turnos.ENVELOPE_FECHO_SEGUNDOS,
            atas_recusadas=sorted(d for d in julgados.atas_recusadas if dia - UM <= d <= dia + UM),
            turnos=[juizo_publicado(t, vinculo) for t in selecionados],
            pares_separados_pelo_teto=separacoes,
            marcas_sem_turno=[
                dict(
                    marca(b), papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                    eco=bool(getattr(b, "_eco_flush", False)),
                )
                for b in julgados.batidas if b.pk in ids and b.pk not in usadas
            ],
        )

    fechados = set()
    fechado_sem_id = False
    for motor, esc, de, ate, resultado, indice in obs.fatias:
        pares = [
            p for p in periodos_do_resultado(resultado)
            if resultado.dia_da_jornada.get(id(p)) == dia
            or localizar(p.entrada) in instantes
            or localizar(p.saida) in instantes
        ]
        if not pares and not de <= dia <= ate:
            continue

        data_regua, ativa, convencao = obs.reguas[motor]
        emitir(
            "REGUA", fatia=[de, ate], data_regua=data_regua, vinculo=esc.pk,
            motor=type(motor).__name__, ciclo=codigo(esc.tipo_escala.tipo_ciclo, CICLOS),
            versao_he=NAO_VERIFICADO, regua_excedente=motor.regua_excedente,
            regime=codigo(colab.empresa.regime_trabalhista, {"clt", "cct"}),
            cct_ativa=ativa, convencao_id=convencao,
            prorrogacao=motor.prorrogacao_noturna_pos5h, fator=motor.fator_hora_noturna,
            feriado=motor.eh_feriado(dia), dobra=motor._feriado_dobra_no_dia(dia),
            dobra_cadastrada=motor.feriado_em_dobra,
        )

        # O motor guarda os turnos do juiz usados no cálculo. app/ponto/motor_calculo_v2.py:2656
        juizes_por_par = {}
        for t in motor._turnos_juiz_calc:
            juizes_por_par.setdefault(par_do_juiz(t), []).append(t)

        for p in pares:
            dia_par = resultado.dia_da_jornada.get(id(p))
            par = (id_da_ponta(p.entrada, indice), id_da_ponta(p.saida, indice))
            candidatos = juizes_por_par.get(par, ())
            julgado = candidatos[0] if len(candidatos) == 1 else None
            if dia_par is not None:
                dias_decisao.add(dia_par)
            if dia_par == dia and p.saida is not None and not p.turno_aberto:
                if NAO_VERIFICADO in par:
                    fechado_sem_id = True
                else:
                    fechados.add(par)
            emitir("PAR", fatia=de, **par_publicado(motor, esc, p, dia_par, par, julgado))

        emitir("GRUPO", fatia=de, dia=dia, vinculo=esc.pk, membros=NAO_VERIFICADO)

    resultado = obs.apuracao.resultado
    emitir(
        "APURACAO",
        fechados_no_dia=NAO_VERIFICADO if fechado_sem_id else len(fechados),
        fatias_elegiveis=NAO_VERIFICADO,
        saldo_banco_motor_h=resultado.saldo_banco_horas,
        reflexo_dsr_motor_h=resultado.horas_reflexo_dsr,
        anomalias=len(resultado.anomalias),
    )
    emitir("DECISAO", linhas=decisoes_vigentes(colab, min(dias_decisao), max(dias_decisao)))


def perguntar_820(colab, dia, lote, escalas, montar):
    if colab.pk != 820:
        return
    por_id = {ec.pk: ec for ec in escalas}
    de, ate = dia - UM, dia + UM
    for pk in sorted(EC820):
        ec = por_id[pk]
        motor = montar(ec, de, ate)
        motor._turnos_do_juiz(lote, de, ate, ec.tipo_escala, ec, colab.pk)


def fabricar(colab, ini, fim, celulas, escalas, folgas, calendario, vinculo_em_memoria=False):
    def montar(esc, de, ate):
        previstos = {
            d for d in dias(de, ate)
            if esc.eh_dia_trabalho(d, celulas=celulas, folgas=folgas)
        }
        motor = regua_cct.get_motor_cct(
            colab, de, tipo_escala=esc.tipo_escala, feriados=calendario,
            datas_previstas_trabalho=previstos,
        )
        motor.celulas_alimentadas = celulas
        motor.folgas_alimentadas = folgas
        if vincu

[truncado em 20000 de 28097 caracteres]

_3181 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
