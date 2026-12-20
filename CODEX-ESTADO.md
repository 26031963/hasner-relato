# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 06:00** · publicado em **20/12/2026 06:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 06:00 · sessao c32f27446468 · A4-PUSH-FILA-DO-VERIF-PB2 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e fechar os RED da PWA antes do construtor | onde: app/ponto/views.py:2695-2701, CLAUDE.md:233-238

**OBRA A4-PUSH-FILA-DO-VERIF-PB2 — Dossiê de leitura** [nao verificado]

Hash informado: `464118b3a9b25803794a14d77755f54f929984c6`. A cópia está sem metadados Git, portanto a identidade do HEAD por conferência independente está [nao verificado].

## 1. Mapa das portas e disparos

A autoridade de nascimento da ausência é `criar_ausencia`. A abertura do atendimento persistente ao DP é `abrir_chamado_ausencia_colab`. Esta última tem dois chamadores diretos de produção, a PWA e a API. (`app/ponto/views.py:2685-2696`, `app/api/views.py:1791-1827`, `app/ponto/services/ausencia.py:942-990`)

### Disparos da família de ausência

| Emissor | Condição | Título | Corpo | Link |
|---|---|---|---|---|
| Serviço `abrir_chamado_ausencia_colab` | Chamado efetivamente criado | `TIPO - [SEM DOCUMENTO -] NOME - PERÍODO`, com prefixo `CONFERIR TIPO` quando pertinente | `ESPERA` do estado real, com inicial maiúscula e ponto. Para estado legado, `get_status_display()` | `/ponto/ausencias/?registro=<id>` |
| View PWA `submeter_ausencia` | Chegou normalmente ao retorno do serviço de abertura | `Nova ausência — NOME` | Rótulo vigente do tipo e intervalo de datas | `/ponto/ausencias/` |

Fontes dos dois disparos e da condição adicional do título: `app/ponto/services/ausencia.py:904-918,953-989`, `app/ponto/views.py:2695-2701`.

**Deduplicação.** O serviço usa a chave colaborador + módulo `ausencia_colab` + `contexto_json.ausencia_id`. O gate serializa a consulta e o nascimento sob trava do colaborador. Chamado existente retorna `criado=False`, inclusive quando renasce. A view PWA dispara independentemente desse resultado. (`app/ponto/services/ausencia.py:965-989`, `app/chamados/models.py:998-1024`, `app/ponto/views.py:2695-2701`)

**Destinatários.** Ambos chamam o mesmo `push_dp`. Recebem os usuários dos grupos `dp_rh`, `admin_ti` e dos setores ativos com competência `dp`, sem filtro de empresa. A seleção deduplica usuários, e o envio percorre as subscriptions ativas do colaborador vinculado a cada usuário. Não há deduplicação entre duas chamadas de `push_dp`. (`app/chamados/push_utils.py:12-86`)

O número abaixo é de invocações de `push_dp`. O número de notificações entregues ou vistas em produção está [nao verificado]. [nao verificado]

### PWA — `/ponto/ausencias/submeter/`

`app/ponto/urls.py:66`, `app/ponto/views.py:2615-2623`.

| Caso | Pushes atuais | Resultado | [nao verificado]
|---|---:|---|
| Nova ausência, chamado criado | **2** | Serviço e view |
| Reenvio com ausência não rejeitada sobreposta | 0 | Veto anterior à abertura |
| Reenvio de rejeitada, sem chamado anterior, chamado criado | **2** | Mesma ausência reaberta, novo chamado |
| Reenvio de rejeitada, chamado anterior vivo | **1** | View |
| Reenvio de rejeitada, chamado encerrado apto a renascer | **1** | Gate renasce o chamado; view avisa |
| Chamado encerrado cuja reabertura é recusada | **1** | View |
| Abertura retorna `None, False` | **1** | View, sem chamado criado |
| Abertura levanta exceção antes do push | 0 | Resposta de erro | [nao verificado]

Fontes: `app/ponto/views.py:2673-2708`, `app/ponto/turnos.py:2941-2989`, `app/ponto/services/ausencia.py:515-575,1527-1558`, `app/chamados/models.py:998-1024,1105-1126`.

### API do aplicativo — `/api/ausencias/`

`app/api/urls.py:82`, `app/api/views.py:1655-1666`.

| Caso | Pushes atuais | Resultado | [nao verificado]
|---|---:|---|
| Nova ausência, chamado criado | **1** | Serviço |
| Reenvio do mesmo fato vivo | 0 | `ja_recebido`, mesmo ID |
| Reenvio do mesmo fato com anexo faltante | 0 | Anexa na linha existente |
| Reenvio de rejeitada | **0** | Ausência reaberta, retorno antecipado `ja_recebido` |
| Reenvio de rejeitada cujo chamado estava encerrado | **0** | O gate do chamado sequer é consultado |
| Nova ausência, abertura retorna `None, False` | 0 | API responde `ok` |
| Abertura levanta exceção antes do push | 0 | Exceção propaga | [nao verificado]

Fontes: `app/api/views.py:1791-1828`, `app/ponto/services/ausencia.py:515-526,986-990,1192-1216,1527-1558`.

O veto real de sobreposição da API tem aviso ao próprio colaborador, além do HTTP 409. É FCM de recusa, com deduplicação por colaborador/data/motivo/dia. Não integra a contagem de `push_dp`. (`app/api/views.py:1800-1818,1891`, `app/docs/PROMPTS.md:1355`)

### Falha de abertura do chamado

Há distinção entre recusa normal do gate e exceção:

- A recusa de nascimento por desligamento devolve `None, False`. A PWA prossegue para seu push; a API prossegue sem push. Os vetos próprios dos módulos de turno e furo têm outro universo, do qual `ausencia_colab` está fora. (`app/chamados/models.py:1003-1004,1062-1069,1204-1246`, `app/chamados/services/trilha_reabertura.py:8-26`, `app/ponto/services/furos_vetados.py:78-85`)
- A criação da ausência tem seu próprio bloco transacional. Uma exceção posterior na abertura pode deixar a ausência gravada sem atendimento. O reenvio vivo da API retorna `ja_recebido` e o da PWA encontra a sobreposição. (`app/ponto/services/ausencia.py:474-492`, `app/api/views.py:1819-1828`, `app/ponto/views.py:2673-2677,2707-2708`)
- Se a exceção ocorrer dentro do próprio `push_dp` do serviço, houve uma tentativa e o disparo subsequente da PWA fica inacessível. Entrega efetiva [nao verificado]. (`app/ponto/services/ausencia.py:986-990`, `app/ponto/views.py:2696-2708`)

### Demais portas censadas

| Porta | Ato | `push_dp` imediato | Fonte | [nao verificado]
|---|---|---:|---|
| Copiloto, confirmação por usuário com `editar_ausencias` | Lançamento aprovado pela porta comum | 0 | `app/core/views_ia.py:983-1013`, `app/ponto/services/checar_ausencia.py:43-48` |
| Tela administrativa de lançamento | Criação pela porta comum | 0 | `app/ponto/views.py:2479-2485,2547-2557,2580-2608` |
| Resposta de disputa, PWA e API | Materialização de falta ou atestado com chamado de origem | 0 | `app/chamados/views.py:1269-1323`, `app/api/views.py:2540-2596`, `app/chamados/services/disputa_emissao.py:1765-1770`, `app/chamados/services/materializacao.py:1098-1134` |
| Entrega posterior de documento pelo app | Anexa, muda estado e atualiza chamado vivo | 0 | `app/api/views.py:3074-3101`, `app/ponto/services/ausencia.py:1192-1216` |
| Anexo pelo DP | Anexa pela mesma autoridade | 0 | `app/ponto/views.py:2146-2168` |
| Regularização de retorno, web/app/CORE | Pode garantir faltas intermediárias | 0 | `app/ponto/services/regularizacao.py:106-140`, `app/ponto/views.py:3365-3404`, `app/api/views.py:2827-2839`, `app/api/views_core.py:1162-1174` |
| `marcar_abandono_provisorio` | Garante falta | 0 | `app/ponto/management/commands/marcar_abandono_provisorio.py:104-114` |
| `fechar_chamados_ausencia` e `reabrir_chamados_ausencia_aberta` | Reconciliação do passivo | 0 | `app/ponto/management/commands/fechar_chamados_ausencia.py:24-44`, `app/ponto/management/commands/reabrir_chamados_ausencia_aberta.py:28-55` |
| `escalonar_documentos_ausencia` | Cobrança ao colaborador e Pauta ao DP após vencimento | 0 | `app/ponto/services/ausencia.py:1354-1481`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:24-30` |

O consumidor do evento de ausência reconcilia cobranças e fecha chamados de ausências decididas. Ele não abre o atendimento inicial ao DP. (`app/ponto/signals.py:289-323`)

Existem ainda portas adjacentes com push próprio. [nao verificado]

- **Declaração de que não trabalhou.** A view registra a declaração no chamado e envia um push, inclusive quando o serviço responde `ja_declarado`. Título `<nome> informou que nao trabalhou`, corpo da resposta do serviço limitado a 80 caracteres, link `/chamados/fio/<id>/`. Não há dedup do push. O ato grava contexto e nota do chamado. (`app/chamados/views.py:1100-1118`, `app/chamados/services/declaracao_texto.py:190-214`)
- **Abertura manual de solicitação web.** Pode usar o módulo `ausencia_colab` sem criar uma `Ausencia`. Um push ao DP se a área não for supervisão e o chamado nascer. Título `Novo chamado — <nome>`, corpo do assunto limitado a 80 caracteres, link `/chamados/`. A criação não tem dedup por ausência. (`app/chamados/views.py:147-215`, `app/chamados/services/abertura.py:19-88`, `app/chamados/rotulos.py:26-33`, `app/chamados/models.py:1157-1201`)
- **Solicitação genérica do app.** Cria chamado `app_colaborador`. Um push da view se destinado ao DP, com título `Nova solicitação — <nome>`, assunto integral e link `/chamados/local/<id>/painel/`. Recusa do nascimento resulta em zero push. (`app/api/views.py:2090-2120`)
- **SLA posterior.** `alertar_chamados_sla` pode enviar um push por chamado de ausência elegível, com título `⚠️ SLA estourado — <nome>`, corpo identificando chamado e horas sem resposta, link `/chamados/`. Deduplica pela nota de SLA já emitida, aplica corte do passivo e limita a 20 por execução. É um alerta posterior condicionado ao estado do chamado. (`app/chamados/management/commands/alertar_chamados_sla.py:22-53`, `app/chamados/services/sla.py:13-53`, `app/config/crons.py:433`)

## 2. Quando o push da view é o único [nao verificado]

**A retirada incondicional de `app/ponto/views.py:2697-2701` perderia avisos hoje existentes.**

Na PWA, isso ocorre quando o serviço encontra chamado anterior, quando o chamado renasce retornando `criado=False` e quando a abertura retorna `None, False`. O push da view é o único nos três casos. (`app/chamados/models.py:1003-1024`, `app/ponto/services/ausencia.py:986-990`, `app/ponto/views.py:2695-2701`)

A declaração de não trabalho e a solicitação genérica da API também têm o disparo único nas respectivas views. São outros atos, com contratos próprios. (`app/chamados/views.py:1112-1113`, `app/api/views.py:2116-2120`)

Consequentemente, o item 4 da triagem está confirmado para nascimento do chamado. A retirada simples sugerida no anexo x_2 não cobre os demais ramos. (`app/ponto/views.py:2695-2701`, `app/ponto/services/ausencia.py:986-990`)

## 3. Censo fechado dos textos de espera

### Autoridade e leitores

`ESPERA` contém os dois textos curtos que distinguem a próxima ação:

- `aguardando_documento` → `aguardando documento`.
- `aguardando_decisao` → `aguardando decisao do DP`.

A finalidade declarada é o encurtamento da apresentação do estado. (`app/ponto/services/dia_decidido.py:144-149`)

Há **três sítios de leitura direta** encontrados no código de produção:

| Leitor | Uso |
|---|---|
| `app/ponto/services/dia_decidido.py:475-479` | Palavra de um dia com ausência pendente |
| `app/ponto/services/dia_decidido.py:668-674` | Rótulo do lançamento na linha do tempo |
| `app/ponto/services/ausencia.py:953,986-989` | Corpo do push do chamado |

Os principais consumidores transitivos são:

- Espelho e API do espelho, por `aplicar_palavra_do_dia`. (`app/ponto/services/espelho.py:301-334,1388`, `app/api/views.py:1354-1374,1499,1567`)
- PDF do espelho e apresentação da posição rescisória. (`app/relatorios/pdf_espelho.py:641`, `app/folha/services/rescisao.py:98-104`, `app/templates/folha/_rescisao_posicao.html:55`)
- Histórico no drawer da ausência. (`app/ponto/views.py:2016-2037`, `app/templates/ponto/partials/painel_ausencia.html:198,228`)
- Lote de atestados. (`app/ponto/services/atestados_lote.py:53-64,128`, `app/templates/relatorios/atestados_lote.html:79,94`)

Existe também a apresentação longa de `Ausencia.STATUS_CHOICES`, cujos rótulos atuais distinguem corretamente os dois donos da espera. Ela é lida por `get_status_display` e tem contrato explícito nos selos das duas cascas. (`app/ponto/models.py:706-709`, `app/api/views.py:1846`, `app/templates/ponto/espelho.html:206`, `app/templates/ponto/partials/painel_ausencia.html:24,112`, `app/templates/ponto/partials/painel_justificativa.html:43`, `app/templates/ponto/partials/painel_fechamento.html:56`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:88-121`)

### Escritores manuais

| Sítio | Texto | Mesma pergunta de `ESPERA`? |
|---|---|---|
| `app/ponto/views.py:2704-2706` | `Falta o documento: envie ate...` ou `aguardando aprovacao do DP` | **Sim**, acrescida de recibo e prazo |
| `app/ponto/views.py:2741-2744` | `o colaborador (falta o anexo)` ou `o DP (o anexo ja esta la)` | **Sim**, acrescida de afirmação sobre anexo |
| `app/chamados/services/materializacao.py:1087-1095` | `Aguarda aprovacao do DP.` | **Sim** |
| `app/templates/ponto/partials/painel_ausencia.html:319-341` | `Aguardando o documento` | **Sim** |
| `app/templates/ponto/ausencias.html:179-182` | `Pendente` | Não. Agrupa estados abertos |
| `app/templates/ponto/partials/painel_ausencia.html:257` | Contagem de aguardando | Não. Resume um conjunto |
| `app/ponto/views.py:2697-2701` | `Nova ausência` e tipo/período | Não. Anuncia o recebimento |
| `app/ponto/services/ausencia.py:1430-1440` | Cobrança de documento com prazo | Não. Instrui uma ação |
| `app/ponto/services/ausencia.py:1465-1479` | Decisão do DP após o vencimento | Não. É uma Pauta que pede providência |
| `app/ponto/services/vigia_ausencia.py:222-232` | Idade e quantidade da fila | Não. Mede o estoque |
| `app/ponto/models.py:589` | Orientação sobre pedido sem comprovante | Não. Descreve a regra de entrada |

### Divergências confirmadas

**Reversão de rejeição.** O estado inicial pode ser `aguardando_decisao` mesmo sem documento, quando o tipo dispensa comprovante. Logo, a frase `o anexo ja esta la` pode afirmar um fato inexistente. (`app/ponto/services/ausencia.py:1099-1105,1543`, `app/ponto/views.py:2741-2744`)

**Materialização.** A frase é gravada na descrição da **Ausencia** vinculada à disputa. A declaração de atestado pode nascer esperando documento, apesar da descrição afirmar espera pela aprovação. A descrição permanece disponível para reapresentação pela API e pelo drawer. (`app/chamados/services/materializacao.py:1064-1095`, `app/chamados/models.py:4676-4679`, `app/api/views.py:1847`, `app/templates/ponto/partials/painel_ausencia.html:56-57,203`)

**Confirmação PWA.** O ramo que informa a dívida documental exige também prazo preenchido. Um registro em `aguardando_documento` sem prazo cai na frase de espera do DP. A existência de ficha produtiva que percorra essa borda está [nao verificado]. (`app/ponto/views.py:2704-2706`)

**Histórico.** O link navega na aba corrente, o formulário integra o painel e a página de histórico volta à lista. A estrutura apontada pelo anexo existe. Perda efetivamente observada em navegador [nao verificado]. (`app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`)

leitores: app/ponto/services/dia_decidido.py:479,674; app/ponto/services/ausencia.py:987; app/ponto/services/espelho.py:329-334,1388; app/api/views.py:1373,1499,1567,1846-1847; app/relatorios/pdf_espelho.py:641; app/ponto/views.py:2016-2037; app/ponto/services/atestados_lote.py:53-64; app/templates/ponto/partials/painel_ausencia.html:24,112,198,203,228; app/templates/ponto/espelho.html:206; app/templates/ponto/partials/painel_justificativa.html:43; app/templates/ponto/partials/painel_fechamento.html:56; app/templates/relatorios/atestados_lote.html:79-94.

escritores: app/ponto/services/dia_decidido.py:146-149 (ESPERA); app/ponto/models.py:706-709 (rótulos longos); app/ponto/views.py:2704-2706,2741-2744 (manuais); app/chamados/services/materializacao.py:1094-1095 (manual persistido); app/templates/ponto/partials/painel_ausencia.html:341 (manual); app/templates/ponto/ausencias.html:179-182 (agregado); app/ponto/services/ausencia.py:1430-1440,1465-1479 (cobrança e Pauta).

## 4. Leis herdadas

| Lei | Aplicação nesta obra |
|---|---|
| L-001 | Cura no emissor e na autoridade de origem. `app/docs/LEIS.md:59` |
| L-002 | A mesma pergunta deve consultar a mesma autoridade. `app/docs/LEIS.md:60` |
| L-003 | Medição pela função real. `app/docs/LEIS.md:61` |
| L-007 | Escritor único de estado com trilha. `app/docs/LEIS.md:65` |
| L-070 | Selo com caso que morde a derivação paralela. `app/docs/LEIS.md:99` |
| L-099 | Defeito estrutural separado de problemas de dado. `app/docs/LEIS.md:124` |
| L-110 | Referência do teste conforme a regra. `app/docs/LEIS.md:138` |
| L-117 | Lei existente antes de corte novo. `app/docs/LEIS.md:140` |
| L-123 | Identificar o padrão realizado pela cura. `app/docs/LEIS.md:146` |

**CORTES e registros do aval:**

- `RESPOSTAS-COERENCIA-1.1` determina a recepção da ausência sem comprovante no estado correspondente à dívida documental. (`app/docs/CORTES.md:589`)
- `AUSENCIAS-DRAWER-E-LOTE` define o molde, a linha do tempo e a apresentação pela palavra da autoridade. (`app/docs/CORTES.md:420`)
- `A4-ESPELHO-ESCOPO-2511` limita a cura da frase à distinção dos dois estados, preservando a regra do dia. `A4-FILA-TEXTO-2511` registra uma fonte para o rótulo ESPERA. (`app/docs/PROMPTS.md:2954,2993`)
- A reversão conserva identidade, motivo e trilha. (`app/docs/PROMPTS.md:50`, `app/ponto/services/ausencia.py:1527-1558`)
- O contrato do reenvio vivo exige `ja_recebido`, mesmo ID e possibilidade de completar o anexo. (`app/docs/PROMPTS.md:1355`)
- O dedup vigente distingue chamado vivo e encerrado com premissa restabelecida. (`app/docs/CORTES.md:504`, `app/chamados/models.py:1007-1024`)

**CLAUDE.md.** Origem, testemunha leitora, RED antes da cura, escritor único e medição na fonte regem a intervenção. A entrada exige defeito demonstrado, alcance medido e exame da saída simples. (`CLAUDE.md:11-32,175-178,192-200,233-238`)

Quanto à exportada, a L-113 alterou a L-092, mantendo guardas específicas. Os ajustes de aviso e apresentação devem preservar os contratos de estado, cálculo e tranca pertinentes. (`app/docs/LEIS.md:127,160-161`, `app/docs/PROMPTS.md:3714`)

## 5. Contrato de entrada

| Campo | Contrato |
|---|---|
| Fonte | `Ausencia`, transições auditadas em `LogAuditoria`, atendimento identificado por `contexto_json.ausencia_id` e `dias_da_ausencia`. `app/core/models.py:285-310`, `app/ponto/services/ausencia.py:965-985,1176-1185`, `app/ponto/turnos.py:2922-2938` |
| Unidade funcional | Um ato de submissão, uma ausência e as invocações de `push_dp` que dele decorrem. `app/ponto/views.py:2685-2701`, `app/api/views.py:1791-1828` |
| Unidade de alcance | Colaboradores distintos e pares colaborador/dia distintos, expandindo pelo juiz `dias_da_ausencia`. `app/ponto/turnos.py:2922-2938`, `CLAUDE.md:235-236` |
| Universo | Submissões aceitas pela PWA e API, reaberturas de rejeitadas, reversões e materializações alcançadas pelos textos. `app/ponto/views.py:2615-2706,2730-2744`, `app/api/views.py:1791-1828`, `app/chamados/services/materializacao.py:1064-1095` |
| Exclusões da duplicidade inicial | GET, validações recusadas, lançamento administrativo, cobrança posterior de SLA e escrituras automáticas sem envio inicial. `app/api/views.py:1800-1833`, `app/ponto/views.py:2673-2694`, `app/ponto/services/checar_ausencia.py:43-48`, `app/chamados/management/commands/alertar_chamados_sla.py:22-53` |

### Escala disponível

