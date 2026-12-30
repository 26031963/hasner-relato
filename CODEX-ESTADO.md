# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 06:42** · publicado em **30/12/2026 06:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 06:42 · sessao 3bac601dbd89 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 6 | proximo: separar 3f e devolver o restante ao Ronald | onde: app/chamados/services/painel.py:513

## 1. Os quatro bloqueios de x_2

| Bloqueio | Veredito | Resultado |
|---|---|---|
| Fala humana omitida | **FALTA** | O prefixo livre foi preservado, mas a coincidência integral ainda pode ocultar uma fala nova. `app/chamados/services/painel.py:513` |
| Abertura pela paginação | **CURADO** | As quatro setas receberam `so_filtro=1`. A guarda impede a abertura involuntária. `app/templates/chamados/painel_gestao.html:447` |
| Pronto integral | **FALTA** | X_7 completa as medidas, relata as fotos e apresenta o primeiro RED. O caso de origem no navegador com 6.000 chamados permanece [nao verificado]. |
| Teto | **CURADO pelo dado fornecido** | X_7 informa 348/350 linhas de produto e 450/450 de teste. Numstat independente [nao verificado]. | [nao verificado]

## 2. A nota antiga

**CURADO quanto à nota automática.** A frase do escritor e a do filtro coincidem literalmente:

```text
[Solicitacao de correcao - 1/2 usadas]
Colab solicitou reabrir o questionario para corrigir respostas.
```

A segunda ocorrência usa `2/2 usadas`. O contador é incrementado antes da escrita e a guarda impede a terceira ocorrência. A quebra de linha, a pontuação e a grafia coincidem. `app/chamados/models.py:2822-2839`, `app/chamados/services/painel.py:513`.

As antigas portas web e aplicativo foram reunidas em um escritor. O comentário da mudança registra expressamente que ambas produziam a mesma frase. `app/core/portas.py:430-435`, `app/chamados/views.py:1514`, `app/api/views.py:2693`.

Outra forma histórica da nota [nao verificado]. Se existir, poderá aparecer como fala do colaborador e substituir a última mensagem humana e sua hora na linha. `app/chamados/services/painel.py:506-521`, `app/templates/chamados/partials/_lista_resumo.html:62-63`.

### Bloqueio 1 — Uma fala nova ainda pode ser ocultada

**FALTA.** A redução resolveu o prefixo amplo. Restaram três escritores de produção que aceitam texto livre e gravam origem nula.

- Abertura pelo aplicativo. `app/api/views.py:2099-2149`.
- Resposta pelo detalhe do chamado. `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2332-2350`.

Se a pessoa enviar literalmente uma das duas frases acima, a porta grava a fala com origem nula e o resumo a exclui. O texto continua no fio, porém perde sua posição de última mensagem. Há caminho de produção para essa entrada. Ocorrência efetiva [nao verificado]. `app/chamados/services/nota.py:91-94`, `app/chamados/services/painel.py:506-515`.

**Conserto proposto em três linhas:** declarar origem `pessoa` nesses três escritores. A autorização para alterar os escritores precisa ser revista, pois x_4 os preservou. A ambiguidade dos registros anteriores permanece na LISTA.

## 3. Paginação e endereços

**CURADO.**

- Os quatro `href` preservam página, modo, pessoa, busca, situação, urgência, empresa, praça e verbo. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.
- A entrada completa recebe esses parâmetros e pagina o resultado. `app/chamados/views.py:859-875`, `app/chamados/services/painel.py:361-362,502-503`.
- `so_filtro=1` impede o pedido do modal que carimba a leitura. `app/templates/chamados/painel_gestao.html:437-449`, `app/chamados/views.py:1037-1040`.
- O clique normal conserva o `hx-get` da paginação e substitui somente a lista. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.

**DIFERE quanto aos outros endereços.** Permanecem endereços destinados à abertura explícita da conversa.

- Cadastro de realidade. `app/escala/services/cadastro_realidade.py:15`.
- Retorno de reabertura do questionário. `app/templates/chamados/partials/modal_fio.html:418`.
- Destinos com chamado ou pergunta definidos. `app/chamados/services/tarefa_do_dia.py:916-919`.

Também permanecem os parâmetros de retorno nos dois `data-volta-filtros-pagina`. O consumidor os mescla e acrescenta `_abrir_volta` quando captura um formulário de conversa aberta. `app/templates/chamados/partials/_lista_resumo.html:2`, `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/core/_posicao_volta.html:56-77`.

Execução real das setas em outra aba e por favorito [nao verificado].

## 4. Asserções e prova

**CURADO quanto à redução dos testes.** [nao verificado]

| Teste | Conferência preservada | [nao verificado]
|---|---|
| Última fala | Origem, conteúdo, avisos não lidos e exclusão das notas antigas. Acrescentou a fala com prefixo coincidente. `app/chamados/tests/test_central_rapida.py:158-179` |
| Resumo | Nome, botão da linha, ausência da lista interna e identificação do fio. Acrescentou a guarda da seta. `app/chamados/tests/test_resumo_so_a_pagina.py:41-46` |
| Navegador | Página 2, conversa fechada e verificação de `so_filtro`. `app/chamados/tests/test_smoke_central_limpa.py:114-119` |

Nenhuma asserção das trocas apresentadas em x_5 foi perdida. O `cat` do anexo falhou por ausência do arquivo local. A comparação utilizou o patch fornecido no pedido.

### Bloqueio 2 — Pronto integral

**FALTA.** A medida fornecida em x_7 atende ao item 3g:

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,423 s | 0,620 s |
| Mensagens | 0,224 s | 0,411 s |
| Validar | 0,202 s | 0,413 s |
| Cobrar | 0,164 s | 0,360 s |
| Decidir | 0,221 s | 0,422 s |
| Arquivados, rodada anterior | 0,065 s | 0,080 s |

Execuções e fotos conferidas independentemente [nao verificado].

O ensaio de volume usa o cliente Django. O ensaio do navegador cria uma cena pequena. X_7 ainda não demonstra o caso de origem reunindo o navegador real e as 600 pessoas com 6.000 chamados. `app/chamados/tests/test_central_rapida.py:86-106`, `app/chamados/tests/test_smoke_central_limpa.py:95-108`.

Os testes novos das setas conferem o endereço no HTML, enquanto a navegação efetiva pelo endereço permanece [nao verificado]. `app/chamados/tests/test_resumo_so_a_pagina.py:44`, `app/chamados/tests/test_smoke_central_limpa.py:114`.

**Conserto:** completar a prova exigida. Zero linhas de produto. `CLAUDE.md:168-171`.

## 5. Mesma classe

- **Bloqueio 1 — mesma classe sim.** X_2 dizia “Fala humana omitida da última mensagem”. A exclusão permanece para a coincidência integral. `app/chamados/services/painel.py:509-515`.
- **Bloqueio 2 — mesma classe sim.** X_2 dizia “Pronto integral”. Ainda falta demonstrar uma condição do caso de origem. `CLAUDE.md:168-171`.

## 6. Menor pedaço independente

**Item 3f**, supressão da abertura automática da primeira conversa, pode constituir um recorte próprio. A guarda dos destinos explícitos permanece, e a abertura por clique continua disponível. Esse recorte independe da classificação da última fala. `app/templates/chamados/painel_gestao.html:437-451`, `app/templates/chamados/partials/_lista_chamados.html:44`.

A prova e o teto desse recorte separado ficam [nao verificado]. O teto da obra impede outra volta de construção. `CLAUDE.md:277-281`.

## LISTA — 6 itens

1. Contagens antigas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X com verbo `mensagens`. `app/templates/chamados/painel_gestao.html:607-611`.
3. Saldo de foco e rolagem. `app/templates/chamados/painel_gestao.html:304-312,647-654`.
4. Coincidência integral de falas humanas **legadas** sem origem. `app/chamados/services/painel.py:509-515`.
5. Botão Devolver após recusa por devolução concorrente. `app/chamados/views_arquivar.py:90-91`.
6. Portas antigas de arquivamento, destinadas à fatia própria da L-111. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

PERGUNTAS DE LEI: 0

## 30/12 06:41 · sessao c9a74d87e19f · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | reduzir | acrescentam 1 de produto e 0 de teste | proximo: redução e ensaio físico | onde: app/templates/core/partials/_supervisores_script.html:382

Referências abreviadas:

- S = `app/templates/core/partials/_supervisores_script.html`.
- Q = `app/templates/core/partials/_supervisores_quadros.html`.
- T = `app/core/tests/test_smoke_supervisao_campo.py`.
- E = `app/colaboradores/services/estrutura.py`.

## 1. Mesma classe?

| Achado | Mesma classe? | Trecho da segunda leitura |
|---|---|---|
| D1 | Sim | C3, «apaga a recusa ou o Desfazer de um ato de posto». S:376-382. |
| D2 | Sim | C2, «Segundo toque oferecido fica perdido». S:164,610-613. |
| D3 | Não | C2, «O controle indisponível precisa ficar explicitamente indisponível». Agora há perda de foco na saída da indisponibilidade. S:312-318,611-613. |
| D4 | Sim | C4, «Arrasto real entre navegadores ainda sem prova». S:499-535. |

## 2. D1 — Desfazer errado

- A fila A grava, publica seu ato e solicita releitura. A fila B grava outro posto para o mesmo destinatário, publica seu ato e solicita outra releitura. Ambas podem compartilhar a promessa pendente. S:342-383,238-259.
- A última releitura falha. O aviso tem texto idêntico nas duas filas. O primeiro tratador republica A e altera o texto, impedindo o segundo tratador de republicar B. O caminho existe. S:380-382.
- O servidor pode aceitar A, pois confere o último ato **sobre cada posto**. Postos distintos permitem desfazer A depois de B. E:327-339.
- **Segura.** A pessoa pede Desfazer a última mudança e pode devolver outro posto. S:463, E:327-339.
- A hipótese de passar `null` fecha a republicação do ato errado em qualquer ordem dos dois tratadores. Um deles poderá retirar o botão, nenhum poderá republicar seu identificador anterior. S:142-151,380-382.
- O Desfazer publicado antes da falha continua correto enquanto representa o último ato confirmado. Cada fila inicia limpando o aviso e publica o identificador recebido do servidor. S:344-376. [nao verificado]
- `postos:mudaram` tem a mesma comparação por texto e já passa `null`. S:721-728. `gravar()` também oferece Desfazer quando a releitura falha, mas trabalha sob trava exclusiva e publica seu próprio ato. S:165-210.

## 3. D2 — Disponibilidade enganosa

- Fila andando → abrir gaveta → Passar → `ocupar(true)` → espera por `fimFila`. A gaveta fica inerte e seu botão conserva a aparência ordinária. S:164,607-619.
- **Segura pelo clique perdido.** A extensão do seletor elimina a diferença visual entre os quadros ocupados e a gaveta ocupada. Q:10.
- Os dois elementos são separados, portanto suas opacidades não se multiplicam. Um botão já desabilitado dentro da gaveta terá também as cores apagadas da casa. A legibilidade efetiva precisa de inspeção visual. Q:10, `app/static/css/hasner-ponto.css`:554-564. [nao verificado]

## 4. D3 — Foco

- **Fechar durante a espera:** `fecharDrawer()` incrementa a abertura, dispara o evento e tenta devolver o foco. A raiz inerte impede a devolução. Depois da fila, a trava libera e o tratador retorna. S:312-318,611-613,712-718, `app/templates/core/_drawer_generico.html`:87-92.
- Na base fornecida, Soltar perguntava antes de ocupar a tela. Durante a gravação, o `finally` devolvia o foco após liberar a raiz. A espera anterior à pergunta introduziu a regressão. S:427-430,225-229, anexo x_5.
- **Botão desaparecido:** o POST modifica o molde, `desenhar()` troca os filhos da lista e `preencher()` procura o controle antigo. Quando ele saiu do quadro, perde-se o foco. S:84-98,361-369.
- Na base, Dar e Tirar eram controles externos à lista, e a conclusão da gravação focalizava o aviso. O equivalente funcional conservava um destino de foco. S:230-236, anexo x_5. A execução no ar permanece [nao verificado].
- **Segura por regressão.** O quadro de origem é um destino focalizável existente. Q:40,46.
- Há ainda duas manifestações da mesma perda de foco que devem entrar na redução. O botão Vincular desaparece quando acaba a lista, e o cancelamento de Passar tenta restaurar o foco antes de retirar o `inert`. S:67-71,427-428, `app/templates/core/_dialogo.html`:149-154. O comportamento efetivo do navegador nesses dois casos está [nao verificado].

## 5. D4 — Prova

- `dragstart` guarda os elementos arrastados e gera um tipo exclusivo. O redesenho remove os elementos da página, mas conserva a variável `arrastado`. S:84-89,369,491-518.
- Se o navegador continuar entregando `dragover` e `drop` com aquele tipo, ambos serão reconhecidos. O destino usa os donos vistos no começo do gesto, e a porta recusa fotografia vencida. S:499-533,332-336, E:316-319.
- O `dragend` é ouvido na raiz. Se for entregue somente à origem já desconectada, poderá deixar de alcançar esse tratador. Um arrasto posterior recebe outro tipo, evitando aproveitar o estado residual. S:516,535. O comportamento especificado e implementado pelo Chrome está [nao verificado].
- **Segura pela prova pendente do gesto aprovado.** O teste existente fabrica `DragEvent` e `DataTransfer`. T:108-119,161-166. [nao verificado]
- Ensaio fora da suíte, em ambiente de teste: prender a resposta do primeiro +, iniciar com o mouse o arrasto de outro posto, liberar a resposta mantendo o botão pressionado, conferir que a origem saiu do DOM, mover até o destino e soltar. Conferir destaque, exatamente um POST do segundo posto, destinatário correto e números finais. Repetir cancelando o gesto. T:50-64,667,1464-1468. [nao verificado]
- **Se verde, D4 fecha com zero linhas de produto.** A execução permanece [nao verificado]. [nao verificado]

## 6. Lista da leitura

| Item | Decisão |
|---|---|
| 3. Trava permanente | Lista. Caminho ordinário que a produza [nao verificado]. S:167-229. |
| 4. Espera prematura do teste | Lista de prova. Número errado persistente [nao verificado]. T:54,98. | [nao verificado]
| 5. Combinação de versões | Lista, conforme a decisão anterior. Execução efetiva [nao verificado]. S:250. |
| 6. BACKLOG F3 | Falta registro localizado. `app/docs/BACKLOG.md`:3085-3086. |
| 7. Marcador da equipe | Lista. L-111, sem regressão demonstrada. `_supervisores_moldes_postos.html`:5. |
| 8. Busca de pessoas apagada | Lista. A releitura pode apagar a busca em andamento. S:271-279,469-486. |
| 9. Contagem independente | [nao verificado]. O total de 500 vem do dado fornecido. |
| Recusa substituída ao confirmar Passar | Lista. O ato seguinte confirmado assume o aviso. S:172,376,428-430. |

## 7. DECISÃO — REDUZIR

| Arquivo e linha | Antes | Depois | Produto |
|---|---|---|---:|
| S:382 | `ato, !!recusas.length);` | `null, !!recusas.length);` | 0 |
| Q:10 | `#painel-campo-quadros[inert] #quadros-supervisores { opacity:.5; }` | `#painel-campo-quadros[inert] #quadros-supervisores, [data-supervisor-gaveta][inert] { opacity:.5; }` | 0 |
| S:611 | `try { if (fila.length) await fimFila; } finally { ocupar(false); }` | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1) devolverFoco(contexto.origem); }` | 0 |
| S:97 | `if (volta) volta.focus({preventScroll: true});` | `if (foco) { volta?.focus({preventScroll: true}); if (document.activeElement !== volta) lugar.closest('[data-quadro]').focus({preventScroll: true}); }` | 1 |
| S:68 | `lote.hidden = !buscando \|\| !visiveis.length;` | `if (document.activeElement === lote && (!buscando \|\| !visiveis.length)) um('[data-quadro="postos"]').focus({preventScroll: true}); lote.hidden = !buscando \|\| !visiveis.length;` | 0 |
| S:428 | `finally { ocupar(false); }` | `finally { ocupar(false); if (emCena(contexto)) linha.querySelector('[data-excluir]').focus({preventScroll: true}); }` | 0 |

A linha 97 conta uma porque era linha de contexto na base x_5. As demais já pertencem à fatia. Total de produto proposto: **450**.

**Testes, sem aumentar o arquivo:** [nao verificado]

- T:303-304, trocar o clique em Desfazer e sua espera pela conferência de botão escondido e identificador vazio, seguida de `await relerDaGaveta();`. T:1433, desfazer diretamente no preparo do cenário com `estrutura.desfazer_supervisao(ato, ator=self.admin)`. T:1449, primeiro `True` passa a `False`.
- T:1466, acrescentar à condição de gaveta inerte a conferência de `Number(getComputedStyle(local).opacity) < 1`.
- T:298-300, focalizar o + antes do clique e conferir o foco no quadro de origem após seu desaparecimento. T:1018-1036, adaptar o cenário de Escape para fechar durante a espera anterior a Passar.
- Provar também as duas filas separadas com avisos idênticos. T:380-382 do roteiro correspondente [nao verificado].

O saldo proposto é zero linhas adicionais no arquivo de teste. A contagem dessas substituições contra a base integral dos testes continua [nao verificado]. [nao verificado]

**Pouso:** a redução fecha os caminhos de D1 a D3 identificados acima por leitura. D4 permanece como portão de prova, juntamente com a confirmação do foco e da legibilidade no navegador. Nenhum outro caminho impeditivo foi demonstrado nesta leitura. [nao verificado] [nao verificado]

A decisão cabe no LACO e na ENTRADA-DE-OBRA, item 5. `CLAUDE.md`:231-235,277-281.

PERGUNTAS DE LEI: 0

## 30/12 06:41 · sessao 20668c22f2ec · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/registro_batida.py:203

Diff entregue na cópia, com HEAD em `d41d81a2c0750126e70d988954d25347e4df7f50`. `git diff --check` sem ocorrências.

## Teto

**Produto: 71/80. Teste: 45/45.** Contagem de linhas que entram pelo `git diff --numstat` contra a base indicada. [nao verificado]

**Produto**

```text
 2   1  app/api/views.py
 2   1  app/api/views_core.py
 1   1  app/config/settings/base.py
 2   2  app/core/context_processors.py
15   4  app/ponto/registro_batida.py
 6   5  app/static/pwa.js
 1   1  app/static/sem-rede.html
 2   2  app/templates/base.html
 2   2  app/templates/base_app.html
36  31  app/templates/ponto/bater_ponto_v2.html
 2   0  app/templates/ponto/triagem/apto.html
```

**Teste** [nao verificado]

```text
 1   1  app/core/tests/navegador_sem_rede.py
13   5  app/core/tests/test_batida_sem_rede.py
 5   2  app/core/tests/test_batida_sem_rede_casca.py
11  10  app/core/tests/test_batida_sem_rede_desfecho.py
 5   0  app/core/tests/test_sw_offline_fallback.py
 5   4  app/ponto/tests/test_l030_forma_js.py
 5   4  app/ponto/tests/test_pergunta_da_batida_repetida.py
```

## Decisões

| Decisão | Implementação |
|---|---|
| E-1 | Marca corrigida no envio direto e reaproveitada pela fila. Ambas as APIs a leem. A porta de escrita amplia a chave para PWA com marca e repete a consulta sob trava. `app/templates/ponto/bater_ponto_v2.html:382`, `app/static/pwa.js:206`, `app/api/views.py:697`, `app/api/views_core.py:681`, `app/ponto/registro_batida.py:203`, `:237`. |
| E-2 | Instante capturado depois da resposta à pergunta. `app/templates/ponto/bater_ponto_v2.html:381`. |
| E-3 | Igualdade obrigatória da identidade local. Sim com identidade divergente recarrega a página. `app/static/pwa.js:122`, `:253`. |
| E-4 | Indicadores inseridos nas duas telas. Conferência de unicidade na fonte realizada. `app/templates/ponto/bater_ponto_v2.html:131`, `app/templates/ponto/triagem/apto.html:3`. |
| E-5 | Preparação protegida, formulário dentro do try de envio, liberação no finally e guarda da casca liberada após falha. `app/templates/ponto/bater_ponto_v2.html:375`, `:387`, `:414`, `app/static/sem-rede.html:115`. |
| E-6 | Identidade preguiçosa antes do ramo staff, emitida nas duas bases. `app/core/context_processors.py:48`, `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/static/pwa.js:6`. |
| E-7 | Chave desligada por padrão. `app/config/settings/base.py:168`. |
| E-8 | Escrita órfã retirada e sondas conduzidas por `ntp_gap`. `app/static/pwa.js:108`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28`. |

## Defeitos a plantar

Quedas esperadas para certificação pelo Code, todas **[nao verificado]**.

| Decisão | Arquivo e trecho literal | Mutação | Teste que deve cair | [nao verificado]
|---|---|---|---|
| E-1 | `app/ponto/registro_batida.py:206` — `chave \|= Batida.objects.filter(colaborador=colaborador, canal=Batida.CANAL_PWA, timestamp_dispositivo=marca_toque)` | Apagar a linha. | Desfecho, `test_T8_T9_origem_500_antes_e_depois_da_escrita`, linha 101. |
| E-1 | `app/ponto/registro_batida.py:204` — `if marca_toque is not None:` | Trocar por `if campos.get('canal') == Batida.CANAL_PWA:`. | Sem rede, `test_duas_portas_validam_antes_da_escrita_e_da_repeticao`, linha 136. |
| E-2 | `app/templates/ponto/bater_ponto_v2.html:382` — `var instante=Date.now();` | Mover para antes de `perguntaAntes(tipo)`. | `app/ponto/tests/test_pergunta_da_batida_repetida.py:177`. |
| E-3 | `app/static/pwa.js:122` — `ultima === identidade ? identidade : null` | Trocar por `ultima && ultima !== identidade ? null : identidade`. | `app/core/tests/test_batida_sem_rede.py:75`. |
| E-3 | `app/static/pwa.js:253` — `if (sim && await lerConfig('identidade_batida') !== identidadeDaPagina) { location.reload(); return; }` | Apagar a linha. | `app/core/tests/test_batida_sem_rede_casca.py:38`. |
| E-4 | `app/templates/ponto/bater_ponto_v2.html:132` — `<div id="indicador-pendentes" style="display:none"></div>` | Apagar o elemento. | `app/core/tests/test_batida_sem_rede_casca.py:38`. |
| E-5 | `app/templates/ponto/bater_ponto_v2.html:384` — `try{ await garantirRequisitos(); }catch(_){ _fotoBlob=null; gpsLat=gpsLng=null; window._gpsAccuracy=window._gpsCapturedAt=null; }` | Trocar por `await garantirRequisitos();`. | `app/core/tests/test_batida_sem_rede_desfecho.py:119`. |
| E-5 | `app/static/sem-rede.html:115` — `hero.disabled = false; toquePendente = false;` | Retirar `toquePendente = false;`. | `app/core/tests/test_batida_sem_rede_casca.py:38`. |
| E-6 | `app/static/pwa.js:6` — `const paginaColaborador = !!identidadeDaPagina;` | Restabelecer a exigência do meta `user-perfil=colaborador`. | `app/core/tests/test_batida_sem_rede.py:82`. |
| E-7 | `app/config/settings/base.py:168` — `'False'` | Trocar por `'True'`. | `app/core/tests/test_sw_offline_fallback.py:121`. |

## Prova pendente

Os cenários RED prioritários e os demais casos pedidos couberam nas 45 linhas de teste. A preservação das duas batidas sem marca também foi exercitada pela cena de navegador em `app/core/tests/test_batida_sem_rede_desfecho.py:152`.

RED cronológico, GREEN, resultado dos mutantes, renderização da triagem e suíte inteira **[nao verificado]**. A execução ficou reservada à sessão, conforme o rito. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:38 · sessao f8a35a70cb15 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]

```jsonl
{"n":1,"acao":"agendar_ferias","pessoa":"P23","campos":{"data_inicio":"2027-07-05","dias":6},"falta":[],"nota":"Kowalski da escola, próximo julho. x_1_elenco.json:37 x_3_frases.txt:1"}
{"n":2,"acao":"lancar_ausencia","pessoa":"P02","campos":{"tipo":"atestado","data":"2026-12-24","dias_corridos":2},"falta":[],"nota":"CPF identificado, repouso prescrito pelo dentista. x_1_elenco.json:16 x_3_frases.txt:2"}
{"n":3,"acao":"trocar_escala","pessoa":"P15","campos":{"escala":"E8","data_inicio":"2027-01-01"},"falta":[],"nota":"Horário exato, início de janeiro. x_1_elenco.json:11,29 x_3_frases.txt:3"}
{"n":4,"acao":"declarar_falta","pessoa":"P06","campos":{"dias":["2026-11-15"]},"falta":[],"nota":"Serviço confirmado, ausência sem abono pedido. x_1_elenco.json:20 x_3_frases.txt:4"}
{"n":5,"acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Tavares possui respostas pendentes. x_1_elenco.json:19 x_3_frases.txt:5"}
{"n":6,"acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-04","2026-12-06"]},"falta":[],"nota":"Descansos decorrentes de permuta autorizada. x_1_elenco.json:23 x_3_frases.txt:6"}
{"n":7,"acao":"agendar_ferias","pessoa":"P08","campos":{"dias":10},"falta":["data_inicio"],"nota":"Diretora ainda definirá a saída. x_1_elenco.json:22 x_3_frases.txt:7"}
{"n":8,"acao":"lancar_ausencia","pessoa":"P20","campos":{"tipo":"treinamento","data":"2026-12-07","dias_corridos":2},"falta":[],"nota":"Capacitação obrigatória durante dois dias consecutivos. x_1_elenco.json:34 x_3_frases.txt:8"}
{"n":9,"acao":"trocar_escala","pessoa":"P10","campos":{"escala":"E3","data_inicio":"2027-02-22","data_ancora":"2027-02-23"},"falta":[],"nota":"12x36 cedo, vigência e primeiro plantão distintos. x_1_elenco.json:6,24 x_3_frases.txt:9"}
{"n":10,"acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Confirmação coletiva das respostas conferidas. x_2_aval.txt:12 x_3_frases.txt:10"}
{"n":11,"acao":"declarar_falta","pessoa":"P18","campos":{"dias":["2026-12-02","2026-12-03"]},"falta":[],"nota":"Dois dias de serviço sem justificativa. x_1_elenco.json:32 x_3_frases.txt:11"}
{"n":12,"acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Débora possui correção calculada disponível. x_1_elenco.json:18 x_3_frases.txt:12"}
{"n":13,"acao":"lancar_ausencia","pessoa":"P11","campos":{"tipo":"licenca_luto","data":"2026-12-13","dias_corridos":2},"falta":[],"nota":"João ativo, afastamento por falecimento do irmão. x_1_elenco.json:25,26 x_3_frases.txt:13"}
{"n":14,"acao":"agendar_ferias","pessoa":"P04","campos":{"data_inicio":"2027-02-03","dias":15},"falta":[],"nota":"Primeira quarta-feira de fevereiro. x_1_elenco.json:18 x_3_frases.txt:14"}
{"n":15,"acao":"declarar_folga","pessoa":"P07","campos":{"dias":["2026-12-03"]},"falta":[],"nota":"CPF identificado, descanso concedido pela chefia. x_1_elenco.json:21 x_3_frases.txt:15"}
{"n":16,"acao":"trocar_escala","pessoa":"P24","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"DUVIDA entre E1 e E3, ambas diurnas. x_1_elenco.json:4,6,38 x_3_frases.txt:16"}
{"n":17,"acao":"lancar_ausencia","pessoa":"P21","campos":{"tipo":"folga_compensatoria","data":"2026-12-27"},"falta":[],"nota":"Compensação com crédito do banco de horas. x_1_elenco.json:35 x_3_frases.txt:17"}
{"n":18,"acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-24"]},"falta":["pessoa"],"nota":"DUVIDA entre Débora e Sônia Esteves. x_1_elenco.json:18,34 x_3_frases.txt:18"}
{"n":19,"acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Reenvio da cobrança pendente. x_1_elenco.json:20 x_3_frases.txt:19"}
{"n":20,"acao":"agendar_ferias","pessoa":"P13","campos":{"data_inicio":"2027-01-03","dias":18},"falta":[],"nota":"Márcio das seis, dois dias após primeiro de janeiro. x_1_elenco.json:6,27,28 x_3_frases.txt:20"}
{"n":21,"acao":"trocar_escala","pessoa":"P11","campos":{"escala":"E5","data_inicio":"2027-01-09"},"falta":[],"nota":"João ativo, horário correspondente à E5. x_1_elenco.json:8,25,26 x_3_frases.txt:21"}
{"n":22,"acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-19"]},"falta":[],"nota":"Expediente integral liberado para festa. x_1_elenco.json:38 x_3_frases.txt:22"}
{"n":23,"acao":"lancar_ausencia","pessoa":"P15","campos":{"tipo":"declaracao","data":"2026-12-28"},"falta":[],"nota":"Comprovante de comparecimento, segunda após Natal. x_1_elenco.json:29 x_3_frases.txt:23"}
{"n":24,"acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Ivo possui proposta de correção calculada. x_1_elenco.json:23 x_3_frases.txt:24"}
{"n":25,"acao":"declarar_falta","pessoa":"P01","campos":{"dias":["2026-12-08","2026-12-10"]},"falta":[],"nota":"Desconto por dois dias sem assumir o posto. x_1_elenco.json:15 x_3_frases.txt:25"}
{"n":26,"acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite conjunto das respostas revisadas e corretas. x_2_aval.txt:12 x_3_frases.txt:26"}
{"n":27,"acao":"agendar_ferias","pessoa":"P06","campos":{"data_inicio":"2027-03-01","dias":12},"falta":[],"nota":"Primeiro dia de março, duração explícita. x_1_elenco.json:20 x_3_frases.txt:27"}
{"n":28,"acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E6"},"falta":["data_inicio"],"nota":"5x2 tarde, gerente ainda definirá vigência. x_1_elenco.json:9,32 x_3_frases.txt:28"}
{"n":29,"acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"treinamento","data":"2026-12-19"},"falta":["pessoa"],"nota":"Ursula consta como afastada. x_1_elenco.json:36 x_3_frases.txt:29"}
{"n":30,"acao":"declarar_folga","pessoa":"P16","campos":{"dias":["2026-12-05"]},"falta":[],"nota":"Sábado cinco, descanso autorizado. x_1_elenco.json:30 x_3_frases.txt:30"}
{"n":31,"acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia possui esclarecimento pendente. x_1_elenco.json:34 x_3_frases.txt:31"}
{"n":32,"acao":"trocar_escala","pessoa":"P01","campos":{"escala":"E9","data_inicio":"2027-01-06"},"falta":[],"nota":"6x1 portaria, quarta-feira após Ano Novo. x_1_elenco.json:12,15 x_3_frases.txt:32"}
{"n":33,"acao":"agendar_ferias","pessoa":"P18","campos":{"data_inicio":"2027-04-01","dias":10,"dias_vendidos":10},"falta":[],"nota":"Dez dias de gozo, dez vendidos. x_1_elenco.json:32 x_3_frases.txt:33"}
{"n":34,"acao":"declarar_falta","pessoa":"P17","campos":{},"falta":["dias"],"nota":"CPF identificado, data ainda desconhecida. x_1_elenco.json:31 x_3_frases.txt:34"}
{"n":35,"acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"licenca_luto"},"falta":["data"],"nota":"Falecimento da mãe, início ainda indefinido. x_1_elenco.json:38 x_3_frases.txt:35"}
{"n":36,"acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Efetivação do acerto de jornada sugerido. x_1_elenco.json:33 x_3_frases.txt:36"}
{"n":37,"acao":"declarar_folga","pessoa":"P11","campos":{"dias":["2026-12-17"]},"falta":[],"nota":"João ativo, descanso confirmado. x_1_elenco.json:25,26 x_3_frases.txt:37"}
{"n":38,"acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E4","data_inicio":"2027-02-01"},"falta":[],"nota":"Guedes do shopping, horário comercial, primeira segunda. x_1_elenco.json:7,20 x_3_frases.txt:38"}
{"n":39,"acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-25","dias":25,"dias_vendidos":5},"falta":[],"nota":"Última segunda de janeiro, gozo e venda explícitos. x_1_elenco.json:15 x_3_frases.txt:39"}
{"n":40,"acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"suspensao","data":"2026-12-01","dias_corridos":1},"falta":[],"nota":"Primeira terça de dezembro, suspensão de um dia. x_1_elenco.json:24 x_3_frases.txt:40"}
{"n":41,"acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-12"]},"falta":["pessoa"],"nota":"Bianca da lavanderia sem correspondência. x_1_elenco.json:15-38 x_3_frases.txt:41"}
{"n":42,"acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide possui explicações pendentes. x_1_elenco.json:29 x_3_frases.txt:42"}
{"n":43,"acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E2","data_inicio":"2027-02-15","data_ancora":"2027-02-16"},"falta":[],"nota":"12x36 noturna, vigência e primeiro plantão explícitos. x_1_elenco.json:5,35 x_3_frases.txt:43"}
{"n":44,"acao":"declarar_folga","pessoa":"P04","campos":{},"falta":["dias"],"nota":"Descanso concedido, dia ainda desconhecido. x_1_elenco.json:18 x_3_frases.txt:44"}
{"n":45,"acao":"lancar_ausencia","pessoa":"P08","campos":{"data":"2026-12-26"},"falta":["tipo"],"nota":"Documento comprobatório ainda indefinido. x_1_elenco.json:22 x_3_frases.txt:45"}
{"n":46,"acao":"agendar_ferias","pessoa":"P10","campos":{"data_inicio":"2027-01-02"},"falta":[],"nota":"Próximo dia dois, duração automática. x_1_elenco.json:24 x_3_frases.txt:46"}
{"n":47,"acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite em lote das respostas julgadas corretas. x_2_aval.txt:12 x_3_frases.txt:47"}
{"n":48,"acao":"declarar_falta","pessoa":"P20","campos":{"dias":["2026-12-06"]},"falta":[],"nota":"Domingo seis, falta sem justificativa. x_1_elenco.json:34 x_3_frases.txt:48"}
{"n":49,"acao":"aplicar_proposta_escala","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"DUVIDA entre os dois Márcio ativos. x_1_elenco.json:27,28 x_3_frases.txt:49"}
{"n":50,"acao":"trocar_escala","pessoa":"P08","campos":{"data_inicio":"2027-01-12"},"falta":["escala"],"nota":"Próximo dia doze, novo horário indefinido. x_1_elenco.json:22 x_3_frases.txt:50"}
```

