# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 05:10** · publicado em **30/11/2026 05:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 05:10 · sessao 5738a71526ed · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Implementei a tipo10 na cópia. A triagem e os dois kernels de `/api/me` agora publicam a entrada devolvida por `turno_aberto_de`. Removi `_turno_aberto_raw` e `primeira_entrada_gravada`. A caracterização por dia passou a consultar o juiz porque sua janela admite um turno vivo iniciado em outra data. `ponto/services/triagem_batida.py:193` · `api/views.py:304` · `api/views_core.py:292` · `ponto/turnos.py:2332` · `ponto/tests/test_bater_turno_aberto_por_dia.py:17`

### RED-CERTO

| Teste | Saída e mutante em memória | [nao verificado]
|---|---|
| Catraca estrutural | Na tipo9, acusou 5 ocorrências em cada kernel e 2 no ramo legado. Na tipo10, os três ficaram em zero e o teto de comparação crua continuou em zero. O rastreio da tipo9 devolveu `[]` para os cinco mutantes. A catraca nova acusou o desvio matinal do ver7 com `entrada='E'` e `f'{tipo}' == entrada`, `format(tipo)`, `'%s' % tipo`, `catalogo.get(tipo)` e o ternário com `'Entrada'`. Fazer cada regra do detector devolver `[]` derrubou seu respectivo teste. `ponto/tests/test_contract_no_raw_tipo_judgment.py:242` · `ponto/tests/test_contract_no_raw_tipo_judgment.py:247` · `ponto/tests/test_contract_no_raw_tipo_judgment.py:316` · `ponto/tests/test_contract_no_raw_tipo_judgment.py:335` |
| Serializador | As **25.920 combinações** passaram na tipo9 e na tipo10. O ver7 derrubou 720 casos do catálogo alternativo. Às 07:03, a saída foi `'Entrada registrada às 07:03' != 'Chegada registrada às 07:03'`. `ponto/tests/test_dedup_retratada_c3.py:52` |
| Legado com ata | Na tipo9 e ao restaurar `_turno_aberto_raw if _tad(...) else None`, a saída foi `unexpectedly None`, `apto.html != turno_confirmar.html` e `Called 1 times` no ramo de registro. Com a cura, o retrato aponta para a entrada das 23:00 e o POST abre a confirmação sem chamar o ramo. `ponto/tests/test_bater_legado_tipo_sugerido.py:126` |
| `/api/me` | Na tipo9 e ao restaurar `primeira_entrada_gravada` com a consulta antiga, os dois kernels deram `None != '22:00'`. Com a cura, ambos devolvem `22:00`. `ponto/tests/test_api_me_hora_entrada.py:13` |
| POST confirmado | A asserção restaurada passou na tipo9 e na tipo10. Forçar o retorno da v2 deu `bater_ponto_v2.html != apto.html`. Retirar `sucesso` do contexto final deu `None is not True`. `ponto/tests/test_bater_legado_tipo_sugerido.py:119` |

A rodada em memória teve **63 testes verdes**, incluindo C1–C4, legado, paridade dos kernels e selos estáticos. Rodei também os três casos da caracterização por dia com dublês. Usei Jinja2 para o fragmento do formulário. Admin e os 12 módulos vizinhos integrados pararam no import por falta de `django.test`, `django.contrib` ou `freezegun`. O verde integrado fica **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. `ponto/tests/test_bater_legado_tipo_sugerido.py:95` · `ponto/tests/test_bater_turno_aberto_por_dia.py:17` · `ponto/tests/test_chokepoint_batida_gate.py:79` · `docs/LEIS.md:147`

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `turno_aberto` | O juiz devolve o `Turno`. A triagem escreve o retrato que a guarda do POST, `apto` e `turno_confirmar` leem. Os dois `/api/me` publicam o booleano. `ponto/turnos.py:2320` · `ponto/services/triagem_batida.py:194` · `ponto/views.py:339` · `templates/ponto/triagem/apto.html:56` · `templates/ponto/triagem/turno_confirmar.html:6` · `api/views.py:352` · `api/views_core.py:340` |
| `hora_entrada` | Os dois `api_me` escrevem a hora local de `Turno.entrada.timestamp`. Leitor no cliente nativo **[nao verificado]**. `api/views.py:353` · `api/views_core.py:341` |
| `tipo_sugerido` | A triagem escreve o resultado de `proximo_tipo_de`. A view lê para indexar o catálogo. Legado e v2 leem no botão e no hidden. `/api/me` publica o mesmo juiz como `proxima_batida`. `ponto/turnos.py:2488` · `ponto/services/triagem_batida.py:209` · `ponto/views.py:283` · `templates/ponto/triagem/apto.html:88` · `templates/ponto/bater_ponto_v2.html:104` · `api/views.py:354` · `api/views_core.py:342` |
| `rotulo_tipo_sugerido` | A view escreve a partir de `rotulos_batida`. O legado lê no botão e no `data-rotulo` usado pelo aviso offline. A v2 lê o mapa diretamente. `ponto/views.py:270` · `ponto/views.py:283` · `templates/ponto/triagem/apto.html:88` · `templates/ponto/triagem/apto.html:280` · `templates/ponto/bater_ponto_v2.html:105` |
| `rotulo_batida` | O ramo de registro escreve do catálogo usando o tipo devolvido pela porta. `apto` e v2 leem no sucesso HTML. A v2 online lê a `mensagem` serializada pelos kernels. `ponto/services/triagem_batida.py:765` · `templates/ponto/triagem/apto.html:15` · `templates/ponto/bater_ponto_v2.html:51` · `templates/ponto/bater_ponto_v2.html:160` · `api/views.py:787` · `api/views_core.py:781` |
| Código enviado | Legado e v2 escrevem o hidden a partir da sugestão. A confirmação envia `E` com `confirmar=sim`. A PWA grava o código na fila e o reenvia à API. A view lê o POST e encaminha E/S ao ramo. Os kernels leem `request.data`, validam o código e podem corrigi-lo pelo juiz ao vivo ou pelos marcos no retroativo. `registrar_batida` grava o tipo efetivo. `templates/ponto/triagem/apto.html:88` · `templates/ponto/bater_ponto_v2.html:368` · `templates/ponto/triagem/turno_confirmar.html:11` · `static/pwa.js:107` · `static/pwa.js:143` · `ponto/views.py:292` · `ponto/views.py:369` · `api/views.py:418` · `api/views.py:557` · `api/views_core.py:404` · `api/views_core.py:543` · `ponto/registro_batida.py:182` |

LEI-AKITA: origem=`turno_aberto_de`, `proximo_tipo_de` e `Batida.TIPO_CHOICES` (`ponto/turnos.py:2320`, `ponto/turnos.py:2488`, `ponto/models.py:12`), testemunha=triagem, `/api/me` e serializador (`ponto/services/triagem_batida.py:193`, `api/views.py:304`, `api/views_core.py:292`, `ponto/services/resposta_batida.py:16`), RED=ata 23:00, virada 22:00 e ver7 07:03 (`ponto/tests/test_bater_legado_tipo_sugerido.py:126`, `ponto/tests/test_api_me_hora_entrada.py:13`, `ponto/tests/test_dedup_retratada_c3.py:52`), quem-mais-le=painel e ping geo (`core/views.py:177`, `ponto/views.py:3136`, `api/views.py:2359`, `api/views_core.py:877`), juizes novos=0 (`core/juizes.py:215`), padrao=Single Source of Truth

## 30/11 04:47 · sessao e219d329f92f · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 2

### BLOQUEIA 1 — O mutante da ver6 caiu, mas o selo ainda deixa passar rótulo fora do catálogo

- **Na cópia, os rótulos dos fluxos ativos de toque vêm do catálogo.** `rotulos_batida()` projeta `Batida.TIPO_CHOICES`. O legado usa essa projeção no botão, no aviso offline e no sucesso HTML. Na v2, o botão e o aviso offline leem a projeção, e o sucesso online mostra `mensagem` da API. Nos dois kernels, criação, dedup, reuso e colisão passam pelo serializador. Tipo desconhecido recebe mensagem genérica com o código. A colisão do legado devolve texto genérico, sem rótulo E/S. `app/ponto/models.py:12–15` · `app/ponto/services/resposta_batida.py:7–25,28–46,49–76` · `app/ponto/views.py:268–283` · `app/ponto/services/triagem_batida.py:713–725,757–761` · `app/templates/ponto/triagem/apto.html:15,85–98,275–280` · `app/templates/ponto/bater_ponto_v2.html:51,83,104–117,160–186,383–399` · `app/api/views.py:531–534,663–666,774–789` · `app/api/views_core.py:517–520,654–657,768–783`
- **Os REDs novos mordem os casos que exercitam.** Reintroduzi `str(tipo) == entrada` no ramo `ok`. A catraca acusou um sítio e o teste de `E` nova com catálogo `E → Chegada` falhou nos dois kernels. Retirar do detector o tratamento de `str` ou a permissão do `.get()` adjacente à guarda também derrubou os respectivos REDs. `app/ponto/services/resposta_batida.py:16–25` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:82–86,134–155,291–319` · `app/ponto/tests/test_dedup_retratada_c3.py:95–110`
- **A classe segue aberta.** Em memória, troquei `str(tipo)` por `f'{tipo}'` e limitei o desvio à manhã. A catraca marcou zero sítios e os 45 testes C1–C4 passaram. Uma `E` nova às 07:03 com catálogo `E → Chegada` respondeu **“Entrada registrada às 07:03”**. O detector perde a origem dentro da f-string, e o ensaio de batida nova usa 18:03. Há ainda falso positivo: `catalogo.get(tipo)` passa logo após a guarda, mas inserir uma atribuição sem efeito sobre o mapa entre a guarda e a leitura volta a acusar um sítio. `app/ponto/services/resposta_batida.py:16–25` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:51–58,134–155,183–191` · `app/ponto/tests/test_dedup_retratada_c1.py:19–27` · `app/ponto/tests/test_dedup_retratada_c3.py:95–110`

### BLOQUEIA 2 — O legado ainda grava entrada com turno vivo sem a confirmação extra

- **A regressão da tipo8 foi corrigida no ramo comum.** O botão usa `proximo_tipo_de`. No POST, uma `E` com `turno_aberto` preenchido e sem `confirmar` guarda GPS e selfie na sessão e retorna antes do registro. Na sonda da `E` de 15 horas com regularização pendente, houve confirmação e zero chamadas à porta. O teste de volta do almoço também caiu ao remover a guarda ou restaurar o predicado da tipo8. `app/core/juizes.py:215–219` · `app/ponto/services/triagem_batida.py:198–219` · `app/templates/ponto/triagem/apto.html:85–98` · `app/ponto/views.py:244–254,298,339–353,369–375` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:79–107`
- **Há um caminho fora da faixa de 14 horas.** Na sonda em memória, um intermitente tinha `E 23:00` na véspera e `S 07:00 → S 10:00` no dia. A ata deu papel `E` à `S` das 07:00. Para o juiz, `07:00 → 10:00` fechou e a `E` das 23:00 continuou viva. A triagem pareou pelos tipos gravados, ficou sem retrato aberto e publicou `turno_aberto=None`, embora o juiz tivesse devolvido um turno. Às 11:00 a sugestão era `E`. O POST sem `confirmar` passou pela view e pela porta real, com armazenamento em memória, e criou outra `E`. É a derivação paralela que decide se a guarda tem insumo. O RED do almoço usa ata vazia e dubla o ramo de registro. `app/ponto/juiz_batida.py:194–198,230–264` · `app/ponto/turnos.py:1377–1421,1802–1806,2309–2329,2502–2515` · `app/ponto/services/triagem_batida.py:175–206,660–668,698–712` · `app/ponto/views.py:339–353,369–375` · `app/ponto/registro_batida.py:182–187` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:41–44,74–78`
- **S126 também tem um caminho sem confirmação.** Na mesma sonda de 15 horas, retirar a regularização pendente fez o primeiro `if` criar o chamado, pular o `elif` de confirmação e gravar a `E` para revisão. Esse caminho é anterior ao delta e tem teste que exige a gravação. `app/ponto/services/triagem_batida.py:17–30,205–223,691–710` · `app/ponto/views.py:298–339,369–375` · `app/ponto/tests/test_f7_ramo_quente.py:113–127`

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `tipo_sugerido` | A triagem escreve o retorno de `proximo_tipo_de`. A view lê para indexar o catálogo. O legado lê no hidden e na cor. A v2 lê no selo, hidden, cor e texto do botão. `/api/me` publica o mesmo juiz sob a chave `proxima_batida`. `app/ponto/services/triagem_batida.py:198–204` · `app/ponto/views.py:280–283` · `app/templates/ponto/triagem/apto.html:88–97` · `app/templates/ponto/bater_ponto_v2.html:83,104–117` · `app/api/views.py:308–309,356` · `app/api/views_core.py:296–297,344` |
| `rotulo_tipo_sugerido` | A view escreve ao indexar `rotulos_batida`. `apto` lê no botão e em `data-rotulo`, que o JS lê no aviso offline. A v2 usa o mapa diretamente. O cartão de `apto` e as telas de confirmação e regularização também leem o mapa. `app/ponto/views.py:268–283` · `app/templates/ponto/triagem/apto.html:39–59,88–97,280` · `app/templates/ponto/bater_ponto_v2.html:83,104–117,386,399` · `app/templates/ponto/triagem/turno_confirmar.html:6–18` · `app/templates/ponto/triagem/turno_regularizar.html:16–28` |
| `rotulo_batida` | O ramo de registro escreve com o `tipo` do objeto devolvido pela porta. `apto` e v2 leem no título de sucesso HTML. A v2 online lê `mensagem` da API, também calculada com o tipo gravado. `app/ponto/services/triagem_batida.py:723–725,757–761` · `app/templates/ponto/triagem/apto.html:15` · `app/templates/ponto/bater_ponto_v2.html:51,160–186` · `app/api/views.py:774–789` · `app/api/views_core.py:768–783` |
| POST `tipo` | `apto` envia o hidden. `turno_confirmar` envia `E` e `confirmar=sim`. Os formulários frios usam `tipo` como ação, com `regularizar_saida` e `solicitar_anuencia`. A view lê, despacha as ações e encaminha `E/S` ao registro. A v2 envia seu hidden via `FormData`. Offline, os dois templates entregam o código a `pwa.js`, que o grava na fila e reenvia à API. Os kernels leem `request.data`, validam `E/S`, fazem dedup e podem corrigir o código pelo juiz ao vivo ou pelos marcos no retroativo. A escrita da `Batida` nas três cascas passa por `registrar_batida`. `app/templates/ponto/triagem/apto.html:88,204–232,275` · `app/templates/ponto/triagem/turno_confirmar.html:9–14` · `app/templates/ponto/triagem/turno_regularizar.html:19–21` · `app/templates/ponto/triagem/fora_horario.html:20–24` · `app/ponto/views.py:291–296,355–375` · `app/templates/ponto/bater_ponto_v2.html:357–399` · `app/static/pwa.js:107–122,137–157` · `app/api/views.py:420–427,528–589,647–663` · `app/api/views_core.py:406–413,514–575,638–654` · `app/ponto/services/triagem_batida.py:698–712` · `app/core/portas.py:98–105` |

### FILA

- **Asserções antigas.** A troca do primeiro POST de `apto.html` para `turno_confirmar.html` acompanha a regra restaurada. O POST confirmado ainda exige uma chamada com `E`, mas descarta o render. Um mutante que devolve a v2 no POST que chega ao registro passou. No C3, a mensagem exata `Partida registrada às 18:03` passou a usar a hora do objeto gravado. Isso exige fidelidade ao objeto, mas afrouxa a cobrança de `18:03` naquele caso. Outros testes fixam o instante gravado. C2 preserva o subcaso de `S` e adiciona `E`, status e chamada à porta. Justificativa para perder a asserção do render final e a hora fixa no próprio caso [nao verificado]. `app/ponto/tests/test_bater_legado_tipo_sugerido.py:89–107` · `app/ponto/tests/test_dedup_retratada_c2.py:296–308` · `app/ponto/tests/test_dedup_retratada_c3.py:95–110,134–142` · `app/ponto/tests/test_dedup_retratada_c4.py:59–66`
- **Clique e telas fora do toque.** Passaram no RED legado tanto a troca do hidden para `S` antes de `submit()` quanto o retorno de rótulos literais no aviso offline. O RED renderiza o formulário e monta o POST diretamente. Na cópia, há uma rota do DP que de fato mostra `Entrada` ou `Saída` por literal, em `/ponto/offline-pendentes/`. O template antigo `bater_ponto.html` também conserva literais. As rotas de toque verificadas selecionam a triagem ou a v2. Uso do template antigo por outra rota [nao verificado]. `app/ponto/tests/test_bater_legado_tipo_sugerido.py:84–105` · `app/templates/ponto/triagem/apto.html:227–232,275–280` · `app/ponto/urls.py:11–12,79` · `app/ponto/views.py:244–254,379–381,457–469,511–516` · `app/templates/ponto/batidas_offline_pendentes.html:59–64` · `app/templates/ponto/bater_ponto.html:22,546,602`
- **Limites da verificação.** O delta de produção fornecido troca a guarda da view, sem acrescentar escritor, leitura de relógio, `except` ou fallback. A rodada em memória teve 57 testes verdes, incluindo os três selos estáticos da porta, e um erro de dependência no teste de admin. Usei Jinja2 no fragmento do botão e dublês de ORM. Django integrado, admin, Chromium, incidência em produção e ancestralidade Git [nao verificado]. `app/ponto/views.py:298–353` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:9,41–62,84–86` · `app/ponto/tests/test_chokepoint_batida_gate.py:42–95`

## 30/11 04:38 · sessao a10089d17300 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Restaurei a guarda da tipo7 no POST legado. Com `E 07:02`, `S 12:01` e toque às `12:30`, o formulário renderiza `E` e **REGISTRAR CHEGADA**. O POST desse valor sem `confirmar` abre `turno_confirmar.html`, guarda o GPS na sessão e interrompe o registro. Com `confirmar=sim`, encaminha `E` ao ramo de registro. `app/ponto/views.py:339–353` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:16–24,79–107`

