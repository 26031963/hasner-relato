# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 05:21** · publicado em **23/12/2026 05:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 05:21 · sessao 738a47ac2088 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: encerra | onde: CLAUDE.md:231

## 1. B1 e B2 confirmados

**B1 — regressão criada pela volta, com duas portas de produção identificadas.**

Chamando Empresa de E e Colaborador de C, a sequência é:

1. A validação inline adquire C numa transação externa. O fio faz o mesmo. `app/chamados/views_cobrar.py:211-226`, `app/chamados/services/fio.py:969-981`.
2. A validação interna dispensa E porque a transação já está aberta. Aceita a folga e chama a declaração. `app/chamados/services/validacao.py:763-774,598-599`.
3. O Resolver ordinário, simultaneamente, adquire E e espera C. `app/ponto/services/veredito_celula.py:514-526`.
4. A declaração escreve a folga. Havendo outra cobrança viva no intervalo regenerado, a regeneração pede E enquanto conserva C. **Fecha-se o ciclo E → C → E.** `app/ponto/services/declarar_dia.py:208-223`, `app/escala/folgas.py:477-485,533-540`, `app/ponto/portas/celula.py:285-297`.

O POST do Resolver e o da validação inline são produtores reais. O aceite avulso pelo detalhe do chamado também pode ocupar o lado E → C. `app/ponto/urls.py:58`, `app/chamados/urls.py:36`, `app/chamados/views.py:515-534`, `app/chamados/services/validacao.py:763-774`.

Pelos laudos x_1 e x_2, o Resolver ordinário e o aceite avulso adquiriam C primeiro na base. A inversão interna é herdada, mas o ciclo entre essas portas nasce da volta. Comparação independente com o diff da base [nao verificado].

**B2 — corrida herdada, com caminho de produção confirmado.**

1. O aceite pelo inline ou fio conserva C e dispensa E. `app/chamados/services/validacao.py:763-774`.
2. A declaração consulta a guarda da competência e aceita o dia. `app/ponto/services/declarar_dia.py:108-119,208-219`.
3. O TXT adquire E, registra a entrega e comita. `app/folha/views.py:126,163,298-301`.
4. A declaração grava `FolgaDia`. Mesmo se a regeneração barrar a célula pela entrega, a declaração contabiliza o dia como feito. `app/escala/folgas.py:526-540`, `app/ponto/services/declarar_dia.py:182-194,220-240`.

Existe a segunda janela de B2. A regeneração pode ler `_exp` antes da entrega, esperar E e prosseguir usando a resposta anterior, reescrevendo a célula. `app/ponto/portas/celula.py:252-297,349-375`.

B2 precede a volta segundo x_1, seção 6. Comparação independente com a base e ocorrência efetiva em produção [nao verificado].

## 2. Quanto afeta a fatia 1?

| Medida | Resultado |
|---|---|
| Travamentos atribuídos ao cadastro | 0 de 17 travamentos observados. `x_3_ocorrencias.txt:5-7` |
| Avisos das origens sondadas | 0 ocorrências. `x_3_ocorrencias.txt:1-4` |
| Medida original da MAPA-TRAVAS f1 | 15 colabs, 106 dia-colab contrafactuais. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:939` |
| Sondagem anterior da classe ampla | 208 dia-colab, 70.120 minutos previstos, zero em entregue. `app/docs/RELATO.md:926` |
| Folgas indevidamente gravadas após entrega por B2 | [nao verificado] |
| Células desatualizadas atribuíveis à concorrência | [nao verificado] |
| Dinheiro errado já exportado atribuível à fatia 1 | [nao verificado] |

Os 15 colabs justificaram a entrada da obra ampla. A atribuição dessa medida às portas efetivamente modificadas na oc1 permanece [nao verificado]. `app/docs/BACKLOG.md:2231`, `CLAUDE.md:263-269`.

**Sonda de leitura para o número que falta.** Usa K6, a competência do fato, a trilha do aceite efetivo, os carimbos da folga/célula e o tripwire existente. `app/folha/export.py:670-709`, `app/ponto/services/fechamento.py:1993-2000`, `app/chamados/services/validacao.py:598-612`, `app/escala/models.py:1740-1759,1860-1879`, `app/ponto/management/commands/tripwire_celulas.py:12-35`.

Para executar no Django shell autorizado, em leitura:

```python
from collections import defaultdict
from datetime import date, timedelta
import re

from django.db import connection, transaction
from core.models import LogAuditoria
from chamados.models import PerguntaDisputa
from colaboradores.models import Colaborador
from escala.models import FolgaDia, CelulaDia
from escala.utils import minutos_previstos_do_dia
from folha.export import competencia_entregue
from ponto.services.fechamento import competencia_do_fato
from ponto.management.commands.tripwire_celulas import medir_stale

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    grupos = defaultdict(set)
    cache = {}
    universo = 0
    sem_rastro = 0

    def marca(rotulo, cid, dia):
        c = cache[cid]
        mes, ano = competencia_do_fato(c, dia)
        grupos[rotulo, ano, mes].add((cid, dia))

    for log in LogAuditoria.objects.filter(
        acao="val_perg_folga", modelo="PerguntaDisputa"
    ).iterator():
        universo += 1
        m = re.match(
            r"O199 colab=(\d+) dia=(\d{4}-\d{2}-\d{2}): antes=sem folga",
            log.descricao,
        )
        if not m:
            sem_rastro += 1
            continue

        cid, dia = int(m[1]), date.fromisoformat(m[2])
        if cid not in cache:
            cache[cid] = Colaborador.objects.select_related(
                "empresa"
            ).filter(pk=cid).first()

        c = cache[cid]
        if c is None:
            sem_rastro += 1
            continue

        comp = competencia_do_fato(c, dia)
        txt = competencia_entregue(c.empresa_id, *comp, registro=True)
        if not txt:
            continue

        fd = FolgaDia.objects.filter(
            escala_colaborador__colaborador_id=cid,
            data=dia,
            calendario_origem_id=None,
            gerado_em__gt=txt.gerado_em,
            gerado_em__lte=log.criado_em,
        ).first()

        if not fd:
            continue

        marca("B2_folga_candidata", cid, dia)

        validada = PerguntaDisputa.objects.filter(
            pk=log.objeto_id
        ).values_list("validada_em", flat=True).first()

        if validada and validada < txt.gerado_em:
            marca("B2_janela_temporal_candidata", cid, dia)

        cel = CelulaDia.objects.filter(
            colaborador_id=cid, data=dia, origem="gerada"
        ).first()

        if cel:
            if cel.trabalha is not False:
                marca("B2_celula_divergente_candidata", cid, dia)
            carimbo = cel.regenerada_em or cel.gerada_em
            if txt.gerado_em < carimbo <= log.criado_em:
                marca("B2_celula_tocada_candidata", cid, dia)

    hoje = date.today()
    ok, stale, sem_vinculo = medir_stale(
        hoje, hoje + timedelta(days=45)
    )

    for cid, dia, *_ in stale:
        if cid not in cache:
            cache[cid] = Colaborador.objects.select_related(
                "empresa"
            ).get(pk=cid)
        marca("stale_futura", cid, dia)

    print("aceites", universo, "sem_rastro", sem_rastro)
    print("tripwire", ok, len(stale), sem_vinculo)

    for (rotulo, ano, mes), dias in sorted(grupos.items()):
        ids = {cid for cid, dia in dias}
        minutos = sum(
            minutos_previstos_do_dia(cache[cid], dia)
            for cid, dia in dias
        )
        print(rotulo, ano, mes, len(ids), len(dias), minutos,
              ",".join(f"col{cid:03d}" for cid in sorted(ids)))
```

A sonda produz candidatos por competência, com minutos previstos pela função real. Os carimbos antecedem o commit, o K6 consulta a entrega vigente e a auditoria pode ser incompleta. O tripwire tem domínio futuro, pois o passado possui irretroatividade. `app/folha/models.py:176-227`, `app/core/auditoria.py:8-24`, `app/escala/utils.py:2427-2478`, `app/ponto/management/commands/tripwire_celulas.py:1-8`.

Causalidade, falsos positivos e negativos zerados, diferença monetária e certificação na competência anterior [nao verificado]. A sonda permanece por executar.

## 3. Teto esgotado

**Sim.** O teto do dossiê é uma fatia integral e uma volta de verificador. A construção ocorreu e x_1/x_2 são as duas partes dessa volta. `x_4_dossie_fatia1.md:192`.

A lei restringe agora a decisão a reduzir ao que cabe no teto ou encerrar. Os bloqueios de concorrência, exportada e certificação continuam exigíveis. `CLAUDE.md:166-178,231-233,277-283`, `app/docs/CORTES.md:972`.

## 4. Decisão única

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (5) + PRINCIPIO: (c) encerrar a fatia 1 sem pouso | contestavel.** `CLAUDE.md:166-174,277-283`. [nao verificado]

Corrigir B1 e B2 exigiria outra construção e certificação concorrente. O teto não comporta esse trabalho. `CLAUDE.md:177-178,231-233`.

Para reduzir, seria necessário retirar as novas aquisições antecipadas e conferências associadas:

- Edição avulsa, preservando sua guarda e a proteção anterior do ato humano. `app/ponto/portas/celula.py:738-779`.
- Troca e permuta. `app/ponto/portas/celula.py:928-950,1225-1255`.
- Aceite avulso de folga. `app/chamados/services/validacao.py:763-778,826-829`.
- Resolver ordinário. `app/ponto/services/veredito_celula.py:514-532`.

Retirar somente o Resolver deixa outros cruzamentos E → C contra C → E. Manter apenas releituras conserva a possibilidade de entrega concorrente. Os controles R1–R7 perderiam parte de seu objeto, e os K1–K4 são provas de conservação. `app/ponto/portas/celula.py:285-297,738-779`, `app/ponto/tests/test_ordem_cadastro_oc1.py:150-278`.

Recorte autônomo certificado que valha o pouso dentro do teto [nao verificado]. A inteira e o DIFF também estão [nao verificado]. [nao verificado]

**Linha de saldo proposta**

> ORDEM-CADASTRO-CELULA f1 ENCERRADA SEM POUSO — teto consumido, B1 regressivo e B2 herdado. 0/17 travamentos atribuídos ao cadastro. Reabre mediante ≥10 colabs afetados pela causa comprovada, dinheiro errado já exportado ou bug comprovado no caminho obrigatório de outra fatia, com teto próprio escrito e prova pela colheita existente. B2 permanece saldo da integração da f3. [nao verificado]

`CLAUDE.md:166-174,228-235,250-283`, `x_3_ocorrencias.txt:5-7`.

## 5. Destino de B2

**ORDEM-CADASTRO-CELULA, fatia 3, saldo de integração entre os escritores e a autoridade da entrega.** A origem da cura continua sendo o aceite/declaração. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:191,2133`, `app/docs/LEIS.md:59,65`.

Quando essa integração for caminho obrigatório da f3, B2 bloqueia seu pouso. Se ultrapassar o contrato ou teto da f3, permanece saldo estrutural registrado, com aviso ao DP para os casos identificados pela medida. `CLAUDE.md:166-174,231-233`, `app/docs/LEIS.md:124`.

Preservar K6/K9 e a guarda vigente. O aval da O121 sobre atos humanos possui jurisdição expressa e limitada. `app/folha/export.py:670-741`, `app/docs/CORTES.md:989-996`, `CLAUDE.md:193-197`.

## 6. Efeito nas dependências

| Opção | FOLGA-TRABALHADA-RESOLVE | Fatia 3 |
|---|---|---|
| (a) Corrigir | Poderia receber a garantia comum do aceite e Resolver após certificação. Continuaria dependente da DIA e do K1. | Receberia as portas humanas coordenadas. |
| (b) Reduzir | Perderia a garantia comum de serialização. | Perderia a premissa de proteção já certificada nas portas retiradas. |
| **(c) Encerrar** | Continua esperando a resolução da classe, DIA e autoridade de competência. Os cinco casos medidos seguem para o DP. | Segue seu contrato integral, incluindo fechamento, publicador, K1, LU2-06 e prova concorrente de integração com os escritores. | [nao verificado]

Fundamentos `app/docs/BACKLOG.md:12,1165,2231`, `app/docs/RELATO.md:2186,2725,2871`, `app/docs/CORTES.md:702`, `x_5_fecho_fatia2.md:21`.

O encerramento da f1 consome sua vez de construção. A dependência técnica da FOLGA permanece registrada. `CLAUDE.md:274-283`, `app/docs/BACKLOG.md:12`.

## 7. Perguntas de lei

**0.** PRINCIPIO, MENOS-E-MAIS, LAÇO e ENTRADA-DE-OBRA respondem à decisão. `CLAUDE.md:162-184,198-207,228-283`, `app/docs/LEIS.md:59-65,140`.

Leitura concluída. Nenhum arquivo criado, editado ou apagado.

## 23/12 05:21 · sessao 83c3257454cf · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: construtor | onde: app/ponto/services/fechamento.py:1646

## 1. ENTRADA-DE-OBRA — Já faz?

| Pedido da fatia 3 | Estado da árvore |
|---|---|
| Recálculo com trava ordenada | Existe para a guarda da competência 09, incluindo releitura da empresa e recusa por entrega concorrente, inversão de ordem ou mudança de empresa. `app/ponto/services/fechamento.py:782-800,1122-1156` |
| Aprovação individual | Parcial. O crivo ocorre antes da escrita. O ramo com TXT salva o objeto inteiro; o outro usa atualização condicional. Falta serialização Empresa → Colaborador. `app/ponto/views.py:1498-1544`, `app/ponto/services/fechamento.py:1658-1686` |
| Aprovação em lote | Falta. O crivo precede a atualização, e a tranca acontece em chamada subsequente. `app/ponto/views.py:1320-1395` |
| Tranca e reabertura | Existem as portas e a idempotência. Falta coordenação com os atos concorrentes. `app/ponto/services/fechamento.py:1784-1836` |
| Publicador | Trava o lote. O motor casa os titulares antes do atomic de gravação. O carimbo definitivo da publicação ocorre em outro atomic. `app/holerite/motor.py:337-411`, `app/holerite/management/commands/processar_lote_holerite.py:53-94,124-147` |
| Marca paga fora | Ausente. A candidatura m11 encerrou sem pouso, transferindo K1 e suas três pendências à ORDEM. `app/docs/RELATO.md:2197` |

**K1 para o DP:** cadastro reversível do pagamento realizado fora do sistema, por empresa e competência, para que a proteção das células e a cobrança reconheçam esse pagamento. `app/docs/CORTES.md:702`, `app/docs/RELATO.md:3109`

Hoje a competência paga fora pode continuar aberta para K6 e para a cobrança. A proteção K9 depende do TXT vigente ou do holerite publicado do próprio colaborador. O marco visual `paga` depende de holerite publicado. `app/folha/export.py:670-742`, `app/chamados/services/cobranca_folha.py:39-72`, `app/ponto/services/fechamento.py:1905-1931`

**Distinção indispensável:** o pagamento externo protege a célula. A guarda do gravado do fechamento continua vinculada à exportação, conforme decisão já registrada. `app/docs/RELATO.md:3109`, `app/docs/LEIS.md:161`

## 2. Quanto afeta?

| Medida existente | Número e procedência |
|---|---|
| Entrada original da ORDEM | 15 colaboradores, 106 dia-colab contrafactuais. `app/docs/BACKLOG.md:2232` |
| K1, LU2-06 | Três triplas da competência 10/2026, empresas 2, 3 e 4. Na simulação histórica, 620 colaboradores mudariam de estado e 1.134 chamados vivos sairiam da cobrança. `app/docs/RELATO-ARQUIVO.md:45711` |
| Marco de pagamento | 6 de 37 triplas divergentes na comparação histórica, chegando a 7 com a marca da 10. `app/docs/RELATO-ARQUIVO.md:45711` |
| Holerites da 10 | 418 colaboradores na empresa 2, 111 na 3, zero na 4, conforme levantamento de 27/11. `app/docs/RELATO.md:15641` |
| TXT da 10 | Zero exportações em todas as empresas na sonda de 25/11. A 09 possuía exportação protegida. `app/docs/RELATO.md:16011` |
| Diferenças do recálculo da 10 | 96 colaboradores entre 597 gravados das empresas 2 e 3, além de 58 sem mensal. Medida histórica do GUARDA-10-B. `app/docs/RELATO.md:15998` |
| FOLGA-TRABALHADA | 70 dias de 40 colaboradores, com alteração de minutos nas competências 08 a 12. `app/docs/RELATO.md:2926` |
| Corrida do publicador | B3 registrado como ocorrência estrutural sem regressão nem alteração monetária demonstrada naquele laudo. `app/docs/RELATO.md:1619,1623` |

**Medida faltante:** incidência efetiva das corridas de aprovação, tranca e publicação, colaboradores atingidos por elas, minutos efetivamente alterados e dinheiro exportado incorretamente [nao verificado].

O K1 possui medida histórica acima do limiar de entrada. A exposição do publicador precisa de medida própria. `CLAUDE.md:263-269`, `app/docs/RELATO-ARQUIVO.md:45711`

### Sonda de leitura

A sonda abaixo mede exposição atual por competência, usando o universo do fechamento, K6, K9, o crivo real de aprovação e o juiz da cobrança. Inclui a 09 como controle e as competências históricas alcançadas pelo cadastro previsto. Os minutos são os registrados no mensal dos grupos expostos. `app/ponto/services/fechamento.py:511-572`, `app/folha/export.py:670-742,881-898`, `app/chamados/services/cobranca_folha.py:39-72`, `app/ponto/models.py:437-450`

