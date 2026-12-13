# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 03:38** · publicado em **13/12/2026 03:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 03:38 · sessao 49304ea42ec3 · PUSH-DISPUTA-SEM-PERGUNTA · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda na sombra e construir os RED da varredura e do repasse | onde: app/chamados/services/disputa_emissao.py:684-702,1323-1335

## 1. ENTRADA-DE-OBRA

**(a) Já faz?** O código confirma o convite sem pergunta. No nascimento, `criar_ou_atualizar_disputa` chama o gerador, descarta o retorno e pede o push. Na disputa existente, também descarta o retorno da rodada principal e da cauda de entradas pendentes. Basta `novos` para pedir o push. O remetente usa o primeiro motivo para montar “Toque para responder” e tenta Web Push e FCM. Entrega ao aparelho [nao verificado]. `app/chamados/services/disputa_emissao.py:684-702,1923-1945`

Além dos caminhos que devolvem lista vazia, há um caso em que a lista vem **preenchida e nenhuma pergunta nasceu**. A porta pode devolver uma pergunta canônica de outra disputa, inclusive fechada, com `_criada=False`. O gerador acrescenta essa pergunta ao retorno. `app/chamados/models.py:3305-3320,3529-3541` `app/chamados/services/disputa_emissao.py:449-481`

| Caminho real | Como chega ao convite |
|---|---|
| API e kernel core, `api_bater_ponto` | A saída sem entrada e o ramo da segunda entrada podem enviar `orfao_14h` com o contexto sob `saida_sem_entrada` ou `entrada_sem_saida`. O texto de `orfao_14h` exige data. Sem a data na chave esperada e sem dia de trabalho fornecido pela grade, o gerador pula o motivo. A fixture de saída retroativa sem escala já chega à abertura da disputa. O teste existente de ponta a ponta para o push vazio [nao verificado]. `app/api/views.py:627-651,738-760` `app/api/views_core.py:616-640,727-749` `app/chamados/catalogo/perguntas.py:48-53` `app/chamados/services/disputa_emissao.py:47-91,354-376` `app/api/tests/test_api_bater_ponto.py:197-232` |
| PWA, `triagem_batida` | Envia `saida_sem_entrada` só depois de obter o dia da batida gravada. Esse caminho pode ficar sem pergunta nova por deduplicação ou reuso canônico do mesmo fato. O cenário de data ausente da API tem outra entrada. `app/ponto/views.py:368` `app/ponto/services/triagem_batida.py:645-654,720-741` `app/chamados/services/disputa_emissao.py:420-430,454-481` `app/chamados/models.py:3305-3320` |
| Cron `marcar_foto_ausente_retro --apply`, 08:25 | Revarre três dias e envia `foto_ausente` com o ID da batida. Se a foto segue ausente depois de fechada a disputa anterior e a pergunta daquele episódio continua canônica, a revarredura pode abrir outra disputa, receber a pergunta antiga da porta e chegar ao push com zero filhas na nova disputa. `app/config/crons.py:734` `app/ponto/management/commands/marcar_foto_ausente_retro.py:43-77,93-103` `app/chamados/models.py:3305-3320,3541` `app/chamados/services/disputa_emissao.py:480-481,684-687` |
| Repasse de órfãos, por cron ou ação manual | É outro chamador do mesmo remetente. Sem ata, o repasse pode abrir uma disputa com zero perguntas, acender o aviso e conservar a disputa aberta. Com `notificar_repasse` ligado, chega ao push. A fixture existente comprova a disputa aberta e vazia com `notificar=False`. Os crons usam o padrão `True`: `detectar_ausencias` e `processar_alertas_turno` a cada 5 minutos, `processar_alertas_avancados` a cada 30. `app/chamados/services/disputa_emissao.py:1046,1131,1217-1222,1315-1335` `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:44-61` `app/ponto/management/commands/detectar_ausencias.py:816` `app/ponto/management/commands/processar_alertas_turno.py:385` `app/ponto/management/commands/processar_alertas_avancados.py:159` `app/config/crons.py:398-400` |
| Sinal, cartório e consumo de eventos | A fábrica chega ao emissor pela célula julgada, sob `push_disputa_silenciado`. O backfill também ativa esse silêncio. São caminhos reais de emissão de pergunta com o transporte calado pelo contexto. `app/ponto/signals.py:105,162-192` `app/chamados/signals.py:230` `app/ponto/services/cartorio.py:1171` `app/chamados/reconciliador.py:1608` `app/chamados/services/fabrica_da_celula.py:165-174,218-219,288-301` `app/chamados/management/commands/backfill_fio_morto_e4b.py:467` |

**Já existe guarda?** Sim. A cobrança usa a pendência real do app e recusa lista vazia. O chamador da recobrança exige pergunta viva e sem resposta. No repasse, o fecho pelo C7 retorna antes do push quando o julgamento conclui que nada falta. A falta de ata só acende o aviso e pode passar pelo envio. A varredura tem o silêncio contextual e os filtros de transporte por usuário, assinatura e token. O alerta diário das 08:50 tem outro texto, “Procure a supervisao”, e deduplica por dia. `app/chamados/services/cobranca.py:45-48,140-157` `app/chamados/views.py:1438-1456` `app/chamados/services/disputa_emissao.py:1323-1335,1901-1922` `app/chamados/push_utils.py:20-26,114-118` `app/chamados/fcm_utils.py:101-106` `app/ponto/management/commands/alertar_disputas_pendentes.py:34-64` `app/config/crons.py:800`

**(b) Quanto afeta?** Há registro histórico de 11 disputas sem pergunta no levantamento S127. O total atual e a quantidade de pushes efetivamente entregues [nao verificado]. A trilha `disputa_aberta` registra o nascimento com origem. `pergunta_emitida` registra o nascimento real da pergunta. A agregação não produz a mesma trilha, o emissor descarta os retornos dos transportes e o sucesso FCM registra tipo e ID da mensagem sem ID da disputa. `app/chamados/tests/test_disputa_s127.py:4-5,53-56` `app/chamados/services/disputa_emissao.py:545-581,608-617,1933-1943` `app/chamados/models.py:3553-3564` `app/chamados/fcm_utils.py:85-87`

A sonda mede dois recortes. A fotografia conta disputas abertas sem linha, sem pendência própria e sem pendência própria com canal configurado, além de colaboradores sem pendência alguma. A coorte conta aberturas auditadas da API, PWA e cron da selfie sem lavra de pergunta na janela. Escolhi 60 segundos como janela inicial configurável. Uma lavra tardia ou de outro ato na mesma disputa afeta essa aproximação. A coorte cobre nascimentos auditados pela porta da varredura. O repasse entra na fotografia. `app/chamados/services/pergunta_no_app.py:45-79,106-118` `app/core/canal.py:12-30` `app/chamados/services/disputa_emissao.py:608-617,1161-1166` `app/chamados/models.py:3553-3564`

**Sonda completa**, para passar por stdin a `python3 -B - --schema <schema> --desde <AAAA-MM-DD> --sistema-id <id>`, a partir de `app/`. Usa as funções reais de leitura, a guarda SQL existente e uma transação PostgreSQL somente leitura. Desativa a criação de diretório e os handlers de arquivo do bootstrap. A sintaxe foi conferida. Execução no banco e contagens [nao verificado]. `app/scripts/medir_custo_frota_razao.py:28-45` `app/config/settings/sombra.py:47-60` `app/config/settings/saas.py:117-139,160-164` `app/chamados/management/commands/diff_e3_sombra.py:30-38,109-117` `app/chamados/juizes.py:1354-1364,1422-1424`

```python
import argparse
import json
import logging
import os
import re
import sys
from collections import Counter
from datetime import date, datetime, time, timedelta
from unittest.mock import patch

ORIGENS = {"api_bater_ponto", "pwa_bater_ponto", "cron_foto_ausente"}
RE_ORIGEM = re.compile(r"\borigem=(\S+)\s+chamado=")
RE_DISPUTA = re.compile(r"\bdisputa=(\d+)\s+celula=")


def medir(args):
    import django
    from django.conf import settings

    os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
    with patch("os.makedirs"):
        settings.LOGGING_CONFIG = None
    logging.disable(logging.CRITICAL)
    django.setup()

    from django.contrib.auth.models import User
    from django.db import connection, transaction
    from django.db.models import Exists, OuterRef
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from chamados.juizes import tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import DisputaSupervisao, PerguntaDisputa
    from chamados.services.pergunta_no_app import consulta_do_app
    from core.canal import canal_de_push, com_webpush
    from core.models import LogAuditoria

    db = connection.settings_dict
    if (db["NAME"], db["HOST"]) != ("sombra", "sombra_db"):
        raise RuntimeError("Banco fora da sombra")

    fotografia = Counter(disputas_abertas=0, disputas_sem_linha=0,
                         disputas_sem_pendente_propria=0,
                         disputas_sem_pendente_propria_com_canal=0)
    por_origem = {
        origem: Counter(aberturas_auditadas=0, sem_lavra_na_janela=0)
        for origem in ORIGENS
    }
    janela = timedelta(seconds=args.janela_segundos)
    with schema_context(args.schema), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        with connection.execute_wrapper(somente_leitura):
            if not User.objects.filter(pk=args.sistema_id, username="sistema").exists():
                raise RuntimeError("ID de sistema ausente ou incorreto")
            agora = timezone.now()
            desde = timezone.make_aware(datetime.combine(args.desde, time.min))
            corte = agora - janela
            trilha = LogAuditoria.objects.filter(criado_em__range=(desde, agora))
            aberturas = {}
            for did, ts, desc in trilha.filter(
                modelo="DisputaSupervisao", acao="disputa_aberta"
            ).values_list("objeto_id", "criado_em", "descricao").iterator():
                origem = RE_ORIGEM.search(desc)
                if did is not None and ts <= corte and origem and origem[1] in ORIGENS:
                    aberturas[did] = (ts, origem[1])

            com_lavra = set()
            for ts, desc in trilha.filter(
                modelo="PerguntaDisputa", acao="pergunta_emitida"
            ).values_list("criado_em", "descricao").iterator():
                ref = RE_DISPUTA.search(desc)
                ato = aberturas.get(int(ref[1])) if ref else None
                if ato and ato[0] <= ts <= ato[0] + janela:
                    com_lavra.add(int(ref[1]))
            for did, (_, origem) in aberturas.items():
                grupo = por_origem[origem]
                grupo["aberturas_auditadas"] += 1
                grupo["sem_lavra_na_janela"] += int(did not in com_lavra)

            filhas = PerguntaDisputa.objects.filter(disputa_id=OuterRef("pk"))
            abertas = list(DisputaSupervisao.objects.filter(fechada_em__isnull=True)
                           .annotate(tem_linha=Exists(filhas)).select_related("colaborador"))
            colabs = {d.colaborador_id: d.colaborador for d in abertas}
            web = com_webpush(list(colabs))
            with tranca_em_lote(sistema_pk=args.sistema_id):
                pendentes = {
                    cid: {p.disputa_id for p in consulta_do_app(c, agora=agora)["pendentes"]}
                    for cid, c in colabs.items()
                }
            fotografia["colaboradores_com_disputa_aberta"] = len(colabs)
            sem_pendente = set()
            for disputa in abertas:
                ids = pendentes[disputa.colaborador_id]
                sem_da_disputa = disputa.pk not in ids
                fotografia["disputas_abertas"] += 1
                fotografia["disputas_sem_linha"] += int(not disputa.tem_linha)
                fotografia["disputas_sem_pendente_propria"] += int(sem_da_disputa)
                fotografia["disputas_sem_pendente_propria_com_canal"] += int(
                    sem_da_disputa and canal_de_push(disputa.colaborador, web)
                )
                if not ids:
                    sem_pendente.add(disputa.colaborador_id)
            fotografia["colaboradores_sem_pendente_alguma"] = len(sem_pendente)
    return {"estoque": dict(fotografia), "aberturas_por_origem": dict(por_origem),
            "janela_segundos": args.janela_segundos}


def main():
    sys.dont_write_bytecode = True
    parser = argparse.ArgumentParser()
    parser.add_argument("--schema", required=True)
    parser.add_argument("--desde", type=date.fromisoformat, required=True)
    parser.add_argument("--sistema-id", type=int, required=True)
    parser.add_argument("--janela-segundos", type=int, default=60)
    args = parser.parse_args()
    if args.janela_segundos < 1:
        parser.error("a janela precisa ser positiva")
    try:
        resultado = medir(args)
    except Exception:
        raise SystemExit("Sonda interrompida. Detalhes individuais suprimidos.") from None
    print(json.dumps(resultado, sort_keys=True))


if __name__ == "__main__":
    main()
```

**(c) Cabe na origem?** Sim, como cura de código no emissor. A entrada pode estar válida e ainda encontrar uma pergunta canônica anterior, ou o repasse pode ter razão para aguardar a ata. O aviso de falta de data já existe. A decisão que falta é condicionar o convite ao que a pessoa pode responder. `app/chamados/services/disputa_emissao.py:354-376,684-702,1315-1335` `app/chamados/models.py:3305-3320` `app/chamados/services/pergunta_no_app.py:70-79,106-118`

## 2. MAPA

- **Origem → gravação → transporte.** Batida, cron ou repasse entrega motivo e contexto. O emissor abre ou agrega a disputa e tenta abrir a pergunta pela porta datada ou de conversa. Em seguida o remetente manda `/meu-atendimento/` como URL Web Push. O FCM recebe título, corpo e `tipo='disputa'`. `app/chamados/services/disputa_emissao.py:531-581,602-618,441-481,1933-1943` `app/chamados/fcm_utils.py:73-81,101-106`
- **Toque no PWA.** O service worker ignora a URL do payload e foca a primeira janela encontrada ou abre `/`, o dashboard. A rota web declarada do atendimento é `/chamados/meu-atendimento/`. O destino do toque no APK [nao verificado]. `app/static/sw.js:102-108` `app/core/urls.py:17,24` `app/config/urls.py:28` `app/chamados/urls.py:17`
- **O que a pessoa vê.** No atendimento web, um chamado visível pode mostrar assunto, status e conversa, sem formulário de questionário para aquela disputa. Se a lista da aba Pendências inteira estiver vazia, aparece “Nenhuma pendência. O sistema não está pedindo nada de você.” Uma pendência de outro chamado ou uma ação separada para declarar hora pode aparecer. Na API, quando o colaborador inteiro está sem pendências, `em_disputa` é falso e `perguntas` é `[]`. `app/chamados/views.py:559-569,608-615` `app/templates/chamados/partials/_card_atendimento.html:9-41,73-78,213-229` `app/templates/chamados/meu_atendimento.html:116-128` `app/api/views.py:2485-2487,2542-2557`
- **Padrão.** A porta aplica a decisão usando a fonte única de pendência do app, que já combina C6 e o juiz de resposta da L-130. Os RED selam a consequência observável no transporte. `app/docs/GLOSSARIO.md:12,14-15,26,33` `app/docs/PLANO-PADROES.md:44-49` `app/chamados/services/pergunta_no_app.py:45-79,106-118`

## 3. CENSO FECHADO

Chamadas diretas de produção das funções do desenho na árvore entregue. Os valores novos ficam em memória no ato. O desenho preserva as assinaturas existentes para quem usa os retornos atuais e acrescenta um coletor opcional de nascimentos. `app/chamados/services/disputa_emissao.py:258-305,449-481,649-703`

- **`criar_ou_atualizar_disputa`** — definição em `app/chamados/services/disputa_emissao.py:649`. Chamadas em `app/api/views.py:758`, `app/api/views_core.py:747`, `app/ponto/services/triagem_batida.py:731`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`, `app/chamados/services/fabrica_da_celula.py:172`. Reexport em `app/chamados/models.py:5417`.
- **`gerar_perguntas_disputa` e `perguntar_entradas_pendentes`** — definições em `app/chamados/services/disputa_emissao.py:258,301`. O gerador é chamado em `app/chamados/services/disputa_emissao.py:295,685,697`, `app/chamados/services/fabrica_da_celula.py:174` e `app/chamados/management/commands/smoke_chamados.py:103`. A cauda é chamada em `app/chamados/services/disputa_emissao.py:700,1315`. Ambos são reexportados em `app/chamados/models.py:5417`.
- **`criar_disputa_a_partir_de_chamados_orfaos`** — definição em `app/chamados/services/disputa_emissao.py:1046`. Chamadas em `app/chamados/services/acoes_disputa.py:229`, `app/chamados/services/pergunta_no_app.py:289`, `app/chamados/services/cobrar_dia.py:49`, `app/ponto/management/commands/processar_alertas_avancados.py:159`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/detectar_ausencias.py:816,828`. **`criar_disputa_ancora_de_chamado`** — definição em `app/chamados/services/disputa_emissao.py:1347`, chamada em `app/chamados/services/acoes_disputa.py:196`. Ambos são reexportados em `app/chamados/models.py:5417`.
- **Remetente e silêncio.** `_enviar_push_disputa_colab` tem quatro chamadas de produção no próprio arquivo e um reexport. `_PUSH_SILENCIADO` e `_PUSH_PREVISTOS` são escritos e restaurados pelo contexto e lidos pelo remetente. Os consumidores de produção do contexto são a fábrica e o backfill. `app/chamados/services/disputa_emissao.py:31,686,702,1335,1426,1897-1922` `app/chamados/models.py:5417` `app/chamados/services/fabrica_da_celula.py:218` `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`
- **Valores e campos.** `_abrir_ou_agregar_disputa` calcula `nascida` e `novos`, e a varredura os consome. As portas `abrir` e `abrir_conversa` devolvem `_criada` ao gerador. A porta do modelo continua gravando o vínculo da pergunta e a consulta do app continua lendo o vínculo e o estado. O coletor proposto recebe `(pk, motivo)` apenas no nascimento real do gerador e da sua cauda. A porta de convite consome esses valores. O desenho altera zero campos persistidos. `app/chamados/services/disputa_emissao.py:545-581,602-618,449-481,674-702` `app/chamados/models.py:2933-2939,3305-3332,3541-3564` `app/chamados/services/pergunta_no_app.py:53-79,106-118`
- **Leitor canônico reutilizado.** `consulta_do_app` já é chamada pela API, aviso de texto, cobrança e projeção do app. `particao_do_app` também é lida pela tarefa do dia. A nova leitura proposta fica no emissor. `app/api/views.py:989,2485` `app/chamados/services/aviso_pendencia.py:9` `app/chamados/services/cobranca.py:48` `app/chamados/services/pergunta_no_app.py:79,106-118,133` `app/chamados/services/tarefa_do_dia.py:672-673`

## 4. DESENHO NA ORIGEM E RED

Na varredura, coletar só os IDs que a porta devolveu com `_criada=True`, incluindo os da cauda quando ela roda. Para disputa nova, considerar os motivos da entrada. Para disputa já aberta, manter a cadência de `novos`. A porta de convite intersecta os candidatos com as pendências reais da própria disputa e usa um motivo dessa interseção no texto. No repasse, escolhi manter a cadência de `notificar_repasse` e exigir pendência da própria disputa entre os motivos anunciados. Na âncora, a candidata é a conversa que acabou de abrir. Assim o repasse sem ata continua aberto, com seu aviso interno e sem convite quando o app está vazio. `app/chamados/services/disputa_emissao.py:295-298,449-481,684-702,1131,1315-1335,1414-1426,1926-1937` `app/chamados/services/pergunta_no_app.py:70-79,106-118`

Na varredura, manter o agrupamento e as duas etapas de pergunta sob a mesma transação e a ordem de trava existente. Isso cobre a corrida em que uma chamada ganha `novos` e outra ganha o nascimento da pergunta. Para envio real, publicar depois do commit e reler a pendência candidata antes do transporte. Para silêncio ou coleta de previstos, resolver no contexto do ato, antes de ele restaurar o `ContextVar`. Essa escolha preserva a prévia do backfill e cobre rollback de uma transação externa. `app/chamados/services/disputa_emissao.py:531-547,677-702,1901-1922` `app/chamados/models.py:3375-3380` `app/chamados/management/commands/backfill_fio_morto_e4b.py:455-491`

Casos propostos. Nos RED de transporte, observar Web Push e FCM com dublês e exercitar as portas reais de emissão e leitura. Resultado da execução dos RED e dos mutantes [nao verificado]. `app/chamados/services/disputa_emissao.py:1933-1943`

| RED ou controle | Fixture e asserto | Mutante que mata |
|---|---|---|
| 

[truncado em 20000 de 24660 caracteres]

## 13/12 03:37 · sessao 4d121bc17796 · CARD-SEM-DIA-OFERECE-FORMULARIO · leitura · origem=Code

RESUMO: achado | proximo: medir na sombra e fixar os REDs de HTML e API | onde: app/chamados/services/fio.py:624

## 1. Entrada de obra

**Já faz?** A porta já recusa a declaração quando o juiz do dia devolve `None`. O card ainda oferece os formulários nessa situação. O fio inicializa `em_regularizacao_pela_supervisao=False`, pula o chamado sem dia e deixa o template cair no ramo com “Enviar hora” e, quando há opções de escape, “Enviar motivo”. Para entradas válidas, as duas portas devolvem `sem_data` com a mesma mensagem. O teste existente, apesar do nome, só verifica que o flag do O318 fica falso. Ele não renderiza o card nem chama a porta nesse caso. `app/chamados/services/fio.py:515`, `app/chamados/services/fio.py:624`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/chamados/partials/_card_atendimento.html:397`, `app/templates/chamados/partials/_card_atendimento.html:406`, `app/chamados/services/declaracao_texto.py:190`, `app/chamados/services/declaracao_texto.py:321`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201`

**Quanto afeta?** A sombra de 18/10 registrou **680 de 2.890 cards de furo sem pergunta viva**, ou **23,5%**. O número atual e a renderização em produção ficam [nao verificado]. `app/docs/BACKLOG.md:1809`, `app/chamados/services/declaracao_texto.py:564`

