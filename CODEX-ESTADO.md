# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 05:24** · publicado em **13/12/2026 05:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 05:24 · sessao 3a7d5ca765e5 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: ABONO-PARCIAL-TETO | onde: app/ponto/services/dia_pago.py:431

**ABONO-PARCIAL-TETO vem primeiro.** A sonda fornecida registra **11 colaboradores, 13 dias e 2.048 minutos** de diferença no abono do dia pago, com zero rubricas alteradas no TXT da competência 11. Na cópia, a conta ainda atribui à ausência parcial todo o saldo entre previsto e realizado. O alcance atual fica [nao verificado]. `x_abertas.txt:2301`, `app/ponto/services/dia_pago.py:421–431`

Li a cópia em modo somente leitura. A identidade Git do hash, a execução dos testes, a produção atual e a cobertura integral das demais linhas do anexo ficam [nao verificado]. A ordem abaixo é minha priorização. A abertura continua condicionada à medida de colaboradores e dias e à regra dos dez colaboradores. `CLAUDE.md:225–230` [nao verificado]

## Próximas entradas, por valor para o cliente

### 1. ABONO-PARCIAL-TETO

- **Causa e referência.** `por_dia_da_grade` usa todo o saldo do dia para abonar uma ausência parcial. A apuração da pontualidade já distingue parcial com período e crédito sem período. O fechamento consome o mapa, grava o total mensal e o encaminha à lavra de `DiaPago`. O retrato de competência exportada também chama a mesma função. `app/ponto/services/dia_pago.py:399–437`, `app/ponto/services/dia_pago.py:497–514`, `app/ponto/services/credito_parcial.py:15–70`, `app/ponto/services/fechamento.py:1306–1309`, `app/ponto/services/fechamento.py:1427–1441`
- **Entrada.** Cadastro e aviso deixam a conta errada. Cura proposta em `app/ponto/services/dia_pago.py`, com a cobertura parcial vencedora fornecida pelos dois chamadores, e teste de `DiaPago`. **Mão única.** O dossiê registrou zero perguntas de lei para o recorte. RED com parcial de 30 min em saldo de 180, parcial com saldo menor que 30, dia inteiro e igualdade entre total mensal e soma das linhas. A sonda mede o excedente sobre a duração positiva declarada. `app/docs/RELATO.md:6328–6332`, `app/ponto/turnos.py:2876–2898`, `CLAUDE.md:159–167`

### 2. DESLIGADO-PORTA-DO-CHAMADO

- **Causa e referência.** `criar` e o ramo de nascimento de `abrir` ainda podem gravar chamado acionável sem consultar o estado de desligamento. O veto da régua cobre o universo de furo e turno com dia identificável. O renascimento automático já recusa situação diferente de `ativo`, e o disparador já usa `esta_desligado`. No desligamento, a cascata pula disputa com resposta sem veredito. O S89 já tem natureza de auditoria. O anexo registra **437 chamados de 259 desligados**. Dias e passivo atual [nao verificado]. `x_abertas.txt:2340`, `app/chamados/models.py:1002–1046`, `app/chamados/models.py:1072–1086`, `app/chamados/models.py:1114–1167`, `app/chamados/models.py:1193–1218`, `app/chamados/management/commands/disparar_perguntas_competencia.py:44–72`, `app/colaboradores/services/desligamento.py:201–246`, `app/chamados/catalogo/natureza.py:19–38`
- **Entrada.** O cadastro já contém o estado que a porta precisa consultar. Aviso deixa a cobrança acionável. Cura em `app/chamados/models.py`, `app/colaboradores/services/desligamento.py` e testes de abertura e cascata. **Mão única** pela mudança de estado e pelo risco de corrida com a efetivação. O corte já define nascimento, reabertura humana com motivo e destino da pergunta. O passivo tem portão próprio de reversão. RED com desligado, afastado, aviso prévio ainda vigente, S89 informativo, resposta sem veredito e abertura concorrente com a efetivação. `app/colaboradores/services/desligamento.py:26–48`, `app/docs/PROMPTS.md:3163`, `app/docs/BACKLOG.md:2035`, `app/docs/RELATO.md:6230`, `CLAUDE.md:159–167`

### 3. ESPURIA-TELA-RETRATADA-UM-JEITO

- **Causa e referência.** O espelho web usa o universo apurável como lista de marcações, e a API v2 reaproveita essa lista. O PDF já lê `marcacoes_cruas_por_dia` e rotula a retratada. O calendário também a exibe, com agrupamento civil. A escrita da retratação passa pela porta de `Batida`. Colaboradores e dias [nao verificado]. `x_abertas.txt:2264`, `app/ponto/registro_batida.py:377`, `app/ponto/services/espelho.py:1058`, `app/templates/ponto/espelho.html:154–159`, `app/api/views.py:1338`, `app/api/views.py:1416–1440`, `app/relatorios/pdf_espelho.py:259–265`, `app/relatorios/pdf_espelho.py:562–582`, `app/colaboradores/services/calendario.py:373–378`
- **Entrada.** Aviso ou cadastro deixam a marca ausente. Usar a projeção crua existente nas marcações web, na API e no calendário, com o PDF como referência. Arquivos `app/ponto/services/espelho.py`, `app/templates/ponto/espelho.html`, `app/api/views.py`, `app/colaboradores/services/calendario.py` e testes das respectivas cascas. **Mão única.** L-002 e o contrato da projeção crua respondem. RED com dia que só tem retratada, saída na madrugada, desfazer e mesmas horas apuradas. A renderização do cliente nativo fica [nao verificado]. `app/docs/LEIS.md:60`, `app/ponto/turnos.py:3001–3009`, `app/ponto/turnos.py:3126–3146`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:82–104`, `CLAUDE.md:159–167`

### 4. LOST-UPDATE-AUSENCIA

- **Causa e referência.** Editar ou rederivar chama `save()` integral sobre a instância recebida. Um anexo ou estado gravado depois da leitura pode voltar ao valor antigo. `anexar_documento` e `mudar_estado` já limitam suas próprias colunas. A edição vem da tela, a rederivação vem do comando e o painel lê o anexo da linha. Prova direta para `documento` e `status`. As seis colunas `atestado_*` citadas no anexo e as corridas consumadas ficam [nao verificado]. `x_abertas.txt:2660`, `app/ponto/services/ausencia.py:643–660`, `app/ponto/services/ausencia.py:975–989`, `app/ponto/services/ausencia.py:1017–1027`, `app/ponto/services/ausencia.py:1743–1756`, `app/ponto/views.py:3033`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:45–50`, `app/templates/ponto/partials/painel_ausencia.html:71–93`
- **Entrada.** Validação e aviso deixam a corrida aberta. Reler e travar na porta, gravar os campos do ato e incluir as derivações que o modelo precisa persistir. Cura em `app/ponto/services/ausencia.py` e teste de concorrência em `app/ponto/tests/`. **Mão única.** L-007 responde. RED em duas ordens para anexo e aprovação concorrentes, com preservação do documento, estado, fim derivado e invalidação das competências antiga e nova. A sonda conta exposição, inclusive o recorte específico do comando. `app/ponto/models.py:881–920`, `app/ponto/services/ausencia.py:660–674`, `app/docs/LEIS.md:65`, `CLAUDE.md:159–167`

### 5. AVISO-ABONO-EM-DIA-TRABALHADO

- **Causa e referência.** A porta web aprova a ausência e monta avisos de afastamento e acúmulo de atestados, sem perguntar se aquele dia tem batida apurável. Já existem o catálogo vigente, o juiz de batidas apuráveis e o mapa de dia da batida. O anexo registra **21 dias** na medida inicial. Colaboradores distintos [nao verificado]. `x_abertas.txt:2884–2885`, `app/ponto/views.py:2633–2643`, `app/ponto/views.py:2669–2689`, `app/ponto/catalogo/ausencias.py:293`, `app/ponto/turnos.py:3001–3036`
- **Entrada.** **Aviso na origem**, sem bloquear o lançamento, conforme o corte. Reusar a mesma checagem para o sentinela do DP. Cura em `app/ponto/views.py`, no serviço que hospedar a checagem compartilhada e no teste da tela. **Mão única** pelos caminhos. Lei de produto respondida. RED com batida apurável, só retratada, saída de madrugada pertencente à véspera e gravação permitida mesmo com aviso. `app/docs/PROMPTS.md:3418`, `app/ponto/views.py:2684–2689`, `app/ponto/turnos.py:3001–3036`, `bin/mao_unica.py:199–237`

### 6. BO-ROTULO-GLPI-SELETOR-MORTO

- **Causa e referência.** O detalhe integrado oferece mudança de estado, mas o POST grava só o comentário no GLPI. O fluxo local já tem uma ação com transição e juiz de permissão. O `followup` integrado é o escritor da nota, e o detalhe é o leitor que oferece o seletor. Tentativas e estado remoto [nao verificado]. `x_abertas.txt:2699`, `app/templates/chamados/detalhe.html:119–143`, `app/chamados/views.py:270–307`, `app/chamados/glpi_client.py:219–228`, `app/chamados/services/acoes_chamado.py:292–331`, `app/chamados/models.py:132–145`
- **Entrada.** A saída simples é retirar o seletor morto, com o aval próprio registrado. Isso deixa o formulário prometer apenas o envio do comentário. Para oferecer transição real no GLPI, falta decidir autoridade e tratamento da falha entre nota e mudança de estado. Cura simples em `app/templates/chamados/detalhe.html` e teste web em `app/chamados/tests/`. **Mão dupla.** RED com gestor vendo o formulário sem seletor e comentário enviado uma vez. A sonda conta tickets locais vinculados expostos ao formulário. `x_abertas.txt:2699`, `app/docs/LEIS-UI.md:39–49`, `app/chamados/views.py:250–268`, `bin/mao_unica.py:199–237`

### 7. FDS-C7-AUS03-ATESTADO-EM-FOLGA

- **Causa e referência.** O overlay troca `folga` por `ausencia` para atestado. O cartório grava o tipo na ata e `grade_da_celula` o devolve antes de olhar a flag `trabalha`. A regra de dinheiro já limita o efeito do atestado a dia de trabalho. O teste existente pede `folga`, previsto zero e abono zero, mas está marcado `skip`. O anexo registra **9 colaboradores e 22 dias**. `x_abertas.txt:2348`, `app/escala/utils.py:1329–1346`, `app/ponto/services/cartorio.py:763–779`, `app/escala/services/leitor_celula.py:517–550`, `app/docs/LEIS.md:123`, `app/ponto/tests/test_inventario_ausencia.py:68–87`
- **Entrada.** Pelo número fornecido, fica na lista do DP até a sonda ultrapassar o limiar ou provar dinheiro errado já exportado [nao verificado]. Cadastro e aviso preservam o atestado, mas deixam a classificação errada. Se passar pelo portão, cura no overlay de `app/escala/utils.py` e no teste já existente, **mão única** pelo efeito na ata e na projeção de folha. L-089 responde pelo efeito zero. A exposição de eventual saldo de atestado segue como pergunta separada registrada. RED com 12x36 em folga, plantão vizinho com atestado e falta em folga. `CLAUDE.md:225–230`, `app/docs/FILA.md:24`, `app/docs/FILA.md:54`, `app/ponto/tests/test_inventario_ausencia.py:68–87`

### 8. REVERTER-LEITOR-JANELAS

- **Causa e referência.** A volta grava `dna/revertida`, mas o leitor de janelas exige `desde/ate` e descarta a linha. A mesma volta já grava `regenerada_em`, e o juiz prioriza esse carimbo da célula. A lacuna demonstrada é no caminho de fallback. A fila do admin e o reconciliador consomem o juiz. Ocorrências com efeito atual [nao verificado]. `x_abertas.txt:2726`, `app/ponto/portas/celula.py:929–961`, `app/escala/services/regeneracao.py:55–69`, `app/escala/services/regeneracao.py:108–155`, `app/escala/services/regeneracao.py:165–185`, `app/chamados/reconciliador.py:628`
- **Entrada.** Cadastro e aviso deixam a trilha ilegível para o fallback. Medir antes de abrir. Se houver alcance, registrar a data estruturada na volta e ensinar o leitor a aceitar a janela unitária. Arquivos `app/ponto/portas/celula.py`, `app/escala/services/regeneracao.py` e `app/escala/tests/test_cobranca_orfa_regeneracao.py`. **Mão única.** A precedência entre carimbo e janela já está definida. RED com célula sem carimbo, carimbo que prevalece, chamado posterior à volta e trilha legada sem data recuperável. `app/docs/JUIZES.md:49–54`, `app/escala/services/regeneracao.py:108–124`, `CLAUDE.md:159–167`

## Sonda ORM somente leitura

Cole no shell Django do tenant. O exemplo usa competência 11/2026 para o abono e 21/10–20/11 para as demais consultas. `dias` conta datas distintas, e `colab_dias` conta pares distintos. A sonda imprime somente agregados. Para corridas, cliques e notificações, o estoque permite medir exposição. Ocorrências históricas e execução da sonda [nao verificado]. `app/manage.py:9`, `app/config/settings/saas.py:83–85`, `app/folha/export.py:47`, `app/chamados/views.py:291–307`, `app/ponto/services/ausencia.py:659`