| Achado | Alcance fornecido |
|---|---|
| Reabertura de rejeitada pela API | Zero reaberturas e zero colaboradores segundo x_2, item 1.1. Conferência produtiva independente [nao verificado] |
| Push duplo PWA | Colaboradores, dias e entregas efetivas [nao verificado] | [nao verificado]
| Reversão com frase errada | Colaboradores e dias [nao verificado] |
| Materialização com espera errada | Colaboradores e dias [nao verificado] |
| Histórico com edição abandonada | Ocorrências e colaboradores [nao verificado] |
| Lacuna do selo | Cinco testes atuais, sem mutação de ESPERA. `app/ponto/tests/test_push_diz_a_espera.py:21-71` |

O BACKLOG registra uma medição anterior de 25 chamados esperando documento em 90 dias, abrangendo 12 pessoas. Aquela medição corresponde à frase do push da obra anterior. O alcance dos pushes duplicados da PWA continua [nao verificado]. (`app/docs/BACKLOG.md:3485`)

**Entrada de obra.** Pelo dado fornecido, o item isolado da API tem alcance zero. Os demais itens 

[truncado em 20000 de 29454 caracteres]

## 20/12 05:58 · sessao 6bbe2368e88a · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: rodar a medida na sombra | onde: app/docs/CORTES.md:744

```python
import datetime as dt
import json
import logging
import signal
import sys
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from unittest.mock import patch


def medir():
    inicio = time.monotonic()
    limite = inicio + 900
    um = dt.timedelta(days=1)
    ano = 2026
    meses = tuple(range(8, 13))
    caso_id = 502
    caso_dia = dt.date(2026, 10, 10)
    caso_ref = 35892
    saida = sys.stdout
    motivo = 'concluido'

    erros = Counter()
    erros_internos = Counter()
    excecoes_motor = Counter()
    falhas_etapa = Counter()

    universo = defaultdict(lambda: {
        'colabs': set(), 'dias': 0, 'batidas': 0,
    })
    mapeados = set()
    grades_lidas = set()
    dias_com_grade = Counter()
    linhas_a = []
    ids = []
    caso = {
        'colaborador_id': caso_id,
        'referencia_id': caso_ref,
    }
    linha_caso = None

    a_finalizada = False
    a_emitida = False
    b_finalizada = False

    plano_b = []
    alvos_b = defaultdict(list)
    tentadas_b = Counter()
    medidas_b = Counter()
    dias_medidos_b = Counter()
    sem_gravado_b = Counter()
    grade_indeterminada_b = Counter()
    rubricas_ausentes_b = Counter()
    rubricas_b = {}
    trabalhadas_b = {}

    FALHA = object()
    NV = '[nao verificado]'

    class Prazo(BaseException):
        pass

    class JuizIndeterminado(Exception):
        pass

    class HipoteseNaoConsumida(Exception):
        pass

    class FechamentoSemResposta(Exception):
        pass

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_internos[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_internos['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(
            json.dumps(
                {'registro': registro, **campos},
                ensure_ascii=False,
                allow_nan=False,
            ),
            file=saida,
            flush=True,
        )

    def parar(*_):
        raise Prazo()

    def contar_erro(exc):
        erros[type(exc).__name__] += 1
        if exc.__cause__ is not None:
            erros[type(exc.__cause__).__name__] += 1

    def ler(etapa, funcao):
        anterior = engolidos()['total']
        logs_antes = sum(erros_internos.values())

        try:
            with transaction.atomic():
                resposta = funcao()
                if (
                    engolidos()['total'] != anterior
                    or sum(erros_internos.values()) != logs_antes
                    or connection.needs_rollback
                ):
                    raise JuizIndeterminado()
            return resposta

        except Exception as exc:
            contar_erro(exc)
            falhas_etapa[etapa] += 1
            return FALHA

        finally:
            delta = engolidos()['total'] - anterior
            registrados = sum(erros_internos.values()) - logs_antes
            if delta > registrados:
                erros_internos['EngolidoSemClasse'] += delta - registrados

    def numero(valor):
        if valor is None:
            return NV
        return int(valor) if isinstance(valor, bool) else valor

    def contagem(rows):
        return {
            'dias': len(rows),
            'colabs': len({r['cid'] for r in rows}),
        }

    estados = (
        'lavrado', 'humano', 'oferecido',
        'entregue', 'fechada', 'trancada', 'protegida',
        'entregue_atual', 'fechada_atual', 'trancada_atual',
        'entregue_historica', 'fechada_historica',
        'trancada_historica', 'vinculo_ausente',
        'empresa_divergente', 'inversao_intocavel',
    )

    def emitir_a():
        for m in meses:
            u = universo[m]
            emitir(
                'A_universo', ano=ano, mes=m,
                colabs=len(u['colabs']),
                dias=u['dias'], batidas=u['batidas'],
                dias_com_grade=dias_com_grade[m],
                dias_sem_grade=u['dias'] - dias_com_grade[m],
            )

            for classe in ('par_em_ordem', 'par_fora_ordem', 'impar'):
                rs = [
                    r for r in linhas_a
                    if r['mes'] == m and r['classe'] == classe
                ]

                placar = {}
                for estado in estados:
                    placar[estado] = contagem([
                        r for r in rs if r.get(estado) is True
                    ])
                    placar[estado + '_indeterminado'] = contagem([
                        r for r in rs if r.get(estado) is None
                    ])

                emitir(
                    'A_folga', ano=ano, mes=m, classe=classe,
                    **contagem(rs),
                    sem_veredito=contagem([
                        r for r in rs if r['lavrado'] is False
                    ]),
                    sem_veredito_humano=contagem([
                        r for r in rs if r['humano'] is False
                    ]),
                    estados=placar,
                )

        universo_total = set().union(
            *(universo[m]['colabs'] for m in meses)
        )
        fora_sem_lavra = [
            r for r in linhas_a
            if r['classe'] == 'par_fora_ordem' and not r['lavrado']
        ]
        fora_sem_humano = [
            r for r in linhas_a
            if r['classe'] == 'par_fora_ordem' and not r['humano']
        ]

        emitir(
            'A_total',
            varredura_finalizada=int(a_finalizada),
            colabs_envelope=len(ids),
            colabs_mapeados=len(mapeados),
            colabs_com_grade=len(grades_lidas),
            colabs_universo=len(universo_total),
            folgas_com_batida=contagem(linhas_a),
            par_fora_sem_veredito=contagem(fora_sem_lavra),
            par_fora_sem_humano=contagem(fora_sem_humano),
        )

        dados_caso = dict(caso)
        if linha_caso is not None:
            dados_caso.update({
                'mes': linha_caso['mes'],
                'batidas': linha_caso['n_batidas'],
                'folga': numero(linha_caso['folga']),
                'par_em_ordem': int(
                    linha_caso['classe'] == 'par_em_ordem'
                ),
                'par_fora_ordem': int(
                    linha_caso['classe'] == 'par_fora_ordem'
                ),
                'impar': int(linha_caso['classe'] == 'impar'),
                **{
                    chave: numero(linha_caso.get(chave))
                    for chave in estados
                },
            })
        else:
            dados_caso['estado_dia'] = NV

        emitir('A_caso', **dados_caso)

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    def competencia(c, dia):
        fim = janela_atual(dia, c.empresa)[1]
        return fim.month, fim.year

    def mapear(cid):
        c = Colaborador.objects.select_related('empresa').get(pk=cid)
        ini = janela_fechamento(8, ano, c.empresa)[0]
        fim = janela_fechamento(12, ano, c.empresa)[1]

        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(cid, [])

        if set(mapa) - {b.pk for b in historico}:
            raise JuizIndeterminado()

        grupos = defaultdict(list)
        for b in historico:
            dia = mapa.get(b.pk)
            if dia is not None:
                mes, a = competencia(c, dia)
                if a == ano and mes in meses:
                    grupos[dia].append(b)

        return c, ini, fim, carga, grupos

    def classificar(c, ini, fim, carga, grupos):
        # Mesma montagem plural da grade, usada pelo calendario.
        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )
        grade = grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )
        itens_grade = grade['dias']
        if len(itens_grade) != (fim - ini).days + 1:
            raise JuizIndeterminado()

        celulas = CelulaDia.objects.filter(
            colaborador=c, data__range=(ini, fim),
        )
        humanas = datas_com_decisao_humana(celulas)
        lavras = dict(celulas.values_list('data', 'veredito'))

        datas = set(grupos)
        if c.pk == caso_id:
            datas.add(caso_dia)

        resultado = []
        golden = None

        for d in sorted(datas):
            bs = sorted(
                grupos.get(d, []),
                key=lambda b: (b.timestamp, b.pk),
            )
            mes, _ = competencia(c, d)
            tipo_dia = itens_grade[(fim - d).days].get('tipo_dia')
            if not tipo_dia:
                raise JuizIndeterminado()

            alteracoes = {
                b.pk: ('E' if i % 2 == 0 else 'S', b.timestamp)
                for i, b in enumerate(bs)
                if b.tipo != ('E' if i % 2 == 0 else 'S')
            }
            if not bs:
                classe = None
            elif len(bs) % 2:
                classe = 'impar'
            elif alteracoes:
                classe = 'par_fora_ordem'
            else:
                classe = 'par_em_ordem'

            r = {
                'cid': c.pk,
                'dia': d,
                'mes': mes,
                'n_batidas': len(bs),
                'classe': classe,
                'folga': tipo_dia == 'folga',
                'lavrado': bool(lavras.get(d)),
                'humano': d in humanas,
                'instantes': tuple(b.timestamp for b in bs),
                'alteracoes': alteracoes if classe == 'par_fora_ordem'
                else {},
                'inversao_intocavel': (
                    any(
                        b.pk in alteracoes
                        and (
                            b.origem in ORIGENS_INTOCAVEIS
                            or b.aprovada_por_id is not None
                        )
                        for b in bs
                    )
                    if classe in ('par_em_ordem', 'par_fora_ordem')
                    else None
                ),
            }

            if bs and r['folga']:
                resultado.append(r)
            if c.pk == caso_id and d == caso_dia:
                golden = r

        return resultado, golden

    def ofertas(c, rows):
        datas = [r['dia'] for r in rows]
        ini, fim = min(datas), max(datas)
        contexto = contexto_calendario(
            c,
            {
                'modo': 'custom',
                'data_ini': ini.isoformat(),
                'data_fim': fim.isoformat(),
                'mes': str(ini.month),
                'ano': str(ini.year),
            },
            agora=agora,
        )
        # Campo carimbado pelo proprio resolver_dia_oferecido.
        return {
            d['data']: d['resolver_dia_oferecido']
            for d in contexto['dias']
        }

    def algum(valores):
        if True in valores:
            return True
        if None in valores:
            return None
        return False

    memo_entregue = {}

    def entregue(eid, m, a):
        k = eid, m, a
        if k not in memo_entregue:
            memo_entregue[k] = competencia_entregue(eid, m, a)
        return memo_entregue[k]

    def guardas(c, r, memo, memo_vinculo):
        dias = {r['dia']}
        dias.update(timezone.localdate(t) for t in r['instantes'])

        def estado_na_empresa(empresa, d):
            f = janela_atual(d, empresa)[1]
            k = empresa.pk, f.month, f.year

            if k not in memo:
                cc = copy(c)
                cc.empresa = empresa

                # F6 recebe uma data desta competencia.
                # O dia civil e o dia do turno sao consultados.
                ts = timezone.make_aware(
                    dt.datetime.combine(d, dt.time(12))
                )
                memo[k] = (
                    entregue(empresa.pk, f.month, f.year),
                    bool(competencia_fechada(cc, ts, data_turno=d)),
                    bool(dia_da_pergunta_trancado(
                        colaborador=cc, dia=d,
                    )),
                )
            return memo[k]

        atuais = []
        historicas = []
        ausente = False
        divergente = False

        for d in sorted(dias):
            atuais.append(estado_na_empresa(c.empresa, d))

            if d not in memo_vinculo:
                memo_vinculo[d] = vinculo_do_dia_carregado(c.pk, d)

            v = memo_vinculo[d]
            if v is None:
                ausente = True
                historicas.append((None, None, None))
            else:
                empresa_h = v.posto.empresa
                divergente |= empresa_h.pk != c.empresa_id
                historicas.append(estado_na_empresa(empresa_h, d))

        resposta = {
            'vinculo_ausente': ausente,
            'empresa_divergente': divergente,
        }
        for i, nome in enumerate(('entregue', 'fechada', 'trancada')):
            atual = algum([x[i] for x in atuais])
            historica = algum([x[i] for x in historicas])
            resposta[nome + '_atual'] = atual
            resposta[nome + '_historica'] = historica
            resposta[nome] = algum([atual, historica])

        resposta['protegida'] = algum([
            resposta['entregue'],
            resposta['fechada'],
            resposta['trancada'],
        ])
        return resposta

    def verificar_referencia():
        ch = ChamadoColaborador.objects.filter(pk=caso_ref).first()
        if ch is None:
            return {'referencia_chamado_encontrada': 0}
        return {
            'referencia_chamado_encontrada': 1,
            'referencia_chamado_confere': int(
                ch.colaborador_id == caso_id
                and dia_do_fato(ch, fortes=True) == caso_dia
            ),
        }

    def verificar_grade_caso(c):
        bs = list(Batida.objects.filter(
            colaborador=c,
            timestamp__gte=instante(caso_dia),
            timestamp__lt=instante(caso_dia + 2 * um),
        ).order_by('timestamp', 'pk'))

        _, dia = grade_dia(c, bs, caso_dia, agora=agora)
        if not dia.get('tipo_dia'):
            raise JuizIndeterminado()
        return int(dia['tipo_dia'] == 'folga')

    def fase_a():
        nonlocal ids, linha_caso

        # Envelope que contem os cortes possiveis das comps 08..12.
        ini, fim = turnos.janela_com_pad(
            dt.date(ano, 7, 1), dt.date(ano, 12, 31),
        )
        ids = list(
            turnos.batidas_apuraveis(None)
            .filter(
                timestamp__gte=instante(ini),
                timestamp__lt=instante(fim + um),
                timestamp__lte=agora,
            )
            .order_by('colaborador_id')
            .values_list('colaborador_id', flat=True)
            .distinct()
        )

        referencia = ler('A_referencia', verificar_referencia)
        if referencia is not FALHA:
            caso.update(referencia)

        # Prioriza o caso nomeado, inclusive se estiver fora do envelope.
        existe = Colaborador.objects.filter(pk=caso_id).exists()
        caso['colaborador_encontrado'] = int(existe)
        ordem = [cid for cid in ids if cid != caso_id]
        if existe:
            ordem.insert(0, caso_id)

        for cid in ordem:
            leitura = ler('A_mapa', lambda: mapear(cid))
            if leitura is FALHA:
                continue

            c, ini, fim, carga, grupos = leitura
            mapeados.add(cid)

            for d, bs in grupos.items():
                m, _ = competencia(c, d)
                u = universo[m]
                u['colabs'].add(cid)
                u['dias'] += 1
                u['batidas'] += len(bs)

            achados = ler(
                'A_grade',
                lambda: classificar(c, ini, fim, carga, grupos),
            )
            if achados is FALHA:
                continue

            rows, golden = achados
            linhas_a.extend(rows)
            grades_lidas.add(cid)

            for d in grupos:
                m, _ = competencia(c, d)
                dias_com_grade[m] += 1

            consultas = list(rows)
            if golden is not None:
                linha_caso = golden
                if not any(r is golden for r in rows):
                    consultas.append(golden)

                folga_isolada = ler(
                    'A_grade_caso', lambda: verificar_grade_caso(c)
                )
                if folga_isolada is not FALHA:
                    caso['folga_grade_dia'] = folga_isolada

            if not consultas:
                continue

            of = ler('A_oferta', lambda: ofertas(c, consultas))
            if of is not FALHA:
                for r in consultas:
                    r['oferecido'] = of.get(r['dia'])

            memo = {}
            memo_vinculo = {}
            for r in consultas:
                g = ler(
                    'A_guardas',
                    lambda: guardas(c, r, memo, memo_vinculo),
                )
                if g is not FALHA:
                    r.update(g)

    def calcular(cid, m):
        # Observa tambem excecoes na propria funcao que podem
        # terminar nos except internos da montagem da grade.
        def local(frame, evento, arg):
            if evento == 'exception':
                classe = arg[0]
                if not issubclass(
                    classe, (StopIteration, GeneratorExit, Prazo)
                ):
                    excecoes_motor[classe.__name__] += 1
            return local

        def rastrear(frame, evento, arg):
            if (
                evento == 'call'
                and frame.f_code is recalcular_fechamento_mes.__code__
            ):
                frame.f_trace_lines = False
                return local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(rastrear)
            resultado = recalcular_fechamento_mes(
                m, ano,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            ).get(cid)
        finally:
            sys.settrace(anterior)

        if resultado is None:
            raise FechamentoSemResposta()
        return resultado

    def minutos(valor):
        v = Decimal(str(valor)) * Decimal(60)
        if not v.is_finite():
            raise ValueError('valor financeiro invalido')
        return v

    def vetor(fech, mapa_rubricas):
        valores = defaultdict(Decimal)
        faltantes = Counter()

        for evento, horas in eventos_do_fechamento_da_competencia(fech):
            if not horas:
                continue

            rub = mapa_rubricas.get(evento)
            if rub is None:
                faltantes['RubricaSemMapa'] += 1
                continue
            if rub.tipo != 'horas':
                faltantes['RubricaSemUnidadeHoras'] += 1
                continue

            codigo = rub.codigo_fopag
            if not codigo.isascii() or not codigo.isdigit():
                faltantes['RubricaSemCodigoNumerico'] += 1
                continue

            valores[int(codigo)] += minutos(horas)

[truncado em 20000 de 35609 caracteres]

## 20/12 05:57 · sessao b242c7ea0a3b · - · - · origem=Ronald (tmux)

Leis, contrato e selos conferidos por leitura.

- L-001, L-002, L-003, L-007, L-070, L-110, L-117 e L-123 regem origem, autoridade única, medição real, escrita de estado, RED e padrões. `app/docs/LEIS.md:59-65,99,138-140,146`.
- A deduplicação distingue chamado vivo de encerrado, mas ambos retornam `criado=False`. `app/chamados/models.py:1007-1024`. Quantidade adicional de pushes no renascimento não consta dos cortes localizados [nao verificado].
- Reenvio de ausência viva deve responder `ja_recebido`, mantendo a identidade e anexando pela porta. `app/docs/PROMPTS.md:1355`. Isso precisa sobreviver à cura da reabertura.
- Entrada exige medida de colaboradores/dias pelas funções reais, além da pergunta sobre dependência de juiz em unificação. `CLAUDE.md:233-238`, `app/docs/CORTES.md:854-855`. A escala disponível permanece insuficiente para comprovar entrada.
- L-113 prevalece sobre a L-092 fora da guarda específica da competência 09/2026. `app/docs/LEIS.md:160-161`, `app/docs/PROMPTS.md:3714`.
- Padrões pertinentes são fonte única, juiz único, idempotência pela chave do fato e selo pelo significado. `app/docs/GLOSSARIO.md:11-15,30`.
- Selos pertinentes: `app/ponto/tests/test_push_diz_a_espera.py:21-71`, `app/ponto/tests/test_reverter_rejeicao.py:51-109`, `app/chamados/tests/test_declara_falta.py:37-73`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:117-181`, `app/api/tests/test_bo_atestado_409_mudo.py:47-64`, `app/ponto/tests/test_lost_update_ausencia_c5.py:195-239`.

Nenhuma execução de teste. Resultados dinâmicos [nao verificado]. [nao verificado]

## 20/12 05:57 · sessao 472b8cb2a707 · - · - · origem=Ronald (tmux)

- PWA cria ausência e chama dois `push_dp` quando o chamado nasce, um no serviço e um na view. Em reabertura de rejeitada com chamado existente, o serviço retorna `criado=False`, deixando somente o push da view. Se a abertura retorna `None,False`, também sobra apenas aquele push. Se levanta exceção, a view não chega ao segundo disparo. (`app/ponto/views.py:2673-2708`, `app/ponto/services/ausencia.py:942-990,1550-1558`, `app/chamados/models.py:998-1024`)
- API cria com um push, retorna `ja_recebido` sem push tanto no reenvio idempotente quanto na reabertura efetiva, deixando o chamado anterior encerrado. (`app/api/views.py:1791-1828`, `app/ponto/services/ausencia.py:515-526,1550-1558`)
- O gate do chamado recusa nascimento se o colaborador estiver desligado. Os vetos de célula e régua excluem `ausencia_colab`. (`app/chamados/services/trilha_reabertura.py:8-26`, `app/chamados/models.py:1213-1216,1237-1246`, `app/ponto/services/furos_vetados.py:78-85`)
- O único push da view também existe na declaração de não trabalho e na abertura genérica de solicitação do app, caminhos adjacentes que não materializam ausência. (`app/chamados/views.py:1100-1118`, `app/chamados/services/declaracao_texto.py:190-214`, `app/api/views.py:2090-2120`)
- A resposta de disputa materializa faltas aprovadas ou atestados aguardando documento, sem push ao DP nas portas examinadas. Anexos, lançamento administrativo, copiloto e regularização de retorno também não disparam diretamente `push_dp`. (`app/chamados/services/disputa_emissao.py:1765-1770`, `app/chamados/services/materializacao.py:1098-1134,1265-1268`, `app/api/views.py:3074-3101`, `app/ponto/views.py:2146-2168,2547-2557`, `app/ponto/services/checar_ausencia.py:43-48`, `app/ponto/services/regularizacao.py:106-140`)
- O comando de SLA admite um push posterior por chamado elegível, inclusive ausência do colaborador, com deduplicação pela nota, corte do passivo e teto de 20 por execução. (`app/chamados/management/commands/alertar_chamados_sla.py:22-53`, `app/chamados/services/sla.py:13-53`, `app/chamados/catalogo/natureza.py:18-38`)

As referências completas, títulos, corpos, URLs, destinatários e condições foram encaminhados ao agente principal. Contagem de entregas e incidência produtiva [nao verificado]. A cópia não contém `.git`, portanto a identificação independente do HEAD permanece [nao verificado].