A catraca AST passou a seguir a origem do tipo através de `str()` e de aliases. Ela aceita `catalogo.get(tipo)` imediatamente após a guarda de pertinência do catálogo. A cobertura de comportamento usa `E → Chegada` e `S → Partida` para criação, dedup com mensagem, reuso e colisão nos dois kernels, e para criação e reuso no legado. O dedup antecipado do legado devolve status e ID. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:82–191` · `app/ponto/tests/test_dedup_retratada_c3.py:58–110` · `app/ponto/tests/test_dedup_retratada_c2.py:296–308` · `app/ponto/services/triagem_batida.py:662–668`

### RED-CERTO

| Caso | Saída observada e mutante |
|---|---|
| Origem em `str()` | Na tipo8 e com o mutante que trata `str(...)` como opaco, os dois subcasos deram `Lists differ: [] != [5]`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:291–306` |
| `.get()` após a guarda | Na tipo8 e com o mutante que remove o reconhecimento da consulta validada, saiu `Lists differ: [5] != []`. Com a cura, trocar o índice do serializador por `.get(tipo)` deu zero sítios na catraca e quatro testes de comportamento verdes. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:308–319` · `app/ponto/services/resposta_batida.py:16–25` |
| Confirmação legada | Na tipo8, ao restaurar sua condição em memória e ao trocar a guarda por `elif False:`, saiu `'ponto/triagem/apto.html' != 'ponto/triagem/turno_confirmar.html'`. `app/ponto/views.py:339` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:91–107` |
| Rótulo da batida nova | O catálogo já funciona na tipo8 intacta. O mutante do laudo fixa `Entrada` quando `status == 'ok' and str(tipo) == entrada`, com `entrada = 'E'`. Nos dois kernels, saiu `'Entrada registrada às 18:03' != 'Chegada registrada às 18:03'`. Fixar `Entrada` para `E` em todos os status do serializador derrubou nove subcasos de dedup, reuso e colisão. Fixá-la na criação legada deu `('E', 'Entrada') != ('E', 'Chegada')`. `app/ponto/services/resposta_batida.py:16–25` · `app/ponto/services/triagem_batida.py:760` · `app/ponto/tests/test_dedup_retratada_c3.py:58–110` · `app/ponto/tests/test_dedup_retratada_c2.py:296–308` |

**Verificação local.** Passaram 51 testes focados. A prova do formulário usou Jinja2 para renderizar o fragmento e chamou a view com o valor renderizado. O teste do admin parou no import de `django.contrib`. `test_f7_ramos_frios`, `test_f7_ramo_quente`, clique em Chromium, suíte integrada e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_bater_legado_tipo_sugerido.py:84–107` · `app/ponto/tests/test_chokepoint_batida_gate.py:79` · `app/docs/LEIS.md:147`

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `tipo_sugerido` | A triagem publica o retorno de `proximo_tipo_de`. A view lê para buscar o rótulo. `apto` e v2 leem para preencher o hidden e apresentar o botão. `app/ponto/turnos.py:2492` · `app/ponto/services/triagem_batida.py:198–204` · `app/ponto/views.py:280–283` · `app/templates/ponto/triagem/apto.html:85–98` · `app/templates/ponto/bater_ponto_v2.html:83,104–117` |
| `rotulo_tipo_sugerido` | A view escreve a partir da projeção de `Batida.TIPO_CHOICES`. `apto` lê no texto do botão e em `data-rotulo`, que o aviso offline consome. A v2 lê o mapa `rotulos_batida` diretamente. `app/ponto/models.py:12–15` · `app/ponto/services/resposta_batida.py:7–13` · `app/ponto/views.py:268–283` · `app/templates/ponto/triagem/apto.html:88–97,280` · `app/templates/ponto/bater_ponto_v2.html:104–117,383–399` |
| `rotulo_batida` | `ramo_registrar_es` escreve usando o `batida.tipo` gravado. `apto` e v2 leem no sucesso HTML. No fluxo online da v2, os kernels publicam `mensagem` pelo serializador e o JavaScript a exibe. `app/ponto/services/triagem_batida.py:757–761` · `app/templates/ponto/triagem/apto.html:15` · `app/templates/ponto/bater_ponto_v2.html:51,160–184` · `app/api/views.py:789` · `app/api/views_core.py:783` |
| Código enviado | `apto` escreve o hidden e o formulário o envia. A view lê `POST['tipo']` via `.get()` e o encaminha ao ramo de registro quando cabível. O formulário de confirmação envia `E` e `confirmar=sim`. A v2 envia seu hidden por `FormData`. Offline, os dois templates passam o código ao `pwa.js`, que o guarda e reenvia à API. Os kernels leem `request.data.get('tipo')`. `app/templates/ponto/triagem/apto.html:88,204–232,275` · `app/ponto/views.py:291–296,369–377` · `app/templates/ponto/triagem/turno_confirmar.html:9–14` · `app/templates/ponto/bater_ponto_v2.html:357–396` · `app/static/pwa.js:107–122,137–157` · `app/api/views.py:420` · `app/api/views_core.py:406` |

LEI-AKITA: origem=`proximo_tipo_de` e `Batida.TIPO_CHOICES` (`app/ponto/turnos.py:2492`, `app/ponto/models.py:12`), testemunha=formulário e respostas com Chegada/Partida (`app/ponto/tests/test_bater_legado_tipo_sugerido.py:84`, `app/ponto/tests/test_dedup_retratada_c3.py:95`), RED=tipo8 e mutantes em memória (`app/ponto/tests/test_contract_no_raw_tipo_judgment.py:291`, `app/ponto/tests/test_bater_legado_tipo_sugerido.py:96`), quem-mais-le=v2 e fila PWA (`app/templates/ponto/bater_ponto_v2.html:104`, `app/static/pwa.js:144`), juizes novos=0 (`app/core/juizes.py:215–219`, `app/ponto/views.py:339`), padrao=Single Source of Truth

## 30/11 04:29 · sessao 322cf141d7d0 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 2

## FILA

- **1a — árvore declarada × árvore lida.** O handback já manda declarar o `HEAD^{tree}` da árvore lida. O código extrai o OID declarado e exige que pelo menos um commit enumerado por `git log --all` tenha esse `%T` e que todos os commits enumerados com esse `%T` declarem exatamente a obra. Se B foi lida em Y, mas os únicos commits enumerados com B declaram X, declarar B para X ainda pode soltar. Uma saída de `rev-parse` vincularia o OID ao checkout no instante do comando. Os arquivos efetivamente lidos continuariam [nao verificado]. Os dois bloqueios abaixo se reproduzem com OIDs corretamente declarados. Os números of erecidos no laudo sobre transcripts reais e a projeção de 100% [nao verificado]. `.claude/agents/verificador.md:19–21`, `bin/disjuntor.py:690–739`, `bin/disjuntor.py:1074–1099`
- **GC.** O limite é maior que o descrito no laudo. Se o GC apagar a árvore reprovada A, uma árvore D de OID diferente, igual a A fora de `app/docs/`, pode soltar sem recriar A. Reproduzi com o `rev-parse` de A retornando 1. `bin/disjuntor.py:1010–1022`, `bin/disjuntor.py:1042–1058`
- **Observações herdadas.** Uma lista com `aid=""` gravada pela c10 continua ilegível para o contador e impede novos registros, inclusive de IDs válidos. Se `""` já estiver no campo legado `b3_sem_obra`, a deduplicação pula o ID antes de validá-lo e o recibo dá `[True]`, com zero observações novas. Reproduzi os dois estados em memória. Ocorrência em produção [nao verificado]. `bin/disjuntor.py:1286–1291`, `bin/disjuntor.py:3293–3344`

## Bloqueios e curas da ver7

| Item | Veredito |
|---|---|
| **1b — prova envelhecida** | **Aberto.** Se a ref de Y já aponta para B quando começa a re-prova, a c11 devolve RC 4. Se a ref passa a apontar para B **depois** do `git log --all` da re-prova, a consulta seguinte lê mensagens só dos OIDs já enumerados. A sonda devolveu RC 0 e a tentativa seguinte, RC 4. Há outra diferença de alcance: se só a árvore A do ACHADO ativo passa a ter vínculo com Y, a prova integral da decisão recusaria, mas o merge ainda pode aceitar B. [bin/disjuntor.py:1089](/home/ronald/codex_ws/188a4d269001cd032f6949a66fc5155340c2d190/bin/disjuntor.py:1089) `bin/disjuntor.py:1454–1459`, `bin/disjuntor.py:1793–1808` |
| **2 — reprovação pela metade e concorrência** | **Aberto.** Para registros novos, T1 grava a árvore junto com a reprovação e RC 128 veta a soltura. Ainda assim, reconstituí na c10 uma reprovação `r1` de A gravada sem A no histórico após RC 128. Na c11, rearmei, usei outro transcript para reprovar C e aprovar D, que só difere de A em `app/docs/`. O merge deu RC 0. Também reproduzi com estado inteiramente c11: o merge leu `LIVRE` com B, houve rearme e disparo por C, e a segunda leitura só aproveitou o histórico. Como C difere de B, o merge deu RC 0 com a obra já parada. A tentativa seguinte deu RC 3. [bin/disjuntor.py:1782](/home/ronald/codex_ws/188a4d269001cd032f6949a66fc5155340c2d190/bin/disjuntor.py:1782) `bin/disjuntor.py:1025–1032`, `bin/disjuntor.py:1292–1326`, `bin/disjuntor.py:1570–1576` |
| **3 — meta sem papel** | **Curado** para `{}`, `null`, vazio, espaço e `"verificador "`. A reprovação entra e a aprovação não habilita solta. O limite da guarda é sintático. `"verificad0r"` é aceito como declaração de outro papel e faz o handback ser pulado. O vocabulário efetivo do harness [nao verificado]. `bin/disjuntor.py:919–964` |
| **4 — F40 persistido** | **Curado** para o F40 herdado quando `rev-parse` dá RC 1. A forma continua exigindo OID inteiro e RC 128 ou ausência de resposta veta. Um F40 que ainda seja a reprovação **ativa** também precisa passar pelo vínculo da obra. `bin/disjuntor.py:1025–1058`, `bin/disjuntor.py:1454–1457` |
| **5 — elemento novo incompatível com o contador** | **Curado.** Em estado limpo, `agent-.jsonl` gera `aid=""`, o escritor recusa o lote antes do `extend` e o PreToolUse devolve `B3-NAO-GRAVOU`. O `setdefault` pode persistir a lista vazia. Ficam os casos herdados da FILA. `bin/disjuntor.py:949–959`, `bin/disjuntor.py:1286–1291`, `bin/disjuntor.py:2930–2934`, `bin/disjuntor.py:3293–3319` |

## Quem escreve, quem lê e ordem da trava

- **`arvores_reprovadas`.** `decide_b3._fn` é o escritor lógico, inclusive para rejeições arquivadas e de meta ilegível. `_com_estado` persiste sob `flock`. `_candidata_solta` lê por `_historico_b3` e une o histórico aos selos legíveis. `merge_obra` lê pelo mesmo validador e entrega só o histórico a `_solta_vale`. O campo guarda OIDs **declarados** em reprovações ACHADO. `_reprovada_veta` verifica se cada OID resolve para árvore e se veta a candidata. `bin/disjuntor.py:351–402`, `bin/disjuntor.py:1025–1065`, `bin/disjuntor.py:1292–1306`, `bin/disjuntor.py:1422–1426`, `bin/disjuntor.py:1793–1794`
- **Prova e amarra.** `_prova_solta` e `merge_obra` chamam o mesmo `_solta_vale` para o vínculo da aprovada e o veto pelas reprovadas. A decisão acrescenta elegibilidade, independência, ordem temporal e vínculo das ACHADO ativas. `_fn` grava `arvore_solta`, DESENHO e rearme a removem. O merge lê a amarra via `estado_b3` e compara com o `write-tree` do índice, fora de `app/docs/`. Stop e PreToolUse chegam a `decide_b3` por `julga_b3`. `bin/disjuntor.py:1330–1368`, `bin/disjuntor.py:1408–1497`, `bin/disjuntor.py:1572–1575`, `bin/disjuntor.py:1782–1808`, `bin/commit_msg.sh:20–41`, `bin/hook_stop_fila1.py:1572–1576`, `bin/disjuntor.py:2930–2934`
- **`b3_sem_obra_obs` e meta.** `_anota_sem_obra` escreve e deduplica. `_b3_sem_obra` conta IDs distintos com o mesmo predicado e `ler` publica a contagem. `ts_observado` vem da primeira observação pelo hook. O legado `b3_sem_obra` tem contador próprio. `_meta` lê o JSON, `_papel_b3` decide sua admissão no B3, `medir_b1` consulta o meta estrito para isenção e `_agentes_24h` o usa no placar. Implementação do escritor do meta no harness [nao verificado]. `bin/disjuntor.py:449–477`, `bin/disjuntor.py:527–533`, `bin/disjuntor.py:919–964`, `bin/disjuntor.py:3169`, `bin/disjuntor.py:3293–3355`
- **Trava.** Há uma leitura inicial do transcript fora da trava, para o recibo, e outra dentro de cada `_fn`. Entre T1 e T2 roda `_prova_solta` com Git. T2 só roda se há alguma prova positiva, relê o estado e exige a mesma chave de candidata. A chave cobre obra, árvores e aprovações. Uma ref alterada durante a prova fica fora dela. Um handback que entra depois da leitura de T2 também pode escapar dessa decisão. Na sonda, B soltou e o merge deu RC 0 até a próxima varredura do transcript. O rearme toma RELATO → estado e só marca `RESPONDIDA` após a gravação. `bin/disjuntor.py:1244–1274`, `bin/disjuntor.py:1330–1342`, `bin/disjuntor.py:1388–1404`, `bin/disjuntor.py:1442–1459`, `bin/disjuntor.py:1543–1596`

## RED, mutantes e classes

- **RED em memória.** Reconstituí o blob Python da c10 pelo delta, com hash `c5326a4cfb6021f38b8faeb4e0a1047c2468b7d5`. Com Git, persistência e intercalações simulados, os casos de ref envelhecida, rearme, RC 128, transcript em T2, F40 herdado, ID vazio e meta com espaço falharam na c10 nos passos **3, 2, 1, 3, 2, 1 e 1**, respectivamente, e passaram na c11. Prefixo passou nas duas. O caso de ingresso do F40 mudou de contrato e a c10 falhou no passo 2. `bin/tests/test_b3_solta_sozinho.sh:667–678`, `bin/tests/test_b3_solta_sozinho.sh:698–716`, `bin/tests/test_b3_solta_sozinho.sh:747–819`
- **Mutantes.** As 68 âncoras do selo casam uma vez e as substituições compilam. Nas sondas, os novos e os realinhados caíram nas guardas esperadas. `B3-topo-fora-da-trava` moveu a leitura observada para fora de `_fn`, violando o passo 1. Os RCs integrais e os logs RED do construtor, a identidade por `HEAD` e a incidência em produção [nao verificado]. As suítes criam temporários. `bin/tests/test_b3_solta_sozinho.sh:29`, `bin/tests/test_b3_solta_sozinho.sh:829–851`, `bin/tests/test_b3_solta_sozinho.sh:868`, `bin/tests/test_b3_solta_sozinho.sh:911–960`, `bin/tests/test_disjuntor.sh:37`, `bin/tests/test_disjuntor.sh:934–963`, `bin/tests/test_disjuntor.sh:1858–1867`
- **Regra apagada que passa.** Troquei somente o histórico lido no merge por `[]`. O caso de ref envelhecida continuou verde, mas um B que já constava como reprovado passou de RC 4 para RC 0. Os casos de ref e rearme também aceitam qualquer RC diferente de zero, inclusive RC 9 da preparação do merge. No caso de rearme, a ação tem um caminho que roda depois da varredura e os retornos dos comandos intercalados ficam sem asserção. `bin/disjuntor.py:1793–1797`, `bin/tests/test_b3_solta_sozinho.sh:99–114`, `bin/tests/test_b3_solta_sozinho.sh:747–769`
- **Classes da obra.** O predicado Git e os escritores dos campos têm uma origem cada. A divergência está nos insumos e nas fotografias que a decisão e o merge usam. O delta não acrescenta `except` nem leitura de relógio. `agora` vem das bordas, com o fallback preexistente, e o timestamp do handback vem do registro. O merge ganha o fallback `or {}` na segunda leitura, que trata uma entrada de obra falsa como histórico vazio. RC 128 e erro no diff vetam. Um `OSError` da prova ainda pode deixar o recibo vazio **depois** de T1 gravar a reprovação, levando a `B3-NAO-GRAVOU`. O caso perigoso de evidência faltante contada a favor é o histórico parcial herdado. `bin/disjuntor.py:681–684`, `bin/disjuntor.py:1018–1058`, `bin/disjuntor.py:1244`, `bin/disjuntor.py:1388–1398`, `bin/disjuntor.py:1472–1482`, `bin/disjuntor.py:1793`, `bin/disjuntor.py:2930–2934`, `bin/disjuntor.py:3020`, `bin/disjuntor.py:3508`, `bin/hook_stop_fila1.py:1572–1576`

## 30/11 03:58 · sessao 30a9dbcf8631 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 2

1. **Catraca da ver5 — o alias original foi pego, mas a classe continua aberta.** Reintroduzi em memória `entrada = 'E'` e a comparação `tipo == entrada`. A catraca acusou um sítio e o teste de catálogo falhou em quatro trajetórias, dedup e reuso em cada kernel. Em seguida, restringi a derivação a `status == 'ok' and str(tipo) == entrada`. A catraca acusou zero sítios, os 51 testes focados passaram e uma `E` nova com catálogo `E → Chegada` devolveu `Entrada registrada às 18:03`. O detector reconhece o nome `tipo`, mas perde a origem dentro de `str(tipo)`. O teste com catálogo alternativo para batida nova só exercita `S`. Há também falso positivo comprovado. Trocar `catalogo[tipo]` por `catalogo.get(tipo)` **depois da validação de pertinência já existente** preserva o resultado e faz a catraca acusar um sítio. `app/ponto/services/resposta_batida.py:16–25` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:126–164,234–242` · `app/ponto/tests/test_dedup_retratada_c3.py:74–107`
2. **Botão legado da ver5 — curado na origem. Confirmação de nova entrada — regressão demonstrada.** No caso `E 07:02 → S 12:01 → toque 12:30`, o formulário agora mostra e envia a `E` de `proximo_tipo_de`. A mudança no POST também dispensa confirmação fora do intervalo. Na sonda em memória, um intermitente sem horário fixo tinha só uma `E` de 15 horas antes e uma regularização pendente com saída informada. A jornada seguia aberta, mas a janela de 14 horas do juiz do tipo já excluía a `E` anterior e a sugestão era `E`. Com a condição antiga, o POST abria `turno_confirmar.html`. Na tipo8, o POST chamou o ramo de registro sem confirmar. Em sonda separada com a porta real e armazenamento em memória, a segunda `E` foi criada. Incidência em produção [nao verificado]. `app/templates/ponto/triagem/apto.html:85–98` · `app/ponto/turnos.py:2013–2043,2502–2515` · `app/ponto/services/triagem_batida.py:193–223,660–668` · `app/ponto/views.py:298–354,370–378` · `app/ponto/registro_batida.py:136–152,168–187`