```python
import re
from collections import defaultdict
from datetime import date, timedelta

from django.db import connection, transaction
from django.db.models import F, Q

from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.catalogo.motor import VIVOS
from chamados.catalogo.natureza import eh_acionavel
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador
from colaboradores.models import Colaborador
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from escala.services.leitor_celula import grade_da_celula
from escala.services.regeneracao import (
    carimbos_de_reescrita, cobranca_orfa, janelas_de_regeneracao,
)
from folha.export import grade_do_fechamento, janela_competencia
from ponto.catalogo.ausencias import ABONA, EM_ABERTO_VIVOS, efeito_vigente
from ponto.models import Ausencia, Batida, FechamentoMensal
from ponto.services.credito_parcial import parciais_pagas_por_dia
from ponto.services.dia_pago import por_dia_da_grade
from ponto.turnos import (
    batidas_apuraveis, cobertura_ausencia_periodo, dia_das_batidas,
    dias_da_ausencia, marcacoes_cruas_por_dia,
)

INI, FIM = date(2026, 10, 21), date(2026, 11, 20)

def totais(pares):
    pares = set(pares)
    return {
        "colaboradores": len({cid for cid, _ in pares}),
        "dias": len({dia for _, dia in pares}),
        "colab_dias": len(pares),
    }

# app/ponto/services/dia_pago.py:421–431 | app/ponto/services/credito_parcial.py:15–32
def abono_parcial(mes, ano):
    pares, minutos = set(), 0
    qs = FechamentoMensal.objects.filter(mes=mes, ano=ano)
    for fechamento in qs.select_related("colaborador__empresa").iterator():
        c = fechamento.colaborador
        ini, fim = janela_competencia(c.empresa, mes, ano)
        parciais = parciais_pagas_por_dia(c, ini, fim)
        if not parciais:
            continue
        cobertura = cobertura_ausencia_periodo(c, ini, fim, para="folha")
        abono, _, _ = por_dia_da_grade(grade_do_fechamento(fechamento))
        for dia, linhas in parciais.items():
            vencedora = cobertura.get(dia)
            if vencedora is None or vencedora not in linhas or vencedora.minutos <= 0:
                continue
            excedente = abono.get(dia, 0) - vencedora.minutos
            if excedente > 0:
                pares.add((c.pk, dia))
                minutos += excedente
    return {**totais(pares), "minutos_acima_da_duracao_declarada": round(minutos, 2)}

# app/chamados/models.py:900,1121 | app/colaboradores/services/desligamento.py:26–48
def desligado(ini, fim):
    qs = ChamadoColaborador.objects.filter(
        esta_desligado(filtro=True, relacao="colaborador"),
        status_local__in=VIVOS,
    ).select_related("celula")
    pares, sem_dia = set(), set()
    for ch in qs.iterator():
        if not eh_acionavel(ch.modulo_origem):
            continue
        dia = dia_do_fato(ch, fortes=True)
        if dia is None:
            sem_dia.add(ch.colaborador_id)
        elif ini <= dia <= fim:
            pares.add((ch.colaborador_id, dia))
    return {"acionaveis_com_dia": totais(pares), "colabs_sem_dia_forte": len(sem_dia)}

# app/ponto/turnos.py:3126–3146 | app/ponto/services/espelho.py:1058
def retratada(ini, fim):
    ids = Batida.objects.filter(retratada_em__isnull=False).order_by().values("colaborador_id")
    pares = set()
    for c in Colaborador.objects.filter(pk__in=ids).iterator():
        for dia, marcas in marcacoes_cruas_por_dia(c, ini, fim).items():
            if any(b.retratada_em is not None for b in marcas):
                pares.add((c.pk, dia))
    return totais(pares)

# app/ponto/services/ausencia.py:614–659,1743–1756
# app/ponto/management/commands/curar_ausencia_sem_fim.py:28–50
def ausencia_concorrente(ini, fim):
    editaveis, rederivaveis = set(), set()
    qs = Ausencia.objects.filter(data__lte=fim).exclude(tipo="ferias")
    for a in qs.only("colaborador_id", "tipo", "data", "data_fim", "dias_corridos", "status").iterator():
        editaveis.update((a.colaborador_id, d) for d in
                         dias_da_ausencia(a.tipo, a.data, a.data_fim, ini, fim))
        if (a.status != "rejeitada" and a.data_fim is None
                and (a.dias_corridos or 0) > 1 and a.tipo not in EM_ABERTO_VIVOS):
            fim_derivado = a.data + timedelta(days=a.dias_corridos - 1)
            rederivaveis.update((a.colaborador_id, d) for d in
                               dias_da_ausencia(a.tipo, a.data, fim_derivado, ini, fim))
    return {"edicao": totais(editaveis), "rederivacao": totais(rederivaveis)}

# app/ponto/views.py:2633–2643,2669–2689 | app/ponto/turnos.py:3001–3036
def aviso_abono(ini, fim):
    qs = Ausencia.objects.filter(status="aprovada", data__lte=fim,
                                 registrado_por_id__isnull=False).exclude(
                                     registrado_por_id=F("colaborador__usuario_id"))
    qs = qs.filter(Q(data__gte=ini) | Q(data_fim__gte=ini) | Q(data_fim__isnull=True))
    dias_abonados = defaultdict(set)
    for cid, tipo, data, fim_a in qs.values_list("colaborador_id", "tipo", "data", "data_fim").iterator():
        if efeito_vigente(tipo) == ABONA:
            dias_abonados[cid].update(dias_da_ausencia(tipo, data, fim_a, ini, fim))
    pares = set()
    for cid, dias in dias_abonados.items():
        if not dias:
            continue
        pelo_id = dia_das_batidas(cid, ini, fim)
        vivas = batidas_apuraveis(cid).filter(pk__in=pelo_id.keys())
        pares.update((cid, pelo_id[pk]) for pk in vivas.values_list("pk", flat=True).iterator()
                     if pelo_id[pk] in dias)
    return totais(pares)

# app/templates/chamados/detalhe.html:119–143 | app/chamados/juizes.py:90–145
def seletor_glpi(ini, fim):
    qs = ChamadoColaborador.objects.filter(
        ticket_id_glpi__isnull=False, colaborador_id__isnull=False,
    ).exclude(status_local="fechado").select_related("celula")
    pares, sem_dia = set(), set()
    for ch in qs.iterator():
        dia = dia_do_fato(ch, fortes=True)
        if dia is None:
            sem_dia.add(ch.colaborador_id)
        elif ini <= dia <= fim:
            pares.add((ch.colaborador_id, dia))
    return {"expostos_com_dia": totais(pares), "colabs_sem_dia_forte": len(sem_dia)}

# app/escala/services/leitor_celula.py:487–550 | app/ponto/turnos.py:2876–2898
def atestado_folga(ini, fim, empresa_id):
    qs = CelulaDia.objects.filter(
        colaborador__empresa_id=empresa_id, data__range=(ini, fim),
        trabalha=False, ata__tipo_dia="ausencia",
    ).select_related("colaborador")
    pares = set()
    for cel in qs.iterator():
        c, dia = cel.colaborador, cel.data
        ec = vinculo_do_dia_carregado(c.pk, dia)
        if ec is None or ec.tipo_escala.tipo_ciclo != TipoEscala.CICLO_12x36:
            continue
        a = cobertura_ausencia_periodo(c, dia, dia, para="folha").get(dia)
        if a is not None and a.tipo == "atestado":
            linha, = grade_da_celula(c, dia, dia, celulas={dia: cel})["dias"]
            if linha["tipo_dia"] == "ausencia":
                pares.add((c.pk, dia))
    return totais(pares)

# app/ponto/portas/celula.py:954–961 | app/escala/services/regeneracao.py:55–69,108–155
def reversao(ini, fim):
    marcadas, contadas_depois = set(), set()
    extras = defaultdict(list)
    logs = LogAuditoria.objects.filter(
        modelo="EscalaColaborador", acao="regenerar_celulas_vinculo",
        valor_depois__revertida=True,
    )
    donos = dict(EscalaColaborador.objects.filter(
        pk__in=logs.order_by().values("objeto_id"),
    ).values_list("pk", "colaborador_id"))
    for ec, descricao, ts in logs.values_list("objeto_id", "descricao", "criado_em").iterator():
        m = re.match(r"^celula (\d{4}-\d{2}-\d{2}) REVERTIDA", descricao)
        if m and ec in donos:
            dia, cid = date.fromisoformat(m[1]), donos[ec]
            if ini <= dia <= fim:
                extras[cid].append((ts, dia, dia))
                mar

[truncado em 20000 de 24859 caracteres]

## 13/12 05:24 · sessao 97877b03c278 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: REG-EXTERNA-CARIMBO-SEM-PLANTIO | onde: app/chamados/services/regularizacao_ext.py:195

A regularização externa é a primeira para medir. A porta pode carimbar o lote como materializado e fechar o chamado mesmo quando uma marcação pedida ficou sem vínculo com o item. O anexo registrou **27 itens** com as duas referências vazias. Quantos colaboradores e dias ficaram efetivamente sem marcação apurável está [nao verificado]. A abertura segue o corte de dez colaboradores ou dinheiro errado já exportado. `x_abertas.txt:2129`, `app/chamados/services/regularizacao_ext.py:184–209`, `CLAUDE.md:225–230`

A ordem abaixo é minha estimativa de valor para o cliente. Conferi os caminhos citados na cópia de leitura. Identidade Git da cópia, deploy, diffs das raias, execução dos testes e volumes atuais em produção [nao verificado]. A classificação de mão vale para os arquivos propostos. `bin/mao_unica.py:199–237`, `CLAUDE.md:158–166`

## Oito entradas, por valor para o cliente

### 1. REG-EXTERNA-CARIMBO-SEM-PLANTIO

- **Causa e já faz.** A porta trata uma colisão de horário como `pulada`, deixa a referência vazia e aceita `puladas` como evidência suficiente para carimbar o lote. Ela já guarda a referência quando cria a batida. O teste de duplicata confere os contadores e deixa a referência do item fora da asserção. `app/chamados/services/regularizacao_ext.py:61–79`, `app/chamados/services/regularizacao_ext.py:170–209`, `app/chamados/tests/test_regularizacao_externa.py:58–68`
- **Escritores, leitores e cura.** `confirmar_e_materializar` chama o escritor do lote, que planta por `registrar_batida`. A web e as duas APIs leem `materializada`. A cura fica em `app/chamados/services/regularizacao_ext.py` e no teste de regularização. Aviso de cadastro é insuficiente. Fazer o desfecho de cada ponta sustentar o carimbo do lote. **RED** com marcação compatível já existente, colisão de tipo, duas pontas com uma recusada, correção ou remoção legítima e repetição. **Dupla pelo juiz de caminhos**, com revisão de concorrência. O corte já resolve a competência entregue. A decisão restante é quando uma batida preexistente pode quitar o item. `app/chamados/services/regularizacao_ext.py:104–145`, `app/chamados/services/regularizacao_ext.py:350–360`, `app/chamados/views_regularizacao.py:218`, `app/api/views.py:2986`, `app/api/views_core.py:1300`, `app/docs/PROMPTS.md:2944`, `bin/mao_unica.py:220–237`, `CLAUDE.md:163–166`

### 2. CDV-D3-SAVE-INTEGRAL

- **Causa e já faz.** Vincular posto, transferir e desligar efetivamente entregam um objeto já carregado a `salvar_inteiro`. A porta trava a linha para conferir a situação, depois grava a instância inteira. Uma alteração de código Domínio feita entre a carga e a trava pode ser sobrescrita. A porta `gravar` já persiste campos declarados, inclusive no desligamento agendado. Corridas consumadas, pessoas e dias [nao verificado]. A sonda conta atos expostos. `x_abertas.txt:2175`, `app/colaboradores/views.py:337–354`, `app/colaboradores/views.py:1408–1419`, `app/colaboradores/views.py:1454–1472`, `app/colaboradores/services/colaborador.py:84–91`, `app/colaboradores/services/colaborador.py:126–161`, `app/colaboradores/services/desligamento.py:145–171`
- **Escritores, leitores e cura.** Os três atos concorrem com a edição de cadastro. `classificar_export` lê o código que ficou gravado. Migrar os três atos para `gravar`, preservando a guarda de situação sob a trava e a trilha. Uma validação do código aceita deixaria a corrida intacta. **RED** com objeto carregado, código novo gravado em outra conexão, e cada um dos três atos preservando o código novo. Exercitar também a recusa de reativação implícita. Arquivos `app/colaboradores/views.py`, `app/colaboradores/services/desligamento.py` e testes do lote 3. **Dupla pelo juiz de caminhos**, com revisão obrigatória de concorrência. A regra de escrita por campo já está dada. `app/folha/export.py:980–995`, `app/colaboradores/services/colaborador.py:35–48`, `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:56–71`, `app/docs/LEIS.md:65`, `bin/mao_unica.py:220–237`, `CLAUDE.md:163–166`

### 3. CDV-D1-PREVIA-PASSARIA

- **Causa e já faz.** `classificar_export` já distingue rescisão, código ausente e código inválido. A prévia preserva o motivo na linha, mas decide “passaria a entrar” olhando apenas se a proposta cobre os dias retidos. O anexo aponta um caso. Frota e dias [nao verificado]. `x_abertas.txt:2173`, `app/folha/export.py:980–995`, `app/folha/previa.py:95–122`, `app/folha/previa.py:171–175`
- **Escritores, leitores e cura.** `montar_previa` produz a projeção em memória. A view lê a mesma linha para a tela e o CSV. **Cabe na origem da mensagem:** limitar a promessa aos motivos que a proposta pode resolver, usando a classificação que já chegou à linha. **RED** com os três impedimentos, todos os furos cobertos e o controle `furo_espelho` que pode mudar de lado. `app/folha/previa.py` e `app/folha/tests/test_previa_proposta.py`. **Única.** O export já dá a regra. `app/folha/views.py:685–724`, `app/folha/tests/test_previa_cobre_pelo_juiz.py:92–106`, `app/docs/LEIS.md:60`, `bin/mao_unica.py:199–207`

### 4. O157 — Art. 130 lê o catálogo

- **Causa e já faz.** `faltas_periodo` filtra só `tipo='falta'`. A tabela de faixas já é uma função compartilhada, mas recebe essa contagem incompleta. O corte registrado inclui **falta e suspensão** e exclui atraso e saída antecipada. O anexo traz sete períodos em curso com direito acima da tabela e zero adquiridos ou concedidos divergentes na medida antiga. Pessoas e dias atribuíveis à suspensão [nao verificado]. `x_abertas.txt:1600`, `app/docs/BACKLOG.md:1598`, `app/ferias/models.py:52–61`, `app/ferias/models.py:143–150`, `app/ferias/services.py:405–413`
- **Escritores, leitores e cura.** `sincronizar_status_periodo` aplica a faixa e persiste o direito do período. A própria regra de estado lê o direito. Usar no contador uma declaração do catálogo específica para o corte. Aviso ou correção individual de cadastro é insuficiente para a regra de contagem. **RED** com suspensão cruzando a faixa de 5 para 6 dias, sobreposição no mesmo dia, limite do período, lançamento ainda pendente e tipos parciais. Arquivos `app/ferias/models.py`, `app/ponto/catalogo/ausencias.py` e `app/ferias/test_art130.py`. **Única.** A lista de tipos está decidida pelo corte. `app/ferias/services.py:367–401`, `app/ferias/models.py:65–106`, `app/ponto/catalogo/ausencias.py:89`, `app/ferias/test_art130.py:2–16`, `app/docs/BACKLOG.md:1598`, `bin/mao_unica.py:26–28`

### 5. HOLERITE-SHARE-WEBVIEW

- **Causa e já faz.** O WebView já oferece um link temporário para baixar o PDF no navegador. Quando `canShare(files)` retorna falso, o próprio visualizador manda a pessoa ao computador. O anexo registra **2.997 de 3.000 beacons e 379 usuários**. Colaboradores e datas distintas, e quantos conseguiram baixar pelo link [nao verificado]. `x_abertas.txt:1972`, `app/templates/holerite/ver.html:44–56`, `app/templates/holerite/ver.html:224–250`, `app/templates/holerite/ver.html:267–275`
- **Escritores, leitores e cura.** O servidor gera o link pela guarda do documento e o resgata para entregar o PDF. O visualizador orienta a pessoa e emite o beacon. **Cabe em aviso acionável** junto ao botão já existente. **RED** com `canShare=false` no WebView, cópia manual quando o clipboard falha, navegador comum com download e aparelho compatível com compartilhamento. `app/templates/holerite/ver.html` e `app/holerite/tests/test_selo_ver_compartilhar.py`. **Única.** O fluxo por link já tem teste de entrega. Compartilhamento nativo dentro do WebView permanece [nao verificado]. `app/holerite/views.py:1394–1436`, `app/holerite/tests/test_selo_link_temporario.py:63–92`, `app/holerite/tests/test_selo_ver_compartilhar.py:100–126`, `bin/mao_unica.py:199–210`

### 6. CDV-D4-CONTADOR-FALTANTE

- **Causa e já faz.** A lista de pendências testa vazio e a mensageria tem outro filtro para `NULL` ou `''`. Ambos omitem código preenchido que o export classifica como inválido. O relatório de cadastro dos retidos já lê `classificar_export` e usa o rótulo correspondente. Volume [nao verificado]. `x_abertas.txt:2176`, `app/colaboradores/services/cadastro.py:84–97`, `app/colaboradores/services/cadastro.py:119–139`, `app/api/views_mensageria.py:1276–1289`, `app/relatorios/views.py:1715–1724`, `app/folha/export.py:986–995`
- **Escritores, leitores e cura.** A edição grava o cadastro, a lista de pendências e os dois payloads de mensageria leem o diagnóstico. **Cabe em aviso e lista ao DP**, com a distinção ausente/inválido da origem já usada pelo export. **RED** com vazio, espaços, letras, dígitos Unicode e código ASCII válido, conferindo a contagem e a lista sob o mesmo recorte. Arquivos `app/colaboradores/services/cadastro.py`, `app/api/views_mensageria.py` e testes de diagnóstico. **Dupla** nesse recorte. A regra existente basta. `app/colaboradores/views.py:1408–1419`, `app/colaboradores/services/cadastro.py:53–60`, `app/api/views_mensageria.py:1713–1722`, `app/docs/LEIS.md:60`, `bin/mao_unica.py:220–237`

### 7. C2-REVISAO-SO-PELO-POSTO

- **Causa e já faz.** A leitura de C8 mantém a revisão enquanto o `posto_id` for o mesmo. Uma correção das coordenadas ou do raio no mesmo posto pode deixar o diagnóstico velho. O reconciliador de chamados já consulta `vinculo_diverge`, que pode responder `False` ou `None` por falta de evidência. Frota e dias [nao verificado]. `x_abertas.txt:1907`, `app/ponto/services/vinculo_na_lista.py:140–155`, `app/ponto/services/geofence.py:40–67`, `app/ponto/management/commands/reconciliar_vinculo.py:45`
- **Escritores, leitores e cura.** O detector grava o snapshot. Cadastro x Realidade e geofence leem a revisão, e o geofence usa a resposta para escolher a classe do alerta. Um aviso isolado deixaria essa decisão envelhecer. **RED** com mesmo posto e evidência corrigida, mudança de posto, evidência insuficiente e chamado legado ainda vivo. Arquivos `app/ponto/services/vinculo_na_lista.py` e testes de geofence. **Única.** A sonda compara as autoridades existentes. Falta confirmar qual evidência deve retirar alguém de C8, pois o detector da lista usa a janela de 30 dias e o reconciliador usa as batidas recentes. `app/ponto/management/commands/detectar_vinculo_divergente.py:52`, `app/ponto/services/vinculo_na_lista.py:33–37`, `app/ponto/services/vinculo_na_lista.py:113–124`, `app/escala/services/cadastro_realidade.py:396–399`, `app/ponto/services/geofence.py:70–83`, `app/ponto/services/geofence.py:308–323`, `bin/mao_unica.py:199–207`

### 8. O196 — Foto da relavratura cobre uma tabela

- **Causa e já faz.** `foto` lê `FechamentoMensal`, enquanto o recálculo também lavra `DiaPago`. O JSON do próprio comando salva apenas as duas imagens mensais. Já existe uma fotografia diária no instrumento auxiliar. O backlog registrou **10.720 → 10.759 linhas motor** e **7.703 → 9.221 linhas oráculo** no ensaio histórico. Isso é contagem de linhas. Pessoas e dias com diferença de conteúdo [nao verificado]. `x_abertas.txt:1641`, `app/docs/BACKLOG.md:1639`, `app/ponto/management/commands/recalcular_fechamento.py:57–71`, `app/ponto/management/commands/recalcular_fechamento.py:133–146`, `app/ponto/services/fechamento.py:1425–1438`, `app/ponto/services/fechamento.py:1489–1507`, `bin/snapshot_relavratura_10_2026.py:34`
- **Escritores, leitores e cura.** `dia_pago.lavrar` grava a parte diária e o ajuste. Calendário e portão do TXT leem `DiaPago`. Completar a foto no comando e nomear a unidade de cada total. Um aviso sozinho é insuficiente para auditar a relavratura. **RED** com mensal idêntico e dia alterado, inserção e remoção de linha, duas versões e ajuste sem data. `app/ponto/management/commands/recalcular_fechamento.py` e `app/ponto/tests/test_o208_contador_do_recalculo.py`. **Única.** A regra de prova na origem já está registrada, assim como o fechamento dos dois predecessores nomeados. `app/ponto/services/dia_pago.py:372–396`, `app/colaboradores/services/calendario.py:423`, `app/folha/porta_export.py:74`, `app/ponto/tests/test_o208_contador_do_recalculo.py:60–84`, `app/docs/BACKLOG.md:1322–1323`, `app/docs/BACKLOG.md:1639`, `bin/mao_unica.py:199–207`

## Sondas ORM de somente leitura

Cole o bloco no shell Django do tenant. `rodar` força uma transação PostgreSQL somente leitura e imprime apenas agregados. `dias` conta datas distintas e `colab_dias` conta pares distintos. Para regularização, a compatibilidade é a da marcação **atual**. Para D3, C2 e O196, as sondas medem exposição. A corrida histórica, a causa da divergência geográfica e o delta de uma escrita de relavratura ficam [nao verificado]. `app/ponto/turnos.py:3001–3033`, `app/chamados/models.py:5364–5370`, `app/colaboradores/models.py:548–584`, `app/ponto/services/vinculo_na_lista.py:127–155`, `app/ponto/management/commands/recalcular_fechamento.py:117–133`

```python
from collections import Counter
from datetime import date, datetime

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone


def totais(pares):
    pares = set(pares)
    return {
        "colaboradores": len({cid for cid, _ in pares}),
        "dias": len({dia for _, dia in pares}),
        "colab_dias": len(pares),
    }


def rodar(sonda, *args):
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        resultado = sonda(*args)
    print(resultado)


# app/chamados/services/regularizacao_ext.py:170–209
# app/ponto/turnos.py:3001–3033
def regularizacao(ini, fim):
    from chamados.models import RegularizacaoItemBatida
    from ponto.turnos import batidas_apuraveis

    itens = RegularizacaoItemBatida.objects.filter(
        Q(acao="adicionar") | Q(acao=""),
        regularizacao__status="materializada", data__range=(ini, fim),
    ).filter(
        Q(hora_entrada__isnull=False, batida_entrada__isnull=True)
        | Q(hora_saida__isnull=False, batida_saida__isnull=True)
    ).select_related("regularizacao__colaborador")

    por_classe = {"sem_referencia": set(), "sem_marca_compativel_atual": set(),
                  "com_marca_compativel_atual": set()}
    lados = Counter()
    for item in itens.iterator():
        col = item.regularizacao.colaborador
        he, hs = item.hora_entrada, item.hora_saida
        if item.intervalo and he and hs:
            hs, he = sorted((he, hs))
        for tipo, hora, ref in (("E", he, item.batida_entrada_id),
                                ("S", hs, item.batida_saida_id)):
            if not hora or ref:
                continue
            ts = timezone.make_aware(datetime.combine(item.data, hora))
            compativel = batidas_apuraveis(col, ts, ts).filter(tipo=tipo).exists()
            classe = ("com_marca_compativel_atual" if compativel
                      else "sem_marca_compativel_atual")
            pares = (col.pk, item.data)
            por_classe["sem_referencia"].add(pares)
            por_classe[classe].add(pares)
            lados[classe] += 1
    return {**{k: totais(v) for k, v in por_classe.items()}, "pontas": dict(lados)}


# app/colaboradores/services/historico_vinculo.py:7–27
# app/colaboradores/services/desligamento.py:145–183
def cdv_d3(ini, fim):
    from colaboradores.models import HistoricoVinculo

    atos = HistoricoVinculo.objects.filter(
        criado_em__date__range=(ini, fim), motivo__in=("transferencia", "desligamento"),
    ).exclude(obs__startswith=marca_agendamento())
    return totais(atos.values_list("colaborador_id", "criado_em__date").iterator())


def marca_agendamento():
    from colaboradores.services.desligamento import MARCA_AGENDAMENTO
    return MARCA_AGENDAMENTO


# app/folha/previa.py:95–122 | app/folha/export.py:980–995
def cdv_d1(mes, ano, hoje):
    from colaboradores.models import Empresa
    from folha.previa import montar_previa

    por_motivo = {m: set() for m in (
        "sem_codigo_dominio", "codigo_dominio_invalido", "rescisao_modulo_proprio",
    )}
    for emp in Empresa.objects.iterator():
        for linha in montar_previa(emp, mes, ano, hoje=hoje)["linhas"]:
            if linha["efeito"] != "passaria a entrar" or linha["motivo"] not in por_motivo:
                continue
            sem_proposta = {d["data"] for d in linha["dias"] if not d["proposta"]}
            por_motivo[linha["motivo"]].update(
                (linha["colaborador_id"], d["data"]) for d in linha["dias"]
                if d["proposta"] and d["data"] not in sem_proposta
            )
    return {m: totais(pares) for m, pares in por_motivo.items()}


# app/ferias/models.py:143–150 | app/ferias/services.py:405–413
# app/ponto/turnos.py:2931–2939
def o157(ini, fim):
    from ferias.models import PeriodoAquisitivo, dias_direito_por_faltas
    from ferias.services import aplicar_art130
    from ponto.models import Ausencia
    from ponto.turnos import dias_da_ausencia

    suspensoes, mudam = set(), set()
    ciclos = Counter()
    for pa in PeriodoAquisitivo.objects.filter(
        data_inicio__lte=fim, data_fim__gte=ini,
    ).select_related("colaborador").iterator():
        inicio, final = pa.data_inicio, pa.data_fim
        aus = Ausencia.objects.filter(colaborador_id=pa.colaborador_id, status="aprovada")
        faltas = set(aus.filter(tipo="falta", data__range=(inicio, final))
                     .values_list("data", flat=True))
        susp = aus.filter(tipo="suspensao", data__lte=final).filter(
            Q(data__gte=inicio) | Q(data_fim__gte=inicio)
        )
        extra = {dia for d, df in susp.values_list("data", "data_fim")
                 for dia in dias_da_ausencia("suspensao", d, df, inicio, final)} - faltas
        suspensoes.update((pa.colaborador_id, d) for d in extra)
        atual = aplicar_art130(pa, salvar=False)
        projetado = dias_direito_por_faltas(pa.faltas_periodo + len(extra))
        if projetado != atual:
            ciclos[pa.status] += 1
            mudam.update((pa.colaborador_id, d) for d in extra)
    return {"dias_adicionais": totais(suspensoes), "dias_em_ciclos_que_mudam": totais(mudam),
            "ciclos_que_mudam_por_status": dict(ciclos)}


# app/holerite/views.py:1345–1371 | app/templates/holerite/ver.html:270–274
def holerite_webview(ini, fim):
    from core.models import LogAuditoria
    from holerite.models import Holerite

    eventos = LogAuditoria.objects.filter(
        modelo="Holerite", acao="visualizador_falhou",
        descricao__contains="canShare(files)=false",
        criado_em__date__range=(ini, fim),
    )
    titulares = dict(Holerite.objects.filter(
        pk__in=eventos.order_by().values("objeto_id"),
    ).values_list("pk", "colaborador_id"))
    return {"beacons": eventos.count(), **totais(
        (titulares[hid], dia)
        for hid, dia in eventos.values_list("objeto_id", "criado_em__date").iterator()
        if hid in titulares
    )}


# app/colaboradores/services/cadastro.py:84–97,109–139
# app/api/views_mensageria.py:1276–1289 | app/folha/export.py:986–995
def cdv_d4(mes, ano):
    from api.views_mensageria import _cadastro_incompleto
    from colaboradores.models import Colaborador, Empresa
    from colaboradores.services.cadastro import contador, pendencias_do_colaborador
    from escala.models import CelulaDia
    from folha.export import classificar_export, janela_competencia

    empresas = Empresa.objects.all()
    omitidos_lista, omitidos_msg = set(), set()
    ids_lista, ids_msg = set(), set()
    for emp in empresas.iterator():
        ids = {i["colaborador_id"] for i in classificar_export(emp, mes, ano)
               if i["motivo"] == "codigo_dominio_invalido"}
        ativos = Colaborador.objects.filter(pk__in=ids, situacao="ativo")
        lista = {c.pk for c in ativos.iterator()
                 if all(campo != "codigo_folha"
                        for campo, _, _ in pendencias_do_colaborador(c))}
        ms

