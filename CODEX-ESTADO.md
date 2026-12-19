# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 00:05** · publicado em **19/12/2026 00:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 00:05 · sessao 368020ce5fba · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir D5(c) e completar a prova dos N9 | onde: app/ponto/turnos.py:1289

**A. Aval**

- Conferem o dia 16/10, o vão de 180 min, a herança de 6 h, as L-085 e L-097 e os seis trechos do motor citados no laudo. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`)
- x_2 corrige a divergência factual. A main medida tem HE zero nos dois dias. A candidata acrescenta 120 + 627 = 747 min indevidos. A correção sustenta a decisão do aval. (`x_4_desenho.md:7-30`)
- Os 747 min são a quantidade gravada na decisão. A nova pendência efetiva depende da reapuração administrativa e está [nao verificado]. A porta existente comporta a redecisão. (`app/ponto/portas/he.py:178-250`)
- O hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 estão [nao verificado]. Isso impede certificar a versão implantada, sem alterar o destino do caso medido.

**B. Respostas aos três pontos de x_9**

1. **N9 — parcialmente respondido.** x_7 demonstra ausência das três configurações de janela entre os 248 colaboradores que cruzam. x_8 demonstra zero dos 19 pares com ambas as pontas afastadas pela L-084. Entretanto, o motor também julga as pontas extremas do **dia inteiro**, e o censo pertence à n1h. A ausência desse produtor na n1i permanece [nao verificado]. Os testes usam banco de teste e portas reais. Sua retirada ainda exige essa prova. (`x_7_janela_por_empresa.txt:3-10`, `x_8_prova_sem_produtor.md:2-8`, `app/ponto/motor_calculo_v2.py:1743-1795`, `app/ponto/tests/test_teto_vira_aviso.py:762-826`)

2. **Largura de D1 — respondida.** D3b declara a redução restritiva, inclusive no vão de sete horas. Somente col879 é alcançado nos 19 pares medidos. Cabe na PARADA 5 como redução da fatia, preservada a obrigação de registrar o saldo. D1 deve respeitar as precondições do envelope da véspera. (`x_5_brief_do_construtor.md:19-24`, `x_8_prova_sem_produtor.md:7-8`, `app/ponto/turnos.py:224-240`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

3. **test_x2 — não respondido.** O primeiro par de 870 min excede 732 e permanece aberto até a materialização final. `_vespera` encontra esse aberto e devolve `None`. O segundo par de 180 min recebe D+1. D1 conserva precisamente esse caminho, enquanto o teste exige D/D e 1.050 min em D. D5(c) mantém a divergência. É necessário aplicar a decomposição prevista em x_4, preservando o caso normativo na V3. (`app/ponto/turnos.py:1289-1294,1450-1469,1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:539-569`)

**C. Leis**

O motor intocado e a lista ao DP cabem no aval. O PRINCÍPIO 7b bloqueia regressões comprovadas, exige demonstrar ausência de produtor e cumprir o PRONTO. A retirada dos N9 permanece condicionada a essa demonstração. A lei escrita resolve a questão. (`CLAUDE.md:162-174,189-192`, `app/docs/LEIS.md:124,146`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, `test_x2`, controles, mutantes K1–K4, suíte inteira e DIFF das competências 10–12, incluindo HE recusada e dobra devida. O DIFF mede impacto. A bateria certifica pela regra. (`x_5_brief_do_construtor.md:24-29`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714`, `app/docs/LEIS.md:159`)

Execução e certificação final [nao verificado].

perguntas de lei: 0

## 19/12 00:03 · sessao 706cba5e19e4 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir o escopo da f18, medir a terceira classe e conferir os portões do pouso | onde: app/ponto/turnos.py:1218

**DECIDIDO PELA LEI — PRINCÍPIO e PARADA 3: opção B como recorte de código da f18, com registro explícito do saldo B3.** A liberação do pouso depende da medida ainda faltante e da certificação do escopo reduzido. A eventual cura compartilhada do juiz pertence à MOTOR-LE-O-TURNO. `CLAUDE.md:162-178,214-238`, `app/docs/CORTES.md:706`, `app/docs/BACKLOG.md:2538`.

## 1. Alcance da opção A sobre a folha

| Caminho | Alimentação e consumo |
|---|---|
| Motor — `turnos_via_autoridade` | Consulta `marcos_dna_periodo`, chama `parear_turnos` e transforma a resposta em períodos calculáveis. `app/ponto/motor_calculo_v2.py:515-554,578-579` |
| Motor — `_turnos_do_juiz` | Consulta `marcos_dna_periodo` e chama `turnos_de_batidas`, que chama `parear_turnos`. `app/ponto/motor_calculo_v2.py:970-998`, `app/ponto/turnos.py:1526-1544` |
| Juiz histórico | `_carregar_dias_das_batidas` alimenta `_turnos_do_colab_puro`, que chama o mesmo pareador. `app/ponto/turnos.py:3222-3226,1950-1961` |
| Fechamento | Calcula pelas fatias dos vínculos e consulta o juiz histórico. Grava horas, rubricas e turnos abertos. `app/ponto/services/fechamento.py:350-418,603-610,1215-1278,1417-1437` |
| Export | Lê o fechamento gravado e considera turnos abertos nas retenções. `app/folha/export.py:830-849,945-951,1096-1101` |

**Sim, A pode modificar dinheiro sem editar uma linha do motor.** A terceira classe demonstra precisamente esse alcance. `app/escala/utils.py:36-39,104-109`, `app/ponto/turnos.py:1217-1224`.

Contraexemplo pela regra:

- DNA congelado declara 08h–12h, sem pausa.
- Template declara 09h–18h, com pausa 12h–13h.
- Batidas E08h e S12h01, sem papel da ata que determine suas bordas.

O mapa histórico já contém `(08h, 12h, None, None)`. `_ivm_de` recupera indevidamente a pausa do template. A S12h01 pode ser absorvida como interna pelo empate entre distâncias. A cura pode convertê-la em saída externa, produzindo um turno fechado onde antes havia um aberto. `app/escala/utils.py:104-109`, `app/ponto/turnos.py:1217-1224,1363-1383`.

O adaptador entrega períodos diferentes ao motor, que retorna antecipadamente quando falta a saída. `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3094`.

| Classe | Alcance potencial da cura |
|---|---|
| Sem célula | Alimentação pelos marcos do vínculo dono. |
| Célula com marcos nulos | Distinção entre previsão do template e ausência de pausa declarada. |
| Célula com marcos, sem pausa declarada | Mudança direta no consumo do mapa que o motor já recebe. |

As três autoridades estão em `app/escala/alimentacao.py:240-259`, `app/escala/models.py:1245-1355` e `app/ponto/turnos.py:1217-1224`.

Valor financeiro efetivamente afetado nas três competências [nao verificado].

## 2. O que a opção B realmente devolve

O mutante `f17_b3` do anexo x_4 restaura três elementos da alimentação anterior:

- Importação de `batidas_apuraveis` e `parear_turnos`.
- Leitura dos quatro marcos de `ec.marcos_do_dia(d0)`.
- Pareamento do histórico inteiro com bordas e pausa fixas de `d0`.

Sítio da reversão: `app/ponto/management/commands/reconciliar_fantasmas.py:69-91`.

O resultado raspado já demonstra a consequência:

| Recorte | Resultado |
|---|---|
| Controle f17 | 100/101 verdes. Falha o sábado reduzido. |
| Mutante f17_b3 | 100/101 verdes. Sábado recuperado. Falha o RED do diagnóstico histórico. |

`x_5_recorte_f17.txt:1,4` (anexo), `app/ponto/tests/test_completude_marcos_do_dia.py:50-57`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`.

### Identidade com a main

A reversão isolada de B3 recupera a alimentação da f16. **Identidade integral com a main [nao verificado].**

Há uma alteração anterior, pertencente à F3, que sobrevive à reversão: `_abre` passa `t.data_turno` obrigatoriamente a `_eh_abertura`. Essa alteração é exercitada pelo R4 da madrugada. `app/ponto/management/commands/reconciliar_fantasmas.py:93-103`, `app/escala/utils.py:174-205`, `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

Para retirar também esse sítio da F3, seria necessário recuperar o texto anterior destes arquivos:

- `app/escala/utils.py:174-205`.
- `app/ponto/management/commands/reconciliar_fantasmas.py:93-103`.
- `app/escala/tests/test_abertura_dna.py:48`.
- `app/escala/tests/test_ancora_retroativa.py:128`.
- `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

O texto exato anterior à F3 [nao verificado].

### Catracas e baixas

A reversão isolada da f17 preserva a interface de `_eh_abertura` da F3. A chamada restaurada ao pareador está fora dos arquivos enumerados pela segunda catraca. `app/core/medida_turno_do_par.py:68-76,403-413`, `app/ponto/tests/test_contract_no_batida_date.py:292-293,410-456`.

| Medida | F17 | B isolada | Se retirar também o sítio 12 da F3 |
|---|---:|---:|---:|
| J | 39 | 39 | 40 |
| P | 85 | 85 | 85 |
| E | 55 | 55 | 55 |
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 51 | 51 | 51 |
| B1 | 48 | 48 | 48 |
| B2 menos B1 | 121 | 121 | 122 |

A última coluna é a recomposição das baixas descritas no anexo x_3. A conferência executada dessa variante está [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:410-456`, `app/core/tests/test_medida_turno_do_par.py:131-132,314-412,624-630`.

B1, B2, B4 e B4b possuem suas autoridades e correções independentes da alimentação de `_completude`. `app/ponto/services/esmeril_espelho.py:185-207`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-121`.

## 3. Destino do bloqueio B3

**B3 permanece como divergência de autoridade.** A reversão elimina a regressão do sábado e recupera o contraexemplo histórico identificado na f16. `x_5_recorte_f17.txt:1,4`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`.

Para pousar parcialmente, é preciso retirar expressamente B3 do PRONTO desta fatia e registrá-lo como saldo estrutural. A obra continua devedora do contrato de juiz único. `CLAUDE.md:162-170`, `app/docs/BACKLOG.md:1925`, `app/core/contratos_estruturais.py:225-231`.

### A completude participa de escrita?

Sim, **do conteúdo persistido do diagnóstico**.

- O comando obtém a completude e monta o detalhe. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188`.
- A decisão de encerrar depende do núcleo e da premissa de nascimento. `app/ponto/management/commands/reconciliar_fantasmas.py:224-239`.
- O detalhe compõe o motivo da retratação, a ocorrência e a descrição da auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:256-296`.
- A ocorrência chega à gravação de `FollowupChamado`. `app/chamados/reconciliador.py:650-669`, `app/chamados/services/nota.py:75-108`.

Portanto, a divergência pode alterar o texto gravado na trilha. A decisão de encerramento possui predicados próprios. `app/ponto/management/commands/reconciliar_fantasmas.py:224-296`.

Quantidade de diagnósticos divergentes efetivamente persistidos em produção [nao verificado].

## 4. ENTRADA-DE-OBRA e decisão de escopo

**1. JÁ FAZ?** Parcialmente. Existem o vínculo dono, a autoridade dos marcos do dia e a resposta explícita das pausas declaradas. O juiz histórico perde parte dessas respostas na alimentação e no consumo. `app/escala/alimentacao.py:240-259`, `app/escala/models.py:1245-1355`, `app/ponto/turnos.py:1898,1217-1224`.

**2. QUANTO AFETA?** O resultado fornecido é:

| Competência | Sem célula | Marcos nulos | Mudam pela variante literal | Mudam pela variante soberana |
|---|---:|---:|---:|---:|
| 10/2026 | 0 | 2 | 1 | 1 |
| 11/2026 | 0 | 5 | 2 | 1 |
| 12/2026 | 0 | 1 | 0 | 0 |
| Total de dias-colab | 0 | 8 | 3 | 2 |

São seis colaboradores distintos na classe de marcos nulos. `x_1_alcance.txt:3-26` (anexo).

Há uma limitação adicional: a sonda apresentada em x_2 filtra por `override_diferente` antes de classificar os dias. A identidade entre essa sonda e a execução de x_1 está [nao verificado]. O alcance sobre o universo inteiro, a terceira classe, os minutos e o dinheiro errado já exportado permanecem [nao verificado].

A ENTRADA-DE-OBRA exige menos de dez colaboradores **e** ausência de dinheiro errado exportado para a saída simples. O corte LACO-MEDE-IMPACTO exige também a medida em colaboradores e minutos antes da decisão definitiva do laço. `CLAUDE.md:233-238`, `app/docs/CORTES.md:706`.

**3. CABE NA ORIGEM?** Sim. A alimentação e o consumo devem ser corrigidos no juiz existente. A previsão conserva seu contrato com o template e a pausa declarada respeita a soberania da célula. `CLAUDE.md:11-16,126-132`, `app/docs/LEIS.md:59-60,71`, `app/escala/models.py:1282-1355`.

### Despacho pela lei

- **B é o recorte mínimo de código demonstrado para retirar a regressão criada pela f17.** O PRINCÍPIO obriga a resolver essa regressão e permite pouso parcial com saldo elegível registrado. `CLAUDE.md:163-170`. [nao verificado]
- A cura A amplia o alcance para leitores financeiros compartilhados. Seu destino técnico é a MOTOR-LE-O-TURNO, que já possui a fatia do dia do par. `app/docs/BACKLOG.md:2132,2538`, `CLAUDE.md:24-32`.
- A aprovação definitiva do pouso reduzido ainda depende da medição exigida pelo corte e da suíte verde. `app/docs/CORTES.md:706`, `CLAUDE.md:167-174`.
- A referência dos casos futuros é L-020 e L-085, conforme a LEI-AKITA 13. `app/docs/LEIS.md:71,119,138`, `CLAUDE.md:39-42`.

## 5. Fatos para o brief do construtor_f18

### ARQUIVOS e escopo

| Arquivo | Ato |
|---|---|
| `app/ponto/management/commands/reconciliar_fantasmas.py:69-91` | Restaurar o bloco de alimentação anterior, conforme mutante B3, incluindo a descrição correspondente. |
| `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159` | Retirar da entrega corrente o RED exclusivo de B3 e conservá-lo integralmente como caso de aceitação do saldo. |
| `app/docs/BACKLOG.md:1925` | Registrar a entrega parcial e o contrato remanescente. |
| `app/ponto/turnos.py:1217-1224,1950-1961` | Sítios da eventual cura pela obra dona. |

O saldo deve ter identificação explícita, por exemplo **B3 — alimentação histórica de `_completude`, 1 sítio, 1 RED pendente**. Seu volume em produção [nao verificado]. Os números de x_1 medem classes do juiz. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`, `CLAUDE.md:168-170`.

**Leitores e escritores**

O leitor direto de `_completude` é `Command.handle`. A autoridade de fechamento é o núcleo. A escrita passa pela retratação do chamado, ocorrência e auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188,224-296`, `app/chamados/reconciliador.py:650-669`.

### Testes e mutantes [nao verificado]

Os caminhos abaixo são os controles da entrega reduzida. A execução final da f18 está [nao verificado].

| Teste ou grupo | Mutante que deve cair | [nao verificado]
|---|---|
| `test_sabado_reduzido_completo_pela_fonte_unica` | Reaplicar a troca B3 da f17 com a alimentação histórica atual. `app/ponto/tests/test_completude_marcos_do_dia.py:50-57` |
| `test_dia_normal_intervalo_ainda_exigido` | Aceitar a S do almoço como saída final. `app/ponto/tests/test_completude_marcos_do_dia.py:59-68` |
| R4 da abertura na madrugada | Voltar a consultar os marcos da data civil em `_eh_abertura`. `app/ponto/tests/test_completude_marcos_do_dia.py:70-99` |
| A6 com dois dias e três períodos, A6 com três dias e quatro períodos | Restaurar `defaultdict(list)` e `append`. `app/ponto/tests/test_esmeril_espelho.py:184-204` |
| B2, retratação intercalada | Restaurar o acesso obrigatório `dia_por_pk[pk_por_instante[p.entrada]]`. `app/ponto/tests/test_esmeril_espelho.py:206-245` |
| F2, saídas noturnas, diurnas, offline e retratada | Remover a atribuição final do dia pelo juiz ou a retirada do motivo sem resposta. `app/api/tests/test_dia_da_batida_f2.py:99-158` |
| F3, desvio R1/R2 | Restaurar o agrupamento civil e os minutos restritos ao relógio do dia físico. `app/chamados/tests/test_desvio_escala.py:94-125` |
| B4, competências entregues | Retirar a consulta K6 do alcance adicional. `app/ponto/tests/test_abandono_nucleo.py:117-153` |
| B4b, consulta sob trava | Retirar a aquisição antecipada e ordenada das travas. `app/ponto/tests/test_abandono_nucleo.py:128-153` |
| F4, R1–R5 | Recuperar data civil na lacuna, sobrescrever o dia publicado pelo motor, reagrupar a autópsia por data civil ou ocultar período sem dia. `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-179` |

Conferir também paridade, universo das retratadas e concorrência do abandono. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:71-117`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:119-137`, `app/ponto/tests/test_lost_update_ausencia_c5.py:136-183,379-411`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72-93`.

**RED que acompanha o saldo:** `test_RED_diagnostico_usa_marcos_historicos_de_cada_turno`. Seu mutante é o pareamento fixo de `d0`. O anexo x_5 comprova sua falha nessa variante. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`, `x_5_recorte_f17.txt:4`.

## 6. Sonda somente leitura da terceira classe

O predicado usa a pausa crua do template que realmente alimenta o pareador, os marcos congelados da célula e a autoridade `pausas_do_dia`. Abrange também células cujos templates sofreram alterações após a geração. `app/ponto/turnos.py:1513-1523`, `app/escala/models.py:1336-1355`.

A intervenção em memória mede a sensibilidade à resposta explícita de pausa vazia, observando a guarda atual do mapa. A comparação inclui composição, bordas, situação aberta, intervalos e atribuição das batidas. `app/ponto/turnos.py:1217-1224,1952-1961,43,485-529,3105-3114`.

Executar em sessão Django com o envelope de leitura existente. Execução e resultados [nao verificado].