Salvar o código em arquivo próprio e executar `bin/sonda_leitura.sh <arquivo.py>`. Para sombra, acrescentar `--sombra`. `bin/sonda_leitura.sh:4-5,54-68`

```python
from collections import Counter, defaultdict

from colaboradores.models import Empresa
from chamados.models import ChamadoColaborador
from chamados.catalogo.motor import VIVOS
from chamados.services.verbos import particionar_verbos
from chamados.services.cobranca_folha import dia_do_chamado, muda_a_folha
from folha.export import (
    competencia_entregue, competencia_fechada_para_celula,
    classificar_export, hash_do_txt,
)
from folha.models import ExportacaoDominio
from holerite.models import Holerite
from ponto.janelas import janela_atual
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.fechamento import (
    universo_da_competencia, marcos_da_competencia,
)

def cols(ids):
    return " ".join(f"col{i:03d}" for i in sorted(set(ids)))

def alvo(e, m, a):
    return (a, m) < (2026, 9) or (
        (a, m) == (2026, 10) and e in (2, 3, 4)
    )

chamados = defaultdict(Counter)
cobrados = defaultdict(set)
holerites = defaultdict(Counter)
expostos = defaultdict(set)
cache = {}

qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
verbos = particionar_verbos(qs)["mapa"]
sem_data = 0

for ch in qs.select_related("colaborador__empresa").iterator():
    dia = dia_do_chamado(ch)
    if dia is None:
        sem_data += 1
        continue
    emp = ch.colaborador.empresa_id
    fim = janela_atual(dia, ch.colaborador.empresa)[1]
    k = emp, fim.month, fim.year
    chamados[k]["vivos"] += 1
    if muda_a_folha(ch, cache=cache):
        chamados[k]["vivos_comp_aberta"] += 1
        if verbos.get(ch.pk) == "cobrar":
            chamados[k]["cobrar_comp_aberta"] += 1
            cobrados[k].add(ch.colaborador_id)

for cid, emp, doc, m, a, lote, pub in Holerite.objects.values_list(
    "colaborador_id", "colaborador__empresa_id", "empresa_folha_id",
    "competencia_mes", "competencia_ano", "lote_id", "lote__publicado_em"
).iterator():
    k = emp, m, a
    holerites[k]["recibos"] += 1
    if doc is not None and doc != emp:
        holerites[k]["empresa_documento_diferente"] += 1
    if lote is None:
        holerites[k]["sem_lote"] += 1
    elif pub is None:
        holerites[k]["lote_sem_publicacao"] += 1
        if not competencia_fechada_para_celula(emp, m, a, cid):
            expostos[k].add(cid)

mensais = FechamentoMensal.objects
txts = ExportacaoDominio.objects
triplas = set(chamados) | set(holerites)
triplas.update(mensais.values_list(
    "colaborador__empresa_id", "mes", "ano"
).distinct())
triplas.update(txts.values_list("empresa_id", "mes", "ano").distinct())

empresas = {e.pk: e for e in Empresa.objects.all()}
triplas.update((e, m, 2026) for e in empresas for m in (9, 10, 11, 12))

print("chamados_sem_data", sem_data)

for e, m, a in sorted(triplas, key=lambda k: (k[2], k[1], k[0])):
    k = e, m, a
    ids = set(universo_da_competencia(m, a, e).values_list("pk", flat=True))
    abertos = {
        i for i in ids
        if not competencia_fechada_para_celula(e, m, a, i)
    }
    fm = mensais.filter(colaborador_id__in=abertos, mes=m, ano=a)
    ed = competencia_entregue(e, m, a, registro=True)
    marcos = marcos_da_competencia(e, m, a)

    print(k, "alvo_K1", int(alvo(*k)), "universo", len(ids),
          "K9_abertos", len(abertos), "K6", int(bool(ed)),
          "paga_hoje", int(marcos["paga"]),
          "TXT_registros", txts.filter(empresa_id=e, mes=m, ano=a).count())
    print("chamados", dict(chamados[k]), "cobrar", cols(cobrados[k]))
    print("publicador", dict(holerites[k]), [nao verificado]
          "K9_abertos_com_recibo", len(expostos[k]), cols(expostos[k]))
    print("colabs_K9_abertos", cols(abertos))

    print("dias_gravados_expostos", DiaPago.objects.filter(
        colaborador_id__in=abertos, mes=m, ano=a,
        tipo=DiaPago.TIPO_DIA, versao="motor"
    ).values("colaborador_id", "data").distinct().count())

    for campo in ("minutos_previstos", "minutos_realizados", "minutos_abonados"):
        valores = list(fm.values_list(campo, flat=True))
        print(campo, sum(v for v in valores if v is not None),
              "nulos", valores.count(None), "sem_mensal", len(abertos)-len(valores))

    if (a, m) in {(2026, 9), (2026, 10), (2026, 11), (2026, 12)}:
        aprovados = list(mensais.filter(
            colaborador__empresa_id=e, mes=m, ano=a, status="aprovado"
        ).select_related("colaborador"))
        itens = classificar_export(empresas[e], m, a, fechamentos=aprovados)
        travados = {
            it["colaborador_id"] for it in itens if it["travas_aprovacao"]
        }
        print("aprovados_com_crivo_atual", len(travados), cols(travados))

    if (a, m) == (2026, 9) and ed:
        print("TXT_hash_divergente", int(hash_do_txt(ed.conteudo) != ed.hash_sha256))
```

Fontes adicionais da sonda: `app/holerite/models.py:103-125,173`, `app/ponto/models.py:316-328`, `app/folha/models.py:75-86`, `app/folha/export.py:570-579`, `app/chamados/services/verbos.py:30-62`.

A diferença entre empresa do documento e empresa atual pode decorrer de transferência legítima. A existência de recibo ainda sem publicação representa exposição à janela transacional. A ocorrência histórica da corrida permanece [nao verificado]. `app/holerite/models.py:115-125`, `app/holerite/management/commands/processar_lote_holerite.py:85-147`

**Portão final da LU2-06:** medir novamente na sombra com a marca real, apresentar os destinos dos chamados, confrontar 1.134/620 e comprovar a preservação do hash da 09. A sonda acima permite estabelecer a base dessa comparação. `app/docs/CORTES.md:702`

Execução da sonda [nao verificado].

## 3. Cabe em saída que já existe?

- **K1:** cabe na porta administrativa existente. Falta o cadastro, seu escritor e a trilha reversível. `app/config/urls.py:24`, `app/folha/admin.py:1-2`, `app/docs/CORTES.md:702`.
- **Diferença de valores da 10:** lista ao DP por colaborador e rubrica, conforme GUARDA-10-LISTA-DP. O valor efetivamente pago fora carece de fonte no sistema. `app/docs/RELATO.md:15998`.
- **Aprovação e publicador:** reutilizar o crivo, a recusa administrativa e o estado de erro do lote. A serialização precisa acontecer dentro das portas existentes. `app/ponto/views.py:1332-1399,1533-1544`, `app/holerite/management/commands/processar_lote_holerite.py:95-147`.
- **Fatia 2:** permanece encerrada pela saída por aviso, conforme `x_2_fecho_da_fatia2.md:3-12` (anexo fornecido).

## 4. Depende de juiz em obra?

**A autoridade que a FOLGA espera possui três partes.**

| Pergunta | Autoridade |
|---|---|
| Competência do fato | `competencia_do_fato`, existente. `app/ponto/services/fechamento.py:2004-2011` |
| Ato humano pode prosseguir? | `motivo_que_barra_ato_humano`, existente e já consumida pelo Resolver. `app/ponto/services/fechamento.py:2037-2104`, `app/ponto/services/veredito_celula.py:514-538` |
| Competência já paga? | `competencia_ja_paga`, K10 autorizado, ainda pendente de implementação. `app/docs/PROMPTS.md:2328`, `app/docs/RELATO.md:6340,2197` |

K10 possui predicado definido, composto por K6 ou marca externa ativa. K9 conserva o holerite publicado próprio como proteção individual. `app/docs/RELATO.md:12325`, `app/folha/export.py:711-742`

### DIA

- **B:** mapa interno do motor, com decisão pendente. `app/docs/CORTES.md:1217`, `app/docs/RELATO.md:7`.
- **F:** destino da sobra na grade, com decisão pendente. `app/docs/CORTES.md:1221`, `app/docs/RELATO.md:5`.
- **H:** cobrança que cruza a meia-noite, com decisão pendente. `app/docs/CORTES.md:1222`, `app/docs/RELATO.md:6`.

O recorte desta fatia pode consumir as autoridades atuais e serializar os atos. A definição do dia, a atribuição dos minutos e a geometria da cobrança permanecem sob responsabilidade da DIA. Eventual alteração compartilhada em `disputa_emissao.py` exige conciliação com H. `CLAUDE.md:273-276`, `app/docs/CORTES.md:1217-1226`

Existe também interseção expressa com o B3 residual da O121, referente à publicação ou tranca durante ato administrativo. A mesma prova concorrente serve às duas obras. `app/docs/BACKLOG.md:1415`

## 5. Decisão

**DECIDIDO PELA LEI L-001, L-007 e ENTRADA-DE-OBRA — CONSTRUIR o recorte mínimo | contestável.** `app/docs/LEIS.md:59,65`, `CLAUDE.md:255-283`

- **K1:** construir pelo impacto histórico medido e pelo corte literal LU2-06. `app/docs/RELATO-ARQUIVO.md:45711`, `app/docs/CORTES.md:702`.
- **Publicador e fechamento:** construir exclusivamente a serialização necessária ao contrato herdado e à integração da FOLGA. A justificativa é estrutural. O impacto monetário dessas corridas permanece [nao verificado]. `app/docs/BACKLOG.md:2232`, `app/docs/RELATO.md:1358,1619`.

## 6. Contrato da fatia 3/3

**Teto:** uma volta de construção e uma de verificador, conforme o teto registrado da divisão em três fatias. `app/docs/RELATO.md:1358`

### Recorte de construção

1. **Fechamento.** Adquirir Empresas por PK e Colaboradores por PK antes de reler o universo, a titularidade e o crivo. Aprovação e eventual tranca do mesmo ato ficam coordenadas até o commit. Preservar aprovação parcial, seleção manual e os retornos existentes. `app/ponto/views.py:1285-1395,1489-1544`, `app/ponto/services/fechamento.py:1646-1700,1784-1836`.

2. **Publicador.** Coordenar o casamento definitivo, a consulta dos recibos já publicados, a gravação e o carimbo do lote. Relê-se a titularidade sob trava. Universo novo exige reinício integral da unidade transacional ou recusa pela porta existente. `app/holerite/motor.py:200-258,312-411,489-514`, `app/holerite/management/commands/processar_lote_holerite.py:85-147`.

3. **K1.** Cadastro ativo por empresa, mês e ano, com escritor de marcação/desfazimento, trilha e tela administrativa. Carga histórica anterior a setembro de 2026 e cobertura da 10 das empresas 2, 3 e 4. Uma Empresa por transação, inclusive na reversão. `app/docs/BACKLOG.md:2567`, `app/docs/RELATO.md:191,194,2164`.

4. **K10 e consumidores.** Implementar a autoridade autorizada, consumir a marca na proteção da célula e na fronteira da cobrança. O marco `paga` segue o K10 contratado. Preservar a evidência independente de holerite publicado utilizada pelo F1 e pelo K9. `app/docs/RELATO.md:6340`, `app/docs/RELATO-ARQUIVO.md:45711`, `app/ponto/management/commands/materializar_turnos.py:27-48`.

Reutilizar `travar_entrega`, `exigir_entrega_travada` e `PerguntaDisputa.trava_na_ordem`. `app/folha/export.py:601-667`, `app/chamados/models.py:3239-3306`.

### RED pela regra — respostas anteriores à construção

| Caso | Resposta exigida | Mutante |
|---|---|---|
| Edição vence aprovação individual ou lote | Crivo relido recusa ou pula a pessoa que ficou inelegível | Crivo somente antes da trava |
| Tranca vence Resolver em competência com TXT | Resolver recusa conforme veto humano existente | Consulta de tranca antecipada |
| Publicação vence Resolver | K9 identifica holerite publicado antes da decisão do ato | Soltar Empresa antes do carimbo | [nao verificado]
| Transferência entre casamento inicial e publicação | Titularidade relida, operação coerente ou reiniciada | Objeto antigo, Empresa adquirida tardiamente |
| Falha no carimbo da publicação | Recibos novos revertidos; repetição idempotente | Dois commits independentes | [nao verificado]
| Competência 10 paga fora, sem TXT nem holerite | Célula protegida, cobrança retirada com destino, backfill recusado | Consumidor lê apenas K6 |
| Carga E1/E2 com falha em E2 | E1 concluída, E2 revertida, retomada sem duplicação | Atomic global |
| Desfazimento repetido | Uma reversão efetiva com trilha coerente | Trilha duplicada |

Fundamentos dos casos: `app/ponto/views.py:1320-1395,1508-1544`, `app/ponto/services/fechamento.py:2037-2104`, `app/holerite/motor.py:337-411`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/docs/CORTES.md:702`, `app/docs/RELATO.md:191,2164`.

**Controles obrigatórios:**

- Aprovação parcial e idempotência do carimbo. `app/folha/tests/test_porta_folha.py:33-91`.
- TXT vigente, TXT revogado, holerite próprio e holerite de outro colaborador. `app/folha/export.py:670-742`.
- Prévia sem gravação, republicação e rollback. `app/holerite/tests/test_selo_job_lote.py:100-140`, `app/holerite/tests/test_selo_c3_lote_atomico.py:67-116`.
- Recálculo permitido da competência 10, preservada a guarda da 09. `app/ponto/tests/test_guarda_10_b.py:152-163`.
- Tranca/reabertura e os ganchos da fila, incluindo subprocesso que precisa observar o commit. `app/chamados/services/competencia_trancada.py:188-238,264-332`.

Os REDs devem chamar as portas existentes na base. A falha deve decorrer da resposta de negócio esperada. O erro de importação dos três módulos novos foi precisamente o bloqueio que encerrou a m11. `app/docs/RELATO.md:2197`

### Censo para o construtor

```text
leitores:
  app/folha/export.py:670-742
  app/ponto/services/fechamento.py:1905-1931,2037-2104
  app/ponto/services/veredito_celula.py:514-538
  app/ponto/portas/celula.py:773-788
  app/colaboradores/services/calendario.py:201-214
  app/ponto/management/commands/gerar_celulas.py:182-214
  app/ponto/management/commands/materializar_turnos.py:27-48
  app/escala/services/cadastro_realidade.py:612-667
  app/chamados/services/tarefa_do_dia.py:612-639
  app/chamados/models.py:401-424
  app/chamados/services/fio.py:1141-1143,1730-1740
  app/chamados/services/vigia_fio.py:839-861
  app/chamados/services/cobranca_folha.py:39-72
  app/chamados/views_cobrar.py:78-114

escritores:
  app/ponto/views.py:1386-1395,1542-1544
  app/ponto/services/fechamento.py:1646-1700,1784-1836
  app/folha/views.py:162-163,243
  app/holerite/motor.py:394-514
  app/holerite/management/commands/processar_lote_holerite.py:53-94,124-147
  app/holerite/views.py:1173-1205
  app/chamados/services/competencia_trancada.py:188-238,264-332
  app/colaboradores/services/colaborador.py:72-91,152-161
```

A porta avulsa de holerite e a transferência entram como controles de integração. A m11 guardada e seus diffs integrais estão [nao verificado].

**Portão LU2-06:** a espinha ainda utiliza a entrega K6. A prévia de cobrança discrimina somente exportada e sem data. A migração deve alcançar a decisão comum à prévia e ao envio, com destino dos chamados conforme a regra. `app/chamados/models.py:416`, `app/chamados/services/fio.py:1730-1740`, `app/chamados/views_cobrar.py:95-114`

### Cruzamentos obrigatórios

| Arquivo | Condição de integração |
|---|---|
| `app/ponto/services/espelho.py:1031-1082` | Preservar a autoridade do período e a apuração comum. |
| `app/ponto/services/dia_pago.py:478-535,669-761` | Preservar retrato exportado e exceção já autorizada da 09. |
| `app/folha/porta_export.py:378-419` | Continuar medindo exportadas pela autoridade de entrega. A marca externa possui jurisdição própria. |
| `app/ponto/services/fechamento.py:1945-1957` | Preservar a guarda baseada em competência e TXT vigente. |

**PRONTO:** RED comportamental na base, controles verdes, mutantes mortos, prova concorrente com `TransactionTestCase`, verificador, inteira e portão LU2-06 certificado. `CLAUDE.md:163-178`, `app/escala/tests/test_atomicidade_plano_folgas.py:13-45`, `app/docs/CORTES.md:702`

## 7. Perguntas de lei — 0

L-001, L-002, L-003, L-006, L-007, L-011 e L-117, juntamente com o corte LU2-06, o GUARDA-10-B e a autorização literal do K10, respondem ao desenho. Cabe registrar formalmente a autorização já recebida do K10 ao incorporá-lo. `app/docs/LEIS.md:59-69,140,160-161`, `app/docs/CORTES.md:702`, `app/docs/PROMPTS.md:2328`

**Estado da entrega:** somente leitura. Nenhum arquivo criado, editado ou apagado. Testes, sonda e dados atuais de prod

[truncado em 20000 de 20139 caracteres]

## 23/12 05:20 · sessao 15857cd1c542 · - · - · origem=Ronald (tmux)

- A medida de 15 colabs/106 dias é contrafactual da MAPA-TRAVAS f1, não medida de dano real causado ou curado pela oc1. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:939`.
- A sondagem anterior registrou 208 dias, 70.120 minutos previstos e zero em entregue. `app/docs/RELATO.md:926`.
- B2 ocorrido, célula velha atribuível à concorrência e dinheiro errado já exportado estão [nao verificado].
- A sonda encaminhada ao agente principal utiliza K6, competência do fato, trilha `val_perg_folga`, timestamp da foto manual e o tripwire real de células futuras, em transação somente leitura. `app/folha/export.py:670-709`, `app/ponto/services/fechamento.py:1993-2000`, `app/chamados/services/validacao.py:607-612`, `app/escala/models.py:1740-1759`, `app/ponto/management/commands/tripwire_celulas.py:12-67`.
- Os resultados serão candidatos. Atribuição causal, transações históricas, falsos positivos/negativos e impacto monetário permanecem [nao verificado]. `app/folha/models.py:176-227`, `app/core/auditoria.py:8-24`. 