| Superfície | O que a árvore serve |
|---|---|
| **Meu Atendimento e PWA** | O colaborador pode ver o chamado sem dia na lista principal. O recorte usa `criado_em` na competência da empresa, com exceção para destinos de pergunta viva, exclui silenciados e módulos internos. `VIVOS` inclui `aberto`, `em_analise` e `registrado`. O formulário genérico do furo exige `aberto` ou `em_analise`, sem ticket GLPI e sem pergunta viva acionável. As abas Pendências e Solicitações incluem o mesmo partial. `app/chamados/catalogo/motor.py:24`, `app/chamados/services/janela_colab.py:49`, `app/chamados/views.py:560`, `app/chamados/views.py:607`, `app/chamados/services/fio.py:535`, `app/templates/chamados/meu_atendimento.html:127`, `app/templates/chamados/meu_atendimento.html:144`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/base_app.html:8` |
| **Consulta de arquivados e antigos** | Tem rota e lista próprias, com link para o detalhe. O card de declaração do Meu Atendimento não é incluído nessa lista. `app/chamados/views_arquivar.py:185`, `app/templates/chamados/partials/_meus_arquivados.html:27` |
| **API e app nativo** | `GET /api/chamados/v2/` usa a mesma janela e inclui o chamado sem dia. Para ele, devolve marcos `[]`, marco único `null` e regularização `false`. `pode_responder` continua verdadeiro inclusive para `registrado`, pois significa apenas que o chamado não está encerrado. O POST dessa API anexa texto. A declaração de hora vai pela rota `/chamados/local/<id>/responder/`. A v1 retorna `410`. O botão nos binários iOS e Android atuais fica [nao verificado]. `app/api/views.py:868`, `app/api/views.py:955`, `app/api/views.py:966`, `app/api/views.py:994`, `app/api/views.py:1043`, `app/api/views.py:1089`, `app/api/views.py:1123`, `app/api/views.py:1147`, `app/chamados/urls.py:45` |
| **Admin, DP e gestor** | O fio completo e o modal reaproveitam `montar_chamados_fio` sem o recorte da janela. Renderizam templates próprios. O modal oferece “Aplicar … e validar” a partir de `propostas_texto`, e o leitor já retorna `[]` se o dia não for derivável. `app/chamados/views.py:660`, `app/chamados/views.py:677`, `app/chamados/views.py:698`, `app/chamados/views.py:870`, `app/chamados/views.py:890`, `app/chamados/views.py:928`, `app/chamados/services/fio.py:704`, `app/chamados/services/declaracao_texto.py:622`, `app/templates/chamados/partials/modal_fio.html:128` |

**Cabe na origem?** Cabe na origem da **decisão de oferecer o formulário**, em `declaracao_texto.py`. A validação já existe. A frase e a orientação também já existem: “Chamado sem dia; fale com a supervisao.” Hoje aparecem como erro depois do POST. A cura é disponibilizar a mesma recusa antes do envio e suprimir as duas ações que dependem de dia. Um botão ou link de contato específico para esse caso fica [nao verificado]. Para emissão, há caminhos que já gravam `data_turno` e há acervo sem dia registrado no catálogo. Validar a emissão pode prevenir casos novos de um emissor identificado, mas não corrige o card do acervo. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/views.py:1066`, `app/chamados/views.py:1090`, `app/templates/chamados/meu_atendimento.html:415`, `app/templates/chamados/meu_atendimento.html:443`, `app/ponto/management/commands/detectar_ausencias.py:703`, `app/ponto/management/commands/processar_alertas_turno.py:335`, `app/chamados/catalogo/modulos.py:18`, `app/docs/LEIS-UI.md:39`

### Sonda de contagem

A sonda mede o acervo por status, o formulário que o HTML realmente renderiza e os registros que o GET realmente entrega. Para reproduzir o recorte histórico, compare `acervo_sem_dia_e_sem_pergunta_viva` com `acervo_sem_pergunta_viva`. Para exposição na tela, compare `html_sem_dia_oferece_hora` com `html_oferece_hora`. Ela testa as portas reais somente em chamados que o juiz já classificou como sem dia. O único efeito substituído é `nota.marcar_lidas`, pois o GET faz um `UPDATE`. A configuração aponta para o banco lateral `sombra`, schema `juliani`, e a transação é somente leitura. Sintaxe conferida. Execução contra o banco e contagens atuais [nao verificado]. `app/chamados/services/fio.py:448`, `app/chamados/juizes.py:90`, `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/api/views.py:1015`, `app/chamados/services/nota.py:126`, `app/config/settings/sombra.py:7`, `app/config/settings/sombra.py:28`

A partir de `app/`, passe o bloco abaixo pela entrada padrão de `python3 -B -`. A saída contém só contagens e, em caso de falha, o tipo da exceção.

```python
import json
import logging
import os
import sys
from collections import Counter
from unittest.mock import patch

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"


def medir():
    import django
    from django.conf import settings

    settings.LOGGING_CONFIG = None
    django.setup()

    from django.db import connection, transaction
    from django.template.loader import render_to_string
    from django_tenants.utils import schema_context
    from rest_framework.test import APIRequestFactory, force_authenticate

    from api.views import api_chamados_v2
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dia_do_fato
    from chamados.models import ChamadoColaborador
    from chamados.services import declaracao_texto as decl, nota
    from chamados.services.fio import montar_chamados_fio
    from colaboradores.models import Colaborador

    if connection.vendor != "postgresql" or connection.settings_dict["NAME"] != "sombra":
        raise RuntimeError("A sonda requer PostgreSQL no banco sombra.")

    totais = {status: Counter() for status in VIVOS}
    pessoas = Counter()
    rf = APIRequestFactory()

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        universo = ChamadoColaborador.objects.filter(
            modulo_origem__in=CALADOS_POR_ISENCAO, status_local__in=VIVOS
        )
        ids = universo.order_by().values_list("colaborador_id", flat=True).distinct()
        colabs = Colaborador.objects.filter(pk__in=ids).select_related("empresa", "usuario")
        escapes = decl.escapes_disponiveis()

        for colab in colabs.iterator(chunk_size=100):
            pessoas["com_furo_vivo_no_acervo"] += 1
            acervo = {
                ch.pk: ch for ch in montar_chamados_fio(colab)
                if ch.eh_furo and ch.status_local in VIVOS
            }
            sem_dia = {pk for pk, ch in acervo.items() if dia_do_fato(ch) is None}
            for pk, ch in acervo.items():
                n = totais[ch.status_local]
                n["acervo_furo_vivo"] += 1
                n["acervo_sem_dia"] += pk in sem_dia
                n["acervo_sem_pergunta_viva"] += not ch.tem_pergunta_viva
                n["acervo_sem_dia_e_sem_pergunta_viva"] += (
                    pk in sem_dia and not ch.tem_pergunta_viva
                )

            user = colab.usuario
            if user is None or not user.is_active:
                pessoas["sem_usuario_ativo"] += 1
                continue

            html_afetados = set()
            for ch in montar_chamados_fio(colab, so_janela=True):
                if ch.pk not in acervo:
                    continue
                n = totais[ch.status_local]
                n["html_lista_furo_vivo"] += 1
                n["html_lista_sem_dia"] += ch.pk in sem_dia
                html = render_to_string("chamados/partials/_card_atendimento.html", {
                    "chamado": ch, "escapes_colab": escapes,
                    "cor_disputas_map": {}, "csrf_token": "NOTPROVIDED",
                })
                oferece_hora = 'class="form-declara-hora"' in html
                oferece_escape = 'class="form-escape"' in html
                n["html_oferece_hora"] += oferece_hora
                n["html_sem_dia_oferece_hora"] += ch.pk in sem_dia and oferece_hora
                n["html_sem_dia_oferece_escape"] += ch.pk in sem_dia and oferece_escape
                if ch.pk in sem_dia and oferece_hora:
                    html_afetados.add(ch.pk)
                    r = decl.declarar_hora_colab(ch, "08:03", "esqueci", user)
                    n["porta_hora_confirma_sem_data"] += r["estado"] == "sem_data"
                if ch.pk in sem_dia and oferece_escape and escapes:
                    r = decl.declarar_nao_trabalhou(ch, escapes[0][0], user)
                    n["porta_escape_confirma_sem_data"] += r["estado"] == "sem_data"

            pessoas["html_com_form_hora_sem_dia"] += bool(html_afetados)
            req = rf.get("/api/chamados/v2/")
            force_authenticate(req, user=user)
            with patch.object(nota, "marcar_lidas", return_value=0):
                resp = api_chamados_v2(req)
            if resp.status_code != 200:
                raise RuntimeError("GET v2 sem sucesso.")

            itens = resp.data["chamados"]
            pessoas["api_com_furo_vivo_sem_dia"] += any(item["id"] in sem_dia for item in itens)
            for item in itens:
                pk = item["id"]
                if pk not in acervo:
                    continue
                n = totais[acervo[pk].status_local]
                n["api_lista_furo_vivo"] += 1
                n["api_lista_sem_dia"] += pk in sem_dia
                n["api_sem_dia_pode_responder"] += pk in sem_dia and item["pode_responder"]
                recusa = item.get("recusa_declaracao_furo") or {}
                n["api_sem_dia_sem_sinal_sem_data"] += (
                    pk in sem_dia and recusa.get("estado") != "sem_data"
                )
                n["api_tambem_no_html_com_form_hora_sem_dia"] += pk in html_afetados

    return {"por_status": totais, "colaboradores": pessoas}


if __name__ == "__main__":
    logging.disable(logging.CRITICAL)
    try:
        print(json.dumps(medir(), ensure_ascii=False, sort_keys=True, indent=2))
    except Exception as exc:
        print("sonda interrompida: " + type(exc).__name__, file=sys.stderr)
        sys.exit(1)
```

## 2. Mapa curto

- **Emissão → chamado.** O emissor grava módulo e contexto, e `ChamadoColaborador.abrir` pode ligar a célula a partir do dia forte. Na leitura, `dia_do_fato` tenta célula, data de catálogo ou `data_turno`, batida identificada, disputa de origem e, por último, os carimbos legados do contexto. `criado_em` serve à janela da lista. `app/ponto/management/commands/detectar_ausencias.py:703`, `app/chamados/models.py:1025`, `app/chamados/models.py:1291`, `app/chamados/juizes.py:59`, `app/chamados/juizes.py:90`, `app/chamados/juizes.py:148`, `app/chamados/services/janela_colab.py:67`
- **Chamado → porta e projeção → tela.** As duas portas leem o juiz do dia. O lote já devolve `dia_por_chamado` inclusive com `None`. Fio e API descartam esse `None` antes da projeção por marco, que também devolve `[]` quando chamada isoladamente. A lista vazia perde a distinção entre dia ausente, sem ata e dia sem faltantes. Esse é o ponto em que a recusa deixa de chegar à tela. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/services/declaracao_texto.py:489`, `app/chamados/services/declaracao_texto.py:599`, `app/chamados/services/fio.py:624`, `app/api/views.py:1061`
- **Padrão.** Juiz único para o dia e para a recusa, evitando a derivação paralela. A casca consome o resultado e aplica L4, “botão só existe se age”. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:26`, `app/docs/LEIS-UI.md:39`

## 3. Censo fechado da fatia proposta

O censo cobre os acessos diretos de produção na árvore entregue. `recusa_declaracao_furo` é o nome proposto para o dado de apresentação. Os consumidores dos binários nativos ficam [nao verificado]. `app/api/views.py:1043`, `app/api/views.py:1147`

| Campo ou função | Quem produz ou escreve | Quem lê ou chama |
|---|---|---|
| Resultado `sem_data` das duas portas | `app/chamados/services/declaracao_texto.py:190`, `app/chamados/services/declaracao_texto.py:308` | POST em `app/chamados/views.py:1066` e `app/chamados/views.py:1090`. O JS lê o erro em `app/templates/chamados/meu_atendimento.html:415` e `app/templates/chamados/meu_atendimento.html:443`. |
| `dia_por_chamado` do lote | `app/chamados/services/declaracao_texto.py:583`, `app/chamados/services/declaracao_texto.py:599` | `app/chamados/services/fio.py:624`, `app/api/views.py:1061`. A cura consumiria o valor também quando for `None`. |
| `montar_chamados_fio` | `app/chamados/services/fio.py:448` | Meu Atendimento `app/chamados/views.py:570`, fio gestor `app/chamados/views.py:678`, modal completo `app/chamados/views.py:890`, modal parcial `app/chamados/services/fio.py:704`. |
| `api_chamados_v2` | `app/api/views.py:955` | Rota `app/api/urls.py:73`. Há teste do contrato O318 em `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:235`. |
| `recusa_declaracao_furo` proposto | A decisão sairia da guarda compartilhada em `app/chamados/services/declaracao_texto.py:200`. Os dois pontos de projeção seriam `app/chamados/services/fio.py:624` e `app/api/views.py:1061`, com serialização em `app/api/views.py:1147`. | O partial leria a mensagem em `app/templates/chamados/partials/_card_atendimento.html:222`. Os incluidores são `app/templates/chamados/meu_atendimento.html:127` e `app/templates/chamados/meu_atendimento.html:144`. |

A fatia trabalha com um dado transitório. Os campos persistidos `contexto_json`, `celula`, `modulo_origem`, `status_local` e `ticket_id_glpi` ficam fora da edição proposta. O resultado de `sem_data` também fica fora de `pode_responder`, que atende ao contrato geral do chamado na API. `app/chamados/models.py:52`, `app/chamados/models.py:59`, `app/api/views.py:966`, `app/api/views.py:1123`

## 4. Desenho na origem e REDs

Extrair em `declaracao_texto.py` o retorno antecipado comum das duas portas. A guarda recebe o dia já resolvido e devolve a recusa existente para `None`. Fio e API usam essa guarda com o valor do lote **antes** do `continue`. O partial ganha um ramo para exibir `msg` sem os dois formulários, dentro das guardas atuais de status, GLPI, furo e pergunta viva. `validada_sem_registro` mantém a frase própria do O318. A revalidação da hora sob trava continua no ponto atual. `app/chamados/services/declaracao_texto.py:200`, `app/chamados/services/declaracao_texto.py:332`, `app/chamados/services/declaracao_texto.py:359`, `app/chamados/services/fio.py:624`, `app/api/views.py:1061`, `app/templates/chamados/partials/_card_atendimento.html:213`

| Caso proposto | Fixture e asserto | Mutante que deve morrer |
|---|---|---|
| `test_RED_sem_dia_exibe_recusa_e_retira_os_dois_formularios` | Furo `aberto` da janela, sem GLPI, sem pergunta viva e sem nenhum degrau de data. Fazer os dois POSTs válidos como dono, com toque na hora. Ambos dão `400/sem_data` com a mesma frase. Renderizar pelo fio e exigir a frase e ausência de `form-declara-hora` e `form-escape`. `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:97`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201`, `app/chamados/views.py:1042` | Manter o `continue` antes da recusa, mostrar só um aviso com formulário ou esconder só a hora. |
| `test_RED_api_v2_publica_a_recusa_da_porta` | Mesmo chamado no GET autenticado, com um segundo furo datado. Exigir que os dois IDs cheguem, que só o primeiro carregue o mesmo `estado` e `msg` do POST e que seu `pode_responder` continue verdadeiro. `app/api/views.py:994`, `app/api/views.py:1061`, `app/api/views.py:1123` | Curar apenas HTML, retirar o chamado da lista ou derrubar `pode_responder` como atalho. |
| `test_MORDE_sem_data_turno_com_dia_derivavel_mantem_formulario` | Furo sem a chave `data_turno`, com uma célula ligada e marco gravável. Repetir com o último degrau válido em `entrada_timestamp`. Exigir dia real, ausência da recusa no card e formulário presente. `app/chamados/juizes.py:102`, `app/chamados/juizes.py:148`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:64` | Testar ausência da chave JSON ou de `celula_id` na casca. |
| `test_MORDE_dia_sem_ata_ou_sem_faltantes_nao_vira_sem_data` | Dias deriváveis com `sem_celula` e com projeção vazia por falta de marcos. Exigir ausência da nova recusa. No primeiro, manter o formulário e o retorno `indeterminado`. No segundo, preservar o comportamento coberto pelo O318. `app/chamados/services/declaracao_texto.py:348`, `app/chamados/services/declaracao_texto.py:523`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:180` | Tratar `[]` como ausência de dia ou ligar o sinal de falta de ata durante a leitura. |
| `test_MORDE_pergunta_viva_e_carimbo_conservam_as_acoes_proprias` | Para a pergunta viva, usar disputa de outro chamado do mesmo colaborador com destino no card sem dia. Exigir o formulário da pergunta e ausência de declaração genérica. Para o carimbo, usar o caso de marco validado sem registro e o dia misto, e exigir respectivamente a frase O318 e o formulário do marco ainda gravável. `app/chamados/services/fio.py:493`, `app/chamados/services/fio.py:539`, `app/templates/chamados/partials/_card_atendimento.html:78`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:108`, `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:165` | Pôr a recusa acima da pergunta viva, reutilizar a frase do carimbo ou esconder o dia misto inteiro. |

Contraexemplos de borda para o primeiro RED: repetir com `em_analise`, que tem o mesmo formulário. Em `registrado` e em card com GLPI, exigir ausência do formulário e do novo aviso da declaração. Em chamado silenciado ou fora da janela sem pergunta, exigir ausência da lista principal. Em chamado comum, preservar o formulário de texto. REDs e mutantes descritos, execução [nao verificado]. `app/chamados/catalogo/motor.py:24`, `app/chamados/services/janela_colab.py:61`, `app/templates/chamados/partials/_card_atendimento.html:213`, `app/templates/chamados/partials/_card_atendimento.html:429`

## 5. Arquivos e cruzamento

- **Fatia proposta.** `app/chamados/services/declaracao_texto.py:190` para a recusa comum, `app/chamados/services/fio.py:624` e `app/api/views.py:1061` para a projeção, `app/templates/chamados/partials/_card_atendimento.html:222` para a renderização e `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:201` p

[truncado em 20000 de 21492 caracteres]

## 13/12 03:37 · sessao 92b6c9c8ba4e · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certifica o RED-CERTO e opus verifica | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:186

Os seis casos entraram em Git real. Os quatro commits temporários usam os mesmos segundos de autoria e committer, derivados de instantes literais com offset `-03:00`. `julga` ficou intacta e a chamada viva faz uma leitura do relógio. `bin/tests/test_hora_da_secao_nao_e_futura.sh:51`, `:152`, `:172`, `:186`, `:216`, `:286`

| Mutante executado em memória | Caso que deu RED |
|---|---|
| Aceitar avanço de pelo menos uma hora no mesmo dia | `futuro longo no mesmo dia` aceitou `16:3x`, 115 min à frente. `bin/tests/test_hora_da_secao_nao_e_futura.sh:189` |
| Acusar passado de mais de uma hora | `passado longo no mesmo dia` acusou `12:3x`, 125 min antes. `bin/tests/test_hora_da_secao_nao_e_futura.sh:188` |
| Usar o mês da autoria no título | `futuro na virada do mes` aceitou `01/11`. Isolado, `passado na virada do mes` perdeu o título `31/10` ao tentar montá-lo como 31 de novembro. `bin/tests/test_hora_da_secao_nao_e_futura.sh:190`, `:192` |
| Trocar o fuso do juiz para UTC | `futuro longo no mesmo dia` aceitou `16:3x`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:33`, `:189` |
| Pular rascunhos legados | `rascunho legado pontual` contou um título em vez de dois. Isolado, `rascunho legado futuro` perdeu a acusação de `14:4x`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:217`, `:221` |

Os mutantes de l7b/l7c descritos nos anexos também caíram. Usar a hora da autoria inverteu os vereditos de `13:36` e `15:34` nas três formas e nos dois dias. Limitar o blame à linha 10282 falhou no primeiro caso curto. Recortar até 10282 em relatos longos deixou um julgável e perdeu a acusação da linha 10389. `bin/tests/test_hora_da_secao_nao_e_futura.sh:188`, `:229`, `:238`

O RELATO saiu `rc=0`, com **2 julgáveis e 0 futuros**, em **11,193 s** com a árvore gravável e **14,141 s** com escrita na árvore bloqueada por Landlock e uma pasta temporária isolada. O kernel recusou o namespace do `bwrap`. O `git status --porcelain` foi idêntico antes e depois da execução gravável, com apenas o selo modificado. Nenhum arquivo de prova ficou na cópia. `app/docs/RELATO.md:10282`, `:10389`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:18`, `:286`

## 13/12 03:34 · sessao 26ba37059c26 · - · - · origem=Ronald (tmux)

- No PWA, o toque fecha a notificação e foca a primeira janela disponível ou abre `/`, que é o dashboard. A URL `/meu-atendimento/` enviada no WebPush é ignorada pelo worker. A rota declarada para o atendimento é `/chamados/meu-atendimento/`. O FCM recebe `tipo='disputa'`, título e corpo, sem URL explícita nesse fluxo. Navegação no APK [nao verificado]. `app/static/sw.js:102-108`, `app/core/urls.py:17,24`, `app/config/urls.py:28`, `app/chamados/urls.py:17`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/fcm_utils.py:73-81`.
- No atendimento web, o chamado visível conserva assunto, status e conversa, mas o questionário depende de `perguntas_disputa` e o formulário de `p.viva`. A aba Pendências exibe «Nenhuma pendência. O sistema não está pedindo nada de você.» apenas quando a lista de chamados está vazia. Um chamado de furo pode oferecer separadamente a declaração de hora. Na API, sem nenhuma pendência do colaborador, `em_disputa` é falso e `perguntas` é `[]`. `app/chamados/views.py:559-569,608-615`, `app/templates/chamados/partials/_card_atendimento.html:9-41,73-78,213-229`, `app/templates/chamados/meu_atendimento.html:116-128`, `app/api/views.py:2485-2487,2542-2557`.
- A guarda compartilhada `push_disputa_silenciado` é contextual e cobre a fábrica e o backfill. A cobrança por colaborador recusa zero pendências pelo leitor do app. A rota de recobrança também exige pergunta sem resposta e viva. A porta de repasse pode fechar pelo C7 antes do envio, mas a falta de ata conserva a disputa e ainda alcança o envio se `notificar_repasse` estiver ativo. Nenhuma dessas guardas verifica a pendência nas duas chamadas da varredura. `app/chamados/services/disputa_emissao.py:685-702,1315-1336,1901-1922`, `app/chamados/services/fabrica_da_celula.py:218`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/chamados/services/cobranca.py:45-48,140-157`, `app/chamados/views.py:1438-1456`.
- Para medir, `consulta_do_app` aplica C6 e L-130 e diferencia pendente de histórico. A sonda deve semear `tranca_em_lote` com o ID do usuário de sistema lido por `SELECT`, pois a resolução padrão usa `get_or_create`. O instrumento existente `diff_e3_sombra` já oferece a guarda de SQL e o padrão de semeadura. A fotografia mede pendências atuais e alcance configurado, pois o emissor descarta recibos e o sucesso FCM não inclui ID da disputa. `app/chamados/services/pergunta_no_app.py:45-79,106-118`, `app/chamados/juizes.py:1354-1364,1422-1424`, `app/core/utils.py:17`, `app/chamados/management/commands/diff_e3_sombra.py:30-38,109-117`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/fcm_utils.py:85-87`.
- Um retorno não vazio da geração não basta para decidir envio. A função recebe `(p, _criada)` e acrescenta `p` mesmo quando `_criada` é falso. Um teste com pergunta devolvida pela porta e sem pendência real mata o mutante de usar `bool(retorno)`. O padrão aplicável é uma fonte única para pendência, seguindo C6 e L-130. `app/chamados/services/disputa_emissao.py:446-481`, `app/chamados/services/pergunta_no_app.py:70-79,106-118`, `app/docs/PLANO-PADROES.md:44-49`.

