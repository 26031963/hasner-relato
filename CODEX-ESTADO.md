# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 08:14** · publicado em **20/12/2026 08:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 08:14 · sessao d4422bb8b5dc · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code executar RED-CERTO, mutantes e inteira, seguido de opus APROVA-DIFF | onde: app/ponto/tests/test_intervalo_regressoes_f21.py:25

## Entrega f21

Construídos os sete reparos, os sete REDs e os três controles solicitados. A certificação ORM está [nao verificado].

### Decisões

| Decisão | Cura e retirada | Contraexemplo adicional |
|---|---|---|
| D1 — B1 | Déficit consumido antes da bifurcação da folga. Retirada a segunda conta pelo vão agregado. `app/ponto/calculador/regras.py:815` | Folga de 240 minutos, sem indenização, conferida por leitura do controle existente. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:316` |
| D2 — B2/B6 | Consumo das faixas de HE publicadas, inclusive zero e subconjuntos noturnos. Retirada a derivação diária dos períodos julgados. `app/ponto/calculador/alimentacao.py:720`, `regras.py:905`, `periodo.py:821,891` | Controle com HE240, repartida em 120/120, incluindo 30 minutos noturnos em cada faixa. `app/ponto/tests/test_intervalo_regressoes_f21.py:88` |
| D3 — B3 | Identidade escalar integral, motivo e luz consumidos pelo vigia, nota, reconhecimento de marcos inexistentes e relatório da frota. `app/ponto/services/lastro.py:64,86,111,275,452`, `app/relatorios/dia_da_frota.py:24` | Troca efetiva para pausa fixa após conferir as testemunhas divergentes. `app/ponto/tests/test_intervalo_regressoes_f21.py:199` |
| D4 — B4 | Guarda compartilhada da ata ordinária entregue no horizonte v6, consultando entrega e fato novo. Aplicada também no ramo sem adesão. `app/ponto/services/cartorio.py:1432,1529,1698` | Estoque aberto relavra e estabiliza na segunda passada. `app/ponto/tests/test_intervalo_regressoes_f21.py:243` |
| D5 — B5 | Publicação escalar condicionada à versão da regra do dia. Retirada a autorização pelo horizonte de emissão. `app/ponto/services/cartorio.py:1731` | Estoque com versão vigente e impressão igual, mas ata incompleta, conferido por leitura do selo f20. `app/ponto/tests/test_intervalo_regressoes_f20.py:357` |
| D6 — B7 | Exclusão do período bloqueado antes do consumo da decisão financeira anterior, conservando a pendência. `app/ponto/calculador/alimentacao.py:45,127,612`, `periodo.py:633` | Janela ativa sem bloqueio conserva T60 e HE60. `app/ponto/tests/test_intervalo_regressoes_f21.py:144` |
| D7 | Cura nos consumidores, preservando o escritor da HE por período. `app/ponto/motor_calculo_v2.py:2195,3891` | A10 sem autoridade cadastral conserva a convenção de HE zero. `app/ponto/calculador/alimentacao.py:59`, `app/ponto/tests/test_o280_bateria_da_lei.py:3970` |
| D8 | Composição medida em memória com identidades e ordem iguais ao registro. `app/core/tests/test_medida_turno_do_par.py:534,565,593,662` | Conferidas também as contagens de ocorrências e a classificação informativa. |

### Quem mais lê

- **D1/D2/D6:** fechamento, DIFF e lavratura do DiaPago. `app/ponto/services/fechamento.py:1517`, `app/ponto/management/commands/diff_calculador.py:466,482,578`, `app/ponto/services/dia_pago.py:361`. O relato do bloqueio permanece disponível ao espelho em `app/ponto/services/espelho.py:448`.
- **D3:** concordância da resposta, fábrica de perguntas e reconciliação pelo cartório. `app/chamados/juizes.py:1069,1560`, `app/chamados/services/disputa_emissao.py:833`, `app/ponto/services/cartorio.py:1933,1948`.
- **D4/D5:** processamento ordinário e julgamento unitário do cartório, pelo mesmo corpo. `app/ponto/management/commands/processar_cartorio.py:69`, `app/ponto/services/cartorio.py:1013,2485`.

### REDs e mutantes para o Code

Todos os seletores abaixo pertencem a `app/ponto/tests/test_intervalo_regressoes_f21.py`. Os resultados são os gabaritos das asserções, com execução [nao verificado].

| Caso | Linha | Gabarito | Mutante a aplicar |
|---|---:|---|---|
| B1 | 25 | T510, I60, HE100 450, HE noturna 420, N480 | Restaurar o déficit calculado pelo vão agregado no ramo FT. |
| B2 | 80 | P660, T750, I60, HE0, N0 | Ignorar a HE publicada em `do_dia` e, em mutação independente, restaurar a redistribuição diária em `reler`. | [nao verificado]
| B3 | 160 | Duas identidades, testemunhas 12:40/13:40, T480, perguntas divergentes vivas | Restaurar a exclusão por `hora=None`. Mutar também, separadamente, o leitor de inexistência, a nota e o rótulo da frota. |
| B4 | 232 | Fotografia entregue integralmente idêntica | Restaurar a guarda limitada às identidades especiais. |
| B5 | 254 | Versão 4, fato novo e nenhuma identidade escalar nova | Restaurar `emissao_no_horizonte(...) or toque` na publicação escalar. |
| B6 | 123 | P0, T60, I0, HE60, N0 | Restaurar o veto de HE pelo previsto zero nos leitores. |
| B7 | 130 | T0, I0, HE0, N0, pendência60 | Reintroduzir a decisão anterior ao bloqueio na alimentação ou na releitura. |

Mutantes dos controles:

- **D2, linha 88:** zerar indiscriminadamente a HE publicada. [nao verificado]
- **D4, linha 243:** aplicar a proteção de entrega também ao estoque aberto.
- **D6, linha 144:** excluir períodos com janela ativa independentemente do bloqueio publicado. [nao verificado]

### Validação local

- `py_compile` concluído para os sete arquivos alterados e para a catraca, com a gravação de bytecode interceptada.
- Medida em memória de `app/core/tests/test_medida_turno_do_par.py:522,534,565,593,662`:

```text
pareadores: 8
derivacoes_de_dia: 46
composicao: 97 itens
identidades e ordem: iguais ao registro
REGISTRO, CONTAGENS_REGISTRADAS e CLASSIFICAR: iguais
```

O arquivo da catraca foi preservado conforme D8. `app/core/tests/test_medida_turno_do_par.py:141`

### Limites pendentes

- Valor histórico efetivamente gravado de B5 [nao verificado].
- Lei que imponha HE0 ao cadastro vigente de B6 [nao verificado]. O selo exige os 60 minutos publicados pelo escritor. `app/ponto/tests/test_intervalo_regressoes_f21.py:123`
- Suíte ORM, motivo individual dos REDs, morte dos mutantes, DIFF 10/11/12 e preservações financeiras em execução [nao verificado]. [nao verificado]

A certificação cabe ao Code e ao opus verificador.

## 20/12 08:14 · sessao ba945ec42e6e · REABRIR-QUESTIONARIO-DESTRUTIVO · sonda · origem=Code

RESUMO: achado | proximo: registrar B2=0 e B3=45 sem inferir efeitos da reabertura | onde: mede.py:19-28

## 1. Identificação da execução

- Script informado: `mede.py`, hash `e24a21b937c44c42`, cpuset 4-7, banco `saas_hasner`, acesso de leitor. [nao verificado]
- O script declara transação `REPEATABLE READ, READ ONLY` e timeout de 20 segundos por instrução. `mede.py:6-8` (anexo).

Os números abaixo são transcritos da saída fornecida.

## 2. Leitura da saída

### `agora 2026-12-20 08:12:49.465399-03:00`

- **Mede:** horário local impresso antes da abertura da transação. `mede.py:5-6`.
- **Limite:** o instante impresso não é passado como parâmetro aos juízes. `mede.py:14,22,25`.

### `perguntas em disputa aberta 38665 disputas 521`

- **Mede:** 38.665 perguntas distribuídas em 521 disputas distintas com `fechada_em` nulo. `mede.py:10-18`.
- **Limite:** ficam fora as disputas fechadas e as disputas sem perguntas. Não há filtro por vitalidade, resposta ou validação nessa contagem. `mede.py:10-18`.

### `B2 ato diferente da coluna 0 colabs 0`

- **Mede:** zero perguntas com divergência no resultado booleano de `pergunta_respondida` entre leitura composta e coluna, envolvendo zero colaboradores distintos. `mede.py:14-19`.
- Respondida exige instante preenchido e texto não vazio após `strip()`. `app/chamados/juizes.py:1727-1729,1745-1754`.
- **Limite:** a comparação não verifica igualdade dos instantes, validação ou materialização. A leitura composta utiliza o texto da própria coluna e admite atos sintetizados a partir da projeção. Portanto, o zero também admite ausência de linhas reais correspondentes. `app/chamados/models.py:4988-4998,5038-5055,5156-5163`.

### `disputas com pendente viva e resposta 311`

- **Mede:** 311 disputas contendo simultaneamente pelo menos uma pergunta não respondida pela leitura composta e viva pelo juiz, e pelo menos uma pergunta respondida. `mede.py:14,21-23,27`.
- **Limite:** não conta quantas perguntas pendentes ou respondidas existem nessas disputas, nem exige validação ou materialização da irmã respondida. `mede.py:22-23`.

### `B3 validada sem materializacao com irma pendente viva 45 disputas 18 colabs 18`

- **Mede:** 45 perguntas respondidas e validadas pela leitura composta, com `materializada_em` nulo, em 18 disputas de 18 colaboradores distintos, contendo cada disputa pelo menos uma irmã pendente viva. `mede.py:21-28`.
- A condição `pergunta_sem_lastro_ou_viva(p)` já é satisfeita pela ausência de `materializada_em`. `app/chamados/juizes.py:1694-1698`.
- A vitalidade exigida pertence à irmã pendente. O juiz considera morta a própria pergunta validada. `mede.py:22-25` e `app/chamados/juizes.py:1599-1602`.
- **Limite:** ausência de carimbo não comprova ausência de fato materializado. A contagem também não examina quais atos uma reabertura produziria. `mede.py:25-28`.

### `FIM`

- **Mede:** chegada à impressão final, após a saída do bloco transacional, conforme a saída fornecida. `mede.py:6-29`.

## 3. Resultado da sonda

- **B2:** 0 perguntas, 0 colaboradores, pelo booleano medido. `mede.py:14-19`.
- **B3:** 45 perguntas, 18 disputas, 18 colaboradores, pelo predicado medido. `mede.py:21-28`.
- Efeito destrutivo efetivo de uma reabertura, perda de respostas ou alteração de validações: [nao verificado].

## 20/12 08:13 · sessao aed2f471d88e · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 10 | proximo: corrigir a troca do painel, a submissao do campo e a volta do recorte antes de liberar | onde: app/templates/colaboradores/partials/painel_situacional.html:161

## 1. Quem escreve, quem lê e qual definição vence

Há quatro telas hospedeiras e duas formas principais de abertura.

| Hospedeira | Abertura |
|---|---|
| Dashboard | `fetch` em `app/templates/core/dashboard2.html:13-26`. |
| Painel operacional | Modal em `app/templates/core/painel_operacional.html:139`. |
| Central de chamados | Mesmo modal em `app/templates/chamados/painel_gestao.html:17`. |
| Vínculos | Mesmo modal em `app/templates/colaboradores/vincular.html:27`. |

Os três últimos incluem `botao_painel_situacional.html`, que dispara o GET por HTMX ao abrir. Existe ainda a abertura direta do partial pelo redirecionamento após regularização. (`app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `app/colaboradores/views.py:3146`).

**Ordem de carregamento no dashboard:**

1. A definição antiga de `filtrarPainelAninhado` entra no cabeçalho. (`app/templates/base.html:89`, `app/templates/core/dashboard2.html:28-42`).
2. O `DOMContentLoaded` abre o painel. (`app/templates/core/dashboard2.html:44-49`).
3. O partial instala sua própria definição pelo `onerror` da imagem. Essa definição prevalece e possui debounce de 250 ms e cancelamento. (`app/templates/colaboradores/partials/painel_situacional.html:161-198,224`).

Nos modais, a definição funcional também nasce pelo `onerror` do partial. Nas renderizações posteriores, `__pfWired` impede nova instalação. (`app/templates/colaboradores/partials/painel_situacional.html:24-25,224`).

**O caminho da busca fica assim:**

- O campo `ps-q`, agora com `name="q"`, chama a porta JavaScript.
- A porta serializa o formulário e faz GET.
- A view lê `q`, aplica `strip()` e chama `filtrar_recorte`.
- O serviço restringe o universo operacional pelos PKs de `qs_colaborador`.
- As linhas retornam em HTML. O filtro local aplica empresa, plataforma e sinais, e o paginador determina sua visibilidade.

(`app/templates/colaboradores/partials/painel_situacional.html:42-74,123-141,161-198,257`, `app/colaboradores/views.py:2739,2758-2759`, `app/colaboradores/services/situacional.py:16-26`).

**FILA 1 — segunda porta JavaScript durante a inicialização.** Antes da execução do `onerror`, o dashboard ainda possui a implementação antiga, sem debounce nem proteção contra respostas superadas. O smoke espera a primeira linha ter `data-filtered` antes de digitar, deixando esse intervalo fora da prova. Ocorrência prática [nao verificado]. (`app/templates/core/dashboard2.html:28-42`, `app/templates/colaboradores/partials/painel_situacional.html:224`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:83-94`).

## 2. Digitação, concorrência e falhas

| Sequência | Resultado conferido |
|---|---|
| Digitação contínua, com intervalo inferior a 250 ms | O timer anterior é substituído. |
| Digitação nova enquanto a resposta anterior chega, antes do próximo GET | O texto mais recente é preservado. |
| Resposta anterior depois do início de outro GET | O número do pedido impede a substituição. |
| Foco e cursor no campo durante a resposta | São capturados na chegada e restaurados após a substituição. |
| Lote antigo depois da troca do painel | Sua sentinela pertence à árvore removida. |

(`app/templates/colaboradores/partials/painel_situacional.html:161-198,313`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:101-125,235-245`).

**BLOQUEIA 1 — resposta anterior apaga uma seleção mais recente.**

Contraexemplo:

1. Digitar `silva` com empresa A selecionada.
2. Após o GET sair, selecionar empresa B.
3. A resposta de A chega antes dos 250 ms do novo pedido.
4. A substituição restaura o select com A.
5. O timer seguinte lê A novamente e envia A ao servidor.

O texto da busca é preservado, mas os valores atuais dos selects não são. A mesma corrida ocorre com praça e período. O contador de pedidos somente avança quando o timer dispara. (`app/templates/colaboradores/partials/painel_situacional.html:163-190,238-257`).

**BLOQUEIA 2 — erro de busca deixa recorte incorreto ou destrói a interface.**

- Erro de rede: digitar `silva`, perder a conexão e permanecer com as linhas da busca anterior sob o texto novo. O `catch` vazio encerra a tentativa silenciosamente.
- HTTP 403 ou 500: o corpo do erro é convertido em texto e colocado no lugar do painel. Uma resposta sem `ps-q` elimina o campo e a possibilidade de repetir a busca pela mesma interface.

(`app/templates/colaboradores/partials/painel_situacional.html:178-198`, `app/colaboradores/views.py:2726-2728`).

**BLOQUEIA 3 — cancelamento do navegador não protege a preferência de praça.**

Contraexemplo: pedido com praça A aguarda processamento, o usuário seleciona B e o segundo pedido grava B. Se o primeiro ainda alcançar `set_pref` depois, poderá gravar A. A resposta antiga será descartada pelo navegador, mas a abertura seguinte sem praça explícita recuperará A.

A busca digitada passou a produzir GETs que transportam e potencialmente escrevem essa preferência. A ordem efetiva das requisições em produção [nao verificado]. (`app/templates/colaboradores/partials/painel_situacional.html:170-181`, `app/colaboradores/views.py:2733-2737`, `app/colaboradores/models.py:212-216`).

**FILA 2 — fechar e reabrir deixa pedidos e estado da abertura anterior.**

Fechar o modal apenas altera `display` e localStorage. Um timer pendente pode executar com o painel fechado ou encontrar a raiz de uma abertura subsequente. Reabrir dispara outro GET, que normalmente limpa a busca. Após uma volta contextual, pode restaurar novamente o termo antigo, pois `filtrosPainel` permanece capturado no JavaScript. O comportamento desejado de persistência ao fechar voluntariamente [nao verificado]. (`app/templates/colaboradores/partials/botao_painel_situacional.html:38-50`, `app/templates/colaboradores/partials/painel_situacional.html:163-165`, `app/templates/core/_posicao_volta.html:41,106-109`).

## 3. Filtros, cartões e paginador

Os filtros de empresa, plataforma e sinais são reaplicados às linhas novas. A escolha dos cartões permanece em `localStorage`, na chave `painel_situacional_cards_v1`. O `__pfWired` mantém uma instalação dos listeners. O limite de dois filtros pelo FIFO também permanece. (`app/templates/colaboradores/partials/painel_situacional.html:24-74,200-224`).

Os números dos cartões no caminho filtrado são calculados sobre o recorte do servidor antes dos filtros locais. Os cartões ativos são reaplicados após a troca. (`app/colaboradores/views.py:2835-2851`, `app/colaboradores/services/situacional.py:212-237`, `app/templates/colaboradores/partials/painel_situacional.html:58-73,224`).

**BLOQUEIA 4 — total do paginador antigo sobrevive à busca nova.**

Contraexemplo: abrir com 131 pessoas e digitar um termo que encontre 60. Enquanto chegam os lotes, o paginador pode anunciar que está carregando 131.

`__psTotalServidor` é atribuído dentro da instalação única. O HTML novo contém o total correto, mas sua atribuição fica atrás de `__pfWired`. A posição `__psPage` também permanece em memória, sendo apenas ajustada ao tamanho disponível. Este é o item 5 de x_10, agora com produtor direto no campo de busca. (`app/templates/colaboradores/partials/painel_situacional.html:24-25,71-75,94,134-150,224,257`).

**BLOQUEIA 5 — segundo escritor das linhas escapa do filtro e do paginador.**

Contraexemplo: após uma busca, uma linha visível inicia atualização por live-cell. Antes da resposta, o usuário seleciona um cartão que reprova a linha. Quando o GET termina, live-cell substitui a linha inteira por HTML novo, sem `data-filtered` e sem o `display:none` aplicado anteriormente. A linha reaparece indevidamente. [nao verificado]

O produtor está em cada linha, e a troca do painel chama `LiveCell.scan()`. A substituição feita por live-cell não passa pelo listener de lotes nem reaplica o filtro. (`app/templates/colaboradores/partials/_ps_linha.html:1-4`, `app/templates/colaboradores/partials/painel_situacional.html:112-121,334`, `app/static/js/live-cell.js:34-52,65-82`).

**FILA 3 — plataforma continua com dois significados.**

Um colaborador com device ativo `apk` e token mais recente `app` pertence ao recorte HTTP `plataforma=apk`, mas é apresentado como `app`. Além disso, o formulário da busca não transporta `plataforma` HTTP, portanto uma busca sobre um recorte recebido por essa URL elimina essa restrição. Os cartões locais continuam armazenados separadamente.

(`app/colaboradores/services/situacional.py:29-44,171-185`, `app/colaboradores/views.py:3196-3207`, `app/templates/colaboradores/partials/painel_situacional.html:55,170,238-259`). Produtor normal do parâmetro HTTP `plataforma` [nao verificado].

## 4. Mesmo conjunto, ordem e lotes

**Confere sob universo e dados estáveis, para o caminho da busca digitada.** Tela e lote usam o mesmo gate operacional, o mesmo `filtrar_recorte` e ordenação `nome, pk`. A tela entrega 30 linhas e o lote fatia de 100 em 100. A query string da busca segue para cada sentinela. (`app/colaboradores/views.py:2758-2759,2814-2836,2856-2858,2886-2892,2935-2963`, `app/templates/colaboradores/partials/_ps_lote.html:11-12`).