Nenhum arquivo criado ou alterado.

## 23/12 05:20 · sessao 1dc578154355 · FURO-APURADO-FALSE-EM-VEZ-DE-NONE · leitura · origem=Code

RESUMO: achado | proximo: encerra | onde: app/ponto/services/dia_pago.py:365

## 1. JA FAZ?

**Não. O defeito permanece.**

- `fechamento.py:487-491` continua declarando expressamente a dívida.
- `fechamento.py:493-508` entrega somente os furos cujo encerramento foi afirmado.
- `dia_pago.py:365` grava `False` para qualquer dia fora dessa lista, inclusive em voo.
- As duas versões da lavratura, motor e oráculo, recebem a mesma lista. `app/ponto/services/fechamento.py:1495,1552`.

A causa C corrigiu a atribuição do dia utilizando o mapa publicado pelo motor e introduziu a recusa quando falta resposta nesse mapa. O contrato de `furo_apurado` permanece intacto. `app/ponto/services/dia_pago.py:109-119,365`, `app/ponto/services/fechamento.py:1283,1510-1511`.

As antigas dependências de fila também perderam o objeto. ABONO pousou em 20/12 e COMPETENCIA-PAGA encerrou sem pouso em 21/12. `app/docs/BACKLOG.md:2345,2567`.

Confirmação independente do hash e histórico completo dos pousos [nao verificado].

## 2. QUANTO AFETA DE VERDADE?

**328 linhas e 296 pessoas com estado diário incorreto**, conforme a medida de 19/12. `x_3_backlog.txt:1868`, `app/docs/BACKLOG.md:1868`.

O censo dos leitores atuais apresenta o seguinte resultado.

| Leitor | Consequência |
|---|---|
| Vigia O140 | Considera `False` e `True` igualmente apurados. `app/ponto/services/dia_pago.py:665-666` |
| Porta do TXT | Publica o contador estrutural O140, fora de `falhas`. `app/folha/porta_export.py:490-500,735-737` |
| Selo | Conta a ocorrência, sem alterar o veredito pelo O140 isoladamente. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:287-307,396-409` |
| Backfill histórico | Seleciona linhas nulas. `app/ponto/services/dia_pago.py:726-737` |
| Espelho e PDF | Leem listas produzidas pelo motor. `app/ponto/services/espelho.py:384`, `app/relatorios/pdf_espelho.py:293-297` |
| Prontidão | Consome horas e grade. `app/folha/export.py:1255-1285` |
| Painel de furos | Consome o estado D4 e os marcos da ata. `app/relatorios/furos.py:138-188` |
| Rubricas | O campo está expressamente excluído dos campos monetários. `app/ponto/services/dia_pago.py:166-169` |
| Pauta | A decisão diária usa listas do motor, decisões cadastradas e dias em curso. `app/ponto/services/dia_decidido.py:346-355` |

Existem ainda leitores técnicos que fotografam todos os campos do `DiaPago` e detectam diferenças, incluindo essa coluna. `app/chamados/services/foto_e4b.py:126-131,258-263,300`.

**Nenhum leitor de produção identificado decide tela, prontidão, liberação do TXT, rubrica ou pauta pelo `False` indevido.** Os consumidores específicos do campo são controles de apuração e backfill. `app/ponto/services/dia_pago.py:665-666,726-737`, `app/folha/porta_export.py:735-737`.

A sonda fornecida também possui uma limitação. Ela considera o `False` conhecido e concordante com a ausência na lista dos afirmáveis, deixando passar precisamente este defeito. `logs/REGISTRO-LIMPO/nove_sombra/r.md:796-809`, anexo x_2.

### A lavra seguinte corrige?

**Sim, na próxima lavra elegível e bem-sucedida após o encerramento do dia.** O escritor substitui atomicamente todas as linhas daquela competência e versão. `app/ponto/services/dia_pago.py:380-383`.

A antiguidade do defeito não garante sua correção diária em toda a frota. O cron atual agenda recálculo dos colaboradores tocados e a recusa introduzida pela causa C pode preservar a lavra anterior. `app/config/crons.py:1240-1249`, `app/ponto/services/fechamento.py:1509-1511`.

- Linhas já corrigidas, persistentes ou congeladas em exportada [nao verificado].
- Dinheiro efetivamente exportado incorretamente por essas linhas [nao verificado].
- Movimento monetário decorrente da troca isolada do campo nas linhas existentes é zero pelo contrato das rubricas. `app/ponto/services/dia_pago.py:166-169`.

Nenhuma contagem faltante decide a entrada diante do censo atual de consumidores. A sonda adicional fica dispensada pelo critério da ENTRADA-DE-OBRA. `CLAUDE.md:263-272`.

## 3. CABE EM SAIDA QUE JA EXISTE?

**Sim.** A relavratura existente recompõe a resposta quando o dia termina, mediante recálculo elegível. `app/ponto/services/fechamento.py:493-508`, `app/ponto/services/dia_pago.py:365,380-383`.

O erro de representação fica registrado como saldo. A entrada vigente permite encerrar pela saída existente. `CLAUDE.md:270-282`.

## 4. DEPENDE DE JUIZ EM OBRA?

| Causa | Dependência |
|---|---|
| B | Pode alterar `datas_falta`, pois a presença de trabalho por dia depende do mapa dos períodos. `app/ponto/motor_calculo_v2.py:2794-2799,3005-3039` |
| F | Atua na destinação da sobra na grade. Alterações de ata podem repercutir indiretamente nos insumos. `app/escala/utils.py:1994-2012`, `app/ponto/juiz_batida.py:240-247` |
| H | Atua na cobrança que atravessa meia-noite. `app/chamados/services/disputa_emissao.py:786-813,874-882` |

`dias_encerrados` já existe e aplica em lote o mesmo predicado de encerramento. `app/ponto/turnos.py:2079-2148`.

**A cura proposta mudaria o contrato do escritor e consumiria as autoridades existentes.** Não exigiria modificar o mapa que B está unificando, a grade de F ou a cobrança de H. O conteúdo futuro de `datas_falta` poderá mudar por B. `app/ponto/services/dia_pago.py:151-169`, `app/docs/CORTES.md:1216-1223`.

A dependência de implementação das três causas, portanto, não justifica transformar este saldo em fatia da DIA. `CLAUDE.md:273-275`.

## 5. DECISÃO ÚNICA

**ENCERRAR COM LINHA DE SALDO.**

DECIDIDO PELA LEI ENTRADA-DE-OBRA (2)(3) | contestável. `CLAUDE.md:263-272,282-283`.

Linha de saldo proposta para o BACKLOG, item de `app/docs/BACKLOG.md:1868`.

> FURO-APURADO-FALSE-EM-VEZ-DE-NONE — ENCERRADA SEM POUSO pela ENTRADA-COM-APETITE-V2. Achado permanece em dia_pago.py:365. Medida 19/12: 328 linhas/296 pessoas. Nenhum consumidor decisório de produto identificado. O140 estrutural fora de falhas. Autocorrigível na próxima lavra elegível após encerramento. Persistência em produção [nao verificado]. [nao verificado]

## 6. BRIEF

Sem abertura de construtor, conforme a decisão de encerramento. `CLAUDE.md:282-283`.

## 7. PERGUNTAS DE LEI

**0.**

Leis lidas que resolvem a entrada.

- L-002 — autoridade única. `app/docs/LEIS.md:60`.
- L-073 — teto temporal pelo instante ou fato encerrado. `app/docs/LEIS.md:102`.
- L-092 — preservação da exportada. `app/docs/LEIS.md:127`.
- ENTRADA-COM-APETITE-V2 — impacto, saída existente e encerramento. `CLAUDE.md:255-283`, `app/docs/CORTES.md:972`.

## 23/12 05:19 · sessao 5c39064bbb0f · - · - · origem=Ronald (tmux)

**Leitores decisórios:** nenhum encontrado com semântica de `False` = dia limpo. O vigia O140 distingue nulo de preenchido, a porta publica esse contador fora de `falhas`, e o selo mantém-no fora do veredito. `app/folha/porta_export.py:490-500,735-737,787-789,823,1394-1417`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:287-307,349-352,373,396-409`.

A tela, o espelho e a pauta usam outras autoridades para os furos. `app/relatorios/furos.py:138-163,175-188`, `app/ponto/services/espelho.py:371-386`, `app/ponto/services/dia_decidido.py:346-355`, `app/relatorios/pdf_espelho.py:293-297`. Prontidão usa horas e grade. `app/folha/export.py:1255-1285`.

**Leitores técnicos:** inventário do backfill identifica nulos, fotografias e DIFFs genéricos incluem todos os campos concretos, e a reversão confere igualdade integral. `app/ponto/management/commands/apurar_furo_da_exportada.py:56-67,95-113`, `app/chamados/services/foto_e4b.py:126-131,155-174,258-263,300`, `bin/snapshot_o263_comp10.py:88-108`, `bin/restore_o263_comp10.py:122-137`. Outros leitores indiretos [nao verificado].

**Auto-correção:** próxima lavra elegível após encerramento. O cron diário gera células e agenda mensal dos colaboradores tocados, portanto não garante relavrar todos os colaboradores. `app/config/crons.py:467,1240-1249`, `app/ponto/portas/celula.py:1449-1462,1518-1545`, `app/ponto/registro_batida.py:274-284`. Quantas das 328 linhas já se corrigiram [nao verificado].

Não identifiquei número faltante que determine uma decisão negocial e justifique sonda. `app/folha/porta_export.py:735-737`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:373,396-409`.

## 23/12 05:19 · sessao 705ff1932c32 · - · - · origem=Ronald (tmux)

**Decisão (c), encerrar a fatia 1 sem pouso.** O teto de uma construção e uma volta de verificador foi consumido. A lei admite reduzir ou encerrar, mantendo os bloqueios do pouso. `CLAUDE.md:166-174,231-233,277-283`, `app/docs/CORTES.md:972`.

A redução exigiria retirar ou restaurar à base:

- Aquisição e conferências novas de Empresa em `editar_dia`, preservando a guarda anterior e a trava original do ato humano. `app/ponto/portas/celula.py:738-779`.
- Aquisições em troca e permuta, com conferências dependentes. `app/ponto/portas/celula.py:928-935,949-950,1225-1231,1254-1255`.
- Aquisição antecipada no aceite avulso e recusas associadas. `app/chamados/services/validacao.py:763-778,826-829`.
- Nova aquisição no Resolver ordinário. `app/ponto/services/veredito_celula.py:514-532`.

Manter a aquisição nova apenas na edição avulsa ainda permite o cruzamento com a declaração C → E. A releitura isolada também não serializa a consulta da competência com o TXT. Nenhum recorte autônomo certificado foi demonstrado. Diff integral contra a base [nao verificado].

**B2 permanece saldo estrutural da ORDEM-CADASTRO-CELULA**, na fatia 3 enquanto integrar obrigatoriamente os escritores com a autoridade de entrega. Caso a integração ultrapasse o contrato ou teto da f3, fica como pendência explícita e aviso ao DP, sujeito à reabertura medida. A origem da cura continua sendo o aceite/declaração, usando a autoridade existente. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:191,2133`, `app/docs/LEIS.md:59,65,95,124`, `CLAUDE.md:166-174,228-235,270-283`.

| Opção | FOLGA | Fatia 3 |
|---|---|---|
| Corrigir | Poderia obter B1 do ft6 certificado, ainda sujeita à DIA, à guarda de entrega e ao pagamento externo. | Receberia portas humanas coordenadas, faltando certificar suas próprias origens. |
| Reduzir | Perde a garantia comum declaração/Resolver. | Perde a premissa de serialização dessas portas. |
| Encerrar | Continua dependendo da resolução da classe, da DIA e da autoridade de competência. Os cinco casos medidos permanecem na lista DP. | Segue seu contrato de fechamento, publicador, K1 e LU2-06, incluindo prova concorrente de integração com os escritores. | [nao verificado]

Fundamentos `app/docs/BACKLOG.md:12,1165,2231`, `app/docs/RELATO.md:2186,2725,2871`, `app/ponto/services/fechamento.py:1635-1661,1773-1798`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/docs/CORTES.md:702`, anexo x5 §5.

O corte de ato humano da O121 possui autorização literal restrita ao ato do admin em competência com TXT gerado e aberta. Ele não cobre a corrida ordinária do aceite. `app/docs/CORTES.md:989`, `CLAUDE.md:193-197`.

**Perguntas de lei: 0.** `CLAUDE.md:198-207,228-235,250-283`, `app/docs/LEIS.md:140`.

## 23/12 05:19 · sessao df17731bcbfe · - · - · origem=Ronald (tmux)

B1 e B2 confirmados por leitura das portas produtivas.

- **B1:** aceite inline/fio adquire C, pula E na validação e procura E posteriormente, quando a regeneração encontra cobrança viva. O Resolver ordinário e o aceite avulso agora adquirem E antes de C. Forma-se o ciclo E → C → E. `app/chamados/views_cobrar.py:211-226`, `app/chamados/services/fio.py:969-981`, `app/chamados/services/validacao.py:763-774`, `app/ponto/services/declarar_dia.py:208-223`, `app/ponto/portas/celula.py:285-297`, `app/ponto/services/veredito_celula.py:514-526`. O ciclo específico nasce na volta, conforme x_1 §8 e x_2 BLOQUEIA 1. Comparação independente com a BASE [nao verificado].
- **B2:** depois da última consulta K6, o TXT pode tomar E e registrar a entrega. A declaração ordinária grava `FolgaDia` mantendo C, sem E. Mesmo que a regeneração barre a célula, a declaração contabiliza o dia como feito. `app/ponto/services/declarar_dia.py:108-119,182-194,208-240`, `app/folha/views.py:126,163,298-301`, `app/escala/folgas.py:526-540`. Se a regeneração consultou `_exp` anteriormente, pode escrever sob uma resposta desatualizada mesmo após adquirir E. `app/ponto/portas/celula.py:252-297,349-375`. Defeito herdado conforme x_1 §6. Comparação independente com a BASE [nao verificado].

O histórico oferece marcadores para sondar B2: auditoria `val_perg_folga`, carimbo `validada_em`, `FolgaDia.gerado_em`, `ExportacaoDominio.gerado_em`, K6 e competência do fato. A ordem dos respectivos timestamps identifica candidatos, mas a ordem dos commits e a causalidade histórica permanecem [nao verificado]. `app/chamados/services/validacao.py:165-177,598-612`, `app/core/models.py:285-307`, `app/escala/models.py:1740-1765`, `app/folha/models.py:75-96,174-188`, `app/folha/export.py:670-707`, `app/ponto/services/fechamento.py:1993-2000`.

Ocorrência real das corridas, colabs, dias, minutos e dinheiro afetado [nao verificado]. Nenhum arquivo alterado.

## 23/12 05:19 · sessao b21bff978889 · - · - · origem=Ronald (tmux)

**K1 deve seguir para construção pelo recorte contratado.** O cadastro é necessário para informar ao sistema que a empresa já pagou uma competência fora dele, com trilha e reversão pela tela. `app/docs/CORTES.md:702`.

- A marca ainda está ausente. K6 reconhece TXT vigente, K9 protege a célula por K6 ou holerite próprio, e K10 foi autorizado para responder TXT vigente ou marca externa ativa. `app/folha/export.py:670-742`, `app/docs/RELATO.md:12325`.
- A marca externa protege a célula. O fechamento conserva sua guarda por exportação. `app/docs/RELATO.md:3109`.
- A medida histórica aponta 620 colaboradores e 1.134 chamados vivos em três competências-empresa. Era simulação em memória. Falta a prova com cadastro efetivo na sombra, destino dos chamados e integridade da 09. `app/docs/RELATO-ARQUIVO.md:45711`, `app/docs/CORTES.md:702`.
- O contrato mínimo e a sonda executável foram encaminhados ao agente principal. Execução da sonda, comportamento dos testes e impacto monetário efetivo [nao verificado]. [nao verificado]

**Atenção ao F1.** A proteção por holerite publicado também precisa permanecer no backfill após a migração de `marcos['paga']` para K10, inclusive após transferência e quando o titular está fora do universo do comando. `app/ponto/tests/test_materializar_turnos.py:131-154,202-217`, `app/docs/RELATO.md:194,12325`.

Nenhum arquivo alterado.

## 23/12 05:18 · sessao fdcdbda6e446 · - · - · origem=Ronald (tmux)

**O defeito pode ser tratado consumindo as autoridades existentes, sem modificar os juízes que a DIA ainda está unificando.**

- `dias_encerrados` é o carregador em lote de `dia_encerrado`, com aplicação do mesmo predicado por data. `app/ponto/turnos.py:2079-2148`.
- **B** pode mudar o conteúdo de `datas_falta`, pois a lista depende dos dias atribuídos aos períodos pelo motor. A representação de `None` pode consumir o resultado atual. `app/ponto/motor_calculo_v2.py:635-636,2794-2799,3005-3039`.
- **F** trata a destinação das sobras na grade. Uma mudança na ata pode repercutir nos insumos do motor e do encerramento, mas não exige alterar seus contratos para representar `None`. `app/escala/utils.py:1994-2012`, `app/ponto/juiz_batida.py:240-247`, `app/ponto/turnos.py:1907-1909`.
- **H** trata a exclusão de chamadas da fábrica pela virada da jornada. `app/chamados/services/disputa_emissao.py:786-813,874-882`. Não integra o predicado de encerramento nem a formação de `datas_falta`. `app/ponto/turnos.py:2079-2096`, `app/ponto/motor_calculo_v2.py:3005-3039`.
- A causa C está documentada como alteração dos leitores do mapa do motor em `app/docs/RELATO.md:1374`. A confirmação do efeito atual no escritor pertence à leitura do root em `dia_pago.py` e `fechamento.py`.

A decisão de entrada deve depender do efeito real nos leitores da lavratura. Eventual alteração das contagens fornecidas após os pousos está [nao verificado].

## 23/12 05:18 · sessao a3dbc2baf9a7 · - · - · origem=Ronald (tmux)

**Achado — fechamento parcialmente coordenado.**

- Recálculo da 09 com TXT vigente já tem ordem, releitura da empresa e recusas por entrega, ordem ou mudança de empresa. O motor roda antes da aquisição individual. `app/ponto/services/fechamento.py:782-800,1007-1011,1122-1156`.
- Aprovações individual e lote ainda têm crivo anterior à escrita e carecem de trava Empresa → Colaborador. Tranca e reabertura também carecem dessa coordenação. `app/ponto/views.py:1320-1395,1498-1544`, `app/ponto/services/fechamento.py:1646-1700,1784-1836`.
- Resolver já adquire Empresa → Colaborador, relê empresa e consulta veto humano. `app/ponto/services/veredito_celula.py:514-538`.
- Autoridade atual de jurisdição do ato humano é `motivo_que_barra_ato_humano`, que compõe K9, tranca, guarda e F6. Para competência do fato usa `competencia_do_fato`, que delega ao intervalo. `app/ponto/services/fechamento.py:2004-2011,2037-2104`, `app/ponto/services/dia_pago.py:786-803`. A autoridade planejada `competencia_ja_paga` continua pendente conforme `app/docs/BACKLOG.md:2567`.

**Corte decisivo:** a marca paga fora protege a célula, e fechamento continua guardado pela exportação. `app/docs/RELATO.md:3109`. A 10 recalcula e diferença vai à lista do DP; não há fonte registrada do valor pago manualmente. Sombra empresas 2/3 registrou 96 divergências entre 597 gravados e 58 sem mensal. A sonda de 25/11 registrou zero TXT para a 10. `app/docs/RELATO.md:15998,16011`.

**Contrato mínimo:** serializar os atos de aprovação/tranca/reabertura, reler crivo e universo sob as travas, preservar aprovação parcial e carimbos. Tranca com gancho best-effort exige atenção ao subprocesso disparado antes do commit. `app/chamados/services/competencia_trancada.py:188-238,264-332`.

Controles existentes incluem idempotência da porta de fechamento, recálculo da 10, trilha L-113 e veto de holerite/tranca. `app/folha/tests/test_porta_folha.py:33-91`, `app/ponto/tests/test_guarda_10_b.py:152-163`, `app/ponto/tests/test_o80_selo_l092.py:98-202`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:561-583,733,1235-1245`.

