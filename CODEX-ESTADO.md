# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 18:20** · publicado em **13/12/2026 18:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 18:20 · sessao fc97ed857644 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: medir colaboradores distintos e conferir o exportado antes de abrir obra | onde: app/chamados/services/fio.py:1480

**Leitura da cópia indicada.** O diretório tem o nome do hash pedido. A identidade do commit ficou [nao verificado], pois a cópia veio sem metadados Git. A análise foi só leitura. Os REDs abaixo são casos propostos e a execução deles ficou [nao verificado]. [nao verificado]

**O que bloqueia.** Seis itens ficam sem autorização para virar obra nesta triagem. Para cada um, o número decisivo é o de **colaboradores distintos com o efeito específico**, acompanhado de dias do turno distintos e do valor errado já exportado. Abaixo de dez, com erro exportado igual a zero, fica cadastro, aviso ou lista, conforme a regra do pedido. Os anexos deixam esses dois números [nao verificado] para os oito itens. A conferência de dinheiro precisa ligar a pessoa, a competência e a rubrica à versão do TXT que saiu e confrontá-la com a regra. Diferença estrutural ou mudança em recálculo, por si só, não comprova pagamento errado. A L-113 alterou o alcance da L-092 e preservou a versão anterior do TXT e a trilha. Nesta leitura, a conferência proposta é sem gravação. `app/folha/export.py:668`, `app/folha/haiku_export.py:59`, `app/folha/haiku_export.py:88`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:160-161`

### 1. E1-RECUSAS-SEM-CONTADOR

**FECHA SEM OBRA para a falta de contador geral.** O backlog descreve a 15c. Hoje, a porta da pergunta datada recusa com os motivos `origem_inexistente`, `origem_de_outro_colaborador` e `origem_sem_dia_do_turno`. As três causas entram no total `SEM_DIA_NA_SAIDA` do dry. O operador vê o total agregado e a linha separada `PERGUNTA_SOBRE_RETRATADA`. A causa individual aparece na recusa da porta. Contador separado por motivo, vigia de tentativas recusadas e mensagem efetivamente mostrada ao DP ou ao colaborador em cada rota ficam [nao verificado]. `app/docs/BACKLOG.md:941`, `app/chamados/models.py:3404-3420`, `app/chamados/services/fio.py:1480-1511`, `app/chamados/services/fio.py:2003-2046`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:580-598`

**Medida e menor diff.** Rodar o dry existente e, sobre os PKs de `sem_dia_na_saida()`, chamar `dia_do_turno_da_linha()` e agrupar as exceções pelo `motivo` real. Contar colaboradores e pares colaborador/dia por motivo. Para uma linha sem dia pelo juiz, manter um grupo `sem dia`; a data gravada pode aparecer como referência do acervo. Isso mede linhas persistidas. Frequência de tentativas recusadas e efeito no exportado ficam [nao verificado]. Se a lista precisar do detalhe, basta o resumo do próprio dry. Validação de cadastro só cabe onde a lista demonstrar erro de origem corrigível pela porta que o produziu. `app/chamados/services/fio.py:1493-1511`, `app/chamados/services/fio.py:2022-2046`, `app/chamados/services/fio.py:2152-2163`, `CLAUDE.md:11-16`, `CLAUDE.md:29-38`

**Lei e casos do detalhe por motivo.** O aval da retratada exigiu seu contador. A volta 15e ampliou o contrato para saída sem dia com contador. Para detalhá-lo, os leitores diretos são o dry e a triagem da migração, e a fonte continua sendo a recusa de `fio.py`. Alteração eventual em `fio.py` e na impressão do dry. REDs e mutantes, respectivamente: origem ausente → uma `origem_inexistente`, mutar para causa genérica; origem de outra pessoa → uma `origem_de_outro_colaborador`, retirar a comparação de dono; origem própria e apurável cujo juiz devolve `None` → uma `origem_sem_dia_do_turno`, retirar a contagem desse ramo. A retratada continua no total geral e na sua linha específica, com uma ocorrência em cada universo. `app/docs/PROMPTS.md:1986`, `app/docs/PROMPTS.md:1989-1990`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:428-437`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:580-598`, `app/chamados/tests/test_e1_v15c.py:133-147`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:409`

### 2. E1-DUPLICATA-SOBRE-RETRATADA

**TEXTO/AVISO, como lista de acervo.** A retratada sai do fecho do fato. Por isso, duas linhas da mesma chave podem aparecer na busca inicial e desaparecer quando `grupos_de_colisao()` exige um fecho com duas linhas. Há uma diferença importante: a guarda da migration 0053 agrupa pela chave `(batida_origem_id, motivo)` no horizonte e pode recusar a instalação do índice por um grupo que o dry deixa de mostrar. Com a constraint instalada, duas linhas elegíveis à mesma chave dentro do horizonte ficam impedidas pelo banco. Ainda pode haver acervo dos dois lados do horizonte. Estado da migration em produção [nao verificado]. `app/docs/BACKLOG.md:942`, `app/chamados/services/fio.py:2257-2271`, `app/chamados/services/fio.py:2470-2474`, `app/chamados/services/fio.py:2494-2508`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:31-66`

**O segundo achado procede em código.** `admin_decidiu_sem_ato()` seleciona pelo estado legado, pelo horizonte e pela ausência de decisão. O apply repete a seleção sob trava e pode gravar `SILENCIO` para uma pergunta sobre retratada. É uma linha nova no histórico da decisão. O efeito na tela de DP ou do colaborador fica [nao verificado]. O operador, no dry, tem o total de retratadas e a seleção de `sem_ato`, sem o cruzamento dos dois. O aval exclui a retratada como fato e proíbe gerar ou reatar pergunta sobre ela. O destino do mérito entre duas linhas históricas e a autorização para reconstruir esse `SILENCIO` ficam [nao verificado]. Exemplo da lacuna: uma das duas linhas tem resposta histórica e a outra tem carimbo legado sem ato. `app/chamados/management/commands/backfill_decisoes_pergunta.py:121-135`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:328-365`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:519-522`, `app/docs/PROMPTS.md:1986`, `app/docs/PROMPTS.md:1973-1975`

**Sonda, censo e diff.** Cruzar `perguntas_sobre_batida_retratada().pks` com `admin_decidiu_sem_ato()` e, em separado, agrupar as retratadas pela chave real do índice. Exibir grupos pré-horizonte, mistos e elegíveis à 0053, com pessoas e dias distintos em cada ramo e na união. Dinheiro errado exportado [nao verificado]. Leitores diretos: `universo_do_grupo`, `grupos_de_colisao`, backfill, dedup e guarda 0053. Escritores atuais: apply do backfill, via `DecisaoPergunta.registrar` e `retratar_para_canonica`. Menor diff para a lista: `backfill_decisoes_pergunta.py` e seu teste, com predicado compartilhado em `fio.py` se houver segundo leitor. RED: duas linhas da mesma retratada, uma de cada lado do horizonte, → um grupo no aviso e zero eleição pelo fecho. Mutante: usar o fecho para montar o aviso. RED do cruzamento: retratada elegível a `sem_ato` → aparece na lista antes do apply. Mutante: retirar a interseção. A escrita histórica só entra em eventual obra com decisão sobre o mérito. `app/chamados/services/fio.py:2401-2436`, `app/chamados/services/fio.py:2447-2512`, `app/chamados/management/commands/dedup_perguntas_fato.py:59`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:335-365`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:36-46`

### 3. RETRATADA-CONVERSA-E-REABRIR

**TEXTO/AVISO enquanto se mede. O corte segue parcial.** Na emissão, a última batida é consultada pelo juiz do turno quando falta a data. Sem dia, pergunta de hora é pulada e fica no log. Se a execução alcança o ramo sem dia de outro tipo, abre conversa sem transportar a origem consultada. Portanto, esse ramo perde a distinção entre conversa legítima e uma tentativa que partiu de episódio retratado. Conversa legítima, como a de âncora de ciclo, grava dia civil. Na correção, uma pergunta respondida sem carimbo passa pelo critério de corrigibilidade mesmo com origem retratada. Se enviada ao escritor, o lote pode guardar a foto da resposta e zerar resposta, validação e carimbo. A via terminal `motivo_retratado` protege a própria linha da pergunta. A retratação da batida de origem é uma condição diferente. O colaborador pode pedir correção no HTML e no app, e a supervisão vê a contagem anunciada no modal. Ocorrências reais por rota [nao verificado]. `app/chamados/services/disputa_emissao.py:394-462`, `app/chamados/services/disputa_emissao.py:1414-1423`, `app/chamados/models.py:2910`, `app/chamados/models.py:3331-3339`, `app/chamados/models.py:3908-3947`, `app/chamados/juizes.py:1712-1716`, `app/chamados/juizes.py:1980-1985`, `app/chamados/views.py:1338`, `app/api/views.py:2673`, `app/templates/chamados/partials/modal_fio.html:405-411`

**Sonda e menor diff.** Testar `gerar_perguntas_disputa()` nos contextos de emissão com origem conhecida, interceptando a abertura antes de escrever. No acervo, cruzar o contador da retratada com a saída de `perguntas_corrigiveis()` e com os alvos das chamadas diretas de `reabrir_para_correcao()`. Contar a união de pessoas cujo nascimento ou correção indevidos seriam recusados e separar dias do turno, referências gravadas e tentativas sem dia. A taxa de conversas antigas atribuíveis à retratada e dinheiro errado exportado ficam [nao verificado]. O menor diff de obra, se a medida habilitar, conserva a origem no chamador até a decisão e usa a mesma recusa tipada na seleção e no escritor de correção sob trava, antes da foto, do update e do evento. A exclusão deve aparecer na contagem já usada pela tela. `app/docs/PROMPTS.md:1986`, `app/docs/RELATO-ARQUIVO.md:47359`, `app/chamados/models.py:4239-4254`, `app/chamados/services/fio.py:2114-2128`, `app/chamados/services/disputa_emissao.py:1696-1751`

**Censo e REDs.** Nascimentos de conversa entram pela emissão, pela âncora e pela ação administrativa, todos em `PerguntaDisputa.abrir_conversa`. A seleção da correção tem como leitores a tag do modal, a supervisão sob trava e a porta do colaborador. O escritor também recebe validação, materialização e o comando de cura do limbo. Alterar `app/chamados/services/disputa_emissao.py`, `app/chamados/juizes.py` e testes dessas portas. RED de emissão: episódio R do mesmo colaborador com caminho que iria virar conversa → recusa `batida_retratada`, zero pergunta. Mutante: descartar o episódio antes da decisão. RED de correção: R respondida sem carimbo ao lado de K legítima → tela anuncia uma, POST direto de R grava zero ato e zero update, K volta a pendente. Mutantes: retirar o filtro da seleção e retirar, em outro ensaio, a guarda do escritor. A tela de marc ação retratada é uma raia adjacente. O diff proposto usa as portas da pergunta e a contagem existente do modal. `app/chamados/services/disputa_emissao.py:449`, `app/chamados/services/disputa_emissao.py:1416`, `app/chamados/services/acoes_disputa.py:105-117`, `app/chamados/services/acoes_disputa.py:272`, `app/chamados/templatetags/chamados_tags.py:247-248`, `app/chamados/models.py:2690-2729`, `app/chamados/views.py:1426-1434`, `app/chamados/services/validacao.py:1033`, `app/chamados/services/materializacao.py:1383`, `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`, `app/docs/BACKLOG.md:2268`

### 4. JUSTIFICATIVA-ADMIN-FORA-DA-PORTA

**TEXTO/AVISO ao operador enquanto se mede.** O Django Admin registra `JustificativaAdmin` editável. Ali é possível gravar `aprovada` fora das rotas que atribuem autor e instante, invalidam o fechamento e tentam encerrar a cobrança de origem. O DP tem esses efeitos na aprovação individual, no lote de aprovação e na materialização de saída. O fechamento lê a justificativa aprovada, e a origem pode seguir cobrando se a gravação veio do admin. A trilha da porta e o aviso ao colaborador estão no fluxo de DP. A existência e o conteúdo de entradas do log próprio do Django Admin em produção ficam [nao verificado]. O aval é aprovação e encerramento no mesmo atomic, com as guardas da origem. `app/ponto/admin.py:18-22`, `app/ponto/services/justificativa.py:37-68`, `app/ponto/services/justificativa.py:225-273`, `app/ponto/services/justificativa.py:528-558`, `app/ponto/views.py:1873-1916`, `app/ponto/services/fechamento.py:871-881`, `app/docs/PROMPTS.md:1616`, `CLAUDE.md:26-28`

**Medida e menor diff.** Buscar mudanças de status atribuíveis ao admin e cruzar com a trilha de aprovação e com a origem viva. Interceptar a escrita de `encerrar_chamado_de_origem()` para separar os casos que a porta fecharia das retenções por irmã ou outra justificativa. Contar pessoas e dias por competência. O número de mudanças atribuíveis ao admin e o dinheiro errado exportado ficam [nao verificado]. Lista provisória para o DP tratar pela porta existente. Se a medida habilitar obra, o menor diff é aplicar o `SoLeitura` já usado em `AusenciaAdmin`, com teste no admin. `app/ponto/services/justificativa.py:37-68`, `app/chamados/reconciliador.py:442-466`, `app/core/models.py:285`, `app/core/admin.py:53-74`, `app/ponto/admin.py:37-45`, `app/docs/BACKLOG.md:952`

**Censo e RED.** A aprovação vem pelo individual e pela célula, pelo lote, pela materialização e pelo admin genérico. Os escritores vizinhos são os cadastros do pedido web/API, a rejeição individual, a rejeição em lote e a rejeição automática. Leitores da classe afetada: lista do DP, fechamento e encerramento da origem. Alteração em `app/ponto/admin.py` e no selo `app/core/tests/test_admin_so_leitura.py`. RED: operador autorizado a ver uma justificativa pendente consegue consultá-la, e uma tentativa de gravar `aprovada` pelo admin fica recusada sem mudar estado. A aprovação pela porta do DP invalida o fechamento e tenta fechar a origem no mesmo ato. Mutante: remover `SoLeitura` da classe. Há vizinhança direta com **DP-LOTE-SEM-TRAVA** em `ponto/views.py`. O diff proposto fica no admin. **LOST-UPDATE-AUSENCIA** é precedente de porta e trilha, em outro escritor. `app/ponto/views.py:1715`, `app/ponto/views.py:1783`, `app/ponto/views.py:1842-1916`, `app/ponto/views.py:1938-1954`, `app/ponto/views.py:1990-2007`, `app/api/views.py:1960`, `app/ponto/services/veredito_celula.py:319-345`, `app/ponto/services/justificativa.py:317`, `app/ponto/services/justificativa.py:476`, `app/core/tests/test_admin_so_leitura.py:65-112`, `app/docs/BACKLOG.md:2488`, `app/docs/BACKLOG.md:2665`

### 5. REATAR-ESCREVE-EM-DIA-TRANCADO

**TEXTO/AVISO enquanto se mede. A reata ainda tem caminhos de escrita.** A batida e a emissão chamam a mesma porta. O filtro de órfãs admite a pergunta trancada. A cerca da O261(C) tira a pergunta do HIST novo pelo juiz, mas deixa o HIST legado por igualdade. Com candidato único, pode costurar e chamar o resolver. No `c1`, C6 devolve falso pela própria tranca, o que deixa a pergunta sem resposta passar à tentativa de carimbo `sem_turno_aberto`. Há também a costura direta em candidato vivo. A cerca do HIST verifica competência **entregue**, uma condição diferente da tranca viva. O colaborador já perde a pergunta viva pela leitura do C6 e pode perder a volta esperada ao destrancar se ficar um carimbo. A L-051 preserva a história, e o corte posterior fez o silêncio reversível por leitura de `dia_da_pergunta_trancado`. O toque humano é consultado pelo próprio juiz. `app/ponto/signals.py:242`, `app/chamados/services/disputa_emissao.py:469-475`, `app/chamados/reconciliador.py:1842-1863`, `app/chamados/reconciliador.py:1947-1979`, `app/chamados/reconciliador.py:2002-2028`, `app/chamados/reconciliador.py:403-418`, `app/chamados/services/fio.py:1704-1726`, `app/chamados/juizes.py:1110-1147`, `app/chamados/juizes.py:1621-1627`, `app/docs/LEIS.md:94`, `app/docs/CORTES.md:379`, `app/docs/CORTES.md:523`

**Medida, diff e REDs.** Passar as candidatas reais de `perguntas_orfas_reatavies()` por `reatar_pergunta_orfa()` com interceptação de carimbo, costura, emissão e fecho. Contar somente quem chegaria a uma escrita com a tranca viva no dia da pergunta ou do destino, por ramo e na união. Quantidade atual e erro no exportado [nao verificado]. A primeira fronteira de cura é `app/chamados/reconciliador.py`, usando o juiz já registrado antes de liberar a escrita em cada destino efetivo, e o teste existente da O261(C). Leitores são emissão e reconciliação da batida. Escritores alcançados são `carimbar`/fecho no `c1`, `reapontar_resolvedora` e resolver no HIST, `reemitir_chamado_do_dia` no `c2` e `reapontar_resolvedora` no ramo direto. As alças próximas citadas em x2 precisam entrar no censo da classe antes de alargar o diff. `app/chamados/reconciliador.py:403-418`, `app/chamados/reconciliador.py:951`, `app/chamados/reconciliador.py:1760`, `app/chamados/reconciliador.py:1883`, `app/chamados/reconciliador.py:1976-2028`, `app/chamados/services/disputa_emissao.py:474`, `app/docs/RELATO-ARQUIVO.md:45935`

- Órfã `orfao_14h`, muda, dia trancado e sem turno aberto → zero carimbo e zero fecho. Mutante: liberar o `c1` na tranca. `app/chamados/reconciliador.py:335-376`, `app/chamados/reconciliador.py:403-418`
- Órfã com um chamado histórico que casa por igualdade, inclusive sem data própria mas com destino trancado → zero costura e zero resolução. Mutante: deixar o HIST legado fora da guarda. Os R8/R9 atuais cobrem o alcance novo com intervalo. `app/chamados/reconciliador.py:1949-1967`, `app/chamados/reconciliador.py:2002-2017`, `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:258-282`
- Destino vivo de dia trancado → zero costura direta. Mesmo caso com a tranca levantada pelo juiz → volta ao fluxo ordinário. Mutante: aplicar a guarda só depois da derivação que já encontrou o destino vivo. `app/chamados/reconciliador.py:1913-1915`, `app/chamados/reconciliador.py:2023-2028`, `app/chamados/juizes.py:1110-1117`

### 6. TRAVA-COLAB-X-DISPUTA

**FECHA SEM OBRA para a inversão nominal do backlog.** O aval de outubro registrou `Disputa → Colaborador` naquele HEAD e mandou reproduzir a hipótese. A ordem vigente na cópia é `Colaborador → Disputa → Chamado → Pergunta`. A retratação adquire o universo do colaborador antes da transição e do signal. O signal pode chegar ao cartório, e há uma postergação explícita para lavras que exigem a trava da entrega. `ChamadoColaborador.abrir`, o repasse dos órfãos e a declaração de texto passam pela catraca com Colaborador primeiro. A composição descrita em x1 perdeu o lado inverso. Isso responde à hipótese por leitura do código. Execução concorrente e incidentes reais percebidos pelo operador, DP ou colaborador [nao verificado]. `app/docs/BACKLOG.md:948`, `app/docs/PROMPTS.md:1604`, `app/docs/PROMPTS.md:1971`, `app/chamados/models.py:969-973`, `app/chamados/models.py:3150-3228`, `app/chamados/reconciliador.py:571-599`, `app/chamados/signals.py:222-230`, `app/ponto/services/cartorio.py:2421-2447`, `app/chamados/services/disputa_emissao.py:1012-1038`, `app/chamados/services/declaracao_texto.py:290-304`

**Prova que faltaria para reabrir.** Em banco de teste, instrumentar a catraca e executar a retratação no atomic externo em paralelo com repasse ou declaração para o mesmo colaborador. A ordem esperada é a mesma nos dois lados. Mutante do selo: adquirir Disputa antes de Colaborador no repasse. Para impacto, contar transações da composição de fato abortadas e os colaboradores e dias distintos ligados a elas. Sem banco nem log, esse número e erro exportado ficam [nao verificado]. Cadastro e rótulo não ordenam locks. O diff é zero para a hipótese nominal. O repasse tem chamador em `detectar_ausencias`; a hipótese examinada usa as travas de chamados e disputas, em vez dos escritores de ausência da raia LOST. `app/chamados/tests/test_e1_v7_catracas.py:387`, `app/chamados/services/disputa_emissao.py:1012-1038`, `app/ponto/management/commands/detectar_ausencias.py:816-828`, `app/docs/BACKLOG.md:2665`

### 7. C6-TETO-MARCO-PENDENTE

**TEXTO/AVISO enquanto se mede e se fecha o resultado esperado.** O cartório grava `pendente=True, acesa=None`. C6 já protege a pergunta contra absolvição por veredito provisório sem luz confirmada. Ainda devolve `True` direto quando o veredito do dia acusa. Em pausa, a leitura booleana também deixa `None` e `False` com o mesmo efeito no `all()`. Isso prova a

[truncado em 20000 de 27987 caracteres]

## 13/12 18:20 · sessao 62e3e76b4588 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar as falhas de lançamento com upload e de contagem do cron, depois rodar os REDs | onde: app/ponto/services/ausencia.py:702

## BLOQUEIO

1. **O lançamento aprovado ainda pode desfazer a linha e deixar o arquivo novo.** A c7 colocou o SELECT de `_insumo_da_folha` no `atomic` do `save`, mas `_acordar_projecao` ainda consulta o teto quando o insumo que entrou na folha tem `data_fim=None`. Se essa consulta falhar, `_lancar_ausencia` ainda não devolveu a linha. O `atomic` externo desfaz o INSERT e a limpeza encontra `linha=None`. O painel produz esse caso com lançamento aprovado, upload e um dia. No INSS, a limpeza da view também depende de `criar_ausencia` já ter retornado. A consulta já podia falhar na main, onde o lançamento comum em autocommit já teria confirmado a linha. **A obra criou a combinação de linha desfeita e arquivo órfão.** O teste da c8 falha em outro SELECT. Incidência [nao verificado]. `app/ponto/services/ausencia.py:180`, `app/ponto/services/ausencia.py:228`, `app/ponto/services/ausencia.py:427`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:664`, `app/ponto/services/ausencia.py:702`, `app/ponto/models.py:915`, `app/ponto/views.py:2631`, `app/ponto/views.py:2655`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`.
2. **O cron pode perder a transição e ainda contá-la como vencida.** As consultas de Pauta aberta e de autor rodam depois da mudança de estado, dentro do `atomic` do item e fora do savepoint de `escrever`. Um erro SQL que aborte a transação é capturado em `_pauta_de_vencido`, que devolve `False`. Se o encerramento da transação resultar em rollback silencioso, o laço soma `fila=1`, `vencidos=1`, `pautas=0` apesar de a ausência continuar em `aguardando_documento`. Uma falha no próprio `escrever` tem savepoint e pode deixar a transição confirmada com `pautas=0`. A main já aceitava transição sem Pauta em caso de falha na Pauta, mas a transição já estava confirmada antes dessas consultas. **A obra criou a possibilidade de contar uma transição desfeita no cron de produção.** Resultado executado e incidência [nao verificado]. `app/ponto/services/ausencia.py:1316`, `app/ponto/services/ausencia.py:1350`, `app/ponto/services/ausencia.py:1396`, `app/ponto/services/ausencia.py:1422`, `app/pautas/services.py:175`, `app/config/crons.py:766`.

A cópia contém o código e os testes finais, mas veio sem metadados Git. A comparação com a main e a c6 usa o material colado. O texto recebido termina no meio do laudo da c6, antes das linhas raspadas de produção, do laudo separado da escalada e de `x_mutantes.txt`/`x_red.txt`. Identidade Git, ocorrências em produção, resultados do recorte final e resultado nominal dos mutantes [nao verificado]. [nao verificado]

## 1. Decisões D1–D9 da c7

