# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 17:37** · publicado em **06/12/2026 17:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 17:37 · sessao 6da91199c4a8 · - · - · origem=Ronald (tmux)

Conferi os 88 sítios das linhas 151–290 do REGISTRO e enviei ao agente principal as provas e os subtotais. O sinal de criação de chamado faz os carimbos das APIs escolherem a célula a julgar e, sob as guardas da lavra, a competência a recalcular. A projeção em `materializacao.py:452` existe no código, mas encontrei apenas testes que exercitam seu ramo, pois os três chamadores de produção fornecem `pergunta`. [app/chamados/signals.py:222](/home/ronald/codex_ws/ae65946fbacd02a1d80f233bbd90fcec43a1944f/app/chamados/signals.py:222) [app/ponto/portas/celula.py:1130](/home/ronald/codex_ws/ae65946fbacd02a1d80f233bbd90fcec43a1944f/app/ponto/portas/celula.py:1130) [app/chamados/services/materializacao.py:452](/home/ronald/codex_ws/ae65946fbacd02a1d80f233bbd90fcec43a1944f/app/chamados/services/materializacao.py:452)

## 06/12 17:36 · sessao fa800ef714d2 · - · - · origem=Ronald (tmux)

Auditei as linhas 292–402 do REGISTRO. As provas de chamada, destinos, juízes e divergências foram enviadas ao agente principal por função e ocorrência.

Os pontos com efeito financeiro demonstrado incluem a guarda de competência, os ramos do motor, a aceitação de batidas, o cartório, o crédito parcial e a lavra de `DiaPago`. O cartório também afeta a retenção do TXT pelo veredito e pelos protestos gravados. app/ponto/janelas.py:96, app/ponto/motor_calculo_v2.py:2663, app/ponto/registro_batida.py:194, app/ponto/services/cartorio.py:2014, app/ponto/services/fechamento.py:1236, app/ponto/services/dia_pago.py:395, app/folha/export.py:1084.

As divergências mais nítidas de classe são `detectar_par_relampago` J→P, pois a data só monta o recorte e o dia vem de `par_completo`, e `flip_automatico` J→E, pois a data alimenta diagnóstico e notas. Em `esmeril_espelho`, :179 conserva J pelo limiar de dias distintos e :186 é evidência E, pois o limiar subsequente conta elementos agrupados pelo valor de HE. app/ponto/management/commands/detectar_par_relampago.py:178, app/ponto/management/commands/detectar_par_relampago.py:181, app/ponto/management/commands/flip_automatico.py:65, app/ponto/management/commands/flip_automatico.py:77, app/ponto/services/esmeril_espelho.py:179, app/ponto/services/esmeril_espelho.py:186.

O fallback civil do oráculo está vivo e coberto em teste. A lavra passa pares já identificados pelo mapa do motor, portanto o efeito do fallback na lavra efetiva fica [nao verificado]. A versão `oraculo` grava sua própria linha de `DiaPago`. app/ponto/calculador/nucleo.py:141, app/ponto/tests/test_calculador_regras.py:171, app/ponto/calculador/alimentacao.py:92, app/ponto/services/fechamento.py:1479, app/ponto/services/fechamento.py:1504.

A contagem independente do literal deu 198 linhas de dados, expandidas em 232 sítios, dos quais 87 J, 90 P e 55 E. As seis chaves de `FORMAS_LEGADAS` abrangem oito expressões já presentes no REGISTRO. app/ponto/tests/test_contract_no_batida_date.py:124, app/ponto/tests/test_contract_no_batida_date.py:134, app/ponto/tests/test_contract_no_batida_date.py:150, app/ponto/tests/test_contract_no_batida_date.py:497.

## 06/12 17:35 · sessao 6ab5069c9402 · - · - · origem=Ronald (tmux)

Auditei os 78 ordinais de 60 linhas do REGISTRO entre 403 e 483. Pela classe registrada, são 52 DINHEIRO, 7 TELA, 14 COMANDO e 5 RELATORIO. A classificação mantém explícito o fallback de `papel_por_minuto_da_ata` presente no código sem chamador de produção encontrado que omita `batidas`. `app/ponto/tests/test_contract_no_batida_date.py:403`, `app/ponto/tests/test_contract_no_batida_date.py:483`, `app/ponto/turnos.py:1610`, `app/ponto/turnos.py:1910`, `app/ponto/turnos.py:2271`, `app/ponto/motor_calculo_v2.py:548`, `app/ponto/services/fechamento.py:403`.

A cadeia de `_autoresolve_f2_f4` alcança o fechamento quando a transição da cobrança altera a ata ou o veredito. A escolha civil do chamado acontece antes da transição que aciona o cartório. `app/ponto/services/triagem_batida.py:590`, `app/ponto/services/triagem_batida.py:611`, `app/chamados/models.py:683`, `app/chamados/models.py:313`, `app/chamados/signals.py:230`, `app/ponto/services/cartorio.py:2037`, `app/ponto/portas/celula.py:1130`.

## 06/12 17:32 · sessao c941b103d332 · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: obter a trilha do FM 2761 e medir a frota em leitura | onde: app/ponto/services/fechamento.py:504

**O FM 2761 de 07/2026 está no universo na foto fornecida.** A sonda mostra `no_universo True` nos sete FMs do col145. A situação na data da criação e na data da aprovação é [nao verificado].

### 1. Quem criou e quem aprovou

- **Criação.** O FM traz `criado_em` de **31/07/2026 às 00:50:25.614606 UTC−3**. A função que cria na cópia é `recalcular_fechamento_mes`, via `get_or_create` com status `aberto`. O botão Recalcular, o comando com `--apply` e o recálculo por evento chamam essa função. O trecho fornecido não inclui eventos de `LogAuditoria`. Usuário e porta que disparou a criação em julho [nao verificado]. `app/ponto/models.py:481`, `app/ponto/services/fechamento.py:1165`, `app/ponto/views.py:1284`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/services/fechamento.py:2173`.
- **Aprovação.** O FM traz `aprovado_por=656` e `aprovado_em` de **19/08/2026 às 15:17:55.367386 UTC−3**. O ato pelo `LogAuditoria` e a função que o executou em agosto são [nao verificado]. Na cópia, `aprovar_lote` grava tanto para o botão do Ponto quanto para **Gerar TXT**. `aprovar` grava para a aprovação individual. Como `atualizado_em` é anterior à aprovação na sonda, os carimbos são compatíveis com o `update()` de `aprovar_lote`, que preserva esse campo. O TXT registra `aprovacao_por_geracao` com `objeto_id=0`, competência, empresa e quantidade, sem discriminar os FMs. `app/ponto/models.py:474`, `app/ponto/models.py:482`, `app/ponto/services/fechamento.py:1588`, `app/ponto/services/fechamento.py:1600`, `app/ponto/views.py:1394`, `app/ponto/views.py:1547`, `app/folha/views.py:215`.
- **Demais escritores de linhas existentes na cópia.** O recálculo atualiza os campos derivados e preserva o carimbo de aprovação. `restaurar_fechamento` atualiza os campos recebidos. As reaberturas limpam o carimbo e as invalidações atualizam os campos de projeção. `app/ponto/services/fechamento.py:1368`, `app/ponto/services/fechamento.py:1384`, `app/ponto/services/fechamento.py:1611`, `app/ponto/services/fechamento.py:1619`, `app/ponto/services/fechamento.py:1674`, `app/ponto/services/fechamento.py:1736`, `app/ponto/services/fechamento.py:1938`, `app/ponto/services/fechamento.py:1985`.

### 2. Desligamento, competência e portas

- **Regra do universo.** Quem tem `situacao='desligado'` entra se `data_demissao` for igual ou posterior ao **início** da janela da empresa. Data nula ou anterior exclui. Com corte 21, a janela de 07/2026 vai de **21/06 a 20/07**. A sonda não traz a situação, a data de desligamento nem o corte efetivo do col145 [nao verificado]. `app/colaboradores/services/desligamento.py:38`, `app/ponto/services/fechamento.py:554`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:66`.
- **Nascimento e aprovação.** `recalcular_fechamento_mes` parte do universo e só o restringe ao receber IDs. O endpoint **Aprovar em lote** opera sobre FMs abertos já existentes e pode carimbar um FM fora do universo se ele passar pelas travas. Com `0,00 h`, o lote sem seleção barra por `conta_vazia`. Com IDs selecionados, dispensa essa trava e mantém as de turno aberto e 12×36 sem âncora. A aprovação individual exige leitura no universo, e o TXT monta seus candidatos a partir dessa apuração. Qual porta foi usada no FM 2761 [nao verificado]. `app/ponto/services/fechamento.py:722`, `app/ponto/views.py:1302`, `app/ponto/views.py:1336`, `app/ponto/views.py:1394`, `app/ponto/views.py:1512`, `app/folha/export.py:934`, `app/folha/views.py:181`.
- **Saldo na rescisão.** A posição lê o saldo gravado do último FM `aprovado` ou `exportado`, sem filtro de universo. Na amostra, ela selecionaria o **2761**, com saldo `0,0 h`. A data do rótulo vem do fim da janela desse FM. `app/folha/services/rescisao.py:71`, `app/folha/services/rescisao.py:125`.

### 3. Outros FMs da frota

**Zero no recorte do col145. Total da frota [nao verificado].** Para medir em leitura, selecionar FMs com `status` em `('aprovado', 'exportado')`, excluir o `pk=2761` para contar os demais e, em cada par `(mes, ano)`, excluir os `colaborador_id` retornados por `universo_da_competencia(mes, ano)`. Contar as linhas restantes por competência, empresa e status, e somar. `app/ponto/models.py:401`, `app/ponto/services/fechamento.py:504`, `app/ponto/services/fechamento.py:554`.

## 06/12 17:32 · sessao 48b25c538629 · - · - · origem=Ronald (tmux)

- A sonda mostra o FM 2761 `aprovado`, `no_universo=True`, criado em **31/07/2026 00:50:25.614606 UTC−3** e com carimbo do usuário **656** em **19/08/2026 15:17:55.367386 UTC−3**. O trecho não inclui linhas de `LogAuditoria`. Autor da criação, identidade além do ID e portas acionadas em produção [nao verificado]. Os campos do carimbo e os timestamps são definidos em `app/ponto/models.py:474-482`.
- O escritor regular de criação na cópia é `recalcular_fechamento_mes`, com `get_or_create` que nasce `aberto` em `app/ponto/services/fechamento.py:1157-1168`. Grava cálculos de abertos em `:1361-1368` e atualiza cálculos dos demais preservando o carimbo em `:1369-1385`. Entradas que convergem nele incluem botão Recalcular (`app/ponto/views.py:1284`), CLI `--apply` (`app/ponto/management/commands/recalcular_fechamento.py:121-132`), recálculo por evento (`app/ponto/services/fechamento.py:2142,2173`) e regeneração de exportada (`app/ponto/portas/regen_exportada.py:190`). A CLI e o recálculo por evento trazem referências a 24/09 e 27/09 no código, respectivamente, então o censo atual não permite atribuí-los a julho (`app/ponto/management/commands/recalcular_fechamento.py:1-12`, `app/ponto/services/fechamento.py:2100`).
- Os escritores de aprovação são `aprovar_lote` (`app/ponto/services/fechamento.py:1588-1597`) para o botão de lote (`app/ponto/views.py:1394`) e o carimbo do TXT (`app/folha/views.py:215-225`), e `aprovar` (`app/ponto/services/fechamento.py:1600-1605`) para a aprovação individual (`app/ponto/views.py:1547`). `atualizado_em` anterior a `aprovado_em` é compatível com os dois atos de `aprovar_lote`; `aprovar` usa `save()` integral e aciona o `auto_now` (`app/ponto/models.py:482`). O TXT registra evento agregado `aprovacao_por_geracao` com `objeto_id=0` (`app/folha/views.py:223-225`). No censo de alterações da linha, `restaurar_fechamento` pode atualizar campos explicitamente recebidos, inclusive os do carimbo, pois a implementação exclui apenas as chaves identificadoras (`app/ponto/services/fechamento.py:1644-1654,1665-1679`). Reaberturas e invalidações gravam em `app/ponto/services/fechamento.py:1611,1619,1736,1938,1985`.
- Pela regra, estado desligado é `situacao='desligado'`; nesse estado só entra com demissão não nula e igual ou posterior ao início da janela da empresa. O filtro tem limite inferior, sem limite superior (`app/colaboradores/services/desligamento.py:26-47`, `app/ponto/services/fechamento.py:554-565`, `app/ponto/janelas.py:22-33,66-69`). A sonda não inclui situação, data ou corte e os sete FMs constam `True`. O recálculo usa obrigatoriamente o universo (`app/ponto/services/fechamento.py:721-726`). O botão de lote começa com FMs gravados e carimba os que passam pelas travas, sem confrontar o universo (`app/ponto/views.py:1302-1308,1327-1344,1394`). Conta vazia trava o modo cego, e a seleção explícita dispensa essa trava (`app/folha/export.py:937-942`, `app/ponto/views.py:34,1336`). Na cópia, aprovação individual recusa `fechamento_lido is None` (`app/ponto/views.py:1512-1517`), e TXT usa apuração no universo (`app/folha/views.py:181-188,215-221`). A tela de rescisão escolhe o último FM gravado `aprovado` ou `exportado` (`app/folha/services/rescisao.py:71-85`).
- Frota [nao verificado]. Em sonda somente leitura, filtrar `status__in=('aprovado','exportado')`, agrupar as competências existentes e, para cada `(mes, ano)`, contar os FMs cujo `colaborador_id` está fora de `universo_da_competencia(mes, ano).values('pk')`. Reportar total e por competência e status, excluindo o PK 2761 em “outros” (`app/ponto/models.py:401-413`, `app/ponto/services/fechamento.py:554-565`). Para a trilha complementar, buscar também `Colaborador/145` para o desligamento (`app/colaboradores/services/desligamento.py:265-270`) e `FechamentoMensal/0` para a aprovação do TXT (`app/folha/views.py:223-225`).