```python
import inspect
from collections import Counter, defaultdict
from datetime import timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto import turnos as juiz
from ponto.janelas import janela_fechamento

ANO = 2026
MESES = (10, 11, 12)

# app/ponto/turnos.py:1217-1224
# Variante exclusivamente em memoria.
fonte = inspect.getsource(juiz.parear_turnos)
alvo = "    def _ivm_de(b):\n"
assert fonte.count(alvo) == 1

codigo = compile(
    fonte.replace(
        alvo,
        alvo
        + "        dia = timezone.localdate(b.timestamp)\n"
        + "        if marcos_por_dia and dia in marcos_por_dia"
          " and dia in _sonda_dias:\n"
        + "            return []\n",
    ),
    "<sonda-classe-c>",
    "exec",
)


def variante(dias):
    contexto = dict(vars(juiz))
    contexto["_sonda_dias"] = frozenset(dias)
    exec(codigo, contexto)
    return contexto["parear_turnos"]


def ler(cid):
    # app/ponto/turnos.py:3140-3233
    return juiz._carregar_dias_das_batidas(
        [cid], None, None
    ).get(cid, ([], {}))


def assinatura(resposta):
    turnos, mapa = resposta
    por_dia = defaultdict(Counter)

    for pk, dia in mapa.items():
        por_dia[dia][("batida", pk)] += 1

    for t in turnos:
        por_dia[t.data_turno][(
            "turno",
            getattr(t.entrada, "pk", None),
            getattr(t.saida, "pk", None),
            tuple(
                (b.pk, bool(getattr(b, "_intra_dur", False)))
                for b in t.batidas
            ),
            t.aberto,
            t.cross_meianoite,
            tuple(juiz.intervalos_do_turno(t)),
        )] += 1

    return por_dia


@lru_cache(maxsize=None)
def janelas(empresa_id):
    return {
        mes: janela_fechamento(mes, ANO, empresa_id)
        for mes in MESES
    }


contagem = defaultdict(set)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ, READ ONLY"
        )

    ids = (
        juiz.batidas_apuraveis(None)
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    colaboradores = Colaborador.objects.filter(
        pk__in=ids
    ).values_list("pk", "empresa_id")

    for cid, empresa_id in colaboradores.iterator(chunk_size=100):
        base = ler(cid)

        dias_com_batida = set(base[1].values())
        alvos = {
            dia: mes
            for dia in dias_com_batida
            for mes, (ini, fim) in janelas(empresa_id).items()
            if ini <= dia <= fim
        }

        if not alvos:
            continue

        # Mesma extensao historica do carregador real.
        # app/ponto/turnos.py:3187-3217
        civis = [
            juiz.data_local(ts)
            for ts in juiz.batidas_apuraveis(cid)
            .values_list("timestamp", flat=True)
        ]

        inicio = min(civis) - timedelta(days=1)
        ultimo = max(civis)
        carga_ini, carga_fim = juiz.janela_com_pad(inicio, ultimo)

        celulas = celulas_do_periodo([cid], carga_ini, carga_fim)
        escalas = escalas_do_periodo_por_colab(
            [cid], carga_ini, ultimo,
            mais=[
                c.escala_geradora_id
                for c in celulas.values()
                if c.escala_geradora_id is not None
            ],
        ).get(cid, ())

        candidatos = set()

        for (_, dia), celula in celulas.items():
            if not (celula.dna or {}).get("marcos"):
                continue

            ec = vinculo_do_dia(
                cid, dia, escalas, celulas=celulas
            )
            if ec is None:
                continue

            mi, _ = juiz.marcos_do_template(ec.tipo_escala)

            if mi and not ec.pausas_do_dia(dia, celulas=celulas):
                candidatos.add(dia)

        medidos = candidatos.intersection(alvos)

        if not medidos:
            continue

        antes = assinatura(base)

        with patch.object(
            juiz, "parear_turnos", variante(candidatos)
        ):
            depois = assinatura(ler(cid))

        for dia in medidos:
            mes = alvos[dia]
            contagem[mes, "total"].add((cid, dia))

            if antes[dia] != depois[dia]:
                contagem[mes, "mudam_turno"].add((cid, dia))

for mes in MESES:
    print(f"COMP={mes:02d}/{ANO}")

    for medida in ("total", "mudam_turno"):
        casos = contagem[mes, medida]
        print(
            f"  {medida}"
            f" dias_colab={len(casos)}"
            f" colabs={len({cid for cid, _ in casos})}"
        )

print("FIM")
```

A sonda mantém a ancoragem civil e a guarda de segundo intervalo atuais. Mede a retirada do fallback de pausa nos dias classificados pela autoridade histórica antes da intervenção. O efeito da cura completa, os minutos e o DIFF financeiro estão [nao verificado]. `app/ponto/turnos.py:1217-1229,1952-1961`, `app/docs/CORTES.md:706`.

**Perguntas de lei novas: zero.** O encaminhamento é técnico, sob leis existentes. `CLAUDE.md:19-21,218-228`.

Nenhum arquivo foi criado, editado ou apagado.

## 19/12 00:03 · sessao 3789949511f5 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: concluir o núcleo determinável sem ampliar o ! e submeter as duas lacunas financeiras ao Ronald | onde: app/docs/CORTES.md:767

## 1. Lacuna A — crédito em jornada aberta

**Pergunta:** quando parte da jornada já foi paga, como acertar o intervalo da parcela fechada que recebe crédito posteriormente? (`x_2_contrato_f2.md:131-136`)

- **A:** conservar o crédito financeiro atual e encaminhar os conflitos ao DP.
- **B:** recompor a porção fechada conhecida, acertando uma única vez a pausa e o suprimido. (`x_3_brief_f2.md:57-60`)

### Custo medido em x_1

| Competência | Colabs/dias expostos | Colabs/dias comparáveis | Colabs/dias sem projeção completa | Fonte |
|---|---:|---:|---:|---|
| 10 | 55/86 | 49/76 | 8/10 | `x_1_custo.txt:12,24,28,29` |
| 11 | 72/103 | 66/92 | 8/11 | `x_1_custo.txt:64,76,80,81` |
| 12 | 112/176 | 109/170 | 5/6 | `x_1_custo.txt:116,128,132,133` |

A opção A tem delta financeiro zero. A opção B tem projeção completa em 338 dias dos 365 expostos. Os outros 27 dias permanecem pendentes de composição ou julgamento. (`x_1_custo.txt:12,24,28,29,64,76,80,81,116,128,132,133`)

| Competência | Crédito admitido, colabs/dias | Trabalhado creditado, min | Déficit candidato, min | Conflito com par pago, colabs/dias | Fonte |
|---|---:|---:|---:|---:|---|
| 10 | 54/74 | 21.576,5378 | 840 | 2/12 | `x_1_custo.txt:31,35` |
| 11 | 70/100 | 25.416,4186 | 790 | 3/3 | `x_1_custo.txt:83,87` |
| 12 | 112/175 | 45.890,571 | 1.320 | 1/1 | `x_1_custo.txt:135,139` |

### Opção B — minutos líquidos de diferença contra A

Os valores entre parênteses representam o volume absoluto quando este difere do delta líquido. (`x_1_custo.txt:23,25,26,75,77,78,127,129,130`)

| Competência | Colabs/dias com delta de rubrica | Rubricas diárias, minutos | Fonte |
|---|---:|---|---|
| 10 | 16/28 | HE50 −14,1508; intra +600; noturno +1.342,9592 (1.458,672); trabalhado +129,2299 (637,2757) | `x_1_custo.txt:23` |
| 11 | 18/20 | Intra +600 (720); noturno +2.201,6623; trabalhado +70,8252 (440,1786) | `x_1_custo.txt:75` |
| 12 | 34/39 | HE100 −116,5612; HE50 −360; intra +1.260 (1.380); noturno +2.515,5949; trabalhado −850,9768 | `x_1_custo.txt:127` |

| Competência | Rubricas mensais, minutos | Fonte |
|---|---|---|
| 10 | HE total −14,4, inteiramente HE50; intra +600; noturno +1.342,2 (1.457,4); DSR −2,358; trabalhado +128,4 (564); banco +201 (491,4) | `x_1_custo.txt:26` |
| 11 | Intra +600 (720); noturno +2.202; trabalhado +71,4 (441); banco −145,8 (223,8) | `x_1_custo.txt:78` |
| 12 | HE total −476,4, sendo HE100 −116,4 e HE50 −360; intra +1.260 (1.380); noturno +2.515,2; DSR −127,842; trabalhado −850,8; banco −373,8 | `x_1_custo.txt:130` |

### Exportador — valor A → valor B, em minutos

| Competência | Eventos alterados | Fonte |
|---|---|---|
| 10 | Adicional noturno 41.808,6 → 42.935,4; HE50 132 → 117,6; intrajornada 4.797 → 5.337 | `x_1_custo.txt:13,25` |
| 11 | Adicional noturno 51.886,8 → 54.088,8; intrajornada 6.214,8 → 6.814,8 | `x_1_custo.txt:65,77` |
| 12 | Adicional noturno 74.984,4 → 77.499,6; HE100 normal 116,4 → 0; HE50 505,8 → 145,8; intrajornada 10.374 → 11.634 | `x_1_custo.txt:117,129` |

Os demais eventos têm delta zero. A quantidade de linhas individuais alteradas no TXT e o custo em reais estão [nao verificado].

A recomposição ainda deixa pendências L-084 ou marco indeterminado de 7, 10 e 3 dias e pendências de vãos sem composição de 3, 1 e 3 dias, respectivamente. (`x_1_custo.txt:18-19,70-71,122-123`)

### Lei

**Lacuna aberta.** As candidatas respondem partes distintas da pergunta:

| Candidata | Limite da resposta |
|---|---|
| L-031 e complemento | Determinam o suprimido, sem estabelecer sua composição com parcela anteriormente paga. `app/docs/LEIS.md:79-81` |
| L-032 | Determina a dedução da pausa, sem indicar qual parcela do crédito a absorve. `app/docs/LEIS.md:82` |
| L-033 | Autoriza valorar dia com entrada e saída e furo de pausa, sem resolver a composição aberta. `app/docs/LEIS.md:83` |
| L-007 e L-095 | Estabelecem escrita e lavratura únicas, sem fórmula financeira de recomposição. `app/docs/LEIS.md:65,115` |
| L-115 | Resolve a saída posicional. `app/docs/LEIS.md:158` |
| L-131 | Resolve o destinatário após o último vão reconhecido, sem resolver a parcela anteriormente paga. `app/docs/LEIS.md:154` |
| R3 | Admite crédito de pares fechados, sem presumir saída. `app/docs/PROMPTS.md:1356-1358`; `app/docs/BACKLOG.md:1698` |
| Corte de validação | Decide o efeito da resposta validada ou recusada. A composição financeira permanece em aberto. `app/docs/CORTES.md:460` |

O volume supera o limiar do MENOS-E-MAIS nas três competências. A pergunta financeira deve subir ao Ronald. (`CLAUDE.md:175-180,233-239`; `x_1_custo.txt:28,80,132`)

## 2. Lacuna B — distribuição de pausa sem horário

**Pergunta:** quando existe somente a duração da pausa, de quais minutos da jornada deve sair o desconto? (`x_2_contrato_f2.md:138-143`)

- **A:** descontar primeiro da base HE, privilegiando o trecho diurno.
- **B:** distribuir proporcionalmente pelos trechos trabalhados, inclusive cauda e noturno. (`x_3_brief_f2.md:105-110`)

### Custo medido em x_1

| Competência | Colabs/dias das duas opções | Base HE sem distribuição, colabs/dias | Noturno sem distribuição, colabs/dias | Fonte |
|---|---:|---:|---:|---|
| 10 | 77/971 | 61/460 | 77/971 | `x_1_custo.txt:170,175-176,247` |
| 11 | 84/1.026 | 63/457 | 84/1.026 | `x_1_custo.txt:340,345-346,417` |
| 12 | 86/856 | 66/429 | 86/856 | `x_1_custo.txt:510,515-516,578` |

São 2.853 dias comparáveis, dos quais 1.346 apresentam também a questão da base HE. (`x_1_custo.txt:175-176,345-346,515-516`)

A sonda usa a hipótese B1 de indenização zero nas duas alternativas. A exposição com flag histórica True é de 921, 977 e 818 dias. A existência de fundamento cadastral que autorize sua ativação financeira está [nao verificado]. (`x_1_custo.txt:179,349,518`; `x_3_brief_f2.md:136`)

### Delta diário de cada opção contra a main

Valores em minutos.

| Rubrica | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Trabalhado | −58.260 / −58.260 | −61.560 / −61.560 | −51.360 / −51.360 |
| Intrajornada indenizada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Noturno | −1.281,5529 / −36.603,2326 | −1.488,2224 / −38.490,6719 | −1.534,293 / −32.255,2338 |
| Atraso | +632,52 / +632,52 | +233,13 / +233,13 | +1.065,59 / +1.065,59 |
| Saída antecipada | +476,79 / +476,79 | +407,37 / +407,37 | +172,5 / +172,5 |
| HE100 | 0 / 0 | 0 / 0 | 0 / +5,1484 |
| HE100 feriado | 0 / 0 | 0 / 0 | 0 / +5,1484 |
| HE100 noturna | 0 / 0 | 0 / 0 | 0 / −48,1433 |

Fontes das opções A/B por coluna: `x_1_custo.txt:169,246` (10); `x_1_custo.txt:339,416` (11); `x_1_custo.txt:509,577` (12).

### Delta mensal de cada opção contra a main

| Rubrica | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Trabalhado | −58.260 / −58.260 | −61.560 / −61.560 | −51.360 / −51.360 |
| Intrajornada indenizada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Noturno | −1.281,6 / −36.600,6 | −1.488 / −38.488,8 | −1.534,8 / −32.256,6 |
| Atraso | +633 / +633 | +234 / +234 | +1.066,2 / +1.066,2 |
| Saída antecipada | +476,4 / +476,4 | +406,8 / +406,8 | +172,8 / +172,8 |
| Banco de horas | −240 / −240 | 0 / 0 | 0 / 0 |
| HE total | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 feriado | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 noturna | 0 / 0 | 0 / 0 | 0 / −48,6 |

Fontes das opções A/B por coluna: `x_1_custo.txt:172,249` (10); `x_1_custo.txt:342,419` (11); `x_1_custo.txt:512,580` (12).

### Eventos do exportador — delta contra a main

| Evento | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Adicional noturno | −1.281,6 / −36.600,6 | −1.488 / −38.488,8 | −1.534,8 / −32.256,6 |
| Intrajornada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Atraso diurno | +1.109,4 / +1.109,4 | +640,8 / +640,8 | +1.239 / +1.239 |
| HE feriado | 0 / 0 | 0 / 0 | 0 / +5,4 |

Fontes das opções A/B por coluna: `x_1_custo.txt:171,248` (10); `x_1_custo.txt:341,418` (11); `x_1_custo.txt:511,579` (12).

### Quanto custa exclusivamente escolher B em vez de A?

| Competência | Base HE, min de relógio | Noturno diário legal, min | Adicional noturno exportável, min | Fonte |
|---|---:|---:|---:|---|
| 10 | +387,8824 | −35.321,6797 | −35.319 | `x_1_custo.txt:238-241` |
| 11 | +372,6913 | −37.002,4495 | −37.000,8 | `x_1_custo.txt:408-411` |
| 12 | +397,1418 | −30.720,9408 | −30.721,8 | `x_1_custo.txt:569-572` |

Em dezembro, B também altera HE100 em +5,1484 minutos diários e sua classificação noturna em −48,1433 minutos. O evento de feriado aumenta 5,4 minutos. (`x_1_custo.txt:570,572`)

A diferença entre as distribuições é de **103.041,6 minutos de adicional noturno exportável** nas três competências. (`x_1_custo.txt:241,411,572`)

HE total, HE100, sua parcela de feriado e sua parcela noturna são apresentadas individualmente, sem somá-las. O exportador trata as noturnas como subconjuntos e emite o adicional correspondente. (`app/folha/export.py:437-462`)

### Lei

**Lacuna aberta para duração escalar mista.**

| Candidata | Limite da resposta |
|---|---|
| L-032 | Determina o desconto total, sem localização da duração. `app/docs/LEIS.md:82` |
| L-097 | Classifica a cauda e a base HE, sem distribuir a pausa escalar. `app/docs/LEIS.md:117` |
| L-035 e L-036 | Determinam janela, prorrogação e conversão noturna, sem quantificar a parte escalar a retirar. `app/docs/LEIS.md:85-86` |
| L-093 | Determina proporção entre atraso e saída antecipada. `app/docs/LEIS.md:113` |
| RAMO2-B-C2 | Resolve a pausa de localização conhecida na cauda. `app/docs/PROMPTS.md:3071` |
| INTERVALO-TURNO-CURTO | Determina a incidência da duração acima de quatro horas. `app/docs/CORTES.md:719` |
| «Noturno como na base» | Remissão sem fórmula quantitativa localizada. `app/docs/PROMPTS.md:3718` |

**DECIDIDO PELA LEI L-032, L-035 e L-036:** em jornada inteiramente noturna, sem cauda, todo o desconto incide no noturno de relógio. Exemplo 22h–05h, pausa de 60: trabalhado 360, noturno de relógio 360. (`app/docs/LEIS.md:82,85-86`)

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710:** a pausa fixa desconta somente a interseção alcançada. A duração sem horário incide acima de quatro horas. (`app/docs/BACKLOG.md:1754`; `app/docs/PROMPTS.md:3990`; `app/docs/CORTES.md:719`)

Nos casos mistos, as duas opções superam o limiar do MENOS-E-MAIS. (`CLAUDE.md:233-239`; `x_1_custo.txt:176,346,516`)

## 3. Lacuna C — último gozo dentro de período fundido

**Pergunta:** onde registrar o suprimido quando o último intervalo está dentro de um único período fundido?

- **A:** registrar todo o déficit uma vez naquele período.
- **B:** exigir resolução administrativa da geometria antes da atribuição. (`x_2_contrato_f2.md:145-150`)

| Competência | Colabs/dias | Minutos por rubrica e eventos |
|---|---|---|
| 10 | [nao verificado em x_1] | [nao verificado] |
| 11 | [nao verificado em x_1] | [nao verificado] |
| 12 | [nao verificado em x_1] | [nao verificado] |

O x_3 informa zero ocorrências no censo integral, citando `x_4_censo.txt:1,38`. O censo original está [nao verificado]. (`x_3_brief_f2.md:120`)

Candidatas:

- L-131 resolve os vãos entre períodos distintos, inclusive o exemplo 0/0/30. (`app/docs/LEIS.md:154`)
- L-031 define o montante devido. (`app/docs/LEIS.md:80`)
- L-007 exige escrita única. (`app/docs/LEIS.md:65`)

O destinatário dentro da fusão continua indeterminado pelas três leis.

**DECIDIDO PELA LEI MENOS-E-MAIS:** manter a lacuna latente e adiar sua construção, diante do zero informado pelo x_3. (`CLAUDE.md:175-180,233-239`; `app/docs/CORTES.md:716`; `x_3_brief_f2.md:120-124`)

## 4. Alguma parcela do custo já foi entregue?

| Competência | Lacuna A entregue/guardada | Lacuna B entregue/guardada |
|---|---:|---:|
| 10 | 0/0 | 0/0 |
| 11 | 0/0 | 0/0 |
| 12 | 0/0 | 0/0 |

Os totais de exposição coincidem integralmente com o estrato `(False, False)`. Fontes A: `x_1_custo.txt:28,54,80,106,132,158`. Fontes B: `x_1_custo.txt:251,336,421,506,582,658`.