Cruzes indispensáveis incluem F1, que já veta exportada ou paga, mas admite publicação concorrente (`app/ponto/management/commands/materializar_turnos.py:3-5,22-48`), retrato de `DiaPago` e exceção expressa de backfill da 09 (`app/ponto/services/dia_pago.py:519-531,669-761`), testemunhas do espelho e campos medidos pela porta da exportação (`app/ponto/services/espelho.py:122-136,800-854,1031-1082`, `app/folha/porta_export.py:378-419`).

As demais conclusões e REDs foram enviados à consolidação. Testes e dados atuais de produção [nao verificado]. [nao verificado]

## 23/12 05:17 · sessao 1bb7065f4764 · - · - · origem=Ronald (tmux)

**Publicador B3 — achado estrutural.** O job protege o estado do lote na entrada, o motor grava os holerites em uma transação própria e o job carimba a publicação em outra transação. K9 depende desse último carimbo. Existe uma janela entre os commits em que os recibos existem e a proteção K9 continua aberta. `app/holerite/management/commands/processar_lote_holerite.py:53-94,124-147`, `app/holerite/motor.py:337-350,394-411`, `app/folha/export.py:711-742`.

O recorte mínimo de eventual cura abrange:

- `motor.py:312-411` e `processar_lote_holerite.py:85-147`. Parse e progresso fora da transação de publicação. Adquirir o universo das Empresas por PK, seguido dos Colaboradores por PK. Reler titularidade e recibos existentes. Gravar recibos e carimbo definitivo até o mesmo commit. `app/folha/export.py:601-620`, `app/chamados/models.py:3274-3306`.
- Reusar a resposta de erro do lote diante de titularidade divergente ou universo alterado. A verificação atual de CNPJ acontece somente na prévia. `app/holerite/management/commands/processar_lote_holerite.py:95-122`.
- Provar integração com transferência, preservando o encerramento da fatia 2. A transferência utiliza a trava do Colaborador, suficiente para coordenar a releitura do titular durante a publicação. `app/colaboradores/views.py:1539-1578`, `app/colaboradores/services/colaborador.py:72-91,152-161`.

**RED e mutantes propostos**

| Caso | Resposta exigida | Mutante |
|---|---|---|
| Transferência entre primeiro match e publicação | Releitura sob trava recusa associação obsoleta ou reinicia com universo completo | Reusar match provisório, adquirir Empresa tardiamente |
| Resolver concorrente com publicação | Ambos se ordenam, K9 protege quando a publicação vence | Soltar Empresa antes do carimbo definitivo |
| Exceção ao carimbar publicação | Nenhum recibo novo persiste, retry completo | Carimbo em atomic separado |
| Dois lotes concorrentes | Republicação incremental, sem duplicação nem perda de ciência | Consultar `_ja` antes da serialização |

Fundamento dos casos: `app/holerite/motor.py:337-350,397-411,439-448`, `app/folha/export.py:711-742`, `app/docs/RELATO.md:196`.

Controles existentes: prévia sem recibos, idempotência, rollback integral das linhas e recusa de CNPJ divergente. `app/holerite/tests/test_selo_job_lote.py:100-140`, `app/holerite/tests/test_selo_c3_lote_atomico.py:67-116`, `app/holerite/tests/test_selo_modo_quadrinho.py:165-194`.

**Medida:** o RELATO registra B3 sem regressão nem alteração monetária e encaminha a questão à fatia 2/3. Ocorrência efetiva de corrida, colaboradores atingidos e minutos exportados incorretamente [nao verificado]. `app/docs/RELATO.md:1619,1623`. Recomendo medir a exposição pelo K9 real e manter a eventual construção restrita à coordenação exigida pela FOLGA. `CLAUDE.md:250-283`.

A porta avulsa merece constar do censo, pois elimina recibos anteriores sem ciência e grava o substituto sem lote, podendo retirar a proteção K9 herdada do anterior. `app/holerite/views.py:1173-1205`, `app/folha/export.py:734-739`, `app/docs/RELATO.md:10020`. Impacto em produção [nao verificado].

Nenhum arquivo criado ou alterado. Execução dos REDs e mutantes [nao verificado].

## 23/12 05:16 · sessao 7c1be2c69bef · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: encerrar volta, conferir o ciclo entre Resolver e aceite inline, colher inteira e DIFF [nao verificado] | onde: app/chamados/views_cobrar.py:218

## Achados

**BLOQUEIA 1 — Novo ciclo entre duas portas de produção.**

1. `validar_inline` adquire o Colaborador na transação externa e chama a validação. `app/chamados/views_cobrar.py:211-226`.
2. A validação interna dispensa a Empresa porque `get_autocommit()` é falso. `app/chamados/services/validacao.py:763-771`.
3. O aceite escreve a folga e pode alcançar a regeneração com cobrança viva, que pede a Empresa enquanto ainda segura o Colaborador. `app/ponto/services/declarar_dia.py:208-223`, `app/escala/folgas.py:533-539,481-486`, `app/ponto/portas/celula.py:285-297`.
4. O Resolver de falta agora pode segurar essa Empresa e esperar o mesmo Colaborador. `app/ponto/views.py:3634-3636`, `app/ponto/services/veredito_celula.py:514-526`.

A inversão do aceite é herdada. O ciclo específico com o Resolver ordinário nasce nesta volta, pois anteriormente ele adquiria primeiro o Colaborador. O fio também possui a entrada externa que trava C antes da validação. `app/chamados/services/fio.py:969-981`, anexo x_1, diff de `veredito_celula.py`.

Produtores reais são o POST do Resolver e o botão de validação inline. `app/ponto/urls.py:58`, `app/templates/chamados/partials/_lista_chamados.html:83`. Ocorrência efetiva do deadlock em produção [nao verificado].

**FILA 1 — Cobertura das recusas concorrentes incompleta.** R7 protege somente a edição. A troca, a permuta, o aceite e o Resolver receberam novas conferências de titularidade sem testes equivalentes de mudança concorrente. `app/ponto/tests/test_ordem_cadastro_oc1.py:212-220`, `app/ponto/portas/celula.py:949,1254`, `app/chamados/services/validacao.py:776`, `app/ponto/services/veredito_celula.py:531`.

**FILA 2 — Órfãos candidatos à L-111.** O censo textual encontrou zero chamador externo produtivo de `trocar_plantao` e `permutar_plantoes`. Ambas as portas já existiam na BASE. Chamadas dinâmicas [nao verificado]. `app/ponto/portas/celula.py:870,1173`, `app/docs/LEIS.md:139`.

**FILA 3 — Documentação da ordem incompleta.** A permuta descreve a aquisição começando pelos colaboradores. O PAR ainda descreve o Resolver com Colaborador no topo, e a declaração mantém o comentário de ordem global antiga. `app/ponto/portas/celula.py:1180-1182`, `app/ponto/services/par_relampago_na_lista.py:179`, `app/ponto/services/declarar_dia.py:213`.

## 1. Regra primeiro, teste depois [nao verificado]

L-001 exige a cura na origem, L-007 preserva o escritor canônico e a trilha, e L-111 exige remover autoridades órfãs. `app/docs/LEIS.md:59,65,139`. A ordem contratada está em `app/docs/BACKLOG.md:2231` e no anexo x_3.

| Caso | Resposta exigida pela regra | Comparação com o teste | [nao verificado]
|---|---|---|
| R1 | TXT vence; edição recusada, sem escrita ou efeito posterior. | Confere `barrada`, motivo, fotografia, trilha e rabo. `app/ponto/tests/test_ordem_cadastro_oc1.py:150-157`. |
| R2 | E antes de C, edição permitida. | Confere as duas primeiras aquisições e `editada`. `app/ponto/tests/test_ordem_cadastro_oc1.py:159-164`. |
| R3 | E1, E2, C1, C2; troca integral. | Confere ordenação, `trocada` e ausência de aquisições adicionais de E. `app/ponto/tests/test_ordem_cadastro_oc1.py:166-173`. |
| R4 | Mesma ordem, seguida de recusa por CNPJ. | Confere ordem, recusa, frase e fotografia. `app/ponto/tests/test_ordem_cadastro_oc1.py:175-187`. |
| R5 | E antes do fio; aceite produz a folga. | Confere ordem, `ok` e existência de FolgaDia. `app/ponto/tests/test_ordem_cadastro_oc1.py:189-199`. |
| R6 | E antes de C; Resolver produz a falta aprovada. | Confere ordem, `ok` e ausência aprovada. `app/ponto/tests/test_ordem_cadastro_oc1.py:201-210`. |
| R7 | Empresa mudou; recusa explícita, nenhuma edição. | Confere `mudou`, frase integral, fotografia, trilha e rabo. `app/ponto/tests/test_ordem_cadastro_oc1.py:212-220`. |
| K1 | Plano já protege a edição interna; nenhuma aquisição adicional de E. | Confere sucesso, célula corrigida e zero chamadas adicionais. `app/ponto/tests/test_ordem_cadastro_oc1.py:257-278`. |
| K3 | Repetição devolve `igual` sem nova escrita ou despacho. | Confere fotografia final, uma trilha e um rabo. Ausência absoluta de SQL de escrita [nao verificado]. `app/ponto/tests/test_ordem_cadastro_oc1.py:222-229`. |
| K4 | Recusa do segundo lado desfaz o primeiro integralmente. | Confere tentativa de UPDATE, recusa, fotografia, ausência de trilha e rabo. `app/ponto/tests/test_ordem_cadastro_oc1.py:231-242`. |

K2 conserva as asserções de ausência de despacho e trava na regeneração sem cobrança viva. `app/ponto/tests/test_e4b_c5_sem_banco.py:1497-1507`.

## 2. O teste prova a corrida? [nao verificado]

**R1 e R7 exercitam duas conexões e transações sobrepostas.** Usam `TransactionTestCase`, executor em outra thread, eventos de sincronização e limite de 15 segundos. A conexão principal segura E enquanto a edição chega à aquisição. `app/ponto/tests/test_ordem_cadastro_oc1.py:27,39,110-145`.

O evento é sinalizado antes de executar o SQL. A espera efetiva dentro do PostgreSQL em cada execução está [nao verificado]. O intercalamento da leitura anterior com a alteração concorrente está representado no teste. [nao verificado]

R1 utiliza `ExportacaoDominio.registrar`, a autoridade de gravação, diretamente. A execução concorrente do POST completo de exportação está [nao verificado]. `app/ponto/tests/test_ordem_cadastro_oc1.py:83-84,150-157`.

R2–R6 observam a sequência de SQL numa conexão. A concorrência dessas quatro portas com as demais origens de escrita e a ausência universal de ciclos estão [nao verificado]. `app/ponto/tests/test_ordem_cadastro_oc1.py:95-108,159-210`.

## 3. RED e mutantes

O anexo x_4 registra controle de 408 testes verdes, RED com sete falhas e cinco mutantes mortos. Os nomes das falhas correspondem aos casos exigidos. A asserção exata de cada traceback está [nao verificado]. [nao verificado]

| Mutante | Falhas registradas | Asserção esperada |
|---|---|---|
| M1 | R1 | `estado == 'barrada'`. `app/ponto/tests/test_ordem_cadastro_oc1.py:153`. |
| M2 | R2, R5, R6 | Ordem E → C. `app/ponto/tests/test_ordem_cadastro_oc1.py:163,197,208`. |
| M3 | R3, R4 | Empresas crescentes antes dos colaboradores. `app/ponto/tests/test_ordem_cadastro_oc1.py:171,183`. |
| M4 | R7 | `estado == 'mudou'` e recusa declarada. `app/ponto/tests/test_ordem_cadastro_oc1.py:216-217`. |
| M5 | K1 e R3 | Zero aquisição adicional no Plano e exatamente duas Empresas na troca. `app/ponto/tests/test_ordem_cadastro_oc1.py:278,173`. |

Resultado compatível com os cinco defeitos injetados, conforme `x_4_provas.txt:4-9`.

Ficam sem mutante específico a releitura do vínculo, a mudança de Empresa nas demais portas, a resposta que vira aceite de folga durante a espera e o ciclo encontrado nas transações externas. `app/ponto/portas/celula.py:779,949,1254`, `app/chamados/services/validacao.py:826-829`, `app/ponto/services/veredito_celula.py:531`.

## 4. Dublês sem banco

Pelo diff fornecido, as asserções anteriores foram preservadas.

- Cadastro futuro ganhou a conferência E → C nas duas edições. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:483-490`.
- Escala representa a transação externa e acrescentou `travar_entrega.assert_not_called()`. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:24,189-195`.
- Resolver acrescentou a ordem às verificações anteriores de ausência, pergunta, decisão e trilha. `app/ponto/tests/test_resolver_passa_na_frente.py:325-342`.
- C29/C30 conservam as asserções originais. `app/ponto/tests/test_e4b_c5_sem_banco.py:1497-1507`.

O `setdefault` preserva autoridades explicitamente fornecidas pelos testes. Contudo, `frozenset` sempre vazio deixa sem representação a evolução dos registros durante a transação. Essa limitação pode ocultar comportamento de reentrada. A ordem avulsa continua tendo asserção própria. `app/ponto/tests/test_resolver_passa_na_frente.py:108-114,328`, `app/folha/export.py:619-630`, `app/chamados/services/trava_do_colaborador.py:55-61,72-82`.

## 5. Censo dos chamadores e respostas