## 06/12 17:32 · sessao ef44aa1b62f7 · - · - · origem=Ronald (tmux)

A sonda mostra o FM 2761 aprovado e dentro do universo (`no_universo=True`), assim como os outros seis FMs do col145. A data de demissão, a situação cadastral, o corte da empresa e o pertencimento na data dos atos são [nao verificado]. O predicado da cópia inclui quem não está em situação `desligado` ou tem `data_demissao >= início` da janela da empresa. O predicado não testa o fim. `app/ponto/services/fechamento.py:554`, `app/colaboradores/services/desligamento.py:38`, `app/ponto/janelas.py:66`.

- **Criação** — O FM traz `criado_em` de 31/07/2026 às 00:50:25.614606 UTC−3. Criador e ato de `LogAuditoria` [nao verificado]. `recalcular_fechamento_mes` é o escritor de criação localizado na cópia e insere com `get_or_create`, status inicial `aberto`, após filtrar pelo universo. `app/ponto/models.py:481`, `app/ponto/services/fechamento.py:626`, `app/ponto/services/fechamento.py:722`, `app/ponto/services/fechamento.py:1165`.
- **Aprovação** — O FM traz usuário de ID `656` e 19/08/2026 às 15:17:55.367386 UTC−3. Atribuição pelo `LogAuditoria` e escritor histórico [nao verificado]. `aprovar_lote` é chamado pelo botão da competência e pela geração de TXT. `aprovar` é chamado pela porta individual. O `atualizado_em` anterior ao carimbo de aprovação é compatível com a escrita em lote, que não altera esse campo, enquanto a individual faz `save()` com `auto_now`. O log do TXT é agregado, com `objeto_id=0`. `app/ponto/models.py:474`, `app/ponto/models.py:482`, `app/ponto/services/fechamento.py:1588`, `app/ponto/services/fechamento.py:1600`, `app/ponto/views.py:1394`, `app/ponto/views.py:1547`, `app/folha/views.py:215`, `app/folha/views.py:223`.
- **Lacuna de escopo da aprovação** — O botão em lote recebe FMs gravados, abertos e filtrados por competência, empresa opcional e IDs opcionais, sem filtrar pelo universo. A seleção explícita dispensa `conta_vazia`, mas aplica as demais travas. O caminho individual lê o universo e recusa quando não obtém apuração. O TXT usa a apuração do mesmo universo e só carimba linhas classificadas para entrar. `app/ponto/views.py:34`, `app/ponto/views.py:1302`, `app/ponto/views.py:1328`, `app/ponto/views.py:1336`, `app/ponto/views.py:1512`, `app/ponto/services/fechamento.py:2088`, `app/folha/views.py:181`, `app/folha/views.py:215`.
- **Contagem na frota** — [nao verificado]. Proposta em leitura: selecionar `FechamentoMensal` com `status__in=('aprovado','exportado')`, excluir `pk=2761` para contar os demais, iterar pelos pares distintos `mes, ano` e para cada par excluir `colaborador_id__in=universo_da_competencia(mes, ano).order_by().values('pk')`. Somar e exibir por competência e status. `app/ponto/models.py:401`, `app/ponto/services/fechamento.py:554`.

## 06/12 17:32 · sessao 03b3629a5c97 · ACORDA-FATIA2-0612 · construtor · origem=Code

**Cura aplicada.** O selo `test_colher_rc.sh` passou com 11 casos. [Saída final do selo](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:155) [nao verificado]

- `travada` exige `lei`, `!`, `B3` ou `pre-requisito` com motivo nomeado. `nova/r.rc` e `raiz.rc` são recusados como motivo e geram `RC SEM PROXIMA` quando aparecem no plano legado. [Regra](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:464) · [Teste](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:209)
- O ramo armado usa `Acorda.vai_consumir` com o teto de 180 s. A recusa de publicar um plano novo sobre caminhos reservados fica na porta de colheita. [Juiz](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:324) · [Ramo armado](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:448) · [Publicação](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/colher_rc.py:111)

**RED-CERTO.** Os três casos falharam por `AssertionError` na base `58c3fb1d2`. Os mutantes voltaram a aceitar um `.rc` pendente como trava, omitiram o teto e reintroduziram `rcs_reservados` no ramo armado. Cada mutante derrubou seu caso, e o mutante combinado derrubou os três. [RED na base](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:1) · [Mutantes](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:68)

O commit ficou pendente porque o índice da worktree está fora das raízes autorizadas. A mensagem com `OBRA` e os seis campos de `LEI-AKITA` está no relatório. `test_disjuntor.sh` [nao verificado]. O cenário integrado cria `.git` e executa commits e merges. Certificação pelo Code, veredito do Opus e medição em produção [nao verificado]. [Índice da worktree](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/red_certo_acorda_fatia2_0612.txt:205) · [Cenário do Disjuntor](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_disjuntor.sh:1344) · [Relatório](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:1) [nao verificado]

## 06/12 17:32 · sessao 213a1281166b · - · - · origem=Ronald (tmux)

O FM 2761 aparece com `no_universo=True` na sonda. Todos os sete FMs do col145 estão no universo das respectivas competências e apenas o de julho está aprovado. A sonda fornecida deixa a situação cadastral, `data_demissao`, o corte da empresa e os atos do `LogAuditoria` [nao verificado]. O registro mostra criação às **00:50:25.614606 de 31/07/2026** e aprovação atribuída ao usuário **656**, às **15:17:55.367386 de 19/08/2026**, ambos UTC−3, conforme os campos do modelo em `app/ponto/models.py:474-482`.

O universo inclui quem tem situação diferente de `desligado` e quem tem `data_demissao` a partir do início da janela da empresa, inclusive após o fim. Julho de 2026 começa no dia de corte de junho. Com corte 21, a janela vai de 21/06 a 20/07. A condição que incluiu o col145 está [nao verificado]. `app/colaboradores/services/desligamento.py:26-47`, `app/ponto/services/fechamento.py:550-565`, `app/ponto/janelas.py:22-33`, `app/ponto/janelas.py:48-69`.

`recalcular_fechamento_mes` parte do universo, restringe por IDs quando fornecidos, cria `aberto` e conserva os carimbos de aprovação ao recalcular. `app/ponto/services/fechamento.py:721-726`, `app/ponto/services/fechamento.py:1165-1168`, `app/ponto/services/fechamento.py:1361-1384`.

`aprovar_fechamento` pode aprovar um FM aberto de fora do universo pelo filtro de competência e status. A seleção por IDs dispensa a trava de `conta_vazia`, aplicável aos FMs de 0 h, e mantém as travas de turno e âncora. `aprovar_lote` grava por `update`, compatível com `aprovado_em` posterior a `atualizado_em`. A autoria desse ato permanece [nao verificado]. `app/ponto/views.py:34-52`, `app/ponto/views.py:1302-1308`, `app/ponto/views.py:1322-1344`, `app/ponto/views.py:1390-1395`, `app/folha/export.py:934-954`, `app/ponto/services/fechamento.py:1588-1605`.

A aprovação individual exige saída de `fechamento_lido`; o TXT também obtém candidatos por leitura do universo e registra a aprovação em lote no `LogAuditoria` com `objeto_id=0`. `app/ponto/views.py:1512-1517`, `app/ponto/views.py:1546-1548`, `app/ponto/services/fechamento.py:2082-2090`, `app/folha/views.py:181-191`, `app/folha/views.py:215-225`.

O saldo da rescisão seleciona o FM aprovado ou exportado mais recente pela competência, usa seu saldo gravado e rotula com o fim da janela. Pelos sete FMs fornecidos, essa seleção retorna o 2761. `app/folha/services/rescisao.py:71-85`, `app/folha/services/rescisao.py:125`.

O total da frota está [nao verificado]. Para medi-lo em leitura, listar competências distintas dos FMs `aprovado`/`exportado`, excluir em cada competência os FMs cujo `colaborador_id` pertença a `universo_da_competencia(mes, ano)`, excluir `pk=2761` para o total de outros e contar por status e competência. `app/ponto/models.py:401-413`, `app/ponto/services/fechamento.py:550-565`.

## 06/12 17:24 · sessao dbe5bc3c09a8 · UI-RESCISAO · leitura · origem=Code

RESUMO: achado 1 | proximo: conferir a trilha de criação e aprovação do FM 07/2026 do col145 e aplicar o mesmo diagnóstico aos colabs do item 5 | onde: app/folha/services/rescisao.py:74

## 1. De onde vêm o saldo e a data

- `GET /folha/rescisao/` abre o drawer com a lista. O link do colaborador faz `GET /folha/rescisao/<id>/`. A view `posicao` exige `ver_folha`, busca o PK entre os colaboradores visíveis ao usuário e chama `rescisao.posicao` quando há `data_demissao`. `app/config/urls.py:34` `app/folha/urls.py:8` `app/folha/urls.py:13` `app/templates/folha/_rescisao_colaborador.html:1` `app/folha/views_rescisao.py:26` `app/folha/views_rescisao.py:50`
- `rescisao.posicao` chama `saldo_banco_da_rescisao(colaborador)`. A relação reversa `colaborador.fechamentos` fixa o colaborador pela FK. A consulta aceita `status IN ('aprovado', 'exportado')`, ordena por `ano DESC, mes DESC` e pega a primeira linha, lendo apenas `ano`, `mes` e `saldo_banco_horas`. A chave é única por colaborador, mês e ano. A consulta percorre todas as competências desse colaborador, sem filtro adicional de empresa, vínculo, universo, data do desligamento ou carimbo de derivação. `app/folha/services/rescisao.py:71` `app/folha/services/rescisao.py:119` `app/ponto/models.py:408` `app/ponto/models.py:484`
- O valor é o `saldo_banco_horas` gravado, formatado com duas casas. A data é o **fim da competência do FM escolhido**, calculado por `janela_fechamento(mes, ano, colaborador.empresa)` com o corte do cadastro atual da empresa. Com corte 21, julho/2026 vai de 21/06 a 20/07. O template imprime o rótulo e o valor recebidos. Isso explica a data do smoke se o FM selecionado foi o de julho, como registrado no aval. `app/folha/services/rescisao.py:80` `app/ponto/janelas.py:22` `app/ponto/janelas.py:62` `app/templates/folha/_rescisao_posicao.html:38` `app/docs/PROMPTS.md:3598`

## 2. Quem grava e como pode aparecer um FM aprovado e zerado

- **Criação em produção.** A porta declarada é `ponto/services/fechamento.py`. O ponto de inserção encontrado é `mensais.get_or_create` em `recalcular_fechamento_mes`, pela chave `(colaborador, mes, ano)`, com `status='aberto'`. O recálculo grava o aberto por `save()` e atualiza os campos calculados de linhas já fechadas por `update()`, preservando o status. O botão Recalcular, o comando com `--apply`, o recálculo por evento e a regeneração delegam ao mesmo serviço. `app/core/portas.py:503` `app/ponto/services/fechamento.py:1159` `app/ponto/services/fechamento.py:1361` `app/ponto/services/fechamento.py:1404` `app/ponto/views.py:1284` `app/ponto/management/commands/recalcular_fechamento.py:130` `app/ponto/services/fechamento.py:2142` `app/ponto/services/fechamento.py:2173` `app/ponto/portas/regen_exportada.py:190`
- **Demais `save()` identificados.** `aprovar` salva a linha já buscada por PK pela view. `reabrir` salva os três campos do carimbo da linha existente. O `save` do modelo protege a reedição de um aprovado e delega a persistência, sem guarda de universo. Os dois scripts de restauração em `bin/` usam `save(update_fields=...)` apenas quando encontram uma linha. Os construtores do ramo de leitura e de `fechamento_em_memoria` ficam em memória. As chamadas diretas de criação nos testes semeiam fixtures, como as da própria rescisão. `app/ponto/views.py:1502` `app/ponto/views.py:1547` `app/ponto/views.py:1473` `app/ponto/views.py:1484` `app/ponto/services/fechamento.py:1600` `app/ponto/services/fechamento.py:1614` `app/ponto/models.py:495` `bin/restore_relavratura_10_2026.py:74` `bin/restore_o263_comp10.py:43` `app/ponto/services/fechamento.py:1138` `app/ponto/services/fechamento.py:2055` `app/folha/tests/test_rescisao.py:147`
- **Guarda do escritor atual.** `recalcular_fechamento_mes` começa por `universo_da_competencia`. O predicado inclui quem tem situação diferente de `desligado` ou tem `data_demissao >= início da janela` da própria empresa. Para quem consta como desligado, demissão anterior ao início ou data nula deixa a pessoa fora. É uma guarda de cadastro e janela. O filtro de entrada dispensa checagem de admissão e de vínculo de escala vigente. Informar o ID do colaborador só restringe o universo. `app/colaboradores/services/desligamento.py:38` `app/ponto/services/fechamento.py:550` `app/ponto/services/fechamento.py:721` `app/ponto/services/fechamento.py:827`
- **Como o zero pode chegar a aprovado.** O recálculo grava `0.0` no saldo quando a consulta da janela fica sem batidas apuráveis e sem ausências de folha. O código documenta um defeito anterior que admitia desligados entre o dia 2 e o corte real da empresa e lhes gravava FM zerado. Uma linha também pode passar a ficar fora após o cadastro mudar. Sobre uma linha aberta já existente, **Aprovar em lote com seleção** pode carimbar `aprovado` mesmo fora do universo atual, se as demais travas passarem. O lote parte dos FMs abertos, dispensa `conta_vazia` na seleção e usa `travas_aprovacao`, mesmo quando o veredito do TXT indica rescisão. A aprovação individual consulta `fechamento_lido` e recusa quando ele não responde. A aprovação pelo TXT também parte do universo da apuração e exige veredito `entra`. `app/ponto/services/fechamento.py:535` `app/ponto/services/fechamento.py:841` `app/ponto/services/fechamento.py:1348` `app/colaboradores/services/desligamento.py:166` `app/ponto/views.py:1302` `app/ponto/views.py:1321` `app/ponto/views.py:1336` `app/ponto/views.py:1394` `app/ponto/services/fechamento.py:1588` `app/folha/export.py:936` `app/folha/export.py:972` `app/ponto/views.py:1512` `app/folha/views.py:181` `app/folha/views.py:215`
- **Col145.** O aval registra o FM de julho aprovado, zerado e fora do universo. A posição aceita essa linha porque a seleção usa a FK e o status, sem consultar o universo. A origem histórica da linha, a data de desligamento usada na criação e o ato que a aprovou seguem **[nao verificado]**. Os campos `criado_em`, `aprovado_em` e `aprovado_por` são pontos de partida para conferir a trilha. `app/docs/PROMPTS.md:3598` `app/folha/services/rescisao.py:71` `app/ponto/models.py:474`