O juiz de entrega considera a existência de TXT vigente por empresa e competência. A guarda é consultada separadamente. (`app/folha/export.py:668-686`; `app/ponto/services/fechamento.py:1867-1889,1932-1944`)

Há registro de pagamento externo da competência 10 pelas empresas 2, 3 e 4 e de competência 11 exportada em outro contexto. A correspondência dessas empresas com a população do custo está [nao verificado]. (`app/docs/CORTES.md:617,718`; `app/docs/PROMPTS.md:2967`)

## 5. Bloqueio da F3 — alcance literal do `!`

**Os quatro sítios adicionais estão fora do aval demonstrado.**

O `!` de 10/12 diz:

> ! motor LIVRE no escopo de cada obra sob 4 invariantes (a) sem juiz novo (b) sem default fora do juiz nem data civil (sem dia = nao sei) (c) L-031/L-032/CLT 58 par.1, indenizacao SO pela flag (d) DIFF sombra + opus final.

`app/docs/PROMPTS.md:3700`. O complemento posterior da L-031 decide o batido a menor independentemente da flag (`app/docs/LEIS.md:80`).

O corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 delimita o objeto:

> todo sitio do motor que decide quanto do intervalo nao batido ou pre-assinalado sai do dia, e quem decide hoje

E estabelece a condição de pronto:

> motor com zero derivacao propria da pausa (contagem do mapa antes e depois)

`app/docs/CORTES.md:767`.

A LEI-AKITA 9 determina:

> ESCOPO DO AVAL E' LITERAL. Aval condicional que nao fecha na condicao = PAROU com o numero.

`CLAUDE.md:31-32`.

### Correspondência entre a entrega x_4 e a main

| Sítio referido em x_4 | Sítio na main | Decisão exercida |
|---:|---:|---|
| 1758 | `motor_calculo_v2.py:1749` | L-084 pelas pontas do par cru |
| 1799 | `motor_calculo_v2.py:1790` | L-084 pelas bordas do dia |
| 2285 | `motor_calculo_v2.py:2241` | L-084 na pontualidade |
| 3855 | `motor_calculo_v2.py:3851-3856` | Releitura da janela para pontualidade no 12x36 com escala |

A autoridade `_cadastro_nao_descreve` já existe em `app/ponto/motor_calculo_v2.py:2186-2202`. Os quatro sítios exercem julgamento de janela e pontualidade. A decisão financeira da pausa ocorre posteriormente, nos sítios objeto da refatoração. (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`)

O corte específico da L-084 manda perguntar ao juiz único, conservar o resultado da main e encaminhar o dia a Cadastro × Realidade. (`app/docs/PROMPTS.md:3996`)

## 6. É possível cumprir o contrato sem tocar esses sítios?

**Sim, quanto ao núcleo determinável da fatia 2.** A janela estabelece os limites que os cálculos financeiros da pausa recebem. A migração desses cálculos pode consumir a decisão do juiz preservando as chamadas vigentes da janela e da pontualidade. (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`; `app/docs/CORTES.md:767`)

O que se perde é a garantia adicional de executar uma única vez o predicado L-084. Suas chamadas atuais recebem contextos distintos, inclusive o par cru e as bordas do dia. A equivalência financeira de uma eventual unificação dessas chamadas está [nao verificado]. (`app/ponto/motor_calculo_v2.py:1749,1790,2226-2241`)

### De onde nasceu o RED?

O c71 já apontava «julgamento do dia repetido». (`app/docs/RELATO.md:10333,10340`)

O contrato x_2 exige uma decisão por pausa. O despacho x_5 especifica quatro derivações financeiras a retirar e limita expressamente os sítios do motor. (`x_2_contrato_f2.md:269-275`; `x_5_brief_f3.md:7-13,17`)

A entrega x_4 distingue dois testes: [nao verificado]

- B2, decisão financeira única, linha 323.
- B2, julgamento L-084 único, inclusive negativo, linha 330. (`x_4_entrega_f3.md:61-62`)

**O contador específico de avaliação única da L-084 é uma exigência adicional da volta.** A preocupação com julgamento repetido preexistia. O conteúdo integral da fixture B2 original do c71 está [nao verificado].

Os testes funcionais do c71, a decisão financeira única da pausa e a conservação integral da L-084 continuam exigidos. (`app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3996`)

## 7. Ordem única do próximo passo

1. **Construir já:** fechar a leitura única da pausa nos quatro sítios financeiros autorizados, preservar os valores da main nas classes pendentes e concluir o consumo pelo oráculo. A integração entregue e a identidade financeira ainda estão [nao verificado]. (`x_5_brief_f3.md:7-13`; `x_4_entrega_f3.md:5-9`)

2. **Ronald, pergunta A:** nos 365 dias expostos de jornada aberta, conservar os créditos atuais e encaminhar conflitos ao DP ou recompor a parte fechada? A recomposição medida cobre 338 dias e deixa 27 sem projeção completa. (`x_1_custo.txt:28-29,80-81,132-133`)

3. **Ronald, pergunta B:** nos 2.853 dias com duração sem horário, descontar primeiro da base HE e do diurno ou ratear? O rateio reduz adicionalmente 103.041,6 minutos de adicional noturno exportável frente à primeira opção. (`x_1_custo.txt:239-241,409-411,570-572`)

4. **Deixar registrada a lacuna C**, conforme o MENOS-E-MAIS e o zero informado no x_3. (`CLAUDE.md:233-239`; `x_3_brief_f2.md:120-124`)

5. **Conferir antes do pouso:** REDs, sete casos do c71, identidade L-084, consumo pelo oráculo e DIFF por rubrica e dono nas competências 10, 11 e 12. Caso permaneça como objetivo a execução única da L-084, pedir `!` específico para os quatro sítios adicionais. (`app/docs/CORTES.md:767`; `CLAUDE.md:189-192`)

**Resultado:** duas perguntas financeiras abertas. O núcleo determinável pode prosseguir dentro do aval vigente. A certificação da entrega permanece [nao verificado].

## 19/12 00:03 · sessao 942314a556ae · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite; opus verificar diff | onde: app/escala/services/cadastro_realidade.py:644

Construção dos três bloqueios concluída, com validação sintática dos quatro arquivos. Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

## Diff por função

- **B1 — `o_que_fazer`** recebe os estados por data já calculados pelo detalhe. A falta de permissão é identificada por `sem_portao`. Foi necessária uma alteração adicional no chamador para encaminhar esses estados. `app/folha/retrato_folha.py:1200`, `app/colaboradores/views.py:1091`
- **B2 — `_folgas_retidas_publicadas`** consulta o juiz mensal vigente, com cache por vínculo, ano e mês civil. Preserva o aviso quando o vínculo não é resolvido. `app/escala/services/cadastro_realidade.py:678-691`
- **B3 — `_folgas_retidas_publicadas`** inicia pela competência atual, consulta K6 e pula sua publicação quando entregue. A caminhada prossegue pelas anteriores abertas. `app/escala/services/cadastro_realidade.py:665-668`, `app/ponto/services/esmeril_espelho.py:47-54`

## RED-CERTO

| Caso | Motivo esperado do RED na base | Mutante proposto |
|---|---|---|
| B1 | O resumo acusa falta de acesso após a retirada da oferta. `app/folha/tests/test_dono_cadastral_do_dia.py:302` | Restaurar o critério de ausência do botão em `app/folha/retrato_folha.py:1200`. |
| B2 | A A11 de outubro sobrevive à correção cadastral. O selo verifica também `dias_na_lista`, o formato legado e outro mês civil do mesmo vínculo. `app/folha/tests/test_dono_cadastral_do_dia.py:592` | Retirar o `continue` que elimina o defeito resolvido em `app/escala/services/cadastro_realidade.py:690-691`. |
| B3 | A competência 12 entregue impede a leitura da 11 aberta. `app/folha/tests/test_dono_cadastral_do_dia.py:628` | Retirar `incluir_atual_entregue=True` de `app/escala/services/cadastro_realidade.py:665`. |

O selo anterior de F6 foi ajustado para exercitar diretamente o desempate com as assinaturas divergentes, preservando a prova do juiz vigente diante da filtragem antecipada de B2. `app/folha/tests/test_dono_cadastral_do_dia.py:664-717`

## Quem mais lê

- Gaveta da Folha — `app/colaboradores/views.py:1088-1103`.
- Lista admin e PDF — `app/escala/views.py:756-765`.
- Vigia e `dias_na_lista` — `app/chamados/services/vigia_fio.py:192-208`.
- Backfill do fio morto — `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82`.

LEI-AKITA: origem=app/escala/services/cadastro_realidade.py e app/folha/retrato_folha.py, testemunha=competencia_entregue, destinos_vigentes e o defeito mensal do vinculo, RED=app/folha/tests/test_dono_cadastral_do_dia.py, quem-mais-le=lista admin, PDF da lista e gaveta da Folha, juizes novos=0, padrao=juiz unico

Certificação RED-CERTO e comportamento em produção [nao verificado].

## 19/12 00:01 · sessao 37f799d9bce4 · - · - · origem=Ronald (tmux)

**B literal pode retirar a regressão da f17, mas resta o contrato B3 da F3.** `CLAUDE.md:162-170`; `app/docs/BACKLOG.md:1925`.