[truncado em 20000 de 28285 caracteres]

## 13/12 05:24 · sessao 3453be134456 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: limitar a leitura e o parser na origem e medir o Stop inteiro | onde: x_medidas.txt:13–14, bin/orcamento_contexto.py:84–118,302–387

O aceite falhou em **2 dos 4 Stops** depois do pouso: **103 e 144 MB**. Em memória, reproduzi dois caminhos que cruzam 100 MB mesmo com a cauda final em 4 MiB, e um terceiro no filho que checa o RELATO. O caminho responsável por cada pico real fica [nao verificado]. x_medidas.txt:12–15, bin/orcamento_contexto.py:84–118,302–387, bin/relato_afirma_com_prova.py:36–51,80–117

## 1. O que ainda cresce

Os quatro transcripts do anexo têm **1.777,12 / 432,87 / 412,31 / 168,35 MiB**. A associação a cada Stop e os tamanhos dos JSONL dos agentes ficam [nao verificado]. x_tamanho_transcripts.txt:1–4, x_medidas.txt:12–15

| Onde roda | O que fica junto em memória e até onde cresce |
|---|---|
| **Importado · `le_cauda` e piso** | O `seek` deixa até 4 MiB do tamanho visto, mas `read()` absorve o append até o EOF. Durante o recorte podem coexistir **4 MiB + append** e mais **4 MiB** da fatia. Se quase todo um dos tamanhos do anexo chegasse nesse intervalo, o bruto poderia se aproximar do tamanho inteiro correspondente. Em seguida, o piso sobrepõe bytes, texto normalizado, lista de linhas e **todos** os dicionários JSON. Depois ainda cria índices de marcos e uma fatia da lista de registros. Medi **199.120 KiB** de pico no piso com 4 MiB de linhas curtas e nenhum append. bin/orcamento_contexto.py:65,84–118,302–387, x_tamanho_transcripts.txt:1–4 |
| **Importado · medida, fala e agentes vivos** | `medir_contexto` e `ultima_fala` repetem `seek` + `read().split()`. Coexistem o bruto até o EOF observado e a lista de linhas em bytes. Na varredura ficam a lista e o JSON corrente. `ultima_fala` também retém a fala selecionada. Com 4 MiB de `{}` por linha, medi **107.812 e 107.800 KiB**, respectivamente. `agentes_sem_entrega` usa `le_cauda` e devolve `None` se o offset for positivo, inclusive para os quatro tamanhos estáveis do anexo. Quando cabe inteira, retém texto recomposto, lançamentos, fins e IDs resultantes. bin/orcamento_contexto.py:151–196, bin/disjuntor.py:494–528,2732–2794, x_tamanho_transcripts.txt:1–4 |
| **Importado · início do transcript e JSONL dos agentes** | Sem marco legível, `inicio_do_transcript` varre desde o início até achar um timestamp. Retém a linha e seu JSON, sem teto por linha. Uma única linha pode ocupar qualquer um dos quatro tamanhos do anexo antes do parse. No B3, a leitura integral e a incremental também podem materializar uma linha inteira. A incremental soma bytes, texto, JSON e resumo, incluindo **uma entrada por reprovação**. `glob`, nomes vistos, selos e achados crescem com o número de agentes e ocorrências. Os limites de **1 KiB de guarda** e **3 sessões no cache** deixam sem teto as linhas, os agentes por sessão e as ocorrências. `medir_b1` tem leitura integral, mas o ramo B1 do Stop cruza IDs vivos com disparos **já gravados**. bin/orcamento_contexto.py:198–211,416–430, bin/disjuntor.py:470–491,558–638,733–831,909–966,1346–1384, bin/hook_stop_fila1.py:1703–1719 |
| **Hook · BACKLOG** | Lê **1.980.731 B** inteiros. Bruto, texto e recodificação coexistem na validação, cerca de **5,94 MB de conteúdo** se ASCII, antes de objetos e normalização. O texto fica memoizado até o fim do Stop. As consultas somam fatia de OBRAS, `splitlines()`, células, listas de IDs e mapa de obras estacionadas. Esses custos variam com a quantidade de linhas e IDs. Sem teto próprio. bin/hook_stop_fila1.py:203–240,264–327,1754–1786,1863–1871,1894–1926, x_tamanho_transcripts.txt:5 |
| **Hook e importado · RELATO** | O hook lê até duas declarações mais a faixa do censo ou retém todo o bloco do topo. Esse bloco pode ir até o EOF. No B3, a fotografia retém duas leituras integrais simultâneas, **7.100.588 B brutos** com o tamanho do anexo, mais o topo decodificado e suas listas. Uma nova tentativa pode sobrepor os pares bruto anterior e novo. A fotografia do disparo ainda pode reter dois topos e listas de provas. Sem teto de bytes. bin/hook_stop_fila1.py:518–570,585–592,950–958,1754–1778, bin/disjuntor.py:1212–1261,1285–1313, x_tamanho_transcripts.txt:6 |
| **Filho · prova do RELATO, e captura no hook** | O filho retém o texto inteiro, linhas, ocorrências sem prova, base conhecida e ocorrências novas. O pai captura stdout e stderr inteiros e só então seleciona quatro linhas em caso de erro. Com **3.550.294 B** sintéticos de títulos curtos sem prova, o filho deu **rc 1, 129.652 KiB** de pico e **45.535.715 B** em stdout. O timeout de 60 s limita tempo. bin/relato_afirma_com_prova.py:36–51,62–117, bin/hook_stop_fila1.py:1828–1840, x_tamanho_transcripts.txt:6 |
| **Hook e importados · estado gravado** | `disjuntor_estado.json` (**177.128 B**) entra inteiro como texto e grafo JSON. No B3, a pré-varredura e a transação podem sobrepor estados, com cópias do B3 via `dumps/loads`, selos, achados e históricos. A trilha de triagem também entra inteira, com texto, linhas e mapas. `orcamento_estado.json` (**591 B**) e `ultimo_clear.json` (**549 B**) entram por inteiro. O escritor do marco conserva até **20** horários de clear, e o leitor materializa a lista recebida. A memória de espera e o TSV da borda também entram inteiros, sem tamanhos no anexo. Os **189 B** da cota pertencem ao leitor da cota, chamado pelo B4 de Agent. O B4 do Stop usa a fala. bin/disjuntor.py:365–432,1635–1675,1764–1806,1926–1928,2710–2728,2812–2857, bin/hook_stop_fila1.py:820–845,1108–1174,1364–1395, bin/orcamento_contexto.py:214–226, bin/marco_de_clear.py:48–57, x_tamanho_transcripts.txt:7–10 |

Há ainda leituras auxiliares sem teto de bytes. O hook carrega o JSON de stdin e captura a saída de `ps` quando consulta trabalho em curso. Na solta do B3, filhos `git` podem devolver o histórico inteiro ou listas de caminhos, que o pai captura e divide. Os tamanhos dessas entradas ficam [nao verificado]. No orçamento, `pisos.log` e o histórico de deploy são varridos uma linha por vez. A trilha de falha usa `seek` de 4 KiB seguido de `read()` até o EOF, com a mesma abertura para append. bin/hook_stop_fila1.py:438–461,1246–1259,1820–1824,1843–1850, bin/disjuntor.py:1408–1441,1547–1558, bin/orcamento_contexto.py:229–257,272–284

## 2. O que explica 86 → 103 → 144 → 37 MB

- **A densidade da cauda basta para mudar o pico.** Com os mesmos **4.194.304 B** e o mesmo piso devolvido de **120.000 tokens**, o leitor isolado deu **24.396 KiB** com 1.050 registros, **148.224 KiB** com 524.276 e **199.120 KiB** com 1.398.066. Um append simulado de **128 MiB** deu **151.808 KiB** só em `le_cauda`, ainda devolvendo 4 MiB. São mecanismos reproduzidos. Densidade, append, ramo executado e contribuição do B3 ou do filho em cada Stop real ficam [nao verificado]. bin/orcamento_contexto.py:84–118,302–387, bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–106, x_medidas.txt:12–15
- **Os 37 MB vêm logo após o compact, às 05:19.** Nessa hora local, o código da janela de ausência retorna pela regra de noite e poupa uma chamada a `ultima_fala`. O B4 ainda pode ler a fala antes, e o orçamento tenta o piso quando vê marco novo ou pendente. Uma cauda mais leve ou uma saída mais cedo é compatível com o pico de 37 MB. O tamanho e o conteúdo da cauda, o relógio efetivo do hook e a porta tomada nesse Stop ficam [nao verificado]. x_medidas.txt:15, bin/orcamento_contexto.py:128–148, bin/hook_stop_fila1.py:1409–1427,1450,1856–1893
- Os blocos lidos foram **48, 672, 40 e 104**. O maior pico veio com 40 blocos. A série por si só deixa a atribuição do RSS [nao verificado]. x_medidas.txt:12–15

## 3. Menor cura e prova de aceite

**Primeira mudança na origem — `bin/orcamento_contexto.py`, fora da lista fechada.** Em `le_cauda`, ler em blocos até o EOF observado, mantendo só os últimos 4 MiB e a contagem necessária para conservar o offset e a recusa de leitura curta. No piso, varrer a mesma fatia sem listas de linhas ou dicionários. Duas passagens sobre os mesmos bytes permitem selecionar o marco e depois julgar o primeiro turno elegível, preservando a primeira linha descartada, CR/LF/CRLF, o último compact, a exigência de byte zero para clear e o `None` que mantém o piso pendente. `medir_contexto` também precisa abandonar o `split` em bloco. `bin/disjuntor.py`, **da lista fechada**, precisa fazer o equivalente em `ultima_fala`, preservando o intervalo e as regras atuais de cada leitor durante append. bin/orcamento_contexto.py:84–118,151–196,302–387, bin/disjuntor.py:2755–2794, bin/hook_stop_fila1.py:1419–1426, bin/codex_pergunta.sh:293–303

**O aceite para qualquer tamanho exige mais que a primeira mudança.** O filho já cruza o alvo com o tamanho de RELATO do anexo. A cura ali é manter a janela atual de seis linhas e emitir os diagnósticos em fluxo em `bin/relato_afirma_com_prova.py`, **fora da lista fechada**. O pai, em `bin/hook_stop_fila1.py`, **da lista fechada**, precisa drenar a saída retendo só o necessário para o recado atual. A garantia geral também exige eliminar a retenção proporcional nos demais caminhos da tabela, inclusive registro individual gigante e histórico B3. Um corte que ignore registro, reprovação ou prova mudaria vereditos. A menor alteração completa e seu pico pós-cura ficam [nao verificado]. bin/relato_afirma_com_prova.py:33–51,80–117, bin/hook_stop_fila1.py:203–240,1828–1840, bin/disjuntor.py:772–831,909–966,1231–1261, bin/codex_pergunta.sh:293–303

**Caso de aceite.** No selo existente, usar um transcript de **1.863.449.429 B** com os **4.194.304 B finais densos**, um caso de **append de 134.217.728 B** entre tamanho e leitura, e o RELATO de **3.550.294 B** com a saída de erro volumosa. Exercitar também linha gigante e acúmulo de reprovações no B3. Exigir os mesmos vereditos e efeitos do código atual, inclusive `None` com prefixo ausente, e **pico absoluto abaixo de 100 MB em cada Stop completo**, pela medida já usada. O selo atual mede **acréscimo** de `ru_maxrss` em chamadas isoladas, com limite de **49.152 KiB**. Os números acima são reproduções isoladas em memória, sem gravar arquivos. O Stop completo pós-cura e o SHA desta cópia ficam [nao verificado]. bin/tests/test_disjuntor_agentes_em_fluxo.sh:5–22,75–106,127–166, app/docs/PROMPTS.md:3661, x_tamanho_transcripts.txt:1,6

## 4. A fila já cobre?

**Sim.** A primeira entrada cobre append e muitas linhas curtas. **“Outros leitores do transcript sem teto”** também volta a bloqueio com Stop real de 100 MB ou mais, e o corte manda curar na mesma obra. A entrada 11 nomeia os dois `seek` copiados. A entrada 9 cobre outro efeito, `/clear` com agente sem entrega e desaparecimento do TaskStop acima de 4 MiB. Ela tem condição própria, cuja ocorrência em produção fica [nao verificado]. Cobertura explícita na fila para o filho do RELATO e para o crescimento do estado do B3 [nao verificado]. x_fila.md:4,9,12–14, x_medidas.txt:13–14, app/docs/PROMPTS.md:3843

## 13/12 05:22 · sessao 389401c02442 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

O C16 passou na cópia com **rc 0 em 33,83 s**. A reposição confere se a pasta do juiz resolve para `$T/porta/bin`, grava os bytes da fonte em um arquivo novo sob `$T` e troca a entrada final com `mv -T`. [bin/tests/test_suite_pista_c16.sh:408](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/bin/tests/test_suite_pista_c16.sh:408) · [app/r.md:9](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:9) [nao verificado]

- **Link final.** O `cat >` original e o mutante que troca apenas `mv -T` por `cat` sobre o destino alteraram a sentinela e encerraram o selo com rc 1. Com a cura, o selo instalou um arquivo regular com os bytes da fonte e preservou a sentinela. [app/r.md:10](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:10)
- **Pasta desviada.** O mutante que apaga a guarda da pasta e mantém `mv -T` passou no primeiro caso, alterou a sentinela no segundo e encerrou o selo com rc 1. Com a cura, a reposição recusou pelo motivo esperado e preservou a sentinela. [app/r.md:12](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:12) [nao verificado]

As rodadas usaram temporários isolados sob `app/`. Os dois REDs de ausência, o de sobrescrita e os dois modos históricos deram os resultados esperados. A bateria completa, a certificação do Code e a revisão do opus ficam [nao verificado]. [app/r.md:5](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:5) · [app/r.md:13](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-051800/app/r.md:13)

## 13/12 05:19 · sessao af8690c7fe96 · O308 · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: devolver O308 para corrigir o GET→POST e a prévia | onde: app/colaboradores/views_fase.py:69

## BLOQUEIO

1. **Salvar sem mexer pode ser recusado onde a main aceitava.** Com a fase confirmada e um início gravado anterior ao piso da competência anterior, a candidata envia a data antiga. A porta verifica o piso antes de procurar o vínculo e decidir `no_op`. Sem vigência de mudança na janela, a main enviava `hoje`, que passa pelo piso. A âncora gravada também pode provocar recusa se estiver além de `max(hoje, data_inicio)`, pois esse veto vale até para `no_op`. `app/colaboradores/views_fase.py:68`, `app/colaboradores/views_fase.py:81`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/services/vinculo.py:72`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:134`, `app/escala/models.py:975`

2. **Trocar de escala cíclica para não cíclica pode reescrever o vínculo desde a data antiga.** O clique envia só o novo `template_id`. A resposta não cíclica repõe a âncora gravada e torna o campo de data visível, conservando a data que o parcial anterior deixou no formulário. Com o cenário do teste D, escolher uma 5x2 deixa `11/10` na candidata e `18/10` na main. Sem editar a data, o POST da candidata atualiza o vínculo existente de `11/10`. O da main cria a vigência em `18/10`. O teste E cobre apenas a troca entre dois tipos 12x36. `app/templates/colaboradores/partials/_fase_12x36.html:4`, `app/templates/colaboradores/partials/_fase_12x36.html:41`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:142`, `app/colaboradores/services/vinculo.py:102`, `app/colaboradores/services/vinculo.py:262`

3. **Só navegar para outro mês pode transformar um `no_op` em gravação.** Com os dados do teste D, abrir deixa `11/10` e âncora `09/10`. A seta envia `modo_inicio=vinculo` e a âncora **derivada**, `17/10`. Isso desliga a preservação. A resposta mantém `11/10` e troca o campo oculto para `17/10`. Salvar então sobrescreve a âncora do mesmo vínculo e aciona o executor. Na main, a seta mantinha a seleção inicial `mudanca` e a mesma dupla de datas da abertura. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126`, `app/templates/colaboradores/partials/_fase_12x36.html:11`, `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:98`, `app/colaboradores/views_fase.py:123`, `app/escala/services/fase_na_tela.py:158`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:282`

4. **O recuo de D1 falha no 24x48.** Com a véspera como teto, `ancora_da_marcacao` devolve `D−2`. Esse é o plantão anterior no 12x36. O cadastro 24x48 usa módulo 3, portanto o plantão anterior é `D−3`. Contraexemplo pelo código: âncora gravada em `18/10`, sem batidas, célula de `18/10` com `trabalha=None` e dias anteriores sem célula ou foto. A autoridade responde `False` em `16/10` e `True` em `15/10`. A obra consulta `16/10`, abandona a preservação e oferece `hoje` mesmo quando a fase é a gravada. `app/escala/services/fase_na_tela.py:20`, `app/escala/services/fase_na_tela.py:28`, `app/escala/services/fase_na_tela.py:64`, `app/escala/models.py:1105`, `app/escala/models.py:1300`, `app/escala/models.py:1697`, `app/colaboradores/views_fase.py:72`

5. **A prévia escolhida pode anunciar furos que o POST não produz.** Com âncora vazia, a candidata calcula o calendário com a âncora inferida e só depois limpa `cal['ancora']`. Exemplo pelo código em `18/10`: vínculo desde `11/10`, sem batidas, apenas `13/10` e `18/10` com células de trabalho. A célula de `18/10` confirma a escolha. A prévia mostra **1 → 3**, projetando `12`, `14` e `16/10`, embora o POST com âncora vazia seja `no_op`. Na main, a opção selecionada começava em `18/10` e mostrava **1 → 1** nesse cenário. O número também entra no texto de confirmação do painel. `app/colaboradores/views_fase.py:62`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/views_fase.py:106`, `app/escala/services/fase_na_tela.py:181`, `app/templates/colaboradores/partials/painel_vinculo.html:176`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/views.py:442`

## Abertura, campos e POST

- **Abertura.** O clique da linha busca `/colaboradores/vincular/<cid>/painel/` e executa `htmx.process`. O `load` do painel pede `/colaboradores/vincular/<cid>/fase/?primeira=1&template_id=<id>&data_inicio=<AAAA-MM-DD>`. O GET do HTMX inclui os controles indicados, sem serializar o formulário pai. Por isso `modo_inicio`, `dia` e `ancora` estão ausentes e a guarda é alcançável pelo painel. `primeira` não participa da decisão. Tráfego efetivo em produção [nao verificado]. `app/templates/colaboradores/partials/vinculo_row.html:4`, `app/templates/colaboradores/vincular.html:149`, `app/templates/colaboradores/vincular.html:163`, `app/templates/colaboradores/partials/painel_vinculo.html:155`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/colaboradores/views_fase.py:55`, `app/colaboradores/views_fase.py:69`
- **Troca e clique no dia.** A opção da lista escreve o novo ID no campo oculto. O parcial pede `?template_id=<novo-id>` e também entra na guarda. A comparação de tipo impede a preservação se o ID mudou. Já o clique no calendário manda `dia`, `mes`, `ano`, `template_id` e `data_inicio`. Os rádios e as setas enviam `modo_inicio` e `ancora`, entre outros parâmetros, e ficam fora da guarda. `app/templates/colaboradores/partials/_opcoes_escala.html:4`, `app/static/js/hasner-filter.js:65`, `app/templates/colaboradores/partials/_fase_12x36.html:4`, `app/templates/colaboradores/partials/_fase_12x36.html:11`, `app/templates/colaboradores/partials/_fase_12x36.html:23`, `app/templates/colaboradores/partials/_calendario_fase.html:8`, `app/colaboradores/views_fase.py:69`