| Decisão | Veredito |
|---|---|
| D1 | **Cumprida.** `order_by('pk')`, transação única e rollback do dry. O teste observa os dois FOR UPDATE em dias já vivos. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:98`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`. |
| D2 | **Cumprida na fronteira pedida.** O commit da própria porta limpa criada ou reaberta, e a viva devolvida fica fora. Os dois testes distinguem essas saídas. `app/ponto/services/ausencia.py:440`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:487`, `app/ponto/services/ausencia.py:1488`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`. |
| D3 | **Mudança literal cumprida, garantia incompleta.** O SELECT pedido está com o `save`. O evento e o acordador seguem na cauda, inclusive em férias. A premissa sobre o acordador falha no SELECT do teto. O selo estrutural já tinha mudado contra a main para reconhecer `_lancar_ausencia`. `app/ponto/services/ausencia.py:185`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:690`, `app/ponto/services/ausencia.py:702`, `app/ponto/services/ausencia.py:1549`, `app/ponto/tests/test_lote7_selo_escritor_acorda.py:303`. |
| D4 | **Cumprida.** A releitura compara só `colaborador_id`. Se a nova Empresa estiver fora das travas, o cartório permite a lavra ordinária e adia após o commit a que exige a entrega. O teste c3 distingue os dois campos e o c7 exige dois vencidos. `app/ponto/services/ausencia.py:95`, `app/ponto/services/cartorio.py:2426`, `app/ponto/services/cartorio.py:2445`, `app/ponto/services/cartorio.py:2495`, `app/ponto/tests/test_lost_update_ausencia_c3.py:76`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`. |
| D5 | **Cumprida.** Gate e foto usam a peça local. O teste recusa o clique na irmã e aprova o grupo pela raiz. O dublê perdeu o campo da referência. `app/ponto/services/ausencia.py:856`, `app/ponto/services/ausencia.py:873`, `app/ponto/services/ausencia.py:1190`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1785`. |
| D6 | **Cumprida no predicado.** Status e prazo governam a fila, férias ficam fora e a peça local não exclui. C5 conserva a corrida do prazo. A falha de Pauta do bloqueio 2 fica fora dessa prova. `app/ponto/services/ausencia.py:1334`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`, `app/ponto/tests/test_lost_update_ausencia_c5.py:356`. |
| D7 | **Cumprida por leitura.** Os seis casos estão no arquivo da c7, com relógio fixo, ganchos de SQL e sem função criada em laço capturando variável. Ruff desta cópia [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:25`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`. |
| D8 | **Entregue no anexo.** Os sete patches e os testes esperados estão na entrega colada. Aplicabilidade nesta cópia e mortes observadas [nao verificado]. Os alvos de teste estão em `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D9 | **Inventário entregue, com uma correção.** A view da main já substituía tipo vazio pelo tipo da foto. A obra deslocou o fallback para a linha travada. A entrega também registra que o acordador pode consultar o teto, consequência examinada no bloqueio 1. `app/ponto/views.py:3044`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/ausencia.py:228`. |

## 2. Quem escreve e quem lê

| Campos | Escritores e leitores de produção |
|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Lançamento e edição escrevem as entradas. `Ausencia.save` deriva fim, dias e minutos. Transição e curador persistem os derivados. Leem sobreposição, precedência, folha, cartório e H06. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:759`, `app/ponto/services/ausencia.py:1114`, `app/ponto/services/ausencia.py:1915`, `app/ponto/models.py:881`, `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:430`, `app/folha/export.py:70`, `app/ponto/signals.py:142`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:144`. |
| `status`, `prazo_documento` | Lançamento inicializa. Transição escreve o estado e limpa prazo. Rejulgamento e reabertura repõem prazo. Anexo, DP e cron delegam à transição. Férias têm escritor próprio de `status`. Leem cron, painel, app, folha e consumidor de chamados. `app/ponto/services/ausencia.py:580`, `app/ponto/services/ausencia.py:802`, `app/ponto/services/ausencia.py:1103`, `app/ponto/services/ausencia.py:1156`, `app/ponto/services/ausencia.py:1334`, `app/ponto/services/ausencia.py:1482`, `app/ponto/services/ausencia.py:1655`, `app/ponto/views.py:2845`, `app/api/views.py:3066`, `app/folha/export.py:87`, `app/ponto/signals.py:277`. |
| `documento`, `descricao` | Lançamento, anexo e reabertura gravam a peça. Lançamento, edição, decisão e reabertura gravam o texto. Leem gate, download, reenvio, lote de atestados, cartas de troca e backfill de férias. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:764`, `app/ponto/services/ausencia.py:873`, `app/ponto/services/ausencia.py:1151`, `app/ponto/services/ausencia.py:1232`, `app/ponto/services/ausencia.py:1475`, `app/ponto/services/ausencia.py:1674`, `app/ponto/views.py:2206`, `app/api/views.py:1807`, `app/ponto/services/atestados_lote.py:46`, `app/ponto/portas/celula.py:801`. |
| `aprovado_por`, `aprovada_em`, `hora_ini`, `hora_fim`, `atualizado_em` | Lançamento aprovado e decisão põem os carimbos. O modelo deriva a data faltante. Aprovação com período e correção do período gravam as horas. Edição, curador, período e rejeição de férias incluem `atualizado_em`. Leem cartão, cobertura parcial, cartório e reversão H06. `app/ponto/services/ausencia.py:594`, `app/ponto/services/ausencia.py:763`, `app/ponto/services/ausencia.py:1174`, `app/ponto/services/ausencia.py:1226`, `app/ponto/services/ausencia.py:1657`, `app/ponto/services/ausencia.py:1915`, `app/ponto/models.py:827`, `app/ponto/models.py:881`, `app/ponto/services/dia_decidido.py:555`, `app/ponto/turnos.py:2731`, `app/ponto/services/cartorio.py:383`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:154`. |
| `colaborador`, `registrado_por`, `chamado_origem`, `agendamento_ferias`, `hora_extra_100`, `criado_em`, `documento_referencia` | INSERT grava identidade, autor, origens e opção de HE. O modelo carimba criação. Backfill/reversão gravam a FK de férias. A referência documental é lida por download e grupos, e tem `SET_NULL` na exclusão da raiz. Escritor atual de negócio da referência [nao verificado]. Dono é lido no escopo e na trava, autor no gate, chamado na origem do ato, agendamento no espelho e criação na ordenação da API. Leitor de `Ausencia.hora_extra_100` [nao verificado]. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:599`, `app/ponto/services/ausencia.py:1759`, `app/ponto/services/ausencia.py:1868`, `app/ponto/models.py:789`, `app/ponto/models.py:804`, `app/ponto/models.py:826`, `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:885`, `app/ponto/views.py:2206`, `app/api/views.py:1817`, `app/core/juizes.py:509`. |

**FILA — composição pela foto, herdada e com produtor.** Os dois saves integrais saíram e `mudar_estado` relê. Rejeição em lote e cancelamento individual/em lote ainda montam `descricao` com o texto anterior à trava. Se Corrigir gravar uma descrição nesse intervalo, `decidir` pode sobrescrevê-la com o texto composto pela view. O antes da auditoria de cancelamento também vem da foto. A preservação de CID na árvore F3 [nao verificado]. `app/ponto/services/ausencia.py:769`, `app/ponto/services/ausencia.py:1092`, `app/ponto/services/ausencia.py:1232`, `app/ponto/services/ausencia.py:1915`, `app/ponto/views.py:2494`, `app/ponto/views.py:2530`, `app/ponto/views.py:2978`, `app/docs/BACKLOG.md:2658`.

## 3. Pares de trava e duração

| Caminhos que se cruzam | Comparação |
|---|---|
| Lançamento ou ato genérico × INSS, Resolver ou lançamento concorrente | A porta genérica toma Empresa → Colaborador → Ausência ou chave do INSERT. O caminho inverso da main era Ausência/chave → signal → Empresa → Colaborador. A obra fecha essa volta entre produtores genéricos antes da consulta de conflito. INSS e Resolver já entram com Colaborador, e a lavra que exige Empresa é adiada. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:437`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:1055`, `app/ponto/services/cartorio.py:2422`, `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`. |
| Abandono × regularização externa de um fio com vários donos | A c6 podia tomar os mesmos Colaboradores em sequência inversa, inclusive em dias já vivos que na main retornavam antes da lavra. Hoje o abandono percorre PK crescente e a regularização toma o conjunto em PK crescente antes de Disputa e Chamado. A inversão específica fechou. `app/ponto/management/commands/marcar_abandono_provisorio.py:35`, `app/ponto/services/ausencia.py:558`, `app/api/views.py:2964`, `app/chamados/services/regularizacao_ext.py:104`, `app/chamados/models.py:3180`. |
| Plantio × ato genérico com lavra síncrona | Plantio toma Colaborador → Disputa → Chamado → Pergunta → Ausência. No sentido inverso, o save da ausência pode chegar a Disputa/Chamado pela lavra. O Colaborador comum serializa os dois caminhos. A main já tinha essas chamadas e também podia entrar pela Ausência sem a trava inicial do dono. Ciclo que feche por vínculos entre donos diferentes [nao verificado]. `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:2338`, `app/chamados/services/materializacao.py:2463`, `app/chamados/models.py:3201`, `app/ponto/services/cartorio.py:1090`, `app/ponto/services/cartorio.py:1128`, `app/ponto/signals.py:299`. |
| Troca de plantão × ato genérico | A troca toma as Ausências e depois os Colaboradores. INSS/Resolver já ofereciam a volta na main pela reabertura. Corrigir, Anexar e outros atos ampliam o lado Colaborador → Ausência. **FILA.** Chamador de produção da troca [nao verificado]. `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:812`, `app/ponto/services/ausencia.py:729`, `app/ponto/services/ausencia.py:1145`, `app/ponto/views.py:2628`. |
| Férias × portas de Empresa/Colaborador/Ausência | Cancelar ou remarcar toma Agendamento → Período → Ausência e o signal pode pedir Empresa e Colaborador. Agendamento novo começa pelo Período. O backfill trava Agendamentos com o Período no join e depois Ausências. São caminhos herdados. A porta genérica recusa a derivada antes da trava, e a consulta de conflito é leitura. A volta que feche ciclo sobre o mesmo Agendamento, Período ou espelho [nao verificado]. `app/ferias/services.py:575`, `app/ferias/services.py:636`, `app/ferias/services.py:691`, `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:1644`, `app/ponto/services/ausencia.py:1835`, `app/ponto/turnos.py:2950`. |

**Quem já entra em transação.** INSS entra com Colaborador, assim como Resolver. O plantio pode entrar com Colaborador, Disputa, Chamado e Pergunta. A resposta simples materializa depois do seu `atomic` local, embora uma transação do chamador possa sobreviver. O backfill do fio toma Empresas antes dos donos. A regularização de turno entra após a Justificativa, cujo signal pode já ter tomado Empresa/Colaborador. O abandono entra pelo `atomic` do comando e acumula travas. Férias entram pelo agendamento ou período quando a origem os detém e passam pelo ramo que pula as travas genéricas. `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:2463`, `app/chamados/services/disputa_emissao.py:1520`, `app/chamados/services/disputa_emissao.py:1632`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/ponto/services/regularizacao.py:87`, `app/ponto/signals.py:188`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/ausencia.py:437`.

**Por quanto tempo.** A batida comum não cria ausência. Sua lavra síncrona e o recálculo pós-commit podem esperar a mesma Empresa. No app, PWA, painel comum e copiloto, Empresa fica presa desde antes do conflito até o commit ou rollback da porta. O anexo do reenvio pode tomar Empresa de novo em outro ato. Na aprovação/rejeição individual de intervalo, a trava dura até o fim do grupo. Nos lotes HTTP, até o fim de cada item. No cron de documentos, até o fim do item com ação, inclusive Pauta, antes do push. No passivo de status e no curador, por linha. No H06, também no dry e durante `fsync` no apply. Na regularização, até o fim da Justificativa, ausências, chamados e auditoria no mesmo `atomic`. No abandono, da primeira chamada que toma Empresa até o fim de **todo** o comando, inclusive no dry. Na main isso dependia de uma escrita disparar lavra elegível. Agora vale mesmo se todos aqueles dias já estiverem cobertos. Essa retenção alcança o TXT da mesma empresa. Tempos e volume real de espera [nao verificado]. `app/ponto/registro_batida.py:222`, `app/ponto/registro_batida.py:254`, `app/ponto/services/fechamento.py:2216`, `app/ponto/services/ausencia.py:437`, `app/api/views.py:1809`, `app/ponto/views.py:2766`, `app/core/views_ia.py:997`, `app/ponto/views.py:2451`, `app/ponto/views.py:2870`, `app/ponto/views.py:2942`, `app/ponto/services/ausencia.py:1316`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/services/ausencia.py:1903`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:255`, `app/ponto/services/regularizacao.py:142`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/folha/views.py:135`.

## 4. Nascimento, reabertura e reenvio

| Chamador | Saída observável |
|---|---|
| App | INSERT devolve HTTP 200 `ok` com ID e abre chamado no DP. Viva da mesma chave ou rejeitada reaberta devolve 200 `ja_recebido` com o mesmo ID. Com upload, a reabertura já o grava, e a viva só recebe o upload se o campo local ainda estiver vazio. Veto `sobreposicao` vira 409 com aviso. Outras recusas da criação viram 400, inclusive `estado_mudou` se alcançar esse ramo. Erro de banco sobe e o anexo do reenvio está fora da captura da criação. `app/api/views.py:1777`, `app/api/views.py:1785`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:484`, `app/ponto/services/ausencia.py:1145`, `app/ponto/services/ausencia.py:1488`. |
| Painel, PWA e copiloto | Usam veto no lançamento. Recebem a criada ou a rejeitada reaberta. Viva conflitante pode recusar. O PWA tem veto antes da porta e usa o estado devolvido para orientar o usuário. Painel e PWA traduzem recusa de negócio. O PWA também traduz outras exceções em erro de tela. `app/ponto/views.py:2631`, `app/ponto/views.py:2661`, `app/ponto/views.py:2754`, `app/ponto/views.py:2773`, `app/ponto/views.py:2785`, `app/ponto/services/checar_ausencia.py:43`, `app/core/views_ia.py:997`. |
| Abandono e regularização de turno | `garantir_ausencia` devolve `(linha, True)` no INSERT e `(linha, False)` na devolução por conflito ou na reabertura. Só o INSERT aumenta o contador. Erro de banco desfaz a transação do chamador. `app/ponto/services/ausencia.py:525`, `app/ponto/services/ausencia.py:558`, `app/ponto/services/ausencia.py:707`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/regularizacao.py:116`. |
| Resolver, plantio e férias | Resolver usa a linha para anunciar o ato e traduz `AusenciaInvalida`. Plantio pede `retornar_mesmo_tipo`, pode receber a viva ou reaberta e segue a materialização. Férias passam a origem e contam a chamada bem-sucedida como criada. Recusa de negócio do espelho entra no relatório de recusadas. Erro de banco segue além desse `except`. `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:1144`, `app/ponto/services/ausencia.py:541`, `app/ponto/services/ausencia.py:1549`. |
| Reversão e upload direto | Reversão exige motivo e rejeitada atual. A view de reversão não envia upload. No upload do app, o filtro exige a própria ausência e a porta reconfirma aberta, com 404 se sumir e 409 se deixar de estar aberta. O painel pode substituir em qualquer estado permitido pela guarda de férias. `app/ponto/services/ausencia.py:1459`, `app/ponto/views.py:2813`, `app/api/views.py:3062`, `app/api/views.py:3095`, `app/ponto/views.py:2224`. |

**Disco e commit.** Veto anterior ao save não grava no storage do mo

[truncado em 20000 de 37418 caracteres]

## 13/12 18:19 · sessao e339aa80c559 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir o juiz duplo da ausência parcial e fechar o recorte dos avisos | onde: app/chamados/services/materializacao.py:83

Usei a cópia entregue no diretório do hash indicado. A cópia veio sem `.git`, então a identidade do commit e a execução dos testes ficam [nao verificado]. Os casos RED abaixo são especificações para verificação. A análise ficou em leitura. [nao verificado]

O número de entrada é **colaboradores distintos com efeito comprovado**, acompanhado de dias por colaborador. Com menos de 10 e sem dinheiro errado já exportado, o destino é cadastro, aviso ou lista. Para verificar dinheiro, a sonda lê o TXT vigente pelo K6 e compara as rubricas com o devido pela porta real, em memória, com os fatos da época quando disponíveis. Divergência de estado, número de chamados e hash diferente, isoladamente, deixam o erro financeiro [nao verificado]. A lei posterior L-113 prevalece fora da guarda nos termos de DINHEIRO 2. Neste parecer, o destino de uma divergência entregue é leitura e Pauta DP, conforme o recorte pedido. `CLAUDE.md:233–238`, `app/folha/export.py:668–706`, `app/ponto/services/fechamento.py:627–653`, `app/docs/LEIS.md:127,160–161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:29–40`.

## 1. BUG-PAR-F6-EXPORTADO — FECHA SEM OBRA

- **Já faz.** O F6 lê a competência do turno e a do instante civil e trata `FechamentoMensal.status` `aprovado` e `exportado` no mesmo ramo. Na tentativa de **criar** a batida administrativa, a recusa do chokepoint volta pelo par como L2, `COMPETENCIA_APROVADA`, com devolução ao admin. Se já existe batida compatível, há ramo de reaproveitamento. O K6 consulta a entrega efetiva do TXT e tem precedência. Com entrega, card e modal retiram o botão Validar. Com F6 sozinho, esses dois leitores mantêm o botão e a porta devolve a recusa ao toque. O Resolver do dia expõe o impedimento em sua própria lista de ações. `app/ponto/janelas.py:87–103`, `app/ponto/registro_batida.py:204–210`, `app/chamados/services/materializacao.py:933–949,1022–1028,1594–1599,1703–1726`, `app/chamados/services/validacao.py:837–861,883–898`, `app/templates/chamados/partials/_pergunta_card.html:48–54`, `app/templates/chamados/partials/modal_fio.html:237–285`, `app/colaboradores/services/calendario.py:106–132`.
- **Quanto afeta.** A frequência em produção e dinheiro errado já exportado estão [nao verificado]. A sonda percorre perguntas respondidas no universo de `estado_aplicacao_pergunta`, usa `competencia_do_fato`, o K6 e `competencia_fechada`, e devolve colabs e colab-dias em F6 com status `exportado`, discriminando entrega e reaproveitamento. O número decisório seria o de colabs em que uma criação indevida passasse ou a recusa divergisse do contrato. `app/chamados/services/materializacao.py:876–914,933–949,968–1028`, `app/ponto/janelas.py:87–103`.
- **Menor diff e lei.** A lacuna remanescente é o selo. Parametrizar a matriz L2 em `app/chamados/tests/test_bug_par_volta.py:220–270`. RED com par que precisa criar batida, mensal `exportado` e K6 falso deve devolver L2, motivo e trilha, com zero batidas novas. Mutante retira `exportado` de F6. Controle com TXT vigente deve cair em K6 primeiro. Mutante inverte a precedência. O O44 sustenta a diferença entre toque e recusa. O x1 registra o teste fora da c4 e o x2 fornecido deixa o literal desse complemento [nao verificado]. O diff de teste passa pela porta da saída noturna, cujo trabalho em curso cita `validacao.py`. `app/docs/CORTES.md:378,486`, `app/docs/PROMPTS.md:2435`, `app/chamados/tests/test_bug_par_volta.py:326–348`, `app/docs/BACKLOG.md:2602`.

## 2. TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO — TEXTO/AVISO

- **Já faz.** No plantio, `t1` é o tipo do marco cobrado e `t2` é o candidato mais próximo na grade. Quando divergem, prevalece `t1` e a divergência vai à observação interna. A validação comunica o resultado geral. O espelho do colaborador entrega hora, tipo e origem, e o calendário já marca um flip posterior com sua trilha. A escolha de tipo do HJ-092 está cumprida. O aviso específico segue pendente. O x2 registra a fila, mas o momento do aviso, o canal e se «trocar» inclui flip posterior ficam [nao verificado]. `app/docs/PROMPTS.md:2239`, `app/docs/RELATO-ARQUIVO.md:46332`, `app/chamados/services/materializacao.py:547–611,749–776,1760–1786`, `app/chamados/services/validacao.py:905–915`, `app/api/views.py:1436–1442,2502–2518`, `app/templates/colaboradores/partials/_calendario_grade.html:136`.
- **Quanto afeta.** O recorte traz **15 casos em que `t2` estava certo**, destinados à lista por colab-dia, e **469 sem ação**. Colaboradores distintos, dias distintos, flips posteriores e dinheiro errado já exportado estão [nao verificado]. A sonda chama `_tipo_pelo_marco` sobre perguntas de hora e a grade autorizada, cruza atos de criação efetiva e reaproveitamento e deduplica por colaborador e dia do turno. Se o escopo incluir flip, cruza os atos de `ACOES_FLIP` por `batida_id`. O número decisório é o de colabs em que a divergência visível exige aviso, com as 15 linhas tratadas pela lista já decidida. `app/docs/PROMPTS.md:2239`, `app/chamados/services/materializacao.py:547–611,1585–1599,1703–1716`, `app/ponto/services/flip_batida.py:64–103`, `app/ponto/turnos.py:3079`.
- **Origem, censo e selo.** Adotei como menor saída o aviso preventivo nas perguntas de hora. “O tipo da batida segue o marco cobrado. Confira o tipo e a hora no espelho.” Leitores a alterar são o card e o modal do admin e a apresentação da pergunta no payload do colaborador. O consumo do campo pelo cliente instalado está [nao verificado]. Escritores atuais do fato são o plantio e a porta de registro. O flip posterior tem escritor próprio. RED pergunta de hora exibe a frase no admin e no payload, enquanto pergunta de escolha fica fora. Mutante exibe a frase em toda pergunta. Para um aviso seletivo pós-ato, a testemunha precisa ler o resultado efetivo do plantio, com RED `t1=S`, `t2=E` → nasce `S` e aparece o aviso, e reaproveitamento ou recusa → zero aviso de criação. Mutantes escolhem `t2` ou confundem reaproveitamento com criação. O aviso preventivo evita o calendário da obra de tela retratada e o caminho de plantio da saída noturna. Regem o corte HJ-092 e L-001, L-002 e L-007. `app/templates/chamados/partials/_pergunta_card.html:54`, `app/templates/chamados/partials/modal_fio.html:285`, `app/api/views.py:1126–1146,2502–2518`, `app/chamados/services/acoes_disputa.py:67–74`, `app/chamados/services/materializacao.py:786,1594–1599,1703–1716,1760–1786`, `app/ponto/services/flip_batida.py:10–61`, `app/docs/BACKLOG.md:2268,2602`, `app/docs/LEIS.md:59–60,65`.

## 3. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER — TEXTO/AVISO

- **Já faz em parte.** Criar mostra o texto da exceção. Editar identifica parte dos fatos da outra ausência e marca o campo. Aprovar passa pelas guardas existentes de documento, período e transição, e a aprovação em lote agrega recusas. O corte pede número, tipo, período inteiro, status, presença de documento, motivo e ações disponíveis na tela. Essa entrega segue aberta. “Aprovar como está” só pode aparecer onde a porta atual já permite a ação. A regra é L-002, com os fatos do juiz plural e a precedência existentes. `app/docs/CORTES.md:497`, `app/docs/LEIS.md:60`, `app/ponto/views.py:2439–2475,2661–2662,2837–2894,3033–3061`, `app/ponto/services/ausencia.py:637–644`, `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:136`.
- **Quanto afeta.** O aval traz **1 colaborador nominal**, col298, com #5209 e #5210. Frota, dias recusados e dinheiro errado já exportado estão [nao verificado]. A sonda cruza os registros de recusa por rota e código com a ausência e seu período, e usa `ausencias_sobrepostas` e `linha_que_veta` para confirmar quem barrou, excluindo a própria linha na edição. Criação e lote podem deixar identificadores fora do registro. Nesses ramos, uma varredura de cadastros mede exposição. A contagem decisória de recusas reais exige os eventos identificáveis. `app/docs/CORTES.md:497`, `app/core/recusa_critica.py:70–92`, `app/core/respostas.py:150–179`, `app/ponto/views.py:2439–2475,2661–2662,3033–3061`.
- **Origem e censo.** Enriquecer a recusa com os fatos já lidos, na origem em `app/ponto/services/ausencia.py:429,468,527,576,637–644`, com apresentação em `app/ponto/views.py:2439,2661,2837,2896,3033` e nos três templates abaixo. As portas são criar, editar, aprovar individual, aprovar em lote e editar período. Abrir a outra ausência e rejeitar já têm ações no painel. Escritores de estado são criação, edição e transição em `app/ponto/services/ausencia.py:561–562,646–675,955–989,1083–1124`. A API do colaborador tem contrato próprio. O código `sobreposicao` abrange range, precedência e colisão de constraint. O censo inclui também tipo, origem, férias derivadas, minutos, tipo não parcial e período inválido. A recusa de motivo obrigatório pertence à reversão. `app/ponto/urls.py:54,57,67–68,78`, `app/templates/ponto/lancar_ausencia.html:7–12`, `app/templates/ponto/ausencias.html:213–229,245–269,308–316`, `app/templates/ponto/partials/painel_ausencia.html:148,311–344`, `app/api/views.py:1785–1795`, `app/ponto/services/ausencia.py:327–347,533,565–579,625–641,1045–1049,1280`.
- **RED e concorrência.** #5209 aguardando, com documento, de 26 a 29/10, contra #5210 em 28/10 → cinco fatos, interseção explicada e ações permitidas. Mutante omite o fim. Falta mais recente permitida ao lado de atestado vetante → nomear o atestado. Mutante usa a última linha. INSS sem fim → mostrar prazo indeterminado. Mutante inventa data final. Período inválido ou falta de documento → motivo e ação já previstos. Mutante renderiza a recusa genérica. O diff cruza `ausencia.py` com **LOST-UPDATE-AUSENCIA** e `ponto/views.py` com **DP-LOTE-SEM-TRAVA**. A proibição de `ponto/` do aval de 29/11 era da vaga 3 até o pouso da WRAPPER-2. `app/ponto/turnos.py:2950`, `app/ponto/precedencia.py:136,461–469,511–518,536–543`, `app/ponto/views.py:2837–2875`, `app/docs/PROMPTS.md:3289`, `app/docs/BACKLOG.md:2488,2665,2769`.

## 4. TROCA-DE-POSTO-SEM-VINCULO — TEXTO/AVISO

- **Já faz.** A troca no painel grava o posto cadastral e o histórico. O retorno HTMX exibe o novo posto e o retorno comum confirma a vinculação ao posto. A tela de transferência pode alterar também a empresa. Para escala e feriado, a autoridade continua sendo o posto do vínculo que responde pelo dia. Dia sem vínculo tem só o feriado nacional. O corte da autoridade está cumprido e o aviso segue pendente. `app/colaboradores/views.py:329–395,1449–1491`, `app/escala/alimentacao.py:240–298`, `app/core/feriados.py:124–167`, `app/docs/PROMPTS.md:1854`, `app/docs/RELATO-ARQUIVO.md:47865`.
- **Quanto afeta.** No recorte, **45** divergências de posto, **11** em outro município e **1 colaborador em 1 dia com efeito no feriado**, col872 em 08/11, com **zero dinheiro**. O **1** decide a saída simples nesse recorte. Atualização da frota e dinheiro exportado fora dele estão [nao verificado]. A sonda atualiza o comparativo por colab-dia com `vinculo_do_dia_carregado` e `feriados_do_colab`. O aval posterior do caso #237 descreve ação humana para aquele caso. A autoridade continua a mesma pela L-002 e L-099. `app/docs/RELATO-ARQUIVO.md:47865`, `app/docs/CORTES.md:584`, `app/escala/alimentacao.py:301`, `app/core/feriados.py:135`, `app/docs/LEIS.md:60,124`.
- **Diff, censo e RED.** Em `app/colaboradores/views.py:380–395`, acrescentar aos dois retornos do painel “Posto do cadastro B. Para escala e feriado, o vínculo do dia segue no posto A.” Leitores são o formulário HTMX, o diálogo de mensagem e o envelope comum. As quatro portas cadastrais no censo são vincular, transferir, adicionar e remover pelo posto. Escritores de cadastro e histórico estão nos serviços abaixo. RED A→B com vínculo em A → linha B e aviso A/B. Mutante lê A do cadastro já salvo. RED A→A → zero aviso. Mutante alerta sempre. RED vínculo futuro em B com geradora vigente em A → aviso A. Mutante escolhe a escala mais recente. O arquivo do diff fica em `colaboradores/`, fora das cinco obras citadas. `app/templates/colaboradores/partials/painel_vinculo.html:109–125`, `app/templates/core/_dialogo.html:45–52,84–85`, `app/core/respostas.py:159–170`, `app/colaboradores/urls.py:11,43–44,51`, `app/colaboradores/views.py:657–703,1470–1484`, `app/colaboradores/services/colaborador.py:126–161`, `app/colaboradores/services/historico_vinculo.py:7–27`, `app/chamados/tests/test_jv1_volta4_posto_do_dia.py:112–138`.

## 5. TENTATIVA-DO-ADMIN-VIRA-COBRANCA — FECHA SEM OBRA

- **Já faz.** Salvar uma mudança real de vínculo pode regenerar passado e futuro. O pós-vínculo rejulga dias elegíveis, atualiza furos e pode chegar à abertura ou reabertura de cobrança. Repetir a mesma intenção é `no_op`. O rejuízo respeita o piso de emissão e as guardas de chamado vivo, célula, régua e feriado. O admin tem prévia de **furos** no fluxo 12×36 e a frase de impacto no resultado ou histórico. Pela cadeia de emissão, supervisão pode receber push e colaborador pode receber pergunta. A prévia de **dias alterados e novas cobranças** era proposta de tela. Reter a emissão até confirmação ficou como pergunta de lei. Exemplo da lacuna: A→B emite em um dia elegível antes de o admin restaurar A, e o aval deixa indefinido quando B seria rascunho. `app/colaboradores/views.py:435–479`, `app/colaboradores/services/vinculo.py:101–148,319–358`, `app/templates/colaboradores/partials/painel_vinculo.html:174–178`, `app/colaboradores/services/pos_vinculo.py:56–103`, `app/ponto/services/cartorio.py:2030–2112`, `app/ponto/management/commands/detectar_ausencias.py:604–639,703–820`, `app/docs/CORTES.md:469`.
- **Quanto afeta e destino.** **1 colaborador** demonstrado, col789, com 7 regenerações em 23 minutos e 50–61 células por ato. O corte registra 14 chamados e o relato enumera 13 no seu recorte, dos quais 12 nos três horários do x1. Dias únicos, frota, push entregue e dinheiro errado exportado estão [nao verificado]. A sonda cruza `janelas_de_regeneracao`, trilha por ato e autor, nascimento ou reabertura e `data_turno_do_chamado`, deduplicando colab-dia das emissões atribuíveis a atos separados por menos de uma hora. `julgar_celula(apply_=False)` identifica candidatos. O evento comprova emissão. O **1** é o número disponível para a baixa registrada em 11/12. Uma eventual frase no botão Salvar cabe na origem como aviso de emissão possível. Prévia numérica ou retenção exigiriam outro corte. A cadeia atual lê a porta da célula e a apuração de furos. A baixa dispensa diff nessas superfícies e nos arquivos em voo. `app/docs/CORTES.md:469`, `app/docs/RELATO-ARQUIVO.md:49676`, `app/docs/BACKLOG.md:915`, `app/docs/PROMPTS.md:3768`, `app/escala/services/regeneracao.py:37–69,130–138`, `app/chamados/models.py:1039–1040,1084–1090`, `app/ponto/services/cartorio.py:2397`.

## 6. COBPARC-AUSENCIA-CALA-DOIS-JUIZES — OBRA condicionada à sonda

- **Já faz em parte.** A escolhe a ausência vencedora e cala por dia inteiro **ou** por parcial sem período que não seja falta. B só encerra a pergunta de cobertura por dia inteiro e lê a ata para decidir o furo. Assim, uma parcial aprovada de 240 minutos sem horas, com ata legada mostrando marco apagado, pode calar A e deixar B com furo. O fluxo próprio de `parcial_so_lista` já encaminha o caso de cadastro ao admin. A divergência estrutural continua. O x2 cita o aval posterior com a descrição truncada. O registro dessa decisão no hash manda A ler `ausencia_explica_o_dia_inteiro`, #23109 ir à Pauta DP e a reabertura em exportada ficar em zero. L-002 e L-061 dão a autoridade comum. O corte da parcial sem horas e a L-124 sustentam a lista e o horizonte. `app/chamados/services/materializacao.py:60–87`, `app/chamados/juizes.py:525–588`, `app/ponto/services/cartorio.py:424–455`, `app/docs/RELATO-ARQUIVO.md:47380`, `app/docs/PROMPTS.md:1984`, `app/docs/CORTES.md:478,521`, `app/docs/LEIS.md:60,97,147`.
- **Quanto afeta.** Colabs, colab-dias com efeito em porta e dinheiro errado já exportado estão [nao verificado]. A sonda seleciona colab-dia pela vencedora de `ausencia_cobre`, compara A e B em atas carimbadas e legadas, e passa pela lista, pelo veto de reabertura e pelo `executar=False` onde a porta oferece essa leitura. Conta mudanças efetivas por rota e classifica cada competência pelos juízes K6 e K4. O **número decisório** é o de colabs com diferença que chega à emissão, lista ou reabertura. Abaixo de 10 e sem erro exportado demonstrado, fica a lista de cadastro do DP. A sonda do x2 menciona “0 erro”, com escopo financeiro e contagem de colabs [nao verificado]. `app/ponto/turnos.py:2811`, `app/chamados/models.py:1385`, `app/chamados/services/disputa_emissao.py:1961–2022`, `app/folha/export.py:668`, `app/ponto/services/fechamento.py:1779`, `app/docs/RELATO-ARQUIVO.md:47380`.
- **Diff e censo.** Alterar o predicado em `app/chamados/services/materializacao.py:83–87` e selar as portas. A é reexportado em `app/chamados/models.py:5420` e lido por `app/chamados/services/disputa_emissao.py:848`, `app/chamados/reconciliador.py:984,1045` e `app/chamados/services/pergunta_no_app.py:187–190`. B é lido na premissa de `app/chamados/models.py:1366`. Os efeitos de estado estão em `PerguntaDisputa.abrir` no emissor e na reabertura canônica do chamado. A lista é lida por cartório, fábrica, disputa, reconciliador, cluster e emissão retroativa. Esses leitores entram no teste de regressão. O diff mínimo toca `materializacao.py`, que também contém a passagem da saída overnight, e o teste de COBPARC. O compartilhamento integral com o diff da saída noturna fora da main está [nao verificado]. `app/chamados/services/disputa_emissao.py:855,959,1067`, `app/chamados/models.py:1509–1518`, `app/ponto/services/cartorio.py:2076`, `app/chamados/services/fabrica_da_celula.py:123`, `app/chamados/reconciliador.py:1072`, `app/chamados/services/cluster_espurio.py:170`, `app/chamados/management/commands/emitir_furo_retroativo.py:117`, `app/chamados/services/materializacao.py:786`, `app/docs/BACKLOG.md:2602`.
- **RED e mutantes.** Parcial sem hora e ata legada com marco apagado → A responde dia inteiro falso e B lê o furo. Mutante recoloca `or sem_periodo`. Parcial sem hora na porta de emissão → lista de cadastro, zero chamados ou perguntas novos. Mutante desliga `parcial_so_lista`. Parcial 08–12 com saída 17h faltante → só o resto pode cobrar. Mutante trata a parcial como integral. Integral vencedora → cala. Falta vencedora → segue o julgamento. Mutante usa qualquer ausência da janela. #23109 em entregue → Pauta DP, zero reabertura, FM e TXT idênticos. Mutante pula a guarda da família. `app/chamados/tests/test_cobparc5_parcial_sem_periodo_so_lista.py:136–163,184–216`, `app/ponto/turnos.py:2811`, `app/docs/PROMPTS.md:1984`.

## 7. COBPARC-FUROS-LEITOR-PARCIAL — FECHA SEM OBRA no recorte principal

- **Já faz.** A grade marca a cobertura parcial, o cartório a lavra e `grade_da_celula` a transporta. `apurar_colab`, `preenchimento_espelho` e `preenchimento_marcos` incluem o restante pelo predicado compartilhado. Os marcos dispensados saem da conta. A porta `gravar_furos` materializa a apuração que o operador vê em **Quem cobrar**, e os indicadores chegam à API por snapshot. O `supra_juiz` lê a célula e tem ramo de furo parcial. `mapa_divergencia` compara as grades e os marcos faltantes diretamente. O comportamento principal descrito no x1 já está corrigido. O x2 registra a triagem do Médio 3 e deixa o corte literal dos quatro leitores acessórios [nao verificado]. Regem L-002, L-061 e L-099. `app/escala/utils.py:1352`, `app/ponto/services/cartorio.py:801–802`, `app/escala/services/leitor_celula.py:558–565`, `app/chamados/juizes.py:494–504`, `app/escala/services/furos_diarios.py:34–50,89–102`, `app/inteligencia/calculadores.py:42–73,141–159`, `app/ponto/portas/celula.py:1434–1462`, `app/relatorios/views.py:1657–1713`, `app/inteligencia/metricas.py:36–54`, `app/api/views_mensageria.py:600–620`, `app/ponto/supra_juiz.py:434–450`, `app/ponto/management/commands/mapa_divergencia.py:1

[truncado em 20000 de 22555 caracteres]

## 13/12 18:17 · sessao 19342d08eee2 · - · - · origem=Ronald (tmux)

**BUG-PAR-F6-EXPORTADO — FECHA SEM OBRA.** F6 já inclui `FechamentoMensal.exportado`. Sem K6, o cartão e o modal conservam Validar, mas a criação administrativa é recusada, a validação é desfeita e a pergunta volta ao admin com o motivo de competência. Com K6 vigente, a metade fica preservada para Pauta DP e Validar some. O Resolver mostra o motivo e só oferece validação quando aplicável. A regressão mínima é parametrizar a matriz para `exportado` com K6 falso. O mutante retira `exportado` da guarda F6. [app/ponto/janelas.py:87] [app/ponto/registro_batida.py:204] [app/chamados/services/validacao.py:837] [app/chamados/services/materializacao.py:897] [app/chamados/services/fio.py:380] [app/colaboradores/services/calendario.py:125] [app/chamados/tests/test_bug_par_volta.py:220]

**TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO — TEXTO/AVISO.** O marco cobrado vence a ATA e a divergência sai em log. O administrador recebe confirmação genérica, e o app exibe a resposta e o tipo gravado em superfícies diferentes. O calendário já mostra a trilha de inversões posteriores. O menor passo é a lista aprovada e, para o aviso preventivo, texto nos pontos da pergunta que já existem. Aviso seletivo sobre uma batida criada exigiria consumir o fato da criação, pois `pergunta_origem` abrange reuso. O canal, o instante do aviso, os colaboradores distintos e dinheiro errado exportado permanecem [nao verificado]. [app/docs/PROMPTS.md:2239] [app/docs/RELATO-ARQUIVO.md:46332] [app/chamados/services/materializacao.py:547] [app/chamados/services/materializacao.py:1594] [app/chamados/services/validacao.py:914] [app/api/views.py:1436] [app/api/views.py:2502] [app/colaboradores/services/calendario.py:769]

## 13/12 18:16 · sessao 7f3944c5cd71 · - · - · origem=Ronald (tmux)

- **TROCA-DE-POSTO-SEM-VINCULO — TEXTO/AVISO.** O corte do posto do vínculo já vale. Salvar posto no painel grava cadastro e histórico, a linha HTMX mostra o novo posto e o retorno comum diz “vinculado ao posto”. A transferência pela edição também pode mudar a empresa. Adicionar e remover pela lista de postos são outras duas portas do cadastro. Nenhuma corta o vínculo. A precedência e a cobrança de feriado leem o vínculo do dia. O corpo de alguns chamados ainda rotula como “Posto” o do cadastro. `app/colaboradores/views.py:329–395,657–703,1449–1491`, `app/escala/alimentacao.py:240–298`, `app/core/feriados.py:124–167`, `app/ponto/management/commands/detectar_ausencias.py:621–635,690–698`.
  
  O anexo registra 45 divergências cadastrais, 11 municípios divergentes e **1 colaborador em 1 dia com efeito no feriado, zero dinheiro naquele recorte**. O número decisório é o dos colaboradores com efeito, não os 45 de cadastro. Atualização e dinheiro exportado fora do recorte [nao verificado]. Sonda por colab-dia lendo `vinculo_do_dia_carregado`, `feriados_do_colab`, `fatos_do_periodo` e as rubricas dos TXT vigentes K6. O menor diff é a view do aval, avisando nos dois retornos que o cadastro foi para B e escala/feriado seguem o vínculo A. Leitores do aviso são o formulário HTMX, `showToast` e o envelope de redirect. RED A→B com geradora A deve mostrar A e B sem regenerar. Mutante lê o cadastro. RED A→A sem aviso. Mutante alerta sempre. RED futuro B ao lado da geradora vigente A deve mostrar A. Mutante escolhe a escala ativa/mais recente. `app/docs/PROMPTS.md:1854`, `app/docs/RELATO-ARQUIVO.md:47865`, `app/docs/LEIS.md:60–61,124`, `app/colaboradores/views.py:380–395`, `app/templates/colaboradores/partials/painel_vinculo.html:112–115`, `app/templates/core/_dialogo.html:45–52,84–85`, `app/core/respostas.py:159–170`, `app/chamados/tests/test_jv1_volta4_posto_do_dia.py:112–138`.

- **TENTATIVA-DO-ADMIN-VIRA-COBRANCA — FECHA SEM OBRA pelo corte vigente.** Mudança real de vínculo no Salvar direto pode regenerar células e rejulgar o passado. Repetição idêntica é `no_op`. A tela tem prévia de furos no fluxo 12×36 e o serviço agrega a frase de furos ao resultado ou histórico. Continua possível abrir ou reabrir cobrança de dia elegível. O pós-vínculo pula decisão humana e seu `forcar` não atravessa o piso de emissão. Chamado vivo, veto de célula/régua/feriado e outros vetos do funil podem calar a cobrança. Supervisão pode receber push e colaborador pode receber pergunta conforme o fluxo. A prévia dos dias mudados e das novas cobranças era proposta de tela. A retenção até confirmação era pergunta de lei. `app/colaboradores/views.py:435–479`, `app/colaboradores/services/vinculo.py:101–148,319–358`, `app/templates/colaboradores/partials/painel_vinculo.html:174–178`, `app/colaboradores/services/pos_vinculo.py:56–103`, `app/ponto/services/cartorio.py:2030–2112`, `app/ponto/management/commands/detectar_ausencias.py:604–639,703–820`, `app/docs/CORTES.md:469`.

  O anexo documenta **1 colaborador**, 7 regenerações em 23 minutos e 50–61 células por ato. Os relatos de 14 e 13 chamados são recortes diferentes, dos quais 12 estão nos três horários citados pelo backlog. Frota, dias únicos atingidos, push e dinheiro errado exportado [nao verificado]. Sonda somente leitura: cruzar `janelas_de_regeneracao`, trilhas de ato/nascimento/reabertura e `data_turno_do_chamado`, deduplicar `(colab,dia)` com emissão atribuível em atos separados por menos de uma hora. `julgar_celula(apply_=False)` sinaliza candidatos e não confirma emissão. Em competências entregues, conferir rubricas do TXT vigente contra a autoridade do período com retrato histórico suficiente. O número que muda o destino é 10 colaboradores com efeito comprovado ou dinheiro errado já exportado. Se surgir texto eventual, cabe aviso prévio sobre emissão possível na tela, sem anunciar contagem que o juiz não fornece. A conciliação fecha como morta, com exceção de dinheiro/segurança que exige conferência; a árvore confirma chamados possíveis e o dado não prova desconto exportado. `app/docs/CORTES.md:469`, `app/docs/RELATO-ARQUIVO.md:49676`, `app/docs/BACKLOG.md:915`, `app/docs/PROMPTS.md:3768`, `app/escala/services/regeneracao.py:37–69,130–138`, `app/chamados/models.py:1039–1040,1084–1090`, `app/ponto/services/cartorio.py:2092–2112,2397`, `app/folha/export.py:668,743–791`, `app/ponto/services/espelho.py:1008`.

## 13/12 18:16 · sessao 051ee86a0f1e · - · - · origem=Ronald (tmux)

**RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER — TEXTO/AVISO.** O corte segue aberto. Criar mostra a mensagem da exceção, editar já identifica parcialmente a outra ausência e destaca o campo, e aprovar usa os vetos de documento, período e transição existentes. A mensagem deve receber os fatos do juiz plural e oferecer as ações já permitidas, inclusive no retorno em lote. A sonda precisa contar colaboradores e dias distintos por recusa nas portas, com lacuna para lançamentos e lotes que deixam os identificadores de fora. O caso nominal é col298, e dinheiro exportado está [nao verificado]. O diff cruza os arquivos de LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA. `app/docs/CORTES.md:497`, `app/ponto/views.py:2439,2661,2837,3057`, `app/ponto/services/ausencia.py:637,762,1040`, `app/ponto/turnos.py:2950`, `app/core/recusa_critica.py:70`, `app/docs/BACKLOG.md:2488,2665`.

**COBPARC-AUSENCIA-CALA-DOIS-JUIZES — achado estrutural, obra condicionada à sonda.** O A ainda cala a parcial sem período, enquanto o B só encerra a pergunta de cobertura por dia inteiro e consulta a ata para o resto. O corte posterior manda o A chamar o juiz de dia inteiro, preserva a ida da parcial sem período para a lista e destina #23109 à Pauta DP com zero reabertura em exportada. O documento histórico registra 61 atas distintas de uma contagem de colaboradores, das quais 55 entregues e 6 trancadas. O número atual de colaboradores que mudariam de resultado e dinheiro exportado errado estão [nao verificado]. O mínimo é corrigir o predicado A e selar as portas que mantêm lista, emissão e reabertura coerentes. `app/chamados/services/materializacao.py:83`, `app/chamados/juizes.py:539,555`, `app/ponto/services/cartorio.py:424`, `app/docs/PROMPTS.md:1984`, `app/docs/BACKLOG.md:938`.

## 13/12 18:11 · sessao 9de84e636031 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na cópia e registrar PAREI se A > 0 | onde: app/docs/CORTES.md:538

```python
# Execute no shell Django do tenant da cópia de ensaio. Contagens e duração [nao verificado].
import sys

sys.dont_write_bytecode = True

from time import monotonic

LIMITE = monotonic() + 585

import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from math import isfinite
from typing import NamedTuple

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

NV = "[nao verificado]"
UM_DIA = timedelta(days=1)
COMPETENCIAS = ((2026, 9), (2026, 10), (2026, 11), (2026, 12))
# Data-base adotada do molde. As janelas de competência são integrais.
# O total de futuras começa em 13/12, pode se sobrepor à competência 12
# e entra uma vez em total_sem_duplicar. app/ponto/janelas.py:22–75
DATA_BASE = date(2026, 12, 12)
FUTURO_ATE = date(2027, 1, 31)


class TempoSonda(BaseException):
    pass


class SaidaDescartada:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def interromper_sonda(_sinal, _quadro):
    raise TempoSonda()


def rodar(nome, bloco, segundos, *args):
    inicio = monotonic()
    print(f"SONDA_INI {nome}", flush=True)
    try:
        if connection.vendor != "postgresql" or connection.in_atomic_block:
            raise RuntimeError()
        restante = min(segundos, LIMITE - monotonic())
        if restante <= 0:
            raise TempoSonda()

        anterior = signal.signal(signal.SIGALRM, interromper_sonda)
        nivel = logging.root.manager.disable
        descarte = SaidaDescartada()
        try:
            logging.disable(logging.CRITICAL)
            with redirect_stdout(descarte), redirect_stderr(descarte):
                signal.setitimer(signal.ITIMER_REAL, restante)
                with transaction.atomic():
                    with connection.cursor() as cursor:
                        cursor.execute(
                            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                        )
                        cursor.execute("SET LOCAL statement_timeout = '8s'")
                    resultado = bloco(*args)
                    transaction.set_rollback(True)
        finally:
            signal.setitimer(signal.ITIMER_REAL, 0)
            signal.signal(signal.SIGALRM, anterior)
            logging.disable(nivel)
    except (Exception, TempoSonda) as erro:
        quadro = erro.__traceback__
        while quadro.tb_next is not None:
            quadro = quadro.tb_next
        arquivo = quadro.tb_frame.f_code.co_filename
        trecho = arquivo.rfind("/app/")
        if trecho >= 0:
            arquivo = arquivo[trecho + 1:]
        else:
            arquivo = arquivo.rsplit("/", 1)[-1]
        resultado = {
            "bloco": nome,
            "erro": type(erro).__name__,
            "onde": f"{arquivo}:{quadro.tb_lineno}",
        }
    print(resultado, flush=True)
    print(f"SONDA_FIM {nome} {monotonic() - inicio:.3f}s", flush=True)


class DiaSondado(NamedTuple):
    celula: object
    competencia: tuple
    template: object
    bruto: int
    juiz: int


class Contagem:
    def __init__(self):
        self.celulas = 0
        self.colaboradores = set()
        self.dias = set()
        self.minutos = Counter()

    def incluir(self, colaborador_id, data, juiz, minutos):
        self.celulas += 1
        self.colaboradores.add(colaborador_id)
        self.dias.add(data)
        self.minutos["juiz"] += juiz
        self.minutos.update(minutos)

    def resultado(self, campos):
        minutos = {campo: self.minutos[campo] for campo in campos}
        minutos.update(self.minutos)
        return {
            "celulas": self.celulas,
            "colaboradores_distintos": len(self.colaboradores),
            "dias_distintos": len(self.dias),
            "dias_colab_distintos": self.celulas,  # app/escala/models.py:1975
            "minutos": {"juiz": self.minutos["juiz"], **minutos},
        }


def recorte(competencia):
    ano, mes = competencia
    return f"{mes:02d}/{ano}"


def registrar(totais, grupo, dia, competencias, data_base, **minutos):
    chaves = ["total_sem_duplicar"]
    if dia.competencia in competencias:
        chaves.append(recorte(dia.competencia))
    if dia.celula.data > data_base:
        chaves.append("futuras")
    for chave in chaves:
        totais[chave, grupo].incluir(
            dia.celula.colaborador_id, dia.celula.data, dia.juiz, minutos
        )


def resumir(totais, competencias, grupos, *campos):
    chaves = (*map(recorte, competencias), "futuras", "total_sem_duplicar")
    return {
        chave: {grupo: totais[chave, grupo].resultado(campos) for grupo in grupos}
        for chave in chaves
    }


def minuto(hora):
    return hora.hour * 60 + hora.minute


# app/colaboradores/models.py:321 | app/escala/models.py:1000–1002,1820–1840
# app/ponto/janelas.py:22–75 | app/escala/utils.py:2303–2355,2391–2435
# app/escala/models.py:1208–1235,1237–1272
def universo(competencias, data_base, futuro_ate):
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia, EscalaColaborador
    from escala.utils import _esc_vigente_do_dia, minutos_previstos_do_dia
    from ponto.janelas import janela_atual, janela_fechamento

    ano, mes = min(competencias)
    menor_data = janela_fechamento(mes, ano)[0].replace(day=1)
    candidatas = CelulaDia.objects.filter(
        trabalha=True, data__range=(menor_data, futuro_ate)
    ).filter(
        Q(dna__isnull=True) | Q(dna__marcos__isnull=True) | Q(dna__marcos=None)
    )
    ids = list(
        candidatas.order_by("colaborador_id")
        .values_list("colaborador_id", flat=True)
        .distinct()
    )
    for inicio in range(0, len(ids), 100):
        lote = ids[inicio:inicio + 100]
        colaboradores = Colaborador.objects.select_related("empresa").in_bulk(lote)
        vinculos = defaultdict(list)
        for esc in EscalaColaborador.objects.filter(
            colaborador_id__in=lote
        ).select_related("tipo_escala"):
            vinculos[esc.colaborador_id].append(esc)

        por_colaborador = defaultdict(list)
        for cel in candidatas.filter(colaborador_id__in=lote).only(
            "colaborador", "data", "trabalha", "escala_geradora", "dna"
        ).order_by().iterator(chunk_size=500):
            if cel.dna is not None and not isinstance(cel.dna, dict):
                continue
            if (cel.dna or {}).get("marcos") is not None:
                continue
            colab = colaboradores[cel.colaborador_id]
            _, fim = janela_atual(cel.data, colab.empresa)
            competencia = (fim.year, fim.month)
            if competencia not in competencias and cel.data <= data_base:
                continue
            celulas = {(colab.pk, cel.data): cel}
            escalas = vinculos[colab.pk]
            esc = _esc_vigente_do_dia(
                colab, cel.data, escalas=escalas, celulas=celulas
            )
            if esc is None or not esc.tipo_escala:
                continue
            if esc.eh_dia_trabalho(cel.data, celulas=celulas) is not True:
                continue
            hi, hf, _, _ = esc.marcos_do_dia(cel.data, celulas=celulas)
            if not hi or not hf:
                continue
            bruto = (minuto(hf) - minuto(hi)) % 1440 or 1440
            juiz = minutos_previstos_do_dia(
                colab, cel.data, celulas=celulas, escalas=escalas
            )
            por_colaborador[colab.pk].append(
                DiaSondado(cel, competencia, esc.tipo_escala, bruto, juiz)
            )
        for cid, dias in por_colaborador.items():
            yield colaboradores[cid], vinculos[cid], dias


CLASSES_PAUSA = (
    "pausa_fixa_unica", "mais_de_uma_pausa_fixa",
    "pausa_por_duracao_declarada", "zero_explicito", "sem_informacao_de_pausa",
)


# app/escala/models.py:93–109,231–238,268–317,335–354
# app/escala/services/cadastro_tipo.py:240–248
# app/templates/escala/wizard_tipo_escala.html:448–458
def pausa_do_corte(dia):
    te = dia.template
    duracao = te.intervalo_duracao_min
    if te.intervalo_modo == te.INTERVALO_DURACAO:
        if duracao == 0:
            return "zero_explicito", 0
        if duracao is not None and duracao > 0:
            return "pausa_por_duracao_declarada", duracao
    elif te.intervalo_modo == te.INTERVALO_FIXO:
        override = te._override_do_dia(dia.celula.data)
        if override:
            pausas = te.pausas_do_dia(dia.celula.data)
            tem_marco = bool(override.get("hii") or override.get("hfi"))
        else:
            # Inclui o segundo par escalar mesmo que esteja sozinho no cadastro.
            pausas = te.pausas_cadastradas()
            tem_marco = any(
                getattr(te, campo) is not None
                for par in te.PARES_PAUSA_CADASTRO for campo in par
            )
        if pausas:
            classe = "pausa_fixa_unica" if len(pausas) == 1 else "mais_de_uma_pausa_fixa"
            pausa = sum((minuto(fim) - minuto(ini)) % 1440 for ini, fim in pausas)
            return classe, pausa if pausa > 0 else None
        if duracao == 0 and not tem_marco:
            return "zero_explicito", 0
    # O wizard pode persistir um override sem o par tanto por omissão quanto por
    # "sem pausa". Sem outro marcador de zero, o comparador fica indeterminado.
    return "sem_informacao_de_pausa", None


def delta_do_corte(dia, pausa):
    if pausa is None:
        return None
    return dia.juiz - (dia.bruto - pausa)


# A | app/docs/CORTES.md:538 | app/escala/utils.py:2417–2435,2452–2481
# app/escala/models.py:1263–1272,1328–1347
def bloco_a(competencias, data_base, futuro_ate):
    totais = defaultdict(Contagem)
    for _, _, dias in universo(competencias, data_base, futuro_ate):
        for dia in dias:
            registrar(totais, "ramo", dia, competencias, data_base, turno_bruto=dia.bruto)
    resultado = resumir(totais, competencias, ("ramo",), "turno_bruto")
    numero = resultado["total_sem_duplicar"]["ramo"]["celulas"]
    resultado["corte"] = {"decisao": "PAREI" if numero else "A=0", "celulas": numero}
    return resultado


# B | app/escala/models.py:93–109,268–317,335–354
# app/escala/services/cadastro_tipo.py:240–248
def bloco_b(competencias, data_base, futuro_ate):
    totais = defaultdict(Contagem)
    for _, _, dias in universo(competencias, data_base, futuro_ate):
        for dia in dias:
            classe, pausa = pausa_do_corte(dia)
            registrar(
                totais, classe, dia, competencias, data_base,
                **({"pausa_quantificada": pausa} if pausa is not None else {}),
            )
    resultado = resumir(totais, competencias, CLASSES_PAUSA)
    for grupos in resultado.values():
        grupos["sem_informacao_de_pausa"]["minutos"]["pausa_quantificada"] = NV
    return resultado


# C | app/docs/CORTES.md:538 | app/escala/utils.py:2358–2388,2391–2481
# app/ponto/services/espelho.py:1188–1195 | app/folha/porta_export.py:591–600
# app/ponto/models.py:315–326,353–355,389–391 | app/ponto/services/dia_pago.py:316–323
def bloco_c(competencias, data_base, futuro_ate):
    from escala.utils import intervalo_declarado_do_dia
    from ponto.models import DiaPago

    totais = defaultdict(Contagem)
    for colab, escalas, dias in universo(competencias, data_base, futuro_ate):
        datas = [dia.celula.data for dia in dias]
        folha = {
            (ano, mes, data): previsto
            for ano, mes, data, previsto in DiaPago.objects.filter(
                colaborador=colab, data__range=(min(datas), max(datas)),
                tipo=DiaPago.TIPO_DIA, versao="motor",
            ).values_list("ano", "mes", "data", "minutos_previstos")
        }
        for dia in dias:
            data = dia.celula.data
            _, pausa = pausa_do_corte(dia)
            delta = delta_do_corte(dia, pausa)
            intervalo = intervalo_declarado_do_dia(
                colab, data, celulas={(colab.pk, data): dia.celula}, escalas=escalas
            )
            if delta is None:
                registrar(
                    totais, "sem_comparador", dia, competencias, data_base,
                    intervalo_declarado_do_sistema=intervalo,
                )
            else:
                medidas = {
                    "intervalo_declarado_do_sistema": intervalo,
                    "corte": dia.bruto - pausa,
                    "juiz_menos_corte": delta,
                }
                registrar(totais, "comparaveis", dia, competencias, data_base, **medidas)
                if delta:
                    registrar(totais, "divergentes", dia, competencias, data_base, **medidas)
                    sinal = "juiz_acima" if delta > 0 else "juiz_abaixo"
                    registrar(totais, sinal, dia, competencias, data_base, **medidas)

            lavrado = folha.get((*dia.competencia, data))
            if lavrado is None or not isfinite(lavrado):
                registrar(totais, "sem_previsto_diario_da_folha", dia, competencias, data_base)
            else:
                grupo = "folha_igual_ao_juiz" if lavrado == dia.juiz else "folha_diferente_do_juiz"
                registrar(
                    totais, grupo, dia, competencias, data_base,
                    folha_lavrada=lavrado, folha_menos_juiz=lavrado - dia.juiz,
                )

    grupos = (
        "comparaveis", "sem_comparador", "divergentes", "juiz_acima", "juiz_abaixo",
        "folha_igual_ao_juiz", "folha_diferente_do_juiz", "sem_previsto_diario_da_folha",
    )
    resultado = resumir(totais, competencias, grupos, "juiz_menos_corte")
    for recortes in resultado.values():
        recortes["sem_comparador"]["minutos"]["juiz_menos_corte"] = NV
    return resultado


# D | app/ponto/services/espelho.py:490–506,530–583,1057–1058,1084–1103,1272–1279
# app/relatorios/pdf_espelho.py:237–257 | app/relatorios/cartao_pela_celula.py:37–39
# app/escala/alimentacao.py:54–80,165–166,240–298
# app/escala/services/leitor_celula.py:371,418–436,487–552
# app/escala/utils.py:1007–1025,2245–2251,2484–2503
def bloco_d(competencias, data_base, futuro_ate):
    from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
    from escala.services.leitor_celula import (
        AtaAgregadaSemMarcos, grade_da_celula, remapear_na_regua,
    )
    from escala.utils import clipar_grade_janela, grade_espelho_janela
    from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
    from ponto.turnos import batidas_apuraveis
    from relatorios.cartao_pela_celula import ate_ontem

    totais = defaultdict(Contagem)
    hoje = data_base + UM_DIA
    agora = timezone.make_aware(datetime.combine(hoje, time.min))

    for colab, escalas, dias in universo(competencias, data_base, futuro_ate):
        por_competencia = defaultdict(list)
        for dia in dias:
            if dia.celula.data > data_base:
                registrar(totais, "fora_janela_do_cartao", dia, competencias, data_base)
            else:
                por_competencia[dia.competencia].append(dia)

        for (ano, mes), linhas in por_competencia.items():
            ini, fim_competencia = janela_fechamento(mes, ano, colab.empresa)
            fim = ate_ontem(fim_competencia, hoje=hoje)
            celulas = celulas_do_periodo([colab.pk], ini, fim)
            geradoras = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
            vinculos = escalas_do_periodo(colab.pk, ini, fim, mais=geradoras)
            esc = vinculo_do_dia(colab.pk, fim, vinculos, celulas=celulas)
            te = esc.tipo_escala if esc else None
            grade_por_data = {}
            if te and (te.hora_inicio or te.tipo_ciclo == "personalizado"):
                try:
                    grade = remapear_na_regua(
                        grade_da_celula(
                            colab, ini, fim,
                            celulas={data: cel for (_, data), cel in celulas.items()},
                            escalas=escalas,
                        ),
                        colaborador_id=colab.pk,
                    )
                    clipar_grade_janela(grade, fim, hoje, ini)
                    grade_por_data = {linha["data"]: linha for linha in grade["dias"]}
                except AtaAgregadaSemMarcos:
                    lo, hi = limites_das_batidas_da_apuracao(ini, fim)
                    batidas = list(batidas_apuraveis(colab, lo, hi))
                    grade = grade_espelho_janela(
                        colab, batidas, ini, fim, hoje=hoje, floor=ini, agora=agora,
                    )
                    grade_por_data = {
                        fim - timedelta(days=i): linha
                        for i, linha in enumerate(grade["dias"])
                    }

            for dia in linhas:
                linha = grade_por_data.get(dia.celula.data)
                if linha is None or linha.get("futuro") or linha.get("fora_janela"):
                    registrar(totais, "sem_grade", dia, competencias, data_base)
                    continue
                exibido = linha.get("minutos_previstos")
                if exibido is None:
                    registrar(totais, "sem_minuto_na_grade", dia, competencias, data_base)
                    continue
                medidas = {"grade": exibido, "grade_menos_juiz": exibido - dia.juiz}
                registrar(totais, "comparadas", dia, competencias, data_base, **medidas)
                if exibido != dia.juiz:
                    registrar(totais, "divergentes", dia, competencias, data_base, **medidas)

    return resumir(totais, competencias, (
        "comparadas", "divergentes", "fora_janela_do_cartao",
        "sem_grade", "sem_minuto_na_grade",
    ), "grade_menos_juiz")


# E | app/folha/export.py:668–706 | app/ponto/services/fechamento.py:1827–1847
# app/ponto/janelas.py:72–75 | app/docs/CORTES.md:538
def bloco_e(competencias, data_base, futuro_ate):
    from folha.export import competencia_entregue

    totais = defaultdict(Contagem)
    entregas = {}
    for colab, _, dias in universo(competencias, data_base, futuro_ate):
        for dia in dias:
            _, pausa = pausa_do_corte(dia)
            delta = delta_do_corte(dia, pausa)
            if not delta:
                continue
            ano, mes = dia.competencia
            chave = (colab.empresa_id, mes, ano)
            if chave not in entregas:
                entregas[chave] = competencia_entregue(*chave)
            grupo = "exportada" if entregas[chave] else "sem_exportacao_vigente"
            registrar(
                totais, grupo, dia, competencias, data_base,
                corte=dia.bruto - pausa, juiz_menos_corte=delta,
            )
    return resumir(
        totais, competencias, ("exportada", "sem_exportacao_vigente"), "juiz_menos_corte"
    )


ARGUMENTOS = (COMPETENCIAS, DATA_BASE, FUTURO_ATE)
rodar("A", bloco_a, 60, *ARGUMENTOS)
rodar("B", bloco_b, 60, *ARGUMENTOS)
rodar("C", bloco_c, 100, *ARGUMENTOS)
rodar("D", bloco_d, 275, *ARGUMENTOS)
rodar("E", bloco_e, 75, *ARGUMENTOS)
print("SONDA_COMPLETA")
```

- **A** conta as células que chegam ao fallback com vínculo, trabalho e duas bordas. Usei 12/12 como data-base do molde. As competências são integrais e o total de futuras pode sobrepor dezembro. O total geral deduplica essa sobreposição. O número na cópia e a decisão `PAREI` estão [nao verificado]. `app/docs/CORTES.md:538`, `app/ponto/janelas.py:22`, `app/escala/utils.py:2421`, `app/escala/models.py:1263`
- **B** conta as cinco classes de pausa do template. Para zero explícito, usei o zero persistido. A intenção de um override sem par e sem esse zero fica [nao verificado]. `app/escala/models.py:268`, `app/escala/models.py:313`, `app/

[truncado em 20000 de 21223 caracteres]

## 13/12 18:10 · sessao 846dcc6b3218 · RC1-1-AUSENCIA-SEM-COMPROVANTE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite e o RED-CERTO, depois opus | onde: app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:4

- **D1.** O campo agora diz “Sem comprovante, o pedido é recebido e fica aguardando o documento.” [app/ponto/models.py:588](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/models.py:588)
- **D2.** A `0080` depende da `0079_alter_batida_origem_s84` e contém um único `AlterField` para registrar o novo `help_text`, com `default=False`. [app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6)
- **D3.** O diff se limita ao campo, à migration e ao teste. O serviço recebe em `aguardando_documento`, calcula o prazo e, ao receber o anexo, passa a `aguardando_decisao`, estado contado na fila do DP. [Criação](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/services/ausencia.py:475) · [Anexo](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/services/ausencia.py:1034) · [Fila do DP](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/services/ausencia.py:1139) [nao verificado]
- **D4.** O teste cadastra um tipo que exige documento, chama `criar_ausencia` em 23/06/2026 e confere o estado gravado e o prazo de 30/06/2026. Depois chama `anexar_documento` com armazenamento em memória, relê o pedido e confere o estado do DP e a frase exata do campo. [app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:18](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:18) [nao verificado]

**Verificação local.** A compilação dos três arquivos e `git diff --check` passaram. Na sonda sem banco, com persistência, storage e auditoria simulados, a base falhou pela frase antiga, a cura passou e os quatro mutantes falharam pelas asserções abaixo. Os quatro patches passaram individualmente por `git apply --check` na raiz da cópia. [Teste exercitado](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:20) [nao verificado]

**Pendências e dúvidas.** A execução direta parou no import de `django.core`. A suite com Django e banco, o SQL efetivo da migration e a certificação pelo Code e pelo opus ficam [nao verificado]. A aparência no app nativo e o alcance do texto em produção ficam [nao verificado]. [Import que bloqueou a execução](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:4) [nao verificado]

### RED e mutantes independentes

**Texto.** O RED da base e o mutante falham na comparação do `help_text` porque ambos trazem “Recusa o lancamento sem comprovante anexado.” [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:50)

```diff
diff --git a/app/ponto/models.py b/app/ponto/models.py
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -587,3 +587,3 @@
     exige_documento = models.BooleanField(default=False,
-        help_text='Sem comprovante, o pedido é recebido e fica aguardando o documento.')
+        help_text='Recusa o lancamento sem comprovante anexado.')
     bloqueia_ponto = models.BooleanField(default=False,
```

**Recebimento.** O mutante restaura a recusa por falta de documento. O teste falha com “O pedido sem comprovante deveria ser recebido: Documento obrigatorio”. [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:36) [nao verificado]

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -942,3 +942,3 @@
     if tipo in TIPOS_EXIGEM_DOC:
-        return 'aguardando_documento', True
+        raise AusenciaInvalida('Documento obrigatorio')
     return 'aguardando_decisao', False
```

**Prazo.** O mutante desliga o cálculo do prazo no ramo que recebe o pedido. O teste encontra `None` onde espera 30/06/2026. [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:40) [nao verificado]

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -942,3 +942,3 @@
     if tipo in TIPOS_EXIGEM_DOC:
-        return 'aguardando_documento', True
+        return 'aguardando_documento', False
     return 'aguardando_decisao', False
```

**Entrega ao DP.** O mutante grava o anexo e suprime a transição. O teste encontra `aguardando_documento` onde espera `aguardando_decisao`. [Asserção](/home/ronald/wt-codex-rc1-1-ausencia-sem-comprovante-180600/app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:48) [nao verificado]

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1033,5 +1033,2 @@
             antes={'documento': _nome_antes}, depois={'documento': getattr(ausencia.documento, 'name', None)})