## 3. Por que os rótulos variam

| Condição | O que sai |
|---|---|
| Há FM aprovado ou exportado | `Saldo em DD/MM/AAAA`, com o fim da competência vencedora e o valor gravado, inclusive `0,00 h`. A data pode variar pela competência escolhida ou pelo corte da empresa. `app/folha/services/rescisao.py:74` `app/folha/services/rescisao.py:82` `app/folha/tests/test_rescisao.py:147` `app/folha/tests/test_rescisao.py:177` |
| Nenhum FM passa pelo filtro de status, inclusive quando só há aberto | `Saldo de banco de horas` / `sem fechamento`. `app/folha/services/rescisao.py:74` `app/folha/tests/test_rescisao.py:117` |
| Cadastro sem `data_demissao` | A view entrega `posicao=None` e o template mostra `Sem data de desligamento registrada.` `app/folha/views_rescisao.py:56` `app/templates/folha/_rescisao_posicao.html:99` |

A diferença de texto ou data, isoladamente, é prevista pelos ramos acima. A mesma causa do col145 se aplica aos outros casos em que o FM vencedor também falha em `universo_da_competencia`. Os FMs vencedores dos demais colaboradores do item 5 seguem **[nao verificado]**. `app/folha/services/rescisao.py:71` `app/ponto/services/fechamento.py:550` `app/docs/PROMPTS.md:3598`

## 4. Autoridade e LEI-AKITA 2

O aval da v1 escolheu como fonte o **saldo gravado do último FM fechado**, com rótulo no fim da competência. A decisão documenta a falta de uma autoridade para saldo numa data arbitrária dentro da competência e veda criar juiz novo ou calcular saldo até a data. O motor fornece saldo do período e `janela_fechamento` dá as datas da competência. `app/docs/PROMPTS.md:3527` `app/docs/RELATO.md:906` `app/ponto/motor_calculo_v2.py:3728` `app/ponto/janelas.py:66`

A posição **lê o valor gravado** e usa a autoridade de calendário. `saldo_banco_da_rescisao` decide localmente qual FM vence e compartilha essa seleção com o PDF. O ponto da LEI-AKITA 2 neste achado é a seleção ignorar a autoridade já existente para **quem pertence à competência**, `universo_da_competencia`. `fechamento_lido` já respeita essa autoridade para um mês e ano explícitos. `CLAUDE.md:14` `app/folha/services/rescisao.py:71` `app/relatorios/pdf_espelho.py:735` `app/ponto/services/fechamento.py:504` `app/ponto/services/fechamento.py:2082`

## 5. Quem mais lê

| Leitor | Filtro ou fonte |
|---|---|
| **PDF da rescisão** | Mesmo filtro e mesmo rótulo, pela chamada ao próprio `saldo_banco_da_rescisao`. Uma emissão nova pode repetir o achado. O histórico serve os bytes já registrados. `app/relatorios/pdf_espelho.py:735` `app/relatorios/pdf_espelho.py:496` `app/folha/views_rescisao.py:81` `app/folha/views_rescisao.py:108` |
| **Holerite** | Lê registros `Holerite` e seus PDFs. A matriz usa documentos por empresa e competência, com seu universo de vínculo. `app/holerite/views.py:1216` `app/holerite/views.py:1375` `app/holerite/matriz.py:80` `app/holerite/matriz.py:138` |
| **TXT mensal** | Consulta FM gravado por empresa, mês e ano, com `aberto/aprovado`, para existência e carimbo. A geração monta as rubricas com os objetos da apuração e só emite quem tem veredito `entra`. A consulta direta do montador, quando recebe `fechamentos=None`, também fixa empresa, mês, ano e `aberto/aprovado`. `app/folha/views.py:155` `app/folha/views.py:181` `app/folha/views.py:234` `app/folha/export.py:792` `app/folha/export.py:819` |
| **Painel lateral e lista de fechamento** | O painel busca o PK por colaborador, mês e ano e lê os números via `fechamento_lido`. A tela mensal e seu lote consultam a competência explícita e restringem ao `universo_da_competencia`. `app/ponto/views.py:1011` `app/ponto/views.py:1020` `app/ponto/views.py:1108` `app/ponto/views.py:1143` `app/ponto/views.py:1166` |
| **Outras leituras próximas** | O histórico da Inteligência ordena por `-ano, -mes` por colaborador, com qualquer status. O painel da Inteligência e o dashboard do supervisor leem a competência corrente por empresa. `marcos_da_competencia` aceita `aprovado/exportado` sem checar o universo, mas testa existência por empresa e competência explícita. Assim, uma linha fora do universo pode contar para o marco `aprovada`. `app/inteligencia/resumo.py:36` `app/inteligencia/views.py:112` `app/core/views.py:426` `app/ponto/janelas.py:104` `app/ponto/services/fechamento.py:1818` |

Leitura estática entregue na resposta, conforme a restrição de só leitura. A correspondência com o hash informado e a trilha do registro em produção ficam **[nao verificado]**.

## 06/12 17:16 · sessao 70131a123680 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

**c85 verde no recorte local.** Os mesmos 121 testes sem banco passaram de 47 erros e 2 falhas para zero. São 84 testes dos três módulos autorizados e 37 dos cinco arquivos tratados na c84. O diff dos três dublês fica na cópia para o Code. [r.md:1](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:1) [nao verificado]

No pai main `18eb4d592`, O66 ainda não existia, E4B passou nos 60 casos e dispensa passou nos oito casos do pai com a fronteira Django substituída em memória. A comparação AST confirmou que os 84 métodos de teste da cópia foram preservados. [r.md:7](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:7) · [r.md:16](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:16) · [r.md:22](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:22)

Cada mutante testado em memória provocou falha de asserção e zero erros:

- **O66.** Fixar `dispensa_falta_de_batida=False` fez o caso pós-demissão voltar a acusar furo. [r.md:30](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:30)
- **Dispensa.** Retirar `dispensar_por_ausencia` da montagem da ata sem adesão deixou a lâmpada apagada. [r.md:31](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:31)
- **E4B.** Esvaziar a lista de cobranças legadas elegíveis eliminou a nota exigida pelo teste. [r.md:32](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:32) [nao verificado]
- **c84.** Desativar a guarda de competência sobrescreveu a foto anterior. Substituir T4.2 pelo corte cru de demissão derrubou o insumo de cadastro. Consultar as células de novo rompeu a identidade da instância, e retirar o cache duplicou a carga de regeneração. [r.md:33](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:33)

Suíte integral, produção e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 06/12 17:12 · sessao 0f730e78d44f · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado | proximo: ajustar a guarda D3 ao alcance da lei antes de repetir a medida | onde: medida_d3.py:139

**1. Qual escrita e qual competência?** O veto ocorreu no `UPDATE` de uma `DisputaSupervisao` já aberta, selecionada pelo colaborador. O `save` atualiza `contexto` e, se a lista mudou, `motivos`. A disputa agrega ocorrências de vários dias. A célula que disparou a emissão veio da fila de competências **não entregues**, e `cel.data` foi passada como a data da nova ocorrência. A D3 vetou pelo `chamado_id` da disputa, pois esse ID estava no conjunto protegido por uma pergunta ou célula de janela exportada, ou pelo dia do próprio chamado apurado com `dia_do_fato(..., fortes=True)`. `c4.out:9–10`, `c4.out:17–34`, `app/chamados/services/disputa_emissao.py:539–580`, `app/chamados/services/fabrica_da_celula.py:172`, `medida_d3.py:53–70`, `medida_d3.py:133–139`, `medida_d3.py:191–220`.

A competência exata do vínculo, a empresa, o dia e qual critério incluiu o chamado na guarda estão **[nao verificado]**. A única linha ativa da `GUARDA_COMPETENCIA` é `(9, 2026)`, em `app/ponto/services/fechamento.py:39`. Ela cobre o recálculo do fechamento das empresas que exportaram **09/2026**. A D3 monta suas janelas a partir de todas as entregas reconhecidas por `competencia_entregue`, então o veto sozinho não identifica a linha de setembro. `app/ponto/services/fechamento.py:746–748`, `app/ponto/services/fechamento.py:828–830`, `app/ponto/services/fechamento.py:1845–1857`, `medida_d3.py:160–166`, `medida_d3.py:202–220`.

**2. Qual lei responde?** **L-113 e L-050/O44**, com o corte de emissão **F1C4-3**. A L-113 responde expressamente que um chamado pode nascer mesmo em competência já paga. A L-050/O44 mantém a emissão em dia de trabalho exportado. Para o limbo (`trabalha=None`) em competência entregue, a fábrica manda o dia e o motivo à Pauta DP. Quando a emissão é devida e há disputa aberta, a porta agrega nela pelo colaborador. `app/docs/LEIS.md:91`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:369`, `app/docs/RELATO.md:9156`, `app/chamados/services/fabrica_da_celula.py:210–231`, `app/chamados/services/disputa_emissao.py:539–580`.

A disputa pertence ao fluxo de **chamados**, com vínculo a `ChamadoColaborador`. **Pauta DP** é o encaminhamento da diferença entre pago e devido na L-092 e também o destino específico do limbo entregue. Em DINHEIRO 2, o **gravado** protegido no caminho genérico é `FechamentoMensal` da competência guardada. DINHEIRO 3 disciplina o TXT e seu histórico. É esse o alcance de “exportada = Pauta DP sem tocar o gravado” sobre dinheiro. A **L-088 + ATELA-L088** manda a pergunta própria do sem par nascer da lavra de `FURO_PARCIAL` e limita essa mudança da ATELA à competência não exportada. `app/chamados/models.py:1910–1931`, `app/docs/LEIS.md:120`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155–156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–44`, `CLAUDE.md:174–179`, `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:3578`.

**3. O que a D3 veta?** Instala `BEFORE INSERT OR UPDATE OR DELETE` em 11 tabelas, pelos modelos abaixo. `medida_d3.py:128–149`.

- **Por instrução SQL, sem recorte de competência:** `ExportacaoDominio`, `FechamentoMensal`, `DiaPago` e `Batida`. `medida_d3.py:96–98`, `medida_d3.py:128–132`.
- **Por linha, olhando `OLD` e/ou `NEW`:** `CelulaDia`, `EventoCelula`, `PerguntaDisputa`, `DecisaoPergunta`, `ChamadoColaborador`, `FollowupChamado` e `DisputaSupervisao`. O gatilho casa a data com a janela ou usa IDs protegidos, conforme os argumentos de cada tabela. Para a disputa, o critério é exclusivamente o `chamado_id` protegido. A sonda ainda instala um `pre_save` em `ChamadoColaborador` pelo dia forte do fato. `medida_d3.py:99–120`, `medida_d3.py:133–139`, `medida_d3.py:231–244`.

**Sim, a D3 é mais larga que a lei.** Ela barra inclusive um acerto em `Batida` de competência aberta e a agregação de uma ocorrência de dia aberto a uma disputa cujo chamado já está no conjunto protegido. O segundo caso é o que explica o veto em `:579`. `medida_d3.py:96–118`, `medida_d3.py:128–139`, `app/docs/LEIS.md:155`, `app/chamados/services/disputa_emissao.py:539–580`, `c4.out:9–10`, `c4.out:33–34`.