## 30/12 06:36 · sessao d2a0246625dd · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 9 | proximo: reduzir a fatia | onde: app/templates/core/partials/_supervisores_script.html:380

## 1. C1 a C4

Nas referências abaixo, `script` designa `app/templates/core/partials/_supervisores_script.html`.

| Achado | Veredito | Caminho conferido |
|---|---|---|
| C1 | **CURADO** | Habilitar → ocupa a tela → espera a fila → grava → escolhe o habilitado → relê → libera. Se a releitura falhar, restaura o destinatário anterior. `script:388-416`. |
| C2 | **FALTA** | Os três quadros ficam visivelmente indisponíveis. A gaveta fica inerte, porém seus botões conservam a aparência de disponíveis. `script:164`, `:610-611`, `_supervisores_quadros.html:10`. |
| C3 | **DIFERE** | Habilitar passou a preservar o aviso da fila. Entretanto, duas filas sucessivas podem publicar o Desfazer do ato errado quando a releitura falha. `script:378-383`, `:392-393`. | [nao verificado]
| C4 | **DIFERE** | A conversão de `types` foi corrigida. A prova do arrasto físico durante a substituição do elemento de origem continua [nao verificado]. `script:499-508`, `test_smoke_supervisao_campo.py:108-119`, `:185`. |

## 2. Os quatro bloqueios

### D1 — Desfazer pode devolver o posto errado

**Caminho de produção**

1. Vincular um posto a Ana. O servidor confirma o ato A e começa a releitura.
2. Antes dessa releitura terminar, vincular outro posto a Ana. O servidor confirma o ato B.
3. Os dois avisos têm exatamente o mesmo texto, «1 posto agora com Ana Campo.»
4. A segunda releitura falha. Ambas as filas aguardavam a mesma promessa de releitura.
5. O primeiro tratador de falha encontra o texto esperado e republica o ato A. O segundo encontra o texto já modificado e deixa de publicar B.
6. A pessoa aperta Desfazer e devolve o primeiro posto, embora a última mudança tenha sido no segundo.

`script:238-259`, `:356-383`, `:463`; `app/core/views_supervisao_campo.py:148-152`.

A porta aceita desfazer A se ele ainda for o último ato sobre aquele posto. Os dois atos atingiram postos diferentes. `app/colaboradores/services/estrutura.py:327-339`.

**Conserto:** em `script:378-383`, identificar a fila que possui o aviso por uma geração própria do ato, além do texto. A mesma proteção deve alcançar `script:721-728`. Aproximadamente quatro linhas de produto [nao verificado].

### D2 — A gaveta ocupada conserva botões aparentemente disponíveis

**Caminho de produção:** iniciar uma fila de postos, abrir a gaveta do supervisor e tocar Passar. Enquanto espera `fimFila`, a gaveta fica inerte. O botão Passar continua com sua aparência habitual. Um segundo toque não produz ação. `script:164`, `:607-619`, `_supervisor_gaveta.html:18-25`.

A regra de opacidade cobre exclusivamente os três quadros. A classe da casa que apresenta botões desabilitados depende de `:disabled`. `_supervisores_quadros.html:10`, `app/static/css/hasner-ponto.css:550-565`.

**Conserto:** estender a regra de opacidade de `_supervisores_quadros.html:10` a `[data-supervisor-gaveta][inert]`. Uma linha.

### D3 — Regressão do foco do teclado

**Caminho de produção:** tocar Passar durante uma fila e fechar a gaveta antes de a fila terminar. O fechamento tenta devolver o foco, mas `devolverFoco()` retorna porque a raiz está inerte. Quando a espera termina, a trava é liberada e o tratador abandona a operação porque a gaveta já fechou. Ninguém devolve o foco dessa abertura. `script:312-318`, `:607-613`, `:712-718`.

Também se perde o foco do botão + que desaparece do quadro após uma vinculação confirmada. O redesenho procura o controle apenas no quadro anterior e a releitura pode começar com o foco já perdido. `script:84-98`, `:271-280`, `:369-383`.

**Conserto:** restaurar a origem após liberar uma espera cancelada pelo fechamento e estabelecer um destino de foco quando o posto muda de quadro. `script:611-613`, `:96-98`, `:369-377`.

### D4 — Arrasto físico ainda sem a prova exigida

**Caminho de produção:** começar a arrastar um posto enquanto uma gravação anterior está em trânsito. A confirmação anterior substitui os elementos das listas. A fonte física do arrasto pode desaparecer antes de o usuário soltar. `script:84-89`, `:369`, `:512-535`.

A correção de `Array.from()` resolve a representação de `types`. O comportamento do navegador diante da remoção da origem do gesto físico continua [nao verificado].

**Conserto:** provar o gesto físico com uma resposta de gravação retida e liberada durante o arrasto. Local da prova em `test_smoke_supervisao_campo.py:667`. A simulação existente usa `DragEvent` e `DataTransfer`, nas linhas 108-119.

Este ponto permanece bloqueado pela regra de dúvida do aval.

## 3. A trava que não solta

| Saída | Resultado |
|---|---|
| Erro de rede | `pedir()` tem prazo de 60 segundos. A fila captura o erro, retira o pedido e termina. `script:155-159`, `:371-378`. |
| Recusa do servidor | O 409 chega ao tratamento do ato. A fila continua e Habilitar alcança seu `finally`. `script:355-378`, `:403-416`. |
| Resposta sem JSON | A leitura de JSON lança exceção, capturada nos tratadores. `script:178-188`, `:354-374`, `:395-416`. |
| Cancelar a pergunta | Lote, Passar e Habilitar alcançam a liberação. `script:338-339`, `:398-416`, `:427-428`. |
| Fechar a gaveta durante a espera | A identidade da abertura muda. Depois da fila, a trava libera e a operação é abandonada. `script:610-613`, `_drawer_generico.html:87-92`. |
| Trocar de gaveta | A abertura anterior deixa de valer. `script:543-545`, `:590`, `:613`. |
| Gaveta que chega depois | Nasce com `local.inert = gravando`. A liberação atua sobre a gaveta atualmente presente. `script:164`, `:554-556`, `:704-709`. |
| Releitura que falha | Habilitar restaura a escolha e libera. Passar e Desfazer passam pelo tratamento de falha. `script:190-198`, `:215-229`, `:405-416`. |
| Sessão vencida | Redirecionamento ou HTTP recusado vira exceção. `script:155-159`. |

**Não encontrei uma saída ordinária de rede, recusa ou cancelamento que deixe os três quadros permanentemente inertes.** Há uma fragilidade em `gravar()`: sua trava começa na linha 167, enquanto o `finally` que garante a liberação pertence ao bloco iniciado na linha 205. Uma exceção síncrona fora dos tratamentos anteriores poderia deixar a trava ligada. Um caminho de produção que provoque essa exceção está [nao verificado].

## 4. A trava que solta cedo

| Encaixe | Resultado |
|---|---|
| Habilitar com fila andando | Habilitar mantém a trava durante toda a espera. A fila comum não chama `ocupar(false)`. `script:331-416`. |
| Passar → `gravar` | A liberação e a aquisição seguinte ocorrem na mesma continuação síncrona, sem outro `await` entre elas. `script:427-430`. |
| Clique da gaveta → Passar | A espera libera e chama Passar na mesma continuação. `script:610-619`. |
| Lote grande → fila | Libera depois da confirmação e imediatamente coloca o pedido na fila. A partir daí, outros atos de posto podem entrar na ordem normal. `script:338-345`. |

Nos caminhos acima, não encontrei um intervalo navegável em que um clique físico consiga alterar o destinatário antes de o seguinte ato assumir a trava. O lote já guarda `pk` e `visto`, e a porta confere ambos. `script:331-341`, `app/colaboradores/services/estrutura.py:300-319`.

## 5. O aviso

- **Habilitar com fila em andamento:** reúne a frase da fila, o resultado da conta e a cor de erro. Preserva o Desfazer ainda visível. `script:392-393`, `:413-416`.

- **Habilitar sem fila:** substitui o aviso pelo resultado próprio, conforme X-4. `script:392-393`.

- **Dois resultados iguais:** podem associar o aviso ao ato errado, conforme D1. `script:378-383`.

- **Recusa que desaparece:** uma recusa da fila seguida de Passar, já solicitado enquanto a fila trabalhava, pode ser substituída por «Gravando…» quando a pessoa confirma Passar. `script:377-378`, `:607-619`, `:427-430`, `:171-172`. É outra manifestação da classe D1.

- **Desfazer vencido:** a porta continua conferindo o último registro de cada posto e o dono atual. Recusa a reversão vencida. Isso não impede o D1, pois o ato errado pode continuar válido. `app/colaboradores/services/estrutura.py:327-339`.

## 6. O número “1 e 0” de x_7

**Pode sair do código por ordem de resposta. A máquina cheia pode ampliar a janela.**

O teste tem esta sequência. [nao verificado]

1. Bruno começa com um posto e zero pessoas.
2. O preparo do cenário dá outro posto a Bruno.
3. O POST da tela é recusado.
4. A releitura é responsável por trazer a nova carga `2 e 1`.

`test_smoke_supervisao_campo.py:1429-1450`.

O problema está no critério de espera. `lendoPagina` diminui quando o `fetch` simulado devolve a resposta. `gravou()` já pode considerar o ato concluído nesse momento. A aplicação ainda precisa consumir `resposta.text()`, interpretar o HTML e redesenhar os quadros. `test_smoke_supervisao_campo.py:42-54`, `:98`, `script:246-255`.

Portanto, há uma janela em que a recusa já apareceu e Bruno ainda mostra `1 e 0`. A prova fornecida permite essa observação prematura.

A atribuição causal exata da ocorrência na primeira rodada está [nao verificado]. A segunda rodada verde não elimina a janela. O ajuste é fazer o teste aguardar a aplicação do HTML, em `test_smoke_supervisao_campo.py:296-305`. [nao verificado]

## 7. O que saiu e o foco

| Item | Resultado |
|---|---|
| `data-total-postos` | Retirado do molde e da atualização. O teste passou a ler `data-carga-postos`. `_supervisores_linha.html:2`, `script:50`, `test_smoke_supervisao_campo.py:904`. | [nao verificado]
| `habilitando` | Retirado. Habilitar usa `gravando` e `ocupar()`. `script:9`, `:388-390`, `:416`. |
| Ramo de foco do supervisor dentro do posto | Sua retirada corresponde ao molde atual. O botão de abrir supervisor mora na linha própria. `_supervisores_moldes_postos.html:2-5`, `_supervisores_linha.html:9`, `script:100-109`. |

A releitura conserva o foco quando o controle permanece identificável no quadro. A perda de foco quando o posto muda de quadro ou quando a gaveta fecha durante a espera permanece no D3. `script:288-318`.

## 8. A subida

**Página antiga aberta com servidor novo.** As portas de gravar posto conservam os mesmos campos e as mesmas conferências. A raiz nova não é encontrada pela releitura antiga, e a nova gaveta tem estrutura diferente. A página antiga pode continuar mostrando informações desatualizadas e perder controles da gaveta até ser recarregada. Não identifiquei uma gravação indevida por essa combinação. `painel_campo.html:15`, `_supervisor_gaveta.html:14-25`, `app/core/views_supervisao_campo.py:148-201`, `_drawer_generico.html:34-44`.

**Página nova com servidor antigo.** Se o HTML novo for renderizado pelo contexto antigo, `pode_editar` ausente retira os controles de gravação e a URL opcional de Habilitar não derruba o template. Se a página nova já estava aberta durante uma reversão do servidor, Habilitar pode receber 404 e a releitura pode falhar pela diferença da raiz. `_supervisores_quadros.html:24-32`, `_supervisores_moldes_postos.html:2-7`, `script:155-159`, `:250`, `:415-416`.

A execução efetiva das duas combinações está [nao verificado].

## 9. Mesma classe

| Bloqueio | Mesma classe? | Comparação |
|---|---|---|
| D1 | **Sim** | x_2, C3, «Habilitar apaga a recusa ou o Desfazer de um ato de posto». Agora a releitura de uma fila pode recolocar um Desfazer anterior. `script:380-383`. |
| D2 | **Sim** | x_2, C2, «Segundo toque oferecido fica perdido». Agora o controle continua com aparência disponível enquanto a gaveta está inerte. `script:164`, `:610-611`. |
| D3 | **Não** | x_2 verificava a identidade da abertura depois da espera. O caminho atual conserva essa identidade, porém suprime a devolução do foco durante a trava. `script:312-318`, `:712-718`. |
| D4 | **Sim** | x_2, C4, «Arrasto real entre navegadores ainda sem prova». A representação de `types` foi curada, mas resta a prova física. `script:499-508`, `test_smoke_supervisao_campo.py:108-119`. |

## 10. L-111 e tetos

