# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 14:35** · publicado em **30/12/2026 14:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 14:35 · sessao b1d8f1f61ae3 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | canal gravado nao | proximo: rodar a sonda | onde: app/chamados/services/materializacao.py:725

**1. Canal da resposta**

- A pergunta guarda `resposta_colab` e `respondida_em`. A sequência de decisões guarda autor, instante e texto. Nenhuma delas distingue site de aplicativo. `entrada_origem` distingue ato de estoque. (`app/chamados/models.py:3079`, `:4886`, `:4933`)
- O fio recebe a mesma nota pelas duas portas. (`app/chamados/services/disputa_emissao.py:1777`)
- O melhor indício é `LogAuditoria`, ação `resp_pergunta_ok`, exclusiva da API. A ação `resp_pergunta_gravada` é comum às duas portas e à correção administrativa. (`app/api/views.py:2633`, `app/chamados/services/disputa_emissao.py:1764`)
- A ausência do primeiro registro permite estimar o canal site, pois a auditoria pode falhar. A API também aceita autenticação por sessão. (`app/core/auditoria.py:23`, `app/config/settings/base.py:34`)

**2. SONDA**

Recorte pelo instante da resposta vigente, agrupado pela competência do fato, respeitando o corte da empresa. (`app/chamados/models.py:5184`, `app/ponto/janelas.py:72`)

A estimativa substitui somente os marcos consultados pelo crivo, em memória, pelos horários observados do juiz da escala acesa. As demais guardas continuam podendo recusar. (`app/escala/services/escala_descreve.py:57`, `app/chamados/services/materializacao.py:725`)

Script e correlação temporal de cinco minutos ainda não executados. Tenant `juliani` adotado conforme `app/tenants/models.py:8`. [nao verificado]

SONDA-INICIO
import django; django.setup()
from django_tenants.utils import schema_context
from django.db import connection, transaction
from django.utils import timezone
from datetime import date, timedelta
from collections import Counter, defaultdict
from unittest.mock import patch
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados.juizes import pergunta_respondida
from chamados.services import materializacao as mat
from core.models import LogAuditoria
from escala.services.escala_descreve import escala_descreve_a_pessoa
from ponto.janelas import janela_atual
from ponto.turnos import batidas_do_dia_turno
import logging
logging.disable(logging.CRITICAL)

def crivo(p, observado=None):
    # Derivador real. materializacao.py:689,725
    erros = []
    if observado is None:
        ts, _ = mat._ts_tipo_do_plantio(p.disputa, p, erros)
    else:
        with patch.object(mat, '_marcos_da_regua', return_value=set(observado)):
            ts, _ = mat._ts_tipo_do_plantio(p.disputa, p, erros)
    return any('e o default do relogio e nao casa marco do dia' in e for e in erros), ts

def canal(p, r, c):
    # Correlacao por PK, resposta e instante. api/views.py:2633
    t, texto = r.respondida_em, r.resposta_colab.strip()
    logs = list(LogAuditoria.objects.filter(
        modelo='PerguntaDisputa', objeto_id=p.pk,
        criado_em__range=(t, t + timedelta(minutes=5)),
        acao__in=['resp_pergunta_ok', 'resp_pergunta_gravada',
                  'corrigir_resposta_admin']))
    api = [l for l in logs if l.acao == 'resp_pergunta_ok' and
           l.descricao.startswith(f'HX-LOG-RESPOSTA colab={c.pk}: resposta {texto!r} gravada')]
    core = [l for l in logs if l.acao == 'resp_pergunta_gravada' and
            f' resposta={texto!r}' in l.descricao]
    admin = [l for l in logs if l.acao == 'corrigir_resposta_admin' and
             f' para {texto} (antes:' in l.descricao]
    if len(core) > 1 or len(api) > 1 or (api and admin):
        return 'indeterminado'
    if admin:
        return 'admin_indicio'
    if api:
        return 'app_indicio'
    if core and c.usuario_id and core[0].usuario_id == c.usuario_id:
        return 'site_estimado'
    return 'indeterminado'

with schema_context('juliani'), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION READ ONLY')
    grupos, pessoas = defaultdict(Counter), defaultdict(set)
    escalas, batidas = {}, {}
    hoje = timezone.localdate()
    qs = PerguntaDisputa.objects.filter(tipo_resposta='hora').exclude(
        resposta_colab='').select_related(
        'disputa__colaborador__empresa', 'chamado_destino', 'celula'
    ).prefetch_related('decisoes')
    for p in qs.iterator(chunk_size=500):
        if p.resposta_colab.strip() not in mat.RELOGIO_NAO_TOCADO:
            continue
        r = DecisaoPergunta.composta(p)
        if not pergunta_respondida(r) or timezone.localdate(r.respondida_em) < date(2026, 9, 1):
            continue
        recusada, _ = crivo(p)
        if not recusada:
            continue
        c = p.disputa.colaborador
        dia = mat._dia_da_resposta_hora(p.disputa, p)
        comp = janela_atual(dia, c.empresa)[1].strftime('%Y-%m')
        if c.pk not in escalas:
            escalas[c.pk] = escala_descreve_a_pessoa(c, hoje)
        e = escalas[c.pk]
        passa, slot = False, None
        if e['aceso'] and e['observado']:
            recusa_estimada, slot = crivo(p, e['observado'])
            passa = not recusa_estimada
        chave = (c.pk, dia)
        if chave not in batidas:
            batidas[chave] = bool(batidas_do_dia_turno(c, dia))
        origem = canal(p, r, c)
        for k in (comp, 'TOTAL'):
            grupos[k].update({'recusadas': 1, origem: 1,
                'estimativa_passa_crivo': int(passa),
                'estimativa_slot_derivavel': int(passa and slot is not None),
                'sem_batida_no_dia': int(not batidas[chave])})
            pessoas[k].add(c.pk)
        print('PK pergunta, colab', p.pk, c.pk)
    for k, v in sorted(grupos.items()):
        print(k, dict(v), 'pessoas', len(pessoas[k]))
    print('DIFERENCA respostas, pessoas',
          grupos['TOTAL']['recusadas'] - 63, len(pessoas['TOTAL']) - 28)
SONDA-FIM

**3. Outro horário**

Sim. Se o administrador escrever 07:00, o horário estiver fora dos marcos e a pergunta chegar ao crivo, será recusado. A correção administrativa fornece a hora ao mesmo escritor de resposta e chama `validar_pergunta`. (`app/chamados/services/acoes_disputa.py:518`, `:533`, `app/chamados/services/materializacao.py:725`)

- Antes da decisão, a Resolver mostra o motivo da invalidade, retira Confirmar e oferece Outro horário e Não aceitar. (`app/chamados/services/resolver_caso.py:109`, `:126`)
- Ao corrigir, mostra “A gravacao recusou” seguido do erro da porta. A transação da Resolver desfaz a correção, a nota, a validação e qualquer plantio. Resta a resposta anterior e sai o registro da recusa no log. (`app/chamados/services/acoes_disputa.py:545`, `app/chamados/views_resolver.py:660`, `app/core/respostas.py:165`, `app/core/recusa_critica.py:70`)
- No detalhe e no fio legado, a correção pode ficar gravada com sua trilha, embora a batida seja recusada. No calendário, a correção recusada também sofre rollback. (`app/chamados/views.py:596`, `app/chamados/services/fio.py:1147`, `app/ponto/services/veredito_celula.py:340`)

**4. Menor conserto proposto**

