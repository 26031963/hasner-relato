# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 13:47** · publicado em **30/11/2026 13:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 13:47 · sessao e32a41d1e1e6 · E4C-F5-82-FALTA · verificador · origem=Code

**BLOQUEIA 6.** O diff adota uma resposta para A4, escolhe o universo da API e deixa A3 com universos diferentes no cartão e no POST. Também há uma inversão de trava alcançável e dois problemas na carga de explicações. `app/chamados/services/acoes_disputa.py:266–296` · `app/api/views.py:1016–1029` · `app/chamados/services/fio.py:232–244,358–374,458–464`

Comparei em leitura as duas árvores locais. Os dez arquivos alterados e os hashes dos blobs de ambos os lados coincidem com o `delta.diff` anexado. A identidade dos commits Git, a incidência em produção, a suíte Django e a execução dos REDs e mutantes ficam [nao verificado]. `delta.diff:1` [nao verificado]

## Bloqueios

1. **A3 · o POST e o cartão continuam elegendo sobre conjuntos diferentes.** O cartão carrega as disputas do colaborador. O POST considera todas as fechadas do container. Se o cartão anuncia a própria D1 e a alheia D2 fechou depois, o POST pede recarga. Ao recarregar, o cartão volta a anunciar D1. Se só existe D2 e o cartão renderiza o formulário sem alvo, o POST também pede recarga, embora a recarga não forneça o alvo. A ação continua sem uma guarda de igualdade de dono entre a disputa eleita e o chamado. É uma resposta parcial a A3 imposta pelo anúncio, enquanto a eleição do POST conserva o universo anterior. `app/chamados/services/fio.py:164–175,232–244,374–401` · `app/chamados/services/acoes_disputa.py:266–289` · `app/templates/chamados/partials/modal_fio.html:422–436`

2. **A4 · a pergunta 2 do dossiê foi decidida, e a recusa cobre só ID e contador.** O POST passa a exigir o par anunciado e pede recarga quando um dos valores diverge. Cenário que passa pela guarda: o GET anuncia D1 fechada, D2 é aberta no mesmo container antes do POST, e D1 conserva ID e contador. Um GET novo esconderia o formulário pelo cabeçalho aberto. O POST antigo ainda reabre D1 e deixa duas abertas. Outro caso que o par não distingue é D1 reaberta pelo sistema e fechada novamente. A reabertura do sistema não consome o contador administrativo. Os REDs adicionados cobrem troca da fechada eleita e troca do contador. `app/chamados/services/acoes_disputa.py:266–296` · `app/chamados/services/fio.py:390–401` · `app/chamados/models.py:2191–2195,2425–2439` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198–225`

3. **API · o segundo eleitor por ordenação sai, mas a disputa da ação pode divergir das perguntas do cartão.** O diff escolhe abertas do próprio dono, dá precedência ao container e limita a eleição por destino aos cartões visíveis em `VIVOS`. Nesse segundo passo concorre qualquer pergunta de disputa aberta. A lista exibida continua restrita ao C6 e conserva a queda para o pai quando o destino não é vivo. Cenário: duas disputas abertas sem container apontam para o mesmo destino vivo. D1 tem a resposta visível e corrigível. D2 tem a pergunta de maior PK, já validada. D2 vence a eleição, só D1 aparece nas perguntas, e a permissão pode sair verdadeira com o ID de D2. A porta de correção recebe esse ID e só procura corrigíveis em D2. Na base, a candidata por destino vinha da própria lista do app. O RED da queda cobre o caso simples em que a disputa já é a do container pai. `app/api/views.py:997–1029,1161–1169,2693–2708` · `app/chamados/services/fio.py:145–161` · `app/chamados/services/pergunta_no_app.py:45–77` · `app/chamados/juizes.py:1502–1507` · `app/chamados/models.py:2485–2493` · `app/api/tests/test_chamados_v2_destino.py:62–102` · `43d0f921c/app/api/views.py:1016–1040`

4. **Ordem de trava · a nova transação pode adquirir uma Disputa depois de um Chamado.** Um chamado encerrado pode ter irmão vivo do mesmo turno e uma pergunta ancorada em outra disputa fechada, D2. A ação trava a eleita e as abertas, depois trava o chamado. Ainda dentro desse `atomic`, `ch.reabrir()` pode redirecionar ao irmão e chamar a migração. A migração inclui D2 no conjunto de disputas a travar. D2 ficou fora da aquisição inicial por estar fechada e ser diferente da eleita. A ordem efetiva passa por `Chamado → Disputa`, apesar de cada chamada isolada usar `trava_na_ordem`. As recusas dentro do `atomic` também mantêm as travas durante a remontagem do modal. Deadlock efetivo [nao verificado]. `app/chamados/services/acoes_disputa.py:268–296` · `app/chamados/models.py:1419–1422,1477–1482,2932–2948,2980–2999` · `app/chamados/services/fio.py:658–662,2471–2478,2523–2526`

5. **A5 · uma falha de explicação externa passa a derrubar o modal inteiro.** A carga de batidas roda antes do `try` por cartão. Numa disputa externa sem `data_evento`, uma pergunta de hora validada com data legada inválida em `disputa.contexto[motivo]['data']` chega ao `date.fromisoformat` antes da proteção do cartão. Na base, a derivação dentro do explicador ficava sob o `except` que degradava aquela explicação. Há ainda uma limitação semântica já presente na base: se existe qualquer `data_evento`, a janela sai dessas datas. Uma resposta `data_hora` pode declarar um instante fora dela, inclusive em conversa cujo `data_evento` é o dia civil da emissão. A batida desse instante fica fora da carga usada para o diagnóstico. `app/chamados/services/fio.py:358–370,445–464` · `app/chamados/services/explicador.py:50–89,157–174,185–197` · `app/chamados/juizes.py:389–418` · `app/chamados/services/materializacao.py:638–645` · `app/chamados/models.py:3105–3113` · `43d0f921c/app/chamados/services/fio.py:442–451` · `43d0f921c/app/chamados/services/explicador.py:171–178`

6. **A5/A6/R4 · o selo melhorou, mas o caminho com batida continua fora da prova.** O teste exige HTML em cada cartão, inclui externa vazia e compara o total de consultas entre 1 e N cartões. As perguntas criadas estão pendentes, então `explicar_pergunta` retorna antes da testemunha de batida. Com N externas contendo uma pergunta de hora validada por disputa e sem batida plantada com lastro, cada explicação ainda chama a testemunha sem `carga`, que consulta batidas por pergunta. O ramo de cadastro também pode chamar `texto_desvio` por disputa. O lote resolve a consulta de vizinhança que o explicador fazia diretamente. O cenário validado ainda pode crescer com N e o RED atual não o exercita. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:95–103,337–369` · `app/chamados/services/explicador.py:97–105,121–143,220–246` · `app/chamados/juizes.py:240–252,805–815,863–866` · `app/chamados/services/desvio_escala.py:38–65,100–110`

## Escritores, leitores e significado

| Campo ou função | Escrita, leitura e diferença relevante |
|---|---|
| **Dono, container, `pk`, `aberta_em`, `fechada_em`, `aberta` da disputa** | A emissão cria a disputa com dono e container. `aberta_em` é carimbo do nascimento. `fechar` grava `fechada_em`, `reabrir_admin` e `reabrir_sistema` o limpam, e `aberta` lê a nulidade. Leem esses dados os dois seletores do fio, a API, a partição do app, o modal e o sinal do pai. `aberta` indica estado da disputa. C6 julga vida da pergunta e C7 julga se a disputa pode fechar. `app/chamados/services/disputa_emissao.py:601–606,1137–1142,1372–1377` · `app/chamados/models.py:1914–1929,1986–1989,2038–2044,2191–2195,2411–2439` · `app/chamados/services/fio.py:145–175,232–261` · `app/chamados/services/pergunta_no_app.py:80–92` · `app/chamados/signals.py:19–46` |
| **`reaberturas_admin`, `reaberturas_colab` e campos do formulário** | `reabrir_admin` grava o primeiro contador e `reabrir_por_colab` grava o segundo. O fio projeta alvo, visibilidade e contador. O modal usa o contador para o limite e só o envia como contagem anunciada quando existe alvo. Sem alvo, o contador de exibição pode ser o do cabeçalho. O POST lê ID e contagem anunciados, e a auditoria lê o contador efetivo. O homônimo `disputa_anunciada` na rota do questionário vem acompanhado de `corrigiveis_anunciadas`, que conta perguntas. A API e o cartão do colaborador leem o contador de correções do colaborador. `app/chamados/models.py:2400–2423,2504–2527` · `app/chamados/services/fio.py:386–401,503–511` · `app/templates/chamados/partials/modal_fio.html:418–436` · `app/chamados/services/acoes_disputa.py:266–285,323–325` · `app/chamados/views.py:1415–1434` · `app/api/views.py:1161–1169` · `app/templates/chamados/partials/_card_atendimento.html:199–206` |
| **`PerguntaDisputa.disputa`, `chamado_destino`, `pk`, `status_local` e seleção** | `_nascer` grava a disputa e o destino. Reuso e `reapontar_resolvedora` podem trocar o destino. O escritor de transição de status é `_gravar_estado`. `chamado_que_lista` ancora pelo destino existente, com queda ao container na ausência de destino. A API também cai ao pai quando o destino está fora de `VIVOS`. O seletor unitário do fio é usado pelo POST do fio, pela reabertura do questionário e pela cobrança. `VIVOS` inclui `registrado`. `ENCERRADOS` cobre `resolvido` e `fechado`, e `TERMINAIS` inclui também `cancelado` e `superado`. `app/chamados/models.py:213–240,3308–3332` · `app/chamados/services/fio.py:97–161,732–747,1153–1162` · `app/chamados/views.py:1412–1428` · `app/chamados/views_cobrar.py:163,222` · `app/api/views.py:1014–1029` · `app/chamados/catalogo/motor.py:22–32` |
| **`perguntas_por_chamado`, `disputa_por_chamado`, `disputa_id` e correção** | A API monta o mapa de perguntas pela consulta do app e recebe o mapa de disputas do seletor em lote. O serializador usa o primeiro para as perguntas e `aguarda_o_colaborador`, e o segundo para ID e limite. A porta REST procura a disputa por ID, dono e abertura e chama `reabrir_por_colab`. O consumo no cliente nativo fica [nao verificado]. `app/chamados/services/pergunta_no_app.py:45–92` · `app/chamados/services/fio.py:203–214` · `app/api/views.py:1016–1029,1137–1169,2686–2712` · `app/api/urls.py:94` |
| **`data_evento`, `conversa`, `tipo_resposta`, `estado`, resposta e slot** | `gravar_dia_do_fato` atribui a data. A porta de conversa fornece o dia civil e o leitor de dia do turno exclui conversas. A emissão grava tipo, motivo e texto da pergunta no nascimento. A resposta e a validação têm portas próprias. `estado` lê a sequência composta e os carimbos, e `_slot_esperado` lê a resposta vigente. Para `hora`, delega ao plantio, que pode passar ao dia seguinte. Para `data_hora`, usa a data civil declarada. A API e o explicador exibem a coluna `data_evento`. O lote do explicador também a usa para delimitar batidas. `app/chamados/services/fio.py:975–986` · `app/chamados/models.py:3100–3113,3328–3334,3348–3368,4701` · `app/chamados/services/disputa_emissao.py:1471,1532` · `app/chamados/services/validacao.py:171,711` · `app/chamados/juizes.py:339–343,360–423` · `app/chamados/services/materializacao.py:638–645,705–720` · `app/chamados/services/explicador.py:97–100,152–174` · `app/api/views.py:1147–1154` |
| **`Batida.colaborador_id`, `timestamp`, `tipo`, `pk` e janelas** | `registrar_batida` insere os dados, e a troca de tipo usa `anotar`. O lote carrega por dono e instante e entrega a lista a `_explicar_validada`. A janela de vizinhança parte da meia-noite civil no fuso local, com fim exclusivo na leitura de vizinhança. A busca próxima do slot usa ±20 minutos com as duas pontas inclusivas. O diagnóstico lê batidas sem filtrar retratação. A testemunha do C6 exige batida viva para provar o fato. `app/ponto/registro_batida.py:170–178,223–226,255` · `app/ponto/services/flip_batida.py:29–49` · `app/chamados/services/explicador.py:64–93,152–161,178–201` · `app/chamados/juizes.py:240–252,863–866` · `app/config/settings/base.py:94` |
| **`perguntas_por_disputa`, `batidas`, `ch.explicacao`, C7 e ordem** | O montador grava os mapas em memória. `None` pede carga ao explicador e `[]` representa carga vazia. O explicador produz a projeção e delega fechamento a `pode_fechar`. O modal lê resumo e itens, e `desenlace` lê também o resultado e o indicador de gravação. A8 foi atendido no caminho externo: a carga externa e a avulsa usam `(data_evento, pk)`. A carga própria do fio segue por `id`, e o explicador preserva a ordem recebida. `app/chamados/services/fio.py:302–336,358–370,445–464,565–571` · `app/chamados/services/explicador.py:27,215–231,255` · `app/chamados/models.py:2038–2044` · `app/chamados/services/desenlace.py:62–83` · `app/templates/chamados/partials/modal_fio.html:479–490` |
| **Escritas laterais da ação e do GET** | O POST delega a reabertura, o nascimento da conversa e a transição do chamado às portas existentes. Depois do bloco de estado, anexa nota e dispara push e auditoria. O GET mantém a chamada a `marcar_lidas`, que grava o carimbo de leitura consumido pelo serializador. A reabertura do chamado pode recusar ou redirecionar pelas guardas próprias. `app/chamados/services/acoes_disputa.py:284–325` · `app/chamados/models.py:1428–1508,2388–2423,3105–3113` · `app/chamados/services/nota.py:75–109,126–133` · `app/core/auditoria.py:8–26` · `app/api/views.py:1031–1032,1105–1118` |

## Catracas e checklist

- **`REGISTRO`, `LINHAS_REGISTRADAS`, B1/B2 e `testes_sem_relogio` conferem.** Rodei os dois censos estáticos em memória sobre ambas as árvores. O `.date()` que atribuía `_d0` saiu, e o detector mediu B1 **78 → 77**, B2 **191 → 190**, derivações **81 → 80** e pareadores **9 → 9**. Registro, linhas, composição e `CLASSIFICAR` bateram nos dois lados. A lista de relógio bateu integralmente com o detector, **452 → 451**, após a troca para data UTC fixa no teste. O detector B1/B2 é lexical e essa baixa não prova a semântica da janela. `43d0f921c/app/chamados/services/explicador.py:77` · `app/chamados/services/explicador.py:79–84,152–161` · `app/core/medida_turno_do_par.py:197–228,426–444` · `app/core/tests/test_medida_turno_do_par.py:111–112,548–575` · `app/core/tests/test_selo_teste_sem_relogio.py:24–45,58–74` · `app/core/tests/testes_sem_relogio.txt:128–132` · `app/chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:31–34`
- **Segundo juiz, fonte única e segundo escritor.** C4, C6, C7 e C21 continuam nas autoridades registradas. A eleição REST em dicionário foi substituída pelo seletor do fio. Os recortes de A3 e a separação entre eleição e ancoragem na API ainda produzem respostas diferentes nos casos acima. As mutações persistentes acrescentadas ao fluxo passam pelas portas existentes. `app/core/juizes.py:292–313` · `app/chamados/services/fio.py:145–175,232–244,727–747` · `app/api/views.py:1016–1029` · `app/chamados/services/acoes_disputa.py:281–300`
- **Relógio, dois significados, ordem e `except`.** As chamadas novas de `localtime(ts)` e `make_aware` convertem valores fornecidos. A conversa continua tomando o dia civil na porta existente. O campo com duas semânticas relevantes é `data_evento`, conforme o discriminador `conversa`. A inversão de trava está no bloqueio 4. O `except ValueError` já existia e foi movido para dentro do `atomic`. A mudança relevante no tratamento de falhas é a carga externa ter ficado fora do `except` por cartão. `app/chamados/services/explicador.py:152–174` · `app/chamados/models.py:3105–3113` · `app/chamados/juizes.py:339–343` · `43d0f921c/app/chamados/services/acoes_disputa.py:264–271` · `app/chamados/services/acoes_disputa.py:268–296` · `app/chamados/services/fio.py:358–370,445–464`
- **Mordida dos REDs.** R3 exige a maior PK no empate e a cláusula SQL com `id DESC`, cobrindo estaticamente a retirada ou inversão do desempate. A8 exige a ordem visível por data e PK. R4 passou a acusar explicação suprimida e crescimento no cenário pendente. Os cenários que escapam aos REDs de A4, API e R4 estão nos bloqueios 2, 3 e 6. Resultados dos mutantes [nao verificado]. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198–225,304–331,337–369` · `app/api/tests/test_chamados_v2_destino.py:62–102`

## 30/11 13:45 · sessao eb7a3b644779 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

## 1. De onde vem a frase

A frase padrão vem da matriz de **status** no próprio JS. `ja_registrada` mostra “Essa batida já estava registrada” e `ignorada_intervalo` mostra “Não registramos esta batida. Você bateu há pouco.” Esse ramo usa apenas `status` e `mensagem`. A sugestão exibida antes do toque vem de `proximo_tipo_de`, o juiz registrado que os kernels também consultam para a batida ao vivo. Na confirmação `ok`, a tela valida o tipo e o timestamp devolvidos, usa o tipo para a cor e exibe `mensagem` como texto. [bater_ponto_v2.html:160](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:160) [triagem_batida.py:193](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/triagem_batida.py:193) [core/juizes.py:217](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/core/juizes.py:217) [api/views.py:556](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views.py:556) [api/views_core.py:542](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views_core.py:542)

## 2. Duas cascas

O teste rende o mesmo template e executa o mesmo JS com ambas as cascas, substituindo `base.html` no loader. Na rota real, `/ponto/bater-v2/?app=1` recebe `base_tpl=base_app.html` pelo processador de contexto, mas o template estende `base.html` literalmente. As duas bases têm o bloco `content`, `pwa.js` e `_dialogo.html`, que fornece o toast. `_js_cobranca.html` e `_copiloto.html` ficam só em `base.html`. A matriz está no próprio template de batida. [test_camera_alternativa_previa.py:144](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_camera_alternativa_previa.py:144) [ponto/urls.py:12](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/urls.py:12) [ponto/views.py:379](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/views.py:379) [context_processors.py:194](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/core/context_processors.py:194) [bater_ponto_v2.html:1](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:1) [base.html:20](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:20) [base.html:336](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:336) [base.html:388](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:388) [base.html:432](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:432) [base_app.html:20](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base_app.html:20) [base_app.html:94](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base_app.html:94) [base_app.html:145](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base_app.html:145)

## 3. Escritores e leitores

- **`ok`**. Os dois kernels escrevem o envelope com `batida.tipo` e chamam `mensagem_batida_registrada` com o timestamp da batida em hora local. **`ja_registrada`** usa `resposta_batida_existente` tanto no dedup da API quanto no reúso pela porta. **`ignorada_intervalo`** usa `resposta_se_colidiu`, que escreve o tipo da batida oposta identificada pela porta. A frase rica usa o mesmo catálogo nos três status. [api/views.py:527](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views.py:527) [api/views.py:781](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views.py:781) [api/views_core.py:513](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views_core.py:513) [api/views_core.py:775](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views_core.py:775) [resposta_batida.py:7](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:7) [resposta_batida.py:28](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:28) [resposta_batida.py:49](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:49)
- **Semântica no leitor.** Ausente, `""`, `null` e objeto têm o mesmo destino no v2. Para os dois status de aviso, cai na matriz. Para `ok`, cai em “Não foi possível confirmar”. Uma string só de espaços passa e pode deixar o aviso visualmente em branco. O `tipo` devolvido pertence à batida identificada pelo `id`, que na colisão é a oposta. O sincronizador PWA lê o JSON e baixa a pendência sem consultar `tipo` ou `mensagem`. Comportamento do APK e payloads em produção **[nao verificado]**. [bater_ponto_v2.html:165](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:165) [resposta_batida.py:32](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:32) [pwa.js:153](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/static/pwa.js:153)

## 4. Os 12 casos

São duas cascas × dois status × três formas de `mensagem`. Na execução em memória do leitor JS, **12/12 passaram com o trecho atual e 12/12 passaram com o trecho anterior do delta**. O anterior já mostrava as duas frases fixas. No mutante que manda `d.mensagem` direto ao aviso, **12/12 falharam**. No mutante que usa `d.mensagem || mensagemPadrao`, **só os 4 casos de objeto falharam**. Nenhum caso aceita texto visível vazio, pois o teste exige a frase exata. O smoke completo no Chromium fica **[nao verificado]**. Ele cria e apaga arquivos temporários. [bater_ponto_v2.html:169](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:169) [test_tela_diz_o_que_o_servidor_disse.py:165](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165) [test_tela_diz_o_que_o_servidor_disse.py:254](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254)

## Veredito — BLOQUEIA 5

1. **Segundo escritor e derivação paralela no POST legado.** Reproduzi a colisão com uma `E` às 18:02:30, retratada logo após a porta recusar a nova batida. Os kernels preservam `id=2`, `tipo=E` e a hora. O legado descarta o conflito, consulta de novo e devolve `id=null`, `tipo=null` e a frase genérica. No dedup antecipado, o legado também escreve `ja_registrada` só com `id`. [triagem_batida.py:667](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/triagem_batida.py:667) [triagem_batida.py:704](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/triagem_batida.py:704) [test_dedup_retratada_c2.py:255](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_dedup_retratada_c2.py:255)
2. **Teste sem mordida contra o código anterior.** Os 12 casos protegem a matriz contra sua remoção, mas ficam verdes com o leitor antigo que sempre ignorava a mensagem rica. [test_tela_diz_o_que_o_servidor_disse.py:254](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254)
3. **Relógio fora da borda na fila de flip.** A rodada captura `T`, mas cada fonte lê seu próprio `now()`. Um par com a segunda batida exatamente em `T − dias` entra pelo corte de `T` e some se a fonte rodar um microssegundo depois. [flip_auto.py:31](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:31) [flip_auto.py:116](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:116) [flip_auto.py:263](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:263)
4. **C6 aplica o horizonte depois de reduzir os atos.** Reproduzi em memória resposta em `T−1s`, validação em `T` e devolução em `T+1s`. Julgando em `T`, o código atual diz que a pergunta está viva. Com os atos recortados em `T`, a validação ainda vale e a pergunta está encerrada. [chamados/juizes.py:1479](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/juizes.py:1479) [chamados/juizes.py:1502](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/juizes.py:1502) [chamados/models.py:4568](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/models.py:4568)
5. **Leitura paralela da validação e dois significados na legenda.** Uma validação vigente na trilha com `validada_em` vazio fica fora da fila de recusas de flip. Na procedência, uma batida com só carimbo de materialização ganha a legenda “Resposta validada”. O delta volta a consultar colunas onde a leitura do ato distingue esses casos. [flip_auto.py:123](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:123) [chamados/models.py:3734](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/models.py:3734) [procedencia_batida.py:70](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/procedencia_batida.py:70)

## 30/11 13:43 · sessao a2725d2a8e1f · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 1 — o consumidor limita a fila ao `agora` da entrada, mas ainda pode lavrar com esse carimbo usando uma testemunha posterior.** A exclusão de dias na religação direta não alcança a retratação de chamados nem o reaponte que ela pode disparar. `app/chamados/reconciliador.py:1517–1525,1546–1557`, `app/chamados/rejuncao.py:138–158`, `app/chamados/models.py:413–427,465–479`, `app/chamados/services/fio.py:985–1001`.

### 1. Caminhos de escrita

| Caminho | Pode ler estado gravado depois de `agora`? |
|---|---|
| `rejuntar_perguntas_dos_eventos` | **A célula fica de fora** se a mesma consulta enxergar um evento posterior ainda pendente e com tentativas disponíveis para aquele colaborador e dia. **A lavra ainda pode ler testemunha posterior** para uma célula admitida. A busca da batida pelo slot filtra `timestamp`, sem teto em `Batida.criado_em`. `app/chamados/rejuncao.py:138–158`, `app/chamados/reconciliador.py:1416–1419`, `app/chamados/juizes.py:240–252,866–872`. |
| `rejuntar_celula_dos_vivos` | **Sim.** Busca a célula atual dos chamados vivos do colaborador, inclusive fora das datas do lote. Esse save grava a FK e `atualizado_em`. Os receivers de fechamento e de julgamento saem sem lavrar nesse save de chamado vivo com status igual. A FK pode ser usada pelas etapas seguintes do mesmo ato. `app/chamados/rejuncao.py:59–107`, `app/chamados/services/vinculos.py:65–66,93–102`, `app/chamados/signals.py:92–107,187–198`, `app/chamados/reconciliador.py:1546–1553`. |
| `retratar_perguntas_absolvidas_por_celula` | **Sim.** Relê a FK e o veredito atual da célula. O C6 recorta a sequência da pergunta, mas usa o veredito e a ata atuais. A chamada direta grava `materializada_em=agora` pela via `celula_absolveu`, com `lavrar_veredito=False` por padrão. O fechamento da disputa pode acionar o pai e chegar a `reconciliar`. `app/chamados/reconciliador.py:664–729,748–778,803–814`, `app/chamados/juizes.py:1509–1514,1526–1543,1561–1577`, `app/chamados/models.py:3481,3533,3576–3584`, `app/chamados/signals.py:24–48`. |
| `retratar_chamados_absolvidos_por_celula` | **Sim.** Varre os chamados de turno vivos do colaborador e consulta o veredito e os marcos atuais da célula, sem teto. A retratação chega a `reconciliar`, que herda o par do consumidor. Pode reapontar uma viva pelo gate, relavrar perguntas de destino em `_gravar_estado` ou chegar a `carimbar(..., lavrar_veredito=True)` pelo S128, também acionado pelo S143. `app/chamados/reconciliador.py:1141–1176,553–576,602–616`, `app/chamados/models.py:326–334,465–479,677–727`, `app/chamados/signals.py:113–119`, `app/chamados/services/disputa_emissao.py:2023–2043,2133–2159`. |
| `reapontar_resolvedora` | **Sim.** Com `religar_celula=True`, relê a pergunta e pode buscar a célula atual pela data, sem a exclusão da `rejuncao`. O C2 chama esse ramo. O gate de fechamento usa o ramo comum, que também chama `salvar_costura` se mudar o destino, mesmo sem ligar a célula. Em ambos, a lavra usa o par herdado e a busca do slot admite batida gravada depois dele. `app/chamados/services/fio.py:1064–1068,1098–1105,1136–1169,985–1001`, `app/chamados/reconciliador.py:1087–1100`, `app/chamados/models.py:465–472`, `app/chamados/juizes.py:240–252,866–869`. |

Há outras entradas para a mesma escrita. A retratação por premissa e o fechamento por lastro leem o estado corrente e chegam aos gates de fechamento acima. A fábrica relê as células atuais das datas do lote, pode chegar ao C2 pela emissão e pode chamar `salvar_costura` pelo reúso de `abrir`, inclusive via re-chaveamento. Essas leituras também podem incorporar estado posterior. `app/chamados/reconciliador.py:1643–1656`, `app/ponto/services/lastro.py:388–403`, `app/chamados/services/fabrica_da_celula.py:160–178,295–309`, `app/chamados/services/disputa_emissao.py:455–476`, `app/chamados/models.py:3259–3262,3318–3332,3364–3372`, `app/chamados/services/fio.py:1268–1277`.

### 2. Pergunta do dia excluído

Na religação direta, `celula is None` dá `continue` antes do juiz da lâmpada, da atribuição da FK e do save. A mesma pergunta sem FK fica fora do seletor de `retratar_perguntas_absolvidas_por_celula`. Ainda assim, pode ser reapontada pelo gate do chamado ou, se já carimbada e elegível, ter o carimbo desfeito pela fábrica no mesmo ato. A exclusão é local ao dicionário da religação. `app/chamados/rejuncao.py:130–158`, `app/chamados/reconciliador.py:757–778`, `app/chamados/models.py:370–377,392–427,465–472`, `app/chamados/services/fabrica_da_celula.py:148–156,213–216,304–308`, `app/chamados/services/relavra_via.py:238–250`.

### 3. Baixa e tentativas

- **`criado_em > agora`** fica fora de `lote` e de `ids`. O consumidor não dá baixa nem incrementa `tentativas` desse evento. Ele fica elegível no próximo ato cujo corte o inclua, se continuar pendente e com tentativas disponíveis. `app/chamados/reconciliador.py:1416–1419,1522–1534,1583–1600`.
- **`criado_em == agora`** é elegível pelo `lte` e não veta o dia pelo `gt`. Se for lido, recebe o tratamento normal do lote. Sucesso dá baixa com `processado_em=agora`, falha incrementa tentativa e adiamento sem falha mantém pendente. `app/chamados/rejuncao.py:142–146`, `app/chamados/reconciliador.py:1522–1528,1583–1593`.

### 4. Escritores e leitores

| Campo | Quem escreve e com qual relógio | Quem lê |
|---|---|---|
| `EventoCelula.criado_em` | `emitir_evento_celula` faz o `create` sem passar o campo. O `auto_now_add` carimba no INSERT, inclusive em eventos emitidos durante um ato do consumidor. Usa o relógio da criação da linha, que pode ser posterior ao `agora` do consumidor. `app/ponto/portas/celula.py:981–1002`, `app/escala/models.py:1871–1877`, `app/chamados/models.py:3676–3695`. | Consumidor, exclusão de dias na religação, métrica do pendente mais velho, vigia de hora que testa prazo no instante do último evento, ponta pequena e foto genérica. `app/chamados/reconciliador.py:1434–1438,1522–1525`, `app/chamados/rejuncao.py:142–146`, `app/ponto/services/vigia_de_hora.py:107–123`, `app/ponto/services/ponta_pequena.py:110–118`, `app/chamados/services/foto_e4b.py:247–252,269–273`. |
| `PerguntaDisputa.julgado_em` | `lavrar` atribui o campo e pode salvá-lo diretamente. `salvar_costura`, `carimbar` com relavra e `relavra_via` persistem o valor calculado pela mesma função. `desfazer_lavra_em_memoria` restaura a foto na instância. No consumidor, os caminhos acima usam o par da entrada. A lavra avulsa lê o próprio relógio, inclusive no cron de stale. O backfill tem atribuição própria com `now()` na entrada do comando e persiste pela porta de lote. `app/chamados/veredito_lavrado.py:237–296`, `app/chamados/services/fio.py:985–1001`, `app/chamados/models.py:3506–3523,3576–3587`, `app/chamados/services/relavra_via.py:114–128`, `app/chamados/management/commands/lavrar_perguntas_stale.py:57–60,86–89`, `app/chamados/management/commands/backfill_veredito_lavrado.py:94–106,138–146`. | `esta_stale` e `relogio_virou`, usados pela tarefa do dia e pelo auditor. A varredura do raio-X também lê a coluna diretamente. `foto_da_lavra`, a foto genérica e a foto de reversão do passivo guardam o valor. `app/chamados/veredito_lavrado.py:107–116,213–234,287–296`, `app/chamados/services/tarefa_do_dia.py:485–489`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1185–1195`, `app/chamados/services/raiox.py:31–48`, `app/chamados/services/foto_e4b.py:247–252,272–273`, `app/chamados/services/passivo_validado.py:67–88`. |