- Restaurar somente a alimentação anterior de `_completude`, conforme mutante B3 do anexo x_4. Preservar `_abre(t)` e `_eh_abertura(..., t.data_turno)`. O recorte x_5 demonstra que o sábado e os demais 99 testes passam, restando vermelho o RED B3. Identidade integral com main [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:69-128`; `app/escala/utils.py:174-205`.
- As duas catracas permanecem com os números publicados. A chamada ao pareador no reconciliador está fora dos arquivos das portas nomeadas e a alteração não contém nenhuma projeção civil. `app/core/medida_turno_do_par.py:68-76,200-230,403-413`; `app/ponto/tests/test_contract_no_batida_date.py:292-293`.
- Para retirar também o sítio 12 da F3, seria necessário recuperar o texto anterior de `_eh_abertura`, atualizar seus três chamadores e registrar R4 como saldo. A primeira catraca voltaria a J40, e o segundo `CLASSIFICAR` B2-B1 a 122, conforme as baixas descritas em x_3. Texto anterior exato e resultado dessa variante [nao verificado]. `app/escala/utils.py:174`; `app/escala/tests/test_abertura_dna.py:48`; `app/escala/tests/test_ancora_retroativa.py:128`; `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.
- O diagnóstico influencia conteúdo persistido. `_completude` alimenta `_motivo`, gravado na ocorrência do chamado e na auditoria. O núcleo e a premissa determinam se há fechamento. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188,224-239,256-296`; `app/chamados/reconciliador.py:650-669`; `app/chamados/services/nota.py:75-108`; `app/core/observ.py:152-162`.
- B3 continua sendo saldo de autoridade demonstrado pelo RED. Seu volume em diagnósticos de produção está [nao verificado]. A eventual entrega parcial deve preservar esse saldo explicitamente, conforme o precedente do BACKLOG. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`; `app/docs/BACKLOG.md:1925`; `CLAUDE.md:168-170`.

Nenhum arquivo foi alterado.

## 19/12 00:01 · sessao 8fa9810f648b · - · - · origem=Ronald (tmux)

Numeração verificada pela estrutura da transcrição de `x_1_custo.txt`, com 659 linhas, contando a linha vazia inicial. Mapas de linhas, custos diários, mensais e do exportador, deltas absolutos e diferença B−A enviados ao agente principal.

As exposições das duas lacunas estão integralmente no estrato `(False, False)`. Portanto, nenhuma empresa-competência afetada estava entregue ou guardada na medição (`x_1_custo.txt:28,54,80,106,132,158,251,336,421,506,582,658`; `app/ponto/services/fechamento.py:1896,1911,1932-1944`).

A lacuna c não foi medida em `x_1_custo.txt`. O zero consta da declaração de x₃, que referencia `x_4_censo.txt:1,38`. O censo original está [nao verificado].

## 19/12 00:01 · sessao 7417491c0c62 · - · - · origem=Ronald (tmux)

- **Lacuna A:** falta regra de composição financeira da pausa em jornada aberta. L-031 e L-032 determinam montante e dedução, L-007 e L-095 a escrita única, L-115 a saída posicional e L-131 o destinatário depois do último vão. R3 admite crédito de pares fechados sem presumir saída. Nenhuma dessas regras determina a composição entre parcela anteriormente paga e crédito admitido. (`app/docs/LEIS.md:65,79-82,115,154,158`, `app/docs/PROMPTS.md:1356-1358`, `app/docs/BACKLOG.md:1698`)

- **Lacuna B:** L-032 determina a dedução, L-097 classifica a cauda, L-035/L-036 governam a régua noturna e o corte do turno curto define incidência acima de quatro horas. Falta a distribuição quantitativa da duração escalar mista. A remissão «noturno como na base» também carece de fórmula. (`app/docs/LEIS.md:82,85-86,117`, `app/docs/CORTES.md:719`, `app/docs/PROMPTS.md:3718`). **DECIDIDO PELA LEI L-032, L-035 e L-036:** toda a dedução é noturna quando a presença descontável é integralmente noturna, sem cauda. Para pausa localizada, desconta-se a interseção alcançada. (`app/docs/BACKLOG.md:1754`, `app/docs/PROMPTS.md:3990`)

- **Lacuna C:** a L-131 resolve a atribuição entre períodos distintos, mas não explicita o destinatário dentro da fusão. L-031 define o montante e L-007 a escrita única. (`app/docs/LEIS.md:65,80,154`). **DECIDIDO PELA LEI MENOS-E-MAIS:** diante do zero informado em x_3, manter lacuna registrada, sem construção ou pergunta agora. (`CLAUDE.md:175-180,233-239`, `app/docs/CORTES.md:716`). O x_1 de custo não publica o censo C.

- **Entregues:** os estratos `(False, False)` de x_1 demonstram zero protegidos no custo medido. A entrega utiliza K6, TXT vigente, e a condição paga tem autoridade distinta. (`app/ponto/services/fechamento.py:1867-1915,1932-1944`, `app/folha/export.py:668-707`). Há registros de pagamento da 10 pelas empresas 2/3/4, da 11 já paga e de comp. 11 exportada, mas a vinculação aos casos do custo está [nao verificado]. (`app/docs/CORTES.md:617,694,718`, `app/docs/PROMPTS.md:2967`)

- **Escopo:** o aval de 10/12 torna o motor livre *no escopo de cada obra*, sob quatro invariantes. O corte de 18/12 restringe a refatoração a decisões da pausa não batida ou pré-assinalada, exigindo zero derivações próprias da pausa. O corte anterior de L-084 manda perguntar ao juiz único `_cadastro_nao_descreve` e conservar o resultado da main. (`app/docs/PROMPTS.md:3700,3996`, `app/docs/CORTES.md:767`). A extensão para os quatro sítios de julgamento da janela/pontualidade não resulta expressamente desses textos. Aplica-se a literalidade da LEI-AKITA 9. (`CLAUDE.md:31-32,189-192`)

## 19/12 00:00 · sessao c0db1f78b982 · - · - · origem=Ronald (tmux)

**A opção A pode mexer na folha sem alteração de `motor_calculo_v2.py`.** O motor utiliza `parear_turnos` por duas portas:

- `turnos_via_autoridade` fornece os marcos de `marcos_dna_periodo` e transforma os turnos em períodos calculáveis. `app/ponto/motor_calculo_v2.py:515–554,578–579`, `app/ponto/adaptador_motor.py:61–81`.
- `_turnos_do_juiz` consulta o mesmo fornecedor e chama `turnos_de_batidas`, que chama o pareador. Sua resposta alimenta a atribuição diária e o cálculo de intrajornada. `app/ponto/motor_calculo_v2.py:970–998,2599–2609,3233–3279`, `app/ponto/turnos.py:1526–1544`.

O fechamento utiliza ambos os caminhos, grava horas e rubricas e encaminha os valores ao export. Também consulta o juiz histórico para calcular sobras e turnos abertos que determinam retenções. `app/ponto/services/fechamento.py:350–418,603–610,1215–1278,1417–1437`, `app/folha/export.py:830–849,945–951,1096–1101`.

A terceira classe apresenta risco direto. O fornecedor já retorna a 4-tupla do DNA sem pausa. `_ivm_de` descarta sua resposta vazia e recupera a pausa crua do template. Isso pode absorver uma saída verdadeira e produzir um período aberto, cujo cálculo retorna antecipadamente. `app/escala/utils.py:104–109`, `app/ponto/turnos.py:1217–1224,1363–1383`, `app/ponto/motor_calculo_v2.py:3044–3049`. O valor efetivamente afetado nas competências solicitadas permanece [nao verificado].

Para a sonda, o predicado da terceira classe é célula com marcos preenchidos, `ec.pausas_do_dia(dia, celulas=celulas)` vazio e `marcos_do_template(ec.tipo_escala)[0]` presente. A última condição identifica precisamente o fallback do pareador. `app/escala/models.py:1336–1355`, `app/ponto/turnos.py:1513–1523`.

A comparação deve consultar o histórico apurável inteiro sob transação somente leitura, atribuir competências pelas janelas das empresas e executar uma variante em memória de `_ivm_de` que retorna `[]` para os dias candidatos. A assinatura compara atribuição de PKs, entrada, saída, composição, abertura e intervalos julgados. `app/ponto/turnos.py:2992–3054,3140–3233,485–529`, `app/ponto/janelas.py:48–69`. Execução e contagens [nao verificado].

Há uma restrição importante no anexo x_2. A sonda apresentada filtra previamente os dias por override diferente. O anexo x_1 não identifica a versão executada. A equivalência das contagens fornecidas com todo o universo apurável está [nao verificado].

## 19/12 00:00 · sessao f12c86691dbf · - · - · origem=Ronald (tmux)

**Os quatro sítios não estão abrangidos pelo aval vigente.** O `!` de 10/12 é literalmente limitado ao “escopo de cada obra” (`app/docs/PROMPTS.md:3700`). O corte de 18/12 delimita a pergunta a “quanto do intervalo nao batido ou pre-assinalado sai do dia” e exige “zero derivacao propria da pausa” (`app/docs/CORTES.md:767`). A LEI-AKITA 9 exige escopo literal (`CLAUDE.md:31-32,189-192`).

Correspondência dos sítios da candidata com a main:

| x_4 | Main | Função |
|---:|---:|---|
| 1758 | 1749 | L-084 pelas pontas do par cru |
| 1799 | 1790 | L-084 pelas bordas do dia |
| 2285 | 2241 | L-084 na pontualidade |
| 3855 | 3851-3856 | Releitura da janela pelo 12x36 com escala |

Todos em `app/ponto/motor_calculo_v2.py`. O predicado compartilhado já existe nas linhas 2186-2202.

**O núcleo determinável pode avançar.** A janela fornece os limites antes de o 12x36 e o Comercial calcularem a pausa (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`). É possível migrar a decisão financeira preservando as chamadas anteriores. Perde-se a garantia de execução única do predicado L-084. Impacto financeiro e desempenho [nao verificado].

**Origem do RED:** o c71 já registrava “julgamento do dia repetido” (`app/docs/RELATO.md:10333,10340`). O contrato exige decisão única **da pausa**, enquanto x_4 distingue expressamente o RED financeiro da linha 323 do RED da L-084 única, inclusive negativa, da linha 330. Este segundo contador é exigência específica da volta. O conteúdo integral da fixture B2 original [nao verificado].

Preservar os testes funcionais do c71 e a identidade financeira de L-084, obrigatória pelo corte (`app/docs/PROMPTS.md:3996`), completar motor e oráculo nos sítios autorizados e submeter os quatro sítios adicionais ao Ronald em separado.

## 19/12 00:00 · sessao e3acd65f8554 · - · - · origem=Ronald (tmux)

**Decisão para a f18:** reduzir o escopo para retirar a regressão do sábado. A cura compartilhada do juiz tem como dona a MOTOR-LE-O-TURNO. O pouso parcial depende dos demais portões e da declaração do saldo. `CLAUDE.md:158-174`, `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`.

- **Já faz?** A autoridade diária existe, mas o pareador perde a informação de pausa vazia. `app/escala/models.py:335`, `app/ponto/turnos.py:1218`.
- **Quanto afeta?** O anexo x_1 mostra oito dias em seis colaboradores, três dias alterados pela variante literal e dois pela variante soberana. Terceira classe, minutos e dinheiro errado exportado [nao verificado]. O corte exige medir colaboradores e minutos antes da decisão definitiva de laço. `app/docs/CORTES.md:706`.
- **Cabe na origem?** Sim, no juiz compartilhado. Corrigir apenas o consumidor criaria derivação concorrente. `CLAUDE.md:11-16`, `app/docs/LEIS.md:59-60`.

O mutante B3 documentado em x_4 recupera o pareamento da f16. Ele preserva a alteração da f16 em `_eh_abertura`, que recebe `t.data_turno`. Portanto identidade integral com a main [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:93-102`, `app/escala/utils.py:174-205`.

O contrato global permanece vermelho e o saldo deve continuar registrado. `app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:429`, `app/ponto/tests/test_contract_no_batida_date.py:622-625`.

A cura do juiz, quando demonstrado o alcance exigido, deve integrar a obra MOTOR-LE-O-TURNO, que já possui o dia do par e alterações previstas no mesmo arquivo. `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`, `app/docs/CORTES.md:704`, `app/docs/CORTES.md:710`. O corte da competência 11 aplica-se ao escopo da cura do teto. `app/docs/CORTES.md:714`, `CLAUDE.md:30-31`.

Nenhuma lei nova é necessária. `CLAUDE.md:193-203`.

## 18/12 23:59 · sessao d46296cc4897 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: Code rodar suite inteira | onde: app/ponto/services/fechamento.py:2019

## BLOQUEIO

Nenhum identificado dentro do aval e do diff fornecido. A cópia está sem `.git`, portanto a identidade do hash e a integralidade do diff contra a base permanecem [nao verificado].

## Verificação

**1. Escopo.** O diff fornecido altera exclusivamente os dois invalidadores autorizados e acrescenta 13 testes. Nenhuma linha de produção fora do escopo no anexo. `app/ponto/services/fechamento.py:2019`, `:2034`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:31`.

**2. Empresa, competência e juiz.**

- `invalidar_previsto` pergunta pela competência de cada mensal com `previsto_em` preenchido. `app/ponto/services/fechamento.py:2027`.
- `invalidar_fechamento` pergunta por cada competência atravessada pelo intervalo do fato. `app/ponto/services/fechamento.py:2070`.
- Ambos resolvem a empresa pela FK atualmente gravada do colaborador e consultam a mesma cadeia existente, `empresas_com_competencia_guardada` → `empresas_exportadas_no_escopo` → `marcos_da_competencia` → K6. `app/ponto/services/fechamento.py:1932`, `:1886`, `:1910`, `app/folha/export.py:668`.

| Caso | Resultado pela leitura |
|---|---|
| Transferência concluída | A empresa de destino decide. O mensal pertence ao colaborador. `app/ponto/models.py:410`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:212` |
| TXT revogado | Libera ambos. O TXT anterior não ressuscita. `app/folha/export.py:699` |
| Várias competências | Cada competência recebe sua própria decisão. `app/ponto/services/fechamento.py:2028`, `:2073` |
| Sem mensal | Nenhum registro criado ou alterado. `app/ponto/services/fechamento.py:2027`, `:2075` |
| Exportada fora da guarda | Continua invalidável, conforme L-113. `app/ponto/services/fechamento.py:1940`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145` |

Existe uma limitação anterior à obra: a janela do fato pode usar a empresa em cache na instância, enquanto a guarda consulta a FK gravada. O teste de transferência usa o dia 15, pertencente à mesma competência nos dois cortes. `app/ponto/services/fechamento.py:1982`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:23`, `:212`.

Ocorrência adicional em produção [nao verificado].

**3. Competência aberta.** Em execução serial e sem erro SQL, conserva-se a seleção da base para competências livres, inclusive aquelas com TXT revogado. A exclusão introduzida depende exclusivamente da guarda existente. `app/ponto/services/fechamento.py:2027–2031`, `:2073–2081`.

**4. Erros SQL.** O previsto ganhou savepoint próprio e continua propagando a exceção ao signal, que registra WARNING. O derivado mantém os savepoints por competência, o WARNING e o retorno zero em caso de falha. `app/ponto/services/fechamento.py:2026`, `:2072`, `:2088`, `app/escala/signals.py:144–150`.

**5. Consultas adicionais por gravação de escala.** Contagem estática em relação à base, considerando empresa existente e execução bem-sucedida.

| Situação | Delta esperado de consultas de dados |
|---|---:|
| Nenhum mensal com previsto | 0 |
| Mensais somente fora da chave da guarda | +1 |
| Mensal na chave, empresa sem TXT | +6 |
| Mensal guardado e outro livre | +7 |
| Somente mensal guardado | +6 |

Há ainda dois comandos de controle transacional por chamada dentro de um atomic. O custo se acumula por gravação no lote. `app/ponto/services/fechamento.py:2026–2031`, `:1886–1915`, `app/folha/export.py:699`, `app/folha/models.py:203`, `app/escala/views.py:642`, `app/colaboradores/services/vinculo.py:490`.

Nenhuma quebra demonstrada de catraca. Contagem SQL efetiva e catracas fora do recorte [nao verificado].

**6. Gravado da 09.** Os dois updates alcançam apenas carimbos das linhas livres. A linha guardada fica fora do update e nenhum motor é invocado pelos invalidadores. `app/ponto/services/fechamento.py:2031`, `:2073–2081`. O teste compara a linha inteira e seu hash. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:118–119`. Preservação efetiva em produção [nao verificado].

**7. RED e mutantes.** O placar fornecido registra 380 testes verdes, 11 REDs na base e nove mutantes mortos. `x_3_provas.txt:1–11`. [nao verificado]

| Linha do teste novo | Motivo esperado do RED | [nao verificado]
|---|---|
| 99, 122 | Alteração da linha protegida |
| 128, 145 | Invalidação indevida da empresa ou competência guardada |
| 158, 175 | Invalidação antes da revogação ou na chave deslocada |
| 185 | Contagem indevida na sonda |
| 212 | Desrespeito à guarda da empresa gravada |
| 229, 246, 268 | Ausência das novas consultas onde se injeta o erro |
| 287, 307 | Controles esperados verdes também na base |

Referência: `app/ponto/tests/test_previsto_zerado_sem_guarda.py`, nas linhas indicadas. Os motivos correspondem às asserções por leitura. Tracebacks individuais [nao verificado].

**8. Classes de reprovação.**

- Juiz duplicado e derivação paralela: nenhuma introdução identificada. `app/ponto/services/fechamento.py:2029`, `:2073`.
- Escritor fora da porta: ambos permanecem no dono declarado. `app/folha/tests/test_chokepoint_folha_gate.py:72`.
- Relógio fora da borda: chamadas de `timezone.now()` mantidas nos updates. `app/ponto/services/fechamento.py:2031`, `:2081`.
- Selo sem mordida: há REDs funcionais e controles de falha SQL. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99`, `:229`.
- Ordem de trava: nenhuma aquisição explícita de trava acrescentada. `app/ponto/services/fechamento.py:2026–2031`, `:2072–2081`.

## FILA — 4

1. **BACKLOG autorizado:** concorrência com primeira exportação ou transferência. `app/ponto/services/fechamento.py:2022`, `:2053`.
2. **BACKLOG autorizado:** aprovar, reabrir e reabrir período em competência exportada. `app/ponto/services/fechamento.py:1633`, `:1681`, `:1803`.
3. **Mutante faltante:** deslocar somente o UPDATE do previsto para fora do savepoint. M9 retira a proteção das consultas também, portanto sua morte não prova isoladamente a proteção do UPDATE. `app/ponto/services/fechamento.py:2031`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229–287`.
4. **Medir custo SQL em lote**, inclusive com mensal guardado persistentemente carimbado. `app/ponto/services/fechamento.py:2028`, `app/escala/views.py:642`.

**Próximo passo:** suite inteira da cópia c16, conforme `bin/suite.sh:30`. Resultado [nao verificado].

Nota de procedimento: uma janela de leitura de `app/escala/signals.py:1` excedeu o limite pedido. Nenhum arquivo foi criado, editado ou apagado.

## 18/12 23:55 · sessao 794488ff23e5 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 9 | proximo: devolver ao construtor na mesma obra | onde: app/folha/retrato_folha.py:1201

A volta cura os quatro contraexemplos específicos de x_10, mas ainda apresenta três falhas de contrato nos leitores. Os produtores dos estados descritos abaixo existem no código. A ocorrência nominal desses novos contraexemplos em produção está [nao verificado].

## BLOQUEIA

### B1 — O resumo ainda confunde indisponibilidade da ação com falta de permissão

A cura de `sem_acesso` chegou à retenção individual. O resumo da gaveta continua usando outro critério.

**Contraexemplo:** um editor autorizado consulta o Retrato que publicou Plano de Folgas. Depois da correção cadastral, o C19 deixa de oferecer aquela ação. A consulta dos destinos vigentes devolve uma lista vazia. O resumo acrescenta «Sem acesso à tela da ação», apesar de o editor possuir a permissão devida.

A porta normal de correção cadastral permite produzir essa sequência. `app/escala/views_plano_folgas.py:162-176`, `app/folha/portas_retencao.py:297-304`, `app/folha/retrato_folha.py:1196-1202`

O detalhe distingue a ausência de destino pelo estado devolvido pelo C19. O resumo decide pela ausência do botão. `app/folha/retrato_folha.py:1103-1110`

**BLOQUEIA pelo contrato de apresentação e autorização.** O selo novo verifica `sem_acesso` na publicação individual e sua ausência na fotografia, deixando esse caminho do resumo escapar. `app/folha/tests/test_dono_cadastral_do_dia.py:261-300`

### B2 — A terceira competência aberta pode conservar uma A11 falsa indefinidamente

**Contraexemplo:** em dezembro, a competência 10 permanece aberta e contém aviso cadastral publicado em outubro. O administrador cadastra a folga daquele vínculo e mês. O defeito deixa de existir pela autoridade vigente. A lista continua lendo o aviso gravado. [nao verificado]

- A correção normal grava a folga e promove o rejulgamento cadastral. `app/escala/views_plano_folgas.py:162-176`, `app/escala/folgas.py:344-349,369-375,387-396`
- A relavra automática do Retrato visita somente a competência anterior e a atual. `app/folha/retrato_folha.py:1487-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79`
- O leitor novo alcança fotografias mais antigas e aceita o aviso gravado sem conferir seu defeito atual. `app/escala/services/cadastro_realidade.py:659-683`
- Se a A11 estiver isolada, o desempate encerra a iteração antes de consultar o juiz atual. `app/escala/services/cadastro_realidade.py:1309-1318`

Assim, mesmo após sucessivas relavras automáticas, a lista pode continuar mandando cadastrar uma folga cadastrada. A assinatura também alimenta `dias_na_lista` como CADASTRO. `app/escala/services/cadastro_realidade.py:678-681,1376-1383`

**BLOQUEIA pela L-099 e pelo caso obrigatório de encerramento do aviso após a correção do defeito.** O aumento do universo de leitura introduziu um consumo permanente de fotografias fora do universo de atualização automática. `app/docs/LEIS.md:124`, `app/escala/models.py:1388-1397`

### B3 — Competência atual entregue esconde a anterior aberta

**Contraexemplo:** competência 12 entregue por K6, competência 11 ainda aberta, com aviso publicado no Retrato. [nao verificado]

O Esmeril começa na atual inclusive quando entregue e retrocede à anterior aberta. Já o leitor das A11 datadas interrompe a caminhada antes de entregar qualquer janela. Portanto, a A11 da competência 11 desaparece. `app/ponto/services/esmeril_espelho.py:47-54,70-78`, `app/escala/services/cadastro_realidade.py:663-669`

A porta de exportação recebe empresa, mês e ano escolhidos e registra o TXT daquela competência. A entrega é julgada por tripla, sem depender da entrega das competências anteriores. `app/folha/views.py:112-136,277-281`, `app/folha/export.py:693-706`

**BLOQUEIA pela cobertura obrigatória das competências abertas.** O selo de três competências cobre a entrega intermediária, deixando escapar a entrega da atual. `app/folha/tests/test_dono_cadastral_do_dia.py:552-571`

A existência dessa configuração de entregas na frota fornecida está [nao verificado].

## FILA

| Achado | Contraexemplo e fundamento |
|---|---|
| F1 — Fotografia ausente | Sem fotografia ou sem aviso conhecido, a lista fica calada quanto à A11 datada. Uma exceção no novo leitor pode derrubar a lista inteira. `app/escala/services/cadastro_realidade.py:659-669,1093-1097` |
| F2 — C11 e A11 simultâneas | Um dia do beco pode apresentar as duas assinaturas. O consumidor deduplica o par, mas a tela conserva ambas. A combinação sem mocks está [nao verificado]. `app/escala/services/cadastro_realidade.py:598-608,1376-1383` |
| F3 — União de linhas | A união concatena datas e tarefas, conservando `dias` e `saldo` de uma das partes. `app/folha/retrato_folha.py:1040-1048` |
| F4 — Permissão da lista admin | O leitor autorizado a consultar Cadastro x Realidade pode receber oferta do Plano sem permissão para editá-lo. A guarda do POST permanece válida. Saldo já destinado ao Esmeril em x_2. `app/escala/views.py:758-766`, `app/escala/views_plano_folgas.py:25-32,132-135` |
| F5 — Entrega parcial | Havendo TXT vigente com colaborador retido fora dele, K6 exclui a competência inteira. Saldo reconhecido em x_2. `app/folha/views.py:228-238`, `app/folha/export.py:700-706`, `app/ponto/services/esmeril_espelho.py:50-51` |
| F6 — Destino da A11 agregada | A lavra mede o EC de ontem. Se hoje começa outro vínculo, a agregada preservada continua oferecendo o posto e mês de hoje. O selo verifica a existência das duas assinaturas, sem verificar o destino da agregada. Deficiência da oferta preexistente. `app/escala/services/cadastro_realidade.py:873-874,1215-1228`, `app/folha/tests/test_dono_cadastral_do_dia.py:476-482` |
| F7 — Legenda HTML desatualizada | O PDF foi corrigido, mas o HTML continua descrevendo as assinaturas A como retrato da vigia. A A11 datada agora nasce também do Retrato da Folha. `app/templates/escala/cadastro_x_realidade.html:18`, `app/escala/services/cadastro_realidade.py:677-681,1420-1421` |
| F8 — Leitor da validação | O bloco «assinaturas no cadastro x realidade» continua lendo apenas o `por_colab` da lavra. Pode omitir uma A11 existente somente na nova lista datada. `app/chamados/services/validacao.py:1364-1375` |
| F9 — Custo da retenção agregada | A consulta do defeito mensal passou a ocorrer também quando `com_motivos_por_dia=False`. Há cache por vínculo/mês, mas cada chave consulta `FolgaDia`. Custo efetivo de frota [nao verificado]. `app/folha/fora_da_folha.py:221-227,257-258`, `app/folha/portas_retencao.py:348-352`, `app/escala/models.py:1393-1397` |

## X_10 — bloqueios anteriores, um a um

| Bloqueio | Veredicto nesta volta |
|---|---|
| B1 — Retenção individual comunica ação errada | **Curado.** Distingue ausência de destino e falta de permissão, conserva o fio e devolve o aviso. `app/folha/portas_retencao.py:353-358`, `app/folha/fora_da_folha.py:355-365` |
| B2 — Supressão indevida da agregada | **Curado quanto à supressão.** Exige identidade do vínculo e mês medidos. Permanece F6 quanto ao destino da agregada. `app/escala/services/cadastro_realidade.py:1126-1133,1215-1228` |
| B3 — Universo de apenas duas competências | **Curado para a terceira competência aberta consecutiva.** A ampliação apresenta os novos bloqueios B2 e B3 deste laudo. `app/escala/services/cadastro_realidade.py:659-669` |
| B4 — Ordem cadastral falsa após desempate | **Curado no contraexemplo original.** Resposta BATIDA ou ESTRUTURA elimina a A11 datada. Resposta `None` conserva o aviso. `app/escala/services/cadastro_realidade.py:1336-1345` |

Os sete bloqueios históricos reproduzidos dentro de x_10 ficam assim.

| Bloqueio histórico | Resultado |
|---|---|
| Segundo juiz do fio | Curado no escritor. `app/folha/portas_retencao.py:383-407` |
| Data escondida | Curado no HTML e PDF da lista. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1436-1444` |
| C14 consulta dia errado | Curado. A presença da C14 obriga o ramo que deriva `dia` da chave da iteração. `app/escala/services/cadastro_realidade.py:1311-1339` |
| Fotografia vence juiz atual | Curado na discordância da F6. A fotografia isolada apresenta B2 deste laudo. `app/escala/services/cadastro_realidade.py:1312-1343` |
| Relavra de entregue | Descartado como bloqueio pela decisão x_2, conforme a natureza da projeção. `app/folha/models.py:284-305` |
| Substituição da ação de outra causa | Curado. A prioridade da ausência parcial permanece. `app/folha/portas_retencao.py:14-17,383-403` |
| Ausência de publicação | Curado para avisos plurais existentes no universo percorrido. Permanece B3 deste laudo. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:663-681` |

## 1. UM DONO

O resultado esperado para os dois dias da medida fornecida é:

| Dia | Resumo e detalhe da Folha | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 · CADASTRO · 16/12 |

Fundamento em `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1206`. Resultado efetivo após o pouso [nao verificado].

- **Escritor:** preserva fio e verbo recebidos do C19. O aviso cadastral é publicado separadamente. `app/folha/portas_retencao.py:369-407`
- **Resumo e detalhe:** compartilham os rótulos da publicação, com o defeito de autorização B1. `app/folha/retrato_folha.py:1121-1127,1192-1206`
- **PDF e Raio-X da Folha:** exibem o LED com os donos agregados e suas contagens. A ação operacional individual de cada data não integra essas apresentações. `app/folha/views_retrato.py:440-459,535-542`
- **Retenção individual:** o fio colab sem endereço administrativo conserva a indicação de responder à pergunta. `app/folha/fora_da_folha.py:47-57,355-365`

O Vigia continua dando precedência à porta do C19. A classificação cadastral da lista atua nos dias sem porta. `app/chamados/services/vigia_fio.py:644-667`

## 2. SEMÂNTICA

| Campo | Escritor, significado e leitores |
|---|---|
| `dono` da linha | Fio agregado da pessoa, escrito em `montar_linhas`. Consumido por `fio_da_linha`, baldes e LED. `app/folha/retrato_folha.py:478-491,1331-1353` |
| `fio`, `dono` da tarefa | Saída operacional C19 e balde correspondente. Consumidos pela agregação, apresentação diária e retenção individual. `app/folha/portas_retencao.py:383-403`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência e, quando aplicável, turno e alvo. Consumido pela gaveta para consultar o destino vigente. `app/folha/portas_retencao.py:149-153,247-267,397-403` |
| `enderecos` | Ofertas estruturadas, enriquecidas com EC/posto quando há Plano de Folgas. `app/chamados/services/tarefa_do_dia.py:925-950`, `app/folha/portas_retencao.py:390-403` |
| `destinos` | Referências resumidas tela/id, mantidas para o acervo. `app/folha/portas_retencao.py:394-403` |
| `aviso_cadastral` | Classificação L-099, data, vínculo, posto e texto. Consumido pela Folha e pela A11 datada. `app/folha/portas_retencao.py:369-381,411-417`, `app/escala/services/cadastro_realidade.py:668-681` |
| `avisos_cadastrais` | Projeção plural do aviso diário, também aceita no formato legado. `app/folha/retrato_folha.py:1272-1276,1365-1366` |
| `tarefas_retencao` | Acervo das publicações diárias e bloqueios do export. `app/folha/retrato_folha.py:1332-1355` |

A data do aviso é a da célula retida. O Plano usa o mês civil dessa data. `dia_do_turno` é transportado separadamente para localizar a operação quando necessário. `app/folha/export.py:1373-1374`, `app/folha/portas_retencao.py:149-153,369-378`, `app/escala/services/cadastro_realidade.py:865-869`

Os dois vocabulários de dono mantêm significado próprio. `app/folha/portas_retencao.py:374-384`

## 3. FOTO

| Caso | Comportamento |
|---|---|
| Fotografia antiga com aviso plural | Recupera o aviso. Na ausência do EC gravado, consulta o vínculo histórico em lote. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:671-681` |
| Fotografia anterior aos avisos e tarefas | Conserva o fio agregado e os mecanismos legados. `app/folha/retrato_folha.py:478-491,1096-1099,1141-1143` |
| Linha mista | Exibe a distribuição de datas por dono. Cor e filtro continuam pertencendo ao balde agregado da pessoa. `app/folha/retrato_folha.py:603-629,660-664` |
| União | Concatena publicações e agrega o fio das partes. Permanece F3. `app/folha/retrato_folha.py:1037-1048` |
| DP sem edição de escala | Retira o link do Plano. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1133-1137` |
| Usuário sem permissão de Retrato | A consulta retorna um queryset vazio. `app/colaboradores/views.py:981-991` |
| Colaborador sem vínculo | Não publica o aviso de folga indefinida. O C19 pode publicar a ação de vínculo. `app/folha/portas_retencao.py:18-20,346-352`, `app/chamados/services/tarefa_do_dia.py:778-784` |

A lista A11 independe dos `enderecos` operacionais. Se faltar o vínculo recuperável, apresenta «Sem vínculo publicado para o dia». `app/escala/services/cadastro_realidade.py:673-681,865-872`

## 4. LISTA

**C15 saiu inteira desta funcionalidade.** A assinatura nova utiliza A11 no produtor, no registro do juiz e na apresentação. A ocorrência `MatrizC15Test` pertence a outro selo. `app/escala/services/cadastro_realidade.py:677-681,1279`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`

A medida fornecida contém 500 dias com aviso, dos quais 401 pertencem a pessoas já presentes pela A11 agregada. Isso não demonstra identidade de vínculo e mês entre as assinaturas. Cobertura efetiva dos 500 dias após o pouso [nao verificado]. `x_4_medida.txt:1-3`, `app/escala/services/cadastro_realidade.py:1217-1222`

O desempate F6 volta ao juiz atual ou reaproveita a resposta atual da C11. A C14 usa a data da própria iteração. `app/escala/services/cadastro_realidade.py:1319-1343`

**Consumidores de `dias_na_lista`:**

- **Reatamento:** conserva seu universo próprio, consultando diretamente o produtor C11 e exigindo pai LIMBO na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- **Alarme:** uma A11 datada pode retirar um dia sem porta do fio morto e encaminhá-lo para `fio_do_admin`. A A11 obsoleta do bloqueio B2 também pode provocar essa retirada indevida. `app/chamados/services/vigia_fio.py:196-208,268-279`
- **Disputa/backfill:** o comando seleciona dias classificados como `sem_porta`. A inclusão na lista pode retirar candidatos. A execução do comando é sob ordem. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82,539`, `app/config/crons.py:888-889`

A exclusão usa corretamente K6 por empresa e competência. O defeito está na caminhada quando a atual já foi entregue, conforme B3. `app/folha/export.py:693-706`, `app/ponto/services/esmeril_espelho.py:47-54`

## 5. DINHEIRO

**Nenhuma mudança direta de minuto, fechamento ou conteúdo do TXT foi identificada.**

1. A geração do TXT obtém a apuração em somente leitura e chama `classificar_export`. `app/folha/views.py:182-188`
2. A classificação consulta o retentor vigente, que lê as células julgadas. `app/folha/export.py:1096-1101,1356-1392`
3. A publicação cadastral é posterior à classificação e à obtenção dos dias retidos. `app/folha/fora_da_folha.py:150-169,218-258`
4. As rubricas do TXT continuam saindo dos fechamentos e da seleção de entrada. `app/folha/export.py:826-850`
5. O cron do Retrato chama o lavrador, cujo escritor atualiza `RetratoFolha.linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

A medição monetária de escala certa consulta `assinaturas_do_colab` diretamente. A nova identidade da A11 somente é registrada quando o chamador fornece o dicionário `medida`. `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:115-119`

Igualdade de minutos e hashes da frota em produção [nao verificado].

## 6. LEIS

A **L-129 permanece vigente**. A precedência do colaborador com pergunta exigível continua dentro do C19. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814-847`

A **L-099** continua atribuindo ao CADASTRO o defeito de folga, inclusive antes da paridade das batidas. A inconsistência remanescente está no consumo da fotografia descrito em B2. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:98-110`

O predicado da **C11** mantém célula indefinida, pergunta viva sem porta, defeito mensal e condições de âncora terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`

A F6 conserva sua autoridade. O caso de A11 isolada fica fora da consulta de desempate. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:1312-1336`

## 7. SELO

O recibo fornecido em `x_9_red_mutantes.txt:1-8` registra controle de 263 testes verdes e morte dos seis mutantes B1–B4, D1 e D2. [nao verificado]

Os testes mordem comportamento e dados, incluindo preservação do fio, autorização, vínculo histórico, cardinalidade e consulta ao juiz. Também conferem texto e links no HTML e PDF. `app/folha/tests/test_dono_cadastral_do_dia.py:216-300,422-464,573-614`

**Limites da certificação:**

- A fixture da disputa respondida inclui o chamado-container, produzido normalmente pela emissão de disputa. Porém, força veredito, DNA, ata e protestos mediante atualização direta. Reprodução integral pelos escritores naturais [nao verificado]. `app/chamados/services/disputa_emissao.py:602-628`, `app/folha/tests/test_dono_cadastral_do_dia.py:87-116`
- O selo B2 verifica cardinalidade das assinaturas, deixando escapar o destino da agregada em F6. `app/folha/tests/test_dono_cadastral_do_dia.py:476-482`
- O selo B3 cria fotografias diretamente e não cobre a correção cadastral seguida das relavras automáticas. `app/folha/tests/test_dono_cadastral_do_dia.py:552-571`
- A combinação C11 usa oferta DP artificialmente suprimida. Reprodução equivalente sem mock [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:679-702`

**Os 13 vermelhos da volta h:** os três motivos de reprovação estão removidos na fonte atual. Desapareceram a derivação pelo carimbo, o `except-pass` e os imports diretos das ofertas pela retenção individual. `app/escala/services/cadastro_realidade.py:1126-1133`, `app/folha/fora_da_folha.py:352-365`

A execução integral dos selos sobre f4j está [nao verificado]. A captura das variáveis do laço está presente na cópia. `app/folha/tests/test_dono_cadastral_do_dia.py:283-284`

## 9. LAVRA DO ESMERIL

Os dois campos são justificáveis como testemunhas necessárias para a supressão segura da A11 agregada.

- `medido_ate` identifica o fim efetivamente medido, independente do instante de gravação.
- `ecs_a11` identifica o vínculo que efetivamente produziu a assinatura, inclusive sem células.

Ambos provêm da medição existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283`

O escritor continua sendo `lavrar` → `gravar_lavra`, com o snapshot como autoridade. `app/ponto/services/esmeril_espelho.py:348-382`

### Censo dos leitores de `ler_lavra`

| Leitor | Lavra antiga sem os campos novos |
|---|---|
| Cadastro x Realidade | Conserva as duas A11 quando houver agregada e datada. `app/escala/services/cadastro_realidade.py:1126-1133,1215-1228` |
| Aplicação da proposta | Lê `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Lê `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Lê `por_colab` e o vínculo atual. Permanece F8. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Consomem as assinaturas anteriores normalmente. `app/ponto/services/pautas_do_esmeril.py:57-61` |
| Pauta semanal | Lê `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API da mensageria | Seleciona explicitam

[truncado em 20000 de 23700 caracteres]

## 18/12 23:38 · sessao c0f5100098d2 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e volta intermediaria | onde: bin/tests/test_pista_admissao.sh:752

## Entrega

| Arquivo | Linhas |
|---|---:|
| `bin/pista.sh` | 312 |
| `bin/pista_roda.sh` | 152 |
| **Produção** | **464** |
| `bin/tests/test_pista_admissao.sh` | 762 |

A meta D13 foi excedida. A produção inclui publicação indivisível, retenção, leitura concorrente de recibos e diagnóstico administrativo, além da preparação e execução preservadas do predecessor. O selo incorpora integralmente as 129 linhas dos predecessores, os dublês e os 16 casos. `bin/pista.sh:112-201`, `bin/pista_roda.sh:34-145`, `bin/tests/test_pista_admissao.sh:553-683`.

**Execução local:** 16 casos passaram. Os 16 mutantes abaixo foram exercitados individualmente e todos devolveram rc 1 por `AssertionError`. Certificação independente pelo Code, inteira de pouso e APROVA-DIFF [nao verificado]. `bin/tests/test_pista_admissao.sh:280-762`.

### Decisões da implementação

- Peso padrão oito, FIFO por ordem de publicação e reserva ponderada sob a mesma exclusão. `bin/pista.sh:130-182`.
- `docker run` anexado, imagem conferida por ID, credenciais e montagens preservadas, captura direta do log. `bin/pista_roda.sh:34-112`.
- Reserva conservada diante de morte do dono, término inconclusivo ou falha de limpeza. `bin/pista.sh:98,185-201`, `bin/pista_roda.sh:136-145`.
- Ping conserva as posições antigas, acrescenta os pesos e repete a data no final para atender à expressão regular do cliente. `bin/pista.sh:279-291`, `bin/suite.sh:501-512`.
- SHA novo exige oito caracteres ou mais para atender ao formato do cliente. IDs históricos de sete continuam consultáveis. `bin/pista.sh:22,76-82,130-133`.
- A migração inicial mantém 200 terminados em `runs`. As consultas resolvem IDs exatos nas duas pastas. `bin/pista.sh:68-82,112-127,185-238`.

O estado persistido acrescenta `peso`, `ordem`, `dono` e `cancelando`. `.ordem` guarda o contador de publicação. O diagnóstico reutiliza `resumo`, e a reserva reutiliza `inicio`. `.pedido-*` constitui armazenamento temporário da publicação. `bin/pista.sh:50,56,157-170,185-201`, `bin/pista_roda.sh:136-145`.

**LEI-AKITA** — origem `bin/pista.sh` e `bin/pista_roda.sh`, testemunha `peso` e `inicio`, RED `bin/tests/test_pista_admissao.sh`, demais leitores conforme censo, juízes novos 0.

## Instalação e volta

1. **Medir e guardar.** Medir duas horas por pista antes da troca, com suites/hora, duração média, latência de estado e carga. Guardar cópias, modos e hashes do par instalado e inventário dos recibos. A migração com 5.566 entradas está exercitada em `bin/tests/test_pista_admissao.sh:490-516`. Medidas reais [nao verificado].

2. **Fechar os produtores.** Uma pista por vez. Pausar ACORDA pela porta `bin/pausar.sh`, suspender despachos manuais e fechar novas entradas, inclusive canais de sessões SSH existentes e produtores locais. Conferir a pausa e a geração. `bin/pausar.sh:34-42,74-91`, `bin/acorda.py:217-243`. Configuração administrativa efetiva [nao verificado].

3. **Drenar a geração antiga.** Com a entrada fechada, comprovar que a unidade administrativa contendo todos os produtores e descendentes está vazia. Conferir pedidos sem rc e containers de jobs e auxiliares. Quando essa contenção for desconhecida, usar reinicialização controlada com entradas persistentemente desabilitadas, conferência do novo boot e do daemon reiniciado. O selo usa os predecessores fornecidos, com trava herdável representando a contenção. Exercita suspensão antes de `mkdir`, durante `setsid` e na coleta Docker. `bin/tests/test_pista_admissao.sh:553-683,686-722`. Barreira real [nao verificado].

4. **Trocar o par e migrar.** Instalar `bin/pista.sh` como `$HOME/pista/pista.sh` e `bin/pista_roda.sh` como `$HOME/pista/roda.sh`, ambos executáveis. Sob a barreira, executar:

   ```bash
   env -u SSH_ORIGINAL_COMMAND "$HOME/pista/pista.sh" --arquiva
   ```

   Conferir rc, hashes, inventário dos recibos e limite de 200 terminados. O selo compara o par byte a byte, migra e consulta recibos antigos e novos. `bin/pista.sh:259-278`, `bin/tests/test_pista_admissao.sh:723-734`.

5. **Conferir e reabrir.** Testar ping, estado e um pedido de certificação em oito, conferindo espera, log e certificador antes da reabertura. Repetir na segunda pista. Soltar a pausa do ACORDA e realizar a medição posterior de duas horas. `bin/tests/test_pista_admissao.sh:280-304,437-451`, `bin/pista_certifica.sh:48-119`. Certificação real, reabertura, medidas e RELATO [nao verificado].

6. **Volta.** Caso B já tenha sido publicado, voltar e certificar seu cliente primeiro. Fechar pela mesma barreira, drenar e executar: [nao verificado]

   ```bash
   env -u SSH_ORIGINAL_COMMAND "$HOME/pista/pista.sh" --volta
   ```

   A conferência das colisões precede os movimentos. Em erro, preservar ambos os lados. Conferir inventário, restaurar o par anterior com seus modos e hashes, testar recibos pelo predecessor e reabrir. A prova local inclui colisão e leitura dos recibos após restauração. `bin/pista.sh:259-278`, `bin/tests/test_pista_admissao.sh:735-750`. Volta real [nao verificado].

### Reserva inconclusiva

Fechar a entrada e estabelecer a barreira do passo 3. Identificar o ID exato e comprovar que executor, descendentes e eventual operação pendente do daemon perderam a possibilidade de lançar o job. Preservar os logs e o resultado comprovado. Conferir remoção da cópia e sucesso do `git worktree prune`.

Sob `.admissao`, publicar `resumo`, `fim` e, por último, `rc` por arquivos temporários seguidos de rename. Preservar um rc existente. Sem prova do resultado real, registrar infraestrutura 71. Usar 130 para cancelamento confirmado. Executar `--arquiva` após resolver os pendentes e conferir novamente estado, espera, log e peso. `bin/pista.sh:33,50,112-127,203-238,259-278`, `bin/pista_roda.sh:62-112`.

Reconciliação real [nao verificado]. A causalidade do rc 137 concorrente com cancelamento e a eficácia de um kill anterior ao nascimento tardio do container permanecem no saldo do contrato integral do `cancela`. A reserva continua conservada. `bin/pista.sh:240-257`, `bin/pista_roda.sh:75-112`.

## Mutantes

Cada bloco é aplicável isoladamente sobre a entrega. Os casos indicados falharam por asserção na execução local.

### 01. Restaurar duas vagas fixas — caso01

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -176,7 +176,7 @@
     fila = [o for o in ds if not (o / "inicio").exists()]
     if not fila or min(fila, key=ordem) != d:
         return False
-    if medida(ds)[0] + peso(d) > capacidade:
+    if sum((o / "inicio").exists() for o in ds) >= 2:
         return False
     grava(d / "inicio", agora())
     return True
```

### 02. Separar conferência e reserva — caso02

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -178,7 +178,6 @@
         return False
     if medida(ds)[0] + peso(d) > capacidade:
         return False
-    grava(d / "inicio", agora())
     return True
 
 
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -132,6 +132,7 @@
             if admite(R, capacidade):
                 break
         time.sleep(INTERVALO)
+    grava(R / "inicio", agora())
     try:
         rc, resumo = suite() [nao verificado]
         grava(R / "resumo", resumo)
```

### 03. Ordenar pelo ID textual — caso03

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -174,7 +174,7 @@
 def admite(d, capacidade):
     ds = ativos()
     fila = [o for o in ds if not (o / "inicio").exists()]
-    if not fila or min(fila, key=ordem) != d:
+    if not fila or min(fila, key=lambda o: o.name) != d:
         return False
     if medida(ds)[0] + peso(d) > capacidade:
         return False
```

### 04. Aceitar peso impossível — caso04

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -143,8 +143,6 @@
         else:
             raise Recusa(f"pista: opcao desconhecida: {op}", 64)
     with trava():
-        if par > nucleos():
-            raise Recusa("pista: peso excede os nucleos")
         segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True).strip()
         t = datetime.strptime("2000" + segundo, "%Y%m%d%H%M%S")
         while True:
```

### 05. Converter falha de nproc em cancelamento — caso05

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -127,7 +127,7 @@
                 if peso(R) > capacidade:
                     raise Recusa("peso excede capacidade atual")
             except Recusa as e:
-                terminal(R, 71, str(e))
+                terminal(R, 130, str(e))
                 return
             if admite(R, capacidade):
                 break
```

### 06. Retirar exclusividade do ID — caso06

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -149,7 +149,7 @@
         t = datetime.strptime("2000" + segundo, "%Y%m%d%H%M%S")
         while True:
             id = t.strftime("%m%d%H%M%S") + "_" + sha[:8]
-            if not any(os.path.lexists(raiz / id) for raiz in (RUNS, ARQUIVO)):
+            if True:
                 break
             t += timedelta(seconds=1)
             if t.year > 2000:
```

### 07. Aceitar PID reciclado — caso07

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -62,7 +62,7 @@
 
 def dono_vivo(d):
     dono = le(d / "dono")
-    return bool(dono and dono == identidade(dono.split()[0]))
+    return bool(dono and identidade(dono.split()[0]))
 
 
 def jobs():
```

### 08. Liberar peso pela morte do dono — caso08

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -96,7 +96,7 @@
 
 
 def medida(ds):
-    voo = sum(peso(d) for d in ds if (d / "inicio").exists())
+    voo = sum(peso(d) for d in ds if (d / "inicio").exists() and dono_vivo(d))
     return voo, sum(peso(d) for d in ds) - voo
 
 
```

### 09. Publicar rc 130 antecipadamente — caso09

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -245,7 +245,7 @@
             print(f"pista: {id} ja terminou rc={rc}")
             return
         grava(d / "cancelando", agora())
-        if not (d / "inicio").exists():
+        if True:
             terminal(d, 130, "cancelado")
             print(f"pista: {id} cancelado")
             return
```

### 10. Interpretar inspect recusado como ausência comprovada — caso10

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -93,8 +93,11 @@
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
-    status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
-                     "pista_" + id).split()
+    try:
+        status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
+                         "pista_" + id).split()
+    except subprocess.CalledProcessError:
+        return 71, "pista: infraestrutura"
     if len(status) != 3 or status[:2] != ["exited", str(rc_run)] or status[2] not in ("true", "false"):
         raise Recusa("docker run/inspect inconclusivo")
     rc, oom = rc_run, int(status[2] == "true")
