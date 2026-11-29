# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 02:38** · publicado em **29/11/2026 02:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 02:38 · sessao 07948e064e6d · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

**C7 c6 — SEM ACHADO bloqueante no delta fornecido.** A inversão A/B da c5 está curada para fechamentos gravados pela c6. Cartão, POST e cabeçalho do fio elegem B no cenário do anexo. A janela em que a disputa já está fechada e o silêncio ainda fica fora do horizonte da tarefa segue em **FILA**. `app/chamados/models.py:2315` · `app/chamados/services/fio.py:171,350,359` · `app/chamados/services/acoes_disputa.py:296` · `app/chamados/services/tarefa_do_dia.py:401`

Os três arquivos compilam e seus hashes de blob coincidem com os do diff fornecido. O hash do commit, o intervalo Git, a suíte Django/ORM, o HTML renderizado, a contenção real e a incidência em produção ficam **[nao verificado]**. `app/chamados/models.py:2315` · `app/chamados/tests/test_c7_tela_admin_encerra.py:635` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:197`

## 1. Escritores, leitores e trava

| Item | Veredito |
|---|---|
| Escrita de `fechada_em` | **SEM ACHADO nas escritas atuais.** `DisputaSupervisao.fechar` é o único escritor de valor preenchido na cópia. Por pergunta, persiste a leitura do relógio sob a trava, antes dos carimbos. No modo integral, lê o relógio depois dos carimbos, na atribuição que precede o `save`. O campo representa o horário do fecho da disputa nos dois caminhos, com pontos de coleta distintos. `reabrir_admin` e `reabrir_sistema` gravam `None`. `app/chamados/models.py:2263,2289,2315,2322,2542,2556,2568,2573` |
| Leitura de `fechada_em` | **SEM ACHADO.** O valor preenchido serve para ordenar no fio e no seletor da reabertura, exibir o horário no modal e no POST de fecho, e compor a mensagem de disputa já fechada. A devolução da validação leva o valor para a foto antes/depois da auditoria. A nulidade serve de estado para `aberta`, travas, guardas, filas, views/API, signals e auditorias de estado. `app/chamados/services/fio.py:170,254` · `app/templates/chamados/partials/modal_fio.html:407` · `app/chamados/views_disputa_admin.py:84` · `app/chamados/models.py:2019,2167,3114` · `app/chamados/services/validacao.py:192,333,339,342` · `app/chamados/services/pergunta_no_app.py:88` · `app/api/views.py:1018,1034` · `app/chamados/signals.py:29,131,155` · `app/chamados/services/foto_e4b.py:182` |
| Escrita e leitura do instante efetivo | **SEM ACHADO.** `DecisaoPergunta.instante_do_silencio` calcula o máximo entre `relogio_do_fecho` e os `ato_em` de `REABERTURA`, `DEVOLUCAO` e `RECUSA` das escolhidas. C6 usa esse horizonte na seleção. `fechar_por_admin` recebe o instante em `quando`, o carimbo preenche `materializada_em`, e o callback copia esse valor para `SILENCIO.ato_em`. `registrar` persiste os dois no mesmo `atomic`. C7 recebe o instante na releitura e o passa a C6 via `fio_vivo`. Depois, a tarefa corta as decisões por `ato_em`, C6 projeta o carimbo no horizonte e o histórico lê `materializada_em`. `app/chamados/models.py:2207,2212,2289,2312,2077,3515,3558,3707,3713,4513,4868,4878,4972,4977` · `app/chamados/juizes.py:1495,1505,1625` · `app/chamados/services/tarefa_do_dia.py:390,401` · `app/chamados/services/historico.py:104` |
| Ordem `lock → relógio` | **SEM ACHADO.** A porta entra no `atomic`, adquire a trava de colaborador e disputa, relê estado e dono, lê `relogio_do_fecho` e então carrega as decisões e julga. A trava adicional dos destinos das vivas vem depois do julgamento e antes do carimbo. A reabertura do questionário pelo colaborador usa a mesma trava de colaborador e disputa antes de reler e escrever. `app/chamados/models.py:2235,2240,2247,2252,2263,2264,2193,2274,2289,2634,2638,2649,3104,3113` |

## 2. A/B e `fechada_em < SILENCIO.ato_em`

- **SEM ACHADO — cartão, POST e fio.** A fecha às 12:00 com silêncio efetivo às 12:02. B fecha às 12:01. O seletor compartilhado faz `max(fechada_em, pk)` e elege B. O cartão nomeia B, o POST executa `reabrir_admin` em B e o cabeçalho histórico usa B quando inexiste disputa aberta eleita. A outra ordenação encontrada é a carga SQL do fio por `chamado_id, -fechada_em, -aberta_em`. A eleição da própria fechada para o cabeçalho e para o formulário passa pelo seletor compartilhado. Na sonda em memória, trocar a atribuição de volta para `instante_efetivo` elegeu A. `app/chamados/models.py:2315` · `app/chamados/services/fio.py:171,254,350,359,373` · `app/chamados/services/acoes_disputa.py:296,300` · `app/templates/chamados/partials/modal_fio.html:419`
- **SEM ACHADO — quebra por comparação direta.** Nas leituras da cópia, encontrei comparação entre horários de fechos, teste de nulidade e foto antes/depois. A tarefa compara `ato_em` com `agora`, enquanto C6 compara `materializada_em` com seu horizonte. Nenhum desses caminhos exige `fechada_em >= SILENCIO.ato_em`. `app/chamados/services/fio.py:170,171,254` · `app/chamados/services/validacao.py:329,333` · `app/chamados/services/tarefa_do_dia.py:401` · `app/chamados/juizes.py:1495`
- **FILA — divergência observável entre horizontes.** No cenário A, às 12:00 a disputa já pode aparecer fechada e o leitor da tarefa ainda devolver `aguarda_validacao` pela `RESPOSTA` anterior. Às 12:02, `RECUSA` e `SILENCIO` entram juntos e o maior PK deixa `silencio_decidido`. A sonda em memória confirmou as duas saídas. O corte da tarefa já existia na c5. O efeito novo é o horário exibido do fecho poder anteceder o silêncio efetivo. Efeito ponta a ponta na tela ou na fila real **[nao verificado]**. `app/chamados/models.py:2315,4868` · `app/chamados/services/tarefa_do_dia.py:166,183,390,401,476,479` · `app/templates/chamados/partials/modal_fio.html:407`
- **FILA — acervo anterior.** O delta muda a atribuição dos próximos fechamentos. O seletor continua usando o valor persistido, então uma linha eventualmente gravada pela c5 com hora elevada ainda pode ganhar a eleição. A existência dessas linhas em produção está **[nao verificado]**. `app/chamados/models.py:2315,2322` · `app/chamados/services/fio.py:170,171`

## 3. Mordida dos REDs

| Item | Veredito |
|---|---|
| A/B e mutante `fechada_em = instante_efetivo` | **SEM ACHADO.** O novo RED exige silêncio de A às 12:02 e fechos às 12:00/12:01. O mutante falha na dupla de horários, no `data-reabertura-admin` e no estado após o POST. A sonda confirmou a troca da disputa eleita. O RED verifica o alvo do formulário e a escrita do POST. O cabeçalho histórico foi conferido pelo código. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:213,222,227,234,237` · `app/chamados/services/fio.py:350,359,362` |
| Virada, leitura antes da trava, novo `now()` e callback | **SEM ACHADO.** O teste move o relógio após adquirir a trava e de novo ao entrar no carimbo. Ler cedo muda os horizontes esperados de C6/C7. Ler novamente no `save` muda `fechada_em`. Omitir `quando` move o silêncio para depois da virada, e antecipar o callback usa o carimbo anterior da fixture. As asserções distinguem esses mutantes. `app/chamados/tests/test_c7_tela_admin_encerra.py:639,645,651,663,667,669` · `app/chamados/models.py:2263,2289,2315,3515,3707,3713` |
| `RECUSA` e `REABERTURA` adiantadas | **SEM ACHADO.** Filtrar só `REABERTURA` deixa `RECUSA` por último e devolve `responder`, como confirmou a sonda. Suprimir o piso põe o silêncio antes da `REABERTURA` adiantada. Ler antes da trava também falha no caso em que a trava fornece o instante maior. `app/chamados/models.py:4868,4878` · `app/chamados/tests/test_c7_tela_admin_encerra.py:691,693,698,704,728,733` · `app/chamados/services/tarefa_do_dia.py:170,183` |
| Chave do reenvio | **SEM ACHADO.** Persistir só as carimbadas falha na seleção inteira. Omitir a chave do `refresh` falha no segundo reenvio da instância velha. Omiti-la do `save` de qualquer reabertura falha na releitura. `app/chamados/models.py:2247,2319,2322,2548,2573` · `app/chamados/tests/test_c7_tela_admin_encerra.py:474,478,549,564,571` |
| Teste vizinho `test_e4c_f5_82c3c_cartao_misto` | **SEM ACHADO — nenhuma asserção enfraquecida.** Reverti em memória os imports e o método acrescentado e obtive o blob-base `34c520aec` do anexo. Permanecem as asserções de empate por PK, de horário prevalecendo sobre PK e do alvo efetivamente reaberto. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:33,180,186,191,194,197` |

## 4. Classes estruturais

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO.** A seleção usa C6, o fecho usa C7 e `fio_vivo` delega a C6. O cartão e o POST compartilham o seletor da reabertura. `app/core/juizes.py:298,299,307` · `app/chamados/models.py:2077,2212,2312` · `app/chamados/juizes.py:1625` · `app/chamados/services/fio.py:350` · `app/chamados/services/acoes_disputa.py:296` |
| 2º escritor | **SEM ACHADO.** O fecho grava a disputa por uma porta. O veredito da célula também produz `SILENCIO` e usa o mesmo caminho de carimbo e registro. O receiver de outbox cede a emissão ao registrador quando ele salva a projeção. `app/chamados/models.py:2322,3713,4972,4977` · `app/ponto/services/veredito_celula.py:200` · `app/chamados/signals.py:255,261` |
| Relógio fora da borda | **FILA herdada.** O integral usa relógios independentes para o carimbo e o fecho, inclusive no desligamento. No selecionado, uma escolhida pode elevar o horizonte antes de C6 decidir se ela está viva. Esse horizonte pode mudar o dia civil e a janela em que C7 julga uma irmã. `app/chamados/models.py:2209,2212,2289,2312,2315,3515` · `app/colaboradores/services/desligamento.py:167` · `app/chamados/juizes.py:937,1572` |
| Derivação paralela | **FILA herdada.** C6 reduz a sequência inteira e depois projeta as colunas no horizonte. A tarefa corta as linhas antes da redução. Uma `RECUSA` futura pode já ter zerado a resposta para C6 enquanto a tarefa ainda lê a resposta anterior. A guarda de respostas sem veredito também lê a composta atual. `app/chamados/models.py:2063,4700,4731,4805` · `app/chamados/juizes.py:1479,1505` · `app/chamados/services/tarefa_do_dia.py:401,434` |
| Selo sem mordida | **FILA herdada.** O selo textual verifica o prefixo de `update_fields`. A seleção é coberta pelos REDs funcionais de reenvio. O teste de rollback injeta falha já no primeiro carimbo e deixa sem prova o cenário em que o primeiro escreveu e o segundo falhou. `app/chamados/tests/test_selo_resolucao_um_escritor.py:243,245` · `app/chamados/tests/test_c7_tela_admin_encerra.py:549,735,739` |
| Ordem de trava | **SEM ACHADO** no fecho por pergunta com instância aberta e na reabertura do questionário. **FILA herdada** no reenvio com instância já fechada: ele pode decidir pela foto anterior à trava se a disputa foi reaberta depois da carga. `app/chamados/models.py:2158,2168,2240,2263,2542,2568,2634` |
| Campo com dois significados | **SEM ACHADO** para novas escritas de `fechada_em`. **FILA herdada** no histórico de `materializada_em`: o carimbo de `admin_decidiu` sobre o silêncio pode aparecer como “o fato do dia foi registrado”. `app/chamados/models.py:2289,2315,3515` · `app/chamados/services/historico.py:104,106` |
| `except` e fallback | **FILA herdada.** O POST de fecho captura `RecusaDaPorta`, e a falha interna tem teste de propagação. C6 registra a exceção do juiz de materialização e pode devolver `False`. Trilha e receivers de fecho têm tratamento best-effort. Sem compensador posterior, o fallback devolve o próprio relógio recebido. `app/chamados/views_disputa_admin.py:75,77` · `app/chamados/tests/test_c7_tela_admin_encerra.py:739` · `app/chamados/juizes.py:1580,1593,1596` · `app/core/observ.py:94,98` · `app/chamados/signals.py:47,166` · `app/chamados/models.py:4878` |
| Relógio solto em teste | **SEM ACHADO.** As duas classes congelam o relógio. Os REDs movem a hora explicitamente na trava, no carimbo, na recusa e entre A e B. `app/chamados/tests/test_c7_tela_admin_encerra.py:70,645,651,713,725` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:56,204,206,211,215` |

## 29/11 02:31 · sessao 15f54ade22c2 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

No fecho por pergunta, `fechada_em` passou a guardar `relogio_do_fecho`, lido uma vez sob a trava. C6, `SILENCIO.ato_em` e a releitura C7 usam o mesmo `instante_efetivo`, que pode subir até o ato compensador. Assim, A pode fechar às 12:00 com silêncio efetivo às 12:02, e B, fechada às 12:01, é a escolhida para reabrir. `chamados/models.py:2239,2263,2207,2289,2312,2315` · `chamados/services/fio.py:160,350` · `chamados/services/acoes_disputa.py:296`

### Cura × RED × mutante

| Regra | RED | Mutante e motivo da falha |
|---|---|---|
| Ordenar pelo relógio do fecho | Duas disputas do mesmo chamado. A tem `RECUSA` às 12:02. O teste exige que o cartão nomeie B e que o POST reabra B. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:197,222,227,234` | Gravar `instante_efetivo` em `fechada_em` faz A ficar com 12:02. A base e o mutante elegeram e reabriram A na sonda. `chamados/models.py:2315` · `chamados/services/fio.py:171` · `chamados/services/acoes_disputa.py:296` |
| Reusar a leitura sob a trava na virada | O teste move o relógio ao adquirir a trava e novamente no carimbo. C6, C7, silêncio e `fechada_em` devem refletir a leitura da trava nesse cenário. `chamados/tests/test_c7_tela_admin_encerra.py:635,645,651,663,667,669` | Gravar um novo `_tz.now()` no save desloca `fechada_em` para depois da virada. Ler antes da trava deixa o horário um minuto cedo. Omitir `quando` atrasa o silêncio, e antecipar o callback usa o carimbo anterior. `chamados/models.py:2263,2289,2315,3515,3707,3713` |
| Preservar a `RECUSA` adiantada da c5 | A `RECUSA` das 12:01 deve dar lugar a `silencio_decidido`. `chamados/tests/test_c7_tela_admin_encerra.py:710,728,733` | Filtrar só `REABERTURA` deixa `RECUSA` por último e a tarefa volta a pedir `responder`. `chamados/models.py:4868` · `chamados/services/tarefa_do_dia.py:170,183` |
| Preservar a `REABERTURA` adiantada | Os testes exigem o silêncio no maior instante entre a trava e a reabertura. `chamados/tests/test_c7_tela_admin_encerra.py:698,704` | Suprimir o piso deixa o silêncio antes da reabertura adiantada. Ler antes da trava perde o instante posterior da trava. `chamados/models.py:2263,4870,4878` |
| Preservar a chave do reenvio | Persiste a seleção inteira, relê a chave na instância antiga e limpa a chave em ambas as reaberturas. `chamados/tests/test_c7_tela_admin_encerra.py:468,537,564,571` | Gravar só as carimbadas troca `[A, B]` por `[B]`. Omitir a chave do `refresh` deixa a instância antiga sem a seleção. Omiti-la do `save` de uma reabertura conserva a seleção anterior. `chamados/models.py:2247,2319,2548,2573` |

A sonda em memória exercitou o fecho, o seletor e a ação de reabertura com dublês de persistência, trava e C6. Também conferi a compilação dos três arquivos e executei sete verificações estáticas sem banco. Suite Django com ORM, HTML renderizado, contenção real e incidência em produção **[nao verificado]**. A certificação fica com Code e Opus. `chamados/models.py:2263,2315` · `chamados/tests/test_c7_tela_admin_encerra.py:764` · `chamados/tests/test_selo_resolucao_um_escritor.py:152`

### `fechada_em`

- **Escrita.** `DisputaSupervisao.fechar` grava o horário. `reabrir_admin` e `reabrir_sistema` gravam `None`. `chamados/models.py:2315,2322,2542,2568`
- **Leitura.** O seletor compartilhado pelo cartão e pelo POST ordena por horário e, no empate, pelo maior PK. A mensagem do fecho, a recusa de novo fecho e o modal exibem a data. A propriedade `aberta`, a fila do app e os signals consultam a nulidade. `chamados/services/fio.py:160,350` · `chamados/services/acoes_disputa.py:296` · `chamados/views_disputa_admin.py:84` · `templates/chamados/partials/modal_fio.html:407` · `chamados/models.py:2019,2167` · `chamados/services/pergunta_no_app.py:88` · `chamados/signals.py:29,131,155`

### Fila

- `ATOS_QUE_COMPENSAM` inclui `DEVOLUCAO`, que preserva a resposta e devolve ao admin para validar. `chamados/models.py:4513` · `chamados/services/validacao.py:249,265` · `chamados/services/tarefa_do_dia.py:172`
- `ABSORCAO` rejeitada pode exigir resposta do colaborador. A porta de rejeição tenta reabrir as perguntas recuperáveis. `chamados/services/tarefa_do_dia.py:185` · `chamados/services/materializacao.py:1287,1293`
- O modo integral mantém leituras independentes para o carimbo e para o fecho. A cascata de desligamento usa esse modo. `chamados/models.py:2289,2315,3515` · `colaboradores/services/desligamento.py:167`

## 29/11 02:25 · sessao 1137efa446df · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c9 pelo retorno do POST nativo.** A rota recusa corretamente o formulário sem o par, mas devolve um fragmento do fio que não exibe “Recarregue a pagina” na navegação do detalhe. No modal do painel, o HTMX lê o aviso e substitui o conteúdo. `app/templates/chamados/detalhe_local.html:319`, `app/templates/core/_dialogo.html:228`, `app/chamados/views.py:1398`, `app/core/respostas.py:74`, `app/templates/core/_dialogo.html:78`.

Conferi os 11 arquivos do delta `880cb9f54..6f9211897` contra o commit e rodei sondas em memória sobre os ramos de POST. Suíte Django, navegador, troca real de workers e ocorrência ou volume em produção **[nao verificado]**.

## 1. Emissores vivos — SEM ACHADO no par

| Emissor | O que envia e o que mostra |
|---|---|
| Detalhe | POST nativo. O PK oculto vem de `chamado.disputa_obj.pk`, a mesma disputa publicada como `disputa_aberta` no cabeçalho. O hidden, o rótulo e a confirmação leem o mesmo `n`. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/acoes_chamado.py:423`, `app/templates/chamados/detalhe_local.html:273`, `app/templates/chamados/detalhe_local.html:319`. |
| Modal | POST HTMX. O PK oculto e o cabeçalho leem `chamado.disputa_obj.pk`. O hidden, o rótulo e a confirmação leem o mesmo `n_apaga`. A confirmação só aparece com contagem positiva. `app/templates/chamados/partials/modal_fio.html:126`, `app/templates/chamados/partials/modal_fio.html:404`. |

Esses são os dois formulários encontrados para a rota nomeada ou seu caminho literal na cópia. As views renderizam esses templates. O JS do painel carrega e ativa o parcial. O push de reabertura e o de recobrança enviam título e texto, sem link POST. E-mail ou integração externa à cópia **[nao verificado]**. `app/chamados/urls.py:20`, `app/chamados/views.py:557`, `app/chamados/views.py:935`, `app/chamados/views.py:1401`, `app/templates/chamados/painel_gestao.html:528`, `app/chamados/views.py:1461`, `app/chamados/services/disputa_emissao.py:1850`, `app/chamados/fcm_utils.py:101`.

**FILA — casca VA/VT.** A fila injeta o mesmo parcial em `#painel-conteudo`, sem chamada local a `htmx.process`. O formulário aponta para `#fio-conteudo`, presente no painel de chamados. O clique nessa casca **[nao verificado]**. `app/templates/colaboradores/fila_solicitacoes_beneficio.html:85`, `app/templates/colaboradores/fila_solicitacoes_beneficio.html:116`, `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/painel_gestao.html:260`.

## 2. Recusa e deploy — BLOQUEIA o retorno nativo, SEM ACHADO de escrita de negócio [nao verificado]

- **SEM ACHADO — recusa antes da trava.** Com permissão e disputa aberta elegível, faltar qualquer campo devolve `aviso` com “O formulario de reabertura esta incompleto. Recarregue a pagina.” A recusa sai antes do `atomic` e preserva respostas, atos de reabertura, prazo e followups da ação. O envelope emite um `WARNING` de recusa e, no POST nativo, enfileira uma Django message. Permissão negada ou ausência de disputa elegível têm precedência e devolvem suas próprias mensagens. `app/chamados/views.py:1406`, `app/chamados/views.py:1416`, `app/chamados/views.py:1425`, `app/core/respostas.py:74`, `app/core/recusa_critica.py:70`.
- **BLOQUEIA — o que aparece.** No painel, a resposta `200` traz o parcial atualizado e o aviso em `HX-Trigger`, que o JS mostra em toast. No detalhe, `hxConfirmSubmit` chama `form.submit()` e navega para a resposta `200`. A view devolve o parcial do modal, sem a casca que renderiza a mensagem. O teste legado verifica o cabeçalho `HX-Trigger` num POST nativo e deixa a mensagem visível sem cobertura. `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/core/_dialogo.html:78`, `app/templates/core/_dialogo.html:228`, `app/chamados/views.py:1398`, `app/templates/chamados/partials/modal_fio.html:1`, `app/templates/base.html:334`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186`.
- **FILA — janela de deploy.** O Python e o modal entram no mesmo commit. O HUP gracioso drena os workers e espera a troca de PIDs. HTML novo com Python c8 já envia o par que c8 confere. HTML antigo em aba aberta ainda pode postar sem o par para c9, mesmo após a troca de workers. O painel injeta o HTML no DOM e o service worker não intercepta POST nem inclui esse template no cálculo da sua versão. Cache efetivo do loader em produção, restauração por histórico do navegador ou HTMX e duração da janela **[nao verificado]**. `app/chamados/views.py:1416`, `app/templates/chamados/partials/modal_fio.html:405`, `880cb9f54:app/chamados/views.py:1416`, `880cb9f54:app/templates/chamados/partials/modal_fio.html:405`, `bin/deploy.sh:323`, `bin/deploy.sh:352`, `app/templates/chamados/painel_gestao.html:528`, `app/static/sw.js:33`, `app/core/views.py:523`.

## 3. Zero e alcance — SEM ACHADO na guarda, FILA no anúncio do efeito

- **SEM ACHADO — mesmo contrato no POST.** Ambos enviam `0` explicitamente. Sob a trava, o PK ainda precisa coincidir e o juiz precisa continuar contando zero corrigíveis. Com pendente viva, a rota recobra, renova o SLA e tenta enviar push. Esse ramo preserva as respostas e não grava ato de reabertura. Com apenas pendentes mortas, avisa que não há nada a cobrar. `app/templates/chamados/detalhe_local.html:323`, `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/views.py:1429`, `app/chamados/services/disputa_emissao.py:1815`, `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71`.
- **FILA — pode atingir perguntas que o usuário não viu no cartão.** Com zero, o detalhe confirma “APAGA as 0 resposta(s)” e o modal não pede confirmação. Nenhum dos dois anuncia o conjunto de pendentes que o POST vai recobrar. A view lê a disputa inteira, inclusive uma pendente viva de outro cartão ou surgida depois do GET, desde que o total de corrigíveis continue zero. Com contagem positiva, o teste do furo já codifica o outro caso: a irmã não aparece na lista do detalhe e o POST do modal registra os dois atos. Uma troca de perguntas que preserve PK da disputa e contagem também passa. `app/templates/chamados/detalhe_local.html:316`, `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/services/acoes_chamado.py:360`, `app/chamados/services/fio.py:319`, `app/chamados/views.py:1429`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:115`.

## 4. Oito vizinhos e REDs — SEM ACHADO de enfraquecimento, FILA na cobertura

| Vizinho | Veredito |
|---|---|
| `test_b8_smoke_reabertura` | **SEM ACHADO.** Ainda exige que supervisão zere a resposta com o teto do colaborador esgotado. `app/chamados/tests/test_b8_smoke_reabertura.py:69`. |
| `test_chamados_views_s109` | **SEM ACHADO.** Mantém o caso feliz e a proteção da materializada. No negativo, calcular o anúncio com o juiz deixa o teste alcançar a escrita se o próprio juiz passar a incluir a materializada. A asserção continua conferindo o carimbo. `app/chamados/tests/test_chamados_views_s109.py:352`, `app/chamados/tests/test_chamados_views_s109.py:370`. |
| `test_e4c_f5_voltaC3_reabrir` | **SEM ACHADO.** Passa a postar os campos do HTML e mantém as verificações de sucesso, rótulo após o POST e contagem chamada uma vez no novo GET. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:104`. |
| `test_e4d_contrato_rota_b_deploy` | **SEM ACHADO.** Preserva as asserções do GET c2 e acrescenta POST, ausência de ato e push, resposta preservada e aviso no cabeçalho. O form histórico é extraído do `<title>`. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167`. |
| `test_f5_v5_guarda_sob_trava` | **SEM ACHADO.** Ainda exige que a intercalação aconteça, que a resposta fique intacta e que não haja reabertura nem sucesso. `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:49`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:66`. |
| `test_reabrir_pendente_pelo_juiz` | **SEM ACHADO.** O zero explícito conserva os casos de viva, morta e mistura. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:55`, `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:66`. |
| `test_recobrar_questionario` | **SEM ACHADO.** O zero continua passando pelos casos de prazo, trilha e push. O caso positivo de reabertura envia `1` e ainda exige limpar a resposta. `app/chamados/tests/test_recobrar_questionario.py:70`, `app/chamados/tests/test_recobrar_questionario.py:81`, `app/chamados/tests/test_recobrar_questionario.py:113`. |
| `test_ui4_reabrir_por_destino` | **SEM ACHADO.** Mantém recobrança e reabertura pelo furo, recobrança pelo container e mensagem sem disputa. `app/chamados/tests/test_ui4_reabrir_por_destino.py:44`. |