- **Aplicativo primeiro.** Exigir `resposta_tocou=1` na API para respostas de hora, como o site, preservando os escapes. Produto em `app/api/views.py:2622`, referência em `app/chamados/views.py:1440`. Testes em `app/api/tests/test_hx_api_estado.py:43` e `app/chamados/tests/test_hx_simetria_toque.py:66`. Teto estimado de 15 linhas de servidor e 50 de teste. Cliente nativo e seu teto [nao verificado].
- Piora dessa opção. Clientes antigos podem deixar de enviar horas até a atualização, e as respostas legítimas de 07:00 fora da escala continuam barradas, inclusive as antigas. (`app/api/views.py:2628`, `app/chamados/services/materializacao.py:725`)
- **Administrador passar.** Em novo aval, registrar a confirmação explícita da hora no ato de resposta da correção administrativa e fazê-la chegar ao derivador compartilhado, inclusive nas leituras históricas. `ato_por` e `ato_motivo` são campos existentes. Produto em `app/chamados/services/acoes_disputa.py:518`, `app/chamados/services/disputa_emissao.py:1742`, `app/chamados/services/materializacao.py:725`, `app/chamados/juizes.py:452`. Teto proposto de 60 linhas de produto e 120 de teste. [nao verificado]
- Piora dessa opção. Uma liberação abrangente poderia plantar respostas de relógio intocado. A exceção deve pertencer à correção explícita daquela resposta. Testes de regressão em `app/chamados/tests/test_hx_crivo_relogio.py:83`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:296`.

**Leitores afetados pelo segundo conserto**

- `_slot_esperado` pode passar de `PLANTIO_SEM_TS` para `SLOT`, alterando o julgamento de lastro. (`app/chamados/juizes.py:455`, `:833`)
- O par do intervalo pode passar a derivar a metade antes recusada. Permanecem as guardas de ordem e paridade. (`app/chamados/services/materializacao.py:242`, `:250`)
- O vigia pode reclassificar `slot_nao_derivavel`, inclusive para a rotina de reparo do passivo. (`app/chamados/services/vigia_carimbo.py:65`, `app/chamados/services/passivo_validado.py:499`)
- Resolver, fio, calendário e explicador passam a refletir a admissibilidade da resposta corrigida pela mesma autoridade. (`app/chamados/services/resolver_caso.py:109`, `app/chamados/services/fio.py:473`, `app/colaboradores/services/calendario.py:164`, `app/chamados/services/explicador.py:129`)

**5. AVISO AO RONALD**

O aval informa 63 respostas de 28 pessoas. A conferência ainda falta. [nao verificado]  
Aplicativo [___], site estimado [___], canal indeterminado [___]. [nao verificado]  
Com a escala acertada, estimamos que [___] passariam pelo crivo. [nao verificado]  
Ainda há [___] respostas em dias sem batida. [nao verificado]  
Hoje até o Outro horário do administrador pode recusar 07:00. (`app/chamados/services/materializacao.py:725`)  
Proponho primeiro exigir o toque no aplicativo e avaliar a liberação da correção explícita. [nao verificado]

Nenhum arquivo alterado. Sonda e testes não executados. O anexo fornecido substituiu o arquivo `x_1_aval.txt`, ausente na cópia. [nao verificado] [nao verificado]

## 30/12 14:35 · sessao f54e97ed1327 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e repetir a verificação | onde: CLAUDE.md:166–170

**1. Os três bloqueios anteriores**
- (a) Fechado. Trava, releitura e novo julgamento antes de encerrar. `app/ponto/services/geofence.py:460–470`
- (b) Fechado quanto ao posto antigo. Resta a mistura entre empresas descrita abaixo. `app/colaboradores/services/colaborador.py:169–178`
- (c) Fechado para alterações posteriores à abertura da gaveta. O token inclui os IDs, mas resta uma corrida durante sua construção. `app/chamados/services/acoes_chamado.py:35–41`

**2–3. Travas**
- Ordem colaborador → disputa → chamado → pergunta. A anotação de batida também começa pelo colaborador. `app/chamados/models.py:3325–3368`, `app/ponto/registro_batida.py:353–355`
- `verificar_geofence` trava o colaborador antes de procurar o chamado vivo. A fusão trava também o chamado. Se o fechamento ganhar primeiro, nasce outro chamado. `app/ponto/services/geofence.py:358–369`, `app/chamados/services/contexto.py:160–163`, `app/chamados/models.py:541`
- Nenhuma espera circular demonstrada nessas portas. Demais caminhos [nao verificado].
- Evento após commit. O comando solta as travas a cada chamado, quando executado sem transação externa. `app/ponto/signals.py:349–350`, `app/ponto/services/geofence.py:459–471`, `app/ponto/management/commands/reconciliar_geofence.py:34`

**4–6. Cadastro, consultas e releitura**
- Chamadas de produção de `salvar_inteiro`: vincular (`posto`), editar (`cadastro`) e transferir (`posto`). As demais operações preservam o posto existente. `app/colaboradores/views.py:443,1634,1694`, `app/colaboradores/services/colaborador.py:35–48,169`
- O token acrescenta uma consulta por GPS. Existe chamada em laço em `fio.py:883`, mas GPS do produtor normal fica fora dos órfãos regularizáveis. `app/chamados/services/disputa_emissao.py:818–827,878–889`, `app/chamados/models.py:4658–4675`
- Teto de 75 permanece. Teste de 3 contra 33 batidas exige custo constante. Execução [nao verificado]. `app/chamados/tests/test_resolver.py:653–654`, `app/chamados/tests/test_resolver_gaveta.py:76–80`
- Sim. O `refresh_from_db()` integral invalida a relação carregada e a recursão consulta novamente o posto. `app/ponto/services/geofence.py:433,462–463`

**7. GPS inteiro**
- Quadro em lote, retiradas riscadas, posto atual e posto de nascimento. Seleção altera mapa, rótulo e ID enviado. `app/chamados/services/resolver_caso.py:188–209`, `app/templates/chamados/partials/_resolver_pessoa.html:84–97`, `app/templates/chamados/partials/_js_resolver.html:848–858`
- Aceite das oito distintas, recusa da escolhida com trilha individual e seleção da vigésima têm testes. Resultados [nao verificado]. `app/chamados/tests/test_resolver_decide.py:98–118`, `app/chamados/tests/test_resolver_atos.py:234–258`, `app/core/tests/test_smoke_resolver_portas.py:312`

**8. Bloqueios pelos caminhos de produção**
- **B1.** A gaveta lê as batidas, o Espelho altera o conjunto e só depois o token consulta novamente. O administrador recebe o quadro antigo com token novo, que passa na confirmação. `app/chamados/services/resolver_caso.py:444–448,215`, `app/ponto/views.py:3530–3549`, `app/chamados/services/fio.py:986`
- **B2.** Transferência entre CNPJs grava posto e empresa novos. Cadastro antigo devolve a empresa anterior e agora conserva o posto novo. A folha lê essa empresa. `app/colaboradores/views.py:1598,1634,1693–1694`, `app/colaboradores/services/colaborador.py:169–178`, `app/folha/services/gestao_fechamento.py:124–145`
- **B3.** Batida de substituição acusa pelo posto efetivo. Transferir a pessoa para perto dessa batida pode encerrar a acusação ainda válida pelo posto da substituição. `app/api/views_core.py:567,662,777`, `app/ponto/models.py:103–105`, `app/ponto/services/geofence.py:258,433–451`
- **B4.** A edição das coordenadas ou raio do próprio posto pode gravar depois do segundo julgamento e antes do fechamento. A trava do colaborador não cobre essa escrita. `app/colaboradores/views.py:1056–1079`, `app/colaboradores/services/estrutura.py:157–176`, `app/ponto/services/geofence.py:461–468`

**9. Processo antigo e fila**
- Sinal aditivo, assinaturas públicas preservadas. O processo antigo pode transferir sem disparar o evento e renderizar template novo sem `gps_batidas`. Ocorrência durante publicação [nao verificado]. `app/colaboradores/models.py:453`, `app/ponto/apps.py:10–11`, `app/templates/chamados/partials/_resolver_pessoa.html:93`, `bin/deploy.sh:2–15`. Fila 1.
- Fila 2. Raiz descartada na reavaliação quando existe lista. `app/ponto/services/geofence.py:409–414`
- Fila 3. Aceite oferecido com zero batidas de pé. `app/chamados/services/resolver_caso.py:216–219`
- Fila 4. Comando omite a nova contagem `recusados_mudou`. `app/ponto/services/geofence.py:470–472`, `app/ponto/management/commands/reconciliar_geofence.py:46–48`

Anexos examinados pelo texto fornecido. Reprodução em execução, frequência em produção e resultado da pista [nao verificado].

## 30/12 14:34 · sessao ba7b79b7fe24 · - · - · origem=Ronald (tmux)

- `app/chamados/tests/test_escala_botao_admin.py:28-51,71-115` — tetos de consultas, igualdade dos totais, escopo e botões. O teste da presença síncrona do quadro precisa acompanhar a carga separada.
- `app/core/tests/test_smoke_escala_botao_admin.py:11-28` — quadro sem caso, nas duas cascas.
- `app/chamados/tests/test_resolver_decide.py:458-478` e `test_resolver.py:589-654` — teto de 75 consultas.
- `app/chamados/tests/test_resolver_gaveta.py:68-85` — GPS com 3 e 33 batidas, custo constante e texto dos contadores.
- `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:59-76` — exatamente oito consultas.
- `app/templates/chamados/partials/_js_resolver.html:80-101,157-161,483-485,493-501` — atualização integral da lista, seleção dos elementos obrigatórios, decremento do contador/plural e troca dos textos após decisão.
- `app/chamados/tests/test_resolver_decide.py:1307-1311,1484,1604` — contratos de fonte e renderização direta do JS. A Folha precisa preservar esses comportamentos na extração prevista em `app/docs/CORTES.md:3780`.
- `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:156-202` — exatamente duas aberturas da gaveta, duas cargas do espelho e um POST, em ordem. A carga do quadro precisa ser identificável separadamente.
- `app/chamados/tests/test_resolver_decide.py:251`, `test_resolver_atos.py:323`, `test_resolver_conversa.py:209,304` e `test_resolver_validacao_lote.py:415-443` — atomicidade e tratamento de falhas.
- `app/core/tests/test_contract_direcao_a16.py:112-118`, `test_contract_import_local_resolve.py:59,97`, `bin/tests/test_import_tardio_contra_o_ar.sh:23-44` — imports e compatibilidade com código no ar.
- `app/core/tests/test_rota_pede_sessao.py:255-268`, `test_contract_template_bem_formado.py:162-186` — nova rota e fragmento entram nos censos existentes.
- `app/docs/RELATO.md:30246,30316,30318,30328,30331,30333` identifica Uniformes, chat, batida recusada e O280 no c58. Interseção exata dos arquivos dessas árvores [nao verificado]. GPS compartilha `resolver_caso.py:188-230,451`, `_resolver_pessoa.html:92-96,184,191`, `resolver.html:74` e o teste `test_resolver_gaveta.py:68-85`.
- Limite de tamanho específico por arquivo [nao verificado]. A Folha tem 498 linhas movidas além das 192 novas e espera decisão sobre teto em `app/docs/RELATO.md:9,30386`.
- Aval compatível com `CLAUDE.md:14-31`, `.claude/skills/cura-e-selos/SKILL.md:12-20`, `.claude/skills/front-ui/SKILL.md:12-17`, `.claude/skills/fila-e-dossie/SKILL.md:33-38` e os cortes expressamente emendados de `app/docs/CORTES.md:3665-3682,3843-3856`. Testes executados [nao verificado].

## 30/12 14:33 · sessao 41b9d7cd7134 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/templates/chamados/partials/_js_resolver_gaveta.html:1

**Diff entregue na cópia, dentro do teto.**

| Linhas | Entregues | Teto |
|---|---:|---:|
| Produto efetivamente novo | 156 | 200 |
| Testes | 295 | 300 | [nao verificado]
| Movimentadas com recuo idêntico | 410 | Isentas |

Contagem contra a BASE, incluindo o novo arquivo `app/templates/chamados/partials/_js_resolver_gaveta.html:451`.

### H-1 a H-8

| Item | Implementação | Referência |
|---|---|---|
| H-1 | Gaveta compartilhada. As 41 funções nomeadas da BASE estão presentes, sem repetição. | `app/templates/chamados/partials/_js_resolver_gaveta.html:447` |
| H-2 | Preservação da coordenação da lista, dos contadores e do avanço. | `app/templates/chamados/partials/_js_resolver.html:559` |
| H-3 | Competência pelo corte da empresa da pessoa, sem filtros adicionais. | `app/chamados/views_resolver.py:514` |
| H-4 | Zero caso com espelho da competência e gaveta aberta. | `app/chamados/views_resolver.py:571` |
| H-5 | Nome abre Resolver conforme permissão. Ficha disponível conforme direito existente. | `app/templates/folha/_gestao_lista.html:35`, `app/templates/folha/_gestao_colunas.html:17`, `app/folha/views_gestao.py:231` e `:340` |
| H-6 | Marca temporária por pessoa e competência, reaplicada após troca HTMX. | `app/templates/folha/gestao.html:51` |
| H-7 | Fechamento devolve o foco ao nome. | `app/templates/folha/gestao.html:71` |
| H-8 | Testes de navegador, fonte, competência, permissões e preservação da lista. | `app/core/tests/test_smoke_resolver_portas.py:249`, `app/folha/tests/test_smoke_gestao_folha.py:627`, `app/chamados/tests/test_resolver_decide.py:1314` |

### Mutantes para certificação

| Teste | Mutante a matar | [nao verificado]
|---|---|
| `test_folha_usa_competencia_da_pessoa_sem_filtros` | Usar o período padrão ou o corte de outra empresa. `app/chamados/tests/test_resolver_gaveta.py:175` |
| `test_folha_zero_caso_carrega_espelho_e_sem_folha_preserva_gaveta` | Retirar o espelho de zero caso, perder `folha` na releitura ou aceitar competência malformada. `app/chamados/tests/test_resolver_gaveta.py:195` |
| `test_folha_zero_respeita_direito_de_abrir_calendario` | Retirar a guarda do calendário. `app/chamados/tests/test_resolver_gaveta.py:217` |
| `test_nome_resolver_respeita_a_mesma_porta_na_lista_e_colunas` | Liberar o nome incondicionalmente ou omitir a permissão no parcial. `app/folha/tests/test_gestao_folha.py:337` |
| `test_nome_abre_resolver_na_competencia_e_marca_ultima_decisao` | Retirar a marca, sua reaplicação ou a devolução do foco. `app/folha/tests/test_smoke_gestao_folha.py:627` |
| `test_conversa_cobranca_e_resposta_incerta_com_zero_nao_marcam` | Marcar após conversa, cobrança ou resposta perdida. `app/folha/tests/test_smoke_gestao_folha.py:714` |
| `test_extracao_conserva_funcoes_sem_repetir` | Apagar ou duplicar uma função da BASE. `app/chamados/tests/test_resolver_decide.py:1314` |
| `test_gaveta_decide_atualiza_contador_avanca_e_fecha` | Retirar a atualização dos contadores ou o avanço. Este é o teste de preservação que deve passar também na BASE. `app/core/tests/test_smoke_resolver_portas.py:249` |

A conferência estática encontrou as 41 funções da BASE e nenhuma repetição. Os tetos existentes de consultas foram preservados nos testes. `app/folha/tests/test_gestao_folha.py:512`

**Certificação pendente:** RED, mutantes, navegador, suíte e contagem efetiva de consultas [nao verificado]. [nao verificado]

**RELATO:** quantidade de pessoas do Admin com zero caso por motivo e empresa [nao verificado].

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver_gaveta.html, testemunha=chamados:resolver_pessoa, RED=test_smoke_gestao_folha e test_resolver_gaveta, quem-mais-le=tela Resolver, juizes novos=0, padrao=Single Source of Truth.

## 30/12 14:32 · sessao 23cb8383066d · - · - · origem=Ronald (tmux)

Item 3 concluído e encaminhado ao agente principal, com referências das portas, efeitos, frases, formulários intermediários e tratamento de GPS. A leitura de `estado_aplicacao_pergunta` já existe e pode ser reaproveitada com zero consultas adicionais. Nenhum arquivo foi alterado e nenhuma medição de banco foi executada.

## 30/12 14:32 · sessao 406ab7adadde · - · - · origem=Ronald (tmux)

Item (4) investigado e entregue ao agente principal, incluindo a lista de 16 motivos, fontes de apresentação, diferença entre lista viva e lavrada, risco de consulta por pessoa e preservação das notas gravadas. Também entreguei a análise estática do crivo de 07:00. Contagens de produção e testes executados [nao verificado]. [nao verificado]

## 30/12 14:29 · sessao db58c61a40fb · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossiê das duas peças | onde: CLAUDE.md:175 [nao verificado]

**1. Regra viva**

- Itens (1) e (2) compatíveis com as emendas expressas sobre o quadro da escala, preservando as permissões dos botões. app/docs/CORTES.md:3671,3848.
- Itens (3) a (6) podem seguir nos limites do aval. O rito atende ao CLAUDE.md:175-178 e à .claude/skills/cura-e-selos/SKILL.md:53.

**2. Registro do juiz**

- A autoridade já está declarada e selada. Não precisa de novo registro de juiz. app/core/juizes.py:1348, app/escala/tests/test_contract_juiz_escala.py:168.
- **Observação 1:** registrar no dossiê fonte, unidade, universo e exclusões da nova contagem, conforme .claude/skills/cura-e-selos/SKILL.md:15.
- **Observação 2:** a maioria é sobre os dias ruins, enquanto M é o total contado. A direção do deslocamento precisa respeitar a distância circular. app/escala/services/escala_descreve.py:43-58, app/escala/regua_defesa.py:393-414.

**3. Textos dos botões**

- **Observação 3:** Confirmar pode apenas encerrar uma pendência quando a batida já existe, ou gravar duas batidas do intervalo. app/chamados/services/materializacao.py:1047-1079.
- **Observação 4:** Outro horário pode sofrer recusa, inclusive pelo crivo dos horários padrão. A porta guarda a resposta original na trilha quando a correção é efetivada. app/chamados/services/acoes_disputa.py:513-546, app/chamados/services/materializacao.py:725-734.
- Autorizar, Dar ciência, Não aceitar e os três atos de GPS estão coerentes com os efeitos descritos. app/chamados/services/resolver_he.py:143-181, app/chamados/services/validacao.py:1087-1130, app/chamados/services/acoes_chamado.py:222-342.

**4. Motivos da disputa**

O catálogo declarado em `DisputaSupervisao.MOTIVOS_CHOICES` contém 16 valores (app/chamados/models.py:1963-1980):

- `orfao_14h`, `saida_sem_entrada`, `colisao_escala`, `ordem_substituicao_invalida`
- `posto_desativado`, `sem_posto`, `em_ferias`, `batida_fora_escala_grave`
- `gps_ausente`, `foto_ausente`, `gps_mock`, `device_comprometido`
- `liveness_indisponivel`, `ancora_ausente`, `intervalo_saida`, `intervalo_volta`

**Demais observações**

- **Observação 5:** preservar a distinção entre horário recebido e resposta considerada válida pelo crivo. app/chamados/services/materializacao.py:717-734.
- **Observação 6:** os selos de apresentação devem cobrir as duas cascas. .claude/skills/front-ui/SKILL.md:16.
- **Observação 7:** medidas de produção, origem das 63 respostas, tempos e situação efetiva do GPS no ar [nao verificado].

## 30/12 14:27 · sessao 0ec2341dda37 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suíte | onde: app/ponto/services/geofence.py:459

- **H-1** — Releitura integral sob a trava, novo julgamento pelo mesmo juiz e registro de `recusados_mudou`. `app/ponto/services/geofence.py:459–478`
- **H-2** — Cadastro antigo preserva o posto vigente. `app/colaboradores/services/colaborador.py:169`
- **H-3** — Token GPS inclui os IDs ordenados das batidas de pé. `app/chamados/services/acoes_chamado.py:35–41`
- **H-4** — Três cenários RED escritos, com os mutantes descritos abaixo.
- **H-5** — Variável intermediária eliminada e asserções agrupadas preservando as verificações. `app/chamados/services/resolver_caso.py:224`, `app/chamados/tests/test_resolver_atos.py:257–268`
- **H-6** — Nenhuma expectativa conflitante encontrada nas chamadas examinadas. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:73–74`, `app/core/tests/test_chave_contas.py:671–678`, `app/chamados/tests/test_resolver_decide.py:1801–1802`