```

### 11. Suprimir log até o término — caso11

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -79,7 +79,7 @@
             return 130, "cancelado"
     except (OSError, Recusa, subprocess.CalledProcessError, TypeError) as e:
         return 71, "pista: infraestrutura: " + str(e)
-    with (R / "log").open("wb") as log:
+    with (R / ".log.novo").open("wb") as log:
         try:
             filho = subprocess.Popen(["docker", "run", "--name", "pista_" + id, "--cpus", par,
                 "--memory", "6g", "--network", "pista_net", "--env-file", P / "env_pista",
@@ -92,6 +92,7 @@
         except OSError as e:
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
+    (R / ".log.novo").rename(R / "log")
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
     status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
                      "pista_" + id).split()
```

### 12. Omitir prune depois da remoção — caso12

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -65,6 +65,8 @@
                 "saas-hasner-core:latest", "rm", "-rf", "/w/" + id)
     if W.exists():
         raise Recusa("remocao da copia inconclusiva")
+    if not W.exists():
+        return
     with trava(".prepara") as fd:
         comando("git", "-C", P / "repo", "worktree", "prune", fd=fd)
 
```

### 13. Consultar Docker sob exclusão global — caso13

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -93,8 +93,9 @@
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
-    status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
-                     "pista_" + id).split()
+    with trava():
+        status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
+                         "pista_" + id).split()
     if len(status) != 3 or status[:2] != ["exited", str(rc_run)] or status[2] not in ("true", "false"):
         raise Recusa("docker run/inspect inconclusivo")
     rc, oom = rc_run, int(status[2] == "true")
```