**4. O que muda na c4 e como classificar?** Comparei `f7d4baa31` com seu pai `8df352159`. A c4 muda a classificação do sem par e a ordem em que a ata alimenta o julgamento dos chamados, preserva o filtro de competência entregue para o novo protesto e trata a recusa de repasse por colaborador no comando do cron. A chamada geral da fábrica continua no mesmo ramo de `julgar_colab`, e `fabrica_da_celula.py` e `disputa_emissao.py` são idênticos aos do pai. `app/docs/RELATO.md:504`, `8df352159:app/ponto/services/cartorio.py:1104`, `8df352159:app/ponto/services/cartorio.py:1592`, `f7d4baa31:app/ponto/services/cartorio.py:1103`, `f7d4baa31:app/ponto/services/cartorio.py:1566–1596`, `f7d4baa31:app/ponto/management/commands/processar_cartorio.py:65–76`, `app/chamados/services/fabrica_da_celula.py:219`, `app/chamados/services/disputa_emissao.py:579`.

**A agregação é preexistente e permitida pela lei de exportação.** O main `dde277bd4` da sonda e a cópia `18eb4d592` têm o mesmo caminho de emissão, e o anexo confirma que a c4 também chega ao `save`. O achado para a LEI-AKITA 6 está na guarda da medida, que trata essa escrita de chamados como violação da exportada. D1, D2, estoque e igualdade dos hashes ao fim da comparação ficam **[nao verificado]**. `app/docs/RELATO.md:522`, `app/docs/RELATO.md:527`, `app/ponto/services/cartorio.py:1105`, `app/chamados/services/disputa_emissao.py:579`, `app/docs/LEIS.md:155`, `CLAUDE.md:24–25`, `c4.out:9–10`, `c4.out:33–34`.

## 06/12 17:06 · sessao 335719e47cde · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: autorizar ajuste dos três dublês fora do escopo e rodar a suíte pelo Code | onde: chamados/tests/test_o66_classe_c_memoria.py:100

Resolvi os **sete blocos nos cinco arquivos**. O supra mantém `_celulas` compartilhado, o cache de regeneração e o executor CSF do main. A chamada usa a assinatura presente na cópia, que recebe o colaborador e consulta `_fora`. O cartório preserva o pulo da lavra fora do vínculo em competência fechada nos dois ramos. O [r.md](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:3) lista, por bloco, os dois lados e a resolução.

**Verificação local:** `py_compile` passou nos cinco arquivos com a gravação de bytecode interceptada. O `grep` encontrou zero linhas de marcadores em `app/`. Os **37 testes focados passaram**, incluindo os 35 preservados e os dois novos. [r.md:18](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:18) [nao verificado]

- **RED da lavra:** no pai main, a execução forçada sobrescreve a foto anterior. O mutante que troca a guarda por `if False:` falha na mesma comparação. [test_e3_nb_impressao_memoria.py:262](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/ponto/tests/test_e3_nb_impressao_memoria.py:262)
- **RED do supra:** o pai main e o mutante que troca `_fora` por `data > data_demissao` perdem o insumo esperado de cadastro. Duplicar a consulta de células quebra a identidade entre cadastro e executor. Retirar o cache causa duas cargas de regeneração. [test_os6_lastro_sem_banco.py:54](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/ponto/tests/test_os6_lastro_sem_banco.py:54)

A rodada complementar de 84 testes registrou **47 erros e 2 falhas**, incluindo subtestes. Os três módulos com dublês incompatíveis estão fora do escopo autorizado. Suíte integral, certificação pelo Code e pelo opus e produção [nao verificado]. [r.md:22](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-170200/app/r.md:22) [nao verificado]

## 06/12 16:33 · sessao 9e3590b32d9c · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em main e c4 sob a mesma trava da sombra | onde: app/docs/RELATO.md:500, bin/sombra.sh:182  
leis lidas: L-061 e L-088 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:120`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), ATELA-L088-0612-1310 (`app/docs/PROMPTS.md:3578`), E2 (`CLAUDE.md:150`) e O217 (`bin/sombra.sh:609`).

- **D1 e D2.** A definição histórica está em `app/docs/RELATO.md:3684` nesta cópia. `contexto_calendario` entrega a frase de `do_dia` e o status de `status_dos_dias_lavrados`. A sonda conta D1 quando a frase contém “Em aberto” e o status dispensa decisão. Conta D2 quando o status pede decisão e a frase deixa de mostrar “Em aberto”. Usa `STATUS_QUE_PEDEM_DECISAO` da tela e imprime a classe como `(status, veredito_dia)`. `app/colaboradores/services/calendario.py:93`, `app/colaboradores/services/calendario.py:731`, `app/colaboradores/services/calendario.py:839`, `app/colaboradores/services/calendario.py:845`
- **Estoque.** `julgar_colab` executa o corpo alterado pela c4. O protesto de sem par e o marco `batida_sem_par` vêm desse corpo. A sonda exige ambos na lavra e uma `PerguntaDisputa` do motivo desse marco, nascida durante o ato e ainda viva ao final pelo juiz `pergunta_viva`. A unidade é a PK da célula, única por colaborador e dia. A diferença `c4 − main` dá o estoque que passou a ter pergunta. A saída também mostra os totais observados em cada árvore e as eventuais perdas. `obra_c4.diff → app/ponto/services/cartorio.py:1563`, `obra_c4.diff → app/ponto/supra_juiz.py:88`, `app/ponto/services/cartorio.py:989`, `app/ponto/services/cartorio.py:1103`, `app/chamados/models.py:3350`, `app/chamados/juizes.py:962`, `app/escala/models.py:1847`
- **Exportadas.** `competencia_entregue` identifica as entregas vigentes e `_hash_dos_fechamentos` calcula o hash por empresa e competência. A sonda confere o hash dentro de cada execução, antes e depois da lavra, e compara os mapas entre as duas árvores. O lote recebe apenas células de competências abertas. As proteções temporárias cobrem as tabelas financeiras e os fatos datados listados no bloco, pois o cartório também chama rotinas que percorrem o colaborador inteiro. Uma recusa dessas proteções invalida a rodada. `app/folha/export.py:661`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `app/ponto/services/cartorio.py:1093`, `app/ponto/services/cartorio.py:2043`, `app/chamados/reconciliador.py:732`
- **Recorte da sonda.** Cada empresa e competência aberta com célula passada entra no censo. Para cada colaborador dessa fila, D1/D2 percorrem os dias passados que o calendário devolve na janela da competência. Fixei o relógio em 06/12 às 16:14, horário do despacho, e usei `forcar=False` para medir também os pulos do caminho normal. A equivalência com o recorte da sonda histórica, a execução do bloco e os números de main e c4 ficam [nao verificado]. `app/docs/RELATO.md:508`, `app/docs/RELATO.md:3684`, `app/ponto/management/commands/processar_cartorio.py:25`, `app/ponto/management/commands/processar_cartorio.py:45`, `app/colaboradores/services/calendario.py:308`

```python
# medida_d3.py — conteúdo para bin/sombra.sh --rodar.
import ast
import io
import logging
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from pathlib import Path

from django.db import DatabaseError, connection, transaction
from django.db.models.signals import post_save, pre_save
from django.utils import timezone
from freezegun import freeze_time

from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
    FollowupChamado, PerguntaDisputa,
)
from chamados.services.fio import UniversoMudouSobATrava
from colaboradores.models import Empresa
from colaboradores.services.calendario import (
    STATUS_QUE_PEDEM_DECISAO, contexto_calendario,
)
from escala.models import CelulaDia, EventoCelula
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio
from inteligencia.models import MetricaSnapshot
from ponto import supra_juiz
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.management.commands.lavrar_dias_pagos import Command as LavraPagos
from ponto.models import Batida, DiaPago, FechamentoMensal
from ponto.services.cartorio import contadores, julgar_colab
from ponto.services.dia_decidido import EM_ABERTO, PALAVRA
from ponto.services.esmeril_espelho import CHAVE_LAVRA_DE_PROD

AGORA = datetime.fromisoformat("2026-12-06T16:14:00-03:00")
C4 = hasattr(supra_juiz, "protesto_da_ponta_sem_par")
SAIDA_MAIN = Path("/sombra/medida_d3_main.out")
MARCADOR = "D3_AMOSTRA "
ERRO_EXPORTADA = "D3_ESCRITA_EXPORTADA"


class ReverterMedida(Exception):
    pass


class MedidaIncompleta(Exception):
    pass