Os testes HTTP comparam os IDs concatenados e sua ordem, incluindo os offsets 30 e 130. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:80-106`).

**FILA 4 — continuidade entre lotes ainda depende de dados mutáveis.** A busca digitada fecha a parte da praça omitida, porque envia `praca_id` inclusive vazio. Permanecem a abertura inicial sem praça explícita e a paginação por offset.

Contraexemplo: após as primeiras 30 linhas, inserir uma pessoa que ordene antes delas. O lote de offset 30 poderá repetir a antiga trigésima pessoa. Uma exclusão naquela faixa produz o salto inverso. A passagem da meia-noite também pode alterar o gate operacional. (`app/templates/colaboradores/partials/painel_situacional.html:170-172`, `app/colaboradores/views.py:2886-2892,2922-2937,2954-2956`, `app/colaboradores/queries.py:62-65`).

**FILA 5 — total lavrado ainda determina a sentinela da abertura coberta.** Com placar lavrado de 30 pessoas e uma 31ª entrando posteriormente em operação, a abertura entrega 30 linhas e nenhuma sentinela. A busca digitada utiliza o caminho vivo, inclusive quando apagada, porque o formulário envia `periodo`. (`app/colaboradores/views.py:2802-2829,2856-2859`, `app/templates/colaboradores/partials/painel_situacional.html:170,240-243`).

**FILA 6 — contador de plataforma ainda é parcial na abertura coberta.** Com 131 colaboradores APP, o cartão pode mostrar 30, pois `by_plat` é produzido pelas primeiras 30 linhas. O caminho da busca digitada calcula os contadores sobre todas as linhas encontradas. (`app/colaboradores/views.py:2689-2696,2820-2836`, `app/colaboradores/services/situacional.py:225-228`).

## 5. Termos completos e incompletos

As duas portas executam o mesmo tratamento de `q`. A regra de admissibilidade usa as funções do próprio juiz de busca. (`app/colaboradores/views.py:2739,2925`, `app/colaboradores/services/situacional.py:18-26`).

| Termo | Resultado nas duas portas |
|---|---|
| Vazio ou somente espaços | Universo sem restrição de busca. |
| `a`, `da`, `de`, `!` | Universo sem restrição de busca. |
| `col204` | Somente PK 204, se pertencer ao universo operacional. |
| `9` | Busca pela matrícula contendo 9. |
| `da 9` | O dígito ativa a busca, mas a matrícula é comparada com o termo inteiro. Resultado vazio para matrículas numéricas. |
| `da 12` | Procura a palavra `12` no nome ou o termo inteiro na matrícula. |
| CPF mascarado incompleto | Busca pelos fragmentos como palavras do nome ou pelo termo inteiro na matrícula. |
| CPF com 11 dígitos | Igualdade pelo CPF cru ou mascarado. |

(`app/core/busca.py:48-76,129-149`, `app/colaboradores/models.py:302,319`, `app/colaboradores/services/situacional.py:24-26`).

O CPF incompleto, portanto, pode resultar em zero pessoas até o CPF completo ser digitado. Isso decorre da regra do juiz. O limite de 20 resultados do formatador `_colab` não se aplica ao painel. (`app/core/busca.py:133-156`).

**FILA 7 — permanece a conversão insegura dos IDs.** `praca_id=²` passa em `isdigit()` e falha em `int()`. A tela consegue gravar o valor antes da falha. Um GET posterior sem praça explícita volta a recuperá-lo. O select normal somente oferece identificadores válidos. (`app/colaboradores/views.py:2733-2744`, `app/colaboradores/services/situacional.py:20-23`, `app/templates/colaboradores/partials/painel_situacional.html:245-256`).

## 6. Volta e tecla Enter

Para a volta por formulário com `contexto_volta`, a cadeia transporta corretamente a **busca já aplicada pelo servidor**: [nao verificado]

- O partial publica `f_q` em `data-volta-filtros`.
- `_posicao_volta` copia esse recorte para `_filtros_painel_volta`.
- O destino de volta incorpora os filtros na URL.
- O dashboard os usa para abrir o painel. Nos modais, são anexados ao GET pelo `htmx:configRequest`.

(`app/templates/colaboradores/partials/painel_situacional.html:2`, `app/templates/core/_posicao_volta.html:67-77,98-109`, `app/core/respostas.py:97-114`, `app/templates/core/dashboard2.html:19-21`).

Durante uma resposta pendente, o campo pode conter `silva jose` e `data-volta-filtros` ainda conter `silva`. Uma ação nesse intervalo transportará o recorte das linhas anteriores. (`app/templates/colaboradores/partials/painel_situacional.html:181-190`, `app/templates/core/_posicao_volta.html:77`).

**BLOQUEIA 6 — Enter submete a busca à página hospedeira.**

O formulário possui `method="get"`, sem `action` e sem interceptação de submit. Com Enter no campo de busca, a submissão nativa leva `q` à URL da página inteira.

Em Vínculos e na Central de Chamados, esse parâmetro possui leitores próprios. O termo digitado para o situacional passa a filtrar a tela hospedeira. No dashboard, o mecanismo de abertura procura `_filtros_painel_volta`, deixando de receber o termo enviado como `q`.

(`app/templates/colaboradores/partials/painel_situacional.html:238-259`, `app/colaboradores/views.py:38-52`, `app/chamados/views.py:761-769`, `app/templates/core/dashboard2.html:19-20`).

**BLOQUEIA 7 — a volta por outras portas perde a busca recém-criada.**

Contraexemplo: buscar `silva`, abrir uma linha com disputa, clicar em **abrir chamado** no diagnóstico e depois usar Voltar. O link do diagnóstico monta o envelope a partir da página pai e dos filtros do calendário. Esses filtros não incluem a busca situacional, e o clique no link não passa pela captura de formulário de `_posicao_volta`.

(`app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-13`, `app/core/templatetags/nav_extras.py:60-87,90-107`, `app/colaboradores/services/calendario.py:956-967`, `app/templates/core/_posicao_volta.html:98-109`).

A regularização também possui caminho de volta próprio. Seu formulário não transporta `contexto_volta`, e o sucesso redireciona diretamente ao partial situacional, sem `q`. Nessa abertura direta, falta a casca que carrega HTMX, deixando indisponível o carregamento progressivo dos lotes. (`app/templates/colaboradores/partials/_form_regularizar.html:2-26`, `app/colaboradores/views.py:3146,2852`, `app/templates/base.html:19`, `app/templates/colaboradores/partials/painel_situacional.html:1,313`).

## 7. Pedidos e consultas

Para uma busca estabilizada, com `N` resultados e HTMX disponível:

| Pedidos | Quantidade |
|---|---:|
| Tela situacional | 1 |
| Disponibilidade | 1 |
| Pendências de disputa | 1 |
| Lotes | `ceil(max(N − 30, 0) / 100)` |

Exemplo com 131 resultados: **cinco pedidos**, sendo três pedidos de tela/abas e dois lotes. (`app/templates/colaboradores/partials/painel_situacional.html:163-198,313,326,330`, `app/colaboradores/views.py:2815,2914,2958-2963`).

Cada pausa superior a 250 ms pode produzir novo GET principal. O `onchange` do formulário também pode provocar outro pedido quando o campo perde o foco. (`app/templates/colaboradores/partials/painel_situacional.html:161-198,238,257`).

Quanto ao SQL:

- A subquery do juiz integra o queryset principal e não demanda uma consulta independente. (`app/colaboradores/services/situacional.py:24-25`).
- A montagem normal de um recorte não vazio possui uma leitura dos colaboradores, oito leituras auxiliares explícitas e quatro cargas de turno, podendo haver carga suplementar de vínculos. (`app/colaboradores/services/situacional.py:95-168`, `app/ponto/turnos.py:2406-2444`, `app/escala/alimentacao.py:150-161`).
- Isso representa 13 consultas explícitas da montagem no caso comum. Na tela, acrescentam-se preferência, empresas e praças. No lote sem plataforma HTTP, acrescenta-se `count()`. (`app/colaboradores/views.py:2733-2737,2846,2880,2954-2956`, `app/colaboradores/queries.py:78-94`).
- O total SQL efetivamente executado por requisição, incluindo autorização, middleware e demais chamadas, permanece [nao verificado].

**FILA 8 — busca repete trabalho de abas sem relação com o termo.**

Mesmo uma matrícula que retorna uma única pessoa causa novas consultas de disponibilidade e pendências de disputa. Ambas são recarregadas por `hx-trigger="load"`, ainda que suas abas estejam ocultas e nenhuma receba `q`. (`app/templates/colaboradores/partials/painel_situacional.html:324-330`, `app/colaboradores/views.py:2980-3025,3154-3159`).

Na abertura inicial sem busca, a pr3 não acrescenta GET nem consulta obrigatória do juiz. Ao limpar uma busca, o `periodo` explícito mantém a tela no caminho de montagem viva. (`app/colaboradores/services/situacional.py:24`, `app/colaboradores/views.py:2802-2808`, `app/templates/colaboradores/partials/painel_situacional.html:170,240-243`).

## 8. RED, mutantes e mordida

O dado fornecido registra controle com 86 testes verdes, RED com 11 falhas, todos os cinco mutantes mortos e volta com 20.982 testes verdes e Ruff zero. (`x_4_placar.txt:1-7`, `x_5_volta.txt:1`). [nao verificado]

| Execução | Conferência |
|---|---|
| RED | As falhas de busca visível, corrida e termos curtos são compatíveis com a base anterior. (`x_4_placar.txt:2`). |
| M1 | As falhas são compatíveis com retirar `name="q"`, perdendo os recortes e a restauração do foco. (`x_4_placar.txt:3`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:218-224`). |
| M2 | As falhas são compatíveis com restaurar a comparação literal por `data-nome`. (`x_4_placar.txt:4`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:218-219`). |
| M3 | As duas falhas de corrida são compatíveis com deixar de preservar a segunda digitação. (`x_4_placar.txt:5`, `app/core/tests/test_smoke_clique_painel_situacional_busca.py:109-112,235-236`). |
| M4 | As três falhas são compatíveis com voltar a filtrar `da`, `a` e `de`. (`x_4_placar.txt:6`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:119-124`). |
| M5 | O placar mostra falhas dos smokes, sem registrar falha do contrato de juízes indicada pelo construtor. (`x_4_placar.txt:7`, `app/core/tests/test_contract_juiz_tela.py:34-38`). |

Os diffs individuais dos mutantes e as asserções que efetivamente falharam [nao verificado]. A morte de M5 pelo motivo declarado para D5 permanece [nao verificado].

**FILA 9 — selos ainda permitem regressões concretas.**

- Remover o cancelamento ou a comparação entre números de pedidos pode sobreviver à corrida existente. O teste libera a primeira resposta e exige sua entrega antes da segunda. (`app/core/tests/test_smoke_clique_painel_situacional_busca.py:101-119`).
- Um lote que erre exclusivamente na busca de CPF passa pelo teste HTTP de CPF. O caso possui uma pessoa e não solicita lote. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:89-97,108-111`).
- O total do paginador é verificado no texto do HTML, permitindo que seu valor em `window` permaneça errado. (`app/colaboradores/tests/test_lote_situacional_mesm

[truncado em 20000 de 23790 caracteres]

## 20/12 08:06 · sessao 89f2a7549492 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: rodar sonda | onde: app/escala/services/cadastro_realidade.py:287, app/colaboradores/services/ficha.py:159

## 1. Sonda — O261-E-F5C (3) e (5b)

Os dois achados estruturais permanecem. O alcance em produção está [nao verificado]. `cadastro_realidade.py:287,1040`, `ficha.py:159-160`, `chamados/juizes.py:1894-1910`.

A janela do item 3 foi escolhida em 90 dias, conforme o molde. O item 5b percorre todos os chamados vivos. Script entregue sem execução [nao verificado].

```python
# SOMBRA — transacoes somente leitura
import datetime as dt
import builtins
import sys
from collections import defaultdict
from functools import lru_cache
from itertools import groupby
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from escala.models import CelulaDia
from escala.services import cadastro_realidade as cr
from colaboradores.models import Colaborador
from colaboradores.services.ficha import ficha_do_colab
from chamados.models import ChamadoColaborador
from chamados.services.painel import qs_vivos
from chamados.services import verbos
from chamados.juizes import dia_do_fato, fio_pelos_verbos
from ponto.services.fechamento import competencia_do_fato
from folha.export import competencia_entregue

exportada = lru_cache(maxsize=None)(competencia_entregue)

def somar(g, col, dia, tipo='total'):
    mes, ano = competencia_do_fato(col, dia)
    par = (col.pk, dia, bool(exportada(col.empresa_id, mes, ano)))
    g[ano, mes, 'total'].add(par)
    if tipo != 'total':
        g[ano, mes, tipo].add(par)

def numeros(pares):
    return len({p[0] for p in pares}), len({p[1] for p in pares}), len(pares)

def mostrar(g):
    if not g:
        print('divergencias', 0)
    for chave, pares in sorted(g.items()):
        print(chave, 'colabs/dias/pares', numeros(pares),
              'exportada', numeros({p for p in pares if p[2]}))

# 3 — cadastro_realidade.py:270-327,1040
# Injeta o relogio somente no import local da funcao real.
def jornada_em(dia):
    class DataJulgada(dt.date):
        @classmethod
        def today(cls):
            return dia

    original = builtins.__import__

    def importar(nome, globals=None, locals=None, fromlist=(), level=0):
        if nome == 'datetime' and globals is cr.__dict__:
            return SimpleNamespace(date=DataJulgada)
        return original(nome, globals, locals, fromlist, level)

    with patch.object(builtins, '__import__', importar):
        return cr._jornada_que_mente()

def item3():
    g = defaultdict(set)
    civil = dt.date.today()
    hoje = timezone.localdate()
    base = jornada_em(civil)
    qs = (CelulaDia.objects.filter(
        trabalha=True, data__range=(hoje-dt.timedelta(days=89), hoje))
        .order_by('data', 'colaborador_id')
        .values_list('data', 'colaborador_id'))

    for dia, linhas in groupby(qs.iterator(chunk_size=2000),
                               key=lambda p: p[0]):
        ids = {p[1] for p in linhas}
        if dia == civil:
            continue
        julgado = jornada_em(dia)
        mudou = {cid for cid in ids if base.get(cid) != julgado.get(cid)}
        for col in (Colaborador.objects.filter(pk__in=mudou)
                    .select_related('empresa').iterator(chunk_size=500)):
            presenca = (col.pk in base) != (col.pk in julgado)
            somar(g, col, dia, 'presenca' if presenca else 'detalhe')
    mostrar(g)

# 5b — ficha.py:154-163,246; chamados/juizes.py:1894-1910
def item5b():
    g, sem_dia = defaultdict(set), []
    examinados = residuais = 0
    original = verbos.particionar_verbos
    partes = []

    def capturar(*args, **kwargs):
        p = original(*args, **kwargs)
        if sys._getframe(1).f_code is ficha_do_colab.__code__:
            partes.append(p['mapa'])
        return p

    cols = Colaborador.objects.filter(
        pk__in=qs_vivos().order_by().values('colaborador_id')
    ).select_related('empresa').order_by('pk')

    for col in cols.iterator(chunk_size=500):
        partes.clear()
        with patch.object(verbos, 'particionar_verbos', capturar):
            f = ficha_do_colab(col, com_contato=False,
                               com_horas=False, com_proposta=False)
        mapa, = partes
        diferentes = set()
        for i in f['pendencias']['chamados']:
            examinados += 1
            a = {'colaborador': 'colab', 'admin': 'admin'}.get(i['dono'])
            fio = fio_pelos_verbos({i['ref']: mapa.get(i['ref'])})
            b = {'colab': 'colab', 'admin': 'admin'}.get(fio)
            residuais += int(a is None and b is None)
            if a != b:
                diferentes.add(i['ref'])

        for ch in (ChamadoColaborador.objects.filter(pk__in=diferentes)
                   .iterator(chunk_size=500)):
            dia = dia_do_fato(ch, fortes=True)
            if dia is None:
                sem_dia.append(col.pk)
            else:
                somar(g, col, dia)

    mostrar(g)
    print('examinados', examinados, 'residuais', residuais)
    print('sem_dia', len(sem_dia), 'colabs', len(set(sem_dia)))

def bloco(nome, fn):
    try:
        with transaction.atomic():
            with connection.cursor() as c:
                c.execute("SET TRANSACTION ISOLATION LEVEL "
                          "REPEATABLE READ, READ ONLY")
                c.execute("SET LOCAL statement_timeout = '30s'")
            exportada.cache_clear()
            fn()
        print(nome, 'completa 1')
    except Exception as e:
        tb = e.__traceback__
        while tb.tb_next:
            tb = tb.tb_next
        print(nome, type(e).__name__,
              tb.tb_frame.f_code.co_filename, tb.tb_lineno)

bloco('3', item3)
bloco('5b', item5b)
print('FIM')
```

A competência é a do fato, pela autoridade de `app/ponto/services/fechamento.py:1991`. A exportação é consultada pelo K6, `app/folha/export.py:668-705`.

## 2. O que a conta não vê

- C2 é uma assinatura agregada. Os dias contados são datas de julgamento simuladas. `app/escala/services/cadastro_realidade.py:317-327`.
- A lista datada dependente da lavra fica [nao medido]. `dias_na_lista` exclui C2 por ausência de data. `app/escala/services/cadastro_realidade.py:1365-1387`.
- No 5b, a equivalência dos estados residuais da ficha com o fio `chamado` fica [nao verificado]. `ficha.py:159-160`, `chamados/juizes.py:1900-1910`.
- Divergências sem dia forte ficam sem competência. `app/chamados/juizes.py:90-100`.
- Valor financeiro, consultas históricas efetivas e evidência em arquivos de produção [nao medido].

## 3. Corte proposto

| Medida | Destino |
|---|---|
| ≥ 1 divergência C2 de presença ou detalhe | Obra temporal |
| ≥ 1 divergência de dono acionável no 5b | Obra de autoridade única |
| 0 divergências, bloco completo | Aviso estrutural registrado |
| C2 confirmado com relógio correto | Cadastro, lista do admin |
| ≥ 1 divergência em exportada | Aviso prioritário ao DP. Lista ao DP mediante efeito confirmado. |

Os limiares são propostos [nao verificado], fundamentados em L-002 e L-099. `app/docs/LEIS.md:60,124`.

**Arquivos da cura:**

- **3:** `app/escala/services/cadastro_realidade.py:270,287,1040` — receber e propagar a data de julgamento.
- **5b:** `app/colaboradores/services/ficha.py:159-160` — ler a autoridade de `app/chamados/juizes.py:1894-1910`.
- Teste de regressão para cada item, arquivo exato [nao verificado]. [nao verificado]

**Resultado de produção:** colaboradores, dias, competências exportadas e divergências [nao verificado].

## 20/12 08:06 · sessao 21714ce9a2b4 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda na sombra e colher casos reais | onde: app/ponto/services/fechamento.py:2019-2031,2069-2081

## 1. Sonda PREVISTO-FILA-DO-OPUS

**Impacto em produção [nao medido].** Os dois mensais mencionados no aval pertencem ao defeito já tratado pelos invalidadores. O saldo dos itens (1) e (2) permanece condicionado a caso real medido. `app/docs/CORTES.md:803`

O script consulta os juízes reais de competência, entrega, guarda, tranca e prontidão. As coincidências temporais do item (1) são candidatas à investigação de concorrência. `app/ponto/services/fechamento.py:1835,1932,1962,2025-2031`, `app/folha/export.py:668,1201,1271-1277`

```python
# SOMBRA — leitura de fechamento_lido e prontidao.
import datetime as dt
import traceback
from copy import copy
from collections import defaultdict
from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from core.models import LogAuditoria
from colaboradores.models import HistoricoVinculo
from ponto.models import FechamentoMensal, PeriodoFechado
from ponto.services.fechamento import (
    empresas_com_competencia_guardada, competencias_do_fato,
    periodo_trancado, fechamento_lido,
)
from folha.models import ExportacaoDominio
from folha.export import (
    competencia_entregue, janela_competencia,
    grade_do_fechamento, prontidao,
)

def dia(t):
    return timezone.localtime(t).date()

def sondar(bloco):
    conta = defaultdict(set)
    cache = {}
    qs = FechamentoMensal.objects.select_related(
        'colaborador__empresa').order_by()
    if bloco in (1, 3):
        qs = qs.filter(Q(previsto_em__isnull=False) |
                       Q(derivado_em__isnull=False))

    for f in qs.iterator(chunk_size=200):
        c = f.colaborador
        m, a, e = f.mes, f.ano, c.empresa_id
        if not e:
            continue
        k = (e, m, a)
        if k not in cache:
            cache[k] = (
                competencia_entregue(e, m, a, registro=True),
                bool(empresas_com_competencia_guardada(
                    m, a, empresa_id=e)),
                bool(periodo_trancado(e, m, a)),
                ExportacaoDominio.objects.filter(
                    empresa_id=e, mes=m, ano=a
                ).order_by('gerado_em', 'pk').values_list(
                    'gerado_em', flat=True).first(),
            )
        txt, guarda, tranca, primeira = cache[k]

        def marcar(rotulo, dias=None):
            if dias is None:
                ini, fim = janela_competencia(c.empresa, m, a)
                if (m, a) not in competencias_do_fato(c, ini, fim):
                    raise ValueError('janela')
                dias = (ini + dt.timedelta(days=i)
                        for i in range((fim-ini).days + 1))
            chave = (rotulo, a, m, int(bool(txt)),
                     int(guarda), int(tranca))
            conta[chave].update((c.pk, d) for d in dias)

        # (1) Coincidencias de atos registrados.
        # fechamento.py:2019-2031; export.py:599-618
        if bloco == 1:
            edicoes = {
                dia(t) for t in LogAuditoria.objects.filter(
                    Q(modelo='FechamentoMensal', objeto_id=f.pk) |
                    Q(modelo='Colaborador', objeto_id=c.pk),
                    acao='editar'
                ).values_list('criado_em', flat=True)
                .iterator(chunk_size=500)
            }
            if primeira and dia(primeira) in edicoes:
                marcar('1_edicao_primeiro_TXT', [dia(primeira)])
            transferencias = {
                dia(t) for t in HistoricoVinculo.objects.filter(
                    colaborador_id=c.pk, motivo='transferencia'
                ).values_list('criado_em', flat=True)
                .iterator(chunk_size=500)
            }
            if edicoes & transferencias:
                marcar('1_edicao_transferencia',
                       edicoes & transferencias)

        # (2) Atos posteriores ao TXT vigente.
        # fechamento.py:1633-1687,1803-1823; views.py:1479,1571
        elif bloco == 2 and txt:
            if f.aprovado_em and f.aprovado_em > txt.gerado_em:
                marcar('2_aprovacao_candidata')
            if LogAuditoria.objects.filter(
                modelo='FechamentoMensal', objeto_id=f.pk,
                acao='reabrir_fech_colab',
                criado_em__gt=txt.gerado_em
            ).exists():
                marcar('2_reabertura_colab')
            periodos = PeriodoFechado.objects.filter(
                empresa_id=e, mes=m, ano=a
            ).values_list('pk', flat=True)
            if LogAuditoria.objects.filter(
                modelo='PeriodoFechado', objeto_id__in=periodos,
                acao='editar', criado_em__gt=txt.gerado_em,
                valor_antes__status='fechado',
                valor_depois__status='aberto'
            ).exists():
                marcar('2_reabertura_periodo_alcance')

        # (3) Competencias com historia de guarda (LEIS.md:161).
        # export.py:1221-1277
        elif (bloco == 3 and (m, a) in ((9, 2026), (10, 2026))
              and primeira and not guarda):
            vivo = fechamento_lido(c, m, a)
            if vivo is None:
                marcar('3_sem_leitura')
                continue
            campos = ('minutos_previstos', 'dias_previstos')
            previsto = f.previsto_em and any(
                getattr(f, x) != getattr(vivo, x) for x in campos)
            derivado = f.derivado_em and any(
                getattr(f, x) != getattr(vivo, x)
                for x in campos + ('minutos_realizados',
                                    'minutos_abonados'))
            livre = copy(f)
            livre.previsto_em = None
            pront = f.previsto_em and prontidao(f) != prontidao(livre)
            if previsto or derivado or pront:
                dias = [d['data'] for d in
                        grade_do_fechamento(f)['dias']]
                if previsto:
                    marcar('3_previsto_diverge', dias)
                if derivado:
                    marcar('3_derivado_diverge', dias)
                if pront:
                    marcar('3_prontidao_diverge', dias)

    for chave, pares in sorted(conta.items()):
        print(chave, 'colabs', len({c for c, d in pares}),
              'dias', len({d for c, d in pares}),
              'colab_dias', len(pares))
    print('bloco', bloco, 'baldes', len(conta), 'completa 1')

for bloco in (1, 2, 3):
    try:
        with transaction.atomic():
            with connection.cursor() as cur:
                cur.execute('SET TRANSACTION READ ONLY')
                cur.execute("SET LOCAL statement_timeout = '30s'")
            sondar(bloco)
    except Exception as exc:
        t = traceback.extract_tb(exc.__traceback__)[-1]
        print('bloco', bloco, type(exc).__name__,
              t.filename, t.lineno)
print('FIM')
```

A chave da saída contém rótulo, ano, mês, exportada, guardada e trancada, respectivamente. O item (1) conta dias dos atos registrados. Os itens (2) e (3) contam dias da janela ou grade alcançada. A execução do script permanece [nao verificado].

## 2. O que a conta não vê

- Ordem efetiva das transações concorrentes, empresa anterior e sobreposição dos commits. [nao medido] [nao verificado]
- Aprovação automática durante a exportação, indistinguível pelo carimbo isolado. `app/ponto/services/fechamento.py:1633-1643`
- Colaboradores efetivamente aprovados no instante da reabertura coletiva. [nao medido]
- Dia exato da divergência mensal e prova de que ela nasceu na saída da guarda. [nao medido]
- DIFF histórico, conteúdo dos TXT, reversões e arquivos de `/app/media` e `/app/logs`. [nao medido]

## 3. Corte

| Resultado confirmado | Destino |
|---|---|
| Zero casos reais | Manter registrado, sem construtor. `app/docs/CORTES.md:803` |
| 1–9 colaboradores, nenhuma exportada errada | Aviso ou lista ao DP. `app/docs/CORTES.md:744,799-800` |
| Erro comprovadamente cadastral | Cadastro. Limite numérico específico [nao verificado]. |
| ≥10 colaboradores ou alguma exportada errada | Submeter à entrada de obra com impacto medido. `app/docs/CORTES.md:744,803` |

**Arquivos prováveis da cura:**