### Confirmação e caminhos da view

| Cenário do POST legado sem `confirmar` | Efeito da tipo8 |
|---|---|
| **Volta do intervalo, jornada aberta e sugestão `E`** | Perde a confirmação extra. O juiz usa a última batida absorvida e a proximidade do fim do intervalo ou do turno. `app/ponto/turnos.py:2516–2537,2540–2550` · `app/ponto/views.py:339–354` |
| **Turno aberto há horas, só com a `E` inicial, sugestão `S`** | Um POST de `E` continua pedindo confirmação. O teste histórico de duas horas exige sessão pendente e nenhuma batida nova. `app/ponto/turnos.py:2516–2520` · `app/ponto/tests/test_f7_ramos_frios.py:128–142` · `app/ponto/views.py:339–354` |
| **Cruza a meia-noite** | A virada do dia por si só não muda a condição. Na sonda, `E 19:00 → S 00:31 → E 01:20` perdeu a confirmação. Com só `E 19:00` e tentativa de `E 06:50`, ela continuou. O comentário S122 documenta por que o recorte pelo dia civil quebrava o noturno. `app/ponto/services/triagem_batida.py:193–204` · `app/ponto/turnos.py:326–340,2516–2537` · `app/ponto/tests/test_turno_aberto_de_marcos.py:76–88` |
| **Pendência de 14 a menos de 96 horas** | A faixa usa as horas arredondadas da lista. Sem regularização pendente, uma `E` entra primeiro no ramo de chamado e sinal para revisão, que já seguia ao registro. Com regularização pendente, cai na regra de confirmação comum, onde a tipo8 passa a dispensá-la se a sugestão for `E`. A partir de 96 horas, aquela pendência deixa de acionar o sinal. `app/ponto/services/triagem_batida.py:17–31,181–192,205–223` · `app/ponto/views.py:298–354,370–378` |

**A confirmação antiga protegia contra uma segunda entrada após uma saída esquecida.** A tela avisa que há uma entrada sem saída e oferece confirmar ou cancelar. O template histórico chegava a oferecer «Justificar saída esquecida». Os testes registram o efeito: sem confirmação fica uma `E`, com confirmação ficam duas e o GPS guardado na sessão é recuperado. O dedup de cinco minutos é uma proteção separada. `app/templates/ponto/triagem/turno_confirmar.html:4–23` · `app/templates/ponto/bater_ponto.html:174–200` · `app/ponto/tests/test_f7_ramos_frios.py:128–142` · `app/ponto/tests/test_f7_ramo_quente.py:88–111` · `app/ponto/services/triagem_batida.py:499–519,660–668`

**As chaves existem em todos os acessos diretos alcançáveis da view.** `rotulos_batida` nasce antes da triagem. Para colaborador existente, afastamento, falta de posto e falta de vínculo de escala produzem sinal e seguem até escrever `turno_aberto` e `tipo_sugerido`. O juiz retorna `E` ou `S`, ambos no catálogo. Onboarding e comunicado podem redirecionar antes da indexação. Usuário sem colaborador pula a triagem, a indexação e o POST, e os dois templates escondem o formulário. A `ui_v2` usa a mesma view e só escolhe seu render ao final. `app/ponto/views.py:244–291,339–340,380–382` · `app/ponto/services/triagem_batida.py:54–99,123–151,193–224` · `app/ponto/turnos.py:2492–2537` · `app/ponto/models.py:12–15` · `app/ponto/urls.py:11–12` · `app/templates/ponto/triagem/base_triagem.html:20` · `app/templates/ponto/bater_ponto_v2.html:39–42`

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `tipo_sugerido` | A triagem publica `proximo_tipo_de`. A view lê para buscar o rótulo e decidir se uma `E` divergente pede confirmação. `apto` lê para preencher o hidden e escolher a cor. A v2 lê para preencher o hidden, o selo, a cor e o texto de saída. `app/core/juizes.py:215–219` · `app/ponto/services/triagem_batida.py:198–204` · `app/ponto/views.py:280–283,339–340` · `app/templates/ponto/triagem/apto.html:85–98` · `app/templates/ponto/bater_ponto_v2.html:83,104–117` |
| `rotulo_tipo_sugerido` e `rotulos_batida` | A view publica o mapa projetado de `Batida.TIPO_CHOICES` e indexa o mapa pela sugestão. `apto` usa o rótulo no botão e em `data-rotulo`, lido no aviso offline. A v2 usa o mapa diretamente no selo, no botão e nos atributos offline. O cartão e os avisos de `apto`, `turno_confirmar` e `turno_regularizar` também leem o mapa. `app/ponto/models.py:12–15` · `app/ponto/services/resposta_batida.py:7–13` · `app/ponto/views.py:268–283` · `app/templates/ponto/triagem/apto.html:39–59,88–97,275–280` · `app/templates/ponto/bater_ponto_v2.html:83,104–117,383–399` · `app/templates/ponto/triagem/turno_confirmar.html:6–18` · `app/templates/ponto/triagem/turno_regularizar.html:16–28` |
| `rotulo_batida` | A triagem escreve após a criação usando `batida.tipo`. `apto` e v2 leem no título de sucesso HTML. No fluxo online da v2, os kernels publicam `mensagem` pelo serializador com o tipo e o instante gravados, e o JS exibe esse texto. `app/ponto/services/triagem_batida.py:723–725,757–761` · `app/templates/ponto/triagem/apto.html:4–17` · `app/templates/ponto/bater_ponto_v2.html:42–53,160–186` · `app/api/views.py:774–789` · `app/api/views_core.py:768–783` |
| Código enviado | No legado, o formulário envia o hidden ao POST e a view encaminha o `E` ou `S` recebido. O formulário de confirmação envia explicitamente `E` e `confirmar=sim`. A v2 envia seu hidden à API por `FormData`. Offline, os dois templates passam o código do hidden a `pwa.js`, que o grava na fila local e reenvia como `tipo`. `app/templates/ponto/triagem/apto.html:88–89,204–232,275` · `app/ponto/views.py:291–296,370–378` · `app/templates/ponto/triagem/turno_confirmar.html:9–14` · `app/templates/ponto/bater_ponto_v2.html:357–396` · `app/static/pwa.js:107–122,137–157` |

**Juiz, significado e escrita.** O botão legado deixou de derivar o tipo da jornada aberta. Nos kernels, depois do dedup antecipado, o toque ao vivo consulta o mesmo `proximo_tipo_de` e o retroativo pode consultar `tipo_por_marcos`. `turno_aberto` continua sendo o retrato usado no cartão e na confirmação, inclusive durante o intervalo. A triagem usa o juiz para saber se existe jornada viva, mas ainda monta o retrato a partir de outro pareamento, que não recebe a ata. As três cascas continuam escrevendo pela mesma porta. O delta de produção não acrescenta `except`, leitura de relógio ou fallback. O `default:'E'` da v2 é anterior, e o relógio do aviso offline continua sendo lido depois do enfileiramento. `app/ponto/services/triagem_batida.py:175–204,698–712` · `app/ponto/turnos.py:2304–2329` · `app/ponto/views.py:264–283,339–354` · `app/api/views.py:528–589,647–663` · `app/api/views_core.py:514–575,638–654` · `app/core/portas.py:98–105` · `app/templates/ponto/bater_ponto_v2.html:104,383–399` · `app/templates/ponto/triagem/apto.html:275–280`

### FILA