| Campo | Quem escreve e quem lê no fluxo |
|---|---|
| `data_inicio` | `executar_vinculo` grava ao criar e usa a data para localizar a linha reaproveitada. O painel lê o início gravado para preencher seu `input type=date`. O parcial esconde a caixa por CSS e o script escreve a data do contexto nesse mesmo input. No GET, a view lê o campo como teto para o clique em dia. Na reabertura preservada, lê `ec.data_inicio`. Fora dela, `inicio_do_vinculo` lê a vigência do dia contraditório ou de hoje, com fallback para o menor início. No POST, `julgar_vinculo` lê a data para o piso e a busca idempotente. `app/colaboradores/services/vinculo.py:55`, `app/colaboradores/services/vinculo.py:102`, `app/colaboradores/services/vinculo.py:289`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_fase_12x36.html:41`, `app/colaboradores/views_fase.py:55`, `app/colaboradores/views_fase.py:81`, `app/escala/services/fase_na_tela.py:158` |
| `data_ancora_colaborador` | O executor grava na criação e na atualização com âncora explícita. As rotinas de correção retroativa, invalidação e ajuste automático também escrevem o campo. Leem o valor o painel, `fase_sugerida`, a reabertura, a comparação idempotente, a autoridade de dia de trabalho e o motor. `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:282`, `app/colaboradores/services/vinculo.py:973`, `app/colaboradores/services/vinculo.py:982`, `app/colaboradores/services/vinculo.py:1120`, `app/templates/colaboradores/partials/painel_vinculo.html:159`, `app/escala/services/fase_na_tela.py:65`, `app/escala/services/fase_na_tela.py:93`, `app/colaboradores/views_fase.py:99`, `app/escala/models.py:1282`, `app/ponto/motor_calculo_v2.py:2565` |
| `modo_inicio` | O parcial monta o valor na query dos rádios e das setas. `fase_12x36` lê a query e escreve o modo no contexto. O template lê esse contexto para marcar o rádio e mostrar a prévia. O formulário pode enviar o rádio marcado no POST. A porta escolhe a operação pelo campo `modo` do botão, `direto`. `app/colaboradores/views_fase.py:92`, `app/colaboradores/views_fase.py:117`, `app/templates/colaboradores/partials/_fase_12x36.html:20`, `app/templates/colaboradores/partials/painel_vinculo.html:175`, `app/colaboradores/services/vinculo.py:53` |
| Âncora do formulário | O painel escreve `data_ancora` inicialmente a partir do gravado. O parcial cíclico substitui pelo `cal.ancora` e o não cíclico usa `ancora_atual`. O botão lê o campo para `confirm_txt`. O POST vai para `vincular_escala`, que chama `julgar_vinculo`. A porta converte vazio em `None`. Já `ancora` no GET mantém a marcação derivada. `app/templates/colaboradores/partials/painel_vinculo.html:137`, `app/templates/colaboradores/partials/painel_vinculo.html:159`, `app/templates/colaboradores/partials/painel_vinculo.html:176`, `app/templates/colaboradores/partials/_fase_12x36.html:8`, `app/templates/colaboradores/partials/_fase_12x36.html:43`, `app/colaboradores/views_fase.py:56`, `app/colaboradores/views.py:437`, `app/colaboradores/services/vinculo.py:58` |

| Caso | O formulário envia `data_inicio` e `data_ancora` |
|---|---|
| Mesmo tipo e fase confirmada, na abertura | Início e âncora gravados. Passando pelos vetos, o POST devolve `no_op` antes do executor. O teste D confere a mesma linha ativa com `11/10` e `09/10`. `app/colaboradores/views_fase.py:81`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/views.py:442`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126` |
| Outra fase ou outro tipo cíclico | Por padrão, `min(vig, hoje)` ou `hoje`, com âncora derivada ou marcada. Se o administrador escolhe `vinculo`, vai o início da vigência que cobre o dia contraditório ou o fallback. Em `declarada`, vão a data declarada nos dois campos. Os testes C e E esperam `12/10` e `18/10` na outra fase, e `18/10` e `17/10` no outro 12x36. `app/colaboradores/views_fase.py:56`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/views_fase.py:81`, `app/colaboradores/views_fase.py:91`, `app/colaboradores/views_fase.py:100`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:114`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:142` |
| Âncora gravada vazia | Se a autoridade confirmar a fase, vai o início gravado com `data_ancora=""`. O juiz aceita a ausência como mesma intenção para o vínculo ativo do mesmo tipo e data, sujeitos ao piso. Se a autoridade seguir indeterminada, vai a sugestão com âncora derivada, e o POST pode criar uma vigência ou gravar a âncora. `app/colaboradores/views_fase.py:62`, `app/colaboradores/views_fase.py:71`, `app/colaboradores/views_fase.py:109`, `app/templates/colaboradores/partials/_fase_12x36.html:8`, `app/colaboradores/services/vinculo.py:58`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:282` |
| Início futuro e fase confirmada | Vão o início futuro e a âncora gravada. O teste A espera `19/10` nos dois campos, com relógio em `18/10`. A porta aceita âncora no primeiro dia da vigência futura. O teste A faz GET, e o POST futuro permanece [nao verificado]. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:23`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:92`, `app/escala/models.py:975` |

## FILA, escopo e evidência

- **Rótulos.** “(padrão)” ficou falso na abertura preservada, pois o rádio marcado agora é `vinculo`. “Rejulga todos os dias [...] com a fase nova” já existia e passou a descrever a opção selecionada automaticamente, inclusive quando o POST dá `no_op`. A frase da opção `mudanca` já podia juntar “fase nova” e “a mesma da escala atual”. D3 pede registrar os rótulos falsos. O erro numérico da prévia selecionada está no bloqueio 5. `app/templates/colaboradores/partials/_fase_12x36.html:22`, `app/templates/colaboradores/partials/_fase_12x36.html:25`, `app/templates/colaboradores/partials/_fase_12x36.html:29`, `app/colaboradores/views_fase.py:93`, `x_brief.md:19`
- **Escopo.** Pelo diff fornecido, a Regra 3, a sugestão L-112 e a porta de apuração continuam nos serviços existentes. A view consulta o juiz registrado `EscalaColaborador.eh_dia_trabalho`, com uma segunda consulta quando recebe `None`. A conta de dois dias é do helper existente. O projetor já aplicava `% 2` também ao 24x48 na main, enquanto o cadastro sem célula ou foto usa `% 3`. O uso desse passo no novo fallback é o bloqueio 4. O efeito sobre a apuração vem dos valores que a tela manda à porta existente. `app/docs/BACKLOG.md:1783`, `app/core/juizes.py:192`, `app/colaboradores/views_fase.py:67`, `app/colaboradores/views_fase.py:72`, `app/colaboradores/views_fase.py:91`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1300`, `app/colaboradores/services/vinculo.py:327`
- **Testes e metade da prova que falta.** A primeira asserção de A roda com a autoridade real. Só a prova do fallback força `None` com dublê, em um 12x36. B monta a query de abertura diretamente, C exercita a outra fase, D extrai datas do HTML e monta o POST, e E monta a troca entre dois 12x36. Eles não executam a navegação HTMX no navegador. O recorte informa candidata **33 OK**, base **5 falhas** e mutantes **3** para ignorar fase, **1** para ignorar tipo e **5** para voltar a hoje. O recorte traz totais. Os nomes das falhas, a aplicação dos patches nesta cópia, a identidade Git da cópia e a ocorrência dos bloqueios em produção ficam [nao verificado]. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:61`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:92`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:108`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:114`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:126`, `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:142`, `x_red.txt:2`

## 13/12 05:17 · sessao e77f97f23d08 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir a l6e à reposição segura do juiz e separar os demais selos | onde: bin/tests/test_suite_pista_c16.sh:413

**DECIDIDO PELA LEI, PARADA 3(c): reduzir escopo | contestável.** O LAÇO disparou com 1 → 2 bloqueios no mesmo arquivo. A remoção antes da chamada canônica, objeto da l6e, já tem RED pelo motivo pedido em `oom_duplo` e `historico_cabecalho`. Resta corrigir a escrita introduzida pela reposição. O Code confere e registra a decisão antes de abrir nova construção. `x_laudo_l6d.md:1` · `x_laudo_l6e.md:1` · `x_brief.md:18–21` · `x_provas.txt:20–22` · `CLAUDE.md:212–219`

O blob do C16 da main, reconstituído em memória pelo diff, bate com o do pareado. A leitura abaixo compara o código dos dois selos. A main do pareado parou no `mktemp`, antes do juiz. A rodada verde da main, o blob histórico de `bin/suite.sh` e os modos históricos ficam [nao verificado]. `x_diff_fatia.txt:1` · `x_provas.txt:2–6` · `x_entrega.md:19`

1. **Pouso verde sem executar o juiz — fila.** **(a)** Na main, `historico_*` aceitava rc 0 e `certifica_rc=0` da própria suite, e `limite` aceitava rc 0. Nenhum dos dois exigia o evento `juiz`. **(b)** A l6e preservou essas asserções. O RED novo prova a ausência quando a chamada chega ao dublê, conforme D1–D3, e D4 preserva as demais asserções. **(c)** Um refactor plausível é reaproveitar no pouso a validação de recibo do pré-opus, tomando rc remoto 0 e `oom=0` como certificação e mantendo a chamada para diagnóstico nos demais casos. Isso omite as verificações locais do juiz. O verde integral desse refactor fica [nao verificado]. **(d)** Fica em fila a prova de execução observada nos positivos. `07659dc8a:bin/tests/test_suite_pista_c16.sh:194–209` · `bin/tests/test_suite_pista_c16.sh:218–233` · `bin/tests/test_suite_pista_c16.sh:408–412` · `x_brief.md:18–21` · `bin/suite.sh:751–753` · `bin/suite.sh:790–797` · `bin/pista_certifica.sh:48–79`

2. **Reposição do juiz escreve pelo caminho deixado pela suite — regressão da fatia.** **(a)** Na main, o dublê executava o arquivo presente ou lia o juiz da fonte. O selo terminava após os mutantes de rota, sem repor o juiz no caminho chamado. **(b)** A l6e criou a escrita após a execução da suite. A confirmação do 127 e do motivo da ausência deixa passar um link deixado depois da chamada, e o `cat >` da reposição segue esse link. **(c)** Nenhuma mudança plausível identificada dentro do papel atual de `bin/suite.sh`. Na falha do juiz, o fluxo trata o rc e, se couber, tenta a outra pista. A escrita do contraexemplo fica [nao verificado]. **(d)** É regressão da fatia porque a escrita nova pertence ao próprio selo. `07659dc8a:bin/tests/test_suite_pista_c16.sh:57–63` · `07659dc8a:bin/tests/test_suite_pista_c16.sh:375–378` · `bin/tests/test_suite_pista_c16.sh:408–413` · `bin/suite.sh:637–653` · `bin/suite.sh:790–797` · `x_laudo_l6e.md:7`

   **Cura mínima.** Na reposição, conferir que o diretório pai resolve para o `porta/bin` físico sob `T`, gravar os bytes da fonte num arquivo novo sob `T` e substituir a entrada final por renomeação, sem segui-la. No caso que morde, usar uma sentinela em temporário irmão. Com o nome final apontando para a sentinela, a reposição deve instalar um arquivo regular com os bytes da fonte e preservar a sentinela. Com o pai redirecionado, deve recusar antes da escrita. Manter os dois REDs de ausência e o de sobrescrita. `CLAUDE.md:11–13` · `bin/tests/test_suite_pista_c16.sh:5–18` · `bin/tests/test_suite_pista_c16.sh:408–420`

**Os demais selos podem seguir em fatias próprias.** `test_selo_espera_processo_morde.sh` e `test_suite_pouso_na_pista.sh` têm pareado fornecido com candidata rc 0. Os três censos também podem seguir separados: `test_esmeril_celula_censo.sh`, `test_esmeril_chamado_censo.sh` e `test_esmeril_turno_censo.sh`. Seus pareados ficam [nao verificado]. O aval manda uma fatia por selo. Para um pouso com o C16 ainda vermelho, vale o portão do aval: mesma saída na main, log de base gravado e diff sem tocar arquivo lido ou testado pelo C16. O pareado da árvore já separada e o `PROXIMO` vigente ficam [nao verificado]. `x_aval_0010.txt:1` · `app/docs/BACKLOG.md:1191` · `x_provas.txt:24–43` · `bin/tests/test_esmeril_celula_censo.sh:97` · `bin/tests/test_esmeril_chamado_censo.sh:89` · `bin/tests/test_esmeril_turno_censo.sh:122`

**O dublê precisa provar o defeito que guarda.** A L-070 exige um par em que a quebra da costura mude o resultado. Para esta volta, D1 e D3 nomeiam a costura: juiz presente no caminho chamado dá o comportamento normal, juiz removido antes da chamada reprova pelo motivo próprio. A LEI-AKITA 5 pede contraexemplo e leitores, e o corte de proporcionalidade delimita a exigência de mutantes. O contrato da pista continua exigindo o certificador real sobre log e recibo do mesmo job. Isso sustenta a fila do primeiro achado e a correção da escrita nova nesta fatia. `app/docs/LEIS.md:99` · `app/docs/CONDUTAS.md:24–29` · `CLAUDE.md:22–23` · `app/docs/CORTES.md:637–638` · `x_brief.md:18–21` · `.claude/skills/suite-e-pistas/SKILL.md:18`

## 13/12 05:17 · sessao 666fc995522d · SMOKE-PRAZO-CURTO-DEMAIS · construtor · origem=Code

Os três testes ajustados passaram com 150 ms de atraso na partida. Na base, os três falharam com o mesmo atraso. O caso da entrada inválida passou em **1,001 s**. [RED e verde em app/r.md:9](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:9)

- O mutante A retira o `SIGKILL` quando a preparação do alarme falha. O teste do relógio registrou saída natural do filho, e o teste de `Timer.start` excedeu o limite de 1 s. [app/r.md:87](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:87) [nao verificado]
- O mutante B substitui a exceção original por outro `RuntimeError`. A verificação de identidade falhou nos dois testes. [app/r.md:131](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:131) [nao verificado]

Os dez testes Python passaram sem banco. Os nove testes CDP ficaram [nao verificado] porque `node` não estava no `PATH`. [app/r.md:172](/home/ronald/wt-codex-smoke-prazo-curto-demais-052200/app/r.md:172) [nao verificado]

## 13/12 05:10 · sessao a6c38fea77f3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: exigir chamada observada nos pousos e repor o juiz sem seguir links | onde: bin/tests/test_suite_pista_c16.sh:223

### BLOQUEIO

1. **O pouso pode passar sem executar o juiz.** Contraexemplo por leitura: uma função `bash` na suite delega as chamadas normalmente e devolve `0` para a chamada do juiz quando o arquivo existe, o processo remoto saiu `0` e o recibo tem `oom=0` como único `oom=`. A linha da chamada e as âncoras dos mutantes ficam intactas. Os `historico_*` que pousam aceitam o rc `0` e a linha `certifica_rc=0` emitida pela própria suite. O caso `limite` aceita o rc `0` sem exigir o evento `juiz`. O mutante de remoção ainda morde nos dois cenários porque o arquivo ausente faz a função delegar a chamada. O mutante de sobrescrita em `oom_duplo` também continua mordendo porque o recibo tem dois `oom=`. Execução do contraexemplo [nao verificado]. `bin/suite.sh:792` · `bin/tests/test_suite_pista_c16.sh:136` · `bin/tests/test_suite_pista_c16.sh:223` · `bin/tests/test_suite_pista_c16.sh:230` · `bin/tests/test_suite_pista_c16.sh:380` · `bin/tests/test_suite_pista_c16.sh:408` · `bin/tests/test_suite_pista_c16.sh:417`

2. **A reposição nova pode escrever fora do temporário.** Depois de receber `127`, a suite pode deixar no caminho do juiz um link para um arquivo gravável fora de `T`. O dublê já registrou a ausência e `reprova` ainda aceita o resultado. Em seguida, o `cat > "$SELO_JUIZ"` segue o link. O arquivo externo recebe a escrita antes do próximo cenário. A suite fornecida faz a chamada e trata o rc sem criar esse link. A escrita do contraexemplo em ambiente gravável está [nao verificado]. `bin/suite.sh:792` · `bin/tests/test_suite_pista_c16.sh:68` · `bin/tests/test_suite_pista_c16.sh:181` · `bin/tests/test_suite_pista_c16.sh:411` · `bin/tests/test_suite_pista_c16.sh:413`

### Fechamento do laudo l6d

- **A remoção imediatamente antes da chamada canônica fechou na origem.** Refiz o fluxo por leitura e confirmei `127` com uma chamada isolada do Bash a um caminho inexistente, sem criar arquivos. Agora o dublê registra a ausência e passa o próprio caminho ao Bash. O selo exige a mensagem específica e `certifica_rc=127` em `oom_duplo` e `historico_cabecalho`. O pareado fornecido registra C16 rc `0` com os dois REDs esperados, e a entrega registra 24,36 s. `x_laudo_l6d.md:5` · `bin/tests/test_suite_pista_c16.sh:68` · `bin/tests/test_suite_pista_c16.sh:181` · `bin/tests/test_suite_pista_c16.sh:408` · `x_provas.txt:3` · `x_provas.txt:20` · `x_entrega.md:17`
- **Modos históricos.** Ambos entram com o juiz instalado. `--red-c14` carrega `29056994f` e exige a repetição do vermelho na pista 2. `--red-base` carrega `f3629726` e `be171d72` e mantém os motivos históricos. Ambos saem antes do mutante novo. A cópia não tem os objetos Git necessários, e as provas fornecidas cobrem a rodada integral. A execução dos dois modos e o efeito da instalação antecipada sobre seus resultados ficam [nao verificado]. `bin/tests/test_suite_pista_c16.sh:18` · `bin/tests/test_suite_pista_c16.sh:286` · `bin/tests/test_suite_pista_c16.sh:293` · `bin/tests/test_suite_pista_c16.sh:316` · `x_entrega.md:19`
- **Asserções e estado.** O diff preserva casos, corte de 1800 s, motivos históricos e mutantes anteriores, inclusive a verificação de bytes na sobrescrita. `roda` zera os três registros a cada cenário, mas o arquivo do juiz é compartilhado. Uma suite pode movê-lo dentro de `porta/bin` após uma certificação e deixar um link para os mesmos bytes. A comparação segue o link e o próximo cenário herda a mudança. Uma chamada por grafia alternativa também passa fora da instrumentação. Uma troca global para essa grafia cairia nos cenários que exigem o evento `juiz`. `x_diff_volta.txt:1` · `bin/tests/test_suite_pista_c16.sh:64` · `bin/tests/test_suite_pista_c16.sh:72` · `bin/tests/test_suite_pista_c16.sh:178` · `bin/tests/test_suite_pista_c16.sh:225` · `bin/tests/test_suite_pista_c16.sh:242` · `bin/tests/test_suite_pista_c16.sh:323` · `bin/tests/test_suite_pista_c16.sh:417`

### FILA

- O brief registra que a main falhava com o juiz ausente. No pareado de `07659dc8a`, o C16 parou no `mktemp`, antes de chegar ao juiz. O cotejo da cobertura da main para omissão seletiva, grafia alternativa e troca por link fica [nao verificado]. As rodadas históricas ficam pendentes de uma cópia com os objetos Git. `x_brief.md:7` · `x_provas.txt:2` · `x_provas.txt:6` · `bin/tests/test_suite_pista_c16.sh:288` · `bin/tests/test_suite_pista_c16.sh:295` · `bin/tests/test_suite_pista_c16.sh:311`

## 13/12 05:08 · sessao a11bfa14a0cf · SELO-PERFORMANCE-RESPOSTA-NO-FUTURO · verificador · origem=Code

RESUMO: achado | proximo: comparar os dois SHAs na pista com os caches frios em conjunto | onde: app/ponto/catalogo/ausencias.py:275

## BLOQUEIO

**0 demonstrados no diff fornecido.** Os 16 tetos e os 16 casos anteriores foram preservados no diff. O medidor continua contando o SQL do segundo GET e cobrando `medido <= teto`. Agora também exige HTTP 200 desse GET. A alteração acrescenta duas verificações, sem nova escrita em arquivo. O `setUp` continua gravando o placar no banco de teste, e o perfil CI aponta a mídia para um diretório temporário. `x_diff.txt:16`, `app/core/tests/test_selo_performance.py:104`, `app/core/tests/test_selo_performance.py:336–381`, `app/core/management/commands/lavrar_badge_navbar.py:91`, `app/config/settings/ci.py:26`

### 1. De onde vieram as 94 consultas

**O carimbo futuro reproduz as 94 consultas na fixture.** A sonda registra HTTP 200 nas três passagens: **53** com a resposta no passado, **94** com a resposta no futuro e **53** depois de restaurá-la. São 41 consultas a mais entre os dois estados e 39 acima do teto de 55. A ordem exata dos carimbos na rodada vermelha original fica [nao verificado]. `x_sonda_estado.txt:1`, `x_sonda_estado.txt:5`, `x_sonda_estado.txt:7`, `app/core/tests/test_selo_performance.py:260`

O calendário tira um `agora` por GET. A leitura composta inclui a projeção da resposta, mas só reduz os atos até esse instante. A resposta futura fica fora do corte. A pergunta pode então descer ao classificador de falta e, conforme a oferta do dia, carregar o Resolver. O mesmo caminho existe para perguntas pendentes reais. A sonda marcou **111** com a fixture sem resposta. O volume de consultas em produção e a parcela exata de cada ramo nas 94 ficam [nao verificado]. `app/colaboradores/views.py:2043`, `app/chamados/models.py:4824`, `app/chamados/models.py:4875–4889`, `app/chamados/juizes.py:1637–1691`, `app/colaboradores/services/calendario.py:141–164`, `x_sonda_estado.txt:6`

### 2. Quem escreve e quem lê nos 16 casos

`setUpTestData` grava as nove respostas, três por colaborador, às **13h UTC de 15/09**, depois da data do evento e duas horas antes do início do relógio às **15h UTC**. A classe mantém `tick=True`. O `setUp` de cada caso lavra o placar, que lê os créditos das perguntas e grava seu próprio `lavrado_em`. A leitura de uma resposta sem linha de decisão usa a projeção em memória. `app/core/tests/test_selo_performance.py:85`, `app/core/tests/test_selo_performance.py:284–342`, `app/core/management/commands/lavrar_badge_navbar.py:39`, `app/core/management/commands/lavrar_badge_navbar.py:91`, `app/chamados/services/verbos.py:30–35`, `app/chamados/models.py:4801–4827`

| Casos anteriores | Leitura no caminho medido | Onde |
|---|---|---|
| Calendário | Compara a resposta ao `agora` do GET. É o caso em que a sonda demonstra a troca de ramo. | `app/colaboradores/views.py:2043`, `app/colaboradores/services/calendario.py:601–621` |
| Pendências de disputa | Lê a resposta vigente. O `agora` do relatório calcula a idade da disputa. | `app/chamados/relatorios_disputa.py:12–58`, `app/chamados/models.py:2077–2085` |
| Chamados, painel | Lê o par carimbo/texto nos créditos. O relógio também entra na partição dos chamados. | `app/chamados/services/painel.py:229–230`, `app/chamados/services/verbos.py:30–35`, `app/chamados/services/raiox.py:151–164` |
| Chamados, placar | Lê o máximo de `respondida_em` e um balde de tempo para formar o ETag. O GET do selo vai sem `If-None-Match` e lê o placar lavrado. | `app/chamados/services/painel.py:50–93`, `app/chamados/views.py:819–855`, `app/core/tests/test_selo_performance.py:344–350` |
| Chamados, modal | Lê a resposta vigente e exibe a hora do carimbo. O valor exibido pode mudar com a fixture, preservando a classificação de respondida nesse leitor. | `app/chamados/services/fio.py:576–599`, `app/chamados/services/apresentacao_resposta.py:19–32`, `app/templates/chamados/partials/modal_fio.html:223` |
| Navbar lavrada, navbar sem lavra e créditos | A primeira lê a linha lavrada. A segunda força o motor vivo, que usa os mesmos créditos do teste direto. Os créditos classificam pelo par carimbo/texto. | `app/core/tests/test_selo_performance.py:479–513`, `app/core/context_processors.py:59–96`, `app/chamados/services/raiox.py:151–164` |
| Disponibilidade, painel situacional, lista, detalhe e posto | Os caminhos rastreados usam data, janelas ou cadastro. O calendário do detalhe é um GET separado, disparado por HTMX. | `app/colaboradores/views.py:2934`, `app/colaboradores/views.py:2688`, `app/colaboradores/views.py:1129`, `app/colaboradores/services/detalhe.py:102`, `app/colaboradores/views.py:621–632`, `app/templates/colaboradores/detalhe.html:215` |
| Fechamento, painel operacional e espelho | Fechamento tira a data corrente. O painel usa `agora` para turnos e fila. O espelho tira `agora` na entrada e só apura um colaborador quando há um selecionado ou vinculado ao usuário. | `app/ponto/views.py:1121`, `app/core/services/painel_op.py:53–80`, `app/core/services/painel_op.py:99–104`, `app/ponto/views.py:98–162` |

Além do calendário, há efeito verificável **na hora exibida pelo modal e na entrada do ETag do placar**. Nos leitores rastreados, o par continua classificado como respondido. Uma comparação das contagens rota a rota contra `07659dc8a` fica [nao verificado]. `app/chamados/models.py:4984–4997`, `app/chamados/services/painel.py:65–93`, `app/chamados/services/raiox.py:151–164`, `app/templates/chamados/partials/modal_fio.html:223`

### 3. O que os quatro mutantes provaram

| Mutante | Falha registrada e motivo conferido no código |
|---|---|
| Relógio corrente | Só falhou a guarda da fixture. Ela exige os nove carimbos até **14h UTC**. `x_red.txt:2–3`, `app/core/tests/test_selo_performance.py:366–375` |
| Folga zero | Só falhou a mesma guarda. **15h UTC** excede **14h UTC**. `x_red.txt:4–5`, `app/core/tests/test_selo_performance.py:371–375` |
| GET medido sem conferência | Só falhou o teste que fornece `200`, depois `500`, e espera a asserção específica do segundo GET. `x_red.txt:6–7`, `app/core/tests/test_selo_performance.py:344–353`, `app/core/tests/test_selo_performance.py:378–381` |
| Resposta no futuro | Falharam o calendário e a guarda da fixture. O recorte abreviado omite a mensagem com a contagem desse mutante, que fica [nao verificado]. As 94 consultas vêm da sonda separada. `x_red.txt:8–10`, `x_sonda_estado.txt:5`, `app/core/tests/test_selo_performance.py:432–436` |

A volta registra `rc=0`. A proteção preservada é contra crescimento de SQL **acima do teto**, no segundo GET, com a fixture e o aquecimento definidos. A resposta futura ainda faz o próprio caso do calendário falhar no recorte. `x_red.txt:1`, `x_red.txt:8–10`, `app/core/tests/test_selo_performance.py:344–364`

## FILA

- **Ainda há dependência de tempo e de ordem dos testes.** O catálogo de ausências usa cache de processo com TTL de 60 s em `monotonic()`, e o badge de Pautas usa cache de 30 s. A sonda deu **53** normal, **55** com cache frio, **54** com catálogo frio, **53** com ContentType frio e **52** com catálogo vazio. O aquecimento continua, mas o estado do cache pode mudar a contagem. A combinação dos caches frios e um eventual estouro de 55 ficam [nao verificado]. O `perf_counter()` entra apenas na mensagem diagnóstica. `app/ponto/catalogo/ausencias.py:257–281`, `app/pautas/context_processors.py:14–33`, `app/ponto/tests/test_cadastro_tipo.py:12`, `x_sonda_estado.txt:1–4`, `x_sonda_estado.txt:8`, `app/core/tests/test_selo_performance.py:348–363`
- **O teto de 55 cobre o cenário respondido.** O custo do pendente real e o custo por entrada, como a consulta de presença dentro do calendário, merecem medição própria. A guarda nova prova a folga superior do carimbo. O limite inferior, depois da data do evento, vem do valor que a fixture grava. `x_sonda_estado.txt:5–7`, `app/colaboradores/services/calendario.py:822`, `app/ponto/presenca.py:64–74`, `app/core/tests/test_selo_performance.py:299–333`, `app/core/tests/test_selo_performance.py:366–375`
- **Escopo da prova.** Conferi a cópia em leitura e usei o diff, a sonda e o recorte fornecidos. A comparação direta dos objetos Git contra a main `07659dc8a`, a repetição local com PostgreSQL e a contagem em produção ficam [nao verificado]. `x_diff.txt:1`, `x_red.txt:1–10`, `app/config/settings/ci.py:6–17`

## 13/12 05:08 · sessao b88c70a124ce · DP-LOTE-SEM-TRAVA · construtor · origem=Code

Implementei o escritor único da rejeição. Lote, avulsa, sync e triagem decidem pela pendente relida sob trava. O DST mantém a seleção agrupada e usa o mesmo escritor. O lote deduplica PKs, distingue decisões anteriores de IDs inválidos ou inexistentes e agenda o push após o commit de cada item. [Justificativa](/home/ronald/wt-codex-dp-lote-sem-trava-045758/app/ponto/services/justificativa.py:317) · [Lote](/home/ronald/wt-codex-dp-lote-sem-trava-045758/app/ponto/views.py:1974) [nao verificado]

Passaram **11 testes sem banco**. Seis mutantes falharam nas asserções esperadas, e os dez patches passaram em `git apply --check`. A suíte com banco, os REDs de concorrência e a lavra real do cartório ficam **[nao verificado]**, para certificação do Code e do verificador. [Verificação](/home/ronald/wt-codex-dp-lote-sem-trava-045758/app/r.md:56) [nao verificado]

Os mutantes retiram a trava ou o filtro de pendente, restauram a escrita da instância antiga no sync ou na triagem, avançam `atualizado_em` na auto, põem todo o lote em uma transação, antecipam o push, contam repetida ou já decidida como erro e propagam a falha do `save` só depois do commit. O `r.md` registra a ordem de travas e associa cada teste ao seu RED. [Mutantes](/home/ronald/wt-codex-dp-lote-sem-trava-045758/app/r.md:41) · [Ordem de travas](/home/ronald/wt-codex-dp-lote-sem-trava-045758/app/r.md:9) · [Matriz RED](/home/ronald/wt-codex-dp-lote-sem-trava-045758/app/r.md:20) [nao verificado]

## 13/12 05:06 · sessao 7a67b9c0d8d4 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: verde | proximo: parear o selo do furo com a main na jaula | onde: bin/tests/test_furo_encadeado_ao_cartorio.sh:7

## BLOQUEIO

**Os dois bloqueios do laudo fecharam.**

1. **Desvio por `/proc/self/cwd/..`.** Em `bin/tests`, refiz a resolução antiga. `cd -P` chegou a `bin/`, mas o bloco antigo pulou a recusa e entregou `/proc/<pid>/tv1b-fixture.XXXXXXXX` ao `mktemp` simulado. Na candidata, com `TMPDIR=/tmp`, com espaço, apontando para `bin/` e com o desvio por `/proc`, o `mktemp` recebeu sempre `-d -- /tmp/tv1b-fixture.XXXXXXXX`. Ao devolver rc 42, o selo saiu com rc 1 antes de chamar Python ou `rm`. `x_diff_volta.txt:11`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:6`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:10`.
2. **`job-vivo` com espaço.** Refiz a sonda com `sleep` e `ps` reais. Com espaço no caminho, o juiz perdeu o processo. Com o caminho no formato novo, reconheceu `INVENTARIO-GERADOR`. Ao consultar outra raiz no mesmo formato, descartou o processo. A entrega registra 24/24 e os três mutantes mortos em cada rodada com `mktemp` de prova, inclusive com espaço no `TMPDIR`. `bin/rc_sem_colher.py:187`, `bin/rc_sem_colher.py:469`, `bin/rc_sem_colher.py:476`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:129`, `x_entrega.md:9`, `x_entrega.md:13`.