-    if ausencia.status == 'aguardando_documento':
-        mudar_estado(ausencia, 'aguardando_decisao', por=por,
-                     motivo='documento anexado', request=request)
     return ausencia
```

## 13/12 18:10 · sessao f820c209b256 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o selo do calendário e a suíte integral | onde: app/ponto/motor_calculo_v2.py:2662

A he_c39 tirava a foto na primeira pergunta, depois do juiz. Agora `calcular_mes` limpa a foto e a empresa da apuração anterior, usa a margem existente quando há batida após `data_fim` e lê `DecisaoHE` uma vez, antes do juiz, se a empresa tem janela na borda do lote. Uma gravação posterior à foto vale na próxima apuração. `x_vermelhos_he_c41.txt:9` · `app/ponto/janelas.py:9` · `app/ponto/motor_calculo_v2.py:2617` · `app/ponto/motor_calculo_v2.py:2653` · `app/ponto/motor_calculo_v2.py:2700`

As três perguntas passam pela mesma guarda de empresa. Os leitores são a retenção C9, o bloqueio sem previsto e a janela do par. O bloqueio sem previsto também lê o mapa diretamente na guarda de folga-feriado. A falha continua protegida por savepoint e rende um aviso por dia consultado. Fora de `calcular_mes`, a he_c39 repete a pergunta e espera `desconhecida` sem duplicar avisos. A he_c42 pergunta pela data da virada e espera `autorizado` da foto já carregada, sem nova consulta. `app/ponto/motor_calculo_v2.py:1630` · `app/ponto/motor_calculo_v2.py:1651` · `app/ponto/motor_calculo_v2.py:1671` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/motor_calculo_v2.py:1767` · `app/ponto/motor_calculo_v2.py:1837` · `app/ponto/tests/test_par_pelo_turno_he_c39.py:86` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:83`

**Calendário.** O vínculo da apuração chega com tipo de escala e posto/município. Colaborador e empresa ficam fora dessa carga. A leitura estática da rota dá **+2 consultas de cadastro** com o vínculo sem cache, uma para `vínculo.colaborador` e outra para `colaborador.empresa`. A fixture tem janela desligada, então são **zero consultas a `DecisaoHE`**. Com as 53 da sonda, a projeção é 55, igual ao teto. SQL da rota nesta cópia [nao verificado]. `app/ponto/services/espelho.py:1030` · `app/escala/alimentacao.py:154` · `app/ponto/motor_calculo_v2.py:1615` · `app/colaboradores/models.py:58` · `app/core/tests/test_selo_performance.py:257` · `app/core/tests/test_selo_performance.py:288` · `x_diagnostico.txt:5`

**Verificação local.** Passaram 67 testes em memória com interfaces Django simuladas, incluindo `g08` sem edição, os três casos da he_c39, os cinco da he_c42, as catracas e as regressões de feriado. Na base, quatro casos da he_c42 falharam pelas asserções esperadas. O controle sem janela já passava na base e falhou com o mutante que remove a guarda. Suíte integral, mypy, C30c até a lavra, rollback em banco e totais de folha em produção [nao verificado]. A certificação fica com Code e opus. `app/ponto/tests/test_par_pelo_turno_he_c29.py:148` · `app/ponto/tests/test_par_pelo_turno_he_c39.py:33` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:33` · `app/core/tests/test_medida_turno_do_par.py:571` · `app/ponto/tests/test_feriado_l097_c11.py:172` · `app/ponto/tests/test_par_pelo_turno_he_c25.py:199`

