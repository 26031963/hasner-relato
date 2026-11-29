# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 20:29** · publicado em **29/11/2026 20:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 20:29 · sessao a86ebda83677 · E4C-F8 · construtor · origem=Code

**E4C-F8 c1 construída na cópia sobre `7313080f53cf33da22369012f7b03e917d18c0f5`.** O diff tem sete arquivos e **zero `except`**. A execução com PostgreSQL e a certificação ficam com a pista, o Code e o opus. `docs/LEIS.md:147`

### Cura e arquivos tocados

- **U1 — Procedência.** A validação vigente fornece instante e autor da mesma fonte. A devolução faz a procedência recorrer ao carimbo de materialização. A carga de cinco batidas segue em uma consulta no teste. `chamados/models.py:3744`, `ponto/services/procedencia_batida.py:69`, `chamados/tests/test_e4c_f8_matriz.py:39`
- **U2 — Fila de flip.** A janela usa a validação vigente e inclui o instante exato do corte. O motivo técnico continua vindo de `recusa_motivo` e identifica a batida vizinha. `chamados/models.py:3727`, `ponto/services/flip_auto.py:116`
- **U6 — Resolver dia.** O calendário seleciona pelo texto corrente, carrega as decisões em lote e exige C21 e C6 no mesmo `agora`. Uma resposta futura, compensada ou só de brancos deixa a porta disponível quando o dia pede decisão. `chamados/juizes.py:1687`, `colaboradores/services/calendario.py:495`, `chamados/tests/test_e4c_f8_matriz.py:108`
- **Selos.** A matriz está em `chamados/tests/test_e4c_f8_matriz.py:39`. A cobertura de RECUSA, REABERTURA e nova resposta no FIO-DUP-C8 está em `ponto/tests/test_fechar3_troca_escala_gate.py:360`.

O padrão é **Parallel Change / Expand-Contract** na migração dos leitores, com **Single Writer Principle** na sequência e **Clock Injection** no calendário. `docs/GLOSSARIO.md:12`, `docs/GLOSSARIO.md:19`, `docs/GLOSSARIO.md:20`, `docs/PLANO-PADROES.md:88`

### RED → mutante

| Caso | Mutante que a asserção deve derrubar |
|---|---|
| **U1** | Voltar à coluna, pegar o autor legado quando vence a linha real, ignorar a devolução, fazer a resposta sintética limpar V ou consultar por batida. `chamados/tests/test_e4c_f8_matriz.py:39` |
| **U2** | Voltar ao carimbo da coluna, aceitar mera presença de V, trocar `>=` por `>` ou exigir que o motivo venha de um ato RECUSA. `chamados/tests/test_e4c_f8_matriz.py:66` |
| **U6** | Restaurar o pré-filtro pelo carimbo, usar apenas C6, usar o relógio corrente no lugar de `agora` ou tirar o `prefetch_related('decisoes')`. O selo compara a mesma janela com uma e cinco perguntas carimbadas. `chamados/tests/test_e4c_f8_matriz.py:108`, `chamados/tests/test_e4c_f8_matriz.py:120` |
| **U3/U7/U8** | Ignorar o passivo, tomar texto isolado como resposta ou usar o instante residual da coluna depois da compensação. A resposta posterior volta a contar. `ponto/tests/test_fechar3_troca_escala_gate.py:342`, `ponto/tests/test_fechar3_troca_escala_gate.py:360`, `chamados/tests/test_e4c_f8_matriz.py:143` |
| **U4** | Pular o ramo da via duplicata ou eleger o sobrevivente pela ordem do laço. `ponto/tests/test_fechar3_troca_escala_gate.py:303`, `ponto/tests/test_fechar3_troca_escala_gate.py:325` |
| **U5/U9** | Usar texto histórico, obter outro instante para o SILÊNCIO, incluir conversa ou retirar a confirmação de C6 sob trava. `chamados/tests/test_e4c_f8_matriz.py:162`, `chamados/tests/test_e1_v10.py:220`, `chamados/tests/test_f5_v5_guarda_sob_trava.py:326` |

U3/U4/U5/U7/U8/U9 são provas de conservação das regras já presentes no SHA. Os REDs da base reproduzidos em memória são U1, U2 e U6. `ponto/services/cartorio.py:1690`, `ponto/services/veredito_celula.py:189`, `colaboradores/services/ficha.py:166`, `folha/previa.py:139`, `ponto/services/dia_do_colab.py:64`

### Escritores e leitores dos campos

| Campos | Quem escreve e quem lê |
|---|---|
| `DecisaoPergunta.pergunta_id`, `pk`, `ato`, `ato_em`, `ato_por`, `ato_texto`, `resposta_mantem_validacao` | `registrar` insere. A face SQL lê vínculo, ordem, autoria e compensações para U1/U2. `leitura` e `composta` alimentam U6. `chamados/models.py:4859`, `chamados/models.py:3744`, `chamados/models.py:4580`, `chamados/models.py:4692` |
| `validada_em`, `validada_por` | Validação e `carimbar` escrevem. Resposta humana e devoluções limpam. A face SQL usa o par legado quando vigente. `chamados/services/validacao.py:164`, `chamados/models.py:3487`, `chamados/services/disputa_emissao.py:1544`, `chamados/services/validacao.py:310`, `chamados/services/validacao.py:388`, `chamados/models.py:3762` |
| `respondida_em`, `resposta_colab` | Resposta humana, automática e pela trilha escrevem. A síntese usa o instante legado quando falta linha. U6 usa o instante composto e o texto corrente. `chamados/services/disputa_emissao.py:1532`, `chamados/services/disputa_emissao.py:1762`, `chamados/services/disputa_emissao.py:1798`, `chamados/models.py:4545`, `colaboradores/services/calendario.py:509` |
| `materializada_em`, `materializada_por`, `via_resolucao`, `recusa_motivo` | Carimbo e descarimbo escrevem o trio. As portas de resposta, materialização, duplicata e recusa escrevem o motivo. U1 lê o par de materialização, U2 lê via e motivo, e C6 lê instante e via. `chamados/models.py:3419`, `chamados/models.py:3570`, `chamados/models.py:3673`, `chamados/services/disputa_emissao.py:1561`, `chamados/services/materializacao.py:1482`, `chamados/services/materializacao.py:1800`, `chamados/services/fio.py:1755`, `chamados/services/validacao.py:1016`, `ponto/services/procedencia_batida.py:73`, `ponto/services/flip_auto.py:129`, `chamados/juizes.py:1489` |
| Identidades e dados de exibição | `_nascer` grava disputa, dia e vínculos da pergunta que o calendário carrega. O registro de batida escreve origem, colaborador, instante e tipo. A materialização vincula `pergunta_origem`, e o flip grava alterações de tipo. A administração grava `username`, `first_name` e `last_name`, que U1 usa para exibir o autor. `chamados/models.py:3129`, `colaboradores/services/calendario.py:505`, `ponto/registro_batida.py:170`, `chamados/services/materializacao.py:1659`, `ponto/services/flip_batida.py:46`, `ponto/services/procedencia_batida.py:63`, `ponto/services/flip_auto.py:135`, `core/views_usuarios.py:291`, `core/views_usuarios.py:335` |

**Rodado sem banco.** Passaram 35 testes da catraca do turno e 20 do recorte C6. Os ensaios em memória reproduziram as falhas de U1/U2/U6 na base, passaram com a cura e derrubaram os mutantes de autoria, compensação, corte, motivo, relógio, C21 e carga por pergunta. Os sete arquivos compilaram em memória e `git diff --check` passou. `core/tests/test_medida_turno_do_par.py:30`, `chamados/tests/test_e3_r3_c6_sem_banco.py:3`, `chamados/tests/test_e4c_f8_matriz.py:39`

**Pista [nao verificado].** Ficam a matriz Django, os selos da procedência e do calendário, os casos FIO-DUP/C8 e os controles de SILÊNCIO sob trava. O Python local parou na importação de `django.contrib` para a matriz. O recorte auxiliar também teve dois erros de importação, em `django.urls` e `django.db`. Custo SQL real, suíte inteira, dados de produção e impacto por competência **[nao verificado]**. `chamados/tests/test_e4c_f8_matriz.py:5`, `ponto/tests/test_procedencia_batida.py:117`, `colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51`, `ponto/tests/test_fechar3_troca_escala_gate.py:303`, `chamados/tests/test_f5_v5_guarda_sob_trava.py:326`, `chamados/tests/test_e3_r3_c11_sem_banco.py:230`, `chamados/tests/test_e4c_f6f7_c7_sem_banco.py:76`

## 29/11 20:29 · sessao 234197b6829a · - · - · origem=Ronald (tmux)

Os sete `ValueError` vêm de fixtures antigas diante do relógio da L-128. O cartório exige que `hoje` seja o dia civil de `agora`. A fixture compartilhada corrige os três casos de prontidão. Os demais passam a fornecer o instante correspondente ao dia já declarado. `docs/PLANO-PADROES.md:97` `ponto/services/cartorio.py:1032` `folha/tests/_celulas.py:18` `chamados/tests/test_fabrica_por_evento.py:67` `ponto/tests/test_out_do_lote.py:290` `chamados/tests/test_o261e_f1_codex_v5.py:179`

Sem banco, passaram os 17 casos de `out` do lote, os cinco de tranca e os ensaios de fábrica, segunda passada, cluster, conversa e descarimbo. Os mutantes correspondentes falharam pelas asserções de comportamento. `ponto/tests/test_out_do_lote.py:298` `chamados/tests/test_e4b_c4_tranca_memoria.py:148` `chamados/tests/test_fabrica_por_evento.py:69` `chamados/tests/test_o261e_f1_codex_v5.py:185` `chamados/tests/test_fechar3_retorno_do_gate.py:219` `chamados/tests/test_e1_v9.py:405` `chamados/tests/test_e4a_relogio_injetado.py:63`

A fixture de prontidão levou o par consistente ao corpo real do cartório com o dia padrão e com um dia explícito. A fonte c17 reproduziu o `ValueError`. As três invariantes de prontidão passaram com grade dublada. Suite ORM e produção da grade **[nao verificado]**. `folha/tests/_celulas.py:24` `ponto/services/cartorio.py:1032` `folha/export.py:1219`

## 29/11 20:29 · sessao d6104d2f1753 · - · - · origem=Ronald (tmux)

Confirmei as causas das seis falhas atribuídas. A âncora de nascimento e a expectativa do relógio eram registros deslocados. O C7 precisava conservar a leitura composta até o C21. A comparação de `materializada_em` protege o carimbo já gravado e foi registrada com limite de uma ocorrência. `chamados/tests/test_e1_v15e_contrato_de_saida.py:191` `chamados/tests/test_e4a_relogio_injetado.py:51` `chamados/models.py:2060` `chamados/tests/test_contract_leitores_vitalidade.py:300`

Sem banco, passaram os 17 testes F5 e relógio, os cinco da catraca de saída e os dois selos B/C extraídos por AST. Os mutantes B/C acusaram apenas os respectivos leitores. O mutante que retirou o horizonte do descarimbo falhou na expectativa da chamada ao C6. A catraca de vitalidade acusou tanto a duplicação da guarda quanto outro campo cru no mesmo escopo. `chamados/tests/test_e4c_f5_selo_chamada.py:189` `chamados/tests/test_os6_relogio_memoria.py:17` `chamados/tests/test_e1_v15e_contrato_de_saida.py:178` `chamados/tests/test_e4c_f5_voltaB_sitios.py:29` `chamados/tests/test_e4c_f5_voltaC_sitios.py:25` `chamados/tests/test_e4a_relogio_injetado.py:51` `chamados/tests/test_contract_leitores_vitalidade.py:340`

Execução ORM da pista e custo SQL **[nao verificado]**.

## 29/11 20:29 · sessao 5b4275af41db · PISTA3-CHROMIUM-SAI · verificador · origem=Code

## BLOQUEIA