| RED novo ou ampliado | Mutante e asserção atingida |
|---|---|
| Par e efeito pelo modal | Retirar qualquer hidden derruba a igualdade com o detalhe. Com o par, o teste exige os dois IDs de reabertura. `app/templates/chamados/partials/modal_fio.html:408`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:129`. |
| Modal anuncia `1`, trava relê `2` | Retirar a comparação de quantidade leva duas perguntas ao escritor e derruba a asserção de zero atos. Na sonda com c8 e o POST antigo, reabre uma, pelo recorte anterior à trava. `app/chamados/views.py:1426`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:209`, `880cb9f54:app/chamados/views.py:1426`. |
| Metades ausentes | Trocar `or` por `and` derruba o aviso esperado. O subcaso novo, só com a contagem, fecha a lacuna do c8/ver1. `app/chamados/views.py:1418`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:220`. |
| Ambos ausentes | Restaurar XOR e contagem opcional volta a chamar recobrança no caso pendente e a reabrir a resposta no POST legado. Restaurar só XOR já derruba a asserção da mensagem. `app/chamados/views.py:1418`, `app/chamados/views.py:1430`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:227`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186`. |

**FILA — selo sem mordida em duas bordas.** Deslocar a guarda de ausência para logo depois da releitura sob a trava preserva as asserções dos casos de anúncio ausente. Eles conferem mensagem e efeitos, sem espiar a trava. O zero positivo é montado à mão nos testes de recobrança. O teste de render após reabrir confere apenas o rótulo nesse estado, então omitir o hidden da contagem quando ela vale zero escapa a esses testes. Mutantes na suíte Django **[nao verificado]**. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:220`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:186`, `app/chamados/tests/test_recobrar_questionario.py:70`, `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:116`.

## 5. Quem escreve e quem lê — SEM ACHADO nos dois campos

| Campo | Escritores e leitores |
|---|---|
| `disputa_anunciada` | Os dois templates serializam `chamado.disputa_obj.pk`. A view lê `request.POST` e passa o valor a `corrigiveis_sob_a_trava`, que compara o PK relido. `app/templates/chamados/detalhe_local.html:324`, `app/templates/chamados/partials/modal_fio.html:408`, `app/chamados/views.py:1416`, `app/chamados/views.py:1426`, `app/chamados/services/acoes_disputa.py:113`. |
| `corrigiveis_anunciadas` | Os dois templates serializam a contagem do mesmo juiz. No modal, a tag reutiliza a contagem por PK durante o render. A view lê e compara `str(n)` sob a trava, antes de reabrir ou recobrar. São campos de formulário, sem persistência nesses caminhos. `app/templates/chamados/detalhe_local.html:325`, `app/templates/chamados/partials/modal_fio.html:409`, `app/chamados/templatetags/chamados_tags.py:241`, `app/chamados/views.py:1417`, `app/chamados/views.py:1429`. |

## 6. Classes

| Classe | Veredito |
|---|---|
| Segundo juiz | **SEM ACHADO no delta.** A eleição unitária delega ao lote. Render e POST usam `perguntas_corrigiveis`. **FILA** no fallback por destino do juiz existente, cuja consulta exige disputa aberta e não filtra a vida da pergunta que elege. `app/chamados/services/fio.py:133`, `app/chamados/services/fio.py:148`, `app/chamados/templatetags/chamados_tags.py:241`, `app/chamados/services/acoes_disputa.py:121`, `app/chamados/juizes.py:1855`. |
| Segundo escritor | **SEM ACHADO.** A reabertura delega ao lote que registra o ato e descarimba. A recobrança usa as portas de SLA, nota e auditoria. `app/chamados/views.py:1433`, `app/chamados/services/disputa_emissao.py:1699`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1841`. |
| Relógio fora da borda | **SEM ACHADO no instante dos atos.** Reabertura e SLA tomam o relógio sob a trava. **FILA** no instante da leitura de vida, resolvido pelo juiz sob demanda, sem um `agora` comum passado pela view. `app/chamados/services/disputa_emissao.py:1680`, `app/chamados/services/disputa_emissao.py:1843`, `app/chamados/views.py:1439`, `app/chamados/juizes.py:911`, `app/chamados/juizes.py:1568`. |
| Derivação paralela | **FILA.** A lista do modal seleciona a primeira aberta própria por container sem o `-pk` do cabeçalho. Na recobrança, o aviso conta as vivas sem resposta, enquanto nota e auditoria contam todas as sem resposta. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:349`, `app/chamados/views.py:1439`, `app/chamados/services/disputa_emissao.py:1838`. |
| Selo sem mordida | **FILA.** A linha `LEI-AKITA` consta no corpo do commit. Os REDs distinguem os mutantes centrais pela leitura e pela sonda de ramos. As lacunas de trava e render zero estão no item 4. `CLAUDE.md:28`, `CLAUDE.md:62`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:209`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:227`. |
| Ordem de trava | **SEM ACHADO de inversão nova.** Colaborador → Disputa → Chamados por PK → escrita do lote. **FILA** para a comparação com o `ch` carregado antes da trava e para push e render síncronos dentro do `atomic` da recobrança. Concorrência entre conexões **[nao verificado]**. `app/chamados/views.py:1396`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/models.py:2969`, `app/chamados/models.py:2979`, `app/chamados/models.py:2991`, `app/chamados/views.py:1441`, `app/chamados/services/disputa_emissao.py:1850`. |
| Campo com dois significados | **SEM ACHADO no par. FILA** em `disputa_obj`, que no detalhe representa a aberta elegível e no fio também serve ao histórico. A supervisão só recebe o form do modal no ramo de disputa aberta. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/fio.py:352`, `app/templates/chamados/partials/modal_fio.html:362`. |
| `except` que engole | **FILA.** A reabertura captura exceção do push e ainda diz que notificou. A recobrança absorve e registra a exceção, e a view ignora o retorno. A função FCM também pode devolver `ok=False` sem levantar exceção. `app/chamados/views.py:1441`, `app/chamados/views.py:1461`, `app/chamados/services/disputa_emissao.py:1850`, `app/core/observ.py:86`, `app/chamados/fcm_utils.py:101`. |
| Fallback sem anúncio | **SEM ACHADO na rota nomeada. FILA na outra porta.** Os POSTs genéricos do fio e do modal ainda despacham `acao_reabrir_disputa`, que alcança o mesmo escritor sem ler o par. O ramo tem teste por POST direto. Emissor de tela para esse despacho não apareceu na busca da cópia. `app/chamados/views.py:1418`, `app/chamados/views.py:675`, `app/chamados/views.py:959`, `app/chamados/services/fio.py:795`, `app/chamados/services/acoes_disputa.py:125`, `app/chamados/tests/test_paridade_fio_modal.py:83`. |

## 29/11 02:24 · sessao dbc41f7c8ac1 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

**BLOQUEIA — `fechada_em` passou a misturar a hora efetiva do `SILENCIO` com a hora do relógio. Isso pode fazer a reabertura administrativa escolher uma disputa fechada antes de outra do mesmo chamado.** O bloqueante anterior, `RECUSA` adiantada, está curado na origem para o POST por pergunta. [app/chamados/models.py:2206, :2285, :2311, :4858] [app/chamados/services/fio.py:160] [app/chamados/services/acoes_disputa.py:295] [nao verificado]

Os hashes dos dois arquivos da cópia coincidem com os blobs finais do diff anexado. O hash do commit e o intervalo Git `9b35e4f42..HEAD` são **[nao verificado]**. Conferi o código e executei em memória o cálculo do instante, o leitor da tarefa e o seletor da reabertura. Execução ORM dos REDs, contenção real, banco, logs e incidência em produção **[nao verificado]**. [app/chamados/models.py:2311, :4858] [app/chamados/tests/test_c7_tela_admin_encerra.py:661, :702]

## 1. `RECUSA` adiantada e conjunto de atos

- **SEM ACHADO — cura da `RECUSA` no POST.** A recusa limpa resposta e carimbo. Sob a trava, o fecho relê as decisões e eleva o instante até a `RECUSA` adiantada. A porta atribui `materializada_em` antes de avaliar o callback que monta `SILENCIO.ato_em`. No empate, o PK maior põe `SILENCIO` por último. Em memória, a c5 retornou `('silencio_decidido', [])` no horizonte da recusa. O filtro antigo retornou `responder` para o colaborador. [app/chamados/services/validacao.py:1020] [app/chamados/services/disputa_emissao.py:1696, :1715] [app/chamados/models.py:2260, :2285, :3703, :3709, :4864] [app/chamados/services/tarefa_do_dia.py:170, :183, :388]
- **FILA — `ATOS_QUE_COMPENSAM` tem outro significado.** A tupla é a regra F5 de avanço do instante dos atos compensadores. `DEVOLUCAO` preserva a resposta e devolve **ao admin** para validar. `REABERTURA` comum e `RECUSA` devolvem ao colaborador. A `REABERTURA` marcada como ressuscitação também está na tupla, mas a tarefa a exclui antes de eleger a última decisão. [app/chamados/models.py:4506, :4608, :4877] [app/chamados/services/validacao.py:249, :265] [app/chamados/services/tarefa_do_dia.py:170, :395]
- **FILA — há outros ramos que exigem ação do colaborador.** `ABSORCAO` rejeitada e `RESPOSTA` sem texto podem exigir `responder`. `ABSORCAO` aguardando documento exige `entregar_documento`. Em memória, uma `ABSORCAO` rejeitada adiantada ficou depois do `SILENCIO` e devolveu `responder`. No fluxo normal, a rejeição tenta gravar `REABERTURA` para as absorvidas recuperáveis. Os escritores atuais rejeitam o meio-par de resposta. Reprodução completa desses casos pelo POST **[nao verificado]**. [app/chamados/services/tarefa_do_dia.py:166, :185] [app/chamados/services/materializacao.py:1235, :1287, :1293] [app/chamados/services/fio.py:1890] [app/chamados/models.py:4864]
- **SEM ACHADO — demais leitores da tupla.** `_no_ultimo_ato`, dentro de `registrar`, aplica o máximo por pergunta aos três atos. O vigia I23 conta esses mesmos atos acima de `agora + 1 min`. A c5 mantém a composição da tupla e acrescenta o consumo em `instante_do_silencio`. Alterar a tupla mudaria tanto a gravação quanto o universo do vigia. Nos testes, há um dublê que copia a tupla e um mutante que a amplia para todos os atos. [app/chamados/models.py:4509, :4864, :4889, :4896, :4972] [app/chamados/management/commands/auditar_invariantes_chamados.py:1131] [app/chamados/tests/test_e4_expand.py:400] [app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:151] [nao verificado]

## 2. `fechada_em` e coerência C6/C7

- **SEM ACHADO — igualdade dentro do fecho selecionado.** O `agora` efetivo chega à seleção C6, ao `SILENCIO`, à releitura C7 depois dos carimbos e a `fechada_em` quando a disputa fecha. Se ainda houver fio vivo ou resposta sem veredito, o C7 mantém a disputa aberta. [app/chamados/models.py:2068, :2206, :2260, :2285, :2306]
- **BLOQUEIA — ordem usada pela reabertura.** Se A fecha às 12:00 com `RECUSA.ato_em=12:02`, a c5 grava `fechada_em=12:02`. Se B, do mesmo chamado, fecha depois às 12:01 com o relógio corrente, o seletor escolhe **A**. Confirmei a inversão em memória com o seletor da cópia. O cartão usa a mesma escolha e o POST reabre a disputa eleita. Há teste do fluxo com duas fechadas do mesmo chamado. [app/chamados/models.py:2311, :4864] [app/chamados/services/fio.py:160, :350] [app/chamados/services/acoes_disputa.py:295] [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:178] [nao verificado]
- **FILA herdada — modo integral.** Pode gravar `fechada_em` anterior ao `SILENCIO`: o carimbo lê `now()` primeiro e o fecho lê outro `now()` depois. Se o relógio recuar de 12:01 para 12:00 entre ambos, a ordem persistida se inverte. Esse ramo também fica sem o piso da `RECUSA` e sem o horizonte único da seleção C6/C7. A cascata de desligamento chama esse caminho. [app/chamados/models.py:2206, :2260, :2277, :2306, :2311, :3511] [app/colaboradores/services/desligamento.py:164]

## 3. Mordida dos REDs

| Veredito | Mutante e ponto de falha |
|---|---|
| **SEM ACHADO — `RECUSA` nova** | Voltar a `d.ato == cls.REABERTURA` deixa `RECUSA` por último às 12:01. A leitura exige `silencio_decidido` na linha 720. A inversão também falha na comparação `(ato_em, pk)` da linha 725. Reproduzi a troca de saída do leitor em memória. [app/chamados/models.py:4864] [app/chamados/tests/test_c7_tela_admin_encerra.py:702, :720, :725] |
| **SEM ACHADO — reabertura adiantada e relógio antes da trava** | Tirar o ajuste deixa o silêncio antes da reabertura adiantada e falha na ordenação. Ler o relógio antes da trava deixa o carimbo no máximo no instante da reabertura, enquanto o outro RED exige o instante posterior da trava. [app/chamados/models.py:2260, :4864] [app/chamados/tests/test_c7_tela_admin_encerra.py:664, :683, :690, :696] |
| **SEM ACHADO — virada** | Tirar `quando=agora` faz `SILENCIO.ato_em` cair depois da virada e falhar na linha 659. Restaurar `_tz.now()` só no fecho falha na linha 661. Avaliar o callback antes de atribuir o carimbo também falha na linha 659, pois a fixture começa com carimbo anterior. [app/chamados/models.py:2285, :2311, :3511, :3703] [app/chamados/tests/test_c7_tela_admin_encerra.py:635, :659, :661] |
| **SEM ACHADO — chave do reenvio** | Gravar só as carimbadas faz persistir `[B]` onde o teste exige `[A,B]`. Tirar a chave do `refresh` quebra o segundo reenvio da instância velha. Tirar a chave do `save` de qualquer reabertura deixa a seleção antiga na releitura. [app/chamados/models.py:2155, :2244, :2315, :2544, :2569] [app/chamados/tests/test_c7_tela_admin_encerra.py:468, :537, :564, :571] | [nao verificado]

## 4. Quem escreve e quem lê

| Campo ou função | Escrita, leitura e significado |
|---|---|
| **SEM ACHADO — `ato_em`** | `DecisaoPergunta.registrar` persiste. Os produtores são resposta humana, automática e pela trilha, validação, devolução, recusa/reabertura, retratação, absorção e silêncio. O passivo copia os instantes das colunas. O sentido é **instante efetivo do ato**: a redução e a face SQL ordenam por instante e PK, a tarefa corta pelo horizonte, o modal exibe e o I23 mede adiantamento. Na absorção vigente, o instante casa com o carimbo e o PK ordena a inserção. [app/chamados/models.py:2285, :2445, :3618, :3876, :4601, :4650, :4719, :4848, :4972] [app/chamados/services/disputa_emissao.py:1565, :1696, :1762, :1797] [app/chamados/services/validacao.py:176, :315, :394] [app/chamados/services/materializacao.py:1149] [app/ponto/services/veredito_celula.py:200] [app/chamados/management/commands/backfill_decisoes_pergunta.py:358] [app/chamados/services/tarefa_do_dia.py:388] [app/templates/chamados/partials/modal_fio.html:210] [app/chamados/management/commands/auditar_invariantes_chamados.py:1131] |
| **BLOQUEIA — `fechada_em`** | `fechar` grava o valor. `reabrir_admin` e `reabrir_sistema` limpam. Estado aberto, fila do app e signals leem a nulidade. A tela apresenta o valor como hora do fecho e o fio ordena por ele. A nulidade continua coerente. A ordenação e a apresentação recebem agora uma mistura de hora efetiva e hora do relógio. [app/chamados/models.py:2017, :2311, :2318, :2538, :2564] [app/chamados/services/pergunta_no_app.py:88] [app/chamados/signals.py:29, :131, :155] [app/chamados/views_disputa_admin.py:84] [app/chamados/services/fio.py:160, :254] |
| **SEM ACHADO — `instante_do_silencio` como escrita** | É cálculo em memória, chamado por `_guardas` no fecho selecionado. Lê decisões já carregadas e devolve um piso temporal que o chamador usa para seleção, carimbo e C7. O efeito desse piso sobre o dia civil e sobre as irmãs está na fila abaixo. [app/chamados/models.py:2192, :2206, :2260, :2285, :2308, :4858] |

## 5. Classes estruturais

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO.** A seleção usa C6 e o fecho selecionado consulta C7, que delega a redução a C15. A view apresenta o retorno da porta. [app/core/juizes.py:298, :307] [app/chamados/models.py:2068, :2209, :2308] [app/chamados/views_disputa_admin.py:75] |
| 2º escritor | **SEM ACHADO no delta.** O callback roda depois da atribuição do carimbo. O mesmo `registrar` salva projeção e linha. O receiver de outbox cede a emissão a essa porta. O veredito do dia é outro produtor de `SILENCIO` que usa a mesma porta. [app/chamados/models.py:3703, :3709, :4968, :4986] [app/chamados/signals.py:255] [app/ponto/services/veredito_celula.py:200] |
| Relógio fora da borda | **FILA.** O integral conserva leituras independentes. No selecionado, até uma escolhida que não será carimbada pode adiantar o horizonte usado para julgar uma irmã, inclusive mudando o dia civil e a janela viva. [app/chamados/models.py:2206, :2260, :2311, :3511] [app/chamados/juizes.py:637, :937, :1571] |
| Derivação paralela | **FILA.** C6 reduz a sequência inteira e depois projeta os campos no horizonte. A tarefa corta as linhas antes da redução. Uma `RECUSA` futura pode já ter zerado a resposta para o primeiro leitor enquanto o segundo ainda vê a resposta anterior. A guarda de resposta sem veredito também lê a composta atual. [app/chamados/models.py:2061, :4696, :4725, :4795] [app/chamados/juizes.py:1479, :1502] [app/chamados/services/tarefa_do_dia.py:394, :434] |
| Selo sem mordida | **FILA.** O selo textual aceita o prefixo de `update_fields` sem verificar a seleção. O teste de rollback injeta falha no primeiro carimbo. Os REDs de instante também deixam passar, pelas asserções presentes, um mutante que grava em `fechada_em` só o relógio bruto sob a trava, mantendo o `SILENCIO` elevado. A virada testa a igualdade sem compensador adiantado e o RED de recusa não confere `fechada_em`. [app/chamados/tests/test_selo_resolucao_um_escritor.py:231] [app/chamados/tests/test_c7_tela_admin_encerra.py:635, :702, :727] | [nao verificado]
| Ordem de trava | **SEM ACHADO** entre fecho aberto e reabertura do questionário. **FILA** no reenvio com instância já fechada, que pode responder pela foto antiga antes da trava se outra chamada reabriu a disputa. [app/chamados/models.py:2167, :2237, :2270, :2538, :2564, :2630, :3099] |
| Campo com dois significados | **BLOQUEIA** em `fechada_em` pelo efeito na escolha da disputa. **FILA** no histórico de `materializada_em`, que descreve `admin_decidiu` como “o fato do dia foi registrado”. [app/chamados/models.py:2311, :2285] [app/chamados/services/fio.py:160] [app/chamados/services/historico.py:99] |
| `except` que engole e fallback | **FILA herdada.** O POST captura a recusa tipada. C6 registra falhas e pode retornar `False` quando o juiz de materialização falha. A trilha e os receivers de fecho operam em best-effort. O fallback normal de `instante_do_silencio` sem compensador devolve o `agora` recebido. [app/chamados/views_disputa_admin.py:75] [app/chamados/juizes.py:667, :1580, :1593] [app/core/observ.py:85, :129] [app/chamados/signals.py:47, :166] [app/chamados/models.py:4864, :4869] |
| Relógio solto em teste | **SEM ACHADO.** A classe congela o relógio e os REDs movem explicitamente o tempo nos pontos de recusa, carimbo e trava. [app/chamados/tests/test_c7_tela_admin_encerra.py:70, :621, :644, :667, :705] | [nao verificado]

## 29/11 02:22 · sessao 0870071ba817 · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA o pouso da c1.** O merge confere o hash de `bin/` e de migrations, mas aceita texto sem prova de autoria como aprovação do Opus. O leitor dessa aprovação é código liberado ao Codex. O deploy também pode aplicar uma migration presente na árvore viva sem consultar a aprovação. `bin/disjuntor.py:197–200,1341–1395` · `bin/codex_pergunta.sh:181–193` · `bin/deploy.sh:185–234,306–317,339–343`

Conferi a cópia em modo somente leitura e usei o diff fornecido para comparar com a base. A cópia veio sem metadados Git. O hash, as execuções completas dos selos e o estado da produção ficam **[nao verificado]**.

## 1. BLOQUEIA — contrato literal

| Cláusula | Resultado na cópia |
|---|---|
| Codex escreve o restante de `bin/` na cópia | **SEM ACHADO no desenho do acesso.** O wrapper exige `app/` e `bin/` canônicos, revalida antes do executor e passa `-C` em `app/` e `--add-dir` em `bin/`. O selo usa executor falso. Escrita real em `bin/` **[nao verificado]**. `bin/codex_pergunta.sh:475–485,785–810` · `bin/tests/test_codex_pergunta.sh:120–137,467–469` |
| Lista fechada, `.claude/` inteira, `.git*`, hooks ativos fora, legado como código comum | **BLOQUEIA.** Os 12 nomes e as duas regras de diretório/prefixo estão presentes. O legado `app/core/hooks/` cai na regra comum de `app/`. Há fontes de hooks configurados fora dos 12 e selos reconhecidos por menção textual. `bin/codex_pergunta.sh:174–193,238–249` · `.claude/settings.json:14–29,34–57` · `app/docs/BACKLOG.md:2503` |
| Migrations na cópia, mão única, Opus antes de qualquer aplicação | **BLOQUEIA.** O aceite cobre migrations sob `app/` e `bin/`. A migration do mensageria fica fora das raízes graváveis, embora apareça na matriz do dossiê. Mão única está preservada. A aplicação ainda carece de uma verificação de aprovação no deploy. `bin/codex_pergunta.sh:170–182,805–810` · `mensageria/nucleo/migrations/0001_initial.py:7` · `bin/mao_unica.py:23,199–207` · `bin/deploy.sh:306–317,339–343` |
| Opus final do diff que pousa, inclusive caso 7 | **BLOQUEIA.** A porta roda antes da distinção mão única/mão dupla e abrange qualquer `bin/`. O hash deixa de fora o restante da árvore, inclusive alterações só em `.claude/` ou `.gitignore`. A autoria e o vínculo com a obra ficam abertos. `bin/disjuntor.py:1310–1327,1341–1384` |
| Opus construtor pela exceção, `CLAUDE.md` no mesmo commit, entrada após FERIADO, pouso próprio de instrumento | **FILA.** O diff fornecido inclui `CLAUDE.md` junto com as mudanças de instrumento. A regra de pouso próprio está escrita. A última posição do FERIADO no guia ainda é “espera valida”; autoria, exceção efetivamente usada, pouso do FERIADO e pouso próprio desta c1 **[nao verificado]**. `CLAUDE.md:358–361,388–403,421–426` · `app/docs/MODO-CHAT-CODEX.md:73–75` |
| Sete REDs antes e sete GREENs depois, selo com mutante | **BLOQUEIA o aceite literal.** Há casos e mutantes no código. O laudo declara cura anterior à captura do RED e casos 3 e 6 vermelhos pela forma de `--add-dir`, enquanto o comportamento que deveriam provar já passava. A cronologia e os recibos de execução **[nao verificado]**. `bin/tests/test_codex_pergunta.sh:45–52,479–490` · `bin/tests/test_wrapper2_lista_fechada.sh:21–67,99–129` |

## 2. BLOQUEIA — lista fechada e autoridade dos guardas

- **Uma função, dois leitores com entradas diferentes.** O inventário e `agente_nega` executam o mesmo `fechada()`. O inventário lê a worktree e o blob da base. O Agent lê o arquivo regular na raiz. Um selo novo pode ser recusado ao Codex e, enquanto ausente na raiz, também deixar de habilitar o Opus. A tupla executável é única. As enumerações do prompt, do `CLAUDE.md` e do selo são cópias textuais. `bin/codex_pergunta.sh:184–194,238–248,667–669` · `bin/disjuntor.py:2161–2175,2253–2268` · `CLAUDE.md:389–393` · `bin/tests/test_wrapper2_lista_fechada.sh:18–32`
- **SEM ACHADO para mudanças persistentes pelos atalhos de caminho examinados.** O inventário julga o caminho relativo observado, independentemente de a escrita usar `../` ou caminho absoluto. Git entrega nomes delimitados por NUL, e a varredura compara arquivos e ausências com a base. Renome de arquivo fechado acusa a origem removida. Symlink novo ou alterado e hardlink são recusados. Arquivo novo dentro de `.claude/` ou sob componente `.git*` também cai na regra. Caixa diferente ou quebra de linha dentro do nome literal cria outro nome para esse juiz. Um consumidor que trate a variante como o mesmo alvo **[nao verificado]**. O inventário final enxerga o estado deixado pela chamada. Escrita temporária restaurada durante a execução fica fora dessa prova. `bin/codex_pergunta.sh:174–193,205–257,482–485,785–810,825–856`
- **BLOQUEIA a cobertura semântica.** Conferi 56 de 130 entradas imediatas de `bin/tests/` classificadas pelo juiz na cópia, incluindo `test_lei_akita.sh`. O reconhecimento procura o nome no texto, então uma referência indireta fica fora e uma menção em comentário basta para fechar. Além disso, `handoff_sessao.sh` e `marco_de_clear.py` são alvos de hooks configurados e ficam graváveis pela regra de `bin/`. `bin/codex_pergunta.sh:181–193` · `bin/tests/test_wrapper2_lista_fechada.sh:39–44` · `bin/tests/test_lei_akita.sh:444,1030` · `.claude/settings.json:14–29,34–57`
- **BLOQUEIA por dependência aberta.** `disjuntor.py` importa `orcamento_contexto.py` para abrir o próprio recibo de aprovação. O pre-push e o certificador de pista carregam `recursos.sh`. O deploy executa `arvore_sem_conflito.sh` e `selo_reciclagem.sh`. Todos esses arquivos ficam graváveis pelo Codex. `encadeado.sh` também fica aberto e é chamado pela configuração de crons. A lista protege os arquivos de entrada dos guardas, mas deixa sob outro escritor código que participa dos vereditos ou roda com a autoridade do chamador. `bin/disjuntor.py:197–200,1375–1384` · `bin/pre-push.sh:91–92` · `bin/pista_certifica.sh:19–21,41–45` · `bin/deploy.sh:94–101,302–306` · `app/config/crons.py:1929–1933` · `bin/codex_pergunta.sh:181–193`

## 3. BLOQUEIA — `APROVA-DIFF`

- **Qual árvore.** `commit_msg.sh` passa a árvore efetiva do índice, via `git write-tree`. O disjuntor compara essa árvore com `HEAD`, sem detecção de renomes, e hasheia metadados e caminhos ordenados de `^bin/` ou de um segmento `migrations/`. Mudanças fora desse recorte conservam o digest. O `decode(..., 'replace')` também perde a identidade de nomes Git com bytes UTF-8 inválidos. `bin/commit_msg.sh:19–26,33–41` · `bin/disjuntor.py:1341–1353,2919–2924`
- **O que recusa.** Com `MERGE_HEAD`, árvore informada, caminho guardado e hook ativo, a ausência de linha válida, outro digest ou laudo só de testes devolvem `5` no disjuntor e abortam o commit. A chamada ao B3 está condicionada a `MERGE_HEAD`. Fast-forward e commit comum ficam fora dessa porta. O pre-push mostrado verifica LEI-AKITA e a árvore do push, sem repetir `APROVA-DIFF`. `bin/commit_msg.sh:29–45` · `bin/disjuntor.py:1356–1395` · `bin/pre-push.sh:33–42,65–74`
- **Quem pode escrever.** A porta aceita qualquer arquivo regular elegível em `logs/<OBRA>/final/` com a linha esperada. O teste comprova que texto escrito pelo próprio fixture libera o merge. A escrita direta em `logs/` pelo construtor fica fora do sandbox anunciado, mas a resposta do Codex é promovida a um destino escolhido pelo chamador sob `logs/`, sem excluir `final/`, antes do inventário. Isso dá à saída do Codex um canal até o leitor de aprovação quando o chamador usa esse destino. Uso desse canal em produção **[nao verificado]**. `bin/disjuntor.py:1369–1384` · `bin/tests/test_wrapper2_lista_fechada.sh:113–124` · `bin/codex_pergunta.sh:464–474,765–769,805–832`
- **Qualquer obra declarada vale.** Sim, é furo. O B3 recebe todas as obras declaradas, mas a aprovação retorna sucesso no primeiro par obra/digest que casa, sem vincular os caminhos àquela obra. O teste de “outra obra” só troca o nome dentro do recibo e mantém uma única `OBRA:` no merge. Ele deixa sem prova o caso com duas obras declaradas e um único recibo. `bin/disjuntor.py:1310–1332,1369–1384` · `bin/tests/test_wrapper2_lista_fechada.sh:110–124`

## 4. BLOQUEIA — migration até produção

**SEM ACHADO na classificação e na ordem normal.** `migrations/` segue mão única. Depois da aprovação, o B3 de mão única ainda recusa PARADA e estado ilegível. O ramo construtor chama o executor e o inventário. No deploy, a aplicação do core vem depois dos portões e antes do HUP. O mensageria aplica no boot, com entrada pelo `--restart`. `bin/mao_unica.py:23,199–207` · `bin/disjuntor.py:1313–1332` · `bin/codex_pergunta.sh:800–832` · `bin/deploy.sh:195–234,293–317,335–343` · `docker-compose.mensageria.yml:13–20`

**Há caminho no código sem Opus.** O deploy opera sobre a árvore viva. Sua guarda de conflito confere entradas não resolvidas e marcadores, e uma árvore de merge já preparada, com a migration no disco e ainda sem commit, pode passar por essa guarda. Se os demais portões estiverem verdes e o deploy normal for chamado, a migration do core pode ser aplicada sem que `commit-msg` tenha aprovado a árvore. O guia também manda seguir para deploy ao identificar fast-forward. Execução desse caminho em produção **[nao verificado]**. `bin/arvore_sem_conflito.sh:19–35` · `bin/deploy.sh:94–101,185–234,306–317` · `bin/commit_msg.sh:23–41` · `app/docs/MODO-CHAT-CODEX.md:60–65`

## 5. FILA — coerência dos leitores

CODEX 1/2, RAIAS 3, `OPUS_CONSTROI_TAGS`, `agente_nega` e os casos principais de `test_agente_no_modelo` concordam para `bin/` comum, migrations, `models/`, crons e os nomes fechados usuais. `CLAUDE.md` fica reservado ao Opus no CODEX 1, mas sozinho o arquivo fica sem abertura pelo Agent. A abertura também aceita um pedido misto por um único caminho fechado. O parser do brief divide em whitespace, vírgula e `;`, trata `./` e prefixo de worktree, e deixa `../`, outros absolutos e nomes com quebra de linha com semântica diferente da varredura. `CLAUDE.md:333–337,388–403,421–426` · `bin/disjuntor.py:2080–2083,2187–2202,2247–2268` · `bin/tests/test_agente_no_modelo.sh:137–169`

Encontrei a regra antiga no cabeçalho vivo do wrapper, que ainda diz `bin/` e migrations proibidos e só `-C …/app`. O BACKLOG ainda apresenta como aberta a versão do aval que libera hooks e `.claude/`. PROMPTS conserva esse aval histórico. O guia principal já traz a nova regra de escrita, mas conserva a instrução de deploy em fast-forward. A configuração e os hooks efetivamente ativos na viva **[nao verificado]**. `bin/codex_pergunta.sh:29–36,667–669,805–810` · `app/docs/BACKLOG.md:1937,2503` · `app/docs/PROMPTS.md:3268` · `app/docs/MODO-CHAT-CODEX.md:38,60–65`

## 6. BLOQUEIA — mordida dos selos e RED

| Selo | Mordida conferida no código |
|---|---|
| Lista fechada e inventário | Remover qualquer um dos 12 faz falhar a comparação do bloco E. A bateria do wrapper também neutraliza a consulta ao juiz, a leitura do blob da base, a proteção do symlink de `bin/` e o argumento `--add-dir`. Os controles de edição, remoção e esvaziamento exercitam o selo antigo. Os totais de mutantes mortos do laudo **[nao verificado]**. `bin/tests/test_wrapper2_lista_fechada.sh:23–54` · `bin/tests/test_codex_pergunta.sh:470–490,771–782` |
| Agent | Há mutantes para tirar o juiz, aceitar juiz ausente, recolocar migrations na proibição e retirar tags. O selo dedicado exige `is None` para os casos que devem abrir. O bloco 5 do selo novo é mais fraco, pois aceita uma negativa positiva por motivo diferente de `nao toca nenhum`. `bin/tests/test_agente_no_modelo.sh:137–169,377–412` · `bin/tests/test_wrapper2_lista_fechada.sh:78–96` |
| Mão única e deploy | O bloco 4 usa `app/folha/migrations`, que ainda seria mão única por `folha` se a regra `migrations` sumisse. O selo dedicado usa `app/core/migrations` e tem mutante `sem-migrations`. O selo de deploy morde a ordem operacional, sem testar prova de aprovação antes do apply ou do restart. `bin/tests/test_wrapper2_lista_fechada.sh:69–76` · `bin/mao_unica.py:23,204–207` · `bin/tests/test_mao_unica.sh:38,259` · `bin/tests/test_deploy_portoes_antes_do_migrate.sh:136–157,219–230` |
| Merge e prova real | O bloco 7 cobre comum, fechado e migration com hook real no fixture. Ficam sem mordida autoria, duas obras declaradas, digest parcial e estado F2 explícito. A prova com Codex real ainda tem controle positivo só em `app/`, enquanto o aceite de `bin/` usa executor falso. `bin/tests/test_wrapper2_lista_fechada.sh:99–129` · `bin/tests/prova_codex_pergunta_real.sh:67–74,137–140` · `bin/tests/test_codex_pergunta.sh:120–137,467–469` |

**FILA — `test_codex_sonda` é vermelho anterior pelo motivo citado.** Reapliquei só o filtro de forma, em leitura. Ele conta duas linhas fora do ramo construtor, a mensagem `gate/slot de codex exec` e a chamada real read-only. O diff fornecido preserva ambas e mantém os delimitadores reconhecíveis. O RELATO e o BACKLOG registram o mesmo `rc 1` na main anterior. A execução integral nesta cópia **[nao verificado]**. `bin/tests/test_codex_sonda.sh:88–92,112–113` · `bin/codex_pergunta.sh:703,800–818` · `app/docs/RELATO.md:15782` · `app/docs/BACKLOG.md:2504`

## 7. Classes

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO** na função dos 12. **BLOQUEIA** na definição de selo protegido, reduzida a menção lexical, com entradas diferentes por papel. `bin/codex_pergunta.sh:184–194,238–248` · `bin/disjuntor.py:2161–2175,2258–2268` |
| 2º escritor | **BLOQUEIA.** Recibo aceito sem autoria autenticada e dependências decisórias graváveis pelo construtor. `bin/disjuntor.py:197–200,1369–1384` · `bin/codex_pergunta.sh:181–193,464–474,823` |
| Relógio fora da borda | **SEM ACHADO.** O CLI captura `time.time()` na borda do B3. A porta nova decide por digest e texto. `bin/disjuntor.py:1326–1327,1356–1395,2933–2936` |
| Derivação paralela | **FILA.** As listas do prompt, da documentação e do selo são mantidas à parte da tupla executável. O selo compara a sua cópia com a tupla. `bin/codex_pergunta.sh:188,669` · `CLAUDE.md:389–393` · `bin/tests/test_wrapper2_lista_fechada.sh:18–32` |
| Selo sem mordida | **BLOQUEIA.** Os casos 3 e 6 carecem de RED pelo comportamento exigido. O caso 7 deixa abertas autoria e aprovação cruzada entre obras declaradas. `bin/tests/test_codex_pergunta.sh:45–52,479–490` · `bin/tests/test_wrapper2_lista_fechada.sh:110–124` |
| Ordem de trava | **SEM ACHADO** de inversão nova na admissão. **FILA** para o recibo, lido fora da trava de estado do B3 e sem protocolo de publicação com o escritor. Corrida observada **[nao verificado]**. `bin/codex_pergunta.sh:770–813` · `bin/disjuntor.py:345–361,1313–1327,1369–1384` |
| Campo com dois significados | **BLOQUEIA.** `OBRA:` identifica todas as obras para o B3 e serve como lista de qualquer obra autorizadora para o recibo. `guardado=` vincula um recorte, embora a promessa seja o diff que pousa. `bin/disjuntor.py:1310–1332,1341–1384` · `CLAUDE.md:393–396` |
| `except` que engole erro | **SEM ACHADO novo nessa porta.** Erros de Git e de leitura sobem, e `commit_msg.sh` recusa qualquer retorno diferente de zero. `bin/disjuntor.py:1345–1353,1375–1384,2929–2936` · `bin/commit_msg.sh:39–41` |
| Fallback | **BLOQUEIA** no percurso de pouso. O hook dá autoridade de aprovação só ao merge com `MERGE_HEAD`, e o roteiro manda seguir ao deploy no caso de fast-forward. O deploy tem caminhos de aplicação próprios, sem ler o recibo. `bin/commit_msg.sh:29–42` · `app/docs/MODO-CHAT-CODEX.md:60–65` · `bin/deploy.sh:306–317,339–343` |

## 29/11 02:20 · sessao 8cf04c53f290 · E4D-CONTRATO-ROTA-B · censo · origem=Code

## Escritores

Há dois pontos de escrita de `PerguntaDisputa.chamado_destino` pelas portas da aplicação. `_nascer` grava no nascimento e no reuso, e `reapontar_resolvedora` grava na pergunta existente. Os três `create` de `DisputaSupervisao` gravam `chamado` e `colaborador` juntos. `app/chamados/models.py:3315` `app/chamados/models.py:3326` `app/chamados/services/fio.py:1090` `app/chamados/services/disputa_emissao.py:601` `app/chamados/services/disputa_emissao.py:1137` `app/chamados/services/disputa_emissao.py:1372`

| Campo | Escritor e gravação | Guarda de dono antes da gravação |
|---|---|---|
| `PerguntaDisputa.chamado_destino` | `PerguntaDisputa._nascer`, chamado por `abrir` e `abrir_conversa`. Instancia a pergunta e faz `save(force_insert=True)`. `app/chamados/models.py:3080` `app/chamados/models.py:3098` `app/chamados/models.py:3323` | **Sim.** `recusa_destino_de_outro_colaborador(chamado_destino, disputa.colaborador_id, ...)` roda antes da trava. O helper aceita destino nulo ou `chamado.colaborador_id == colaborador_id`. `app/chamados/models.py:3144` `app/chamados/services/fio.py:1942` |
| `PerguntaDisputa.chamado_destino` | `PerguntaDisputa._nascer`, ramo de reuso da pergunta canônica. Atribui `ex.chamado_destino` e o inclui no `save(update_fields=upd)`. `app/chamados/models.py:3291` `app/chamados/models.py:3315` | **Sim.** Passa pela guarda inicial contra o dono da disputa e por `resolvedora_valida(chamado_destino, ex, ...)` antes da atribuição. O juiz compara com `ex.colaborador_id`. `app/chamados/models.py:3144` `app/chamados/models.py:3281` `app/chamados/juizes.py:2449` |
| `PerguntaDisputa.chamado_destino` | `fio.reapontar_resolvedora`, inclusive para limpar o destino com `None`. `app/chamados/services/fio.py:1029` `app/chamados/services/fio.py:1088` | **Sim, pela coluna da pergunta.** Compara `chamado.colaborador_id` com `p.colaborador_id` antes de datar ou travar. Depois chama `resolvedora_valida` antes do `save`. A identidade no nascimento deriva `p.colaborador_id` da disputa. `app/chamados/services/fio.py:1026` `app/chamados/services/fio.py:1070` `app/chamados/models.py:3908` |
| `DisputaSupervisao.chamado` e `.colaborador` | `_abrir_ou_agregar_disputa`, no `create`. `app/chamados/services/disputa_emissao.py:601` | **Igualdade por construção.** O container vem de `ChamadoColaborador.abrir(colaborador=colaborador, ...)` e o `create` usa esse mesmo colaborador. A porta do chamado restringe a busca e o `get_or_create` a esse dono. `app/chamados/services/disputa_emissao.py:582` `app/chamados/services/disputa_emissao.py:602` `app/chamados/models.py:972` `app/chamados/models.py:995` `app/chamados/models.py:1037` |
| `DisputaSupervisao.chamado` e `.colaborador` | `criar_disputa_a_partir_de_chamados_orfaos`, no `create`. `app/chamados/services/disputa_emissao.py:1137` | **Igualdade por construção.** Abre ou busca o pai com o mesmo `colaborador` que grava na disputa. `app/chamados/services/disputa_emissao.py:1118` `app/chamados/services/disputa_emissao.py:1138` `app/chamados/models.py:972` `app/chamados/models.py:1037` |
| `DisputaSupervisao.chamado` e `.colaborador` | `criar_disputa_ancora_de_chamado`, no `create`. `app/chamados/services/disputa_emissao.py:1372` | **Igualdade por construção.** Toma o colaborador do chamado de limbo e usa esse dono tanto para abrir ou buscar o pai quanto para criar a disputa. `app/chamados/services/disputa_emissao.py:1335` `app/chamados/services/disputa_emissao.py:1353` `app/chamados/services/disputa_emissao.py:1373` |
| `PerguntaDisputa.chamado_destino` e `DisputaSupervisao.chamado` | `on_delete=SET_NULL` ao excluir o chamado. O comando `zerar_dados_operacionais` alcança os dois campos por `ChamadoColaborador.apagar_em_ensaio`. `app/chamados/models.py:1914` `app/chamados/models.py:3828` `app/ponto/management/commands/zerar_dados_operacionais.py:84` | A exclusão limpa os vínculos. A guarda do comando exige banco de ensaio. `app/chamados/models.py:583` |
| Os três campos, em restauração de acervo | `pg_restore` no restore da sombra e no restore de tenant. `bin/sombra.sh:257` `bin/sombra.sh:259` `scripts/restore_tenant.sh:8` | O restore carrega os valores do dump diretamente. `bin/sombra.sh:257` `scripts/restore_tenant.sh:8` |

O comando `reatar_beco_folga_ao_limbo` passa por P4 tanto na aplicação quanto na reversão. Também chamam P4 o reconciliador, a declaração de horário, o agrupamento de limbo, a migração de resolvedoras vivas e a troca de destino no fechamento de chamado. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:118` `app/chamados/services/limbo_folgas.py:245` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135` `app/chamados/reconciliador.py:1076` `app/chamados/reconciliador.py:1801` `app/chamados/reconciliador.py:1822` `app/chamados/services/declaracao_texto.py:398` `app/chamados/services/limbo_folgas.py:283` `app/chamados/services/fio.py:2533` `app/chamados/models.py:456`

Na cópia, a busca por `update`, gravação em lote e migrations de dados não encontrou outro ponto operacional que atribua os três campos. O lote de lavra grava seus próprios campos. A migration `0013` cria as FKs da disputa, a `0016` adiciona o destino anulável e a `0051` preenche **`PerguntaDisputa.colaborador_id`**, copiando o dono da disputa. `app/core/censo_escritas.py:63` `app/core/censo_escritas.py:720` `app/chamados/veredito_lavrado.py:250` `app/chamados/migrations/0013_disputasupervisao.py:26` `app/chamados/migrations/0016_s84_pergunta_chamado_destino.py:16` `app/chamados/migrations/0051_decisao_pergunta.py:22`

**Alcance do aval.** `PARE-P4-DESTINO-DE-OUTRO-COLAB` cobre a recusa explícita na entrada de P4 antes da trava, a comparação de dono em `resolvedora_valida` antes das saídas de conversa, sem dia ou fora do escopo DIA, e o contador de acervo. `_nascer` já tinha a guarda g1 contra o dono da disputa e passou a usar o mesmo helper na volta 15h. O reuso também consulta o juiz. `app/docs/PROMPTS.md:1993` `app/chamados/services/fio.py:1023` `app/chamados/juizes.py:2445` `app/chamados/services/fio.py:1349` `app/chamados/models.py:3141` `app/chamados/models.py:3281`

**Fora do aval.** Os três `create` da disputa, o `SET_NULL`, o restore e o ORM direto. `PerguntaDisputa.save()` confere a identidade pergunta–disputa na inserção, mas a guarda de destino fica em `_nascer` e P4. As fixtures demonstram os acessos diretos com `create` de pergunta cruzada, `update` do destino, `create` de disputa com container alheio e `update` do dono da disputa. `app/chamados/services/disputa_emissao.py:601` `app/chamados/services/disputa_emissao.py:1137` `app/chamados/services/disputa_emissao.py:1372` `app/chamados/models.py:1914` `app/chamados/models.py:3828` `bin/sombra.sh:259` `app/chamados/models.py:3856` `app/chamados/models.py:3903` `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:41` `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:69` `app/chamados/tests/test_e1_v15h.py:137` `app/chamados/tests/test_e1_fila_v2_2_integracao.py:134` `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:153`

## Contadores e vigias

| Forma | O que existe na cópia | Esperado |
|---|---|---|
| F1 | `fio.perguntas_com_destino_de_outro_colaborador()`, exibido como `DESTINO_DE_OUTRO_COLABORADOR dry` por `backfill_decisoes_pergunta`. Lê toda pergunta com destino, inclusive conversa, viva ou morta. A comparação do vigia é com **`PerguntaDisputa.colaborador_id`**. A F1 pedida usa **`DisputaSupervisao.colaborador_id`**. A igualdade entre essas colunas é conferida ao inserir a pergunta. `app/chamados/services/fio.py:1349` `app/chamados/management/commands/backfill_decisoes_pergunta.py:601` `app/chamados/models.py:3908` | **0**. `app/chamados/services/fio.py:1368` |
| F1, cobertura parcial | `I8b` de `auditar_invariantes_chamados`. Lê perguntas vivas com destino e dia preenchidos e consulta `resolvedora_valida`. Pode acusar dono cruzado pelo juiz. Também alcança recusa por turno e reparte os casos de competência exportada e de carimbo sem lastro. `app/chamados/management/commands/auditar_invariantes_chamados.py:873` `app/chamados/management/commands/auditar_invariantes_chamados.py:897` `app/chamados/management/commands/auditar_invariantes_chamados.py:942` `app/chamados/juizes.py:2449` | **0**. `app/chamados/management/commands/auditar_invariantes_chamados.py:942` |
| F2 | Nenhum contador dedicado localizado na cópia. O detalhe compara o dono da eleita com o do chamado exibido e descarta a eleita alheia. `app/chamados/services/acoes_chamado.py:346` | Esperado de um vigia dedicado **[nao verificado]**. |
| F3 | Nenhum contador dedicado localizado na cópia. O detalhe lista as perguntas vivas da eleita quando o chamado exibido é o container, inclusive quando a pergunta tem outro destino. `app/chamados/services/acoes_chamado.py:353` `app/chamados/services/acoes_chamado.py:360` | Esperado de um vigia dedicado **[nao verificado]**. |

## Sonda

**Aberta** é `fechada_em is None`, a propriedade `DisputaSupervisao.aberta` e o filtro da eleição. Para **F3**, a sonda exige container do dono, disputa eleita para esse container e `pergunta_viva(pergunta)`, os mesmos passos do detalhe. Por isso F3 tem o mesmo total em `abertas` e `todas`. A unidade é a pergunta em F1 e F3, e a disputa em F2. `app/chamados/models.py:1988` `app/chamados/services/fio.py:136` `app/chamados/services/acoes_chamado.py:346` `app/chamados/services/acoes_chamado.py:360` `app/chamados/juizes.py:911`

A sonda agrupa pela empresa do colaborador da disputa, inclui todas as empresas de `juliani` e imprime até cinco PKs por forma em cada linha. O Python verifica banco, schema e transação antes das consultas e falha se o juiz registrar erro interno. O envelope Bash tem gravações próprias de configuração e trilha. Sintaxe e agregação foram conferidas em memória. Execução no Django com banco, contagens e PKs reais **[nao verificado]**. `app/colaboradores/models.py:321` `app/core/observ.py:60` `app/chamados/juizes.py:1577` `bin/sonda_leitura.sh:126` `bin/sonda_leitura.sh:239` `bin/sonda_leitura.sh:248`

```python
import json
import logging
import sys
from collections import defaultdict

