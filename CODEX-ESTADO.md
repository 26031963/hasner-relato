# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 21:42** · publicado em **27/12/2026 21:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 21:42 · sessao 14cdd34b9498 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 811396a994d23b04957c87523a145201d5ba7880 | proximo: juncao | onde: app/core/runner_quarentena.py:92

1. **Subtestes.** O substituto conserva ID, texto, descrição e tipo de falha. Falhas e erros seguem pela mesma chamada ao resultado remoto, sem chamada duplicada nem supressão de exceção. `app/core/runner_quarentena.py:72-95`
   - O R-1 cobra identificação com parâmetros, mensagem, uma falha, dois testes executados e retorno 1. `app/core/tests/test_contract_tblib_no_paralelo.py:79-84`
   - Contagem efetiva com vários subtestes vermelhos, erros e diferentes números de processos [nao verificado].

2. **Contagem e saída.** A alteração acontece no resultado remoto. A montagem, poda e execução serial seguem pelas portas anteriores. `app/core/runner_quarentena.py:92-145`
   - `suite.sh` continua classificando `FAILED` com `Ran` positivo e SHA correspondente como rc 1. `bin/suite.sh:799-805`
   - O certificador continua exigindo rc 0 e `Found - podados = Ran`. `bin/pista_certifica.sh:76,107-111`
   - O vigia e a quarentena extraem e deduplicam o ID do teste principal. `bin/vigia_arvore.sh:105-113`, `app/core/esteira_vigia.py:740`
   - Entram três métodos de teste novos, conforme os contratos. A contagem total efetiva [nao verificado]. `app/core/tests/test_contract_tblib_no_paralelo.py:51`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:79`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:530`

3. **Esperas.** As sete sondas passam a compartilhar 110 s desde a abertura da página, dentro dos 120 s do processo. O orçamento não se renova por etapa. `app/core/tests/test_smoke_resolver_portas.py:85-94`, `app/core/tests/smoke_processo.py:14`
   - Uma tela funcional que responda após o antigo teto de 1,5–3 s poderá passar, conforme D-3 do pedido. Existência de requisito de desempenho independente [nao verificado].
   - A ausência de resposta continua cobrada pelo R-2. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:79-96`

4. **Encerramento.** A espera adicional termina no evento `exit` ou em 2 s. O alarme externo e a guarda do grupo permanecem ativos. `app/core/tests/smoke_feriado_chromium.js:69-74`, `app/core/tests/smoke_processo.py:49-84`
   - O líder zumbi com outra thread viva continua reprovado. `app/core/tests/test_smoke_processo_prazo.py:272-284`
   - Tempo efetivo dos verdes em máquina livre [nao verificado].

5. **Descoberta.** O substituto nasce durante `addSubTest`, depois da montagem da suíte. Os percursos da quarentena e do mapa operam sobre a árvore montada. `app/core/runner_quarentena.py:27-33,92-95,111-135`, `bin/suite_impacto_runner.py:9-11`

6. **Escopo.** Pelo diff fornecido, foram preservados os predicados de conclusão e as cobranças existentes nas sete sondas. O prazo foi alterado conforme o pedido. Conferência independente contra a BASE [nao verificado].

**Fila 1 — destino ESMERIL, ferramenta de teste.** O transporte do subteste pulado permanece delegado ao Django, sem substituição equivalente. Existe produtor concreto em `app/ponto/tests/test_inventario_escala.py:175-177,200-201`. A preservação dos parâmetros no relatório paralelo está [nao verificado]. É uma lacuna anterior, fora da entrega D-1, que trata falhas e erros.

**Portão 7b:** nenhum bloqueio demonstrado na fatia. `CLAUDE.md:166-174`

## 27/12 21:41 · sessao 6d388d90fefc · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir o alcance por pessoa e dia, colher a F4 e abrir o pedido do link | onde: app/docs/CORTES.md:2927

# PARTE A — Dossiê

## A.0. Base, escopo e decisões já tomadas

A leitura é da cópia fornecida, identificada como `dbb1630a27925ba5d87e905b24511189a44f0f89`, bloco 2 da F4. A cópia não contém os metadados Git necessários para conferir HEAD e limpeza [nao verificado].

O corte RESOLVER-NADA-FALTA-2712-2020 está na árvore. O TRES-RESPOSTAS-2712-2125 entra pelo literal x_2 fornecido. Seu registro na árvore e a marcação RESPONDIDA por ainda estão [nao verificado]. `app/docs/CORTES.md:2927-2946`.

**Usar x_4 integralmente como tabela de comparação no RELATO.** São 64 ações e 16 leituras, conforme o anexo fornecido. A decisão posterior de Ronald fecha os dez destinos pendentes daquela comparação [nao verificado na árvore].

| Linha da parada | Destino decidido |
|---|---|
| 1. C03, validar todas as respostas do chamado | Resolver, pela validação individual existente. `app/chamados/views_cobrar.py:159` |
| 2. C09, marcar conversa como lida | Resolver, pelo clique Ver a conversa. `app/chamados/services/nota.py:126` |
| 3. L14, telefone | Resolver, na gaveta. `app/templates/chamados/partials/_lista_chamados.html:57` |
| 4 a 10. C10, C11, D08, G02, L07, L08, L11 | Central exclusivamente. `app/colaboradores/views.py:2865,3242`, `app/chamados/views.py:1644,304`, `app/templates/chamados/painel_gestao.html:172,150`, `app/static/js/hasner-table.js:199` |

Resgatar arquivados, comunicados, nova solicitação, busca histórica, PDF, anexação de espelho e batida sem localização continuam nas portas atuais. A retirada dos botões da Central, fio e detalhe pertence à etapa 3. `app/docs/CORTES.md:2065-2069,2931,2941`.

### O que a F5 recebe da F4

| Entrega | Situação e dependência |
|---|---|
| Fotografia e avisos | Existem nesta cópia. `app/chamados/models.py:5625,5695` |
| Reconhecimento da origem Resolver | Existe, com lista fechada de rotas e marcador de sessão para falhas. `app/chamados/services/lista_resolver_lavrada.py:280-319` |
| Escritor único e baixa de avisos | Existem nesta cópia. `app/chamados/services/lista_resolver_lavrada.py:383-446` |
| Bloco 3, x_5 | Deve entregar seleção preparada, sobreposição de pessoas pendentes, identidade da resposta, geração da lista e tratamento da sessão. Implementação [nao verificado]. |
| Bloco 4, x_6 | Deve entregar comparação integral e medida de tempo. Implementação e resultado [nao verificado]. |

A F5 usa o contrato efetivamente entregue pelos blocos 3 e 4, conferido antes de abrir o construtor. A seleção dos filtros e a atualização dos casos precisam encaixar nesse leitor. `app/docs/CORTES.md:2848-2855`.

## A.1. O link

**Decisão técnica.** Acrescentar a pílula Resolver à barra de baixo da Central, ao lado de Resumo, Colunas e Raio-X. A rota já existe. `app/templates/chamados/painel_gestao.html:218-255`, `app/chamados/urls.py:31`.

| Central | Destino |
|---|---|
| Validar ou Decidir | Lado Resolver |
| Cobrar | Lado Cobrar |
| Empresa selecionada | Mesma empresa |
| Período | Período próprio da Resolver |

Fonte do mapeamento e período: `app/docs/CORTES.md:2932`, `app/chamados/views_resolver.py:54-79`.

A Central troca filtros por HTMX. O endereço do navegador pode conservar os anteriores. O link deve acompanhar `#filtros-efetivos`, já devolvido pelos dois parciais, para guardar busca, urgência, status, verbo, empresa, praça, colaborador, modo e página no envelope de volta da casa. `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/chamados/partials/_lista_resumo.html:4`, `app/core/templatetags/nav_extras.py:60-103`.

A Resolver conserva esse envelope ao trocar lado, motivo, filtros, página e Ver todos. O envelope identifica a origem da navegação e fica separado da assinatura do recorte da lista. Hoje `_busca` e `_quadros` montam os endereços sem essa origem. `app/chamados/views_resolver.py:118-121,196-223`, `app/templates/chamados/partials/_js_resolver.html:149-187`.

**Guarda:** compartilhar o predicado de acesso completo, `_is_gestor` e `tem_acao('ver_saude_sistema')`, extraído literalmente da guarda atual. A Central pergunta pelo predicado para exibir o link e a Resolver continua conferindo-o no servidor. `app/chamados/views_resolver.py:40-43`, `app/chamados/views.py:45`.

**Número:** entregar sem número. Nesta cópia, obter o número correto exige a composição do universo, período, HE e filtros. A F4 ainda precisa provar se oferece essa conta gratuitamente no contexto da Central. O corte autoriza expressamente a pílula sem número. `app/chamados/views_resolver.py:196-270`, `app/docs/CORTES.md:2932`.

**Pouso:** próprio, no comboio da F4 ou no seguinte. Fica proibido antecipá-lo no menu ou na caixa de Atalhos. `app/docs/CORTES.md:2242,2940`.

## A.2. Validar várias na lista

A guarda é `_pode_validar_lote`, com `gerir_chamados` e autorização de supervisão. Preserva gestor geral e a exceção legada de departamento. DP exclusivamente DP recebe recusa. `app/chamados/views_cobrar.py:370-376`, `app/chamados/utils.py:47-81`.

**Fluxo decidido:**

1. A abertura normal da lista entrega a identidade da resposta apresentada, sem classificar para o lote.
2. O botão abre a marcação apenas para a página atual.
3. Nesse pedido, o servidor consulta as perguntas correspondentes às respostas efetivamente apresentadas e aplica `classe_do_lote`.
4. Marcar todas seleciona somente as elegíveis daquela página.
5. A prévia mostra pessoa, dia, pergunta, resposta e alcance da confirmação.
6. O POST recebe referências autenticadas pelo servidor e executa pela mesma `validar_lote_tela` e `validar_lote_classe_a`.
7. Cada item devolve seu resultado real. A recusa permanece com o motivo da porta quando o caso continua no recorte.

Fontes: `app/chamados/services/resolver.py:209-238`, `app/chamados/services/validacao.py:1212-1300,1377,1458`, `app/chamados/views_cobrar.py:410-424`.

**Identidade da marca.** A fotografia possui `resposta_pergunta_id`, `resposta_em` e `pergunta_exibida_id`. A pergunta cuja resposta aparece pode ter papel diferente da pergunta usada para apresentar o caso. A marca deve acompanhar `resposta_pergunta_id` e o conteúdo efetivamente exibido. `app/chamados/models.py:5640-5643`, `app/chamados/services/resolver.py:209-238`.

Reaproveitar o identificador `resposta_vista`, já usado para confirmar uma resposta da gaveta. Vincular PK, instante e hash ao recorte e à página em envelope autenticado pelo servidor. Conferir novamente sob trava antes da escrita. O instante isolado é insuficiente para distinguir respostas diferentes com o mesmo carimbo. `app/chamados/services/acoes_chamado.py:40-44`, `app/chamados/services/resolver_caso.py:106`, `app/chamados/services/fio.py:1009`.

O ponto de encaixe depende da entrega D-16 e do RED 56 de x_5. A F5 precisa receber a identidade da mesma resposta que a F4 conseguiu mostrar em leitura coerente [nao verificado].

A regra de classe A permanece. PREVIEW-REOFERECE-RECUSADA continua encerrada. `app/docs/CORTES.md:2063`, `app/docs/LEIS.md:637`.

## A.3. Validar todas as respostas do chamado

A Central já possui `validar_inline`. A porta exige `gerir_chamados` e autorização de área, e percorre as respostas vivas da disputa aberta associada ao chamado. Ela admite casos além da classe A. `app/chamados/views_cobrar.py:159-244`.

Na gaveta da Resolver, acrescentar a confirmação com estas condições:

- A disputa aberta pertence ao chamado apresentado.
- A prévia enumera todas as respostas vivas respondidas dessa disputa, inclusive as associadas a outros cartões dela.
- O envio recebe somente aquelas identidades confirmadas.
- Cada resposta é relida e conferida sob a trava existente, individualmente, antes de chamar `acao_validar_pergunta`.
- Uma resposta alterada, desaparecida, retirada da disputa ou já decidida recebe resultado próprio. Nenhuma resposta nova é acrescentada silenciosamente ao envio.

Fontes: `app/chamados/views_cobrar.py:187-244`, `app/chamados/services/acoes_disputa.py:19-80`, `app/chamados/models.py:3237-3246`. A confirmação explícita vem de x_2, item (3), ainda [nao verificado] na árvore.

### Achado que precisa entrar no RED

A validação canônica pode validar automaticamente a resposta irmã de um intervalo. Existe também a materialização de respostas anteriormente validadas da mesma disputa. `app/chamados/services/validacao.py:662-710,880-913`.

A trava de plantio já guarda a eleição estrutural da irmã, mas seus dados não contêm o conteúdo da resposta vista pelo administrador. `app/chamados/services/materializacao.py:198-255,2388-2443`.

**Decisão:** empregar `travar_o_ato_do_plantio` e `par_do_intervalo`. Se a porta puder validar uma segunda resposta, a confirmação precisa abranger também essa resposta. Se a irmã ainda não validada ficou fora da seleção ou mudou desde a prévia, recusar o ato dependente e identificar o motivo. Uma irmã já validada pode ser materializada como efeito da porta atual, com o alcance anunciado. Assim se preserva a unidade do intervalo. `app/chamados/services/validacao.py:662-710`, `app/chamados/services/materializacao.py:2421-2443`.

**A2 e A3 cabem numa função comum para executar os itens confirmados.** Essa função recebe os itens, confere identidade, trava, chama o escritor existente e devolve resultados individuais. A classe A, o universo da disputa aberta e as guardas permanecem nas respectivas portas. `app/chamados/views_cobrar.py:159-244,370-424`, `app/chamados/services/validacao.py:1212-1300`.

A extração comum deve alcançar também a verificação do resultado por carimbo efetivo, pois a porta de validação pode devolver aviso ou recusa com detalhes da materialização. `app/chamados/services/validacao.py:913-962,1269-1300`.

## A.4. Ver a conversa

O botão abre a conversa completa do chamado escolhido. A gaveta atual já lê algumas mensagens recentes para explicar o caso. `app/chamados/services/resolver_caso.py:345-355`, `app/templates/chamados/partials/_resolver_pessoa.html:110`.

**Decisão:** POST exclusivo, com CSRF, guarda completa da Resolver e vínculo conferido entre pessoa, chamado e caso apresentado. O servidor lê as mensagens daquele chamado e chama `nota.marcar_lidas` com lado DP, autor colaborador e o chamado exato. A leitura pode restringir-se aos IDs das mensagens que devolveu, para uma mensagem concorrente ainda não apresentada continuar não lida. `app/chamados/services/nota.py:126-133`, `app/chamados/views_resolver.py:40,304-370`.

### Censo dos sítios que chamam `marcar_lidas`

| Porta atual | GET pode marcar | Alcance |
|---|---|---|
| Modal da Central, `app/chamados/views.py:985-996` | Sim | Lado DP, mensagens do colaborador em todos os chamados da pessoa |
| Marcar lido individual, `app/chamados/views.py:1246-1255` | Sim | Lado colaborador, mensagens DP do chamado |
| Marcar lidos em lote, `app/chamados/views.py:1258-1270` | GET sem dados retorna zero | Lado colaborador, IDs recebidos no POST |
| API de mensagens, `app/api/views.py:960-1032` | Sim | Lado colaborador, chamados que ele pode acessar |

A Resolver não deve usar o GET do modal da Central. A lista e a gaveta continuam sem DML, inclusive quando existem mensagens não lidas. `app/chamados/views_resolver.py:242-370`, `app/chamados/tests/test_lista_resolver_lavrada.py:319`.

### Efeito da leitura

- Na lista Resolver, a leitura da mensagem não equivale a validar uma resposta, mudar de lado ou encerrar o caso. `app/chamados/services/resolver.py:168-178,209-263`.
- A fotografia não armazena o carimbo `lido_dp_em`. `app/chamados/models.py:5625-5654`.
- Na próxima leitura da Central detalhada, desaparece o destaque correspondente às mensagens marcadas. O resumo continua agrupando pelos verbos. `app/chamados/services/painel.py:362-370,397-400,449-505`.
- A operação é idempotente porque o escritor atual atualiza somente carimbos ainda nulos. `app/chamados/services/nota.py:126-133`.

As portas antigas conservam seu comportamento. A obra CHAMADOS-NAO-LIDO-FORA-DA-TELA mantém a responsabilidade pelas leituras do lado colaborador. `app/docs/BACKLOG.md:3044`.

## A.5. Telefone

A Central usa `Colaborador.telefone`, com link `tel:` e interrupção da propagação do clique da linha. `app/colaboradores/models.py:339`, `app/templates/chamados/partials/_lista_chamados.html:57`, `app/templates/chamados/partials/_lista_resumo.html:39`.

Na gaveta, aproveitar o colaborador já carregado. Exibir o atalho somente quando houver telefone no cadastro, seguindo o mesmo formato da Central. Sem telefone, omitir o controle. `app/chamados/views_resolver.py:310`, `app/templates/chamados/partials/_resolver_pessoa.html:110-147`.

## A.6. Cobrar todos e a cura dos dois cliques

### Seleção

A massa e a cobrança individual possuem diferenças expressas nas portas atuais.

| Condição | Massa | Individual |
|---|---|---|
| Gerir chamados e área | Exige | Exige |
| Chamado vivo, verbo Cobrar | Exige | Porta atual não exige |
| Competência exportada ou paga fora | Exclui | Recusa |
| Sem data | Exclui | Admite |
| Unidade do envio | Uma pessoa | Uma pessoa |
| Limite diário | Por pessoa | Por pessoa |

Fontes: `app/chamados/views_cobrar.py:24-65,76-155`, `app/chamados/services/cobranca_folha.py:39-82`.

**Decisão técnica:** conservar `cobrar_massa` como função única da regra de seleção, prévia e envio, recebendo opcionalmente o recorte produzido no servidor pela Resolver. A Central continua fornecendo seu queryset atual. A Resolver fornece os IDs dos casos de Cobrar após todos os filtros, antes do agrupamento por pessoa e da paginação. `app/chamados/views_cobrar.py:69-129`, `app/chamados/services/resolver.py:95-102,168-196`.

A função comum:

1. Recebe somente chamados do universo escolhido.
2. Confere ao vivo VIVOS, verbo Cobrar, autorização de área e `muda_a_folha`.
3. Escolhe um chamado por colaborador segundo a ordem atual.
4. Consulta as cobranças do dia, reservas e disponibilidade de push. [nao verificado]
5. Devolve a prévia sem escrita nem envio.
6. Na confirmação, repete as verificações vivas sobre o universo anunciado e autorizado. Pessoa nova exige outra prévia.

