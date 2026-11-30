# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 02:35** · publicado em **30/11/2026 02:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 02:35 · sessao e69a4c1fcfae · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Fechei o BLOQUEIA 1 na cópia. A tipo5 já montava a `mensagem` do reuso pela mesma função de catálogo usada na colisão. O delta acrescenta o teste de reuso com catálogo alternativo nos dois kernels e faz a catraca detectar `==` e `!=` com `'E'` ou `'S'` quando o campo do retrato passa por uma variável local, inclusive em ternário. O teto continua 0 nos três arquivos, com a mesma allowlist. [resposta_batida.py:7](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:7) · [resposta_batida.py:59](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:59) · [test_dedup_retratada_c3.py:58](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:58) · [test_contract_no_raw_tipo_judgment.py:22](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:22) · [test_contract_no_raw_tipo_judgment.py:68](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:68) [nao verificado]

### RED e verde [nao verificado]

Reinseri em memória `tipo = batida.tipo` e troquei a chamada ao catálogo pelo ternário `'Entrada' if tipo == 'E' else 'Saída'` no ramo `ja_registrada`. O teste confirmou a chamada à porta e o `status` antes de falhar na frase, nos dois kernels. [test_dedup_retratada_c3.py:58–68](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:58) · [test_contract_no_raw_tipo_judgment.py:189](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:189) [nao verificado]

```text
(sitio='api/views.py') ... FAIL
(sitio='api/views_core.py') ... FAIL
AssertionError: 'Saída já registrada às 18:02' != 'Partida já registrada às 18:02'
FAILED (failures=2)

Sem o mutante
Ran 1 test in 0.071s
OK
```

O selo registrou o ternário do laudo e, nos kernels, a comparação `'S' != tipo_gravado` após ler `['tipo']` do envelope. Com o mutante do laudo, a catraca acusou `ponto/services/resposta_batida.py: 1 site(s) [60] excede teto 0`. Ao retirar do detector o ramo `ast.Name`, o teste do selo deu `FAILED (failures=3)`, com `AssertionError not raised` nos três arquivos. [test_contract_no_raw_tipo_judgment.py:111](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:111) · [test_contract_no_raw_tipo_judgment.py:183](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:183)

**Recorte Python: `Ran 48 tests in 20.217s` · `OK`.** Incluiu a catraca, dedup C1–C4 e paridade dos kernels. Usei `unittest` com `SimpleTestCase` substituído em memória para os selos AST. ORM real, Chromium e produção ficam [nao verificado]. [test_dedup_retratada_c1.py:1](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c1.py:1) · [test_dedup_retratada_c4.py:1](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c4.py:1) · [test_contract_paridade_kernels.py:26](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/tests/test_contract_paridade_kernels.py:26)

### Quem escreve e quem lê o envelope de reuso

| Campos | Quem escreve | Quem lê |
|---|---|---|
| `status` | O serializador escreve `ja_registrada`. [resposta_batida.py:54](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:54) | A tela v2 escolhe o aviso pelo status. [bater_ponto_v2.html:170](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:170) |
| `mensagem` | O serializador lê o tipo da batida devolvida e monta a frase com `Batida.TIPO_CHOICES` e a hora local. [resposta_batida.py:10](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:10) · [resposta_batida.py:59](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:59) | A tela v2 entrega `d.mensagem` ao aviso, que exibe o texto. [bater_ponto_v2.html:165](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:165) · [bater_ponto_v2.html:177](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:177) |
| `id`, `tipo`, `timestamp`, `sequencia` | O serializador projeta os dados da batida que a porta devolve, com `timestamp` em ISO local. [registro_batida.py:143](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/registro_batida.py:143) · [resposta_batida.py:52](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:52) | O C3 confere os quatro campos no reuso. A v2 lê `tipo` e `timestamp` no ramo `ok`. Leitores nativos [nao verificado]. [test_dedup_retratada_c3.py:80](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:80) · [bater_ponto_v2.html:171](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:171) |
| `sucesso`, `em_disputa`, `motivos_disputa` | O serializador escreve `True`, `False` e `[]`. [resposta_batida.py:60](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:60) | O C3 confere os três campos. Leitores nativos [nao verificado]. [test_dedup_retratada_c3.py:84](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:84) |

Os dois kernels e a triagem repassam o envelope do serializador. A fila offline dá baixa pelo `id` local após o 2xx com JSON legível. A certificação fica com o Code e o opus verificador. [api/views.py:671](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:671) · [api/views_core.py:662](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:662) · [triagem_batida.py:723](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:723) · [pwa.js:158](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:158) · [CLAUDE.md:388](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/CLAUDE.md:388)

LEI-AKITA: origem=ponto/models.py:12, testemunha=ponto/services/resposta_batida.py:59, RED=ponto/tests/test_dedup_retratada_c3.py:58 e ponto/tests/test_contract_no_raw_tipo_judgment.py:183, quem-mais-le=colisão em ponto/services/resposta_batida.py:28 e tela v2 em templates/ponto/bater_ponto_v2.html:178, juizes novos=0, padrao=Single Source of Truth.

## 30/11 02:28 · sessao 95e899c13fc8 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 1

**A catraca ainda deixa voltar o rótulo fixo no reuso da porta.** Recoloquei em memória, apenas no ramo `ja_registrada`, o ternário `'Entrada' if tipo == 'E' else 'Saída'` sobre a variável local do serializador. Com o catálogo de teste `S → Partida`, os dois kernels passaram a devolver `Saída já registrada às 18:02` em vez de `Partida já registrada às 18:02`. A catraca e os 45 testes Python da catraca e de dedup C1–C4 ficaram verdes. O teste com catálogo alternativo cobre a colisão, e o teste da tela recebe o catálogo padrão no reuso. O bloqueio fecha quando esse mutante cair no selo e o reuso tiver um RED com catálogo alternativo. `app/ponto/services/resposta_batida.py:7-18,42-63` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:45-68` · `app/ponto/tests/test_dedup_retratada_c2.py:296-306` · `app/ponto/tests/test_dedup_retratada_c3.py:58-73` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242-253`

### Os três contraexemplos da ver2

| Contraexemplo | Resultado em memória na tipo5 |
|---|---|
| Comparação direta do campo `tipo` | **Fechado nas formas pedidas.** `.tipo`, `['tipo']` e `.get('tipo')` comparados com `'E'` foram barrados nos três arquivos. Ao restaurar o detector só de atributo, os seis subcasos do RED por chave e `.get` falharam. A comparação por variável intermediária e `batida['tipo'] in ('E','S')` ainda passam nos três arquivos. É a mesma lacuna do bloqueio acima. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:17-28,45-95,97-132` |
| Motivo da justificativa | **Fechado.** Rodei os corpos dos testes com a view, os dois serviços e `resposta_acao` reais, com estado, transação e mensagens simulados. O controle passou. Interpolar o dict inteiro ou trocar o motivo por `TEXTO SEM O MOTIVO` fez a asserção da frase falhar nos três caminhos, com a justificativa pendente e o chamado em análise. `app/ponto/tests/test_justificativa_encerra_origem.py:323-349,572-603` · `app/ponto/views.py:1854-1889` · `app/ponto/services/justificativa.py:187-196,480-493` · `app/core/respostas.py:47-71` |
| Oposta `X`, toque `E` | **Fechado no servidor.** Os dois kernels devolveram `ignorada_intervalo`, `tipo='X'` e os dados da oposta, sem nova batida ou efeitos de criação. Retirar a guarda do catálogo voltou a gerar `KeyError('X')` nos dois. Inventar o rótulo `Entrada` derrubou as duas asserções do envelope. `app/ponto/registro_batida.py:105-119,168-175` · `app/ponto/services/resposta_batida.py:7-38` · `app/ponto/tests/test_dedup_retratada_c2.py:308-322` |

### Primeira entrada

`primeira_entrada_gravada` é uma projeção dos registros já carregados para exibição. Seus dois chamadores na cópia são os `api_me`, que passam os registros do **dia civil**, ordenados por `timestamp`, incluindo retratadas e voltas de intervalo. A extração é legítima para essa pergunta. A autoridade de jornada responde outra pergunta por `turno_aberto_de(...).entrada`, usando batidas vivas, pareamento e janela que atravessa a meia-noite. O dashboard já lê essa entrada. O diagnóstico de escala também seleciona uma primeira entrada, a partir dos turnos pareados por `data_turno`. O censo encontrou esses contratos distintos e nenhuma segunda autoridade para a mesma projeção de `api_me`. `app/api/views.py:293-309,354-357` · `app/api/views_core.py:281-297,342-345` · `app/core/juizes.py:215-222` · `app/ponto/turnos.py:2242-2261,2304-2334` · `app/core/views.py:167-182` · `app/ponto/services/diagnostico_escala.py:139-172`

Nos dois `api_me`, executei a seleção e o pareamento com uma entrada às 21h da véspera e o turno ainda aberto às 03h. `hora_entrada` saiu `null` com o dia civil vazio, `00:10` com uma `E` retratada e `01:00` com a volta do intervalo. A entrada do turno seguiu às 21h nos três casos. Essa diferença já estava na seleção anterior do delta. O backlog documenta que o app usa `turno_aberto` para o botão. O significado que Android ou iOS atribuem a `hora_entrada` é [nao verificado]. `app/api/views.py:293-309,354-357` · `app/api/views_core.py:281-297,342-345` · `app/ponto/turnos.py:2252-2261,2304-2334` · `app/docs/BACKLOG.md:2346`

### Tela, fila e checklist

- **Web/PWA online.** No JS real em V8, a v2 exibiu “Batida já registrada às 18:02 com tipo fora do catálogo ('X'). Aguarde um instante antes de bater de novo.” em aviso neutro, sem confirmação de gravação, toast de erro ou reenfileiramento. A frase carrega o código gravado. Mensagem ausente ou inconversível ficou sem texto. Forçar `String(texto)` no lugar da guarda voltou a enfileirar, e substituir a frase por texto fixo alterou o aviso. `app/ponto/services/resposta_batida.py:7-18,21-38` · `app/templates/ponto/bater_ponto_v2.html:159-181,366-385` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:233-264`
- **Fila offline.** No replay com o JS real, o 2xx com `X` removeu a pendência local silenciosamente. Um 400 removeu e registrou aviso no console, e um 500 conservou a pendência. A regra herdada baixa qualquer 2xx com JSON legível pelo `id` local, sem consultar `status`, `tipo`, `sucesso` ou `mensagem` do corpo. O service worker delega o sync à página. O APK é outro leitor do endpoint, e sua apresentação é [nao verificado]. `app/static/pwa.js:126-182` · `app/static/sw.js:33-36,112-129` · `app/docs/BACKLOG.md:2455`
- **Escritor, relógio e `except`.** O censo AST de escrita passou e sua contraprova detectou `create` e `update` fora da porta. A ressalva herdada do lote é a escrita do estado da **justificativa** na view, já registrada no próprio código. O relógio do fato continua entrando pelas APIs e o serializador só converte o instante recebido. O delta de produção acrescenta uma guarda de catálogo, sem `except` novo. `app/ponto/tests/test_chokepoint_batida_gate.py:42-74` · `app/ponto/registro_batida.py:163-187` · `app/ponto/views.py:1824-1838` · `app/api/views.py:497-508` · `app/api/views_core.py:483-495` · `app/ponto/services/resposta_batida.py:7-38`

### Quem escreve e quem lê

| Campo | Escrita e leitura na cópia |
|---|---|
| `conflito.motivo` | A porta escreve a recusa de competência ou a colisão. Lote e serviços de justificativa leem para formar a mensagem entregue a `resposta_acao`. Exceção autorizada, veredito, materialização e regularização externa também leem. Na materialização, a prosa ainda alimenta a tradução para código de recusa. `app/ponto/registro_batida.py:163-181` · `app/ponto/views.py:1854-1889,1948-1952,3329-3335` · `app/ponto/services/justificativa.py:195-205,492-501` · `app/chamados/services/acoes_chamado.py:52-56` · `app/ponto/services/veredito_celula.py:328-336` · `app/chamados/services/materializacao.py:1618-1654,1736-1740` · `app/chamados/services/regularizacao_ext.py:78-89` |
| `conflito.batida` e seu `id`, `tipo`, `timestamp`, `sequencia` | A porta projeta a oposta viva mais recente na recusa automática e põe `None` nos outros conflitos. Os dois kernels passam o conflito ao serializador, que lê o retrato. A triagem legada descarta o conflito e relê a oposta. `app/ponto/registro_batida.py:105-119,163-181` · `app/api/views.py:652-673` · `app/api/views_core.py:643-664` · `app/ponto/services/resposta_batida.py:21-38` · `app/ponto/services/triagem_batida.py:698-724` |
| JSON do toque `status`, `id`, `tipo`, `timestamp`, `sequencia`, `mensagem`, `sucesso`, `em_disputa`, `motivos_disputa` | Os kernels escrevem o `ok` e o dedup antecipado. O serializador escreve colisão e reuso. `tipo` identifica a batida representada pelo ramo, inclusive a oposta na colisão. A v2 lê `status` e usa `tipo`/`timestamp` para `ok`, ou `mensagem` para os avisos. `sucesso=True` também sai na recusa e, sozinho, é ambíguo como confirmação de gravação. A v2 e a fila dispensam esse bool, `id`, `sequencia`, `em_disputa` e `motivos_disputa` no corpo. Outros leitores desses campos no app nativo são [nao verificado]. `app/api/views.py:528-545,791-802` · `app/api/views_core.py:514-531,785-796` · `app/ponto/services/resposta_batida.py:21-63` · `app/templates/ponto/bater_ponto_v2.html:167-181` · `app/static/pwa.js:153-175` |
| `/api/me` `hora_entrada` e os campos associados | Os kernels escrevem `hora_entrada` a partir do `timestamp` do primeiro retrato `E` civil, `turno_aberto` a partir do juiz de jornada, `proxima_batida` a partir do juiz de tipo e `batidas_hoje` a partir da lista civil. O uso de `turno_aberto` no botão consta do backlog. Os leitores nativos dos demais campos são [nao verificado]. `app/api/views.py:293-309,354-357` · `app/api/views_core.py:281-297,342-345` · `app/docs/BACKLOG.md:2346` |

Os oito blobs da cópia conferiram com o delta fornecido. Passaram 50 testes Python/AST no controle, incluindo a paridade dos kernels. As sondas adicionais rodaram em memória. Ancestralidade do HEAD, smoke Chromium nas duas cascas, ORM/SQL real e incidência de `X` em produção ficam [nao verificado]. `app/api/tests/test_contract_paridade_kernels.py:18-39` · `app/ponto/tests/test_dedup_retratada_c2.py:1-5` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:163-186`

## 30/11 02:23 · sessao 67bd7edb870e · E4C-F8 · verificador · origem=Code

APROVA

Os dois bloqueios do ver2 fecharam na cópia. M1 usa o mesmo horizonte de Resolver dia, e as três entradas da avaliação do flip injetam o relógio. A catraca c7 confirma a posição do B1 em `[65]`. O `--apply` ainda deriva o dia do aviso a partir do timestamp da batida, e a relavra disparada pelo `save()` ainda consulta o próprio relógio. Esses caminhos ficam fora da avaliação corrigida. `app/escala/services/cadastro_realidade.py:575` · `app/colaboradores/services/calendario.py:509` · `app/ponto/views.py:3510` · `app/ponto/management/commands/tripwire_tipo_batida.py:43` · `app/ponto/management/commands/flip_automatico.py:24` · `app/ponto/management/commands/flip_automatico.py:65` · `app/ponto/signals.py:136` · `app/ponto/services/cartorio.py:2083` · `app/core/tests/test_medida_turno_do_par.py:297`

## Contraexemplo do ver2

Reexecutei em memória com duas respostas de texto `sim`, em `T−1s` e `T+1s`. Em `T`, a c4 restaurada deu **C21=True, M1=False**. A c7 deu **True, True**. Em `T−2s` e `T+1s`, a c7 deu respectivamente **False, False** e **True, True**. O corte inclusivo acontece antes da redução, e C21 recebe o texto corrente da pergunta, conforme o corte da F8. `app/chamados/tests/test_e3_r3_c6_sem_banco.py:323` · `app/chamados/models.py:4604` · `app/chamados/models.py:4700` · `app/chamados/juizes.py:1656` · `app/docs/CORTES.md:587`

Ao restaurar cada chamada sem `agora`, o RED correspondente falhou na view e no tripwire. O cron também falhou quando troquei `localdate(agora)` por `localdate()`. A janela de competência e a avaliação usam a mesma captura do cron. `app/chamados/tests/test_e4c_f8_sem_banco.py:21` · `app/chamados/tests/test_e4c_f8_sem_banco.py:34` · `app/chamados/tests/test_e4c_f8_sem_banco.py:97` · `app/ponto/management/commands/flip_automatico.py:24`

## Quem fornece, grava e lê

| Campo ou função | Quem fornece ou grava | Quem lê |
|---|---|---|
| `agora`, `dias`, `corte` | Cron, view e tripwire capturam `agora`. O cron calcula `dias` pela janela de competência quando pedida. Cada fonte calcula `corte = agora − dias`. `app/ponto/management/commands/flip_automatico.py:24` · `app/ponto/views.py:3509` · `app/ponto/management/commands/tripwire_tipo_batida.py:43` · `app/ponto/services/flip_auto.py:34` · `app/ponto/services/flip_auto.py:126` | Pares e recusas usam o corte inclusivo. `avaliar_fila` entrega o mesmo `agora` a `dia_encerrado` e às duas simulações. A grade deriva o dia civil de `agora` para o recorte. `app/ponto/services/flip_auto.py:43` · `app/ponto/services/flip_auto.py:129` · `app/ponto/services/flip_auto.py:282` · `app/ponto/services/flip_auto.py:300` · `app/ponto/services/simular_dia.py:5` · `app/escala/utils.py:2385` |
| `Batida.pk`, colaborador, `timestamp`, `tipo`, `origem`, aprovação e retratação | `registrar_batida` grava o nascimento. A aprovação offline usa `anotar`, assim como retratação, restauração e mudança de tipo por `flip_tipo`. `app/ponto/registro_batida.py:170` · `app/ponto/views.py:491` · `app/ponto/registro_batida.py:274` · `app/ponto/registro_batida.py:294` · `app/ponto/registro_batida.py:317` · `app/ponto/services/flip_batida.py:46` | Pares leem timestamp, tipo, origem e identidade. Recusas relêem a batida vizinha por PK. A avaliação relê tipo, origem, aprovação e retratação. A porta de escrita relê tipo e retratação sob trava. `app/ponto/services/flip_auto.py:35` · `app/ponto/services/flip_auto.py:132` · `app/ponto/services/flip_auto.py:269` · `app/ponto/services/flip_auto.py:284` · `app/ponto/services/flip_batida.py:23` |
| `ato_em`, `respondida_em`, `resposta_colab`, `validada_em`, via e motivo | Resposta humana e automática alimentam a projeção e a sequência. A validação produz V, e `DecisaoPergunta.registrar` grava sob a trava do dono. O materializador chama a porta de via e grava o motivo da recusa. `app/chamados/services/disputa_emissao.py:1531` · `app/chamados/services/disputa_emissao.py:1762` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:4855` · `app/chamados/services/materializacao.py:1591` · `app/chamados/services/materializacao.py:1816` | M1, C6 e Resolver dia leem a composta. A tarefa recorta a carga pelo instante do ato. A fila de recusas usa `q_validada_pelo_ato`, a via e o PK extraído do motivo. Procedência compartilha a fonte SQL de V. `app/escala/services/cadastro_realidade.py:575` · `app/chamados/juizes.py:1504` · `app/colaboradores/services/calendario.py:509` · `app/chamados/services/tarefa_do_dia.py:400` · `app/ponto/services/flip_auto.py:129` · `app/chamados/models.py:3767` |
| `com_intervalo`, `CelulaDia.data`, DNA, ata e papéis | `montar_dna` produz o DNA que a porta da célula grava. O cartório produz a ata e `lavrar_veredito` a aplica. `papel_por_minuto_da_ata` fornece `com_intervalo=False`; `periodos_do_dia` produz papéis, bordas e estado de abertura antes desse retorno. `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:290` · `app/ponto/services/cartorio.py:1906` · `app/ponto/portas/celula.py:1127` · `app/ponto/turnos.py:1633` · `app/ponto/juiz_batida.py:255` | Pareamento do colaborador, turno vivo e motor consomem os papéis. Motor, cadastro e folha chamam também `periodos_do_dia` com a assinatura de dois argumentos. `app/ponto/turnos.py:1952` · `app/ponto/turnos.py:2309` · `app/ponto/motor_calculo_v2.py:527` · `app/ponto/motor_calculo_v2.py:643` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1274` |
| `dia`, `data_turno`, `itens`, `placar` e efeito do flip | As fontes montam `dia` a partir de timestamps locais. O pareador produz `Turno.data_turno` e o núcleo grava a projeção materializada. `avaliar_fila` publica itens e placar em memória. `app/ponto/services/flip_auto.py:63` · `app/ponto/services/flip_auto.py:138` · `app/ponto/turnos.py:318` · `app/ponto/nucleo.py:47` · `app/ponto/services/flip_auto.py:315` | Cron e view consomem itens e placar. O `--apply` usa o dia civil da batida no diagnóstico e no filtro `contexto_json__data_turno`; a guarda de competência também usa o timestamp local. A porta de flip lê `TurnoMaterializado.data_turno` para o recompute. A nota sai pela porta do fio e o calendário lê as inversões pela trilha. `app/ponto/management/commands/flip_automatico.py:33` · `app/ponto/views.py:3510` · `app/ponto/management/commands/flip_automatico.py:65` · `app/ponto/management/commands/flip_automatico.py:77` · `app/ponto/janelas.py:84` · `app/ponto/services/flip_batida.py:53` · `app/chamados/services/nota.py:75` · `app/colaboradores/services/calendario.py:650` |

## Checklist e mutantes

- **Juiz e escritor.** M1 delega a C21, o pareador consulta o juiz registrado `periodos_do_dia` e a avaliação consulta `dia_encerrado`. O delta acrescenta zero escritores persistentes e zero `except`. O `except` do pareador já existia. Cron, POST humano e veredito usam `flip_tipo`, que grava pela porta `anotar`. `app/core/juizes.py:243` · `app/core/juizes.py:313` · `app/core/juizes.py:1215` · `app/ponto/turnos.py:1633` · `app/ponto/management/commands/flip_automatico.py:69` · `app/ponto/views.py:3445` · `app/ponto/services/veredito_celula.py:322` · `app/ponto/services/flip_batida.py:46`
- **Dia civil, dia do turno e fonte única.** Na sonda noturna, `classificar_pares` consultou **16/11**, data civil da segunda batida, e escolheu como alvo a primeira, de **15/11**. Em outra sonda, entreguei ao cron um item com dia **15/11** e alvo às **06:00 de 16/11**. Ele consultou diagnóstico e chamados em **16/11**. O B1 `[65]` é essa derivação do cron. O diagnóstico de desvio também tem uma regra própria de madrugada. O cron ainda guarda `t_alvo` e chama uma porta que inverte o tipo relido sob trava. Efeito na frota [nao verificado]. `app/ponto/services/flip_auto.py:63` · `app/ponto/services/flip_auto.py:80` · `app/ponto/services/flip_auto.py:104` · `app/ponto/management/commands/flip_automatico.py:63` · `app/ponto/management/commands/flip_automatico.py:77` · `app/chamados/services/desvio_escala.py:60` · `app/ponto/services/flip_batida.py:25` · `app/ponto/services/flip_batida.py:41`
- **Relógios e fallbacks remanescentes.** O pareador deixou de chegar ao `date.today()` do cálculo de intervalo. A leitura completa, usada por motor e cadastro, ainda alcança esse fallback. A porta de flip usa `localdate()` se faltar turno materializado. O signal do `save()` chama `julgar_celula` sem `agora`, e o cartório consulta `localdate()` e pode consultar `now()`. Em memória, com o mesmo `agora` explícito, mudar apenas o dia devolvido por `localdate()` mudou se o cartório chegou a consultar a célula. Os dois cortes da fila são inferiores e inclusivos, sem teto superior em `agora`. `app/ponto/juiz_batida.py:129` · `app/ponto/juiz_batida.py:274` · `app/ponto/services/flip_batida.py:54` · `app/ponto/signals.py:93` · `app/ponto/signals.py:136` · `app/ponto/services/cartorio.py:2083` · `app/ponto/services/cartorio.py:2104` · `app/ponto/services/cartorio.py:2113` · `app/ponto/services/flip_auto.py:34` · `app/chamados/models.py:3737`
- **Mordida.** Passaram **29 testes dirigidos sem banco** e **35 da catraca**, esta com `SimpleTestCase` substituído em memória por `unittest.TestCase`. Restaurar `[64]` falhou na igualdade de endereços, e os **15 mutantes documentados** da catraca falharam por asserção. Também derrubei `m1_sem_corte`, os quatro defaults `agora=None`, o relógio interno reintroduzido, o desvio de relógio em cada fonte, a omissão de `agora` no fim do turno e a volta do cálculo de intervalo no pareador. O mutante `m1_so_instante` exigiu a sonda com texto em branco. Cada simulação foi sondada separadamente, pois o teste do corte para antes delas. `app/core/tests/test_medida_turno_do_par.py:29` · `app/core/tests/test_medida_turno_do_par.py:82` · `app/core/tests/test_medida_turno_do_par.py:566` · `app/chamados/tests/e4c_f5_voltaB_mutantes.py:39` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:277` · `app/chamados/tests/test_e4c_f8_sem_banco.py:48` · `app/ponto/tests/test_flip_auto_relogio.py:16` · `app/ponto/services/flip_auto.py:300`

## Censo dos chamadores de produção na cópia