## 20/12 05:55 · sessao d78a76aa1733 · - · - · origem=Ronald (tmux)

**Censo ESPERA.** Três consumidores diretos de produção encontrados: `app/ponto/services/dia_decidido.py:479,674` e `app/ponto/services/ausencia.py:987`. O mapa é a apresentação curta da espera (`dia_decidido.py:144-149`).

**Escritas manuais confirmadas:**

- Confirmação do envio PWA, com frase de documento/prazo ou aprovação pelo DP. Responde ao dono da espera e também acusa o recebimento. O ramo de documento exige prazo preenchido. `app/ponto/views.py:2704-2706`.
- Reversão de rejeição afirma que o anexo já existe quando volta ao DP. Tipos dispensados de documento voltam à decisão mesmo sem anexo. Responde à mesma pergunta de ESPERA, acrescida de afirmação documental falsa. `app/ponto/views.py:2741-2744`, `app/ponto/services/ausencia.py:1099-1105,1543`.
- Descrição persistida da ausência materializada afirma “Aguarda aprovacao do DP.” Para ATESTADO, sem anexo, a autoridade determina espera do documento. Responde à mesma pergunta. `app/chamados/services/materializacao.py:1064-1095`, `app/chamados/models.py:4676-4679`, `app/ponto/services/ausencia.py:1099-1105`.
- Rodapé do painel escreve “Aguardando o documento” quando a ausência está aberta e não pode ser aprovada. Responde à mesma pergunta. `app/templates/ponto/partials/painel_ausencia.html:319-341`, `app/ponto/models.py:716-746`.
- Badge `Pendente` agrupa estados abertos. Responde à pergunta aberto/encerrado, sem identificar o dono. `app/templates/ponto/ausencias.html:179-182`.
- Push suplementar da PWA anuncia chegada, tipo e período. Não expressa a espera. `app/ponto/views.py:2697-2701`.
- Cobrança informa ação e prazo, pauta informa decisão requerida após vencimento, vigia informa idade da fila. São perguntas distintas. `app/ponto/services/ausencia.py:1430-1440,1465-1479`, `app/ponto/services/vigia_ausencia.py:222-232`.

O modelo também possui rótulos longos semanticamente coerentes com ESPERA, consumidos pelas telas e API, com selo deliberado para ambas as cascas e ambos os donos. `app/ponto/models.py:706-709`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:88-121`.

O Histórico tem link na mesma aba, com formulário no painel e retorno à lista. Perda real em navegador [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`.

**Selos pertinentes:** `app/ponto/tests/test_push_diz_a_espera.py:21-71` testa literais, idempotência e legado, sem mutar ESPERA. A técnica exigida já existe em `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:52-55,131-149`. Materialização precisa provar estado e descrição (`app/chamados/tests/test_declara_falta.py:37-74`), reversão precisa provar texto com tipo sem documento obrigatório (`app/ponto/tests/test_reverter_rejeicao.py:51-67`). Painel precisa provar leitura da autoridade e preservação da navegação (`app/ponto/tests/test_drawer_ausencia_no_molde.py:137-143,227-228`). A docstring antiga do PDF permanece em `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11`; os testes já exigem as palavras corretas em `:36-47`.

A execução dos testes e a identidade Git do HEAD estão [nao verificado]. A cópia não tem metadados `.git` acessíveis [nao verificado]. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 20/12 05:55 · sessao e3542a148d0a · ORFAS-FILA-DO-VERIFICADOR · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/core/views.py:728

**ORFAS-FILA-DO-VERIFICADOR — s1**

Cura e cinco testes entregues. `py_compile` concluído com rc 0. Suite e resultado dos mutantes pendentes de certificação pelo Code e opus. [nao verificado] [nao verificado]

### Decisões implementadas

- **D1.** Ações distintas da trilha com ordenação explícita. `app/core/views.py:728-730`
- **D2.** Rótulos provenientes de `LogAuditoria.ACOES`, usando o próprio verbo quando desconhecido. `app/core/views.py:733-734`
- **D3.** Inclusão da ação solicitada no GET quando ausente da trilha. `app/core/views.py:731-732`
- **D4.** Preservados os filtros, a permissão, o limite de 500 e o contrato do template. `app/core/views.py:684-724`, `app/templates/core/log_auditoria.html:23-28`

### RED-CERTO

| Teste | Resultado esperado | Onde | [nao verificado]
|---|---|---|
| T1 | Base falha por ausência do verbo. M2 falha por duplicidade. | `app/core/tests/test_auditoria_seletor_de_acao.py:32` |
| T2 | M4 falha por rótulo incorreto. | `app/core/tests/test_auditoria_seletor_de_acao.py:39` |
| T3 | M1 falha por ausência da opção selecionada. | `app/core/tests/test_auditoria_seletor_de_acao.py:45` |
| T4 | M3 falha por ausência da opção solicitada. | `app/core/tests/test_auditoria_seletor_de_acao.py:54` |
| T5 | M5 falha por ausência do redirecionamento. | `app/core/tests/test_auditoria_seletor_de_acao.py:61` |

Resultados de execução [nao verificado]. Os testes utilizam GET real, permissão RBAC e registros gravados por `evento`. A diferença temporal é garantida na preparação das linhas. `app/core/tests/test_auditoria_seletor_de_acao.py:12-30`

### Comando dos testes [nao verificado]

A executar pelo Code, a partir de `app/`, no ambiente de testes previsto em `bin/suite.sh:895-896`.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test core.tests.test_auditoria_seletor_de_acao --settings=config.settings.ci --noinput --parallel 1
```

### Mutantes

Os cinco patches passaram em `git apply --check --recount --unidiff-zero`. A morte dos mutantes permanece [nao verificado]. Aplicar individualmente a partir da raiz da cópia curada.

**M1 — Voltar às opções fixas de ACOES.** Deve derrubar T1 e T3.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -728,7 +727,0 @@
-    acoes_distintas = list(
-        LogAuditoria.objects.values_list('acao', flat=True).distinct().order_by('acao')
-    )
-    if acao and acao not in acoes_distintas:
-        acoes_distintas.append(acao)
-    rotulos_acoes = dict(LogAuditoria.ACOES)
-    acoes = [(codigo, rotulos_acoes.get(codigo, codigo)) for codigo in acoes_distintas]
@@ -741 +734 @@
-        'acoes': acoes,
+        'acoes': LogAuditoria.ACOES,
```

**M2 — Remover a ordenação explícita.** Deve derrubar a unicidade de T1, pois `Meta.ordering` inclui `criado_em`. `app/core/models.py:312`

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -729 +729 @@
-        LogAuditoria.objects.values_list('acao', flat=True).distinct().order_by('acao')
+        LogAuditoria.objects.values_list('acao', flat=True).distinct()
```

**M3 — Remover a inclusão da ação pedida no GET.** Deve derrubar T4.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -731,2 +730,0 @@
-    if acao and acao not in acoes_distintas:
-        acoes_distintas.append(acao)
```

**M4 — Usar sempre o verbo como rótulo.** Deve derrubar T2.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -733,2 +733 @@
-    rotulos_acoes = dict(LogAuditoria.ACOES)
-    acoes = [(codigo, rotulos_acoes.get(codigo, codigo)) for codigo in acoes_distintas]
+    acoes = [(codigo, codigo) for codigo in acoes_distintas]
```

**M5 — Remover a guarda de permissão.** Mutante adicional para conferir a mordida de T5.

```diff
diff --git a/app/core/views.py b/app/core/views.py
--- a/app/core/views.py
+++ b/app/core/views.py
@@ -684,2 +683,0 @@
-    if not tem_acao(request.user, 'ver_saude_sistema'):  # J3 classe-2 20/07
-        return redirect('core:dashboard')
```

### Entrega

`git status` apresentou somente os dois arquivos autorizados, sem artefatos de compilação.

- [app/core/views.py](app/core/views.py:728)
- [app/core/tests/test_auditoria_seletor_de_acao.py](app/core/tests/test_auditoria_seletor_de_acao.py:11)

LEI-AKITA: origem=app/core/views.py:682, testemunha=LogAuditoria.acao (app/core/models.py:296), RED=app/core/tests/test_auditoria_seletor_de_acao.py:32, quem-mais-le=app/templates/core/log_auditoria.html:25, juizes novos=0, padrao=Single Source of Truth.

## 20/12 05:50 · sessao d80b35211a0d · - · - · origem=Ronald (tmux)

**Fase B — caminho recomendado**

Use `recalcular_fechamento_mes(mes, 2026, colaborador_ids=[cid], somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True, retornar_objeto=True, propagar_falha=True, agora=agora)` nas duas passadas. O retorno de leitura é um dicionário indexado por colaborador, com objetos `FechamentoMensal` destacados mediante `retornar_objeto=True`. `app/ponto/services/fechamento.py:648-675,1179-1185,1382-1387,2171-2175`.

A hipótese pode alimentar a montagem financeira integral através do carregador real, preservando suas consultas.

```python
from copy import copy
from unittest.mock import patch
from ponto import turnos

real_bap = turnos.batidas_apuraveis

def bap_hipotetica(colab, ini=None, fim=None, *, batidas=None):
    resposta = real_bap(colab, ini, fim, batidas=batidas)

    def copiar(b):
        if b.pk in tipos_hipoteticos:
            recebidas.add(b.pk)
            b = copy(b)
            b.tipo = tipos_hipoteticos[b.pk]
        return b

    if batidas is not None:
        return [copiar(b) for b in resposta]

    class Copiadas(resposta._iterable_class):
        def __iter__(self):
            for b in super().__iter__():
                yield copiar(b)

    resposta._iterable_class = Copiadas
    return resposta

with patch.object(turnos, 'batidas_apuraveis', bap_hipotetica):
    hipotese = recalcular_fechamento_mes(
        mes, 2026, colaborador_ids=[cid],
        somente_leitura=True, lavrar_dias_pagos=False,
        calcular_devido=True, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    ).get(cid)