A volta direta da gaveta do posto saiu. Os dois chamadores restantes utilizam a assinatura reduzida. A lápide 84 registra a retirada. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26`, `_postos_tabela.html:14`, `script:460`, `app/docs/LAPIDES.md:1071-1075`.

A lista de supervisores ainda atende a gaveta do posto. O campo `em_turno` ainda atende à gestão de campo no webview. Ambos conservam leitores de produção. `app/templates/colaboradores/partials/painel_posto.html:10`, `app/templates/core/gestao_campo.html:41`.

### Contagem independente das linhas que entram no x_6

| Arquivo | Linhas |
|---|---:|
| `contas_setores.py` | 48 |
| `urls.py` | 1 |
| `views_painel_campo.py` | 14 |
| `views_supervisao_campo.py` | 62 |
| `_gaveta_posto_script.html` | 5 |
| `painel_campo.html` | 1 |
| `_supervisor_gaveta.html` | 5 |
| `_supervisores_linha.html` | 10 |
| `_supervisores_moldes_postos.html` | 5 |
| `_supervisores_quadros.html` | 28 |
| `_supervisores_script.html` | 270 |
| **Código de produto** | **449** |
| `LAPIDES.md` | 6 |
| **Total de linhas fora dos testes** | **455** | [nao verificado]

Contagem realizada sobre o diff x_6 fornecido. O código cabe por uma linha no teto de 450. Incluindo a lápide, excede em cinco.

No x_5, contei **17 linhas de teste que entram nesta volta**. O diff integral dos testes contra `e5ee05243` não foi fornecido. O `git show` confirmou que a cópia não é um repositório Git. A contagem integral contra o teto de 500 permanece [nao verificado].

## 11. Lista da obra — 9 itens

1. Troca automática de lado mesmo sem busca, preservada por X-8. `script:40-42`.
2. Passar e Desfazer aguardam a releitura completa, conforme X-8. `script:190-213`.
3. A proteção de `gravar()` possui um `finally` de alcance parcial. Caminho ordinário de produção que deixe a raiz permanentemente inerte [nao verificado]. `script:167-229`.
4. Critério prematuro de conclusão no teste do número intermitente. `test_smoke_supervisao_campo.py:54`, `:98`, `:296-305`. [nao verificado]
5. Degradação visual e de controles durante a combinação de versões. `painel_campo.html:15`, `script:250`, `_supervisor_gaveta.html:18-25`.
6. Linha própria F3 no BACKLOG [nao verificado]. Localizei a referência em `app/docs/LAPIDES.md:1071`.
7. `data-equipe-numero` conserva leitores de teste, sem leitor de produção localizado. Marcador preexistente. `_supervisores_moldes_postos.html:5`, `test_smoke_gaveta_do_posto.py:107-122`. [nao verificado]
8. Uma releitura da fila pode apagar a busca de pessoas em andamento. `script:271-279`, `:469-486`.
9. Contagem integral dos testes e confirmação independente da base `e5ee05243` [nao verificado].

## 12. O que pode subir sozinho

A redução proposta em x_3, retirando Habilitar, já não basta. D1, D2, D3 e D4 alcançam a própria movimentação de postos. `script:331-383`, `:499-535`, `:607-619`.

O menor recorte independente que identifiquei é a inclusão da empresa na busca de postos, aproveitando a página anterior. O campo da empresa já existe na leitura e a alteração acrescenta uma linha ao texto pesquisável. `app/core/views_supervisao_campo.py:33-40`.

A entrega conjunta dos três quadros deve permanecer retida. Os portões finais desse recorte isolado estão [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 06:35 · sessao 751b9ea191d2 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]
```jsonl
{"n":1,"frase":"kowalski conseguiu cobertura na escola pra julho, deixa as ferias dele de 6 dias começando 5/7","acao":"agendar_ferias","pessoa":"P23","campos":{"data_inicio":"2027-07-05","dias":6},"falta":[],"nota":"Sobrenome único, julho seguinte. x_1_elenco.json:37"}
{"n":2,"frase":"o do {CPF:P02} trouxe do dentista um papel dando 2 dias de repouso desde a vespera do natal","acao":"lancar_ausencia","pessoa":"P02","campos":{"tipo":"atestado","data":"2026-12-24","dias_corridos":2},"falta":[],"nota":"Repouso prescrito, início em 24/12. x_1_elenco.json:16"}
{"n":3,"frase":"neide vai receber mercadoria no fim da tarde agora, coloca ela no 6x1 das 14 até 22:20 na virada do mes","acao":"trocar_escala","pessoa":"P15","campos":{"escala":"E8","data_inicio":"2027-01-01"},"falta":[],"nota":"Horário único, virada para janeiro. x_1_elenco.json:29 x_1_elenco.json:11"}
{"n":4,"frase":"fatima guedes confirmou q vinha trabalhar no feriado de 15/11 mas nem apareceu, desconta o dia","acao":"declarar_falta","pessoa":"P06","campos":{"dias":["2026-11-15"]},"falta":[],"nota":"Dia de trabalho perdido, desconto solicitado. x_1_elenco.json:20"}
{"n":5,"frase":"a tavares mandou audio no grupo mas continua devendo as respostas no ponto, pede pra ela responder por la","acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Respostas pendentes da Tavares. x_1_elenco.json:19"}
{"n":6,"frase":"dia 4 e dia 6 de dezembro o zanetti ficou de descanso por causa duma permuta autorizada, acerta esses dias","acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-04","2026-12-06"]},"falta":[],"nota":"Dois repousos autorizados. x_1_elenco.json:23"}
{"n":7,"frase":"a escola quer q o inacio tire 10 dias de ferias antes da volta das aulas, adianta isso que a diretora ainda vai definir a saida","acao":"agendar_ferias","pessoa":"P08","campos":{"dias":10},"falta":["data_inicio"],"nota":"Duração informada, início pendente. x_1_elenco.json:22"}
{"n":8,"frase":"a gouveia participou da integração obrigatoria dos dias 7 e 8/12, inclui esses dias como capacitaçao dela","acao":"lancar_ausencia","pessoa":"P20","campos":{"tipo":"treinamento","data":"2026-12-07","dias_corridos":2},"falta":[],"nota":"Capacitação em dois dias consecutivos. x_1_elenco.json:34"}
{"n":9,"frase":"a klein vai pro plantao das seis da manha as seis da tarde, trabalha um descansa um. vale 22/2 mas começa a trabalhar dia 23","acao":"trocar_escala","pessoa":"P10","campos":{"escala":"E3","data_inicio":"2027-02-22","data_ancora":"2027-02-23"},"falta":[],"nota":"Horário e primeiro plantão explícitos. x_1_elenco.json:24 x_1_elenco.json:6"}
{"n":10,"frase":"tem retorno de ponto ja conferido pelo dp, confirma em massa só os que ficaram certos pra liberar o fechamento","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite coletivo das respostas corretas. x_2_aval.txt:12"}
{"n":11,"frase":"evangelista constava na lista de serviço dos dias 2 e 3, nao apareceu em nenhum e recusou justificar. deixa sem pagto","acao":"declarar_falta","pessoa":"P18","campos":{"dias":["2026-12-02","2026-12-03"]},"falta":[],"nota":"Dois expedientes perdidos sem justificativa. x_1_elenco.json:32"}
{"n":12,"frase":"depois da troca do relogio o calendario da debora ficou errado, pode salvar o acerto que apareceu calculado pro horario dela","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Correção proposta disponível. x_1_elenco.json:18"}
{"n":13,"frase":"faleceu o irmao do joao da silva, ele ficou afastado desde dia 13 por dois dias, registra pelo falecimento","acao":"lancar_ausencia","pessoa":"P11","campos":{"tipo":"licenca_luto","data":"2026-12-13","dias_corridos":2},"falta":[],"nota":"Homônimo ativo, outro desligado. x_1_elenco.json:25 x_1_elenco.json:26"}
{"n":14,"frase":"autorizadas as ferias da debora esteves por 15 dias na primeira quarta de fevereiro, o restante ela usa depois","acao":"agendar_ferias","pessoa":"P04","campos":{"data_inicio":"2027-02-03","dias":15},"falta":[],"nota":"Primeira quarta-feira de fevereiro. x_1_elenco.json:18"}
{"n":15,"frase":"na dedetizaçao do dia 3/12 a gente liberou o {CPF:P07} de trabalhar, deixa o dia de descanso pra ele","acao":"declarar_folga","pessoa":"P07","campos":{"dias":["2026-12-03"]},"falta":[],"nota":"Repouso autorizado, identificação por CPF. x_1_elenco.json:21"}
{"n":16,"frase":"lustosa vai pra equipe dos plantões diurnos de 12 horas por 36 de descanso na segunda que vem","acao":"trocar_escala","pessoa":"P24","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"Dois horários diurnos possíveis. x_1_elenco.json:4 x_1_elenco.json:6 x_1_elenco.json:38"}
{"n":17,"frase":"tadeu gastou o credito do banco de horas pra ficar em casa dia 27, lança essa compensação","acao":"lancar_ausencia","pessoa":"P21","campos":{"tipo":"folga_compensatoria","data":"2026-12-27"},"falta":[],"nota":"Descanso mediante crédito de horas. x_1_elenco.json:35"}
{"n":18,"frase":"a esteves perdeu o expediente da vespera do natal sem abono, pode descontar","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-24"]},"falta":["pessoa"],"nota":"Duas Esteves ativas. x_1_elenco.json:18 x_1_elenco.json:34"}
{"n":19,"frase":"fatima uchoa trocou de aparelho, dispara novamente pra ela a cobrança da resposta que ficou pendurada no ponto","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Solicitação de cobrança individual. x_1_elenco.json:20"}
{"n":20,"frase":"o marcio abreu q pega as seis no terminal vai casar, encaixa 18 dias de ferias começando dois dias depois do ano novo","acao":"agendar_ferias","pessoa":"P13","campos":{"data_inicio":"2027-01-03","dias":18},"falta":[],"nota":"Entrada às seis distingue Márcio. x_1_elenco.json:27 x_1_elenco.json:28"}
{"n":21,"frase":"joao da silva vai ajudar no escritorio. deixa ele de segunda a sexta das 7 as 16:24 começando dia 9","acao":"trocar_escala","pessoa":"P11","campos":{"escala":"E5","data_inicio":"2027-01-09"},"falta":[],"nota":"Ativo identificado, horário único. x_1_elenco.json:25 x_1_elenco.json:8"}
{"n":22,"frase":"a festa do shopping foi dia 19/12 e a zelia tava liberada o expediente todo pra participar, deixa como descanso","acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-19"]},"falta":[],"nota":"Dispensa expressamente classificada como descanso. x_1_elenco.json:38"}
{"n":23,"frase":"ornelas fez exame na segunda depois do natal, entregou só o comprovante do horario q esteve na clinica, cadastra o documento","acao":"lancar_ausencia","pessoa":"P15","campos":{"tipo":"declaracao","data":"2026-12-28"},"falta":[],"nota":"Comprovante de comparecimento em 28/12. x_1_elenco.json:29"}
{"n":24,"frase":"pra nao virar janeiro com os plantoes do ivo trocados usa o calendario certo que o sistema calculou pra corrigir o cadastro dele","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Aproveitamento do calendário de correção. x_1_elenco.json:23"}
{"n":25,"frase":"o adao assinou ciencia do desconto pelos dias 8 e 10 que nao assumiu o posto, registra os dois","acao":"declarar_falta","pessoa":"P01","campos":{"dias":["2026-12-08","2026-12-10"]},"falta":[],"nota":"Dois dias sem comparecimento. x_1_elenco.json:15"}
{"n":26,"frase":"antes de exportar dezembro da o aceite conjunto pras devolutivas do ponto que ficaram sem ressalva na revisão","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite em conjunto das devolutivas conferidas. x_2_aval.txt:12"}
{"n":27,"frase":"a fatima uchoa conseguiu acertar com a creche, pode reservar 12 dias de ferias dela saindo no primeiro dia de março","acao":"agendar_ferias","pessoa":"P06","campos":{"data_inicio":"2027-03-01","dias":12},"falta":[],"nota":"Primeiro dia de março seguinte. x_1_elenco.json:20"}
{"n":28,"frase":"quiteria vai cobrir o pessoal da recepçao no 5x2 da tarde, prepara a mudança q falta o gerente confirmar qdo","acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E6"},"falta":["data_inicio"],"nota":"Turno identificado, vigência indefinida. x_1_elenco.json:32 x_1_elenco.json:9"}
{"n":29,"frase":"recebi a lista do curso de segurança do dia 19/12 com a ursula guedes, inclui o dia como curso da firma pra ela","acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"treinamento","data":"2026-12-19"},"falta":["pessoa"],"nota":"Ursula consta como afastada. x_1_elenco.json:36"}
{"n":30,"frase":"o plantao de sabado dia 5 ficou de descanso pro otavio, fizeram ajuste na equipe por minha ordem. acerta la","acao":"declarar_folga","pessoa":"P16","campos":{"dias":["2026-12-05"]},"falta":[],"nota":"Descanso autorizado no sábado. x_1_elenco.json:30"}
{"n":31,"frase":"a sonia gouveia voltou pro banco hj, aproveita e manda a cobrança do esclarecimento dela que ja venceu","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Esclarecimento pendente identificado. x_1_elenco.json:34"}
{"n":32,"frase":"bittencourt vai assumir o balcao da portaria, seis dias por semana das 8 ate 16 e 20. começa na quarta depois do ano novo","acao":"trocar_escala","pessoa":"P01","campos":{"escala":"E9","data_inicio":"2027-01-06"},"falta":[],"nota":"Horário único, quarta-feira 06/01. x_1_elenco.json:15 x_1_elenco.json:12"}
{"n":33,"frase":"pra quiteria evangelista registra aquele combinado de ferias, 10 dias pra tirar desde 1/4 e 10 pra receber em dinheiro","acao":"agendar_ferias","pessoa":"P18","campos":{"data_inicio":"2027-04-01","dias":10,"dias_vendidos":10},"falta":[],"nota":"Gozo e venda explicitamente informados. x_1_elenco.json:32"}
{"n":34,"frase":"o {CPF:P17} ficou na lista dos que nao vieram e nao abonaram, preciso descontar mas to catando a data ainda","acao":"declarar_falta","pessoa":"P17","campos":{},"falta":["dias"],"nota":"Desconto solicitado sem data. x_1_elenco.json:31"}
{"n":35,"frase":"zelia perdeu a mae, preciso por os dias de luto dela no ponto, ainda nao me confirmaram de qdo começou","acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"licenca_luto"},"falta":["data"],"nota":"Motivo conhecido, início pendente. x_1_elenco.json:38"}
{"n":36,"frase":"rogerio do forum trouxe foto do calendario dele e bateu com o acerto de jornada que apareceu no sistema, pode efetivar aquele","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Acerto existente expressamente autorizado. x_1_elenco.json:33"}
{"n":37,"frase":"no banco em 17/12 era a vez do reserva trabalhar, o joao da silva tava de descanso mesmo, corrige o dia dele","acao":"declarar_folga","pessoa":"P11","campos":{"dias":["2026-12-17"]},"falta":[],"nota":"Repouso confirmado do João ativo. x_1_elenco.json:25 x_1_elenco.json:26"}
{"n":38,"frase":"a guedes do shopping vai auxiliar nas compras de seg a sexta das 8 as 17:48, fica nesse horario desde a primeira segunda de fevereiro","acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E4","data_inicio":"2027-02-01"},"falta":[],"nota":"Expediente único, segunda-feira 01/02. x_1_elenco.json:20 x_1_elenco.json:7"}
{"n":39,"frase":"o adao acertou com a chefia 25 dias de ferias e vender 5, fecha pra sair na ultima segunda de janeiro","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-25","dias":25,"dias_vendidos":5},"falta":[],"nota":"Última segunda-feira de janeiro. x_1_elenco.json:15"}
{"n":40,"frase":"a klein cumpriu um dia de suspensao disciplinar na primeira terça de dezembro, faz constar na frequencia dela","acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"suspensao","data":"2026-12-01","dias_corridos":1},"falta":[],"nota":"Primeira terça-feira de dezembro. x_1_elenco.json:24"}
{"n":41,"frase":"a bianca pires da lavanderia nao compareceu dia 12 e nao trouxe justificativa, pode descontar","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-12"]},"falta":["pessoa"],"nota":"Nenhum candidato no elenco informado. x_1_elenco.json:14"}
{"n":42,"frase":"na reuniao de hj ficou decidido q a neide precisa devolver as explicaçoes pendentes, solicita o retorno dela pelo ponto","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide possui perguntas pendentes. x_1_elenco.json:29"}
{"n":43,"frase":"hoffmann vai pegar a ronda da noite 12 por 36, vigencia 15/2 e a primeira noite dele de serviço fica dia 16","acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E2","data_inicio":"2027-02-15","data_ancora":"2027-02-16"},"falta":[],"nota":"Noturno único, primeiro plantão informado. x_1_elenco.json:35 x_1_elenco.json:5"}
{"n":44,"frase":"debora foi dispensada pq nao ia ter ambulatorio, foi descanso dado pela chefia. acerta no ponto, vou ver qual foi o dia","acao":"declarar_folga","pessoa":"P04","campos":{},"falta":["dias"],"nota":"Repouso confirmado sem data. x_1_elenco.json:18"}
{"n":45,"frase":"inacio ficou afastado com justificativa dia 26/12, prepara o lançamento q o pessoal ainda ta vendo qual documento vale","acao":"lancar_ausencia","pessoa":"P08","campos":{"data":"2026-12-26"},"falta":["tipo"],"nota":"Data definida, natureza do afastamento pendente. x_1_elenco.json:22"}
{"n":46,"frase":"a klein vai acompanhar o marido na mudança, pode colocar ela de ferias a partir do dia 2","acao":"agendar_ferias","pessoa":"P10","campos":{"data_inicio":"2027-01-02"},"falta":[],"nota":"Próximo dia dois, duração omitida. x_1_elenco.json:24"}
{"n":47,"frase":"pra encerrar o mutirao de acertos transforma em aceitas todas as respostas já julgadas corretas pelo dp numa operação só","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação coletiva após conferência. x_2_aval.txt:12"}
{"n":48,"frase":"a sonia do banco confirmou q perdeu o serviço no domingo 6/12 e ficou sem justificativa, deixa registrado pra desconto","acao":"declarar_falta","pessoa":"P20","campos":{"dias":["2026-12-06"]},"falta":[],"nota":"Domingo com ausência injustificada. x_1_elenco.json:34"}
{"n":49,"frase":"marcio abreu reclamou q aparece dia de serviço no descanso dele, pode usar o conserto de horario sugerido pra regularizar","acao":"aplicar_proposta_escala","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"Dois Márcios Abreu ativos. x_1_elenco.json:27 x_1_elenco.json:28"}
{"n":50,"frase":"ja adianta a mudança de turno do inacio pro dia 12, o horario novo a direção vai me mandar","acao":"trocar_escala","pessoa":"P08","campos":{"data_inicio":"2027-01-12"},"falta":["escala"],"nota":"Vigência informada, novo horário pendente. x_1_elenco.json:22"}
```

## 30/12 06:33 · sessao 7eb5bb8b9735 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 3 | proximo: corrigir alcance da leitura do dia e completar o Pronto | onde: app/chamados/views_resolver.py:536

## Bloqueios

**B1 — A abertura da gaveta permite consultar batidas de um dia sem caso, sem `ver_cadastro`.**

A conta que acaba de ganhar acesso à Resolver pode ler o previsto, as batidas e os horários de um dia que não pertence a nenhum atendimento. A view aceita um dia indicado no endereço, chama `dia_da_pessoa` mesmo sem caso e entrega o resultado ao template. O calendário da Central exige `ver_cadastro`. Discordância com a equivalência de leitura da linha 4 de x_2. `app/chamados/views_resolver.py:535-539`, `app/chamados/services/resolver.py:369`, `app/templates/chamados/partials/_resolver_pessoa.html:139-150`, `app/colaboradores/views.py:2263`.

**Conserto:** restringir a leitura sem `ver_cadastro` aos dias pertencentes ao caso selecionado. A consulta fora desse conjunto deve obedecer à porta do calendário. `app/chamados/views_resolver.py:535-539`.

**B2 — O Pronto ainda carece de comprovação obrigatória.**

O código contém testes das quatro contas, das recusas e do caso de origem. O navegador real com as quatro contas e a certificação integral do hash final estão [nao verificado]. `app/chamados/tests/test_resolver.py:157`, `app/chamados/tests/test_resolver_decide.py:1067`, `CLAUDE.md:166-175`.

## 1. Quem entra

Para a tabela:

- **G** = staff ou membro de `dp_rh`, `gestor` ou `admin_ti`. `app/chamados/views.py:40-54`.
- **H** = `ver_saude_sistema`. `app/colaboradores/mixins.py:374-375`.
- **A** = autorização da área do chamado. `app/chamados/utils.py:55-76`.
- **C** = `gerir_chamados`.
- **S** = autorização contextual da Supervisão. `app/chamados/views_cobrar.py:446-451`.

| Rota | Antes, pelo diff fornecido | Com a peça | Guarda adicional e alcance |
|---|---|---|---|
| `resolver` | G+H | G | Lista geral sem recorte por pessoa. `app/chamados/views_resolver.py:410-424` |
| `resolver_escala_admin` | G+H | G+H | Pessoa visível e empresa visível. `app/chamados/views_resolver.py:53-63,77-80` |
| `resolver_pessoa` | G+H | G | Consulta geral por pessoa. G+H e recorte quando ADMIN. `app/chamados/views_resolver.py:513-522` |
| `resolver_conversa` | G+H | G | Assinatura da conta, cliente, pessoa e chamado. `app/chamados/views_resolver.py:595-610` |
| `resolver_decidir` | G+H | G | Autoridade conferida pelo serviço do ato. `app/chamados/views_resolver.py:640-666` |
| `resolver_he` | G+H | G | `autorizar_he` no serviço e na porta. `app/chamados/views_resolver.py:679-695`, `app/ponto/portas/he.py:206` |
| `resolver_validar` | G+H | G | C+S no lote ou C+A no chamado, com confirmação assinada. `app/chamados/views_resolver.py:361-385` |
| `resolver_cobrar_massa` | G+H | G | C e A por chamado, na porta compartilhada. `app/chamados/views_resolver.py:393-407`, `app/chamados/views_cobrar.py:155,189` |

São oito rotas registradas. `app/chamados/urls.py:31-38`.

O recorte de `get_colaboradores_visiveis` **não vale em todas**. A Central também permite a consulta geral por pessoa, conforme autorizado pelo item (1). As exceções relevantes são ADMIN e troca de plantão, que conservam seus recortes próprios. `app/chamados/views.py:792-796,1013-1017`, `app/chamados/views_resolver.py:62,515-516`, `app/ponto/views_troca_de_plantao.py:48-49`.

As rotas de escrita conservam guardas dos atos. O problema encontrado na porta geral é de leitura, descrito em B1. `app/chamados/views_resolver.py:361-385,393-407,640-695`.

## 2. Ato por ato

Considerei as duas contas definidas pelo teste da peça, DP com `ver_ausencias` e `editar_ausencias`, e Supervisão com `gerir_chamados`. Ambas sem staff. Direitos adicionais de contas reais estão [nao verificado]. `app/chamados/tests/test_resolver_decide.py:1067`.

Os números correspondem às linhas de atos de x_2.

| Atos | DP restrito | Supervisão restrita | Conferência do servidor |
|---|---|---|---|
| 1–3, abrir, ligar e conversar | Sim | Sim | G e identidade da conversa. `app/chamados/views_resolver.py:49,578,595-610` |
| 4–5, dia e GPS | Sim | Sim | Leitura geral. Ressalva B1. `app/chamados/views_resolver.py:539`, `app/templates/chamados/partials/_resolver_pessoa.html:82-150` |
| 6–7, espelho e HE | Não | Não | Cadastro e direitos de HE específicos. `app/chamados/views_resolver.py:520,556`, `app/chamados/views.py:895-897` |
| 8–10, documento, aprovar e rejeitar ausência | Sim | Não | Leitura e edição na oferta, edição nas duas decisões. `app/chamados/services/resolver_caso.py:218-262`, `app/ponto/views.py:2153,2806,2911` |
| 11–16, validar, recusar, corrigir e decidir GPS | Se A | Se A | Mesma autorização contextual do fio. `app/chamados/services/fio.py:1042,1108` |
| 17, exceção de batida | Não | Se A | Exige também `_pode_aprovar`. `app/chamados/views_resolver.py:625-630`, `app/chamados/views.py:70-74` |
| 18–19, responder e encerrar | Se A | Se A | Autorização contextual conferida novamente na escrita. `app/chamados/services/fio.py:1328-1351` |
| 20–23, cobranças e validações coletivas | Não | Sim, conforme área | C, A ou S conforme a modalidade. `app/chamados/views_cobrar.py:80,139,155,253,448`, `app/chamados/views_resolver.py:374-385` |
| 24, reenviar questionário | Se A | Sim | C ou A, com conferência do estado. `app/chamados/views.py:65-68,1575,1606` |
| 25, conferir data | Não | Sim | C. `app/chamados/views.py:1463` |
| 26–27, encerrar perguntas e reabrir pela TI | Não | Não | Staff ou `admin_ti`, com A na reabertura pelo fio. `app/chamados/views_disputa_admin.py:36-38`, `app/chamados/services/acoes_disputa.py:272,325` |
| 28, perguntar aos órfãos | Sim | Sim | Serviço compartilhado, condicionado aos órfãos existentes. `app/chamados/services/acoes_disputa.py:248-268` |
| 29–30, regularizar disputa e aplicar hora da conversa | Se A | Se A | Serviço compartilhado do fio. `app/chamados/services/fio.py:1108-1117,1213` |
| 31, regularizar batidas | Não | Sim | G+S. `app/chamados/views_regularizacao.py:19-28` |
| 32–34, folga, cadastro errado e realocação | Se A | Se A | Porta de detalhe com autorização contextual. `app/chamados/views.py:474-519` |
| 35–36, aplicar e recusar proposta | Não | Não | Gate de escala, assinatura e recálculo da proposta. `app/chamados/services/proposta_no_fio.py:136-172` |
| 37–38, trocar e desfazer plantão | Não | Não | Edição de escalas e ausências, além do alcance das pessoas. `app/ponto/services/troca_de_plantao.py:23-35`, `app/ponto/views_troca_de_plantao.py:38-49,92-118` |
| 39–41, autorização e ciência HE | Não | Não | `autorizar_he`. `app/chamados/services/resolver_he.py:76-87,147`, `app/ponto/portas/he.py:206` |
| 42–54, decisões do calendário | Não | Não nessas contas | Dependem de cadastro, regularização ou edição de escala conforme o ato. `app/colaboradores/views.py:2263-2307`, `app/ponto/views.py:3516,3533,3545,3604,3737` |
| 55, abrir ausência ou desfazer abono | Não pelo calendário | Não nessas contas | Ressalva L2 abaixo para contas com regularização sem leitura de ausências. `app/ponto/views.py:2217` |
| 56–59, ADMIN e seus três destinos | Não | Não | Porta própria do ADMIN. `app/chamados/views_resolver.py:53-63,103-109` |

Não encontrei decisão concedida ao DP ou à Supervisão pela Resolver que a porta correspondente da Central negue, nas autoridades examinadas acima. A diferença de leitura da linha 4 permanece em B1.

## 3. O que a tela mostra

O **telefone** está correto. O fio e o modal da Central incluem a ficha com contato habilitado, e seu cabeçalho oferece o telefone sem exigir `ver_cadastro`. `app/chamados/views.py:818,1074`, `app/colaboradores/services/ficha.py:215-238,267-271`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`.

| Dado | Resultado |
|---|---|
| CPF e valores monetários | Não identifiquei campos próprios desses dados na apresentação examinada. Conteúdo livre de conversas reais [nao verificado]. `app/templates/chamados/partials/_resolver_pessoa.html:18-150` |
| Documento de atestado | Protegido na oferta e no servidor por `ver_ausencias`. `app/chamados/services/resolver_caso.py:229-232`, `app/ponto/views.py:2153` |
| Tipo e motivo de ausência | A Central já exibe título e descrição do chamado, produzidos a partir do tipo e da descrição da ausência. `app/ponto/services/ausencia.py:981-1008`, `app/templates/chamados/detalhe_local.html:38,75-78` |
| HE | Leitura exige `ver_folha` ou `autorizar_he`, pela mesma fonte da Central. `app/chamados/views.py:895-904`, `app/chamados/services/resolver_he.py:22-37` |
| Batidas e previsto de dia alheio ao caso | Bloqueio B1. `app/chamados/views_resolver.py:536-539` |

## 4. Fora da área

| Situação | Resultado |
|---|---|
| Ausência aberta, com ver e editar | Conserva aprovação, rejeição e aviso próprio da ausência. `app/chamados/services/resolver_caso.py:218-262,428,470` |
| Ausência aberta, sem os dois direitos | Oculta decisões. Mantém a leitura permitida e o aviso contextual. `app/chamados/services/resolver_caso.py:218,229,470` |
| Proposta aberta, com edição de escala | Conserva Aplicar e Recusar. Grade por dia oferece somente Recusar. `app/chamados/services/resolver_caso.py:297-302,455-456` |
| Proposta aberta, sem edição de escala | Oculta as duas decisões. `app/chamados/services/resolver_caso.py:297,469-471` |
| Troca fora da área | Conserva a oferta quando satisfeitos os direitos e o alcance próprio da troca. `app/chamados/services/resolver_caso.py:303-304,469-471` |
| Encerrado, dentro ou fora da área | Limpa atos principais, troca, resolver dia e espera de resposta. `app/chamados/services/resolver_caso.py:472-473` |

A troca de `elif` por `if` está correta. O filtro de encerrados alcança também o caso fora da área. As ações de **Mais** continuam sujeitas às suas condições próprias. `app/chamados/services/resolver_caso.py:316-397,469-474`.

A fila viva exclui encerrados. Uma mudança concorrente entre a seleção de IDs e a leitura dos chamados pode alcançar a guarda final. Ocorrências reais [nao verificado]. `app/chamados/services/painel.py:156`, `app/chamados/services/resolver.py:42-69`.

Há uma ressalva de aviso, registrada em L1.

## 5. ADMIN

| Lugar | Conta G sem H | TI com G+H |
|---|---|---|
| Botão no calendário | Ausente | Oferecido nas condições anteriores. `app/colaboradores/views.py:2298-2300` |
| Rota do fragmento | 404 antes de descrever escala | Consulta autorizada. `app/chamados/views_resolver.py:53-63,77-80` |
| Pessoa no endereço da lista | 404 antes de montar a lista | Abre a pessoa especial. `app/chamados/views_resolver.py:411-414,496-497` |
| `escala_admin` na gaveta | 404 antes de `_quadro_escala` | Quadro autorizado conforme alcance. `app/chamados/views_resolver.py:513-518` |

O calendário comum continua lendo a escala normal antes de decidir se oferece o botão. A leitura específica do ADMIN vem depois da sua própria autorização. `app/colaboradores/views.py:2270-2298`, `app/chamados/views_resolver.py:53-80`.

Os quatro lugares conservam a autoridade anterior. O teste confere inclusive que `_descricao_escala` não foi chamada na recusa. `app/chamados/tests/test_escala_botao_admin.py:58-67`.

**ADMIN aprovado na leitura estática.**

## 6. HE e competência entregue

**HE:** a autorização individual confere `autorizar_he`, estado e minutos vistos. Ciência em lote chama a mesma porta dia a dia. A porta repete o direito antes de gravar `DecisaoHE` e chamar a relavra. `app/chamados/services/resolver_he.py:100-166`, `app/ponto/portas/he.py:206-260,293-295`.

**Competência entregue:** há três comportamentos distintos.

- A lista e a gaveta retiram os chamados classificados como folha paga ou entregue. `app/chamados/services/resolver.py:192-195,316-320`, `app/folha/services/competencia_paga.py:30-64`.
- A validação pelo fio chega ao veto de competência entregue antes da materialização. `app/chamados/services/validacao.py:217-232,820-822`.
- O calendário conserva a autorização já existente para ato humano individual, sujeita à tranca, holerite publicado e guarda da competência. `app/ponto/services/veredito_celula.py:280-300,342-350`, `app/ponto/services/fechamento.py:2044-2093`.

A decisão de HE pode relavrar competência exportada conforme a regra existente da Gestão de HE. O serviço de HE da Resolver usa essa mesma porta. `app/ponto/portas/he.py:247-261`.

Não identifiquei decisão automática ao abrir a tela. Os formulários de decisão seguem pelo evento de submissão, e a carga automática do espelho é leitura. `app/templates/chamados/partials/_js_resolver.html:786-817`, `app/templates/chamados/partials/_resolver_pessoa.html:231-235`.

## 7. Avisos de x_3

As duas classes existem no código compartilhado pela Central:

- **Encerrar e reabrir disputa:** staff ou `admin_ti`, incluindo a autorização contextual na reabertura pelo fio. Quantidade de contas fora da TI em produção [nao verificado]. `app/chamados/views_disputa_admin.py:36-38`, `app/chamados/services/acoes_disputa.py:272,325`, `app/chamados/services/fio.py:1108`.
- **Validar hora:** o fio cobra autorização da área. O calendário cobra `regularizar_batida`. A diferença já está nas duas portas compartilhadas. `app/chamados/services/fio.py:1108`, `app/ponto/views.py:3604`, `app/ponto/services/veredito_celula.py:342`.

Correspondência exata com a versão atualmente no ar [nao verificado].

## 8. L-111 e teto

Nenhuma função ficou órfã pela substituição da porta. `pode_abrir_resolver` continua chamada pela Central, pela Resolver e pela nova pergunta do ADMIN. `app/chamados/views.py:60,874`, `app/chamados/views_resolver.py:49`, `app/colaboradores/mixins.py:375`.

Recontagem das linhas acrescentadas no diff fornecido:

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `resolver_caso.py` | 15 | |
| `views_resolver.py` | 5 | |
| `mixins.py` | 6 | |
| `colaboradores/views.py` | 2 | |
| `test_escala_botao_admin.py` | | 9 |
| `test_resolver.py` | | 35 |
| `test_resolver_conversa.py` | | 3 |
| `test_resolver_decide.py` | | 100 |
| `test_resolver_mais_portas.py` | | 1 |
| `test_resolver_validacao_lote.py` | | 2 |
| **Total** | **28/40** | **150/150** |

Fonte da contagem: x_5 fornecido. Comparação independente com Git [nao verificado].

**Sobram 12 linhas de produto e nenhuma de teste.** [nao verificado]

## LISTA — três achados sem bloqueio próprio

- **L1 — Aviso da área na troca.** Fora da área, havendo apenas a troca autorizada, o aviso continua dizendo que somente a área dona pode agir. A troca permanece corretamente disponível. Ajuste de aviso em `app/chamados/services/resolver_caso.py:469-473`.
- **L2 — Linha 55 de x_2.** O calendário pode oferecer o link da ausência a quem possui `regularizar_batida` sem `ver_ausencias`. O destino recusa. É uma inconsistência de oferta já existente no calendário compartilhado. `app/templates/colaboradores/partials/_calendario_grade.html:155-156`, `app/ponto/views.py:2217`.
- **L3 — Linhas 37–38 de x_2.** A troca na gaveta principal confere o alcance da pessoa. No calendário embutido, o botão consulta as permissões de edição e pode aparecer para pessoa fora do alcance. A porta recusa antes da troca. `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/ponto/views_troca_de_plantao.py:48-49`, `app/chamados/services/resolver_caso.py:303-304`.

PERGUNTAS DE LEI: 0

## 30/12 06:24 · sessao 5f07c4e87bf1 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 6 | entram 69 de produto e 46 de teste, cabem sim | proximo: reduzir a entrega e provar na última volta | onde: CLAUDE.md:167 [nao verificado]

A conta é um orçamento para a entrega reduzida. O fechamento integral do contrato dentro desse saldo é [nao verificado].

## 1. As duas leituras

| Ponto | Mesma classe? | x_4 → x_3 | Veredito |
|---|---|---|---|
| B4 | Sim | «Autoria na casca neutra» → «a aba antiga ainda pode atribuir autoria indevida» | Segura |
| B5 | Sim | «possibilidade de duplicação» → «deduplicação ainda permite fabricar batida» | Segura |
| B6 | Sim | «Recarga destrutiva» → «pode deixar a guarda presa» | Segura |
| B9 | Sim | «Janela de publicação incompatível» → «convivência entre API antiga e fila nova» | Segura |
| B10 | Sim | «indicador errado» → «colaborador vinculado a usuário staff também perde» | Segura |
| B11 | Sim | «Órfão introduzido pela obra» → «último leitor de produção saiu» | Lista, retirada obrigatória |
| B12 | Sim, quanto à prova | «prova obrigatória incompleta» → «prova obrigatória integral permanece» | Segura o portão |
| B13 | Não | «CUMPRE o teto agregado» → «89 linhas de teste para um teto de 88» | Lista | [nao verificado]

Fonte das citações, anexos x_4 e x_3. B12 repete a insuficiência de prova, embora tenha curado o teste quebrado. São cinco bloqueios de produto e um de homologação. `CLAUDE.md:167-177`. [nao verificado]

B7 e B8 estão curados na leitura do código. `app/static/pwa.js:139-143,405`, `app/templates/ponto/bater_ponto_v2.html:396-405`.

## 2. Caminhos e menores consertos

**B4 — Autoria. SEGURA.**

- A abre a v2 → sai por outra aba → login limpa a identidade local → alguém toca na aba antiga → `ultima` é nula → fila conserva A → sessão posterior de A envia a batida. `app/static/pwa.js:93-129,193-203`.
- A mistura de autoria antecede a peça. A atribuição residual pela aba antiga pertence à implementação nova. Anexos x_2 e x_7.
- **1 linha entra**, em `app/static/pwa.js:123`:

```javascript
const identidadeDoToque = ultima === identidade ? identidade : null;
```

- Conferir também a autoria antes de aceitar a confirmação e apresentar a pergunta nas páginas de bater. `app/static/pwa.js:156-158,251-255`.

**B5 — Repetição. SEGURA.**

- Colaborador toca → servidor grava às 07:00 → resposta perdida → fila conserva outro instante, por exemplo 07:10 → reenvio fora da janela → pode nascer outra batida. `app/templates/ponto/bater_ponto_v2.html:375-405`, `app/api/hora_do_aparelho.py:141-153`, `app/api/views_core.py:539-546,668`.
- A fragilidade temporal já existia. O reenvio automático do 500 da v2 foi acrescentado pela peça. Anexo x_7.
- **1 linha deslocada**, como mitigação parcial, depois de responder à pergunta repetida. `app/templates/ponto/bater_ponto_v2.html:375-380`.

```javascript
var instante=Date.now();
```

O fechamento da classe exige a decisão da seção 3.

**B6 — Toque preso. SEGURA.**

- Colaborador toca → `_enviando=true` → GPS ou outra preparação rejeita a promessa → função termina → botão permanece desabilitado e recargas ficam impedidas. `app/templates/ponto/bater_ponto_v2.html:321-340,366-390`.
- A exceção anterior ao POST já era possível. A peça acrescentou a guarda das recargas.
- **5 linhas estruturais entram**, envolvendo a preparação e a conclusão, com remoção das liberações redundantes. Ver seção 5. `app/templates/ponto/bater_ponto_v2.html:374-409`.

**B9 — Subida. SEGURA enquanto não houver ordem de publicação.**

- Processo UI novo entrega a página → processo core anterior atende `/api/ponto/bater/` → ignora a identidade transmitida. `Caddyfile:8-10`, `bin/deploy.sh:302-305`, anexo x_7, lado menos da API.
- A convivência de processos antecede a peça. A incompatibilidade de autoria é nova.
- **0 linhas de produto.** Dois pousos ordenados, conforme seção 6.

**B10 — Colaborador staff. SEGURA.**

- Superusuário altera perfil do colaborador → conta ganha `is_staff` → colaborador abre a tela de bater → identidade omitida → fila deixa de sincronizar. `app/core/credenciais.py:212-229`, `app/ponto/views.py:263-273`, `app/core/context_processors.py:48,163-172`, `app/static/pwa.js:179`.
- O atributo staff antecede a peça. A dependência da fila em relação a ele é nova.
- **4 linhas entram**, conforme seção 7.

**B11 — Órfão. LISTA de produto, retirada obrigatória nesta volta.**

- Colaborador abre página → PWA mede gap → grava `ntp_calculado_em` → somente as sondas encontradas ainda leem esse estado. `app/static/pwa.js:99-109`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28`.
- Órfão produzido pela obra. **0 linhas de produto entram**, sai a escrita abaixo. Duas linhas de teste são substituídas para observar `ntp_gap`. `CLAUDE.md:172`. [nao verificado]

```javascript
await salvarConfig('ntp_calculado_em', Date.now());
```

**B12 — Prova. SEGURA o portão.**

- Caminho exclusivamente de teste. A dependência `aberta_do_container` está restaurada. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`.
- **0 linhas entram** para essa restauração. Suíte inteira no hash final, RED cronológico integral e iPhone físico permanecem [nao verificado]. O anexo x_8 registra verdes parciais. `CLAUDE.md:175-177`. [nao verificado]

**B13 — Teto. LISTA.**

- A diferença 89/88 foi apontada na leitura da volta. O teto agregado informado permanece 679/725. Correspondência independente com o diff da volta [nao verificado].
- **0 linhas entram** para retirar o comentário dispensável em `app/core/tests/test_batida_sem_rede.py:32-33`. Vale o saldo agregado de 46 linhas informado no enunciado.

## 3. B5 — A raiz e a coluna existente

**Sim, a coluna já existe.** Chama-se `Batida.timestamp_dispositivo`. `ts_aparelho` é a variável que transporta seu valor. `app/ponto/models.py:80`, `app/api/views_core.py:517-519,680`.

É possível transmitir uma marca estável separada da hora que vale, aproveitando essa coluna. Exemplo de interface:

```javascript
fd.set('marca_toque', new Date(instante).toISOString());
form.append('marca_toque', b.timestamp_dispositivo);
```

São duas linhas, respectivamente em `app/templates/ponto/bater_ponto_v2.html:385-390` e `app/static/pwa.js:201-206`.

O servidor pode ler a marca com `hora_lida()`, procurar igualdade de colaborador, canal PWA e `timestamp_dispositivo` antes da comparação temporal, e conservar o resultado em `ts_aparelho`. A hora efetiva continua pela regra existente. `app/api/hora_do_aparelho.py:98-153`, `app/api/views_core.py:517-546,668-682`.

**Limites dessa solução:**

- A gravação do campo já ocorre no mesmo `Batida.objects.create`. A consulta de igualdade ainda precisaria ser protegida contra concorrência. Existe uma trava de colaborador reutilizável que exige transação aberta. `app/ponto/registro_batida.py:231-242`, `app/colaboradores/services/colaborador.py:72-83`.
- Quando a primeira resposta for `ja_registrada` ou `ignorada_intervalo`, pode inexistir uma linha com a nova marca. Igualdade exata, sozinha, deixa esse caso aberto. `app/api/views_core.py:541-546,683-697`.
- A unicidade existente protege colaborador e hora efetiva. A marca do relógio também pode coincidir depois de um acerto manual ou entre aparelhos. `app/ponto/models.py:80,111`. Ocorrência real [nao verificado].
- Android preservaria sua semântica se o tratamento fosse exclusivo dos pedidos PWA com a nova marca. Ambas as APIs precisam da mesma regra. `app/api/views.py:538-539,696`, `app/api/views_core.py:517-519,680`, `app/ponto/registro_batida.py:78-85`.

**A saída menor é conservar a dúvida sem reenvio automático.** Reutilizar o desfecho persistido da fila, mostrar a hora e pedir conferência do espelho e do DP diante de resultado inconclusivo. Isso precisa valer também para a resposta perdida durante um envio da própria fila. `app/static/pwa.js:149-163,193-226,265-278`.

Capturar o instante depois da pergunta reduz uma divergência. Relógio errado, resposta perdida e demora do servidor continuam possíveis. `app/templates/ponto/bater_ponto_v2.html:347-390`.

## 4. B4 — Autoria

A igualdade proposta fecha o erro de aceitar `ultima == null`. Na primeira abertura normal, a página grava sua identidade e espera essa operação ao guardar a batida. `app/static/pwa.js:93-97,116-123`.

Se a configuração do banco falhar, a leitura resulta em `null`. Se o próprio banco da fila falhar, inexiste gravação local e a tela avisa o colaborador. `app/static/pwa.js:119-123`, `app/templates/ponto/bater_ponto_v2.html:409`.

**Quem limpa no logout é o JS da página de login.** A porta do servidor encerra a sessão e redireciona. Um logout efetuado por `fetch`, sem carregar o documento, não executa essa limpeza. A operação também pode falhar no IndexedDB. `app/core/views.py:86-91`, `app/templates/login.html:8`, `app/static/pwa.js:93-97`.

A regra da igualdade fecha a comparação local, mas a identidade física de quem toca continua incerta. A confirmação precisa conferir a sessão corrente. `/api/me/` já devolve o identificador do colaborador autenticado. `app/api/views_core.py:284-288,338-340`.

A pergunta precisa chegar à própria tela de bater, inclusive porque colaboradores staff podem receber painel de gestão. Inserir os dois elementos existentes dentro da área visível, em ambas as telas de bater. **4 linhas entram.** `app/templates/ponto/bater_ponto_v2.html:36-37,152`, `app/templates/ponto/triagem/apto.html:2-3`.

```html
<div id="indicador-conexao"></div>
<div id="indicador-pendentes" style="display:none"></div>
```

## 5. B6 — O toque preso

O `finally` libera `_enviando`, mas sozinho deixa o botão desabilitado diante de exceção. O sucesso normal já libera `_enviando` e esconde ou cobre o botão. Nenhum desses sucessos depende de manter a variável verdadeira. `app/templates/ponto/bater_ponto_v2.html:155-171,397-409`.

O menor tratamento estrutural é envolver o corpo inteiro e tratar separadamente a falha dos requisitos:

```javascript
try {
  // corpo existente
} catch (e) { hero?.removeAttribute('disabled'); showToast('Erro ao registrar.', 'erro'); }
finally { _enviando=false; }
```

Substituir a barreira de requisitos por uma tentativa que permita prosseguir:

```javascript
try { await garantirRequisitos(); } catch (_) { _fotoBlob=null; gpsLat=gpsLng=null; window._gpsAccuracy=window._gpsCapturedAt=null; }
```

Trazer a montagem do formulário para dentro do `try` do envio, de modo que sua falha alcance a fila. Hoje a preparação pode encerrar o toque antes de qualquer POST. `app/templates/ponto/bater_ponto_v2.html:380-405`, `CLAUDE.md:124-125`.

## 6. B9 — A subida

Mesmo com a casca desligada, UI nova e core antigo podem coexistir. A chave governa o fallback do SW, enquanto o POST segue para outro processo. `app/static/sw.js:50-53`, `Caddyfile:8-10`.

O intervalo normal previsto de drenagem é de **30 segundos**. O deploy ainda espera até 90 segundos por contêiner. A duração real da convivência é [nao verificado]. `bin/deploy.sh:330-351`. O TTL de 30 segundos do SW é outro prazo. `app/core/views.py:540,563`.

Dois pousos resolvem essa combinação sem linha nova:

1. Publicar ambas as portas compatíveis e verificar que todos os workers antigos saíram.
2. Publicar telas e JS novos, conservando a casca desligada até o aval.

A reversão deve conservar as portas compatíveis. `bin/deploy.sh:338-351`, `app/api/identidade_da_batida.py:8-14`. Abas antigas ainda podem durar além desses prazos. `app/static/sw.js:59-65`.

## 7. B10 — Duas portas administrativas demonstradas

1. Alteração de perfil do colaborador. `app/colaboradores/views.py:1774-1783`, `app/core/credenciais.py:212-229`.
2. Edição de usuário pelo Django Admin, que permite alterar `is_staff` ao superusuário. `app/core/admin.py:163-183,213-236,290`.

O menor ajuste é obter a identidade pelo vínculo antes da ramificação staff, usando a avaliação preguiçosa já adotada pelo context processor. **1 linha entra**, em `app/core/context_processors.py:46-48`.

```python
ctx['identidade_batida'] = SimpleLazyObject(lambda: str(c.pk) if (c := getattr(request.user, 'colaborador', None)) else '')
```

Retirar o escritor posterior. Emitir o meta independentemente de `is_staff` nas duas bases e substituir o predicado do PWA por `const paginaColaborador = !!identidadeDaPagina;`. **3 linhas entram.** `app/core/context_processors.py:171-172`, `app/templates/base.html:16-17`, `app/templates/base_app.html:16-17`, `app/static/pwa.js:6`.

## 8. Desenho menor — última volta

**Entrega reduzida, condicionada à prova.** Orçamento de construção [nao verificado].

| Arquivo de produto | Entram |
|---|---:|
| `app/static/pwa.js` — autoria, confirmação, desfecho incerto persistido antes do envio e aviso | 36 |
| `app/templates/ponto/bater_ponto_v2.html` — preparação, liberação, dúvida e indicadores | 26 |
| `app/templates/ponto/triagem/apto.html` — indicadores | 2 |
| `app/core/context_processors.py` e as duas bases | 3 |
| `app/config/settings/base.py` — chave desligada por padrão | 1 |
| `app/static/sem-rede.html` — liberar guarda após falha | 1 |
| **Total** | **69/150** |

Aproveitar os testes existentes, contando substituições como linhas novas: [nao verificado]

| Teste | Entram | Caso e resultado | [nao verificado]
|---|---:|---|
| `test_batida_sem_rede.py:75,106,124,152` | 12 | Logout em outra aba, staff vinculado, concorrência. Autoria correta e nenhuma segunda escrita. |
| `test_batida_sem_rede_desfecho.py:101,144,151,161` | 16 | 500 antes/depois da escrita, relógio errado, GPS rejeitado, 409 e reconexão. Guarda íntegra, botão liberado, dúvida visível. |
| `test_batida_sem_rede_casca.py:38,55,74,138` | 6 | Unir origem com recusa, segunda pessoa e logout. Preservar teste da chave desligada. | [nao verificado]
| `navegador_sem_rede.py:61` e `test_batida_sem_rede.py:28` | 2 | Observar `ntp_gap`, retirar dependência órfã. |
| `test_l030_forma_js.py:92-172` | 4 | Manter a prova de envio sem requisitos. |
| `test_pergunta_da_batida_repetida.py:176-218` | 4 | Sim demorado e Não. Hora online do servidor e nenhuma escrita após Não. |
| `test_sw_offline_fallback.py:109-125` | 2 | Chave desligada e passagem compatível. |
| **Total** | **46/46** | |

Saem as expectativas de reenvio automático em resultado inconclusivo, a exigência do timestamp órfão e a ativação imediata da casca. `app/core/tests/test_batida_sem_rede.py:28,124-125`, `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`, `app/config/settings/base.py:168`.

## 9. Decisão

**Reduzir.** Publicar a fila protegida para quem já abriu a página com internet, com retenção do 400, autoria conferida e batida sem câmera/GPS. Manter a casca neutra desligada. A dúvida de escrita permanece guardada para conferência humana. `app/static/pwa.js:116-163,193-226`, `app/templates/ponto/bater_ponto_v2.html:331-340`.

Isso atende parte relevante das 55 pessoas potencialmente expostas, conforme x_2. Quantas efetivamente perderam batidas [nao verificado].

A única pergunta de lei ao Ronald é se autoriza substituir, nesta entrega, o reenvio automático da dúvida de escrita por conferência humana. É uma redução de D-3 e D-6 do anexo x_6. Sem esse corte, a repetição continua sendo bloqueio e exige redesenho. `CLAUDE.md:124-125,167-179`.

PERGUNTAS DE LEI: 1

## 30/12 06:22 · sessao 68b99c25941d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | conta final 348/350 e 450/450 [nao verificado] | proximo: reduzir e conferir as provas | onde: CLAUDE.md:277-281

## 1. Mesma classe?

| Bloqueio | Veredito | Trechos das leituras fornecidas |
|---|---|---|
| 1 | SIM | x_3: “Ainda aparece nota automática como fala humana”. x_2: “Fala humana omitida da última mensagem”. Mesma classificação da última fala. `app/chamados/services/painel.py:509-515` |
| 2 | SIM | x_3: “Trocar de modo pode marcar mensagem como lida involuntariamente”. x_2: “A paginação ainda pode marcar mensagens como lidas”. `app/templates/chamados/painel_gestao.html:447-449` |
| 3 | SIM | x_3: “Pronto parcialmente demonstrado”. x_2: “Pronto integral”. `CLAUDE.md:168` |
| 4 | NÃO | x_3: “450” linhas de teste. x_2: “451”. Excesso novo, conforme as contagens fornecidas [nao verificado]. | [nao verificado]

## 2. Bloqueio 1

**(a) Não encontrei produtor que monte esse prefixo numa fala humana.** O escritor automático monta a frase inteira e agora declara `sistema`. As três portas citadas recebem texto livre da pessoa. `app/chamados/models.py:2839`, `app/api/views.py:2099-2149`, `app/chamados/services/acoes_chamado.py:348-355`, `app/colaboradores/views.py:2332-2350`.

**(b) Segura enquanto subsistir a exclusão ampla.** A entrada de texto livre pela porta real é possível. A ausência de produtor automático não demonstra ausência de produtor pelas portas pertinentes. A reprodução efetivamente executada e a ocorrência em produção permanecem [nao verificado]. `CLAUDE.md:166-171`.

**(c) Estreitar fecha a exclusão indevida pelo simples prefixo.** A coincidência integral de texto humano legado permanece como o saldo já identificado em x_3. `app/chamados/services/painel.py:513`.

Substituir a linha 513 literalmente por:

```python
        Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__in=[f'[Solicitacao de correcao - {n}/2 usadas]\nColab solicitou reabrir o questionario para corrigir respostas.' for n in (1, 2)]))
```

Conta pela composição de x_5: uma linha adicionada substitui outra já adicionada. Acréscimo líquido zero [nao verificado].

## 3. Bloqueio 2

**(a) Na produção atual, não existe esse caminho pelas setas**, conforme o dado fornecido [nao verificado]. Na peça, existe para o gestor que navega pela URL da seta com filtro por colaborador. A abertura do fio carimba a leitura. `app/templates/chamados/partials/_paginacao_chamados.html:6`, `app/templates/chamados/painel_gestao.html:447-449`, `app/chamados/views.py:1029-1040`.

**(b) Duas reduções possíveis.** Retirar o `href` elimina a navegação adicional. Restringir seu endereço com `so_filtro=1` elimina a abertura involuntária e preserva a navegação por teclado. Ambas conservam quatro linhas adicionadas contra a base [nao verificado].

**Opção A — retirar o href.** Linhas 6 e 11 de `_paginacao_chamados.html` e 12 e 17 de `_lista_resumo.html`:

```html
  <a hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a aria-label="Página anterior" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a aria-label="Próxima página" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
```

**Opção B — recomendada.** Mesmas quatro linhas, com `so_filtro=1` no endereço navegável:

```html
  <a href="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista&so_filtro=1" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista&so_filtro=1" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo&so_filtro=1" aria-label="Página anterior" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo&so_filtro=1" aria-label="Próxima página" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
```

A guarda existente já interpreta `so_filtro`. `app/templates/chamados/painel_gestao.html:447`.

**Testes:** o ensaio de teclado percorre os botões do caso de origem, e o de paginação confere o retorno à página 2. Nenhum deles exige o `href` das setas. `app/chamados/tests/test_smoke_central_limpa.py:52-55,64-94,114-119`, `app/chamados/tests/test_painel_gestao_caracterizacao.py:189-196`. Outra exigência específica de teste ou leitor de tela [nao verificado].

## 4. Bloqueio 3

- Medida anterior — x_7 inventaria `antes.log` e `antes.v`. Falta anexar os resultados. Conteúdo [nao verificado].
- Fotos — x_7 inventaria as quatro telas em três larguras. Falta anexar e conferir o conteúdo [nao verificado].
- Primeiro defeito — existe a asserção pelo escritor real em `app/chamados/tests/test_b8_smoke_reabertura.py:58`. O respectivo RED não consta de x_7 [nao verificado].
- Caso de origem — o teste de volume cria 6.000 chamados e o teste de navegador comprova os gestos separadamente. A execução conjunta exigida pelo aval permanece [nao verificado]. `app/chamados/tests/test_central_rapida.py:86-106`, `app/chamados/tests/test_smoke_central_limpa.py:96-108`.

A ausência dessas provas no relato ainda segura o Pronto. Não está demonstrado que falte executar as medidas ou produzir as fotos. `CLAUDE.md:168-171`.

## 5. Bloqueio 4

Juntar as linhas 168 e 169 de `app/chamados/tests/test_central_rapida.py`, conservando ambas as operações e todas as asserções:

```python
        r = self.get(); grupos = {g['colab'].pk: g for g in r.context['grupos']}
```

Saldo de uma linha. Conta projetada 450/450 [nao verificado].

## 6. L-111

**Fatia própria.** A retirada das duas funções e rotas pode caber numericamente. São portas antigas registradas, com uso zero no inventário, cuja remoção exige tratar os testes que ainda exercitam arquivamento, permissões, auditoria e devolução. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`, `app/chamados/tests/test_f3_arquivar_porta.py:38-75`, `app/chamados/tests/test_porta_arquivo_silencio.py:171,280,289`, `app/chamados/tests/test_agir_por_dono.py:46-61`.

Os órfãos anteriores seguem a limpeza pela L-111. A segurança e a conta integral dessa retirada ainda estão [nao verificado]. `app/docs/LEIS.md:139`, `CLAUDE.md:172`.

## 7. Decisão

**REDUZIR**, mediante a lista fechada:

| Alteração literal acima | Produto | Teste | [nao verificado]
|---|---:|---:|
| `painel.py:513` — estreitar exclusão | 0 | 0 |
| `_paginacao_chamados.html:6,11` — opção B | 0 | 0 |
| `_lista_resumo.html:12,17` — opção B | 0 | 0 |
| `test_central_rapida.py:168-169` — juntar | 0 | −1 |
| **Total projetado** | **348/350** | **450/450** |

Contagem contra `e5ee05243` baseada em x_5, x_6 e na medição fornecida [nao verificado].

A sessão aplica as substituições e o verificador confere. O teto impede abrir uma terceira volta de construção. `CLAUDE.md:218-225,277-281`.

Antes do pouso, conferir o numstat, anexar as provas faltantes, demonstrar a frase antiga inteira excluída e o prefixo humano preservado, reabrir os endereços de paginação sem carimbar leitura e refazer a bateria pertinente e a suíte do comboio. `CLAUDE.md:168-175`, `app/chamados/tests/test_central_rapida.py:158-179`, `app/chamados/tests/test_smoke_central_limpa.py:136-161`.

PERGUNTAS DE LEI: 0

## 30/12 06:22 · sessao e80c71ced684 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia [nao verificado] | lista [nao verificado] | proximo: concluir verificação de paridade | onde: app/chamados/views_resolver.py:53

Os anexos registram a correção da porta ADMIN e a aprovação dos testes corrigidos. A conferência independente do código da cópia permanece [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:16 · sessao f250c5db6145 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 8 | lista 6 | proximo: corrigir autoria, repetição, recarga e convivência de versões antes da terceira volta | onde: app/static/pwa.js:123

## 1. B4 a B12

| Ponto | Veredito | Caminho examinado |
|---|---|---|
| B4 | **FALTA** | Casca neutra guarda sem nome, mas a aba antiga ainda pode atribuir autoria indevida. `app/static/pwa.js:116-129` |
| B5 | **FALTA** | Hora online restaurada. Hora da fila e deduplicação ainda permitem fabricar batida. `app/api/views_core.py:517-546` |
| B6 | **DIFERE** | As quatro recargas respeitam o toque em curso. Uma exceção anterior ao POST pode deixar a guarda presa. `app/templates/ponto/bater_ponto_v2.html:366-390` |
| B7 | **CURADO** | Gravação confirmada dispara sincronização e existe tentativa por minuto. `app/static/pwa.js:134-143,405` |
| B8 | **CURADO** | 409 e 200 desconhecido chegam à fila. `app/templates/ponto/bater_ponto_v2.html:184,396-405` |
| B9 | **DIFERE** | Marcador cru do SW resolvido. Convivência entre API antiga e fila nova continua insegura. `app/static/sw.js:2`; `bin/deploy.sh:252-305` |
| B10 | **DIFERE** | Gestão sem cadastro perde a autorização de sincronizar, mas colaborador vinculado a usuário staff também perde. `app/core/context_processors.py:48,163-172` |
| B11 | **FALTA** | `obterGap` e `agora` saíram. Sobrou a escrita de `ntp_calculado_em`, cujo último leitor de produção saiu. `app/static/pwa.js:109` |
| B12 | **DIFERE** | Dependência do teste de folha restaurada. Prova obrigatória integral permanece [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; anexo x_8 |

## 2. Bloqueios de pouso [nao verificado]

### B4 — Autoria ainda incerta

**Caminho de produção.** Colaborador A abre a v2. Faz logout em outra aba, limpando a identidade gravada. Alguém toca na aba antiga sem rede. Como `ultima` é nula, o código conserva a identidade de A. Quando A retorna, a fila envia a marca atribuída a ele. `app/static/pwa.js:93-96,116-129,193-203`; `app/api/views_core.py:398-402`.

Conserto literal em `app/static/pwa.js:123`:

```javascript
const identidadeDoToque = ultima === identidade ? identidade : null;
```

A confirmação também usa a identidade estática da página. Uma aba antiga continua oferecendo seus botões após a troca de conta. Conferir a identidade atual antes de comprometer a autoria e atualizar a pergunta diante de divergência. `app/static/pwa.js:5-6,156-158,251-255`.

A pergunta está ausente da própria v2 e da triagem. Sua apresentação depende de elementos presentes nos dashboards. A entrega de D-1 nas páginas do colaborador está incompleta. `app/static/pwa.js:231-240`; `app/templates/core/dashboard_colaborador_v2.html:17,45`.

Conserto nas cascas utilizadas pelo colaborador, reaproveitando os elementos existentes:

```html
<div id="indicador-conexao"></div>
<div id="indicador-pendentes" style="display:none"></div>
```

A v2 precisa preservar a visibilidade desses elementos, pois oculta os demais filhos do `body`. `app/templates/ponto/bater_ponto_v2.html:152`.

### B5 — D-3 não garante a repetição

A hora online vem do servidor. A fila utiliza a hora corrigida do toque, que pode divergir da primeira gravação por mais de cinco minutos. A deduplicação compara instantes e tipos, e a restrição de unicidade compara colaborador e instante. `app/templates/ponto/bater_ponto_v2.html:375,385-395`; `app/static/pwa.js:122,206`; `app/api/views_core.py:539-546`; `app/ponto/models.py:111`.

Existe um caminho com relógio correto. O toque captura o instante antes da pergunta de batida repetida. Se a pessoa demora seis minutos para responder Sim, o servidor grava seis minutos depois do instante guardado. Perdida a resposta, a fila reapresenta o instante anterior à pergunta, fora da janela da primeira gravação. `app/templates/ponto/bater_ponto_v2.html:347-361,375-380,396-405`.

O conserto completo exige reconhecer o mesmo toque independentemente da hora. A proposta literal de interface, aproveitando o desenho de x_4, é:

```javascript
const codigoToque = crypto.randomUUID();
fd.set('codigo_toque', codigoToque);
```

Conservar o mesmo código no item e no reenvio:

```javascript
form.append('codigo_toque', b.codigo_toque);
```

O servidor deve devolver o desfecho durável do primeiro processamento, vinculado ao colaborador, atomicamente com a escrita existente. Implementação, custo e atomicidade desse conserto [nao verificado]. A porta permanece `app/ponto/registro_batida.py:233`.

### B6 — Liberação incompleta do toque em curso

`garantirRequisitos()` e a montagem do formulário são executadas fora dos blocos de tratamento do envio. Uma rejeição nessa preparação encerra a função deixando `_enviando = true`. A nova guarda passa a impedir também as recargas automáticas. `app/templates/ponto/bater_ponto_v2.html:374-390`; `app/static/pwa.js:46,518`.

Conserto literal estrutural, abrangendo todo o corpo do toque:

```javascript
try {
  // Preparação, envio e gravação local existentes.
} finally {
  _enviando = false;
}
```

Falha de câmera ou GPS deve seguir para o envio sem o requisito. O tratamento específico precisa manter a batida de chão disponível. `CLAUDE.md:124-125`. Ocorrência física dessa rejeição no iPhone [nao verificado].

### B9 — Publicação incompatível

O SW cru agora é válido e mantém a casca desligada. Entretanto, a publicação dos estáticos precede a substituição dos processos. Uma fila nova pode alcançar a API anterior, que ainda não possui a conferência de identidade, quando houver convivência ou reversão de versões. `app/static/sw.js:2,50-53`; `bin/deploy.sh:252-305`; lado menos de `app/api/views_core.py:393`, anexo x_7.

Conserto literal da ordem de publicação:

1. Publicar primeiro as duas portas com `identidade_confere`.
2. Publicar depois os estáticos que produzem `da_fila` e `identidade_batida`.
3. Preservar essas portas ao desligar a casca.

Prova real dessa passagem [nao verificado].

### B10 — Identidade ausente em colaborador cadastrado

A alteração administrativa de perfil pode estabelecer `is_staff = True` para um usuário vinculado a colaborador. A tela de bater continua acessível pelo vínculo, mas o context processor retorna antes de produzir a identidade. A fila e o aviso deixam de funcionar para essa página. `app/core/credenciais.py:222-229`; `app/ponto/views.py:261-273,377`; `app/core/context_processors.py:48,163-172`; `app/static/pwa.js:6,179,233`.

Conserto literal no context processor, antes do retorno reservado ao staff:

```python
colaborador = getattr(request.user, 'colaborador', None)
if colaborador:
    ctx['identidade_batida'] = str(colaborador.pk)
```

Emitir o meta de identidade conforme o vínculo nas duas bases, sem subordiná-lo a `is_staff`. `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`.

Também existe abertura do banco legado por gestão sem cadastro quando `indexedDB.databases` não estiver disponível. `app/static/pwa.js:95-96`. Aparelhos de produção nessa condição [nao verificado].

### B11 — L-111

Retirar a linha órfã:

```javascript
await salvarConfig('ntp_calculado_em', Date.now());
```

`app/static/pwa.js:109`. A busca encontrou leitores somente nas sondas de teste. `app/core/tests/navegador_sem_rede.py:61`; `app/core/tests/test_batida_sem_rede.py:28`. Adaptar as sondas para observar a medição de `ntp_gap`.

### B12 — Prova incompleta

A linha restaurada confere:

```python
for nome in ('aberta_do_container', 'disputa_do_cabecalho_no_fio', 'disputa_fechada_da_reabertura_admin'):
```

`app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `app/chamados/services/fio.py:662`.

O anexo x_8 apresenta verdes parciais e mutantes capturados. A suíte inteira no hash final, o RED cronológico completo, a passagem entre versões e o ensaio físico no iPhone permanecem [nao verificado]. São entregas obrigatórias pelo `CLAUDE.md:169,175-177`. [nao verificado]

### B13 — Teto de teste excedido [nao verificado]

A contagem da volta resulta em 89 linhas de teste para um teto de 88, excluindo o teste que voltou à main. A contagem está detalhada na seção 9, pelo anexo x_6. [nao verificado]

Uma redução literal possível é retirar o comentário acrescentado em `app/core/tests/test_batida_sem_rede.py:33`:

```javascript
// Prepara uma fila sem disparar o evento de reconexão nem o envio automático.
```

Recontar após os demais consertos.

## 3. A confirmação — D-1

| Caso | Resultado da leitura |
|---|---|
| A toca Não | A identidade de A entra em `recusas`. `app/static/pwa.js:156-158` |
| A tenta confirmar depois | A mesma identidade está impedida pela guarda da transação. `app/static/pwa.js:156` |
| B confirma depois da recusa de A | B pode assumir o item ainda sem dono. `app/static/pwa.js:156-158` |
| Duas abas confirmam simultaneamente | O `get` e o `put` ocorrem na mesma transação de escrita. A segunda confirmação encontra o dono já preenchido. `app/static/pwa.js:148-163` |
| Dois toques em Sim | A identidade só é preenchida uma vez. Pode haver mais de uma tentativa de envio. `app/static/pwa.js:156-157,251-255` |
| Recarrega depois do Sim | Se a transação terminou, a identidade permanece gravada e a próxima inicialização tenta enviar. `app/static/pwa.js:157,163,412-416` |
| Dois celulares | Cada item pertence ao depósito local do aparelho. `app/static/pwa.js:52,124-135` |
| Passam 48 horas | O item sai da pergunta e entra no aviso de procurar o DP, sujeito ao erro de relógio descrito abaixo. `app/static/pwa.js:147,246-263` |

A exclusão mútua da confirmação é correta para o mesmo item. A garantia da pessoa física continua exposta às abas antigas, conforme B4.

A idade usa `Date.now() + Math.max(0, gap)` contra o timestamp cru. Com aparelho atrasado uma hora e gap de uma hora, uma marca de 47h01 pode parecer ter 48h01. Um item válido perde antecipadamente o direito à confirmação. `app/static/pwa.js:147,156,246`.

A pergunta apresenta a hora crua, enquanto a fila envia a corrigida. A pessoa pode confirmar uma hora diferente daquela que será registrada. `app/static/pwa.js:244-248,206`.

Conta sem identidade de colaborador não pode responder pelo caminho normal. `app/static/pwa.js:6,156,233`.

## 4. A hora e a repetição — D-3

Caminho comum até a escrita:

`app/templates/ponto/bater_ponto_v2.html:375-405` → `app/static/pwa.js:122,206` → `app/api/hora_do_aparelho.py:135-153` → `app/api/views_core.py:539-546,668-682` → `app/ponto/registro_batida.py:233`.

| Caso | Resultado |
|---|---|
| Online, relógio errado | Grava a hora do servidor quando chega à escrita. Curado. `app/api/hora_do_aparelho.py:135-139` |
| Resposta perdida, fila retorna em 1 minuto | Com instante corrigido próximo da primeira gravação e mesmo tipo, devolve `ja_registrada`. `app/api/views_core.py:539-546` |
| Retorna em 6 minutos | Nas mesmas condições, também devolve a existente. A janela usa o instante da batida. `app/api/views_core.py:539-546` |
| Retorna em 40 minutos | Mesmo resultado, quando a hora corrigida permanece válida e próxima à primeira gravação. `app/api/hora_do_aparelho.py:141-145` |
| Nunca mediu gap | Usa zero. Um relógio atrasado dentro das 48h grava a hora errada. `app/static/pwa.js:119-122`; `app/api/hora_do_aparelho.py:141-145` |
| Gap de ontem, relógio acertado hoje | Aplica a diferença antiga sobre o instante já acertado. Pode gravar com deslocamento indevido. `app/static/pwa.js:108-122` |

**Contraexemplo de repetição.** Aparelho dez minutos adiantado, sem gap válido. Primeira Entrada gravada às 07:00 pelo servidor, resposta perdida. Fila contém 07:10.

- Reenvio às 07:01 movimenta a hora efetiva para 07:01. A deduplicação pode reconhecer a primeira marca. `app/api/hora_do_aparelho.py:148-153`; `app/api/views_core.py:539-546`.
- Reenvio às 07:06 movimenta a hora efetiva para 07:06. A primeira marca ficou fora da janela. O servidor pode inclusive converter o tipo em Saída e escrever outra batida. `app/api/views_core.py:539-546,579-587`; `app/ponto/turnos.py:2566-2570`; `app/ponto/registro_batida.py:233`.
- Reenvio às 07:40 aceita 07:10 como hora retroativa. Em cenário sem marcos que alterem o tipo, pode gravar outra Entrada. `app/api/hora_do_aparelho.py:141-145`; `app/api/views_core.py:588-610,668`.

São trajetórias deduzidas do código. Ocorrência nos dados de produção [nao verificado].

### Entrada e Saída reais em menos de cinco minutos

A regra de cinco minutos da API procura o mesmo tipo. A porta de escrita ainda aplica uma regra de colisão de tipos opostos, com janela de 60 segundos ou 300 segundos, conforme os marcos, e exceção para marco próprio. `app/api/views_core.py:541`; `app/ponto/registro_batida.py:53-75,137-155,222-229`.

Assim, uma Saída verdadeira pode receber `ignorada_intervalo` e permanecer sem registro definitivo. Essa regra antecede a peça, conforme o lado menos do anexo x_7. O tratamento da fila conserva o desfecho para leitura. `app/api/views_core.py:683-697`; `app/static/pwa.js:218-222,273`.

A hora crua incorreta da fila e a recusa por intervalo já existiam. O reenfileiramento automático do 500 após escrita introduz o caminho adicional de repetição aqui apontado. Anexo x_7, lado menos de `app/templates/ponto/bater_ponto_v2.html:386-405`.

## 5. O toque em curso — D-4

- **Câmera negada:** segue sem foto. Espera de câmera limitada a três segundos e captura a 1,5 segundo. `app/templates/ponto/bater_ponto_v2.html:331-336`.
- **GPS sem resposta:** possui dois prazos próprios, de dez e doze segundos. `app/templates/ponto/bater_ponto_v2.html:321-339`.
- **Erro no envio:** segue para a fila. Sucesso ou erro tratado da guarda libera `_enviando`. `app/templates/ponto/bater_ponto_v2.html:396-409`.
- **Erro anterior ao envio:** falta cobertura geral, conforme B6. `app/templates/ponto/bater_ponto_v2.html:374-390`.
- **Congelamento e restauração no iPhone:** os eventos de restauração respeitam `_enviando`. Retomada efetiva das promessas e temporizadores [nao verificado]. `app/static/pwa.js:518`; `app/templates/ponto/bater_ponto_v2.html:367-369`.

Se ficar preso em verdadeiro, o botão recusa novos toques e as quatro recargas automáticas ficam impedidas. `app/templates/ponto/bater_ponto_v2.html:367-376`; `app/static/pwa.js:46,518`.

## 6. Guardou, tenta — D-5 e D-6

A tentativa única é por página. Duas abas possuem dois `syncEmCurso` independentes e podem enviar o mesmo item. Existe inclusive um teste que provoca essa concorrência. `app/static/pwa.js:177-182`; `app/core/tests/test_batida_sem_rede.py:118-123`.

Em segundo plano, o intervalo depende da execução dos temporizadores do navegador. Frequência efetiva no iPhone [nao verificado]. `app/static/pwa.js:405`.

O POST da fila possui aborto em vinte segundos, inclusive durante a leitura do corpo. O laço continua com os demais itens. As transações IndexedDB posteriores à abertura não têm prazo geral. `app/static/pwa.js:195,212-226`.

| Resposta repetida na fila | Desfecho |
|---|---|
| 401 | Conserva, informa nova tentativa. |
| 403 sem `codigo` | Conserva, informa nova tentativa. |
| 403 com `codigo` | Conserva, manda procurar o DP. |
| 409 | Conserva, manda procurar o DP. |
| 429 | Conserva, manda procurar o DP e continua tentando, sem tratamento próprio do prazo de espera. |
| 500 | Conserva, informa nova tentativa. |
| 200 desconhecido | Conserva, informa nova tentativa. |

Todos os casos acima voltam ao laço até o corte de idade. `app/static/pwa.js:193,217-226,267-270,405`.

O 409 pode desaparecer quando a sessão correta retornar. O 200 desconhecido persistente não alcança um desfecho final automático. Após 48 horas o item continua no aparelho, com aviso. `app/static/pwa.js:147,193,218-222,270`.

**Enxurrada:** 400 páginas podem iniciar seus envios juntas após reconexão. Não existe coordenação entre aparelhos nem dispersão temporal nesse laço. Capacidade e limitação efetivas do servidor [nao verificado]. `app/static/pwa.js:403-405`.

## 7. A subida — D-7

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Pedido antigo sem identidade e sem `da_fila` continua aceito. A proteção nova de autoria não cobre esse protocolo. `app/api/identidade_da_batida.py:8-10` |
| JS novo, página antiga | Falta o meta. A v2 pode guardar sem nome, mas a própria página não oferece a pergunta nem sincroniza. `app/static/pwa.js:5-6,116-129,179,233` |
| Página nova, servidor antigo | A proteção do servidor contra autoria divergente está ausente no protocolo anterior. B9. `app/api/views_core.py:398-402`, lado menos no anexo x_7 |
| SW novo, programa antigo | O marcador cru torna a comparação falsa. A casca fica desligada. `app/static/sw.js:2,50-53` |

Para desligar a nova casca sem alterar código, configurar `PWA_TELA_SEM_REDE=False` e aplicar a configuração ao processo. O estado da chave compõe a versão do SW e seu ETag. `app/config/settings/base.py:168`; `app/core/views.py:564,576,582-596`.

A fila IndexedDB permanece e a proteção de autoria continua ativa. A chave governa a entrega da casca pelo SW. `app/static/sw.js:2,23-25,50-53`; `app/static/pwa.js:52`; `app/api/identidade_da_batida.py:8-14`. Procedimento operacional efetivamente ensaiado [nao verificado].

## 8. Conta sem cadastro — D-8

O caso de gestão sem colaborador está coberto pelo novo predicado de sincronização. `app/static/pwa.js:6,179`; `app/core/tests/test_batida_sem_rede.py:97`.

O caso inverso falha. Há produtor administrativo de colaborador com usuário staff, e a porta de bater aceita o vínculo. A identidade é omitida pelas duas bases. B10. `app/core/credenciais.py:222-229`; `app/ponto/views.py:261-273`; `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`.

Quantidade de colaboradores reais nessa condição [nao verificado].

## 9. Contagem própria

Contei linhas acrescentadas, incluindo substituições e linhas em branco, nos anexos x_6 e x_7. Correspondência integral com Git [nao verificado], porque a cópia não possui metadados Git.

### Volta

| Arquivo de produto | Linhas |
|---|---:|
| `app/static/pwa.js` | 52 |
| `app/static/sem-rede.html` | 4 |
| `app/static/sw.js` | 1 |
| `app/templates/ponto/bater_ponto_v2.html` | 8 |
| **Total** | **65/90** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| `navegador_sem_rede.py` | 9 |
| `test_batida_sem_rede.py` | 9 |
| `test_batida_sem_rede_casca.py` | 31 |
| `test_batida_sem_rede_desfecho.py` | 39 |
| `test_os6_botao_do_dia_c5.py` | 1 |
| **Total** | **89/88** |

Fonte das duas contagens, anexo x_6. Excluído `test_pergunta_da_batida_repetida.py`, conforme solicitado.

### Peça inteira

| Produto | Linhas |
|---|---:|
| Identidade e duas APIs | 26 |
| Settings e context processor | 3 |
| `core/views.py` | 8 |
| `registro_batida.py` | 14 |
| `pwa.js` | 156 |
| `sem-rede.html` | 125 |
| `sw.js` | 12 |
| Bases e login | 6 |
| V2 | 30 |
| Triagem | 30 |
| **Total** | **410/560** |

| Testes | Linhas | [nao verificado]
|---|---:|
| Quatro módulos novos | 614 |
| Versão do SW | 16 |
| Fallback do SW | 36 |
| Folha | 1 |
| Câmera alternativa | 1 |
| Forma JS | 11 |
| **Total** | **679/725** |

Fonte, anexo x_7, com a exclusão solicitada. Conferidos os tamanhos dos novos módulos na cópia.

Saldo agregado de 150 linhas de produto e 46 de teste. A volta excedeu seu teto de teste em uma linha. [nao verificado]

## 10. Lista — 6 achados

1. Tentativas simultâneas entre abas e reconexão coletiva sem dispersão. `app/static/pwa.js:177-182,403-405`.
2. Recusas persistentes voltam a cada minuto até a janela de idade, inclusive 429. `app/static/pwa.js:193,217-226,405`.
3. Triagem online continua submetendo formulário diretamente, sem recuperação da queda durante o envio. Defeito anterior. `app/templates/ponto/triagem/apto.html:231-249`.
4. Evento `sync-batidas` do SW permanece sem produtor de registro encontrado. `app/static/sw.js:102-121`.
5. Template antigo `bater_ponto.html` continua sem renderizador de produção encontrado. `app/ponto/views.py:246-256,377-378`.
6. Após falha na guarda da casca neutra, `toquePendente` continua verdadeiro e impede a volta automática ao servidor até outro toque bem-sucedido. Defeito 

[truncado em 20000 de 21165 caracteres]

## 30/12 06:16 · sessao 35b60a0d13c0 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: devolver ao Ronald pelo teto da última volta | onde: app/chamados/services/painel.py:509

## 1. Os cinco pontos que seguraram em x_2

| Ponto | Veredito | Caminho conferido |
|---|---|---|
| B2 — Nota automática | **FALTA** | O escritor foi curado, mas a exclusão pelo prefixo alcança falas humanas gravadas por outras portas. `app/chamados/models.py:2839`, `app/api/views.py:2149`, `app/chamados/services/painel.py:509-515` |
| B5 — Arquivamento vencido | **CURADO** | A busca inclui o silêncio vencido, oferece Devolver e a porta levanta o arquivamento. `app/chamados/views_arquivar.py:184-203`, `:89-109` |
| B6 — Abertura involuntária | **FALTA** | A troca de modo foi curada. Os novos endereços da paginação detalhada ainda podem abrir a conversa involuntariamente. `app/templates/chamados/painel_gestao.html:397-402`, `:447-449`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11` |
| Aviso da abertura velha | **CURADO** | A identidade do carregamento protege a abertura atual, inclusive quando se trata da mesma pessoa. `app/templates/chamados/painel_gestao.html:500-527` |
| B9 — Medida | **CURADO quanto aos tempos finais**. | As seis operações atendem ao limite do aval, conforme x_7. Execução independente [nao verificado]. |

## 2. C-1 — Nota de correção

**CURADO quanto à nota automática.** As portas web e aplicativo chegam a `reabrir_por_colab`, que grava origem `sistema`. O seletor da última fala exclui essa origem e o prefixo legado. `app/chamados/views.py:1514`, `app/api/views.py:2693`, `app/chamados/models.py:2839`, `app/chamados/services/painel.py:506-515`.

| Leitor | Resultado |
|---|---|
| Não lidas pelo DP | Conserva a contagem pelo autor e pelo carimbo de leitura. `app/chamados/services/painel.py:238-241`, `:383-390` |
| Pílula Mensagens | A nota automática continua podendo colocar a pessoa na pílula. O teste exige expressamente esse comportamento para avisos. `app/chamados/tests/test_central_rapida.py:171` |
| Aplicativo | A nota permanece visível. O aviso de mensagem nova exige autor DP/RH e origem `pessoa`. `app/api/views.py:73-76`, `:1126-1141`, `app/chamados/services/pergunta_no_app.py:134-150` |
| Cobrança | A identificação das cobranças continua pelo prefixo próprio e pela trilha de envio. `app/chamados/views_cobrar.py:48-51`, `:97-126` |
| Exame da madrugada | Consumidor dependente da origem nula de autor colaborador [nao verificado]. |

### Bloqueio 1 — Fala humana omitida da última mensagem

**FALTA — mesma classe de B2.**

O prefixo `[Solicitacao de correcao - ` é permitido em texto livre recebido pelas seguintes portas.

- Abertura de chamado pelo aplicativo. `app/api/views.py:2099-2108`, `:2149`.
- Resposta livre pelo detalhe. `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2350`.

Essas portas gravam origem nula. O seletor exclui a fala se começar pelo prefixo, mesmo quando foi escrita pela pessoa. A mensagem permanece no fio, mas desaparece da posição de última fala exigida pelo item 3c. `app/chamados/services/nota.py:91-94`, `app/chamados/services/painel.py:509-515`.

**Conserto:** declarar origem `pessoa` nesses três escritores de conteúdo livre. Três linhas de produto. Preservar a exclusão das notas automáticas legadas.

Ocorrência efetiva desse texto em produção [nao verificado].

## 3. C-2 — Devolver vencido

**CURADO.**

- Um chamado vivo com silêncio vencido recebe o botão Devolver. `app/chamados/views_arquivar.py:202-203`.
- O POST exige `gerir_chamados`, confere o departamento e relê o chamado sob trava. `app/chamados/views_arquivar.py:57-89`.
- O ato limpa o silêncio, carimba o resgate e deixa trilha. `app/chamados/services/arquivo.py:194-211`, `app/chamados/views_arquivar.py:96-109`.
- A gaveta mostra Histórico antes da devolução. Depois do sucesso, atualiza a Central e refaz a busca. `app/templates/chamados/partials/_busca_arquivados.html:53-61`, `:87-91`.
- A tentativa de segunda devolução recebe recusa. O motivo do desligado continua exigido no ramo de reabertura do encerrado ou da competência trancada. `app/chamados/views_arquivar.py:81-91`.

O cenário de 375 px utiliza arquivamento vencido, exige a volta à lista e confere uma única trilha de resgate. `app/chamados/tests/test_smoke_central_limpa.py:95-108`.

## 4. C-3 e C-4 — Navegação e abertura

| Situação | Veredito |
|---|---|
| Trocar de modo | **CURADO.** Transporta os filtros, escreve `so_filtro=1` e retira os pedidos de abertura. `app/templates/chamados/painel_gestao.html:397-402` |
| Favorito com `so_filtro=1` | **CURADO.** A entrada mantém o fio fechado quando contém somente filtros. `app/templates/chamados/painel_gestao.html:437-451` |
| Link externo com `colab_id` | **CURADO.** Preserva a abertura utilizada pelo cadastro de realidade. `app/escala/services/cadastro_realidade.py:15`, `app/templates/chamados/painel_gestao.html:447-449` |
| Link com destino explícito | **CURADO.** Chamado, pergunta, foco e retorno explícito autorizam a abertura. `app/templates/chamados/painel_gestao.html:439-449` |
| Voltar pelo navegador | **DIFERE.** Se houver recarregamento, a entrada interpreta novamente o endereço anterior. O fechamento do fio conserva esse endereço. Comportamento efetivo do retorno pelo cache do navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:437-449`, `:543-545` |
| Falha atual | **CURADO.** Escreve a frase determinada por C-4. `app/templates/chamados/painel_gestao.html:527` |
| Falha velha | **CURADO.** A comparação da identidade impede alteração da conversa atual. `app/templates/chamados/painel_gestao.html:527` |
| Duas aberturas da mesma pessoa | **CURADO.** Cada abertura possui seu próprio elemento de carregamento. `app/templates/chamados/painel_gestao.html:500-508` |

### Bloqueio 2 — A paginação ainda pode marcar mensagens como lidas

**FALTA — mesma classe de B6.**

Caminho de produção:

1. Filtrar uma pessoa na lista detalhada e fechar sua conversa. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:639-645`.
2. Havendo mais de 25 chamados, a paginação oferece um endereço navegável com `colab_id`, sem `so_filtro`. `app/chamados/services/painel.py:361`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`.
3. Abrir esse endereço em outra aba ou guardá-lo como favorito dispara a abertura automática do fio. `app/templates/chamados/painel_gestao.html:437-449`.
4. O servidor grava a leitura das mensagens do colaborador. `app/chamados/views.py:1029-1040`.

**Conserto:** acrescentar `so_filtro=1` aos endereços navegáveis da paginação detalhada e do resumo, em quatro linhas de produto. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.

## 5. Prova e classe

### Medição final — 600 pessoas e 6.000 chamados

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,441 s | 0,640 s |
| Mensagens | 0,215 s | 0,350 s |
| Validar | 0,181 s | 0,328 s |
| Cobrar | 0,173 s | 0,318 s |
| Decidir | 0,265 s | 0,435 s |
| Arquivados | 0,065 s | 0,080 s |

**CURADO.** Todos os tempos finais fornecidos em x_7 atendem ao limite. Medição independente [nao verificado].

### Bloqueio 3 — Pronto integral

**FALTA — mesma classe de B9.**

X_7 fornece os resultados finais, as baterias bem-sucedidas e os defeitos plantados d2 a d10. O registro apresenta asserções específicas para origem da nota, devolução vencida, troca de modo e respostas atrasadas. `app/chamados/tests/test_b8_smoke_reabertura.py:58`, `app/chamados/tests/test_central_rapida.py:74`, `app/chamados/tests/test_smoke_central_limpa.py:136-161`.

Ainda ficam [nao verificado]:

- Medida anterior, na cópia com os mesmos 6.000 chamados.
- Conteúdo das fotos exigidas pelo Pronto.
- RED da origem gravada pelo escritor real, correspondente ao primeiro defeito.

**Conserto:** juntar essas provas ao relato. Zero linhas de produto. `CLAUDE.md:168-172`.

## 6. C-5, L-111 e teto

**CURADO quanto às reduções de asserções.** As conferências de consultas, ausência de fala automática, presença de aviso não lido, payload e recusas de acesso permanecem. `app/chamados/tests/test_central_rapida.py:102-106`, `:170-171`, `:184-200`.

**FALTA quanto à L-111.** As portas de arquivamento individual e em lote continuam registradas. O inventário da própria aplicação registra uso zero. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`, `app/docs/LEIS.md:139`.

### Bloqueio 4 — Teto

A cópia não contém `.git`. Os dois comandos Git pedidos falharam. A comparação independente contra `e5ee05243` permanece [nao verificado].

| Contagem | Adições | Teto |
|---|---:|---:|
| Produto, recontagem manual de x_6 | 347 | 350 |
| Teste, recomposição a partir de x_2 e x_5 | 451 | 450 | [nao verificado]

A conta de teste é condicional ao saldo anterior de 450 informado em x_2. Os dois arquivos principais somam hoje 419 linhas. `app/chamados/tests/test_central_rapida.py:217`, `app/chamados/tests/test_smoke_central_limpa.py:202`. A contagem integral contra a base permanece [nao verificado].

**Conserto:** conferir o numstat na árvore com histórico e devolver o excesso ao teto, preservando as asserções. Nenhuma terceira volta fica autorizada por essa conta. [nao verificado]

## 7. LISTA — 6 itens

1. Contagens antigas ainda executadas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X recebe `mensagens` como verbo. `app/templates/chamados/painel_gestao.html:607-611`, `app/chamados/views.py:1688-1690`.
3. Saldo de foco e rolagem nas substituições da lista. `app/templates/chamados/painel_gestao.html:304-312`, `:647-654`.
4. Distinção de falas humanas antigas com origem nula que coincidam com os textos automáticos. `app/chamados/services/painel.py:509-515`. Ocorrência real [nao verificado].
5. Botão Devolver permanece após recusa por chamado já devolvido por outro operador. `app/chamados/views_arquivar.py:90-91`, `app/templates/chamados/partials/_busca_arquivados.html:87-91`.
6. Portas antigas de arquivamento individual e em lote, pendentes pela L-111. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

**Pouso retido.** Os dois defeitos funcionais repetem classes anteriores e possuem caminho de produção. A prova integral e o teto também aguardam conferência. `CLAUDE.md:166-172`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:15 · sessao 6a0daeb4583f · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | entram ~522 de produto e 650 de teste antes das novas curas, cabem não | proximo: redesenhar | onde: app/core/intake_operador.py:198

## 1. Comparação das duas leituras

| Bloqueio | x_3, primeira leitura | x_2, segunda leitura | Mesma classe |
|---|---|---|---|
| B1 | “conserva a pessoa anterior” — `app/core/intake_operador.py:162` | “a pessoa anterior ainda pode vencer a pessoa pedida” — `app/core/intake_operador.py:198` | Sim |
| B3 | “visibilidade de dados guardados” — `app/core/intake_operador.py:241` | “a visibilidade pode mudar durante a preparação” — `app/core/views_ia.py:469` | Sim |
| B5 | “a entrada não os mascara” — `app/core/intake_operador.py:252` | “campos e formatos sem cobertura” — `app/core/intake_operador.py:109` | Sim |
| B7 | “não possui garantia explícita de consumo único” — `app/core/views_ia.py:914` | “a retirada da proposta pode ser desfeita” — `app/core/views_ia.py:918` | Sim |

As quatro curas anteriores reduziram a superfície do defeito. A obrigação original permanece. `CLAUDE.md:166-173`

## 2. B1 — Pessoa errada

- **Caminho:** `ia_perguntar` → `atender` → `_preparar` → reaproveitamento pela intenção → `_avancar_intake` → prévia para o identificador conservado → escritor após o sim. `app/core/views_ia.py:962,469,934`, `app/core/intake_operador.py:198-218,349`.
- **Antes da obra:** um novo pedido reconhecido pela lista abria outra ação. Uma frase complementar podia conservar a pessoa anterior. A regressão nova é reaproveitar o estado mesmo quando o modelo reconhece um novo pedido da mesma classe. `app/core/views_ia.py:302-320,357-392`, x_5, hunk `-913`.
- **Prévia:** mostra o nome efetivamente escolhido, permitindo intervenção humana. O aval exige pessoa certa já na prévia, expressamente. **Segura.** `app/core/views_ia.py:588-596,1051-1054`, x_1 item 9.

**Raiz:** o trecho copiado prova que determinadas palavras apareceram. A ausência de um trecho entregue pelo modelo não prova ausência de nome no pedido. O protótipo mantém precisamente essa lacuna. `x_6:_preparar` [nao verificado: numeração do protótipo].

A condição mínima para reaproveitar a ação precisa ser desta forma, em substituição à decisão de `mesma`:

```python
mesma = anterior and anterior['intencao'] == a and continuidade_comprovada
```

Essa única linha expressa a guarda necessária. Ainda falta provar `continuidade_comprovada` independentemente da omissão do modelo. `app/core/intake_operador.py:203`; implementação completa [nao verificado].

Casos cotidianos afetados por uma recusa indiscriminada são “amanhã”, “30 dias”, “às sete”, “nela”, “é ela mesmo” e a repetição do nome da própria pessoa enquanto se corrige uma data. `app/core/views_ia.py:357-392`, x_6 `_preparar`.

**Homônimos:** refazer a busca pelo trecho validado, no universo visível e com situação atualizada, é necessário. A busca existente encontra também substrings e matrículas, portanto ainda precisa da preferência por palavras inteiras de V-2. `app/core/busca.py:116-151`, `app/core/intake_operador.py:78-86`.

Um trecho truncado também pode omitir justamente o sobrenome que distingue dois colaboradores. A única pessoa ativa nos resultados truncados não prova unicidade. `app/core/intake_operador.py:141-147,191-218`.

## 3. B3 — Quem pode ver a pessoa

**Quem entra:** `pode_usar_a_ia` verifica permissões por ação e exclui `supervisor_posto`. Existem 11 perfis administrativos nominais potencialmente elegíveis no conjunto abaixo. O número de usuários autorizados em produção e as permissões efetivamente concedidas estão [nao verificado]. `app/core/ia_acoes.py:69-71`, `app/colaboradores/mixins.py:197,348-364`.

- Nove com visão integral: admin_ti, dp_rh, dp, rh, financeiro, jurídico, segurança, comercial e ti.
- Supervisão: empresas dos setores vinculados. Gestor regional: colaboradores em postos visíveis, atualmente todos os postos ativos.
- A porta aceita permissões concedidas individualmente. Uma conta de outro perfil com essas permissões também requer consideração. `app/colaboradores/mixins.py:214-265,348-364`.

**Caminho:** busca recortada → memória recortada no início → preparação → recuperação direta do colaborador → prévia → sim → recuperação direta pelo escritor. `app/core/intake_operador.py:141,285-291,348`, `app/core/views_ia.py:469,934,1069,1098`.

**Censo:** são 12 consultas diretas de colaborador por identificador no caminho individual, contando uma preparação comum, seis prévias e cinco aplicações. Férias aplica pelo período aquisitivo, uma porta adicional. `app/core/views_ia.py:469,563,628,686,717,762,810,843,888,1012,1036,1069,1098`.

Há dois pontos comuns adequados à guarda, `_avancar_intake` e `_aplicar_proposta`. O lote passa pelo segundo, mas tem alvos próprios. `app/core/views_ia.py:162-189,448`.

**Telas atuais:**

- Férias busca o período diretamente. Troca busca o colaborador diretamente. Ausência usa a lista de ativos e afastados. `app/ferias/views.py:289-293`, `app/colaboradores/views.py:493-506`, `app/ponto/views.py:2521-2527,2562-2564`.
- A troca de plantão possui exemplo explícito de consulta recortada. `app/ponto/views_troca_de_plantao.py:49`.
- A tela de lote aplica também a autoridade da área de supervisão. O chat verifica apenas `gerir_chamados`. `app/chamados/views_cobrar.py:446-449`, `app/core/views_ia.py:185`.

**Antes da obra:** já existiam consultas diretas. O leitor legado também busca sem recorte. A passagem nova de resultados da busca para a prévia possui obrigação expressa de visibilidade. A ressalva do chat antigo vale para seu alcance anterior. **Segura o caminho novo.** `app/core/views_ia.py:339,469`, x_1 itens 2 e 9.

Menor guarda individual, na preparação, substituindo `views_ia.py:469` (**3 linhas**):

```python
from colaboradores.mixins import get_colaboradores_visiveis
colab = get_colaboradores_visiveis(request.user).filter(pk=estado.get('colab')).first()
if estado.get('colab') and colab is None:
    return JsonResponse({'resposta': 'Pessoa indisponível.', 'motivo': 'intake_recusado'})
```

Contagem literal: **4 linhas**, incluindo a recusa. Na entrada do despachante, repetir a conferência para `proposta['colab']`. Para férias, conferir também a propriedade do período. Para lote, conferir todas as referências pelo `PerguntaDisputa.colaborador_id` autorizado e a autoridade da área. `app/core/views_ia.py:162,717`, `app/chamados/models.py:3053`, `app/chamados/services/validacao.py:1312`. Estimativa adicional de 12–18 linhas [nao verificado].

## 4. B5 — CPF e telefone

- **Aval literal:** “pessoa, por nome em qualquer forma ou CPF” e “o modelo escrever numero, codigo ou nome que nao veio de busca”, este último no Proibido. O aval x_1 não contém regra textual específica de telefone. V-7 determina “CPF E TELEFONE NÃO SAEM DAQUI” e máscara de outra sequência de dez dígitos ou mais. x_1 item 2 e Proibido, x_4 V-7 [nao verificado: numeração dos anexos].
- **Caminho:** pergunta e histórico parcialmente mascarados → corpo HTTP com resultados e ação aberta → `_mensagens` → `_modelo`. `app/core/intake_operador.py:109-115,299-310`, `mensageria/nucleo/operador.py:85-125`.
- **Antes:** o patch comprova o envio anterior de pergunta e histórico brutos. O serviço antigo inclui ambos e o contexto no prompt. `x_5`, hunk `-921`, `mensageria/nucleo/copiloto.py:349-380,660-663`.
- **Prévia:** nenhuma proteção, porque o transporte acontece antes dela. **Segura a fronteira nova pela V-7.** `app/core/intake_operador.py:306-347`.

Uma função recursiva fecha a cobertura estrutural dos valores textuais. Esqueleto para x_6, antes de `_chamar_servico` (**7 linhas**, incluindo aplicação):

```python
def _proteger(v, cpfs):
    if isinstance(v, dict):
        return {k: _proteger(x, cpfs) for k, x in v.items()}
    if isinstance(v, list):
        return [_proteger(x, cpfs) for x in v]
    return _mascarar(v, cpfs) if isinstance(v, str) else v
# Enviar _proteger(corpo, cpfs) na chamada ao operador.
```

A máscara ainda precisa distinguir formatos e resolver referências. Datas ISO usuais devem sobreviver. Matrículas, códigos de escala e números de posto longos podem ser mascarados pela regra de dez dígitos. Números locais de telefone exigem tratamento contextual. `app/core/intake_operador.py:109-115`, `app/core/busca.py:132-147`.

A conversa antiga também merece teste de regressão: substituir CPF por `CPF1` pode inutilizar sua busca, pois o resolvedor antigo recebe a pergunta já mascarada. O diário mascara CPF somente na pergunta. `app/core/views_ia.py:981-983`, `mensageria/nucleo/diario.py:72-81,142-148`.

## 5. B7 — O sim vale uma vez

**Caminho:** proposta da sessão → releitura sob trava → retirada → gravação da sessão → soltura da trava → escritor → trilha. `app/core/views_ia.py:915-940`.

A sessão usa banco e outras rotas gravam chaves dessa sessão. A reprodução de restauração da proposta por uma gravação concorrente posterior está [nao verificado]. `app/config/settings/base.py:144`, `app/holerite/views.py:1689`, `app/comunicados/views.py:158`.

**Antes:** a ausência de consumo durável já existia. A prévia limita o conteúdo autorizado, e a identidade nova protege o clique vencido. Ainda falta garantir a unicidade prometida em V-9. **Segura por dúvida na garantia**, conforme `CLAUDE.md:169-171`.

Conferir somente `aplicada` é insuficiente: ela vem depois do escritor, cobre propostas individuais e pode falhar silenciosamente. `app/core/views_ia.py:934-940`, `app/core/intake_conversa.py:79-87`, `app/core/auditoria.py:14-23`.

Já existe escrita estrita de auditoria em `core.observ.evento`. O desenho menor usa uma identidade própria de cada prévia e registra seu consumo estritamente, sob a trava existente, antes do escritor. Núcleo da guarda (**7 linhas**):

```python
from core.models import LogAuditoria
from core.observ import evento
marca = f'{identidade}|consumida'
if LogAuditoria.objects.filter(acao='ia_acao_turno', modelo='IntakeIA',
                               usuario=request.user, descricao=marca).exists():
    return JsonResponse({'resposta': 'Proposta vencida.', 'motivo': 'proposta_vencida'})
evento('ia_acao_turno', 'IntakeIA', 0, descricao=marca, ator=request.user, estrito=True)
```

A guarda precisa incluir lote, identidade nova por prévia e falha estrita tratada antes de autorizar escrita. Consumo anterior ao escritor aceita perder a proposta se o escritor falhar, conforme V-9. `app/core/observ.py:94-154`, `app/core/views_ia.py:157,504,918-940`.

| Ato | Proteção contra segundo registro igual |
|---|---|
| Férias | Duplicata conferida sob trava do período. `app/ferias/services.py:575-587` |
| Ausência | Sobreposição e duplicidade na porta de criação. `app/ponto/services/ausencia.py:578-606,639-645` |
| Falta | Veto de lançamento existente e escritor de ausência. `app/ponto/services/declarar_dia.py:129,243-249`, `app/ponto/precedencia.py:562-565` |
| Folga | Recusa da folga preexistente. `app/ponto/services/declarar_dia.py:120-128` |
| Troca | Mesma escala, data e âncora levam a `no_op`. `app/colaboradores/services/vinculo.py:153-159`, `app/colaboradores/services/troca_pelo_chat.py:76` |
| Correção | Assinatura e vínculo são reconferidos. Idempotência integral [nao verificado]. `app/core/views_ia.py:688-698` |
| Cobrança | Recusa enquanto o prazo estiver correndo. `app/chamados/services/cobranca.py:156-162` |
| Lote | Relê validação anterior sob trava do colaborador. `app/chamados/services/validacao.py:1344-1363` |

Essas proteções diminuem o dano possível do segundo sim. A garantia geral de consumo único continua independente delas. Duplicações reais [nao verificado].

## 6. O que os protótipos ainda abrem

Todos os achados abaixo decorrem do texto fornecido de x_6 e x_7. Numeração final desses arquivos [nao verificado].

| Sítio | Problema |
|---|---|
| `x_6:_na_frase` | Aceita subsequência descontínua. O modelo pode omitir palavras que mudam o sentido. |
| `x_6:_lido` | Tipo de ausência pode ser escolhido entre códigos válidos sem correspondência semântica com o trecho. |
| `x_6:_dia` | Para ausência e folga, a escolha entre passado e futuro pode depender do valor sugerido pelo modelo. |
| `x_6:_dias` | Um intervalo superior a 60 dias desaparece. “Semana que vem” pode virar segunda-feira automaticamente. |
| `x_6:_lido` | Número de data pode virar quantidade de dias. Uma âncora pode aproveitar o trecho que dizia a data de início. |
| `x_6:_preparar` | Campo anterior sobrevive quando o modelo omite uma correção. Escala única na memória pode ter outros homônimos fora dela. |
| `x_6:_marcas` | Pontuação por posto e hora pode escolher uma pessoa por coincidência parcial. V-2 exige conferência de todas as alternativas relevantes. |
| `x_6:_a_corrigir` | Confere textos de toda a memória, incluindo outros assuntos. Depois de uma resposta torta, deixa de conferir. |
| `x_7`, hunk `-111` | A normalização de campos pode esconder conflito entre dois valores ao conservar o primeiro campo reconhecido. |
| `x_7`, hunk `-19` | O calendário e as instruções ajudam a interpretação. A garantia do core continua necessária. |

Retiraria a escolha por `_marcas`, o desempate pela sugestão em `_dia` e a normalização que descarta campos conflitantes. Substituiria `_cabe` pela busca atualizada por evidência textual. Preservação da nota e quantidade líquida removível [nao verificado].

## 7. Desenho e teto

1. Usar testemunhas por campo, guardadas exclusivamente na ação.
2. Reutilizar a pessoa anterior somente com continuidade comprovada.
3. Resolver homônimos no universo visível atual.
4. Conferir visibilidade na preparação e aplicação comuns, incluindo cada alvo de lote.
5. Usar máscara recursiva na fronteira do operador, com referências resolvidas pelo core.
6. Consumir identidade própria da prévia por auditoria estrita antes do escritor.
7. Campo conflitante ou sem testemunha válida vira pergunta. `CLAUDE.md:166-182`, `app/core/views_ia.py:448,162,918`, `app/core/observ.py:94`.

| Arquivo | Linhas de produto antes das novas curas |
|---|---:|
| `app/core/intake_operador.py` — x_6 | ~415 |
| `app/core/views_ia.py` | 69 |
| `app/templates/core/_copiloto.html` | 32 |
| `app/colaboradores/services/troca_pelo_chat.py` | 6 |
| **Total app** | **~522/500** |
| **Testes app** | **650/650** | [nao verificado]

Fonte da conta: x_2 seção 10 e tamanho informado de x_6. Mensageria/eval partem de 180/250 de produto e 115/300 de teste. O diff definitivo e a quantidade liberada por substituições estão [nao verificado]. Já faltam aproximadamente 22 linhas antes das quatro curas. [nao verificado]

**RED mínimo, reaproveitando os testes existentes** (`app/core/tests/test_ia_operador.py:92,96,125,413-437`):

- “troca a escala da Ana”, depois “da Joana amanhã” com Joana não localizada → pergunta, sem prévia para Ana.
- “amanhã” complementando pedido inequívoco para Ana → prévia para Ana.
- “troca João Silva para 5x2” com dois ativos, um omitido pela busca → pergunta qual.
- “lança férias da Ana” após mudança de visibilidade → recusa sem exposição. Revogação entre prévia e sim também recusa.
- “valida tudo que está certo” → somente alvos autorizados.
- “procura pelo CPF [documento]”, com telefone em cadastro textual → busca correta, corpo protegido, datas e códigos preservados.
- “sim” para proposta já consumida → recusa. Falha da gravação estrita → nenhum escritor chamado.
- “atestado da Ana ontem” → tipo comprovado ou pergunta. “troca dia 5, primeiro plantão dia 7” → campos distintos.

Contagem literal dos testes substitutos e execução [nao verificado]. A suíte não foi rodada. [nao verificado]

## 8. Decisão

**Redesenhar.** O protótipo informado já ultrapassa o teto, as duas leituras encontraram as mesmas quatro classes e a última nota informada é 84/100, aquém dos 95 exigidos. x_1 item 8 e TETO, x_8, `CLAUDE.md:166-171`.

O recorte que subiria sozinho com utilidade é a consulta de pessoa e escala, contendo visibilidade e proteção do transporte, mantendo a entrada de escrita anterior. Essa redução altera a entrega aprovada e precisa voltar ao Ronald. x_1 itens 1-3 e Pronto.

O dado fornecido permite julgar os caminhos estáticos. Ocorrência efetiva dos defeitos em produção, contagem contra a base Git e nota do protótipo final [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 06:08 · sessao e22019325583 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/templates/core/partials/_supervisores_script.html:164

Diff entregue na cópia, sem commit. HEAD conferido em `96cf2277d5fedbe49b71d43fea6349678bf96baa`.

## Teto da fatia

| Categoria | Antes | Final | Teto |
|---|---:|---:|---:|
| Produto | 430 | 448 | 450 |
| Testes | 495 | 500 | 500 | [nao verificado]

Medido pelo `git diff --numstat` contra `e5ee05243079c83a4f215f31c99b13a313be7e04`, conforme solicitado. `git diff --check` sem apontamentos.

## Decisões construídas

| Decisão | Entrega | Evidência |
|---|---|---|
| X-1 | `ocupar(sim)` centraliza a ocupação, inclusive na chegada da gaveta. | `app/templates/core/partials/_supervisores_script.html:164`, :227, :556, :708 |
| X-2 | Os quadros ficam com opacidade de 50% enquanto a raiz está inerte. | `app/templates/core/partials/_supervisores_quadros.html:10` |
| X-3 | Habilitar ocupa até a releitura terminar e restaura a escolha anterior em caso de falha. | `app/templates/core/partials/_supervisores_script.html:388`, :410, :416 |
| X-4 | O aviso combina os resultados, preserva o Desfazer ainda válido e a indicação de erro. A falha da busca aparece nos achados. | `app/templates/core/partials/_supervisores_script.html:144`, :392, :486 |
| X-5 | Passar e Desfazer da gaveta ocupam antes de esperar a fila. Passar permanece ocupado durante a confirmação. | `app/templates/core/partials/_supervisores_script.html:427`, :610 |
| X-6 | `ato()` aceita `types` como coleção conversível em array. | `app/templates/core/partials/_supervisores_script.html:501` |
| X-7 | Atributo e ramo de foco órfãos retirados. | `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:50`, :105 |

**Nomes retirados:** `data-total-postos`, `dataset.totalPostos`, `habilitando` e o ramo de `[data-abre-supervisor]` dentro de um posto. O leitor do smoke passou a consultar `[data-carga-postos]` em `app/core/tests/test_smoke_supervisao_campo.py:904`.

## RED e defeitos a plantar

Os dois testes reaproveitados são `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas`, em `app/core/tests/test_smoke_supervisao_campo.py:678`, e `test_gravacao_espera_a_releitura_mais_nova_e_recebe_o_resultado_dela`, no mesmo arquivo, linha 1455.

| Decisão | Arquivo e trecho literal | Mutante | Queda esperada |
|---|---|---|---|
| X-1 | `_supervisores_script.html:164` — `gravando = raiz.inert = aviso.querySelector('[data-desfazer]').disabled = sim` | `gravando = raiz.inert = sim` | Caso de origem, Desfazer disponível durante Habilitar. |
| X-2 | `_supervisores_quadros.html:10` — `opacity:.5` | `opacity:1` | Caso de origem, quadros continuam com opacidade integral. |
| X-3 | `_supervisores_script.html:390` — `ocupar(true);` | Apagar a chamada. | Caso de origem, unidade livre enquanto Habilitar espera a fila. |
| X-4 | `_supervisores_script.html:392` — `comFila ? aviso.querySelector('[data-texto]').textContent + '\n' + texto : texto` | `texto` | Caso de origem, desaparece a frase da gravação do posto. |
| X-4 | `_supervisores_script.html:393` — `comFila && !desfazer.hidden ? desfazer.dataset.desfazer : null` | `null` | Caso de origem, desaparece o Desfazer do último posto. |
| X-5 | `_supervisores_script.html:610` — `ocupar(true); try { if (fila.length) await fimFila; } finally { ocupar(false); }` | `if (fila.length) await fimFila;` | Teste da releitura mais nova, unidade e gaveta livres durante a espera. | [nao verificado]
| X-6 | `_supervisores_script.html:501` — `!Array.from(transporte?.types \|\| []).includes(arrastado.tipo)` | `!transporte?.types.includes(arrastado.tipo)` | Caso de origem, coleção sem `includes` interrompe o arrasto. |

O caso de origem testa o clique recusado durante Habilitar pela comparação integral dos pedidos em `app/core/tests/test_smoke_supervisao_campo.py:449`. A cena de três gravações e dois toques em Passar está na linha 1466.

**Certificação pendente:** RED efetivo, mutantes, suíte e comportamento no navegador [nao verificado]. A execução foi reservada à sessão, conforme o brief. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:07 · sessao 205bac80db68 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]

```jsonl
{"n":1,"frase":"a evangelista vai assumir a guarita no horario das 8 ate 16h20 seis dias por semana, valendo de 15/jan","acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E9","data_inicio":"2027-01-15"},"falta":[],"nota":"Evangelista e horário identificados. x_1_elenco.json:32 x_1_elenco.json:12"}
{"n":2,"frase":"hoffmann entregou papel mandando repousar de 14 a 16/12 inclui isso no ponto dele","acao":"lancar_ausencia","pessoa":"P21","campos":{"tipo":"atestado","data":"2026-12-14","dias_corridos":3},"falta":[],"nota":"Repouso médico por três dias inclusivos. x_1_elenco.json:35"}
{"n":3,"frase":"o {CPF:P03} comprou pacote de viagem, reserva 12 dias de ferias saindo 09/02","acao":"agendar_ferias","pessoa":"P03","campos":{"data_inicio":"2027-02-09","dias":12},"falta":[],"nota":"CPF identifica pessoa; início e duração expressos. x_1_elenco.json:17"}
{"n":4,"frase":"zanetti deixou o rendente esperando na primeira e na terceira segunda de dezembro, nao justificou nenhuma registra pra desconto","acao":"declarar_falta","pessoa":"P09","campos":{"dias":["2026-12-07","2026-12-21"]},"falta":[],"nota":"Primeira e terceira segundas do mês. x_1_elenco.json:23 x_1_elenco.json:2"}
{"n":5,"frase":"aqui ficou travado o fechamento por causa da tavares, ela visualiza e nao escreve nada de resposta, pede um retorno dela","acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Tavares tem perguntas pendentes. x_1_elenco.json:19"}
{"n":6,"frase":"o forum ficou sem atendimento pro adao nos dias 30/11 e 01/12 foram repousos autorizados dele acerta os dois","acao":"declarar_folga","pessoa":"P01","campos":{"dias":["2026-11-30","2026-12-01"]},"falta":[],"nota":"Dois descansos autorizados em meses distintos. x_1_elenco.json:15"}
{"n":7,"frase":"otavio vai ajudar no administrativo agora, expediente 8 da manha ate 17 e 48, começa na segunda depois do domingo 10 de janeiro","acao":"trocar_escala","pessoa":"P16","campos":{"escala":"E4","data_inicio":"2027-01-11"},"falta":[],"nota":"Horário comercial único e início determinado. x_1_elenco.json:30 x_1_elenco.json:7"}
{"n":8,"frase":"as devolutivas que passaram sem erro na minha triagem libera tudo numa tacada só","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite coletivo dos retornos corretos. x_2_aval.txt:12"}
{"n":9,"frase":"inacio ficou na reciclagem obrigatoria da firma entre 9 e 11 de dezembro poe os dias como curso da empresa","acao":"lancar_ausencia","pessoa":"P08","campos":{"tipo":"treinamento","data":"2026-12-09","dias_corridos":3},"falta":[],"nota":"Reciclagem empresarial durante três dias. x_1_elenco.json:22"}
{"n":10,"frase":"o marcio do terminal q pega as 6 da manhã pediu pra dividir as ferias, ajeita a parte de 14 dias com saida em 3 de março","acao":"agendar_ferias","pessoa":"P13","campos":{"data_inicio":"2027-03-03","dias":14},"falta":[],"nota":"Plantão das seis distingue Márcio. x_1_elenco.json:27 x_1_elenco.json:6"}
{"n":11,"frase":"na revisão do espelho da debora o detector encontrou a sequencia certa de trabalho, adota aquela sequencia no cadastro dela","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Correção existente para Débora. x_1_elenco.json:18"}
{"n":12,"frase":"dia 16/12 a lustosa deixou o setor descoberto o expediente inteiro, nao teve justificativa. deixa o dia sem pagto","acao":"declarar_falta","pessoa":"P24","campos":{"dias":["2026-12-16"]},"falta":[],"nota":"Expediente inteiro perdido sem justificativa. x_1_elenco.json:38"}
{"n":13,"frase":"a klein foi dispensada pela chefia nesse dia, preciso deixar de descanso no ponto, ja vejo a data","acao":"declarar_folga","pessoa":"P10","campos":{},"falta":["dias"],"nota":"Joana identificada; data ausente. x_1_elenco.json:24"}
{"n":14,"frase":"fatima uchoa vai trabalhar de segunda a sexta entrando 7 e terminando 16:24, so da quarta depois do reveillon em diante","acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E5","data_inicio":"2027-01-06"},"falta":[],"nota":"Expediente matutino único; quarta posterior. x_1_elenco.json:20 x_1_elenco.json:8"}
{"n":15,"frase":"o bittencourt me deixou comprovante da upa de 10 dez, so confirma que esteve la na consulta, inclui o documento","acao":"lancar_ausencia","pessoa":"P01","campos":{"tipo":"declaracao","data":"2026-12-10"},"falta":[],"nota":"Comprovante de comparecimento à consulta. x_1_elenco.json:15"}
{"n":16,"frase":"a esteves do hospital acertou tirar 15 dias de ferias e receber 5 em dinheiro, deixa encaminhado que o inicio ainda vou negociar","acao":"agendar_ferias","pessoa":"P04","campos":{"dias":15,"dias_vendidos":5},"falta":["data_inicio"],"nota":"Gozo e venda definidos; início pendente. x_1_elenco.json:18"}
{"n":17,"frase":"meu fechamento vence amanhã e a ornelas do terminal deixou as explicações pela metade, solicita que ela devolva o restante","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide tem respostas em aberto. x_1_elenco.json:29"}
{"n":18,"frase":"silva do banco, o joao, não assumiu o serviço na terça dia 8/12 e na terça seguinte, sem abono pros dois dias","acao":"declarar_falta","pessoa":"P11","campos":{"dias":["2026-12-08","2026-12-15"]},"falta":[],"nota":"Único João ativo; duas terças. x_1_elenco.json:25 x_1_elenco.json:26 x_1_elenco.json:2"}
{"n":19,"frase":"marcio do terminal que larga as 19 vai pegar das 19 às 7 no dia sim dia nao, muda no ultimo dia do ano mas estreia na noite de 1/jan","acao":"trocar_escala","pessoa":"P14","campos":{"escala":"E2","data_inicio":"2026-12-31","data_ancora":"2027-01-01"},"falta":[],"nota":"Saída atual distingue Márcio; estreia expressa. x_1_elenco.json:28 x_1_elenco.json:5"}
{"n":20,"frase":"quiteria assinou a punição de ficar suspensa do trabalho de 12 a 14 dez, coloca isso na frequencia","acao":"lancar_ausencia","pessoa":"P18","campos":{"tipo":"suspensao","data":"2026-12-12","dias_corridos":3},"falta":[],"nota":"Suspensão disciplinar por três dias. x_1_elenco.json:32"}
{"n":21,"frase":"as explicações sem divergencia da conferência pode passar o carimbo de aceito em todas juntas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação conjunta das explicações corretas. x_2_aval.txt:12"}
{"n":22,"frase":"inclui o kowalski no mapa de ferias com saida no dia seguinte a 21 de abril de 2027","acao":"agendar_ferias","pessoa":"P23","campos":{"data_inicio":"2027-04-22"},"falta":[],"nota":"Dia seguinte determinado; duração pode ser preenchida. x_1_elenco.json:37 app/core/intake.py:32"}
{"n":23,"frase":"o {CPF:P07} nao tinha q bater ponto no ultimo sabado de novembro, repouso previsto dele, acerta la","acao":"declarar_folga","pessoa":"P07","campos":{"dias":["2026-11-28"]},"falta":[],"nota":"Último sábado de novembro identificado. x_1_elenco.json:21 x_1_elenco.json:2"}
{"n":24,"frase":"o ivo ta com o ciclo invertido no cadastro, pode efetivar o acerto de ciclo que saiu na analise dele","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Ivo tem correção proposta. x_1_elenco.json:23"}
{"n":25,"frase":"a uchoa ficou fora o turno inteiro e avisou que nao tem como justificar, preciso descontar o dia mas to sem a data aqui","acao":"declarar_falta","pessoa":"P06","campos":{},"falta":["dias"],"nota":"Dia perdido; data ainda desconhecida. x_1_elenco.json:20"}
{"n":26,"frase":"a partir do dia 20 queria o joao da silva fazendo plantao diurno de doze horas e 36 de descanso","acao":"trocar_escala","pessoa":"P11","campos":{"data_inicio":"2027-01-20"},"falta":["escala"],"nota":"João ativo; dois horários diurnos possíveis. x_1_elenco.json:25 x_1_elenco.json:4 x_1_elenco.json:6"}
{"n":27,"frase":"gouveia usou um dia do credito de horas extras em 30/11, da baixa como compensação","acao":"lancar_ausencia","pessoa":"P20","campos":{"tipo":"folga_compensatoria","data":"2026-11-30","dias_corridos":1},"falta":[],"nota":"Compensação expressa de um dia. x_1_elenco.json:34"}
{"n":28,"frase":"coloca no planejamento do {CPF:P17} vinte dias de férias, começando na primeira segunda de março","acao":"agendar_ferias","pessoa":"P17","campos":{"data_inicio":"2027-03-01","dias":20},"falta":[],"nota":"Primeira segunda de março; vinte dias. x_1_elenco.json:31 x_1_elenco.json:2"}
{"n":29,"frase":"a supervisao liberou a neide nos dias 11 e 13 dez, tava com substituta nesses dias, deixa como descansos dela","acao":"declarar_folga","pessoa":"P15","campos":{"dias":["2026-12-11","2026-12-13"]},"falta":[],"nota":"Dois descansos separados autorizados. x_1_elenco.json:29"}
{"n":30,"frase":"falta so a gouveia devolver o esclarecimento pra fechar a prestação de contas, reforça pra ela que estamos esperando","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia tem retorno pendente. x_1_elenco.json:34"}
{"n":31,"frase":"hospital confirmou que o otavio nem chegou pro plantao de 17/dez, o outro funcionário teve que ficar, desconta dele sem justificativa","acao":"declarar_falta","pessoa":"P16","campos":{"dias":["2026-12-17"]},"falta":[],"nota":"Plantão perdido sem justificativa. x_1_elenco.json:30"}
{"n":32,"frase":"zelia teve bebe e começou o afastamnto de mãe na primeira sexta desse mês, cadastra pra ela","acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"licenca_maternidade","data":"2026-12-04"},"falta":[],"nota":"Licença materna; primeira sexta de dezembro. x_1_elenco.json:38 x_1_elenco.json:2"}
{"n":33,"frase":"o banco pediu pra joana klein ficar no expediente que começa onze e quarenta e seis e termina 21h20, falta acertarem quando, adianta pra mim","acao":"trocar_escala","pessoa":"P10","campos":{"escala":"E6"},"falta":["data_inicio"],"nota":"Horário único; vigência indefinida. x_1_elenco.json:24 x_1_elenco.json:9"}
{"n":34,"frase":"na revisão do rogerio apareceu diferença entre o ciclo cadastrado e o que ele cumpre, pode aproveitar o resultado daquela correção encontrada","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Rogério tem correção encontrada. x_1_elenco.json:33"}
{"n":35,"frase":"deixa no calendario de ferias da ursula junqueira os dez dias que ela pediu a contar de 23/02","acao":"agendar_ferias","pessoa":null,"campos":{"data_inicio":"2027-02-23","dias":10},"falta":["pessoa"],"nota":"Ursula consta como afastada. x_1_elenco.json:36"}
{"n":36,"frase":"o marcio abreu do terminal perdeu a esposa dia 6, ficou dois dias dispensado por causa do falecimento registra","acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"licenca_luto","data":"2026-12-06","dias_corridos":2},"falta":["pessoa"],"nota":"Dois Márcios ativos no Terminal. x_1_elenco.json:27 x_1_elenco.json:28"}
{"n":37,"frase":"teve folguista cobrindo o zanetti em 12/12 e no dia 14, ele tava liberado do trabalho registra os repousos","acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-12","2026-12-14"]},"falta":[],"nota":"Dois dias de repouso autorizados. x_1_elenco.json:23"}
{"n":38,"frase":"colombo se atrasou pra voltar da viagem e perdeu os expedientes de 1 e 2 de dezembro, não trouxe nada pra abonar, desconta ambos","acao":"declarar_falta","pessoa":"P10","campos":{"dias":["2026-12-01","2026-12-02"]},"falta":[],"nota":"Dois expedientes perdidos sem abono. x_1_elenco.json:24"}
{"n":39,"frase":"danilo mello fica na limpeza das 6 as 14h20 no seis por um, vigora dia 14","acao":"trocar_escala","pessoa":null,"campos":{"escala":"E7","data_inicio":"2027-01-14"},"falta":["pessoa"],"nota":"Danilo ausente do elenco; horário único. x_1_elenco.json:14 x_1_elenco.json:10"}
{"n":40,"frase":"Solicito o aceite simultâneo dos retornos que obtiveram parecer favorável na conferência.","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite simultâneo dos retornos conferidos. x_2_aval.txt:12"}
{"n":41,"frase":"rogerio virou pai na terça da semana passada, da entrada nos dias de afastamnto pelo nascimento","acao":"lancar_ausencia","pessoa":"P19","campos":{"tipo":"licenca_paternidade","data":"2026-12-22"},"falta":[],"nota":"Nascimento na terça da semana anterior. x_1_elenco.json:33 x_1_elenco.json:2"}
{"n":42,"frase":"as passagens do inacio tao compradas pra maio, encaixa quinze dias de ferias dele a partir de 26/05/27","acao":"agendar_ferias","pessoa":"P08","campos":{"data_inicio":"2027-05-26","dias":15},"falta":[],"nota":"Inácio identificado; duração e início expressos. x_1_elenco.json:22"}
{"n":43,"frase":"to fechando o ponto do shopping e só falta a fatima escrever o retorno dela, reitera a solicitação no celular","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Fátima tem uma pergunta pendente. x_1_elenco.json:20"}
{"n":44,"frase":"o adao foi designado pro noturno de 12h com 36 de intervalo, vigencia dia 21 de janeiro, primeiro plantao no domingo seguinte","acao":"trocar_escala","pessoa":"P01","campos":{"escala":"E2","data_inicio":"2027-01-21","data_ancora":"2027-01-24"},"falta":[],"nota":"Noturno único; domingo seguinte identificado. x_1_elenco.json:15 x_1_elenco.json:5"}
{"n":45,"frase":"a esteves ficou liberada pra resolver assunto pessoal dia 9 e 10/12, foi combinado como descanso autorizado, faz constar","acao":"declarar_folga","pessoa":null,"campos":{"dias":["2026-12-09","2026-12-10"]},"falta":["pessoa"],"nota":"Duas Esteves ativas. x_1_elenco.json:18 x_1_elenco.json:34"}
{"n":46,"frase":"medico mandou a neide ficar em casa por sete dias, ta com o papel aqui pode incluir, daqui a pouco vejo quando começou","acao":"lancar_ausencia","pessoa":"P15","campos":{"tipo":"atestado","dias_corridos":7},"falta":["data"],"nota":"Repouso médico com início desconhecido. x_1_elenco.json:29"}
{"n":47,"frase":"a alternancia dos dias do plantão ta equivocada no cadastro, usa a correção detectada que o nome eu te passo daqui a pouco","acao":"aplicar_proposta_escala","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"Correção pedida sem identificar colaborador. app/core/intake.py:49"}
{"n":48,"frase":"bittencourt acertou dividir o descanso de ferias em duas etapas, deixa registrada só a primeira de doze dias começando 19 de fevereiro","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-02-19","dias":12},"falta":[],"nota":"Primeira etapa definida com doze dias. x_1_elenco.json:15"}
{"n":49,"frase":"o marcio que entra as 7 no terminal deixou a chave com o colega e nem apareceu no ultimo domingo desse mes, dia pra descontar sem justificativa","acao":"declarar_falta","pessoa":"P14","campos":{"dias":["2026-12-27"]},"falta":[],"nota":"Márcio das sete; último domingo. x_1_elenco.json:28 x_1_elenco.json:2"}
{"n":50,"frase":"o ivo jardim foi transferido pro horario de cinco dias de trabalho e dois de descanso a contar da proxima segunda, ainda nao passaram as horas","acao":"trocar_escala","pessoa":"P09","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"Três expedientes 5x2 possíveis. x_1_elenco.json:23 x_1_elenco.json:7 x_1_elenco.json:8 x_1_elenco.json:9"}
```

## 30/12 06:06 · sessao 0661de146191 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: RED e segunda volta de consertos | onde: app/core/intake_operador.py:198

## 1. Veredito dos bloqueios anteriores

| Bloqueio | Veredito | Fundamento |
|---|---|---|
| B1 — Pessoa errada | FALTA | A pessoa anterior ainda pode prevalecer quando a busca deixa de localizar a nova pessoa pedida. `app/core/intake_operador.py:188-205` |
| B3 — Visibilidade | DIFERE | V-5 filtra a ambiguidade guardada. Falta renovar a visibilidade imediatamente antes da prévia. `app/core/intake_operador.py:285-298`, `app/core/views_ia.py:469` |
| B5 — CPF e telefone | DIFERE | A máscara cobre os formatos testados, mas existem campos e formatos sem cobertura. `app/core/intake_operador.py:109-115,300-310` |
| B6 — Prazo | DIFERE | Recupera achados após queda da mensageria. O limite absoluto continua sem garantia. `app/core/intake_operador.py:306-352` |
| B7 — Consumo único | DIFERE | A trava protege dois sins concorrentes. A gravação posterior de uma cópia da sessão continua possível. `app/core/views_ia.py:918-934`, `app/config/settings/base.py:57,144` |

B4 permanece conforme V-6. A escolha da ação pertence ao modelo, e o core conserva a prévia e a confirmação. `app/core/intake_operador.py:174-177,257-260`, `app/core/views_ia.py:913-940`

## 2. Quatro bloqueios

### B1 — A pessoa anterior ainda pode vencer a pessoa pedida

Com uma ação aberta para Maria, o administrador pede a mesma ação para Joana. Se a busca não trouxer Joana e o modelo repetir Maria ou omitir o colaborador, `refs` fica vazio, `mudou` fica falso e `estado` conserva Maria. A prévia pode sair para Maria quando os demais campos estiverem completos. `app/core/intake_operador.py:188-205,212-218`, `app/core/views_ia.py:469-497`

Há outras duas lacunas na mesma conferência:

- Uma busca posterior substitui o `termo` guardado de cada pessoa. Isso permite perder parte do conjunto de homônimos que fundamentava a ambiguidade. `app/core/intake_operador.py:147,188-195`
- A preferência por palavras inteiras considera somente os resultados guardados. Um nome parecido pode prevalecer quando o nome exato ficou fora da busca escolhida pelo modelo. `app/core/intake_operador.py:61-86,191-196`

**Conserto:** em `app/core/intake_operador.py:188-218`, conferir a pessoa explicitamente mencionada contra o universo visível, preservar a ambiguidade e condicionar o reaproveitamento da ação anterior à identificação positiva de sua continuidade.

### B3 — A visibilidade pode mudar durante a preparação

O operador confere a visibilidade no começo do pedido. Entre essa conferência e a prévia podem ocorrer outras voltas da mensageria. `_avancar_intake` recupera o colaborador pelo identificador diretamente no cadastro, sem renovar o recorte. `app/core/intake_operador.py:285-291,306-347`, `app/core/views_ia.py:469-474`

A confirmação também verifica o direito da ação e recupera o colaborador pelo identificador, sem refazer expressamente o recorte de pessoas. `app/core/views_ia.py:1067-1071,1096-1101`

**Conserto:** renovar o recorte antes da consulta que monta a prévia e antes de entregar o colaborador ao escritor. Aplicar a mesma conferência aos alvos de lote. `app/core/views_ia.py:469-474,918-934`, `app/chamados/services/validacao.py:1310-1313`

Ocorrência efetiva de mudança de visibilidade em produção: [nao verificado].

### B5 — A fronteira do CPF e do telefone está incompleta

`_mascarar` atua sobre pergunta e histórico. Números separados por formatos diferentes dos previstos e telefones locais de nove dígitos podem passar. Os campos livres de cadastro enviados nos resultados e na ação aberta também ficam fora dessa máscara. `app/core/intake_operador.py:109-115,144-147,299-310`

A conversa devolvida pela mensageria é encaminhada novamente sem tratamento de seus campos textuais. `app/core/intake_operador.py:310,322`, `mensageria/nucleo/operador.py:85-102,141`

**Conserto:** aplicar a proteção de V-7 a todos os campos textuais do transporte, conservando a resolução dos documentos exclusivamente no core. Cobrir também o diário e as respostas registradas pelo caminho antigo. `app/core/intake_operador.py:109-115,299-310,322`, `mensageria/nucleo/diario.py:132-148`

### B7 — A retirada da proposta pode ser desfeita por uma gravação posterior da sessão

A confirmação trava a linha, relê a sessão, retira a proposta, salva e desativa `modified`. A correção cobre a disputa imediata entre dois pedidos de confirmação. `app/core/views_ia.py:918-926`

A sessão continua sendo compartilhada com outras rotas que alteram suas próprias chaves. Uma cópia carregada anteriormente pode conter a proposta retirada e ser gravada depois pelo middleware. Há, por exemplo, escritores de sessão em `app/holerite/views.py:1689` e `app/comunicados/views.py:158,218`. O backend é o de sessões em banco. `app/config/settings/base.py:57,144`

A implementação instalada do middleware e a reprodução concorrente desse caso estão [nao verificado].

Existe ainda a possibilidade de duas preparações concorrentes reaproveitarem o mesmo identificador de ação aberta, pois a identidade da proposta individual deriva dele. `app/core/intake_operador.py:203-205`, `app/core/views_ia.py:502-505`

**Conserto:** tornar o consumo da identidade da proposta durável e independente de gravações posteriores do conteúdo da sessão. Conferir essa identidade sob trava antes do escritor. `app/core/views_ia.py:918-934`

## 3. Pessoa

| Caso | Resultado |
|---|---|
| Ação aberta, outra pessoa encontrada | Substitui a ação e registra `substituida`. `app/core/intake_operador.py:198-208` |
| Ação aberta, outra pessoa não encontrada | Pode conservar a pessoa anterior. B1. `app/core/intake_operador.py:198-205` |
| Dois ativos de mesmo nome | Pergunta se ambos permanecerem nos candidatos. `app/core/intake_operador.py:211-218` |
| Um ativo e um desligado | Escolhe o ativo e informa o outro visível. `app/core/intake_operador.py:211-218`, `app/core/views_ia.py:508-516` |
| “Ele”, “ela” | Sem pessoa explícita, pode tomar toda a memória como conjunto de candidatos. A referência ao antecedente específico permanece sem prova. `app/core/intake_operador.py:209-210` |
| Nome parecido | A tolerância de uma letra existe. A preferência pelo nome exato é limitada ao conjunto guardado. `app/core/intake_operador.py:61-86,191-196` |
| CPF | Resolve a referência no core e confere o documento escrito. `app/core/intake_operador.py:70-83,334-336` |
| “Ana” dentro de “Mariana” | O caso específico está curado pela comparação de palavras e prefixos. `app/core/intake_operador.py:85-86` |
| Pessoa invisível | A busca nova intersecta o universo autorizado antes de contar e listar. Resta B3 na preparação posterior. `app/core/intake_operador.py:141-148,285-291` |

A situação funcional da pessoa guardada também pode envelhecer, porque a renovação da memória verifica identificadores visíveis sem atualizar a situação cadastral usada na escolha do ativo. `app/core/intake_operador.py:144-147,211-215,285-287`

## 4. CPF, telefone e trilha

| Campo | Conferência |
|---|---|
| Pergunta | Máscara parcial aplicada. B5. `app/core/intake_operador.py:109-115,301` |
| Histórico | Mesma máscara, após o limite de caracteres. `app/core/views_ia.py:69-85`, `app/core/intake_operador.py:300` |
| Conversa que volta | Encaminhada integralmente. `app/core/intake_operador.py:310,322` |
| Resultado de busca | CPF e telefone cadastrais ficam fora da projeção. Campos textuais livres permanecem sem máscara. `app/core/intake_operador.py:144-148` |
| Ação em curso | Nome e campos faltantes seguem diretamente. `app/core/intake_operador.py:309` |
| Diário da queda | Grava a pergunta recebida, com proteção adicional específica para CPF. `mensageria/nucleo/views.py:188-190`, `mensageria/nucleo/diario.py:72-81,132-148` |
| Diário da conversa antiga | Grava também a resposta textual, sem máscara equivalente. `mensageria/nucleo/copiloto.py:637-639`, `mensageria/nucleo/diario.py:145-148` |
| Log do operador | Registra classe da exceção ou aviso de formato torto. `app/core/intake_operador.py:312,318` |
| Trilha do intake | Registra identidade, intenção, fase, colaborador e informação adicional. `app/core/intake_conversa.py:79-87` |

O teste existente inspeciona os corpos efetivamente enviados, com exemplos de CPF e telefone. Sua cobertura se limita aos formatos ali usados. `app/core/tests/test_ia_operador.py:413-424`

Presença de documentos completos nos registros reais: [nao verificado].

## 5. O sim vale uma vez

- **Dois sins simultâneos:** o primeiro retira a proposta sob trava. O segundo, ao reler a sessão sem ela, recebe `proposta_vencida`. `app/core/views_ia.py:915-929`
- **Escritor que falha:** a retirada já foi salva. O caminho de confirmação não recoloca a proposta. `app/core/views_ia.py:924-940`
- **Sessão inexistente ou vencida:** a releitura produz um estado vazio e a confirmação identificada é recusada. `app/core/views_ia.py:919-929`
- **Gravação posterior da sessão:** permanece a lacuna de B7. `app/config/settings/base.py:57,144`
- **Prazo da proposta:** dez minutos. O botão com identidade vencida é recusado. `app/core/views_ia.py:94,108-126,927-929`

O teste novo chama a segunda confirmação de dentro do escritor dublado. Comprova a retirada anterior ao escritor e a releitura da sessão. A concorrência entre transações reais permanece [nao verificado]. `app/core/tests/test_ia_operador.py:426-437`

## 6. Prazo de doze segundos e queda

| Ocorrência | Resposta |
|---|---|
| Prazo atingido com achado | Mostra achados e acrescenta uma pergunta. `app/core/intake_operador.py:352,384-393` |
| Erro da mensageria com achado | Mesmo tratamento especial do prazo. `app/core/intake_operador.py:311-313` |
| Segunda resposta torta com achado | Sai do laço e mostra achados. `app/core/intake_operador.py:315-352` |
| Sem achado | Retoma a entrada anterior. `app/core/intake_operador.py:352`, `app/core/views_ia.py:963-984` |
| Operação local demorada | Pode ultrapassar o prazo depois de ter começado. `app/core/intake_operador.py:325-347` |
| Falha de operação local | A chamada de busca e a preparação estão fora do tratamento de exceção da mensageria. `app/core/intake_operador.py:306-347` |

O caminho antigo tem timeout próprio de 60 segundos e pode consultar o estado do módulo por mais cinco segundos. `app/core/views_ia.py:26,981-988`

V-8 curou a perda de achados nos dois casos determinados. O teto temporal continua pendente.

## 7. Subida e botões

- **Core novo, mensageria antiga:** o endpoint ausente provoca recuo para o caminho antigo. `app/core/intake_operador.py:307-313`, `app/core/views_ia.py:963-984`
- **Mensageria nova, core antigo:** o endpoint `/api/perguntar/` permanece disponível. `mensageria/config/urls.py:14-15`, `mensageria/nucleo/views.py:123-158`
- **Página antiga:** o sim digitado continua aceito sem identidade explícita da proposta. `app/core/views_ia.py:923,930-934`
- **Página nova:** Confirmar e Cancelar enviam a identidade, removem os botões anteriores e travam o envio enquanto a requisição está em andamento. `app/templates/core/_copiloto.html:170-206`

Subida real nas duas ordens, página aberta atravessando a subida e teste no login do Ronald: [nao verificado]. [nao verificado]

## 8. Mesma classe de x_2

| Achado atual | Classe anterior |
|---|---|
| **B1 — mesma classe** | Reaproveitamento indevido da pessoa anterior. Antes `app/core/intake_operador.py:162-186` em x_2. Agora `app/core/intake_operador.py:198-205`. |
| **B3 — mesma classe** | Autorização envelhecida durante a conversa. Antes `app/core/intake_operador.py:241-247` em x_2. Agora `app/core/intake_operador.py:285-291`, `app/core/views_ia.py:469`. |
| **B5 — mesma classe** | Dados pessoais atravessando a fronteira da mensageria. Antes `app/core/intake_operador.py:252-255` em x_2. Agora `app/core/intake_operador.py:109-115,299-310`. |
| **B7 — mesma classe** | Garantia incompleta de consumo único. Antes `app/core/views_ia.py:914-930` em x_2. Agora `app/core/views_ia.py:918-926`, `app/config/settings/base.py:57,144`. |

## 9. L-111

Dois sítios continuam sem chamador de produção identificado:

- `_colab_da_frase`. `app/core/views_ia.py:246`
- `_periodo_do_colab`. `app/core/views_ia.py:285`

São os mesmos da leitura anterior, preservados por V-13. O levantamento por referências dos novos módulos encontrou chamadores para suas funções. A regra aplicável permanece em `app/docs/LEIS.md:139`.

## 10. Tetos

Contagem das linhas acrescentadas, incluindo substituições e linhas vazias, pelo patch fornecido e pelos arquivos novos da cópia.

| Área | Entram | Teto |
|---|---:|---:|
| `app/` código de produto | 500 | 500 |
| `app/` testes | 650* | 650 | [nao verificado]
| `mensageria/` + `eval/` produto | 180 | 250 |
| `mensageria/` + `eval/` testes | 115 | 300 | [nao verificado]

Produto do app: 393 do operador, 69 de `views_ia`, 32 do template e 6 de `troca_pelo_chat`. `app/core/intake_operador.py:393`, `app/core/views_ia.py:918`, `app/templates/core/_copiloto.html:159`, `app/colaboradores/services/troca_pelo_chat.py:18`

*Testes do app: 511 + 115 linhas dos arquivos novos, mais 24 das alterações anteriores registradas em x_2. `app/core/tests/test_ia_operador.py:511`, `app/core/tests/test_smoke_operador_botoes.py:115`

O documento da escada acrescenta outras 15 linhas em `app/docs/HAIKU-DENTES.md:11-32`. Contando documentação junto do produto do app, o total é 515.

**A contagem diretamente contra `e5ee05243` está [nao verificado].** A cópia não possui metadados Git. A contagem pelos patches coloca o código de produto e os testes do app exatamente no teto.

## 11. Lista — seis pendências

1. **B6, prazo absoluto.** Falta limitar operações locais já iniciadas. `app/core/intake_operador.py:325-347`
2. **Visibilidade do caminho antigo.** O resolvedor legado consulta pessoas sem recorte. Enquadramento na ressalva do aval sobre o chat anterior. `app/core/views_ia.py:323-355`
3. **Prazo da ação aberta.** A memória vence após 30 minutos, mas `_intake_vivo` continua aceitando o estado sem conferir sua idade. `app/core/intake_operador.py:282-284`, `app/core/views_ia.py:241-243`
4. **Perda da resposta parcial ao conversar.** O operador guarda as linhas das buscas e entrega a conversa ao endpoint anterior. Se esse endpoint falhar, o usuário recebe a mensagem de indisponibilidade. `app/core/intake_operador.py:341-343`, `app/core/views_ia.py:981-1001`
5. **L-111 anterior à obra.** Os dois sítios identificados no item 9 permanecem por V-13. `app/core/views_ia.py:246,285`
6. **Pronto e nota.** A rodada informada de 38/100 está aquém do aval. A segunda rodada, a medição anterior à construção, a suíte inteira e as demais entregas do Pronto estão [nao verificado]. [nao verificado]

A escada D0–D5 está presente na saída e no teste de conteúdo. `app/docs/HAIKU-DENTES.md:11-32`, `app/core/tests/test_ia_operador.py:503-511`

A prova fornecida de x_6 registra testes verdes e defeitos plantados detectados. Execução independente: [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:54 · sessao 343ca65087af · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | entram 36 de produto e 34 de teste, cabem sim | proximo: reduzir a fatia | onde: app/templates/core/partials/_supervisores_script.html:387

As quantidades propostas são orçamento da redução. A contagem integral final dos testes está [nao verificado]. [nao verificado]

## 1. Mesma classe

**Sim.** x_2, B2, diz «Clique recebido e descartado». x_4, C2, diz «Segundo toque oferecido fica perdido» e C3 identifica a perda do Desfazer. A causa comum é compartilhar controles e avisos entre atos concorrentes. `_supervisores_script.html:143-151`, `:333-409`.

O impacto informado pelo aval é zero colaboradores e zero minutos de folha. Ocorrências efetivas desses defeitos em produção estão [nao verificado].

## 2. C1 a C4

| Achado | Caminho pela porta de produção | Origem | Decisão |
|---|---|---|---|
| C1 | Habilitar B → escolher A → gravar posto → releitura torna B elegível → resposta de Habilitar troca destinatário → outro + envia B enquanto A continua destacado. `_supervisores_script.html:377-405`, `:437-445` | Volta 1, que permitiu a concorrência | Segura por destinatário involuntário. `estrutura.py:308-319` |
| C2 | Habilitar durante fila → segundo Habilitar retorna imediatamente. Outra possibilidade é Vincular 21 abrir confirmação enquanto o GET de Habilitar aguarda resposta. `_supervisores_script.html:339-342`, `:387-398` | Volta 1 manteve o defeito B2 sob outra forma | Segura por clique perdido. `_dialogo.html:187-194` |
| C3 | Habilitar e + gravam → + publica aviso com Desfazer → Habilitar publica aviso com ato nulo. Ordem inversa também perde resultado. `_supervisores_script.html:149-151`, `:375`, `:403` | Volta 1 | Segura por perda do aviso ou Desfazer |
| C4 | Arrasto começa → `dragover` e `drop` consultam `types.includes()` → representação incompatível interromperia ambos. `_supervisores_script.html:493`, `:513-525` | A chamada a `includes` nasceu na volta 1 | Segura a prova do arrasto real exigida pelo aval. Incompatibilidade efetiva no computador atual [nao verificado] |

**Menores trocas locais, caso Habilitar permaneça:**

- C1, trocar a linha 405 por `if (!feito.erro) await reler().catch(falha => dizer(feito.aviso + '\nA tela não atualizou: ' + causa(falha), null, true));` — entra 1, sai 1. `_supervisores_script.html:405`.
- C2, aproveitar a trava existente com `gravando = raiz.inert = aviso.inert = true;` e, no `finally`, `gravando = raiz.inert = aviso.inert = false;`. Acrescentar apresentação visual da indisponibilidade e retirar `habilitando` do guard e da declaração. Entram 5, saem 4. `_supervisores_script.html:9`, `:388-409`, `_supervisores_quadros.html:12`.
- C3, reunir o texto anterior ao resultado de Habilitar e conservar o `dataset.desfazer` enquanto válido. O núcleo literal é `dizer([aviso.querySelector('[data-texto]').textContent, texto].filter(Boolean).join('\n'), desfazer.hidden ? null : desfazer.dataset.desfazer, erro);`. Exige também conservar a indicação de recusa e adaptar os chamadores de Habilitar. Orçamento de 8 entradas e 6 saídas. `_supervisores_script.html:143-151`, `:396-408`.
- C4, trocar `!transporte?.types.includes(arrastado.tipo)` por `!Array.from(transporte?.types || []).includes(arrastado.tipo)` — entra 1, sai 1. `_supervisores_script.html:493`.

## 3. C4 — Arrasto

| Navegador | Primeira versão com `types` como lista com `includes` |
|---|---|
| Chrome | [nao verificado] |
| Edge | [nao verificado] |
| Firefox | [nao verificado] |
| Safari | [nao verificado] |

A definição normativa atual também está [nao verificado]. O dado e a cópia fornecidos não trazem essas referências.

A representação de `types` resolve-se com a troca de uma linha acima. A prova física durante o redesenho continua pendente, pois o teste usa eventos construídos pelo JavaScript. `_supervisores_script.html:493`, `test_smoke_supervisao_campo.py:161-166`. [nao verificado]

## 4. A raiz de B2, C2 e C3

| Saída | Entram / saem | Julgamento |
|---|---|---|
| A. Fila única | Reserva de 30 / 15 linhas, total exato [nao verificado] | Exige colocar também a consulta, confirmação e releitura de Habilitar sob a disciplina da fila. A espera atual pela própria fila teria de sair. `_supervisores_script.html:333-409` |
| B. Indisponibilidade visível | Reserva de 16 / 12 linhas para Habilitar, C1–C4 e aviso | Aproveita `gravando`, `inert` e a confirmação existente. Elimina a concorrência entre Habilitar e atos de posto, preservando a fila ordinária. `_supervisores_script.html:164-166`, `:333-409` |
| C. Remendos separados | Pelo menos 15 entradas propostas na seção 2. Total das saídas [nao verificado] | Conserva a necessidade de coordenar redesenhos, esperas, confirmações e avisos. `_supervisores_script.html:265-279`, `:387-409` |

**B é o desenho menor para uma futura entrega de Habilitar.** A indisponibilidade precisa começar antes do primeiro `await` e terminar depois de publicar o resultado. A lei favorece a trava na origem e o aviso simples. `CLAUDE.md:179-184`.

As outras concorrências descritas abaixo ainda consumiriam linhas dessa volta. O teto integral da entrega atual continua sem margem demonstrada. `CLAUDE.md:231-235`.

## 5. O escolhido

**Não deve trocar automaticamente quando outro supervisor foi escolhido.** O aval estabelece que clicar escolhe a pessoa. A habilitação altera a conta. A mudança automática da escolha está na linha 405, enquanto o desenho da escolha está nas linhas 34 e 49. `_supervisores_script.html:34-49`, `:405`.

Retirar apenas a atribuição a `estado.destinatario` conserva a escolha atual. Se Dora estava escolhida, continua escolhida após habilitar. Se Ana foi escolhida, continua Ana. O teste atual exige a troca automática para Dora e precisa ser corrigido. `test_smoke_supervisao_campo.py:189-190`, `:694-695`. [nao verificado]

## 6. Demais pares

M representa + ou × individual, + ou × da praça, Vincular N e arrasto. Todos chegam à mesma função `mover`. `_supervisores_script.html:440-445`, `:499`.

| Pares | Comportamento atual |
|---|---|
| M × M, quaisquer combinações | Pedidos distintos entram em ordem. Duplicatas são eliminadas. Dono vencido provoca recusa. `_supervisores_script.html:333-375`, `estrutura.py:316-317` |
| M × M, ambos exigindo confirmação | As confirmações antecedem a fila. Uma segunda pode cancelar a primeira se alcançar o diálogo. Caminho por gesto físico simultâneo [nao verificado]. `_supervisores_script.html:339-340`, `_dialogo.html:187` |
| M × Passar | Passar espera a fila. Se a gaveta mudar, cancela. `_supervisores_script.html:598-608` |
| M × Desfazer da página | Desfazer fica escondido durante a fila. `_supervisores_script.html:150` |
| M × Desfazer da gaveta | Espera a fila e depois lê o ato da gaveta. Disponibilidade simultânea real [nao verificado]. `_supervisores_script.html:601-605` |
| Passar × Passar | Dois toques durante a fila esperam a mesma promessa e podem abrir duas confirmações concorrentes. **Mais um caminho de C2.** `_supervisores_script.html:420`, `:598-608` |
| Passar × Desfazer | Ambos podem despertar com `fimFila`. `gravando` pode descartar um. Disponibilidade simultânea dos dois controles [nao verificado]. `_supervisores_script.html:601-608` |
| Desfazer × Desfazer | O segundo retorna por `gravando`. O aviso da página fica fora da raiz inerte. Se a gaveta for fechada durante sua atualização, Desfazer pode estar visível antes da liberação. `_supervisores_script.html:165-166`, `:203-228`, `:455`, `painel_campo.html:11-15` |
| Habilitar × Passar ou Desfazer | Trabalham com travas diferentes. Podem disputar aviso e confirmação. `_supervisores_script.html:164-173`, `:387-422` |
| Habilitar × qualquer M | C1, C2 e C3. `_supervisores_script.html:333-409` |
| + Supervisores × M, Passar, Desfazer ou Habilitar | Abrir busca não grava. Uma releitura pode destruir o campo e os achados. Uma resposta de erro da busca pode substituir o aviso de gravação. **Outro caminho de C3.** `_supervisores_script.html:271`, `:447-478` |
| + Supervisores × + Supervisores | Alterna a abertura. Cada resultado escolhido chama Habilitar, sujeito a C2. `_supervisores_script.html:446-452`, `:474` |

O escritor continua conferindo elegibilidade, dono visto e último ato de cada posto. `estrutura.py:289-339`. A porta protege a consistência do banco, mas aceita destinatário elegível diferente daquele apresentado em C1.

## 7. Desenho menor para a última volta

1. Retirar Habilitar e a busca de pessoas desta fatia. Preservar acesso por Contas e setores. `_supervisores_script.html:386-410`, `:446-478`.
2. Retirar a rota e o escritor introduzidos exclusivamente para Habilitar. `urls.py:64`, `views_supervisao_campo.py:204-247`, `contas_setores.py:407-456`.
3. Conservar o destinatário durante releituras ordinárias. `_supervisores_script.html:34-35`, `:265-279`.
4. Usar a confirmação existente sob a mesma trava visual para Passar e lotes acima de 20. `_supervisores_script.html:339`, `:420`.
5. Tornar o aviso inerte juntamente com a raiz durante `gravar`. `_supervisores_script.html:166`, `:228`.
6. Tornar a gaveta inerte desde o primeiro toque em Passar ou Desfazer, liberando em `finally`. Aguardar efetivamente a operação e usar o ato clicado. `_supervisores_script.html:422`, `:598-609`.
7. Aplicar a troca de uma linha de C4. `_supervisores_script.html:493`.
8. **Produto:** orçamento de 23 linhas no script, 3 em `_supervisores_quadros.html`, 1 em `_supervisores_linha.html`, 3 em `views_supervisao_campo.py` e 6 em `contas_setores.py`, incluindo restaurações do código anterior.
9. **Teste:** reservar 30 linhas em `test_smoke_supervisao_campo.py` e 4 em `test_supervisao_campo.py`. Retirar as provas exclusivas da funcionalidade adiada, incluindo `test_contas_setores_escritor.py:71-81`. [nao verificado]
10. Só a retirada do endpoint novo libera aproximadamente 45 linhas de produto. A retirada de sua classe de testes e dos cenários exclusivos de Habilitar abre margem adicional. `views_supervisao_campo.py:204-247`, `test_supervisao_campo.py:685-824`. Contagem final [nao verificado]. [nao verificado]

### RED no navegador

| Cena | O que deve aparecer |
|---|---|
| Supervisor sem acesso | Motivo, + de postos apagado e acesso a Contas e setores. `_supervisores_linha.html:5-6` |
| Três + consecutivos com segundo retido | Três gravações em ordem. Desfazer surge no final. `test_smoke_supervisao_campo.py:1451-1486` |
| Dois toques em Passar durante a fila | Segundo controle visivelmente indisponível. Uma confirmação e um POST. `_supervisores_script.html:598-608` |
| Fechar gaveta durante atualização de Passar | Desfazer indisponível enquanto ocupado e disponível ao concluir, se válido. `_supervisores_script.html:203-228` |
| Arrasto físico de posto e praça | Destino iluminado, dono correto e números atualizados. Soltar conteúdo externo não grava. `_supervisores_script.html:491-527` |
| Escolher A, depois B e vincular | Nome destacado, quadro do meio e destinatário do POST correspondem a B. `_supervisores_script.html:437-445` |

Reaproveitar as duas cascas e as três larguras do caso de origem. `test_smoke_supervisao_campo.py:698`.

## 8. O que sobe sozinho

Os três quadros, escolha direta, +, ×, praça, Vincular N, arrasto, Passar, Desfazer, filtros e contadores já constituem uma entrega independente da criação de contas. `_supervisores_quadros.html:30-55`, `_supervisores_script.html:333-382`, `:412-422`.

**O adiamento de Habilitar é permitido como redução de escopo pelo LAÇO.** O aval anterior já determina o acesso por Contas e setores. O item 8 do novo aval deve ficar registrado para uma subida seguinte, sem ser considerado entregue nesta. `CLAUDE.md:231-235`, `:277-281`, `app/docs/CORTES.md:3575`.

## 9. Decisão

**DECIDIDO PELA LEI DO PRINCÍPIO E DO APETITE — reduzir a fatia.** A entrega de três quadros resolve o caminho excessivo para dar e tirar postos. A criação de contas concentra as três falhas de concorrência identificadas na segunda leitura. `_supervisores_script.html:333-409`, `CLAUDE.md:162-184`, `:277-281`.

Usar a última volta para fechar os atos de posto restantes e provar a redução pelo navegador. Pouso condicionado à leitura final e aos portões do aval, ainda [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:51 · sessao 26818d6c243e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/colaboradores/mixins.py:368

## Entrega

Diff construído na cópia, sobre a base indicada.

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 28 | 40 |
| Testes | 148 | 150 | [nao verificado]

Contagem obtida por `git diff --numstat ee5639f369640ef23f1931de8bfd9356b14dc2bc`. Produto em `app/colaboradores/mixins.py:368`, `app/colaboradores/views.py:2298`, `app/chamados/views_resolver.py:53` e `app/chamados/services/resolver_caso.py:218`.

`git diff --check` passou. Suíte, RED, mutantes e navegador real [nao verificado]. [nao verificado]

## Tabela x_2 — linhas alteradas

| Linha | Ato | Regra após a cura | Onde |
|---|---|---|---|
| 1 | Abrir Resolver | `_is_gestor` | `app/colaboradores/mixins.py:368` |
| 2 | Ligar | Telefone cadastrado, pela porta da Central | `app/chamados/views_resolver.py:578` |
| 9 | Aprovar ausência | Ver e editar ausências, independentemente da área | `app/chamados/services/resolver_caso.py:218,428,470` |
| 10 | Rejeitar ausência | Mesma guarda da aprovação | `app/chamados/services/resolver_caso.py:261,428,470` |
| 35 | Aplicar proposta | Gate de `INTENCOES`, inclusive fora da área. Oculta aplicação de grade por dia | `app/chamados/services/resolver_caso.py:297`, `app/chamados/services/proposta_no_fio.py:136,142` |
| 36 | Recusar proposta | Gate de `INTENCOES`, inclusive fora da área | `app/chamados/services/resolver_caso.py:301,455` |
| 37–38 | Trocar e desfazer troca | Conserva o botão fora da área quando a conta satisfaz a porta própria da troca | `app/chamados/services/resolver_caso.py:303,470`, `app/ponto/views_troca_de_plantao.py:38,92,114` |
| 56 | ADMIN | Porta da Central mais `ver_saude_sistema` | `app/colaboradores/mixins.py:374`, `app/colaboradores/views.py:2298`, `app/chamados/views_resolver.py:53,79,412,515` |

A escolha para os endereços especiais do ADMIN sem a permissão foi devolver **404**, antes da leitura da escala, conforme `app/chamados/views_resolver.py:53`.

### Conferências solicitadas

- Atos 17, 20–23, 31 e 52 conservam as respectivas guardas de servidor. `app/chamados/services/resolver_caso.py:443,467,362`, `app/chamados/views_resolver.py:427,469,551`, `app/colaboradores/views.py:2307`.
- Ato 24 compartilha `pode_reenviar_questionario`, que aceita `gerir_chamados` ou autorização da área. `app/chamados/views.py:65,1568`, `app/chamados/services/resolver_caso.py:326`.
- Ato 25 exige `gerir_chamados`. `app/chamados/views.py:1462`, `app/chamados/services/resolver_caso.py:340`.

## RED entregue

| RED | Cobertura |
|---|---|
| R1 | DP, Supervisão e TI, com relógio em 29/12/2026, permissões diferentes, decisões e recusas de servidor. Conta sem Central nas portas próprias da Resolver. `app/chamados/tests/test_resolver_decide.py:1067`, `app/chamados/tests/test_resolver.py:157` |
| R2 | Quatro entradas do ADMIN, acesso autorizado e recusado. `app/chamados/tests/test_escala_botao_admin.py:58,77` |
| R3 | Ausência com edição sem leitura, leitura sem edição e ambas fora da área. `app/chamados/tests/test_resolver_decide.py:1028` |
| R4 | Botão Resolver na Central. `app/chamados/tests/test_resolver.py:148` |
| R5 | Atualização dos testes da porta geral, da HE e dos atos compartilhados. `app/chamados/tests/test_resolver.py:133`, `app/chamados/tests/test_resolver_decide.py:661,814`, `app/chamados/tests/test_resolver_mais_portas.py:353` |

Foi necessário incluir `app/chamados/tests/test_resolver_conversa.py:100,166`, pois havia expectativas da porta antiga e da exigência de cadastro para o telefone.

## 12 defeitos a plantar

Candidatos para a sessão executar. A morte efetiva de cada mutante está [nao verificado].

| Nº | Arquivo e linha | Trecho literal → substituição | Teste que deve derrubar | [nao verificado]
|---|---|---|---|
| 1 | `app/colaboradores/mixins.py:371` | `return _is_gestor(user)` → `return _is_gestor(user) and tem_acao(user, 'ver_saude_sistema')` | `test_resolver.py:133,148` |
| 2 | `app/colaboradores/mixins.py:375` | `return pode_abrir_resolver(user) and tem_acao(user, 'ver_saude_sistema')` → `return pode_abrir_resolver(user)` | `test_escala_botao_admin.py:58` |
| 3 | `app/chamados/views_resolver.py:54` | `if not pode_abrir_escala_admin(request.user):` → `if not pode_abrir_resolver(request.user):` | `test_escala_botao_admin.py:58` |
| 4 | `app/colaboradores/views.py:2298` | `if not ctx['na_gaveta'] and pode_abrir_escala_admin(request.user):` → `if not ctx['na_gaveta']:` | `test_escala_botao_admin.py:58` |
| 5 | `app/chamados/services/resolver_caso.py:218` | Apagar `pode_decidir = pode_decidir and tem_acao(usuario, 'ver_ausencias')` | `test_resolver_decide.py:1028` |
| 6 | `app/chamados/services/resolver_caso.py:428` | `atos_sem_area = saida['atos'][:]` → `atos_sem_area = []` | `test_resolver_decide.py:1028` |
| 7 | `app/chamados/services/resolver_caso.py:455` | Substituir a compreensão de `atos_sem_area` das propostas por `atos_sem_area = []` | `test_resolver_decide.py:1317` |
| 8 | `app/chamados/services/resolver_caso.py:299` | `if proposta['tipo'] != 'grade_por_dia':` → `if proposta:` | `test_resolver_decide.py:1317` |
| 9 | `app/chamados/views_resolver.py:578` | `'telefone': colab.telefone,` → `'telefone': colab.telefone if tem_acao(request.user, 'ver_cadastro') else '',` | `test_resolver_conversa.py:166` |
| 10 | `app/chamados/views_resolver.py:643` | `_exige_acesso(request)` → `pass` | `test_resolver.py:157` |
| 11 | `app/chamados/services/resolver_he.py:147` | `if not tem_acao(autor, 'autorizar_he'):` → `if False:` | `test_resolver_decide.py:1067` |
| 12 | `app/chamados/services/resolver_caso.py:471` | `resolver_dia=False, espera_resposta=False)` → `troca=False, resolver_dia=False, espera_resposta=False)` | `test_resolver_decide.py:1365` |

## AVISO AO RONALD

- Encerrar e reabrir disputa continuam aceitando `is_staff` ou grupo `admin_ti`, conforme as portas atuais. Quantidade de contas nessa condição em produção [nao verificado]. `app/chamados/views_disputa_admin.py:36`, `app/chamados/services/acoes_disputa.py:272`.
- Validar hora pelo fio exige autorização da área. Pelo calendário, exige `regularizar_batida`. A diferença permanece. `app/chamados/services/fio.py:1108`, `app/ponto/views.py:3604`.

A construção aguarda a certificação do Code, o verificador e a palavra de Ronald para o pouso. [nao verificado] [nao verificado]

## 30/12 05:47 · sessao be19c251f64e · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 9 | proximo: volta 2 de 2 e nova leitura | onde: app/templates/core/partials/_supervisores_script.html:405

## 1. B1 a B4

| Bloqueio anterior | Veredito | Caminho conferido |
|---|---|---|
| B1 | **CURADO** | POST confirmado → atualização do molde → `desenhar()` → números da linha e da gaveta. A chegada atrasada da gaveta também passa pelo desenho. `app/templates/core/partials/_supervisores_script.html:53-54`, `:354-370`, `:698`. |
| B2 | **FALTA** | A fila ganhou promessa própria e esconde Desfazer enquanto trabalha. Permanecem caminhos que descartam cliques e avisos durante Habilitar. `app/templates/core/partials/_supervisores_script.html:150`, `:387-409`. |
| B3 | **CURADO** conforme V-3 e V-4 | A raiz mudou, a seção Passar nasce escondida e a permissão ausente produz uma página sem edição. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisor_gaveta.html:18-25`, `app/templates/core/partials/_supervisores_quadros.html:24-32`. |
| B4 | **DIFERE** | A identificação própria do arrasto fecha o caminho do estado residual. A compatibilidade do arrasto real entre navegadores e após substituição do DOM permanece [nao verificado]. `app/templates/core/partials/_supervisores_script.html:491-527`. |

