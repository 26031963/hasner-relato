# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 07:07** · publicado em **31/12/2026 07:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 07:07 · sessao 90f1ebcaacd5 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: proteger a identidade dos postos entre ativações sem perder cliques legítimos | onde: app/templates/core/partials/_supervisores_script.html:459

## Bloqueios

**B1 — Cura parcial do clique tardio.**
- A sequência anterior fica protegida quando o segundo clique chega com `detail=2`. Durante a lista vazia, nenhum posto é recolhido. Depois da releitura, um clique com `detail=1` ou `0` ainda recolhe a lista nova. `_supervisores_script.html:459–463`.
- Pelo teclado, no caso anterior de gravação bem-sucedida, o botão desaparece e o foco passa ao quadro. A releitura preserva esse foco. `_supervisores_script.html:76,298–325`.
- Há outro caminho com Enter segurado. Outro operador vincula P primeiro e libera Q. A tentativa local recebe recusa por dono divergente. O botão continua focado, a releitura apresenta Q e devolve o foco ao novo Vincular. A repetição do Enter pode então vincular Q. `_supervisores_script.html:363,380–389,307–325,459–463`; `estrutura.py:330`.
- Espaço e leitor de tela também atravessam a guarda caso produzam uma ativação com `detail=0`. Reprodução com teclado real e leitor de tela [nao verificado].
- A possibilidade de gravar posto diferente do pretendido mantém B1 pelo `CLAUDE.md:166–171`.

**B2 — A volta pode perder um clique legítimo.**
- Dois postos em posições distintas, com `detail=1`, entram normalmente na fila. Porém, após o primeiro posto sair, o seguinte pode ocupar a mesma posição. Se o clique legítimo seguinte chegar com `detail=2`, será descartado. `_supervisores_script.html:97,345–355,379,459`.
- Tirar e depois Vincular funciona com contagens independentes. A guarda também descartaria o segundo ato caso chegasse com `detail>1`, independentemente da operação. `_supervisores_script.html:457–463`.
- O descarte é silencioso. Permanecem os números e o aviso do primeiro ato. A pessoa pode perceber o posto que ficou na lista. `_supervisores_script.html:459,385`; confirmação no navegador [nao verificado].
- Bloqueio por regressão introduzida pela volta e pelo requisito explícito de não perder cliques seguidos do aval, item 6. `CLAUDE.md:166–171`.

## Praça e arrasto

- **C-5 preservada.** A releitura só autoriza troca automática quando desaparece a praça selecionada. O recorte também precisa efetivamente mudar. A opção vazia sempre existe. `_supervisores_script.html:39–50,282–287`; `_supervisores_quadros.html:51`.
- A abertura inicial, a escolha manual da pílula e o atalho da barra continuam com suas respectivas mudanças de lado. `_supervisores_script.html:34,456,744–748`.
- **Arrasto curado.** Sem escolhido, o quadro direito recusa o destino visual e o drop. Com escolhido, tirar do quadro dele continua permitido, inclusive quando ele não pode receber. `_supervisores_script.html:340,510–517,532–543`.

## Testes da volta [nao verificado]

- `Posto Sul` restringe melhor a busca e preserva a afirmação sobre Desfazer. `test_smoke_supervisao_campo.py:546–562`.
- O caso novo falha pelo motivo certo sem a guarda. O `detail=2` inicia imediatamente outro POST, incrementando `pedidos`. O teste exige ausência desse pedido e depois exige o vínculo com `detail=1`. `test_smoke_supervisao_campo.py:39,549,559`. [nao verificado]
- A prova exercita contagens sintéticas. A origem dessas contagens em cliques reais e por teclado permanece [nao verificado].
- Férias terminadas ontem passam a ser exercitadas pela linha de Ana. Nenhuma afirmação retirada nessa volta. `test_supervisao_campo.py:51–57,813–829`.
- Censo atualizado na função que ganhou a consulta do dia civil. `test_medida_turno_do_par.py:370,645–647`.

## Proibido do aval

- Segunda gravação de dono ausente no diff fornecido. Escritor existente em `estrutura.py:359`.
- Gaveta do posto preservada. `views_supervisao_campo.py:115`.
- Elegibilidade para receber preservada. `estrutura.py:452–472`.
- Migration, estilo novo, mudanças em ponto, folha, escala ou aplicativo ausentes do diff integral fornecido. Conferência Git [nao verificado].
- Criação de conta ou alteração de posto em produção [nao verificado].

## Pronto do aval

- Caso de origem previsto em três larguras. Arrasto exercitado separadamente. Cobertura integral com teclado real e resultado verde da volta [nao verificado]. `test_smoke_supervisao_campo.py:724–759,795–854`. [nao verificado]
- Endereços antigos e desaparecimento da praça têm prova específica. `test_smoke_supervisao_campo.py:587–662`. Resultado da volta [nao verificado].
- Consultas constantes e consulta de férias em lote exigidas. `test_supervisao_campo.py:456,487–492,831–851`. Resultado da volta [nao verificado].
- Igualdade dos donos antes/depois do pouso e AVISO AO RONALD [nao verificado]. [nao verificado]
- **Teto:** 35 adições de produto e 120 de testes pelo anexo `x_5_obra_inteira.diff`. `git diff --numstat HEAD^ HEAD` falhou porque `HEAD^` está indisponível. Medição Git [nao verificado]. [nao verificado]
- Órfão ou função sem uso introduzidos pela volta: nenhum identificado. `pracaSumiu` é consumida em `_supervisores_script.html:287`. O comentário da guarda descreve uma possibilidade, mas a guarda não verifica a identidade da lista. `_supervisores_script.html:459`.

## Fila

1. Exercitar início e término hoje nas três portas, além da sobreposição de férias e afastamento. `ferias/services.py:53`; `test_supervisao_campo.py:804–851`.
2. Exigir na prova de arrasto sem escolhido também a ausência do realce de destino. Hoje a prova exercita o drop. `test_smoke_supervisao_campo.py:565–585`; `_supervisores_script.html:532–538`.

## 31/12 07:06 · sessao 5fc111a3d8d3 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: estudo da fatia 5 | onde: app/docs/CORTES.md:3901
1. Estudo antes da construção, com censo fechado e casos pela regra, conforme CLAUDE.md:39 e .claude/skills/fila-e-dossie/SKILL.md:32.
2. Perguntas de lei reunidas, com decisão pela lei escrita e números nas lacunas, conforme CLAUDE.md:197.
3. Construção encadeada e vaga exclusiva do motor, conforme app/docs/CORTES.md:3903 e app/docs/CORTES.md:3904.
4. Fatia 5 — tolerância legal de 5/10 confirmada; o teto de 20 do O316 foi expressamente emendado. app/core/regua_cct.py:51, app/docs/BACKLOG.md:1825.
5. Fatia 6 — pausa julgada pelo cadastro e supressão conforme app/docs/LEIS.md:79 e app/docs/LEIS.md:154.
6. Fatia 7 — caso de origem dos 60 minutos noturnos confirmado pela regra e pelo registro anterior. app/docs/LEIS.md:85, app/docs/BACKLOG.md:1136.
7. Proteção do v2, do dinheiro e da versão lateral preservada. app/docs/CORTES.md:3902.
8. Rito de prova, certificação, leitura final, B3 e pouso compatível com CLAUDE.md:175, .claude/skills/suite-e-pistas/SKILL.md:47 e .claude/skills/paradas-e-avais/SKILL.md:21.
9. Tetos, abertura das fatias e aviso final expressamente autorizados no novo aval fornecido. [nao verificado] na cópia.

**Observações**
- Manter o brief na pasta canônica DOSSIE, com contrato de entrada, padrão e matriz de casos. .claude/skills/fila-e-dossie/SKILL.md:32.
- Preservar a precedência do regime CLT na tolerância. O literal do corte de 07/12 está [nao verificado]. app/docs/LEIS.md:84.
- A prova do dinheiro também é exigida depois de cada pouso. app/docs/CORTES.md:3902.
- A fatia 2B guardada continua sendo condição da futura troca de autoridade. app/docs/BACKLOG.md:1785.
- Anexos foram conferidos pelo texto fornecido. Hash da cópia, impacto real e aprovação final das fatias 3 e 4 permanecem [nao verificado].

## 31/12 07:04 · sessao c76ff22fce6e · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · leitura · origem=Code

RESUMO: verde | proximo: seguir como está e registrar B2 remanescente em fila | onde: app/docs/LEIS.md:135

**1. Mesma classe? SIM.**

- Leitura 1, B2: “Incompatibilidade entre template novo e processo Python antigo.” (app/templates/escala/_tipos_resultado.html:106)
- Leitura 2, B2: “Se o segundo GET ainda for atendido pelo processo antigo, a navegação chega ao endereço correto, mas a gaveta continua sem abrir.” (app/templates/escala/tipos_lista.html:106)

O LAÇO dispara por classe, mesmo com arquivo diferente e redução dos bloqueios. (CLAUDE.md:222-227)

**2. Quanto afeta?**

- Quem: operadores autorizados que clicarem no contador durante a coexistência das versões. Quantidade de operadores efetivamente atingidos [nao verificado]. (app/escala/views.py:439)
- Duração: 14 a 49 segundos nos 13 pousos informados pela sessão. Medição independente [nao verificado].
- Dano: necessidade de repetir o clique depois da recarga. Pelo dado fornecido, zero colaboradores com dados alterados, zero minutos de folha, nenhuma competência atingida e nenhum erro 500. (app/docs/CORTES.md:4152; app/templates/escala/tipos_lista.html:106)

**3. SEGURA o pouso? NÃO. É fila.** [nao verificado]

A frase decisiva do PRINCÍPIO é “Satisfeitos os demais portoes, a obra pousa com a lista do que falta.” (CLAUDE.md:174)

O caso remanescente está restrito à transição da publicação, cuja coexistência de versões é expressamente reconhecida pela casa. A L-012 reconhece que o template muda imediatamente. A L-107 determina merge e recarga no mesmo ato. (app/docs/LEIS.md:70,135)

O próprio deploy verifica a substituição dos trabalhadores antigos e prova as rotas depois da recarga. Nenhuma exigência de compatibilidade integral durante esses segundos foi encontrada nas regras consultadas. (bin/deploy.sh:330-351,386-407)

**4. DECIDIDO PELA LEI L-107: seguir como está | contestável.**

Com 121/130 linhas de produto, 200/200 de testes e a volta consumida, nenhuma cura integral dentro das condições restantes foi demonstrada [nao verificado]. A view antiga sequer oferece o novo contrato da gaveta e do PDF. (app/escala/views.py:475-488)

Registrar B2 como saldo, com a janela medida e o efeito observado. Sem novo construtor. Pouso condicionado aos demais portões vigentes. (CLAUDE.md:174,250-253,277-283) [nao verificado]

**5. B1 segue dispensado? SIM.**

O item 7 determina expressamente a retirada do painel fixo e a abertura da gaveta pelo endereço antigo. A implementação cumpre essa abertura por `DOMContentLoaded`, com JavaScript. O aval não exige funcionamento sem JavaScript. (app/docs/CORTES.md:4162; app/templates/escala/tipos_lista.html:126-136)

PERGUNTAS DE LEI: 0

## 31/12 07:02 · sessao 0ba0fee80932 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutante e suíte | onde: app/templates/core/partials/_supervisores_script.html:459

**C-1 a C-7 entregues.**

- C-1. `detail > 1` interrompe a gravação. `app/templates/core/partials/_supervisores_script.html:459`
- C-2. O segundo clique é descartado quando o navegador informa `detail > 1`, mesmo sobre outro botão. Comportamento físico no Chromium [nao verificado].
- C-3. Sem supervisor escolhido, o quadro direito não aceita o arrasto. `app/templates/core/partials/_supervisores_script.html:514`
- C-4. Praça desaparecida provoca mudança de recorte. `app/templates/core/partials/_supervisores_script.html:287`
- C-5. Busca corrigida para `Posto Sul`. `app/core/tests/test_smoke_supervisao_campo.py:546`
- C-6. Férias de Ana terminam ontem, com afirmação preservada. `app/core/tests/test_supervisao_campo.py:813`
- C-7. Censo atualizado. `app/core/tests/test_medida_turno_do_par.py:370`

**RED e defeito a plantar**

Remover a guarda da linha 459. O teste deve falhar com `Clique tardio gravou`, pois o segundo clique enviará o pedido para Norte antes do clique novo. `app/core/tests/test_smoke_supervisao_campo.py:549`

**Teto conferido pelo Git**

| | Entradas | Saídas |
|---|---:|---:|
| Produto | 5 | 3 |
| Testes | 6 | 3 | [nao verificado]