```

O carregador permanece responsável pelo universo, filtros e ordenação. O fechamento materializa seu resultado e chama a autoridade financeira `apurar_por_fatia`, inclusive com nova consulta de batidas frescas para tratar órfãs. `app/ponto/turnos.py:2992-3025,3158-3163`, `app/ponto/services/fechamento.py:869-870,991-994,1034-1058`. Execução do wrapper na sombra [nao verificado].

Para a medição, obter três vetores e acumular diferenças assinadas e absolutas:

- `FechamentoMensal` gravado, atual devido e hipotético ordenado. Os campos `horas_*` são expressos em horas. `app/ponto/models.py:403-438,467-470`.
- Os eventos das rubricas de exportação podem ser obtidos por `eventos_do_fechamento_da_competencia(fech)` e mapeados por `_rubricas_map(fech.colaborador.empresa)`. São pares evento/horas e objetos `RubricaDominio` respectivamente. Considerar códigos numéricos cadastrados com `tipo='horas'`. `app/folha/export.py:388-397,419-472,1154-1163`, `app/folha/models.py:46-54`.
- Faltas exportadas em datas constituem outra unidade. `app/folha/export.py:843-854`.

**Limites**

- `txt_vigente_x_gravado` compara o TXT vigente ao gravado integral da empresa, sem atribuir diferenças a esta obra. `app/folha/export.py:743-791`.
- A hipótese conserva as atas lavradas, lidas pela grade do mensal. A relavratura consequente ao ato administrativo permanece sem medir. `app/folha/export.py:329-338`, `app/escala/services/leitor_celula.py:487-566`.
- O fechamento propaga falhas gerais com `propagar_falha=True`, mas possui exceções internas da grade que convertem seus campos em `None`. `app/ponto/services/fechamento.py:1354-1373,1573-1578`.
- Dinheiro efetivamente exportado errado ou pago [nao verificado].

## 20/12 05:49 · sessao f70ba9e97b1a · - · - · origem=Ronald (tmux)

- `batidas_apuraveis(None)` fornece o universo por queryset, excluindo retratadas e incluindo pendentes de DP. `app/ponto/turnos.py:2992-3024`.
- `CargaDaJanela([c], ini, fim, dias_anteriores=1)` permite chamar `carga.dia_das_batidas(c, ate=agora)` e obter o histórico apurável por `carga._batidas_lidas[agora].get(c.pk, [])`. O mapa preserva órfãs por PK e recorta a apresentação. `app/ponto/turnos.py:3105-3113,3140-3236,3295-3383`.
- `janela_com_pad(ini,fim)` amplia dois dias à esquerda e um à direita. `_data_do_turno` situa a entrada ou saída órfã no dia civil ou na véspera. Assim, a consulta de colaboradores candidatos pode selecionar as batidas nesse envelope, usando limites aware e superior exclusivo. O julgamento ainda recebe o histórico inteiro. `app/ponto/turnos.py:255-332,1848-1861,3140-3236`.
- `grade_espelho_janela(c, batidas, ini, fim, agora=agora, carga=carga)` monta a grade real. A chamada do calendário alimenta as batidas dos seus turnos, deduplicadas por PK. Equivalência entre a grade de período e a consulta isolada em `grade_dia` [nao verificado]. `app/escala/utils.py:2484-2502`, `app/colaboradores/services/calendario.py:443-447`, `app/ponto/services/simular_dia.py:5-8`.
- `carga.vinculo(c,d)` ou `vinculo_do_dia_carregado(c.pk,d)` fornece o vínculo válido, cujo posto identifica a empresa daquele vínculo. `app/ponto/turnos.py:3385-3390`, `app/escala/alimentacao.py:240-344`, `app/escala/models.py:1008-1009`, `app/colaboradores/models.py:219-221`.
- A ordenação real é `(timestamp, pk)` por colaborador. Os tipos são `E` e `S`. Para julgamento contrafactual, copiar todo o histórico, alterar somente o tipo das PKs escolhidas e alimentar `_carregar_dias_das_batidas([cid], ini, fim, batidas_exibicao=copias)`. A cópia rasa já é usada pelo pareador. `app/ponto/turnos.py:1947-1952,3140-3236`, `app/ponto/models.py:12-16,29`.
- As inversões intocáveis são identificadas pela constante `ORIGENS_INTOCAVEIS` e pela aprovação; o escritor também veda retratadas e competência fechada. `app/ponto/services/veredito_celula.py:20,420`, `app/ponto/services/flip_batida.py:29-54`.

## 20/12 05:48 · sessao ea7ec8a7d2dc · - · - · origem=Ronald (tmux)

- `grade_espelho_janela(c, batidas, ini, fim, agora=agora, carga=carga)` consulta a mesma autoridade usada por `grade_dia`. A ordem de `grade['dias']` é `fim - timedelta(days=i)`. A classificação requerida é `tipo_dia == 'folga'`. `app/ponto/services/simular_dia.py:5-8`, `app/escala/utils.py:1007-1025,1944-1999,2484-2503`.
- `contexto_calendario` aceita janela customizada de até 366 dias e retorna `dias`, contendo `data` e `resolver_dia_oferecido`. A própria função chama o juiz. `None` significa oferta desconhecida. `app/colaboradores/services/calendario.py:96-104,334-345,840-884,897-901,929-936`.
- `datas_com_decisao_humana(queryset_celulas)` identifica decisões administrativas. Para toda lavra, consulte também `CelulaDia.veredito`, distinguindo as vias `admin` e `cartorio`. `app/ponto/catalogo/vereditos.py:3,16-17`, `app/escala/models.py:1929-1932`.
- `ORIGENS_INTOCAVEIS`, `aprovada_por_id` e `retratada_em` identificam restrições às inversões. `app/ponto/services/veredito_celula.py:20,417-421`, `app/ponto/services/flip_batida.py:34-35`.
- A identidade do chamado #35892 pode ser investigada por `ChamadoColaborador` e `dia_do_fato(chamado, fortes=True)`. O dado fornecido não identifica explicitamente o modelo desse número. `[nao verificado]`. `app/chamados/models.py:52-66`, `app/chamados/juizes.py:90-132`, `app/docs/BACKLOG.md:1159`.
- A grade repareia consultando banco ou carga. Trocar simplesmente o argumento `batidas` não garante uma simulação integral da geometria. `app/escala/utils.py:1584-1587,2027-2049`.
- O calendário possui capturas internas de exceções. Um coletor de classes via `logging` sem emitir mensagens ou rastros, acompanhado de `engolidos()`, permite identificar essas falhas. `app/colaboradores/services/calendario.py:522-524,539-541,615-617`, `app/core/observ.py:60-82`.

## 20/12 05:46 · sessao 33e30a6d8911 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir os defeitos vivos pela fonte e fechar a guarda de cadastro | onde: app/ponto/services/ausencia.py:1989

Leitura da cópia indicada, sem alterações em arquivos. A identidade do hash não pôde ser confirmada por Git [nao verificado]. Os números de produção abaixo provêm exclusivamente do anexo fornecido.

Aplicam-se L-001 (cura na origem), L-002 (testemunha lê a autoridade), L-003 (medição pela função real) e L-004 (escopo literal do aval). A abertura exige medir colaboradores e dias, verificar dinheiro exportado e examinar a solução simples. `app/docs/LEIS.md:59-62`, `CLAUDE.md:233-239`. Também deve ser verificada a dependência de juiz em outra obra viva. `app/docs/CORTES.md:855`

## 1. HJ-066 — Cards de Férias e Benefícios

**Já faz? SIM, a pendência permanece.**

Os cards continuam nos dois templates.

- `app/templates/core/dashboard_colaborador.html:154-175`
- `app/templates/core/dashboard_colaborador_v2.html:104-113`

A porta atual seleciona a V2. A URL antiga redireciona para a dashboard principal. `app/core/views.py:269-270`, `app/core/urls.py:17-18`

**Quanto afeta?** Usuários autenticados que entram no ramo de colaborador, sem a ação `ver_dashboard_gestao`. `app/core/views.py:179,228-270`

A medida deve reproduzir `tem_acao` e a escolha efetiva do template, contando colaboradores elegíveis que recebem os cards. Dias de exposição efetiva exigiriam registros de acesso [nao verificado]. A retirada dos cards é exclusivamente apresentação. `app/templates/core/dashboard_colaborador_v2.html:104-113`

**Cabe na origem?** Sim, diretamente nos dois templates.

**Arquivos da cura:** 2, os templates acima. Pré-requisito de triagem é medir o defeito, conforme `app/docs/BACKLOG.md:3450`.

## 2. HJ-068 — Fio lateral do administrador

### 2.1. Mostrar somente acionáveis

**Existe: SIM.** `montar_chamados_fio`, com `so_janela=False`, reúne os chamados do colaborador sem limitar a lista aos acionáveis. O template percorre esse conjunto, inclusive resolvidos. `app/chamados/services/fio.py:448-470`, `app/templates/chamados/partials/modal_fio.html:69-76`

### 2.2. Encerrados em Histórico explícito

**Existe: SIM.** Os encerrados aparecem misturados no mesmo percurso do fio. `app/templates/chamados/partials/modal_fio.html:69-76`

### 2.3. Contador igual aos acionáveis

**Existe: SIM, parcialmente curado.** O contador da renderização completa já utiliza `qs_na_fila().count()`. A lista continua utilizando outro universo. O contexto parcial também recompõe o fio sem devolver esse contador. `app/chamados/views.py:929-932,983`, `app/chamados/services/fio.py:706-753`

**Quanto afetam os três itens?** Porta `/chamados/modal/<id>/`, acessível a staff, DP/RH, gestor e administrador de TI. `app/chamados/urls.py:42`, `app/chamados/views.py:27-41,907-918`

Consulta de leitura:

- Obter os chamados apresentados por `montar_chamados_fio`.
- Comparar seus IDs com `qs_na_fila` e as classes de `particionar_verbos`, incluindo Validar, Cobrar e Decidir. `app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`
- Contar encerrados misturados, divergências do contador, colaboradores e pares distintos colaborador/dia mediante `dias_do_fato`. `app/chamados/services/juizes_do_dia.py:86-92`

A própria requisição HTTP marca mensagens como lidas. A sonda deve utilizar os leitores diretamente. `app/chamados/views.py:915-918`

Impacto financeiro indireto por omissão de ato [nao verificado].

**Cabe na origem?** Sim. A composição do fio deve fornecer o universo acionável e o histórico, com contador derivado da mesma autoridade. L-002. `app/docs/LEIS.md:60`

**Arquivos da cura:** 3 estimados.

- `app/chamados/services/fio.py`
- `app/chamados/views.py`
- `app/templates/chamados/partials/modal_fio.html`

Sem pré-requisito nomeado na linha. Escopo de tela. `app/docs/BACKLOG.md:3451`

## 3. HJ-071-NO-APP-NATIVO — Horário da declaração

**Já faz? SIM, a API ainda omite o horário.**

A fonte do espelho já entrega `periodo_ausencia_cracha` e `periodo_ausencia_palavra`. A tela e o PDF consomem o resultado. `app/ponto/services/espelho.py:322-337`, `app/templates/ponto/espelho.html:207`, `app/relatorios/pdf_espelho.py:683`

A API monta o mapa de dias e os dois formatos de resposta sem esses campos. `app/api/views.py:1366-1379,1497-1505,1559-1567`

**Quanto afeta?** GET autenticado do colaborador em `/api/espelho/v2/`. `app/api/urls.py:81`, `app/api/views.py:1307-1314`

Consulta pela função `_espelho_do_mes`, contando colaboradores e dias distintos nos quais o período da declaração está preenchido na fonte e ausente na resposta da API. A autoridade exige declaração no dia inicial com ambas as horas preenchidas. `app/api/views.py:1295-1304`, `app/ponto/services/dia_decidido.py:434-440`

É perda de informação na apresentação. Alteração de dinheiro ou de competência exportada por essa omissão [nao verificado].

**Cabe na origem?** Sim. Repassar os campos existentes nas duas montagens da API, conforme L-002. `app/docs/LEIS.md:60`

**Arquivos da cura:** 1 conhecido, `app/api/views.py`. Necessidade de alteração no consumidor nativo [nao verificado].

**Pré-requisito:** HJ-071, registrada como fechada em 17/12. A entrega do horário já está presente nesta árvore. `app/docs/BACKLOG.md:3452-3453`, `app/ponto/services/espelho.py:322-337`

## 4. HJ-073 — Decidir × permissão do supervisor

**Já faz? SIM, permanece a divergência entre fila e ato disponível.**

O painel particiona os chamados vivos sem receber o usuário. A pílula Decidir apresenta esse total. O fio calcula a autorização contextual por departamento e o POST reafirma o veto. `app/chamados/services/painel.py:198-232`, `app/templates/chamados/painel_gestao.html:82-84`, `app/chamados/utils.py:24-72`, `app/chamados/services/fio.py:982-996`

O formulário efetivamente depende de `pode_agir_map`. `app/templates/chamados/partials/modal_fio.html:692-725`

**Quanto afeta?** Gestores e staff através de `/chamados/` e `/painel/`. `app/chamados/urls.py:10,25`, `app/chamados/views.py:27,38-41,756-774`

O dado fornecido registra:

- 29 de 161 chamados na competência sem ato para cinco supervisores.
- 23 colaboradores.
- 252 chamados sem dia do fato excluídos da conta.

Medida informada na linha `app/docs/BACKLOG.md:3454`. Validação independente da sonda [nao verificado].

Consulta de leitura por causa, área e perfil:

1. Particionar `qs_vivos()` por `particionar_verbos`, intersectando Decidir com `qs_na_fila`. `app/chamados/services/verbos.py:30-62`, `app/chamados/services/painel.py:158-190`
2. Consultar `pode_agir_chamado`, `pode_mover_chamado_no_fio` e `alvos_disponiveis_no_fio` para cada supervisor. `app/chamados/utils.py:24-72`, `app/chamados/services/fio.py:400-445`
3. Contar chamados, colaboradores e dias distintos por `dias_do_fato` e `janela_atual`. Publicar os sem dia separadamente. `app/chamados/juizes.py:177-220`, `app/ponto/janelas.py:72-75`

O possível reflexo em dinheiro decorre de decisão pendente. Valor ou exportação afetada [nao verificado].

**Cabe na origem?** Parcialmente. O aviso de restrição já existe no fio. Mostrar o responsável e os atos disponíveis desde o painel pode resolver a porção de legibilidade. `app/templates/chamados/partials/modal_fio.html:721-725`. Aplicam-se L-002 e L-120. `app/docs/LEIS.md:60,143`

**Arquivos da cura:** 3–5 estimados, entre `app/chamados/services/painel.py`, `app/chamados/views.py`, `app/chamados/services/fio.py`, `app/templates/chamados/painel_gestao.html` e o parcial `_lista_resumo.html`.

**Pré-requisito:** censo completo e F0, expressamente exigidos. `app/docs/BACKLOG.md:3447,3454`

## 5. HJ-058-MEDIA-AUSENCIAS — Arquivos anômalos

**Já faz? A origem dos arquivos de produção é [nao verificado]. Há uma lacuna atual de validação comprovada.**

O código reconhece assinaturas PDF, JPEG, PNG e HEIC. `normalizar_nome_documento` devolve arquivos de conteúdo desconhecido. A criação exclui `documento` do `full_clean`. Anexar e reabrir também aceitam o documento sem validar seu conteúdo. `app/ponto/services/ausencia.py:861-901,635-680,1192-1215,1527-1550`

Já existe limpeza de arquivos escritos em atos recusados e isolamento de armazenamento na CI. `app/ponto/services/ausencia.py:315-354,688-724,746-750`, `app/config/settings/ci.py:22-26`

**Quanto afeta?** O anexo informa 3.838 arquivos `text/plain`, três vazios e um MP4. A origem permanece desconhecida. `app/docs/BACKLOG.md:3459`

Portas alcançáveis:

- PWA do colaborador, `/ponto/ausencias/submeter/`. `app/ponto/urls.py:66`, `app/ponto/views.py:2616-2642`
- Lançamento e anexo pelo DP com `editar_ausencias`. `app/ponto/urls.py:57,73`, `app/ponto/views.py:2146-2168,2479-2481,2515-2516`
- API de ausências e de documentos. `app/api/urls.py:82-83`, `app/api/views.py:1746-1760,3023-3075`

A presença de documento participa da decisão de estado, e ausências aprovadas entram no universo da folha. Portanto, existe caminho potencial até dinheiro. `app/ponto/services/ausencia.py:1087-1105,1192-1215`, `app/ponto/turnos.py:2599-2608`. Dano efetivo [nao verificado].

Consulta de leitura:

1. Inventariar tamanho e conteúdo pelo `tipo_real_documento`, no armazenamento `MEDIA_ROOT/ausencias`. `app/config/settings/base.py:102-103`, `app/ponto/services/ausencia.py:861-889`
2. Cruzar caminho com `Ausencia.documento` e `documento_referencia`, separando arquivos órfãos. `app/ponto/models.py:782-808`
3. Cruzar os registros associados com `ausencias_do_periodo`, por competência, contando colaboradores e dias distintos. `app/ponto/turnos.py:2599-2647`
4. Consultar autoria e trilha de criação/anexação para atribuir origem. `app/ponto/services/ausencia.py:732-740,1210-1212`, `app/core/models.py:295-307`

**Cabe na origem?** Sim, após identificar os formatos admitidos. A validação deve viver na porta central de gravação, com erro compreensível nas interfaces. L-001. `app/docs/LEIS.md:59`. A L-009 veda apagar arquivos usados em produção. `app/docs/LEIS.md:67`

**Arquivos da cura:** 3 estimados, `app/ponto/services/ausencia.py`, `app/ponto/views.py` e `app/api/views.py`.

**Pré-requisito:** censo de origem obrigatório. `app/docs/BACKLOG.md:3459`

## 6. CLOCK-INJECTION-RESTO

**A classe permanece.** A L-128 formaliza Clock Injection. A leitura do relógio deve ocorrer na borda e ser propagada aos julgamentos. `app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97-105`

Para todos os itens, a medida precisa distinguir o default existente de uma divergência efetivamente alcançada por produção. Reconstituir a mesma entrada com os instantes relevantes, contar somente resultados divergentes e agrupar por colaborador e dia. Utilizar a competência do fato e verificar a entrega pelo leitor real. `app/ponto/services/fechamento.py:1991`, `app/folha/export.py:668`

Número de ocorrências reais e dinheiro exportado afetado [nao verificado].

### 6.1. `aplicar_folgas_em_lote`

**Existe: SIM, residual.** O default permanece e o ramo de relavra pode consultar novamente o relógio. A tela do Plano já injeta `agora` e `hoje`. `app/escala/folgas.py:296-314,444-471`, `app/escala/views_plano_folgas.py:236-247`

**Alcance:** POST do Plano de Folgas, perfil `editar_escalas`. `app/escala/views_plano_folgas.py:29-32,179-184`. Medir os dias alterados por `previa_folgas` cujo resultado diverge na virada. `app/escala/folgas.py:713-774`. Existe caminho até fechamento pela conclusão de folgas corrigidas. `app/escala/folgas.py:794`

**Origem e arquivos:** propagar o instante recebido inclusive à relavra. 1 arquivo conhecido, `app/escala/folgas.py`.

### 6.2. `reparentar_folga`

**Existe: SIM.** O default é lido e utilizado na janela que determina relavra ou rejulgamento. `app/escala/folgas.py:520,561-574`

**Alcance:** pós-vínculo via signal e comando `reparentar_folgas`. `app/escala/signals.py:204`, `app/escala/management/commands/reparentar_folgas.py:26-34`

Medir folgas manuais migráveis por `reparentar_folga(aplicar=False)` e identificar quais mudam de tratamento entre as janelas dos dois instantes. Contar colaborador/dia. `app/escala/folgas.py:533-574`. Há caminho de rejulgamento da competência no mesmo trecho.

**Origem e arquivos:** 3 conhecidos, `app/escala/folgas.py`, `app/escala/signals.py` e o comando acima.

### 6.3. `recusa_ancora_futura`

**Existe: SIM.** O default continua e a comparação da âncora depende de `hoje`. `app/escala/models.py:1085,1112-1117`

**Alcance:** julgamento de vínculo e comando de correção retroativa. Ambos possuem chamada sem injeção. `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185`

Medir entradas nas quais `recusa_ancora_futura(ancora, hoje=..., data_inicio=...)` muda de veredito. Contar colaboradores e dias das células cuja fase pode mudar. Pedidos antigos recusados [nao verificado]. O possível reflexo financeiro passa pela alteração de vínculo e relavra. `app/colaboradores/services/vinculo.py:347-370`

**Origem e arquivos:** 3 conhecidos, os arquivos citados acima.

### 6.4. `escala_auto_executor`

**Existe: SIM.** Há leituras independentes em `inicio_do_efeito`, aplicação, desfazimento e `ajustes_recentes`. `app/escala/services/escala_auto_executor.py:24-31,98-108,127-148,155-161`

**Alcance:** comando `ajustar_escalas_auto`, incluindo desfazimento. A aplicação exige propostas automáticas e aval `!`. `app/escala/management/commands/ajustar_escalas_auto.py:32-54,95-98`

Medir as propostas de `dry_da_frota(hoje=...)`, comparar `inicio_do_efeito` e os limites dos ajustes recentes e de desfazimento. Contar colaboradores e dias futuros de regeneração. `app/escala/services/escala_auto.py:163-182`, `app/escala/services/escala_auto_executor.py:107-108,128-148`

A aplicação normal tem início estritamente futuro. `app/escala/services/escala_auto_executor.py:98-108`. Chamador produtivo de `ajustes_recentes` e efeito imediato em competência exportada [nao verificado].

**Origem e arquivos:** 3 estimados, executor, `app/escala/services/escala_auto.py` e o comando.

### 6.5. `furos_diarios.apurar_colab`

**Existe: SIM, residual.** A assinatura ainda recebe default, embora `apurar` e o pós-vínculo já injetem data. `app/escala/services/furos_diarios.py:18-28,65-67,98`, `app/colaboradores/services/pos_vinculo.py:89`

**Alcance:** cron `apurar_furos_diarios`, cujo comando chama `apurar` sem congelar a data para todas as empresas. `app/config/crons.py:1650`, `app/escala/management/commands/apurar_furos_diarios.py:7-19`

Medir o universo real de colaboradores em operação e as janelas utilizadas por `apurar`, comparando os resultados de `apurar_colab` com os tetos injetados. Contar colaboradores e dias divergentes. `app/escala/services/furos_diarios.py:67-98`. Dinheiro direto [nao verificado].

**Origem e arquivos:** 2, `app/escala/services/furos_diarios.py` e o comando.

### 6.6. `julgar_vinculo`

**Existe: SIM.** Lê `hoje`, mas chama a recusa de âncora e o impacto da troca sem propagar a mesma data. `app/colaboradores/services/vinculo.py:90-102,162-171`, `app/escala/services/impacto_troca.py:22-30`

**Alcance:** POST de vínculo com `editar_escalas`, troca pelo chat, realocação e comando de censo de fase. `app/colaboradores/views.py:427-466`, `app/colaboradores/services/troca_pelo_chat.py:50-75`, `app/escala/regua_defesa.py:283-317`, `app/ponto/management/commands/censo_fase_12x36.py:427`

Medir `piso_do_inicio_do_vinculo`, `recusa_do_piso_do_vinculo`, `recusa_ancora_futura` e `impacto_da_troca` sob a mesma data de referência. `app/colaboradores/services/vinculo.py:64,83,162-171`. Contar resultados e dias de efeito divergentes. O executor pode relavrar passado e futuro. `app/colaboradores/services/vinculo.py:347-374`

**Origem e arquivos:** 6 conhecidos, `vinculo.py`, os quatro chamadores acima e `impacto_troca.py`.

### 6.7. `_copiar_folga_padrao`

**Existe: SIM.** Determina os meses atual e seguinte com leitura própria do relógio. O executor do vínculo já possui `_hoje` e deixa de passá-lo. `app/colaboradores/services/vinculo.py:180-195,223-224,314,330`

**Alcance:** criação ou reativação de vínculos com calendário padrão e sem calendário próprio. `app/colaboradores/services/vinculo.py:186-195`

Medir as diferenças entre os pares de meses na virada mensal por `datas_que_o_calendario_manda` e avaliar os dias com `previa_folgas`. `app/escala/folgas.py:175-176,736`. Pode afetar o previsto por materialização das folgas.

**Origem e arquivos:** 2 estimados, `app/colaboradores/services/vinculo.py` e `app/escala/folgas.py`.

### 6.8. `pos_vinculo`

**Existe: SIM.** `reconciliar_apos_vinculo` lê `hoje`, limita o intervalo e chama `julgar_celula` sem o mesmo instante. `app/colaboradores/services/pos_vinculo.py:56-92`

**Alcance:** execução do vínculo, tela Resolver dia e comando de correção retroativa. `app/colaboradores/services/vinculo.py:373`, `app/ponto/views.py:3518,3578`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:238`

Medir células no intervalo limitado por `hoje`, utilizando `datas_com_decisao_humana` e a mesma exclusão dos dias já julgados. Comparar o resultado de furos pelo leitor `apurar_colab`. `app/colaboradores/services/pos_vinculo.py:63-97`. Efeito direto em dinheiro [nao verificado].

**Origem e arquivos:** 5 estimados, `pos_vinculo.py`, `vinculo.py`, `app/ponto/views.py`, comando retroativo e `app/ponto/services/cartorio.py`.

### 6.9. `cartorio.julgar_celula`

**Existe: SIM, parcialmente curado.** A função já deriva `hoje` de `agora`, propaga ambos e preserva o instante no callback. O default ainda permanece. `app/ponto/services/cartorio.py:2406-2426,2437-2444,2460-2465,2491-2494`

**Alcance:** o vigia de hora já injeta instante. `app/ponto/services/vigia_de_hora.py:128,183`. Continuam chamadas sem injeção nos seguintes caminhos:

- Batida e ausência, `app/ponto/signals.py:114,168,180`.
- Chamados, `app/chamados/signals.py:241`.
- Porta da célula, `app/ponto/portas/celula.py:547`.
- Reconciliação, `app/chamados/reconciliador.py:901`.
- Pós-vínculo, `app/colaboradores/services/pos_vinculo.py:80`.
- Cobranças, `app/chamados/services/cobrar_dia.py:41`, `app/ponto/services/furos_sem_cobranca.py:128`.
- Comandos `rejulgar_ausencia_em_folga.py:78` e `curar_residuo_bug115.py:146`, em `app/ponto/management/commands/`.

A medida candidata é `julgar_celula(apply_=False, agora=...)`, comparando vereditos de células nas datas-limite. A garantia integral de ausência de escrita nesse modo [nao verificado]. Deve ser confirmada antes da sonda. O efeito financeiro pode então ser examinado pelo caminho `recalcular_fechamento_mes(somente_leitura=True)`. `app/ponto/services/fechamento.py:648`

**Origem e arquivos:** cartório mais nove chamadores sem injeção identificados, mínimo de 10 arquivos.

**Conclusão da linha CLOCK:** cadastro e aviso são insuficientes para eliminar relógios independentes. A propagação é a cura da classe pela L-128. Nenhum pré-requisito é nomeado na linha `app/docs/BACKLOG.md:3438`. Cruzamento com juízes em obras ainda vivas [nao verificado].

## 7. LASTRO-GUARDA-NO-CADASTRO

### 7.1. Cadastro de tipo ativo sem faixa

**Já faz? SIM, o defeito permanece.**

`gravar_tipo_ausencia` atribui diretamente os campos e salva, ou cria o registro. Aceita `ativo=True` sem consultar `faixa_de`. `app/ponto/services/ausencia.py:1989-2002`

A autoridade já existe. `faixa_de` levanta `TipoSemFaixa` para códigos ausentes do mapa. A criação e a edição de ausências já utilizam `_exigir_faixa`. `app/ponto/precedencia.py:96-109`, `app/ponto/services/ausencia.py:75-81,418,779`

O vigia detecta posteriormente tipos ativos sem faixa, inclusive sem uso. `app/ponto/services/vigia_ausencia.py:135-137,217-221`

**Quanto afeta?** Superusuário ou usuário com `editar_ausencias`, pelos POSTs de criação e edição de tipo. `app/ponto/views_tipos_ausencia.py:19-20,53-96`, `app/ponto/urls.py:85-86`

Consulta de leitura:

- Chamar `vigia_ausencia.contadores` para medir o passivo de tipos ativos. `app/ponto/services/vigia_ausencia.py:78,135-137`


[truncado em 20000 de 26187 caracteres]

## 20/12 05:46 · sessao f7bffc654a7f · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir os casos reais e priorizar as falhas estruturais independentes | onde: CLAUDE.md:233

## Regra de entrada aplicada [nao verificado]

- **L-001 e L-002** determinam cura na origem e leitura pela autoridade única. `app/docs/LEIS.md:59-60`
- **L-003** exige medição pela função real do sistema. `app/docs/LEIS.md:61`
- A ENTRADA-DE-OBRA exige medir colaboradores e dias. Abaixo de dez colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. `CLAUDE.md:233-238`
- Se outra obra estiver unificando o juiz necessário, a cura integra aquela obra. `app/docs/CORTES.md:855`

Os tamanhos indicados abaixo são estimativas de implementação. Os números de colaboradores, dias afetados e dinheiro efetivamente incorreto permanecem **[nao verificado]**.

## 1. LASTRO-SALDO-BORDAS

A autoridade atual é `faixa_de`, que levanta `TipoSemFaixa` para tipo desconhecido. Existe uma função própria de leitura em lote, `recusas_de_faixa(pares)`, para medir o alcance. `app/ponto/precedencia.py:104-110,309-330`

| Borda | Já faz? | Porta e consequência |
|---|---|---|
| 1. Espelho API | Parcialmente curada. O espelho incorpora a recusa em `palavra_dia` e a API copia essa palavra. `app/ponto/services/espelho.py:326-327`, `app/api/views.py:1371-1374,1566-1568` | GET autenticado do colaborador. Cobertura da recusa fora da janela do espelho [nao verificado]. `app/api/views.py:1307-1336` |
| 2. Feriado | Sim, falta tratamento próprio da recusa. `app/chamados/services/feriado_reavaliar.py:24-41` | Evento e comando `reavaliar_ausencias_feriado`. Pode alcançar fechamento de chamado. `app/chamados/services/feriado_reavaliar.py:44-61`, `app/chamados/management/commands/reavaliar_ausencias_feriado.py:38-39` |
| 3. Detector | Sim. `app/ponto/management/commands/detectar_ausencias.py:623-625` | Cron a cada cinco minutos, alcança cobrança. `app/config/crons.py:399` |
| 4. Abriu e não bateu | Sim. `app/ponto/services/abriu_nao_bateu.py:94-124` | Cron de log. `app/config/crons.py:317` |
| 5. Faltas de hoje | Sim. `app/ponto/services/faltas_de_hoje.py:57-65` | Comando homônimo. `app/ponto/management/commands/faltas_de_hoje.py:15-16` |
| 6. Deslogados | Sim. `app/ponto/services/deslogados.py:163-168` | Contador de deslogados. Chamador de produção [nao verificado]. |
| 7. Sem furo | Sim. `app/folha/services/sem_furo.py:16-32` | Contagem de colaboradores sem furo. Consequência na exportação [nao verificado]. |
| 8. Mensageria | Sim, a borda omite a recusa que a grade já conserva. `app/escala/services/semana_do_posto.py:153-160`, `app/api/views_mensageria.py:2136-2154` | API registrada em `app/api/urls.py:56`. |

**Quanto afeta.** Obter os pares colaborador/dia do universo de cada leitor e passar à função `recusas_de_faixa`. Contar pares distintos, colaboradores distintos e competência. Na mensageria, conferir também os buracos com recusa retornados por `grade_do_posto`. `app/ponto/precedencia.py:309-330`, `app/escala/services/semana_do_posto.py:153-160`

**Dinheiro.** As portas de reavaliação e detecção alcançam chamados. O efeito posterior em diária, desconto ou competência exportada é [nao verificado].

**Cabe na origem?** Se forem tipos de ausência cadastrados sem faixa, cabe identificar o cadastro e entregar lista ao DP. Para a recusa já produzida pela autoridade, cabe propagá-la nos leitores. `CLAUDE.md:11-16,176-179`

**Arquivos.** Os sete leitores com lacuna confirmada e seus testes, conforme a medição de cada borda. Espelho API depende da confirmação da lacuna residual. Estimativa de 2 arquivos por borda curada [nao verificado]. [nao verificado]

**Pré-requisito.** Caso real medido, conforme a ENTRADA-DE-OBRA. `CLAUDE.md:233-238`

## 2. LASTRO-SALDO-CARTA-DE-TROCA

**Já faz?** O conflito ainda existe. O diagnóstico de precedência exclui a carta de troca como fato vencedor, enquanto a cobertura de ausência trabalha com o filtro por efeito e expande os períodos incluídos. `app/ponto/precedencia.py:450-454`, `app/ponto/turnos.py:2599-2608,2888-2920`

**Quanto afeta.** A troca tem porta atômica e recalcula a célula. O fechamento possui abonação de ausência paga por cobertura parcial. `app/ponto/portas/celula.py:815,932`, `app/ponto/services/fechamento.py:931`

Medir as cartas existentes chamando `cobertura_ausencia_periodo` para os efeitos folha e cobrança, confrontando com `fatos_do_dia` nos mesmos pares colaborador/dia. Contar divergências por competência. A abonação efetiva em dinheiro e a diária da troca permanecem [nao verificado]. `app/ponto/turnos.py:2888-2920`, `app/ponto/precedencia.py:274-290`

**Cabe na origem?** A divergência está na classificação do efeito da ausência. Uma validação de cadastro só resolveria se a medição identificasse cadastro inválido. `app/ponto/turnos.py:2599-2608`, `CLAUDE.md:176-179`