**Nenhum falso verde novo, colisão ou escrita fora da fixture demonstrados.** O molde tem sufixo gerado por `mktemp -d`, e casos e mutantes usam subpastas da raiz retornada. Com falha simulada no Python, o trap recebeu só essa raiz e preservou o rc 37 quando a limpeza simulada deu certo. Com `rm` simulado devolvendo 13, o selo também devolveu 13. Criação concorrente e remoção reais [nao verificado]. `bin/tests/test_rc_sem_colher_trava_vencida.sh:6`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:10`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:147`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:159`.

**Comparação com a main.** Na trava, reconstituí o blob `a398309831755e0e6150a73131b9f64e92b9d780` da main em memória, revertendo só a criação e o trap. Os 24 casos, a comparação de rc e saída e os três mutantes são idênticos. Na prova pareada, a main saiu com rc 1 no `mktemp` sob `bin/` e a candidata saiu com rc 0. No furo, o diff da fatia muda só o trap. O varredor deu rc 0 nos dois selos e rc 1 na linha exata de cada guarda retirada em memória. O par do furo contra `07659dc8a` [nao verificado]. `x_provas.txt:2`, `x_provas.txt:6`, `x_diff_fatia.txt:10`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:146`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:170`, `bin/tests/test_rm_com_guarda.sh:55`.

## FILA

- **Varredor global herdado.** A cópia ainda tem 43 ocorrências em `bin/`. Retirar as duas guardas em memória leva a 45, com diferença de exatamente duas linhas. `bin/tests/test_rm_com_guarda.sh:65`, `bin/tests/test_furo_encadeado_ao_cartorio.sh:7`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:10`.
- **Limites herdados.** Na sonda sem arquivos, `SIGKILL` deixou o trap sem executar. Em outra sonda em memória, a otimização do Python suprimiu o `assert` e permitiu imprimir `MORTO` para um mutante com o mesmo resultado do controle. Ambas as limitações já existem na main. `x_diff_fatia.txt:23`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:10`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:170`.
- **Ambiente.** A verificação local foi só leitura. A rodada integral com criação e limpeza em `/tmp` e a suíte completa de host [nao verificado]. A suíte prevê `/tmp` em `tmpfs` quando entra no ramo `bwrap`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:6`, `bin/suite_impacto_host.sh:47`.

## 13/12 05:03 · sessao 64769b13ef8b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho 72 | proximo: corrigir o passo 2 e reconciliar os selos | onde: app/ponto/motor_calculo_v2.py:779

**63 T, 3 P e 6 C.** A contagem é por ocorrência do recibo. A pausa com base curta e a FT sem resposta geométrica têm dois subtestes cada. A falha do corpo revisado é só do Partido. A classificação usa o primeiro ponto de quebra de cada ocorrência e segue o chamador real. A execução integral, o estado em produção e o SHA da cópia por Git ficam [nao verificado]. [x_falhas.txt, anexo] [app/ponto/tests/test_ramo2b_c2l_red_motor.py:75] [app/ponto/tests/test_ramo2_heranca_vao.py:272] [app/ponto/tests/test_ramo2b_c2u_escopo.py:77]

## P — 3 ocorrências

| Teste | Causa e chamador de produção | Regra e cura mínima | [nao verificado]
|---|---|---|
| `test_RED_o_PAREADOR_ve_UM_turno_fechado_0700_1855` — `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:147` | A grade entrega a ata reconstruída ao pareador e publica o realizado dele. `papel_por_minuto_da_ata` promove a sobra lavrada de 18:54, próxima da borda, a `sobras_da_ata` antes de passar pela classificação de eco. `parear_turnos` lê seu `E` gravado e cria um turno aberto avulso. O realizado conserva os 715 min do fechado e liga `aberto` pelo avulso. `app/escala/utils.py:2037`, `app/escala/utils.py:2180`, `app/ponto/turnos.py:1909`, `app/ponto/turnos.py:1325`, `app/ponto/turnos.py:725`. | L-087, L-088 e C11. Um fechado 07:00–18:55, 715 min publicados, 18:54 como sobra na grade, sem furo de saída. Em `papel_por_minuto_da_ata`, classificar primeiro o eco de borda pela guarda de proximidade já existente. Em `parear_turnos`, consumir esse papel sem abrir outro turno e conservar a pergunta para a entrada realmente solta do C11. `app/docs/LEIS.md:121`, `app/docs/LEIS.md:122`, `app/ponto/turnos.py:1913`, `app/ponto/tests/test_par_pelo_turno_he_c21.py:150`. |
| `test_ata_sem_par_julgado_publica_pendencia_e_conserva_o_trecho_valido` — `app/ponto/tests/test_par_pelo_turno_p1.py:482` | As luzes 08:00 e 08:01 apontam a marcas separadas por **20 s**. O juiz geométrico recusa par de até 60 s. `_periodos_pelo_marco` encontra as marcas, fabrica um `Turno` com `cel.data` e registra a pausa vazia. Com isso o mensal deixa de entrar no ramo que publica “não sei”. A chamada por fatia chega ao mesmo `calcular_mes`. `app/ponto/turnos.py:156`, `app/ponto/management/commands/detectar_par_relampago.py:13`, `app/ponto/motor_calculo_v2.py:712`, `app/ponto/motor_calculo_v2.py:779`, `app/ponto/motor_calculo_v2.py:2688`, `app/ponto/services/fechamento.py:414`. | D2/D4 e C30(a). O trecho válido conserva 240 min no seu dia. A proposta de 20 s fica visível com “Dia da jornada: não sei” e zero atribuído a dia. Em `_periodos_pelo_marco`, carregar a proposta com seus IDs, permitir crédito ou substituição só com resposta geométrica do juiz para o par e deixar a proposta sem resposta chegar ao ramo de anomalia de `calcular_mes`. A ata fornece os papéis e a pausa do par que o juiz reconheceu. `app/ponto/tests/test_par_pelo_turno_p1.py:459`, `app/ponto/motor_calculo_v2.py:2688`, `x_contrato.md` §1 D2/D4 e §4c C30, anexo. |
| `test_RED_motor_recusa_ata_de_seis_marcas_antes_de_gravar_intervalo` — `app/ponto/tests/test_premarcacao_sem_marcos.py:178` | A confirmação pula o incremento. Isso é o que C07 pede, mas `plano_b_no_dinheiro.Command.handle` usa `_dias_pelo_marco` como total de dias explicados pela ata e como parcela do denominador da taxa. Uma confirmação agora some desse total e pode mudar a taxa publicada. O teste ainda espera o sentido antigo e, mais adiante, a chave de pausa antiga. `app/ponto/motor_calculo_v2.py:765`, `app/ponto/management/commands/plano_b_no_dinheiro.py:122`, `app/ponto/management/commands/plano_b_no_dinheiro.py:158`, `app/ponto/tests/test_premarcacao_sem_marcos.py:180`. | C07 e D3 do brief. Confirmação vale **0 trocas**, substituição vale **1**. A ata vizinha segue recusada e o envelope 22:00–06:00 carrega as duas pausas de 60 min, uma vez cada. Em `_periodos_pelo_marco`, publicar a cobertura da ata independentemente do incremento de troca. Em `Command.handle`, ler essa cobertura no total e no denominador, e apresentar a troca com seu próprio significado. No teste, exigir zero trocas, ler as duas pausas pela identidade e guardar a asserção da recusa. `app/ponto/tests/test_premarcacao_sem_marcos.py:164`, `app/ponto/tests/test_premarcacao_sem_marcos.py:182`, `app/ponto/tests/test_par_pelo_turno_he_c21.py:108`, `x_brief_c21.md` D3, anexo. |

## T — 63 ocorrências

### Pausa consultada pela entrada antiga — 8

`_periodos_via_autoridade` entrega o trio do adaptador, que grava a pausa por `ParDoTurno.identidade`. O chamador real `MotorBase.calcular_mes` lê a pausa pela mesma identidade e passa a lista ao cálculo junto com o dia julgado. Em `montar_periodos`, o teste pode ler `pausas[par.identidade]` e passar esse valor a `calcular_periodo`. Para testar dinheiro e dia juntos, a porta é `calcular_mes`. Os erros de serialização dos subtestes aparecem depois da primeira asserção de minutos, no recibo. [app/ponto/motor_calculo_v2.py:601] [app/ponto/adaptador_motor.py:58] [app/ponto/motor_calculo_v2.py:2787] [app/ponto/motor_calculo_v2.py:2796] [x_falhas.txt, anexo] [nao verificado]

| Teste e ponto de quebra | Gabarito a conservar | [nao verificado]
|---|---|
| `test_RED_c11_B5_motor_preserva_os_419_minutos_da_ata_legada` — `app/ponto/tests/test_atela_pergunta_sem_par.py:720` | C06b. 07:01–14:59 são 478 brutos, menos 59 de pausa, **419**. O vizinho conserva **120**, com sua lista vazia. Conferir ambas as listas pelos respectivos pares. `app/ponto/tests/test_atela_pergunta_sem_par.py:715`, `app/ponto/tests/test_par_pelo_turno_he_c21.py:97`. |
| `test_RED_motor_aceita_uma_reivindicacao_para_cada_minuto` — `app/ponto/tests/test_premarcacao_sem_marcos.py:123` | Um envelope, 480 − 60 = **420**, uma reivindicação por marca e a geradora já carregada. Guardar a asserção de que `_escalas_da_ata` fica sem chamada. `app/ponto/tests/test_premarcacao_sem_marcos.py:107`, `app/ponto/tests/test_premarcacao_sem_marcos.py:125`, `app/ponto/turnos.py:1740`. |
| `test_RED_motor_le_a_recusa_do_trio_antes_de_repor_o_periodo` — `app/ponto/tests/test_premarcacao_sem_marcos.py:158` | Um envelope de **420** e a recusa publicada para a vizinha. O pareador publica a recusa e o adaptador a transporta até a consulta à ata. `app/ponto/tests/test_premarcacao_sem_marcos.py:161`, `app/ponto/turnos.py:1968`, `app/ponto/adaptador_motor.py:54`, `app/ponto/motor_calculo_v2.py:694`. |
| `test_RED_motor_reinsere_as_janelas_posicionais_da_ata` — `app/ponto/tests/test_premarcacao_sem_marcos.py:493`, chamado em `:541` | **420** com uma pausa de 60. **360** com três pausas de 30, 30 e 60, preservando as pontas com segundos. L-087 e L-115. `app/ponto/tests/test_premarcacao_sem_marcos.py:525`, `app/ponto/juiz_batida.py:358`, `app/docs/LEIS.md:121`, `app/docs/LEIS.md:158`. |
| `test_RED_motor_respeita_a_pausa_posicional_com_template_intermitente` — `app/ponto/tests/test_premarcacao_sem_marcos.py:493`, chamado em `:520` | **420** para os tipos gravados `SE` e `ES`, com a pausa posicional de 60 e o dia de início. Controle do intermitente, D6(d). `app/ponto/tests/test_premarcacao_sem_marcos.py:504`, `app/ponto/juiz_batida.py:358`, `app/ponto/motor_calculo_v2.py:3931`. |
| `test_RED_motor_desconta_181_minutos_de_pausa_da_mesma_ata` — `app/ponto/tests/test_premarcacao_sem_marcos.py:493`, chamado em `:551` | **299 = 480 − 181**. O juiz retorna 01:00–04:01 como pausa posicional. O leitor publica `Xi` nas duas pontas, o pareador carimba a pausa declarada e `intervalos_do_turno` a recolhe. O teto de três horas se aplica à dedução por duração. Guardar também a prova pelo realizado do juiz. `app/ponto/tests/test_premarcacao_sem_marcos.py:543`, `app/ponto/juiz_batida.py:358`, `app/ponto/turnos.py:1706`, `app/ponto/turnos.py:1802`, `app/ponto/turnos.py:1334`, `app/ponto/turnos.py:516`. |
| `test_RED_motor_nao_reaplica_a_ata_fora_da_vigencia_da_geradora` — `app/ponto/tests/test_premarcacao_sem_marcos.py:493`, chamado em `:568` | A primeira quebra ocorre **com `celulas = {}`**. A geometria reconhece a pausa 01:00–02:00 e dá **420**. Com a geradora vencida ou futura, o juiz devolve `desalinhado` e ficam os mesmos 420. Quando a geradora cobre o dia, conservar a exigência de dois blocos, **180 + 240**, com pausa interna vazia. `app/ponto/tests/test_premarcacao_sem_marcos.py:563`, `app/ponto/tests/test_premarcacao_sem_marcos.py:573`, `app/ponto/tests/test_premarcacao_sem_marcos.py:579`, `app/ponto/juiz_batida.py:245`, `app/ponto/motor_calculo_v2.py:705`. |
| `test_RED_motor_usa_os_segundos_da_volta_apuravel` — `app/ponto/tests/test_premarcacao_sem_marcos.py:295` | **419 min 20 s**. A pausa é 01:00:10–02:00:50, ou 60 min 40 s. A batida retratada às 02:00:01 sai do lote apurável, e os segundos vêm das marcas. `app/ponto/tests/test_premarcacao_sem_marcos.py:285`, `app/ponto/turnos.py:3209`, `app/ponto/adaptador_motor.py:36`, `app/ponto/motor_calculo_v2.py:784`. |

### Dublês de montagem, importação e cálculo — 13

- **`test_MORDE_a_ata_invertida_vira_UM_periodo_fechado_de_07_01_a_14_59`** — `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:98` injeta tuplas nuas. Em produção, `_periodos_via_autoridade` só chama `_periodos_pelo_marco` após `periodos_de_turnos` criar `ParDoTurno` com as duas identidades. Usar `montar_periodos` com a ata e as batidas. Para exercitar a troca, fornecer um `Turno` fragmentário na fronteira do pareador. Preservar um fechado de 478 brutos, pausa de 59 e 419 líquidos, além do contador de divergência na troca efetiva. C06b/C07 e L-087. [app/ponto/motor_calculo_v2.py:601] [app/ponto/motor_calculo_v2.py:751] [app/ponto/adaptador_motor.py:25] [app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:104] [app/docs/LEIS.md:121]

- **`test_RED_pareador_le_papeis_da_ata_sem_consultar_intervalo_de_hoje`** — `app/ponto/tests/test_flip_auto_relogio.py:53` extrai a função por AST e entrega objetos com timestamp apenas. `turnos_via_autoridade` entrega as batidas do lote, cujo `tipo` o motor usa inclusive para limpar as batidas antes da chamada mensal. Usar `papel_por_minuto_da_ata` real com marcas tipadas e a ata em memória. Preservar `{08:00: E, 17:00: S}` e zero consultas a `intervalo_cadastrado`. L-087. [app/ponto/turnos.py:1771] [app/ponto/motor_calculo_v2.py:592] [app/ponto/motor_calculo_v2.py:1050] [app/ponto/motor_calculo_v2.py:2626] [app/ponto/models.py:27] [app/ponto/tests/test_flip_auto_relogio.py:55] [app/docs/LEIS.md:121]

- **Cinco casos de feriado** — `_rodar_motor` extrai métodos por AST e entrega `SimpleNamespace` sem `identidade_par`, com folga chaveada pelo timestamp. O `calcular_mes` real publica folga por identidade, constrói `PeriodoCalculo` com a mesma chave e só então chama `_dia_sem_previsto_fora_da_janela`. Usar `calcular_mes`, mantendo os dublês da consulta e do ato administrativo nas fronteiras, e usar o espelho sobre o resultado publicado. Em todos os cinco, o primeiro erro é o mesmo `AttributeError`. [app/ponto/tests/test_feriado_l097_c11.py:107] [app/ponto/tests/test_feriado_l097_c11.py:130] [app/ponto/motor_calculo_v2.py:1686] [app/ponto/motor_calculo_v2.py:2782] [app/ponto/motor_calculo_v2.py:2801] [app/ponto/motor_calculo_v2.py:3107] [nao verificado]

  | Teste | Gabarito pela L-097 emendada | [nao verificado]
  |---|---|
  | `test_RED_a_falha_da_consulta_e_distinta_de_mapa_vazio` — `app/ponto/tests/test_feriado_l097_c11.py:173` | Vazio confirmado libera os **240** no feriado elegível. Falha propaga a própria exceção. `app/ponto/tests/test_feriado_l097_c11.py:178`, `app/ponto/motor_calculo_v2.py:1592`, `app/docs/LEIS.md:117`. |
  | `test_RED_a_recusa_revogada_do_admin_fica_fora_do_mapa` — `app/ponto/tests/test_feriado_l097_c11.py:228` | `{}` e **240 trabalhados / 0 pendentes**. A inclusão de revogadas é para a recusa do sistema. `app/ponto/motor_calculo_v2.py:1592`, `app/docs/LEIS.md:117`. |
  | `test_RED_b_recusa_do_sistema_envelhecida_segue_bloqueando_o_feriado` — `app/ponto/tests/test_feriado_l097_c11.py:194` | O mapa conserva `nao`, com **0 trabalhados / 240** de medida bloqueada no cenário. `app/ponto/tests/test_feriado_l097_c11.py:199`, `app/ponto/motor_calculo_v2.py:1717`, `app/ponto/motor_calculo_v2.py:1726`. |
  | `test_RED_c_so_o_ato_do_admin_troca_o_bloqueio_por_pagamento` — `app/ponto/tests/test_feriado_l097_c11.py:210` | **(0,240), (0,240), (240,0)** na sequência de bloqueio, recusa administrativa e autorização. Preservar também a autoria e a trilha. `app/ponto/tests/test_feriado_l097_c11.py:213`, `app/ponto/tests/test_feriado_l097_c11.py:222`, `app/docs/LEIS.md:117`. |
  | `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia` — `app/ponto/tests/test_feriado_l097_c11.py:306` | O espelho mostra as duas pontas publicadas de **240** e a do outro dia de **40**. Preservar a prova de que o espelho não chama o juiz de feriado. `app/ponto/tests/test_feriado_l097_c11.py:329`, `app/ponto/tests/test_feriado_l097_c11.py:339`, `app/docs/LEIS.md:115`. |

- **Três casos de HE e herança** — os testes substituem `montar_periodos` por listas nuas, e o primeiro leitor pede `turnos_por_par`. No mensal real, `montar_periodos` chama `_periodos_via_autoridade`, que constrói a coleção com mapa, fechos e vãos. Usar `calcular_mes` com os `Turno` reais na fronteira do juiz e da seleção. Para o caso dos blocos, o adaptador deriva os blocos do mesmo pai e o teste seleciona só essa representação. [app/ponto/motor_calculo_v2.py:2627] [app/ponto/motor_calculo_v2.py:3094] [app/ponto/motor_calculo_v2.py:605] [app/ponto/adaptador_motor.py:77] [app/ponto/motor_calculo_v2.py:2631] [nao verificado]

  | Teste | Gabarito | [nao verificado]
  |---|---|
  | `test_RED_cauda_da_janela_conta_no_trabalhado_e_no_noturno` — `app/ponto/tests/test_he_12x36_por_jornada.py:92` | **240 + 240** em D, **300** noturnos de relógio e **30** pendentes depois do marco. Base elegível de 240 + 210 menos previsto de 120 dá **330** de HE da jornada, nas faixas 120 + 210. `app/ponto/tests/test_he_12x36_por_jornada.py:95`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`. |
  | `test_RED_limite_devolve_so_os_30_min_ja_abatidos_no_previsto` — `app/ponto/tests/test_he_12x36_por_jornada.py:163` | Incluir as marcas de pausa no `Turno` julgado. **620 + 180**, gozo de 20, mínimo de 60, suprimido de 40. O limite devolve os 30 que o previsto abateu. **800 − (660 + 30) = 110** de HE. `app/ponto/tests/test_he_12x36_por_jornada.py:153`, `app/ponto/tests/test_he_12x36_por_jornada.py:165`, `app/docs/LEIS.md:79`. |
  | `test_C_volta_da_pausa_conta_no_turno_noturno` — `app/ponto/tests/test_ramo2_heranca_vao.py:371` | L-085 e crédito único. **660** em D no envelope, ou **570 + 90** em D pelos blocos, **0** de HE de feriado em ambas as montagens quando só D+1 é feriado. `app/ponto/tests/test_ramo2_heranca_vao.py:360`, `app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2631`. |