def proteger_exportadas(janelas, exportada):
    ids = defaultdict(set)
    for pk, cid, dia in CelulaDia.objects.values_list("pk", "colaborador_id", "data").iterator():
        if exportada(cid, dia):
            ids["celula"].add(pk)

    perguntas = PerguntaDisputa.objects.values_list(
        "pk", "colaborador_id", "data_evento", "celula_id", "chamado_destino_id",
    )
    for pk, cid, dia, celula_id, chamado_id in perguntas.iterator():
        if celula_id in ids["celula"] or exportada(cid, dia):
            ids["pergunta"].add(pk)
            if chamado_id is not None:
                ids["chamado"].add(chamado_id)

    for chamado in ChamadoColaborador.objects.select_related("celula").iterator():
        if exportada(chamado.colaborador_id, dia_do_fato(chamado, fortes=True)):
            ids["chamado"].add(chamado.pk)

    with connection.cursor() as cur:
        cur.execute("""
            CREATE TEMP TABLE d3_janela (
                colaborador_id bigint, inicio date, fim date
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany("INSERT INTO d3_janela VALUES (%s, %s, %s)", janelas)
        cur.execute("CREATE INDEX ON d3_janela (colaborador_id)")
        cur.execute("""
            CREATE TEMP TABLE d3_id (
                tipo text, pk bigint, PRIMARY KEY (tipo, pk)
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany(
            "INSERT INTO d3_id VALUES (%s, %s)",
            [(tipo, pk) for tipo, pks in ids.items() for pk in pks],
        )
        cur.execute("""
            CREATE FUNCTION pg_temp.d3_guardar() RETURNS trigger
            LANGUAGE plpgsql AS $$
            DECLARE
                linhas jsonb[] := ARRAY[]::jsonb[];
                linha jsonb;
            BEGIN
                IF TG_NARGS = 0 THEN
                    RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                END IF;
                IF TG_OP <> 'INSERT' THEN
                    linhas := array_append(linhas, to_jsonb(OLD));
                END IF;
                IF TG_OP <> 'DELETE' THEN
                    linhas := array_append(linhas, to_jsonb(NEW));
                END IF;
                FOREACH linha IN ARRAY linhas LOOP
                    IF EXISTS (
                        SELECT 1 FROM pg_temp.d3_janela j
                        WHERE j.colaborador_id = (linha->>'colaborador_id')::bigint
                          AND (linha->>TG_ARGV[0])::date BETWEEN j.inicio AND j.fim
                    ) OR EXISTS (
                        SELECT 1
                        FROM unnest(TG_ARGV) AS campo(nome)
                        JOIN pg_temp.d3_id i
                          ON i.tipo = split_part(campo.nome, ':', 1)
                         AND i.pk = (linha->>split_part(campo.nome, ':', 2))::bigint
                        WHERE strpos(campo.nome, ':') > 0
                    ) THEN
                        RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                    END IF;
                END LOOP;
                IF TG_OP = 'DELETE' THEN
                    RETURN OLD;
                END IF;
                RETURN NEW;
            END
            $$
        """)
        guardas = (
            (ExportacaoDominio, ()),
            (FechamentoMensal, ()),
            (DiaPago, ()),
            (Batida, ()),
            (CelulaDia, ("data", "celula:id")),
            (EventoCelula, ("data", "celula:celula_id")),
            (PerguntaDisputa, ("data_evento", "pergunta:id", "celula:celula_id")),
            (DecisaoPergunta, ("", "pergunta:pergunta_id")),
            (ChamadoColaborador, ("", "chamado:id", "celula:celula_id")),
            (FollowupChamado, ("", "chamado:chamado_id")),
            (DisputaSupervisao, ("", "chamado:chamado_id")),
        )
        for modelo, campos in guardas:
            tabela = connection.ops.quote_name(modelo._meta.db_table)
            nivel = "ROW" if campos else "STATEMENT"
            argumentos = ", ".join(repr(campo) for campo in campos)
            cur.execute(
                f"CREATE TRIGGER d3_guardar BEFORE INSERT OR UPDATE OR DELETE "
                f"ON {tabela} FOR EACH {nivel} "
                f"EXECUTE FUNCTION pg_temp.d3_guardar({argumentos})"
            )


def medir():
    with connection.cursor() as cur:
        cur.execute("SELECT current_database(), current_schema()")
        if cur.fetchone() != ("sombra", "juliani"):
            raise MedidaIncompleta("banco ou schema divergente")

    hoje = timezone.localdate(AGORA)
    empresas = Empresa.objects.in_bulk()
    entregues = {
        (eid, ano, mes)
        for eid, ano, mes in ExportacaoDominio.objects.order_by().values_list(
            "empresa_id", "ano", "mes"
        ).distinct()
        if competencia_entregue(eid, mes, ano)
    }
    comando = LavraPagos()

    def hashes():
        return {
            (eid, ano, mes): comando._hash_dos_fechamentos(empresas[eid], mes, ano)
            for eid, ano, mes in sorted(entregues)
        }

    hash_antes = hashes()
    lavra = (
        MetricaSnapshot.objects.filter(chave=CHAVE_LAVRA_DE_PROD, escopo="frota")
        .order_by("-data_ref", "-pk").values_list("detalhe", flat=True).first()
    )
    lavra_md5 = (lavra or {}).get("md5")
    if not lavra_md5:
        raise MedidaIncompleta("marcador de lavra ausente")

    cels_por_colab = defaultdict(list)
    grupos = defaultdict(set)
    destino_da_celula = {}
    colabs = {}
    cels = CelulaDia.objects.filter(
        data__lt=hoje, colaborador__empresa_id__in=empresas,
    ).select_related("colaborador__empresa").order_by("colaborador_id", "data")
    for cel in cels.iterator():
        colab = cel.colaborador
        _, fim = janela_atual(cel.data, colab.empresa)
        grupo = (colab.empresa_id, fim.year, fim.month)
        if grupo in entregues:
            continue
        colabs[colab.pk] = colab
        cels_por_colab[colab.pk].append(cel)
        grupos[grupo].add(colab.pk)
        destino_da_celula[cel.pk] = grupo

    janelas_empresa = defaultdict(list)
    for eid, ano, mes in sorted(entregues):
        janelas_empresa[eid].append(janela_fechamento(mes, ano, empresas[eid]))
    from colaboradores.models import Colaborador

    janelas_colab = {
        cid: janelas_empresa[eid]
        for cid, eid in Colaborador.objects.values_list("pk", "empresa_id").iterator()
        if eid in janelas_empresa
    }

    def exportada(cid, dia):
        return dia is not None and any(
            inicio <= dia <= fim for inicio, fim in janelas_colab.get(cid, ())
        )

    proteger_exportadas(
        [(cid, ini, fim) for cid, janelas in janelas_colab.items() for ini, fim in janelas],
        exportada,
    )

    nascidas = set()
    vetos_exportada = []
    recusas_repasse = 0

    def registrar_nascimento(sender, instance, created, **kwargs):
        if created and not instance.conversa:
            nascidas.add(instance.pk)

    def guardar_chamado(sender, instance, **kwargs):
        if exportada(instance.colaborador_id, dia_do_fato(instance, fortes=True)):
            vetos_exportada.append(1)
            raise MedidaIncompleta(ERRO_EXPORTADA)

    def detectar_veto(execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except DatabaseError as exc:
            if ERRO_EXPORTADA in str(exc):
                vetos_exportada.append(1)
            raise

    post_save.connect(registrar_nascimento, sender=PerguntaDisputa, weak=False)
    pre_save.connect(guardar_chamado, sender=ChamadoColaborador, weak=False)
    try:
        with connection.execute_wrapper(detectar_veto):
            for cid, fila in cels_por_colab.items():
                try:
                    with transaction.atomic():
                        julgar_colab(
                            colabs[cid], fila, hoje=hoje, agora=AGORA, apply_=True,
                            emissor=Emissor(), out=contadores(), forcar=False,
                        )
                except UniversoMudouSobATrava:
                    if not C4:
                        raise
                    recusas_repasse += 1

            d = Counter()
            for (eid, ano, mes), cids in sorted(grupos.items()):
                for cid in sorted(cids):
                    tela = contexto_calendario(
                        colabs[cid], {"modo": "competencia", "mes": mes, "ano": ano},
                        agora=AGORA,
                    )
                    for dia in tela["dias"]:
                        if dia["data"] >= hoje:
                            continue
                        if not dia["em_aberto_perguntado"]:
                            raise MedidaIncompleta("texto do calendario sem resposta")
                        mostra = PALAVRA[EM_ABERTO] in dia["palavra_dia"]
                        pede = dia["status"] in STATUS_QUE_PEDEM_DECISAO
                        if mostra != pede:
                            classe = (dia["status"], dia["veredito_dia"])
                            d[(eid, ano, mes, "D1" if mostra else "D2", *classe)] += 1

            estoque = defaultdict(set)
            # A consulta descarta IDs de perguntas desfeitas por savepoint.
            perguntas = PerguntaDisputa.objects.filter(pk__in=nascidas).select_related("celula")
            for pergunta in perguntas.iterator():
                cel = pergunta.celula
                if cel is None or cel.pk not in destino_da_celula:
                    continue
                if (pergunta.colaborador_id, pergunta.data_evento) != (cel.colaborador_id, cel.data):
                    continue
                marco = (cel.ata or {}).get("batida_sem_par")
                if (
                    marco and marco["motivo"] == pergunta.motivo
                    and "FURO_PARCIAL" in (cel.protestos or ())
                    and pergunta_viva(pergunta, agora=AGORA)
                ):
                    estoque[destino_da_celula[cel.pk]].add(cel.pk)
    finally:
        pre_save.disconnect(guardar_chamado, sender=ChamadoColaborador)
        post_save.disconnect(registrar_nascimento, sender=PerguntaDisputa)

    hash_depois = hashes()
    if vetos_exportada or hash_antes != hash_depois:
        raise MedidaIncompleta(ERRO_EXPORTADA)

    return {
        "arvore": "c4" if C4 else "main",
        "agora": AGORA.isoformat(),
        "lavra_md5": lavra_md5,
        "universo": {k: len(v) for k, v in sorted(grupos.items())},
        "d": dict(d),
        "estoque": {k: sorted(v) for k, v in estoque.items()},
        "hash": hash_depois,
        "recusas_repasse": recusas_repasse,
    }


def comparar(antes, depois):
    if antes["arvore"] != "main":
        raise MedidaIncompleta("referencia de main ausente")
    for campo in ("agora", "lavra_md5", "universo", "hash"):
        if antes[campo] != depois[campo]:
            raise MedidaIncompleta(f"main x c4 divergem em {campo}")

    print("D1_D2 empresa ano mes medida status veredito ante depois")
    for k in sorted(antes["d"].keys() | depois["d"].keys(), key=repr):
        print("D1_D2", *k, antes["d"].get(k, 0), depois["d"].get(k, 0))

    print("ESTOQUE empresa ano mes main c4 passaram_a_ter deixaram_de_ter")
    for k in depois["universo"]:
        a = set(antes["estoque"].get(k, ()))
        b = set(depois["estoque"].get(k, ()))
        print("ESTOQUE", *k, len(a), len(b), len(b - a), len(a - b))

    print("HASH_EXPORTADAS_N", len(depois["hash"]))
    for k, hash_c4 in depois["hash"].items():
        print("HASH_EXPORTADA", *k, antes["hash"][k], hash_c4)
    print("RECUSAS_REPASSE", antes["recusas_repasse"], depois["recusas_repasse"])
    print("D3_OK")


try:
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            with freeze_time(AGORA), transaction.atomic():
                resultado = medir()
                raise ReverterMedida
    except ReverterMedida:
        pass

    if C4:
        [linha_main] = [
            linha[len(MARCADOR):]
            for linha in SAIDA_MAIN.read_text(encoding="utf-8").splitlines()
            if linha.startswith(MARCADOR)
        ]
        comparar(ast.literal_eval(linha_main), resultado)
    else:
        print(MARCADOR + repr(resultado))
except MedidaIncompleta as exc:
    print("D3_FALHA", str(exc))
    raise SystemExit(1) from None
except Exception as exc:
    print("D3_FALHA", type(exc).__name__)
    raise SystemExit(1) from None
```

São **duas execuções** do mesmo bloco. `SOMBRA_ARVORE` escolhe o `app` montado em cada processo. Aponte para a árvore main do despacho e para uma árvore completa com a c4. O anexo é o delta de c3 para c4. O terceiro argumento é o rótulo da saída do lançador. `sombra/medida_d3_main` coloca o resultado de main no diretório que a segunda execução recebe montado em `/sombra`. A trava externa cobre o par inteiro. O lançador repõe a lavra a cada chamada, e a sonda exige o mesmo marcador nas duas. `app/docs/RELATO.md:500`, `app/docs/RELATO.md:508`, `bin/sombra.sh:157`, `bin/sombra.sh:182`, `bin/sombra.sh:615`, `bin/sombra_trava.sh:3`

```bash
(
  . bin/sombra_trava.sh
  trancar_sombra medida_d3 || exit 1

  SOMBRA_ARVORE="$ARVORE_MAIN/app" \
    bin/sombra.sh --rodar medida_d3.py sombra/medida_d3_main
  rg -q '^D3_AMOSTRA ' logs/sombra/medida_d3_main.out || exit 1

  SOMBRA_ARVORE="$ARVORE_C4/app" \
    bin/sombra.sh --rodar medida_d3.py medida_d3_c4
  rg -q '^D3_OK$' logs/medida_d3_c4.out
)
```

O bloco lê apenas a saída textual da própria rodada de main para comparar as árvores. `D3_OK` sai após o rollback da c4 e a conferência dos dois mapas de hash. A aplicação das proteções temporárias no banco lateral e a cobertura integral de efeitos indiretos na árvore completa da c4 ficam [nao verificado]. `bin/sombra.sh:622`, `app/ponto/services/cartorio.py:1093`, `app/ponto/services/cartorio.py:2043`, `obra_c4.diff → app/ponto/services/cartorio.py:1563`

## 06/12 16:24 · sessao 1beb5500a590 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar o critério de inclusão no estoque da competência não exportada na sonda original | onde: app/docs/RELATO.md:3510, app/docs/RELATO.md:3511  
leis lidas: RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), A-TELA-V13-DESENHO-2511 (`app/docs/PROMPTS.md:2955`), L-061 e L-088 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:120`), O217 (`bin/sombra.sh:609`), E2 (`CLAUDE.md:150`).

- **D1** — dia por colaborador cujo texto mostra “Em aberto” e cujo status dispensa decisão. A medição histórica da competência 11 registrou 394. `app/docs/RELATO.md:3681`
- **D2** — dia por colaborador cujo status pede decisão e cujo texto deixa de mostrar “Em aberto”. A mesma medição registrou 788. O uso de `D2` em `adiar_pela_lampada` trata da releitura do cartório no ensaio v13. Q1 e Q2 tratam, respectivamente, da janela de pareamento e da retenção na folha. `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:3475`, `app/docs/RELATO.md:3674`
- **Estoque** — não definido em `app/docs/CORTES.md:649`, `app/docs/PROMPTS.md:2940`, `app/docs/RELATO.md:3508` a `app/docs/RELATO.md:3521`, `app/docs/BACKLOG.md:2094` e `app/docs/BACKLOG.md:2239`. O relato da v10 registra `acusadas_antes`, `rejulgadas` e totais por empresa e competência, mas deixa em aberto o critério de entrada dos dias sem par na contagem da competência não exportada. O total 71 pertence ao PAR-RELÂMPAGO. `app/docs/RELATO.md:3510`, `app/docs/RELATO.md:3511`, `app/docs/PROMPTS.md:2940`

Os dossiês de `logs/A-TELA-DO-DIA-LE-UM-JUIZ/` e `logs/A-TELA-DO-DIA/` estavam ausentes da cópia. O critério usado pela sonda original e a régua citada em `final_c3/r.md:8` ficam [nao verificado]. A entrega do bloco Python depende da recuperação desse critério de estoque. `app/docs/RELATO.md:3511`, `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:504`

O bloqueio anterior do lançador está resolvido. `--rodar` é a porta da sonda, `lavra_de_prod` lê o snapshot em produção e o importa no banco lateral, e o despacho prevê a medida em `atomic` com `raise`. O método real `_hash_dos_fechamentos` começa na linha 54 da cópia. D1, D2, estoque e igualdade dos hashes entre main e c4 [nao verificado]. `bin/sombra.sh:136`, `bin/sombra.sh:157`, `bin/sombra.sh:609`, `app/config/settings/sombra.py:47`, `app/docs/RELATO.md:507`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`

## 06/12 16:18 · sessao 0d6938a0c18f · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: recuperar a regua do item D e confirmar uma entrada de sombra sem importacao de prod e com recorte de competencia | onde: bin/sombra.sh:621, app/ponto/management/commands/processar_cartorio.py:49, app/docs/CORTES.md:649  
leis lidas: LEI-AKITA 8 (`CLAUDE.md:29`), RESPOSTA-LEI-A-TELA-2411-0050 (`app/docs/CORTES.md:649`), RESPOSTAS-2511-0815 (`app/docs/PROMPTS.md:2940`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38`, `:1845`).

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from hashlib import sha256

from django.conf import settings
from django.core.management import call_command
from django.core.serializers.json import DjangoJSONEncoder
from django.db import connection, transaction
from django.utils import timezone

from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import (
    classificar_export,
    competencia_entregue,
    hash_do_txt,
    motivos_retencao_celula,
)
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.models import FechamentoMensal
from ponto.services.fechamento import (
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
)


EMPRESA_ID = 2
CLASSES = ("E", "S", "sem_marca_lavrada", "tipo_inesperado", "sem_celula")
SEM_MEDIDA = "[nao verificado]"


class SaidaReservada:
    def write(self, mensagem):
        return len(mensagem)

    def flush(self):
        pass


class EncoderDaFoto(DjangoJSONEncoder):
    def default(self, valor):
        if isinstance(valor, datetime) and timezone.is_aware(valor):
            return timezone.localtime(valor).isoformat(timespec="microseconds")
        return super().default(valor)


def emitir(**campos):
    print(json.dumps(campos, sort_keys=True), file=sys.__stdout__, flush=True)


def hash_das_linhas(queryset):
    digest = sha256()
    total = 0
    for linha in queryset.order_by("pk").values().iterator(chunk_size=500):
        serializada = json.dumps(
            linha, cls=EncoderDaFoto, sort_keys=True, separators=(",", ":")
        )
        digest.update(serializada.encode("utf-8"))
        digest.update(b"\n")
        total += 1
    return total, digest.hexdigest()


def foto_exportadas(fase, anteriores=()):
    # K6 e a guarda reais. O acervo inclui as versões da mesma tripla.
    # app/folha/export.py:661; app/ponto/services/fechamento.py:1845
    triplas_com_txt = ExportacaoDominio.objects.order_by().values_list(
        "empresa_id", "mes", "ano"
    ).distinct()
    entregues = {tripla for tripla in triplas_com_txt if competencia_entregue(*tripla)}
    foto = {}
    for empresa_id, mes, ano in sorted(entregues.union(anteriores)):
        exportacoes = ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=mes, ano=ano)
        mensais = FechamentoMensal.objects.filter(
            colaborador__empresa_id=empresa_id, mes=mes, ano=ano
        )
        chave = (empresa_id, mes, ano)
        n_export, sha_export = hash_das_linhas(exportacoes)
        n_mensal, sha_mensal = hash_das_linhas(mensais)
        registro = {
            "entregue": int(chave in entregues),
            "guardada": int(bool(empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id))),
            "n_exportacoes": n_export,
            "sha256_exportacoes": sha_export,
            "n_mensais": n_mensal,
            "sha256_mensais": sha_mensal,
        }
        foto[chave] = registro
        emitir(fase=fase, empresa=empresa_id, mes=mes, ano=ano, **registro)
        for pk, conteudo in exportacoes.order_by("pk").values_list("pk", "conteudo").iterator():
            emitir(fase=fase, exportacao_id=pk, sha256_txt=hash_do_txt(conteudo))
    emitir(fase=fase, competencias_entregues=len(entregues))
    return foto