### RED-CERTO

| Teste | Falha esperada na BASE e mutante | [nao verificado]
|---|---|
| `test_reconciliar_geofence.py:174` | Fechamento indevido após entrada da nova ocorrência. Restaurar o encerramento pelo julgamento anterior. |
| `test_reconciliar_geofence.py:159` | Cadastro antigo devolve o posto. Remover a inclusão de `posto` nos reservados. |
| `test_resolver_atos.py:206` | Troca de batidas com quantidade igual permite decisão pela gaveta antiga. Remover os IDs de pé do token. |

Execução dos REDs e mutantes **[nao verificado]**, conforme o rito solicitado.

### Teto medido contra `06e2a58b`

| | Entradas | Teto |
|---|---:|---:|
| Produto | 165 | 165 |
| Testes | 220 | 220 | [nao verificado]

Diff pronto na cópia, sem commit. Sintaxe conferida por AST nos seis arquivos alterados e `git diff --check` sem ocorrências. Suíte pendente de certificação. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 30/12 14:21 · sessao 240a1c9cceb7 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | saldo 1 | cabe nao | proximo: encerrar pelo item (3) | onde: CLAUDE.md:277-281

**1. B1 — Pergunta ressuscitada após transferência**

- **Antigo:** o C20 já consulta a empresa atual. A novidade é o arquivo guardar uma pergunta cujo silêncio pode desaparecer antes da devolução. `app/chamados/juizes.py:1224,1232`.
- **Produtor:** editar cadastro permite mudar empresa mesmo com disputa aberta. Transferir posto tem guarda de disputa. A medida encontrou zero vínculos cruzados e zero trilhas recentes. `app/colaboradores/views.py:1517-1524,1598,1634,1692`; `x_2_medida.txt:5-6`.
- **Estrago:** pergunta de disputa mista reaparece como pendente no aplicativo. Pode voltar a receber resposta. Dinheiro alterado [nao verificado]. `app/chamados/services/pergunta_no_app.py:127`.
- **BLOQUEIA:** existe porta de produção pertinente. Aplica-se também “Duvida bloqueia”. `CLAUDE.md:169-171`.