### 5. Checklist

- **Segundo juiz e segundo escritor.** O delta usa o C6 e o juiz da lâmpada existentes, com escrita pela porta de costura. A exclusão nova é uma seleção do outbox. A atribuição avulsa do backfill já está na cópia, fora do consumidor. `app/core/juizes.py:298`, `app/chamados/rejuncao.py:123–158`, `app/chamados/services/fio.py:985–1001`, `app/chamados/management/commands/backfill_veredito_lavrado.py:133–146`.
- **Relógio fora da borda e campo com dois significados.** A lavra do consumidor herda o par da borda. A inconsistência é usar `julgado_em` como instante da lavra e como corte para aceitar o resultado histórico, embora a testemunha possa vir depois. `EventoCelula.criado_em` registra a criação da linha. A baixa tem campo próprio. `app/chamados/reconciliador.py:1517–1518,1537,1581–1593`, `app/chamados/models.py:2941–2946`, `app/chamados/veredito_lavrado.py:213–234,262–283`, `app/escala/models.py:1871–1877`.
- **Derivação paralela.** Persiste a divergência do laudo anterior. Com validação às 10h, devolução às 12h, coluna zerada e corte às 11h, a face SQL elimina a validação antes do corte. A leitura usada pelo C6 corta a sequência primeiro e conserva a validação. O selo citado compara as duas faces sem passar `agora`. `app/chamados/models.py:3800–3830,4666–4702`, `app/chamados/juizes.py:1509–1514`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:179–201`.
- **Testes e travas.** Por inspeção, o primeiro RED acusa a retirada do filtro da fila e o segundo acusa a retirada da exclusão do dia. As duas retratações, o lastro e a fábrica estão simulados, então os REDs deixam passar o cenário abaixo. A consulta nova entra depois de `trava_na_ordem(colab.pk)`. É uma leitura da célula com subconsulta do outbox, sem novo `select_for_update`. O `.exists()` anterior é a triagem das candidatas. Execução dos REDs, SQL e concorrência real [nao verificado]. `app/chamados/tests/test_os6_consumidor_horizonte_memoria.py:41–46,74–99,107–149`, `app/chamados/rejuncao.py:130–148`, `app/chamados/models.py:3023–3051`.

**Cenário concreto do bloqueio.** Às 10:00, o consumidor tem um evento elegível para o dia de uma pergunta de hora sem FK de célula, com resposta vigente e carimbo anterior pela via `declaracao`. Ela ainda está viva pelo C6 e aponta para um chamado de turno. Às 10:01, ficam visíveis uma batida com horário de ponto **09:30**, no slot da pergunta, e a célula que absolve o dia, com seu evento posterior. A religação direta pula o dia. Se o chamado ainda está vivo e há outro credor vivo compatível do mesmo dia, a retratação lê a célula nova e o gate reaponta a pergunta para esse credor. `salvar_costura` pode então gravar `sim` com `julgado_em=10:00`. Uma consulta às **10:00:30** pode aceitar essa lavra, pois o marco histórico exclui a batida criada às 10:01. Cenário derivado do código. Ocorrência em produção [nao verificado]. `app/chamados/rejuncao.py:138–158`, `app/chamados/juizes.py:1531–1543,2370–2386,240–252,866–869`, `app/chamados/models.py:413–427,465–479,2068–2074,4320–4323`, `app/chamados/reconciliador.py:1141–1176`, `app/chamados/services/fio.py:1151–1162,991–1001`, `app/chamados/veredito_lavrado.py:163–179,213–234,262–283`, `app/chamados/services/tarefa_do_dia.py:485–489`.

## 30/11 13:40 · sessao 746298c4d636 · E4C-F5-82-FALTA · construtor · origem=Code

`fechada_em` usa uma data fixa, e `le_relogio_solto` retornou `0`. (`app/chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:33`, `app/core/tests/test_selo_teste_sem_relogio.py:32`)  
Diff da linha 131 de `app/core/tests/testes_sem_relogio.txt`: `-chamados/tests/test_reabrir_disputa_admin_sem_aberta.py`.  
O diff total contra `55fd45e56` mostrou `1 file changed, 1 deletion(-)`. (`app/core/tests/testes_sem_relogio.txt:131`)  
RED antes da remoção, estado que o mutante restaura ao recolocar a linha: `FAILED (failures=1)` em `test_a_lista_so_encolhe`. (`app/core/tests/test_selo_teste_sem_relogio.py:74`)  
Selo inteiro após a remoção: `Ran 3 tests in 5.151s` → `OK`. Usei `unittest.TestCase` em memória porque `django.test` não estava disponível. (`app/core/tests/test_selo_teste_sem_relogio.py:18`)

## 30/11 13:34 · sessao 1ecd7c398111 · RESOLVER-PASSA-NA-FRENTE · sonda · origem=Code

Usei a saída raspada anexada. O wrapper executa a sonda antes de incluir a saída no pedido. Uma nova execução nesta sessão fica [nao verificado]. [bin/codex_pergunta.sh:792](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:792) [bin/codex_pergunta.sh:824](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:824)

O anexo contém a tabela abaixo e nenhum erro literal. O código de saída da execução fica [nao verificado]. [bin/codex_pergunta.sh:824](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:824)

```text
Empresa | Fonte | Situação | Evidência | Estado atual | Via gravada | N
2 | Chamado | Atraso | — | — | — | 0
2 | Chamado | Saída antecipada | — | — | — | 0
2 | Chamado | Atestado | explícito | aberto | — | 15
2 | Chamado | Atestado | explícito | em_analise | — | 2
2 | Chamado | Atestado | explícito | fechado | admin | 2
2 | Chamado | Atestado | explícito | fechado | cascade | 3
2 | Chamado | Atestado | explícito | resolvido | sistema | 52
2 | Chamado | Declaração de comparecimento | explícito | resolvido | sistema | 3
2 | Chamado | Esquecimento com hora | indício | aberto | — | 1122
2 | Chamado | Esquecimento com hora | indício | em_analise | — | 258
2 | Chamado | Esquecimento com hora | indício | fechado | admin | 22
2 | Chamado | Esquecimento com hora | indício | fechado | cascade | 140
2 | Chamado | Esquecimento com hora | indício | resolvido | sistema | 1964
2 | Chamado | Batida duplicada/indevida | indício | aberto | — | 13
2 | Chamado | Batida duplicada/indevida | indício | resolvido | sistema | 3
2 | Chamado | Intervalo | — | — | — | 0
2 | Chamado | Falta justificada | — | — | — | 0
2 | Chamado | Falta injustificada | — | — | — | 0
2 | Chamado | Troca de folga/jornada | indício | em_analise | — | 1
2 | Chamado | Escala x jornada praticada | indício | fechado | cascade | 2
2 | Chamado | Escala x jornada praticada | indício | registrado | — | 185
2 | Chamado | Trabalho em folga/feriado | indício | resolvido | sistema | 1
2 | Chamado | Decisão de HE | indício | em_analise | — | 2
2 | Chamado | Sem classificação | — | aberto | — | 250
2 | Chamado | Sem classificação | — | fechado | admin | 60
2 | Chamado | Sem classificação | — | fechado | cascade | 35
2 | Chamado | Sem classificação | — | registrado | — | 23
2 | Chamado | Sem classificação | — | resolvido | admin | 10
2 | Chamado | Sem classificação | — | resolvido | sistema | 576
2 | Chamado | Total de registros | — | aberto | — | 1400
2 | Chamado | Total de registros | — | em_analise | — | 260
2 | Chamado | Total de registros | — | fechado | admin | 84
2 | Chamado | Total de registros | — | fechado | cascade | 180
2 | Chamado | Total de registros | — | registrado | — | 208
2 | Chamado | Total de registros | — | resolvido | admin | 10
2 | Chamado | Total de registros | — | resolvido | sistema | 2598
2 | Pergunta | Atraso | — | — | — | 0
2 | Pergunta | Saída antecipada | — | — | — | 0
2 | Pergunta | Atestado | explícito | resolvida | ausencia_dia | 27
2 | Pergunta | Declaração de comparecimento | — | — | — | 0
2 | Pergunta | Esquecimento com hora | explícito | resolvida | celula_absolveu | 11
2 | Pergunta | Esquecimento com hora | explícito | resolvida | declaracao | 293
2 | Pergunta | Esquecimento com hora | explícito | resolvida | fato_ocupado | 1
2 | Pergunta | Esquecimento com hora | explícito | resolvida | paridade_recusada | 10
2 | Pergunta | Esquecimento com hora | explícito | respondida | — | 96
2 | Pergunta | Esquecimento com hora | indício | pendente | celula_absolveu | 2
2 | Pergunta | Esquecimento com hora | indício | pendente | — | 2095
2 | Pergunta | Esquecimento com hora | indício | resolvida | adesao | 1
2 | Pergunta | Esquecimento com hora | indício | resolvida | admin_decidiu | 193
2 | Pergunta | Esquecimento com hora | indício | resolvida | ausencia_dia | 66
2 | Pergunta | Esquecimento com hora | indício | resolvida | celula_absolveu | 1264
2 | Pergunta | Esquecimento com hora | indício | resolvida | chamado_encerrado | 7
2 | Pergunta | Esquecimento com hora | indício | resolvida | completude_turno | 8
2 | Pergunta | Esquecimento com hora | indício | resolvida | fantasma | 232
2 | Pergunta | Esquecimento com hora | indício | resolvida | sem_turno_aberto | 13
2 | Pergunta | Esquecimento com hora | indício | respondida | admin_decidiu | 1
2 | Pergunta | Esquecimento com hora | indício | respondida | — | 80
2 | Pergunta | Batida duplicada/indevida | — | — | — | 0
2 | Pergunta | Intervalo | explícito | pendente | celula_absolveu | 2
2 | Pergunta | Intervalo | explícito | pendente | — | 1976
2 | Pergunta | Intervalo | explícito | resolvida | admin_decidiu | 154
2 | Pergunta | Intervalo | explícito | resolvida | ausencia_dia | 16
2 | Pergunta | Intervalo | explícito | resolvida | celula_absolveu | 1344
2 | Pergunta | Intervalo | explícito | resolvida | chamado_encerrado | 1
2 | Pergunta | Intervalo | explícito | resolvida | declaracao | 173
2 | Pergunta | Intervalo | explícito | resolvida | paridade_recusada | 12
2 | Pergunta | Intervalo | explícito | respondida | admin_decidiu | 2
2 | Pergunta | Intervalo | explícito | respondida | celula_absolveu | 1
2 | Pergunta | Intervalo | explícito | respondida | — | 281
2 | Pergunta | Falta justificada | — | — | — | 0
2 | Pergunta | Falta injustificada | explícito | resolvida | ausencia_dia | 22
2 | Pergunta | Troca de folga/jornada | — | — | — | 0
2 | Pergunta | Escala x jornada praticada | indício | pendente | celula_absolveu | 10
2 | Pergunta | Escala x jornada praticada | indício | pendente | — | 86
2 | Pergunta | Escala x jornada praticada | indício | resolvida | admin_decidiu | 1
2 | Pergunta | Escala x jornada praticada | indício | resolvida | celula_absolveu | 1030
2 | Pergunta | Escala x jornada praticada | indício | resolvida | completude_turno | 31
2 | Pergunta | Escala x jornada praticada | indício | resolvida | declaracao | 23
2 | Pergunta | Escala x jornada praticada | indício | respondida | — | 66
2 | Pergunta | Trabalho em folga/feriado | — | — | — | 0
2 | Pergunta | Decisão de HE | — | — | — | 0
2 | Pergunta | Sem classificação | — | pendente | celula_absolveu | 4
2 | Pergunta | Sem classificação | — | pendente | — | 40
2 | Pergunta | Sem classificação | — | resolvida | celula_absolveu | 63
2 | Pergunta | Sem classificação | — | resolvida | declaracao | 24
2 | Pergunta | Sem classificação | — | respondida | — | 11
2 | Pergunta | Sem classificação | — | sem_fio/pendente | — | 2
2 | Pergunta | Sem classificação | — | validada | — | 1
2 | Pergunta | Total de registros | — | pendente | celula_absolveu | 18
2 | Pergunta | Total de registros | — | pendente | — | 4197
2 | Pergunta | Total de registros | — | resolvida | adesao | 1
2 | Pergunta | Total de registros | — | resolvida | admin_decidiu | 348
2 | Pergunta | Total de registros | — | resolvida | ausencia_dia | 82
2 | Pergunta | Total de registros | — | resolvida | celula_absolveu | 3712
2 | Pergunta | Total de registros | — | resolvida | chamado_encerrado | 8
2 | Pergunta | Total de registros | — | resolvida | completude_turno | 39
2 | Pergunta | Total de registros | — | resolvida | declaracao | 513
2 | Pergunta | Total de registros | — | resolvida | fantasma | 232
2 | Pergunta | Total de registros | — | resolvida | fato_ocupado | 1
2 | Pergunta | Total de registros | — | resolvida | paridade_recusada | 22
2 | Pergunta | Total de registros | — | resolvida | sem_turno_aberto | 13
2 | Pergunta | Total de registros | — | respondida | admin_decidiu | 3
2 | Pergunta | Total de registros | — | respondida | celula_absolveu | 1
2 | Pergunta | Total de registros | — | respondida | — | 534
2 | Pergunta | Total de registros | — | sem_fio/pendente | — | 2
2 | Pergunta | Total de registros | — | validada | — | 1
3 | Chamado | Atraso | — | — | — | 0
3 | Chamado | Saída antecipada | — | — | — | 0
3 | Chamado | Atestado | explícito | aberto | — | 2
3 | Chamado | Atestado | explícito | resolvido | sistema | 5
3 | Chamado | Declaração de comparecimento | — | — | — | 0
3 | Chamado | Esquecimento com hora | indício | aberto | — | 219
3 | Chamado | Esquecimento com hora | indício | em_analise | — | 94
3 | Chamado | Esquecimento com hora | indício | fechado | cascade | 8
3 | Chamado | Esquecimento com hora | indício | resolvido | sistema | 401
3 | Chamado | Batida duplicada/indevida | indício | aberto | — | 2
3 | Chamado | Intervalo | — | — | — | 0
3 | Chamado | Falta justificada | — | — | — | 0
3 | Chamado | Falta injustificada | — | — | — | 0
3 | Chamado | Troca de folga/jornada | — | — | — | 0
3 | Chamado | Escala x jornada praticada | indício | registrado | — | 25
3 | Chamado | Trabalho em folga/feriado | — | — | — | 0
3 | Chamado | Decisão de HE | — | — | — | 0
3 | Chamado | Sem classificação | — | aberto | — | 60
3 | Chamado | Sem classificação | — | fechado | cascade | 2
3 | Chamado | Sem classificação | — | registrado | — | 4
3 | Chamado | Sem classificação | — | resolvido | admin | 3
3 | Chamado | Sem classificação | — | resolvido | sistema | 156
3 | Chamado | Total de registros | — | aberto | — | 283
3 | Chamado | Total de registros | — | em_analise | — | 94
3 | Chamado | Total de registros | — | fechado | cascade | 10
3 | Chamado | Total de registros | — | registrado | — | 29
3 | Chamado | Total de registros | — | resolvido | admin | 3
3 | Chamado | Total de registros | — | resolvido | sistema | 562
3 | Pergunta | Atraso | — | — | — | 0
3 | Pergunta | Saída antecipada | — | — | — | 0
3 | Pergunta | Atestado | explícito | resolvida | ausencia_dia | 6
3 | Pergunta | Declaração de comparecimento | — | — | — | 0
3 | Pergunta | Esquecimento com hora | explícito | resolvida | celula_absolveu | 8
3 | Pergunta | Esquecimento com hora | explícito | resolvida | declaracao | 52
3 | Pergunta | Esquecimento com hora | explícito | resolvida | paridade_recusada | 1
3 | Pergunta | Esquecimento com hora | explícito | respondida | — | 43
3 | Pergunta | Esquecimento com hora | indício | pendente | — | 335
3 | Pergunta | Esquecimento com hora | indício | resolvida | admin_decidiu | 28
3 | Pergunta | Esquecimento com hora | indício | resolvida | ausencia_dia | 7
3 | Pergunta | Esquecimento com hora | indício | resolvida | celula_absolveu | 282
3 | Pergunta | Esquecimento com hora | indício | resolvida | chamado_encerrado | 7
3 | Pergunta | Esquecimento com hora | indício | resolvida | completude_turno | 2
3 | Pergunta | Esquecimento com hora | indício | resolvida | fantasma | 47
3 | Pergunta | Esquecimento com hora | indício | resolvida | sem_turno_aberto | 1
3 | Pergunta | Esquecimento com hora | indício | respondida | admin_decidiu | 1
3 | Pergunta | Esquecimento com hora | indício | respondida | — | 35
3 | Pergunta | Batida duplicada/indevida | — | — | — | 0
3 | Pergunta | Intervalo | explícito | pendente | — | 361
3 | Pergunta | Intervalo | explícito | resolvida | admin_decidiu | 14
3 | Pergunta | Intervalo | explícito | resolvida | ausencia_dia | 1
3 | Pergunta | Intervalo | explícito | resolvida | celula_absolveu | 319
3 | Pergunta | Intervalo | explícito | resolvida | chamado_encerrado | 1
3 | Pergunta | Intervalo | explícito | resolvida | declaracao | 45
3 | Pergunta | Intervalo | explícito | resolvida | paridade_recusada | 2
3 | Pergunta | Intervalo | explícito | respondida | — | 90
3 | Pergunta | Falta justificada | — | — | — | 0
3 | Pergunta | Falta injustificada | explícito | resolvida | ausencia_dia | 2
3 | Pergunta | Troca de folga/jornada | — | — | — | 0
3 | Pergunta | Escala x jornada praticada | indício | pendente | celula_absolveu | 19
3 | Pergunta | Escala x jornada praticada | indício | pendente | — | 13
3 | Pergunta | Escala x jornada praticada | indício | resolvida | celula_absolveu | 180
3 | Pergunta | Escala x jornada praticada | indício | resolvida | declaracao | 5
3 | Pergunta | Escala x jornada praticada | indício | respondida | — | 10
3 | Pergunta | Trabalho em folga/feriado | — | — | — | 0
3 | Pergunta | Decisão de HE | — | — | — | 0
3 | Pergunta | Sem classificação | — | pendente | — | 2
3 | Pergunta | Sem classificação | — | resolvida | celula_absolveu | 7
3 | Pergunta | Sem classificação | — | resolvida | declaracao | 2
3 | Pergunta | Sem classificação | — | respondida | — | 21
3 | Pergunta | Sem classificação | — | sem_fio/pendente | — | 1
3 | Pergunta | Total de registros | — | pendente | celula_absolveu | 19
3 | Pergunta | Total de registros | — | pendente | — | 711
3 | Pergunta | Total de registros | — | resolvida | admin_decidiu | 42
3 | Pergunta | Total de registros | — | resolvida | ausencia_dia | 8
3 | Pergunta | Total de registros | — | resolvida | celula_absolveu | 796
3 | Pergunta | Total de registros | — | resolvida | chamado_encerrado | 8
3 | Pergunta | Total de registros | — | resolvida | completude_turno | 2
3 | Pergunta | Total de registros | — | resolvida | declaracao | 104
3 | Pergunta | Total de registros | — | resolvida | fantasma | 47
3 | Pergunta | Total de registros | — | resolvida | paridade_recusada | 3
3 | Pergunta | Total de registros | — | resolvida | sem_turno_aberto | 1
3 | Pergunta | Total de registros | — | respondida | admin_decidiu | 1
3 | Pergunta | Total de registros | — | respondida | — | 199
3 | Pergunta | Total de registros | — | sem_fio/pendente | — | 1
4 | Chamado | Atraso | — | — | — | 0
4 | Chamado | Saída antecipada | — | — | — | 0
4 | Chamado | Atestado | explícito | aberto | — | 1
4 | Chamado | Atestado | explícito | resolvido | sistema | 2
4 | Chamado | Declaração de comparecimento | — | — | — | 0
4 | Chamado | Esquecimento com hora | indício | aberto | — | 18
4 | Chamado | Esquecimento com hora | indício | em_analise | — | 3
4 | Chamado | Esquecimento com hora | indício | fechado | cascade | 19
4 | Chamado | Esquecimento com hora | indício | resolvido | sistema | 56
4 | Chamado | Batida duplicada/indevida | — | — | — | 0
4 | Chamado | Intervalo | — | — | — | 0
4 | Chamado | Falta justificada | — | — | — | 0
4 | Chamado | Falta injustificada | — | — | — | 0
4 | Chamado | Troca de folga/jornada | — | — | — | 0
4 | Chamado | Escala x jornada praticada | indício | registrado | — | 5
4 | Chamado | Escala x jornada praticada | indício | resolvido | sistema | 1
4 | Chamado | Trabalho em folga/feriado | — | — | — | 0
4 | Chamado | Decisão de HE | — | — | — | 0
4 | Chamado | Sem classificação | — | aberto | — | 7
4 | Chamado | Sem classificação | — | fechado | cascade | 1
4 | Chamado | Sem classificação | — | registrado | — | 3
4 | Chamado | Sem classificação | — | resolvido | sistema | 29
4 | Chamado | Total de registros | — | aberto | — | 26
4 | Chamado | Total de registros | — | em_analise | — | 3
4 | Chamado | Total de registros | — | fechado | cascade | 20
4 | Chamado | Total de registros | — | registrado | — | 8
4 | Chamado | Total de registros | — | resolvido | sistema | 88
4 | Pergunta | Atraso | — | — | — | 0
4 | Pergunta | Saída antecipada | — | — | — | 0
4 | Pergunta | Atestado | — | — | — | 0
4 | Pergunta | Declaração de comparecimento | — | — | — | 0
4 | Pergunta | Esquecimento com hora | explícito | resolvida | declaracao | 4
4 | Pergunta | Esquecimento com hora | explícito | respondida | — | 2
4 | Pergunta | Esquecimento com hora | indício | pendente | celula_absolveu | 1
4 | Pergunta | Esquecimento com hora | indício | pendente | — | 6
4 | Pergunta | Esquecimento com hora | indício | resolvida | admin_decidiu | 24
4 | Pergunta | Esquecimento com hora | indício | resolvida | celula_absolveu | 28
4 | Pergunta | Esquecimento com hora | indício | resolvida | completude_turno | 1
4 | Pergunta | Esquecimento com hora | indício | resolvida | fantasma | 16
4 | Pergunta | Esquecimento com hora | indício | respondida | — | 4
4 | Pergunta | Batida duplicada/indevida | — | — | — | 0
4 | Pergunta | Intervalo | explícito | pendente | — | 19
4 | Pergunta | Intervalo | explícito | resolvida | admin_decidiu | 42
4 | Pergunta | Intervalo | explícito | resolvida | celula_absolveu | 43
4 | Pergunta | Intervalo | explícito | resolvida | declaracao | 10
4 | Pergunta | Intervalo | explícito | resolvida | paridade_recusada | 2
4 | Pergunta | Intervalo | explícito | respondida | — | 12
4 | Pergunta | Falta justificada | — | — | — | 0
4 | Pergunta | Falta injustificada | — | — | — | 0
4 | Pergunta | Troca de folga/jornada | — | — | — | 0
4 | Pergunta | Escala x jornada praticada | indício | resolvida | admin_decidiu | 2
4 | Pergunta | Escala x jornada praticada | indício | resolvida | celula_absolveu | 7
4 | Pergunta | Escala x jornada praticada | indício | respondida | — | 1
4 | Pergunta | Trabalho em folga/feriado | — | — | — | 0
4 | Pergunta | Decisão de HE | — | — | — | 0
4 | Pergunta | Sem classificação | — | resolvida | celula_absolveu | 3
4 | Pergunta | Total de registros | — | pendente | celula_absolveu | 1
4 | Pergunta | Total de registros | — | pendente | — | 25
4 | Pergunta | Total de registros | — | resolvida | admin_decidiu | 68
4 | Pergunta | Total de registros | — | resolvida | celula_absolveu | 81
4 | Pergunta | Total de registros | — | resolvida | completude_turno | 1
4 | Pergunta | Total de registros | — | resolvida | declaracao | 14
4 | Pergunta | Total de registros | — | resolvida | fantasma | 16
4 | Pergunta | Total de registros | — | resolvida | paridade_recusada | 2
4 | Pergunta | Total de registros | — | respondida | — | 19
```

**Totais por situação**

Somei `N` por situação, empresa e fonte a partir do anexo. Os totais por desfecho estão nas linhas `Total de registros` da saída. [bin/codex_pergunta.sh:824](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:824)

| Situação | 2 Chamado | 2 Pergunta | 3 Chamado | 3 Pergunta | 4 Chamado | 4 Pergunta |
|---|---:|---:|---:|---:|---:|---:|
| Atraso | 0 | 0 | 0 | 0 | 0 | 0 |
| Saída antecipada | 0 | 0 | 0 | 0 | 0 | 0 |
| Atestado | 74 | 27 | 7 | 6 | 3 | 0 |
| Declaração de comparecimento | 3 | 0 | 0 | 0 | 0 | 0 |
| Esquecimento com hora | 3506 | 4373 | 722 | 849 | 96 | 86 |
| Batida duplicada/indevida | 16 | 0 | 2 | 0 | 0 | 0 |
| Intervalo | 0 | 3962 | 0 | 833 | 0 | 128 |
| Falta justificada | 0 | 0 | 0 | 0 | 0 | 0 |
| Falta injustificada | 0 | 22 | 0 | 2 | 0 | 0 |
| Troca de folga/jornada | 1 | 0 | 0 | 0 | 0 | 0 |
| Escala x jornada praticada | 187 | 1247 | 25 | 227 | 6 | 10 |
| Trabalho em folga/feriado | 1 | 0 | 0 | 0 | 0 | 0 |
| Decisão de HE | 2 | 0 | 0 | 0 | 0 | 0 |
| Sem classificação | 954 | 145 | 225 | 33 | 40 | 3 |
| **Soma das situações** | **4744** | **9776** | **981** | **1950** | **145** | **227** |
| **Soma das linhas `Total de registros`** | **4740** | **9727** | **981** | **1942** | **145** | **227** |

Os totais pelos critérios F1 e F2 da auditoria ficam [nao verificado]. O código exige, respectivamente, chamado vivo sem pergunta viva e pergunta viva não materializada em disputa fechada de colaborador ativo. [auditar_invariantes_chamados.py:1748](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/app/chamados/management/commands/auditar_invariantes_chamados.py:1748) [auditar_invariantes_chamados.py:1794](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/app/chamados/management/commands/auditar_invariantes_chamados.py:1794)

## 30/11 13:34 · sessao ca7c6fd0492e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Apliquei a opção A do brief na cópia. Os dois contraexemplos falharam no HEAD, passaram com a cura e voltaram a falhar com o mutante combinado. A execução com PostgreSQL e a ocorrência em produção ficam [nao verificado]. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:42`