| Função com assinatura alterada | Todas as chamadas encontradas |
|---|---|
| `avaliar_fila` | View e cron, ambos com `agora`. `app/ponto/views.py:3510` · `app/ponto/management/commands/flip_automatico.py:33` |
| `fila_flip` | `avaliar_fila`, com `agora`. `app/ponto/services/flip_auto.py:265` |
| `pares_mesmo_tipo` | `fila_flip` e tripwire, ambos com `agora`. `app/ponto/services/flip_auto.py:146` · `app/ponto/management/commands/tripwire_tipo_batida.py:43` |
| `fila_flip_recusas` | `fila_flip`, com `agora`. `app/ponto/services/flip_auto.py:148` |
| `periodos_do_dia` | Pareador com `com_intervalo=False`. Motor, cadastro e folha usam o default `True`. A assinatura acrescenta só esse parâmetro opcional. `app/ponto/juiz_batida.py:153` · `app/ponto/turnos.py:1633` · `app/ponto/motor_calculo_v2.py:643` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1274` |

Os 15 blobs pós-delta coincidem com os hashes do anexo. Identidade do commit e da árvore de merge, execução independente da matriz ORM e do `Ran 18646 OK`, identidade das candidatas `40 → 12` e efeitos em produção [nao verificado]. [nao verificado]

## 30/11 02:21 · sessao 2a496ed7ea61 · INVENTARIO-PELA-REGRA · leitura · origem=Code

- **Universo.** Banco `sombra`, schema `juliani`, competência 11/2026, empresas 2, 3 e 4, em uma transação `REPEATABLE READ, READ ONLY`. Resultados da rodada [nao verificado]. `app/config/settings/sombra.py:13`, `app/config/settings/sombra.py:49`, `app/chamados/tests/cef_c3_sonda.py:22`
- **R4.** A chamada `medir(empresa, mes, ano)` copia o chamador real do selo. A saída preserva os contadores e publica o tamanho das listas. `universo` conta quem entra pelo gravado, os contadores de lavratura têm o recorte declarado no retorno e `cartao_x_txt` abrange a competência inteira. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:238`, `app/folha/porta_export.py:476`, `app/folha/porta_export.py:707`
- **Item 5.** `recalcular_fechamento_mes` deriva o universo da empresa em memória. `classificar_export` e `montar_linhas_export` recebem os mesmos objetos. A saída conta linhas e erros de `validar_layout_dominio`, identifica por `colNN` o campo `codigo_dominio` quando ele estoura a largura no TXT e conta as saídas por código ausente ou inválido e por `cadastro_zero`. `app/ponto/services/fechamento.py:613`, `app/folha/views.py:215`, `app/folha/views.py:276`, `app/folha/views.py:283`, `app/folha/export.py:34`, `app/folha/export.py:980`, `app/folha/export.py:1077`
- **Antes e depois.** As contagens são de registros de `FechamentoMensal` e `ExportacaoDominio` por empresa e competência, dentro da mesma transação, com rollback ao sair. O traceback de falha traz os quadros e os tipos das exceções, com mensagens limitadas às da própria sonda. `app/ponto/models.py:401`, `app/folha/models.py:75`, `app/folha/export.py:29`, `app/folha/porta_export.py:686`
- **R5.** O delta da segunda rodada fica fora porque o ensaio de 10/2026 compara estados persistidos após duas rodadas de cartório com `apply=True` e recálculo gravado. O modo seco do cartório só julga e reporta. `bin/r5_idempotencia_frota.py:26`, `bin/r5_idempotencia_frota.py:104`, `bin/r5_idempotencia_frota.py:124`, `app/ponto/management/commands/processar_cartorio.py:27`

```python
import json
import logging
import sys
import traceback
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO

from django.db import connection, transaction

from colaboradores.models import Empresa
from folha.export import (
    classificar_export,
    montar_linhas_export,
    validar_layout_dominio,
)
from folha.models import ExportacaoDominio
from folha.porta_export import medir
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes


MES = 11
ANO = 2026
EMPRESAS = (2, 3, 4)
MOTIVOS_CODIGO = ("sem_codigo_dominio", "codigo_dominio_invalido")


class FalhaSonda(RuntimeError):
    pass


def publicar(saida, registro):
    print(json.dumps(registro, ensure_ascii=False, sort_keys=True), file=saida, flush=True)


def contagens():
    return {
        empresa_id: {
            "FechamentoMensal": FechamentoMensal.objects.filter(
                colaborador__empresa_id=empresa_id, mes=MES, ano=ANO
            ).count(),
            "ExportacaoDominio": ExportacaoDominio.objects.filter(
                empresa_id=empresa_id, mes=MES, ano=ANO
            ).count(),
        }
        for empresa_id in EMPRESAS
    }


def resumir_r4(medicao):
    # Os dois dicionários de motivos e a declaração de universo têm rótulos
    # do sistema. As listas podem carregar valores associados a colaboradores.
    # app/folha/porta_export.py:707
    resumo = {}
    for chave, valor in medicao.items():
        if chave == "erro_cartao_x_txt":
            resumo[chave] = bool(valor)
        elif isinstance(valor, list):
            resumo[chave] = len(valor)
        elif chave in (
            "universo_dos_contadores",
            "linha_x_badge_nao_medido",
            "espelho_x_dia_pago_nao_medido",
        ):
            resumo[chave] = valor
        elif valor is None or type(valor) in (bool, int):
            resumo[chave] = valor
        else:
            raise FalhaSonda("R4 devolveu um formato de saída desconhecido.")
    return resumo


def erros_codigo_no_layout(empresa, fechamentos, itens, entra_ids):
    # O crivo testa dígitos ASCII. A montagem preenche até dez posições,
    # e o validador acusa o excesso no comprimento do registro 10.
    # app/colaboradores/services/cadastro.py:53
    # app/folha/export.py:34,273,834,980
    itens_por_id = {item["colaborador_id"]: item for item in itens}
    achados = []
    for fechamento in fechamentos:
        cid = fechamento.colaborador_id
        if cid not in entra_ids:
            continue

        item = itens_por_id[cid]
        if len(item["codigo_dominio"]) <= 10:
            continue

        # Reusa o objeto derivado e o veredito para localizar o erro pelo
        # ID interno, inclusive quando matrículas são repetidas.
        bloco, _ = montar_linhas_export(
            empresa, MES, ANO, itens=[item], fechamentos=[fechamento]
        )
        quantidade = sum(
            erro.startswith("reg10 len ")
            for erro in validar_layout_dominio(bloco)
        )
        if quantidade:
            achados.append({
                "colab": f"col{cid}",
                "campo": "codigo_dominio",
                "erros_layout": quantidade,
            })
    return achados


def medir_item_5(empresa):
    # app/folha/views.py:215,220,276,283
    # app/ponto/services/fechamento.py:528,613,1401
    fechamentos = list(recalcular_fechamento_mes(
        MES,
        ANO,
        empresa_id=empresa.pk,
        somente_leitura=True,
        lavrar_dias_pagos=False,
        retornar_objeto=True,
        propagar_falha=True,
    ).values())
    itens = classificar_export(empresa, MES, ANO, fechamentos=fechamentos)

    retidos_codigo = []
    cadastro_zero = []
    for item in sorted(itens, key=lambda item: item["colaborador_id"]):
        if item["status"] != "fora":
            continue
        motivo = item["motivo"]
        colab = f"col{item['colaborador_id']}"
        if motivo in MOTIVOS_CODIGO:
            retidos_codigo.append({
                "colab": colab,
                "campo": "codigo_dominio",
                "motivo": motivo,
            })
        elif motivo == "cadastro_zero":
            cadastro_zero.append(colab)

    linhas, entra_ids = montar_linhas_export(
        empresa, MES, ANO, itens=itens, fechamentos=fechamentos
    )
    erros_layout = validar_layout_dominio(linhas)
    erros_cadastro = (
        erros_codigo_no_layout(empresa, fechamentos, itens, entra_ids)
        if erros_layout else []
    )
    por_motivo = Counter(item["motivo"] for item in retidos_codigo)
    return {
        "fechamentos_derivados": len(fechamentos),
        "linhas": len(linhas),
        "erros_layout": len(erros_layout),
        "erros_cadastro_no_layout": erros_cadastro,
        "fora_crivo_cadastral": len(retidos_codigo) + len(cadastro_zero),
        "fora_crivo_por_motivo": {
            "sem_codigo_dominio": por_motivo["sem_codigo_dominio"],
            "codigo_dominio_invalido": por_motivo["codigo_dominio_invalido"],
            "cadastro_zero": len(cadastro_zero),
        },
        "fora_por_codigo_dominio": retidos_codigo,
        "fora_por_cadastro_zero": cadastro_zero,
    }


def sondar(saida):
    if (
        connection.in_atomic_block
        or getattr(connection, "schema_name", None) != "juliani"
        or connection.settings_dict["NAME"] != "sombra"
    ):
        raise FalhaSonda("Use o shell da sombra no schema juliani, fora de transação.")

    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )
                cursor.execute("SELECT current_database(), current_schema()")
                if cursor.fetchone() != ("sombra", "juliani"):
                    raise FalhaSonda("Banco ou schema fora do recorte da sonda.")

            antes = contagens()
            resultados = {}
            for empresa_id in EMPRESAS:
                empresa = Empresa.objects.get(pk=empresa_id)

                # app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219
                medicao = medir(empresa, MES, ANO)
                # A própria porta devolve certas falhas como valores.
                # app/folha/porta_export.py:76,681,1256
                if medicao["cartao_x_txt"] is None:
                    raise FalhaSonda(f"R4 emp{empresa_id} sem medição de cartão x TXT.")
                if medicao["espelho_x_dia_pago_nao_medido"].get("autoridade_levantou"):
                    raise FalhaSonda(f"R4 emp{empresa_id} com falha na autoridade do período.")

                resultados[empresa_id] = {
                    "R4": resumir_r4(medicao),
                    "item_5": medir_item_5(empresa),
                }

            depois = contagens()
            for empresa_id in EMPRESAS:
                publicar(saida, {
                    "schema": "juliani",
                    "competencia": "11/2026",
                    "empresa": empresa_id,
                    "antes": antes[empresa_id],
                    "depois": depois[empresa_id],
                    **resultados[empresa_id],
                })
            if antes != depois:
                raise FalhaSonda("As contagens antes e depois divergiram.")
        finally:
            transaction.set_rollback(True)


def executar():
    saida, diagnostico = sys.stdout, sys.stderr
    nivel_anterior = logging.root.manager.disable

    # A configuração herdada inclui handlers que escrevem em arquivo.
    # app/config/settings/saas.py:136,160,173,181
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
            sondar(saida)
    except Exception as erro:
        falha = erro
        while falha is not None:
            print("Traceback (most recent call last):", file=diagnostico)
            traceback.print_tb(falha.__traceback__, file=diagnostico)
            if isinstance(falha, FalhaSonda):
                print(f"FalhaSonda: {falha}", file=diagnostico)
            else:
                print(type(falha).__name__, file=diagnostico)
            falha = falha.__cause__
        raise SystemExit(1) from None
    finally:
        logging.disable(nivel_anterior)


executar()
```

## 30/11 02:20 · sessao ec85e97698db · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Implementei a tipo5 na cópia. Os dois kernels agora devolvem `ignorada_intervalo` com o código gravado e a mensagem “Batida já registrada às 18:02 com tipo fora do catálogo ('X'). Aguarde um instante antes de bater de novo.” O serializador usa `Batida.TIPO_CHOICES` para os rótulos conhecidos e descreve o dado gravado quando o código está fora do catálogo. [ponto/services/resposta_batida.py:7-38] [ponto/tests/test_dedup_retratada_c2.py:308-322]

| Item | Saída do RED | Mutante executado |
|---|---|---|
| Catraca | Tipo4: `FAILED (failures=6)`, com `AssertionError: AssertionError not raised` para chave e `.get()` nos três arquivos. Na tipo5, as nove reinserções de atributo, chave e `.get()` foram barradas com `excede teto 0`. | Remover a detecção de `Subscript` ou de `.get()` fez o teste falhar em três arquivos por variante. O teto é `0` nos dois kernels e no serializador. A ampliação para dicionários cobre esses três arquivos, sem entrada nova na allowlist. [ponto/tests/test_contract_no_raw_tipo_judgment.py:17-28,45-95,115-132] | [nao verificado]
| Justificativa | Tipo4 intacta: `Ran 2 tests; failures=0`. Os leitores já extraíam `motivo`. Com os mutantes do laudo: `Ran 2 tests; failures=3` para cada mutante, uma falha no lote e duas nas portas individuais. | Interpolar o dict inteiro ou usar `TEXTO SEM O MOTIVO`. O lote confere a mensagem devolvida pelo servidor. Aprovação individual e materialização conferem a frase inteira. [ponto/views.py:1854-1857,1872-1889] [ponto/services/justificativa.py:195-196,492-493] [ponto/tests/test_justificativa_encerra_origem.py:337-349,589-603] |
| Catálogo | Tipo4: `KeyError: 'X'` nos dois kernels, antes do envelope. | Apagar o ramo de código fora do catálogo restaurou o `KeyError` nos dois. Trocar o diagnóstico por “como Saída” fez a asserção da mensagem falhar nos dois. [api/views.py:669-670] [api/views_core.py:660-661] [ponto/services/resposta_batida.py:7-38] [ponto/tests/test_dedup_retratada_c2.py:308-322] |

A catraca também encontrou a comparação por chave em cada `api_me`. Movi a seleção da primeira entrada gravada para `ponto.turnos`. A comparação em memória entre tipo4 e tipo5 devolveu respostas iguais nos oito cenários executados. [api/views.py:296-307,355] [api/views_core.py:284-295,343] [ponto/turnos.py:2332-2334]

**Censo de `Batida.tipo`.** A porta grava o `tipo` recebido nas duas criações. `anotar` aceita o campo e grava o valor recebido. O chamador de inversão restringe a escrita a `E/S`. `semear` repassa os campos em banco de ensaio, e o gerador da cópia fornece `E/S`. O importador AEJ desativado repassava o código bruto do arquivo. A view documenta sincronização Nexti direta no banco. Quem efetivamente gravou um código fora de `choices` em produção e se existe algum registro assim ficam [nao verificado]. [ponto/registro_batida.py:176-184,229-232,261-280,376-380] [ponto/services/flip_batida.py:41-49] [ponto/management/commands/gerar_batidas_smoke_motor.py:162-185] [ponto/legacy/aej_importer.py.disabled:1-4,109-114,140-151] [ponto/views.py:55-71]

**Execução local.** `Ran 65 tests … OK` no recorte Python/AST, com 30 testes dos arquivos tocados e 35 vizinhos. Os dois testes de justificativa passaram à parte com a view e os serviços em memória. Dos 28 módulos vizinhos com importação direta, 26 pararam na importação por dependências do Django, um caso de E5 passou e os dois casos de feriado exercitados pararam por falta de `django.conf`. Suite Django/SQL e certificação final [nao verificado]. [ponto/tests/test_contract_no_raw_tipo_judgment.py:72] [ponto/tests/test_dedup_retratada_c2.py:308] [ponto/tests/test_dedup_retratada_c3.py:28] [ponto/tests/test_justificativa_encerra_origem.py:18,323,572] [ponto/tests/test_chokepoint_batida_gate.py:42] [ponto/tests/test_e5_evento_mantem_o_gravado.py:88] [ponto/tests/test_feriado_um_juiz.py:129-140,182-184] [nao verificado]

LEI-AKITA: origem=ponto/registro_batida.py:168-175, testemunha=ponto/models.py:11-27 e ponto/services/resposta_batida.py:21-38, RED=ponto/tests/test_contract_no_raw_tipo_judgment.py:115 e ponto/tests/test_dedup_retratada_c2.py:308 e ponto/tests/test_justificativa_encerra_origem.py:345,599, quem-mais-le=api/views.py:670 e api/views_core.py:661 e templates/ponto/bater_ponto_v2.html:177-178, juizes novos=0, padrao=Single Source of Truth.

## 30/11 02:17 · sessao 45f4a54635ee · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

Usei `bf674e931` como main e `d63a32aec` como c2x. Reproduzi em memória os nove marcadores do anexo. A numeração dos títulos e as referências com **M** são da árvore com marcadores. Os números escritos nos hunks 1–4 são os que o censo AST mediu na proposta sem marcadores, com a alteração no escritor do hunk 9, antes da remoção da L-111. A inteira, os mutantes e a sombra da competência 11 ficam **[nao verificado]**. `conflitos.txt:262,297,318,376,590,859,705,896,3694`, `app/core/medida_turno_do_par.py:336,404–425`, `app/core/tests/test_medida_turno_do_par.py:550–570`

## Encaixe dos nove hunks

### 1. `app/core/tests/test_medida_turno_do_par.py` · M262

O main registra os deslocamentos do pareador e do juiz do turno após RETOMA-2117, FERIADO-SEM-LIMITE e FERIADO-L097-MOTOR. A c2x registra o deslocamento causado pelo RAMO2-B. Os três itens têm a mesma identidade nos dois lados. O teste exige os endereços medidos na árvore resultante. `conflitos.txt:263–269`, `be21b17ef4:app/core/tests/test_medida_turno_do_par.py:260`, `0214e5673:app/core/tests/test_medida_turno_do_par.py:261`, `923ed1ad7:app/core/tests/test_medida_turno_do_par.py:262`, `app/core/tests/test_medida_turno_do_par.py:566–570`

```python
                                     ('ponto/motor_calculo_v2.py::turnos_via_autoridade', 'porta_parear_turnos'): [564],
                                     ('ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz', 'porta_turnos_de_batidas'): [998],
                                     ('ponto/motor_calculo_v2.py::MotorBase.calcular_mes', 'heranca_por_gap'): [2712]},
```

### 2. `app/core/tests/test_medida_turno_do_par.py` · M297

O main registra a ocorrência de FDS-FÉRIAS-COM-BATIDA em `export.py:518` e a data civil usada pela testemunha de FERIADO-SEM-LIMITE. A c2u troca a leitura da testemunha pela porta `_dia_de`. O encaixe conserva a ocorrência de férias em 518 e retira da lista B1 a ocorrência de `medir`. O censo resultante mediu **9 pareadores e 80 derivações de dia**, com A1=6 e B1=77, de acordo com os totais já auto-mesclados. `2014fff63:app/core/tests/test_medida_turno_do_par.py:289`, `20d14dfaa:app/core/tests/test_medida_turno_do_par.py:290`, `app/folha/export.py:518`, `d63a32aec:app/folha/porta_export.py:342–347`, `app/core/tests/test_medida_turno_do_par.py:M113–114`

```python
                       ('folha/export.py::dias_ferias_com_batida', 'B1'): [518],
```

### 3. `app/core/tests/test_medida_turno_do_par.py` · M318

O main registra as linhas após as mudanças da janela, da dobra e da guarda de feriado. A c2v registra também que as três datas civis da pontualidade voltaram aos sítios históricos. As identidades B1 desses oito itens coincidem. O texto abaixo conserva o registro da c2v e usa as linhas medidas. `conflitos.txt:319–337`, `app/core/tests/test_medida_turno_do_par.py:304–313,566–570`

```python
                       ('ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par', 'B1'): [1067],
                       ('ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia', 'B1'): [1521],
                       # RAMO2-B c2v (opus c2t-b item 3): a pontualidade volta a `e.date()` como no main (2166/2206/2231
                       # em 59600163c); as tres linhas voltam a este sitio, mesmo numero de itens (80).
                       ('ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade', 'B1'): [2357, 2397, 2422, 2502, 2504, 2514],
                       ('ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia', 'B1'): [1435],
                       ('ponto/motor_calculo_v2.py::MotorBase.calcular_mes', 'B1'): [2707, 2895, 2955, 2959, 2960],
                       ('ponto/motor_calculo_v2.py::MotorComercial.calcular_mes', 'B1'): [3663, 3786, 3804, 3829, 3833, 3834],
                       ('ponto/motor_calculo_v2.py::MotorTurnoPartido.calcular_mes', 'B1'): [3276, 3289],
                       ('ponto/motor_calculo_v2.py::_periodos_pelo_marco', 'B1'): [639, 747, 748],
```

### 4. `app/core/tests/test_medida_turno_do_par.py` · M376

São os mesmos três sítios do hunk 1. O censo inclui os sítios nomeados nos dois contadores. A resolução repete os três endereços integrados. `conflitos.txt:377–383`, `app/core/medida_turno_do_par.py:426–440`

```python
                       ('ponto/motor_calculo_v2.py::turnos_via_autoridade', 'porta_parear_turnos'): [564],
                       ('ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz', 'porta_turnos_de_batidas'): [998],
                       ('ponto/motor_calculo_v2.py::MotorBase.calcular_mes', 'heranca_por_gap'): [2712]}}
```

### 5. `app/folha/porta_export.py` · M590

FERIADO-SEM-LIMITE dá ao dia em dobra o teto de `dobra_sem_o_suprimido`. RAMO2-B agrupa pelo dia da jornada, recorta a competência por esse dia e mede o teto sobre a base da HE. O encaixe usa a chamada da c2x e leva a regra de feriado para a função nomeada, com a mesma base que o escritor do hunk 9. `_dia_de` já define o retorno quando faltam a entrada ou a chave do mapa. `conflitos.txt:591–638`, `app/ponto/services/dia_pago.py:123–132`, `app/ponto/motor_calculo_v2.py:753–791`, `app/docs/LEIS.md:115,117`

```python
        _resultado = esp.get('resultado')
        for _linha in he_acima_do_teto_por_dia(
                _resultado.periodos if _resultado is not None else (), ini, fim,
                dia_da_jornada=getattr(_resultado, 'dia_da_jornada', None),
                previsto_do_dia=lambda _k, _c=c, _cv=_cels_inv: _mpd(_c, _k, celulas=_cv) or 0,
                declarado_do_dia=lambda _k, _c=c, _cv=_cels_inv: _idd(_c, _k, celulas=_cv) or 0):
            dif_rubrica.append(dict(colab=c.pk, **_linha))
```

Na função auto-mesclada, substituir do primeiro import local até o cálculo do teto pelo trecho abaixo. A saída mantém `trab_min` integral e as chaves do laudo. O import `_dobra_sem_supr` que ficou em `medir` sai junto. Verifiquei em memória o teto comum, o teto da dobra e o agrupamento de um par cuja entrada civil cai no dia seguinte. `app/folha/porta_export.py:M341–365,M385`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:756–774`, `d63a32aec:app/ponto/tests/test_ramo2b_c2u_export.py:15–41`

```python
    from ponto.motor_calculo_v2 import _trabalhado_da_base_da_he, dobra_sem_o_suprimido
    from ponto.services.dia_pago import _dia_de

    _por_dia = {}
    for _p in (periodos or ()):
        _k = _dia_de(_p, dia_da_jornada)
        if _k is None or not (ini <= _k <= fim):
            continue
        _a = _por_dia.setdefault(_k, [0.0, 0.0, 0.0, []])
        _a[0] += _p.minutos_extra or 0
        _a[1] += _p.minutos_intrajornada_indenizada or 0
        _a[2] += _p.minutos_trabalhados or 0
        _a[3].append((_p, _trabalhado_da_base_da_he(_p)))
    out = []
    for _k, (_he, _intra, _trab, _ps_dia) in _por_dia.items():
        if _he <= 0 or _intra <= 0:
            continue
        _prev = previsto_do_dia(_k) or 0
        if any((getattr(_p, 'minutos_extra_100_feriado', 0) or 0) > 0 for _p, _base in _ps_dia):
            _teto_he = sum(_h for _h, _n in dobra_sem_o_suprimido([
                (_base, _p.minutos_intrajornada_indenizada, getattr(_p, 'minutos_extra_100_noturna', 0))
                for _p, _base in _ps_dia if _base > 0]))
        else:
            _base_dia = sum(_base for _p, _base in _ps_dia)
            _declarado = declarado_do_dia(_k) or 0
            _teto_he = max(0.0, _base_dia - _prev - min(_intra, _declarado))
```

### 6. `app/ponto/calculador/periodo.py` · M859

FERIADO-UM-JUIZ faz `reler` somar a dobra que o motor gravou por período. A c2x recalcula a dobra sobre `_trab_he` no dia da jornada. **Os dois julgamentos são incompatíveis neste trecho.** A LEI-AKITA 2 manda a testemunha ler a autoridade. A L-085 conserva o dia da jornada e a L-097(b) conserva o recorte no escritor do motor. O `_dobra +=` auto-mesclado sobrevive, assim como `excesso_do_dia(_trab_he, _sup, regua)` para a HE comum. `CLAUDE.md:20–22`, `app/docs/LEIS.md:115,117`, `6d568d221:app/ponto/calculador/periodo.py:767–769,827`, `app/ponto/calculador/periodo.py:M632,M796–798,M851–853`

```python
        # Os períodos trazem os minutos decididos pelo juiz de cada turno.
```

### 7. `app/ponto/calculador/regras.py` · M705

FERIADO-UM-JUIZ passa a partição de folga/feriado, o ciclo, a dobra normal e o modo classificado. RAMO2-B passa minutos e pausa da base da HE. `rubricas_por_dia` já foi auto-mesclada com os dois conjuntos de argumentos. A assinatura recebe ambos e mantém os defaults. `conflitos.txt:706–709`, `app/ponto/calculador/alimentacao.py:612–628` na integração, `app/ponto/calculador/regras.py:M734–742`

```python
           ausencia_inteira=None, parciais=None, rubricas_ft=None, tipo_ciclo=None,
           dobra_normal_min=None, feriado_classificado=True,
           minutos_base_da_he=None, pausa_base_da_he_min=None):
```

### 8. `app/ponto/calculador/regras.py` · M896

FERIADO-UM-JUIZ dá precedência à dobra injetada, inclusive zero, e à partição de FT. A chamada de cálculo fica para o caminho sem esses dados, com a guarda de intermitência e calendário do main. Nesse caminho, a c2x fornece `_trab_he` como quantidade da dobra. A atribuição logo após o marcador final completa o `elif` abaixo. `conflitos.txt:897–910`, `app/ponto/calculador/regras.py:M912`, `app/ponto/calculador/alimentacao.py:525–530,584–592`, `app/docs/LEIS.md:115,118`

```python
    _dobra = dobra_normal_min or 0.0
    if (dobra_normal_min is None and rubricas_ft is None
            and (not feriado_classificado or dia_de_trabalho or not intermitente) and feriados is not None
            and feriado_em_dobra is not None and dia is not None):
        _dobra = dobra_de_feriado_do_dia(dia, _trab_he, feriados=feriados,
                                         feriado_em_dobra=feriado_em_dobra,
                                         calendario_injetado=feriado_classificado)
        det['dobra_feriado_min'] = round(_dobra, 2)
    elif dobra_normal_min is not None:
```

### 9. `app/ponto/motor_calculo_v2.py` · M3694

FERIADO-SEM-LIMITE usa o escritor único, tira o suprimido do dia da HE 100 e retira esse saldo do banco. RAMO2-B limita a quantidade que pode dobrar à base apurada até o marco. O laço literal da c2x escreveria a base inteira como HE 100, inclusive os minutos que a outra obra manda indenizar em rubrica própria. A conta que combina as regras é **dobra sem o suprimido, aplicada sobre a base da HE**. `conflitos.txt:3695–3707`, `app/docs/PROMPTS.md:2956`, `app/docs/LEIS.md:79–80,115`, `app/ponto/motor_calculo_v2.py:753–791`

```python
                # FERIADO-SEM-LIMITE-DO-SUPRIMIDO: o suprimido do DIA sai da dobra; o que saiu esta PAGO na intra
                # e o banco nao o recebe (C1 item 4, `_fora_da_he_na_dobra` abaixo).
                _dobra = self._escrever_dobra_do_dia(periodos_dia)
                _fora_da_he_na_dobra[dia] = trab_dia - _dobra
```

O escritor auto-mesclado ainda usa o trabalhado integral. Para o hunk acima preservar as duas regras, substituir de `_ps = ...` até o cabeçalho do `for` que grava o resultado pelo trecho abaixo. `trab_dia` já soma a base. O split de HE já lê `saida_da_base_da_he`. Nos pares sem cauda, o leitor de base devolve `minutos_trabalhados`, inclusive no Partido. `app/ponto/motor_calculo_v2.py:M1147–1156,M2045–2066,M3664–3669`, `d63a32aec:app/ponto/motor_calculo_v2.py:286–290`

```python
        _bases = [(p, _trabalhado_da_base_da_he(p)) for p in periodos]
        _ps = [(p, base) for p, base in _bases if base > 0]
        partes = []
        for p, base in _ps:
            p.minutos_extra_50 = p.minutos_extra_50_noturna = p.minutos_extra_100_noturna = 0.0
            p.minutos_extra = p.minutos_extra_100 = base
            self._aplicar_he_noturna(p)
            partes.append((base, p.minutos_intrajornada_indenizada, p.minutos_extra_100_noturna))
        total = 0.0
        for (p, _base), (he, noturna) in zip(_ps, dobra_sem_o_suprimido(partes)):