- **Selos e alcance.** Os cinco casos novos da catraca acusaram na tipo8 e passaram em branco com o detector da tipo7 reconstruído do delta. Restaurar as escolhas antigas do hidden e do texto derrubou dois subcasos do botão. Restaurar a condição antiga de confirmação derrubou o subcaso do POST. Já um mutante que reescreve o hidden como `S` imediatamente antes de `submit()` passou. O teste só renderiza o fragmento e monta o POST a partir do contexto, com o registro dublado. O teste no repositório importa `django.template.Engine`. Minha execução dos 51 testes usou Jinja2 para esse fragmento e os quatro testes estáticos da porta passaram separadamente. Django integrado, admin, clique em Chromium e ancestralidade Git [nao verificado]. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:218–260` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:9,41–44,59–100` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165–181` · `app/ponto/tests/test_chokepoint_batida_gate.py:42–79`
- **Código envelhecido entre GET e POST.** O legado envia o valor renderizado. Se o GET mostrou `S` e, antes do clique, outra batida colocou o turno em intervalo, o POST pode recalcular a sugestão como `E` e ainda encaminhar a `S` antiga. A condição da view só trata o desvio de `E`. A API ao vivo tem correção do código depois do dedup. `app/templates/ponto/triagem/apto.html:88,204–232` · `app/ponto/views.py:280–296,339–340,370–378` · `app/api/views.py:528–566`
- **Replay e recusa legada.** Um `2xx` com JSON legível baixa a pendência local sem apresentar a mensagem da API. Na colisão online do legado, a reconsulta pode perder o retrato da oposta e devolver `id` e `tipo` nulos. Texto exibido pelos apps nativos e volume de casos em produção [nao verificado]. `app/static/pwa.js:143–165` · `app/ponto/services/triagem_batida.py:700–725` · `app/ponto/services/resposta_batida.py:28–46`

## 30/11 03:50 · sessao 1ea99acf2eed · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

No cenário `E 07:02 → S 12:01 → toque 12:30`, o juiz existente devolve `E` com o turno ainda aberto. O botão legado agora mostra **REGISTRAR ENTRADA** com o catálogo padrão e envia `E`. A view usa a mesma sugestão para encaminhar esse POST sem pedir confirmação extra. [turnos.py:2492](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/turnos.py:2492) · [apto.html:88](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:88) · [views.py:339](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:339)

A catraca agora segue a origem do tipo gravado ao detectar comparações, `match` e consultas a mapas locais, inclusive quando o código de comparação é um alias. A origem dos rótulos é `Batida.TIPO_CHOICES`, projetado por `resposta_batida`. [test_contract_no_raw_tipo_judgment.py:126](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:126) · [models.py:12](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/models.py:12) · [resposta_batida.py:7](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:7)

### RED-CERTO

- **Catraca na tipo7.** Com o detector da base, os cinco casos novos falharam com `AssertionError: AssertionError not raised`. São o alias do laudo, a coleção nomeada, o `match` com constante qualificada e os mapas locais por índice e por `.get()`. O mutante foi restaurar o detector da tipo7 em memória. [test_contract_no_raw_tipo_judgment.py:234](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:234)
- **Catálogo alternativo.** O caso ampliado passa na tipo7 intacta. Ao trocar `rotulo = catalogo[tipo]` por `entrada = 'E'` e `rotulo = 'Entrada' if tipo == entrada else catalogo[tipo]`, a catraca acusou `1 site(s) [23] excede teto 0`. O teste de comportamento falhou no dedup e no reuso da porta **em cada kernel**, com `AssertionError: 'Entrada já registrada às 18:03' != 'Chegada já registrada às 18:03'`. [resposta_batida.py:22](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:22) · [test_dedup_retratada_c3.py:74](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:74) [nao verificado]
- **Botão legado na tipo7.** Com `E → Chegada` e `S → Partida`, a execução produziu as três falhas abaixo. Restaurar só o template da tipo7 reproduziu as duas primeiras. Remover só a comparação com `tipo_sugerido` da confirmação na view reproduziu a terceira. [test_bater_legado_tipo_sugerido.py:84](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_bater_legado_tipo_sugerido.py:84)

```text
AssertionError: 'REGISTRAR PARTIDA' != 'REGISTRAR CHEGADA'
AssertionError: 'S' != 'E'
AssertionError: 'ponto/triagem/turno_confirmar.html' != 'ponto/triagem/apto.html'
```

A execução local passou **57 testes** com dublês em memória e Jinja2 para renderizar o fragmento do formulário. A checagem integrada do admin parou na importação de `django.contrib`. Suíte Django integrada, clique em Chromium e produção **[nao verificado]**. [test_bater_legado_tipo_sugerido.py:90](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_bater_legado_tipo_sugerido.py:90) · [test_chokepoint_batida_gate.py:79](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_chokepoint_batida_gate.py:79) [nao verificado]

### Quem escreve e quem lê

| Campo ou status | Escritor e leitores |
|---|---|
| `tipo_sugerido` | A triagem escreve o retorno de `proximo_tipo_de`. A view lê para buscar o rótulo e para verificar se uma entrada em turno aberto diverge da sugestão. `apto.html` e a v2 leem para preencher o formulário e apresentar o botão. O JS legado envia o formulário online e lê o mesmo campo para a fila offline. [triagem_batida.py:198](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:198) · [views.py:283](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:283) · [views.py:339](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:339) · [apto.html:88](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:88) · [apto.html:228](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:228) · [bater_ponto_v2.html:104](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:104) |
| `rotulo_batida` | Após a criação, a triagem escreve o rótulo pelo tipo gravado. `apto.html` e a v2 leem no título da confirmação HTML. [triagem_batida.py:757](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:757) · [apto.html:15](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:15) · [bater_ponto_v2.html:51](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:51) |
| `ok` | Os kernels publicam a mensagem composta pelo serializador com o tipo e a hora gravados. A v2 valida a resposta e exibe `mensagem` em `textContent`. [api/views.py:774](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:774) · [api/views_core.py:768](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:768) · [resposta_batida.py:16](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:16) · [bater_ponto_v2.html:160](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:160) |
| `ja_registrada` | Nas APIs, dedup e reuso da porta publicam a mensagem de `resposta_batida_existente`. A v2 a exibe como aviso. O navegador legado recebe o JSON por navegação. O reuso da porta inclui a mensagem do serializador e o dedup antecipado legado retorna apenas `status` e `id`. [resposta_batida.py:49](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:49) · [triagem_batida.py:668](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:668) · [triagem_batida.py:723](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:723) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [apto.html:228](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:228) |
| `ignorada_intervalo` | Nas APIs, `resposta_se_colidiu` escreve a mensagem a partir do retrato da batida oposta devolvido pela porta. A v2 a exibe como aviso. No legado, a triagem escreve a frase genérica e o navegador recebe o JSON por navegação. [registro_batida.py:168](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/registro_batida.py:168) · [resposta_batida.py:28](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:28) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [triagem_batida.py:713](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:713) · [apto.html:228](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:228) |
| Offline | Os dois templates escrevem «salva no celular» com o rótulo do catálogo. `static/pwa.js` enfileira o código e, no replay 2xx com JSON legível, remove a pendência pelo ID local sem consumir `status`, `mensagem` ou `rotulo_batida`. [apto.html:275](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:275) · [bater_ponto_v2.html:383](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:383) · [pwa.js:107](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:107) · [pwa.js:143](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:143) |

LEI-AKITA: origem=`ponto/turnos.py:2492` e `ponto/services/resposta_batida.py:7`, testemunha=`ponto/tests/test_bater_legado_tipo_sugerido.py:16`, RED=`ponto/tests/test_contract_no_raw_tipo_judgment.py:218` e `ponto/tests/test_dedup_retratada_c3.py:74`, quem-mais-le=`templates/ponto/bater_ponto_v2.html:104`, `api/views.py:559` e `api/views_core.py:545`, juizes novos=0 (`ponto/views.py:280`), padrao=Single Source of Truth

## 30/11 03:47 · sessao e60dd66805e0 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 5

1. **Vínculo com a árvore lida, ver6b #1.** A c10 barra a árvore compartilhada por commits alcançáveis de X e Y. Ainda solta X se o aprovador leu o `HEAD` de X e declarou a árvore B de Y, cujo único commit alcançável declara X. A sonda gravou B em `arvore_solta`. O handback exige o `HEAD^{tree}` efetivamente lido, e o código confere a declaração do commit alcançável. A prova também pode envelhecer entre as transações. Na sonda, uma ref de Y passou a apontar para B depois da consulta de vínculo, e o merge de mão única devolveu RC 0. `.claude/agents/verificador.md:19`, `bin/disjuntor.py:695`, `bin/disjuntor.py:1062`, `bin/disjuntor.py:1297`, `bin/disjuntor.py:1751`
2. **Reprovação gravada pela metade, ver6b #2.** Com meta ilegível, a varredura sequencial agora guarda A. Na sonda intercalada, T1 gravou `r1` e armou X com histórico vazio. Antes de T2, houve rearme humano. Outro transcript reprovou C e aprovou A com mudança só em `app/docs/`. O merge de mão única devolveu RC 0 antes e depois de T2. A gravação tardia de A preservou `arvore_solta`. Também reproduzi a soltura no mesmo transcript com `rev-parse` de A retornando 128 e a prova da candidata válida. A soltura ficou gravada e o PreToolUse devolveu `B3-NAO-GRAVOU`. `bin/disjuntor.py:1253`, `bin/disjuntor.py:1293`, `bin/disjuntor.py:1352`, `bin/disjuntor.py:1361`, `bin/disjuntor.py:1382`, `bin/disjuntor.py:1539`
3. **Meta sem papel, ver6b #3.** Curado para `{}`, `null` e `""`. Com `{"agentType":" "}`, a string passa no teste de papel e cai no `continue` de outro papel. Com um `REPROVADO` final legível, a sonda deixou o commit passar sem gravar a reprovação. `bin/disjuntor.py:919`, `bin/disjuntor.py:943`, `bin/disjuntor.py:1217`, `bin/disjuntor.py:2889`
4. **Histórico inválido, ver6b #4.** Curado para `[7]`, prefixo curto e ingresso de F40 novo quando o Git confirma ausência. F40 já gravado pela c9 sobrevive à troca de versão e ao rearme. Na sonda, a c10 aceitou a forma do histórico e vetou uma aprovação válida em outro transcript porque `diff-tree` falhou sobre F40. `bin/disjuntor.py:1221` (c9), `bin/disjuntor.py:1011`, `bin/disjuntor.py:1018`, `bin/disjuntor.py:1391`, `bin/disjuntor.py:1424`, `bin/disjuntor.py:1539`
5. **`b3_sem_obra_obs` aceita um elemento que o contador recusa.** `agent-.jsonl` casa com a varredura e fornece `aid=''`. Com um final sem obra, a sonda gravou `{"aid":"","ts_observado":…}` e o commit passou. O contador devolveu `None`. A guarda valida a lista anterior, e o `append` recebe o ID extraído sem aplicar essa guarda. Ocorrência desse nome no harness real [nao verificado]. `bin/disjuntor.py:942`, `bin/disjuntor.py:948`, `bin/disjuntor.py:3252`, `bin/disjuntor.py:3266`, `bin/disjuntor.py:3274`, `bin/disjuntor.py:3294`

## FILA

| Limite do construtor | Efeito |
|---|---|
| OID de commit em `arvore=` | Conservador. Como reprovação ativa, falha no vínculo que exige `%T`. Arquivado, o OID fica no histórico e a comparação usa a árvore do commit, vetando conteúdo igual fora de `app/docs/`. `bin/disjuntor.py:1011`, `bin/disjuntor.py:1035`, `bin/disjuntor.py:1065`, `bin/disjuntor.py:1419` |
| F40 no mesmo transcript | Conservador com meta legível. Após rearme e novo disparo, F40 continua na união dos selos e o erro no diff veta a soltura. F40 **persistido pela c9** é o bloqueio 4. `bin/disjuntor.py:1391`, `bin/disjuntor.py:1424` |
| Árvore de DESENHO | DESENHO ativo exige ação humana. Depois do rearme humano e de um novo ACHADO, a árvore antiga pode voltar: a sonda readmitiu A mesmo com `arvore=A` no handback DESENHO arquivado. O formato oficial de DESENHO pede a lei. `.claude/agents/verificador.md:20`, `bin/disjuntor.py:683`, `bin/disjuntor.py:1382`, `bin/disjuntor.py:1539` |
| Dono inalcançável e commit forjado | **Pode soltar**, conforme o bloqueio 1. O quantificador só cobre os commits enumerados por `git log --all`. `bin/disjuntor.py:1057`, `bin/disjuntor.py:1062`, `bin/disjuntor.py:1072` |
| `OSError` do Git | A exceção preserva T1 e deixa o recibo vazio quando há reprovação a registrar. O commit é recusado. A árvore continua sem gravação, portanto rearme e outra sessão antes da recuperação abrem a janela do bloqueio 2. `bin/disjuntor.py:998`, `bin/disjuntor.py:1352`, `bin/disjuntor.py:1443`, `bin/disjuntor.py:2889` |

## Escritores, leitores e classes

- **`arvores_reprovadas`.** `decide_b3._fn` é o escritor lógico. `_com_estado` persiste o JSON sob `flock`. `_candidata_solta` é o leitor para decisão e passa a união para `_prova_solta`. Ambos usam `_historico_b3` para a **forma** da lista. A existência é provada na admissão de um OID novo, enquanto a comparação do leitor exige que os OIDs ainda resolvam. O campo aceita tree-ish de reprovação e `arvore_solta` guarda a árvore exata aprovada. `bin/disjuntor.py:351`, `bin/disjuntor.py:1018`, `bin/disjuntor.py:1258`, `bin/disjuntor.py:1304`, `bin/disjuntor.py:1388`, `bin/disjuntor.py:1424`
- **`b3_sem_obra_obs`.** `_anota_sem_obra` escreve, `_b3_sem_obra` conta IDs distintos e `ler` publica. Compartilham `_obs_sem_obra_valida` para elementos existentes. O novo elemento escapa à validação, conforme o bloqueio 5. O legado `b3_sem_obra` tem campo e contador próprios e é consultado na deduplicação. `bin/disjuntor.py:3128`, `bin/disjuntor.py:3252`, `bin/disjuntor.py:3264`, `bin/disjuntor.py:3274`, `bin/disjuntor.py:3291`
- **Meta e autoridade.** O harness é identificado como produtor dos arquivos dos agentes, com a implementação da escrita do meta [nao verificado]. `_meta` lê o JSON. B3 passa por `_papel_b3`, B1 usa `_meta(estrito=True)` para sua própria isenção e `_agentes_24h` lê para exibição. Stop, PreToolUse e merge chegam à decisão única `decide_b3`. A distinção entre `selos` e `ilegiveis` reaproveita a mesma extração da reprovação. A derivação que diverge está na união para soltar, que lê os selos legíveis diretamente e depende do histórico para os ilegíveis. `bin/disjuntor.py:449`, `bin/disjuntor.py:467`, `bin/disjuntor.py:529`, `bin/disjuntor.py:919`, `bin/disjuntor.py:1256`, `bin/disjuntor.py:1391`, `bin/disjuntor.py:1457`, `bin/disjuntor.py:2891`, `bin/disjuntor.py:3312`, `bin/hook_stop_fila1.py:1576`
- **Relógio, trava e exceções.** O delta tem zero cláusulas `except` e zero leituras de relógio novas. O fallback preexistente de `agora` continua. O rearme mantém RELATO → estado → `RESPONDIDA` após confirmação. T2 relê o estado e compara a chave da candidata, mas usa a mesma fotografia do transcript. Na sonda, um novo handback reprovou B durante a prova, e T2 ainda soltou B. A varredura seguinte reconheceu a reprovação. `bin/disjuntor.py:1214`, `bin/disjuntor.py:1225`, `bin/disjuntor.py:1294`, `bin/disjuntor.py:1352`, `bin/disjuntor.py:1409`, `bin/disjuntor.py:1443`, `bin/disjuntor.py:1521`, `bin/disjuntor.py:1550`

## Selos e mutantes

Nas sondas em memória, os seis casos novos reproduziram os passos **2, 4, 1, 2, 2 e 1** na c9, na ordem do selo, e passaram na c10. As 62 âncoras do selo ocorreram uma vez. Os nove mutantes novos atingiram estas asserções. `bin/tests/test_b3_solta_sozinho.sh:641`, `bin/tests/test_b3_solta_sozinho.sh:725`, `bin/tests/test_b3_solta_sozinho.sh:739`, `bin/tests/test_b3_solta_sozinho.sh:812`, `bin/tests/test_b3_solta_sozinho.sh:833`

| Mutante | Passo e motivo |
|---|---|
| `vinculo-algum-commit` | 2, solta a árvore compartilhada por X e Y. `bin/tests/test_b3_solta_sozinho.sh:645` |
| `sem-papel-pula`, `ilegivel-sem-arvore` | 1, `{}` perde a reprovação. 4, o equivalente de A só com docs volta. `bin/tests/test_b3_solta_sozinho.sh:657`, `bin/tests/test_b3_solta_sozinho.sh:673` |
| `escritor-sem-predicado`, `predicado-frouxo` | 2, aceita `[7]`. 3, aceita o prefixo. `bin/tests/test_b3_solta_sozinho.sh:693` |
| `oid-sem-prova`, `nao-sei-a-favor`, `oid-inexistente-e-tree` | 2, grava F40. 6, aceita commit sem Git. 2, grava F40. `bin/tests/test_b3_solta_sozinho.sh:701`, `bin/tests/test_b3_solta_sozinho.sh:711` |
| `sem-obra-obs-forma` | 1, aceita a lista `[7]`. `bin/tests/test_b3_solta_sozinho.sh:721` |

**Há casos que passam com parte da regra apagada.** Relaxar só a validação de prefixo no **leitor** deixa `c_historico_invalido_recusa` verde, porque o caso verifica o recibo do escritor. Apagar só o **acréscimo** de árvores deixa `c_oid_inexistente_nao_veta` verde, porque o controle com Git verifica o recibo. Os selos sequenciais também deixam passar a janela do bloqueio 2. As sondas dos oito mutantes realinhados atingiram suas guardas, e `B3-topo-fora-da-trava` moveu a leitura observada para fora da transação, o que viola `b3_atomico` passo 1. `bin/tests/test_b3_solta_sozinho.sh:652`, `bin/tests/test_b3_solta_sozinho.sh:687`, `bin/tests/test_b3_solta_sozinho.sh:712`, `bin/tests/test_b3_solta_sozinho.sh:767`, `bin/tests/test_b3_solta_sozinho.sh:809`, `bin/tests/test_b3_solta_sozinho.sh:825`, `bin/tests/test_b3_solta_sozinho.sh:847`, `bin/tests/test_disjuntor.sh:957`, `bin/tests/test_disjuntor.sh:1858`

Os blobs dos três arquivos conferem com o delta anexo. As sondas simularam Git, persistência e intercalação em memória. Identidade do commit via `HEAD`, RCs integrais, logs RED, morte efetiva dos 62 mutantes na suíte e incidência em produção [nao verificado]. As suítes integrais criam arquivos temporários. `bin/tests/test_b3_solta_sozinho.sh:29`, `bin/tests/test_disjuntor.sh:37`

## 30/11 03:20 · sessao d1b4647e5824 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 2

1. **A catraca pega os mutantes da ver4, mas ainda deixa passar a mesma derivação por um alias do literal.** Em memória, troquei `rotulo = catalogo[tipo]` por `entrada = 'E'` seguido de `rotulo = 'Entrada' if tipo == entrada else catalogo[tipo]`. Com `E → Chegada`, o reuso devolveu `Entrada já registrada às 18:03`. Os 50 testes da catraca e de C1–C4 passaram com a mutação. O detector exige o literal `E` ou `S` na comparação, e os REDs de reuso com catálogo renomeado exercitam `S` e `X`. `app/ponto/services/resposta_batida.py:22` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:116–149` · `app/ponto/tests/test_dedup_retratada_c3.py:58–101`
2. **O botão legado ainda é um segundo juiz do tipo do toque.** A triagem entrega `tipo_sugerido` de `proximo_tipo_de`, mas `/ponto/bater/` escolhe o rótulo e o código enviado pelo botão a partir de `turno_aberto`. Com `E` às 07:02, `S` às 12:01 e toque às 12:30, o turno segue aberto e o juiz devolve `E`. O botão oferece `SAÍDA` e envia `S`. A sonda em memória confirmou que o POST legado pode gravar essa `S`. A escolha é preexistente e está nas linhas do botão tocadas pelo delta. `app/core/juizes.py:217` · `app/ponto/urls.py:11` · `app/ponto/services/triagem_batida.py:198–204,698–712` · `app/templates/ponto/triagem/apto.html:88–103,229–239` · `app/ponto/views.py:367–375` · `app/ponto/registro_batida.py:182–187` · `app/ponto/tests/test_turno_aberto_de_marcos.py:50–60,90–98`

**BLOQUEIA 2 da ver4 — curado na origem.** Nos dois kernels, o dedup antecipado e o reuso da porta convergem em `resposta_batida_existente`. Para a mesma `S` às 18:02 com catálogo `S → Partida`, ambos devolvem `Partida já registrada às 18:02`. Reintroduzi o literal no dedup de cada kernel, um por vez. O RED falhou pela troca de `Partida` por `Saída`, com as duas trajetórias distinguidas pelo asserto de chamada à porta. `app/api/views.py:531–534,662–666` · `app/api/views_core.py:517–520,653–657` · `app/ponto/services/resposta_batida.py:49–75` · `app/ponto/tests/test_dedup_retratada_c3.py:74–86`

### Quem escreve e quem lê

| Campo ou texto | Escritor e leitor |
|---|---|
| `rotulos_batida` | `Batida.TIPO_CHOICES` fornece os nomes. `rotulos_batida()` projeta o mapa e aplica o acento de `Saída` fora da colisão. A view publica o mapa no contexto. A v2 lê o mapa no selo de saída, no botão e nos atributos `data-rotulo-*`. O `apto` lê no aviso de saída sem entrada, no cartão de turno, nos botões e nos mesmos atributos. `turno_confirmar` e `turno_regularizar` usam o mapa nos textos e controles. `app/ponto/models.py:12–15` · `app/ponto/services/resposta_batida.py:7–25` · `app/ponto/views.py:268–270` · `app/templates/ponto/bater_ponto_v2.html:83,104–117` · `app/templates/ponto/triagem/apto.html:39–42,56–59,88–103` · `app/templates/ponto/triagem/turno_confirmar.html:6–7,18` · `app/templates/ponto/triagem/turno_regularizar.html:16,25–28` |
| `ok` e `mensagem` | Os dois kernels publicam `ok`, `tipo` e `timestamp` da batida gravada. O serializador compõe `mensagem` com o catálogo e a hora desse registro. A v2 valida `tipo`, `timestamp` e `mensagem`, usa o tipo para a cor e exibe o texto recebido literalmente. `app/api/views.py:774,783–793` · `app/api/views_core.py:768,777–787` · `app/ponto/services/resposta_batida.py:16–25` · `app/templates/ponto/bater_ponto_v2.html:160–186` |
| `rotulo_batida` na confirmação HTML | A triagem escreve `sucesso`, `tipo_batida`, `rotulo_batida` e `hora_registro` após a criação. `apto` e v2 leem o rótulo no título e usam `tipo_batida` para a cor. `app/ponto/services/triagem_batida.py:757–761` · `app/templates/ponto/triagem/apto.html:4–17` · `app/templates/ponto/bater_ponto_v2.html:43–53` |
| `ja_registrada` e `mensagem` | O serializador escreve o payload nos dois caminhos da API e no reuso da porta pelo POST legado. O dedup antecipado do POST legado escreve só `status` e `id`. A v2 online exibe `mensagem` como aviso. O formulário legado faz POST por navegação e recebe o JSON diretamente. `app/ponto/services/resposta_batida.py:49–75` · `app/ponto/services/triagem_batida.py:664–668,723–725` · `app/templates/ponto/bater_ponto_v2.html:182–184` · `app/templates/ponto/triagem/apto.html:229–236` · `app/ponto/views.py:374–375` |
| `ignorada_intervalo` e `mensagem` | A porta fornece o retrato da oposta. Nas APIs, `resposta_se_colidiu` escreve o status e o aviso com o tipo e a hora desse retrato, e a v2 mostra a frase. No POST legado, a triagem reconsulta a oposta e escreve um aviso genérico. `app/ponto/registro_batida.py:116–119,168–175` · `app/ponto/services/resposta_batida.py:28–46` · `app/api/views.py:662–663` · `app/api/views_core.py:653–654` · `app/templates/ponto/bater_ponto_v2.html:182–184` · `app/ponto/services/triagem_batida.py:700,713–722` |
| Rótulo offline e replay | A v2 e o `apto` compõem «salva no celular» com o rótulo do toque lido do mapa no HTML. `pwa.js` enfileira o código e os horários, envia o POST e, em 2xx com JSON legível, baixa pelo `id` local sem consumir `status`, `mensagem` ou `rotulo_batida`. O service worker delega o replay à página. `app/templates/ponto/bater_ponto_v2.html:381–402` · `app/templates/ponto/triagem/apto.html:283–288` · `app/static/pwa.js:107–122,137–180` · `app/static/sw.js:112–129` |

### Classes de reprovação

- **Escritor e relógio.** As três cascas gravam pela porta `registrar_batida`. As quatro verificações estáticas da porta passaram em memória. O delta da API formata o `timestamp` gravado para o ISO e para a mensagem. As leituras de relógio da triagem e do feedback offline são preexistentes. `app/core/portas.py:103–105` · `app/ponto/registro_batida.py:176–187` · `app/ponto/tests/test_chokepoint_batida_gate.py:42–74` · `app/api/views.py:774,783–789` · `app/api/views_core.py:768,777–783` · `app/ponto/services/triagem_batida.py:129,626–627,761`
- **Selo e RED.** A catraca acusa os casos diretos da ver4. Desligar `in`/`not in` e `match` fez quatro subcasos falharem com `AssertionError not raised`. Restaurar a mensagem fixa em `ok` derrubou um subcaso por kernel. Suprimir `rotulo_batida` derrubou o da triagem. A catraca percorre Python e deixa os templates e o JS fora da varredura. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:134–149,173–229` · `app/ponto/tests/test_dedup_retratada_c3.py:88–101`
- **Semântica, `except` e fallback.** `tipo` identifica a batida referenciada pelo `id`, inclusive a oposta em `ignorada_intervalo`. `sucesso=True` já é compartilhado entre criação, reuso e colisão, então a v2 distingue o desfecho pelo `status`. O delta não acrescenta `except` em produção. Acrescenta a exigência de `mensagem` em `ok`. Se faltar, a v2 usa o aviso de não confirmação. O serializador explicita código fora do catálogo. A indexação direta da triagem depende de o código gravado estar no catálogo, e o POST só encaminha `E` ou `S` para criação. `app/ponto/services/resposta_batida.py:16–25,36–45,66–75` · `app/api/views.py:783–793` · `app/ponto/views.py:264–270,367–375` · `app/ponto/services/triagem_batida.py:759–761` · `app/templates/ponto/bater_ponto_v2.html:169–186`

### FILA

- **Replay e nativos.** `ignorada_intervalo` ainda sai da fila offline sem aviso visível. A hora exibida ao salvar no celular é lida após o enfileiramento e pode divergir da hora capturada para a fila. O backlog identifica o APK como leitor do endpoint. O texto exibido no Android e no iOS é [nao verificado]. `app/static/pwa.js:107–122,153–175` · `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/templates/ponto/triagem/apto.html:283–288` · `app/docs/BACKLOG.md:2453–2455`
- **Retrato da recusa legada.** Se a oposta for retratada entre a decisão da porta e a reconsulta, o POST legado pode devolver `id` e `tipo` nulos. A API conserva o retrato devolvido pela porta. `app/ponto/services/triagem_batida.py:700,713–722` · `app/ponto/services/resposta_batida.py:28–46` · `app/ponto/tests/test_dedup_retratada_c2.py:252–261,339–352`
- **Alcance da verificação.** Rodei os 50 testes em memória com `SimpleTestCase` substituído por `unittest.TestCase`. O teste de tela usa Chromium e cria diretório temporário. Execução Chromium, suíte Django integrada, ancestralidade Git e incidência em produção [nao verificado]. `app/ponto/tests/test_dedup_retratada_c2.py:59–62,132–167` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165–181`