### Cura e diff

1. O consumidor só admite eventos com `criado_em <= agora`. O limite é inclusivo e usa o instante capturado na borda. `chamados/reconciliador.py:1517` `chamados/reconciliador.py:1522`
2. Um evento elegível pode apontar para uma célula atualizada depois da entrada. A consulta da religação exclui os dias do colaborador com evento pendente posterior. A célula e seu evento são gravados no mesmo `atomic`. `chamados/rejuncao.py:138` `ponto/portas/celula.py:994`
3. A opção A restringe a leitura antes da costura. A lavra usa o relógio do ato e o juiz existente. O diff acrescenta **0 `except`**, **0 leituras de relógio** e **0 juízes**. `chamados/rejuncao.py:149` `chamados/services/fio.py:985` `chamados/veredito_lavrado.py:262`

O diff está em [reconciliador.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/reconciliador.py:1522), [rejuncao.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/rejuncao.py:138), [test_os6_relogio_memoria.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/tests/test_os6_relogio_memoria.py:304) e no [novo teste de regressão](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/tests/test_os6_consumidor_horizonte_memoria.py:42). [nao verificado]

```bash
git diff -- chamados/reconciliador.py chamados/rejuncao.py chamados/tests/test_os6_relogio_memoria.py
git diff --no-index -- /dev/null chamados/tests/test_os6_consumidor_horizonte_memoria.py
```

### RED, GREEN e mutantes

| Rodada | Saída resumida |
|---|---|
| RED no HEAD `f75961342` | `2 testes, 2 falhas, 0 erros`. A religação gravou `sim` com `julgado_em=10:00`, anterior à testemunha das `10:01`. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:133` |
| GREEN | `Ran 20 tests … OK`. O evento posterior ficou pendente no primeiro ato. No segundo, a religação gravou `sim` às `10:02` e `esta_stale` devolveu `False`. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:137` |
| Mutante da fila | Removi `.filter(criado_em__lte=agora)`. Os dois testes falharam porque o ato consumiu dois eventos. `chamados/reconciliador.py:1522` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:137` |
| Mutante da religação | Removi `.exclude(data__in=dias_posteriores)`. O teste com evento elegível do mesmo colaborador e dia voltou a gravar às `10:00` com testemunha das `10:01`. `chamados/rejuncao.py:146` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:45` |
| Mutante combinado | Removi ambos os filtros. Os dois testes voltaram a falhar pelo mesmo motivo do HEAD. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:133` |

Comando do GREEN:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest -v \
  chamados.tests.test_os6_consumidor_horizonte_memoria \
  chamados.tests.test_os6_relogio_memoria
```

Comando do RED e dos mutantes em memória:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import subprocess
import unittest
from chamados.tests.e4_catracas import FONTES_MUTADAS, fonte_real

fila = 'chamados/reconciliador.py'
celula = 'chamados/rejuncao.py'
cortes = {
    fila: '.filter(criado_em__lte=agora)',
    celula: '\n                   .exclude(data__in=dias_posteriores)',
}
modulo = 'chamados.tests.test_os6_consumidor_horizonte_memoria'

for modo, arquivos in (
    ('HEAD', (fila, celula)), ('fila', (fila,)),
    ('celula', (celula,)), ('fila+celula', (fila, celula)),
):
    FONTES_MUTADAS.clear()
    for arquivo in arquivos:
        if modo == 'HEAD':
            fonte = subprocess.check_output(['git', 'show', 'HEAD:app/' + arquivo], text=True)
        else:
            fonte = fonte_real(arquivo)
            assert fonte.count(cortes[arquivo]) == 1
            fonte = fonte.replace(cortes[arquivo], '', 1)
        FONTES_MUTADAS[arquivo] = fonte
    print(modo, flush=True)
    unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.loadTestsFromName(modulo))
PY
```

### Testes de chamados [nao verificado]

A rodada ampliada executou **359 testes em 24 arquivos**, com **353 aprovados, 0 falhas de asserção e 6 erros de importação do Django**, reproduzidos no HEAD. Outros **183 módulos** ficaram bloqueados na importação por Django ou `freezegun`. Entre eles estão `test_c20_juiz3_outbox.py`, `test_e4c_f5_guarda_reconciliador.py`, `test_selo_rejuncao_celula.py` e `test_selo_lavrado_orfaos.py`. Os 5 testes estruturais de `test_e1_v15e_contrato_de_saida.py` passaram em execução isolada por AST. `requirements.txt:13` `requirements.txt:43` `chamados/tests/test_e1_v15e_contrato_de_saida.py:178`

Arquivos executados na rodada ampliada, sob `chamados/tests/`:

```text
test_bug_par_sem_banco.py                 test_e1_fila_v2_2_recusa.py
test_e1_fila_v2_2_trava.py                test_e3_c8c_sem_banco.py
test_e3_catraca_respondedores.py          test_e3_degrau_dono_e_porta.py
test_e3_pendentes_app.py                   test_e3_r3_c14_sem_banco.py
test_e3_r3_c5_sem_banco.py                test_e3_r3_c6_sem_banco.py
test_e3_r3_c7_sem_banco.py                test_e3_tarefa_admin_sem_banco.py
test_e4_c20.py                            test_e4_expand.py
test_e4b_c4v11_memoria.py                 test_e4b_c4v7_memoria.py
test_e4b_c6_memoria.py                    test_e4b_classe_e_memoria.py
test_e4c_f5_selo_chamada.py               test_e4c_f6f7_c14_lei3_pela_leitura.py
test_os6_consumidor_horizonte_memoria.py  test_os6_relogio_memoria.py
test_raiz_disputa_col265.py               test_raiz_disputa_costura.py
```

### Quem lê `julgado_em` e `janela_expira_em`

- `esta_stale` lê os dois campos. `relogio_virou` compara a expiração com o dia local. A tarefa do dia e o auditor S6 consultam `esta_stale`. `chamados/veredito_lavrado.py:107` `chamados/veredito_lavrado.py:224` `chamados/services/tarefa_do_dia.py:489` `chamados/management/commands/auditar_invariantes_chamados.py:1192`
- A varredura do raio-X lê os dois campos e abastece o comando de relavra. `chamados/services/raiox.py:34` `chamados/management/commands/lavrar_perguntas_stale.py:60`
- A foto usada para desfazer uma lavra e a foto de reversão do passivo leem os dois campos. O backfill compara `janela_expira_em` e também atribui `julgado_em` antes da gravação em lote. `chamados/veredito_lavrado.py:289` `chamados/models.py:3569` `chamados/services/passivo_validado.py:69` `chamados/services/passivo_validado.py:88` `chamados/management/commands/backfill_veredito_lavrado.py:135`

**Commit pendente.** As permissões da cópia deixam `.git` somente leitura. Mensagem preparada: [nao verificado]

```text
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=chamados/reconciliador.py:1517, testemunha=escala/models.py:1874 e ponto/portas/celula.py:994, RED=chamados/tests/test_os6_consumidor_horizonte_memoria.py:42, quem-mais-le=chamados/veredito_lavrado.py:224 e chamados/services/raiox.py:34 e chamados/services/tarefa_do_dia.py:489 e chamados/management/commands/auditar_invariantes_chamados.py:1192, juizes novos=0, padrao=juiz unico
```

## 30/11 13:31 · sessao 8d73a1723e45 · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

## 1. JÁ FAZ

**“Resolver dia” hoje fica na grade do calendário e no drawer de diagnóstico.** O juiz oferece o menu para dia passado, anterior à competência corrente, sem pergunta viva e com status `falta`, `irregular`, `aberto` ou `sem_certidao`. A grade também exige `regularizar_batida`. O juiz decide a oferta do **menu inteiro**. Dentro dele, aparecem **Trabalhou no horário da escala**, **Não trabalhou (falta)**, **Justificado** com os tipos vigentes exceto `falta`, e **Cobrar este dia**, que chama outra view para emitir a cobrança pelo cartório. O POST `veredito_celula_view` aceita dia ou lote e confere permissão, data e veredito. A oferta calculada para o dia e o motivo do DP ficam fora dessa validação. (`app/colaboradores/services/calendario.py:94`, `app/colaboradores/services/calendario.py:117`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/colaboradores/views.py:2028`, `app/templates/ponto/partials/_veredito_dia.html:17`, `app/ponto/views.py:3521`, `app/chamados/services/cobrar_dia.py:39`)

**A cascata comum tem três limites.** O despachante tenta encerrar as perguntas de fato vivas **do dia inteiro**, grava `admin_decidiu` e o ato `silencio`, tenta reconciliar os chamados pelos gates e lavra o veredito humano quando há célula. A nota vai para o chamado que efetivamente reconciliou. A API do app monta seu histórico a partir das perguntas ainda vivas pelo C6, de modo que essa trilha persistida ainda não entrega o histórico com **“resolvido pelo DP: \<motivo\>”**. Na folha, o veredito humano pode tirar a retenção desse dia, mas a elegibilidade continua sendo de `classificar_export` e do portão do TXT. (`app/ponto/services/veredito_celula.py:136`, `app/ponto/services/veredito_celula.py:176`, `app/ponto/services/veredito_celula.py:348`, `app/chamados/services/pergunta_no_app.py:45`, `app/api/views.py:2539`, `app/folha/export.py:1086`, `app/folha/export.py:1409`, `app/folha/porta_export.py:873`)