Fontes: `app/chamados/views_cobrar.py:84-155`, `app/chamados/services/cobranca_folha.py:39-82`, `app/chamados/services/verbos.py:30-61`.

A confirmação leva o recorte e as identidades anunciadas autenticadas pelo servidor. O cliente não escolhe IDs de pessoas por conta própria. O botão Cobrar todos considera todas as páginas do recorte. `app/docs/LEIS-UI.md:12-43`, `app/docs/CORTES.md:2934`.

A Resolver exclui entregues na apresentação da lista. A Central também contabiliza as exclusões na prévia. A comparação obrigatória é do conjunto elegível ao envio e dos respectivos destinatários. Quando a fonte F4 permitir apresentar o universo anterior à exclusão, usar esse mesmo universo para discriminar os motivos. `app/chamados/services/resolver.py:168-178`, `app/chamados/views_cobrar.py:108-129`.

A implementação do leitor de candidatos preparados depende de x_5. A conferência viva restrita pode reutilizar `particionar_verbos` sobre queryset reduzido. A fonte de reconstrução da tabela possui trabalho adicional e fica fora dessa conferência. `app/chamados/services/lista_resolver_lavrada.py:121-134`, `app/chamados/services/verbos.py:30-61`.

### Concorrência e resposta perdida

O defeito atual ocorre nas duas portas. Ambas verificam a cobrança anterior, enviam o push e só depois gravam a nota. `app/chamados/views_cobrar.py:44-65,130-148`.

A chave da nota é específica do chamado e do tipo de evento. Individual e massa utilizam tipos diferentes. Ela não fecha a janela de concorrência da cobrança. `app/chamados/services/nota.py:49-50,62-111`.

**Decisão: reserva persistida por pessoa e dia local usando a auditoria existente.**

| Momento | Operação |
|---|---|
| Antes do push | Transação própria, trava de pessoa por `PerguntaDisputa.trava_do_colaborador`, releitura da elegibilidade, da nota legada e das reservas | [nao verificado]
| Reserva | Evento estrito `cobranca_reserva`, modelo Colaborador, objeto PK da pessoa, dia da tentativa e chamado selecionado |
| Commit | Confirma a reserva antes de qualquer envio externo | [nao verificado]
| Push | Executado uma vez pelo dono da reserva | [nao verificado]
| Resultado confirmado | Registra resultado associado à reserva e a nota de cobrança pelo escritor existente |
| Resultado perdido ou incerto | Conserva a reserva, informa tentativa incerta e impede novo envio no dia |
| Não envio comprovado | Desfecho explícito de não envio, permitindo tentativa posterior legítima |
| Falha ao reservar | Zero push | [nao verificado]

Molde da trava: `app/chamados/models.py:3237-3246,3294-3319`. Molde da transação própria: `app/chamados/services/lista_resolver_lavrada.py:405`. Escritor estrito: `app/core/observ.py:94-153`.

A consulta da reserva independe de chamado, tela, autor e modalidade. O argumento `unica=True` da auditoria considera também a autoria e, sozinho, não garante essa identidade. A exclusão concorrente vem da mesma trava de pessoa nas duas modalidades. `app/core/observ.py:104-108,138-151`.

O caso de sem token pode ser identificado antes do envio. Uma resposta estrutural que comprova token inválido permite registrar não envio. Falhas genéricas e perda de comunicação conservam a possibilidade de que o push tenha chegado. `app/chamados/fcm_utils.py:20-26,85-106`.

A nota `[COBRANCA]` representa sucesso confirmado. Resultado incerto recebe contagem própria, descontada dos próximos destinatários elegíveis. A Central mantém o mesmo botão e as mesmas permissões, com a mensagem de resultado ampliada para dizer a verdade sobre a reserva. `app/templates/chamados/painel_gestao.html:68-81`, `app/templates/chamados/partials/_js_cobranca.html:51-62`.

Essa garantia é de **evitar outro envio diante de resultado incerto**. Garantia de confirmação de entrega exatamente uma vez pelo serviço externo ainda está [nao verificado].

## A.7. Mais e Regularizar batidas

O montador novo deve acrescentar as ofertas à gaveta pelo contexto vivo do caso, empregando os predicados e guardas das portas atuais. `app/chamados/services/resolver_caso.py:300-371`, `app/docs/LEIS-UI.md:21-43`.

| Ato | Quando aparece e quem pode | Porta e devolutiva |
|---|---|---|
| Reenviar questionário | Gestor, com gerir chamados ou autorização de área. Disputa aberta própria, respostas corrigíveis ou perguntas mudas vivas para recobrar. | `app/chamados/views.py:1503-1607`. Reusar `_responder`, `:1531-1538`, com a PK e contagem anunciadas. |
| Reabrir pela TI | Staff/admin_ti, área, disputa fechada própria elegível, motivo, justificativa mínima de 20 caracteres, vínculo que permite e limite de reaberturas disponível. | `app/chamados/services/fio.py:937-970`, `app/chamados/services/acoes_disputa.py:265-342`, `app/chamados/models.py:2637-2701`. |
| Perguntar ao colaborador | Gestor, com órfãos regularizáveis pelo juiz atual. A operação abrange os órfãos elegíveis da pessoa. | `app/chamados/services/fio.py:928-930`, `app/chamados/services/acoes_disputa.py:241-262`, `app/chamados/services/disputa_emissao.py:845-894,1148-1217`. |
| Regularizar disputa | Gestor e área, disputa aberta associada, resolução escrita, ausência de pergunta viva muda e materialização alcançável. | `app/chamados/services/fio.py:1050-1104`, `app/chamados/services/materializacao.py:2450-2458,2504-2574`. |
| Conferir data | Gerir chamados, divergência ainda não conferida, situação aceita pela porta e justificativa escrita. | `app/chamados/views.py:1412-1439`, `app/chamados/services/validacao.py:1131-1191`. Já devolve `resposta_acao`. |
| Aplicar hora escrita | Gestor e área. Proposta vigente de conversa, hora compatível com marco faltante e aceita pela porta. | `app/chamados/services/fio.py:952-954`, `app/chamados/services/acoes_disputa.py:13-16`, `app/chamados/services/declaracao_texto.py:623-754`. |
| Encerrar disputa | Staff/admin_ti, disputa própria, motivo e perguntas mudas vivas escolhidas. | `app/chamado

[truncado em 20000 de 80380 caracteres]

## 27/12 21:41 · sessao cf5893947bf3 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe em 62 de produto: sim, 61 | testes 99 | proximo: construir o pedido inteiro | onde: app/chamados/services/fio.py:1248

A conta é de construção proposta. A contagem efetiva do diff e os resultados dos testes estão [nao verificado]. [nao verificado]

## 1. Conta de produto

### Rota (b) de x_3, reduzida de 53 para 47 linhas

| Alteração | Entram |
|---|---:|
| Serviço próprio com os três emissores, UUID, relógio de emissão e sinal síncrono. `app/chamados/models.py:1887-1909` | 26 |
| Imports de topo nos 12 arquivos chamadores | 12 |
| Correção dos imports mistos. `app/chamados/veredito_lavrado.py:248`, `app/chamados/services/fio.py:1251`, `app/chamados/signals.py:294` | 3 |
| Substituição da chamada por `_modelos`. `app/chamados/services/fio.py:2012` | 1 |
| Import do escritor e ligação síncrona. `app/chamados/signals.py:9`, `app/chamados/apps.py:8-10` | 2 |
| Carimbos dos avisos sem novas leituras do relógio do ato. `app/ponto/portas/celula.py:406,1730,1814` | 3 |
| **Subtotal** | **47** |

As 26 linhas do serviço compreendem três imports, uma declaração de `Signal`, oito linhas em branco, quatro do primeiro emissor, oito do emissor coletivo e três do emissor de pergunta, descontada uma linha em branco na transição dos imports. Preservar os corpos de `app/chamados/models.py:1887-1909`.

A ligação cabe em duas linhas, importando o módulo escritor e usando `sinal_aviso.connect(lambda sender, signal, **kwargs: L.emitir_aviso_resolver(**kwargs), weak=False, dispatch_uid='aviso_resolver')`. O escritor conserva seus dois savepoints e registros de falha. `app/chamados/services/lista_resolver_lavrada.py:370-402`.

### Complementos que faltavam

| Linha que entra | Produto |
|---|---:|
| Trava em `aparar_motivo_respondido`. `app/chamados/models.py:2471` | 1 |
| Trava em `anotar_contexto`. `app/chamados/models.py:2641` | 1 |
| Trava em `renovar_contexto`. `app/chamados/models.py:2660` | 1 |
| Carregar a célula junto ao colaborador. `app/chamados/services/feriado_reavaliar.py:24` | 1 |
| Guarda do pre-save para vinculação da célula sem escrita de status. `app/chamados/signals.py:207` | 1 |
| Copiar o status da instância para `_b5_status_antes`. Mesmo local | 1 |
| Retornar dessa guarda. Mesmo local | 1 |
| Corrigir a descrição do custo da porta. `app/chamados/services/vinculos.py:39` | 1 |
| Importar as duas autoridades de vigência. `app/escala/alimentacao.py:207,227` | 1 |
| Substituir o predicado repetido. `app/chamados/services/lista_resolver_lavrada.py:431` | 1 |
| Acrescentar parâmetro `anterior=None`. `app/chamados/services/fio.py:1248` | 1 |
| Consultar alcance anterior somente se o parâmetro estiver ausente. `app/chamados/services/fio.py:1256` | 1 |
| Capturar alcance anterior de `ex` em memória. `app/chamados/models.py:3658` | 1 |
| Passar a captura ao escritor. `app/chamados/models.py:3701` | 1 |
| **Complementos** | **14** |

**47 + 14 = 61. Sobra uma linha de produto.** A conta considera as retiradas dos imports tardios a custo zero, conforme o critério fornecido em x_1.

## 2. As 40 consultas excedentes

O teste prepara 20 chamados vivos sem célula e cobra até 15 consultas adicionais por chamado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:220,236-257`.

| Origem | Por vivo | 20 vivos |
|---|---:|---:|
| Busca da célula para religar. `app/chamados/rejuncao.py:88-89` | 1 | 20 |
| Porta de vinculação, incluindo travas e save. `app/chamados/tests/test_porta_vinculos.py:75-81` | 6 | 120 |
| SAVEPOINT, INSERT e RELEASE do aviso. `app/chamados/services/lista_resolver_lavrada.py:380-389` | 3 | 60 |
| Carga diferida de `ch.celula`. `app/chamados/juizes.py:103-104`, `app/chamados/services/feriado_reavaliar.py:24,31` | 1 | 20 |
| Seis cargas da precedência. `app/ponto/precedencia.py:349-402` | 6 | 120 |
| **Total** | **17** | **340** |

Reconstrução estática do custo: 280 consultas anteriores, mais 60 dos avisos, menos 20 de folga existente, resultando nas 40 excedentes. A confirmação por SQL individual está [nao verificado].

A cura elimina duas consultas por vivo:

- `select_related('colaborador', 'celula')` elimina a carga diferida. `app/chamados/services/feriado_reavaliar.py:24`.
- Após as guardas de criação e `raw`, se `update_fields` contém `celula` e omite `status_local`, o pre-save copia o status da instância e retorna. Elimina a leitura redundante do status em vinculação. `app/chamados/signals.py:202-218`.

Resultado previsto: **340 − 40 = 300**. Preservar os avisos individuais e o isolamento da falha de cada INSERT ou UPDATE, expressamente cobrados em `app/chamados/tests/test_porta_vinculos.py:160-192`. Medição [nao verificado].

## 3. Sobre retirar escritores com a F4 no ar

A F4 descrita no pedido é uma outra cópia, cuja implementação não está demonstrada nesta árvore. Aqui, ambos os comandos ainda estão declarados fora da grade. `app/config/crons.py:845-852`.

Considerando os receivers e a reconstrução decenal informados:

- Batidas anotadas, retratadas ou apagadas ainda precisam do aviso imediato, pois são fatos externos à Resolver. `app/ponto/registro_batida.py:388,461`.
- Geração, edição, permuta, reversão, emissão do fato e insumos da célula precisam conservar a cobertura. Incluem escritas em lote e atos externos à Resolver. `app/ponto/portas/celula.py:406,810,1401,1482,1604,1730,1758,1814,2125`.
- Descarimbo e decisões em lote, relavra coletiva e retratação para canônica precisam de aviso explícito, inclusive dos alcances anteriores. `app/chamados/models.py:4150,5385`, `app/chamados/veredito_lavrado.py:255`, `app/chamados/services/fio.py:1259-1263,2012`.
- Os avisos dos saves de chamado, disputa e pergunta são candidatos à unificação com a F4, mediante prova de cobertura integral dos campos, origens e alcances. `app/chamados/signals.py:132-139,215-216,294-303`, `app/chamados/models.py:340`, `app/chamados/services/arquivo.py:176,218`.

A equivalência dos receivers da F4 está [nao verificado]. Como o conserto cabe, nenhuma retirada de cobertura é necessária.

## 4. PEDIDO INTEIRO

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, segundo conserto.

APETITE: uma passada, até 62 linhas de produto, contando as que entram, incluindo substituições. Previsão de 61 de produto e 99 de teste. Excedente exclusivamente de teste vai ao RELATO, conforme x_1 item 4. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: saída fecha turno, grava o fato da célula e avisa a tabela pronta na mesma transação. `app/ponto/nucleo.py:61-97`.

ARQUIVOS

Produto:

- `app/chamados/services/avisos_resolver.py` — novo, origem em `app/chamados/models.py:1887-1909`.
- `app/chamados/models.py:1887,2471,2641,2660,3658,3701`.
- `app/chamados/signals.py:135,202,215,294`.
- `app/chamados/veredito_lavrado.py:248,297`.
- `app/chamados/services/fio.py:1251-1263,2012`.
- `app/chamados/services/relavra_via.py:128`.
- `app/chamados/services/arquivo.py:172,215`.
- `app/chamados/services/validacao.py:1177`.
- `app/chamados/services/vinculos.py:39,90,104`.
- `app/chamados/services/contexto.py:79,107,132,170`.
- `app/chamados/services/texto.py:37`.
- `app/chamados/services/lista_resolver_lavrada.py:431`.
- `app/chamados/services/feriado_reavaliar.py:24`.
- `app/ponto/portas/celula.py:405,809,1400,1481,1603,1688,1730,1753,1814,2122`.
- `app/ponto/registro_batida.py:388,461`.

Testes, com inclusões previstas e justificativa: [nao verificado]