### Mutantes independentes

Cada patch passou em `git apply --check` a partir da raiz da cópia. Executado isoladamente em memória, cada um derrubou o teste indicado pela asserção da regra. `app/ponto/tests/test_par_pelo_turno_he_c42.py:33`

**A. Foto depois do juiz.** O juiz encontra zero consultas. `app/ponto/tests/test_par_pelo_turno_he_c42.py:37`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2661,4 +2661,2 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
-            self._carregar_decisoes_he()
         self._janela_fora_por_l084 = []   # dias que a L-084 tirou da janela (o (a) do DIFF)
@@ -2701,2 +2699,4 @@
                                             escala_colaborador, colaborador_id)
+        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
+            self._carregar_decisoes_he()
         batidas_limpas = self.remover_duplicatas(batidas)
```

**B. Foto na primeira pergunta.** A primeira apuração concede 270 minutos em vez de 240. `app/ponto/tests/test_par_pelo_turno_he_c42.py:57`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1652,2 +1652,4 @@
         """Lê a foto da apuração e registra a falha no dia que a consultou."""
+        if self._he_decisoes is None and self._falha_decisoes_he is None:
+            self._carregar_decisoes_he()
         if self._falha_decisoes_he:
@@ -2661,4 +2663,2 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
-            self._carregar_decisoes_he()
         self._janela_fora_por_l084 = []   # dias que a L-084 tirou da janela (o (a) do DIFF)
```

**C. Leitura sem guarda.** A empresa sem janela faz uma consulta. `app/ponto/tests/test_par_pelo_turno_he_c42.py:67`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2661,4 +2661,3 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
-            self._carregar_decisoes_he()
+        self._carregar_decisoes_he()
         self._janela_fora_por_l084 = []   # dias que a L-084 tirou da janela (o (a) do DIFF)
```

**D. Vigência limitada a `data_fim`.** A saída da virada continua no par, mas a foto esperada fica ausente. `app/ponto/tests/test_par_pelo_turno_he_c42.py:82`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2661,3 +2661,3 @@
                 limite_da_foto += MARGEM_BATIDAS_APURACAO
-        if self._empresa_da_janela_do_dia(limite_da_foto) is not None:
+        if self._empresa_da_janela_do_dia(data_fim or limite_da_foto) is not None:
             self._carregar_decisoes_he()
```

**E. Empresa reaproveitada.** O segundo colaborador chega ao juiz sem a foto da sua empresa com janela. `app/ponto/tests/test_par_pelo_turno_he_c42.py:103`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2652,4 +2652,2 @@
         # entre colaboradores levaria a extra de um para o dia do outro.
-        self._empresa_da_janela = None
-        self._janela_lida = False
         # P12: a busca inclui a borda da apuração quando há marca após o último dia.
```

## 13/12 18:08 · sessao a2b5c3b8e6a4 · - · - · origem=Ronald (tmux)

D pode comparar diretamente `minutos_previstos` da grade escolhida pelo espelho com o juiz. Na competência, o espelho remapeia `grade_da_celula`, que lê primeiro o previsto da ata e usa o juiz se a ata não o trouxe. Uma ata agregada que impede o remap faz a janela inteira cair em `grade_espelho_janela`. A seleção exige a escala da ponta da janela e pode depender de atas de células fora de A. `app/ponto/services/espelho.py:490–538,539–583` `app/escala/services/leitor_celula.py:418–436,487–511,525–552`

Para reproduzir o cartão PDF, determine a ponta com `ate_ontem(fim, hoje=hoje)`. No fallback, forneça ao builder `list(batidas_apuraveis(colab, *limites_das_batidas_da_apuracao(ini, fim)))`, extraia as datas por `fim - i` e trate a chave ausente como comparação indisponível. A saída do template HTML são os marcos da grade, e o total previsto do PDF vem do próprio juiz. O número D compara os minutos na fonte diária da apresentação. `app/relatorios/pdf_espelho.py:194,237–256` `app/relatorios/cartao_pela_celula.py:37–39` `app/ponto/services/espelho.py:685–695,1057–1058,1314–1321` `app/escala/utils.py:1944–1956,2484–2503` `app/templates/ponto/espelho.html:231–237`

Em E, `competencia_do_dia_entregue(dia, empresa, memo={})` converte a data na competência oficial da empresa e consulta `competencia_entregue(empresa_id, mes, ano)`, que devolve a presença de TXT vigente e válido. `app/chamados/services/vigia_fio.py:839–861` `app/folha/export.py:668–706`

## 13/12 18:08 · sessao 145383ceaceb · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda no shell Django da cópia de ensaio | onde: app/chamados/models.py:727

```python
# Shell Django da cópia de ensaio. Execução e duração [nao verificado].
import sys

sys.dont_write_bytecode = True

import logging
import signal
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from time import monotonic
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.janelas import janela_atual, janela_fechamento


COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
HOJE = date(2026, 12, 12)
AGORA = timezone.make_aware(datetime.combine(HOJE, time.max))
UM_DIA = timedelta(days=1)
NV = "[nao verificado]"


class TempoSonda(BaseException):
    pass


class SaidaDescartada:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def interromper(_sinal, _quadro):
    raise TempoSonda()


def rodar(nome, sonda, segundos):
    inicio = monotonic()
    print(f"SONDA_INI {nome}", flush=True)
    try:
        restante = min(segundos, LIMITE - monotonic())
        if restante <= 0:
            raise TempoSonda()
        if connection.vendor != "postgresql" or connection.in_atomic_block:
            raise RuntimeError()

        anterior = signal.signal(signal.SIGALRM, interromper)
        nivel = logging.root.manager.disable
        saida = SaidaDescartada()
        try:
            logging.disable(sys.maxsize)
            signal.setitimer(signal.ITIMER_REAL, restante)
            with redirect_stdout(saida), redirect_stderr(saida):
                with transaction.atomic():
                    with connection.cursor() as cursor:
                        cursor.execute(
                            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                        )
                        cursor.execute("SET LOCAL statement_timeout = '8s'")
                    with patch.object(timezone, "now", new=lambda: AGORA):
                        resultado = sonda()
                    transaction.set_rollback(True)
        finally:
            signal.setitimer(signal.ITIMER_REAL, 0)
            signal.signal(signal.SIGALRM, anterior)
            logging.disable(nivel)
    except (Exception, TempoSonda) as erro:
        quadro = erro.__traceback__
        while quadro.tb_next is not None:
            quadro = quadro.tb_next
        arquivo = quadro.tb_frame.f_code.co_filename
        prefixo, separador, relativo = arquivo.rpartition("/app/")
        arquivo = f"app/{relativo}" if separador else arquivo.rsplit("/", 1)[-1]
        resultado = {
            "erro": type(erro).__name__,
            "onde": f"{arquivo}:{quadro.tb_lineno}",
        }
    print({"obra": nome, **resultado}, flush=True)
    print(f"SONDA_FIM {nome} {monotonic() - inicio:.3f}s", flush=True)


# app/ponto/janelas.py:66 e :72, app/folha/export.py:668.
def competencia_do_dia(empresa, dia):
    if dia is None:
        return None
    fim = janela_atual(dia, empresa)[1]
    return fim.month, fim.year


class Placar:
    def __init__(self, classes, *, com_minutos=False):
        self.classes = classes
        self.com_minutos = com_minutos
        self.linhas = defaultdict(list)
        self.exportadas = {}

    def somar(self, empresa_id, comp, classe, cid, dia, *, unidade=None, minutos=0):
        if comp is None:
            faixa = NV
        else:
            chave = (empresa_id, *comp)
            if chave not in self.exportadas:
                self.exportadas[chave] = competencia_entregue(*chave)
            faixa = "exportada" if self.exportadas[chave] else "nao_exportada"
        unidade = (cid, dia) if unidade is None else unidade
        self.linhas[comp, faixa, classe].append((cid, dia, unidade, minutos))

    def resumo(self, comp, faixa, classe):
        linhas = self.linhas.get((comp, faixa, classe), ())
        pares = {(cid, dia) for cid, dia, _, _ in linhas
                 if cid is not None and dia is not None}
        resultado = {
            "colaboradores": len({cid for cid, _, _, _ in linhas if cid is not None}),
            "dias": len({dia for _, dia in pares}),
            "colab_dias": len(pares),
            "ocorrencias": len({unidade for _, _, unidade, _ in linhas}),
        }
        if self.com_minutos:
            resultado["minutos"] = round(sum(m for _, _, _, m in linhas), 2)
        return resultado

    def resultado(self, **extra):
        por_competencia = {
            f"{mes:02d}/{ano}": {
                faixa: {classe: self.resumo((mes, ano), faixa, classe)
                        for classe in self.classes}
                for faixa in ("exportada", "nao_exportada")
            }
            for mes, ano in COMPETENCIAS
        }
        if any(comp is None for comp, _, _ in self.linhas):
            por_competencia["sem_data_do_fato"] = {
                NV: {classe: self.resumo(None, NV, classe) for classe in self.classes}
            }
        return {**extra, "por_competencia": por_competencia}


# app/colaboradores/models.py:40, :44, :45 e :321.
def empresa_amostra(*, rollout=False):
    from colaboradores.models import Empresa

    empresas = Empresa.objects.filter(ativa=True).order_by("pk")
    if rollout:
        empresas = empresas.filter(em_rollout=True)
    empresa = empresas.filter(pk=2).first() or empresas.first()
    if empresa is None:
        raise LookupError()
    return empresa