def classe_da_ata(ata):
    # Lê o tipo que o cartório gravou na ata. Não julga batida.
    # wt-144600/app/ponto/services/cartorio.py:1584, :2011
    marco = (ata or {}).get("batida_sem_par")
    if marco is None:
        return "sem_marca_lavrada"
    tipo = marco.get("tipo")
    return tipo if tipo in ("E", "S") else "tipo_inesperado"


def foto_aberta(fase, empresa, ini, fim, agora):
    # Mesma apuração em memória e mesmo classificador da porta do TXT.
    # app/folha/views.py:181; app/folha/export.py:1084, :1298
    lidos = recalcular_fechamento_mes(
        fim.month, fim.year, empresa_id=empresa.pk, somente_leitura=True,
        retornar_objeto=True, propagar_falha=True, agora=agora,
    )
    itens = classificar_export(empresa, fim.month, fim.year, fechamentos=lidos.values())
    retidos = {
        item["colaborador_id"] for item in itens
        if item["status"] == "fora" and item["motivo"] == "furo_espelho"
    }

    classes = {}
    celulas_por_classe = Counter()
    colabs_por_classe = defaultdict(set)
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(ini, fim)
    ).values_list("pk", "colaborador_id", "ata")
    for pk, colaborador_id, ata in celulas.iterator(chunk_size=500):
        classe = classe_da_ata(ata)
        classes[pk] = classe
        celulas_por_classe[classe] += 1
        colabs_por_classe[classe].add(colaborador_id)

    dias_retidos = Counter()
    retidos_por_classe = defaultdict(set)
    for colaborador_id in sorted(retidos):
        _, dias = motivos_retencao_celula(
            lidos[colaborador_id].colaborador, ini, fim, hoje=agora.date(), com_dias=True
        )
        for dia in dias:
            pk = dia["celula_id"]
            classe = "sem_celula" if pk is None else classes[pk]
            dias_retidos[classe] += 1
            retidos_por_classe[classe].add(colaborador_id)

    emitir(fase=fase, empresa=empresa.pk, mes=fim.month, ano=fim.year,
           universo_txt=len(itens), n_retidos_furo_espelho=len(retidos),
           ids_retidos_furo_espelho=sorted(retidos))
    for classe in CLASSES:
        emitir(fase=fase, classe=classe, celulas=celulas_por_classe[classe],
               colabs_com_celula=len(colabs_por_classe[classe]),
               dias_retidos=dias_retidos[classe],
               n_retidos_furo_espelho=len(retidos_por_classe[classe]),
               ids_retidos_furo_espelho=sorted(retidos_por_classe[classe]),
               estoque=SEM_MEDIDA, D1=SEM_MEDIDA, D2=SEM_MEDIDA)


def medir():
    with transaction.atomic():
        # bin/sombra.sh:184, :622; app/config/settings/sombra.py:47
        if (not settings.HASNER_SOMBRA or connection.settings_dict["NAME"] != "sombra"
                or connection.settings_dict["HOST"] != "sombra_db"
                or connection.schema_name != "juliani"):
            raise SystemExit("BLOQUEADO_AMBIENTE")

        inicio = foto_exportadas("INICIO")
        agora = timezone.localtime(timezone.now())
        hoje = agora.date()
        empresa = Empresa.objects.get(pk=EMPRESA_ID)
        ini, fim = janela_atual(hoje, empresa)
        if competencia_do_dia_entregue(hoje, empresa):
            foto_exportadas("FIM", inicio)
            raise SystemExit("BLOQUEADO_COMPETENCIA_ENTREGUE")

        foto_aberta("ANTES_DO_LOTE", empresa, ini, fim, agora)
        # O comando real pega todas as células passadas e não oferece recorte.
        # app/ponto/management/commands/processar_cartorio.py:25, :49, :61
        fora_da_janela = CelulaDia.objects.filter(
            colaborador__empresa=empresa, data__lt=hoje
        ).exclude(data__range=(ini, fim)).count()
        emitir(celulas_passadas_fora_da_janela=fora_da_janela)
        if fora_da_janela:
            foto_exportadas("FIM", inicio)
            raise SystemExit("BLOQUEADO_LOTE_FORA_DA_COMPETENCIA")

        reservada = SaidaReservada()
        call_command("processar_cartorio", empresa=empresa.pk, apply=True,
                     stdout=reservada, stderr=reservada)
        if timezone.localtime(timezone.now()).date() != hoje:
            raise SystemExit("BLOQUEADO_VIROU_DIA_LOCAL")
        foto_aberta("DEPOIS_DO_LOTE", empresa, ini, fim, agora)
        fim_exportadas = foto_exportadas("FIM", inicio)
        emitir(hashes_exportadas_iguais=int(inicio == fim_exportadas))
        if inicio != fim_exportadas:
            raise SystemExit("DIVERGENCIA_EXPORTADAS_ROLLBACK")
        raise SystemExit(0)


nivel_anterior = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with redirect_stdout(SaidaReservada()), redirect_stderr(SaidaReservada()):
        medir()
except Exception as erro:
    # A falha sai com código não zero, sem imprimir mensagens com dados pessoais.
    raise SystemExit(f"FALHA_MEDIDA {type(erro).__name__}") from None
finally:
    logging.disable(nivel_anterior)