Diff entregue na cópia, sem commit. Execução do RED, mutante e suíte reservada à sessão [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:01 · sessao 78a9ae539fa1 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: devolver B2 remanescente ao dono | onde: app/templates/escala/tipos_lista.html:106

## 1. Página antiga, processo novo

**Esse sentido do B2 está curado.**

- Contador e botão de busca antigos recebem `HX-Redirect`, preservando integralmente os parâmetros do pedido. (`app/escala/views.py:442-444`)
- Filtros e busca comuns usam endereço explícito e campos do formulário. Mesmo que a barra de endereço contenha `painel`, esses pedidos continuam recebendo fragmentos. (`app/templates/escala/tipos_lista.html:52-57`, `app/templates/core/_filtro_campos.html:75-84,141-143`)
- Na página nova, os contadores pedem `formato=gaveta`, ficando fora do desvio. (`app/templates/escala/tipos_lista.html:115-120`)
- O redirecionamento passa pela autorização `ver_escalas`. O destino permanece na rota da casa, com o recorte reaplicado na segunda leitura. (`app/escala/views.py:438-450`, `app/escala/urls.py:12`)

## 2. Processo antigo, template novo

**Bloqueio 1 — B2 parcialmente curado.** Se o segundo GET ainda for atendido pelo processo antigo, a navegação chega ao endereço correto, mas a gaveta continua sem abrir. A view antiga fornece `grupos_painel`, enquanto o template novo exige `quem_usa` para disponibilizar o conteúdo. A prova nova simula a primeira resposta sem o conteúdo, porém usa o processo novo para atender a navegação seguinte. (`app/escala/views.py:425-430,455`, versão anterior em x_1; `app/templates/escala/_tipos_resultado.html:106`, `app/escala/tests/test_o122_etapa4_quem_usa.py:132-142`)

A ocorrência efetiva durante a subida está [nao verificado]. A incompatibilidade permanece demonstrável pelo código nas condições do B2 anterior, enquadrando-se no `CLAUDE.md:166-168`.

- Não há laço automático. A abertura pelo endereço inteiro depende de conteúdo já renderizado, sem novo fetch. (`app/templates/escala/tipos_lista.html:126-136`)
- Login redirecionado, HTTP 403 e erro de rede são tratados pela gaveta antes da chamada ao callback. A recusa de permissão que redireciona também segue esse tratamento. (`app/templates/core/_drawer_generico.html:25-52`, `app/colaboradores/mixins.py:382-385`)

## 3. Retirada de `abrirLegado()` do swap

Nenhuma regressão adicional encontrada.

- O endereço direto continua abrindo a gaveta no `DOMContentLoaded`. (`app/templates/escala/tipos_lista.html:126-136`)
- Após mudar o filtro, o pedido deixa de carregar `painel`. A chamada retirada não teria conteúdo legado para abrir. (`app/templates/escala/tipos_lista.html:52-57`, `app/escala/views.py:475,495`)
- A volta pelo navegador com página persistida recarrega o endereço. (`app/static/pwa.js:467`)

## 4. Provas alteradas

| Alteração | Conferência |
|---|---|
| Contagem de chamadas ao leitor | Equivalente. Uma chamada antes do PDF e duas acumuladas depois. `app/escala/tests/test_o122_etapa4_quem_usa.py:44,53` |
| Rótulos, grupos e pessoas do supervisor | As afirmações consolidadas são equivalentes. `app/escala/tests/test_o122_etapa4_quem_usa.py:54,75,96` |
| Endereço antigo | Acrescenta prova do cabeçalho, recorte e ausência de leitura antecipada. `app/escala/tests/test_o122_etapa4_quem_usa.py:102-110` |
| Navegador | Preserva mouse, Tab, Enter, Esc, foco e largura. Acrescenta navegação pelo endereço antigo nas três larguras, com a limitação do B2 descrita acima. `app/escala/tests/test_o122_etapa4_quem_usa.py:124-142` |
| Fragmento autorizado | Mantém a prova de fragmento normal e a recusa do pedido legado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:916-925` |

O teste do orçamento de consultas chamado `fragmento` agora mede o redirecionamento seguido da página inteira. A gaveta propriamente dita perdeu essa cobertura direta. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:184-186,859`)

## 5. Proibido e Pronto

| Exigência | Resultado |
|---|---|
| Criar, mudar, arquivar ou excluir escala | Respeitada. `app/escala/views.py:410-487` |
| Wizard e cópia | Respeitada nos diffs fornecidos. `app/templates/escala/_tipos_resultado.html:25,38,48,62` |
| Recusas do Excluir | Preservadas. `app/escala/views.py:165,459,588` |
| Recorte por posto | Preservado. `app/escala/escopo.py:8-25` |
| Conta de pessoas | Mesmo leitor. `app/escala/views.py:448-450` |
| Migration, ponto, folha e motor | Nenhuma alteração nos diffs fornecidos. |
| Consulta por pessoa ou escala dentro de laço | Nenhuma introduzida pela volta. `app/escala/views.py:413-436` |
| Item 7 | B2 remanescente. `app/templates/escala/tipos_lista.html:106` |
| Item 8 | Atalho implementado, agrupado por escala. `app/escala/views.py:410-426,524-527` |
| Item 9 | PDF pelo componente da casa, com as mesmas linhas e ordem. `app/templates/escala/_quem_usa.html:3`, `app/escala/views.py:427,478-487` |
| Pronto | Provas escritas para origem, larguras, PDF e supervisor. Execução [nao verificado]. `app/escala/tests/test_o122_etapa4_quem_usa.py:38-100,112-142` |

Nenhum órfão adicional encontrado. `abrirLegado()` conserva seu chamador. (`app/templates/escala/tipos_lista.html:136`)

**Teto confere pelos anexos x_1 e x_2.**

- Produto — 55 + 20 + 12 + 34 = **121/130**.
- Testes — 3 + 37 + 14 + 4 + 142 = **200/200**. [nao verificado]

O aval original registra 150/200. A entrega cabe também no teto mais estrito solicitado de 130/200. (`app/docs/CORTES.md:4170`) Comparação independente contra o commit-base [nao verificado].

## Fila

1. PDF com nomes compridos e 577 pessoas. (`app/core/relatorio_pdf.py:79-98`)
2. Rótulo numérico de filtro ausente das opções. (`app/core/filtro.py:267`)
3. Foco após fechamento nos endereços legados `todos` e `busca`. (`app/templates/escala/tipos_lista.html:123-130`)
4. Medição direta do orçamento de consultas da gaveta. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:859`)

B1 acolhido conforme o aval do item 7. Suíte, fotos, bateria e provas em execução [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:00 · sessao 8ccc353f825f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a abertura do fio pede novamente a lista antes mesmo de conferir se a conversa recebida ainda é a atual | proximo: brief do construtor | onde: app/templates/chamados/painel_gestao.html:519-520

**CENTRAL-DE-ACAO-LISTA-F5 — Peça 1**

O arquivo `x_1_aval.txt` foi lido pelo anexo fornecido. As referências a ele abaixo usam a numeração das linhas desse anexo. A identificação do commit pelo Git não pôde ser confirmada na cópia [nao verificado]. [nao verificado]

## A. MAPA — O caminho atual

| Passo | Comportamento | Onde |
|---|---|---|
| 1 | Clicar no cabeçalho expande os chamados já presentes na página. | `_lista_resumo.html:61-62`, `painel_gestao.html:385-389` |
| 2 | Clicar em Abrir fio ou num chamado chama `abrirFio`, passando a pessoa, o chamado de destino e o endereço do modal. | `_lista_resumo.html:85-88` |
| 3 | `abrirFio` abre a gaveta, reduz a largura da lista em 472 px e pede a conversa por `fetch`. | `painel_gestao.html:489-517` |
| 4 | `modal_fio_colaborador` verifica o direito, marca as mensagens recebidas como lidas, monta a conversa e marca as aberturas como lidas. | `app/chamados/views.py:1023-1045` |
| 5 | O HTML da conversa retorna. A primeira ação do cliente é chamar `atualizarListaCentral()`. | `app/chamados/views.py:1112`, `painel_gestao.html:518-519` |
| 6 | Só depois o cliente verifica se a abertura ainda é a atual, injeta o HTML e leva a conversa ao chamado escolhido. | `painel_gestao.html:520-539` |
| 7 | `atualizarListaCentral` chama `pedirLista`, que faz outro GET ao painel, com os filtros e a página atual. | `painel_gestao.html:425-434` |
| 8 | O servidor devolve o partial correspondente ao modo. O HTMX substitui o conteúdo de `#lista-chamados`. | `app/chamados/views.py:844-880`, `painel_gestao.html:431` |
| 9 | O cliente restaura os grupos expandidos, o foco, a rolagem e os números das pílulas. | `painel_gestao.html:303-318,372,391-405` |

### De onde vem o desconto de Mensagens

A escrita no banco acontece no pedido da **conversa**. `marcar_lidas` preenche `lido_dp_em` dos followups ainda não lidos, e `marcar_aberturas_lidas` altera `abertura_lida_dp` de falso para verdadeiro. (`app/chamados/services/nota.py:131-139`, `app/chamados/models.py:1205-1206`.)

No pedido seguinte da lista, `pessoas_nao_lidas` é recalculado, contando pessoas distintas com abertura ou mensagem não lida. Mensagens recebe o tamanho desse conjunto. Ao selecionar essa pílula, a consulta também restringe a lista ao conjunto, razão pela qual a pessoa desaparece. (`app/chamados/services/painel.py:234-242,349-350`.)

Há dois escritores posteriores do número:

- `atualizarPlacar`, a cada 120 segundos, enquanto a página está visível. Para as pílulas, compara o carimbo do placar com o da última lista. (`painel_gestao.html:320-364,376-382`.)
- `aplicarFiltros`, que copia os `data-n-*` do partial recém-recebido, atualmente sem verificar se o número envelheceu. (`painel_gestao.html:391-393`, `_lista_resumo.html:2-8`, `_lista_chamados.html:2-8`.)

O `hx-swap-oob` existe no filtro universal da casa. Na Central desta cópia, o mecanismo correspondente é `aplicarFiltros`. O envelope das ações do fio publica `HX-Trigger` para o toast. (`app/templates/core/_filtro_estados.html:7-14`, `painel_gestao.html:372,391-393`, `app/core/respostas.py:195-207`.)

## B. CENSO

Os nomes abreviados abaixo correspondem aos arquivos em `app/templates/chamados/` e seus `partials/`.

### Escritores

| Estado | Sítios |
|---|---|
| Lista | Busca, urgência, empresa, praça — `painel_gestao.html:147-153,176-205`. |
| Lista | Paginação Resumo — `_lista_resumo.html:12,17`. Paginação Detalhada — `_paginacao_chamados.html:6,11`. |
| Lista | Pílulas, saída da aba de encerrados — `painel_gestao.html:172,435-445`. |
| Lista | Troca de modo, por navegação da página inteira — `painel_gestao.html:407-415`. |
| Lista | Atualização após cobrança em massa — `painel_gestao.html:85`. |
| Lista | Re-render de ação no fio ou lote — `painel_gestao.html:369-375`. |
| Lista | Entrada comum `pedirLista`/`atualizarListaCentral` — `painel_gestao.html:430-434`. |
| Lista | Sucesso do GET do fio — `painel_gestao.html:519`. |
| Lista | Filtrar pela pessoa e limpar esse filtro — `painel_gestao.html:655-669`. |
| Lista | Cobrança individual, devolução e validação na Detalhada — `_js_cobranca.html:56`, `_busca_arquivados.html:88`, `_lista_chamados.html:132`. |
| Pílulas | Render inicial da Fila de trabalho — `painel_gestao.html:46-53,94-100`. HE — `:121-129`. Equipe e robô — `:133-140`. |
| Pílulas | Atualizador JSON e números do partial da lista — `painel_gestao.html:320-363,391-393`. |
| Não lida no banco | Followups e aberturas — `app/chamados/services/nota.py:131-139`, `app/chamados/models.py:1205-1206`, `app/chamados/views.py:1032-1045`. |
| Não lida na tela | Render do negrito, ponto azul e texto para leitor de tela — `_lista_resumo.html:77-80`. Classes, badge e cor de mensagens da Detalhada — `_lista_chamados.html:34,50,89`. |
| Estado dos grupos | `toggleGrp` altera `hidden`, `aria-expanded` e a seta — `painel_gestao.html:385-389`. |
| Gaveta da conversa | `abrirFio`, `fecharFio` e respectivos `_fioAberto`, visibilidade e margem — `painel_gestao.html:489-504,555-560`. |
| Gaveta da conversa | HTML recebido, destino dentro do fio e cabeçalho — `painel_gestao.html:521-539,544-553`. |
| Rolagem | Restauração depois de swap — `painel_gestao.html:311-318`. Retorno após limpar filtro de pessoa — `:667-669`. |
| Rolagem | Restauração geral de contexto — `app/templates/core/_posicao_volta.html:116-131,144-170`. |
| Nome preso | A barra de filtros já é sticky. O cabeçalho da pessoa atualmente pertence ao grid comum do cartão. — `painel_gestao.html:146`, `_lista_resumo.html:30-46,61-86`. |

### Leitores e entradas