| Chamador produtivo | Fronteira e resposta |
|---|---|
| Feriado vira trabalho | Avulsa, `ato_humano=True`. Recusa conserva o envelope de erro e transmite `barrados`. A nova frase de Empresa mudada chega à tela. `app/ponto/views.py:3737-3749`. |
| Plano individual e lote | Transação externa, E e C previamente adquiridos. A edição recusada continua levantando `ValueError` com o resultado da porta. `app/escala/views_plano_folgas.py:115-124,154,214`, `app/escala/folgas.py:578-584`. |
| Troca e permuta | Edições internas. A recusa continua sendo `'recusada'`, com motivo em `barrados` e rollback. `app/ponto/portas/celula.py:972-974,1003,1310,1330-1334`. |
| Detalhe do chamado | Validação avulsa. `folga_recusada` e `resposta_mudou` chegam como `aviso` com a mensagem da autoridade. `app/chamados/views.py:534`, `app/chamados/services/acoes_disputa.py:68-69`. |
| Inline | Transação externa C primeiro. Avisos continuam no JSON `avisos`, com contagem de pendências. Há o ciclo descrito em BLOQUEIA 1. `app/chamados/views_cobrar.py:211-234`. |
| Fio | Transação externa C primeiro. Conserva a resposta renderizada com tipo e mensagem; também alcança BLOQUEIA 1. `app/chamados/services/fio.py:850-854,969-981`. |
| Lote classe A | Transação externa por item. Aceite de folga é excluído como escape. Recusas conservam os motivos do resultado. `app/chamados/services/validacao.py:1260-1292,1375-1385`. |
| CLI classe A | Transação externa por item. Conserva contagem pelo `estado` retornado. `app/chamados/management/commands/validar_classe_a.py:119-135`. |
| Correção de resposta e declaração textual | Conservam recusa explícita e mensagem da validação. `app/chamados/services/acoes_disputa.py:465-477`, `app/chamados/services/declaracao_texto.py:747-749`. |
| Processamento de foto | Transação externa com C previamente travado. Continua contabilizando somente `ok`. `app/api/foto_recebida.py:92-99`. |
| Resolver na tela | Avulsa por dia. Recusas seguem `erro` no dia individual e `aviso` no lote parcial, conservando o texto da porta. `app/ponto/views.py:3634-3642,3664-3684`. |
| Resolver de horário | Validação com `somente_pergunta=True`, fora do novo ramo de aceite. Conserva `ok` e mensagem. `app/ponto/services/veredito_celula.py:343-350`. |
| Declaração de falta pelo chat | Chamada dinâmica pelo registro de intenções. A recusa do Resolver é convertida em `ValueError`, depois em motivo declarado no lote JSON. `app/core/intake.py:90-93,481-487`, `app/ponto/services/declarar_dia.py:244-249,265-279`, `app/core/views_ia.py:791-803`. |

Os envelopes convencionais do ponto conservam HTTP 204 em HTMX e redirect fora dele. O inline mantém `JsonResponse`. Certificação efetiva dos códigos HTTP após a mudança [nao verificado]. `app/core/respostas.py:176-192`, `app/chamados/views_cobrar.py:232-233`.

## 6. Custo

Estimativa estática das consultas nas entradas, antes dos efeitos posteriores.

| Ato | Acréscimo |
|---|---:|
| Edição avulsa ordinária | +1 trava E, +1 releitura do colaborador. A recusa previamente barata por entrega passa também pela trava C. `app/ponto/portas/celula.py:738-757`. |
| Edição avulsa humana da tela | 0 consultas adicionais nessas aquisições, já existentes na BASE. `app/ponto/portas/celula.py:741-756`, anexo x_1. |
| Troca e permuta avulsas | +2 leituras de Empresa e +1 ou +2 travas E, conforme empresas distintas. `app/ponto/portas/celula.py:930-934,1226-1230`. |
| Aceite avulso de folga | +1 leitura do colaborador anterior à trava e +1 trava E no caminho comum. `app/chamados/services/validacao.py:763-776`. |
| Resolver ordinário avulso | +1 trava E. `app/ponto/services/veredito_celula.py:514-532`. |
| Edição interna no Plano | 0 aquisições adicionais de E. `app/ponto/tests/test_ordem_cadastro_oc1.py:278`. |

Os registros `entregas_travadas` e `colaboradores_travados` consultam a fila da conexão, sem novo SQL. `app/folha/export.py:623-630`, `app/chamados/services/trava_do_colaborador.py:55-61`.

Nenhum teto foi aumentado no diff fornecido. Totais líquidos medidos por ato e situação dos tetos na inteira [nao verificado].

## 7–8. Órfãos e classes reincidentes

- **Segundo juiz e derivação paralela:** nenhuma nova autoridade de competência ou escritor de trava introduzido. A edição reutiliza a guarda da lavra e a leitura canônica do vínculo. `app/ponto/portas/celula.py:742-781`, `app/escala/alimentacao.py:301-330`.
- **Selo sem mordida:** os cinco mutantes morreram segundo o anexo. Permanecem as lacunas de concorrência e cobertura da FILA 1. `app/ponto/tests/test_ordem_cadastro_oc1.py:159-220`, `x_4_provas.txt:5-9`.
- **Fallback e except que engula:** a exceção larga da identificação textual da lavra foi deslocada com a guarda, preservando a recusa. `app/ponto/portas/celula.py:759-771`, anexo x_1. Nenhum except largo novo no diff.
- **Trava antiga:** persiste a aquisição tardia alcançável pelo aceite interno, fundamento do BLOQUEIA 1. `app/ponto/portas/celula.py:292-297`.
- **Órfãos e prosa:** FILAS 2 e 3. `app/ponto/portas/celula.py:870,1173,1180`, `app/ponto/services/par_relampago_na_lista.py:179`.

**Limite da verificação:** inteira, DIFF, incidência em produção e tracebacks integrais [nao verificado]. Desvio da dieta durante a leitura de `app/chamados/services/trava_do_colaborador.py:1-170`, cuja saída inicial foi limitada a 119 linhas. O parecer foi produzido em modo somente leitura, sem criar o `r.md`.

## 23/12 05:15 · sessao 6e65eb525836 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir B1/B2, certificar concorrencia, concluir inteira e DIFF | onde: app/chamados/services/fio.py:969-981

## 1. Quem abre a transação

| Chamador de produção | Trava na entrada |
|---|---|
| Feriado vira trabalho | A edição abre a transação, com `ato_humano=True`. `app/ponto/views.py:3737-3738` |
| Resolver dia | O serviço abre uma transação por dia. `app/ponto/views.py:3633-3636` |
| Resolver horário | Empresa e Colaborador já travados pelo chamador. `app/ponto/services/veredito_celula.py:273-280,343-348` |
| Declaração pelo chat | O escritor abre a transação por dia. `app/core/views_ia.py:791-793`, `app/ponto/services/declarar_dia.py:179-186,203-213,243-246` |
| Validação pelo detalhe do chamado | A validação abre a transação. `app/chamados/views.py:515-534` |
| Validação pelo fio e inline | **Atomic externo com Colaborador travado, sem Empresa.** `app/chamados/services/fio.py:969-981`, `app/chamados/views_cobrar.py:216-226` |
| Lote classe A, web e comando | Atomic externo com Colaborador travado. A classificação exclui o aceite de folga. `app/chamados/services/validacao.py:1263-1274,1384-1398`, `app/chamados/management/commands/validar_classe_a.py:118-132`, `app/chamados/models.py:4771` |
| Foto recebida | Atomic externo com Colaborador travado. Resposta específica de foto. `app/api/foto_recebida.py:25,38-46,92-96` |
| Plano de Folgas | Atomic externo, Empresas antes dos Colaboradores e vínculos. `app/escala/views_plano_folgas.py:115-124,135-154,182-214` |
| Troca dentro da permuta | Travas adquiridas pela permuta avulsa. `app/ponto/portas/celula.py:1225-1231,1310` |

Cron de geração e signals de vigência/âncora chegam à regeneração, cuja ordem permanece pendente. `app/ponto/management/commands/gerar_celulas.py:320-325,345-352`, `app/escala/signals.py:68-85,120-134`.

Chamador produtivo externo de troca ou permuta avulsa [nao verificado].

## 2. Ato humano com Colaborador já travado

**BASE:** C adquirido pelo chamador → porta pede E → consulta a entrega → escreve → commit. O TXT espera E durante a consulta e a escrita. BASE `app/ponto/portas/celula.py:759-772`, `app/ponto/services/veredito_celula.py:515-525`, conforme `x_1_diff.patch`.

**VOLTA:** C adquirido pelo chamador → porta pula E → consulta a entrega → TXT pode adquirir E e entregar → porta escreve. `app/ponto/portas/celula.py:741-778`, `app/ponto/services/veredito_celula.py:517-538`, `app/folha/views.py:163,260,298-301`.

A janela existe. Chamador produtivo que alcance especificamente essa alteração com `ato_humano=True` e somente C adquirido [nao verificado]. O feriado avulso e o Resolver avulso tomam E nas entradas encontradas. `app/ponto/views.py:3633-3636,3737-3738`.

## 3. Duas empresas

A troca e a permuta avulsas montam o conjunto dos IDs das empresas antes da primeira trava, eliminam duplicatas e ordenam por PK. Depois travam os Colaboradores por PK. `app/ponto/portas/celula.py:928-935,1225-1231`, `app/chamados/models.py:3274-3306`.

A troca reconfere os donos e as empresas das cartas. A permuta relê ambos os Colaboradores. Mudança de empresa causa recusa antes da escrita. `app/ponto/portas/celula.py:940-950,1251-1255`.

## 4. Releitura

- **Edição avulsa:** empresa conferida, competência consultada novamente, vínculo carregado e célula travada antes da alteração. `app/ponto/portas/celula.py:748-788`.
- **Troca e permuta:** os objetos relidos alimentam as edições internas. `app/ponto/portas/celula.py:940-972,1253-1310`.
- **Aceite avulso:** a pergunta é relida, a empresa é conferida e uma resposta que virou aceite durante a aquisição é recusada explicitamente. `app/chamados/services/validacao.py:769-778,825-829`.
- **Resolver:** atualiza Empresa e situação na instância, consulta as guardas e carrega célula e marcos depois da aquisição. `app/chamados/services/trava_do_colaborador.py:146-151`, `app/ponto/services/veredito_celula.py:530-551`.

Há uma ressalva no Plano. O universo das Empresas é obtido antes de C e a função devolve os vínculos sem conferir novamente se os donos permanecem nessas Empresas. Uma transferência concorrente pode invalidar esse universo. `app/escala/views_plano_folgas.py:115-124`, `app/colaboradores/views.py:1563-1566`. Consequência demonstrada em B1.

## 5. Somente pergunta e dry

`somente_pergunta=True` continua dispensando a nova aquisição de Empresa, mas **é uma operação de escrita**. Trava o plantio, carimba a validação e pode materializar a hora. `app/chamados/services/validacao.py:763-775,864-900`.

O dry de declaração consulta as guardas e devolve aceitos e recusados. O dry do comando classe A retorna antes do atomic de aplicação. `app/ponto/services/declarar_dia.py:135-162`, `app/chamados/management/commands/validar_classe_a.py:100-118`.

## 6. Competência exportada

**B2 — BLOQUEIA. A corrida herdada permanece no aceite de folga pelo fio e inline.**

1. O fio trava C e chama a validação, que pula a nova aquisição de E. `app/chamados/services/fio.py:969-981`, `app/chamados/services/validacao.py:763-774`.
2. A declaração verifica K6 e considera o dia aceito. A trava de E também é dispensada dentro da declaração ordinária porque C já está travado. `app/ponto/services/declarar_dia.py:108-119,208-219`.
3. O TXT adquire E, registra a entrega e comita. `app/folha/views.py:126,163,298-301`.
4. A declaração grava `FolgaDia`. Mesmo quando a regeneração encontra a entrega e barra a célula, a declaração contabiliza o dia como feito. `app/escala/folgas.py:526-540`, `app/ponto/services/declarar_dia.py:182-194,220-240`.

Existe ainda a janela em que a regeneração lê `_exp` antes da entrega, espera E por cobrança viva e usa a resposta antiga para reescrever a célula. `app/ponto/portas/celula.py:252-297,349-375`.

O defeito precede a volta, mas satisfaz o critério bloqueante de escrita em competência exportada. Ocorrência efetiva em produção [nao verificado].

## 7. Batida de chão

**F1 — FILA.** A aquisição de E pelo Resolver ordinário amplia a possibilidade de espera inclusive para batidas de outros colaboradores da mesma empresa. `app/ponto/services/veredito_celula.py:514-526`.

O POST web e a API chamam `registrar_batida`, cujo `post_save` aciona o cartório. O cartório e o recálculo por evento disputam E e C. `app/ponto/services/triagem_batida.py:715`, `app/api/views.py:659`, `app/ponto/signals.py:168-172,97-112`, `app/ponto/services/cartorio.py:1063-1099`, `app/ponto/services/fechamento.py:2444-2447`.

Ambas as autoridades utilizam `select_for_update(no_key=True)`. A espera adicional no tempo de resposta é possível. Sua duração e frequência estão [nao verificado]. `app/folha/export.py:613-615`, `app/chamados/models.py:3304`.

## 8. Deadlock novo

**B1 — BLOQUEIA. Aceite avulso contra aceite pelo fio ou inline.**

Considere um colaborador com contestação de folga e outra cobrança viva no intervalo regenerado.

- **BASE:** os dois aceites adquirem C primeiro. Um espera C enquanto o outro consegue prosseguir para E. BASE `app/chamados/services/validacao.py:763-766`, conforme `x_1_diff.patch`.
- **VOLTA:** o detalhe do chamado adquire E e espera C. Simultaneamente, o fio detém C, aceita a folga e alcança a regeneração, que pede E quando encontra a cobrança viva. Forma-se o ciclo **E → C → E**. `app/chamados/services/validacao.py:763-774,598-599`, `app/chamados/services/fio.py:969-981`, `app/escala/folgas.py:477-485,534-540`, `app/ponto/portas/celula.py:286-297`.

O mesmo cruzamento é possível com o Resolver ordinário recém-migrado e o Plano quando uma transferência troca E1 por E2 entre as aquisições de E1 e C. O Plano pode conservar uma confirmação válida porque o DIFF não inclui o ID da Empresa, alcançar a regeneração e pedir E2 depois de C. `app/escala/views_plano_folgas.py:115-124,154-176`, `app/escala/folgas.py:957-976`, `app/ponto/services/veredito_celula.py:514-526`, `app/ponto/portas/celula.py:286-297`.

Ocorrência efetiva do deadlock em produção [nao verificado]. Outros ciclos novos específicos com fechamento ou exportação [nao verificado].

## Certificação

O anexo informa 408 controles verdes, sete RED por falha de asserção e cinco mutantes mortos. `x_4_provas.txt:2-9`. Suite inteira e DIFF [nao verificado]. [nao verificado]

Verificação exclusivamente por leitura. Duas janelas excederam aproximadamente 120 linhas. `app/chamados/management/commands/validar_classe_a.py:1-144`, `app/escala/views_plano_folgas.py:115-244`.

## 23/12 05:14 · sessao 1b2c3938b385 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: encerra | onde: CLAUDE.md:269

**1. DECIDIDO PELA LEI ENTRADA-DE-OBRA — encerrar a fatia 2 | contestável.** Zero ocorrências nos quatro pontos e zero travamentos atribuídos ao cadastro sustentam a saída por aviso. Os 15 colabs/106 dias contrafactuais carecem de atribuição à fatia 2. Comandos manuais fora da casca e impacto financeiro efetivo [nao verificado]. `x_3_ocorrencias.txt:1-7`, `CLAUDE.md:166-184,250-283`.

**2. Zero arquivos na fatia 2.**

- C2 passa ao contrato do P4, com intervenção mínima em `app/chamados/services/acoes_chamado.py:144-157`. A dependência é expressa em `app/docs/RELATO.md:16366`.
- Os quatro `except` implementam deliberadamente continuidade com aviso. Fazer a exceção subir altera a aceitação do cadastro e exige corte específico, diante da ausência de bug ocorrido comprovado. `app/escala/signals.py:52-54,76-78,128-130,199-211`, `app/escala/services/cadastro_tipo.py:315-330`, `CLAUDE.md:194-197`, `app/docs/LEIS.md:110`.

**3. Linha de saldo proposta**

> ORDEM-CADASTRO-CELULA f2 ENCERRADA POR MEDIDA — zero ocorrências observadas de C1–C8. Reabre com ≥10 colaboradores afetados por causa comprovada, dinheiro errado já exportado ou bug comprovado no caminho obrigatório de outra fatia. Code confere pela colheita existente e pelos logs já sondados. `CLAUDE.md:166-174,228-234,250-272`.

Leitor automático dos quatro avisos [nao verificado]. O tripwire existente cobre divergência futura. `app/ponto/management/commands/tripwire_celulas.py:1-8`, `app/config/crons.py:470`.

**4. Dependências**

- **P4-SYNC-FERIADO** espera a cura do C2 no próprio contrato, trava modo N e prova concorrente de integração com os demais escritores pertinentes. `app/docs/BACKLOG.md:2229`, `app/docs/RELATO.md:16366`.
- **FOLGA-TRABALHADA-RESOLVE** espera B1 da fatia 1, DIA e a autoridade de competência transferida à ORDEM. `app/docs/RELATO.md:2725,2871`, `app/docs/BACKLOG.md:12,2231`.