### 14. Varredura histórica com subprocesso por entrada — caso14

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -184,6 +184,8 @@
 
 def estado():
     with trava():
+        for antigo in ARQUIVO.iterdir():
+            subprocess.check_output(["cat", antigo / "rc"])
         ds = jobs()
         abertos = sorted((d for d in ds if not (d / "rc").exists()), key=ordem)
         fins = sorted((d for d in ds if (d / "rc").exists() and len(d.name) == 19), key=fim_ordem)
```

### 15. Consultar somente runs — caso15

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -75,7 +75,7 @@
 
 def acha(id):
     if ID.fullmatch(id):
-        for raiz in (RUNS, ARQUIVO):
+        for raiz in (RUNS,):
             if (raiz / id).is_dir():
                 return raiz / id
     raise Recusa("pista: id desconhecido", 64)
```

### 16. Mover recibos antes da conferência de colisões — caso16

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -265,8 +265,6 @@
                 raise Recusa("pista: ha pedidos pendentes")
             ARQUIVO.mkdir(exist_ok=True)
             antigos = sorted(ARQUIVO.iterdir())
-            if any(os.path.lexists(RUNS / d.name) for d in antigos):
-                raise Recusa("pista: colisao historica")
             if sys.argv[1:] == ["--arquiva"]:
                 arquiva()
             elif sys.argv[1:] == ["--volta"]:
```

**Pendente de certificação:** conferência independente dos REDs e mutantes, volta intermediária, inteira, APROVA-DIFF, instalação nas pistas e medidas operacionais [nao verificado].

## 18/12 23:32 · sessao 3b13e7c0e8a8 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir D1 e D5 do brief antes do construtor | onde: app/ponto/tests/test_teto_vira_aviso.py:796

**A. Aval**

- Conferem a pertença ao dia 16, o vão de 180 min, a regra de 6 h e o fechamento de 1.287 min dentro das 26 h. A autorização do dia 17 não alcança a jornada do dia 16, pelas L-085 e L-097. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:2663-2693`)
- Os 747 min correspondem a 120 HE50 + 627 HE100 na candidata. A main medida tem HE zero nos dois dias. x_2 corrige o erro factual de x_1 sem alterar sua decisão. (`x_4_desenho.md:7-30`, `x_2_registros.md:4`)
- Os seis sítios do motor existem e correspondem ao pedido de cura do laudo. A pendência efetiva precisa ser reapurada pela porta existente. (`app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`, `app/ponto/portas/he.py:178-250`)
- A unicidade na frota inteira, o hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 estão [nao verificado]. O laudo registra 10.019 dias sem leitura. Isso limita a certificação do alcance, mas não invalida o destino do caso medido.

**B. Execução**

- D1 reutiliza o envelope existente. Nos 19 pares fornecidos, somente col879 satisfaz o recorte. Os outros 18 ficam contemplados, incluindo os onze de origem. (`app/ponto/turnos.py:224-240`, `x_6_medida_19_pares.txt:5-106`)
- D1 encolhe genericamente a classe autorizada. O envelope cadastrado e o vão de 6 h respondem perguntas diferentes. Uma entrada às 08h pode caber no envelope até 09h mesmo após uma saída às 01h, com vão de sete horas. A equivalência causal está [nao verificado]. (`app/ponto/turnos.py:73-87,224-240`, `app/ponto/motor_calculo_v2.py:2663-2693`)
- D5(c) exige revisão. No `test_x2`, o primeiro par de 870 min permanece pendente até a materialização final. O segundo tem apenas 180 min. D1 não garante recuperar a pertença da main. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`, `app/ponto/turnos.py:1450-1468,1515-1542`)
- **Bloqueio principal:** x_7 sustenta a ausência atual das três configurações dos primeiros N9 entre os 248 colaboradores com escala cruzada. O quarto N9 usa janela ativa, véspera de folga e afastamento pela L-084. D1 não elimina sua causa. Retirar os quatro testes contraria a condição expressa de x_4. (`x_7_janela_por_empresa.txt:3-10`, `app/ponto/tests/test_teto_vira_aviso.py:395-399,762-826`)

**C. Leis**

O aval permite conservar o caso medido e manter o motor intocado. A retirada dos N9, sem prova de eliminação das regressões pelas portas reais, contraria o PRINCÍPIO 7b. O recorte também precisa respeitar a classe autorizada e a autoridade única. (`CLAUDE.md:162-174,189-192`, `app/docs/LEIS.md:146`, `app/docs/CORTES.md:710`, `app/docs/PROMPTS.md:3497`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, N9, controles e mutantes K1–K4. DIFF integral das competências 10–12 por rubrica e dia, incluindo HE recusada e a exceção da dobra devida. (`x_5_brief_do_construtor.md:23-27`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714,762-826`)

Execução, morte dos mutantes e DIFF final [nao verificado].

**perguntas de lei: 0**

## 18/12 23:32 · sessao dd54e2ef85fb · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: conferir selo_c7 | onde: bin/tests/test_disjuntor.sh:2699

**B5 — Fora do N.** Corrigir a regra da ESCADA exclusivamente pela palavra após o pouso da LIMPEZA-3-ORIGEM e antes do pouso desta obra, regenerando a referência das linhas de lei. `.claude/skills/paradas-e-avais/SKILL.md:14`, `app/docs/BACKLOG.md:2967`, `bin/tests/test_claude_md_regras_preservadas.sh:116-121`.

## 1. B12 — Curado

O mutante agora usa `ler_cota(time.time(), raiz)`. Os três nomes necessários estão definidos no respectivo escopo. `bin/tests/test_disjuntor.sh:2699`, `bin/disjuntor.py:135`, `:2836`, `:2974`.

**Estado testemunha:** cota de 97%, reset vigente, última fala humana neutra.

- O controle permite o Agent com AVISO. `bin/disjuntor.py:2977-2990`.
- O mutante devolve `cota alta`, pois 97 ≥ 75. `bin/tests/test_disjuntor.sh:2699`, `bin/disjuntor.py:161`.
- O PreToolUse converte esse retorno em negativa B4, levando `_passa` a reprovar o caso com rc 1. `bin/disjuntor.py:4455-4457`, `bin/tests/test_disjuntor.sh:139-142`, `:1167`.

A cadeia estática prova que o mutante voltou a atingir a regra pretendida. O RED efetivamente executado e a ausência de `NameError` durante essa execução permanecem [nao verificado].

### Censo dos demais mutantes pertinentes

As referências introduzidas pelos mutantes abaixo têm escopo válido.

| Corpo atingido | Mutantes conferidos | Referência em `bin/tests/test_disjuntor.sh` |
|---|---|---|
| `b4_decide` | freio-religado-agent | 2697-2699 |
| `_codex_decide_um` | freio-religado-codex, anexo-cheio-passa | 2700-2702, 2809 |
| `_b4_so_aviso` | b4-aviso-calado, escada-aviso-arredonda | 2704, 2787 |
| `escada` | escada-cota-limiar-estrito, escada-cota-ilegivel-arma, escada-cota-sem-ramo, escada-cota-igual, escada-sem-palavra | 2730-2735, 2794 |
| `_b4_transicao` | escada-desde-antes-da-trava, escada-le-b3, escada-muda-b3, escada-rearme-agent, escada-rearme-stop, escada-cota-rele-agent, escada-cota-rele-stop, escada-stop-aviso-calado, escada-observa-fora-trava, escada-stop-desarma-medida-velha, escada-aviso-apos-estado, escada-descarte-gravou, escada-so-desarma-legivel, escada-apaga-estado | 2737-2786 |
| `b4_stop` | escada-stop-sem-guarda, escada-desde-entrada, escada-handoff-antigo | 2726-2728, 2736, 2740 |
| `_com_estado` | escada-estado-regrava, B3-gravou-mente, B3-anuncia-hook-calado, P13-estado-vira-vazio, P13-gravacao-derruba | 2749, 2901, 2971, 3013-3016 |
| `_pretool` | final-sem-obra-passa, b1-handback, P5-diff-cala-tudo, v2-verificador-nao-varre, v2-commit-nao-varre, v2-ff-passa | 2711, 2848, 2988, 3074-3079 | [nao verificado]
| Leitor da cota e fala humana | P6-nan-na-cota, escada-le-harness, escada-le-tool-result | 2991, 2796-2798 |
| Constantes e apresentação | freio-religado-estado, escada-cota-limiar-99, escada-qualquer-lugar | 2703, 2729, 2795 |
| B3 | B3-topo-em-outra-trava | 2960-2964 |

O mutante `escada-desde-entrada` ainda dispõe de `agora` no escopo externo de `b4_stop`. O mutante `freio-religado-codex` também conserva esse parâmetro. `bin/disjuntor.py:3000`, `:3153`.

**D2 conforme no universo pertinente à obra.** A auditoria de nomes de todos os demais mutantes alheios aos corpos conferidos permanece [nao verificado].

## 2. Delta c6 → c7

Calculei os hashes dos cinco arquivos de x_1. Todos coincidem com os respectivos índices finais do diff.

| Arquivo | Hash do blob |
|---|---|
| `bin/disjuntor.py:2974` | `53dcfa488` |
| `bin/hook_stop_fila1.py:1871` | `67850013f` |
| `bin/tests/test_disjuntor.sh:2699` | `aadef7ea9` |
| `bin/tests/test_hook_stop_vivo.sh:62` | `b95102593` |
| `bin/tests/test_orcamento_contexto.sh:798` | `d57eabfa01` |

Invertendo exclusivamente a substituição de `time.time()` por `agora`, em fluxo de leitura, obtive o blob `cbd2bf471`, exatamente o índice anterior de x_5. **A alteração de uma linha está confirmada no arquivo.** `bin/tests/test_disjuntor.sh:2699`.

A comparação independente das árvores completas c6 e c7 permanece [nao verificado], pois a cópia foi disponibilizada sem metadados Git.

### Veredictos das seções 2 a 4 de x_6

- **B11 continua curado.** Os sete chamadores de `b4_decide` respeitam a assinatura atual. `bin/disjuntor.py:4455`, `bin/tests/test_disjuntor.sh:791`, `:885`, `:955`, `:1000`, `:1035`, `:1057`.
- **Instantes preservados.** Os argumentos temporais do Stop e a injeção de relógio dos casos continuam presentes. `bin/tests/test_disjuntor.sh:791-832`, `:869-897`, `:950-977`, `:996-1022`.
- **Executor preservado.** A aplicação do mutante e a interpretação dos retornos continuam conforme c6. `bin/tests/test_disjuntor.sh:2668-2689`.

## 3. Diff inteiro contra o aval

| Exigência | Veredito estático |
|---|---|
| Limiar inclusivo de 98% e prioridade da palavra | Conforme. `bin/disjuntor.py:162`, `:2917-2927` |
| Cota baixa ou ilegível desarma | Conforme nas duas portas. `bin/disjuntor.py:2947-2958` |
| Leitor e escritor únicos da cota | Preservados. `bin/disjuntor.py:2820-2839`, `bin/statusline_cota.py:45-54` |
| Decisão e AVISO pela mesma medida | Conforme. `bin/disjuntor.py:2938-2945`, `:2983-2990` |
| Identidade do disparo e rearme | Observação sob trava e remoção seletiva de `b4_para`. `bin/disjuntor.py:2938-2961`, `:3004-3015` |
| Codex livre de freio gradual | Conforme. `bin/disjuntor.py:3144-3160` |
| Guarda DIFF/apply | Preservada. `bin/disjuntor.py:3005-3006` |
| B1–B3 | Decisões preservadas. A transição adicional consulta somente o estado B4. `bin/disjuntor.py:2947-2958`, `:4409-4455` |
| Trilha e ESTADO | Fontes e responsáveis preservados. `bin/disjuntor.py:222-237`, `:4659`, `bin/gerar_estado.py:279-280` |
| Hook Stop | Mesmas interpretações de `libera`, `lembrete` e `siga`. `bin/hook_stop_fila1.py:1875-1883` |
| Selo do Stop | Cobra RC e decisão recém-gravada na raiz temporária. `bin/tests/test_hook_stop_vivo.sh:41-81` |

O uso de `ler_cota_e_reset` satisfaz o contrato do leitor, pois essa função é a implementação da qual `ler_cota` extrai o percentual. `bin/disjuntor.py:2820-2839`.

No caminho conferido, permanecem preservadas as responsabilidades de decisão, leitura, escrita e significado do estado. `bin/disjuntor.py:2820-2839`, `:2913-3017`.

**B7 permanece como limite aceito em c6.** Uma falha de persistência pode conservar o disparo atendido anteriormente, mesmo após uma observação desarmada. Há diagnóstico e nova tentativa na próxima observação desarmada. `bin/disjuntor.py:2933`, `:2962-2971`.

## 4. Fila consolidada — 8

Classificação mantida pelo PRINCÍPIO 7b. `CLAUDE.md:162-174`.

| Achado | Estado que falha | Destino |
|---|---|---|
| F1 | AST admite leitor indireto. `bin/tests/test_disjuntor.sh:1192-1202` | Fila |
| F2 | 97,9% aparece como 98% no ESTADO e status line. `bin/disjuntor.py:4896`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor admite booleano recusado pelo escritor. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno da cota entre observações conservam disparo antigo. `bin/disjuntor.py:2947-2958` | Fila |
| F5 | Execução direta do selo pode produzir bytecode. `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Esperas concorrentes sensíveis à carga. `bin/disjuntor.py:382-389`, `bin/tests/test_disjuntor.sh:865-891` | Fila |
| F7 | Base do checador pode desaparecer entre conferência e execução. `bin/tests/test_hook_stop_vivo.sh:47-62` | Fila |
| F8 | Instrumentação do B3 admite acesso indireto ao estado subjacente. `bin/tests/test_disjuntor.sh:1546-1559` | Fila |

Ocorrências efetivas desses saldos [nao verificado].

**Veredito estático:** B12 curado, zero bloqueios novos, oito saldos mantidos na fila. O pouso depende de B5, dos pré-requisitos registrados, do selo integral verde, do opus final e do APROVA-DIFF. `bin/tests/test_disjuntor.sh:2699`, `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Resultado dos 365 jobs, produção e certificação integral [nao verificado].

## 18/12 23:27 · sessao 5561144098cc · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação opus | onde: bin/tests/test_disjuntor.sh:2699

**B12 — Cura aplicada.** O mutante `freio-religado-agent` passou a usar `ler_cota(time.time(), raiz)`, religando o freio gradual com um relógio válido. Alterei somente `bin/tests/test_disjuntor.sh:2699`.

### RED observado

Executei `b4_sem_freio` com a cota de 97%, sem ESCADA, numa cópia temporária (`bin/tests/test_disjuntor.sh:1163-1168`).

```text
--- controle ---
caso b4_sem_freio rc=0
FALHA na trilha: 0

--- mutante ---
caso b4_sem_freio rc=1
FALHA na trilha: 0
NEGOU DISJUNTOR B4: cota alta
NameError ausente
+ return 1
```

A resposta `deny` do PreToolUse derrubou a asserção `_passa` pelo freio religado (`bin/tests/test_disjuntor.sh:139-142`).