| Estado | Sítios |
|---|---|
| Filtros efetivos | Metadados da lista consumidos pelo placar, paginação e volta de contexto — `_lista_resumo.html:2-8`, `_lista_chamados.html:2-8`, `painel_gestao.html:325-330,651-654`, `app/templates/core/_posicao_volta.html:65-66`. |
| Filtros da tela | Os oito campos em `filtrosDaTela` — `painel_gestao.html:425-428`. |
| Não lida | `pessoas_nao_lidas`, contagem individual e projeção para os grupos — `app/chamados/services/painel.py:238-242,383-387,415-416,529-530`. |
| Gaveta | Abrir fio e chamado no Resumo — `_lista_resumo.html:85,88`. |
| Gaveta | Clique na pessoa na Detalhada, acompanhado de `filtrarPorColab` — `_lista_chamados.html:44`. |
| Gaveta | Endereço contendo `colab_id`, `chamado_id`, `pergunta_id`, `foco` ou `_abrir_volta`, respeitando `so_filtro` — `painel_gestao.html:447-465`. |
| Gaveta | Raio-X fecha a gaveta genérica e chama `abrirFio` — `painel_gestao.html:609-622`. |
| Gaveta | Botão de fechar — `painel_gestao.html:282`. |
| Gaveta | Ficha completa lê `_fioAberto`. A guarda da requisição também o lê — `painel_gestao.html:484-487,520,539`. |
| Rolagem da lista | `beforeSwap` guarda `scrollTop`, grupos e foco — `painel_gestao.html:303-309`. |
| Rolagem da lista | `filtrarPorColab` guarda página e rolagem — `painel_gestao.html:655-657`. |
| Rolagem da lista | Captura de todos os elementos `[data-volta-scroll][id]` — `app/templates/core/_posicao_volta.html:44,90-95`. |
| Contexto do fio | A âncora publica `data-volta-painel="fio-…"` e a captura produz `_abrir_volta`. — `modal_fio.html:77`, `app/templates/core/_posicao_volta.html:72-89`. |

O pedido de propostas após render altera apenas o indicador de proposta dos cartões existentes. Continua independente do fluxo de leitura. (`_lista_resumo.html:105-119`.)

## C. DESENHO

### 1.1 — Abrir sem refazer a lista

**Previsão de 24 linhas de produto [nao verificado].**

1. Condicionar o pedido da linha 519 ao modo Detalhada, identificável pelo `data-modo` da lista. Preservar o GET do fio e a guarda da abertura atual. (`painel_gestao.html:519-539`, `_lista_resumo.html:5`, `_lista_chamados.html:5`.)
2. Publicar no retorno bem-sucedido do GET um carimbo de leitura do servidor, por exemplo `X-Fio-Lido-Em`, obtido após as duas escritas de leitura. (`app/chamados/views.py:1032-1045,1112`.)
3. Quando a resposta chegar, procurar a `.hx-grp[data-colab]` correspondente. Retirar o peso 700 e os dois spans do indicador não lido, preservando mensagem, hora e demais informações. (`_lista_resumo.html:61,77-80`.)
4. Descontar uma pessoa quando ela estava não lida e integrava a lista exibida. A operação deve ser idempotente por leitura da pessoa. (`painel_gestao.html:47,391-393`, `_lista_resumo.html:77-78`.)

**Proteção temporal**

Os carimbos existentes são:

| Carimbo | Significado |
|---|---|
| `data-lido-em` | Instante inicial da leitura da lista. `app/chamados/services/painel.py:234`, `_lista_resumo.html:7`. |
| `lido_em` do JSON | Instante inicial do placar calculado diretamente. `app/chamados/views.py:1005-1016`. |
| `lavrado_em` | Instante inicial da fotografia lavrada utilizada pelo placar. `app/core/management/commands/lavrar_badge_navbar.py:39-42,92-94`. |
| `data-placar-em` | Último carimbo aceito pelo atualizador periódico naquele elemento de metadados. `painel_gestao.html:345-349`. |

O desenho deve guardar os carimbos das leituras locais por pessoa e o carimbo da última contagem absoluta aceita, fora de `#filtros-efetivos`, pois esse elemento é substituído. Ambas as fontes de atualização de Mensagens passam pela mesma verificação de frescor. (`painel_gestao.html:345-349,391-393`.)

Enquanto houver abertura pendente de pessoa visível e não lida, preservar o número de Mensagens perante fotografias concorrentes. Uma fotografia pode já incorporar a leitura no banco antes de o HTML do fio chegar. No sucesso, aplicar o desconto uma vez e aceitar posteriormente fotografias comprovadamente posteriores. Essa precaução evita tanto o retorno do desconto quanto o desconto em dobro. (`app/chamados/services/painel.py:234-242`, `app/chamados/views.py:1032-1045`.)

Quando chegar uma lista antiga, retirar novamente o indicador das pessoas cuja leitura confirmada é posterior à fotografia. Uma lista suficientemente recente pode apresentar uma mensagem nova e legitimamente voltar a indicar não lida. (`_lista_resumo.html:7,77-80`, `painel_gestao.html:372,391-393`.)

O efeito de leitura da pessoa A ocorre antes da guarda visual da linha 520, mesmo que B já esteja aberta. A guarda continua impedindo que a conversa atrasada de A substitua B. Pessoa ausente da lista, inclusive a aberta pelo Raio-X, aguarda o próximo placar para ajustar o número. (`painel_gestao.html:519-539,609-617`, `x_1_aval.txt:9`.)

Falha HTTP, rede interrompida ou redirecionamento para login preservam o estado local de leitura. Hoje o GET verifica apenas `r.ok`, insuficiente para distinguir um login retornado com HTTP 200 após redirecionamento. (`painel_gestao.html:517,539`, `app/config/settings/base.py:108`.)

### 1.2 — Quem foi aberto permanece em Mensagens

**Previsão de 16 linhas de produto [nao verificado].**

**Contrato proposto:** parâmetro GET repetido `abertos`, contendo IDs das pessoas abertas durante a permanência naquele filtro e página.

- Receber números decimais positivos de até 19 dígitos, dentro da faixa do identificador, deduplicados e limitados a 100 IDs. O teto de 100 é uma proposta para comportar mudanças de integrantes durante sucessivos refazimentos da página [nao verificado]. Reusar o padrão existente em `app/chamados/views.py:885-890`.
- Parâmetro ausente significa conjunto vazio. A interpretação vale exclusivamente para Resumo em Mensagens. (`app/chamados/views.py:844-870`, `app/chamados/services/painel.py:349-350`.)
- Aplicar a união `pessoas_nao_lidas | abertos` somente na restrição da lista. O conjunto original permanece sendo a fonte de `mensagens` e `g.nao_lido`. (`app/chamados/services/painel.py:238-242,350,530`.)

O ponto correto da união é a linha 350. Ali o queryset já sofreu os recortes existentes de direito, busca, colaborador, empresa, praça, urgência e estado. Assim, um ID aberto ou fornecido manualmente continua sujeito ao universo autorizado. (`app/chamados/services/painel.py:113-132,318-350`, `app/chamados/views.py:844-880`.)

Os grupos retidos recebem os chamados e as contagens recalculados pelo serviço atual. Entram na ordenação existente e depois na paginação de 25 pessoas. Caso uma ação retire todos os chamados daquela pessoa do recorte, ela sai. (`app/chamados/services/painel.py:474-504,518-543`.)

**Memória no cliente**

Reusar `htmx:configRequest`, que já intercepta os pedidos da lista e determina `paginaPedida`. A memória pertence à combinação normalizada dos oito filtros e página, considerando a equivalência entre o modo Resumo explícito e o padrão. (`painel_gestao.html:366-368,425-434`.)

Registrar a intenção de abrir antes do GET, pois uma decisão em outro fio pode pedir a lista enquanto aquela leitura ainda está em andamento. Na falha, retirar a tentativa que jamais teve abertura bem-sucedida. (`painel_gestao.html:516-539,369-375`.)

Trocar filtro, busca ou página limpa a memória de retenção. Respostas de um contexto anterior ficam impedidas de repovoá-la. Os carimbos da proteção contra fotografias antigas têm vida própria, pois trocar página não desfaz uma leitura confirmada. (`painel_gestao.html:366-368,425-445`, `x_1_aval.txt:9-10`.)

**Caso-limite:** uma requisição da lista já enviada antes do clique pode omitir a pessoa que acabou de ser lida. O partial sozinho não permite saber se ela desapareceu pela leitura ou pela saída real do recorte. Se o mesmo pedido explícito continuar válido, o construtor deve reconciliá-lo com os IDs agora conhecidos, repetindo somente essa intenção de atualização. A abertura ordinária permanece sem pedido adicional da Central. (`_lista_resumo.html:2-8,59-103`, `painel_gestao.html:366-375,430-434`.)

### 1.3 — Cartão e chamado marcados

**Previsão de 9 linhas de produto [nao verificado].**

Guardar a pessoa selecionada e, separadamente, o ID do chamado efetivamente clicado. O botão Abrir fio passa `g.fio_id` mesmo quando o usuário escolheu apenas a pessoa. Por isso, distinguir a origem do clique por um argumento opcional ou pelo ID do elemento de origem. (`_lista_resumo.html:85,88`.)

Uma única rotina aplica `#eff6ff` ao cartão correspondente e ao chamado escolhido, quando presente. Chamá-la na abertura, no fechamento e depois de restaurar os grupos expandidos durante um swap. (`_lista_resumo.html:30,46`, `painel_gestao.html:311-315,489-504,555-560`.)

Ao mudar de pessoa, a seleção anterior é retirada. Ao fechar, a seleção desaparece. Raio-X e endereço direto marcam os elementos encontrados. Uma busca por elemento inexistente termina sem erro. (`painel_gestao.html:447-465,609-617`, `x_1_aval.txt:11`.)

A marca antiga da Detalhada usa `r.dataset.colab`, enquanto o atributo daquela tabela é `data-colaborador-id`. A correção segue na fila indicada no aval. (`painel_gestao.html:493`, `_lista_chamados.html:36`, `x_1_aval.txt:8`.)

### 1.4 — Conservar a altura e o foco

**Previsão de 8 linhas de produto [nao verificado].**

A margem de 472 px altera a largura dos cartões e pode produzir quebras no nome, nos indicadores do cartão, nos três quadros superiores e na barra de filtros. Preservar apenas `scrollTop` deixa o elemento em outra altura da janela. (`painel_gestao.html:41,45,106,135,146,504`, `_lista_resumo.html:35,46,69`.)

A correção proposta é:

1. Guardar o ID do elemento clicado e seu `getBoundingClientRect().top` imediatamente antes da alteração de largura.
2. Alterar a largura e ajustar a barra superior.
3. Medir novamente a posição do mesmo elemento após o rearranjo.
4. Somar a diferença entre as duas medidas a `#lista-scroller.scrollTop`. Confirmar a compensação no próximo frame quando necessário.
5. Restaurar o foco com `preventScroll`, resolvendo o elemento pelo ID, inclusive depois de uma troca de HTML.

O ajuste deve ocorrer tanto na abertura quanto no fechamento. Pode alcançar o limite natural da rolagem. Nesse caso, o restante da diferença é a limitação expressamente prevista no aval. (`painel_gestao.html:260,303-318,503-504,555-560`, `x_1_aval.txt:12`.)

Caso o chamado tenha desaparecido numa decisão, reaproveitar a recuperação de foco pelo cabeçalho da pessoa e pelo alvo da lista. (`painel_gestao.html:314`.)

### 1.5 — Cabeçalho preso no alto

**Previsão de 7 linhas de produto [nao verificado].**

O ancestral de rolagem adequado já existe em `#lista-scroller`, com `overflow:auto`. Entre ele e o cabeçalho, os contêineres atuais do Resumo não estabelecem outro ancestral de rolagem. (`painel_gestao.html:260-263`, `_lista_resumo.html:30,58-62`.)

Hoje o botão do cabeçalho, telefone e Abrir fio são três irmãos do grid. Aplicar sticky somente ao botão deixaria os outros dois para trás. (`_lista_resumo.html:33,43-45,62-85`.)

Reunir os três elementos em um cabeçalho comum com as mesmas colunas e folgas. Em desktop, esse cabeçalho recebe `position:sticky;top:0`, fundo opaco herdado do cartão e camada superior ao corpo, cujo `z-index` atual é 1. O limite do próprio cartão faz o cabeçalho sair quando acabam seus chamados. Preservar a borda da esquerda, a separação do corpo e o fundo azul quando selecionado. (`_lista_resumo.html:30-46,61-100`.)

Reusar `toggleGrp` para o clique no espaço livre do novo cabeçalho, preservando telefone, botão Abrir fio e teclado. O arranjo de até 600 px pode conservar o grid atual mediante `display:contents` no wrapper. (`_lista_resumo.html:47-56,61-62,84-85`, `painel_gestao.html:385-389`.)

### 1.6 — Os três quadros na mesma linha

**Previsão de 11 linhas de produto [nao verificado].**

A gaveta retira 472 px da largura do painel esquerdo. A largura nominal disponível a 1920 é aproximadamente 1422 px, considerando as medidas da casca. (`painel_gestao.html:504`, `app/static/css/hasner-ponto.css:277-295`.)

**Quantos pixels faltam hoje:** [nao verificado]. O anexo não contém dimensões renderizadas, fonte efetivamente usada nem valores atuais dos contadores.

O construtor deve medir a soma das larguras necessárias aos três quadros, mais os dois intervalos de 10 px, descontando a largura disponível do contêiner. Medir antes e depois de recolher o robô. (`painel_gestao.html:41,43,104,133-140`.)

A parte cinza a recolher é o span que contém o ícone de robô, `#auto-hoje` e `#auto-7d`. Manter os dois números no DOM e usar a dica do quadro Equipe para apresentar seus valores e períodos enquanto estiver recolhido. (`painel_gestao.html:133-140`.)

Reusar o atualizador periódico, que já escreve os dois números, e a mesma rotina de dimensionamento depois do swap de lista, da abertura e do fechamento. O dimensionamento deve terminar antes da compensação de altura do item 1.4. (`painel_gestao.html:343-363,372,503-504,555-560`.)