| Item | Arquivos |
|---|---|
| (1) Concorrência | `app/ponto/services/fechamento.py:2019-2081`, `app/folha/export.py:599-618`, `app/colaboradores/views.py:1491-1517` e teste. |
| (2) Atos em guardada | `app/ponto/services/fechamento.py:1633-1687,1803-1823`, `app/ponto/views.py:1459-1573` e teste. |
| (3) Saída da guarda | `app/ponto/services/fechamento.py:37-44,2027-2031`, `app/folha/export.py:1221-1277`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:158-173`. |

A decisão de construir permanece pendente da medição. `app/docs/CORTES.md:803`

## 20/12 08:05 · sessao 490ecca25363 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda HJ-068 | onde: app/chamados/services/fio.py:448-470

## 1. Sonda HJ-068

Os três itens têm evidência no código. A quantidade de colaboradores atingidos em produção permanece [nao verificado]. `app/chamados/services/fio.py:448-470`, `app/chamados/views.py:929-932,983`, `app/templates/chamados/partials/modal_fio.html:69-76`

A sonda utiliza o juiz da fila, a partição por verbo, o dia do fato e a autoridade da exportação vigente. `app/chamados/services/painel.py:158-190`, `app/chamados/services/verbos.py:30-62`, `app/chamados/juizes.py:177-237`, `app/folha/export.py:668-707`

```python
# SOMBRA — HJ-068, itens 2.1, 2.2 e 2.3
from collections import defaultdict
from functools import lru_cache
import traceback

try:
    from django.utils import timezone
    from django.db import connection, transaction
    from colaboradores.models import Colaborador
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import ENCERRADOS
    from chamados.services.fio import montar_chamados_fio
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.verbos import particionar_verbos
    from chamados.juizes import dias_do_fato
    from ponto.janelas import janela_atual
    from folha.export import competencia_entregue

    exportada = lru_cache(None)(competencia_entregue)
    dados = defaultdict(set)
    agora = timezone.now()
    tags = ('2.1', '2.2', '2.3_lista', '2.3_acionaveis',
            '2.3_parcial', 'divergencia_juizes')

    with transaction.atomic():
        with connection.cursor() as c:
            c.execute("SET TRANSACTION READ ONLY")
            c.execute("SET LOCAL statement_timeout = '30s'")

        universo = ChamadoColaborador.objects.order_by()
        cols = Colaborador.objects.filter(
            pk__in=universo.values('colaborador_id')
        ).select_related('empresa').order_by('pk')

        for col in cols.iterator(chunk_size=100):
            base = universo.filter(colaborador=col)
            fio = montar_chamados_fio(col, so_janela=False)
            ids = {ch.pk for ch in fio}
            fila = set(qs_na_fila(_base=base, agora=agora)
                       .values_list('pk', flat=True).iterator(chunk_size=500))
            mapa = particionar_verbos(qs_vivos(_base=base), agora=agora)['mapa']
            verbos = {pk for pk, v in mapa.items()
                      if v in ('validar', 'cobrar', 'decidir')}
            casos = {
                '2.1': ids - fila,
                '2.2': {ch.pk for ch in fio if ch.status_local in ENCERRADOS},
                '2.3_lista': ids ^ fila if len(ids) != len(fila) else set(),
                '2.3_acionaveis': fila - ids,
                '2.3_parcial': fila,
                'divergencia_juizes': fila ^ verbos,
            }
            afetados = set().union(*casos.values())
            dias = dias_do_fato(base.filter(pk__in=afetados)
                               .iterator(chunk_size=500))

            for item, pks in casos.items():
                for pk in pks:
                    dia = dias.get(pk)
                    comp, exp = 'sem_dia', '[nao medido]'
                    if dia:
                        _, fim = janela_atual(dia, col.empresa)
                        comp = fim.strftime('%Y-%m')
                        exp = int(exportada(col.empresa_id, fim.month, fim.year))
                    dados[item, comp, exp].add((col.pk, pk, dia))

    for item in tags:
        total = set()
        for (tag, comp, exp), linhas in sorted(
                dados.items(), key=lambda x: str(x[0])):
            if tag != item:
                continue
            total.update(linhas)
            print(item, comp, 'exportada', exp,
                  'chamados', len(linhas),
                  'colabs', len({c for c, _, d in linhas}),
                  'dias', len({d for c, _, d in linhas if d}),
                  'colab_dia', len({(c, d) for c, _, d in linhas if d}))
        print(item, 'colabs_total', len({c for c, _, d in total}),
              'colab_dia_total', len({(c, d) for c, _, d in total if d}))
    print('HJ-068 completa 1')

except Exception as e:
    t = traceback.extract_tb(e.__traceback__)[-1]
    print('HJ-068', type(e).__name__, t.filename, t.lineno)
```

A composição dispensa `com_explicacao=True`, pois esse parâmetro acrescenta explicações aos cartões e preserva o universo de IDs. `app/chamados/services/fio.py:448-470,543-567,675-680`

`2.3_parcial` mede a exposição potencial à ausência do contador após renderização parcial. `app/chamados/services/fio.py:724-753`, `app/templates/chamados/partials/modal_fio.html:15-20`

## 2. O que a conta não vê

- Aberturas reais do modal e atos omitidos pelo administrador. [nao medido]
- Evidências em mídia e logs. [nao medido]
- Prejuízo financeiro ou necessidade efetiva de ajuste pelo DP. [nao verificado]
- Competência dos chamados sem dia do fato. `app/chamados/juizes.py:237`
- Empresa histórica de eventuais colaboradores transferidos. [nao verificado]

## 3. Corte proposto

| Saída | Número |
|---|---|
| Obra | ≥1 colaborador atingido por 2.1, 2.2 ou 2.3. Fila 2, somente tela. `app/docs/BACKLOG.md:3451` |
| Aviso | ≥1 chamado afetado sem dia do fato ou em competência exportada. Corte proposto [nao verificado]. |
| Cadastro | ≥1 causa cadastral comprovada. [nao verificado] |
| Lista ao DP | ≥1 caso com necessidade comprovada de ato ou ajuste. [nao verificado] |

**Cura estimada em três arquivos**, derivando lista e contador da mesma autoridade, conforme L-002. `app/docs/LEIS.md:60`

- `app/chamados/services/fio.py:448`
- `app/chamados/views.py:929`
- `app/templates/chamados/partials/modal_fio.html:69`

**Sonda entregue, execução em produção pendente.** [nao verificado]

## 20/12 08:04 · sessao 375005404aee · BUG-ORFAO-COM-PAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 10 | proximo: corrigir a perda da evidência na agregação e serializar a retratação com a entrega da competência | onde: app/chamados/reconciliador.py:1880

## Achados bloqueantes

### B1 — BLOQUEIA. A agregação pode apagar a evidência necessária à retratação concorrente

A or7 espera a trava da emissão, mas a evidência utilizada para retratar pertence ao contexto agregado da disputa. Outra emissão pode substituí-la antes dessa leitura. `app/chamados/services/disputa_emissao.py:609`, `app/chamados/reconciliador.py:1880`.

Contraexemplo concreto:

1. Uma disputa aberta originalmente por `gps_mock` agrega duas perguntas `orfao_14h`, relativas a entradas abertas A e B, em dias diferentes. O contexto contém os dois PKs. `app/chamados/services/disputa_emissao.py:595-620`, `:814`.
2. Uma requisição concorrente detecta A e B, grava outra batida e fica suspensa antes da emissão. `app/api/views.py:440`, `:659`, `:758`.
3. A saída que fecha A é gravada e commitada. Seu callback ainda aguarda execução. `app/ponto/registro_batida.py:223`, `app/chamados/reconciliador.py:1973`.
4. A primeira requisição adquire a trava, relê o histórico, elimina A da lista e agrega o contexto contendo somente B. `app/chamados/services/disputa_emissao.py:758-778`, `:609`.
5. O callback da saída adquire a trava e encontra somente B, que permanece aberta. A pergunta sobre A perde sua testemunha. O retorno antecipado impede a retratação. `app/chamados/reconciliador.py:1880-1894`.

Sem célula, sem chamado histórico correspondente e com pai de `gps_mock`, há caminho para A continuar viva. O C6 conserva a pergunta sem carimbo, a reemissão exige protesto da célula e o catálogo de premissas não contempla esse pai. `app/chamados/juizes.py:1677`, `app/chamados/reconciliador.py:1086-1091`, `app/chamados/catalogo/premissa.py:57-78`.

A mesma perda pode ocorrer sem concorrência entre conexões quando a batida e uma emissão posterior pertencem ao mesmo atomic externo.

**A cura da corrida exige preservar a associação entre pergunta e evidência até a retratação.** A espera pela trava, isoladamente, não preserva essa associação. `app/chamados/reconciliador.py:1880-1901`.

Ocorrência desse entrelaçamento na frota [nao verificado].

### B2 — BLOQUEIA. A retratação nova pode atravessar a entrega da competência

O callback adquire Colaborador. A cerca consulta K6, mas essa consulta não adquire Empresa. A exportação possui sua própria trava de Empresa. `app/chamados/reconciliador.py:1963`, `app/chamados/services/fio.py:1711-1737`, `app/folha/export.py:599-618`.

Contraexemplo concreto:

1. Uma pergunta velha está viva, sem resposta, com entrada já fechada. O callback seleciona a pergunta para retratação. `app/chamados/reconciliador.py:1898-1918`.
2. A cerca consulta K6 e encontra competência ainda aberta. `app/chamados/services/fio.py:1733`, `app/chamados/services/vigia_fio.py:853-862`.
3. Outra transação termina a exportação dessa competência. A porta do TXT grava `ExportacaoDominio` sob Empresa. `app/folha/views.py:157`, `:294-299`, `app/folha/models.py:174-189`.
4. A primeira transação grava a retratação e a decisão sem uma nova conferência de K6. `app/chamados/models.py:4341-4347`, `:5332-5336`.

O cenário admite exportação de outros colaboradores da mesma empresa, enquanto o colaborador da pergunta permanece retido. A entrada no TXT e o carimbo de aprovação são determinados separadamente. `app/folha/views.py:208-246`.

A cerca protege contra competência **já entregue no instante da consulta**. A nova escrita não está serializada com a entrega concorrente. Alteração efetiva de valor monetário [nao verificado].

---

## 1. Escritores, leitores e unidades

| Campo ou função | Escritores e leitores | Significado |
|---|---|---|
| `pks_entradas_abertas` | Autoridade histórica consumida pelo detector, emissão, repasse e retratação. `app/ponto/utils_turno_orfao.py:9-16`, `app/chamados/services/disputa_emissao.py:285-287`, `:758-760`, `app/chamados/reconciliador.py:1892` | Conjunto de PKs das entradas dos turnos abertos. |
| `entradas_pendentes` | Detector escreve, detector de anomalias incorpora, emissor filtra, agregador persiste. Repasse, retratador e `reconciliar_grade` leem. `app/ponto/utils_turno_orfao.py:34-42`, `app/chamados/detector_anomalias.py:50`, `app/chamados/services/disputa_emissao.py:282`, `:609`, `:761-778`, `app/chamados/reconciliador.py:1880`, `app/ponto/management/commands/reconciliar_grade.py:378` | PK, dia civil, HH:MM local, horas decimais arredondadas. |
| `entrada_sem_saida` | APIs produzem. Emissor filtra. Derivador da grade e retratador leem. `app/api/views.py:646-650`, `app/api/views_core.py:635-639`, `app/chamados/services/disputa_emissao.py:64-82`, `:763-764`, `app/chamados/reconciliador.py:1882` | PK e instante ISO da entrada, hora local da tentativa. |
| `saida_sem_entrada` | APIs e triagem escrevem. Emissão considera evidência remanescente. Retratador usa como veto. `app/api/views.py:630-632`, `:737-745`, `app/api/views_core.py:619-621`, `:726-734`, `app/ponto/services/triagem_batida.py:747-756`, `app/chamados/reconciliador.py:1877-1879` | Dia do turno da saída e hora da tentativa. |
| `orfao_14h.data` | Detector, fábrica, emissão e gerador das pendências escrevem. Texto da pergunta, derivador e reconciliador da grade leem. `app/chamados/detector_anomalias.py:47-52`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:298-308`, `:776`, `app/chamados/catalogo/query.py:59-65`, `app/ponto/management/commands/reconciliar_grade.py:377` | Dia do turno. |
| `hora_abertura` | Detector escreve e emissão recalcula. `app/chamados/detector_anomalias.py:40-52`, `app/chamados/services/disputa_emissao.py:777` | HH:MM local da entrada selecionada. |
| `tem_bloqueio` | Detector calcula por `tem_bloqueio_turno`. Detector de anomalias consome. `app/ponto/utils_turno_orfao.py:47-48`, `app/ponto/services/triagem_batida.py:17-31`, `app/chamados/detector_anomalias.py:33` | Booleano, intervalo de 14 até menos de 96 horas, após arredondamento. |
| `regularizacao_obrigatoria` | Ambas as APIs atribuem `False` e publicam o valor. `app/api/views.py:336-359`, `app/api/views_core.py:322-345` | Booleano de compatibilidade com o app. |
| `motivos_da_emissao` | Emissor escreve em memória. Duas APIs leem para JSON e aviso. `app/chamados/services/disputa_emissao.py:823`, `app/api/views.py:763-814`, `app/api/views_core.py:752-803` | Motivos sobreviventes do ato, deduplicados na ordem da detecção. |

O fuso configurado é `America/Sao_Paulo`, com `USE_TZ=True`. A duração é calculada em horas decimais e apresentada com uma casa decimal. `app/config/settings/base.py:94-96`, `app/ponto/utils_turno_orfao.py:31-42`.

Dia civil, dia do turno e instante da tentativa possuem significados distintos. `app/escala/servico_jornada.py:496-509`, `app/api/views.py:646-650`.

## 2. Mudança de estado e efeito nas telas

O laudo anterior relata 1.705 entradas exclusivas do pareador cru, 697 exclusivas da autoridade histórica e 43 perguntas em 26 pessoas. A lista individual e as respectivas idades estão [nao verificado].

Pelo predicado do código:

- `True → False` quando desaparece a última entrada na faixa de 14 a menos de 96 horas.
- `False → True` quando passa a existir entrada nessa faixa.
- Uma entrada de 100 horas pode mudar de pertencimento ao conjunto sem mudar o booleano.

`app/ponto/utils_turno_orfao.py:32-48`, `app/ponto/services/triagem_batida.py:25-31`.

No `/me/`, os dois campos devolvidos continuam sendo `regularizacao_obrigatoria=False` e `entradas_pendentes=[]`. O efeito visível da emissão ou retratação chega pelo questionário e pelo badge **Responder DP**. `app/api/views.py:336-366`, `app/api/views_core.py:322-352`, `app/chamados/services/pergunta_no_app.py:133-151`.

### F1 — FILA. A triagem web conserva a derivação paralela

Contraexemplo: entrada às 19h e marca das 07h registrada como E, reconhecida pela ata como saída. A autoridade histórica fecha o turno. O pareador cru pode conservar a entrada aberta, como demonstra a fixture do teste. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:129-145`.

A API deixa de detectar a órfã. A web continua utilizando o pareador alimentado pelos marcos do vínculo de hoje e pode abrir `entrada_bloqueada_turno_aberto`, inclusive avisando o DP. `app/ponto/services/triagem_batida.py:135-204`, `app/ponto/views.py:294-333`.

Nesse ramo, a entrada segue para gravação. O caminho preexistente de confirmação de turno aberto permanece. `app/ponto/views.py:330-338`.

A alteração do detector não introduz uma barreira de batida. As recusas preexistentes de situação cadastral continuam nas duas APIs. `app/api/views.py:408-440`, `app/api/views_core.py:392-424`.

## 3. Matriz do contexto da emissão

O = `orfao_14h`, L = `entradas_pendentes`, E = `entrada_sem_saida`, S = `saida_sem_entrada`.

A matriz descreve o envelope filtrado antes da agregação, conforme `app/chamados/services/disputa_emissao.py:748-793`.

| Contexto recebido | Entrada aberta | Entrada fechada |
|---|---|---|
| Só L, PK válido | Mantém O, L, data e hora | Retira O e seu contexto. `None` se único motivo |
| Só E, PK válido | Mantém O e E. Data sai do derivador, se disponível | Retira O e E |
| L e E, mesma entrada | Mantém ambas as evidências | Retira ambas e O |
| L e E, entradas distintas | Mantém as evidências abertas | Conserva a sobrevivente. Se o alvo anterior fechou, recalcula data/hora |
| L com vários PKs | Mantém os PKs abertos | Retira os fechados e substitui o alvo quando necessário |
| L e S | Mantém O enquanto L sobreviver | Conserva O pela presença de S, retirando o contexto de L |
| Só S | Mantém o motivo recebido | A releitura de entradas não se aplica |
| L vazia, sem E ou S | Retira O | Retira O |
| L vazia e E aberta | Mantém contexto recebido | Retira E e O quando E fecha |
| Item de L sem PK | Descarta o item | Descarta o item |
| E sem a chave `entrada_id`, formato legado | Preserva pela ausência do gatilho da releitura | Também preserva |
| E com `entrada_id` inexistente | Retira E | Retira E |
| Contexto da fábrica, somente `data` | Preserva | Preserva |
| Outro motivo junto | Mantém ambos enquanto O sobreviver | Mantém somente o outro quando O perde todas as evidências |

O fallback de data de E depende da batida-origem e da grade de trabalho. `app/chamados/services/disputa_emissao.py:64-87`, `:369-391`.

### F2 — FILA. A matriz conserva combinações inconsistentes

Contraexemplo: L vazia com `data=19/10`, `hora_abertura=19:00`, e E aberta de 21/10 às 20h. O ramo de recálculo não executa e o contexto antigo permanece. `app/chamados/services/disputa_emissao.py:765-782`.

As APIs evitam produzir simultaneamente L e E ou L e S mediante a condição de ausência prévia de `orfao_14h`. Produtor atual do envelope artificial acima [nao verificado]. `app/api/views.py:627-650`, `app/api/views_core.py:616-639`.

### F3 — FILA. Data, hora e evidência agregadas podem divergir

Contraexemplo: pendências de 19/10 às 19h e 21/10 às 20h. O gerador das pendências grava `data=21/10` preservando `hora_abertura=19:00`. `app/chamados/services/disputa_emissao.py:298-308`.

Além disso, o agregador preserva chaves omitidas pelo novo envelope. Uma evidência antiga de `saida_sem_entrada` pode continuar vetando a retratação de outra ocorrência daquele dia. `app/chamados/services/disputa_emissao.py:595-620`, `app/chamados/reconciliador.py:1877-1879`.

O `reconciliar_grade` reúne tanto o dia do turno do contexto quanto o dia civil dos itens da lista. Uma entrada civil de 22/10 pertencente ao turno de 21/10 reivindica dois dias. `app/ponto/management/commands/reconciliar_grade.py:375-379`.

A perda da associação necessária à retratação concorrente constitui o B1.

## 4. Trava e concorrência

A emissão abre atomic e toma a trava do Colaborador antes da releitura. A porta utiliza `SELECT FOR NO KEY UPDATE`. A ordem das demais entidades é Colaborador → Disputa → Chamado → Pergunta. `app/chamados/services/disputa_emissao.py:707-723`, `app/chamados/models.py:3239-3308`.

O INSERT da batida de chão pode ocorrer sem essa trava. O callback novo adquire a mesma linha depois do commit da batida. `app/ponto/registro_batida.py:222-229`, `app/chamados/reconciliador.py:1960-1973`.

Se a saída for gravada entre releitura e commit da emissão, a pergunta ainda pode nascer. Depois, o callback espera o emissor e tenta retratá-la. Esse entrelaçamento é exercitado com conexões distintas e inspeção de `pg_blocking_pids`. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:448-516`.

### F7 — FILA. O aviso da pergunta transitória pode escapar antes da retratação

Contraexemplo: emissão leu A aberta, a saída A foi commitada e a emissão continua utilizando o envelope anterior. O emissor chama o push antes de devolver a disputa e antes de encerrar seu atomic. O callback posterior pode retirar a pergunta. `app/chamados/services/disputa_emissao.py:721`, `:810-824`, `:2095-2123`.

O texto enviado anuncia que a supervisão precisa regularizar a situação. A retirada posterior não tem uma operação correspondente de cancelamento desse push. `app/chamados/services/disputa_emissao.py:2108-2123`, `app/chamados/reconciliador.py:1915-1929`.

Recebimento real dessa notificação e reação visual do APK [nao verificado].

## 5. Relógio e retroatividade

A leitura vem de quatro instantes independentes:

- Detector captura `timezone.now()`.
- Emissão chama `pks_entradas_abertas` novamente.
- Gerador das pendências chama a autoridade outra vez.
- Callback captura seu instante após adquirir a trava.

`app/ponto/utils_turno_orfao.py:13-16`, `:31-32`, `app/chamados/services/disputa_emissao.py:287`, `:760`, `app/chamados/reconciliador.py:1891-1892`.

### F4 — FILA. O corte da geometria difere do corte da atribuição do dia

`pks_entradas_abertas` transmite `ate=agora`. `dias_das_batidas_identificadas` e `dia_do_turno_da_batida` recarregam a história sem esse corte. `app/ponto/utils_turno_orfao.py:16`, `app/ponto/turnos.py:3057-3061`, `:3093-3095`, `:3158-3163`.

Contraexemplos:

- Entrada de ontem às 19h, saída às 07h sincronizada às 14h. O primeiro detector acusa e a emissão posterior à gravação elimina o motivo. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:148-169`.
- Saída previamente gravada com timestamp de amanhã. O conjunto de abertas ignora essa marca até o seu instante. A atribuição de dia já pode considerá-la. `app/ponto/turnos.py:3057-3061`, `:3158-3163`.
- Se o mesmo PK continuar aberto, mas mudar de dia de turno entre as leituras, a emissão preserva a data anterior. `app/chamados/services/disputa_emissao.py:766-778`.

O dispositivo pode retroagir até 48 horas. Timestamp futuro ou mais antigo é substituído pelo instante recebido pelo servidor. `app/api/hora_do_aparelho.py:63`, `:124-153`.

A incidência concreta dessa divergência temporal na frota está [nao verificado].

## 6. Custo do histórico

### F5 — FILA. A obra introduz releituras integrais no caminho quente

`turnos_do_colab(colab, None, None, ate=agora)` carrega todas as marcas apuráveis da vida da pessoa até o corte. As células vão do primeiro dia civil menos três dias até o último mais um. A carga inclui vínculos históricos e vínculos geradores nomeados pelas células. `app/ponto/turnos.py:1848-1861`, `:3158-3214`.

Chamemos H ao custo de uma carga histórica. Em histórico não vazio, H contém pelo menos três consultas de carga: batidas, células e vínculos. Pode existir uma consulta adicional para geradoras faltantes. `app/escala/alimentacao.py:54-72`, `:146-159`, `app/ponto/turnos.py:3188-3214`.

| Caminho | Custo atribuível à alteração, por inspeção |
|---|---|
| Detector anterior | Uma consulta de batidas, mais justificativas quando existiam pendências. `x_7_delta.patch`, `app/ponto/utils_turno_orfao.py:51-59` |
| `/me/` atual | H, mais consulta dos PKs abertos e justificativas quando pertinentes. O resultado do bloqueio é descartado na montagem da resposta. `app/api/views.py:333-359`, `app/ponto/utils_turno_orfao.py:32-59` |
| Batida com órfã detectada | H do detector, busca do alvo e outra carga para resolver seu dia. `app/chamados/detector_anomalias.py:32-52` |
| Emissão | Outra H para filtrar o envelope. Se a lista persistida contiver PKs, outra H para `perguntar_entradas_pendentes`, mais uma carga por batida sobrevivente para determinar seu dia. `app/chamados/services/disputa_emissao.py:758-778`, `:282-295` |
| Callback | Atomic próprio, consulta de trava e consulta de perguntas. Com evidências, acrescenta H e, quando houver PK fechado, nova carga histórica para atribuir dias. `app/chamados/reconciliador.py:1868-1901`, `:1960-1966` |
| Repasse em lote | Uma leitura das pendências por repasse de colaborador, mais resolução dos dias sobreviventes. `app/chamados/services/pergunta_no_app.py:280-289`, `app/chamados/services/disputa_emissao.py:1475` |

Contraexemplo de custo: colaborador com anos de marcas e uma única pendência. A história inteira é carregada repetidamente, inclusive quando a consulta final deseja somente o dia de um PK. `app/ponto/turnos.py:3093-3095`, `:3158-3214`.

O total SQL real nas três operações [nao verificado]. O placar informa aprovação dos tetos existentes, cujo recorte não executa o callback novo. `x_4_placar.txt:2`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301-308`.