| Situação | Porta existente e onde a cascata chega |
|---|---|
| **F1 · Entrada atrasada / saída antecipada** | `lancar_ausencia` → `criar_ausencia` aceita minutos nos tipos parciais. `atraso` e `saida_antecipada` são tipos sem abono. Para abono, o efeito vem do tipo aprovado e da cobertura. A parcial paga com período abate só a ponta coberta. A 8069 recebe a soma residual de atraso e saída antecipada. A célula é rejulgada e a ausência que muda insumo vence a projeção. **Para aí como ato integrado**. O menu tem **sem porta** para combinar ponta, período e abono integral/parcial com fecho seletivo de pergunta/chamado. (`app/ponto/views.py:2576`, `app/ponto/catalogo/ausencias.py:86`, `app/ponto/services/ausencia.py:338`, `app/ponto/services/credito_parcial.py:15`, `app/ponto/motor_calculo_v2.py:1264`, `app/ponto/signals.py:148`, `app/ponto/services/ausencia.py:154`, `app/folha/export.py:463`) |
| **F1 · Atestado** | `criar_ausencia`, `anexar_documento` e `decidir` já existem. Sem anexo no fluxo normal que exige documento, nasce `aguardando_documento`. Anexar passa a `aguardando_decisao`. O escape `ATESTADO` já cria ausência pelo fluxo da pergunta. O chamado próprio da ausência fica aberto enquanto ela espera e a decisão aciona o fecho pelo fato. O aprovado entra na cobertura e na projeção. **Para na integração com o menu**. `Justificado` pede criação já aprovada, sem enviar documento ou ID de registro existente. Vincular documento já existente pelo menu: **sem porta**. (`app/ponto/services/ausencia.py:832`, `app/ponto/services/ausencia.py:926`, `app/ponto/services/ausencia.py:1005`, `app/ponto/services/ausencia.py:1057`, `app/chamados/services/materializacao.py:1170`, `app/chamados/services/materializacao.py:1190`, `app/ponto/services/veredito_celula.py:336`) |
| **F1 · Declaração de comparecimento** | Mesmas portas de ausência, com `declaracao` abonável e parcial. `decidir` também recebe o período. A cobertura parcial com período deixa o restante exigível. O chamado próprio acompanha a decisão e a folha usa o abono e o desconto residual. `declaracao` está fora da seleção 8932. **Para antes de um ato seletivo no menu**, que só envia o tipo e tenta fechar o fio do dia inteiro. (`app/ponto/catalogo/ausencias.py:96`, `app/ponto/catalogo/ausencias.py:290`, `app/ponto/services/ausencia.py:1057`, `app/chamados/services/materializacao.py:60`, `app/ponto/signals.py:255`, `app/ponto/services/veredito_celula.py:180`, `app/ponto/services/veredito_celula.py:342`) |
| **F1 · Esquecimento com horário informado** | `validar_pergunta` → `_materializar_uma` julga e planta a marcação pela resposta. Para saída informada em justificativa, há também `aprovar_justificativa_dp` e `materializar_saida_dp`. A marcação recompõe a célula e entra nas rubricas normais. A pergunta aplicada e o destino podem fechar por lastro, e o pai depende de C7. **Fecha o fato quando o plantio passa**. Para em recusa, espera de materialização ou outra pendência. `Trabalhou` usa marcos da escala ou a geometria da pausa, sem campo de horário informado. (`app/chamados/services/validacao.py:711`, `app/chamados/services/validacao.py:820`, `app/chamados/services/materializacao.py:626`, `app/chamados/services/materializacao.py:1348`, `app/chamados/services/materializacao.py:2150`, `app/ponto/services/justificativa.py:179`, `app/ponto/services/justificativa.py:451`, `app/ponto/services/veredito_celula.py:274`) |
| **F1 · Batida duplicada/indevida** | A grade tem `retratar` → `retratar_batida`, por marcação, com motivo. Preserva a linha, grava a retratação, tira a marca da apuração e dispara rejulgamento, reconciliação e recálculo. O efeito nas rubricas e no export vem dessa reapuração. **Para no rejulgamento do lastro**. A porta não dá quitação geral do fio. Há também `flip_tipo`, que altera o tipo na própria linha com trilha de antes/depois. Para duas marcas já gravadas, proximidade sozinha não é o ato de retratação. Na entrada de uma **nova** marcação, a cópia ainda reaproveita a de mesmo tipo em até 60 s. (`app/templates/colaboradores/partials/_calendario_grade.html:134`, `app/ponto/services/retratar_humano.py:146`, `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:287`, `app/ponto/signals.py:137`, `app/ponto/signals.py:211`, `app/ponto/services/flip_batida.py:37`) |
| **F1 · Intervalo** | `Trabalhou` pode completar pausas da escala. `validar_pergunta` também trata saída/volta por marco e pode aplicar o par. **Fecha o fato quando a aplicação passa**. Divergência entre hora declarada e a que seria gravada, paridade e K6 podem parar o plantio. A apuração tem rubrica de intrajornada. Entrada e saída batidas com furo **só** da pausa têm a exceção própria de retenção. (`app/ponto/services/veredito_celula.py:47`, `app/ponto/services/veredito_celula.py:274`, `app/chamados/services/validacao.py:663`, `app/chamados/services/materializacao.py:751`, `app/chamados/services/materializacao.py:826`, `app/folha/export.py:462`, `app/folha/export.py:1424`) |
| **F1 · Falta justificada / injustificada** | `Justificado` e `Faltou` → `criar_ausencia` com tipo escolhido ou `falta`, aprovado, mais a cascata comum. **Fecha célula e chamado no caso simples de falta** coberto pelo teste. Sobreposição, folga lançada ou falta em dia sem jornada podem barrar. O efeito é do catálogo. Ausência que desconta alimenta o bloco de falta do TXT conforme rubrica cadastrada. A que abona alimenta minutos próprios. Existe seletor de dias para 8932, mas `montar_linhas_export` emite os eventos usuais e o bloco de falta, sem chamar esse seletor. A projeção da ausência é invalidada e a elegibilidade é reavaliada. (`app/ponto/services/veredito_celula.py:336`, `app/ponto/tests/test_veredito_celula.py:71`, `app/ponto/precedencia.py:508`, `app/ponto/precedencia.py:536`, `app/folha/export.py:169`, `app/folha/export.py:193`, `app/folha/export.py:835`, `app/ponto/services/fechamento.py:1182`) |
| **F2 · Troca de folga/jornada** | `trocar_plantao` já edita o par com duas cartas e motivo. Cedente vira folga sem desconto, substituto vira trabalho normal. `editar_dia` rejulga, recalcula e encaminha a cobrança para reavaliação. **Fecha a edição do par**, com rollback se um lado falha. Para na reavaliação do fio e da folha. No menu, **sem porta** para confirmar o par. (`app/ponto/portas/celula.py:677`, `app/ponto/portas/celula.py:688`, `app/ponto/portas/celula.py:714`, `app/ponto/portas/celula.py:404`, `app/templates/ponto/partials/_veredito_dia.html:17`) |
| **F2 · Escala x jornada praticada** | `executar_vinculo` corrige cadastro e regenera as células. `editar_dia` corrige a previsão de um dia. A nova previsão dispara rejulgamento, recálculo e rejunção. **Para no rejulgamento**. A pergunta e o chamado seguem o próprio lastro e a folha ainda pode reter por `cadastro_zero`. No menu, **sem porta** para corrigir vínculo ou jornada praticada. (`app/colaboradores/services/vinculo.py:170`, `app/colaboradores/services/vinculo.py:323`, `app/ponto/portas/celula.py:579`, `app/ponto/portas/celula.py:404`, `app/folha/export.py:1077`, `app/templates/ponto/partials/_veredito_dia.html:17`) |
| **F2 · Trabalho em folga/feriado e decisão de HE** | O espelho oferece **Decidir HE deste dia** → `decidir_he`. Em dia sem previsto, as batidas permanecem e o motor publica a pendência da L-097. A decisão vigente libera ou mantém o bloqueio dos minutos, relavra a folha e pode retirar a pendência do portão de HE. As rubricas distinguem HE e folga trabalhada. **Pode fechar a pendência de HE do dia**. Pergunta e chamado ficam fora desse ato. Há uma porta distinta, `feriado_vira_trabalho_view` → `editar_dia`, para mudar a **previsão** de feriado que a célula dizia ser folga. No menu, **sem porta** própria para decidir HE ou trabalho em folga/feriado. (`app/templates/ponto/espelho.html:189`, `app/ponto/motor_calculo_v2.py:1587`, `app/ponto/portas/he.py:195`, `app/ponto/portas/he.py:229`, `app/folha/export.py:453`, `app/folha/porta_export.py:873`, `app/ponto/views.py:3627`, `app/templates/ponto/partials/_veredito_dia.html:17`) |

## 2. ATRAVESSA

Casos de matriz abaixo são **respostas esperadas pela regra da cópia**. Execução dos casos nesta sessão [nao verificado].

| Guarda | Cadastro, batidas, ato e resposta esperada |
|---|---|
| **Competência entregue, F6 e `GUARDA_COMPETENCIA` 09** | Empresa com corte 21, dia 31/08, jornada prevista, entrada batida e saída faltante. Com mensal 09 aprovado/exportado, plantar saída manual ou inverter tipo é recusado por F6. Com TXT vigente na 09, validar metade de intervalo encontra K6 pelo **dia do fato** e preserva a pergunta. Editar o DNA ou trocar um plantão encontra a guarda da lavra. Já retratar ou decidir HE pode gravar o ato, mas o recálculo da 09 é barrado para a empresa que entregou. `Faltou`/`Justificado` entram pela criação de ausência, que retirou a recusa por período fechado. Portanto, o POST atual não oferece um veto único para todos esses atos. (`app/ponto/janelas.py:75`, `app/ponto/registro_batida.py:154`, `app/ponto/services/flip_batida.py:37`, `app/chamados/services/materializacao.py:826`, `app/folha/export.py:661`, `app/ponto/portas/celula.py:598`, `app/ponto/services/ausencia.py:364`, `app/ponto/services/fechamento.py:37`, `app/ponto/services/fechamento.py:1688`, `app/ponto/portas/he.py:215`) |
| **C7 por pergunta** | Jornada com saída e retorno da pausa faltantes. O DP valida e materializa só a saída final. O destino pode reconciliar pelo lastro, mas uma irmã viva, ou uma resposta sem veredito, segura a disputa e pode segurar o pai. A conversa fica fora da seleção direta de `fechar_o_fio_do_dia`. A pausa tem testemunha própria. (`app/chamados/models.py:2038`, `app/chamados/models.py:718`, `app/chamados/juizes.py:1547`, `app/chamados/services/materializacao.py:2150`, `app/ponto/services/veredito_celula.py:178`) |
| **Escritores** | Escala 08–17, pausa 12–13, batidas E 08:01 e S 12:02. `Trabalhou` pode gravar só as duas faltantes por `registrar_batida`. `flip_tipo` passa a mudança de tipo a `anotar`, e `retratar_batida` grava o carimbo de retratação por essa mesma porta. `lavrar_veredito` escreve veredito/via/hora/status da célula, e `editar_dia` escreve DNA/previsão. `criar_ausencia` cria e `mudar_estado` transiciona ausência. `validar_pergunta` é a porta do ato de validação, `carimbar_identidade` grava o trio da materialização pela porta do carimbo, `DecisaoPergunta.registrar` grava a sequência e `_gravar_estado` grava o estado do chamado. (`app/ponto/tests/test_veredito_celula.py:45`, `app/ponto/services/flip_batida.py:44`, `app/ponto/registro_batida.py:287`, `app/ponto/portas/celula.py:587`, `app/ponto/portas/celula.py:1069`, `app/ponto/services/ausencia.py:262`, `app/ponto/services/ausencia.py:955`, `app/chamados/services/validacao.py:711`, `app/chamados/models.py:213`, `app/chamados/models.py:3569`, `app/chamados/models.py:4386`) |
| **ABONO** | Previsto 07–19, E 08:00 e S 17:00. Aprovar parcial paga 17–19 zera os 120 min de saída antecipada e mantém os 60 min de atraso na 8069. Os minutos abonados têm campo próprio, separado dos realizados e das horas trabalhadas. (`app/ponto/tests/test_abono_parcial_abate_a_ponta.py:159`, `app/folha/export.py:463`, `app/ponto/services/fechamento.py:1182`, `app/ponto/services/dia_pago.py:509`, `app/ponto/services/dia_pago.py:959`) |
| **`DecisaoHE`** | Folga com previsto zero e E 06:30/S 12:00. O DP com `autorizar_he` decide o dia, com motivo ao autorizar. `_gravar` persiste estado, minutos da decisão, autor, origem, motivo e trilha. Repetir decisão vigente igual é idempotente. Autorização libera os 330 min do caso. A saída do portão depende da decisão vigente e da configuração da empresa. (`app/ponto/tests/test_he100_dia_sem_previsto.py:55`, `app/ponto/tests/test_he100_dia_sem_previsto.py:83`, `app/ponto/portas/he.py:44`, `app/ponto/portas/he.py:110`, `app/ponto/portas/he.py:175`, `app/ponto/portas/he.py:195`, `app/folha/porta_export.py:696`) |
| **L-097** | Dia 07–19 com janela de HE e E 06:40/S 19:00. Sem decisão ou com `nao`, apura 720 min. Autorizado, apura 740 min. O veredito `Trabalhou` tem caminho próprio de batidas e célula e não escreve `DecisaoHE`. (`app/ponto/tests/test_janela_he_saida.py:224`, `app/ponto/tests/test_janela_he_saida.py:247`, `app/ponto/services/veredito_celula.py:318`, `app/ponto/services/veredito_celula.py:351`, `app/ponto/portas/he.py:206`) |
| **B2b** | Pergunta de intervalo de dia entregue, batidas e resposta preservadas, tentativa de carimbar. Com coletor ligado e sem cerca, a porta devolve `RETIDA` antes de escrever. Dia indecidível também pode ser retido. Com cerca ativa, a tentativa vetada desfaz o ato pelo savepoint. O coletor nasce desligado. `fechar_o_fio_do_dia` chama a porta de identidade, mas acrescenta “pergunta fechada” sem conferir seu retorno. (`app/chamados/tests/test_e4c_b2b_f0_espinha.py:298`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:314`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:330`, `app/chamados/services/fio.py:1544`, `app/chamados/services/fio.py:1662`, `app/chamados/services/fio.py:1696`, `app/ponto/services/veredito_celula.py:200`) |

## 3. QUANTO SE USA

A sonda usa **30 datas locais incluindo hoje**. A safra de chamados é por `criado_em`. A de perguntas de fato é por `data_evento`, o dia do evento. Assim, a sonda de perguntas mede fatos datados no recorte, não emissões no recorte. O desfecho é uma foto atual de estado e via. Uma linha pode contribuir para mais de uma situação, e **Total de registros** conta cada linha uma vez. A consulta usa a empresa atual do colaborador. (`app/chamados/models.py:56`, `app/chamados/models.py:64`, `app/chamados/models.py:79`, `app/chamados/models.py:2724`, `app/chamados/models.py:2736`, `app/chamados/models.py:2864`, `app/chamados/models.py:3348`, `app/colaboradores/models.py:321`)

| Situação | Mapeamento usado na sonda |
|---|---|
| **Atraso, saída antecipada, declaração e falta justificada** | Chamado `ausencia_colab`, subcategoria `atraso`, `saida_antecipada`, `declaracao` ou `abono`. Para abono de atraso/saída, o código do chamado, sozinho, não separa a ponta nem integral/parcial. Pergunta dedicada [nao verificado]. (`app/chamados/models.py:56`, `app/ponto/services/ausencia.py:805`, `app/ponto/catalogo/ausencias.py:86`, `app/ponto/services/ausencia.py:483`) |
| **Atestado e falta injustificada** | Mesmo emissor, subcategorias `atestado`, `atestado_inss`, `atestado_medico` e `falta`. Na pergunta, respostas estruturadas `ATESTADO` e `FALTA_DIA`, sobre a leitura composta. Isso conta a declaração, e o estado/via informa o desfecho da pergunta. (`app/chamados/models.py:2750`, `app/chamados/models.py:4701`, `app/ponto/services/ausencia.py:815`, `app/ponto/migrations/0057_a4_backfill_pendente.py:30`, `app/chamados/services/materializacao.py:1190`) |
| **Esquecimento com hora e intervalo** | Chamado de furo ou regularização é indício de esquecimento. Justificativa vinculada `esqueci_entrada`/`esqueci_saida` com `saida_informada` é sinal explícito. Na pergunta, motivos de entrada/saída com resposta de hora são explícitos, e sem hora são indícios. Intervalo usa `intervalo_pendente` no chamado e `intervalo_saida`/`intervalo_volta` na pergunta. (`app/chamados/models.py:81`, `app/ponto/models.py:119`, `app/ponto/models.py:149`, `app/ponto/models.py:176`, `app/api/views.py:1971`, `app/chamados/catalogo/modulos.py:103`, `app/chamados/catalogo/modulos.py:151`, `app/chamados/catalogo/motivos.py:33`, `app/chamados/catalogo/motivos.py:47`, `app/chamados/juizes.py:1887`) |
| **Duplicada/indevida, troca, trabalho em folga/feriado e HE** | `batida_duplicada`, `batida_errada`, `troca_turno`, `folga_trabalhada` e `hora_extra` são tipos de justificativa que podem aparecer vinculados ao chamado ou em sua subcategoria. São indícios do assunto. Par-relâmpago e cluster também são indícios. Pergunta própria dessas decisões [nao verificado]. O ato de HE tem modelo próprio, fora desta contagem de chamados/perguntas. (`app/ponto/models.py:119`, `app/ponto/models.py:1289`, `app/api/views.py:1984`, `app/ponto/services/justificativa.py:409`, `app/chamados/catalogo/modulos.py:113`, `app/chamados/models.py:4220`) |
| **Escala x jornada praticada** | Indícios em chamados `regua_suspeita`, `geofence` e `batida_fora_escala_leve`, e em perguntas `colisao_escala` e `batida_fora_escala_grave`. Confirmação da divergência pelo DP [nao verificado]. (`app/chamados/catalogo/modulos.py:133`, `app/chamados/catalogo/modulos.py:164`, `app/chamados/catalogo/motivos.py:36`, `app/chamados/catalogo/motivos.py:41`) |

Uma transação PostgreSQL `READ ONLY` envolve as consultas no schema `juliani`. A tabela imprime apenas empresas, rótulos fixos ou de catálogo e contagens. Conferi a sintaxe em memória. Execução no shell Django e números de produção [nao verificado]. (`app/chamados/tests/cef_c3_sonda.py:16`, `app/chamados/catalogo/motor.py:93`, `app/chamados/models.py:40`, `app/chamados/models.py:2828`)