Se ainda houver falta, preservar `flex-wrap:wrap` e registrar no AVISO AO RONALD o déficit medido à resolução de 1920. A 1366 a quebra está autorizada. (`painel_gestao.html:41`, `x_1_aval.txt:14,30`.)

## D. CORRIDAS

| Sequência | Resultado exigido do desenho | Referência |
|---|---|---|
| Abrir A e depois B, B responde primeiro | B continua sendo a conversa selecionada. Os sucessos de ambas retiram os respectivos indicadores e descontam cada pessoa uma vez. | `painel_gestao.html:519-539` |
| A responde depois de fechar a gaveta | A leitura confirmada ainda produz seu efeito na linha existente. A gaveta permanece fechada. | `painel_gestao.html:520,555-560` |
| Placar chega durante a abertura | Preservar Mensagens até ser possível aplicar o desconto sem duplicidade. | `painel_gestao.html:345-349`, `app/chamados/views.py:1032-1045` |
| Lista antiga chega depois da leitura | Reaplicar o estado lido e conservar o número atual. Reconciliar a retenção se o pedido explícito saiu antes do clique. | `painel_gestao.html:372,391-393`, `_lista_resumo.html:7,77-80` |
| Decisão em Mensagens | O pedido normal da ação inclui os abertos. A pessoa permanece se tiver chamados no recorte, com contagens atuais, sem contar a leitura antiga em Mensagens. | `painel_gestao.html:369-375`, `app/chamados/services/painel.py

[truncado em 20000 de 31850 caracteres]

## 31/12 06:57 · sessao ff79021c5284 · - · - · origem=Ronald (tmux)

**Frontend — referências consolidadas**

- O refazimento na abertura está em `app/templates/chamados/painel_gestao.html:519`, antes da guarda contra resposta atrasada na linha 520. A atualização por ações permanece nas linhas 369–374.
- O placar compara `lavrado_em` ou `lido_em` com a fotografia da lista nas linhas 345–350. A troca da lista escreve os números novamente nas linhas 391–393. A proteção precisa abranger ambos os escritores e preservar o tempo da última contagem absoluta aceita.
- O sinal não lido do resumo vem de `app/templates/chamados/partials/_lista_resumo.html:77–80`. O botão Abrir fio também passa um identificador de chamado na linha 85, portanto precisa distinguir a origem do clique para marcar apenas o cartão.
- O cabeçalho sticky exige reunir os três elementos irmãos das linhas 62–85 do resumo num cabeçalho comum. A lista já tem o ancestral de rolagem adequado em `app/templates/chamados/painel_gestao.html:260`. O corpo possui `z-index:1` em `app/templates/chamados/partials/_lista_resumo.html:45`, portanto o cabeçalho necessita camada superior e fundo opaco.
- A correção de altura deve medir o elemento clicado imediatamente antes de mudar `marginRight` e recalcular depois do rearranjo da barra e dos cartões. Restaurar foco por ID com `preventScroll`, reaproveitando as linhas 303–318 do painel.
- A largura nominal disponível a 1920 com a gaveta aberta é aproximadamente 1422 px, antes de eventual barra de rolagem, conforme `app/static/css/hasner-ponto.css:277–295` e `app/templates/chamados/painel_gestao.html:504`. A falta efetiva em pixels permanece [não verificado].
- O robô pode ser recolhido mantendo seus dois elementos numéricos no DOM, `app/templates/chamados/painel_gestao.html:140`. O atualizador periódico já escreve ambos nas linhas 343–363. A dica do quadro pode ler os mesmos valores.
- A marca temporal da leitura precisa nascer no servidor depois das escritas de leitura em `app/chamados/views.py:1035` e `:1045`. Uma resposta redirecionada para login não pode provocar alteração local.
- O envelope de ações pode devolver HTTP 200 também em recusas e publicar `HX-Trigger`, conforme `app/core/respostas.py:195–207`. O comportamento atual de refazer a lista após esse envelope está em `app/templates/chamados/painel_gestao.html:374`.
- Estimativa de 56–76 linhas de produto, incluindo retenção e carimbo do backend. A contagem definitiva exige o diff do construtor [não verificado]. Todas as referências e os pormenores do censo foram enviados ao agente principal.

## 31/12 06:57 · sessao bc465fbd48d4 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED-CERTO e mutantes | onde: app/escala/views.py:442

Diff entregue na cópia, sem commit. [nao verificado]

**Decisões**

- **R-1.** Pedido HTMX legado recebe `HX-Redirect` com o endereço integral, preservando o recorte antes de consultar pessoas. A página nova usa `formato=gaveta`. Padrão da casa confirmado. (`app/escala/views.py:442`, `app/templates/escala/tipos_lista.html:119`, `app/folha/views_gestao.py:227`)
- **R-2.** Removida a chamada de `abrirLegado()` após o swap. A abertura pelo endereço direto permanece. (`app/templates/escala/tipos_lista.html:133`)
- **R-3.** Resposta sem `#quem-usa` provoca navegação ao endereço do contador. (`app/templates/escala/tipos_lista.html:106`)
- **R-4.** O PDF usa `Paragraph` em células de dimensões automáticas, permitindo quebra de linha. A renderização de nomes compridos permanece [nao verificado]. (`app/core/relatorio_pdf.py:80`, `app/core/relatorio_pdf.py:86`)

**Provas antigas adaptadas**

Em `test_o122_etapa2_filtro_em_tipos.py`:

- `_fragmento`, agora seguindo o redirecionamento legado (`:184`).
- `test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha` (`:366`).
- `test_q_sete_filtra_inicio_sem_buscar_fim_nome_ou_cpf` (`:453`).
- `test_rotas_da_ui_e_as_tres_leituras_exigem_ver_escalas` (`:916`).

As afirmações do passo 2 foram consolidadas para acomodar os novos REDs dentro do teto. (`app/escala/tests/test_o122_etapa4_quem_usa.py:38`)

**Dois defeitos a plantar**

| Mutante | RED esperado |
|---|---|
| Retirar o retorno `HX-Redirect` da view (`views.py:444`) | `test_RED_endereco_antigo` falha ao consultar pessoas (`test_o122_etapa4_quem_usa.py:104`). |
| Retirar a guarda de ausência de `#quem-usa` (`tipos_lista.html:106`) | `test_RED_mouse_tab_enter_esc_foco` falha por ausência de navegação (`test_o122_etapa4_quem_usa.py:134`). |

**Teto conferido** pelo `git diff --numstat 3506a4a3cd`.

- Produto — **121/130**.
- Testes — **200/200**. [nao verificado]

Execução dos REDs, suíte, navegador e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

LEI-AKITA: origem=app/escala/views.py:442, testemunha=_pessoas_por_tipo, RED=app/escala/tests/test_o122_etapa4_quem_usa.py:102, quem-mais-le=lista, gaveta, PDF e endereço antigo, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 06:56 · sessao 92c5cf5bcbf3 · - · - · origem=Ronald (tmux)

### E. Provas

Alterações autorizadas pela EMENDA em `app/chamados/tests/test_smoke_central_limpa.py`:

| Teste | Antes | Depois | [nao verificado]
|---|---|---|
| `test_caso_de_origem`:135,173 | Mensagens zera, Ana desaparece, seis pedidos da Central | Ana permanece sem ponto/negrito, Mensagens zera, cinco pedidos |
| `test_origem_25_pessoas_47_chamados`:44,192 | Espera lista refeita, três pedidos | Espera leitura refletida localmente, um pedido |
| `test_detalhada_e_resposta_atrasada`:305 | A abertura velha só refaz a lista, um ou dois pedidos | A abertura velha confirma a leitura sem refazer a lista, zero pedidos no Resumo |
| `test_lavrado_velho_so_atualiza_equipe`:323 | Espera `!fe.isConnected` | Espera `fe.isConnected` |

Preservar expansão sem pedido, independência do telefone e espaço livre, salto e destaque na gaveta, leitura do banco, decisões e devolução, Detalhada, volta de contexto, falhas e recusa. Manter as execuções existentes a 375. `test_smoke_central_limpa.py:26–43,141–172,183–194,197–259,262–297,307–310,320–350`.

Preservar ainda os testes de consulta constante, recorte, juiz da linha, leitura, payload e barra. O markup literal da `.hx-resumo-fala` em negrito é verificado. `app/chamados/tests/test_central_rapida.py:65–181,218–241`. A paginação e consulta única de detalhes também permanecem. `app/chamados/tests/test_resumo_so_a_pagina.py:28–75`.

**Estimativa de testes, 144 linhas [nao verificado]:** [nao verificado]

- 12 para EMENDA.
- 6 para reutilizar o acionamento real por mouse e teclado, incluindo medição imediatamente anterior ao clique ou Enter.
- 40 para estender o cenário de 25 pessoas e 47 chamados, com medidas de altura, foco, marca, sticky, barra e tooltip. A matriz desktop existente já contempla 1920 e 1366 por mouse e teclado; novas medições condicionadas a desktop. `test_smoke_central_limpa.py:103–126,176–195`.
- 40 para respostas atrasadas, snapshots antigos, falhas e sessão vencida, aproveitando `test_smoke_central_limpa.py:298–309` e a retenção de entregas HTTP em `app/core/tests/navegador_com_portas.py:139–140,165–171`.
- 36 para decisões em Mensagens e Validar, retenção com recorte, ordenação, paginação, validação dos IDs e limpeza da memória. Reusar `test_central_rapida.py:45–63,152–168`.
- 10 de reserva.

Oito defeitos a plantar, individualmente:

1. Reintroduzir a requisição da Central ao abrir o Resumo.
2. Ignorar a leitura confirmada da pessoa anterior por haver outra abertura atual.
3. Suprimir a proteção contra snapshots antigos.
4. Suprimir a união dos IDs retidos no recorte de Mensagens.
5. Omitir a restauração da marca após swap.
6. Restaurar só `scrollTop`, sem compensação geométrica.
7. Retirar o sticky.
8. Impedir o recolhimento do robô.

O relógio dos testes está congelado. Para prova temporal, produzir fotografias em instantes distintos e incluir igualdade de carimbos, usando o relógio controlado. `test_smoke_central_limpa.py:19,88`, `app/chamados/tests/test_resolver.py:42–44`.

### Lei e sobreposição

O item anterior que obrigava refazer a lista na abertura está em `app/docs/CORTES.md:4499`. Permanecem expansão sem rede, marcação de leitura somente da conversa, telefone, salto, ordem e medida de desempenho. `app/docs/CORTES.md:4484–4488,4498,4514–4519`.

A fatia 2 da PILULA afeta os campos da Central. A barra e o cartão seguem seus contratos, com as emendas expressas. `app/docs/CORTES.md:4533–4555`. A linha `app/docs/BACKLOG.md:3595` perde somente os dois pontos curados nesta peça e conserva os problemas de arquivados e divergência entre leituras.

A autorização de aparência está expressa. Retenção de pessoas lidas é a exceção literal ao universo da lista, preservando a contagem de não lidos. `app/docs/LEIS-UI.md:12–15,23–33,203–214`, anexo `x_1_aval.txt`, item 1.2.

O grafo da Central comprova a casca usada, sem incorporar prova móvel nova. `app/templates/chamados/painel_gestao.html:1,263`, `app/chamados/views.py:880`, `.claude/skills/front-ui/SKILL.md:14–17`.

RED, mutantes, verificador e suíte continuam exigidos. `CLAUDE.md:22–23,62–70`, `.claude/skills/cura-e-selos/SKILL.md:13–19,38–57`.

Nenhuma pergunta de lei identificada no recorte lido.

## 31/12 06:56 · sessao 8ef48e289dff · - · - · origem=Ronald (tmux)

**Backend e corridas**