## 13/12 03:34 · sessao 698354c660a0 · - · - · origem=Ronald (tmux)

- **API e kernel core:** `api_bater_ponto` registra a saída retroativa sem entrada como motivo `orfao_14h`, mas grava a data em `saida_sem_entrada`. O ramo da segunda entrada registra o mesmo motivo com contexto `entrada_sem_saida`. A pergunta depende de contexto próprio ou de fallback pela grade com `tipo_dia='trabalho'`. Sem isso, a geração retorna vazia e a disputa nova chama o push. O caso retroativo sem escala já tem fixture que confirma a entrada no ramo. Para testar só o `orfao_14h`, fornecer selfie válida. `app/api/views.py:627-651`, `app/api/views.py:738-760`, `app/api/views_core.py:616-640`, `app/api/views_core.py:727-749`, `app/chamados/services/disputa_emissao.py:47-91`, `app/chamados/services/disputa_emissao.py:349-375`, `app/chamados/services/disputa_emissao.py:684-687`, `app/api/tests/test_api_bater_ponto.py:197-232`.

- **PWA e cron da selfie:** PWA chama com `saida_sem_entrada` e dia de turno resolvido. O cron `marcar_foto_ausente_retro --apply` chama com `foto_ausente` e identidade da batida, revarrendo três dias. Uma pergunta canônica já existente em disputa fechada pode ser reutilizada sem nenhum filho na disputa nova. O gerador inclui o retorno mesmo com `_criada=False`. Fixture do cron: rodada cria pergunta datada, admin carimba e fecha, segunda rodada mantém candidata sem foto e reaproveita a canônica na disputa antiga. `app/ponto/services/triagem_batida.py:724-741`, `app/config/crons.py:734`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:45`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:61-74`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:93-103`, `app/chamados/models.py:2910`, `app/chamados/models.py:3305-3310`, `app/chamados/models.py:3543`, `app/chamados/services/disputa_emissao.py:481`, `app/ponto/tests/test_bug126_selfie_invisivel.py:65-78`.

- **Repasse de órfãos:** com ata ausente, o repasse mantém a disputa aberta, acende o aviso e ainda alcança o mesmo push se `notificar_repasse`. Ele fecha e retorna antes do push se `pode_fechar` e não houve abstenção. Os crons `detectar_ausencias`, `processar_alertas_turno` e `processar_alertas_avancados` chegam ao repasse com notificação padrão. A fixture de ausência de ata já confirma disputa aberta com zero perguntas e usa `notificar=False`. `app/chamados/services/disputa_emissao.py:1046`, `app/chamados/services/disputa_emissao.py:1131`, `app/chamados/services/disputa_emissao.py:1219-1222`, `app/chamados/services/disputa_emissao.py:1254-1257`, `app/chamados/services/disputa_emissao.py:1285-1288`, `app/chamados/services/disputa_emissao.py:1315-1335`, `app/ponto/management/commands/detectar_ausencias.py:816`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/processar_alertas_avancados.py:159`, `app/config/crons.py:398-400`, `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:51-61`, `app/chamados/tests/test_hx_disputa_muda.py:44-50`.

- **Sinais e silenciamento:** `fabrica_da_celula.perguntar`, quinto chamador de produção de `criar_ou_atualizar_disputa`, só é chamado sob silenciamento. Julgamento do cartório por sinais passa por essa fábrica, assim como o backfill. O silêncio é um `ContextVar`, inclusive para coleta de pushes previstos. Se o envio for agendado para depois do commit, a condição e o coletor precisam ser capturados no contexto do ato. `app/chamados/services/fabrica_da_celula.py:165-174`, `app/chamados/services/fabrica_da_celula.py:218-219`, `app/ponto/services/cartorio.py:1171`, `app/ponto/signals.py:105`, `app/ponto/signals.py:162-192`, `app/chamados/signals.py:230`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/chamados/services/disputa_emissao.py:1901-1922`.

- **Impacto:** a trilha grava origem do nascimento, e os retornos do Web Push e do FCM são descartados. O estoque atual pode medir vazias, sem pendente da própria disputa e sem pendente de todo o colaborador pela `consulta_do_app`. Entrega histórica e toque ficam [nao verificado]. Os sete casos de `batida_fora_escala_grave` no backlog pertencem à medida da disputa vazia, não à medida de push entregue. `app/chamados/services/disputa_emissao.py:608-615`, `app/chamados/services/disputa_emissao.py:1933-1941`, `app/chamados/services/pergunta_no_app.py:70-79`, `app/chamados/services/pergunta_no_app.py:106-118`, `app/docs/BACKLOG.md:2268`, `app/docs/BACKLOG.md:2586`.

## 13/12 03:33 · sessao d133c719a860 · - · - · origem=Ronald (tmux)

- O erro de usar a lista retornada como prova de nascimento é verificável. `gerar_perguntas_disputa` acrescenta a pergunta mesmo com `_criada=False`, e `PerguntaDisputa.abrir` pode devolver uma pergunta de outra disputa. A cura pode transportar separadamente os nascimentos reais das duas etapas, preservar os retornos atuais e cruzar os IDs com `consulta_do_app`, que já determina o que está pendente. `app/chamados/services/disputa_emissao.py:295,449-481,684-702`; `app/chamados/models.py:3305-3320,3529,3541`; `app/chamados/services/pergunta_no_app.py:70-79,106-118`.
- O repasse sem ata é outro caminho para o mesmo texto. O teste existente comprova disputa aberta e zero perguntas com `notificar=False`. Com o default `True`, o ramo sem ata acende o alerta, conserva a disputa e alcança a chamada de push. `detectar_ausencias` chama o repasse pelo default. Na âncora, a conversa é aberta antes de avisar. `app/chamados/tests/test_hx_disputa_muda_sem_ata.py:44-61`; `app/chamados/services/disputa_emissao.py:1046,1131,1217-1222,1323-1335,1414-1426`; `app/ponto/management/commands/detectar_ausencias.py:804-816`.
- A sonda de estoque pode chamar `consulta_do_app`, `com_webpush` e `canal_de_push`. `disputa_aberta` registra origem/motivos só no nascimento e `pergunta_emitida` só na inserção. O log FCM não correlaciona com ID de disputa e o Web Push retorna contagens que o emissor descarta. Alcance de entrega histórico [nao verificado]. `app/chamados/services/pergunta_no_app.py:70-79`; `app/core/canal.py:12-30`; `app/chamados/services/disputa_emissao.py:608-617,1933-1943`; `app/chamados/models.py:3546-3564`; `app/chamados/fcm_utils.py:85-86`; `app/chamados/push_utils.py:59-61`.
- Single Writer Principle e Fitness Functions sustentam, respectivamente, a decisão no emissor e o teste de comportamento. Ausência de motivo em `auditar_disputas` significa outra coisa e os detalhes incluem nomes. `app/docs/GLOSSARIO.md:12,14-15,26`; `app/docs/PLANO-PADROES.md:61-67`; `app/chamados/management/commands/auditar_disputas.py:172-197,211-224`.
- `app/chamados/models.py` é a interseção nominal documentada entre SAÍDA e ATOMICIDADE. Uma cura confinada a `app/chamados/services/disputa_emissao.py` e seu teste específico evita a coincidência nos arquivos registrados. Diff integral de SAÍDA c36 e do comboio ATOMICIDADE [nao verificado]. `app/docs/RELATO.md:1881,1993,2015,2058,2524-2527,3690,3862`; `app/docs/BACKLOG.md:2659`.
- Fiz uma seleção `sed` de 159 linhas na prova da porta, acima da dieta solicitada. [nao verificado]

## 13/12 03:33 · sessao 894b93690498 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar a cobertura do caso (j), alinhar a leitura do fonte ao censo e repetir a prova pareada | onde: bin/tests/test_leitores_de_chave.sh:94

**Bloqueios**

1. **Leitores perdeu parte da asserção de `materializacao.py`.** A main rejeitava qualquer registro `orfas.[]` nas linhas 177–181, em `producao` ou `lacunas`. A l5b exige a função `_plantio_preenche_furo_na_data` e uma posição da lambda `_h_ok`, hoje nas linhas 468–469. Contraprova por leitura: se o instrumento emitir um `orfas.[].hora` espúrio em `materializacao.py:179` e preservar o restante da saída, a asserção da main acusa e a nova deixa passar. A âncora nova cobre o sítio atual da lambda, mas o veto anterior saiu. `bin/tests/test_leitores_de_chave.sh:66` (main, diff anexado) · `bin/tests/test_leitores_de_chave.sh:92–116` · `app/chamados/services/materializacao.py:175–181,468–469` · `x_pedido.md:25`
2. **Leitores introduziu um falso vermelho para fonte Python com BOM UTF‑8.** O censo abre o fonte com `utf-8-sig`. A sonda nova abre o mesmo arquivo com `utf-8` e entrega o BOM ao `ast.parse`, que rejeita o texto. Confirmei a diferença em memória. Nesse cenário o censo aceita o fonte e o selo cai em (j) pelo código de retorno da sonda, antes de julgar a contaminação. `bin/leitores_de_chave.py:754–764` · `bin/tests/test_leitores_de_chave.sh:94,109–116`

**Três bloqueios anteriores**

- **Placar — curado na causa.** A prova da main nomeia o `sed` de BSO e o `-E` do `/bin/grep`. A candidata autoriza os dois argvs exatos e barra as quatro formas de redireção para arquivos numéricos antes do `eval`. O relato registra as 12 recusas. Continuam as três combinações de lastro e retido, a conferência do `TOTAL`, o argv de dry-run e os dois termos do rótulo. `x_provas.txt:2–9` · `x_entrega.md:7` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:499–500,561–566,588–603,654–666`
- **Consulta por `orfas` — curada na causa.** A main ainda declarava `_orfas_da_ata`, cujo lugar no leitor atual é `sobras_da_ata`. O código explica o `rc=2` por declaração sem sítio. O recorte da prova da main mostra o erro posterior de JSON vazio. A l5b corrige as declarações e volta a exigir `rc=0`, leitor e escritor na consulta por chave, além do `--todas`. O mutante que devolve 1 só nessa consulta cai em (a), conforme o relato. A execução direta da **l5 mutada** deu `124`. O `0` da l5 veio do replay de 26 respostas, portanto o verde integral dessa execução fica [nao verificado]. `bin/leitores_de_chave.py:73–84,684–696,825–829` · `app/escala/services/leitor_celula.py:247–267` · `bin/tests/test_leitores_de_chave.sh:52–82` · `x_provas.txt:24–29` · `x_entrega.md:8`
- **Teto — atendido nas rodadas relatadas.** Em cópia sem escrita, leitores levou 246,54 s e placar 2,24 s. Em raiz gravável, 198,38 s e 3,14 s. Leitores somou 137,84 s de CPU, abaixo do alvo de 150 s. Na l5b, (j) relê a mesma saída de (a), (k) guarda o `rc` da consulta que produziu o JSON, e (f)/(f2) partem do mesmo controle positivo com restauração entre os mutantes. As cópias de (f)/(f2)/(k)/(l) caíram para cinco arquivos e preservam os sítios declarados e as asserções locais. A perda de cobertura que encontrei em (j) está no filtro do resultado. `x_entrega.md:3,13–31` · `x_provas.txt:41–42` · `bin/suite_impacto_host.sh:13` · `bin/tests/test_leitores_de_chave.sh:67–116,137–184,192–221` · `bin/leitores_de_chave.py:65–102`

**Fila**

- Em (f)/(f2), cada mutante exige `rc=2`, diagnóstico exato de parâmetro ou função e stdout vazio. Em (k), exige-se a lacuna `RETURNS` com `rc=0` e a perda da semente. Em (l), segue a fragilidade da main de aceitar o JSON com as duas lacunas sem conferir o `rc` dessa consulta. As saídas individuais dos demais mutantes relatados ficam [nao verificado]. `bin/tests/test_leitores_de_chave.sh:152–184,208–221` · `x_entrega.md:9`
- As escritas e limpezas explícitas usam temporários. Em leitores, a data só mede duração. O placar já avaliava atribuições e `TOTAL` fora do censo, já podia ignorar uma falha do censo que deixasse a marca `CENSO`, e já lia a data em indicadores fora do `TOTAL`. BSO e escritas por cron têm fallbacks fora das asserções de lastro. O `git status` antes e depois consta no relato. A saída bruta e qualquer efeito em produção ficam [nao verificado]. `bin/tests/test_leitores_de_chave.sh:35–49,341` · `bin/tests/test_placar_conta_o_retido_do_lastro.sh:65–67,594–604,632–656` · `bin/placar_code.sh:197–211,382–384,546–550` · `x_entrega.md:3`

## 13/12 03:33 · sessao af65564a4417 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: fechar D6(b/c), corrigir o registro e completar os REDs antes de construir | onde: app/docs/PROMPTS.md:3618, app/ponto/motor_calculo_v2.py:1757, app/folha/porta_export.py:348

## 1. Os sete bloqueios da v1