**5. Fatia 3 segue integralmente**, incluindo fechamento, publicador, K1, LU2-06 e conferência concorrente de integração. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:191,2133`.

**6. PERGUNTAS DE LEI — 0.** `CLAUDE.md:198-207,250-283`.

## 23/12 05:08 · sessao a372f150e5f4 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: vermelho | proximo: resolver a dependencia da DIA pela ENTRADA-DE-OBRA (4) | onde: CLAUDE.md:273

## 1. Aval e lei viva — conformes

- **Teto e alvo.** `app/docs/LEIS.md:641` registra literalmente «teto de 2 voltas, so na lavra de HE pendente e na de cadastro x realidade». O brief respeita ambos.
- **Portão da volta 1 cumprido.** O anexo `x_5_tabela_volta1.txt:16-23` registra 232 comparações HE e 224 CXR iguais, com ganho central de 15,4 min/noite. Cabe a segunda volta pelo critério autorizado em `app/docs/LEIS.md:641`.
- **Origem e MENOS-E-MAIS.** O recorte utiliza a autoridade existente. `CLAUDE.md:179-183` proíbe «mecanismo novo no motor, no fechamento ou na fila de pautas». O desenho proposto respeita essa restrição.
- **Moratória.** O corte de outubro manda «cura na origem, nao na agenda» (`app/docs/CORTES.md:615`). O brief segue essa ordem e a moratória de instrumento (`.claude/skills/fila-e-dossie/SKILL.md:29`).
- **Pouso.** A construção é mão única. Continuam obrigatórios suite, mutantes, censo e opus final (`CLAUDE.md:163-178` e `.claude/skills/cura-e-selos/SKILL.md:50-57`). Explicitar esses portões no brief.

## 2. VERMELHO — ENTRADA-DE-OBRA (4)

O trecho decisivo é `CLAUDE.md:273-275`:

> A obra muda ou consome juiz, celula ou entrada de juiz que outra obra viva ainda esta unificando? Se sim, nao abre: vira fatia k/N da dona.

Há dependências funcionais concretas.

| Causa da DIA | Dependência das lavras |
|---|---|
| B | `app/docs/CORTES.md:1217` identifica o mapa interno do motor. HE consome `resultado.dia_da_jornada[id(p)]` em `app/ponto/janela_he.py:216`. CXR consome `_dia_turno_juiz_calc` em `app/ponto/motor_calculo_v2.py:2385`. |
| C | `app/docs/CORTES.md:1218` identifica «credito parcial e dia pago». A revogação HE chama `recalcular_por_evento` com relavra (`app/ponto/portas/he.py:549-550`), alcançando o fechamento em construção. |
| F | `app/docs/CORTES.md:1221` identifica «Destino da sobra na grade». O espelho chama `grade_espelho_janela` (`app/ponto/services/espelho.py:510-513`), cujo builder ainda atribui a sobra pela data civil (`app/escala/utils.py:1994`). |
| H | Dependência direta dos sítios de cobrança descritos em `app/docs/CORTES.md:1222` [nao verificado]. |

A DIA continua viva, com C em construção e B, F e H esperando decisão (`app/docs/BACKLOG.md:1943`).

A ausência de interseção entre arquivos, informada na pergunta, é compatível com essas dependências. O Git da cópia recebida não está disponível para reconferir o diff e o HEAD [nao verificado].

**Conclusão:** pela redação vigente de `CLAUDE.md:273-275`, há impedimento à abertura como obra independente.

## 3. D-1 a D-6 — fila de ajustes do brief

**D-1 — correto.** `app/ponto/services/espelho.py:1305-1307` distingue `ate_ontem(apur_fim, hoje=hoje)` de `min(piso_visual(colaborador, hoje), apur_ini), hoje`. B1 preserva o fim necessário.

**D-2 — censo incompleto.** Acrescentar os chamadores omitidos:

- `app/ponto/management/commands/e6_oraculo.py:182,334`
- `app/ponto/management/commands/e6_piso_autopsia.py:66`
- `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:68`
- `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92`
- `app/relatorios/management/commands/diff_pdf_x_espelho.py:76`

Acrescentar também os leitores de `autoridade_do_periodo`, cuja assinatura será alterada:

- `app/ponto/services/espelho.py:396`
- `app/ponto/services/autorizacao_he_periodo.py:96`
- `app/folha/porta_export.py:77`
- `app/ponto/management/commands/diff_janela_he.py:59`
- `app/ponto/management/commands/aplicar_09_he_intra.py:87`
- `app/ponto/management/commands/diff_calculador.py:150`

HE alcança ainda a ponta pequena por evento, a relavra individual e o selo dos leitores. O próprio código declara «a MESMA conta do retrato» (`app/ponto/services/he_pendente_lavrado.py:90-95,300`; `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:53,61`).

**D-3 — preservar também o universo dos vínculos.**

- Folgas respondem pela referência mais próxima: `base = (abs((data - _ref).days) % 2 == 1)` (`app/escala/models.py:1514`). R2 está fundamentado.
- `_escalas` determina os IDs carregados em `_folgas` (`app/ponto/services/espelho.py:1114-1131`). Encolher a lista pode também trocar o ramo `if _escalas:` pelo cálculo sem vigência (`:1223-1253`). Acrescentar controle de vínculo encerrado antes da competência.
- Células, ausências, feriados e contexto da folga trabalhada entram na alimentação em `app/ponto/services/espelho.py:1081-1131,1192-1219,1236`. A equivalência integral desses insumos após o recorte está [nao verificado].

**D-4 — alcance direto da régua nos campos-alvo não encontrado.** `app/core/regua_cct.py:459-478` injeta os parâmetros convencionais. A pendência integral usa `periodo.minutos_trabalhados` (`app/ponto/motor_calculo_v2.py:1726-1746`). Os minutos trabalhados são calculados antes da conversão noturna (`:3231-3239,3691-3696`). Manter o controle C9 do dossiê. Resultado executado [nao verificado].

**D-5 — perda de item sem dia tem consequência visível.**

| Consumidor | Trecho decisivo |
|---|---|
| Tela e PDF CXR | `x.get('data') or 'sem dia'` — `app/escala/services/cadastro_realidade.py:447-466`. |
| Contador C12 | `_e['ocorrencias'] += 1` — `app/escala/services/cadastro_realidade.py:1219-1224`. |
| Vigia do fio | `elif not ps and no_dia == (False, None) and lista.colab_na_lista(cid)` — `app/chamados/services/vigia_fio.py:686-687`. A retirada da última assinatura da pessoa pode mudar essa classificação. |
| Leitor do dono por dia | `if x.get('data'):` — `app/ponto/services/cxr_na_lista.py:178`. Descarta os itens sem dia. |

O selo existente exige expressamente a publicação do item sem data (`app/ponto/tests/test_cxr_tela_le_o_motor.py:208-218`). Existência de itens históricos desse tipo na frota atual [nao verificado].

Já `fora_da_competencia` conta descartes efetivamente recebidos e aparece na saída do comando (`app/ponto/services/cxr_na_lista.py:95-97,128`; `app/ponto/management/commands/lavrar_cxr_do_motor.py:36`). Leitura direta por tela, selo ou vigia [nao verificado]. A diferença desse contador deve ser declarada na prova, preservando sua semântica.

**D-6 — intenção correta, igualdade pendente de prova.** A entrada modificada alimenta a revisão e a reapuração (`app/ponto/services/he_pendente_lavrado.py:164-183`). Preservar o código dos escritores, por si só, não garante igualdade dos atos.

## 4. Prova combinada

Os dois comandos reais com `--apply` cobrem as portas pertinentes, conforme `app/ponto/management/commands/lavrar_he_pendente.py:25-38` e `app/ponto/management/commands/lavrar_cxr_do_motor.py:23-42`.

A prova do dossiê precisa continuar integralmente no brief:

- Revisão, revogação, reapuração e conferência das vigentes (`app/ponto/services/he_pendente_lavrado.py:195-235`).
- Decisão, trilha, fechamento, DiaPago, relavra individual e snapshots (`app/ponto/portas/he.py:542-550`; `app/ponto/services/fechamento.py:2342-2357`).
- Mesmo banco inicial mascarado, mesma lavra de referência e mesmo relógio em A/A e A/B. A porta `--rodar` importa a lavra de produção a cada chamada (`bin/sombra.sh:622-627`).
- Exercitar os controles C6 e C7 mesmo se a frota daquela noite tiver zero revogações. Há testes existentes de publicação posterior à revogação, rollback e repetição (`app/ponto/tests/test_feriado_um_juiz_porta.py:931-995`) e mudança das vigentes (`app/ponto/tests/test_feriado_l097_c11.py:427`).

A cobertura proposta é adequada se esses atos forem efetivamente exercidos e comparados. Execução, igualdade integral e ganho após preservar os insumos históricos [nao verificado].

**Perguntas de lei: 0.** A decisão de dependência está escrita em `CLAUDE.md:273-275`.

## 23/12 05:08 · sessao c4a3b4661928 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: B | onde: app/escala/signals.py:76

**Decisão — reduzir a fatia 2.** Há caminhos que permitem confirmar cadastro após perder sua regeneração histórica, além de atos interrompidos cuja retomada pode deixar etapas pendentes. Isso justifica conservar um recorte de segurança da obra já aberta. Os 17 deadlocks de produção pertencem a outra família. `app/escala/signals.py:68-83,120-134,205-211`, `app/escala/services/cadastro_tipo.py:309-331`, `app/chamados/services/passivo_validado.py:431-489`, `x_6_vitimas.txt:1-84`.

## 1. O que acontece quando C1 a C8 se fecham?

O deadlock desfaz a unidade transacional vitimada. A questão decisiva é descobrir **qual unidade o escritor considera indivisível e o que acontece depois do rollback**.

| Ciclo e raiz | Resultado, visibilidade e refazimento |
|---|---|
| **C1 — executor de vínculo** | O executor tem atomic externo e regeneração explícita posterior. Se esta falhar, o ato volta inteiro. O erro técnico chega à tela. Novo ato humano pode refazer. `app/colaboradores/services/vinculo.py:198-199,343-367`, `app/colaboradores/views.py:535-542`. |
| **C1 — encerramento de vínculo** | **Pode gravar pela metade.** O signal captura o erro da REGEN histórica, registra warning e continua a futura. O vínculo pode confirmar com células históricas anteriores. A tela pode apresentar sucesso. `app/colaboradores/services/vinculo.py:933-944`, `app/escala/signals.py:68-83`, `app/ponto/portas/celula.py:270-298`. |
| **C1 — fotografia comum e calendário aplicado em lote** | A falha que sobe da fotografia desfaz o atomic da fotografia ou do lote externo. Erro visível ao chamador, reaplicação humana. `app/escala/folgas.py:262-358`, `app/escala/views.py:642-655`. |
| **C1 — marca de feriado** | A unidade por vínculo volta inteira. Na propagação do Posto, a marca e as propagações anteriores podem já estar confirmadas. O operador recebe o erro e pode reaplicar a marca. `app/colaboradores/services/vinculo.py:959-1018`, `app/colaboradores/services/feriado_do_posto.py:325-379`. |
| **C2 — recusa do aceite** | Snapshot e transição do chamado estão no mesmo atomic. Erro chega à tela. Nova tentativa humana. `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`. |
| **C3 — template histórico** | **Pode gravar pela metade.** A regeneração histórica é executada por pessoa. O `except` interrompe esse percurso, registra o erro e permite continuar a regeneração futura. Template e prefixo histórico podem confirmar juntos, deixando o restante desatualizado. O wizard pode mostrar sucesso. `app/escala/services/cadastro_tipo.py:142-143,309-359`, `app/ponto/portas/celula.py:118-135`, `app/escala/views_wizard.py:105-115`. |
| **C3 — gerador de células** | Rollback da rodada inteira da frota. Erro no cron. Próxima rodada às 05:50 do dia seguinte. A regeneração das células existentes estará então olhando outro dia. `app/ponto/management/commands/gerar_celulas.py:303-325,337-353`, `app/config/crons.py:467`. |
| **C3 — município do posto** | Rollback da atualização e de suas regenerações. Erro na tela ou no comando. Nova execução humana. `app/colaboradores/services/estrutura.py:66-107`, `app/colaboradores/views.py:976-979`. |
| **C4 — feriado e template futuro** | Nos formulários atômicos, importação e porta de template, a falha volta a unidade inteira. O operador recebe o erro. Refazimento pela mesma porta. `app/core/views_config.py:40-95,126-181`, `app/escala/services/cadastro_tipo.py:362-384`. |
| **C5 — edição do calendário** | Atomic do calendário e sincronização. Erro na tela. Reaplicação humana. `app/escala/folgas.py:806-899`. |
| **C5 — correção avulsa de vigências** | **Pode ficar incompleta.** O comando reabre, fecha e absorve em etapas separadas. Uma falha após a reabertura pode deixar vigências simultaneamente ativas. O operador vê o erro e pode retomar manualmente. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123`, `app/colaboradores/services/vinculo.py:820-873`. |
| **C6 — ESCALA-AUTO** | Rollback do ajuste ou desfazimento vitimado. Erro no comando. Nova execução humana, sujeita à janela de desfazimento. `app/escala/services/escala_auto_executor.py:101-151`. |
| **C7 — reparentamento** | **Pode gravar pela metade.** A migração individual da folga volta inteira, mas o signal de vínculo captura a exceção. O vínculo pode confirmar deixando folgas sem migrar. Erro no log. Comando avulso permite reparentar novamente. `app/escala/folgas.py:741-771`, `app/escala/signals.py:205-211`, `app/escala/management/commands/reparentar_folgas.py:22-34`. |
| **C8 — passivo validado** | O par pessoa/competência vitimado volta inteiro. O comando interrompe o lote. Pares anteriores podem estar confirmados sem executar a cauda de fechamento das disputas. `app/chamados/services/passivo_validado.py:431-489`. |

O **C8 tem uma particularidade importante de retomada**. A nova execução pula perguntas classificadas como `com_registro`, enquanto a cauda trabalha com as disputas dos plantios daquela execução. Assim, repetir o comando pode deixar de alcançar uma disputa quitada na rodada interrompida. `app/chamados/services/passivo_validado.py:359-363,482-489,671-673`, `app/chamados/services/vigia_carimbo.py:65-80`.

O cron de células regenera as existentes de hoje. O tripwire mede divergências futuras. Nenhum deles garante a recomposição da história perdida pelos `except` de C1, C3 e C7. `app/ponto/management/commands/gerar_celulas.py:303-325`, `app/ponto/portas/celula.py:1519-1540`, `app/ponto/management/commands/tripwire_celulas.py:1-8`.

Ocorrência efetiva desses estados parciais em produção **[nao verificado]**.

## 2. QUANTO AFETA?

| Medida | Resultado |
|---|---:|
| DNA comparável, segundo x_3 | 693 colabs, 50.623 dias |
| DNA divergente até hoje | 17 colabs, 186 dias |
| DNA divergente futuro | 2 colabs, 22 dias |
| A2 mudaria contrafactualmente | **15 colabs, 106 dias** |
| Dessas divergências em competência entregue | 0 |
| Deadlocks registrados na sonda | **17** |

Fontes `x_3_entrada_da_obra.md`, referências da sonda `mede.py:220-248,260-318`, `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:939`, `x_4_logs.txt:1-9`. Recontagem independente de x_3 [nao verificado].

Os **15/106 medem alteração contrafactual do A2** diante da divergência de DNA. A regeneração compara cadastro, cobertura e DNA produzido. A medida inclui possíveis diferenças históricas legitimamente preservadas. `app/ponto/portas/celula.py:303-391`, `app/ponto/management/commands/tripwire_celulas.py:1-8`, x_3, `mede.py:208-248`.

A repartição solicitada é esta:

| Atribuição | Resultado comprovável |
|---|---|
| Dos 15/106, quantos foram causados pela fatia 1 | [nao verificado] |
| Dos 15/106, quantos foram causados pela fatia 2 | [nao verificado] |
| Dos 17 deadlocks, quantos identificados como C1–C8 | **0 identificados** |
| Dinheiro efetivamente errado por C1–C8 | [nao verificado] |

A sonda anexada não cruza a divergência de A2 com a raiz transacional causadora. Os deadlocks apresentam a assinatura descrita na seção 7. `app/docs/RELATO.md:939`, x_3, `mede.py:220-248,260-399`, `x_5_deadlocks.txt:2-103`, `x_6_vitimas.txt:1-84`.

Portanto, transportar os 15/106 integralmente para justificar a fatia 2 contrariaria a estratificação por causa exigida na ENTRADA-DE-OBRA. `CLAUDE.md:263-269`.

## 3. JÁ FAZ? Fatia 1 e obras dependentes

**Nenhum dos oito ciclos desaparece integralmente com o escopo informado da fatia 1.**

- C1, C2, C3, C4, C7 e C8 conservam a contraparte do Plano de Folgas, que já adquire suas travas na ordem. `app/escala/views_plano_folgas.py:115-124,214-252`.
- C5 e C6 conservam os pares entre edição de calendário, correção de vigências e ESCALA-AUTO. `app/escala/folgas.py:828-851`, `app/colaboradores/services/vinculo.py:731-756,820-844,1231-1238`.

### FOLGA-TRABALHADA-RESOLVE

O impedimento registrado era B1, entre Resolver E→C e declaração pela pergunta C→E. É precisamente o alcance informado da fatia 1. `app/docs/RELATO.md:2725`, `app/ponto/services/veredito_celula.py:514-528`, `app/chamados/services/validacao.py:591-599`, `app/ponto/services/declarar_dia.py:203-223`.

Dependência específica de C1–C8 para liberar essa obra [nao verificado]. O contrato registrado também depende da DIA e das autoridades de competência. `app/docs/BACKLOG.md:1165`, `app/docs/RELATO.md:2730,2871`.

### P4-SYNC-FERIADO

Tem duas necessidades concretas.