## 7. Entradas realmente abertas

| Caso | Verificação |
|---|---|
| Intervalo sem saída final | O teste exige a cobrança da entrada sobrevivente, com dia e hora corretos. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:238-257` |
| Dois turnos no mesmo dia | O teste mantém a segunda entrada aberta depois de fechar a primeira. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:259-273` |
| Saída retratada | Excluída do universo apurável. `app/ponto/turnos.py:3014-3025`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:275-286` |
| Vínculo trocado | O histórico segmenta por vínculo de cada dia. Perda concreta de entrada aberta [nao verificado]. `app/ponto/turnos.py:1918-1954` |
| Sem célula | A autoridade admite segmento sem vínculo e fallback do pareador. O teste de corrida também usa ausência de célula. `app/ponto/turnos.py:1908-1954`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:419-434` |
| Desligado | A emissão recusa nascimento sob a trava. `app/chamados/services/disputa_emissao.py:707-715`, `app/chamados/services/trilha_reabertura.py:8-15` |
| Virada de mês | A carga atravessa a fronteira mensal. Um caso específico de perda na virada [nao verificado]. `app/ponto/turnos.py:3158-3214` |

### F6 — FILA. Uma justificativa pendente silencia todas as entradas

Contraexemplo: uma entrada antiga, agora reconhecida pela autoridade histórica, tem justificativa pendente. Outra entrada de 19 horas continua aberta, sem justificativa. O detector produz `tem_bloqueio=True` e `tem_regularizacao_pendente=True`. O detector de anomalias suprime O inteiro. `app/ponto/utils_turno_orfao.py:48-64`, `app/chamados/detector_anomalias.py:33-36`.

A guarda é preexistente. A nova população de entradas abertas pode mudar sua incidência. Ocorrências no dado fornecido [nao verificado].

## 8. Tratamento de `None`

| Chamador | Tratamento |
|---|---|
| API principal | Testa `disputa is not None`. Lista emitida começa vazia. `app/api/views.py:749-763` |
| API gêmea | Mesmo tratamento. `app/api/views_core.py:738-752` |
| Triagem | Descarta o retorno e prossegue. `app/ponto/services/triagem_batida.py:747-766` |
| Fábrica | Só chama o gerador quando existe disputa. `app/chamados/services/fabrica_da_celula.py:174-176` |
| Comando retroativo de foto | Incrementa contador somente se recebe disputa. `app/ponto/management/commands/marcar_foto_ausente_retro.py:96-106` |
| Repasse | Tem contrato próprio, incluindo `REPASSE_RECUSADO`. `app/chamados/services/disputa_emissao.py:1475-1511` |

Os chamadores diretos encontrados suportam `None`. A distinção entre motivos da disputa agregada e motivos do ato também está implemen

[truncado em 20000 de 35409 caracteres]

## 20/12 08:04 · sessao c8c0497ce57d · REABRIR-QUESTIONARIO-DESTRUTIVO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir o contrato de deploy, a divergencia ato x coluna, a porta de correcao e o retorno da cobranca | onde: app/chamados/templatetags/chamados_tags.py:263

A volta fornecida registra 20.959 testes, zero vermelhos, zero ocorrências fora da catraca e zero erros do Ruff. Os achados abaixo decorrem da leitura da cópia. `x_5_volta.txt:1` [nao verificado]

## 1. Quando uma resposta vigente ainda sai pelo Reabrir

A retirada continua autorizada quando:

- A disputa eleita está aberta e pertence ao colaborador do chamado.
- Nenhuma pendente viva é encontrada pela leitura SQL.
- A resposta tem texto e instante na coluna, passa por `pergunta_sem_lastro_ou_viva` e pelo veto do desligamento.

Fontes: `app/chamados/services/acoes_disputa.py:114-150`, `app/chamados/juizes.py:1694-1699`, `app/chamados/juizes.py:1962-1968`, `app/chamados/services/disputa_emissao.py:1845-1855`.

A reabertura integral sem pendente viva conserva o precedente de guardar a resposta anterior como fato consultável. A retirada na presença de pendente viva contraria o aval de 20/10, situação ainda alcançável pelo **B2**, detalhado no item 10. `app/docs/BACKLOG.md:1256`, `app/docs/BACKLOG.md:3331`

## 2. Anúncio x POST

| Estado | Anúncio e resultado |
|---|---|
| Só respondidas corrigíveis | Anuncia a quantidade e exige confirmação. POST retira e fotografa. |
| Mista, com pendente viva | Anuncia zero e cobrança. POST preserva respostas e renova cobrança. |
| Só pendentes vivas | Anuncia cobrança. POST cobra. |
| Só pendentes mortas | Modal oferece Reabrir. POST avisa que nenhuma está viva. |
| Tela velha, quantidade ou disputa diferente | POST recusa a operação e pede recarga. |
| Dono desligado, ainda com resposta selecionável | Anuncia retirada. Escritor retorna zero e POST avisa que nenhuma resposta voltou. |

Fontes: `app/templates/chamados/partials/modal_fio.html:365-418`, `app/templates/chamados/detalhe_local.html:321-337`, `app/chamados/views.py:1454-1497`.

**F1 — FILA.** Uma disputa aberta contendo somente uma pendente carimbada `competencia_trancada` conserva um botão Reabrir sem ação correspondente. O POST recusa corretamente. No detalhe, a lista filtrada pelo C6 pode esconder o formulário inteiro. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:78`, `app/chamados/services/acoes_chamado.py:358-368`, `app/templates/chamados/detalhe_local.html:321`

**F2 — FILA.** O teste do desligado demonstra anúncio de uma retirada e escrita de zero. A recusa nova elimina o falso sucesso. O teste produz esse estado por atualização direta do cadastro, enquanto a porta normal de desligamento encerra perguntas e disputas. A ocorrência desse estado residual pela porta normal está [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:182-192`, `app/colaboradores/services/desligamento.py:230-249`

## 3. Contagens, retorno e autoria

- **Contagem anunciada:** nasce em `respostas_que_o_reabrir_retira`, passa pela tag e pelos campos ocultos dos dois formulários. O POST recalcula sob a trava e compara com a quantidade anunciada. `app/chamados/services/acoes_disputa.py:123-150`, `app/chamados/templatetags/chamados_tags.py:251-277`, `app/chamados/views.py:1470-1477`
- **Contagem cobrada:** `recobrar_questionario` usa a lista de pendentes vivas para nota, auditoria e retorno `pendentes`. O POST calcula novamente a mesma lista e usa sua própria contagem na mensagem. O outro leitor localizado do retorno é o teste do serviço. `app/chamados/services/disputa_emissao.py:2009-2034`, `app/chamados/views.py:1483-1490`, `app/chamados/tests/test_recobrar_questionario.py:137-142`
- **Foto:** agora recebe `request.user` e o motivo da reabertura. O escritor os registra em `ato_por` e `ato_motivo`, junto com texto, instante e validação originais. O modal exibe esses campos. As regras que distinguem ressuscitação e manutenção de validação usam campos próprios. `app/chamados/views.py:1479`, `app/chamados/services/disputa_emissao.py:1872-1875`, `app/chamados/models.py:4869-4879`, `app/templates/chamados/partials/modal_fio.html:215`

**B4 — BLOQUEIA.** O retorno `push` e a trilha podem afirmar envio inexistente. Contraexemplo concreto: colaborador com disputa mista faz logout, que limpa seu token. `push_fcm_colaborador` retorna `ok=False`, mas `recobrar_questionario` atribui `enviou=True`, grava «push reenviado» e o POST informa sucesso com aviso reenviado. O defeito antecede a obra, porém o novo caminho das disputas mistas passa a alcançá-lo. `app/api/views.py:2406-2417`, `app/chamados/fcm_utils.py:101-106`, `app/chamados/services/disputa_emissao.py:2017-2034`, `app/chamados/views.py:1486-1490`

## 4. Pendente que nunca será respondida

Para uma resposta ainda sem validação, o gestor conserva **Rejeitar resposta** e, tratando-se de horário, **Corrigir**, com motivo obrigatório. Essas portas operam individualmente. `app/templates/chamados/partials/modal_fio.html:326-354`, `app/chamados/services/validacao.py:974-1033`, `app/chamados/services/acoes_disputa.py:354-473`

**B3 — BLOQUEIA.** Uma resposta validada, ainda corrigível por ausência de materialização, perdeu a porta de correção enquanto houver outra pendente viva.

Contraexemplo:

1. A emissão acrescenta uma pergunta de âncora `data_hora` a uma disputa aberta que já contém outra pergunta pendente. `app/chamados/services/disputa_emissao.py:1503-1554`
2. A supervisão valida a âncora, mas o plantio é recusado por divergência entre o dia da âncora e o instante declarado. A devolução imediata da validação está restrita às respostas de hora. A âncora pode permanecer validada e sem materialização. `app/chamados/services/validacao.py:196-204`, `app/chamados/services/validacao.py:811-849`, `app/chamados/services/materializacao.py:646-677`, `app/chamados/services/materializacao.py:1794-1807`
3. O Reabrir anterior podia devolver essa resposta pelo critério de ausência de lastro. Agora a pendente irmã impede a retirada. Rejeitar e Corrigir recusam perguntas validadas. `app/chamados/juizes.py:1694-1699`, `app/chamados/services/acoes_disputa.py:131-135`, `app/chamados/services/validacao.py:982-985`, `app/chamados/services/acoes_disputa.py:363-369`

A regressão é demonstrável pela composição dessas portas. Sua frequência no banco está [nao verificado].

## 5. Janela do deploy [nao verificado]

**B1 — BLOQUEIA. Template novo + processo antigo.** Os dois templates passaram a entregar `com_pendentes=True` à tag. A assinatura anterior, mostrada em x_1, recebia somente `context, chamado`. O template compilado contra a tag antiga rejeita o argumento desconhecido, produzindo `TemplateSyntaxError`. A janela de versões simultâneas existe pelo bind-mount. `app/templates/chamados/partials/modal_fio.html:405`, `app/templates/chamados/detalhe_local.html:324`, `app/chamados/templatetags/chamados_tags.py:263`, `bin/deploy.sh:4-13`

Template antigo + processo novo conserva a saída numérica pelo argumento padrão e pelo filtro histórico. A quantidade segue a regra nova, embora o texto antigo continue dizendo Reabrir durante a cobrança. `app/chamados/templatetags/chamados_tags.py:252-277`

O selo existente de deploy troca o filtro `leitura_da_resposta`, mas mantém a tag atual de reabertura. Portanto, seu verde não cobre o primeiro contraexemplo. `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:67-91`

## 6. RED, mutantes e testes alterados [nao verificado]

O placar registra controle verde e oito mutantes mortos. `x_4_placar.txt:1-10` [nao verificado]

| Mutante | Mordida compatível com o contrato |
|---|---|
| M1 | Preservação das respostas e recusa do anúncio antigo na disputa mista. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:132-158` |
| M2 | Pendente morta não entra na cobrança nem impede retirada. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71-84` |
| M3 | Quantidade da nota e auditoria deve excluir mortas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:84-95,170-180` |
| M4 | Escritor zero não pode fabricar sucesso. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:182-192` |
| M5 | Reuso da carga e teto de consultas. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:233-266`, `app/chamados/tests/test_selo_teto_modal.py:88-97` |
| M6 | Universo da disputa, incluindo pendente de outro destino. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:306-315` |
| M7 | Chamada ao juiz sem leitura composta. `app/chamados/tests/test_e4c_f5_selo_chamada.py:189-193` |
| M8 | Reconsulta da disputa já carregada, detectada pelo manager ausente. `app/folha/tests/test_os6_botao_do_dia_c2.py:329-350` |

Os patches de M1–M6 e os tracebacks não foram fornecidos. A certificação individual da causa efetiva de cada falha está [nao verificado].

M7 e M8 têm mutações fornecidas em x_2 e correspondem às duas correções de x_7. O RED tem as mesmas quatro falhas esperadas pela retirada dessas correções. `x_4_placar.txt:2,9-10`, `app/chamados/services/acoes_disputa.py:119`, `app/chamados/services/fio.py:489-492`

**Testes alterados:** [nao verificado]

- **C45:** passou de cenário sequencial a duas fixtures independentes. Conserva a prova de retirada da resposta normal e preservação da terminal pelas duas portas. A interação sequencial anterior deixou de ser coberta nesse teste. A preservação da recobrança mista está coberta pelo teste novo. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:450-464`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:132-144`
- **VoltaC3:** conserva a prova de cache por disputa e por render. Depois da reabertura, exige uma leitura de pendentes e nenhuma chamada ao seletor de corrigíveis. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:90-125`
- **UI:** passa a testar somente respondida e depois mista, mantendo confirmação, quantidade e exigência dos textos próprios dos dois efeitos. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412-461`

## 7. Classes de reprovação

| Classe | Verificação |
|---|---|
| Segundo juiz | A composição chama C21 e C6 existentes. `app/chamados/services/acoes_disputa.py:111-120` |
| Derivação paralela | A divergência do insumo entre SQL e memória é real. **B2**. |
| Ordem de trava | Mantida C → D → Ch antes da escrita; o escritor utiliza a trava já adquirida do dono. `app/chamados/services/acoes_disputa.py:144`, `app/chamados/services/disputa_emissao.py:1849-1855` |
| Import circular | Os novos imports recíprocos estão dentro das funções. `app/chamados/services/disputa_emissao.py:2007`, `app/chamados/services/acoes_disputa.py:438` |
| Consulta por pergunta no anúncio | Prefetch de decisões e reuso das instâncias, com teste de zero consultas no anúncio. `app/chamados/services/fio.py:284-296`, `app/chamados/models.py:5038`, `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:233-266` |
| Selo sem mordida | Lacuna específica do deploy identificado em B1. | [nao verificado]
| Órfão | A carga complementar serve ao anúncio e explicador, sem inserir perguntas na lista dos cartões. A obra não cria perguntas nessa operação. `app/chamados/services/fio.py:486-505`, `app/chamados/services/disputa_emissao.py:1872-1887` |

A reabertura de resposta normal sem lastro em competência entregue já é comportamento explicitamente exercitado pelo C45. Alteração indevida de dinheiro ou de exportação vigente produzida por esta obra está [nao verificado]. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:450-464`

## 8. Universo carregado pelo fio

A correção da volta 3 cobre o universo estrutural:

- A carga inicial agrupa por disputa antes de agrupar por cartão, inclusive perguntas sem cartão correspondente. `app/chamados/services/fio.py:322-349`
- A carga complementar seleciona disputas eleitas cujo universo ainda falta, incluindo a aberta preterida no próprio container. `app/chamados/services/fio.py:486-496`
- O anúncio recebe a lista inteira da disputa eleita. `app/chamados/services/fio.py:501-505`, `app/chamados/templatetags/chamados_tags.py:270-274`

Há testes HTTP para outro destino, disputa sem container e disputa preterida no container. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:306-340`

A completude da lista resolve a falta de universo. A igualdade do julgamento continua quebrada pelo B2.

## 9. Outros leitores da carga

O explicador é o leitor afetado. Para a aberta preterida, passa a receber as perguntas e relações carregadas em lote, anteriormente buscadas pelo fallback individual. Ele conserva sua ordenação por `chave_ordem_pergunta`. `app/chamados/services/fio.py:486-496,577-578`, `app/chamados/services/explicador.py:164-171`

O corpo dos cartões, a carga utilizada pela API e a disponibilidade de correção do colaborador conservam seus caminhos anteriores. A carga complementar só executa com `com_explicacao=True`. `app/chamados/services/fio.py:487-497`, `app/api/views.py:1004`, `app/chamados/models.py:2725-2729`

O custo absoluto da consulta com `pk__in` vazio antes da cura está [nao verificado]. O M8 prova que o acesso ao manager é evitado.

## 10. ATO x COLUNA

**B2 — BLOQUEIA.** Com texto preenchido, a presença do instante no ato e sua ausência na coluna, ou vice-versa, produz resultados diferentes. O ramo em memória usa o instante composto. O SQL usa o instante da coluna. `app/chamados/services/acoes_disputa.py:114-120`, `app/chamados/models.py:5150-5163`, `app/chamados/juizes.py:1745-1755,1791-1799`

Existe produtor pela porta normal:

1. Uma reabertura é registrada em T2.
2. O relógio recua para T1 e chega uma nova resposta humana. A porta grava texto e `respondida_em=T1` junto com o ato RESPOSTA. `app/chamados/services/disputa_emissao.py:1700-1740`
3. O registrador conserva o instante da RESPOSTA. A redução ordena por instante e coloca a REABERTURA T2 depois da RESPOSTA T1, zerando a resposta vigente pelo ato. `app/chamados/models.py:5064-5075,5238-5251,5332-5334`

Com a pergunta viva e sem materialização, o modal anuncia **Cobrar de novo**, quantidade zero. O POST encontra resposta corrigível pela coluna, quantidade um, e recusa o próprio formulário recém-renderizado. Nenhum dado precisa mudar entre GET e POST. `app/chamados/juizes.py:1683-1699,1962-1968`, `app/chamados/views.py:1473-1477`

Se houver outra resposta realmente vigente na mesma disputa, o detalhe, que consulta pelo SQL, pode anunciar duas retiradas e o POST efetuar ambas apesar da pendente reconhecida pelo ato. Esse é o contraexemplo ao aval de 20/10. `app/chamados/templatetags/chamados_tags.py:270-274`, `app/chamados/services/acoes_disputa.py:114-135`, `app/docs/BACKLOG.md:3331`

A direção inversa exigiria texto com coluna de instante vazia. A guarda normal recusa esse par. Produtor atual dessa direção e ocorrência efetiva das duas divergências em produção estão [nao verificado]. `app/chamados/services/fio.py:2071-2090`

## 11. Dublê da OS6

A correção cumpre o contrato para a fixture existente, na qual os identificadores de cartão e disputa coincidem. O quinto elemento passa a representar o universo já carregado, preservando as asserções de indisponibilidade da testemunha no modal e na gaveta. `app/folha/tests/test_os6_botao_do_dia_c2.py:61-71,299-326`

O teste adicional exercita a hipótese em que falta apenas o universo da preterida. Exige a identidade da disputa já carregada, as perguntas complementares, o cartão sem perguntas próprias e uma chamada ao carregador. O M8 recupera a mordida que a correção do dublê original retirou daquele cenário. `app/folha/tests/test_os6_botao_do_dia_c2.py:329-350`

A OS6 C5 usa `com_explicacao=False`. O selo de pergunta listada verifica as chamadas por AST. Ambos permanecem compatíveis com a volta 3. `app/folha/tests/test_os6_botao_do_dia_c5.py:130-134`, `app/chamados/tests/test_validar_pergunta_listada.py:83-99`

**Fecho:** quatro bloqueios, duas filas. O verde da volta não elimina os contraexemplos de deploy, correção de resposta validada, divergência ato x coluna e falso registro de envio. A presença desses casos no estoque real está [nao verificado]. [nao verificado]

## 20/12 07:56 · sessao b4fafb04c59d · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: RED de contagem e paridade da leitura de destinos ocupados | onde: app/chamados/services/disputa_emissao.py:230

## 1. Onde estão as consultas

Os maiores sítios de x_1, por cadeia de chamada:

| Cadeia | Consultas | Repetidas |
|---|---:|---:|
| Órfãs → reatar → derivar → `exists` (`disputa_emissao.py:232`) | 7.851 | 6.277 |
| Órfãs → reatar → derivar → dia da célula (`juizes.py:103`) | 2.571 | 2.357 |
| Órfãs → reatar → derivar → chamados vivos (`disputa_emissao.py:206`) | 810 | 775 |
| Mensal → rubricas → intervalo → escala (`escala/utils.py:2341`) | 1.119 | 1.119 |
| Mensal → rubricas → previsto → escala (`escala/utils.py:2341`) | 1.119 | 1.110 |

A cadeia do derivador concentra **9.409 das 23.786 consultas repetidas (39,6%)**. `x_1_placar.txt:4–5`

| Fase | Tempo | Participação |
|---|---:|---:|
| Mensal | 46,26 s | 41,99% |
| Cartório | 30,59 s | 27,77% |
| Resto | 30,57 s | 27,76% |
| Emissão | 1,51 s | 1,37% |
| DiaPago | 0,98 s | 0,89% |
| Trava Empresa | 0,25 s | 0,22% |
| Push mock | 0 s | 0% | [nao verificado]
| Total | 110,16 s | 100% |

Fonte: `x_1_placar.txt:1`. Tempo individual dos sítios SQL e economia em segundos [nao verificado].

## 2. O que o derivador lê

- Uma consulta inicial aos chamados do colaborador em `VIVOS`, excluindo `disputa_supervisao`. `app/chamados/services/disputa_emissao.py:202–206`
- Por chamado compatível com o motivo, consulta a existência de pergunta com aquele destino, mesmo motivo e `materializada_em IS NULL`, inclusive de outra disputa. `app/chamados/services/disputa_emissao.py:215–233`
- Somente após passar essa guarda, consulta o dia do fato. Pode ler célula, batida, disputa, perguntas e histórico. `app/chamados/juizes.py:51–87,102–174`
- Havendo múltiplos candidatos, consulta os turnos abertos para desempatar. `app/chamados/services/disputa_emissao.py:131–167,239–248`

A guarda de existência pode ser alimentada de uma vez por chamada. A leitura da célula também admite alimentação conjunta dos chamados. Existe `dias_do_fato` para leitura em lote, cuja avaliação antecipada exigiria conferir a paridade das exceções e dos degraus percorridos. `app/chamados/juizes.py:177–238`

Preservar a ordem **motivo → ocupação → dia → desempate**, inclusive a ausência de consulta de ocupação quando nenhum motivo casa. Uma escrita concorrente pode alterar a fotografia observada entre consultas. O derivador não adquire trava própria, e a equivalência diante de escritas concorrentes e falhas SQL intercaladas está [nao verificado]. `app/chamados/services/disputa_emissao.py:195–258`

## 3. Quem chama e onde repete

- Batida → reconciliador → órfãs → `reatar_pergunta_orfa`: uma derivação por pergunta selecionada naquela passagem. **810 derivações medidas, média de 11,91 por batida.** `app/ponto/signals.py:245–255` · `app/chamados/reconciliador.py:1868–1878,1966–2023` · `x_1_placar.txt:4`
- `gerar_perguntas_disputa`: deriva por motivo e pode chamar o reatamento após criar a pergunta órfã. `app/chamados/services/disputa_emissao.py:434–436,472–498`

O conjunto de chamados vivos é relido para cada pergunta, inclusive perguntas da mesma disputa. Quantas vezes a mesma pergunta ou disputa foi visitada nas 68 batidas [nao verificado].

**Há escritas entre derivações:** reapontamento, materialização e reemissão podem modificar destino, carimbo e estado. A costura relê sob trava. `app/chamados/reconciliador.py:1174–1237,2085–2137` · `app/chamados/services/fio.py:1023–1053,1174–1183,1252–1261`

## 4. Primeira fatia única

`app/chamados/services/disputa_emissao.py::_derivar_chamado_destino`