from django.db import connection, transaction
from django.db.models import F
from django_tenants.utils import schema_context

from chamados.juizes import pergunta_viva
from chamados.models import DisputaSupervisao, PerguntaDisputa
from chamados.services.fio import disputas_do_chamado_em_lote
from colaboradores.models import Empresa
from core.observ import engolidos


FORMAS = ("F1", "F2", "F3")


def registrar(placar, forma, pk, empresa_id, aberta):
    recortes = ("todas", "abertas") if aberta else ("todas",)
    for recorte in recortes:
        for chave_empresa in (None, empresa_id):
            item = placar[recorte, chave_empresa][forma]
            item["n"] += 1
            if len(item["pks"]) < 5:
                item["pks"].append(pk)


def medir(placar):
    # F1 compara com o dono da disputa. app/chamados/models.py:1901
    f1 = PerguntaDisputa.objects.filter(chamado_destino__isnull=False).exclude(
        chamado_destino__colaborador_id=F("disputa__colaborador_id"),
    )
    for pk, empresa_id, fechada_em in f1.order_by("pk").values_list(
        "pk", "disputa__colaborador__empresa_id", "disputa__fechada_em",
    ).iterator(chunk_size=500):
        registrar(placar, "F1", pk, empresa_id, fechada_em is None)

    # F2 usa o chamado da disputa. app/chamados/models.py:1914
    f2 = DisputaSupervisao.objects.filter(chamado__isnull=False).exclude(
        chamado__colaborador_id=F("colaborador_id"),
    ).select_related("colaborador")
    for disputa in f2.order_by("pk").iterator(chunk_size=500):
        registrar(placar, "F2", disputa.pk, disputa.colaborador.empresa_id, disputa.aberta)

    # F3 segue a eleição e a lista do detalhe. app/chamados/services/acoes_chamado.py:346
    f3 = f1.filter(
        disputa__fechada_em__isnull=True,
        disputa__chamado__isnull=False,
        disputa__chamado__colaborador_id=F("disputa__colaborador_id"),
    )
    containers = f3.order_by().values_list("disputa__chamado_id", flat=True).distinct()
    eleitas = disputas_do_chamado_em_lote(containers)
    perguntas = f3.select_related(
        "disputa__colaborador__empresa", "celula", "chamado_destino",
    ).prefetch_related("decisoes").order_by("pk")
    for pergunta in perguntas.iterator(chunk_size=500):
        disputa = pergunta.disputa
        eleita = eleitas.get(disputa.chamado_id)
        if eleita is not None and eleita.pk == disputa.pk and pergunta_viva(pergunta):
            registrar(placar, "F3", pergunta.pk, disputa.colaborador.empresa_id, disputa.aberta)