| Arquivo | Linhas | Ajuste |
|---|---:|---|
| `app/chamados/tests/e4_apoio.py:8-57` | 7 | Dublês nos carregadores compartilhados, preservando os explícitos |
| `app/ponto/tests/test_cadastro_futuro_c5.py:84-91` | 2 | Carregador próprio |
| `app/ponto/tests/test_cadastro_futuro_c5b.py:74-80` | 2 | Carregador próprio |
| `app/ponto/tests/test_e3_nb_impressao_memoria.py:56-65` | 2 | Carregador próprio |
| `app/ponto/tests/test_juiz_unico_eventos.py:135-157` | 1 | Import real em ambiente sintético |
| `app/chamados/tests/duble_pergunta.py:45-50` | 1 | Veredito ausente |
| `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-525` | 2 | Célula e ambiente |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1005-1007` | 1 | Instante do evento |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:225,356,419` | 1 | Ambiente do aviso |
| `app/chamados/tests/test_os6_relogio_memoria.py:339-371` | 4 | Fotografia anterior e emissor sintético |
| `app/chamados/tests/test_e4_expand.py:335-344,387-411` | 8 | Atomic da reversão e captura do reuso |
| `app/chamados/tests/test_avisos_resolver.py:33,373` | 9 | Patch efetivo e RED de alcance |
| `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200` | 4 | Atomic exterior |
| `app/chamados/tests/test_e4c_f5_duble_conforme.py:34` | 1 | Igualdade de 76 asserts |
| `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871` | 3 | Aceitar atribuição e retorno correspondente |
| `app/chamados/tests/test_c20_juiz3_outbox.py:179-194` | 8 | Cobranças SQL independentes |
| `app/ponto/tests/test_selo_chokepoint_escrita.py:343-595` | 26 | Separar triplas exatas dos avisos |
| `app/chamados/tests/test_porta_vinculos.py:75-87,375-393` | 10 | Novo custo exato e RED de status obsoleto |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:344` | 1 | Preservar dublê explícito |
| `app/chamados/tests/test_raiz_disputa_costura.py:99-109` | 1 | Preservar emissores explícitos |
| `app/ponto/tests/test_resolver_passa_na_frente.py:168-222` | 1 | Proteger carregador e derivados |
| `app/chamados/tests/test_avisos_resolver_chamados.py:401-428` | 4 | Transporte síncrono e unicidade |
| **Total previsto** | **99** | Diff efetivo [nao verificado] |

leitores:
- `app/ponto/nucleo.py:61-97` — fato do turno.
- `app/chamados/juizes.py:90-112` — dia do fato.
- `app/escala/alimentacao.py:207-237` — vigência.
- `bin/import_tardio_contra_o_ar.py:64-82,168-203` — trava do pouso.

escritores:
- `app/chamados/services/lista_resolver_lavrada.py:370-402` — único escritor do aviso.
- `app/ponto/portas/celula.py:1753-1758` — fato da célula.
- `app/chamados/services/fio.py:1248-1267` — costura.
- Todos os chamadores enumerados em ARQUIVOS conservam sua emissão.

decisoes:
- **D1.** Transferir os emissores e ligar o escritor pelo sinal síncrono no `ready` existente. Preservar UUID, alcance, atomicidade e falhas registradas. Retirar todos os imports tardios dos avisos. `app/chamados/models.py:1887-1909`, `app/chamados/apps.py:8-10`.
- **D2.** Receber o carimbo disponível ou utilizar o relógio próprio da emissão quando `agora=None`. `app/ponto/portas/celula.py:406,1730,1814`.
- **D3.** Inserir as três travas antes do save, com colaborador, disputa, chamado-pai e universo aberto. Preservar no-op sem consulta. `app/chamados/models.py:2471,2641,2660,3274-3296`.
- **D4.** Eliminar as duas consultas por vivo descritas no item 2. Cobrar 300 no E2, oito na porta de vinculação e conservar o delta dois dos campos diferidos. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`, `app/chamados/tests/test_porta_vinculos.py:375-393`.
- **D5.** Usar `q_vinculo_cobre_a_data(dia) | (q_sem_vigencia_declarada() & Q(data_inicio__lte=dia))`. Conserva inclusive os cadastros testemunhados sem vigência declarada. `app/chamados/services/lista_resolver_lavrada.py:431`, `app/escala/alimentacao.py:207-237`.
- **D6.** Capturar os campos anteriores do reuso sob a trava, antes da mutação, e passá-los a `salvar_costura`. Conservar a consulta anterior dos demais chamadores. `app/chamados/models.py:3654-3658,3701`, `app/chamados/services/fio.py:1248-1263`.
- **D7.** Adequar carregadores e dublês conforme a tabela, preservando suas cobranças e fronteiras de isolamento. `app/chamados/tests/e4_apoio.py:8-57`.
- **D8.** Cobrar cada tripla SAVEPOINT/INSERT/RELEASE do aviso, com o mesmo identificador de savepoint, separadamente do SQL original. Fixar a quantidade esperada por cenário após a medição focal. Manter tetos, callbacks e C12. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-405`, `app/chamados/tests/test_e4b_c12_uma_entrada.py:22-47`.
- **D9.** Corrigir os selos estruturais e de atomicidade sem retirar asserts. `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871`.

RED:

- **120 erros Ponto:** 81 cadastro futuro, 17 juiz único, 10 justificativas C10/C13/C14, oito E4b C5, dois razão sobra e dois reversão exportada — D1/D7. Distribuição de x_3; rastros individuais ausentes [nao verificado].
- **59 falhas da catraca** — D2. Todos os mutantes existentes continuam mordendo. `app/ponto/tests/test_cadastro_futuro_c5e.py:373-386,586-649`.
- **Oito OS6** — D1/D7. Conservar fato `(12, dia)`, rollback, repetição e zero engolidos indevidos. `app/ponto/tests/test_os6_turno_aberto_saida.py:103-124,569,666-668`.
- **Sete SQL Ponto** — D8: quatro cenários de furos, gravação de estado, gate da premissa e fronteira. Plantar aviso duplicado e SELECT adicional, ambos devem cair. `app/ponto/tests/test_selo_chokepoint_escrita.py:435-440,468-472,509-552,587-595`. Quantidade individual de avisos [nao verificado].
- **Chamados, C11 reuso e reaponte histórico** — D6/D7. Plantar consulta no reuso, perda do destino anterior e evento antes do save. `app/chamados/tests/test_e4_expand.py:387-411`, `app/chamados/tests/test_os6_relogio_memoria.py:339-380`.
- **S2 resposta anterior** — D7. `app/chamados/tests/test_os6_relogio_memoria.py:417`.
- **C20 custo 5 contra 2** — D8. Cobrar dois SQL originais e uma tripla do aviso somente quando fecha. `app/chamados/tests/test_c20_juiz3_outbox.py:179-194`.
- **E2 340 contra 300** — D4. Plantar novamente cada consulta eliminada e confirmar a regressão. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:236-257`.
- **P3 e P4** — D9. Positivos exigem profundidade mínima `ent+2`; remover o atomic exterior de cada porta deve derrubar sua própria prova. `app/chamados/tests/test_e1_v15g_portas.py:119-123,194-200`.
- **Deus-objeto** — D1. `app/chamados/tests/test_contract_deus_objeto.py:19-28`.
- **Disputa** — D3. Retirar cada uma das três travas isoladamente. `app/chamados/tests/test_e1_v9.py:532-552`.
- **Contagem de asserts e selo par ato/coluna** — D9. Preservar os 76 asserts e a cobrança de `**outros` no UPDATE cujo resultado é devolvido. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34,88-98`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871`.
- **C11 reversão** — D7. Cobrar ordem UPDATE do DNA, aviso, evento com `avisar=False`, dentro do atomic. Plantar retirada, antecipação e deslocamento do evento. `app/chamados/tests/test_e4_expand.py:335-344`.
- **Escala, duas quedas** — D5/D7. Plantar vigência duplicada e verificar a guarda L3. `app/escala/tests/test_contract_juiz_escala.py:370-381`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,181`.
- **Import tardio e transporte** — D1. Plantar import tardio de símbolo novo, desligar o receptor, mover o aviso para `on_commit` e simular falha de INSERT. `bin/import_tardio_contra_o_ar.py:168-203`, `app/chamados/tests/test_avisos_resolver.py:61-130`, `app/chamados/tests/test_avisos_resolver_chamados.py:401-428`.

perguntas de lei: 0

PROIBIDO: py_compile, criar `__pycache__`, `except` que engula erro, afrouxar ou pular teste, retirar cobrança, alterar selos C12, subir teto de consulta ou de relógio, rodar suite ou migrate, commit. [nao verificado]

ENTREGA: conta final das inclusões, REDs e mutantes individualizados, SQL dos sete contratos e do E2, prova da trava do import tardio, código guardado. A leitura do verificador abre somente com os vizinhos verdes na pista. Passar exclusivamente a previsão de linhas de teste vira registro no RELATO, conforme x_1 item 4. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

## 27/12 21:39 · sessao d9ccacab3c16 · - · - · origem=Ronald (tmux)

Rota (b) cabe em **47–48 linhas de produto**, antes dos quatro consertos complementares, pela ligação direta:

- Serviço novo com 26 linhas, usando `Signal.send` em três linhas.
- 12 imports de topo, três imports mistos corrigidos, uma chamada `_modelos` substituída.
- Duas linhas para importar o módulo escritor e registrar o receptor síncrono, com `weak=False` e `dispatch_uid`.
- Três mudanças de carimbo. `app/ponto/portas/celula.py:406,1730,1814`.

Economia do custo SQL em cinco linhas de produto, conservando o juiz atual e seus testes: [nao verificado]

- `app/chamados/services/feriado_reavaliar.py:24`, incluir `celula` em `select_related`.
- `app/ponto/precedencia.py:274,288`, aceitar e repassar `celulas_geradoras` no juiz singular.
- `app/chamados/services/feriado_reavaliar.py:37`, passar em duas linhas o mapa da célula relacionada, se pertencer ao colaborador do chamado.

Elimina a consulta da célula relacionada (`app/chamados/juizes.py:104-105`) e a consulta redundante da mesma célula (`app/ponto/precedencia.py:374-386`). Mantém os savepoints e o isolamento cobrado por `app/chamados/tests/test_porta_vinculos.py:161-192`. Economia calculada de 40 SQL, execução [nao verificado].

Três travas, uma linha cada em `app/chamados/models.py:2471,2641,2660`. Manter os retornos sem consulta antes do atomic. Usar a ordem global com disputa, chamado-pai e universo aberto, conforme `app/chamados/models.py:3274-3296`.

Vigência, duas linhas de produto. Importar ambas as autoridades e substituir a expressão de `app/chamados/services/lista_resolver_lavrada.py:431` por:

```python
vinculos |= q_vinculo_cobre_a_data(dia) | (q_sem_vigencia_declarada() & Q(data_inicio__lte=dia))
```

Preserva exatamente o alcance anterior, inclusive cadastros sem vigência declarada, sem duplicar as duas bordas. `app/escala/alimentacao.py:207-237`.

F4 específica indisponível nesta cópia. `app/config/crons.py:845-852` declara os comandos ainda fora da grade. Cobertura exata da F4 [nao verificado].

Com cinco linhas para C11, a conta é **47 + 5 + 3 + 2 + 5 = 62**. Construção e testes [nao verificado]. [nao verificado]

## 27/12 21:39 · sessao ffefd01c34aa · - · - · origem=Ronald (tmux)

Estimativa atualizada de **99 linhas de teste**, incluindo 20 para regressões e mutantes. O total efetivo depende da medição focal dos sete contratos SQL [nao verificado]. [nao verificado]

Pontos adicionais ao x_3:

- Loaders AST próprios precisam receber os emissores em `test_cadastro_futuro_c5.py:84`, `test_cadastro_futuro_c5b.py:74`, `test_e3_nb_impressao_memoria.py:56` e `e4_apoio.py:57`.
- O teste histórico executa `fio.py` inteiro, exigindo dublê explícito do novo serviço em `test_os6_relogio_memoria.py:367`. [nao verificado]
- Conservar as quatro cobranças de atomicidade, ajustadas à profundidade exigida pelo atomic externo. `test_e1_v15g_portas.py:119,123,194,200`.
- Separar o custo dos avisos, contabilizando cada tripla SQL completa. Preservar tetos e callbacks. `test_selo_chokepoint_escrita.py:343,389`.
- Reduzir de 9 para 8 a cobrança exata da vinculação, justificando o SELECT eliminado. `test_porta_vinculos.py:75-87`.
- A função de medição da batida é reutilizada pelo C12. Qualquer novo auxiliar deve ficar acessível nesse percurso. `test_e4b_c12_uma_entrada.py:22-35`.

Nenhum arquivo alterado.

## 27/12 21:38 · sessao 4403c7a20fb3 · - · - · origem=Ronald (tmux)

**Conta proposta: 62 linhas de produto**, sem execução dos testes [nao verificado]. [nao verificado]

- Serviço de avisos em 25 linhas, poupando quatro das 29 reservadas em x_3, mantendo os três emissores de `app/chamados/models.py:1887-1909`. Subtotal da rota (b): 49.
- Três travas da disputa: +3. `app/chamados/models.py:2471,2641,2660`.
- Custo da religação: +4. `app/chamados/services/feriado_reavaliar.py:21`, `app/chamados/signals.py:202-207`.
- Vigência: +2, importação da autoridade e substituição do predicado. `app/chamados/services/lista_resolver_lavrada.py:431-433`, `app/escala/alimentacao.py:227-237`.
- C11 reuso: +4. `app/chamados/services/fio.py:1248,1256`, `app/chamados/models.py:3658,3701`.

**Religação.** Cada vivo acrescenta uma consulta de célula, nove da porta, uma de carregamento tardio da célula e seis da precedência. São 17 × 20 = 340. Os avisos acrescentaram 60 consultas, das quais 20 cabiam na folga anterior. A decomposição é estática, sem captura individual de SQL. `app/chamados/rejuncao.py:88-89`, `app/chamados/tests/test_porta_vinculos.py:75-82`, `app/chamados/juizes.py:103-104`, `app/ponto/precedencia.py:349-400`.

Cura em quatro linhas:

- Acrescentar `celula` ao `select_related` existente. `app/chamados/services/feriado_reavaliar.py:21`.
- No pre-save, após a guarda de criação, testar se `update_fields` contém `celula` e omite `status_local`, copiar `instance.status_local` para `_b5_status_antes` e retornar. Três linhas. Os consumidores desse atributo preservam as transições reais. `app/chamados/signals.py:93,202-218,343,404`.

Economia esperada de duas consultas por vivo, mantendo o teto 300. O custo unitário da porta passa de nove para oito. Os savepoints e os avisos individuais permanecem necessários para o teste de isolamento de falhas. `app/chamados/tests/test_porta_vinculos.py:160-190,376-389`. Resultado medido [nao verificado].

**C11.** Acrescentar parâmetro opcional `anterior` ao escritor, usar a consulta atual exclusivamente quando esse parâmetro estiver ausente, capturar o dicionário dos três campos antes de alterar `ex` e passá-lo ao escritor. Quatro linhas. `app/chamados/services/fio.py:1248,1256`, `app/chamados/models.py:3658,3701`. O teste deve extrair também a captura acrescentada, fornecer `julgado_em` ao dublê e cobrar os avisos dos destinos anterior e posterior após o save, preservando a ordem do evento. `app/chamados/tests/test_e4_expand.py:387-411`.

## 27/12 21:34 · sessao ae610e4f8735 · - · - · origem=Ronald (tmux)

**Cobrança e trilha:** viáveis sem migration, tabela nova ou juiz novo.

- Compartilhar `cobrar_massa` entre as duas telas, conservando a seleção da Central e recebendo internamente o queryset restrito aos chamados selecionados pelos filtros da Resolver. Conferir o verbo vivo, área, competência e deduplicação antes da prévia e do envio (`app/chamados/views_cobrar.py:76-155`). O individual conserva a elegibilidade atual (`app/chamados/views_cobrar.py:24-40`).
- Reservar por pessoa e dia local, sob a trava existente, com evento estrito de auditoria confirmado antes do push (`app/chamados/models.py:3237-3246`, `app/core/observ.py:94-153`). Resultado incerto mantém a reserva e impede repetição. Ausência comprovada de envio pode encerrá-la por novo evento. A nota de sucesso permanece exclusiva do envio confirmado (`app/chamados/services/nota.py:75-111`, `app/chamados/fcm_utils.py:85-106`).
- Registrar o resultado completo por tentativa e os totais por clique. Para responder, usar `responder_admin`, preservando a interpretação de `responder` como fala do colaborador pelo detector (`app/chamados/canal.py:19-50`). Incorporar os atos humanos ao leitor existente (`app/core/atos_de_gestao.py:350-351`).
- Usar o aviso `NOTA` existente, explícito na transação da nota ou do carimbo de leitura. A origem da Resolver ainda precisa reconhecer a nova rota de massa (`app/chamados/models.py:5735`, `app/chamados/services/lista_resolver_lavrada.py:281-319`, `app/chamados/signals.py:417-489`).
- A sonda histórica não pode atribuir com precisão pessoas e dias aos 57 lotes, pois a auditoria guarda `objeto_id=0` e somente quantidades. Deve complementar os totais fornecidos com os casos atualmente elegíveis pelo leitor real, agregados por pessoa, dia e competência, além das notas de cobrança em massa, sem exportar identidades (`app/chamados/views_cobrar.py:421-424,146-148`, `app/chamados/services/validacao.py:1458`, `app/chamados/services/resolver.py:125-178`). Uso humano recente por rota e impacto histórico completo **[nao verificado]**.

As citações adicionais, os REDs de concorrência, os contratos existentes, a proposta da sonda e as dependências da F4 foram encaminhados à consolidação. Nenhum arquivo foi alterado e nenhum teste foi executado. [nao verificado]

## 27/12 21:33 · sessao 688dd8e08d36 · - · - · origem=Ronald (tmux)

Conferência de leitura concluída, sem alteração de arquivos.

- **Link:** utilizar a rota existente, sem contador, com retorno pelos filtros efetivos publicados nos parciais da Central e pelo envelope de navegação da casa. Preservar o envelope durante as trocas da lista. `app/chamados/urls.py:31`, `app/templates/chamados/partials/_lista_resumo.html:4`, `app/core/templatetags/nav_extras.py:60-103`, `app/chamados/views_resolver.py:118-121,196-200`.
- **Conversa:** POST próprio, sob a guarda da Resolver, restrito ao chamado selecionado. O GET do modal Central marca todas as mensagens do colaborador, portanto não serve à Resolver. Existem também GETs que marcam pelo lado do colaborador na API e na porta individual. `app/chamados/views.py:985-996,1246-1255`, `app/api/views.py:960-1032`, `app/chamados/services/nota.py:126-133`.
- **Telefone:** usar diretamente o telefone cadastrado, seguindo o link `tel:` da Central. Sem telefone, omitir o link. `app/colaboradores/models.py:339`, `app/templates/chamados/partials/_lista_chamados.html:57`.
- **Avisos:** os sinais atuais cobrem os atos sobre perguntas, disputas, chamados e batidas. A nota tem tipo de aviso declarado, mas falta produtor nesta cópia. Acrescentar as portas da F5 ao reconhecimento de origem e cobrir as escritas em lote que não disparam sinais. `app/chamados/signals.py:413-489`, `app/chamados/models.py:5735`, `app/chamados/services/lista_resolver_lavrada.py:280-319`.
- **Frescor:** reaproveitar a diferença devolvida pelo servidor e a reconciliação futura da F4. O escritor da tabela exige transação própria, portanto fica fora do clique. `app/templates/chamados/partials/_js_resolver.html:398-498,573-600`, `app/chamados/services/lista_resolver_lavrada.py:383-436`.

Os resultados detalhados, referências aos testes e REDs correspondentes foram enviados à consolidação. Os blocos 3 e 4 da F4 permanecem [nao verificado]. [nao verificado]

## 27/12 21:33 · sessao 14a6ad98230c · - · - · origem=Ronald (tmux)

Validação em lote e validação integral da disputa têm guardas, universos e critérios distintos. Podem compartilhar o executor mecânico, conservando os leitores e as portas existentes (`app/chamados/views_cobrar.py:159-244,370-424`, `app/chamados/services/validacao.py:1212-1300`).

O cuidado adicional é o par de intervalo. A porta pode validar automaticamente a irmã, mas sua trava estrutural não identifica alterações no conteúdo da resposta. A confirmação precisa abranger as duas respostas quando ambas forem atingidas pelo ato, com releitura sob trava e recusa explícita se o alcance confirmado mudou (`app/chamados/services/materializacao.py:198-255,2388-2443`, `app/chamados/services/validacao.py:662-710`).

Os sete atos de Mais e suas permissões, ofertas, recusas, devolutivas, leitores e REDs foram enviados ao agente principal. Nenhum arquivo foi criado, editado ou apagado. Resultados de execução e comportamento futuro da F4 permanecem [nao verificado].

## 27/12 21:33 · sessao 8e90e2f0f497 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | commit 6beac8929e55caa924934395091ab3504aedbd94 | proximo: Ronald decidir o destino da obra | onde: bin/acorda.py:444

### Os sete bloqueios anteriores

1. **B19 — fechado na origem.** Releitura depois da exclusão dos escritores e da consulta à unidade, com fotografia da espera protegida. `bin/acorda.py:554-571; bin/rc_sem_colher.py:1028-1033`
2. **B20 — fechado na origem.** A confirmação do PID agora é lida depois da sondagem da trava. `bin/acorda.py:627-634`
3. **B18/B21 — cura parcial.** As listas independentes voltaram, mas consumo anteriormente confirmado pode voltar à lista. Bloqueio C abaixo. `bin/rc_sem_colher.py:482-486,1051-1068`
4. **B22 — fechado na origem.** Recibo histórico válido permite publicar novo plano legado. `bin/rc_sem_colher.py:507-527`
5. **B23 — fechado quanto à recusa 71.** Resta a impossibilidade de nova autorização após a divergência. Bloqueio D. `bin/acorda.py:470-471,536-542,579-581`
6. **B24 — cura parcial.** O ERRO respondido tem teto. A ausência persistente de resposta escapa dele. Bloqueio A. `bin/acorda.py:434-442,558-591`
7. **B25 — cura parcial.** Conserva a lease enquanto a unidade vive, mas pode conservá-la indefinidamente depois do término. Bloqueio B. `bin/acorda.py:444-451`

### Cinco bloqueios da segunda volta

- **A. GO sem resposta.** Relé publica INDEFINIDO, bloqueia em `readline` e conserva a trava. A recuperação encontra o lançador ocupado e pula o teto; o juiz continua calando o gatilho. B24 falharia com executor que permanece sem responder. `bin/acorda.py:434-442,558-591; bin/codex_admissao.py:286-301; bin/rc_sem_colher.py:515-523`
- **B. Vaga presa.** Após RC, registro ilegível, estado derivado `divergencia` ou consulta systemd inconclusiva impedem para sempre a saída do laço, enquanto persistirem. Escritura incompleta tem produtor real. O titular aguarda EOF conservando a lease. Registro ilegível gera aviso global; divergência gera recibo; consulta inconclusiva gera apenas stderr. B25 falharia exigindo destino finito nesses três casos. `bin/acorda.py:362-379,444-451,528-530,558-574; bin/tentativa.py:32-41; bin/codex_admissao.py:301-306`
- **C. Verde consumido reaparece.** Volta verde, sucessor confirmado, outra tentativa corrompe o registro, diagnóstico colhido por V6. `_volta_valida` invalida também o consumo histórico e o antigo `r.rc` volta à lista. B18+B13 falhariam exigindo que apenas o diagnóstico novo acordasse a sessão. `bin/rc_sem_colher.py:276-278,482-491,628-638; bin/tentativa.py:32-41`
- **D. Nova autorização impossível após recusa.** B23 produz divergência 71 sem `resultado`. A sessão publica nova autorização para a mesma etapa. O despachante recusa pela reserva antiga sem resultado, enquanto o juiz considera o novo gatilho utilizável. B23 seguido de nova autorização falharia. `bin/acorda.py:536-542,579-581; bin/rc_sem_colher.py:515-523; bin/colher_rc.py:106-134`
- **E. Vermelho pode perder a evidência na espera.** A volta publica vermelho; antes da consulta, o construtor publica outro `.rc` mais recente na mesma obra. O juiz escolhe somente o último, inclusive depois da marca V6 dele. B14 falharia exigindo a evidência da volta nesse ordenamento. `bin/acorda.py:612-622; bin/codex_pergunta.sh:869-880; bin/rc_sem_colher.py:276-278,628-638`

### Demais perguntas

- **Caso de origem:** nominalmente correto. C permite acordada pelo verde já consumido; E permite silêncio sobre o vermelho. `bin/tests/test_acorda.sh:996-1018`
- **Uma vez só:** exclusão global, reserva durável e trava de abertura protegem contra duplicação na mesma autorização. Quedas recuperáveis cobertas; A e D deixam passos sem abertura. `bin/acorda.py:463-485,535-546,627-645`
- **Registro ilegível:** legado independente e antecedente continuam despacháveis. Recibos registrados antes consumidos podem retornar; diagnóstico V6 é separado. `bin/acorda.py:665-680; bin/rc_sem_colher.py:373-378,482-491,1055-1064`
- **Legados e travas:** caminho legado preservado, sujeito à vaga retida em B. A ordem inversa entre abertura e `lanca.lock` não demonstrou deadlock, pois a sondagem da abertura sob a trava global é não bloqueante. `bin/acorda.py:353-359,465-468,558,669-680`
- **Proibidos:** diff restrito aos três arquivos de código e quatro selos. Cron existente, unidade transitória e juízes existentes. Wrapper, Stop, tentativa e suite fora das alterações. Acesso efetivo da construção à árvore viva [nao verificado]. `x_1_diff.patch; app/config/crons.py:363; bin/tentativa.py:154-162`

### Selos e fila

- B18, B19, B19_espera, B20, B21, B22, B23, B24 e B25 apresentam RED pelo motivo contratado. B21 substitui predicados de listas por dublês; B24 injeta ERRO respondido; B25 simula unidade que termina e responde à consulta. `x_8_red_por_caso.txt:1-9; bin/tests/test_acorda.sh:1504-1535,1582-1638`
- Seis selos completos verdes e 28 defeitos plantados apanhados, conforme dado fornecido. `x_6_selos_na_vm.txt:1-6; x_7_defeitos.txt:26-53`
- **Fila 1 — destino: selos.** Dependência da velocidade permanece em B13/B14_espera, B23 e B25, com cortes temporais e prazos reais. `bin/tests/test_acorda.sh:1304-1310,1426-1431,1575,1625`

**Portão encerrado com bloqueio**, pelo princípio de regressão, entrega obrigatória incompleta e dúvida material. `CLAUDE.md:166-171`

## 27/12 21:33 · sessao 7a03bd671f81 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs e plantar os mutantes | onde: app/chamados/tests/test_resolver_lavrado.py:63

## Decisões implementadas

| Decisão | Onde |
|---|---|
| D-1 | Adaptação da fotografia e reutilização dos filtros e contadores. `app/chamados/services/resolver_lavrado.py:102–169` |
| D-2 | Identidade composta nos contados da lista e compatibilidade com a chave visual do calendário. `app/chamados/services/resolver.py:225,308–311` |
| D-3, D-26 | Escolha da fonte na entrada da lista. A gaveta conserva `da_pessoa`. `app/chamados/views_resolver.py:263,328–341` |
| D-4 | Disponibilidade e atualização dos recortes de HE pela autoridade existente. `app/chamados/services/resolver_lavrado.py:68–99` |
| D-6, D-7 | União dos alcances pendentes e montagem global compartilhada, antes dos filtros. `app/chamados/services/resolver_lavrado.py:34–61,156–169` |
| D-13 | Validade por pedido e transação `REPEATABLE READ, READ ONLY`. `app/chamados/services/resolver_lavrado.py:19–26,147–155`, `app/chamados/views_resolver.py:243–251` |
| D-14 | Origem e geração no marco assinado. `app/chamados/views_resolver.py:86–107,265–284` |
| D-16 | Recuperação da resposta composta e conferência do instante. `app/chamados/services/resolver_lavrado.py:127–145` |
| D-27, D-28 | Horário integral, indicação de leitura viva, aviso de reinício e atualização parcial por seletor de ID. `app/templates/chamados/resolver.html:27–30`, `app/templates/chamados/partials/_js_resolver.html:155` |
| D-29 | Exclusão da HE antes da contagem e retirada da pílula sem permissão. `app/chamados/services/resolver_lavrado.py:72–73`, `app/chamados/views_resolver.py:219–236` |
| D-30 | Imports de `ponto` locais às funções. `app/chamados/services/resolver_lavrado.py:69,174` |

## REDs escritos

Falhas previstas na BASE por leitura estática. Execução e morte dos mutantes **[nao verificado]**.

Todas as referências `T` abaixo correspondem a `app/chamados/tests/test_resolver_lavrado.py`.

| RED | Asserção que deve cair na BASE | Teste | [nao verificado]
|---|---|---|
| 37 | Horário integral presente e fonte global não chamada | T:63 |
| 38 | Igualdade dos recortes pela fonte preparada | T:76 |
| 39 | Navegação e recuo com horário da geração preparada | T:94 |
| 40 | Indicação de leitura viva em cada condição inválida | T:108 |
| 41 | GPS e demais contadores da fonte viva | T:136 |
| 42 | Retorno à primeira página quando a validade muda | T:153 |
| 43 | Dois casos remanescentes após sobreposição | T:167 |
| 44 | Caso transferido para Cobrar e contadores da união | T:181–188 |
| 45 | Principal deslocado para a segunda página | T:433 |
| 46 | Aviso falho seleciona leitura viva | T:190 |
| 47 | Contadores vivos durante aviso falho | T:136 |
| 48 | Aviso falho invalida o avanço anterior | T:153 |
| 49 | Página pela geração confirmada durante publicação ocupada | T:317 |
| 50 | GPS, contador e horário da mesma fotografia durante commit concorrente | T:350–361 | [nao verificado]
| 51 | Reinício após mudança da geração | T:365–369 |
| 52 | HE excluída dos casos, números e pílulas | T:198 |
| 53 | Distinção entre retrato ausente e zero medido | T:212–229 |
| 54 | Novo retrato aparece mantendo a origem preparada | T:218–223 |
| 55 | Duas identidades HE nos contados | T:231 |
| 56 | Resposta histórica coerente e tratamento do empate | T:371 |
| 57 | Supervisor atual e espera avançando à meia-noite | T:248 |
| 58 | Uma partição global e fechamento do alcance do destino | T:263 |
| 59 | Sessão conserva leitura viva após falha das emissões e elimina marcador reconciliado | T:284 |
| 60 | Lista antiga preparada e gaveta pela autoridade atual | T:308 |

## Defeitos para plantar

Fragmentos vigentes → mutantes propostos para certificação.

**R** = `app/chamados/services/resolver_lavrado.py`  
**V** = `app/chamados/views_resolver.py`  
**S** = `app/chamados/services/resolver.py`

| RED | Local e alteração literal |
|---|---|
| 37 | V:266 — `if dados is None:` → `if True:` |
| 38 | V:216 — `vivos = dados['vivos']` → `vivos = resolver.do_quadro(dados['vivos'], lado, motivo)` |
| 39 | V:284 — `vistas_ordenadas[-recuo:]` → `vistas_ordenadas[:recuo]` |
| 40a | R:21 — `controle is None` → `False`, retirando também os acessos ao controle ausente nesse ramo |
| 40b | R:21 — `controle.aviso_estado != 'controle_completo'` → `False` |
| 40c | R:21 — `controle.versao_controle != lavra.VERSAO_LISTA` → `False` |
| 40d | R:24 — `lavra._carimbo_valido(instante, agora)` → `instante is not None` |
| 40e | R:24 — `agora - instante <= timedelta(minutes=25)` → `True` |
| 40f | R:153 — `if not linhas or any(any(lavra._metadados_invalidos(l, agora)) for l in linhas):` → `if any(any(lavra._metadados_invalidos(l, agora)) for l in linhas):` |
| 40g | R:153 — `any(any(lavra._metadados_invalidos(l, agora)) for l in linhas)` → `False` |
| 41, 47 | V:216 — `vivos = dados['vivos']` → `vivos = resolver_lavrado._adaptar(list(resolver_lavrado.CasoResolverLavrado.objects.all()))` |
| 42, 48, 51 | V:101 — `if filtro_anterior == busca and geracao_anterior == geracao:` → `if filtro_anterior == busca:` |
| 43 | R:61 — `return [l for l in linhas if l.colaborador_id not in alcance] + atuais` → `return [l for l in linhas if l.colaborador_id not in alcance]` |
| 44 | R:61 — `return [l for l in linhas if l.colaborador_id not in alcance] + atuais` → `return [l for l in linhas if l.colaborador_id not in alcance] + [l for l in atuais if l.lado == resolver.RESOLVER]` |
| 45 | R:61 — `+ atuais` → `+ atuais[:50]`, conjuntamente deslocando a seleção do universo para antes da sobreposição, conforme M15 |
| 46 | R:37 — `a.aviso_estado == 'falha'` → `False` |
| 49 | R:149 — `geracao = _controle(agora)` → aquisição de `lavra.publicacao_exclusiva()` antes de `_controle(agora)`, devolvendo leitura viva quando ocupada |
| 50 | V:250 — `'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'` → `'SET TRANSACTION ISOLATION LEVEL READ COMMITTED, READ ONLY'` | [nao verificado]
| 52 | R:72–73 — `if he_central is None: return chamados` → `if he_central is None: return linhas` |
| 53 | V:298 — `he_medicao, he_ausentes = _medicao_he(he_central, empresas, filtros, timezone.localdate(agora))` → `he_medicao, he_ausentes = ('medida' if any(c['motivo'] == resolver.MOTIVO_HE for c in dados['vivos']) else 'ausente'), []` |
| 54 | R:91 — `if hora > geracao or (relavra is not None and relavra > geracao) or mudou_janela:` → `if False:` |
| 55 | V:306 — `resolver.chave_contada(c)` → `c['chave']` |
| 56 | R:137 — `DecisaoPergunta.composta(p, agora=max(linha.lista_lavrada_em, linha.resposta_em))` → `DecisaoPergunta.composta(p)` |
| 57 | R:192 — `return resolver.apresentar_linhas(casos, agora=agora)` → `return resolver.apresentar_linhas(casos, agora=casos[0]['lavrada'].lista_lavrada_em)` |
| 57, supervisor | S:271 — `donos = estrutura.donos_dos_postos({c['posto'].pk for c in casos if c['posto']})` → `donos = {}` |
| 58 | R:50 — `for lote in lavra.fonte_lista_resolver(agora=agora, pessoas=alcance)` → `for pessoa in pessoas for lote in lavra.fonte_lista_resolver(agora=agora, pessoas={pessoa})` |
| 59 | R:36 — `falhas = sessao.get('resolver_leitura_viva', {})` → `falhas = {}` |
| 59, limpeza | R:58 — `sessao.pop('resolver_leitura_viva')` → `pass` |
| 60 | V:340 — substituir a leitura de `resolver.da_pessoa` pelo recorte preparado da pessoa |

## Apetite

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produção | 292 | 380 |
| Testes | 450 | 450 | [nao verificado]

Contagem dos sete arquivos alterados, por `git diff --numstat` e contagem integral dos dois arquivos novos. Referências principais em `app/chamados/services/resolver_lavrado.py:1–192` e `app/chamados/tests/test_resolver_lavrado.py:1–447`.

## Saldos para certificação

- A sobreposição utiliza uma montagem canônica global compartilhada, com fechamento de alcances individuais. Seu custo para uma, cinco e vinte pessoas permanece **[nao verificado]**. `app/chamados/services/resolver_lavrado.py:44–51`
- A compatibilidade do token da gaveta conserva a chave antiga para HE de identidade visual singular. As colisões recebem chaves compostas. `app/chamados/services/resolver.py:308–311`
- Os mutantes de paginação antecipada do RED 45 e mudança de leitor da gaveta do RED 60 precisam de confirmação experimental da mordida. **[nao verificado]**
- AST dos cinco Python alterados e `git diff --check` passaram. Execução dos REDs, concorrência PostgreSQL, smoke de clique nas duas cascas, suíte e tempos de produção **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_resolver.py:243, testemunha=app/chamados/services/lista_resolver_lavrada.py:121 e app/chamados/services/resolver.py:141, RED=37–60, quem-mais-le=app/chamados/views_resolver.py:328 e app/core/context_processors.py:59, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:33 · sessao 30bf00fbeb53 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe no teto: nao | proximo: Ronald decidir o saldo da volta | onde: app/ponto/portas/celula.py:1753

## 1. Censo das quedas

**Ponto — 194 quedas.** A distribuição de x_6 é 120 erros, 59 falhas da catraca do relógio, sete falhas dos contratos SQL e oito falhas do OS6. Os três últimos grupos correspondem aos testes abaixo. [nao verificado]

| Grupo de erros | Quantidade | Causa |
|---|---:|---|
| Cadastro futuro, sem banco e variantes C3, C3 folgas, C4, C5, C5b, C5d, C5e | 81 | Dublê sem os avisos importados em `app/ponto/portas/celula.py:405,809,1603,1688,1753`. |
| Juiz único eventos | 17 | Mesmo problema em anotar e apagar batidas. `app/ponto/registro_batida.py:388,461`. |
| Justificativas C10, C13 e C14 | 10 | Módulo sintético sem o aviso da vinculação. `app/chamados/services/vinculos.py:90-91`. |
| E4b C5 | 8 | Imports novos no nascimento do chamado e nas portas da célula. `app/chamados/signals.py:215`, `app/ponto/portas/celula.py:405,1753`. |
| Razão sobra | 2 | Imports novos na geração e anotação. `app/ponto/portas/celula.py:1688`, `app/ponto/registro_batida.py:388`. |
| Reversão exportada | 2 | Aviso e atributos ausentes na montagem sintética. `app/ponto/portas/celula.py:1603-1604`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-521`. |