Na primeira passagem elegível, ler de uma vez os IDs dos chamados vivos ocupados por perguntas com:

- `chamado_destino_id` pertencente aos chamados carregados.
- `motivo` igual ao solicitado.
- `materializada_em IS NULL`.

Usar pertencimento ao conjunto local de IDs para a guarda da linha 230. Conservar a consulta ao dia e o desempate atuais. `app/chamados/services/disputa_emissao.py:202–258`

**Economia esperada:** 7.851 − 810 = **pelo menos 7.041 consultas** na cadeia das órfãs, aproximadamente 103,5 por batida e 16,3% do total de x_1. A conta pressupõe até uma consulta de ocupação por derivação. Economia efetivamente obtida [nao verificado]. `x_1_placar.txt:1,4`

A candidata supera em quantidade de consultas a fatia de 272 releituras de DNA investigada em x_2. `app/escala/utils.py:1545–1546` · `x_1_placar.txt:1`

## 5. Censo

### Escritores

| Campo | Escritores localizados |
|---|---|
| `chamado_destino` | Nascimento/reuso e reapontamento. `app/chamados/models.py:3657–3685` · `app/chamados/services/fio.py:1258–1261`. Exclusão com `SET_NULL` em `models.py:4303–4308`. |
| `motivo` | Nascimento. `app/chamados/models.py:3020,3674`. |
| `materializada_em` | Escrita do carimbo e descarimbo em lote. `app/chamados/models.py:3796–3800,4105–4107`. |
| `status_local` | Nascimento e `_gravar_estado`. `app/chamados/models.py:261,337,1196`. |

Guardas estáticas dos escritores existentes em `app/core/tests/test_contract_escritores_estado.py:61,85–95,203` e `app/chamados/tests/test_selo_status_so_pelas_portas.py:28–48,340–363,411–462`.

### Leitores

Inventário dos principais sítios explícitos dos campos da fatia:

- Costura, dedup e emissão — `app/chamados/models.py:394,1600,1700,3716,4028–4037` · `app/chamados/services/disputa_emissao.py:232,860,1196,1235,1500–1502,2216–2217` · `app/chamados/services/fio.py:81,178–181,288–290,2577,2658–2662`.
- Julgamento, reconciliação e materialização — `app/chamados/juizes.py:273,300,735,769–800,916–931,1582,1698,2329,2645` · `app/chamados/reconciliador.py:735,747,807,1361,1970,2022` · `app/chamados/services/materializacao.py:151–152,1138,1300,1800,1880,1922,2373,2402`.
- Validação e Cartório — `app/chamados/services/validacao.py:254,462,561,687,1305` · `app/ponto/services/cartorio.py:152,1631,1969,1989`.
- Fila, apresentação e signals — `app/chamados/services/fila.py:126` · `app/chamados/services/painel.py:67,155,189,213–224` · `app/chamados/signals.py:76,200,216,319,388`.

O inventário existente das leituras de carimbo cru registra expressamente o derivador como leitura para dedup. `app/chamados/tests/test_contract_leitores_vitalidade.py:115,364`. Fechamento exaustivo de todos os consumidores dos quatro campos, inclusive leituras dinâmicas [nao verificado].

### Laços semelhantes

- `app/chamados/services/disputa_emissao.py:1191–1237` — consulta perguntas por chamado em dois laços, com possibilidade de escrita entre eles.
- `app/ponto/management/commands/reconciliar_fantasmas.py:167,196–201` — consulta por chamado, com filtro adicional de disputa aberta.
- `app/ponto/services/cartorio.py:152,1631,1969,1989` — alimentação conjunta já existente.

## 6. REDs e mutantes

**RED de volume:** oito chamados compatíveis, em dias distintos, um único destino correto. Capturar SQL e exigir uma consulta de ocupação, com retorno exato `(chamado, dia)`. Hoje o código executa oito. `app/chamados/services/disputa_emissao.py:206–239` · fixture em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47–56`.

| Caso de paridade | Mutante individual |
|---|---|
| Pergunta viva já pendurada, inclusive de outra disputa | Retirar guarda de destino ou acrescentar filtro de disputa |
| Dois motivos pendurados no mesmo chamado, terceiro livre | Retirar filtro de motivo |
| Pergunta materializada libera destino | Retirar filtro de carimbo nulo |
| Chamado terminal, de outro colaborador ou `disputa_supervisao` | Retirar cada filtro isoladamente |
| Categoria incompatível | Retirar teste de pertencimento ao motivo | [nao verificado]
| Dois candidatos do mesmo dia | Escolher o primeiro sem desempatar |
| Chamado sem dia, candidato único | Exigir dia do chamado |
| Data da pergunta diferente do contexto | Inverter prioridade |
| Candidato ocupado ou incompatível cujo juiz de dia levantaria exceção | Antecipar avaliação do dia |

Base: `app/chamados/services/disputa_emissao.py:195–258`. Controles existentes em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:97–143`, `test_selo_desempate_destino.py:86–127` e `test_selo_derivacao_pela_data_da_pergunta.py:80–108`.

Execução dos REDs e mutantes [nao verificado].

## 7. Arquivos e cruzamentos

Arquivos candidatos:

- `app/chamados/services/disputa_emissao.py:230`
- `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47`

Pelo filtro exato de caminho de x_3, `disputa_emissao.py` cruza, entre outras, as famílias `diff-abono-*`, `diff-ramo2-*`, `wt-codex-bug-orfao-com-par-*`, `wt-orfpar-rec-*`, `wt-codex-intervalo-pre-assinalado-contrato-*`, `wt-intervalo-*`, `wt-codex-p14-*`, `wt-p14-*`, `wt-codex-reabrir-questionario-*` e `wt-reabrir-rec-*`. A lista integral corresponde às entradas desse caminho em `x_3_copias_que_tocam.txt`. Obra viva, sobreposição de hunks e cruzamento do arquivo de teste [nao verificado]. [nao verificado]

**Perguntas de lei: 0.**

Leitura concluída sem alteração de arquivos.

## 20/12 07:55 · sessao 57614293a6c7 · - · - · origem=Ronald (tmux)

Censo estático concluído e enviado ao agente principal.

- `chamado_destino`: nascimento/reuso e reapontamento, com `SET_NULL` na exclusão. `app/chamados/models.py:3657,3674,4303`; `app/chamados/services/fio.py:1258`.
- `motivo`: nascimento da pergunta. `app/chamados/models.py:3020,3674`.
- `materializada_em`: porta do carimbo e descarimbo em lote. `app/chamados/models.py:3796,4001,4107`.
- `status_local`: transição e nascimento. `app/chamados/models.py:261,337,1037,1070,1196`.
- Laços análogos no repasse consultam enquanto também escrevem. `app/chamados/services/disputa_emissao.py:1191–1237`.

Leitores detalhados enviados por arquivo. Escritores dinâmicos externos e execução dos selos [nao verificado].

## 20/12 07:54 · sessao dac1c7435499 · - · - · origem=Ronald (tmux)

- Chamadores diretos de `_derivar_chamado_destino`: emissão por motivo (`app/chamados/services/disputa_emissao.py:434,436`) e reate individual (`app/chamados/reconciliador.py:2022`). O primeiro pode chamar novamente pelo reate após criar uma pergunta órfã (`disputa_emissao.py:472–498`).
- A batida dispara a varredura (`app/ponto/signals.py:245–255`), que reata uma vez cada pergunta selecionada (`app/chamados/reconciliador.py:1966–1997`). Os 810 SELECTs de vivos registrados em x_1 correspondem a aproximadamente 11,91 derivações por batida nessa cadeia (`disputa_emissao.py:206`). Distribuição individual e total das demais cadeias [nao verificado].
- A lista de chamados vivos é relida para cada pergunta, inclusive perguntas da mesma disputa. Entre perguntas podem ocorrer costura, materialização, fechamento e reemissão (`reconciliador.py:2085–2137,1174–1237`). A releitura do status sob trava também protege a costura concorrente (`app/chamados/services/fio.py:1023–1053,1174–1183`). Identidades concretas repetidas em x_1 [nao verificado].
- A menor fatia é carregar uma vez por derivação os destinos ocupados por perguntas do mesmo motivo e `materializada_em IS NULL`, mantendo a elegibilidade por categoria e a consulta ao dia na ordem atual (`disputa_emissao.py:208–238`). Economia estimada de pelo menos 7.041 consultas nessa cadeia, calculada por 7.851 − 810. Economia aferida e equivalência sob escritas concorrentes [nao verificado].

## 20/12 07:54 · sessao 2571f5e6093c · - · - · origem=Ronald (tmux)

**RED de volume:** adaptar a fixture de `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47–56`, criando oito chamados elegíveis, em datas distintas, com um único destino correto. Exigir uma consulta à guarda de ocupação e o mesmo `(pk, data)`. Hoje são oito consultas pela execução de `exists()` dentro do laço. `app/chamados/services/disputa_emissao.py:206–239`. Execução [nao verificado].

**Paridade e mutantes individuais:**

- Retirar filtro por destino ou restringir à disputa atual: pergunta pendurada por outra disputa deve continuar bloqueando. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:97–104,122–130`.
- Retirar filtro por motivo: motivo irmão deve passar. Dois motivos pendurados devem bloquear individualmente, deixando um terceiro livre. `app/chamados/services/disputa_emissao.py:218–233`.
- Retirar filtro por materialização: pergunta carimbada deve liberar o destino. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:132–143`.
- Retirar filtro de categoria, colaborador ou status: respectivos candidatos indevidos devem continuar excluídos. `app/chamados/services/disputa_emissao.py:202–217`.
- Inverter prioridade das datas ou aceitar divergência: testes existentes em `app/chamados/tests/test_selo_derivacao_pela_data_da_pergunta.py:80–108` e `app/chamados/tests/test_c5_fabrica.py:23–29`.
- Exigir dia do chamado: candidato único sem dia continua aceito, retornando a data da pergunta ou `None` quando ambas faltam. `app/chamados/services/disputa_emissao.py:235–258`.
- Escolher arbitrariamente entre dois candidatos: preservar recusa sem desempate e seleção pelo turno verdadeiro. `app/chamados/tests/test_selo_desempate_destino.py:86–127`.
- Antecipar juiz do dia: testar que candidatos incompatíveis ou ocupados jamais chegam a `dia_do_fato`, inclusive quando a avaliação levantaria exceção. `app/chamados/services/disputa_emissao.py:216–235`.

Manter a guarda por carimbo cru dentro da função conserva a exceção já cadastrada no teste de vitalidade. `app/chamados/tests/test_contract_leitores_vitalidade.py:115`.

## 20/12 07:52 · sessao 2dc43f3aa00b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: fechar contrato de consumo f21 e escrever os REDs pela regra | onde: app/ponto/calculador/regras.py:846

## 1. O que os zeros medem

| Bloqueio | Interpretação do zero |
|---|---|
| B3 | Depende de identidades escalares previamente gravadas. A sonda não simula sua publicação antes de consultar o lastro. Ausência após o pouso [nao verificado]. `app/ponto/juiz_batida.py:267–278`, `app/ponto/services/lastro.py:76–81`. |
| B4 | Zero de candidatos no recorte observado. A sonda simula a versão 6, portanto sua ausência no ar não explica isoladamente o zero. Quantidade de competências entregues alcançáveis pelo bump [nao verificado]. `app/ponto/services/cartorio.py:165,1681`. |
| B5 | Zero no lote ordinário, com impressão diferente. Não cobre todos os futuros fatos novos nem relavraturas com impressão igual. `app/ponto/services/cartorio.py:1685–1689,1714–1736`. |
| B6 | Zero da divergência financeira projetada em comercial normal com P0. A sonda executa a candidata, inclusive a dedução escalar. Ausência de cadastro produtor [nao verificado]. `app/escala/utils.py:2495`, `app/ponto/motor_calculo_v2.py:3891`. |
| B7 | Zero do predicado estreito de período único, colapsado e com desconto positivo. Ausência nas demais composições [nao verificado]. `app/ponto/calculador/alimentacao.py:635–646`. |

A fase financeira registra ainda 524 ocorrências sem projeção e duas recusas de procedência. Os zeros são condicionais à cobertura da sonda. `x_3_alcance.md:9–13`.

## 2. Decisão de escopo

**DECIDIDO PELA LEI-AKITA 2 e pelo PRINCÍPIO — redesenhar o consumo existente | contestável.** B1 alcança 5 colaboradores, 5 dias e 228,48 minutos. B2 alcança 9 colaboradores, 32 dias e 4.067,72 minutos. São 12 colaboradores distintos conjuntamente. A obra supera a ENTRADA-DE-OBRA. `x_3_alcance.md:9–11`, `CLAUDE.md:233–238`, `app/docs/CORTES.md:717`.

| B | Destino |
|---|---|
| 1 e 2 | Ficam pela divergência medida entre leitores. `x_3_alcance.md:10–11` |
| 3 | Fica. Regressão da identidade escalar. Curar os leitores. `lastro.py:76–81` |
| 4 | Fica. Regressão do bump 6. Curar a guarda compartilhada, preservando a atualização do estoque aberto. `cartorio.py:1435–1439` |
| 5 | Fica. Regressão temporal. Retirar a autorização escalar pelo horizonte de emissão. `cartorio.py:1714` |
| 6 | Fica a divergência criada pela classe escalar P0. Resolver pelo consumo da HE publicada, conforme a ressalva abaixo. `motor_calculo_v2.py:3891`, `regras.py:906` | [nao verificado]
| 7 | Fica. Regressão da reaplicação da decisão anterior ao bloqueio. Retirar essa contribuição financeira. `alimentacao.py:639` |

O alcance zero não dispensa as regressões da candidata. `CLAUDE.md:162–169`.

Saem do escopo a mudança para HE por jornada, a cura da pausa entre pares do 12x36 e o passado por mudança de regra. Seus destinos são a lista ao DP ou decisão prevista no encerramento da PAR, a INTERVALO-12X36-PAUSA-ENTRE-PARES e o BACKFILL-UNICO, respectivamente. `app/docs/CORTES.md:712–713`, `app/docs/BACKLOG.md:2141,2439,1101`.

## 3. B1 e B2 na main

- **B1:** `regras.py::do_dia` recalcula a intra da folga pelo vão agregado. Deve ler o déficit já valorado por período pelo `periodos_do_dia`. O defeito sobreviveu à f19. Sua presença exata na main [nao verificado]. `app/ponto/calculador/regras.py:846,891`.
- **B2:** `do_dia` e `periodo.py::reler` recalculam HE pelo total diário. Devem consumir a HE por período publicada pelo motor. A divergência histórica da releitura está documentada antes da obra. Sua incidência exata no DiaPago oráculo da main [nao verificado]. `app/docs/RELATO-ARQUIVO.md:659–661`, `app/ponto/motor_calculo_v2.py:2195–2220`.

## 4. Contrato f21

Os caminhos abaixo são relativos a `app/`.

| Arquivo::função | Consumo e retirada |
|---|---|
| `ponto/calculador/regras.py::do_dia` | B1. Consumir `valoracoes_intervalo` antes da bifurcação da folga. Retirar a segunda conta do déficit quando já valorado. Preservar a partição FT. `:802–899` |
| `ponto/calculador/alimentacao.py::rubricas_por_dia`, `regras.py::do_dia`, `periodo.py::reler` | B2/B6. Consumir a HE publicada dos períodos, incluindo zero afirmado, faixas e subconjuntos noturnos. Retirar a derivação concorrente nos períodos já julgados. `alimentacao.py:149–158,714–720`, `regras.py:903–916`, `periodo.py:880–909` |
| `ponto/services/lastro.py::julgar`, `_texto_da_nota`, `marcos_inexistentes` e `relatorios/dia_da_frota.py::_faltando` | B3. Ler identidade integral, motivo e testemunha da ata. Retirar a exclusão escalar por `hora=None`. `lastro.py:76–81,100–118,184–225,347–359,445–467`, `dia_da_frota.py:23–25` |
| `ponto/services/cartorio.py::_julgar_colab_corpo` | B4/B5. Ler `competencia_do_dia_entregue`, `houve_fato_novo` e `_regra_do_dia`. Retirar o condicionamento da proteção às identidades especiais e o uso do horizonte de emissão para publicação escalar. Conservar travas e fato novo legítimo. `:390–436,1062–1099,1418–1439,1714–1736` |
| `ponto/calculador/alimentacao.py::segmentos_do_motor`, `rubricas_por_dia` | B7. Respeitar o bloqueio já publicado pelo motor. Retirar da contribuição valorativa o período bloqueado, preservando o relato da pendência. `:106–108,168–175,581–589,635–646` |

**Motor:** mudar `MotorComercial.calcular_mes:3891` para veto de HE quando P0 **PRECISA DE !**. O aval de 10/12 cobre o escopo da pausa, e o corte posterior de 18/12 restringe intervenções no motor a casos reais. Não há cobertura literal para esse veto. `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:767`, `CLAUDE.md:191–192`.

Há caminho sem tocar o motor, consumindo a HE do escritor existente também no B6. O A10 trata HE zero sem vigência como convenção importada. Sua extensão ao cadastro vigente com P0 não tem lei demonstrada. O corte E1c inclusive proíbe o `continue` no tratamento do previsto zero. `app/ponto/tests/test_o280_bateria_da_lei.py:3971–3992`, `app/docs/PROMPTS.md:3148`.

## 5. Casos antes do código

Valores em minutos. T = trabalhado, I = intra indenizada.