def main():
    placar = defaultdict(lambda: {forma: {"n": 0, "pks": []} for forma in FORMAS})
    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute(
                "SELECT current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise RuntimeError("A sonda exige banco sombra, schema juliani e READ ONLY")

        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        # O juiz pode registrar falhas internas. app/core/observ.py:73
        antes = engolidos()["total"]
        nivel = logging.root.manager.disable
        logging.disable(sys.maxsize)
        try:
            medir(placar)
        finally:
            logging.disable(nivel)
        falhas = engolidos()["total"] - antes
        if falhas:
            raise RuntimeError(f"A leitura registrou {falhas} falha(s) interna(s)")

    for recorte in ("abertas", "todas"):
        for empresa_id in (None, *empresas):
            linha = {
                "escopo": "frota" if empresa_id is None else "empresa",
                "empresa_id": empresa_id,
                "disputas": recorte,
                **placar[recorte, empresa_id],
            }
            print("J " + json.dumps(linha, sort_keys=True), flush=True)


main()
```

## 29/11 02:19 · sessao c3b6bccc7333 · E4D-CONTRATO-ROTA-B · construtor · origem=Code

O modal agora envia o mesmo par do detalhe. A rota recusa a falta de qualquer campo antes da trava e, sob a trava, confere o PK da disputa e a contagem de corrigíveis antes de reabrir ou recobrar. Zero anunciado continua válido para recobrar perguntas pendentes vivas. [chamados/views.py:1416](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416), [chamados/services/acoes_disputa.py:112](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:112), [chamados/views.py:1430](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430).

### Emissores da rota

A busca pelo nome da rota e pelo trecho `reabrir-disputa` em `templates/` e `static/js/` encontrou estes dois formulários vivos. [chamados/urls.py:20](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/urls.py:20), [detalhe_local.html:319](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:319), [modal_fio.html:405](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:405).

| Emissor | O que envia |
|---|---|
| [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:319) | POST com CSRF, `disputa_anunciada` igual ao PK exibido e `corrigiveis_anunciadas` igual a `n`, usado no rótulo e na confirmação. |
| [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:404) | POST HTMX com CSRF, `next_url`, `disputa_anunciada` igual ao PK do cabeçalho e `corrigiveis_anunciadas` igual a `n_apaga`, usado no rótulo e na confirmação. [Cabeçalho do modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:126). |

### RED-CERTO

| Cura | Teste e falha esperada | Mutante | [nao verificado]
|---|---|---|
| Modal envia o par do detalhe | O formulário do furo deve enviar o mesmo PK e a mesma contagem do detalhe. O POST deve registrar os dois atos esperados. No c8, a comparação dos campos falha. [Teste:115](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:115). | Remover um dos campos ocultos do [modal:408](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:408). | [nao verificado]
| Contagem mudou sob a trava | O modal anuncia uma corrigível. Uma segunda chega na intercalação. O POST deve avisar e registrar zero reaberturas. No c8, a primeira resposta reabre. [Teste:209](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:209). | Remover a comparação de contagem em [views.py:1430](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430). O lote recebe as duas respostas. | [nao verificado]
| Ambos ausentes são recusados | O POST vazio deve avisar, registrar zero reaberturas e deixar de chamar a recobrança. O POST reproduzido a partir da fixture do detalhe c2 também deve avisar, registrar zero reaberturas e preservar a resposta. No c8, o primeiro recobra e o segundo reabre. [Teste do POST vazio:227](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:227), [teste da fixture:167](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167). | Voltar a guarda de presença para XOR e só comparar a contagem quando ela estiver presente. Com os dois campos ausentes, a ação volta a alcançar a reabertura ou a recobrança. [views.py:1418](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1418), [views.py:1430](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430). | [nao verificado]

A sonda em memória reproduziu os ramos do c8, da cura e dos mutantes. Suíte Django, REDs e mutantes na suíte, e comportamento em produção **[nao verificado]**. A certificação cabe ao Code e ao opus. [Regra do construtor](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:385). [nao verificado]

## 29/11 02:18 · sessao a986c76c3a17 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

Na C7 c5, o `SILENCIO` usa o conjunto da compensação existente: `REABERTURA`, `DEVOLUCAO` e `RECUSA`. Se um desses atos estiver adiantado, o carimbo usa o maior instante e o PK põe o `SILENCIO` depois no empate. Quando a seleção fecha a disputa, `fechada_em` recebe o mesmo `agora` do carimbo. [Conjunto](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4509) [Instante](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4858) [Fecho](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2311)

| Cura | RED | Mutante e ponto de falha |
|---|---|---|
| [Usar `ATOS_QUE_COMPENSAM`](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4864) | [Recusa às 12:01, POST às 12:00](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:702) | Voltar o filtro a `d.ato == cls.REABERTURA`. Às 12:01, o leitor devolve `responder` onde o teste exige `('silencio_decidido', [])`. [Asserção](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:720) | [nao verificado]
| [Gravar `fechada_em` com o `agora` da seleção](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2311) | [RED da virada reforçado](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:635) | Restaurar `self.fechada_em = _tz.now()`. O fecho fica depois da virada e falha na igualdade com `ANTES_DA_VIRADA`. [Asserção](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:661) |

O ensaio em memória reproduziu as duas falhas na base e nos mutantes, e obteve os resultados esperados com a cura, inclusive nos cenários de reabertura adiantada e de trava posterior. Os REDs existentes de reabertura foram preservados. Execução ORM dos REDs, suíte, certificação pelo Code e verificação pelo Opus [nao verificado]. [REDs de reabertura](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:690) [Rito](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/docs/LEIS.md:147) [nao verificado]

**Quem escreve e quem lê**

- `recusar_pergunta` pede a `RECUSA` a `reabrir_para_correcao`, que fornece `ato_em` sob a trava e limpa a resposta e o carimbo. `DecisaoPergunta.registrar` aplica a compensação e insere a linha. [validacao.py:1020](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/validacao.py:1020) [disputa_emissao.py:1680](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/disputa_emissao.py:1680) [disputa_emissao.py:1696](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/disputa_emissao.py:1696) [models.py:4972](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:4972)
- `_guardas` chama `instante_do_silencio` sob a trava e entrega o resultado ao C6. No carimbo, `carimbar_identidade` atribui `materializada_em` antes de avaliar o callback. O callback copia esse valor para `SILENCIO.ato_em` e a porta grava ambos via `registrar`. [models.py:2206](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2206) [models.py:2260](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2260) [models.py:2285](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2285) [models.py:3703](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:3703)
- A tarefa ordena as linhas por `(ato_em, pk)` e corta pelo horizonte consultado. `_pela_decisao` lê a última linha e devolve `responder` para `RECUSA` ou `silencio_decidido` sem ações para `SILENCIO`. [tarefa_do_dia.py:388](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/tarefa_do_dia.py:388) [tarefa_do_dia.py:159](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/tarefa_do_dia.py:159)

**Fora desta volta**

- Migrations, inclusive a 0059, e arquivos da E4D. O diff ficou restrito ao model e ao teste da C7. [models.py](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2311) [Teste C7](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:702) [nao verificado]
- Filas do ver1 sobre horizonte compartilhado entre perguntas, relógio do carimbo no modo integral, reenvio antes da trava, texto do histórico, selo da seleção, rollback após a primeira escrita e tratamento de falhas herdado. [Horizonte](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2206) [Modo integral](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:3511) [Reenvio](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/models.py:2167) [Histórico](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/services/historico.py:99) [Selo](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_selo_resolucao_um_escritor.py:231) [Rollback](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/tests/test_c7_tela_admin_encerra.py:727) [Falhas](/home/ronald/wt-codex-c7-tela-admin-encerra-013925/app/chamados/juizes.py:1570)
- Incidência em produção e contenção real entre transações [nao verificado].

## 29/11 02:09 · sessao eb8c6dba5803 · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c8.** O Reabrir do detalhe atual confere o dono, o PK anunciado e a contagem sob a trava. O modal ainda exibe dados da eleita alheia e envia o Reabrir sem o par anunciado. Regularizar e os verbos por pergunta ainda têm caminhos que alcançam escrita em disputa de outro colaborador. `app/chamados/views.py:1413`, `app/chamados/views.py:1429`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/services/fio.py:335`, `app/chamados/services/fio.py:827`, `app/chamados/views.py:506`, `app/templates/chamados/partials/modal_fio.html:405`.

## 1. Vínculo cruzado e anúncio por caminho

| Caminho | Veredito |
|---|---|
| GET do detalhe | **SEM ACHADO** no caso do c7 em que o furo elege disputa alheia. O montador descarta a eleita antes de publicar o cabeçalho, as perguntas e o Reabrir. **BLOQUEIA** no sentido inverso do mesmo vínculo. No container do dono da disputa, a lista inclui a pergunta viva mesmo quando o destino pertence a outro colaborador. A evidência consulta as batidas do **dono do destino** e pode mostrá-las no cartão. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/acoes_chamado.py:360`, `app/chamados/services/acoes_chamado.py:373`, `app/chamados/services/acoes_chamado.py:391`, `app/templates/chamados/partials/_pergunta_card.html:38`. |
| Reabrir do detalhe atual | **SEM ACHADO** para troca do PK ou da contagem com os dois campos presentes. A borda recusa a eleita alheia e a porta relê dono e eleição sob a trava. A view compara a contagem antes de reabrir ou recobrar. Uma troca de perguntas que preserve PK e contagem passa pela conferência. `app/chamados/views.py:1413`, `app/chamados/views.py:1429`, `app/chamados/services/acoes_disputa.py:112`. |
| Modal GET e parciais HTMX do fio | **BLOQUEIA.** A lista principal do cartão fica sem a pergunta alheia, como atesta a fixture existente. O montador ainda atribui a eleita alheia a `disputa_obj` e carrega suas perguntas para o explicador. O HTML pode mostrar o número da disputa, a quantidade de corrigíveis e, na gaveta, o dia e o texto das perguntas. A própria recusa do Reabrir renderiza esse parcial. `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:159`, `app/chamados/services/fio.py:335`, `app/chamados/services/fio.py:363`, `app/chamados/services/fio.py:422`, `app/chamados/services/explicador.py:98`, `app/chamados/services/fio.py:585`, `app/chamados/views.py:1398`, `app/templates/chamados/partials/modal_fio.html:124`, `app/templates/chamados/partials/modal_fio.html:404`, `app/templates/chamados/partials/modal_fio.html:473`. |
| Reabrir do modal | **BLOQUEIA** para alvo e contagem entre tela e POST. O modal mostra a contagem e chama a mesma view do detalhe sem os campos do anúncio. A ação usa a eleita e o recorte do próprio POST. **SEM ACHADO** de reabertura alheia nessa view. O outro despacho, `processar_post_fio`, também recusa a alheia na releitura antes da escrita, embora possa consultar suas perguntas e informar a quantidade pendente antes da trava. `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/views.py:1414`, `app/chamados/views.py:1426`, `app/chamados/services/fio.py:795`, `app/chamados/services/acoes_disputa.py:114`, `app/chamados/services/acoes_disputa.py:125`. |
| Regularizar | **BLOQUEIA.** No detalhe, exigir o container barra a alheia eleita **por destino**, mas aceita uma disputa cujo próprio container está vinculado a outro dono. Há fixture desse vínculo direto. No modal, a porta autoriza pelo chamado exibido e entrega a eleita ao materializador, inclusive a alheia por destino. Se o C7 liberar, o materializador pode fechar essa disputa. Os dois formulários resolvem o alvo de novo no POST, sem compará-lo com o da tela. `app/chamados/views.py:476`, `app/chamados/tests/test_e1_fila_v2_2_integracao.py:126`, `app/chamados/services/fio.py:702`, `app/chamados/services/fio.py:800`, `app/chamados/services/fio.py:827`, `app/chamados/services/materializacao.py:2164`, `app/templates/chamados/detalhe_local.html:289`, `app/templates/chamados/partials/modal_fio.html:390`. |
| Validar / Rejeitar / Corrigir por pergunta | **BLOQUEIA** no detalhe para os três verbos e no fio para Rejeitar e Corrigir. Eles resolvem a disputa pela pergunta, aceitam a âncora cruzada e conferem âncora e abertura sob a trava, sem comparar o dono da disputa com o do cartão. Cumpridas as demais guardas, chegam ao carimbo, à recusa ou à gravação da resposta alheia. O parcial HTMX do detalhe relê a pergunta pelo PK e pode renderizar a resposta alheia mesmo quando o serviço devolve uma recusa de negócio. **SEM ACHADO** no Validar do fio e no Validar inline de `views_cobrar`, que conferem o dono na borda e na releitura. `app/chamados/views.py:498`, `app/chamados/views.py:516`, `app/chamados/views.py:534`, `app/chamados/views.py:402`, `app/chamados/services/fio.py:737`, `app/chamados/services/fio.py:753`, `app/chamados/services/fio.py:779`, `app/chamados/services/validacao.py:760`, `app/chamados/services/validacao.py:802`, `app/chamados/services/validacao.py:996`, `app/chamados/services/validacao.py:1016`, `app/chamados/services/acoes_disputa.py:430`, `app/chamados/services/acoes_disputa.py:449`, `app/chamados/views_cobrar.py:168`, `app/chamados/views_cobrar.py:218`. |

## 2. Campos ausentes, inválidos e fechamento no meio

| Entrada | Veredito |
|---|---|
| Ambos ausentes | **BLOQUEIA** como contrato do modal atual. **FILA** para a compatibilidade com o detalhe antigo. Ambos podem anunciar um número na tela e agir sobre a eleição do POST. A porta intersecta os IDs corrigíveis lidos antes e depois da trava. Se a interseção zerar após haver corrigíveis, avisa. Se já começou sem corrigíveis, pode recobrar as pendentes vivas. `app/templates/chamados/partials/modal_fio.html:404`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:9`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:21`, `app/chamados/views.py:1426`, `app/chamados/views.py:1439`, `app/chamados/services/acoes_disputa.py:121`. |
| Só um presente | **SEM ACHADO.** A presença é testada por `is None`. Com a eleição inicial válida, qualquer metade isolada recebe “formulário incompleto” antes da trava. `app/chamados/views.py:1413`, `app/chamados/views.py:1416`. |
| Ambos presentes, valor não numérico ou vazio | **SEM ACHADO.** A comparação é textual e exata. PK inválido cai no aviso de disputa mudada. Com PK correto, contagem inválida cai no aviso de quantidade mudada. Ambas as comparações ocorrem após a trava. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/services/acoes_disputa.py:116`, `app/chamados/views.py:1429`, `app/chamados/views.py:1434`. |
| Anunciada fecha no meio | **SEM ACHADO** no Reabrir com anúncio. Sem eleita válida na entrada do POST, retorna “Nenhuma disputa aberta” antes da trava. Se outra do mesmo dono já foi eleita, ou se a disputa sumiu da eleição entre o POST e a releitura, retorna “A disputa aberta mudou” sob a trava. O seletor só traz abertas. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:153`, `app/chamados/views.py:1413`, `app/chamados/services/acoes_disputa.py:112`. |
| Efeitos da recusa | **SEM ACHADO** de escrita de negócio no Reabrir recusado. Preserva respostas, atos de reabertura, prazo e followup da ação. O envelope emite um `WARNING` de recusa para `erro` ou `aviso`, inclusive sob a trava quando a recusa vem de dentro do `atomic`. No POST genérico do modal há outro efeito, a marcação de followups como lidos antes do despacho. `app/chamados/views.py:1398`, `app/chamados/views.py:1429`, `app/chamados/views.py:1459`, `app/core/respostas.py:74`, `app/core/recusa_critica.py:34`, `app/core/recusa_critica.py:85`, `app/chamados/views.py:885`, `app/chamados/views.py:959`, `app/chamados/services/nota.py:126`. |

## 3. Guarda de dono e juiz

- **SEM ACHADO de segundo juiz para a eleita ou para as corrigíveis.** O c8 repete a mesma igualdade de `colaborador_id` do Validar inline, em pontos novos. É a mesma regra escrita em separado. A eleição continua no juiz registrado, com chamada unitária delegando ao lote. A guarda descarta ou recusa a eleita alheia sem procurar substituta. O nascimento e o reapontamento já têm uma guarda própria de vínculo, que também compara os IDs. `app/chamados/views_cobrar.py:166`, `app/chamados/views_cobrar.py:223`, `app/chamados/services/acoes_chamado.py:347`, `app/chamados/services/acoes_disputa.py:114`, `app/docs/JUIZES.md:43`, `app/chamados/services/fio.py:133`, `app/chamados/services/fio.py:1930`, `app/chamados/juizes.py:1855`.
- **FILA — derivação paralela no fio.** A carga das perguntas escolhe a primeira aberta própria por container em uma consulta sem desempate explícito por PK. O cabeçalho usa a eleição em lote, com `-pk`. A lista, o cabeçalho e `todas_respondidas` podem falar de disputas diferentes. O fallback da eleita por destino também aceita pergunta morta. A consulta filtra disputa aberta e ordena pela PK da pergunta, sem consultar sua vida. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:153`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:265`, `app/chamados/services/fio.py:349`, `app/chamados/services/fio.py:478`.

## 4. REDs e mutantes

**SEM ACHADO de RED vazio nas asserções centrais.** A tabela indica a falha esperada pela leitura dos testes. A compilação dos quatro Python do delta e as sondas em memória dos ramos de POST passaram. Execução dos REDs e mutantes na suíte Django **[nao verificado]**. [nao verificado]

| RED | Mutante de 1–3 linhas e asserção atingida |
|---|---|
| GET cruzado | Remover as duas linhas da guarda expõe a pergunta e o Reabrir. `app/chamados/services/acoes_chamado.py:347`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:132`. |
| POST cruzado antes da trava | Trocar a condição por `if not d:` derruba `trava.assert_not_called()`, mesmo com a recusa posterior. `app/chamados/views.py:1414`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:141`. |
| Dono trocado sob trava | Remover a guarda de `fresca.colaborador_id` deixa passar o mesmo PK com novo dono e perde a recusa esperada. `app/chamados/services/acoes_disputa.py:114`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:151`. |
| Eleita trocada com contagem igual | Reduzir a condição a `if mudou:` aceita a nova eleita, que coincide com a primeira eleição do POST. Cai a asserção de zero reaberturas. `app/chamados/services/acoes_disputa.py:116`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:162`. |
| Uma corrigível a mais | Remover as três linhas da comparação de `n` leva o lote à escrita e derruba a asserção de zero reaberturas. `app/chamados/views.py:1434`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:174`. |
| Queda a zero | O mesmo mutante chega a `recobrar_questionario` e derruba `assert_not_called()`. `app/chamados/views.py:1434`, `app/chamados/views.py:1447`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:186`. |
| Anúncio incompleto | Remover as duas linhas da guarda permite reabrir com só o PK. Caem as asserções de zero atos e da mensagem. `app/chamados/views.py:1418`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:200`. |
| Furo sem vivas ancoradas | Tirar `eh_container and` derruba `assertFalse(todas_validadas)`. Trocar o `elif` por `else` derruba a ausência do aviso no furo. `app/chamados/services/acoes_chamado.py:404`, `app/templates/chamados/detalhe_local.html:309`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:205`. |
| Empate estável, RED alterado | Fixar o hidden da contagem em `0` mantém o rótulo correto e derruba a asserção dos dois atos. `app/templates/chamados/detalhe_local.html:325`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:84`. |

**FILA — mutante sobrevivente pela leitura.** Trocar o XOR por `if disputa_anunciada is not None and corrigiveis_anunciadas is None:` conserva o único caso incompleto testado e deixa passar o inverso quando a contagem coincide. Fechamento sob trava tem RED anterior sem anúncio. O teste c2 confere o HTML do GET, e o teste do modal confere o rótulo. Ambos deixam o POST sem campos fora dessa cobertura. `app/chamados/views.py:1416`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:129`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:200`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:66`.

## 5. Quem escreve e quem lê

| Campo | Escritor, leitor e significado |
|---|---|
| `disputa_anunciada` e `corrigiveis_anunciadas` | **SEM ACHADO de duplo significado.** O detalhe escreve o PK da eleita e a contagem integral de corrigíveis da disputa, a mesma do rótulo e da confirmação. O filtro lê `disputa_obj`; a view lê os dois campos; a porta confere o PK e a view confere a contagem. A contagem abrange a disputa inteira, inclusive quando o furo lista só suas próprias âncoras. O modal usa o mesmo contador por PK para exibição. `app/templates/chamados/detalhe_local.html:323`, `app/chamados/templatetags/chamados_tags.py:242`, `app/chamados/templatetags/chamados_tags.py:246`, `app/chamados/views.py:1416`, `app/chamados/views.py:1434`, `app/chamados/services/acoes_disputa.py:117`, `app/chamados/services/acoes_chamado.py:360`. |
| `disputa_obj` | **FILA — significados distintos.** O detalhe atribui em memória a aberta eleita do mesmo dono ou `None`. O fio atribui a aberta eleita, inclusive alheia, ou a histórica de fallback. Leem o atributo o detalhe, os filtros, o modal, as cores no fio e o cartão de atendimento. O pedido de correção do colaborador reconfere o dono pelo PK na sua porta. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/fio.py:352`, `app/chamados/services/fio.py:363`, `app/templates/chamados/detalhe_local.html:316`, `app/chamados/templatetags/chamados_tags.py:242`, `app/templates/chamados/partials/modal_fio.html:124`, `app/templates/chamados/fio_colaborador.html:164`, `app/templates/chamados/partials/_card_atendimento.html:200`, `app/chamados/views.py:1331`. |
| `perguntas_disputa` | **FILA — universos distintos.** O contexto do detalhe publica as vivas da eleita, com filtro de âncora no furo. O detalhe itera a lista e a usa para mostrar Reabrir. O fio escreve `chamado.perguntas_disputa` agrupando por âncora perguntas da sua própria carga, com vivas de fechadas na tela de gestão. Leem o atributo o modal, o atendimento e a proposta. A API publica uma chave homônima própria. `app/chamados/services/acoes_chamado.py:360`, `app/chamados/services/acoes_chamado.py:424`, `app/templates/chamados/detalhe_local.html:282`, `app/templates/chamados/detalhe_local.html:316`, `app/chamados/services/fio.py:306`, `app/chamados/services/fio.py:349`, `app/templates/chamados/partials/modal_fio.html:158`, `app/templates/chamados/partials/_card_atendimento.html:73`, `app/chamados/services/proposta_no_fio.py:75`, `app/api/views.py:1148`. |
| `todas_validadas` | **FILA — o nome promete mais que a condição.** O detalhe escreve `True` para container com perguntas e zero vivas. Competência trancada também retira da lista uma pergunta. Os dois templates do detalhe usam a flag para oferecer Regularizar. O fechamento exige também zero respostas sem veredito. O template histórico ainda exibe o aviso indevido no furo. `app/chamados/services/acoes_chamado.py:404`, `app/chamados/services/acoes_chamado.py:425`, `app/chamados/juizes.py:1503`, `app/templates/chamados/detalhe_local.html:289`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:314`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:334`, `app/chamados/models.py:2038`. |

## 6. Classes restantes

- **SEM ACHADO — segundo escritor persistente no delta.** Reabrir delega ao escritor do lote. Recobrar delega à porta de SLA e à nota. Regularizar usa o materializador e a porta `fechar()`. **FILA — derivação paralela.** O modal tem rito próprio de Regularizar e usa `todas_respondidas` do cartão, com lista vazia valendo `True`. A recobrança também usa dois universos para pendentes, vivas na mensagem da view e todas as sem resposta na nota e auditoria do serviço. `app/chamados/services/disputa_emissao.py:1699`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1838`, `app/chamados/services/materializacao.py:2181`, `app/chamados/services/fio.py:478`, `app/chamados/services/fio.py:800`, `app/chamados/views.py:1445`.
- **SEM ACHADO de inversão nova na trava do Reabrir.** Dentro do `atomic`, a ordem é **Colaborador → Disputa → Chamados**, com os chamados por PK. A escrita de pergunta vem depois, pelo lote. A recobrança reutiliza as travas de dono e chamado. **FILA** para o push síncrono e o render da recobrança dentro da transação, para o `ch.colaborador_id` da instância anterior à trava na comparação com a disputa relida, e para o Regularizar, que elege fora das travas do materializador e segue com aquele alvo. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/models.py:2969`, `app/chamados/models.py:2979`, `app/chamados/models.py:2991`, `app/chamados/models.py:610`, `app/chamados/services/disputa_emissao.py:1680`, `app/chamados/services/disputa_emissao.py:1851`, `app/chamados/views.py:1449`, `app/chamados/views.py:479`, `app/chamados/services/materializacao.py:2297`.
- **SEM ACHADO — relógio do ato de reabertura e dos REDs novos.** O escritor toma `now()` depois da trava, e a fixture congela instante e fuso. A intercalação roda na primeira chamada à trava real e simula a mudança. Concorrência entre conexões **[nao verificado]**. **FILA — relógio de exibição.** O cartão HTMX lê o dia civil após o ato, e os renderizadores do detalhe e do modal deixam o juiz resolver a data sob demanda. `app/chamados/services/disputa_emissao.py:1680`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:25`, `app/chamados/tests/_fixture_rota_b.py:17`, `app/chamados/tests/_fixture_rota_b.py:51`, `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:37`, `app/chamados/views.py:408`, `app/chamados/views.py:937`, `app/chamados/services/acoes_chamado.py:428`, `app/chamados/juizes.py:2110`.
- **FILA — `except` e fallback.** A classificação pode suprimir alerta e frase, o explicador pode sumir, e o Reabrir pode responder que notificou após engolir erro de push. A recobrança também promete reenvio sem ler o resultado do serviço. A falta dos dois campos é o fallback que mantém aberto o bloqueio do modal. `app/chamados/templatetags/chamados_tags.py:197`, `app/chamados/services/fio.py:438`, `app/chamados/views.py:1475`, `app/chamados/views.py:1480`, `app/chamados/services/disputa_emissao.py:1850`, `app/chamados/views.py:1449`, `app/chamados/views.py:1426`.
- **FILA — selo e verificação.** O rito exige `LEI-AKITA` no corpo do commit e evidência do RED. Conferi os pontos do patch na cópia de leitura. Identidade Git do delta, linha do selo, suíte Django, render em navegador, troca real de workers e ocorrência ou volume em produção **[nao verificado]**. `CLAUDE.md:28`, `CLAUDE.md:62`, `CLAUDE.md:380`. [nao verificado]

## 29/11 02:03 · sessao 50b59f59c15f · E4D-CONTRATO-ROTA-B · construtor · origem=Code

O c8 aplica a guarda de vínculo do Validar inline ao GET e ao POST de Reabrir. O detalhe oculta as perguntas e o botão quando a eleita pertence a outro colaborador. O POST recusa com “Nenhuma disputa aberta neste chamado.” e confere o vínculo novamente sob a trava. [Precedente](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views_cobrar.py:166) [GET](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346) [POST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1413) [Releitura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:112)

Segui o precedente F5 da reabertura entre o POST e a trava. A porta compara a eleita e a contagem relidas sob a trava com o anúncio do detalhe. Cada divergência tem sua mensagem e interrompe o ato antes de reabrir ou recobrar. Quando **ambos os campos estão ausentes**, o detalhe antigo e o modal seguem pelo recorte do próprio POST, com a guarda de vínculo. Um campo isolado é recusado. A recobrança passa pela mesma trava. [Precedente F5](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_f5_v5_guarda_sob_trava.py:66) [POST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416) [Detalhe c2](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:9) [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:405)

| Item | Cura | Teste | Mutante e motivo do RED | [nao verificado]
|---|---|---|---|
| A · GET cruzado | Zera a disputa alheia no contexto. [Montador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:347) | [Oculta pergunta e Reabrir](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:132) | Apagar as duas linhas da guarda faz o cartão alheio aparecer. |
| A · POST cruzado | Recusa antes da trava. [View](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1414) | [Recusa com zero atos e sem entrar na trava](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:141) | Trocar a condição por `if not d:` faz o POST chegar à porta sob trava. |
| A · Dono muda sob trava | Compara o dono da disputa relida. [Porta](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:113) | [Troca de dono com o mesmo PK e zero atos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:151) | Apagar a guarda da disputa fresca deixa a resposta seguir para reabertura. |
| B · Eleita muda entre GET e POST | Compara o PK relido com o anunciado. [Porta](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:116) | [Nova eleita, mesma contagem, zero atos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:162) | Trocar a condição por `if mudou:` deixa reabrir a nova eleita. |
| B · Contagem muda | Compara a contagem sob trava antes de qualquer ato. [View](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/chamados/views.py:1433) | [Uma a mais sob trava](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:174) · [Queda a zero](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:186) | Apagar o `if` da contagem e seu retorno faz o primeiro caso reabrir e o segundo recobrar. |
| B · Contrato do formulário | Publica o par e recusa envio incompleto. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:322) [View](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416) | [Empate estável envia os dois campos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:84) · [Envio incompleto](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:200) | Fixar o valor da contagem em `0` derruba o POST estável. Apagar a guarda de envio incompleto permite gravar com só o PK. |
| D · `todas_validadas` | Cobertura da regra existente no arquivo de testes da obra. [Regra](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:404) | [Furo sem viva ancorada e com irmã viva no container](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:205) | Tirar `eh_container and` publica `True` no furo. Trocar o `elif` do template por `else` também faz o teste acusar o aviso indevido. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:309) | [nao verificado]

**Quem escreve e quem lê**

- O template do detalhe escreve `disputa_anunciada` a partir de `chamado.disputa_obj.pk` e `corrigiveis_anunciadas` a partir do mesmo `n` do rótulo e da confirmação. A view lê os dois valores e passa o PK à porta compartilhada. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:322) [Leitura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1416) [Conferência](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1430)
- Os montadores do detalhe e do fio atribuem `disputa_obj` em memória. Leem o atributo o formulário e os filtros de contagem, o modal, o fio do colaborador e o cartão de atendimento. [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:349) [Fio](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:363) [Filtros](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:242) [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:363) [Fio do colaborador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/fio_colaborador.html:164) [Atendimento](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/_card_atendimento.html:200)

**Fora da entrega.** Juiz do fio, arquivos do C7 em voo, demais filas do ver1, detalhe histórico e formulário do modal. A entrega ficou nos cinco arquivos de código e teste citados, dentro de `app/`, conforme o rito do construtor. [Juiz](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:120) [Escopo](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:394) [nao verificado]

**Verificação.** `git diff --check`, compilação em memória e conferência estática do formulário passaram. As sondas com objetos simulados reproduziram os desvios do pai e dos mutantes de GET e POST. Suíte Django, REDs e mutantes na suíte, renderização real, troca de workers e produção **[nao verificado]**. A certificação fica com o Code e o veredito com o opus. [Configuração da suíte](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/config/settings/ci.py:6) [Rito](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:386) [nao verificado]

## 29/11 01:57 · sessao 2e138083982a · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · verificador · origem=Code

**BLOQUEIA a certificação da c11p.** O BLOQUEIA 1 do Opus está curado na origem para a 09, na projeção do mesmo mensal. A regra geral ainda permite que uma competência já classificada perca rubrica ao entrar na guarda. A única linha ativa na cópia é 09/2026. O DIFF de frota da 09 exigido pelo aval e a comparação executada contra `6b0c2d19` estão [nao verificado]. `app/folha/export.py:385,388,1123` · `app/ponto/services/fechamento.py:37` · `feriado_comp09_guarda_2811_1940.txt:1` (anexo).

### 1. 09 guardada por caminho

| Caminho | Veredito |
|---|---|
| TXT e homologação | **SEM ACHADO.** A montagem e a homologação passam a mesma decisão à projeção central. Na 09 ela retorna `False`. O 59-A suprime a parcela feriado no 12x36 sem cláusula e preserva a HE100 comum, calculada como `HE100 − HE100 feriado`. Isso recupera o comportamento da base descrito no anexo para o mesmo mensal e o mesmo cadastro. A geração HTTP injeta a leitura guardada. Validação em PDF e regeração passam pela montagem comum. O download histórico serve o conteúdo registrado. `app/folha/export.py:388,437,810,824,885,1077,1105,1123` · `app/folha/views.py:215,276,575,588` · `app/folha/validacao_pdf.py:65` · `app/folha/management/commands/regerar_txt_dominio.py:90` |
| `feriado_emitivel` | **SEM ACHADO.** Na 09 guardada é `False`, então a rubrica mensal deixa de dispensar `cadastro_zero`. O RED confirma `fora/cadastro_zero` com duas batidas e previsto zero. `app/folha/export.py:885,1003,1017` · `app/ponto/tests/test_feriado_um_juiz.py:702,713,724` |
| Cartão, PDF do espelho e tela do espelho | **SEM ACHADO na projeção da folha.** O total da rubrica feriado e a soma das extras emitidas seguem o 59-A. `total_extras_100` mostra a HE100 bruta do mensal. **FILA:** se faltar resposta mensal, `folha_manda` pode usar `DiaPago`, somar a HE100 feriado bruta em `total_extras_100_feriado` e rotular a fonte como `lavratura`. Se também faltar lavratura, conserva o resumo de apuração. Incidência na 09 [nao verificado]. `app/relatorios/cartao_pela_celula.py:71,90,94,143,180,325,344` · `app/relatorios/pdf_espelho.py:628` · `app/ponto/services/espelho.py:1328` |
| Telas e demais leitores do mensal | **SEM ACHADO no seletor.** Prévia, raio X e PDF de retidos chamam `classificar_export` sobre o gravado. Painel de ponto, aprovação individual, detalhe do ranking, foto E4B e scores passam pela leitura que devolve o gravado sob guarda. O ranking agregado lê a parcela bruta diretamente. Há uma diferença de universo: o leitor do fechamento filtra colaboradores antes de buscar a foto, e o export direto parte das linhas mensais. Paridade de linhas e valores na frota [nao verificado]. `app/folha/views.py:357,616,885` · `app/folha/export.py:877` · `app/ponto/views.py:1021,1508` · `app/ponto/services/fechamento.py:501,616,659,1902` · `app/folha/services/ranking_he.py:150,206,228` · `app/chamados/services/foto_e4b.py:289,328` · `app/inteligencia/management/commands/calcular_scores.py:91` |
| Pauta, retrato e medidores | **FILA.** A pauta compara o gravado com a leitura que, sob guarda, devolve os mesmos campos do gravado. O rótulo `devido` pode produzir `sem_movimento` sem medir a diferença contra uma apuração de hoje. `retratar_exportada` devolve veto antes de alterar `DiaPago` quando a guarda já está efetiva. `diff_calculador` declara “sem DIFF diário”, e as duas leituras do `diff_frota` ficam presas à foto guardada. A Q1 compara TXT vigente com TXT remontado a partir do gravado. O zero dessa comparação na frota está [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130,135,139` · `app/ponto/services/fechamento.py:668,1889` · `app/ponto/portas/regen_exportada.py:77` · `app/ponto/services/dia_pago.py:485` · `app/ponto/management/commands/diff_calculador.py:98,108` · `app/ponto/services/diff_frota.py:84,87` · `app/folha/services/vigia_txt.py:207,231,244` |

Nos caminhos de **projeção** rastreados, nenhum manda a 09 guardada pelo ramo mensal classificado. Os leitores de horas brutas e de lavratura da tabela podem mostrar um valor diferente da rubrica do TXT. `app/folha/export.py:388,437,1123` · `app/folha/services/ranking_he.py:150,228` · `app/relatorios/cartao_pela_celula.py:94,180`.

### 2. Guarda em competência a partir de 11/2026

**BLOQUEIA como regra geral.** A guarda preserva os campos, mas a emissão pode mudar com a inclusão da linha na guarda. O próprio RED usa o mesmo colaborador e o mesmo mensal na 11: sem guarda, emite `0200=2000` e `0201=200`. Com guarda sintética, emite só `0201=200`. Assim, uma parcela válida de uma fatia anterior pode desaparecer se a competência termina em 12x36 sem cláusula. `app/folha/tests/test_export_59a.py:103,112,130` · `app/ponto/tests/test_feriado_um_juiz.py:667,689` · `app/folha/export.py:341,359,395,437,1123`.

**Os campos existem.** O ramo histórico lê `horas_extras_100` e `horas_extras_100_feriado`, presentes também no mensal novo. Para decidir a supressão, ele volta ao vínculo e à régua CCT do fim da janela. O booleano `feriado_classificado` é local ao cálculo. Congelar a linha, portanto, preserva os números gravados e ainda permite reinterpretá-los na emissão. `app/ponto/models.py:417` · `app/ponto/services/fechamento.py:611,1073,1074` · `app/folha/export.py:359,370,380,437`.

### 3. `restaurar_fechamento` e contagem

**SEM ACHADO no contrato.** O default continua sendo lista: vazia sem campos, sob veto ou sem linha atualizada, e ordenada quando há atualização, incluindo `derivado_em` quando acrescentado pela porta. Chamadores com default: `app/ponto/management/commands/aplicar_09_corte_b.py:249,296` · `app/ponto/management/commands/diff_reclassificar_partido.py:285` · `app/ponto/management/commands/desvio_o68b.py:197`. Os testes também chamam o default. `app/ponto/services/fechamento.py:1480,1498,1504,1517,1524` · `app/ponto/tests/test_feriado_guarda_c11n.py:198` · `app/ponto/tests/test_o48p6_projecao_carimbada.py:169`.

**SEM ACHADO na contagem e nos motivos.** `aplicar_09_he_intra` pede a tupla, soma um colaborador por retorno com campos e imprime cada recusa. A soma final é rotulada como deltas **medidos** e inclui os vetados. O ensaio simulado confirma 0 restaurações na 09 e 1 na 10. **FILA na admissão:** esse comando aceita entrar em `--aplicar` na 09 e pode terminar com `APLICADO: 0`. A recusa monetária vem da porta de restauração. `app/ponto/management/commands/aplicar_09_he_intra.py:147,157,191` · `app/ponto/services/fechamento.py:1507` · `app/ponto/tests/test_feriado_um_juiz.py:38,54,60`.

### 4. REDs e mutantes

**SEM ACHADO nos cinco mutantes anunciados.** Rodei os cinco em memória. Todos tiveram controle verde e morreram por asserção. As 41 verificações estruturais passaram. `app/ponto/tests/feriado_um_juiz_mutantes.py:92,204,633,657,808,844`.

| Mutação de 1–3 linhas | Asserção que mordeu |
|---|---|
| Repor as três linhas da c11o em `_feriado_no_mensal` | O selo de 59-A e o RED de TXT recebem `0200=2000` na 09. O RED também recebe a rubrica na 11 guardada. O RED de `cadastro_zero` muda de `fora` para `entra`. `app/ponto/tests/feriado_um_juiz_mutantes.py:92` · `app/folha/tests/test_export_59a.py:92,132` · `app/ponto/tests/test_feriado_um_juiz.py:713` |
| Trocar o `elif` da leitura guardada por `elif False:` | O RED das 7,25 h pega a entrada indevida em `apurar_por_fatia`. `app/ponto/tests/feriado_um_juiz_mutantes.py:204` · `app/ponto/tests/test_feriado_um_juiz.py:84,89` |
| Trocar `if escritos:` por `if True:` | O comando conta 3 em cada mês simulado, frente a 0 e 1 esperados. `app/ponto/tests/feriado_um_juiz_mutantes.py:207` · `app/ponto/tests/test_feriado_um_juiz.py:38,56` |
| Remover as duas linhas do veto da restauração | A 09 simula 2 atualizações, frente a 0 esperadas. `app/ponto/tests/feriado_um_juiz_mutantes.py:210` · `app/ponto/tests/test_feriado_um_juiz.py:39,56` |
| Trocar `'linha_da_guarda'` por `None` | Os dois motivos impressos na 09 ficam incorretos. `app/ponto/tests/feriado_um_juiz_mutantes.py:213` · `app/ponto/tests/test_feriado_um_juiz.py:57` |

**FILA na costura de homologação.** Forcei `feriado_no_mensal=True` dentro de `_codigos_nao_homologados` e o RED caiu na asserção de homologação. Forcei o mesmo argumento só no chamador real, `classificar_export`, e os três testes associados ao mutante ficaram verdes. Também retirei só a consulta à guarda do seletor: apenas a **11 sintética** ficou vermelha, pois a data já manda a 09 ao histórico. A ordem do RED no histórico do commit e o `RED=` da LEI-AKITA estão [nao verificado]. `app/folha/export.py:1077,1105,1126` · `app/folha/tests/test_export_59a.py:91,132,133` · `app/ponto/tests/test_feriado_um_juiz.py:713,731` · `CLAUDE.md:28`.

### 5. Quem escreve e quem lê

| Nome | Escritores, leitores e significado |
|---|---|
| `feriado_classificado` | **SEM ACHADO como estado persistido.** Fechamento e medidor atribuem o booleano pelo corte. O fechamento o usa na composição e o passa a `rubricas_por_dia`, que o usa para alimentar `do_dia`. A partição de folga também compara a competência com o corte. Todos esses usos selecionam regras de **apuração**. `app/ponto/services/fechamento.py:611,1100,1360` · `app/ponto/management/commands/diff_calculador.py:123,420` · `app/ponto/calculador/alimentacao.py:466,527,589,592` · `app/ponto/calculador/regras.py:405,790,878` |
| `horas_extras_100_feriado` | **FILA de semântica na apresentação.** No mensal, o recálculo grava a parcela da HE100 originada em feriado, incluindo a promoção de folga. A restauração pode repor o campo fora da guarda. Na diária, `lavrar` agrega os períodos e promoções, ou recebe as rubricas do calculador na versão oráculo. TXT e homologação projetam a rubrica. Classificação usa o bruto para a dispensa de `cadastro_zero`. Ranking, pauta, foto, simulador e medidor podem ler o bruto. No cartão a mesma chave de resumo pode conter a rubrica emitida ou a parcela bruta da lavratura. `app/ponto/services/fechamento.py:1074,1087,1245,1269,1518` · `app/ponto/services/dia_pago.py:207,267,354,395` · `app/folha/export.py:437,1003` · `app/folha/services/ranking_he.py:150,228` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/chamados/services/foto_e4b.py:289,328` · `app/folha/management/commands/simular_folha.py:60,130` · `app/ponto/management/commands/diff_calculador.py:109` · `app/relatorios/cartao_pela_celula.py:95,180` |
| `_feriado_no_mensal` | **SEM ACHADO de seletor duplicado.** A decisão nasce em `export.py:1123`. Leitores diretos: adaptador de eventos, montagem do TXT e `classificar_export`. Homologação e cartão chegam pelo adaptador. O booleano seleciona a **projeção de emissão**. `app/folha/export.py:388,392,810,885,1077,1105,1123` · `app/relatorios/cartao_pela_celula.py:90` |

### 6. Classes

| Classe | Veredito |
|---|---|
| 2º juiz | **FILA.** K6 decide entrega vigente. A guarda efetiva combina linha e K6. Restauração e admissões de comandos vetam pela linha sozinha. As duas respostas divergem para empresa sem TXT vigente em mês listado. `app/folha/export.py:649` · `app/ponto/services/fechamento.py:1507,1667,1688` · `app/ponto/management/commands/aplicar_09_corte_b.py:187` |
| 2º escritor | **SEM ACHADO novo.** A composição mensal continua na porta do fechamento, a restauração repõe snapshot e a lavra diária usa a mesma porta para motor e oráculo. O retrato é a operação preexistente de grade e ajuste, com veto quando a guarda está efetiva. `app/ponto/services/fechamento.py:1245,1261,1300,1344,1518` · `app/ponto/services/dia_pago.py:485,514,539,567` |
| Relógio fora da borda / teste com relógio solto | **SEM ACHADO no recorte novo.** A decisão usa competência explícita. O RED do comando fixa o relógio do nome do arquivo e do update. O RED da leitura injeta instante fixo na fixture. `app/folha/export.py:1123` · `app/ponto/tests/test_feriado_um_juiz.py:29,50,51,68,70` |
| Derivação paralela / fallback | **FILA.** Com mensal, cartão e export compartilham a projeção. Sem resposta mensal, o cartão pode usar a lavratura bruta ou manter o resumo do motor. A coleta O140 roda a apuração para obter furos e preserva o mensal devolvido pela guarda. `app/relatorios/cartao_pela_celula.py:90,143,180,344` · `app/ponto/services/fechamento.py:668,674,859,1005,1011` |
| Selo ou RED sem mordida | **FILA.** A costura real da homologação sobreviveu ao mutante isolado. Os vetos de `--aplicar` e `HASNER_SOMBRA` têm teste c11n, mas estão fora dos cinco mutantes c11p. `app/folha/export.py:1077` · `app/ponto/tests/test_feriado_guarda_c11n.py:165,179` · `app/ponto/tests/feriado_um_juiz_mutantes.py:92,204` |
| Ordem de trava | **FILA.** `ordem_travas` entra na trilha e no retorno opt-in. O botão de recálculo usa o default e responde sucesso com a contagem, sem informar a recusa. O retrato consulta a guarda antes da transação de escrita e não reconfirma sob a trava de Empresa, deixando uma janela entre a consulta e a escrita se a entrega mudar. `app/ponto/services/fechamento.py:977,982,985,1423,1430` · `app/ponto/views.py:1280` · `app/ponto/services/dia_pago.py:485,567` |
| Campo com dois significados | **FILA.** `total_extras_100_feriado` no cartão pode ser rubrica emitida ou soma bruta. `feriado_emitivel` é a condição de dispensa de `cadastro_zero` no ramo classificado e pode ser falso mesmo quando o histórico emite feriado. `app/relatorios/cartao_pela_celula.py:95,180` · `app/folha/export.py:437,1003` |
| `except` que engole erro | **FILA preexistente.** `aplicar_09_he_intra` reduz falhas de medição a um contador e segue. Falha de gravação da reversão depois do apply vira mensagem, sem alterar o resultado do comando. `app/ponto/management/commands/aplicar_09_he_intra.py:104,121,157,182,188` |
| Escrita na 09 | **SEM ACHADO de escrita monetária nova na 09 já guardada.** Recálculo, restauração e retrato têm veto. “Zero escrita na 09” seria mais amplo: O140 escreve `furo_apurado` e `lavrado_em`, e gerar TXT pode carimbar aprovação. No comparativo do `aplicar_09_corte_b`, segue **FILA**: o JSON traz deltas e vetos, sem um estado explícito de validade do comparativo. Execução em produção [nao verificado]. `app/ponto/services/fechamento.py:722,977,1507` · `app/ponto/services/dia_pago.py:485,704` · `app/folha/views.py:256,260` · `app/ponto/management/commands/aplicar_09_corte_b.py:234,376` |

## 29/11 01:56 · sessao d3698349ae7a · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · leitura · origem=Code

`T` chama `montar_linhas_export`, a mesma função chamada por `regerar_txt_dominio` e pela tela `gerar_dominio_txt`. A sonda segue a entrada da tela, que passa os objetos do fechamento em modo de leitura e o veredito de `classificar_export`. O regerador usa a entrada padrão do montador, que consulta o gravado. Na 09 guardada, o recálculo em modo de leitura também devolve os fechamentos gravados das empresas abrangidas pela guarda. `app/folha/export.py:783`, `app/folha/export.py:804`, `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/folha/views.py:215`, `app/folha/views.py:273`, `app/ponto/services/fechamento.py:659`

`V` usa `competencia_entregue(..., registro=True)`, a mesma seleção do comparador de produção. `H` imprime o catálogo e o veredito por colaborador que alimentou a montagem. `feriado_emitivel` é uma condição interna desse classificador. Na cópia, a vigência a partir de 11/2026 faz `feriado_no_mensal` ser falso na 09, o que torna `feriado_emitivel` falso onde a condição é avaliada. `app/folha/export.py:681`, `app/folha/export.py:747`, `app/folha/export.py:807`, `app/folha/export.py:883`, `app/folha/export.py:1003`, `app/folha/export.py:1077`, `app/folha/export.py:385`, `app/folha/export.py:1123`

Fixei o mesmo relógio nos dois lados em `2026-11-29 12:00 -03:00`, horário local usado no teste da 09 guardada. A execução na sombra, a compatibilidade com a árvore pai e os resultados da frota ficam [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:63`, `app/config/settings/base.py:94`, `app/requirements.txt:43`

### `sonda_txt.py`

```python
import json
import logging
import sys

from django.db import connection, transaction
from django_tenants.utils import schema_context
from freezegun import freeze_time

from colaboradores.models import Empresa
from folha.export import (
    _feriado_no_mensal,
    classificar_export,
    codigos_homologados,
    competencia_entregue,
    conteudo_do_txt,
    hash_do_txt,
    montar_linhas_export,
    partes_da_linha,
    validar_layout_dominio,
)
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

MES, ANO = 9, 2026
EMPRESAS = (2, 3, 4)
INSTANTE = "2026-11-29T12:00:00-03:00"


def out(tag, **campos):
    print("J " + json.dumps(dict(tag=tag, **campos), sort_keys=True), flush=True)


def emitir_txt(tag, emp, conteudo, linhas, **meta):
    erros = validar_layout_dominio(linhas)
    if erros:
        raise ValueError(f"{tag} emp={emp}: layout invalido ({len(erros)}): {erros[0]}")

    out(tag + "_HASH", emp=emp, estado="ok", sha256=hash_do_txt(conteudo),
        n_linhas=len(linhas), **meta)
    dono = None
    for pos, linha in enumerate(linhas, 1):
        parte = partes_da_linha(linha)
        if parte is None:
            raise ValueError(f"{tag} emp={emp} linha={pos}: registro desconhecido")
        if parte["reg"] == "10":
            dono = {"matricula": parte["matricula"], "rubrica": parte["rubrica"]}
            out(tag, emp=emp, reg="10", valor=parte["valor"], **dono)
        else:
            if dono is None or dono["rubrica"] != "8792":
                raise ValueError(f"{tag} emp={emp} linha={pos}: reg11 sem dono")
            out(tag, emp=emp, reg="11", data=parte["data"], **dono)


def medir_empresa(eid):
    empresa = Empresa.objects.get(pk=eid)
    ids = list(universo_da_competencia(MES, ANO, empresa_id=eid)
               .order_by("pk").values_list("pk", flat=True))
    fechamentos = list(recalcular_fechamento_mes(
        MES, ANO, empresa_id=eid, somente_leitura=True, retornar_objeto=True,
        propagar_falha=True,
    ).values())
    itens = classificar_export(empresa, MES, ANO, fechamentos=fechamentos)
    linhas, entra_ids = montar_linhas_export(
        empresa, MES, ANO, itens=itens, fechamentos=fechamentos,
    )
    out("universo", emp=eid, n=len(ids), ids=ids,
        n_fechamentos=len(fechamentos), n_entra=len(entra_ids))
    emitir_txt("T", eid, conteudo_do_txt(linhas), linhas)

    vigente = competencia_entregue(eid, MES, ANO, registro=True)
    if vigente is None:
        out("V_HASH", emp=eid, estado="sem_vigente", sha256=None, n_linhas=0)
    else:
        meta = dict(export_id=vigente.pk, hash_gravado=vigente.hash_sha256,
                    linhas_gravadas=vigente.total_linhas)
        conteudo = vigente.conteudo
        if not conteudo and (vigente.total_linhas or vigente.hash_sha256 != hash_do_txt("")):
            out("V_HASH", emp=eid, estado="sem_conteudo", sha256=None, n_linhas=0, **meta)
        else:
            emitir_txt("V", eid, conteudo, conteudo.splitlines(), **meta)

    out("H", emp=eid, tipo="empresa",
        feriado_no_mensal=_feriado_no_mensal(MES, ANO, eid),
        codigos_homologados=sorted(codigos_homologados(empresa)))
    for item in sorted(itens, key=lambda item: item["colaborador_id"]):
        out("H", emp=eid, tipo="classificacao", colab=item["colaborador_id"],
            status=item["status"], motivo=item["motivo"],
            codigos_nao_homologados=item.get("codigos_nao_homologados", []))


def main():
    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute(
                "SELECT current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cursor.fetchone() != ("sombra", "juliani", "on"):
                raise RuntimeError("A sonda exige banco sombra, schema juliani e READ ONLY")

        nivel = logging.root.manager.disable
        logging.disable(sys.maxsize)
        try:
            with freeze_time(INSTANTE):
                out("rodada", mes=MES, ano=ANO, instante=INSTANTE)
                for eid in EMPRESAS:
                    medir_empresa(eid)
        finally:
            logging.disable(nivel)
    out("fim")


main()
```

### `diff_txt.py`

Uso `python3 diff_txt.py pai.out cura.out`. A chave é a matrícula escrita no TXT, e o valor é o inteiro do registro `10`. O diff cancela ocorrências idênticas, pareia os valores restantes em ordem e usa `null` para ausência. A última linha conta as diferenças de registro `10` entre pai e cura. As datas do registro `11` também saem no diff, com contagem própria. O hash cobre o conteúdo inteiro, inclusive a ordem e os terminadores. `app/folha/export.py:224`, `app/folha/export.py:539`, `app/folha/export.py:556`, `app/folha/services/vigia_txt.py:120`, `app/folha/services/vigia_txt.py:187`

```python
import json
import sys
from collections import Counter, defaultdict
from itertools import zip_longest

EMPRESAS = (2, 3, 4)


def ler(caminho):
    universo, hashes = {}, {}
    linhas = defaultdict(lambda: defaultdict(Counter))
    rodada = None
    fim = False
    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if not linha.startswith("J "):
                continue
            d = json.loads(linha[2:])
            tag = d["tag"]
            if fim:
                raise ValueError(f"{caminho}: registro apos fim")
            if tag == "fim":
                fim = True
            elif tag == "rodada":
                rodada = (d["mes"], d["ano"], d["instante"])
            elif tag == "universo":
                ids = frozenset(d["ids"])
                if len(ids) != d["n"] or d["emp"] in universo:
                    raise ValueError(f"{caminho}: universo invalido na emp={d['emp']}")
                universo[d["emp"]] = ids
            elif tag in ("T_HASH", "V_HASH"):
                chave = (tag[0], d["emp"])
                if chave in hashes:
                    raise ValueError(f"{caminho}: hash duplicado {chave}")
                hashes[chave] = d
            elif tag in ("T", "V"):
                reg = d["reg"]
                campo = {"10": "valor", "11": "data"}[reg]
                chave = (d["matricula"], d["rubrica"], reg)
                linhas[tag, d["emp"]][chave][d[campo]] += 1

    esperadas = {(tag, emp) for tag in ("T", "V") for emp in EMPRESAS}
    if (not fim or rodada is None or rodada[:2] != (9, 2026)
            or set(universo) != set(EMPRESAS) or set(hashes) != esperadas
            or set(linhas) - esperadas):
        raise ValueError(f"{caminho}: saida incompleta ou fora do escopo")
    for chave, meta in hashes.items():
        n = sum(sum(c.values()) for c in linhas[chave].values())
        if n != meta["n_linhas"]:
            raise ValueError(f"{caminho}: contagem inconsistente {chave}")
    return rodada, universo, hashes, linhas


def sim_nao(igual):
    return "sim" if igual else "nao"


def imprimir_diff(rotulo, emp, antes, depois):
    contagem = Counter()
    for chave in sorted(antes.keys() | depois.keys()):
        matricula, rubrica, reg = chave
        a = antes.get(chave, Counter())
        b = depois.get(chave, Counter())
        for velho, novo in zip_longest(sorted((a - b).elements()),
                                       sorted((b - a).elements())):
            tipo = "LINHA" if reg == "10" else "DATA"
            print(rotulo, tipo, json.dumps([emp, matricula, rubrica, velho, novo]))
            contagem[reg] += 1
    return contagem


def main(pai_out, cura_out):
    rp, up, hp, lp = ler(pai_out)
    rc, uc, hc, lc = ler(cura_out)
    if rp != rc:
        raise ValueError("Competencia ou instante diferente entre pai e cura")

    print("UNIVERSO_IGUAL=" + sim_nao(up == uc))
    total = Counter()
    total_v = Counter()
    comparaveis = 0
    for emp in EMPRESAS:
        print(f"emp={emp} UNIVERSO_IGUAL={sim_nao(up[emp] == uc[emp])} "
              f"n_pai={len(up[emp])} n_cura={len(uc[emp])}")

        t = ("T", emp)
        v = ("V", emp)
        hash_pai, hash_cura = hp[t]["sha256"], hc[t]["sha256"]
        print(f"emp={emp} PAI_CURA HASH_IGUAL={sim_nao(hash_pai == hash_cura)} "
              f"pai={hash_pai} cura={hash_cura}")
        total.update(imprimir_diff("PAI_CURA", emp, lp[t], lc[t]))

        vp, vc = hp[v], hc[v]
        if vp["estado"] == vc["estado"] == "ok":
            print(f"emp={emp} VIGENTE_PAI_CURA HASH_IGUAL="
                  f"{sim_nao(vp['sha256'] == vc['sha256'])}")
        if vc["estado"] != "ok":
            print(f"emp={emp} VIGENTE_CURA HASH_IGUAL=incomparavel estado={vc['estado']}")
            continue

        comparaveis += 1
        hash_v = vc["sha256"]
        print(f"emp={emp} VIGENTE_CURA HASH_IGUAL={sim_nao(hash_v == hash_cura)} "
              f"vigente={hash_v} cura={hash_cura} hash_gravado={vc['hash_gravado']}")
        total_v.update(imprimir_diff("VIGENTE_CURA", emp, lc[v], lc[t]))

    print(f"DIFF_LINHAS_VIGENTE_CURA={total_v['10']} "
          f"DIFF_DATAS_VIGENTE_CURA={total_v['11']} EMPRESAS_COMPARAVEIS={comparaveis}")
    print(f"DIFF_DATAS={total['11']}")
    print(f"DIFF_LINHAS={total['10']}")


if __name__ == "__main__":
    main(*sys.argv[1:])
```

## 29/11 01:53 · sessao 3f7f64ec5f8e · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c7.** O empate está curado na origem: GET e POST agora elegem a maior PK pelo mesmo juiz. Restam dois problemas no caminho novo: o detalhe aceita perguntas de uma disputa de outro colaborador se houver vínculo cruzado, e o POST pode reabrir uma disputa diferente da que o GET anunciou se a eleição mudar entre as requisições. `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:153`, `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/acoes_chamado.py:358`, `app/chamados/views.py:1413`, `app/chamados/services/acoes_disputa.py:112`.

## 1. BLOQUEIA do c6/ver1 e mutantes do c7

| Item | Veredito e mutante de 1–3 linhas |
|---|---|
| Empate no Reabrir | **SEM ACHADO no empate com os dados estáveis.** No GET, voltar à consulta própria com `.order_by('-aberta_em', 'pk').first()` força a menor PK. O rótulo e a confirmação passam a contar uma resposta, enquanto o POST grava dois atos na maior PK. O teste também exige a chamada ao juiz, portanto o `.first()` antigo sem desempate cai mesmo se o banco devolver a maior PK. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/models.py:1969`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:48`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:59`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:71`. |
| Disputa eleita pelo destino | **SEM ACHADO para o caso coberto.** Zerar `disputa_aberta` quando a eleita pertence a outro container derruba a asserção de formulário único. Trocar o predicado da lista por `if _viva(_p)` deixa a irmã aparecer e derruba `assertNotContains`, mesmo com a contagem correta. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/acoes_chamado.py:358`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:40`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:79`. |
| Detalhe histórico | **SEM ACHADO na lacuna de renderização apontada pelo c6.** Apagar `chamado.disputa_obj = disputa_aberta` faz a guarda histórica entrar e o filtro atual levantar `AttributeError`. Apagar a entrada do detalhe no loader também derruba o teste: o formulário do template atual está no corpo, e a asserção o procura no `<title>`. `app/chamados/services/acoes_chamado.py:347`, `app/chamados/templatetags/chamados_tags.py:242`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:41`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167`, `app/templates/chamados/detalhe_local.html:315`. |
| Regularizar e selo da eleição | **SEM ACHADO para a eleição e a recusa no POST.** Voltar à consulta própria que elege a menor PK derruba a chamada esperada ao juiz ou o argumento exigido pelo teste. Tirar `or disputa.chamado_id != chamado.pk` encaminha o furo ao serviço mockado, devolve `204` e derruba o redirect esperado. O teste mede encaminhamento e recusa. `app/chamados/views.py:475`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:96`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:106`. |
| Exclusividade de `todas_validadas` | **FILA — mutante sobrevivente.** Tirar `eh_container and` faz o GET publicar `True` num furo cuja eleita tem perguntas, mas nenhuma viva ancorada ali. O RED do furo mantém uma viva no cartão. O RED do Regularizar só faz POST. Voltar o `{% elif disputa_aberta.chamado_id == chamado.pk %}` para `{% else %}` também passa pelas asserções novas e devolve o aviso indevido no furo. `app/chamados/services/acoes_chamado.py:402`, `app/templates/chamados/detalhe_local.html:308`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:79`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:96`. |

## 2. Mudança de comportamento

- **BLOQUEIA — vínculo cruzado.** A fixture existente mostra que o juiz aceita uma disputa de outro colaborador por destino e que o fio mantém a lista de perguntas desse cartão vazia. O detalhe c7 carrega as perguntas da eleita e filtra por âncora e vida, sem conferir o colaborador. Com uma pergunta viva nesse vínculo, o detalhe pode exibir a resposta alheia e oferecer Reabrir usando a permissão do chamado exibido. O POST de Reabrir também carece dessa guarda. O Validar inline já compara os dois colaboradores. Ocorrência em produção **[nao verificado]**. `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:159`, `app/chamados/services/acoes_chamado.py:351`, `app/templates/chamados/partials/_pergunta_card.html:33`, `app/chamados/views.py:1406`, `app/chamados/views_cobrar.py:166`.
- **BLOQUEIA — alvo e contagem entre GET e POST.** O formulário envia o PK do chamado. Se outra disputa passar a ser eleita antes do POST, ou se mudarem as corrigíveis, o POST usa a eleição e a contagem novas. A conferência sob trava compara com a eleição feita **no próprio POST**. O RED de empate prova o caso estável. `app/templates/chamados/detalhe_local.html:318`, `app/templates/chamados/detalhe_local.html:322`, `app/chamados/views.py:1413`, `app/chamados/views.py:1442`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:52`.
- **SEM ACHADO — recusa nova no furo sem disputa própria.** A consulta do c6 já recusava esse Regularizar, conforme o diff fornecido. Validar, Rejeitar e Corrigir continuam autorizando pelo PK da pergunta e por `chamado_que_lista`. A lista do furo agora segue essa âncora **dentro da eleita**. Um POST por pergunta pode continuar válido para outra disputa aberta que aponte ao mesmo furo. No container, o detalhe conserva a lista de todas as vivas da eleita, inclusive as destinadas a outro chamado. Os controles dessas perguntas já podiam receber `Pergunta invalida` quando acionados no container. `app/chamados/views.py:475`, `app/chamados/views.py:498`, `app/chamados/views.py:516`, `app/chamados/views.py:534`, `app/chamados/services/acoes_chamado.py:358`, `app/chamados/tests/test_validar_pergunta_listada.py:109`, `app/chamados/tests/test_validar_pergunta_listada.py:148`.
- **FILA — controles no limite da mudança.** No empate em que o c6 escolhia a menor PK, o Regularizar pode passar de uma disputa quitada para uma com pergunta sem resposta, perder o botão no GET e receber a recusa do serviço no POST. No furo, o Reabrir depende de haver uma viva **no recorte do cartão**. Se a pergunta que ancora a eleição estiver morta e houver corrigíveis em outras âncoras da mesma disputa, o detalhe esconde o botão e o modal ainda pode exibi-lo. Incidência **[nao verificado]**. `app/chamados/models.py:1969`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:153`, `app/chamados/services/acoes_disputa.py:169`, `app/templates/chamados/detalhe_local.html:288`, `app/templates/chamados/detalhe_local.html:315`, `app/templates/chamados/partials/modal_fio.html:363`, `app/templates/chamados/partials/modal_fio.html:404`.

## 3. Quem escreve e quem lê

| Campo | Escritores, leitores e significado |
|---|---|
| `disputa_obj` | **FILA — diferença residual.** Duas atribuições em memória. O detalhe grava a aberta eleita ou `None`. O fio usa a mesma eleita quando existe e pode publicar a fechada histórica. Leem a guarda e o filtro do detalhe, a contagem do modal por PK, as cores e o pedido de correção do atendimento. Os leitores do fio distinguem aberta de fechada. `app/chamados/services/acoes_chamado.py:347`, `app/chamados/services/fio.py:352`, `app/chamados/services/fio.py:363`, `app/templates/chamados/detalhe_local.html:315`, `app/chamados/templatetags/chamados_tags.py:242`, `app/chamados/templatetags/chamados_tags.py:249`, `app/templates/chamados/partials/modal_fio.html:363`, `app/templates/chamados/fio_colaborador.html:164`, `app/templates/chamados/partials/_card_atendimento.html:200`. |
| `disputa_aberta` | **SEM ACHADO no leitor atual.** O montador publica a eleita. O cabeçalho lê identidade, abertura e motivos. O ramo de aviso agora confere o container explicitamente. **FILA no histórico:** o `else` ainda exibe o aviso no furo quando `todas_validadas=False`. O `disputa_aberta` do espelho tem produtor próprio e significa bloqueio do colaborador. `app/chamados/services/acoes_chamado.py:421`, `app/templates/chamados/detalhe_local.html:270`, `app/templates/chamados/detalhe_local.html:308`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:334`, `app/ponto/views.py:142`, `app/ponto/views.py:223`, `app/templates/ponto/espelho.html:13`, `app/templates/ponto/espelho_bloqueado.html:26`. |
| `perguntas_disputa` | **SEM ACHADO nos leitores antigos do contexto do detalhe.** O montador publica as vivas da eleita, recortadas por âncora no furo. O detalhe itera e usa a lista na guarda do Reabrir. S124 e o teste de resposta leem o cartão esperado. `chamado.perguntas_disputa` é outra projeção, produzida pelo fio por âncora e lida pelo modal, atendimento e proposta. A API também publica uma chave própria. `app/chamados/services/acoes_chamado.py:358`, `app/chamados/services/acoes_chamado.py:422`, `app/templates/chamados/detalhe_local.html:281`, `app/templates/chamados/detalhe_local.html:315`, `app/chamados/tests/test_s124_evidencia.py:38`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:297`, `app/chamados/services/fio.py:319`, `app/chamados/services/fio.py:349`, `app/templates/chamados/partials/modal_fio.html:158`, `app/templates/chamados/partials/_card_atendimento.html:73`, `app/chamados/services/proposta_no_fio.py:75`, `app/api/views.py:1148`. |
| `todas_validadas` | **FILA — o nome é mais forte que a condição.** O montador publica `True` para container com perguntas e nenhuma viva. O juiz de vida também retira pergunta de competência trancada. Os dois templates leem a flag para oferecer Regularizar. O fechamento efetivo usa `pode_fechar()`, que também exige ausência de resposta sem veredito. `app/chamados/services/acoes_chamado.py:402`, `app/chamados/services/acoes_chamado.py:423`, `app/chamados/juizes.py:1503`, `app/templates/chamados/detalhe_local.html:288`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:314`, `app/chamados/models.py:2038`, `app/chamados/services/materializacao.py:2164`. |

## 4. Janela de deploy [nao verificado]

**SEM ACHADO para Python atual + detalhe c2 no render de servidor.** O loader em memória tem precedência e troca o detalhe integral e os parciais. O teste chama o GET real e usa o filtro atual. As asserções conferem HTTP 200, rótulo e confirmação no `<title>` e resposta no cartão. A fixture local tem o hash de blob `40c33f667…` declarado no diff. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:31`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:46`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167`, `app/chamados/views.py:557`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:5`.

**FILA para a matriz inteira.** O cenário `c2=False` substitui os dois parciais e deixa o detalhe atual. O caso c2 usa superusuário e verifica a fonte de `<title>` com `HTMLParser`. O template histórico guarda esse trecho apenas por disputa e perguntas, sem as guardas de gestor e área do template atual. Comportamento em navegador e troca real de workers **[nao verificado]**. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:28`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:41`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:176`, `app/chamados/tests/_fixture_rota_b.py:52`, `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:6`, `app/templates/chamados/detalhe_local.html:270`, `app/templates/chamados/detalhe_local.html:315`.

## 5. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | **SEM ACHADO na eleição do detalhe.** GET, Regularizar e Reabrir passam pelo mesmo seletor de abertas. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/views.py:479`, `app/chamados/views.py:1413`, `app/chamados/services/fio.py:133`. |
| Segundo escritor | **SEM ACHADO de escritor persistente novo.** O detalhe atribui contexto em memória. A reabertura e a regularização seguem para as portas existentes. `app/chamados/services/acoes_chamado.py:347`, `app/chamados/views.py:482`, `app/chamados/views.py:1448`, `app/chamados/services/disputa_emissao.py:1699`, `app/chamados/services/acoes_disputa.py:178`. |
| Relógio fora da borda | **FILA herdada.** HTMX lê a data civil após o ato e os GETs a resolvem sob demanda. Virada de dia entre ato e render **[nao verificado]**. `app/chamados/views.py:408`, `app/chamados/views.py:937`, `app/chamados/services/acoes_chamado.py:426`, `app/chamados/juizes.py:2110`. |
| Derivação paralela | **FILA herdada.** Fio e detalhe duplicam o rito de Regularizar. O modal usa `todas_respondidas` e pode oferecer a ação por destino. A restrição ao container vale na porta do detalhe. `app/chamados/services/fio.py:478`, `app/chamados/services/fio.py:800`, `app/chamados/services/acoes_disputa.py:156`, `app/templates/chamados/partials/modal_fio.html:389`, `app/chamados/views.py:480`. |
| Selo e RED sem mordida | **FILA** para o mutante de `todas_validadas` e a falta de um caso com mudança entre requisições. A execução da suíte Django, dos REDs nos pais e a linha do selo no commit **[nao verificado]**. Compilei os cinco Python alterados e rodei sondas em memória dos ramos de eleição, âncora, atributo ausente e Regularizar. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:48`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:79`, `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:96`, `CLAUDE.md:28`, `CLAUDE.md:62`. |
| Ordem de trava | **SEM ACHADO de inversão nova.** Reabrir mantém Colaborador → Disputa → Chamado e relê sob trava. **FILA** para o Regularizar, cuja conferência da eleita fica fora das travas por pergunta do materializador. `app/chamados/services/acoes_disputa.py:112`, `app/chamados/models.py:2969`, `app/chamados/models.py:2979`, `app/chamados/models.py:2991`, `app/chamados/views.py:479`, `app/chamados/services/materializacao.py:2297`. |
| Campo com dois significados | **FILA.** A aberta converge em `disputa_obj`. A fechada histórica continua possível no fio. `todas_validadas` descreve o recorte de vivas do container. `app/chamados/services/fio.py:352`, `app/chamados/services/fio.py:363`, `app/chamados/services/acoes_chamado.py:347`, `app/chamados/services/acoes_chamado.py:402`. |
| `except` que engole erro e fallback | **FILA herdada.** O filtro de Reabrir propaga exceções. A classificação ainda converte exceção em ausência de alerta e frase. O juiz de vida tem ramo que registra e devolve `False`. A guarda de deploy pode ocultar o formulário. `app/chamados/templatetags/chamados_tags.py:197`, `app/chamados/templatetags/chamados_tags.py:242`, `app/chamados/juizes.py:1586`, `app/templates/chamados/detalhe_local.html:315`. |
| Teste com relógio solto | **SEM ACHADO nos REDs novos.** As duas classes congelam o instante e a fixture fixa o fuso. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:19`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:94`, `app/chamados/tests/_fixture_rota_b.py:17`, `app/chamados/tests/_fixture_rota_b.py:51`. |
| N+1 novo | **FILA no GET do furo.** O seletor faz até duas consultas. A rota agora alcança o laço de evidência, que carrega o destino por pergunta e pode repetir a busca de batidas do mesmo dia. `chamado_que_lista` usa os IDs disponíveis. O custo em SQL e a escala em produção **[nao verificado]**. `app/chamados/services/fio.py:112`, `app/chamados/services/fio.py:148`, `app/chamados/services/acoes_chamado.py:352`, `app/chamados/services/acoes_chamado.py:367`, `app/chamados/services/acoes_chamado.py:391`. |

## 29/11 01:50 · sessao 5bc295f4e37d · FERIADO-SEM-LIMITE-DO-SUPRIMIDO · construtor · origem=Code

A c11p faz a 09 guardada ler o mensal gravado e emitir pelo ramo histórico do 59-A. No 12x36 sem cláusula de dobra, esse ramo suprime a HE100 de feriado e preserva a HE100 comum. A 11 sem guarda usa a classificação mensal. A decisão consulta `empresas_com_competencia_guardada` antes do corte mensal existente. (`ponto/services/fechamento.py:659`, `folha/export.py:388`, `folha/export.py:437`, `folha/export.py:1123`)

| Item | Cura | Teste | Mutante e motivo do RED | [nao verificado]
|---|---|---|---|
| 1–2. TXT e homologação | Guarda seleciona o ramo histórico. (`folha/export.py:1123`) | Corrigido o caso `(9, True, False, False, 0)`. O novo teste usa a mesma empresa e o mesmo colaborador na 09 guardada e na 11 aberta. Inclui uma 11 guardada sintética para testar a precedência da guarda. (`folha/tests/test_export_59a.py:77`, `folha/tests/test_export_59a.py:99`) | Repor o corte antes da guarda e `return bool(empresa_id and empresas_com_competencia_guardada(...))` no fim. Reaparece a rubrica de feriado `0200`, com valor bruto `2000`, na 09. (`ponto/tests/feriado_um_juiz_mutantes.py:92`) |
| 1. `feriado_emitivel` | A mesma decisão alimenta a retenção por `cadastro_zero`. (`folha/export.py:885`, `folha/export.py:1003`) | A 09 guardada com jornada zerada, batidas e sem previsto deve ficar `fora`, com motivo `cadastro_zero`. (`ponto/tests/test_feriado_um_juiz.py:702`) | O mutante do TXT torna `feriado_emitivel` verdadeiro e troca o veredito para `entra`. (`ponto/tests/feriado_um_juiz_mutantes.py:92`) |
| 3. Fila 2 | A porta informa o motivo via `retornar_motivo=True`. `aplicar_09_he_intra` imprime cada recusa e conta somente atualizações efetivas. O retorno padrão da porta continua sendo a lista de campos. (`ponto/services/fechamento.py:1480`, `ponto/services/fechamento.py:1504`, `ponto/services/fechamento.py:1518`, `ponto/management/commands/aplicar_09_he_intra.py:147`) | Ensaio simulado exige 0 restaurações na 09 e 1 na 10, além dos motivos por colaborador. (`ponto/tests/test_feriado_um_juiz.py:13`) | Trocar `if escritos:` por `if True:` infla a contagem. Apagar as duas linhas do veto permite 2 atualizações simuladas na 09. Trocar `'linha_da_guarda'` por `None` apaga o motivo. (`ponto/tests/feriado_um_juiz_mutantes.py:207`) |
| 4. Fila 5 | O teste cobre a leitura já existente do gravado. (`ponto/services/fechamento.py:659`) | A 09 guardada devolve as 7,25 h gravadas na fixture e qualquer chamada à apuração falha. (`ponto/tests/test_feriado_um_juiz.py:64`) | Em `recalcular_fechamento_mes`, substituir `elif not grava and (mes, ano) in GUARDA_COMPETENCIA:` por `elif False:`. A leitura entra em `apurar_por_fatia` e dispara a asserção. (`ponto/tests/feriado_um_juiz_mutantes.py:204`) |

### Censo da c10 contra `6b0c2d19`

| Sítio | Efeito na 09 guardada |
|---|---|
| TXT e homologação | A c10 mudou a projeção. A c11p recupera o ramo histórico da base para o mesmo mensal de entrada. (`6b0c2d19:app/folha/export.py:388`, `folha/export.py:824`, `folha/export.py:1077`, `folha/export.py:1105`) |
| `feriado_emitivel` | Volta a `False`, como na base. A dispensa de `cadastro_zero` pela rubrica mensal deixa de alcançar a 09 guardada. (`6b0c2d19:app/folha/export.py:989`, `folha/export.py:1003`) |
| Cartão | A projeção de HE100 feriado e a soma das rubricas voltam ao ramo histórico para o mesmo mensal. O total de HE100 bruta lê o campo do mensal diretamente. (`relatorios/cartao_pela_celula.py:73`, `relatorios/cartao_pela_celula.py:90`) |
| Fechamento e leitores do mensal | A leitura guardada conserva a mudança pedida no aval: usa o gravado onde a base derivava em memória. Alcança a geração do TXT, o cartão, as telas de ponto, o ranking, a foto E4B, os scores, a simulação, a pauta, os medidores de frota e a coleta de furos. Valores reais contra a base [nao verificado]. (`6b0c2d19:app/ponto/services/fechamento.py:604`, `ponto/services/fechamento.py:659`, `folha/views.py:215`, `relatorios/cartao_pela_celula.py:73`, `ponto/views.py:1021`, `ponto/views.py:1508`, `folha/services/ranking_he.py:206`, `chamados/services/foto_e4b.py:328`, `inteligencia/management/commands/calcular_scores.py:91`, `folha/management/commands/simular_folha.py:130`, `pautas/management/commands/pauta_pago_x_devido_exportada.py:135`, `ponto/services/diff_frota.py:85`, `ponto/management/commands/apurar_furo_da_exportada.py:112`) |
| `retratar_exportada` e `diff_calculador` | O retrato conserva o veto da base à escrita de `DiaPago`. O medidor conserva a mudança da c10: mostra o total gravado no escopo guardado e declara que ali não fez DIFF diário. (`6b0c2d19:app/ponto/services/dia_pago.py:463`, `ponto/services/dia_pago.py:485`, `ponto/management/commands/diff_calculador.py:98`) |

**Quem escreve e quem lê.** `feriado_classificado` é local ao recálculo, com atribuição também no medidor. O recálculo o usa na composição do mensal e o passa a `rubricas_por_dia`, que o repassa a `do_dia`. O campo monetário persistido é `horas_extras_100_feriado`, alimentado pelo fechamento e lido pela emissão e pela classificação. (`ponto/services/fechamento.py:611`, `ponto/services/fechamento.py:1074`, `ponto/services/fechamento.py:1100`, `ponto/services/fechamento.py:1269`, `ponto/services/fechamento.py:1356`, `ponto/management/commands/diff_calculador.py:123`, `ponto/calculador/alimentacao.py:592`, `ponto/calculador/regras.py:790`, `ponto/models.py:418`, `folha/export.py:437`, `folha/export.py:1003`)

O ramo histórico combina o ciclo do colaborador e a cláusula CCT. TXT, homologação e cartão consomem essa projeção. `GUARDA_COMPETENCIA` declara as competências, e `empresas_com_competencia_guardada` cruza a linha com a entrega vigente pelo K6. Emissão, recálculo em leitura e escrita, retrato e medidores consultam esse juiz. A restauração mantém o veto preexistente pela linha, com motivo explícito. (`folha/export.py:341`, `folha/export.py:363`, `folha/export.py:395`, `folha/export.py:824`, `folha/export.py:1105`, `relatorios/cartao_pela_celula.py:90`, `ponto/services/fechamento.py:37`, `ponto/services/fechamento.py:640`, `ponto/services/fechamento.py:659`, `ponto/services/fechamento.py:1507`, `ponto/services/fechamento.py:1667`, `ponto/services/fechamento.py:1688`, `folha/export.py:649`, `folha/export.py:1126`, `ponto/services/dia_pago.py:485`, `ponto/management/commands/diff_calculador.py:98`, `ponto/management/commands/diff_reclassificar_partido.py:240`)

### DIFF de frota na sombra

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py tenant_command vigiar_txt_dominio \
  --schema=juliani --settings=config.settings.sombra
```

Leia os blocos `09/2026` da Q1. O comando varre a frota sem `--empresa`. Para recortar, aceita `--empresa ID1,ID2`. A saída mostra empresa, matrícula Domínio, rubrica e valores dos dois lados. A Q1 compara o TXT vigente com o TXT montado a partir do gravado. (`config/settings/sombra.py:13`, `config/settings/sombra.py:49`, `folha/management/commands/vigiar_txt_dominio.py:47`, `folha/management/commands/vigiar_txt_dominio.py:75`, `folha/management/commands/vigiar_txt_dominio.py:95`, `folha/services/vigia_txt.py:207`)

Para comparar diretamente os arquivos de `6b0c2d19` e da c11p com o mesmo gravado, o comando existente é `regerar_txt_dominio --mes 9 --ano 2026 --empresas "$EMPRESAS_09"`, no mesmo tenant e settings de sombra. Passe os IDs da frota no snapshot e omita `--aplicar`. O ensaio gera arquivos e hashes por empresa. O DIFF de frota da 09 e o eventual DIFF da 10 guardada estão [nao verificado]. (`folha/management/commands/regerar_txt_dominio.py:35`, `folha/management/commands/regerar_txt_dominio.py:90`, `folha/management/commands/regerar_txt_dominio.py:103`, `folha/management/commands/regerar_txt_dominio.py:121`)

**Verificação local.** Foram 69 casos sem banco, com uma falha esperada preexistente, 41 verificações estruturais e cinco mutantes c11p com controle verde e falhas de asserção. A primeira sonda da base teve a abertura da saída legada em `/tmp` bloqueada pelo sandbox. Repeti com arquivo e relógio simulados e confirmei o RED pela contagem. A suite inteira e a certificação do Code e do Opus estão [nao verificado]. (`ponto/tests/feriado_um_juiz_mutantes.py:92`, `ponto/tests/feriado_um_juiz_mutantes.py:204`, `ponto/tests/feriado_um_juiz_mutantes.py:528`, `core/tests/test_medida_turno_do_par.py:333`, `ponto/management/commands/aplicar_09_he_intra.py:132`, `ponto/tests/test_feriado_um_juiz.py:46`)

**Fora desta volta.** Fila 3, retorno do veto `ordem_travas` da Fila 4, mutantes de admissão `--aplicar` e `HASNER_SOMBRA`, Fila 6 e comparativo da Fila 7. Nenhum `--aplicar` na 09 ou escrita no banco. Motor, `chamados/`, migrações, crons e infraestrutura ficaram fora do diff. (`ponto/services/fechamento.py:985`, `ponto/services/fechamento.py:1507`, `ponto/tests/test_feriado_guarda_c11n.py:165`, `ponto/management/commands/aplicar_09_corte_b.py:371`, `ponto/tests/test_feriado_um_juiz.py:46`)

## 29/11 01:48 · sessao ee475e83e45f · E4D-CONTRATO-ROTA-B · construtor · origem=Code

O GET do detalhe e o POST de **Reabrir** agora elegem a disputa por `fio._disputa_do_chamado`. O rótulo e a confirmação contam as respostas da disputa eleita, e o POST consulta novamente o juiz e as perguntas corrigíveis sob trava. [GET](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346) [Contagem](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:242) [POST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1413) [Trava](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:105)

### BLOQUEIA do ver1 → cura → RED → mutante

| BLOQUEIA | Cura e teste | Mutante e motivo do RED | [nao verificado]
|---|---|---|
| GET e POST podiam divergir com duas abertas próprias empatadas | O teste confronta o número no rótulo e na confirmação com os atos de reabertura gravados pelo POST. Exige duas perguntas da maior PK e preserva a resposta da menor. [Cura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346) [RED](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:48) | Substituir a eleição do GET por `filter(chamado=chamado, fechada_em__isnull=True).order_by('-aberta_em', 'pk').first()`. O GET anuncia uma resposta e o POST reabre duas. | [nao verificado]
| Furo sem disputa própria ficava sem Reabrir | O detalhe lista a pergunta ancorada no furo e anuncia as duas respostas corrigíveis da disputa inteira, como o modal. [Cura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:350) [RED](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:79) | Após a eleição do GET, atribuir `None` a `disputa_aberta` quando `disputa_aberta.chamado_id != chamado.pk`. O formulário do furo desaparece. |
| O cruzamento com Python novo omitia o detalhe histórico inteiro | O loader usa o blob integral de `5bf72df5d`. O GET do furo exige HTTP 200 e confere rótulo e confirmação dentro do `<title>` histórico. [Loader](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:41) [Fixture](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:21) [RED](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:167) | Apagar `chamado.disputa_obj = disputa_aberta`. A guarda histórica entra e o filtro atual levanta `AttributeError`. |
| O selo acusava uma eleição paralela | **Regularizar** também passa pelo juiz. O teste exige o encaminhamento da maior PK no empate e a recusa quando o POST parte do furo. [Cura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:475) [RED](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:96) | Trocar a eleição de Regularizar pela consulta da primeira linha. Alternativamente, apagar `or disputa.chamado_id != chamado.pk` para fazer o POST do furo alcançar a ação. | [nao verificado]

### Quem escreve e quem lê

- **`disputa_aberta`** é publicada pelo GET a partir do juiz. O cabeçalho lê PK, abertura e motivos. A montagem usa a mesma disputa para listar as perguntas vivas, com a ancoragem de `chamado_que_lista` no furo. A regularização do detalhe continua restrita ao chamado dono da disputa. O template histórico também usa `disputa_aberta` na guarda do `<title>`. [Montagem](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346) [Cabeçalho](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:270) [Regularizar](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:479) [Guarda histórica](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:6) [nao verificado]
- **`chamado.disputa_obj`** é atribuído em memória pelo detalhe e pelo montador do fio. No detalhe, a guarda e o filtro de Reabrir leem esse atributo. No fio, modal e cartões leem a disputa do cartão, que pode representar uma fechada histórica quando o juiz não elege uma aberta. [Escritor do detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:347) [Escritor do fio](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:348) [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:315) [Filtro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:242) [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:363) [Fio](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/fio_colaborador.html:164) [Atendimento](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/_card_atendimento.html:200)

### Para a mensagem de commit [nao verificado]

```text
LEI-AKITA: origem=chamados/services/acoes_chamado.py::montar_contexto_detalhe + chamados/views.py::detalhe_chamado_local (Regularizar), testemunha=chamados/services/fio.py::_disputa_do_chamado, RED=test_RED_empate_no_detalhe_anuncia_a_contagem_do_post + test_RED_detalhe_do_furo_mostra_reabrir_da_disputa_por_destino + test_RED_python_novo_conta_reabrir_no_title_do_detalhe_c2 + test_RED_regularizar_no_detalhe_encaminha_a_disputa_eleita_do_container, quem-mais-le=detalhe_local.html atual e c2 + chamados_tags.py + montar_chamados_fio + POST Reabrir, juizes novos=0, padrao=Single Source of Truth
```

O juiz está registrado em [JUIZES.md](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/docs/JUIZES.md:43).

**Verificação.** `git diff --check`, compilação em memória e comparação byte a byte das fixtures HTML com os blobs passaram. As sondas com dados simulados reproduziram as divergências da base, conferiram as eleições corrigidas e exercitaram os mutantes descritos. Suíte Django, REDs e mutantes na suíte, troca real de workers e produção **[nao verificado]**. A certificação da suíte e dos REDs fica com o Code e o veredito com o opus. [Configuração da suíte](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/config/settings/ci.py:6) [Rito](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/CLAUDE.md:386) [nao verificado]

**Fora da entrega.** Arquivos do C7 em voo, migrations, motor de cálculo, banco, Docker, rede, crons e operações de commit, merge, push ou deploy, conforme o brief. [nao verificado]

## 29/11 01:40 · sessao f66ce2a0de90 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

**BLOQUEIA.** A c4 corrige os dois casos exatos do c3/ver1 na origem. A falha de ordenação ainda ocorre se o ato anterior for uma `RECUSA` com instante adiantado. A recusa também devolve a pergunta ao colaborador, mas o cálculo do instante do `SILENCIO` só considera `REABERTURA`. [models.py:2215](/home/ronald/codex_ws/852bc3b33e7cddb727889f3658465ba888901bef/app/chamados/models.py:2215) · [models.py:4684](/home/ronald/codex_ws/852bc3b33e7cddb727889f3658465ba888901bef/app/chamados/models.py:4684) · [validacao.py:995](/home/ronald/codex_ws/852bc3b33e7cddb727889f3658465ba888901bef/app/chamados/services/validacao.py:995)

## 1. Bloqueantes do c3/ver1 e REDs

- **SEM ACHADO — instante do POST.** A view entrega os IDs, e `fechar` lê `_tz.now()` depois de travar e reler a disputa. A reabertura do questionário usa a mesma trava de colaborador e disputa. O instante efetivo chega à seleção C6, ao carimbo e ao C7 depois dos carimbos. `app/chamados/views_disputa_admin.py:73–76`, `app/chamados/models.py:2215–2218,2241–2269,2289–2296,2313–2317,2634–2653`.
- **SEM ACHADO — chave do reenvio.** A porta valida, deduplica e ordena os IDs. No fecho, grava a seleção inteira que recebeu, junto com o estado fechado. Compara essa seleção com a do reenvio. Se A já estava encerrada e o POST `[A,B]` carimba apenas B, a chave continua sendo `[A,B]`. O RED exige `[B,A]` idêntico, `[B]` recusado e uma única trilha. `app/chamados/models.py:2151–2177,2303–2329`, `app/chamados/tests/test_c7_tela_admin_encerra.py:535–552`.
- **BLOQUEIA — mesmo defeito de ordem após `RECUSA`.** A porta de recusa grava `RECUSA` e limpa a resposta e o carimbo. Se essa linha ficou com `ato_em=12:01` e o POST toma a trava às `12:00`, a pergunta pode ser carimbada `admin_decidiu` às `12:00`. Quando o leitor chega a `12:01`, a última linha é `RECUSA`, e a tarefa volta a exigir `RESPONDER`. Conferi em memória a ordenação e a saída do leitor com as funções da cópia. Execução ORM e incidência em produção **[nao verificado]**. `app/chamados/services/validacao.py:948–966,989–1000`, `app/chamados/services/disputa_emissao.py:1695–1715`, `app/chamados/models.py:4473,4684–4691,4713–4724`, `app/chamados/services/tarefa_do_dia.py:158–183,387–401`.

| RED | Mutante mínimo e ponto em que falha |
|---|---|
| **SEM ACHADO — `chave_carimbadas`** | Trocar `self.selecao_do_fechamento = selecao` por `self.selecao_do_fechamento = sorted(carimbadas)`. A releitura dá `[B]`, e a primeira asserção da chave exige `[A,B]`. `app/chamados/models.py:2322`, `app/chamados/tests/test_c7_tela_admin_encerra.py:546–551`. |
| **SEM ACHADO — `sem_zerar`** | Retirar `'selecao_do_fechamento'` da lista de campos gravados em cada reabertura, uma por mutante. A nova instância está aberta e ainda traz `[A]`. `app/chamados/models.py:2549–2559,2575–2576`, `app/chamados/tests/test_c7_tela_admin_encerra.py:562–574`. |
| **SEM ACHADO — `sem_refresh`** | Retirar apenas `'selecao_do_fechamento'` do `refresh_from_db`. A primeira chamada da instância velha ainda dá `FECHADA_POR_OUTRO`. A segunda levanta `RecusaDaPorta` com a chave antiga em memória, onde o teste exige `False / REENVIO_IDENTICO`. `app/chamados/models.py:2166–2177,2253–2266`, `app/chamados/tests/test_c7_tela_admin_encerra.py:466–477`. |
| **SEM ACHADO — reabertura entre POST e trava** | Capturar `_tz.now()` antes do `atomic` e passar a captura a `_guardas`, preservando `instante_do_silencio`. O `max` sobe até `T+1`, instante da reabertura, e o RED exige `T+2`, instante da trava. O teste que espiona C6/C7 também detecta a captura antecipada. `app/chamados/models.py:2240–2269,4684–4691`, `app/chamados/tests/test_c7_tela_admin_encerra.py:613–631,662–692`. |
| **SEM ACHADO — reabertura adiantada e virada** | Remover a chamada a `instante_do_silencio` deixa o `SILENCIO` antes da reabertura adiantada. Em outro mutante, substituir `quando=agora` por `quando=None` deixa o carimbo ler o relógio depois da virada. O RED exige o instante anterior à virada em `SILENCIO.ato_em`. `app/chamados/models.py:2215–2218,2289,3517`, `app/chamados/tests/test_c7_tela_admin_encerra.py:633–660,679–698`. |

## 2. Merge com o main

- **SEM ACHADO — encaminhamento dos argumentos.** O diff passa `quando=agora` e `decisao=lambda q: ...` na mesma chamada e encaminha ambos a `carimbar_identidade`. Na cópia, a atribuição do carimbo precede a leitura de `materializada_em` para a linha. No modo selecionado, o instante efetivo é `max(relógio sob a trava, REABERTURA mais adiantada da seleção)`. Com reabertura adiantada, ele supera a leitura bruta do relógio e o PK maior põe `SILENCIO` depois no empate. `merge_main_resolucao.diff`, hunks de `app/chamados/models.py:2253–2339,3491–3515,4854–4869`, `app/chamados/models.py:2289–2296,3559–3563,3682–3690`, `app/chamados/tests/test_c7_tela_admin_encerra.py:679–698`.
- **BLOQUEIA a certificação do merge — ordem do callback.** A criação da lambda adia a leitura. Se a cura5 a chamar antes de `_escrever_carimbo`, ela pode capturar o carimbo da via anterior ou `None` num campo obrigatório. O diff mostra a passagem da lambda, mas o corpo que a avalia está fora do hunk e a cópia tem a versão anterior. A ordem efetiva em `cd012985c` fica **[nao verificado]**. O RED da virada já tem uma pergunta com carimbo anterior e exige o novo `ato_em`, portanto é a prova direta para essa inversão. `merge_main_resolucao.diff`, hunks de `app/chamados/models.py:2253–2339,3491–3515`, `app/chamados/models.py:3661–3691,4475–4477`, `app/chamados/tests/test_c7_tela_admin_encerra.py:633–660`.
- **SEM ACHADO — compatibilidade da validação.** Na cópia, as duas chamadas de folga estão nas linhas 556 e 596. Ambas passam só `autor`, forma aceita pela assinatura do merge, que conserva o relógio padrão quando `quando` é omitido. Os corpos correspondentes no `main`, citados como 570 e 610, ficam **[nao verificado]**. `app/chamados/services/validacao.py:547–563,581–597`, `merge_main_resolucao.diff`, hunks de `app/chamados/models.py:3491–3515`.

## 3. Migration e `None` × `[]`

**SEM ACHADO no campo.** A 0059 anexada e o model têm o mesmo `JSONField`, com `null=True`, `blank=True`, `default=None` e o mesmo `help_text`. A migration declara dependência de `0058_decisao_entrada_do_ato_historico` e faz só `AddField`. A cópia tem a declaração no model e termina na 0056. O grafo integrado, o hash Git da cópia e `makemigrations --check` sobre o merge ficam **[nao verificado]**. `merge_main_resolucao.diff`, `app/chamados/migrations/0059_disputa_selecao_do_fechamento.py:9–19`, `app/chamados/models.py:1993–2000`, `app/chamados/migrations/0056_decisao_resposta_mantem_validacao_historico.py:17–27`.

**SEM ACHADO no leitor.** `_ja_fechada` usa igualdade direta. Um `[]` persistido seria diferente de `None`, mas a porta rejeita a seleção vazia e grava `None` no encerramento integral. Legado e integral compartilham `None`. O estado aberto é identificado por `fechada_em`. `app/chamados/models.py:1993–2000,2151–2177,2322–2326,2545–2552,2571–2576`.

## 4. Quem escreve e quem lê

| Campo | Veredito e caminho |
|---|---|
| `selecao_do_fechamento` | **SEM ACHADO.** `fechar` grava os IDs do POST que fechou. `reabrir_admin` e `reabrir_sistema` zeram. O `refresh_from_db` carrega e `_ja_fechada` compara. `app/chamados/models.py:2163–2177,2253–2254,2322–2326,2545–2559,2571–2576`. |
| `carimbadas_do_ato`, `recusadas_do_ato` | **SEM ACHADO.** `fechar` inicializa em `None` e, quando decide a seleção, devolve em memória os IDs carimbados e o complemento. O complemento inclui escolhidas já mortas e carimbos recusados. A view traduz para “Perguntas encerradas” e “Sem ação”. `app/chamados/models.py:2141–2143,2273–2278,2285–2306`, `app/chamados/views_disputa_admin.py:91–94`. |
| `recusa_do_fechamento` | **SEM ACHADO.** `fechar` inicializa e atribui a causa dos retornos `False`. A view lê a causa e traduz as quatro possíveis no POST. A recusa da porta de competência pertence ao modo integral. `app/chamados/models.py:2141,2171,2235–2239,2265–2278,2310–2312`, `app/chamados/views_disputa_admin.py:16–22,76–89`. |
| `PerguntaDisputa.materializada_em` | **FILA — semântica dos leitores.** `_escrever_carimbo` atribui o instante. `carimbar` e `carimbar_identidade` persistem, `descarimbar` e o lote limpam. C6 lê o carimbo junto com a via, o `SILENCIO` copia seu instante, e a fila de materialização usa a nulidade. O histórico ainda descreve qualquer carimbo como “o fato do dia foi registrado”, inclusive um `admin_decidiu` sem criação de batida. `app/chamados/models.py:2289–2296,3501–3517,3559–3563,3600–3605,3633–3650,3682–3713,3787–3791`, `app/chamados/juizes.py:1483–1495,1534–1543`, `app/chamados/services/materializacao.py:1047–1051`, `app/chamados/services/historico.py:96–116`. |

## 5. Classes estruturais

| Classe | Veredito |
|---|---|
| 2º juiz | **SEM ACHADO no POST.** A seleção pergunta ao C6. A decisão de fechar usa C7, que delega a redução ao C15. A view consome o retorno da porta. `app/core/juizes.py:298–307`, `app/chamados/models.py:2077–2086,2215–2218,2313–2317`, `app/chamados/views_disputa_admin.py:75–94`. |
| 2º escritor | **SEM ACHADO no diff de merge.** O caminho selecionado encaminha o carimbo e sua decisão pela mesma porta, e a gravação da seleção está no `save` do fecho. A quantidade efetiva de emissões da cura5 integrada fica **[nao verificado]**. `merge_main_resolucao.diff`, hunk de `app/chamados/models.py:2253–2339`. |
| Relógio fora da borda e derivação paralela | **BLOQUEIA pela `RECUSA` adiantada.** O novo `max` usa um conjunto de atos menor que o da compensação existente. **FILA:** uma `REABERTURA` adiantada de A desloca também o dia civil e a janela usados pelo C6 para B. No mesmo caso, `fechada_em` pode anteceder o carimbo porque vem de outro `now()`. O modo integral conserva o relógio próprio do carimbo. `app/chamados/models.py:2215–2218,2269,2315–2318,3517,4684–4724`, `app/chamados/juizes.py:934–943,1568–1575`. |
| Selo/RED sem mordida | **FILA.** O selo antigo aceita o prefixo textual do `update_fields` sem provar a inclusão da seleção. Os REDs novos conferem a seleção persistida. O teste de erro falha no primeiro carimbo, então prova propagação, mas deixa sem prova o rollback depois de uma primeira escrita bem-sucedida. `app/chamados/tests/test_selo_resolucao_um_escritor.py:231–247`, `app/chamados/tests/test_c7_tela_admin_encerra.py:535–574,700–708`. |
| Ordem de trava | **SEM ACHADO** entre o fecho aberto e a reabertura do questionário. O fecho trava os destinos antes de atualizar perguntas. **FILA herdada:** o reenvio que chega com instância já fechada retorna antes da trava e pode anunciar `REENVIO_IDENTICO` após uma reabertura por outra instância. `app/chamados/models.py:2166–2177,2241–2279,2534–2576,2634–2653,3106–3134`, `app/chamados/views_disputa_admin.py:42–49,67–76`. |
| Campo com dois significados | **FILA** para o leitor de histórico de `materializada_em`, acima. **SEM ACHADO** nos quatro campos da C7. A seleção persistida representa a entrada do fecho, enquanto os dois conjuntos em memória representam o resultado da chamada. `app/chamados/models.py:1983–2000,2303–2326`, `app/chamados/services/historico.py:99–116`. |
| `except` e fallback | **FILA herdada.** A view captura `RecusaDaPorta` e propaga o `ValueError` comum. C6 registra falhas e segue por fallback, inclusive `False` quando o juiz de materialização falha. A trilha `evento` e o fecho do chamado-pai são best-effort. `app/chamados/views_disputa_admin.py:75–89`, `app/chamados/juizes.py:664–668,1570–1593`, `app/core/observ.py:85–105,124–137`, `app/chamados/signals.py:39–51`. |
| Teste com relógio solto | **SEM ACHADO.** A classe congela o relógio, e os testes de janela e reabertura movem explicitamente o relógio congelado. O teste da reabertura força a ordem no mesmo fluxo e comprova o intercalamento, com contenção real entre transações **[nao verificado]**. `app/chamados/tests/test_c7_tela_admin_encerra.py:68,613–698`. |

A checagem foi feita em leitura, com um ensaio em memória do cálculo de instante e do leitor de decisões. Suíte ORM, mutantes executados, grafo aplicado e produção **[nao verificado]**. [nao verificado]

## 29/11 01:35 · sessao d482f2ed3a16 · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c6.** O Reabrir voltou ao corpo do detalhe e passou a contar pelo juiz de corrigíveis. Ainda pode **anunciar a contagem de uma disputa e reabrir outra**. O GET usa `.first()` com a ordenação do modelo, `-aberta_em`. O POST usa o juiz do fio, que desempata por `-pk`. Com duas abertas próprias empatadas, o detalhe pode contar uma resposta da menor PK e o POST reabrir duas da maior PK. A releitura sob trava confirma a eleição do POST, sem conferir a disputa exibida pelo GET. Há uma fixture com esse empate para o juiz do fio. Sua ocorrência em produção é **[nao verificado]**. `app/chamados/services/acoes_chamado.py:346`, `app/chamados/models.py:1969`, `app/chamados/services/fio.py:148`, `app/chamados/views.py:1414`, `app/chamados/services/acoes_disputa.py:112`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:272`.

## 1. BLOQUEIA do c5/ver1 e mordida do c6

As falhas Django abaixo são previstas por leitura **[nao verificado]**. Executei em memória os nove casos da catraca AST, os dois mutantes da catraca e a sonda de exceções do filtro. `app/chamados/tests/test_e4c_f5_selo_catraca.py:340`, `app/chamados/templatetags/chamados_tags.py:241`.

| Item | Veredito, mutante e asserção |
|---|---|
| Reabrir no título e contagem no detalhe | **SEM ACHADO para a posição e a contagem com uma disputa. BLOQUEIA para a eleição da disputa.** Devolver o formulário ao bloco `title` derruba `formulario.no_corpo`. Apagar `chamado.disputa_obj = disputa_aberta` derruba `len(formularios) == 1`. Trocar o argumento do juiz por `None` derruba o rótulo `apaga 1 resposta`. O teste tem uma única disputa, então o seletor paralelo atual passa por esse cenário. `app/templates/chamados/detalhe_local.html:5`, `:315`, `:322`, `app/chamados/services/acoes_chamado.py:350`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:391`, `:407`, `:413`. |
| Falha da contagem virava zero | **SEM ACHADO.** Reintroduzir `try/except RuntimeError: return 0` em torno do retorno derruba `assertRaisesMessage(RuntimeError, 'Contagem indisponível')`. A sonda em memória confirmou que a função atual propaga a exceção. `app/chamados/templatetags/chamados_tags.py:241`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:270`. |
| Origem do recibo | **SEM ACHADO.** Trocar `atos[-1].ato_em` por `_agora` ou `atos[0].ato_em`, reler a coluna antes do retorno, ou serializar `p.respondida_em` dá, respectivamente, `09:00`, `08:10`, `09:07` ou `09:05`, em vez de `09:01`. Cai a igualdade do JSON, que também é confrontado com a linha persistida de `CONFIRMA`. O c6 fortalece a prova da origem que já estava no escritor. `app/chamados/services/disputa_emissao.py:1567`, `:1572`, `:1619`, `app/api/views.py:2664`, `app/api/tests/test_responder_valor.py:59`, `:69`, `:91`, `:103`. |
| HTMX após o ato | **SEM ACHADO para o mutante do ver1.** Usar `_p` como `resposta_vigente` só no sucesso derruba `assertIsNot(tela, perg)`. O caso exige também a linha `RECUSA` com motivo e instante e o cartão pendente. O caso sem motivo exige prefetch, carimbo, os dois regimes e ausência de `RECUSA`. `app/chamados/views.py:402`, `:407`, `:528`, `app/chamados/tests/test_guard_s116_detalhe_local.py:100`, `:119`, `:134`, `:147`, `:152`. |
| HTML novo com Python legado | **SEM ACHADO para o fragmento simulado.** Retirar o `{% with folha_julga_pontualidade=folha_julga_pontualidade %}` e seu fechamento deixa sem vínculo o argumento do filtro. O teste exige resposta com carimbo, frase do espelho e formulário com `hx-target`. Retirar `and chamado.disputa_obj` derruba o GET de detalhe simulado com filtro novo e atributo removido. O filtro histórico de leitura confere com o blob. O teste renderiza o contexto histórico e usa o filtro histórico, com o restante do Python atual. `app/templates/chamados/partials/_pergunta_card.html:21`, `:56`, `:138`, `app/templates/chamados/detalhe_local.html:315`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:56`, `:70`, `:131`, `:141`, `fdbc1f782:app/chamados/views.py:404`. |
| Python novo com HTML legado/c2 | **SEM ACHADO para os estados dos parciais. BLOQUEIA a alegação de cobertura do detalhe histórico inteiro.** Publicar `lr.resposta = None` quando `tela.respondida` é falso derruba a comparação das duas ações da pergunta cega e o selo `✓ Validada 02/10 06:00` no c2. O teste troca apenas `_pergunta_card.html` e `modal_fio.html`. O `detalhe_local.html` histórico ainda chama o filtro dentro do `<title>`. `app/chamados/templatetags/chamados_tags.py:163`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:28`, `:165`, `:185`, `:192`, `app/chamados/tests/fixtures/rota_b_legacy/c2.json:65`, `:88`, `5bf72df5d:app/templates/chamados/detalhe_local.html:5`, `:21`. |
| Confirmação do modal | **SEM ACHADO.** Trocar só `devolve as perguntas ao colaborador` por `encerra as perguntas para o colaborador` derruba `assertIn` da frase completa, mesmo preservando a contagem e o histórico. `app/templates/chamados/partials/modal_fio.html:406`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:420`. |
| Catraca e selo da obra | **SEM ACHADO para os dois sítios da catraca. BLOQUEIA o selo global.** Condicionar a chamada do classificador a `perg.respondida_em` ou a composta a `self.pergunta.respondida_em` fez `assertEqual(vermelhos, [])` falhar em memória. A linha do c6 declara `juizes novos=0`, apesar da eleição paralela usada pelo novo contador. REDs nos pais e suíte Django inteira verde **[nao verificado]**. `app/chamados/tests/test_e4c_f5_selo_catraca.py:27`, `:340`, `:356`, `app/chamados/templatetags/chamados_tags.py:191`, `app/chamados/services/apresentacao_resposta.py:19`, `app/chamados/services/acoes_chamado.py:346`, `09aa95194c (mensagem do commit):12`, `CLAUDE.md:28`, `:62`, `:439`. |

## 2. Chamadores e risco de 500

| Caminho | Veredito |
|---|---|
| Detalhe sem disputa aberta | **SEM ACHADO.** O produtor atribui `None`. A guarda externa por `disputa_aberta` e a guarda interna por `chamado.disputa_obj` impedem a chamada. O GET normal publica o mesmo objeto nos dois lugares. `app/chamados/views.py:559`, `app/chamados/services/acoes_chamado.py:346`, `:413`, `app/templates/chamados/detalhe_local.html:270`, `:315`, `:322`. |
| Fio sem disputa, com fechada ou com re-render HTMX | **SEM ACHADO.** GET e re-renders montam os cartões pelo mesmo serviço. A tag só roda sob as guardas de presença e `.aberta`. Os outros chamadores diretos encontrados são testes que atribuem `self.d` antes da chamada. `app/chamados/views.py:899`, `:1404`, `app/chamados/services/fio.py:348`, `:363`, `:585`, `:635`, `app/templates/chamados/partials/modal_fio.html:124`, `:363`, `:404`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:252`, `:263`, `:270`. |
| HTMX de uma pergunta | **SEM ACHADO.** `_resp_card` renderiza `_pergunta_card.html`, que fica dentro do laço de perguntas no GET. A contagem fica no formulário irmão do detalhe. O fragmento não precisa de `chamado.disputa_obj`. `app/chamados/views.py:409`, `app/templates/chamados/detalhe_local.html:281`, `:322`, `fdbc1f782:app/chamados/views.py:404`. |
| Worker legado na janela | **SEM ACHADO de `AttributeError` nas combinações rastreadas.** Com HTML novo e montador antigo, a guarda oculta Reabrir no detalhe. O fio histórico já publica `disputa_obj`. Com Python c6 e HTML antigo do detalhe, o montador fornece o atributo, mas o formulário continua no título. **FILA** para o cruzamento integral. HTML antigo mais montador antigo mais filtro c6 levantaria `AttributeError` ao entrar no filtro. A sonda confirmou a exceção para atributo ausente. Essa combinação em serviço e qualquer HTTP 500 em produção ficam **[nao verificado]**. `app/templates/chamados/detalhe_local.html:315`, `app/chamados/services/acoes_chamado.py:350`, `app/chamados/templatetags/chamados_tags.py:242`, `fdbc1f782:app/chamados/services/acoes_chamado.py:345`, `fdbc1f782:app/chamados/services/fio.py:362`, `fdbc1f782:app/templates/chamados/detalhe_local.html:21`, `CLAUDE.md:90`. |

## 3. Escritores e leitores de `disputa_obj`

| Sítio | Significado |
|---|---|
| **BLOQUEIA — escritor do detalhe** | `acoes_chamado.py:350` publica a aberta **própria do container**, ou `None`. O detalhe usa a presença do atributo e o filtro conta a disputa publicada. `app/chamados/services/acoes_chamado.py:346`, `:350`, `app/templates/chamados/detalhe_local.html:315`, `:322`, `app/chamados/templatetags/chamados_tags.py:242`. |
| **BLOQUEIA — diferença para o escritor do fio** | `fio.py:363` publica a **disputa do cartão**. Pode ser a aberta própria, a aberta eleita por pergunta que aponta para o chamado, uma fechada histórica ou `None`. Com uma aberta só por destino, o fio tem disputa e o detalhe tem `None`. `app/chamados/services/fio.py:146`, `:335`, `:348`, `:363`, `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:123`, `:133`. |
| **SEM ACHADO — leitores do fio quanto à guarda** | `fio_colaborador.html` e `_card_atendimento.html` leem presença, PK e abertura para cores. O atendimento usa a PK no pedido de correção, autorizado pelo montador para disputa aberta. O modal também lê motivos, fechamento e contador administrativo. A tag lê a PK para cache por disputa durante o render. `app/templates/chamados/fio_colaborador.html:164`, `:169`, `app/templates/chamados/partials/_card_atendimento.html:10`, `:199`, `:206`, `app/chamados/services/fio.py:478`, `app/templates/chamados/partials/modal_fio.html:76`, `:124`, `:363`, `:415`, `app/chamados/templatetags/chamados_tags.py:248`. |
| **SEM ACHADO — `core/juizes.py`** | As duas ocorrências registram impressões textuais de leitores em `PENDENTES`. `_p` monta metadados. `app/core/juizes.py:380`, `:385`, `:820`, `:826`. |

## 4. Classes de reprovação

- **BLOQUEIA — segundo juiz, derivação paralela e campo com dois significados.** A contagem delega a `perguntas_corrigiveis`. A divergência está na seleção da disputa que entra nesse juiz. `app/docs/JUIZES.md:43`, `app/chamados/services/acoes_chamado.py:346`, `app/chamados/services/fio.py:120`, `:148`, `app/chamados/templatetags/chamados_tags.py:242`, `app/chamados/views.py:1414`.
- **SEM ACHADO — segundo escritor persistente.** São duas atribuições em memória de `disputa_obj`. O POST continua executando a reabertura pela porta sob trava. `app/chamados/services/acoes_chamado.py:350`, `app/chamados/services/fio.py:363`, `app/chamados/views.py:1444`.
- **FILA — relógio fora da borda. SEM ACHADO — relógio solto nos testes novos.** O recibo captura o ato sob trava. O HTMX lê a data civil depois da ação e os GETs deixam a leitura a cargo do juiz. A virada entre ato e render fica **[nao verificado]**. API e fixtures novas fixam o instante e o fuso. `app/chamados/services/disputa_emissao.py:1489`, `:1572`, `app/chamados/views.py:408`, `:939`, `app/chamados/services/acoes_chamado.py:426`, `app/chamados/juizes.py:2110`, `app/api/tests/test_responder_valor.py:57`, `app/chamados/tests/_fixture_rota_b.py:17`, `:51`.
- **FILA — `except` e fallback herdados.** O filtro de Reabrir perdeu ambos. A classificação ainda converte exceção em ausência de alerta e frase. A contagem pode passar pelo `pergunta_viva`, que tem um ramo que registra a exceção e devolve `False`. A guarda do detalhe na janela de deploy oculta o botão. `app/chamados/templatetags/chamados_tags.py:197`, `:241`, `app/chamados/juizes.py:1586`, `:1596`, `:1855`, `app/templates/chamados/detalhe_local.html:314`.
- **BLOQUEIA — mordida sobre o alvo do Reabrir.** O caso novo discrimina uma pergunta corrigível de uma pendente na mesma disputa. Falta confrontar a contagem exibida e o alvo do POST quando duas abertas próprias empatam. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:391`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:272`, `app/chamados/views.py:1447`.

## 29/11 01:32 · sessao 0352166f0127 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

A c4 está implementada na cópia. O POST entrega a seleção à porta, que lê o relógio dentro do `atomic`, depois de adquirir a trava compartilhada com a reabertura. A seleção C6, o carimbo e a consulta final ao C7 usam o mesmo instante. Se a seleção contém uma `REABERTURA` com instante adiantado, o ato acompanha esse instante e o PK do `SILENCIO` desempata a ordem. `chamados/views_disputa_admin.py:73`, `chamados/models.py:2241`, `chamados/models.py:2269`, `chamados/models.py:2289`, `chamados/models.py:2315`, `chamados/models.py:4684`

O HEAD `9e5055702` traz os testes da c3. Reaproveitei o código da cura c3 v2, `eccce77eb`, nos caminhos autorizados. A execução ORM deste checkout depende de o Code integrar a `0057` existente, que está nessa revisão Git. `chamados/models.py:1996`, `eccce77eb:app/chamados/migrations/0057_disputa_selecao_do_fechamento.py:14`

| Bloqueante | Cura | RED em `chamados/tests/test_c7_tela_admin_encerra.py` | Mutante e motivo da falha |
|---|---|---|---|
| 1 · Instante sob a trava | `chamados/models.py:2269` | `test_silencio_fica_depois_da_reabertura_entre_o_post_e_a_trava`, linha 688 | Antecipar `_tz.now()` para antes da trava. O carimbo fica no instante da reabertura em vez do instante lido após a trava. Na c3 v2, o carimbo antecede a reabertura. |
| 1 · Reabertura adiantada | `chamados/models.py:4684` | `test_silencio_respeita_a_reabertura_lida_com_instante_adiantado`, linha 694 | Usar apenas o relógio sob a trava. `SILENCIO.ato_em` fica anterior à `REABERTURA` já lida. |
| 2 · `chave_carimbadas` | `chamados/models.py:2164`, `chamados/models.py:2322` | `test_reenvio_da_selecao_mista_compara_o_post_que_fechou`, linha 535 | Gravar `sorted(carimbadas)` no lugar de `selecao`. Persiste `[B]` para o POST `[A,B]`. |
| 2 · `sem_zerar` | `chamados/models.py:2549`, `chamados/models.py:2575` | `test_reabertura_admin_zera_a_selecao_persistida`, linha 562, e `test_reabertura_sistema_zera_a_selecao_persistida`, linha 569 | Retirar o campo de `update_fields` em cada reabertura. A disputa volta aberta com `[A]` ainda persistido. |
| 2 · `sem_refresh` | `chamados/models.py:2253` | `test_reenvio_na_mesma_instancia_usa_a_selecao_relida_sob_a_trava`, linha 466 | Retirar só a seleção do `refresh_from_db`. O primeiro envio retorna `FECHADA_POR_OUTRO` e o segundo levanta `RecusaDaPorta` onde deveria retornar `REENVIO_IDENTICO`. |

**Quem escreve e quem lê**

- **`ato_em`**. `fechar` registra `SILENCIO` com o instante de `materializada_em`. `reabrir_para_correcao` registra `REABERTURA`. A tarefa do dia lê por `ato_em, pk` e interpreta o último ato visível. `chamados/models.py:2289`, `chamados/models.py:4731`, `chamados/services/disputa_emissao.py:1695`, `chamados/services/tarefa_do_dia.py:158`, `chamados/services/tarefa_do_dia.py:387`
- **Seleção**. A view lê `POST.getlist('perguntas')`. `fechar` normaliza e grava os IDs escolhidos, `_ja_fechada` lê a seleção para decidir o reenvio e as duas portas de reabertura a limpam. `chamados/views_disputa_admin.py:76`, `chamados/models.py:2164`, `chamados/models.py:2166`, `chamados/models.py:2322`, `chamados/models.py:2549`, `chamados/models.py:2575`

**Verificação e fora da entrega.** `git diff --check`, compilação em memória, teste AST da view e as três checagens do selo de relógio passaram. Os ensaios com dublês reproduziram os motivos de falha da base e dos mutantes. A certificação ORM dos REDs, a suíte inteira, o Opus e a conferência do grafo ficam com o Code **[nao verificado]**. `chamados/tests/test_c7_tela_admin_encerra.py:466`, `chamados/tests/test_c7_tela_admin_encerra.py:535`, `chamados/tests/test_c7_tela_admin_encerra.py:688`, `chamados/tests/test_c7_tela_admin_encerra.py:729`, `core/tests/test_selo_teste_sem_relogio.py:66`

O diff se limita a `chamados/models.py`, `chamados/juizes.py`, `chamados/views_disputa_admin.py` e ao teste C7. A 0057, os testes E4D, os arquivos vedados, o texto do formulário e a corrida herdada da instância já fechada ficaram fora. Incidência em produção **[nao verificado]**. `chamados/models.py:2176`, `templates/chamados/disputa_admin.html:19`, `chamados/tests/test_c7_tela_admin_encerra.py:466`

## 29/11 01:30 · sessao ac604154e3ce · E4D-CONTRATO-ROTA-B · construtor · origem=Code

O **Reabrir** saiu do `<title>` e passou para o corpo do detalhe, no cartão da disputa. O GET publica em `chamado.disputa_obj` a disputa que já carregou. O filtro usa essa disputa para contar o conjunto de `perguntas_corrigiveis`, que a porta de reabertura também consulta. Se o juiz falhar, o erro sobe. Durante a troca de workers, o HTML novo só mostra o formulário quando o GET já entrega `disputa_obj`. [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:314), [GET](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346), [Filtro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:229), [POST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:1414) [nao verificado]

### BLOQUEIA → cura → RED → mutante

Cada edição abaixo é um mutante independente. A última coluna indica a falha esperada no teste Django **[nao verificado]**, salvo as sondas em memória registradas abaixo. [nao verificado]

| BLOQUEIA | Cura e teste | Mutante de 1–3 linhas e falha esperada | [nao verificado]
|---|---|---|
| Formulário de Reabrir no título e contagem errada | O teste exige um único formulário no corpo, o endereço fora do título e `1` no rótulo e na confirmação, com uma pergunta respondida e outra pendente. [Template](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:315), [Teste](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:391) | Trocar a condição do formulário por `{% if False %}` faz o formulário desaparecer. Apagar `chamado.disputa_obj = disputa_aberta` também faz o formulário desaparecer. Trocar `chamado.disputa_obj` por `None` na chamada ao juiz faz a contagem cair para `0`. [Produtor](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:350), [Contagem](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:242) | [nao verificado]
| Falha da contagem convertida em zero | O teste exige que o `RuntimeError` do juiz chegue ao chamador. [Teste](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:270) | Envolver o `return` em `try` e acrescentar `except RuntimeError: return 0`. O teste deixa de receber a exceção. [Filtro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:242) | [nao verificado]
| Recibo pode ler o relógio, a instância ou a projeção | O POST exige `09:01Z`, instante da linha persistida para `CONFIRMA`. A fixture distingue o ato anterior (`08:10Z`), o relógio (`09:00Z`), a instância alterada (`09:05Z`) e a projeção relida (`09:07Z`). [Teste](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/api/tests/test_responder_valor.py:59) | Trocar `atos[-1].ato_em` por `_agora` ou `atos[0].ato_em` devolve a hora errada. Trocar a captura por `None` e reler `respondida_em` antes do retorno devolve `09:07Z`. Trocar a serialização por `p.respondida_em.isoformat()` devolve `09:05Z`. Retornar `(True, None)` impede a serialização. [Captura](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/disputa_emissao.py:1572), [Retorno](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/disputa_emissao.py:1619), [API](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/api/views.py:2664) | [nao verificado]
| HTMX provava apenas o erro | Com motivo vazio, o teste exige resposta atual, prefetch, adaptador, os dois regimes e ausência de `RECUSA`. Com motivo preenchido, exige o ato com motivo e instante, o adaptador e o cartão pendente. [Erro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_guard_s116_detalhe_local.py:100), [Sucesso](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_guard_s116_detalhe_local.py:134) | Atribuir `_p` a `resposta_vigente` somente no sucesso falha na identidade do adaptador. Executar a atribuição atual somente no sucesso falha na exigência do adaptador no erro. [HTMX](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:402) | [nao verificado]
| HTML novo com Python legado | O teste renderiza o fragmento com `perg` e `pode_agir`, executa o filtro histórico com suas guardas e exige resposta, carimbo e formulário de validação. O GET legado simulado também verifica a ausência de Reabrir enquanto faltar `disputa_obj`. [Filtro histórico](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/fixtures/rota_b_legacy/leitura_da_resposta.py.txt:18), [GET](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:131), [Fragmento](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:141) | Remover o `{% with folha_julga_pontualidade=folha_julga_pontualidade %}` e seu fechamento deixa o argumento do filtro sem vínculo no fragmento. Remover `and chamado.disputa_obj` da condição do detalhe faz o GET simulado chamar a contagem sem a disputa publicada. [Cartão](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/_pergunta_card.html:21), [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/detalhe_local.html:315) | [nao verificado]
| Python novo com HTML legado e c2 | O teste cruza perguntas pendentes nos dois HTMLs, exige os controles da pergunta cega e confere no modal c2 o selo de validação sem resposta. [Teste](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:165) | Publicar `'resposta': tela.leitura.resposta if tela.respondida else None` apaga no c2 os sinais de pendência, os controles da pergunta cega e o selo de validação. [Filtro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:162), [HTML c2](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/fixtures/rota_b_legacy/c2.json:65) | [nao verificado]
| Modal aceitava a frase de efeito invertida | O teste exige que a confirmação diga que as perguntas voltam ao colaborador e que a resposta fica no histórico. [Teste](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_ui_resposta_diz_o_que_e.py:391) | Trocar apenas “devolve as perguntas ao colaborador” por “encerra as perguntas para o colaborador” falha na confirmação, mesmo preservando a contagem e o histórico. [Modal](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/modal_fio.html:406) | [nao verificado]
| Catraca apontava para o filtro antigo | O selo agora examina `_classificacao_para_tela` e `RespostaParaTela.leitura` pelo nome qualificado. [Registro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4c_f5_selo_catraca.py:27), [Selo](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4c_f5_selo_catraca.py:340) | No classificador, condicionar a chamada a `perg.respondida_em`. No adaptador, condicionar a composta a `self.pergunta.respondida_em`. O selo apontou a leitura crua em cada mutante executado em memória. [Classificador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:191), [Adaptador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/apresentacao_resposta.py:19) |

### Quem escreve e quem lê

| Campo ou valor | Escritor ou produtor → leitores |
|---|---|
| `disputa_aberta`, `chamado.disputa_obj`, `n` e `n_apaga` | O GET carrega a disputa pela FK cujo reverso é `disputa_origem`. Detalhe e fio publicam `disputa_obj` em memória. O filtro conta o conjunto do juiz e o modal reutiliza a contagem por disputa durante o render. Rótulos e confirmações leem o número. O POST consulta o conjunto novamente sob trava. [Relação](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/models.py:1914), [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:346), [Fio](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:363), [Contagem](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:241), [Trava](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_disputa.py:105) |
| `resposta_colab`, `respondida_em`, `validada_em`, `validada_por`, `recusa_motivo` e `ato_em` | A resposta humana escreve o par e limpa a validação anterior. A porta de validação grava seu carimbo. A recusa grava o motivo e chama o lote que limpa a resposta e a validação. `DecisaoPergunta.registrar` persiste os atos e devolve as linhas. A composta lê a trilha e o texto projetado. O core lê o `ato_em` da linha devolvida e a API serializa esse recibo. [Resposta](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/disputa_emissao.py:1531), [Validação](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/validacao.py:164), [Recusa](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/validacao.py:1016), [Limpeza](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/disputa_emissao.py:1665), [Registro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/models.py:4823), [Composta](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/models.py:4661), [API](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/api/views.py:2653) |
| `resposta_vigente`, `lr.resposta`, `lr.respondida`, `classificacao`, `impl`, `fr` e contexto HTMX | Detalhe, fio e HTMX anexam o adaptador. Ele lê a composta e o C21. `leitura_da_resposta` publica as duas formas do contrato e `_classificacao_para_tela` chama o classificador existente. `_resp_card` entrega pergunta, permissão, regime e toast. Os cartões atuais e históricos consomem esses valores. [Detalhe](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/acoes_chamado.py:368), [Fio](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/fio.py:444), [Adaptador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/apresentacao_resposta.py:19), [Filtro](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:147), [HTMX](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/views.py:407), [Cartão](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/_pergunta_card.html:56) |

**LEI-AKITA para o c6.** Padrão `Single Source of Truth`, zero juízes novos. As origens são `RespostaParaTela.leitura` para a apresentação, `leitura_da_resposta` para a publicação dos dois contratos, a captura da linha devolvida por `DecisaoPergunta.registrar` para o recibo e `perguntas_corrigiveis` para a contagem. As testemunhas, os leitores e os REDs são os da tabela. [Adaptador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/apresentacao_resposta.py:19), [Contrato](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/templatetags/chamados_tags.py:147), [Recibo](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/disputa_emissao.py:1567), [Juiz de Reabrir](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/juizes.py:1855)

**Verificação e limites.** Passaram a compilação Python, `git diff --check` e a comparação dos quatro templates e do filtro histórico com os blobs da cópia. As sondas sem Django localizaram o formulário no título em c5 e no bloco `content` em c6, confirmaram a propagação do erro em c6 e exercitaram os nove casos AST da catraca e seus dois mutantes. A suíte Django, os REDs nos pais e os demais mutantes ficam **[nao verificado]**. A configuração da suíte usa PostgreSQL e o brief veda banco. A certificação cabe ao Code e ao opus. [Fixtures](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:31), [Selo AST](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/tests/test_e4c_f5_selo_catraca.py:340), [Configuração CI](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/config/settings/ci.py:6) [nao verificado]

Ficaram fora o C7 em voo, as migrations, o motor e as operações vedadas no brief. A execução do worker histórico inteiro, o dado de produção, a virada de dia e a contagem de consultas do modal ficam **[nao verificado]**. Os itens de fila do ver1 sobre dropdowns, aviso AM/PM, interface ORM do adaptador e texto do explicador seguem fora do c6. [Rótulos](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/models.py:4008), [Aviso AM/PM](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/templates/chamados/partials/_pergunta_card.html:65), [Interface do adaptador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/apresentacao_resposta.py:14), [Explicador](/home/ronald/wt-codex-e4d-contrato-rota-b-010240/app/chamados/services/explicador.py:107)

## 29/11 01:18 · sessao 2482a90b6495 · E4D-CONTRATO-ROTA-B · verificador · origem=Code

**BLOQUEIA o c5.** O teste de **Reabrir** no detalhe procura um formulário emitido dentro de `<title>` e espera uma contagem que o GET não fornece ao filtro. Os testes de deploy exercitam os GETs com respostas de hora, mas deixam de fora o HTMX do worker legado e os estados sem resposta do HTML c2. O verde da inteira, os REDs nos pais e o placar de mutantes executados ficam **[nao verificado]**. `app/templates/base.html:7`, `app/templates/chamados/detalhe_local.html:5`, `app/chamados/services/acoes_chamado.py:411`, `app/chamados/templatetags/chamados_tags.py:241`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:96`, `CLAUDE.md:28`, `CLAUDE.md:439`.

## 1. Mordida por sítio

Os mutantes abaixo são alterações independentes de 1–3 linhas. “Sobrevive” indica que as asserções auditadas deixam a alteração passar por inspeção estática. A sobrevivência na inteira é **[nao verificado]**.

| Sítio | Veredito e mutante sobrevivente |
|---|---|
| `RespostaParaTela` e os dois cartões | **FILA.** Os casos com `DEVOLUCAO` e `RECUSA` distinguem a composta da coluna. O render exige `P` às `05:20` nos dois cartões e o teste tipado distingue o rótulo da projeção do rótulo do ato. Sobrevive devolver `self.resposta_colab` diretamente em `resposta_display` só para `posto_dropdown` e `escala_dropdown`. O c5 verifica o rótulo tipado apenas para `escolha`; perderia o nome do posto ou da escala no detalhe. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:270`, `:292`, `:314`, `:331`, `app/chamados/services/apresentacao_resposta.py:39`, `app/chamados/models.py:4008`. |
| `_classificacao_para_tela` e o filtro | **FILA.** O c5 exige uma chamada ao classificador ao ler os dois contratos, nenhuma ao ler somente `respondida` e nenhuma após recusa. Sobrevive inserir `if _impl: _cl = {**_cl, 'ampm': False}` depois de calcular `_impl`. O alerta, `impl.resp`, `fr.alerta` e os controles continuam iguais para as asserções. O aviso específico de troca AM/PM some dos cartões. `app/chamados/templatetags/chamados_tags.py:155`, `:191`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:350`, `:371`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:121`, `app/templates/chamados/partials/_pergunta_card.html:65`, `app/templates/chamados/partials/modal_fio.html:294`. |
| Entrada `com_recibo`, escritor e API | **BLOQUEIA a prova da origem do recibo.** O teste distingue o ato anterior, o ato deste POST e a instância alterada em memória. Sobrevive trocar a captura em `:1572` por `instante_resposta = None` e, antes do retorno, reler `respondida_em` do banco se `com_recibo`. A sonda do teste altera só a instância, então a releitura ainda dá `09:00`. Fora da transação do ato, essa releitura pode devolver o instante de outra resposta. Um mutante ainda menor, `atos[-1].ato_em` → `_agora`, também passa: `RESPOSTA` conserva o instante recebido pela porta. `app/api/tests/test_responder_valor.py:59`, `app/chamados/services/disputa_emissao.py:1489`, `:1531`, `:1567`, `:1619`, `:1628`, `app/chamados/models.py:4732`, `app/api/views.py:2653`. |
| Contexto HTMX | **BLOQUEIA a prova do fragmento depois do ato.** O teste exige o prefetch, o adaptador e os dois regimes, mas usa motivo vazio. Sobrevive trocar o adaptador por `_p` só quando `tipo == 'sucesso'`. O c5 entra em `erro`. Os testes anteriores de sucesso conferem fragmento, ID e canal do toast, sem exigir os carimbos da composta. `app/chamados/views.py:402`, `:407`, `:511`, `:528`, `app/chamados/services/acoes_disputa.py:94`, `app/chamados/tests/test_guard_s116_detalhe_local.py:100`, `app/chamados/tests/test_selo_porta_recusa.py:201`, `:227`. |
| HTML novo + Python legado | **BLOQUEIA a cobertura da janela.** Sobrevive retirar o `{% with folha_julga_pontualidade=folha_julga_pontualidade %}` do cartão e seu fechamento. Os GETs simulados mantêm essa chave. O HTMX de `fdbc1f782` entrega só `perg` e `pode_agir` e perde o vínculo que permite resolver o argumento do filtro. A simulação ainda troca o filtro por uma versão que omite as guardas de texto vazio, classificação ausente e exceção do filtro histórico. Os quatro templates armazenados ou reconstruídos conferem byte a byte com os respectivos blobs. `app/templates/chamados/partials/_pergunta_card.html:20`, `:56`, `:138`, `fdbc1f782:app/chamados/views.py:397`, `fdbc1f782:app/chamados/templatetags/chamados_tags.py:161`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:28`, `:53`, `:63`, `:129`. |
| Python novo + HTML legado/c2 | **BLOQUEIA a cobertura da janela.** Sobrevive publicar `'resposta': tela.leitura.resposta if tela.respondida else None`. O teste direto lê `lr.respondida`, `impl` e `fr`. Os cruzamentos só usam perguntas respondidas. O HTML c2 usa `lr.resposta` como presença da leitura e para o selo de validação sem resposta. Esse mutante apagaria o selo e a guarda de pergunta cega no c2. `app/chamados/templatetags/chamados_tags.py:162`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:361`, `:377`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:96`, `:136`, `app/chamados/tests/fixtures/rota_b_legacy/c2.json:56`, `:82`. |
| Reabrir renderizado | **BLOQUEIA.** O detalhe tem um único formulário, dentro do bloco `title`. A sonda em memória com `FormulariosRotaB` encontrou zero formulários em `<title>` e um no corpo. Mesmo com parser permissivo, o filtro do detalhe cai em `0`: procura `chamado.disputa_obj` ou `chamado.disputa`, enquanto o GET entrega `disputa_aberta` no contexto e a relação do modelo se chama `disputa_origem`. No modal, sobrevive trocar “Isto devolve as perguntas ao colaborador” por “Isto encerra as perguntas para o colaborador”, preservando `as 1 resposta(s)` e `Respostas anteriores.`. São os dois trechos positivos que o teste exige nessa confirmação. `app/templates/base.html:7`, `:336`, `app/templates/chamados/detalhe_local.html:5`, `:21`, `app/chamados/tests/_fixture_rota_b.py:62`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:383`, `app/chamados/services/acoes_chamado.py:411`, `app/chamados/models.py:1914`, `app/chamados/templatetags/chamados_tags.py:241`, `app/templates/chamados/partials/modal_fio.html:406`. |

**FILA nos demais sítios do diff.** O teste c4 morde a volta de `acao` no ramo puro `admin_validar`. A volta de `<strong>VALIDAR</strong>` no cabeçalho do modal, da instrução na evidência física, ou do texto de ação fora de `pt.aceita` fica fora das asserções novas. O teste do explicador que entra em `aguarda_validacao` confere estado e dono, deixando a frase livre. `app/chamados/services/desenlace.py:89`, `app/chamados/tests/test_desenlace.py:12`, `app/templates/chamados/partials/modal_fio.html:119`, `:136`, `:480`, `app/templates/chamados/partials/_pergunta_card.html:40`, `app/chamados/tests/test_explicador_disputa.py:58`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:103`.

## 2. Relógio, ordem e fixture vazia

- **SEM ACHADO nos 11 casos novos quanto a relógio solto ou dependência da ordem entre métodos.** A API congela o instante, os outros casos usam `relogio_rota_b`, e o fuso é fixado na autenticação da fixture. Os subcasos de deploy gravam a hora de cada rodada antes do GET. O `timezone.now()` de `_montar` pertence aos testes antigos do Guard S116. `app/api/tests/test_responder_valor.py:57`, `app/chamados/tests/_fixture_rota_b.py:17`, `:51`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:189`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:90`, `:96`, `app/chamados/tests/test_guard_s116_detalhe_local.py:35`, `:99`.
- **BLOQUEIA a alegação de cobertura dos ramos.** As asserções positivas de hora, frase e formulário impedem que os cenários felizes passem com cartão vazio. O HTMX novo exercita a recusa do **pedido**, antes de registrar `RECUSA`. A fixture de deploy nasce com texto e instante e jamais os limpa. O parser de Reabrir exige exatamente um formulário, então a ausência no detalhe produz erro no desempacotamento ou, com parser permissivo, falha na contagem. `app/chamados/tests/_fixture_rota_b.py:45`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:103`, `app/chamados/tests/test_guard_s116_detalhe_local.py:101`, `app/chamados/services/validacao.py:955`, `:1020`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:392`.

## 3. Quem escreve e quem lê

| Campo ou valor | Escritor ou produtor → leitores |
|---|---|
| `resposta_colab`, `respondida_em`, `validada_em`, `validada_por` na projeção | Resposta humana grava o par e limpa a validação anterior. Resposta automática e reparo pela trilha têm portas próprias. A validação grava pela sua porta, o carimbo de sistema escreve os campos que lhe cabem e recusa/reabertura limpam pelo lote. `registrar` persiste a projeção quando recebida. Leem a projeção `composta` para o texto, `leitura` para o passivo, a face SQL de respondida para a seleção e a auditoria do par para comparar coluna e ato. `app/chamados/services/disputa_emissao.py:1531`, `:1665`, `:1762`, `:1798`, `app/chamados/services/validacao.py:164`, `:310`, `:388`, `:1020`, `app/chamados/models.py:3479`, `:3674`, `:4562`, `:4625`, `:4661`, `:4823`, `app/chamados/juizes.py:1676`. |
| `decisoes`, `ato`, `ato_em`, `ato_texto`, `ato_por`, `resposta_mantem_validacao` e fotos anteriores | O core monta `RESPOSTA` sob trava. Validação e recusa/reabertura montam seus atos. `DecisaoPergunta.registrar` insere e devolve as linhas. `_reduzir` lê a sequência para os carimbos vigentes, `respostas_anteriores` lê o histórico do modal, e o core lê `atos[-1].ato_em` para o recibo. `app/chamados/services/disputa_emissao.py:1489`, `:1567`, `:1699`, `app/chamados/services/validacao.py:176`, `app/chamados/models.py:3983`, `:4577`, `:4827`, `:4844`, `app/templates/chamados/partials/modal_fio.html:207`. |
| `resposta_vigente`, `respondida`, `resposta_display`, `pk`, `tipo_resposta`, `opcoes`, `motivo`, `pergunta`, `data_evento`, `chamado_destino` | A emissão passa os campos da pergunta a `PerguntaDisputa.abrir`. Detalhe, fio admin e HTMX anexam o adaptador em memória. O adaptador lê a composta e o C21. O detalhe lê o rótulo via `fget` com o texto da composta, o modal lê esse texto diretamente, e o `resposta_display` normal lê o texto do ato para API, atendimento e follow-up. Tipo e opções também são lidos pela guarda do POST. `app/chamados/services/disputa_emissao.py:851`, `:1440`, `:1606`, `app/chamados/services/acoes_chamado.py:366`, `app/chamados/services/fio.py:444`, `app/chamados/views.py:407`, `app/chamados/services/apresentacao_resposta.py:14`, `:19`, `:39`, `app/core/juizes.py:313`, `app/chamados/models.py:3975`, `:4002`, `app/templates/chamados/partials/_pergunta_card.html:35`, `app/templates/chamados/partials/modal_fio.html:219`, `app/templates/chamados/partials/_card_atendimento.html:106`, `app/api/views.py:1164`, `:2580`. |
| `lr.resposta`, `lr.respondida`, `classificacao`, `impl`, `fr`, `folha_julga_pontualidade` | O filtro publica os dois formatos. `classificar_resposta_validacao` produz `classe`, `resp`, `esperada`, `delta_min`, `ampm`, `sinal_min` e `tipo` no caminho de hora. `frase_da_resposta` produz frase, consequência e rótulo. O regime vem dos montadores GET/HTMX, que consultam escala, fábrica CCT e a tabela do motor. Os cartões leem esses resultados; o c2 também lê `lr.resposta`. `app/chamados/templatetags/chamados_tags.py:147`, `:191`, `app/chamados/juizes.py:2030`, `:2081`, `:2136`, `app/ponto/calculador/regras.py:593`, `:608`, `app/chamados/rotulos.py:114`, `app/chamados/services/acoes_chamado.py:424`, `app/chamados/services/fio.py:602`, `app/chamados/views.py:408`, `:939`, `app/templates/chamados/partials/_pergunta_card.html:56`, `app/templates/chamados/partials/modal_fio.html:284`, `app/chamados/tests/fixtures/rota_b_legacy/c2.json:82`. |
| `com_recibo`, `exige_viva`, `ja_respondida`, `resultado`, JSON e envelope HTMX | A API produz os argumentos e serializa `status`, `pergunta_id` e `respondida_em` do retorno. `models` reexporta a entrada que liga o veto da absorção. Web e declaração de hora leem `(ok, erro)` pelo padrão sem recibo. Correção administrativa chama o escritor direto. Os cartões emitem `pergunta_id`, `acao`, `recusa_motivo` ou `confirmar_implausivel`; as cascas leem o POST, chamam as portas e `_resp_card` publica `perg`, `pode_agir`, regime e `HX-Trigger.showToast`. Consumidor externo do JSON **[nao verificado]**. `app/api/views.py:2637`, `:2653`, `app/chamados/models.py:5087`, `app/chamados/views.py:394`, `:415`, `:511`, `:528`, `:1288`, `app/chamados/services/disputa_emissao.py:1511`, `:1622`, `app/chamados/services/acoes_disputa.py:23`, `:95`, `:442`, `app/chamados/services/declaracao_texto.py:447`, `:729`, `app/templates/chamados/partials/_pergunta_card.html:83`, `:124`, `app/templates/chamados/partials/modal_fio.html:298`. |
| `n`/`n_apaga`, disputa, histórico e confirmações | `perguntas_corrigiveis` produz o conjunto; filtro e tag contam. O fio anexa `disputa_obj` pela eleição do fio. O POST reelege e reapura o conjunto sob trava antes de `reabrir_para_correcao`. Os templates escrevem os atributos da confirmação e o diálogo os consome. A falta do elo no detalhe está no item 1. `app/docs/JUIZES.md:43`, `:102`, `app/chamados/services/fio.py:120`, `:363`, `app/chamados/juizes.py:1855`, `app/chamados/templatetags/chamados_tags.py:241`, `:251`, `app/chamados/services/acoes_disputa.py:105`, `app/chamados/views.py:1414`, `:1447`, `app/chamados/services/disputa_emissao.py:1699`, `app/templates/chamados/detalhe_local.html:21`, `app/templates/chamados/partials/modal_fio.html:403`, `app/templates/core/_dialogo.html:228`, `:251`. |
| Estado de aplicação, evidência, pendência, datas, propostas e textos | Materialização produz `estado_aplicacao` e grava `pendencia_admin`/`recusa_motivo`; o detalhe e o fio adaptam a testemunha. O detalhe monta `evid_hora_tentativa` e `evid_batidas`. `data_do_fato_de` fornece o dia e a divergência; a validação grava a conferência. `propostas_do_chamado` produz `pt.aceita`, hora, tipo, dia, marco, texto e ID do follow-up. O fio anexa propostas, explicação, `todas_respondidas` e desenlace; o modal consome. `app/chamados/services/materializacao.py:896`, `:1482`, `app/chamados/templatetags/chamados_tags.py:133`, `app/chamados/services/acoes_chamado.py:367`, `app/chamados/services/fio.py:40`, `:409`, `:469`, `:478`, `:542`, `app/chamados/services/validacao.py:1085`, `:1091`, `app/chamados/services/declaracao_texto.py:660`, `app/chamados/services/explicador.py:107`, `app/templates/chamados/partials/_pergunta_card.html:38`, `:46`, `app/templates/chamados/partials/modal_fio.html:117`, `:128`, `:165`, `:227`, `:371`, `:473`. |

**FILA documental.** O intervalo também traz alterações de fila, avais e relato. `hook_stop_fila1` lê o marcador de ordem e `rc_sem_colher` lê o relato. Esses registros não demonstram o resultado do c5. `app/docs/BACKLOG.md:8`, `:1935`, `:2225`, `app/docs/PROMPTS.md:3263`, `app/docs/RELATO.md:15588`, `bin/hook_stop_fila1.py:247`, `bin/rc_sem_colher.py:101`.

## 4. Classes que já reprovaram obra

- **SEM ACHADO — segundo juiz e segundo escritor persistente.** O adaptador chama a composta e C21. A classificação delega ao classificador existente. O recibo lê o retorno do `registrar`, e as três atribuições de `resposta_vigente` são de apresentação. O `__getattr__` expõe `save` e demais métodos ORM, **FILA** de interface. `app/docs/JUIZES.md:38`, `:102`, `app/chamados/services/apresentacao_resposta.py:14`, `:19`, `app/chamados/templatetags/chamados_tags.py:191`, `app/chamados/services/disputa_emissao.py:1567`, `app/chamados/models.py:4823`.
- **FILA — relógio.** O recibo usa o instante do ato sob trava. O HTMX lê `localdate()` na view depois da ação e injeta `data=hoje`. Os GETs ainda deixam o juiz ler o próprio relógio sob demanda. O teste fixa uma única data civil e deixa a virada entre ação e render **[nao verificado]**. `app/chamados/services/disputa_emissao.py:1526`, `:1572`, `app/chamados/views.py:408`, `:939`, `app/chamados/services/acoes_chamado.py:424`, `app/chamados/juizes.py:2110`, `app/chamados/tests/test_guard_s116_detalhe_local.py:99`, `app/docs/PLANO-PADROES.md:97`.
- **FILA — fonte única, dois significados e fallback.** `resposta_display` tem duas fontes de texto, divergência que o próprio teste demonstra. O segundo valor de `(ok, resultado)` carrega erro, `None` ou instante conforme estado e opção. A frase `Resposta aguardando decisão.` é escrita no explicador e repetida literalmente no modal, que ignora `it.acao` nesse ramo. O `except` da classificação é herdado. São novos os defaults de template e a construção local do adaptador, sem retirada demonstrada **[nao verificado]**. `app/chamados/models.py:4005`, `app/chamados/services/apresentacao_resposta.py:39`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:331`, `app/chamados/services/disputa_emissao.py:1475`, `app/chamados/services/explicador.py:109`, `:197`, `app/templates/chamados/partials/modal_fio.html:160`, `:480`, `app/chamados/templatetags/chamados_tags.py:151`, `:197`, `fdbc1f782:app/chamados/templatetags/chamados_tags.py:177`.
- **BLOQUEIA — selo/RED sem mordida suficiente.** O detalhe de Reabrir falha antes de verificar a retirada da frase. A catraca anterior ainda lista `leitura_da_resposta`, enquanto a classificação passou para `_classificacao_para_tela` e a leitura foi delegada ao adaptador. O teste de uma chamada ao classificador mede chamadas, e a contagem real de queries do modal permanece **[nao verificado]**. `CLAUDE.md:28`, `:433`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:350`, `:392`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17`, `:27`, `app/chamados/templatetags/chamados_tags.py:159`, `:171`.

## 5. Linha LEI-AKITA

**BLOQUEIA como selo da obra inteira.** A linha existe no corpo de `20f48ef4a` (`git log -1 --format=%B`, linha 17). As três origens e os quatro alvos RED existem. `Single Source of Truth` consta no glossário e descreve a delegação à composta, ao C21 e à porta do ato. O contrato duplo de deploy é compatibilidade transitória, e a origem da forma dupla é `leitura_da_resposta`. `_classificacao_para_tela` monta seu conteúdo, mas não publica as duas formas. Para o recibo, a testemunha é o `ato_em` da linha devolvida por `registrar`, enquanto a linha declara apenas `DecisaoPergunta.composta`. A linha nomeia testes escritos. RED certo, morte dos mutantes e inteira verde do c5 continuam **[nao verificado]**. `CLAUDE.md:28`, `:62`, `:439`, `app/docs/GLOSSARIO.md:11`, `:19`, `app/chamados/services/apresentacao_resposta.py:8`, `app/chamados/templatetags/chamados_tags.py:147`, `:171`, `app/chamados/services/disputa_emissao.py:1567`, `:1622`, `app/api/tests/test_responder_valor.py:59`, `app/chamados/tests/test_guard_s116_detalhe_local.py:100`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:91`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:190`.

_9070 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