- `GET /chamados/modal/<id>/` resolve `modal_fio_colaborador`, que exige login e direito de gestor. Marca followups lidos antes de montar a conversa e aberturas lidas depois de montar os chamados. O mesmo envelope serve GET e POST. `app/chamados/urls.py:54`, `app/chamados/views.py:1023-1045`, `1107-1112`.
- A escrita de followups é idempotente, atualizando `lido_dp_em` somente quando nulo. A abertura muda de `False` para `True`. `app/chamados/services/nota.py:131-139`, `app/chamados/models.py:1205-1206`.
- Mensagens conta colaboradores distintos com abertura ou followup não lido no universo atual da cobrança. `app/chamados/services/painel.py:234-242`.
- A retenção entra exclusivamente no filtro de colaboradores em Mensagens, após os demais recortes. União de `pessoas_nao_lidas` com `abertos`, parâmetro GET repetido validado e limitado, recebido somente no resumo. Preserva a contagem e a classificação original de não lido. `app/chamados/views.py:844-870`, `885-890`, `app/chamados/services/painel.py:113-132`, `318-357`, `529-530`.
- A ordem e a paginação continuam as atuais, 25 colaboradores por página. `app/chamados/services/painel.py:474-504`. A ampliação permanece subordinada aos filtros aplicados ao queryset original.
- O `lido_em` da lista e do placar vivo é estabelecido antes da leitura. O `lavrado_em` também declara o começo do cálculo, inclusive no cron. `app/chamados/services/painel.py:234`, `app/chamados/views.py:995-1016`, `app/core/management/commands/lavrar_badge_navbar.py:39-42`, `92-94`.
- Proposta de carimbo aditivo `X-Fio-Lido-Em` sobre o retorno bem-sucedido do GET em `app/chamados/views.py:1112`. Comparar com os carimbos existentes, manter registros por colaborador fora do nó trocado e preservar o número diante de resposta anterior. Durante GET pendente de pessoa exibida e não lida, congelar a atualização de Mensagens evita descontar duas vezes quando o snapshot concorrente já computou a leitura. Processar a leitura de resposta atrasada antes da guarda visual da abertura, sem substituir a conversa atual. `app/templates/chamados/painel_gestao.html:345-349`, `391-393`, `516-539`.
- Recusa em HTML 200 continua disparando a troca de lista e o toast. Erros HTTP 4xx/5xx preservam o alvo. `app/core/respostas.py:195-207`, `app/templates/chamados/painel_gestao.html:369-375`, `app/templates/core/_dialogo.html:56-77`.
- Rejeitar também GET redirecionado para login, pois o teste atual apenas examina `r.ok`. Existe precedente da casa com `r.redirected`. `app/templates/chamados/painel_gestao.html:517`, `app/config/settings/base.py:108`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:16`.
- `hx-swap-oob` pertence ao filtro universal e outras telas. A Central atualiza seus números por `aplicarFiltros` e pelo polling. `app/templates/core/_filtro_estados.html:7`, `14`, `app/templates/chamados/painel_gestao.html:320-364`, `391-393`.

**Sobreposição e compatibilidade**

- Conversa em um segundo trabalha sobre o mesmo envelope `app/chamados/views.py:1024-1112` e a montagem `app/chamados/services/fio.py:583-801`, inclusive explicador `684-708` e contexto parcial `818-863`. Isolar o carimbo no retorno GET minimiza conflito. O contrato dos quatro cortes está em `app/docs/CORTES.md:4501` e `app/docs/TICKETS.md:1163`. Relatório externo dos cortes [nao verificado].
- A fatia 2 da PILULA trabalha a aparência e os campos da Central. `app/docs/CORTES.md:4533-4555`, `app/templates/chamados/painel_gestao.html:146-172`.
- Página velha e servidor novo seguem com a retenção vazia por default. Página nova e servidor velho ignoram `abertos` e podem mostrar zero pessoas após a última leitura e uma ação que provoca aquele refresh, como anteriormente. Manter o novo cabeçalho opcional durante a janela de implantação. `app/chamados/views.py:853-870`, `1112`, `app/chamados/services/painel.py:349-350`.
- Preservar a chamada `abrirFio` e acrescentar apenas argumento opcional para identificar o botão que originou o clique, compatível com fragmentos novos e antigos. `app/templates/chamados/partials/_lista_resumo.html:85`, `88`, `app/templates/chamados/painel_gestao.html:489`.
- Os pontos emendados da fila são os dois intermediários da linha `app/docs/BACKLOG.md:3595`. Permanecem o arquivado contado como registro e a diferença entre duas leituras da conta.

Teto estimado do backend, 3 linhas no envelope GET, 4 na recepção/validação e 2 no serviço de lista. Total de 9 linhas de produto, sujeito à contagem do construtor [nao verificado].

## 31/12 06:54 · sessao a207a00ae13b · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: aplicar a opção (b) do aval x_5 | onde: app/templates/colaboradores/vincular.html:127

## 1. Bloqueios encontrados

**B1 — A busca atrasada ainda pode repor a lista e a barra antigas.**

A guarda protege o período com gaveta aberta ou gravações pendentes. Quando ambas terminam, mas a recarga aguarda um aviso, a guarda deixa passar uma resposta de busca anterior à gravação. O HTMX pode então substituir a lista e a barra pelo retrato antigo. `app/templates/colaboradores/vincular.html:114-129`, `app/templates/colaboradores/partials/vinculos_tabela.html:24`

**B2 — A folga recusada continua aparecendo como escolhida quando há rascunho de escala.**

A condição `!vinculoAberto.sujo` impede a releitura tanto no sucesso quanto na recusa. Consequentemente, com data digitada, a caixa continua mostrando o calendário recusado e sua projeção. No sucesso, histórico e agenda continuam antigos. `app/templates/colaboradores/vincular.html:160`, `app/templates/colaboradores/partials/painel_vinculo.html:204-226,233-259`

**B3 — A troca de posto pode perder seu aviso obrigatório.**

A porta devolve uma mensagem informando até quando a escala permanece no posto anterior, com tipo `info`. A recarga espera somente recusas e mensagens do tipo `aviso`. Fechar antes da resposta permite que a mensagem seja eliminada imediatamente pela navegação. Existe teste da porta que exige exatamente esse aviso. `app/colaboradores/services/aviso_posto.py:27-29`, `app/colaboradores/views.py:463`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:72-81`, `app/templates/colaboradores/vincular.html:152-162`

**B4 — Um pedido que nunca termina impede todas as recargas sucessivas.**

O HTMX tem timeout padrão zero. A contagem sobe no envio e somente desce após `loadend`. Uma gravação posterior bem-sucedida também fica esperando indefinidamente pelo pedido anterior. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/colaboradores/vincular.html:114,144-157`

**B5 — Sessão vencida pode ser interpretada como gravação bem-sucedida.**

Posto e escala exigem autenticação. O redirecionamento para o login devolve HTML com HTTP 200. O ouvinte aceita sucesso sem `HX-Trigger` e não confere o endereço final do XHR. Assim, pode marcar uma gravação que não ocorreu e recarregar sem apresentar o motivo da recusa. `app/colaboradores/views.py:396-400,471-484`, `app/config/settings/base.py:108`, `app/core/views.py:50-81`, `app/templates/colaboradores/vincular.html:149-155`

Reprodução no navegador dos cinco caminhos e ocorrência em produção [nao verificado].

**É pela MESMA CAUSA da leitura anterior no B1.** A releitura atrasada da lista e da barra ainda existe pela porta de busca. Os outros quatro bloqueios têm causas distintas. `app/templates/colaboradores/vincular.html:114-129`

## 2. Os quatro bloqueios anteriores

| Bloqueio de x_3 | Veredito |
|---|---|
| Segundo POST perde seu alvo | Curado no caminho dos dois POSTs. A recarga aguarda ambos e o alvo da linha é procurado novamente. `app/templates/colaboradores/vincular.html:114,144-147` |
| Página canônica | Curado. O servidor calcula a página válida e o documento atualiza o endereço. `app/colaboradores/views.py:120,140-155`, `app/templates/colaboradores/vincular.html:63-68` |
| Folga desatualizada | Parcialmente curado. Gaveta limpa relida. Gaveta suja permanece com o B2. `app/templates/colaboradores/vincular.html:160` |
| Esc após editar bloco | Curado na origem. O editor é substituído no lugar onde estava. `app/templates/colaboradores/partials/agenda_edit_dia.html:215-224` |

A função anterior `relerVinculos` e seus controles de dívida e geração saíram. O painel fixo também saiu. A busca HTMX continua usando respostas parciais, de onde vem o B1. `app/templates/colaboradores/vincular.html:23-24,43-59,91-130`

Código órfão adicional não encontrado na busca pelos identificadores removidos.

## 3. Recargas

Contagem prevista pelo código, em condições normais de resposta. `app/templates/colaboradores/vincular.html:113-169`

| Caminho | Recargas integrais |
|---|---:|
| Grava, recebe a resposta e fecha | 1 |
| Grava e fecha antes da resposta | 1, após a resposta |
| Duas pessoas, com ambos os POSTs em trânsito | 1, após ambos |
| Duas pessoas, concluindo cada ciclo separadamente | 2 |
| Fecha sem gravar | 0 |
| Recusa isolada | 0 |
| Grava uma pessoa e recebe recusa da outra | 1, após o aviso |
| Escala responde «sem alterações» | 0 |

O filtro atual e a empresa são incorporados à URL. A página permanece quando válida e é ajustada quando desaparece. As coordenadas da janela e da tabela são enviadas ao restaurador da casa. `app/templates/colaboradores/vincular.html:73-79,120-124`, `app/colaboradores/views.py:120,141`, `app/templates/core/_posicao_volta.html:115-161`

A posição exata depende de continuar sendo alcançável depois da redução da lista. Execução [nao verificado].

Não há mecanismo de recargas integrais em laço. A dívida é desligada antes de `location.replace`. A gaveta aberta impede a recarga. Fechar voluntariamente com data digitada ainda descarta o rascunho, conforme a ressalva do aval. `app/templates/colaboradores/vincular.html:114-124`, `app/docs/CORTES.md:4136`

## 4. Falhas de resposta e avisos

| Falha | Contador e apresentação |
|---|---|
| Pedido interminável | Contador permanece positivo. B4. |
| Rede efetivamente interrompida | `loadend` libera a contagem. Há aviso de rede, inclusive com emissor removido. |
| HTTP 403 ou 500 | Contagem liberada. Aviso de erro da casa. |
| Sessão vencida com redirecionamento HTTP 200 | Contagem liberada, mas falso sucesso. B5. |

`app/templates/colaboradores/vincular.html:144-162`, `app/templates/core/_dialogo.html:61-77`, `app/static/js/htmx-1.9.10.min.js:1`

Os toasts da casa são removidos após 10 segundos, mais 300 ms de transição. O laço de 100 ms termina quando o aviso desaparece, a gaveta abre novamente ou deixa de existir dívida. Não identifiquei produtor normal de aviso permanente nesse container. `app/templates/core/_dialogo.html:26-45`, `app/templates/colaboradores/vincular.html:113-124`

A exceção relevante é o aviso informativo de posto, que sequer entra na espera. B3. `app/colaboradores/views.py:463`, `app/templates/colaboradores/vincular.html:159`

## 5. `vinculo.sujo` e `filtroPendente`

- A folga gravada em gaveta limpa provoca releitura do histórico e da agenda. Com `data_inicio` editada, preserva o formulário. `app/templates/colaboradores/vincular.html:101,132-135,160`
- A busca de escala, data declarada, rádios de apuração e escolha de fase estão abrangidos pelos eventos registrados. `app/templates/colaboradores/partials/painel_vinculo.html:157-191`, `app/templates/colaboradores/partials/_fase_12x36.html:34-51`, `app/templates/colaboradores/vincular.html:132-135`
- O calendário de folga é excluído expressamente. Uma segunda escolha feita enquanto a primeira gravação responde pode ser apagada pela releitura. A proteção de uma edição parcial de data ainda sem evento `input` também está [nao verificado]. `app/templates/colaboradores/vincular.html:135,160`, `app/templates/core/_data_digitada.html:1-6`
- `#fu-q` existe em toda renderização normal de Vincular. A view sempre fornece `fu` e o parcial monta o campo de busca. `app/colaboradores/views.py:142-150`, `app/templates/core/_filtro_campos.html:135-145`
- Com filtro pendente e sem gravação, o fechamento repete a busca. Com gravação, a recarga incorpora os valores atuais dos campos. Resta a corrida do B1. `app/templates/colaboradores/vincular.html:115-129`

## 6. Editor do dia

Os três chamadores de `recarregarModalEditDia` foram adaptados ao terceiro argumento.

- Adicionar bloco. `app/templates/colaboradores/partials/agenda_edit_dia.html:187`
- Remover bloco. `app/templates/colaboradores/partials/agenda_edit_dia.html:209`
- Colar intervalo. `app/templates/colaboradores/partials/agenda_edit_dia.html:277`

A substituição preserva o pai do editor, inclusive dentro da gaveta usada pelo Retrato e pela Gestão da Folha. A resposta tardia encontra uma guarda contra editor removido ou gaveta fechada. `app/templates/colaboradores/partials/agenda_edit_dia.html:215-224`, `app/templates/folha/_retrato_o_que_fazer.html:78-85`

Execução pelos demais leitores [nao verificado].

## 7. Aval literal

### Proibido

| Texto do aval | Conferência |
|---|---|
| mudar o que o painel do vinculo grava, recusa ou pergunta | As portas e seus escritores permanecem. A apresentação da recusa e do aviso tem B2, B3 e B5. `app/colaboradores/views.py:226-309,396-545` |
| tocar em escala, posto ou folga de alguem | Intervenção em produção [nao verificado]. |
| regra nova de vinculo | Ausente no diff de produto fornecido. `app/templates/colaboradores/vincular.html:113-169` |
| mudar o que o Painel Situacional mostra ou quem o abre | Condição preservada. `app/colaboradores/views.py:137-139` |
| CSS novo onde a casa ja tem classe | Dimensionamento da tabela e camadas existentes ajustados. `app/templates/colaboradores/vincular.html:6`, `app/templates/colaboradores/partials/agenda_edit_dia.html:8` |
| migration | Ausente do anexo x_2. |
| mexer em ponto/, folha/ ou motor | Ausente dos caminhos alterados no anexo x_2. |

Texto conferido em `app/docs/CORTES.md:4142`.

### Pronto