| B | Cadastro e batidas | Gabarito |
|---|---|---|
| 1 | Comercial 6x1, 07–15, folga em feriado, sem pausa cadastrada. E17/S18:30/E22/S05 D+1 | T510, I60, HE100 450, sendo 420 noturnos de relógio. Adicional noturno 480 legais em CLT. `app/docs/LEIS.md:85,120`, `app/docs/PROMPTS.md:2956`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:310–314` |
| 2 | 12x36 07–19, duração60, flag falsa, janela desligada. E07:30/S17:30/E18:40/S21:10 | P660, T750, I60, HE0 pelo julgamento conservado por período, N0. `app/docs/CORTES.md:713`, `app/ponto/motor_calculo_v2.py:2195–2220` |
| 3 | 07–16, duração60 sem trilha. E07/S16, depois S12:40/E13:40 | T480, I0, HE0, N0. Duas perguntas escalares. Respostas 12/13 permanecem divergentes em 40 minutos, com testemunhas identificadas. `app/docs/LEIS.md:79–82`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274–305` |
| 4 | Competência 11 entregue, fixo 07–16, pausa12–13 e quatro batidas coincidentes | T480, I0, HE0, N0. Fotografia entregue idêntica diante do bump. `app/docs/CORTES.md:767`, `app/docs/LEIS.md:80–82` |
| 5 | Comp10, 14/10, 07–16, duração60, E07 e posterior S16 | Devido pela regra T480, I0, HE0, N0. Relavra pela versão4 sem identidade escalar nova. Valor histórico efetivo [nao verificado]. `app/docs/LEIS.md:82,147`, `app/ponto/services/cartorio.py:165,1714` |
| 6 | Comercial 07–12, duração300, flag falsa, janela desligada, E07/S13 | P0, T60, I0, N0. HE60 publicada pelo mensal, a conservar no contrato de consumo. Lei que imponha HE0 nesse cadastro válido [nao verificado]. `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:3148`, `app/ponto/motor_calculo_v2.py:3891–3905` |
| 7 | Mesmo cadastro, feriado fora de folga, janela ativa, sem autorização ou recorte | T0, I0, HE0, N0, pendência60 pelo bloqueio vigente. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1650–1712` |

**Preservações obrigatórias:** duas pausas, virada comercial, dobra composta, crédito de jornada aberta, desconto diurno de duração escalar, testemunhas, estoque aberto idempotente, A10 e encerramento do vínculo. `app/ponto/tests/test_intervalo_regressoes_f20.py:144–188,274–415`, `app/ponto/tests/test_esmeril_espelho.py:199`, `app/docs/PROMPTS.md:3700`.

**Propriedades fixas:** partes somam o total, idempotência, previsto independente do realizado, leitores coerentes, juiz único, exportadas intocadas, DIFF 10/11/12 por dono, inteira e opus final. `CLAUDE.md:42–49,171–174`, `app/docs/CORTES.md:767`.

Nenhum arquivo criado, editado ou apagado.

## 20/12 07:51 · sessao b8587c5ec8ec · - · - · origem=Ronald (tmux)

- **B1:** `app/ponto/calculador/regras.py:844–853` recalcula indevidamente a intra. Deve consumir a valoração por período já recebida em `alimentacao.py:717–720`, compartilhando o consumo de `regras.py:883–899`. Preservar a partição de folga. Diferença na main exata [nao verificado].
- **B2:** `regras.py:903–916` e `periodo.py:880–909` derivam HE pelo agregado. Consumir os créditos publicados por período, já transportados em `alimentacao.py:145–158,715`. A divergência histórica v2/v3 está registrada em `app/docs/RELATO-ARQUIVO.md:659–661`. Preservar HE por período conforme `app/docs/CORTES.md:713`. A divergência exata do DiaPago oráculo na main [nao verificado].
- Ambos ficam na cura do consumo. Juntos atingem 12 colaboradores distintos, ultrapassando o limite da obra (`x_3_alcance.md`, `CLAUDE.md:233–238`). A mudança de HE por jornada pertence à matéria de `app/docs/BACKLOG.md:2439`, cuja PAR encerrou conforme `CORTES.md:712–713`.
- **Caso B1:** 6x1 CLT 07–15, folga-feriado, sem intervalo cadastrado, E17/S18:30 E22/S05+1. T510, I60, HE50 zero, HE100 feriado450, HE100 noturna420, adicional noturno480 minutos legais. `app/docs/LEIS.md:79–80,85–86,120`, `app/docs/PROMPTS.md:2956`.
- **Caso B2:** 12x36 07–19, pausa duração60, flag falsa, janela HE desligada, E07:30/S17:30 E18:40/S21:10. P660, T750, I60, HE0, noturno0. `app/docs/CORTES.md:713`, `app/docs/LEIS.md:79–82`.
- Preservar duas pausas, virada comercial, dobra composta e F10h fora da obra. `app/ponto/tests/test_intervalo_regressoes_f20.py:144–188`, `app/docs/BACKLOG.md:2141`.
- Em B6, a guarda de P0 precisa alcançar `motor_calculo_v2.py:3891`. **PRECISA DE !**. A igualdade da duração com o bruto é atualmente admitida; tornar a comparação estrita para evitar P0 ampliaria a fronteira da lei vigente. `app/ponto/juiz_batida.py:262–264`, `app/docs/CORTES.md:719,767`. Caminho equivalente sem motor [nao verificado].

## 20/12 07:51 · sessao 8cdd3de77306 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir o push duplo no HOST e as divergencias do BO na leitura | onde: app/ponto/views.py:2695-2701, app/folha/retrato_folha.py:580-608

## 1. Situação das sete linhas, por ordem de abertura

| Ordem | Linha | Situação | Decisão ou medida existente |
|---:|---|---|---|
| 1 | A4-PUSH-FILA-DO-VERIF-PB2 | **SEM NUMERO**, exceto API | «item da API medido 20/12: 0 reaberturas, 0 colabs, nao abre». Os demais itens aguardam medida. `linhas.md:1` | [nao verificado]
| 2 | BO-ROTULO-FILA-DO-LAUDO-J1 | **SEM NUMERO** | Sete itens identificados, com alcance ainda [nao verificado]. `app/escala/services/cadastro_realidade.py:1136-1138` |
| 3 | A4-HISTORICO-FILA-DO-OPUS | **SEM NUMERO** | «fila, junto da A4-PUSH-E-BOTAO-DA-ESPERA». `linhas.md:2` | [nao verificado]
| 4 | PORTA-DE-[nome]-LE-A-TRANCA | **Decidida** | «espera censo dos emissores». 58 casos em três colaboradores. `linhas.md:4` |
| 5 | DIAPAGO-ABONADOS-ACEITA-NULO | **Decidida** | «espera JUSTIFICATIVA-PAGA-O-PERIODO». Um colaborador, cinco dias com zero sem ata, zero leitor somando. `linhas.md:7` |
| 6 | JUIZ-NOVO-SEM-FRASE-NO-CORTES | **Decidida** | Baixada, selo rc=0 nesta árvore, conforme coleta de 20/12 às 05:48. `x_2_decidido_e_molde.md:8` |
| 7 | CORTES-RECEBIDO-FORA-DA-PAUSA | **Decidida** | Baixada, selo rc=0 nesta árvore, conforme a mesma coleta. `x_2_decidido_e_molde.md:8` |

O pouso informado de BO-ROTULO-FILA-DO-VERIF-C6 corresponde a outra linha, identificada nominalmente no despacho. A abertura de J1 continua [nao verificado]. `x_2_decidido_e_molde.md:11-12` [nao verificado]

## 2. Critério de entrada

A entrada exige defeito existente, alcance medido e impossibilidade de resolver por cadastro ou aviso simples. Com menos de dez colaboradores e sem dinheiro errado exportado, cabe cadastro ou lista ao DP. `CLAUDE.md:233-238`

As sondas usam três unidades:

- Colaboradores distintos.
- Datas distintas e pares colaborador/data distintos.
- Competência obtida por `janela_atual`, respeitando o corte empresarial. Entrega da competência obtida por `competencia_entregue`. `app/ponto/janelas.py:66-76`, `app/folha/export.py:668-708`

A existência de exportação vigente permite identificar exposição financeira. A comprovação de valor divergente exige também a comparação real do TXT. `app/folha/export.py:743-788`, `app/folha/services/vigia_txt.py:120-193`

## 3. A4-PUSH-FILA-DO-VERIF-PB2 [nao verificado]

### Medida disponível

| Mês de criação | App | PWA iOS | Plataforma vazia | Total de chamados |
|---|---:|---:|---:|---:|
| 2026-09 | 55 | 1 | 0 | 56 |
| 2026-10 | 100 | 8 | 2 | 110 |
| 2026-11 | 123 | 12 | 0 | 135 |
| 2026-12 | 81 | 2 | 0 | 83 |
| Total | 359 | 23 | 2 | 384 |

Fonte dos números fornecidos — `x_2_decidido_e_molde.md:21`.

São 153 colaboradores distintos no universo inteiro, dos quais 138 classificados como app, 14 como PWA iOS e um com plataforma vazia. A distinção da porta efetivamente utilizada, os dias ocupados por competência e o dinheiro errado exportado permanecem [nao verificado]. `app/chamados/models.py:54-58`, `app/colaboradores/models.py:389`, `x_2_decidido_e_molde.md:21`

### Medidas e cortes

| Item | Medida da entrada | Corte e destino | Cura estimada |
|---|---|---|---|
| 1.1 API | Zero reaberturas, zero colaboradores | Já decidido. Sem obra | `app/api/views.py:1819-1827` |
| 1.2 Push duplo | Chamados nascidos durante submissões web, cruzados pelo `ausencia_id`. Dias via `dias_da_ausencia` | ≥10 colaboradores atingidos pelo caminho duplicado e defeito estrutural confirmado admite obra. Abaixo disso, aviso ou lista | `app/ponto/views.py:2695-2701`, selo `test_push_diz_a_espera.py` |
| 1.3 Espera manual | Reaberturas por estado auditado e ausências geradas por declaração de falta. Comparação com `ESPERA` | ≥10 colaboradores com mensagem efetivamente incoerente admite obra conjunta com Histórico | `app/ponto/views.py:2704-2706,2741-2744`, `app/chamados/services/materializacao.py:1087-1095` |
| 1.4 Histórico | Colaboradores com formulário editável e histórico, dias da linha do tempo | ≥10 colaboradores com perda efetiva de edição admite obra. População potencial isolada pede investigação | `app/templates/ponto/partials/painel_ausencia.html:145-174,258` |
| 1.5 Selo | Cobertura da mudança do mapa `ESPERA` | Integra a cura de 1.2 e 1.3 quando admitida | `app/ponto/tests/test_push_diz_a_espera.py:21-71` |

**O que a conta não vê:** entrega efetiva das duas notificações, abertura das mensagens pelo DP, conteúdo perdido de formulário e consequências posteriores sobre aprovação ou pagamento. [nao verificado]

## 4. BO-ROTULO-FILA-DO-LAUDO-J1

Colaboradores, dias e dinheiro errado exportado por competência ainda [nao verificado].

| Item | Medida pela autoridade real | Corte e destino | Cura estimada |
|---|---|---|---|
| 3.1 `ec_id` | `_vinculos` e `lista`, contando vínculos presentes nas linhas publicadas e respectivos dias | Limpeza incorporável a uma obra admitida. Defeito funcional independente [nao verificado] | `app/escala/services/cadastro_realidade.py:908-928` |
| 3.2 Data inválida | `ler_lavra` e execução de `lista`, registrando exceção e identificação da lavra | Uma lavra inválida efetivamente derrubando a lista exige medir todos os colaboradores afetados. Com ≥10 e defeito estrutural, obra | `app/ponto/services/esmeril_espelho.py:405-423`, `app/escala/services/cadastro_realidade.py:1136-1138` |
| 3.3 Rótulo datado | Linhas com tarefas datadas, sem avisos cadastrais, confrontadas com `_rotulos_dos_dias_publicados`, `portas_e_dias_da_linha` e `o_que_fazer` | ≥10 colaboradores com omissão relevante da ação admite obra. Abaixo disso, aviso ou lista | `app/folha/retrato_folha.py:580-608,1086-1205` |
| 3.4 C11/C14 + A11 | Pares presentes na `lista`, dono de `dias_na_lista` e vínculo do dia | ≥10 colaboradores com orientação efetivamente conflitante admite obra. Coexistência de causas válidas pede cadastro | `app/escala/services/cadastro_realidade.py:1314-1387` |
| 3.5 Agregada + datada | Coexistência A11 na lista e metadados existentes na lavra | Aviso de medida desconhecida quando faltam metadados. Mudança estrutural depende de demonstrar defeito além do contrato vigente | `app/escala/services/cadastro_realidade.py:1220-1232` |
| 3.6 Frescor | `frescor_dos_retratos` e comparação, na sombra, da fotografia com `montar_linhas` | Aviso de frescor primeiro. ≥10 colaboradores com consequência operacional que o aviso não resolve admite obra | `app/folha/retrato_folha.py:1278-1314,1504-1541` |
| 3.7 Folga regularizada | Aviso gravado, `vinculos_dos_dias`, `defeito_folga_nao_definida`, `lista` e gaveta | Cadastro enquanto persiste o defeito mensal. Aviso de frescor quando regularizado. ≥10 colaboradores com divergência prejudicial persistente admite obra | `app/escala/services/cadastro_realidade.py:644-694`, `app/escala/models.py:1388-1397`, `app/folha/retrato_folha.py:1121-1127` |

**O que a conta não vê:** leitura histórica pelos gestores, duração passada da divergência entre fotografias, consequência de uma orientação seguida pelo DP e produtor histórico de `medido_ate` inválido. [nao verificado]

A lavra do Esmeril utilizada pela lista vem do banco. Sua medida pode rodar na sonda de leitura ordinária. `app/ponto/services/esmeril_espelho.py:405-423`

## 5. A4-HISTORICO-FILA-DO-OPUS

Colaboradores, dias e dinheiro errado exportado por competência ainda [nao verificado].

| Item | Medida pela autoridade real | Corte e destino | Cura estimada |
|---|---|---|---|
| 2.1 Afirmação de anexo | Mesma população das reaberturas de 1.3, destacando estado que aguarda documento | ≥10 colaboradores atingidos admite cura conjunta de ESPERA | `app/ponto/views.py:2730-2744`, `app/ponto/services/dia_decidido.py:146-149` |
| 2.2 Template | Ausências que respondem verdadeiro a `esta_aberta` e falso a `pode_aprovar`, com porta de decisão disponível | ≥10 colaboradores com incoerência relevante admite cura conjunta | `app/ponto/models.py:707-734`, `app/templates/ponto/partials/painel_ausencia.html:320-341` |
| 2.3 Licenças | `linha_do_tempo` e `rotulo_curto`, comparando maternidade e paternidade | ≥10 colaboradores com perda relevante de identificação admite obra de apresentação | `app/ponto/catalogo/ausencias.py:135-136,161-175` |
| 2.4 Emoji | Executar `historico_atestados` e ler `alerta_15dias` produzido pela view | Aviso ou acabamento de apresentação. Defeito operacional independente [nao verificado] | `app/ponto/views.py:3003-3065`, `app/templates/ponto/historico_atestados.html:12` |
| 2.5 Docstring | Divergência documental já localizada | Incorporar à cura correspondente | `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11` |

**O que a conta não vê:** se o usuário abriu o painel, interpretou mal a licença, acreditou que um anexo existia ou tomou decisão financeira influenciada pela apresentação. [nao verificado]

## 6. Sondas prontas

Todos os scripts abaixo destinam-se à execução posterior pela sessão que possui acesso autorizado. Nenhum foi executado sobre produção ou sombra. Resultado de execução [nao verificado].

A leitura de eventos usa a janela de 90 dias do molde. As contagens de dias de ausência usam a autoridade `dias_da_ausencia`, incluindo o período conhecido e limitando períodos indeterminados ao dia da observação. `app/ponto/turnos.py:2922-2938`

Cada bloco registra `completa 1` quando termina ou imprime tipo e localização da exceção. As contagens de colaboradores em competências entregues representam exposição. A atribuição de dinheiro errado a cada defeito permanece [nao verificado].

### Sonda 1 — A4, leitura do banco

Mede o teto do push, a espera nas reaberturas, a materialização, o ramo do painel e o alerta de atestados. As autoridades são `dias_da_ausencia`, `ESPERA`, `estado_inicial`, as propriedades de `Ausencia` e a própria view de histórico. `app/ponto/turnos.py:2922-2938`, `app/ponto/services/dia_decidido.py:146-149`, `app/ponto/services/ausencia.py:1087`, `app/ponto/models.py:707-734`, `app/ponto/views.py:3003-3065`

sonda_a4.py

```python
import datetime as dt
import os
import traceback
from collections import defaultdict
from functools import lru_cache
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection
from django.test import RequestFactory
from django.utils import timezone

from chamados.models import ChamadoColaborador
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto import views
from ponto.janelas import janela_atual
from ponto.models import Ausencia
from ponto.services.ausencia import estado_inicial
from ponto.services.dia_decidido import ESPERA, veredito_do_lancamento
from ponto.turnos import dias_da_ausencia

with connection.cursor() as c:
    c.execute("SET default_transaction_read_only = on")
    c.execute("SET statement_timeout = '30s'")

agora = timezone.now()
hoje = timezone.localdate(agora)
desde = agora - dt.timedelta(days=90)
ini = timezone.localtime(desde).date()
falhas = []


def executar(nome, funcao):
    print(nome)
    try:
        funcao()
    except Exception as e:
        f = traceback.extract_tb(e.__traceback__)[-1]
        print("excecao", type(e).__name__, os.path.basename(f.filename), f.lineno)
        falhas.append(nome)
    else:
        print("completa 1")


@lru_cache(maxsize=None)
def entregue(emp, mes, ano):
    return competencia_entregue(emp, mes, ano)


def dias(a):
    return dias_da_ausencia(
        a.tipo, a.data, a.data_fim, a.data,
        a.data_fim or max(hoje, a.data),
    )


def registrar(balde, a, datas):
    emp = a.colaborador.empresa
    for d in datas:
        _, fim = janela_atual(d, emp)
        balde[(fim.year, fim.month)].add((a.colaborador_id, d, emp.pk))


def imprimir(nome, balde):
    print(nome, "competencias", len(balde))
    for (ano, mes), pares in sorted(balde.items()):
        cols = {cid for cid, _, _ in pares}
        exp = {cid for cid, _, emp in pares if entregue(emp, mes, ano)}
        print(
            ano, mes,
            "colabs", len(cols),
            "dias", len({d for _, d, _ in pares}),
            "colab_dias", len({(cid, d) for cid, d, _ in pares}),
            "ids", sorted(cols),
            "colabs_comp_entregue", len(exp),
            "ids_comp_entregue", sorted(exp),
            "dinheiro_errado", "[nao verificado]",
        )


def ausencias():
    return Ausencia.objects.select_related(
        "colaborador__empresa", "documento_referencia"
    )


def push_teto(): [nao verificado]
    grupos = defaultdict(set)
    total = defaultdict(set)
    faltantes = 0
    qs = ChamadoColaborador.objects.filter(
        modulo_origem="ausencia_colab", criado_em__gte=desde
    ).select_related("colaborador").order_by("pk")

    for ch in qs.iterator(chunk_size=200):
        aid = (ch.contexto_json or {}).get("ausencia_id")
        a = ausencias().filter(pk=aid, colaborador_id=ch.colaborador_id).first()
        if a is None:
            faltantes += 1
            continue
        plataforma = ch.colaborador.plataforma_principal or "vazia"
        registrar(total, a, dias(a))
        for d in dias(a):
            _, fim = janela_atual(d, a.colaborador.empresa)
            grupos[(plataforma, fim.year, fim.month)].add(
                (a.colaborador_id, d)
            )

    print("chamados_sem_ausencia_localizada", faltantes)
    imprimir("1.2_teto_todas_portas", total)
    for (plataforma, ano, mes), pares in sorted(grupos.items()):
        print(
            plataforma, ano, mes,
            "colabs", len({c for c, _ in pares}),
            "dias", len({d for _, d in pares}),
            "colab_dias", len(pares),
        )
    print("porta_web_exata", "[nao verificado]")


def reaberturas():
    por_estado = defaultdict(lambda: defaultdict(set))
    candidatos_dp = defaultdict(set)
    sem_documento_atual = defaultdict(set)
    faltantes = 0

    qs = LogAuditoria.objects.filter(
        modelo="Ausencia",
        acao="editar",
        criado_em__gte=desde,
        valor_antes__status="rejeitada",
        valor_depois__status__in=list(ESPERA),
    ).order_by("pk")

    for log in qs.iterator(chunk_size=200):
        a = ausencias().filter(pk=log.objeto_id).first()
        if a is None:
            faltantes += 1
            continue

        estado = log.valor_depois["status"]
        ESPERA[estado]
        registrar(por_estado[estado], a, dias(a))

        if log.usuario_id and log.usuario_id != a.colaborador.usuario_id:
            registrar(candidatos_dp, a, dias(a))
            raiz = a.documento_referencia or a
            if not raiz.documento:
                registrar(sem_documento_atual, a, dias(a))

    print("auditorias_sem_ausencia", faltantes)
    for estado, grupo in por_estado.items():
        imprimir("1.3_reabertura_" + estado, grupo)
    imprimir("2.1_candidato_ato_DP", candidatos_dp)
    imprimir("2.1_candidato_sem_documento_atual", sem_documento_atual)
    print("porta_e_anexo_no_instante", "[nao verificado]")


def materializacao():
    grupos = defaultdict(lambda: defaultdict(set))
    sem_trilha = 0
    estado_diferente_do_catalogo_atual = 0

    qs = ausencias().filter(
        criado_em__gte=desde,
        chamado_origem__isnull=False,
        descricao__startswith="Declarada pelo colaborador via disputa #",
    ).order_by("pk")

    for a in qs.iterator(chunk_size=200):
        log = LogAuditoria.objects.filter(
            modelo="Ausencia", acao="criar", objeto_id=a.pk
        ).order_by("criado_em", "pk").first()

        atual = estado_inicial(a.tipo, False)[0]
        if log is None:
            sem_trilha += 1
            registrar(grupos["sem_trilha"], a, dias(a))
            continue

        estado = (log.valor_depois or {})["status"]
        if estado != atual:
            estado_diferente_do_catalogo_atual += 1

        ESPERA.get(estado)
        registrar(grupos[estado], a, dias(a))

    print("sem_trilha", sem_trilha)
    print("nascimento_diferente_do_juiz_atual",
          estado_diferente_do_catalogo_atual)
    for estado, grupo in grupos.items():
        imprimir("1.3_materializacao_" + estado, grupo)


def usuario_autorizado():
    for u in get_user_model().objects.filter(is_active=True).iterator(chunk_size=100):
        if views.pode_ver_ausencias(u) and views.pode_decidir_ausencias(u):
            return u
    raise RuntimeError("sem perfil autorizado para medir painel")


def painel():
    usuario_autorizado()
    grupo = defaultdict(set)
    qs = ausencias().filter(status__in=list(ESPERA)).order_by("pk")

    for a in qs.iterator(chunk_size=200):
        if a.esta_aberta and not a.pode_aprovar:
            ESPERA[a.status]
            veredito_do_lancamento(a)
            registrar(grupo, a, dias(a))

    imprimir("2.2_ramo_espera_documento", grupo)


def emoji():
    usuario = usuario_autorizado()
    grupo = defaultdict(set)
    perfis_com_alerta = set()

    universo = Ausencia.objects.filter(
        status="aprovada", data__year=hoje.year
    ).order_by().values_list("colaborador_id", flat=True).distinct()

    for cid in universo.iterator(chunk_size=200):
        req = RequestFactory().get(
            "/ponto/ausencias/atestados/", {"ano": hoje.year}
        )
        req.user = usuario

        with patch("ponto.views.render", side_effect=lambda r, t, ctx: ctx):
            ctx = views.historico_atestados(req, cid)

        if not isinstance(ctx, dict):
            raise RuntimeError("view nao devolveu contexto")

        if ctx["alerta_15dias"]:
            perfis_com_alerta.add(cid)
            for a in ctx["atestados"]:
                registrar(
                    grupo, a,
                    dias_da_ausencia(
                        a.tipo, a.data, a.data_fim,
                        dt.date(hoje.year, 1, 1), hoje,
                    ),
                )

    print("perfis_com_alerta", len(perfis_com_alerta))
    imprimir("2.4_historicos_com_emoji", grupo)


executar("A4_1.2", push_teto) [nao verificado]
executar("A4_1.3_e_2.1_reaberturas", reaberturas)
executar("A4_1.3_materializacao", materializacao)
executar("A4_2.2", painel)
executar("A4_2.4", emoji)

if falhas:
    raise SystemExit(1)
```

**Limite específico:** a trilha da criação registra tipo, data, status e chamado de origem. A trilha da transição registra estados anterior e posterior. A identificação exata da porta e a existência do documento naquele instante continuam [nao verificado]. `app/ponto/services/ausencia.py:732-740,1182-1185`

### Sonda 2 — HOST — porta web e histórico com media real

A rota web é `/ponto/ausencias/submeter/`. O log de acesso registra ID do colaborador, método, URL, código HTTP e duração. Isso permite pareamento temporal com o nascimento do chamado. `app/config/urls.py:29`, `app/ponto/urls.py:66`, `app/gunicorn.conf.py:46-49`

A linha do tempo consulta o conteúdo do documento por `tipo_real`. O próprio modelo pode devolver `None` diante de falha de abertura. Por isso a medida do histórico roda com media real e verifica a leitura do documento. `app/ponto/services/dia_decidido.py:656-669`, `app/ponto/models.py:860-872`

Comando de execução no host, a partir da raiz de produção, com `SONDA_ARVORE` apontando para o `app` da cópia e `SONDA_HOST` apontando para o arquivo da sonda:

```bash
set -o pipefail

RAIZ_PROD="$(pwd)"
MEDIA_HOST="$(docker inspect saas_ui --format '{{range .Mounts}}{{if eq .Destination "/app/media"}}{{.Source}}{{end}}{{end}}')"

if [ -z "$MEDIA_HOST" ]; then
    APP_HOST="$(docker inspect saas_ui --format '{{range .Mounts}}{{if eq .Destination "/app"}}{{.Source}}{{end}}{{end}}')"
    test -n "$APP_HOST" || exit 1
    MEDIA_HOST="$APP_HOST/media"
fi

test -d "$MEDIA_HOST" || exit 1
test -f "$SONDA_HOST" || exit 1
test -f "$SONDA_ARVORE/manage.py" || exit 1
test -r "$RAIZ_PROD/logs/.env_leitor" || exit 1

docker logs --timestamps --since 2160h saas_ui 2>&1 |
docker run --rm -i --network sonda_leitura \
    --env-file "$RAIZ_PROD/logs/.env_leitor" \
 

[truncado em 20000 de 46871 caracteres]

## 20/12 07:51 · sessao e10849263693 · - · - · origem=Ronald (tmux)