## 30/11 03:19 · sessao 9f436f6288bb · - · - · origem=Ronald (tmux)

- **BLOQUEIA 1 da ver4 permanece na catraca.** Os mutantes exatos agora são recusados. Um mutante novo substitui a leitura em `resposta_batida.py:22` por `entrada = 'E'` e `rotulo = 'Entrada' if tipo == entrada else catalogo[tipo]`. A catraca exige um literal no par da comparação. A sonda em memória acusou zero sites e os 50 testes da catraca e C1–C4 passaram intactos e mutados. Com `E → Chegada`, o reuso do kernel retornou `Entrada já registrada às 18:03`. Os RED de catálogo alterado exercem S/X. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:116–149,196–229` · `app/ponto/tests/test_dedup_retratada_c3.py:58–101`
- **BLOQUEIA 2 da ver4 curado na origem.** Dedup e reuso compartilham `resposta_batida_existente`. Fixar “Saída” no dedup de um kernel derrubou o subcaso correspondente. Fixar “Saída” em `ok` derrubou o subcaso correspondente de cada kernel e remover `rotulo_batida` derrubou o da triagem. Desligar `in`/`not in`/`match` fez quatro subcasos do selo falharem com `AssertionError not raised`. `app/api/views.py:531–534,783–789` · `app/api/views_core.py:517–520,777–783` · `app/ponto/services/resposta_batida.py:49–72` · `app/ponto/tests/test_dedup_retratada_c3.py:74–101` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:196–229`
- **Segundo juiz ativo no template alterado.** Em `/ponto/bater/`, `apto.html` seleciona, rotula e manda `S` quando há `turno_aberto`. O juiz já publica `tipo_sugerido=E` na volta do almoço com turno aberto. Os testes do juiz usam `E 07:02`, `S 12:01` e `12:30` para comprovar as duas premissas. O POST legado entrega `S` à porta. O rótulo selecionado ainda pode divergir do juiz mesmo sendo lido do catálogo. `app/ponto/urls.py:11` · `app/ponto/views.py:244–254,289–294,367–379` · `app/templates/ponto/triagem/apto.html:88–103,211–239` · `app/ponto/services/triagem_batida.py:198–204,698–712` · `app/core/juizes.py:215–219` · `app/ponto/tests/test_turno_aberto_de_marcos.py:50–59,90–98` 
- **Relógio offline sobrevivente.** A fila captura `timestamp_dispositivo` antes de concluir a gravação local. A v2 e `apto` leem um novo `Date()` depois do `await`. Se a transação cruzar a virada do minuto, o texto pode mostrar outra hora. A leitura já existia no lado anterior do delta. `app/static/pwa.js:107–122,143–147` · `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/templates/ponto/triagem/apto.html:283–288`
- A sonda dos 50 usou `unittest.TestCase` no lugar de `django.test.SimpleTestCase`, trechos com dublês e aberturas em memória. Chromium, Django integrado, SQL e incidência em produção [nao verificado]. O teste Chromium renderiza a v2 sem `rotulos_batida` e exige contagem offline zero, portanto sua cobertura não inclui os novos textos offline nem `apto`. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:35,167–181` · `app/ponto/tests/test_camera_alternativa_previa.py:144–158`

## 30/11 03:19 · sessao 4e25e75debbb · E4C-F8 · sonda · origem=Code

**1. Rodou segundo a saída raspada.** A árvore indicada como nova emitiu o JSON das empresas 2, 3 e 4 às 07:12 de 30/11/2026 em São Paulo. O trecho fornecido termina no JSON e não contém linha de erro. O código de saída efetivo, o hash da árvore executada e o rollback estão [nao verificado]. O envelope registra o código de saída na trilha. [bin/sonda_leitura.sh:249](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sonda_leitura.sh:249)

**2. `total_AUTO`, `itens_AUTO` e `batida_pks_AUTO` completa.** Valores do JSON fornecido. Conferência em produção [nao verificado].

```json
{
  "2": {"total_AUTO": 3, "itens_AUTO": 2, "batida_pks_AUTO": [168529, 168553, 168598]},
  "3": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []},
  "4": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []}
}
```

**3. `pergunta_pks_consulta_fonte2` por empresa.** Valores do JSON fornecido. Conferência em produção [nao verificado].

```json
{
  "2": [51350, 51682, 51683, 52312, 52313, 53231, 53232, 53971, 53972, 54688, 58661, 58803, 60953, 61270, 62790],
  "3": [],
  "4": []
}
```

**Comparação por PK com `r_velho.md`, nos dois sentidos.** Todas as diferenças abaixo são vazias nos trechos fornecidos. A comparação de `batida_pks_fonte2` está [nao verificado], pois o anexo velho só lista os PKs das perguntas da consulta. A cópia distingue a consulta de perguntas da busca das batidas correspondentes. [app/ponto/services/flip_auto.py:128](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:128)

| Empresa | AUTO só no velho | AUTO só no novo | Consulta fonte 2 só no velho | Consulta fonte 2 só no novo |
|---|---|---|---|---|
| 2 | `[]` | `[]` | `[]` | `[]` |
| 3 | `[]` | `[]` | `[]` | `[]` |
| 4 | `[]` | `[]` | `[]` | `[]` |

**4. `recusa_motivo_por_contagem` por empresa.** Valores do JSON fornecido. Conferência em produção [nao verificado].

```json
{
  "2": [
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51350, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51682, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51683, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52312, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52313, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53231, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53232, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53971, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53972, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 54688, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58661, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58803, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 60953, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 61270, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 62790, "total": 1}
  ],
  "3": [],
  "4": []
}
```

## 30/11 03:18 · sessao 0113e48ca18a · E4C-F8 · sonda · origem=Code

**1. Rodou segundo o anexo.** A sonda emitiu o JSON das três empresas. O anexo não contém linha de erro. O código de saída efetivo do envelope está [nao verificado]. [bin/sonda_leitura.sh:249](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sonda_leitura.sh:249)

**2. `total_AUTO`, `itens_AUTO` e `batida_pks_AUTO` completa por empresa.** Transcrição do anexo [nao verificado].

```json
{
  "2": {"total_AUTO": 3, "itens_AUTO": 2, "batida_pks_AUTO": [168529, 168553, 168598]},
  "3": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []},
  "4": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []}
}
```

**3. `pergunta_pks_consulta_fonte2` por empresa.** Transcrição do anexo [nao verificado].

```json
{
  "2": [51350, 51682, 51683, 52312, 52313, 53231, 53232, 53971, 53972, 54688, 58661, 58803, 60953, 61270, 62790],
  "3": [],
  "4": []
}
```

**4. `recusa_motivo_por_contagem` por empresa.** Transcrição do anexo [nao verificado].

```json
{
  "2": [
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51350, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51682, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51683, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52312, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52313, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53231, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53232, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53971, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53972, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 54688, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58661, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58803, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 60953, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 61270, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 62790, "total": 1}
  ],
  "3": [],
  "4": []
}
```

## 30/11 03:03 · sessao 50fb13c46cf0 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

A tipo7 usa **`Batida.TIPO_CHOICES`** como autoridade do rótulo. Nos dois kernels, o dedup e o reuso da porta chegam a `resposta_batida_existente`. Com `S → Partida`, a mesma batida devolve **`Partida já registrada às 18:02`** pelas duas trajetórias. [ponto/models.py:12](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/models.py:12) · [api/views.py:534](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:534) · [api/views_core.py:520](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:520) · [ponto/tests/test_dedup_retratada_c3.py:74](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:74)

### Quem escreve e quem lê

| Status | Escritor e leitor |
|---|---|
| `ok` | `mensagem_batida_registrada` escreve o texto com o tipo e o horário da batida gravada. Os kernels publicam `mensagem` e a v2 a exibe. No POST HTML, a triagem projeta `rotulo_batida` e os templates leem esse campo. [resposta_batida.py:16](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:16) · [api/views.py:789](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:789) · [api/views_core.py:783](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:783) · [bater_ponto_v2.html:174](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:174) · [triagem_batida.py:760](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:760) · [apto.html:15](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:15) |
| `ja_registrada` | `resposta_batida_existente` escreve o payload que a v2 lê. Os dois dedups da API e o reuso da porta usam essa função. O dedup antecipado do formulário legado retorna `status` e `id`. [resposta_batida.py:49](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:49) · [triagem_batida.py:668](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:668) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) |
| `ignorada_intervalo` | A porta fornece o retrato da batida oposta. `resposta_se_colidiu` escreve a mensagem com o rótulo desse retrato e a v2 a exibe. A triagem legada escreve um aviso genérico sem rótulo de tipo. [registro_batida.py:175](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/registro_batida.py:175) · [resposta_batida.py:28](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:28) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [triagem_batida.py:717](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:717) |

O replay offline baixa a pendência pelo `id` local após um 2xx com JSON legível. O backlog identifica o APK como leitor do endpoint. O texto exibido no Android e no iOS é [nao verificado]. [static/pwa.js:153](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:153) · [docs/BACKLOG.md:2455](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/docs/BACKLOG.md:2455)

### RED-CERTO

Na tipo6, os três testes novos deram **12 falhas de subteste**. A saída registrou `AssertionError not raised` na catraca, `'Saída já registrada às 18:02' != 'Partida já registrada às 18:02'` nos dois dedups e a divergência equivalente na confirmação de batida nova. Na tipo7, **50 testes passaram**, incluindo os 45 de C1–C4. [Log e comando local](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:3) [nao verificado]

- **Injeções do laudo.** Recolocar `tipo_gravado = batida.tipo` seguido de `not in ('E', 'S')` e “Saída” fixa para `X` deu 3 falhas em C1–C4. Recolocar o ternário `Entrada/Saída` sobre o tipo local deu 8 falhas no serializador e 2 na triagem. A catraca acusou `1 site(s) ... excede teto 0` em cada injeção. [Log dos mutantes](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:58)
- **Regra compartilhada.** Restaurar o escritor fixo do dedup, um kernel por vez, derrubou o teste de paridade com a porta. Restaurar o literal em `ok`, um kernel por vez, ou remover `rotulo_batida` da triagem derrubou o teste de batida nova. [Log dos mutantes](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:66) [nao verificado]
- **Catraca.** Desligar a detecção de `in`/`not in` e `match`, retirar a triagem da varredura ampliada, apagar o rastreamento por desempacotamento ou apagar a captura de locais fez o teste novo falhar em cada mutante. [Log dos mutantes](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:71) [nao verificado]

Recorte Django `ponto api`, Chromium, SHA da cópia e certificação pelo Code e pelo opus [nao verificado]. Comando para a sessão rodar o recorte. [bin/suite.sh:26](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/bin/suite.sh:26) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 /home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/bin/suite.sh \ [nao verificado]
  --dir /home/ronald/wt-codex-tela-diz-tipo-do-toque-005710 --only "ponto api"
```

LEI-AKITA: origem=`Batida.TIPO_CHOICES` ([modelo](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/models.py:12)), testemunha=`S` às 18:02 com `Partida` nos dois caminhos ([C3](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:74)), RED=tipo6 e mutantes ([log](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:3)), quem-mais-le=v2, triagem HTML e replay PWA ([v2](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:169), [triagem](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:15), [replay](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:153)), juizes novos=0 ([serializador](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:3)), padrao=[Single Writer Principle](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/docs/GLOSSARIO.md:12)

## 30/11 03:03 · sessao 64f7e2b294db · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

BLOQUEIA 9

1. **BLOQUEIA — o despacho valida texto e executa outro artefato.** Os literais `merge`, `deploy`, `opus`, `apply`, `--aplicar` e `push` são barrados no texto lido. Contraexemplo: um `lanca.sh` com `quem: codex` e `passo: verificador` chama um segundo script que faz o merge. O segundo arquivo fica fora da validação. Também é possível trocar o próprio `lanca.sh` entre a leitura e o Bash, pois sob a trava só se relê `PROXIMO.md`. A admissão depende da conduta do lançador. O selo D1 aceita um lançador que só grava recibo e sai. `bin/rc_sem_colher.py:136-139,510-536,553-579,611-618` · `bin/tests/test_rc_sem_colher.sh:997-1002,1043-1046`

2. **BLOQUEIA — o mesmo `PROXIMO.md` pode disparar Codex duas vezes.** A marca de idempotência é `<SHA-256 do texto do plano> <pasta da volta ou ->` em `logs/<OBRA>/.despacho`, gravada com `fsync` sob `flock` exclusivo não bloqueante da pasta da obra. O rc 2/75 apenda `-<hash>` e libera a reserva. Contraexemplo: um relance de rc 124 colhido usa o wrapper como verificador. O Codex chega a rodar e encontra `LIMITE`. O wrapper devolve 75 **depois** da execução e só publica `.rc` próprio para construtor. Na rodada seguinte, o rc 124 continua sendo o último, a reserva foi cancelada e o mesmo plano pode disparar de novo. D5/D5-2 também demonstram duas execuções do mesmo lançador, com recibo antes da primeira devolução. `bin/rc_sem_colher.py:176-192,553-589,603-634` · `bin/codex_admissao.py:93-100` · `bin/codex_pergunta.sh:96,718-735,985-989,1047-1056` · `bin/tests/test_rc_sem_colher.sh:997-1002,1062-1068`

3. **BLOQUEIA — a foto é compartilhada, as listas publicadas divergem.** As duas chamadas usam o mesmo `main`, a mesma passagem por `_obras_vivas` e as mesmas funções de lista. Contraexemplo J1: com `--sem-despacho`, OB-V aparece em `RC SEM COLHER`. Com despacho aceito, o filtro a retira. O mesmo conjunto de despachadas filtra `SEM PROXIMA`, `OCIOSA` e `PARADA`. A flag pula reserva, execução e marca no RELATO. A prova de `ESPERANDO` roda com `memoriza=False`. As escritas do carimbo e da trilha pertencem ao Stop. `bin/rc_sem_colher.py:411-425,702-725` · `bin/hook_stop_fila1.py:765-791,1713-1726,1790-1792` · `bin/tests/test_rc_sem_colher.sh:1152-1158`

4. **BLOQUEIA — faltam a cadência de dois minutos e o despertar descritos no contrato.** Contraexemplo: entre 12:00 e 12:10, sem evento Stop e sem nova entrada na `ESPERA_UNICA`, a configuração da cópia não executa o vigia. Um Stop às 12:02 consulta com `--sem-despacho` e deixa o aviso na trilha. Um rc que chega durante o laço encerra a espera e é listado, sem nova chamada ao juiz naquele comando. Dois Stops concorrentes também podem ler o mesmo carimbo vencido e ambos consultar, pois a leitura e a atualização ocorrem sem trava. A primeira lacuna do laudo procede. As portas atuais de `block` retêm o turno, e a regra manda que fila pendente só avise. `.claude/settings.json:3-10` · `bin/disjuntor.py:2144-2151` · `bin/hook_stop_fila1.py:1712-1727,1782-1794,1816-1825` · `CLAUDE.md:264-265,270-277`

5. **BLOQUEIA — falha do vigia altera o caminho do Stop.** Contraexemplo: `PAREI` válido, borda preenchida e carimbo expirado. Se o juiz demora 30 s, o Stop espera sincronamente e cai no `ALLOW` de falha aberta, pulando `_libera_zerando`. A borda antiga fica. Um carimbo que seja diretório provoca o mesmo desvio já na abertura. O `BACKLOG` ilegível continua bloqueando antes do vigia. Carimbo ausente é criado. Juiz `.py` ausente ou rc estranho chega como retorno não zero capturado e, se a chamada retorna normalmente, segue pela trilha e pelas portas anteriores. Esses ramos do vigia ficam sem JSON de bloqueio e sem stdout. `bin/hook_stop_fila1.py:143-153,696-703,1092-1097,1709-1727,1781-1802,1860-1864`

6. **BLOQUEIA — `OBRA PARADA` perde fatos exigidos pelo contrato.** Contraexemplo do item 5 do c7: OB-B está numa RAIAS válida, tem rc às 11:40 e só uma marca `11:43 superado`, sem job ou avanço às 12:00. A marca suprime `SEM COLHER` e `_colheita` a rejeita para `PARADA`. O outro recorte é de 24 h: uma OB-B não cabeça ainda na RAIAS, com pasta, rc e colheita de 25 h e sem avanço, some da foto. No caso normal, a regra usa o maior entre o fim do minuto da colheita e o mtime do marcador da volta, exige **mais** de 900 s, exclui pousada pelo juiz do Stop e retorna 3 quando lista com RAIAS válida. `bin/rc_sem_colher.py:119-127,195-249,255-264,302-308,475-506,725-745` · `bin/hook_stop_fila1.py:156-175`

7. **BLOQUEIA — `OBRA PARADA` pode acusar com job local vivo.** Contraexemplo: OB-B tem JSON de vaga e flock da vaga vivos, mas outra admissão segura `meta.lock`. `_lease_viva` devolve `False` sem sondar a vaga. Há também um caso no Stop: o orçamento pode provar `ESPERANDO` por `arquivo=` e gravar o mtime antes do vigia. O juiz filho relê a memória já atualizada, vê o mesmo mtime e perde a prova que acabou de liberar o Stop. Job de pista sem fato local fica do lado de listar, como previsto no c7. `bin/rc_sem_colher.py:57-59,392-425,471-472,501-506` · `bin/hook_stop_fila1.py:785-806,943-952,1466-1480,1774-1790`