- **Três casos de sobra e PDF** — o carregador de teste executa o adaptador com `ponto.turnos` substituído por um módulo incompleto e falha no import de `_fim_fechado`. A produção chama `periodos_de_turnos` com o módulo real e os `Turno` da autoridade. A porta do teste é `periodos_de_turnos` real com `Turno` reais em memória, seguido do coletor ou PDF já exercitado. Preservar a atribuição por PK até quando os textos de anomalia são iguais. [app/ponto/tests/test_razao_sobra_c11_sem_banco.py:32] [app/ponto/adaptador_motor.py:3] [app/ponto/motor_calculo_v2.py:604] [app/ponto/adaptador_motor.py:101] [app/docs/LEIS.md:122] [nao verificado]

  | Teste | Gabarito | [nao verificado]
  |---|---|
  | `test_RED_cabecalho_e_linha_de_duas_entradas_no_mesmo_minuto` — `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:679` | A duplicata deixa uma anomalia da primeira marca. O cabeçalho só a suprime quando essa é a sobra vinculada. A linha marca a sobra certa e conserva `21:15 Batida repetida`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:675`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:689`. |
  | `test_RED_cabecalho_do_pdf_usa_o_pk_vinculado_a_sobra_legada` — `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:704` | Textos iguais ainda carregam os PKs **31 e 32**. A sobra legada e a vinculada são resolvidas uma vez cada, com zero abertos restantes e cabeçalho sem essas anomalias. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:706`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:711`. |
  | `test_RED_coletor_conserva_pk_e_um_aberto_no_mesmo_minuto` — `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:887` | Duas candidatas no mesmo minuto conservam os PKs **31 e 32**. A sobra ambígua fica sem batida vinculada e esse subcaso mantém os dois abertos. Com PK lavrado, guardar o exercício que deixa só o outro aberto. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:889`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:896`. |

### Dia publicado lido pela chave privada antiga — 31 [nao verificado]

Os 31 casos chegam a um período calculado e depois pesquisam `_dia_turno_juiz_calc` pelo timestamp. A produção grava o dia pelo par e passa `dia_jornada` e `identidade_par` ao cálculo. A porta para a asserção é `resultado.dia_da_jornada[id(p)]`, do próprio resultado de `calcular_mes` ou da fatia. Preservar as asserções sobre os demais campos do par e aplicar os gabaritos do v4 onde ele já dá a resposta expressa. [app/ponto/motor_calculo_v2.py:2783] [app/ponto/motor_calculo_v2.py:2796] [app/ponto/motor_calculo_v2.py:3069] [app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:168] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:225]

**`app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py` — 15.** O dia é o da jornada reconhecida pelo juiz, inclusive para montar o marco e escolher o feriado pelo ciclo. Para a cauda diurna no mesmo dia, vale o controle C34. Para o feriado 20:00–00:10 com marco 23:30, há gabarito expresso de C02. [app/docs/LEIS.md:117] [app/docs/LEIS.md:119] [app/ponto/motor_calculo_v2.py:1795] [app/ponto/motor_calculo_v2.py:3154] [x_contrato.md §4a C02 e §4d C34, anexo]

| Teste no arquivo | Dia e resultado pela regra | [nao verificado]
|---|---|
| `test_RED_noturno_sem_cabeca_par_na_madrugada_de_D1_conta_a_duracao` `:178` | 30/10, **242 T**, 03:00–07:02. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:66`. |
| `test_RED_noturno_entrada_atrasada_depois_da_meia_noite_conta_a_duracao` `:181` | 10/11, **469 T**, 00:02–07:51. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:76`. |
| `test_vizinhanca_noturno_19_07_comum_identico` `:184` | 30/10, **720 T / 5 R** de entrada. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:83`. |
| `test_vizinhanca_diurno_comum_identico` `:187` | 30/10, **480 T / 5 R**, pausa de 60. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:90`. |
| `test_RED_madrugada_antes_do_hf_o_marco_de_saida_do_dia_mora_em_D1_par_do_turno` `:190` | 05/11, **746 T / 2 R**, marco de saída 06:00 em D+1. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:96`. |
| `test_RED_madrugada_antes_do_hf_o_marco_de_saida_do_dia_mora_em_D1_par_da_madrugada` `:193` | 05/11, **295 T / 0 R**, par cru pela L-084. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:103`. |
| `test_RED_feriado_so_no_dia_civil_da_madrugada_nao_dobra` `:305` | 14/11, **103 T / 0 HE100 feriado**. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:210`. |
| `test_RED_feriado_no_dia_do_turno_dobra_o_par_da_madrugada` `:308` | 02/11, **240 T / 240 HE100 feriado** pelo ciclo do cenário. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:216`. |
| `test_RED_comercial_com_dna_noturno_dobra_pelo_dia_do_turno` `:311` | 02/11, **240 T / 240 HE100 feriado**, pelo DNA noturno da célula. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:224`. |
| `test_RED_comercial_com_dna_noturno_feriado_so_no_dia_civil_nao_e_feriado` `:314` | 14/11, **103 T / 0 HE100 feriado**. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:231`. |
| 

[truncado em 20000 de 37850 caracteres]

## 13/12 05:02 · sessao a638d1bba584 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

O selo passou a criar a fixture com o molde absoluto `/tmp/tv1b-fixture.XXXXXXXX`. O trap com guarda é armado após a criação bem-sucedida. [Criação da fixture](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045925/bin/tests/test_rc_sem_colher_trava_vencida.sh:6) [nao verificado]

As três rodadas diretas saíram com **rc 1 e 0/24 casos** porque `/tmp` estava somente leitura. Com um `mktemp` de prova que conferiu o molde e criou a fixture dentro da cópia, as três rodadas saíram com **rc 0 e 24/24 casos**. A execução integral em `/tmp` gravável ficou [nao verificado]. [Resultados por caso](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045925/app/r.md:5)

O mutante trocou o molde fixo por `"${TMPDIR:-/tmp}/tv1b-fixture.XXXXXXXX"`. A prova detectou o molde errado e o selo mutado saiu com rc 1 tanto com `TMPDIR` contendo espaço quanto com `TMPDIR` apontando para `bin/`. [RED-CERTO](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045925/app/r.md:48)

## 13/12 05:02 · sessao babd2ad268df · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite e REDs e passar ao opus verificador | onde: bin/tests/test_suite_pista_c16.sh:408

O C16 integral retornou rc 0 em **24,36 s**. Quando o juiz some do caminho chamado, o dublê registra `juiz ausente no caminho chamado` e executa o Bash naquele caminho, que devolve 127. A cópia substituta saiu. [bin/tests/test_suite_pista_c16.sh:68](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045759/bin/tests/test_suite_pista_c16.sh:68)

O mutante apaga o juiz imediatamente antes da chamada em `oom_duplo` e em `historico_cabecalho`, escolhido como positivo de pouso por exigir rc 0 e `certifica_rc=0`. Com o dublê antigo, os dois cenários adulterados passaram e o selo retornou rc 1. Com a correção, ambos foram rejeitados pelo motivo exato e registraram `certifica_rc=127`. Ao apagar a regra de reprovação por ausência, os dois testes voltaram a falhar. O mutante de sobrescrita foi preservado. [bin/tests/test_suite_pista_c16.sh:223](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045759/bin/tests/test_suite_pista_c16.sh:223) · [bin/tests/test_suite_pista_c16.sh:408](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045759/bin/tests/test_suite_pista_c16.sh:408) [nao verificado]

Os rc e tempos das rodadas em raiz temporária sob `app/` estão no [relatório app/r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-045759/app/r.md:1). Hash Git da base, modos históricos, bateria completa, main e produção [nao verificado].

## 13/12 05:00 · sessao 52678d8c557d · O175 · construtor · origem=Code

O175 c1 implementada. `materializar_turnos` recusa o lote inteiro antes da primeira chamada ao núcleo e lista cada empresa, competência e marco bloqueante. Aprovação e tranca isoladas permitem executar. A conferência cobre os marcos lidos antes da escrita, sem serializar publicações concorrentes. [materializar_turnos.py:28](/home/ronald/wt-codex-o175-045342/app/ponto/management/commands/materializar_turnos.py:28)

Os seis casos da matriz e o caso adicional de aprovação e tranca estão em [test_materializar_turnos.py:111](/home/ronald/wt-codex-o175-045342/app/ponto/tests/test_materializar_turnos.py:111). O relato registra o RED esperado e descreve os nove mutantes. Eles conferem só as pontas, bloqueiam só exportada, bloqueiam só paga, passam `None` ao calendário, conferem dentro do laço de escrita, bloqueiam aprovada, tratam TXT revogado como entrega, retornam sucesso sem recompor ou bloqueiam trancada. [r.md:9](/home/ronald/wt-codex-o175-045342/app/r.md:9)

Na checagem isolada sem banco, os sete cenários falharam na base e passaram com a cura. Cada mutante fez falhar seu cenário correspondente, e os nove patches passaram em `git apply --check`. A suíte Django com banco, o RED de integração e a certificação por Code e opus seguem [nao verificado]. [r.md:21](/home/ronald/wt-codex-o175-045342/app/r.md:21) [nao verificado]

## 13/12 04:58 · sessao 3b6e790c8798 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a resolução de TMPDIR e preservar o caso job-vivo | onde: bin/tests/test_rc_sem_colher_trava_vencida.sh:8

## BLOQUEIO

1. **A recusa de `TMPDIR` pode ser contornada por um link seguido de `..`.** O `cd` lógico resolve o `..` antes de `pwd -P` mostrar o caminho físico. Em `bin/tests`, usei `TMPDIR=/proc/self/cwd/..`: `cd -P` confirmou que o destino físico era `bin/`, mas o selo passou `/proc/<pid>/tv1b-fixture.XXXXXXXX` ao `mktemp` simulado. A recusa foi pulada. Com um atalho equivalente sob um diretório gravável, o selo pode medir e sair 0 usando outro destino. Esse rc 0 completo fica [nao verificado]. `bin/tests/test_rc_sem_colher_trava_vencida.sh:8`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:13`.
2. **Um `TMPDIR` gravável com espaço muda o caso `job-vivo`.** O selo põe o caminho absoluto da fixture no `argv` do `sleep`. Na sondagem sem criar arquivos, o regex do juiz reconheceu o processo com `/tmp/selos-host/...` e perdeu o mesmo processo com `/tmp/selos host/...`. Nesse cenário, a trava vencida pode sair com rc 3 onde o controle exige 0. A base construía esse caminho sob `bin/`, sem depender de `TMPDIR`. `x_diff.txt:17`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:109`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:137`, `bin/rc_sem_colher.py:187`, `bin/rc_sem_colher.py:637`.

## Demais verificações

- **Traps.** Ambos são armados depois da atribuição bem-sucedida. `${VAR:?}` barra valor vazio ou ausente antes de chamar `rm`. As aspas preservam um argumento único. O furo mantém `--`, e a trava recebe um caminho absoluto. `bin/tests/test_furo_encadeado_ao_cartorio.sh:3`, `bin/tests/test_furo_encadeado_ao_cartorio.sh:6`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:7`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:18`.
- **Instrumento e rc.** A trava continua carregando `bin/rc_sem_colher.py` e comparando rc e saída dos 24 casos com os mesmos argumentos do juiz. A opção `--sem-mutantes` sai depois dessas comparações. Para `bin/` direto e `bin/tests`, a sondagem devolveu rc 1 com os dois diagnósticos antes de alcançar `mktemp` ou Python. A recusa explícita e a falha de criação saem com rc 1. `bin/tests/test_rc_sem_colher_trava_vencida.sh:9`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:20`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:120`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:125`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:154`.
- **Caminho antigo.** A busca na cópia achou `tv1b-fixture` só no novo `mktemp`. A limpeza usa `tmp`, o varredor percorre `*.sh`, a suíte chama `test_*.sh` e a regra de ignore é genérica para `logs/`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:13`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:18`, `bin/tests/test_rm_com_guarda.sh:44`, `bin/suite_impacto_host.sh:7`, `.gitignore:53`.
- **Mutantes.** O varredor deu rc 0 nos dois selos e rc 1 na linha exata de cada guarda retirada em memória. Para a fixture devolvida a `bin/`, a entrega registra falha por localização em raiz gravável e falha de `mktemp` antes do Python em raiz só leitura. Os três mutantes internos registram os desvios esperados, e o código exige rc e saída exatos antes de imprimir `MORTO`. A aplicação dos patches de `app/mutantes_l10/` fica [nao verificado]. `bin/tests/test_rm_com_guarda.sh:55`, `x_entrega.md:28`, `x_provas.txt:42`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:170`.

## FILA