**Cura proposta — 18 linhas de produto:**

Em `app/chamados/juizes.py:1208`, inserir seis linhas:

```python
    guardados = {}
    ids = {getattr(p, 'pk', None) for p in perguntas or ()} - {None}
    if ids and not acervo:
        for em, pks in CompetenciaArquivada.objects.filter(arquivado_em__isnull=False).values_list('arquivado_em', 'alcance__perguntas'):
            for pk in ids.intersection(pks or ()):
                guardados[pk] = max(em, guardados.get(pk, em))
```

- `:1232` inserir `guardado = guardados.get(getattr(perguntas[i], 'pk', None)) if perguntas else None` e trocar `(fechado, arquivado)` por `(fechado, arquivado, guardado)`. **2 linhas.**
- `:1368` trocar `dias_trancados(pares)` por `dias_trancados(pares, perguntas=perguntas)`. **1 linha.**
- `app/chamados/services/carga_pergunta_viva.py:78` acrescentar os imports `dias_trancados, _dia_de_turno_da_pergunta`. Em `:88` trocar a atribuição por `self._dias_trancados = dict(zip((p.pk for p in perguntas), dias_trancados(` e a continuação `[(p.disputa.colaborador, _dia_de_turno_da_pergunta(p)) for p in perguntas], perguntas=perguntas)))`. Em `:146` trocar o retorno por `return self._dias_trancados[p.pk]`. **4 linhas.**
- `app/chamados/services/raiox.py:165` importar `JSONArray` de `django.db.models.functions`. Em `:168-170`, substituir o EXISTS por:

```python
        arquivo = Exists(CompetenciaArquivada.objects.filter(arquivado_em__isnull=False).alias(mes_absoluto=F('ano') * 12 + F('mes')).filter(
            Q(empresa_id=OuterRef('disputa__colaborador__empresa_id'), mes_absoluto__gte=mes_civil, mes_absoluto__lte=mes_civil + 1) |
            Q(alcance__perguntas__contains=JSONArray(OuterRef('pk')))))
```

- `:175` acrescentar `perguntas=candidatas` à chamada. **5 linhas em raiox.**
- RED: no cenário misto de `app/chamados/tests/test_arquivo_competencia.py:142-162`, trocar empresa pelo POST de cadastro, conferir empresa gravada, C6 avulso, lote, aplicativo e créditos, retornar à empresa original e continuar a prova. **13 linhas propostas.** Execução, dublês e custo adicional [nao verificado]. A cura isolada já excede as sete linhas disponíveis.

**2. B2 — Dois arquivos capturam o mesmo chamado**

- **Novo:** o fechamento antigo recalcula a competência, mas a duplicação de alcance gravado nasce nesta peça. `app/chamados/services/competencia_trancada.py:107,197,281`.
- **Produtor:** arquivar novembro enquanto outro administrador confirma outubro antes de terminar o encerramento. A medida encontrou 19 chamados com perguntas vivas em mais de um mês arquivável. Frequência da corrida [nao verificado]. `x_2_medida.txt:3`; `app/chamados/services/competencia_trancada.py:242,290`.
- **Estrago:** dois alcances guardam o mesmo PK. Devolver um mês pode deixar o chamado retido pelo outro. Há trilha dos atos. `app/chamados/juizes.py:2703-2706`; `app/chamados/services/competencia_trancada.py:286,405`.
- **BLOQUEIA:** “mistura dado em silencio”. `CLAUDE.md:166-167`.

Cura na origem, `app/chamados/services/competencia_trancada.py`, **2 linhas que entram**.

- `:196` trocar a atribuição de `ativos` por `ativos = {(a, m): al.get('chamados', {}) for a, m, al in CompetenciaArquivada.objects.filter(empresa_id=empresa_id, arquivado_em__isnull=False).values_list('ano', 'mes', 'alcance')}`.
- `:204` trocar `if chave not in ativos or calado:` por `if (chave not in ativos or calado) and not any(str(ch.pk) in ids for outra, ids in ativos.items() if outra != chave):`.
- RED: em `app/chamados/tests/test_arquivo_competencia.py:110`, acrescentar pergunta de outubro à disputa. Substituir `:114` por seis linhas que suspendem o disparo, arquivam novembro e outubro, conferem ausência do PK no alcance de outubro e executam o encerramento da geração de novembro. Preservar a prova de devolução em `:124-126`. **7 entram, 1 sai.** Execução [nao verificado].

**3. B3 — Seletor de status devolve chamado individual**

- **Antigo:** a transição humana permite reabrir chamado. A regressão é permitir furar a devolução mensal obrigatória. `app/chamados/models.py:158-174`; `app/chamados/views_arquivar.py:82-83`.
- **Produtor:** seletor do detalhe pelo [nome]. Há 18 trocas históricas, três para aberto. Quantas envolveriam arquivados [nao verificado]. `app/templates/chamados/detalhe_local.html:393`; `app/chamados/catalogo/motor.py:151-157`; `x_2_medida.txt:10`.
- **Estrago:** apaga via e carimbo de encerramento, deixando o estado incompatível com o arquivo. Há trilha. `app/chamados/models.py:290-296,340-347`.
- **BLOQUEIA:** “entrega obrigatoria [...] da fatia nao cumpridos”. `CLAUDE.md:168`.

Inserir após `app/chamados/models.py:162`, **2 linhas**:

```python
            if self.via_encerramento == 'competencia_arquivo':
                raise ValueError('Este chamado saiu com o mês inteiro. Devolva o mês.')
```

RED: em `app/chamados/tests/test_arquivo_competencia.py:214`, acrescentar quatro linhas, login de superusuário, POST em `chamados:detalhe_local` com `novo_status='aberto'`, conferência da recusa no `HX-Trigger` e da via preservada. Execução [nao verificado].

**4. B4 — Arquivar produz escrita financeira**

- **Antigo:** o encerramento pela tranca já dispara o mesmo ouvinte. `app/chamados/services/competencia_trancada.py:338`; `app/chamados/signals.py:143-158`.
- **Produtor:** duas regularizações confirmadas sem batida, ambas de pessoas com disputa aberta. Arquivar a última disputa aberta pode liberar a materialização. `x_2_medida.txt:7-8`; `app/chamados/services/regularizacao_ext.py:117-125,214-228`.
- **Estrago:** cria, corrige ou remove batidas, recompõe turnos e pode recalcular competência exportada. A devolução do arquivo não desfaz isso. `app/chamados/services/regularizacao_ext.py:67-94,133-156`; `app/ponto/registro_batida.py:201-236`; `app/ponto/services/fechamento.py:707-713`; `app/chamados/services/competencia_trancada.py:389-423`.
- **BLOQUEIA:** entrega obrigatória da regra (b) do contrato. Alteração monetária efetiva [nao verificado]. `x_4_contrato.md`, seção 6; `CLAUDE.md:166-168`.

**Cura direta — duas linhas:**

- `app/chamados/signals.py:143` trocar `if raw or created or not instance.fechada_em:` por `if raw or created or not instance.fechada_em or getattr(instance, 'motivo_fechamento', '') == 'competencia_arquivo':`.
- `app/chamados/services/becos.py:22` acrescentar `and getattr(ch, 'via_encerramento', '') != 'competencia_arquivo'` ao retorno. O beco pode fechar ordinariamente antes do encerramento da disputa pelo arquivo. `app/chamados/models.py:358`; `app/chamados/services/becos.py:58-63`.

**Ao devolver:** C6 vivo reabre a disputa e o futuro fechamento ordinário retoma a regularização. Se C6 deixou de estar vivo, a regularização pode ficar confirmada sem novo gatilho. As portas de confirmação procuram estado `aguardando`. Incidência [nao verificado]. `app/chamados/services/competencia_trancada.py:420`; `app/chamados/views_regularizacao.py:201-205`.