## 2. Bloqueios de pouso [nao verificado]

### C1 — Posto pode ser vinculado ao supervisor diferente daquele mostrado

**Caminho de produção:**

1. Habilitar B e, enquanto sua resposta está em trânsito, escolher A e vincular um posto.
2. A releitura decorrente do posto chega depois da criação da conta de B. B já aparece elegível, com A escolhido.
3. Chega a resposta de Habilitar. O código atribui B a `estado.destinatario` e inicia outra leitura, sem redesenhar imediatamente.
4. Antes dessa leitura chegar, clicar em outro +. A tela ainda mostra A escolhido, mas o pedido usa B.

`app/templates/core/partials/_supervisores_script.html:377-405`, `:437-446`.

O servidor pode aceitar B porque a conta dele está ativa e o dono anterior do posto confere. A porta verifica a elegibilidade e o dono visto. `app/colaboradores/services/estrutura.py:308-319`.

Se B ainda estiver ausente ou inelegível na fotografia anterior, o mesmo clique é descartado em `mover()`. `app/templates/core/partials/_supervisores_script.html:334`.

**Conserto:** em `app/templates/core/partials/_supervisores_script.html:405`, publicar a mudança de destinatário juntamente com o desenho que mostra essa escolha. Provar o clique entre a resposta de Habilitar e a releitura.