- **C2.** A recusa de aceite adquire V antes de C, enquanto o P4 pretende adquirir C antes de V. Esse foi o impedimento expressamente identificado, inclusive com trava em modo N. `app/docs/RELATO.md:16366`, `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`.
- **C1.** O executor de vínculo com aceite pode pedir C depois de gravar V. A marca de feriado também grava V antes da regeneração que pode adquirir E/C. `app/colaboradores/services/vinculo.py:313-329,411-425,959-1015`, `app/ponto/portas/celula.py:286-298`.

O RED de integração do P4 deve ainda conferir C5 e C8, porque o sync alcança células futuras e passará a compartilhar a ordem E→C. `app/ponto/services/cadastro_futuro.py:52-67`, `app/escala/folgas.py:828-851`, `app/chamados/services/passivo_validado.py:431-449`.

## 4. CABE MENOR?

Sim. Há quatro capturas de exceção que merecem tratamento antes de qualquer expansão da ordenação global.

| Arquivo | Sítio |
|---|---|
| `app/escala/signals.py` | 76–78, 128–130 e 209–211 |
| `app/escala/services/cadastro_tipo.py` | 327–328 |

**Dois arquivos, quatro pontos.** Fazer a falha transacional obrigatória propagar protege os atomics externos existentes contra o sucesso parcial. A cura da inversão exige antecipar as travas na origem. `app/ponto/portas/celula.py:270-298`, `app/colaboradores/services/vinculo.py:198,933`, `app/escala/services/cadastro_tipo.py:142-143`.

### Custo por ciclo e recorte

Os números abaixo são arquivos e sítios existentes de intervenção. Quantidade líquida de linhas alteradas [nao verificado].

| Ciclo | Arquivos e linhas de intervenção | Destino |
|---|---|---|
| **C1** | 5 arquivos. `app/colaboradores/services/vinculo.py:198,933,959`, `app/escala/folgas.py:262`, `app/escala/views.py:642`, `app/colaboradores/services/feriado_do_posto.py:365`, `app/escala/signals.py:76,128` | Construção. Ordem nas origens e propagação da falha histórica. |
| **C2** | 1 arquivo. `app/chamados/services/acoes_chamado.py:144-157` | Construção, pela dependência concreta do P4. |
| **C3** | 3 arquivos no recorte. `app/escala/services/cadastro_tipo.py:309-384`, `app/ponto/management/commands/gerar_celulas.py:345-353`, `app/escala/views.py:642-655` | Construção no template, cron e lote de calendário. Município fica como saldo. `app/colaboradores/services/estrutura.py:66-107`. |
| **C4** | 2 arquivos no contrato integral. `app/core/views_config.py:40-95,126-201`, `app/escala/services/cadastro_tipo.py:362-384` | Saldo da propagação de feriado. O template compartilha a proteção de C3. |
| **C5** | 1 arquivo no recorte. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123` | Tornar indivisível a correção da linha do tempo da pessoa. O restante do ciclo calendário/vigências fica como saldo. |
| **C6** | 2 arquivos no contrato integral. `app/escala/folgas.py:828-851`, `app/escala/services/escala_auto_executor.py:144-151` | Saldo. A unidade de desfazimento já é atômica. |
| **C7** | 2 arquivos. `app/escala/folgas.py:741-771`, `app/escala/signals.py:205-211` | Construção. Proteger a migração e impedir sucesso parcial pelo signal. |
| **C8** | 1 arquivo. `app/chamados/services/passivo_validado.py:431-449,482-489` | Construção. E antes do plantio e RED da retomada da cauda das disputas. |

A correção avulsa retroativa conserva sua dívida de atomicidade registrada em x_1. Retenção simultânea das travas necessária para atribuí-la a C1–C8 [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-245`.

Nos lotes incluídos, utilizar o universo integral de Empresas e Colaboradores antes da primeira escrita, com releitura. A infraestrutura existe. `app/folha/export.py:601-667`, `app/chamados/models.py:3277-3306`.

## 5. DECISÃO — B, fatia 2 reduzida

**Ciclos incluídos: C1, C2, C3, C5, C7 e C8**, com os recortes da tabela anterior. C3 e C5 entram pelas raízes explicitamente selecionadas.

Lista exata de arquivos de produção propostos, descontando as interseções:

1. `app/colaboradores/services/vinculo.py:198,933,959`
2. `app/escala/folgas.py:262,741`
3. `app/escala/views.py:642`
4. `app/colaboradores/services/feriado_do_posto.py:365`
5. `app/escala/signals.py:76,128,209`
6. `app/chamados/services/acoes_chamado.py:144`
7. `app/escala/services/cadastro_tipo.py:309-384`
8. `app/ponto/management/commands/gerar_celulas.py:345`
9. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123`
10. `app/chamados/services/passivo_validado.py:431-489`

**Teto proposto:** uma construção e uma volta de verificador, com RED concorrente pelas portas reais antes da cura. `CLAUDE.md:169-178,277-281`, `app/escala/tests/test_atomicidade_plano_folgas.py:12-45`.

A decisão resulta da leitura conjunta de:

- **PRINCIPIO, EMENDA-V3-1212-2015:** protege contra mistura de dado em silêncio e atos sem volta, exigindo prova pela porta real ou dado real. `CLAUDE.md:162-174`.
- **ENTRADA-DE-OBRA, itens 2 e 3:** exige alcance estratificado e privilegia a saída existente. `CLAUDE.md:263-272`.
- **MENOS-E-MAIS:** exige verificar a cura na origem e evitar mecanismo novo. `CLAUDE.md:179-184`.
- **L-001 e L-007:** origem e escritor canônico. `app/docs/LEIS.md:59,65`.

Os REDs dos estados parciais ainda estão [nao verificado]. São o portão para justificar cada intervenção do recorte, sem atribuir os 15/106 a ela.

**O que as outras decisões perdem**

- **A, inteira.** Consome construção em C4, C6 e nas demais raízes de C3/C5 sem dano atribuído medido. Perde a proporcionalidade da ENTRADA-DE-OBRA. `CLAUDE.md:263-281`.
- **C, encerrar.** Deixa sem tratamento os caminhos de sucesso parcial, a cauda interrompida de C8 e o impedimento concreto de C2 para o P4. `app/escala/signals.py:76,128,209`, `app/escala/services/cadastro_tipo.py:327`, `app/chamados/services/passivo_validado.py:482-489`, `app/docs/RELATO.md:16366`.

O restante fica como **saldo registrado**, com aviso sobre as raízes e suas possibilidades de reaplicação. Reabre mediante medida por causa de pelo menos dez colaboradores afetados ou dinheiro errado já exportado. Também deve ser reconsiderado caso uma nova porta introduza regressão concorrente comprovada no seu caminho obrigatório. `CLAUDE.md:166-174,263-272`.

## 6. A fatia 3 muda?

**Mantém seu contrato e ganha uma obrigação de conferência de integração.**

O fechamento já possui aquisição ordenada, releitura e recusa por ordem incorreta. O publicador grava `publicado_em` em atomic que altera a autoridade do K9. `app/ponto/services/fechamento.py:779-797,1118-1152,2433-2453`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/folha/export.py:711-742`.

Existe precedente documentado de ciclo novo entre calendário segurando E2 e pedindo E3 e publicador segurando E3 e pedindo E2 após releitura de titularidade. Logo, ampliar a proteção do publicador exige conferir C3 na integração. `app/docs/RELATO.md:191-192`.

K1 continua sendo a entrega transferida à obra pelo COMPETENCIA-REDUZ-V2-2112-0055, incluindo tela, trilha, desfazimento e portão LU2-06. A m11 foi encerrada sem pouso. `app/docs/BACKLOG.md:2231`, `app/docs/CORTES.md:702`, `app/docs/RELATO.md:2133`.

A certificação da base guardada `799a61f00` [nao verificado].

## 7. Os 17 travamentos reais

### O que os anexos efetivamente demonstram

| Assinatura | Quantidade |
|---|---:|
| COMMIT × DELETE de `ponto_turnomaterializado` | 17 | [nao verificado]
| Vítima executando COMMIT, esperando FK de Batida | 14 | [nao verificado]
| Vítima executando COMMIT, esperando FK de Colaborador | 2 | [nao verificado]
| Vítima executando DELETE | 1 |

Fonte `x_6_vitimas.txt:1-84`.

A reconstituição do outro lado precisa considerar que **o COMMIT pode ser do próprio recompute**. A porta apaga o recorte, insere novamente os turnos e confirma referências a Batida e Colaborador. `app/ponto/nucleo.py:40-86`, `app/ponto/models.py:1244-1259`.

A assinatura observada é distinta dos pares C1–C8. Pode haver escritores de cadastro entre os processos envolvidos, pois existe recompute disparado também pela escala. A identidade desses processos [nao verificado]. `app/ponto/signals.py:65-81`.

### Quem pode ser o outro lado?

Há um candidato concreto demonstrável pelo código.

1. Uma execução de `recompute_turnos` apaga os turnos e os reinsere com suas FKs. `app/ponto/nucleo.py:61-86`.
2. Outra execução de `anotar` adquire `FOR UPDATE` sobre Batida e salva a marca. `app/ponto/registro_batida.py:353-387`.
3. O `post_save` chama outro recompute, que tenta apagar o recorte ocupado pela primeira conexão. `app/ponto/signals.py:19-48`.

A primeira conexão pode aguardar `KEY SHARE` sobre Batida no COMMIT, enquanto a segunda aguarda o DELETE. É precisamente a forma dos 14 eventos com FK sobre Batida. `x_6_vitimas.txt:1-84`. [nao verificado]

Anexar selfie, retratar ou inverter tipo de batida são entradas concretas do escritor. `app/ponto/registro_batida.py:399-407,460-475`, `app/ponto/services/flip_batida.py:79-97,115`, `app/api/views_core.py:751-757,807-819`.

Qual dessas entradas ocorreu em cada deadlock [nao verificado].

Nos dois eventos sobre Colaborador, falta identificar quem reteve a trava incompatível com a FK. A porta central da cópia utiliza `no_key=True`, compatível com essa referência. `app/chamados/models.py:3301-3306`. Escritor e versão responsáveis pelos dois eventos [nao verificado].

### Quem perdeu e quem refaz?

O recompute contém DELETE, novas linhas e eventos de fechamento do turno no mesmo atomic. Se falhar, a fotografia anterior permanece e os novos eventos daquele recompute são desfeitos. `app/ponto/nucleo.py:61-72`.

| Entrada | Perda e refazimento |
|---|---|
| `processar_alertas_turno` | Captura a falha e continua. Pode consultar a fotografia anterior naquela rodada. Próximo tick previsto em **5 minutos**, condicionado à elegibilidade do colaborador. `app/ponto/management/commands/processar_alertas_turno.py:54-81`, `app/config/crons.py:397`. |
| `processar_alertas_avancados` | A falha interrompe o comando antes dos alertas daquela pessoa e das seguintes. Atos anteriores podem permanecer. Próxima execução prevista em **30 minutos**, enquanto ainda estiver no universo de ontem. `app/ponto/management/commands/processar_alertas_avancados.py:28-100,119-205`, `app/config/crons.py:398`. |
| Core por signal | O signal captura a exceção do recompute e registra o erro. Próximo save ou cron elegível pode refazer. Tempo efetivo de recuperação [nao verificado]. `app/ponto/signals.py:19-48`, `app/config/crons.py:397-398`. |

Há uma limitação relevante no cruzamento dos anexos. X_7 contém 13 ocorrências de alertas de turno, duas linhas de exceção dos avançados e uma ocorrência do core. São 16 registros, e as duas linhas dos avançados podem pertencer a uma única exceção encadeada. A correspondência individual com as 17 vítimas SQL [nao verificado]. `x_7_quem_perdeu.txt:1-51`, `x_6_vitimas.txt:1-84`.

### A batida do core foi perdida?

**Pelo caminho normal da batida de chão, a marca está preservada.**

A porta grava Batida antes do `post_save`. O signal captura a falha do atomic interno de recompute. As configurações examinadas não declaram `ATOMIC_REQUESTS`. `app/ponto/registro_batida.py:228-237`, `app/ponto/signals.py:19-48`, `app/config/settings/prod.py:9-18`, `app/config/settings/saas.py:83-92`.

A ocorrência core de 07/12 às 08:00:18 é compatível com a única vítima DELETE às 11:00:18 UTC, caso o primeiro registro esteja em hora local. `x_7_quem_perdeu.txt:48-51`, `x_6_vitimas.txt:6-9`.

O ID da batida, o tipo de ato, o ato

[truncado em 20000 de 21585 caracteres]

## 23/12 05:06 · sessao dae4ad704d8f · - · - · origem=Ronald (tmux)

**Q7 — saldo registrado.** Os 17 deadlocks dos anexos x5/x6 possuem assinatura `COMMIT × DELETE ponto_turnomaterializado`, ausente dos ciclos C1–C8 descritos em x1. São 16 vítimas no COMMIT, sendo 14 esperando FK de Batida e duas de Colaborador, e uma no DELETE. A atribuição individual das vítimas a raiz de cadastro permanece [nao verificado]. [nao verificado]

Um par estrutural demonstrável é `recompute_turnos`, que apaga e reinsere turnos com referências FK a Batida e Colaborador, concorrendo com `anotar`, que trava Batida antes de salvar e acionar o signal do próprio recompute. A selfie é uma entrada possível dessa escrita. `app/ponto/nucleo.py:40-86`, `app/ponto/models.py:1244-1259`, `app/ponto/registro_batida.py:353-387,460-475`, `app/ponto/signals.py:19-48`, `app/api/views_core.py:751-757,807-819`. Identidade efetiva [nao verificado].

- **Alertas de turno:** desfaz o recompute e o evento correspondente, avisa no stdout e segue consumindo os turnos remanescentes. Próximo tick previsto em cinco minutos, condicionado à elegibilidade do colaborador. `app/ponto/nucleo.py:61-72`, `app/ponto/management/commands/processar_alertas_turno.py:54-81`, `app/config/crons.py:397`.
- **Avançados:** falha interrompe o comando antes do N3/N5 daquela pessoa e das seguintes. Atos anteriores podem estar gravados. Próxima execução prevista em 30 minutos, enquanto elegível para o dia de ontem. `app/ponto/management/commands/processar_alertas_avancados.py:28-100,119-205`, `app/config/crons.py:398`.
- **Core:** o signal captura a falha do atomic de recompute. A criação da batida pelo chokepoint ocorre antes do signal, sem atomic externo demonstrado nas APIs ou configurações examinadas. Pelo caminho normal de chão, perde-se o refazer, preservando-se a marca. `app/ponto/registro_batida.py:228-237`, `app/ponto/signals.py:19-48`, `app/config/settings/saas.py:83-92`, `app/api/views_core.py:376-378,648-664`. Identidade e persistência da marca efetivamente envolvida [nao verificado]. A ocorrência core às 08:00:18 coincide com a única vítima DELETE às 11:00:18 UTC caso x7 use hora local.

O x7 contabiliza 16 ocorrências/linhas. As duas do avançado podem representar a mesma exceção encadeada [nao verificado]. Os demais horários também não permitem associar todos os 17 eventos.

A porta de trava de Colaborador da cópia usa `no_key=True`. O RELATO documenta a mudança em 29/11, inicialmente em cópia, e o RED anterior com `FOR UPDATE` incompatível com FK. `app/chamados/models.py:3304`, `app/docs/RELATO-ARQUIVO.md:55986,56002,57991,58056`. Encontram-se pousos posteriores da DIA em `app/docs/RELATO.md:3975,1597`, mas o Git da cópia está indisponível (`fatal: not a git repository`). A alteração responsável pelo zero posterior a 19/12 permanece [nao verificado].

A ENTRADA-DE-OBRA exige alcance medido por colaboradores e dias, além da dependência do juiz em construção. Os 17 eventos não identificam 17 pessoas. Registrar o saldo, reabrindo pela medida de pelo menos dez colaboradores afetados ou dinheiro errado efetivamente exportado. `CLAUDE.md:255-274`. Nenhum arquivo alterado.

## 23/12 05:05 · sessao 552484ff3282 · - · - · origem=Ronald (tmux)

**Achados para o recorte B**

- **C1:** os signals capturam falha na regeneração histórica e continuam com o suplemento futuro. O encerramento pode confirmar o vínculo com células históricas desatualizadas. O executor tem regeneração explícita posterior, que pode reparar o trecho ou desfazer o ato se falhar. `app/escala/signals.py:68-83,120-134`, `app/colaboradores/services/vinculo.py:343-367,933-944`.
- **C3:** o template pode confirmar com regeneração histórica incompleta, preservando o prefixo que passou. A falha histórica é registrada somente no log e o wizard pode comunicar sucesso. `app/escala/services/cadastro_tipo.py:142-143,309-359`, `app/ponto/portas/celula.py:118-135`, `app/escala/views_wizard.py:105-115`.
- **C5:** a correção avulsa da vigência confirma os três passos separadamente. Uma falha depois da reabertura pode preservar vigências sobrepostas. A repetição manual pode completar o ato. `app/escala/management/commands/corrigir_vinculo_vigencia.py:81-123`, `app/colaboradores/services/vinculo.py:798-843,847-873`.
- **C7:** cada migração individual desfaz F e relavra no atomic próprio, mas o signal captura a exceção e permite que o vínculo novo permaneça com folgas antigas. `app/escala/folgas.py:741-753`, `app/escala/signals.py:205-211`.
- **C8:** o par vítima desfaz plantio, regeneração e pauta. Uma falha interrompendo o lote pode deixar uma disputa de par anterior sem o fechamento posterior. Reexecutar pula perguntas classificadas com registro. `app/chamados/services/passivo_validado.py:359-363,431-489,671-673`, `app/chamados/services/vigia_carimbo.py:65-80`.
- **C2, C4 e C6:** o erro sobe à tela ou ao operador do comando, com rollback da respectiva unidade atômica. A repetição humana é possível, com os limites do próprio ato. `app/chamados/services/acoes_chamado.py:144-157`, `app/core/views_config.py:40-95,126-181`, `app/escala/services/escala_auto_executor.py:101-114,118-151`.