**Há outros caminhos**, que exigem fechar mais quatro linhas:

- `app/chamados/signals.py:167` aplicar a mesma guarda de motivo do `:143`. S144 pode materializar carimbos e emitir evento indireto. `app/chamados/services/materializacao.py:2610-2637`.
- `app/chamados/signals.py:388` trocar `if raw or created:` por `if raw or created or instance.via_encerramento == 'competencia_arquivo':`. O filho encerrado pode acordar reconciliação financeira. `app/chamados/reconciliador.py:647-668`.
- `app/chamados/signals.py:202` trocar a leitura por `instance._b5_status_antes, instance._b5_via_antes = ChamadoColaborador.objects.filter(pk=instance.pk).values_list('status_local', 'via_encerramento').first() or (None, None)`.
- `:224` trocar `if candidato:` por `if candidato and getattr(instance, '_b5_via_antes', '') != 'competencia_arquivo':`. O evento da devolução pode chegar ao reconciliador depois do cartório calado. `app/chamados/reconciliador.py:1698-1712,1780-1804`.

RED direto: ampliar `app/chamados/tests/test_arquivo_competencia.py:241-257` com regularização confirmada e item de batida. Confirmar arquivo, executar callbacks entre encerramento do chamado e disputa, conferir motivo, zero batidas, regularização confirmada e disputa reaberta ao devolver. **16 entram, 2 saem.** Provas adicionais das demais cascatas [nao verificado].

**5. B5 — Mistura de versões no pouso** [nao verificado]

- **Novo:** importação tardia antiga passa a exigir modelo novo e a gaveta exige rota nova. `app/chamados/services/competencia_trancada.py:37`; `app/ponto/services/fechamento.py:1812,1832`; `app/chamados/urls.py:44`.
- **SALDO de código, zero linhas.** Falta recibo do degrau 1 nas três cascas já aquecidas, inclusive saída dos avulsos sobreviventes. O protocolo informado cobre essa necessidade. Resultado efetivo [nao verificado]. `bin/deploy.sh:302-307,330-351`; `CLAUDE.md:167-168`.

**6. Fila 3 — O teste cai** [nao verificado]

A diferença exigida de uma chamada fica zero, pois as portas chamam `_marcos_do_periodo`. Execução [nao verificado]. `app/chamados/tests/test_e4b_c4_orm.py:135-138`; `app/chamados/juizes.py:1227`.

Trocar em `app/chamados/tests/test_e4b_c4_orm.py`, **6 linhas**:

- `:48,158` — `from ponto.services import fechamento` → `from chamados import juizes`.
- `:57,174` — `fechamento.periodo_trancado` → `juizes._marcos_do_periodo`.
- `:95,187` — `mock.patch.object(fechamento, 'periodo_trancado', side_effect=periodo)` → `mock.patch.object(juizes, '_marcos_do_periodo', side_effect=periodo)`.

**Conta e decisão**

Em `app/chamados/tests/test_arquivo_competencia.py`, identifiquei 16 linhas recuperáveis sem retirar asserções:

- B2 — quatro linhas vazias `:4,10,21,25` e reunir as asserções `:100-101,118-119`. Economiza 6.
- B3 — reunir as asserções de `:115-117,125-126,155-156`. Economiza 4.
- Fila 3 — reunir em tuplas as asserções de `:169-170,233-234,387-388,401-402,404-406`. Economiza 6.
- B1 e B4 — cortes equivalentes restantes, preservando todas as provas, [nao verificado].

**Produto:** 393 + 18 + 2 + 2 + 6 = **421/400**.  
**Teste:** 500 + 46 − 3 − 16 = **527/500**, antes das provas adicionais de B4. Certificação final [nao verificado]. [nao verificado]

**DECISÃO:** encerrar esta peça pela saída do item (3). Usar a gaveta existente e a lista ao DP. A operação dos 166 chamados pela tranca antiga já tem aval próprio. `CLAUDE.md:270-281`; `app/chamados/views_arquivar.py:60,185`; `x_3_aval.txt:1`.

PERGUNTAS DE LEI: 0

## 30/12 14:20 · sessao 6bd093bdaab5 · - · - · origem=Ronald (tmux)

**B4 bloqueia.** Arquivar fecha disputa e dispara a materialização de regularizações confirmadas. A via antiga da tranca já tinha esse efeito. Há duas regularizações potencialmente alcançáveis na medida fornecida. O cruzamento efetivo com os meses arquiváveis permanece [nao verificado]. `app/chamados/services/competencia_trancada.py:338`, `app/chamados/signals.py:135-158`, `app/chamados/services/regularizacao_ext.py:214-232`.

O conserto direto exige duas linhas de produto.

- `signals.py:143`: acrescentar `or getattr(instance, 'motivo_fechamento', '') == 'competencia_arquivo'` à guarda.
- `services/becos.py:22`: acrescentar `and getattr(ch, 'via_encerramento', '') != 'competencia_arquivo'` ao predicado `_resolv`.

A segunda linha impede que a relavra S2 feche a disputa por `veredito` entre o encerramento do chamado e o da disputa, escapando da primeira guarda. `app/chamados/models.py:357-366`, `app/chamados/veredito_lavrado.py:288`, `app/chamados/signals.py:255-266`, `app/chamados/services/becos.py:58-63`.

Ao devolver, a disputa reabre se houver pergunta viva. O posterior fechamento ordinário retoma a regularização. Se nenhuma pergunta continuar viva, existe risco de regularização confirmada permanecer sem gatilho. As três portas de confirmação exigem estado `aguardando`. `app/chamados/services/competencia_trancada.py:419`, `app/chamados/models.py:2738-2745`, `app/chamados/views_regularizacao.py:201`, `app/api/views.py:2997`, `app/api/views_core.py:1302`.

Outras cadeias condicionais incluem reconciliação do pai, carimbos S144 e evento da célula emitido na devolução. Sua incidência real está [nao verificado]. Suprimir também essas cadeias exigiria pelo menos quatro entradas adicionais. `app/chamados/signals.py:162-181,219-243,386-405`, `app/chamados/reconciliador.py:647-668,1698-1712`.

O RED pelas portas existentes, incluindo captura dos callbacks entre fechamento do chamado e disputa, foi entregue ao agente principal. Execução [nao verificado].

## 30/12 14:18 · sessao 2e2905379fd7 · - · - · origem=Ronald (tmux)

**B1 — BLOQUEIA.** A tranca antiga já julgava pela empresa atual, mas o novo arquivo guarda perguntas que deveriam continuar caladas até a devolução. O cadastro permite trocar empresa inclusive com disputa aberta (`app/colaboradores/views.py:1517-1524,1598,1634`). A pergunta de disputa mista pode retornar como pendente (`app/chamados/juizes.py:1224,1644,1717-1718`, `app/chamados/services/pergunta_no_app.py:127`). Zero casos observados no dado fornecido não demonstra ausência do produtor. Aplica-se `CLAUDE.md:167-171`.

A correção proposta ao pai alcança o C20 avulso e em lote, a carga C6 e o crédito da Central, com 18 linhas de produto e 13 de teste. Execução e custo [nao verificado]. [nao verificado]

**B3 — BLOQUEIA.** A transição antiga permite reabrir chamado fechado pelo [nome]. O arquivo novo exige a devolução do mês inteiro (`app/chamados/catalogo/motor.py:151-157`, `app/chamados/views_arquivar.py:82-83`). A porta do detalhe apaga a via e o carimbo de encerramento (`app/chamados/models.py:158-174,290-296`), com trilha (`:340-347`). A regra aplicável é a entrega obrigatória da fatia (`CLAUDE.md:168`).

Inserir duas linhas em `app/chamados/models.py` após a linha 162:

```python
            if self.via_encerramento == 'competencia_arquivo':
                raise ValueError('Este chamado saiu com o mês inteiro. Devolva o mês.')
```

O teste pelo POST real, com superusuário, exige quatro linhas e foi entregue ao pai. A devolução mensal continua usando `reabrir`, porta distinta. Execução [nao verificado]. [nao verificado]

## 30/12 14:16 · sessao 8661b8c6ab32 · - · - · origem=Ronald (tmux)

**B5 — Medida de pouso, zero linhas adicionais.** O caminho de importação tardia já existia (`app/ponto/services/fechamento.py:1812,1832`; `app/chamados/management/commands/encerrar_por_competencia_trancada.py:21`). A incompatibilidade com o modelo novo é desta peça (`app/chamados/services/competencia_trancada.py:37`). O degrau 1 precisa estar carregado nas três cascas e a rota mensal disponível antes da publicação do template (`app/chamados/urls.py:44`; `app/templates/chamados/partials/_busca_arquivados.html:9`). Avulsos sobrevivem ao HUP (`bin/deploy.sh:302-307`). O recibo que comprova o aquecimento e saída dos avulsos está [nao verificado]. A prova do deploy em shell novo (`bin/deploy.sh:375-381`) não basta para atestar a memória de todos os workers.

**Fila 3 — Cai por leitura estática.** O seletor `dias_trancados` passou a executar `_marcos_do_periodo`, inclusive o SQL UNION (`app/chamados/juizes.py:1227,1249-1257`). A diferença exigida de uma chamada ao antigo `periodo_trancado` fica zero (`app/chamados/tests/test_e4b_c4_orm.py:135-138`). Execução [nao verificado].

Trocas mínimas em `test_e4b_c4_orm.py`, seis linhas que entram:

- 48 e 158: `from ponto.services import fechamento` → `from chamados import juizes`
- 57 e 174: `periodo_real = fechamento.periodo_trancado` → `periodo_real = juizes._marcos_do_periodo`
- 95 e 187: `mock.patch.object(fechamento, 'periodo_trancado', side_effect=periodo)` → `mock.patch.object(juizes, '_marcos_do_periodo', side_effect=periodo)`

Conservam-se as asserções de contagem e SQL. Espionar `tranca_viva` seria inadequado, pois ela retorna um QuerySet e o SQL ocorre posteriormente (`app/ponto/services/fechamento.py:1855-1859`).

## 30/12 14:14 · sessao aa3f2e421ac9 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir a volta dos tres consertos | onde: CLAUDE.md:277 [nao verificado]

O aumento do teto e a volta adicional estão expressamente autorizados. A regra de APETITE fica atendida (x_1_aval.txt:1, anexo; CLAUDE.md:277–281).

Os três consertos respeitam a origem, o juiz único e o escritor único (CLAUDE.md:11–28; app/docs/CORTES.md:4024–4029).

**Observações**

1. Os anexos foram lidos pelo texto fornecido. Registro do novo aval na cópia: [nao verificado].
2. A previsão de 165/218 cabe no novo teto. Contagem efetiva após construção: [nao verificado].
3. Registrar a conferência verde pelo rito vigente (CLAUDE.md:239–241). [nao verificado]
4. Preservar o PRONTO original, a sonda do caso de origem e o censo proporcional dos escritores (CLAUDE.md:46–49,176–178; app/docs/CORTES.md:4030).
5. Antes da suite do c58, cumprir a conferência de importação tardia e os censos de cada elo (app/docs/CORTES.md:4061).
6. O estoque permanece para depois do deploy, primeiro sem gravar, com as recusas contabilizadas (app/docs/CORTES.md:4018).

Nenhuma nova pergunta de lei identificada (CLAUDE.md:203–209).

## 30/12 14:14 · sessao c12881d33c24 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar aval e abrir RED | onde: app/docs/CORTES.md:3785

O teto emendado pelo anexo x_1_aval.txt:1 respeita o apetite da obra e mantém uma volta. CLAUDE.md:277.

O rito previsto respeita a mão única, inclusive a leitura final após a suíte certificada. CLAUDE.md:175; .claude/skills/cura-e-selos/SKILL.md:50.

**Observações**

1. Corrigir no dossiê e no RED a proposta de filtro por motivo. Prevalece a abertura sem filtro do anexo x_1_aval.txt:1.
2. As estimativas de 192 linhas de produto, 275 de teste e 498 movimentadas ainda precisam de confirmação no diff. [nao verificado] [nao verificado]
3. Preservar a guarda `pode_abrir_resolver` e o direito existente à ficha. app/colaboradores/mixins.py:368; app/templates/folha/_gestao_lista.html:34.
4. A medida de pessoas com zero caso continua devida, sem barrar a fatia. app/docs/CORTES.md:3781. Resultado [nao verificado].
5. Incluir na montagem do comboio os testes de importação tardia e os censos já existentes. app/docs/CORTES.md:4061.
6. Anexos conferidos pelo texto fornecido. Registro da emenda de 30/12, hash da cópia e pré-requisitos no ar [nao verificado].



## 30/12 14:07 · sessao a07486acee99 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir os cinco achados e repetir a pista | onde: app/chamados/services/competencia_trancada.py:338

**1. Cura anterior**

- B1 fechou no percurso original. O encerramento consulta o dia guardado antes do silêncio. `app/chamados/juizes.py:2703`, `app/chamados/models.py:1886`.
- B2 fechou. A devolução relê o motivo da disputa sob trava e reabre pelo C6. `app/chamados/services/competencia_trancada.py:419`.
- B3 fechou na porta pedida, com a frase literal “Este chamado saiu com o mês inteiro. Devolva o mês.” `app/chamados/views_arquivar.py:82`.
- Fila 1 fechou para o chamado transferido. A devolução usa o PK guardado, independentemente da empresa atual. `app/chamados/services/competencia_trancada.py:399`.
- B4 permanece aberto, conforme o item 6.

**2. Alcance**

- Arquivar novamente soma os registros. Devolver desativa o instante. Novo arquivamento substitui o alcance anterior. `app/chamados/services/competencia_trancada.py:279`.
- Nascimentos ordinários encontram a guarda do arquivo. `app/chamados/models.py:1019`, `:1257`, `:3595`.
- **Bloqueio 1.** Após transferência, a pergunta guardada pode voltar a viver antes da devolução. O C20 usa a empresa atual e ignora o argumento `perguntas`. A consulta do app volta a apresentá-la. `app/chamados/juizes.py:1153`, `:1224`, `app/chamados/services/pergunta_no_app.py:70`.
- **Bloqueio 2.** Entre calar novembro e encerrar seus chamados, arquivar outubro pode capturar o mesmo chamado. A listagem recalcula sua competência após calar novembro. O chamado fica preso a dois arquivos. `app/chamados/services/competencia_trancada.py:197`, `:204`, `app/chamados/juizes.py:2703`.
- **Bloqueio 3.** [nome] ainda consegue devolver um chamado individual pelo seletor de status do detalhe. A transição consulta a recusa de reabertura somente para desligados. `app/templates/chamados/detalhe_local.html:393`, `app/chamados/services/acoes_chamado.py:381`, `app/chamados/models.py:167`, `app/chamados/catalogo/motor.py:151`.

**3. Corridas**

- Processo de geração antiga recusa pelo instante, inclusive sob a trava do chamado e da disputa. `app/chamados/services/competencia_trancada.py:212`, `app/chamados/models.py:1886`, `:2300`.
- Dois administradores serializam o estado pela trava da empresa. A janela entre confirmação e encerramento permanece, conforme bloqueio 2. `app/chamados/services/competencia_trancada.py:243`, `:290`.
- Resposta ordinária relê o C6 sob trava e recusa após o silêncio. `app/chamados/services/disputa_emissao.py:1663`, `:1694`.
- Batida pode resolver o chamado nesse intervalo. O encerramento relê o status e confere as perguntas vivas. `app/ponto/signals.py:246`, `app/chamados/models.py:1881`, `:1892`.
- **Fila 1.** A declaração de horário pode reutilizar pergunta calada sem carimbo e aceitar resposta que ficará escondida até a devolução. `app/chamados/services/declaracao_texto.py:268`, `:460`, `app/chamados/juizes.py:1737`.

**4. Consultas**

- `periodo_trancado` preserva o filtro financeiro. `dias_trancados` conserva uma consulta por empresa e competência, mediante UNION. `app/ponto/services/fechamento.py:1849`, `app/chamados/juizes.py:1249`.
- `carga_da_vida` conserva a tranca dos fatos e corrige a conversa que compartilha seu dia civil. `app/chamados/services/carga_pergunta_viva.py:146`.
- **Fila 2.** A Central ganha um EXISTS correlacionado por pergunta. Consultas adicionais por linha na tela [nao verificado]. `app/chamados/services/raiox.py:168`.

**5. Dinheiro**

- **Bloqueio 4.** Arquivar fecha disputa e dispara, após o commit, a retomada de regularização externa confirmada. A porta pode gravar batidas mesmo em competência trancada, recompor turnos e disparar recálculo financeiro. `app/chamados/services/competencia_trancada.py:338`, `app/chamados/signals.py:135`, `app/chamados/services/regularizacao_ext.py:67`, `:228`, `app/ponto/nucleo.py:62`, `app/ponto/registro_batida.py:282`. Alteração efetiva de exportação [nao verificado].

**6. Subida**

- **Bloqueio 5 (B4).** Worker antigo da UI pode importar tarde `competencia_trancada`, cujo topo exige `CompetenciaArquivada` ausente da memória antiga. Aprovar ou reabrir período engole o erro e informa sucesso, deixando a fila sem tratamento. `app/chamados/services/competencia_trancada.py:37`, `app/ponto/services/fechamento.py:1812`, `:1832`, `app/ponto/views.py:1402`, `:1596`.
- O processo avulso também importa esse módulo dentro de `handle`. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:21`.
- A gaveta nova com resolvedor antigo produz `NoReverseMatch` e exibe HTTP 500. `app/templates/chamados/partials/_busca_arquivados.html:9`, `app/chamados/urls.py:44`, `app/templates/core/_drawer_generico.html:29`.
- `raiox` já carrega no início das três cascas, pela cadeia de signals. Outra queda específica do core ou cron periódico [nao verificado]. `app/chamados/apps.py:8`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver.py:20`.

**7. Testes** [nao verificado]

- Os cinco dublês citados preservam as verificações de comportamento ou contagem. `app/chamados/tests/test_e1_v9.py:428`, `test_n1_perguntas_do_app.py:68`, `test_f5_v3_guarda_sob_trava.py:348`, `test_e4b_c4_tranca_memoria.py:42`, `app/ponto/tests/test_resolver_passa_na_frente.py:151`.
- **Fila 3.** O ORM ainda espiona `periodo_trancado` em duas portas desviadas para `_marcos_do_periodo`. A asserção de diferença de uma consulta tende a falhar. `app/chamados/tests/test_e4b_c4_orm.py:95`, `:136`, `:187`. Execução [nao verificado].

**8. Frases**

- **Fila 4.** A prévia promete devolução mesmo sob tranca financeira. A busca continua rotulando o arquivo mensal como “Historico”. `app/chamados/views_arquivar.py:275`, `app/chamados/services/competencia_trancada.py:385`, `app/templates/chamados/partials/_busca_arquivados.html:58`.

Resultado da pista, sete mutantes e reprodução executada dos achados [nao verificado].