| Texto do aval | Situação |
|---|---|
| o caso de origem no navegador, em 1920, 1366 e 375 de largura | Roteiro presente. `app/colaboradores/tests/test_vincular_ui_filtros.py:191-220` |
| cada pilula com o numero igual ao da lista, sozinha e somada a outra | Provas presentes. `app/colaboradores/tests/test_vincular_ui_filtros.py:78-100` |
| os sete enderecos antigos | Prova presente. `app/colaboradores/tests/test_vincular_ui_filtros.py:116-132` |
| no passo 2, trocar o posto, a escala e a folga pela gaveta, com o mesmo resultado gravado de hoje e uma recusa mostrada | Escritores preservados e provas escritas. Restam B1 a B5. `app/colaboradores/tests/test_vincular_ui_gaveta.py:179-217,228-236` |
| e as provas de hoje do vinculo verdes, com a troca que o (5) diz | Afirmações dos dois testes nomeados permanecem. Resultado verde [nao verificado]. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:421-460`, `app/colaboradores/tests/test_smoke_data_digitada.py:99-119` |
| nenhum emoji na barra, na lista e na linha | SVGs presentes. `app/templates/core/_barra_gestao.html:68`, `app/templates/colaboradores/partials/vinculo_row.html:12,32-45` |

Texto conferido em `app/docs/CORTES.md:4143`.

## 8. O que mudou nas provas

- Os novos testes cobrem recarga, página canônica, posição e dois POSTs pendentes. `app/colaboradores/tests/test_vincular_ui_gaveta.py:38-78`
- A folga ganhou verificação efetiva do histórico, da agenda e da recusa com gaveta limpa. Falta a recusa com rascunho. `app/colaboradores/tests/test_vincular_ui_gaveta.py:87-102`
- O editor ganhou prova após adicionar bloco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:115-119`
- Perderam-se as afirmações explícitas da identidade da gaveta B enquanto A responde e da preservação do aplicativo OK após recusa de posto. Os novos casos conferem outros resultados. `app/colaboradores/tests/test_vincular_ui_gaveta.py:60-78,86-100`, anexo x_1_volta.diff.

## 9. Teto

A contagem de linhas adicionadas no diff integral de produto fornecido em x_2 resulta em **119/120**.

| Arquivo | Adições |
|---|---:|
| `views.py` | 7 |
| `agenda_edit_dia.html` | 16 |
| `agenda_modal.html` | 7 |
| `vincular.html` | 89 |
| **Total** | **119** |

O teste da gaveta tem 236 linhas. A volta acrescentou 40 linhas líquidas nesse arquivo, compatíveis com a passagem de 200 para 240 informada nos anexos x_1, x_3 e x_4. `app/colaboradores/tests/test_vincular_ui_gaveta.py:236`

A medição independente contra `a577061da5` ficou [nao verificado], pois a cópia não contém o repositório Git.

## 10. Fila — cinco itens

1. Resposta perdida depois de gravar no servidor e cabeçalho de confirmação inválido. Ocorrência real [nao verificado]. `app/templates/colaboradores/vincular.html:149-153`
2. Proteção de data parcialmente digitada antes de haver evento de alteração. `app/templates/core/_data_digitada.html:1-6`
3. Isolamento de foco e confirmação ao fechar com rascunho, esta última expressamente admitida na fila. `app/templates/core/_drawer_generico.html:87-101`, `app/docs/CORTES.md:4136`
4. Reposição das afirmações retiradas dos testes e cobertura dos demais caminhos de resposta. `app/colaboradores/tests/test_vincular_ui_gaveta.py:60-102`
5. Prova complementar de posição horizontal e vertical em recortes de tamanhos diferentes. `app/colaboradores/tests/test_vincular_ui_gaveta.py:42-57,122-128`

Pista, fotos, suíte e aviso de entrega permanecem [nao verificado], conforme a exclusão expressa do portão nesta leitura. [nao verificado]

O B1 satisfaz a condição da opção (b) do aval fornecido. Os demais achados reforçam o bloqueio pelo princípio de `CLAUDE.md:166-173`. O acerto isolado do estado do aplicativo está presente nas três renderizações de linha. `app/colaboradores/views.py:450-451,461-462,495-496`

PERGUNTAS DE LEI: 0

## 31/12 06:54 · sessao 5d22aff4a9ae · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossie da peca 1 apos liberacao da trava | onde: CLAUDE.md:24 [nao verificado]

**Peça 1**

- (1.1) Verde. Emenda a atualização da lista. Observação 1: o servidor já marca a leitura antes de entregar a conversa. A falha da resposta preserva a linha na tela. `app/chamados/views.py:1035`
- (1.2) Verde. Observação 2: manter pessoas lidas na lista é a exceção expressa à L1 e ao corte anterior, preservando a contagem de não lidas. `app/docs/LEIS-UI.md:12`, `app/docs/CORTES.md:4017`
- (1.3) Verde. A marca solicitada complementa o destaque da conversa. `app/docs/CORTES.md:4517`
- (1.4) Verde. Corrige a preservação insuficiente da rolagem. `app/templates/chamados/painel_gestao.html:318`
- (1.5) Verde. Preserva telefone, abertura da pessoa e botão Abrir fio. `app/templates/chamados/partials/_lista_resumo.html:84`
- (1.6) Verde. Observação 3: preservar a medida universal das pílulas e aplicar a quebra excepcional prevista no aval. `app/docs/CORTES.md:4359`

**Peça 2**

- (2.1) Verde. A exceção parcial à L6 está expressa. Observação 4: a prova das medidas dos campos da Central fica na peça 2, conforme a emenda ao MODELO. `app/docs/LEIS-UI.md:68`, `app/docs/CORTES.md:4547`
- (2.2) Verde. Preserva o contrato dos oito campos e o aplicador atual. `app/chamados/views.py:853`
- (2.3) Verde. Colunas continua condicionado à visão Detalhada e Resolver ao direito existente. `app/templates/chamados/painel_gestao.html:217`
- (2.4) Verde. Ajuste localizado no quadro e na altura da lista. `app/templates/chamados/painel_gestao.html:260`
- (2.5) Verde. O número já conta pessoas. A remissão ao (1.6) conserva sua exceção de largura. `app/chamados/services/painel.py:242`
- (2.6) Verde. Observação 5: o título da janela conserva o emoji existente por determinação expressa do aval. `app/templates/colaboradores/partials/botao_painel_situacional.html:26`
- (2.7) Verde. O balão existe no sprite e a troca do retrato está autorizada. `app/templates/includes/icons.html:47`

**Conferência geral**

- Nenhuma contradição interna identificada no aval fornecido. [nao verificado]
- Observação 6: o selo de front deve cobrir as duas cascas ou demonstrar o grafo de includes. `.claude/skills/front-ui/SKILL.md:16`
- Observação 7: liberação da trava, medidas no navegador e situação em produção [nao verificado]. Aval novo conferido pelo anexo textual fornecido.

## 31/12 06:54 · sessao 62a19a69eeb3 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: corrigir a aparência no retorno da regularização | onde: app/colaboradores/views.py:3349

## 1. Gaveta