**Arquivos.** `app/ponto/turnos.py` e teste de contrato de cobertura, com eventual ajuste do consumidor conforme o RED. Estimativa de 2–3 arquivos [nao verificado].

**Pré-requisito.** Caso real medido. `CLAUDE.md:233-238`

## 3. O261-E-F5C-FILA-DO-OPUS

### (1) Silêncio vencido

A pergunta de lei permanece registrada, com duas opções de comportamento. `app/docs/RELATO-ARQUIVO.md:48333`

O juiz da fila admite silêncio vencido, mas o fluxo atual da tarefa exclui determinados resíduos históricos. A existência do defeito no fluxo completo permanece [nao verificado]. `app/chamados/juizes.py:1813-1832,1948-1959`, `app/chamados/services/tarefa_do_dia.py:833-844`

Medir com `censo_alcance` e a tarefa do dia para os chamados com `silenciado_ate <= agora`, contando colaboradores e dias. `app/chamados/services/vigia_fio.py:524`

Saída depende da resposta de lei F5C-1. Arquivos potenciais `juizes.py`, `tarefa_do_dia.py` e teste. Alcance financeiro [nao verificado]. [nao verificado]

### (2) Dono de escala que não descreve o dia

A pergunta F5C-2 está registrada. Os conjuntos de donos hoje têm os mesmos elementos, embora continuem declarados em dois lugares. `app/docs/RELATO-ARQUIVO.md:48334`, `app/chamados/services/vigia_fio.py:150`, `app/ponto/services/pautas_dos_discordantes.py:41`

Medir `censo_alcance` e `dias_na_lista`, confrontando colaboradores e dias fora da lista do admin. `app/chamados/services/vigia_fio.py:524`, `app/escala/services/cadastro_realidade.py:1365`

Pela L-099, cadastro é tratado por seu dono. A decisão de encaminhamento permanece pré-requisito. `app/docs/LEIS.md:124`

Arquivos potenciais `vigia_fio.py`, `pautas_dos_discordantes.py` e teste [nao verificado]. [nao verificado]

### (3) `date.today()` em `_jornada_que_mente`

**Sim.** O uso permanece, agora em `app/escala/services/cadastro_realidade.py:287`. A lista chama essa função em `app/escala/services/cadastro_realidade.py:1040`.

Atinge o universo de cadastro do admin. Medir `dias_na_lista` e `_jornada_que_mente` nos dias julgados, isolando discrepâncias quando a data julgada difere da data civil. Consequência financeira [nao verificado]. `app/escala/services/cadastro_realidade.py:1365,287`

A cura cabe na origem temporal da função, com data de julgamento explícita. Estimativa de 2 arquivos incluindo teste [nao verificado]. [nao verificado]

### (5a) Escritores de `validada_em`

A denúncia documental foi parcialmente superada. O documento atual distingue o escritor do ato de validar dos demais escritores da coluna. `app/docs/JUIZES.md:43-44`

A materialização chama `p.carimbar`. A resposta do colaborador ainda desfaz o carimbo, com trilha. `app/chamados/services/materializacao.py:2240`, `app/chamados/services/disputa_emissao.py:1704-1715,1743-1753`

A violação atual de escritor único permanece [nao verificado]. Medir perguntas materializadas e posteriormente descarmibadas pelo fluxo real, agrupando colaborador e dia do fato. A lei aplicável é o escritor único de estado. `CLAUDE.md:24-26`

Arquivos potenciais `materializacao.py`, `disputa_emissao.py`, teste e registro de autoridade [nao verificado]. [nao verificado]

### (5b) Segunda tabela verbo → dono

**Sim quanto à duplicação.** `ficha.py` tem tradução própria, enquanto `FIO_DO_VERBO` está no juiz dos chamados. `app/colaboradores/services/ficha.py:159-160`, `app/chamados/juizes.py:1894-1910`

Chega à ficha e ao copiloto pela mensageria. `app/colaboradores/services/ficha.py:275-277`, `app/api/views_mensageria.py:1128-1150`

Medir a mesma partição de chamados vivos pela ficha e pelo juiz, contando divergências por colaborador/dia. Divergência funcional e financeira [nao verificado].

Cura potencial em `ficha.py` e teste, sob L-002. `app/docs/LEIS.md:60`

### (5c) Selo de `DONOS_DE_PAUTA`

**Sim.** O teste AST se restringe ao módulo `vigia_fio`, enquanto `DONOS_DE_PAUTA` continua declarado em outro módulo. `app/chamados/tests/test_o261e_f5_alcance.py:324-331`, `app/ponto/services/pautas_dos_discordantes.py:41,157`

Hoje os conjuntos têm os mesmos elementos. A deficiência é de proteção estrutural. `app/chamados/services/vigia_fio.py:150`

Cura em três arquivos, as duas declarações e o teste, condicionada à definição de autoridade da F5C-2 [nao verificado]. [nao verificado]

### (6) Número no drawer do chamado

**A passagem de `fila` à lavra já foi curada.** A publicação serializa a lista e `fora_da_folha` a incorpora ao fio chamado. `app/folha/portas_retencao.py:405-407`, `app/folha/fora_da_folha.py:362`

O drawer usa portas gravadas e rótulos por data. A exibição literal do número permanece [nao verificado]. `app/folha/retrato_folha.py:1178-1205`

Medir `fora_da_folha(com_itens=True, com_motivos_por_dia=True)` e `publicacoes_dos_dias`, agrupando por colaborador/dia e presença de `fila`. `app/folha/portas_retencao.py:358-364`

Possível cura residual em `retrato_folha.py` e teste. Pré-requisito da lavra cumprido. `app/docs/CORTES.md:568`

### (7) Painel versus juiz da porta

A diferença de universos permanece. O juiz exclui silêncio futuro, enquanto a partição preserva chamado com verbo `None`. `app/chamados/juizes.py:1813-1832`, `app/chamados/services/verbos.py:47-52`, `app/chamados/services/painel.py:316-331`

A tarefa também exclui determinados resíduos sem ação exigível. Existe resposta de lei F5C-3 pela lista padrão. Classificar essa diferença como defeito vigente exige conferir o caso com essa resposta. `app/chamados/services/tarefa_do_dia.py:833-844`, `app/docs/RELATO-ARQUIVO.md:48310,48325`

Medir a diferença entre `particionar_verbos(qs_vivos)`, `qs_na_fila` e a porta alcançável, por colaborador/dia. Cura potencial em `painel.py`, `juizes.py` e teste. Efeito financeiro [nao verificado]. [nao verificado]

## 4. LENVIVOS-SOBRAS-ESMERIL

### (2) Teste sem lavra [nao verificado]

**Sim, proteção incompleta.** O teste confirma estado vivo e presença de `CSF_SEM_LAVRA`, sem afirmar explicitamente ausência de retratação nesse cenário. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`

Atinge a cobertura do selo. Cabe completar a asserção no próprio teste, 1 arquivo. Colaboradores e dias de produção não se aplicam à deficiência do teste. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`

### (3) `CSF_SEM_LAVRA` sem alarme

**Sim.** O comando contabiliza essa classe, porém `--alarme` verifica apenas outros dois contadores. `app/ponto/management/commands/supra_juiz.py:234,242-249`

Chega aos crons do suprajuiz. `app/config/crons.py:648,651,655`

Medir pelos julgamentos atuais do suprajuiz e pelo predicado `pode_executar_csf`, agrupando os casos sem lavra por colaborador/dia. `app/ponto/supra_juiz.py:647-664,777-788`

Cabe aviso simples no comando, com teste. Estimativa de 2 arquivos [nao verificado]. Dinheiro afetado [nao verificado]. [nao verificado]

### (4) Censo de leitores incompleto

As referências mudaram. `export.py:1147` é atualmente um campo de competência e `:1228` abre comentário relacionado à prontidão. O reconciliador continua consultando perguntas e seu estado vivo. `app/folha/export.py:1147,1228`, `app/chamados/reconciliador.py:829-849`

A identidade exata dos leitores omitidos na revisão citada permanece [nao verificado].

Cabe refazer o inventário de leitores diretos da lavra, 1 arquivo documental estimado [nao verificado].

### (5) Colaborador sem batida pulado

**Sim.** A seleção usa `Exists` de batidas apuráveis antes de consultar grade e lavra. `app/ponto/management/commands/supra_juiz.py:101-126,214-234`

Chega ao comando agendado do suprajuiz. `app/config/crons.py:648,651,655`

Medir colaboradores ativos excluídos pelo `Exists` na janela real, cruzar os chamados vivos pelo `dia_do_fato` e consultar `pode_executar_csf` para cada célula. Contar colaboradores e dias omitidos. `app/ponto/management/commands/supra_juiz.py:81-115,172`, `app/ponto/supra_juiz.py:777-788`

Cabe corrigir a seleção na origem do comando. Estimativa de 2 arquivos incluindo teste [nao verificado]. Impacto monetário [nao verificado]. [nao verificado]

**Pré-requisito da linha.** O anexo condiciona o tratamento ao ESMERIL-V2. Há referência à pausa em `app/docs/CORTES.md:829`. Cumprimento atual [nao verificado].

## 5. ORFAS-FILA-DO-VERIFICADOR

### (1) Ação ausente do seletor de auditoria

**Sim.** A ação `pergunta_reate_na_emissao` é gravada pelo serviço, mas está ausente de `ACOES`. O seletor usa essa lista, embora o GET aceite a ação literal. `app/chamados/services/disputa_emissao.py:507,515`, `app/core/models.py:285-296`, `app/core/views.py:682-706,729-735`

Alcança o perfil `ver_saude_sistema`. Medir `LogAuditoria` com `acao='pergunta_reate_na_emissao'` e `modelo='PerguntaDisputa'`, relacionando o objeto à disputa, colaborador e dia do fato. `app/core/views.py:682-706`

Cabe incluir a ação no catálogo de auditoria. `app/core/models.py` e teste, 2 arquivos estimados. Dinheiro direto [nao verificado].

### (2) Autoria lida antes do savepoint

**Sim.** `evento()` resolve usuário, ator e IP antes de entrar no `transaction.atomic`. A escrita do evento está protegida, mas a avaliação do usuário pode disparar consulta antes desse savepoint. `app/core/observ.py:110-139`

Alcança eventos de requests e comandos. `app/core/observ.py:96-102`

Medir ocorrências reais de erro na avaliação da autoria em transações e identificar os colaboradores/dias do ato original. A ocorrência histórica pede logs ou reprodução controlada e permanece [nao verificado].

Cabe corrigir a fronteira do savepoint em `app/core/observ.py` e teste transacional. Estimativa de 2 arquivos, sob escritor único e trilha. `CLAUDE.md:24-26`

### (3) Concorrência na foto de exceção

**Sim quanto à janela estrutural.** A fotografia de `materializada_em` é tomada antes do atomic do reate. O caminho da exceção publica a fotografia fora dele. `app/chamados/services/disputa_emissao.py:490-511`

A porta principal possui atomic externo. Há outro chamado à geração na fábrica da célula, cuja proteção completa não foi confirmada. `app/chamados/services/disputa_emissao.py:718-720,769-771`, `app/chamados/services/fabrica_da_celula.py:160-176`

Medir eventos de reate com `valor_depois__falhou=True`, associar pergunta, disputa, colaborador e dia e confrontar com a trilha concomitante. Provar a corrida exige demonstrar um produtor real desprotegido. [nao verificado]

Cura potencial em `disputa_emissao.py` e teste concorrente, condicionada à prova do produtor. Consequência financeira [nao verificado]. [nao verificado]

## 6. PREVISTO-FILA-DO-OPUS

### (1) Edição simultânea à primeira exportação ou transferência

**Sim.** O invalidador consulta a guarda antes do UPDATE, com atomic próprio e sem a trava da empresa que protege a entrega. A transferência de colaborador pode mudar sua empresa. `app/ponto/services/fechamento.py:2019-2031,2053,2069-2081`, `app/folha/export.py:599-618`, `app/colaboradores/views.py:1491-1517`

Alcança a exportação e a edição de postos. `app/folha/views.py:155-158`

Medir mensais com `previsto_em` ou `derivado_em` preenchidos, usando `empresas_com_competencia_guardada`, `competencias_do_fato` e `competencia_entregue(..., registro=True)`. Cruzar edição, transferência e primeira entrega por colaborador/dia. `app/ponto/services/fechamento.py:1932-1944,1962-1988`, `app/folha/export.py:668-706`

A cura cabe na fronteira de concorrência da entrega e invalidação. Estimativa de 3–5 arquivos envolvendo fechamento, exportação, transferência e testes. Pré-requisito explícito de caso real medido. `app/docs/CORTES.md:803`

### (2) Aprovar, reabrir e reabrir período exportado

**Sim.** Permanecem caminhos de escrita nessas operações. `app/ponto/services/fechamento.py:1633-1687,1803-1823`

Chegam por POSTs de edição de folha e pela reabertura de período de administração. `app/ponto/views.py:1459-1511,1540-1573`

Medir empresas guardadas pelo juiz da entrega, mensais aprovados/reabertos e `periodo_trancado`. Cruzar os atos efetivamente registrados na auditoria e expandir pela janela de fechamento. `app/ponto/services/fechamento.py:1835,1932-1944`, `app/ponto/views.py:1479-1480,1570-1573`

Cabe aviso ou guarda na origem dos atos, conforme a lei da competência exportada. `app/docs/LEIS.md:161`

Estimativa de 2–3 arquivos, fechamento, porta e teste. Caso real exigido. `app/docs/CORTES.md:803`

### (3) Carimbo preenchido após saída da guarda

**Sim, risco presente.** Os invalidadores pulam o UPDATE durante a guarda. O teste existente prova uma edição posterior à revogação, deixando sem demonstração a limpeza no instante da saída. `app/ponto/services/fechamento.py:2027-2031,2073-2081`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158-173`

Atinge a prontidão, que lê os carimbos. `app/folha/export.py:1221-1256`

Medir mensais anteriormente guardados, agora livres, com carimbo preenchido, confrontando o gravado com a `grade_do_fechamento`. `app/folha/export.py:1271-1277`

Cabe lista de reconciliação ao DP após medição. Eventual invalidação na saída da guarda toca fechamento, exportação e teste, 2–3 arquivos estimados. A própria saída da guarda tem condicionante. `app/ponto/services/fechamento.py:37-44`

### (4) Mutante do UPDATE fora do savepoint

**Código atual protegido. Lacuna do teste presente.** O UPDATE está dentro do atomic. O teste de erro do UPDATE existente cobre `derivado_em`, enquanto o teste correspondente de `previsto_em` exercita outra falha. `app/ponto/services/fechamento.py:2026-2031`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229-266,287-305`

Cabe completar o teste adversarial, 1 arquivo. Sem impacto direto em produção pelo defeito do mutante. `CLAUDE.md:22-23` [nao verificado]

### (5) Custo em lote sem medida

Existe instrumento de medição em modo leitura para universo da competência e invalidação da frota. Resultado efetivamente medido [nao verificado]. `app/scripts/medir_custo_frota_razao.py:18-64`

Medir tamanho do universo, tempo total e tempo por colaborador, discriminando competência. Zero arquivos para medir com o instrumento existente. `app/scripts/medir_custo_frota_razao.py:52-64`

### (6) Pergunta repetida

**Sim.** A porta pergunta pela guarda e o invalidador volta a perguntar. Há diferença entre a empresa da instância e a FK atual consultada pelo fechamento. `app/ponto/portas/celula.py:118-132`, `app/ponto/services/fechamento.py:1884-1886,2073`

Medir divergência e custo pela modalidade de leitura de `invalidar_mensal_da_frota` e `invalidar_fechamento`, por colaborador/dia. `app/ponto/services/fechamento.py:2053-2081`

Cabe manter a pergunta na autoridade, com ajuste em `celula.py` e teste. Estimativa de 2 arquivos. Falso descarte e dinheiro errado [nao verificado]. [nao verificado]

### (7) Teste com PK fixo [nao verificado]

**Sim.** A fixture fixa `pk=612`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:44-46`

Cabe corrigir no teste, 1 arquivo. Alcance restrito à fixture. [nao verificado]

### (8) Comentário velho

**Sim.** O comentário sobre o significado do snapshot preenchido não reflete a preservação dos carimbos durante a guarda. `app/folha/export.py:1216-1225`, `app/ponto/services/fechamento.py:2019-2031`

Cabe atualizar o comentário na origem, 1 arquiv

[truncado em 20000 de 29648 caracteres]

## 20/12 05:45 · sessao b3ee2e911a8c · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir duplicidade de push e divergencias do BO antes de abrir obra | onde: app/ponto/views.py:2695-2701, app/folha/retrato_folha.py:580-608

## Critério de entrada

A ENTRADA-DE-OBRA exige defeito existente, alcance medido e impossibilidade de resolver por cadastro ou aviso simples. Abaixo de 10 colaboradores, sem dinheiro errado exportado, o destino é cadastro ou lista ao DP. A medição deve chamar a autoridade real. (`CLAUDE.md:233-238`, `app/docs/LEIS.md:59-61`)

Os tamanhos de cura abaixo são estimativas dos arquivos de produção e dos selos pertinentes. O alcance efetivo sem medição fornecida está [nao verificado].

## 1. A4-PUSH-FILA-DO-VERIF-PB2 [nao verificado]

**1.1. Reenvio de ausência rejeitada pela API — SIM.**

- **Já faz?** O serviço reabre a ausência e devolve `_criada=False`, `_reaberta=True`. A API retorna `ja_recebido` quando `_criada=False`, antes de abrir o chamado do DP. (`app/ponto/services/ausencia.py:1550-1558`, `app/api/views.py:1819-1827`)
- **Alcance.** Colaborador autenticado pela API de ausência. Contar registros de auditoria de transição rejeitada para espera, cruzar com `ChamadoColaborador` pelo `ausencia_id` e contar colaboradores e dias distintos usando `dias_da_ausencia`. O dado fornecido de 20/12 informa zero reaberturas e zero colaboradores. Alteração monetária posterior [nao verificado]. (`app/api/urls.py:82`, `app/api/views.py:1656-1661`, `app/ponto/services/ausencia.py:965-985,1176-1185`, `app/ponto/turnos.py:2922-2938`, `linhas.md:1`)
- **Origem e cura.** Fazer a porta API encaminhar também a reabertura pelo serviço canônico. Dois arquivos estimados, `api/views.py` e selo. Pela medição fornecida, **não admite obra agora**. (`app/api/views.py:1819-1827`, `CLAUDE.md:233-238`)

**1.2. Dois pushes na PWA — SIM.** [nao verificado]

- **Já faz?** A abertura do chamado já dispara push quando criado. A view chama a abertura e depois dispara outro push. (`app/ponto/services/ausencia.py:986-989`, `app/ponto/views.py:2695-2701`)
- **Alcance.** Colaborador vinculado autenticado na PWA. Consultar ausências e chamados efetivamente criados pela chave da ausência, contar pessoas e dias por `dias_da_ausencia`. Quantidade de notificações efetivamente entregues [nao verificado]. A duplicidade está na notificação, sem escrita financeira nesse trecho. (`app/ponto/views.py:2615-2623`, `app/ponto/urls.py:66`, `app/ponto/turnos.py:2922-2938`)
- **Origem e cura.** Retirar o segundo disparo da view. Dois arquivos, `ponto/views.py` e `test_push_diz_a_espera.py`. L-001 e L-002. Pré-requisito nomeado [nao verificado]. (`app/docs/LEIS.md:59-60`)

**1.3. Textos de espera escritos à mão — SIM.**

- **Já faz?** A view mantém frases próprias e a materialização escreve `Aguarda aprovacao do DP.` mesmo obtendo o estado inicial pelo juiz. Existe o mapa canônico `ESPERA`. (`app/ponto/views.py:2704-2706,2741-2744`, `app/chamados/services/materializacao.py:1087-1095`, `app/ponto/services/dia_decidido.py:146-149`)
- **Alcance.** Reversão de ausência pelo DP com permissão `editar_ausencias` e materialização da pergunta de declaração de falta. Medir as ausências alcançadas por essas transições, agrupando pelo estado e dias retornados por `dias_da_ausencia`. Efeito financeiro causado pela frase [nao verificado]. (`app/ponto/views.py:2730-2735`, `app/chamados/services/materializacao.py:1064-1081,1882`, `app/ponto/turnos.py:2922-2938`)
- **Origem e cura.** Consumir `ESPERA` a partir do estado real. Dois arquivos de produção e um selo, eventualmente o compositor compartilhado. L-002. (`app/docs/LEIS.md:60`)

**1.4. Link Histórico perde formulário — SIM no caminho de navegação.**

- **Já faz?** O formulário está dentro do painel e o link navega para outra página. O retorno conduz à lista, sem identificação do painel anterior. Perda observada em clique real [nao verificado]. (`app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`)
- **Alcance.** DP com acesso ao painel e permissão `ver_ausencias`. Medir os colaboradores e dias da população devolvida por `_historico_do_colab` e `linha_do_tempo`. Número de edições abandonadas [nao verificado]. (`app/ponto/views.py:2009-2037,3003-3018`, `app/ponto/services/dia_decidido.py:625-656`)
- **Origem e cura.** Preservar o formulário ao abrir o histórico. Um template e selo de navegação. (`app/templates/ponto/partials/painel_ausencia.html:258`)

**1.5. Selo não morde cópia de ESPERA — SIM.**

- **Já faz?** O selo de push verifica frases literais e idempotência, sem alterar o mapa `ESPERA`. Outro teste da família já demonstra a técnica de alterar o mapa. (`app/ponto/tests/test_push_diz_a_espera.py:21-71`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:131-142`)
- **Alcance.** Cobertura de regressão dos emissores de push. Colaboradores efetivamente prejudicados pela insuficiência do selo [nao verificado]. [nao verificado]
- **Origem e cura.** Um arquivo de teste, alterando o mapa durante a prova. Pode integrar a cura dos itens 1.2 e 1.3. L-070. (`app/docs/LEIS.md:99`)