- **O filho controlado já fabrica o aceite no cenário `normal`.** O teste fornece HTML vazio e exige o JSON verde. O filho monta o contexto, o `Page.frameNavigated`, o `pronto: true`, a largura `1366` e a resposta de `Page.navigate` com o mesmo loader. Em memória, o lançador da cópia aceitou esse JSON. Aceitou também quando mudei apenas a URL do `frameNavigated` para `about:blank`, mantendo o pedido de navegação para `p.html`. O leitor do evento confere sessão e frame e guarda o loader. A URL do evento fica sem leitura. [teste:19](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:19) · [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [filho:62](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:62) · [filho:138](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:138) · [lançador:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:78)
- **A ordem dos eventos permite cruzar contexto e documento.** O lançador guarda `contextoPrincipal` e `loaderAtual` separadamente. Em memória, entreguei o contexto do documento concorrente, o `frameNavigated` com o loader autorizado e, em seguida, o binding do contexto concorrente. O lançador publicou `pronto: true` e largura `999`. Na recarga, também publicou `999` quando o `frameNavigated` da recarga chegou seguido pelo binding do contexto inicial, antes do novo contexto. Os REDs de segundo documento entregam frame e contexto juntos, nessa ordem, e deixam esse cruzamento passar. [lançador:80](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:80) · [lançador:88](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:88) · [lançador:110](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:110) · [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [filho:77](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:77)
- **A recarga combina dois pedidos sem conferir se são o mesmo.** `Network.requestWillBeSent` fixa o loader do primeiro GET elegível. Uma pausa `Fetch` com conteúdo, na mesma rota e frame, arma `recargaSolicitada` antes da resposta de `Fetch.fulfillRequest`. Em memória, o evento `Network` do pedido A e a pausa `Fetch` do pedido B, com identificadores divergentes, liberaram o veredito `999` do loader A. O RED do segundo GET cobre a sobrescrita do loader. A correlação entre os dois pedidos fica sem selo. [lançador:83](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:83) · [lançador:115](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:115) · [lançador:133](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:133) · [lançador:146](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:146) · [teste:82](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:82)

### Quem escreve e quem lê

| Campo ou evento | Quem escreve | Quem lê |
|---|---|---|
| `loaderId` | O processo CDP fornece o valor na resposta de `Page.navigate`, em `Page.frameNavigated` e em `Network.requestWillBeSent`. No teste, o filho escreve os três. [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [filho:55](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:55) · [filho:150](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:150) | O lançador grava `loaderAtual` e `loaderRecarga` a partir dos eventos. `leBinding` lê os dois e o loader da resposta de navegação antes de atualizar `ultima`. [lançador:80](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:80) · [lançador:110](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:110) |
| `Page.frameNavigated` | O processo CDP envia o evento pelo fd 4. Na fixture, `documento()` monta o quadro e `envia()` escreve no pipe. [filho:25](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:25) · [filho:47](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:47) | O leitor do fd 4 filtra `sessionId` e `frame.id` e copia `frame.loaderId`. [lançador:67](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:67) · [lançador:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:78) |
| `pronto` | A sonda do feriado escreve `false` durante a medição e `true` ao encerrá-la, inclusive por erro. A da ausência escreve `!dados.post`. O filho escreve ambos os valores nos cenários controlados. [feriado:44](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:44) · [feriado:141](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:141) · [feriado:516](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516) · [ausência:35](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [filho:7](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:7) · [filho:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:78) | O lançador usa `=== true` para concluir e também lê o campo no timeout e no diagnóstico. Os testes Python exigem `True` e conferem o resultado separadamente. [lançador:118](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:118) · [lançador:175](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:175) · [lançador:195](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:195) · [feriado:527](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [ausência:175](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_ausencia_efeito.py:175) · [ausência:184](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_ausencia_efeito.py:184) |
| `larguraViewport` | A sonda do feriado escreve `window.innerWidth`. O filho fornece `1366` ou `999`, inclusive na medição parcial. [feriado:254](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:254) · [feriado:275](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:275) · [feriado:355](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:355) · [filho:7](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:7) · [filho:19](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:19) · [filho:78](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium_controlado.js:78) | O lançador repassa o campo no JSON aceito. O verificador do feriado compara com a largura esperada. Os REDs do lançador comparam o JSON final e o parcial. [lançador:118](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:118) · [lançador:193](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:193) · [feriado:535](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:535) · [feriado:759](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:759) · [teste:70](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:70) · [teste:85](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:85) |

## FILA

- **Certificação da c3.** Rodei os contrafactuais em memória, com transporte simulado e sem gravar arquivos. Execução em Node nativo, ordem dos eventos no Chromium real, recorte `core`, verde na pista3 e causa da saída original **[nao verificado]**. Hash e merge-base também **[nao verificado]**, pois a cópia aberta veio sem `.git`. [entrada do teste:19](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:19) · [critério da obra:2702](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/docs/BACKLOG.md:2702)
- **Inventário do anexo.** `r.md` lista três arquivos tocados. O diff fornecido inclui um quarto, `test_smoke_clique_feriado_vira_trabalho.py`, com a mudança no verificador e seus testes. [feriado:527](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [feriado:801](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:801)

## SEM ACHADO

- **Os REDs mordem os mutantes declarados.** Confirmei em memória que retirar `.end()` deixa o filho à espera de EOF, resolver só por `id` publica `DevTools: resposta alheia`, retirar a igualdade dos loaders publica `999` tanto no final quanto no parcial, e retirar `loaderRecarga === undefined` deixa o segundo GET publicar `999`. [teste:28](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:28) · [teste:58](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:58) · [teste:67](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:67) · [teste:70](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:70) · [teste:82](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_feriado_chromium.py:82)
- **Segundo juiz, segundo escritor fora da porta e relógio.** `confere_medidas` substitui o método anterior e os novos testes chamam essa mesma função. A atribuição de uma medição a `ultima` passa por `leBinding`. As leituras novas de `performance.now()` calculam a idade dos comandos para o diagnóstico. O `pronto` do feriado marca término, inclusive com erro, e o Python julga o resultado pelo `motivo` e pelas medidas. [feriado:527](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [feriado:796](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:796) · [feriado:807](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:807) · [lançador:54](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:54) · [lançador:110](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:110) · [lançador:125](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:125)
- **`except` novo: zero.** O diff troca o `.catch` de `Fetch` por um `.catch` partilhado com o binding. No encerramento, a ordem escrita é armar a trava, emitir o diagnóstico, sinalizar o filho e fechar o fd 3. [lançador:98](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:98) · [lançador:202](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/smoke_feriado_chromium.js:202) · [feriado:801](/home/ronald/codex_ws/a0647f2bb052bd451ed48a01183189c085652afb/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:801)

## 29/11 20:28 · sessao 209adf21dac4 · - · - · origem=Ronald (tmux)

## BLOQUEIA

- **O filho controlado já fabrica o aceite, sem abrir uma página.** O teste passa o executável da fixture ao lançador. A fixture escreve no fd 4 a resposta de `Page.navigate`, o `Page.frameNavigated`, o contexto principal e o `smokeRegistra` com `pronto: true` e largura `1366`. O lançador compara valores vindos desse mesmo filho e publica o JSON que o Python espera. No V8 com pipe simulado, alterei em memória apenas a URL enviada em `Page.navigate`. **Os 10 cenários conservaram as mesmas saídas.** A fixture lê o comando, mas usa sua própria URL fixa. `app/core/tests/test_smoke_feriado_chromium.py:19`, `app/core/tests/test_smoke_feriado_chromium.py:89`, `app/core/tests/smoke_feriado_chromium_controlado.js:7`, `app/core/tests/smoke_feriado_chromium_controlado.js:62`, `app/core/tests/smoke_feriado_chromium_controlado.js:126`, `app/core/tests/smoke_feriado_chromium.js:110`, `app/core/tests/smoke_feriado_chromium.js:184`.
- **A recarga cruza dois sinais sem confirmar que vêm do mesmo pedido.** O primeiro `Network.requestWillBeSent` elegível fixa `loaderRecarga`. Qualquer pausa de GET elegível na mesma rota pode ligar `recargaSolicitada`, antes da resposta ao `Fetch.fulfillRequest`. O aceite combina a flag com o loader fixado, sem cruzar os identificadores dos pedidos. O RED atual envia pedido e pausa juntos para cada GET. `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:115`, `app/core/tests/smoke_feriado_chromium.js:133`, `app/core/tests/smoke_feriado_chromium_controlado.js:89`, `app/core/tests/test_smoke_feriado_chromium.py:82`.
- **O diff anexado inclui alterações de produto presentes na cópia.** Entre elas, a foto da reversão volta a ser escrita antes da transação e das travas, e a reversão passa da releitura sob trava ao re-chaveamento sem conferir se a ida gravou a linha ou se o dia ainda é o da ida. A mudança de auditoria também duplica a derivação do IP que já existe em `core.observ`. A relação do hash com `main` está [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:234`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:368`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:500`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:522`, `app/core/auditoria.py:17`, `app/core/observ.py:35`, `CLAUDE.md:37`.
- **A certificação da c3 no ambiente real segue aberta.** Node nativo, Chromium real e recorte `core` da c3 [nao verificado]. A checagem em memória exercitou o lançador e a fixture com transporte simulado. `app/core/tests/test_smoke_feriado_chromium.py:19`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `CLAUDE.md:28`.

| Campo ou evento | Quem escreve | Quem lê |
|---|---|---|
| `loaderId` | O protocolo CDP fornece `result.loaderId` de `Page.navigate`, `frame.loaderId` do evento e `params.loaderId` do pedido. No ensaio, a fixture escreve os três. `app/core/tests/smoke_feriado_chromium_controlado.js:47`, `app/core/tests/smoke_feriado_chromium_controlado.js:55`, `app/core/tests/smoke_feriado_chromium_controlado.js:150`. | O lançador grava `loaderAtual` e `loaderRecarga`. `leBinding` captura o primeiro e o compara com a resposta de `Page.navigate` ou com o loader da recarga, antes de atualizar `ultima`. `app/core/tests/smoke_feriado_chromium.js:80`, `app/core/tests/smoke_feriado_chromium.js:114`, `app/core/tests/smoke_feriado_chromium.js:184`. |
| `Page.frameNavigated` | CDP no caminho Chromium. A fixture monta e emite `sessionId`, `frame.id`, `loaderId` e `url` no caminho controlado. `app/core/tests/smoke_feriado_chromium.js:20`, `app/core/tests/smoke_feriado_chromium_controlado.js:25`, `app/core/tests/smoke_feriado_chromium_controlado.js:47`. | O lançador filtra sessão e frame, então lê `frame.loaderId`. `frame.url` fica fora do aceite. O contexto principal vem de um evento separado e é associado pelo frame. `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:88`, `app/core/tests/smoke_feriado_chromium.js:110`. |
| `pronto` | A sonda do feriado escreve `false` durante a medição e `true` ao terminar, inclusive com falha. A sondagem antecipada de console também pode publicar `true`. A ausência escreve `!dados.post`. A fixture escreve ambos os valores. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:42`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:141`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/smoke_feriado_chromium_controlado.js:7`, `app/core/tests/smoke_feriado_chromium_controlado.js:77`. | O lançador lê `pronto` para encerrar, vetar a conclusão inicial quando há recarga e gerar diagnóstico. Os verificadores Python exigem `True` e conferem motivo e medidas. `app/core/tests/smoke_feriado_chromium.js:118`, `app/core/tests/smoke_feriado_chromium.js:175`, `app/core/tests/smoke_feriado_chromium.js:195`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:165`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:182`. |
| `larguraViewport` | A sonda do feriado escreve `window.innerWidth` em três pontos. A fixture escreve `1366` e `999`. A sonda de ausência só recebe a largura de emulação pelo chamador e não publica o campo. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:254`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:275`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:355`, `app/core/tests/smoke_feriado_chromium_controlado.js:7`, `app/core/tests/smoke_feriado_chromium_controlado.js:19`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`. | O lançador repassa no JSON. O Python do feriado compara com a largura esperada. O teste do pipe compara o JSON final e a largura parcial. `app/core/tests/smoke_feriado_chromium.js:118`, `app/core/tests/smoke_feriado_chromium.js:193`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:535`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:759`, `app/core/tests/test_smoke_feriado_chromium.py:70`, `app/core/tests/test_smoke_feriado_chromium.py:85`. |

## FILA

- Identificar o evento ou valor que deixou a c2 em “carregando o documento” no Chromium real [nao verificado]. O RED parcial da c3 encerra por erro Fetch injetado. O caminho de diagnóstico de 30 s fica fora desse teste, cujo teto é 10 s. `app/core/tests/smoke_feriado_chromium_controlado.js:130`, `app/core/tests/test_smoke_feriado_chromium.py:19`, `app/core/tests/test_smoke_feriado_chromium.py:70`, `app/core/tests/smoke_feriado_chromium.js:174`.

## SEM ACHADO

- **Os REDs mordem as guardas que exercitam.** No modelo, retirar a comparação de loader publica `999` no aceite final e na medição parcial. Retirar a trava do primeiro GET permite que o segundo publique `999`. Retirar o veto ao `pronto` inicial também publica `999` na recarga. `app/core/tests/smoke_feriado_chromium.js:83`, `app/core/tests/smoke_feriado_chromium.js:116`, `app/core/tests/test_smoke_feriado_chromium.py:64`, `app/core/tests/test_smoke_feriado_chromium.py:67`, `app/core/tests/test_smoke_feriado_chromium.py:70`, `app/core/tests/test_smoke_feriado_chromium.py:79`, `app/core/tests/test_smoke_feriado_chromium.py:82`.
- No mesmo modelo, resolver resposta só por `id` publica `DevTools: resposta alheia`. Retirar o filtro de sessão dos eventos ou a igualdade de contexto publica `999`. Retirar o código de saída `1` deixa passar a saída prematura com código `0`. Retirar `.end()` deixa o filho sem EOF e sem saída após o sinal. `app/core/tests/smoke_feriado_chromium.js:62`, `app/core/tests/smoke_feriado_chromium.js:73`, `app/core/tests/smoke_feriado_chromium.js:78`, `app/core/tests/smoke_feriado_chromium.js:111`, `app/core/tests/smoke_feriado_chromium.js:202`, `app/core/tests/test_smoke_feriado_chromium.py:28`, `app/core/tests/test_smoke_feriado_chromium.py:47`.
- **No recorte do smoke**, o lançador decide quando publicar e o Python julga o resultado. `pronto` indica fim da sonda, inclusive com erro. `motivo` e as medidas determinam o aceite. A largura vem da mesma propriedade do navegador nos três pontos. `performance.now()` fica na borda do pipe e mede só a idade dos comandos pendentes. **Zero `except` novos no diff.** O `.catch` reaproveitado agora cobre também o binding e opera com ou sem recarga. `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:98`, `app/core/tests/smoke_feriado_chromium.js:125`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:254`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:275`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:355`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527`.

## 29/11 20:25 · sessao 73190b430f87 · - · - · origem=Ronald (tmux)

As cinco falhas examinadas são **(iii)**, fixtures ou expectativas anteriores ao contrato de Clock Injection, L-128. `docs/PLANO-PADROES.md:97`

- Os três casos CSF compartilham a expectativa em `ponto/tests/test_csf_turno_sem_marcos.py:406`. Atualizar a chamada esperada para exigir `self.colab`, `hoje` e `agora`. O consumidor deriva o dia de seu instante e entrega o par ao E2. As provas de zero carimbo, integridade de setembro e segunda lavra permanecem. `chamados/reconciliador.py:1508` `chamados/reconciliador.py:1538` `ponto/tests/test_csf_turno_sem_marcos.py:385` `ponto/tests/test_csf_turno_sem_marcos.py:441`
- O dublê de `desfazer_carimbo_sem_lastro` deve receber `agora`, além de `hoje`, e preservar a comparação da lista exata de perguntas de fato. A fixture já possui um par coerente. `chamados/tests/test_e1_v9.py:39` `chamados/tests/test_e1_v9.py:392` `chamados/services/fabrica_da_celula.py:169`
- Na Trança, injetar `_tz.localdate` na extração AST, usar `hoje=T.AGORA.date()` e isolar a importação da justificativa. A execução com esses ajustes aplicados somente em memória passou 5/5 sem banco. O mutante `sem_publicar_colab` falhou ao entregar `None` ao observador. O mutante `sem_restaurar_colab` falhou ao deixar o colaborador interno instalado. `chamados/tests/test_e4b_c4_tranca_memoria.py:124` `chamados/tests/test_e4b_c4_tranca_memoria.py:156` `chamados/tests/test_e4b_classe_e_memoria.py:24` `ponto/services/cartorio.py:1025`

Para o teste adicional do cluster, a borda simulada já congela 20/10 e pode fornecer o par civil em vez de usar o dia do fato, 15/10. A asserção de contagem 0/1 segue intacta. `chamados/tests/test_fechar3_retorno_do_gate.py:28` `chamados/tests/test_fechar3_retorno_do_gate.py:47` `chamados/tests/test_fechar3_retorno_do_gate.py:205` `ponto/services/cluster_espurio.py:176`

**[nao verificado]** Casos ORM e dados de produção.

## 29/11 20:23 · sessao 448824a057cc · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c3 vincula `pronto` e `larguraViewport` ao `loaderId` da navegação do smoke. O lançador compara o loader de `Page.frameNavigated` com o devolvido por `Page.navigate`. Na recarga, fixa o loader do primeiro GET de documento na rota esperada. A comparação ocorre antes de atualizar a medição parcial ou publicar o veredito. [Filtro do documento](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:78) · [Aceite da medição](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:110)

**Regressão da c2.** A c2 condicionava o aceite a um quadro `smokeDocumento` com `location.href` exato, emitido por um script de início de documento. O filho controlado fabricava esse quadro com a URL esperada. A c3 usa os eventos de navegação CDP no lugar desse quadro. O anexo registra a parada em “carregando o documento”, mas o evento ou valor exato que divergiu no Chromium real está **[nao verificado]**. [Quadro legado na fixture](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:47) · [Configuração CDP da c3](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:157)

**Timeout de 10 s.** A c1 usava `createReadStream` no fd 3 do filho e o lançador mandava `SIGTERM` com o escritor ainda aberto. Reproduzi localmente o mecanismo em `libuv`: com uma leitura pendente, o encerramento ficou bloqueado até o EOF. A c3 encerra a escrita no fd 3 após o sinal. O teste exige o EOF, um único JSON e os dois Fetch ainda pendentes no diagnóstico de saída. A reprodução no processo Node original da c1 está **[nao verificado]**. `5f1dcda21:app/core/tests/smoke_feriado_chromium_controlado.js:27` · `5f1dcda21:app/core/tests/smoke_feriado_chromium.js:152` · [Fechamento do pipe](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:202) · [Teste com teto de 10 s](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19)

### RED → mutante

Os contrafactuais abaixo foram exercitados em V8 com transporte simulado. Os quatro testes novos e o RED de encerramento reforçado também falharam contra o lançador da c2 nesse modelo. A execução local do teste Python parou em `FileNotFoundError: node`. Node nativo, Chromium real e o recorte `core` da c3 ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Entrada do teste](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:19) [nao verificado]

| RED | Mutante e efeito observado no modelo |
|---|---|
| [Fetch pendente no encerramento](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:28) | Remover `navegador.stdio[3].end()`. O filho recebe o sinal e fica à espera do EOF. |
| [Resposta de outra sessão](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:58) | Resolver a pendência só por `id`. A resposta alheia vence e publica `DevTools: resposta alheia`. |
| [Segundo documento publica `pronto`](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:67) | Remover a comparação dos loaders. O segundo documento publica largura `999`. |
| [Segundo documento altera a largura parcial](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:70) | Remover a mesma comparação. A medição com `pronto: false` sai com `999`, em vez de `1366`. |
| [Segundo GET na URL da recarga](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:82) | Remover `loaderRecarga === undefined`. O segundo GET troca o loader autorizado e publica `999`. |

Os mutantes dos selos existentes do lançador também falharam no modelo. Foram retirados, individualmente, o código de saída `1` antes de `pronto`, o filtro de sessão dos eventos, a igualdade do contexto, a comparação do loader e o veto ao `pronto` inicial quando há recarga. [Selos existentes](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:47) · [Selo da recarga](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:79)

### Escrita e leitura do protocolo

| Campos | Escritor → leitor |
|---|---|
| `executavel`, `caminho`, `largura`, arquivo de `respostas`, `urlRecarga` | Os chamadores Python montam o `argv` e o JSON. O lançador lê para abrir o Chromium, emular a viewport e servir as rotas locais. [Feriado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598) · [Ausência](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:148) · [Leitura](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:10) |
| `id`, `method`, `params`, `sessionId`, `result`, `error.message` | `comando` escreve no fd 3. Chromium ou fixture devolve o quadro no fd 4. O lançador cruza `id` e `sessionId` para resolver ou rejeitar a pendência. [Envio](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:125) · [Recepção](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:67) |
| `targetId`, `frameTree.frame.id`, `frame.loaderId`, `loaderId`, `errorText`, `context.id`, `auxData`, `executionContextId`, `name`, `payload` | CDP fornece identidade, contexto e envelope do binding. O lançador registra sessão, frame, loader e contexto principal. `leBinding` filtra e lê o payload da sonda. [Configuração e navegação](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:157) · [Eventos e binding](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:78) |
| `requestId`, `request.url`, `request.method`, `type`, `resourceType`, `frameId`, `responseCode`, `responseHeaders`, `body`, `errorReason` | CDP entrega pedido e pausa. O lançador fixa o loader da recarga pelo pedido e responde à pausa com conteúdo, 404 ou bloqueio. [Pedido da recarga](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:83) · [Resposta Fetch](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:133) |
| `pronto`, `etapa`, `motivo`, `errosConsole`, `larguraViewport` e demais medidas | As sondas escrevem o JSON. O lançador mantém `ultima`, usa `pronto` e `inicio` para decidir o fim e escreve o veredito no stdout. Os testes Python conferem as medidas, incluindo o efeito, os chips e o painel na ausência. [Sonda do feriado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:139) · [Verificador do feriado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [Sonda da ausência](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) · [Leitura da ausência](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:165) | [nao verificado]
| `evento`, `etapa`, `motivo`, `codigo`, `sinal`, `pendentes[].{id,method,idadeMs}` | O lançador escreve `smoke-cdp` no stderr. O RED de encerramento lê a ordem, o motivo e os comandos pendentes. [Diagnóstico](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:49) · [Asserções](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:35) |

**Arquivos tocados:** [lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:1), [filho CDP controlado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:1) e [testes Python](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:1). Contagem do diff: **0 `except` novos e 0 `catch` adicionais**. [Tratador reaproveitado](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:98) [nao verificado]

## 29/11 20:17 · sessao 7cc41d0e20ac · CLASSE-D-NA-FRENTE-DA-E4D · construtor · origem=Code

A sonda de 29/11 registrou **23 dias-colaborador em `d`**, 22 da `emp2` e 1 da `emp4`, todos `sem_porta`, `oper` e `semC5`. **(i) ESTRUTURA: 0 casos demonstrados. (ii) CADASTRO/BATIDA: 11 chaves têm diagnóstico anterior de CADASTRO no `RELATO`, 10 de `col97` e 1 de `col327`.** A sonda das 20h não confirma o dono dessas 11, e a classificação dos outros 12 dias é [nao verificado]. `residual/r.md:7–8,11–39` (saída de `sonda.py` no anexo) · [RELATO.md:16225](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/RELATO.md:16225)

- **O que `d` mede.** A Folha fornece os dias retidos e a tarefa publica a rota. Depois de consultar os destinos que conhece, o vigia registra `d` quando há célula, falta pergunta viva, a pessoa consta da lista e a data está ausente. `dias_na_lista` só projeta assinaturas datadas, e o ramo `d` não consulta o E6. O marcador `semC5` também não determina o dono. [vigia_fio.py:569](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:569) · [vigia_fio.py:630](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:630) · [vigia_fio.py:654](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:654) · [cadastro_realidade.py:1249](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/escala/services/cadastro_realidade.py:1249)
- **Os 11 casos com diagnóstico anterior.** Para `col97`, o E6 classifica falta de vínculo no dia como CADASTRO e o Retrato tem destino para o painel de vínculo. Para `col327`, o corte de parcial sem período atribui o acerto ao admin e o Retrato tem destino para a lista de ausências filtrada pelo dia. Esses destinos existem no código fora da projeção que o vigia usa. Nos 23 dias da rodada, o protesto, o produtor datado, os insumos do E6 e a publicação efetiva desses destinos são [nao verificado]. [e6_oraculo.py:98](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/ponto/management/commands/e6_oraculo.py:98) · [CORTES.md:462](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/CORTES.md:462) · [portas_retencao.py:33](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/folha/portas_retencao.py:33) · [portas_retencao.py:148](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/folha/portas_retencao.py:148)

**Entrega:** 0 arquivos tocados, 0 `except` novos e 0 campos lidos ou gravados por diff. A cópia está limpa no hash solicitado. Sem caso estrutural demonstrado, a L-099 não fundamenta uma cura nesta volta. **RED → mutante:** sem regra nova para apagar. O padrão observado é **lâmpada**: o cartório lavra o veredito, C5 lê `CelulaDia.veredito` e publica `data` e `dono_do_dia` por dia, e `ListaDoAdmin` lê a projeção da lista. [LEIS.md:122](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/LEIS.md:122) · [GLOSSARIO.md:13](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/docs/GLOSSARIO.md:13) · [cartorio.py:1320](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/ponto/services/cartorio.py:1320) · [cadastro_realidade.py:168](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/escala/services/cadastro_realidade.py:168) · [cadastro_realidade.py:241](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/escala/services/cadastro_realidade.py:241) · [vigia_fio.py:185](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/services/vigia_fio.py:185)

**Sem banco:** passaram 19 testes existentes de C11 e da tarefa do dia e 11 verificações sintéticas em memória do censo, do E6 e dos destinos do Retrato. A classificação atual dos 23 e a certificação pelo Code e pelo Opus ficam [nao verificado]. [test_e3_r3_c5_sem_banco.py:153](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_r3_c5_sem_banco.py:153) · [test_e3_r3_c6_sem_banco.py:278](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_r3_c6_sem_banco.py:278) · [test_e3_portas_v6_sem_banco.py:15](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_portas_v6_sem_banco.py:15) · [test_e3_c8b_sem_banco.py:163](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/test_e3_c8b_sem_banco.py:163) · [e4_apoio.py:8](/home/ronald/wt-codex-classe-d-na-frente-da-e4d-200048/app/chamados/tests/e4_apoio.py:8) [nao verificado]

## 29/11 20:14 · sessao 39e3424db71b · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a c17 na cópia de `0e23e0f5777b4ff73b5f0c9d5c13bd4ad5a350ef`. O par `hoje` e `agora` acompanha o julgamento, a fábrica, o fecho e os receivers síncronos. O E2 e o gate aplicam o horizonte desde a seleção. A compensação F5 volta a ler o relógio sob a trava. O diff tem **zero `except` novos**. A certificação fica com o Code e o opus verificador. `core/relogio_ato.py:10` `ponto/services/cartorio.py:993` `chamados/reconciliador.py:629` `chamados/models.py:354` `chamados/models.py:1743` `chamados/signals.py:114`

### Os 16 vermelhos

| # | Teste | Classificação e cura | [nao verificado]
|---|---|---|
| 1 | `test_R6_fecho_ordinario_com_destino_direto_e_relavra_s2` | **(iii)** A fixture passa pelo escritor real de Pauta e vincula o autor de sistema ao TI, como já fazia o cenário de setembro. Permanecem as asserções de fecho ordinário, segunda lavra e S2. `ponto/tests/test_csf_turno_sem_marcos.py:265` `ponto/tests/test_csf_turno_sem_marcos.py:315` `pautas/services.py:49` |
| 2 | `test_MORDE_irma_viva_sai_com_trilha` | **(i)** `fio_vivo` voltou a chamar C6 com a pergunta quando o ato entra sem par. A asserção da trilha ficou intacta. `chamados/juizes.py:1620` `chamados/tests/test_o261e_f2_fila.py:241` |
| 3 | `test_MORDE_pergunta_viva_trava` | **(i)** A consulta legada do S127 voltou a aceitar o juiz de um argumento. `chamados/juizes.py:1620` `chamados/tests/test_disputa_s127.py:52` |
| 4 | `test_MORDE_todas_resolvidas_nao_trava` | **(i)** A mesma correção deixa o S127 concluir a leitura quando todas estão resolvidas. `chamados/juizes.py:1620` `chamados/tests/test_disputa_s127.py:57` |
| 5 | `test_MORDE_uma_viva_entre_varias_ja_trava` | **(i)** A mesma correção preserva a redução `any` sobre as perguntas recebidas. `chamados/juizes.py:1620` `chamados/tests/test_disputa_s127.py:61` |
| 6 | `test_RED_C7_rele_tranca_apos_cargas` | **(i)** O C7 usa a chamada legada na ausência do par e aplica a projeção temporal quando o recebe. O dublê encaminha o horizonte e o mutante continua retirando a consulta ao C7. `chamados/models.py:2035` `chamados/models.py:2072` `chamados/tests/test_e4b_classe_e_memoria.py:324` `chamados/tests/test_e4b_c4v14_memoria.py:27` `chamados/tests/test_e4b_c4v14_memoria.py:132` |
| 7 | `test_RED_um_subTest_por_sitio` | **(ii)** Registrei as chamadas atuais de S18 e S33–S39 e as linhas internas do núcleo. IDs, originais, total de sítios e lista vazia de exceções foram preservados. `chamados/tests/e4b_c12_sitios.json:140` `chamados/tests/e4b_c12_sitios.json:262` `chamados/tests/e4b_c12_ast.py:18` `chamados/tests/test_e4b_c12_selo.py:22` |
| 8 | `test_RED_base_acusa_cada_sitio_S_pelo_id` | **(ii)** A sobreposição continua acusando cada ID pela base congelada. O registro acompanha o texto das chamadas atuais. `chamados/tests/e4b_c12_verificar.py:141` `chamados/tests/test_e4b_c12_base_sitio_mudou.py:36` |
| 9 | `test_base_nao_acusa_como_escritor_novo_o_arquivo_de_onde_um_sitio_saiu` | **(ii)** O manifesto atualizado conserva os endereços de origem usados na comparação com a base. `chamados/tests/e4b_c12_verificar.py:102` `chamados/tests/test_e4b_c12_base_sitio_mudou.py:44` |
| 10 | `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | **(ii)** O verificador continua localizando cada chamada pela função e pelo segmento exato da árvore corrente. `chamados/tests/e4b_c12_verificar.py:84` `chamados/tests/test_e4b_c12_base_sitio_mudou.py:52` |
| 11 | `test_MORDE_pergunta_que_o_juiz_da_por_MORTA_mantem_o_carimbo` | **(i)** A fixture lavra em abril, no horizonte que já declarava, e confirma que a validação é visível nesse instante. A porta também poupa carimbo posterior ao ato. A igualdade do carimbo foi preservada. `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69` `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:106` `chamados/services/relavra_via.py:241` |
| 12 | `test_MORDE_duas_leituras_do_relogio_na_lavra` | **(ii)** A borda S2 voltou a derivar o dia em `_hoje(_agora)`. A âncora original voltou a exercitar o mutante de uma segunda leitura do relógio. `chamados/veredito_lavrado.py:254` `chamados/tests/test_e1_fila.py:375` |
| 13 | `test_MORDE_sem_a_chamada_o_tripwire_cai` | **(ii)** A âncora agora apaga a chamada completa a `_vivas_entre`, inclusive o par. O teste continua exigindo a perda da guarda. `chamados/models.py:240` `chamados/tests/test_o261e_f1_selo_encerramento.py:64` |
| 14 | `test_humano_so_nos_atos_nomeados` | **(i)** As duas reaberturas automáticas chegam a `reabrir` sem expansão de kwargs capaz de transportar `humano`. O contexto carrega o par. A lista de atos humanos ficou igual. `chamados/models.py:1103` `chamados/services/disputa_emissao.py:1989` `chamados/tests/test_o261_veto_na_porta.py:300` |
| 15 | `test_catraca_so_encolhe` | **(ii)** O censo mediu uma leitura no avulso diante das três registradas. O teto desceu de 42 para 40. As linhas do B1 foram atualizadas e o retrato informativo B2 registra as conversões de dia. `ponto/services/cartorio.py:2156` `ponto/tests/test_cadastro_futuro_c5e.py:379` `ponto/tests/test_cadastro_futuro_c5e.py:599` `core/tests/test_medida_turno_do_par.py:326` `core/tests/test_medida_turno_do_par.py:357` |
| 16 | `test_c7_signal_confirma_recusa_apos_sucesso` | **(i)** O S143 lê o par da escrita síncrona e chega à confirmação de recusas no savepoint existente. As asserções de sucesso e rollback ficaram intactas. `chamados/models.py:312` `chamados/signals.py:114` `chamados/tests/test_e4b_c6_memoria.py:281` `chamados/tests/test_e4b_c6_memoria.py:295` |

### RED → mutante

Os sete casos abaixo passaram em memória na c17 e falharam por asserção tanto com a fonte da c16 quanto com o mutante aplicado em memória. `chamados/tests/test_os6_relogio_memoria.py:29`

| RED | Mutante que faz falhar |
|---|---|
| Fio legado e par | Voltar a enviar `hoje=None, agora=None` ao C6 no caminho legado. `chamados/tests/test_os6_relogio_memoria.py:29` |
| S2 com meio par | Ignorar a validação de presença do par e entrar pela leitura avulsa. A lavra deixa de recusar a entrada inválida. `chamados/tests/test_os6_relogio_memoria.py:46` |
| S2 com carimbo futuro | Inverter o comparador do teto. A escolha passa a aceitar um carimbo posterior ao ato. `chamados/tests/test_os6_relogio_memoria.py:65` |
| C7 com fatos de ambos os lados do teto | Saltar a projeção temporal. O juiz retém a pergunta com resposta futura e perde as duas com resposta anterior e validação ou materialização posterior. `chamados/tests/test_os6_relogio_memoria.py:76` |
| Emissão da conversa | Repor `localdate()` na porta de nascimento. A conversa recebe o dia da máquina. `chamados/tests/test_os6_relogio_memoria.py:105` |
| Reabertura após fecho de admin | Omitir `ate` em `houve_fato_novo`. Um fato posterior passa a autorizar a reabertura. `chamados/tests/test_os6_relogio_memoria.py:119` |
| S143 fora do cartório | Omitir o par do save na chamada ao resolver. O receiver deixa de transmitir o horizonte explícito. `chamados/tests/test_os6_relogio_memoria.py:136` |

Para a pista ORM, os mutantes são reutilizar o instante de entrada em `_agora_r` no F5, repor o filtro corrente em cada seletor do E2 e do gate, e omitir o par na chamada do consumidor ao E2. Os testes cobram, respectivamente, o instante sob a trava, a inclusão da pergunta com validação posterior e o mesmo par usado pelo consumidor. **[nao verificado]** `chamados/tests/test_e4c_f5_4c1_instante_unico.py:249` `ponto/tests/test_csf_turno_sem_marcos.py:295` `ponto/tests/test_csf_turno_sem_marcos.py:466`

### Quem escreve e quem lê

| Campos | Escritor → leitor |
|---|---|
| `hoje`, `agora`, `quando`, `ate` | As bordas do cartório, do vínculo, do cluster e do consumidor fornecem o instante. O contexto síncrono o entrega à fábrica e aos receivers. O E2 fornece `quando` à porta de carimbo, e a reabertura fornece `ate` ao juiz do fato novo. `ponto/services/cartorio.py:2156` `escala/regua_defesa.py:680` `ponto/management/commands/detectar_cluster_espurio.py:65` `chamados/reconciliador.py:1484` `core/relogio_ato.py:10` `chamados/models.py:1400` |
| `status_local`, `resolvido_em`, `via_encerramento`, `urgencia`, `urgencia_original`, `atualizado_em` | `_gravar_estado` e o ritual de urgência escrevem, com `auto_now` em `atualizado_em`. O gate, C6, S143 e a reabertura leem. `chamados/models.py:80` `chamados/models.py:213` `chamados/models.py:649` `chamados/models.py:1400` `chamados/signals.py:101` |
| `data_evento`, `conversa`, `motivo`, `instancia_marco`, `tipo_resposta`, `celula_id`, `chamado_destino_id`, `disputa_id` | Nascimento, reuso e costura escrevem a identidade e os vínculos. C6, o gate, E2 e F6 leem. `chamados/models.py:3138` `chamados/models.py:3171` `chamados/services/fio.py:952` `chamados/services/fio.py:966` `chamados/services/fio.py:1506` `chamados/juizes.py:1509` `chamados/reconciliador.py:748` |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, `ato`, `ato_em`, `resposta_mantem_validacao` | Carimbo, descarimbo, resposta, validação e `DecisaoPergunta.registrar` escrevem. A leitura composta, o C6, o C7/O168 e a face SQL da validação leem. `chamados/models.py:3462` `chamados/models.py:3628` `chamados/services/disputa_emissao.py:1540` `chamados/services/validacao.py:164` `chamados/models.py:3774` `chamados/models.py:4716` `chamados/models.py:4844` `chamados/models.py:2035` |
| `veredito_lavrado`, `julgado_em`, `janela_expira_em` | A S2 escreve. `esta_stale` e a tarefa do dia leem. `chamados/veredito_lavrado.py:254` `chamados/veredito_lavrado.py:213` `chamados/services/tarefa_do_dia.py:440` |
| `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento`, `contexto`, `ultima_em`, `prazo_sla` | A porta de fecho escreve o estado lido por E2, Defesa 1 e S144. A emissão escreve o contexto e o prazo lidos pelo fio e pela régua do SLA. `chamados/models.py:2082` `chamados/signals.py:19` `chamados/signals.py:155` `chamados/services/disputa_emissao.py:486` `chamados/catalogo/motor.py:54` |
| `veredito`, `ata`, `julgada_em`, `impressao`, `regenerada_em`, `editada_em` e datas dos fatos do dia | As portas da célula escrevem lavra, carimbo, regeneração e edição. Batida, ausência e justificativa têm seus próprios escritores. E2, cartório e o juiz do fato novo leem esses dados. `ponto/portas/celula.py:306` `ponto/portas/celula.py:658` `ponto/portas/celula.py:1069` `ponto/portas/celula.py:1218` `ponto/registro_batida.py:118` `ponto/registro_batida.py:287` `ponto/services/ausencia.py:1094` `ponto/services/justificativa.py:207` `ponto/services/cartorio.py:380` `chamados/reconciliador.py:748` |
| `EventoCelula.celula_id`, `colaborador_id`, `data`, `processado_em`, `tentativas`, `erro` | A porta da célula insere o evento. O consumidor lê as pendências, entrega as datas à fábrica e grava o resultado. `ponto/portas/celula.py:981` `chamados/reconciliador.py:1484` `chamados/services/fabrica_da_celula.py:294` `chamados/reconciliador.py:1575` |

### Arquivos tocados e verificação

- **Produção, 17 arquivos.** `core/relogio_ato.py:10` `escala/regua_defesa.py:680` `chamados/juizes.py:1620` `chamados/models.py:213` `chamados/reconciliador.py:629` `chamados/signals.py:19` `chamados/veredito_lavrado.py:254` `chamados/services/disputa_emissao.py:486` `chamados/services/fabrica_da_celula.py:160` `chamados/services/fecho_runtime.py:147` `chamados/services/fio.py:901` `chamados/services/materializacao.py:2333` `chamados/services/relavra_via.py:187` `ponto/management/commands/celula_veredito_velho.py:87` `ponto/management/commands/detectar_cluster_espurio.py:65` `ponto/services/cartorio.py:993` `ponto/services/cluster_espurio.py:176` `ponto/supra_juiz.py:561`
- **Testes e registros.** `chamados/tests/e4b_c12_ast.py:18` `chamados/tests/e4b_c12_sitios.json:140` `chamados/tests/e4c_f5_volta3_mutantes.py:69` `chamados/tests/test_contract_dedup_status.py:146` `chamados/tests/test_e4b_c4v14_memoria.py:27` `chamados/tests/test_e4b_classe_e_memoria.py:72` `chamados/tests/test_e4c_f5_4c1_instante_unico.py:249` `chamados/tests/test_e4c_f5_guarda_reconciliador.py:128` `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69` `chamados/tests/test_o261e_f1_selo_encerramento.py:64` `chamados/tests/test_os6_relogio_memoria.py:29` `core/tests/test_medida_turno_do_par.py:274` `ponto/tests/test_adesao_cartorio_memoria.py:532` `ponto/tests/test_cadastro_futuro_c5e.py:379` `ponto/tests/test_csf_turno_sem_marcos.py:265` `ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:124` `ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:61` `ponto/tests/test_o169_legado_encerrado_por_idade.py:64` `ponto/tests/test_varredura_cluster_evento.py:82`
- **Sem banco.** Passaram 126 testes da bateria de adesão, relógio, alcance e C6, os sete REDs novos em execução dedicada, 16 testes C12, 35 do censo do turno, quatro do C7, 20 do S127 e dos selos de encerramento, 66 de impressão e regressões em memória, três de relógio da S2 e os dois selos da espinha desligada. As execuções parciais usaram corpos reais extraídos por AST e dublês de infraestrutura. `ponto/tests/test_adesao_cartorio_memoria.py:273` `chamados/tests/test_os6_relogio_memoria.py:29` `chamados/tests/test_e4b_c12_selo.py:22` `core/tests/test_medida_turno_do_par.py:560` `chamados/tests/test_e4b_c4v14_memoria.py:132` `chamados/tests/test_disputa_s127.py:33` `ponto/tests/test_e3_nb_impressao_memoria.py:187` `chamados/tests/test_e1_fila.py:344` `chamados/tests/test_e4c_b2b_f0_espinha.py:620`

**[nao verificado]** Suite da pista, SQL real e custo dos seletores, mutantes ORM, os quatro casos ORM do recorte e o efeito sobre os seis do retrato. A guarda interina segue no cartório e os dois selos da B2b desligada passaram. `ponto/tests/test_csf_turno_sem_marcos.py:6` `ponto/services/cartorio.py:1579` `chamados/tests/test_e4c_b2b_f0_espinha.py:620`

## 29/11 20:00 · sessao 7c1dcfde601b · CLASSE-D-NA-FRENTE-DA-E4D · sonda · origem=Code

**29/11/2026, sonda da sombra — `alcance_d = 23` dias-colaborador.** As referências à saída de `sonda.py` contam as linhas do anexo a partir de `universo 1647 fio_morto_alcance 35`.

| Indicador | Hoje | Fonte |
|---|---:|---|
| `alcance_universo` | 1.647 | Saída de `sonda.py:1` |
| `fio_morto_alcance` | 35 | Saída de `sonda.py:1` |
| `alcance_a` | 3 | Saída de `sonda.py:2` |
| `alcance_b` | 0 | Saída de `sonda.py:2` |
| `alcance_c` | 1 | Saída de `sonda.py:2` |
| `alcance_d` | **23** | Saída de `sonda.py:2` |
| `alcance_e` | 8 | Saída de `sonda.py:2` |

### Causa d por empresa e motivo

O motivo registrado é `colab_na_lista_cxr_dia_fora`: o colaborador aparece na lista, o dia está fora dela e está sem pergunta viva. Os 23 dias aparecem no grupo `sem_porta`, com os marcadores `oper` e `semC5`. O detalhe individual vem vazio na saída. O veredito da célula, o produtor e o dono de cada dia são [nao verificado]. Saída de `sonda.py:7–8,11–39` · [vigia_fio.py:521](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/chamados/services/vigia_fio.py:521) · [vigia_fio.py:680](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/chamados/services/vigia_fio.py:680)

| Empresa | Motivo | Dias | Linhas por identificador raspado e data |
|---|---|---:|---|
| `emp2` | `colab_na_lista_cxr_dia_fora` | 22 | `col97` — 01, 03, 05, 07, 09, 11, 13, 15, 17 e 19/11. `col301` — 03 e 10/11. `col327` — 10/11. `col354` — 21/10. `col442` — 27/11. `col558` — 21/11. `col655` — 21/10. `col922` e `col933` — 24/11, um dia cada. `col994` — 22 e 28/11. `col1044` — 22/11. Saída de `sonda.py:7,14–23,26–28,30,32–39` |
| `emp4` | `colab_na_lista_cxr_dia_fora` | 1 | `col39` — 26/11. Saída de `sonda.py:8,11` |

### Comparação com 24/11

- A medida de 24/11 registrou **31** dias em `d`: 7 da `emp1` fora de operação, 2 C5 (`nunca_bateu`), 2 `fato_em_ausencia` e 20 com célula `indefinida` sem pergunta viva. Os **23** de hoje são **8 a menos**. Saída de `sonda.py:2` · [RELATO.md:699](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/RELATO.md:699)
- A projeção C1 para a fotografia de 24/11 era **22**. A leitura de hoje ficou **1 acima** dessa projeção. A correspondência caso a caso entre as duas datas é [nao verificado]. `r.md:3` (anexo) · Saída de `sonda.py:2`

## 29/11 19:56 · sessao 20b7903b2b16 · - · - · origem=Ronald (tmux)

O C12 exige registrar `novo` para S18 e S33–S39 e atualizar sete linhas em `CORPO`. Com apenas o manifesto corrigido em memória, os testes de base por ID passaram e a árvore atual apontou os sete sítios internos deslocados. As identidades, a base congelada, os nove sítios e a lista vazia de exceções devem permanecer. `chamados/tests/e4b_c12_sitios.json:140`, `chamados/tests/e4b_c12_sitios.json:262`, `chamados/tests/e4b_c12_ast.py:18`, `chamados/tests/test_e4b_c12_base_sitio_mudou.py:36`

A catraca de relógio mediu 40 leituras na c16 diante do teto 42. `julgar_celula` caiu de três para uma, e `houve_fato_novo` manteve sua leitura. A catraca B1 mede as mesmas duas conversões de timestamp em outras linhas. O retrato informativo B2 ganhou quatro entradas na c16. Transmiti ao agente principal os endereços e o procedimento para recensear após as mudanças. `ponto/tests/test_cadastro_futuro_c5e.py:379`, `ponto/services/cartorio.py:396`, `ponto/services/cartorio.py:2158`, `core/tests/test_medida_turno_do_par.py:326`, `core/tests/test_medida_turno_do_par.py:574`

O selo de atos humanos acusa os dois `**relogio` em `.reabrir()` por desenho. O fecho automático precisa transmitir o relógio sem uma expansão que permita `humano`. Os testes em memória exigem preservar a chamada sem argumentos no legado. O tripwire e o mutante de segunda leitura em S2 só precisam acompanhar o texto da chamada que apagam ou substituem. `chamados/tests/test_o261_veto_na_porta.py:234`, `chamados/models.py:1090`, `chamados/services/disputa_emissao.py:1980`, `chamados/tests/test_e4b_classe_e_memoria.py:357`, `chamados/tests/test_o261e_f1_selo_encerramento.py:65`, `chamados/tests/test_e1_fila.py:375`

R6 caiu na autorização legítima da Pauta TI. A mesma classe já monta essa autorização em outro cenário. O controle O261 fabrica involuntariamente uma validação posterior ao horizonte fixo de abril. Fixar o instante da lavra da fixture antes desse horizonte permite preservar o controle do carimbo e testar o mesmo juiz no mesmo par. Execução ORM [nao verificado]. `ponto/tests/test_csf_turno_sem_marcos.py:263`, `ponto/tests/test_csf_turno_sem_marcos.py:297`, `pautas/services.py:49`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:36`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69`

## 29/11 19:56 · sessao c82627ba8a23 · - · - · origem=Ronald (tmux)

- A fábrica perde o par ao criar a disputa, gerar perguntas e reatar órfãs. O reuso chega separadamente à costura, ao rechaveamento e à S2. A conversa precisa do dia civil do ato. `chamados/services/fabrica_da_celula.py:160`, `chamados/services/disputa_emissao.py:448`, `chamados/services/disputa_emissao.py:648`, `chamados/models.py:3112`, `chamados/models.py:3268`, `chamados/models.py:3296`, `chamados/models.py:3320`
- A reabertura automática precisa entregar `ate=agora` ao juiz do fato novo. O gate de afastamento precisa receber o dia civil do julgamento. `chamados/models.py:1087`, `chamados/models.py:1417`, `chamados/models.py:1462`, `ponto/services/cartorio.py:396`, `ponto/services/cartorio.py:1429`
- F5 pede leitura própria sob a trava para o `ato_em` da compensação. O mutante reaproveita o instante de entrada do cartório. A fixture de F5 permite avançar o relógio na trava e conferir o instante gravado quando se injeta o par. `chamados/models.py:1716`, `chamados/models.py:1727`, `chamados/tests/test_e4c_f5_4c1_instante_unico.py:172`
- R6 (iii) precisa do autor de sistema vinculado ao TI para que a Pauta real seja escrita. A fixture de setembro já cria esse setor e pode compartilhar o preparo. A execução ORM fica **[nao verificado]**. `ponto/tests/test_csf_turno_sem_marcos.py:263`, `ponto/tests/test_csf_turno_sem_marcos.py:297`, `chamados/services/fecho_runtime.py:140`, `pautas/services.py:49`
- O controle de carimbo legítimo usa uma validação datada depois do horizonte fixo da própria fixture. Lavrar a fixture no instante declarado torna a validação visível ao controle e ao julgamento. `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:87`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:106`, `chamados/juizes.py:1479`
- Reproduzi o vermelho de confirmação do S143 sem banco. O teste passou com um dublê exclusivo do import de relógio do cartório. O receiver pode consultar o contexto leve compartilhado pelo escritor e conservar a chamada legada quando não houver par. `chamados/signals.py:114`, `chamados/tests/test_e4b_c6_memoria.py:274`, `chamados/tests/test_e4b_c6_memoria.py:295`

## 29/11 19:55 · sessao a0a9260d8e8e · - · - · origem=Ronald (tmux)

- O C7 e o O168 precisam julgar respostas no horizonte do ato. Em memória, a c16 reteve apenas a pergunta com resposta futura. Aplicar a projeção existente reteve as duas perguntas com resposta já disponível e validação ou materialização futura. `chamados/models.py:2039`, `chamados/juizes.py:1479`, `ponto/supra_juiz.py:573`
- E2 e gate precisam aplicar o horizonte desde a seleção. O E2 filtra carimbos nulos e o gate exclui validações atuais antes de consultar C6. A face SQL já existente pode incorporar o corte de `ato_em`, preservando a âncora e a leitura sob trava. `chamados/reconciliador.py:678`, `chamados/reconciliador.py:749`, `chamados/models.py:349`, `chamados/models.py:3737`
- A chamada sem relógio de `fio_vivo` precisa manter a assinatura legada de `pergunta_viva(p)`. Isso cobre os três testes S127 e o controle de trilha da irmã O261E F2. `chamados/juizes.py:1622`, `chamados/tests/test_disputa_s127.py:36`, `chamados/tests/test_o261e_f2_fila.py:248`
- O teste de O261 mistura a lavra de abril com validação datada pela máquina. A porta aceita `agora=AGORA`, o que alinha a fixture à asserção sobre uma validação já ocorrida. `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:35`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:69`, `chamados/tests/test_o261_julgamento_desfaz_carimbo.py:115`, `escala/models.py:1832`
- Reproduzi a falha C7 sem banco. O receiver importa `agora_deste_julgamento` de um módulo dublado que só expõe `colaborador_deste_julgamento`. A exceção cai no tratamento existente antes da coleta. `chamados/tests/test_e4b_c6_memoria.py:274`, `chamados/tests/test_e4b_c6_memoria.py:304`, `chamados/tests/test_e4b_classe_e_memoria.py:336`, `chamados/signals.py:118`
- Execução ORM, SQL gerado e efeitos em produção **[nao verificado]**.

## 29/11 19:41 · sessao 02d1daa3ddce · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA a c16.** O caminho direto ganhou o par do cartório, mas ainda há decisões e uma relavra S2 que usam a hora da máquina dentro do ato. A cópia também falha em duas checagens da catraca do dia do turno e em três casos do S127. Execução ORM, resultado da pista, efeitos nos seis do retrato e efeitos em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1426`, `app/chamados/models.py:3320`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`, `app/chamados/tests/test_disputa_s127.py:52`

### (a) BLOQUEIA — o relógio ainda escapa da borda

- **Cura direta confirmada.** Candidato e impressão passam `hoje` e `agora` ao C6. O E2 síncrono passa o par à seleção e `quando=agora` à porta do carimbo. O fecho passa o par ao gate, a `resolvido_em` e à relavra S2. O avulso deriva o dia civil do instante recebido e usa esse mesmo instante para comparar o fim do turno. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1069`, `app/ponto/services/cartorio.py:1480`, `app/chamados/reconciliador.py:699`, `app/chamados/reconciliador.py:708`, `app/chamados/models.py:256`, `app/chamados/models.py:325`, `app/chamados/models.py:710`, `app/ponto/services/cartorio.py:2157`, `app/ponto/services/cartorio.py:2186`
- **Ainda dentro do ato.** A fábrica recebe o par e o usa para desfazer carimbo, mas o perde ao abrir e gerar perguntas. No reuso, a costura chama C6 sem o par e a S2 lê `timezone.now()` em `julgado_em`. Na reabertura de chamado encerrado por admin, a guarda chama `houve_fato_novo` sem teto e este lê `now()`. Na emissão de furo, o gate de afastamento recebe o dia da máquina via `datetime.date.today()`. `app/ponto/services/cartorio.py:1116`, `app/chamados/services/fabrica_da_celula.py:170`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/fio.py:941`, `app/chamados/models.py:3296`, `app/chamados/models.py:3320`, `app/chamados/veredito_lavrado.py:272`, `app/chamados/models.py:1417`, `app/ponto/services/cartorio.py:396`, `app/ponto/services/cartorio.py:1429`, `app/ponto/services/afastado_avisa.py:39`, `app/ponto/turnos.py:2811`
- **O horizonte chega só a parte da decisão.** C6 retira resposta, validação e materialização futuras. O pré-filtro do E2 exige colunas nulas e o gate carrega as ancoradas pela validação atual da sequência, antes de C6. C7 e O168 também consultam `sem_veredito_entre` com a leitura atual. Em memória, uma resposta um minuto posterior ao ato apareceu como pendência desse juiz e foi retirada pela projeção do C6. `app/chamados/juizes.py:1479`, `app/chamados/reconciliador.py:678`, `app/chamados/reconciliador.py:756`, `app/chamados/models.py:364`, `app/chamados/models.py:2039`, `app/chamados/models.py:2051`, `app/ponto/supra_juiz.py:573`

### (b) BLOQUEIA — o par pode se separar

- O contrato das bordas principais é `agora` como instante com fuso, `hoje` como seu dia civil local, e `CelulaDia.data` como dia do turno julgado. O fuso configurado é `America/Sao_Paulo`. No julgamento com teto, `_hoje_j = hoje + 1` é uma data sintética passada ao classificador, enquanto o C6 recebe o dia civil. `app/config/settings/base.py:94`, `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:2159`, `app/ponto/services/cartorio.py:1480`, `app/ponto/services/cartorio.py:1520`, `app/ponto/services/cartorio.py:1439`
- `rejulgar_furos_do_vinculo` e `celula_veredito_velho` ainda montam o par com duas leituras. Uma virada de meia-noite entre elas produz um par incoerente que `julgar_colab` aceita. `_vivas_entre`, E2 e S2 descartam `hoje` quando `agora` falta. Em `carimbar`, omitir `quando` busca a hora da máquina, e omitir `hoje` deixa C6 e S2 sem o instante mesmo quando `quando` foi fornecido. O `--apply` do cluster é um chamador concreto que passa só o dia e chega ao fecho sem o par. `app/escala/regua_defesa.py:688`, `app/escala/regua_defesa.py:695`, `app/ponto/management/commands/celula_veredito_velho.py:87`, `app/ponto/services/cartorio.py:1044`, `app/chamados/models.py:373`, `app/chamados/models.py:3468`, `app/chamados/reconciliador.py:699`, `app/chamados/veredito_lavrado.py:261`, `app/ponto/management/commands/detectar_cluster_espurio.py:81`, `app/chamados/services/fecho_runtime.py:160`
- Defesa 1, S143 e S144 buscam o instante no contexto do cartório. Fora desse contexto, mesmo um `reconciliar` ou `fechar` com instante explícito pode gravar com um relógio e disparar receivers que usam outro. O consumidor também captura um instante para `processado_em` e chama E2 sem entregá-lo. `app/ponto/services/cartorio.py:101`, `app/chamados/signals.py:43`, `app/chamados/signals.py:119`, `app/chamados/signals.py:171`, `app/chamados/models.py:2198`, `app/chamados/reconciliador.py:1496`, `app/chamados/reconciliador.py:1524`, `app/chamados/reconciliador.py:1565`

### (c) BLOQUEIA — mordida em memória confirmada, regressão no S127

| RED | Resultado |
|---|---|
| **Relógio avulso, impressão e S2** | Os 21 testes do módulo passaram. Os mutantes em memória falharam nas asserções ao restaurar `localdate()` ou `now()` no avulso, omitir o par da impressão ou do juiz S2 e restaurar `now()` em `julgado_em`. R2, R4 e R5 também morderam com a composição retirada, os vetos alterados, o par omitido, o dia da célula retirado e o CSF reaproveitado na releitura. `app/ponto/tests/test_adesao_cartorio_memoria.py:217`, `app/ponto/tests/test_adesao_cartorio_memoria.py:223`, `app/ponto/tests/test_adesao_cartorio_memoria.py:270`, `app/ponto/tests/test_adesao_cartorio_memoria.py:273`, `app/ponto/tests/test_adesao_cartorio_memoria.py:296`, `app/ponto/tests/test_adesao_cartorio_memoria.py:300`, `app/ponto/tests/test_adesao_cartorio_memoria.py:341`, `app/ponto/tests/test_adesao_cartorio_memoria.py:602` |
| **Relógio do ato ORM** | Exige o par nas chamadas observadas e igualdade dos três carimbos com o instante do ato. A fixture usa pergunta sem carimbos futuros, então deixa escapar a diferença de horizonte nos filtros do E2 e do gate. No teste de impressão com materialização futura, o E2 é dublado. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:89`, `app/ponto/tests/test_csf_turno_sem_marcos.py:236`, `app/ponto/tests/test_adesao_cartorio_memoria.py:413`, `app/ponto/tests/test_adesao_cartorio_memoria.py:534` |
| **R1/R3** | Agora exige segunda lavra, impressão nova, foto integral da pergunta legada até o consumo e processamento de cada ID novo. Depois do consumo, exige `celula_absolveu` nessa pergunta e preserva a foto dos registros próprios de setembro, do TXT e do retrato. São dois atos avulsos, portanto a prova contra memória **entre passadas do mesmo ato** está no R2 em memória. O teste congela a máquina em `agora2` durante o consumo, o que deixa passar a omissão do instante do consumidor ao E2. Execução e mordida ORM **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:362`, `app/ponto/tests/test_csf_turno_sem_marcos.py:411`, `app/ponto/tests/test_csf_turno_sem_marcos.py:419`, `app/ponto/tests/test_csf_turno_sem_marcos.py:430`, `app/ponto/tests/test_csf_turno_sem_marcos.py:444`, `app/ponto/tests/test_adesao_cartorio_memoria.py:602` |
| **R6** | A fixture nova tem uma única pergunta com destino direto. Exige fecho ordinário, E2 síncrono ausente, segunda lavra em `concorde` e S2 no instante do ato. Exige expressamente mudar `julgado_em` na pergunta cujo dia gravado é setembro. Execução e mordida dos mutantes de fecho e S2 **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:263`, `app/ponto/tests/test_csf_turno_sem_marcos.py:279`, `app/ponto/tests/test_csf_turno_sem_marcos.py:289` |

Os REDs mantêm as asserções sobre os efeitos centrais. A regressão reproduzida está no S127 existente. `fio_vivo` passou a enviar kwargs também no caminho legado, e o dublê de C6 aceita só a pergunta. Com os corpos reais extraídos por AST, os três casos com perguntas deram `TypeError` por `hoje`. A tentativa local do módulo ORM parou no import de `django.contrib`. `app/chamados/juizes.py:1622`, `app/chamados/juizes.py:2588`, `app/chamados/tests/test_disputa_s127.py:36`, `app/chamados/tests/test_disputa_s127.py:52`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`

### (d) BLOQUEIA — catraca vermelha e mudança no contrato F5

- **Regressão confirmada.** A catraca B1 registra `[1278, 1448]`, mas encontra `[1279, 1449]`. A checagem do retrato B2 também falha, com quatro ocorrências novas na lista informativa. Os totais e a composição passaram. `app/core/tests/test_medida_turno_do_par.py:326`, `app/core/tests/test_medida_turno_do_par.py:552`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`, `app/ponto/services/cartorio.py:1279`, `app/ponto/services/cartorio.py:1449`, `app/ponto/services/cartorio.py:2159`, `app/ponto/management/commands/processar_cartorio.py:39`, `app/chamados/services/disputa_emissao.py:2041`, `app/chamados/services/materializacao.py:2361`
- **F5.** A ressuscitação passa a usar o instante de entrada do cartório como base de `ato_em`. O contrato documentado exige ler essa base sob a trava de escrita. O máximo com o último ato da pergunta continua na porta e preserva a ordem da sequência. `app/ponto/services/cartorio.py:1801`, `app/chamados/models.py:1716`, `app/chamados/models.py:1727`, `app/chamados/models.py:4463`, `app/chamados/models.py:4741`
- **C14 e c15 (a), (b), (e), (f).** A memória de CSF da c14 saiu. B5.3b e O222 voltam ao corpo com nova leitura de adesão e chamados, sem compor CSF, e as filas são limpas no `finally`. A guarda larga continua incluindo todas as perguntas da célula, os dias do F6 e o próprio dia da célula. Seguem em **FILA** a proteção geral no escritor e a sobra de `cods` no ramo sem adesão, onde a última passada grava protestos vazios e a fábrica ainda lê o mapa da primeira. A espinha desligada passou nos dois selos AST. `app/ponto/services/cartorio.py:1092`, `app/ponto/services/cartorio.py:1105`, `app/ponto/services/cartorio.py:1150`, `app/ponto/services/cartorio.py:1171`, `app/ponto/services/cartorio.py:1247`, `app/ponto/services/cartorio.py:1367`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/cartorio.py:1574`, `app/ponto/tests/test_adesao_cartorio_memoria.py:601`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`

### (e) FILA — escritores, leitores e limites da guarda

**Zero `except` novos** no diff fornecido. Continuam os `except` do E2, dos receivers e da S2. A composição seleciona candidatos com as autoridades existentes e chama o mesmo `classificar_dia` de novo. As escritas passam pelas portas existentes. A pré-carga tem dois fallbacks de consulta, anotação ausente no avulso e mapa `chamados=None` no corpo. Os fallbacks de relógio que perdem o par estão em (b). `diff.patch:1`, `app/chamados/reconciliador.py:709`, `app/chamados/reconciliador.py:731`, `app/chamados/signals.py:123`, `app/chamados/veredito_lavrado.py:267`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:1397`, `app/ponto/services/cartorio.py:1565`, `app/ponto/services/cartorio.py:1582`

| Campos | Quem escreve → quem lê |
|---|---|
| `Batida.colaborador_id`, `tipo`, `timestamp`, `retratada_em`; primeira batida e adesão | Registro, retratação e restauração → `batidas_apuraveis` e `primeira_batida` → grade, impressão e suprajuiz. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:287`, `app/ponto/registro_batida.py:305`, `app/ponto/turnos.py:2960`, `app/ponto/services/adesao.py:30`, `app/ponto/services/cartorio.py:1247`, `app/ponto/services/cartorio.py:1438` |
| Célula `pk`, colaborador, `data`, `dna`, `trabalha`, vínculo gerador; colaborador `empresa`, `situacao`, `data_demissao`, `isento_ponto`; corte e cobertura | Cadastro, geração/edição da célula e porta da ausência → cartório, juízes de cobertura e vínculo, janela/K6. `app/colaboradores/services/colaborador.py:126`, `app/colaboradores/services/estrutura.py:18`, `app/colaboradores/views.py:563`, `app/ponto/portas/celula.py:306`, `app/ponto/portas/celula.py:658`, `app/ponto/services/ausencia.py:262`, `app/ponto/services/cartorio.py:1217`, `app/ponto/services/cartorio.py:1447`, `app/chamados/services/vigia_fio.py:849` |
| Chamado `pk`, `celula_id`, `modulo_origem`, `subcategoria`, `contexto_json`, `prazo_sla`, `status_local`, `resolvido_em`, `via_encerramento`, `urgencia`, `urgencia_original`, `atualizado_em`; `_tem_chamado_vivo_de_batida` | Emissores, portas de nascimento e de campo, `_gravar_estado` e ritual de urgência → impressão, premissa, gate e S143. `atualizado_em` vem do `auto_now`. O `Exists` do avulso produz a anotação que governa a pré-carga. `app/ponto/management/commands/processar_alertas_avancados.py:121`, `app/ponto/management/commands/detectar_ausencias.py:544`, `app/chamados/models.py:80`, `app/chamados/models.py:240`, `app/chamados/models.py:481`, `app/chamados/models.py:595`, `app/chamados/signals.py:99`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:2175` |
| Pergunta `pk`, `disputa_id`, `celula_id`, `chamado_destino_id`, `motivo`, `instancia_marco`, `conversa`, `tipo_resposta`, `data_evento` | Nascimento, reuso, costura e porta do dia do fato → candidato, F6, C6, gate e E2. `data_evento` guarda dia do turno no fato e dia civil na conversa. F6 discrimina os dois. O gate e o cálculo da janela S2 ainda leem a data crua, na fila já registrada. `app/chamados/models.py:3087`, `app/chamados/models.py:3105`, `app/chamados/models.py:3296`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1086`, `app/chamados/services/fio.py:1520`, `app/chamados/services/fio.py:1738`, `app/chamados/models.py:384`, `app/chamados/veredito_lavrado.py:273` |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, decisões e `ato_em`; `veredito_lavrado`, `julgado_em`, `janela_expira_em`; disputa `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento` | Carimbo, descarimbo, validação, ressuscitação e `DecisaoPergunta.registrar` → C6, O168, E2 e S143. S2 → `esta_stale` e tarefa do dia. Fecho e reabertura da disputa → E2, Defesa 1 e S144. `app/chamados/models.py:3427`, `app/chamados/models.py:3532`, `app/chamados/models.py:3602`, `app/chamados/services/validacao.py:164`, `app/chamados/models.py:1733`, `app/chamados/juizes.py:1502`, `app/chamados/veredito_lavrado.py:213`, `app/chamados/veredito_lavrado.py:271`, `app/chamados/services/tarefa_do_dia.py:440`, `app/chamados/models.py:2198`, `app/chamados/models.py:2432`, `app/chamados/signals.py:171` |
| `cods`, `ata`, `veredito`, `veredito_via`, `veredito_em`, `protestos`, `status_dia`, `impressao`, `julgada_em`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Suprajuiz e cartório → portas da célula → comparação da impressão, C6/E2 e retenção da folha. `o_que_segura` publica a retenção derivada. `app/ponto/supra_juiz.py:480`, `app/ponto/services/cartorio.py:1489`, `app/ponto/services/cartorio.py:1585`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/chamados/reconciliador.py:756`, `app/folha/export.py:1409`, `app/folha/fora_da_folha.py:302` |
| Relógio, memo K6, filas e contadores; eventos, trilha, TXT e retrato | Bordas/contexto → julgadores e carimbos. Corpo e vigia → memo, filas, `cods` e `csf_competencia_protegida`, que o orquestrador e o comando leem. A porta da célula insere `EventoCelula`; o consumidor lê pendentes e grava `processado_em`, `tentativas` ou `erro`. `evento` escreve a trilha, `ExportacaoDominio` escreve o TXT lido por K6 e o comando do retrato escreve `linhas`/`lavrado_em` lidos na foto do RED. `app/ponto/services/cartorio.py:1056`, `app/ponto/services/cartorio.py:1578`, `app/chamados/services/vigia_fio.py:853`, `app/ponto/management/commands/processar_cartorio.py:66`, `app/ponto/portas/celula.py:991`, `app/chamados/reconciliador.py:1557`, `app/core/observ.py:153`, `app/folha/models.py:174`, `app/folha/export.py:661`, `app/folha/management/commands/lavrar_retrato_folha.py:77` |

Por célula que chega à guarda, há uma consulta de perguntas, uma releitura dos dias gravados e até uma chamada K6 por competência distinta alcançada no corpo. O contador agrega entrega e dia indecidível, inclusive em dry-run. O E2 síncrono consulta o colaborador inteiro, enquanto a guarda de composição consulta a célula candidata. O fecho ordinário ainda alcança S2 por destino direto e o consumidor ainda pode carimbar o legado depois da segunda lavra. A impressão igual também pode pular a célula antes de consultar a composição e K6. Alcance dessas condições no estoque e custo em produção **[nao verificado]**. `app/ponto/services/cartorio.py:1443`, `app/ponto/services/cartorio.py:1500`, `app/ponto/services/cartorio.py:1574`, `app/chamados/services/fio.py:1479`, `app/chamados/services/fio.py:1514`, `app/chamados/reconciliador.py:756`, `app/chamados/models.py:315`, `app/chamados/reconciliador.py:1524`

### (f) SEM ACHADO — B2b

Os dois selos AST confirmaram **zero referências de produção ao coletor**, `RETIDA` e `reter_se_vetada` nas duas portas previstas, três leitores do F6 e seis chamadores de `registrar_retencao`, todos sem `alvo`. O cartório é o terceiro leitor de F6 pelo item 4 do aval 1630. A proteção geral no escritor segue na **FILA E4C-F1-B2b**. `leis_do_fim_da_tarde_2911_1630.txt:1`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:645`, `app/chamados/services/fio.py:1602`, `app/ponto/services/cartorio.py:1574`, `app/ponto/tests/test_adesao_cartorio_memoria.py:644`

## 29/11 19:39 · sessao e5c7d07225f7 · - · - · origem=Ronald (tmux)

**(a) BLOQUEIA.** A c16 passa o par para o candidato, a impressão, o E2 síncrono, o gate, `resolvido_em` e a S2 da transição. O avulso deriva o dia e compara o fim do turno pelo instante recebido. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1480`, `app/ponto/services/cartorio.py:1069`, `app/chamados/models.py:673`, `app/chamados/models.py:710`, `app/chamados/models.py:256`, `app/chamados/models.py:325`, `app/ponto/services/cartorio.py:2157`, `app/ponto/services/cartorio.py:2186`.

- Na fábrica do próprio julgamento, o par se perde ao abrir e gerar perguntas. O reuso com troca de vínculo chama a costura e a S2 sem o par, e a S2 lê `now()`. O agregado também usa a hora da máquina em `ultima_em` e no SLA. `app/ponto/services/cartorio.py:1116`, `app/chamados/services/fabrica_da_celula.py:171`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:453`, `app/chamados/models.py:3296`, `app/chamados/models.py:3320`, `app/chamados/veredito_lavrado.py:272`, `app/chamados/services/disputa_emissao.py:567`, `app/chamados/services/disputa_emissao.py:595`.
- O veto de emissão por afastamento lê `datetime.date.today()` no meio do julgamento. O consumidor de eventos captura seu próprio instante, chama E2 sem ele e o usa no carimbo de processamento. O RED congela a mesma hora para as duas leituras. `app/ponto/services/cartorio.py:1426`, `app/ponto/services/cartorio.py:1890`, `app/ponto/services/afastado_avisa.py:39`, `app/ponto/turnos.py:2811`, `app/chamados/reconciliador.py:1496`, `app/chamados/reconciliador.py:1524`, `app/chamados/reconciliador.py:1558`, `app/ponto/tests/test_csf_turno_sem_marcos.py:431`.
- C7 e O168 ainda usam `sem_veredito_entre` com a leitura composta atual. Em memória, uma resposta um minuto posterior entrou nessa guarda e saiu da projeção temporal do C6 para o mesmo instante. `app/chamados/models.py:2039`, `app/chamados/models.py:2051`, `app/chamados/models.py:2121`, `app/ponto/supra_juiz.py:573`, `app/chamados/juizes.py:1487`.

**(b) BLOQUEIA.** As bordas corrigidas usam dia civil local e instante com fuso, configurado em São Paulo. O dia do fato permanece dia do turno e o teto usa `hoje + 1` como data sintética do suprajuiz. `app/config/settings/base.py:94`, `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:2159`, `app/chamados/juizes.py:339`, `app/ponto/services/cartorio.py:1520`, `app/ponto/services/cartorio.py:1439`.

- Dois chamadores de produção montam o par em leituras separadas, que podem atravessar a meia-noite. O cron de cluster fornece só o dia. O `partial` não recebe nenhum membro do par sem `agora`. Confirmei em memória que `lavrar(hoje=dia)` descarta o dia no juiz e usa hora e data da máquina no carimbo e na janela. `app/ponto/management/commands/celula_veredito_velho.py:87`, `app/ponto/management/commands/celula_veredito_velho.py:172`, `app/escala/regua_defesa.py:688`, `app/escala/regua_defesa.py:695`, `app/ponto/management/commands/detectar_cluster_espurio.py:70`, `app/ponto/management/commands/detectar_cluster_espurio.py:81`, `app/chamados/services/fecho_runtime.py:159`, `app/chamados/veredito_lavrado.py:261`.
- `carimbar` chama a máquina sem `quando` e descarta `quando` no C6/S2 se faltar `hoje`. Receivers carregam só o instante da thread do cartório, inclusive quando `reconciliar` ou `fechar` recebeu um par explícito fora dela. `app/chamados/models.py:3468`, `app/chamados/models.py:3506`, `app/chamados/models.py:3525`, `app/chamados/signals.py:42`, `app/chamados/signals.py:118`, `app/chamados/signals.py:170`, `app/ponto/services/cartorio.py:101`.

**(d) BLOQUEIA.** Executei o censo AST local em leitura com `python3 -B` e um dublê de `django.test.SimpleTestCase`. Totais e composição passaram. A catraca de endereços falhou com `[1278, 1448]` no registro e `[1279, 1449]` no código. O teste de publicações também falhou. `B2_menos_B1` ganhou quatro sítios, sem retiradas. `app/core/tests/test_medida_turno_do_par.py:326`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`, `app/ponto/services/cartorio.py:1279`, `app/ponto/services/cartorio.py:1449`, `app/chamados/services/disputa_emissao.py:2041`, `app/chamados/services/materializacao.py:2361`, `app/ponto/management/commands/processar_cartorio.py:39`, `app/ponto/services/cartorio.py:2159`.

A impressão é comparada antes da composição e da guarda K6. Se a impressão legada continuar igual, o lote padrão pula uma célula com CSF. O mesmo vale se mudar apenas K6 durante a invalidação de um TXT. O ORM novo força o julgamento, e a memória semeia uma impressão diferente. O alcance em produção é **[nao verificado]**. `app/ponto/services/cartorio.py:165`, `app/ponto/services/cartorio.py:504`, `app/ponto/services/cartorio.py:1489`, `app/ponto/services/cartorio.py:1504`, `app/ponto/services/cartorio.py:1561`, `app/ponto/management/commands/processar_cartorio.py:65`, `app/ponto/tests/test_csf_turno_sem_marcos.py:119`, `app/ponto/tests/test_adesao_cartorio_memoria.py:390`.

## 29/11 19:38 · sessao a03121cce769 · - · - · origem=Ronald (tmux)

**(d) FILA.** A memória da c14 e a escrita paralela saíram. B5.3b e O222 reabrem o corpo com nova leitura de adesão e chamados, sem composição de CSF. As filas saem no `finally`. A exceção herdada é o ramo sem adesão, que grava protestos vazios e conserva `cods` da primeira passada, embora a fábrica leia esse mapa e o contrato diga que a última passada vence. O teste afirma a divergência. `app/ponto/services/cartorio.py:1041`, `app/ponto/services/cartorio.py:1092`, `app/ponto/services/cartorio.py:1105`, `app/ponto/services/cartorio.py:1150`, `app/ponto/services/cartorio.py:1171`, `app/ponto/services/cartorio.py:1247`, `app/ponto/services/cartorio.py:1367`, `app/ponto/services/cartorio.py:1396`, `app/ponto/tests/test_adesao_cartorio_memoria.py:550`.

**(d) FILA.** A guarda larga consulta todas as perguntas ligadas à célula, reúne os dias pelo F6, acrescenta o dia da célula e pergunta ao veto K6. A guarda protege a composição. O gate ordinário ignora a pergunta de competência entregue e o fecho pode relavrar S2 com destino direto. Depois da segunda lavra, o consumidor pode carimbar o legado ligado à célula de novembro. Os testes especificam esses alcances. Execução ORM e efeitos em produção [nao verificado]. `app/ponto/services/cartorio.py:1574`, `app/chamados/services/fio.py:1471`, `app/chamados/services/fio.py:1502`, `app/chamados/models.py:315`, `app/chamados/models.py:384`, `app/chamados/reconciliador.py:1524`, `app/ponto/tests/test_csf_turno_sem_marcos.py:263`, `app/ponto/tests/test_csf_turno_sem_marcos.py:428`.

**(d) BLOQUEIA quanto ao contrato preexistente F5.** A base do `ato_em` da ressuscitação tinha borda de escrita sob trava. Agora o cartório fornece seu instante de entrada como base, inclusive quando anterior à aquisição da trava. O máximo com o último ato ainda preserva a ordem da sequência. `app/ponto/services/cartorio.py:1801`, `app/chamados/models.py:1716`, `app/chamados/models.py:1727`, `app/chamados/models.py:1733`, `app/chamados/models.py:4741`.

**(f) SEM ACHADO.** Executei os dois selos AST reais com `unittest.TestCase` e `python3 -B`, sem ORM. Confirmam zero referências produtivas ao coletor, duas portas do sentinela/julgador, três leitores de F6 e seis chamadores de `registrar_retencao` sem `alvo`. A chamada nova do cartório só lê F6 e K6. Os quatro abridores de cerca continuam nos atos existentes. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:645`, `app/ponto/services/cartorio.py:1574`, `app/chamados/reconciliador.py:592`, `app/chamados/reconciliador.py:1820`, `app/chamados/services/disputa_emissao.py:2017`, `app/chamados/services/becos.py:67`.

## 29/11 19:35 · sessao 1ea92f9ee91c · PISTA3-NA-ESTEIRA · leitura · origem=Code

## PISTA3-NA-ESTEIRA | dossiê de leitura

**O pouso inteiro precisa entrar na seleção da pista3 e só retornar verde de pouso depois de certificado. O pre-push precisa enviar o `PUSH_SHA` à mesma rota para rodar o arsenal CI, com a execução local disponível pela trava.** O ponto de integração é a rota em `suite.sh`. A prova de pouso já tem um juiz em `pista_certifica.sh`, que recebe o SHA esperado, o log e o recibo bruto do job. (`bin/suite.sh:441–508`, `bin/pista_certifica.sh:13–29`, `bin/pre-push.sh:27–42`, `bin/pre-push.sh:159–199`)

### 1. Mapa e mudanças

| Sítio | Comportamento da cópia e mudança necessária |
|---|---|
| **Entrada do pouso** | `_GUARDA_MOTIVO` já aceita `pouso <OBRA>` e `pre-opus <OBRA>`. `_suite_inteira` olha a seleção efetiva, inclusive um `--only` que cubra os módulos. O `if` da rota só admite recorte ou inteira `pre-opus`. A **inteira de pouso** passa direto ao executor VM, sem `ROTA VM:`. O `case pouso*` imprime essa linha no **recorte com motivo de pouso**. A mudança é incluir a inteira de pouso com `--dir` na admissão e encaminhá-la a `_rota_pista`, preservando a guarda de motivo. (`bin/suite.sh:273–308`, `bin/suite.sh:501–525`) |
| **SHA e camadas** | Na VM, o SHA só é carimbado para uma raiz Git limpa. A medida é repetida sob a trava. O Docker roda pelo ID inspecionado e registra o digest das camadas desse mesmo ID. A rota atual da pista3 pode publicar uma foto sintética do `app/` sujo e confere o SHA no cabeçalho do recibo. Para pouso, exigir o commit exato e conferir o `AMBIENTE sha=` do log e as camadas contra a VM, pelo certificador. (`bin/suite.sh:109–149`, `bin/suite.sh:418–454`, `bin/suite.sh:459–479`, `bin/suite.sh:548–570`, `bin/pista_certifica.sh:41–60`) |
| **Inteira certificada** | A rota atual valida id, SHA, rc, `oom=0` e `Ran`/`OK` no log. O certificador também exige o mesmo `AMBIENTE job=`, todas as `LABELS` uma vez, sem seleção extra, e `Ran = Found − QUARENTENA-PODADO`. Ele recebe arquivos e independe do host. A integração precisa passar o log e o `espera` brutos, antes do prefixo `RECIBO PISTA:`. O `--only` do pedido SSH e o argv do Django são pontos distintos. O juiz lê o argv efetivo no log. Postgres, settings e `--parallel` ficam fora dos critérios do certificador. (`bin/suite.sh:441–499`, `bin/pista_certifica.sh:9–29`, `bin/pista_certifica.sh:51–100`, `app/core/tests/test_ambiente_do_run.py:43–56`) |
| **Staticfiles** | A VM consulta `arvore_do_push.sh --montagem`. Se o `app/staticfiles` da raiz da porta existe e está vazio, recusa. Se existe e tem arquivos, monta `:ro`. O `git archive` e a foto Git não fornecem a saída de `collectstatic`. A rota cliente da pista3 não confere o manifest nem a montagem remota. O BACKLOG registra staticfiles pelo manifest como pendência. Implementação e paridade no runner remoto **[nao verificado]**. (`bin/arvore_do_push.sh:28–56`, `bin/arvore_do_push.sh:94–118`, `bin/suite.sh:371–374`, `bin/suite.sh:418–446`, `app/docs/BACKLOG.md:2223`) |
| **Pre-push** | O hook lê o stdin do Git, resolve o `PUSH_SHA` e extrai o `app/` daquele commit por `git archive`. Chama Docker diretamente. Há `/tmp/regua.lock` com espera de 30 min ou trava herdada, e `trava_teste.sh` por execução local. O arsenal usa `config.settings.ci`, `LABELS` e paralelo 4. O control-plane roda `tenants` com `config.settings.teste_motor`, inclusive quando o arsenal é pulado. Para mover a **inteira**, reutilizar a rota por SHA explícito. Passar o archive atual como `--dir` cairia na VM por falta de raiz Git comum. Os portões de host e o control-plane têm suas próprias chamadas. Capacidade da pista3 para `teste_motor` **[nao verificado]**. (`bin/pre-push.sh:5–42`, `bin/pre-push.sh:76–90`, `bin/pre-push.sh:122–200`, `bin/suite.sh:355–368`, `app/config/settings/teste_motor.py:1–13`) |
| **Régua e árvore carimbada** | `regua.sh` escreve as `LABELS` e `.regua_stamp`, roda selos de host e executa a suite local na árvore viva pela trava. O pre-push só pula o arsenal com `REGUA_STATUS=OK`, `REGUA_FP` e `REGUA_ARVORE` iguais aos da árvore viva, mais `--igual "$PUSH_SHA"`. Essa última comparação cobre `.py` e `.html` de `app/`. Se o atalho for usado como prova do commit enviado, o vínculo de árvore completa precisa ser comparado com o próprio `PUSH_SHA`. O recibo da pista não alimenta o carimbo atual. (`bin/regua.sh:15–23`, `bin/regua.sh:97–103`, `bin/regua.sh:134–169`, `bin/regua.sh:180–203`, `bin/pre-push.sh:43–74`, `bin/arvore_do_push.sh:85–91`) |

### 2. Censo de escritores e leitores

- **Rota executável.** `suite.sh` escreve `ROTA VM:` em `_rota_vm` e lê a própria decisão por `_RP_VM`. Escreve `ROTA PISTA:` no aceite e no fim, e `RECIBO PISTA:` ao exibir a resposta de `espera`. O leitor do recibo **bruto** na rota é `_rota_pista`. O outro leitor do formato bruto é `pista_certifica.sh`, chamado à parte. `volta_intermediaria.sh` registra o stdout e decide pelo rc. (`bin/suite.sh:344–347`, `bin/suite.sh:446–508`, `bin/pista_certifica.sh:22–29`, `bin/pista_certifica.sh:51–60`, `bin/volta_intermediaria.sh:32–51`)
- **Deploy, commit e hooks.** `deploy.sh` tem portões de auth e sombra, prova de publicação e carimbo próprio. `commit_msg.sh` julga a árvore do índice com B3 e LEI-AKITA. Nessas portas, o código não consulta `ROTA PISTA:` nem `RECIBO PISTA:`. `bin/hooks.sh` instala o wrapper que delega para `bin/pre-push.sh`. A cópia em `app/core/hooks/pre-push.sh` tem execução local própria. Qual hook está instalado no ambiente real **[nao verificado]**. (`bin/deploy.sh:120–167`, `bin/deploy.sh:426–448`, `bin/commit_msg.sh:19–45`, `bin/hooks.sh:57–72`, `app/core/hooks/pre-push.sh:54–89`)
- **Disjuntor.** A regra de espera reconhece `ssh pista espera`, com exceção para coleta redirecionada a arquivo. O polling reconhece `ssh pista estado`. Ambos casam `pista` literalmente. É um leitor do comando, sem leitura do texto do recibo. O RELATO registra essa lacuna no dossiê antigo do pool. (`bin/disjuntor.py:2152–2159`, `bin/disjuntor.py:2347–2354`, `bin/disjuntor.py:2373–2389`, `app/docs/RELATO.md:15129`, `app/docs/RELATO.md:16125`)
- **Selos que fixam a rota.** `test_suite_rota_pista.sh` exige que a inteira de pouso vá à trava sem SSH, e que o recorte com motivo `pouso` imprima `ROTA VM:` e vá à trava. O mutante `pouso_vai_a_pista` fixa o segundo caso. O mesmo selo lê os três prefixos e cobre sucesso, recusa e falha após aceite. Para a nova inteira, o caso precisa provar pedido, recibo, certificação e fallback pelos efeitos. (`bin/tests/test_suite_rota_pista.sh:152–195`, `bin/tests/test_suite_rota_pista.sh:223–226`, `bin/tests/test_suite_rota_pista.sh:288–338`, `bin/tests/test_suite_rota_pista.sh:391–399`, `bin/tests/test_suite_rota_pista.sh:442–446`)
- **Selos vizinhos.** `test_suite_motivo.sh` exige trava para `pouso` **sem `--dir`**. `test_rm_com_guarda.sh` usa pouso com `--dir` para exercitar a VM, inclusive limpeza, rc e concorrência. `test_suite_sh.sh` cobra a porta canônica, a trava e o carimbo de ambiente. Para o hook, os selos cobram SHA enviado, montagem, rc do processo e reaproveitamento da régua. (`bin/tests/test_suite_motivo.sh:58–77`, `bin/tests/test_rm_com_guarda.sh:151–184`, `bin/tests/test_rm_com_guarda.sh:234–253`, `bin/tests/test_suite_sh.sh:33–87`, `bin/tests/test_prepush_testa_o_commit.sh:59–99`, `bin/tests/test_prepush_veredito_e_o_rc.sh:60–68`, `bin/tests/test_suite_uma_vez_por_arvore.sh:77–86`)
- **Prosa.** `CLAUDE.md` §3 põe inteira de pouso e pre-push na VM, descreve o fallback e documenta a certificação em separado. `MODO-CHAT-CODEX.md` já anuncia pista3 para aquele comando, em divergência com a cópia executável. A decisão anterior aparece também no contrato do RELATO, no registro de SUITE-ROTEIA-F2 e na regra histórica de pouso/push da VM. Esses são os pontos a reconciliar com a rota efetiva. (`CLAUDE.md:95–110`, `CLAUDE.md:122–131`, `app/docs/MODO-CHAT-CODEX.md:53–57`, `app/docs/RELATO.md:345–350`, `app/docs/BACKLOG.md:2276`, `app/docs/BACKLOG.md:2483`, `app/docs/GRADE-MESTRA.md:481`, `app/docs/CORTES.md:567`)

### 3. Lista fechada

- **Diretos:** `bin/pre-push.sh`, `bin/pista_certifica.sh`, `bin/deploy.sh`, `bin/commit_msg.sh`, `bin/hooks.sh`, `bin/disjuntor.py` e o próprio `bin/codex_pergunta.sh`. `bin/suite.sh`, `bin/regua.sh`, `bin/arvore_do_push.sh`, `bin/recursos.sh` e `bin/trava_teste.sh` estão fora da lista nominal. `CLAUDE.md` tem proibição própria no inventário. (`bin/codex_pergunta.sh:263–285`)
- **Selos fechados pelo texto:** `test_suite_rota_pista.sh` entra **pelo comentário da fixture que nomeia `pista_certifica.sh`**. Também entram `test_pista_certifica.sh`, `test_prepush_testa_o_commit.sh`, `test_prepush_veredito_e_o_rc.sh`, `test_suite_uma_vez_por_arvore.sh`, `test_labels_fonte_unica.sh`, `test_hook_nao_e_copia.sh` e, para o disjuntor, `test_agente_no_modelo.sh`. O juiz lê o texto da cópia **e** o da base. `test_suite_motivo.sh`, `test_suite_sh.sh`, `test_rm_com_guarda.sh`, `test_montagem_vem_do_arvore_do_push.sh` e `test_trava_teste.sh` ficam fora pelo texto disponível. Classificação da versão-base **[nao verificado]**. (`bin/codex_pergunta.sh:276–285`, `bin/codex_pergunta.sh:330–340`, `bin/tests/test_suite_rota_pista.sh:79`, `bin/tests/test_pista_certifica.sh:2`, `bin/tests/test_prepush_testa_o_commit.sh:59`, `bin/tests/test_prepush_veredito_e_o_rc.sh:60`, `bin/tests/test_suite_uma_vez_por_arvore.sh:78`, `bin/tests/test_labels_fonte_unica.sh:49`, `bin/tests/test_hook_nao_e_copia.sh:4`, `bin/tests/test_agente_no_modelo.sh:7`)

### 4. Fallback VM

1. **Antes do aceite:** `ping` sem resposta válida, `estado` falho ou ilegível, fila sem medida, estimativa acima do teto e `pede` sem id válido acionam `ROTA VM:`. Também caem incompatibilidades locais, falha de foto ou de publicação da ref. O teto é **1.800 s**, reduzível por `--espera`. É uma estimativa até a vaga, calculada com duas vagas e a maior duração de até cinco jobs concluídos. Um id válido conta como aceite mesmo se o SSH devolver rc diferente de zero. (`bin/suite.sh:352–450`)
2. **Depois do aceite:** rc 71 cai na VM apenas como recusa sem execução. Com cabeçalho, ele precisa ser do id/SHA pedido, com rc concordante e sem `imagem=`, `Ran` ou veredito. Sem cabeçalho, o rc 71 precisa vir sem esses sinais e sem qualquer linha `id=`. Transporte perdido ou prova inconsistente dá `ERRO-INFRA PISTA` rc 71. Job com recibo e falha conserva o veredito do job. (`bin/suite.sh:459–499`)
3. **Para pouso:** a nova admissão usa esses mesmos caminhos de queda e a trava local. Se a pista executar, o verde de rota ainda precisa da certificação. O `rc 1` do certificador declara que aquela rodada não certifica e aponta a VM para a suite de pouso. Uma falha de teste comprovada continua sendo falha, com a exceção de repetição do smoke prevista no aval. Uma queda de transporte com job possivelmente em voo continua sendo infra no código atual. Prova remota de cancelamento ou término nesse caso **[nao verificado]**. (`bin/suite.sh:469–508`, `bin/suite.sh:559–570`, `bin/pista_certifica.sh:94–100`, `pista3_pouso_na_frente_2911_1935.txt:1`)

### 5. Chromium até a correção

- **Falha identificada:** `core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_MORDE_gatilho_ausente`. O BACKLOG registra duas saídas antecipadas do Chromium na pista3 e passagem na pista 2 com o mesmo código de app. O teste espera a mensagem do mutante de gatilho ausente. A saída prematura é detectada no instrumento Node e o teste exige rc, saída e medição. A classe tem dez testes, incluindo clique nas duas cascas, histórico HTMX, rolagem do drawer e os mutantes. Outros smokes com dependência de staticfiles estão documentados em `quadro_setores_api` e `wizard_preview`. Causa da saída na pista3 **[nao verificado]**. (`app/docs/BACKLOG.md:2704`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–625`, `app/core/tests/smoke_feriado_chromium.js:18–41`, `bin/arvore_do_push.sh:104–109`)
- **Caminho temporário com o juiz atual:** repetir a inteira no **mesmo SHA**, mantendo a prova de cada tentativa. Também dá para repetir o módulo na VM pela trava: `--dir <copia> --only core.tests.test_smoke_clique_feriado_vira_trabalho -- --verbosity 2` usa uma flag aceita localmente que força `ROTA VM:` na rota atual. Esse recorte serve para julgar o smoke. Para liberar o pouso, usar uma inteira verde certificada na pista3 ou a inteira verde na VM. O certificador atual exige uma execução inteira com rc 0 e não soma um recorte verde da VM a uma inteira vermelha da pista3. (`bin/suite.sh:233–249`, `bin/suite.sh:352–356`, `bin/suite.sh:559–570`, `bin/pista_certifica.sh:51–60`, `bin/pista_certifica.sh:67–100`, `pista3_pouso_na_frente_2911_1935.txt:1`)

### 6. Perguntas de lei

**0 para abrir a fatia descrita** com pista3 primeiro, fallback VM pela regra existente, certificação da inteira e repetição do smoke no mesmo SHA. O dossiê anterior registrou quatro questões para o **pool de dois hosts**. O aval fornecido agenda a fatia de **pouso + pre-push** na próxima vaga de opus, à frente de ENXUTO-2 e ACORDA c5, preserva a L097 em curso e pede o recibo e o tempo da próxima inteira ao lado do tempo da VM no RELATO. (`app/docs/RELATO.md:16125`, `bin/suite.sh:379–416`, `bin/suite.sh:469–508`, `bin/pista_certifica.sh:94–100`, `pista3_pouso_na_frente_2911_1935.txt:1`)

A cópia traz o ponteiro da ORDEM-VIVA em `2911-1700`. O texto-base `2911-1910`, a aplicação da troca no mesmo commit, o estado atual da L097 e a próxima inteira com recibo ficam **[nao verificado]**. (`app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1940`, `pista3_pouso_na_frente_2911_1935.txt:1`)

## 29/11 19:33 · sessao 1803ebe26dae · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a c16 sobre `6c76be40d298e10135c84ed5f52fd9770a684704`. O cartório passa `hoje` e `agora` do candidato à impressão, ao E2, ao gate, ao carimbo de estado e à S2. O avulso deriva o dia civil e compara o fim do turno pelo mesmo instante. A guarda interina continua usando `dias_das_perguntas` e `veto_de_competencia`. O diff tem **zero `except` novos** e alterações só em `app/`. `app/ponto/services/cartorio.py:985`, `app/ponto/services/cartorio.py:1069`, `app/ponto/services/cartorio.py:1480`, `app/ponto/services/cartorio.py:1575`, `app/ponto/services/cartorio.py:2151`, `app/chamados/models.py:256`, `app/chamados/veredito_lavrado.py:254`

### RED → mutante

| RED | Motivo da falha na c15 e mutante |
|---|---|
| **Relógio · avulso** | A c15 descarta a célula como futura. Repor `localdate()` sem argumento ou comparar o fim do turno com `_tz.now()` reproduz a falha. Executei a base e os dois mutantes em memória. `app/ponto/tests/test_adesao_cartorio_memoria.py:273` |
| **Relógio · impressão** | A materialização futura tira o fio da impressão na c15, embora o candidato ainda veja a pergunta viva. O mutante omite `hoje` e `agora` da chamada a `fio_vivo`. Base e mutante deram `fio=0` onde o RED exige `1`. `app/ponto/tests/test_adesao_cartorio_memoria.py:296`, `app/ponto/services/cartorio.py:1480` |
| **Relógio · S2** | A c15 perde a testemunha no instante recebido. Omitir o par na chamada ao juiz faz a lavra voltar a `nao`. Repor `timezone.now()` em `julgado_em` grava a hora da máquina. Executei a base e os dois mutantes em memória. `app/ponto/tests/test_adesao_cartorio_memoria.py:300`, `app/chamados/veredito_lavrado.py:264` |
| **Relógio · ato ORM** | Com a máquina 35 dias à frente, exige o mesmo par no candidato, na impressão, no E2 e no gate, além de `materializada_em`, `resolvido_em` e `julgado_em` no instante do ato. Mutantes para a pista: omitir o par no E2 ou no gate, omitir `quando` no E2 ou repor `_tz.now()` em `resolvido_em`. `app/ponto/tests/test_csf_turno_sem_marcos.py:236` [nao verificado] |
| **R1/R3 · segunda lavra e consumo** | Com o relógio da máquina na véspera, a c15 pula a segunda lavra. O mutante repõe `localdate()` na borda. Para o consumo, o mutante exclui do E2 as perguntas sem destino direto. O RED exige IDs novos processados e o carimbo `celula_absolveu` na pergunta legada ligada à célula de novembro. A foto da célula, chamado, pergunta, TXT e retrato de setembro é conferida após o consumo. `app/ponto/tests/test_csf_turno_sem_marcos.py:408`, `app/ponto/tests/test_csf_turno_sem_marcos.py:430`, `app/chamados/reconciliador.py:749` [nao verificado] |
| **R6 · fecho ordinário** | A disputa da fixture tem uma única pergunta com destino direto. O RED exige o fecho ordinário, a segunda passada em `concorde` e a relavra S2 no instante do ato. A c15 usaria a hora da máquina nos carimbos. Mutantes para a pista: retirar a transição do ramo ordinário ou voltar a ler a hora da máquina na S2. `app/ponto/tests/test_csf_turno_sem_marcos.py:263`, `app/ponto/services/cartorio.py:1696`, `app/chamados/veredito_lavrado.py:274` [nao verificado] |

**Rodado sem banco.** Passaram 143 testes de adesão e impressão, regressões E3, alcance e fecho E4B, e catracas O168 e E1, com dublês mínimos nas bordas que importam Django. Passaram também os dois testes AST da espinha desligada. `git diff --check` passou. `app/ponto/tests/test_adesao_cartorio_memoria.py:190`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:187`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:21`, `app/chamados/tests/test_e4b_classe_e_memoria.py:43`, `app/chamados/tests/test_e4b_c12_memoria.py:31`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:169`, `app/chamados/tests/test_e1_v7_catracas.py:385`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:614`

**Pista.** O módulo ORM inteiro fica para a pista, incluindo R-relógio, R1/R3, R6 e os REDs anteriores desse módulo. A tentativa local parou no import de `django.contrib`. A execução ORM, a mordida dos mutantes ORM e os efeitos em produção ficam **[nao verificado]**. `app/ponto/tests/test_csf_turno_sem_marcos.py:5`

### Quem escreve e quem lê

| Campos | Escritor → leitor |
|---|---|
| `hoje`, `agora`, `quando` | Lote e avulso fornecem o par → candidato, impressão, E2, gate e S2. Os receivers síncronos reutilizam o instante já disponível durante o julgamento. `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:2157`, `app/ponto/services/cartorio.py:1480`, `app/chamados/reconciliador.py:696`, `app/chamados/signals.py:43`, `app/chamados/signals.py:119`, `app/chamados/signals.py:171` |
| `status_local`, `resolvido_em`, `via_encerramento`, `urgencia`, `urgencia_original`, `atualizado_em` | `_gravar_estado` e o ritual de urgência escrevem a transição. `atualizado_em` é `auto_now`. Gate, cartório e S143 leem o estado. `app/chamados/models.py:80`, `app/chamados/models.py:240`, `app/chamados/models.py:481`, `app/chamados/models.py:766`, `app/ponto/services/cartorio.py:1491`, `app/chamados/signals.py:97` |
| `chamado_destino_id`, `data_evento`, `celula_id`, `motivo`, `conversa`, `tipo_resposta` | Nascimento, costura e porta do dia do fato escrevem os vínculos e a identidade → C6, gate, guarda e E2. `app/chamados/models.py:3087`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1086`, `app/chamados/models.py:381`, `app/chamados/juizes.py:339`, `app/chamados/juizes.py:1431`, `app/ponto/services/cartorio.py:1575`, `app/chamados/reconciliador.py:749` |
| `materializada_em`, `materializada_por_id`, `via_resolucao`, `respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id`, decisões e `ato_em` | Carimbo, validação, ressuscitação e `DecisaoPergunta.registrar` escrevem → projeção temporal do C6, guarda de resposta, E2 e S143. `app/chamados/models.py:3427`, `app/chamados/models.py:3483`, `app/chamados/models.py:1727`, `app/chamados/models.py:4798`, `app/chamados/services/validacao.py:711`, `app/chamados/juizes.py:1479`, `app/chamados/models.py:2018`, `app/chamados/services/disputa_emissao.py:2050` |
| `veredito_lavrado`, `julgado_em`, `janela_expira_em`; `fechada_em`, `fechada_por`, `resolucao`, `motivo_fechamento` | S2 escreve os três campos da lavra → `esta_stale` e tarefa do dia. `DisputaSupervisao.fechar` escreve o fecho → E2, Defesa 1 e S144. `app/chamados/veredito_lavrado.py:213`, `app/chamados/veredito_lavrado.py:273`, `app/chamados/services/tarefa_do_dia.py:440`, `app/chamados/models.py:2198`, `app/chamados/reconciliador.py:717`, `app/chamados/signals.py:27`, `app/chamados/signals.py:159` |
| `cods`, `ata`, `veredito`, `veredito_em`, `veredito_via`, `protestos`, status da célula, `impressao`, `julgada_em`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em` | Suprajuiz produz os códigos, cartório compõe a impressão e as portas da célula lavram → comparação da impressão, C6, E2 e retenção da folha. `app/ponto/supra_juiz.py:482`, `app/ponto/services/cartorio.py:1489`, `app/ponto/services/cartorio.py:1499`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/chamados/juizes.py:1556`, `app/folha/export.py:1422` |
| `EventoCelula.celula_id`, `colaborador_id`, `data`, `processado_em`, `tentativas`, `erro`; TXT e retrato | A porta da célula insere os eventos → o consumidor lê os pendentes e grava o resultado. `ExportacaoDominio` registra o TXT → K6 lê a vigência. O comando do retrato grava `linhas` e `lavrado_em` → R1/R3 compara a foto integral. `app/ponto/portas/celula.py:981`, `app/chamados/reconciliador.py:1398`, `app/chamados/reconciliador.py:1558`, `app/folha/models.py:174`, `app/folha/export.py:661`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/ponto/tests/test_csf_turno_sem_marcos.py:439` |

**FILA.** O consumidor de `EventoCelula`, a reconciliação acionada por batida ou pelo pai após commit, a relavra avulsa e a varredura de cluster têm bordas de produção próprias. A proteção geral da pergunta legada no escritor segue na E4C-F1-B2b. O cenário R1/R3 documenta esse limite ao exigir o efeito do consumidor depois da segunda lavra. `app/chamados/reconciliador.py:1496`, `app/chamados/reconciliador.py:1524`, `app/ponto/signals.py:220`, `app/chamados/signals.py:382`, `app/chamados/services/relavra_via.py:106`, `app/ponto/management/commands/detectar_cluster_espurio.py:81`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_csf_turno_sem_marcos.py:430`

**Arquivos tocados**

- `app/ponto/management/commands/processar_cartorio.py:38`, `app/ponto/services/cartorio.py:944`, `app/ponto/services/cluster_espurio.py:176`
- `app/chamados/juizes.py:1612`, `app/chamados/models.py:213`, `app/chamados/reconciliador.py:629`, `app/chamados/signals.py:42`, `app/chamados/veredito_lavrado.py:254`
- `app/chamados/services/disputa_emissao.py:1917`, `app/chamados/services/fabrica_da_celula.py:160`, `app/chamados/services/fecho_runtime.py:147`, `app/chamados/services/fio.py:901`, `app/chamados/services/materializacao.py:2333`, `app/chamados/services/relavra_via.py:187`
- `app/ponto/tests/test_adesao_cartorio_memoria.py:273`, `app/ponto/tests/test_csf_turno_sem_marcos.py:236`, `app/chamados/tests/e4c_f5_volta3_mutantes.py:101`, `app/chamados/tests/test_e1_fila.py:558`, `app/chamados/tests/test_e4b_classe_e_memoria.py:43`, `app/chamados/tests/test_o261e_f1_porta_encerramento.py:309`

## 29/11 19:23 · sessao 823cf7a1a341 · CUSTO-DE-COORDENACAO · leitura · origem=Code

## Item (3) — CLEAR

**Hoje.** O Stop recebe `transcript_path` e chama o orçamento depois da prova do RELATO e do B4. O PreToolUse entra por `disjuntor.py pretool`, lê o payload e, numa chamada comum como `Read`, passa pelo retorno rápido de `_pretool`. Esse caminho explica por que um turno longo fica sem atualizar a medida. O anexo informa última medida às 17:10, compacts às 17:10 e 19:12 e zero disparos em 18 h. `.claude/settings.json:3`, `.claude/settings.json:62`, `bin/hook_stop_fila1.py:1642`, `bin/hook_stop_fila1.py:1684`, `bin/disjuntor.py:2446`, `bin/disjuntor.py:2512`, `b3_solta_e_clear_2911_1915.txt:1` (anexo fornecido).

**Medida e estado.** O avaliador lê a cauda de 4 MiB do JSONL e soma `input_tokens`, `cache_read_input_tokens` e `cache_creation_input_tokens` do último turno principal do assistente. O C1-PISO dispara em `tokens >= (piso + 200000) // 2`, com o piso do primeiro turno após o compact mais recente. Piso ausente ou ≥ 200 mil desliga o C1. Percentual, horas e marcos de deploy são medidas de painel. O Stop grava `ultima_medida` em `logs/sessao/orcamento_estado.json`, apenda os eventos em `orcamento.log` depois da gravação e chama o escritor de `pisos.log`. O `SessionStart` de clear ou compact grava `ultimo_clear.json`. `bin/orcamento_contexto.py:114`, `bin/orcamento_contexto.py:223`, `bin/orcamento_contexto.py:250`, `bin/orcamento_contexto.py:290`, `bin/orcamento_contexto.py:346`, `bin/hook_stop_fila1.py:915`, `bin/hook_stop_fila1.py:1089`, `bin/hook_stop_fila1.py:1269`, `.claude/settings.json:34`, `bin/marco_de_clear.py:55`.

**Ponto seguro.** O Stop registra `PENDENTE` enquanto houver espera provada, `PAREI` comum, suite/régua/push, agente de fundo sem entrega ou DIFF/apply. Em borda livre grava um `DISPARO` por ciclo. O handoff novo testemunha o fim do marco. O par handoff + `PAREI: ! CLEAR` passa novamente pela guarda e vale por 10 min. Marco novo encerra o ciclo e rearma. Sem operador, o caminho atual pede `AVISO`. A guarda de DIFF/apply tenta `flock` compartilhado sem espera em `logs/sombra.lock`, cuja trava exclusiva é tomada por `trancar_sombra`. `bin/hook_stop_fila1.py:1138`, `bin/hook_stop_fila1.py:1243`, `bin/hook_stop_fila1.py:1287`, `bin/hook_stop_fila1.py:1342`, `bin/hook_stop_fila1.py:1396`, `bin/hook_stop_fila1.py:1409`, `bin/orcamento_contexto.py:56`, `bin/disjuntor.py:415`, `bin/sombra_trava.sh:21`.

**Desenho do diff.** Chamadas admitidas da sessão principal entregam o recado em `additionalContext`, sem decisão de permissão pelo orçamento. A escolha é medir a cada 15 s por transcript enquanto o ciclo estiver estável, com uma tentativa sem espera na trava do orçamento. A queda da trava da sombra permite reexaminar imediatamente um pendente de DIFF sem reler a medida. O throttle importa porque, além da cauda, o avaliador percorre o histórico de deploy e a obtenção do piso pode ler o JSONL inteiro. No ramo que tenta armar, reservei o topo ocupado e limitei o `ps` a 250 ms. O recado remete ao handoff e ao Stop já existentes. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:436`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:1151`, `bin/hook_stop_fila1.py:1409`, `bin/orcamento_contexto.py:192`, `bin/orcamento_contexto.py:265`, `bin/orcamento_contexto.py:346`.

### Diff unificado

`git apply --check` retornou 0 sobre os arquivos da cópia. Os dois Python compilaram em memória e o diff acrescenta zero linhas `except`. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:1151`, `bin/hook_stop_fila1.py:1457`.

```diff
diff --git a/bin/disjuntor.py b/bin/disjuntor.py
--- a/bin/disjuntor.py
+++ b/bin/disjuntor.py
@@ -2514,2 +2514,3 @@
     cru, payload, lida = '', None, {}          # `lida`: a fila 1 desta chamada, UMA leitura (Codex ver2 #8)
+    medindo_clear = False
     try:
@@ -2532,3 +2533,16 @@
             relato_negacao(neg, payload, agora)
+        else:
+            tp = payload.get('transcript_path')
+            if isinstance(tp, str) and tp and not payload.get('agent_id'):
+                medindo_clear = True
+                from hook_stop_fila1 import _orcamento_contido
+                recado = _orcamento_contido(tp, pretool=True)
+                if recado:
+                    print(json.dumps({'hookSpecificOutput': {'hookEventName': 'PreToolUse',
+                                                             'additionalContext': 'PREPARA-CLEAR: ' + recado[1]}},
+                                     ensure_ascii=False))
     except Exception as e:                     # noqa: BLE001 -- FALHA ABERTO, salvo no ramo B3 e no CENSO
+        if medindo_clear:
+            trilha('FALHA', 'orcamento pretool (%s: %s)' % (e.__class__.__name__, e))
+            return 0
         try:
diff --git a/bin/hook_stop_fila1.py b/bin/hook_stop_fila1.py
--- a/bin/hook_stop_fila1.py
+++ b/bin/hook_stop_fila1.py
@@ -435,3 +435,3 @@
 
-def _tem_trabalho_em_curso():
+def _tem_trabalho_em_curso(timeout=10, indisponivel=False):
     """Ha suite, regua ou push RODANDO agora? -> bool [nao verificado]
@@ -443,3 +443,3 @@
 
-    FALHA PARA O LADO DE "NAO HA": se nao consigo olhar, respondo False (o ORCAMENTO entao nao adia o gatilho).
+    Se nao consigo olhar, respondo `indisponivel` (True no PreToolUse).
     """
@@ -447,5 +447,8 @@
     try:
-        _ps = subprocess.run(['ps', '-eo', 'args'], capture_output=True, text=True, timeout=10).stdout
+        _ps = subprocess.run(['ps', '-eo', 'args'], capture_output=True, text=True, timeout=timeout)
     except Exception:                                       # noqa: BLE001 -- nao pude olhar: conta
-        return False
+        return indisponivel
+    if _ps.returncode and indisponivel:
+        return True
+    _ps = _ps.stdout
     for _ln in _ps.splitlines():
@@ -916,2 +919,4 @@
 ORC_TRILHA = os.path.join(RAIZ, 'logs', 'sessao', 'orcamento.log')
+_ORC_PRETOOL_S = 15
+_DIFF_CLEAR = 'DIFF/apply em curso (logs/sombra.lock tomada)'
 _CLEAR_FORMA = 'PAREI: ! CLEAR'
@@ -1143,3 +1148,3 @@
     if DJ.diff_apply_em_curso(RAIZ):
-        return 'DIFF/apply em curso (logs/sombra.lock tomada)'
+        return _DIFF_CLEAR
     ags = DJ.agentes_sem_entrega(transcript_path) if transcript_path else None
@@ -1150,3 +1155,3 @@
 
-def _orcamento(transcript_path, backlog=None):
+def _orcamento(transcript_path, backlog=None, *, pretool=False):
     """-> None (segue o caminho de hoje) | ('libera', motivo) | ('siga', recado).
@@ -1161,2 +1166,4 @@
     if os.environ.get('ORCAMENTO_CONTEXTO') == '0':
+        if pretool:
+            return None
         # o CORTE vem antes da trava (achado 3 da volta 3): desligado nao depende de conseguir a vez. A trilha do
@@ -1176,3 +1183,3 @@
     try:
-        for _ in range(10):
+        for _ in range(1 if pretool else 10):
             try:
@@ -1181,2 +1188,4 @@
             except BlockingIOError:
+                if pretool:
+                    return None
                 time.sleep(0.1)
@@ -1185,3 +1194,3 @@
             return None
-        return _orcamento_travado(transcript_path, backlog)
+        return _orcamento_travado(transcript_path, backlog, pretool=pretool)
     finally:
@@ -1211,3 +1220,3 @@
 
-def _orcamento_travado(transcript_path, backlog=None):
+def _orcamento_travado(transcript_path, backlog=None, *, pretool=False):
     import time
@@ -1216,3 +1225,3 @@
     del _ORC_EVENTOS[:]
-    agora = time.time()                                     # a BORDA: o relogio do Stop, passado ao avaliador
+    agora = time.time()                                     # a borda da medida, sob a trava
     janela = OC.EXPIRA_CLEAR_MIN * 60
@@ -1268,9 +1277,18 @@
             est['aviso_desde'] = _av
-    # C1-PISO: o 1o Stop de cada ciclo (marco de clear ou compact novo) REGISTRA o piso antes de avaliar, entao o
-    # gatilho deste ciclo ja nasce acima dele. Uma vez por ciclo, com ou sem medida (o 2o Stop nao e o 1o).
-    # So no Stop que VIU o marco novo (piso_pendente): o estado que ja estava no ciclo ao instalar nao registra o
-    # meio do ciclo como piso.
+    medir = True
+    if pretool and est.get('pretool_transcript') == transcript_path and not _ORC_EVENTOS:
+        ultima = est.get('ultima_medida')
+        hora = ultima.get('hora') if isinstance(ultima, dict) else None
+        if isinstance(hora, (int, float)) and 0 <= agora - hora < _ORC_PRETOOL_S:
+            if not (est.get('pendente') and est.get('pendente_diff')):
+                return None
+            import disjuntor as DJ
+            if DJ.diff_apply_em_curso(RAIZ):
+                return None
+            medir = False                   # a trava da sombra caiu: reexamina o pendente sem medir de novo
+    # C1-PISO: a primeira borda capaz de medir o piso do ciclo registra-o antes de avaliar.
+    # A pendencia so nasce ao ver um marco novo, nunca ao instalar no meio do ciclo.
     if marco and est.get('piso_pendente'):
         # o PISO e o 1o TURNO do assistente depois do marco (definicao Ronald 23:4x), nao este Stop. A pendencia so
-        # se consome quando MEDIU (P18): Stop sem o 1o turno ainda (ou sem usage) espera o Stop seguinte
+        # se consome quando MEDIU (P18): sem o 1o turno ou sem usage, espera a proxima borda
         _tk = OC.piso_do_ciclo(transcript_path, marco['origem'])
@@ -1280,6 +1298,15 @@
             _orc_evento('PISO', '%s %d tokens no 1o turno do ciclo' % (marco['origem'], _tk))
-    gatilho, motivo, med = OC.avaliar(RAIZ, transcript_path, agora, marco=marco)
-    est['ultima_medida'] = dict(med.get('contexto') or {}, hora=agora, base=med.get('base'),
-                                base_epoch=med.get('base_epoch'), gatilho=med.get('gatilho'),
-                                gatilho_motivo=med.get('gatilho_motivo'))
+    gatilho, motivo = False, ''
+    if medir:
+        gatilho, motivo, med = OC.avaliar(RAIZ, transcript_path, agora, marco=marco)
+        est['ultima_medida'] = dict(med.get('contexto') or {}, hora=agora, base=med.get('base'),
+                                    base_epoch=med.get('base_epoch'), gatilho=med.get('gatilho'),
+                                    gatilho_motivo=med.get('gatilho_motivo'))
+    if pretool:
+        est['pretool_transcript'] = transcript_path
+        if est.get('disparo') or (est.get('piso_pendente') and (marco or {}).get('origem') == 'compact'):
+            _orc_salva(est)
+            return None
+        return _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, None, pretool=True)
+    est.pop('pretool_transcript', None)
     linha = _linha_do_topo() or ''
@@ -1408,3 +1435,7 @@
         return None
-    # PENDENTE SOBREVIVE ate o 1o Stop sem produtor (achado 3 do Codex): o gatilho registrado durante a espera
+    return _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, fora)
+
+
+def _prepara_clear(est, transcript_path, backlog, agora, gatilho, motivo, fora, *, pretool=False):
+    # PENDENTE SOBREVIVE ate a primeira borda livre: o gatilho registrado durante a espera
     # entra quando a espera acaba, mesmo que a medida de agora tenha caido abaixo do limiar.
@@ -1418,8 +1449,22 @@
     # (`_tem_trabalho_em_curso`; achado 4 do Codex). Libera ou segue como hoje e
-    # registra PENDENTE; o PREPARA-CLEAR entra no 1o Stop em que nenhum vale.
-    _declarou, _sem, _lin = _esperando_uma_vez()
-    _quem = ('ESPERANDO com prova' if (_declarou and not _sem) else
-             'PAREI comum' if _relato_parou(_texto_do(backlog)) else
-             'suite/regua/push em curso' if _tem_trabalho_em_curso() else [nao verificado]
-             _guarda_clear(transcript_path))
+    # registra PENDENTE; o PREPARA-CLEAR entra na primeira borda livre.
+    if pretool:
+        import disjuntor as DJ
+        _quem = _guarda_clear(transcript_path)
+        if not _quem:
+            topo = _topo()
+            if (topo is None or topo[0]
+                    or (topo[1] and topo[1][0].startswith(('ESPERANDO:', 'PAREI:', 'lei:', '!:')))):
+                _quem = 'topo reservado ou ilegivel'  # nao consome a prova de mtime que cabe ao Stop
+            elif _tem_trabalho_em_curso(timeout=0.25, indisponivel=True):
+                _quem = 'suite/regua/push em curso ou sem prova de ociosidade' [nao verificado]
+            elif DJ.diff_apply_em_curso(RAIZ):
+                _quem = _DIFF_CLEAR
+        est['pendente_diff'] = _quem == _DIFF_CLEAR
+    else:
+        _declarou, _sem, _lin = _esperando_uma_vez()
+        _quem = ('ESPERANDO com prova' if (_declarou and not _sem) else
+                 'PAREI comum' if _relato_parou(_texto_do(backlog)) else
+                 'suite/regua/push em curso' if _tem_trabalho_em_curso() else [nao verificado]
+                 _guarda_clear(transcript_path))
     if _quem:
@@ -1427,3 +1472,3 @@
             est['pendente'] = motivo
-            _orc_evento('PENDENTE', '%s; o gatilho espera o 1o Stop sem ele (%s)' % (_quem, motivo))
+            _orc_evento('PENDENTE', '%s; o gatilho espera uma borda livre (%s)' % (_quem, motivo))
         _orc_salva(est)
@@ -1434,3 +1479,7 @@
     est.pop('pendente', None)
+    est.pop('pendente_diff', None)
     _orc_evento('DISPARO', motivo)
+    if pretool:
+        import orcamento_contexto as OC
+        fora = OC.janela_ausente(transcript_path, agora, hora_local=_hora_do_selo())
     if fora:
@@ -1456,6 +1505,6 @@
 
-def _orcamento_contido(transcript_path, backlog=None):
+def _orcamento_contido(transcript_path, backlog=None, *, pretool=False):
     """O ORCAMENTO nunca derruba nem abre a porta por bug proprio: excecao -> trilha + caminho de hoje."""
     try:
-        return _orcamento(transcript_path, backlog)
+        return _orcamento(transcript_path, backlog, pretool=pretool)
     except Exception as e:                                  # noqa: BLE001
@@ -1465,2 +1514,4 @@
         _orc_trilha('FALHA', 'orcamento falhou (%s: %s); caminho de hoje (AVISO)' % (e.__class__.__name__, e))
+        if pretool:
+            return None
         # P14 (volta FINAL): o `PAREI: ! CLEAR` nao e PAREI generico (`_relato_parou` o exclui), entao com o orcamento
```

### Selo proposto — `bin/tests/test_clear_sem_stop.sh`

**RED e mutante.** Em memória, a base e o mutante `recado = None` no lugar de `recado = _orcamento_contido(tp, pretool=True)` falharam por falta de medida. O diff mediu 150 mil, segurou `PENDENTE` com a trava simulada, disparou uma vez ao soltá-la e adiou o `PAREI` no Stop com a trava novamente tomada. O selo abaixo passou na checagem de sintaxe. A execução dele com `flock` real ficou [nao verificado]. `bin/disjuntor.py:2512`, `bin/hook_stop_fila1.py:1358`, `bin/hook_stop_fila1.py:1409`, `bin/tests/test_disjuntor.sh:218`.

```bash
#!/usr/bin/env bash
set -euo pipefail
python3 -B - "${1:-$(cd "$(dirname "$0")/../.." && pwd)}" <<'PY'
import datetime, fcntl, json, os, pathlib, subprocess, sys, tempfile, time

hook = pathlib.Path(sys.argv[1]).resolve() / 'bin' / 'disjuntor.py'
with tempfile.TemporaryDirectory() as tmp:
    raiz = pathlib.Path(tmp)
    sessao = raiz / 'logs/sessao'
    docs = raiz / 'app/docs'
    sessao.mkdir(parents=True)
    docs.mkdir(parents=True)
    relato = docs / 'RELATO.md'
    relato.write_text('# RELATO\n\nTopo neutro\n')
    ps = raiz / 'ps'
    ps.write_text('#!/bin/sh\nexit 0\n')
    ps.chmod(0o700)
    env = dict(os.environ, PATH=f"{raiz}:{os.environ['PATH']}", HOOK_STOP_RAIZ=tmp,
               HOOK_STOP_HORA_LOCAL='12', ORCAMENTO_CONTEXTO='1')
    (sessao / 'ultimo_clear.json').write_text(json.dumps(
        dict(hora=time.time(), origem='compact', session_id='selo')))
    fala = datetime.datetime.now(datetime.timezone.utc).isoformat()
    tp = raiz / 'principal.jsonl'
    linhas = [dict(type='system', subtype='compact_boundary')]
    for tokens in (100_000, 150_000):
        linhas.append(dict(type='assistant', message=dict(model='claude-opus-5-5',
                                                           usage=dict(input_tokens=tokens))))
    linhas.append(dict(type='user', timestamp=fala, message=dict(content='aval de selo')))
    tp.write_text(''.join(json.dumps(e) + '\n' for e in linhas))
    payload = json.dumps(dict(tool_name='Read', tool_input=dict(file_path=str(relato)),
                              session_id='selo', transcript_path=str(tp)))
    estado = sessao / 'orcamento_estado.json'

    def pretool():
        r = subprocess.run([sys.executable, '-B', str(hook), 'pretool'], input=payload,
                           env=env, text=True, capture_output=True, check=True)
        return json.loads(r.stdout or '{}').get('hookSpecificOutput', {})

    with (raiz / 'logs/sombra.lock').open('w') as trava:
        fcntl.flock(trava, fcntl.LOCK_EX | fcntl.LOCK_NB)
        assert pretool() == {}, 'CLEAR_SEM_STOP: recado ou deny durante DIFF'
        est = json.loads(estado.read_text()) if estado.exists() else {}
        medida = est.get('ultima_medida', {})
        assert medida.get('tokens') == 150_000, 'CLEAR_SEM_STOP: sem medida PreToolUse'
        assert medida['gatilho'] == 150_000 and est.get('pendente') and not est.get('disparo')
    out = pretool()
    assert 'PREPARA-CLEAR' in out.get('additionalContext', '') and 'permissionDecision' not in out
    assert json.loads(estado.read_text()).get('disparo') and pretool() == {}
    assert 'PAREI:' not in relato.read_text() and not (docs / 'HANDOFF-SESSAO.md').exists()
    trilha = (sessao / 'orcamento.log').read_text()
    assert trilha.count(' DISPARO ') == 1 and ' CLEAR-LIBERA ' not in trilha
PY
```

### Leitores e limite da prova

- **Estado direto.** O Stop relê JSON e marco sob a trava. `gerar_estado.py` chama `orcamento_contexto.ler` para o painel e `disjuntor.ler` para a última medida, pisos e eventos `ATENDIDO`/`CLEAR-NOITE`. `bin/hook_stop_fila1.py:1174`, `bin/hook_stop_fila1.py:1219`, `bin/gerar_estado.py:288`, `bin/orcamento_contexto.py:377`, `bin/disjuntor.py:2588`, `bin/disjuntor.py:2640`.
- **Handoff e tmux.** O handoff lê o topo do RELATO e a trava da sombra. O `keepalive.sh` lê o painel. O registro do vigia tmux o marca congelado. O registro do `clear_auto` descreve consumo do topo `PAREI: ! CLEAR` com a sessão parada e relata uma execução com jobs destacados. `bin/handoff_sessao.sh:94`, `bin/handoff_sessao.sh:267`, `bin/keepalive.sh:5`, `app/docs/CORTES.json:2398`, `app/docs/PROMPTS.md:3275`, `app/docs/RELATO.md:47`.
- **Limite importante.** Com um `PAREI ! CLEAR` já no topo e a mesma guarda ainda ativa, o Stop manda retirar a linha uma vez. Na repetição, devolve ao fluxo comum. A proteção ponta a ponta nesse caso depende da guarda do executor externo. `bin/hook_stop_fila1.py:1358`, `bin/hook_stop_fila1.py:1693`, `bin/hook_stop_fila1.py:1719`, `app/docs/PROMPTS.md:3275`.

**[nao verificado]** SHA por metadados Git dessa cópia, custo em produção, entrega de `additionalContext` pelo harness, execução do selo de host e rechecagem de DIFF/apply pelo `clear_auto` no instante do `/clear`.

## 29/11 19:21 · sessao 1cf5d9dfd28d · E4C-F8 · leitura · origem=Code

## 1. Mapa — E4C-F8

**3 de 9 unidades já leem o instante da resposta pelo ato: U3, U7 e U8. U6 migrou o juiz, mas seu pré-filtro ainda lê a coluna. O saldo de migração está em U1, U2 e U6.** U4 conserva a via. U5 e U9 já usam o texto corrente exigido pelo corte. `app/ponto/services/cartorio.py:1690`, `app/colaboradores/services/ficha.py:169`, `app/folha/previa.py:139`, `app/colaboradores/services/calendario.py:498`, `app/chamados/juizes.py:1679`, `app/docs/CORTES.md:587`.

| Unidade | Leitura hoje | Quem chama ou consome |
|---|---|---|
| **U1** `procedencia` | Validação e materialização, ambas por autor e instante da coluna. Falta a validação pelo ato. `app/ponto/services/procedencia_batida.py:69` | Calendário, espelho e PDF. `app/colaboradores/services/calendario.py:651`, `app/ponto/services/espelho.py:770`, `app/relatorios/pdf_espelho.py:956` |
| **U2** `fila_flip_recusas` | Via, motivo técnico e corte de dias pela coluna de validação. Falta o instante vigente de validação. `app/ponto/services/flip_auto.py:126` | `fila_flip` → `avaliar_fila` → tela e cron. O cron com `--apply` chega a `flip_tipo`. `app/ponto/services/flip_auto.py:148`, `app/ponto/services/flip_auto.py:268`, `app/ponto/views.py:3510`, `app/config/crons.py:707`, `app/ponto/management/commands/flip_automatico.py:68` |
| **U3** `_tem_resposta_do_colab` | C21 sobre `DecisaoPergunta.composta`, já migrada. `app/ponto/services/cartorio.py:1690` | Isenção no laço e no dedup C8. `app/ponto/services/cartorio.py:1703`, `app/ponto/services/cartorio.py:1720` |
| **U4** FIO-DUP | `via_resolucao == duplicata`, exceção A06. `app/ponto/services/cartorio.py:1705`, `app/docs/BACKLOG.md:2415` | Cartório → `transicionar_com_pauta` → `reconciliar`. `app/ponto/services/cartorio.py:1706`, `app/chamados/services/fecho_runtime.py:146` |
| **U5** `fechar_o_fio_do_dia` | `q_vivas` seleciona, C6 confirma sob trava. SILÊNCIO usa texto corrente e instante do carimbo do mesmo ato. `app/ponto/services/veredito_celula.py:180`, `app/ponto/services/veredito_celula.py:189`, `app/ponto/services/veredito_celula.py:200` | Veredito, declaração do dia e validação. `app/ponto/services/veredito_celula.py:352`, `app/ponto/services/declarar_dia.py:206`, `app/chamados/services/validacao.py:577` |
| **U6** `contexto_calendario` | C21 em SQL lê as duas colunas. C6 lê o ato com `agora`. Falta julgar a **resposta** no mesmo horizonte antes de bloquear Resolver dia. `app/colaboradores/services/calendario.py:498`, `app/colaboradores/services/calendario.py:774`, `app/chamados/juizes.py:1486`, `app/chamados/juizes.py:1502`, `app/chamados/juizes.py:1679` | Tela, drawer, relatório de furos, ponto e carga da tarefa. `app/colaboradores/views.py:2018`, `app/colaboradores/services/drawer.py:123`, `app/relatorios/furos.py:164`, `app/ponto/views.py:3624`, `app/chamados/services/tarefa_do_dia.py:758` |
| **U7** `ficha_do_colab` | Sem veredito e sem resposta pela composta. Entrega contagens e ações. `app/colaboradores/services/ficha.py:166`, `app/colaboradores/services/ficha.py:192`, `app/chamados/models.py:2024` | Cabeçalho e ficha do copiloto. `app/colaboradores/services/ficha.py:271`, `app/colaboradores/services/ficha.py:277` |
| **U8** `_material` | C21 pela composta, com decisões pré-carregadas. Entrega rótulo de material da prévia. `app/folha/previa.py:64`, `app/folha/previa.py:139` | `montar_previa` e tela da folha. `app/folha/previa.py:95`, `app/folha/views.py:740` |
| **U9** `dia_do_colab` | Texto corrente no JSON e C6 em `ainda_viva`. `app/ponto/services/dia_do_colab.py:64` | Ficha do copiloto e API de mensageria. `app/colaboradores/services/ficha.py:282`, `app/api/views_mensageria.py:1979` |

**Pousos registrados na cópia.** E3-R3 `f8ee770a5`, F1 B1 `3adf703e3`, F1 B2a `4eb10f99f`, F2 P2 `8ae23ad62`, F5-INSTANTE `eb3611186`. Para a base recente, constam FDS `2ec3775a5`, AUSÊNCIA `e62b7091c` e pouso da RAIZ a partir de `66008373a`. A cópia é um `git archive`; `git log`, confirmação do SHA informado e ancestralidade [nao verificado]. `app/docs/BACKLOG.md:772`, `app/docs/CORTES.md:569`, `app/docs/RELATO.md:3047`, `app/docs/BACKLOG.md:2698`, `app/docs/BACKLOG.md:2272`, `app/docs/BACKLOG.md:2237`, `app/docs/BACKLOG.md:847`, `app/docs/RELATO.md:16576`, `CLAUDE.md:381`.

**Sonda, sem rodar.** `bin/sonda_leitura.sh --sombra <sonda_f8.py>`. Medir U1 por batida retornada por `procedencia`, U2 por linha e batida distinta em `fila_flip_recusas(30)`, U6 por colab-dia em `resolver_dia_oferecido_nas_datas` e pela saída de `tarefa_do_dia`. Comparar texto e instantes pelos vigias existentes. Para o caminho completo do flip, o comando existente é `cd app && python manage.py flip_automatico --dias 30`, sem `--apply`. `bin/sonda_leitura.sh:55`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:116`, `app/colaboradores/services/calendario.py:125`, `app/chamados/services/tarefa_do_dia.py:764`, `app/chamados/services/vigia_texto_resposta.py:11`, `app/chamados/services/vigia_ato_x_coluna.py:12`, `app/ponto/management/commands/flip_automatico.py:14`, `app/ponto/management/commands/flip_automatico.py:51`.

## 2. Censo de leitura e escrita

Os leitores e chamadores das nove unidades estão na tabela acima. Abaixo estão as portas dos campos que entram nesses caminhos. `app/core/portas.py:388`, `app/core/censo_escritas.py:67`.

| Campo | Escritores e autoridades lidas |
|---|---|
| **R** `resposta_colab`, `respondida_em` | Nascimento assinado e carimbo. Resposta humana, automática e pela trilha. Limpeza por reabertura, ressuscitação e L-130. A composta lê instante do ato e texto corrente. C6 e C21 recebem essa leitura nos pontos migrados. `app/chamados/models.py:3322`, `app/chamados/models.py:3481`, `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/services/disputa_emissao.py:1762`, `app/chamados/services/disputa_emissao.py:1798`, `app/chamados/models.py:1730`, `app/chamados/services/validacao.py:489`, `app/chamados/models.py:4660` |
| **V** `validada_em`, `validada_por` | Validação e carimbo. Limpam V a resposta humana, reabertura, ressuscitação, L-130 e as duas devoluções. U1/U2 ainda leem a coluna. `leitura` entrega o instante, e a face SQL entrega presença. O autor está na linha real ou na síntese do passivo. A face pública atual não o retorna. `app/chamados/services/validacao.py:164`, `app/chamados/models.py:3487`, `app/chamados/services/disputa_emissao.py:1544`, `app/chamados/services/disputa_emissao.py:1665`, `app/chamados/models.py:1730`, `app/chamados/services/validacao.py:310`, `app/chamados/services/validacao.py:388`, `app/chamados/services/validacao.py:489`, `app/chamados/models.py:3727`, `app/chamados/models.py:4521`, `app/chamados/models.py:4573` |
| **C** `materializada_em`, `materializada_por` e **via** | Carimbo e descarimbo, individual e em lote. Via também tem as portas de fato no espelho e relavra. U1 lê C, U5 usa o instante recém-carimbado, U2/U4 leem via. `app/chamados/models.py:3386`, `app/chamados/models.py:3541`, `app/chamados/models.py:3587`, `app/chamados/models.py:3673`, `app/chamados/models.py:3684`, `app/chamados/services/relavra_via.py:125` |
| **`recusa_motivo`** | Cinco origens: escape na resposta humana, pendência técnica, `_carimbar_recusa`, duplicata e recusa do admin. `carimbar_identidade` também persiste o motivo recebido da porta. U2 lê a recusa técnica que identifica a batida vizinha. `app/chamados/services/disputa_emissao.py:1561`, `app/chamados/services/materializacao.py:1482`, `app/chamados/services/materializacao.py:1800`, `app/chamados/services/fio.py:1755`, `app/chamados/services/validacao.py:1016`, `app/chamados/models.py:3570`, `app/ponto/services/flip_auto.py:132` |
| **Ato** `ato`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo` | Inserção só por `DecisaoPergunta.registrar`. U5 fornece SILÊNCIO pela porta do carimbo. A redução lê a sequência e conserva o passivo. Há outro produtor de SILÊNCIO em `DisputaSupervisao.fechar`, fora de U5, que hoje tira o texto de `leitura`. `app/chamados/models.py:4347`, `app/chamados/models.py:4788`, `app/chamados/models.py:4827`, `app/chamados/models.py:4548`, `app/chamados/models.py:2182`, `app/ponto/services/veredito_celula.py:200` |

## 3. Leis herdadas

- **L-130 e juiz único.** C21 exige instante e texto após trim. C6 decide vitalidade. A célula fornece a lâmpada. Uma porta grava o ato, com RED e mutante antes da cura. `app/docs/LEIS.md:65`, `app/docs/LEIS.md:95`, `app/docs/LEIS.md:151`, `app/core/juizes.py:298`, `app/core/juizes.py:313`, `CLAUDE.md:20`, `CLAUDE.md:28`, `CLAUDE.md:182`.
- **Dois cortes F8.** Validação legada sobrevive a resposta sintética posterior. Leitores e SILÊNCIO usam o texto corrente da pergunta. A via de identidade e a recusa técnica têm exceções declaradas. [CORTES.md:565](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/CORTES.md:565) [CORTES.md:587](/home/ronald/codex_ws/7313080f53cf33da22369012f7b03e917d18c0f5/app/docs/CORTES.md:587) `app/docs/BACKLOG.md:2415`, `app/docs/BACKLOG.md:2417`.
- **Efeito de folha.** U2 alimenta a porta que pode alterar tipo de batida e recomputar turnos. Valem a guarda de competência, a medida do efeito e a proteção do gravado exportado. `app/ponto/services/flip_batida.py:37`, `app/ponto/services/flip_batida.py:46`, `app/ponto/services/flip_batida.py:55`, `app/docs/LEIS.md:112`, `app/docs/LEIS.md:125`, `CLAUDE.md:35`.

## 4. Contrato de entrada

**Fonte e unidade.** Uma pergunta com sequência ordenada por `ato_em, pk`, mais R/V sem linha correspondente. U1 conta batidas fora do relógio, com ou sem pergunta de origem. U2 seleciona recusas de paridade no corte inclusivo de dias e só emite candidato quando encontra a batida vizinha. U6 conta colab-dia na janela solicitada, com `agora` da borda. U5 seleciona perguntas do fato no dia do turno, exclui conversa e confirma C6 sob trava. U8 limita a prévia aos dias anteriores a hoje, dentro do vínculo, com lâmpada apagada e hora, excluído art. 62. `app/chamados/models.py:4491`, `app/chamados/models.py:4584`, `app/ponto/services/procedencia_batida.py:54`, `app/ponto/services/flip_auto.py:126`, `app/colaboradores/services/calendario.py:498`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:189`, `app/folha/previa.py:74`.

**Escala do anexo de 15/11.** Foram relatadas 50.042 perguntas, 8.157 textos conservados com zero divergências, 187 validações legadas com resposta posterior, seis batidas ligadas a essas perguntas e zero delas com via `paridade_recusada`. O anexo relata 40 candidatas d30 pela projeção e 12 pela leitura crua antiga. O conteúdo do motivo técnico é mascarado. O corte vigente manda conservar as 187 validações, e o código atual já aplica essa regra. `brief.md` anexo, §§3–4 [nao verificado]. `bin/sombra_regras_pessoais.py:85`, `app/docs/CORTES.md:565`, `app/chamados/models.py:4513`, `app/chamados/models.py:4569`.

## 5. Matriz RED

| Caso | Regra e asserção | Mutante que deve morrer |
|---|---|---|
| **U1 — V real, V legada e devolução** | V real fornece instante e autor da mesma linha. V legada `T1` sobrevive a R sintética `T2`. Devolução posterior faz a procedência recorrer a C. Manter o selo de uma consulta para cinco batidas. `app/chamados/models.py:4520`, `app/chamados/models.py:4588`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:112`, `app/ponto/tests/test_procedencia_batida.py:117` | Ler V da coluna, usar autor de V derrubada, limpar V por R sintética ou consultar decisões por batida. |
| **U2 — janela e vizinha** | V vigente exatamente no corte entra. V antiga ou compensada sai. Motivo técnico com vizinha existente funciona mesmo sem ato RECUSA. `app/ponto/services/flip_auto.py:126`, `app/chamados/models.py:3727`, `app/chamados/tests/test_a27_recusa_com_dono.py:81` | Filtrar V pela coluna, usar só a presença de V, trocar `>=` por `>` ou buscar motivo no ato RECUSA. |
| **U3/U7/U8 — passivo e compensação** | R legada com instante e texto conta. RECUSA ou REABERTURA posterior derruba o instante vigente mesmo com texto residual. R posterior conservada volta a contar. FIO-DUP preserva a cobrança protegida, ficha e prévia classificam pelo mesmo C21. `app/ponto/tests/test_fechar3_troca_escala_gate.py:342`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:532`, `app/chamados/models.py:4513`, `app/chamados/models.py:4590` | Ignorar o passivo, usar texto isolado ou usar instante antigo da coluna. |
| **U4 — duplicata** | Fio morto, sem resposta vigente, com via duplicata, passa pelo gate de transição. No dedup C8 sobrevive a cobrança apontada pelo juiz. `app/ponto/services/cartorio.py:1700`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:305` | Fechar pela ordem do laço ou ignorar a via. |
| **U5/U9 — corrente e histórico** | Com textos diferentes, U5 grava e U9 exibe o texto corrente. SILÊNCIO leva o instante do mesmo carimbo, uma única vez. Conversa e pergunta morta pelo C6 ficam fora do fechamento. `app/docs/CORTES.md:587`, `app/ponto/services/veredito_celula.py:178`, `app/ponto/services/veredito_celula.py:200`, `app/ponto/services/dia_do_colab.py:70`, `app/chamados/tests/test_e4c_f5_c4_red.py:728` | Copiar o texto histórico, gerar outro relógio ou gravar a partir da seleção SQL sem conferir C6. |
| **U6 — resposta no horizonte** | Pergunta viva com texto corrente e instante vigente no ato bloqueia Resolver dia mesmo sem instante na coluna. Resposta futura, compensada ou só de brancos não bloqueia. Medir 1 e N perguntas na mesma janela. `app/colaboradores/services/calendario.py:498`, `app/colaboradores/services/calendario.py:774`, `app/chamados/juizes.py:1486`, `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py:51` | Manter o pré-filtro pela coluna, consultar C6 sem conferir a resposta no horizonte ou buscar decisões por pergunta. |

## 6. Padrão

**Parallel Change / Expand-Contract**, com **Single Writer Principle** na sequência e **Clock Injection** na consulta temporal do calendário. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:19`, `app/docs/GLOSSARIO.md:20`, `app/docs/PLANO-PADROES.md:88`.

## 7. Mão única, arquivos e vez

**MÃO ÚNICA.** O saldo direto aponta para `procedencia_batida.py`, `flip_auto.py` e `calendario.py`, mais selos. Se a autoria de V exigir ampliar a leitura comum, `chamados/models.py` entra no cruzamento. A comparação de raias é por arquivo. `bin/mao_unica.py:23`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `CLAUDE.md:323`, `app/chamados/models.py:4573`, `app/core/tests/test_medida_turno_do_par.py:336`.

| Obras pedidas | Cruzamento registrado ou ponto a conferir |
|---|---|
| **RAMO2-HERANCA-VAO**, **FERIADO-L097-MOTOR**, **PAR-PELO-TURNO** | Motor e pareamento são vizinhos funcionais. Espelho é chamador de U1 e aparece em L097 c15 e na PAR. Conferir se entrar no diff F8. A PAR tem sua própria cadeia RAMO2-B + HERANÇA. `app/docs/BACKLOG.md:1940`, `app/docs/BACKLOG.md:2220`, `app/docs/BACKLOG.md:2230`, `app/docs/RELATO.md:16517`, `app/docs/RELATO.md:14904`, `app/ponto/services/espelho.py:770` |
| **FIM-DE-SEMANA-JA-OS-6-DO-RETRATO**, **RAZAO-DA-SOBRA** | `cartorio.py` aparece em ambas e contém U3/U4. U6 alimenta a oferta usada pela tarefa. O backlog atribui dois `FURO_PARCIAL/passivo_sem_linha` à F8. O efeito atual nesses casos [nao verificado]. `app/docs/RELATO.md:16409`, `app/docs/RELATO.md:16439`, `app/docs/BACKLOG.md:2236`, `app/chamados/services/tarefa_do_dia.py:764` |
| **DESLIGADO-PORTA-DO-CHAMADO** | Conferir `chamados/models.py` se mudar a face de autoria e `test_medida_turno_do_par.py` se mover pinos do flip. `app/docs/RELATO.md:16109`, `app/docs/RELATO.md:16111`, `app/core/tests/test_medida_turno_do_par.py:336` |
| **N-PELA-MEDIDA**, **CUSTO-DE-COORDENACAO** | Perímetro registrado de instrumento e selos. N4 é pré-requisito da vaga, junto da sequência do aval. `app/docs/BACKLOG.md:2205`, `app/docs/BACKLOG.md:2285`, `app/docs/RELATO.md:16562`, `app/docs/RELATO.md:16573` |

**Trava de abertura.** A cópia ainda tem `vagas_codex=3` e marcador `1700`. O aval anexo manda N4 primeiro, B3-SOLTA em paralelo sem arquivo em comum, publicação da `1910` com o marcador no mesmo commit e **vaga 4 exclusiva: CLASSE-D → F8 → E4C-F1-B2b**. O coletor, a guarda OS6(a) e o CENSO-F0 seguem na B2b. As vagas 1–3 seguem PRODUTO. `bin/codex_vagas.conf:1`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:1940`, `CLAUDE.md:436`, `CLAUDE.md:469`, `app/docs/RELATO.md:13`, `app/docs/RELATO.md:14`, `app/chamados/services/fio.py:1666`. `espinha_na_vaga_4_2911_1910.txt` anexo [nao verificado].

## 8. Perguntas de lei

**0 — abre pela lei, na vez da vaga 4.** A pergunta de validação que ainda consta na Grade-Mestra foi respondida pelo item 8 do corte. A pergunta do texto foi respondida pelo item 4 do segundo corte. Autoria de V, corte d30 e custo de consulta são desenho e prova do construtor. `app/docs/GRADE-MESTRA.md:1858`, `app/docs/CORTES.md:565`, `app/docs/CORTES.md:587`, `app/chamados/models.py:4573`, `app/ponto/services/flip_auto.py:126`, `app/ponto/tests/test_procedencia_batida.py:126`, `CLAUDE.md:469`.

**Pendências de verificação.** Uso e impacto atuais por função, execução dos REDs, diffs integrais das oito raias, `verordem` da 1910 e abertura efetiva da vaga 4 [nao verificado].

_9341 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
