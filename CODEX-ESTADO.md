# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 00:15** · publicado em **13/12/2026 00:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 00:15 · sessao 55d82f1ec0dc · CADEIA-DO-CONTRATO-20 · sonda · origem=Code

RESUMO: achado 1 | proximo: corrigir RAIOX-DIAS-DERIVA e repetir o censo pareado | onde: app/folha/views.py:386

**Abre RAIOX-DIAS-DERIVA.** A fecha como obra separada porque já foi absorvida pela porta do chamado. Os dois contadores de férias já chegam ao DP. O anexo traz contagens, sem o script, o recorte de competências ou a trilha dos atos. A execução original, o vínculo com o hash informado e eventual dinheiro errado já exportado ficam [nao verificado]. `app/docs/BACKLOG.md:2338`, `app/ferias/management/commands/tripwire_status_ferias.py:41–67`, `CLAUDE.md:225–230`.

## A — DESLIGAR-LIQUIDA-TUDO-NAO-REABRE · FECHA, absorvida

- **Medida.** O anexo informa 325 chamados, com 189 colaboradores vivos no recorte, 307 dias e 10 linhas sem dia [nao verificado]. A leitura correta é **189 colaboradores com chamado vivo**. `VIVOS` inclui `registrado`, enquanto o auditor I5a conta `COBRANCA`, que só inclui `aberto` e `em_analise`. O desligamento ainda cria o chamado S89 para o DP e pode deixar chamado vivo quando há pergunta com resposta sem veredito. Um estoque, inclusive zero, descreve o estado no instante da consulta. A quantidade que nunca fechou, a que reabriu e a autoria da reabertura ficam [nao verificado]. O escritor limpa a via de encerramento ao reabrir. `app/chamados/catalogo/motor.py:22–32`, `app/chamados/management/commands/auditar_invariantes_chamados.py:658–670`, `app/colaboradores/services/desligamento.py:202–246`, `app/chamados/models.py:261–263`.
- **Três perguntas.** A cópia já veta desligado e cascata em nascentes específicas. O gate comum `recusa_da_reabertura` ainda aceita pedidos automáticos sem perguntar diretamente pelo desligamento ou pela via de cascata. O impacto específico dessa brecha é [nao verificado]. A correção cabe na porta comum, com exceção humana motivada e trilha. O BACKLOG já atribui essa entrega a **DESLIGADO-PORTA-DO-CHAMADO**. O estoque do anexo serve para conferir o passivo da obra dona. `app/chamados/models.py:1071–1086`, `app/chamados/services/adesao.py:89–94`, `app/chamados/models.py:1385–1427`, `app/docs/BACKLOG.md:741`, `app/docs/BACKLOG.md:2338`.

## B — RAIOX-DIAS-DERIVA · ABRE

- **Matriz.** O anexo informa **146 colaboradores e 620 dias na divergência** [nao verificado]. O confronto correto parte dos itens `fora/furo_espelho` de `classificar_export` e calcula a diferença simétrica das datas por colaborador e competência. A matriz recorta na demissão e chama `furos_por_dia`, que lê marcos apagados na ata e aplica as guardas de dia sem âncora e de trabalho ou ausência parcial que ainda cobra. A lista de retenção vem de `motivos_retencao_celula(com_dias=True)` e pode incluir dia sem célula ou com outro veredito que acusa. Os 620 devem ser separados em dias só na matriz e dias só no juiz. A divisão e a chave de deduplicação original ficam [nao verificado]. `app/folha/views.py:574–608`, `app/relatorios/furos.py:211–237`, `app/folha/fora_da_folha.py:119–126`, `app/folha/export.py:1419–1436`.
- **Preview e PDF de retidos.** O anexo informa **148 colaboradores com contagem divergente**, associados a **864 dias** [nao verificado]. As duas superfícies usam `classificar_export` e a mesma fórmula. Para férias com batida ela conta datas. Para `furo_espelho` conta os **motivos distintos** e exibe o resultado como dias. Os 864 descrevem o conjunto de dias dos colaboradores divergentes, conforme o rótulo do anexo. O tamanho e o sentido do erro numérico ficam [nao verificado]. Um zero nesse confronto mostraria coincidência das contagens no recorte, inclusive quando cada dia tiver um motivo distinto. `app/folha/views.py:317–328`, `app/folha/views.py:384–391`, `app/folha/views.py:847–849`, `app/folha/retidos_pdf.py:83–95`, `app/folha/export.py:1403–1409`, `app/folha/export.py:1436`.
- **Três perguntas.** A cópia já produz a lista de datas, mas matriz, preview e PDF ainda divergem dessa autoridade. As duas contagens informadas passam de dez colaboradores separadamente [nao verificado]. Cadastro e aviso não corrigem a derivação das três saídas. A obra pode seguir na fila existente. O retrato lavrado já usa a lista de datas para contar. `CLAUDE.md:225–230`, `app/docs/BACKLOG.md:745`, `app/folha/fora_da_folha.py:258–264`, `app/folha/retrato_folha.py:1240–1256`.
- **Contrato.** Por empresa e competência, usar `classificar_export` para o universo e o motivo, e `motivos_retencao_celula(com_dias=True)` para as datas de `furo_espelho`, em colaborador × data. A matriz exibe essas datas e aproveita `furos_por_dia` para os detalhes de marcos disponíveis. Preview e PDF contam a lista de retenção, usam as datas próprias para `ferias_com_batida` e deixam traço quando a fonte não fornece dias. Isentos, desligados e informativo de rescisão ficam fora dos dias de retenção. `app/folha/views.py:574–608`, `app/relatorios/furos.py:211–237`, `app/folha/export.py:988–998`, `app/folha/export.py:1322–1353`.
- **RED e arquivos.** Montar um colaborador com dois dias retidos pelo mesmo motivo, um dia que só a ata pinta e um retido sem marco na matriz atual. Exigir as datas exatas na matriz e `2` no preview e no PDF. Cobrir também férias com batida e motivo sem lista de dias. Arquivos propostos `app/folha/fora_da_folha.py:119`, `app/folha/views.py:386`, `app/folha/views.py:593`, `app/folha/retidos_pdf.py:88` e `app/folha/tests/test_classificar_export.py:133–145`.

## B — DESLIGADOS-RETIDOS-UNIVERSO · FECHA pelo censo atual

O anexo informa **contador 0, divergência 0 e zero desligados com dias que retêm** [nao verificado]. São perguntas diferentes. Na cópia, `dias_que_seguram` conta o desligado que caiu em `furo_espelho` mesmo se a lista dele vier vazia. O vigia soma **colaborador × competência** nas empresas visíveis em operação e nas competências do retrato de HE. A referência da lei é o desligado com **dia efetivamente retido**. Nesse caminho o juiz devolve lista vazia para desligados por construção. Rescisão, cadastro e outros motivos fora do TXT ficam fora do indicador. A paridade entre o valor realmente publicado e o recálculo fica [nao verificado]. `app/folha/fora_da_folha.py:150–178`, `app/folha/export.py:1322–1338`, `app/chamados/services/vigia_fio.py:556–587`, `app/chamados/management/commands/vigiar_fio_morto.py:296`.

**Três perguntas.** A retenção por dia já aplica a regra. A paridade do contador ainda tem uma lacuna na cópia, mas o anexo dá zero impacto [nao verificado]. Cadastro e aviso não corrigem a paridade. A decisão registrada conserva a chave e já tem RED para o caso de desligado no balde com lista vazia. Fecho a abertura pelo censo, preservando o teste da fila existente. `CLAUDE.md:225–230`, `app/docs/PROMPTS.md:3405`, `app/docs/RELATO.md:5805`, `app/docs/RELATO.md:5811–5815`.

## C — RETRATO-DOIS-RELOGIOS · FECHA pelo censo atual

O anexo informa **zero mudanças de `furo_espelho` na virada** [nao verificado]. A cópia já usa o dia da borda para a lista de dias e o informativo de rescisão. O balde ainda chama `classificar_export` sem esse dia e pode reler `localdate()`. O teste precisa manter os dados e a competência fixos e comparar a passagem de um dia para o seguinte. Também precisa conferir **datas divergentes com o mesmo balde**. Uma célula sem decisão pode passar a reter enquanto a pessoa já estava em `furo_espelho` por outro dia. Essa segunda medida, a data simulada e o efeito publicado ficam [nao verificado]. `app/folha/fora_da_folha.py:141–151`, `app/folha/fora_da_folha.py:303–329`, `app/folha/export.py:1084–1089`, `app/folha/export.py:1382–1385`, `app/folha/export.py:1424–1434`.

**Três perguntas.** A borda já fornece um dia à lista, e o classificador ainda tem relógio próprio. O anexo mede zero no balde [nao verificado]. Validação de cadastro ou aviso não unificam relógios. O zero encerra a abertura com o dado disponível e a consulta abaixo completa o teste. `CLAUDE.md:225–230`, `app/docs/BACKLOG.md:748`, `app/folha/fora_da_folha.py:141–151`.

## D — HJ-091

| Obra | Medida, limite e veredito |
|---|---|
| **FILA-3 — SAÍDA SIMPLES** | **54 colaboradores e 59 dias** de ausência sem origem válida, e **2 colaboradores e 5 dias** de agendamento sem aprovada, segundo o anexo [nao verificado]. O primeiro contador usa **PK de ausência** de férias não rejeitada e confere FK, status, titular e janela. O segundo usa **agendamento × dia**, janela inteira inclusive, e considera coberto o par FK/data com status aprovado. Uma rejeitada do próprio agendamento é preservada pelo escritor e ainda aparece como dia sem aprovada. Uma aprovada ligada à FK errada pode invalidar a linha no primeiro sentido e cobrir o par no segundo. A ocorrência desse caso, a sobreposição dos grupos, os totais nas unidades originais e o histórico antes/depois do backfill ficam [nao verificado]. **Três perguntas:** os leitores já contam o acervo inteiro e o publicam com esperado zero, fora de `ALARMA_*`. O primeiro grupo supera o corte [nao verificado]. A saída prevista é conferir origem e decisão na lista do DP. `app/ferias/services.py:135–165`, `app/ponto/turnos.py:2608–2616`, `app/ponto/services/ausencia.py:1364–1397`, `app/chamados/management/commands/vigiar_fio_morto.py:107–114`, `app/chamados/management/commands/vigiar_fio_morto.py:275–298`, `app/ferias/management/commands/tripwire_status_ferias.py:41–67`, `CLAUDE.md:225–230`. |
| **FILA-1 — FECHA** | O anexo informa **zero veto protegido no universo do dry** [nao verificado]. A pergunta de dados é a interseção do dry **vinculável** com chamados encerrados pelo admin, no mesmo colaborador e dia forte, com `resolvido_em` e sem fato novo. O gate pode recusar primeiro pelo veto do dia. O zero esvazia a interseção atual e deixa o antes/depois do apply em produção [nao verificado]. **Três perguntas:** o leitor verdadeiro é `houve_fato_novo`. A escrita da origem já preserva o carimbo e há teste da reação do leitor no apply e na reversão. O impacto informado é zero [nao verificado]. A referência desatualizada da fila cabe em correção documental. `app/docs/BACKLOG.md:755`, `app/ponto/services/ausencia.py:1599–1609`, `app/ponto/services/ausencia.py:1662–1670`, `app/ponto/services/cartorio.py:383–411`, `app/chamados/models.py:1404–1414`, `app/ponto/tests/test_hj091_ferias_derivadas.py:650–668`, `CLAUDE.md:225–230`. |
| **OPUS3-FILA — SAÍDA SIMPLES** | O anexo informa **zero rejeitada com marca igual à janela única e zero candidata fora de `STATUS_QUE_ESPELHAM`** [nao verificado]. O dry hoje só lê férias com FK nula. Para rejeitadas, a janela vem de `ferias_na_janela`, que exclui `cancelado`. Uma janela única pode vincular com marca ausente ou igual **antes** da guarda de status. Essa guarda atua no caminho pela marca. Os status válidos do modelo tornam os conjuntos equivalentes no cadastro regular. O zero do dry atual deixa o legado já vinculado e a execução anterior [nao verificado]. **Três perguntas:** a marca igual já é aceita e há uma lacuna de defesa para status fora do catálogo na janela única. O impacto informado é zero [nao verificado]. Antes de reutilizar o backfill, registrar o teste dos dois ramos e usar a validação de origem para status inválido. Os demais itens do opus, como cobertura na sombra e hash da suíte, ficam [nao verificado]. `app/docs/BACKLOG.md:760`, `app/ferias/models.py:296–319`, `app/ferias/services.py:49–56`, `app/ferias/services.py:131–132`, `app/ponto/services/ausencia.py:1523–1530`, `app/ponto/services/ausencia.py:1551–1586`, `app/ponto/services/ausencia.py:1662–1670`, `CLAUDE.md:225–230`. |

## Consulta corrigida inteira

A falha verificável está no alcance do anexo. A mede estoque, C só publica a mudança de balde e D agrega por pessoa e dia sem mostrar as unidades originais dos contadores. B mede saídas com unidades diferentes e precisa informar as duas direções da divergência da matriz. Sem `sonda.py` no anexo, a linha exata do erro da consulta original fica [nao verificado]. A consulta abaixo reproduz as funções da cópia, imprime só contagens e fixa uma fotografia de leitura. Em A ela acrescenta o que o gate **aceitaria hoje**. Em B ela recalcula o valor do contador sem acessar o carimbo. Em C ela simula a virada com a mesma fotografia. `app/chamados/models.py:1385–1427`, `app/folha/views.py:593–608`, `app/chamados/services/vigia_fio.py:580–590`, `app/folha/fora_da_folha.py:141–151`, `app/ferias/services.py:143–165`.

O padrão usa as competências do vigia para B e C. `SONDA_RECORTE` aceita `[[empresa_id, mes, ano], ...]` para repetir um recorte de tela conhecido. A e D usam o acervo do banco selecionado. Sintaxe Python conferida em memória. Execução Django e resultados em produção [nao verificado]. `app/chamados/services/vigia_fio.py:556–587`, `app/ponto/services/he_pendente_lavrado.py:328–344`, `app/folha/views.py:569–577`, `app/ferias/services.py:146–165`.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py shell -i python <<'PY'
from collections import defaultdict
from datetime import timedelta
from functools import partial
from json import loads
from os import environ
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.motor import COBRANCA, ENCERRADOS, VIA_ADMIN, VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from chamados.services.vigia_fio import _em_operacao
from colaboradores.models import Colaborador, Empresa
from colaboradores.queries import empresas_visiveis
from colaboradores.services.desligamento import esta_desligado
from ferias.models import AgendamentoFerias
from ferias.services import STATUS_QUE_ESPELHAM, ferias_espelho_x_agendamento
from folha import export
from folha.fora_da_folha import dias_que_seguram
from ponto.models import Ausencia
from ponto.services import ausencia
from ponto.services.cartorio import houve_fato_novo
from ponto.services.he_pendente_lavrado import competencias_a_lavrar
from relatorios.furos import furos_por_dia


def contagem(rotulo, linhas):
    linhas = set(linhas)  # (chave da unidade original, colaborador, data)
    print(rotulo, "linhas", len(linhas),
          "colaboradores", len({cid for _, cid, _ in linhas}),
          "dias", len({(cid, dia) for _, cid, dia in linhas if dia is not None}),
          "linhas_sem_dia", sum(dia is None for _, _, dia in linhas))


def chamado(ch, dia=None):
    return ch.pk, ch.colaborador_id, dia if dia is not None else dia_do_fato(ch, fortes=True)


def estado_folha(empresa, mes, ano, dia_do_classificador, dia_da_borda):
    original = export.motivos_retencao_espelho
    with patch.object(export, "motivos_retencao_espelho",
                      partial(original, hoje=dia_do_classificador)):
        return dias_que_seguram(empresa, mes, ano, hoje=dia_da_borda)