```python
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.motor import VIAS_ENCERRAMENTO
from chamados.juizes import declarou_hora, pergunta_respondida, pergunta_viva
from chamados.models import ChamadoColaborador as C, DecisaoPergunta as D, PerguntaDisputa as P
from ponto.models import Justificativa as J

empresas = (2, 3, 4)
atraso, saida, atestado, declaracao, esqueci, duplicada, intervalo, justificada, falta, troca, escala, folga, he = (
    'Atraso', 'Saída antecipada', 'Atestado', 'Declaração de comparecimento',
    'Esquecimento com hora', 'Batida duplicada/indevida', 'Intervalo',
    'Falta justificada', 'Falta injustificada', 'Troca de folga/jornada',
    'Escala x jornada praticada', 'Trabalho em folga/feriado', 'Decisão de HE',
)
situacoes = (atraso, saida, atestado, declaracao, esqueci, duplicada, i

[truncado em 20000 de 28329 caracteres]

## 30/11 13:25 · sessao 5a03306c7b51 · E4C-F5-82-FALTA · construtor · origem=Code

Removi apenas as duas entradas de `_explicar_validada`. A suite principal passou **35/35**. O C8c completo teve **8 testes OK e 1 erro de importação**, reproduzido também com o arquivo da base carregado em memória. [Registro](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:162) · [Teste de foto temporal](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_c8c_sem_banco.py:137) [nao verificado]

```diff
--- a/app/core/tests/test_medida_turno_do_par.py
+++ b/app/core/tests/test_medida_turno_do_par.py
@@ -184 +183,0 @@ REGISTRO
-                       ('chamados/services/explicador.py::_explicar_validada', 'B1'),
@@ -276 +274,0 @@ LINHAS_REGISTRADAS
-                       ('chamados/services/explicador.py::_explicar_validada', 'B1'): [77],
```

**B2.** O total bruto de B2 não tem catraca registrada no arquivo. A asserção de `CLASSIFICAR` confere `B2_menos_B1`, que ficou idêntico com 113 funções. O recenso mediu B2 **191 → 190** da revisão `43d0f921c` à cópia. Reinserir só `_d0` recuperou B2 = 191 e B1 = 78, confirmando a origem da queda. B2 não exigiu edição. `43d0f921c:app/chamados/services/explicador.py:77` · [Detector B1/B2](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/medida_turno_do_par.py:217) · [Totais registrados](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:111) · [CLASSIFICAR](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:570)

| Execução | Saída resumida |
|---|---|
| `turno red` | `Ran 35 tests`, rc 1. `REGISTRO` falhou com `mudou a identidade: revisar/registrar no MESMO commit`. `LINHAS_REGISTRADAS` falhou com `linhas mudaram: registrar no MESMO commit`. Ambos ainda listavam o sítio removido. `f018a9133:app/core/tests/test_medida_turno_do_par.py:560`, `:567` |
| `turno green` | `Ran 35 tests`, `OK`, rc 0, incluindo identidade, linhas e `CLASSIFICAR`. [Asserções](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:548) |
| `turno mutante` | `Ran 3 tests`, `FAILED (failures=3)`, rc 1. A catraca numérica e o selo C8c acusaram `81 not less than or equal to 80` e `derivacoes_de_dia SUBIU: derivacao nova; ler o juiz do turno`. O selo de linhas acusou `linhas mudaram: registrar no MESMO commit`. A única mutação foi reinserir `_d0 = _tz.localtime(ts).date()` em memória imediatamente antes de `_janela_da_vizinhanca(ts)`. [Sítio](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/explicador.py:79) · [Catraca](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:513) · [Linhas](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:565) · [Selo C8c](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_c8c_sem_banco.py:160) | [nao verificado]
| `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -v chamados.tests.test_e3_c8c_sem_banco` | `Ran 9 tests`, `FAILED (errors=1)`, rc 1. O selo de turno passou. O teste de foto temporal deu `ImportError: cannot import name 'transaction' from 'django.db'`. O apoio instala um `django.db` em memória sem `transaction`, que o serviço de trava importa. A execução com o arquivo de `f018a9133` em memória deu o mesmo resultado. [Selo](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_c8c_sem_banco.py:151) · [Apoio](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/e3_c8b_apoio.py:159) · [Importação](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/trava_do_colaborador.py:9) |

Para reproduzir a partir de `app/`, o comando abaixo lê a versão c4 do teste em memória no modo `red` e usa o carregamento sem Django documentado no próprio arquivo. [Comando documentado](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:28) [nao verificado]

```bash
turno() {
  PYTHONDONTWRITEBYTECODE=1 python3 -B - "$1" <<'PY'
import io
import sys
import unittest
from pathlib import Path
from subprocess import check_output
from unittest.mock import patch

mode = sys.argv[1]
path = Path('core/tests/test_medida_turno_do_par.py').resolve()
source = (check_output(['git', 'show', 'f018a9133:app/core/tests/test_medida_turno_do_par.py']).decode()
          if mode == 'red' else path.read_text())
ns = {'__file__': str(path), '__name__': 'suite_turno'}
exec(compile(source.replace('from django.test import SimpleTestCase',
                            'from unittest import TestCase as SimpleTestCase'), str(path), 'exec'), ns)
case = ns['CatracaTurnoDoParTest']
runner = unittest.TextTestRunner()
if mode == 'mutante':
    from chamados.tests.e4_catracas import FONTES_MUTADAS
    from chamados.tests.test_e3_c8c_sem_banco import C8cSemBanco

    rel = 'chamados/services/explicador.py'
    target = Path(rel).resolve()
    original = target.read_text()
    anchor = '        inicio_dia, fim_dia = _janela_da_vizinhanca(ts)\n'
    assert original.count(anchor) == 1
    mutant = original.replace(anchor, '        _d0 = _tz.localtime(ts).date()\n' + anchor, 1)
    FONTES_MUTADAS[rel] = mutant
    real_open = open

    def read(name, *args, **kwargs):
        if name == str(target):
            return io.StringIO(mutant)
        return real_open(name, *args, **kwargs)

    with patch('builtins.open', side_effect=read):
        result = runner.run(unittest.TestSuite([
            case('test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit'),
            case('test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit'),
            C8cSemBanco('test_selo_turno_sem_derivacao_nova'),
        ]))
else:
    result = runner.run(unittest.defaultTestLoader.loadTestsFromTestCase(case))
sys.exit(not result.wasSuccessful())
PY
}
turno red
turno green
turno mutante
```

**LEI-AKITA** — origem=`43d0f921c:app/chamados/services/explicador.py:77`, testemunha=`app/chamados/tests/test_e3_c8c_sem_banco.py:151`, RED=`f018a9133:app/core/tests/test_medida_turno_do_par.py:560` e `:567`, quem-mais-lê=`app/core/tests/test_medida_turno_do_par.py:548` e `:564`, juízes novos=0 (diff acima), padrão=n/a (instrumento).

## 30/11 13:20 · sessao ee29460add72 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Restaurei as frases da matriz conferida em `fd34afb9d:app/templates/ponto/bater_ponto_v2.html:172–173`. A v2 mostra a `mensagem` da API quando é uma string não vazia. Se vier ausente, vazia ou não textual, mostra “Não registramos esta batida. Você bateu há pouco.” para `ignorada_intervalo` e “Essa batida já estava registrada” para `ja_registrada`. [app/templates/ponto/bater_ponto_v2.html:182–187]

**RED → GREEN.** Executei as asserções do selo com `PYTHONDONTWRITEBYTECODE=1 python3 -`, alimentadas pelo JavaScript real em V8 com DOM dublê. Antes da cura, `rc=1`, com 12 falhas por texto vazio. Depois, `rc=0`, com as frases exatas nos 12 casos parametrizados para `base.html` e `base_app.html`, aviso em tela cheia, uma volta e zero enfileiramentos. [app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165–185,254–268] [nao verificado]

- **Mutante do aviso vazio.** Em memória, troquei a regra por `v2Aviso(d.mensagem)`. O novo RED falhou nos 12 casos por texto vazio, `rc=1`. [app/templates/ponto/bater_ponto_v2.html:182–187] [app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254–268]
- **Mutante do tipo do toque.** Em memória, troquei `v2Sucesso(d.tipo, d.mensagem)` por `v2Sucesso($('v2-tipo').value, d.mensagem)`. O RED de tipo oposto passou com a cura, `rc=0`, e falhou por cor invertida nos quatro casos do mutante, `rc=1`. [app/templates/ponto/bater_ponto_v2.html:178] [app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:206–215] [nao verificado]

O comando `PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_tela_diz_o_que_o_servidor_disse --settings=config.settings.ci` parou com `rc=1` na importação de `django.core`. O selo inteiro em Chromium nas duas cascas fica **[nao verificado]**. `bin/node_check.sh` ficou sem execução porque chama `docker exec`; o JavaScript inline passou na análise sintática em V8. [app/manage.py:11] [app/core/tests/test_smoke_chromium.py:104–125] [bin/node_check.sh:33–37] [app/templates/ponto/bater_ponto_v2.html:137–409]

**QUEM ESCREVE** — Os kernels UI e core emitem `status`, `tipo`, `timestamp` e `mensagem`. Os serializadores compartilhados montam os retornos de colisão e batida existente. [app/api/views.py:660–664,781–787] [app/api/views_core.py:651–655,775–781] [app/ponto/services/resposta_batida.py:28–42,61–72]

**QUEM LE** — `v2RespostaDoServidor` lê `status`, valida `tipo` e `timestamp` no `ok` e encaminha `mensagem` ao overlay. [app/templates/ponto/bater_ponto_v2.html:160–189]

**LEI-AKITA** — `origem=JSON dos kernels e matriz anterior`, `testemunha=selo de tela nas duas cascas`, `RED=test_RED_sem_motivo_restaura_matriz_nas_DUAS_cascas`, `quem-mais-le=PWA faz parse do 2xx e lê erro no 400`, `juizes novos=0`, `padrao=lampada`. [app/api/views.py:781–787] [app/templates/ponto/bater_ponto_v2.html:182–187] [app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254–268] [app/static/pwa.js:153–169]

## 30/11 13:19 · sessao 3e80417502ab · RAMO2-HERANCA-VAO · construtor · origem=Code

**PAROU.** A sonda em memória corrigiu os dois REDs do Partido, mas também lançou **240 min de HE50 em 14/06**, um dia comum fora da virada de 07 para 08/06. A régua `semanal_44` recebeu os 240 min da cobertura na semana de 08/06, passou de 2.640 para 2.880 min e lançou o excedente no último período de 14/06. A trava do brief impediu a escrita. `app` e `bin` ficaram com diff vazio, e o HEAD de `app` permaneceu em `3f691ecfc9b804392e54ccfef144d4398b06240d`. [Agrupamento e lançamento semanal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3370)

| Mudança fora da virada e do feriado | c15 | Sonda em memória | Ponto de leitura ou escrita |
|---|---:|---:|---|
| `minutos_extra` e `minutos_extra_50` do período das 15h de 14/06 | 0 min | 240 min | [Partido](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3390) |
| Alerta no mesmo período | Ausente | `HE semanal: 240min acima de 44h na semana de 08/06.` | `ponto/motor_calculo_v2.py:3397` |
| `horas_extra_50` no resultado mensal | 0 h | 4 h | `ponto/motor_calculo_v2.py:324`. O fechamento lê esse total em `ponto/services/fechamento.py:1179`. |
| `horas_extras_50` na linha de 14/06 preparada para a lavra do motor | 0 h | 4 h | [Lavra com ORM substituído em memória](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/dia_pago.py:198) |
| `total_extras` e `total_extras_50` no subtotal do espelho recortado a 14/06 | 0 h | 4 h | [Espelho](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/espelho.py:82) |
| `he_pontas_por_dia[14/06]` na alimentação do calculador | `[]` | `(15:00, 18:20, 240, 0)` | [Alimentação](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/alimentacao.py:101) |

O DIFF de frota das competências 10/11/12 por rubrica, a incidência desse caso em produção e os valores finais do oráculo ficam **[nao verificado]**.

### RED, GREEN e mutante

Usei os oito testes existentes do Partido com substitutos de Django e ORM. Na sonda, o turno partido anterior tinha fechamento confirmado na véspera e as duas pontas da cobertura coincidiam com as do novo turno geométrico. A entrada das 00:10 passou a publicar **11/06**, antes do agrupamento e da dobra. O mutante restaurou a atribuição incondicional de `_prev_dj` dentro do vão de seis horas. Voltaram o dia **10/06**, os **240 min de HE** no caso comum e os **0 min de HE100-feriado** no feriado. [Decisão](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2605) · [Agrupamento](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3158) · [Dobra](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:3296) · [REDs](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_motor_partido_dia_do_turno.py:77) [nao verificado]

```text
c15                 Ran 8 tests — FAILED (failures=2)
  linha 78          AssertionError: 240.0 != 0
  linha 82          AssertionError: 0.0 != 240
sonda em memória    Ran 8 tests — OK
mutante             Ran 8 tests — FAILED (failures=2)
  linha 78          AssertionError: 240.0 != 0
  linha 82          AssertionError: 0.0 != 240
```

- **RAMO2 inteiro em memória** — 31 testes, uma falha por asserção e zero erros, tanto na c15 quanto na sonda. O subcaso do PDF com entrada `22:00` e DNA `06:00` deu `5 != 0.0`. A fixture substitui `montar_dias` por um mock, e o PDF lê o subtotal entregue pelo espelho. [Mock](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:493) · [Asserção](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:507) · [Subtotal](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/relatorios/pdf_espelho.py:238) [nao verificado]
- **FERIADO-UM-JUIZ c4** — seis REDs sem banco verdes nas duas rodadas, incluindo a partição da rubrica e a borda 20/21. As duas lavras com ORM ficam **[nao verificado]**. [Partição](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz.py:957) · [Borda](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz.py:981) · [Lavras](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:543)

### Quem mais lê o dia publicado [nao verificado]

| Leitor | Valores que o código pode afetar |
|---|---|
| Base, Partido e Comercial | Seleção da jornada na janela, classificação de FT, crédito de aberto, faltas, abonos, DSR, intra, atraso, antecipada, HE e banco. `ponto/motor_calculo_v2.py:2646`, `:2665`, `:2733`, `:2795`, `:2855`, `:2910`, `:3158`, `:3183`, `:3243`, `:3299`, `:3533`, `:3652`, `:3670`, `:3695`. |
| Fechamento, FT e lavra | Composição por identidade, classificação da FT, rateio da dobra e rubricas de cada linha. `ponto/services/fechamento.py:478`, `:1194`, `:1426`, `:1483`. `ponto/calculador/regras.py:420`, `:434`. `ponto/services/dia_pago.py:151`, `:198`, `:250`, `:262`, `:276`. |
| Calculador | Dia dos pares, abertos, minutos fora da janela, pontas de HE, marcos, pontualidade, partição de FT e dobra normal. `ponto/calculador/alimentacao.py:73`, `:193`, `:239`, `:360`, `:529`. `ponto/calculador/periodo.py:592`. |
| Espelho, API e PDF | Subtotais e cards do espelho, horas por dia no app, subtotal e abertos do PDF. `ponto/services/espelho.py:84`, `:442`, `:466`. `api/views.py:1471`, `:1524`. `relatorios/pdf_espelho.py:241`, `:282`. |
| Conferência e DIFF | Horas do motor comparadas às lavradas por dia e mapa por instante de entrada. `folha/porta_export.py:106`, `:122`. `ponto/management/commands/diff_calculador.py:214`, `:225`. |

### Módulos de ponto

O runner Django parou antes de carregar os testes com `ModuleNotFoundError: No module named 'django.core'`. A rodada em memória incluiu os **89 módulos** com import de `motor_calculo_v2`. A lista usa o prefixo `ponto/tests/` e a extensão `.py`. [Entrada do runner](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/manage.py:11) [nao verificado]

**52 com `OK` na sonda**

```text
test_12x36_atraso_pela_autoridade  test_12x36_com_escala_noturna  test_a6_12x36_tolerancia
test_an_prorrogacao_sumula60  test_antecipada_intervalo_12x36  test_atraso_cross_midnight
test_banco_horas_art59  test_banco_horas_pergunta_ao_vinculo  test_campos_residuais
test_dia_da_jornada_e_legivel  test_dsr_reflexo_sumula172  test_factory_e_turno_partido_noturno
test_falta_abono_sumula172  test_he50_isolada  test_he_noturna_sumula264
test_horas_atraso  test_horas_trabalhadas  test_intervalo_universal
test_intra_suprimida_art71  test_l084_acusa_com_dia  test_l093_trabalhado_real
test_motor_comercial_dia_do_turno  test_motor_folga_pergunta_ao_vinculo  test_motor_partido_dia_do_turno
test_motor_partido_intervalo_pelo_juiz  test_motor_plantao_24x48  test_motor_pula_intra
test_motor_turno_partido  test_noturno_sitio_unico  test_perto_do_marco_e_o_mesmo_no_motor
test_plantao_dsr_sumula172  test_plantao_he_8a_hora  test_plantao_he_distribuicao
test_pontualidade_em_turno_aberto  test_regua_excedente  test_s125_selecao_periodo
test_s5b_regra_noturnas  test_s5b_regra_pontualidade  test_s5b_split_noturno_tem_um_dono
test_selo_l086_feriado_previsto_nao_dobra  test_sumula444  test_teto_pareamento_motor
test_tolerancia_he  test_turno_entrada_3h_suspeita_de_escala  test_turno_meia_noite_comercial
test_turno_meia_noite_zona5_partido  test_turno_partido_zona2  test_turno_partido_zona3
test_turno_partido_zona4  test_turno_partido_zona5  test_turno_partido_zona5_marco_pela_grade
test_v3_parei_p5_parte_menor_que_todo
```

**37 com falha ou erro na rodada em memória**

```text
test_abono_parcial_abate_a_ponta  test_auditoria  test_bug100_intra_da_autoridade
test_cl38d_hora_reduzida_12x36  test_comercial_he_marcos  test_composicao_de_fatias_e_total
test_e3_completa_o_marco_manda  test_e3_metade_intervalo_cadastrado  test_f0_conformidade
test_feriado_12x36_art59a  test_feriado_sem_limite_do_suprimido  test_feriado_sumula146
test_feriado_um_juiz  test_feriado_um_juiz_porta  test_filtro_do_marco_pelo_dia_da_jornada
test_intermitente  test_intra_tolerancia  test_janela_he_regra  test_janela_he_saida
test_l084_vence_o_t8  test_motor  test_motor_dna  test_motor_dna_m2  test_motor_dna_m3
test_motor_escala_marcos_do_dia  test_motor_pareia_pelo_dna  test_noturno_desconta_intervalo
test_o271_pontualidade_no_comercial  test_o280_bateria_da_lei  test_o68b_papel_da_ata_no_motor
test_prorrogacao_pos5h_por_cadastro  test_ramo2_heranca_vao  test_s5b_porta_unica
test_selo_motor_nao_pareia_pelo_tipo_gravado  test_sombra_c1_motor_feriado_injetado
test_tolerancia_excedente  test_turno_partido_zona5_marcos_do_vinculo
```

Certificação do Code e verificação do opus **[nao verificado]**.

**LEI-AKITA:** origem=`ponto/motor_calculo_v2.py::MotorBase.calcular_mes` (`:2605`), testemunha=`resultado.dia_da_jornada` (`ponto/motor_calculo_v2.py:1169`), RED=`ponto/tests/test_motor_partido_dia_do_turno.py:77` e `:80`, quem-mais-le=`ponto/motor_calculo_v2.py:3158`, `ponto/calculador/regras.py:434`, `ponto/services/dia_pago.py:198`, `ponto/services/espelho.py:442`, `api/views.py:1471`, `relatorios/pdf_espelho.py:282` e demais sítios da tabela, juizes novos=0, padrao=juiz unico.

## 30/11 13:17 · sessao f63bdb520271 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

BLOQUEIA 1

**BLOQUEIA — a religação pode gravar uma lavra anterior à própria testemunha.** O consumidor fixa `agora` antes de ler a fila. A fila também admite eventos criados depois desse instante, e a religação lê a célula e a lâmpada atuais. A resolução faz `salvar_costura` herdar o relógio do consumidor e gravar `julgado_em` com esse instante. [app/chamados/reconciliador.py:1416](/home/ronald/codex_ws/f759613429c8c86bf1255d413202fdaba0640e62/app/chamados/reconciliador.py:1416), `app/chamados/reconciliador.py:1517–1549`, `app/chamados/rejuncao.py:130–152`, `app/chamados/services/fio.py:985–1007`, `app/chamados/veredito_lavrado.py:262–281`.

Contraexemplo construído. O consumidor entra às **10:00**. Às **10:01**, chega uma batida com horário de ponto **09:30**, a lâmpada acende e a célula emite o evento. A pergunta de hora estava respondida e sem FK. Às **10:02**, a religação encontra a lâmpada acesa e a lavra pode usar a batida, pois a busca do slot filtra pelo horário de ponto. O merge grava `sim` com `julgado_em=10:00`. Uma consulta histórica às **10:00:30** pode aceitar essa lavra mesmo com a batida fora de `marcos_do_lote(ate=...)`. O main gravava `10:02`, que `esta_stale` rejeitaria nesse horizonte. O trecho da c29 no anexo seguia direto para a retratação, sem essa religação. A diferença de `julgado_em` foi reproduzida em memória com as duas funções reais e a testemunha simulada. Execução ponta a ponta e ocorrência em produção [nao verificado]. `app/ponto/portas/celula.py:994–1002`, `app/chamados/juizes.py:240–252`, `app/chamados/juizes.py:866–869`, `app/chamados/veredito_lavrado.py:163–179`, `app/chamados/veredito_lavrado.py:213–233`, `app/chamados/services/tarefa_do_dia.py:485–489`, main `app/chamados/veredito_lavrado.py:254–275`, `remerge.patch`, hunk de `app/chamados/reconciliador.py:1544`.

### Conferência dos hunks

| Hunk | Resultado |
|---|---|
| `app/chamados/models.py:3789` | Preserva o main com `desde` e a c29 com `hoje`/`agora`. `desde` restringe a existência de fonte vigente com `>=`. O veto da futura consulta as fontes vigentes originais com `> agora`. O par incompleto levanta `ValueError`. `app/chamados/models.py:3789–3813`, `app/core/relogio_ato.py:10–13`, `remerge.patch`, hunk de `app/chamados/models.py:3786`. |
| `app/chamados/models.py:3816` e `:3849` | Preserva os dois ramos, o desempate das linhas por `(ato_em, pk)` e o empate favorável ao passivo. `com_validacao_vigente` continua escolhendo o maior instante e o autor da fonte correspondente. `app/chamados/models.py:3816–3853`, main `app/chamados/models.py:3751–3787`. |
| `app/chamados/reconciliador.py:1547` | Conserva a ordem do main, com religação antes da retratação, e passa o par da c29 ao seletor, ao C6 e ao carimbo. A combinação expõe a religação ao descompasso do bloqueio acima. `app/chamados/reconciliador.py:664–707`, `app/chamados/reconciliador.py:1536–1549`, `remerge.patch`, hunk de `app/chamados/reconciliador.py:1544`. |
| `app/chamados/services/fio.py:985` e `:1140` | A costura conserva FK, trilha e acordar da origem do main. O reaponte conserva o par da c29 na colisão, na lavra e no save. O `with` interno repete o contexto já aberto no `atomic` externo. A leitura acrescentada em `salvar_costura` consulta a `ContextVar`. A leitura avulsa da hora e o `except` da lavra ficam na porta já existente. O efeito novo na religação direta é o bloqueio acima. `app/chamados/services/fio.py:985–1011`, `app/chamados/services/fio.py:1064–1091`, `app/chamados/services/fio.py:1136–1169`, `app/core/relogio_ato.py:16–39`, `app/chamados/veredito_lavrado.py:254–278`. |
| `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:202` | Preserva a âncora `hoje` da c29 e as duas saídas de reúso do main. Executei a catraca em memória. Cada âncora casou uma vez e cada mutante foi detectado. Os 18 testes OS6 em memória também passaram. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:191–221`, `app/chamados/models.py:3161–3163`, `app/chamados/models.py:3361–3373`, `app/chamados/tests/test_os6_relogio_memoria.py:22`. |

### Argumentos e chamadores

Para os argumentos aceitos por cada pai, o predicado dá o mesmo resultado daquele pai. Com os três argumentos, o resultado é a interseção dos dois recortes. Por exemplo, uma única `VALIDACAO` às 12h, `desde=09h` e `agora=11h` dá **main sim, c29 não, merge não**. Uma única validação às 08h com os mesmos limites dá **main não, c29 sim, merge não**. O selo F2 compara as faces sem relógio. Execução SQL com os três argumentos [nao verificado]. `app/chamados/models.py:3800–3831`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:182–198`, `remerge.patch`, hunk de `app/chamados/models.py:3786`.

- **`desde`** vem de `fila_flip_recusas`. Espera validação vigente desde `agora - dias`, inclusive, para recuperar a batida vizinha de uma recusa de paridade. `app/ponto/services/flip_auto.py:116–140`, `app/chamados/tests/test_e4c_f8_matriz.py:68–88`.
- **`hoje`/`agora`** chegam via `q_nao_validada_pelo_ato`. `_ancoradas` monta as candidatas do gate de fechamento antes do C6. `_gravar_estado` seleciona o que pode ser relavrado. `qs_perguntas_absolviveis` seleciona candidatas ao carimbo de absolvição. O SQL usa `agora` como limite e `hoje` integra o par da borda. `app/chamados/models.py:330–334`, `app/chamados/models.py:358–377`, `app/chamados/models.py:413–416`, `app/chamados/models.py:3856–3859`, `app/chamados/reconciliador.py:771–778`.
- **Sem argumentos**, `q_vivas`, o auditor e `encerrar_perguntas_com_fato` leem o estado vigente da sequência sem teto histórico. A procedência usa `com_validacao_vigente` para exibir instante e autor, com o carimbo de materialização na ausência de validação vigente. `app/chamados/models.py:3906`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1600`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1631`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1795`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1808`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:33`, `app/ponto/services/procedencia_batida.py:68–86`.

### Quem escreve e quem lê

| Campo | Escritores | Leitores ligados à resolução |
|---|---|---|
| `PerguntaDisputa.validada_em` | `_carimbar_validacao` assina e `PerguntaDisputa.carimbar` pode autovalidar. Devoluções, resposta humana, reabertura/recusa e ressuscitação zeram pela projeção ou pela porta de lote. `app/chamados/services/validacao.py:164–179`, `:307–319`, `:384–398`, `:489`, `app/chamados/services/disputa_emissao.py:1555–1582`, `:1676`, `:1729`, `app/chamados/models.py:1762`, `:3548–3554`, `:3734–3737`. | `_fontes_da_validacao` procura a linha correspondente e lê o passivo. `linhas_da_projecao_sem_linha` sintetiza o legado. O seletor da absolvição também lê a coluna crua, e a procedência lê o instante anotado. `app/chamados/models.py:3825–3852`, `:4623–4627`, `app/chamados/reconciliador.py:771–778`, `app/ponto/services/procedencia_batida.py:71–82`. |
| `DecisaoPergunta.ato` e `ato_em` | `registrar` persiste ambos. Validação, devolução, reabertura/recusa, resposta humana, resposta automática e síntese do passivo montam as linhas. Nos compensadores, `_no_ultimo_ato` aplica `max(instante pedido, último ato)`. `app/chamados/models.py:4830–4864`, `:4927–4934`, `:4620–4627`, `app/chamados/services/validacao.py:176`, `:315`, `:394`, `:1020`, `app/chamados/services/disputa_emissao.py:1578–1582`, `:1710–1717`, `:1776–1779`, `:1811–1814`. | `_fontes_da_validacao`, a anotação de procedência e `DecisaoPergunta.leitura` leem tipo, instante e ordem. `RESPOSTA` só limpa com `resposta_mantem_validacao=False`. A tarefa do dia também lê tipo e instante no seu horizonte. `app/chamados/models.py:3822–3846`, `:4635–4650`, `:4666–4702`, `app/chamados/services/tarefa_do_dia.py:398–413`. |