8. **BLOQUEIA — o despacho síncrono ultrapassa o teto da espera.** O `timeout 300` começa depois do juiz. O juiz espera o Bash e o wrapper espera o Codex. Um lançador que retorna após 301 s já excede o teto, mesmo com resposta válida. A segunda pergunta do laudo procede. De `01:36:39` a `02:04:12` são **27 min 33 s**. Os timestamps originais e a duração ponta a ponta da `ESPERA_UNICA` ficam [nao verificado]. Se `r.md.lock` já existia, seu mtime tampouco prova o início da chamada, pois a aquisição abre em append sem atualizar o arquivo. O item 3 pede tratar 2/75. A interface atual entrega o rc final após a execução. `CLAUDE.md:339-351` · `bin/disjuntor.py:2144-2151` · `bin/rc_sem_colher.py:578-586` · `bin/codex_pergunta.sh:187-206,598-619,888-906,980-989,1085`

9. **BLOQUEIA — a colheita automática abre outro caminho de escrita no RELATO.** Contraexemplo: a sessão registra a mesma colheita enquanto o lançador roda. O juiz decide pela foto antiga e apenda outra linha ao fim, sem conferir a marca sob a trava. A linha ainda recebe a hora da entrada do juiz, embora seja publicada após o retorno. A ordem é trava da obra → lançador → trava exclusiva do diretório do RELATO, esta última sem prazo. Um titular de `app/docs` pode manter o juiz preso mesmo após o lançador sair. O escritor existente usa o mesmo inode, com aquisição limitada. `bin/rc_sem_colher.py:539-589,595-605,632-634,709-719` · `bin/disjuntor.py:254-270` · `app/core/esteira_vigia.py:834-860,915-927`

## FILA