- O varredor de `bin/` inteiro ainda dá rc 1 com 43 ocorrências na cópia. A entrega registra 45 na base. A execução integral da suíte fica [nao verificado]. `bin/tests/test_rm_com_guarda.sh:65`, `x_entrega.md:7`, `bin/suite_impacto_host.sh:13`.

## 13/12 04:51 · sessao f610f6a2a9eb · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

Os dois selos ficaram verdes com rc 0 na raiz gravável e na raiz protegida contra escrita. O RED da base, os comandos e a matriz de rcs estão em [app/r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-044351/app/r.md:9).

- Remover `${T:?}` do trap do furo fez o varredor acusar a linha 7 com rc 1 nos dois modos. [sem-guarda-furo.patch](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-044351/app/mutantes_l10/sem-guarda-furo.patch:9)
- Remover `${tmp:?}` do trap da trava fez o varredor acusar a linha 18 com rc 1 nos dois modos. [sem-guarda-trava.patch](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-044351/app/mutantes_l10/sem-guarda-trava.patch:9)
- Voltar a criar a fixture em `bin/` fez a checagem de localização sair com rc 1 na raiz gravável. Na raiz protegida, o próprio selo saiu com rc 1 porque o `mktemp` recebeu `Permission denied`. [fixture-em-bin.patch](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-044351/app/mutantes_l10/fixture-em-bin.patch:9)

A medição usou Landlock para barrar escritas na raiz e um link local para manter os dados temporários fora do caminho ignorado `logs/`. A varredura geral registrou 43 ocorrências fora da fatia. A certificação da suíte integral fica com o Code e o opus verificador. [Isolamento](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-044351/app/r.md:68) · [Censo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-044351/app/r.md:7) [nao verificado]

## 13/12 04:51 · sessao b08c75d76373 · O308 · construtor · origem=Code

Implementei a O308. Ao reabrir com o mesmo tipo de escala e a mesma fase, o assistente seleciona **Desde o início do vínculo** e usa o início e a âncora gravados, inclusive quando o início é futuro. Se a autoridade da fase não responde na data sugerida, a view consulta o plantão anterior da mesma fase. No teste, isso leva de 17/10 a 15/10. [views_fase.py:69](/home/ronald/wt-codex-o308-044351/app/colaboradores/views_fase.py:69) [nao verificado]

A leitura do gravado vale para a abertura sem `modo_inicio`, `dia` ou `ancora`. Essa restrição preserva os selos que enviam uma âncora explícita e esperam a sugestão da Regra 3. O parcial ainda exibe «(padrão)» junto de «A partir da mudança» e menciona «fase nova» na opção selecionada. [test_fase_12x36_tela.py:206](/home/ronald/wt-codex-o308-044351/app/colaboradores/tests/test_fase_12x36_tela.py:206) · [_fase_12x36.html:24](/home/ronald/wt-codex-o308-044351/app/templates/colaboradores/partials/_fase_12x36.html:24)

Na checagem isolada sem banco, os cinco cenários deram RED na base e passaram com a cura. Os três patches passaram em `git apply --check`. [r.md:33](/home/ronald/wt-codex-o308-044351/app/r.md:33)

- **Voltar para hoje** troca `ec.data_inicio` por `hoje` no ramo preservado. Os cinco cenários detectam a volta para 18/10. [voltar_para_hoje.patch:8](/home/ronald/wt-codex-o308-044351/app/mutantes_c1/voltar_para_hoje.patch:8)
- **Ignorar a fase** força a preservação quando as batidas indicam outra fase. O caso C recebe 03/10 em vez de 12/10. [ignorar_comparacao_de_fase.patch:8](/home/ronald/wt-codex-o308-044351/app/mutantes_c1/ignorar_comparacao_de_fase.patch:8)
- **Ignorar o tipo** permite carregar a data gravada ao escolher outra escala. O caso E recebe 05/10 em vez de 18/10. [ignorar_comparacao_de_tipo.patch:8](/home/ronald/wt-codex-o308-044351/app/mutantes_c1/ignorar_comparacao_de_tipo.patch:8)

Suíte Django, RED-CERTO de integração, persistência do POST, âncora gravada vazia, navegador e produção [nao verificado]. A entrega e o censo dos leitores estão no [r.md](/home/ronald/wt-codex-o308-044351/app/r.md:1). [nao verificado]

## 13/12 04:50 · sessao cb0104714009 · DP-LOTE-SEM-TRAVA · censo · origem=Code

RESUMO: achado | proximo: conferir o diff da PAR na base de integração e abrir os REDs de concorrência | onde: app/ponto/views.py:1953

## 1. Mapa

- **Lote do DP.** A Central envia os `ids[]` marcados e um `motivo` à rota de rejeição. A view exige login, POST e `avaliar_justificativas`. Para cada ID, lê a pendente sem trava, carimba status, autor, hora e motivo e executa `save()` completo. Se outra decisão gravar entre a leitura e o `save()`, o lote pode sobrescrever tanto a decisão quanto campos que ele próprio nunca alterou, como `descricao` e `batida_gerada_id`. `app/templates/ponto/fila_justificativas.html:181–203` · `app/ponto/urls.py:42` · `app/ponto/views.py:1937–1958` · `app/ponto/models.py:157–183`
- **A cura já tem dois precedentes.** A rejeição avulsa aplica F9.A1: `atomic`, ordem de travas da aprovação e `select_for_update` com filtro de pendente. Quem perde recebe “já foi processada”. O escritor do DST também lê pendentes sob trava, em lote, dentro do ato do cartório ou reconciliador. A aprovação avulsa e a aprovação em lote já travam a pendente antes de decidir. `app/ponto/services/justificativa.py:153–167,283–334,407–432` · `app/ponto/views.py:1871–1878,2002–2010`
- **A mesma brecha existe nas duas batidas.** `api/views.py` e `api/views_core.py` chamam `resolver_cobranca_da_entrada` para entrada. `bater_ponto` chama `ramo_registrar_es`, que chama `_autoresolve_f2_f4` para entrada ou saída. Após o fecho aceito, ambos leem `justificativa_relacionada`, testam `status` na instância e salvam `status` e `descricao` sem releitura travada. O `update_fields` reduz o que podem sobrescrever, mas ainda permite trocar uma aprovação por rejeição ou perder uma descrição concorrente. `app/api/views.py:780–785` · `app/api/views_core.py:769–774` · `app/ponto/views.py:368–369` · `app/ponto/services/entrada_sincronizada.py:34–47` · `app/ponto/services/triagem_batida.py:594–610,750`
- **Evidência.** O anexo de backlog registra a sobrescrita da descrição como achado do verificador. A cópia confirma o caminho de código. Frequência, tamanho dos lotes, ocorrências em produção e impacto sobre batidas ou folha **[nao verificado]**. `app/docs/BACKLOG.md:2482` · `app/ponto/views.py:1951–1958`

## 2. Censo do estado tocado

O estado censado é a linha `ponto.Justificativa`: `status`, `descricao`, `aprovada_por`, `aprovada_em`, `motivo_rejeicao` e `atualizado_em`, além dos vínculos que o `save()` completo pode sobrescrever. Nas entradas abaixo, `Justificativa` é o import sem apelido, salvo indicação. `app/ponto/models.py:139–183` · `app/ponto/views.py:7,1953–1958`

| Escritor | Símbolo ou apelido no sítio e efeito |
|---|---|
| Rejeição DP | `Justificativa` na view do lote e no serviço avulso. Ambos carimbam a decisão humana e fazem `save()` completo. `app/ponto/views.py:7,1953–1958` · `app/ponto/services/justificativa.py:414–432` |
| Rejeição automática por batida | Sem import do modelo. `just` vem de `ch.justificativa_relacionada` no sync e de `ch_pendente.justificativa_relacionada` na triagem. Ambos escrevem `status` e `descricao`. `app/ponto/services/entrada_sincronizada.py:42–47` · `app/ponto/services/triagem_batida.py:602–610` |
| Rejeição automática DST | `Justificativa` em `pendentes_do_vinculo`, `j` em `rejeitar_justificativas_dos_chamados`. Chamadores: `_fech`, `_porm` e `_ato_da_retratacao`, por import sem apelido do serviço. `app/ponto/services/justificativa.py:299–313,362–380` · `app/ponto/services/cartorio.py:1034,1137,1280,1858` · `app/chamados/reconciliador.py:647–669` |
| Aprovação e materialização | `Justificativa` no avulso, no lote e na materialização. `_Just` no lote consulta se a saída pertence a outra justificativa. A materialização trava por PK e pode gravar `aprovada` mesmo se o estado anterior já era terminal. A porta de veredito delega aos serviços avulsos. `app/ponto/services/justificativa.py:157–167,218–239,484–493,525–536` · `app/ponto/views.py:1873–1878,1893–1911` · `app/ponto/services/veredito_celula.py:318–334,344–345` |
| Nascimento, edição e reabertura | Web e API usam `Justificativa`, criam pendente ou editam uma pendente com `save()` completo. O cron usa `Justificativa.get_or_create`. A triagem usa `_Just.update_or_create` com `status='pendente'` nos defaults e sem filtro de estado. O retorno usa `Justificativa.get_or_create` e repõe `pendente` quando a linha existente está sem saída informada. São caminhos pelos quais a linha pode mudar fora da decisão de rejeição. `app/ponto/views.py:1687–1728` · `app/api/views.py:1907,1950–1970` · `app/ponto/management/commands/processar_alertas_turno.py:392–409` · `app/ponto/services/triagem_batida.py:232,263–273` · `app/ponto/services/regularizacao.py:47,86–104` |
| Administração e vínculos | `JustificativaAdmin` registra o modelo editável. O comando de zeragem usa `Justificativa` para excluir linhas. `_vinc.apontar_justificativa` escreve o ponteiro no **chamado**, que é insumo das automações. Os FKs da justificativa também preveem `SET_NULL`. `app/ponto/admin.py:2,18–22` · `app/docs/BACKLOG.md:950` · `app/ponto/management/commands/zerar_dados_operacionais.py:29,95` · `app/ponto/views.py:1725–1729` · `app/api/views.py:1968–1970` · `app/chamados/services/vinculos.py:81–90` · `app/ponto/models.py:142–178` |

| Leitor | Símbolo ou apelido e dependência |
|---|---|
| Portas de decisão e vínculo | Os escritores acima também leem a linha. A pré-leitura de `travar_origem_antes` usa `Justificativa` para achar a origem, o colaborador e o dia. A retenção usa `pendentes_do_vinculo`; o vigia importa `justificativas_pendentes_nascidas_depois_do_fecho`. Os gates do chamado leem a relação sem import do modelo. `app/ponto/services/justificativa.py:130–150,283–313,384–404` · `app/chamados/reconciliador.py:461–467` · `app/chamados/management/commands/vigiar_fio_morto.py:211` · `app/chamados/models.py:148–154,1319–1333` |
| Central, histórico e detalhes | Web usa `Justificativa` na fila, painel, fechamento e materialização. `_Just` é o aviso de pendentes do fechamento e `_J_pu` é a guarda do formulário web. Histórico da API e Meu Atendimento usam `Justificativa`. O detalhe de batida usa `b.justificativa_origem`, sem import do modelo. O follow-up lê o motivo pelo argumento `justificativa`. `app/ponto/views.py:1020–1023,1361–1371,1585–1589,1747–1754,1783–1824,3360` · `app/templates/ponto/partials/painel_justificativa.html:29–36` · `app/api/views.py:2020,2035–2052` · `app/chamados/views.py:596–600` · `app/templates/chamados/meu_atendimento.html:89–108` · `app/core/views.py:940–951` · `app/chamados/utils.py:2–21` |
| Fila, SLA e contadores | `Justificativa` nos dashboards, no cron de SLA e no detector de turno órfão. `_Just` no situacional, consumido também pelo lavrador do placar. `_Just` na triagem conta regularizações pendentes. O card “hoje” lê estado e `atualizado_em`. O admin filtra por estado. `app/core/views.py:187–200,230–240,1144–1159` · `app/ponto/management/commands/alertar_justificativas_sla.py:11–24` · `app/ponto/utils_turno_orfao.py:19,53–56` · `app/colaboradores/services/situacional.py:125–126,195` · `app/core/management/commands/lavrar_placar_situacional.py:56` · `app/ponto/services/triagem_batida.py:210–220` · `app/ponto/views.py:1815–1824` · `app/ponto/admin.py:18–22` |
| Cartório, cálculo e relatório | `post_save` usa o sender textual `ponto.Justificativa` e acorda o julgamento do dia. `houve_fato_novo` lê os carimbos. `efeitos_da_ausencia`, fechamento, grade e o comando de diff leem aprovadas por `Justificativa`. O motor recebe as aprovadas da camada de aplicação. `app/ponto/signals.py:97–105,188–192` · `app/ponto/services/cartorio.py:398–417` · `app/ponto/services/efeito_ausencia.py:32–46` · `app/ponto/services/fechamento.py:872–880` · `app/escala/utils.py:1318–1324` · `app/relatorios/management/commands/diff_extrato_parcial.py:35–46` · `app/ponto/motor_calculo_v2.py:2873` |

## 3. Leis herdadas

- **L-001, L-002, L-007 e L-123.** Curar na origem, delegar à autoridade comum, exigir escritor canônico com selo e nomear o padrão. Aqui o padrão é **Single Writer Principle / escritor único**, para a transição `pendente → rejeitada` das portas censadas. O dossiê de mão única exige matriz RED e confronto com obra em voo. `app/docs/LEIS.md:59–65,146` · `app/docs/GLOSSARIO.md:12` · `CLAUDE.md:11–28,58–66,157–166` · `.claude/skills/fila-e-dossie/SKILL.md:32–34` · `app/docs/CORTES.md:462,638`
- **Juízes existentes.** `JUIZES.md` é a tabela de consulta. A autoridade vem do registro vivo e do contrato 4b. O C8 continua escolhendo a cobrança do dia, a lâmpada continua governando o sync e o gate do chamado continua governando o fecho. A função compartilhada executa a rejeição e reaproveita esses julgamentos. Juízes novos no desenho: **0**. `app/docs/JUIZES.md:8–15,42,72–85` · `CLAUDE.md:70–72,103` · `.claude/skills/estrutural/SKILL.md:11–14` · `app/chamados/juizes.py:2484–2500` · `app/ponto/services/entrada_sincronizada.py:25–37`
- **Precedente direto.** F9.A1 fixa uma decisão vencedora e um perdedor sem escrita. O corte `MANHA-1911-0810` já decidiu trava para o DST, auto-rejeição sem avanço de `atualizado_em` e exclusão de `_APROVANDO` nos dois ramos do DST. O BUG 141 dá o precedente de lote idempotente para ID existente e decidido. `app/ponto/services/justificativa.py:322–334,343–361,407–432` · `app/docs/RELATO-ARQUIVO.md:44625–44626` · `app/ponto/views.py:1854–1862` · `app/ponto/tests/test_bug141_lote_justificativa_ja_decidida.py:33–46`

## 4. Contrato de entrada proposto

| Item | Contrato |
|---|---|
| Fonte e unidade | A linha gravada de `Justificativa`, identificada por **PK**, decide a elegibilidade sob trava. No DP, a borda fornece `ids[]`, usuário e motivo. Nas duas batidas, fornece o PK do ponteiro do chamado cujo fecho passou e o sufixo com a hora já calculada. `app/ponto/views.py:1941–1957` · `app/ponto/services/entrada_sincronizada.py:28–47` · `app/ponto/services/triagem_batida.py:594–610` |
| Universo e exclusões | DP: PKs enviados e ainda pendentes, preservando a permissão atual. O POST consulta por PK e estado, sem reaplicar os filtros de empresa, busca ou tipo da tela. Proposta: processar PK válido uma vez, em ordem de primeira ocorrência, registrar decidido como sem efeito e manter inexistente ou inválido como erro. Autos por batida: somente o ponteiro existente, depois dos gates atuais. DST: preservar união ponteiro/origem, retenção e `_APROVANDO`. `app/ponto/views.py:1783–1799,1854–1862,1941–1958,1977–1987` · `app/ponto/services/entrada_sincronizada.py:32–47` · `app/ponto/services/triagem_batida.py:573–610` · `app/ponto/services/justificativa.py:288–312,322–378` |
| Escala | Uma decisão e uma transação por PK distinto no lote DP. A tela monta um campo por seleção e a view percorre a lista, sem teto expresso nesses pontos. Cada auto por batida oferece até um PK. Preservar a consulta agrupada do DST, zero para entrada vazia. Capacidade e delta de consultas **[nao verificado]**. `app/templates/ponto/fila_justificativas.html:197–203` · `app/ponto/views.py:1943–1953` · `app/ponto/services/entrada_sincronizada.py:42–47` · `app/ponto/services/triagem_batida.py:602–610` · `app/ponto/services/justificativa.py:288–312` |
| Ordem de travas | Nas portas por PK, entrar no `atomic` e usar `travar_origem_antes`: **Colaborador → Disputas abertas → Chamados por PK → Justificativa pendente**. Se o ato trava Perguntas, vale a posição delas depois de Chamados na porta global. O DST já chega com as travas superiores e lê suas justificativas por PK em ordem crescente. Confirmar no RED que o `post_save` permanece dentro do comportamento do cartório, inclusive quando ele adia a lavra para o commit. `app/ponto/services/justificativa.py:112–150,305–312,331–334,418–432` · `app/chamados/models.py:3150–3170,3201–3229` · `app/ponto/signals.py:188–192` · `app/ponto/services/cartorio.py:2421–2447` |

## 5. Matriz RED

São roteiros de teste. O comportamento de hoje abaixo é inferido do código. Execução dos REDs e morte dos mutantes **[nao verificado]**. [nao verificado]

| RED e ato | Resposta pela regra | Resposta de hoje | Mutante que deve morrer |
|---|---|---|---|
| **Aprovação ganha.** J pendente com saída válida. Aprovação trava primeiro. O lote tenta rejeitar antes do commit da aprovação. | Só a aprovação vence. Preservar autor, hora, batida gerada e efeitos da aprovação. Lote registra já decidida e envia zero pushes. | O lote pode ler a pendente antiga, esperar no `UPDATE` e sobrescrever a aprovação, inclusive o vínculo da saída. `app/ponto/services/justificativa.py:161–167,208–239` · `app/ponto/views.py:1953–1969` | Retirar a trava da leitura do lote ou salvar a instância lida antes da trava. `app/ponto/services/justificativa.py:418–432` |
| **Lote ganha.** J pendente. Segurar o lote entre a leitura da pendente e o `save()`, iniciar aprovação avulsa e soltar o lote. | A aprovação espera e devolve aviso. Ficam os carimbos do lote, um envio por canal habilitado e zero saída gerada pela aprovação. | A simples leitura do lote não reserva a decisão. A aprovação pode decidir no intervalo e o lote sobrescrever depois. Se o lote já gravou antes da leitura travada, a avulsa já devolve aviso. A aprovação em lote pode contar erro caso perca entre sua pré-checagem e o `get` travado. `app/ponto/views.py:1859–1878,1918–1935,1953–1969` · `app/ponto/services/justificativa.py:161–167` | Trancar só no `save()`, fora da decisão, ou remover o filtro de pendente da releitura. `app/ponto/services/justificativa.py:422–432` |
| **Auto ganha.** J pendente com descrição `D`. A auto-rejeição grava o sufixo enquanto o lote tenta decidir. Repetir com DST, sync e triagem produzindo o ato. | Fica `D + sufixo`, com carimbo de atualização preservado pela auto. Lote dá já decidida, sem carimbo humano nem push. | Se já leu `D`, o lote pode regravá-la e apagar o sufixo. Se só lê após a auto, conta erro. `app/ponto/views.py:1953–1958,1977–1987` · `app/ponto/services/justificativa.py:373–378` · `app/ponto/services/entrada_sincronizada.py:42–47` · `app/ponto/services/triagem_batida.py:602–610` | Lote escreve foto antiga, ou auto utiliza `save()` completo e avança `atualizado_em`. `app/ponto/services/justificativa.py:325–329,376–378` |
| **Lote ganha da auto.** J pendente e apontada. Iniciar sync ou triagem com o fecho aceito, disputar o mesmo PK e fazer o lote decidir primeiro. | Ficam a descrição e os carimbos do DP. A auto não anota uma rejeição que perdeu. A ocorrência própria do fecho continua com o chamador. | A instância `just` lida como pendente permite à auto anexar descrição depois do lote. O mesmo escritor pode trocar `aprovada` por `rejeitada` se uma aprovação ganhar nesse intervalo. `app/ponto/services/entrada_sincronizada.py:36–47` · `app/ponto/services/triagem_batida.py:594–610` | Migrar só o lote, deixar um dos autos fora da porta ou aceitar a instância de FK como prova do estado. `app/ponto/services/entrada_sincronizada.py:42–47` · `app/ponto/services/triagem_batida.py:602–610` |
| **ID repetido.** J pendente, POST `[J, J]`. | Uma rejeição, um conjunto de notificações, zero erros de decisão. | A primeira ocorrência rejeita. A segunda entra no tratamento de erro por falta de pendente. `app/ponto/views.py:1943,1951–1958,1976–1987` | Contar a repetição como falha ou disparar efeitos por ocorrência em vez de decisão gravada. `app/ponto/views.py:1959–1987` |
| **ID já decidido.** Fazer POST com uma aprovada, uma rejeitada e uma pendente. Usar ID inexistente como controle. | Duas já decididas, uma rejeição nova. Preservar campos e carimbos das decididas. Inexistente continua erro. | O lote trata decidida e inexistente como erro. A aprovação em lote já distingue os casos existentes. `app/ponto/views.py:1854–1862,1951–1958,1977–1987` | Buscar só por PK na decisão ou converter todo `DoesNotExist` em já decidida. `app/ponto/views.py:1859–1862` |
| **Falha no meio.** Três pendentes. Na segunda, provocar exceção que escape do `save()` depois de executar seu SQL. Rodar também com falha antes do SQL. | A primeira e a terceira ficam rejeitadas. A segunda volta inteira, sem push. Resposta parcial com duas rejeições e um erro. Push que falha depois do commit segue best-effort. | O laço continua e relata erro. Sem transação explícita por item, a segunda pode já ter sido gravada quando a exceção chega. O teste atual injeta erro no lugar do `save()` e cobre o controle anterior à escrita. `app/ponto/views.py:1951–1987` · `app/ponto/tests/test_offline_pendentes_trilha.py:59–67` | Remover o `atomic` do item, capturar a falha dentro dele, pôr todo o lote numa única transação ou notificar antes do commit. `app/ponto/services/justificativa.py:240–246,408–418` |