## 2. A4-HISTORICO-FILA-DO-OPUS

**2.1. Espera manual que afirma existir anexo — SIM.**

A numeração mudou. O trecho correspondente está na reversão da rejeição, que compõe a frase manualmente e afirma a existência do documento. A porta, a consulta de alcance e a cura são as mesmas do item 1.3. A frase deve ler o estado e a situação efetiva do documento. (`app/ponto/views.py:2730-2744`, `app/ponto/services/dia_decidido.py:146-149`)

**2.2. Espera escrita no template — SIM.**

- O ramo do painel escreve literalmente `Aguardando o documento`. A porta AJAX exige `ver_ausencias`, com ação condicionada a `editar_ausencias` e `somente_decisao`. (`app/templates/ponto/partials/painel_ausencia.html:341`, `app/ponto/views.py:2075-2097`)
- Medir os colaboradores e dias retornados pelo painel nesse ramo, usando a linha do tempo e o estado real. Efeito financeiro [nao verificado]. (`app/ponto/services/dia_decidido.py:625-656`)
- Cura em `ponto/views.py`, `painel_ausencia.html` e selo, fornecendo ao template a palavra da autoridade. L-002. (`app/docs/LEIS.md:60`)

**2.3. Nome encurtado de licença — SIM.**

- Maternidade e paternidade recebem ambas o rótulo `Licença`. `rotulo_curto` privilegia o catálogo, e o juiz da palavra o consome. (`app/ponto/catalogo/ausencias.py:135-136,161-175`, `app/ponto/services/dia_decidido.py:249-251`)
- Medir os colaboradores e dias desses dois tipos através de `linha_do_tempo` e `rotulo_curto`. O trecho altera apresentação. Efeito financeiro [nao verificado]. (`app/ponto/services/dia_decidido.py:625-656`)
- Cura no catálogo, com ajuste do teste correspondente. Dois arquivos estimados. L-001 e L-002. (`app/docs/LEIS.md:59-60`)

**2.4. Emoji no histórico de atestados — SIM.**

O símbolo aparece quando `alerta_15dias` é verdadeiro. Medir pela seleção de atestados aprovados e pelo cálculo existente de `empresa_paga >= 15`, que utiliza `dias_da_ausencia`. A remoção do emoji exige um template e afeta apresentação. (`app/templates/ponto/historico_atestados.html:12`, `app/ponto/views.py:3012-3018,3045-3065`)

**2.5. Docstring antiga — SIM.**

A docstring descreve o ramo literal anterior. O teste atual verifica a palavra composta pelo juiz. Cura documental em um arquivo. Alcance sobre colaboradores e dinheiro [nao verificado]. (`app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11,36-47`, `app/ponto/services/dia_decidido.py:146-149,674`)

O agrupamento dessas duas linhas A4 consta no anexo. Dependência obrigatória adicional [nao verificado]. (`linhas.md:1-2`)

## 3. BO-ROTULO-FILA-DO-LAUDO-J1

As portas comuns são a lista Cadastro × Realidade, acessível ao perfil `ver_escala`, e a gaveta do colaborador, com `ver_cadastro` e `ver_folha`. A lista também alimenta o vigia. (`app/escala/urls.py:14`, `app/escala/views.py:23,746-766`, `app/colaboradores/urls.py:48`, `app/colaboradores/views.py:981-991,1081-1094`, `app/chamados/services/vigia_fio.py:185-208`)

**3.1. `ec_id` sem leitor — SIM.**

- É produzido por `_vinculos`, mas as ações datadas buscam `ec_do_dia`. Leitor do `ec_id` nesse caminho [nao verificado]. (`app/escala/services/cadastro_realidade.py:873-885,928,1155`)
- Medir os vínculos devolvidos por `_vinculos` e os pares colaborador/dia que chegam à lista com esse campo. Consequência funcional ou financeira direta [nao verificado].
- Cura de limpeza em `cadastro_realidade.py`, um arquivo. L-111 fundamenta a retirada do componente sem leitor. (`app/docs/LEIS.md:139`)

**3.2. `medido_ate` inválido derruba lista — SIM, possibilidade demonstrada no código.**

- O leitor converte a data diretamente por `date.fromisoformat`. O produtor normal grava ISO, e o leitor da lavra aceita o dicionário. Existe teste que espera `ValueError` diante de entrada inválida. (`app/escala/services/cadastro_realidade.py:671-673,1106-1107,1136-1138`, `app/escala/services/esmeril_espelho.py:268-279,405-424`, `app/folha/tests/test_dono_cadastral_do_dia.py:520-554`)
- Pode atingir lista, PDF e vigia, inclusive sua execução por cron. Produtor inválido pelas portas de produção [nao verificado]. Medir com `ler_lavra()` e `avisos_cadastrais_da_linha()`, registrando quais lavras falham e a população de colaboradores/dias correspondente. (`app/escala/views.py:746-766`, `app/chamados/services/vigia_fio.py:185-208`, `app/config/crons.py:1861`)
- Cabe na origem. Validar o aviso na fronteira da lavra e tratar explicitamente a ausência de medida no leitor, revendo o contrato do selo. Dois a três arquivos. (`CLAUDE.md:175-178`, `app/escala/services/cadastro_realidade.py:1136-1138`)

**3.3. Rótulo por data somente em linha com aviso cadastral — SIM.**

- As funções retornam cedo quando não há aviso cadastral. Resumo e gaveta dependem dessa condição para compor os rótulos datados. (`app/folha/retrato_folha.py:580-608,1121-1127,1192-1205`)
- Medir `RetratoFolha.linhas` com tarefas datadas e `avisos_cadastrais_da_linha()` vazio, consultando `_rotulos_dos_dias_publicados`, `portas_e_dias_da_linha` e `o_que_fazer`. Contar pares distintos colaborador/dia. As funções examinadas são leitoras. Dano financeiro [nao verificado].
- Cura na composição do retrato, um a dois arquivos, incluindo selo. L-002. (`app/docs/LEIS.md:60`)

**3.4. C11 ou C14 ao lado de A11 no mesmo dia — SIM.**

- `um_dono_por_dia` conserva etiquetas do mesmo dono. C11 permanece; C14 e A11 têm condições específicas de remoção. O oráculo pode devolver CADASTRO tanto para folga indefinida quanto para ausência de vínculo. (`app/escala/services/cadastro_realidade.py:1314-1325,1342-1347`, `app/ponto/management/commands/e6_oraculo.py:98-99`)
- Medir por `lista()`, agrupando A11 com C11/C14 por colaborador/data e confrontando `dias_na_lista`, que resolve o dono publicado. Separar os casos com vínculo atual dos sem vínculo. (`app/escala/services/cadastro_realidade.py:1205-1215,1380-1387`)
- Cura no serviço da lista e seu selo. Um a dois arquivos. A necessidade de suprimir toda coexistência de causas distintas [nao verificado]. L-040 exige lista única e L-099 separa dado de estrutura. (`app/docs/LEIS.md:90,124`)

**3.5. Lavra antiga mostra agregada e datada juntas — SIM, comportamento deliberado.**

O agregado só é suprimido quando existem metadados suficientes para identificar vínculo e mês medido. O teste exige conservar ambos quando esses metadados são desconhecidos. (`app/escala/services/cadastro_realidade.py:1134-1138,1220-1232`, `app/folha/tests/test_dono_cadastral_do_dia.py:520-554`)

Medir pela `lista()`, encontrando assinaturas A11 agregadas e datadas da mesma população. Cabe um aviso simples de medida desconhecida. Alterar a supressão exige rever o contrato do leitor e o selo, dois arquivos. (`CLAUDE.md:175-178`)

**3.6. Retrato gravado só muda na próxima lavra — SIM, por desenho.**

O comando `lavrar_retrato_folha --apply` grava a fotografia. A gaveta lê o retrato gravado da empresa e competência. Há execução por cron. (`app/folha/management/commands/lavrar_retrato_folha.py:43-79`, `app/config/crons.py:1774`, `app/colaboradores/views.py:1081-1094`)

Medir divergências entre avisos gravados e `avisos_cadastrais_da_linha()` confrontados com o cadastro vigente. O efeito monetário dessa defasagem [nao verificado]. Um aviso de data da fotografia cabe na origem da apresentação. Relavra dirigida envolveria dois a três arquivos e precisa preservar a competência exportada pela L-092. (`app/docs/LEIS.md:127`, `app/folha/retrato_folha.py:1121-1127`)

**3.7. Folga cadastrada sai da lista imediatamente e da gaveta na próxima lavra — SIM.**

- A lista revalida `defeito_folga_nao_definida` do vínculo. A gaveta conserva o aviso gravado no retrato. (`app/escala/services/cadastro_realidade.py:675-694`, `app/escala/models.py:1388-1397`, `app/folha/retrato_folha.py:1121-1127`)
- A porta Plano de Folgas permite o cadastro e sua conclusão chega à competência e ao recálculo, passando pelo juiz de exportação. O atraso do rótulo em si afetar o dinheiro [nao verificado]. (`app/escala/views_plano_folgas.py:132-176`, `app/escala/folgas.py:794-839`)
- Medir avisos gravados cujo vínculo já responde falso a `defeito_folga_nao_definida`, utilizando `vinculos_dos_dias`, `lista()` e `portas_e_dias_da_linha`. Separar competências abertas e entregues.
- O cadastro já dispõe da correção da folga. Para a defasagem, cabe primeiro aviso de frescor; eventual relavra dirigida tocaria `escala/folgas.py`, `lavrar_retrato_folha.py` e `retrato_folha.py`. L-092. (`app/docs/LEIS.md:127`)