### D2 — Mutantes conferidos

Examinei as 242 declarações e compilei os 44 mutantes pertinentes em memória. A análise de escopo encontrou zero referências a nomes globais indefinidos (`bin/tests/test_disjuntor.sh:2697-3094`).

| Corpo | Mutantes | Referência em `bin/tests/test_disjuntor.sh` |
|---|---|---|
| `b4_decide` | freio-religado-agent | 2697 |
| `_codex_decide_um` | freio-religado-codex, anexo-cheio-passa | 2700, 2809 |
| `_b4_so_aviso` | b4-aviso-calado, escada-aviso-arredonda | 2704, 2787 |
| `escada` | escada-cota-limiar-estrito, escada-cota-ilegivel-arma, escada-cota-sem-ramo, escada-cota-igual, escada-sem-palavra | 2730-2735, 2794 |
| `_b4_transicao` | escada-desde-antes-da-trava, escada-le-b3, escada-muda-b3, escada-rearme-agent, escada-rearme-stop, escada-cota-rele-agent, escada-cota-rele-stop, escada-stop-aviso-calado, escada-observa-fora-trava, escada-stop-desarma-medida-velha, escada-aviso-apos-estado, escada-descarte-gravou, escada-so-desarma-legivel, escada-apaga-estado | 2737-2786 |
| `b4_stop` | escada-stop-sem-guarda, escada-desde-entrada, escada-handoff-antigo | 2726, 2736, 2740 |
| `_com_estado` | escada-estado-regrava, B3-gravou-mente, B3-anuncia-hook-calado, P13-estado-vira-vazio, P13-gravacao-derruba | 2749, 2901, 2971, 3013-3016 |
| `_pretool` | final-sem-obra-passa, b1-handback, P5-diff-cala-tudo, v2-verificador-nao-varre, v2-commit-nao-varre, v2-ff-passa | 2711, 2848, 2988, 3074-3079 | [nao verificado]
| `ler_cota_e_reset` | P6-nan-na-cota | 2991 |
| `_fala_humana` | escada-le-harness, escada-le-tool-result | 2796-2797 |
| Demais afetos ao B4 | freio-religado-estado, escada-cota-limiar-99, escada-qualquer-lugar | 2703, 2729, 2795 |

### Selo integral

- Parte 1 — rc 0, 229 jobs, 141 s.
- Parte 2 — rc 0, 136 jobs, 92 s.
- **365 de 365 jobs**, com ambos os selos reportando OK (`bin/tests/test_disjuntor.sh:3168-3179`).

D3 atendida pelo diff de uma única linha. F1–F8 seguem na fila (`bin/tests/test_disjuntor.sh:2699`).

Removi o cache gerado durante a execução do selo apesar de `PYTHONDONTWRITEBYTECODE=1`. A busca final por `__pycache__` retornou vazia. Origem exata do cache [nao verificado].

Certificação formal pelo Code e opus final [nao verificado].

## 18/12 23:26 · sessao 2efdd4d4ae2f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: provar recorte da materialização do par sem regressão financeira | onde: app/ponto/turnos.py:1455

## 1. Fatos — o que a medida demonstra

**A medida sustenta o x_2.** Há dados financeiros dos dois dias, inclusive do dia 17.

| Rubrica em minutos | 16/10 main | 16/10 candidata | 17/10 main | 17/10 candidata |
|---|---:|---:|---:|---:|
| Trabalhadas | 480 | 1.767 | 0 | 0 |
| Noturnas | 411,428571 | 891,428571 | 0 | 0 |
| HE50 | 0 | 120 | 0 | 0 |
| HE100 | 0 | 627 | 0 | 0 |
| HE50 noturna | 0 | 67,469880 | 0 | 0 |
| HE100 noturna | 0 | 352,530120 | 0 | 0 |
| Intrajornada indenizada | 0 | 60 | 0 | 0 |
| Previsto | 480 | 480 | 480 | 480 |

Fonte: `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`, campos `motivos_observados[].antes.pago.rubricas` e `motivos_observados[].depois.pago.rubricas`.

No dia 17, `decisao.minutos_na_decisao=747`, mas `pago.rubricas.horas_extras_50` e `horas_extras_100` são zero. A autorização administrativa existe desde 23/10 e refere-se ao dia 17. O campo que demonstra a regressão financeira é `pago.rubricas` do dia 16. (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`).

A causa está demonstrada no código:

- O pareador atribui o segundo par ao dia 17. (`app/ponto/turnos.py:293-317`)
- O motor herda o dia 16 pelo predecessor encerrado três horas antes. (`app/ponto/motor_calculo_v2.py:2663-2693`)
- A janela consulta a decisão pelo dia original do pareador, 17. (`app/ponto/motor_calculo_v2.py:1039-1054`, `1719`, `1830-1837`)

O pagamento de 747 min pela versão efetivamente implantada está [nao verificado]. A medida fornecida identifica uma comparação n1g. Para certificar n1i e a versão implantada, falta repetir a sonda `pago.rubricas`, `periodos_motor`, `janela_julgada` e decisões nos dois dias, identificando os respectivos hashes.

**Conservar o resultado, conforme x_1, significa conservar 480 trabalhados e HE zero no dia 16, zero trabalhado e HE zero no dia 17, além da separação do segundo par.** O acréscimo de 1.287 trabalhados, 747 HE e 60 de intrajornada fica fora deste pouso. (`x_1_aval.txt:1`; `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`). [nao verificado]

## 2. Desenho da redução

### Comparação das alternativas

| Alternativa | Sítio | Segundo juiz de 6 h? | HE decidida pelo pareador? | Resultado |
|---|---|---|---|---|
| Recortar pela escala que cruza meia-noite | `app/ponto/turnos.py:1455-1457`, `app/escala/servico_jornada.py:104-111` | Não | Não | O filtro já existe e inclui col879, cujo cadastro é 20h–05h. |
| Vetar fechamento quando a decisão pertence a outro dia | `app/ponto/turnos.py:1458`, `1518-1542` | Sim, caso reproduza a herança internamente | O veto isolado não grava HE, mas subordina o pareamento a uma decisão financeira | Distinguiria col879 na amostra se dispusesse do dia financeiro correto. |
| Retirar a materialização dos pares pendentes | `app/ponto/turnos.py:1518-1542` | Não | Não | Conserva a separação da main e retira também os fechamentos autorizados dos demais casos. |

O problema da segunda alternativa é a dependência circular. O próprio motor utiliza o pareador para montar seus períodos e somente depois determina o dia financeiro pela herança. Consultá-lo para autorizar o fechamento que alimentará esse cálculo não constitui uma leitura independente disponível hoje. (`app/ponto/motor_calculo_v2.py:501-578`, `970-998`, `2663-2693`).

Também seria insuficiente vetar qualquer par com autorização no dia do pareador. Isso alcançaria autorizações legítimas do mesmo dia, cujo universo está [nao verificado]. A classe autorizada continua expressa em `x_3_3_aval_1320.txt:2`.

### Alcance e custo em trabalhadas

Somando o campo `trabalho` do raspado:

| Grupo | Pares | Trabalhadas na candidata |
|---|---:|---:|
| Col879 | 1 | 1.287 |
| Demais pares | 18 | 10.275,252630 |
| Onze pares de origem, dentro dos 18 | 11 | 5.944,738634 |
| Total | 19 | 11.562,252630 |

Fonte: `x_3_1_avisos_19.jsonl:1-19` e identificação dos onze casos em `app/ponto/tests/test_teto_vira_aviso.py:22-38`.

- **Recorte atual:** conserva os 19, inclusive a regressão de col879.
- **Veto que identificasse exatamente a divergência:** conservaria os outros 18 e os onze de origem. Col879 deixaria de ganhar 1.287 min frente à candidata, com perda zero frente à main.
- **Retirada integral do ramo:** suprime os fechamentos recuperados dos 19 pares e compromete o PRONTO dos onze casos. O delta líquido de trabalhadas dos outros 18 frente à main está [nao verificado].

Fontes: `app/ponto/turnos.py:1450-1471`, `1518-1542`; `x_3_1_avisos_19.jsonl:1-19`; `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`.

Os 2.404 min da HJ026 correspondem ao impacto anteriormente apontado para dez domingos. O agregado de 5.944,738634 min acima representa as trabalhadas dos onze pares recuperados, incluindo os casos de 29/11. (`app/docs/CORTES.md:707,710`; `app/ponto/tests/test_teto_vira_aviso.py:22-38`).

### Decisão

**DECIDIDO PELA LEI L-123, pelo PRINCÍPIO 7b e pelo aval MOTOR-879-AO-DP: reduzir o alcance da materialização, preservando o resultado medido de col879 | contestavel.**

O menor sítio de alteração possível é a fronteira de materialização dos pendentes, após O68b e O95. Ali já existem a verificação de sobrevivência das pontas e o caminho de declaração como separado. (`app/ponto/turnos.py:1515-1542`).

O predicado capaz de retirar somente a classe causal problemática, conservando os outros 18 e os onze de origem, está **[nao verificado]**.

O x_1 modifica o destino anteriormente decidido em x_2. Ronald aceita conservar a separação existente neste caso e destina sua resolução financeira ao DP. O limite dessa mudança é o caso medido. A autorização pela classe, o PRONTO dos onze pares e a autoridade única do vão continuam estabelecidos. (`x_1_aval.txt:1`; `x_2_laudo_879.md`, seção 4; `x_3_3_aval_1320.txt:2-4`; `app/docs/PROMPTS.md:3497`).

A retirada integral do ramo é tecnicamente suficiente para conservar a main, mas insuficiente para entregar a fatia autorizada. (`app/ponto/tests/test_teto_vira_aviso.py:70-75,495-499`).

## 3. Destino dos vermelhos de x_5

São seis métodos, com dez registros de falha contando os subcasos. (`x_5_vermelhos_do_controle.txt:1-10`).

| Teste | Decisão | [nao verificado]
|---|---|
| `test_col879_decisao_de_he_pertence_ao_dia_da_jornada` | Transferir o caso normativo integral para a bateria V3. Substituir sua cobrança nesta fatia por RED de conservação do resultado da main. |
| `test_x2_pertenca_dos_pares_seguintes_pela_porta` | Decompor as expectativas de pareamento e pertença financeira. Preservar identidades, fechamentos, durações 870/180 e controle D+2. A unificação dos dias pertence à cura da autoridade. |
| `test_n9_janela_desligada_contraexemplo_do_diff` | Preservar o RED financeiro de HE zero. Contraexemplo 120/168. |
| `test_n9_janela_sem_vigencia_contraexemplo_do_diff` | Preservar os dois subcasos. Contraexemplo 120/168. |
| `test_n9_saida_desligada_contraexemplo_do_diff` | Preservar HE zero. Contraexemplo 48/0. |
| `test_n9_janela_integral_afastada_pela_l084` | Preservar HE zero. Contraexemplo 120/708. |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:521-569,571-633,762-826`. Os valores dos contraexemplos constam das fixtures e do laudo. Os valores efetivamente produzidos na execução de x_5 estão [nao verificado].

### O que muda de expectativa

No `test_x2`, a cobrança transitória do pareador deve acompanhar o dia que ele efetivamente julga. A cobrança normativa dos três casos com vão de 30 min continua sendo D/D, com 1.050 min em D. D+2 continua separado. O destino da unificação é DIA-DA-BATIDA-JUIZ-UNICO/VAO-DA-JORNADA-JUIZ e a bateria V3. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`; `app/docs/BACKLOG.md:2397`; `app/docs/PROMPTS.md:3497`).

### O que sai do escopo financeiro da 1/N

As exigências de alteração do motor presentes nos quatro N9 e no caso normativo col879 vão para a bateria pela regra da V3, conservando suas asserções financeiras e de trabalhadas. (`app/docs/BACKLOG.md:1763`; `app/docs/LEIS.md:138`).

**Os N9 continuam bloqueando enquanto o fecho introduzido pela fatia produzir esses contraexemplos pela porta real.** Transferir o teste exige retirar a causa da regressão do alcance desta fatia. O aval x_1 resolve especificamente col879, e o PRINCÍPIO 7b mantém a condição financeira dos demais casos. (`CLAUDE.md:162-170`; `x_1_aval.txt:1`). [nao verificado]

Sem `skip`, `expectedFailure` ou transformação de HE indevida em gabarito. (`CLAUDE.md:18-19,189-192`).

### O que fica

- Onze casos de origem e três domingos da comp 10. (`app/ponto/tests/test_teto_vira_aviso.py:70-75,495-499`)
- N3, pendência de 288 min e HE zero. (`app/ponto/tests/test_teto_vira_aviso.py:688-705`)
- N4, dobra devida de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:707-714`)
- N8, identidade, C9 misto e lavra idempotente. (`app/ponto/tests/test_teto_vira_aviso.py:249-301,716-760`)

O teste `test_col879_par_de_21h27_fecha_com_aviso` exige revisão conforme o recorte escolhido. Sua geometria contém E/E/S, sem o predecessor fechado nem as duas decisões de HE do caso real. (`app/ponto/tests/test_h_portao_teto_do_dia.py:33-44`).

## 4. DP

Existem duas superfícies pertinentes:

- **Cadastro x Realidade, C9.** Recebe o par separado, com dia do pareador, real, cadastrado, situação e dono. O escritor da lavra é `app/ponto/services/teto_na_lista.py:101-108`. O cron a alimenta em `app/config/crons.py:561-562` e a lista lê em `app/escala/services/cadastro_realidade.py:427-442`.
- **Pauta DP.** É a lista adequada para comunicar o gabarito financeiro e solicitar a ação administrativa. Seu escritor é `app/pautas/services.py:176-213`, com porta de emissão manual em `app/pautas/views.py:72-90`.

### A pendência aparece automaticamente?