# app/escala/services/cadastro_realidade.py:931 e :1245.
def lista_do_admin(empresa):
    from escala.services.cadastro_realidade import dias_na_lista, lista

    return dias_na_lista(lista(
        HOJE, empresas={empresa.pk}, agora=AGORA, falha_da_c5_sobe=True,
    ))


# app/chamados/models.py:53, :686, :727, :770 e :1927.
# app/chamados/juizes.py:90, app/ponto/supra_juiz.py:688, :754 e :777.
# app/ponto/management/commands/supra_juiz.py:153 e :205.
# app/chamados/reconciliador.py:442, :609 e :647.
# app/ponto/services/justificativa.py:282 e :317, app/ponto/models.py:163 e :177.
def o168():
    from django.db.models import Exists, OuterRef, Q

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dia_do_fato, pergunta_viva
    from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
    from chamados.reconciliador import retencao_da_retratacao
    from chamados.services.materializacao import pergunta_em_voo
    from escala.models import CelulaDia
    from escala.services.regeneracao import janelas_de_regeneracao
    from ponto.models import Justificativa
    from ponto.services.justificativa import pendentes_do_vinculo
    from ponto.supra_juiz import (
        com_perguntas_da_conversa_csf, perguntas_que_seguram_csf, pode_executar_csf,
    )

    placar = Placar((
        "legados_com_resposta_sem_veredito", "legados_que_passam",
        "pais_legados_com_resposta_sem_veredito", "pais_legados_que_passam",
        "justificativas_candidatas_csf", "justificativas_fix_a_portas_em_seco",
        "justificativas_fix_a_depende_da_baixa", "justificativas_fix_a_retidas_em_seco",
    ))
    vivos = ChamadoColaborador.objects.filter(
        status_local__in=VIVOS, criado_em__lte=AGORA,
    ).select_related("colaborador__empresa", "celula").order_by("pk")
    pais = DisputaSupervisao.objects.filter(chamado_id=OuterRef("pk"))
    legados = com_perguntas_da_conversa_csf(
        vivos.exclude(categoria="disputa_supervisao").annotate(e_pai=Exists(pais))
    ).filter(Q(e_pai=True) | Q(_tem_perguntas_csf=True))

    pendentes = Justificativa.objects.filter(status="pendente").order_by()
    candidatos = vivos.filter(modulo_origem__in=FURO_MODULES).filter(
        Q(pk__in=pendentes.values("chamado_origem_id"))
        | Q(justificativa_relacionada_id__in=pendentes.values("pk"))
    )
    janelas = lru_cache(maxsize=128)(janelas_de_regeneracao)

    # app/chamados/models.py:770 e :3150. Dentro do atomic, elimina só a
    # aquisição de trava para a consulta reconciliaria() na cópia de ensaio.
    def reconciliaria(ch):
        with patch.object(PerguntaDisputa, "trava_na_ordem", new=lambda *a, **kw: None):
            return ch.reconciliaria(agora=AGORA)

    for ch in legados.iterator(chunk_size=200):
        empresa = ch.colaborador.empresa
        dia = dia_do_fato(ch)
        comp = competencia_do_dia(empresa, dia)
        if dia is not None and (dia > HOJE or comp not in COMPETENCIAS):
            continue
        respostas = perguntas_que_seguram_csf(ch, agora=AGORA)
        if not respostas:
            continue
        passa = reconciliaria(ch)
        classes = ["legados_com_resposta_sem_veredito"]
        if passa:
            classes.append("legados_que_passam")
        if ch.e_pai:
            classes.append("pais_legados_com_resposta_sem_veredito")
            if passa:
                classes.append("pais_legados_que_passam")
        for classe in classes:
            placar.somar(empresa.pk, comp, classe, ch.colaborador_id, dia, unidade=ch.pk)

    for ch in candidatos.iterator(chunk_size=200):
        empresa = ch.colaborador.empresa
        dia = dia_do_fato(ch, fortes=True)
        comp = competencia_do_dia(empresa, dia)
        if comp not in COMPETENCIAS or dia > HOJE:
            continue
        celula = ch.celula
        if celula is None or celula.data != dia or celula.colaborador_id != ch.colaborador_id:
            celula = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=dia).first()
        if not pode_executar_csf(
            ch, celula, agora=AGORA, janelas_regen=lambda: janelas(ch.colaborador_id),
        ):
            continue
        justificativas = pendentes_do_vinculo([ch])
        if not justificativas:
            continue
        if retencao_da_retratacao(ch, via_reconciliar=True, agora=AGORA) is not None:
            classe = "justificativas_fix_a_retidas_em_seco"
        elif any(
            p.celula_id == celula.pk and p.data_evento == celula.data
            and not pergunta_em_voo(p.pk) and pergunta_viva(p, agora=AGORA)
            for p in ch._ancoradas(agora=AGORA)
        ):
            classe = "justificativas_fix_a_depende_da_baixa"
        elif reconciliaria(ch):
            classe = "justificativas_fix_a_portas_em_seco"
        else:
            classe = "justificativas_fix_a_retidas_em_seco"
        for j in justificativas:
            for grupo in ("justificativas_candidatas_csf", classe):
                placar.somar(empresa.pk, comp, grupo, j.colaborador_id, dia, unidade=j.pk)
    return placar.resultado(
        dias_do_item_4="dia_do_fato_do_chamado_csf",
        rejeicoes_efetivas_do_item_4=NV,
    )


# app/ponto/management/commands/pautas_discordantes.py:55 e :69.
# app/ponto/services/pautas_dos_discordantes.py:38, :104, :115, :147 e :187.
# app/pautas/models.py:57, :77 e :89, app/pautas/services.py:382.
def o178():
    from pautas.models import Pauta
    from ponto.management.commands.pautas_discordantes import Command
    from ponto.services import pautas_dos_discordantes as produtor

    empresa = empresa_amostra()
    apurador = Command()
    classes = (
        "alvo", "alvo_sem_pauta", "pautas_com_alvo", "pautas_sem_prazo",
        "pautas_sem_leitura", "pautas_sem_prazo_e_sem_leitura",
        "pautas_vencidas_sem_leitura", "pautas_legadas_sem_alvo",
        "legadas_sem_prazo_e_sem_leitura", "sem_leitura_do_juiz", "estrutura",
    )
    placares = {dono: Placar(classes) for dono in (*produtor.DONOS_DE_PAUTA, "indeterminado")}

    for comp in COMPETENCIAS:
        mes, ano = comp
        sem_leitura = []
        apurado = apurador.apurar(mes, ano, [empresa.pk], HOJE, agora=AGORA, sem_leitura=sem_leitura)
        alvo_completo, _ = produtor.alvo_da_apuracao(apurado)
        ate_o_corte = [it for it in apurado if it["data"] <= HOJE]
        alvo, estrutura = produtor.alvo_da_apuracao(ate_o_corte)
        sem_destino = placares["indeterminado"]
        for it in sem_leitura:
            if it["data"] <= HOJE:
                sem_destino.somar(empresa.pk, comp, "sem_leitura_do_juiz",
                                  it["colaborador_id"], it["data"])
        if estrutura:
            for it in ate_o_corte:
                if it["dono"] not in produtor.DONOS_DE_PAUTA:
                    sem_destino.somar(empresa.pk, comp, "estrutura", it["colaborador_id"], it["data"])

        ancora = f"{empresa.pk}:{ano:04d}-{mes:02d}"
        pautas = defaultdict(list)
        for p in Pauta.objects.vivas().filter(
            ancora_tipo=produtor.ANCORA, destinatario_departamento=produtor.DEPARTAMENTO,
            texto__startswith=produtor.MARCADOR, ancora_id=ancora, criado_em__lte=AGORA,
        ).only("texto", "lido_em", "prazo").iterator(chunk_size=200):
            pautas[produtor._chave_do_texto(p.texto)].append(p)

        for chave, it in alvo.items():
            placar = placares[it["dono"]]
            cid = it["colaborador_id"]
            for dia in it["datas"]:
                placar.somar(empresa.pk, comp, "alvo", cid, dia, unidade=chave)
                if not pautas.get(chave):
                    placar.somar(empresa.pk, comp, "alvo_sem_pauta", cid, dia, unidade=chave)
                for p in pautas.get(chave, ()):
                    grupos = ["pautas_com_alvo"]
                    if p.prazo is None:
                        grupos.append("pautas_sem_prazo")
                    if p.lido_em is None:
                        grupos.append("pautas_sem_leitura")
                        if p.prazo is None:
                            grupos.append("pautas_sem_prazo_e_sem_leitura")
                        elif p.prazo < HOJE:
                            grupos.append("pautas_vencidas_sem_leitura")
                    for grupo in grupos:
                        placar.somar(empresa.pk, comp, grupo, cid, dia, unidade=p.pk)

        for chave in pautas.keys() - alvo_completo.keys():
            partes = chave.split()
            dono, cid = "indeterminado", None
            if len(partes) == 4 and partes[2].startswith("col") and partes[2][3:].isdecimal():
                candidato = int(partes[2][3:])
                if (partes[1] in produtor.DONOS_DE_PAUTA
                        and produtor.cabeca(partes[1], candidato, ano, mes) == chave):
                    dono, cid = partes[1], candidato
            for p in pautas[chave]:
                placares[dono].somar(empresa.pk, comp, "pautas_legadas_sem_alvo",
                                     cid, None, unidade=p.pk)
                if p.prazo is None and p.lido_em is None:
                    placares[dono].somar(empresa.pk, comp, "legadas_sem_prazo_e_sem_leitura",
                                         cid, None, unidade=p.pk)
    return {
        "empresa_id": empresa.pk,
        "dias_das_pautas_legadas_sem_alvo": NV,
        "por_dono": {dono: placar.resultado() for dono, placar in placares.items()},
    }


# app/ponto/turnos.py:1848, :3001, :3036 e :3066.
# app/escala/alimentacao.py:301 e :346, app/escala/utils.py:2391.
# app/chamados/services/fabrica_da_celula.py:307 e :317.
def o143():
    from chamados.services.fabrica_da_celula import _pautas_cadastro, pauta_cadastro_existente
    from colaboradores.models import Colaborador
    from escala.alimentacao import vinculos_dos_dias
    from escala.utils import minutos_previstos_do_dia
    from ponto.turnos import batidas_apuraveis, dias_das_batidas_identificadas, janela_com_pad

    empresa = empresa_amostra()
    admin = lista_do_admin(empresa)
    placar = Placar((
        "batida_apuravel_sem_vinculo_do_dia", "na_lista_do_admin",
        "com_pauta_de_cadastro", "com_pauta_de_cadastro_com_prazo",
        "com_outro_dia_previsto_ate_o_corte",
    ))
    sem_dia = 0
    for comp in COMPETENCIAS:
        ini, fim = janela_fechamento(*comp, empresa)
        fim = min(fim, HOJE)
        if ini > fim:
            continue
        pad_ini, pad_fim = janela_com_pad(ini, fim)
        lo = timezone.make_aware(datetime.combine(pad_ini, time.min))
        hi = timezone.make_aware(datetime.combine(pad_fim, time.max))
        batidas = list(batidas_apuraveis(None, lo, hi).filter(colaborador__empresa=empresa)
                       .only("colaborador").iterator(chunk_size=1000))
        dias = dias_das_batidas_identificadas(batidas)
        sem_dia += sum(dia is None for dia in dias.values())
        pares = {(b.colaborador_id, dias[b.pk]) for b in batidas
                 if dias[b.pk] is not None and ini <= dias[b.pk] <= fim}
        afetados = {par for par, vinculo in vinculos_dos_dias(pares).items() if vinculo is None}
        colabs = Colaborador.objects.in_bulk({cid for cid, _ in afetados})
        pautas_com_prazo = defaultdict(list)
        for ancora, feito, cancelado in _pautas_cadastro(vivas=False).filter(
            ancora_id__in=[str(cid) for cid in colabs], prazo__isnull=False,
        ).values_list("ancora_id", "feito_em", "cancelado_em"):
            fechou = cancelado or feito
            pautas_com_prazo[ancora].append(timezone.localdate(fechou) if fechou else None)

        @lru_cache(maxsize=None)
        def dias_previstos(cid):
            colab = colabs[cid]
            return {dia for n in range((fim - ini).days + 1)
                    if minutos_previstos_do_dia(colab, dia := ini + n * UM_DIA) > 0}

        for cid, dia in sorted(afetados):
            classes = ["batida_apuravel_sem_vinculo_do_dia"]
            if (cid, dia.isoformat()) in admin:
                classes.append("na_lista_do_admin")
            if pauta_cadastro_existente(cid, dia):
                classes.append("com_pauta_de_cadastro")
                if any(fechou is None or fechou >= dia for fechou in pautas_com_prazo[str(cid)]):
                    classes.append("com_pauta_de_cadastro_com_prazo")
            if dias_previstos(cid) - {dia}:
                classes.append("com_outro_dia_previsto_ate_o_corte")
            for classe in classes:
                placar.somar(empresa.pk, comp, classe, cid, dia)
    return placar.resultado(empresa_id=empresa.pk, batidas_sem_dia_no_mapa=sem_dia)


# app/ponto/services/furos_sem_cobranca.py:38, :54, :76 e :108.
# app/ponto/services/afastado_avisa.py:20, app/ponto/turnos.py:2866.
# app/ponto/management/commands/e6_oraculo.py:124 e :182.
# app/escala/services/cadastro_realidade.py:1245.
def o125():
    from colaboradores.models import Colaborador, Empresa
    from ponto import janelas
    from ponto.management.commands.e6_oraculo import InsumosDoDono
    from ponto.services import afastado_avisa, furos_sem_cobranca as vigia

    empresa = empresa_amostra(rollout=True)
    admin = lista_do_admin(empresa)
    placar = Placar((
        "cadastro_fora_da_lista", "batida_sem_chamado_vivo",
        "batida_pergunta_ao_colab", "batida_supervisao_sem_push",
    ))
    filtrar_empresa = Empresa.objects.filter
    afastado_real = afastado_avisa.afastado_na_batida

    def restringir_empresas(*args, **kwargs):
        consulta = filtrar_empresa(*args, **kwargs)
        if not args and kwargs == {"em_rollout": True}:
            return consulta.filter(pk=empresa.pk)
        return consulta

    def afastado_no_corte(colaborador, dia=None):
        return afastado_real(colaborador, dia=dia or HOJE)

    for comp in COMPETENCIAS:
        ini, fim = janela_fechamento(*comp, empresa)
        ate = min(fim, HOJE)
        if ini > ate:
            continue
        hoje_do_vigia = ate + UM_DIA

        # app/ponto/services/furos_sem_cobranca.py:54. Alimenta a janela
        # pedida mantendo a borda exclusiva de hoje e os filtros do vigia.
        def janela_do_vigia(data, emp=None):
            if data == hoje_do_vigia and getattr(emp, "pk", emp) == empresa.pk:
                return ini, fim
            return ja

[truncado em 20000 de 24881 caracteres]

## 13/12 18:08 · sessao 2e887188a76b · - · - · origem=Ronald (tmux)

E deve chamar `folha.export.competencia_entregue(empresa_id, mes, ano)` e memorizar o resultado por tripla durante o bloco. Esse juiz lê o TXT vigente da empresa e fundamenta o marco `exportada`. O valor individual efetivamente exportado fica [nao verificado]. `app/folha/export.py:668–706`, `app/ponto/services/fechamento.py:1827–1847`.

`folha.export.janela_competencia(empresa, mes, ano)` devolve o recorte conforme o corte da empresa. Para E, `ponto.janelas.janela_atual(dia, empresa)[1]` identifica a competência inclusive para dias de janeiro que pertencem à competência de fevereiro. `app/folha/export.py:47–51`, `app/ponto/janelas.py:22–75`.

O campo `intervalo_duracao_min` tem padrão 60. O cadastro documenta zero persistido como ausência explícita de pausa. Em modo fixo, `pausas_cadastradas()` lê ambos os pares escalares completos, inclusive se apenas o segundo estiver preenchido. O override diário tem precedência conforme `pausas_do_dia`. `app/escala/models.py:93–109`, `app/escala/models.py:268–317`, `app/escala/services/cadastro_tipo.py:231–248`.

O espelho prioriza a grade da célula remapeada e consulta o builder conforme o trecho histórico ou a exceção de ata agregada. O PDF usa o espelho como fonte. `app/ponto/services/espelho.py:530–583`, `app/relatorios/pdf_espelho.py:237–257`.

## 13/12 18:07 · sessao 3c98ce8e944b · - · - · origem=Ronald (tmux)

A deve filtrar `CelulaDia.trabalha=True` e `dna.marcos` nulo ou ausente, carregar todos os vínculos do colaborador, resolver o vínculo pela função real, confirmar as duas bordas e chamar `minutos_previstos_do_dia`. A seleção respeita a geradora e a vigência, inclusive quando a geradora invalida o dia. `app/escala/models.py:1208`, `app/escala/models.py:1263`, `app/escala/models.py:1820`, `app/escala/utils.py:2303`, `app/escala/utils.py:2391`, `app/escala/alimentacao.py:281`.

B e C usam `TipoEscala.pausas_do_dia(data)` para os pares fixos efetivos. Em modo duração, `intervalo_duracao_min` positivo entra no comparador e zero persistido é um marcador explícito. Pausa desconhecida fica separada, com comparador `[nao verificado]`. O delta é o previsto real menos o comparador. `app/escala/models.py:93`, `app/escala/models.py:290`, `app/escala/models.py:335`, `app/escala/tests/test_wizard_intervalo.py:38`, `app/escala/utils.py:2452`.

E deve chamar `folha.export.competencia_entregue(empresa_id, mes, ano)`, com cache por tripla. A função julga TXT vigente e é a origem do campo `exportada` dos marcos da competência. O impacto no conteúdo do TXT fica `[nao verificado]`. `app/folha/export.py:668`, `app/folha/export.py:700`, `app/ponto/services/fechamento.py:1841`.

## 13/12 18:06 · sessao f057e42e6789 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: comprovar os três selos na main | onde: x_laco_m8.md:11