```

## Fora dos hunks

- **Janela de 4/5 valores.** `_saida_efetiva` entrega três valores ao seu chamador `_janela_do_par`. A janela entrega quatro por padrão ao Partido e cinco a 12x36 e Comercial mediante `com_base_da_he=True`. Plantão e Intermitente passam pela implementação do 12x36 com a flag de cauda desligada. As chamadas diretas da árvore conferida casam com esse contrato. `app/ponto/motor_calculo_v2.py:M1983–2011,M3074–3075,M3219–3220,M3551–3552,M3864,M3887–3890,M3930`, `d63a32aec:app/ponto/tests/test_ramo2b_c2x_janela.py:28–51`
- **Quebra concreta de aridade em `reler`.** O teste de FERIADO-UM-JUIZ em `:814` chama sem o novo argumento obrigatório `parciais_por_dia`, o que dá `TypeError` antes de julgar o feriado. Nesse teste a chamada precisa de `parciais_por_dia={}`. O `reler` já repassa `parciais` a `pontualidade_no_dia`; a bateria O280 auto-mesclada já alimenta o mapa. `app/ponto/tests/test_feriado_um_juiz.py:802–816`, `app/ponto/calculador/periodo.py:M433–434,M542,M814–818`, `app/ponto/tests/test_o280_bateria_da_lei.py:3632–3634,4031–4033`
- **Partido e dobra por par.** Os dois corpos das classes na integração em memória são iguais aos do main entregue. O Partido conserva a chamada ao escritor do FERIADO e soma `minutos_noturnos_legais - minutos_noturnos_relogio` no ramo `legais`. O selo c2x do **Partido** ainda exige o SHA-256 de `59600163c` e falha por conteúdo. Contra o main entregue, o hash do corpo é `1f7ea603d29fdfbd9c499be22f1b1c63db9b870a14ce7e068d8a6decfbde0152`. O hash do PartidoNoturno já coincide. A alteração no escritor do hunk 9 também alcança as chamadas por par de 12x36 e Comercial que entraram fora do conflito. `app/ponto/motor_calculo_v2.py:3300–3311,3332–3337`, `app/ponto/motor_calculo_v2.py:M3145,M3608`, `d63a32aec:app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`, `app/docs/PROMPTS.md:3087`
- **Guarda L-097 e atribuição semanal.** A liberação do feriado elegível vem antes do reset c2x. A consulta de HE confirmada e a ausência de recusa deixam o par chegar intacto à partição. No ramo bloqueado, o reset zera a base e colapsa o par. No banco Comercial, a base e `_fora_da_he_na_dobra` são agrupadas pelo dia da jornada, enquanto as HE pagas ainda entram na semana pela data civil da entrada. Essa diferença de chaves já está no main. A HERANÇA c13 troca esse filtro semanal pelo mapa em `:3652`. Efeito na frota **[nao verificado]**. `app/ponto/motor_calculo_v2.py:M1673–1708,M3662–3669,M3787–3797`, `app/ponto/motor_calculo_v2.py:3633–3643`, `2eca34f6f:app/ponto/motor_calculo_v2.py:3646–3653`
- **Promoção de folga-feriado.** O contrato de `FolgaEmFeriado` chama `minutos_noturnos` de split de relógio da dobra cheia e leva `minutos_noturnos_legais` separadamente. No fluxo auto-mesclado, o split da promoção e `dobra_da_folga_feriado` ainda usam `minutos_trabalhados` integral. Isso é distinto do escritor normal do hunk 9. O anexo não mostra ocorrência de cauda nessa promoção **[nao verificado]**. `app/ponto/calculador/regras.py:379–395,449–467`, `app/ponto/services/dia_pago.py:139–156`, `app/ponto/services/fechamento.py:1078–1096`

## Sítios da c2y

- **L-111.** No motor, retirar o campo e o leitor órfão e registrar a lápide. Passar o `__post_init__` e `_escrever_base_da_he` para o contrato de dois campos, minutos e instante juntos. Em `_gravar_base_da_he`, sai o cálculo `_rel/_leg` do recorte e saem os argumentos usados só por esse cálculo. Ajustar as chamadas de 12x36, Comercial, reset L-097 e crédito do dia aberto. O censo por referência encontra a chamada do órfão em teste; o Partido usa a diferença diretamente. `app/docs/LEIS.md:137`, `app/ponto/motor_calculo_v2.py:M244–246,M267–271,M293–297,M1695–1696,M2014–2043,M2868–2875,M3115,M3464–3467,M3593`, `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:387–402`
- **Provas e registros da L-111.** Retirar a asserção que sustenta o leitor e manter as asserções comportamentais do Partido. Ajustar o teste de propriedade, a lista de campos, o selo de escritor único e o tripwire. Atualizar também os chamadores de teste e a substituição textual do mutante. O censo dos hunks 1–4 precisa ser colhido de novo após a retirada de linhas. `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:361–402,547,661–753`, `d63a32aec:app/ponto/tests/test_ramo2b_c2h_saida.py:205,221,292`, `d63a32aec:app/ponto/tests/test_ramo2b_c2l_red_motor.py:90–94,187`, `d63a32aec:app/ponto/tests/test_ramo2b_c2t_escopo.py:31`, `d63a32aec:app/ponto/tests/test_ramo2b_c2x_janela.py:50–51`, `d63a32aec:app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:52`, `d63a32aec:app/ponto/tests/ramo2b_c2h_mutantes.py:57`, `app/core/tests/test_medida_turno_do_par.py:566–570`
- **PAUSA-NA-BORDA-DO-PAR.** Os dois recortes estão em `segmentos_do_motor` e em `segmentos_do_par`/`reler`. Na entrada efetiva, o `<` ainda perde a pausa descontada no dia sem cauda. Na borda da base no marco, o oráculo usa `(_s_he, _s_he, _dia)` para que o núcleo conte o vão até o marco. A cura única precisa preservar esse gozo ao aposentar o par vazio. Os testes c2t que selam a igualdade só com cauda passam a fazer parte do ajuste. A sonda da 11 tem o contador `intra_quebrada_difere_da_descontada` já consumido por `diff_calculador`. Valor da sonda e REDs da c2y **[nao verificado]**. `app/docs/PROMPTS.md:3291`, `app/docs/BACKLOG.md:2223`, `app/ponto/calculador/alimentacao.py:35–39,145–157,174–187` na integração, `app/ponto/calculador/periodo.py:M287–309,M752–765`, `app/ponto/calculador/nucleo.py:140–154`, `app/ponto/management/commands/diff_calculador.py:309–323`, `d63a32aec:app/ponto/tests/test_ramo2b_c2t_escopo.py:36–51`, `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:510–544`
- **OS6 e HERANÇA.** Os dois itens da c2y ficam fora de `app/chamados/*`. O cruzamento com a OS6 fica no **arquivo do selo AST**. A OS6 registra ali linhas de `disputa_emissao` e `cartorio`, e a c2y registra as do motor. A **HERANÇA cruza `motor_calculo_v2.py` e o mesmo `MotorBase.calcular_mes`**. Na c13, `:2605` abre o laço que decide pelo vão e `:2677` grava o dia decidido. Na árvore com marcadores, os correspondentes são M2703–2735 e M2763. A L-111 toca o crédito do dia aberto mais abaixo, em M2852–2875. A fatia de pausa toca os consumidores do mapa. A c13 também toca a catraca e `regras.py::particionar_ft`, onde separa `dia_da_rubrica` do dia já gravado no mapa. Isso cruza o arquivo dos hunks 7–8 em outra função. `f7dcb4a91:app/core/tests/test_medida_turno_do_par.py:274–275,326`, `2eca34f6f:app/ponto/motor_calculo_v2.py:2605–2627,2675–2678`, `2eca34f6f:app/core/tests/test_medida_turno_do_par.py:259,307,345`, `2eca34f6f:app/ponto/calculador/regras.py:433–457`

## Quem escreve e quem lê

| Campo ou dado | Quem escreve | Quem lê |
|---|---|---|
| `minutos_base_da_he`, `saida_da_base_da_he`, `ganho_noturno_da_base_da_he` | `_escrever_base_da_he`, chamado pelo construtor, cálculo por par, reset L-097 e crédito do dia aberto. `app/ponto/motor_calculo_v2.py:M267–271,M1693–1701,M2014–2043,M2860–2875,M3115,M3593` | `_trabalhado_da_base_da_he` abastece Comercial, releitura e vigia. A saída da base abastece o split de HE, a releitura, os segmentos do oráculo e o crédito aberto. O leitor do ganho tem chamada só no teste citado. `app/ponto/motor_calculo_v2.py:M286–297,M1147–1156,M2860–2862,M3669`, `app/ponto/calculador/periodo.py:M762–771`, `app/ponto/calculador/alimentacao.py:90,123–124,177–187` na integração, `app/folha/porta_export.py:M341–353`, `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:387,402` |
| `dia_da_jornada` e dia civil do selo | `MotorBase.calcular_mes` atribui por `id(periodo)` e `_aplicar_teto_pontualidade` publica. Partido e Comercial publicam seus mapas no fechamento. `particionar_ft` no main pode reatribuir o dia na promoção. `app/ponto/motor_calculo_v2.py:1167–1169,2660,2918,3145–3162,3703`, `app/ponto/calculador/regras.py:436–443` | `_dia_de`, o vigia, `reler`, o oráculo e a lavra. A ocorrência civil de férias é a chamada a `localdate(b.timestamp)` no próprio export. O censo AST escreve o retrato dos sítios e a ca

[truncado em 20000 de 22439 caracteres]

## 30/11 02:15 · sessao b877a0a3659d · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Ajustei somente o teste da colisão. Ele carrega o `fio.py` inteiro em memória, verifica que o C6 recebe o par do ato e exige que a costura aceite a concorrente validada 1 s depois. O teste exige um único save e compara `update_fields` como conjunto. [test_os6_relogio_memoria.py:360](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/tests/test_os6_relogio_memoria.py:360) [nao verificado]

Reconstituí o pouso em memória a partir do anexo inline e dos pais no Git da cópia. Conferi contra o texto fornecido as assinaturas e as instruções de `reapontar_resolvedora`, `_colisao_ao_datar` e `salvar_costura`. Identidade byte a byte do módulo inteiro [nao verificado]. `fio_arvore_do_pouso.py:985`, `fio_arvore_do_pouso.py:1009`, `fio_arvore_do_pouso.py:1172`. [nao verificado]

O mutante removeu em memória apenas `, usar_relogio_do_ato(**relogio)` do `with _tx.atomic(savepoint=False)` de `reapontar_resolvedora`. No pouso, a publicação interna junto ao save ficou intacta. [fio.py:1047](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/services/fio.py:1047) · `fio_arvore_do_pouso.py:1091`, `fio_arvore_do_pouso.py:1161`. [nao verificado]

As quatro saídas abaixo mostram **17 outros testes verdes em cada execução**. Nos dois mutantes, só o teste da colisão falhou, na asserção de aceite. [test_os6_relogio_memoria.py:407](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/tests/test_os6_relogio_memoria.py:407) [nao verificado]

```text
Obra original
Ran 18 tests in 0.956s
OK

Obra com mutante
Ran 18 tests in 1.012s
AssertionError: False is not true : pergunta #2: colisao, o fato (orfao_14h, 2026-11-29) ja tem linha encerrada [3]
FAILED (failures=1)

Pouso original [nao verificado]
Ran 18 tests in 0.978s
OK

Pouso com mutante [nao verificado]
Ran 18 tests in 0.985s
AssertionError: False is not true : pergunta #2: colisao, o fato (orfao_14h, 2026-11-29) ja tem linha encerrada [3]
FAILED (failures=1)
```

A certificação cabe ao Code e ao opus verificador. [CLAUDE.md:387](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/CLAUDE.md:387)

LEI-AKITA: origem=carregamento do teste em `test_os6_relogio_memoria.py:400`, testemunha=C6 real em `juizes.py:938` e `juizes.py:1509`, RED=recusa `ja tem linha encerrada [3]` em `test_os6_relogio_memoria.py:407`, quem-mais-le=guarda do destino em `fio.py:912` e lavra em `veredito_lavrado.py:262`, juizes novos=0, padrao=Clock Injection. [nao verificado]

## 30/11 02:11 · sessao d07bd4057eba · PISTA3-NA-ESTEIRA · verificador · origem=Code

## Veredito ver9 — BLOQUEIA

1. **O certificador ainda dá verde com `rc=` duplicado no cabeçalho.** No recorte em memória, `rc=0 <TAB>rc=1` certificou com as demais provas satisfeitas. O coletor separa por espaço e tab e registra os dois tokens, mas só verifica mudança ou perda entre leituras. O certificador conta ocorrências precedidas por espaço literal e deixa passar a segunda. Reproduzi a mesma divergência com `<TAB>oom=1 oom=0`. Emissão desses formatos pelo lançador real [nao verificado]. `bin/suite.sh:363–384` · `bin/pista_certifica.sh:54–61,95–101`.

### 1. Fechamento dos bloqueios e casos de coleta

**BLOQUEIA 1 da ver8 fechado para o contraexemplo original.** A c11 exige `rc=0` em `L1`. Na sequência da ver8, a coleta publica a segunda leitura porque os tokens continuam iguais, o certificador devolve `1` pela posição do `rc=` e a rota chama a VM. A c9 certificou a mesma entrada no recorte. `bin/suite.sh:526–550,597–602` · `bin/pista_certifica.sh:54–59` · `bin/tests/test_pista_certifica.sh:115–123`.

**BLOQUEIA 3 da c10 fechado.** Ao publicar um recibo, a c11 grava o SSH de origem em `recibo_rc` e o status após normalização em `recibo_efetivo`. Em `0 → 255 idêntico → 255 vazio` e `0 → 255 idêntico → 255 idêntico`, a c11 imprime `espera_rc=255 recibo_rc=255`. Em `0 → 255 vazio → 255 vazio`, preserva a primeira publicação e imprime `espera_rc=255 recibo_rc=0`. Reproduzi as três sequências. `bin/suite.sh:511–512,531–545,559–563` · `bin/tests/test_suite_pouso_na_pista.sh:319–334,405–431`.

| Entrada | Resultado na c11 |
|---|---|
| `rc=` duplicado, separado por espaços | O juiz devolve `1`, inclusive com um `rc=0` no cabeçalho e outro `rc=` no corpo. O caso com tab é o bloqueio acima. `bin/pista_certifica.sh:54–59` · `bin/tests/test_pista_certifica.sh:124–126`. |
| `255` vazio e apenas recibo de outro job | O isolamento deixa vazio e a rota termina em infra `71`, antes do log e do juiz. Um `255` **com** bytes de outro job também dá `71`, pela comparação com o bloco bruto guardado. `bin/suite.sh:513–545,559–571`. |
| Duas leituras `0` com blocos diferentes | Se chega à segunda leitura, publica o segundo bloco isolado quando os `rc/sha/oom` já lidos permanecem iguais. Campo novo pode aparecer. Mudança ou perda dá `71` antes do juiz, assim como dois cabeçalhos do ID pedido na mesma leitura. `bin/suite.sh:363–384,513–550` · `bin/tests/test_suite_pouso_na_pista.sh:345–352,438–446`. |
| `oom=` presente e `rc=` ausente | Em leitura com SSH `0`, o juiz devolve `1` e a rota chama a VM. Se um `rc=` já lido desaparece do bloco, a coleta devolve `71` antes do juiz. `bin/suite.sh:378–383,526–529,597–602` · `bin/pista_certifica.sh:54–61`. |

### 2. Escritores e leitores

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `recibo_rc` | `_rota_pista` inicializa e limpa o campo, depois grava `ultimo_erc` para a publicação com bytes. `bin/suite.sh:392,511,538–542`. | A suite imprime o campo no diagnóstico de contradição e na linha `coleta`. O selo de pouso lê essas saídas, distinguindo o SSH `0` preservado do SSH `255` republicado. `bin/suite.sh:533,562` · `bin/tests/test_suite_pouso_na_pista.sh:331,361,408–427,443–444,713–716`. |
| `recibo_efetivo` | `_rota_pista` inicializa e limpa o campo, depois grava `erc` já normalizado para a publicação com bytes. `bin/suite.sh:392,535–543`. | A própria coleta usa o campo para autorizar a comparação de bytes e recuperar o recibo após `255`. O selo o exercita pelas duas decisões e pelas substituições dos mutantes. `bin/suite.sh:531–536` · `bin/tests/test_suite_pouso_na_pista.sh:812–814,823–828,848–852`. |

O certificador recebe SHA, log e `espera.job` e lê o `rc=` textual do recibo. `volta_intermediaria.sh` consome `$?` e agrega `71` como vermelho. A chamada à própria suite via trava devolve o status da VM. Os testes do certificador e de rota usam o arquivo de recibo ou o status do processo. `bin/suite.sh:597–602,713–716,775–776` · `bin/pista_certifica.sh:22–30,54–61` · `bin/volta_intermediaria.sh:33–53` · `bin/tests/test_pista_certifica.sh:54–60` · `bin/tests/test_suite_rota_pista.sh:146–149`.

Na cópia, o uso do significado antigo aparece apenas no código **gerado pelos mutantes** `ignora_recibo_novo`, `reaproveita_pelo_rc_do_ssh` e `compara_pelo_rc_do_ssh`. Leitores externos à cópia [nao verificado]. `bin/tests/test_suite_pouso_na_pista.sh:786–802,815–818,848–852`.

### 3. RED-CERTO e costura

Inverti o delta em memória. Os blobs reconstruídos de `pista_certifica.sh` e `suite.sh` bateram com as pré-imagens do anexo. No recorte, o `rc=0` só no corpo certifica na c9 e no mutante `rc_no_tok`, e recebe `1` na c11. O caso de duplicidade por espaço já recebe `1` na c9. Os dois casos de repetição idêntica reprovam na c9 pela asserção de `recibo_rc`, e a preservação após duas leituras vazias já passa na c9. `bin/pista_certifica.sh:54–61` · `bin/tests/test_pista_certifica.sh:115–126` · `bin/tests/test_suite_pouso_na_pista.sh:319–334,405–431,700–716`.

**Os quatro mutantes novos da coleta morrem no recorte**, com as asserções do selo. `bin/tests/test_suite_pouso_na_pista.sh:700–708,843–852`.

| Mutante | Falha reproduzida |
|---|---|
| `grava_erc_normalizado` | Certifica e imprime origem `0` para os bytes republicados por SSH `255`. `bin/tests/test_suite_pouso_na_pista.sh:410–411,843–844`. |
| `origem_sobrescrita_a_cada_leitura` | Certifica e imprime origem `255` para os bytes guardados do primeiro SSH `0`. `bin/tests/test_suite_pouso_na_pista.sh:328–333,845–847`. |
| `reaproveita_pelo_rc_do_ssh` | A última leitura vazia apaga o guardado. Sai `71` por recibo ausente, e o selo acusa a ausência do diagnóstico de contradição. `bin/suite.sh:535–545,568–571` · `bin/tests/test_suite_pouso_na_pista.sh:405–410,848–850`. |
| `compara_pelo_rc_do_ssh` | O terceiro SSH `255` idêntico dá `71` por saída contraditória, com origem guardada `255`. `bin/tests/test_suite_pouso_na_pista.sh:421–427,851–852`. |

**`recibo_sem_isolamento/caso_verde_outro_job` ainda detecta a retirada do isolamento.** Com isolamento, o juiz recusa por identidade e a VM simulada dá `7`. Sem isolamento, o cabeçalho do outro job casa com o log, o juiz recusa por falta de `rc=` na primeira linha e a VM dá os mesmos `7`. A asserção de identidade é o que mata o mutante na c11. O caso perdeu a demonstração do falso verde que produzia na c9. `caso_recibo_misto` ainda muda de `0` para `7` sem isolamento, e `caso_imagem_de_outro` exige `71` antes de log, juiz ou trava. `bin/tests/test_suite_pouso_na_pista.sh:185–218,563–581,599–607,879–887` · `bin/pista_certifica.sh:54–59`.

`caso_recibo_mais_novo` ainda passa sem comparar os tokens, pois a fixture só muda `leitura=`. Os casos de perda de `oom=`, divergência de SHA e releitura não zero exercitam essa comparação. Já retirar a republicação do `255` idêntico mantém a certificação, mas agora derruba a asserção de origem da c11. `bin/suite.sh:526–543` · `bin/tests/test_suite_pouso_na_pista.sh:345–352,384–415,833–855`.

### 4. Classes de reprovação

- **Segundo juiz e derivação paralela.** Zero juízes novos de certificação. O verde remoto de pouso depende de `cert_rc=0`. A gramática de `rc/oom` continua duplicada entre coleta e juiz, com a divergência de tab reproduzida acima. `bin/suite.sh:372–384,592–615` · `bin/pista_certifica.sh:54–61`.
- **Segundo escritor e relógio.** Um ponto de publicação de `espera.job`, na suite. O juiz escreve em cópias privadas. A estimativa usa o relógio do `ping` remoto. A coleta tem três tentativas, duas pausas de 3 s e keepalive, sem prazo total explícito por `espera`. `bin/suite.sh:425–427,449–462,509–511,538–543,556–558` · `bin/pista_certifica.sh:26–30`.
- **Selo e `except`.** Os quatro mutantes da coleta e `rc_no_tok` mordem no recorte. **0 `except` novos e 0 exceções novas de aceitação** na c11. A repetição idêntica com SSH `255` já era aceita na c9. `bin/suite.sh:531–543` · `bin/tests/test_pista_certifica.sh:119–123` · `bin/tests/test_suite_pouso_na_pista.sh:710–716,843–852`.
- **Campo com dois significados.** A origem e o status efetivo agora têm campos próprios. `fim rc=` ainda imprime `erc` efetivo no ramo certificado e `jrc` textual no histórico. `certifica_rc` registra a decisão do juiz. `bin/suite.sh:541–543,573–574,597–601,619–631`.

**FILA.** Reproduzi dois comportamentos herdados na c9 e na c11. Um log com `FAILED` ainda certifica com as demais provas satisfeitas. Um recibo com `oom=0` e sem linha `imagem=` também pode certificar após três tentativas, pois `imagem=` encerra a coleta antecipadamente e o juiz exige `oom=0` no bloco. Ocorrência em produção [nao verificado]. O ponteiro da cópia segue em `ORDEM-VIVA-2911-1700`. Primeira inteira de pouso da c11 com recibo e duração, carimbo no pouso e estado da main [nao verificado]. `bin/pista_certifica.sh:15–17,54–61,89–101` · `bin/suite.sh:549–564` · `app/docs/BACKLOG.md:8` · `app/docs/RELATO.md:15124`.

A verificação foi em memória, com SSH, I/O e VM simulados, sem escrever arquivos. Os quatro pós-blobs batem com o delta fornecido. A execução integral dos selos, a ordem histórica dos REDs e o vínculo Git dos blobs ao commit informado ficam [nao verificado]. `bin/tests/test_pista_certifica.sh:12–14` · `bin/tests/test_suite_pouso_na_pista.sh:4–9,710–716`.

## 30/11 02:08 · sessao 8c15ff4f7376 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 1.** A c27 fecha a perda do par na colisão, mas o teste da c27 quebra na árvore do pouso. Dos 22 testes em memória de OS6 e costura, 21 passaram. O teste da colisão caiu em `NameError` porque extrai `reapontar_resolvedora` sem `salvar_costura`. Ao incluir a função real só em memória, apareceu a segunda incompatibilidade do mesmo teste: ele espera `chamado_destino` antes de `data_evento` em `update_fields`, e o pouso envia a ordem inversa. O mesmo teste passou com o `fio.py` do pai c27. [test_os6_relogio_memoria.py:394](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:394) · [test_os6_relogio_memoria.py:407](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:407) · [fio.py:1088](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1088) · [fio.py:1159](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1159) [nao verificado]

### 1. Contraexemplo da ver2

Reexecutei a porta, o C6 e a lavra reais, com persistência e transação simuladas. A concorrente respondeu 1 s antes do ato e foi validada 1 s depois. Com par explícito e contexto vazio na entrada, o pouso retornou `(True, '')`, chamou a retratação da concorrente e chegou ao save. Retirando só a publicação da c27 em memória, retornou `já tem linha encerrada [3]` e parou antes do save. Com essa mesma mutação e o par instalado no contexto de entrada, voltou a aceitar. **O bloqueio funcional da ver2 está fechado.** [test_os6_relogio_memoria.py:360](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:360) · [fio.py:1091](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1091) · [fio.py:1195](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1195) · [juizes.py:1497](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:1497) [nao verificado]

### 2. Par observado em memória

| Caminho | Par recebido |
|---|---|
| Religação em `fio.py`, com `religar_celula=True` e contexto vazio na entrada | `_viva_em_competencia_aberta` chamou `pergunta_viva(p)` sem argumentos temporais. O cálculo do C6 recebeu **`hoje=2026-11-29`, `agora=2026-11-30T01:00:00Z`** pelo contexto. A FK gravada na sonda foi `19`. [fio.py:1147](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1147) · [reconciliador.py:900](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:900) · [juizes.py:938](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:938) | [nao verificado]
| Lavra da religação | `lavrar` e o juiz de materialização receberam explicitamente o mesmo par. `julgado_em` ficou `2026-11-30T01:00:00Z`. [fio.py:992](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:992) · [fio.py:1000](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1000) · [veredito_lavrado.py:272](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:272) · [veredito_lavrado.py:280](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:280) | [nao verificado]
| Outro chamador, `reemitir_chamado_do_dia` | O cálculo do C6 recebeu **`(None, None)`** na chamada avulsa e **`(2026-11-29, 2026-11-30T01:00:00Z)`** com o contexto instalado. A chamada ao auxiliar ocorre antes da chamada à porta de costura. [reconciliador.py:1053](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1053) · [reconciliador.py:1099](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1099) · [juizes.py:953](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:953) | [nao verificado]

### 3. Encaixe do merge

O índice e os arquivos da cópia diferem de `AUTO_MERGE` exatamente nos três conflitos. Fora deles, o conteúdo é o automático do Git, inclusive o teste da c27 que ficou vermelho na composição. [MERGE_MSG:3](/home/ronald/saas-hasner/.git/worktrees/wt-os6-pouso-013359/MERGE_MSG:3) · [AUTO_MERGE:1](/home/ronald/saas-hasner/.git/worktrees/wt-os6-pouso-013359/AUTO_MERGE:1) · [test_os6_relogio_memoria.py:360](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:360) [nao verificado]

- **`reconciliador.py`** mantém a rejunção da main antes da absolvição com o par da obra. O auxiliar da religação conserva a chamada sem argumentos temporais. [reconciliador.py:894](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:894) · [reconciliador.py:1545](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1545) [nao verificado]
- **`fio.py`** combina a religação e o save da main com o transporte do relógio da obra. A leitura em `salvar_costura` é a adaptação do encaixe. A publicação interna junto ao save reaplica o mesmo par e ficou redundante com a publicação externa da c27. [fio.py:985](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:985) · [fio.py:1091](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1091) · [fio.py:1160](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1160) [nao verificado]
- **Contrato de saída** combina `data_evento=hoje` da obra com os dois retornos de reúso da main. Os cinco testes AST passaram. A âncora de M2b aparece uma vez na porta. [test_e1_v15e_contrato_de_saida.py:202](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_e1_v15e_contrato_de_saida.py:202) · [test_e1_v15e_contrato_de_saida.py:520](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_e1_v15e_contrato_de_saida.py:520) · [fio.py:1277](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1277) [nao verificado]

### 4. Contexto e classes

- **Quem escreve o contexto.** A porta resolve o par explícito ou herdado e o publica no `atomic`. A publicação interna reaplica o mesmo par no save. O único `ContextVar.set` fica em `entrar_no_ato`; a saída restaura o token anterior. [fio.py:1067](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1067) · [fio.py:1091](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1091) · [fio.py:1161](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1161) · [relogio_ato.py:21](/home/ronald/wt-os6-pouso-013359/app/core/relogio_ato.py:21) · [relogio_ato.py:31](/home/ronald/wt-os6-pouso-013359/app/core/relogio_ato.py:31) [nao verificado]
- **Quem lê a partir da porta.** O C6 lê o contexto na colisão e na religação. A guarda do destino recebe o par explícito e tem leitura ambiente como fallback. `salvar_costura` lê o contexto e repassa o par à lavra, que também tem fallback ambiente quando chamada avulsa. O `post_save` da pergunta encaminha o outbox. [juizes.py:938](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:938) · [fio.py:924](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:924) · [fio.py:1125](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1125) · [fio.py:992](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:992) · [veredito_lavrado.py:262](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:262) · [signals.py:258](/home/ronald/wt-os6-pouso-013359/app/chamados/signals.py:258) [nao verificado]
- **Segundo juiz, segundo escritor e derivação paralela.** A resolução acrescenta zero juízes de vitalidade e zero pontos de escrita da costura. O SQL da absolvição seleciona candidatas e o C6 decide. Costura e rejunção usam o mesmo preparador e save. A FK consulta o juiz do dia do fato. A projeção de `janela_expira_em` continua reproduzindo a regra da janela do C6. [reconciliador.py:748](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:748) · [reconciliador.py:803](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:803) · [fio.py:1147](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1147) · [rejuncao.py:150](/home/ronald/wt-os6-pouso-013359/app/chamados/rejuncao.py:150) · [veredito_lavrado.py:119](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:119) [nao verificado]
- **Relógio fora da borda e fallback.** No ato com par, colisão, religação e lavra usaram o horizonte recebido. No avulso, o C6 pode ler `localdate()` ao chegar à janela, a lavra pode ler `now()`, o C2 lê `now()` no ramo de `parcial_so_lista` e o encerrador de órfãs pode ler `now()` por candidata. A guarda de órfãs também continua retornando `None` antes do C6 quando a resposta gravada é 1 s posterior ao horizonte, como reproduzido em memória. [juizes.py:642](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:642) · [veredito_lavrado.py:265](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:265) · [reconciliador.py:1025](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1025) · [reconciliador.py:1302](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1302) · [reconciliador.py:1226](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1226) [nao verificado]
- **`except` novo.** Zero nos três conflitos contra cada pai. Na árvore inteira, zero adições contra a main e quatro contra a obra, todas herdadas da main. [reconciliador.py:1577](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1577) · [motor_calculo_v2.py:1583](/home/ronald/wt-os6-pouso-013359/app/ponto/motor_calculo_v2.py:1583) · [hook_stop_fila1.py:769](/home/ronald/wt-os6-pouso-013359/bin/hook_stop_fila1.py:769) · [hook_stop_fila1.py:791](/home/ronald/wt-os6-pouso-013359/bin/hook_stop_fila1.py:791) · [hook_stop_fila1.py:794](/home/ronald/wt-os6-pouso-013359/bin/hook_stop_fila1.py:794) [nao verificado]
- **Selo sem mordida.** O teste de costura continuou verde ao retirar a publicação externa do par. Ele chama a porta sem relógio e usa dublê do auxiliar. O teste do consumidor também continuou verde ao retirar a chamada da rejunção das perguntas. [test_raiz_disputa_costura.py:111](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_raiz_disputa_costura.py:111) · [test_raiz_disputa_costura.py:152](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_raiz_disputa_costura.py:152) · [test_os6_relogio_memoria.py:335](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:335) [nao verificado]
- **Campo com dois significados.** `data_evento` guarda o dia do turno para fato e o dia civil da emissão para conversa. A religação exclui conversa. [models.py:3153](/home/ronald/wt-os6-pouso-013359/app/chamados/models.py:3153) · [models.py:3173](/home/ronald/wt-os6-pouso-013359/app/chamados/models.py:3173) · [fio.py:1141](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1141) [nao verificado]

Execução em produção e matriz Django/PostgreSQL [nao verificado].

## 30/11 02:08 · sessao c8f6ee73c095 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

**BLOQUEIA 3 — TELA-DIZ-TIPO-DO-TOQUE, ver2.**

1. **A catraca ainda deixa passar julgamento cru por chave de dicionário.** Reinseri `batida['tipo'] == 'E'` em cada kernel e no serializador. O selo passou nos três. A variante `batida.tipo == 'E'` foi barrada nos três. O teto zero fechou a vaga para atributo. O detector só reconhece `ast.Attribute`, embora o dado novo chegue justamente por `['tipo']`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:19-26,43-56,85-101` · `app/ponto/services/resposta_batida.py:12-18`
2. **Os dois testes alterados de justificativa deixam passar a perda do motivo.** Rodei os corpos dos testes com a view e os serviços reais, usando estado e transação em memória. Os dois passaram quando o leitor voltou a imprimir o dict inteiro e quando substituí o motivo por `TEXTO SEM O MOTIVO`. No lote, o teste só verifica a reversão do estado. No um a um, a asserção só exige a palavra `recusada`. `app/ponto/tests/test_justificativa_encerra_origem.py:323-343,566-594` · `app/ponto/views.py:1854-1857,1872-1889` · `app/ponto/services/justificativa.py:195-196,492-493`
3. **O catálogo estrito introduz uma exceção na resposta ao toque.** Em memória, uma oposta sintética com `tipo='X'` e um toque válido `E` chegaram ao serializador pelos dois kernels. O tipo3 devolveu `ignorada_intervalo`. O tipo4 levantou `KeyError('X')` antes do envelope. A consulta exclui somente o tipo pedido, e o modelo declara `choices` no campo. A existência de registros assim em produção é [nao verificado]. `app/ponto/registro_batida.py:103-119` · `app/ponto/models.py:11-15,25-28,105-112` · `app/ponto/services/resposta_batida.py:12-21` · `app/api/views.py:669-670` · `app/api/views_core.py:660-661`

### Os quatro bloqueios da ver1

| Ver1 | Contraexemplo reexecutado e resultado no tipo4 |
|---|---|
| 1. `ja_registrada` descartava a frase | **Fechado.** Nos dois kernels, o dedup antecipado devolveu “Saída já registrada às 18:00” e o reuso da porta devolveu “Entrada já registrada às 18:02”. O JS tipo3 mostrou a frase fixa nos quatro casos. O tipo4 exibiu a frase devolvida em todos. `app/templates/ponto/bater_ponto_v2.html:163-179` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242-253` |
| 2. `conflito` tinha dois contratos | **Fechado.** Na classe da ver1, `str`, concatenação e JSON descartaram `.batida`. `copy`, `deepcopy` e a reconstrução por pickle levantaram `TypeError`. A porta tipo4 passou a entregar o mesmo dict nos três ramos, com `motivo` textual e `batida` preenchida na recusa por colisão. O teste passou nas três variantes, incluindo as cópias. `app/ponto/registro_batida.py:129-132,163-187` · `app/ponto/tests/test_dedup_retratada_c2.py:266-293` |
| 3. Uma vaga de tipo cru em cada kernel | **Fechado para o contraexemplo original.** Restaurar os tetos a `1` fez o teste novo falhar nos dois kernels com `AssertionError not raised`. Com teto `0`, a reinserção de `.tipo == 'E'` foi detectada. A reinserção com `['tipo']` sobreviveu, conforme o bloqueio 1. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:19-26,43-56,85-101` |
| 4. Fallback falso e reenfileiramento após 2xx | **Fechado nos casos da ver1.** Com `mensagem` ausente, o tipo3 inventou a frase de colisão. Com `{"toString":null}`, a conversão lançou `TypeError` e a fila recebeu uma inclusão. No tipo4, os dois avisos ficaram sem texto e a fila recebeu zero inclusões. Retirar somente a guarda textual restaurou a inclusão. `app/templates/ponto/bater_ponto_v2.html:163-181,366-385` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:76-79,255-264` |

### RED-CERTO

| Teste novo ou alterado | Resultado em memória | [nao verificado]
|---|---|
| C2, contrato nos três ramos | **Morde.** O retorno antigo falha na exigência de `dict` nos três ramos. Mantendo o dict e zerando o retrato da colisão automática, falha na igualdade do conteúdo. `app/ponto/tests/test_dedup_retratada_c2.py:266-293` |
| C2, catálogo do rótulo | **Morde.** Restaurar o ternário produziu `Saida` em vez de `Partida` nos dois kernels. `app/ponto/tests/test_dedup_retratada_c2.py:295-305` |
| C2, oposta mais recente | **Morde.** Restaurar o formato antigo falha ao indexar `motivo`. Mantendo o dict e trocando `[-1]` por `[0]`, falha no retrato, pois recebe `id=1` em vez de `id=2`. `app/ponto/registro_batida.py:168-175` · `app/ponto/tests/test_dedup_retratada_c2.py:307-320` |
| Catraca, comparação reinserida | **Morde atributo e deixa passar chave.** O próprio teste fica vermelho com o teto antigo. O mutante por chave deixa verdes tanto o selo quanto o teste que o verifica. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:43-56,73-101` |
| Tela, `ja_registrada`, mensagem ausente e mensagem inconversível | **Os três mordem.** No tipo3, as falhas foram respectivamente frase fixa em quatro casos, texto indevido em quatro casos e uma inclusão offline em cada casca. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242-264` |
| Tela, motivo de colisão após retratação | **Sobrevive ao tipo3.** Ele já entregava a mesma frase. O teste morde a troca da frase da API por `Batida recusada.` nas duas cascas. É uma regressão da regra anterior de leitura da frase, com a sonda adaptada no delta. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:233-240` · `app/ponto/tests/test_dedup_retratada_c2.py:251-260` |
| Tela, casos herdados que passam pela sonda alterada | O caso de resposta incompleta, o tipo oposto ao toque e os dois testes de horário passam no tipo3. Seus mutantes específicos falham por confirmação indevida, título do toque, hora fixa e aceitação de hora inválida ou truncada. O caso `ok` passou como controle positivo. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:188-231` |
| BUG-PAR e competência, três asserções migradas para `['motivo']` | **Mordem.** O formato textual antigo falha ao indexar. Remover a recusa correspondente faz os testes falharem porque uma batida é criada. Rodei as asserções dos testes com a porta real e a fixture em memória. `app/chamados/tests/test_bug_par_projetado.py:973-984` · `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:28-34,56-64` |
| Justificativa, lote e um a um | **Sobrevivem à perda do motivo.** Os dois mutantes e os resultados estão no bloqueio 2. `app/ponto/tests/test_justificativa_encerra_origem.py:337-343,583-594` |

### Quem escreve e quem lê

| Campo | Escritores e leitores |
|---|---|
| `conflito['motivo']` | `registrar_batida` escreve o texto de colisão ou aproveita a recusa de `competencia_fechada`, acrescentando o instante. Leem a aprovação em lote, as duas portas de justificativa, a exceção autorizada, o veredito de célula, a materialização de disputa por hora ou âncora e a regularização externa. Na disputa, o catálogo traduz o texto para código e o fluxo leva a recusa à pergunta, ao fio e à resposta. Na regularização, as duas APIs e a web leem os erros já formatados. `app/ponto/registro_batida.py:163-181` · `app/ponto/janelas.py:75-89` · `app/ponto/views.py:1854-1869` · `app/ponto/services/justificativa.py:195-205,492-501` · `app/chamados/services/acoes_chamado.py:52-56` · `app/ponto/services/veredito_celula.py:328-336` · `app/chamados/services/materializacao.py:1618-1654,1736-1740,1801-1825,2141-2142` · `app/chamados/catalogo/recusa.py:96-107` · `app/chamados/services/validacao.py:697-701,874-885` · `app/chamados/services/regularizacao_ext.py:78-89` · `app/api/views.py:3000-3008` · `app/api/views_core.py:1292-1299` · `app/chamados/views_regularizacao.py:217-222` |
| `conflito['batida']` | A consulta da porta projeta `id`, `tipo`, `timestamp`, `sequencia` das opostas vivas, ordenadas por instante e PK. A porta entrega a última na recusa automática, e `None` na competência fechada ou na criação humana com conflito. Os dois kernels encaminham o dict ao mesmo serializador, que lê o retrato. A triagem legada descarta o dict. O comando de ensaio também descarta o segundo retorno. `app/ponto/registro_batida.py:94-119,163-181` · `app/api/views.py:654-673` · `app/api/views_core.py:645-664` · `app/ponto/services/resposta_batida.py:7-24` · `app/ponto/services/triagem_batida.py:698-725` · `app/ponto/management/commands/testar_pwa.py:184,198,219,228-229` |
| `mensagem` do JSON | É escrita pelos kernels no `ok` e no dedup antecipado, e pelo helper na colisão e no reuso. A v2 lê `mensagem` em `ja_registrada` e `ignorada_intervalo`. No `ok`, monta título e cor com `tipo` e extrai `HH:MM` do `timestamp`. O sync PWA baixa a pendência após HTTP 2xx com JSON legível, sem consultar `mensagem`, `tipo` ou `status` do corpo. No 400 lê `erro`. `app/api/views.py:531-545,781-802` · `app/api/views_core.py:517-531,775-796` · `app/ponto/services/resposta_batida.py:14-24,38-50` · `app/templates/ponto/bater_ponto_v2.html:159-181,367-375` · `app/static/pwa.js:153-179` |
| `tipo` enviado e exibido | `proximo_tipo_de` alimenta o formulário. O navegador lê o toque para POST e fila offline. Os kernels podem corrigi-lo pelos juízes de turno e marcos antes de passar o valor à porta. Em `ok`, publicam o tipo passado à criação. No dedup antecipado o filtro exige o mesmo tipo. No reuso e na colisão, publicam o tipo do registro retornado ou observado. A triagem legada escreve `tipo_batida` no contexto de sucesso e as telas renderizadas leem esse campo. `app/core/juizes.py:215-224` · `app/ponto/services/triagem_batida.py:198-204,757-760` · `app/templates/ponto/bater_ponto_v2.html:42-53,102-110,159-179,352-395` · `app/api/views.py:528-541,569-600,654-655,791-797` · `app/api/views_core.py:514-527,555-586,645-646,785-791` · `app/ponto/registro_batida.py:176-187` · `app/ponto/services/resposta_batida.py:12-21,38-47` · `app/templates/ponto/triagem/apto.html:4-17` |

A configuração da cópia encaminha `/api/ponto/*` ao `saas_core`, cujo URLConf usa `views_core`. O URLConf da UI usa `views`. As duas bases web carregam `pwa.js`. O APK nativo está documentado como cliente do mesmo endpoint, identificado pelo `device_id`. O que o APK exibe em cada resposta é [nao verificado]. `Caddyfile:7-10` · `app/config/urls_core.py:4-6` · `app/api/urls_core.py:5-14` · `app/config/urls.py:37` · `app/api/urls.py:67` · `app/templates/base.html:20` · `app/templates/base_app.html:20` · `app/ponto/registro_batida.py:53-61` · `app/docs/BACKLOG.md:2455`

### Classes da lei

- **Segundo juiz e derivação paralela.** O delta delega o rótulo da colisão a `Batida.TIPO_CHOICES`. A triagem legada ainda refaz a seleção da oposta e escreve frase própria. Na mesma sonda de retratação pós-porta, devolveu `id=None` e `tipo=None`, enquanto ambos os kernels devolveram `id=2`. A materialização institucional volta ao próprio `colisoes_tipo_oposto` quando precisa de todos os PKs. A releitura legada já está registrada na fila. `app/ponto/services/resposta_batida.py:12-21` · `app/ponto/services/triagem_batida.py:700-722` · `app/ponto/tests/test_dedup_retratada_c2.py:251-260,322-335` · `app/chamados/services/materializacao.py:1638-1646` · `app/docs/BACKLOG.md:2534`
- **Segundo escritor, relógio e `except`.** O censo AST da porta e sua contraprova passaram. A criação de `Batida` continua em `registro_batida.py`. No caminho alterado, o relógio do fato entra pelas APIs e o serializador converte o instante recebido. A retratação administrativa já lê `now()` dentro da sua porta. O `except` do veredito e os `catch` da v2 já existiam. `app/core/portas.py:98-105` · `app/ponto/tests/test_chokepoint_batida_gate.py:42-74` · `app/ponto/registro_batida.py:176-187,293-302` · `app/api/views.py:497-508` · `app/api/views_core.py:483-495` · `app/api/hora_do_aparelho.py:124-153` · `app/ponto/services/resposta_batida.py:7-21` · `app/ponto/services/veredito_celula.py:328-336` · `app/templates/ponto/bater_ponto_v2.html:167-169,366-397`
- **Dois significados e fallback.** `motivo` é o texto interno, também usado pelo catálogo institucional para identificar a classe da recusa. `batida` é o retrato da oposta ou `None`. `mensagem` é a frase pública. A v2 mantém o aviso de confirmação indisponível para resposta desconhecida ou incompleta e o texto de erro HTTP quando falta `erro`. Para as duas recusas reconhecidas, usa apenas a mensagem textual recebida. `app/ponto/registro_batida.py:129-132,163-181` · `app/chamados/catalogo/recusa.py:96-107` · `app/ponto/services/resposta_batida.py:12-24` · `app/templates/ponto/bater_ponto_v2.html:163-181,372-375`
- **Batida de chão barrada em runtime.** A L-030 continua parcial. Os dois kernels devolvem 403 para desligado e férias, a porta recusa a colisão automática em 60/300 s e a v2 exige selfie antes do POST. Registrei essas barreiras herdadas fora da contagem dos três bloqueios do tipo4. A exceção nova na serialização da colisão está no bloqueio 3. `CLAUDE.md:145-148` · `app/docs/LEIS.md:78,168` · `app/docs/BACKLOG.md:2435,2514` · `app/api/views.py:403-411` · `app/api/views_core.py:389-397` · `app/ponto/registro_batida.py:21-32,168-175` · `app/templates/ponto/bater_ponto_v2.html:330-335,352-357`

Os 15 blobs da cópia coincidiram com o lado tipo4 do delta. Em somente leitura, passaram 48 casos Python/AST e as nove asserções da tela com o JS real em V8 e dublês em memória. O smoke Chromium completo, o ORM real, o isolamento SQL, a ancestralidade do hash e a incidência em produção ficam [nao verificado]. `CLAUDE.md:382-389` · `app/ponto/tests/test_dedup_retratada_c2.py:1-5` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:163-186`

## 30/11 02:05 · sessao dad464015b5b · RAMO2-HERANCA-VAO · construtor · origem=Code

A c15 corrige a FT atual, a perda de períodos nos cards, as leituras repetidas do PDF e o repasse do relógio da borda. A cobertura, a dobra e o `720/0` pela entrada do fechamento ficaram em **PAROU** no produtor do dia da jornada. [FT](ponto/calculador/regras.py:434) · [Cards](ponto/services/espelho.py:435) · [PDF](relatorios/pdf_espelho.py:231) · [Relógio](relatorios/cartao_pela_celula.py:325) · [Herança](ponto/motor_calculo_v2.py:2605)

### A · Motor

| Caso | Resultado |
|---|---|
| Cobertura | **PAROU.** A sonda reproduziu **240 min de HE**, contra **0** esperado. A geometria atribui a entrada de 00:10 a 11/06 e a herança publica 10/06. [RED](ponto/tests/test_motor_partido_dia_do_turno.py:77) · [Origem](ponto/motor_calculo_v2.py:2608) |
| HE100-feriado | **PAROU.** A sonda reproduziu **0 min**, contra **240** esperados. A cobertura chega à dobra com 10/06 publicado. [RED](ponto/tests/test_motor_partido_dia_do_turno.py:80) · [Dobra](ponto/motor_calculo_v2.py:3296) |
| Agrupamento do Partido | **PAROU na origem.** O agrupador já lê `resultado.dia_da_jornada[id(p)]`. O RED de Comercial e Partido lendo o dia herdado passou em memória. [Leitor](ponto/motor_calculo_v2.py:3158) · [RED](ponto/tests/test_ramo2_heranca_vao.py:297) |
| Dia da dobra | **PAROU na origem.** A dobra recebe o dia do grupo já formado pelo mapa publicado. Corrigir o grupo da cobertura exige mudar o dia escrito pelo `MotorBase`. [Leitor](ponto/motor_calculo_v2.py:3296) · [Escritor](ponto/motor_calculo_v2.py:2677) |

**Frase de aval necessária:** “Libero alterar a decisão de `MotorBase.calcular_mes` que publica `dia_da_jornada[id(p)]`, para separar a cobertura que a geometria abre em outro turno da cauda que deve herdar, preservando os REDs da RAMO2 e do FERIADO-UM-JUIZ c4.” [Decisão](ponto/motor_calculo_v2.py:2605) · [RED da herança](ponto/tests/test_ramo2_heranca_vao.py:63) · [RED c4](ponto/tests/test_feriado_um_juiz_porta.py:543)

### B · Bloqueios da ver1

1. **Fechamento — PAROU.** A mesma fixture deu **720/0 sem competência** e **240/480 com competência**, com a carga das bordas ligada nos dois ensaios. A entrada real informa a competência, e o fechamento retira do pad o turno externo antes da herança. O RED c4 de borda exige essa separação na fixture vizinha. O aval precisaria dizer: “Libero rever o corte da borda em `apurar_por_fatia` junto à publicação da herança, com `720/0` pela entrada real do fechamento na RAMO2 e 4 h trabalhadas na véspera mais 4 h de HE100 no feriado nas duas lavras do c4.” [Fixture RAMO2](ponto/tests/test_ramo2_heranca_vao.py:63) · [Corte](ponto/services/fechamento.py:156) · [Entrada real](ponto/services/fechamento.py:967) · [RED c4 de borda](ponto/tests/test_feriado_um_juiz.py:981) · [Duas lavras](ponto/tests/test_feriado_um_juiz_porta.py:543)
2. **FT — curada no ramo atual.** A partição exige a chave de jornada publicada. Para a rubrica, usa o corte ou uma resposta confirmada da geometria. Quando a geometria não respondeu, consulta a jornada publicada. **PAROU no contrato histórico de `_dia_de`**, cujo teste exige data civil quando a chave não existe. Mudar esse contrato ou reagrupar as promoções exige aval para a lavra e para as rubricas afetadas pelo rateio do suprimido. [Partição](ponto/calculador/regras.py:418) · [Contrato histórico](ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:68) · [Rateio](ponto/services/dia_pago.py:139)
3. **Projeção — curada nos cards e nas leituras repetidas.** O espelho conserva os períodos com entrada igual, como já faz a API. O PDF lê a soma, as linhas e os insumos do espelho, consulta sua grade uma vez e aplica a folha uma vez. **PAROU na paridade integral com o fechamento.** Igualar a competência depende do item 1. Igualar o contador de turnos também exige definir qual número vale: o teste do PDF exige turnos geométricos, e a tela conta períodos apurados. [Cards](ponto/services/espelho.py:435) · [API](api/views.py:1469) · [Coletor](relatorios/pdf_espelho.py:238) · [Competência](ponto/services/espelho.py:1259) · [Contador da tela](ponto/services/espelho.py:445) · [Teste do PDF](relatorios/tests/test_cartao_auditavel.py:98)
4. **Teto e relógio — curados.** Se a janela começa depois de ontem, o PDF devolve zero horas e zero linhas. Na janela com dias encerrados, apuração, turnos e linhas usam o mesmo fim. O fim pedido identifica a competência da folha. PDF e tela passam o instante da borda a `folha_manda`, que o passa ao juiz de turno vivo e ao fechamento online. [Teto](relatorios/pdf_espelho.py:194) · [Turnos](relatorios/pdf_espelho.py:251) · [Folha](relatorios/pdf_espelho.py:320) · [Tela](ponto/services/espelho.py:1321) · [Relógio da folha](relatorios/cartao_pela_celula.py:325) · [Fechamento](ponto/services/fechamento.py:826)

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `dia_da_jornada`, `dia_do_corte_da_virada`, `dia_da_rubrica` | O `MotorBase` escreve a jornada por identidade e o fechamento compõe os mapas e publica o corte. A FT lê ambos e decide `dia_da_rubrica` só para a partição. Lavra, espelho, API e PDF leem a jornada publicada. [Motor](ponto/motor_calculo_v2.py:2677) · [Composição](ponto/services/fechamento.py:478) · [FT](ponto/calculador/regras.py:434) · [Lavra](ponto/services/dia_pago.py:261) · [Espelho](ponto/services/espelho.py:442) · [API](api/views.py:1471) · [PDF](relatorios/pdf_espelho.py:281) |
| `celulas`, `escalas`, `previstas`, `efeitos`, `turnos`, `resumo` | As portas de escala e ausência entregam os insumos a `autoridade_do_periodo`, que os publica. `montar_dias` escreve os cards e o subtotal. O PDF lê essas publicações, consulta `vinculo_do_dia` com os insumos recebidos e entrega linhas e resumo ao render. [Carga](ponto/services/espelho.py:1060) · [Publicação](ponto/services/espelho.py:1219) · [Subtotal](ponto/services/espelho.py:458) · [PDF](relatorios/pdf_espelho.py:241) · [Render](relatorios/pdf_espelho.py:555) |
| `agora`, `datas_turno_aberto`, `datas_em_aberto`, `dias_em_aberto` | As bordas capturam `agora`. Espelho e PDF publicam os dias com períodos abertos. `folha_manda` lê a lista e o instante, publica os dias em aberto e a contagem. A palavra do dia e o calendário leem a lista. [Borda do PDF](relatorios/pdf_espelho.py:783) · [Borda da tela](ponto/views.py:101) · [Espelho](ponto/services/espelho.py:466) · [PDF](relatorios/pdf_espelho.py:311) · [Escritor](relatorios/cartao_pela_celula.py:405) · [Calendário](colaboradores/services/calendario.py:616) |

### RED-CERTO e recorte

Em memória, com substitutos para Django, ORM e ReportLab, a c14 deu **15 testes, 16 falhas por asserção e zero erros**. A cura deu **15/15 verdes**. Cada um dos **15 mutantes** abaixo voltou a falhar por asserção. O recorte em memória deu `Ran 53 tests — OK`, e as duas catracas de contagem e linhas passaram após registrar as linhas deslocadas. No Partido, `Ran 8 tests — FAILED (failures=2)` reproduziu os dois bloqueios de cobertura e feriado. [REDs de ponto](ponto/tests/test_ramo2_heranca_vao.py:82) · [REDs de relatórios](relatorios/tests/test_ramo2_c15_pdf.py:60) · [Catraca](core/tests/test_medida_turno_do_par.py:552) · [Partido](ponto/tests/test_motor_partido_dia_do_turno.py:77)

| Mutantes aplicados em memória | Motivo do RED | [nao verificado]
|---|---|
| Aceitar a primeira resposta de `_dia_do_turno_do_par`. Voltar a `_dia_de` no ramo atual. | Feriado invertido entre jornada e dia civil. Chave ausente aceita. [Testes](ponto/tests/test_ramo2_heranca_vao.py:82) |
| Indexar cards pela entrada. Marcar período aberto pela entrada no PDF. | Primeiro card perdido. Dia do período fechado também marcado como aberto. [Card](ponto/tests/test_ramo2_heranca_vao.py:624) · [PDF](relatorios/tests/test_ramo2_c15_pdf.py:92) |
| Repetir separadamente a soma, a aplicação da folha ou a consulta à grade. Restaurar as recargas do PDF. | Duas chamadas em cada um dos três primeiros casos. Na recarga, `0/0` em vez de `8 h previstas/0,5 h de abono`. [Testes](relatorios/tests/test_ramo2_c15_pdf.py:60) |
| Consultar turnos também pelo fim pedido. Restaurar `max(data_ini, ultimo_dia)`. | Duas consultas com fins distintos. Documento vazio volta a somar 4 h. [Testes](relatorios/tests/test_ramo2_c15_pdf.py:88) |
| Omitir `agora` separadamente no PDF, na tela e na chamada de `fechamento_lido` ao recálculo. Remover a recusa de `None`. Restaurar `timezone.now()` incondicional no recálculo. | Instante perdido em cada repasse. `None` aceito. Relógio do processo chamado. [Testes](relatorios/tests/test_ramo2_c15_pdf.py:109) |

O selo **REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE** passou em memória. O RED c4 da partição também passou e voltou a falhar quando o mutante regravou `dia_da_jornada`. As duas lavras com ORM, os bytes do PDF e a paridade em produção ficam **[nao verificado]**. [Selo dos oito](ponto/tests/test_regua_do_periodo_vem_da_janela.py:300) · [RED c4](ponto/tests/test_feriado_um_juiz.py:956) · [Lavras c4](ponto/tests/test_feriado_um_juiz_porta.py:543)

O recorte Django parou antes de executar testes. [Entrada do runner](manage.py:11) [nao verificado]

```text
$ PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto relatorios folha --settings=config.settings.ci --noinput
ModuleNotFoundError: No module named 'django.core'
ImportError: Couldn't import Django.
```

Certificação do Code e verificação do opus **[nao verificado]**.

**LEI-AKITA:** origem=`ponto/motor_calculo_v2.py:2677`, `ponto/services/espelho.py:1219`, `relatorios/cartao_pela_celula.py:426`, testemunha=`relatorios/pdf_espelho.py:238`, RED=`ponto/tests/test_ramo2_heranca_vao.py:82` e `relatorios/tests/test_ramo2_c15_pdf.py:60`, quem-mais-le=`api/views.py:1471` e `colaboradores/services/calendario.py:616`, juízes novos=0 (`ponto/calculador/regras.py:434`, `relatorios/cartao_pela_celula.py:405`), padrão=ler o dia publicado pela identidade do período e usar o instante recebido da borda (`ponto/services/espelho.py:442`, `relatorios/cartao_pela_celula.py:327`).

## 30/11 02:04 · sessao ead35e6decd0 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

Implementei o despacho e a regra `OBRA PARADA` em [bin/rc_sem_colher.py](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-013612/bin/rc_sem_colher.py:472). Foi o único arquivo alterado na cópia. O `JUIZ-FECHADA` classifica `test_rc_sem_colher.sh` como fechado pelo conteúdo da própria base. Rodei o selo ampliado em uma raiz falsa com arquivos independentes e deixei o diff no histórico da execução para o opus. `bin/tests/test_rc_sem_colher.sh:3`, `bin/codex_pergunta.sh:277–287,332–335`

### Despacho e parada

A sessão publica `logs/<OBRA>/PROXIMO.md` depois de preparar o lançador. `lanca` e `rc` são relativos à pasta da obra. O formato está documentado em `bin/rc_sem_colher.py:75–92`.

```yaml
quem: codex
passo: verificador
lanca: v2/lanca.sh
rc: v1/r.rc
```

- Só `quem: codex` permite despacho. Passo proibido, merge, integração, conflito, `quem` ausente ou inválido e pausa acordam a sessão com o motivo. O rc 2 ou 75 do wrapper libera a reserva e preserva o `PROXIMO.md`. `bin/rc_sem_colher.py:507–533,558–631`
- O juiz registra o hash do plano e a pasta do relance sob `flock` antes de iniciar o processo. D2 refez o `.rc` com outro minuto e manteve o mesmo `PROXIMO.md`. A segunda rodada produziu `despachados=0`, uma única marca no RELATO e nenhum novo recibo. Os dois tipos de relance também tiveram uma segunda tentativa barrada. `bin/rc_sem_colher.py:550–583`, selo proposto:859–1074
- `OBRA PARADA` inclui qualquer obra não pousada de RAIAS. O prazo usa o maior entre o fim do minuto da colheita e o mtime da volta montada sem `.rc`. Lease viva, `ESPERANDO` provado, censo vivo e `PAREI` próprio suprimem a linha. D8 retornou `OBRA PARADA OB-B suite/suite.rc desde=11:44 passo=verificador devido` com rc 3. `bin/rc_sem_colher.py:366–436,468–504,730–740`
- O lançador roda em outra sessão com stdin, stdout e stderr em `/dev/null`. A chamada do juiz aguarda o retorno do lançador para distinguir a recusa 2/75 e gravar a marca. Com o wrapper atual, essa espera pode durar até o fim da execução. `bin/rc_sem_colher.py:575–583`, `bin/codex_pergunta.sh:980–982`

### RED e vizinhos

O selo ampliado saiu **rc 0** em raiz falsa. Os 25 cenários ficaram vermelhos na c6 e passaram com a cura. Os 28 mutantes novos morreram por asserção. Para o selo legado, usei um HEAD simulado para o BACKLOG do fixture, sem executar commits. Abaixo estão trechos da saída na c6. `bin/tests/test_rc_sem_colher.sh:72–79,855–874`, selo proposto:859–1098,1237–1285

| Caso | Saída na c6 e motivo do RED |
|---|---|
| R1, R3, R5, R6 | `rc=3`, `RC SEM PROXIMA OB-B v1/r.rc 11:40 colhido=11:43`. Faltou a classe `OBRA PARADA`, inclusive a testemunha de controle de R6. |
| R2 | `rc=0`, `RESUMO sem_colher=0 sem_proxima=0 min_idade=0 ociosas=0`. A volta montada ficou sem aviso. |
| R4 | `RC SEM PROXIMA PUSH v1/r.rc 11:40 colhido=11:43`. A saída também deixou de registrar a parada de OB-B. |
| D1 e D2 | `rc=0`, `recibo=False marca=False` na primeira rodada. |
| D3, D4, D5, D6, D7 | `rc=0`, sem motivo `PROXIMO`. D5 também ficou sem tentativa do lançador falso. |
| D8 | `rc=0`, `RESUMO sem_colher=0 sem_proxima=0 min_idade=0 ociosas=0`, sem o aviso devido à sessão. |

R7 morreu ao retirar o filtro de RAIAS em R4 e ao trocar o início pelo mtime do `.rc` em R2. Os demais mutantes retiraram a lista, limitaram-na à cabeça, suprimiram timeout, aceitaram pousada, ignoraram provas de vida, descartaram o mtime da montagem ou mantiveram a parada após `.rc` novo. No despacho, retiraram marca, `setsid`, reserva, lista de passos, inspeção do lançador, pausa, tratamento de 2/75, motivo de merge, exigência de `quem`, parada com plano de sessão ou teto de um relance. Selo proposto:1237–1285, `bin/rc_sem_colher.py:472–633`

- `test_hook_stop_borda`, `test_hook_esperando_com_prova`, `test_censo_antes_da_vaga` e `test_hook_parei_so_lei` saíram **rc 0** na base e na cura. `bin/tests/test_hook_stop_borda.sh:37`, `bin/tests/test_hook_esperando_com_prova.sh:30`, `bin/tests/test_censo_antes_da_vaga.sh:29`, `bin/tests/test_hook_parei_so_lei.sh:36`
- `test_disjuntor` saiu **rc 2** nas duas, com as mesmas nove falhas na raiz falsa. Foram `b3_codex`, `b3cx_porta_dispara`, `b3cx_porta_libera`, `b3cx_resposta_trava`, os quatro `controle-` correspondentes e `mutante-cx12-sidecar-preso-passa`. O fixture de merge teve as mutações Git bloqueadas, e a âncora do mutante `cx12` já faltava na base. `bin/tests/test_disjuntor.sh:1299–1313,1655,1738,1946`

### Quem escreve, quem lê e a cadência

| Campo ou saída | Escritor e leitor |
|---|---|
| `quem`, `passo`, `lanca`, `rc` | A sessão escreve. `_le_proximo` lê os quatro campos. `despacha` usa `quem` para autorizar, `passo` para limitar a ação, `lanca` para localizar o script e `rc` para ligar o plano ao resultado. `bin/rc_sem_colher.py:75–92,173–190,515–533,589–631` |
| Marca no RELATO | O juiz escreve `- HH:MM colhido <OBRA> <rc rel> (HH:MM) rc=N`. `marcas_datadas` lê as horas, a obra e o caminho para `sem_colher` e `_colheita`. O `rc=N` fica registrado na linha, e o número usado para decidir relance vem do próprio `.rc`. `bin/rc_sem_colher.py:142–161,249–307,536–547,599–621` |
| `paradas` e `despachados` | `main` escreve os dois contadores em `--resumo`. `ESPERA_UNICA` chama sem essa flag e usa o rc 3 para pular o laço e devolver a saída à sessão. Consumo dos campos pelo ESTADO/vercodex [nao verificado]. `bin/rc_sem_colher.py:730–740`, `bin/disjuntor.py:2145–2151` |

Nenhum chamador da cópia garante uma chamada a cada dois minutos. `ESPERA_UNICA` chama na entrada e pode ficar até 300 s no laço. Ao opus cabe, em `hook_stop_fila1.py`, chamar o juiz existente quando vencerem 120 s entre invocações do Stop, antes das liberações por `PAREI` ou `ESPERANDO`, e encaminhar a saída do rc 3 à sessão. Para cobrir 120 s **sem invocações do Stop**, a própria `ESPERA_UNICA` precisa reconsultar o juiz dentro da espera. `bin/hook_stop_fila1.py:1742–1758`, `bin/disjuntor.py:2144–2151`

LEI-AKITA: origem=`PROXIMO.md`, RAIAS, RELATO e a foto de `logs/` (bin/rc_sem_colher.py:75,196,472), testemunha=recibo falso, marca, rc e contadores (selo proposto:859–1074), RED=25 na c6 e 28 mutantes mortos (selo proposto:1088,1237), quem-mais-le=`ESPERA_UNICA` (bin/disjuntor.py:2149), juizes novos=0 de domínio (bin/rc_sem_colher.py:2), padrao=n/a (instrumento).

## 30/11 02:01 · sessao f7395f05f11c · INVENTARIO-PELA-REGRA · leitura · origem=Code

### Classe (10) · J.A., competência 11

**Viva sem dona** — `INVENTARIO-PELA-REGRA` mede a divergência, `INVENTARIO-CLASSES-ACHADOS-1720` a registra e `O48` responde pelo universo comum do escritor e das telas. Obra encarregada de corrigir a divergência entre universo e gravado [nao verificado]. `app/docs/BACKLOG.md:1472,2250–2251,2260` · `app/docs/RELATO.md:15884`

| Ramo | O que a sonda e a cópia comprovam |
|---|---|
| **3 no universo sem fechamento** · `col1067`, `col1068`, `col1069` | Os três estavam ativos. `universo_da_competencia` inclui os ativos sem filtrar a admissão, inclusive após 20/11. O recálculo pode restringir a chamada por PK, derivar em memória ou gravar por `get_or_create`. Uma falha de lavra pode reverter a criação. A guarda fixa da cópia cobre a competência 09/2026. Qual chamada deixou de incluí-los ou qual erro impediu a gravação original [nao verificado]. O RELATO da cópia registra que o apply posterior de `FERIADO-UM-JUIZ` criou os três fechamentos. `app/docs/RELATO.md:15884,16512–16515` · `app/ponto/services/fechamento.py:37–51,493–507,612–624,1031–1054,1338–1342` |
| **4 gravados fora do universo** · `col929`, `col939`, `col951`, `col997` | Os quatro estavam desligados antes de 21/10. O escritor percorre o universo selecionado e deixa os gravados excluídos fora do recálculo. O ramo padrão de `classificar_export` consulta o gravado por empresa e competência e os classifica como `fora`, por `rescisao_modulo_proprio`. A view que gera o TXT injeta a derivação em memória. O RELATO registra que o apply posterior preservou os quatro gravados. A ordem individual entre criação da linha e exclusão do universo [nao verificado]. `app/docs/RELATO.md:15884,16506,16515` · `app/ponto/services/fechamento.py:493–507,615–620,638,721` · `app/ponto/models.py:481–482` · `app/folha/export.py:54–60,889–894,974–979` · `app/folha/views.py:215–220` |

### Item 4 · Uso do admin pelas medidas existentes

**Já medido.** BECO (a)–(f) tem **1.166 ocorrências** na sombra da competência 11, empresas 2/3/4. O anexo traz 31 linhas nominais por colaborador e motivo, cobrindo as 103 ocorrências de (a). O dono de cada ocorrência pela L-099, o nominal das outras 1.063 e o estado pós-pousos ficam [nao verificado]. A cópia também registra um ensaio anterior da porta de leitores na 11 e um DIFF lido × gravado de **0/607** da O48. O R5 documentado cobre a competência 10. `app/docs/RELATO.md:3311,15303` · `app/docs/BACKLOG.md:1472,2250` · `app/core/placar_estrutural.py:214–229,419–434`

**Menor medição faltante.** Reaproveitar o nominal de (a) e os totais de (b)–(f). Na mesma foto da 11, anexar a saída por empresa de `folha.porta_export.medir` para R4 e o delta da segunda rodada do R5 para as empresas 2/3/4. O R5 existente está fixado na 10 e executa cartório com `apply` e recálculo. Para fechar o uso do admin, cruzar somente os casos ainda retidos com **dia, motivo, porta oferecida, quem pode agir e ato registrado**, quando houver. Nas duas retenções de (e), basta acrescentar a guarda efetivamente acionada. Resultados de R4/R5 nessa foto, uso efetivo e guardas individuais [nao verificado]. `app/docs/PROMPTS.md:3155–3157` · `app/folha/porta_export.py:319–339,709–715` · `bin/r5_idempotencia_frota.py:26–27,104–132` · `app/chamados/services/tarefa_do_dia.py:821–834,863–884` · `app/core/models.py:285–301` · `app/chamados/reconciliador.py:440–463,558–598`

| Classe BECO | Estado · obra | Ocorrências/colaboradores nas empresas 2 · 3 · 4 |
|---|---|---|
| (a) Dia retido sem rota | **Viva com dona** · `O261-E-CELULA-20-UM-DONO` absorveu os itens 2–4 de `O261-FIO-MORTO-PELO-RETRATO`. `app/docs/BACKLOG.md:1017,1137` | 93/27 · 10/3 · 0/0. `app/docs/RELATO.md:15303` |
| (b) Órfãs | **Viva com dona** · `ORFAS-VOLTOU`. `app/docs/BACKLOG.md:2150` | 339/38 · 69/9 · 1/1. `app/docs/RELATO.md:15303` |
| (c) Bloqueio sem ação | **Viva com dona** · `E4C-F5-82-FALTA`, apontada por `FDS-S1-C2-SEM-ACAO`. `app/docs/BACKLOG.md:2119,2246` | 2/1 · 1/1 · 0/0. `app/docs/RELATO.md:15303` |
| (d) Pergunta viva sob chamado terminal | **Viva com dona** · `O261-E-CELULA-20-UM-DONO`, F3 parada. `app/docs/BACKLOG.md:1017` | 494/83 · 82/16 · 3/3. `app/docs/RELATO.md:15303` |
| (e) Premissa morta | **Viva sem dona** · `FDS-S1-C3-PREMISSA-MORTA` é registro sem vez. O zero é da foto raspada. `app/docs/BACKLOG.md:2247` | 0/0 · 0/0 · 0/0. `app/docs/RELATO.md:15303` |
| (e) Retido pelo fechamento | **Viva sem dona** · registro em `FDS-S1-C3-PREMISSA-MORTA`. Cabimento da guarda por caso [nao verificado]. `app/docs/BACKLOG.md:2247` · `app/chamados/models.py:677–712` | 40/28 · 8/7 · 0/0. `app/docs/RELATO.md:15303` |
| (e) Retido na retratação | **Viva com dona para a cerca** · `E4C-F1-B2b`. Quantos casos são da cerca e quantos são de outra retenção [nao verificado]. `app/docs/BACKLOG.md:829,2247` · `app/chamados/reconciliador.py:440–463,558–598` | 14/10 · 4/3 · 0/0. `app/docs/RELATO.md:15303` |
| (f) Dia sem saída publicada | **Viva com dona** · `FDS-S1-C1-SEM-SAIDA`. A porta por motivo tem obra própria, `FDS-FERIAS-COM-BATIDA-PORTA`, registrada como no ar na cópia. Resultado dos seis após o pouso [nao verificado]. `app/docs/BACKLOG.md:2244–2245` | 6/6 · 0/0 · 0/0. `app/docs/RELATO.md:15303` |

### Item 5 · Leiaute do TXT da competência 11

**Já medido.** O ensaio anterior registrou leiaute válido nas empresas 3 e 4 e, na empresa 2, duas linhas de rubricas inválidas do mesmo colaborador, `col1041`, pelo campo `codigo_dominio`. O registro posterior da obra `CODIGO-DOMINIO-VALIDO` mostra `col1041` como `fora / codigo_dominio_invalido` e **358 linhas, zero erros de leiaute** na empresa 2. O código da cópia tem esse ramo. A correção do cadastro individual e o resultado das três empresas na mesma foto de BECO [nao verificado]. `app/docs/RELATO.md:3334,15268,15317,15353` · `app/docs/BACKLOG.md:2089` · `app/folha/export.py:980–989`

**Menor medição faltante.** Na mesma foto de BECO, derivar os fechamentos em memória para 2/3/4, passar os mesmos objetos a `classificar_export` e `montar_linhas_export`, e aplicar `validar_layout_dominio` às linhas. Por empresa, basta devolver quantidade de linhas e erros e, para erro de cadastro, `colNN` e campo. Registrar também quem saiu pelo crivo cadastral antes da montagem. A conformidade com o leiaute assinado do DP, inclusive 0025, fica [nao verificado]. `app/docs/PROMPTS.md:3156–3157,3170` · `app/folha/views.py:215–220,273–287` · `app/folha/export.py:266–307,819–849,980–989`

### Demais classes da lista R1

| Classe | Estado · obra | Evidência na cópia |
|---|---|---|
| (1) Laranja com dois sentidos | **Viva sem dona** · registro remete às leis de UI. Obra [nao verificado]. | `app/docs/BACKLOG.md:2260` · `app/colaboradores/legenda_calendario.py:11` · `app/ponto/services/dia_decidido.py:49–55` |
| (9) Marca cadastral de exclusão da folha | **Viva sem dona** · registro cadastral. Resultado individual de `col677`, staff e contas de teste [nao verificado]. | `app/docs/BACKLOG.md:2260` · `app/colaboradores/models.py:283–325` · `app/ponto/services/fechamento.py:493–507` |
| ESC-12 · saída absorvida pela pausa | **Viva com dona** · `FDS-C6-ESC12-SAIDA-NA-PAUSA`. | `app/docs/BACKLOG.md:2242` · `app/docs/RELATO.md:15102` |
| AUS-03 · atestado muda a folga | **Viva com dona** · `FDS-C7-AUS03-ATESTADO-EM-FOLGA`. | `app/docs/BACKLOG.md:2243` · `app/escala/utils.py:1248–1265` |
| AUS-05 · asserção de dia em aberto | **Viva com dona** · `INVENTARIO-PELA-REGRA`, C5 de instrumento. | `app/docs/RELATO.md:15095` · `app/ponto/services/dia_decidido.py:354–363` |
| CMP-02 · feriado municipal na massa | **Viva com dona** · `INVENTARIO-PELA-REGRA`, C5 de instrumento. | `app/docs/RELATO.md:15090,15095` · `app/core/feriados.py:50–66,124–132` |
| CMP-03 · feriado municipal na compensação | **Viva com dona** · `INVENTARIO-PELA-REGRA`, C5 de instrumento. | `app/docs/RELATO.md:15090,15095` · `app/core/feriados.py:50–66,124–132` |
| CMP-04 · feriado estadual na massa | **Viva com dona** · `INVENTARIO-PELA-REGRA`, C5 de instrumento. | `app/docs/RELATO.md:15090,15095` · `app/core/feriados.py:50–66` |
| CMP-12 · inclusão no TXT por rescisão | **Viva com dona** · `INVENTARIO-PELA-REGRA`, gabarito C5 pela H12. | `app/docs/RELATO.md:15095` · `app/folha/export.py:54–60,974–979` |
| CMP-13 · inclusão em janeiro | **Viva com dona** · `INVENTARIO-PELA-REGRA`, gabarito C5 pela H12. | `app/docs/RELATO.md:15095` · `app/ponto/janelas.py:10–21` · `app/folha/export.py:974–979` |
| CMP-13 · 400 ausentes em dezembro | **Viva sem dona** · causa e obra [nao verificado]. Falta o veredito da massa original e, se elegível, o evento, o mapa e a linha. | `app/folha/export.py:819–848,969–989` |
| CMP-14 · movimento no TXT | **Viva com dona** · `INVENTARIO-PELA-REGRA`, triagem H12. Inclusão no despacho final do C5 [nao verificado]. | `app/docs/RELATO.md:15090,15095` · `app/folha/export.py:54–60,974–979` |
| CMP-14 · DSR após desligamento | **Viva sem dona** · registro de estrutura. | `app/docs/BACKLOG.md:2261` · `app/ponto/motor_calculo_v2.py:2786–2805,2829–2830,3662–3681` |
| FOL-14 · reemissão vazia e Pauta DP | **Viva sem dona** · registro. Retorno por zero linhas antecede o registro da exportação. O recálculo genérico avisa no logger. | `app/docs/PROMPTS.md:3172` · `app/folha/views.py:276–307` · `app/ponto/services/fechamento.py:625–630` |
| ESC-01 · classificação DSR | **Viva sem dona** · obra [nao verificado]. | `app/escala/utils.py:1851–1853` |
| ESC-01 · 2.640 normais | **Viva sem dona** · parcela exclusiva de normais sem obra comprovada. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-02 · 660/0/660 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-03 · 480/660/0 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| ESC-04 · 660 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-05 · 240 diurnos de relógio | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–215` |
| ESC-06 · 660 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-07 · zero normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-10 · 480 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-11 · 480 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| ESC-12 · normais e HE100 de DSR | **Viva sem dona** · obra para as parcelas [nao verificado]. | `app/ponto/models.py:325–356` · `app/docs/BACKLOG.md:2242` |
| ESC-13 · zero normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| ESC-15 · 240/210 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| AUS-01 · regime horista 6×1 | **Viva sem dona** · obra [nao verificado]. | `app/escala/models.py:39–43,871–898` |
| AUS-01 · duas bases de DSR | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:277–279` |
| AUS-02 · DSR descontado por evento | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| AUS-03 · consumo de saldo por atestado | **Viva sem dona** · obra para saldo [nao verificado]. | `app/ponto/models.py:749–764` · `app/ferias/models.py:144–150,219–220` · `app/docs/BACKLOG.md:2243` |
| AUS-04 · 450 normais | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| AUS-05 · DSR descontado por evento | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| AUS-06 · férias, terço e pagamento | **Viva sem dona** · obra para a evidência de pagamento [nao verificado]. O export remete ao módulo de férias. | `app/ferias/models.py:309–329` · `app/folha/export.py:207–214` |
| AUS-08 · 480 normais no retorno | **Viva sem dona** · obra [nao verificado]. | `app/ponto/motor_calculo_v2.py:213–225,295–300` |
| AUS-10 · DSR descontado por evento | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| AUS-10 · 480 normais no retorno | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` |
| FOL-01 · 480 normais no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-02 · 480 normais no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-04 · zero normais no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,836–841` |
| FOL-05 · 660 normais no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-06 · regime horista 6×1 | **Viva sem dona** · obra [nao verificado]. | `app/escala/models.py:39–43,871–898` |
| FOL-06 · normais e duas bases de DSR no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-07 · regime horista 6×1 | **Viva sem dona** · obra [nao verificado]. | `app/escala/models.py:39–43,871–898` |
| FOL-07 · 240 minutos de falta | **Viva sem dona** · obra [nao verificado]. O registro 10 leva contagem de dias e o 11 leva as datas. | `app/folha/export.py:215–220,844–848` |
| FOL-08 · regime horista 6×1 | **Viva sem dona** · obra [nao verificado]. | `app/escala/models.py:39–43,871–898` |
| FOL-08 · duas bases de DSR no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:467–475` |
| FOL-09 · 450 normais no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-10 · 1.410 normais e soma | **Viva sem dona** · obra [nao verificado]. | `app/ponto/models.py:325–356` · `app/folha/export.py:453–475` |
| FOL-11 · 480 normais de 21/10 | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-12 · 660 normais em outubro | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-14 · 450 → 480 normais no TXT | **Viva sem dona** · obra [nao verificado]. | `app/folha/export.py:453–475,834–849` |
| FOL-14 · antes/depois estruturado | **Viva sem dona** · obra [nao verificado]. A Pauta tem âncora e texto. | `app/pautas/models.py:83–102` |
| CMP-06 · dobra no 12×36 previsto | **Viva sem dona** · caso suspenso. Cláusula aplicável [nao verificado]. | `app/docs/RELATO.md:15106` · `app/core/regua_cct.py:473–479` |
| CMP-07 · corte civil e dobra no Natal | **Viva sem dona** · caso suspenso. Cláusula aplicável [nao verificado]. | `app/docs/RELATO.md:14979,15106` · `app/ponto/motor_calculo_v2.py:941–978` |
| CMP-08 · corte civil e dobra no Ano-Novo | **Viva sem dona** · caso suspenso. Cláusula aplicável [nao verificado]. | `app/docs/RELATO.md:14979,15106` · `app/ponto/motor_calculo_v2.py:941–978` |
| CMP-09 · primeiro DSR do admitido no sábado | **Viva com dona** · `INVENTARIO-PELA-REGRA`, teste C4 interrompido. | `app/docs/PROMPTS.md:3170` · `app/docs/RELATO.md:15093–15094` |
| CMP-10 · DSR do admitido no primeiro dia | **Viva com dona** · `INVENTARIO-PELA-REGRA`, teste C4 interrompido. | `app/docs/PROMPTS.md:3170` · `app/docs/RELATO.md:15093–15094` |
| CMP-11 · dois DSR ao cruzar o corte | **Viva com dona** · `INVENTARIO-PELA-REGRA`, teste C4 interrompido. | `app/docs/PROMPTS.md:3170` · `app/docs/RELATO.md:15093–15094` |
| CMP-15 · férias e terço cruzando o corte | **Morta no TXT mensal** · módulo de férias do Domínio. | `app/docs/PROMPTS.md:3170` · `app/folha/export.py:207–214` |
| ESC-08 · rubrica de folga comum autorizada | **Morta no recorte de escala certa** · a rubrica exclusiva existe. Obra residual [nao verificado]. | `app/ponto/calculador/regras.py:370–382` · `app/folha/export.py:458–460` |
| ESC-09 · pagamento da interjornada suprimida | **Viva sem dona** · `INTERJORNADA-ALERTA` cobre o alerta. Obra para pagamento [nao verificado]. | `app/docs/BACKLOG.md:2076` · `app/docs/RELATO.md:15088` · `app/folha/export.py:453–475` |
| ESC-14 · vigência histórica da CCT | **Viva com dona** · `APLICACAO-CONVENCAO-SEM-VIGENCIA`. Cláusula de dobra aplicável [nao verificado]. | `app/docs/BACKLOG.md:1788` · `app/docs/RELATO.md:15106` · `app/core/regua_cct.py:231–264,473–479` |
| AUS-09 · efeito efetivo do INSS | **Viva sem dona** · catálogo efetivo e obra para a classe [nao verificado]. A semente suprime o previsto. | `app/ponto/catalogo/ausencias.py:92–93,240–251,267–278` |
| AUS-11 · efeito da licença particular | **Viva com dona para o teste** · `INVENTARIO-PELA-REGRA`, C4 interrompida. Tipo ativo e efeito por cadastro [nao verificado]. | `app/docs/PROMPTS.md:3170` · `app/docs/RELATO.md:15088,15093–15094` · `app/ponto/models.py:565–582` |
| AUS-12 · férias e terço no TXT ao cruzar janelas | **Morta no TXT mensal** · módulo de férias do Domínio. | `app/docs/PROMPTS.md:3170` · `app/folha/export.py:207–214` |
| FOL-15 · contrato externo de leiaute | **Viva sem dona** · documento assinado e atribuição de obra [nao verificado]. | `app/docs/PROMPTS.md:3170` · `app/docs/RELATO.md:15088` · `app/folha/export.py:266–307` |

## 30/11 02:00 · sessao 880c69396f30 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

## Censo da c26

| Caminho a partir de `reapontar_resolvedora` | Recebe `hoje/agora` na c26? |
|---|---|
| **C6 da colisão ao datar.** `_colisao_ao_datar` consulta `pergunta_viva` para cada concorrente quando a pergunta reapontada é a canônica. | **Perde o par explícito.** A chamada vai sem argumentos e o C6 só encontra o par se o chamador já tiver instalado o contexto. `app/chamados/services/fio.py:1060`, `app/chamados/services/fio.py:1125` na c26, `app/chamados/juizes.py:938` |
| **C6 da guarda do destino terminal.** `_costura_nao_mata_o_fio` consulta o C6 com o destino proposto quando a competência está aberta. | **Sim, por argumento.** A verificação de entrega usa o dia do fato e a empresa. `app/chamados/services/fio.py:1074` na c26, `app/chamados/services/fio.py:912`, `app/chamados/services/fio.py:938`, `app/chamados/services/fio.py:943`, `app/chamados/services/vigia_fio.py:849` |
| **Lavra S2 e juiz de materialização.** A porta chama `lavrar` diretamente. O C6 também pode consultar o mesmo juiz no degrau 6. | **Sim, por argumento**, quando o caminho de origem tem o par. A projeção e o slot usam `agora`, a janela usa `hoje` e a classificação da falta usa `agora`. A chamada pelo C6 da colisão herdava a perda desse ramo. `app/chamados/services/fio.py:1091` na c26, `app/chamados/veredito_lavrado.py:262`, `app/chamados/veredito_lavrado.py:272`, `app/chamados/juizes.py:733`, `app/chamados/juizes.py:749`, `app/chamados/juizes.py:754`, `app/chamados/juizes.py:808`, `app/chamados/juizes.py:1512`, `app/chamados/juizes.py:1579`, `app/chamados/juizes.py:1597` |
| **Retratação da duplicata.** O caminho grava um carimbo de identidade. | **Recebe `agora`** como `quando`. O carimbo de identidade dispensa consulta ao C6. `app/chamados/services/fio.py:1086` na c26, `app/chamados/services/fio.py:1681`, `app/chamados/services/fio.py:1699`, `app/chamados/models.py:3597`, `app/chamados/models.py:3621` |
| **Dia do turno, E4-c, tranca e seleção da canônica.** | **Dispensam o par.** Leem o dia, as batidas, a competência ou a resposta gravada, conforme o juiz. `app/chamados/services/fio.py:1041`, `app/chamados/services/fio.py:1401`, `app/chamados/services/fio.py:1414`, `app/chamados/services/fio.py:1994`, `app/chamados/juizes.py:1051`, `app/chamados/juizes.py:2474`, `app/chamados/juizes.py:2503`, `app/ponto/turnos.py:3021` |
| **C7 e C6 do beco, disparados pelo save.** | O receiver agenda **outro ato após o commit**. Ele carrega o ID da disputa, e o C7 lê o contexto disponível quando o callback roda. A costura não transporta seu par para o callback. `app/chamados/signals.py:233`, `app/chamados/signals.py:243`, `app/chamados/services/becos.py:35`, `app/chamados/services/becos.py:80`, `app/chamados/models.py:2083` |

O ramo `religar_celula` da ver1 pertence à árvore do pouso descrita no anexo. A porta da c26 não tem esse parâmetro nem chama `_viva_em_competencia_aberta`. O auxiliar está no C2, antes da chamada à costura. `app/chamados/services/fio.py:966`, `app/chamados/reconciliador.py:894`, `app/chamados/reconciliador.py:1053`, `app/chamados/reconciliador.py:1099`

## Cura e leitores

`reapontar_resolvedora` resolve o par na entrada e o publica uma vez, ao entrar no bloco atômico. O `ContextVar` é escrito por `entrar_no_ato` e restaurado na saída, inclusive nas recusas. O C6 da colisão lê esse contexto. A guarda do destino e a lavra já recebem o par por argumento, e a retratação já recebe `agora`. A alteração não acrescenta juiz, `except`, fallback ou leitura de relógio. Chamadas avulsas sem par e sem contexto continuam sujeitas às leituras preexistentes. `app/chamados/services/fio.py:1022`, `app/chamados/services/fio.py:1047`, `app/chamados/services/fio.py:1075`, `app/chamados/services/fio.py:1087`, `app/chamados/services/fio.py:1092`, `app/core/relogio_ato.py:16`, `app/core/relogio_ato.py:21`, `app/core/relogio_ato.py:31`, `app/chamados/juizes.py:938`, `app/chamados/juizes.py:642`, `app/chamados/veredito_lavrado.py:265`

Quem fornece o par inclui a migração de resolvedoras e a guarda de fechamento, por argumento. O consumidor de eventos lê o relógio na borda, deriva o dia civil e publica o contexto por colaborador. `app/chamados/services/fio.py:2540`, `app/chamados/models.py:469`, `app/chamados/reconciliador.py:1517`, `app/chamados/reconciliador.py:1536`

## RED e testes [nao verificado]

O teste usa o C6 real, com a concorrente respondida um segundo antes do ato e validada um segundo depois. Esta foi a saída na c26, antes da cura. `app/chamados/tests/test_os6_relogio_memoria.py:360`, `app/chamados/tests/test_os6_relogio_memoria.py:405`

```text
+ (True, '')
- (False,
-  'pergunta #2: colisao, o fato (orfao_14h, 2026-11-29) ja tem linha encerrada '
-  '[3]') : o C6 da colisão deve julgar antes da validação concorrente

Ran 1 test
FAILED (failures=1)
```

**Mutante da colisão.** Retirei em memória `, usar_relogio_do_ato(**relogio)` do `with` atômico. O teste voltou a falhar com `ja tem linha encerrada [3]`. Com a cura, o teste chegou ao save, confirmou `julgado_em=AGORA` e conferiu a restauração do contexto. `app/chamados/services/fio.py:1047`, `app/chamados/tests/test_os6_relogio_memoria.py:403`

| Módulo | Resultado |
|---|---|
| `test_os6_relogio_memoria` | 18 passaram. `app/chamados/tests/test_os6_relogio_memoria.py:23` |
| `test_e4b_c4v11_memoria` | 3 passaram. `app/chamados/tests/test_e4b_c4v11_memoria.py:48` |
| `test_e1_v15e_contrato_de_saida` | 5 catracas AST passaram por extração em memória. O módulo integral parou no import de `django.db`. Casos ORM [nao verificado]. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:34`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:178` |
| `test_raiz_disputa_costura` | O import retornou `ModuleNotFoundError`. O arquivo está ausente na cópia da c26. Execução [nao verificado]. |

Ocorrência em produção e certificação pelo Code e pelo opus [nao verificado].

A alteração ficou na cópia, sem commit, conforme a proibição expressa do brief. O registro da volta cabe à sessão. `CLAUDE.md:387` [nao verificado]

```text
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=reapontar_resolvedora (app/chamados/services/fio.py:1023), testemunha=C6 da concorrente validada depois (app/chamados/juizes.py:1497), RED=colisão temporal (app/chamados/tests/test_os6_relogio_memoria.py:360), quem-mais-le=guarda do destino e lavra (app/chamados/services/fio.py:1075 e 1092), juizes novos=0, padrao=Clock Injection (app/docs/GLOSSARIO.md:20)
```

## 30/11 01:59 · sessao 4b9e5972b182 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Implementei os quatro ajustes da tipo4 na cópia. A tela mostra a `mensagem` da API em `ja_registrada` e `ignorada_intervalo`. Se o campo faltar ou vier como objeto, o aviso fica sem texto. O objeto inconversível deixou de acionar a fila no 2xx da sonda. A porta usa o mesmo `dict` com `motivo` e `batida` nos três ramos de conflito, e cada kernel tem teto zero no selo de comparação crua de `.tipo`. `app/templates/ponto/bater_ponto_v2.html:163–181`, `app/ponto/registro_batida.py:160–187`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:19–26`

### RED e mutantes

| Regra | Falha na tipo3 e mutante executado em memória |
|---|---|
| `ja_registrada` mostra tipo e hora da API | Dedup antecipado e reuso pela porta exibiam a mesma frase fixa nas duas APIs. Reinseri a frase fixa só nesse status e os quatro casos voltaram a falhar na sonda V8. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242` |
| Um contrato de conflito | A asserção encontrou `str`, `str` e `ConflitoBatida` onde esperava `dict`. Fiz cada ramo voltar a devolver só o motivo textual, um por vez. Cada mutante falhou na asserção de tipo do seu ramo. `app/ponto/tests/test_dedup_retratada_c2.py:266` |
| Selo fecha a vaga e o serializador lê o catálogo | Na tipo3, `.tipo == 'E'` reinserido passava em cada kernel. Com teto zero, o selo rejeitou a reinserção nos dois. Restaurar o teto `1` em cada kernel derrubou o teste do selo. Restaurar `oposta['tipo'] == 'E'` no serializador devolveu `Saida` em vez do rótulo `Partida` fornecido pelo catálogo da fixture, nas duas APIs. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:85`, `app/ponto/tests/test_dedup_retratada_c2.py:295` |
| Mensagem ausente ou inconversível | Na tipo3, a ausência produzia texto próprio e `{"toString":null}` gerava uma inclusão na fila. Na cura, os dois casos ficaram sem texto, com zero inclusões. Restaurar `d.mensagem \|\| frase` fez voltar o texto. Remover a guarda `typeof texto === 'string'` fez voltar uma inclusão. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:255`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:261` |

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `conflito.motivo` | `competencia_fechada` fornece a frase de competência e `registrar_batida` escreve o motivo no retorno. Leem lote, justificativas individual e retroativa, exceção autorizada, veredito de célula, materialização e regularização externa. Nas anotações, `anotar` grava a justificativa e encaminha a descrição à trilha. `app/ponto/janelas.py:75`, `app/ponto/registro_batida.py:165–181`, `app/ponto/views.py:1857–1869`, `app/ponto/services/justificativa.py:196–205`, `app/ponto/services/justificativa.py:493–501`, `app/chamados/services/acoes_chamado.py:52–56`, `app/ponto/services/veredito_celula.py:333`, `app/chamados/services/materializacao.py:1619–1652`, `app/chamados/services/materializacao.py:1736–1740`, `app/chamados/services/regularizacao_ext.py:84–89`, `app/ponto/registro_batida.py:278–289` |
| `conflito.batida` e seus campos `id`, `tipo`, `timestamp`, `sequencia` | `registrar_batida` devolve a projeção da oposta na recusa automática e `None` nesse campo nos outros dois conflitos. A consulta existente projeta os valores gravados. As duas APIs passam o retorno a `resposta_se_colidiu`, que lê os quatro campos, consulta `Batida.TIPO_CHOICES` e publica o instante em ISO. A triagem e o comando de ensaio descartam o segundo retorno. `app/ponto/registro_batida.py:116–119`, `app/ponto/registro_batida.py:165–181`, `app/ponto/models.py:12–28`, `app/api/views.py:669–671`, `app/api/views_core.py:660–662`, `app/ponto/services/resposta_batida.py:7–24`, `app/ponto/services/triagem_batida.py:700`, `app/ponto/management/commands/testar_pwa.py:228` |
| JSON `status` e `mensagem` | Os kernels escrevem `ja_registrada` no dedup antecipado. `resposta_se_reutilizada` escreve no reuso e `resposta_se_colidiu` escreve na colisão. A tela lê `status` e atribui a `mensagem` textual ao DOM. O caminho de inclusão na fila é exercitado pelo teste com o objeto inconversível. `app/api/views.py:531–545`, `app/api/views_core.py:517–531`, `app/ponto/services/resposta_batida.py:15–24`, `app/ponto/services/resposta_batida.py:41–50`, `app/templates/ponto/bater_ponto_v2.html:163–181`, `app/templates/ponto/bater_ponto_v2.html:372–378` |

### Comando e log na cópia

Recorte local de `ponto api core`, usando `unittest` e um dublê de `SimpleTestCase` para os testes de fonte. `app/ponto/tests/test_chokepoint_batida_gate.py:42`, `app/api/tests/test_contract_paridade_kernels.py:26`, `app/core/tests/test_censo_escritas.py:23`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B -W ignore::ResourceWarning - \
  ponto.tests.test_dedup_retratada_c1 ponto.tests.test_dedup_retratada_c2 \
  ponto.tests.test_dedup_retratada_c3 ponto.tests.test_l030_forma_js \
  ponto.tests.test_contract_no_raw_tipo_judgment ponto.tests.test_tripwire_bocais_apuracao \
  ponto.tests.test_chokepoint_batida_gate.ChokepointBatidaGate.test_MORDE_nenhuma_escrita_de_batida_fora_da_porta \
  api.tests.test_contract_paridade_kernels api.tests.test_l030_selo_porta \
  core.tests.test_censo_escritas.VarredorMORDETest <<'PY'
import sys
import unittest
from types import ModuleType
django_test = ModuleType('django.test')
django_test.SimpleTestCase = unittest.TestCase
sys.modules['django.test'] = django_test
unittest.main(module=None)
PY
```

```text
Ran 57 tests in 18.108s
OK
```

`PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest chamados.tests.test_bug_par_sem_banco` também retornou `Ran 7 tests ... OK`. `app/chamados/tests/test_bug_par_sem_banco.py:22`

`PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test ponto api core --settings=config.settings.ci --noinput` parou com `ModuleNotFoundError: No module named 'django.core'`. `node --check` parou com `node: command not found`. O V8 analisou as duas variantes do script inline e a sonda, e os nove casos funcionais passaram com dublê de DOM. Recorte Django, Chromium real, `node_check` e produção ficam **[nao verificado]**. A seleção exploratória incluiu um teste existente que cria e remove um temporário. O caminho efetivo desse arquivo é **[nao verificado]**. `app/manage.py:11`, `bin/node_check.sh:37`, `app/core/tests/test_smoke_chromium.py:76`, `app/core/tests/test_contract_settings_herdam.py:112–123`

LEI-AKITA: origem=app/ponto/registro_batida.py:122 e app/ponto/services/resposta_batida.py:7, testemunha=app/templates/ponto/bater_ponto_v2.html:167 lê o JSON da API, RED=app/ponto/tests/test_dedup_retratada_c2.py:266 e :295, app/ponto/tests/test_contract_no_raw_tipo_judgment.py:85 e app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242, :255 e :261, quem-mais-le=APIs e leitores institucionais citados acima, juizes novos=0, padrao=lampada (app/docs/GLOSSARIO.md:13)

## 30/11 01:53 · sessao d8234de67bf0 · INVENTARIO-PELA-REGRA · leitura · origem=Code

**O próximo passo é o R2, com Codex `leitura`.** Começa pela classe 10 da J.A., competência 11: a R1 já registrou **3 colaboradores no universo sem `FechamentoMensal` e 4 com fechamento gravado fora do universo**. O R2 confere na cópia se há obra dona para cada lado e identifica quais itens do aval ainda carecem de prova. O despacho da sessão fica para a primeira vaga livre prevista na ordem. `app/docs/BACKLOG.md:1947`, `app/docs/BACKLOG.md:2251`, `app/docs/RELATO.md:15881`, `app/docs/RELATO.md:15884`, `app/docs/PROMPTS.md:3271`

### 1. O que já foi entregue

- **Bateria e triagem.** L2 escreveu 42 casos pela regra. C1 levou 35 à bateria, C2 corrigiu cinco problemas do instrumento e C3 rodou 50 casos em quatro módulos, com 10 casos vermelhos e 46 skips. T1 e T2 fizeram a triagem. Os caminhos registrados são `logs/INVENTARIO/C3/suite/vermelhos.txt`, `logs/INVENTARIO/T2/r.md` e `logs/INVENTARIO/lista.md` §5. `app/docs/RELATO.md:14961`, `app/docs/RELATO.md:14970`, `app/docs/RELATO.md:14975`, `app/docs/RELATO.md:14981`, `app/docs/RELATO.md:15001`, `app/docs/RELATO.md:15090`
- **Lista e nascentes.** `logs/INVENTARIO/lista.md` e `nascentes.md` foram publicadas em 27/11. A lista recebeu a família BECO (a)–(f), com 1.166 casos nas empresas 2/3/4 e 31 linhas nominais de (a). A R1 republicou a lista contra `b6d241013` e anexou a sonda da classe 10, registrada como **viva sem dona**. `app/docs/RELATO.md:15086`, `app/docs/RELATO.md:15303`, `app/docs/RELATO.md:15881`, `app/docs/RELATO.md:15884`
- **Medições do DP.** L1/S1 registraram os PDFs da competência 10 em 418/111/0 e da 11 em 0/0/0, nas empresas 2/3/4. Depois houve comparação parcial da 10, com 554 casados no DP × fechamento gravado, e laudo de causas em `logs/INVENTARIO/causas_diff_comp10.md`. O join do DP1 ficou como insumo porque comparava unidades diferentes. `app/docs/RELATO.md:118`, `app/docs/RELATO.md:15105`, `app/docs/RELATO.md:15111`

### 2. O que falta, por item do aval final

1. **Bateria pela regra.** L4 entregou 15 casos CMP, incluindo a borda 20/21. Entrega de L3 (batida/espúria), L5 (CCT vigilantes e intermitente) e confirmação da data do feriado municipal da competência 12 pelo cadastro **[nao verificado]**. C4 foi interrompida, com parcial em `logs/INVENTARIO/C4/parcial_interrompida.diff`. `app/docs/RELATO.md:14973`, `app/docs/RELATO.md:14979`, `app/docs/RELATO.md:15093`
2. **DIFF TXT × fechamento do DP.** A competência 10 tem a comparação parcial acima. O DIFF completo por colaborador e rubrica nas duas competências **[nao verificado]**. A competência 11 segue no PAREI do DP. `app/docs/PROMPTS.md:3174`, `app/docs/RELATO.md:118`, `app/docs/RELATO.md:15105`, `app/docs/BACKLOG.md:2251`
3. **Laterais × nascentes.** X1/X2 já foram publicados em `nascentes.md`. O trabalho de leitura que segue é conferir a classificação e a obra dona contra a cópia atual, começando pela classe 10. `app/docs/RELATO.md:15086`, `app/docs/BACKLOG.md:2251`
4. **Medidas existentes na competência 11.** BECO (a)–(f) já foi medido. Fechamento do A1 com R4/R5 e cobertura de órfãs para o uso do admin **[nao verificado]**. O código aponta `folha/porta_export.py::medir` para R4 e o roteiro de sombra para R5. `app/docs/RELATO.md:14973`, `app/docs/RELATO.md:15303`, `app/core/placar_estrutural.py:214`, `app/core/placar_estrutural.py:419`
5. **Layout do TXT da competência 11.** Há provas históricas, inclusive o zero de layout na emp. 2 após `CODIGO-DOMINIO-VALIDO`. A consolidação do item para 2/3/4, com uma linha de cadastro por colaborador que falhar, **[nao verificado]**. A regra a citar é `validar_layout_dominio`, chamada pela view. `app/docs/PROMPTS.md:3156`, `app/docs/RELATO.md:3334`, `app/docs/BACKLOG.md:2089`, `app/folha/views.py:283`, `app/folha/export.py:266`

### 3. Despacho pronto

**Papel** `CODEX_PAPEL=leitura`. **Anexos** `celula.txt`, `progresso.md` raspados, `lista.md` da R1 e o recorte raspado de `R1/sonda10`; disponibilidade dos dois últimos nesta cópia **[nao verificado]**. `app/docs/RELATO.md:15881`, `app/docs/RELATO.md:15884`, `bin/codex_pergunta.sh:102`

> Na cópia `bf674e931a7acb37646a2aefc3be4e580d9bf787`, comece pela classe 10 da J.A., competência 11. `app/docs/BACKLOG.md:2251`  
> Para os 3 sem fechamento e os 4 gravados fora do universo, que ramo do código e que obra dona os anexos comprovam? `app/docs/RELATO.md:15884`, `app/ponto/services/fechamento.py:490`  
> Devolva uma linha por classe com estado — morta, viva com dona ou viva sem dona —, obra e `arquivo:linha`. `app/docs/BACKLOG.md:2251`  
> Nos itens 4 e 5, aponte a evidência que já existe e a menor medição que ainda falta, reaproveitando BECO (a)–(f). `app/docs/RELATO.md:14973`, `app/docs/RELATO.md:15303`  
> Responda no chat, só com a cópia e os anexos raspados. Para cada lacuna de evidência, use `[nao verificado]`. `bin/codex_pergunta.sh:34`

### 4. Travas e donos

- **Vaga.** A ordem registra TELA-DIZ-TIPO-DO-TOQUE tipo2, OS6 c24, E4C-F8 e RAMO2-HERANCA-VAO em voo, com prioridade sobre a vaga. Ocupação ao vivo **[nao verificado]**. `app/docs/BACKLOG.md:1947`, `app/docs/RELATO.md:16440`
- **C4 e instrumento.** Ronald interrompeu C4 pelo item 4 do FIM-DE-SEMANA-JA. O aval de retomada condiciona C4 à WRAPPER e o pouso à sonda de domingo. O pouso da WRAPPER está registrado; retomada de C4 **[nao verificado]**. O gerador tem vez própria na raia de instrumento, após ACORDA e WRAPPER. `app/docs/RELATO.md:15093`, `app/docs/RELATO.md:49`, `app/docs/BACKLOG.md:2251`, `app/docs/BACKLOG.md:1947`
- **DP e lei.** O PAREI espera Ronald/DP pelo fechamento por colaborador e rubrica; FOL-15 é externo, do leiaute Domínio. O RELATO registra CMP-06/07/08 e ESC-14 suspensos pela pergunta da cláusula de feriado 12×36 e registra também a pergunta do adicional noturno fixo do DP. Essas pendências seguem com Ronald; a leitura segue pela raia. `app/docs/RELATO.md:118`, `app/docs/RELATO.md:120`, `app/docs/RELATO.md:15088`, `app/docs/LEIS.md:138`

## 30/11 01:52 · sessao 7ce2582ab3e6 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 1.** Os dois achados originais da ver1 estão fechados nos ramos apontados. Resta uma perda do par `hoje/agora` dentro de `reapontar_resolvedora`, no ramo que data uma pergunta e encontra colisão. `app/chamados/tests/test_os6_relogio_memoria.py:335`, `app/chamados/services/fio.py:1110`, `app/chamados/services/fio.py:1147`.

1. **O C6 da colisão ignora o par explícito.** A porta resolve o par na entrada, mas chama `_colisao_ao_datar(p, _dia)` antes de instalar o contexto do ato. A colisão chama `pergunta_viva(o)` sem argumentos temporais. Reproduzi em memória com o C6 real e uma concorrente respondida antes do ato e validada um segundo depois. Com o par só nos argumentos, a porta recusou por «linha encerrada». Com o mesmo par também no contexto, aceitou e chegou à lavra. Ocorrência em produção [nao verificado]. `app/chamados/services/fio.py:1067`, `app/chamados/services/fio.py:1110`, `app/chamados/services/fio.py:1160`, `app/chamados/services/fio.py:1194`, `app/chamados/juizes.py:938`, `app/chamados/juizes.py:1497`.

**1. Cura dos dois achados da ver1**

- **Dublê da rejunção, fechado.** A c26 expõe os dois nomes e o teste do consumidor passa. Reexecutado contra a composição atual, o dublê anterior cai no ramo de tentativas. Ali o dublê de `F` também falha ao somar `1`. A ordem rejunção → absolvição está no código. Remover em memória a chamada de rejunção das perguntas deixou o teste verde. `app/chamados/tests/test_os6_relogio_memoria.py:325`, `app/chamados/tests/test_os6_relogio_memoria.py:335`, `app/chamados/tests/test_os6_relogio_memoria.py:350`, `app/chamados/reconciliador.py:1546`, `app/chamados/reconciliador.py:1587`.
- **C6 da religação da FK, fechado.** O mesmo par vai à guarda do destino, ao C6 de `_viva_em_competencia_aberta` e, pelo contexto, a `salvar_costura` → `lavrar`. A lavra chama o juiz de materialização com esse par. O outro chamador de `_viva_em_competencia_aberta`, em C2, continua sem passar o par explicitamente. O C6 herda o ato quando há contexto e usa a leitura avulsa quando o contexto está vazio. `app/chamados/services/fio.py:1124`, `app/chamados/services/fio.py:1147`, `app/chamados/services/fio.py:1160`, `app/chamados/services/fio.py:1000`, `app/chamados/reconciliador.py:901`, `app/chamados/reconciliador.py:1054`, `app/chamados/juizes.py:938`, `app/chamados/veredito_lavrado.py:272`.

**2. Chamador sem relógio**

O veredito fica igual. `pergunta_viva(p)` e `pergunta_viva(p, None, agora=None)` chegam ao mesmo cálculo. Testei as duas formas com e sem ato ambiente. A forma da chamada muda para spies que inspecionam os argumentos. `app/chamados/reconciliador.py:901`, `app/chamados/juizes.py:917`, `app/chamados/juizes.py:938`, `app/chamados/juizes.py:949`.

**3. RED da religação**

Os 24 testes em memória que rodei passaram com cada mutação isolada. O teste de costura substitui `_viva_em_competencia_aberta` por um dublê e chama a porta sem relógio. Cobertura dos dois mutantes na matriz Django completa [nao verificado]. `app/chamados/tests/test_raiz_disputa_costura.py:111`, `app/chamados/tests/test_raiz_disputa_costura.py:152`, `app/chamados/tests/test_os6_relogio_memoria.py:291`, `app/chamados/tests/test_e4b_c4v11_memoria.py:58`.

**RED mínimo** em `test_raiz_disputa_costura.py`. Reusar a pergunta datada sem FK e a célula do dia exato. Executar a porta e o auxiliar reais, com `religar_celula=True`, par explícito e contexto vazio. Fazer o spy de C6 retornar verdadeiro apenas com o par esperado. Asserir o par na guarda, no C6 e na lavra, e a FK gravada. Na sonda em memória, o código atual gravou `19` e cada mutante sozinho deixou `None`. `app/chamados/tests/test_raiz_disputa_costura.py:49`, `app/chamados/services/fio.py:1140`, `app/chamados/services/fio.py:1160`, `app/chamados/reconciliador.py:901`.

**4. Hunks e árvore**

Os blobs pré-cura recuperados no Git da cópia (`a3c2e0158`, `91d82fbf2`) diferem dos atuais só na assinatura, no repasse ao C6 e na chamada da religação. O teste de contrato conserva a âncora `data_evento=hoje`, os dois retornos de reúso e o M2b conferidos na ver1. `app/chamados/reconciliador.py:894`, `app/chamados/services/fio.py:1147`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:202`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:520`.

Contra os pais, **sim**, há diferenças fora dos quatro caminhos. Quatro arquivos têm conteúdo diferente de ambos os pais. Contra `AUTO_MERGE`, **só os três arquivos de conflito** diferem. O teste da c26 já está idêntico ao da obra e ao de `AUTO_MERGE`. `.git:1`, `app/chamados/models.py:2980`, `app/chamados/tests/test_e4b_c4v11_memoria.py:58`, `app/core/tests/test_medida_turno_do_par.py:262`, `app/docs/TICKETS.md:357`, `app/chamados/tests/test_os6_relogio_memoria.py:335`.

**5. Classes**

- **Segundo juiz:** zero introduzidos nos três conflitos. A vitalidade continua no C6. O SQL da absolvição seleciona candidatas e o gerador consulta o C6. `app/chamados/reconciliador.py:748`, `app/chamados/reconciliador.py:803`, `app/chamados/reconciliador.py:899`.
- **Relógio fora da borda — FILA:** C2 avulso pode ler `timezone.now()` dentro de `parcial_so_lista`, e o encerrador avulso de órfãs pode ler por candidata. `veredito_orfa` ainda veta uma resposta posterior ao horizonte antes de chamar o C6. Reproduzi esse retorno antecipado em memória. `app/chamados/reconciliador.py:1026`, `app/chamados/reconciliador.py:1227`, `app/chamados/reconciliador.py:1303`.
- **Derivação paralela:** a religação consulta o juiz do dia do fato. A projeção de expiração da lavra continua reproduzindo a janela do C6 com o dia civil recebido. `app/chamados/services/fio.py:1146`, `app/chamados/veredito_lavrado.py:119`, `app/chamados/veredito_lavrado.py:281`.
- **`except` novos:** 0 na resolução e 0 nos três conflitos contra cada pai. Na árvore inteira são 0 adições contra a main e 4 contra a obra, todas herdadas da main. `app/chamados/reconciliador.py:1578`, `app/ponto/motor_calculo_v2.py:1583`, `bin/hook_stop_fila1.py:769`, `bin/hook_stop_fila1.py:791`, `bin/hook_stop_fila1.py:794`.
- **Campo com dois significados:** `data_evento` já guarda o dia do turno para fato e o dia civil da emissão para conversa. A religação exclui conversa. `app/chamados/models.py:2774`, `app/chamados/models.py:3153`, `app/chamados/services/fio.py:1140`.

## 30/11 01:51 · sessao ba27a9c07290 · CUSTO-DE-COORDENACAO · verificador · origem=Code

**BLOQUEIA — ver5, c8 `28c2dc328`.** A c8 fecha as três reproduções da ver4. Restam quatro bloqueios na identidade da obra, no histórico de árvores e na confirmação de gravação. `bin/disjuntor.py:687`, `bin/disjuntor.py:1002`, `bin/disjuntor.py:1259`, `bin/disjuntor.py:1323`

1. **O vínculo ainda aceita uma declaração ambígua ou forjada.** Em memória, `OBRA: OBRA-X OBRA-Y` produziu `['OBRA-X']` e soltou X. O regex captura Y como cauda e `_identidade` a descarta porque X já tem hífen. O mesmo leitor serve ao merge, que também consulta só X nessa entrada. O selo de duas obras escreve **duas linhas** `OBRA:`, caso que a c8 recusa. O cabeçalho `ERRO-BOBO OBRA-X OBRA-Y:` também é recusado, nas duas ordens. Já um commit alcançável que declara apenas X vincula a X qualquer árvore que ele carregue, inclusive a de Y. A prova aceita qualquer commit alcançável com essa declaração, enquanto o handback pede o `HEAD` efetivamente lido. `bin/disjuntor.py:179`, `bin/disjuntor.py:632`, `bin/disjuntor.py:687`, `bin/disjuntor.py:985`, `bin/disjuntor.py:995`, `bin/disjuntor.py:1008`, `bin/disjuntor.py:1632`, `bin/disjuntor.py:1648`, `bin/tests/test_b3_solta_sozinho.sh:51`, `bin/tests/test_b3_solta_sozinho.sh:319`, `.claude/agents/verificador.md:19`
2. **Uma árvore reprovada volta a ser admitida quando a reprovação arquivada está em outro transcript.** Reproduzi em memória: A foi reprovada, B soltou a obra, e o estado guardou a chave da reprovação de A em `liberado`. Em outro transcript, C foi reprovada e A mais uma alteração só em docs soltou a obra. A candidatura compara com as árvores presentes nos `selos` da varredura atual. A amarra nova aceita A porque a diferença fora de `app/docs/` é vazia. O selo de reprovação consumida mantém os dois vereditos no mesmo transcript. `bin/disjuntor.py:906`, `bin/disjuntor.py:1208`, `bin/disjuntor.py:1289`, `bin/disjuntor.py:1323`, `bin/disjuntor.py:1658`, `bin/tests/test_b3_solta_sozinho.sh:120`
3. **O PreToolUse ainda aceita um commit com reprovação que a varredura perdeu.** Injetei `PermissionError` na leitura do `.meta.json` de um verificador com `REPROVADO` legível. `_meta` devolveu `{}`, a varredura pulou o agente e o commit passou sem armar Y. Com o mesmo handback e metadado legível, Y armou. Há outra lacuna no próprio recibo: com `b3_sem_obra_obs` de tipo inválido, `_anota_sem_obra` retorna sem registrar o ID e `registrada` recebe `[True]` após regravar o JSON. `bin/disjuntor.py:467`, `bin/disjuntor.py:909`, `bin/disjuntor.py:1146`, `bin/disjuntor.py:1261`, `bin/disjuntor.py:2788`, `bin/disjuntor.py:3156`
4. **`B3-NAO-GRAVOU` pode recusar indefinidamente um commit cujo transcript só tem reprovações já arquivadas.** Reproduzi duas recusas seguidas com a chave já em `rearmado` e falha persistente de escrita. A varredura pula a ocorrência arquivada, mas `registrada` continua exigindo uma nova gravação porque `achados` contém a ocorrência. O mesmo vale para `liberado`. A espera pela trava é limitada por tentativa. Estado ilegível ou escrita que nunca sucede mantém a recusa a cada tentativa reconhecida. `bin/disjuntor.py:365`, `bin/disjuntor.py:373`, `bin/disjuntor.py:385`, `bin/disjuntor.py:1172`, `bin/disjuntor.py:1261`, `bin/disjuntor.py:2791`

### As três reproduções da ver4 e a árvore que pousa

- **Árvore exclusiva de Y em handback de X:** a c8 recusa quando os commits alcançáveis com aquele `%T` declaram apenas Y. **Só docs:** para uma reprovação que entra na candidatura, a c8 recusa a aprovação com diferença apenas em `app/docs/`. A solta e o pouso chamam `_difere_da_solta`, com o mesmo filtro. **`OSError` do Git de X:** a gravação de Y termina antes de `_prova_solta`. A exceção ainda devolve `NAO_SEI`, com Y já persistida. Confirmei as três diferenças c7 → c8 em memória. `bin/disjuntor.py:975`, `bin/disjuntor.py:999`, `bin/disjuntor.py:1259`, `bin/disjuntor.py:1318`, `bin/disjuntor.py:1342`
- **Estado ilegível e trava ocupada:** no merge de mão única, ambos chegam a `NAO_SEI` e RC 4. No PreToolUse de `git commit` ou `git merge` reconhecido, uma reprovação encontrada exige confirmação da primeira gravação. As chamadas de Agent e Codex verificador descartam o retorno. A falha delas fica sem reparo até uma varredura que enxergue a mesma ocorrência. Confirmei também que uma continuação de linha entre `git` e `commit` fica fora do regex do PreToolUse. O `commit-msg` consulta o estado sem transcript. `bin/disjuntor.py:365`, `bin/disjuntor.py:1342`, `bin/disjuntor.py:1466`, `bin/disjuntor.py:1650`, `bin/disjuntor.py:2777`, `bin/disjuntor.py:2804`, `bin/disjuntor.py:2821`, `bin/commit_msg.sh:29`
- **`_tree_real`:** restam quatro menções textuais, todas em docstring ou comentários de selo. Os mutantes executáveis usam `_tree_da_obra`. A igualdade com `%T` exige o OID completo na prova do handback, inclusive em SHA-256. Na cópia, confirmei a aceitação de um tree real da obra e a recusa de prefixo, OID de commit e ID de outra obra. `bin/disjuntor.py:992`, `bin/disjuntor.py:997`, `bin/tests/test_b3_solta_sozinho.sh:562`, `bin/tests/test_b3_solta_sozinho.sh:588`, `bin/tests/test_disjuntor.sh:409`
- **Dois pais, octopus e índice depois de `--no-commit`:** o hook captura `git write-tree` e passa esse OID em `--arvore`, inclusive com vários pais. Alterações staged depois de `--no-commit` entram na árvore julgada. A classificação lê o primeiro `MERGE_HEAD` para o diff da base comum e também lê `HEAD → árvore do índice`. Em mão única, a diferença fora de docs dá RC 3 e a falta da prova dá RC 4. Mão dupla sai antes da consulta à amarra. Fast-forward fica fora do `commit-msg`. A instalação fixa `merge.ff=false` e o PreToolUse recusa os pedidos explícitos que reconhece. `bin/commit_msg.sh:19`, `bin/commit_msg.sh:31`, `bin/commit_msg.sh:39`, `bin/mao_unica.py:261`, `bin/disjuntor.py:1553`, `bin/disjuntor.py:1642`, `bin/disjuntor.py:1658`, `bin/hooks.sh:49`, `bin/hooks.sh:82`

### Mutantes retirados e RED-CERTO

**`git-levanta` e `exec-sem-sh` são equivalentes apenas para a asserção “Y ficou gravada”.** Para essa asserção, `prova-sob-a-trava` substitui os dois. Os comportamentos continuam distintos: `None` ou RC 126 deixam a varredura devolver X e Y paradas, enquanto a exceção devolve `{}` com `NAO_SEI`. Reproduzi essa diferença de retorno com o estado de Y gravado nos dois casos. Na comparação do merge, falha retornada vira RC 4 e exceção sobe pela CLI. O hook recusa ambos. Os controles mantidos consultam X e Y depois da chamada, então deixam escapar essa diferença. `bin/disjuntor.py:959`, `bin/disjuntor.py:975`, `bin/disjuntor.py:1263`, `bin/disjuntor.py:1344`, `bin/disjuntor.py:1658`, `bin/disjuntor.py:3354`, `bin/commit_msg.sh:41`, `bin/tests/test_b3_solta_sozinho.sh:268`, `bin/tests/test_b3_solta_sozinho.sh:292`, `bin/tests/test_b3_solta_sozinho.sh:602`

| Caso ou mutante | Asserção que distingue |
|---|---|
| RED `c_arvore_de_outra_obra`, `c_docs_nao_readmite`, `c_git_oserror_nao_perde_outra` | Na c7, passos **2 / 2 / 3**. A árvore de Y solta X, a alteração só em docs solta X, e Y fica sem gravação, respectivamente. Reproduzi as três distinções em memória. `bin/tests/test_b3_solta_sozinho.sh:319`, `bin/tests/test_b3_solta_sozinho.sh:339`, `bin/tests/test_b3_solta_sozinho.sh:365` |
| `arvore-de-qualquer-obra`, `commit-de-duas-obras`, `dois-ids-no-cabecalho`, `arvore-reprovada-falsa` | Passos **2 / 3 / 5 / 8**. Os quatro liberam justamente a entrada vetada na respectiva asserção. O passo 3 cobre duas linhas, deixando o caso do bloqueio 1 sem selo. `bin/tests/test_b3_solta_sozinho.sh:319`, `bin/tests/test_b3_solta_sozinho.sh:325`, `bin/tests/test_b3_solta_sozinho.sh:329`, `bin/tests/test_b3_solta_sozinho.sh:592`, `bin/tests/test_b3_solta_sozinho.sh:612` |
| `docs-readmite`, `prova-sob-a-trava`, `retorno-descartado` | Passos **2 / 3 / 5**. Respectivamente, solta só com docs, perde Y, e deixa passar com a trava ocupada. `bin/tests/test_b3_solta_sozinho.sh:340`, `bin/tests/test_b3_solta_sozinho.sh:368`, `bin/tests/test_b3_solta_sozinho.sh:374`, `bin/tests/test_b3_solta_sozinho.sh:616` |
| Reancorados da árvore e do histórico | `arvore-qualquer` cai no **6**, com um OID de commit que `diff-tree` resolve. `arvore-abreviada` cai no **14**, prefixo de outra árvore SHA-256, pois o prefixo da própria reprovada ainda dá diff vazio no **12**. `mesma-arvore`, `so-a-ultima-arvore` e `arvore-consumida-esquecida` miram, respectivamente, os passos **3 / 4 / 5** dos casos associados. `bin/tests/test_b3_solta_sozinho.sh:129`, `bin/tests/test_b3_solta_sozinho.sh:173`, `bin/tests/test_b3_solta_sozinho.sh:187`, `bin/tests/test_b3_solta_sozinho.sh:199`, `bin/tests/test_b3_solta_sozinho.sh:210`, `bin/tests/test_b3_solta_sozinho.sh:575` |
| Quatro reâncoras de `test_disjuntor.sh` | A asserção de topo exige leitura sob a trava no passo **1** de `b3_atomico`. A de anúncio exige eventos sob a trava no **5** de `b3_v4`. A de ID cru preserva `O9 (C)` no **17** de `b3`. A de quebra de linha preserva `Y9` no **52** de `b3_codex`. `bin/tests/test_disjuntor.sh:475`, `bin/tests/test_disjuntor.sh:957`, `bin/tests/test_disjuntor.sh:1154`, `bin/tests/test_disjuntor.sh:1295` |

Os executores aceitam qualquer RC diferente de zero como morte do mutante. O laudo relata os verdes e os REDs. Minha conferência usou leitura, Git sobre objetos existentes e testes em memória, sem executar as suítes que criam temporários. O passo efetivamente registrado para cada mutante e os quatro RCs integrais são **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:537`, `bin/tests/test_b3_solta_sozinho.sh:550`, `bin/tests/test_disjuntor.sh:1672`

### Quem escreve e quem lê

| Campo ou saída | Escritor e leitores |
|---|---|
| `b3`, `reprovados`, `codex`, `disparado` | `decide_b3` cria, acumula reprovações, recalcula `codex` da triagem e arma ou solta. Migração e rearme leem e esvaziam as listas nos respectivos caminhos. `_triagens` lê `codex` para verificar perda da fonte. `_candidata_solta` lê `reprovados`. `_com_estado` lê e grava fisicamente o JSON sob a trava. `bin/disjuntor.py:351`, `bin/disjuntor.py:864`, `bin/disjuntor.py:1090`, `bin/disjuntor.py:1170`, `bin/disjuntor.py:1208`, `bin/disjuntor.py:1234`, `bin/disjuntor.py:1284`, `bin/disjuntor.py:1431` |
| `rearmado`, `liberado`, `consumidas` | Migração e rearme escrevem `rearmado`. As duas soltas escrevem `liberado` e acrescentam o hash a `consumidas`. A varredura e a candidatura leem os arquivos de chaves para excluir ocorrências, voltas e aprovadores. `DESENHO` lê `consumidas` para barrar reuso. `bin/disjuntor.py:871`, `bin/disjuntor.py:1174`, `bin/disjuntor.py:1181`, `bin/disjuntor.py:1208`, `bin/disjuntor.py:1230`, `bin/disjuntor.py:1289`, `bin/disjuntor.py:1438` |
| `disparado_em`, `topo_no_disparo`, `b3_limiar` | `_fotografa` escreve instante e hashes. A migração lê o instante e lê/escreve o limiar. A via `DESENHO` lê a fotografia e o instante. `_topo_consistente` delega o recorte das duas linhas ao Stop. `bin/disjuntor.py:849`, `bin/disjuntor.py:862`, `bin/disjuntor.py:882`, `bin/disjuntor.py:1220`, `bin/disjuntor.py:1230`, `bin/hook_stop_fila1.py:500` |
| `b3_triagem_linhas`, `b3_sem_obra_obs`, `b3_sem_obra` | `_triagens` lê e atualiza o total. `_triagem_sob_trava` tem o outro ponto de atualização, na mesma porta, ao acrescentar uma linha. `_anota_sem_obra` grava `aid` e `ts_observado`, lê os IDs observados e o histórico congelado `b3_sem_obra` para deduplicar. O painel conta cada fonte. `bin/disjuntor.py:1062`, `bin/disjuntor.py:1073`, `bin/disjuntor.py:1087`, `bin/disjuntor.py:1111`, `bin/disjuntor.py:3151`, `bin/disjuntor.py:3180`, `bin/disjuntor.py:3187` |
| `arvore=`, `arvore_solta`, `--arvore` | O Opus escreve o selo. `_selo_do_handback` o extrai e `_prova_solta` valida. `decide_b3` grava a amarra e a relê na fotografia e na projeção. `DESENHO` e rearme a removem. `julga_b3` e `estado_b3` entregam a amarra ao merge. `commit_msg.sh` fornece a árvore do índice e consome o RC. `.claude/agents/verificador.md:19`, `bin/disjuntor.py:666`, `bin/disjuntor.py:1160`, `bin/disjuntor.py:1211`, `bin/disjuntor.py:1237`, `bin/disjuntor.py:1245`, `bin/disjuntor.py:1312`, `bin/disjuntor.py:1346`, `bin/disjuntor.py:1356`, `bin/disjuntor.py:1441`, `bin/disjuntor.py:1655`, `bin/commit_msg.sh:20`, `bin/commit_msg.sh:39` |
| `registrada`, paradas, `NAO_SEI`, `LIBERA` | `decide_b3` preenche `registrada` e o PreToolUse do commit a lê. O Stop consome as paradas, o par `(n, nc)` e o motivo, e grava avisos por mudança na sua própria borda. `decide_b3` emite `LIBERA` após gravação, e o painel lê a trilha. No rearme, `_responde_parei_b3` escreve `RESPONDIDA` no RELATO e Stop e alarme leem a marca. `bin/disjuntor.py:1147`, `bin/disjuntor.py:1248`, `bin/disjuntor.py:1261`, `bin/disjuntor.py:1377`, `bin/disjuntor.py:1451`, `bin/disjuntor.py:2790`, `bin/disjuntor.py:2978`, `bin/hook_stop_fila1.py:1030`, `bin/hook_stop_fila1.py:1576`, `bin/hook_stop_fila1.py:1820` |

**Classes da obra.** Um decisor de B3, uma porta física de gravação e uma função de comparação de árvores servindo à solta e ao merge. O redisparo da decisão usa a mesma função sob a segunda trava. O delta acrescenta **0 cláusulas `except`** em `disjuntor.py` (**64 → 64**) e **0 leituras de relógio**. Continuam o fallback de `agora` e os relógios herdados da trilha, da triagem e do rearme. `arvore_solta` conserva o significado de OID aprovado. `liberado` já reúne chaves heterogêneas para excluir recontagem. A ambiguidade nova é o recibo `registrada`, que vale tanto por “nada encontrado” quanto por “JSON gravado”, inclusive no caso sem observação efetivamente registrada do bloqueio 3. `bin/disjuntor.py:209`, `bin/disjuntor.py:351`, `bin/disjuntor.py:1071`, `bin/disjuntor.py:1144`, `bin/disjuntor.py:1208`, `bin/disjuntor.py:1259`, `bin/disjuntor.py:1323`, `bin/disjuntor.py:1344`, `bin/disjuntor.py:1389`, `bin/disjuntor.py:1658`, `bin/disjuntor.py:3156`

**FILA.** Uma entrada legada livre sem `arvore_solta` segue livre sem amarra. Estoque legado, configuração efetiva dos hooks, incidência dos bloqueios em produção e execução integral dos selos são **[nao verificado]**. `bin/disjuntor.py:1245`, `bin/disjuntor.py:1655`, `bin/hooks.sh:43`

## 30/11 01:47 · sessao 494ad1e8f820 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

# E4B-SCA-25-COBRANCA-INDEVIDA — brief do construtor

**Ordem do aval E4B-SCA-25-ORFA-ENTRA** — dossiê → sonda1 → construtor. Começar pelo caso col246/36424 e curar a classe na mesma obra. A construção entra depois do pouso da FIM-DE-SEMANA-JA-OS-6-DO-RETRATO, pelo cruzamento em `app/chamados/reconciliador.py`. `app/docs/BACKLOG.md:1947–1948,2431` · `app/docs/RELATO.md:16445–16459`

## 1. Primeiro RED — foto literal do 36424

**Monte.** Sele a linha da sonda1 `36424 246 2 2 2 1 136215 3 1 0 0 0 1`. É col246, empresa 2, chamado 36424, `em_analise`, `turno_aberto`, presente em `qs_na_fila`. A célula 136215 está lavrada `cobranca_indevida` via `cartorio`, com protesto `COBRANCA_SEM_FURO`, `marcos_acesos(ch, cel) is None`, zero marcos pendentes e zero perguntas do chamado com `celula_absolveu` no dia do fato. Preserve os três últimos valores como asserções distintas. `bin/sonda_leitura.sh:235–241` · `app/chamados/catalogo/motor.py:19–29` · `app/chamados/catalogo/furo_modulos.py:15–16` · `app/chamados/services/painel.py:188–190` · `app/escala/models.py:1764–1786` · `app/ponto/services/lastro.py:138–181` · `app/chamados/models.py:2787`

**Afirme.** Na fixture, demonstre os predicados da porta: dia forte e célula correspondente, fato encerrado, protesto reconhecido, `pode_executar_csf` favorável, cobrança fora da guarda de órfã de reescrita e `reconciliaria()` favorável. Entregue um `EventoCelula` da célula pelo caminho existente e rode o consumidor real. Antes do fecho, o chamado está acessível pela fila. Depois, releia do banco `em_analise → resolvido`, via `sistema`, exatamente uma trilha `estado_chamado` e saída de `qs_na_fila`. Reentregar o fato preserva estado, trilha e nota. Em controles separados, retenção legítima preserva o chamado vivo e deixa zero nota de sucesso. `app/chamados/juizes.py:89–130` · `app/ponto/portas/celula.py:981–1002` · `app/ponto/management/commands/supra_juiz.py:246–290` · `app/chamados/reconciliador.py:558–621` · `app/chamados/models.py:292–308,661–716` · `app/chamados/catalogo/motor.py:88–96,109–112` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:112–150`

**Por que fica vivo no ramo atual.** `retratar_chamados_absolvidos_por_celula` seleciona o `turno_aberto` vivo. `_absolvido_pela_celula` devolve `None` em `reconciliador.py:1149–1150` porque `cobranca_indevida` integra `VEREDITOS_ACUSAM`. O laço dá `continue` em `:1122–1124`, antes de chamar `_retratar` e antes de o predicado chegar à guarda de marcos pendentes. O fechador por marco filtra `batida_ausente` e ainda exige `True`. O consumidor também chama o ramo independente da premissa do turno, e o cartório tenta o gate quando o julgamento produz `COBRANCA_SEM_FURO`. A passagem histórica do 36424 por esses caminhos e o resultado das suas guardas estão [nao verificado]. O zero de `celula_absolveu` mede o carimbo da pergunta. `app/chamados/reconciliador.py:335–338,696–699,1118–1126,1140–1153,1519–1534,1609–1621` · `app/escala/models.py:1780–1781` · `app/ponto/services/lastro.py:388–403` · `app/ponto/services/cartorio.py:1618–1629`

**Mutantes.** Retire do consumidor a entrega da lavra CSF ao retratador e exija que a asserção terminal morda. Na montagem, comprove que o ramo independente da premissa do turno deixa o caso para o RED, para ele não passar por outra via. Nos controles, aceite `cobranca_indevida` sem protesto reconhecido, ignore marco pendente ou passe por cima da conversa sem veredito. Cada alteração deve derrubar a asserção de que a cobrança segue viva. Preserve a lista `VEREDITOS_ACUSAM` e reutilize a leitura da lavra e os juízes do CSF já existentes, com fecho pela unidade `retratar` → `reconciliar`. `app/chamados/reconciliador.py:265–290,558–621,1148–1153,1519–1523` · `app/ponto/management/commands/supra_juiz.py:47–54,246–290` · `app/ponto/supra_juiz.py:561–588` · `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:116–168`

## 2. Demais REDs — dinheiro primeiro, depois fila

Colete a falha da base na asserção de comportamento, com a montagem já satisfeita. Onde a cópia já tem o caminho de sucesso, preserve o selo e prove que ele mata o mutante indicado. A execução dos casos propostos nesta cópia está [nao verificado]. `CLAUDE.md:386–389` · `app/ponto/tests/test_o_outbox_celula.py:293–307,373–383` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:97–150`

| Ordem e porta | Monte e afirme | Onde falha hoje e mutante |
|---|---|---|
| **2. Regeneração de vínculo e edição `editar_dia`** | Chamado de furo vivo antes da reescrita para folga. Cubra os dois atos e, na regeneração, o ramo de frota `recalculo=False`. Para expor a lacuna da frota, use `intervalo_pendente` com premissa regularizada pela nova folga e porta elegível. Confira a célula do dia, um fecho persistido e uma trilha após o `on_commit`. Repita o fato e conserve o dia de trabalho e a cobrança de outro colaborador como controles. `app/ponto/portas/celula.py:390–394,467–479,535–547,654–684` · `app/chamados/models.py:1345–1355` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:84–158` | A frota pula o cartório forçado e o callback de falta espúria seleciona `batida_ausente`. O caso ordinário desse módulo já tem selo na frota. **Mutante:** retire a entrega da reescrita elegível fora desse recorte, ou remova o evento comum de uma das duas portas. A asserção de estado ou a de entrega deve morder. `app/ponto/portas/celula.py:467–479,535–547,682–684` · `app/chamados/services/feriado_reavaliar.py:15–40,65–81` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:138–158` |
| **3. Decisão administrativa** | Use chamado legado `intervalo_pendente`, com pergunta viva e ata anterior que ainda impede o fecho. Monte batidas já completas para `veredito_celula(trabalhou)` seguir pelo ramo sem batida nova. Confira a pergunta com seu ato administrativo, a lavra via `admin` e o chamado `resolvido` após o ato e o consumo. Rode também a declaração de folga como controle da outra entrada de `fechar_o_fio_do_dia`. `app/ponto/services/veredito_celula.py:193–212,246–253,335–357` · `app/ponto/services/declarar_dia.py:191–208` · `app/ponto/tests/test_declarar_dia.py:144–185` | O laço tenta `reconciliar` antes de o `veredito_via='admin'` liberar a premissa. Para `intervalo_pendente`, os fechadores de turno e de lastro não pegam o caso, e o coletor genérico não preenche `FATO_FURO_INTERVALO`. **Mutante:** volte a oferecer o fecho somente antes da lavra administrativa. A decisão da pergunta passa e a asserção do chamado morde. `app/ponto/services/veredito_celula.py:207–212,351–357` · `app/chamados/models.py:1345–1355` · `app/chamados/catalogo/premissa.py:45–58,123–134` · `app/chamados/reconciliador.py:263–302,1118–1124` · `app/ponto/services/lastro.py:388–396` |
| **4. Abono por ausência ou justificativa** | Faça o chamado preceder a aprovação. Cubra ausência aprovada e justificativa pela porta real, com controle da justificativa ligada ao chamado de origem. No recorte de escape, use ausência parcial com período que dispense todos os marcos **do chamado** de intervalo e deixe outro marco do dia apagado. Prenda a primeira tentativa por guarda real e solte-a pela decisão que emite evento da pergunta. Afirme fecho após o consumo, nota de dispensa sem atribuir batida e preservação da cobrança cujo próprio marco ainda falta. `app/ponto/signals.py:148–170,255–277` · `app/ponto/services/cartorio.py:782–790,816–831` · `app/ponto/services/justificativa.py:16–47,217` · `app/chamados/signals.py:243–263` · `app/ponto/services/lastro.py:330–361` | O consumidor de ausência barra a lavra que ainda acusa. O evento de liberação chega, mas o fecho por marco pula `intervalo_pendente`. A justificativa de origem já tem chamada direta à retratação. **Mutantes:** conserve a exclusão do intervalo na reapreciação, trate dispensa como batida na nota ou aceite qualquer marco aceso quando outro marco cobrado segue apagado. `app/chamados/services/silencio_ausencia.py:29–42,94–109` · `app/ponto/services/lastro.py:153–181,330–361,388–403` · `app/ponto/services/justificativa.py:33–47` |
| **5. Batida tardia** | Registre pelo chokepoint uma batida nova que acenda o último marco cobrado. Use o dia-turno, incluindo a véspera na variante noturna. Cubra o caso ordinário `batida_ausente` e o escape de `intervalo_pendente` com recusa legítima no ato e liberação posterior pelo evento da pergunta. Confira a lâmpada de hora e tipo corretos, o fecho persistido, a nota e a repetição deduplicada com a mesma trilha. `app/ponto/registro_batida.py:118–146,170–180` · `app/ponto/signals.py:108–112,136–140,211–220` · `app/chamados/signals.py:243–263` · `app/ponto/services/lastro.py:82–95,153–181,388–403` | O save novo aciona o cartório. Após uma recusa normal, o evento da liberação encontra o mesmo recorte exclusivo de `batida_ausente`. O reenvio retorna antes do save. **Mutantes:** mantenha o corte por módulo no retry, case o marco só pela hora ou grave nova trilha no reenvio. `app/ponto/services/lastro.py:82–95,388–403` · `app/chamados/reconciliador.py:1519–1534,1547–1557` · `app/ponto/registro_batida.py:137–146` |
| **6. Chamado vivo antes da nova lavra** | Tenha `intervalo_pendente` com marco nomeado e outro marco do dia ainda furado. Faça a porta da célula publicar a ata que acende integralmente o que este chamado cobra. Afirme que o consumidor fecha somente a cobrança elegível. Repita com recusa real da porta e verifique chamado vivo, zero nota de sucesso e baixa normal do evento. Preserve A1–A6 para `batida_ausente`, inclusive rollback e retry se a nota falhar. `app/ponto/portas/celula.py:977–1002` · `app/ponto/services/cartorio.py:1496–1501,1554–1587` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:97–172` | O cartório conhece o universo `FURO_MODULES`. No consumidor, `intervalo_pendente` fica fora tanto dos módulos de turno quanto do fecho por marco. O coletor genérico deixa o fato de intervalo sem resposta. **Mutantes:** restaure o filtro exclusivo de `batida_ausente` ou grave sucesso mesmo quando o gate devolve `False`. `app/chamados/catalogo/furo_modulos.py:15–16` · `app/ponto/services/cartorio.py:141–156` · `app/chamados/reconciliador.py:263–302,335–338,1118–1124` · `app/ponto/services/lastro.py:388–403` |
| **7. Marco aceso antes do nascimento de `batida_ausente`** | Pela porta `abrir` e pela porta `criar`, peça cobrança com célula já ligada e todos os marcos nomeados acesos, com outbox previamente drenado. Exija prova de impressão estável. Uma montagem é dia forte pela FK, com contexto sem chave de dia reconhecida pelo cartório, de modo que o novo PK fique fora da lista usada na impressão. Afirme entrega pelo nascimento e fecho canônico após consumo. Controle com marco apagado ou indeterminado. `app/chamados/juizes.py:89–130` · `app/chamados/catalogo/modulos.py:219–225` · `app/ponto/services/cartorio.py:145–156,490–503,1443–1449` · `app/ponto/services/lastro.py:153–181` | O veto pré-nascimento e o INSERT explícito são de turno. O receiver chama o cartório, que pula a impressão estável. **Mutante:** retire a emissão do nascimento elegível e deixe só o receiver do cartório. A asserção do evento e a do chamado mordem. Mantenha o controle de nascimento `batida_ausente` sem lastro do teste C20. `app/chamados/models.py:1027–1046,1136–1140,1160–1181` · `app/chamados/signals.py:189–218` · `app/chamados/tests/test_c20_juiz3_outbox.py:99–116` |
| **8. Célula já absolvida antes de `abrir`/`criar` de turno** | Célula resolvida, veredito absolutório e zero pendências. Passe pelas duas portas e afirme veto, zero chamado e zero evento de nascimento. No controle de veredito acusatório, preserve o nascimento legítimo. `app/chamados/models.py:1027–1046,1136–1140,1160–1181` · `app/ponto/tests/test_o_outbox_celula.py:293–307,338–397` | O veto já está na base. Este é selo de regressão da matriz, com falha no **mutante** que remove a consulta a `_celula_que_absolve` de qualquer das duas portas ou troca o veto por ocultação na fila. `app/chamados/models.py:1027–1037,1136–1165` · `app/chamados/services/painel.py:188–190` |

## 3. Arquivos da cura e cruzamento

- **Consumo e CSF lavrado** — `app/chamados/reconciliador.py`, `app/ponto/supra_juiz.py` e `app/ponto/management/commands/supra_juiz.py`. Reutilize a leitura do veredito e dos protestos reconhecidos, as guardas e a unidade de retratação. O consumidor entrega o fato. O gate decide o chamado e `_gravar_estado` persiste a transição. `app/chamados/reconciliador.py:558–621,1513–1557` · `app/ponto/supra_juiz.py:561–588` · `app/ponto/management/commands/supra_juiz.py:47–54,246–290` · `app/chamados/models.py:292–308,661–716`
- **Costuras da matriz** — `app/ponto/services/lastro.py` para o fecho por marco no universo já reconhecido pelo cartório, `app/chamados/signals.py` para acordar o consumidor no nascimento elegível, `app/ponto/portas/celula.py` para o recorte de reescrita e `app/ponto/services/veredito_celula.py` para a ordem entre lavra e tentativa de fecho. Use as regras de recorte e as autoridades já existentes. Os REDs de abono e batida passam pelas portas atuais e exercitam a entrega e o consumo. `app/ponto/services/lastro.py:153–181,364–403` · `app/ponto/services/cartorio.py:131–156,1575–1587` · `app/chamados/signals.py:189–218,243–263` · `app/ponto/portas/celula.py:467–479,535–547,981–1002` · `app/ponto/services/veredito_celula.py:193–212,351–357` · `app/ponto/signals.py:136–170`
- **Selos** — acrescente o literal à cobertura de `app/ponto/tests/test_o_outbox_celula.py` e estenda os selos vizinhos de `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py` e `app/ponto/tests/test_veredito_celula.py` conforme as portas exercitadas. Preserve o selo E3 de acesso ao chamado. `app/ponto/tests/test_o_outbox_celula.py:163–207,293–307` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:97–172` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:84–158` · `app/ponto/tests/test_veredito_celula.py:45–79` · `app/chamados/tests/test_e3_portas_tarefa.py:157–168`
- **OS6** — dos três arquivos listados para o pouso, o recorte proposto cruza `app/chamados/reconciliador.py`. `app/chamados/services/fio.py` e `app/chamados/tests/test_e1_v15e_contrato_de_saida.py` ficam fora do recorte proposto. Rebaseie após o pouso e confira as guardas da retratação na base resultante. `app/docs/BACKLOG.md:1947` · `app/docs/RELATO.md:16458–16459` · `app/chamados/reconciliador.py:566–598`

**PROIBIDO** — except novo; fallback; esconder o chamado vivo (filtro de tela, exclusao de recorte); encerrar pela E3 ou por shell; curar CADASTRO/BATIDA por codigo; juiz novo; 2o escritor do fecho fora da porta; tocar models/ ou a lista fechada. `app/docs/BACKLOG.md:1947–1948,2431` · `app/docs/LEIS.md:60,94–95,122` · `app/docs/PLANO-PADROES.md:3–5,53–66` · `CLAUDE.md:386–394`

**Aceite da classe.** Repita a sonda1 com o mesmo universo de `qs_na_fila`, dia forte até hoje, célula do dia e deduplicação por empresa atual e `(colaborador_id, dia_do_fato)`. Na ordem `empresa / união / marco / turno / literal`, a entrada fornecida é `2 / 42 / 34 / 8 / 30`, `3 / 15 / 11 / 4 / 5`, `4 / 1 / 1 / 0 / 0`. A coluna literal é medida à parte da união. O pronto do aval pede o 36424 resolvido pela porta canônica e a classe medida em zero nas três empresas. Se houver saldo, mostre o que a porta recusou e mantenha a medição pelo mesmo recorte. `bin/sonda_leitura.sh:235–241` · `app/docs/RELATO.md:16459` · `app/docs/BACKLOG.md:1947` · `app/chamados/services/painel.py:158–190` · `app/chamados/reconciliador.py:1140–1153` · `app/ponto/services/lastro.py:153–181`

**padrao=Transactional Outbox** — a célula lavra, o evento entrega o fato e o consumidor passa o fecho ao escritor único. `app/docs/GLOSSARIO.md:11–17` · `app/docs/PLANO-PADROES.md:10,53–66`

- [nao verificado] Histórico do 36424 em produção: se houve emissão ou consumo do evento, ordem dos atos, qual guarda foi consultada, resultado do cartório e da premissa do turno, e qual condição fez `marcos_acesos` devolver `None`.
- [nao verificado] Contexto completo do chamado e da ata, conversa, retenções e situação da competência no instante do eventual fecho.
- [nao verificado] Função exata da A2 e equivalência da sua medida histórica de 25 colab-dia com o recorte da sonda1.
- [nao verificado] Identidade Git da cópia pelo hash informado, pouso efetivo da OS6 e diff final após integração. [nao verificado]
- [nao verificado] Execução ORM dos REDs, resultado dos mutantes e sonda pós-cura em produção.

## 30/11 01:47 · sessao 69a52464dd62 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

**BLOQUEIA — pre-verificação 5(a).** A tela descarta a frase da API em `ja_registrada`, o novo `conflito` tem dois contratos de leitura e a catraca de tipo cru deixou uma vaga em cada kernel. A recusa por colisão passou a usar os dados observados pela própria porta, com prova de regressão em memória nas duas APIs. `app/docs/BACKLOG.md:2454`, `app/templates/ponto/bater_ponto_v2.html:177`, `app/ponto/registro_batida.py:173-189`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:20-24`, `app/ponto/tests/test_dedup_retratada_c2.py:260-288`.

## BLOQUEIA

1. **`ja_registrada` perde a mensagem que o servidor já devolve.** O complemento manda mostrar a frase devolvida para a tentativa sem gravação. Tanto o dedup antes da porta quanto o reaproveitamento pela porta enviam `mensagem` com tipo e hora. A tela sempre renderiza “Essa batida já estava registrada”. O smoke injeta apenas o `status` e valida a frase fixa, deixando a perda da mensagem fora da prova. `app/docs/BACKLOG.md:2454`, `app/api/views.py:531-545`, `app/api/views_core.py:517-531`, `app/ponto/services/resposta_batida.py:34-49`, `app/templates/ponto/bater_ponto_v2.html:177`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:73`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:143-145`.
2. **`conflito` tem dois contratos de leitura.** A segunda posição segue sendo texto de recusa por competência ou de colisão humana, mas na colisão automática o serializador exige um atributo `.batida`. Na classe real, `str()`, concatenação e JSON preservaram a frase e descartaram o atributo. `copy`, `deepcopy` e a reconstrução via pickle levantaram `TypeError` em memória. Os leitores textuais atuais recebem a frase esperada. O problema é o contrato bifurcado, não uma falha demonstrada de persistência. Nas duas APIs atuais, `autoridade_humana=False` e os únicos kwargs expandidos são de substituição, então `fato_de_chao` é verdadeiro e o ramo `batida is None` recebe a variante de colisão. `CLAUDE.md:366-368`, `app/ponto/registro_batida.py:94-100`, `app/ponto/registro_batida.py:168-195`, `app/api/views.py:559-564`, `app/api/views.py:654-670`, `app/api/views_core.py:545-550`, `app/api/views_core.py:645-661`, `app/ponto/services/resposta_batida.py:7-19`.
3. **A catraca de tipo cru perdeu cobertura.** Os tetos ainda permitem uma comparação em cada API, embora o detector encontre zero após a retirada dos rótulos antigos. O selo passou com uma comparação `.tipo == 'E'` reinserida em cada kernel em memória. O novo `oposta['tipo'] == 'E'` é um rótulo de apresentação, mas fica invisível ao detector, que só reconhece `ast.Attribute`. O tripwire de **consultas** é outro selo e apertou de duas para uma ocorrência exata por kernel. `app/api/views.py:669-670`, `app/api/views_core.py:660-661`, `app/ponto/services/resposta_batida.py:13`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:20-24`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:41-77`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:21-37`.
4. **O fallback da colisão pode esconder a falta do motivo ou reenfileirar após um 2xx.** Sem `mensagem`, a tela afirma que a pessoa bateu há pouco usando uma frase própria. O smoke exige esse fallback. Se o campo vier como um objeto que falha na conversão para texto, a atribuição a `textContent` pode lançar e atingir o `catch` que grava na fila offline. Reproduzi o `TypeError` de conversão em memória com o trecho real e um dublê do DOM. O escritor atual emite uma string fixa, e ocorrência desse payload em produção é [nao verificado]. `CLAUDE.md:17-22`, `app/docs/BACKLOG.md:2454`, `app/ponto/services/resposta_batida.py:20`, `app/templates/ponto/bater_ponto_v2.html:163-179`, `app/templates/ponto/bater_ponto_v2.html:369-376`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:74`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:145`.

## Quem escreve e quem lê `conflito`

| Escritor ou leitor | Uso |
|---|---|
| `registrar_batida` | Escreve `None` no reuso e na criação comum. Escreve `str` na recusa por competência e na criação humana com colisão. Na recusa automática escreve `ConflitoBatida`, com o texto e a última oposta em `.batida`. `app/ponto/janelas.py:75-89`, `app/ponto/registro_batida.py:94-100`, `app/ponto/registro_batida.py:151-195`. |
| APIs e serializador de colisão | As APIs passam a segunda posição ao helper. O helper lê `.batida` diretamente e serializa os quatro campos selecionados. `app/api/views.py:654-670`, `app/api/views_core.py:645-661`, `app/ponto/services/resposta_batida.py:7-24`. |
| Aprovação em lote, justificativas e exceção autorizada | Testam a presença, interpolam o texto em mensagens de erro e concatenam o texto à justificativa. `anotar` grava a justificativa e encaminha a descrição à trilha. No lote, a recusa formatada também chega ao log e à resposta. `app/ponto/views.py:1847-1888`, `app/ponto/services/justificativa.py:188-203`, `app/ponto/services/justificativa.py:481-498`, `app/chamados/services/acoes_chamado.py:44-55`, `app/ponto/registro_batida.py:259-266`, `app/ponto/registro_batida.py:286-297`, `app/core/observ.py:153`. |
| Veredito de célula | Lê a segunda posição como `err`. Na recusa, compõe `ValueError` e o relatório textual. `app/ponto/services/veredito_celula.py:328-334`. |
| Materialização de disputa, retroativa e âncora | Testa veracidade, classifica o texto com `strip`/`lower`, compara o código traduzido e interpola o texto em exceção ou `erros`. Guarda o valor bruto em memória só no ramo `COMPETENCIA_APROVADA`, que recebe `str` simples. O texto já formatado segue para `recusa_motivo`, follow-up, log e resposta. `app/chamados/services/materializacao.py:1605-1652`, `app/chamados/services/materializacao.py:1722-1739`, `app/chamados/services/materializacao.py:1800-1824`, `app/chamados/services/materializacao.py:2141`, `app/chamados/catalogo/recusa.py:96-107`, `app/chamados/services/validacao.py:697-699`, `app/chamados/services/validacao.py:874-885`. |
| Regularização externa | Testa veracidade e interpola em `erros`. As APIs serializam a lista de strings e a view web a lê quando a materialização falha. `app/chamados/services/regularizacao_ext.py:78-89`, `app/chamados/services/regularizacao_ext.py:208`, `app/api/views.py:3003-3008`, `app/api/views_core.py:1294-1299`, `app/chamados/views_regularizacao.py:217-222`. |
| Triagem e comando de ensaio | Descartam o segundo valor. A triagem consulta a oposta novamente. `app/ponto/services/triagem_batida.py:700-722`, `app/ponto/management/commands/testar_pwa.py:184`, `app/ponto/management/commands/testar_pwa.py:198`, `app/ponto/management/commands/testar_pwa.py:219`, `app/ponto/management/commands/testar_pwa.py:228-229`. |

Os testes que leem `conflito` verificam texto, presença, `None` ou mensagem de asserção. C2 também exige o dicionário em `.batida`. `app/chamados/tests/test_bug_par_projetado.py:981`, `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:286`, `app/chamados/tests/test_marco_por_motivo.py:194,239`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:32-64`, `app/ponto/tests/test_b5_registro_julga.py:26`, `app/ponto/tests/test_bater_mesma_chave_idempotente.py:48`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:592-593`, `app/ponto/tests/test_dedup_envelope_template.py:46,77`, `app/ponto/tests/test_dedup_retratada_c2.py:250,267,269`, `app/ponto/tests/test_dedup_retratada_c3.py:106,118`, `app/ponto/tests/test_e3_status_lavrado.py:187`, `app/ponto/tests/test_registrar_batida.py:42,55,65,77`.

## Quem escreve e quem lê os demais valores

| Campo ou valor | Escrita e leitura no caminho auditado |
|---|---|
| `colaborador`, `timestamp`, `tipo`, `retratada_em`, `id`, `sequencia` | `registrar_batida` grava a linha no `create`, o modelo define `id` automático e `sequencia=1` por padrão. A porta também grava e limpa `retratada_em`, e o flip passa a alteração de `tipo` por `anotar`. Na colisão, `colisoes_tipo_oposto` filtra por colaborador, vigência da batida e instante em limites inclusivos, exclui o tipo pedido, ordena por `timestamp, pk` e projeta os quatro campos enviados ao helper. `app/ponto/migrations/0001_initial.py:59-61`, `app/ponto/models.py:25-28`, `app/ponto/models.py:70`, `app/ponto/registro_batida.py:115-128`, `app/ponto/registro_batida.py:176-195`, `app/ponto/registro_batida.py:286-288`, `app/ponto/registro_batida.py:308-331`, `app/ponto/services/flip_batida.py:41-49`, `app/ponto/services/resposta_batida.py:11-19`. |
| `tipo` do toque e tipo publicado | `proximo_tipo_de` alimenta `tipo_sugerido`, que preenche o formulário. O browser lê o toque para envio e fila offline. As APIs leem o pedido, podem corrigir com os juízes de turno ou marcos, passam o valor à porta e publicam esse valor no `ok`. A confirmação usa o `tipo` do JSON para título e cor. `app/core/juizes.py:215-224`, `app/ponto/services/triagem_batida.py:198-204`, `app/templates/ponto/bater_ponto_v2.html:104`, `app/templates/ponto/bater_ponto_v2.html:350-395`, `app/api/views.py:420,569-600,654-655,794`, `app/api/views_core.py:406,555-586,645-646,788`, `app/templates/ponto/bater_ponto_v2.html:159-175`. |
| `ts_efetivo`, `timestamp_dispositivo`, `HH:MM`, `sequencia` | As APIs capturam `agora` na entrada e `hora_do_aparelho` escolhe o instante efetivo e entrega a hora bruta. A porta persiste esses valores e a sequência fornecida por `sequencia_na_jornada`. No `ok` a API publica `localtime(batida.timestamp).isoformat()`. Na colisão ou reuso, o helper converte o instante do registro existente. A tela extrai o `HH:MM` tal como veio no ISO. A mesma `sequencia` publicada pode vir de registro histórico, cujo número era do dia de relógio, conforme o contador de divergência. `app/api/views.py:497-508,553-554,654-667,795-796`, `app/api/views_core.py:483-495,539-540,645-658,789-790`, `app/api/hora_do_aparelho.py:124-153`, `app/ponto/turnos.py:2404-2425`, `app/ponto/services/resposta_batida.py:12-20,37-46`, `app/templates/ponto/bater_ponto_v2.html:171-175`. |
| `com_dados`, `projetadas`, `g_op`, `colidem`, `autoridade_humana`, `fato_de_chao` | `_janela_oposto` escreve a janela de 60/300 s e `_casa_marco_proprio` fornece a exceção de marco próprio. A porta escolhe a projeção de dados para a chamada automática e lê a última linha. Os leitores institucionais usam a forma padrão, um com tuplas projetadas e outro com PKs para comparar com os criados no ato. As flags da porta decidem colisão e a consulta de competência. `app/ponto/registro_batida.py:21-50,103-128,161-189`, `app/chamados/services/materializacao.py:962-969,1637-1645`. |
| `status`, `mensagem`, `sucesso`, `em_disputa`, `motivos_disputa`, `aviso`, `erro` | Os kernels escrevem `ok`, `ja_registrada` antecipado e erros HTTP. Os helpers escrevem `ignorada_intervalo` e `ja_registrada` de reuso. A v2 lê `status`, os dados do `ok`, `mensagem` na colisão e `erro` no HTTP sem sucesso. O `showToast` escreve o erro como texto. `id`, `sequencia`, `sucesso`, `em_disputa`, `motivos_disputa` e `aviso` não entram nessa confirmação v2. O sync PWA lê o status HTTP para baixar a fila e `erro` no 400. `app/api/views.py:403-427,536-545,791-802`, `app/api/views_core.py:389-413,522-531,785-796`, `app/ponto/services/resposta_batida.py:14-24,40-49`, `app/templates/ponto/bater_ponto_v2.html:167-179,365-373`, `app/templates/core/_dialogo.html:26-38`, `app/static/pwa.js:153-175`. |

## FILA

- **POST legado de ponto.** A triagem descarta `conflito` e consulta a oposta depois da porta. Com a mesma sonda de retratação pós-porta, devolveu `id=None`, `tipo=None` e frase genérica. O caminho v2 online usa `/api/ponto/bater/`. O resíduo da terceira casca já está na fila. `app/ponto/urls.py:11-12`, `app/ponto/views.py:365-376`, `app/ponto/services/triagem_batida.py:700-722`, `app/ponto/tests/test_dedup_retratada_c2.py:245-254`, `app/templates/ponto/bater_ponto_v2.html:358-370`, `app/docs/BACKLOG.md:2534`.
- **Releitura institucional e concorrência interna.** A materialização volta ao mesmo juiz porque precisa de **todos** os PKs da colisão. A porta ainda faz `exists()` e depois avalia a projeção. A sonda cobre retratação depois do retorno, e o isolamento SQL real é [nao verificado]. `app/chamados/services/materializacao.py:1637-1648`, `app/ponto/registro_batida.py:123-128`, `app/ponto/tests/test_dedup_retratada_c2.py:74-100,245-288`.
- **Fila PWA e APK.** O sync ainda baixa pendências em `resp.ok`, inclusive colisão, sem usar o status do JSON. O `aviso` do `ok` continua fora da confirmação v2. A tela nativa está fora da cópia, e seu comportamento é [nao verificado]. `app/static/pwa.js:153-175`, `app/templates/ponto/bater_ponto_v2.html:167-179`, `app/docs/BACKLOG.md:2453-2455`.

## Porta e prova

O diff concentra a seleção da oposta na consulta que já decide a colisão. Os ramos de criação, dedup e recusa permanecem na porta registrada. A leitura de relógio que alimenta o ato fica nas APIs. O novo helper só converte um instante recebido. O `catch` de JSON já existia no trecho anterior do anexo, e o diff não acrescenta `except` Python. `app/core/portas.py:98-105`, `app/ponto/registro_batida.py:115-128,145-195`, `app/api/views.py:497-508`, `app/api/views_core.py:483-495`, `app/ponto/services/resposta_batida.py:7-24`, `app/templates/ponto/bater_ponto_v2.html:167-175`.

Em somente leitura, passaram **41 testes** de dedup e forma JS e **quatro verificações AST**. Reconstituí dois RED em memória. Retirar `.batida` falhou na asserção do dicionário. Restaurar o lookup do anexo falhou nas duas APIs com identidade e hora nulas após a retratação. Os nove blobs da cópia coincidem com o lado novo do diff fornecido. A ancestralidade dos commits, a rodada histórica do RED, o smoke Chromium, a suite inteira e o comportamento em produção ficam [nao verificado]. O smoke Chromium grava temporários, por isso ficou fora da execução em somente leitura. `app/ponto/tests/test_dedup_retratada_c2.py:260-288,312-343`, `app/ponto/tests/test_l030_forma_js.py:71-112`, `app/ponto/tests/test_chokepoint_batida_gate.py:42-74`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:164-172`, `app/core/tests/test_smoke_chromium.py:93-100`.

_9452 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