O cron diário regenera células existentes de hoje, preservando células históricas existentes e contando divergências futuras. Não recompõe por construção a regeneração histórica perdida. `app/config/crons.py:466-470`, `app/ponto/management/commands/gerar_celulas.py:303-325`, `app/ponto/portas/celula.py:1519-1540`.

O menor remendo para a gravação parcial dos C1/C3/C7 é propagar erro transacional nos quatro pontos de captura de dois arquivos. Isso protege os atomics existentes. A cura dos ciclos requer antecipar as travas nas respectivas raízes. `app/escala/signals.py:76-78,128-130,209-211`, `app/escala/services/cadastro_tipo.py:327-328`. Linhas líquidas de implementação e RED reais [nao verificado].

Nenhum arquivo escrito.

## 23/12 05:04 · sessao 7f8093d69ff0 · - · - · origem=Ronald (tmux)

### 3. Já faz e dependências

- **Nenhum dos oito ciclos desaparece integralmente com a fatia 1.** C1–C4, C7 e C8 têm contraparte no Plano de Folgas, já ordenado. C5 e C6 envolvem edição de calendário, fechamento/reabertura de vigência e ESCALA-AUTO. `app/escala/views_plano_folgas.py:115-124,214-252`, `app/escala/folgas.py:828-851`, `app/colaboradores/services/vinculo.py:731-756,820-844,1231-1238`.
- **FOLGA-TRABALHADA-RESOLVE:** o bloqueio B1 registrado era Resolver E→C contra declaração pela pergunta C→E. A fatia 1 informada resolve essa inversão. Dependência específica de C1–C8 [nao verificado]. Permanece a dependência dos juízes da DIA e da competência. `app/docs/RELATO.md:2725,2730,2871`, `app/ponto/services/veredito_celula.py:514-528`, `app/chamados/services/validacao.py:591-599`, `app/ponto/services/declarar_dia.py:203-223`.
- **P4-SYNC-FERIADO:** C2 é o impedimento explicitamente documentado, inclusive com modo N. O sync pretendido adquire C antes de V, enquanto a recusa restaura V/D antes de adquirir C. `app/docs/RELATO.md:16366`, `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`. Também precisa da ordem antecipada de C1, especialmente executor de vínculo com aceite, que adquire C depois da escrita de V. `app/colaboradores/services/vinculo.py:313-329,411-425,53-61`. A própria porta de feriado adquire V antes da regeneração que pode pedir E/C. `app/colaboradores/services/vinculo.py:959-1015`, `app/ponto/portas/celula.py:286-298`. Modo N já existe. `app/chamados/models.py:3301-3306`.
- P4 pode participar de um C5 equivalente, pois a regeneração futura trava todas as D alcançadas antes de filtrar o vínculo dono. Seu RED de integração deve conferir essa possibilidade e C8 quando adquirir E antes de C. Existência das condições iniciais em produção [nao verificado]. `app/ponto/services/cadastro_futuro.py:52-67`, `app/escala/folgas.py:828-851`, `app/chamados/services/passivo_validado.py:431-449`.

### 6. Fatia 3

O contrato permanece necessário. Qualquer redução da fatia 2 deve preservar a conferência das arestas C1/C3 quando a fatia 3 ampliar os escritores protegidos por Empresa. O ciclo entre calendário e publicador da m9 foi registrado expressamente. `app/docs/RELATO.md:191-192`.

O fechamento já dispõe de aquisição ordenada, releitura e recusa por ordem incorreta. `app/ponto/services/fechamento.py:779-797,1118-1152,2433-2453`. O publicador atual grava o carimbo `publicado_em` sem trava de Empresa demonstrada, alterando a resposta do K9. `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/folha/export.py:711-742`.

K1 permanece transferido à obra, com cadastro pela tela, trilha, desfazimento, medida na sombra e portão da espinha. A carga por Empresa termina uma transação antes de adquirir a próxima. `app/docs/BACKLOG.md:2231`, `app/docs/CORTES.md:702`, `app/docs/RELATO.md:2100-2101,2133`. A base guardada da m11 e o histórico Git estão [nao verificado], pois a cópia não contém repositório Git.

## 23/12 05:02 · sessao 079c34209381 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: suíte inteira e DIFF das comps 10/11/12 | onde: app/chamados/reconciliador.py:1764

## 1. Quem mais lê

Nenhum chamador produtivo localizado omite o mapa exigido pelos helpers alterados.

| Função | Chamadores produtivos |
|---|---|
| `lavrar` do DiaPago | Motor e oráculo, ambos com mapa. `app/ponto/services/fechamento.py:1470,1486,1536,1546` |
| `_dia_de` | `app/ponto/services/dia_pago.py:138,185,237,249,263`; `app/ponto/calculador/alimentacao.py:399,413,424`; `app/folha/porta_export.py:110,350`; `app/ponto/services/credito_parcial.py:80` |
| `atraso_por_dia` | `app/ponto/services/fechamento.py:1283` |
| `sem_dia_da_jornada` | `app/ponto/services/dia_pago.py:117`; `app/folha/porta_export.py:108,348` |
| `dobra_da_folga_feriado` | `app/ponto/services/fechamento.py:1249`; `app/ponto/services/dia_pago.py:248`; `app/ponto/calculador/alimentacao.py:402` |
| `he_acima_do_teto_por_dia` | `app/folha/porta_export.py:591` |

**Chamadores de `recalcular_fechamento_mes`:**

- Views: `app/ponto/views.py:1280`, `app/folha/views.py:204`.
- Portas e serviços: `app/ponto/portas/regen_exportada.py:287`, `app/chamados/reconciliador.py:1760`, `app/escala/folgas.py:998,1049`.
- Internos ao fechamento: `app/ponto/services/fechamento.py:579,586,2277,2357,2402,2444,2516`.
- Comandos em `app/ponto/management/commands/`: `recalcular_fechamento.py:130`, `lavrar_dias_pagos.py:108`, `diff_calculador.py:143`, `diff_reclassificar_partido.py:194`, `desvio_o68b.py:94`, `folga_que_sumiu.py:70`, `apurar_furo_da_exportada.py:111`, `plano_b_no_dinheiro.py:110`.
- Outros comandos: `app/folha/management/commands/simular_folha.py:123,130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`.
- Medições: `app/ponto/services/diff_frota.py:84,87`, `app/scripts/medir_custo_frota_razao.py:58`.

**Chamadores de `recalcular_por_evento`:**

- Batidas: `app/ponto/registro_batida.py:283,453`, `app/ponto/services/flip_batida.py:107`.
- HE, células e revisão: `app/ponto/portas/he.py:250,549`, `app/ponto/portas/celula.py:1462,1628`, `app/ponto/services/fechamento.py:2513`.
- Atos humanos: `app/chamados/services/validacao.py:638,865`, `app/ponto/services/justificativa.py:354`, `app/ponto/services/veredito_celula.py:298,666`.
- Crons alcançados: `gerar_celulas` e `consumir_eventos_celula`. `app/config/crons.py:429,467`, `app/ponto/portas/celula.py:1544`, `app/chamados/reconciliador.py:1701`.

O backfill da exportada segue pelo retrato do gravado. O comando DIFF intercepta a lavratura e transporta o mapa para a projeção FT. `app/ponto/management/commands/lavrar_dias_pagos.py:107,125`, `app/ponto/management/commands/diff_calculador.py:129,299,300`.

## 2. Porta do TXT

**FILA 1 — cobertura incompleta elimina a medição inteira do colaborador.**

As duas testemunhas retornam durante o agrupamento. As divergências dos colaboradores anteriores permanecem acumuladas. Dentro do colaborador corrente, os agrupamentos anteriores são descartados antes da comparação. `app/folha/porta_export.py:107-127,347-373,597-599,631-635`.

Consequência condicional: um dia coberto com HE indevida, acompanhado de outro período sem chave, perde a cobrança da HE. A testemunha do teto participa de `falhas` e pode alterar o veredito do TXT. A testemunha espelho × DiaPago já ficava fora desse total. `app/folha/porta_export.py:721-733,1262-1264`.

A ausência de produtor atual sustenta a classificação FILA. O motor atribui a chave antes de inserir cada período e a composição preserva as identidades. `app/ponto/motor_calculo_v2.py:2798,2879,2911,2913,3146`, `app/ponto/services/fechamento.py:427-444`. Ocorrência produtiva e reprodução do caso misto [nao verificado].

## 3. REGEN e consumidores do sucesso

**FILA 2 — baixa posterior do pedido durável.**

A REGEN evita o retrato e deixa `chave_lavrada=None` quando a lavra foi recusada. Entretanto, o consumidor posterior do pedido aceita `lavrados` como condição de baixa. O fechamento incrementa `processados` mesmo na recusa específica. `app/ponto/portas/regen_exportada.py:298-310`, `app/ponto/services/fechamento.py:1573-1576`, `app/chamados/reconciliador.py:1760-1766`.

O consumidor real é o cron `consumir_eventos_celula`. Se houver período sem chave, poderá baixar o pedido com a lavra antiga preservada. Produtor atual dessa ausência [nao verificado]. `app/config/crons.py:429`, `app/ponto/portas/celula.py:1592-1596`.

**FILA 3 — informação incompleta para o DP.**

A REGEN preserva as linhas anteriores, mas continua lendo `regua_depois` dessas linhas. Havendo alteração do mensal, a pauta do passivo apresenta os valores novos acompanhados da régua antiga como régua do devido, sem explicitar a recusa diária. `app/ponto/portas/regen_exportada.py:298-339`, `app/folha/porta_export.py:288-296`, `app/chamados/services/passivo_validado.py:211-215,554-565`.

O efeito alcançaria colaboradores do passivo regenerado com mensal alterado e lavra recusada. Pessoas efetivamente atingidas [nao verificado].

**FILA 4 — callback de HE também suprimido.**

A condição nova de `apos_lavra` alcança a revogação da recusa automática de HE. Nesse caminho, o callback atualiza o retrato da Gestão de HE. Portanto, havendo recusa diária, a decisão pode ser gravada e o retrato da Gestão permanecer antigo. `app/ponto/services/fechamento.py:2369-2371`, `app/ponto/portas/he.py:543-551`, `app/ponto/services/he_pendente_lavrado.py:287-310`. Incidência produtiva [nao verificado].

## 4. Catracas e órfãos

Conferem as duas retiradas J. Os registros de crédito parcial e DiaPago ficaram vazios e a comparação continua cobrando sítios novos e obsoletos. `app/ponto/tests/test_contract_no_batida_date.py:321-325,427-433`.

A medida estrutural baixou de 47 para 45 derivações e de 44 para 42 B1. O registro nominal e a contagem por ocorrência continuam exigidos. `app/core/tests/test_medida_turno_do_par.py:38-39,140-141,523-555`.

Nos dois arquivos atingidos, nenhuma conversão civil residual foi localizada. `dia_do_periodo` saiu, seu import de timezone saiu e `_dia_de` permanece como leitor estrito. O `timezone` de DiaPago tem uso real nos carimbos. `app/ponto/services/credito_parcial.py:72-84`, `app/ponto/services/dia_pago.py:108-119,604`.

A passagem sobre entrada em `linhas_do_periodo` descreve o universo histórico de turnos fechados. Não existe decisão de dia nessa função. `app/ponto/services/dia_pago.py:920-941`.

## 5. Testes e selos [nao verificado]

Nos 12 arquivos de teste do diff, as alterações de fixtures, expectativas de chamadas e carregamento de dependências preservam as asserções financeiras anteriores. `app/ponto/tests/test_dia_pago_soma.py:235,262,280`, `app/ponto/tests/test_o140_furo_lavrado.py:82,157-179`, `app/folha/tests/test_porta_do_export.py:503`, `app/ponto/tests/test_juiz_unico_eventos.py:653`, `app/ponto/tests/test_resolver_f1a.py:756`, `app/folha/tests/_inventario_c3_mutantes.py:519`.

A expectativa invertida de `test_ramo2b_c2u_export.py` decorre da regra do dia publicado. O teste positivo conserva a cobrança dos 30 minutos de HE sobre teto zero. `app/docs/LEIS.md:119`, `app/ponto/tests/test_ramo2b_c2u_export.py:22-47`.

**FILA 5 — lacunas de certificação.**

- O mutante antigo `omite_dia_da_jornada` agora injeta uma chamada com argumento obrigatório ausente. Pela assinatura atual, produziria `TypeError`, antes da asserção financeira. Seu executor distingue erro de morte por asserção. `app/ponto/tests/ramo2b_c2n_mutantes.py:35,53`, `app/ponto/services/dia_pago.py:113`. Execução [nao verificado].
- O selo da passagem do mapa pelo fechamento exige `any`, permitindo que uma das duas chamadas perca o mapa. Hoje ambas entregam o mapa correto. `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:113`, `app/ponto/services/fechamento.py:1486,1546`.
- O dublê conserva a composição verdadeira das fatias, mas injeta períodos e datas já escolhidos e substitui insumos e rubricas do oráculo. C5 e C6, por exemplo, não provam a classificação real do período pelo motor. C12 prova a recusa e preservação das linhas, mas não exercita a REGEN nem o consumidor durável. `app/ponto/tests/test_dia_causa_c.py:75-104,164-192,225-249`.
- C10 e C11 não têm casos próprios na bateria nova. O mensal com atraso positivo e sem chave também fica fora do C12, que usa atraso zero. `app/ponto/tests/test_dia_causa_c.py:225-234,301-327`, `app/ponto/services/fechamento.py:1283,1586-1594`.

## 6. RED e mutantes

O anexo informa controle de 245 testes verdes, sete REDs por falha de asserção e dez mutantes mortos. `x_5_provas.txt:2-14`. [nao verificado]

| Mutante | Falha informada e asserção pertinente |
|---|---|
| M1 | C1, C2, C3, C7, C8 — atraso líquido mensal. `app/ponto/tests/test_dia_causa_c.py:126-127` |
| M2 | C2 — conserva 30 minutos. `app/ponto/tests/test_dia_causa_c.py:148` |
| M3 | C3 e teste anterior de excedente — conserva 20 minutos. `app/ponto/tests/test_dia_causa_c.py:156` |
| M4 | C8 e C9 — composição das duas fatias. `app/ponto/tests/test_dia_causa_c.py:208-211,222-223` |
| M5 | C12 — recusa e preservação da lavra. `app/ponto/tests/test_dia_causa_c.py:236-242` |
| M6 | C12 — mensal processado. `app/ponto/tests/test_dia_causa_c.py:237-238` |
| M7 | C15 — propagação da falha técnica. `app/ponto/tests/test_dia_causa_c.py:269-274` |
| M8 | C12 — exclusão da completude. `app/ponto/tests/test_dia_causa_c.py:240` |
| M9 e M10 | C13 — motivos declarados pelas testemunhas. `app/ponto/tests/test_dia_causa_c.py:317-327` |

Os testes que falharam são pertinentes aos mutantes descritos. O anexo não contém os tracebacks nem o patch individual do M10. A asserção exata que matou cada execução permanece [nao verificado]. [nao verificado]

As lacunas dos dez mutantes abrangem os caminhos produtivos identificados nas FILAS 1 a 5.

## 7. Custo e classes de reprovação

- **Custo:** zero consultas novas identificadas por leitura estática. São buscas no mapa dentro dos laços existentes e sinalização por conjunto. Nenhum novo laço por período. `app/ponto/services/credito_parcial.py:77-83`, `app/ponto/services/dia_pago.py:108-119`, `app/folha/porta_export.py:108,348`, `app/ponto/services/fechamento.py:1574-1575`. Contagem executada [nao verificado].
- **Segundo juiz, derivação paralela e fallback:** os dois retornos civis da C desapareceram. A dívida anterior do motor continua registrada. `app/ponto/services/dia_pago.py:113-119`, `app/ponto/services/credito_parcial.py:72-84`, `app/ponto/motor_calculo_v2.py:2798`.
- **Relógio:** nenhuma leitura nova no código produtivo alterado, conforme diff fornecido. Execução temporal [nao verificado].
- **Except:** a recusa nomeada é distinguida da falha técnica. A atomicidade desta última continua cobrada pelo C15. `app/ponto/services/fechamento.py:1507-1515`, `app/ponto/tests/test_dia_causa_c.py:269-274`.
- **Campo com dois significados:** `processados` agora admite mensal válido sem lavra diária completa. O consumidor durável ainda interpreta esse sucesso como lavra, conforme FILA 2. `app/ponto/services/fechamento.py:1573-1576`, `app/chamados/reconciliador.py:1764`.

**Portões pendentes:** suíte inteira, DIFF 10/11/12 e confirmação do hash da base pelo Git [nao verificado]. Nenhum bloqueio produtivo demonstrado pelo dado fornecido. As consequências das recusas acima permanecem em fila até existir produtor do mapa incompleto. `app/ponto/motor_calculo_v2.py:2879,3146`.

Nenhum arquivo criado, editado ou apagado.

_6672 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