```

- **D1 e D2** — o corte pede ambos por classe e **não define** nenhum. O relato histórico registra D1 como “texto ‘Em aberto’ x status sem decisao” e D2 como “status pede decisao x texto nao”. A régua do `final_c3/r.md:8` está [nao verificado]. `app/docs/CORTES.md:649`, `app/docs/RELATO.md:3674`.
- **Estoque** — a resposta exige “estoque na sombra antes + hash exportadas igual” e **não define** o estoque da A-TELA. O `71` da mesma linha pertence ao PAR-RELÂMPAGO. `app/docs/PROMPTS.md:2940`.
- **Classes e retenção** — `E` e `S` são os tipos do marco gravado na ata. `dias_retidos` conta os dias devolvidos pelo juiz para os IDs cujo veredito do TXT é `fora/furo_espelho`. Um ID pode aparecer em mais de uma classe. A contagem é por colaborador ou por dia, conforme o campo. `wt-144600/app/ponto/services/cartorio.py:1584`, `app/folha/views.py:181`, `app/folha/export.py:1084`, `:1315`.
- **Hashes** — por empresa, mês e ano, os dois agregados incluem todos os campos das respectivas linhas em ordem de PK. `sha256_txt` mede o conteúdo de cada TXT pelo leitor canônico. `guardada=1` identifica a interseção da guarda com a entrega vigente. `app/folha/models.py:75`, `app/ponto/models.py:401`, `app/folha/export.py:568`, `:661`, `app/ponto/services/fechamento.py:1845`.
- **Lote** — o script conta as células passadas fora da janela e para se o total for positivo. A c4 muda a recusa por colaborador no comando e a ordem entre guarda de entrega, ata, protesto e repasse. O próprio cartório pode gravar células e disparar recálculo. `app/ponto/management/commands/processar_cartorio.py:49`, `wt-144600/app/ponto/management/commands/processar_cartorio.py:66`, `wt-144600/app/ponto/services/cartorio.py:1574`, `:2037`, `wt-144600/app/ponto/management/commands/detectar_ausencias.py:820`, `app/ponto/portas/celula.py:1116`.
- **Lançador** — `--rodar` usa `config.settings.sombra`, tenant `juliani` e grava a saída em `logs/<rotulo>.out`. Antes de iniciar o Python, lê a lavra de produção e grava dois snapshots na sombra, fora do `atomic()` acima. Essa versão do lançador bloqueia as duas rodadas sob as restrições do pedido. Execução e números [nao verificado]. `bin/sombra.sh:136`, `:157`, `:184`, `:615`.

## 06/12 16:17 · sessao d80ea5e684b7 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Apliquei o anexo com `git apply -3` em um índice temporário e resolvi os nove conflitos do driver conforme a decisão. A entrega ficou na árvore de trabalho. O relato registra cada resolução, as asserções alteradas, a adaptação do teste de interceptação do main ao helper e o diff final de 51 arquivos. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:1) [nao verificado]

O RED em memória observou **3 → 1 → 3** respostas ao mesmo `favicon` na base, na cura e com `MUT_RESPONDE_PAUSA_REPETIDA`. Esse mutante remove a reserva de `(sessionId, requestId)` antes da escrita no pipe. [RED e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:28)

Passaram 90 testes Python e dois testes dos lançadores. Outros 13 testes CDP passaram com os dublês em memória. A ausência de `node` bloqueou `node --check` e os testes CDP em subprocesso. Chromium real e produção [nao verificado]. [Verificações](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:33) [nao verificado]

## 06/12 16:15 · sessao 36aa567695e4 · TIPO-NA-FONTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: concluir a série com ATELA c4 e abrir o RED do item 3 sobre a base recomposta | onde: app/docs/RELATO.md:499  
leis lidas: LEI-AKITA 1, 2, 4, 5, 7, 8, 9 e 13 (`CLAUDE.md:11`, `:14`, `:19`, `:22`, `:26`, `:29`, `:31`, `:39`), PADRÃO-NA-CURA e TRAVA JUIZ-NOVO (`CLAUDE.md:61`, `:70`), LEI-SO-QUANDO-NOVA-2611 (`CLAUDE.md:180`), DOSSIE-ANTES-DO-CONSTRUTOR e DEPENDENCIA-PUXA (`.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`).

## 1. Mapa curto

- **Base e ordem.** O RELATO registra a puxada às 14:35 e o pouso da E4B em `dd003c450` às 15:50. A leitura usa a árvore entregue localmente. A identidade Git do HEAD e o original `logs/CADEIA-DO-CONTRATO-20/situa_c1/r.md` ficam [nao verificado]. A função real `core.arquitetura_leitura.contratos_estruturais()` devolveu **18/20** nesta árvore, com `turno/marcos` e `chamado` parciais em `um juiz por pergunta`. O item 3 abre a cadeia de `chamado`, cuja célula só vira depois do LASTRO. `app/docs/RELATO.md:511`, `:512`, `:493`, `:495`, `app/core/arquitetura_leitura.py:49`, `app/core/contratos_estruturais.py:225`, `:265`, `app/docs/BACKLOG.md:2082`.
- **Entrega do item 3.** Acessor de tipo fechado para `CelulaDia.ata`, com `LAVRADA`, `NAO_LAVRADA` e variantes `LEGADO_*` nomeadas no Expand. A leitura exige escolha explícita de estado, sem coerção por `bool`, `len`, iteração ou default. A dupla `orfas`/`n_orfas` sai por `gravar_orfas`, inclusive na ata sintética. O aceite exige dois selos por nome com mutante, tripwire de execução `acessos_crus_ata` e DIFF de frota zero por leitor. `app/docs/BACKLOG.md:2081`, `:2781`, `app/docs/PROMPTS.md:2207`, `:2577`, `app/docs/RELATO.md:3524`.
- **O que já existe.** O item 1 está registrado como pousado. RAZAO-DA-SOBRA pousou em `c45e9d33a`. O juiz vigente `razao_da_sobra` publica PK, instante ISO, data da linha, tipo, hora e razão de cada ocorrência. O cartório ainda monta `orfas` com as horas da grade, deriva `n_orfas` dessa lista e, quando cabível, anexa `razoes_orfas`. O leitor existente `sobras_da_ata` devolve uma lista, inclusive `[]` quando falta foto. `app/docs/BACKLOG.md:2081`, `app/docs/RELATO.md:672`, `app/escala/orfa_classe.py:27`, `:68`, `:105`, `app/ponto/services/cartorio.py:768`, `:798`, `app/escala/services/leitor_celula.py:186`, `:191`.
- **Quanto se usa.** Na árvore local há **1** sítio de chamada do juiz `razao_da_sobra`, alimentado pelos dois ramos da grade, **7** chamadas a `sobras_da_ata` nos sítios abaixo e **3** a `sobras_das_linhas`, no espelho, calendário e fechamento. Rodei a ferramenta real do item 1. O modo padrão devolveu `rc=2` pela declaração obsoleta `_orfas_da_ata`. Com `--sem-declaracoes`, as seções de produção devolveram **14 / 5 / 1** linhas para `orfas` / `n_orfas` / `razoes_orfas`, com a cópia integral `*` em cada seção. São eventos reconhecidos pela ferramenta nesse modo diagnóstico. O censo histórico anotou **158.721 células** no schema Juliani, com **142.485** pares casados, **16.236** atas nulas e **0** nos quatro casos legados contados naquela execução. Estoque e frequência de uso em produção para esta árvore [nao verificado]. `app/escala/utils.py:1036`, `:1126`, `:2211`, `app/escala/services/leitor_celula.py:219`, `:269`, `:499`, `app/ponto/services/cartorio.py:800`, `:810`, `app/ponto/supra_juiz.py:541`, `app/relatorios/cartao_pela_celula.py:281`, `app/ponto/services/espelho.py:508`, `app/colaboradores/services/calendario.py:458`, `app/ponto/services/fechamento.py:608`, `bin/leitores_de_chave.py:4`, `:78`, `:813`, `:822`, `:841`, `app/docs/RELATO.md:3524`, `:3531`.

## 2. Censo de escritores e leitores

**Escritores e atos sobre a ata**

| Sítio | O que faz com o estado |
|---|---|
| `app/ponto/services/cartorio.py:756`, `:768`, `:798` | `ata_do_dia` monta a dupla e anexa a razão quando aplicável. A mesma montagem alimenta o ramo `nunca_bateu`, a ata em curso e a lavra principal. `app/ponto/services/cartorio.py:1357`, `:1402`, `:1563`, `:2010`. |
| `app/escala/utils.py:2017`, `:2026`, `:2029` | Segundo produtor da dupla no perímetro, em cópia de célula entregue ao pareador. Hoje só escreve a lista. O desenho já manda que essa cópia nasça `LAVRADA` pela porta. `app/docs/RELATO.md:3524`, `app/docs/BACKLOG.md:2081`. |
| `app/escala/models.py:1832`, `app/ponto/portas/celula.py:1199`, `:1254`, `:1281`, `:1373` | A porta de célula recebe e persiste a foto. O cartório usa `save=False` e `carimbar` conclui o save do ato. A projeção em curso copia a foto para o consumidor. `app/ponto/services/cartorio.py:2014`, `:2037`, `app/ponto/portas/celula.py:1156`, `app/chamados/juizes.py:472`. |
| `app/ponto/portas/celula.py:1397`, `:1357` | `carimbar_precedencia` preserva o conteúdo e pode produzir uma ata só com precedência, classificada `NAO_LAVRADA` pelo corte já aplicado. A regeneração autorizada de célula futura pode limpar a ata, com trilha e proteção da decisão humana. `app/docs/RELATO.md:3524`, `app/ponto/portas/celula.py:1314`, `:1347`, `:1360`. |

**Leitores da dupla e da anotação que a acompanha**

| Sítio | Quem mais lê |
|---|---|
| `app/escala/services/leitor_celula.py:186`, `:191`, `:258`, `:499` | Presença de foto, horas, contagem e razões. A projeção chega ao espelho, calendário e fechamento. A grade projetada chega à contagem de furos, causas da folha e classificação do dia. `app/ponto/services/espelho.py:508`, `:856`, `app/colaboradores/services/calendario.py:458`, `app/ponto/services/fechamento.py:608`, `:1321`, `app/escala/services/furos_diarios.py:22`, `:43`, `app/folha/causas.py:43`, `:100`, `app/ponto/supra_juiz.py:528`. |
| `app/ponto/services/cartorio.py:798`, `:810`, `:888`, `:1161`, `:1542` | Composição da razão na própria lavra, medida de cobertura, triestado de entrada/saída e preservação da foto anterior ao horizonte. O triestado também chega ao backfill e ao vigia B5. `app/ponto/management/commands/backfill_b5_insumos.py:73`, `app/ponto/management/commands/vigia_b5_ausencia.py:79`. |
| `app/chamados/juizes.py:554`, `:566`, `:571` | `_celula_furada` usa existência de sobra na premissa de furo. O julgamento em curso pode fornecer a ata por projeção. `app/chamados/juizes.py:472`, `:520`. |
| `app/chamados/services/materializacao.py:458`, `:467` | Usa as horas conhecidas na guarda de plantio, pela célula dona da pergunta. `app/chamados/services/materializacao.py:451`, `:470`, `:478`. |
| `app/ponto/juiz_batida.py:190`, `:206` | Projeta horas junto da resposta dos períodos. A mesma função serve ao pareador e a leitores de cadastro, chamados e folha. `app/ponto/turnos.py:1643`, `app/escala/services/cadastro_realidade.py:300`, `app/chamados/juizes.py:1077`, `app/folha/export.py:1272`. |
| `app/ponto/services/cluster_espurio.py:15`, `:29`, `:31` | Lê lista e lâmpadas para abrir, manter ou fechar pelo lastro do próprio dia. `app/ponto/services/cluster_espurio.py:47`, `:74`, `:126`, `app/docs/LEIS.md:146`. |
| `app/ponto/services/esmeril_espelho.py:130`, `app/ponto/services/vigia_pareador_celula.py:74`, `app/ponto/management/commands/tripwire_celulas.py:264` | Contagem de carga do esmeril, conjunto de horas condicionado pela contagem no vigia e peneira de sobra na borda. A carga lavrada chega à lista Cadastro × Realidade. `app/ponto/services/esmeril_espelho.py:237`, `app/escala/services/cadastro_realidade.py:1055`, `app/ponto/services/vigia_pareador_celula.py:109`, `app/ponto/management/commands/tripwire_celulas.py:135`. |
| `app/ponto/supra_juiz.py:532`, `:535`, `:541`, `app/relatorios/cartao_pela_celula.py:268`, `:281` | O supra lê a anotação da foto para detalhar o protesto. O leitor de cartão projeta o conjunto de horas conhecidas. HTML e PDF consomem também a projeção de ocorrências do espelho. `app/ponto/supra_juiz.py:543`, `app/templates/ponto/espelho.html:262`, `app/relatorios/pdf_espelho.py:575`. |
| `bin/snapshot_o118_col221.py:25`, `:32` | Leitor operacional avulso do JSON. O script também grava um artefato em disco. A conferência foi pela fonte. `bin/snapshot_o118_col221.py:30`. |

A fronteira do censo é a dupla persistida ou sintética e a sua projeção. `dia['orfas']` também é a saída da grade, consumida por status, propositor, furos e turnos. `FuroDiario.orfas` é uma agregação. Essas ocorrências entram no DIFF pela saída que consomem. As fixtures de contagem legada, duplicidade, horizonte e paridade HTML/PDF dão entradas para os REDs. `app/escala/utils.py:1936`, `app/ponto/status_dia.py:188`, `app/ponto/propositor.py:39`, `app/ponto/turnos.py:2711`, `app/escala/services/furos_diarios.py:54`, `:136`, `app/escala/tests/test_t41_leitor_celula.py:75`, `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:139`, `app/ponto/tests/test_razao_sobra_leitores.py:144`.

## 3. Leis herdadas

- **INSTANTE-NA-FONTE.** O instante de fato pertence à fonte. Nesta cadeia, primeiro vem o tipo fechado do par existente, depois `orfas` como instantes ISO na fonte. O corte `(A)` retirou a chave paralela `orfas_instantes` do item 3. `app/docs/PROMPTS.md:2183`, `:2184`, `:2227`, `app/docs/RELATO.md:7351`, `app/docs/BACKLOG.md:2082`.
- **CORTE-TIPO-SOMA e LEI-AKITA 2 e 7.** Ausência de lavra e lavra vazia têm respostas distintas. A lista e a contagem nascem juntas por um escritor. Os consumidores leem essa autoridade. A sequência é escritor, estoque, leitores e tripwire. `app/docs/PROMPTS.md:2929`, `app/docs/GLOSSARIO.md:34`, `app/docs/PLANO-PADROES.md:50`, `CLAUDE.md:14`, `:26`, `app/docs/LEIS.md:95`.
- **Contrato `chamado × um juiz por pergunta`.** A célula segue parcial até o LASTRO. O LASTRO é o primeiro cliente declarado do acessor. A regra dessa obra exige faixa nomeada para cada tipo ativo, recusa nomeada para tipo sem faixa, contador esperado zero e RED para PK 5356 e tipo fantasma. O `faixa_de` local ainda usa `atestado` por default. `app/core/contratos_estruturais.py:265`, `:273`, `app/docs/BACKLOG.md:2082`, `:2219`, `app/ponto/precedencia.py:52`, `:76`.
- **Prova.** Cada RED fixa a resposta pela regra antes do código. O DIFF zero por leitor mede impacto nessa troca. Os selos precisam morder pelo resultado, inclusive nos escapes por parâmetro, alias e ternário registrados na volta anterior. `CLAUDE.md:22`, `:39`, `app/docs/BACKLOG.md:2081`, `app/docs/RELATO.md:7350`.

## 4. Contrato de entrada e matriz RED

**Fonte, unidade e universo.** A entrada é a ata da célula por colaborador e data da linha, persistida, em curso ou sintética do pareador. Uma unidade é uma ocorrência de sobra. A dupla usa a lista visual `HH:MM` e a cardinalidade em ocorrências. A anotação vigente conserva o instante com fuso e o PK quando lavrados. O cartório entrega ao montador as batidas apuráveis na janela do ato, incluindo pendentes de DP e excluindo retratadas. A linha produtora fornece a data da sobra. A apuração do turno conserva a autoridade sobre o dia de início, inclusive na virada da meia-noite. `app/escala/models.py:1787`, `app/escala/utils.py:1941`, `:2017`, `:2175`, `app/ponto/services/cartorio.py:1257`, `:1275`, `app/ponto/turnos.py:2907`, `app/escala/orfa_classe.py:105`, `app/docs/LEIS.md:117`, `:119`.

**Exclusões do item 3.** Conversão da dupla para ISO, adianto do LASTRO, Contract estrito, migração das onze chaves vizinhas, mudança do DNA e mudança de juiz pertencem aos cortes e etapas próprios. Para o histórico, valem o horizonte da razão e a guarda aplicável à competência. `app/docs/BACKLOG.md:2081`, `:2082`, `:2772`, `:2773`, `:2774`, `:2781`, `app/docs/CORTES.md:658`, `app/ponto/services/cartorio.py:1535`, `app/docs/LEIS.md:145`, `:156`.

| RED | Entrada → resposta esperada pela regra |
|---|---|
| 1. Sem lavra | Ata `None`, ou ata com só `precedencia` → `NAO_LAVRADA`. Com célula de trabalho e cluster sem insumo, a resposta é `não medido`. Se a autoridade declara dia sem trabalho, prevalece a resposta dessa autoridade. `app/docs/RELATO.md:3524`, `app/docs/GLOSSARIO.md:34`, `app/ponto/services/cluster_espurio.py:15`, `:25`, `app/docs/LEIS.md:146`. |
| 2. Primeira lavra vazia | Dia julgado com zero sobras → `LAVRADA` com `[]` e `0`. A foto vazia dá resposta medida. Exercitar `None` no mesmo teste exige saída de estado distinta. `app/docs/GLOSSARIO.md:34`, `app/ponto/services/cartorio.py:768`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:594`. |
| 3. Primeira lavra com sobras | Duas ocorrências de PKs distintos no mesmo `HH:MM` → `LAVRADA` com duas entradas e contagem `2`. O instante e a razão já lavrados continuam ligados ao PK correto, inclusive em D+1. `app/escala/orfa_classe.py:105`, `app/escala/services/leitor_celula.py:227`, `app/escala/tests/test_razao_sobra_fonte.py:101`, `app/docs/LEIS.md:117`. |
| 4. Lavra antiga com chaves ausentes | Ata efetivamente lavrada sem a dupla → estado legado nomeado e contado. Só lista → variante própria, com as horas disponíveis. Só contagem → variante própria, com a quantidade disponível e hora desconhecida onde ela falta. O Expand mantém a resposta anterior de cada leitor por caso explícito. `app/docs/PROMPTS.md:2207`, `app/docs/RELATO.md:5793`, `app/escala/services/leitor_celula.py:205`, `:211`, `app/escala/tests/test_t41_leitor_celula.py:75`. |
| 5. Lavra antiga com par descasado | Lista de uma hora com contagem `2`, e o adversarial com contagem abaixo do tamanho da lista → legado de divergência contado e leitura explícita. As evidências disponíveis sobrevivem. Na projeção atual, uma hora mais uma ocorrência de hora desconhecida é a resposta do primeiro caso. `app/docs/PROMPTS.md:2207`, `app/escala/services/leitor_celula.py:198`, `:205`, `:211`. |
| 6. Escrita nova ilegal ou incompleta | Tentar nascer com só uma chave, contagem incompatível ou forma inválida → recusa no escritor, sem persistência parcial. A ata sintética com uma sobra → `LAVRADA` com lista de uma e contagem `1`, antes de alimentar o pareador. `CLAUDE.md:26`, `app/docs/GLOSSARIO.md:34`, `app/docs/RELATO.md:3524`, `app/escala/utils.py:2017`. |
| 7. Releitura e relavra | Repetir a mesma entrada → mesma foto, sem novo carimbo por diferença artificial. Antes do horizonte, a foto antiga sobrevive sem fato novo. Com fato novo, a relavra usa a regra vigente daquele dia. `app/ponto/portas/celula.py:1205`, `:1248`, `app/ponto/services/cartorio.py:1535`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:139`, `:158`, `app/docs/LEIS.md:145`. |
| 8. Escape e observabilidade | Mutante com leitura crua fora da porta, ou que colapse o estado por coerção/default → selo vermelho com a violação identificada. Célula passada sem lavra → entra em `nao_lavrada_passado`. Exercitar banco e cópia sintética cobre as duas origens. `app/docs/BACKLOG.md:2081`, `:2208`, `:2777`, `app/docs/RELATO.md:7350`, `CLAUDE.md:22`, `:26`. |

## 5. Padrão nomeado

**`padrao=TIPO-SOMA`**, na fase **Expand** de **Parallel Change / Expand-Contract**. O primeiro nome é o corte específico do item 3. O Contract estrito tem ordem própria, após o contador de forma de estoque chegar a zero na frota. `app/docs/GLOSSARIO.md:19`, `:34`, `app/docs/PLANO-PADROES.md:88`, `app/docs/BACKLOG.md:2781`.

## 6. Arquivos tocados × obras em voo

| Obra | Cruzamento |
|---|---|
| **ATELA-PERGUNTA-PROPRIA-SEM-PAR c4** | **Série**, por **`app/ponto/services/cartorio.py`** e **`app/ponto/supra_juiz.py`**. O primeiro escreve a dupla. O segundo lê a anotação da foto. Dos outros dois nomes da c4, `processar_cartorio.py` é chamador da lavra e `test_atela_pergunta_sem_par_lote.py` é teste da c4. A lista vem do RELATO de `f7d4baa31`, com RED-CERTO e sombra ainda registrados como próximos. `app/docs/RELATO.md:499`, `app/ponto/services/cartorio.py:768`, `app/ponto/supra_juiz.py:532`, `app/ponto/management/commands/processar_cartorio.py:65`. |
| **SMOKE-CHROMIUM-ENCERRA-0** | **Zero arquivos em comum no perímetro nomeado**. O JS de smoke e os testes de encerramento, interceptação e clique ficam no perímetro Chromium. O conflito registrado ali é com a E4B já pousada. `app/docs/BACKLOG.md:847`, `app/docs/RELATO.md:493`, `:498`, `:500`, `app/core/tests/smoke_feriado_chromium.js:38`, `app/core/tests/test_smoke_feriado_encerramento.py:100`, `app/core/tests/test_smoke_chromium_interceptacao.py:134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619`. |
| **REGEN-09-PREVISTO-612-935** | **Interseção pelo log do ramo [nao verificado]**. O aval nomeia a porta `regen_exportada.py` e o escritor em `fechamento.py`. O fechamento consta neste censo como consumidor de `sobras_das_linhas`. A coincidência de referência fica registrada para o cruzamento do diff. `app/docs/BACKLOG.md:1520`, `app/docs/PROMPTS.md:3562`, `:3589`, `app/ponto/services/fechamento.py:590`, `:608`. |

A regra **arquivo em comum = série** dá um bloqueio de construção confirmado, a ATELA c4. A trava anterior da E4B está baixada pelo pouso registrado. `app/docs/PROMPTS.md:3582`, `app/docs/RELATO.md:493`, `:499`, `:512`.

## 7. Perguntas de lei

**0 — abre pela lei.** A série com a ATELA c4 determina a ordem de construção. `CLAUDE.md:180`, `app/docs/PROMPTS.md:3582`, `app/docs/RELATO.md:499`.

1. **Triada e respondida — o carimbo isolado de precedência constitui lavra de sobras?** LEI-AKITA 7 não responde porque fixa escritor e trilha. L-061 não responde porque fixa a fonte de leitura. O CORTE-TIPO-SOMA, aplicado expressamente no RELATO, responde `NAO_LAVRADA`. `CLAUDE.md:26`, `app/docs/LEIS.md:95`, `app/docs/PROMPTS.md:2929`, `app/docs/RELATO.md:3524`.
2. **Triada e respondida — o que fazer no Expand com ata lavrada sem evidência para reconstituir o par?** LEI-AKITA 2 não responde porque fixa a autoridade de leitura. INSTANTE-NA-FONTE não responde porque fixa a origem do instante. O corte `TIPO-ITEM3-LEGADO=(A)` manda nomear e contar o legado, com Contract posterior. A medida histórica levou a pergunta de estoque a zero no schema examinado. Estoque atual [nao verificado]. `CLAUDE.md:14`, `app/docs/PROMPTS.md:2184`, `:2207`, `app/docs/BACKLOG.md:2781`, `app/docs/RELATO.md:3524`, `:3531`.

## 06/12 16:01 · sessao 7a89e0b4d31d · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**Recomposição bloqueada por conflito semântico.** Com a mesma sequência CDP, o main publicou a medição do contexto novo e o anexo publicou a do contexto antigo. Os testes do anexo também exigem sucesso sem os eventos de troca de documento que a E4B usa para validar a recarga. Parei nesse ponto, conforme o brief. [r.md:4](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:4) [nao verificado]

O RED em memória reproduziu três respostas ao mesmo `favicon` no main. O anexo intacto respondeu uma vez. O mutante `MUT_RESPONDE_PAUSA_REPETIDA` remove a reserva de `(sessionId, requestId)` antes da escrita no pipe e voltou a responder três vezes. Suite oficial e Chromium real [nao verificado]. [r.md:15](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:15) [nao verificado]

A simulação a três vias encontrou nove blocos em conflito no driver e nenhum no teste Python. O `git diff --stat` contra `dd003c450` ficou vazio. Só foi gravado o [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-155719/app/r.md:20).

## 06/12 15:55 · sessao b8560262058e · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Entreguei a cura de A e B e os testes de C na wt. O [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:1) registra os REDs, os mutantes e a lista de 479 módulos para o Code. [nao verificado]

- **A.** O atomic existente desfaz a lavra e o espelho do dia recusado. O lote registra `UniversoMudouSobATrava` em stderr e julga o próximo colaborador. O mutante relança a exceção e interrompe o lote. [processar_cartorio.py:70](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/ponto/management/commands/processar_cartorio.py:70)
- **B.** O cartório completa a ata antes de avaliar `_protesta`. A classificação, os acusadores e o fecho usam o mesmo resultado. O mutante volta a avaliar antes do marco na classificação e depois do marco no fecho, reproduzindo `chamados_vivos=0` para o chamado preservado. [cartorio.py:1589](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/ponto/services/cartorio.py:1589)
- **C.** Os três testes sem `forcar` passam na c3. Cada mutante falha ao remover, isoladamente, o primeiro pulo, o segundo pulo ou a restauração de `_tl.atas`. [r.md:16](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:16) [nao verificado]

**Verificação local:** 18 testes passaram sem banco e os cinco mutantes falharam pelos motivos registrados. Suíte Django, rollback no PostgreSQL, verificação do opus e medidas de D [não verificado]. [r.md:28](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:28) [nao verificado]

A entrega ficou sem commit pela vedação explícita do brief. O `q.md` anterior estava indisponível na cópia [não verificado]. [r.md:530](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-144600/app/r.md:530) [nao verificado]

## 06/12 15:55 · sessao 7899fac1561b · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 18/20 | proximo: REGEN-09 conforme o aval | onde: app/core/contratos_estruturais.py:1067  
leis lidas: corte de 13/09 sobre classe de teste, exceções vazias e idempotência (`app/docs/ESTRUTURAL.md:19`, `app/docs/ESTRUTURAL.md:22`), L-100 sobre o teto (`app/docs/LEIS.md:126`) e aval LIBERA-E4B-0612-1550 (`app/docs/PROMPTS.md:3591`).

Em `dd003c450`, `linha_do_placar()` devolve **`contratos_estruturais: 18/20 verdes`**. `verdes()` soma 17 flags verdes na `MATRIZ` e 1 no `GLOBAL`. `total()` calcula `7 × 3 + 1 − 2`, descontando o contrato de parâmetro de `escala` e `chamado`, as duas famílias sem cadastro na declaração. Consultei os objetos do commit no repositório local cujo `main` aponta para esse hash. `app/core/contratos_estruturais.py:45`, `app/core/contratos_estruturais.py:55`, `app/core/contratos_estruturais.py:1038`, `app/core/contratos_estruturais.py:1049`, `app/core/contratos_estruturais.py:1058`, `app/core/contratos_estruturais.py:1067`, `app/core/configuracao_efeito.py:269`, `/home/ronald/saas-hasner/.git/refs/heads/main:1`.

| Família | Um juiz por pergunta | Um escritor por entidade | Parâmetro consumido ou sem efeito |
|---|---|---|---|
| `batida` | Verde · `app/core/contratos_estruturais.py:381` | Verde · `app/core/contratos_estruturais.py:96` | Verde · `app/core/contratos_estruturais.py:288` |
| `celula/precedencia` | Verde · `app/core/contratos_estruturais.py:168` | Verde · `app/core/contratos_estruturais.py:118` | Verde · `app/core/contratos_estruturais.py:282` |
| `turno/marcos` | **Não verde** · `app/core/contratos_estruturais.py:229` | Verde · `app/core/contratos_estruturais.py:107` | Verde · `app/core/contratos_estruturais.py:296` |
| `escala` | Verde · `app/core/contratos_estruturais.py:450` | Verde · `app/core/contratos_estruturais.py:144` | Fora do teto por falta de cadastro · `app/core/contratos_estruturais.py:336` |
| `ausencia/ferias` | Verde · `app/core/contratos_estruturais.py:253` | Verde · `app/core/contratos_estruturais.py:133` | Verde · `app/core/contratos_estruturais.py:304` |
| `chamado` | **Não verde** · `app/core/contratos_estruturais.py:265` e `app/core/contratos_estruturais.py:62` | Verde · `app/core/contratos_estruturais.py:504` | Fora do teto por falta de cadastro · `app/core/contratos_estruturais.py:330` |
| `folha/export` | Verde · `app/core/contratos_estruturais.py:359` | Verde · `app/core/contratos_estruturais.py:156` | Verde · `app/core/contratos_estruturais.py:313` |

**GLOBAL — verde.** `app/core/contratos_estruturais.py:83`.

- **`turno/marcos × juiz`** tem a classe `JuizTurnoContratoTest` e `verde=False` explícito. Das duas exceções declaradas, `PENDENTES_TURNO = ()` e `DIVIDA_DIA_DA_BATIDA` contém **87 sítios**. O registro abaixo identifica todos eles pelas linhas de classe `J`, com um sítio por ordinal. `app/core/contratos_estruturais.py:225`, `app/ponto/tests/test_contract_juiz_turno.py:22`, `app/core/juizes.py:417`, `app/core/juizes.py:1400`, `app/ponto/tests/test_contract_no_batida_date.py:497`, `app/ponto/tests/test_contract_no_batida_date.py:506`.
- **`chamado × juiz`** tem a classe `JuizChamadoContratoTest` e as duas exceções estão vazias: `JUIZES_POR_VARREDURA = ()` e `PENDENTES_CHAMADO = ()`. A declaração omite `verde`, então `C()` aplica `verde=False`. É esse valor que mantém a célula fora do numerador. `app/chamados/tests/test_contract_juiz_chamado.py:22`, `app/config/crons.py:2082`, `app/core/juizes.py:491`, `app/core/juizes.py:1402`, `app/core/contratos_estruturais.py:265`, `app/core/contratos_estruturais.py:62`.

**Lista `DIVIDA_DIA_DA_BATIDA` por linha do registro.** Cada linha abaixo do índice aponta para o arquivo que contém as expressões e os ordinais. [app/ponto/tests/test_contract_no_batida_date.py:150](/home/ronald/codex_ws/dd003c450db035a9e4b2702a2f1fabb6533e7077/app/ponto/tests/test_contract_no_batida_date.py:150)

- `153, 154, 155, 161, 162, 163, 166, 169, 170, 171, 172, 175, 178, 191` · `app/ponto/tests/test_contract_no_batida_date.py:153`
- `194, 195, 196, 199, 202, 203, 207, 211, 214, 264, 265, 268, 269, 274, 280, 281, 287` · `app/ponto/tests/test_contract_no_batida_date.py:194`
- `294, 298, 301, 311, 314, 317, 320, 321, 324, 331, 337, 341, 347, 348` · `app/ponto/tests/test_contract_no_batida_date.py:294`
- `363, 364, 365, 366, 367, 368, 369, 370, 371, 374, 378, 381, 385, 389, 392, 395, 398, 401` · `app/ponto/tests/test_contract_no_batida_date.py:363`
- `410, 414, 415, 416, 417, 420, 421, 425, 429, 430, 433, 435, 436, 465, 466` · `app/ponto/tests/test_contract_no_batida_date.py:410`

**Diff do merge.** `git diff dd003c450^1 dd003c450 -- app/` deixou intactas todas as células e todas as listas de exceção referenciadas pela `MATRIZ`. O único hunk em `core/juizes.py` mudou o texto da pergunta ligada a `pode_executar_csf` no registro `JUIZES`. `app/core/contratos_estruturais.py:90`, `app/core/juizes.py:318`, `app/core/juizes.py:1399`.

Em selos fora do placar, o merge **alterou listas**: `FORA` perdeu `_rec` no selo D2, e `PERMITIDO` ganhou `chamados/reconciliador.py` para o consumidor do outbox, com essa entrada descontada na verificação do teto anterior. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:421`, `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:46`, `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:148`.

_10974 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