## 30/12 13:59 · sessao 372d1d735e75 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: rodar suíte de medida | onde: CLAUDE.md:176 [nao verificado]

1. **Bloqueio fechado por leitura.** `tranca_viva` foi injetada e importa o `ponto.models` do ambiente isolado. `app/chamados/tests/test_e4b_c4v14_memoria.py:76,108`, `app/ponto/services/fechamento.py:1855`.
   - `Linhas` implementa `.filter()` e `.first()`. Falta `.none()`, mas o juiz descarta antecipadamente colaboradores sem empresa. `app/chamados/tests/test_e4b_classe_e_memoria.py:167,171,201`, `app/chamados/juizes.py:1174`.

2. **Destaque correto por leitura.** O DOM simulado agora representa o elemento criado pelo HTML real. A atualização da lista preserva o fio. `app/folha/tests/test_os6_botao_do_dia_c6.py:237`, `app/templates/chamados/painel_gestao.html:419,499,508`.
   - Uma nova abertura invalida legitimamente a anterior. Um POST HTMX atrasado também poderia retirar o elemento durante a espera. Essa corrida permanece [nao verificado]. `app/templates/chamados/partials/modal_fio.html:50`.

3. **MAPA correto.** A redução vem da retirada do pendente sobre o aviso de não lido em `app/core/juizes.py:823`. O registro de `app/core/selo_js.py:37` é independente. Os números 105 e 34 conferem. `app/docs/MAPA.md:229,230,241`.

4. Nenhum outro caso de nome novo ausente identificado. A extração de `cobrarMassa` já fornece `atualizarListaCentral`. A de `atualizar_posto` não entra no ramo Exigente. `app/chamados/tests/test_e5b_cobrar_massa.py:95,104`, `app/ponto/tests/test_cadastro_futuro_c3.py:192`, `app/colaboradores/services/estrutura.py:164`.

5. O anexo x_6 altera somente dois testes e o MAPA. `app/chamados/tests/test_e4b_c4v14_memoria.py:76`, `app/folha/tests/test_os6_botao_do_dia_c6.py:237`, `app/docs/MAPA.md:103`. Comparação independente com o Git [nao verificado].

Execução dos testes, regeneração do MAPA e suíte completa [nao verificado]. [nao verificado]

## 30/12 13:54 · sessao cc593498ada1 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/folha/tests/test_os6_botao_do_dia_c6.py:237

- **T-1.** `fio-carregando` recebe `isConnected: true`. `app/folha/tests/test_os6_botao_do_dia_c6.py:237`
- **T-2.** `tranca_viva` é extraída pelo corpo real. O módulo isolado atende ao import e `Linhas` suporta `.filter().first()`. `app/chamados/tests/test_e4b_c4v14_memoria.py:76`, `app/chamados/tests/test_e4b_classe_e_memoria.py:163,171,201`.
- **T-3.** Esperados preservados nos dois testes. [nao verificado]
- **T-4.** Nenhuma outra extração incompatível encontrada na busca textual.

**Mutantes para o Code**

- Remover a atribuição de `alvo.style.boxShadow`. `app/templates/chamados/painel_gestao.html:519`
- Remover o filtro `reaberto_em__isnull=True`. `app/ponto/services/fechamento.py:1859`

**Diff entregue:** duas linhas substituídas, saldo zero, zero linhas de produto. `git diff --check` sem erros.

Suíte e mutantes [nao verificado]. [nao verificado]

## 30/12 13:54 · sessao d1c38bb6161d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/models.py:5653

Diff pronto na cópia, sem commit. [nao verificado]

- **I-1.** `CompetenciaArquivada` subiu ao topo. `tranca_viva` permanece tardio pela A16. `app/chamados/juizes.py:14,1250`.
- **I-2.** Os dois nomes entraram no rodapé existente. Removidos os quatro imports acusados. `app/chamados/models.py:5653`.
- **I-3.** Os cinco modelos subiram ao topo do serviço. Nenhuma substituição de classe incompatível encontrada nos testes examinados. `app/chamados/services/competencia_trancada.py:37`.
- **I-4.** Imports da view elevados. O serviço não importa a view. `app/chamados/views_arquivar.py:19,21`.
- **I-5.** Dublês ajustados, com as asserções dos quatro testes preservadas por comparação AST. [nao verificado]

| Teste | Local | [nao verificado]
|---|---|
| E4B memória | `test_e4b_c4_tranca_memoria.py:42,51` |
| E1 | `test_e1_v9.py:428` |
| N1 | `test_n1_perguntas_do_app.py:68` |
| F5 | `test_f5_v3_guarda_sob_trava.py:348` |

O teste da carga antecipada passou a interceptar o nome importado pela view. Enxuguei oito linhas da prova do arquivo mensal, preservando suas 122 asserções. `app/chamados/tests/test_arquivo_competencia.py:311`.

**I-6 — Ordem de carga**

- `models` primeiro. Define as classes, chega ao rodapé e carrega `juizes`, que encontra os modelos definidos. `app/chamados/models.py:41,4889,5653` e `app/chamados/juizes.py:14`.
- `juizes` primeiro, com ambos os módulos frios. Seu import carrega `models`, cujo rodapé tenta consumir `juizes` ainda parcialmente inicializado. Esse ciclo de carga a frio já existia na BASE. A inicialização normal do Django carrega os modelos pelo registro de apps. `app/config/settings/base.py:22`. Execução efetiva [nao verificado].

**Imports tardios restantes do x_2**

| Nome | Local |
|---|---|
| `tranca_viva` | `app/chamados/juizes.py:1250` |
| `VIA_COMPETENCIA_ARQUIVO` | `app/chamados/services/disputa_emissao.py:2191,2268` |
| `VIA_COMPETENCIA_ARQUIVO` | `app/ponto/services/cluster_espurio.py:104` |

Ambos os nomes existem em `ab9ef19b23ed17b8feff3d2af0ca140cfd3fdf5f`.

**Teto contra ab9ef19b**, medido por `git diff --numstat`, excluindo `app/docs/`.

| Categoria | Antes | Agora | Teto |
|---|---:|---:|---:|
| Produto com migration | 392 | 385 | 392 |
| Testes | 499 | 500 | 500 | [nao verificado]

**RED e mutantes para o Code**

- Reintroduzir o import tardio de `CompetenciaArquivada` em `_marcos_do_periodo`. O selo deverá acusá-lo contra o degrau 1. `app/chamados/juizes.py:1249`.
- Substituir o corpo de `_marcos_do_periodo` por `return None`. A asserção de tranca do E1 e as contagens de E4B, N1 e F5 deverão falhar nos locais indicados acima.