def datas(estado, cid):
    return {linha["data"] for linha in estado["dias"].get(cid, ((), ()))[1]}


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    amanha = hoje + timedelta(days=1)

    chamados = ChamadoColaborador.objects.select_related("colaborador", "celula")
    desligados = esta_desligado(lote=chamados, relacao="colaborador")
    vivos = list(desligados.filter(status_local__in=VIVOS))
    print("A chamados_no_acervo", desligados.count())
    contagem("A vivos", (chamado(ch) for ch in vivos))
    contagem("A S89 vivos", (chamado(ch) for ch in vivos
                            if ch.modulo_origem == "desligamento_revisao"))
    contagem("A I5a", (chamado(ch) for ch in vivos if ch.status_local in COBRANCA))
    contagem("A encerrados que o gate aceitaria em modo automatico",
             (chamado(ch) for ch in desligados.filter(status_local__in=ENCERRADOS)
              if ch.recusa_da_reabertura()[0] is None))

    vigia = {(e.pk, m, a): e for e in _em_operacao(empresas_visiveis())
             for m, a in competencias_a_lavrar(e, hoje)}
    pares = environ.get("SONDA_RECORTE")
    tela = ({(eid, m, a): Empresa.objects.get(pk=eid) for eid, m, a in loads(pares)}
            if pares else vigia)
    print("referencia", agora.isoformat(), "recortes_tela", len(tela),
          "recortes_vigia", len(vigia))
    medidas = defaultdict(list)
    publicado = esperado = 0 [nao verificado]
    for chave, e in (vigia | tela).items():
        _, mes, ano = chave
        u = estado_folha(e, mes, ano, hoje, hoje)
        ini, fim = export.janela_competencia(e, mes, ano)
        if chave in vigia:
            encontrados = set(u["desligados_retidos"])
            colabs = Colaborador.objects.filter(pk__in={it["colaborador_id"] for it in u["itens"]})
            com_dias = {}
            for c in esta_desligado(lote=colabs):
                _, dias = export.motivos_retencao_celula(c, ini, fim, hoje=hoje, com_dias=True)
                if dias:
                    com_dias[c.pk] = {d["data"] for d in dias}
            publicado += len(encontrados) [nao verificado]
            esperado += len(com_dias)
            medidas["B contador divergente"].extend(
                (chave, cid, None) for cid in encontrados ^ com_dias.keys())
            medidas["B desligados com dia"].extend(
                (chave, cid, d) for cid, dias in com_dias.items() for d in dias)
        if chave not in tela:
            continue

        for cid, c in u["colabs"].items():
            certos = datas(u, cid)
            fim_matriz = min(fim, c.data_demissao) if c.data_demissao else fim
            matriz = {d for d, *_ in furos_por_dia(c, ini, fim_matriz)} if fim_matriz >= ini else set()
            medidas["B so matriz"].extend((chave, cid, d) for d in matriz - certos)
            medidas["B so juiz"].extend((chave, cid, d) for d in certos - matriz)
        for item in u["itens"]:
            if item["status"] != "fora":
                continue
            cid = item["colaborador_id"]
            ferias = item.get("dias_ferias_com_batida") or ()
            exibido = len(ferias or item.get("motivos_espelho") or ()) or None
            certos = datas(u, cid) if item["motivo"] == "furo_espelho" else set(ferias)
            if exibido != (len(certos) or None):
                medidas["B preview/PDF pessoas"].append((chave, cid, None))
                medidas["B preview/PDF dias do juiz"].extend((chave, cid, d) for d in certos)

        v = estado_folha(e, mes, ano, amanha, amanha)
        mista = estado_folha(e, mes, ano, amanha, hoje)
        for cid in set(u["furo"]) ^ set(v["furo"]):
            diferenca = datas(u, cid) ^ datas(v, cid)
            medidas["C muda o balde"].extend((chave, cid, d) for d in diferenca or {None})
        for cid in v["furo"]:
            medidas["C dias divergentes no balde da manha"].extend(
                (chave, cid, d) for d in datas(v, cid) ^ datas(mista, cid))

    print("B contador recalculado", publicado, "universo de dias do juiz", esperado) [nao verificado]
    medidas["B matriz divergente"] = medidas["B so matriz"] + medidas["B so juiz"]
    for bloco in (
        "B matriz divergente", "B so matriz", "B so juiz", "B preview/PDF pessoas",
        "B preview/PDF dias do juiz", "B contador divergente", "B desligados com dia",
        "C muda o balde", "C dias divergentes no balde da manha",
    ):
        contagem(bloco, medidas[bloco])

    espelho = ferias_espelho_x_agendamento()
    sem_origem = espelho["ferias_ausencia_sem_agendamento"]
    faltantes = espelho["ferias_dia_sem_ausencia"]
    contagem("D FILA-3 sem origem valida",
             Ausencia.objects.filter(pk__in=sem_origem).values_list("pk", "colaborador_id", "data"))
    donos = dict(AgendamentoFerias.objects.filter(pk__in={g for g, _ in faltantes})
                 .values_list("pk", "periodo_aquisitivo__colaborador_id"))
    contagem("D FILA-3 dia sem aprovada", ((g, donos[g], d) for g, d in faltantes))

    linhas = list(Ausencia.objects.filter(tipo="ferias", agendamento_ferias__isnull=True)
                  .order_by("pk").val

[truncado em 20000 de 21992 caracteres]

## 13/12 00:14 · sessao 52c45a366c0e · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: explicitar a expiração por item do aval pai e registrar a conferência do PROXIMO vivo | onde: x_aval_corrigido.txt:14

**1. Pontos da segunda conferência**

- **`app/` — resolvido.** “Vale como está escrito, por caminho, para qualquer arquivo” restabelece a proibição. As escritas autorizadas pelo `PRONTO` são os registros em `PROMPTS.md` e `RELATO.md`. A regra permanente do `CLAUDE.md` exige que a obra tenha item no `BACKLOG`. O item já existe na linha 1191 da cópia, então essa regra, por si só, já está satisfeita. `x_conferencia_2.md:3,9`, `x_aval.txt:1`, `x_aval_corrigido.txt:12,17`, `CLAUDE.md:262–265`, `app/docs/BACKLOG.md:1191`.
- **Vaga, conferência prévia e log-base — repostos.** O texto dá vaga imediata, manda conferir `BACKLOG`, `RELATO` e `PROXIMO` vivos, distingue correção de redação de decisão de mérito e exige o log na forma de `host_p1_base`. A referência ao aval pai também voltou, com a ressalva do item 2 abaixo. `x_conferencia_2.md:5`, `x_aval_corrigido.txt:14–18`.
- **Saída idêntica e timeout — resolvidos.** Mesmo rc, stdout e stderr byte a byte, mesmo ambiente de montagem e universo de leitura fechado. O `124` por tempo fica fora. Para os três selos lentos, o `TETO-HOST` mantém as condições próprias, inclusive prova integral sem teto no SHA de cada pouso. `x_conferencia_2.md:10`, `x_aval_corrigido.txt:4–7`, `app/docs/PROMPTS.md:3804,3807`.
- **Bateria e inteira — resolvido na redação.** O texto exige os dois resultados. Na cópia, o executor junta stdout e stderr e devolve `1` no primeiro vermelho. Nesse caminho, a volta nem chama a inteira. Um pouso com a prova por selo e a inteira certificada para o mesmo SHA está [nao verificado]. `x_conferencia_2.md:12`, `x_aval_corrigido.txt:8–9,16`, `bin/suite_impacto_host.sh:7–18`, `bin/volta_intermediaria.sh:48–54`.

**2. Frase que pode ampliar o aval.** “Segue valendo para os dois testes dele durante toda a vigência deste” pode manter um item do pai dispensado após o pouso da respectiva dona. O pai expira por item. A redação deve dizer que o pai segue valendo **nos seus próprios termos, inclusive a expiração por item**, com a regra específica já registrada para `Fatia2RegistroTest`. `x_aval_corrigido.txt:14`, `x_aval.txt:1`, `app/docs/PROMPTS.md:3613,3616`.

**3. Comando que falta.** Repor o fecho literal “Segue a fila” e “PAREI so em lei ou !”. A cláusula `ANTES de executar` foi reposta. `x_aval.txt:1`, `x_aval_corrigido.txt:18`.

**4. Decisão do Ronald.** Nenhuma decisão nova é necessária para corrigir a redação. O `PROXIMO` anexado ainda espera o pouso da CRON, mas `BACKLOG` e `RELATO` da cópia registram o merge `8efc5be9a`, com efeito pendente. A revalidação da c6, o `PROXIMO` vivo e o censo atual da main estão [nao verificado]. Se a conferência viva exigir mudar de rumo, devolver o mérito ao chat. Qualquer permissão para tocar outro arquivo de `app/`, aceitar saída diferente ou prorrogar o prazo também depende do Ronald. `x_vivo.txt:59–62`, `app/docs/BACKLOG.md:876`, `app/docs/RELATO.md:3824`, `x_aval.txt:1`, `x_aval_corrigido.txt:12–13,18`.

## 13/12 00:11 · sessao fefc254b83d7 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o escopo de app/ e repor as exigências omitidas antes de executar | onde: x_aval_corrigido.txt:12

1. **Amplia a redação.** A frase “PROIBIDO tocar app/ = nenhuma mudança de código, teste ou template em app/” troca uma proibição por caminho por uma lista de tipos de arquivo. A linha do `BACKLOG` também entra como registro obrigatório no corrigido. A cópia mostra essa linha como acompanhamento e localiza o aval pai em `PROMPTS.md`. O `PRONTO` literal manda registrar junto ao aval pai e levar o censo e a primeira fatia ao `RELATO`. `x_aval.txt:1`, `x_aval_corrigido.txt:12,14`, `app/docs/PROMPTS.md:3613`, `app/docs/BACKLOG.md:2889`, `x_conferencia_1.md:11`.

2. **Omite comandos do aval.** Faltam a vaga imediata da obra e a cláusula **ANTES de executar**. Essa cláusula manda conferir contra `BACKLOG`, `RELATO` e `PROXIMO` vivos, corrigir e registrar divergência de redação e devolver mérito ao chat. Também cabe explicitar que o aval pai segue valendo para seus dois testes durante a vigência do filho. A prova por selo deve ficar identificada como log da base, na forma de `host_p1_base`, conforme o literal. `x_aval.txt:1`, `x_aval_corrigido.txt:3–11,14`, `app/docs/PROMPTS.md:3613,3616`, `x_base.txt:1–35`.

3. **Os dois pontos de mérito têm leitura executável dentro da letra.**

   - **`app/`.** O `PRONTO` já manda fazer os registros específicos em `PROMPTS.md` e `RELATO.md`. Qualquer outra alteração em `app/`, inclusive no `BACKLOG`, precisa de autorização expressa para entrar por este aval. Sem ela, ficam parados esses atos e as curas que dependem deles. A obra continua dona dos vermelhos. Para o alarme, o `PROXIMO` fornecido ainda aponta o pouso da `CRON-NAO-CABE-SOMBRA-87-MIN` antes de revalidar c6. `x_aval.txt:1`, `x_aval_corrigido.txt:11–12,14`, `app/docs/PROMPTS.md:3613`, `x_vivo.txt:59–60`.
   - **`MESMA saída` e `rc=124`.** Comparar stdout e stderr brutos, byte a byte, exigir o mesmo rc e excluir o `124` por corte de tempo cabe na leitura restritiva. Hora, caminho ou PID impressos pelo selo entram na comparação. Aceitar saída parcial ou normalizar bytes impressos exigiria decisão nova. Os três selos lentos têm somente a dispensa por teto já prevista para o comboio, com prova integral sem teto por SHA de pouso. `x_aval.txt:1`, `x_aval_corrigido.txt:4–7`, `x_conferencia_1.md:12`, `app/docs/PROMPTS.md:3804,3807`.

4. **Sobra um bloqueio de escopo no texto executável, além das omissões de redação.** A correção literal do item `app/` dispensa decisão nova. Na aplicação, a cópia ainda combina as saídas, devolve `1` no primeiro vermelho e só chama a inteira quando a bateria retorna zero. A prova por selo e a inteira certificada precisam aparecer no pouso. O censo da main de hoje e a prova completa para um SHA de pouso ficam [nao verificado]. `x_aval.txt:1`, `x_aval_corrigido.txt:4–9,12,14`, `bin/suite_impacto_host.sh:13–15`, `bin/volta_intermediaria.sh:48–54`, `x_vivo.txt:26–29`.

## 13/12 00:08 · sessao dd8ba1afd1f1 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: devolver ao Ronald o alcance de app/ e qualquer ampliação de MESMA saída | onde: x_aval.txt:1

### Divergências de REDAÇÃO

- **BACKLOG e dona.** Texto corrigido: “SELOS-DE-HOST-VERMELHOS-NO-MAIN está registrada desde 30/10 e recebe por este aval os vermelhos de host da main que o censo comprovar.” Na cópia, a linha é **1191**. O trecho vivo confirma a data e vem sem numeração. O RELATO histórico cita 1188, portanto 1189 no vivo fica **[nao verificado]**. O aval anterior já atribuía o alarme a essa obra. A atribuição dos demais vem do aval novo. `app/docs/BACKLOG.md:1191`, `x_vivo.txt:4`, RELATO vivo:904, `app/docs/PROMPTS.md:3613`, `x_aval.txt:1`.
- **Prova de base.** Texto corrigido: “Gravar por selo a identidade da base e da candidata, o rc e a saída bruta de cada execução, mais a conferência do diff.” O recorte de `host_p1_base` mostra um `ponteiro` de worktree e dois `.out`, de `test_atomicidade_da_porta` e `test_baixa_diferida_host`. O SHA `b6f833100` e a igualdade das saídas constam do RELATO vivo. O anexo não traz o SHA no ponteiro, os rc individuais, os pares de saída da candidata ou o censo inteiro. O RELATO também menciona o alarme nessa pasta. O `.out` do alarme fica **[nao verificado]**. `x_base.txt:1–35`, RELATO vivo:3695, 3762–3763.
- **Prazo.** Texto corrigido: “Este atalho acaba em 15/12 às 07:15 ou quando a dona zerar os vermelhos de host da main, o que vier primeiro. Entre pai e filho, volta a valer só o 0612-2210, nos limites de cada teste. O TETO-HOST segue seu próprio prazo e escopo.” O TETO-HOST vale para três selos que saiam só por tempo, nas voltas e inteiras do comboio, com prova integral sem teto uma vez por SHA de pouso. Expira no pouso da SELOS-LENTOS ou em 72 h. O RELATO registra o mesmo limite de relógio, com outra condição de saída. `x_aval.txt:1`, `app/docs/PROMPTS.md:3613,3804,3807`, `app/docs/RELATO.md:60`.

### Divergências de MÉRITO — voltam ao Ronald

1. **Alcance de `app/`.** O `PRONTO` manda registrar (1) e (2) junto ao aval pai, que mora em **`app/docs/PROMPTS.md:3613`**. O `PROIBIDO tocar app/` alcança esse caminho literalmente. Também alcança a cura na origem se a fatia de atomicidade precisar corrigir transações em `app/`, como o próprio selo indica. Ronald precisa definir se autoriza a escrita em `app/docs/` e como encaminhar as curas que exigirem código em `app/`. A linha do BACKLOG é acompanhamento. O censo e a primeira fatia vão ao RELATO conforme o `PRONTO`. `x_aval.txt:1`, `app/docs/PROMPTS.md:3613`, `app/docs/BACKLOG.md:2889`, `x_base.txt:24–32`, `bin/tests/test_atomicidade_da_porta.sh:21–30`.
2. **Identidade da saída e timeout.** A letra permite comparar o `stdout` e o `stderr` capturados do mesmo selo, byte a byte. Hora, PID, caminho e duração que pertencem ao invólucro do log ficam fora dessa saída. Se o próprio selo os imprime, fazem parte da comparação. Guardar os rc originais também importa, pois a bateria devolve `1` para qualquer falha individual. O `124` comprova que houve corte por tempo. Mesmo `124` dos dois lados, com saída parcial igual, deixa a falha do selo sem prova. Normalizar campos impressos pelo selo ou aceitar o timeout como prova no aval novo exige decisão expressa do Ronald. Para os três nomes no comboio, aplica-se o TETO-HOST nas suas condições. `x_aval.txt:1`, `bin/suite_impacto_host.sh:13–15`, `bin/volta_intermediaria.sh:5`, `app/docs/PROMPTS.md:3804,3807`, RELATO vivo:2973.

### O que confere

- **O item (1) é o `!` que a PARADA 2 exige.** Dispensa somente o efeito bloqueante, no pouso, de cada vermelho de host com saída idêntica provada na main e diff sem interseção com o que o selo lê ou testa. Continuam exigidas a execução da bateria, a inteira certificada da árvore de pouso, a prova dos demais resultados e as travas aplicáveis de B3, DINHEIRO 1 e revisão final. Na pétrea, continuam obrigatórios mão única, opus final completo e `APROVA-DIFF` antes do merge. O aval pai conserva seus dois testes, a prova de mesma mensagem no mesmo dia e a expiração por dona. `x_aval.txt:1`, `CLAUDE.md:163–165,181–184,289–299`, `app/docs/CORTES.md:638`, `app/docs/PROMPTS.md:3613`, `.claude/skills/suite-e-pistas/SKILL.md:18–24`.
- **Prova por selo.** Liste os caminhos do diff que pousa entre os SHAs da base e da candidata com `git diff --name-status --no-renames`, incluindo remoções. Leia o selo e siga scripts chamados, fixtures, globs e caminhos montados. Registre o conjunto com `arquivo:linha` e demonstre que a interseção é vazia. Em atomicidade, o universo inclui a varredura de `app/` e os testes `TransactionTestCase`. Em baixa diferida, inclui o helper, `.esteira` e os arquivos consultados por `grep`. O `HOST executa|dispensa` decide pela faixa de caminhos da volta. A prova individual vem da leitura do selo e de suas dependências. Leitura dinâmica cujo universo ficou aberto deixa a condição **[nao verificado]**. `bin/disjuntor.py:2488–2496`, `bin/suite_impacto.py:199–217,289–305`, `bin/tests/test_atomicidade_da_porta.sh:20–28,107–120`, `bin/tests/test_baixa_diferida_host.sh:23–38`.
- **A bateria para no primeiro vermelho.** A régua também para. O pre-push chama selos nomeados, sem percorrer a pasta. A forma já demonstrada no censo de base é percorrer `bin/tests/test_*.sh` selo a selo, guardar saída e rc de cada um e continuar após rc diferente de zero. Para usar o resultado como prova de pouso, reproduza a montagem e o ambiente da bateria na base e na candidata. Os selos posteriores ao primeiro vermelho precisam de resultado próprio. A volta com motivo de pouso, na cópia, só chama a inteira depois de a bateria retornar zero. `bin/suite_impacto_host.sh:5–18,36–55`, `bin/regua.sh:138–145`, `bin/pre-push.sh:12–19,35–38`, `bin/volta_intermediaria.sh:48–54`, `x_base.txt:36`, RELATO vivo:2973,3695.
- **Censo e construção.** O log mais novo **identificado no dado** como rodada da pasta inteira é `logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/construtor_o7b/pasta_host_base.log`. São **116 verdes, 16 falhas `rc=1` e um `rc=124`**, total de 17 resultados não verdes. Nas fatias pétreas desta obra, **Opus constrói**, pois a obra já estava aberta antes do aval 0950. O juiz olha o texto do selo na candidata **e na base**, inclusive quando ele é apagado. `test_codex_n_vagas.sh` é um exemplo, pois nomeia o wrapper, a configuração de vagas e o disjuntor. RELATO vivo:904,2973, `CLAUDE.md:285–297`, `bin/codex_pergunta.sh:293–303,343–350`, `bin/tests/test_codex_n_vagas.sh:3–6,27–29`.
- **Apagar um selo.** Prove no SHA a ausência do arquivo que ele guarda e confira quem ainda chama o selo e quais outras guardas ele exerce. A ausência de `.esteira` naquele ambiente, por exemplo, é uma falha prevista pelo selo. Se a exclusão atingir a pétrea, seguem opus final e `APROVA-DIFF`. Se o próprio arquivo removido for usado em produção, a PARADA 2 exige `!` literal para esse ato. `x_aval.txt:1`, `bin/tests/test_baixa_diferida_host.sh:23–38`, `bin/pre-push.sh:12–16`, `bin/codex_pergunta.sh:347–350`, `CLAUDE.md:181–184,293–294`.

## 13/12 00:05 · sessao 8ef169d195a8 · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: achado 6 | proximo: medir a divergencia do Raio-X e recompor a C4 sobre a copia atual | onde: app/folha/views.py:604

Na cópia, quatro obras têm mudança identificável, duas pedem medição e três fecham. Os números de produção abaixo vêm do anexo. A incidência atual e a correspondência da cópia com o SHA informado ficam `[nao verificado]`.

## Vereditos

**1. DESLIGAR-LIQUIDA-TUDO-NAO-REABRE — ABRE dentro de DESLIGADO-PORTA-DO-CHAMADO.** A regra ainda falta na porta comum. `recusa_da_reabertura` aplica o veto do dia a certos módulos, mas não consulta `esta_desligado`, não trata `VIA_CASCADE` e não recebe motivo humano. O motor de chamados permite `resolvido/fechado → em_analise`. As duas guardas locais continuam no renascimento e na adesão. A transição humana genérica também tem caminho próprio até a escrita. A obra que absorveu o complemento tem B3 do Ronald registrado. A correção usa o motor **de estados do chamado**. `cartorio.py` é uma dependência de leitura do veto de fato novo já existente. A guarda de desligamento pode ser implementada sem mudar o motor de ponto ou esperar a PAR. Cadastro e aviso não substituem a recusa na porta. O anexo mede **47 chamados vivos em 14/11, 36 nunca fechados e 11 reabertos**. Colaboradores e dias `[nao verificado]`. Consulta A. `app/docs/BACKLOG.md:741`, `app/docs/BACKLOG.md:2338`, `app/docs/RELATO.md:318`, `app/chamados/models.py:1072`, `app/chamados/models.py:1385`, `app/chamados/models.py:1411`, `app/chamados/models.py:477`, `app/chamados/services/adesao.py:92`, `app/chamados/catalogo/motor.py:113`.

- **Leitores e escritores do recorte.** O juiz lê `esta_desligado`, via de encerramento e os vetos existentes. Os leitores explícitos da recusa são `reabrir`, a emissão de disputa e `cluster_espurio`. Os pedidos automáticos entram por renascimento, adesão, dois pontos de emissão de disputa e pelos comandos `reabrir_chamados_ausencia_aberta`, `detectar_ausencias` e `reconciliar_grade`. `abrir`, resposta tardia e `cluster_espurio` também chegam pelo renascimento. Os pedidos humanos explícitos são desarquivar, reabrir disputa e reabrir competência. A transição genérica chega por `fecho_runtime`; os pontos relevantes são `fio.py` e `acoes_chamado.py`. As escritas de estado do recorte convergem em `_gravar_estado`, por `reabrir`, pela transição humana e, no fechamento por cascata, por `encerrar`. `app/colaboradores/services/desligamento.py:26`, `app/colaboradores/services/desligamento.py:225`, `app/chamados/models.py:989`, `app/chamados/models.py:1086`, `app/chamados/models.py:1457`, `app/chamados/models.py:1509`, `app/chamados/models.py:1785`, `app/chamados/services/adesao.py:94`, `app/chamados/services/disputa_emissao.py:2020`, `app/chamados/services/disputa_emissao.py:2233`, `app/chamados/services/resposta_tardia.py:46`, `app/ponto/services/cluster_espurio.py:261`, `app/ponto/services/cluster_espurio.py:289`, `app/ponto/management/commands/reabrir_chamados_ausencia_aberta.py:49`, `app/ponto/management/commands/detectar_ausencias.py:302`, `app/ponto/management/commands/reconciliar_grade.py:530`, `app/chamados/tests/test_o261_veto_na_porta.py:60`, `app/chamados/services/fecho_runtime.py:178`, `app/chamados/services/fio.py:993`, `app/chamados/services/acoes_chamado.py:241`, `app/chamados/services/acoes_chamado.py:325`.
- **RED.** Desligado fechado com e sem selo de cascata, inclusive chamado sem dia ou fora do universo do veto atual. Pedido automático, humano sem motivo, humano autorizado com motivo e controle de cadastro ativo. Repetir pelos pontos de entrada, testar a transição humana genérica, exigir `VIA_CASCADE` na porta e confirmar que os crons mantêm em zero os vivos automáticos após o fechamento do passivo. O registro pede 11 nascentes. A correspondência individual com as 11 históricas fica `[nao verificado]`. `app/docs/BACKLOG.md:741`, `app/docs/RELATO.md:6230`, `app/chamados/models.py:1204`, `app/chamados/models.py:1439`.

**2. DESLIGADOS-RETIDOS-CONTADOR — FECHA (já resolvida).** A LEI-DESLIGADO já ligou `dias_que_seguram` ao `censo_alcance`. O vigia soma a lista por empresa e competência e grava `desligados_retidos` no carimbo com esperado zero. Zero é o valor esperado, e a medição real fica `[nao verificado]`. Consulta B, compartilhada com a obra seguinte. A inclusão da chave já está entregue. Cadastro, aviso, novo aval ou mudança na PAR são dispensáveis para essa inclusão. `app/docs/BACKLOG.md:743`, `app/chamados/services/vigia_fio.py:584`, `app/chamados/management/commands/vigiar_fio_morto.py:110`, `app/chamados/management/commands/vigiar_fio_morto.py:296`.

**3. RAIOX-DIAS-DERIVA — ABRE.** O Raio-X oficial ainda recorta por demissão e monta datas com `furos_por_dia`, que lê marcos apagados. Preview e PDF contam `motivos_espelho`, que contém motivos distintos. O retrato lavrado já usa datas e contagens do retentor, mas está em outra rota. A C4 aparece na worktree e a OS6 tem pouso registrado. A cópia ainda mostra a deriva. Colaboradores e dias `[nao verificado]`. Consulta B. A correção é de leitura, com a fonte de dias já disponível. O classificador também lê `turnos.py` para férias com batida, mas o recorte da correção dispensa mudanças nessa regra, no motor e nos arquivos da PAR. O desenho tem resposta registrada. `app/folha/views.py:386`, `app/folha/views.py:597`, `app/folha/retidos_pdf.py:90`, `app/relatorios/furos.py:211`, `app/folha/export.py:501`, `app/folha/export.py:1436`, `app/folha/retrato_folha.py:1240`, `app/folha/urls.py:26`, `app/docs/RELATO.md:4197`, `app/docs/RELATO.md:5630`, `app/docs/RELATO.md:509`.

- **Leitores.** `raiox_export`, `preview_exportacao`, `retidos_pdf` e seu renderizador. Reusar `dias_que_seguram` e a lista de férias com batida. Na matriz, `furos_por_dia` fornece os detalhes de marcos para os dias que os têm. **Escritores persistentes.** Nenhum nesse recorte. **RED.** Dois dias com o mesmo motivo contam dois em preview e PDF. Dia retido sem marco apagado aparece na matriz. Marco apagado fora da lista de retenção não aparece como dia retido. Cobrir lista vazia, dia pós-demissão e preservação da contagem de férias com batida. `app/folha/views.py:300`, `app/folha/views.py:556`, `app/folha/views.py:830`, `app/folha/retidos_pdf.py:41`, `app/folha/fora_da_folha.py:129`, `app/folha/export.py:988`, `app/folha/export.py:1386`.

**4. DESLIGADOS-RETIDOS-UNIVERSO — ABRE.** O corte mantém o nome e pede igualdade com o universo de desligados **com dias que retêm**. A cópia conta todo desligado no balde `furo_espelho`, inclusive se a lista de dias vier vazia. O teste atual exige essa conta antiga ao simular o balde. A C5 corrigiu a diferença na worktree, segundo o RELATO. Na execução normal, o retentor devolve vazio para desligado. Isso explica o esperado zero e deixa a divergência observada em produção `[nao verificado]`. Consulta B. O corte já resolve a escolha do nome. Cadastro ou aviso não garantem igualdade, e a correção dispensa motor e PAR. `app/docs/RELATO.md:4185`, `app/docs/RELATO.md:5813`, `app/folha/fora_da_folha.py:160`, `app/folha/fora_da_folha.py:176`, `app/folha/export.py:1332`, `app/folha/tests/test_lei_desligado_nao_trava.py:172`.

- **Leitores e escritor.** `dias_que_seguram` produz a lista, `censo_alcance` agrega, `vigiar_fio_morto` escreve o carimbo e `fio_estado.py` publica a comparação com o esperado. **RED.** Export classifica desligado como `furo_espelho` com lista vazia, contador zero. Com lista simulada não vazia, conta um desligado, mesmo com vários dias. Ativo com dias fica fora desse contador. Conferir a igualdade até o carimbo. `app/folha/fora_da_folha.py:169`, `app/chamados/services/vigia_fio.py:587`, `app/chamados/management/commands/vigiar_fio_morto.py:277`, `bin/fio_estado.py:192`.

**5. RETRATO-DOIS-RELOGIOS — ABRE.** A lavra já fixa `agora` e `hoje`. `dias_que_seguram` e `o_que_segura` passam esse dia à lista de retenção, mas chamam `classificar_export` sem ele. O classificador chega a `_dias_sem_decisao`, que consulta `localdate()` quando falta `hoje`. Uma virada pode alterar `sem_celula` entre a classificação e a lista. Colaboradores e dias `[nao verificado]`. Consulta C mede a exposição a uma virada com o mesmo acervo. A correção é passar o `hoje` da borda pela assinatura existente do retentor. Cadastro ou aviso não resolvem. A propagação dispensa lei nova, motor e alterações da PAR. `app/folha/management/commands/lavrar_retrato_folha.py:48`, `app/folha/fora_da_folha.py:141`, `app/folha/fora_da_folha.py:305`, `app/folha/export.py:1084`, `app/folha/export.py:1385`, `app/folha/export.py:1425`.

- **Leitores e escritor do recorte.** `dias_que_seguram` e `o_que_segura` passam a data a `classificar_export`, que a repassa a `motivos_retencao_espelho` e ao retentor. `montar_linhas` consome o resultado e `lavrar_retrato_folha` grava `RetratoFolha`. `fechamento.py` é outro chamador do retentor e serve de controle de compatibilidade da assinatura. **RED.** A borda lê D antes da meia-noite e o retentor roda em D+1 com um dia D sem decisão. Status, motivo e datas obedecem todos a D, tanto na lavra quanto em `o_que_segura`. Na rodada seguinte obedecem a D+1. Cobrir também a chamada sem data explícita. `app/folha/fora_da_folha.py:151`, `app/folha/fora_da_folha.py:308`, `app/folha/export.py:1439`, `app/folha/retrato_folha.py:1220`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/ponto/services/fechamento.py:1312`.

**6. HJ-091-FILA-1 — FECHA (já resolvida).** A porta nominal hoje identifica `cartorio.houve_fato_novo` como leitor, e esse leitor consulta `Ausencia.atualizado_em`. O backfill e sua reversão gravam a FK pela porta que deixa o carimbo parado. Há teste explícito. O corte HJ-091-G já define a exceção, e a implementação depende da leitura de `cartorio.py`, sem precisar mudá-lo. Cadastro ou aviso não corrigiriam metadado de commit. O `padrao=` e a referência histórica no commit ficam `[nao verificado]`. A exposição atual de chamados ao cenário hipotético de o backfill mover o carimbo também fica `[nao verificado]`. Consulta D. `app/docs/BACKLOG.md:755`, `app/ponto/services/cartorio.py:409`, `app/ponto/services/ausencia.py:1599`, `app/ponto/services/ausencia.py:1610`, `app/ponto/tests/test_hj091_ferias_derivadas.py:630`.

**7. HJ-091-FILA-3 — MEDIR.** Os dois instrumentos leem a mesma autoridade. O vigia publica os desvios com esperado zero fora de `ALARMA_*`. O tripwire das 06:17 emite `LISTA-DP` para divergência de espelho e deixa o código de alarme reservado às outras condições escritas. Uma ausência viva sem FK ainda entra na conta. O estado atual do acervo, o resultado do apply e o tamanho da fila em colaboradores e dias ficam `[nao verificado]`. Consulta D. O aviso simples já existe e encaminha o cadastro ao DP. A medição depende de `_pelo_efeito(..., 'folha')` em `turnos.py`, que conta apenas aprovada. Pode rodar na regra atual, sem esperar mudança da PAR ou novo aval. `app/chamados/management/commands/vigiar_fio_morto.py:110`, `app/chamados/management/commands/vigiar_fio_morto.py:275`, `app/ferias/management/commands/tripwire_status_ferias.py:41`, `app/ferias/management/commands/tripwire_status_ferias.py:62`, `app/config/crons.py:494`, `app/ferias/services.py:147`, `app/ponto/turnos.py:2608`.

**8. HJ-091-FILA-4 — FECHA (não passa na entrada).** A linha pede conferência documental de B.2–B.6. O RELATO confirma a referência aos anexos, mas o anexo fornecido não traz o conteúdo dos cinco itens. A correspondência item a item, eventual defeito residual, dependência de lei, `!` ou PAR e alcance em colaboradores e dias ficam `[nao verificado]`. Consulta Django não mede cobertura documental. A conferência pede as cinco descrições originais e a linha correspondente de cada uma. Cadastro ou aviso não completam esse inventário. `app/docs/BACKLOG.md:758`, `app/docs/RELATO-ARQUIVO.md:46160`, `app/docs/RELATO-ARQUIVO.md:46161`.

**9. HJ-091-OPUS3-FILA — MEDIR.** A marca tem testes de backfill. Na sequência da rejeitada, os casos legíveis cobrem sem marca, marca conflitante, cancelado, duas janelas e outro colaborador. O caso explícito **marca igual à única janela** segue sem prova `[nao verificado]`. A diferença de filtros existe no código: `ferias_na_janela` exclui `cancelado`, enquanto `STATUS_QUE_ESPELHAM` lista os três outros valores declarados no modelo. Divergência requer status fora dos valores declarados. A consulta D conta esse acervo e as rejeitadas alcançadas. A execução histórica da sombra, a discrepância do `red.log` e o texto do commit ficam `[nao verificado]`. `espelhar_ferias` está em `ponto/services/ausencia.py`. A esteira atual tem emissão de SHA, e a retirada da porta temporária continua condicionada ao apply provado pela L-111. Validação de status pode ajudar na origem se aparecer dado legado. Ela não cobre a lacuna de teste. A medição atual dispensa novo aval e PAR. Mudar o juiz compartilhado de janela alcançaria também a folha, que usa `turnos.py` para batidas em férias. `app/docs/BACKLOG.md:760`, `app/ponto/tests/test_hj091_ferias_derivadas.py:317`, `app/ponto/tests/test_hj091_ferias_derivadas.py:891`, `app/ponto/tests/test_hj091_ferias_derivadas.py:926`, `app/ponto/services/ausencia.py:1563`, `app/ponto/services/ausencia.py:1339`, `app/ferias/services.py:49`, `app/ferias/services.py:132`, `app/ferias/models.py:296`, `app/folha/export.py:500`, `app/core/tests/test_ambiente_do_run.py:52`, `app/ponto/management/commands/vincular_ausencias_ferias.py:11`.

**10. RESPOSTA-AUTOMATICA-SOBRE-VALIDADA — FECHA (não passa na entrada).** O risco latente segue. Sob trava, o escritor relê texto e disputa aberta, grava resposta e preserva a validação. O chamador de foto exige `batida_origem` e só depois pede a validação ao dono. No anexo, **8.709 validadas sem texto, zero com `batida_origem`, zero colaboradores e dias alcançáveis naquela sonda**. O alcance atual fica `[nao verificado]`. Se a entrada se tornar alcançável, a guarda cabe no escritor da resposta, sem cadastro, mecanismo novo ou alteração da PAR. O aval registrado é só registrar. `app/docs/BACKLOG.md:751`, `app/api/foto_recebida.py:44`, `app/api/foto_recebida.py:83`, `app/api/foto_recebida.py:93`, `app/chamados/services/disputa_emissao.py:1783`, `app/chamados/services/disputa_emissao.py:1796`, `app/chamados/services/validacao.py:783`.

## Consultas de leitura

Executar no shell Django, a partir da raiz, com a competência e a data de virada desejadas. As saídas têm só contagens. `dias` significa pares distintos colaborador–data. A conta de chamados também informa quantos têm dia desconhecido. A simulação de relógio mede exposição, cuja ocorrência histórica fica `[nao verificado]`. `app/manage.py:7`, `app/chamados/juizes.py:90`, `app/folha/export.py:1385`, `app/ponto/services/ausencia.py:1662`.

```bash
cd app
PYTHONDONTWRITEBYTECODE=1 python manage.py shell <<'PY'
from datetime import date, timedelta
import re
from unittest.mock import patch

from django.utils import timezone

from chamados.catalogo.motor import ENCERRADOS, VIA_ADMIN, VIVOS
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.desligamento import esta_desligado
from ferias.models import AgendamentoFerias
from ferias.services import STATUS_QUE_ESPELHAM, ferias_espelho_x_agendamento, ferias_na_janela
from folha import export
from folha.fora_da_folha import dias_que_seguram
from ponto.models import Ausencia
from ponto.services.ausencia import vincular_ausencias_ferias
from ponto.services.cartorio import houve_fato_novo
from relatorios.furos import furos_por_dia

MES, ANO = 11, 2026
VIRADA = date(2026, 11, 14)
agora = timezone.now()
hoje = timezone.localdate(agora)

def contar(rotulo, pares):
    pares = list(pares)
    print(rotulo, "colaboradores", len({c for c, _ in pares}),
          "dias", len({(c, d) for c, d in pares if d is not None}),
          "linhas_sem_dia", sum(d is None for _, d in pares))

# A. Estoque atual de chamados vivos de desligados.
vivos = ChamadoColaborador.objects.filter(
    esta_desligado(filtro=True, relacao="colaborador"), status_local__in=VIVOS
).select_related("celula")
pares = [(ch.colaborador_id, dia_do_fato(ch, fortes=True)) for ch in vivos]
print("A chamados", len(pares))
contar("A vivos", pares)

# B. Diferenças de datas, de contagem e de universo na competência.
matriz, coluna, publicado, com_dias = set(), set(), set(), set() [nao verificado]
coluna_errada, dif_contador = set(), set()
for emp in Empresa.objects.all():
    ini, fim = export.janela_competencia(emp, MES, ANO)
    u = dias_que_seguram(emp, MES, ANO, hoje=hoje)
    esperado = set()
    for cid, c in u["colabs"].items():
        datas = {d["data"] for d in u["dias"][cid][1]}
        limite = min(fim, c.data_demissao or fim)
        visiveis = {d for d, *_ in furos_por_dia(c, ini, limite)} if limite >= ini else set()
        matriz.update((cid, d) for d in datas ^ visiveis)
        if esta_desligado(c) and datas:
            esperado.add(cid)
            com_dias.update((cid, d) for d in datas)
    publicado.update((cid, None) for cid in u["desligados_retidos"]) [nao verificado]
    dif_contador.update((cid, None) for cid in esperado ^ set(u["desligados_retidos"]))
    for it in u["itens"]:
        cid = it["colaborador_id"]
        if it["motivo"] != "furo_espelho" or cid not in u["dias"]:
            continue
        datas = {d["data"] for d in u["dias"][cid][1]}
        if len(it.get("motivos_espelho") or ()) != len(datas):
            coluna_errada.add(cid)
            coluna.update((cid, d) for d in datas)
contar("B matriz divergente", matriz)
print("B preview/PDF colaboradores com contagem divergente", len(coluna_errada))
contar("B preview/PDF dias dos colaboradores com contagem divergente", coluna)
print("B contador publicado", len(publicado), [nao verificado]
      "colaboradores em divergencia", len(dif_contador))
contar("B desligados com dias que retem", com_dias)

# C. Diferença entre os relógios com o mesmo estado do banco.
retentor = export.motivos_retencao_espelho
def classificar_em(emp, dia):
    def com_data(*args, **kwargs):
        return retentor(*args, **dict(kwargs, hoje=dia))
    with patch.object(export, "motivos_retencao_espelho", side_effect=com_data):
        return {i["colaborador_id"]: i["motivo"]
                for i in export.classificar_export(emp, MES, ANO)}

virada = set()
for emp in Empresa.objects.all():
    antes = classificar_em(emp, VIRADA)
    depois = classificar_em(emp, VIRADA + timedelta(days=1))
    virada.update((cid, VIRADA) for cid in antes.keys() & depois.keys()
                  if antes[cid] != depois[cid]
                  and "furo_espelho" in (antes[cid], depois[cid]))
contar("C virada muda o balde furo_espelho", virada)

# D. HJ-091. Passivo atual, exposição ao carimbo e lacunas do opus.
r = ferias_espelho_x_agendamento()
contar("D FILA-3 ausencia sem origem valida", Ausencia.objects.filter(
    pk__in=r["ferias_ausencia_sem_agendamento"]).values_list("colaborador_id", "data"))
donos = dict(AgendamentoFerias.objects.filter(
    pk__in={pk for pk, _ in r["ferias_dia_sem_ausencia"]}
).values_list("pk", "periodo_aquisitivo__colaborador_id"))
contar("D FILA-3 dia de agendamento sem aprovada",
       ((donos[pk], d) for pk, d in r["ferias_dia_sem_ausencia"]))

dry = vincular_ausencias_ferias(aplicar=False)
a_vincular = set(Ausencia.objects.filter(pk__in=[pk for pk, _ in dry["vincular"]])
                .values_list("colaborador_id", "data"))
protegidos = set()
for ch in ChamadoColaborador.objects.filter(
    colaborador_id__in={c for c, _ in a_vincular}, status_local__in=ENCERRADOS,
    via_encerramento=VIA_ADMIN, resolvido_em__isnull=False
).select_related("celula"):
    d = dia_do_fato(ch, fortes=True)
    if (ch.colaborador_id, d) in a_vincular and not houve_fato_novo(
        ch.colaborador_id, d, ch.resolvido_em, ate=agora
    ):
        protegidos.add((ch.colaborador_id, d))
contar("D FILA-1 veto prot

[truncado em 20000 de 22675 caracteres]

## 13/12 00:05 · sessao 635984c5c320 · SELOS-LENTOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: restaurar as provas, fechar a fila e o cancelamento, medir os três inteiros em série | onde: bin/tests/test_censo_antes_da_vaga.sh:155

## Bloqueia

1. **O forno serializa a prova de concorrência do censo.** `casos_topo` lança seis `_pre` e cobra um único `PAREI`. Na origem, os seis usam `python3`. No controle e nos mutantes, o forno faz `fork`, espera o filho terminar e só então atende o pedido seguinte. Uma regressão que duplica a faixa apenas quando duas negativas se sobrepõem pode sobreviver a essa passagem. Além disso, os seis solicitantes leem o mesmo FIFO de respostas, que transmite só o rc, e escrevem o mesmo `pre.rc`. O protocolo permite que um solicitante recolha o rc de outro. A ocorrência dessa troca nas rodadas anexadas é [nao verificado]. A prova precisa de seis chamadas realmente concorrentes e de um resultado identificado por chamada. `bin/tests/test_censo_antes_da_vaga.sh:144–160`, `:188–199`, `:1107–1110`, `:1462–1467`, `:1814–1835`

2. **O censo perdeu dois pré-requisitos que a ordem antiga fornecia.** `casos_rc` cria um brief **existente e conforme** fora da raiz. `casos_pretool` cita esse arquivo e aceita qualquer negativa de censo com `PAREI`. Se os lotes separam as famílias, um leitor sem confinamento pode negar pelo arquivo ausente e passar na prova de confinamento. Em `casos_linha`, a primeira chamada pretende medir negativas seguidas de aprovação na trilha produzida pelas famílias anteriores. Num lote fresco, o leitor aceita trilha inexistente como zero, imprime `0.0 h` e satisfaz a expressão que exige apenas um número. As duas sondas posteriores com dados fabricados continuam cobrando valores exatos. Cada família precisa montar os próprios pré-requisitos. `bin/tests/test_censo_antes_da_vaga.sh:499–503`, `:1135–1137`, `:1175–1176`, `:1507–1521`, `:1546–1551`, `:1570–1574`, `:1815–1823`; `bin/disjuntor.py:4571–4575`, `:4606–4619`

3. **Os pais provam conclusão da fila, com lacunas na prova de execução e na atribuição do vermelho.** B3 e censo conferem rc 3, declarações iguais e ID no `res` publicado por `mv`. A falta do resultado ou uma unidade deixada aberta vira falha. No `n_vagas`, o pai confere rc 3, `fim`, teto do shim e somas, mas recebe apenas o **tipo** da unidade, aceita a troca de dois resultados do mesmo tipo e ignora o rc de `c_*` na passagem original. Um nome errado em `CASOS` pode produzir `command not found`, passar pela limpeza e ser contado com zero falhas. No censo, o executor aceita qualquer rc não zero do mutante, inclusive rc 1 de uma falha ao reabrir um descritor no forno, antes de executar o disjuntor. A origem também fecha a unidade pelo contador sem conferir o rc da família. Os totais do B3 vêm das próprias declarações, os 168 do censo vêm das próprias linhas `_mutante` e os casos do `n_vagas` vêm do próprio `CASOS`. Uma omissão comum pode encolher a fila e o esperado juntos. A conferência de `#V` protege a presença das guardas na tabela. Para o aval, é preciso conferir o inventário contra o da base, exigir o ID inteiro no resultado e distinguir asserção, falha de preparo e falha do executor. `bin/tests/test_b3_solta_sozinho.sh:39–74`, `:1687–1695`; `bin/tests/test_censo_antes_da_vaga.sh:40–55`, `:161–175`, `:1815`, `:1840–1860`; `bin/tests/test_codex_n_vagas.sh:1298–1346`

4. **O teto de host pode encerrar o pai e deixar trabalho vivo.** O chamador usa `timeout --foreground -k 5 300`. Os três pais guardam PIDs diretos. Mesmo quando o `EXIT` roda, a limpeza sinaliza esses PIDs e faz `wait` sem prazo próprio. Os lotes têm descendentes, inclusive wrappers e titulares no `n_vagas`. No censo, `setpriv --pdeathsig KILL` protege o forno direto, mas o filho aberto pelo `fork` fica sem essa proteção e chamadas sem `_dj_teto` recebem alarme zero. Fora do ramo com namespace PID do `bwrap`, o código não garante a colheita da árvore de processos após o corte. A presença de órfãos nos recortes é [nao verificado]. `bin/suite_impacto_host.sh:13`, `:36–58`; `bin/tests/test_b3_solta_sozinho.sh:35–37`, `:56–57`; `bin/tests/test_censo_antes_da_vaga.sh:36–38`, `:155–186`; `bin/tests/test_codex_n_vagas.sh:30–38`, `:242–246`, `:307–310`, `:1326–1333`

## Causas de morte e diferenças do forno

- **Das 74 mudanças do TSV, uma morte nova é espúria por inspeção: `aval-ilegivel-calada`.** A substituição usa `(lambda *a: None)` numa chamada que conserva `sobe=True`. Ela levanta `TypeError` em vez de simplesmente calar o diagnóstico. O recorte mostra `Traceback` e rc 1 em `aval-linha-de-tabela-nao-nega`, antes da asserção que procura a linha na trilha. A mutação já tinha esse defeito e a causa anterior também era alheia, `cli-citado-na-pergunta`. Fica na fila corrigir a mutação para aceitar o argumento nomeado e comprovar a ausência do diagnóstico com rc 0. `bin/tests/test_censo_antes_da_vaga.sh:480`, `:817–819`, `:2052`; `bin/disjuntor.py:3639–3646`
- **As outras 73 mudanças são compatíveis com as respectivas costuras pelo código e pelos recortes, com alcance limitado em dois casos.** `prova-papel-ignorado` e `prova-ini-ignorado` provam a perda do **diagnóstico específico**, pois a chave de verificador e as validações seguintes ainda podem recusar. `_recusa_prova` exige rc 2, recibo ausente e a mensagem certa. `juiz-aval-sem-embrulho`, por sua vez, atinge a costura de propagação do erro, e a asserção cobra traceback visível, `_trilha_ilegivel` e ausência de veredito. As mortes anteriores em `cli-citado-na-pergunta` falhavam no brief, antes de chegar ao juiz do aval. `bin/tests/test_censo_antes_da_vaga.sh:478–480`, `:615–618`, `:625–634`, `:955–965`, `:1996–2169`; `bin/disjuntor.py:3523–3577`, `:3797–3808`
- **A alternância de `caminho-duas-obras-vale-uma` muda o sintoma.** O mutante escolhe um elemento arbitrário do `set`. Se a obra escolhida passa, falha `agent-caminho-duas-obras`. Se a obra escolhida recebe uma negativa comum, falha `agent-caminho-duas-obras-motivo`. Um brief de OBRA-Q deixado por `casos_rc` pode alterar esse ramo. Os dois sintomas atingem a exigência de recusar a ambiguidade. Alternância entre uma asserção da costura e uma falha de preparo, descritor ou relógio enfraquece a prova. Frequência dessas alternâncias é [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:952–954`, `:1299–1301`, `:1910`; `bin/disjuntor.py:3235–3243`
- **O filho do forno começa com outro estado de processo.** Herda módulos padrão já importados, caches de `re` aquecidos, memória congelada pelo GC e a mesma semente de hash por forno. Repõe `argv`, `cwd`, `__file__`, `sys.path[0]` e duas variáveis de ambiente. O restante do ambiente e do `sys.path` vem da partida do forno. A limpeza de `__main__` conserva `__loader__` e `__spec__`, e `sys.orig_argv` continua sendo o do forno. Assim, uma falha de importação a frio pode desaparecer no controle. A sonda `casos_import` ainda injeta um `raise ImportError` explícito e a origem roda com intérprete novo. `bin/tests/test_censo_antes_da_vaga.sh:91–133`, `:147–175`, `:1473–1503`, `:1814–1824`; `bin/disjuntor.py:103–138`
- **Descritores, sinais e saída também diferem.** Reabrir `/proc/.../fd` cria novas descrições de arquivo, perde posição e `O_APPEND` em arquivos regulares e equipara `stderr` a `stdout` pelo inode, mesmo quando foram abertos separadamente. Só 0/1/2 são reconstruídos. O forno troca o `timeout` com TERM e rc 124 por SIGALRM e rc 142, captura `BaseException` como rc 1 e faz `atexit` e `flush` antes de `os._exit`. Uma falha de infraestrutura pode satisfazer uma negativa que cobra só rc 1. Os anexos não identificam quais chamadas sofreram essas diferenças [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:105–123`, `:155–199`, `:353–369`

## Estado, espera e interfaces

- **Modelos Git.** No censo, a chave cobre mensagem, sequência das linhas do pouso, `_UM_PAI` e `_SEM_PROMPTS_NO_POUSO`. `_GIT_ACIMA` desvia antes do cache. Para os argumentos presentes, a chave cobre as variações do fixture observadas. Ela pode colidir se um argumento contiver `\x1f` e ignora configuração Git externa que `_git` ainda herda. A publicação também deveria ocorrer só após montagem e cópia bem-sucedidas. No B3, `_arv` copia `.git`, recria raiz e transcript e reescreve o RELATO. As refs e datas dos quatro vínculos passam a ser compartilhadas entre os casos do lote. As trocas de `SUB` inspecionadas ficam dentro do caso, e o rastro do controle passa por arquivo com nome do caso. Falha ao publicar esse rastro não vira falha explícita no controle. Um consumidor posterior pode esperar até 120 s. `bin/tests/test_censo_antes_da_vaga.sh:232–273`, `:907–916`; `bin/tests/test_b3_solta_sozinho.sh:94–110`, `:1009–1021`, `:1323–1326`, `:1903–1906`, `:1931–1950`
- **Estado remanescente.** No censo, cada lote tem `.git`, RELATO, trilha e recibos próprios. `_base_aval` refaz recibos, enquanto `_PROVA_N` e `chamadas.log` continuam acumulando por lote. No `n_vagas`, `T`, worktrees, refs e os globais `N`, `WTN`, `RC` e `BGP` são do lote. `_limpa_vagas` limpa trilha de vagas, projeções e capturas, mas preserva respostas e `chamadas.log`. Vale pôr na fila a vinculação da linha `fim` à chamada atual, pois `c_fim_motivo` usa a última linha pela obra. `bin/tests/test_censo_antes_da_vaga.sh:202–204`, `:290–331`; `bin/tests/test_codex_n_vagas.sh:30–45`, `:94–103`, `:210–246`, `:294–299`, `:635–645`, `:753–779`
- **Espera do `n_vagas`.** `_roda` termina em primeiro plano, `_bg` grava `rc_bg` e os cenários de fundo inspecionados usam `_fim_bg`. As asserções de fecho em `trilha_fecha`, `publica` e `fecho_meta` conservam `_solta`. A espera retirada procurava `rc_<obra>` sem produtor para capturas de `_roda` e `_bg`. A lacuna de limpeza é o caminho de 30 s que só imprime aviso, esquece o PID e segue removendo marcadores. Isso deve ir para a fila com o teste de encerramento. As quatro diferenças do anexo preservam a asserção nomeada, com variação de caminho, carimbo ou duração de FIFO. `bin/tests/test_codex_n_vagas.sh:234–262`, `:294–297`, `:516–553`, `:685–710`, `:753–779`, `:1140–1147`; `x_nv_mortes.diff.txt:1–14`
- **Brief com mtime futuro.** O leitor do brief usa `fstat` e escolhe o maior mtime, aceitando empate. Portanto, `+10 years` mantém o ruim vivo nas sondas de seleção. O limite temporal do escritor vale para `r.md` da conferência. O limite de `--linha` vale para carimbos da trilha e para `ini`. Nenhum desses dois limites é aplicado ao mtime do brief no caminho auditado. `bin/tests/test_censo_antes_da_vaga.sh:359–362`, `:464–466`; `bin/disjuntor.py:3048–3060`, `:3098–3119`, `:3576–3577`, `:4548–4553`, `:4584–4586`
- **Chamadores.** `suite_impacto_host.sh` e `regua.sh` chamam sem argumentos e decidem pelo rc. `pre-push.sh` chama diretamente outros dois selos de host e usa o carimbo da régua no atalho. O B3 mantém `0/2` com pasta `bin/` explícita, mas a última linha verde do modo completo mudou de lista de casos para contagens. Censo mantém a frase verde e `0/2` no completo, e `SO_CASOS` mantém `SO_CASOS falhas=N`, rc 3 em ambos os resultados. `n_vagas` mantém última linha e `0/1` no completo, e `3/1` em `SO_CASOS`. Outros lançadores externos e consumidores da frase antiga do B3 são [nao verificado]. `bin/suite_impacto_host.sh:7–17`; `bin/regua.sh:138–145`; `bin/pre-push.sh:16–19`, `:65–73`; `bin/tests/test_b3_solta_sozinho.sh:33–53`, `:1686–1695`; `bin/tests/test_censo_antes_da_vaga.sh:56–61`, `:1808–1812`; `bin/tests/test_codex_n_vagas.sh:1172–1176`, `:1347–1351`; `x_diff.patch`

## Prazo e recursos

O anexo comprova **B3 inteiro em 151 s, rc 0**. `n_vagas` inteiro parou aos **280 s, rc 124**. No censo, o inteiro de 280 s é de versão anterior e os recortes somam **1.004 CPU-s**. Divididos por quatro vCPU, dão piso projetado de **251 s**, com 49 s entre esse piso e o teto. Os recortes sob carga somam 344 s no `n_vagas` e 649 s no censo. O tempo final dos três em série, o pico de memória e o pico de processos são [nao verificado]. `x_recortes.txt.txt:2–15`

A máscara de teste padrão é `4–7`, mas todos os lotes do `n_vagas` escolhem o primeiro CPU permitido para o executor falso. A rota `bwrap` põe as áreas temporárias em `tmpfs`, e o censo cria quatro fornos e quatro cópias compiladas de `bin/`. Quatro lotes, portanto, não demonstram quatro CPUs efetivamente aproveitados nem cabimento em 3 GB. Há dois cortes concretos sem retirar casos. No censo, executar uma vez a busca de escritor único, que sempre varre `$R` mesmo dentro de um mutante, e reaproveitar seu resultado. No `n_vagas`, distribuir o CPU do executor falso entre lotes, preservando um segundo CPU distinto para a prova de afinidade. O ganho em segundos é [nao verificado]. O aceite precisa dos três comandos completos pelo chamador de host, em série, com rc, duração e picos medidos por selo. `bin/recursos.sh:37–42`; `bin/suite_impacto_host.sh:13`, `:47–49`; `bin/tests/test_codex_n_vagas.sh:81–85`, `:411–424`; `bin/tests/test_censo_antes_da_vaga.sh:1087–1090`, `:179–181`, `:1824–1830`

## 13/12 00:03 · sessao 5c99dbeb4cd1 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: restringir D1, provar a ata legada pela entrada real do juiz e retirar a data civil da saída de HE | onde: app/ponto/motor_calculo_v2.py:2013

## 1. Caso G: 60 minutos, turno aberto

1. O DNA do G é **08:00 / 12:00 / 13:00 / 17:00**. O alinhamento põe **08:50** no `hi`, **15:00** no `hfi` e **16:00** no `hf`. A ida da pausa fica apagada. **19:00** passa do raio de 90 min do `hf` e a montagem a carrega como órfã da linha. A grade fornece essas lâmpadas e órfãs ao pareador. `app/ponto/tests/test_bateria_lavratura.py:1354`, `app/ponto/tests/test_bateria_lavratura.py:1378`, `app/escala/utils.py:650`, `app/escala/utils.py:1974`, `app/escala/utils.py:2031`
2. A linha que muda o fato é **`turnos.py:1947`**. Ela troca a volta `Ei` das 15:00 por `X`. O pareador absorve a batida como interna ao trecho **08:50–16:00** e deixa a entrada das **19:00** aberta. Com 08:50 agora como entrada do trecho fechado, passa a guarda da primeira batida. O único vão interior candidato, **15:00–16:00**, vira pausa posicional. O fecho é carimbado em `:1521` e o **550** sai em **`:697`**, pela conta **08:50–19:00 = 610 − 60**. `app/ponto/turnos.py:1295`, `app/ponto/turnos.py:1375`, `app/ponto/turnos.py:1463`, `app/ponto/turnos.py:656`, `app/ponto/turnos.py:660`, `app/ponto/turnos.py:1521`, `app/ponto/turnos.py:694`
3. **L-115** exige pausa fechada antes de promover a última marca a saída. Com o `Ei` preservado, o trecho fechado é **15:00–16:00**. A batida anterior de 08:50 impede o fecho posicional pela condição 2b e a entrada de 19:00 continua aberta. Resultado **60 min**, pausa descontada **0**, fecho posicional **não**. **L-087** manda ler `Ei` e `S` da ata e os instantes das batidas. **L-099** põe a divergência original do dado na lista do admin e atribui à estrutura a promoção indevida de 60 para 550. O enquadramento efetivo na lista Cadastro × Realidade fica `[nao verificado]`. As distâncias do G tampouco demonstram o gatilho das duas pontas acima de 180 min da L-084. `app/docs/LEIS.md:158`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:118`, `app/ponto/turnos.py:597`, `app/ponto/turnos.py:656`, `app/ponto/tests/test_bateria_lavratura.py:1394`

**Menor mudança:** restringir o `X` novo ao envelope com duas bordas, uma única marca interna e foto da ata sem sobra. Usar a sobra que a célula já fornece e as marcas que o laço já distinguiu em `_resto` e `_orfas`. Assim, uma batida de outro turno no lote não veta D1. No G, a quarta marca consta da linha. Nas duas fixtures D1, as três marcas são as duas bordas e a única luz interna. A ausência de foto em ata antiga não prova ausência de sobra. `app/ponto/turnos.py:1752`, `app/ponto/turnos.py:1847`, `app/ponto/turnos.py:1943`, `app/ponto/juiz_batida.py:240`, `app/escala/services/leitor_celula.py:207`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:25`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:65`

Com essa guarda, o **G volta a 60, aberto**. As duas fixtures D1 ficam fechadas com **722 min 08 s** e **722 min 54 s** no motor da fixture, que desliga a janela de HE e mede zero pausa batida. Com a pausa fixa de 60 min informada ao leitor de realizado, a conta por minuto desse leitor é **662** e **663**. O desconto da pausa pré-assinalada e a eventual indenização seguem o cadastro e a flag. Os números do motor da fixture não certificam a lavratura desse desconto. `app/ponto/tests/test_bateria_lavratura.py:1394`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:65`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:86`, `app/ponto/turnos.py:705`, `app/ponto/turnos.py:725`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82`

## 2. Caso 4b: 236 trabalhados, base diária de 146, ponta de 90

A L-115 fecha **16:00–17:30**. Só uma ponta do dia está a mais de 180 min do cadastro, **334** na entrada e **130** na saída, portanto a L-084 mantém a janela aplicável. Pela L-097 emendada, o segundo par dá **90 trabalhados, 0 recortados, base automática 0 encerrada às 16:00**, com uma ponta **90 min depois do marco de 15:20**, identificada pela batida das 17:30. O primeiro par dá **146 trabalhados e 146 de base**. O dia dá **236 trabalhados, 146 de base e zero HE automática**. A ocorrência acima do teto registra **90**, limitada à duração real do par. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:118`, `app/docs/LEIS.md:158`, `app/ponto/motor_calculo_v2.py:2008`, `app/ponto/motor_calculo_v2.py:2040`, `app/ponto/motor_calculo_v2.py:2066`, `app/ponto/tests/test_par_pelo_turno_p1.py:108`

**Os textos históricos divergem e a sequência resolve a divergência.** O bloqueio original e o item 7 de 24/11 às 08:15 excluíam a saída do trabalhado. O corte das 08:30 substitui esse item expressamente e manda contar **trecho ou par** pós-marco, em linha com o de 23/11 às 17:35 e com a emenda da L-097. NOTURNO-A explicita também a saída após meia-noite em turno que não cruza. Já o `!` da RAMO2 c2 limitava a intervenção e o DIFF aos cruzados, recebeu ampliação para a base e deixou o Partido fora daquele pouso. A c3 tem autorização separada para a cauda do turno que não cruza. O corte posterior manda conservar o comportamento da main no intermitente. O resultado do Comercial 4b tem resposta na lei vigente. `app/docs/PROMPTS.md:2843`, `app/docs/PROMPTS.md:2846`, `app/docs/PROMPTS.md:2868`, `app/docs/PROMPTS.md:2869`, `app/docs/PROMPTS.md:2928`, `app/docs/PROMPTS.md:3052`, `app/docs/PROMPTS.md:3065`, `app/docs/PROMPTS.md:3078`, `app/docs/PROMPTS.md:3087`, `app/docs/PROMPTS.md:3160`, `app/docs/LEIS.md:117`

- **Asserções antigas.** Em `test_bob_dia_pago_se_contradiz.py`, `:200` espera **146 trabalhados** e deve esperar **236**. `:202` espera **90 em `fora_janela`** e deve esperar **0**. A docstring em `:191` descreve a regra anterior. O **236** do juiz em `:201`, a propriedade em `:203` e as quatro leituras da ponta em `:228–231` continuam válidos. `test_par_pelo_turno_p1.py:108–135` já exige **236/0** e ponta **90** para as mesmas batidas. Outra asserção do **mesmo caso** que exija 146 trabalhados `[nao verificado]`. Os **166/101** do 4 vizinho, os **60/60** do controle c14 e os **210/20** do controle NOTURNO-A são de pares que **começam antes** do marco. São controles do alcance desta mudança, com a cauda diurna atribuída à c3. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:184`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:228`, `app/ponto/tests/test_par_pelo_turno_p1.py:108`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:166`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:348`, `x_brief_c15.md:32`
- **Publicação.** Motor e `DiaPago` levam **236 trabalhados**. O calculador lê os instantes efetivos e a base publicada. Espelho e PDF levam o realizado de **236** e a indicação de **90 depois de 15:20**. O calendário leva a mesma ponta, com a identidade da batida. O riscado exige recorte geométrico correspondente, que neste caso é **zero**. Gestão e leitura lavrada levam **90** com o estado da decisão. O export recebe a ponta e aplica a trava conforme decisão, limite e habilitação da empresa. A recusa registra ciência e deixa **0 pendente de decisão**. `app/ponto/services/dia_pago.py:205`, `app/ponto/calculador/alimentacao.py:98`, `app/ponto/calculador/alimentacao.py:178`, `app/ponto/services/espelho.py:788`, `app/ponto/services/espelho.py:813`, `app/relatorios/pdf_espelho.py:629`, `app/colaboradores/services/calendario.py:719`, `app/colaboradores/services/calendario.py:825`, `app/ponto/janela_he.py:233`, `app/ponto/janela_he.py:262`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/folha/porta_export.py:205`, `app/folha/porta_export.py:720`

## 3. Ata legada: 419 minutos

A guarda em **`motor_calculo_v2.py:763–767`** causa o 359. O teste chama `parear_turnos(batidas)` sem os papéis da ata e entrega o trio a `_periodos_pelo_marco`. O trecho **07:01–13:00**, de **359 min**, sobrepõe o envelope no mesmo dia e dispara o `continue`. A **13:59** fica órfã e a **14:59** fica aberta nesse trio. Com os papéis legados, as duas bordas e as duas luzes da pausa dão **07:01–14:59 = 478 − 59 = 419**. A perda é o trecho **13:59–14:59**, de **60 min**. O par vizinho **01:00–03:00**, de **120 min**, fica separado. `app/ponto/motor_calculo_v2.py:763`, `app/ponto/tests/test_atela_pergunta_sem_par.py:681`, `app/ponto/tests/test_atela_pergunta_sem_par.py:708`, `app/ponto/tests/dia_batida_c1_apoio.py:162`, `app/ponto/adaptador_motor.py:72`, `app/ponto/juiz_batida.py:317`, `app/ponto/juiz_batida.py:380`

A L-087 foi escrita para essa sequência. A ata é legível por posição e hora contra o DNA, incluindo a saída com tipo legado invertido. R2b e V6 preservam a pausa provada pelas duas luzes. A menor mudança comprovável é **alimentar a ata ao juiz no teste pela entrada real**, mantendo o gabarito **419** e a guarda D2. A cópia já fornece esses papéis tanto em `turnos_via_autoridade` quanto em `_turnos_do_juiz`. O mapa dá **E, Xi, Xi, S**. Inserir o envelope só em `_periodos_pelo_marco` ainda o sujeitaria à recusa mensal se o par faltasse no mapa julgado. A perda de 60 pela entrada normal em produção fica `[nao verificado]`. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:121`, `app/docs/PROMPTS.md:193`, `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:1948`, `app/ponto/motor_calculo_v2.py:584`, `app/ponto/motor_calculo_v2.py:1051`, `app/ponto/motor_calculo_v2.py:2740`

**O fato que separa D2:** no noturno da fixture de col868, há **três luzes para quatro batidas**, com a volta órfã. A guarda anterior à sobreposição já preserva os dois pares **503 min 01 s + 133 min 44 s = 636,75 min**, fora os **56 min 36 s** de pausa. A legada tem **quatro luzes para as quatro marcas** e o fragmento veio da entrada que omitiu esses papéis. O teste sintético de D2 prova uma condição distinta: conservar o par do mesmo dia com sua própria pausa, **360 − 15 = 345**, e deixar passar a candidata da ata de **480 min líquidos** quando o par sobreposto pertence a outro dia. A fixture intermitente conserva **644,45 min** com o trecho comum uma vez. Instantes, papéis e totais de produção de col975 e col841 `[nao verificado]`. `app/ponto/motor_calculo_v2.py:755`, `app/ponto/motor_calculo_v2.py:763`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:94`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:111`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:205`

## 4. Dia julgado e catracas

**O dia já chega como `j.dia`.** O mensal encontra o par no mapa do juiz, passa o `data_jornada` resolvido e também o guarda por entrada crua localizada. `_janela_do_dia` lê o argumento ou esse mapa e ancora `j.marco_saida` nesse dia, com o deslocamento do turno que cruza. O 12x36, o Partido e o Comercial repassam `dia_jornada`. O Plantão delega ao 12x36, o 12x36 com escala repassa ao `super`, e Intermitente e Partido Noturno herdam a implementação. A folga-feriado C9 passa `dia`, e o crédito de trecho encerrado em turno aberto passa `_d_a`. Na chamada direta vale o argumento ou o mapa já alimentado. Sem ambos, a janela devolve `None`, sem classificar ponta contra marco. No mensal, par sem dia recebe a anomalia **“Par sem dia julgado”** e fica fora da apuração. `app/ponto/motor_calculo_v2.py:1668`, `app/ponto/motor_calculo_v2.py:1832`, `app/ponto/motor_calculo_v2.py:1856`, `app/ponto/motor_calculo_v2.py:1892`, `app/ponto/motor_calculo_v2.py:2740`, `app/ponto/motor_calculo_v2.py:2843`, `app/ponto/motor_calculo_v2.py:2855`, `app/ponto/motor_calculo_v2.py:2944`, `app/ponto/motor_calculo_v2.py:3169`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/motor_calculo_v2.py:3635`, `app/ponto/motor_calculo_v2.py:3950`, `app/ponto/motor_calculo_v2.py:3964`, `app/docs/CORTES.md:654`, `app/docs/PROMPTS.md:3699`

Para D3, a pergunta é **se a entrada ocorreu no marco efetivo de saída ou depois dele**. No ramo de saída ativa e sem autorização, basta **`marco <= entrada`**. O marco já incorpora o dia julgado e a extra declarada. O par carrega esse mesmo dia para os leitores de trabalho, base e ponta. A igualdade de datas civis em `:2013` é dispensável. O anexo relata **54 contra 53** na catraca e duas ocorrências no selo por sítio. O RED estrutural deve matar a reinserção dos dois `.date()`. `app/ponto/motor_calculo_v2.py:1990`, `app/ponto/motor_calculo_v2.py:2002`, `app/ponto/motor_calculo_v2.py:2013`, `app/ponto/motor_calculo_v2.py:2040`, `app/ponto/janela_he.py:191`, `app/core/tests/test_medida_turno_do_par.py:137`, `app/core/tests/test_medida_turno_do_par.py:509`, `app/ponto/tests/test_contract_no_batida_date.py:472`

**Há um segundo ponto para o par inteiro que sai após meia-noite.** O helper já preserva o trabalho nessa situação, mas retorna `fora=0` antes de fornecer a classificação. O motor sai em `:2005` com a base cheia. Assim, remover os `.date()` resolve a catraca e preserva os **236** do 4b, mas sozinho deixa incompleto o caso **23:40–00:20**, marco **23:30**. Para completar esse caso, usar o mesmo corte efetivo do helper para entregar a classificação quando o par inteiro começa após o marco, inclusive na virada. O RED é **40 trabalhados, 40 noturnos de relógio, base 0 e uma ponta de 40** no dia julgado. A cauda de par que começou antes pertence ao alcance próprio da RAMO2 c3 e dos cortes NOTURNO-A. `app/ponto/janela_he.py:182`, `app/ponto/janela_he.py:191`, `app/ponto/motor_calculo_v2.py:2005`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:339`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:350`, `app/docs/PROMPTS.md:2869`, `app/docs/PROMPTS.md:2928`, `app/docs/PROMPTS.md:3065`

## 5. Leitores, REDs e relação com a c15

| Mudança | Leitores e controles | RED e mutante |
|---|---|---|
| Restringir o `X` de D1 | Mapa lido pelo juiz de turno, motor, fechamento e grade da lavra. Preservar o col736 com uma perna apagada e outra marca interna, o A com **550** e o C6 com última entrada solta aberto. Com pausa provada, C6b/C6c fecham em **660**. `app/ponto/turnos.py:2020`, `app/ponto/motor_calculo_v2.py:590`, `app/ponto/motor_calculo_v2.py:1075`, `app/ponto/services/fechamento.py:405`, `app/escala/utils.py:2039`, `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:459`, `app/ponto/tests/test_bateria_lavratura.py:1385`, `app/ponto/tests/test_o280_bateria_da_lei.py:3139` | **60, aberto, duas lavras iguais** mata o `X` incondicional, que dá **550**. As fixtures **722:08 / 722:54** matam a reversão integral de D1. G fecha às 16:00 antes do marco de 17:00, então seu trecho creditado fornece **0 ponta de saída** à c15. `app/ponto/tests/test_bateria_lavratura.py:1466`, `app/ponto/tests/test_bateria_lavratura.py:1496`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:65`, `app/ponto/motor_calculo_v2.py:2944`, `x_brief_c15.md:30` |
| Alimentar a ata legada antes de parear | A porta é usada por 12x36, Comercial e Plantão, e pelo Partido com a troca pela ata desabilitada. Preservar os **636,75** do noturno, o controle de mesmo/outro dia, o selo invertido e os **240** válidos com o par de 20 s ainda em pendência. `app/ponto/motor_calculo_v2.py:649`, `app/ponto/motor_calculo_v2.py:3157`, `app/ponto/motor_calculo_v2.py:3316`, `app/ponto/motor_calculo_v2.py:3624`, `app/ponto/motor_calculo_v2.py:3948`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:94`, `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104`, `app/ponto/tests/test_par_pelo_turno_p1.py:454` | **419 líquidos, 59 de pausa e 120 do vizinho** mata a supressão dos papéis na entrada do juiz. **345** com a pausa própria mata a retirada indiscriminada da guarda D2. A c15 publica a jusante dos pares já julgados. `app/ponto/tests/test_atela_pergunta_sem_par.py:713`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:111`, `app/ponto/motor_calculo_v2.py:2932`, `x_brief_c15.md:30` |
| Preservar o pós-marco e retirar a data civil | Exercitar os quatro valores sem pedir base e os cinco com base. Controles: cruzado **750 trabalhados / 720 base / 570 noturnos / 0 recorte**, Intermitente avulso com marcos **720/540/30**, e L-084 de uma ponta **267 trabalhados / 184,32 fora**. Preservar também o C9 e os leitores de base e ponta descritos acima. `app/ponto/tests/test_par_pelo_turno_he_c14.py:139`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:174`, `app/ponto/tests/test_par_pelo_turno_he_c14.py:183`, `app/ponto/tests/test_ramo2b_motor_reds.py:73`, `app/ponto/motor_calculo_v2.py:2046` | **236/146/90** mata tanto a volta ao corte de 90 trabalhados quanto o mutante que deixa os 90 vazarem à base. **40/0/40** na virada mata a saída precoce que preserva trabalho e perde a ponta. B-I28 exige o dia julgado original, base **0** e ponta **11** no segundo par. A correção restrita é compatível com o desenho da c15, que reserva a cauda iniciada antes do marco à c3 e mantém 90 no arredondamento. `app/ponto/tests/test_par_pelo_turno_p1.py:108`, `app/ponto/tests/test_o280_bateria_da_lei.py:4922`, `app/ponto/janela_he.py:182`, `x_brief_c15.md:29`, `x_brief_c15.md:32` |

## 6. Onde a lei termina

- **Ata parcial sem foto confiável de sobras.** L-020 congela o DNA. L-087 identifica papéis e instantes. L-115 limita a saída posicional depois de pausa fechada. L-031/L-032 regem desconto e indenização. L-099 exige coerência e atribui o dono. R2b/V6 confirmam a pausa de duas pontas. Nenhuma dessas regras transforma uma foto ausente ou defasada em prova de que a luz interna era a única marca. O G montado e as duas fixtures D1 têm dados para distingui-los. Alcance em atas históricas incompletas `[nao verificado]`. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:158`, `app/docs/PROMPTS.md:193`, `app/docs/PROMPTS.md:2852`, `app/escala/services/leitor_celula.py:207`
- **Conflito genuíno após alimentar a mesma ata.** L-087 e R2b respondem ao caso dos 419, em que faltou alimentação. L-085 decide o dia. L-102/L-103 tratam ausência de par e o corte A-TELA trata o furo e sua pergunta. L-099 e o juiz único exigem que a cura vá à origem. Esses textos não elegem vencedor por mera sobreposição entre dois julgamentos válidos e contraditórios já alimentados. Tal conflito nos dias de D2 em produção `[nao verificado]`. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:130`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:650`, `app/docs/PROMPTS.md:193`, `CLAUDE.md:11`, `CLAUDE.md:191`

A leitura foi sem escrita. Uma janela de subagente abriu **172 linhas** de `turnos.py` sem aviso prévio, fora da dieta pedida. Execução dos REDs e mutantes propostos, aplicação conjunta com a c15 e efeito em produção `[nao verificado]`. `app/docs/PROMPTS.md:3802`

## 13/12 00:02 · sessao 1b3d0cbfcd37 · - · - · origem=Ronald (tmux)

**4b dá 236 min trabalhados, base diária de HE 146 min e uma ponta pendente de 90 min.** A L-115 fecha a saída posicional às 17:30. A L-084 conserva a janela porque só a entrada fica a mais de 180 min do marco. O primeiro par conta 146 min. O segundo, 16:00–17:30, conta inteiro no trabalho, com base zero encerrada às 16:00 e HE automática zero. A ponta é de 90 min, a duração do par. Os 130 min entre o marco e a batida incluem 40 min sem trabalho. O teto ainda acusa Cadastro × Realidade. `app/docs/LEIS.md:117–118,158` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191–203` · `app/ponto/motor_calculo_v2.py:2002–2014,2040–2063,306–310` · `app/ponto/tests/test_par_pelo_turno_p1.py:108–135`

A redação de setembro excluía a saída do trabalhado. O texto de 24/11 às 08:15 ainda dizia que o par pós-marco ficava fora, mas a versão das 08:30 o substituiu por inteiro. A decisão de 23/11 às 17:35, sua reafirmação de 24/11 e a emenda de 25/11 concordam que trecho ou par após o marco entra em trabalho e no recorte de noturno, com a HE classificada separadamente. O corte da madrugada de turno que não cruza aplica a mesma lei. Os avais de 26/11 distinguem escopo da c2, de sua base e do Partido, e a c3 nomeia expressamente a cauda do turno que não cruza. A emenda de feriado e a leitura das decisões de HE têm outras premissas. `app/docs/PROMPTS.md:32,2841–2846,2868–2869,2928,3052,3065,3078,3087,3176,3303,3699,3717` · `app/docs/LEIS.md:117`

- **Asserções antigas do 4b.** No `test_bob`, trocar 146 por 236 na linha 200 e 90 por zero em `fora_janela` na linha 202, além da explicação das linhas 191–196. O 236 do juiz, a identidade `trabalhado + recorte = realizado` e as quatro asserções da ponta de 90 permanecem. O outro teste localizado com as mesmas batidas já exige 236 trabalhados, zero de recorte e ponta 90. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:119–125,191–203,225–231` · `app/ponto/tests/test_par_pelo_turno_p1.py:108–135`
- **Controles da cauda iniciada antes do marco.** O próprio Bob mantém 166/101 e um achado separado de pausa no juiz, 207. A c14 mantém 60/60, a c2 mantém 720/30 sem decisão ou recusado, e a primeira fatia NOTURNO-A mantém 210/20 no próprio dia. Esses números são controles de alcance da intervenção. A c3 é a fatia escrita para generalizar a preservação em turno que não cruza. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:180–189` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:166–172` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:90–98` · `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:323–329,348–351` · `app/docs/PROMPTS.md:3065`
- **Leitores.** DiaPago, espelho, PDF e app leem 236 min de trabalho no dia lavrado. Espelho, PDF e calendário publicam a mesma ponta de 90, com batida 17:30 e marco 15:20. O recorte geométrico é zero, por isso espelho e calendário exibem o aviso sem riscar a batida como tempo retirado do trabalho. Gestão, ponta pequena e porta do export leem os mesmos 90. A trava física depende do limite, da ausência de decisão e da flag de exportação. A fixture conserva o padrão de 15 min para decisão e a trava desligada. `app/ponto/services/dia_pago.py:205–214` · `app/ponto/services/espelho.py:415–424,788–802,813–835` · `app/relatorios/pdf_espelho.py:598–599,629–643` · `app/api/views.py:1489–1490,1507–1511` · `app/colaboradores/services/calendario.py:719–734,825` · `app/ponto/janela_he.py:233–266` · `app/ponto/services/he_pendente_lavrado.py:71,88–108` · `app/folha/porta_export.py:181–217,721–728` · `app/colaboradores/models.py:82–89,113–116` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:54–55,88–91`

**A igualdade civil é dispensável.** A janela já recebe `j.dia`, a mesma resposta que ancora `j.marco_saida`. A menor preservação do par inteiro usa `marco <= entrada` com o marco efetivo devolvido pelo helper, incluindo a extra declarada. Para reproduzir apenas a pergunta antiga, o limite superior seria a meia-noite ancorada no dia do juiz (`+1` quando não cruza, `+2` quando cruza), comparada como instante. Essa condição não vem da L-097. Sem dia julgado, o caminho mensal registra a anomalia e o avulso fica sem julgamento de janela. `app/ponto/motor_calculo_v2.py:1832–1834,1854–1856,1892–1894,1992–2018,2740–2750` · `app/ponto/janela_he.py:41–61,85–99,191–199` · `app/docs/LEIS.md:117,119` · `app/docs/PROMPTS.md:3699`

Há um controle adicional obrigatório se a correção prometer todos os pares inteiros pós-marco. O helper puro já devolve `fora=0` ao passar da meia-noite de turno que não cruza. O motor sai cedo e deixa base cheia. No par 23:40–00:20 após o marco 23:30, o teste cobre 40 de trabalho e 40 de noturno, mas falta exigir base zero e ponta 40. Só retirar `.date()` não atinge esse retorno anterior. O cruzado B-I28 prova que 11 trabalhados e ponta 11, com base zero, continuam pertencendo ao mesmo D julgado. `app/ponto/janela_he.py:182–199` · `app/ponto/motor_calculo_v2.py:2002–2018` · `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:329,338–360,415–436,450–451` · `app/ponto/tests/test_o280_bateria_da_lei.py:4922–4939`

O RED exato de 4b deve cobrar trabalho 236, recorte zero, base do segundo par zero, HE50/100 zero e ponta única 90. Retirar a preservação devolve 146/90. Usar a batida como fim da base devolve base 90 e elimina a ponta. Generalizar para par iniciado antes do marco derruba o controle c14 de 60 trabalhados/60 recortados, que passaria a 120 trabalhados com base 60. O brief c15 reserva esse último caso para a c3 e atua nos escritores/leitores de pontas, como arredondamento e transporte de trechos fechados do turno aberto. A compatibilidade é com o brief fornecido, e o diff efetivo da c15 fica `[nao verificado]`. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:191–203,225–231` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:139–172` · `app/ponto/motor_calculo_v2.py:2039–2063` · `x_brief_c15.md:29–33`

## 13/12 00:02 · sessao 8d914853aa4c · - · - · origem=Ronald (tmux)

**G deve conservar 60 min, aberto.** O DNA é 08:00–17:00, com pausa 12:00–13:00. A montagem dá `hi=08:50`, `hfi=15:00`, `hf=16:00` e publica 19:00 como órfã da célula, pois a batida está além de `hf+90 min`. Essa ata é entregue ao juiz antes de apurar o realizado. `app/ponto/tests/test_bateria_lavratura.py:1354–1356,1378–1379` · `app/escala/utils.py:650–675,1956–1979,2031–2042,2180–2195`.

A regressão nasce em `app/ponto/turnos.py:1947`: substitui `Ei` de 15:00 por `X`. A batida é absorvida como interna e 16:00 fecha o turno iniciado às 08:50, com 19:00 ainda aberto. Assim a entrada do par fechado passa indevidamente pela condição 2b. O único vão interior candidato, 15:00–16:00, é aceito como pausa, 19:00 é carimbada como fecho posicional e a linha 697 devolve `610−60=550`, fechado. Conservado o `Ei`, 15:00 abre o par fechado por 16:00, a batida anterior de 08:50 faz a condição 2b recusar e o laço soma apenas 60, com o dia aberto. `app/ponto/turnos.py:656–667,692–706,879–881,1296–1297,1369–1374,1399–1416,1463–1469,1521,1947`.

**Mudança mínima:** limitar a conversão para `X` à figura completa de duas bordas acesas e uma única marca interna, sem sobra publicada pela própria ata. O discriminante direto de G é a quarta batida registrada como órfã, que já chega em `r['orfas']`. Não é preciso procurar outra batida no lote ou derivar outra data. O caso de ata histórica sem a lista, ou com a lista anterior à quarta marca, não ganha prova de completude com a guarda [nao verificado]. `app/ponto/juiz_batida.py:242–245` · `app/ponto/turnos.py:1820–1825,1847–1864,1942–1950` · `app/escala/utils.py:1974,2039`.

O caso G fica **60 aberto**. As duas fixtures de D1 continuam fechadas, com **722 min 08 s** e **722 min 54 s** no motor, com pausa batida descontada zero e janela de HE desativada na fixture. O leitor de realizado com janela de pausa fixa declarada trunca as pontas por minuto e desconta 60 min, dando respectivamente **662** e **663**, por leitura estática. O caso A, com as quatro batidas de G e o DNA 08:00/14:00/15:00/16:00, continua **550 fechado** com pausa de 60. O controle col736 preserva o par fechado 08:49–16:46 e sua quarta batida de pausa. `app/ponto/tests/test_par_pelo_turno_he_c14.py:65–90` · `app/ponto/turnos.py:705–736` · `app/ponto/tests/test_bateria_lavratura.py:1360–1363,1385–1396` · `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:439–476`.

A L-115 exige pausa fechada para promover a última batida e conserva a última E solta quando falta a prova. A L-087 dá os papéis pela ata/DNA e os instantes pela batida. A L-099 exige que realizado e lavra sejam coerentes e idempotentes, com defeitos de dados tratados pelo admin. L-084 conserva o limiar das duas pontas e não demonstra entrada automática de G na lista Cadastro × Realidade. O corte R2b só declara o par de pausa com os dois marcos acesos. Essas leis resolvem as fixtures, sem determinar o predicado completo para toda ata histórica com a foto de sobras ausente. `app/docs/LEIS.md:118,121,124,158` · `app/docs/PROMPTS.md:191–193,1116`.

Os REDs de G são **60** na autoridade e nas duas lavras, e **aberto**. A atribuição irrestrita de `X` retorna a **550**. Remover só a guarda 2b permite **180** no caminho 15:00–19:00 menos 60 de pausa. O mutante de remoção integral de D1 perde o par único e os **722,13/722,90** das fixtures. Leem o mapa o histórico, a porta de turno, o motor e o fechamento. A grade publica o valor do juiz na ata e o espelho lê o realizado. A c15 D2 opera a publicação das pontas de trechos fechados de turno aberto, que é posterior a esta decisão de pareamento. O trecho fechado de G termina às 16:00, antes de `hf=17:00`, portanto a cura não cria ponta de saída. `app/ponto/tests/test_bateria_lavratura.py:1416–1434,1466–1468,1492–1511` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:79–90` · `app/ponto/turnos.py:2020,2435` · `app/ponto/motor_calculo_v2.py:590,1075` · `app/ponto/services/fechamento.py:405` · `app/escala/utils.py:2180–2195` · `app/ponto/services/cartorio.py:779–783` · `app/ponto/services/espelho.py:276–278` · `x_brief_c15.md:26`.

## 13/12 00:01 · sessao 6021548370cc · - · - · origem=Ronald (tmux)

A guarda em `app/ponto/motor_calculo_v2.py:763–767` produz os **359 min**. O teste entrega ao juiz de turno as batidas sem os papéis da ata. O adaptador conserva 07:01–13:00 como fechado, 13:59 como órfã e 14:59 como aberta. A primeira faixa sobrepõe o envelope da ata e aciona a guarda. O trecho 13:59–14:59 perde **60 min**. `app/ponto/tests/test_atela_pergunta_sem_par.py:681–720` · `app/ponto/tests/dia_batida_c1_apoio.py:132–165` · `app/ponto/turnos.py:1375–1380`, `:1415–1468` · `app/ponto/adaptador_motor.py:62–84`

A L-087 foi escrita para essa sequência. A ata legada tem hora e posição alinhadas ao DNA, duas bordas e pausa batida completa, apesar da divergência no tipo nominal da lâmpada de saída. O juiz da ata confirma 07:01–14:59 e 13:00–13:59, portanto **478 − 59 = 419 min**. O par vizinho soma **120 min** e permanece distinto, totalizando **539 min no trio**. L-020 fixa o DNA e R2b/V6 preservam a pausa declarada. A L-085 resolve o dia julgado. L-102/L-103 tratam a ausência total de par. O corte de A-TELA regula a pergunta e o estado do furo. `app/docs/LEIS.md:71`, `:119`, `:121`, `:130–131` · `app/docs/PROMPTS.md:193`, `:2852` · `app/docs/CORTES.md:650` · `app/ponto/juiz_batida.py:109–121`, `:317–353`, `:380–393` · `app/ponto/tests/test_atela_pergunta_sem_par.py:698–720`

A mudança mínima comprovável é alimentar o teste pela mesma porta real que já fornece os papéis canônicos ao juiz, preservando o gabarito de 419 e a guarda D2. A produção monta o mapa em `turnos_via_autoridade` e também em `_turnos_do_juiz`. Na fixture, as quatro marcas se resolvem em E, Xi, Xi, S, independentemente dos dois tipos invertidos. Autorizar a substituição apenas em `_periodos_pelo_marco` deixaria o par recomposto sujeito à recusa mensal por falta de dia julgado. O mutante que suprime o mapa de papéis volta a produzir **359** no teste de composição. Execução do mutante e comportamento em produção `[nao verificado]`. `app/ponto/motor_calculo_v2.py:584–596`, `:1051–1076`, `:2740–2750` · `app/ponto/turnos.py:1295–1305`, `:1744–1761`, `:1798–1825`, `:1948–1950`

O noturno c14 tem **três luzes e uma volta órfã**, enquanto a legada tem quatro luzes para quatro marcas. A guarda anterior de cobertura já conserva os dois pares noturnos de **503:01 + 133:44 = 636,75 min**, com **56:36** de pausa fora do trabalhado. O teste sintético que mata a retirada da guarda D2 é o par sobreposto **07:00–13:00** do mesmo dia, com a pausa própria de 15 min, **345 líquidos**. Se o par é de outro dia, o teste preserva os dois objetos e a ata candidata contém **480 min líquidos**. Preservar também o selo de inversão com mapa vazio, **419 min**, e o caso degenerado de 20 s, **240 min** no trecho válido com pendência de dia para o degenerado. Totais de col975/col841 em produção `[nao verificado]`. A fixture intermitente do col975 valida **644,45 min** sem duplicar o trecho comum. `app/ponto/motor_calculo_v2.py:755–785` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:94–137`, `:205–215` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:88–118` · `app/ponto/tests/test_par_pelo_turno_p1.py:454–481`

A porta de alimentação tem como leitores 12x36, Intermitente por herança, Partido, Comercial e Plantão. O Partido usa essa porta com a troca pela ata desativada. A c15 trabalha a publicação a jusante do crédito de trechos fechados de turno aberto, em `_pares_a`, e não disputa o trecho da alimentação. Compatibilidade de patches `[nao verificado]`. `app/ponto/motor_calculo_v2.py:649–660`, `:2932–2950`, `:3157`, `:3302`, `:3316`, `:3624`, `:3948`, `:3982`.

## 12/12 23:58 · sessao 9004cbf3846a · TIPOESCALA-SEM-TRILHA · leitura · origem=Code

RESUMO: achado | proximo: medir colabs e dias na fonte e conferir o pouso da clonagem c19 antes de abrir | onde: app/docs/BACKLOG.md:870

Li a árvore entregue para `07659dc8a1e28b35f52f50ba4f314a3a8640c048`. O diretório veio sem `.git`, então a correspondência da árvore com o commit fica **[nao verificado]**. A leitura foi somente leitura. Duas janelas iniciais excederam ~120 linhas. `app/escala/services/cadastro_tipo.py:1`, `app/escala/services/cadastro_tipo.py:334`

## 1–2. Portas, trilha e o que sobra

| Porta | O que grava e o que dá para reconstituir |
|---|---|
| **Wizard, criar** → `salvar_tipo` | Persiste o cadastro, sem autor, instante de criação, foto do ato ou motivo. A linha atual permite ler os valores que sobreviveram e o pai, se houver. O access log pode identificar a chamada de criação, cujo caminho nem contém o ID novo. `app/escala/views_wizard.py:95`, `app/escala/services/cadastro_tipo.py:147`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/models.py:47`, `app/escala/models.py:147`, `app/escala/urls.py:26` |
| **Wizard, editar** → `salvar_tipo` | Sobrescreve o cadastro sem trilha própria. O histórico de vínculo identifica **quem usava o tipo**, e a célula pode mostrar **o desenho que chegou ao dia**. A regeneração pode gravar em `core_logauditoria` por PK do **vínculo**, com instante, janela, quantidade e a descrição técnica `salvar_tipo te=<id>`. A célula reescrita conserva o DNA atual, o imediatamente anterior, o último instante e o contador. Isso recupera parte dos horários e do efeito no dia, sem recuperar o cadastro inteiro, a sequência de edições ou a justificativa humana. Uma edição sem mudança de célula pode deixar zero linhas de regeneração. `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:334`, `app/ponto/portas/celula.py:344`, `app/ponto/portas/celula.py:427`, `app/escala/models.py:1717`, `app/ponto/management/commands/gerar_celulas.py:104` |
| **Catálogo, copiar** → `copiar_tipo` | Cria outro tipo sem registrar autor, instante, motivo, foto da origem ou ID da origem. `template_pai` aponta para o **mesmo pai** da origem. O nome com `(copia)` e a URL com o ID de origem são indícios. O access log sozinho deixa o ID da cópia em aberto. `app/escala/views.py:143`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/urls.py:34`, `app/gunicorn.conf.py:48` |
| **Catálogo, excluir** → `excluir_tipo` | Apaga sem linha própria. Perdem-se a foto do tipo, seus blocos e o motivo da exclusão. O access log pode dar o ID solicitado, a identidade da requisição e o horário. O status HTTP sozinho é insuficiente para distinguir exclusão de recusa. `app/escala/views.py:158`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/models.py:1524`, `app/gunicorn.conf.py:48` |
| **Django Admin, criar e editar**, inclusive editar `tipo_base` | `TipoEscalaAdmin.save_model` chama `salvar_tipo_no_admin`. O Django grava em `django_admin_log` usuário, instante, ID, representação do objeto e ato. Na edição, a mensagem traz os **nomes** dos campos alterados, sem seus valores anterior e posterior nem motivo do operador. O serviço também pode deixar rastros de células futuras, pela mesma trilha de vínculo. No SaaS, `django.contrib.admin` é compartilhado e `escala` é do tenant. A atribuição de linhas reais do log nativo ao tenant fica **[nao verificado]**. `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:376`, `app/config/settings/saas.py:22`, `app/requirements.txt:13`. [Django 5.2.14, options.py:1755](https://github.com/django/django/blob/5.2.14/django/contrib/admin/options.py#L1755), [utils.py:510](https://github.com/django/django/blob/5.2.14/django/contrib/admin/utils.py#L510), [models.py:99](https://github.com/django/django/blob/5.2.14/django/contrib/admin/models.py#L99) |
| **Django Admin, excluir individualmente ou em lote** | O Admin herda as duas exclusões do Django e grava `LogEntry` de exclusão. Sobram usuário, instante, ID e o texto de representação anterior. Faltam a foto completa, os blocos e o motivo. Os dois caminhos herdam a proteção das relações. `app/escala/admin.py:7`, `app/escala/models.py:874`, `app/requirements.txt:13`. [Django 5.2.14, exclusão individual, options.py:2076](https://github.com/django/django/blob/5.2.14/django/contrib/admin/options.py#L2076), [exclusão em lote, actions.py](https://github.com/django/django/blob/5.2.14/django/contrib/admin/actions.py), [modelo do log, models.py:99](https://github.com/django/django/blob/5.2.14/django/contrib/admin/models.py#L99) |
| **Chamado LIMBO-FOLGAS, aceitar folga fixa** → `salvar_tipo` | **Já tem trilha do ato** em `core_logauditoria`, modelo `TipoEscala`. Grava usuário, instante, folga fixa antes/depois e o chamado que motivou o ato. Também acrescenta nota ao fio dos chamados que reconciliou. Lacuna: a auditoria roda depois de `salvar_tipo` e em best-effort. Se a auditoria falhar, a mudança do tipo pode ficar gravada. `app/chamados/views.py:432`, `app/chamados/services/limbo_folgas.py:74`, `app/core/auditoria.py:8`, `app/core/models.py:295` |
| **`diff_reclassificar_partido`** → `reclassificar_base` | A porta registra em `logger.info` o ID, a base antes/depois, motivo e ator opcional. O comando omite o ator e usa o texto “ensaio … (rollback)” inclusive no caminho `--aplicar`. O `INFO` fica abaixo do limiar configurado para esse logger no SaaS. O ensaio reverte a alteração. No apply, `--antes` preserva o plano ID/de/para e a foto dos fechamentos em arquivo. `--json` pode preservar o comparativo. Esses arquivos recuperam os valores se estiverem disponíveis. A retenção e autoria de execuções reais ficam **[nao verificado]**. `app/escala/services/cadastro_tipo.py:118`, `app/ponto/management/commands/diff_reclassificar_partido.py:125`, `app/ponto/management/commands/diff_reclassificar_partido.py:183`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/ponto/management/commands/diff_reclassificar_partido.py:274`, `app/ponto/management/commands/diff_reclassificar_partido.py:353`, `app/config/settings/saas.py:183` |
| **`ajustar_escalas_auto --apply`** → `derivar_template` → `derivar_tipo` | A derivação isolada grava tipo e blocos sem evento próprio. Pelo comando, o ato inteiro está numa transação e deixa trilha indireta em `colaboradores_historicovinculo`. Sobram instante, códigos antigo/novo, vigência, IDs de vínculos, evidência e aval no texto de até 400 caracteres. O comando passa `autor=None`, então falta o operador. Vínculos e DNA ajudam a recuperar o desenho aplicado ao dia. Falta a foto completa do tipo no ato. `--desfazer` mexe na linha do tempo do vínculo, sem apagar o tipo derivado. `app/escala/services/cadastro_tipo.py:425`, `app/escala/services/escala_auto_executor.py:87`, `app/escala/services/escala_auto_executor.py:118`, `app/escala/management/commands/ajustar_escalas_auto.py:95`, `app/colaboradores/services/historico_vinculo.py:7`, `app/colaboradores/services/vinculo.py:1129` |

O censo encontrou as escritas operacionais do cadastro em `cadastro_tipo.py`, com a exceção das exclusões herdadas do Admin. O selo existente declara a porta e verifica escritas fora dela. O preview instancia em memória. Os sinais de escala observam `EscalaColaborador`, e os sinais conferidos de ponto e core tratam outros fatos. Nenhum `post_save`, `pre_delete` ou `post_delete` de `TipoEscala` apareceu na árvore lida. O `ContextoDaTrilhaMiddleware` fornece contexto a quem chama o escritor. O cron declara expressamente que nenhum agendamento chama `ajustar_escalas_auto`. Execuções externas ou em shell de produção ficam **[nao verificado]**. `app/core/portas.py:477`, `app/escala/tests/test_chokepoint_escala_gate.py:53`, `app/escala/services/cadastro_tipo.py:420`, `app/escala/signals.py:18`, `app/ponto/signals.py:84`, `app/core/signals.py:14`, `app/core/middleware.py:57`, `app/config/crons.py:1284`

O access log persistido dá horário da linha, método, caminho, status, IP e `colab=<id>` ou `u<id>` para identidade reconhecida. O comando de rotação guarda sete dias. Payload, motivo, fotos e confirmação de commit ficam fora desse registro. Para as bordas do catálogo, esse é o limite da reconstituição pelo acesso. `app/core/middleware.py:112`, `app/core/middleware.py:150`, `app/gunicorn.conf.py:48`, `app/gunicorn.conf.py:85`, `app/core/management/commands/rotacionar_access_log.py:31`, `app/escala/views.py:152`

## 3. Exclusão com vínculo passado ou vigente

**Enquanto existir qualquer `EscalaColaborador` apontando para o tipo, a exclusão é impedida.** A tela conta `ativa=True` e `ativa=False` separadamente e devolve a recusa. O ORM aplica `PROTECT` à FK sem condição de data ou estado, inclusive no Admin e no serviço direto. Filho e ordem de substituição com esse tipo também têm `PROTECT`. A tela ainda barra raiz e tipo não editável. Essas duas restrições são da tela, pois o Admin herda permissões e o serviço direto chama `delete()`. Batida tem `SET_NULL` e bloco tem `CASCADE`. `app/escala/views.py:158`, `app/escala/models.py:147`, `app/escala/models.py:874`, `app/escala/models.py:1524`, `app/ponto/models.py:32`, `app/ponto/models.py:1110`, `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:415`

## 4. Escritor da casa

**`core.observ.evento`**, em `core_logauditoria`. Já aceita ação, modelo, PK, descrição com motivo, JSON antes/depois, usuário, IP e instante automático. A requisição fornece usuário e IP. Um `manage.py` fornece `sistema:<comando>`, inclusive por `tenant_command`. `estrito=True` deixa a falha subir e permite reverter o cadastro junto com a trilha na transação da porta. **A API e a tabela atendem o caso sem mudança.** A porta ainda precisa fornecer motivo e fotos serializáveis. Em particular, `registrar_log` é um adaptador best-effort. `app/core/observ.py:22`, `app/core/observ.py:94`, `app/core/observ.py:120`, `app/core/models.py:285`, `app/core/auditoria.py:8`

Já usam esse escritor a aplicação de convenção, pautas, a lavra da célula e, pelo adaptador, o próprio LIMBO-FOLGAS. `HistoricoVinculo` serve à linha do tempo por colaborador. O histórico nativo do Admin serve aos atos daquela interface. `app/core/services/aplicacao_convencao.py:89`, `app/pautas/services.py:403`, `app/ponto/portas/celula.py:1247`, `app/chamados/services/limbo_folgas.py:95`, `app/colaboradores/services/historico_vinculo.py:7`, `app/escala/admin.py:7`

## 5. Entrada de obra

- **Já faz? Parcialmente.** A edição do LIMBO tem os quatro elementos, com a lacuna de atomicidade. As demais evidências demonstram atos ou efeitos específicos. Criar, copiar e excluir pelo catálogo ainda carecem de trilha do próprio tipo. `app/chamados/services/limbo_folgas.py:92`, `app/core/auditoria.py:8`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:391`
- **Quanto afeta?** O BACKLOG registra **359 templates, 175 sem uso e 113 de uma pessoa** em 16/11. São números de estoque, sem contagem de atos ou dias por porta. O RELATO também registra **21 vínculos ajustados, cada um com seu derivado**, no lote histórico de ESCALA-AUTO. Esse lote demonstra uso da derivação, sem medir a incidência atual das outras lacunas. O total atual de colaboradores e dias afetados e a existência de dinheiro errado já exportado ficam **[nao verificado]**. `app/docs/BACKLOG.md:870`, `app/docs/RELATO-ARQUIVO.md:16670`, `app/escala/services/escala_auto_executor.py:101`
- **Cabe na origem.** A mudança mínima proposta é gravar uma linha estrita no ato de `cadastro_tipo.py`, com foto lida sob trava para alteração/exclusão, foto persistida depois, motivo e identidade da borda. Na cópia/derivação, registrar também o ID de origem. Para o LIMBO, deslocar o evento existente para dentro da porta e manter o motivo do chamado. Encaminhar as duas exclusões do Admin à porta e preservar seu registro nativo. A validação de motivo cabe no próprio cadastro. `app/core/portas.py:477`, `app/escala/services/cadastro_tipo.py:142`, `app/escala/services/cadastro_tipo.py:376`, `app/chamados/services/limbo_folgas.py:92`, `app/core/observ.py:94`, `CLAUDE.md:167`
- **Trilha devida e limite.** A **L-007 / LEI-AKITA 7** exige trilha em ação crítica. O próprio `CLAUDE.md` sujeita tocar dado de escala a `!`. O corte de simplificação preserva o núcleo da LEI-AKITA, e o corte de entrada exige medir antes de abrir. Minha leitura é que **abaixo de 10 colabs, sem dinheiro errado já exportado**, se aplica à decisão de **abrir a obra**. A obrigação do ato crítico permanece. O texto diz *abaixo de 10*, portanto 10 fica fora dessa condição. A evidência disponível ainda deixa a abertura em **MEDIR**. `app/docs/LEIS.md:65`, `app/docs/CORTES.md:634`, `app/docs/CORTES.md:638`, `CLAUDE.md:26`, `CLAUDE.md:182`, `CLAUDE.md:225`, `app/docs/PROMPTS.md:3759`

**Consulta exata de produção, proposta e não executada.** No shell Django do tenant, o recorte abaixo é de 16/11 a 12/12/2026, inclusivo. O estoque usa vínculos de qualquer estado. Para o alcance observado, a consulta lista as trilhas por tipo e as janelas por vínculo, depois conta colaboradores e dias distintos nas células cuja **última** regeneração ainda aparece no recorte para os tipos identificáveis. É uma medida de evidência sobrevivente. Atos sem trilha, células sem foto anterior e fotos sobrescritas ficam fora dessa contagem. `app/escala/models.py:874`, `app/escala/models.py:1717`, `app/ponto/portas/celula.py:427`, `app/core/models.py:295`

```python
import re
from datetime import date
from django.db.models import Count, Q
from core.models import LogAuditoria
from escala.models import CelulaDia, TipoEscala

periodo = (date(2026, 11, 16), date(2026, 12, 12))
estoque = TipoEscala.objects.filter(is_template=True).annotate(
    pessoas=Count("escalas__colaborador_id", distinct=True)
)
print("estoque", estoque.count(),
      "sem nenhum vínculo", estoque.filter(pessoas=0).count(),
      "uma pessoa", estoque.filter(pessoas=1).count())

logs = LogAuditoria.objects.filter(criado_em__date__range=periodo)
atos = logs.filter(modelo="TipoEscala")
regens = logs.filter(
    modelo="EscalaColaborador", acao="regenerar_celulas_vinculo",
    descricao__contains="(salvar_tipo te=",
)
print(list(atos.values("acao").annotate(n=Count("pk")).order_by("acao")))
vestigios = list(regens.values_list(
    "criado_em", "objeto_id", "descricao", "valor_depois"
))
print(vestigios)
ids = set(atos.exclude(objeto_id=None).values_list("objeto_id", flat=True))
ids.update(int(m[1]) for _, _, texto, _ in vestigios
           if (m := re.search(r"\(salvar_tipo te=(\d+)\)", texto)))
celulas = CelulaDia.objects.filter(regenerada_em__date__range=periodo).filter(
    Q(dna__tipo_escala_id__in=ids) | Q(dna_anterior__tipo_escala_id__in=ids)
)
print(celulas.aggregate(colabs=Count("colaborador_id", distinct=True),
                        dias_colab=Count("pk")))
```

Para medir **dinheiro errado já exportado**, a presença de um TXT vigente é consultável por `competencia_entregue(empresa_id, mes, ano, registro=True)`, usando a competência do dia pela `janela_atual(data, empresa)`. A diferença de valor exige o cadastro anterior comprovado. Com essa foto, o comparativo da casa é `diff_frota.medir` em sombra, por competência, contra o devido pelo escritor real, conferindo o TXT efetivamente entregue. `medir` aplica a mutação dentro de transação revertida, por isso ficou fora desta leitura. Onde a foto anterior se perdeu, o valor causal fica **[nao verificado]**. `app/ponto/janelas.py:72`, `app/folha/export.py:661`, `app/ponto/services/diff_frota.py:45`, `app/ponto/services/diff_frota.py:84`, `CLAUDE.md:29`

## 6. Se abrir

- **Escritores fechados.** `salvar_tipo` para wizard e LIMBO, `salvar_tipo_no_admin` para inclusão/edição do Admin, `copiar_tipo`, `reclassificar_base`, `derivar_tipo` e `excluir_tipo` para catálogo e exclusões individual/em lote do Admin. A lista de bordas é `views_wizard`, `views`, `TipoEscalaAdmin`, `limbo_folgas`, `diff_reclassificar_partido` e o executor de `ajustar_escalas_auto`. `core.observ.evento` é o único escritor da trilha proposta. `app/escala/services/cadastro_tipo.py:118`, `app/escala/services/cadastro_tipo.py:142`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/services/cadastro_tipo.py:425`, `app/core/observ.py:94`
- **Leitores fechados da trilha.** Consulta por `modelo='TipoEscala'` e PK em `LogAuditoria`, e a tela `/auditoria/`. A tela lê usuário, instante, ação, ID e descrição. Para o plano mínimo, motivo aparece na descrição e fotos ficam consultáveis no modelo. Histórico nativo do Admin, histórico do vínculo e DNA continuam como fontes auxiliares. Para validar o complemento da cópia, os leitores de efeito a conferir são catálogo/dropdown, padrão de folga no novo vínculo, marcos e pausas no DNA, janela de HE, triagem de batida e apuração. `app/core/urls.py:32`, `app/core/views.py:682`, `app/templates/core/log_auditoria.html:53`, `app/escala/models.py:479`, `app/colaboradores/services/vinculo.py:158`, `app/ponto/management/commands/gerar_celulas.py:73`, `app/escala/models.py:1221`, `app/ponto/services/triagem_batida.py:308`, `app/ponto/motor_calculo_v2.py:3928`
- **RED antes da cura.** Um caso por borda, incluindo Admin individual e em lote, deve exigir exatamente uma linha por tipo alterado, com identidade, instante, motivo e fotos corretas. Cobrir motivo vazio, ato sem mudança, ensaio revertido, falha do escritor revertendo tipo e blocos, e exclusão recusada com vínculo encerrado/vigente, filho e ordem. Para LIMBO, provar uma única linha com a folga anterior e a nova. Para cópia, provar horário por dia, duração e flag do intervalo, HE, calendário e blocos, e forçar falha num bloco para provar ausência de cópia parcial. O selo de porta precisa alcançar as exclusões herdadas do Admin. `CLAUDE.md:22`, `app/core/observ.py:94`, `app/escala/tests/test_chokepoint_escala_gate.py:53`, `app/escala/tests/test_cadastro_tipo_service.py:9`, `app/escala/tests/test_escala_auto_executor.py:66`, `app/escala/models.py:874`, `app/ponto/models.py:1110`
- **Arquivos da proposta.** `app/escala/services/cadastro_tipo.py`, `app/escala/views_wizard.py`, `app/escala/views.py`, `app/escala/admin.py`, `app/chamados/services/limbo_folgas.py`, `app/escala/services/escala_auto_executor.py` e `app/ponto/management/commands/diff_reclassificar_partido.py`. Para colher motivo humano, os formulários ficam em `app/templates/escala/wizard_tipo_escala.html`, `app/templates/escala/tipos_lista.html` e nas confirmações de exclusão do `TipoEscalaAdmin`. A bateria cabe nos testes de cadastro, executor e selo de escala já citados. A lista pressupõe manter a leitura das fotos pelo modelo de auditoria. `app/escala/services/cadastro_tipo.py:142`, `app/escala/views_wizard.py:98`, `app/escala/views.py:143`, `app/escala/admin.py:7`, `app/chamados/services/limbo_folgas.py:74`, `app/escala/services/escala_auto_executor.py:87`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/templates/escala/wizard_tipo_escala.html:15`, `app/templates/escala/tipos_lista.html:92`, `app/core/models.py:298`

**Complemento da cópia.** O ID literal `COPIAR-TIPO-PERDE-HORARIO` fica **[nao verificado]** no BACKLOG entregue. O complemento técnico aparece no RELATO, que atribui à c19 `a82b6813c`, em cópia de trabalho, a clonagem comum e atômica. Na árvore entregue, a cópia ainda usa lista manual. **Cabe na mesma origem técnica**, pois tipo, blocos e trilha podem entrar numa transação. Para esta volta, eu aproveitaria a c19 se ela pousar primeiro. Se continuar fora, incluir a clonagem exige escopo explícito e RED próprio, pois muda o cadastro que a cópia entrega e o que um vínculo posterior poderá usar. O pouso da c19 fica **[nao verificado]**. `app/docs/RELATO.md:2832`, `app/docs/RELATO.md:2836`, `app/docs/RELATO.md:2844`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:425`, `CLAUDE.md:31`

A cópia passaria a levar `horarios_por_dia`

[truncado em 20000 de 21159 caracteres]

## 12/12 23:56 · sessao e361d418cda8 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a cura c15 e o [relato da obra](/home/ronald/wt-codex-par-pelo-turno-234634/app/r.md:1). Ponta e recorte usam a mesma conversão. Frações que arredondam para zero ficam sem ponta, 35 s valem 1 min e 8 + 8 somam 16. O turno aberto publica os 125 min do trecho fechado uma vez por apuração, e a entrada isolada deixa a lista vazia. [Testes c15](/home/ronald/wt-codex-par-pelo-turno-234634/app/ponto/tests/test_par_pelo_turno_he_c15.py:13) [nao verificado]

Os três REDs falharam por asserção na base. Na cópia curada, passaram os três e outros sete testes dirigidos em memória. Os cinco mutantes aplicaram isoladamente e derrubaram as asserções documentadas. [Verificação local](/home/ronald/wt-codex-par-pelo-turno-234634/app/r.md:36) [nao verificado]

- **Guarda antes do arredondamento** publica pontas de 0 min para 0,04 e 0,24 min. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d1-guarda-antes-da-conversao.patch:1)
- **Conversão própria no recorte** deixa o recorte em 1 quando a conversão compartilhada, substituída no teste, dá 2 à ponta. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d1-conversao-propria-no-recorte.patch:1) [nao verificado]
- **Cópia das pontas retirada** deixa vazia a lista do período aberto, que deveria conter 125 min. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d2-sem-copiar-as-pontas.patch:1)
- **Publicação sem trecho fechado** faz a entrada isolada gerar uma ponta de 125 min. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d2-publica-sem-trecho-fechado.patch:1)
- **Leitor volta a excluir o aberto** perde a ponta de 125 min que o motor publicou. [Patch](/home/ronald/wt-codex-par-pelo-turno-234634/app/mutantes_c15/d2-leitor-exclui-o-aberto.patch:1)

A execução normal parou no import de `django.conf`. Suíte oficial, DIFF de frota e certificação pelo Code e pelo opus ficam **[nao verificado]**. [Import do motor](/home/ronald/wt-codex-par-pelo-turno-234634/app/ponto/motor_calculo_v2.py:14) [nao verificado]

## 12/12 23:45 · sessao f39b3e41a94e · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A foto da reabertura agora preserva os instantes presentes na coluna e busca os ausentes na leitura composta, com prefetch das decisões por lote. Se a composta também não tiver o instante, a foto fica sem ele. [disputa_emissao.py:1720](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/services/disputa_emissao.py:1720)

O POST HTMX ganhou asserções para o instante gravado e a data em **Respostas anteriores**. O caso de validação só no ato compara as fotos e as consultas de uma e cinco perguntas. A matriz inclui `fato_ocupado` sem carimbo. [Teste do POST:1054](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1054) · [Teste do lote:1060](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1060) · [Matriz:1102](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/chamados/tests/test_a27_recusa_com_dono.py:1102) [nao verificado]

Os três mutantes fazem a foto da resposta ler só a coluna, limitam a leitura da validação às perguntas de colunas vazias e retiram a exigência do carimbo de materialização do ramo SQL. Os patches passaram em `git apply --check`. Execução dos REDs, falhas sob mutação, contagem real de consultas e suite **[nao verificado]**. [Relato e falhas esperadas em r.md:9](/home/ronald/wt-codex-saida-noturna-no-dia-certo-213907/app/r.md:9) [nao verificado]

## 12/12 23:44 · sessao 6dc255208f46 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei as duas correções do c41 e entreguei o relato em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/r.md:1).

- **HPD integral.** Em dia trabalhado, a janela de 60 min mantém a checagem da duração. A sonda em memória recusou 59 min e retornou uma ocorrência `Seg: 59/60`. Com duração 60, aceitou o cadastro e retornou a projeção vazia. [Modelo](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/escala/models.py:761) · [Teste do GET do DP](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/escala/tests/test_hpd_art71.py:292) [nao verificado]
- **Duração textual.** `clean()` consulta `to_python()` sem alterar a instância. A sonda recusou `'59'` em 8 h, aceitou `'59'` em 4 h e deixou `'abc'` sem medição. Os testes das portas completas exigem a recusa de `'59'` em 8 h e o erro de campo para `'abc'`. [Modelo](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/escala/models.py:609) · [Testes do cadastro](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/escala/tests/test_intervalo_piso_art71_cadastro.py:506) [nao verificado]

Os dois patches passaram em `git apply --check`. Na sonda, o primeiro restaurou `< 1440`, fazendo a recusa do HPD integral e o aviso do DP desaparecerem. O segundo restaurou o retorno antecipado para valores não inteiros, fazendo `clean()` voltar a aceitar `'59'` em 8 h. [Mutante do HPD integral](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/mutantes_c41/01-hpd-integral.patch:9) · [Mutante da duração textual](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/mutantes_c41/02-duracao-textual.patch:21)

A sonda usou um substituto para o campo do Django. Execução dos testes Django, certificação RED-CERTO pelo Code, opus verificador e ocorrência do legado em produção [nao verificado]. [Relato da verificação](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-233929/app/r.md:12) [nao verificado]

## 12/12 23:42 · sessao 48161f34602b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: eliminar a ponta de 0 na fonte e testar a cauda diurna | onde: app/ponto/motor_calculo_v2.py:1696

## 1. Pontas de 0 minuto

A obra testa a duração antes de arredondar. Assim, `0,24` e `0,04` min passam no teste `> 0` e viram objetos de pendência com `minutos = 0`. A sonda mostra 167 dias com todas as pontas zeradas, além dos 271 com soma positiva. As referências `x_*.txt` abaixo apontam para os anexos colados, contando da primeira linha de cada anexo. `app/ponto/motor_calculo_v2.py:1696` · `x_pontas.txt:3` · `x_pontas.txt:7` · `x_pontas.txt:45`

| Leitor | Efeito de um dia cuja soma é 0 |
|---|---|
| Retrato lavrado | Grava o dia porque a lista tem uma ponta. Grava total 0 e conta o dia como `sem_decisao` se faltar decisão. `app/ponto/services/he_pendente_lavrado.py:96` |
| Gestão de HE | Lê o retrato e atualiza o estado pela decisão vigente. O dia conta em `sem_decisao`, fica abaixo do limite do admin e tem barra de altura zero. O filtro de dono admin o exclui. `app/ponto/views.py:943` · `app/ponto/services/gestao_he.py:145` · `app/ponto/services/gestao_he.py:294` · `app/ponto/services/gestao_he.py:357` |
| Porta do TXT | Inclui a ponta na lista de diagnóstico, com total 0. A trava exige total **acima** do limite cadastrado, ausência de decisão e trava ligada. Zero fica fora da trava, inclusive com limite 0. `app/folha/porta_export.py:190` · `app/folha/porta_export.py:229` · `app/folha/porta_export.py:718` · `app/ponto/portas/he.py:313` |
| Espelho | Mostra o aviso de **0 min** com o estado do dia. A marcação fica sem relógio riscado porque `ponta_recortada` exige valor positivo. `app/ponto/services/espelho.py:788` · `app/ponto/services/espelho.py:940` · `app/templates/ponto/espelho.html:202` · `app/ponto/janela_he.py:262` |
| PDF | O cartão imprime **0 min** nas observações. O PDF da Gestão usa o mesmo retrato e os mesmos filtros da tela da Gestão. `app/relatorios/pdf_espelho.py:629` · `app/ponto/views.py:810` |
| Recusa automática | O evento classifica o total 0 como `sem ponta` e pula. Se o vigia chegar à porta com 0, a porta recusa o ato e o vigia registra erro. `app/ponto/services/ponta_pequena.py:98` · `app/ponto/portas/he.py:359` · `app/ponto/management/commands/recusar_ponta_pequena.py:94` |
| Calendário | Renderiza a linha de **0 min** e o estado. O relógio fica sem risco pelo mesmo teste de valor positivo. `app/colaboradores/services/calendario.py:719` · `app/templates/colaboradores/partials/_calendario_grade.html:131` |

**Pode ficar indefinidamente em `sem_decisao` no retrato e na Gestão** enquanto a fonte republicar a ponta e faltar decisão vigente. O caminho automático a ignora. **Por si só, o dia de 0 min não trava o TXT.** O estado efetivamente gravado dos 167 dias e a emissão de TXT em produção ficam `[nao verificado]`. `app/ponto/services/he_pendente_lavrado.py:96` · `app/ponto/services/gestao_he.py:302` · `app/ponto/services/ponta_pequena.py:98` · `app/folha/porta_export.py:231`

## 2. Col215 e a unidade da ponta

- O motor mede a duração pelos instantes, em segundos divididos por 60, e publica **minutos inteiros arredondados**. `hora` e `marco` são rótulos `HH:MM`. Em col215, 35 s são cerca de `0,58` min, publicados como **1**, embora ambos os rótulos digam `20:00`. A L-097 fala em “todo minuto” e em piso 0. Ela deixa a conversão dos segundos em quantidade inteira em aberto. `app/ponto/motor_calculo_v2.py:1696` · `app/ponto/motor_calculo_v2.py:2007` · `app/docs/LEIS.md:117` · `x_pontas.txt:9`
- `recortes_da_janela_por_dia` também usa `round(segundos / 60)`, sobre o trecho entre a batida e a borda **efetiva do trabalho**. `ponta_recortada` só compara o inteiro positivo publicado com o inteiro do recorte, por instante e sentido. `HH:MM` é chave para ata antiga, com guarda de colisão. As duas medidas podem divergir legitimamente: a cauda pode ter **1 min em Gestão e 0 min recortado do trabalho**. Aí aparece o aviso, sem risco no relógio. `app/ponto/janela_he.py:233` · `app/ponto/janela_he.py:249` · `app/ponto/janela_he.py:262`
- A menor mudança que conserva a unidade atual é centralizar a conversão em `janela_he.py`, usá-la em `_declarar_pendencia` e em `recortes_da_janela_por_dia`, e publicar só quando o **inteiro convertido** for positivo. Isso deixa **35 s → 1 min** e conserva os valores maiores. Se o corte escolher **minuto inteiro completo**, a mesma função passa a truncar: **35 s → 0**, **49,60 → 49** e **124,57 → 124**, hoje publicados como 50 e 125. A conversão afeta a publicação e a conferência da ponta. O cálculo do trabalho ainda lê os instantes. `app/ponto/motor_calculo_v2.py:1696` · `app/ponto/janela_he.py:249` · `app/ponto/motor_calculo_v2.py:3174` · `x_dias.txt:15` · `x_dias.txt:39`

## 3. Par aberto com corte

A obra exige `saida` e dia no mapa para publicar a ponta de um par. No crédito de um turno aberto, o motor pode calcular um trecho já fechado e copiar para o aberto o trabalhado e `minutos_fora_janela`. A lista de pontas desse cálculo intermediário fica de fora. Isso explica a forma da sonda: col1060 **125 → 0** em Gestão com **124,82** min de corte, col1047 **119 → 0** com **118,53**, col1001 **171 → 0** com **171,34**. `app/ponto/janela_he.py:202` · `app/ponto/motor_calculo_v2.py:2936` · `app/ponto/motor_calculo_v2.py:2950` · `x_pontas.txt:21` · `x_pontas.txt:25` · `x_pontas.txt:29`

O corte pode aparecer em **Cadastro × Realidade** quando a janela acusa que a ponta superou o teto cadastrado. Essa linha é escrita no cálculo da janela, inclusive quando o cálculo serve ao crédito do aberto, e tem leitor próprio. A sonda fornece o corte, mas não traz a lista de Cadastro × Realidade nem os tetos aplicados aos três casos. A presença dos três na lista fica `[nao verificado]`. `app/ponto/motor_calculo_v2.py:1902` · `app/ponto/motor_calculo_v2.py:1957` · `app/ponto/motor_calculo_v2.py:2010` · `app/ponto/services/cxr_na_lista.py:79`

**O momento em que a pendência de HE deve nascer continua sem resposta explícita.** A L-097 manda publicar o minuto de fora, mas não diz quando cobrar uma entrada cujo turno segue aberto. A L-073 e o corte de pontualidade exigem lastro temporal para julgar a falta ou o desconto. O aval da PAR exige Gestão para a cauda do turno que vira e mantém o C9 no juiz. Nenhum desses textos decide se a HE do trecho já medido deve aparecer enquanto o turno ainda está aberto. A decisão de implementação está na guarda `saida is not None`. Um aval específico desta obra para essa guarda fica `[nao verificado]`. `app/docs/LEIS.md:102` · `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:315` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3667` · `app/ponto/janela_he.py:202`

## 4. Col451 em 23/10

- **Formação e dia.** O `S` de 24/10 fecha o `E` de 23/10 em `turnos.py:1462`, depois do teste de 26 h. `_mk` pede o dia a `_data_do_turno`. A referência é a entrada, e a véspera de folga está sem marcos. O motor lê o par C9 do juiz e grava o dia no mapa do período. `x_batidas.txt:55` · `app/ponto/turnos.py:1419` · `app/ponto/turnos.py:1462` · `app/ponto/turnos.py:255` · `app/ponto/turnos.py:282` · `app/ponto/motor_calculo_v2.py:2651` · `app/ponto/motor_calculo_v2.py:2856`
- **C9, sim.** `19:00–07:00` dá teto diário de **960 min** com as 4 h adicionais. O par tem **1.447,21 min**, dentro do envelope de **1.560 min**. Só a entrada está longe do marco, então a exceção da L-084 para as duas pontas longe não impede o C9. O juiz marca `vao_min = 1447` e `teto_min = 960`. Cadastro × Realidade lê esse sinal do juiz. `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:118` · `app/ponto/turnos.py:94` · `app/ponto/turnos.py:1557` · `app/ponto/turnos.py:1572` · `app/ponto/services/teto_na_lista.py:53` · `x_dias.txt:23`
- **Valores.** O V6 conserva o trabalho comprovado acima do teto. Sem pausa declarada nessa escala, são **1.447,21 min trabalhados**, **420 min de relógio na faixa 22–05**, **0 HE automática** e **727 min publicados para Gestão** pela entrada antes das 19:00. O adicional incide sobre o trecho noturno trabalhado. Sua unidade legal e eventual prorrogação dependem da CCT e do cadastro, que a sonda não fornece `[nao verificado]`. `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3667` · `app/docs/LEIS.md:85` · `app/docs/LEIS.md:86` · `app/ponto/motor_calculo_v2.py:1670` · `app/ponto/motor_calculo_v2.py:1183` · `app/ponto/motor_calculo_v2.py:3174` · `x_dias.txt:23`
- **Gravado e TXT.** Se lavrado por esse caminho, o trabalho vai para `DiaPago.horas_trabalhadas` e `FechamentoMensal.horas_trabalhadas`. O noturno legal vai para `horas_noturnas` e pode sair no TXT em `adicional_noturno`, rubrica **25**. A duração bruta de trabalho não tem uma linha própria na lista de rubricas do TXT. A ponta de 727 é pendência, e só trava pela regra da seção 1. Gravação e exportação efetivas deste caso ficam `[nao verificado]`. `app/ponto/services/dia_pago.py:209` · `app/ponto/services/dia_pago.py:402` · `app/ponto/services/fechamento.py:1202` · `app/ponto/services/fechamento.py:1233` · `app/folha/export.py:441` · `app/folha/porta_export.py:718`
- **22/10 19:01 → 23/10 06:52.** Seriam **711,28 min** se a segunda batida tivesse papel de saída. O anexo mostra duas `E`, sem reconhecimento de `S` pela ata para esse fecho e sem pausa fechada que habilite a L-115. Na cópia, o ramo da segunda `E` deixa a anterior aberta e abre a próxima. O `S` regularizado de 24/10 fornece o fecho do segundo par. O horário sozinho não prova que o primeiro turno terminou às 06:52 `[nao verificado]`. `x_batidas.txt:55` · `app/docs/LEIS.md:121` · `app/docs/LEIS.md:158` · `app/ponto/turnos.py:1375` · `app/ponto/turnos.py:1400` · `app/ponto/turnos.py:1415`

## 5. Pausas e trabalhado

A conta abaixo soma os trechos de trabalho, com o vão da pausa fora da soma. Para as batidas de tipo trocado, a leitura é pelo papel e pela posição quando há uma única pausa interior reconhecível. Os resultados são aproximados porque várias batidas do anexo só exibem segundos, e a sonda calcula com frações de segundo. `app/docs/LEIS.md:82` · `app/docs/LEIS.md:121` · `app/docs/LEIS.md:158` · `app/ponto/turnos.py:654` · `app/ponto/turnos.py:858`

| Dia | Conta pelas batidas, em minutos | A obra dá esse valor? |
|---|---|---|
| col369 **01/11** | `07:02:59–12:40:19` + `13:40:37–14:58:27` ≈ **415,17**. | **Sim.** A pausa interior tira cerca de 60,3 min do bruto. `x_batidas.txt:3` · `x_dias.txt:1` |
| col369 **12/11** | `07:03:26–12:53:12` + `13:55:44–14:58:13` ≈ **412,25**. Excluída a retratada de `12:58:58`, sobra uma pausa interior de cerca de 62,5 min, com a última batida como saída posicional. | **Sim**, pela leitura posicional. `x_batidas.txt:20` · `x_dias.txt:5` · `app/ponto/turnos.py:3146` · `app/docs/LEIS.md:158` |
| col369 **03/12** | `22:00:21–03:14:30` + `04:15:17–05:57:09` ≈ **416,01**. `04:15` é a volta posicional e `05:57` encerra. | **Sim.** `x_batidas.txt:82` · `x_dias.txt:29` · `app/docs/LEIS.md:158` |
| col369 **07/12** | `22:07:00–02:58:17` + `04:10:06–04:55:04` ≈ **336,24**. A pausa `02:58–04:10` fecha antes da última batida, que vale como saída pela L-115. | **Sim.** A main só tem os **291,27** do primeiro trecho. `x_batidas.txt:99` · `x_dias.txt:33` · `app/docs/LEIS.md:158` |
| col841 **19/11** | `19:00–01:37:37` + `02:39:27–06:54:36` ≈ **652,77**. O trabalho bruto descontada a pausa seria cerca de **661,51**. A entrada recortada tira **8,74**. | **Sim.** `x_batidas.txt:34` · `x_dias.txt:9` · `app/docs/LEIS.md:117` |
| col1024 **24/11** | `13:03:43–15:52:37` + `16:58:44–21:29:13` ≈ **439,37**. A saída real inclui **9,22 min** de cauda. | **Não.** A obra reconhece a pausa, mas dá **430,15**, cortando o trabalho em `21:20`. A L-097 emendada preserva a cauda no trabalhado, inclusive no turno que não cruza. `x_batidas.txt:112` · `x_dias.txt:37` · `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:3065` |
| col868 **16/11** | `19:16:15–03:39:16` + `04:35:52–06:49:36` ≈ **636,75**, incluindo a cauda de **49,6 min**. | **Sim.** `x_batidas.txt:44` · `x_dias.txt:13` · `app/docs/LEIS.md:117` |
| col868 **24/11** | `19:06:38–03:30:46` + `04:33:22–08:04:34` ≈ **715,33**, incluindo a cauda de **124,57 min**. | **Sim.** A ata colocou `08:04` nas sobras do dia 25. O par da madrugada pertence à jornada iniciada no dia 24. `x_batidas.txt:129` · `x_dias.txt:37` · `app/docs/LEIS.md:119` · `app/docs/LEIS.md:117` |
| col451 **24/11** | O par regularizado `19:00–07:00` dá **720,00**. O par matinal `06:54:45–07:01:31` soma **6,77**, separado do noturno por quase 12 h. A conta dá **726,77** se o matinal vale como trabalho e **720,00** se foi repetição sem trabalho. | A obra dá **726,77**. O rótulo `BATIDA_REPETIDA` pode vir apenas de duas sobras a até 15 min uma da outra. O caráter do par matinal fica `[nao verificado]`. `x_batidas.txt:139` · `x_dias.txt:41` · `app/escala/orfa_classe.py:14` · `app/escala/orfa_classe.py:87` · `app/docs/PROMPTS.md:2852` |

## 6. Mudanças mínimas e REDs

| Defeito | Fonte e outros leitores | Contraexemplo e RED em minutos |
|---|---|---|
| **Pendência de 0** | Converter antes da guarda em `_declarar_pendencia`, com a mesma função de quantização usada pelos recortes. A fonte atende pares comuns e C9. A publicação alimenta espelho, calendário, PDF, retrato, Gestão, recusa e exportação. `app/ponto/motor_calculo_v2.py:1680` · `app/ponto/motor_calculo_v2.py:2056` · `app/ponto/janela_he.py:220` | **RED proposto:** `0,24` e `0,04` min → lista vazia e **0 dias pendentes**, inclusive após relavrar. Controle com a política atual: `0,58` → **1 min**. Duas pontas de **8 + 8 = 16** continuam na alçada do admin com limite **15**. Uma cauda de **1 min** que contou no trabalho continua sem risco. `x_pontas.txt:1` · `x_pontas.txt:5` · `x_pontas.txt:9` · `app/ponto/services/he_pendente_lavrado.py:58` · `app/ponto/janela_he.py:262` |
| **Cauda diurna cortada do trabalho** | Em `_saida_efetiva`, habilitar a preservação da cauda das classes abrangidas também quando o turno não cruza. Entregar a saída real para trabalho e noturno e o marco para a base de HE. A porta `_janela_do_par` atende os cálculos de período. `app/ponto/motor_calculo_v2.py:2001` · `app/ponto/motor_calculo_v2.py:2015` · `app/ponto/motor_calculo_v2.py:2020` · `app/docs/PROMPTS.md:3065` | **RED proposto:** col1024 → **439,37 trabalhados**, **9,22** fora da base de HE, **0 HE automática** no cenário recusado. Controles: col868 24/11 continua com **715,33** trabalhados e cauda de **124,57** fora da base. Col841 continua com **652,77** e **8,74** de recorte na entrada. O teste atual que espera a saída diurna recortada precisa ser confrontado com o aval do turno que não cruza. `x_dias.txt:9` · `x_dias.txt:33` · `x_dias.txt:37` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:250` · `app/docs/PROMPTS.md:3065` |

Os REDs são propostas de teste. Resultado de execução `[nao verificado]`. `CLAUDE.md:22` [nao verificado]

## 7. O que a lei escrita deixa em aberto

- **Fração de minuto da ponta.** A L-097 define a janela e o destino da HE. A L-087 dá o instante à aritmética. A LEI-AKITA 2 exige uma autoridade comum. O corte `CARTAO-TOTAL-IGUAL-SOMA` trata do total impresso do cartão. Nenhum escolhe entre arredondar, truncar ou conservar segundos na pendência de HE. `app/docs/LEIS.md:117` · `app/docs/LEIS.md:121` · `CLAUDE.md:14` · `app/docs/CORTES.md:361`
- **HE de turno aberto.** A L-097 manda dar destino ao minuto, a L-073 e o corte de pontualidade tratam do momento de julgar o fato, e o V6 com seus complementos trata do par, do C9 e da cauda. Falta a decisão explícita sobre publicar o trecho já medido antes do fecho, especialmente quando o motor transfere seu crédito a um período ainda aberto. `app/docs/LEIS.md:102` · `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:315` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3667` · `app/ponto/motor_calculo_v2.py:2950`
- **Se as batidas ambíguas correspondem a trabalho.** A L-087 governa o papel quando a ata responde, a L-115 resolve a última batida depois de pausa fechada e o V6 governa a duração de um par formado. O corte B13/B14 cobre pares de até 1 min. Nenhum deles decide que a segunda `E` de 23/10 foi uma saída, nem que os **6,77 min** matinais de 24/11 foram trabalho ou repetição. Isso depende de lastro do caso `[nao verificado]`. `app/docs/LEIS.md:121` · `app/docs/LEIS.md:158` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:98` · `x_batidas.txt:55` · `x_batidas.txt:139`

## 12/12 23:37 · sessao df232cc7987e · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar na REABERTURA o instante vigente da resposta e conferir a foto no RED do POST | onde: app/chamados/services/disputa_emissao.py:1731

## BLOQUEIO

**A reabertura agora alcança a pergunta, mas grava uma foto sem o instante da resposta que retirou.** O seletor admite a pergunta pelo instante vigente na trilha. O escritor lê `respondida_original_em` da coluna nula e grava `REABERTURA` com o texto e sem esse instante. O registro `RESPOSTA` original continua íntegro. Em “Respostas anteriores”, a reabertura substitui a exibição dessa linha, e o modal omite a data. O RED novo verifica o texto da foto, enquanto o RED com coluna íntegra verifica também o instante original. `app/chamados/juizes.py:2005` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/models.py:4313` · `app/templates/chamados/partials/modal_fio.html:215` · `app/chamados/tests/test_a27_recusa_com_dono.py:1051` · `app/chamados/tests/test_a27_recusa_com_dono.py:1192`

O escritor da foto já existia. A c40 tornou essa perda de informação alcançável pelo POST da supervisão e pela porta compartilhada do colaborador. Essas são portas de produção. O estado de entrada é semeado com `update` no RED, e a porta de resposta grava texto, instante e ato juntos. Produtor atual do meio-par e ocorrência em produção [nao verificado]. O dano demonstrável é a foto incompleta gravada sem erro. O caminho direto escreve pergunta, trilha e evento de célula. Dinheiro errado ou alteração de exportada após o evento [nao verificado]. `app/chamados/views.py:1438` · `app/chamados/models.py:2737` · `app/chamados/tests/test_a27_recusa_com_dono.py:1025` · `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/disputa_emissao.py:1598` · `app/chamados/services/disputa_emissao.py:1749` · `app/chamados/models.py:3925`

## 1. Quem entra e quem fica fora

Para `via=fato_ocupado` **com** `materializada_em`, disputa aberta, dia liberado pelo juiz da tranca e lâmpada `False`, `None` ou `outros`, a matriz é esta. O Vigia mede esse universo terminal e separa a classe da lâmpada do motivo de exclusão. `app/chamados/juizes.py:1997` · `app/chamados/juizes.py:2015` · `app/chamados/services/vigia_fio.py:877`

| Coluna e trilha | Seletor antes → c40 | Vigia na c40 |
|---|---|---|
| Texto útil, instante **nulo** na coluna, `RESPOSTA` vigente na trilha | Fora → **entra** | `corrigiveis`. `app/chamados/juizes.py:1812` · `app/chamados/juizes.py:2015` · `app/chamados/tests/test_a27_recusa_com_dono.py:1021` |
| Texto útil e instante na coluna, resposta vigente na composta | Entra → entra | `corrigiveis`, inclusive se a trilha estiver vazia e a composta montar a resposta pelo par da coluna. `app/chamados/models.py:4822` · `app/chamados/models.py:4893` · `app/chamados/tests/test_a27_recusa_com_dono.py:1054` |
| Texto útil, mas `REABERTURA` ou `RECUSA` vence na sequência, ou falta instante tanto na coluna quanto na trilha | Fora → fora | `sem_resposta`. `app/chamados/models.py:4859` · `app/chamados/models.py:4919` · `app/chamados/juizes.py:2005` |
| Texto vazio ou só branco, com qualquer combinação de instantes e atos | Fora → fora | `sem_resposta`. A composta vigente usa o texto da coluna. `app/chamados/juizes.py:1762` · `app/chamados/juizes.py:1789` · `app/chamados/juizes.py:1820` · `app/chamados/models.py:5005` |

- **Lâmpada `True`** exclui o PK dos dois conjuntos. Para as outras lâmpadas, disputa fechada prevalece sobre dia trancado, que prevalece sobre falta de resposta vigente. Nenhum PK antes corrigível sai com a c40. `app/chamados/juizes.py:1997` · `app/chamados/juizes.py:2017` · `app/chamados/services/vigia_fio.py:884`
- **Outra via ou carimbo de materialização nulo**, inclusive `fato_ocupado` sem carimbo, segue pelo ramo comum. Exige texto e instante na coluna e passa se estiver sem carimbo ou se o C6 a der como viva. O Vigia de `fato_ocupado` deixa esse universo de fora. Numa disputa mista, a igualdade vale para os terminais dessa via, e o seletor pode incluir também perguntas comuns. `app/chamados/juizes.py:1733` · `app/chamados/juizes.py:1812` · `app/chamados/juizes.py:2021` · `app/chamados/services/vigia_fio.py:877`

## 2–3. Portas, escrita e isolamento

| Porta | O que faz com o PK novo |
|---|---|
| Detalhe local e modal | Contam e anunciam o PK da disputa e o total corrigível. O modal reutiliza a contagem por disputa durante o render. `app/templates/chamados/detalhe_local.html:321` · `app/templates/chamados/partials/modal_fio.html:406` · `app/chamados/templatetags/chamados_tags.py:248` |
| POST da supervisão | Confere permissão, relê a disputa eleita e o dono sob trava e confere a contagem. O lote aceita a coluna sem instante porque valida o par de destino `(None, '')`. Limpa resposta, validação, materialização, autores desses carimbos e via. Grava `REABERTURA` no mesmo `atomic` e acorda a célula. A linha fica sem `ato_por` nessa rota, que registra o autor na ocorrência e na auditoria. `app/chamados/views.py:1410` · `app/chamados/services/acoes_disputa.py:105` · `app/chamados/views.py:1430` · `app/chamados/services/disputa_emissao.py:1696` · `app/chamados/models.py:3944` · `app/chamados/models.py:3966` · `app/chamados/views.py:1460` · `app/chamados/views.py:1476` |
| POST do colaborador, web e API | Confere cartão, dono e teto. Intersecta os PKs com nova leitura sob trava, grava `REABERTURA` com autor e motivo e consome uma das duas correções. A foto usa o mesmo escritor. `app/chamados/views.py:1328` · `app/api/views.py:2661` · `app/chamados/models.py:2723` · `app/chamados/models.py:2737` |
| Lotes e cron | O lote de reabertura é o escritor chamado pelas portas acima. Validação e materialização em lote têm seleções próprias. O comando do Vigia chama o medidor, publica o total e guarda os PKs no carimbo. O comando de cura do limbo chama o escritor com seleção própria. `app/chamados/services/disputa_emissao.py:1683` · `app/chamados/juizes.py:2030` · `app/chamados/services/materializacao.py:2388` · `app/chamados/management/commands/vigiar_fio_morto.py:198` · `app/chamados/management/commands/vigiar_fio_morto.py:236` · `app/chamados/management/commands/vigiar_fio_morto.py:313` · `app/chamados/management/commands/curar_perguntas_em_limbo.py:71` |

Para o **ramo novo**, as guardas excluem pergunta efetivamente trancada, disputa fechada e falta de resposta vigente. O SQL recorta pela disputa antes de formar os PKs, e o POST confere a disputa aberta eleita e a anunciada. Toque humano posterior à tranca já pode liberar o dia para esse juiz. Exportação e tranca são marcos distintos. `app/chamados/juizes.py:1997` · `app/chamados/juizes.py:2017` · `app/chamados/services/acoes_disputa.py:111` · `app/chamados/juizes.py:1244` · `app/ponto/services/fechamento.py:1762`

## 4–5. Custo, RED e mutantes

- O `OR` amplia as candidatas dentro da mesma disputa. O acréscimo são terminais da via com texto e sem instante na coluna, inclusive os que a composta vai rejeitar. Permanecem os joins e o prefetch de decisões por conjunto. O Vigia faz prefetch em blocos de 500. A composta usa o prefetch. A tranca pode consultar a trilha de toque por pergunta em competência trancada quando falta um `SIM` memorizado. Plano, volume e latência em produção [nao verificado]. `app/chamados/juizes.py:2015` · `app/chamados/services/vigia_fio.py:879` · `app/chamados/models.py:4893` · `app/chamados/juizes.py:1247` · `app/chamados/juizes.py:1427`
- O recorte informa **778 testes verdes e falha nos 25 mutantes fornecidos**. O RED e a matriz pegam o filtro antigo, o filtro aberto para todo texto e a leitura da coluna crua. A matriz também cobre o passivo sem trilha. O recorte não identifica a asserção de cada falha nem registra a execução do RED na base original [nao verificado]. `x_red_c40.txt:2` · `x_red_c40.txt:3` · `x_red_c40.txt:25` · `app/chamados/tests/test_a27_recusa_com_dono.py:1026` · `app/chamados/tests/test_a27_recusa_com_dono.py:1038` · `app/chamados/tests/test_a27_recusa_com_dono.py:1087`
- **Mutante adicional que escapa ao RED e à matriz por inspeção:** retirar só a exigência de carimbo de materialização do ramo SQL. O controle tem outra via, e os seis estados da matriz recebem carimbo. Com `via=fato_ocupado`, carimbo nulo, texto útil e sem instante na coluna, o mutante entrega o PK ao ramo comum, que aceita pelo carimbo nulo. O Vigia continua a excluí-lo. A sobrevivência desse mutante no recorte inteiro e um produtor dessa meia-via [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:994` · `app/chamados/tests/test_a27_recusa_com_dono.py:1025` · `app/chamados/tests/test_a27_recusa_com_dono.py:1075` · `app/chamados/juizes.py:2015` · `app/chamados/juizes.py:1733` · `app/chamados/services/vigia_fio.py:877`

## 6–7. Campos e escopo

| Campos | Escrita e leitura |
|---|---|
| `resposta_colab`, `respondida_em`, `validada_em`, autor da validação e `decisoes` | A porta de resposta grava o par e `RESPOSTA`. A validação grava assinatura e `VALIDACAO`. `registrar` insere os atos. A composta lê instantes vigentes da sequência e texto corrente da coluna. Seletor e Vigia concordam nessa leitura. A foto da reabertura lê o instante bruto, que é o bloqueio acima. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/disputa_emissao.py:1598` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:5190` · `app/chamados/models.py:5005` · `app/chamados/services/disputa_emissao.py:1731` |
| `disputa`, `fechada_em`, `via_resolucao` e `materializada_em` | A emissão vincula a pergunta à disputa, e `fechar` grava a data de fecho. O S148 devolve a colisão, `_carimbar_recusa` chama `carimbar`, e o modelo grava via e instante só se o marco estiver aceso. Seletor e Vigia leem o par como registro do terminal e reconferem o lastro. `app/chamados/models.py:3558` · `app/chamados/models.py:2334` · `app/ponto/registro_batida.py:219` · `app/chamados/services/materializacao.py:1938` · `app/chamados/models.py:3670` · `app/chamados/models.py:3714` · `app/chamados/services/vigia_fio.py:885` |
| `motivo`, `origem_marco`, `celula`, DNA, ata, `conversa`, `data_evento`, empresa e tranca | A emissão grava o vínculo e a origem. A porta de célula grava a geometria e a ata. O juiz lê a lâmpada do marco cobrado. A pergunta datada grava o dia do turno, a conversa grava seu dia civil, e o juiz da tranca exclui conversa da competência de fato e consulta a tranca vigente da empresa. `app/chamados/models.py:3558` · `app/chamados/services/disputa_emissao.py:863` · `app/ponto/portas/celula.py:338` · `app/ponto/portas/celula.py:1249` · `app/chamados/juizes.py:1039` · `app/chamados/models.py:3316` · `app/chamados/models.py:3334` · `app/chamados/juizes.py:351` · `app/chamados/juizes.py:1232` · `app/ponto/services/fechamento.py:1713` |

A c40 acrescenta só o ramo SQL com faces existentes. Nesse delta, zero `except`, fallback, segundo juiz ou derivação de dia novos. No acumulado, o texto usa o instante de `papel_da_ponta`, a lavra estrita relança pelo `except` existente, e a guarda de fecho repete em SQL o recorte do dia do turno. `app/chamados/juizes.py:2015` · `app/chamados/juizes.py:1110` · `app/ponto/juiz_batida.py:125` · `app/chamados/veredito_lavrado.py:276` · `app/chamados/services/materializacao.py:2420`

## FILA

- **Ramo comum e recobrança.** Já existiam. Sem carimbo de materialização, o ramo comum aceita o par bruto sem passar pelo C6. O POST pode alcançar esse ramo numa disputa aberta. A recobrança também começa pela face SQL da coluna. Essas portas podem reabrir ou recobrar quando a projeção diverge. Produtor atual da divergência, dano em produção, dinheiro errado e exportada alterada [nao verificado]. `app/chamados/juizes.py:1733` · `app/chamados/juizes.py:2025` · `app/chamados/views.py:1437`
- **Guarda de fecho do acumulado.** A obra passou a consumir o inventário de prontas da base no fecho, beco e tranca. Com duas colisões, uma pronta pode segurar a outra. O recibo de `remover_motivo` já devolvia `fechada` sem ler o booleano, e a obra acrescentou uma recusa alcançável. O efeito demonstrável é disputa aberta com recibo de fecho. Dinheiro errado, alteração de exportada e ocorrência em produção [nao verificado]. `app/chamados/services/materializacao.py:2388` · `app/chamados/services/materializacao.py:2418` · `app/chamados/models.py:2284` · `app/chamados/models.py:2518` · `app/chamados/services/becos.py:39` · `app/chamados/services/competencia_trancada.py:186`

Os 15 blobs conferidos batem com os índices anexados. A cópia é compatível com o `git archive` do verificador. A árvore completa dos hashes, os artefatos individuais em `logs/`, o zero do Vigia em produção e os desfechos de col999 e #56641 ficam [nao verificado]. `bin/codex_pergunta.sh:860` · `app/docs/PROMPTS.md:2161`

## 12/12 23:36 · sessao bdd15dc74fb6 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: continuar com duas correcoes locais e fechar D9 | onde: app/escala/models.py:764

O LAÇO disparou com 3 → 3 no mesmo arquivo. **Continuar no recorte do cadastro e do quadro do DP.** A c40 fechou os três exemplos da c39. Os novos achados apontam duas condições locais do modelo e uma pendência de entrega. Cabe ao Code conferir e registrar a decisão antes de abrir construtor. `x_laudo_c39.md:1` · `x_laudo_c40.md:1` · `CLAUDE.md:193–201` · `x_red_recorte.txt:64`

## 1–3. Base, c39, portas e efeito

| Bloqueio | Main, base do diff | c39 | c40 e efeito |
|---|---|---|---|
| **1. HPD integral com janela de 60, modo `duracao` e duração 59** | **Mesmo aceite na validação.** O HPD `07:00–07:00` media zero pelo módulo de 1440. O padrão de 4 h também tinha piso zero. O quadro ainda não existia. `app/escala/models.py:594–597`, `:607–618`, `:699–704` (base) · `x_diff_base_c40.patch:1` | **Recusava e projetava 59/60.** O integral saía da passagem explícita, mas a segunda passagem encontrava `'0'` trabalhado e media a duração. `app/escala/models.py:748–759`, `:814–855`, `:864–877` (c39) | **Recusa a menos em `clean()` e `full_clean()`, aviso a menos no DP.** A janela passa com 60 e `< 1440` tira a duração da passagem seguinte. O `save()` completo deriva `fixo`, portanto o caso do laudo não grava o mapa em duração por essa porta. `app/escala/models.py:756–765`, `:795–828`, `:915–922` · `app/relatorios/pendencias.py:138–147` |
| **2. `clean()` direto com `'59'` em jornada de 8 h** | **Comportamento diferente.** Comparava o texto bruto com o piso inteiro e dava `TypeError`. `app/escala/models.py:594–601`, `:607–618` (base) | **Recusava com o motivo de 59/60.** A duração chegava ao `int()` do juiz. `app/escala/models.py:639–661` (c39) · `app/ponto/juiz_batida.py:153–157` | **Recusa a menos em memória.** O filtro de tipo pula `'59'`. `full_clean()` e `save()` continuam recusando depois da conversão. O desvio não grava cadastro, célula ou dinheiro. Se a projeção receber a mesma instância em memória, também pula a medição. `app/escala/models.py:356–360`, `:594–618`, `:825–829`, `:921–922` · `x_laudo_c40.md:1` |
| **3. Quatro patches D9** | **Exigência da c40.** Equivalente na base [nao verificado]. `x_contrato_brief_c40.md:36` | Entrega histórica de mutantes da c39 [nao verificado]. `x_laudo_c39.md:1` | **Pendência de entrega.** O laudo registra quatro `git apply --check` bem-sucedidos e ausência do diretório contratado na cópia. Presença no commit integral e morte dos quatro mutantes [nao verificado]. O artefato não é uma escrita de cadastro, célula, folha ou exportada. `x_laudo_c40.md:1` · `x_contrato_brief_c40.md:36` | [nao verificado]

**Produtor do bloqueio 1.** Nas portas conferidas, o mapa com `hii` e `hfi` completos grava em **`fixo`**, se a validação passar. O modo vem da presença do par, inclusive sob `'01'`. `app/escala/models.py:241–250`, `:915–922`

| Porta | Caminho e resultado |
|---|---|
| `derivar_tipo` → `save()` | Clona os campos, aplica os ajustes e salva. Com o mapa do laudo, grava em `fixo`, inclusive se um ajuste atribuir `duracao` antes do `save()`. `app/escala/services/cadastro_tipo.py:425–440` · `app/escala/models.py:915–922` |
| Admin | O formulário deriva `fixo` antes da validação do modelo. O salvamento deriva o modo novamente. `app/escala/admin.py:8–24` · `app/escala/services/cadastro_tipo.py:376–382` |
| Wizard | O POST lê o JSON, o serviço atribui o mapa e chama `save()` completo. Grava em `fixo`. `app/escala/views_wizard.py:53–59`, `:98–112` · `app/escala/services/cadastro_tipo.py:267–269`, `:308–309` |
| Cópia | Copia os pares escalares e deixa o HPD de fora. Na instância exata do laudo, sem primeiro par escalar, a cópia grava em `duracao` **sem aquele mapa**. Com primeiro par escalar completo, grava em `fixo`. `app/escala/services/cadastro_tipo.py:391–412` · `app/escala/models.py:241–250` |
| Ajuste automático | A4 escreve o par escalar e a duração. A7 desloca os escalares e FOLGA troca a folga. Todos chegam a `derivar_tipo()`. Com o HPD completo preservado, gravam em `fixo` antes da troca do vínculo. `app/escala/services/escala_auto_executor.py:61–84`, `:100–102` · `app/escala/services/cadastro_tipo.py:425–440` |

A reclassificação parcial grava só `tipo_base`, portanto pode conservar um estado já existente. O GET de teste semeia HPD com `update()` em um tipo fixo. **Produtor atual ou registro real do mapa integral gravado em duração [nao verificado].** A sonda conta 48 mapas sem abrir o conteúdo. `app/escala/services/cadastro_tipo.py:118–139` · `app/escala/tests/test_hpd_art71.py:245–284` · `x_sonda_prod_1606.txt:3–7`

Para o bloqueio 2, a reprodução é atribuir `'59'` à instância e chamar `clean()`. O Admin usa `ModelForm` sobre um campo inteiro. O wizard atribui `int` para dígitos e ignora `'abc'` na duração. Chamador de produção que entregue a string crua a `clean()` direto [nao verificado]. `app/escala/models.py:109`, `:356–360` · `app/escala/admin.py:8–19` · `app/escala/services/cadastro_tipo.py:240–248`

No estado legado exato do bloqueio 1, o DNA de um dia trabalhado suprime os marcos da pausa fixa. Sem par escalar, o leitor histórico pode devolver a duração de 59 no ramo livre da ata. A omissão no GET, por si, não regenera célula nem altera folha. Uma edição aceita pode acionar a regeneração existente, que barra dias exportados. Diferença efetiva em célula, dinheiro ou exportada nos três bloqueios [nao verificado]. `app/escala/models.py:335–354` · `app/ponto/management/commands/gerar_celulas.py:88–93` · `app/ponto/juiz_batida.py:177–188`, `:407–417` · `app/escala/views.py:121–129` · `app/escala/services/cadastro_tipo.py:309–325` · `app/ponto/portas/celula.py:332–342` · `app/folha/export.py:1276`

## 4. Aval, PRONTO e emenda

O aval pede **trava no `TipoEscala` com motivo** para jornada acima de 6 h com pausa abaixo de 60, sem indenização nem SDF, e **uma lista de tipos vigentes** para o DP. MENOS-E-MAIS limita a cura à origem e ao aviso simples. O aval de desenho exige o juiz `intervalo_cadastrado`, a restauração das fixtures da c14 e novo opus final. O quadro atual filtra piso 60 e orienta conferir SDF. Dispensa automática de SDF, restauração exata das fixtures, primeira regra na ABRANGÊNCIA e identidade `590 = 157` [nao verificado]. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `x_aval_desenho_1225.txt:1` · `app/docs/LEIS.md:80` · `app/escala/views.py:121–129` · `app/relatorios/pendencias.py:138–147` · `app/templates/escala/tipos_lista.html:30–35` · `x_sonda_prod_1606.txt:33–40`

- **1 entra pela trava e pelo quadro.** AKITA **1** coloca a cura no gerador comum. AKITA **6** mantém na volta a perda de cobertura entre c39 e c40. AKITA **5** pede RED com janela 60 e duração 59, controle com duração 60 e testemunha no GET. O produtor histórico continua uma pergunta de cadastro. `CLAUDE.md:11–15`, `:22–25` · `app/escala/models.py:753–765`, `:825–829` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:53`
- **2 entra por preservação da recusa do modelo.** AKITA **1** aponta para a leitura do campo e do juiz existentes. AKITA **6** mantém o aceite novo da c40 na volta. AKITA **5** pede RED de `'59'` em `clean()` e o controle dos erros de campo nas portas completas. `CLAUDE.md:11–13`, `:22–25` · `app/escala/models.py:109`, `:609–618` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486–500`
- **3 entra pelo D9.** AKITA **5** exige prova adversarial e o D9 especifica os quatro patches reaplicáveis. O requisito de caminho vem do brief. `CLAUDE.md:22–23`, `:153–161` · `x_contrato_brief_c40.md:36` · `bin/codex_pergunta.sh:897`

**Sem a emenda**, vale a triagem 5(b) viva. Os dois achados procedentes voltam à cura e o D9 continua pendente. O diff integral toca `ponto/` e segue o rito de mão única. O recorte registra 177 verdes. Suíte inteira da c40 e novo opus final [nao verificado]. `CLAUDE.md:153–161` · `.claude/skills/cura-e-selos/SKILL.md:38–51` · `x_diff_base_c40.patch:1` · `x_red_recorte.txt:2` · `x_aval_desenho_1225.txt:1`

**Com a emenda pousada**, caminho decide rito e cada achado decide bloqueio. A reprodução só em memória, sem produtor, perde força como bug de produção. O **1** ainda perde cobertura entregue na c39 e parte do quadro. O **2** é regressão criada pela própria volta. O **3** continua entrega obrigatória enquanto o D9 estiver escrito assim. A emenda muda a fundamentação e o rito de fila, e mantém a decisão de continuar. O laudo da emenda aprova seu diff e condiciona o pouso aos vizinhos e às duas bases já aprovadas no main. Fecho desses portões [nao verificado]. `x_emenda.txt:1` · `x_emenda_laudo_final.md:1–10` · `x_laudo_c40.md:1` · `x_contrato_brief_c40.md:36` [nao verificado]

## 5. Mudança mínima para o HPD integral

Em `app/escala/models.py:764`, **sai 1 linha e entra 1**. A linha seguinte, mostrada para contexto, continua zerando a pendência quando a janela já forneceu a ocorrência ou o modo é fixo. A duração continua sujeita ao calendário na passagem seguinte. `app/escala/models.py:757–765`, `:795–818`

```python
                if not (livre and jornada > 360 and declarado >= piso_intervalo_art71(jornada)):
                    jornadas_sem_pausa[str(chave)] = 0
```

| Caso dos laudos | Resultado pela leitura do trecho |
|---|---|
| **c39/1. Integral em domingo de folga** | Janela 59 recusa no POST e dá `Dom: 59/60` no DP. Janela 60 passa e sai do quadro. O par explícito é julgado antes do calendário. `app/escala/models.py:757–765`, `:799–812` · `app/escala/tests/test_hpd_art71.py:245–284` |
| **c39/1. Integral em `'01'`** | Janela 59 recusa com `[01]` e dá `Ter: 59/60`. Janela 60 passa e sai do quadro. O leitor operacional continua buscando a chave canônica textual ou inteira. `app/escala/models.py:231–238`, `:757–765` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:665–686` |
| **c39/2. Pares sobrepostos por 59 s** | A soma segue `30+30` pela régua de minutos. A geometria recusa a sobreposição pelos segundos. Pares contíguos passam, inclusive na virada, e retorno após a saída recusa. A base recusava o exemplo exato pelo piso do primeiro par de 30. `app/escala/models.py:608–618` (base) · `app/escala/models.py:725–751` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439–484` |
| **c39/3. `'abc'` em 4 h e controle de 8 h** | O trecho do HPD não interfere. Em 4 h o piso retorna antes da medição. Em 8 h a duração inválida segue como erro do campo em `full_clean()` e `save()`. `app/escala/models.py:609–618`, `:921–922` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486–500` |
| **c40/1. Integral em segunda trabalhada, janela 60 e duração 59** | A janela passa e a jornada fica elegível para a duração. `clean()` e `full_clean()` recusam, o DP volta a mostrar uma ocorrência `Seg: 59/60`, e duração 60 limpa o aviso. Com janela 59, a janela dá a recusa e a ocorrência primeiro. Com `save()` completo, o mapa válido deriva `fixo`. `app/escala/models.py:757–765`, `:795–828`, `:915–922` |
| **c40/2 e c40/3** | `'59'` direto no padrão ainda exige a correção abaixo. O trecho não entrega os patches. `app/escala/models.py:609–618`, `:778–784` · `x_contrato_brief_c40.md:36` |

## 6. Duração textual

Reusar a conversão do próprio `PositiveSmallIntegerField` com `to_python()` e manter `intervalo_cadastrado()` como leitor dos minutos. A conversão verifica a entrada sem alterar a instância. A captura abaixo preserva a devolução do erro pelo campo nas portas completas. **Essa proposta acrescenta um `except ValidationError`**, então a próxima volta precisa registrar a alteração técnica ao D8, que vedava tratamento novo na c40. No diff do método, saem 3 linhas e entram 7, mantendo a atribuição de `duracao`. `app/escala/models.py:109`, `:609–618`, `:921–922` · `app/ponto/juiz_batida.py:153–157` · `x_contrato_brief_c40.md:25–36` · `.claude/skills/paradas-e-avais/SKILL.md:40–41`

```python
    def _intervalo_para_piso(self, jornada, pausas):
        from django.core.exceptions import ValidationError
        from ponto.juiz_batida import intervalo_cadastrado

        if not piso_intervalo_art71(jornada):
            return None, ''
        duracao = self.intervalo_duracao_min
        if pausas is None and duracao and not isinstance(duracao, int):
            campo = self._meta.get_field('intervalo_duracao_min')
            try:
                campo.to_python(duracao)
            except ValidationError:
                return None, ''
        return intervalo_cadastrado(self, cadastro=True, pausas=pausas)
```

Resultados esperados para padrão de **8 h**, modo duração, sem janela e sem indenização, com os demais campos válidos. Para vazio explícito, preservei a leitura da c39 de zero minutos no juiz. A execução da proposta está [nao verificado]. `app/escala/models.py:16–20`, `:109`, `:594–618`, `:921–922` · `app/escala/models.py:639–661` (c39) · `app/ponto/juiz_batida.py:153–157`

| Duração | `clean()` | `full_clean()` | `save()` |
|---|---|---|---|
| `'abc'` | Sem medição de piso | `ValidationError` do campo | Mesmo erro antes da gravação |
| `'59'` | Recusa 59/60 | Converte para `59` e recusa 59/60 | Recusa 59/60 antes da gravação |
| `59` | Recusa 59/60 | Recusa 59/60 | Recusa 59/60 antes da gravação |
| `''` ou `None` explícito | Recusa 0/60 | Erro do campo e recusa 0/60 | Mesmos erros antes da gravação |

Em **4 h**, `clean()` pula o piso nos quatro casos. `full_clean()` e `save()` ainda rejeitam `'abc'` e vazio explícito pelo campo. `'59'` e `59` passam pelo piso zero. Omitir o campo usa o default 60. `app/escala/models.py:16–20`, `:109`, `:609–618`, `:921–922` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486–500`

## 7–8. Patches e próxima volta

**Patches em `logs/` fecham a entrega quando o brief registrar esse destino, os quatro forem reaplicáveis e houver prova de mordida.** D9 pede `app/mutantes_c40/` na entrega da c40. O rito geral exige o mutante e sua evidência, e o wrapper pede a descrição no relato. O contrato citado não exige levar os patches ao merge. `logs/` é ignorado pelo Git e o Dockerfile copia a árvore de `app/`, portanto o destino em `logs/` mantém o material de ensaio fora da imagem. `x_contrato_brief_c40.md:36` · `x_laudo_c40.md:1` · `bin/codex_pergunta.sh:897` · `.gitignore:53–54` · `app/Dockerfile:37–40` · `app/.dockerignore:13`

- **Entra na volta** a linha do HPD, a conversão da duração e o fecho dos quatro patches com destino explicitado. Os REDs novos devem distinguir a janela integral válida da duração insuficiente no GET e `'59'` de `'abc'` nas três portas. Preservar os REDs de folga, `'01'`, geometria em segundos e erro de campo. Depois vêm a inteira e o novo opus final do aval. `CLAUDE.md:22–25` · `app/escala/models.py:609–618`, `:757–765` · `app/escala/tests/test_hpd_art71.py:245–284` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439–500` · `x_aval_desenho_1225.txt:1`
- **Vai para a fila** localizar a origem de eventual legado em duração, sanear CSV e chaves e tratar gravação parcial. São investigações ou alterações em outras escritas e leitores. Geometria geral do HPD, SDF/CCT, motor e célula seguem o recorte D7. A evidência da regra na ABRANGÊNCIA fica vinculada à obra indicada no aval. `app/escala/services/cadastro_tipo.py:118–139` · `app/escala/models.py:231–238`, `:953–957` · `x_contrato_brief_c40.md:34` · `x_aval_1615.txt:1` · `x_sonda_prod_1606.txt:3–7`

## 12/12 23:26 · sessao e96ddd1363d5 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: restaurar o piso da duração aplicável, preservar clean() para duração conversível e incluir os patches no caminho contratado | onde: app/escala/models.py:764

Os 12 blobs da cópia conferem com o diff anexado. A cópia veio sem metadados Git, então a identidade do commit inteiro está [nao verificado]. O recorte registra **177 testes verdes na c40**, 9 falhas e 4 erros contra a c39, e 73 falhas e 31 erros contra a base. Suíte inteira, leitura final e resultado dos mutantes em execução [nao verificado]. Essas execuções pendentes ficam fora dos três bloqueios. `x_diff_base_c40.patch:1` · `x_red_recorte.txt:2` · `x_red_recorte.txt:3` · `x_red_recorte.txt:64` [nao verificado]

## BLOQUEIO

1. **A c40 deixa de julgar a duração gravada em HPD integral de dia trabalhado.** Use uma semanal com segunda trabalhada, padrão `08:00–12:00`, modo gravado `duracao`, duração **59**, flag desligada e HPD `'0'` de `07:00–07:00` com janela `12:00–13:00`. A c39 julgava a duração de 59 na guarda longa. A c40 julga a janela de 60 e zera a jornada pendente pelo corte `< 1440`. `clean()` e `full_clean()` passam e o DP omite a ocorrência. A janela explícita pode passar pelo novo julgamento e a duração continuar sendo a pausa aplicável ao dia, pois o leitor operacional suprime a janela em modo duração. O teste que distingue janela legal de duração insuficiente usa jornada de 9 h. A base aceitava o exemplo porque media o HPD integral como zero. A c39 fechava esse caso de duração e a c40 o reabre. Admin e wizard derivam `fixo` se gravarem esse mapa pelo fluxo completo. Produtor atual do estado gravado em `duracao` [nao verificado]. A omissão é de cadastro e aviso, sem escrita de dinheiro, exportada ou do próprio registro por esse caminho. `x_diff_base_c40.patch:1` · `x_diff_c39_c40.patch:1` · `app/escala/models.py:241` · `app/escala/models.py:335` · `app/escala/models.py:759` · `app/escala/models.py:764` · `app/escala/models.py:801` · `app/escala/models.py:825` · `app/escala/models.py:915` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:53`

2. **`clean()` passou a aceitar duração conversível abaixo do piso.** Em padrão `08:00–16:00`, modo `duracao`, flag desligada e duração textual `'59'`, a c39 passava pelo `int()` do juiz e recusava com `Intervalo (duracao): intervalo de 59min…`. A c40 retorna `None` para qualquer valor diferente de `int` e o piso passa em `clean()` direto. `full_clean()` e `save()` com `'59'` continuam julgando após a conversão do campo. Para `'abc'`, a correção pedida funciona nas duas portas completas. A base comparava o texto bruto em jornada com piso. O aceite silencioso de `'59'` em `clean()` é novo da c40. O produtor demonstrável é a chamada direta ao modelo. Porta HTTP que dependa desse aceite [nao verificado]. `clean()` por si não persiste dado nem mexe em dinheiro ou exportada. `x_diff_base_c40.patch:1` · `x_diff_c39_c40.patch:1` · `app/escala/models.py:109` · `app/escala/models.py:356` · `app/escala/models.py:598` · `app/escala/models.py:609` · `app/escala/models.py:921` · `app/ponto/juiz_batida.py:153` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486`

3. **D9 está incompleto na cópia entregue.** Os quatro patches vêm no anexo e os quatro passaram em `git apply --check` pela entrada padrão a partir da raiz. `app/mutantes_c40/` está ausente na cópia. A entrega menciona os quatro caminhos, cuja presença no commit integral está [nao verificado]. A contagem considera a exigência de entrega no caminho contratado. É uma pendência da c40, sem produtor em porta de produção ou efeito sobre cadastro, dinheiro ou exportada. `x_contrato_brief_c40.md:36` · `x_entrega_c40.md:11` · `app/escala/models.py:609` · `app/escala/models.py:734` · `app/escala/models.py:757` · `app/escala/models.py:825`

## D1–D9 da c40

| Decisão | Estado e prova |
|---|---|
| **D1** | **Parcial.** Escrita e DP consomem o mesmo gerador, com uma conversão das entradas do HPD por execução. Saiu a segunda passagem de conversão. A comparação em `:764` ainda reconstitui o que já ficou resolvido pela janela e provoca o bloqueio 1. O POST e o GET do integral fiscalizam a divergência testada pelo Q-D1. `app/escala/models.py:356` · `app/escala/models.py:753` · `app/escala/models.py:825` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:665` · `app/escala/tests/test_hpd_art71.py:245` |
| **D2** | **Parcial.** O par explícito integral entra na ordem do mapa, inclusive em folga e sob `'01'`. O par comum em folga semanal preserva o piso explícito da c39. A duração aplicável do integral ainda escapa no bloqueio 1. O wizard e o DP cobrem 59/60 em fixo, e o caso duração existente cobre 9 h. `app/escala/models.py:757` · `app/escala/models.py:764` · `app/escala/models.py:799` · `app/escala/tests/test_hpd_art71.py:225` · `app/escala/tests/test_hpd_art71.py:245` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:53` |
| **D3** | **Entregue.** A segunda janela usa a ordem e os limites com segundos, aceita contiguidade inclusive na virada e mede a pausa em minutos pelo juiz. Os testes cobrem sobreposição, contiguidade e o segundo que ultrapassa a saída. `app/escala/models.py:725` · `app/ponto/juiz_batida.py:153` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:464` |
| **D4** | **Entregue para a recusa contratada em `full_clean()` e `save()`.** A chamada ao medidor fica depois da decisão de piso. `'abc'` em 240 e 480 minutos produz somente o erro `invalid` de `intervalo_duracao_min`. A alteração colateral em `clean()` direto é o bloqueio 2. `app/escala/models.py:609` · `app/escala/models.py:921` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486` |
| **D5** | **Entregue.** Wizard 59/60 em folga e `'01'`, GET com `update()` legado, sobreposição e contiguidade com segundos, contenção da segunda pausa e `'abc'` nos dois comprimentos. Contra c39 o anexo registra 2 falhas de POST, 1 de GET, 6 de geometria e 4 erros de duração. O `ValueError` explica os quatro erros por leitura do caminho antigo. Tracebacks completos [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:464` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:665` · `app/escala/tests/test_hpd_art71.py:245` · `x_red_recorte.txt:64` |
| **D6** | **Parcial.** Os bloqueios 1 e 2 mudam aceites fora dos três exemplos da cura. O delta preserva as asserções da c39. O leitor de faixa continua delegando a `_parse_hora()` e as chaves vêm de `CelulaDia.chaves_do_turno()`. `x_diff_c39_c40.patch:1` · `app/escala/models.py:214` · `app/escala/models.py:679` · `app/escala/models.py:1793` · `app/escala/tests/test_horarios_por_dia.py:89` · `app/escala/tests/test_celula_segundo_intervalo.py:209` |
| **D7** | **Entregue no delta.** A mudança de produção da c40 fica no modelo. Escrita parcial, CSV, saneamento de chaves, geometria geral do HPD, SDF/CCT, motor e célula ficaram no recorte de fila. Os controles de CSV, chave legada e leitura histórica continuam presentes. `x_diff_c39_c40.patch:1` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:704` · `app/escala/tests/test_hpd_art71.py:203` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:185` |
| **D8** | **Entregue.** O delta reporta 103 adições e 150 remoções em `models.py`, saldo de −47. A validação usa o gerador e os leitores existentes, sem novo `except` no delta. `x_entrega_c40.md:7` · `x_diff_c39_c40.patch:1` · `app/escala/models.py:609` · `app/escala/models.py:753` |
| **D9** | **Parcial**, pelo bloqueio 3. Provas dos alvos dos patches, respectivamente GET do integral, POST e GET do HPD integral, geometria com segundos e erro de duração. Morte observada [nao verificado]. `app/escala/tests/test_hpd_art71.py:245` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:665` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486` |

**Os três bloqueios da c39 estão fechados nos casos do laudo.** O HPD explícito de 24 h com 59 em folga ou em `'01'` agora recusa no wizard e aparece uma vez por entrada no GET. Com 60 o POST grava e o GET retira os avisos. A sobreposição de 59 segundos agora recusa por geometria. A base recusava aquele `30+30` pelo piso do primeiro par de 30. A c39 aceitava pela soma e pelo truncamento. A duração `'abc'` perde o `ValueError` nas duas portas completas. Os bloqueios acima tratam de caminhos adicionais. `app/escala/models.py:609` · `app/escala/models.py:743` · `app/escala/models.py:759` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:486` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:665` · `app/escala/tests/test_hpd_art71.py:245` · `x_laco_c39.md:8`

## Ordem, aceites e quadro

| Caminho | Comparação |
|---|---|
| **Ordem de `clean()`, `full_clean()` e `save()`** | Semanal → forma e piso explícito de cada HPD na ordem do mapa → piso antecipado do padrão → geometria original do primeiro par → tipo-base e hierarquia → colisão → geometria da segunda pausa → guarda longa. A base terminava suas verificações de modelo na hierarquia. A c39 já tinha as verificações posteriores e deixava o HPD integral para a guarda longa. A c40 antecipa o integral explícito conforme D2. `clean()` usa o modo da instância. `save()` deriva o modo e chama `full_clean()` antes de persistir. O Admin deriva antes de validar o formulário. As exceções de compatibilidade demonstradas estão nos bloqueios 1 e 2. `x_diff_base_c40.patch:1` · `x_diff_c39_c40.patch:1` · `app/escala/models.py:356` · `app/escala/models.py:753` · `app/escala/models.py:832` · `app/escala/models.py:886` · `app/escala/admin.py:8` |
| **Padrão, janela, duração e flag** | Até 240, piso zero. De 241 a 360, piso 15 onde a base já julgava e só o primeiro par escalar conta. Acima de 360, piso 60, soma dos dois pares escalares completos e tipados quando existe o primeiro, e zero onde falta janela fixa aplicável. Em duração vale o declarado aplicável, com a exceção do bloqueio 1. A flag dispensa apenas 60 e a geometria continua valendo. O padrão integral fixo explícito soma mesmo sob sete HPDs. Sem pausa padrão e com sete HPDs cobrindo a jornada, permanece o aceite. `app/escala/models.py:6` · `app/escala/models.py:594` · `app/escala/models.py:720` · `app/escala/models.py:779` · `app/escala/models.py:792` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:227` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:282` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:355` |
| **HPD, calendário e legado** | O par explícito conserva a posição na ordem do mapa, inclusive com chave inteira, `'01'` ou folga. A jornada longa sem pausa usa o dia nominal. 12x36 e 24x48 admitem qualquer weekday nessa guarda, semanal consulta o CSV, 5x2/6x1 seguem a folga do cadastro e personalizado usa presença no mapa canônico da guarda. A leitura operacional segue com chave textual em `eh_dia_trabalho()` personalizado e textual/inteira em `_override_do_dia()`. Colisão canônica inteira/textual segue recusada depois dos pisos explícitos. Os seis HPDs falsos continuam aceitos e `{'0': None}` conserva presença operacional e recusa de forma. `app/escala/models.py:231` · `app/escala/models.py:671` · `app/escala/models.py:700` · `app/escala/models.py:799` · `app/escala/models.py:939` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:139` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:789` · `app/escala/tests/test_hpd_art71.py:305` |
| **Pontas vazias, texto, iguais e segundos** | O escalar sem uma ponta não produz jornada para o piso, e a escrita completa exige as pontas do turno. Meio par escalar não forma janela. HPD exige `hi` e `hf`, e as duas pontas da pausa quando há uma delas. Hora escalar rejeitada mantém o erro de campo em validação completa e o do formulário no Admin. O HPD aceita segundos e identifica o dia na recusa de conversão. Pontas iguais e `07:00:59→07:00:00` medem 1440 na c39/c40 e mediam zero na base. `07:00:00→07:00:59` mede zero. A geometria histórica do primeiro par ainda recusa o retorno à entrada. `x_diff_base_c40.patch:1` · `app/escala/models.py:49` · `app/escala/models.py:641` · `app/escala/models.py:689` · `app/escala/models.py:708` · `app/escala/models.py:770` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:248` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:688` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:746` |

**Decisões anteriores.** Permanecem o derivador único usado pelo Admin e pelo modelo, o piso 15 mesmo com a flag, a ordem piso/colisão, os HPDs falsos, a vigência inclusiva, a denúncia de CSV curto ilegível no DP e os limites 360/361. Continuam as testemunhas de padrão integral com zero ou sete HPDs por Admin, wizard, derivação e GET. O preparo da c37 permanece no recorte verde. A medição única da pausa e a régua de segundos da c38 sobrevivem, ressalvados os bloqueios 1 e 2. A reposição exata das fixtures da c14 e a entrega histórica integral do pacote D23 [nao verificado]. `app/escala/admin.py:8` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:139` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:227` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:282` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:530` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:643` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:261` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:303` · `x_red_recorte.txt:2`

**Escrita × DP.** O quadro usa modo gravado, filtra piso 60, exige perfil DP ou alias e traz uma linha por PK com vínculo vigente. Por desenho, a escrita pode recusar piso 15 ou geometria enquanto o quadro omite o tipo. Exemplo da própria c40 é o `30+30` com sobreposição de segundos. No sentido inverso, a semanal curta com `'0,1,'` grava e o DP lista o diagnóstico. Uma edição de legado pode também derivar outro modo e salvar com janela suficiente, enquanto o estado anterior aparecia no quadro. A omissão indevida adicional é o bloqueio 1. Dois vínculos não repetem a linha. As chaves `'1'` e `'01'` podem repetir o texto `Ter` dentro da mesma linha, pois são duas entradas declaradas com o mesmo rótulo. Isso já ocorria na c39 para pares comuns. Para integrais, a c40 passa a exibir ambas ao cumprir D2. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/colaboradores/mixins.py:79` · `app/colaboradores/mixins.py:184` · `app/escala/models.py:700` · `app/escala/models.py:761` · `app/relatorios/pendencias.py:138` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:439` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:704` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202`

## Portas, unidades e efeitos

| Campos e funções | Escritores e leitores |
|---|---|
| **Pontas do turno, quatro pontas de pausa, HPD, modo, duração e flag** | Wizard e Admin escrevem horas civis. O wizard recebe também a duração em minutos e o HPD indexado por weekday. O Admin expõe a flag booleana. Cópia leva as pontas, usa defaults para HPD, duração e flag omitidos. Derivação clona o registro e aplica ajustes. O modelo grava o modo derivado. A guarda lê minutos brutos do turno e minutos declarados de pausa. O wizard deriva `minutos_jornada` líquidos onde aplicável. DNA lê os marcos do dia do turno, o modo e o número gravado. A ata lê a flag. `app/escala/models.py:49` · `app/escala/models.py:102` · `app/escala/models.py:202` · `app/escala/models.py:708` · `app/escala/models.py:915` · `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:207` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/services/cadastro_tipo.py:281` · `app/escala/services/cadastro_tipo.py:393` · `app/escala/services/cadastro_tipo.py:425` · `app/ponto/management/commands/gerar_celulas.py:88` · `app/ponto/juiz_batida.py:438` |
| **Ciclo, CSVs, tipo-base, pai, nível, identidade e vigência** | Wizard/Admin e os serviços de cópia e derivação abastecem o cadastro. O modelo gera código e nível e valida pai e tipo-base. O aceite de folga escreve pelo wizard de serviço. A guarda usa weekday nominal. O vínculo e o gerador usam o dia civil real, com âncora, folgas e célula. A porta de vínculo escreve tipo, início, fim e `ativa`. O GET lê vigência na data local e mostra código, descrição, editabilidade e ocorrências. A data fixa da guarda serve para consultar weekdays e entra no censo de datas. `app/escala/views_wizard.py:44` · `app/escala/services/cadastro_tipo.py:262` · `app/escala/models.py:362` · `app/escala/models.py:798` · `app/escala/models.py:886` · `app/escala/models.py:1203` · `app/escala/models.py:1386` · `app/chamados/services/limbo_folgas.py:91` · `app/colaboradores/services/vinculo.py:289` · `app/colaboradores/services/vinculo.py:839` · `app/escala/views.py:121` · `app/templates/escala/tipos_lista.html:39` · `app/core/datas_cravadas.py:39` · `app/core/datas_cravadas.py:130` |
| **Chamadores das funções alteradas ou removidas** | `_candidatas_piso_legal()` atende `clean()`, a projeção e o validador HPD mantido para o teste W6x1. `_horarios_para_validar`, tipagem, geometria, hierarquia, colisão, medida bruta e seletor de pausa são internos. `_piso_padrao`, `_intervalos_longos_descobertos`, `_minutos_desde` e `_hpd_declara_intervalo` saíram e ficaram sem referências vivas encontradas. O derivador de modo tem `save()` e Admin como chamadores. `_parse_hora()` continua respondendo aos marcos e à régua do espelho. A projeção chega à lista pela view e por `pendencias`. `app/escala/models.py:214` · `app/escala/models.py:241` · `app/escala/models.py:335` · `app/escala/models.py:356` · `app/escala/models.py:667` · `app/escala/models.py:753` · `app/escala/models.py:825` · `app/escala/tests/test_w6x1_horario_por_dia.py:43` · `app/escala/utils.py:275` · `app/escala/views.py:128` · `app/relatorios/pendencias.py:138` · `x_diff_c39_c40.patch:1` |
| **Ata, motor, espelho e folha** | O ramo histórico de `intervalo_cadastrado()` continua sendo chamado sem dia pelo motor, calculador, alimentação, `diff_calculador` e leitura inicial da ata. O62 passa `celula.data`. `piso_intervalo_art71()` ainda é chamado no calculador e no motor com a mesma tabela. Cadastro × realidade e motor leem a ata. A exportação consulta `periodos_do_dia(c, None)` e o histórico serve o TXT gravado. Para o mesmo dado persistido, a comparação dos caminhos não mostra mudança de dia de trabalho, DNA, espelho ou número de folha. Uma edição aceita pode regenerar pela porta existente, que barra os dias exportados. Diferença efetiva na sonda [nao verificado]. `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:375` · `app/ponto/juiz_batida.py:417` · `app/ponto/motor_calculo_v2.py:664` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/calculador/periodo.py:208` · `app/ponto/calculador/periodo.py:514` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/calculador/alimentacao.py:579` · `app/ponto/management/commands/diff_calculador.py:170` · `app/escala/services/cadastro_realidade.py:300` · `app/escala/services/cadastro_tipo.py:325` · `app/ponto/portas/celula.py:332` · `app/folha/export.py:1276` · `app/folha/views.py:536` |

**Sonda e 500.** A sonda tem 407 tipos, 48 mapas sem conteúdo aberto, 63 flags, `548` com pausas `85+85` e sem sobreposição apontada, e `590` em `fixo`, com zero minutos e flag desligada. A jornada aplicável, o conteúdo dos

[truncado em 20000 de 26699 caracteres]

## 12/12 23:23 · sessao f2de7d9cb626 · PAR-PELO-TURNO · construtor · origem=Code

Implementei D2 a D5, acrescentei os dois REDs pedidos e entreguei os oito patches de mutação. Na execução em memória, 17 testes passaram e cada mutante derrubou a asserção esperada. [Relatório da entrega](/home/ronald/wt-codex-par-pelo-turno-231336/app/r.md:1) [nao verificado]

**Dois testes da base ficaram vermelhos e foram preservados.** [nao verificado]

- **D2.** O selo da ata de seis marcas espera uma troca no contador. O juiz já entregava o mesmo par com as mesmas pausas, então D2 registra zero trocas. [Asserção](/home/ronald/wt-codex-par-pelo-turno-231336/app/ponto/tests/test_premarcacao_sem_marcos.py:178)
- **D3.** O caso 4b espera 146 min trabalhados e 90 fora. Com D3, o resultado é 236 trabalhados, zero fora e uma ponta de 90 min para a Gestão. [Asserção](/home/ronald/wt-codex-par-pelo-turno-231336/app/ponto/tests/test_par_pelo_turno_p1.py:124)

| Mutante | Asserção que caiu |
| --- | --- |
| D2 repõe a ata sobre trecho já julgado | O par do juiz até 13:00 é substituído pelo envelope até 16:00. `app/ponto/tests/test_par_pelo_turno_he_c14.py:132` |
| D2 conserva sempre | O selo de inversão recebe dois fragmentos e exige um par fechado. `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:106` |
| D3 volta a recortar o par inteiro pós-marco | Os 239,23 min trabalhados caem a zero. `app/ponto/tests/test_par_pelo_turno_he_c14.py:149` |
| D3 conserva toda saída pós-marco | O controle 12:00–14:00 passa de `(60, 60, None)` a `(120, 0, 60)`. `app/ponto/tests/test_par_pelo_turno_he_c14.py:171` |
| D4 aceita o template com DNA sem marco próprio | Os 721,24 min trabalhados caem a 1,55. `app/ponto/tests/test_par_pelo_turno_he_c14.py:202` |
| D4 ignora o marco próprio | O controle passa de `(720, 540, 30)` a `(750, 570, 0)`. `app/ponto/tests/test_par_pelo_turno_he_c14.py:223` |
| D5 permite herança nas duas bordas de C9 | Os três pares ficam em 31/10. `app/ponto/tests/test_par_pelo_turno_he_c14.py:273` |
| D5 remove a herança geral | O par comum de 300 min vai para 21/11. `app/ponto/tests/test_par_pelo_turno_he_c14.py:254` |

A execução normal parou na importação de `django.test`. Suíte oficial, DIFF de frota e certificação pelo Code e pelo opus ficam [nao verificado]. [Verificação local](/home/ronald/wt-codex-par-pelo-turno-231336/app/r.md:42) [nao verificado]

## 12/12 23:12 · sessao 272f0a4f549c · PAR-PELO-TURNO · construtor · origem=Code

**PAR-PELO-TURNO he_c14 ficou bloqueada em quatro decisões.** Entreguei D1 e D6, os REDs de D7 e três patches de mutação. D2 a D5 aguardam aval explícito para editar o motor. D2 também contraria o selo de inversão, que exige a substituição com o mapa de pares julgados vazio. [r.md](/home/ronald/wt-codex-par-pelo-turno-230107/app/r.md:1)

Na execução local em memória, D1 fechou um turno inteiro nos dois casos de pausa incompleta. A asserção das bordas falhou na base e com o mutante que retira o tratamento da luz isolada. O mutante amplo de D3 fez o controle passar de 60 para 120 minutos trabalhados. O de D5 deslocou os 300 minutos do controle comum para o dia seguinte. Os quatro patches inversos restantes aguardam as curas correspondentes. [Mutantes e asserções](/home/ronald/wt-codex-par-pelo-turno-230107/app/r.md:37)

Ruff `B023,F` passou. A execução normal parou no import de `django.test`. A suíte e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [Verificação](/home/ronald/wt-codex-par-pelo-turno-230107/app/r.md:49) [nao verificado]

_2633 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