**BLOQUEIA — prova do item 5.** Índice, mapa de juízes e inventário passaram na cópia m9. Os três resultados na main e a produção ficam [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

**Delta conforme.** São exatamente os 138 IDs ausentes da base, literais e únicos, sem seta, seletor ou descrição. São 133 em ATO na ordem do JSON e os cinco previstos em “viraram lei”. Contra a base, são 138 inserções. Contra m8, só mudam as 16 entradas da obra que tinham seta. Texto, números e ordem da base foram preservados. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:533`, `app/docs/CORTES.json:1368`, `x_diff_indice_contra_base.txt:5`, `x_diff_m9.txt:5`

**Leitores.** O selo manteve o resultado ao ler o primeiro trecho entre crases. Inventário e proteção de sítio leem a tabela. A publicação repassa o texto resultante para raspagem. `bin/tests/test_leis_indice.sh:37`, `app/folha/tests/_inventario_bateria.py:139`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/relato.sh:232`

## 13/12 18:04 · sessao dc8bf7ed83d0 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 4 | proximo: medir tolerancia, previsto, TXT e abono em sombra somente leitura | onde: app/docs/CORTES.md:537, app/docs/CORTES.md:538, app/docs/CORTES.md:539, app/docs/CORTES.md:574

Os quatro bloqueios são de **prova para avançar** nos itens RC1-4, RC1-5, RC1-6 e JUSTIFICATIVA. A leitura encontrou divergências no código. Dinheiro errado efetivamente exportado por esses itens fica **[nao verificado]**. A cópia examinada está no diretório `af62b1756b2935d7f1d2c63e5f6565d85823d910`, sem metadados Git para autenticar o hash. Execução de RED, mutantes e sondas nesta leitura **[nao verificado]**. (`app/docs/CORTES.md:537–539`, `app/docs/CORTES.md:574`, `CLAUDE.md:161–167`)

## 1. RC1-1-AUSENCIA-SEM-COMPROVANTE — TEXTO/AVISO

- **Já faz.** Na solicitação do colaborador, tipo que exige documento e chega sem anexo nasce em `aguardando_documento`, com prazo de sete dias. O PWA confirma o recebimento e informa o prazo. A API confirma com ID e publica o estado no GET. O DP tem fila própria e o painel só oferece aprovação quando a peça chega e o estado passa a `aguardando_decisao`. O vencimento encaminha a decisão ao DP. O lançamento administrativo explícito passa `status='aprovada'` e é outra entrada do mesmo escritor. O corte foi cumprido no estado inicial da solicitação, mas o `help_text` ainda diz que o lançamento é recusado. A aparência no app nativo fica **[nao verificado]**. (`app/ponto/services/ausencia.py:475–489`, `:891`, `:926–944`, `:1034–1037`, `:1175–1184`, `app/ponto/views.py:2631–2638`, `:2766–2787`, `app/api/views.py:1777–1837`, `app/templates/ponto/partials/painel_ausencia.html:322`, `app/ponto/models.py:587–588`)
- **Quanto afeta.** Na sombra, use `estado_inicial(tipo, False)` para selecionar os tipos e conte lançamentos sem documento por origem, estado gravado e prazo. Expanda cada intervalo em dias e deduplique por `(colaborador, dia)`. Esse resultado mede casos do fluxo. Quantas pessoas leram o texto, quantas desistiram antes de gravar e se houve dinheiro errado exportado ficam **[nao verificado]**. O abono consulta a cobertura de folha, em fluxo distinto da descrição do campo. (`app/ponto/services/ausencia.py:947–952`, `:1128–1145`, `app/ponto/services/efeito_ausencia.py:48–61`)
- **Origem, lei e censo.** Trocar só o `help_text` por “Sem comprovante, o pedido é recebido e fica aguardando documento”. O proprietário do texto é `TipoAusencia.exige_documento`. O cadastro web exibe o rótulo e grava a flag por `salvar_tipo_ausencia` → `gravar_tipo_ausencia`. O catálogo lê a flag. Para o lançamento, `criar_ausencia` grava e `anexar_documento` entrega a decisão ao DP. O menor diff fica em `app/ponto/models.py` e no selo de texto. O fluxo de ausência é a área da LOST-UPDATE-AUSENCIA, cujo ponto de escrita está no serviço. Nenhum arquivo da PAR entra nesse diff. (`app/docs/CORTES.md:534`, `app/ponto/models.py:587–588`, `app/templates/ponto/partials/painel_tipo_ausencia.html:36`, `app/ponto/views_tipos_ausencia.py:70–94`, `app/ponto/catalogo/ausencias.py:250`, `app/ponto/services/ausencia.py:562`, `:1006–1037`, `:1759–1770`, `app/docs/BACKLOG.md:2665`)
- **RED e mutantes.** Tipo que exige documento, pedido válido sem anexo → recebido, com estado e prazo. Anexar depois → `aguardando_decisao`. O texto do campo deve dizer “aguardando documento”. Mutantes independentes: restaurar “Recusa o lançamento”, fazer o juiz recusar pela falta do anexo e deixar o estado anterior após anexar. (`app/docs/CORTES.md:534`, `app/ponto/services/ausencia.py:475–481`, `:926–944`, `:1034–1037`, `app/ponto/models.py:587–588`)

## 2. RC1-2-VENCENDO-EXCLUI-VENCIDO — FECHA SEM OBRA AGORA

- **Já faz em parte.** `status_de_periodo` dá `vencido` quando há saldo, a aquisição terminou e o limite passou. `vencendo` exige `adquirido` pelo juiz, então hoje e `+60` entram e ontem sai. O KPI do DP e as pílulas de saldo usam esse juiz. A lista “Vencendo” e `periodos_vencendo` usam `adquirido` gravado e só o limite superior. Um período defasado pode aparecer na lista embora o juiz já diga `vencido`. Na API geral, ele pode até sair em `quais_vencem` marcado `ja_vencido=true`. A ficha individual também usa a lista. O cron envia alertas de vencido em classe própria. O corte está pendente nessas listas. (`app/ferias/models.py:88–104`, `:228–230`, `:255–261`, `app/ferias/views.py:37–39`, `:64–67`, `app/ferias/services.py:256–270`, `app/api/views_mensageria.py:908–919`, `:952–961`, `:1053`, `:1103–1108`, `app/ferias/management/commands/alertar_ferias_vencendo.py:32–58`, `app/docs/CORTES.md:535`)
- **Quanto afeta.** A sonda anexada registrou **0 vencidos entre 28 períodos em três empresas**. O gatilho registrado é **10 colaboradores distintos** na mesma sonda. Para repetir, congele `hoje`, compare os IDs da lista do DP e de `periodos_vencendo` com `vencendo` e `status_de_periodo`, e publique períodos, colaboradores distintos, datas-limite e dias de atraso, por empresa. Conte também os erros de inclusão que o juiz classifica como `concedido` ou `em_curso`. Dinheiro errado exportado **[nao verificado]**. (`app/docs/BACKLOG.md:769`, `app/ferias/views.py:64–67`, `app/ferias/services.py:256–270`, `app/ferias/models.py:88–104`)
- **Origem, lei e eventual diff.** Se o gatilho abrir, faça o serviço de lista e as duas listas do DP consumirem a classificação por `vencendo` e `status_de_periodo`, preservando recortes, ordem e limite. O censo direto do filtro inclui KPI/listas, propriedade de saldo e seção do DP, API geral e individual e os avisos com cálculo próprio de `situacao.py`. O escritor de status é `sincronizar_status_periodo`, chamado também pelo cron. A cura é de leitura em `ferias/services.py`, `ferias/views.py` e nos leitores que ainda classificam por conta própria. Inclua `api/views_mensageria.py` se o payload passar a expor a classe vencida à parte. Aplicam-se o corte RC1-2 e a fonte única da L-002. Nenhum arquivo das duas obras concorrentes é necessário para esse filtro. (`app/ferias/views.py:37–39`, `:64–67`, `:840–841`, `app/ferias/models.py:155–158`, `:228–230`, `app/ferias/services.py:256–270`, `:367–400`, `app/ferias/situacao.py:193–217`, `app/api/views_mensageria.py:908`, `:1053`, `app/ferias/management/commands/alertar_ferias_vencendo.py:32`, `app/docs/LEIS.md:60`, `app/docs/CORTES.md:535`)
- **RED e mutantes para a reabertura.** Adquirido gravado com saldo e limite ontem → só “Vencidas”. Mesmo período com limite hoje, `+60` e `+61` → “Vencendo”, “Vencendo” e fora da janela, respectivamente. Saldo zero → `concedido`. Mutantes: filtrar só pelo status gravado, excluir o dia de hoje ou trocar `<= 60` por `< 60`, e ignorar o saldo. (`app/ferias/models.py:96–104`, `:255–261`, `app/docs/CORTES.md:535`)

## 3. RC1-3-FRACAO-14 — FECHA SEM OBRA

- **Já faz.** A tela de agendamento do DP diz “até 3 frações; ao menos uma com 14 dias ou mais”. O agendamento individual e em lote chega ao mesmo escritor, que consulta a validação sob trava. `AgendamentoFerias.clean` consulta `violacoes_de_fracionamento`; `[20,10]` passa, `[13,10]` viola `par1`, e `[14,5,5,6]` viola o máximo de três. `[14,2]` passa nesse juiz. A situação de férias publica avisos, inclusive pela mensageria. Aprovar uma solicitação tenta materializar o agendamento com `full_clean` e devolve aviso se a materialização falhar. A remarcação tem porta própria, com saldo e troca de janela. (`app/templates/ferias/agendar.html:10`, `app/ferias/views.py:260`, `:315–339`, `:690`, `app/ferias/services.py:321–331`, `:563–596`, `:711–747`, `:775–809`, `app/ferias/models.py:264–273`, `:354–378`, `app/ferias/situacao.py:219–231`, `app/api/views_mensageria.py:776–826`)
- **Lei, medida e origem.** O texto e o relato pedidos já estão atendidos. O corte posterior manteve a cobrança dos cinco dias na FRAC5, fora deste RC. Para dimensionar essa outra obra, agrupe agendamentos não cancelados por período e passe as frações ao juiz real. Conte períodos, colaboradores e dias de gozo das frações abaixo de cinco, distinguindo agendamento, remarcação e aprovação. A referência histórica a cinco agendamentos e zero frações curtas foi registrada como não conferida. Frota atual e dinheiro errado exportado **[nao verificado]**. Nenhum diff neste RC. O selo já cobre o texto, as fronteiras e o mutante da “menor fração”. (`app/docs/CORTES.md:536`, `:544`, `app/docs/RELATO-ARQUIVO.md:46079`, `app/docs/BACKLOG.md:798`, `app/ferias/models.py:354–378`, `app/ferias/test_frac5_texto_agendar.py:35–54`)

## 4. RC1-4-TOLERANCIA-58 — OBRA, NA TOLERANCIA-SEM-LEITOR

- **Já faz em parte.** `aplicar_tolerancia` cobra o delta integral de atraso ou saída antecipada quando a respectiva ponta passa de **10 min**. A comparação é por ponta, sem soma diária nessa função. Quando ambas as pontas estão a mais de três horas dos marcos, sai `(0,0)` e o caso entra em Cadastro × Realidade. Depois roda o teto aritmético diário da L-093. A HE tem outros consumidores de uma constante diária de 10 min. A lâmpada do espelho usa a tolerância fixa de conformidade. O resultado chega ao fechamento e à rubrica 8069, e a tela de sindicato já oferece os campos de tolerância, ainda declarados sem leitor na régua. (`app/ponto/motor_calculo_v2.py:51–61`, `:1149`, `:2204–2263`, `:2470–2484`, `:3156`, `:3436`, `:3464`, `:3706`, `app/ponto/services/fechamento.py:1232–1242`, `app/folha/export.py:401`, `app/escala/utils.py:300–309`, `app/core/regua_cct.py:72–75`, `app/templates/core/config/sindicato_form.html:62–68`)
- **Lei, medida e menor diff.** O corte de 07/12 substituiu a F0 de 11/08. Atraso e HE devem ler a mesma regra do sindicato aplicável, com 5/10 de padrão. O dia é o de início da jornada. L-084 e L-093 seguem respondendo por Cadastro × Realidade e pelo teto aritmético. O registro de 11/12 substituiu a ordem anterior do comboio. Na sombra da 11, rode `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True)` com a mesma foto e instante, antes/depois, e compare dia-colab, lâmpadas, atraso, antecipada, HE, 8069 e TXT. Publique no RELATO o corpo atual e o diff. Qualquer diferença exige `PAREI` com o número pelo RC1-4. Alcance e dinheiro errado exportado **[nao verificado]**. Cadastro sozinho é insuficiente enquanto a apuração lê constantes. (`app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636`, `:3693`, `:3728`, `app/docs/LEIS.md:113`, `:118–119`, `app/ponto/services/fechamento.py:627–647`, `app/folha/export.py:401`)
- **Censo do diff e colisão.** Fonte e escritor do cadastro em `app/core/regua_cct.py:297`, `app/core/models.py:59–84` e `app/core/views_config.py:283–284`. Consumidores diretos em `app/ponto/motor_calculo_v2.py:2259`, `:2261`, `:2470`, `:3156`, `:3368`, `:3436`, `:3464`, `:3706`; `app/ponto/calculador/regras.py:274`, `:872`; `app/ponto/calculador/periodo.py:412`; `app/escala/utils.py:307`; `app/escala/services/leitor_celula.py:116`; `app/escala/regua_defesa.py:485`; `app/chamados/rotulos.py:134`; `app/chamados/services/validacao.py:1252`; `app/colaboradores/services/calendario.py:73`. Fechamento grava os resultados em `app/ponto/services/fechamento.py:1241–1242`, `:1370`. A proposta muda a fonte e seus consumidores autorizados, com selo no mesmo pouso. Toca **motor e calculador** da PAR. `adaptador_motor.py` fornece os períodos e entra na verificação do dia da jornada. A necessidade de editar o adaptador fica **[nao verificado]**. (`app/ponto/adaptador_motor.py:36`, `app/docs/PROMPTS.md:3636`, `:3693`, `CLAUDE.md:118–120`)
- **RED e mutantes.** Com jornada de referência `08:00–17:00`, `08:05–16:55` → zero, `08:09–16:51` → 18 min de pontualidade quando o teto permite. Quatro desvios computáveis de 3 min em dois pares do mesmo dia → o teto de tolerância diário é excedido. Compare o mesmo caso sob cadastro aplicável 10/20 e sob ausência de valor. Uma saída com 15 min elegíveis à HE deve ser medida também pela porta completa: o corte posterior pede esse RED e a constante de HE, isolada, já deixa 15 passar. Mutantes: restaurar 10 por marcação, zerar o padrão quando falta cadastro, reiniciar a soma por par e agrupar a saída noturna pelo dia civil. (`app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636`, `:3693`, `app/docs/LEIS.md:113`, `:119`, `app/ponto/motor_calculo_v2.py:2259–2263`, `:3436`)

## 5. RC1-5-PREVISTO-MARCOS-NULO — OBRA CONDICIONADA À SONDA

- **Já faz no caso de uma pausa fixa.** Com célula de trabalho, `marcos=null`, template `08:00–17:00` e pausa `12:00–13:00`, o vínculo cai nos marcos do template. `pausas_do_dia` vê a célula sem marcos e devolve vazio. `minutos_previstos_do_dia` então desconta a primeira pausa pelos marcos e devolve 480. O selo desse caso existe. Com duas pausas fixas de 30 min, esse ramo desconta só a primeira e dá 510, enquanto a montagem da grade pode usar as duas e dar 480. Em modo duração, o template pode declarar 60 min e emitir nenhum marco de pausa; nesse caminho o juiz devolve 540, o mesmo número de uma pausa zero. A versão ampla do corte ainda tem esses casos de código. (`app/escala/models.py:93–109`, `:335–353`, `:1264–1272`, `:1334–1347`, `app/escala/utils.py:1755–1787`, `:2430–2481`, `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:35–43`, `app/docs/CORTES.md:538`)
- **Quanto afeta e o que aparece.** Na sombra, conte células existentes com `dna.marcos` nulo ou ausente que realmente entram no ramo de trabalho com vínculo e marcos externos válidos. Separe pausa fixa única, múltipla, duração declarada, zero explícito e cadastro sem informação suficiente. Compare `minutos_previstos_do_dia`, `intervalo_declarado_do_dia`, a grade exibida pelo espelho/PDF e a apuração da folha para os mesmos dias. Publique células, colabs distintos, dias-colab e deltas por competência. Se o universo do ramo for positivo, o corte manda `PAREI` com o número. Quantidades atuais e dinheiro errado exportado **[nao verificado]**. (`app/docs/CORTES.md:538`, `app/escala/utils.py:2358–2388`, `:2421–2481`, `app/escala/services/leitor_celula.py:530–539`, `app/ponto/services/espelho.py:1191–1195`, `app/relatorios/pdf_espelho.py:235–245`, `app/folha/porta_export.py:599–600`)
- **Origem, lei e censo.** O menor diff candidato é acertar o fallback no juiz em `app/escala/utils.py`, com a fonte de pausa declarada da escala e preservando o DNA. L-020 protege a célula e L-024 exige um previsto único. Leitores diretos de negócio estão em `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:539`, `app/escala/folgas.py:744`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191`, `:1318`, `app/ponto/motor_calculo_v2.py:1425`, `:1499`, `app/ponto/calculador/alimentacao.py:604–605`, `app/ponto/calculador/periodo.py:515–516`, `app/folha/export.py:1067` e `app/folha/porta_export.py:599–600`. A grade também calcula em `app/escala/utils.py:1782–1787`. O DNA nasce em `app/ponto/management/commands/gerar_celulas.py:73` e é gravado pela porta em `app/ponto/portas/celula.py:338`, `:711`, `:1044`, `:1053`. Motor e calculador são leitores na interface da PAR. A proposta parte do juiz da escala. Para um template de nove horas com pausa desconhecida, o resultado substituto ao 540 fica **[nao verificado]**. (`app/docs/CORTES.md:538`, `app/docs/LEIS.md:71`, `:75`, `CLAUDE.md:126–131`)
- **RED e mutantes.** `marcos=null` e turno de nove horas → pausa fixa 60 dá 480, duas pausas fixas de 30 dão 480, duração positiva de 60 dá 480 pela leitura literal do corte, zero explícito dá 540. Controle com DNA contendo pausa própria de 30 e template de 60 → 510 pelo DNA. Mutantes: transformar nulo em pausa zero, descontar somente a primeira, ignorar duração positiva e trocar o DNA pelo template. (`app/docs/CORTES.md:538`, `app/docs/LEIS.md:71`, `app/escala/models.py:1264–1272`, `app/ponto/juiz_batida.py:136–187`, `app/escala/utils.py:2452–2481`)

## 6. RC1-6-EXPORT-FILTRO-NO-JUIZ — OBRA

- **Já faz no arquivo, falta no juiz.** `classificar_export` pode dizer `entra` para um fechamento `exportado` que passe nos demais crivos. `montar_linhas_export` filtra `aberto` e `aprovado` nos dois ramos e ainda devolve um `entra_set` vindo da classificação anterior ao filtro. Prévia, raio-X e contagens do operador podem, portanto, anunciar um colaborador que não gera linha por esse motivo. O gerador classifica a foto lida, pode carimbar abertos elegíveis e registra o TXT. O histórico baixa o conteúdo guardado. A página ainda diz que o status do fechamento “não decide”. (`app/ponto/models.py:402–407`, `app/folha/export.py:799–857`, `:876–903`, `:955–969`, `app/folha/views.py:183–237`, `:263–277`, `:318–323`, `:538–551`, `:576–581`, `app/templates/folha/exportar.html:17`, `app/templates/folha/index.html:62`)
- **Lei, medida e menor diff.** RC1-6 emenda a interpretação de 31/07: `aberto` e `aprovado` são elegíveis quanto ao status e o carimbo continua no ato de gerar. Mova a elegibilidade para `classificar_export` nas duas entradas, mantenha o universo e o contrato de `travas_aprovacao` dos leitores, e faça o montador consumir a decisão da mesma foto, inclusive quando recebe `itens`. Preserve a ordem das linhas. Corrija os dois templates, a descrição da regra no juiz e o selo antigo que proíbe o filtro. Faça a sonda por empresa e competência com a classificação e montagem reais, gravado e foto injetada, comparando IDs, rótulos, eventos, datas de falta, bytes e SHA-256. Onde a rubrica só tiver total mensal, conte colaborador-competência. Para 09/10, confronte o hash do conteúdo guardado por leitura. Quantidade afetada, identidade do TXT no hash desta cópia e dinheiro errado exportado **[nao verificado]**. (`app/docs/CORTES.md:539`, `app/docs/LEIS.md:60`, `:127`, `app/folha/export.py:551–579`, `:743–786`, `:826–857`, `:913–969`, `app/folha/tests/test_classificar_export.py:234–268`)
- **Censo do contrato.** Leitores diretos de produto e geração: `app/folha/export.py:769`, `:826`; `app/folha/views.py:187`, `:237`; `app/folha/previa.py:44`; `app/folha/validacao_pdf.py:65–66`; `app/folha/fora_da_folha.py:151`, `:318`; `app/folha/porta_export.py:530`; `app/folha/services/vigia_txt.py:231–232`; `app/ponto/views.py:1320`, `:1433`, `:1530`; `app/ponto/services/fechamento_lista.py:77`; `app/ponto/services/dias_em_aberto.py:107`; `app/api/views_mensageria.py:283`; `app/relatorios/views.py:1722`; `app/relatorios/views_pend.py:59`; `app/inteligencia/calculadores.py:208`, `:269`. Instrumentos: `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/folha/management/commands/simular_folha.py:133–134`, `app/chamados/management/commands/materializar_passivo_validado.py:293`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:53`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58`, `app/ponto/management/commands/aplicar_09_corte_b.py:211`, `:303`, `e6_oraculo.py:309`, `folga_que_sumiu.py:82`, `celula_veredito_velho.py:103`, `:182`, `diff_reclassificar_partido.py:177`, `:270`, `desvio_o68b.py:191`, `:217` no mesmo diretório. Escritores do ato em `app/ponto/services/fechamento.py:1590` e `app/folha/models.py:174–185`. O diff proposto fica em folha, templates e teste. O recálculo alimenta o export, com o motor fora do diff. (`app/folha/views.py:181–187`, `:222–237`, `:263–268`)
- **RED e mutantes.** Três fechamentos com rubrica e crivos válidos, um por status → só `aberto` e `aprovado` em `entra_set` e no TXT. Repita com objetos injetados e itens pré-classificados da mesma foto. Fechamento `aberto` com trava de aprovação → leia a mesma trava e conserve a decisão de TXT aplicável. Compare os bytes de antes/depois e os hashes guardados de 09/10. Mutantes: devolver o filtro à montagem, esquecer o ramo injetado, usar uma trava de aprovação como filtro de TXT e mudar a ordem da montagem. (`app/docs/CORTES.md:539`, `app/folha/export.py:799–857`, `:896–969`, `app/folha/views.py:188–237`)

## 7. JUSTIFICATIVA-PELA-SOMA — OBRA, PELO CORTE SUBSTITUTO

- **Já faz em parte.** Na cópia, justificativa aprovada com `data_turno` entra como data justificada no fechamento e no espelho. 

[truncado em 20000 de 25387 caracteres]

## 13/12 18:03 · sessao 3d9f8d2f44ab · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 4 | proximo: medir RC1-4, RC1-5 e justificativas na sombra e conferir os bytes do TXT de RC1-6 | onde: app/docs/CORTES.md:537

Os quatro bloqueios são de entrada ou validação dessas mudanças. RC1-1 pede texto, RC1-2 fecha pelo recorte medido e RC1-3 já cumpre o aval textual. `CLAUDE.md:233–238`, `app/docs/BACKLOG.md:768–770`, `app/docs/CORTES.md:537–539,574`.

A leitura é da cópia indicada. A confirmação independente do hash e os anexos literais x2/x3 ficam [nao verificado]. Os cortes correspondentes constam de `app/docs/CORTES.md:534–539,574` e `app/docs/PROMPTS.md:2295`. Uma seleção intermediária de `app/escala/models.py:1204–1349` passou da janela pedida, embora tenha exibido apenas as primeiras 74 linhas. Os REDs e as sondas abaixo são especificações de leitura e teste. Execução e dinheiro errado já exportado ficam [nao verificado], item a item.

## RC1-1 · AUSENCIA-SEM-COMPROVANTE — TEXTO/AVISO

**Já faz?** No autorregistro, um tipo que exige documento entra sem anexo em `aguardando_documento`, com prazo de sete dias. A PWA confirma o prazo e a API de consulta devolve estado e rótulo. O DP vê o pedido no painel. Anexar muda o estado para `aguardando_decisao`, e o vencimento sem anexo também encaminha ao DP, com pauta. O lançamento manual do DP passa `aprovada` expressamente. O corte de recebimento está cumprido no autorregistro. A ajuda do modelo ainda diz que recusa, e a PWA mostra “obrigatório” pelo indicador de abono, embora aceite o envio. `app/ponto/services/ausencia.py:475–490,891,926–944,1034–1036,1177–1184`, `app/ponto/views.py:2631–2638,2766–2787`, `app/api/views.py:1777,1811–1833`, `app/ponto/models.py:587–588`, `app/templates/ponto/submeter_ausencia.html:50–53,80–85`, `app/templates/ponto/partials/painel_ausencia.html:90–102`.

**Impacto e sonda.** Contar admissões sem arquivo por canal, tipo, colaborador distinto e dia de ausência. Usar `estado_inicial` para o cadastro vigente e `dias_da_ausencia` para expandir o intervalo. Recusas anteriores exigiriam evidência da tentativa e do motivo. Volume e valor exportado [nao verificado]. `app/ponto/services/ausencia.py:926–952`, `app/ponto/turnos.py:2931`, `app/api/views.py:1858–1878`.

**Origem, censo e selo.** O menor diff é corrigir `help_text` em `app/ponto/models.py:588` e selar o metadado junto ao teste da porta. Para corrigir também o aviso visível na PWA, usar `tipos_que_exigem_documento` e dizer que o anexo pode vir depois. Escritores do cadastro e estado: `app/ponto/views_tipos_ausencia.py:70–94`, `app/ponto/services/ausencia.py:475–490,689,955,1006,1298,1759`. Leitores: `app/ponto/catalogo/ausencias.py:249,458`, `app/ponto/models.py:727–733`, `app/ponto/services/vigia_ausencia.py:114`, `app/templates/ponto/partials/painel_tipo_ausencia.html:36` e os painéis acima. REDs: atestado válido sem arquivo → recebido, prazo de sete dias e `aguardando_documento`; com PDF válido → `aguardando_decisao`; ajuda informa recebimento e anexo posterior. Mutantes: recusar só pela falta do PDF e restaurar “Recusa o lançamento”. O diff textual fica no módulo de ausências, ao lado da LOST-UPDATE-AUSENCIA. Mexer em escritores de estado cruzaria essa obra. `app/ponto/tests/test_aus_f1_documento_na_porta.py:30–38`, `app/docs/BACKLOG.md:2665`.

**Lei.** O corte manda corrigir a ajuda. Os registros posteriores de CCT tratam de prazo de apresentação, com conflitos anotados, e o recebimento continua regido pelo RC1-1. `app/docs/CORTES.md:534`, `app/docs/LEIS.md:528,594`.

## RC1-2 · VENCENDO-EXCLUI-VENCIDO — FECHA SEM OBRA

**Já faz?** `vencendo` já exige que `status_de_periodo` dê `adquirido`, com saldo e limite até o fim da janela. Já `periodos_vencendo` usa o status gravado e só impõe o limite superior de data. Um período gravado `adquirido` com limite ontem pode aparecer em “vencendo” no copiloto e na ficha individual. O chip do DP conta pelo juiz, mas o filtro clicado e o PDF de gestão repetem a consulta antiga. Vencidos já têm apresentação própria na inteligência e no alerta. O corte está cumprido no juiz e falha nesses leitores. `app/ferias/models.py:65–105,255–261`, `app/ferias/services.py:256–270`, `app/api/views_mensageria.py:908,951–960,1053,1103–1108`, `app/ferias/views.py:37–39,64–67`, `app/relatorios/services.py:315–324,349–355`, `app/inteligencia/views.py:14–22`, `app/ferias/management/commands/alertar_ferias_vencendo.py:31–56`.

**Impacto e portão.** O dado fornecido mostra **0 vencidos entre 28 períodos, em três empresas**, em 12/12. Colaboradores distintos, dias correntes e dinheiro errado já exportado [nao verificado]. Repetir a sonda no mesmo recorte com a mesma data de referência, comparar os IDs de `periodos_vencendo` com `vencendo` e `status_de_periodo`, deduplicar colaboradores e medir saldo em dias e dias de atraso. O registro manda reabrir se a mesma sonda encontrar pelo menos dez colaboradores. `app/docs/BACKLOG.md:769`, `app/ferias/services.py:256`, `app/ferias/models.py:65,255`, `CLAUDE.md:233–238`.

**Origem e lei.** Se reabrir, trocar o filtro no serviço pela decisão do juiz, preservando o `QuerySet`, e ligar a lista do DP e o PDF ao mesmo filtro. Apresentar vencidos em classe própria no JSON. O teste de contrato já usa `.values_list()`. RED: saldo 10, ciclo encerrado, status gravado `adquirido`, limite ontem → só vencido; hoje e +60 → vencendo; +61 → fora. Mutante: repor a consulta com apenas o limite superior. O recorte é de leitura em férias e relatórios. `app/docs/CORTES.md:535`, `CLAUDE.md:11–16`, `app/ferias/test_services_leitura.py:61–64`, `app/ferias/views.py:64`, `app/relatorios/services.py:318`, `app/api/views_mensageria.py:951,1103`.

## RC1-3 · FRACAO-14 — FECHA SEM OBRA

**Já faz?** A tela do DP diz “até três frações” e “ao menos uma” de 14 dias. O agendamento individual e em lote chega ao `clean`, que consulta `violacoes_de_fracionamento`. O juiz aceita `20+10` e, satisfeitas as demais condições, `14+2`. A aprovação de pedido do colaborador passa por `full_clean`. A prévia e os avisos chegam ao operador pela situação de férias. Remarcação tem porta própria, com validação de saldo. O corte posterior autorizou somente o texto e o relato sobre o piso de cinco, que ficou em FRAC5-MINIMO-5. `app/templates/ferias/agendar.html:10`, `app/ferias/views.py:246–260,289–339,639`, `app/ferias/services.py:321–333,563–594,711–750,765–809`, `app/ferias/models.py:264–273,357–388`, `app/ferias/situacao.py:220–240,341–347`, `app/api/views_mensageria.py:776,794,815`, `app/docs/CORTES.md:536,544`.

**Impacto, selo e lei.** A sonda que falta para a frota atual é agrupar as frações vigentes por período aquisitivo, passar cada conjunto ao juiz real e publicar colaboradores, dias de fração curta e violações, com o piso de cinco contado à parte. Frota atual e dinheiro exportado [nao verificado]. O selo já cobre `20+10` aceito, `13+10` recusado, quatro frações recusadas, três aceitas e `14+2` sem promessa de cinco no texto. Mutantes: trocar `max` por `min`, rejeitar três ou restaurar a frase da “menor fração”. As CCTs posteriores anotam conflitos por instrumento. O aval textual segue em `app/docs/CORTES.md:544`. Os agendamentos materializam ausências de férias, mas este item já baixa com o texto e o selo que a cópia traz. `app/ferias/situacao.py:115–122`, `app/ferias/models.py:264–273,389`, `app/ferias/services.py:724,743`, `app/ferias/test_frac5_texto_agendar.py:34–53`, `app/docs/LEIS.md:529,592`, `app/docs/BACKLOG.md:770`.

## RC1-4 · TOLERANCIA-58 — OBRA, na TOLERANCIA-SEM-LEITOR

**Já faz?** `aplicar_tolerancia` zera atraso e saída antecipada de até **10 min por ponta**. Acima disso cobra o delta inteiro. O `20` diário está declarado e a função não o aplica. Há um teto aritmético posterior de pontualidade e há ramos de HE com limiar próprio. O colaborador vê a gradação na célula ou no espelho. O DP vê atraso e saída no fechamento e a rubrica derivada no TXT. O cadastro de tolerância existe, mas os campos estão declarados sem efeito na régua. O corte de **5 por marca e 10 no dia** ainda falha nesta cópia. `app/ponto/motor_calculo_v2.py:47–61,1319–1344,2204–2263,3154–3156,3436–3464,3706`, `app/escala/utils.py:300–328`, `app/escala/services/leitor_celula.py:116`, `app/ponto/services/fechamento.py:1241–1242`, `app/folha/export.py:400–416,465–466`, `app/core/models.py:59–62`, `app/core/regua_cct.py:74–75`.

**Lei posterior e sonda.** O aval de 07/12 substituiu F0: atraso e HE devem ler o cadastro do Sindicato, com 5/10 na ausência de valor. O de 10/12 exige o dia da jornada pelo juiz, e o de 11/12 resolveu a parada preliminar tratando o delta de turnos abertos como deriva do gravado. O mesmo aval pede novo DIFF no Pronto. Falta o resultado nessa base [nao verificado]. Rodar na sombra 11 o fechamento real `somente_leitura=True, calcular_devido=True`, com o mesmo relógio, universo e janelas, antes/depois do candidato. Publicar colaboradores, dias de jornada e minutos, por atraso, saída, HE, falta, DSR e rubrica 8069, distinguindo efeito da regra e deriva do gravado. Dinheiro errado já exportado [nao verificado]. `app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636,3691,3693,3723`, `app/docs/LEIS.md:113,118,479`, `app/ponto/services/fechamento.py:627,766`, `app/ponto/services/diff_frota.py:45–106`.

**Origem e censo.** Ligar o cadastro existente ao juiz da tolerância e fazer consumidores lerem a decisão diária. Escritor do cadastro: `app/core/views_config.py:283–284`. Decisão e agregação: `app/ponto/motor_calculo_v2.py:2259–2263,2470–2482,3012,3368–3371,3480,3600,3802,3856`, `app/ponto/calculador/regras.py:274–285,872`, `app/ponto/calculador/periodo.py:412`. Leitores a conferir no diff: `app/escala/utils.py:307`, `app/escala/services/leitor_celula.py:116`, `app/escala/regua_defesa.py:479–490`, `app/chamados/rotulos.py:133–170`, `app/chamados/services/validacao.py:1250–1267`, `app/colaboradores/services/calendario.py:73–74`, além do fechamento e TXT acima. Toca diretamente `motor_calculo_v2.py` e `ponto/calculador/`, em comum com PAR-PELO-TURNO. `app/ponto/adaptador_motor.py:36–82` é entrada de pares a validar, sem diff direto neste desenho. `CLAUDE.md:118–121`, `app/docs/PROMPTS.md:3636,3693`.

**REDs e mutantes.** Numa jornada com as duas pontas pertinentes, 5 min de atraso e 5 de saída antecipada → zero; 6 min de atraso isolado → 6; três atrasos elegíveis de 4 min no mesmo dia de jornada → 12, sujeito ao teto L-093. Quinze minutos de excedente elegível pela porta de HE cruzam a tolerância diária. Mutantes: usar `>=5`, manter 10 por marca, aplicar o teto por par e trocar o dia da jornada pela data civil da batida. Incluir um caso noturno para o último mutante. `app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636,3691,3693`, `app/docs/LEIS.md:113,117`.

## RC1-5 · PREVISTO-MARCOS-NULO — OBRA, condicionada à sonda

**Já faz?** Para jornada 08–17 com `dna.marcos` nulo e pausa fixa de 12–13, `minutos_previstos_do_dia` já dá **480** pelo fallback de marcos do template. O selo cobre esse caso. A segunda metade do corte falha: sem um par de horários o juiz pode devolver **540** sem provar pausa zero. Exemplo de código: modo por duração com 60 min cadastrados e sem marcos fixos de intervalo. O número chega à ata, ao espelho e ao previsto usado na folha. Para legado em que célula e template deixam a pausa indeterminada, o corte impede afirmar 540 e não fixa outro número. `app/escala/models.py:109,252–259,335–354,1263–1272,1328–1347`, `app/escala/utils.py:2417–2481`, `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:26–43`, `app/ponto/services/cartorio.py:763–774`, `app/ponto/services/fechamento.py:1292–1308`, `app/docs/CORTES.md:538`.

**Sonda e lei.** A linha 2300 indicada no aval hoje pertence ao carregador `_celula_do_dia`. Na sombra, contar células existentes com DNA ausente ou marcos nulos, passar cada dia a `eh_dia_trabalho` e `minutos_previstos_do_dia`, e abrir o resultado por empresa, colaborador distinto, dia, folga, pausa fixa, duração positiva, zero declarado e indefinição. Comparar juiz, ata, espelho e fechamento. O corte exige `PAREI` com o número se houver células no ramo medido. Contagens e dinheiro exportado [nao verificado]. L-024 dá a autoridade do previsto e L-032 responde pela pausa cadastrada. RC1-5 resolve, para o previsto, a colisão que o código anota com R4. `app/escala/utils.py:2292–2300,2427,2457–2465`, `app/docs/CORTES.md:538`, `app/docs/LEIS.md:75,82`, `CLAUDE.md:125–132`.

**Origem, censo e selo.** Menor diff no juiz de `app/escala/utils.py:2391`, no par `intervalo_declarado_do_dia` em `app/escala/utils.py:2358–2388` e na projeção da grade em `app/escala/utils.py:1755–1787` se ela responder diferente. A origem já distingue zero declarado no cadastro. Escritores do dado: `app/escala/services/cadastro_tipo.py:240–248`, `app/ponto/management/commands/gerar_celulas.py:73–112`, `app/ponto/portas/celula.py:319–349,711–729,940–942,1044–1053`. Escritores da projeção: `app/ponto/services/cartorio.py:763–774,2183`, `app/ponto/services/fechamento.py:1292–1308,1437–1438`, `app/ponto/services/dia_pago.py:320,428,509–515`. Leitores diretos: `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:525–551`, `app/escala/folgas.py:744`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191–1194,1318`, `app/folha/export.py:1067,1176–1181`, `app/folha/porta_export.py:599–600`. Motor e calculador em obra consomem o resultado em `app/ponto/motor_calculo_v2.py:1425,1479–1507,2911–2914`, `app/ponto/calculador/periodo.py:512–516`, `app/ponto/calculador/alimentacao.py:604–605`. O diff proposto fica na fonte da escala e no selo.

REDs de leitura: 08–17, DNA nulo e pausa fixa de 60 → 480; duração declarada 60 → 480; pausa zero explicitamente declarada → 540; folga → 0. Mutantes: cortar fallback da pausa fixa, ignorar duração declarada, forçar 480 no zero e tratar folga como jornada. O caso indeterminado deve aparecer na sonda com o motivo. `app/docs/CORTES.md:538`, `app/escala/services/cadastro_tipo.py:240–248`, `app/escala/utils.py:2427–2481`.

## RC1-6 · EXPORT-FILTRO-NO-JUIZ — OBRA

**Já faz?** O montador já emite só para `aberto` e `aprovado`, tanto no gravado quanto nos objetos em memória. `classificar_export` ainda pode marcar um fechamento `exportado` como `entra`, e `entra_set` é formado antes do filtro. O DP ou operador pode, portanto, ver a elegibilidade ou a contagem do PDF incluir alguém sem linhas no TXT. Os avisos ainda repetem a leitura antiga da lei de 31/07. `app/folha/export.py:799–857,876–903,951–969`, `app/ponto/models.py:402–414`, `app/folha/views.py:104–109,183–188,237–278`, `app/folha/validacao_pdf.py:65–66,94`, `app/templates/folha/exportar.html:13–19`, `app/templates/folha/index.html:58–64`.

**Impacto e lei.** Na mesma foto, chamar `classificar_export` e `montar_linhas_export` nos dois caminhos. Contar colaboradores com veredito divergente da emissão por causa do status, linhas e rubricas. A unidade do filtro é colaborador-competência; contar dias nas linhas de falta pelas datas emitidas. Comparar bytes na ordem real e ler conteúdo, hash e vigência do acervo 09/10. Volume e dinheiro errado já exportado [nao verificado]. A L-113 posterior distingue a 09 guardada da 10 fora da guarda. Para RC1-6, o corte específico continua exigindo bytes idênticos e preservação das duas competências. `app/folha/export.py:184,551–579,826–857`, `app/folha/services/vigia_txt.py:207,231–232,287,315`, `app/docs/LEIS.md:160–161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–43`, `app/docs/CORTES.md:539`.

**Origem e censo.** Mover o crivo para a decisão de emissão em `app/folha/export.py:876`, preservando `travas_aprovacao`, a guarda do carimbo e a ordem do montador. Corrigir a lei de 31/07 no corpo, os dois avisos e o selo antigo que exige ignorar status. Se o juiz publicar motivo próprio, os consumidores de motivo precisam reconhecê-lo em `app/folha/retrato_folha.py:241–256`, `app/folha/views.py:15–25`, `app/folha/portas_retencao.py:73–76`, `app/ponto/services/fechamento_lista.py:25–41`, `app/templates/ponto/_fech_linha.html:13–22`. O diff é de export e apresentação. `app/folha/export.py:826–843,951–969`, `app/folha/views.py:155–172,219–225`, `app/folha/tests/test_classificar_export.py:206–268`.

- Leitores diretos de classificação: `app/folha/export.py:826`, `app/folha/previa.py:44`, `app/folha/validacao_pdf.py:65`, `app/folha/fora_da_folha.py:151,318`, `app/folha/views.py:187`, `app/folha/porta_export.py:530`, `app/folha/services/vigia_txt.py:231`, `app/ponto/views.py:1320,1433,1530`, `app/ponto/services/dias_em_aberto.py:107`, `app/ponto/services/fechamento_lista.py:77`, `app/relatorios/views.py:1722`, `app/relatorios/views_pend.py:59`, `app/inteligencia/calculadores.py:208,269`, `app/api/views_mensageria.py:283`.
- Instrumentos de classificação: `app/folha/management/commands/simular_folha.py:133`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:53`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58`, `app/ponto/management/commands/aplicar_09_corte_b.py:211,303`, `app/ponto/management/commands/e6_oraculo.py:309`, `app/ponto/management/commands/folga_que_sumiu.py:82`, `app/ponto/management/commands/celula_veredito_velho.py:103,182`, `app/ponto/management/commands/diff_reclassificar_partido.py:177,270`, `app/ponto/management/commands/desvio_o68b.py:191,217`.
- Leitores da montagem: `app/folha/export.py:769`, `app/folha/views.py:237`, `app/folha/validacao_pdf.py:66`, `app/folha/services/vigia_txt.py:232`, `app/folha/management/commands/simular_folha.py:134`, `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/chamados/management/commands/materializar_passivo_validado.py:293`. Escritores das projeções e do acervo: `app/ponto/services/fechamento.py:1590–1602`, `app/folha/porta_export.py:804–816`, `app/folha/views.py:219,266`, `app/folha/models.py:143–188`, `app/folha/management/commands/lavrar_retrato_folha.py:77`. O download histórico lê o registro guardado em `app/folha/views.py:528–553`.

REDs: três fechamentos elegíveis com rubrica homologada, um por status → só `aberto` e `aprovado` no veredito de entrada e nas linhas, em ambas as origens. Inverter a ordem nominal dos objetos → mesmos bytes na ordem de montagem. Mutantes: admitir `exportado`, recolocar a decisão de status no montador e reordenar pelo juiz. O mutante redundante do montador precisa de selo de fronteira. `app/folha/tests/test_classificar_export.py:206–268`, `app/folha/tests/test_retrato_folha_quadros.py:315–329`, `app/folha/export.py:826–843,898–903`.

## JUSTIFICATIVA-PELA-SOMA — OBRA, pela regra que a substituiu

**Lei vigente.** Às 19:4x, JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO substituiu o aval das 18:08. Aprovada e elegível, a justificativa paga `max(0, previsto − todo o trabalhado do dia)`, inclusive computando um turno curto anterior. `esqueci_saida` aprovada sem hora informada segue a mesma conta. Excedente segue a porta existente de HE e a lista do admin. Motor e períodos justificados devem ler o mesmo resultado. O portão exige zero dia virando falta, zero DSR perdido a mais e exportadas intactas. O complemento das 21:4x confirma a conta e a porta existente. `app/docs/CORTES.md:489,495,512,574`, `app/docs/PROMPTS.md:2295,2302,2309–2315`, `app/docs/LEIS.md:117,122,124`.

**Já faz?** O DP aprova individualmente ou em lote, e o colaborador consulta o status no histórico. Sem saída informada, a aprovação pode ser gravada sem batida de saída. Hoje a grade põe `justificado` no dia de trabalho, limpa os furos e o cartório dispensa as lâmpadas faltantes. Espelho e fechamento alimentam o motor com as **datas** aprovadas. O motor abona o previsto inteiro quando o dia previsto está justificado e sem período trabalhado. Com período trabalhado, esse ramo não paga a diferença. O crédito parcial do espelho soma `Ausencia`, e `por_dia_da_grade` só gera o mapa de abono quando `tipo_dia == 'ausencia'`. Assim, aprovação no histórico ou lâmpada dispensada podem

[truncado em 20000 de 24239 caracteres]

## 13/12 18:01 · sessao e8fd87ff8fb3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir o índice aos 138 IDs literais | onde: app/docs/LEIS.md:520

1. **A seta é facultativa para um corte que só aplica lei existente.** A lei viva, o aval e a fila cobram a linha do ID. O selo extrai o primeiro trecho entre crases, cobra cobertura e veta o mesmo ID nos dois blocos. O inventário e o hook de sítio leem a tabela de leis. Os geradores de cortes e do mapa leem `CORTES.json` e `core/juizes.py`, respectivamente. A publicação repassa o texto para raspagem. Nesses leitores, a seta só chega como texto ao leitor humano. `app/docs/LEIS.md:3`, `x_aval.txt:1`, `app/docs/BACKLOG.md:1193`, `bin/tests/test_leis_indice.sh:37–55`, `bin/gerar_inventario.py:231`, `app/folha/tests/_inventario_bateria.py:24`, `app/folha/tests/_inventario_bateria.py:139`, `bin/pre-push.sh:16`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/gerar_cortes.py:23–32`, `bin/gerar_mapa_juizes.py:15`, `bin/relato.sh:226–232`, `bin/raspar_publico.py:28–40`

2. **Falta é fila** quando só falta um atalho para a lei aplicável. **Sobra bloqueia** quando a volta introduz uma atribuição falsa. Uma seta para lei inaplicável manda o leitor à regra errada. Mesmo uma lei aplicável pode falsear a seção. `DST-L2-1800` manda o cartório consultar um juiz existente, mas aparece como se tivesse virado L-002. `CLAUDE.md:162–170`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:522`, `app/docs/CORTES.json:1991`

3. **REDUZIR ESCOPO, opção (i).** Custa retirar as 16 setas e perde atalhos, inclusive os corretos. A opção (ii) barateia a busca, mas perde remissões comprovadas pela tabela, como `E3-V10-QUAL-MAIN`, cuja frase não traz o número. **Continuar** com (iii) custa reaplicar e conferir as sete remissões pedidas e as seis retiradas, ainda preservando aplicações de lei sob “viraram lei”, como `LU-17`. **Redesenhar** custa mudar e provar outro formato ou selo. Os dois laudos repetiram um bloqueio no mesmo arquivo, e o formato mínimo já passa pelo leitor atual. `CLAUDE.md:212–218`, `x_verif_m7.md:1`, `x_verif_m8.md:1–7`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1652`, `app/docs/LEIS.md:151`, `bin/tests/test_leis_indice.sh:37–55`

4. **Regra exata.** Cada um dos 138 acréscimos fica como ``- `<ID literal>` ``, uma vez, sem seta. Dos 16 que perdem seta, cinco ficam em **“viraram lei”** por origem ou alteração expressa da regra: `E3-V10-QUAL-MAIN`, `END-L3-1800`, `CORTE-DESACOPLA-1135-TETO-4-CONSTRUTORES`, `E3-V10-COMPLEMENTO-L129` e `E3-V10-DEGRAU-DONO-E-PORTA`. Os outros 11 passam para **ATO**, junto aos 122 que já estão lá, na ordem do `CORTES.json`. Nenhuma linha ganha seta. O selo aceita ID puro em ambos os blocos. `app/docs/LEIS.md:90`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:397–581`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1525–1533`, `app/docs/CORTES.json:2230`, `x_diff_indice_contra_main.txt:5`, `bin/tests/test_leis_indice.sh:37–55`

5. **Próxima volta.** Cobrar os 138 IDs literais e únicos, a distribuição fechada de 133 em ATO e cinco em “viraram lei”, o diff restrito a essas entradas e os três selos verdes na main. Dispensar nova busca por remissões, seletores, resumos e sucessores. O selo do índice passou na cópia atual. A execução após a redução, a main e a produção ficam [nao verificado]. `x_aval.txt:1`, `bin/tests/test_leis_indice.sh:37–55`, `bin/tests/test_leis_indice.sh:92`, `x_verif_m8.md:11`

## 13/12 18:01 · sessao 5a8802467df7 · - · - · origem=Ronald (tmux)

**RC1-4 — OBRA, na TOLERANCIA-SEM-LEITOR.** O código tolera atraso e saída antecipada até 10 min por marca, cobra o delta integral acima disso e declara 20 min/dia sem consumidor. O teto efetivo de pontualidade é o da L-093, pelo previsto menos o realizado, enquanto HE tem régua própria de 10 min/dia. As condições de CxR da L-084 também permanecem na origem. `app/ponto/motor_calculo_v2.py:47-61`, `:2241-2263`, `:1319-1344`, `:3154-3156`; `app/docs/LEIS.md:113`, `:118`.

O corte posterior manda alimentar atraso e HE pela régua do sindicato com piso 5/10 e dia da jornada. O formulário e o escritor existem, mas `get_motor_cct` ainda deixa os valores fora do motor. As obras foram retomadas após devoluções e a matriz atribui o caso 13 à TOLERANCIA. O aval da deriva anterior mandou repetir o DIFF no Pronto. `app/docs/CORTES.md:537`; `app/docs/PROMPTS.md:3636`, `:3700`, `:3723`, `:3728`, `:3756`, `:3781`; `app/templates/core/config/sindicato_form.html:63`, `:68`; `app/core/views_config.py:274-285`; `app/core/regua_cct.py:352-374`, `:458-479`.

Censo direto dos pontos de cálculo e testemunhas: motor `:2470`, `:3368-3371`, `:3012`, `:3480`, `:3802`; calculador `app/ponto/calculador/regras.py:114`, `:274-285`, `:959`, `app/ponto/calculador/periodo.py:468`, `:839`; pintor `app/escala/utils.py:300-328` e `app/escala/services/leitor_celula.py:116`; retorno de intervalo `app/escala/regua_defesa.py:479-490`; promessa de desconto `app/chamados/rotulos.py:133-170`; envelope do lote do operador `app/chamados/services/validacao.py:1250-1267`; gravado `app/ponto/services/fechamento.py:1241-1242`; export `app/folha/export.py:400-416`, `:465-466`. Toca motor e calculador, que recebem os pares da mesma cadeia. `app/ponto/adaptador_motor.py:36-82` transporta os pares e intervalos, sem mudança direta proposta.

RED com 5/10 cadastrado: 5+5 isentos, 9 min em cada ponta inelegíveis à isenção de marca, 15 min de sobra autorizada com HE. Exercitar segunda régua 10/20, soma elegível que passa de 10 num dia partido, dia da jornada após meia-noite e fallback 5/10. Mutantes correspondentes: `>=5`, manter 10, manter teto HE próprio, ignorar Sindicato, agregar por par, usar `batida.date()` e fallback 10/20. Sonda da comp. 11 pela porta `recalcular_fechamento_mes` em leitura e sombra, mesmo lote e relógio, antes/depois por rubrica, dia da jornada e colab, com rubrica 8069, HE, CxR e hash do TXT. `app/docs/PROMPTS.md:3636`, `:3700`, `:3723`; `app/ponto/services/fechamento.py:627`, `:720`; `app/ponto/services/diff_frota.py:45-98`; `app/ponto/management/commands/diff_calculador.py:414-425`. Impacto e dinheiro exportado [nao verificado].

**RC1-5 — OBRA condicionada à sonda.** Ramo 480 comprovado pelo código e selo existente. `marcos=None` cai em `TipoEscala.marcos_do_dia`, e o juiz volta a descontar `hii/hfi` do template se `pausas_do_dia` da célula estiver vazia. Ramo 540 parcial: a mesma conta devolve o bruto se não tem `hii/hfi`, inclusive em modo duração com pausa positiva. A velha linha 2300 hoje retorna o mapa de alimentação. `app/docs/CORTES.md:538`; `app/escala/models.py:252-259`, `:335-354`, `:1263-1272`, `:1328-1347`; `app/escala/utils.py:2292-2300`, `:2417-2481`; `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:26-43`.

O wizard grava duração `0` explícita e o modelo tem default 60. O leitor de cadastro atual colapsa zero e ausência na resposta, e sua leitura normal de pausa simples pode usar o par escalar mesmo havendo override. A distinção congelada de duração, modo desconhecido e fixo existe em outro leitor. Preservar o piso do cadastro e a R4 do realizado. A L-024 exige uma fonte, a L-032 protege a pausa cadastrada. A saída numérica para turno com template realmente sem informação de pausa permanece [nao verificado]. `app/escala/services/cadastro_tipo.py:240-248`; `app/escala/models.py:98-109`, `:290-317`, `:594-607`; `app/ponto/juiz_batida.py:153-188`, `:407-427`; `app/escala/utils.py:2457-2465`; `app/docs/LEIS.md:71`, `:75`, `:82`; `CLAUDE.md:125-132`.

Censo direto do previsto: `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:539`, `app/escala/folgas.py:744`, `app/ponto/calculador/periodo.py:515`, `app/ponto/calculador/alimentacao.py:604`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191`, `:1318`, `app/ponto/motor_calculo_v2.py:1425`, `app/folha/export.py:1067`, `app/folha/porta_export.py:599`, `app/ponto/management/commands/e6_piso_autopsia.py:113`, `app/ponto/management/commands/diff_calculador.py:480`. Par do intervalo que o previsto já descontou `app/escala/utils.py:2358-2388` e seus consumidores `app/ponto/calculador/periodo.py:516`, `app/ponto/calculador/alimentacao.py:605`, `app/ponto/services/espelho.py:1194`, `app/ponto/motor_calculo_v2.py:1479-1507`, `:2051-2056`, `app/folha/porta_export.py:600`. Ele tem de continuar coerente com o previsto nos ramos tocados.

Escritores e projeções: DNA montado em `app/ponto/management/commands/gerar_celulas.py:73-112`, gravado pelas portas regenerar `app/ponto/portas/celula.py:319`, `:322`, `:342`, `:349`, editar `:726`, `:729`, restaurar foto `:940-942`, gerar/prencher `:1044`, `:1053`. Builder da grade `app/escala/utils.py:28-63`, `:1755-1787`, `:1954`, exceção intermitente `:2219-2227`, modo rollback `:1112-1138`, `:2245-2251`. Cartório lê builder `app/ponto/services/cartorio.py:1370`, escreve número na ATA `:763-774`, invoca lavra `:2183`; leitor prioriza ATA `app/escala/services/leitor_celula.py:525-551`; mensal e diário `app/ponto/services/fechamento.py:1292-1295`, `:1329`, `:1407`, `app/ponto/services/dia_pago.py:320`, `:428`, `:509-515`; folha `app/folha/export.py:329-338`, `:1176-1181`, `:1229`; tela, app e PDF `app/ponto/views.py:162`, `app/api/views.py:1305`, `app/relatorios/pdf_espelho.py:273`.

Medir por par colab/data as células existentes com marcos nulos ou ausentes, distinguindo os casos normais de folga do ramo após `eh_dia_trabalho`, e confrontar valor e fonte da pausa, juiz, ATA, mensal, DiaPago e TXT. `app/ponto/management/commands/gerar_celulas.py:80-93`; `app/escala/utils.py:2417-2481`; `app/docs/CORTES.md:538`. Após sonda, diff mínimo em `app/escala/utils.py` e no selo, fazendo juiz e par exporem a mesma dedução e o builder projetá-la sem mudar pareamento. RED: 08–17 + pausa template 12–13 = 480, zero explícito = 540, duração 60 registrada não autoriza 540, folga = 0, preservar DNA com pausa e exceção intermitente. Mutantes: apagar fallback, fixar 480, tratar duração positiva ou indefinição como zero, deixar o par reportar dedução diferente e contar folga. Motor e calculador são consumidores, e o adaptador é insumo indireto. Dinheiro exportado e números da sonda [nao verificado].

## 13/12 18:01 · sessao bdc00286271d · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir pais legados no gate da O168 e pautas do DP sem prazo | onde: app/chamados/models.py:729

As cinco linhas, na ordem do bloco OBRAS, são **O125, O143, O168-FILA-OPUS, O178 e O181**. Usei `ABERTA` ou `aberta` como estado da linha. O125 e O143 têm esse estado no BACKLOG da cópia, embora estejam ausentes do recorte anexado. A identidade Git da cópia, a execução dos REDs, o alcance atual em produção e o conteúdo dos TXTs entregues ficam **[nao verificado]**. `app/docs/BACKLOG.md:1361`, `app/docs/BACKLOG.md:1406`, `app/docs/BACKLOG.md:1592`, `app/docs/BACKLOG.md:1616`, `app/docs/BACKLOG.md:1626`, `app/docs/BACKLOG.md:1629`

## 1. O125 — R2-A-LISTA-TEM-DE-ALCANCAR

- **Já faz?** O vigia encontra furos lavrados de competências abertas, exclui dias já cobertos e distingue cobrança possível, supervisão sem push e vetos. O passivo chama `julgar_celula` e confere se nasceu chamado vivo. Para CADASTRO, a tela e o PDF usam `cadastro_realidade.lista()`. O vigia do fio lê a mesma lista e só considera entregue à mesa o **dia** explicitamente nomeado. As duas rotas existem. A entrega dos sete casos históricos permanece **[nao verificado]**. `app/ponto/services/furos_sem_cobranca.py:38`, `app/ponto/services/furos_sem_cobranca.py:82`, `app/ponto/services/furos_sem_cobranca.py:117`, `app/escala/views.py:535`, `app/escala/services/cadastro_realidade.py:1245`, `app/chamados/services/vigia_fio.py:192`
- **Quanto afeta?** O registro histórico aponta **sete colaboradores**, dois de BATIDA e cinco de CADASTRO. Dias distintos e alcance atual **[nao verificado]**. Sonda somente leitura, com o mesmo `hoje` e `agora`: extrair `medir(hoje)['itens']`, manter as portas cobraveis e cruzar com os dias de CADASTRO classificados por `InsumosDoDono.dono(dia)` que faltam em `dias_na_lista(lista(...))`. Publicar colaboradores, datas e pares distintos por classe. Para os casos históricos, recuperar primeiro os dias dos sete, que a linha não fornece. Dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:1406`, `app/ponto/services/furos_sem_cobranca.py:108`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/escala/services/cadastro_realidade.py:1245`, `app/folha/models.py:86`
- **Origem e lei.** CADASTRO cabe na lista existente. BATIDA segue o emissor existente, inclusive quando o resultado é supervisão sem push. Um aviso por colaborador sozinho deixaria o dia sem destino. A L-099 encaminha o dado ao admin e a L-061 manda ler a lavra. O comando de passivo exige autorização própria para escrita. `app/docs/LEIS.md:97`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1406`, `app/config/crons.py:1339`
- **Veredito — CADASTRO.** O recorte histórico cabe em encaminhamento pela lista e pelo chamado que já existem. Nenhum diff sustentado pelo número disponível. A sonda pode demonstrar uma lacuna estrutural maior. `CLAUDE.md:233`, `app/docs/BACKLOG.md:1406`, `app/ponto/services/furos_sem_cobranca.py:117`

## 2. O143 — Batida real em dia sem vínculo

- **Já faz?** `vinculo_do_dia` consulta a geradora dentro da vigência. O supra já identifica dia de trabalho sem vínculo válido, e o oráculo classifica a divergência como CADASTRO. A tela tem o C3, com o motivo “nenhum vínculo cobre os dias do período”, para competência **sem dia previsto**. Isso deixa de fora, pelo C3, quem tem outros dias previstos na mesma competência. Há também Pauta DP para passado sem turno, uma por colaborador, criada sem `prazo`. A cobertura integral do dia pela lista e pela Pauta com prazo **[nao verificado]**. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/ponto/supra_juiz.py:211`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/escala/services/previsto_cego.py:66`, `app/escala/services/cadastro_realidade.py:703`, `app/chamados/services/fabrica_da_celula.py:354`
- **Quanto afeta?** O caso registrado tem **20 batidas** depois do fim do vínculo de col882. A contagem é de batidas. Frota, datas e dinheiro errado já exportado **[nao verificado]**. Sonda: por empresa e competência, enumerar `batidas_apuraveis`, agrupar pelo `dia_das_batidas` e selecionar os pares cujo `vinculo_do_dia_carregado` retorna `None`. Cruzar com `dias_na_lista` e `pauta_cadastro_existente` e conferir o prazo da pauta encontrada. Divulgar totais distintos, inclusive a classe com outro dia previsto na competência. Para dinheiro, cruzar o par atingido com a lavra diária e as rubricas do TXT vigente. `app/docs/PROMPTS.md:600`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/escala/alimentacao.py:301`, `app/chamados/services/fabrica_da_celula.py:317`, `app/folha/models.py:86`
- **Origem e lei.** Cabe encaminhar para correção de cadastro com rótulo por data. Exemplo de texto: “Há batida apurável em 07/09 e nenhum vínculo cobre esse dia”. O corte já determina dono CADASTRO, lista e pauta com prazo. O prazo concreto fica **[nao verificado]**. O menor diff, se a sonda provar omissão recorrente, é alimentar a lista existente com o dia julgado e passar `prazo` pela porta da pauta. `app/docs/LEIS.md:124`, `app/docs/CORTES.md:446`, `app/docs/PROMPTS.md:602`, `app/escala/services/cadastro_realidade.py:1245`, `app/pautas/services.py:176`
- **Veredito — CADASTRO.** A causa prevista pelo corte é a falta de vínculo que cubra a data. A lacuna de entrega deve ser medida usando a autoridade do dia, inclusive em competências com cobertura parcial. `app/docs/BACKLOG.md:1592`, `app/docs/PROMPTS.md:602`, `CLAUDE.md:235`

## 3. O168-FILA-OPUS — Guarda de conversa no fechamento

- **Já faz?** `reconciliar` decide e grava no mesmo `atomic`. O gate consulta perguntas de origem e destino, mantém o pai aberto quando há resposta sem veredito e grava a nota correspondente no fio. **O item 1 permanece**: a guarda local retorna antes da consulta para pai legado com categoria diferente de `disputa_supervisao`. As demais guardas ainda podem impedir o fechamento desse pai. **O item 2 permanece como comportamento**: o CSF inclui dia trancado, e a porta da tranca encaminha respostas ao DP. **O item 3 foi superado no juiz**: texto sem instante fica fora da lista de respostas sem veredito e as portas de validar e recusar usam a mesma regra da resposta. **O item 4 ainda tem caminho**: após a retratação bem-sucedida, o Fix A chama a porta canônica que rejeita justificativas ligadas ao chamado. `app/chamados/models.py:669`, `app/chamados/models.py:714`, `app/chamados/models.py:727`, `app/chamados/models.py:756`, `app/ponto/supra_juiz.py:723`, `app/chamados/services/competencia_trancada.py:124`, `app/chamados/models.py:2048`, `app/chamados/services/validacao.py:776`, `app/chamados/services/validacao.py:989`, `app/chamados/reconciliador.py:647`
- **Restante da linha.** O contador do item 5 ainda existe e seu uso direto encontrado está no teste. A chamada indireta em produção fica **[nao verificado]**. O item 6 tem referência envelhecida no corte, enquanto o fluxo atual está explicado no serviço de desligamento. O item 7 tem registro do aval em `PROMPTS.md`, mas a incorporação do corte nominal em `CORTES.md` fica **[nao verificado]**. O item 8 já tem referência ao juiz em `JUIZES.md:118`. `app/chamados/juizes.py:2830`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:497`, `app/docs/CORTES.md:532`, `app/colaboradores/services/desligamento.py:213`, `app/docs/PROMPTS.md:2204`, `app/docs/JUIZES.md:118`
- **Quanto afeta?** O backlog registra quatro no ensaio antigo do item 2 e 345 candidatas no item 4. Colaboradores, dias afetados pelo **bypass** e rejeições efetivas pelo Fix A **[nao verificado]**. Sonda com instante fixo: para pais vivos legados ligados a disputa, cruzar `perguntas_que_seguram_csf(ch, agora=...)` com `ch.reconciliaria(agora=...)`. Contar o subconjunto com conversa pendente que passaria pelo gate e obter o dia pelo `dia_do_fato`. Para o item 2, cruzar o resultado com `dia_da_pergunta_trancado` e com a leitura de `competencia_trancada.medir`. Para o item 4, usar a decisão de `pode_executar_csf` e a seleção de justificativas da porta de rejeição, sem chamar o ato. Dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:1616`, `app/chamados/models.py:686`, `app/chamados/juizes.py:90`, `app/ponto/supra_juiz.py:754`, `app/ponto/supra_juiz.py:777`, `app/chamados/services/competencia_trancada.py:124`, `app/chamados/reconciliador.py:662`
- **Origem, lei e censo do menor diff.** Aplicar a guarda pela relação real com a disputa, inclusive para categoria legada. O corte protege pai e destino quando há resposta sem veredito. L-130 define resposta pelo par instante e texto. Os leitores diretos do predicado de aplicabilidade são o próprio gate, a materialização e a retenção da retratação. O fechamento passa por `reconciliar` → `_gravar_estado`. A recusa escreve a nota pela porta existente. Arquivos da primeira fatia: `app/chamados/models.py` e `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py`. `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/chamados/models.py:679`, `app/chamados/models.py:731`, `app/chamados/models.py:748`, `app/chamados/services/materializacao.py:1477`, `app/chamados/reconciliador.py:454`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:250`
- **RED e mutantes.** Pai legado ligado à disputa, resposta com instante e texto, nenhum veredito → permanece aberto e registra a recusa. Mutante: restaurar o filtro de categoria. Mesmo caso com resposta validada → a conversa libera o gate. Mutante: segurar qualquer resposta com texto. Texto sem instante → fora da lista de conversas que seguram. Mutante: aceitar texto isolado. Resposta válida sem veredito em dia trancado → segue protegida e aparece no encaminhamento ao DP. Mutante: remover `ignorar_tranca=True` só do CSF. Para o Fix A, o controle é retratação recusada → justificativa segue pendente. Mutante: chamar a rejeição antes de conferir `fechou`. `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/chamados/models.py:756`, `app/ponto/supra_juiz.py:728`, `app/chamados/services/competencia_trancada.py:136`, `app/chamados/reconciliador.py:651`
- **Veredito — OBRA, condicionada à sonda.** O bypass demonstrável é na porta de fechamento. Um aviso deixaria a decisão igual. Os quatro casos antigos e as 345 candidatas não comprovam o alcance do bypass nem liberam sua entrada pelo limiar vigente. `app/chamados/models.py:727`, `app/docs/BACKLOG.md:1616`, `CLAUDE.md:233`

## 4. O178 — Pauta de CADASTRO ou BATIDA sem prazo ou leitura

- **Já faz?** A rota dos discordantes agrupa os dias de CADASTRO e BATIDA e abre pauta para o departamento `dp`. A chamada a `escrever` omite `prazo`. O DP tem leitor na aba Pautas, com lista e contador de não lidas. Só o destinatário marca leitura. O contador existente de atrasadas exclui prazo nulo. O defeito demonstrável é a pauta automática sem prazo, invisível ao contador de atraso. `app/ponto/services/pautas_dos_discordantes.py:38`, `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:201`, `app/pautas/views.py:29`, `app/pautas/services.py:227`, `app/pautas/services.py:382`, `app/templates/core/_copiloto.html:360`
- **Quanto afeta?** O backlog registra **sete pautas de col882** sem leitura, conclusão ou prazo e **759 pautas abertas de 957** no total histórico. O segundo número inclui outras classes. Colaboradores, dias e dinheiro errado já exportado **[nao verificado]**. Sonda: rodar `dias_sem_fio` e `alvo_da_apuracao` por competência e cruzar as chaves com `Pauta.objects.vivas()` usando o marcador e o destino do produtor. Contar separadamente alvo sem pauta, pauta sem prazo, pauta sem leitura e pauta vencida sem leitura. Usar `datas` do alvo para contar dias. Pautas legadas sem correspondência ficam em total separado, com dias **[nao verificado]**. `app/docs/BACKLOG.md:1626`, `app/ponto/services/pautas_dos_discordantes.py:46`, `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:187`, `app/pautas/models.py:57`
- **Origem, lei e censo.** Reusar o destino DP e passar o prazo no produtor. Para o alerta pedido, contar pauta viva vencida **e** sem leitura no lavrador existente. A L-099 define o encaminhamento. A L-062 exige prazo e vigilância quando há silêncio. A duração do prazo para essa classe fica **[nao verificado]**. Produtor: comando `pautas_discordantes` → `sincronizar` → `escrever`. Escritores de leitura e conclusão: `marcar_lida`, `marcar_feita` e `marcar_feita_pelo_sistema`. Leitores: `lavrar`, `nao_lidas`, `views.aba` e o copiloto. Arquivos do recorte proposto: `app/ponto/services/pautas_dos_discordantes.py`, `app/pautas/services.py`, o teste do produtor `app/ponto/tests/test_o320_pauta_dos_discordantes.py` e o teste da aba em `app/pautas/tests/`. `app/docs/LEIS.md:98`, `app/docs/LEIS.md:124`, `app/ponto/management/commands/pautas_discordantes.py:123`, `app/pautas/services.py:176`, `app/pautas/services.py:227`, `app/pautas/services.py:256`, `app/pautas/services.py:279`, `app/pautas/services.py:382`, `app/pautas/views.py:29`, `app/templates/core/_copiloto.html:485`
- **RED e mutantes.** Dois dias de CADASTRO para o mesmo colaborador e competência, com prazo de teste explícito → uma pauta DP com os dois dias e o prazo, inclusive após repetir a entrada. Mutante: omitir `prazo`. Dono ESTRUTURA → zero pauta. Mutante: admitir ESTRUTURA. Pauta viva vencida e sem leitura → entra no alerta. Depois da leitura pelo DP → sai do alerta de leitura. Mutante: remover o filtro de não lida. Abertura pelo remetente → preserva `lido_em` vazio. Mutante: aceitar leitura pelo autor. `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:196`, `app/pautas/services.py:227`, `app/pautas/services.py:382`
- **Veredito — OBRA, condicionada à sonda.** O prazo é um diff no produtor. O alerta de leitura vencida exige um predicado próprio no contador existente. O estoque histórico de pautas abertas não prova que essa classe atinja dez colaboradores. `app/ponto/services/pautas_dos_discordantes.py:205`, `app/pautas/services.py:394`, `CLAUDE.md:235`

## 5. O181 — Trilha nominal do O85

- **Já faz?** O fechamento registra em `INFO` os dois acréscimos, com colaborador, competência e minutos. A configuração SaaS da cópia habilita `INFO` para `ponto` e seus descendentes e grava em arquivo rotativo. O `DiaPago` também persiste os minutos por data nas chaves `o85_dia_sem_vinculo_min` e `folga_sem_escala_min`. O fechamento inclui as horas no total de trabalhadas. A configuração em execução e a disponibilidade do log de um mês atrás ficam **[nao verificado]**. `app/ponto/services/fechamento.py:20`, `app/ponto/services/fechamento.py:1057`, `app/ponto/services/fechamento.py:1218`, `app/ponto/services/fechamento.py:1227`, `app/config/settings/saas.py:160`, `app/config/settings/saas.py:181`, `app/ponto/services/dia_pago.py:275`, `app/ponto/services/dia_pago.py:300`, `app/ponto/services/dia_pago.py:377`
- **Quanto afeta?** Colaboradores e dias atuais **[nao verificado]**. Sonda: consultar só linhas diárias do `DiaPago` da versão usada pelo fechamento, separar as duas chaves positivas de `detalhe` e contar colaboradores, datas, pares e minutos por empresa e competência. Conciliar com o fechamento mensal e com o TXT vigente quando houver rubrica correspondente. Dinheiro errado já exportado **[nao verificado]**. `app/ponto/services/fechamento.py:1429`, `app/ponto/services/dia_pago.py:377`, `app/ponto/models.py:382`, `app/folha/models.py:86`
- **Origem, lei e veredito — FECHA SEM OBRA.** O handler que a linha pede já existe na cópia, e a lavra diária já guarda o motivo em dados estruturados. A L-007 exige trilha da ação crítica. A prova disponível sustenta baixar o defeito específico de `INFO` mudo na configuração versionada. O diff é zero. `app/docs/BACKLOG.md:1629`, `app/docs/LEIS.md:65`, `app/config/settings/saas.py:160`, `app/config/settings/saas.py:181`, `app/ponto/services/dia_pago.py:377`

## Linhas puladas no caminho

Uma linha por candidata que exigiu decisão de triagem. As linhas com baixa ou pouso já declarado saem pelo próprio estado do BACKLOG. `app/docs/BACKLOG.md:1361`, `app/docs/BACKLOG.md:1371`, `app/docs/BACKLOG.md:1396`

- **PAREI-ESTACIONA-SO-A-OBRA** — regra de sessão e hook. `app/docs/BACKLOG.md:1365`
- **PAR-NAO-ADJACENTE** — tratada na p1. `app/docs/BACKLOG.md:1366`
- **O261-E-F2-FILA** — estado `registrado`; o pouso da mãe está anotado em outra linha. `app/docs/BACKLOG.md:1367`, `app/docs/BACKLOG.md:1031`
- **O261-E-F2-FILA-V2** — estado `registrado`; itens de teste e vigia no registro. `app/docs/BACKLOG.md:1368`
- **REABERTURA-RECUSADA-DEDUP** — tratada na p1 e cancelada pelo aval. `app/docs/BACKLOG.md:1369`
- **ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** — tratada na p1 e registrada para depois dos contratos. `app/docs/BACKLOG.md:1373`
- **O236** — fechada pela conciliação. `app/docs/BACKLOG.md:1377`
- **O238** — tratada na p1. `app/docs/BACKLOG.md:1379`
- **O239** — diagnóstico fechado e ato sujeito a `!`. `app/docs/BACKLOG.md:1380`
- **O242** — fechada pela conciliação, com registro antigo de instrumento. `app/docs/BACKLOG.md:1383`
- **O227** — instrumento, tratado na p1. `app/docs/BACKLOG.md:1384`
- **O218** — saiu da grade. `app/docs/BACKLOG.md:1388`
- **BUG-8792** — complemento da O140 com encaixe no mesmo marco. `app/docs/BACKLOG.md:1399`
- **O121** — atrás da remedição e da O65. `app/docs/BACKLOG.md:1402`
- **O122** — etapa 1 baixada e etapa 2 tratada na p1. `app/docs/BACKLOG.md:1403`
- **O117** — colisão medida em zero, com corte escrito condicionado a `!`. `app/docs/BACKLOG.md:1408`
- **O105** — espera `!` sobre o TXT. `app/docs/BACKLOG.md:1420`
- **O9** — passos de verificação e DIFF registrados. `app/docs/BACKLOG.md:1436`
- **O10** — entrada de medida sobre a rubrica no TXT vigente. `app/docs/BACKLOG.md:1437`
- **GESTAO-HE-FATIA-2-LOTE-E-LIMITE** — espera a troca da S5b. `app/docs/BACKLOG.md:1443`
- **HE-OCORRENCIA-COMO-LINHA** — espera o `!` da troca da S5b. `app/docs/BACKLOG.md:1445`
- **PREVISTO-EM-DUAS-[nome]** — aguarda censo e S5b. `app/docs/BACKLOG.md:1450`
- **LOTE-1-PENDENTES** — leitura, pauta e itens sujeitos a `!`. `app/docs/BACKLOG.md:1453`
- **FOLGA-TRABALHADA-TRES-NUMEROS** — espera `!` de dinheiro. `app/docs/BACKLOG.md:1456`
- **LOTE-ATRASO-ADMITIDO** — registrado para depois da S5b. `app/docs/BACKLOG.md:1458`
- **FECHAMENTO-ZERO-COM-BATIDA** — espera `!` de vínculo. `app/docs/BACKLOG.md:1459`
- **F2** — espera o portão dos contratos estruturais. `app/docs/BACKLOG.md:1478`
- **O28** — espera `!` de dinheiro. `app/docs/BACKLOG.md:1483`
- **O30** — fases seguintes condicionadas ao aceite da fatia anterior. `app/docs/BACKLOG.md:1485`
- **O38** — tratada na p3. `app/docs/BACKLOG.md:1493`
- **O39** — tratada na p1. `app/docs/BACKLOG.md:1494`
- **O40** — premissa original refutada, tripwire no ar e fronteira residual parcialmente absorvida pela O44. `app/docs/BACKLOG.md:1495`
- **O45** — linha de remedição cartão × tela. `app/docs/BACKLOG.md:1500`
- **O50-DESLIGAR-ENCERRA-TUDO** — subvariantes da O50 registradas em sequência, com a cascata de chamados tratada na p4. `app/docs/BACKLOG.md:1506`
- **O50-CELULA-APOS-DESLIGAMENTO** — contrato retirado pelo complemento. `app/docs/BACKLOG.md:1507`
- **ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO** — medida pendente. `app/docs/BACKLOG.md:1508`
- **O50-COMPLEMENTO-LAUDO-1311** — espera a vez e `!` para efeito retroativo. `app/docs/BACKLOG.md:1509`
- **O53** — baixa B registrada e espera os quatro da fila. `app/docs/BACKLOG.md:1512`
- **O58** — espera parecer jurídico. `app/docs/BACKLOG.md:1517`
- **K6-SITIOS-FORA-DO-CARTORIO** — censo após a RAZÃO. `app/docs/BACKLOG.md:1519`
- **UI-RESCISAO-V2** — registrada como complemento da v1. `app/docs/BACKLOG.md:1521`
- **TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO** — registrada para depois da medida. `app/docs/BACKLOG.md:1522`
- **TRAVA-VENCIDA-FONTE** — instrumento. `app/docs/BACKLOG.md:1523`
- **SELOS-GRAVAM-NA-RAIZ** — instr

[truncado em 20000 de 23356 caracteres]

## 13/12 18:00 · sessao f8ba242fabcc · - · - · origem=Ronald (tmux)

### RC1-1 — TEXTO/AVISO

- O autorregistro já aceita o tipo que exige comprovante. `estado_inicial(tipo, False)` retorna `aguardando_documento`, e `criar_ausencia` grava prazo de sete dias. Na PWA, a confirmação mostra o prazo. No app, o POST devolve `ok/id` ou `ja_recebido/id`, e a consulta devolve status e rótulo. A aparência do cliente nativo fica [nao verificado]. O lançamento manual do DP é um ato explícito que passa `status='aprovada'` e prevalece sobre o estado inicial padrão. `app/ponto/services/ausencia.py:475`, `:485`, `:891`, `:926`; `app/ponto/views.py:2631`, `:2766`, `:2785`; `app/api/views.py:1777`, `:1811`, `:1832`.
- O DP pode ver e anexar no drawer. O anexo move a linha para `aguardando_decisao`, e o vencimento sem documento também encaminha ao DP com pauta. O texto do modelo ainda afirma que recusa. A PWA também mostra “obrigatório” pelo indicador de abono, embora permita enviar sem arquivo. `app/templates/ponto/partials/painel_ausencia.html:90`, `:97`; `app/ponto/models.py:587`, `:727`; `app/ponto/services/ausencia.py:1034`, `:1177`; `app/templates/ponto/submeter_ausencia.html:50`, `:83`.
- O menor diff do aval é `app/ponto/models.py:588` e selo em `app/ponto/tests/test_aus_f1_documento_na_porta.py:30` ou teste dedicado de metadado. O cadastro vive em `app/ponto/views_tipos_ausencia.py:70`, `:85`, `:94` → `app/ponto/services/ausencia.py:1759`; o catálogo lê a flag em `app/ponto/catalogo/ausencias.py:249`, `:458`. A tela própria do cadastro usa seu rótulo em `app/templates/ponto/partials/painel_tipo_ausencia.html:36`. A migração histórica guarda a frase antiga em `app/ponto/migrations/0051_tipoausencia.py:20`. Se o escopo incluir a frase visível da PWA, ler `tipos_que_exigem_documento` em `app/ponto/services/ausencia.py:947` e dizer que o documento pode ser enviado depois. O diff textual toca o módulo `models.py` de ausência; preserva os escritores de estado tratados pela LOST (`app/ponto/services/ausencia.py:989`, `:1749`; `app/docs/BACKLOG.md:2665`).
- RED: POST válido de atestado sem arquivo → sucesso, `aguardando_documento`, prazo hoje+7; com PDF válido → `aguardando_decisao`; metadado do campo descreve recebimento e envio posterior. Mutantes: restaurar “Recusa o lançamento” e recusar por falta de arquivo. `app/ponto/tests/test_aus_f1_documento_na_porta.py:30`, `:38`; `app/ponto/models.py:588`; `app/ponto/services/ausencia.py:926`.
- Sonda restante: ler as admissões sem documento por canal e tipo, consultar o juiz `estado_inicial`, expandir pela função `dias_da_ausencia` e deduplicar colaborador/dia; para recusas anteriores, seria necessária a prova da tentativa com motivo. Quantidade e dinheiro exportado [nao verificado]. `app/ponto/services/ausencia.py:926`; `app/ponto/turnos.py:2931`. `app/docs/CORTES.md:534` responde ao recebimento; `app/docs/LEIS.md:528`, `:594` registram conflitos de prazo de CCT, sem alterar esse corte de entrada.

### RC1-2 — FECHA SEM OBRA pelo portão, com divergência no código

- O juiz puro declara vencido quando o limite passou, após avaliar saldo e fim do ciclo. `vencendo` exige `adquirido` pelo juiz e limite até +60 dias. O serviço `periodos_vencendo` lê `status='adquirido'` gravado e aceita qualquer limite até +60, inclusive anterior a hoje. O copiloto agregado mistura os vencidos em “vencendo”, com `ja_vencido`; a ficha individual coloca o atraso no mesmo grupo. `app/ferias/models.py:65`, `:100`, `:255`; `app/ferias/services.py:256`; `app/api/views_mensageria.py:908`, `:951`, `:1053`, `:1103`.
- O chip DP já consulta `vencendo`, ao clicar o resultado repete o SQL antigo. O filtro do PDF de gestão também o repete; o relatório específico tela/CSV já usa o juiz. Os vencidos têm chip próprio e também lista/alerta na inteligência e no cron. A pauta separa as classes, com regra própria de data/saldo. `app/ferias/views.py:37`, `:64`; `app/templates/ferias/lista.html:17`; `app/templates/ferias/_tabela_ferias.html:29`; `app/relatorios/services.py:315`, `:349`; `app/relatorios/views.py:426`; `app/inteligencia/views.py:14`, `:90`, `:268`, `:543`; `app/ferias/management/commands/alertar_ferias_vencendo.py:31`; `app/ferias/situacao.py:192`.
- Foram observados 0 vencidos entre 28 períodos em três empresas na sonda histórica. Colabs e dias atuais, arquivo da sonda citada e dinheiro exportado [nao verificado]. Repetir a sonda no mesmo recorte e também comparar por PK o serviço atual e `vencendo/status_de_periodo` no mesmo dia, preservando empresa/colab, com distintos, saldos e atraso. O backlog só reabre com ≥10 colabs na mesma sonda. `app/docs/BACKLOG.md:769`; `app/docs/CORTES.md:535`; `CLAUDE.md:233`.
- Se reabrir, o menor diff do núcleo é filtrar os candidatos pelo `vencendo` com o mesmo relógio e preservar a interface QuerySet, mais os leitores que repetem SQL para o mesmo pedido (`app/ferias/views.py:64`, `app/relatorios/services.py:318`) e exibição separada de vencidos no JSON (`app/api/views_mensageria.py:951`, `:1103`). Nenhum escritor de período precisa mudar. RED com saldo 10 e ciclo encerrado: limite ontem/status armazenado `adquirido` → só vencido, hoje ou +60 → vencendo, +61 → fora; saldo zero → concedido; ciclo corrente → em curso; `em_curso` armazenado mas `adquirido` pelo juiz entra. Mutante: restaurar filtro SQL velho ou omitir classe de vencido. `app/ferias/models.py:65`, `:255`; `app/ferias/services.py:256`; `app/ferias/test_services_leitura.py:61`. Sem alteração em PAR ou LOST no recorte.

### RC1-3 — FECHA SEM OBRA

- Texto do DP já diz até três frações e uma ≥14. `AgendamentoFerias.clean` consulta o juiz puro, exige uma ≥14 e ≤3 frações ativas. Aceita, por exemplo, 20+10 e, se o restante da porta permite, 14+2. O piso de cinco ficou em outro corte. `app/templates/ferias/agendar.html:10`; `app/ferias/models.py:251`, `:264`, `:357`; `app/ferias/test_frac5_texto_agendar.py:34`; `app/docs/CORTES.md:536`, `:544`.
- Censo do caminho: tela individual `app/ferias/views.py:289`, `:339` e lote `:639` → escritor `app/ferias/services.py:563`, `:588` → `_validar_agendamento` em `app/ferias/views.py:246` → `checar_fracionamento` em `app/ferias/services.py:321` → `clean`. Avisos usam `app/ferias/situacao.py:220`, `:341`, com operador via `app/api/views_mensageria.py:776`, `:794`, `:815`; pedido do colab, ao ser aprovado, materializa com `full_clean` em `app/ferias/services.py:765`, `:802`. Remarcação/correção usa `_trocar_janela`, com verificação de saldo, e o histórico tem porta própria. Esses escritores materializam ausência de férias, mas o RC1-3 encerrado não pede mudanças neles. `app/ferias/services.py:511`, `:537`, `:711`, `:733`, `:743`; `app/ferias/models.py:389`.
- O registro histórico fala em cinco agendados, nenhum <5 dias. Distintos, dias, frota atual e dinheiro exportado [nao verificado]. Sonda read-only por PA, agendamentos `agendado/em_gozo/concluido`, listar as frações pela função real e usar `violacoes_de_fracionamento`; medir também os casos <5, dias desses registros e colaborador/dia, sem interpretar o piso como vigente no juiz. `app/docs/CORTES.md:544`; `app/ferias/situacao.py:115`; `app/ferias/models.py:264`.
- O selo já contém REDs de 20+10 aceito, 13+10 rejeitado, quatro frações rejeitadas, três aceitas e 14+2 sem promessa de cinco na tela. Mutantes: `max` por `min`, `>3` por `>=3`, ressuscitar a frase da menor fração, acrescentar promessa de cinco na tela. `app/ferias/test_frac5_texto_agendar.py:34`, `:43`, `:49`. As CCTs posteriores anotam divergência com a regra genérica por instrumento (PR000573 duas/10 e PR000687 três/14/demais≥5), enquanto o corte do item segue textual. `app/docs/LEIS.md:529`, `:592`; `app/docs/CORTES.md:544`.

_3088 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