Execução dos RED, mutantes, selo e suíte [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0.

## 30/12 13:50 · sessao 8a0769cf78ec · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir dublê da tranca e verificar suíte | onde: app/chamados/tests/test_e4b_c4v14_memoria.py:76

**Elo 1 — Gestão de Campo**

- Pode subir antes de Uniformes. Usa cadastro, vínculos, contas e situação exibida, sem dependência identificada dos modelos novos. `app/core/views_supervisao_campo.py:43,55,204,238`.
- O campo opcional `peca` só entra no filtro quando declarado pelo leitor. `app/core/filtro.py:70,182`.

**Elo 2 — Central limpa**

- **Saldo 1.** Correta a classificação da diferença de negrito no histórico. O leitor por pessoa considera a cobrança viva e o leitor por chamado considera suas mensagens. A diferença é visual, sem perda de mensagens ou gravação. `app/chamados/services/painel.py:238,318,383,515`. `CLAUDE.md:166`.
- **Saldo 2.** A página própria do fio já deixava as mensagens sem carimbo pelo DP, inclusive por contrato explícito de teste. O detalhe carimba somente a leitura pelo colaborador. É comportamento anterior à volta. `app/chamados/tests/test_paridade_fio_modal_f8.py:73,79`, `app/chamados/views.py:263,784`.
- **Fila de implantação.** Sim, um processo com modelo antigo carregado que importar o painel novo pode receber `FieldError` ao consultar `abertura_lida_dp`, antes da gravação do placar. `app/core/management/commands/lavrar_badge_navbar.py:24,40,93`, `app/chamados/services/painel.py:240`.
- Comando `lavrar_badge_navbar --apply`, orçamento de 210 segundos, disparo a cada 300 segundos. `app/config/crons_duracao.json:37`, `app/config/crons.py:436`.
- O envelope registra a saída, abre aviso de cron quebrado e encerra com o código do erro. Uma corrida posterior bem-sucedida encerra o aviso. `bin/cron_run.sh:11,27,38`. Ocorrência efetiva no merge [nao verificado].

**Elo 3 — Arquivo por mês**

- Em produção, com empresa, conserva filtro e `.first()`. Sem empresa, `.none().first()` devolve `None`, como antes. `app/ponto/services/fechamento.py:1849,1855`.
- **Bloqueia 1.** O teste extrai isoladamente `periodo_trancado`, que agora precisa de `tranca_viva` ausente do ambiente. A execução desse corpo dará `NameError`. `app/chamados/tests/test_e4b_c4v14_memoria.py:76`, `app/chamados/tests/e4_apoio.py:14,19`. A suíte verde é obrigatória pelo `CLAUDE.md:176`. Execução [nao verificado].
- `VIA_COMPETENCIA_ARQUIVO` não tem consumidor identificado e está fora de `VIAS_ENCERRAMENTO`. Portanto, sua declaração não altera lista, contagem ou vigia. `app/chamados/catalogo/motor.py:93,94`.

**Elo 4 — Uniformes**

- Lista, histórico e gaveta usam a leitura de Uniformes. A prioridade Exigente pertence a esse elo. `app/colaboradores/views_uniformes.py:42,108`, `app/colaboradores/services/uniformes.py:141,162`.

**GPS retirado**

- Os testes da Central ainda usam casos GPS existentes. `app/chamados/tests/test_central_rapida.py:56,86,139`, `app/chamados/tests/test_smoke_central_limpa.py:96`.
- Permanecem textos e chamadas da implementação anterior de GPS. `app/chamados/services/resolver_caso.py:194,443`, `app/ponto/signals.py:331`. Não identifiquei dependência das alterações retiradas nos quatro diffs fornecidos.
- Mensagens de commits, hash Git, suíte executada e produção [nao verificado]. [nao verificado]

## 30/12 13:43 · sessao 3e417eeacbf1 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | degraus 2 | linhas do degrau 1 8 P e 0 T | proximo: separar tranca_viva e VIA_COMPETENCIA_ARQUIVO | onde: app/ponto/services/fechamento.py:1852

**1. Os 16 sítios, por nome novo**

| Nome | Sítios acusados no x_1 |
|---|---|
| `tranca_viva` | chamados/juizes.py:1250 |
| `CompetenciaArquivada` | chamados/juizes.py:1251,2702; chamados/services/competencia_trancada.py:193,210,236,375; chamados/views_arquivar.py:245 |
| `chamado_em_mes_arquivado` | chamados/models.py:1019,1258,1466,1887 |
| `VIA_COMPETENCIA_ARQUIVO` | chamados/services/disputa_emissao.py:2191,2268; ponto/services/cluster_espurio.py:104 |
| `chamados_por_mes` e `operar_arquivo` | chamados/views_arquivar.py:246 |

Cadeia de dependências:

- `tranca_viva` + `CompetenciaArquivada` → `_marcos_do_periodo` → `dias_trancados`. app/chamados/juizes.py:1227,1249-1258.
- `dias_trancados` + `CompetenciaArquivada` → `chamado_em_mes_arquivado` e `chamados_por_mes`. app/chamados/juizes.py:2700-2711; app/chamados/services/competencia_trancada.py:188-206.
- `chamados_por_mes` → `medir_arquivo` → `operar_arquivo`, que também precisa do disparador ampliado. app/chamados/services/competencia_trancada.py:208,216,257,292.
- A constante da via é independente dessa cadeia. app/chamados/catalogo/motor.py:93.

**2. Degrau 1 e ordem de carga**

O mínimo estrito para o selo é um nome, `tranca_viva`. Recomendo dois para preservar os testes que executam isoladamente os corpos de `disputa_emissao`. Mover a constante ao topo exigiria adaptar esses testes, com o teto já cheio. app/chamados/tests/test_e4b_classe_e_memoria.py:370-390; app/chamados/tests/test_os6_relogio_memoria.py:58-62.

Degrau 1:

- `tranca_viva` e a delegação de `periodo_trancado`. app/ponto/services/fechamento.py:1849-1859.
- Somente a atribuição de `VIA_COMPETENCIA_ARQUIVO`. app/chamados/catalogo/motor.py:93.

O único import tardio do primeiro degrau é `PeriodoFechado`, que o corpo anterior já importava. Zero acusações previsto contra o dado x_1. Execução efetiva do selo [nao verificado].

No degrau 2, subir ao escopo de módulo:

- `CompetenciaArquivada` em `juizes.py`, na lista que já importa os modelos. app/chamados/juizes.py:14-17.
- `chamado_em_mes_arquivado` e `competencia_do_chamado` no **rodapé existente** de `models.py`. As classes já estão definidas quando esse import carrega os juízes. app/chamados/models.py:5657-5659; app/chamados/juizes.py:14-17.
- Os modelos usados por `competencia_trancada.py`. Seu topo depende de `fecho_runtime`, cujo topo tem apenas biblioteca padrão. app/chamados/services/competencia_trancada.py:36-41; app/chamados/services/fecho_runtime.py:7-9.
- `CompetenciaArquivada`, `chamados_por_mes` e `operar_arquivo` no topo da view, depois do import dos modelos. O serviço não importa a view no topo. app/chamados/views_arquivar.py:19-25; app/chamados/services/competencia_trancada.py:36-41.

Isso é mudança real da ordem de carga, expressamente autorizada em app/docs/CORTES.md:2421.

`tranca_viva` precisa permanecer tardio em chamados, pela A16. app/core/tests/test_contract_direcao_a16.py:112-122.

**3. Efeito do degrau 1 sozinho e contratos**

- `tranca_viva` já terá leitor, `periodo_trancado`. Conserva filtro e `.first()`. Sem empresa continua retornando `None` pelo leitor. app/ponto/services/fechamento.py:1849-1859.
- A constante fica disponível, sem ampliar as vias aceitas. Nenhum fechamento novo é habilitado. app/chamados/catalogo/motor.py:93-95; app/chamados/models.py:283.
- A tabela fica para o degrau 2. Modelo, migration e registros de família e porta devem subir juntos. app/chamados/models.py:41-48; app/chamados/migrations/0066_competencia_arquivada.py:1-22; app/core/portas.py:59,252.
- `VIAS_ENCERRAMENTO`, rótulos do vigia e seu teste ficam juntos no degrau 2. Os testes comparam conjuntos exatos. app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:211,236-250,355-367.
- CHECK de vias não consta na declaração do modelo. O campo é `CharField` e o motor valida a via. app/chamados/models.py:78,127-138,283. Schema efetivo de produção [nao verificado].
- Choices e portas de exceção da disputa acompanham a migration e suas guardas no degrau 2. app/chamados/models.py:2065-2074,2089-2092,2242.
- Juízes C14, C20 e K7 já estão registrados. A extração de `tranca_viva` conserva K7. app/core/juizes.py:309,315,354; app/chamados/tests/test_contract_juiz_chamado.py:24-46.
- Modelos e portas são conferidos por app/core/tests/test_censo_escritas.py:312,354 e app/chamados/tests/test_chokepoint_chamado_gate.py:374-416.
- O codinome RBAC já existe na prova da peça. app/chamados/tests/test_arquivo_competencia.py:32; app/core/tests/test_contract_intake.py:47-55.
- Os campos da tabela nova não casam com o padrão nominal do inventário pessoal. app/chamados/models.py:41-48; bin/sombra_regras_pessoais.py:193-196; bin/tests/test_inventario_pessoal_no_commit.sh:46.

**4. Corte e teto**

- D1: hunk `@@ -1849,10 +1849,14` de fechamento, 7 adições, mais a constante do motor, 1 adição. **8 P e 0 T**.
- D2: todo o restante de x_2, incluindo a ampliação do motor, a migration inteira, os escritores, as telas e a troca do sinal. app/chamados/catalogo/motor.py:94-95; app/colaboradores/models.py:6; app/ponto/apps.py:9-10.
- Pelo teto informado de 400 P, sobram 392 P antes das realocações. Os imports descritos acima economizam linhas. Nenhuma linha do D1 precisa ser adicionada novamente no D2.

**5. Testes** [nao verificado]

D1 executa os testes já existentes da tranca e do contrato de vias. app/ponto/tests/test_marco_da_competencia.py:41-51,120-128; app/chamados/tests/test_contract_status_nucleo.py:49-61.

Os testes novos da peça pertencem ao D2, inclusive a rota, o vigia e a consulta unificada. app/chamados/tests/test_arquivo_competencia.py:64-81,292-297.

**Achei três incompatibilidades ainda presentes na prova do D2:**

- O teste em memória extrai `dias_trancados` sem fornecer `_marcos_do_periodo`. app/chamados/tests/test_e4b_c4_tranca_memoria.py:40-50.
- Dois testes ainda simulam ou contam `periodo_trancado`, que deixa de ser chamado pelo juiz ampliado. app/chamados/tests/test_e1_v9.py:425-430; app/chamados/tests/test_n1_perguntas_do_app.py:67-72.

O teto final de 500 T, após esses acertos, permanece [nao verificado].

**6. Volta atrás**

- Reverter D1 com D2 no ar quebra a referência à constante e o import de `tranca_viva`. app/chamados/catalogo/motor.py:95; app/chamados/juizes.py:1250.
- Reverter D2 primeiro preserva os dois nomes do D1. Se já houve arquivamento, o revert não devolve os chamados encerrados. A devolução precisa ser tratada enquanto a porta existe e pode ser impedida pela tranca financeira. app/chamados/services/competencia_trancada.py:285-292,388-389.
- O revert de código tampouco desfaz automaticamente a migration. bin/deploy.sh:295.

**7. L-111**

A lei trata da função que perdeu seu último chamador. `tranca_viva` já nasce com chamador real. A constante aguarda seu consumidor. app/docs/LEIS.md:139; app/ponto/services/fechamento.py:1852.

A publicação em duas etapas está prevista no Expand-Contract e tem precedente explícito no próprio comboio anterior. app/docs/PLANO-PADROES.md:88-95; app/docs/RELATO.md:27535,27546.

**8. Número mínimo**

Um degrau de nomes e outro com o restante, portanto **dois comboios**. O import tardio de `tranca_viva` impede um comboio único pela A16 e pela comparação com o ar anterior. bin/import_tardio_contra_o_ar.py:168-200; app/core/tests/test_contract_direcao_a16.py:112-122.

**9. PERGUNTAS DE LEI: 0.** app/docs/CORTES.md:2421; app/docs/PLANO-PADROES.md:88-95.

_8823 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