- **Donos dos campos.** A sessão publica `PROXIMO.md` e `lanca.sh`. `_le_proximo` lê `quem`, `passo`, `lanca` e `rc`; `despacha` consome os quatro. `_reserva_e_lanca` escreve e lê `.despacho`. `_marca_despacho` escreve `colhido`; `marcas_datadas` lê as marcas para as listas e os relances. `pausar.sh` publica e retira a pausa; o juiz lê sua presença e recusa antes da reserva. Se a pausa é publicada entre essa leitura e o Bash, o juiz ainda inicia o lançador. O wrapper reconfere a pausa no ramo construtor. `bin/rc_sem_colher.py:71-92,145-158,176-192,539-634` · `bin/pausar.sh:39-52,63-71` · `bin/codex_pergunta.sh:539-552,598-605`
- **Donos da consulta e do aviso.** O Stop passa `--sem-despacho`; `main` interpreta a flag, calcula `paradas` e `despachados` e publica ambos em `--resumo`. Consumidor instalado desses contadores [nao verificado]. `_vigia_rc_sem_colher` é o único ponto de escrita do carimbo na cópia e lê seu mtime. `_prova_arquivo` lê seu inode para recusá-lo como prova. A decisão de cadência lê o relógio uma vez; a trilha lê outro horário para datar o registro. `main` escreve `VIGIA` via `_trilha`, e o selo lê esse rótulo. Leitor operacional do rótulo [nao verificado]. `bin/rc_sem_colher.py:702-725,736-745` · `bin/hook_stop_fila1.py:39-51,747-760,1704-1727,1790-1792` · `bin/tests/test_rc_sem_colher.sh:1140-1144`
- **Juízes, passo e fallbacks.** O Stop delega as listas ao juiz existente, que reutiliza as autoridades de fechamento, `ESPERANDO`, censo e vaga. A composição da dispensa por atividade aparece duas vezes, em `ociosas` e `_ocupada`, e pode sondar a mesma lease duas vezes numa chamada. `passo=` vem de `BACKLOG[3]`, normalizado e limitado a 80 caracteres, com fallback `SEM-LINHA`. Isso segue a fonte pedida pelo c7 no caso geral. No caso específico de sessão do v2 3(c), D8 declara `passo: merge` no plano e exige `passo=verificador devido` do BACKLOG. O selo fixa a leitura pela célula. Outro fallback relevante é `_rc_de` aceitar o primeiro número de um `.rc` sem `rc=N`, valor usado pelo despacho. `bin/rc_sem_colher.py:161-164,369-425,444-472,475-506,603-618` · `bin/tests/test_rc_sem_colher.sh:924-925,944-945,989-992`
- **Três mutantes.** `vigia-despacha` retira a flag e V4 cobra ausência de recibo, reserva e marca. `vigia-carimbo-prova` retira a exclusão do carimbo e V7 cobra a recusa da prova. `vigia-corta-saida` corta a cauda em 20 caracteres e V1 exige um prefixo mais longo, suficiente para matar esse corte. V1 só confere o prefixo, portanto um corte depois dele pode passar. O harness exige âncora única e `AssertionError`. São **0 `except` novos** no diff fornecido. Suíte integral, placar de mutantes, identidade Git do commit e do pai e medida de produção antes/depois [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1160-1189,1197-1216,1412-1420` · `bin/rc_sem_colher.py:539-589` · `bin/hook_stop_fila1.py:1709-1727,1863-1864`

## 30/11 03:03 · sessao 6e3298c98ce5 · - · - · origem=Ronald (tmux)

- O vigia depende de um evento Stop. Dez minutos sem Stop produzem zero consultas periódicas nesse caminho. Num Stop aos dois minutos, a flag permite consulta e trilha, sem despacho nem despertar. Dois Stops concorrentes que leiam o mesmo carimbo vencido consultam o juiz duas vezes. Confirmei essa execução em memória, sem escrever arquivos. `.claude/settings.json:3-9`, `bin/hook_stop_fila1.py:1709-1726,1788-1792`.
- O vigia espera o filho de forma síncrona por até 30 s. Quando há aviso, `_trilha` ainda chama Git com prazo próprio de 10 s. Timeout ou carimbo ilegível passam direto ao `ALLOW` de falha aberta e pulam o ESPERANDO, o PAREI e a atualização da borda. Confirmei em memória que timeout, rc estranho e juiz ausente deixam stdout vazio. Os dois últimos registram `VIGIA` e seguem o fluxo. BACKLOG ilegível ainda bloqueia antes do vigia. `bin/hook_stop_fila1.py:39-53,143-153,1669-1674,1713-1727,1782-1802,1860-1864`.
- O orçamento pode chamar `_esperando_uma_vez` antes do vigia e memorizar o avanço de `arquivo=`. O juiz então lê a memória deste Stop, perde a prova pela igualdade do mtime e pode acusar uma obra com espera provada. `bin/hook_stop_fila1.py:785-804,943-952,1466-1480,1774,1790`, `bin/rc_sem_colher.py:421-425,503-506`.
- O carimbo tem um ponto de escrita e leitura operacional, e também é lido para excluir prova por inode. Um hardlink preexistente do carimbo para o RELATO é aceito como arquivo regular. Vencidos os 120 s, o `ftruncate` apaga o conteúdo do inode antes da decisão de PAREI. `bin/hook_stop_fila1.py:696-703,747-760,1704-1723,1790-1794`.
- O despacho apenda a marca diretamente ao RELATO, somando uma porta de escrita à de `esteira_vigia`. A ordem é trava da obra, espera do filho, trava do diretório do RELATO sem prazo. Um detentor prolongado de `app/docs` prende o juiz mesmo após o filho concluir. Um escritor que leu a versão anterior e regrava sem flock, como `gerar_cortes.py`, pode apagar a nova marca. `bin/rc_sem_colher.py:539-589`, `bin/disjuntor.py:254-257`, `app/core/esteira_vigia.py:834-860`, `bin/gerar_cortes.py:117,136`.
- O bloqueio de duração procede. O `timeout 300` envolve só o laço posterior ao juiz, que aguarda o lançador e, transitivamente, o Codex. A diferença dos horários do laudo é 27m33s. A origem dos horários e o tempo ponta a ponta estão [nao verificado]. O mtime de uma trava já existente não prova o começo da chamada, pois o wrapper a abre por append e toma flock sem escrever nela. `CLAUDE.md:345-352`, `bin/disjuntor.py:2144-2151`, `bin/rc_sem_colher.py:578-579`, `bin/codex_pergunta.sh:187-206,888-906,948-989`.
- O mesmo plano pode lançar duas vezes se um verificador de leitura executar e o Codex retornar 2 sem produzir `.rc`. O wrapper normaliza 2 e 75 só no papel construtor. Um `relance rc 124` sobre o rc já colhido volta a passar mesmo com novos arquivos locais e, depois do `-hash`, pode lançar de novo. A condição é demonstrável no código. Ocorrência real [nao verificado]. `bin/codex_pergunta.sh:723-734,987-989,1059-1067,1085`, `bin/rc_sem_colher.py:567-582,603-608,620-634`.

## 30/11 03:02 · sessao fc2f3fe02035 · - · - · origem=Ronald (tmux)

- O despacho aceita um `lanca.sh` que executa ação proibida. O filtro procura palavras no texto bruto e o Bash interpreta o arquivo depois. Conferi em memória que `git 'mer''ge' main` passa. Trocar o arquivo entre a leitura e a execução também basta, pois sob a trava só se relê `PROXIMO.md`. A fixture aprovada roda `printf` sem passar pela admissão. `bin/rc_sem_colher.py:136-139,510-536,557-560,578-579`, `bin/tests/test_rc_sem_colher.sh:997-1002,1043-1046`.
- A reserva de execução é SHA-256 do texto de `PROXIMO.md`, com `<hash> <volta>` em `.despacho` sob `flock` exclusivo não bloqueante. O juiz sincroniza a reserva antes de executar e a cancela no rc 2/75. O wrapper também devolve 75 por `LIMITE` depois de executar Codex. Exemplo com papel verificador, saída fora de `logs/OB-B` e limite após iniciar Codex, o `.rc` original continua colhível e a rodada seguinte chama o mesmo plano. D5 já demonstra o efeito seguido de retry ao remover o recibo entre rodadas. `bin/rc_sem_colher.py:176-192,553-589`, `bin/codex_admissao.py:93-100`, `bin/codex_pergunta.sh:96,217-238,718-725,985-989,1047-1056`, `bin/tests/test_rc_sem_colher.sh:1062-1068`.
- Pausa presente no check recusa. A publicação sob a meta-trava pode ocorrer entre o check e o subprocesso, e o verificador não passa pelo ramo que revalida a pausa do construtor. `bin/pausar.sh:23-30,69-71`, `bin/rc_sem_colher.py:557-579`, `bin/codex_pergunta.sh:467,539-552,942-946`.
- A marca de colheita usa a foto anterior ao lançamento e escreve depois sem reler o RELATO sob sua trava. Se a sessão colher o mesmo rc enquanto o launcher roda, o juiz apenda outra marca. A hora escrita vem da borda anterior ao lançamento. A trava de obra segue tomada através da execução e do `flock` bloqueante do diretório do RELATO. Outro titular que detenha esse último inode mantém a espera aberta após o launcher retornar. O mesmo inode tem aquisição limitada na porta canônica do arquivo. `bin/rc_sem_colher.py:539-589,595-605,632-634,713`, `app/docs/RELATO.md:16409`, `app/core/esteira_vigia.py:834-860`.
- A medida informada de 01:36:39 a 02:04:12 dá 27min33s. Timestamps brutos [nao verificado]. O shell só aplica `timeout 300` ao laço posterior, o juiz espera Bash e o wrapper espera Codex. O `.rc` novo só encerra o laço e é listado, o juiz é consultado no início de outra espera. O carimbo do Stop é limitação de frequência por evento e inexiste disparo de parede independente na configuração inspecionada. `bin/disjuntor.py:2144-2151`, `bin/rc_sem_colher.py:578-579`, `bin/codex_pergunta.sh:980-989`, `CLAUDE.md:348-351`, `.claude/settings.json:3-10`, `bin/hook_stop_fila1.py:1704-1727,1790`.
- Para `OBRA PARADA`, conferi em memória a mesma foto de OB-B, rc 11:40 e relógio 12:00. Colhido às 11:43 lista desde 11:44. Superado às 11:43 devolve lista vazia. Um brief há 960 s e rc anterior sem colheita também devolvem lista vazia. Sem `PROXIMO.md`, o brief posterior suprime ainda `RC SEM COLHER`. `bin/rc_sem_colher.py:242-262,302-308,488-506`.
- Timeout ou carimbo inválido preservam silêncio via falha-aberto, mas pulam a transição que o Stop fazia depois de `BACKLOG ilegivel`. Exemplo `PAREI` com borda preenchida e carimbo symlink conserva a borda antiga, pois `_libera_zerando` deixa de rodar. Retorno estranho ou script `.py` ausente produz retorno não zero capturado e segue a decisão. Dois Stops concorrentes podem ler o carimbo vencido antes da gravação e ambos chamar o juiz. `bin/hook_stop_fila1.py:143-153,696-703,1092-1097,1709-1727,1781-1802,1863-1864`.

## 30/11 03:01 · sessao 23b933445bd1 · - · - · origem=Ronald (tmux)

OBRA PARADA diverge do contrato c7 para `superado`. Com RAIAS fresca, `OB-B/v1/r.rc` às 11:40 e apenas `- 11:43 superado OB-B v1/r.rc (11:40)`, às 12:00 sem job a obra some de PARADA e de SEM COLHER. Reproduzi PARADA em memória. A marca suprime SEM COLHER e invalida a colheita usada por PARADA. `bin/rc_sem_colher.py:156-158,255-264,302-308,488-493`

O passo de sessão na própria D8 é `merge`, mas a asserção exige o estado da célula, `verificador devido`. O c7 pede o estado no caso geral. Para o caso específico do contrato v2 item 3(c), o plano da sessão sequer é lido. A publicação recente do plano também não reinicia o prazo, pois `PROXIMO.md` é excluído da foto de atividade. `bin/tests/test_rc_sem_colher.sh:924-945,989-992`; `bin/rc_sem_colher.py:222-223,475-506`

Uma lease realmente viva pode deixar a obra listar se outra chamada segura simultaneamente `meta.lock`. A sonda escolhe `False` sem examinar o JSON ou o flock da vaga. O vigia usa `_ocupada` para PARADA, enquanto OCIOSA recompõe o mesmo predicado e pode sondar a mesma obra outra vez. `bin/rc_sem_colher.py:392-408,456-472,503-506,723-725`

Os IDs da lista vêm de todas as raias, e o estado terminal é delegado ao juiz existente. A interseção com a foto perde pastas e `.rc` com mais de 24h, embora o ID ainda esteja em RAIAS. O início normal usa o fim do minuto de colheita e o mtime da volta montada, escolhendo o maior, e exige mais de 900 s. `bin/rc_sem_colher.py:119,195-245,475-506`; `bin/hook_stop_fila1.py:156-175`

A marca automática também usa o horário da entrada do juiz depois que o lançamento síncrono termina. Um lançamento iniciado às 01:36 que termina às 02:04 com rc 1 e sem `.rc` novo grava `01:36` na colheita de 02:04. Com brief de 01:35, a avaliação seguinte pode acusar desde 01:37. `bin/rc_sem_colher.py:493-506,537-540,578-586,713`

Amostrei três mutantes em memória. `parada-cabeca-R1` eliminou a não-cabeça OB-B. `parada-do-rc-R2` trocou `desde=11:44` por `11:30`. `parada-fora-da-raia-R4` reinseriu PUSH. O harness exige âncora única e `AssertionError`. A suíte integral escreve arquivos e ficou [nao verificado]. `bin/tests/test_rc_sem_colher.sh:924-943,989-992,1200-1216,1358-1365`

## 30/11 02:59 · sessao 184140007b59 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## 1. O que a R3b fecha

**Item 4 — parcial.** A R3b entrega o R4 por empresa para 11/2026. O delta R5 da segunda rodada, o alarme de órfãs e a conferência do uso do admin nos casos ainda retidos ficam [nao verificado]. O BECO anterior já fornece o nominal de (a) e os totais de (b)–(f). A igualdade das contagens de `ExportacaoDominio` e `FechamentoMensal` na R3b verifica apenas essas duas cardinalidades. `stdout JSON:1–3` · `app/docs/RELATO.md:15303` · `app/docs/PROMPTS.md:3155–3157` · `bin/r5_idempotencia_frota.py:40–101,122–133`

**Sonda mínima restante do item 4:**

1. **R5.** Obter, a partir da mesma foto inicial, o delta `foto3 − foto2` para 11/2026, empresas 2/3/4, em célula/ata, chamado, `DiaPago` e hash do `FechamentoMensal`, com nascidos, mortos e alterados. O roteiro existente está fixado na 10 e executa cartório com `apply` e recálculo. O delta precisa vir de uma execução em sombra com escrita, fora desta leitura. `bin/r5_idempotencia_frota.py:26–27,40–101,104–132`
2. **Órfãs e BECO.** Contar por empresa as órfãs que o vigia indica como encerráveis e sem evento pendente vivo, filtrando `data_evento` pela janela de cada empresa. Reaproveitar o nominal de (a) e os totais de (b)–(f). Cruzar só os casos ainda retidos e devolver `colNN`, dia, motivo, porta oferecida, quem podia agir e ato registrado, se houver. Nas duas retenções de (e), acrescentar a guarda que efetivamente barrou o caso. `app/chamados/reconciliador.py:1166–1176,1325–1341,440–463,558–598` · `app/ponto/janelas.py:54–57` · `app/chamados/models.py:677–712` · `app/folha/fora_da_folha.py:231–250` · `app/core/models.py:285–306`

**Item 5 — medido no escopo do validador interno.** Empresas 2/3/4 com **362 / 62 / 16 linhas**, zero erros de cada tipo e **2 / 0 / 1** saídas no crivo cadastral. A view passa os mesmos fechamentos em memória à classificação e à montagem e valida as linhas resultantes. A identidade da foto com a do BECO e o reuso dos mesmos objetos na execução da sonda ficam [nao verificado]. Para fechar essa amarração, basta vincular o resultado ao identificador do dump do BECO e à chamada que reutilizou os objetos. Se esse vínculo não existir, basta repetir classificação, montagem e validação na foto do BECO. O leiaute assinado do DP, inclusive 0025, segue [nao verificado]. `stdout JSON:1–3` · `app/folha/views.py:215–220,273–287` · `app/docs/PROMPTS.md:3156–3157,3170`

## 2 e 3. Donos e linhas novas para `lista.md`

O caminho do juiz na cópia é `app/ponto/management/commands/e6_oraculo.py`. Quando há uma divergência por dia-colaborador, `InsumosDoDono.dono(dia)` carrega os insumos reais. Folga indefinida ou vínculo ausente dão **CADASTRO** primeiro. Batida solta real em turno aberto ou paridade ímpar dão **BATIDA**. Depois, fase deslocada lavrada ou Cadastro × Realidade dão **CADASTRO**, e o resíduo dá **ESTRUTURA**. O juiz opera sobre o dia, enquanto a L-099 também cobre diretamente a incoerência entre leitores. `app/ponto/management/commands/e6_oraculo.py:98–110,182–212` · `app/docs/LEIS.md:122` · `app/docs/ESTRUTURAL.md:29–39`

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| R3b · `cartao_x_txt` | 7 | VIVA COM DONO · **ESTRUTURA**, classe cartão lido × fechamento gravado · `O48 / FECHAMENTO-ONLINE`, passo 5. `O1 / COERENCIA-PORTAO` é a obra fechada do portão. `app/docs/BACKLOG.md:1397,1472` | `app/relatorios/cartao_pela_celula.py:44–76,217–254` · `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51–75` · `app/folha/views.py:273–283` | **2 colaboradores na competência inteira**, repetidos nas três saídas. O comando compara rubricas do cartão com o gravado. A diferença contra as linhas montadas em memória, os `colNN` e a causa de cada delta ficam [nao verificado]. O juiz diário não se aplica ao total mensal. `stdout JSON:1–3` |
| R3b · `he_pendente` | 7 | PASSIVO OPERACIONAL · janela de **CADASTRO** pela L-097. Dono de eventual divergência pela L-099 [nao verificado]. `app/docs/LEIS.md:115,122` | `app/folha/porta_export.py:155–201,483–502` · `app/ponto/services/espelho.py:741–768` | **2.539 / 617 / 151** entradas do espelho. A coleta conta por ponta e também transporta o caso de dia sem previsto inteiro. O filtro de decisão viva é aplicado na trava. `stdout JSON:1–3` · `app/folha/porta_export.py:691–706` |
| R3b · `he_pendente_trava_dias` | 7 | PASSIVO DO ADMIN · **CADASTRO** para a regra da janela e do limite, decisão do admin pela L-097 e O214. Erro cadastral ou outro defeito individual [nao verificado]. `app/docs/LEIS.md:115` · `app/docs/BACKLOG.md:1313` | `app/folha/porta_export.py:205–242,691–706` · `app/ponto/services/gestao_he.py:69–95` | **0 / 0 / 9** dias-colaborador únicos acima do limite e sem decisão vigente. A trava estava ligada nas três empresas. `stdout JSON:1–3` |
| R3b · `lavratura_sem_furo_apurado` | 7 | VIVA COM DONO · **ESTRUTURA**, classe lavratura sem apuração de furo · `O140`. `app/docs/BACKLOG.md:1367` | `app/folha/porta_export.py:429–439,717–719` · `app/ponto/services/dia_pago.py:599–622` | **1 / 3 / 0** colaboradores com pelo menos uma linha diária de `DiaPago` com `furo_apurado=NULL` no escopo da testemunha. A regra declara o dono e mantém o sinal fora de `falhas`. `stdout JSON:1–3` |
| R3b · `dias_em_aberto` | 7 | VIVA -- precisa sonda · passivo do DP pela regra escrita. Dono L-099 por dia [nao verificado]. `app/docs/LEIS.md:87,122` · `app/docs/BACKLOG.md:1437` | `app/ponto/services/dia_decidido.py:354–363` · `app/ponto/services/dias_em_aberto.py:40–47,77–85` · `app/ponto/management/commands/e6_oraculo.py:98–110,182–195` | **93 / 3 / 2** dias. A lista reúne turno aberto, saída órfã e furo apurado, descontando os já decididos e o turno em curso. Para atribuir **BATIDA**, **CADASTRO** ou **ESTRUTURA**, falta o dia-colaborador e a leitura dos insumos do juiz. `stdout JSON:1–3` |
| R3b · `espelho_x_dia_pago` | 7 | VIVA -- precisa sonda · **ESTRUTURA** para a quebra de paridade R4 sob os mesmos insumos. Classe espelho calculado × `DiaPago` lavrado · `O-DIA-PAGO`, fatia 2. Dono L-099 por dia e obra da causa específica [nao verificado]. `app/docs/LEIS.md:122,154` · `app/docs/BACKLOG.md:1272` | `app/folha/porta_export.py:57–77,106–125,602–616` · `app/ponto/management/commands/e6_oraculo.py:182–195` | **7 / 0 / 0** diferenças diárias. Para atribuir a causa, faltam `colNN`, dia, os dois valores e o carimbo da lavra. O `ESPELHO-FERIADO-DOBRA` do BACKLOG é um antecedente fechado da competência 10. A correspondência com os sete da 11 fica [nao verificado]. `stdout JSON:1–3` · `app/ponto/models.py:378–383` · `app/docs/BACKLOG.md:1677` |
| R3b · `linha_x_badge_nao_medido.fora_do_txt` | 7 | COBERTURA · sem dono L-099 para o contador. Motivo individual da exclusão [nao verificado]. `app/docs/LEIS.md:122` · `app/folha/porta_export.py:258–276` | `app/folha/porta_export.py:385–400,450–457,662–677` | **258 / 60 / 7** comparações sem badge. `fora_do_txt` é o motivo devolvido quando o comparador recebe `badge=None`. O número mede ausência de comparação. `stdout JSON:1–3` |
| R3b · `falhas` | 7 | AGREGADO · herda os donos dos componentes. `O292` cobre a decomposição por empresa e competência. `app/docs/BACKLOG.md:1724` | `app/folha/porta_export.py:691–706,738–742,768–779` | **2 / 2 / 11**. São **2** de cartão × gravado na competência, contados uma vez, mais **9** dias de HE da emp4. `falhas_proprias = 0 / 0 / 9` e `falhas_da_competencia = 2 / 2 / 2`. `stdout JSON:1–3` |
| R3b · crivo `sem_codigo_dominio` | 7 | VIVA · **CADASTRO**, lista do admin pela regra escrita. `app/docs/LEIS.md:122` · `app/folha/export.py:980–983` | `app/folha/export.py:819–833,980–983` | **1 / 0 / 1** no campo `codigo_dominio`. Emp2 `col677` e emp4 `col758`, fora antes da montagem. `stdout JSON:1,3` |
| R3b · crivo `codigo_dominio_invalido` | 7 | VIVA · **CADASTRO**, lista do admin. `CODIGO-DOMINIO-VALIDO` cobre o crivo. `app/docs/LEIS.md:122` · `app/docs/BACKLOG.md:2089` | `app/folha/export.py:819–833,984–989` | **1 / 0 / 0** no campo `codigo_dominio`. Emp2 `col1041`, fora antes da montagem. Correção individual do cadastro [nao verificado]. `stdout JSON:1` |

## 30/11 02:56 · sessao f04aa22d2e90 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 4

1. **O vínculo ainda aceita uma árvore da obra errada.** Se um commit alcançável carrega a árvore de Y e declara apenas `OBRA: OBRA-X`, `_tree_da_obra` devolve `True` para X. Com os demais requisitos satisfeitos, essa árvore pode soltar X. O código prova a existência de uma mensagem com o ID, enquanto o handback exige a árvore do `HEAD` efetivamente lido. Confirmei o retorno com a saída do Git simulada em memória. `bin/disjuntor.py:1024`, `bin/disjuntor.py:1033`, `bin/disjuntor.py:1371`, `.claude/agents/verificador.md:19`
2. **Uma reprovação com meta ilegível arma o B3 sem guardar a árvore.** Com `PermissionError` no meta de `r1`, o handback `ACHADO` sobre A grava `r1` em `reprovados`, mas a árvore fica fora de `arvores_reprovadas`. Reproduzi em memória: após o rearme arquivar `r1`, um segundo transcript reprova C e aprova A com mudança só em `app/docs/`. Na segunda varredura, X solta. O selo entre transcripts usa meta legível. `bin/disjuntor.py:938`, `bin/disjuntor.py:945`, `bin/disjuntor.py:956`, `bin/disjuntor.py:1215`, `bin/disjuntor.py:1343`, `bin/disjuntor.py:1491`, `bin/tests/test_b3_solta_sozinho.sh:560`
3. **Um meta legível com papel ausente ainda faz a reprovação sumir da varredura.** Com o mesmo `REPROVADO` legível e `meta.json` igual a `{}`, `_meta(estrito=True)` devolve `{}`. A varredura pula o agente e o PreToolUse de `git commit` recebe `[True]` sem gravar a reprovação. Confirmei em memória. O selo simula falta de permissão, enquanto `{}` percorre outro ramo. `bin/disjuntor.py:467`, `bin/disjuntor.py:932`, `bin/disjuntor.py:1177`, `bin/disjuntor.py:2841`, `bin/tests/test_b3_solta_sozinho.sh:578`
4. **O escritor confirma histórico que o leitor considera inutilizável.** Com `arvores_reprovadas: [7]`, o escritor acrescenta A e retorna `[True]` se gravar. `_candidata_solta` rejeita `[7, A]`. Um `ACHADO` com 40 hex de objeto inexistente também entra no histórico antes da prova. Depois de arquivado e fora do transcript, esse OID continua vetando aprovações futuras quando o `diff-tree` falha, mesmo após rearme. O selo de histórico ilegível usa um objeto JSON inteiro, e o selo do hex inventado reinicia a fixture antes de testar outra volta. `bin/disjuntor.py:685`, `bin/disjuntor.py:1215`, `bin/disjuntor.py:1311`, `bin/disjuntor.py:1340`, `bin/disjuntor.py:1000`, `bin/disjuntor.py:1376`, `bin/disjuntor.py:1491`, `bin/tests/test_b3_solta_sozinho.sh:619`, `bin/tests/test_b3_solta_sozinho.sh:203`

### Os quatro exemplos da ver5

| Ponto | Resultado na c9 e selo que acusa a reversão |
|---|---|
| **1. Declaração ambígua ou forjada** | `OBRA: OBRA-X OBRA-Y` produz `[None]`, o merge dá RC 1 e a linha deixa de vincular a árvore. `APROVA-DIFF OBRA-X OBRA-Y` deixa de fornecer digest para X. A declaração forjada com um único ID continua aceitando o vínculo do bloqueio 1. `c_declaracao_de_duas_obras` acusa a reversão no passo **2** para vínculo, **5** para a resposta do merge e **7** para recibo. `bin/disjuntor.py:651`, `bin/disjuntor.py:1033`, `bin/disjuntor.py:1685`, `bin/disjuntor.py:1797`, `bin/tests/test_b3_solta_sozinho.sh:537`, `bin/tests/test_b3_solta_sozinho.sh:542`, `bin/tests/test_b3_solta_sozinho.sh:544` |
| **2. A reprovada em outro transcript** | Com meta legível no primeiro transcript, A permanece no histórico após B soltar X. No segundo, A com mudança só em docs e A exata mantêm X parada. `c_reprovada_de_outro_transcript` acusa a retirada da escrita ou da união com o histórico no passo **4**. A variante com meta ilegível ainda falha conforme o bloqueio 2. `bin/disjuntor.py:1215`, `bin/disjuntor.py:1343`, `bin/disjuntor.py:1376`, `bin/tests/test_b3_solta_sozinho.sh:560`, `bin/tests/test_b3_solta_sozinho.sh:736` |
| **3. Meta ilegível e observação inválida** | O `PermissionError` da ver5 agora arma Y, gera aviso após gravação bem-sucedida e exclui a aprovação daquele agente. `c_meta_ilegivel_conta_contra` acusa as reversões nos passos **1**, **2** e **4**, respectivamente. Com `b3_sem_obra_obs: {"aid":"x"}`, a observação devolve `None` e o commit recebe `B3-NAO-GRAVOU` com o campo no motivo. `c_sem_obra_ilegivel_recusa`, passo **1**. O meta `{}` ainda falha conforme o bloqueio 3. `bin/disjuntor.py:932`, `bin/disjuntor.py:1204`, `bin/disjuntor.py:1298`, `bin/disjuntor.py:2845`, `bin/disjuntor.py:3211`, `bin/tests/test_b3_solta_sozinho.sh:578`, `bin/tests/test_b3_solta_sozinho.sh:593` |
| **4. Ocorrência arquivada com escrita indisponível** | Corrigido na decisão sob trava. Com a chave em `rearmado` ou `liberado` e a árvore já no histórico, duas tentativas podem passar mesmo com falha de escrita. Se a árvore conhecida ainda faltar, o acréscimo exige gravação. `c_arquivada_nao_trava` acusa a exigência indevida nos passos **3/6** e protege a reprovação nova no **7**. `bin/disjuntor.py:1215`, `bin/disjuntor.py:1223`, `bin/disjuntor.py:1309`, `bin/tests/test_b3_solta_sozinho.sh:604`, `bin/tests/test_b3_solta_sozinho.sh:747` |

### Histórico, leitores e recibo

- **Histórico.** O único escritor lógico encontrado é `decide_b3._fn`, com `setdefault` e `append`. `_com_estado` grava fisicamente o JSON sob `flock`. A candidatura é o único leitor para decisão e a prova recebe a união já calculada. Rearme, solta por `ERRO-BOBO`, solta por `DESENHO` e migração preservam o campo. Rodar duas vezes com os mesmos OIDs preserva a lista sem duplicatas. O estado **inteiro** pode mudar entre as duas chamadas: se reprovação e aprovação já estão no transcript, a primeira chamada arma e a segunda pode soltar. Campo ausente equivale a lista vazia. Um valor como `{}` impede a solta automática e produz motivo no recibo se houver árvore a anotar. Uma lista com elemento de outro tipo percorre o bloqueio 4. `bin/disjuntor.py:863`, `bin/disjuntor.py:382`, `bin/disjuntor.py:1213`, `bin/disjuntor.py:1238`, `bin/disjuntor.py:1258`, `bin/disjuntor.py:1284`, `bin/disjuntor.py:1340`, `bin/disjuntor.py:1376`, `bin/disjuntor.py:1491`
- **Declaração.** Merge e `_tree_da_obra` compartilham `_obras_do_texto`. `APROVA-DIFF` usa o mesmo validador de identidade e descarta a linha ambígua. `commit_msg.sh` delega ao merge quando há `MERGE_HEAD` e recusa RC 1. O Stop consulta `julga_b3` e reconhece citações no RELATO, onde X e Y podem ser nomeados separadamente. `rc_sem_colher.py` lê nomes de diretório e marcas de colheita do RELATO. `regua_tickets.sh` lê citações entre colchetes com dígito e confere a tabela. A linha do exemplo fica fora desses dois últimos formatos. `bin/disjuntor.py:655`, `bin/disjuntor.py:808`, `bin/disjuntor.py:1010`, `bin/disjuntor.py:1033`, `bin/disjuntor.py:1685`, `bin/disjuntor.py:1797`, `bin/commit_msg.sh:33`, `bin/commit_msg.sh:41`, `bin/hook_stop_fila1.py:117`, `bin/hook_stop_fila1.py:1576`, `bin/rc_sem_colher.py:24`, `bin/rc_sem_colher.py:57`, `bin/regua_tickets.sh:81`
- **Recibo.** Para um acréscimo reconhecido e marcado em `novo`, falha de escrita deixa `[False]` e recusa. Com achado ou final sem obra, JSON de estado ilegível ou trava ocupada abortam antes de `_fn`, deixam `reg=[]` e dão `B3-NAO-GRAVOU` genérico. Sem achado nem final sem obra, `[True]` é posto antes de consultar o estado, então o PreToolUse pode passar apesar da falha. O merge de mão única com estado ilegível ou trava ocupada dá RC 4. Mão dupla sai antes dessa consulta. Há passagem sem a reprovação gravada quando a varredura a perde, como no bloqueio 3. `bin/disjuntor.py:365`, `bin/disjuntor.py:373`, `bin/disjuntor.py:1177`, `bin/disjuntor.py:1311`, `bin/disjuntor.py:1391`, `bin/disjuntor.py:1697`, `bin/disjuntor.py:2841`, `bin/tests/test_b3_solta_sozinho.sh:630`

### Classes e regressões

- **Juiz, escritor, relógio e trava.** A decisão continua em `decide_b3`, e a escrita do histórico tem um único ponto. Apliquei o delta fornecido como evidência da contagem: **0 cláusulas `except` novas**, com **64 cláusulas Python** na cópia, e **0 novos pontos de leitura do relógio**. O fallback de `agora` continua, e o novo aviso de meta ilegível usa o relógio da trilha existente. A prova Git fica entre as duas transações de estado, fora do `flock`, e a segunda recalcula a chave da candidata. No rearme, a ordem continua RELATO → estado → marca `RESPONDIDA` após confirmar a gravação. `bin/disjuntor.py:209`, `bin/disjuntor.py:351`, `bin/disjuntor.py:1175`, `bin/disjuntor.py:1204`, `bin/disjuntor.py:1217`, `bin/disjuntor.py:1251`, `bin/disjuntor.py:1309`, `bin/disjuntor.py:1360`, `bin/disjuntor.py:1473`, `bin/disjuntor.py:1502`
- **Os três mutantes reancorados removem o que declaram.** Cada âncora ocorre uma vez. Apliquei as substituições em memória: `B3-topo-fora-da-trava` move a leitura para fora, violando `b3_atomico` **1**. `v2-id-cru` devolve `O9` para `O9 (C)`, violando `b3` **17**. `v2-obra-cruza-linha` devolve `Y9 FOO-BAR` para `OBRA: Y9` seguido de `FOO-BAR`, violando `b3_codex` **52**. Os executores contam qualquer RC diferente de zero como morte. `bin/tests/test_disjuntor.sh:475`, `bin/tests/test_disjuntor.sh:934`, `bin/tests/test_disjuntor.sh:957`, `bin/tests/test_disjuntor.sh:1295`, `bin/tests/test_disjuntor.sh:1672`, `bin/tests/test_disjuntor.sh:1858`, `bin/tests/test_disjuntor.sh:1982`, `bin/tests/test_b3_solta_sozinho.sh:661`

### FILA

- Estado legado com chave arquivada e transcript indisponível não recupera a árvore. A porta do PreToolUse também continua sem reconhecer `git` e `commit` separados por continuação de linha. `bin/disjuntor.py:928`, `bin/disjuntor.py:1213`, `bin/disjuntor.py:1519`, `bin/disjuntor.py:2831`
- `b3_sem_obra_obs: [7]` também expõe divergência de validação. O escritor aceita acrescentar o ID e o contador devolve `None` para a lista resultante. O selo da ver5 cobre o objeto JSON no lugar da lista. `bin/disjuntor.py:3211`, `bin/disjuntor.py:3232`, `bin/disjuntor.py:3240`, `bin/tests/test_b3_solta_sozinho.sh:593`
- As sondas foram em memória, com Git, gravação e falhas simulados quando necessário. As suítes integrais criam arquivos temporários. Identidade Git da cópia, RCs integrais, logs RED, censo e incidência em produção ficam **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:29`, `bin/tests/test_disjuntor.sh:37`

## 30/11 02:56 · sessao 1437d316bc0e · INVENTARIO-PELA-REGRA · sonda · origem=Code

## R3b na sombra · 11/2026

As referências `stdout JSON:1`, `:2` e `:3` identificam as três linhas JSON do dado raspado, na ordem das empresas 2, 3 e 4.

| Empresa | R4 — contadores diferentes de zero | `cartao_x_txt` | Item 5 — linhas e erros de layout | Item 5 — saídas pelo crivo cadastral | `antes == depois` |
|---|---|---:|---|---|---|
| **2** | `universo=220`, `dias_em_aberto=93`, `espelho_x_dia_pago=7`, `he_pendente=2539`, `lavratura_sem_furo_apurado=1`, `linha_x_badge_nao_medido.fora_do_txt=258`, `falhas=2`, `falhas_da_competencia=2` | **2** | **362** linhas, **0** erros de cada tipo | **2** saídas. `sem_codigo_dominio=1` (`col677`, campo `codigo_dominio`), `codigo_dominio_invalido=1` (`col1041`, campo `codigo_dominio`), `cadastro_zero=0` | **Sim.** `ExportacaoDominio=0`, `FechamentoMensal=478` nas duas contagens. `stdout JSON:1` |
| **3** | `universo=57`, `dias_em_aberto=3`, `he_pendente=617`, `lavratura_sem_furo_apurado=3`, `linha_x_badge_nao_medido.fora_do_txt=60`, `falhas=2`, `falhas_da_competencia=2` | **2** | **62** linhas, **0** erros de cada tipo | **0** saídas. `sem_codigo_dominio=0`, `codigo_dominio_invalido=0`, `cadastro_zero=0` | **Sim.** `ExportacaoDominio=0`, `FechamentoMensal=117` nas duas contagens. `stdout JSON:2` |
| **4** | `universo=16`, `dias_em_aberto=2`, `he_pendente=151`, `he_pendente_trava_dias=9`, `linha_x_badge_nao_medido.fora_do_txt=7`, `falhas=11`, `falhas_da_competencia=2`, `falhas_proprias=9` | **2** | **16** linhas, **0** erros de cada tipo | **1** saída. `sem_codigo_dominio=1` (`col758`, campo `codigo_dominio`), `codigo_dominio_invalido=0`, `cadastro_zero=0` | **Sim.** `ExportacaoDominio=0`, `FechamentoMensal=23` nas duas contagens. `stdout JSON:3` |

- **R4.** `cartao_x_txt=2` é uma contagem da competência inteira e entra uma vez em qualquer soma entre empresas. A trava de HE estava ligada nas três empresas, com **0 / 0 / 9** dias acima do limite e sem decisão. `fora_do_txt` registra casos em que a comparação linha × badge ficou sem medição. `stdout JSON:1–3` · [app/folha/porta_export.py:258](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/porta_export.py:258) · [app/folha/porta_export.py:691](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/porta_export.py:691) · [app/folha/porta_export.py:766](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/porta_export.py:766)
- **Layout.** Em cada empresa, deu zero para tamanho, constante e campo não numérico do `reg10`; tamanho, formato e data inválida do `reg11`; quantidade de `reg11` diferente do valor da rubrica `8792`; e linha desconhecida. Os três `colNN` da tabela saíram pelo crivo antes da montagem. `stdout JSON:1–3` · [app/folha/export.py:266](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/export.py:266) · [app/folha/export.py:821](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/export.py:821) · [app/folha/export.py:980](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/export.py:980)
- **Execução.** O trecho fornecido traz os três JSONs, com `erro_cartao_x_txt=false` nos três, e nenhum traceback. Código de saída do processo [nao verificado]. `stdout JSON:1–3`

## O que fica MEDIDO no R2

- **Item 4 — MEDIDO na parte R4.** R5, becos e órfãs para este recorte ficam [nao verificado]. O R5 exige comparar o estado após a segunda rodada com o estado após a primeira. A igualdade das duas contagens da R3b cobre `ExportacaoDominio` e `FechamentoMensal`. `stdout JSON:1–3` · [app/docs/PROMPTS.md:3155](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/docs/PROMPTS.md:3155) · [bin/r5_idempotencia_frota.py:122](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/bin/r5_idempotencia_frota.py:122)
- **Item 5 — MEDIDO.** A montagem, a validação de layout e o crivo cadastral estão medidos nas três empresas da comp. 11/2026. A view chama a montagem e, em seguida, `validar_layout_dominio`. `stdout JSON:1–3` · [app/docs/PROMPTS.md:3156](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/docs/PROMPTS.md:3156) · [app/folha/views.py:270](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/views.py:270)

**Próxima menor medição:** contar as órfãs sem evento nas empresas 2/3/4, recortando pela janela da comp. 11 de cada empresa e reaproveitando o predicado de leitura do vigia. O comando aceita filtro por colaborador, então o recorte por empresa e competência precisa ser aplicado na coleta. [app/ponto/management/commands/reconciliar_perguntas_orfas.py:24](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/ponto/management/commands/reconciliar_perguntas_orfas.py:24) · [app/chamados/reconciliador.py:1325](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/chamados/reconciliador.py:1325) · [app/ponto/janelas.py:54](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/ponto/janelas.py:54)

## 30/11 02:51 · sessao 26325395ccb6 · E4C-F8 · leitura · origem=Code

A sonda chama `flip_automatico --competencia` em seco, com o relógio fixado em **30/11/2026 às 07:12:00, America/Sao_Paulo**. O comando calcula a janela com todas as empresas ativas e chama o `avaliar_fila` da árvore montada. A separação entre empresas 2, 3 e 4 acontece só na saída. [app/config/crons.py:707](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/crons.py:707) · [app/ponto/management/commands/flip_automatico.py:24](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:24) · [app/config/settings/base.py:94](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/settings/base.py:94)

- **Fronteira seco/apply.** O comando monta o lote e retorna em `:52` com `apply=False`. A chamada a `flip_tipo`, as notas e o push ficam depois desse retorno. A sonda ainda abre uma transação PostgreSQL `READ ONLY` e força rollback antes de imprimir. Uma exceção propagada sai com traceback e código 1 pelo `shell --command`. O seletor conserva seus próprios fallbacks, como o de `marcos_do_dia`. [app/ponto/management/commands/flip_automatico.py:38](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:38) · [app/ponto/management/commands/flip_automatico.py:52](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:52) · [app/ponto/management/commands/flip_automatico.py:69](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:69) · [app/ponto/management/commands/flip_automatico.py:79](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:79) · [app/ponto/services/flip_auto.py:71](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:71)
- **O que sai.** `total_AUTO` conta PKs distintos de batida, incluindo os membros dos lotes. `itens_AUTO` conta os itens julgados AUTO. A sonda observa as perguntas da consulta real da fonte 2, antes da busca da vizinha, e publica também os PKs das vizinhas que a função devolveu. Agrupa `recusa_motivo` pelo valor exato e publica só o código do catálogo, um PK representativo e a contagem. O texto armazenado pode conter nome. [app/ponto/management/commands/flip_automatico.py:38](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:38) · [app/ponto/services/flip_auto.py:128](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:128) · [app/chamados/catalogo/recusa.py:96](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/chamados/catalogo/recusa.py:96) · [app/chamados/services/validacao.py:1016](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/chamados/services/validacao.py:1016)
- **Custo.** O caminho seco da árvore nova faz varredura da competência, consulta turnos e simula a grade até duas vezes por candidato. Esse caminho usa pareamento e cálculo do realizado dos turnos, sem executar o motor de folha. O tempo e a carga em produção são [nao verificado]. [app/ponto/services/flip_auto.py:31](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:31) · [app/ponto/services/flip_auto.py:282](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:282) · [app/ponto/services/flip_auto.py:300](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:300) · [app/ponto/services/simular_dia.py:5](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/simular_dia.py:5) · [app/escala/utils.py:1952](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/escala/utils.py:1952) · [app/ponto/turnos.py:795](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/turnos.py:795)

**Velho × novo.** Use o mesmo snapshot da sombra para os dois processos. Monte o `app/` de uma cópia já existente de `bf674e931` na primeira execução e o `app/` da nova na segunda. Compare os `batida_pks_AUTO` por empresa nos dois sentidos e confira `pergunta_pks_consulta_fonte2` para localizar diferenças na fonte 2. Use o contêiner direto abaixo. O `bin/sombra.sh --rodar` consulta a lavra em prod, grava arquivos e repõe a lavra na sombra antes de executar a sonda. A disponibilidade da cópia antiga, do snapshot e a compatibilidade da interface antiga são [nao verificado]. [bin/sombra.sh:136](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:136) · [bin/sombra.sh:157](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:157) · [bin/sombra.sh:182](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:182) · [bin/sombra.sh:483](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:483)

Passe o bloco Python via stdin, por exemplo com um heredoc. Use `SONDA_ARVORE` para o caminho absoluto do `app/` já preparado, com `logs/` e `media/` como pontos de montagem, e `SONDA_ENV` para o env-file existente. Para o par na sombra, use `SONDA_SETTINGS=config.settings.sombra`, `SONDA_HOST=sombra_db`, `SONDA_DB=sombra` e `SONDA_FLIP_ALVO=sombra`. Para uma leitura só da árvore nova em prod, os valores correspondentes são `config.settings.saas`, `saas_db`, `saas_hasner` e `prod`. [bin/sombra.sh:72](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:72) · [bin/sombra.sh:179](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:179) · [app/config/settings/sombra.py:47](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/settings/sombra.py:47) · [app/config/settings/saas.py:83](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/settings/saas.py:83)

`docker run --rm -i --read-only --log-driver=none --cpuset-cpus "${TESTE_CPUSET:-4-7}" --cpus 1 --network saas-hasner_default --env-file "$SONDA_ENV" -e DJANGO_SETTINGS_MODULE="$SONDA_SETTINGS" -e POSTGRES_HOST="$SONDA_HOST" -e POSTGRES_DB="$SONDA_DB" -e POSTGRES_PORT=5432 -e SONDA_FLIP_ALVO="$SONDA_FLIP_ALVO" -e 'PGOPTIONS=-c default_transaction_read_only=on' -e HTTP_PROXY=http://127.0.0.1:9 -e HTTPS_PROXY=http://127.0.0.1:9 --mount "type=bind,source=$SONDA_ARVORE,target=/app,readonly" --tmpfs /app/logs --tmpfs /app/media -w /app saas-hasner-core:latest python -B manage.py shell --command 'import sys; exec(compile(sys.stdin.read(), "<sonda-flip>", "exec"))'` [bin/sombra.sh:182](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:182) · [bin/recursos.sh:41](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/recursos.sh:41)

Se a cópia antiga estiver indisponível, a evidência histórica fica em **40=40 e 0/187 de paridade**, conforme o laudo fornecido, que remete a `logs/ESPINHA-BRIEFS/F8/brief.md:78` e `:110`. A árvore nova, sozinha, identifica os PKs candidatos **no snapshot lido**, com o relógio de decisão das 07:12. A igualdade por PK com a antiga, os dados presentes na hora real do cron e os flips efetivamente gravados são [nao verificado]. O `--apply` ainda verifica o usuário `sistema` e passa pelas guardas do escritor. [app/ponto/management/commands/flip_automatico.py:59](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:59) · [app/ponto/services/flip_batida.py:33](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_batida.py:33)

Conferi a sintaxe e o relatório em memória com o comando da cópia e ORM simulado. Totais, PKs, motivos e execução com PostgreSQL real são [nao verificado]. [app/ponto/management/commands/flip_automatico.py:21](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:21)

```python
import io
import json
import os
from collections import Counter, defaultdict
from datetime import datetime, timezone as datetime_timezone
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.core.management import call_command
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.recusa import traduzir_recusa
from chamados.models import PerguntaDisputa
from colaboradores.models import Colaborador
from ponto.models import Batida
from ponto.services import flip_auto


def sondar():
    empresas = (2, 3, 4)
    zona = ZoneInfo("America/Sao_Paulo")
    referencia = datetime(2026, 11, 30, 7, 12, tzinfo=zona)
    alvo = os.environ.get("SONDA_FLIP_ALVO", "sombra")
    banco = {"prod": "saas_hasner", "sombra": "sombra"}[alvo]
    if connection.settings_dict["NAME"] != banco:
        raise RuntimeError("Banco configurado diverge do alvo da sonda")
    if alvo == "sombra" and connection.settings_dict["HOST"] != "sombra_db":
        raise RuntimeError("O ensaio exige o servidor sombra_db")

    consultas_fonte2 = []
    candidatos_fonte2 = set()
    avaliacoes = []
    avaliar_real = flip_auto.avaliar_fila
    fonte2_real = flip_auto.fila_flip_recusas
    manager = PerguntaDisputa.objects
    filter_real = manager.filter

    def observar_consulta(*args, **kwargs):
        consulta = filter_real(*args, **kwargs)
        consultas_fonte2.append(consulta)
        return consulta

    def observar_fonte2(*args, **kwargs):
        with patch.object(manager, "filter", new=observar_consulta):
            candidatos = fonte2_real(*args, **kwargs)
        candidatos_fonte2.update(candidato[2] for candidato in candidatos)
        return candidatos

    def observar_avaliacao(*args, **kwargs):
        resultado = avaliar_real(*args, **kwargs)
        avaliacoes.append(resultado)
        return resultado

    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != (banco, "juliani"):
                raise RuntimeError("Banco ou schema efetivo inesperado")

        with (
            timezone.override(zona),
            patch.object(timezone, "now", return_value=referencia.astimezone(datetime_timezone.utc)),
            patch.object(flip_auto, "avaliar_fila", new=observar_avaliacao),
            patch.object(flip_auto, "fila_flip_recusas", new=observar_fonte2),
        ):
            call_command("flip_automatico", competencia=True, apply=False, stdout=io.StringIO())

        if len(avaliacoes) != 1 or not consultas_fonte2:
            raise RuntimeError("A sonda nao observou uma avaliacao e a consulta da fonte 2")

        # Projeção do lote que o comando monta em flip_automatico.py:38.
        itens, _ = avaliacoes[0]
        autos = set()
        itens_auto = Counter()
        for item in itens:
            if item["veredito"] == "auto":
                batida = item["batida"]
                itens_auto[batida.colaborador.empresa_id] += 1
                autos.update(pk for pk, _tipo in (item.get("flips") or [(batida.pk, item["para"])]))

        por_empresa = defaultdict(list)
        fonte2_por_empresa = defaultdict(list)
        for pk, empresa in Batida.objects.filter(
            pk__in=autos | candidatos_fonte2
        ).values_list("pk", "colaborador__empresa_id"):
            if pk in autos:
                por_empresa[empresa].append(pk)
            if pk in candidatos_fonte2:
                fonte2_por_empresa[empresa].append(pk)

        perguntas = {pergunta.pk: pergunta for consulta in consultas_fonte2 for pergunta in consulta}
        empresa_do_colab = dict(Colaborador.objects.filter(
            pk__in={p.colaborador_id for p in perguntas.values()}
        ).values_list("pk", "empresa_id"))
        perguntas_por_empresa = defaultdict(list)
        motivos_por_empresa = {empresa: defaultdict(list) for empresa in empresas}
        for pk, pergunta in sorted(perguntas.items()):
            empresa = empresa_do_colab[pergunta.colaborador_id]
            if empresa in motivos_por_empresa:
                perguntas_por_empresa[empresa].append(pk)
                motivos_por_empresa[empresa][pergunta.recusa_motivo].append(pk)

        relatorio = {}
        for empresa in empresas:
            motivos = [
                {
                    "codigo": traduzir_recusa(texto)[0] if texto else "VAZIO",
                    "pergunta_pk_representante": pks[0],
                    "total": len(pks),
                }
                for texto, pks in motivos_por_empresa[empresa].items()
            ]
            relatorio[empresa] = {
                "total_AUTO": len(por_empresa[empresa]),
                "itens_AUTO": itens_auto[empresa],
                "batida_pks_AUTO": sorted(por_empresa[empresa]),
                "batida_pks_fonte2": sorted(fonte2_por_empresa[empresa]),
                "pergunta_pks_consulta_fonte2": perguntas_por_empresa[empresa],
                "recusa_motivo_por_contagem": sorted(
                    motivos, key=lambda grupo: (grupo["codigo"], grupo["pergunta_pk_representante"])
                ),
            }

        transaction.set_rollback(True)

    print(json.dumps({
        "referencia": referencia.isoformat(),
        "schema": "juliani",
        "alvo": alvo,
        "empresas": relatorio,
    }, sort_keys=True))


sondar()
```

_9474 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