A volta resolve a paginação nas três telas. Central, Vincular e Painel Operacional incluem a mesma gaveta. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`

| Situação | Resultado pela leitura |
|---|---|
| Primeira carga, inclusive fechada | Capacidade igual ao número de linhas recebidas. |
| Chegada de cada lote | Filtro reaplicado e capacidade atualizada. |
| Saúde escondida | Capacidade independente da altura da aba. |
| Aplicar filtro | Todas as linhas aprovadas disponíveis. |
| Limpar filtro | Todas as linhas recebidas novamente disponíveis. |
| Trocar período ou empresa | Fragmento substituído, com novo total e nova capacidade. |

`app/templates/colaboradores/partials/painel_situacional.html:43-81,115-162,166-188,219`

O rótulo informa quantas linhas passaram pelo filtro e, enquanto chegam lotes, informa também o total publicado pelo servidor. A rolagem permanece no corpo da gaveta. `app/templates/colaboradores/partials/painel_situacional.html:130-154`, `app/templates/colaboradores/partials/botao_painel_situacional.html:29`

Execução real e consistência dos números de produção [nao verificado].

## 2. Antes das fatias

Pelas linhas retiradas em x_2, a medição antiga recaía em `tab.parentElement` na gaveta. Com a tabela aberta, essa caixa crescia com o conteúdo, permitindo a lista inteira por rolagem. A volta torna esse comportamento explícito, inclusive quando Saúde está escondida. `app/templates/colaboradores/partials/painel_situacional.html:79-96`

A empresa comprida passa a aparecer abreviada visualmente, com o nome integral no atributo `title`. É uma consequência da aparência de tabela autorizada. `app/templates/colaboradores/partials/_ps_linha.html:9`, `app/static/css/hasner-ponto.css:442-468`

## 3. Setas

As duas permanecem visíveis, com opacidade 0,3. Os cliques executam o paginador, que limita a página a zero. Na situação antiga de lista inteira, o efeito era equivalente. `app/templates/colaboradores/partials/painel_situacional.html:139-162,261-263`

## 4. Página inicial e o caminho restante

A página inicial conserva sua caixa de medição e a repaginação na abertura. `app/templates/core/dashboard2.html:10,100`, `app/templates/colaboradores/partials/painel_situacional.html:81-96`

O seletor retirado procurava um ancestral, enquanto o `overflow:auto` da tabela está num descendente. `app/templates/colaboradores/partials/painel_situacional.html:277-278`

**B1 — Regressão de aparência na porta de regularização.**

- O formulário de regularização executa um POST convencional. `app/templates/colaboradores/partials/_form_regularizar.html:2-26`
- O sucesso redireciona diretamente ao Painel Situacional, cuja view devolve o fragmento. Esse é o caminho que ainda alcança `tab.parentElement`. `app/colaboradores/views.py:3349,3057`, `app/templates/colaboradores/partials/painel_situacional.html:83`
- x_2 retirou as medidas inline da tabela e dos filtros. Nesse retorno direto, o fragmento não carrega a folha CSS que contém as medidas substitutas. A folha é carregada pela base. `app/templates/colaboradores/partials/painel_situacional.html:235-254,286-304`, `app/templates/base.html:17`

A regressão é identificável na resposta HTML dessa porta. Sua aparência efetiva no navegador [nao verificado]. Classifico como bloqueio pelo PRINCÍPIO. `CLAUDE.md:166-171`

## 5. Retirada do `__psPaginar` na abertura

Correta para a gaveta. A capacidade deixou de depender de qualquer medida geométrica. A instalação do fragmento e cada chegada de lote acionam o paginador mesmo com a gaveta fechada. `app/templates/colaboradores/partials/painel_situacional.html:81,115-128,219`

## 6. Prova

As afirmações anteriores ainda aplicáveis foram conservadas. Altura de 28 px, GPS de 20 px, primeira instalação, chegada com Saúde escondida e atualização do total para 55. As afirmações dependentes de paginação por altura foram substituídas pelo comportamento autorizado. `app/core/tests/test_modelo_da_casa.py:132-142`

**Fila 1 — Cobertura da integração.** A prova usa somente Vincular como origem da gaveta e instala os fragmentos artificialmente. A troca real de período ou empresa nas três origens permanece sem prova específica de navegador. `app/core/tests/test_modelo_da_casa.py:118-130`

## 7. Proibido e Pronto

| Cláusula | Conferência |
|---|---|
| Desenho novo | Medidas autorizadas, ressalvado B1. `app/static/css/hasner-ponto.css:342-348,427-470` |
| Número, filtro, ordem, endereço, texto ou direito | Preservados nos caminhos examinados. `app/ponto/views.py:2255-2330,2363-2378`, `app/colaboradores/views.py:2925-3064` |
| PDF, menu do alto, aplicativo, motor e migration | Ausentes das alterações de x_2 fornecidas. |
| Aparência de outra tela | Mudanças apresentadas restritas às peças autorizadas, ressalvado B1. |
| Caso de origem a 1920 e 1366 | Prova escrita. `app/core/tests/test_modelo_da_casa.py:64-94,117-142` |
| Tab e Enter nos sete contadores | Prova escrita. `app/core/tests/test_modelo_da_casa.py:96-104` |
| Barra byte a byte | Prova preservada. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522-535` |
| Dois testes antigos de Ausências | Alterações restritas aos seletores. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57` |
| Fotos, pista, suíte e aviso na subida | [nao verificado] | [nao verificado]

## 8. Teto

A conta final confere com x_2 e o teste presente na cópia. [nao verificado]

| Rubrica | Entregue | Teto atualizado |
|---|---:|---:|
| Produto | 94 | 103 |
| Teste | 172 | 175 | [nao verificado]
| Lei | 13 | Fora do teto |

Testes: 166 linhas do teste novo, mais 6 dos antigos. `app/core/tests/test_modelo_da_casa.py:166`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:66`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57`

Lei: `app/docs/LEIS-UI.md:215-227`.

Confirmação por Git [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 06:50 · sessao d0f800b2e0c4 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/calculador/pausa_janela.py:80

### Cura

- **Q-1.** Restaurada a guarda de `intervalo_indenizavel` para pausas fixa e por duração, preservando `pausa_devida` e a pausa batida. `app/ponto/calculador/pausa_janela.py:76`, `:80`, `:100`.
- **Q-2.** Geradora nula passa a permitir a pendência de confirmação, preservando o tratamento da célula alheia. `app/ponto/calculador/pausa_janela.py:89`.

### Teto conferido

| Arquivo | Linhas inseridas | Teto |
|---|---:|---:|
| `app/ponto/calculador/pausa_janela.py:80` | 4 | 4 |
| `app/ponto/tests/test_o280_bateria_da_lei.py:6641` | 8 | 14 |

`git diff --numstat HEAD` conferido. `git diff --check HEAD` passou. [nao verificado]

### RED na bateria da lei

Referências em `app/ponto/tests/test_o280_bateria_da_lei.py`.

| Caso | BASE, por leitura | Esperado | Linha |
|---|---|---|---:|
| 13 marca sem trilha | 181 min, desconto de 60 | 241 min, sem pausa nem pendência | 6642 |
| Fixa marcada confirmada | 480 min | 540 min, sem pausa nem pendência | 6672 |
| Fixa marcada sem confirmação | 540 min, com pendência | 540 min, sem pendência | 6673 |
| Sem geradora | 540 min, sem pendência | 540 min, com pendência | 6674 |
| Fixa não marcada | 480 min | 480 min | 6678 |
| Célula alheia | 540 min, sem pendência | 540 min, sem pendência | 6666 |

Os motivos dos REDs decorrem da ausência da guarda e da comparação restrita à geradora na BASE. `app/ponto/calculador/pausa_janela.py:80`, `:88`.

### Quatro defeitos a plantar

Todos em `app/ponto/calculador/pausa_janela.py`. Os casos pertencem a `V3PausaJanelaTest.test_casos_da_lei`.

| Mutante | Linha | Trecho literal | Troca | Caso que deve cair |
|---|---:|---|---|---|
| M1 | 80 | `not getattr(te, 'intervalo_indenizavel', False)` | `(not getattr(te, 'intervalo_indenizavel', False) or fonte_cadastro == 'duracao declarada')` | 13, linha 6642 |
| M2 | 80 | `not getattr(te, 'intervalo_indenizavel', False)` | `(not getattr(te, 'intervalo_indenizavel', False) or fonte_cadastro == 'janela declarada')` | Fixa marcada, linhas 6672 e 6673 |
| M3 | 89 | `cel.escala_geradora_id in (None, ec.pk)` | `cel.escala_geradora_id == ec.pk` | Sem geradora, linha 6674 |
| M4 | 89 | `cel.escala_geradora_id in (None, ec.pk)` | `True` | Célula alheia, linha 6666 |

Dif entregue na cópia. Execução dos REDs, mutantes e suíte pela sessão [nao verificado]. [nao verificado]

**Perguntas de lei:** 0.

## 31/12 06:47 · sessao b9a276a26953 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir test_paginacao_e_lote | onde: app/templates/colaboradores/partials/painel_situacional.html:83

**V-4.** Retirada a gaveta da caixa de medição.

- `[style*="overflow:auto"]` saiu. A caixa com esse estilo é descendente de `tab-saude` (`painel_situacional.html:277-278`).
- `parentElement` ficou. O POST de regularização redireciona diretamente ao fragmento, fora das duas cascas (`app/colaboradores/views.py:3349`).
- A página inicial conserva sua caixa e seu cálculo (`app/templates/core/dashboard2.html:100`, `painel_situacional.html:83-96`).

**V-5.** Retirada a chamada de `__psPaginar` na abertura (`botao_painel_situacional.html:38-41`). O arquivo está idêntico ao anterior à fatia.

A primeira carga e a chegada dos lotes já acionam a paginação, inclusive com a gaveta fechada (`painel_situacional.html:219,75,81,115-154`).

**Teto conferido:** produto +1/-2, testes +0. Diff entregue na cópia, sem commit. [nao verificado]

**RED existente:** apagar a linha 81 deve derrubar a exigência de 30 linhas em `app/core/tests/test_modelo_da_casa.py:135`.

Suíte, mutante e resultado visual [nao verificado]. [nao verificado]

## 31/12 06:45 · sessao 68c07b5eb2cc · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/templates/colaboradores/vincular.html:113

Diff entregue na cópia, em três arquivos. `git diff --check` passou. Navegador, RED executado, mutantes e suíte permanecem [nao verificado]. [nao verificado]

### H-1 a H-7

| Decisão | Implementação |
|---|---|
| H-1 | Retirada da releitura em pedaços. `vincular.html:113-130` |
| H-2 | Recarga integral com filtros atuais, endereço canônico e `_posicao_volta`. `vincular.html:44,63-85,120-124` |
| H-3 | Contagem dos POSTs em trânsito e espera pelo fechamento da gaveta. `vincular.html:114,138-169` |
| H-4 | Recarga condicionada à retirada do aviso de recusa. `vincular.html:117-118,154-159` |
| H-5 | Releitura da folga condicionada à existência de edição pendente. `vincular.html:101,132-135,160` |
| H-6 | Editor substituído na posição original, com guarda contra resposta tardia. `agenda_edit_dia.html:215-224` |
| H-7 | Lambda captura `trocar` pelo argumento padrão. `test_vincular_ui_gaveta.py:186` |

### Teto acumulado

Medição por `git diff --numstat a577061da524d5cfd71c5ebdda9b0f71a5d7f78b`.

| Categoria | Base | Entrega | Teto |
|---|---:|---:|---:|
| Produto | 92 | **119** | 120 |
| Testes | 200 | **240** | 240 | [nao verificado]

### RED e oito defeitos a plantar

Resultados esperados escritos nos roteiros antes da alteração do produto. Eficácia dos mutantes [nao verificado].

| Prova esperada | Arquivo e trecho literal | Mutante | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1. Uma recarga, 29 pessoas e posição preservada | `vincular.html:44` — `data-volta-scroll` | Retirar o atributo | `test_a_origem_posto_barra_linha_ate_fechar`, caso normal |
| 2. Página 2 desaparece e endereço acompanha | `vincular.html:68` — `history.replaceState(history.state, '', url);` | Retirar a instrução | Mesmo teste, subcaso `pagina` | [nao verificado]
| 3. A e B gravados, uma recarga após ambas as respostas | `vincular.html:114` — `gravacoesPendentes \|\|` | Retirar a condição | `test_dois_posts_tardios_e_recusa_lida`, subcaso `False` |
| 4. Fechar sem gravar produz zero recargas | `vincular.html:116` — `if (!gravouVinculo) return;` | Retirar a guarda | `test_f_larguras_e_fechar_sem_gravar` |
| 5. Recusa tardia permanece visível até sair | `vincular.html:117` — `if (avisoPendente?.isConnected)` | Trocar por `if (false)` | `test_dois_posts_tardios_e_recusa_lida`, subcaso `True` |
| 6. Folga sem rascunho atualiza histórico e agenda | `vincular.html:160` — `(tipo !== 'folga' \|\| !vinculoAberto.sujo)` | Trocar por `(tipo !== 'folga')` | `test_folga_limpa_rele_historico_e_recusa` |
| 7. Folga com data digitada preserva o rascunho | `vincular.html:160` — `(tipo !== 'folga' \|\| !vinculoAberto.sujo)` | Trocar por `true` | `test_b_escala_equivale_ao_post_folga_e_recusa` |
| 8. Esc fecha a gaveta após adicionar bloco | `agenda_edit_dia.html:224` — `old.replaceWith(modal, s);` | Trocar por `old.remove(); document.body.append(modal, s);` | `test_e_camadas_e_escape` |

### Provas da BASE que mudaram de afirmação

- `test_a_origem_posto_barra_linha_ate_fechar` passa a exigir recarga integral e restauração da posição. `test_vincular_ui_gaveta.py:40-58,179-190`
- `test_b_escala_equivale_ao_post_folga_e_recusa` divide a prova de folga entre gaveta limpa e gaveta com rascunho. `test_vincular_ui_gaveta.py:80-102,198-217`
- `test_h_resposta_antiga_nao_apaga_a_barra_nova` e `test_lista_tarde_preserva_nova_gaveta_e_rele_ao_fechar` cedem lugar à prova dos dois POSTs pendentes e da recusa tardia. `test_vincular_ui_gaveta.py:60-78,228-236`
- `test_e_camadas_e_escape` passa a adicionar efetivamente um bloco antes do Esc. `test_vincular_ui_gaveta.py:115-119`

A sonda preserva etapa e número de cargas no `sessionStorage`. `test_vincular_ui_gaveta.py:25-26,55-57`

**PERGUNTAS DE LEI: 0**

## 31/12 06:34 · sessao 613f8353610f · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: fechar o clique tardio após releitura com novos postos | onde: app/templates/core/partials/_supervisores_script.html:459

## Bloqueio

**B1 — A releitura ainda pode trocar os postos atingidos pelo mesmo botão Vincular 1, dentro do mesmo lado.**

Sequência permitida pelo código:

1. Ana está escolhida. A busca mostra somente P em Sem supervisor. A pessoa aperta Vincular 1.
2. O servidor confirma. P sai da lista e o botão desaparece.
3. Outro operador tira Q de Bruno. Q também corresponde à busca.
4. A releitura chega, instala o HTML novo e volta a mostrar Vincular 1, agora para Q.
5. O segundo clique atrasado recolhe os postos da lista nova e vincula Q a Ana.

O servidor aceita porque o pedido contém o dono atual de Q. A conferência de concorrência funciona, mas o pedido já nasceu com um posto diferente daquele apresentado quando a pessoa começou a clicar.

Referências: `app/templates/core/partials/_supervisores_script.html:74`, `:279`, `:378`, `:459`; `app/colaboradores/services/estrutura.py:330`.

A prova acrescentada mantém vazio o lado Sem supervisor após a releitura. Falta o caso em que ele recebe outro posto durante a operação. `app/core/tests/test_smoke_supervisao_campo.py:533`.

Sequência demonstrada pela leitura do código. Reprodução no navegador [nao verificado]. Enquadra-se no bloqueio por bug no caminho da fatia de `CLAUDE.md:166`.

## Conferência dos nove itens

| Item | Resultado |
|---|---|
| 1. Férias | As três consultas usam o mesmo juiz e a data local. Canceladas ficam fora, futuras ficam fora, início e término hoje entram. Agendamento concluído com datas vigentes também entra. `app/ferias/services.py:49`, `:59`; `app/core/views_supervisao_campo.py:75`, `:219`; `app/colaboradores/services/contas_setores.py:445`. |
| 2. Supervisor em férias | Conserva os postos, permanece na lista e pode passá-los. Com conta ativa e cadastro ativo, continua elegível para receber. A regra anterior de atribuição permanece. `app/core/views_supervisao_campo.py:58`, `:73`, `:172`; `app/colaboradores/services/estrutura.py:452`; `app/core/tests/test_supervisao_campo.py:198`. |
| 3. Cliques atrasados | Proteção parcial. Permanece B1. `app/templates/core/partials/_supervisores_script.html:339`, `:459`. |
| 4. Escolha vazia | Guarda central impede que destino vazio vire retirada. A porta de retirada aceita pedidos válidos com dono conferido, portanto a guarda da tela é necessária. `app/templates/core/partials/_supervisores_script.html:340`; `app/core/views_supervisao_campo.py:161`; `app/colaboradores/services/estrutura.py:330`. |
| 5. Recorte | Abertura e mudança de busca ou praça permitem troca automática. Releitura, gravação e Desfazer preservam o lado. Praça desaparecida limpa o filtro e preserva o lado, podendo ampliar a lista atingida por B1. `app/templates/core/partials/_supervisores_script.html:34`, `:39`, `:47`, `:283`. |
| 6. Habilitar | A seleção da pessoa habilitada e a restauração da escolha anterior em caso de falha estão presentes. `app/templates/core/partials/_supervisores_script.html:415`, `:418`. |
| 7. Consultas | Uma consulta de férias em lote na página e uma subconsulta na busca. A porta pergunta sob as travas de revisão, colaborador e ligações. `app/core/views_supervisao_campo.py:77`, `:221`; `app/colaboradores/services/contas_setores.py:437`. |
| 8. Provas antigas | As substituições correspondem às mudanças pedidas. A prova de Habilitar voltou a exigir a seleção automática. `app/core/tests/test_supervisao_campo.py:198`, `:632`, `:774`; `app/core/tests/test_smoke_supervisao_campo.py:194`, `:754`. |
| 9. Proibido e teto | Conferem pelos diffs fornecidos. A medição do Git da cópia está [nao verificado]. |

### Ordem das respostas e proteção de cada ato

| Ato | O que acontece |
|---|---|
| Vincular individual, Vincular todos e tirar | A fila serializa os POSTs e elimina pedidos idênticos pendentes. O servidor recusa um dono visto que mudou. B1 permanece quando o botão já recolhe a lista nova. `app/templates/core/partials/_supervisores_script.html:339`, `:355`, `:459`; `app/colaboradores/services/estrutura.py:330`. |
| Arrastar | Guarda os postos da origem e limpa o arrasto após soltar. A mudança concorrente do dono é conferida na porta. `app/templates/core/partials/_supervisores_script.html:500`, `:538`; `app/colaboradores/services/estrutura.py:330`. |
| Desfazer | Impede gravações simultâneas e exige que o ato desfeito continue sendo o último. `app/templates/core/partials/_supervisores_script.html:173`; `app/colaboradores/services/estrutura.py:341`. |
| Habilitar | Ocupa a tela, espera a fila, confirma código e pessoa e relê. `app/templates/core/partials/_supervisores_script.html:396`, `:405`. |
| Releituras invertidas | Descarta respostas anteriores à última leitura iniciada. `app/templates/core/partials/_supervisores_script.html:246`, `:255`. |

### Proibido conferido

Pelos diffs fornecidos:

- Segunda função de gravação de dono ausente. Permanece o escritor de `app/colaboradores/services/estrutura.py:280`.
- Gaveta do posto preservada. A consulta de seus destinos continua com `com_situacao=False`. `app/core/views_supervisao_campo.py:110`.
- Elegibilidade para receber postos preservada. `app/colaboradores/services/estrutura.py:452`.
- Juiz de férias reutilizado. `app/ferias/services.py:49`.
- Nenhuma migration, alteração em `ponto/`, `folha/`, `escala/`, aplicativo, CSS ou `app/static/js/` consta dos anexos. Diff integral contra a base [nao verificado].
- Nenhuma criação de conta ou mudança de posto em produção demonstrada pelos dados fornecidos. [nao verificado].

**Teto:** contei nos anexos 30 adições de produto e 117 de testes, dentro de 45 e 120. A cópia disponível não contém metadados Git para confirmar a medição contra a base. [nao verificado]. [nao verificado]

## Fila

1. Sem supervisor escolhido, o arrasto antigo ainda pode acender o quadro da direita como destino aceitável. `mover` impede a gravação, mas a indicação visual promete uma ação que será recusada. `app/templates/core/partials/_supervisores_script.html:512`, `:533`, `:340`.
2. As provas novas cobrem férias vigentes, canceladas e futuras. Falta exercitar explicitamente os limites de início e término hoje nas três portas. A inclusão de ambos os limites está correta no juiz. `app/core/tests/test_supervisao_campo.py:804`; `app/ferias/services.py:53`.

RED, mutantes, suíte, fotos, bateria e dados efetivos de produção [nao verificado]. Não os contabilizei como bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 06:34 · sessao c7cf1edc1fc4 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir endereço legado e transição de deploy | onde: app/templates/escala/_tipos_resultado.html:106

## Bloqueios

**B1 — O endereço navegável perdeu a utilidade sem JavaScript.** Antes, a resposta de `painel=<id>` trazia as pessoas em HTML visível. Agora ficam dentro de um `<template>` inerte, cuja abertura depende exclusivamente do JavaScript. O contador anuncia N pessoas, mas o endereço aberto sem JavaScript não mostra nenhuma. Regressão do endereço legado exigido pelo item 7 do aval. (`app/templates/escala/_tipos_resultado.html:106`, `app/templates/escala/tipos_lista.html:125-135`, `app/docs/CORTES.md:4137`)

**B2 — Incompatibilidade entre template novo e processo Python antigo.** Durante a janela entre merge e deploy, a view anterior entrega `grupos_painel`, enquanto o template novo espera `quem_usa`. O clique pede `formato=gaveta`, que a view anterior ignora, devolvendo uma página inteira. A gaveta recebe essa página sem encontrar `#quem-usa`. No sentido inverso, uma página antiga ainda aberta faz o pedido HTMX, recebe o `<template>` novo e não possui o código que o abre. A própria prova anterior documenta essa janela de deploy. (`app/escala/views.py:425`, versão anterior no anexo x_1, `app/templates/escala/tipos_lista.html:103-135`, `app/templates/escala/_tipos_resultado.html:106`, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:62`)