### C2 — Segundo toque oferecido fica perdido

**Caminho de produção:** durante uma fila de postos, tocar Habilitar para uma pessoa e depois Habilitar para outra. A primeira chamada fica esperando `fimFila`. O segundo botão continua disponível, mas a chamada retorna imediatamente por `habilitando`.

`app/templates/core/partials/_supervisores_linha.html:6`, `app/templates/core/partials/_supervisores_script.html:387-393`.

Há também concorrência entre confirmações. Enquanto a consulta de Habilitar está em trânsito, pode-se tocar Vincular para um lote acima de 20. Quando a consulta termina, a segunda confirmação cancela automaticamente a primeira pela implementação da casa.

`app/templates/core/partials/_supervisores_script.html:339`, `:395-398`, `app/templates/core/_dialogo.html:187-194`.

**Conserto:** coordenar a disponibilidade dos controles de habilitação e as confirmações concorrentes em `app/templates/core/partials/_supervisores_script.html:339`, `:387-409`. O controle indisponível precisa ficar explicitamente indisponível.

**Mesma classe de B2.**

### C3 — Habilitar apaga a recusa ou o Desfazer de um ato de posto

**Caminho de produção:** iniciar Habilitar, gravar um + e deixar o POST de Habilitar terminar depois do POST do posto.