**FILA — alinhar a face SQL histórica ao C6.** Com `VALIDACAO` às **10h**, `DEVOLUCAO` às **12h**, coluna zerada e `agora=11h`, o SQL devolve **não validada** porque aplica a devolução antes do recorte. O C6 lê **validada às 10h** porque corta a sequência antes de reduzi-la. Essa derivação paralela já está na fórmula da c29 do anexo. Na retratação, ela importa porque `pergunta_viva=False` também pode vir da validação, e o consumidor usa esse retorno para tentar `celula_absolveu`. A resolução conserva a semântica dos três campos pedidos e usa as portas existentes de decisão e escrita. O bloqueio novo está no uso do relógio da borda com uma testemunha posterior. `app/chamados/models.py:3808–3830`, `:4677–4702`, `app/chamados/juizes.py:1509–1514`, `app/chamados/reconciliador.py:701–707`, `:803–814`, `remerge.patch`, hunk de `app/chamados/models.py:3853`.

## 30/11 13:17 · sessao 49b2f6cec697 · E4C-F5-82-FALTA · construtor · origem=Code

Registrei **B1 = 77** na única linha alterada. O recenso confirmou que a c1 retirou exatamente um sítio de B1, `_d0 = _tz.localtime(ts).date()` em `_explicar_validada`. O sítio estava na linha 77, dentro de `if vizinha is None`. Na cópia atual, esse ramo chama `_janela_da_vizinhanca(ts)` na linha 79. `43d0f921c:app/chamados/services/explicador.py:77`, `app/chamados/services/explicador.py:79`, [app/core/tests/test_medida_turno_do_par.py:112](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:112)

- **RED antes e GREEN depois.** A asserção de critérios falhou com `78 > 77` e passou com `77 == 77`. `app/core/tests/test_medida_turno_do_par.py:552`
- **Mutante em memória.** Reinseri `_d0 = _tz.localtime(ts).date()` imediatamente antes da chamada ao helper. B1 voltou a **78**, `derivacoes_de_dia` voltou a **81** e o selo acusou `81 > 80` com `SUBIU`. O selo passou com a fonte da cópia. `app/chamados/services/explicador.py:79`, `app/core/tests/test_medida_turno_do_par.py:515`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151`
- **Demais catracas.** Os outros totais registrados bateram: A1 = 6, pareadores = 9 e derivações = 80. `COMPOSICAO` passou com 47 entradas e `CLASSIFICAR` passou. O censo amplo também mostrou B2 de 191 para 190. `app/core/tests/test_medida_turno_do_par.py:111`, `app/core/tests/test_medida_turno_do_par.py:524`, `app/core/tests/test_medida_turno_do_par.py:572`, `app/core/medida_turno_do_par.py:223`
- **Arquivo completo após a edição.** Dos 35 testes, 33 passaram e 2 falharam. `REGISTRO` e `LINHAS_REGISTRADAS` ainda listam o mesmo sítio removido, cada um com uma entrada a mais. A edição de uma linha deixa essas duas falhas abertas. `app/core/tests/test_medida_turno_do_par.py:184`, `app/core/tests/test_medida_turno_do_par.py:276`, `app/core/tests/test_medida_turno_do_par.py:560`, `app/core/tests/test_medida_turno_do_par.py:567`

**LEI-AKITA** — origem=`43d0f921c:app/chamados/services/explicador.py:77`, testemunha=`app/chamados/tests/test_e3_c8c_sem_banco.py:151`, RED=`app/core/tests/test_medida_turno_do_par.py:552` com registro 78 e `app/core/tests/test_medida_turno_do_par.py:515` com mutante, quem-mais-lê=`app/core/tests/test_medida_turno_do_par.py:550`, juízes novos=0, padrão=juiz único.

## 30/11 13:16 · sessao 5f24919e6a9c · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

## VEREDITO

**VOLTA tipo14 lista fechada.** O único bloqueio de tela confirmado é a perda do texto da matriz quando `ignorada_intervalo` chega sem motivo. O mesmo delta esvaziou o aviso de `ja_registrada` sem mensagem. Reproduzi os dois resultados em memória com o JS do HEAD e um DOM dublê. `brief_tipo1.md:5` · `app/templates/ponto/bater_ponto_v2.html:165–184` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:257–266`

## FRONTEIRA

- **DENTRO** — A confirmação do POST online da v2 mostra o tipo e a hora gravados. Os dois kernels já devolvem `tipo`, `timestamp` e a `mensagem` composta com o mesmo tipo e horário. `brief_tipo1.md:3–4` · `app/api/views.py:772–787` · `app/api/views_core.py:766–781`
- **DENTRO** — A v2 mostra `mensagem` na colisão e `erro` no HTTP 400 quando vierem. Na ausência do motivo, vale a matriz anterior. O selo cobre `base.html` e `base_app.html`. `brief_tipo1.md:5–8` · `app/templates/ponto/bater_ponto_v2.html:169–186,365–380` · `app/ponto/tests/test_camera_alternativa_previa.py:38`
- **FORA** — Writers, porta, modelo, decisão de tipo, painel antes do toque, POST de formulário, PDF, apuração e fila offline. O diff anexado toca parte dessas áreas. O limite do pouso é o recorte do brief. `brief_tipo1.md:6–9` · `app/ponto/views.py:369–381` · `app/ponto/registro_batida.py:122–131` · `app/docs/BACKLOG.md:2453–2454`
- **FORA** — APK, permissões do aparelho e guardas de admissibilidade. JSON ilegível e `ok` incompleto já caem no aviso de confirmação incerta, pelo lado seguro. `app/docs/BACKLOG.md:2455` · `app/templates/ponto/bater_ponto_v2.html:169–186,335–347`

## TABELA

| Item do laudo | Fronteira e motivo conferido |
|---|---|
| §1.1 — Cor e ícone do botão principal | **FORA** — Painel e botão da v2 mostram a sugestão anterior ao POST. A confirmação adicional é um formulário de entrada. `app/core/views.py:242–259` · `app/templates/core/dashboard_colaborador_v2.html:30–38` · `app/templates/ponto/bater_ponto_v2.html:110–117` · `app/templates/ponto/triagem/turno_confirmar.html:9–18` |
| §1.1 — Dois kernels e escritor do POST HTML | **FORA** — Unificar writers é trabalho de servidor. O formulário, inclusive em `/ponto/bater-v2/`, pode devolver JSON curto ou renderizar `rotulo_batida` e `hora_registro`. O clique online da v2 lê a API. `app/ponto/urls.py:11–12` · `app/ponto/views.py:369–381` · `app/ponto/services/triagem_batida.py:669–673,718–730,762–766` · `app/templates/ponto/bater_ponto_v2.html:365–380` |
| §1.1 — Retratação entre a porta e a resposta | **FORA** — O POST de formulário descarta o conflito e reconsulta, podendo perder o retrato. A API serializa o conflito devolvido pela porta. `app/ponto/services/triagem_batida.py:703–727` · `app/api/views.py:660–664` · `app/api/views_core.py:651–655` · `app/ponto/tests/test_dedup_retratada_c2.py:255–264,344–357` |
| §1.2 — Modelo, migração, guardas e tupla retroativa | **FORA** — A fonte global dos códigos é uma questão de modelo e decisão de tipo. Modelo e migração concordam em `E/S` e `max_length=1`. `tipo_por_marcos` ainda tem tupla literal. `app/ponto/models.py:11–29` · `app/ponto/migrations/0001_initial.py:63` · `app/ponto/views.py:298,339,369` · `app/ponto/turnos.py:2462–2485,2501–2533` |
| §1.2 — Literais na v2 e no legado | **DENTRO** — Validar `d.tipo` e usá-lo na cor do sucesso online é leitura do protocolo e já ocorre no HEAD. **FORA** — O `default:'E'`, as comparações do formulário, `apto` e a entrada fixa da confirmação adicional atuam antes do registro ou no POST legado. `app/templates/ponto/bater_ponto_v2.html:83,104–117,160–179` · `app/templates/ponto/triagem/apto.html:4–9,88–97` · `app/templates/ponto/triagem/turno_confirmar.html:11` |
| §1.3 — Leitor do PDF | **FORA** — Desenho, legenda e teste já referenciam `Batida.ENTRADA/SAIDA` na cópia. Execução com ReportLab [nao verificado]. `app/relatorios/pdf_espelho.py:27,59–74,99–109` · `app/ponto/tests/test_glifo_saida.py:87–113` |
| §2 — Leitores de `Batida.ENTRADA/SAIDA`, `proximo_tipo_de` e `tipo_sugerido` | **FORA** — São leitores do modelo ou da sugestão pré-toque, incluindo `/api/me`. Leitura pelo APK [nao verificado]. `app/ponto/models.py:11–17` · `app/core/views.py:255–278` · `app/ponto/services/triagem_batida.py:193–209` · `app/api/views.py:306–307,354` · `app/api/views_core.py:294–295,342` |
| §2 — `data-col="mensagem"` | **DENTRO** — `v2Sucesso` e `v2Aviso` escrevem por `textContent` no próprio overlay. Esse mecanismo já atende à exibição literal. `app/templates/ponto/bater_ponto_v2.html:151–167` |
| §2 — `ja_registrada` e serializadores de existência e reuso | **DENTRO** — A v2 pode ler `mensagem` e precisa manter o aviso da matriz se ela faltar. **FORA** — Formato e unificação dos payloads de dedup e reuso. `app/templates/ponto/bater_ponto_v2.html:182–186` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:257–261` · `app/ponto/services/resposta_batida.py:49–75` · `app/ponto/services/triagem_batida.py:669–673,728–730` |
| §2 — PWA, aviso local, reclassificação e `testar_pwa` | **FORA** — A fila guarda o toque e baixa o 2xx sem olhar `status`. O comando de teste ainda chama a rota que devolve `410`. `app/static/pwa.js:107–165` · `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/api/views_core.py:551–573` · `app/ponto/management/commands/testar_pwa.py:235–271` · `app/ponto/views.py:442–452` |
| §3 — Resultados em memória e mutantes de dedup | **FORA** — As checagens de dedup contam chamadas diretas e procuram a atribuição inicial de `janela_ini`. Alias, subscript e sobrescrita posterior escapam a essas verificações. `app/api/tests/test_bug127_dedup_unico.py:54–93` |
| §3 — Mutantes de mensagem no kernel | **FORA** — A checagem estrutural reconhece a chave literal `mensagem`, deixando passar a chave calculada do laudo. É uma lacuna do selo do writer. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:240–263,293–314` |
| §3 — Mutantes de literal de tipo | **FORA** — A fronteira de funções varre constantes, mas a varredura nominal de declarações só visita `ast.Assign`, deixando passar `AnnAssign` fora daquela fronteira. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:342–371` |
| §3 — Mutantes de relógio e cor | **FORA** — O detector aceita `freeze_time` em comentário e a fixture de cor mede o botão pré-toque. O relógio fixo do selo da confirmação online segue **DENTRO**. `app/core/tests/test_selo_teste_sem_relogio.py:28–45` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:100–141` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:42–49` |
| §4 — Segundo juiz, tipo do POST, órfãs e janela de 26 h | **FORA** — O juiz registrado responde à sugestão. O POST HTML usa o tipo do formulário. O pareamento de órfãs e a janela de 26 h atendem outras leituras. `app/core/juizes.py:215–219` · `app/ponto/utils.py:240–246` · `app/ponto/views.py:291–298,369–375,385–407` · `app/ponto/utils_turno_orfao.py:19–47` |
| §4 — Segundo escritor e campos com dois significados | **FORA** — `turno_aberto` booleano ou retrato, `tipo` enfileirado e JSON curto do formulário pertencem a contratos distintos do leitor online. `app/core/views.py:253–254,275–277` · `app/ponto/services/triagem_batida.py:193–209,669–730` · `app/static/pwa.js:107–118` |
| §4 — Relógio, `except` e fallback | **FORA** — Relógios de triagem, `except` retroativo e `default:'E'` pertencem à sugestão ou ao processamento do toque. **DENTRO** — A matriz de exibição para uma resposta sem motivo. `app/ponto/turnos.py:2462–2497` · `app/api/views_core.py:561–573` · `app/ponto/services/triagem_batida.py:629–632` · `app/templates/ponto/bater_ponto_v2.html:104,169–186` |
| §4 — Batida de chão em runtime | **FORA** — S126 segue para registro. A confirmação adicional, selfie, situação funcional e colisão pertencem à admissibilidade. A exibição do `erro` de HTTP 400 segue **DENTRO**. `app/ponto/views.py:335–353,369–375` · `app/templates/ponto/bater_ponto_v2.html:335–347,377–380` · `app/api/views_core.py:387–411` · `app/ponto/registro_batida.py:153–175` |

## LISTA

1. **Restaurar o texto da matriz sem motivo na v2 online.** Sítio de cura em `v2RespostaDoServidor`. Exibir a `mensagem` textual quando vier e, se ausente, vazia ou não textual, usar “Não registramos esta batida. Você bateu há pouco.” para `ignorada_intervalo` e “Essa batida já estava registrada” para `ja_registrada`. O segundo texto preserva a matriz herdada. `brief_tipo1.md:5` · `app/templates/ponto/bater_ponto_v2.html:172–173` na base do diff fornecido · `app/templates/ponto/bater_ponto_v2.html:165–186` no HEAD
   - **RED proposto** `test_RED_sem_motivo_restaura_matriz_nas_DUAS_cascas`. Nas duas cascas, asserir a frase exata por status para mensagem ausente, vazia e objeto não textual. Asserir também aviso em tela cheia, uma volta e zero enfileiramentos. Este RED substitui as expectativas de texto vazio. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:168–187,257–266`
   - **Provas de fechamento do mesmo item** — `test_RED_tipo_gravado_oposto_ao_toque_nas_DUAS_cascas` asserta título e cor do tipo devolvido nos dois sentidos. `test_RED_horario_gravado_nas_DUAS_cascas` asserta `07:43` com navegador em UTC. `test_RED_motivo_da_colisao_nas_DUAS_cascas` asserta a frase devolvida. `test_MORDE_as_DUAS_cascas_sem_confirmacao_completa_nao_diz_exito` asserta o toast do 400 com e sem `erro` e o botão reabilitado. O mutante que relê `v2-tipo` deve falhar no RED de tipo oposto. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:195–242` · `brief_tipo1.md:7–8`

O recorte encerra com selo verde nas duas cascas, comando e RC do mutante e `node_check` conforme o brief. A identidade Git da cópia, o selo em Chromium, o mutante, o `node_check` e produção ficam [nao verificado]. `brief_tipo1.md:7–8` · `app/docs/LEIS.md:99` · `bin/node_check.sh:11–20`

## FILA

- **BATIDA-DEDUP-RESIDUOS** — JSON curto no dedup HTML e reconsulta que perde a batida oposta após retratação. `app/docs/BACKLOG.md:2534` · `app/ponto/services/triagem_batida.py:669–673,703–727`
- **BUG127** — O selo de dedup deixa passar chamada via alias, montagem de status por subscript e sobrescrita da janela antes da consulta. `app/api/tests/test_bug127_dedup_unico.py:54–93`
- **Sem dono** — As checagens estruturais deixam passar a chave de mensagem calculada no kernel e a declaração anotada de código fora dos escopos nomeados. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:240–263,355–371`
- **SELO-SEM-RELOGIO-JULGA-ARQUIVO** — Um comentário com `freeze_time` mascara relógio solto. `app/docs/BACKLOG.md:2178` · `app/core/tests/test_selo_teste_sem_relogio.py:28–45`
- **PWA-SYNC-NAO-DIZ-STATUS** — A sincronização baixa `ignorada_intervalo` sem mostrar o resultado. **Sem dono** — `testar_pwa` espera `200/201` ou `400` da rota aposentada que devolve `410`. `app/docs/BACKLOG.md:2453` · `app/static/pwa.js:153–165` · `app/ponto/management/commands/testar_pwa.py:235–271` · `app/ponto/views.py:442–452`
- **BO-0611-05-RESTO-DA-CLASSE** — Selfie impeditiva, confirmação adicional e recusa por tipo oposto já têm fila de admissibilidade. Os `403` por férias e desligamento têm decisão própria registrada. `app/docs/BACKLOG.md:2435,2514` · `app/templates/ponto/bater_ponto_v2.html:335–340` · `app/ponto/views.py:339–353` · `app/ponto/registro_batida.py:168–175`

## 30/11 13:09 · sessao 0862b6c46285 · E4C-F5-82-FALTA · construtor · origem=Code

Registrei `80` em `NUMEROS_REGISTRADOS['derivacoes_de_dia']`. Foi a única linha alterada. `app/core/tests/test_medida_turno_do_par.py:111`

A c1 removeu uma única ocorrência B1, `_d0 = _tz.localtime(ts).date()`, em `_explicar_validada`. A remoção é intencional no recorte da obra. `_d0` era atribuído e nunca lido, e a janela de consulta manteve os limites de meia-noite −6 h e +30 h no helper compartilhado. A c2 manteve essa remoção. `43d0f921c:app/chamados/services/explicador.py:77`, `app/chamados/services/explicador.py:79`, `app/chamados/services/explicador.py:152`

O selo existente falhou com `80 < 81` antes da edição e passou com `80`. O mutante reinsere em memória a atribuição `_d0` imediatamente antes da chamada ao helper. Com ele, o mesmo selo falhou com `81 > 80` (`SUBIU`). `app/chamados/tests/test_e3_c8c_sem_banco.py:151`, `app/core/tests/test_medida_turno_do_par.py:515`, `app/core/tests/test_medida_turno_do_par.py:517`

A checagem mais ampla de critérios ainda falha em `B1`, que registra `78` e mede `77`. Esse registro está fora da edição pedida. `app/core/tests/test_medida_turno_do_par.py:112`, `app/core/tests/test_medida_turno_do_par.py:552`

LEI-AKITA: origem=`43d0f921c:app/chamados/services/explicador.py:77`, testemunha=`app/chamados/tests/test_e3_c8c_sem_banco.py:151`, RED=`app/core/tests/test_medida_turno_do_par.py:517` com registro 81 e `:515` com mutante, quem-mais-le=`app/core/tests/test_medida_turno_do_par.py:550`, juizes novos=0, padrao=juiz unico.

## 30/11 06:58 · sessao f5c659480793 · E4C-F5-82-FALTA · construtor · origem=Code

A porta administrativa voltou ao universo de `43d0f921c`: todas as fechadas do container, sem filtro por dono. O seletor voltou à implementação da base e elege pelo fechamento mais recente, com desempate pelo maior PK. Retirei o teste A3 da c1 em `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198` e a c2 não carrega mutante desse caso. `chamados/services/acoes_disputa.py:269–274`, `chamados/services/fio.py:164–174`

O A4 compara o PK e o contador anunciados com os valores da eleita no POST. As comparações independem do filtro por dono. Ajustei a trava para abranger os donos das disputas já ligadas ao container, inclusive das abertas que podem fechar antes da eleição. A carga do cartão segue a base, por colaborador. Em um container misto, se o cartão anunciar uma fechada e a porta eleger outra, o POST pede recarga. Essa divergência é a pergunta do A3 que ficou aberta. `chamados/services/acoes_disputa.py:266–282`, `chamados/services/fio.py:232–244`, `chamados/models.py:2142–2154`, `docs/BACKLOG.md:2119`

### Diff contra `43d0f921c`

| Arquivo | `+ / −` | O que sobrou |
|---|---:|---|
| `chamados/services/acoes_disputa.py:249` | `33 / 16` | Só A4, confirmado por `git diff`: leitura do POST, eleição e conferência sob trava, e escrita na mesma transação. |
| `chamados/services/fio.py:136` | `26 / 13` | Eleitor compartilhado com a API e carga em lote das explicações externas. `chamados/services/fio.py:358–370` |
| `chamados/services/explicador.py:27` | `62 / 19` | Ordem comum das perguntas e carga de batidas em lote. `chamados/services/explicador.py:178` |
| `templates/chamados/partials/modal_fio.html:433` | `4 / 0` | Campos ocultos do A4. |
| `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:114` | `90 / 40` | POST com os campos do A4, dois REDs A4 e selos de ordenação e consultas. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198–226`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:305–369` |
| `chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:23` | `6 / 2` | Fixture com data fixa e POST com os campos anunciados. |
| `api/views.py:1016` | `16 / 27` | API usa o eleitor do fio. A expressão de queda para o pai é igual à da base. `api/views.py:1027` |
| `api/tests/test_chamados_v2_destino.py:77` | `37 / 0` | REDs da eleição pelo container e pelo destino. `api/tests/test_chamados_v2_destino.py:91` |

A5, A6, A8, R3/R4 e a eleição da API ficaram como na c1. `git diff --check` passou e a comparação por AST encontrou zero `except` novos nos arquivos editados. `chamados/services/fio.py:136–161`, `chamados/services/fio.py:358–462`, `chamados/services/acoes_disputa.py:283–321`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:305–369`, `api/views.py:1016`

### RED-CERTO

Na sonda sem banco, os dois A4 passaram na c2 e falharam pela asserção de estado em `43d0f921c` e nos respectivos mutantes:

- **Alvo:** retirar `str(d_fec.pk) != disputa_anunciada`, preservando a guarda de alvo ausente, reabriu a disputa que fechou depois do GET. `chamados/services/acoes_disputa.py:277`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198`
- **Contagem:** retirar a comparação do contador aceitou o formulário antigo e incrementou o contador de 1 para 2. `chamados/services/acoes_disputa.py:279`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:216`

Os mutantes herdados do laudo c1 são ordenar as externas só por PK (A8), tirar `-pk` do desempate (R3), apagar `ch.explicacao`, consultar batidas por disputa ou restaurar `or None` (A5/A6/R4), e restaurar o `dict` por container ou o `setdefault` pela primeira pergunta por destino (API). A reexecução desses mutantes na c2, a suíte Django e a certificação pelo Code e pelo opus ficam **[nao verificado]**. O ambiente local não tem `django.core`. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:305–369`, `api/tests/test_chamados_v2_destino.py:77–103`, `manage.py:11`

**Quem escreve e quem lê o A4.** O montador do fio projeta o alvo e o contador, e o modal escreve `disputa_anunciada` e `reaberturas_admin_anunciadas` no formulário. A porta `acao_reabrir_disputa_admin` lê os dois campos do POST, reelege a fechada e compara os valores antes da escrita. `chamados/services/fio.py:397–401`, `templates/chamados/partials/modal_fio.html:434–435`, `chamados/services/acoes_disputa.py:266–280`

**LEI-AKITA:** origem=`chamados/services/fio.py:164`, `chamados/models.py:2415` · testemunha=`templates/chamados/partials/modal_fio.html:434–435` · RED=A4 alvo e contagem em sonda sem banco, suíte e certificação [nao verificado] (`chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198–226`) · quem-mais-le=cartão e porta leem o seletor (`chamados/services/fio.py:374`, `chamados/services/acoes_disputa.py:274`) · juizes novos=0 (`chamados/services/fio.py:164`) · padrao=juiz unico

## 30/11 06:52 · sessao ef952d568cba · E4C-F5-82-FALTA · construtor · origem=Code

lei: destino encerrado cai para o chamado pai em `api/views.py:1027`. A expressão é idêntica à do HEAD. O app usa o seletor do fio para eleger a disputa do mesmo dono, com eleição por destino restrita a chamados vivos. `api/views.py:1016`, `chamados/services/fio.py:136`