- B6 e B7 medem projeções da candidata. Os zeros não dependem de atas gravadas, porém os predicados estreitos e as 524 lacunas de projeção impedem concluir ausência absoluta. Anexos x_3 e x_5.
- B6 é regressão de consumo. O P0 cadastral nasce de `app/ponto/juiz_batida.py:262,342` e `app/escala/utils.py:2495`. A10 trata ausência de vigência por convenção importada, enquanto E1c determina limite literal e proíbe `continue`. `app/ponto/tests/test_o280_bateria_da_lei.py:3970`, `app/docs/PROMPTS.md:3148`, `app/docs/BACKLOG.md:2350`.
- B6: cadastro 07–12, duração300, E07/S13, janela desligada, trabalho normal. P0, T60, I0, N0, HE60 publicada pelo motor e HE0 nos leitores. A regra explícita que imponha HE0 nesse cadastro válido permanece [nao verificado]. Consumir a publicação existente evita alterar o motor. Uma guarda nova nele **PRECISA DE !**. `app/ponto/motor_calculo_v2.py:3881–3905`, `CLAUDE.md:119,191`, `app/docs/CORTES.md:767`.
- B7: mesmo cadastro, feriado fora da folga, janela ativa, sem autorização. T/I/HE/N zero, pendência60. Retirar a decisão anterior ao bloqueio da contribuição pagável em `app/ponto/calculador/alimentacao.py::segmentos_do_motor`, usando o colapso e a lista publicada pelo motor. Preservar a inclusão do dia bloqueado e a composição de créditos. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1693–1712`, `app/ponto/calculador/alimentacao.py:106–108,168–175,581–589,635–646`.
- Ambas regressões precisam desaparecer antes do pouso, mesmo com alcance zero. Casuísmo cadastral segue origem/lista DP, e a decisão geral sobre limite comercial tem obra própria E1c. `CLAUDE.md:162–179,233–238`, `app/docs/BACKLOG.md:2350`.

## 20/12 07:50 · sessao 06f3314b7993 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado | proximo: conferir a publicacao CxR das pausas e reduzir o escopo da obra | onde: app/ponto/motor_calculo_v2.py:3013

# ATA-X-TURNO-PAUSA — LEI-PELO-CODEX

Referências a x_1 usam a numeração do anexo fornecido, começando em `sonda_leitura`. Para os textos presentes em x_3, prevalecem as linhas da árvore viva informadas pelo usuário. Conferência independente em produção [nao verificado].

## 1. Lei vigente por degrau

### Precedência dos textos

| Data | Texto | Efeito vigente |
|---|---|---|
| 26/09 | L-084, `app/docs/LEIS.md:118` | Ambas as pontas externas do turno a mais de 180 minutos dos respectivos marcos caracterizam CADASTRO x REALIDADE. |
| 27/10, 10:3x | ATA-PAUSA-ORDEM, `app/docs/PROMPTS.md:1527` | A ata lê o juiz do par, sem limite próprio. Pausa deslocada mais de três horas vai à CxR. |
| 27/10, 15:5x | ATA-PAUSA-NO-MOTOR, `app/docs/CORTES.md:520` | Especifica as duas pontas da pausa, publicação pelo motor, causa identificada e dinheiro igual. |
| 28/10, 21:3x | JUIZ-DO-PAR-CURA-NA-FONTE, `app/docs/PROMPTS.md:1598` | O papel do juiz entra pelo `_match_marcos`. |
| 08/11, 11:1x | TRES-DO-TOPO-1109, `app/docs/PROMPTS.md:1984` | A ocupação é lida pelo juiz existente. Mantém a obrigação da publicação CxR. |
| 11/11, 09:19 | F4-PAR-PELA-CELULA, `app/docs/PROMPTS.md:2095` | O par cadastrado vem dos marcos soberanos da célula. Ausência de marco pertence ao cadastro. |
| 17/11, 18:00 | Corte D1, `app/docs/CORTES.md:664` da cópia | Texto expressamente substituído. |
| 17/11, 19:50 | RESPOSTAS-1711-1950, `app/docs/CORTES.md:674` | Preserva a comparação anterior da guarda e introduz uma exceção cumulativa, aplicável aos dois ramos. |
| 18/12, 11:42 | INTERVALO-PERGUNTA-A-L084-1812-1145, `app/docs/PROMPTS.md:3996` | Em dia L-084, a pausa pré-assinalada segue o resultado da main e o dia vai à CxR. |

**O corte decisivo é RESPOSTAS-1711-1950.** Sua unidade literal é a batida casada a um marco pelo casador. Manda conservar a comparação anterior e estabelece uma única exceção, cumulativa:

- Distância do próprio marco ≤ 90 minutos.
- Distância da batida dona do marco vizinho > 15 minutos.

O texto determina expressamente sua aplicação nos dois ramos. A exceção está implementada em `app/escala/utils.py:515-521`, com as constantes de `app/escala/regua_defesa.py:387` e `app/escala/orfa_classe.py:16`. (`app/docs/CORTES.md:674`, 17/11)

A ordem de 27/10 governa a leitura do juiz pela ata. O corte posterior de 17/11 governa especificamente quando o próprio casador desfaz uma atribuição. A obrigação de publicar pausas com ambas as pontas a mais de três horas continua vigente. (`app/docs/PROMPTS.md:1527`, `app/docs/CORTES.md:674`, `app/docs/CORTES.md:520`)

### Degraus medidos e decisão

| Degrau | Dias | O que a lei manda |
|---|---:|---|
| 1 — Sem turno do juiz no casador | 1 | CxR, pois a FORMA registra ambas as pontas da pausa >180 min. A causa da ausência do turno na entrada do casador permanece [nao verificado]. |
| 2 — L-084 desligou o papel | 26 | CxR pelo deslocamento do turno inteiro. |
| 3 — DP, batida >90, dona >15 | 5 | A retirada é compatível com a guarda. Nos dois dias com ambas as pontas da pausa >180, deve haver também CxR. |
| 3 — DP, batida ≤90, dona ≤15 | 1 | A exceção cumulativa falha. A batida pode permanecer órfã pela guarda vigente. |
| 3 — Papel, batida >90, dona >15 | 165 | A retirada é compatível com a guarda. Nos 57 dias com ambas as pontas da pausa >180, deve haver também CxR. |
| 3 — Papel, batida >90, dona ≤15 | 3 | A exceção cumulativa falha. A batida pode permanecer órfã pela guarda vigente. |
| **Total** | **201** | |

Fontes da medida e da decisão: `x_1_decomposicao.txt:17-44`, `app/docs/LEIS.md:118` (26/09), `app/docs/CORTES.md:520` (27/10), `app/docs/CORTES.md:674` (17/11).

A guarda julga cada batida. Uma ou ambas podem acabar órfãs, conforme a comparação com as ocupantes dos marcos vizinhos. O código realiza essa comparação depois de sentar os pares no ramo papel e também depois da atribuição por DP. (`app/escala/utils.py:583-595`, `app/escala/utils.py:672-688`)

### A faixa acima de 90 minutos

A lei responde inclusive essa faixa. Ainda que a dona esteja a mais de 15 minutos, uma batida situada a mais de 90 minutos do marco que lhe foi atribuído fica fora da exceção de 17/11. Sentar indiscriminadamente as duas pernas contrariaria a comparação que o corte manda preservar. (`app/docs/CORTES.md:674`, 17/11)

Há uma ressalva de medição. Dois dias classificados no degrau DP acima de 90 aparecem na tabela FORMA com as duas pontas da pausa até 90 minutos. A equivalência entre os marcos usados nas duas medições e a correção da atribuição anterior à guarda são [nao verificado]. (`x_1_decomposicao.txt:21-22`, `x_1_decomposicao.txt:34-35`)

Não há lacuna de lei demonstrada para os degraus medidos. Há uma questão factual sobre a alimentação e atribuição anterior à guarda nesses casos. (`app/docs/CORTES.md:674`, `app/docs/PROMPTS.md:1598`)

## 2. Classificação e dono pela L-099

| Degrau | Classificação | Dono |
|---|---|---|
| 1 | Cadastro incoerente quanto à pausa. Possível defeito na alimentação do turno [nao verificado]. | CADASTRO. ESTRUTURA condicionada à comprovação da falha de alimentação. |
| 2 | Cadastro que não descreve o turno. | CADASTRO. |
| 3, DP ou papel, >90 e dona >15 | Comportamento previsto pela guarda. | Sem divergência estrutural demonstrada na retirada. |
| 3, DP ≤90 e dona ≤15 | Comportamento previsto pela guarda. | Sem divergência estrutural demonstrada. |
| 3, papel >90 e dona ≤15 | Comportamento previsto pela guarda. | Sem divergência estrutural demonstrada. |
| Pausa com ambas as pontas >180 sem publicação correspondente | Defeito do produtor de CxR, condicionado à ausência de explicação equivalente. | ESTRUTURA. A correção da escala pertence a CADASTRO. |

Fundamento: L-099, corte de 02/10 numerado em 03/10, `app/docs/LEIS.md:124`, e os cortes de 27/10 e 17/11, `app/docs/CORTES.md:520`, `app/docs/CORTES.md:674`.

O degrau 1 precisa distinguir a primeira consulta ao juiz, o seletor que exige exatamente um turno fechado e a consulta posterior realizada com a ata provisória. A causa concreta daquele dia não foi fornecida. (`app/escala/utils.py:1599-1603`, `app/escala/utils.py:1734-1744`, `app/escala/utils.py:2038-2049`, [nao verificado])

## 3. O código publica na CxR a pausa acima de três horas?

**A publicação específica da pausa está ausente na cópia.** O motor possui a comparação de 180 minutos para duas pontas e produtores de CxR, mas falta a operação que compare conjuntamente a ida e a volta da mesma pausa reconhecida pelo juiz com seus respectivos marcos. (`app/ponto/motor_calculo_v2.py:1782-1813`, `app/ponto/motor_calculo_v2.py:2184-2258`, `app/ponto/motor_calculo_v2.py:3339-3374`)

### Quem escreve

| Função | Publicação atual |
|---|---|
| `_cadastro_nao_descreve` | Predicado das duas distâncias absolutas >180 min. `app/ponto/motor_calculo_v2.py:2184-2199` |
| `_janela_do_dia` | CxR pelas pontas externas, causa `l084_do_dia`. `app/ponto/motor_calculo_v2.py:1782-1813` |
| `_acusa_cadastro_x_realidade` | Escrita das acusações da janela de HE. `app/ponto/motor_calculo_v2.py:1839-1857` |
| `aplicar_tolerancia` | Acusação genérica pelas pontas do período trabalhado. `app/ponto/motor_calculo_v2.py:2241-2258` |
| Motor mensal | Publica a coleção em `resultado.dias_cadastro_x_realidade`. `app/ponto/motor_calculo_v2.py:3013` |

A Zona 5 compara períodos trabalhados E→S. Uma acusação genérica pode ocorrer no mesmo dia, inclusive por um período interno, mas sua presença e equivalência à explicação da pausa medida em x_1 são [nao verificado]. (`app/ponto/motor_calculo_v2.py:3353-3374`)

### Quem lê

- `app/ponto/services/cxr_na_lista.py:79-104` lê os itens publicados pelo motor, agrupando-os por dia e causa.
- `app/escala/services/cadastro_realidade.py:447-466` consome a publicação na lista C12.
- `app/ponto/management/commands/e6_oraculo.py:170` utiliza a acusação na atribuição do dono.

### Texto que exige a publicação

O aval ATA-PAUSA-NO-MOTOR, de 27/10, determina o acusador no próprio motor e exige os dez turnos históricos explicados por causa `l084_pausa` ou motivo nomeado por turno, com dinheiro igual na frota. O aval de 08/11 reafirma expressamente essa condição. (`app/docs/CORTES.md:520`, `app/docs/PROMPTS.md:1984`)

## 4. ENTRADA-DE-OBRA refeita com x_1

### Desconto dos degraus

| Competência | Colabs vivos | Dias vivos | Guarda vigente | Cadastro L-084 | Alimentação a esclarecer | Defeito de lâmpada comprovado |
|---|---:|---:|---:|---:|---:|---:|
| 09 exportada | 23 | 48 | 48 | 0 | 0 | 0 |
| 10 aberta | 21 | 41 | 33 | 8 | 0 | 0 |
| 11 aberta | 13 | 44 | 32 | 11 | 1 | 0 |
| 12 aberta | 17 | 68 | 61 | 7 | 0 | 0 |
| **Total** | **49 distintos** | **201** | **174** | **26** | **1** | **0** |

Fonte e aritmética: `x_1_decomposicao.txt:4-7`, `x_1_decomposicao.txt:15-30`. Classificação pela `app/docs/CORTES.md:674` e pela L-084, `app/docs/LEIS.md:118`.

**O saldo demonstrado do defeito de retirada pela guarda é zero.** O saldo a esclarecer pela alimentação do casador é um colaborador e um dia de novembro, já pertencente à classe de pausa acima de três horas. (`x_1_decomposicao.txt:17`, `x_1_decomposicao.txt:31`, `app/docs/CORTES.md:674`)

### Saldo distinto de publicação CxR

| Origem | Dias com ambas as pontas da pausa >180 |
|---|---:|
| Degrau 1 | 1 |
| Degrau 2 | 26 |
| Degrau 3, DP | 2 |
| Degrau 3, papel | 57 |
| **Total** | **86** |
| **Fora do degrau 2** | **60** |

Fonte: `x_1_decomposicao.txt:31-44`.

Os 60 dias fora do degrau 2 envolvem entre **16 e 27 colaboradores distintos**, pelos limites de união das contagens fornecidas nas FORMAS. Quantos desses dias já aparecem na CxR com explicação equivalente é [nao verificado]. (`x_1_decomposicao.txt:31`, `x_1_decomposicao.txt:36-37`, `x_1_decomposicao.txt:40-41`)

A tabela FORMA não contém competência. É possível obter apenas os seguintes limites para candidatos à publicação, fora do degrau 2, cruzando as contagens acumuladas dos ramos com as mensais.

| Competência | Colabs candidatos, limites | Dias candidatos, limites | Ausências efetivas da CxR |
|---|---:|---:|---|
| 09 | 1–23 | 1–45 | [nao verificado] |
| 10 | 0–19 | 0–32 | [nao verificado] |
| 11 | 1–12 | 1–32 | [nao verificado] |
| 12 | 0–14 | 0–57 | [nao verificado] |

Limites aritméticos derivados de `x_1_decomposicao.txt:17-30` e `x_1_decomposicao.txt:31-44`. Os máximos mensais não são simultâneos.

Os 44 dias somente de ata velha ficam fora dos 201 vivos. Seu eventual impacto sobre dinheiro ou perguntas permanece [nao verificado]. (`x_1_decomposicao.txt:12-16`)

### As quatro perguntas da entrada

1. **Já faz?** A guarda já realiza o corte vigente. A classe específica de CxR da pausa ainda carece de produtor. (`app/escala/utils.py:515-521`, `app/ponto/motor_calculo_v2.py:1839-1857`, `app/docs/CORTES.md:520`)

2. **Quanto afeta?** Zero defeito de retirada comprovado, um dia de alimentação a esclarecer e 60 candidatos à publicação específica fora do L-084 externo. Falta a incidência efetiva da ausência na CxR, por competência. (`x_1_decomposicao.txt:17-44`)

3. **Cabe na origem?** Os dias de cadastro seguem para correção ou validação do cadastro pela origem e lista do admin. A inconsistência da publicação cabe no escritor existente do motor. A MENOS-E-MAIS determina validação e aviso simples antes de mecanismo novo. (`CLAUDE.md:175-179`, corte de 11/12, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:520`)

4. **Depende de juiz em obra?** Sim, caso a publicação consuma o turno, seu dia e os marcos pela entrada que a DIA-DA-BATIDA-JUIZ-UNICO está unificando. O corte de 19/12, 15:57, manda incorporar essa intervenção como fatia da dona. (`app/docs/CORTES.md:842-855`, `app/docs/BACKLOG.md:2553`)

**Destino pela entrada:**

- Retirada pela guarda: reduzir o escopo da obra.
- Cadastro incoerente: validação na origem e lista do admin.
- Diferença financeira exportada, quando demonstrada: lista ao DP.
- Publicação específica da pausa: conferir a ausência efetiva na CxR e aplicar o critério de entrada à classe estrutural, como fatia da dona do juiz.

Fundamento: ENTRADA-DE-OBRA de 11/12, `CLAUDE.md:233-238`, LACO-MEDE-IMPACTO de 17/12, `app/docs/CORTES.md:744`, e ENTRADA-E-LACO-POR-CLASSE de 19/12, `app/docs/CORTES.md:854-858`.

## 5. Menor cura na origem e controles

### Arquivos e funções

| Origem | Cura delimitada pela lei |
|---|---|
| `app/ponto/motor_calculo_v2.py:1839` — `_acusa_cadastro_x_realidade` | Publicar a causa específica da pausa pela coleção existente, lendo o par e seus marcos pela autoridade da casa. |
| `app/ponto/motor_calculo_v2.py:2186` — `_cadastro_nao_descreve` | Reaproveitar o predicado das duas distâncias. |
| `app/escala/utils.py:450` — `_papeis_do_turno` | Conferir a alimentação do único caso do degrau 1, cuja causa permanece [nao verificado]. |
| `app/escala/utils.py:400` — `marco_ocupado_pela_batida` | Preservar a leitura da ocupação pelo casador, conforme o aval de 08/11. |

Fundamento: L-001, L-002 e L-007, de 23/09, `app/docs/LEIS.md:59-65`, ATA-PAUSA-NO-MOTOR, `app/docs/CORTES.md:520`, e `app/docs/PROMPTS.md:1984`.

### Rubricas com superfície financeira

Uma intervenção no casador tem alcance financeiro direto. A publicação isolada da causa CxR tem como condição histórica dinheiro igual. (`app/docs/PROMPTS.md:1598`, `app/docs/CORTES.md:520`)

| Rubrica | Leitor |
|---|---|
| Atraso e saída antecipada | Zona 5, que chama `_match_marcos` para escolher marcos e julgar pontualidade. `app/ponto/motor_calculo_v2.py:3353-3374` |
| Realizado e intrajornada | `_periodos_pelo_marco`, que pode adotar períodos e intervalos a partir da ata. `app/ponto/motor_calculo_v2.py:664-752` |
| Noturno | Consumo dos períodos e intervalos. `app/ponto/motor_calculo_v2.py:1114-1139` |
| Retenção do colaborador | Leitura do protesto, veredito e exceção do furo exclusivamente de intervalo. `app/folha/export.py:1325-1353`, `app/folha/export.py:1483-1486` |

Minutos ou valores efetivamente movidos em x_1 [nao verificado].

### Competência exportada