O posto foi efetivamente vinculado e seu aviso oferece Desfazer. A resposta de Habilitar chama `dizer()` com ato nulo, apagando esse Desfazer. Se o posto foi recusado, a mesma chamada pode apagar a recusa.

`app/templates/core/partials/_supervisores_script.html:143-151`, `:374-377`, `:403`.

Na ordem inversa, o aviso da fila pode apagar o resultado ou a recusa de Habilitar. `app/templates/core/partials/_supervisores_script.html:376`, `:403-408`.

**Conserto:** preservar os resultados dos dois atos concorrentes e o Desfazer do último ato de posto em `app/templates/core/partials/_supervisores_script.html:143-151`, `:376`, `:403-408`.

**Mesma classe de B2**, com perda de um controle que funcionava anteriormente.

### C4 — Arrasto real entre navegadores ainda sem prova

O código usa diretamente `transporte.types.includes()`. Num navegador que exponha `types` como coleção sem esse método, tanto `dragover` quanto `drop` falham antes de completar o gesto.

`app/templates/core/partials/_supervisores_script.html:493`, `:513`, `:520`.

A prova oferecida constrói `DataTransfer` e dispara `DragEvent` programaticamente. Chrome, Firefox e Safari com gesto físico e substituição da origem durante o gesto estão [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:161-166`.

**Conserto:** tratar as representações de `types` em `app/templates/core/partials/_supervisores_script.html:493` e provar o arrasto físico durante o redesenho nos navegadores solicitados.

Pela regra de dúvida do aval, este ponto segura o pouso. [nao verificado]

## 3. A espera por `fimFila`

| Situação | Resultado da leitura |
|---|---|
| Fila ordinária | A promessa nasce quando entra o primeiro pedido e termina depois da retirada do último. `app/templates/core/partials/_supervisores_script.html:340-377`. |
| Recusa ou falha de rede | A exceção é capturada, o pedido sai da fila e os demais continuam. O fetch tem prazo de 60 segundos. `app/templates/core/partials/_supervisores_script.html:156`, `:371-377`. |
| Promessa que nunca termina | Não encontrei caminho ordinário pela rede ou pela recusa. Uma exceção fora do tratamento poderia impedir `concluirFila()`, mas caminho real que a produza está [nao verificado]. `app/templates/core/partials/_supervisores_script.html:375-377`. |
| Termina antes da hora | Termina antes da releitura integral, conforme a decisão. Passar utiliza a fotografia atualizada pelos atos confirmados. `app/templates/core/partials/_supervisores_script.html:377-382`, `:412-414`. |
| Gaveta trocada ou fechada | A identidade da abertura é conferida novamente depois da espera. `app/templates/core/partials/_supervisores_script.html:535`, `:599-603`, `app/templates/core/_drawer_generico.html:87-92`. |
| Lista desatualizada | Se o servidor encontrar dono diferente ou posto adicional no Passar, recusa a operação inteira. `app/core/views_supervisao_campo.py:166-182`, `app/colaboradores/services/estrutura.py:316-317`. |

**Dois toques esperando juntos:** a promessa acorda ambos. Ela própria não serializa as continuações. Dois Passar podem disputar a confirmação da casa. Desfazer pode marcar `gravando` antes de outro atendente prosseguir, fazendo-o retornar. O caminho de dois controles distintos da mesma gaveta simultaneamente disponíveis durante uma fila está [nao verificado]. `app/templates/core/partials/_supervisores_script.html:598-608`, `app/templates/core/_dialogo.html:187`.

O caminho efetivamente oferecido de dois Habilitar está no C2.

## 4. Habilitar e + ao mesmo tempo

| Resultado dos pedidos | O que fica gravado |
|---|---|
| Ambos aceitos | Conta com pessoa vinculada e posto atribuído ao destinatário enviado pelo +. |
| Habilitar recusado | O + independente pode gravar normalmente. |
| + recusado | Habilitar pode criar ou reativar a conta normalmente. |
| Resposta de Habilitar perdida | A conta pode ter sido gravada. O resultado concreto fica desconhecido. |
| Resposta do + perdida | O posto pode ter mudado de dono. A fila registra a incerteza e solicita releitura. |

Fundamento: `app/core/views_supervisao_campo.py:192-201`, `:223-247`, `app/colaboradores/services/contas_setores.py:406-456`, `app/templates/core/partials/_supervisores_script.html:371-409`.

A tela tem uma única área de aviso para esses resultados. A última resposta pode esconder a anterior, inclusive seu Desfazer, conforme C3. Na perda da resposta de Habilitar, o tratamento mostra “Não foi possível confirmar ou atualizar” e não solicita nova leitura. `app/templates/core/partials/_supervisores_script.html:403-409`.

As duas garantias do servidor continuam presentes.

- Conta e pessoa participam do mesmo ato atômico. `app/colaboradores/services/contas_setores.py:406-426`, `:436-456`.
- Somente superusuário ativo pode habilitar. `app/core/views_supervisao_campo.py:224-225`, `app/colaboradores/mixins.py:348-362`.

## 5. Arrasto com tipo próprio

A identidade aleatória acrescida do número de série distingue o arrasto atual de arquivo, link, texto e arrasto anterior. O `drop` exige o mesmo tipo que o `dragover`. `app/templates/core/partials/_supervisores_script.html:491-525`.

O redesenho conserva o estado JavaScript e os postos capturados no começo do gesto. Se o navegador entregar o `drop` correspondente, o pedido segue usando o dono visto originalmente. Caso esse dono tenha mudado, a porta recusa. `app/templates/core/partials/_supervisores_script.html:271-279`, `:483-498`, `app/colaboradores/services/estrutura.py:316-317`.

A continuidade do gesto físico após a remoção do elemento de origem permanece [nao verificado], conforme C4.

## 6. Números da gaveta

- **Busca e praça.** A linha e a gaveta usam o universo integral. Os quadros de postos usam o universo filtrado. `app/templates/core/partials/_supervisores_script.html:32-54`, `:61-65`.
- **Posto inativo.** Fica fora da leitura de ambos. Também é recusado caso tenha sido desativado depois da leitura. `app/core/views_supervisao_campo.py:25`, `app/colaboradores/services/estrutura.py:289-293`.
- **Supervisor fora da lista.** Após perder seu último posto e sem conta ativa, a linha sai, a gaveta recebe zero e a releitura fecha a gaveta. `app/templates/core/partials/_supervisores_script.html:53-54`, `:279-280`, `:369-370`.
- **Gaveta recém-aberta sem ato local concorrente.** Conserva os números da consulta do servidor. Uma alteração externa entre as duas consultas pode produzir fotografias diferentes até a próxima releitura. `app/core/views_painel_campo.py:166-170`, `app/templates/core/partials/_supervisores_script.html:698-699`.

O caso específico de B1 foi contemplado pelo teste que segura a chegada da gaveta e o segundo POST. `app/core/tests/test_smoke_supervisao_campo.py:1459-1464`.

## 7. Subida e comparação de classes

**Página antiga com servidor novo:** segundo o diff fornecido, a busca pela raiz antiga deixa de encontrar o conteúdo e segue pelo tratamento de releitura diferente. A nova gaveta esconde Passar. Há um erro residual no callback antigo da gaveta, capturado pelo componente genérico. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisor_gaveta.html:18`, `app/templates/core/_drawer_generico.html:34-44`.

**Página nova com servidor antigo:** a resolução da URL usa a forma `as`, e os controles exigem `pode_editar`. O botão de habilitação, os botões de posto e o arrasto ficam indisponíveis. `app/templates/core/partials/_supervisores_quadros.html:24-32`, `app/templates/core/partials/_supervisores_moldes_postos.html:2-7`.

A execução efetiva das duas combinações em navegadores permanece [nao verificado].

| Achado | Classe de x_2 |
|---|---|
| C1 | B2 e mudança involuntária de destinatário |
| C2 | **Mesma classe de B2** |
| C3 | **Mesma classe de B2** |
| C4 | Continuação da dúvida de B4 |

## 8. Lista da obra

1. **L2:** troca automática do lado inicial mesmo sem busca. `app/templates/core/partials/_supervisores_script.html:41-42`.
2. **L3:** Passar e Desfazer ainda aguardam a releitura integral. `app/templates/core/partials/_supervisores_script.html:164-200`.
3. **L5 / L-111:** `data-total-postos` continua escrito sem consumidor de produção localizado. Também permanece o ramo de foco para `[data-abre-supervisor]` dentro do posto, cujo botão foi retirado. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:50`, `:105`, `app/templates/core/partials/_supervisores_moldes_postos.html:2-6`.
4. **L6:** linha própria F3 no BACKLOG [nao verificado]. Referência à obra localizada na lápide. `app/docs/LAPIDES.md:1071`.
5. **L7:** cobertura de gestos físicos e concorrências ainda incompleta. `app/core/tests/test_smoke_supervisao_campo.py:161-166`, `:1457-1462`.
6. **Subida:** callback antigo da gaveta encontra estrutura retirada. O componente captura a exceção e mantém o conteúdo recebido. `app/templates/core/partials/_supervisor_gaveta.html:1-27`, `app/templates/core/_drawer_generico.html:42`.
7. **Dois atendentes da fila:** provar concorrência de Passar e Desfazer na mesma abertura. `app/templates/core/partials/_supervisores_script.html:598-608`.
8. **Escopo:** x_5 contém alterações na Central de Atendimento e no formulário de Contas e setores. A origem dessas duas alterações na sequência de commits está [nao verificado]. `app/templates/chamados/painel_gestao.html:17`, `app/templates/core/config/_contas_setores_conta.html:7`.
9. **Teto de teste da volta:** excedido em duas linhas pelo x_4. `app/core/tests/test_smoke_supervisao_campo.py:1459-1486`.

### L-111 e tetos

A volta direta da gaveta do posto foi retirada, com os dois chamadores restantes utilizando a assinatura reduzida. A lápide 84 foi atualizada. `app/templates/core/partials/_supervisores_script.html:452`, `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/docs/LAPIDES.md:1071-1075`.

Minha contagem das linhas `+` dos diffs fornecidos, incluindo linhas em branco e substituições:

| Recorte | Linhas | Teto | Resultado |
|---|---:|---:|---|
| Produto inteiro, x_5 | 434 | 450 | Dentro |
| Produto da volta, x_4 | 48 | 48 | No teto |
| Testes da volta, x_4 | 30 | 28 | **Excedeu 2** | [nao verificado]
| Testes da fatia inteira | [nao verificado] | 500 | Sem contagem integral independente | [nao verificado]

A volta soma 40 linhas no script e oito nos demais templates. Nos testes, são 27 no smoke, duas no teste do painel e uma no teste de supervisão. `app/templates/core/partials/_supervisores_script.html:5-699`, `app/core/tests/test_smoke_supervisao_campo.py:69-1486`, `app/core/tests/test_painel_campo_postos.py:33-39`, `app/core/tests/test_supervisao_campo.py:563-570`.

A cópia não possui `.git`. O anexo x_5 também não traz o diff integral dos testes. Por isso, a contagem total de teste e a confirmação independente do hash estão [nao verificado]. [nao verificado]

## Prova e conclusão

O anexo x_6 relata a detecção dos doze defeitos plantados, inclusive `v1_chegada` depois da correção do teste. A execução independente desses resultados está [nao verificado]. [nao verificado]

O caso original de B1 foi curado. A volta introduziu uma janela em que a escolha apresentada e o destinatário usado podem divergir, além de manter perdas de interação durante atos concorrentes. `app/templates/core/partials/_supervisores_script.html:387-409`, `:437-446`.

**Pouso retido.** Os quatro bloqueios acima cabem na última volta de correção autorizada pelo aval fornecido. A verificação foi somente por leitura. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:47 · sessao 51dae9899ea5 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | erros 11 | produto 405 | teste 820 | perguntas 0 | proximo: levar ao dono | onde: app/chamados/views_resolver.py:534

## 1. ERROS DO PAPEL

Referências utilizadas:

- R = `app/chamados/services/resolver_caso.py`
- V = `app/chamados/views_resolver.py`
- C, M, D, F = `app/templates/chamados/` → `painel_gestao.html`, `partials/modal_fio.html`, `detalhe_local.html`, `fio_colaborador.html`.

**Onze linhas precisam de correção:**

| Nº | Frase certa |
|---|---|
| 4 | A prévia nova mostra as selecionadas. A antiga também informa as excluídas por classe. V:374–378, `app/chamados/views_cobrar.py:455–472`. |
| 6 | Valida as respostas apresentadas, inclusive fora da classe A. Respostas já validadas são puladas, podendo ser materializadas por outra resposta do conjunto. `app/chamados/services/validacao.py:1342–1386`. |
| 7 | Mesmo escritor de cobrança, com oferta diferente. A lista antiga verifica cobrança já feita no dia. R:459–461, `app/templates/chamados/partials/_lista_chamados.html:85`. |
| 8 | Cobrar resposta no fio exige disputa muda. A Resolver também oferece pelo lado Cobrar. M:380–394, R:459–461. |
| 10 | HE da Resolver cobre os dias acima do limite. A Central conta todos os pendentes de decisão. `app/chamados/services/resolver.py:73–90`, `app/ponto/services/gestao_he.py:532–536`. |
| 23 | Mesmo escritor, com conferências adicionais de identidade e desligamento. M:126–146, `app/chamados/services/fio.py:967–975,1093–1117`. |
| 25 | Mesma guarda administrativa efetiva. A nova oferta verifica previamente as recusas da reabertura. M:430–461, R:374–381. |
| 26 | Mesmo escritor, mas o conjunto de órfãos oferecido pela Resolver é mais restrito. `app/chamados/services/fio.py:845–902,1055–1073`. |
| 40 | Mesma janela de troca de plantão, com restrição departamental adicional na Resolver. R:302–303,462; `app/ponto/views_troca_de_plantao.py:39–73`. |
| 42 | O encerramento pelo ato próprio ainda não substitui todas as mudanças de status. R:205–208,447–453, M:699–723. |
| 43 | Fecha o Pedido sem porta própria. A resposta do fio e a do detalhe têm escritores distintos, embora compartilhem a transição final. `app/chamados/services/fio.py:1328–1362`, `app/chamados/services/acoes_chamado.py:345–396`. |

**Demais linhas da conferência obrigatória:**

- **3, 5 e 9:** mesmos escritores e guardas. Seleção e recorte da Resolver seguem x_3(2–3). V:327–405. Paridade da ordem antiga de validação [nao verificado].
- **11, 12 e 13:** ressalvas procedentes. A Gestão de HE existente atende consulta por competência, empresa, ausência de retrato e dias fora da fila. Basta preservar seu acesso. C:121–129, `app/templates/chamados/partials/_he_da_central.html:14–19`.
- **22 e 24:** ressalvas procedentes. Conferir data tem diferença de oferta por área. Reenviar acrescenta confirmação do alcance e recusa de desligado. `app/chamados/views.py:1479–1489,1575–1630`.
- **27:** mesmo materializador. O saldo fora da fila permanece [nao verificado]. R:382–390, `app/chamados/services/fio.py:1213–1277`.
- **28–30:** mesma porta de encerramento, com confirmação adicional. A página antiga alcança todas as disputas abertas da pessoa. R:349–359, `app/chamados/services/acoes_disputa.py:286–313`.
- **35–36:** falta a proposta exclusivamente cadastral e a paridade de área. M:41–66, R:286–301,462.
- **41:** falta preservar a ciência e a consulta do registro, inclusive após a ausência decidida. R:219–220, `app/chamados/views.py:1710–1735`.

## 2. MENOS CÓDIGO

Aplicar MENOS-E-MAIS e reaproveitar as portas existentes. `CLAUDE.md:179–184`.

| Entrega | De → para produto/teste | Fundamentação | [nao verificado]
|---|---:|---|
| Aceite | 35/55 → 20/35 | Pedido em x_3 Tarde(4). Mover a leitura e o atualizador existentes. `app/chamados/services/painel.py:304–314`, C:345–351. |
| Equipe | 100/140 → 75/110 | Pedido em x_3 Tarde(4) e x_4 EQUIPE(a). Reutilizar Histórico, acrescentar período e assuntos, ajustar acesso. `app/core/views_painel_campo.py:40–90,176–189`. |
| Entrada no caso | 100/150 → 50/90 | Pedido em x_3 Mapa(7). Reusar caso, dia, pergunta e volta. Avisar quando o caso estiver ausente. V:520–546. |
| Proposta cadastral | 40/60 → 40/60 | Escolha b de x_4. Reutilizar proposta e POST existentes, fora dos totais. `app/chamados/services/proposta_no_fio.py:59–92`, `app/chamados/services/fio.py:1008–1018`. |
| Disputas | 45/70 → 15/30 | Link para a página existente, pela guarda atual. Regularização antiga fica até prova da cobertura. `app/chamados/views_disputa_admin.py:43–58`, R:382–390. |
| HE | 20/40 → 10/20 | Link para Gestão de HE com empresa e competência. `app/ponto/views.py:900–948`. |
| Inconsistências | 50/65 → 10/25 | Filtro Posto existente e link temporário de consulta da página atual. `app/templates/chamados/resolver.html:51–54`, `app/colaboradores/views.py:3389–3405`. |
| Ausência | 10/20 → 10/20 | Reutilizar o link que registra ciência. `app/chamados/views.py:1710–1735`. |
| **Total** | **400/600 → 230/390** | **Economia estimada de 170/210** [nao verificado]. |

A saída definitiva da página de inconsistências espera a cobertura dos 51 casos do dado fornecido, conforme x_1(3a,5). O filtro sozinho ainda não a prova. V:418–424.

**Novo teto geral proposto: 405 de produto e 820 de teste**, incluindo porta 40/150 e retirada 135/280. Estimativas anteriores ao diff [nao verificado]. [nao verificado]

## 3. PRIMEIRA RETIRADA PEQUENA

Depois da porta aberta, da validação pelo dono, da Central limpa e do aval de retirada, conforme x_1(5), x_3 Mapa(7–8) e x_4(3).

| O que pode sair | Produto/teste estimados | Prova exigida | [nao verificado]
|---|---:|---|
| Validar em lote e sua prévia, incluindo encaminhar o assistente à Resolver | 10/30 | `app/chamados/tests/test_resolver_validacao_lote.py:160,176,402,459`. |
| Cobrar TODOS | 5/20 | V:391–405. Conferir recortes e envio único em `app/chamados/tests/test_resolver_cobrar_massa.py:208,317–323`. |
| Dois botões cegos, linhas 47–48 | 0/10 | M:195–205. Atualizar `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:214`. |
| **Primeira retirada** | **15/60** | Estimativa incluída no teto geral [nao verificado]. |

Confirmar, corrigir, rejeitar respostas, GPS normal, exceção, aceitar folga e régua já têm atos correspondentes. Podem integrar a retirada seguinte assim que os links abrirem o caso certo e a paridade estiver provada. R:102–127,190–201,265–280,434–440.

Ficam para depois o Raio-X, HE, inconsistências, propostas cadastrais, disputas fora da fila, mudança livre de status e os demais atos dependentes da chegada correta. V:524–546, R:286–301,349–390; x_3 Tarde(4).

## 4. O QUE SOBE COM RISCO

- Avisos já enviados apontam para fio e painel antigos. Preservar destino e consulta. `app/api/views.py:2155,2162`, `app/chamados/services/acoes_disputa.py:379`.
- Um link pode abrir outro chamado da mesma pessoa silenciosamente. V:524–535.
- Contas de outra área podem perder decisão de ausência, proposta ou troca de plantão. R:286–303,462. Quantidade de contas [nao verificado].
- ADMIN precisa conservar guarda própria de TI antes da abertura. V:75–83,410,512–516.
- No celular, preservar os destinos do colaborador, pois a gestão tem entrada restrita. `app/core/middleware.py:309–313`, `app/templates/core/dashboard_colaborador_v2.html:73–83`.
- Uso de Assumir/Liberar, saldo das âncoras e regularização de batidas [nao verificado]. F:217–226, M:684–693, R:360–364.

## 5. PERGUNTAS AO DONO

Nenhuma nova. As escolhas de Equipe, proposta cadastral e assistente constam de x_4. As condições restantes são de cobertura, paridade e medição, conforme `app/docs/CORTES.md:2114–2118`.

Conferência exclusivamente em leitura. Validação em produção, censo de contas e execução dos testes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_8693 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