Ambos se enquadram como regressão ou entrega obrigatória comprometida pelo PRINCÍPIO. (`CLAUDE.md:166-168`)

## 1. Mesmas pessoas

| Caso | Conferência estática |
|---|---|
| Escala comum, mãe e sem mãe | Contador e gaveta consomem `pessoas[pk]`. A mãe contextual fica fora da contagem. `views.py:450`, `_tipos_resultado.html:30-36,98` |
| Quem usa | Usa todo o conjunto elegível, agrupado por escala. `views.py:411-426` |
| Modelo, praça, posto, carga e uso | Todos passam pelo leitor existente antes do agrupamento. `views.py:290-355` |
| Busca | O anúncio e a gaveta de busca usam `dados['encontrados']`. `views.py:412,493` |
| PDF | Achata exatamente os grupos apresentados na gaveta. Título e quantidade saem dessas linhas. `views.py:427-428,477-482` |

Não encontrei divergência de contagem ou ordem para dados estáveis, fora dos B1 e B2. Cada pedido HTTP relê os vínculos vigentes, portanto alterações entre pedidos podem modificar o resultado. (`app/escala/views.py:443-450`)

## 2. Recorte do supervisor

- Os três formatos passam pela mesma autorização e pelo mesmo leitor. Os vínculos fora dos postos visíveis são descartados antes do agrupamento. (`app/escala/views.py:438-450,254-257`, `app/escala/escopo.py:8-25`)
- Uma escala fora do catálogo permitido produz seleção vazia e título genérico. (`app/escala/views.py:413-428`)
- O link da ficha exige a mesma ação `ver_cadastro` que a própria ficha. (`app/escala/views.py:433`, `app/templates/escala/_quem_usa.html:12`, `app/colaboradores/views.py:562-573`)

Não identifiquei ampliação do recorte pela nova gaveta ou PDF. A execução da prova do supervisor permanece [nao verificado].

## 3 e 4. Endereço, navegador e gaveta

- Carga inicial e troca HTMX com `painel` funcionam pelo código novo. Painel inexistente, inválido ou vazio de pessoas apresenta zero pessoas. (`app/templates/escala/tipos_lista.html:125-135`, `app/escala/views.py:410-436`, `app/templates/escala/_quem_usa.html:19`)
- `numeroAberturaDrawer` pertence à casa. Respostas aposentadas são descartadas, erros da rede aparecem no corpo e Esc fecha a gaveta. (`app/templates/core/_drawer_generico.html:12-52,87-100`)
- O clique comum intercepta o endereço. Ctrl, Shift, Meta e Alt preservam a navegação nativa. (`app/templates/escala/tipos_lista.html:113-120`)
- O foco retorna ao acionador conectado. A volta pelo navegador com página persistida provoca recarga. (`app/templates/escala/tipos_lista.html:121-124`, `app/static/pwa.js:467`)

## 5. PDF

O botão, o download direto, a ordem das pessoas e os filtros usam os componentes previstos pelo aval. A matrícula nula aparece como travessão na gaveta e célula vazia no PDF. (`app/templates/escala/_quem_usa.html:3-14`, `app/escala/views.py:477-485`, `app/core/relatorio_pdf.py:64-84`)

A renderização integral de 577 pessoas e a ausência de cortes em nomes compridos ainda estão [nao verificado].

## 6. Consultas

- Nenhuma consulta nova por pessoa ou escala nos laços introduzidos. Empresa, posto e praça já vêm carregados. (`app/escala/views.py:250,271-283,413-436`)
- Sem `painel`, `_quem_usa` sequer é chamado. A quantidade efetiva de consultas permanece [nao verificado]. (`app/escala/views.py:473`)
- `tem_acao('ver_cadastro')` roda uma vez por pedido com painel. Reutiliza as permissões do usuário consultadas pelo decorador `ver_escalas`. (`app/escala/views.py:433,439`, `app/colaboradores/mixins.py:348-386`)

## 7. Provas antigas

As afirmações sobre contadores, pessoas selecionadas, preservação dos grupos, filtros e atalhos permanecem. (`app/escala/tests/test_o122_etapa2_clique.py:204-239`, `app/escala/tests/test_o122_etapa3_barra_e_lista.py:129-131`, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:65-69`)

Há uma perda de cobertura na compatibilidade do endereço legado durante a troca HTMX. A prova anterior foi substituída pelo pedido `formato=gaveta`. Além disso, `_Markup` conta pessoas dentro do `<template>` mesmo quando invisíveis no navegador. (`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:61-78,927-942`, `app/escala/tests/test_o122_etapa4_quem_usa.py:109-114`)

## 8. Proibido, Pronto e teto

| Exigência do aval | Resultado |
|---|---|
| Criar, mudar, arquivar ou excluir escala | Respeitada no diff fornecido. `views.py:410-485` |
| Wizard, cópia e recusas do Excluir | Respeitada. `_tipos_resultado.html:8-10,25,48,62` |
| Recorte e conta de pessoas | Preservados. `views.py:243-360,448-450` |
| Migration, ponto, folha e motor | Nenhuma alteração no diff fornecido. Estado integral do commit [nao verificado]. | [nao verificado]
| Consulta dentro de laço | Respeitada. `views.py:413-436` |
| Item 7 — gaveta e endereço legado | **Bloqueado por B1 e B2.** `_tipos_resultado.html:106` |
| Item 8 — atalho Quem usa | Implementado. `views.py:522-524` |
| Item 9 — PDF | Implementado. `views.py:477-485` |
| Pronto — origem nas três larguras | Prova escrita. Execução [nao verificado]. `test_o122_etapa4_quem_usa.py:116-147` |
| Pronto — mesmas pessoas e supervisor | Provas escritas. Execução [nao verificado]. `test_o122_etapa4_quem_usa.py:40-107` |

**Teto confere pelo diff fornecido.** Produto: 52 + 20 + 12 + 33 = **117/150**. Testes: 3 + 37 + 9 + 4 + 147 = **200/200**. Sobram 33 linhas de produto e zero de testes. A comparação independente com o commit-base não foi possível porque a cópia não contém `.git`. [nao verificado]. (`app/docs/CORTES.md:4144`)

## Fila

1. Certificar o PDF com nomes compridos e 577 pessoas. A tabela usa larguras automáticas, sem garantia demonstrada contra cortes. (`app/core/relatorio_pdf.py:79-98`)
2. Filtro de posto ou praça ausente das opções pode aparecer no PDF pelo identificador numérico. (`app/escala/views.py:460-471`, `app/core/filtro.py:267`)
3. Exercitar resposta antiga chegando depois da nova, volta do navegador e abertura em outra aba. No endereço legado de busca ou de todas as escalas, também falta um acionador válido para devolver o foco. (`app/escala/tests/test_o122_etapa2_clique.py:72-84,107-117`, `app/templates/escala/tipos_lista.html:121-129`)

Suíte, fotos, bateria e certificação dos mutantes permanecem [nao verificado] e não foram contabilizadas como bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 06:31 · sessao 8e25ea17ffc1 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suíte, RED e mutantes | onde: app/templates/colaboradores/partials/painel_situacional.html:81

### Entrega

- **V-1.** Gaveta com todas as linhas carregadas em uma página, inclusive durante a chegada dos lotes, com filtro e rolagem. `painel_situacional.html:81`
- **V-2.** Conta e guarda da página inicial preservadas. `painel_situacional.html:82-96`
- **V-3.** Prova exige 30 de 30 antes do lote e 45 de 45 depois, nas duas larguras. As afirmações da inicial permanecem literais. `test_modelo_da_casa.py:132-142`

### Teto conferido

| Arquivo | Linhas adicionadas | Teto |
|---|---:|---:|
| `painel_situacional.html:81` | 1 | 3 |
| `test_modelo_da_casa.py:124` | 15 | 15 |

`git diff --check HEAD` sem ocorrências. Diff entregue na cópia, sem commit. [nao verificado]

### Três defeitos a plantar

Todos em `app/templates/colaboradores/partials/painel_situacional.html:81`. Teste julgador `ModeloDaCasaTest.test_paginacao_e_lote`.

1. **Restaurar a regressão.** Apagar a linha literal:
   ```js
   if(tab.closest('#painel-sit-corpo'))return Math.max(1,tab.querySelectorAll('tr.ps-row').length);
   ```
   Cai a exigência de 30 linhas na gaveta. `test_modelo_da_casa.py:135`

2. **Perder a atualização com a aba oculta.** Mover essa mesma linha para depois de:
   ```js
   if(!tab.getClientRects().length)return ultimaPorPagina;
   ```
   Cai a capacidade inicial com a gaveta fechada. `test_modelo_da_casa.py:135`

3. **Contaminar a página inicial.** Trocar `'#painel-sit-corpo'` por `'#painel-sit-corpo,#painel-aninhado-corpo'`. Cai `self.assertGreater(n,velho)` na inicial. `test_modelo_da_casa.py:140`

Suíte, RED, mutantes e resultado visual [nao verificado], reservados ao julgamento da sessão. [nao verificado]

## 31/12 06:28 · sessao 6c566784ad83 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutante | onde: app/templates/core/partials/_supervisores_script.html:415

- **F-7:** as três linhas voltaram literalmente de `8bb6170c14`, incluindo a restauração da escolha anterior caso a releitura falhe. `app/templates/core/partials/_supervisores_script.html:415`
- **F-8:** roteiro e expectativa originais restaurados palavra por palavra. As demais provas foram preservadas. `app/core/tests/test_smoke_supervisao_campo.py:194,754`

Durante Habilitar, a tela permanece travada, a fila termina antes da gravação e `reler()` descarta respostas antigas. O HTML novo é instalado antes de `desenhar()`, preservando a escolha da pessoa habilitada. `app/templates/core/partials/_supervisores_script.html:172,253,279,286,398,403,424`

**Defeito para plantar:** remover `estado.destinatario = String(feito.supervisor);` na linha 416. Deve cair `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas`, na linha 733 do teste. [nao verificado]

**Teto conferido** por `git diff --numstat 8bb6170c14`.

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 30 | 45 |
| Testes | 117 | 120 | [nao verificado]

Diff entregue somente nos dois arquivos autorizados, sem commit. `git diff --check HEAD` passou. [nao verificado]

RED, mutante e suíte [nao verificado]. [nao verificado]

**Perguntas de lei: 0.**

_9124 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