A L-092, de 27/09, estabelece a Pauta DP com os dois valores. A L-113, de 07/10, modificou a regra geral de recálculo, posteriormente delimitada pelo corte de 25/11, que preserva a guarda específica de setembro. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:160-161`)

Para 09/2026, cabe comparação em memória, hash do gravado, preservação de TXT, fechamento e DiaPago, e envio da diferença demonstrada à Pauta DP. Para as abertas, eventual reconstrução das projeções segue a porta, DIFF anterior e reversão, conforme L-121 de 27/10. (`app/docs/PROMPTS.md:1598`, `app/ponto/services/fechamento.py:22-55`, `app/docs/LEIS.md:144`)

### RED exigidos pela regra

| Caso | Resposta exigida |
|---|---|
| 11:31 na régua 07–11–12–19 | Ocupa o marco pela exceção vigente. |
| 12:29 na régua 08–12–13–17 | Ocupa o marco pela exceção vigente. |
| Mutantes removendo a condição dos 90 ou dos 15 minutos | Ambos devem falhar. |
| 11:29, rajada de 11/07 e três selos existentes | Preservar os resultados determinados pelo corte. |
| Pausa com ambas as pontas >180 min | CxR com causa identificada, dinheiro igual. |
| Dia L-084 pelas pontas externas | CxR pelo turno inteiro, com horas trabalhadas preservadas. |
| Meia pausa realmente ausente | Pergunta legítima e aplicação da L-033. |
| Ocupação da pausa | Fixture contra a resposta do juiz existente. |

Fundamento: `app/docs/CORTES.md:674` (17/11), `app/docs/CORTES.md:520` (27/10), `app/docs/LEIS.md:118` (26/09), `app/docs/LEIS.md:83` (25/09), `app/docs/PROMPTS.md:1984` (08/11).

A condição específica de 10/10 do aval de outubro continua registrada. Os 86 dias da medida nova exigem explicação pela mesma regra. A execução dos RED e o DIFF financeiro [nao verificado]. (`app/docs/CORTES.md:520`, `x_1_decomposicao.txt:31-44`)

## 6. Cruzamentos com obras em andamento

| Obra | Cruzamento demonstrável |
|---|---|
| ABONO-LE-O-CATALOGO | O registro de 19/12 comprova arquivo comum com PAR-NAO-ADJACENTE. O tratamento de ausências do builder passa por `_marcar_ausencias`. Alteração direta em `_match_marcos` ou `_papeis_do_turno` [nao verificado]. `app/docs/BACKLOG.md:1372`, `app/escala/utils.py:1274`, `app/escala/utils.py:1996` |
| O50-CELULA-APOS-DESLIGAMENTO | Os registros de 17 e 19/12 identificam geração, regeneração e consulta ao juiz de desligamento pelas portas da célula. Cruzamento funcional com o casador [nao verificado]. `app/docs/RELATO.md:10169`, `app/docs/RELATO.md:10200`, `app/docs/RELATO.md:1814` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | O corte de 18/12 transfere a decisão da pausa não batida para `periodos_do_dia`. O registro de 19/12 identifica alterações no previsto dentro do builder da grade. Haverá cruzamento se a intervenção alcançar esse builder. Alteração direta da guarda ou da alimentação do papel [nao verificado]. `app/docs/CORTES.md:794`, `app/docs/RELATO.md:1704`, `app/escala/utils.py:1784` |

A publicação restrita ao escritor de CxR reduz a superfície de colisão com essas três obras. A dependência da entrada única do juiz pertence à DIA-DA-BATIDA-JUIZ-UNICO, conforme o corte de 19/12. (`app/docs/CORTES.md:520`, `app/docs/CORTES.md:842-855`)

DECIDIDO PELA LEI app/docs/CORTES.md:674 e app/docs/CORTES.md:520: conservar a guarda vigente nos dois ramos, reduzir o escopo da ata e cumprir a publicação CxR das pausas com ambas as pontas acima de três horas pelo escritor existente do motor.

## 20/12 07:50 · sessao 69e638d55c7d · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: medir e completar a publicacao da pausa em Cadastro x Realidade por competencia | onde: app/ponto/motor_calculo_v2.py:1839

# ATA-X-TURNO-PAUSA — LEI-PELO-CODEX

## 1. Lei vigente e precedência

A guarda dos marcos permanece vigente, inclusive quando a batida está a mais de 90 minutos do marco que ocupa. O corte posterior preserva expressamente a comparação antiga nos dois ramos do casador. A pausa com ambas as pontas a mais de 180 minutos tem destino próprio em Cadastro x Realidade (CxR). (`app/docs/PROMPTS.md:2494`, 17/11; `app/docs/PROMPTS.md:1527`, 27/10)

### Textos que decidem

| Texto e data | Alcance literal |
|---|---|
| L-032, 25/09 | A batida de intervalo dentro do envelope pertence ao intervalo. (`app/docs/LEIS.md:82`) |
| L-084, 26/09, ~23:5x | Ambas as pontas **externas do turno** a mais de 180 minutos caracterizam cadastro que não descreve o dia. Horas trabalhadas contam normalmente. (`app/docs/LEIS.md:118`) |
| ATA-PAUSA-ORDEM, 27/10, 10:3x | A ata lê o juiz do par, sem limite próprio. Pausa >3 h encaminhada a CxR antes do pouso. (`app/docs/PROMPTS.md:1527`, x_3 vivo) |
| ATA-PAUSA-NO-MOTOR, 27/10, 15:5x | Os dez turnos históricos com ambas as pontas da pausa >3 h precisam ser explicados por `l084_pausa` ou motivo nomeado por turno. Dinheiro igual no DIFF. (`app/docs/PROMPTS.md:1552`, `app/docs/CORTES.md:518` da cópia) |
| JUIZ-DO-PAR-CURA-NA-FONTE, 28/10, 21:3x | O papel do juiz entra por `_match_marcos`, com impacto do motor medido por rubrica. (`app/docs/PROMPTS.md:1598`) |
| Aval de 08/11, 11:1x | A ocupação vem do juiz existente. O bloco METADE PAUSA deixa de derivar. Continua a condição 10/10 e dinheiro igual. (`app/docs/PROMPTS.md:1984`, x_3 vivo) |
| F4-PAR-PELA-CELULA, 11/11, 09:19 | O par cadastrado vem dos marcos da célula. Ausência de marco de pausa pertence ao cadastro. (`app/docs/PROMPTS.md:2095`, x_3 vivo) |
| D1, 17/11, 18:00 | Redação substituída integralmente pelo corte das 19:50. (`app/docs/CORTES.md:253`, `:664` da cópia) |
| RESPOSTAS-1711-1950, 17/11, 19:50 | Comparação antiga inteira. Uma exceção cumulativa, distância ao próprio marco ≤90 **e** distância à dona vizinha >15 minutos. Vale nos dois ramos. (`app/docs/PROMPTS.md:2494`, `app/docs/CORTES.md:672` da cópia) |
| INTERVALO-PERGUNTA-A-L084, 18/12, 11:42 | Em dia L-084, a pausa pré-assinalada deixa de descontar pelo cadastro. Dia encaminhado a CxR. A ATA-X-TURNO-PAUSA recebe a classe como registro. (`app/docs/PROMPTS.md:3996`, x_3 vivo) |

**Conferência das referências vivas.** x_3 mostra que `CORTES.md:518` e `:672` atualmente contêm outros cortes. Os textos dos dois avais estão na cópia e são corroborados por `PROMPTS.md:1552` e `:2494`. Sua localização atual no CORTES vivo permanece [nao verificado].

### Qual texto prevalece

O aval de 27/10 governa a atribuição inicial do papel da pausa. O corte de 17/11, posterior e específico sobre a retirada de uma batida já casada, governa a guarda após essa atribuição. O BACKLOG registra expressamente que o objeto dessa correção era o casador desfazer o papel do par, deixando marco vazio e órfã. (`app/docs/PROMPTS.md:1527`, `:2494`; `app/docs/BACKLOG.md:2888`, registro de 17/11, pouso registrado em 11/12)

Portanto, a redação das 18:00, que originalmente condicionava a retirada à combinação de >90 e ≤15 minutos, perdeu vigência. A redação das 19:50 preserva toda a comparação anterior. A proteção exige simultaneamente as duas condições. (`app/docs/CORTES.md:664`, `:672` da cópia)

A obrigação de CxR continua incidindo sobre as duas pontas da pausa acima de 180 minutos. O aval posterior de 08/11 mantém expressamente essa condição de publicação. (`app/docs/PROMPTS.md:1984`)

**Não há lacuna de lei para a guarda já demonstrada em x_1.** Há resposta expressa para o casamento, para a disputa posterior entre batidas e para o destino da pausa deslocada. (`app/docs/PROMPTS.md:1527`, `:2494`; `app/docs/BACKLOG.md:2888`)

## 2. Decisão por degrau e dono pela L-099

A L-099, corte de 02/10, 22:5x, numerada em 03/10, determina que somente ESTRUTURA vira fatia de código. CADASTRO e BATIDA seguem para a lista do administrador. (`app/docs/LEIS.md:124`)

| Degrau de x_1 | Dias | Resposta pela lei | Dono |
|---|---:|---|---|
| 1 — sem turno do juiz no casador | 1 | CxR, pois ambas as pontas da pausa estão >180. | CADASTRO quanto ao deslocamento. Causa da ausência do turno no casador [nao verificado]. |
| 2 — L-084 desligou o papel | 26 | CxR pelo deslocamento das pontas externas do turno. | CADASTRO. |
| 3 — DP, batida >90, dona >15 | 5 | 2 dias CxR. Nos outros 3, a guarda pode retirar a batida. | 2 CADASTRO, 3 comportamento previsto pela guarda. |
| 3 — DP, batida ≤90, dona ≤15 | 1 | Órfã pela guarda vigente. | Comportamento previsto. |
| 3 — papel, batida >90, dona >15 | 165 | 57 dias CxR. Nos outros 108, prevalece a guarda. | 57 CADASTRO, 108 comportamento previsto. |
| 3 — papel, batida >90, dona ≤15 | 3 | Órfã pela guarda vigente. | Comportamento previsto. |
| **Total** | **201** | **86 CxR e 115 abrangidos pela guarda** | |

Fontes dos quantitativos e das formas: `x_1_decomposicao.txt:17-44`, anexo de 20/12. Fundamento: `app/docs/LEIS.md:118`, `:124`; `app/docs/PROMPTS.md:1527`, `:2494`, `:3996`.

### Particularidades que importam

- **Batida >90 e dona >15.** A condição dos 15 minutos, sozinha, é insuficiente para proteger a batida. O corte corrigido exige também a condição dos 90 minutos. (`app/docs/PROMPTS.md:2494`; `app/escala/utils.py:515-521`)
- **Batida ≤90 e dona ≤15.** A exceção igualmente falha, por faltar a separação superior a 15 minutos. (`app/escala/utils.py:515-521`)
- **Ramo DP.** Os dois dias classificados como batida >90 cuja FORMA informa ambas as pontas nominais ≤90 merecem conferência da atribuição anterior à guarda. A distância ao marco efetivamente casado governa a proteção. Um erro anterior de atribuição permanece [nao verificado]. (`x_1_decomposicao.txt:34-35`; `app/escala/utils.py:672-688`)
- **Quantidade de órfãs.** A guarda opera por batida. Pode produzir duas órfãs quando ambas satisfazem sua condição de retirada. (`app/escala/utils.py:588-594`, `:681-688`)

Nenhuma linha de DEGRAU demonstra a combinação protegida de batida ≤90 e dona >15. (`x_1_decomposicao.txt:17-30`)

## 3. O código publica a pausa >3 h em CxR?

**Falta a publicação específica da pausa deslocada na cópia.** O escritor e a lista já existem no motor. (`app/ponto/motor_calculo_v2.py:1839-1858`, `:3013`)

| Situação | Código encontrado |
|---|---|
| L-084 das pontas externas | `app/ponto/motor_calculo_v2.py:1790-1812`, causa `l084_do_dia`. |
| Predicado das duas distâncias >180 | `MotorBase._cadastro_nao_descreve`, `app/ponto/motor_calculo_v2.py:2184-2199`. |
| Pontualidade que acusa L-084 | `app/ponto/motor_calculo_v2.py:2241-2256`. |
| Publicação de extrapolação da janela HE | `_acusa_cadastro_x_realidade`, `app/ponto/motor_calculo_v2.py:1839-1858`, chamado em `:1896` e `:1942`. |
| Resultado publicado | `ResultadoMes.dias_cadastro_x_realidade`, `app/ponto/motor_calculo_v2.py:3013`. |
| Leitor e lavra da lista | `app/ponto/services/cxr_na_lista.py:78-86`, `:141-162`. |
| Consumidor da tela CxR | `app/escala/services/cadastro_realidade.py:447-466`, `:1108-1114`. |

A dependência já está declarada no BACKLOG desde 08/11. O acusador `l084_pausa` existia na raia histórica e os sete dias de col841 aguardavam o pouso da ATA-X-TURNO-PAUSA. (`app/docs/BACKLOG.md:940`)

A obrigação vem do ATA-PAUSA-NO-MOTOR, de 27/10, reafirmado em 08/11. O aval exige a publicação de `l084_pausa` ou motivo nomeado por turno, juntamente com igualdade financeira. (`app/docs/CORTES.md:518` da cópia; `app/docs/PROMPTS.md:1552`, `:1984`)

A existência de publicação incidental desses dias por outro caminho do motor permanece [nao verificado].

**Dono da falta de publicação: ESTRUTURA. Dono do cadastro deslocado: CADASTRO.** (`app/docs/LEIS.md:124`, 02/10)

## 4. ENTRADA-DE-OBRA novamente

### 4.1. Descontando comportamento previsto e cadastro

| Competência | Vivo na grade | Defeito demonstrado de retirada pela guarda |
|---|---:|---:|
| 09 exportada | 23 colabs / 48 dias | 0 colabs / 0 dias |
| 10 aberta | 21 colabs / 41 dias | 0 colabs / 0 dias |
| 11 aberta | 13 colabs / 44 dias | 0 colabs / 0 dias |
| 12 aberta | 17 colabs / 68 dias | 0 colabs / 0 dias |
| **Total distinto** | **49 colabs / 201 dias** | **0 colabs / 0 dias** |

Fonte: `x_1_decomposicao.txt:4-7`, `:15`, `:17-44`, combinada com a guarda vigente em `app/docs/PROMPTS.md:2494`.

Isso fecha a entrada de uma cura genérica para impedir que a guarda retire pernas da pausa. Eventuais defeitos anteriores à guarda permanecem [nao verificado].

### 4.2. Classe de publicação CxR

Dos 86 dias com ambas as pontas da pausa >180 minutos:

- 26 pertencem ao degrau L-084 externo.
- 59 pertencem aos ramos da guarda.
- 1 pertence ao degrau sem turno do juiz no casador.

Fonte: `x_1_decomposicao.txt:31-44`.

A incidência candidata da publicação específica da pausa, descontando os 26 dias de L-084 externo, é de **60 dias, entre 16 e 27 colaboradores distintos**. O intervalo decorre das contagens FORMA e da possibilidade de sobreposição de colaboradores entre grupos. O número distinto exato permanece [nao verificado]. (`x_1_decomposicao.txt:31`, `:36-37`, `:40-41`)

| Competência | Dias CxR possíveis, incluindo L-084 externo | Dias candidatos à publicação específica |
|---|---:|---:|
| 09 exportada | 1–45 | 1–45 |
| 10 aberta | 8–40 | 0–32 |
| 11 aberta | 12–43 | 1–32 |
| 12 aberta | 7–64 | 0–57 |
| **Total global** | **86** | **60** |

São limites aritméticos independentes, derivados das margens DEGRAU e FORMA de `x_1_decomposicao.txt:17-44`. O cruzamento exato FORMA × competência × colaborador está [nao verificado].

### 4.3. Aplicação das perguntas de entrada

1. **Já faz?** A guarda já executa a regra vigente. A publicação específica da pausa continua faltando. (`app/escala/utils.py:583-594`, `:672-688`; `app/docs/BACKLOG.md:940`)
2. **Quanto afeta?** Zero defeitos comprovados da guarda. Há 60 dias candidatos à publicação específica, com pelo menos 16 colaboradores. Quantos efetivamente estão ausentes da lista e quantos minutos financeiros afetam estão [nao verificado]. (`x_1_decomposicao.txt:31-44`)
3. **Cabe na origem?** Sim. A lista do motor e seu consumidor já existem. (`app/ponto/motor_calculo_v2.py:1839-1858`; `app/ponto/services/cxr_na_lista.py:78-86`)
4. **Depende de juiz em outra obra?** Uma eventual cura da entrada turno/marcos pertence à DIA-DA-BATIDA-JUIZ-UNICO. A necessidade dessa intervenção para a publicação específica permanece [nao verificado]. (`app/docs/CORTES.md:842-845`, 19/12, 11:50; `:854-857`, 19/12, 15:57)

A ENTRADA-DE-OBRA de 11/12 prevê lista ao DP ou cadastro abaixo de dez colaboradores e sem dinheiro errado exportado. O complemento de 17/12 exige medição pela função real, estratificada por causa, colaboradores e minutos por competência. (`CLAUDE.md:233-238`; `app/docs/CORTES.md:744`, `:751`)

**Encaminhamento pela MENOS-E-MAIS:**

- **Guarda:** comportamento vigente.
- **Cadastro incoerente:** lista existente ao administrador, com correção do cadastro pela origem.
- **Publicação CxR:** fatia estrutural já autorizada da ATA-X-TURNO-PAUSA, condicionada à medição do resíduo real.
- **Validação cadastral:** aplicável quando o cadastro contém uma inconsistência demonstrável na entrada.

Esse encaminhamento decorre da L-099 e da MENOS-E-MAIS de 11/12, que determina validação na origem e aviso simples para casuísmo de cadastro. (`app/docs/LEIS.md:124`; `CLAUDE.md:175-180`)

Os 44 dias somente da ata velha ficam fora dos 201 vivos. Sua eventual diferença de dinheiro permanece [nao verificado]. (`x_1_decomposicao.txt:12-16`)

## 5. Menor cura autorizada na origem

### Arquivos e funções

| Sítio | Responsabilidade |
|---|---|
| `app/ponto/motor_calculo_v2.py:1839` — `_acusa_cadastro_x_realidade` | Reutilizar o escritor existente da lista. |
| `app/ponto/motor_calculo_v2.py:2184` — `_cadastro_nao_descreve` | Reutilizar o predicado vigente das duas distâncias. |
| `app/ponto/turnos.py:485-529` — `intervalos_do_turno` | Ler as pausas reconhecidas pelo juiz. |
| `app/escala/utils.py:400-449` — `marco_ocupado_pela_batida` | Consultar a ocupação pelo casador conforme aval de 08/11. |
| `app/ponto/motor_calculo_v2.py:3013` | Entregar a causa pelo resultado já consumido pela lista CxR. |

Fundamento: L-001, L-002 e L-007, de 23/09; autorização ATA-PAUSA-NO-MOTOR de 27/10; aval de 08/11. (`app/docs/LEIS.md:59-65`; `app/docs/CORTES.md:518` da cópia; `app/docs/PROMPTS.md:1984`)

A autorização histórica nomeia `MotorBase.acusar_pausa_l084`. A função específica está ausente na cópia. O local exato de sua reintegração aos motores depende da conferência dos chamadores e da entrada única do juiz [nao verificado].

### Dinheiro e leitores

Uma alteração na guarda teria alcance financeiro direto.

| Rubrica | Leitor |
|---|---|
| Atraso e saída antecipada | Zona 5 chama `_match_marcos`. (`app/ponto/motor_calculo_v2.py:3353-3371`) |
| Pontualidade da volta do intervalo | `marco_ocupado_pela_batida`. (`app/escala/regua_defesa.py:454-487`) |
| Realizado e períodos remunerados | `_periodos_pelo_marco` pode aceitar a ata quando todas as batidas passam a estar explicadas. (`app/ponto/motor_calculo_v2.py:664-741`) |
| HE, intrajornada e noturno | Consomem períodos e intervalos. (`app/ponto/motor_calculo_v2.py:3059-3102`) |
| Retenção e elegibilidade ao TXT | Leitura do veredito e dos protestos, com a exceção L-033 para furo exclusivamente de pausa. (`app/folha/export.py:1330-1353`, `:1483-1486`) |

Para a publicação CxR, a condição escrita é **dinheiro igual na frota**, incluindo minutos, períodos, atraso e intrajornada. Qualquer movimento exige parar com o número, conforme o aval de 27/10 reafirmado em 08/11. (`app/docs/CORTES.md:518` da cópia; `app/docs/PROMPTS.md:1984`)

Diferença financeira efetiva em x_1 [nao verificado].

### Competência 09 exportada

A emenda L-113 × DINHEIRO 2, de 25/11, mantém a proteção do gravado nas competências presentes em `GUARDA_COMPETENCIA`. A 09 permanece nessa guarda. (`app/docs/LEIS.md:161`; `app/ponto/services/fechamento.py:22-55`)

A apuração do devido cabe em memória por `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Eventual diferença segue à Pauta DP com pago e devido, pela L-092, de 27/09. (`app/ponto/services/fechamento.py:648-671`; `app/docs/LEIS.md:127`)

A proteção alcança fechamento, DiaPago e TXT anterior. Para as competências abertas, aplica-se a reconstrução das projeções pela porta, com DIFF anterior e reversão, pela L-121, de 27/10. (`app/ponto/services/fechamento.py:773-790`; `app/ponto/services/dia_pago.py:481-493`; `app/docs/LEIS.md:144`, `:160-161`)

### Casos RED exigidos pela regra

| Caso | Resposta exigida |
|---|---|
| Pausa com as duas pontas >180 | CxR com causa da pausa ou motivo nomeado por turno. |
| Uma única ponta >180 | Segue a regra normal de atribuição e guarda. |
| Ambas exatamente a 180 | O predicado estrito >180 permanece falso. |
| Turno externo L-084 | CxR do turno e contagem normal do trabalhado. |
| 11:31 na régua 07–11–12–19 | Marco ocupado pela exceção dos 90/15. |
| 12:29 na régua 08–12–13–17 | Marco ocupado pela mesma exceção. |
| Mutantes sem a condição de 90 ou de 15 | Ambos devem falhar. |
| 11:29 e rajada de quatro batidas | Controles exigidos pelo corte de 17/11. |
| Meia pausa real | Marco faltante, pergunta legítima e aplicação da L-033. |
| Pausa atravessando meia-noite | Propriedade do dia de início pela L-085. |

Fundamentos: `app/docs/CORTES.md:518`, `:672` da cópia; `app/docs/LEIS.md:83` (25/09), `:118` (26/09), `:119` (27/09); `app/docs/PROMPTS.md:2494` (17/11).

A bateria deve ainda conferir convergência das lavraturas, conservação das ocorrências e igualdade entre leitores. Há testes de convergência e resposta única em `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:193`, `:270`, `:338`.

RED e GREEN executados nesta leitura [nao verificado]. A regra L-110, de 05/10, e a L-114 exigem certificação pela bateria e reservam o DIFF à medição de impacto. (`app/docs/LEIS.md:138`, `:159`)

## 6. Cruzamento com obras em voo

| Obra | Cruzamento comprovável |
|---|---|
| **ABONO-LE-O-CATALOGO** | O registro de 19/12 identifica cura em `dia_pago.py:386-396` e arquivo comum com PAR-NAO-ADJACENTE, que trabalha em `_papeis_do_turno`. A função de `utils.py` efetivamente alterada pela ABONO permanece [nao verificado]. (`app/docs/BACKLOG.md:2326`, `:1372`) |
| **O50-CELULA-APOS-DESLIGAMENTO** | Registrada em 11/11, reaberta em 17/12. Atua nas portas de geração e regeneração da célula. A função compartilhada com o casador permanece [nao verificado]. (`app/docs/BACKLOG.md:1513`; `app/docs/RELATO.md:1806`, `:1814`, 19/12) |
| **INTERVALO-PRE-ASSINALADO-CONTRATO** | O registro de 19/12, 15:34, cita `utils.py:2497` e `:1784` para a dedução do intervalo no previsto. Na cópia, `:1784` pertence a `montar_grade_prevista_periodo_por_turno`. Há cruzamento no arquivo e nessa função. Alteração direta em `_match_marcos` ou `_alinhar_por_papel` [nao verificado]. (`app/docs/RELATO.md:1704`; `app/escala/utils.py:1405`, `:1783-1787`) |

A INTERVALO também compartilha a classe L-084, conforme o corte de 18/12, que encaminhou expressamente o registro à ATA-X-TURNO-PAUSA. (`app/docs/PROMPTS.md:3996`, x_3 vivo)

A ordem de 19/12 atribui a entrada única turno/marcos à DIA-DA-BATIDA-JUIZ-UNICO e determina o pouso independente da INTERVALO, respeitando os arquivos comuns. (`app/docs/CORTES.md:842-845`)

## Conclusão

Dos 201 dias vivos, **115 estão abrangidos pela guarda vigente e 86 têm destino CxR**. A medida sustenta a publicação específica já autorizada da pausa deslocada. O resíduo efetivamente ausente da lista, sua distribuição exata por competência e eventual impacto financeiro permanecem [nao verificado]. (`x_1_decomposicao.txt:17-44`; `app/docs/PROMPTS.md:1527`, `:1984`, `:2494`)

DECIDIDO PELA LEI app/docs/PROMPTS.md:2494 e app/docs/PROMPTS.md:1527: preservar a guarda vigente nos dois ramos e completar a publicação CxR da pausa com ambas as pontas acima de 180 minutos.

## 20/12 07:50 · sessao 9679926039e5 · - · - · origem=Ronald (tmux)

**B3, B4 e B5 ficam na obra por serem regressões da candidata**, independentemente do alcance zero. `CLAUDE.md:162-169`.

- **B3:** a sonda depende de identidades escalares previamente lavradas. Ausência de produtores após pouso [nao verificado]. Curar `lastro.py::julgar`, `_texto_da_nota`, `marcos_inexistentes` e `dia_da_frota.py::_faltando`, consumindo identidade e testemunha existentes. `app/ponto/juiz_batida.py:267-278`, `app/ponto/services/lastro.py:64-81,100-118,184-225,347-395,445-467`, `app/relatorios/dia_da_frota.py:23-25`.
- **B4:** o dry simula a versão 6, mesmo antes do pouso. Zero restringe-se às atas nominais entregues que atravessaram as guardas. Denominador das entregues ≥11 [nao verificado]. Curar a proteção compartilhada pelo juiz da entrega, conservando o rejulgamento legítimo por fato novo e as travas existentes. `app/ponto/services/cartorio.py:390-436,1062-1099,1425-1439,1512,1681`, `app/docs/LEIS.md:147,160`, `app/docs/CORTES.md:767`.
- **B5:** zero no lote ordinário observado, condicionado à impressão diferente. Toques e fatos posteriores estão fora da medida. Publicação escalar deve ler `_regra_do_dia`/`versao_para`; emissão conserva seu piso próprio. Passado por mudança de regra pertence ao BACKFILL-UNICO. `app/ponto/services/cartorio.py:291-310,373-388,1418-1421,1685-1689,1714-1736`, `app/docs/BACKLOG.md:1101`.

**Casos pela regra**, em minutos:

- B3, 07–16, duração60 sem trilha, E07/S16. T480, I0, HE0, duas perguntas sem horário nominal. S12:40/E13:40 diante das respostas 12/13 conserva perguntas vivas e testemunhas reais. `app/docs/LEIS.md:79-82`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274-305`.
- B4, competência11 entregue, fixo07–16, pausa12–13, quatro batidas coincidentes. T480, I0, HE0 e fotografia entregue idêntica diante do bump. Exercitar também o ramo sem adesão. `app/docs/CORTES.md:767`, `app/ponto/services/cartorio.py:1498-1520,1664-1687`.
- B5, 14/10 competência10, duração60, E07 e posterior S16. Gabarito pela regra T480, I0, HE0. Relavra por fato novo sob versão4, sem publicação escalar nova; valor histórico vigente [nao verificado]. `app/docs/LEIS.md:79-82,147`, `app/ponto/services/cartorio.py:162-165,1714-1736`.

Preservar o estoque aberto relavrado sem forçar, estabilidade da segunda rodada, PKs das perguntas e retratação em competência entregue. `app/ponto/tests/test_intervalo_regressoes_f20.py:344-382,406-415`. Nenhuma dessas três curas necessita alterar o motor.

## 20/12 07:48 · sessao 67366519b594 · - · - · origem=Ronald (tmux)

- **ABONO-LE-O-CATALOGO:** o registro de 19/12 comprova arquivo comum com PAR-NAO-ADJACENTE. O diagnóstico histórico de 15/11 identifica o tratamento de ausência, atualmente em `_marcar_ausencias`, chamado pelo builder da grade. Alteração direta no casador [nao verificado]. (`app/docs/BACKLOG.md:1372`, `app/docs/RELATO-ARQUIVO.md:45755`, `app/escala/utils.py:1274`, `:1335`, `:1996`)
- **O50-CELULA-APOS-DESLIGAMENTO:** registros de 17 e 19/12 identificam gerador, regeneração e juiz de desligamento pelas portas da célula. Cruzamento de função em `utils.py` [nao verificado]. (`app/docs/RELATO.md:10169`, `:10200`, `:1814`)
- **INTERVALO-PRE-ASSINALADO-CONTRATO:** refatoração para `periodos_do_dia` autorizada em 18/12. Em 19/12 aparece alteração do previsto dentro do builder da grade. Há cruzamento se a cura da ata alterar esse builder. Alteração direta de `_match_marcos` [nao verificado]. (`app/docs/CORTES.md:794`, `app/docs/RELATO.md:1704`, `app/escala/utils.py:1405`, `:1784`)
- **ENTRADA-DE-OBRA:** desde 19/12 15:57, a quarta pergunta manda incorporar à obra dona qualquer mudança que consuma juiz, célula ou entrada de juiz em unificação. A publicação da pausa em CxR precisa consumir o juiz de turno cuja entrada única pertence à DIA-DA-BATIDA-JUIZ-UNICO. Portanto, cabe como fatia dessa obra, conservando o escritor do motor determinado pelo aval de 27/10. (`app/docs/CORTES.md:842`, `:855`, `app/docs/BACKLOG.md:1929`, `app/ponto/motor_calculo_v2.py:970`, CORTES vivo `:520`)
- **Exportada:** a L-113 de 07/10 foi delimitada em 25/11. Setembro continua na guarda específica. Comparação em memória, Pauta DP com os dois números se houver diferença; preservação do gravado e TXT. (`app/docs/LEIS.md:127`, `:160-161`, `app/ponto/services/fechamento.py:22-55`)
- **RED:** casos 11:31 e 12:29 com mutantes das condições 90/15; controles 11:29, rajada e três selos existentes; teste contra o juiz, convergência, pausa integral, meia pausa real, L-084 externa e pausa deslocada em ambas as pernas. Certificação pela regra e DIFF financeiro conforme aval específico. (CORTES vivo `:674`, `:520`, PROMPTS vivo `:1984`, `app/docs/LEIS.md:138`, `:159`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:101`, `:175`, `:301`)

_5523 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