Nenhum pré-requisito de outra obra foi nomeado na linha BO. Os itens 3.6 e 3.7 compartilham a decisão sobre atualização do retrato. (`linhas.md:3`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`)

## 4. PORTA-DE-[nome]-LE-A-TRANCA

**SIM.**

- **Já faz?** A porta `PerguntaDisputa.abrir` entra em contrato atômico, resolve o dia, procura pergunta existente e pode criar outra sem perguntar previamente a C20. O juiz `dia_da_pergunta_trancado` já aceita o par colaborador/dia, inclusive no acervo. (`app/chamados/models.py:3424-3440,3467-3473,3497-3505,3534-3583,3673-3687`, `app/chamados/juizes.py:1092-1114,1197-1218`)
- **Portas diretas.** Emissores de disputa e declaração por texto, fábrica de perguntas da célula, triagem de batida e API. (`app/chamados/services/disputa_emissao.py:471,938`, `app/chamados/services/declaracao_texto.py:403,709`, `app/chamados/services/fabrica_da_celula.py:160-176`, `app/ponto/services/triagem_batida.py:747`, `app/api/views.py:757`)
- **Alcance.** O dado fornecido registra 58 casos distribuídos em três colaboradores. Dias distintos e quantos nasceram depois do instante efetivo da tranca [nao verificado]. (`linhas.md:4`)
- **Consulta.** Selecionar perguntas datadas, excluindo conversa. Resolver cada dia pelo juiz e consultar `dias_trancados`/C20 com `acervo=True`. Cruzar a emissão auditada `pergunta_emitida` com o instante da tranca. Contar colaboradores e pares colaborador/dia distintos. A inserção é uma pergunta; consequência posterior no dinheiro e na exportada [nao verificado]. (`app/chamados/juizes.py:1113-1126,1197-1208`, `app/chamados/models.py:3443-3452,3691-3696`)
- **Origem e arquivos.** Perguntar a C20 dentro da porta atômica, antes do nascimento datado, preservando o contrato próprio de conversa. Estimativa inicial de `chamados/models.py` e selo, sujeita ao censo. L-051 preserva o passivo histórico. (`app/docs/LEIS.md:94`, `app/docs/CORTES.md:578`)
- **Pré-requisito.** Censo dos emissores pelo Codex, expressamente nomeado. A linha determina que a construção aguarde. (`linhas.md:4`)

## 5. JUIZ-NOVO-SEM-FRASE-NO-CORTES

**NÃO. Curado nesta árvore.**

As dez entradas estão na fonte `CORTES.json`, incluindo `esta_desligado`, `tem_gps`, `tarefa_do_dia`, `motivo_do_veto` e `porta_alcancavel_do_dia`. O Markdown gerado contém as respectivas frases. (`app/docs/CORTES.json:1729-1792`, `app/docs/CORTES.md:571-580,588`)

A comparação somente leitura do registro com a base do selo encontrou:

- 87 autoridades registradas.
- 33 posteriores à base.
- Zero posteriores sem a frase exigida.

A comparação segue o critério de `bin/tests/test_juiz_novo_tem_corte.sh:27-45`. O selo completo pode escrever arquivos temporários, motivo pelo qual sua execução integral permanece [nao verificado]. (`bin/tests/test_juiz_novo_tem_corte.sh:47-60`)

**Alcance:** portão de registro de autoridades, cuja unidade é juiz registrado. Não há contagem financeira pertinente a este achado. A lei que resolve é L-011. Cura adicional de zero arquivos. (`app/docs/LEIS.md:69`, `CLAUDE.md:70-72`)

## 6. CORTES-RECEBIDO-FORA-DA-PAUSA

**NÃO. Curado nesta árvore.**

Conferi os treze registros marcados com a atualização de 15/11 e confirmei os estados:

- Seis `no ar`.
- Seis `construindo`.
- Um `registrado`.

(`app/docs/CORTES.json:902,909,916,923,1021,1028,1056,1063,1070,1091,1098,1154,1161`)

A consulta somente leitura às funções reais `sem_fatia()` e `atrasados()` devolveu zero cortes sem fatia, 12 atrasados e zero atrasados fora de `COBRE`. (`bin/gerar_cortes.py:60-71,143-151`, `cortes.alarme.pausado:5`)

A pausa antiga ainda declara sua condição de saída. Sua situação efetiva em produção [nao verificado]. (`cortes.alarme.pausado:1-5`)

**Alcance:** alarme e Pauta de sistema. O selo confronta atrasos com a cobertura da pausa. A unidade de contagem é corte. As leis pertinentes são L-060, L-062 e L-079. Zero arquivos necessários para corrigir os treze casos originais. (`bin/tests/test_cortes_registrados.sh:34-68`, `app/docs/LEIS.md:96,98,108`)

O selo completo aponta para a árvore viva por caminho absoluto; a conferência acima utilizou a cópia. (`bin/tests/test_cortes_registrados.sh:11,24,35`)

## 7. DIAPAGO-ABONADOS-ACEITA-NULO

**SIM.**

- **Já faz?** `minutos_abonados` é `FloatField(default=0.0)`. O escritor inicializa os minutos em zero e há coerção do insumo de abono com `float(m or 0)`. (`app/ponto/models.py:354`, `app/ponto/services/dia_pago.py:191-195,319-323`)
- **Alcance.** O fechamento mensal consulta `por_dia_da_grade` e lavra DiaPago. Há também comando de lavra retroativa e porta de recálculo autenticada. O export consome abono do mensal. O dado de 17/12 informa uma pessoa, cinco dias com zero sem ata e zero leitor somando. Dano monetário ou TXT incorreto por causa desses zeros [nao verificado]. (`app/ponto/services/fechamento.py:1333-1337,1461-1474`, `app/ponto/management/commands/lavrar_dias_pagos.py:108`, `app/ponto/views.py:1251-1252,1278`, `app/folha/export.py:1254`, `linhas.md:7`)
- **Consulta.** Selecionar `DiaPago` diário, versão motor, com `minutos_abonados=0`, confrontando cada par colaborador/data com `grade_da_celula` e `por_dia_da_grade` para identificar ausência de ata ou célula. Contar colaboradores e dias distintos. Censar consumidores de `soma_da_competencia`, incluindo o contador da porta de exportação. (`app/escala/services/leitor_celula.py:514-526,547-557`, `app/ponto/services/dia_pago.py:421-437,583-602`, `app/folha/porta_export.py:441-456,514-530`)
- **Origem e arquivos.** É contrato de esquema e escritor. `ponto/models.py`, migration, `ponto/services/dia_pago.py`, selo e leitores censados. Pelo menos quatro arquivos. Deve distinguir ausência de ata de zero decidido e preservar a exportada pela L-092. (`app/docs/LEIS.md:127`)
- **Pré-requisito.** `JUSTIFICATIVA-PAGA-O-PERIODO`, explicitamente nomeado, antes da mudança do campo. (`linhas.md:7`, `app/docs/CORTES.md:629`)

## Quadro final

| Linha e item | Existe hoje | Alcance a medir | Tamanho da cura em arquivos | Pré-requisito |
|---|---|---|---:|---|
| A4-PUSH 1. API | Sim | Zero colabs no dado. Reaberturas/dias (`api/views.py:1819`) | 2 | Entrada de obra não satisfeita |
| A4-PUSH 2. Push duplo | Sim | Ausências com chamado criado (`ponto/views.py:2695`) | 2 | — |
| A4-PUSH 3. Frases | Sim | Ausências/Perguntas por estado (`materializacao.py:1095`) | 3–4 | — | [nao verificado]
| A4-PUSH 4. Histórico | Sim | Painéis com histórico (`ponto/views.py:2037`) | 2 | — |


[truncado em 20000 de 23233 caracteres]

## 20/12 05:45 · sessao bcf6ca0f5daa · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: redesenhar | proximo: medir impacto e encaixar a cura nas autoridades existentes antes de abrir construtor | onde: app/docs/CORTES.md:744

## 1. Julgamento dos cinco bloqueios

O laço disparou corretamente. Os dois laudos registram cinco bloqueios e apontam para `app/ponto/services/veredito_celula.py:349`. A condição da PARADA 3 está satisfeita. `CLAUDE.md:212-219`.

A árvore disponível contém a base anterior ao diff. A função `veredito_celula` ainda começa na linha 349 e recusa a folga. As referências à candidata abaixo correspondem às alterações apresentadas em x_3 e examinadas em x_2. A identidade Git da cópia está [nao verificado]. `app/ponto/services/veredito_celula.py:349,400-401`.

### B1 — Inversão da ordem das travas

**BLOQUEIA.**

- **Na candidata:** existe. A nova aquisição de Empresa antecede Colaborador em todo `trabalhou`, inclusive nos dias de trabalho.
- **Na main:** a declaração de folga já pode adquirir Colaborador → Empresa. A classe de inversão também preexiste contra a revisão de pares. O ciclo específico envolvendo o Resolver nasce do diff.

`app/ponto/services/veredito_celula.py:367` (base), `app/ponto/services/veredito_celula.py:421-425` (candidata), `app/ponto/services/par_relampago_na_lista.py:184-186`.

O produtor de produção está demonstrado pela cadeia:

1. A validação aceita a declaração sob trava do colaborador. `app/chamados/services/validacao.py:589-597,800`.
2. A declaração chama `lancar_folga`. `app/ponto/services/declarar_dia.py:179-194`.
3. A porta relavra as células. `app/escala/folgas.py:306-311,349-360`.
4. Havendo cobrança viva no intervalo, a regeneração tenta adquirir Empresa. `app/ponto/portas/celula.py:270-280`.

A candidata acrescenta um participante ao ciclo de espera e altera a concorrência do dia de trabalho expressamente preservado pelo pedido. Enquadra-se em regressão criada pela volta e bug provado no caminho da fatia. `CLAUDE.md:163-167`, `app/docs/BACKLOG.md:1159`.

Deadlock efetivamente ocorrido em produção [nao verificado].

### B2 — Aprovação e trancamento concorrentes

**BLOQUEIA.**

- **Na candidata:** existe. F6 pode responder aberto, outra transação aprovar a competência e o flip escrever depois.
- **Na main:** a janela concorrente já existe no Resolver de trabalho. A candidata estende o caminho à folga.

`app/ponto/services/flip_batida.py:41-54` (base), `app/ponto/services/veredito_celula.py:478-488` (base), `app/ponto/services/veredito_celula.py:373-393` (candidata).

Os produtores são as portas HTTP de aprovação individual, aprovação em lote e trancamento. Seus escritores carecem da coordenação pelas travas que protegem o novo ato. `app/ponto/views.py:1388-1393,1484-1535`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`.

O fechamento em modo somente leitura também deixa de adquirir as travas condicionadas à escrita. `app/ponto/services/fechamento.py:1105-1139,2178-2187`.

É bug no caminho da nova escrita. A origem anterior do defeito não o torna saldo elegível para fila quando a candidata passa a depender dele. `CLAUDE.md:20-25,163-169`.

Dinheiro efetivamente alterado por essa corrida [nao verificado].

### B3 — FolgaDia e célula editada dão respostas diferentes

**BLOQUEIA.**

- **Na candidata:** existe. O calendário acrescenta o veto `celula.trabalha=True`, enquanto o clique obedece ao `tipo_dia` da grade.
- **Na main:** a divergência entre a foto de folga e a célula já pode existir. A promessa contraditória acompanhada da nova correção de batidas nasce do diff.

`app/escala/utils.py:1244-1253,1992`, `app/colaboradores/services/calendario.py:795-801` (candidata), `app/ponto/services/veredito_celula.py:461-469` (candidata).

Há produtor real. A porta de lançamento cria `FolgaDia`. A edição posterior do feriado escreve `CelulaDia.trabalha=True`, preservando a possibilidade de aplicação do overlay. `app/escala/folgas.py:350-360`, `app/ponto/views.py:3647-3658`, `app/ponto/portas/celula.py:736-756`.

A lei da célula soberana e a autoridade da folga lançada precisam ser respeitadas conjuntamente. O veto exclusivo da tela cria uma segunda resposta e deixa de cumprir a promessa da ação. `app/docs/LEIS.md:60,71,124`, `app/docs/CORTES.md:575`.

Enquadra-se em regressão e descumprimento da entrega obrigatória. `CLAUDE.md:163-166`, `app/docs/BACKLOG.md:1159`.

Incidência da combinação em produção [nao verificado].

### B4 — Paridade calculada sobre universos diferentes

**BLOQUEIA.**

- **Na candidata:** existe. O calendário conta as batidas dos turnos apresentados. O Resolver conta também as apuráveis sem reclamante, atribuídas pelo mapa ao dia civil.
- **Na main:** os dois universos já existem para finalidades distintas. A utilização deles para responder à mesma pergunta de paridade nasce do diff.

`app/colaboradores/services/calendario.py:357-361,437-440,737` (base), `app/ponto/turnos.py:3027-3054,3105-3113`, `app/colaboradores/services/calendario.py:797-801` (candidata), `app/ponto/services/veredito_celula.py:358-367` (candidata).

O contraexemplo das três batidas é produzível pelas portas existentes. Há materialização manual de intervalo, retração administrativa e lançamento de folga. O pareador pode deixar o intervalo sem reclamante e produzir as duas saídas órfãs. `app/ponto/services/veredito_celula.py:448,490-491`, `app/ponto/views.py:3450-3457`, `app/escala/folgas.py:399`, `app/ponto/turnos.py:1378-1383,1501-1502`.

A recusa do ímpar está correta isoladamente. A oferta fundada em outra contagem é a regressão. A autoridade apurável e o mapa por PK já existem. `app/docs/LEIS.md:60,76,124`, `CLAUDE.md:163-166`.

Ocorrência do conjunto exato em produção [nao verificado].

### B5 — Promessa do lote

**BLOQUEIA.**

- **Na candidata:** existe. O checkbox acompanha a ampliação da oferta e a barra continua prometendo trabalho no horário da escala.
- **Na main:** a barra e os checkboxes já existem. Uma folga alcançada pelo Resolver era recusada no `trabalhou`. O sucesso mediante inversão de tipos sob a promessa antiga nasce do diff.

`app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`, `app/ponto/services/veredito_celula.py:400-401` (base), `app/ponto/services/veredito_celula.py:461-474` (candidata).

O produtor é o próprio POST coletivo, que chama o serviço por data. Um lote misto pode materializar marcos no trabalho e inverter tipos na folga. `app/ponto/views.py:3564-3572`.

É regressão da promessa e consequência direta da ampliação do universo selecionável. `CLAUDE.md:163-166`, `app/docs/LEIS.md:60,124`.

Uso desse lote misto em produção [nao verificado].

**Placar do julgamento: cinco bloqueios mantidos.** Nenhum depende exclusivamente de fixture artificial sem produtor de produção. A eventual ausência de ocorrências observadas não elimina os contraexemplos pelo critério escrito do PRINCÍPIO. `CLAUDE.md:163-169`.

## 2. Pedido original versus crescimento do diff

O contrato original está reproduzido em `app/docs/BACKLOG.md:1159`. O aval também explicita proteção das batidas retratadas e intocáveis, RED e idempotência em `app/docs/PROMPTS.md:1666`.

### Partes exigidas pela encomenda

| Parte da candidata | Fundamento |
|---|---|
| Ramo de folga no `trabalhou`, alternância E,S,E,S e recusa explicada do ímpar | PRONTO original. `app/ponto/services/veredito_celula.py:349-371,461-474` (candidata). |
| Uso de `flip_tipo`, autor e motivo determinados | Escritor único e trilha. `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:65`. |
| Preservação das PKs e horários, exclusão das retratadas e proteção das inversões intocáveis | Aval original e universo apurável. `app/docs/PROMPTS.md:1666`, `app/docs/LEIS.md:76`. |
| Lavratura pelo fio existente, inclusive quando já existem tipos em ordem | Veredito administrativo pedido. `app/ponto/services/veredito_celula.py:598-605` (candidata). |
| Ampliação da oferta pelo juiz existente e texto avulso correspondente | `app/docs/BACKLOG.md:1159`, `app/colaboradores/services/calendario.py:96-108` (candidata). |
| RED, controle do dia de trabalho e idempotência | `app/docs/PROMPTS.md:1666`, `CLAUDE.md:22-23`, `app/docs/LEIS.md:138`. |

A extração de `tipos_fora_da_ordem` compartilha uma operação determinada pelo pedido. É compatível com o escritor único e evita duas implementações da alternância. `app/ponto/services/flip_batida.py:10-12` (candidata), `app/docs/LEIS.md:60,65`.

### Partes acrescentadas para responder aos laudos

| Ampliação | Origem e lei aplicável |
|---|---|
| C20 e K6 nas datas do turno e civis, extração de `dias_da_competencia` | B1 de x_1. Proteção da competência e derivação única. L-026, L-085 e PRINCÍPIO. `app/docs/LEIS.md:77,119`, `CLAUDE.md:163-164`. |
| Empresa → Colaborador e releitura da empresa | B2 de x_1. A lei exige consistência do ato e proteção da exportada. A implementação concreta deve obedecer à ordem global existente. `app/folha/export.py:599-665`, `CLAUDE.md:163-174`. |
| Mapa ampliado D−1 a D+1 e comparação integral após os flips | B3 de x_1. Protege atribuição ao dia e coerência. L-085 e L-099. `app/docs/LEIS.md:119,124`. |
| Captura de `tipo_dia` da grade e veto sobre `celula.trabalha` | B4 de x_1. A promessa uniforme é exigida por L-002. O veto adicional específico não decorre da lei e introduz B3 de x_2. `app/docs/LEIS.md:60,71`. |
| Guarda explícita de vínculo histórico válido | B5 de x_1. Protege a jurisdição do ato pela autoridade existente do vínculo. `app/escala/alimentacao.py:280-297,332-342`, `CLAUDE.md:33-36`. |
| Geração de célula, rollback e recompute | Infraestrutura para assegurar a lavratura da própria entrega. A necessidade da integridade decorre da L-007 e L-099. `app/docs/LEIS.md:65,124`. |
| Dublês, registro da medida e catraca de data civil | Consequências das extrações e importações. A lei exige selos que mordem e censo proporcional. `CLAUDE.md:22-23,171-174`, `app/core/tests/test_medida_turno_do_par.py:213,271` (candidata). |

A aquisição de Empresa para **todo** `trabalhou` ultrapassa a fronteira da folga. O pedido preserva expressamente o dia de trabalho. `app/ponto/services/veredito_celula.py:421-425` (candidata), `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:62`.

Há ainda uma decisão de oferta a explicitar. A candidata restringe o último recurso de `folga_trabalhada` ao par fora da ordem. O pedido menciona folga com batida e recusa do ímpar no clique. O registro resumido não determina expressamente essa restrição adicional. `app/colaboradores/services/calendario.py:96-108` (candidata), `app/docs/BACKLOG.md:1159`. Aceitação dessa restrição pelo caso real [nao verificado].

As guardas de competência precisam respeitar a alteração da L-092 pela L-113. Existe autorização geral para recálculo fora da guarda, preservados o TXT anterior e a trilha. O escopo desta obra continua sujeito à PARADA 2 para tocar o gravado exportado. `app/docs/LEIS.md:127,160-161`, `CLAUDE.md:190-192`.

## 3. Ordem das travas e as três saídas

### Censo das entradas relevantes

| Entrada de produção | Ordem observada |
|---|---|
| Resolver avulso e lote, `trabalhou` | Colaborador na base. Empresa → Colaborador → Batida na candidata. `app/ponto/views.py:3514-3519,3564-3572`, `app/ponto/services/veredito_celula.py:367` (base), `:424-425` (candidata). |
| Resolver `faltou` e `justificado` | Colaborador → porta de ausência. A ausência verifica a ordem antes de adquirir Empresa. `app/ponto/services/ausencia.py:84-94`. |
| Declaração interna de falta | Entra exclusivamente pelo `faltou`. `app/ponto/services/declarar_dia.py:213-219`. |
| Declaração de folga | Colaborador → regeneração que pode adquirir Empresa. Alcança também o fechamento do fio. `app/ponto/services/declarar_dia.py:179-211`, `app/ponto/portas/celula.py:270-280`. |
| F1a pelo mesmo POST | Colaborador primeiro. Validação de horário delimitada à pergunta. `app/ponto/views.py:3536-3555`, `app/ponto/services/veredito_celula.py:249-346`, `app/chamados/services/validacao.py:196-204,790-800`. |
| Revisão de pares | Empresas → Colaborador → Batidas. `app/ponto/services/par_relampago_na_lista.py:184-186`. |
| Aprovação individual/coletiva e tranca | Escritores sem a coordenação necessária com o novo Resolver. `app/ponto/services/fechamento.py:1633-1671,1771-1796`. |
| Exportador e fechamento | Autoridade de Empresa anterior ao dono e verificação de precedência. `app/folha/export.py:599-665`, `app/ponto/services/fechamento.py:1105-1139`. |

A ordem interna do fio também precisa ser preservada, Colaborador → Disputa → Chamado → Pergunta. `app/chamados/models.py:3230-3308`.

Chamador de produção de `trabalhou` entrando com Colaborador previamente travado [nao verificado].

### A. Continuar com o escopo integral

Arquivos que a próxima construção teria de alcançar:

- `app/ponto/services/veredito_celula.py`, para a operação nova e sua atomicidade.
- `app/chamados/services/validacao.py`, `app/ponto/services/declarar_dia.py` e a porta de regeneração, nos pontos responsáveis pela ordem inversa.
- `app/ponto/services/fechamento.py` e os chamadores das aprovações e trancas.
- `app/colaboradores/services/calendario.py`, `app/ponto/turnos.py` e a fonte da natureza do dia na grade.
- Os templates avulso e coletivo e os respectivos selos.

Locais responsáveis: `app/chamados/services/validacao.py:589-597`, `app/ponto/portas/celula.py:270-280`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`, `app/colaboradores/services/calendario.py:437-440`, `app/escala/utils.py:1244-1253`, `app/templates/ponto/partials/_veredito_lote_barra.html:10`.

**O que deixa sem cura.** As dívidas de regularização externa, trilha best-effort e efeitos posteriores ao lote permanecem sujeitas a avaliação individual. `app/chamados/services/regularizacao_ext.py:148-166`, `app/core/observ.py:108-151`, `app/colaboradores/services/pos_vinculo.py:67-90`.

**Risco.** A pequena porta humana passa a exigir mudanças em escritores de aprovação, tranca, escala e fechamento compartilhados por outras operações. É especialmente inadequado repetir a ampliação local de guardas enquanto as autoridades correspondentes estão em unificação. `CLAUDE.md:176-179`, `app/docs/CORTES.md:855`, `app/docs/BACKLOG.md:1929,2546`.

### B. Reduzir

Há duas reduções possíveis.

- **Somente avulso:** retirar a nova folga da seleção coletiva, usando a mesma autoridade de oferta. Arquivos mínimos envolvidos são o calendário, o template da grade, o template avulso, a view e o serviço do veredito. Resolve B5, mas deixa B1, B2, B3 e B4 alcançáveis no próprio clique. `app/templates/colaboradores/partials/_calendario_grade.html:155-158`, `app/ponto/views.py:3564-3572`, `app/ponto/services/veredito_celula.py:349` (candidata).
- **Lista ao DP/admin:** manter a base e encaminhar os casos identificados para as portas humanas existentes. É a redução determinada pelo corte posterior quando o impacto medido fica abaixo de dez colaboradores e inexiste dinheiro exportado errado. `app/docs/CORTES.md:744`, `app/docs/LEIS.md:124`.

**O que deixa sem cura.** Na segunda redução, permanece por entregar a automação de um clique do col502. Na primeira, permanecem quatro bloqueios. `app/docs/BACKLOG.md:1159`, `CLAUDE.md:163-167`.

**Risco.** Declarar a obra reduzida e pronta sem provar o critério quantitativo faria o PRONTO desaparecer por uma decisão técnica sem fundamento suficiente. `app/docs/CORTES.md:744`, `app/docs/LEIS.md:62`.

### C. Redesenhar

O desenho deve separar o ato administrativo das correções das autoridades que ele consome.

1. **Dia da batida e universo.** Calendário e Resolver devem consumir a mesma atribuição por PK e o mesmo universo apurável, aproveitando a carga existente. A exibição de marcações conserva seu universo cru, conforme L-025. `app/ponto/turnos.py:2992-3054,3380-3383`, `app/docs/LEIS.md:76`.

2. **Natureza do dia.** Resolver na fonte a combinação da célula editada com a folga lançada. Uma resposta comum alimenta grade, oferta e ação. `app/escala/utils.py:1244-1253`, `app/ponto/precedencia.py:244-269`, `app/docs/LEIS.md:60,71`, `app/docs/CORTES.md:575`.

3. **Competência e concorrência.** Coordenar as portas de declaração, aprovação e tranca pela ordem existente de Empresa e Colaborador, antes da leitura decisória. Revalidar empresa, universo e jurisdição após a aquisição das travas. O caminho interno de falta precisa continuar compatível com a entrada sob Colaborador. `app/folha/export.py:599-665`, `app/ponto/services/declarar_dia.py:213-219`, `app/ponto/services/fechamento.py:1633-1671,1771-1796`.

4. **Ato da folga.** Conservar a alternância, o escritor `flip_tipo` e a lavratura pelo fio. Validar a geometria antes e depois da alteração pela autoridade existente. A comparação exclusiva de PK → data é insuficiente para demonstrar igualdade de papéis, minutos e assinaturas de turnos. `app/ponto/turnos.py:3252-3278`, `app/docs/BACKLOG.md:1159`.

Os arquivos de responsabilidade seriam `turnos.py`, `calendario.py`, `escala/utils.py` e a precedência, as portas de validação e fechamento identificadas acima, `veredito_celula.py` e os templates. O conjunto exato de arquivos de cada fatia depende do encaixe nas obras donas. `app/docs/CORTES.md:842-843,855`.

**O que deixa sem cura.** Até a conclusão das dependências e da porta humana, o col502 continua sem o novo comportamento solicitado. As dívidas independentes seguem a classificação individual do PRINCÍPIO. `app/docs/BACKLOG.md:1159`, `CLAUDE.md:168-170`.

**Risco.** Alterar uma autoridade compartilhada pode atingir outros leitores e escritores. Por isso o redesenho exige o censo da dona, RED pela regra e medição de impacto. `CLAUDE.md:22-23,28-29,171-174`.

## 4. Decisão pela lei viva

**A saída técnica sustentada é redesenhar, condicionada à medição exigida pelo corte posterior.**

A L-001 determina a cura na origem. A L-002 determina autoridade comum entre leitores. A L-099 exige coerência estrutural mesmo diante de dado imperfeito. Os cinco bloqueios demonstram que a candidata encontrou problemas nas próprias fronteiras dessas autoridades. `app/docs/LEIS.md:59-60,124`.

Há dois cortes decisivos.

- **LACO-MEDE-IMPACTO-1712-1530.** Antes da escolha efetiva, é obrigatório medir colaboradores e minutos por competência pela função real. Abaixo de dez colaboradores e sem dinheiro exportado errado, a saída é reduzir para lista ou aviso. `app/docs/CORTES.md:744`.
- **ENTRADA-E-LACO-POR-CLASSE-1912-1600.** Se a solução depende de autoridade cuja entrada ainda está sendo unificada por obra viva, o novo trabalho entra como fatia da dona. `app/docs/CORTES.md:854-859`.

A DIA-DA-BATIDA-JUIZ-UNICO está viva e trabalha precisamente sobre a atribuição e a entrada comum que B4 necessita. O desenho deve ser encaixado nela. A parte de competência precisa ser conferida com a COMPETENCIA-PAGA-UM-JUIZ, também registrada como viva, preservando a distinção das perguntas K6, C20 e F6. `app/docs/CORTES.md:778-783,842-843`, `app/docs/BACKLOG.md:1929,2546`, `app/folha/export.py:668-741`.

### Registro da decisão

`DECIDIDO PELA LEI L-001/L-002/L-099 e CORTES.md:854-859: redesenhar a candidata pelas autoridades existentes | contestavel`

A aplicação definitiva dessa decisão fica condicionada à medida de `app/docs/CORTES.md:744`. O dado fornecido identifica o caso golden, mas não fornece o universo apurado nem os minutos por competência. Limiar de redução [nao verificado].

**Perguntas de lei: 0.** A insuficiência é de medição e de desenho técnico. A regra escrita já determina o destino de cada resultado possível da medição. `CLAUDE.md:193-203,214-229`, `app/docs/CORTES.md:744`.

## 5. Medição pendente e casos RED do redesenho

### Consulta de leitura necessária

O caso col502, 10/10, #35892, está nomeado no PRONTO. Suas batidas, competência, vínculo, estado financeiro e resultado de um clique estão [nao verificado]. `app/docs/BACKLOG.md:1159`.

A consulta para responder ao corte de impacto deve:

1. Obter os colaboradores com batidas por `batidas_apuraveis(None)` e atribuir as PKs aos di

[truncado em 20000 de 24813 caracteres]

## 20/12 05:44 · sessao 96ae4f161be1 · - · - · origem=Ronald (tmux)

O261-E-F5C-FILA-DO-OPUS

- **(1)** Pergunta de lei registrada em `app/docs/RELATO-ARQUIVO.md:48333`. `qs_na_fila` inclui silêncio vencido (`app/chamados/services/painel.py:189-190`), mas a tarefa atual exclui resíduos históricos (`app/chamados/services/tarefa_do_dia.py:833-844`). O juiz anterior conserva a porta (`app/chamados/juizes.py:1948-1959`). Medir pelo `censo_alcance` e pela tarefa do dia, agrupando colaborador/dia. A decisão sobre a regra permanece [nao verificado].
- **(2)** A pergunta consta em `app/docs/RELATO-ARQUIVO.md:48334`. Os conjuntos de donos permanecem duplicados, embora equivalentes (`app/chamados/services/vigia_fio.py:150`, `app/ponto/services/pautas_dos_discordantes.py:41,157`). O selo inspeciona somente o módulo do vigia (`app/chamados/tests/test_o261e_f5_alcance.py:324-331`). A decisão depende do corte previsto na pergunta de lei. Medir pela lista real e pelos censos `vigia_fio.py:296,524`. Três arquivos para unificar a fonte e selar, caso aprovado.
- **(3)** Sim. `app/escala/services/cadastro_realidade.py:287` usa `date.today()` independentemente do instante fornecido à lista (`:1009,1030,1040`). A porta é `cadastro-x-realidade/`, condicionada à ação correspondente (`app/escala/urls.py:14`, `app/escala/views.py:746-766`). Medir pela própria `_jornada_que_mente`, que usa `periodos_do_dia` (`cadastro_realidade.py:270-301`). O diagnóstico cadastral envolve jornada que influencia dinheiro, mas efeito monetário do relógio [nao verificado]. Cura na passagem do dia da borda, em `cadastro_realidade.py` e teste.
- **(5)** A documentação atual distingue o ato de validar, de escritor único, da coluna com vários escritores (`app/docs/JUIZES.md:43-44`), tornando a objeção original parcialmente superada. Materialização usa `p.carimbar` (`app/chamados/services/materializacao.py:2240`), enquanto resposta desfaz a validação e grava trilha (`app/chamados/services/disputa_emissao.py:1704-1715,1743-1753`). A divergência ato/coluna deve ser medida pela autoridade `DecisaoPergunta.composta` e pelo invariante `app/chamados/models.py:5167`. Defeito atual [nao verificado].
- **Dono da ficha.** Sim, existe segunda tradução (`app/colaboradores/services/ficha.py:159-160` versus `app/chamados/juizes.py:1894-1910`). Divergência funcional [nao verificado], pois os vocabulários são distintos. Entrada pelo copiloto (`app/api/views_mensageria.py:1128-1150`, `app/colaboradores/services/ficha.py:275-277`). Medir fichas e partição real por chamado/dia. Cura potencial em `ficha.py` e selo, pela L-002 (`app/docs/LEIS.md:60`).
- **(6)** Curado no requisito de lavra. `app/folha/portas_retencao.py:405-407` serializa `fila`, e `app/folha/fora_da_folha.py:362` publica o dado. O número literal na gaveta [nao verificado], pois a apresentação lê rótulos dos endereços gravados (`app/folha/retrato_folha.py:1178-1205`, `app/folha/portas_retencao.py:477-480`). Medir pela saída de `fora_da_folha` e `publicacoes_dos_dias`, contando dias e colaboradores com fio chamado. Corte `app/docs/CORTES.md:568`.
- **(7)** Diferença de universos confirmada. O verbo None não recebe o véu em `app/chamados/services/verbos.py:47-52`; o painel exclui pelos verbos (`app/chamados/services/painel.py:316-331`), enquanto o juiz usa `qs_na_fila` (`app/chamados/juizes.py:1813-1832`). A opção b foi respondida no relato (`app/docs/RELATO-ARQUIVO.md:48310,48325`), mas a tarefa atual exclui None residual (`app/chamados/services/tarefa_do_dia.py:833-844`). Defeito funcional atual [nao verificado]. Medir a diferença entre as consultas reais, agrupando colaborador/dia, e conferir as saídas da tarefa.

ORFAS-FILA-DO-VERIFICADOR

- **(1)** Sim. A ação `pergunta_reate_na_emissao` é gravada (`app/chamados/services/disputa_emissao.py:507,515`), mas ausente em `ACOES` (`app/core/models.py:285-296`). O seletor lê essa lista, embora a consulta aceite ação literal (`app/core/views.py:682-706,729-735`). Porta auditoria, perfil com `ver_saude_sistema` (`app/core/urls.py:32`, `app/core/views.py:684`). Medir `LogAuditoria` pela ação e modelo, associando objeto à pergunta e ao colaborador/dia. Cura `core/models.py` e selo. Efeito monetário direto [nao verificado].
- **(2)** Sim. Autoria preguiçosa é avaliada antes do savepoint (`app/core/observ.py:110-139`). Uma falha de banco nesse trecho pode comprometer o isolamento do negócio. Frequência e impacto real [nao verificado]. Medição exige falhas observadas e reprodução transacional. Cura em `core/observ.py` e selo, pela L-007 (`app/docs/LEIS.md:65`).
- **(3)** O risco estrutural permanece. A foto precede o savepoint e pode ser publicada após exceção (`app/chamados/services/disputa_emissao.py:490-511`). O chamador principal é atômico (`:718-720,769-771`), e a fábrica tem segunda chamada direta (`app/chamados/services/fabrica_da_celula.py:160-176`). Produtor real concorrente desprotegido [nao verificado]. Medir eventos de reate com `falhou=True`, relacionando pergunta, colaborador e dia e conferindo atos concorrentes. Cura potencial em `disputa_emissao.py` e selo, após provar o produtor.

## 20/12 05:43 · sessao 765c46c5488a · - · - · origem=Ronald (tmux)

**CLOCK-INJECTION-RESTO — existe hoje.** A L-128 exige leitura única do relógio na borda e propagação aos julgamentos. O cadastro e avisos não resolvem a divergência temporal. A cura pertence às portas e aos chamadores. (`app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97-105`).

| Item | Existe | Alcance a medir | Arquivos estimados |
|---|---|---|---:|
| `aplicar_folgas_em_lote` | Sim, residual | Lotes e dias divergentes na virada. A tela já injeta ambos os parâmetros. `app/escala/folgas.py:444-471`, `app/escala/views_plano_folgas.py:236-247` | 1 |
| `reparentar_folga` | Sim | Folgas migráveis cujo limite de competência muda. `app/escala/folgas.py:559-574`, `app/escala/signals.py:204` | 3 |
| `recusa_ancora_futura` | Sim | Âncoras cujo veredito muda entre dois dias consecutivos. `app/escala/models.py:1085-1117` | 3 |
| `escala_auto_executor` | Sim | Propostas automáticas, horizonte futuro e prazo de desfazimento. `app/escala/services/escala_auto_executor.py:24-31`, `:98-108`, `:127-148`, `:155-161` | 3 |
| `apurar_colab` | Sim, residual | Diferença de dias e furos entre os dois tetos. O chamador imediato já injeta hoje. `app/escala/services/furos_diarios.py:18-28`, `:98` | 2 |
| `julgar_vinculo` | Sim | Piso, recusa da âncora e impacto da troca. `app/colaboradores/services/vinculo.py:99-102`, `:162-171` | 6 |
| `_copiar_folga_padrao` | Sim | Diferença entre os dois pares de meses quando o ato atravessa a virada mensal. `app/colaboradores/services/vinculo.py:180-195` | 2 |
| `pos_vinculo` | Sim | Dias julgados, furos e cobranças decorrentes. `app/colaboradores/services/pos_vinculo.py:56-97` | 5 |
| `julgar_celula` | Sim, parcial | Comparar o julgamento com `apply_=False` e dois instantes injetados. A função já conserva o instante no callback. `app/ponto/services/cartorio.py:2414-2426`, `:2437-2444`, `:2491-2494` | 10 |

Nenhum pré-requisito foi nomeado na linha fornecida. As estimativas consideram os chamadores diretos examinados. Incidência em produção e impacto monetário efetivo [nao verificado].

A ordem interna começaria pela propagação nas portas de vínculo e cartório, seguida pelos consumidores de folgas e furos. Há relógios independentes nesses caminhos, inclusive no pós-vínculo expressamente excluído da cura anterior (`app/colaboradores/services/vinculo.py:220-224`).

## 20/12 05:43 · sessao 047cbe3a4d12 · - · - · origem=Ronald (tmux)

**PORTA-DE-[nome]-LE-A-TRANCA — SIM.** A porta datada `PerguntaDisputa.abrir` chega à inserção sem consultar C20. Trava colaborador, recusa desligado, deriva dia do turno, reaproveita identidade existente e cria a pergunta (`app/chamados/models.py:3424`, `3497`, `3534`, `3552`, `3673`). O C20 está disponível em `app/chamados/juizes.py:1092`, com forma em lote e proteção do toque humano em `1198–1218`.

- Emissores diretos datados em `app/chamados/services/disputa_emissao.py:471`, `938` e `app/chamados/services/declaracao_texto.py:403`, `709`. Chegam pelo cartório, triagem de batida, API e comandos retroativos (`app/ponto/services/cartorio.py:1171`, `app/ponto/services/triagem_batida.py:747`, `app/api/views.py:757`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`). Conversa tem porta própria (`app/chamados/models.py:3443`).
- Medição informada de 58 perguntas, três colaboradores, dias distintos [nao verificado]. Consultar perguntas datadas com o juiz C20 em lote, cruzar a emissão registrada em `LogAuditoria` com o fechamento da tranca, contar colaboradores e pares colaborador/dia distintos (`app/chamados/juizes.py:1126`, `1198`, `app/chamados/models.py:3693`, `app/core/models.py:307`). Histórico integral das trancas, efeito financeiro e exportações atingidas [nao verificado].
- Cura estrutural na porta de nascimento, sob trava, antes da inserção, preservando as leis do toque humano e do acervo (`app/docs/LEIS.md:94`, `124`, `app/docs/CORTES.md:578`). Estimativa mínima de dois arquivos, modelo e selo, sujeita ao censo exigido dos emissores. O anexo manda registrar e aguardar o censo.