Implementei a cura e os testes na cópia `43d0f921ce0b25c77ada8b5946e5a3f046cf0651`. O Ruff com `ruff.toml` retornou `All checks passed!`. A contagem por AST registrou **0 `except` novos**. A tentativa de rodar `chamados.tests` e `api.tests` dos módulos relacionados parou em `ModuleNotFoundError: No module named 'django.core'`. A execução dos testes Django, o SQL real e a certificação ficam **[nao verificado]**. `ruff.toml:4`, `manage.py:11`

### REDs e mutantes

A sonda sem banco executou os trechos Python da cópia com consultas simuladas. No HEAD, foram **7 falhas por asserção**. Com a cura, foram **8 casos verdes**. Os **10 mutantes** abaixo falharam por asserção na sonda. O R4 do repositório mede as consultas do montador durante o GET e exige a explicação de cada cartão no HTML. O formulário do questionário faz sua própria contagem por disputa. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:352`, `chamados/templatetags/chamados_tags.py:228`

| Caso | Saída no HEAD | Mutante aplicado e saída | [nao verificado]
|---|---|---|
| A3 | `AssertionError: unexpectedly None` na data de fechamento da alheia. | Retirar o filtro por dono fez a porta recusar o alvo anunciado e deixou a própria fechada. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198` |
| A4 · alvo | `AssertionError: unexpectedly None` na disputa fechada depois do GET. | Retirar a comparação do PK voltou a reabrir a disputa fechada depois do GET. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:213` |
| A4 · contagem | `AssertionError: unexpectedly None` na disputa cuja contagem mudou. | Retirar a comparação da contagem voltou a aceitar o formulário antigo. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:231` |
| A8 | `Lists differ: [10, 11, 12] != [11, 12, 10]`. | Ordenar as perguntas externas só por PK reproduziu a mesma diferença. `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:335` |
| API · container e destino | `AssertionError: 1 != 2` nos dois casos. | Restaurar o `dict` por container ou o `setdefault` pela primeira pergunta no destino reproduziu `1 != 2`. `api/tests/test_chamados_v2_destino.py:77`, `api/tests/test_chamados_v2_destino.py:91` |
| R3 | Verde no HEAD, que já traz `-aberta_em, -pk`. | Retirar `-pk` deixou vencer o menor PK, `1 != 2`. O selo também exige o `ORDER BY` explícito. `chamados/services/fio.py:152`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:320` |
| A5/A6 · R4 | Com 1 e 4 externas, as leituras simuladas de `(P, Batida)` foram `(1, 1)` e `(2, 3)`. | Com a cura, ambas ficaram em `(1, 1)`. Gravar `explicacao=None` falhou por `explicacao ausente`. Voltar à consulta de batida por disputa deu `(1, 1)` e `(1, 3)`. Restaurar `or None` deu `(1, 1)` e `(2, 1)`. `chamados/services/fio.py:359`, `chamados/services/fio.py:460`, `chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:352` |

### Quem escreve e quem lê

| Campo ou função | Escrita → leitura |
|---|---|
| Dono, container, `aberta_em` e `fechada_em` | A emissão grava dono e container. O modelo carimba `aberta_em`. `fechar` grava `fechada_em`, e `reabrir_admin` e `reabrir_sistema` o limpam. Os seletores do fio leem esse estado para cartão, porta e API. `chamados/services/disputa_emissao.py:601`, `chamados/models.py:1921`, `chamados/models.py:2191`, `chamados/models.py:2411`, `chamados/models.py:2435`, `chamados/services/fio.py:136`, `chamados/services/fio.py:164` |
| Alvo e contagem administrativos | `reabrir_admin` incrementa `reaberturas_admin`. O fio projeta alvo, visibilidade e contador. O modal escreve `disputa_anunciada` e `reaberturas_admin_anunciadas` no formulário. A porta relê o seletor sob a trava do dono e compara os dois valores antes da escrita. `chamados/models.py:2415`, `chamados/services/fio.py:399`, `templates/chamados/partials/modal_fio.html:422`, `templates/chamados/partials/modal_fio.html:434`, `chamados/services/acoes_disputa.py:265` |
| `disputa`, `chamado_destino`, `data_evento` e ordem | O nascimento grava disputa e destino. `reapontar_resolvedora` altera o destino e `gravar_dia_do_fato` atribui a data. O explicador define `(data_evento, pk)`, lido pela consulta avulsa e pela carga externa do fio. `chamados/models.py:3329`, `chamados/services/fio.py:1019`, `chamados/services/fio.py:977`, `chamados/services/explicador.py:27`, `chamados/services/explicador.py:217`, `chamados/services/fio.py:369` |
| Batidas e `ch.explicacao` | `registrar_batida` grava colaborador, instante e tipo. `batidas_das_disputas` lê as janelas em lote. `por_que_nao_fecha` usa essa carga e consulta C7. O fio escreve `ch.explicacao`, lida pelo modal e por `desenlace`. `ponto/registro_batida.py:170`, `chamados/services/explicador.py:178`, `chamados/services/explicador.py:228`, `core/juizes.py:299`, `chamados/services/fio.py:464`, `templates/chamados/partials/modal_fio.html:479`, `chamados/services/fio.py:570` |
| Campos da API | `consulta_do_app` fornece as perguntas. O seletor do fio fornece a disputa. `reabrir_por_colab` grava o contador. A API lê esses insumos para serializar `perguntas_disputa`, `disputa_id`, `reaberturas_colab` e `pode_solicitar_correcao`. `chamados/services/pergunta_no_app.py:68`, `chamados/models.py:2518`, `api/views.py:1016`, `api/views.py:1156`, `api/views.py:1161` |

**LEI-AKITA** · origem=`chamados/services/fio.py:136`, `chamados/services/fio.py:164`, `core/juizes.py:299` · testemunha=modal e API (`templates/chamados/partials/modal_fio.html:422`, `api/views.py:1016`) · RED=sete falhas no HEAD em sonda sem banco, suíte Django [nao verificado] (`manage.py:11`) · quem-mais-le=porta administrativa, porta do questionário e desenlace (`chamados/services/acoes_disputa.py:270`, `chamados/services/acoes_disputa.py:112`, `chamados/services/fio.py:570`) · juízes novos=0 (`chamados/services/fio.py:136`, `chamados/services/fio.py:164`, `chamados/services/explicador.py:228`) · padrão=fonte única / um juiz por pergunta (`docs/GLOSSARIO.md:11`, `docs/PLANO-PADROES.md:55`).

## 30/11 06:51 · sessao b5f0dacd37d6 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 2

## FILA

### 1. Os três bloqueios do ver9

1. **Resposta ainda aberta. Cor e ícone do botão principal curados.** Painel e confirmação v2 calculam `tipo_sugerido` pelo mesmo `proximo_tipo_de`, cada um no instante da própria requisição. Os dois usam a sugestão para pintar o botão e o SVG herda `currentColor`. Na fixture das 12h30, a sugestão `E` dá verde nos dois. Às 08h30, `S` dá laranja. A confirmação adicional do POST legado é outra tela, com botão laranja e `E` fixo. `app/core/views.py:242–259,275–278` · `app/ponto/services/triagem_batida.py:193–209` · `app/templates/core/dashboard_colaborador_v2.html:30–38` · `app/templates/ponto/bater_ponto_v2.html:28–30,110–117` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:83–113,133–141` · `app/templates/ponto/triagem/turno_confirmar.html:9–18`

   - **Os dois kernels** obtêm a mensagem de criação, dedup, reuso e colisão de `resposta_batida.py`. **O writer do POST HTML continua ativo**, inclusive em `/ponto/bater-v2/`. No dedup antecipado escreve só `status='ja_registrada'` e `id`. Na colisão descarta o conflito da porta, reconsulta e escreve `status`, `id`, `tipo` e uma `mensagem` fixa. No reuso delega ao serializador. No sucesso escreve `tipo_batida`, `rotulo_batida` pelo catálogo e `hora_registro` pelo relógio do ramo, também passado à porta. `apto` e v2 HTML compõem “registrada” e exibem essa hora. `app/api/views.py:529–532,660–664,772–792` · `app/api/views_core.py:515–518,651–655,766–786` · `app/ponto/urls.py:11–12` · `app/ponto/views.py:369–381` · `app/ponto/services/triagem_batida.py:631–632,669–673,703–730,762–771` · `app/templates/ponto/triagem/apto.html:4–17` · `app/templates/ponto/bater_ponto_v2.html:42–53`
   - **Contraexemplo em memória.** Retratei a batida oposta entre o retorno da porta e a montagem do JSON. Os dois kernels preservaram `id=2`, `tipo=E` e `18:02` do conflito. O HTML devolveu `id=null`, `tipo=null` e o aviso genérico. `app/ponto/tests/test_dedup_retratada_c2.py:255–264,344–357` · `app/ponto/services/triagem_batida.py:705,718–727`

2. **Fonte única dos códigos ainda aberta.** `proximo_tipo_de` e as guardas do POST HTML agora leem `Batida.ENTRADA/SAIDA`. O caminho ativo da fila retroativa ainda pode devolver `E/S` da tupla literal de `tipo_por_marcos`. A v2 compara `S`, preenche `E` se faltar sugestão e valida `E/S` no JS. `apto` compara literais para pintar, e a confirmação adicional envia `E` fixo. A declaração de `Batida.tipo` e a migração inicial têm os mesmos `choices` e `max_length=1`, conferidos por AST. `app/ponto/turnos.py:2462–2485,2501–2533` · `app/api/views.py:565–587` · `app/api/views_core.py:551–573` · `app/ponto/views.py:298,339,369` · `app/templates/ponto/bater_ponto_v2.html:83,104–117,160–178` · `app/templates/ponto/triagem/apto.html:4–9,88–97` · `app/templates/ponto/triagem/turno_confirmar.html:11` · `app/ponto/models.py:11–29` · `app/ponto/migrations/0001_initial.py:63`

3. **Leitor do PDF curado.** O teste importa o desenhador do PDF e os códigos de `Batida`, tal como o desenho e a legenda. A busca na cópia pelos antigos exports `pdf_espelho.ENTRADA/SAIDA` ficou sem consumidor. O import e o desenho com ReportLab em execução ficam [nao verificado]. `app/relatorios/pdf_espelho.py:27,59–74,99–109` · `app/ponto/tests/test_glifo_saida.py:87–113`

### 2. Leitores fora do delta

Nos leitores da cópia abaixo, a inspeção encontrou os contratos preservados pelo delta. O JSON curto do HTML e os sinais offline são caminhos já presentes no laudo fornecido. `app/ponto/services/triagem_batida.py:669–673,718–730` · `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/static/pwa.js:107–165`

| Valor | Quem lê |
|---|---|
| `Batida.ENTRADA/SAIDA` | O modelo monta `TIPO_CHOICES`. Os kernels usam os códigos na validação, nas guardas e na resolução da entrada sincronizada. O POST HTML, a triagem, o painel, o PDF e o dublê C2 também leem o modelo. `app/ponto/models.py:11–17` · `app/api/views.py:424,591,619,762` · `app/api/views_core.py:410,582,610,756` · `app/ponto/views.py:298,339,369` · `app/ponto/services/triagem_batida.py:642` · `app/core/views.py:258,277` · `app/relatorios/pdf_espelho.py:67,106` · `app/ponto/tests/test_dedup_retratada_c2.py:61–65` |
| `proximo_tipo_de` e `tipo_sugerido` | Painel e triagem chamam o juiz. Os dois `/api/me` publicam o resultado como `proxima_batida`. Os dois kernels consultam o juiz no registro ao vivo. A v2 e `apto` leem a sugestão no formulário, no botão e, pelo formulário, no aviso offline. O teste de `/api/me` passou em memória nos dois kernels com o dublê atualizado. Leitura pelo APK [nao verificado]. `app/core/views.py:255–278` · `app/ponto/services/triagem_batida.py:193–209` · `app/ponto/views.py:268–283` · `app/api/views.py:306–307,354,556–564` · `app/api/views_core.py:294–295,342,542–550` · `app/templates/ponto/bater_ponto_v2.html:83,104–117,357–399` · `app/templates/ponto/triagem/apto.html:88–97,229–232,275–280` · `app/ponto/tests/test_api_me_hora_entrada.py:24,39–55` |
| `data-col="mensagem"` | Os dois leitores encontrados são `v2Sucesso` e `v2Aviso`. Cada um cria o próprio nó e usa `querySelector` nele. Rodei os dois fragmentos JS em memória com DOM dublê. O texto chegou ao nó esperado em sucesso `E`, sucesso `S` e aviso. `app/templates/ponto/bater_ponto_v2.html:151–167` |
| `ja_registrada`, `resposta_batida_existente`, `resposta_se_reutilizada` | Os kernels chamam `resposta_batida_existente` no dedup e `resposta_se_reutilizada` após a porta. A triagem chama a segunda no reuso, e ela delega à primeira. A v2 online lê `status` e `d.mensagem`, ficando com o aviso sem texto quando o campo falta. `apto` submete o formulário normal e o POST devolve o JSON cedo nos ramos de dedup, colisão e reuso. Os testes de API, F7 e offline também leem o status. `app/api/views.py:529–532,660–664` · `app/api/views_core.py:515–518,651–655` · `app/ponto/services/resposta_batida.py:49–75` · `app/ponto/services/triagem_batida.py:669–673,718–730` · `app/ponto/views.py:373–381` · `app/templates/ponto/bater_ponto_v2.html:169–186,365–377` · `app/templates/ponto/triagem/apto.html:204–230` · `app/api/tests/test_api_bater_ponto.py:271–283` · `app/ponto/tests/test_f7_ramo_quente.py:102–111` · `app/ponto/tests/test_batida_offline.py:78–89` |

**PWA/offline.** O aviso local usa tipo e rótulo do formulário e hora do navegador. O PWA guarda e reenvia o tipo a `/api/ponto/bater/`, lê o JSON de `2xx` e remove a fila sem usar `status`, `tipo` ou `mensagem`. A API pode gravar outro tipo ao sincronizar. O comando antigo `testar_pwa` ainda espera `200/201` ou `400` da rota offline aposentada, que já devolve `410`. `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/templates/ponto/triagem/apto.html:229–232,275–280` · `app/static/pwa.js:107–165` · `app/api/views.py:552–587` · `app/api/views_core.py:538–573` · `app/ponto/management/commands/testar_pwa.py:235–271` · `app/ponto/views.py:440–452`

### 3. Mordida em memória

Usei `unittest`, dublês de Django e Jinja2 para os fragmentos. Na cópia original passaram **2** testes AST do BUG127, **12** do contrato de tipo, **3** do relógio, **3** do painel/legado e **10** do C3 que dispensam `_meta` do ORM. Django integrado, navegador, banco, logs, ancestralidade Git e o recorte informado de 8.154 testes [nao verificado]. `app/api/tests/test_bug127_dedup_unico.py:66–93` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:327–550` · `app/core/tests/test_selo_teste_sem_relogio.py:66–84` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:95–205` · `app/ponto/tests/test_dedup_retratada_c3.py:52–61,86–245`

| Mutação | Resultado |
|---|---|
| `{'status':'ja_registrada'}` direto ou segunda chamada direta a `resposta_batida_existente` | **Falhou nos dois kernels.** Uma segunda chamada via alias e um retorno montado com `payload['status'] = 'ja_registrada'` **passaram**. Trocar `ts_efetivo` por `agora` na atribuição original falhou. Sobrescrever `janela_ini` com `agora` logo antes da consulta passou. `app/api/tests/test_bug127_dedup_unico.py:54–93` · `app/api/views.py:526–532` · `app/api/views_core.py:512–518` |
| Mensagem direta ou expansão às 07h04 | **Falhou nos dois kernels.** Desligar `_mutacoes_de_payload` derrubou os 12 subcasos de expansão, `dict`, `update` e subscript. Com chave calculada `'mensa' + 'gem'`, a catraca e o C3 de criação passaram. Executei o mutante nos dois kernels com catálogo `E → Chegada`: às 07h03 saiu “Chegada registrada às 07:03” e às 07h04 saiu “Entrada registrada às 07:04”. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:240–263,293–314,402–419` · `app/ponto/tests/test_dedup_retratada_c3.py:129–147` · `app/api/views.py:781–792` · `app/api/views_core.py:775–786` |
| Reintroduzir literal de tipo | A fronteira falhou para `return 'S'` em `proximo_tipo_de` e para `TIPO_ENTRADA: str = 'E'` no catálogo. A varredura nominal ainda aceita a declaração anotada fora dessa fronteira. `app/ponto/turnos.py:2533` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:33–41,342–371` |
| Relógio e cor | Reintroduzir `timezone.now()` em `test_bater_turno_aberto_por_dia` falhou. Repor só a entrada da lista também falhou, assim como zerar o detector. Um comentário `# freeze_time` ainda basta para esconder uma leitura. Restaurar a cor por `turno_aberto` falhou na fixture das 12h30. `app/core/tests/testes_sem_relogio.txt:339–343` · `app/core/tests/test_selo_teste_sem_relogio.py:28–45,66–84` · `app/ponto/tests/test_bater_turno_aberto_por_dia.py:10–29` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:100–141` |

### 4. Classes

- **Segundo juiz e derivação paralela.** O juiz registrado da sugestão é `proximo_tipo_de`. Sobrevive `ponto.utils.proxima_batida_de`, que alterna pela última batida e cujo consumidor encontrado é o teste. No fluxo ativo, o POST HTML usa o `tipo` do formulário. Na fixture das 12h30, passei `S` e o ramo de registro recebeu `S` com `tipo_sugerido=E`. As listas de órfãs ainda pareiam sem ata, e `/ponto/turnos-abertos/` aplica o recorte próprio de 26 h. O censo B1 passou nas quatro verificações, com **78 B1, 81 derivações e 785 arquivos**. `app/core/juizes.py:215–219` · `app/ponto/utils.py:240–246` · `app/ponto/tests/test_proxima_batida.py:19–21` · `app/ponto/views.py:291–298,369–375,385–407` · `app/ponto/services/triagem_batida.py:176–209` · `app/ponto/utils_turno_orfao.py:19–47` · `app/core/tests/test_medida_turno_do_par.py:505–525,550–579`
- **Segundo escritor e campo com dois significados.** As três cascas gravam pela mesma porta. O segundo escritor de **resposta** é o HTML. Nele, `ja_registrada` pode ser só status/ID ou o retrato completo do reuso. `turno_aberto` é booleano no painel e no `/api/me`, e retrato ou `None` na triagem. O `tipo` da fila descreve o toque enfileirado, enquanto o `tipo` da resposta descreve a batida devolvida pelo servidor. `app/api/views.py:639–664` · `app/api/views_core.py:630–655` · `app/ponto/services/triagem_batida.py:193–205,669–730` · `app/ponto/services/resposta_batida.py:61–75` · `app/core/views.py:253–254,275–277` · `app/api/views.py:352–354,781–787` · `app/api/views_core.py:340–342` · `app/static/pwa.js:107–118`
- **Relógio, `except` e fallback.** O painel passa o mesmo `agora` às duas consultas. Continua possível chamar `proximo_tipo_de` sem instante e ler o relógio dentro do juiz. O HTML lê o relógio na triagem e de novo no ramo quente. O último delta não introduz `except` de produção. Permanecem o `except Exception` retroativo que troca os marcos por `None`, o retorno do tipo do cliente quando faltam marcos ou há ambiguidade e o `default:'E'` da v2. `app/core/views.py:242–259` · `app/ponto/turnos.py:2462–2485,2488–2502` · `app/ponto/services/triagem_batida.py:129–130,629–632` · `app/api/views.py:575–587` · `app/api/views_core.py:561–573` · `app/templates/ponto/bater_ponto_v2.html:104`
- **Batida de chão em runtime.** O último delta preserva as guardas do POST. S126 sinaliza e segue para o registro. Uma entrada com turno aberto fora desse ramo ainda retorna a confirmação antes de chegar à porta. A v2 ainda aborta o envio sem selfie e prossegue sem GPS. Os kernels mantêm `403` por situação e `400` por tipo inválido. Na porta, competência fechada poupa o fato de chão, e a colisão oposta automática continua podendo devolver `None`. `CLAUDE.md:145–148` · `app/ponto/views.py:298–353,369–375` · `app/templates/ponto/bater_ponto_v2.html:335–347,357–363` · `app/api/views.py:401–425` · `app/api/views_core.py:387–411` · `app/ponto/registro_batida.py:153–175`

## 30/11 06:44 · sessao d5014332c34b · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 2

## FILA

- **#1a, árvore declarada × árvore lida.** O handback declara um OID e o Git prova o vínculo desse OID com a obra. O checkout e os arquivos efetivamente lidos pelo verificador ficam [nao verificado]. `.claude/agents/verificador.md:19–21`, `bin/disjuntor.py:674–699`, `bin/disjuntor.py:1111–1121`
- **GC.** Se a árvore histórica A deixa de resolver com RC 1, uma árvore D de OID diferente, igual a A fora de `app/docs/`, pode passar sem recriar A. `bin/disjuntor.py:1010–1022`, `bin/disjuntor.py:1060–1076`
- **Meta e observações herdadas.** `verificad0r` passa como nome de outro papel e pula a varredura. `aid=""` em `b3_sem_obra_obs` torna a lista ilegível. Em `b3_sem_obra` legado, o mesmo ID pode ser deduplicado antes da validação. Incidência e vocabulário efetivo do harness [nao verificado]. `bin/disjuntor.py:919–964`, `bin/disjuntor.py:3344–3389`
- **Estoque informado.** O anexo relata 108 entradas sem a marca, das quais 7 disparadas. A contagem em produção e o formato dessas entradas ficam [nao verificado]. A regra para uma entrada legada preservada está em `bin/disjuntor.py:1040–1050`, `bin/disjuntor.py:1597–1609`.

## 1b — Prova envelhecida

**Curados o intervalo entre os dois comandos Git da c11 e a omissão das ACHADO ativas.** O `git log --all` agora traz OID, árvore e mensagem juntos. A dívida de vínculo de A, a ACHADO ativa, passa a ser reprovada no merge mesmo quando só A ganha vínculo com Y. Nas sondas c11 → c12, a ref de Y criada no `diff-tree` e a ref de Y só sobre A mudaram de RC 0 para RC 4. `bin/disjuntor.py:1085–1086`, `bin/disjuntor.py:1111–1121`, `bin/disjuntor.py:1371–1372`, `bin/disjuntor.py:1837–1842`, `bin/tests/test_b3_solta_sozinho.sh:760–779`

**O limite declarado é inexato e há outros cortes.** A fronteira é a enumeração que respondeu pelo vínculo daquela obra. Na sonda, a ref de Y apareceu após a captura da saída Git, antes de ela ser devolvida ao Python, e o merge deu RC 0. O seguinte deu RC 4. Um merge com duas obras também aceitou uma ref contra X criada durante a prova de Z, antes do último `git log --all` do merge. O laço já tinha encerrado X. O hook ainda executa o juiz LEI-AKITA depois do retorno do B3. `bin/disjuntor.py:1113–1121`, `bin/disjuntor.py:1815–1853`, `bin/commit_msg.sh:39–43`

**Há uma janela antes do próprio log.** Na sonda, uma árvore histórica H fora das ACHADO ativas retornou RC 1 no `rev-parse`. H voltou a existir e ganhou ref antes do `log --all`. Como o log só decide o vínculo da aprovada e das ACHADO ativas, o veto de H, igual à aprovada fora de `app/docs/`, ficou com a resposta anterior. Resultado RC 0 e, na tentativa seguinte, RC 4. O limite anterior de dono inalcançável também permanece. `bin/disjuntor.py:1060–1086`, `bin/disjuntor.py:1102–1121`

## 2 — Registro parcial e concorrência

- **Os dois cenários dirigidos estão curados.** O legado preenchido sem a marca continua inelegível depois do rearme. Na entrada nova do teste, contar um ACHADO com histórico ilegível grava `False` na mesma transação, e recuperar a forma da lista depois preserva `False`. Os dois merges passaram de RC 0 na c11 para RC 3 na c12. `bin/disjuntor.py:1033–1050`, `bin/disjuntor.py:1316–1339`, `bin/disjuntor.py:1454–1458`, `bin/disjuntor.py:1597–1609`, `bin/tests/test_b3_solta_sozinho.sh:825–861`
- **Ainda nasce entrada com cobertura incompleta.** No leitor real, `agent-r#1.jsonl` produz a chave `r#1` para a primeira ocorrência. `_rep_da_chave` a procura sob o agente `r`. Na sonda, sem esse outro agente, a reprovação ACHADO de A foi contada, o histórico ficou ausente e `arvores_completas` ficou `True`. Após rearme, outro transcript reprovou C, aprovou D igual a A fora dos docs e o merge deu RC 0. O formato de IDs emitido pelo harness real fica [nao verificado]. `bin/disjuntor.py:949–979`, `bin/disjuntor.py:1316–1337`, `bin/disjuntor.py:1454–1458`
- **Há caminho para legado vazio.** `b3[X] = {}` com triagem existente é substituído por `_b3_nova()` no rearme, pois `not r` também aceita o dicionário vazio. Na sonda, ACHADO e aprovação posteriores soltaram com RC 0. Uma entrada legada preenchida mantém a ausência da marca. A presença de entradas vazias no estoque informado fica [nao verificado]. `bin/disjuntor.py:1033–1050`, `bin/disjuntor.py:1592–1609`
- **A segunda decisão fecha a intercalação testada.** Com amarra, o merge lê a decisão sob `flock`, roda o Git fora da trava e consulta o mesmo juiz de novo. Rearme entre as leituras deu RC 4, e rearme seguido de disparo deu RC 3. Um disparo logo após a segunda trava deu RC 0 e depois RC 3. Sem amarra, X tem uma leitura só. Na sonda com X e Z, X disparou durante o Git de Z e o merge devolveu RC 0. Um handback posterior à leitura do transcript em T2 também fica fora daquela leitura, e o merge consulta sem transcript. `bin/disjuntor.py:351–402`, `bin/disjuntor.py:1285–1297`, `bin/disjuntor.py:1420–1426`, `bin/disjuntor.py:1815–1853`