**Não.** A sonda mostra `he_fora_min=5`, estado `nao` no dia 16, e `he_fora_min=27`, estado `autorizado` no dia 17. Os 747 min são a quantidade registrada na decisão administrativa. (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`).

A Gestão de HE apura as pontas do espelho e consulta a decisão vigente por dia. A recusa automática pode ser revista quando surgem minutos acima do limite cadastrado. Essa revisão não revoga automaticamente uma autorização administrativa de outro dia. (`app/ponto/services/he_pendente_lavrado.py:60-74,98-119,186-215`; `app/ponto/portas/he.py:461-553`).

O DP precisa agir pela Gestão de HE, reapurar as pontas e redecidir pela porta existente. O limite cadastrado e a quantidade efetiva da nova pendência estão [nao verificado]. (`app/ponto/views.py:506-550`; `app/ponto/portas/he.py:178-250`).

### Linha para a Pauta DP

> col879 | 16/10/2026, comp 10. Jornada 19:55–05:00, cauda 17/10 08:00–18/10 05:27. Recusa de 5 min no dia 16 e autorização de 747 no dia 17. Main medida: 480 trabalhados, HE 0. Gabarito do laudo: 1767 trabalhados, 891,428571 noturnos, 480 previstos, HE50/100/noturnas/dobra e intra zero. Reapurar pontas e limite, redecidir no dia 16 pela Gestão HE e revisar a autorização do dia 17.

Fonte: `x_1_aval.txt:1`; `x_2_laudo_879.md`, seção 2; `x_3_2_diff_n1g_879.json`, `/dias_que_mudam`.

## 5. Caso para a V3-BATERIA-DE-CASOS-PELA-REGRA

**Padrão:** jornada iniciada em D, período seguinte iniciado dentro do vão de seis horas e autorização de HE registrada para D+1. A decisão de D+1 não autoriza HE da jornada de D. (`app/docs/LEIS.md:117-119`; `app/docs/PROMPTS.md:3497`).

Cadastro representativo já existente na fixture n1i:

- CLT, ciclo/base 12x36, escala 20h–05h, pausa 01h–02h e previsto de 480 min.
- Janela HE ativa, piso zero, tetos de 60 min, extras declarados zero.
- D = 16/10. Recusa de 5 min em D e autorização de 747 min para D+1.

Referência: `app/ponto/tests/test_teto_vira_aviso.py:584-604`.

| Data | Batida |
|---|---|
| 16/10 | E 19:55 |
| 17/10 | S 01:00 |
| 17/10 | E 02:00 |
| 17/10 | S 05:00 |
| 17/10 | E 08:00 |
| 18/10 | S 05:27 |

Fonte: `app/ponto/tests/test_teto_vira_aviso.py:595-598`. Os horários das duas batidas internas reais e a CCT efetivamente aplicável estão [nao verificado].

### Gabarito pela regra

| Rubrica | Dia 16 | Dia 17 | Fundamento |
|---|---:|---:|---|
| Trabalhadas, gabarito encaminhado ao DP | 1.767 | 0 | L-085/L-097 |
| Trabalhadas, fixture V3 com emenda da entrada antecipada | 1.772 | 0 | ENTRADA-IGUAL-SAIDA-V2 |
| Noturnas reduzidas | 891,428571 | 0 | L-035/L-097 |
| HE50 | 0 | 0 | L-097 |
| HE100 | 0 | 0 | L-097 |
| HE50 e HE100 noturnas | 0 | 0 | L-097 |
| Dobra | 0 | 0 | L-086/L-097, dia comum |
| Intrajornada indenizada | 0 | 0 | L-031/L-032, base da HE |
| Previsto | 480 | 480, se mantida a célula medida | Cadastro do dia |

Referências: `app/docs/LEIS.md:79-85,117-120,138`; `app/docs/CORTES.md:715`; `app/ponto/motor_calculo_v2.py:3054-3099`.

A conta do gabarito do laudo é 540 − 60 + 1.287 = 1.767 min. Com a emenda da entrada antecipada aplicável à fixture V3, são 545 − 60 + 1.287 = 1.772 min. A primeira noite contribui com `(420 − 60) × 8/7`, e a segunda com `420 × 8/7`. Os dois pares pertencem a D pelo vão de 180 min. (`app/docs/CORTES.md:715`; `app/docs/LEIS.md:85,119`; `app/ponto/motor_calculo_v2.py:1099-1112,2663-2693`).

No dado real, a entrada contém segundos. A emenda acrescentaria 4,622266 min, levando a 1.771,622266 min trabalhados, se o cadastro confirmar seu alcance. Essa incidência está [nao verificado]. (`x_3_2_diff_n1g_879.json`, `/dias_que_mudam`, `periodos_motor`; `app/docs/CORTES.md:715`).

Faltas, DSR e reflexos de toda a competência exigem os demais fatos e cadastros [nao verificado].

## 6. Brief do construtor

### Decisões

1. Preservar o resultado medido de col879 e encaminhar o gabarito ao DP. (`x_1_aval.txt:1`)
2. Procurar o menor recorte causal na elegibilidade/materialização existente, conservando a identidade das pontas e as recuperações O68b/O95. (`app/ponto/turnos.py:1450-1471,1515-1542`)
3. Conservar a classe autorizada, os onze casos de origem, os três domingos adicionais e a dobra devida. (`x_3_3_aval_1320.txt:2-4`)
4. Concentrar a decisão financeira na porta existente e manter a L-085 sob autoridade única. (`app/ponto/portas/he.py:178-250`; `app/docs/PROMPTS.md:3497`)
5. Exigir sonda de predecessor, sucessor, identidade dos pares, dia financeiro, decisões vigentes e rubricas por dia nas três competências. O universo e os resultados integrais de n1i estão [nao verificado]. (`app/ponto/services/fechamento.py:648-670`; `app/docs/CORTES.md:710,714`)

### Censo

leitores:

- app/ponto/turnos.py:1289 (ocupação da véspera).
- app/ponto/turnos.py:691 (realizado por dia e turnos fechados).
- app/ponto/turnos.py:188 (sobrevivência dos pares C9).
- app/ponto/turnos.py:1983 (alimentação do pareador por vínculo e DNA).
- app/ponto/adaptador_motor.py:71 (períodos provenientes dos turnos).
- app/ponto/motor_calculo_v2.py:501 (pareamento consumido pelo motor).
- app/ponto/motor_calculo_v2.py:987 (mapa do dia original).
- app/ponto/motor_calculo_v2.py:1719 (janela e decisão de HE).
- app/ponto/services/espelho.py:365 (agrupamento pelo dia financeiro).
- app/ponto/services/dia_pago.py:198 (rubricas por dia).
- app/ponto/services/teto_na_lista.py:61 (medida C9).
- app/escala/services/cadastro_realidade.py:427 (apresentação C9).
- app/ponto/services/he_pendente_lavrado.py:98 (pendências da HE).
- app/ponto/services/gestao_he.py:69 (decisões vigentes).

escritores:

- app/ponto/turnos.py:1534 (materialização do par).
- app/ponto/turnos.py:176 (carimbo de situação C9).
- app/ponto/motor_calculo_v2.py:2691 (herança do dia financeiro).
- app/ponto/motor_calculo_v2.py:2744 (publicação do dia do período).
- app/ponto/motor_calculo_v2.py:3092 (intrajornada) e :3093 (trabalhadas).
- app/ponto/motor_calculo_v2.py:3156 (HE).
- app/ponto/services/dia_pago.py:160 (lavra financeira diária).
- app/ponto/services/teto_na_lista.py:101 (snapshot C9).
- app/ponto/portas/he.py:44 (escritor da decisão HE).
- app/pautas/services.py:176 (escritor da Pauta DP).

### REDs e mutantes

| RED | Mutante que precisa morrer |
|---|---|
| Col879 pela porta, 480/0 trabalhados em D/D+1 e HE zero | Supressão do recorte que preserva a separação existente |
| Onze pares e três domingos adicionais | Recorte que exclui antecipações legítimas |
| Autorização do próprio dia | Veto indiscriminado por presença de autorização |
| Pausa deslocada 840/90 e 840/720 | M1, retorno da absorção indevida |
| O68b, O95 e PK repetido | M2, materialização com ponta consumida |
| Carimbo único | M3, declaração dupla |
| L-084, 1.260 min sem C9 e controle de 930 min com C9 | `r_sem_l084` |
| Separação civil 390 > 360, recuperação na véspera | `sem_excesso` |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:70-75,131-179,280-350,495-499,635-679`. Execução e morte dos mutantes [nao verificado].

### Pergunta de lei

A pertença, os valores devidos, o destino ao DP e a proibição de segundo juiz estão respondidos pelas L-085, L-097, L-099, QUATRO-B e x_1. (`app/docs/LEIS.md:117-124`; `app/docs/PROMPTS.md:3497`; `x_1_aval.txt:1`).

A lacuna atual é de desenho e medida. Se a sonda demonstrar que inexiste recorte causal admissível, a única decisão adicional será sobre o alcance do pouso: retirar integralmente a materialização e adiar os onze REDs, ou autorizar outra delimitação da classe. [nao verificado]

As candidatas escritas a essa decisão são:

- TETO-VIRA-AVISO, que exige recuperar os pares da classe. (`app/docs/CORTES.md:710`)
- Aval 1320, que estabelece os onze pares como PRONTO e veda casuísmo. (`x_3_3_aval_1320.txt:2`)
- Aval 2320, que manda preservar especificamente o resultado de col879. (`x_1_aval.txt:1`)
- L-123 e PRINCÍPIO 7b, que exigem cura pela classe e ausência de regressão introduzida. (`app/docs/LEIS.md:146`; `CLAUDE.md:162-179`)

Essas regras não fornecem o predicado do novo recorte. Sua existência permanece [nao verificado].

**Entrega em leitura.** Nenhum arquivo criado, editado ou apagado. Nenhuma escrita em produção. DIFF integral de n1i, suíte e certificação do pouso [nao verificado]. [nao verificado]

## 18/12 23:24 · sessao c79ded248ce7 · - · - · origem=Ronald (tmux)

**Conclusão do desenho.** A classe já recorta escalas que cruzam meia-noite. Col879 pertence à classe, portanto manter o filtro atual de `turno_cruza_meia_noite` deixa passar seu par de 1.287 min, contra teto 780 e envelope 1.560. (`app/ponto/turnos.py:1439-1463`, `app/escala/servico_jornada.py:104-111`, x_3_2, `/dias_que_mudam`).

| Alternativa | Julgamento |
|---|---|
| Recortar novamente a classe | Só seria admissível com atributo causal demonstrado e compatível com o aval 1320. Antecedência, duração arbitrária e ocupação da véspera podem excluir outros pares. Alcance [nao verificado]. |
| Veto por decisão gravada em outro dia | Distinguiria o col879 dos demais 18 no raspado. Em execução, o dia financeiro nasce após o pareamento no motor. Copiar a herança de seis horas viola QUATRO-B. Consultar o motor nesse ponto produz dependência circular. (`app/ponto/motor_calculo_v2.py:501-555,578,2663-2693`, `app/ponto/turnos.py:1178-1204`) |
| Retirar materialização dos pendentes | Preserva a separação da main, mas perde todos os 19 fechamentos recuperados, inclusive os 11 casos de origem. Mantém C9 separado pelo escritor existente. (`app/ponto/turnos.py:1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:22-75`) |

**Minutos.** Se o veto alcançar precisamente a divergência observada, preserva os 18 demais e os 11 de origem, com 1.287 min a menos que a candidata para col879 e zero perda frente à main. No juiz, são 1.227 min de realizado recuperado que deixam de entrar. Retirar o ramo inteiro suprime contribuições candidatas de 11.562,252630 min, sendo 10.275,252630 dos demais 18 e 5.944,738634 dos 11 de origem. Delta financeiro líquido dos demais dias [nao verificado]. (x_3_1, linhas 1–19, x_3_2, `/dias_que_mudam`).

O aval x_1 muda a decisão do x_2 ao determinar preservação do resultado anterior nesse caso e destino ao DP. O limite é esse resultado medido. A classe do aval x_3_3, a proibição de casuísmo e o PRONTO financeiro continuam vigentes. (`app/docs/LEIS.md:146,159`, `CLAUDE.md:162-179`, x_1:1, x_3_3:2-4).

**Ponto mínimo de eventual alteração:** `app/ponto/turnos.py:1518-1542`, antes da materialização, conservando O68b, O95, identidade e carimbo de separado. O predicado que alcança exatamente o caso pela causa, sem segundo juiz, permanece [nao verificado]. A sonda precisa trazer predecessor, sucessor, dia financeiro e decisões vigentes, além de testar o atributo causal nas três competências. Filtro apenas no produtor `turnos_do_colab` deixaria de alcançar os caminhos do próprio motor. (`app/ponto/turnos.py:1992-1995`, `app/ponto/motor_calculo_v2.py:501-555,970-985`).

Nenhuma edição, execução ou medição adicional realizada.

## 18/12 23:23 · sessao 643c9003ac54 · - · - · origem=Ronald (tmux)

### Testes [nao verificado]

O controle `x_5_vermelhos_do_controle.txt` registra seis métodos vermelhos, contabilizando os subcasos separadamente.

- `test_col879_decisao_de_he_pertence_ao_dia_da_jornada` — preservar o caso normativo integral na V3 e escrever o RED de conservação dos valores da main nesta fatia. `app/ponto/tests/test_teto_vira_aviso.py:571–633`, `app/docs/BACKLOG.md:1763`.
- `test_x2_pertenca_dos_pares_seguintes_pela_porta` — conservar identidades, fechos e durações de 870/180. Separar o contrato transitório do pareador e a pertença normativa, que exige 1.050 minutos em D nos três casos com vão de 30 minutos. O controle D+2 permanece. A correção estrutural pertence à autoridade única do dia da jornada. `app/ponto/tests/test_teto_vira_aviso.py:521–569`, `app/docs/BACKLOG.md:2397`, `app/docs/PROMPTS.md:3497`.
- Quatro N9 — transferir intactas as exigências financeiras normativas à bateria pela regra, conservando trabalhadas, intra e HE zero. Os contraexemplos previstos são 120/168, 120/168 nos dois subcasos, 48/0 e 120/708. A transferência dos testes não sana uma regressão que continue reproduzível pela porta. `app/ponto/tests/test_teto_vira_aviso.py:762–826`, `CLAUDE.md:162–170`.
- Conservar N3, N4 e N8, inclusive pendências de 288 minutos, dobra legítima de 432 minutos, C9 por par e idempotência da lavra. `app/ponto/tests/test_teto_vira_aviso.py:688–760`.

### Caso V3

Fixture representativa, conforme `app/ponto/tests/test_teto_vira_aviso.py:584–604`.

- CLT, ciclo/base 12x36, marcos 20:00–05:00, intervalo 01:00–02:00, previsto 480 minutos, HE ativa, piso 0, tetos 60, adicionais declarados zero.
- 16/10 E 19:55, 17/10 S 01:00/E 02:00/S 05:00/E 08:00, 18/10 S 05:27.
- Recusa de 5 minutos em D e autorização de 747 minutos em D+1.
- Ambos os pares pertencem a D pelo vão de 180 minutos. `app/docs/LEIS.md:119`, `app/docs/PROMPTS.md:3497`.

| Rubrica | D, gabarito do laudo | D+1 | Autoridade |
|---|---:|---:|---|
| Trabalhadas | 1.767 | 0 | L-085, L-097 |
| Noturnas | 891,428571 | 0 | L-035, L-097 |
| HE50, HE100 e respectivos noturnos | 0 | 0 | L-097 |
| Dobra | 0 | 0 | L-097 |
| Intrajornada indenizada | 0 | 0 | L-031, L-032, base da HE |
| Previsto | 480 | Cadastro do dia | L-110 |

Referências `app/docs/LEIS.md:79–86,117–119,138`, `app/ponto/motor_calculo_v2.py:3053–3094`.

A regra posterior da entrada antecipada determina que os cinco minutos também componham trabalhadas na fixture cruzada, produzindo **1.772 minutos** na V3 pela lei viva. A geometria exata do dado raspado acrescentaria 4,622266 minutos se confirmada a classe cadastral. Convém registrar tanto o gabarito encaminhado ao DP pelo aval quanto a incidência da emenda na bateria V3. `app/docs/CORTES.md:704,715`.

Regime/CCT efetivo, horários das marcas internas reais e incidência da emenda no col879 [nao verificado].

### Mutantes

- `r_sem_l084` — `app/ponto/tests/test_teto_vira_aviso.py:131–154`.
- `sem_excesso` — `app/ponto/tests/test_teto_vira_aviso.py:156–179`.
- M1, absorção indevida de pausa — `app/ponto/tests/test_teto_vira_aviso.py:280–301,635–656`.
- M2, pontas reutilizadas — `app/ponto/tests/test_teto_vira_aviso.py:303–350`.
- M3, declaração dupla — `app/ponto/tests/test_teto_vira_aviso.py:290–301`.

Execução e morte dos mutantes [nao verificado]. Nenhum arquivo alterado.

## 18/12 23:23 · sessao bdb8ca475f8a · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: fechar a exigencia de medicao do LACO | onde: app/docs/CORTES.md:717

## 1. Cabeçalho do selo — verde [nao verificado]

| Linha | Conferência |
|---|---|
| 4 | Verdadeira. Exige título literal único e compara integralmente as duas linhas normativas da seção recortada. `bin/tests/test_copias_por_obra.sh:41-61` |
| 5 | Verdadeira. Reduz sequências de espaços e tabs, aplica `casefold()` e procura as duas substrings. `bin/tests/test_copias_por_obra.sh:41-48` |
| 6 | Verdadeira. As vedações são expressamente lexicais, determinadas pelas expressões regulares. `bin/tests/test_copias_por_obra.sh:31-39` |
| 7 | Verdadeira. O comparador tem o alcance textual declarado. `bin/tests/test_copias_por_obra.sh:41-61` |

Reconferência pelo juiz efetivo em memória:

| Estado | RC |
|---|---:|
| Skill atual | 0 |
| Título literal duplicado | 3 |
| Contraexemplo com ênfase do s5 | 0 |
| H1, cerca de tis, `====` isolado ou `<details>` | 3 |

Fonte: `bin/tests/test_copias_por_obra.sh:25-61`.

Nenhuma promessa excedente nas quatro frases novas. B2 do s5 fechado quanto à fidelidade da garantia declarada. `bin/tests/test_copias_por_obra.sh:4-7`

## 2. Delta s6 — verde [nao verificado]

Hashes Git calculados diretamente sobre os quatro arquivos da cópia:

| Arquivo | Hash | Resultado |
|---|---|---|
| Selo | `beee95e07` | Igual a x_1 e x_3 |
| Skill | `f491fb554` | Igual a x_1 |
| `claude_md_linhas.ref` | `7404ec24d` | Igual a x_1 |
| `claude_md_regras.ref` | `886f53cc2` | Igual a x_1 |

Reverti exclusivamente o comentário **em memória**. O hash resultante foi `b298f6631`, exatamente a base informada em `x_3_delta_s6.patch:2`. Todo o executável e os 20 MORDE permanecem byte a byte iguais à base reconstruída. `bin/tests/test_copias_por_obra.sh:8-168`

O delta fornecido preserva a skill e os dois `.ref`. Comparação independente desses três arquivos com uma cópia física do s5 [nao verificado].

## 3. Decisão do LAÇO

**A redução da promessa do selo é procedente.** O aval exige linha na skill com selo. O comparador literal continua protegendo integralmente a regra avalizada. A redução encontra autorização no MENOS-E-MAIS e no próprio rito do LAÇO. `x_2_aval.txt:1`, `CLAUDE.md:175-179,212-219`

O contraexemplo do título com ênfase está expressamente fora da garantia atual. Nenhum bloqueio por esse contraexemplo. `bin/tests/test_copias_por_obra.sh:7,41-48`

### B1 — BLOQUEIA — condição formal da decisão

O corte posterior determina que toda decisão do LAÇO responda QUANTO AFETA antes de escolher sua saída. A exigência alcança toda decisão, e o corte subsequente também menciona expressamente o LAÇO. `app/docs/CORTES.md:717,724`

**Estado que falha:** x_6 escolhe reduzir escopo e registra a medição exigida como [nao verificado].

A incorporação da frase ao CLAUDE.md aguarda pouso, mas o corte Ronald vale como ordem nos seus limites. A dispensa específica dessa medição para instrumentos [nao verificado]. `CLAUDE.md:207-209`, `app/docs/BACKLOG.md:2944`

Bloqueia a certificação da decisão do LAÇO pelo requisito precedente à escolha e pela dúvida prevista no PRINCIPIO. O delta textual está verde independentemente desse achado. `CLAUDE.md:162-167,212-219` [nao verificado]

### F1 — FILA — autoria

**Estado que falha:** novo despacho de opus construtor seguindo a atribuição original do BACKLOG.

A cláusula pétrea entrega `.claude/` ao Codex nas obras abertas após o corte 0950. Esta obra foi aberta em 13/12. `CLAUDE.md:297-300`, `app/docs/BACKLOG.md:2967`

A instrução de x_6 para o Codex corrigir o selo respeita a porta vigente. A divergência de autoria permanece no registro da obra. `bin/disjuntor.py:4196-4223`

Fila por ser externa à correção textual desta volta. Autoria efetiva [nao verificado]. `CLAUDE.md:168-170`

## 4. Diff inteiro — verde [nao verificado]

| Exigência do aval | Conferência |
|---|---|
| Limpeza no mesmo ato da criação | Skill:75 |
| Preservar as duas cópias mais novas | Skill:75 |
| Limpeza integral no pouso | Skill:75 | [nao verificado]
| Ref anterior em `refs/rescaldo` | Skill:75 |
| Remoção sem `--force` | Skill:75 |
| Seis proibições de remoção | Skill:75 |
| Ressalvas obrigatórias de lease e recusa | Skill:76 |

Skill = `.claude/skills/raias-e-pouso/SKILL.md`.

A linha 76 preserva a lei existente do descarte de cópias recusadas e da perda de lease. `.claude/skills/codex-e-agentes/SKILL.md:44-47`, `bin/codex_pergunta.sh:583,801,1114,1152,1205-1214`

Reconstituí em memória as bases dos três arquivos alterados pelo x_1. Os hashes coincidem com os três hashes anteriores do patch. O diff fornecido preserva todas as frases anteriores, cria somente o selo e mantém `bin/retencao_disco.py` intocado. Comparação direta com a main [nao verificado].

### Referências e leitores

- Referências de linhas recalculadas: **882 linhas, zero faltantes, zero excedentes**. Os três hashes novos correspondem às linhas 74–76 da skill. `bin/tests/claude_md_linhas.ref:321,643,775`, `bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`
- Referência de nomes ordenada, zero nomes faltantes. `bin/tests/claude_md_regras.ref:122`, `bin/tests/test_claude_md_regras_preservadas.sh:55-61,138-150`
- Nenhuma regressão identificada nos leitores inspecionados: `bin/tests/test_instrumento_so_com_efeito.sh:11-31`, `bin/tests/test_agente_no_modelo.sh:357-365,433-440`, `bin/tests/test_segredo_fora_do_argv.sh:34-40`, `bin/tests/test_suite_sh.sh:20-24`, `bin/tests/test_teto_construtores_fonte_unica.sh:47-50`.
- O selo entra pelos runners existentes. `bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`.

## 5. Portões restantes

Selos de host s6, execução dos 20 MORDE, suite integral, registro do LAÇO pelo Code, `APROVA-DIFF`, PROXIMO vivo, primeiro efeito real, GB liberados, df e teto efetivo de cópias [nao verificado]. [nao verificado]

O ato único sobre as cópias existentes continua aguardando `!`. `app/docs/CORTES.md:768`, `app/docs/BACKLOG.md:2967`

A obra exige mão única e opus final com `APROVA-DIFF`. `CLAUDE.md:301-305`

_4630 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