**DIAPAGO-ABONADOS-ACEITA-NULO — SIM.** Campo não nulo com default zero (`app/ponto/models.py:354`). Lavratura inicializa campos em zero e coage valores ausentes a zero (`app/ponto/services/dia_pago.py:191`, `319`). O retrato da exportada também coage (`app/ponto/services/dia_pago.py:509`, `514`).

- Porta de recálculo autenticada (`app/ponto/views.py:1251`, `1278`), comando `lavrar_dias_pagos` (`app/ponto/management/commands/lavrar_dias_pagos.py:108`) e escritor acionado pelo fechamento (`app/ponto/services/fechamento.py:1461`). O mensal calcula abono antes da lavra (`1333`), e o export lê o mensal (`app/folha/export.py:1254`). Existe soma genérica dos dias pagos (`app/ponto/services/dia_pago.py:583`), consumida pelo contador da porta (`app/folha/porta_export.py:451`, `514`). Efeito monetário efetivo [nao verificado].
- Dado raspado de um colaborador, cinco dias, zero leitor somando. Consultar `DiaPago` diário, versão motor e `minutos_abonados=0`, cruzar com `grade_da_celula` e sua indicação de ausência de célula ou ata vazia, executar `por_dia_da_grade` para distinguir ausência de resposta de zero apurado, contar pares e colaboradores distintos (`app/escala/services/leitor_celula.py:487`, `514`, `547`, `app/ponto/services/dia_pago.py:421`). A marca literal `sem_ata` como campo de DiaPago [nao verificado].
- Cura necessita modelo, migration, lavratura, entrada do fechamento se necessária e leitores/guarda, incluindo `folha/porta_export.py`. Estimativa de pelo menos quatro arquivos e leitores censados. L-095 e L-092 (`app/docs/LEIS.md:115`, `127`). Depende de JUSTIFICATIVA-PAGA-O-PERIODO conforme anexo e `app/docs/CORTES.md:629`. Não abrir agora.

## 20/12 05:43 · sessao c5b30c6fa697 · - · - · origem=Ronald (tmux)

**LASTRO-SALDO-BORDAS**

A consulta de referência é `recusas_de_faixa(pares)`, que encontra recusas por colaborador/dia em lote e preserva o motivo original. Aplicá-la aos universos de cada leitor, agrupando colaboradores distintos e dias por competência. Quantidades reais [nao verificado]. `app/ponto/precedencia.py:309-330`.

| Borda | Existe | Alcance e cura estimada |
|---|---|---|
| Espelho API | [nao verificado] | GET autenticado do próprio colaborador. O espelho já publica recusa em `palavra_dia`, copiada pela API. Alcance fora da janela do espelho [nao verificado]. `app/api/views.py:1307-1336,1371-1374,1566-1568`; `app/ponto/services/espelho.py:326-327`. |
| Feriado | Sim | `espurios(universo())`, cruza dia do chamado com juiz. Recebe eventos e comando; encerra chamados. Tratar recusa no serviço, 1 arquivo + teste. Impacto financeiro [nao verificado]. `app/chamados/services/feriado_reavaliar.py:15-41,44-61,64-89`; `app/ponto/management/commands/reavaliar_ausencias_feriado.py:38-39`. |
| Detectar ausências | Sim | Cron de cinco minutos; juiz estrito no funil de cobrança. Medir candidatos reais à emissão. Tratar no funil, 1 arquivo + teste. `app/config/crons.py:399`; `app/ponto/management/commands/detectar_ausencias.py:623-625`. |
| Abriu e não bateu | Sim | Cron de log, candidatos `mudos`/`recusados`; chamada estrita. Medir candidatos de `com_nomes`, por dia. Serviço + teste. `app/config/crons.py:317`; `app/ponto/services/abriu_nao_bateu.py:94-124`. |
| Faltas de hoje | Sim | Comando `faltas_de_hoje_sem_cobranca`, candidatos após exclusão de batidas e coberturas. Serviço + teste. `app/ponto/services/faltas_de_hoje.py:57-70`; `app/ponto/management/commands/faltas_de_hoje_sem_cobranca.py:15-16`. |
| Deslogados | Sim | `apurar`, dias da lâmpada após cobertura. Serviço + teste. `app/ponto/services/deslogados.py:125-126,163-168`. |
| Sem furo | Sim | `dias_com_furo`, com comando `colabs_sem_furo`. Medir pares da janela examinada. Serviço + teste. `app/folha/services/sem_furo.py:16-36`; `app/folha/management/commands/colabs_sem_furo.py:12-13`. |
| Mensageria | Sim | `grade_do_posto` já captura recusa no buraco e na célula, mas a API só devolve contagens e pares. Medir buracos com campo `recusa`. API + teste. `app/escala/services/semana_do_posto.py:153-160`; `app/api/views_mensageria.py:2136-2154`. |

A validação na origem deve impedir tipos sem faixa e o aviso nomeado atende ao dado histórico. A exceção é lançada pelo juiz em `app/ponto/precedencia.py:104-110,447-465`. Condição para construtor é medição prévia. `CLAUDE.md:233-238`.

**LASTRO-SALDO-CARTA-DE-TROCA**

Sim para cobertura da carta. `_pelo_efeito` filtra apenas pelo status aprovado ou não rejeitado, conforme finalidade. `cobertura_ausencia_periodo` continua expandindo a carta como ausência. A precedência já exclui a carta como fato vencedor, e a porta de troca altera o par de células atomicamente. `app/ponto/turnos.py:2599-2608,2888-2920`; `app/ponto/precedencia.py:450-454`; `app/ponto/portas/celula.py:815`.

Medir a saída de `cobertura_ausencia_periodo` para folha e cobrança com valor `tipo=troca_de_plantao`, cruzando o juiz `fatos_do_dia`, por dia/colaborador/competência. A relevância monetária depende também do catálogo de tipos pagos. `app/ponto/services/fechamento.py:931`. Dinheiro, diária de troca e número de casos [nao verificado]. Cura estimada em `turnos.py` e testes, com consumidor financeiro adicional condicionado à prova.

**LENVIVOS-SOBRAS-ESMERIL**

- **(2) Parcialmente curado.** Teste garante chamado vivo e presença do nome `CSF_SEM_LAVRA`. Quantidade exata e ausência explícita do contador de retratação ainda não são assertadas. Um arquivo de teste. `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134-140`.
- **(3) Sim.** O placar conta o impedimento, mas `--alarme` só exige zero de `FURO_SEM_COBRANCA` e `COBRANCA_SEM_FURO`. Cron executa às 07:31 e verifica às 08:11/08:20. Medir o retorno de `pode_executar_csf(..., motivos=True)` para chamados vivos por célula, contar dias e colaboradores. Corrigir alarme na origem, comando + teste. `app/ponto/management/commands/supra_juiz.py:234-249`; `app/ponto/supra_juiz.py:647-664,777-788`; `app/config/crons.py:648-655`.
- **(4) [nao verificado].** As referências históricas mudaram. `app/folha/export.py:1147` contém `competencia_he`; `:1228` contém comentário de denominador; `app/chamados/reconciliador.py:839` seleciona perguntas e `:849` consulta `pergunta_viva`. Identidade dos leitores históricos e medida de alcance [nao verificado].
- **(5) Sim.** O comando restringe colaboradores ativos por `Exists` de batidas apuráveis no período expandido, pula contagem vazia antes de ler a grade. Medir ativos excluídos pelo `Exists`, com chamados vivos, `dia_do_fato` e `pode_executar_csf` para localizar dias omitidos. Origem no universo do comando, 1 arquivo + teste. `app/ponto/management/commands/supra_juiz.py:81-126,172,214-234`; `app/ponto/supra_juiz.py:777-788`. Dinheiro [nao verificado].

Aplica-se L-061, consumidor lê a lâmpada. `app/docs/LEIS.md:97`. ESMERIL-V2 segue parado, `app/docs/CORTES.md:829`, pré-requisito da linha.

## 20/12 05:43 · sessao 1ff303f7e463 · - · - · origem=Ronald (tmux)

### HJ-073 — Decidir × perfil supervisor

**Existe hoje: sim.** O painel calcula a fila sem receber o usuário e particiona os chamados vivos. A pílula Decidir exibe esse total, enquanto o fio exige permissão por departamento para disponibilizar o formulário. O POST reafirma o veto. `app/chamados/services/painel.py:198-232`, `app/chamados/utils.py:32-72`, `app/templates/chamados/partials/modal_fio.html:692-725`, `app/chamados/services/fio.py:982-996`.

- **Alcance.** Gestores e staff chegam por `app/chamados/urls.py:10,25` e `app/chamados/views.py:27,38-41,756-774`. O anexo informa 29/161 chamados, 23 colaboradores e cinco supervisores sujeitos ao veto, além de 252 chamados sem dia do fato excluídos da medida [nao verificado]. Impacto financeiro efetivo [nao verificado].
- **Medida.** Usar `particionar_verbos(qs_vivos(), agora=T)`, intersectar Decidir com `qs_na_fila(agora=T)`, cruzar cada chamado com `pode_agir_chamado(supervisor,chamado)` e `pode_mover_chamado_no_fio`. Obter o dia com `dias_do_fato` e delimitar a competência com `janela_atual`. Contar chamados, colaboradores e pares distintos colaborador/dia por causa e perfil. `app/chamados/services/verbos.py:30-62`, `app/chamados/services/painel.py:158-190`, `app/chamados/services/fio.py:400-445`, `app/chamados/juizes.py:177-220`, `app/ponto/janelas.py:72-75`.
- **Origem.** Mostrar o departamento responsável já no painel e fazer a contagem corresponder aos atos disponíveis ao perfil. O aviso de restrição já existe no fio. `app/chamados/utils.py:75-83`, `app/templates/chamados/partials/modal_fio.html:721-725`, L-120 `app/docs/LEIS.md:143`.
- **Cura estimada.** 3–5 arquivos entre `services/painel.py`, `views.py`, `services/fio.py`, `painel_gestao.html` e `_lista_resumo.html`. Pré-requisitos expressos no anexo são censo e F0.

### HJ-058-MEDIA-AUSENCIAS

**Origem do passivo: [nao verificado]. Lacuna atual de validação: sim.** `tipo_real_documento` reconhece PDF, JPEG, PNG e HEIC. `normalizar_nome_documento` devolve o arquivo desconhecido inalterado. A criação exclui `documento` do `full_clean`, e o anexo e a reabertura gravam o arquivo sem validar seu conteúdo. `app/ponto/services/ausencia.py:861-901,635-680,1192-1215,1527-1550`.

- **Portas.** PWA do colaborador e lançamento/anexo do DP em `app/ponto/urls.py:57,66,73`, `app/ponto/views.py:2146-2168,2479-2481,2515-2516,2616-2642`. API em `app/api/urls.py:82-83`, `app/api/views.py:1746-1760,1791-1798,3023-3075`.
- **Dinheiro.** A presença do arquivo basta para passar à decisão. A folha considera ausências aprovadas. Um comprovante inválido pode, portanto, anteceder uma decisão financeira, mas dano efetivo ou competência exportada afetada [nao verificado]. `app/ponto/services/ausencia.py:1087-1105,1192-1215`, `app/ponto/turnos.py:2599-2608`.
- **Medida.** Inventariar os arquivos de `MEDIA_ROOT/ausencias`, por tamanho e `tipo_real_documento`, associando os caminhos a `Ausencia.documento` e `documento_referencia`. Separar órfãos e cruzar os associados com `ausencias_do_periodo` por competência, para folha e cobrança, contando colaboradores e dias distintos. Consultar autoria, origem e trilha para atribuir produtor. `app/config/settings/base.py:102-103`, `app/ponto/models.py:782-808`, `app/ponto/turnos.py:2611-2623`, `app/ponto/services/ausencia.py:732-740,1210-1212`, `app/core/models.py:295-307`.
- **Origem.** Após o censo e a definição dos formatos admissíveis, concentrar a validação na gravação central e devolver aviso inteligível pelos chamadores. O isolamento do storage de CI e a limpeza dos arquivos de INSERT recusado já existem. `app/config/settings/ci.py:22-26`, `app/ponto/services/ausencia.py:315-354,688-724,746-750`. L-009 proíbe apagar arquivos usados em produção, `app/docs/LEIS.md:67`. Trava na origem, `CLAUDE.md:175-178`.
- **Cura estimada.** Três arquivos, `app/ponto/services/ausencia.py`, `app/ponto/views.py` e `app/api/views.py`. Pré-requisito é o censo de origem expresso no anexo.

| Linha | Existe hoje | Alcance a medir | Arquivos estimados | Pré-requisito |
|---|---|---|---|---|
| HJ-073 | Sim | Chamados × perfil sem ato, colaboradores/dias | 3–5 | Censo e F0 |
| HJ-058-MEDIA-AUSENCIAS | Sim, lacuna de validação. Origem [nao verificado] | Arquivos associados, órfãos, colaboradores/dias | 3 | Censo de origem |

Nenhuma das duas está liberada para construção independente pelos pré-requisitos expressos no anexo.

## 20/12 05:43 · sessao b6db14d589a2 · - · - · origem=Ronald (tmux)

- **HJ-066 — sim.** Férias e Benefícios continuam nos dois templates, `app/templates/core/dashboard_colaborador.html:154-175` e `app/templates/core/dashboard_colaborador_v2.html:104-113`. A dashboard V2 é a selecionada pela porta atual `/`, e a URL legada redireciona para ela (`app/core/views.py:269-270`, `app/core/urls.py:17-18`). Medir colaboradores autenticados que efetivamente alcançam o ramo sem `ver_dashboard_gestao` e os cards renderizados. Acessos por dia [nao verificado]. Cura em dois templates, somente apresentação, sem pré-requisito técnico nomeado.
- **HJ-068 — sim.** `app/chamados/services/fio.py:448-470` reúne todos os chamados. `app/templates/chamados/partials/modal_fio.html:69-76` os apresenta juntos, inclusive resolvidos. O contador completo já lê `qs_na_fila` (`app/chamados/views.py:929-932`), mas a lista é diferente e o contexto parcial não fornece esse contador (`app/chamados/services/fio.py:706-753`). A porta `/chamados/modal/<id>/` atende staff, DP/RH, gestor e admin TI (`app/chamados/urls.py:42`, `app/chamados/views.py:27-41,907-918`). Censo pela função atual `montar_chamados_fio`, comparando com `qs_na_fila` e `particionar_verbos` (`app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`), agrupando diferenças por colaborador e dia com `dias_do_fato` (`app/chamados/services/juizes_do_dia.py:86-92`). Cura estimada em três arquivos: `services/fio.py`, `views.py` e `partials/modal_fio.html`. Efeito financeiro indireto [nao verificado]. Sem pré-requisito nomeado.
- **HJ-071-NO-APP-NATIVO — sim.** A fonte agora entrega o horário da declaração (`app/ponto/services/espelho.py:322-337`), mas a API descarta os campos de período nas duas montagens do dia (`app/api/views.py:1366-1379,1497-1505,1559-1567`). GET autenticado do colaborador (`app/api/urls.py:81`, `app/api/views.py:1307-1314`). Censo com `_espelho_do_mes` (`app/api/views.py:1295-1304`), contando colaboradores e dias distintos cujo período da declaração é preenchido no espelho e ausente no JSON. Cura de servidor em `app/api/views.py`, leitor nativo [nao verificado]. Pré-requisito HJ-071 registrado como fechado (`app/docs/BACKLOG.md:3452`). Repasse de informação, sem mudança de cálculo.

Aplicam-se origem e testemunha sem derivação própria, medição pela função real e escopo literal (`CLAUDE.md:11-16,28-31`, `app/docs/LEIS.md:60`). Nenhuma dessas curas exige validação cadastral.

## 20/12 05:43 · sessao eb8baa027813 · - · - · origem=Ronald (tmux)

A4-PUSH-FILA-DO-VERIF-PB2 e A4-HISTORICO-FILA-DO-OPUS permanecem com os defeitos de código descritos. Evidências, portas, consultas propostas e arquivos de cura enviados ao coordenador. [nao verificado]

- Reenvio API: defeito existente, alcance medido zero no dado fornecido. Não admite obra pela regra de entrada. `app/api/views.py:1819-1827`, `app/ponto/services/ausencia.py:1556-1558`, `CLAUDE.md:233-238`.
- Outros itens: medir antes da admissão. Priorizar a correção conjunta das frases de espera e a duplicidade de push, com selo que altere o mapa `ESPERA`. `app/ponto/views.py:2695-2706`, `app/ponto/services/ausencia.py:986-989`, `app/ponto/tests/test_push_diz_a_espera.py:21-71`.
- Dinheiro efetivamente alterado ou competência exportada atingida: [nao verificado].

_5466 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