## Quem escreve e quem lê

| Dado | Escrita | Leitura |
|---|---|---|
| `reps_solta` | `decide_b3._fn` grava com `arvore_solta`. DESENHO e rearme apagam o par. `bin/disjuntor.py:1370–1373`, `:1395–1400`, `:1604–1608` | `merge_obra`, via `_lista_de_oids`. `bin/disjuntor.py:1837–1839` |
| `arvores_completas` | `_b3_nova` dá `True`. `_fn` grava `False` quando conta ocorrência com OID que o histórico ilegível impediu de anotar. `bin/disjuntor.py:1033–1037`, `:1316–1339`, `:1597–1599` | `_historico_b3(completo=True)`, na candidata e no merge. `bin/disjuntor.py:1047–1050`, `:1454–1458`, `:1837–1839` |
| `arvores_reprovadas` | `_fn` acrescenta antes de pular ocorrências arquivadas, inclusive a partir de meta ilegível. `_com_estado` persiste sob trava. `bin/disjuntor.py:382–402`, `:1316–1332` | O próprio escritor valida a forma. Candidata e merge exigem a marca de completude. `_reprovada_veta` consulta o objeto no Git. `bin/disjuntor.py:1040–1076`, `:1323–1330`, `:1454–1458`, `:1837–1839` |
| `registro` | `decide_b3` copia a entrada inteira, `julga_b3` encaminha e `estado_b3` publica a cópia em `solta`. `bin/disjuntor.py:1293–1297`, `:1407`, `:1436`, `:1503–1524` | `merge_obra` usa a primeira cópia como insumo e compara com a segunda. `bin/disjuntor.py:1837–1852` |
| Vínculo árvore–obra | Git fornece a árvore e a mensagem dos commits tornados alcançáveis por refs ou HEAD. A fixture usa `commit-tree` e `update-ref`. O hook monta seu objeto sem mover ref. `bin/tests/test_b3_solta_sozinho.sh:48–54`, `bin/commit_msg.sh:7–9`, `:20–26` | `_tree_da_obra` exige ao menos um commit por árvore e que todos os encontrados declarem exatamente a obra. `_obras_do_texto` é o parser compartilhado com o merge. `bin/disjuntor.py:1089–1121`, `:1797–1801` |

**Alcance da re-prova.** `_solta_vale` é o mesmo predicado Git, com a mesma aprovada e as mesmas ACHADO ativas no vínculo. Para o veto, a decisão usa `histórico ∪ selos legíveis` e o merge usa o histórico persistido. Eles coincidem quando a admissão gravou todos os OIDs. No caso `r#1`, o selo ainda entra na união da decisão enquanto o histórico fica sem A. Independência, ordem temporal e elegibilidade são julgadas na candidata. `bin/disjuntor.py:1085–1086`, `:1316–1337`, `:1448–1488`, `:1837–1839`

## RED, mutantes e classes

- **RED e controles.** Reproduzi em memória, com os blobs compatíveis com o delta e Git e persistência simulados, os seis resultados c11 → c12: ref no meio `0→4`, alcance sobre A `0→4`, disparo `0→3`, rearme `0→4`, legado `0→3` e nova parcial `0→3`. Histórico vetando e histórico ilegível deram `4→4`, com controle RC 0, e reprovação sem árvore deu `0→0`. Os logs RED integrais, os seis selos e os RCs integrais da suíte ficam [nao verificado]. A suíte cria e apaga temporários. `bin/tests/test_b3_solta_sozinho.sh:29–30`, `:760–882`, `:912–919`
- **Mutantes.** As 78 âncoras casam uma vez e as substituições passam na análise sintática. Nas sondas dirigidas, os novos e os realinhados alteraram as guardas que seus casos visam. O selo integral ainda aceita qualquer saída não zero como morte, inclusive RC 9 de preparo. `_shim_ok` confirma o status do processo intercalado, mas `pretool` também devolve 0 quando informa negativa em JSON, e `_pretool_sh` descarta esse JSON. `bin/tests/test_b3_solta_sozinho.sh:731–755`, `:952–976`, `:1005–1094`, `bin/disjuntor.py:3071–3096`
- **Regra apagada que escapa.** Retirar `completo=True` **só no merge** deixou pousar, na sonda, uma amarra com `reps_solta` válida, histórico legível e marca ausente. O caso legado do selo para antes, na candidata. O mutante `completa-nao-lida` tira a guarda compartilhada e morre por essa outra porta. `bin/disjuntor.py:1048–1050`, `:1454–1456`, `:1837–1839`, `bin/tests/test_b3_solta_sozinho.sh:825–835`, `:1080–1084`
- **Classes da obra.** Há um juiz triestado e um predicado Git. A divergência está na derivação dos insumos e na hora em que cada um é lido. Os escritores e as remoções dos campos estão na tabela. O CLI passa um `agora` às duas decisões. Uma chamada direta com `agora=None` aciona o fallback de relógio em cada decisão. Os `except` da c11 e da c12 são iguais. Histórico ilegível, RC 128 e vínculo sem prova recusam. Os pontos que ainda contam ausência a favor são o `[]` padrão do histórico quando a marca diz `True`, o selo perdido na resolução do ID e o RC 1 observado antes de H voltar. `bin/disjuntor.py:1047–1086`, `:1266`, `:1316–1337`, `:1503–1529`, `:1817–1852`, `:3552–3555`

## 30/11 06:35 · sessao f126f1bddb48 · E4C-F5-82-FALTA · censo · origem=Code

## Censo E4C-F5-82-FALTA

Na cópia, **A3, A4 administrativa, A8 e o 2º eleitor continuam vivos**. A5 é dívida de desempenho. A6 e os mutantes R3/R4 são dívida de selo. A corrida da **reabertura do questionário** já tem proteção própria. A correspondência da cópia com o hash informado, a incidência em produção e a execução dos REDs e mutantes ficam [nao verificado]. [fio.py:148](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/app/chamados/services/fio.py:148) · [fio.py:309](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/app/chamados/services/fio.py:309) · `app/chamados/services/acoes_disputa.py:105,264` · `app/chamados/services/explicador.py:166` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:272,304` · `app/api/views.py:1016`

**Mapa comum.** D = disputa, P = pergunta. A emissão grava dono e container de D, e o modelo carimba `aberta_em`. `fechar` grava `fechada_em`. `reabrir_admin` limpa o campo e incrementa `reaberturas_admin`. O nascimento de P grava `disputa` e `chamado_destino`. O reapontamento pode mudar o destino, e `gravar_dia_do_fato` atribui `data_evento`. No registro há C4 para permissão no chamado, C6 para vida de P e C7 para fechamento de D. Os seletores de D existem em `fio.py`, sem entrada própria no registro de juízes da cópia. `app/chamados/services/disputa_emissao.py:601,1137,1372` · `app/chamados/models.py:1921,2191,2411,3329` · `app/chamados/services/fio.py:120,160,972,1147` · `app/core/juizes.py:292–316`

| Item | Estado e contraexemplo | Escrita → leitura | RED, padrão e mão |
|---|---|---|---|
| **A3 · porta × cartão por dono** | **Vivo · ESTRUTURA.** Mesmo container, D própria fechada e D alheia fechada mais recente, ambas abaixo do limite. O cartão nomeia a própria e o POST reabre a alheia. `fio.py:232,363,386` · `acoes_disputa.py:264–268` | `fio.py` projeta alvo, visibilidade e contador. O modal lê os três. A porta chama o mesmo seletor com todas as fechadas do container. `fio.py:160,386–390` · `modal_fio.html:422–432` · `acoes_disputa.py:264` | GET e POST com as duas D. Cobrar o mesmo alvo e `fechada_em` e contador intactos na outra D. **Fonte única / um juiz por pergunta. Mão dupla** em `fio.py`, `acoes_disputa.py` e teste. `GLOSSARIO.md:11` · `PLANO-PADROES.md:55` · `bin/mao_unica.py:220–237` |
| **A4 · GET → POST** | **Vivo na reabertura administrativa · ESTRUTURA.** GET nomeia D1. D2 do mesmo dono fecha depois. Ao enviar o formulário antigo, a porta reabre D2. A reabertura do **questionário** já compara D e contagem anunciadas sob trava e tem RED para troca da eleita. `modal_fio.html:408–409,428–432` · `acoes_disputa.py:105–117,264–268` · `app/chamados/views.py:1418–1436` · `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:177` | O modal escreve o PK em `data-reabertura-admin` e envia `chamado_id`. `processar_post_fio` resolve o chamado, a ação reelege a fechada e `reabrir_admin` grava. `modal_fio.html:429–452` · `fio.py:709–734` · `acoes_disputa.py:255–268` · `app/chamados/models.py:2411–2423` | Enviar o formulário de D1 após fechar D2. Cobrar aviso de recarga e nenhuma reabertura. **Policy Enforcement Point / porta. Mão dupla** em `fio.py`, `acoes_disputa.py`, template e teste. `GLOSSARIO.md:33` · `bin/mao_unica.py:220–237` |
| **A5 · N+1 do explicador** | **Vivo em parte · desempenho.** D e P externas já vêm em lote. Cada D explicada com P datada ainda faz uma consulta de `Batida`. Uma D externa eleita diretamente pelo container pode ter zero P, e `or None` reabre a consulta individual de P. `fio.py:148,353–359,447–448` · `explicador.py:166–178` | `registrar_batida` grava colaborador, timestamp e tipo. O fio fornece P e guarda `ch.explicacao`. O explicador lê as batidas e consulta o **C7**, registrado. O modal e `desenlace` consomem a explicação. `app/ponto/registro_batida.py:170–178` · `fio.py:447–449,554` · `explicador.py:178–185` · `app/core/juizes.py:299` · `modal_fio.html:475–483` | Medir as consultas do explicador com 1 e N externas datadas, exigir custo em lote e explicações presentes, e incluir externa vazia com `[]` sem recarga de P. **Identity Map / carga por identidade. Mão dupla** em `fio.py`, `explicador.py` e teste. Alterar o escritor em `app/ponto/` faria **mão única**. `GLOSSARIO.md:31` · `bin/mao_unica.py:23,199–217` |
| **A6 · RED R4 sem mordida** | **Vivo · selo.** A desigualdade aceita inclinações iguais, inclusive crescimento linear nos dois lados. O teste conta queries e o GET só exige HTTP 200. O fio pode deixar `explicacao=None`, e o template omite o bloco. `test_e4c_f5_82c3c_cartao_misto.py:106,299–319` · `fio.py:449–451` · `modal_fio.html:475` | O montador escreve `ch.explicacao`, o modal lê e R4 mede apenas o total de consultas. O C7 julga fechamento. `fio.py:447–451` · `modal_fio.html:475–483` · `test_e4c_f5_82c3c_cartao_misto.py:299` · `app/core/juizes.py:299` | Exigir no HTML o texto da P externa em cada cartão e um teto para as consultas do explicador. Suprimir a explicação deve quebrar o teste. **Fitness function / selo. Mão dupla** no teste. `GLOSSARIO.md:14–15` · `bin/mao_unica.py:220–237` |
| **A8 · ordem dos externos** | **Vivo · ESTRUTURA, saída visível.** P#10 de 16/10 e P#11 de 15/10, ambas pendentes na mesma D externa. O modal imprime 16→15 pela carga por `id`. A consulta própria do explicador dá 15→16 por `(data_evento, pk)`. `fio.py:309–317,357–359` · `explicador.py:166–179` · `modal_fio.html:478–483` | `gravar_dia_do_fato` escreve a data. A carga do fio define a sequência, o explicador a preserva e o modal a imprime. `fio.py:972` · `explicador.py:168–179` · `modal_fio.html:478–483` | Criar P em ordem inversa à das datas e exigir a ordem cronológica no bloco da explicação, com empate por PK. **Fonte única** para a ordenação. **Mão dupla** em `fio.py`, `explicador.py` e teste. `GLOSSARIO.md:11` · `bin/mao_unica.py:220–237` |
| **Mutantes R3/R4** | **Dívida de selo.** O desempate R3 já está em `-aberta_em, -pk`, e o RED exige inclusive o `ORDER BY`. R4 tem o teste relativo descrito em A6. Mutantes específicos e prova de que morreram nesta cópia [nao verificado]. `fio.py:148–150,353–359` · `test_e4c_f5_82c3c_cartao_misto.py:272–319` | R3 lê `aberta_em` e PK no seletor compartilhado pelo unitário e pelo lote. R4 lê a carga externa e sua projeção no modal. `app/chamados/models.py:1921` · `fio.py:133,148,353,447` · `modal_fio.html:475–483` | R3 deve falhar ao retirar ou inverter `-pk`. R4 deve falhar ao recarregar P/batidas por D ou ao suprimir a explicação. **Fitness function / selo. Mão dupla** em testes de `app/chamados/`. `GLOSSARIO.md:14–15` · `bin/mao_unica.py:220–237` |
| **2º eleitor · API** | **Vivo · ESTRUTURA.** Duas D abertas do mesmo dono e container, com datas distintas. O queryset vem da mais nova para a mais antiga, e o dict da API deixa a mais antiga sobrescrever a nova. O fio elege a nova. Por destino, a API também faz `setdefault` em PK crescente e preserva a queda para o pai quando o destino está encerrado. `app/chamados/models.py:1969` · `app/api/views.py:1016–1040` · `fio.py:148–156` | `consulta_do_app` fornece as P. A API escreve os mapas locais e os lê para serializar `perguntas_disputa`, `disputa_id`, contador e permissão de correção. `app/chamados/services/pergunta_no_app.py:68–92` · `app/api/views.py:1033–1040,1167–1180` | GET de `/api/chamados/v2/` com duas abertas no container e, em outro cartão, duas P concorrentes por destino. Comparar `disputa_id` com o seletor e testar a queda para o pai. **Fonte única / um juiz por pergunta. Mão dupla** em `app/api/views.py`, `fio.py` e teste da API. `app/api/urls.py:73` · `PLANO-PADROES.md:55` · `bin/mao_unica.py:220–237` |

Os nomes curtos da tabela referem-se a `app/chamados/services/` para os serviços, `app/templates/chamados/partials/modal_fio.html` para o template, `app/chamados/tests/` para o selo 8.2 e `app/docs/` para os padrões. Mão julgada nos caminhos propostos, com o registro da cópia. Na L-099, os contraexemplos são de **ESTRUTURA**. As consultas e a cobertura de testes são as dívidas descritas acima. `bin/mao_unica.py:165–187,220–237` · `app/docs/ESTRUTURAL.md:29–39`

### Perguntas de lei

1. **A3.** A reabertura administrativa exige **mesmo dono e mesmo container**? Qual deve ser a resposta quando a única fechada no container é alheia? `app/chamados/services/fio.py:232–240,363` · `app/chamados/services/acoes_disputa.py:262–268`
2. **A4.** O POST administrativo deve recusar quando o alvo anunciado mudou e pedir recarga, como já faz a porta do questionário? `app/templates/chamados/partials/modal_fio.html:408–409,429–432` · `app/chamados/services/acoes_disputa.py:105–117,264`
3. **API.** O seletor comum deve reger o `disputa_id` do app com qual universo de donos e destinos, dada a queda atual para o pai quando o destino está encerrado? `app/api/views.py:1016–1040,1172–1180` · `app/chamados/services/fio.py:136–156`

## 30/11 06:30 · sessao f6b8a19b693e · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Corrigi as seis falhas do anexo em quatro arquivos da cópia. O diff acrescenta **0 `except`**, e os tetos dos selos foram preservados. `ponto/tests/test_contract_no_raw_tipo_judgment.py:47,328,423`, `api/tests/test_bug127_dedup_unico.py:68`, `templates/ponto/bater_ponto_v2.html:162`, `core/tests/testes_sem_relogio.txt:342`.

**Onde mora o dedup e quem escreve e lê**

- **API.** Há uma consulta antecipada de batida do mesmo tipo, na janela de ±5 minutos de `ts_efetivo`, em cada kernel. Os dois leem o mesmo escritor de `ja_registrada`, `resposta_batida_existente`. O reuso por chave exata da porta também lê esse escritor. A casca HTML tem um segundo escritor de payload na fronteira, próprio do legado. `api/views.py:527–532,662–664`, `api/views_core.py:513–518,653–655`, `ponto/registro_batida.py:150–152`, `ponto/services/resposta_batida.py:49–72`, `ponto/services/triagem_batida.py:667–673`.
- **Tela v2.** `v2RespostaDoServidor` lê `d.mensagem`. `v2Sucesso` e `v2Aviso` escrevem o texto no elemento `data-col="mensagem"` do próprio overlay. `templates/ponto/bater_ponto_v2.html:160–183`.
- **Selos.** `codigo_de` fornece a fonte sem prosa ao contrato de tipo e ao selo do dedup. O ajudante de mutação recebe o arquivo e o mutante por argumento, eliminando as quatro closures em laço. A lista de relógio perdeu a entrada do teste que já fornece uma data fixa. Seus leitores são o selo e o placar. `core/censo_fonte.py:110–113`, `ponto/tests/test_contract_no_raw_tipo_judgment.py:193–195,328–334`, `api/tests/test_bug127_dedup_unico.py:46–47`, `ponto/tests/test_bater_turno_aberto_por_dia.py:15–29`, `core/tests/testes_sem_relogio.txt:342`, `core/tests/test_selo_teste_sem_relogio.py:62–74`, `bin/placar_code.sh:458`.

**RED observado em memória.** Restaurar a leitura crua fez o O20 acusar um contrato com teto zero. Repor `children[1]` ou `lastElementChild`, um por vez, fez o selo JS acusar a posição correspondente. Restaurar a linha na lista fez o selo de relógio apontar o teste já curado. `core/tests/test_o20_contrato_julga_codigo.py:170–209`, `core/tests/test_selo_js_por_posicao.py:14–22`, `core/tests/test_selo_teste_sem_relogio.py:72–74`.

Nos dois kernels, duplicar o bloco de dedup fez a contagem ir de 1 para 2, e apagar o bloco fez cair para 0. Duplicar só o retorno via serializador também deu 2, e inserir um retorno local `dict(status='ja_registrada')` foi barrado. No serializador comum, duplicar ou apagar o escritor deu 2 ou 0. `api/tests/test_bug127_dedup_unico.py:68–83`, `api/views.py:529–532`, `api/views_core.py:515–518`, `ponto/services/resposta_batida.py:61–72`.

**Verificação local.** Passaram 18 testes de fonte com `unittest`, incluindo todo o módulo do contrato de tipo, e dois casos isolados do legado e do glifo. Os três status da v2 escreveram no elemento nomeado com os filhos reordenados em um DOM simulado. `ponto/tests/test_contract_no_raw_tipo_judgment.py:327`, `api/tests/test_bug127_dedup_unico.py:66`, `ponto/tests/test_bater_legado_tipo_sugerido.py:174`, `ponto/tests/test_glifo_saida.py:6`, `templates/ponto/bater_ponto_v2.html:160–183`.

A suíte Django solicitada parou na importação de `django.core`. O Ruff com `ruff.toml` parou porque o executável estava ausente. A inspeção por AST confirmou a remoção das quatro closures. A suíte completa, o resultado do Ruff e a certificação pelo Code e pelo Opus ficam **[nao verificado]**. `manage.py:9–18`, `requirements.txt:13,34`, `ponto/tests/test_contract_no_raw_tipo_judgment.py:328–334`.

LEI-AKITA: origem=ponto/services/resposta_batida.py:61 e core/censo_fonte.py:110, testemunha=api/tests/test_bug127_dedup_unico.py:68 e templates/ponto/bater_ponto_v2.html:163, RED=dedup duplicado ou apagado em api/views.py:529 e api/views_core.py:515, quem-mais-le=api/views.py:662 e api/views_core.py:653, juizes novos=0 em api/views.py:529 e api/views_core.py:515, padrao=Single Source of Truth

_9500 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