O RED de corrida deve usar duas conexões e barreiras na leitura e na escrita reais. Conferir a linha recarregada, a resposta de cada porta e a quantidade de efeitos. F9.A1 fornece o molde de `TransactionTestCase`. O teste da aprovação em lote mostra como observar `FOR UPDATE`. `app/ponto/tests/test_f9a1_race_rejeitar.py:24–35,49–74,103–128` · `app/ponto/tests/test_atomicidade_lote_justificativas.py:14–32`

## 6. Arquivos e menor desenho

- **`app/ponto/services/justificativa.py`.** Extrair da avulsa a seleção de pendentes sob trava e a escrita da rejeição. A entrada por PK abre a transação, reaproveita a ordem existente e devolve o resultado da decisão. O DST reutiliza a escrita depois da sua seleção agrupada e retenção, sem segunda leitura por item. Manter `save(update_fields=...)` para o `post_save`: DP grava estado, autor, hora, motivo e `atualizado_em`; auto grava estado e descrição. Preservar chamado B5, pushes e follow-up da avulsa na sua própria porta. `app/ponto/services/justificativa.py:283–334,362–380,407–471` · `app/ponto/models.py:162–183` · `app/ponto/signals.py:188–192`
- **`app/ponto/views.py`, `app/ponto/services/entrada_sincronizada.py` e `app/ponto/services/triagem_batida.py`.** O lote delega cada decisão, agrega resultados e notifica após a confirmação do item. Sync e triagem passam o PK, deixam a descrição ser montada sobre a linha travada e preservam o fecho, a ocorrência e, no sync, a eventual dissolução de disputa. Selar as três chamadas e a avulsa contra escrita paralela, usando os testes F9.A1, DST e de lote como base. `app/ponto/views.py:1938–1987` · `app/ponto/services/entrada_sincronizada.py:34–70` · `app/ponto/services/triagem_batida.py:594–610` · `app/ponto/tests/test_f9a1_race_rejeitar.py:76–128` · `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:310–345`
- **Fora desta fatia.** Aprovação, materialização, reabertura por regularização, edição administrativa, geometria do turno e correção retroativa de linhas. A garantia é sobre a transição concorrente das portas migradas. A materialização e as regularizações têm outros caminhos para mudar uma linha decidida, e a ordem da regularização já tem item próprio. `app/ponto/services/justificativa.py:484–493,525–536` · `app/ponto/services/regularizacao.py:89–104` · `app/ponto/services/triagem_batida.py:263–273` · `app/docs/BACKLOG.md:950,2483`
- **PAR-PELO-TURNO.** O ponto de coordenação é `app/ponto/services/justificativa.py`. A cópia mostra, no mesmo módulo, a seleção da cobrança pelo dia e a decisão por PK. O registro da PAR menciona “justificativas pela geometria” e a ordem vigente põe seu pouso no topo. O diff da raia, os hunks em comum e o estado efetivo do pouso **[nao verificado]**. Conferir sobre a árvore de integração da PAR e reaplicar os REDs ali. A extração deve preservar a seleção da cobrança e as regras de saída dessa base. `app/ponto/services/justificativa.py:16–34,173–225,407–432` · `app/docs/RELATO-ARQUIVO.md:56640–56642` · `app/docs/BACKLOG.md:2001` · `app/docs/RELATO.md:133`

## 7. Perguntas de lei

**0 — abre quanto à lei.** F9.A1 já resolve a precedência pela primeira decisão sob trava. O corte do DST resolve os campos e a exclusão no ato de aprovar. O BUG 141 e a rejeição avulsa dão o precedente para já decidida. Deduplicação, classificação do retorno do lote, 

[truncado em 20000 de 20308 caracteres]

## 13/12 04:48 · sessao 2d3660509313 · O175 · censo · origem=Code

RESUMO: achado | proximo: construir a guarda no comando e provar recusa antes da primeira escrita | onde: app/ponto/management/commands/materializar_turnos.py:23

## 1. Mapa curto

`materializar_turnos` usa `--dias=60` por padrão e recompõe todos os colaboradores em uso, de `hoje − dias` até `hoje`, inclusive. O primeiro `recompute_turnos` já pode apagar e recriar `TurnoMaterializado` e inserir `EventoCelula`, no mesmo `atomic` do colaborador. O comando chega a esse ponto sem consultar a competência. `app/ponto/management/commands/materializar_turnos.py:12–27`, `app/ponto/nucleo.py:40–70`, `app/ponto/nucleo.py:74–97`.

A proteção parecida em `gerar_celulas` usa K9, cuja metade de holerite é **por colaborador**. A guarda do recálculo de folha exige uma entrada em `GUARDA_COMPETENCIA`. A guarda do flip lê o `FechamentoMensal` do colaborador. O comando O175 passa direto dessas três portas. `app/ponto/management/commands/gerar_celulas.py:135`, `app/folha/export.py:709–740`, `app/ponto/services/fechamento.py:1867–1879`, `app/ponto/services/flip_batida.py:38–45`, `app/ponto/janelas.py:87–104`, `app/ponto/management/commands/materializar_turnos.py:16–24`.

A cópia classifica o comando como “backfill E3 sob ordem”. A sonda fornecida relata que, em 04/10, o recorte pegava 08 e 09 exportadas e moveria 4.848 linhas de TM na sombra com O174, contra 4.981 no HEAD da época. A remedição de 16/11 relata 998 linhas, 402 colaboradores, em 09/2026 nas empresas 2, 3 e 4. Instalação efetiva de cron, uso real, estado atual de produção e confirmação independente do hash da cópia [nao verificado]. `app/config/crons.py:1510`, `x_linha_backlog.md:1` (anexo fornecido).

## 2. Censo do estado tocado

**Chamadores de produção.** Todos importam `recompute_turnos` com esse nome. O único alvo da O175 é o lote manual em `app/ponto/management/commands/materializar_turnos.py:18–24`.

| Fora da O175 | Por que |
|---|---|
| `signals._recompute_around`, pelo `post_save` e `post_delete` de `Batida` | Reage aos dias que o fato mudou, com o julgamento já carregado e margem de dois dias antes e um depois. `app/ponto/signals.py:19–33`, `app/ponto/signals.py:45–62`, `app/ponto/signals.py:132–139`. |
| `signals._recompute_escala`, pelo `post_save` de `EscalaColaborador` | Atualiza o fim previsto após mudança de escala, de hoje−2 a hoje+1. `app/ponto/signals.py:65–86`. |
| `processar_alertas_turno` e `processar_alertas_avancados` | Os crons recompõem janelas recentes antes de julgar alertas. O primeiro seleciona colaboradores com batidas nas últimas 36 h e recompõe de hoje−2 a hoje+1. O segundo recompõe de anteontem a hoje para ler o turno de ontem. `app/config/crons.py:398–399`, `app/ponto/management/commands/processar_alertas_turno.py:46–79`, `app/ponto/management/commands/processar_alertas_avancados.py:36–63`. |
| `veredito_celula` e `flip_batida` | Recompõem como consequência de um veredito ou ajuste de tipo. O veredito usa dia±1. O flip anota o fato, procura o turno e usa dia±2. `app/ponto/services/veredito_celula.py:349–359`, `app/ponto/services/veredito_celula.py:480–498`, `app/ponto/services/flip_batida.py:29–60`. |

**`TurnoMaterializado`.** O escritor explícito importa `TurnoMaterializado` sem apelido, faz `DELETE … RETURNING` via `modelo` e insere com `bulk_create`. As FKs também permitem remoção em cascata pela exclusão de colaborador ou batida. `app/core/portas.py:118`, `app/ponto/nucleo.py:44–70`, `app/ponto/nucleo.py:74–87`, `app/ponto/models.py:1216–1222`.

| Leitores diretos no código de produção | Nome importado |
|---|---|
| Núcleo, que lê o estado anterior no próprio `DELETE … RETURNING`. `app/ponto/nucleo.py:62`, `app/ponto/nucleo.py:74–87`. | `TurnoMaterializado`, passado como `modelo` |
| Reconciliador de chamados, com janela do dia ou consulta global. `app/chamados/reconciliador.py:84–98`, `app/chamados/reconciliador.py:164–176`. | `TurnoMaterializado` |
| `via_pelo_fato` e auditor de invariantes. `app/chamados/juizes.py:2068–2075`, `app/chamados/management/commands/auditar_invariantes_chamados.py:228–243`, `app/chamados/management/commands/auditar_invariantes_chamados.py:322–342`, `app/chamados/management/commands/auditar_invariantes_chamados.py:559`, `app/chamados/management/commands/auditar_invariantes_chamados.py:610`, `app/chamados/management/commands/auditar_invariantes_chamados.py:984`. | `_TM` na via e na contraprova A4t do auditor. `TurnoMaterializado` nos demais pontos do auditor |
| Alertas de turno, alertas avançados, `turno_aberto_ha` e flip. `app/ponto/management/commands/processar_alertas_turno.py:47–79`, `app/ponto/management/commands/processar_alertas_turno.py:161–174`, `app/ponto/management/commands/processar_alertas_avancados.py:12`, `app/ponto/management/commands/processar_alertas_avancados.py:56–63`, `app/ponto/turnos.py:3527–3534`, `app/ponto/services/flip_batida.py:55–60`. | `TurnoMaterializado` |
| `verificar_nucleo`, comparação entre projeção gravada e julgamento vivo. `app/ponto/management/commands/verificar_nucleo.py:19–32`. | `T` |

**`EventoCelula`.** Neste caminho, o núcleo lê `CelulaDia` e chama `emitir_evento_celula`, ambos sem apelido, uma vez por dia em que desapareceu um turno com entrada e sem saída, havendo célula. A porta importa `EventoCelula` sem apelido e centraliza os `INSERT`s, inclusive os originados por lavra, chamados, perguntas, vigia e semeadura. O reconciliador lê pendentes e mortos, atualiza tentativas e baixas e limpa a retenção. `foto_e4b` e `vigia_de_hora` também leem o modelo sem apelido. `app/ponto/nucleo.py:64–70`, `app/ponto/nucleo.py:90–97`, `app/ponto/portas/celula.py:1076–1087`, `app/chamados/reconciliador.py:1470–1485`, `app/chamados/reconciliador.py:1615–1656`, `app/chamados/services/foto_e4b.py:227`, `app/chamados/services/foto_e4b.py:281`, `app/ponto/services/vigia_de_hora.py:102–108`.

## 3. Leis herdadas

- **Calendário e entrega.** L-090 manda usar o corte cadastrado da empresa. O corte K6 define entrega pelo TXT vigente da tripla empresa, mês e ano. O corte K9 compõe entrega e holerite para a célula da pessoa. `JUIZES.md` aponta as autoridades e `core/juizes.py` mantém o registro vivo. `app/docs/LEIS.md:125`, `app/docs/CORTES.md:426–427`, `app/docs/JUIZES.md:7–14`, `app/docs/JUIZES.md:26`, `app/docs/JUIZES.md:40–47`, `app/core/juizes.py:344–359`.
- **Correção de folha.** L-113 e sua composição com DINHEIRO 2 regem o recálculo e o gravado da folha. O corte ESPELHO-ONLINE mantém a folha operacional atualizável. L-124 disciplina o horizonte de mudança de regra e preserva o rejulgamento por fato novo. A O175 aplica o corte específico do backfill manual que o anexo registra. `app/docs/LEIS.md:127`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:160–161`, `app/docs/CORTES.md:663`, `x_linha_backlog.md:1` (anexo fornecido).
- **Conduta e padrão.** LEI-AKITA pede origem, autoridade existente, RED primeiro e escritor único. MÃO ÚNICA exige censo, mutantes e revisão. O padrão da cura é **Policy Enforcement Point**. O comando aplica a decisão antes de entrar no escritor e lê as autoridades de calendário e de marcos. `CLAUDE.md:11–32`, `CLAUDE.md:58–72`, `CLAUDE.md:157–165`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:146`, `app/docs/GLOSSARIO.md:33`.

## 4. Contrato de entrada e ordem das travas

1. **Fonte, unidade e universo.** Fixar a data local uma vez e materializar o mesmo universo de `colaboradores_em_uso()` que será executado. Entram colaboradores ativos, de empresa ativa, com login de 11 dígitos e onboarding completo. Usar a empresa do cadastro de cada integrante. A unidade de escrita é colaborador × `data_turno`, no intervalo inclusivo. Empresas sem integrante elegível ficam fora. `app/ponto/management/commands/materializar_turnos.py:12–24`, `app/colaboradores/queries.py:24–48`, `app/colaboradores/models.py:321`, `app/ponto/nucleo.py:40–63`.
2. **Calendário e escala.** Carregar a empresa junto ao universo. Enumerar cada competência tocada com `competencias_do_intervalo`, que já chama `ponto.janelas.janela_atual` e avança pelo fim da janela. Uma consulta a `marcos_da_competencia` por tripla distinta, inclusive nas competências intermediárias. O custo da guarda cresce com as empresas e suas janelas, sem repetir a consulta por colaborador ou por dia. A margem de leitura das batidas fica fora da janela de escrita. `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:22–45`, `app/ponto/janelas.py:48–75`, `app/ponto/turnos.py:3176`, `app/ponto/nucleo.py:49–63`.
3. **Trava do lote.** Antes da primeira chamada ao núcleo, recusar a execução inteira se alguma tripla tiver `exportada or paga`. A primeira vem de K6. A segunda vem de holerite em lote publicado, atribuído à `empresa_folha` e, quando ela falta, à empresa do cadastro. Aprovação e tranca sozinhas deixam o lote passar pelo predicado da O175. Na recusa, `CommandError` com empresa, competência e marco. Com todas as triplas liberadas, seguir com o recompute do universo já conferido. `app/ponto/services/fechamento.py:1827–1853`, `app/folha/export.py:692–706`, `app/ponto/management/commands/materializar_turnos.py:16–27`, `x_linha_backlog.md:1` (anexo fornecido).

## 5. Matriz RED

Os resultados de hoje abaixo são deduzidos do caminho de escrita. Execução dos casos [nao verificado]. `app/ponto/management/commands/materializar_turnos.py:16–27`, `app/ponto/nucleo.py:49–70`.

| Estado inicial e ato | Pela regra da O175 | Hoje | Mutante que o caso mata |
|---|---|---|---|
| **TXT vigente.** Rodar com o default de 60 dias, com TXT vigente somente numa competência intermediária e sem entrada dela em `GUARDA_COMPETENCIA`. | Recusa o lote. | Recompõe todo o intervalo. | Examinar só as pontas, só a competência de hoje ou só o cadastro de guarda. `app/ponto/management/commands/materializar_turnos.py:13–24`, `app/ponto/services/dia_pago.py:759–765`, `app/ponto/services/fechamento.py:1844–1849`, `app/ponto/services/fechamento.py:1867–1879`. |
| **TXT revogado sem sucessor.** Atingir a competência com a linha revogada ainda no histórico e sem lote publicado. | Executa. | Executa. | Usar `ExportacaoDominio.exists()` como entrega. `app/folha/export.py:676–706`, `app/folha/tests/test_k6_competencia_entregue.py:103–107`, `app/ponto/management/commands/materializar_turnos.py:23–24`. |
| **Lote de holerite publicado.** Sem TXT ou tranca, publicar lote com holerite de pessoa fora do universo do comando, com `empresa_folha` igual à empresa de um integrante. | Recusa pela empresa da folha. | Executa. | Checar só TXT, só o próprio colaborador, só a empresa atual do titular ou exigir tranca. `app/ponto/services/fechamento.py:1841–1853`, `app/ponto/tests/test_marco_da_competencia.py:69–83`, `app/ponto/management/commands/materializar_turnos.py:23–24`. |
| **Empresa vizinha e borda.** Em 23/09, `--dias 0`, A com corte 21 e B com corte 26, ambas no universo. Com TXT 09 só em A, passa. Num segundo arranjo, com TXT 09 só em B, recusa. | A toca 10 e B toca 09. | Executa nos dois arranjos. | Corte fixo 21, mês civil, memo sem empresa ou exclusão do dia de borda. `app/ponto/janelas.py:22–45`, `app/ponto/janelas.py:48–75`, `app/ponto/management/commands/materializar_turnos.py:19–24`, `app/folha/export.py:692–703`. |
| **Zero linha e zero evento.** Primeiro colaborador em competência livre, com célula e turno aberto que o recompute fecharia. Segundo colaborador em empresa com competência entregue. Comparar as linhas completas e a fila antes e depois, e exigir zero chamadas ao recompute. | Recusa com os dois estados intactos, antes de qualquer escrita. | O primeiro pode ter TM refeito e evento inserido antes de chegar ao segundo. | Conferir durante o laço, pular só o bloqueado ou escrever e confiar no rollback para passar no teste. `app/ponto/management/commands/materializar_turnos.py:23–24`, `app/ponto/nucleo.py:61–70`, `app/chamados/tests/test_c20_juiz3_outbox.py:150–160`. |
| **Recorte inteiro aberto.** Janela contida em uma competência aberta, com lote ainda em prévia e TM para recompor. Rodar duas vezes. | Executa e preserva o resultado lógico da segunda passada. | Também recompõe nas duas passadas. | Recusar sempre, tratar upload como publicação ou sair com sucesso sem recompor. `app/ponto/tests/test_marco_da_competencia.py:69–78`, `app/ponto/tests/test_materializar_turnos.py:24–33`, `app/ponto/nucleo.py:61–71`. |

## 6. Arquivos e menor desenho

- **Produção:** `app/ponto/management/commands/materializar_turnos.py`, no `handle` antes do laço. Reusar `competencias_do_intervalo` e `marcos_da_competencia` pelos nomes existentes. Atualizar a docstring que hoje convida a reexecução irrestrita. **Prova:** ampliar `app/ponto/tests/test_materializar_turnos.py`, com o arranjo de turno aberto do teste de outbox para a recusa. `app/ponto/management/commands/materializar_turnos.py:1–3`, `app/ponto/management/commands/materializar_turnos.py:16–27`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/services/fechamento.py:1827–1853`, `app/ponto/tests/test_materializar_turnos.py:12–33`, `app/chamados/tests/test_c20_juiz3_outbox.py:150–160`.
- **Escopo da garantia:** a checagem prévia cobre os marcos lidos antes da escrita. Serialização até o commit contra publicação concorrente [nao verificado]. Para TXT, há `travar_entrega`, com `atomic` aberto e trava de empresa antes da de colaborador. A publicação do holerite trava o lote, portanto a trava de empresa sozinha deixa essa corrida aberta. `app/folha/export.py:599–618`, `app/folha/views.py:133–135`, `app/holerite/management/commands/processar_lote_holerite.py:124–147`.
- **Fora da O175:** núcleo compartilhado, sinais, crons, veredito, flip, regras de folha, K6/K9 e caminho de exceção nominal. Conflito com diff de outra obra em voo [nao verificado]. `app/ponto/nucleo.py:40–71`, `app/ponto/signals.py:19–86`, `app/config/crons.py:398–399`, `app/ponto/services/veredito_celula.py:498`, `app/ponto/services/flip_batida.py:60`, `app/folha/export.py:668–740`, `CLAUDE.md:181–184`, `x_linha_backlog.md:1` (anexo fornecido).

## 7. Perguntas de lei

**0 — abre.** O contrato fornecido e o corte registrado no anexo respondem quando o lote manual deve recusar. L-090, K6 e `marcos_da_competencia` dão as definições necessárias. A ordem da checagem e a eventual serialização são questões técnicas. A confirmação independente do registro do corte específico da O175 fica [nao verificado]. `x_linha_backlog.md:1` (anexo fornecido), `app/docs/LEIS.md:125`, `app/docs/CORTES.md:426`, `app/ponto/services/fechamento.py:1827–1853`, `CLAUDE.md:185–194`.

_2801 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