| Bloqueio | Reconferência |
|---|---|
| **1. Par único na troca — fechou para C05** | D6(a) tem texto. A L-132 dá **240 em D** para o próprio par `22–02` que contém a troca. A L-085 dá o dia de início da jornada julgada. O corte discutia o destino do **segundo** par. Para C05, a conta é 240 em D e 0 em D+1, com D vindo do juiz. `app/docs/LEIS.md:119,155` · `app/docs/RELATO.md:67` · `x_decidido_c14.txt:3795` |
| **2. Herança C9 entre comuns — aberto** | D6(b) tem fonte para o dia inicial e para a origem do C9. A interrupção da herança nos dois sentidos aparece na cópia e no teste. O literal de `12/12 23:01 (F)` fica [nao verificado]. A redação universal também deixa em aberto C9 × feriado. O corte de feriado manda herdar com vão `<6 h`, e a cópia aplica esse ramo antes da trava C9. `app/docs/LEIS.md:119` · `app/docs/PROMPTS.md:3674` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2783` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:257` · `x_decidido_c14.txt:3796` |
| **3. Alcance do `sim` na dobra C9 — aberto** | D6(c) tem fonte para a dobra pelo ciclo e para tirar dela o indenizado. Os cortes posteriores e específicos exigem **sinal de conferência, zero HE automática e banco preservado durante a retenção**. O V3 exige pendência da cauda também na dobra. Pagar automaticamente durante a retenção contrariaria esses textos. O `sim` liberar **todo o par**, inclusive a base fora da ponta, é comportamento da cópia. Texto com esse alcance [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:2956,3618,3634,3667` · `app/ponto/motor_calculo_v2.py:1650` · `x_decidido_c14.txt:3797` |
| **4. Borda do desconto em C21 — fechou** | A nova fixture tem 361 min brutos dentro da janela e 431 com `sim`. Ambos passam pelo `>360` da régua existente. O resultado passa de 301 para 371, liberando os 70 publicados. `x_contrato_v2.md:76` · `app/ponto/motor_calculo_v2.py:3194` |
| **5. Intermitente em C32 — fechou como controle de escopo** | D6(d) tem corte específico, `intermitente=main`, com 720 trabalhados e 540 noturnos de relógio na figura. O V3 é posterior e fala da cauda que vira, sem nomear o Intermitente. A L-097 remete o regime aos cortes vigentes. Revogação expressa da exceção [nao verificado]. `app/docs/PROMPTS.md:3160,3667` · `app/docs/RELATO.md:6259` · `app/docs/LEIS.md:117` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:217` |
| **6. Partição e publicação — aberto** | D1b resolve a distinção entre base geométrica e HE automática retida. Persistem conflitos em C17, C23 e C35, além do vão sem gozo do Partido e da baixa da ponta depois do `sim`. `x_contrato_v2.md:7,10,43,70,73,79,97` · `app/ponto/motor_calculo_v2.py:1659,1757,3348` |
| **7. Subcasos e controles RED — aberto** | A v2 nomeia os subcasos. Ainda faltam a prova do teto por família e seu alcance na porta em C26, o resultado verificável de C30 em cada etapa do TXT, a pergunta de C36 e duas fixtures que realmente distingam as bordas de C38. `x_contrato_v2.md:82,90,98,99` · `app/folha/porta_export.py:348,605` · `app/folha/views.py:182,234` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:65` · `app/ponto/motor_calculo_v2.py:2759` |

## 2. Contas refeitas

Valores em minutos. `BH` na tabela é contribuição **antes da meta semanal**. O saldo mensal da cópia aplica a meta proporcional e converte para horas. `app/ponto/motor_calculo_v2.py:3857,3880`

| Caso | Conta e resultado da reconferência |
|---|---|
| **C04** | `20–00=240`, `05–09=240`, vão 300. Troca confirmada dá **240/240** em D/D+1. Mesmo vínculo no feriado dá **480/0**. Com `05–10`, dá **540/0**. A cópia testa o feriado antes da troca. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2773` |
| **C06b** | `359+60=419`. No envelope, `478−59=419`, com vizinho separado de 120. Na outra figura, `07–13−15=345` e `07–16−60=480`. Creditar **480 uma vez** exige identificar se o envelope é o registro pago ou se os blocos o compõem. O teste de montagem chega a entregar ambos e não prova sozinho o mensal. `app/ponto/tests/test_par_pelo_turno_he_c16.py:82` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:111` |
| **C07** | `07–12=300`, `13–16=180`, total **480**, pausa **60**. `08–10` isolado dá **120**. Fixar qual par o juiz confirmou e cobrar contador `+0` na confirmação idêntica e `+1` na troca efetiva. A injeção do selo localizado é `07–13` com pausa 15, distinta da injeção escrita em C07. `x_contrato_v2.md:61` · `app/docs/LEIS.md:158` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:111` · `app/ponto/motor_calculo_v2.py:759` |
| **C12** | O controle `15–16` dá **60**; a luz isolada deixa o dia aberto. Na figura `19/23/06:50/07`, cobrar `23S` como `Si` nas variantes com vizinha aceita e recusada por colisão. O selo localizado cobre a vizinha às 06:50. Total fechado e resultado da variante com colisão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c16.py:18` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:215` · `app/ponto/turnos.py:1852,1918,1951` |
| **C16** | Envelope **800**. Duas pausas dão `B=720−60=660`, `G=80−20=60`, `T=720`, `R=0`. Só a de 20 dá `B720/T780/G60/R0`. P1 fecha nos dois. O RED de autorização precisa manter T e conferir o consumo da mesma ponta. `app/ponto/motor_calculo_v2.py:3183` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:46` |
| **C21** | `431=60+301+60+10`. Sem decisão, `T301/R70/G70`; com `sim`, `431−60=371`. A diferença em T é 70. Fixar também o previsto e a rubrica esperada para provar P3 até a HE. `x_contrato_v2.md:76` · `app/ponto/motor_calculo_v2.py:2062,3194` |
| **C23** | `690−60=630 T`. Dentro do marco, `420−60=360`; depois, `240`; antes, `30`. **D1/P1/P3 não fecham juntos.** Se os 30 forem recorte, T600. Se entrarem na base, B390 e sobra G240 pela partição. Para publicar T630 e G270, os 30 anteriores precisam constar como trabalhados e elegíveis à ponta. Com a leitura de D6(c), `sim` dá HE100 630, BH0 e G0, liberando **360 além da ponta**. Alcance escrito do `sim` [nao verificado]. `x_contrato_v2.md:7,43,79` · `app/ponto/motor_calculo_v2.py:1650,2015,3187` |
| **C25** | `540+300=840 T`. Com os 60 indenizados já julgados e sob a leitura de dobra integral, `HE100=840−60=780` e `BH=840−780−60=0`. Na cópia, a compensação do indenizado fica no ramo comum. O C9 entra com T840 e sai com HE780, deixando **60** no cálculo antes da meta. `app/docs/PROMPTS.md:2956` · `app/ponto/motor_calculo_v2.py:3760,3777,3870` |
| **C26** | Comercial `250+360=610`, previsto `720−60=660`, limite de jornada aplicável 480, então **130 HE**. No negativo, comum `20/0` e C9 `80/100` devem acusar **20**. A cópia compara `100` pagos com teto agregado `100` e deixa passar. Há selo de **240 HE semanal**. Tetos do Partido em minutos legais e da folga-feriado precisam de gabaritos com a rubrica e a unidade explícitas. `app/ponto/tests/test_ramo2b_c2u_escopo.py:61` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:168` · `app/folha/porta_export.py:348,605` |
| **C27** | Curto `255−60=195`; longo `765−245=520`, com `245=60+185`. IDs distintos preservam as duas respostas candidatas. P7 impede creditar os dois sobrepostos. Lista vazia dá pausa zero; chave ausente dá `não sei`. A cópia ainda permite empréstimo pela entrada e guarda por ela o vão do Partido. `app/ponto/tests/test_par_pelo_turno_he_c18.py:173` · `app/ponto/motor_calculo_v2.py:2679,2853` |
| **C28** | `22:00→23:00+1=1.500 T`. Sem prorrogação, `120+300+60=480` noturnos de relógio. Com prorrogação, a união dá **1.500**, e a soma atual dá **1.560**, violando P2. Com fator `8/7`, os legais são `3.840/7` e `12.000/7`, respectivamente. `app/ponto/motor_calculo_v2.py:100,169,1171` · `app/docs/LEIS.md:85` |
| **C29** | Motor `420−60=360 T`, devido 90, desconto 60, `90−60=30` indenizados. No caminho legado em que a sombra testa `360>360`, a indenização é 0. A cópia também tem alimentação que injeta os 30 do motor na sombra. O número da `main` exata fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2148,3194` · `app/ponto/calculador/alimentacao.py:619` · `app/ponto/calculador/regras.py:859` |
| **C30** | `08–09=60` preservados no par, **0 atribuídos a dia**. Precisa publicar `não sei` sem criar novo veredito de falta/DSR. Nas falhas de previsto e de decisão, cobrar a presença no lote, no fechamento e na foto candidata à exportação. Linha física no TXT depende da liberação existente e de evento exportável. O `continue` atual pode tirar o colaborador da apuração. `app/ponto/motor_calculo_v2.py:2750,2993,3016` · `app/ponto/services/fechamento.py:1544` · `app/folha/views.py:182,234` · `app/folha/export.py:831` |
| **C31** | `240+990+360=1.590`. Vãos **240 e 270**. Na atribuição escrita, competências 10/11 recebem **240/1.350**. Se todos herdarem, **1.590/0**. A aritmética fecha. A autoridade do isolamento bilateral continua no bloqueio 2. `x_decidido_c14.txt:3796` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:257` · `app/ponto/motor_calculo_v2.py:2783` |
| **C32** | `750=720+30`; o controle da cópia confirma **T720/R30/N540 de relógio**. `app/ponto/tests/test_par_pelo_turno_he_c14.py:217` |
| **C33** | `29,5 s→0` por ponta, então **0+0=0**. Agregar os segundos antes daria `59 s→1`. Falta provar que a autorização consome a publicação inteira, pois o ramo C9 ainda acumula a duração líquida antes de pagar. `app/ponto/janela_he.py:192` · `app/ponto/motor_calculo_v2.py:1662,1677` |
| **C34 / C35** | C34 `270=240+30`, **T240/R30**. C35, sem `sim`, **T480**, campo `minutos_fora_janela` **120 brutos**, riscado e G **60 líquidos**. Com `sim`, `600−60=540 T`. D1 põe os 60 da pausa dentro do recorte bruto quando ela ficou fora do trecho descontado. O contrato precisa dizer quais leitores recebem 120 e quais recebem 60. `app/ponto/tests/test_par_pelo_turno_he_c14.py:167` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61` |
| **C36** | `06:59:10→19:01:18=722 min 08 s`; `18:48:36→06:51:30=722 min 54 s`. Os selos localizados conferem envelope, desconto zero e ausência de anomalia no resultado do motor. A pergunta correspondente nessas duas fixtures fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c14.py:65` · `app/docs/LEIS.md:82,122,158` |
| **C37 / C38** | C37 **T480** nas duas versões. Comp. 11, `480−120=360 HE`, sendo 120 HE50 e 240 HE100. Comp. 10, `2×(240−120)=240 HE50`. C38 tem `<=360` no geral e `<360` no preferencial de feriado. Em 360 o especial falha e o geral ainda pode herdar. Fixar 359:59, 360:00 e 360:01 com uma variante que isole o especial e outra que exercite o geral. `app/docs/PROMPTS.md:3481,3840` · `app/ponto/tests/test_he_12x36_por_jornada.py:201` · `app/ponto/tests/test_ramo2_heranca_vao.py:387` · `app/ponto/motor_calculo_v2.py:2759` |

**C17 continua sendo o contraexemplo mínimo.** Bloqueado, o envelope tem 540, a pausa julgada tem 60, o desconto publicado é 0 e T é 0. Com os papéis de D1, os 540 ficam em recorte. Para chegar a G480, a cópia guarda a medida liberável antes de zerar o desconto. O contrato precisa representar essa medida. No Partido há outra exclusão: `540−10=530 T` com vão sem gozo e desconto de pausa zero. A ponta é 290. Classificar os 10 como recorte elegível produziria 300. `x_contrato_v2.md:7,10,43,73` · `app/ponto/motor_calculo_v2.py:1659,1757,3348` · `app/ponto/tests/test_par_pelo_turno_p1.py:521`

## 3. O que falta publicar

**D1 e D1b são insuficientes para a seção 2.** Um escritor pode fazer as projeções usando as réguas existentes, desde que a publicação transporte os dados abaixo. `x_contrato_v2.md:7,10,28` · `app/ponto/motor_calculo_v2.py:1637,2056,3183`

- **Identidade, atribuição e cobertura.** IDs das duas marcas, dia julgado ou ausência de resposta, vínculo aplicável, relação entre envelope e blocos e estado de cada consulta. Distinguir zero confirmado, consulta vazia, consulta ausente e falha. Falta e DSR precisam consumir a cobertura confirmada do dia e da semana. `app/ponto/adaptador_motor.py:72` · `app/ponto/motor_calculo_v2.py:1443,1614,2664,2933,2993,3888`
- **Medidas da janela e decisão.** Segundos por trecho, pausa julgada e descontos efetivos, exclusão por vão sem gozo, recorte bruto e líquido, identidade de cada ponta e inteiro publicado. Guardar a ponta que fundamentou a decisão e a pendência ainda ativa, inclusive a ciência da recusa. Isso dá sentido a G0 após `sim` mesmo com cauda trabalhada. `app/ponto/motor_calculo_v2.py:1637,1686,2015,2056,3348` · `app/ponto/janela_he.py:192`
- **Noturno e banco.** Publicar o resultado da união noturna com a régua aplicável, em relógio e legal. Publicar HE paga, a parcela **efetivamente retirada da dobra de cada par** e a contribuição ao banco antes da meta. A seção 2 atribui o indenizado ao mesmo par, mas a dobra vigente transfere sobra entre pares. Na figura documentada, bases `(320,240)` viram HE `(300,240)` por 20 de indenizado do **segundo** par abatidos do **primeiro**. Também é preciso distinguir a base de HE de 235 da contribuição de 244 do C01. `app/docs/LEIS.md:85` · `app/docs/RELATO.md:110,5750` · `app/ponto/motor_calculo_v2.py:824,1171,3870`
- **Rubrica paga e limite verificável.** Publicar por família, unidade e horizonte, com limite derivado dos insumos julgados. O mutante que infla pagamento e teto juntos exige prova independente. O TXT é montado e registrado depois da avaliação. C26 exige mudar a testemunha atual, que soma margem C9 ao teto comum. O 0115 nomeia classificação e montagem no literal fornecido. O corte posterior 0740 proíbe mudar “a porta do export”. A autorização para alterar `medir` sob esse corte fica [nao verificado]. `x_contrato_v2.md:37,82` · `app/docs/PROMPTS.md:3717,3727` · `app/folha/porta_export.py:319,605` · `app/folha/views.py:234`
- **Detalhe operacional do oráculo.** Entregar as publicações ao detalhe. Hoje a alimentação reconstrói segmentos e base e a regra relê o noturno. Preservar a via independente de ensaio e o controle de intervalo de C29. `app/ponto/calculador/alimentacao.py:42,144,528,612` · `app/ponto/calculador/regras.py:749,790` · `app/ponto/calculador/periodo.py:537`

## 4. Ordem de construção

O passo 0 é fechar os quatro bloqueios acima. Depois, cada passo abaixo é um corte executável, com migração do escritor e de seus consumidores no mesmo commit. As funções citadas usam as linhas atuais. Os verdes são metas de cada entrega, com execução [nao verificado]. `app/docs/LEIS.md:138,139` · `x_contrato_v2.md:106`

| Passo | Funções que mudam, retiradas e casos-alvo |
|---|---|
| **1. Dia na troca de vínculo** | `fechamento.apurar_por_fatia:167` e `MotorBase.calcular_mes:2581` passam a transportar e ler as confirmações existentes do juiz para a troca. Sai a precedência do feriado sobre a troca confirmada. **C04/C05**, com controle **C38**. `app/ponto/services/fechamento.py:155,350` · `app/ponto/motor_calculo_v2.py:2773` |
| **2. Identidade e crédito único** | `periodos_de_turnos:37`, `_periodos_via_autoridade:600`, `_periodos_pelo_marco:621`, `_turnos_do_juiz:1052` e `calcular_mes:2581` transportam IDs, aceite e partes do par. Migram `_dia_do_turno_do_par:1118` e `_janela_do_dia:1792`. Saem as chaves de reserva por entrada e a deduplicação por instante. **C06/C06b/C07/C09/C11/C12/C20/C27/C31/C36**, após fechar D6(b). `app/ponto/adaptador_motor.py:37` · `app/ponto/motor_calculo_v2.py:600,621,1052,1118,1792,2853,2936` |
| **3. Escrita da partição, aberto e bloqueado** | Migrar `_entrada_efetiva:1919`, `_saida_efetiva:1960`, `_janela_do_par:2015`, os `calcular_periodo` em `3170/3332/3641` e os delegadores em `3968/3982`. `_dia_sem_previsto_fora_da_janela:1696` e `calcular_mes:2581` consomem a mesma publicação. Saem `_gravar_base_da_he:2095` e as remedições do aberto e de `trabalho_liquido` em `_publicar_pontas_e_recortes:2056`. **C08/C10/C14–C17/C21/C22/C29/C32/C34/C35**. `app/ponto/motor_calculo_v2.py:1696,1919,1960,2015,2056,2095,2950,3170,3332,3641,3968,3982` |
| **4. Rubricas, noturno e banco** | Migrar `minutos_noturnos:100`, `_escrever_noturnas:1182`, `_aplicar_he_noturna:1195`, `_reter_he_do_c9:1637`, `_escrever_dobra_do_dia:2102`, faixas 12×36 `3266/3283/3300` e mensais Partido/Comercial `3372/3737`. Saem a remedição de ponta C9 e a reconstrução de duração da rubrica onde seus trechos já estão publicados. **C01–C03/C13/C23–C25/C28/C33/C37**, após fechar D6(c). `app/ponto/motor_calculo_v2.py:100,1182,1195,1637,2102,3266,3283,3300,3372,3737` |
| **5. Publicar com veredito ausente** | Migrar `_previsto_do_dia:1443`, `_carregar_decisoes_he:1614`, os mensais Base/Comercial, `apurar_por_fatia:167`, `recalcular_fechamento_mes:638` e `dia_pago.lavrar:167`. Saem o descarte do par sem dia e a queda da linha por essas falhas de consulta. **C30(a/b/c)** até a foto do TXT, com o dia já lavrado como controle. `app/ponto/motor_calculo_v2.py:1443,1614,2750,2993,3888` · `app/ponto/services/fechamento.py:167,638,1544` · `app/ponto/services/dia_pago.py:167` |
| **6. Leitores, testemunha e retirada final** | Migrar `pendencias_dos_pares_por_dia:197`, `recortes_da_janela_por_dia:213`, `espelho.montar_dias:462`, `alimentacao.segmentos_do_motor:42`, `rubricas_por_dia:428` e `regras.do_dia:689`. Se o alcance escrito permitir, `medir:383` e `he_acima_do_teto_por_dia:319` passam a comparar rubrica e limite publicados por família. Saem a ocorrência paralela do bloqueado, a remedição operacional do oráculo e `_trabalhado_da_base_da_he:307` junto com a migração dos últimos leitores. **C18/C19/C26**, C30 na rota e P4/P5 em todos os leitores. `app/ponto/janela_he.py:197,213` · `app/ponto/services/espelho.py:462` · `app/ponto/calculador/alimentacao.py:42,428` · `app/ponto/calculador/regras.py:689` · `app/ponto/calculador/periodo.py:764` · `app/ponto/motor_calculo_v2.py:307` · `app/folha/porta_export.py:319,383` |

**Em duas horas, cabe um passo de construção**, como estimativa [nao verificado], depois do passo 0. Cortaria após **C04/C05 e o controle C38** no recorte, antes de mudar identidade e formato do período. A verificação da obra inteira contra a `main`, mutantes, DIFF de impacto e opus final ficam no portão do contrato. `app/ponto/motor_calculo_v2.py:2759` · `x_contrato_v2.md:3,106`

A conferência foi estática e em leitura. Houve sobreposição em alguns recortes e uma janela auxiliar passou de 120 linhas. Hash Git, árvore exata da `main`, testes executados, banco, logs e emissão real do TXT ficam [nao verificado]. [nao verificado]

## 13/12 03:32 · sessao 364cafe126f8 · - · - · origem=Ronald (tmux)

**Bloqueio de desenho.** D1 e D1b ainda não sustentam os gabaritos de C17, C23 e do vão sem gozo que C27 precisa preservar. C35 exige identificar qual medida de recorte será publicada. `x_contrato_v2.md:8–14,32–43,70,76,82–83,96` · `app/ponto/motor_calculo_v2.py:1757–1783,3347–3360` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61–74`

- **C17.** O bloqueio põe T e desconto em 0. D1 então classifica os 540 minutos como recorte e P3 produz G540. O gabarito é G480 porque a régua de liberação exclui os 60 da pausa julgada. A cópia mede o liberável antes de zerar o desconto. `app/ponto/motor_calculo_v2.py:1757–1783`
- **C23.** `690−60=630 T`, `420−60=360` dentro dos marcos, `30+240=270 G`. O C9 conta os 30 antes do marco em T. D1 obriga a pô-los na base, se forem trabalhados, ou em recorte, caso em que T cai a 600. Com os 30 na base e cauda 240, P3 produz G240. A exceção de dobra de D6(c) cobre a diferença pós-`sim` entre G270 e HE100 630. Falta representar o trecho trabalhado antes do marco com elegibilidade para Gestão. `app/ponto/motor_calculo_v2.py:1645–1669,3650–3685` · `x_decidido_c14.txt:3797`
- **Partido.** A cópia tem par 20–05 com envelope 540, vão abaixo do piso de 10, pausa gozada e desconto iguais a 0, T530 e G/HE autorizado 290. D1 só pode pôr os 10 em recorte, que P3 somaria à ponta, ou em pausa, que contrariaria a separação de desconto do intervalo. É preciso registrar a exclusão neutra e deixar o juiz existente nomear o vão. `app/ponto/tests/test_par_pelo_turno_p1.py:521–547` · `app/ponto/tests/test_par_pelo_turno_p25.py:51–70` · `app/ponto/turnos.py:488–512`
- **C35.** Cópia T480 sem `sim`, T540 com `sim`, `minutos_fora_janela` bruto 120 e G/riscado líquidos 60. D1 pode representar 120 como recorte com pausa descontada 0 enquanto o dia está recortado, mas isso requer publicação independente dos 60 liberáveis e distinção entre o recorte bruto e o riscado. A autorização também exige separar a medida da ponta do estado ativo ou consumido, inclusive em C16 e C33. `app/ponto/tests/test_par_pelo_turno_he_c18.py:46–74` · `app/ponto/janela_he.py:192–237` · `app/ponto/motor_calculo_v2.py:1663–1680`

**Contas e controles.**

| Caso | Recontagem |
|---|---|
| C04 | Troca confirmada `240/240`; mesmo vínculo e vão 300, `240+240=480` ou `240+300=540` em D. A cópia testa feriado antes da troca. `app/ponto/motor_calculo_v2.py:2759–2789` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:244–255` |
| C06b | Envelope `478−59=419`, por `359+60`; vizinho 120. Exigir dois caminhos e `480` uma vez na injeção envelope+blocos. A injeção 345 é `07–13−15`, e o selo atual permite os dois candidatos no montador quando o par do juiz pertence a outra data. `app/ponto/tests/test_par_pelo_turno_he_c16.py:82–110` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:111–137` |
| C07 | `07–12 + 13–16=480`, pausa 60, envelope 540. O fragmento 08–10 vale 120 se escolhido. Fixar resposta do juiz e testar contador `+0` na confirmação e `+1` na substituição. A fixture atual usa 07–13, não 08–10. `app/ponto/tests/test_par_pelo_turno_he_c14.py:111–137` |
| C12 | `15–16=60` duas vezes, dia aberto. A figura 19/23/06:50/07 cobra Si com vizinha aceita e em colisão, conservando a marca interna pré-veto. O teste atual só fornece vizinha 06:50 sem colisão. Total fechado da segunda figura [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c16.py:18–40` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:215–222` · `app/ponto/turnos.py:1852–1856,1918–1925,1947–1954` |
| C16 | Envelope 800, base `720−60=660`, cauda `80−20=60`, T720, R0; só a segunda pausa B720/T780/G60. `app/ponto/motor_calculo_v2.py:3183–3208` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:46–59` |
| C21 | `431=60+301+60+10`; sem decisão B/T301, R/G70; autorizado T371, liberação 70. Brutos da régua `361` e `431`, ambos acima de 360. Fixar previsto e rubrica para também testar HE. `app/ponto/motor_calculo_v2.py:2062–2078,3189–3205` |
| C25 | T840, HE100 `840−60=780`, BH `840−780−60=0` antes da meta. A cópia deixa 60: o abatimento por dobra exclui C9 e o saldo soma T do C9. `app/docs/PROMPTS.md:2956` · `app/ponto/motor_calculo_v2.py:1650–1654,3759–3790,3870–3879` |
| C26 | `250+360=610`, previsto `720−60=660`, limite comercial 480 da figura, HE130. Negativo passa na cópia pois soma 20 comum +80 C9 e compara ao limite agregado 100; as rubricas exigem limites independentes. Folga-feriado de `periodos_ft` nem chega hoje a essa testemunha. Partido legal, semanal 240 e folga-feriado requerem valores/insumos de fixture; mutante pago+teto exige testemunha a partir de insumos julgados. `app/ponto/tests/test_ramo2b_c2u_escopo.py:61–71` · `app/folha/porta_export.py:347–379,605–609` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:168–182` |
| C27 | Candidato curto `255−60=195`, longo `765−245=520`, com `245=60+185`. Publicar 60 e 245 como pausas dos candidatos, sem crédito sobreposto. Vazio zero, chave ausente `não sei`; falta especificar os IDs e um vão do Partido mensurável. `app/ponto/tests/test_par_pelo_turno_he_c18.py:173–211` · `app/ponto/motor_calculo_v2.py:2664–2683` |
| C28 | `1500 T`; janela normal `120+300+60=480 N`; prorrogada, união 1500, enquanto a soma da cópia pode dar 1560. Legais com fator `8/7`, se aplicável, `3840/7` e `12000/7`. `app/docs/LEIS.md:85` · `app/ponto/motor_calculo_v2.py:100–136,169–214,1157–1193` |
| C29 | T360, devido90, desconto60 e indenizada30. A via de sombra sem publicação obtém 0 se `_trab_he=360`, pois `360>360` é falso; cópia injeta `intra_publicada` e obtém 30. Valor da árvore exata da `main` [nao verificado]. `app/ponto/motor_calculo_v2.py:3189–3204` · `app/ponto/calculador/alimentacao.py:619–629` · `app/ponto/calculador/regras.py:859–870` |
| C30 | Par de 60, nenhum crédito em dia e rótulo `não sei`; cópia o descarta depois da anomalia. Falha de previsto e de decisão devem manter o colaborador no conjunto que a porta classifica, inclusive linha para o colaborador elegível; falta e DSR não podem sair de ausência de autoridade. `app/ponto/motor_calculo_v2.py:2746–2756,2993–3035` · `app/ponto/services/fechamento.py:1544–1552` · `app/folha/views.py:182–188,226–237` |
| C31 | `240/990/360`, vãos `240/270`, competências `240/1350` contra `1590/0` na herança integral. Selo da cópia usa outras datas. Literal do item F [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c14.py:257–273` · `app/ponto/motor_calculo_v2.py:2788` · `x_decidido_c14.txt:3796` |
| C32 | Envelope `750=720+30`, controle da cópia T720/R30/N540. `app/ponto/tests/test_par_pelo_turno_he_c14.py:217–224` |
| C33 | `29,5 s→0` por ponta, `59 s→1` em agregado. Exigir também autorização pelo inteiro de cada ponta, porque o C9 atual acumula duração fracionária autorizada. `app/ponto/janela_he.py:192–205` · `app/ponto/motor_calculo_v2.py:1663–1680` |
| C34 | T240/R30 pelo controle da cópia. `app/ponto/tests/test_par_pelo_turno_he_c14.py:167–173` |
| C36 | `06:59:10→19:01:18=722m08s`; `18:48:36→06:51:30=722m54s`. O selo confere envelope e T, não a pergunta nessas figuras. `app/ponto/tests/test_par_pelo_turno_he_c16.py:42–66` · `app/docs/LEIS.md:82,122,158` |
| C37 | T480 em ambas as versões. Comp. 11 `120 HE50+240 HE100=360`; comp. 10 `2×120 HE50=240`. Fixar dia julgado, previsto e cortes conforme o selo. `app/ponto/tests/test_he_12x36_por_jornada.py:201–210` · `app/docs/PROMPTS.md:3839–3840` |
| C38 | Janela geral aceita `<=360` e ramo feriado especial usa `<360`. Aos 360 o ramo geral ainda pode herdar. Para distinguir os dois, explicitar a guarda que impede herança geral e testar `359:59/360:00/360:01`. `app/ponto/motor_calculo_v2.py:2759–2789` · `app/docs/PROMPTS.md:3481,3497` |

## 13/12 03:31 · sessao fba3523f974f · - · - · origem=Ronald (tmux)

**D1/D1b ainda não bastam para publicar a seção 2.** Faltam estes dados e definições no registro:

- Identidade e elegibilidade por ponta, trecho e rubrica. G histórico publicado e G ainda pendente são medidas distintas depois do `sim`. É preciso ligar os minutos inteiros arredondados por ponta à decisão e preservar os segundos da partição. O Partido também tem vão sem gozo que sai de T sem virar pausa julgada nem recorte elegível. No bloqueado de C17, P1 e desconto zero produzem R geométrico 540, enquanto G líquido é 480. Em C35 o campo bruto da cópia preserva 120, enquanto a projeção do recorte líquido dá 60. `app/ponto/motor_calculo_v2.py:1637–1694,1757–1783,2056–2081,3332–3360` · `app/ponto/janela_he.py:192–237` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61–74,113–133`
- Regra noturna aplicada, interseção em união e minutos de relógio e legais, inclusive a incidência das rubricas. A alimentação ainda reconstrói T e B, e o oráculo recebe N pronto apenas no C9. Migrar a projeção com as publicações e preservar a releitura independente da sombra para o controle C29. `app/ponto/calculador/alimentacao.py:144–184,528–555,612–631` · `app/ponto/calculador/regras.py:689–758,790–792` · `app/ponto/calculador/periodo.py:537,764`
- Minutos efetivamente abatidos da dobra, alocados aos pares consumidos pela regra do dia, além de HE paga e escopo/base da meta semanal. A indenização de um par pode reduzir HE no outro. O caso registrado tem bases 320 e 240, indenização 20 no segundo e HE 300 e 240. A expressão “indenizado do mesmo par” imputaria o abatimento ao par errado. No C25, a cópia inclui T do C9 e seus 780 pagos, mas a compensação da dobra mora no ramo que exclui C9, deixando 60 na base do saldo. `app/docs/PROMPTS.md:2956` · `app/docs/RELATO.md:5750` · `app/ponto/motor_calculo_v2.py:824–862,3755–3778,3789–3790,3867–3886`
- Limite e quantidade a emitir por família, unidade e horizonte, com a origem do limite observável sem ler a quantidade paga. A testemunha hoje soma teto comum e C9, usa tolerância de 1 e não recebe `periodos_ft`. C26 negativo com comum 20 de teto 0 e C9 80 de teto 100 passaria: total 100, teto 100. O positivo comercial fecha com base 610 e régua 480, logo HE 130 apesar do previsto 660. O mutante do C18 altera `minutos_extra`, campo diferente dos componentes `_50` e `_100` que chegam no TXT. A troca envolve `medir` e `he_acima_do_teto_por_dia`; o alcance do veto posterior a mudar a porta sobre essa troca da testemunha fica [nao verificado]. `app/folha/porta_export.py:319–379,602–610` · `app/ponto/calculador/nucleo.py:367–397` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:61–71` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:140–171` · `app/folha/export.py:437–462` · `app/docs/PROMPTS.md:3717,3727`
- Procedência do desconhecido e cobertura de apuração preservada. Diferenciar consulta vazia, ausência de consulta e falha na leitura. Preservar o fato sem lhe atribuir dia por data civil; guardar indicação de quais decisões de dia e semana continuam pendentes. A cópia perde a geometria no `continue` do motor, pode concluir falta/DSR a partir do conjunto incompleto e pode perder todo o colaborador no `except ... continue` do fechamento. O TXT pode preservar o colaborador no universo e todos os eventos conhecidos, mas a linha física exige evento emitível: montagem percorre candidaturas e descarta valores zero, e a porta ainda pode barrar o arquivo inteiro. `app/ponto/motor_calculo_v2.py:1443–1494,1614–1635,2750–2755,2993–3049,3888–3935` · `app/ponto/services/fechamento.py:427–435,1370–1376,1544–1552` · `app/folha/export.py:821–850,1439–1445` · `app/folha/views.py:133–140,182–188,234–268`

**Pontos de migração.** `segmentos_do_motor:42`, `rubricas_por_dia:428`, `do_dia:689`; `pendencias_dos_pares_por_dia:197`, `recortes_da_janela_por_dia:213`, `minutos_fora_do_dia:57`; `apurar_por_fatia:167`, `recalcular_fechamento_mes:638`, `lavrar:167`; `he_acima_do_teto_por_dia:319`, `medir:383`. O registro do TXT continua depois da montagem, por `ExportacaoDominio.registrar:174`, com o fechamento alimentando o formato. Retirar `_gravar_base_da_he:2095` e `_trabalhado_da_base_da_he:307` no passo que migrar o último usuário, incluindo `calculador.periodo.reler:537,764` e a testemunha. Manter `_dia_do_turno_do_par:1118` enquanto houver chamadores. `app/ponto/calculador/alimentacao.py:42,428` · `app/ponto/calculador/regras.py:689` · `app/ponto/janela_he.py:197,213` · `app/ponto/services/he_pendente_lavrado.py:57` · `app/ponto/services/fechamento.py:167,638` · `app/ponto/services/dia_pago.py:167` · `app/folha/porta_export.py:319,383` · `app/folha/models.py:174` · `app/ponto/motor_calculo_v2.py:307,1118,2095` · `app/docs/LEIS.md:139`

## 13/12 03:30 · sessao 5110e9773d00 · - · - · origem=Ronald (tmux)

Fecharam os bloqueios 1, 4 e 5. Continuam abertos 2, 3, 6 e 7. O fechamento do 1 vale para C05, o do 4 para a nova borda de C21 e o do 5 para a preservação de C32. `app/docs/LEIS.md:119,155` · `app/ponto/motor_calculo_v2.py:3189–3205` · `app/docs/PROMPTS.md:3160` · `app/docs/RELATO.md:6259` · `x_contrato_v2.md`, C05/C21/C32 [nao verificado como arquivo local].

- **D6(a).** A L-132 fixa 240 em D para o par 22–02 na própria figura de troca, e a L-085 fixa o dia de início para a jornada julgada. A pergunta respondida era o destino do segundo par. `app/docs/LEIS.md:119,155` · `app/docs/RELATO.md:67`
- **D6(b).** A L-085 fixa o dia inicial e o corte fixa quem julga o C9. O isolamento bilateral dos comuns na figura C31 está implementado e tem fixture. O literal do item `(F)` fica [nao verificado]. No cruzamento com feriado, o código testa herança antes de consultar C9, e o corte de herança não contém exceção expressa para C9. `app/docs/LEIS.md:119` · `app/docs/PROMPTS.md:3579,3658,3674` · `app/ponto/motor_calculo_v2.py:2783–2789` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:257–273` · `x_decidido_c14.txt:3796`
- **D6(c).** A dobra pelo ciclo e o desconto do indenizado têm fonte. Os cortes posteriores para C9 exigem sinal de conferência, zero HE automática e banco preservado durante a retenção. O V3 exige zero HE automática na cauda inclusive em dobra. O código paga o par inteiro com `sim`; o alcance exato desse ato na regra escrita fica [nao verificado]. As diferenças entre ponta e liberação integral são 360 em C23, 240 em C24 e 480 em C25 com ponta de 300. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:2956,3618,3634,3667` · `app/ponto/motor_calculo_v2.py:1650–1654`
- **D6(d).** O corte nomeia Intermitente e fixa a preservação `T720/N540`. O V3 posterior fala da cauda que vira, e a própria L-097 remete Intermitente aos cortes vigentes. Revogação específica [nao verificado]. `app/docs/PROMPTS.md:3160,3667` · `app/docs/RELATO.md:6259` · `app/docs/LEIS.md:117` · `app/ponto/tests/test_par_pelo_turno_he_c14.py:217–224`

Contraexemplos do registro. C17 tem 540 brutos com 480 liberáveis, T0 e desconto aplicado 0. D1 põe os 60 não descontados em recorte e P3 passa a pedir G540. C23 precisa computar 30 antes do marco em T630 e em G270, enquanto D1b exige base e cauda pelo marco. C35 conserva R120 bruto e recorte/ponta 60 líquidos, dois conceitos que a v2 tenta publicar sob um único recorte. C38 precisa de dois controles concretos: em 360, o ramo especial `<6` falha, mas o geral `<=6` ainda pode herdar. `app/ponto/motor_calculo_v2.py:1757–1783,2015–2081,2759–2789` · `app/ponto/tests/test_par_pelo_turno_he_c18.py:61–74,113–133` · `app/docs/PROMPTS.md:3481`

C30 deve cobrar a linha na foto usada pela porta e no arquivo quando a porta liberar a emissão. O aval 0015 também prevê barrar a emissão com lista. C26 ainda precisa de limite independente da HE lançada por família. A testemunha atual soma margem do C9 ao teto comum e permite mascarar 20 de comum com 20 de sobra do C9. O 0115 nomeia classificação e montagem como estáveis, enquanto o 0740 usa “porta do export” sem essa delimitação. `app/folha/views.py:182–188,234–268` · `app/folha/porta_export.py:348–379` · `app/docs/PROMPTS.md:3714,3717,3727`

## 13/12 03:30 · sessao 1f4d86a7f422 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c46 com causa e cura para cada um dos 13 vermelhos. [app/r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/r.md:5)

A reabertura lê a resposta composta uma vez. O seletor e o Vigia usam `q_respondida_com_texto()` para determinar quais terminais podem ser reabertos. Na matriz sem banco, o terminal com instante só na trilha ficou em `sem_resposta`, e o total do Vigia permaneceu em 6. [Juiz](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/chamados/juizes.py:2005) · [Vigia](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/chamados/services/vigia_fio.py:876) · [Asserções](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/chamados/tests/test_saida_noturna_c45_sem_banco.py:243)

- **RED na base:** a asserção de leitura única falhou. Reintroduzir a pergunta crua na cura também fez o selo falhar. [RED](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/r.md:24)
- **Mutantes:** retirar o predicado do seletor ou substituí-lo no Vigia pelo predicado de materialização fez a respectiva asserção receber `[1, 2, 4]` em vez de `[1, 2]`. [Mutante do seletor](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/mutantes_c46/corrigiveis_sem_coluna.patch:5) · [Mutante do Vigia](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/mutantes_c46/vigia_sem_coluna.patch:10)

Passaram 43 testes diretos sem banco e 8 por AST. A execução normal dos três módulos que importam Django, o runner paralelo, o Ruff fixado em 0.16.4 e a suíte inteira ficaram [nao verificado]. [Execução local](/home/ronald/wt-codex-saida-noturna-no-dia-certo-032337/app/r.md:28) [nao verificado]

## 13/12 03:29 · sessao fa29edb8fb0a · SELOS-LENTOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fechar o veredito do executor, o cancelamento e a prova sem porta | onde: bin/tests/test_b3_solta_sozinho.sh:2053

## Os cinco bloqueios do laudo

1. **D3 continua aberto.** No `n_vagas`, `_caso` já marca rc 7 como `EXECUTOR`, e `_muta` rejeita essa marca e falhas de gravação da tabela. Ainda sobra um caminho: se a limpeza falhar no `git update-ref`, `_limpa_vagas` devolve rc não zero sem marcar `PREPARO`. `_muta` descarta esse rc e pode gravar `MORTO` se o caso já imprimiu a falha esperada. No censo, a reabertura de descritores ganhou um canal próprio de erro, mas `_familia` ainda aceita rc inesperado depois de qualquer `_falha`, e `_mutante` decide pela presença de uma linha `FALHA`. `bin/tests/test_codex_n_vagas.sh:44-47`, `:102-111`, `:303-306`, `:1377-1386`, `bin/tests/test_censo_antes_da_vaga.sh:302-319`, `:1977`, `:2024-2032`

2. **D4 continua aberto.** Os testes de `mktemp` barram caminho vazio, e o `finally` preserva o rc quando a limpeza devolve erro. O guarda ainda sinaliza PIDs numéricos coletados antes do `kill`, que podem ter sido reutilizados, e pode esperar indefinidamente por descendente em estado ininterruptível ou por `chmod`/`rm`. Um `KILL` antes de iniciar o primeiro guarda ainda deixa a fila sem quem a remova. `bin/tests/test_b3_solta_sozinho.sh:49-62`, `:84-112`, `bin/tests/test_censo_antes_da_vaga.sh:84-123`, `bin/tests/test_codex_n_vagas.sh:31-39`, `:1442-1509`

3. **D1 fechou na origem do transporte.** Cada canal grava o pedido em arquivo e sinaliza com um byte. O forno confere a estrutura e o próximo contador. Com até sete pedidos pendentes no fluxo declarado, o tamanho do pedido deixou de ocupar o FIFO. Resposta ausente, com senha errada ou com texto `EXECUTOR` derruba o lote. `bin/tests/test_censo_antes_da_vaga.sh:259-280`, `:330-349`, `:1626-1630`

4. **O bloqueio dos FIFOs continua aberto no cancelamento.** O vigia exige atividade no FIFO alvo além de `wait_for_partner`, mas os dois sinais podem vir de processos diferentes. Na saída de erro, ele chama `familia()` de novo, sem proteção nem prazo. Se a varredura continuar falhando ou um descendente continuar vivo após `SIGKILL`, o vigia pode sair sem soltar a chamada ou ficar preso na limpeza. `_roda` roda em primeiro plano, e `_fim_vigia` só é chamado depois. A `main` tinha uma ponta de soltura com prazo próprio. `bin/tests/test_codex_n_vagas.sh:320-381`, `:600-603`, `:754-761`, `main:bin/tests/test_codex_n_vagas.sh:505-508`, `:663-665`

5. **A prova de duração de `health_prazo` voltou.** Uma recusa tardia agora falha mesmo se o `curl` falso tiver sido interrompido. `health`, `trilha` e `registro` recuperam os limites `<9`, `<15` e `<15` sobre `_roda`. A `main` media até depois das validações da recusa. Já o `<8` de `fecho_meta` é uma asserção nova e inclui a montagem da contenção. Os quatro limites podem dar vermelho por carga com a lógica correta, inclusive por atraso no `git worktree add` dentro de `_roda`. A frequência desse vermelho é [nao verificado]. `bin/tests/test_codex_n_vagas.sh:226-247`, `:477-481`, `:600-603`, `:758-761`, `:773-788`, `main:bin/tests/test_codex_n_vagas.sh:383-386`, `:505-508`, `:663-665`, `:675-689`

## Quarto bloqueio — `_SEM_PORTA` admite morte sem execução

**Sim, em pelo menos dois mutantes.** Se o Python do mutante falhar antes de chamar `D.mensagem_b3` ou `AL._tem_parei`, a substituição de comando pode produzir saída vazia. Os dois casos descartam o rc do Python e convertem a saída vazia em passo `1`, exatamente o passo cobrado por `recado-sessao-escreve` e `alarme-le-respondida`. O shim deixa essas chamadas sem rastro e `_SEM_PORTA` autoriza o vazio. O executor registra a morte e o pai recebe zero falhas para a unidade. Em `c_inc_le_so_o_novo`, as três sondas checam execução separadamente e devolvem passos `1`, `2` ou `3`. O passo esperado `5` vem da asserção sobre as leituras. `bin/tests/test_b3_solta_sozinho.sh:497-511`, `:691-713`, `:1730-1755`, `:1892`, `:1927`, `:1952-1958`, `:2020-2056`, `:2117`, `:2215`, `:2233`, `:145-149`, `:121-132`

## Veredito do pai e FILA

- **Lote morto ou resultado ausente.** Os três pais rejeitam rc de lote diferente de `3` e resultado ausente ou de outra unidade. Os falsos verdes acima chegam por outro caminho: a unidade publica o ID certo com zero falhas depois de um julgamento incompleto. `bin/tests/test_b3_solta_sozinho.sh:114-126`, `bin/tests/test_censo_antes_da_vaga.sh:125-139`, `bin/tests/test_codex_n_vagas.sh:1511-1532`
- **Trap do `n_vagas`.** Sim, pode prender o selo até o teto externo. O `EXIT` manda TERM aos PIDs registrados e faz `wait` sem prazo sobre todos os jobs, antes de fechar o fd 5. Um job que continue vivo segura a saída do lote e, por consequência, o guarda e o pai. O `wait` sem prazo já existia na `main`. Ocorrência nos recortes [nao verificado]. `bin/tests/test_codex_n_vagas.sh:34-39`, `:1467-1476`, `:1511-1514`, `main:bin/tests/test_codex_n_vagas.sh:32-37`, `bin/suite_impacto_host.sh:13`
- **Reconhecimento da falha no `n_vagas`.** A busca por `FALHA: $esperada` aceita uma substring em qualquer linha. Um diagnóstico que reproduza esse texto pode satisfazer a busca. O mesmo critério já existia na `main`. `bin/tests/test_codex_n_vagas.sh:1380-1386`, `main:bin/tests/test_codex_n_vagas.sh:1291-1293`

## 13/12 03:28 · sessao e26b7591c529 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir Famílias e o uso de TMPDIR, depois provar os sete selos com a raiz gravável | onde: bin/tests/test_esmeril_familias.sh:41

**Bloqueios**

1. **Famílias pode dar verde com um numerador falso.** Se a raiz julgada estiver em um caminho como `/tmp/host[ci]/copia`, o glob do contador pode ignorar os cinco censos existentes e devolver `0/7`. Na cópia em `/tmp`, a família inválida é rejeitada, mas plantar `batida`, que já estava entre as cinco, devolve `5/7`. O selo aceita `5 > 0` e imprime `OK` para o `0/7` da raiz. Na main, a planta inválida ficava na própria raiz e o selo reprovava quando o contador a ignorava. Confirmei as contagens em memória. Execução integral desse cenário [nao verificado]. `bin/esmeril_familias.py:35`, `bin/tests/test_esmeril_familias.sh:16`, `bin/tests/test_esmeril_familias.sh:26`, `bin/tests/test_esmeril_familias.sh:41`, `x_diff.txt` (Famílias na main, linhas 21–32).
2. **Os sete selos ainda não mordem com qualquer `TMPDIR`.** Trava vencida e Famílias ignoram a variável. Os outros cinco saem antes da mordida se ela apontar para um diretório inexistente. Com um diretório existente e gravável que contenha `:`, os dois de Sombra também quebram. Bloco perde o `python` falso na busca por `PATH` e Captura perde o leitor copiado na busca por `PYTHONPATH`. Na main, Vazio e os dois de Sombra criavam as provas sob a raiz e eram independentes desse valor de `TMPDIR`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:7`, `bin/tests/test_esmeril_familias.sh:21`, `bin/tests/test_selo_nao_nasce_vazio.sh:57`, `bin/tests/test_esmeril_batida_censo.sh:19`, `bin/tests/test_esmeril_vinculo_censo.sh:20`, `bin/tests/test_sombra_bloco_falhou_rc.sh:10`, `bin/tests/test_sombra_bloco_falhou_rc.sh:39`, `bin/tests/test_sombra_captura_teste.sh:10`, `bin/sombra.sh:281`, `x_provas.txt:24`, `x_provas.txt:35`, `x_provas.txt:46`.
3. **A prova de antes e depois com a raiz gravável continua parcial.** Os sete pares de `git status --porcelain` agora estão anexados, mas as execuções correspondentes pararam no `mktemp`, antes das mordidas. A entrega relata seis verdes com redirecionamento na raiz gravável e Trava vencida verde numa cópia separada. O antes e depois de execuções completas dos sete com a raiz gravável permanece [nao verificado]. `x_pedido.md:28`, `x_entrega.md:5`, `x_entrega.md:35`. [nao verificado]

**Conferência dos selos e da volta anterior**

- Os sete pares mostram `1 → 0` na jaula. Os vermelhos da main batem com a causa declarada: criação de temporário ou plantio de arquivo sob a árvore somente leitura. Os sete blobs locais coincidem com os da candidata na prova. Trava vencida conserva os casos e a comparação de retorno e saída. Vazio conserva os dois globs e a checagem de `def test`. Sombra conserva os casos de erro, divergência, sucesso e publicação. Batida e Vínculo conservam as comparações reais e copiam os `.py` selecionados por `producao()` para as mordidas. Famílias perde a equivalência entre a medição real e a da cópia no cenário do bloqueio 1. `x_provas.txt:1`, `x_provas.txt:19`, `x_provas.txt:27`, `x_provas.txt:38`, `x_provas.txt:49`, `x_provas.txt:61`, `x_provas.txt:75`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:154`, `bin/tests/test_selo_nao_nasce_vazio.sh:25`, `bin/tests/test_sombra_bloco_falhou_rc.sh:50`, `bin/tests/test_sombra_captura_teste.sh:44`, `bin/tests/test_esmeril_batida_censo.sh:80`, `bin/tests/test_esmeril_vinculo_censo.sh:56`.
- Dos quatro bloqueios anteriores, **o seletor de Sombra foi restaurado** e a falta do instrumento passou a dar erro nomeado. **O falso vermelho de `job-vivo` por espaço ou `=` no `TMPDIR` foi curado** pelo modelo fixo em `/tmp`. **Os dois falsos vermelhos relatados em Famílias foram curados** pelo modelo fixo e pelo `nullglob`, com prova de `0 → 1` quando há zero censos. **A comprovação na raiz gravável ficou parcial**, conforme o bloqueio 3. `bin/tests/test_sombra_bloco_falhou_rc.sh:5`, `bin/tests/test_sombra_captura_teste.sh:5`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:7`, `bin/rc_sem_colher.py:187`, `bin/tests/test_esmeril_familias.sh:21`, `bin/tests/test_esmeril_familias.sh:25`, `x_entrega.md:13`, `x_entrega.md:17`, `x_entrega.md:20`, `x_entrega.md:21`.
- **Mutante que escapa pela troca de raiz.** Em `esmeril_familias.py`, condicionar a rejeição de uma família inválida à ausência de `bin/placar_code.sh` faria a main reprovar o selo: o placar existe ao lado da planta e o contador aceitaria o inválido. A candidata passaria: o placar fica fora da cópia e a validação só seria exercitada ali. É um contraexemplo por leitura do código. Execução integral [nao verificado]. `bin/esmeril_familias.py:49`, `bin/placar_code.sh:277`, `bin/tests/test_esmeril_familias.sh:20`, `bin/tests/test_esmeril_familias.sh:23`, `bin/tests/test_esmeril_familias.sh:32`.
- Os mutantes de Sombra falham pela função ou pelo arquivo ausente. Os três de Trava vencida só imprimem `MORTO` quando obtêm o retorno e a saída errados esperados. A causa exata da falha dos mutantes externos herdados de Batida e Vínculo, além da saída relatada, fica [nao verificado]. Nos caminhos padrão revisados, as escritas e remoções das provas ficam dentro dos temporários. A data do bloco é fixada no ensaio e Trava vencida usa idades relativas. `x_entrega.md:13`, `x_entrega.md:31`, `x_entrega.md:32`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:192`, `bin/tests/test_rc_sem_colher_trava_vencida.sh:113`, `bin/tests/test_sombra_bloco_falhou_rc.sh:35`, `bin/tests/test_sombra_bloco_falhou_rc.sh:55`, `bin/tests/test_sombra_captura_teste.sh:67`, `bin/tests/test_selo_nao_nasce_vazio.sh:60`.
- **FILA, comportamento herdado da main.** A primeira mordida de Famílias aceita qualquer falha e a segunda pode ser omitida. As mordidas de Batida e Vínculo podem aceitar contagens emitidas antes de um erro. Vínculo sai verde antes de plantar quando a contagem encolhe. Batida planta uma leitura crua sem exigir que o contador de leituras aumente. `x_laudo_anterior.md:14`, `bin/tests/test_esmeril_familias.sh:31`, `bin/tests/test_esmeril_familias.sh:38`, `bin/tests/test_esmeril_batida_censo.sh:94`, `bin/tests/test_esmeril_batida_censo.sh:101`, `bin/tests/test_esmeril_batida_censo.sh:114`, `bin/tests/test_esmeril_vinculo_censo.sh:36`, `bin/tests/test_esmeril_vinculo_censo.sh:69`.

## 13/12 03:27 · sessao dc8673a9b59f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: redesenhar a prova com o par completo da main em Git real e relógio fixo | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:200

**DECIDIDO PELA LEI LEI-AKITA 5 e 8, PARADA 3(c): redesenhar a prova, preservando a cobertura da main e somando as duas formas novas de título | contestável.** Os dois laudos seguidos registram um bloqueio no mesmo arquivo. O marco de nascimento do selo exige o par de cerca de duas horas, com passado verde e futuro vermelho. Repor só o futuro fecha o contraexemplo da l7c e deixa o lado verde encurtado. `CLAUDE.md:22` · `CLAUDE.md:29` · `CLAUDE.md:212` · `x_laudo_l7b.md:1` · `x_laudo_l7c.md:1` · `app/docs/RELATO-ARQUIVO.md:50735`

### Lista fechada do que falta

| Cobertura | O que falta na l7c |
|---|---|
| Passado longo no mesmo dia | Às `14:35`, a main gerava `12:3x`, julgado como `12:30`, e exigia verde com Git real. A l7c usa `14:3x` no Git real e chega a `13:36` na matriz, 59 minutos antes. `x_selo_main.txt:64` · `x_selo_main.txt:68` · `x_selo_l7c.txt:184` · `x_selo_l7c.txt:221` | [nao verificado]
| Futuro longo no mesmo dia | Às `14:35`, a main gerava `16:3x`, julgado como `16:30`, e exigia vermelho com Git real. A l7c usa `14:4x` no Git real e chega a `15:34` na matriz, 59 minutos à frente. O caso de dia seguinte deixa passar um erro restrito a avanços longos **no mesmo dia**. `x_selo_main.txt:63` · `x_selo_main.txt:72` · `x_selo_l7c.txt:200` · `x_selo_l7c.txt:222` · `x_laudo_l7c.md:3` |
| Hora variável e virada de calendário | O `date ±2h` da main podia gerar títulos do dia anterior ou seguinte, inclusive com mês diferente. A l7c prova dia seguinte explícito em outubro e dia da autoria para `HH:MM`. Falta o anterior verde, a troca explícita de mês nos dois sentidos e um segundo horário de referência fora das 14h. `x_selo_main.txt:63` · `x_selo_l7c.txt:132` · `x_selo_l7c.txt:217` · `x_selo_l7c.txt:236` · `x_selo_l7c.txt:242` | [nao verificado]
| Relógio do host como referência independente | A main gerava os títulos com `date` em São Paulo e lia a autoria no Git. Na l7c, o instante fixo do fixture usa o mesmo `TZ` do juiz e fornece também os segundos do commit. Falta fixar a entrada do fixture de forma independente do `TZ` sob teste. O teto do host já tem prova própria, com autoria `14:45`, host `14:35` e título `14:4x` vermelho. `x_selo_main.txt:22` · `x_selo_main.txt:63` · `x_selo_l7c.txt:132` · `x_selo_l7c.txt:174` · `x_selo_l7c.txt:239` | [nao verificado]
| Rascunho na forma antiga | O rascunho legado pontual do primeiro laudo era verde na main. A l7c exercita rascunho verde e vermelho com Git real na forma `## HH:MM`. Falta materializar o rascunho legado nessa mesma prova. `x_laudo_l7.md:9` · `x_selo_main.txt:38` · `x_selo_l7c.txt:191` · `x_selo_l7c.txt:194` | [nao verificado]

A leitura da **hora do título** já está coberta. Com autoria `14:35`, `13:36` dá verde e `15:34` dá vermelho nas três formas, em 24 e 25/10. A forma antiga também tem travessão colado, letra colada e minuto exato. O caso longo nas linhas 10282 e 10389 já exige dois julgáveis e acusa o segundo, cobrindo o recorte silencioso. `x_selo_l7c.txt:203` · `x_selo_l7c.txt:212` · `x_selo_l7c.txt:230` [nao verificado]

### O que entra na prova

Manter a matriz da l7c, os rascunhos só com hora e o caso de recorte. Acrescentar os casos abaixo no Git real. Nos casos commitados, autoria e host fixo têm o mesmo instante. Nos rascunhos, o host fornece a data e a referência. `x_selo_l7c.txt:78` · `x_selo_l7c.txt:91` · `x_selo_l7c.txt:181` · `x_selo_l7c.txt:212` [nao verificado]

| Autoria e host, em 2026 | Título | Veredito esperado |
|---|---|---|
| `24/10 14:35` | `## 24/10 12:3x -- MARCO de mentira` | Verde, `rc=0`, 125 min antes. `x_selo_main.txt:64` · `x_selo_main.txt:68` | [nao verificado]
| `24/10 14:35` | `## 24/10 16:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO`, 115 min à frente. `x_selo_main.txt:63` · `x_selo_main.txt:72` |
| `31/10 23:35` | `## 01/11 01:3x -- MARCO de mentira` | Vermelho, `rc=1`, `FUTURO`, 115 min à frente. `x_selo_main.txt:41` · `x_selo_main.txt:63` |
| `01/11 01:35` | `## 31/10 23:3x -- MARCO de mentira` | Verde, `rc=0`, 125 min antes. `x_selo_main.txt:41` · `x_selo_main.txt:64` | [nao verificado]
| Sem commit, host `24/10 14:35` | `## 24/10 14:3x -- rascunho pontual` | Verde, `rc=0`, título contado. `x_laudo_l7.md:9` · `x_selo_l7c.txt:78` | [nao verificado]
| Sem commit, host `24/10 14:35` | `## 24/10 14:4x -- rascunho futuro` | Vermelho, `rc=1`, `FUTURO` para esse título. `x_selo_l7c.txt:78` · `x_selo_l7c.txt:107` · `x_selo_l7c.txt:194` | [nao verificado]

**Relógio.** Reusar `julga(raiz, agora)`. No fixture, passar um instante literal com offset `-03:00`, por exemplo `2026-10-24T14:35:00-03:00`, e gravar os segundos de autoria e committer no commit temporário. Na chamada viva, manter a leitura única de `datetime.datetime.now(TZ)`. Assim a prova fixa as entradas e exercita o `git blame` real, o teto `min(autoria, agora)` e a data do host no rascunho. `app/docs/PLANO-PADROES.md:101` · `x_selo_l7c.txt:54` · `x_selo_l7c.txt:78` · `x_selo_l7c.txt:91` · `x_selo_l7c.txt:174` · `x_selo_l7c.txt:260`

**Fila.** Inferência de dia seguinte para título só com hora, inferência de ano seguinte para título com `DD/MM` e falha de limpeza no `trap`. Adiantamento efetivo dos dois títulos reais, `rc` bruto do `blame` da main, censo histórico de 116 títulos, `bwrap` e saída bruta de `git status` ficam [nao verificado]. A comparação foi por leitura. A nova prova pareada e os mutantes nos casos propostos ficam [nao verificado]. `x_laudo_l7.md:17` · `x_laudo_l7c.md:7` · `x_laudo_l7c.md:11` · `x_laudo_l7c.md:13`

## 13/12 03:26 · sessao ffe45f62b8c3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir os quatro pontos e repetir a prova pareada | onde: bin/tests/test_handoff_sessao.sh:139

1. **Handoff perdeu o contexto Git da árvore julgada e ficou sem o vermelho pareado.** `INSTALADA` só define o caminho esperado nos comandos do `settings.json`. O selo lê o `settings.json` da candidata, copia `bin/`, `app/docs/` e `app/core/` dela e compara os bytes do produtor. A geração, porém, roda num Git recém-inicializado, sem o `HEAD`, `origin/main`, estado de trabalho e `logs/` da árvore que a main exercitava. A entrega relata quatro vermelhos na base, mas a prova solicitada traz **rc 0 → rc 0**, com 56 → 49 linhas. A proteção contra reaproveitar um handoff antigo está no código. A causa do vermelho relatado fica [nao verificado]. O mutante `raiz-da-copia` também usa `/home/ronald/wt-outra/` em vez da `RAIZ` efetivamente julgada. Um verificador que aceitasse tanto `INSTALADA` quanto `RAIZ` ainda rejeitaria esse caminho plantado quando ele fosse diferente das duas. `bin/tests/test_handoff_sessao.sh:12`, `:73`, `:98`, `:139`, `:150`, `bin/handoff_sessao.sh:34`, `:263`, `:277`, `x_entrega.md:22`, `x_provas.txt:2`.

2. **Suite roda o `arvore_hash.sh` real e perde a prova na worktree real.** A cópia é conferida byte a byte e executada em todos os casos de hash. O caso limpo compara com `HEAD^{tree}` e o caso do índice mede staged, modificado e novo. A mudança de instrumento `se .git for um arquivo, sair 1 sem imprimir`, logo após o `cd "$RAIZ"`, seria pega pela main numa worktree ligada gravável. A candidata passa por esse defeito, pois todos os seus repositórios de prova têm `.git` como diretório. Há outro verde por falha: nos casos de `.py` modificado e `.js` novo, uma saída vazia com rc 1 conta como hash diferente de `H0`. A prova pareada confirma vazio → verde, coerente com o `git add` que precisava gravar objetos. `x_diff.txt` (`@@ -54,24 +64,53 @@`), `bin/arvore_hash.sh:21`, `:24`, `:27`, `bin/tests/test_suite_uma_vez_por_arvore.sh:25`, `:49`, `:57`, `:72`, `:87`, `bin/suite_impacto_host.sh:39`, `x_provas.txt:17`.

3. **Hook efetivo certo, mas o teste plantado herda o desvio do host.** Sim, a candidata aceita um wrapper válido em `core.hooksPath` quando o caminho fixo da main está ausente ou contém uma cópia. Essa é a correção esperada. Para o mesmo arquivo de texto, continuam os três vetos e o teto de 12 linhas. A regressão está no autorreteste: ele planta e apaga em `.git/hooks` antes de fixar o `core.hooksPath` do repo temporário. Se o host tiver um `core.hooksPath` global absoluto apontando para um wrapper válido, a primeira prova de ausência lê esse wrapper e derruba o selo. A main poderia passar nesse mesmo host com um wrapper válido também no caminho fixo. O `commit` e o `worktree add` iniciais também herdam a configuração de hooks. Escrita externa por um hook do host [nao verificado]. `x_diff.txt` (`@@ -18,37 +18,80 @@`), `bin/tests/test_hook_nao_e_copia.sh:28`, `:40`, `:58`, `:73`, `:89`, `x_provas.txt:9`.

4. **Disjuntor ganhou um negativo que pode passar sem plantar o defeito.** Se o `cp -a` da cópia ruim falhar antes de criar `bin/disjuntor.py`, o `echo` nem roda e `_mesmos_bytes` rejeita a cópia incompleta. O selo conta isso como se tivesse detectado o byte alterado. A conferência também perde o rc do `find` na substituição de processo, e `_raiz_copia` pode tratar uma falha de `_base_rel` como ausência do arquivo. O censo do selo é **47 casos, 44 controles sem mutação e 200 mutantes declarados**, com zero chamadas de `_mutante2`. O diff mantém as listas e as asserções dos quatro casos deslocados. A prova pareada mostra esses mesmos quatro falhando na base, com `mkdir` em `logs/` recusado pela montagem, e a candidata verde. `bin/tests/test_disjuntor.sh:1385`, `:1855`, `:1862`, `:1874`, `:1877`, `:1912`, `:1915`, `:2225`, `x_provas.txt:25`, `:35`.

**Mutantes e FILA**

- `a1_sem_indice_descartavel` tem duas causas de morte registradas. O caso 5 detectou a sujeira no índice, que é a regra alegada, e o autorreteste também caiu porque o mutante removeu a própria âncora. O rc isolado seria ambíguo. No disjuntor, o executor herdado conta qualquer rc diferente de zero como morte. O motivo individual dos 200 e dos três mutantes externos do recorte fica [nao verificado]. `x_mutantes.txt:5`, `bin/tests/test_suite_uma_vez_por_arvore.sh:99`, `:107`, `bin/tests/test_disjuntor.sh:1897`, `x_entrega.md:32`.
- **Fora da pasta temporária e relógio.** O produtor do handoff usa `${TMPDIR:-/tmp}` e o hash cria e remove seu índice em `/tmp/.arvore_hash.*`. O disjuntor ainda pode criar bytecode em `bin/` ao importar da árvore julgada fora da bateria, que desativa bytecode. São caminhos que a main já exercitava. O handoff cruza `date` da fixture com `date.today()` do produtor. O disjuntor também usa hora corrente nas fixtures. Efeito no veredito ao cruzar meia-noite [nao verificado]. `bin/handoff_sessao.sh:21`, `:156`, `bin/arvore_hash.sh:22`, `bin/tests/test_disjuntor.sh:566`, `:1855`, `bin/tests/test_handoff_sessao.sh:219`, `bin/suite_impacto_host.sh:13`, `x_diff.txt` (`@@ -1886,7 +1909,6 @@`).
- **Bateria oficial pendente.** O verde avulso do disjuntor na jaula levou **1.545 s** segundo a entrega. A entrada oficial limita cada selo a **300 s**, e a entrega declara que não a rodou. A duração pareada da base sob esse limite e o resultado da bateria oficial ficam [nao verificado]. `x_entrega.md:21`, `:45`, `bin/suite_impacto_host.sh:7`, `:13`.

## 13/12 03:20 · sessao e5b78525a2e3 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: PWA-SYNC-NAO-DIZ-STATUS | onde: app/static/pwa.js:158

A fila offline lê o JSON, apaga a batida local e volta a mostrar «Online» mesmo quando o servidor respondeu `ignorada_intervalo`. É a primeira abertura porque o colaborador perde a confirmação do que aconteceu com a própria batida, e o recorte cabe no sincronizador. `app/static/pwa.js:153–175`, `app/static/pwa.js:184–197`, `app/api/views.py:676–689`, `x_abertas.txt:2616`.

A análise é estática. Usei a numeração do anexo `x_abertas.txt` para o BACKLOG. A cópia disponibilizada veio sem metadados Git, então a correspondência independente ao hash, o deploy e os diffs integrais das obras em voo ficam [nao verificado]. A classificação de mão vale para os caminhos de produção propostos. `bin/mao_unica.py:199–237`.

## Ordem de abertura

| Obra | Defeito e prova | Quem e quanto | Cabe na origem? | Pré-requisito e cruzamento | Lei e mão |
|---|---|---|---|---|---|
| **PWA-SYNC-NAO-DIZ-STATUS** | Na reconexão, a fila descarta a resposta de negócio do servidor, inclusive a batida ignorada e o aviso de férias ou licença. `app/static/pwa.js:153–175`, `app/api/views.py:803–813` | Colaboradores que batem pela PWA offline. Ocorrências do defeito [nao verificado]. `x_abertas.txt:2616` | **Sim.** Mostrar o desfecho que a API já devolve antes de retirar a pendência. `app/static/pwa.js:158–165` | API necessária já presente. Cura em `app/static/pwa.js`. Cruzamento em voo [nao verificado]. O HTTP 400 tem linha dependente própria. `x_abertas.txt:2616`, `x_abertas.txt:2767` | Reusa o contrato da API. **Dupla.** `app/api/views.py:680`, `app/api/views.py:803–813`, `bin/mao_unica.py:199–237` |
| **RETRATAR-COMP-DO-TURNO** | O desfazer humano recoloca a batida na apuração sem agendar a recomposição mensal pela porta da batida. A ida já agenda a competência anterior. `app/ponto/services/retratar_humano.py:203–207`, `app/ponto/registro_batida.py:358–373`, `app/ponto/tests/test_juiz_unico_eventos.py:816–829` | DP e colaboradores que desfazem retratação na virada da competência. O exemplo é a saída de 21/10 do turno de 20/10. Total [nao verificado]. `x_abertas.txt:2292` | **Sim, com chamada à porta existente.** O desfazer pode solicitar o recálculo no mesmo caminho que já reúne os dias da jornada. `app/ponto/registro_batida.py:254–262`, `app/ponto/registro_batida.py:371–373` | A porta já está na cópia. Cura proposta em `app/ponto/services/retratar_humano.py`. Cruzamento em voo [nao verificado]. `app/ponto/services/retratar_humano.py:187–206` | Reusa o dia da jornada e a guarda de fechamento. **Única.** `app/ponto/services/fechamento.py:2177–2195`, `bin/mao_unica.py:199–207` |
| **PUSH-DISPUTA-SEM-PERGUNTA** | A disputa pode mandar «Toque para responder» quando a emissão criou zero perguntas. `app/chamados/services/disputa_emissao.py:371–377`, `app/chamados/services/disputa_emissao.py:481`, `app/chamados/services/disputa_emissao.py:684–702`, `app/chamados/services/disputa_emissao.py:1927–1932` | Colaboradores notificados sem pergunta para responder. Total [nao verificado]. `x_abertas.txt:2270` | **Sim.** Vincular o convite ao resultado da emissão. `app/chamados/services/disputa_emissao.py:298`, `app/chamados/services/disputa_emissao.py:481` | Os emissores já devolvem as perguntas criadas. Cura em `app/chamados/services/disputa_emissao.py`, também citado no registro da O-OUTBOX. Cruzamento em voo [nao verificado]. `x_abertas.txt:2225`, `x_abertas.txt:2270` | O recorte pode se limitar à frase e à condição do convite. **Dupla.** `app/chamados/services/disputa_emissao.py:1927–1937`, `bin/mao_unica.py:199–237` |
| **DP-LOTE-SEM-TRAVA** | A rejeição em lote pode sobrescrever a descrição que uma rejeição automática acabou de gravar. `app/ponto/views.py:1951–1958`, `app/ponto/services/entrada_sincronizada.py:42–47` | DP e colaboradores com justificativa rejeitada por dois caminhos concorrentes. Total [nao verificado]. `x_abertas.txt:2484` | **Cabe na origem com trava, releitura e escrita dos campos próprios.** A porta individual já mostra a ordem de travas. `app/ponto/services/justificativa.py:403–448` | A referência da trava já está na cópia. Cura em `app/ponto/views.py` e, se o trecho for compartilhado, `app/ponto/services/justificativa.py`. Cruzamento em voo [nao verificado]. `x_abertas.txt:2484`, `app/ponto/services/justificativa.py:403–418` | A regra de rejeição já existe. **Única.** `app/ponto/views.py:1938–1958`, `bin/mao_unica.py:199–207` |
| **TELA-DIZ-TIPO-DO-TOQUE** | A tela web pode dizer «Entrada registrada» quando o servidor gravou uma saída, ou o inverso. `app/templates/ponto/bater_ponto_v2.html:158–174`, `app/api/views.py:575–583`, `app/api/views.py:803–809` | Colaboradores da tela web cujo tipo foi corrigido pelo servidor. Total [nao verificado]. `x_abertas.txt:2617–2618` | **Sim.** No sucesso, ler o tipo devolvido pela API. `app/templates/ponto/bater_ponto_v2.html:168–174`, `app/api/views.py:806` | A obra que passou a ler `status` já está na cópia. Cura em `app/templates/ponto/bater_ponto_v2.html`. Cruzamento em voo [nao verificado]. `x_abertas.txt:2298`, `app/templates/ponto/bater_ponto_v2.html:365` | Reusa o tipo oficial da API. **Única.** `app/api/views.py:575–583`, `bin/mao_unica.py:199–207` |
| **TELA-VOLTA-AO-CONTEXTO** | Ao concluir a regularização, o admin volta ao painel fixo e perde o contexto de onde veio. `app/colaboradores/views.py:3091–3098` | Admins que regularizam batidas pelo painel. Total e demais portas [nao verificado]. `x_abertas.txt:2875` | **Sim no fluxo provado.** Adotar o retorno validado que já preserva o contexto da tela. `app/core/respostas.py:38–51`, `app/core/respostas.py:80–112` | O mecanismo de retorno já está na cópia. Primeiro fluxo em `app/colaboradores/views.py` e `app/templates/colaboradores/partials/_form_regularizar.html`. Censo das outras portas e cruzamento em voo [nao verificado]. `x_abertas.txt:2875`, `app/colaboradores/views.py:3094–3098` | O anexo já define o padrão de retorno seguro. **Dupla** no primeiro fluxo. `x_abertas.txt:2875`, `bin/mao_unica.py:199–237` |
| **BO-ROTULO-REABRIR-RECUSADO** | O detalhe oferece «Reabrir» a quem recebe recusa, depois de o formulário já ter gravado a nota. `app/templates/chamados/detalhe_local.html:389–395`, `app/chamados/catalogo/motor.py:102`, `app/chamados/catalogo/motor.py:153–155`, `app/chamados/services/acoes_chamado.py:298–331` | Gestores sem o perfil exigido que tentam reabrir chamados resolvidos. Total [nao verificado]. `x_abertas.txt:2700` | **Sim.** Usar o juiz de transição para apresentar a opção e validar a escolha antes da nota. `app/chamados/models.py:132–145`, `app/chamados/services/acoes_chamado.py:298–331` | Juiz já presente. Cura no detalhe local, na montagem de suas opções e em `app/chamados/services/acoes_chamado.py`. Cruzamento em voo [nao verificado]. `x_abertas.txt:2700`, `app/chamados/models.py:132–145` | A regra de perfil já existe. **Dupla.** `app/chamados/catalogo/motor.py:153–155`, `bin/mao_unica.py:199–237` |
| **E4A2-JANELA-POR-EMPRESA** | O vigia usa o corte global e pode deixar de fora dias de empresas com outro início de competência. `app/chamados/management/commands/disparar_perguntas_competencia.py:90–106`, `app/chamados/management/commands/disparar_perguntas_competencia.py:147–154` | Empresas com corte diferente do padrão e colaboradores nos dias de borda. Total [nao verificado]. `x_abertas.txt:2741`, `app/ponto/janelas.py:48–75` | **Cabe na origem com recorte por empresa.** O juiz já aceita empresa. `app/ponto/janelas.py:72–75` | Juiz já presente. Cura proposta em `app/chamados/management/commands/disparar_perguntas_competencia.py`. Cruzamento em voo [nao verificado]. `x_abertas.txt:2741` | Reusa a regra de competência existente. **Dupla.** `app/ponto/janelas.py:48–75`, `bin/mao_unica.py:199–237` |

## Lista fechada para baixa sem construtor

| Obra | Código que já faz a cura pedida |
|---|---|
| **PDF-UNIAO-HHMM-ENTRE-DATAS** · `x_abertas.txt:2246` | O PDF usa o instante completo da batida e resolve a entrada aberta no próprio dia. `app/relatorios/pdf_espelho.py:334–340`, `app/relatorios/pdf_espelho.py:384`, `app/relatorios/pdf_espelho.py:657` |
| **DIA-SEM-TRABALHO-PORTA** · `x_abertas.txt:2253` | O espelho oferece «Decidir HE» para o dia e o destino recebe o foco. `app/templates/ponto/espelho.html:202`, `app/ponto/views.py:170–184`, `app/ponto/views.py:954` |
| **ESPURIA-TELA-RETRATAR-ORFA-ABRE** e **ESPURIA-TELA-RETRATAR-ORFA** · `x_abertas.txt:2261`, `x_abertas.txt:2263` | A órfã mantém a marca e compartilha os formulários de inverter e retratar quando o operador tem permissão. `app/templates/colaboradores/partials/_calendario_grade.html:136–138` |
| **PWA-FILA-OFFLINE** · `x_abertas.txt:2287` | A batida offline é guardada no IndexedDB e lida na reconexão. O resultado exibido continua na obra 2616. `app/static/pwa.js:107–135`, `app/templates/ponto/bater_ponto_v2.html:381–389`, `x_abertas.txt:2616` |
| **FERIAS-SALDO-SEM-TRAVA** · `x_abertas.txt:2290` | Histórico, agendamento, troca de janela e aprovação usam o período sob trava. O POST de aprovação também trava a solicitação. `app/ferias/services.py:495–551`, `app/ferias/services.py:567–587`, `app/ferias/services.py:630–639`, `app/ferias/services.py:755–789`, `app/ferias/views.py:800–818` |
| **FERIAS-TRILHA-ERRO-NA-TELA** · `x_abertas.txt:2293` | As ações individuais devolvem mensagem e o lote continua, identificando os itens que falharam. `app/ferias/views.py:396–403`, `app/ferias/views.py:450–455`, `app/ferias/views.py:610–633` |
| **UI-CAMERA-ALTERNATIVA** · `x_abertas.txt:2294` | A selfie do sistema substitui o aviso por uma prévia e o toque continua disponível para refazer. `app/templates/ponto/bater_ponto_v2.html:258–290` |
| **TELA-DIZ-O-QUE-O-SERVIDOR-DISSE** · `x_abertas.txt:2298` | A tela online já interpreta o status de negócio e diferencia a duplicata, o intervalo e a resposta impossível de confirmar. `app/templates/ponto/bater_ponto_v2.html:168–174`, `app/templates/ponto/bater_ponto_v2.html:364–367` |
| **PAUSA-NA-BORDA-DO-PAR** · `x_abertas.txt:2318` | O mesmo recorte inclui a pausa colada à borda, com ou sem cauda. `app/ponto/calculador/periodo.py:287–302`, `app/ponto/calculador/alimentacao.py:145–148`, `app/ponto/calculador/alimentacao.py:174–175` |
| **PASSIVO-ESPERA-PLANTA-MARCO** · `x_abertas.txt:2320` | O escritor exige anuência antes de calcular a hora e consulta a mesma espera da testemunha. Estado atual do estoque de 158 [nao verificado]. `app/chamados/services/materializacao.py:1509–1518`, `app/chamados/services/materializacao.py:1566–1572`, `app/chamados/services/materializacao.py:2161–2164` |
| **OS6-BOTAO-DO-DIA** · `x_abertas.txt:2387` | A gaveta resolve ações por dia e imprime a data no botão. Os quatro casos do anexo constam no teste. `app/colaboradores/views.py:1042–1050`, `app/templates/folha/_retrato_o_que_fazer.html:78–87`, `app/folha/tests/test_os6_botao_do_dia.py:111–125` |
| **E4C-F3-LAVRA-FOTO** · `x_abertas.txt:2407` | O selo e os mutantes já cobrem a decisão inserida depois da lavra, com preservação dos marcos. `app/chamados/tests/test_f3_lavra_foto_sem_decisao.py:227–262`, `app/chamados/tests/test_f3_lavra_foto_sem_decisao.py:303–328` |
| **DP-SEM-INSTANTE-DE-INSERCAO** · `x_abertas.txt:2488` | `entrada_em` guarda o instante de inserção dos novos atos, e o histórico leva origem convencional explícita. `app/chamados/models.py:4708–4726`, `app/chamados/migrations/0058_decisao_entrada_do_ato_historico.py:20` |
| **CARTORIO-CALLBACK-ROBUSTO** · `x_abertas.txt:2521` | O callback do cartório já entra no `on_commit` com `robust=True`. `app/ponto/services/cartorio.py:2428–2435` |
| **E3-X1-FOLGA-NAO-E-SEM-COBERTURA** · `x_abertas.txt:2563` | No ramo sem adesão, a folga conserva o veredito da precedência. O teste cobre folga sem acusação nem retenção. `app/ponto/services/cartorio.py:1490–1516`, `app/ponto/tests/test_x1_folga_sem_adesao.py:83–103` |
| **CONTRATO-DE-ENTRADA-DO-FIO** · `x_abertas.txt:2839` | O comando de foto ausente já escreve a batida em `ultima_batida.id`, campo que o nascimento lê. Correção do estoque histórico [nao verificado]. `app/ponto/management/commands/marcar_foto_ausente_retro.py:94–103`, `app/chamados/models.py:4231–4246` |
| **BATIDA-DEDUP-RETRATADA** · `x_abertas.txt:2696` | As três cascas excluem retratadas do dedup por janela. O reenvio do mesmo instante ainda tem sua regra de idempotência. `app/api/views.py:533–537`, `app/api/views_core.py:517–521`, `app/ponto/services/triagem_batida.py:663–665`, `app/ponto/turnos.py:3023–3026`, `app/ponto/registro_batida.py:195–201` |
| **PLANTIO-DIA-CIVIL-VIZINHO** · `x_abertas.txt:2766` | Os leitores do dia da batida passam pelo histórico de turnos e recebem o dia julgado. `app/chamados/juizes.py:51–56`, `app/chamados/juizes.py:205–215`, `app/ponto/turnos.py:3066–3070` |
| **REVERTER-DIA-SEM-RECALCULO** · `x_abertas.txt:2749` | A volta chama a mesma etapa que agenda o recálculo depois de reescrever o dia. `app/ponto/portas/celula.py:554–557`, `app/ponto/portas/celula.py:968–984` |
| **O169-V5-GRAVAR-ESTADO-SEM-TRILHA** · `x_abertas.txt:2736` | A mudança grava o evento `estado_chamado` no mesmo atomic do save. `app/chamados/models.py:287–313` |
| **ESPELHO-HE-ROTULO-LE-A-DECISAO** · `x_abertas.txt:2861` | Espelho e PDF exibem o rótulo derivado da decisão vigente da Gestão de HE. `app/ponto/services/espelho.py:930–944`, `app/templates/ponto/espelho.html:202`, `app/relatorios/pdf_espelho.py:627–642` |
| **CURA-DE-FASE** e **CURA-DE-FASE-NO-OP-APOS-FALHA** · `x_abertas.txt:2903`, `x_abertas.txt:2907` | A virada ISO é convertida para `date` e a falha da regeneração retroativa reverte a vigência. O teste do comando cobre falha, reaplicação e terceira corrida em `NO_OP`. `app/ponto/management/commands/censo_fase_12x36.py:414–428`, `app/colaboradores/services/vinculo.py:170–176`, `app/colaboradores/services/vinculo.py:324–338`, `app/escala/tests/test_cura_de_fase_virada_data.py:195–216` |

## Defeitos confirmados fora das oito aberturas

- **PENDENCIAS-CAI-COM-SEMANAL-ILEGIVEL** espera INTERVALO. A rota percorre o universo de cadastro e alcança a conversão direta do semanal para inteiros. Quantas escalas têm o dado ilegível [nao verificado]. `x_abertas.txt:2430`, `app/relatorios/views_pend.py:23–26`, `app/escala/services/furos_diarios.py:300–315`, `app/escala/models.py:830–834`.
- **AUSENCIA-UMA-VIGENTE**, **ABONO-LE-O-CATALOGO** e **FERIADO-PREVISTO-EM-SEM-RECORTE / INVALIDAR-PREVISTO-ALCANCA-EXPORTADA** atingem cálculo ou gravado. A exportação ainda soma faltas concorrentes, o DiaPago abona sem aplicar a classe `SUPRIME` do INSS, e a invalidação de previsto carece de recorte por competência. O anexo registra quatro dias, 12 colaboradores com +73.380 minutos no recálculo e seis fechamentos históricos, respectivamente. `x_abertas.txt:2258`, `x_abertas.txt:2300`, `x_abertas.txt:2227`, `x_abertas.txt:2464`, `app/folha/export.py:125–142`, `app/ponto/services/dia_pago.py:421–431`, `app/ponto/catalogo/ausencias.py:92–93`, `app/ponto/services/fechamento.py:1953–1959`.
- **CREDITO-PARCIAL-LE-O-DIA-DA-JORNADA** ainda agrupa pelo dia civil da entrada. O motor já publica o dia da jornada, e o leitor passa pelo fechamento. **ESMERIL-SEM-DIAS-PREVISTOS** ainda inclui ausência na contagem e tem medição prévia no anexo. `x_abertas.txt:2343`, `x_abertas.txt:2277`, `app/ponto/services/credito_parcial.py:73–87`, `app/ponto/motor_calculo_v2.py:3011`, `app/ponto/services/fechamento.py:1237`, `app/ponto/services/fechamento.py:1290–1295`.
- **HE-12X36-DOIS-PARES** e **FERIADO-12X36-PASSADA-POR-DIA** esperam PAR. No motor da cópia o limite e a dobra ainda são aplicados a `[periodo]`. A sombra do primeiro achado registrou 25 dias de 11 colaboradores na 09 e 12 dias de nove na 11. `x_abertas.txt:2428`, `x_abertas.txt:2911`, `app/ponto/motor_calculo_v2.py:3121–3124`, `app/ponto/motor_calculo_v2.py:3146–3156`.
- **PORTA-FILA-GUARDA-DOMINIO** abre a medição antes de validar a integração e divide `app/folha/views.py` com RAIOX-DIAS-DERIVA. **LOTE-MOTIVO-DO-SUCESSO** ainda pode imprimir sucesso sob recusados e divide `validacao.py` com SAIDA-NOTURNA. **LOTE-CONHECE-A-IRMA** ainda testa qualquer batida vizinha no mesmo arquivo. `x_abertas.txt:2516`, `x_abertas.txt:2462`, `x_abertas.txt:2598`, `x_abertas.txt:2892`, `app/folha/views.py:133–149`, `app/folha/views.py:598–605`, `app/chamados/services/validacao.py:1199–1215`, `app/chamados/services/validacao.py:1327–1335`.
- **UI-RESCISAO-UNIVERSO-FM** segue com o lote selecionado e o leitor da rescisão fora do juiz de universo, com oito de 475 no anexo e dossiê antes do construtor. **ROTULO-APLICADA-SEM-BATIDA** ainda usa o carimbo como prova, com três perguntas no anexo e encaixe após censo. **LOGIN-PUBLICO-HERDA-SESSAO** mantém a autenticação por sessão nas rotas públicas e tem portão de espinha e janela de autenticação. `x_abertas.txt:2379`, `x_abertas.txt:2494–2495`, `app/ponto/views.py:1383–1387`, `app/folha/services/rescisao.py:71–85`, `app/chamados/services/materializacao.py:978–993`, `app/api/views.py:208–210`, `app/api/views_core.py:192–194`, `app/config/settings/base.py:33–41`.
- **INTERVALO-SEM-PREVISTO** e **RAIZ-DA-DISPUTA-REAGE-A-REGEN** ainda têm caminhos em que a emissão aceita o motivo de intervalo e o consumidor de nova lavra exclui essa família. O anexo registra 88 de 2.403 perguntas na emissão e 66 abertas no recorte de regeneração. A primeira aguarda E4C, e a segunda está em registro. `x_abertas.txt:2874`, `x_abertas.txt:2880`, `app/chamados/services/disputa_emissao.py:404–419`, `app/chamados/reconciliador.py:1240–1254`.
- **PWA-FILA-OFFLINE-400** ainda descarta em 400 com aviso só no console e espera o corte de sincronização. **TRIAGEM-OFFLINE-SEM-CAMERA** ainda esconde a confirmação quando falha a câmera offline, com volta aprovada e smoke registrado, pouso [nao verificado]. **GPS-ESTADO-NA-TELA** já mostra falha sem GPS, mas ainda data a captura com o relógio da página e omite metadados no envio da fila. `x_abertas.txt:2767`, `x_abertas.txt:2678`, `x_abertas.txt:2247`, `x_abertas.txt:2669`, `x_abertas.txt:2706`, `app/static/pwa.js:143–175`, `app/templates/ponto/triagem/apto.html:253–256`, `app/templates/ponto/triagem/apto.html:282`, `app/templates/ponto/bater_ponto_v2.html:192–212`.
- **UI-TODAS-USA-JANELA-DA-1A-EMPRESA**, **UI-FRESCOR-SOME-EMPRESA-SEM-RETRATO** e **UI-EMPRESA-OCULTA-POR-PK** seguem no recorte do Retrato. A janela parte da primeira empresa, o aviso considera apenas empresas com retrato e a consulta individual usa uma fonte mais ampla que o seletor. As três têm fila pós-20. **R3-G4-TEXTO-TECNICO-RETRATO** também segue aberto, com comando de terminal na tela do admin. `x_abertas.txt:2619`, `x_abertas.txt:2624–2626`, `app/folha/views_retrato.py:149–166`, `app/folha/views_retrato.py:181–195`, `app/folha/views_retrato.py:210–214`, `app/templates/folha/_retrato_lista.html:17–20`.
- **REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO**, **SETNULL-ORFA-DNA** e **CELULA-TRILHA-QUE-FALHA-ENGOLIDA** mantêm riscos na escrita da célula. A regeneração pode trocar a geradora, a exclusão do vínculo pode deixar DNA com referência antiga e a gravação pode sobreviver à falha da trilha. Os registros deixam dono, desenho ou prova pendentes. `x_abertas.txt:2226`, `x_abertas.txt:2835`, `x_abertas.txt:2908`, `app/ponto/portas/celula.py:303–307`, `app/ponto/portas/celula.py:345–352`, `app/ponto/portas/celula.py:427–447`, `app/escala/models.py:1703–1708`.

A cobertura das demais obras de produto do anexo ficou incompleta [nao verificado]. Em particular, a validação dos quatro critérios de **EXPORT-UM-JUIZ-DO-CODIGO** ficou parcial. O código já barra matrícula não numérica antes da montagem do TXT e tem teste do caso. A baixa da obra inteira fica pendente. `x_abertas.txt:2499`, `app/folha/export.py:978–987`, `app/folha/tests/test_codigo_dominio_invalido.py:88–105`.

## 13/12 03:19 · sessao 5f18df563c71 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: CARD-SEM-DIA-OFERECE-FORMULARIO | onde: app/chamados/services/fio.py:625

O formulário pede uma hora mesmo quando o chamado está sem dia. A porta já sabe dizer o motivo da recusa. A primeira obra pode usar o dia já consultado pelo fio e mostrar o aviso antes do envio. `app/chamados/services/fio.py:625`, `app/templates/chamados/partials/_card_atendimento.html:230`, `app/chamados/services/declaracao_texto.py:332`

A verificação é estática, na cópia indicada. A identidade Git do hash, o estado do deploy e os diffs atuais das obras em voo ficam [nao verificado]. A coluna de cruzamento usa os escopos registrados na cópia. A mão indicada vale para os arquivos propostos. `app/docs/PISTA.md:42`, `app/docs/PISTA.md:48`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`

## Oito obras para abrir, por valor para o cliente

| Obra | Defeito e prova | Quem e quanto | Cura na origem e pré-requisito | Arquivos, cruzamento, lei e mão |
|---|---|---|---|---|
| **CARD-SEM-DIA-OFERECE-FORMULARIO** | O colaborador preenche o formulário e só no envio descobre que o chamado está sem dia. `app/chamados/services/fio.py:625`, `app/templates/renda` [nao verificado], `app/templates/chamados/partials/_card_atendimento.html:230`, `app/chamados/services/declaracao_texto.py:335` | Colaboradores com chamado de furo sem dia derivável. Volume [nao verificado]. `x_abertas.txt:1811` | **Sim, aviso.** Usar a data já consultada para oferecer a orientação da porta. A projeção da O318 já está no fio. `app/chamados/services/fio.py:617`, `app/chamados/services/declaracao_texto.py:335` | `app/chamados/services/fio.py`, `app/chamados/services/declaracao_texto.py`, `app/templates/chamados/partials/_card_atendimento.html` e teste da O318. Cruzamento [nao verificado]. Lei dada pela recusa existente. **Dupla.** `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:37`, `bin/mao_unica.py:199` |
| **CDV-CODIGO-11-DIGITOS** | O cadastro aceita uma matrícula do Domínio que estoura a largura da linha do TXT. `app/colaboradores/services/cadastro.py:53`, `app/folha/export.py:35`, `app/folha/export.py:272` | DP e colaboradores com código acima de dez dígitos. Volume [nao verificado]. `x_abertas.txt:2177` | **Sim, validação.** Limitar a dez dígitos no predicado compartilhado e explicar o limite na admissão e edição. CDV já está ligado às duas telas e à classificação do export. `app/colaboradores/views.py:1180`, `app/colaboradores/views.py:1341`, `app/folha/export.py:982` | `app/colaboradores/services/cadastro.py`, `app/colaboradores/views.py` e teste do cadastro. Cruzamento desses arquivos [nao verificado]. Ajustar também a mensagem do export cruzaria **ATOMICIDADE** em `app/folha/export.py`. O layout já dá a regra. **Dupla** no cadastro. `app/docs/BACKLOG.md:2659`, `app/colaboradores/tests/test_codigo_dominio_numerico.py:74`, `bin/mao_unica.py:199` |
| **O175** | O comando de backfill pode apagar e recriar turnos de competência entregue. `app/ponto/management/commands/materializar_turnos.py:13`, `app/ponto/management/commands/materializar_turnos.py:23`, `app/ponto/nucleo.py:61`, `app/ponto/nucleo.py:77` | Operadores do backfill e colaboradores das competências alcançadas. O caso cita 08 e 09. Total atual [nao verificado]. `x_abertas.txt:1620` | **Sim, validação.** Aplicar a guarda na entrada do comando. As autoridades de TXT vigente e holerite publicado já existem. `app/folha/export.py:661`, `app/folha/export.py:702` | `app/ponto/management/commands/materializar_turnos.py` e teste do comando. Cruzamento [nao verificado]. A recusa está decidida e a exceção pede `!` nominal. **Única.** `app/docs/BACKLOG.md:1618`, `bin/mao_unica.py:26` |
| **O308** | Ao reabrir o assistente de fase, o campo recebe a data sugerida em vez da vigência gravada. `app/colaboradores/views_fase.py:67`, `app/colaboradores/views_fase.py:93`, `app/templates/colaboradores/partials/_fase_12x36.html:41` | Admin da escala. O caso mostra 17/10 na tela e 18/10 no vínculo. Frota [nao verificado]. `x_abertas.txt:1785` | **Sim, ajuste na origem da tela.** Alimentar a abertura com o início gravado. O207 consta como pousada. `app/colaboradores/views_fase.py:45`, `app/docs/BACKLOG.md:1650` | `app/colaboradores/views_fase.py` e teste do assistente. Cruzamento [nao verificado]. Lei dada no corte da obra. **Dupla.** `x_abertas.txt:1785`, `app/colaboradores/tests/test_fase_12x36_tela.py:168`, `bin/mao_unica.py:199` |
| **O122-ETAPA-2** | A lista conta vínculos pela flag `ativa` e a busca local não oferece o recorte por praça e posto pedido pelo admin. `app/escala/views.py:85`, `app/templates/escala/tipos_lista.html:152` | Admins que consultam o uso das escalas. Volume [nao verificado]. `x_abertas.txt:1910` | Cabe usar o filtro universal e a autoridade do vínculo do dia. É mudança de consulta. A etapa 1 está no código. A leitura de **FECHAR** como **FECHAR-PERGUNTA-A-PREMISSA** é uma inferência da fila, que registra seu pouso. `app/templates/escala/tipos_lista.html:21`, `app/escala/alimentacao.py:262`, `app/docs/BACKLOG.md:1888`, `app/docs/BACKLOG.md:1908` | `app/escala/views.py`, `app/templates/escala/tipos_lista.html` e testes de tela. Cruzamento [nao verificado]. Lei dada no aval da etapa. **Dupla.** `x_abertas.txt:1910`, `bin/mao_unica.py:199` |
| **O235** | O wizard promete zero para campo vazio, mas na criação vale o padrão de 60 minutos e na edição fica o valor anterior. `app/templates/escala/wizard_tipo_escala.html:99`, `app/escala/services/cadastro_tipo.py:240`, `app/escala/models.py:110` | Admins que deixam a pausa em branco. Quantidade [nao verificado]. `x_abertas.txt:1663` | **Sim, aviso.** Explicar criação, edição e o caso de dia com horário próprio no formulário. O207 consta como pousada. `app/templates/escala/wizard_tipo_escala.html:312`, `app/docs/BACKLOG.md:1650` | `app/templates/escala/wizard_tipo_escala.html` e teste de tela. Mexer no modelo cruzaria **INTERVALO-ABAIXO-DO-MINIMO**. Cruzamento no template [nao verificado]. Lei dada no aval. **Dupla** no escopo de tela. `x_abertas.txt:1663`, `app/docs/BACKLOG.md:2930`, `bin/mao_unica.py:199` |
| **O127** | O flip recebe todas as pausas e monta os marcos usando só a primeira. `app/ponto/services/flip_auto.py:211`, `app/ponto/services/flip_auto.py:228` | Um modelo com segunda pausa no censo, `te548`, com caso `col221`. `x_abertas.txt:1394`, `x_abertas.txt:1409` | **Cura no leitor.** Consumir as pausas da autoridade e medir o DIFF de tipos de batida. O124 consta como pousada e o leitor de pausas já existe. `app/ponto/services/veredito_celula.py:23`, `app/docs/BACKLOG.md:1393`, `app/docs/BACKLOG.md:1402` | `app/ponto/services/flip_auto.py` e testes do flip. Cruzamento [nao verificado]. Lei dada. **Única.** `x_abertas.txt:1394`, `bin/mao_unica.py:26` |
| **PAUTA-DIA-EM-ABERTO-USA-O-PACKER** | O comando pode passar um item comprido demais à porta que corta o texto da pauta. `app/pautas/management/commands/pauta_dia_em_aberto.py:46`, `app/pautas/services.py:208` | DP que recebe a pauta de dia em aberto. Volume [nao verificado]. `x_abertas.txt:1828` | **Sim, validação na origem.** O comando pode usar o empacotador que já calcula o limite e acusa o item que excede. `app/pautas/services.py:126` | `app/pautas/management/commands/pauta_dia_em_aberto.py` e teste de texto. Cruzamento [nao verificado]. Lei dada. **Dupla.** `x_abertas.txt:1828`, `app/pautas/tests/test_pauta_dia_em_aberto_classe.py:77`, `bin/mao_unica.py:199` |

O risco de arquivo em comum muda a ordem de algumas obras de alto valor. **PREVISTO-ZERADO-SEM-GUARDA** e o primeiro achado da **O238** seguem no `update` de todas as competências do colaborador, em área da **FOLHA-ONLINE**. O segundo achado da O238 também segue vivo, com PK de colaborador em evento rotulado `FechamentoMensal`. **O293** ainda grava a soma mista no snapshot, em arquivo da **ATOMICIDADE**. **O39** ainda precisa de motivo obrigatório e tem interseção documentada com **SAIDA-NOTURNA** na validação. `app/ponto/services/fechamento.py:1953`, `app/ponto/portas/regen_exportada.py:293`, `app/folha/porta_export.py:817`, `app/ponto/views.py:1458`, `app/docs/BACKLOG.md:2596`, `app/docs/BACKLOG.md:2604`, `app/docs/BACKLOG.md:2659`

**ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** continua vivo. O admin protege somente o regime e o portão ainda pede decisão sobre a forma do bloqueio. **EMPATES-SEM-VIGENCIA** continua contando aplicações ativas fora do recorte do juiz e depende da competência de referência. **MESA-BOTOES-CEGOS-SEM-TRATADOR** ainda oferece dois POSTs ausentes da lista de ações, com o desenho da cura pendente. **PAR-NAO-ADJACENTE** ainda exige adjacência e tem de atender ao corte do par aninhado. `app/colaboradores/admin.py:19`, `app/docs/BACKLOG.md:1370`, `app/core/services/aplicacao_convencao.py:59`, `app/core/regua_cct.py:259`, `app/docs/BACKLOG.md:1796`, `app/templates/chamados/partials/modal_fio.html:193`, `app/chamados/services/fio.py:816`, `x_abertas.txt:2154`, `app/escala/utils.py:476`, `x_abertas.txt:1364`

## Lista fechada de baixas sustentadas pelo código

| Obra | Código que resolveu o defeito |
|---|---|
| **O6**, **O22** | Há porta humana de retratação com motivo e trilha. A reversão de ausência exige motivo e reabre pela porta. `app/ponto/urls.py:62`, `app/ponto/services/retratar_humano.py:162`, `app/ponto/services/ausencia.py:1275` |
| **O13**, **O14** | Tela e app usam o mapa do dia da batida. `app/ponto/services/espelho.py:469`, `app/api/views.py:1417` |
| **O25**, **O26** | O piso visual vem do cadastro. O wizard 12x36 aceita horário próprio por dia e o modelo o consome. `app/ponto/services/espelho.py:40`, `app/templates/escala/wizard_tipo_escala.html:263`, `app/escala/models.py:335` |
| **O41**, **UI-RESPOSTA-DIZ-O-QUE-E** | O tratamento de geofence retorna ao fio e o relatório fica no modal. A resposta exibe direção e consequência pela fonte comum. `app/templates/chamados/partials/modal_fio.html:536`, `app/templates/chamados/partials/modal_fio.html:556`, `app/chamados/rotulos.py:114` |
| **O62**, **O87** | O juiz diferencia duração cadastrada de DNA sem modo. A validação de escala recusa intervalo fora do turno. `app/ponto/juiz_batida.py:399`, `app/escala/models.py:353`, `app/escala/models.py:655` |
| **O97**, **O101**, **O102** | O teste vazio ganhou casos. A falha da trilha de isenção é registrada. O relógio riscado tem tamanho próprio de 10 px. `app/colaboradores/tests/test_gate_disputa_isento.py:110`, `app/colaboradores/views.py:190`, `app/static/css/hasner-ponto.css:599` |
| **O103**, **O104** | Há porta de regenerar um dia e emissor retroativo de saída ausente. `app/ponto/portas/celula.py:877`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:154` |
| **O108**, **JANELA-DA-AUTORIDADE-PERDE-O-DIA-20** | O espelho alimenta os dias previstos no motor e busca as batidas até a borda da janela de apuração. `app/ponto/services/espelho.py:1152`, `app/ponto/services/espelho.py:1057`, `app/ponto/janelas.py:12` |
| **O115**, **O116**, **O126** | Os três splits foram declarados. A lavratura recebe o mapa do dia da jornada. Os três leitores do flip desempacotam três valores. `app/ponto/calculador/regras.py:508`, `app/ponto/services/dia_pago.py:126`, `app/ponto/services/fechamento.py:1494`, `app/ponto/services/flip_auto.py:211`, `app/ponto/services/flip_auto.py:225`, `app/ponto/services/flip_auto.py:300` |
| **O122 etapa 1**, **O128**, **O154**, **UI-EDITAR-RAIZ** | A lista consome a barra de gestão, a busca usa o nome canônico e a raiz ganhou edição com retorno válido após copiar. `app/templates/escala/tipos_lista.html:21`, `app/templates/escala/tipos_lista.html:58`, `app/escala/views.py:224`, `app/escala/views.py:152` |
| **O137-ESTA-EXPORTADA-K6**, **O257** | O passivo consulta a autoridade de entrega. `gerar_celulas` consulta a autoridade de lavra que combina TXT vigente e holerite publicado. `app/chamados/services/passivo_validado.py:142`, `app/ponto/management/commands/gerar_celulas.py:175`, `app/folha/export.py:723` |
| **O140-FURO-COMPOSTO**, **FURO-APURADO-FALSO-EM-20378-LINHAS** | A apuração composta já soma as datas e os totalizadores de falta. A reparação do passivo fica [nao verificado]. `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:423` |
| **O142**, **O149** | O pareador julga o histórico antes de recortar a apresentação. Cadastro x Realidade já lista vínculos com vigência impossível. `app/ponto/turnos.py:1864`, `app/ponto/turnos.py:3233`, `app/escala/services/cadastro_realidade.py:340` |
| **O167**, **O198**, **O200** | Os quatro cadastros usam admin somente leitura. A porta veta falta em dia sem jornada. O pino usa o classificador com precisão e raio. `app/colaboradores/admin.py:33`, `app/colaboradores/admin.py:48`, `app/escala/admin.py:19`, `app/ponto/admin.py:38`, `app/ponto/services/ausencia.py:524`, `app/ponto/precedencia.py:536`, `app/colaboradores/views.py:2583` |
| **O169**, **O222**, **O227** | O cluster fecha pela premissa do próprio dia. O cartório relê o fio após a emissão no mesmo ato. O fechamento em leitura responde pelo gravado. `app/ponto/services/cluster_espurio.py:76`, `app/ponto/services/cartorio.py:1199`, `app/ponto/services/fechamento.py:747`, `app/ponto/services/fechamento.py:766` |
| **O247**, **O260**, **O276** | Há universo de batidas sem janela com chamadores migrados e selo. As duas bordas de `com_dias` devolvem tupla. A saída do par aplica o teto da jornada. `app/ponto/turnos.py:3001`, `app/ponto/utils_turno_orfao.py:28`, `app/ponto/management/commands/reconciliar_fantasmas.py:93`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:194`, `app/folha/export.py:1336`, `app/folha/export.py:1393`, `app/ponto/turnos.py:1440` |
| **O288**, **O289**, **O290**, **O292** | A 8069 é comparada pelas duas parcelas. A falha de medição ganha motivo e aparece no selo. As falhas próprias e da competência saem separadas. `app/relatorios/cartao_pela_celula.py:261`, `app/folha/porta_export.py:76`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:303`, `app/folha/porta_export.py:798` |
| **O307**, **O309**, **O323** | A tela explica que um pedido concluído gera novo caderno, avisa que empate cai no piso legal e permite gravar a prorrogação do noturno. `app/templates/relatorios/_lote_espelho_progresso.html:72`, `app/templates/core/config/aplicacoes.html:48`, `app/templates/core/config/sindicato_form.html:98`, `app/core/views_config.py:300` |
| **ATALHO-HE-NA-CENTRAL**, **BO-HE-RECUSAR-LOTE-500**, **UI-PILULAS-QUEBRAM-LINHA**, **FERIADO-BOTAO-CORTADO** | O atalho existe, a porta de HE é atômica, as fileiras quebram linha e a ação de feriado fica acima da área rolável. `app/templates/chamados/painel_gestao.html:111`, `app/ponto/portas/he.py:177`, `app/templates/colaboradores/partials/_calendario_grade.html:84`, `app/templates/colaboradores/partials/_calendario_grade.html:97`, `app/templates/colaboradores/partials/_calendario_grade.html:146` |
| **GRADE-ESC-DO-DIA-E1**, **FECHAMENTO-REFERENCIA-POR-POSICAO**, **DECIMO-LEITOR-A-PRACA-SAI-DA-ESCALA-DE-HOJE** | Os três caminhos consultam o vínculo do dia. `app/escala/utils.py:1083`, `app/escala/utils.py:1441`, `app/ponto/services/fechamento.py:133`, `app/core/regua_cct.py:328` |
| **AUTORIDADE-DE-FOTO-AUSENTE**, **SELFIE-RETRO-SEM-ULTIMA-BATIDA**, **GEOFENCE-PERGUNTA-AO-JUIZ** | O retro usa o juiz da selfie e grava o contexto da batida. O receptor casa pela batida de origem. A reconciliação de geofence delega ao classificador. `app/ponto/management/commands/marcar_foto_ausente_retro.py:74`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`, `app/api/foto_recebida.py:38`, `app/ponto/services/geofence.py:431` |
| **VIVA-DELEGA-AO-JUIZ**, **V-FASE-DONO-AS-OF**, **CELULA-CONCORDE-NO-MEIO-DO-TURNO** | A property delega ao C6. O oráculo lê a lavra que cobriu o dia. O estado em curso entra na impressão e o encerramento faz o carimbo vencer. `app/chamados/models.py:4108`, `app/ponto/management/commands/e6_oraculo.py:174`, `app/escala/services/fase_12x36.py:151`, `app/ponto/services/cartorio.py:533`, `app/ponto/services/cartorio.py:1630` |
| **R1-F-ECO-FLUSH-SEM-TETO**, **EMPRESA-ID-ISDIGIT** | O eco de flush tem teto de 14 h entre eventos. O relatório de furos exige decimal ASCII antes de converter o ID. `app/ponto/turnos.py:351`, `app/ponto/turnos.py:377`, `app/relatorios/views.py:1592` |
| **H12-DEMISSAO-NA-JANELA**, **H06-FALTA-PELA-GRADE** | A rescisão usa o fim da competência. A materialização deixou de passar 720 e a falta aprovada deriva os minutos da grade. `app/folha/export.py:973`, `app/chamados/services/materializacao.py:1143`, `app/ponto/models.py:890` |

**Baixas parciais.** A guarda da **O168** já vale no evento e o cron ainda tem `--executar`. A **O114** já congela a segunda pausa e ainda há leitura do template vivo na triagem. O **BUG-RETRATO-VELHO-NA-TELA** ganhou aviso de frescor e a invalidação por evento segue na fila. A **REABERTURA-RECUSADA-DEDUP** pode baixar **por cancelamento** do aval, com o defeito ainda presente nas duas recusas. `app/ponto/services/cartorio.py:1341`, `app/config/crons.py:649`, `app/ponto/management/commands/gerar_celulas.py:101`, `app/ponto/services/triagem_batida.py:155`, `app/templates/folha/_retrato_barra.html:22`, `x_abertas.txt:1688`, `x_abertas.txt:1367`, `app/chamados/models.py:1461`

A conferência individual das demais linhas do anexo ficou [nao verificado].

## 13/12 03:19 · sessao 9fa109c61ba7 · - · - · origem=Ronald (tmux)

A candidata mais clara da faixa é **TELA-VOLTA-AO-CONTEXTO**. A regularização do admin grava e volta ao painel fixo. A porta compartilhada já valida o destino e preserva colaborador, período, filtros e posição. O alcance e os arquivos em comum com obras em voo seguem [nao verificado]. Anexo `x_abertas.txt:2875`, `app/colaboradores/views.py:3091–3098`, `app/core/respostas.py:80–112,166–170`.

**Fechos com prova no código**

- **CURA-DE-FASE** converte a virada ISO antes de chamar o juiz. `x_abertas.txt:2903`, `app/ponto/management/commands/censo_fase_12x36.py:414–418`.
- **CURA-DE-FASE-NO-OP-APOS-FALHA** executa a regeneração retroativa no atomic do vínculo. O teste do comando simula falha depois da reescrita, verifica a reversão, aplica novamente e verifica o `NO_OP` na terceira corrida. `x_abertas.txt:2907`, `app/colaboradores/services/vinculo.py:170–176,327–332`, `app/escala/tests/test_cura_de_fase_virada_data.py:195–216`.
- **FOLGA-ALCANCA-O-DIA** compara antes e depois e confirma antes de usar a mesma porta para lançar ou alterar, com tratamento da competência entregue. `x_abertas.txt:2860`, `app/escala/views_plano_folgas.py:144–174`, `app/escala/folgas.py:741–770,831–849`.
- **ESPELHO-HE-ROTULO-LE-A-DECISAO** mostra o estado da decisão na tela e no PDF. `x_abertas.txt:2861`, `app/ponto/services/espelho.py:935–944`, `app/templates/ponto/espelho.html:202`, `app/relatorios/pdf_espelho.py:628–642`.
- **REVERTER-DIA-SEM-RECALCULO** chama o mesmo fluxo de julgamento e agendamento de recálculo. `x_abertas.txt:2749`, `app/ponto/portas/celula.py:554–557,968–984`.
- **O169-V5-GRAVAR-ESTADO-SEM-TRILHA** grava `estado_chamado` no atomic, antes do save. `x_abertas.txt:2736`, `app/chamados/models.py:287–313`.
- **O169-CRONS-MD-ALARME** registra `--alarme` na documentação e na configuração. `x_abertas.txt:2735`, `app/docs/CRONS.md:49`, `app/config/crons.py:648`.
- **BATIDA-DEDUP-RETRATADA** exclui retratadas da busca por janela nas três cascas. A reapresentação por chave exata continua no escritor. `x_abertas.txt:2696`, `app/api/views.py:533–537`, `app/api/views_core.py:517–521`, `app/ponto/services/triagem_batida.py:663–665`, `app/ponto/turnos.py:3023–3026`, `app/ponto/registro_batida.py:195–201`.
- **PLANTIO-DIA-CIVIL-VIZINHO** migrou os dois leitores citados para o histórico do turno. `x_abertas.txt:2766`, `app/chamados/juizes.py:51–56,205–215`, `app/ponto/turnos.py:3066–3070`.

**Outros candidatos e portões**

- **BO-ROTULO-REABRIR-RECUSADO** segue oferecendo Reabrir no detalhe local quando o juiz recusa a transição para gestor sem admin TI. Cabe filtrar a opção com o juiz existente. O seletor morto do GLPI é outro caso e exige aval próprio. `x_abertas.txt:2699–2700`, `app/templates/chamados/detalhe_local.html:394`, `app/chamados/catalogo/motor.py:102,153–155`, `app/chamados/services/acoes_chamado.py:298–301,322–331`.
- **E4A2-JANELA-POR-EMPRESA** mede com o calendário global apesar de o juiz aceitar empresa. Cabe correção no comando, com abrangência [nao verificado]. `x_abertas.txt:2741`, `app/chamados/management/commands/disparar_perguntas_competencia.py:90–106,147–154`, `app/ponto/janelas.py:72–75`.
- **CURA-DE-FASE-REVERSAO-POR-MINUTO** nomeia a reversão pelo minuto e abre em modo de sobrescrita antes do `NO_OP`. Cabe nome exclusivo no comando, alcance [nao verificado]. `x_abertas.txt:2909`, `app/ponto/management/commands/censo_fase_12x36.py:398–403,418–423`.
- **AVISO-ABONO-EM-DIA-TRABALHADO** ainda falta no retorno da porta que lança ausência. O anexo cita 21 dias no caso medido e condiciona a vez ao pouso da ACORDA fatia 2. `x_abertas.txt:2884–2885`, `app/ponto/views.py:2631–2638,2665–2687`.
- **RAIZ-DA-DISPUTA-REAGE-A-REGEN** mantém a lacuna para intervalo. O emissor aceita motivo datado e o consumidor de nova lavra exclui intervalo. A sonda registra 66 abertas, 26 da competência 11, e só registro. `x_abertas.txt:2880`, `app/chamados/services/disputa_emissao.py:404–419`, `app/chamados/reconciliador.py:1240–1254`.
- **FERIADO-12X36-PASSADA-POR-DIA** passa um período por vez e espera PAR e aval próprio. `x_abertas.txt:2911`, `app/ponto/motor_calculo_v2.py:3121–3124`, `app/ponto/tests/test_o280_bateria_da_lei.py:6222–6229,6256–6262`.

## 13/12 03:19 · sessao c4151331eb72 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: vermelho | proximo: Code e Opus verificarem a suite e os REDs | onde: bin/tests/test_esmeril_celula_censo.sh:38

Os três esmeris copiam por conteúdo os arquivos enumerados por `producao()`, recusam um nome de plantio já ocupado e exigem o delta exato e os nomes plantados no censo da mesma cópia. Em ambas as permissões, Célula mordeu `7→8`, Chamado `2→3` sítios e `2→4` escritores, e Turno `5→7` sítios e `12→13` literais. `bin/esmeril_comum.py:29` · `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_chamado_censo.sh:112` · `bin/tests/test_esmeril_turno_censo.sh:134`

### Prova pareada

Usei cópias de `git archive` com os caminhos protegidos excluídos. O `bwrap` teve a criação do namespace recusada, então apliquei `chmod -R a-w`. Cada execução usou o teto de 300 s da bateria. `bin/suite_impacto_host.sh:13` · `bin/suite_impacto_host.sh:47`

| Selo | RED observado na base `07659dc8`, somente leitura | `rc` novo, somente leitura / gravável |
|---|---|---|
| C16 | `Permission denied` no `mktemp` de `bin/selo-c16.*`. `07659dc8:bin/tests/test_suite_pista_c16.sh:5` | `0 / 0` |
| Pouso | `Permission denied` no `mktemp` de `bin/selo-pouso.*`. `07659dc8:bin/tests/test_suite_pouso_na_pista.sh:5` | `0 / 0` |
| Célula | `Permission denied` no plantio, depois de mostrar a dívida `6→7`. `07659dc8:bin/tests/test_esmeril_celula_censo.sh:48` | `1 / 1`, com `MORDE` |
| Chamado | `Permission denied` no plantio, depois de mostrar `0→2` sem dono e `0→2` escritores fora da porta. `07659dc8:bin/tests/test_esmeril_chamado_censo.sh:60` | `1 / 1`, com `MORDE` |
| Turno | `Permission denied` nas duas escritas do plantio, depois de mostrar a dívida `3→5`. `07659dc8:bin/tests/test_esmeril_turno_censo.sh:83` · `07659dc8:bin/tests/test_esmeril_turno_censo.sh:91` | `1 / 1`, com `MORDE` |
| Espera | Na cópia de prova, contou `8` com o código plantado e `7` só com o comentário, ante `1` e `0` esperados. `07659dc8:bin/tests/test_selo_espera_processo_morde.sh:19` · `bin/selo_espera_por_processo.sh:42` | `0 / 0` |

### Mutantes

- **D1.** O nome reservado apontou por link absoluto para um arquivo externo. A l6 emitiu `MORDE` nos três esmeris. O `-h` de `tar -chf` seguiu o link durante a cópia e os destinos externos ficaram intactos. Os três selos novos recusaram a colisão e nomearam o arquivo. `faf91839:bin/tests/test_esmeril_celula_censo.sh:64` · `bin/tests/test_esmeril_celula_censo.sh:75` · `bin/tests/test_esmeril_chamado_censo.sh:86` · `bin/tests/test_esmeril_turno_censo.sh:107`
- **D2.** Com o único consumidor de `_dia_encerrado_puro` em `app/media/consumidor.py`, a l6 aceitou `6→8`. O selo novo mediu `6→7`. Ao reintroduzir a poda de `media/`, ele falhou antes do plantio com `raiz=6, copia=7`. `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_celula_censo.sh:81`
- **D3.** Troquei `if _EXTRA:` por `if False:` no instrumento da prova de Célula, mantendo o consumidor em `media/`. A l6 saiu `0` com `MORDE (6→7)`. O novo saiu `1` com `esperava exatamente 7, veio '6'`. `bin/esmeril_celula_censo.py:99` · `bin/tests/test_esmeril_celula_censo.sh:95`
- **D5.** Voltei a preparar o `suite.sh` positivo pelo `sed` de `prepara`. A l6 saiu `0`. O `cmp` do próprio selo novo saiu `1` com `FALHA copia_positiva`. `bin/tests/test_suite_pista_c16.sh:163` · `bin/tests/test_suite_pista_c16.sh:301`

### Dívida da raiz real

- **Célula e Turno** listam `_dia_encerrado_puro`, `contador_pk_multipla_reivindicacao`, `sequencia_relogio_x_jornada`, `pausas_de_celulas` e `calibrar_ancora_se_aplicavel`. Célula também lista `com_dia_sem_celula` e `fila_de_orfas`. `app/ponto/turnos.py:2078` · `app/ponto/turnos.py:1882` · `app/ponto/turnos.py:2475` · `app/escala/utils.py:112` · `app/escala/utils.py:210` · `app/chamados/services/celula_carimbada.py:115` · `app/escala/services/regeneracao.py:158`
- **Chamado** lista `irma_da_validacao` e `pais_segurados_pela_conversa` sem dono, além da troca de estado em memória e da restauração no `finally` de `_vivas_entre`. `app/chamados/services/validacao.py:210` · `app/chamados/juizes.py:2830` · `app/chamados/models.py:383` · `app/chamados/models.py:398`

O `git status` da raiz de prova foi idêntico antes e depois das duas rodadas. Na cópia de trabalho, o status antes e depois mostrou as mesmas quatro linhas `M`, com zero diretórios de prova restantes. `bash -n` e `git diff --check` passaram. `bin/tests/test_esmeril_celula_censo.sh:65` · `bin/tests/test_esmeril_chamado_censo.sh:76` · `bin/tests/test_esmeril_turno_censo.sh:97` · `bin/tests/test_suite_pista_c16.sh:301`

_2743 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