Os imports ausentes são defeitos dos dublês durante os testes e defeitos de integração do produto perante a trava do pouso. O rastro individual dos casos posteriores ao corte de x_7, assim como os números 118 e 13 atribuídos às exceções, está [nao verificado]. [nao verificado]

**As 59 falhas da catraca são defeito do produto.** Foram acrescentadas três leituras de relógio nos interiores de `regenerar_celulas_vinculo`, `gerar_celulas_periodo` e `salvar_e_emitir`. Todos os mutantes consultam o censo integral e encontram também essas violações. `app/ponto/portas/celula.py:406,1730,1814`, `app/ponto/tests/test_cadastro_futuro_c5e.py:373-386,586-605,624-649`.

**Os sete contratos SQL** são os quatro cenários de batida com furos, gravação de estado, gate da premissa e fronteira da transição. O custo do aviso já tem cobrança própria de INSERT, SAVEPOINT e RELEASE. Os deltas individuais e a atribuição integral dos excessos estão [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354,389-405,435-440,468-472,509-552,587-595`.

**Chamados — as 12 quedas de x_6.**

| Queda | Diagnóstico |
|---|---|
| `test_C11_reuso_acorda_origem_depois_do_save_no_trecho_real` | **Teste e produto.** A montagem deixa escapar uma consulta ao ORM real. A nova consulta também contraria a captura anterior em memória, sob trava, que o teste protege. `app/chamados/tests/test_e4_expand.py:387-411`, `app/chamados/models.py:3654-3658`, `app/chamados/services/fio.py:1256`. |
| `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` | **Teste.** Falta o aviso no módulo sintético e a fotografia do alcance anterior. `app/chamados/tests/test_os6_relogio_memoria.py:339-363`, `app/chamados/services/fio.py:1251-1263`. |
| `test_RED_s2_lavra_o_slot_da_resposta_anterior_no_corte` | **Teste.** Falta `veredito_lavrado` na pergunta compartilhada. `app/chamados/tests/duble_pergunta.py:45-50`, `app/chamados/veredito_lavrado.py:290`. |
| `test_custo_do_evento_no_recompute_e_2_queries_e_so_quando_fecha` | O delta 5 em vez de 2 é explicado pelos três SQL do aviso. **Teste com orçamento anterior à obra.** Deve conservar a cobrança dos dois SQL originais e cobrar os três novos separadamente. `app/chamados/tests/test_c20_juiz3_outbox.py:179-194`, `app/chamados/services/lista_resolver_lavrada.py:380-389`. |
| `test_custo_do_evento_queries_e_tempo` | **Regressão de custo do produto.** 340 contra 300. O caminho da religação ganhou avisos. A decomposição dos 40 SQL está [nao verificado]. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:236-257`, `app/chamados/rejuncao.py:98-108`, `app/chamados/services/vinculos.py:95-106`. |
| `test_MORDE_sem_o_atomic_proprio`, P3 e P4 (2) | **Teste.** O atomic interno de `salvar_costura` mascara a retirada do atomic exterior. Ajustar os positivos e mutantes para conservar a cobrança da transação exterior. `app/chamados/services/fio.py:1255,1335,1493`, `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200`. |
| `test_nenhuma_funcao_de_modulo_nova` | **Produto.** Três escritores novos nasceram em models, contrariando o contrato. `app/chamados/models.py:1887-1909`, `app/chamados/tests/test_contract_deus_objeto.py:19-28`. |
| `test_RED_zero_escrita_antes_da_trava_na_disputa` | **Produto.** Três blocos atômicos fazem save sem adquirir a trava da ordem. `app/chamados/models.py:2471-2472,2641-2642,2660-2661`, `app/chamados/tests/test_e1_v9.py:532-538`. |
| `test_contagem_dos_asserts_igual_ao_main` | **Teste.** Quatro cobranças de aviso foram acrescentadas. Atualizar a igualdade de 72 para 76 conserva o selo. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34,88-98`, `app/chamados/tests/test_e4b_c4v7_memoria.py:443,518-524`. |
| `test_porta_do_lote_repassa_os_campos_ao_update` | **Teste.** O UPDATE conserva `**outros`, mas seu resultado agora passa pela variável `n` antes do retorno. `app/chamados/models.py:4142-4151`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871`. |
| `test_C11_reversao_emite_dentro_do_atomic_do_DNA` | **Teste.** Mudou o argumento da chamada, conforme item 3. `app/chamados/tests/test_e4_expand.py:335-344`. |

**Escala — duas quedas.**

- `test_RED_L3_calendario_sem_foto_confirma_e_grava_pela_edicao`: dublê sem aviso, mesma família do cadastro futuro. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,181`, `app/ponto/portas/celula.py:405`. Exceção individual [nao verificado].
- `test_o_censo_e_a_lista_congelada_nos_dois_sentidos`: defeito de produto. O alcance do aviso reproduziu o predicado SQL de vigência. Deve recorrer à autoridade existente, preservando o alcance conservador das pessoas afetadas. `app/chamados/services/lista_resolver_lavrada.py:431-437`, `app/escala/alimentacao.py:227-237`, `app/escala/tests/test_contract_juiz_escala.py:370-381`.

**BASE 952cabf7b:** a cópia não contém metadados Git acessíveis. Nenhuma queda efetivamente reproduzida na BASE [nao verificado]. As causas dependentes dos novos avisos estão identificadas acima. Queda comprovadamente alheia à obra [nao verificado].

## 2. Os oito OS6 — defeito mais grave

1. O teste substitui `chamados.models` por um objeto sem `avisar_resolver`. `app/ponto/tests/test_os6_turno_aberto_saida.py:473-476`.
2. A gravação da saída dispara `_nucleo_post_save_batida`, que chama o recompute. `app/ponto/tests/test_os6_turno_aberto_saida.py:367-373`, `app/ponto/signals.py:19-48`.
3. O recompute detecta o turno que fechou e tenta emitir seu evento no mesmo atomic. `app/ponto/nucleo.py:61-70,90-97`.
4. O **ImportError** acontece antes do INSERT do EventoCelula. O import é incondicional, inclusive com `avisar=False`. `app/ponto/portas/celula.py:1753-1758`.
5. `_recompute_around` captura a exceção, registra `_log.exception` e deixa prosseguir a gravação da batida. A cobrança de `[(12, dia)]` encontra `[]`. `app/ponto/signals.py:19-33`, `app/ponto/tests/test_os6_turno_aberto_saida.py:569`.

A exceção efetivamente registrada em cada um dos oito testes está [nao verificado]. O percurso acima demonstra a falha determinística do ambiente montado. [nao verificado]

**Há também percurso real de produto.** Na janela de pouso, o arquivo novo pode pedir o símbolo ao módulo antigo ainda em memória. A transação do recompute é desfeita, levando consigo o fato da célula, enquanto a batida prossegue. É precisamente a família de incidente documentada pela trava. `bin/import_tardio_contra_o_ar.py:3-17`, `app/ponto/nucleo.py:61-70`, `app/ponto/signals.py:19-33`.

Ocorrência efetiva desta perda em produção [nao verificado].

As falhas ordinárias dos INSERTs do aviso têm savepoints próprios e registro de causa. O defeito acima ocorre antes dessa proteção. `app/chamados/services/lista_resolver_lavrada.py:375-402`.

## 3. C11 — ordem dentro da transação

A reversão conserva a ordem requerida: UPDATE condicional do DNA, aviso 3 e emissão do EventoCelula sem duplicar o aviso. Tudo dentro do mesmo atomic. `app/ponto/portas/celula.py:1584-1605`.

O teste procura literalmente `emitir_evento_celula(cel)` entre as expressões desse bloco. Proponho duas linhas de teste, cobrando a sequência aviso/evento com `avisar=False` e a precedência do UPDATE. Mutantes que retirem, antecipem ou movam o evento para fora do atomic devem cair. `app/chamados/tests/test_e4_expand.py:335-344`.

## 4. Conta das duas curas

**(a) Ensinar os dublês existentes.**

- Uma linha em `duble_pergunta.py` resolve o campo `veredito_lavrado` para as perguntas compartilhadas. `app/chamados/tests/duble_pergunta.py:45-50`.
- Os nomes importados tardiamente exigem cerca de oito linhas nos ambientes do ponto e escala. Existem montagens e substituições independentes de `sys.modules`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:393,464`, `app/ponto/tests/test_juiz_unico_eventos.py:135`, `app/ponto/tests/test_e4b_c5_sem_banco.py:102`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50`.
- Mais quatro ou cinco linhas para completar os objetos sintéticos. `app/ponto/tests/test_justificativa_entrada_c13.py:63-75`, `app/ponto/tests/test_justificativa_celula_c14.py:16-19`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1005-1007`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-502`.

**Conta proposta: 0 produto / 12–13 teste**, somente nesses ambientes. Com OS6, reaponte histórico, dublê da pergunta e C11, chega a 20–21 linhas de teste, excedendo o saldo em 8–9, ainda com outros vermelhos pendentes. A trava do pouso também permanece. `bin/import_tardio_contra_o_ar.py:168-203`.

**(b) Serviço próprio dos avisos, com transporte síncrono.**

Mover os três emissores para serviço independente e ligar o escritor real no carregamento de `chamados.signals`, pelo `ready` existente. Os chamadores importam a porta no topo. O sinal explícito conserva também os atos em lote. `app/chamados/apps.py:8-10`, `app/chamados/models.py:1887-1909`, `app/ponto/portas/celula.py:2122-2125`.

Conta proposta de produto:

| Alteração | Inclusões |
|---|---:|
| Serviço com emissores e sinal | até 29 |
| Imports de topo nos 11 chamadores e models | 12 |
| Imports mistos que conservam nomes antigos | 3 |
| Chamada `_modelos.avisar_pergunta_resolver` | 1 |
| Ligação síncrona ao escritor existente | 5 |
| Três ajustes de carimbo de aviso | 3 |
| **Subtotal** | **53/62** |

Referências: `app/chamados/models.py:1887-1909`, `app/chamados/services/fio.py:1251,2012`, `app/chamados/signals.py:135,215,294`, `app/ponto/portas/celula.py:406,1730,1814`. Conta da edição construída [nao verificado].

Essa rota cura também o contrato Deus-objeto e os imports tardios. Os executores AST precisam receber os nomes novos explicitamente, pois omitem imports de topo. Duas inclusões nos pontos compartilhados de montagem, mais o import de `Mock`, atenderiam vários ambientes. `app/chamados/tests/e4_apoio.py:8-19,23-39`.

**Saldo insuficiente para a cura inteira:** mesmo com essa economia, a proposta abaixo consome 12 linhas de teste. Restariam pelo menos outras 16 na estimativa desta rota, além da solução integral do custo SQL e das três travas. Total efetivo [nao verificado]. [nao verificado]

## 5. PEDIDO PARCIAL — condicionado ao corte do Ronald

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, mesma volta.

APETITE: uma passada, até 53 linhas de produto e 12 de teste, contando as que entram. A conclusão integral permanece bloqueada pelas pendências acima. [nao verificado] [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: saída fecha turno, grava o fato da célula e avisa a tabela pronta dentro da transação. `app/ponto/nucleo.py:61-70`.

ARQUIVOS: produto, `chamados/models.py`, `chamados/signals.py`, `chamados/veredito_lavrado.py`, `chamados/services/{avisos_resolver,fio,relavra_via,arquivo,validacao,vinculos,contexto,texto}.py`, `ponto/portas/celula.py`, `ponto/registro_batida.py`, todos sob `app/`. Testes, exclusivamente os de D-3 a D-9.

leitores:
- `app/ponto/nucleo.py:61-97` — fato do turno fechado.
- `app/chamados/tests/test_e4_expand.py:335-344` — atomic do DNA.
- `bin/import_tardio_contra_o_ar.py:64-82,168-203` — imports contra o ar.

escritores:
- `app/chamados/models.py:1887-1909` — emissores a transferir.
- `app/chamados/services/lista_resolver_lavrada.py:370-402` — escritor único do aviso.
- `app/ponto/portas/celula.py:1753-1758` — emissão do fato.

decisoes:
- D-1. Transferir os emissores e ligar síncronamente o escritor existente, preservando escopo, instante, UUID, atomicidade e registro de falhas. `app/chamados/models.py:1887-1909`, `app/chamados/services/lista_resolver_lavrada.py:370-402`.
- D-2. Conservar a autoridade do relógio. Usar carimbo já disponível ou o instante próprio da emissão do aviso. `app/ponto/portas/celula.py:406,1730,1814,2082-2085`.
- D-3. Completar os ambientes AST compartilhados com os três avisos, respeitando dublês explícitos — 3 linhas. `app/chamados/tests/e4_apoio.py:8-39`.
- D-4. Completar o ambiente importado do juiz único — 1 linha. `app/ponto/tests/test_juiz_unico_eventos.py:122-151`.
- D-5. Completar célula e ambiente da reversão — 2 linhas. `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-525`.
- D-6. Completar o veredito no dublê compartilhado e a leitura do alcance anterior no OS6 — 2 linhas. `app/chamados/tests/duble_pergunta.py:45-50`, `app/ponto/tests/test_os6_turno_aberto_saida.py:225`.
- D-7. Completar o instante do evento sintético — 1 linha. `app/ponto/tests/test_e4b_c5_sem_banco.py:1005-1007`.
- D-8. Ajustar o endereço do patch que isola as chaves explícitas — 1 linha. `app/chamados/tests/test_avisos_resolver.py:33`.
- D-9. Cobrar a ordem UPDATE, aviso, evento no atomic da reversão — 2 linhas. `app/chamados/tests/test_e4_expand.py:335-344`.

RED:
- Os oito OS6 devem recuperar o fato 12 e conservar a cobrança de zero engolidos. `app/ponto/tests/test_os6_turno_aberto_saida.py:103-124,569,666-668`.
- Falha do INSERT do aviso conserva o fato e registra a causa. `app/chamados/tests/test_avisos_resolver.py:70-130`.
- Retirar o evento ou deslocá-lo para fora do atomic derruba C11. `app/chamados/tests/test_e4_expand.py:335-344`.

perguntas de lei: 0

PROIBIDO: py_compile, criar `__pycache__`, `except` que engula erro, afrouxar ou pular teste, retirar cobrança, mexer nos selos C12, subir teto do relógio, rodar suite ou migrate, commit. [nao verificado]

ENTREGA: conta das inclusões, mutantes literais, pendências individualizadas e código guardado. O reaponte histórico, C11 reuso, contagem de asserts, selo par ato/coluna, P3/P4, custos SQL, cobertura de escala e travas da disputa ficam fora deste pedido parcial, conforme referências do censo. A leitura do verificador só abre depois de resolvidas as pendências e comprovados os vizinhos verdes [nao verificado].

## 27/12 21:30 · sessao 7f1ccb61043f · - · - · origem=Ronald (tmux)

- **120 erros em ponto**, agrupados: cadastro futuro sem banco 26, C3 8, C3 folgas 6, C4 10, C5 12, C5b 12, C5d 5, C5e 2; juiz único eventos 17; C10 2, C13 5, C14 3; E4b C5 8; razão sobra 2; reversão exportada 2. Os rastros individuais depois do corte de x7 são [nao verificado].
- **74 falhas**: 59 da catraca de relógio, sete dos tetos SQL e oito OS6. As 59 compartilham o censo integral, inclusive durante mutantes de um único arquivo. `app/ponto/tests/test_cadastro_futuro_c5e.py:586-605,624-649`.
- **Relógio, produto:** três novas leituras nos interiores anteriormente congelados. `app/ponto/portas/celula.py:406,1730,1814`. A última pode usar `cel.insumos_em`, gravado por `carimbar`: `:2082-2085`. O restante exige preservar a injeção do relógio e o carimbo do aviso.
- **Escala, produto:** duplicação da forma ORM da vigência em `app/chamados/services/lista_resolver_lavrada.py:432`, detectada por `app/core/censo_pergunta2.py:63-99`. O juiz `app/escala/alimentacao.py:227-237` também exclui vínculo inativo sem fim, diferença a preservar conscientemente no alcance conservador.
- **Sete tetos SQL:** `app/ponto/tests/test_selo_chokepoint_escrita.py:435-440,468-472,509-552,587-595`. Já existe cobrança explícita das três consultas adicionais do aviso `:389-405`. Seus deltas individuais [nao verificado].
- **Dublês:** mínimo estático proposto de oito linhas para nomes dos avisos, quatro ou cinco para atributos e relógio, antes dos demais reparos. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:393,464`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50`, `app/ponto/tests/test_juiz_unico_eventos.py:135`, `app/ponto/tests/test_e4b_c5_sem_banco.py:102,1005`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80,276`, `app/ponto/tests/test_justificativa_entrada_c13.py:63-75`, `app/ponto/tests/test_justificativa_celula_c14.py:16-19`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-521`. Os auxiliares `app/chamados/tests/duble_pergunta.py:11-15,40-46` e `app/chamados/tests/e4_apoio.py:14-39,51-77` não compartilham a instalação dos módulos falsos.
- **Produto, opção b:** aproximadamente 39 linhas físicas só para transferência das funções e importações, antes das demais curas. Os extratores AST não executam importações de topo. Sinal real de gravação pode eliminar dependência dos dublês, mas não cobre sozinho `bulk_update` ou todos os dias de reavaliação. `app/ponto/portas/celula.py:405-421,2124`, `app/chamados/tests/e4_apoio.py:14-39`. A trava também reprova módulo local novo em import tardio. `bin/import_tardio_contra_o_ar.py:64-82,168-199`.
- A BASE não está disponível em Git nesta cópia. Quedas efetivas nela [nao verificado]. Nenhuma execução de testes nem escrita de arquivos realizada. [nao verificado] [nao verificado]

## 27/12 21:30 · sessao 7b12cc3c1972 · - · - · origem=Ronald (tmux)

- **Deus-objeto:** defeito do produto. Os três emissores novos violam a casa do escritor definida no teste. Movê-los para serviço, preservando reexportações necessárias. `app/chamados/models.py:1887-1909`, `app/chamados/tests/test_contract_deus_objeto.py:19-28`.
- **Censo escala:** defeito do produto. A janela de vigência foi reproduzida. Substituir por `q_vinculo_cobre_a_data(dia)`, com import no topo, duas linhas de produto. `app/chamados/services/lista_resolver_lavrada.py:431-433`, `app/escala/alimentacao.py:227-237`, `app/core/censo_pergunta2.py:64-96`, `app/escala/tests/test_contract_juiz_escala.py:370-380`.
- **C11 reversão:** defeito do teste. O evento permanece no atomic do UPDATE do DNA, depois do aviso 3. Uma linha de teste compara a sequência dos dois calls, incluindo `avisar=False`. `app/ponto/portas/celula.py:1584-1605`, `app/chamados/tests/test_e4_expand.py:335-344`.
- **C11 reuso:** o teste compila a porta real, mas não instala o seu `self.modules`, por isso o SELECT chega ao ORM real. A consulta é também desnecessária no produto: antes da mutação já existe a fotografia em memória da pergunta, sob trava. Preservar o contrato original sem consulta, capturando o alcance anterior antes de alterar a pergunta. `app/chamados/tests/test_e4_expand.py:387-411`, `app/chamados/models.py:3654-3658,3701-3702`, `app/chamados/services/fio.py:1248-1263`. Os outros três chamadores podem capturar o alcance antes da mutação. `app/chamados/services/fio.py:1346,1500`, `app/chamados/rejuncao.py:151-153`.
- **Dois mutantes de atomic:** defeito da medição. O helper `salvar_costura` acrescenta uma profundidade, inclusive com `savepoint=False`. Os dois atomic exteriores continuam presentes. Quatro linhas de teste para comparar `x > ent + 1` nos positivos e mutantes, conservando o número de saves. `app/chamados/services/fio.py:1255,1335,1493,1999`, `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200`.
- **Travas:** defeito do produto. Três métodos de Disputa agora salvam dentro de atomic sem adquirir a trava da ordem antes da escrita. Corrigir a ordem e avaliar a releitura sob trava. `app/chamados/models.py:2471-2472,2641-2642,2660-2661,3274-3284`, `app/chamados/tests/test_e1_v7_catracas.py:353-384`, `app/chamados/tests/test_e1_v9.py:532-538`.
- **Custo recompute:** aviso acrescenta INSERT, SAVEPOINT e RELEASE, explicando o delta 5 em lugar de 2. Cobrar os dois antigos e os três adicionais, inclusive um único INSERT de aviso. `app/ponto/portas/celula.py:1754-1759`, `app/chamados/services/lista_resolver_lavrada.py:380-389`, `app/chamados/tests/test_c20_juiz3_outbox.py:179-194`.
- **Custo E2:** o callback religa cada chamado vivo, cuja porta passou a emitir aviso. O excesso medido é 40 consultas. Quantidade efetiva de INSERTs e decomposição do excesso [nao verificado]. Preservar o teto original das operações de negócio e cobrar separadamente os avisos, sem simplesmente aumentar 15 para 17. `app/ponto/portas/celula.py:644-659`, `app/chamados/rejuncao.py:98-108`, `app/chamados/services/vinculos.py:95-106`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:221-257`.
- **Contagem de asserts:** uma linha de teste, 72 → 76, conservando a igualdade e o mutante de retirada de assert. Os quatro asserts adicionais tratam dos avisos. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34,88-98`, `app/chamados/tests/test_e4b_c4v7_memoria.py:443,518-524`.

A mudança do caminho dos avisos deve considerar que os executores AST isolados não carregam imports de topo e que um emissor real tentaria consultar o banco durante esses testes. `app/chamados/tests/e4_apoio.py:7-19`. O teste das chaves explicitamente emitidas também usa patch no caminho antigo. `app/chamados/tests/test_avisos_resolver.py:33`. A trava acusa inclusive import tardio de módulo novo. `bin/import_tardio_contra_o_ar.py:168-203`.

Comparação com a BASE indisponível na cópia sem metadados Git. Quedas efetivas na BASE [nao verificado].

## 27/12 21:30 · sessao c34736911f5c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: registrar as respostas e seguir as tres obras nas respectivas vezes | onde: CLAUDE.md:189 [nao verificado]
ITENS: (1) verde — HAIKU | (2) verde — FOLHA | (3) verde — CENTRAL. Fundamento: CLAUDE.md:29 e CLAUDE.md:193. [nao verificado]

**DIVERGENCIA**

Nenhuma no texto do aval fornecido, consideradas suas emendas expressas (x_1_aval.txt:5-8).

**OBSERVACAO**

1. HAIKU: a emenda resolve a indisponibilidade do diário, que reside na mensageria e opera em best-effort. A medida aceita respeita o limite anterior de 3 s. (mensageria/nucleo/diario.py:128-147; app/docs/CORTES.md:2899).
2. FOLHA: o juiz existente é `frescor_dos_retratos`. Ele já fornece o rótulo, a hora da foto e a comparação com o fechamento. A frase complementar cabe na apresentação. (app/folha/retrato_folha.py:1620-1680).
3. FOLHA: preservar a condição visual anterior de Reabrir. A tela esconde o botão em período trancado, embora a porta aceite o ato. (app/templates/ponto/_fech_linha.html:61; app/ponto/views.py:1474).
4. CENTRAL, linha 2: **não amplia permissões**. Quem abre a Resolver já satisfaz `_is_gestor`, exigido pela Central, além de `ver_saude_sistema`. A Central hoje marca todas as mensagens daquele colaborador. A nova ação restringe ao chamado escolhido, com `lado='dp'` e `autor_tipo='colaborador'`. (app/chamados/views_resolver.py:40; app/chamados/views.py:975-982; app/chamados/services/nota.py:126).
5. CENTRAL, linha 1: existem o seletor `_disputa_do_chamado`, que delega a `disputas_do_chamado_em_lote`, e a porta `validar_inline`, que chama `acao_validar_pergunta` e exige `gerir_chamados` e área. O alcance é a disputa aberta eleita, inclusive por chamado-destino. (app/chamados/services/fio.py:121,165; app/chamados/views_cobrar.py:159-244).
6. CENTRAL, linha 1: o contrato deve aproveitar `resposta_vista`, conferida sob trava na validação individual. A prévia deve contemplar também a irmã que a porta possa validar atomicamente, preservando o par. (app/chamados/services/fio.py:1009; app/chamados/services/validacao.py:659-706).
7. CENTRAL: os dez destinos correspondem à parada fornecida. O telefone já é opcional no cadastro e condiciona o atalho da Central. Os dois lotes informados satisfazem a condição de Regularizar batidas. (x_2_as_tres_paradas.txt:3; app/colaboradores/models.py:339; app/templates/chamados/partials/_lista_chamados.html:57; app/docs/CORTES.md:2936).
8. DINHEIRO: o aval não autoriza alteração de competência exportada, escala, vínculo ou tabela nova. Os atos posteriores do administrador conservam suas portas existentes, inclusive o carimbo de aprovação em competência entregue. (x_1_aval.txt:8; CLAUDE.md:193; app/ponto/services/fechamento.py:1658-1699).
9. RITO: compatível com dossiê, RED, teto, verificador, certificação da inteira, opus final e merge/deploy. (CLAUDE.md:277; .claude/skills/fila-e-dossie/SKILL.md:32-34; .claude/skills/suite-e-pistas/SKILL.md:14-23; .claude/skills/cura-e-selos/SKILL.md:39-55; app/docs/LEIS.md:135).

**NAO VERIFICADO**

Registro do TRES-RESPOSTAS-2712-2125 no CORTES, estado das paradas no RELATO, medições independentes de produção e resultados dos futuros testes. [nao verificado] [nao verificado]

## 27/12 21:29 · sessao 5db540d34fd8 · - · - · origem=Ronald (tmux)

- **Os oito OS6:** `chamados.models` sintético não fornece `avisar_resolver` (`app/ponto/tests/test_os6_turno_aberto_saida.py:473-476`). A gravação chama o receiver real, que executa o recompute (`app/ponto/signals.py:46-48`, `app/ponto/nucleo.py:61-70,90-97`). O import incondicional falha antes do INSERT de EventoCelula (`app/ponto/portas/celula.py:1753-1758`). `_recompute_around` absorve a exceção e registra `_log.exception` (`app/ponto/signals.py:19-33`). Os oito param na primeira cobrança de evento `[(12,dia)]` (`app/ponto/tests/test_os6_turno_aberto_saida.py:569`), antes da cobrança de zero engolidos (`:666-668`).

- **Defeito real de produto:** a janela de implantação com disco novo e módulo antigo carregado reproduz o ImportError, conforme o caso histórico documentado em `bin/import_tardio_contra_o_ar.py:3-17`. Nesse percurso, o fechamento materializado e seu evento são desfeitos juntos, enquanto o receiver deixa a gravação da batida prosseguir. `app/ponto/nucleo.py:61-70`, `app/ponto/signals.py:19-33`. Ocorrência concreta nesta produção [nao verificado]. Falhas ordinárias dos INSERTs do aviso são tratadas com savepoints próprios e rastros (`app/chamados/services/lista_resolver_lavrada.py:375-402`).

- **Outros defeitos de teste que aparecerão após corrigir o import:** falta a leitura `.values().get()` do estado anterior no dublê OS6 (`app/ponto/tests/test_os6_turno_aberto_saida.py:39-58,225`, `app/chamados/services/fio.py:1256`). Uma linha implementando o `values` no gerente sintético resolve essa ausência. Falta `veredito_lavrado` no dublê comum (`app/chamados/tests/duble_pergunta.py:45-50`), lido incondicionalmente em `app/chamados/veredito_lavrado.py:290`. Uma linha `campos.setdefault('veredito_lavrado', '')` antes do `return` atende vários casos e preserva valores explícitos. No reaponte histórico, também faltam `chamado_destino_id=None` e a fotografia explícita do resultado do `values().get()` (`app/chamados/tests/test_os6_relogio_memoria.py:339-350,363`). Duas linhas, além da solução do import.

- **Selo par ato/coluna:** o UPDATE conserva `**outros`, mas passou a ser atribuído a `n` antes do aviso e do retorno. O teste exige pai AST `Return`. Ajustar para cobrar a atribuição ao resultado posteriormente retornado, mantendo a cobrança de todos os campos. Uma a duas linhas propostas. `app/chamados/models.py:4142-4151`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:861-871`.

- **Relógio:** as 57 falhas da catraca têm causa comum nas leituras adicionais de relógio em `app/ponto/portas/celula.py:406,1730,1814`. O teste exige lista exata de violações, inclusive em cada mutante (`app/ponto/tests/test_cadastro_futuro_c5e.py:329-393,603-681`). São defeitos do produto perante a catraca. A cura deve receber o instante da borda ou aproveitar carimbo real pertinente, conservando o teto e as cobranças.

- BASE 952cabf7b sem metadados Git acessíveis nesta cópia. Execução e comparação direta [nao verificado].

## 27/12 21:28 · sessao 3ae8308c8061 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 15 | proximo: fechar o contrato e construir na vez | onde: x_9_tres_respostas_2125.txt:5 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. x_8_terceira_conferencia.md:2; x_5_texto_corrigido.txt:3-10; x_9_tres_respostas_2125.txt:5. [nao verificado]

### DIVERGENCIA

Nenhuma. D1 e D2 encerradas. CLAUDE.md:26-32,238-243; x_9_tres_respostas_2125.txt:5; app/docs/CORTES.md:2268.

### OBSERVACAO

- **Correção 2 aprovada.** A dispensa agora é expressa e restrita à mensageria antiga ou inacessível. O prazo interno de 2,9 s, a folga de rede e o registro imediato preservam a obrigação nas demais quedas. x_5_texto_corrigido.txt:6-10; x_9_tres_respostas_2125.txt:5.
- O escritor canônico permanece `diario.gravar`. A construção deve evitar duplicação quando o caminho de hoje também chegar a `copiloto.responder`. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/copiloto.py:624-640.
- **Correção 1 permanece aprovada.** Conserva a exceção cadastral e a referência temporal do pedido. app/docs/CORTES.md:2268,2898.
- As correções não introduzem divergência nova. CLAUDE.md:26-32; x_5_texto_corrigido.txt:3-10.
- Incorporar integralmente as doze observações de x_6 e as observações 13 a 15 de x_8 ao contrato. x_6_primeira_conferencia.md:11-22; x_8_terceira_conferencia.md:17-19.
- Na observação 13, provar escrita efetiva, ausência de duplicação e conservação da hora original, respeitando a dispensa de entrega posterior. A demora do modelo deve produzir registro no diário. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/models.py:217; x_5_texto_corrigido.txt:7-10.
- A medida está aceita pelo Ronald, inclusive o prazo de 2,9 s. x_9_tres_respostas_2125.txt:5.
- Registrar `RESPONDIDA por TRES-RESPOSTAS-2712-2125`, fechar o contrato com censo e teto de duas voltas, respeitar a vez atualizada e o encerramento sem LACO. x_9_tres_respostas_2125.txt:9; app/docs/CORTES.md:2902-2903,2940,2961; .claude/skills/fila-e-dossie/SKILL.md:34.

### NAO VERIFICADO

- Execução independente da medida, conteúdo da referência guardada, estado dos pousos e vagas, registro do x_9 no commit, implementação futura, notas e selos [nao verificado]. [nao verificado]

## 27/12 21:20 · sessao cc780b4daca1 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e executar os portoes da VM | onde: bin/acorda.py:554

## Entrega

As sete curas e a fila 1 foram implementadas na cópia autorizada.

| Caso | Sítio da cura |
|---|---|
| B19 — reconciliação do registro e fotografia da espera | `bin/acorda.py:554`, `bin/rc_sem_colher.py:1028` |
| B20 — confirmação do GO | `bin/acorda.py:628` |
| B21/B18 — isolamento do registro ilegível e colheita V6 | `bin/acorda.py:510`, `bin/colher_rc.py:110` |
| B22 — nova autorização sobre resultado histórico | `bin/rc_sem_colher.py:481` |
| B23 — recusa 71 após GO revogado | `bin/acorda.py:463` |
| B24 — recuperação finita do executor | `bin/acorda.py:583` |
| B25 — continuidade da lease até término da unidade | `bin/acorda.py:444` |
| Fila 1 — prazos dos ensaios | `bin/tests/test_acorda.sh:1305,1359,1419,1426` |

[Diff completo](/tmp/tmp.ABG7XlpzUg/orq.diff)

### Contagem

| Arquivo | Linhas acrescentadas | Linhas retiradas |
|---|---:|---:|
| bin/acorda.py | 111 | 66 |
| bin/rc_sem_colher.py | 95 | 51 |
| bin/colher_rc.py | 10 | 4 |
| bin/tests/test_acorda.sh | 253 | 13 |
| bin/tests/test_colher_rc.sh | 8 | 0 |
| bin/tests/test_rc_sem_colher.sh | 2 | 2 |
| **Código** | **216 / 250** | **121** |
| **Testes** | **263 / 270** | **15** | [nao verificado]

Contagem registrada em [orq-numstat.txt](/tmp/tmp.ABG7XlpzUg/orq-numstat.txt:1).

## RED sobre a BASE

| Caso | Falha observada |
|---|---|
| B18 | Registro ilegível cala legado independente e antecedente |
| B19 | Fechamento perdido durante a reconciliação |
| B19_espera | Fotografia permite escritor entre trilha e recibo |
| B20 | PID publicado vira GO incerto | [nao verificado]
| B21 | Registro ilegível cala listas independentes |
| B22 | Verde histórico impede plano novo | [nao verificado]
| B23 | GO revogado sem RC 71 |
| B24 | ERRO persistente sem diagnóstico |
| B25 | Lease solta com unidade viva |

Os nove ensaios retornaram rc 1 sobre a BASE. [Registro dos REDs](/tmp/tmp.ABG7XlpzUg/red-base-final.log:1).

## GREEN local

| Ensaio | Resultado |
|---|---|
| `test_acorda.sh --volta` | 29/29, rc 0, 14 s |
| `test_rc_sem_colher.sh --volta` | 9/9, rc 0 |
| `test_colher_rc.sh` | 23/23, rc 0 |
| Mutantes novos e reancorados | 18/18 deram RED |

Evidências em [ACORDA](/tmp/tmp.ABG7XlpzUg/green-acorda-volta.log:1), [juiz](/tmp/tmp.ABG7XlpzUg/green-juiz.log:1), [colheita](/tmp/tmp.ABG7XlpzUg/green-colher.log:1) e [mutantes](/tmp/tmp.ABG7XlpzUg/orq-mutantes.log:1).

**Pendências de conferência**

- C15 passou. O selo retornou rc 1 na conferência posterior do barramento systemd, indisponível no ambiente. [Saída](/tmp/tmp.ABG7XlpzUg/green-c15.log:1). [nao verificado]
- Os selos legados completos da ACORDA e do juiz criam commits nas fixtures, ação vedada nesta chamada. `bin/tests/test_acorda.sh:69`, `bin/tests/test_rc_sem_colher.sh:113`.
- Prova da cura da lease com systemd real, selos completos na VM, certificação RED-CERTO pelo Code, inteira, bateria, verificador, APROVA-DIFF e semana [nao verificado].

## Defeitos a plantar

Dez defeitos anteriores reancorados, sete novos e um complemento específico para a fotografia da espera. Cada trecho `antes` ocorre uma única vez no código curado. Os 18 mutantes foram exercitados isoladamente. [JSON completo](/tmp/tmp.ABG7XlpzUg/orq-mutantes.json:1) · [Resultados](/tmp/tmp.ABG7XlpzUg/orq-mutantes.log:1).

```json
[
  {
    "n": 2,
    "arquivo": "bin/acorda.py",
    "linha": 544,
    "antes": "                reserva = dict(dados, passo='orq-' + uuid.uuid4().hex)\n                _duravel(trilha, reserva)\n                reservas[identidade] = reserva",
    "depois": "                reserva = dict(dados, passo='orq-' + uuid.uuid4().hex)\n                reservas[identidade] = reserva",
    "caso": "B02",
    "selo": "test_acorda.sh",
    "regra": "Reserva persistida antes de GO."
  },
  {
    "n": 3,
    "arquivo": "bin/acorda.py",
    "linha": 554,
    "antes": "        if estado in ('reservada', 'aberta') or fato == 'tentativa vinculada ausente':\n            if estado == 'aberta' and reserva.get('tentativa') != fato['tentativa']:",
    "depois": "        if estado in ('reservada', 'aberta') or fato == 'tentativa vinculada ausente':\n            if estado == 'aberta':\n                from datetime import datetime\n                idade = time.time() - datetime.fromisoformat(fato['hora']).timestamp()\n                if idade > 180 and em_plano and not pausada:\n                    _duravel(trilha, dict(declaradas[identidade], passo='orq-' + uuid.uuid4().hex))\n                    continue\n            if estado == 'aberta' and reserva.get('tentativa') != fato['tentativa']:",
    "caso": "B03",
    "selo": "test_acorda.sh",
    "regra": "Preservar a identidade apos 180 segundos."
  },
  {
    "n": 4,
    "arquivo": "bin/acorda.py",
    "linha": 558,
    "antes": "            if _ocupada(raiz, reserva, 'lancador') or _ocupada(raiz, reserva, 'abertura'):",
    "depois": "            if _ocupada(raiz, reserva, 'abertura'):",
    "caso": "B02",
    "selo": "test_acorda.sh",
    "regra": "Excluir o lancador atrasado."
  },
  {
    "n": 8,
    "arquivo": "bin/acorda.py",
    "linha": 564,
    "antes": "                if _unidade_viva(raiz, fato['tentativa']) is not False:\n                    continue",
    "depois": "                if _unidade_viva(raiz, fato['tentativa']) is not False:\n                    if em_plano and not pausada:\n                        _duravel(trilha, dict(declaradas[identidade], passo='orq-' + uuid.uuid4().hex))\n                    continue",
    "caso": "B05",
    "selo": "test_acorda.sh",
    "regra": "Unidade viva conserva o passo."
  },
  {
    "n": 10,
    "arquivo": "bin/acorda.py",
    "linha": 298,
    "antes": "        except (ValueError, TypeError, KeyError, AttributeError):\n            return {}, f'registro: linha {numero} ilegivel'",
    "depois": "        except (ValueError, TypeError, KeyError, AttributeError):\n            continue",
    "caso": "B18",
    "selo": "test_acorda.sh",
    "regra": "Integridade global do registro."
  },
  {
    "n": 12,
    "arquivo": "bin/acorda.py",
    "linha": 441,
    "antes": "            if resposta.startswith('PID '):\n                fim = sai.readline().decode()  # RC da porta, a verdade vem do registro",
    "depois": "            if resposta.startswith('PID '):\n                pai = os.getppid()\n                if pai == 1:\n                    return\n                try:\n                    pfd = os.pidfd_open(pai)\n                except ProcessLookupError:\n                    return\n                try:\n                    if pfd in select.select([sai, pfd], [], [], reserva['teto'] + 65)[0]:\n                        return\n                finally:\n                    os.close(pfd)\n                fim = sai.readline().decode()  # RC da porta, a verdade vem do registro",
    "caso": "B03_lease",
    "selo": "test_acorda.sh",
    "regra": "Lease apos morte da ACORDA."
  },
  {
    "n": 13,
    "arquivo": "bin/acorda.py",
    "linha": 604,
    "antes": "            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}: {_pista(raiz, reserva)}')",
    "depois": "            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}')",
    "caso": "B08",
    "selo": "test_acorda.sh",
    "regra": "Consultar o pedido remoto comprovado."
  },
  {
    "n": 14,
    "arquivo": "bin/acorda.py",
    "linha": 599,
    "antes": "                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    if titular is not None:\n                        _despacha_volta(titular, raiz, reserva, filhos, trava_global)",
    "depois": "                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    _despacha_volta(titular, raiz, reserva, filhos, trava_global)",
    "caso": "B09",
    "selo": "test_acorda.sh",
    "regra": "Despacho condicionado a admissao."
  },
  {
    "n": 16,
    "arquivo": "bin/acorda.py",
    "linha": 637,
    "antes": "        if 'sucessor' not in reserva:\n            if os.path.lexists((raiz/reserva['depois'][1]).with_name('r.rc')):",
    "depois": "        if reserva.get('sucessor') != 'GO':\n            if os.path.lexists((raiz/reserva['depois'][1]).with_name('r.rc')):",
    "caso": "B11",
    "selo": "test_acorda.sh",
    "regra": "Consumo unico apos LANCADO."
  },
  {
    "n": 18,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 540,
    "antes": "        return _zero(rc_txt) and (self.consumiu(\n            caminho, mtime, plano_publicado=self.plano_do(caminho), rc_txt=rc_txt,\n        ) or self.vai_consumir(caminho, rc_txt))",
    "depois": "        if (Path(caminho).name == 'r.rc' and not _zero(rc_txt)\n                and str(Path(os.path.relpath(caminho, self.raiz)).with_name('lanca.sh')) in self.reservas_volta):\n            return True\n        return _zero(rc_txt) and (self.consumiu(\n            caminho, mtime, plano_publicado=self.plano_do(caminho), rc_txt=rc_txt,\n        ) or self.vai_consumir(caminho, rc_txt))",
    "caso": "B14_espera",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Vermelho registrado acorda a sessao."
  },
  {
    "n": 21,
    "arquivo": "bin/acorda.py",
    "linha": 560,
    "antes": "            # A ausencia so vale depois de excluir os escritores e, se aberta, a unidade.\n            eventos, erro = _registro_voltas(raiz)\n            estado, fato = _estado_volta(raiz, reserva, eventos)",
    "depois": "            # A ausencia so vale depois de excluir os escritores e, se aberta, a unidade.",
    "caso": "B19",
    "selo": "test_acorda.sh",
    "regra": "Reler registro apos excluir escritores."
  },
  {
    "n": 22,
    "arquivo": "bin/acorda.py",
    "linha": 628,
    "antes": "            ocupado = _ocupada(raiz, reserva, 'sucessor')\n            if go.is_file() and re.match(r'^PID [0-9]+\\n', go.read_text()):",
    "depois": "            confirmado = go.is_file() and re.match(r'^PID [0-9]+\\n', go.read_text())\n            ocupado = _ocupada(raiz, reserva, 'sucessor')\n            if confirmado:",
    "caso": "B20",
    "selo": "test_acorda.sh",
    "regra": "Confirmar GO na foto posterior a exclusao."
  },
  {
    "n": 23,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 1051,
    "antes": "    vivas = list(_obras_vivas(raiz, agora, ac))  # a UNICA passagem por logs/: as quatro listas leem esta foto",
    "depois": "    if ac.registro_voltas[1]:\n        return 0\n    vivas = list(_obras_vivas(raiz, agora, ac))  # a UNICA passagem por logs/: as quatro listas leem esta foto",
    "caso": "B21",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Erro do registro nao cala listas independentes."
  },
  {
    "n": 24,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 510,
    "antes": "            if reserva.get('sucessor') != 'LANCADO' and self._volta_consumiu(reserva, rc_txt):\n                return True\n            if reserva.get('sucessor') == 'GO':\n                return False",
    "depois": "            return reserva.get('sucessor') != 'LANCADO' and self._volta_consumiu(reserva, rc_txt)",
    "caso": "B22",
    "selo": "test_colher_rc.sh",
    "regra": "Resultado historico valido permite novo plano."
  },
  {
    "n": 25,
    "arquivo": "bin/acorda.py",
    "linha": 471,
    "antes": "                return 71\n            eventos, erro = _registro_voltas(raiz)",
    "depois": "                return 0\n            eventos, erro = _registro_voltas(raiz)",
    "caso": "B23",
    "selo": "test_acorda.sh",
    "regra": "Revogacao apos GO retorna 71."
  },
  {
    "n": 26,
    "arquivo": "bin/acorda.py",
    "linha": 583,
    "antes": "                if 'primeiro_erro' not in reserva:",
    "depois": "                if True:",
    "caso": "B24",
    "selo": "test_acorda.sh",
    "regra": "Janela de ERRO nao se renova."
  },
  {
    "n": 27,
    "arquivo": "bin/acorda.py",
    "linha": 444,
    "antes": "                if nome == 'lancador':\n                    while True:\n                        eventos, erro = _registro_voltas(raiz)\n                        estado, fato = _estado_volta(raiz, reserva, eventos)\n                        if not erro and (estado == 'reservada' or\n                                estado in ('aberta', 'fechada') and _unidade_viva(raiz, fato['tentativa']) is False):\n                            break\n                        time.sleep(.2)\n",
    "depois": "",
    "caso": "B25",
    "selo": "test_acorda.sh",
    "regra": "Lease ate prova terminal da unidade."
  },
  {
    "n": 28,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 1032,
    "antes": "                fcntl.flock(arquivo, fcntl.LOCK_SH)\n                return _julga(raiz, relato, min_idade, resumo)",
    "depois": "                return _julga(raiz, relato, min_idade, resumo)",
    "caso": "B19_espera",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Fotografia da espera exclui escritor."
  }
]
```

A certificação permanece com o Code e o opus verificador, conforme `.claude/skills/codex-e-agentes/SKILL.md:22-23`.

## 27/12 21:19 · sessao deb02556b7f3 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, conferir os mutantes e fechar os saldos de cobertura | onde: app/chamados/tests/test_avisos_resolver.py:204

Construção entregue na cópia autorizada, sobre a BASE `d623bbf8206eae8fb66de9d105f1a175b8fc5df7`.

## Decisões

- **D-5:** marcador `X-Resolver` nos POSTs comuns e HTMX, com delimitação pelas rotas existentes. `app/templates/chamados/partials/_js_resolver.html:529,757` e `app/chamados/services/lista_resolver_lavrada.py:291`
- **D-5a:** emissão síncrona pelos sinais dos escritores efetivos, utilizando o produtor do B1. `app/chamados/signals.py:423`
- **D-5b:** emissão da HE dentro de cada atomic existente, conferindo o resultado da porta. `app/chamados/services/resolver_he.py:118,134,168`
- **D-5c:** alcance dos dois participantes da troca e do desfazer pela trilha da permuta. `app/chamados/signals.py:478–486`
- **D-5d:** alcance dos colaboradores vinculados ao template alterado. `app/chamados/services/limbo_folgas.py:90–102`
- **D-5e:** fotografia E4B inclui os avisos e exige correspondência com o alcance efetivo do fato. `app/chamados/services/foto_e4b.py:155–178,329–339`
- **D-22:** invalidação do controle com `nowait=True`. Na falha dos três sinais, o B3 recebe `request.session['resolver_leitura_viva']`, contendo os identificadores afetados e seus instantes, registrados após o commit. `app/chamados/services/lista_resolver_lavrada.py:307–326`
- **D-23:** saída antecipada dos receivers fora do contexto Resolver. Provas de contagem SQL escritas, execução [nao verificado]. `app/chamados/signals.py:425,480` e `app/chamados/tests/test_avisos_resolver.py:222–263`
- **D-24:** conferência estática dos imports A16 nos arquivos alterados passou. `app/core/tests/test_contract_direcao_a16.py:68–110`
- **D-25:** nenhuma alteração em `ponto/` ou `folha/`. A completude experimental das fronteiras externas permanece [nao verificado].

## REDs

As falhas na BASE abaixo são previstas pela leitura. Execução e morte dos mutantes [nao verificado].

| RED | Asserção que deve cair na BASE | Teste | [nao verificado]
|---|---|---|
| 17 | Aviso 12 pendente dentro do atomic da validação | `app/chamados/tests/test_avisos_resolver.py:106` |
| 18 | Aviso 12 da pergunta recusada | `app/chamados/tests/test_resolver_decide.py:273–274` |
| 19 | Aviso somente após confirmação da data ou correção | `app/chamados/tests/test_resolver_decide.py:284–306` |
| 20 | Alcance após aceitar, advertir e retratar GPS | `app/chamados/tests/test_resolver_decide.py:87,112,135` |
| 21 | Aviso da exceção aprovada e ausência dele no rollback | `app/chamados/tests/test_resolver_decide.py:464,473` |
| 22 | Aviso 6 ao encerrar, zero aviso na nota pura | `app/chamados/tests/test_resolver_decide.py:215,221` |
| 23 | Dois UUIDs próprios na decisão e reautorização HE | `app/chamados/tests/test_resolver_decide.py:761` |
| 24 | Primeiro dia conserva fato e aviso após falha do segundo | `app/chamados/tests/test_avisos_resolver.py:180` |
| 25 | Aviso 33 da proposta recusada | `app/chamados/tests/test_resolver_decide.py:1211` |
| 26 | Avisos dos irmãos aprovados e rollback do conjunto | `app/chamados/tests/test_resolver_decide.py:892,898` |
| 27 | Alcance das duas pessoas vinculadas ao template | `app/chamados/tests/test_resolver_decide.py:1092` |
| 28 | Avisos 36 da régua e 21 da realocação | `app/chamados/tests/test_resolver_decide.py:1108,1149` |
| 29 | Primeiro dia do lote conserva ausência e aviso | `app/chamados/tests/test_avisos_resolver.py:362` |
| 30 | Avisos da devolução de horário e das justificativas | `app/chamados/tests/test_resolver_decide.py:308,1069` |
| 31 | Novos UUIDs no flip, retratação e desfazer | `app/chamados/tests/test_avisos_resolver.py:204` |
| 32 | Ida e volta alcançam ambos, rollback elimina avisos e arquivos | `app/chamados/tests/test_avisos_resolver.py:321,336` |
| 33 | Decisão confirmada com publicação ocupada, avisos pendentes e falhas | `app/chamados/tests/test_avisos_resolver.py:131,170` |
| 34 | Zero aviso externo e emissão no controle positivo Resolver | `app/chamados/tests/test_resolver_decide.py:173` |
| 35 | Mesmo número de consultas com os receivers conectados e desconectados | `app/chamados/tests/test_avisos_resolver.py:222` |
| 36 | Aviso permitido na foto e alcance de terceiro recusado | `app/chamados/tests/test_e4b_c4v7_memoria.py:502` |

## Defeitos para plantar

| RED | Trecho vigente → mutante |
|---|---|
| 17 | `if campos & {'validada_em', 'data_conferida_em'}:` → `if campos & {'data_conferida_em'}:` |
| 18 | `if n and (origem := requisicao_resolver()) is not None:` → `if False:` |
| 19 | Em `conferir_data_do_fato`, emitir antes de `if not just:`, inclusive sem justificativa. |
| 20 | `ato = _Ato.RETRATAR_BATIDA if 'retratada_em' in campos else _Ato.REGISTRAR_BATIDA` → retornar quando `retratada_em` estiver nos campos. |
| 21 | Inserir emissão antes de `limpeza_fotos = ExitStack()` na decisão de exceção. |
| 22 | Em `processar_post_fio`, emitir ato 6 após `_anotar()` mesmo quando só houve resposta livre. |
| 23 | `if not resultado['no_op'] and (origem := requisicao_resolver()) is not None:` → condicionar também a `resultado['criada']`. |
| 24 | Envolver o laço `for dia, visto in dias:` em atomic exterior. |
| 25 | `_Ato.RECUSAR_PROPOSTA if instance.estado == sender.RECUSADA else _Ato.ALTERAR_VINCULO` → `_Ato.TRANSICIONAR_CHAMADO`. |
| 26 | Transferir a emissão do receiver de ausência para depois do retorno da view. |
| 27 | `for cid in ids:` → `for cid in [chamado.colaborador_id]:` |
| 28 | Suprimir `avisar_ato_resolver(origem, AvisoResolver.TipoAto.REGUA_CONFIANCA, _ec.colaborador_id)`. |
| 29 | Envolver o laço de dias de `veredito_celula_view` em atomic exterior. |
| 30 | Suprimir a emissão explícita após `reabrir_para_correcao`. |
| 31 | Na chamada de `emitir_aviso_resolver`, acrescentar `chave_evento=UUID(int=colaborador_id)`. |
| 32 | `for cid in sorted({lado['colaborador_id'] for lado in dados['celulas'].values()}):` → emitir somente para a pessoa do endereço. |
| 33 | Exigir controle completo antes da emissão, reutilizar UUID por pessoa, propagar a falha do produtor ou substituir `nowait=True` por `nowait=False`. |
| 34 | `request = requisicao_resolver()` → `request = REQUISICAO_DA_TRILHA.get()`. |
| 35 | `if request is None or raw:` → `if raw or (request is None and sender._meta.model_name != 'batida'):` |
| 36 | `if not linha['aviso_do_colaborador']:` → `if False:` |

Sítios dos mutantes em `app/chamados/signals.py:423–486`, `app/chamados/services/validacao.py:1090–1094,1125–1187`, `app/chamados/services/resolver_he.py:118–168`, `app/chamados/services/limbo_folgas.py:99–102`, `app/chamados/views.py:475–484`, `app/chamados/services/lista_resolver_lavrada.py:307–326` e `app/chamados/services/foto_e4b.py:155–178`. Os mutantes de fronteira adicionalmente referenciam `app/chamados/views_resolver.py:406–420`, `app/chamados/services/fio.py:1140–1169` e `app/ponto/views.py:3627–3685`.

## Apetite

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produção | 230 | 300 |
| Testes | 420 | 420 | [nao verificado]

Contagem por `git diff --numstat`. AST dos Python alterados e `git diff --check` passaram.

## Saldos

- RED 25 ainda precisa da prova específica de que recusar uma proposta sobre chamado vivo conserva seus fatos.
- RED 30 ainda precisa exercitar individualmente os demais ramos de horário pelo calendário.
- RED 31 ainda precisa completar os cinco estados da matriz.
- RED 36 possui prova da fotografia e da cerca em memória. Falta exercitar o rollback promovido pelo comando E4B para aviso de terceiro.

Esses saldos, os REDs executados, a concorrência PostgreSQL, os números efetivos de consultas e a suíte inteira permanecem [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_resolver.py:393, testemunha=app/chamados/signals.py:423 e app/ponto/portas/celula.py:1380, RED=17–36 acima, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:329, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:13 · sessao 119056a7f945 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | proximo: decidir as divergencias de situacao e frescor, mantendo os blocos independentes despachaveis na sua vez | onde: app/docs/CORTES.md:2953-2963

# PARTE A — Dossiê FOLHA-GESTAO-ETAPA-3

## Abertura da obra

O corte literal FOLHA-IGUAL-A-ANTIGA-2712-2015 autoriza os itens (1) a (5), com as correções de x_4 incorporadas. A troca do menu é outro pouso. `app/docs/CORTES.md:2948-2964`.

A comparação x_5 é o inventário de referência desta obra, com 173 itens. Seus resultados passam aos pedidos de construção abaixo. A reprodução integral da comparação foi dispensada no pedido.

A cópia contém os arquivos de produto das etapas 1 e 2. O BACKLOG registra a etapa 1 no ar em `6cea42d80` e a parte A da etapa 2 em `b0e567457`. `app/docs/BACKLOG.md:3065-3068`.

O hash informado é `952cabf7ba879fdb5eb5a93b071195bc1ad6bd6e`. A confirmação independente do HEAD está [nao verificado], pois a árvore fornecida não possui o diretório Git.

### Entrada de obra

| Pergunta | Resposta |
|---|---|
| Já faz | Parcialmente. A Folha possui motivos, pessoas, horas gravadas, PDF, Raio-X do recorte, TXT, rescisão e histórico. Faltam as leituras e atos do corte. `app/folha/views_gestao.py:59-179` |
| Quanto afeta | 609 pessoas em dezembro e 661 em novembro, conforme x_6, pela autoridade `app/ponto/services/fechamento.py:511-571`. |
| Cabe em saída existente | Sim. Reutilizar leitores, portas de aprovação e reabertura, filtros, paginação e atalhos existentes. `app/docs/CORTES.md:2953-2957` |
| Depende de juiz em obra | Os juízes necessários já existem, com ressalva da apresentação da situação e da atualização do retrato. `app/ponto/services/fechamento_lista.py:52-143`, `app/docs/BACKLOG.md:2842`. |
| Apetite | Três blocos, um pouso, teto global de três voltas nos itens (1) a (5). `app/docs/CORTES.md:2960-2961`. |

Os números fornecidos satisfazem o limite de impacto da ENTRADA-DE-OBRA. A conferência independente da sonda permanece [nao verificado]. `CLAUDE.md:255-281`.

---

## 1. De onde sai cada dado

A autoridade da lista anterior é `montar_resumos(qs_colab, fech_por_colab, mes, ano, empresa_id)`. Retorna a lista ordenada e o mapa de vínculos de referência. A primeira página e os lotes seguintes usam essa mesma função. `app/ponto/services/fechamento_lista.py:52-59,67-143`, `app/ponto/views.py:1104-1118,1163-1183`.

| Dado | Fonte e representação |
|---|---|
| Colaborador | Cadastro do universo da competência, uma linha por pessoa. `app/ponto/services/fechamento_lista.py:75,94-120` |
| Posto | Posto do cadastro da pessoa. `app/templates/ponto/_fech_linha.html:34` |
| Escala | Vínculo de referência que responde pela janela da competência, com tipo e início. `app/escala/alimentacao.py:346-393` |
| Situação | `FechamentoMensal.status`, existência do mensal e turnos abertos gravados. `app/templates/ponto/_fech_linha.html:59-75` |
| Prontidão | `prontidao(fech, rows=...)`, retorna percentual, previsto, trabalhado e condição de medição. `app/folha/export.py:1203-1285` |
| Entra na folha | `classificar_export`, adaptado por `_folha_do_juiz`. Veredito e motivo. `app/ponto/services/fechamento_lista.py:33-49,85-92` |
| Causa provável | `FechamentoMensal.causa_espelho`, JSON materializado no fechamento. `app/ponto/services/fechamento.py:1347-1360` |
| Evidência | Campo `evidencia` do mesmo JSON. `app/templates/ponto/_fech_linha.html:35-39` |
| Trabalhadas | `horas_trabalhadas`, horas decimais gravadas. `app/ponto/models.py:417` |
| Noturnas | `horas_noturnas`, horas decimais gravadas. `app/ponto/models.py:418` |
| Extras | `horas_extras`, horas decimais gravadas. `app/ponto/models.py:419` |
| DSR | `horas_reflexo_dsr`, horas decimais gravadas. `app/ponto/models.py:472` |
| Turnos abertos | `turnos_abertos`, quantidade inteira de turnos gravada. `app/ponto/models.py:434`, `app/ponto/services/fechamento_lista.py:123` |
| Inconsistências | `inconsistencias`, quantidade gravada. `app/ponto/models.py:474` |
| Banco de horas | `saldo_banco_horas`, horas decimais com sinal. `app/ponto/models.py:473` |
| Aprovado quando | `aprovado_em`, data e hora do carimbo. `app/ponto/models.py:480` |
| Ausências | Registros da pessoa dentro da janela da empresa, de todos os estados, ordenados por data. Quantidade e lista. `app/ponto/views.py:1023-1031` |
| Justificativas | Registros pela data do turno dentro da janela, até dez, mais recentes primeiro. O contador do painel é o comprimento dessa lista limitada. `app/ponto/views.py:1023-1027`, `app/templates/ponto/partials/painel_fechamento.html:62-73` |

### Particularidades do percentual

O percentual é limitado a 100. O numerador usa o relógio realizado acrescido do abono, em minutos, e o denominador usa os minutos previstos. A coluna Trabalhadas expressa as horas líquidas do fechamento. Os valores têm significados diferentes. `app/folha/export.py:1253-1285`, `app/ponto/models.py:445-450`.

Há condições de espelho cego, ausência de vigência, afastamento e falta de cálculo. Devem conservar as apresentações correspondentes da tela anterior, inclusive a ausência de percentual em Todas as empresas. `app/folha/export.py:1203-1258`, `app/templates/ponto/_fech_linha.html:5-28`.

### Decisão técnica da pessoa aberta

Usar o mensal gravado também para banco, inconsistências, situação, causa e turno aberto. As quatro horas já seguem essa fonte na etapa 2. `app/folha/views_gestao.py:92-97`.

O painel anterior usa `fechamento_lido`, que pode derivar valores em memória nas competências sem guarda. Essa é uma diferença existente entre painel e lista anterior. `app/ponto/views.py:1016-1019`, `app/ponto/services/fechamento.py:804-818,2277-2285`.

Para cumprir o item (3), a nova apresentação deve consultar `prontidao` somente para a pessoa aberta, ler sua causa gravada e usar as consultas de ausências e justificativas já praticadas. `app/docs/CORTES.md:2955`, `app/folha/export.py:1203-1285`, `app/ponto/views.py:1023-1031`.

Há uma limitação importante no reaproveitamento integral de `montar_resumos`. Mesmo recebendo uma pessoa, a função chama `classificar_export` para toda a empresa. O juiz já aceita `fechamentos=[fechamento]`, conforme a própria porta individual de aprovação demonstra. Usar essa entrada individual quando necessário é o menor encaixe técnico disponível. `app/ponto/services/fechamento_lista.py:85-92`, `app/folha/export.py:881-917`, `app/ponto/views.py:1530-1533`.

A situação ainda possui um problema de autoridade, tratado no item seguinte.

---

## 2. Os nomes de situação

O modelo admite três valores de fechamento, `aberto`, `aprovado` e `exportado`. A ausência de fechamento constitui uma quarta condição de apresentação. `app/ponto/models.py:403-415`.

### Estado gravado, etiqueta e quadro

| Estado | Turnos | Etiqueta anterior | Quadro pelo corte |
|---|---:|---|---|
| aberto | 0 | Pendente | Pendentes |
| aberto | > 0 | T. Aberto | Turno aberto |
| aprovado | 0 | Aprovado | Aprovados |
| aprovado | > 0 | Aprovado | Aprovados e Turno aberto |
| exportado | 0 | Pendente | Nenhum desses três |
| exportado | > 0 | T. Aberto | Turno aberto |
| Sem fechamento | — | Sem dados | Sem cálculo |

Fonte de todas as linhas: `app/templates/ponto/_fech_linha.html:59-75`, `app/ponto/views.py:1185,1202,1238-1239`, `app/docs/CORTES.md:2954`.

Os demais rótulos são condições independentes.

| Rótulo | Predicado existente |
|---|---|
| Sem escala | Ausência de vínculo de referência na janela. `app/ponto/views.py:1203-1206` |
| Sem âncora | Fechamento aberto cujo `trava_do_grupo(travas)` resulta em `sem_ancora_12x36`. `app/ponto/views.py:43-55,1196-1201` |
| Sem cálculo | Pessoa pertencente ao universo, sem mensal gravado. `app/ponto/views.py:1202` |

Uma pessoa pode pertencer a mais de uma pílula. A soma das pílulas de Situação pode exceder o Total. `app/ponto/views.py:1185-1206,1238-1239`.

### Achado A2.1 — Pendentes

A conta expressa no corte é:

**Pendentes = fechamento existente, status aberto, turnos abertos iguais a zero.**

O filtro `pronto` da tela anterior já usa esse predicado. `app/templates/ponto/fechamento.html:118-134`.

O contador escondido usa outra conta, `len(resumos) - total_aprovados`, e inclui pessoas com turno aberto e sem cálculo. O filtro antigo por etiqueta usa o texto da célula. `app/ponto/views.py:1224`, `app/templates/ponto/fechamento.html:298-312,350-354`.

Portanto, a igualdade exigida com todas as etiquetas Pendente é verdadeira para aberto sem turno e falha para exportado sem turno. A linha exportada pode ainda ficar fora das seis pílulas caso tenha escala e nenhuma outra condição. Nesse caso a tela anterior continua mostrando Pendente. `app/templates/ponto/_fech_linha.html:59-75`.

### Achado A2.2 — Derivador único

Não há função Python única de situação na árvore atual. `montar_resumos` devolve os fatos e o template escolhe a etiqueta. O painel repete a escolha. `app/ponto/services/fechamento_lista.py:118-136`, `app/templates/ponto/_fech_linha.html:59-75`, `app/templates/ponto/partials/painel_fechamento.html:9-13`.

A Folha pode compartilhar uma única projeção entre suas pílulas, colunas e pessoa aberta. Para que também exista uma única implementação do rótulo entre as duas telas, seria necessário extrair a apresentação antiga e fazê-la ler a projeção comum. O corte proíbe alterar a tela anterior e `ponto/`, salvo a volta das ações. `app/docs/CORTES.md:2962`.

Levar as duas divergências às perguntas de lei 1 e 2.

### Medida do caso fornecido

Todos os fechamentos da sonda x_6 estão abertos. Aplicando o predicado acima:

| Competência | Empresa | Universo | Com mensal | Pendentes | Turno aberto | Sem cálculo |
|---|---:|---:|---:|---:|---:|---:|
| 12/2026 | 1 | 3 | 3 | 2 | 1 | 0 |
| 12/2026 | 2 | 484 | 480 | 328 | 152 | 4 |
| 12/2026 | 3 | 102 | 102 | 76 | 26 | 0 |
| 12/2026 | 4 | 20 | 20 | 13 | 7 | 0 |
| **12/2026** | **Total** | **609** | **605** | **419** | **186** | **4** |
| 11/2026 | 1 | 3 | 3 | 3 | 0 | 0 |
| 11/2026 | 2 | 522 | 518 | 404 | 114 | 4 |
| 11/2026 | 3 | 115 | 115 | 86 | 29 | 0 |
| 11/2026 | 4 | 21 | 21 | 17 | 4 | 0 |
| **11/2026** | **Total** | **661** | **657** | **510** | **147** | **4** |

Fonte dos dados: x_6, sonda fornecida. Predicado: `app/docs/CORTES.md:2954`, `app/templates/ponto/fechamento.html:118-134`.

Aprovados são zero nas duas competências medidas. Sem escala, Sem âncora e a existência de exportados em outras competências estão [nao verificado].

---

## 3. O universo e a junção

| Universo | Autoridade |
|---|---|
| Tela anterior | `universo_da_competencia`. Inclui pessoas que não estão desligadas e desligados com demissão a partir do início da janela da empresa. Inclui afastados e férias. `app/ponto/services/fechamento.py:511-571` |
| Retrato | Itens de `classificar_export`, pela chamada `fora_da_folha(com_itens=True)`, gravados pelo lavrador. `app/folha/retrato_folha.py:1394-1487`, `app/folha/export.py:903-911` |

A função anterior ainda inclui admitidos depois do fim da competência. Existe registro específico para essa questão, FECHAMENTO-CONTA-ADMITIDO-DEPOIS. `app/docs/CORTES.md:2727`.

### Diferenças possíveis

| Diferença | Explicação |
|---|---|
| Anterior menos retrato | Pessoas sem fechamento na lavratura, pessoas adicionadas depois da fotografia. `app/folha/export.py:903-911`, `app/folha/retrato_folha.py:1431-1487` |
| Retrato menos anterior | Mensais de pessoas que deixaram o universo da competência e divergências decorrentes de alteração posterior do cadastro. `app/ponto/services/fechamento.py:559-571`, `app/folha/export.py:903-911` |

Os IDs e tamanhos efetivos das duas diferenças estão [nao verificado]. Os quatro sem cálculo de cada competência em x_6 não comprovam a ausência de fotografia anterior dessas pessoas.

### Decisão técnica D-1

Manter os três baldes e motivos com a autoridade do retrato. O modo colunas e o quadro Situação usam o universo da tela anterior.

Juntar por `colaborador_id`, com empresa e competência preservadas no contexto. O registro mensal tem unicidade por colaborador, mês e ano. Pessoas exclusivas do retrato continuam consultáveis nos motivos e pessoas exclusivas do universo anterior aparecem nas colunas. Nenhuma pessoa recebe dois mensais ou dois valores da mesma competência. `app/ponto/models.py:486-493`, `app/folha/views_gestao.py:59-97`, `app/docs/CORTES.md:2954-2955`.

Há diferença adicional em Todas as empresas. A função antiga percorre todas as empresas cadastradas, enquanto a nova utiliza `empresas_visiveis`, que exclui inativas e empresas de diagnóstico. A decisão técnica é conservar o alcance da Folha em sombra e conferir a igualdade por empresa visível, conforme o Pronto. `app/ponto/services/fechamento.py:559-571`, `app/colaboradores/queries.py:78-86`, `app/folha/views_retrato.py:154-173`.

O filtro universal continua usando o recorte existente. No universo acrescentado, filtros cadastrais devem consultar os mesmos atributos. Filtros de motivo, responsável e dias retidos somente têm resposta para quem possui a informação do retrato. `app/folha/views_retrato.py:224-251`, `app/folha/views_gestao.py:59-83`.

---

## 4. Custo e desempenho

### Custo da leitura anterior

A página inicial mostra 30 pessoas; os próximos lotes mostram 100. Cada lote reconstrói e ordena o universo completo antes de cortar a página. `app/ponto/views.py:1085,1104-1118,1183,1211-1214`.

| Operação | Custo |
|---|---|
| Carregar mensais | Uma consulta por recorte. `app/ponto/views.py:1163-1179` |
| Cadastro e escalas históricas | Duas consultas principais em lote. `app/ponto/services/fechamento_lista.py:67-83` |
| Vínculos de referência | Duas a três consultas por passagem, com possível segunda passagem para vínculos sem referência inicial. `app/escala/alimentacao.py:346-393` |
| Prontidão | Uma chamada por mensal, com empresa escolhida. Aritmética com minutos materializados. Fallback para grade quando necessário. `app/folha/export.py:1203-1285` |
| Juiz do TXT | Uma chamada por empresa e requisição, sobre todos os mensais da empresa. `app/ponto/services/fechamento_lista.py:85-92` |
| Insumos do juiz | Mensais, catálogo, rubricas, férias, âncoras e configuração. `app/folha/export.py:903-934,1156-1197` |
| Caminhos condicionais por pessoa | Batidas em férias, verificação de conta zerada, jornada prevista, células e HE. `app/folha/export.py:478-533,1032-1153,1352-1495` |
| Pessoa aberta | Um mensal, uma leitura de ausências, uma de justificativas, além da prontidão individual e dos insumos condicionais. `app/ponto/views.py:1016-1031`, `app/folha/export.py:1203-1285` |

A medição histórica de 0,076 s para 570 resumos precede a inclusão de `classificar_export`. Seu custo atual permanece [nao verificado]. `app/ponto/services/fechamento_lista.py:9-17`.

Pelos tamanhos de x_6, percorrer uma vez todos os lotes antigos de cada empresa produz o seguinte volume teórico de trabalho:

| Competência | Resumos construídos | Chamadas de prontidão | Chamadas do juiz |
|---|---:|---:|---:|
| 12/2026 | 3.131 | 3.107 | 10 |
| 11/2026 | 3.386 | 3.362 | 10 |

Fonte: x_6 e fórmula dos lotes em `app/ponto/views.py:1085,1104-1118,1183`.

Em Todas, os volumes correspondentes são 4.263 e 5.288 resumos, com zero chamadas de prontidão e classificação por esse caminho. `app/ponto/services/fechamento_lista.py:85-101`.

### Decisão técnica D-2

A Folha já pagina 50 pessoas. Manter esse tamanho, com ordenação sobre o conjunto antes de paginar. Evitar a segunda construção do mesmo lote dentro da requisição. `app/folha/views_gestao.py:76-83`, `app/ponto/services/fechamento_lista.py:138-143`.

| Estado da tela | Trabalho autorizado |
|---|---|
| Abertura e lista por motivo | Retrato gravado. Contagens leves em lote do mensal e universo, sem juiz de TXT ou prontidão. `app/docs/CORTES.md:2953-2954` |
| Situação inicial | Aprovados, Pendentes, Turno aberto, Sem cálculo e Sem escala por vínculo de referência em lote. `app/ponto/views.py:1185-1206,1238-1239` |
| Colunas abertas | `montar_resumos`, percentual, veredito do TXT e Sem âncora. `app/ponto/services/fechamento_lista.py:85-143` |
| Pessoa aberta | Leitura individual dos campos adicionais. `app/docs/CORTES.md:2955` |

**Sem âncora é o contador pesado.** Ele precisa do veredito e da precedência de `trava_do_grupo`. A pílula aparece depois da leitura das colunas, quando positiva, e nunca em Todas. `app/ponto/views.py:43-55,1196-1201`.

Sem escala tem carregamento em lote, com fallback de referência na janela. Seu custo efetivo inicial é [nao verificado]. Se a prova demonstrar que esse fallback prejudica a abertura, medir também Sem escala no clique, conforme a autorização expressa para contas pesadas. `app/escala/alimentacao.py:346-393`, `app/docs/CORTES.md:2954`.

### Selo existente e prova exigida

- `test_abrir_nao_calcula` e `test_consultas_nao_crescem_por_pessoa` prendem a abertura. `app/folha/tests/test_gestao_folha.py:361-376`.
- O selo de projeção exige trabalho correspondente à página e à pessoa aberta, inclusive com 5.000 pessoas. `app/folha/tests/test_gestao_folha.py:760-823`.
- `test_A2_R9_sql_e_tempo_por_estado` fixa a leitura de quatro campos e as consultas mensais por estado. A emenda de x_4 requer atualizar esse contrato somente para as novas leituras autorizadas. Devem permanecer as provas de custo independente de N e ausência de cálculo pesado na abertura. `app/folha/tests/test_gestao_folha.py:1002-1076`.
- O selo geral de desempenho da tela anterior fixa 24 consultas. O tempo é informativo nesse teste. `app/core/tests/test_selo_performance.py:162-171,351-372,435-437`.

O tempo antes e depois desta obra está [nao verificado]. O selo SQL é necessário, e a medida real de abertura continua sendo condição do Pronto. `app/docs/CORTES.md:2963`.

---

## 5. Aprovar e reabrir

### Portas vigentes

| Aspecto | Aprovar | Reabrir |
|---|---|---|
| Rota | `ponto:aprovar_colaborador` | `ponto:reabrir_colaborador` |
| Referência | `app/ponto/urls.py:34` | `app/ponto/urls.py:35` |
| Permissão | Login, POST e `editar_folha` | Login, POST e `editar_folha` |
| Guarda | `app/ponto/views.py:1488-1493` | `app/ponto/views.py:1461-1468` |
| Identidade do ato | PK do mensal e competência dessa linha | PK do mensal e competência dessa linha |
| Condição | Mensal lido disponível, sem turno aberto e sem âncora impeditiva, pelo juiz | Status atual aprovado |
| Referência | `app/ponto/views.py:1498-1544` | `app/ponto/views.py:1469-1485` |
| Conta vazia | Dispensada na aprovação individual | Sem condição correspondente |
| Trilha | Status, aprovado_por e aprovado_em | Limpeza do carimbo e auditoria `reabrir_fech_colab` |
| Referência | `app/ponto/services/fechamento.py:1658-1686` | `app/ponto/services/fechamento.py:1694-1700`, `app/ponto/views.py:1480-1482` |
| Resposta | Mensagem de sucesso ou motivo de recusa | Mensagem de sucesso ou mensal não aprovado |
| Referência | `app/ponto/views.py:1513,1541-1544` | `app/ponto/views.py:1476-1485` |

A reabertura não ganhou motivo obrigatório nem trilha integral anterior/posterior. Permanecem O24 e O39, expressamente excluídas desta fatia. `app/docs/CORTES.md:2949`.

### Tranca e guarda

A tranca é uma condição de apresentação na tela anterior. A porta individual de reabrir retirou expressamente a recusa por tranca no corte O44. A aprovação individual também não consulta a tranca. `app/ponto/views.py:1472-1475,1489-1544`.

Aplicar a condição visual por empresa da pessoa, usando `periodo_trancado`. Isso evita a falha antiga de contexto ausente em Todas e nos lotes posteriores. `app/ponto/services/fechamento.py:1848-1855`, `app/ponto/views.py:1111-1118,1154`.

Para a correção 2 de x_4, usar `empresas_com_competencia_guardada`. A função já combina a existência da guarda e a exportação vigente. Mostrar situação e retirar a oferta dos dois atos nas empresas protegidas. `app/ponto/services/fechamento.py:1951-1962`.

**DECIDIDO PELA LEI DINHEIRO 2:** a distinção entre competência entregue e competência guardada permanece. A guarda de apresentação determinada por x_4 preserva a competência de

[truncado em 20000 de 64776 caracteres]

_7677 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
