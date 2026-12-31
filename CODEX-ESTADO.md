# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 16:15** · publicado em **31/12/2026 16:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 16:15 · sessao 0ffdec7fdbc3 · - · - · origem=Ronald (tmux)

- O botão Resolver está em `app/templates/chamados/partials/_acoes_filtro.html:48–52`. A peça 2 transferiu a fileira para esse partial. Vizinhos em `:14–25` usam fonte de 12px, raio de 8px e altura estimada de 30px.
- O quadro Equipe mantém os seis IDs e o arranjo em duas linhas. A altura estimada é 59px, com medição real [nao verificado]. `app/templates/chamados/painel_gestao.html:133–144`.
- O teste de navegador existente mede altura, disposição, atualização dos seis números e foco, inclusive com conversa aberta. `app/chamados/tests/test_central_filtro.py:123–151`.
- O precedente de borda de 1,5px, fundo branco, azul `#0078d4` e laranja `#FF6B00` encontra-se em `app/templates/base.html:98–105`. O hover azul-claro da casa está em `app/static/css/hasner-ponto.css:369–375`.
- A gaveta comum já publica `drawer:fechou`. A Central pode devolver o foco sem alterá-la, seguindo o precedente de Arquivados. `app/templates/core/_drawer_generico.html:87–100`, `app/templates/chamados/painel_gestao.html:355–363`.
- A L10 admite as setas geométricas, e o aval autoriza expressamente a exceção laranja. As L12 e L13 exigem a foto e autorização visual, ambas previstas no aval. `app/docs/LEIS-UI.md:121–145,203–227`.
- O selo de existência dos símbolos verifica referências, sem fixar a quantidade total. `app/ponto/tests/test_contract_espelho_sem_emoji.py:117–141`. Não identifiquei selo genérico que reprove acrescentar o SVG ou a cor laranja [nao verificado].
- Estimativa visual de produto, sem a integração da gaveta: 13 linhas. Testes visuais e de foco: aproximadamente 20 linhas [nao verificado]. [nao verificado]

## 31/12 16:14 · sessao 44add8da09e9 · - · - · origem=Ronald (tmux)

**Aceite** — 6 linhas de produto estimadas, ou 9 incluindo compatibilidade com placar gravado antigo [nao verificado].

- O cron grava o contexto de `so_placar=True`, incluindo os seis números. `app/core/management/commands/lavrar_badge_navbar.py:40–42,93`; `app/chamados/services/painel.py:307–316`.
- A página inteira já lê o gravado sem filtros, mas aproveita somente Equipe. Acrescentar aceite ao contexto detalhado e ao resumo, aproveitando `lavrado.get('aceite')` ou chamando `placar_aceite` uma vez. Respeitar o retorno antecipado de Mensagens e `so_lista`. `app/chamados/services/painel.py:240–249,451,540`.
- A função custa quatro consultas fixas, mais uma quando existem cobranças recentes e outra quando há usuários vinculados às cobranças. `app/chamados/services/verbos.py:309–362`. Página com gravado completo +0, sem gravado ou com filtro +4–6, troca de lista +0.
- A pílula Cobrar ainda carece de `title`. Acrescentar os seis valores no atributo e substituir o mapa dos IDs antigos por atualização desse atributo no poll. `app/templates/chamados/painel_gestao.html:51–53,283–290`.
- O poll atualmente aceita payload antigo sem `aceite`. Há fixtures reais desse formato, por exemplo `app/chamados/tests/test_central_filtro.py:101–103`. Fallback isolado custa três linhas e +4–6 consultas apenas quando faltar a chave. `app/chamados/views.py:1013–1019`.
- Normalizar empresa malformada preserva a tolerância atual da Central e da lente, evitando introduzir erro na página cheia. `app/chamados/services/painel.py:127`; `app/chamados/views.py:1720`.

**Retirada** — apagar `btn-raiox` em `app/templates/chamados/partials/_acoes_filtro.html:54–58` e callbacks em `app/templates/chamados/painel_gestao.html:573–587`. Preservar a rota `app/chamados/urls.py:28`, o partial `app/templates/chamados/partials/_raiox_lente.html:5,34–36,47` e suas contas em `app/chamados/views.py:1707–1732` para a limpeza futura.

O Raio-X da Folha conserva largura 920 e leitor de aceite. `app/templates/folha/_retrato_barra.html:73–76`; `app/folha/views_retrato.py:587–588`.

**Testes** — `app/chamados/tests/test_central_rapida.py:256–259` exige Raio-X, `test_central_filtro.py:128–129` menciona seletor mas aceita ausência, `test_aceite_placar_vivo.py:13–30` exige os IDs antigos. Acrescentar prova de leitura gravada, empresa, ausência de recálculo HTMX e atualização dos seis números na dica. Estimativa de 30–45 linhas [nao verificado].

Os tetos existentes permanecem sujeitos à verificação de suíte, em especial `app/chamados/tests/test_central_rapida.py:101` (85/65), `app/core/tests/test_selo_performance.py:118,145` (36/54) e `app/chamados/tests/test_selo_teto_placar.py:46` (45). Nenhuma medida executada [nao verificado].

**Integração com peça 3** — preservar supervisor no gate de leitura gravada e na requisição do placar, mas não o repassar a `placar_aceite`. Pontos compartilhados `app/chamados/services/painel.py:198,245–248,451,540`; `app/chamados/views.py:856–884,981–1031`; `app/templates/chamados/painel_gestao.html:260,591`. Backlog a ajustar em `app/docs/BACKLOG.md:3096`.

## 31/12 16:13 · sessao b285764cbba9 · - · - · origem=Ronald (tmux)

**A. Histórico**

- Endereço `/gestao-de-campo/?aba=historico&parcial=1&dia=2026-12-31&q=`. O servidor usa a data local na ausência de `dia` e limita datas futuras. Na casca app acrescenta `app=1`. `app/config/urls.py:41`, `app/core/urls.py:58–61`, `app/core/views_painel_campo.py:27–46`.
- Atalho chama `abrirDrawer('Histórico', this.dataset.abreHistorico, 760)`, sem callback específico. `app/core/views_painel_campo.py:49–63`. Largura efetiva de 1100 px nas duas resoluções pedidas, pelo mínimo aplicado pelo drawer comum. `app/templates/core/_drawer_generico.html:4,21`.
- O drawer busca HTML, insere no corpo, processa HTMX, executa callback quando fornecido e emite `contexto-volta:conteudo`. O listener Campo trata gaveta de supervisor e atualização pendente. `app/templates/core/_drawer_generico.html:25–46`, `app/templates/core/partials/_supervisores_script.html:714–720`.
- Data e busca da lista submetem o formulário e chamam diretamente `abrirDrawer`. Pessoa abre diretamente o detalhe, carregando `dia_lista` e `q_lista`. Voltar abre diretamente o Histórico com esses parâmetros. PDF usa link direto com a data do detalhe. Todos funcionam pela API comum já incluída na Central. `app/templates/core/partials/_painel_campo_historico.html:2–14`, `_painel_campo_abrir.html:1`, `_painel_campo_dia.html:6–12`, `app/core/views_painel_campo.py:45–46,186–192`, `app/templates/core/_btn_pdf.html:34–37`, `app/templates/base.html:406`.
- Só o seletor de data no detalhe chama `campoTrocarDia`, existente exclusivamente na Gestão de campo. Extrair `urlDia` e o ramo geral para include compartilhado, incluído nas duas páginas. Campo conserva o ramo supervisor e delega o `else` ao handler geral capturado antes da redefinição. `app/templates/core/partials/_supervisores_script.html:651,694–701`, `app/templates/core/painel_campo.html:21`.

**B. Foco e conversa**

- O quadro atual contém vários `div` internos. A solução menor preserva a estrutura e acrescenta condicionalmente `role=button`, `tabindex=0`, clique e Enter/Espaço. `app/templates/chamados/painel_gestao.html:133–145`.
- A Central pode marcar a abertura originada no quadro, focar o título com `tabIndex=-1`, acompanhar `contexto-volta:conteudo` e devolver foco em `drawer:fechou`. A marca precisa sobreviver às navegações internas e ao carregamento. Há precedente local em Arquivados. O drawer comum já emite os eventos. `app/templates/chamados/painel_gestao.html:355–363`, `app/templates/core/_drawer_generico.html:44,87–100`.
- O drawer sobrepõe a conversa aberta pelo z-index 10999, contra 500 do fio. O fundo tem z-index 10998. O fio permanece aberto e sua margem de 472 px permanece aplicada até `fecharFio`. `app/templates/core/_drawer_generico.html:3–4`, `app/templates/chamados/painel_gestao.html:176,462,516–520`.

**C. Direito**

- Acrescentar `tem_acao` ao import existente em `app/chamados/views.py:13` e o booleano `tem_acao(request.user, 'ver_gestao_de_campo')` após o retorno HTMX, junto de `pode_abrir_resolver`. `app/chamados/views.py:870–886`.
- As três rotas já perguntam esse direito. Ele equivale atualmente a `gerir_usuarios`. Superusuário ativo passa, usuário ativo comum depende da permissão Django. Staff sozinho ou vínculo Campo sozinho não satisfaz esse codename. `app/core/views_painel_campo.py:94,183,198`, `app/colaboradores/mixins.py:330,348–364`. Direitos reais da conta 911 [nao verificado].
- Provas existentes de navegação, busca, dia, PDF e dia do supervisor em `app/core/tests/test_smoke_painel_campo.py:65–114,133–207`. Provas das portas em `app/core/tests/test_painel_campo.py:634–644`.

## 31/12 16:13 · sessao f51ac6528063 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: registro e dossie | onde: app/templates/chamados/painel_gestao.html:133

(1) VERDE. Reutiliza a rota, o título e a largura solicitada de 760 px do Histórico. app/core/views_painel_campo.py:40; app/templates/core/painel_campo.html:27.
- Obs. 1. A largura efetiva é regulada pela gaveta comum. Preservar essa medida e conferir o foco. app/templates/core/_drawer_generico.html:13.
(2) VERDE. A diferença entre os universos está expressamente autorizada pelo aval. A conta atual permanece. app/chamados/services/painel.py:293; app/docs/LEIS-UI.md:12.
(3) VERDE. O ramo geral de campoTrocarDia pode ser compartilhado. [nao verificado]
- Obs. 2. Preservar o ramo próprio do supervisor, a busca, a volta e o PDF. app/templates/core/partials/_supervisores_script.html:694; app/templates/core/partials/_painel_campo_dia.html:6.
(4) VERDE. O direito exigido é ver_gestao_de_campo, conforme a decisão EQUIPE (a). app/core/views_painel_campo.py:94; app/docs/PROMPTS.md:4651.
- Obs. 3. A situação atual da conta 911 em produção fica [nao verificado].
(5) VERDE. A retirada do botão está autorizada e a função do aceite permanece compartilhada com a Folha. app/folha/views_retrato.py:588.
- Obs. 4. Aproveitar o placar gravado quando disponível e preservar o recorte por empresa na atualização. app/chamados/services/painel.py:314; app/templates/chamados/painel_gestao.html:351.
- Obs. 5. A página antiga ainda referencia o callback do Raio-X. Sua retirada completa fica abrangida pela emenda à L-111. app/templates/chamados/partials/_raiox_lente.html:5; app/docs/LEIS.md:139.
(6) VERDE. A mudança de aparência foi expressamente autorizada. app/docs/LEIS-UI.md:203; app/docs/LEIS-UI.md:216.
- Obs. 6. Preservar a exigência de título do SVG e o currentColor da engrenagem. A exceção de cor é somente da seta. app/docs/LEIS-UI.md:121.

SÓ REGISTRADO — As futuras contas do Histórico e a retirada definitiva da gaveta antiga ficam nas letras (c) e (d). app/docs/BACKLOG.md:3096.
EMENDA — Os cortes anteriores conferidos são compatíveis com as alterações pontuais autorizadas. app/docs/CORTES.md:2357,3864,3885,3961,4035,4491,4580,4739.
- Obs. 7. Os anexos foram fornecidos no pedido, mas não existem como arquivos na cópia. O registro local do aval da peça 3 e do novo aval fica [nao verificado].
ENTRADA — Compatível com as cinco perguntas, considerada a autorização expressa para a mudança de tela. CLAUDE.md:255.
VEZ — Compatível com a construção dependente e o pouso sem segurar comboio. .claude/skills/raias-e-pouso/SKILL.md:42.
TETO — 50 linhas de produto, 100 de teste e uma volta, conforme x_1_aval.txt:16, no anexo. Compatível com CLAUDE.md:277. [nao verificado]
RITO — RED, provas nas duas cascas, suite certificada e merge/deploy num ato respeitam as regras. .claude/skills/front-ui/SKILL.md:15; .claude/skills/raias-e-pouso/SKILL.md:42.
CONTRADIÇÃO INTERNA — Nenhuma encontrada entre os seis itens do aval fornecido. x_1_aval.txt:6-11, no anexo.

## 31/12 16:12 · sessao ad5971ec40a4 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, suíte e mutantes | onde: app/ponto/tests/test_smoke_gaveta_ausencia.py:108

Diff entregue na cópia, sem commit. A cura e as provas estão escritas. A certificação permanece pendente. [nao verificado]

### G-1 a G-13

| Item | Entrega | Onde |
|---|---|---|
| G-1 | Moldura exclusiva da ausência, sem padding e com cantos esquerdos de 12 px. | `app/static/css/hasner-ponto.css:408` |
| G-2 | Título Ausência nas duas origens. | `app/templates/core/_drawer_generico.html:35`, `app/templates/ponto/ausencias.html:205` |
| G-3 | Raiz contém as três guias e o pé. Descrição longa passa a rolar dentro de Esta ausência. | `app/templates/ponto/partials/painel_ausencia.html:23`, `:93`, `:216`, `:301` |
| G-4 | Cabeçalho compartilhado com decisões à direita e quebra de linha. | `app/static/css/hasner-ponto.css:416` |
| G-5 | Botões `hx-btn`, letra 13 e cores autorizadas. | `app/static/css/hasner-ponto.css:419` |
| G-6 | Aguardando o documento ocupa o lugar do Aprovar. | `app/templates/ponto/partials/painel_ausencia.html:37` |
| G-7 | Horas na parte presa, associadas ao formulário de aprovação. | `app/templates/ponto/partials/painel_ausencia.html:52` |
| G-8 | Pé condicionado a Reverter ou Salvar periodo. | `app/templates/ponto/partials/painel_ausencia.html:320` |
| G-9 | Âncora de volta na raiz. | `app/templates/ponto/partials/painel_ausencia.html:23` |
| G-10 | Linha recebe foco e abre com Enter. | `app/templates/ponto/ausencias.html:119` |
| G-11 | Guardas, destinos e campos preservados por inspeção do diff. | `app/templates/ponto/partials/painel_ausencia.html:26`, `:52`, `:328`, `:345` |
| G-12 | Provas escritas para as duas cascas, duas resoluções e POSTs reais. | `app/ponto/tests/test_smoke_gaveta_ausencia.py:23`, `:43`, `:108` |
| G-13 | Posição dos botões e SHA-256 dos dois partials compartilhados. | `app/ponto/tests/test_drawer_ausencia_no_molde.py:224` |

### Teto

| Grupo | Inserções brutas | Remoções | Realocadas sem alteração | Entradas computadas |
|---|---:|---:|---:|---:|
| Produto | 62 | 42 | 26 | **36/55** |
| Testes | 120 | 4 | 0 | **120/120** | [nao verificado]

O teste novo contém 111 linhas. O teto considera somente entradas, conforme o brief. Contagem obtida por `git diff --numstat HEAD` e pelo arquivo novo. [nao verificado]

### Oito defeitos para plantar

Todos têm como alvo `SmokeGavetaAusenciaTest.test_base_grande`, em `app/ponto/tests/test_smoke_gaveta_ausencia.py:108`.

| Nº | Trecho literal e troca | Asserção que deve cair |
|---|---|---|
| 1 | `padding: 0 !important` → `padding: 16px !important` (`app/static/css/hasner-ponto.css:413`) | Moldura, linha 26 |
| 2 | Retirar `#drawer-geral-backdrop[style*="display: block"] +` do seletor da linha 408 (`app/static/css/hasner-ponto.css:408`) | Forma desligada após X, linha 56 |
| 3 | Mover o fechamento final da raiz para antes de `<div id="aba-historico"` (`app/templates/ponto/partials/painel_ausencia.html:216`) | Ancestralidade das guias, linha 37 |
| 4 | `background: var(--hx-success-text)` → `background: var(--hp-blue)` (`app/static/css/hasner-ponto.css:420`) | Cor do Aprovar, linha 31 |
| 5 | `{% if a.pode_aprovar %}` → `{% if a.esta_aberta %}` (`app/templates/ponto/partials/painel_ausencia.html:28`) | Ausência sem documento, linha 67 |
| 6 | Retirar `form="ausencia-aprovar-{{ a.pk }}"` da hora inicial (`app/templates/ponto/partials/painel_ausencia.html:55`) | Associação das horas, linha 64 |
| 7 | Retirar o `if` externo do pé e seu fechamento correspondente (`app/templates/ponto/partials/painel_ausencia.html:320`) | Pé vazio, linha 41 |
| 8 | Retirar `data-volta-ancora` da raiz (`app/templates/ponto/partials/painel_ausencia.html:23`) | Âncora de Reverter, linha 69 |

Queda efetiva dos oito mutantes [nao verificado].

### Verificações pendentes

- RED, suíte, navegador, POSTs efetivamente gravados e mutantes [nao verificado]. [nao verificado]
- Hover real, ordem completa de Tab e abertura direta pelo GPS [nao verificado].
- Sintaxe JS pelo Node, indisponível na cópia, e fotos de antes/depois [nao verificado].

A análise sintática Python passou nos dois arquivos de teste. O recorte C6 continua encontrando os dois formulários em `app/folha/tests/test_os6_botao_do_dia_c6.py:349`.

**PERGUNTAS DE LEI: 0**

## 31/12 16:11 · sessao 8b9d61168a88 · SENHA-ERRADA-MEDE-O-LIMITE · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e Opus verificar | onde: app/core/credenciais.py:79

As cinco decisões estão implementadas na cópia.

| Decisão | Cura | Mutante a plantar | Teste que deve cair | [nao verificado]
|---|---|---|---|
| V-1 | Timeout de 300 ms | Apagar `cursor.execute('SET LOCAL statement_timeout = 300')` | `test_medida_login.py:138,166` |
| V-2 | Expurgo à meia-noite local | Trocar o corte por `timezone.now() - timedelta(days=30)` | `test_command_metricas.py:78` |
| V-3 | Identificador interno nas duas descrições | Trocar `user.pk` por `user.username`, independentemente em cada descrição | `test_medida_login.py:53` |
| V-4 | Supressão de tipo na atribuição | Remover `# type: ignore[assignment]` | Checagem de tipos [nao verificado] |
| V-5 | Acerto dentro dos 30 minutos, sem renovar a espera | Remover `and instante <= esperas[conta]` da condição do acerto | `test_medida_login.py:215` |

**Locais da cura**

- V-1 e V-2: `app/core/credenciais.py:79,96`.
- V-3: `app/core/views.py:74` e `app/core/credenciais.py:584`.
- V-4: `app/inteligencia/management/commands/calcular_metricas.py:25`.
- V-5: `app/inteligencia/calculadores.py:376`.

**Teto:** 180/180 linhas de produto e 250/250 de teste, medidos pelo `git diff --numstat` contra o pai real `88f321421ba68`.

Sintaxe dos seis arquivos conferida e `git diff --check` limpo. Suíte, RED e mutantes [nao verificado]. A prova de V-1 utiliza o timeout real de consulta e a ordem do comando, conforme a alternativa autorizada. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 31/12 16:08 · sessao d946a719d9e8 · UNIFORMES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: restaurar as provas retiradas | onde: app/colaboradores/tests/test_smoke_uniformes.py:160

**Bloqueios**

1. **Prova dos 60 pedidos perdida.** O navegador conferia 60 linhas visíveis, bloco atravessando a posição 50, soma dos `rowspan` igual a 120 e autoria. Agora recebe dois pedidos. A prova de 502 pedidos verifica consultas, ordem e HTML no servidor. O paginador do navegador ficou sem essa testemunha, embora o aval prometa preservar os blocos acima de 50 pedidos. app/colaboradores/tests/test_smoke_uniformes.py:160-179; app/colaboradores/tests/test_uniformes.py:254-286; app/static/js/hasner-table.js:287-304; x_4_aval.txt:6.
2. **Prova de compatibilidade retirada.** O teste excluído em x_2 conferia a entrada pelo endereço legado e a propagação do contexto pelas pílulas e pela gaveta. O novo smoke cobre o formulário e Separar, deixando essas verificações descobertas. app/colaboradores/tests/test_uniformes.py:350-369; app/colaboradores/tests/test_smoke_uniformes_pessoa.py:36-46; x_2_so_a_volta.patch.

**Conferência da volta**

- **Central:** origem preservada no formulário, filtros, limpar, redirecionamento de Separar e recarga. app/templates/colaboradores/uniformes/lista.html:9-11; app/colaboradores/views_uniformes.py:33-36,127-130.
- **Outras telas:** Painel Operacional, Vincular e Central utilizam a origem da página pai. app/templates/core/painel_operacional.html:139; app/templates/colaboradores/vincular.html:29; app/templates/chamados/painel_gestao.html:111; app/colaboradores/views.py:3046.
- **Menu e endereço direto:** sem contexto, sem Voltar. O menu permanece guardado nesta cópia. app/core/templatetags/nav_extras.py:49-51; app/templates/colaboradores/uniformes/lista.html:5-6; app/colaboradores/tests/test_uniformes.py:371-385.
- **Destino externo:** a validação comum rejeita origem externa e utiliza o destino padrão. O redirecionamento de Separar aponta para Uniformes. app/core/respostas.py:51-95,185-192; app/colaboradores/views_uniformes.py:127-130.
- **Consumidores:** único chamador produtivo de `pilula` encontrado em app/colaboradores/views.py:3046. Outros consumidores são testes em app/colaboradores/tests/test_uniformes.py:336,365; app/core/tests/test_pilula_uma_medida.py:100; app/core/tests/test_modelo_da_casa.py:53.
- **Endereço legado:** `?estado=pedido&next=/` continua filtrando pedidos e produzindo Voltar para Início pelo adaptador comum. App/core/respostas.py:32-48; app/colaboradores/views_uniformes.py:33-49. Uso por favoritos externos [nao verificado].

**Os três pontos anteriores**

- W1 corrigido. Retirar `data-volta-repassar` deve derrubar `conferirVolta()` no smoke. app/templates/core/_posicao_volta.html:58-99; app/colaboradores/tests/test_smoke_uniformes_pessoa.py:37.
- W2 corrigido. Fixar novamente a origem em `/` deve derrubar o teste dos diferentes Referers. app/colaboradores/tests/test_uniformes.py:367-369.
- W3 corrigido. O cenário roda a 1366 e 1920 e confere as três peças após Separar, incluindo os botões e o bloco. app/colaboradores/tests/test_smoke_uniformes.py:115; app/colaboradores/tests/test_smoke_uniformes_pessoa.py:40,106-111.
- **375:** conserva app/PWA, foto JPEG redimensionada, ausência de rolagem lateral, botão de 60px, Meus pedidos, confirmação, trilha e aviso único. A classe intermediária herda `Pessoa`. app/colaboradores/tests/test_smoke_uniformes_pessoa.py:48-65,71-119. Execução e mutantes [nao verificado].

**Teto e proibidos**

- Contagem de x_1: produto **54 adições/24 exclusões**, testes **120 adições/31 exclusões**. Dentro do teto de adições. `git diff --numstat` indisponível nesta cópia sem `.git`; conferência contra a base [nao verificado]. [nao verificado]
- Migration, passo, prazo, direito e aviso: nenhuma alteração nesses mecanismos em x_1. app/colaboradores/models.py:1183; app/colaboradores/services/uniformes.py:134-215.
- Separação em massa: ausente; cada formulário aciona seu pedido. app/templates/colaboradores/uniformes/lista.html:29-33.
- Template base, app nativo, service worker, `ponto/`, `folha/` e `escala/`: nenhuma alteração em x_1; confirmação contra a base [nao verificado].
- RED, suíte, fotos antes/depois, nove pedidos reais e aviso de publicação [nao verificado]. [nao verificado]

**Fila (5)**

- Recuperar zebra e hover dos abertos. app/static/css/hasner-ponto.css:478-480.
- Preservar filtros da lista após Separar. app/colaboradores/views_uniformes.py:127-130.
- Eliminar duplicação do envelope nos GETs HTMX. app/templates/core/_filtro_ativos.html:26; app/templates/colaboradores/uniformes/lista.html:11.
- Conferir a reabertura do Painel ao voltar; o smoke remove deliberadamente `painelSitAberto`. app/colaboradores/tests/test_smoke_uniformes_pessoa.py:40.
- Conferir o limite de dois testes pessoais do aval: dois existentes foram alterados e um terceiro foi acrescentado. app/colaboradores/tests/test_uniformes_pessoa.py:52,94,105.

## 31/12 16:02 · sessao 026ab3664811 · SDF-CADASTRO · verificador · origem=Code

RESUMO: verde | fila 9 | proximo: Code executar RED e mutantes, depois leitura final | onde: app/ponto/management/commands/gerar_celulas.py:132

**1. Caminho da marca**

- Trabalho previsto, folga trabalhada e intermitente recebem `sdf=True` quando a escala está marcada. A condição deixou de depender de `trabalha`. `gerar_celulas.py:132-134`
- O leitor consulta o DNA congelado, o cadastro do dia transporta a marca e o motor novo zera a indenização em regime CCT. CLT conserva o cálculo comum. `app/escala/models.py:1511-1522`, `app/ponto/calculador/cadastro.py:88-89`, `app/ponto/calculador/intrajornada.py:40-46,72`
- Geração e regeneração usam o mesmo produtor. `app/ponto/portas/celula.py:364-381,1691-1707`
- Edição manual também. Troca de posto regenera as geradas e conserva o DNA das editadas. Restauração repõe o DNA anterior inteiro. `app/ponto/portas/celula.py:371-372,786-803,1572-1593`
- Plantio registra batida, semeadura publica eventos ou cria batidas de ensaio. Nenhum desses caminhos monta outro DNA. `app/chamados/services/materializacao.py:1753,1880`, `app/chamados/reconciliador.py:1634`, `app/ponto/registro_batida.py:495-502`

**2. Folha atual e divergência**

- Comparações do DNA inteiro detectam a marca nova nas células geradas de hoje e futuras. `app/ponto/management/commands/tripwire_celulas.py:22-33`, `app/ponto/services/vigia_cadastro_futuro.py:88`
- O cron não reescreve DNA existente preenchido. Salvar o cadastro provoca regeneração, carimbos e a cadeia usual de julgamento. `app/ponto/portas/celula.py:374-404,1703-1716`
- A versão continua 2. A impressão dos insumos usa versão e marcos. O espelho lê a ata e o previsto. `gerar_celulas.py:16`, `app/ponto/services/cartorio.py:518`, `app/escala/services/leitor_celula.py:543-560`
- Alteração efetiva nos valores da folha em produção [nao verificado].

**3–5. Compatibilidade, testes e histórico** [nao verificado]

- Escala desmarcada produz DNA idêntico por construção, inclusive na folga. `gerar_celulas.py:104-134`
- Restaurar a condição antiga derruba a igualdade da folga e deixa 40 minutos indenizados nos casos marcados de folga e intermitente. Os seis resultados anteriores foram conservados em 18 subcasos. `app/escala/tests/test_sdf_cadastro.py:63-66`, `app/ponto/tests/test_v3_intrajornada_julgada.py:52-74`
- Desmarcar pode reescrever dias gerados desde a competência anterior. Editados e competências lavradas são protegidos. `app/escala/services/cadastro_tipo.py:462-473`, `app/ponto/portas/celula.py:358-381`
- O próprio teste exige que o dia gerado perca a marca e o editado a conserve. `app/escala/tests/test_sdf_cadastro.py:94-99`
- Execução dos testes, RED e mutantes desta volta [nao verificado]. [nao verificado]

**6. Teto e aval**

- Contagem das adições do `x_1_peca.patch` fornecido: 49/90 de produto e 170/170 de teste. Numstat contra `9ad1e2ef99` [nao verificado], pois a cópia não contém repositório Git.
- O aval limita a volta à troca descrita, mantém os tetos, condiciona a subida à entrada do motor novo e determina a opção (b) se a mesma causa bloquear novamente. Divergência volta ao chat. `x_4_aval.txt:3-4` (anexo).

**Fila**

1. Corrigir a afirmação de que o passado nunca muda. `app/escala/tests/test_sdf_cadastro.py:98`
2. Janela entre subida e migration. `app/escala/migrations/0046_tipoescala_sdf.py:8-11`
3. Migration sem `lock_timeout`. `app/colaboradores/migrations/0066_uniformes.py:21`
4. Caixa ausente no formulário Django pode desmarcar. `app/escala/admin.py:24-27`
5. Completar inventário dos leitores do piso e da lista DP. `app/escala/models.py:658`, `app/relatorios/pendencias.py:141`
6. `DNA_CHAVES` omite `sdf`. `gerar_celulas.py:17`
7. Atualizar ajuda quando entrar o motor novo. `app/templates/escala/wizard_tipo_escala.html:120`
8. Sonda ainda devolve dúvida na folga por classificação incompleta, questão anterior à volta. `app/ponto/management/commands/diff_calculador.py:84`, `app/ponto/calculador/pausa_janela.py:62`
9. Prova direta do DNA desmarcado na folga e da geração pela porta completa. Os testes atuais conferem o produtor e gravam por auxiliar próprio. `app/escala/tests/test_sdf_cadastro.py:42-44,63-66`

## 31/12 16:02 · sessao 41ef4cefed21 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suíte | onde: app/chamados/tests/test_contract_filtros_painel.py:28

- **V-1:** varredura da página inteira, exigindo os oito campos antes de conferir a contagem de quatro disparadores. `test_contract_filtros_painel.py:29-41`
- **V-2:** seleção pelo alvo HTMX ou endereço da lista, independente da posição na página. `test_contract_filtros_painel.py:30`
- **V-3:** contratos 02 a 05 preservados. `test_contract_filtros_painel.py:43-78`

**Teto conferido:** 188/188 linhas de teste. Nesta volta, três inserções, três remoções e zero linhas de produto. `test_contract_filtros_painel.py:28-41` [nao verificado]

**Mutante para o RED** em `app/templates/chamados/painel_gestao.html:147`.

Trocar:

```html
<!-- Toolbar -->
```

Por:

```html
<button hx-get="{% url 'chamados:painel_gestao' %}"
        hx-target="#lista-chamados"
        hx-include="#busca,#f-status,#f-urgencia,#f-colab,#f-empresa,#f-praca,#f-verbo">RED</button>
<!-- Toolbar -->
```

Resultado esperado em `test_01_todo_hx_include_carrega_o_conjunto_completo`:

`hx-include divergente`, com `faltam: #f-modo`. A versão anterior deixa esse disparador escapar. [nao verificado]

Sintaxe conferida. Execução do RED e da suíte reservada ao Code. [nao verificado]

## 31/12 16:01 · sessao 325cdff4327e · UNIFORMES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/templates/colaboradores/uniformes/lista.html:11

**W-1 a W-5**

- **W-1:** origem preservada pelo filtro com `data-volta-repassar`. `app/templates/colaboradores/uniformes/lista.html:11`
- **W-2:** pílula recebe a origem validada pela função comum. `app/colaboradores/views.py:3046`, `app/colaboradores/services/uniformes.py:257`
- **W-3:** percurso pela Central, filtro, Separar, recarga e Voltar incluído nas larguras 1366 e 1920. `app/colaboradores/tests/test_smoke_uniformes.py:115`
- **W-4:** conferência explícita do título Meus pedidos restaurada. `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:60`
- **W-5:** quatro origens cobertas em teste sem navegador. `app/colaboradores/tests/test_uniformes.py:367`

**Teto do acerto inteiro**, medido pelo `git diff --numstat` solicitado.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 54 | 70 |
| Testes | 120 | 120 | [nao verificado]

Para caber no teto, consolidei a prova dos 60 pedidos na conferência server-side de 502 pedidos, incluindo o bloco na divisa de 50 e a igualdade de consultas. `app/colaboradores/tests/test_uniformes.py:254-286`

**Quatro defeitos para plantar**

| Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `data-volta-repassar` (`lista.html:11`) | Remover atributo | `test_caso_origem_nas_duas_cascas_e_larguras` |
| `destino_volta(request, '/', da_pagina_pai=True)` (`views.py:3046`) | `'/'` | `test_pilula_sem_direito_e_barra_igual` |
| `bloco[0].rowspan = len(bloco)` (`views_uniformes.py:75`) | `bloco[0].rowspan = len(bloco) if all(p.estado == 'pedido' for p in bloco) else 1` | `test_caso_origem_nas_duas_cascas_e_larguras` |
| `<h2 id="meus-pedidos">Meus pedidos</h2>` (`meus.html:58`) | `<h2 id="meus-pedidos">Pedidos</h2>` | `test_caso_origem_375_app_e_pwa` |

Diff sem commit. Sintaxe Python conferida. Execução dos smokes, RED, mutantes, suíte e sintaxe JavaScript [nao verificado]. [nao verificado]

## 31/12 16:01 · sessao dc7bb4afdbc4 · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: corrigir os bloqueios antes do pouso | onde: app/core/credenciais.py:78

**BLOQUEIOS**

1. **A medida pode segurar a entrada.** A escrita é síncrona, sem prazo próprio para desistir. Uma espera no banco pode atingir o timeout de 30 segundos do Gunicorn. Reprodução em ambiente de teste pela `/login/`, com indisponibilidade temporária da tabela durante uma entrada válida. app/core/credenciais.py:78–97; app/gunicorn.conf.py:21.

2. **Expurgo mesmo quando a métrica falha.** O comando captura a falha e prossegue para a exclusão. Reprodução pelo cron diário, com falha controlada no cálculo e tentativas vencidas. app/inteligencia/management/commands/calcular_metricas.py:46–69.

3. **Repetição do cálculo perde dados.** Em 04/02 às 04:32, a primeira passada calcula desde 05/01 à meia-noite e apaga registros anteriores às 04:32 daquele dia. Repetir o cron sobrescreve o snapshot com uma janela incompleta. app/core/credenciais.py:100–101; app/inteligencia/management/commands/calcular_metricas.py:39–43; app/inteligencia/metricas.py:47–57.

4. **Sigilo previsto no contrato incompleto.** O site continua gravando o username literal na auditoria, inclusive quando corresponde ao CPF. A troca de senha também. Reprodução por entrada válida seguida de consulta à auditoria por usuário autorizado. app/core/views.py:74; app/core/credenciais.py:586–589; app/templates/core/log_auditoria.html:73.

5. **Conta bloqueada pode entrar na medida durante reativação concorrente.** A autenticação pode recusar enquanto a conta está inativa, mas a consulta posterior encontrá-la ativa e registrar `errada`. Reprodução controlada alternando entrada pelo site e reativação pela ficha da conta. app/core/signals.py:133–135; app/core/credenciais.py:79–85,520–521; app/core/urls.py:109.

**CONFERÊNCIA DAS PORTAS E DA MEDIDA**

- Site preserva mensagem, código e criação da sessão. Aplicativo preserva HTTP 401, os quatro campos de erro e a emissão de tokens. app/core/views.py:61–83; app/api/login_helpers.py:30–35; app/api/views.py:227–247; app/api/views_core.py:206–226.
- Admin mantém a validação anterior de conta de campo. Os ouvintes locais de `user_logged_in` continuam com o mesmo comportamento. app/core/admin.py:144–148; app/core/signals.py:51–90.
- Nenhum receptor local de `user_login_failed` ou backend adicional identificado. Efeitos em dependências externas e delegação de atributos do pedido DRF [nao verificado].
- Acerto acrescenta um INSERT SELECT. Erro acrescenta um SELECT e uma escrita. Há também custo transacional. Tempo efetivo [nao verificado]. app/core/credenciais.py:78–97.
- Tabela ausente deve produzir exceção isolada pelo `atomic` e `engolir`. Schema public é excluído. Banco inteiramente indisponível e transação previamente quebrada [nao verificado]. app/core/credenciais.py:72–85; app/core/observ.py:86–91.
- `engolir` captura `Exception`. A espera pela consulta e eventual falha do próprio registro de erro ficam fora dessa garantia. app/core/observ.py:73–91.
- Caminho normal grava uma linha por autenticação elegível. Código e alias vigente convergem para a mesma conta. Alias desligado e campos vazios ficam fora. app/core/signals.py:101–136; app/api/login_helpers.py:145–152.
- Conta de campo fica excluída pela reserva ou pelo filtro da escrita. Conta inativa fica excluída em execução sem concorrência. app/core/signals.py:108–112; app/core/credenciais.py:79–92.
- Nome com exatamente 11 dígitos segue a normalização anterior do site e aplicativo. Admin conserva o tratamento anterior. app/core/identifiers.py:81–94; app/core/signals.py:101–103.
- Senha certa seguida de recusa cadastral conta como credencial certa. A recusa permanece. app/api/login_helpers.py:152–178; app/core/tests/test_medida_login.py:103–107.
- Troca de senha usa `check_password`. Diagnóstico de credencial chama `authenticate` sem pedido. Ambos ficam fora da medida. app/core/views.py:303; app/api/views_core.py:1209; app/colaboradores/management/commands/diagnostico_login.py:57.

**MÉTRICA, PRAZO E MIGRATION**

- Caso 1 — dez erros em 59 minutos, seguidos de acerto. Uma conta no numerador e um acerto posterior. app/inteligencia/calculadores.py:374–383.
- Caso 2 — dez erros distribuídos por 61 minutos. Zero contas no numerador. app/inteligencia/calculadores.py:378–381.
- Caso 3 — dez erros em 60 minutos atravessando meia-noite. Uma conta no numerador. Com outra conta por dia na mesma origem, máximo diário de duas contas. app/core/tests/test_medida_login.py:202–211; app/inteligencia/calculadores.py:373–383.
- O número indica quantas contas atingiram o patamar. O impacto real nos dados históricos continua [nao verificado].
- A partir de 04/02 não grava. Cron declarado diariamente às 04:32, inclusive para tenants inativos, com isolamento de exceções entre clientes. app/core/credenciais.py:64–77; app/config/crons.py:460; app/tenants/cron.py:19–31.
- Migration exclusivamente `CreateModel`, reversível, índice de 28 caracteres, sem alteração de tabela antiga. app/core/migrations/0020_medida_de_entrada.py:4–21.
- Inventário pessoal e escritor declarados. Execução dos selos [nao verificado]. bin/sombra_regras_pessoais.py:187–200; app/core/portas.py:89,477.

**FILA**

1. HMAC não tem inversão direta, mas permite conferir hipóteses com a chave. O `conta_id` identifica a pessoa por ligação. Chave efetiva e acesso aos dados [nao verificado]. app/core/credenciais.py:67–68; app/colaboradores/models.py:353.
2. Não identifiquei tela específica da tabela. Backups incluem o schema inteiro e podem conservar registros após o expurgo. scripts/backup_tenant.sh:4–17.
3. Acerto posterior pode ocorrer horas depois do décimo erro. A métrica ainda não distingue quem sofreria a espera proposta de 30 minutos. app/inteligencia/calculadores.py:380–383.
4. Testes novos têm relógio congelado. O teste de tenants simula outro schema sobre o mesmo banco. Faltam provas de concorrência, empresas distintas, trava e ausência real da tabela. app/core/tests/test_medida_login.py:28,109–155; app/inteligencia/tests/test_command_metricas.py:78–95.
5. **Teto:** pelo patch fornecido, 179 linhas de produto e 236 de teste, dentro de 180/250. A cópia não possui metadados Git acessíveis. Numstat contra o pai, quantidade de voltas, data efetiva de início e execução dos testes [nao verificado]. [nao verificado]

## 31/12 15:56 · sessao 427c170deaaf · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED e navegador | onde: app/colaboradores/tests/test_vincular_ui_filtros.py:259

**Decisões cumpridas**

- V-1. Pessoas 32 a 36 incluídas na atualização para A DEFINIR. `app/colaboradores/tests/test_vincular_ui_filtros.py:259`
- V-2. Expectativas ajustadas para **35, 35, 30, 30, 10, 30**. `app/colaboradores/tests/test_vincular_ui_filtros.py:289`
- V-3. Fixture, demais testes, larguras e asserções preservados pelo diff de duas linhas. `app/colaboradores/tests/test_vincular_ui_filtros.py:29,259,283,289`

**Conta à mão**

| Passo | Sem posto | Pessoas exibidas |
|---|---:|---|
| Inicial | 35 | 00–24 |
| Praça + Posto | 35 | 00–24 |
| Empresa Alfa | 30 | 00–24 |
| Página 2 | 30 | 25–29 |
| Busca Pessoa 0 | 10 | 00–09 |
| Voltar | 30 | 25–29 |

Fundamento da conta em `app/colaboradores/tests/test_vincular_ui_filtros.py:37-43,242-246,259,288-290` e `app/colaboradores/views.py:124-139`.

**Teto**

Conferido com o `git diff --numstat` solicitado.

- Testes acumulados: 2 + 9 + 84 + 5 = **100/100**. [nao verificado]
- Nesta volta: 2 adições, 2 remoções, produto **0**. `app/colaboradores/tests/test_vincular_ui_filtros.py:259,289`

**Mutante proposto para o RED**

Em `app/core/filtro.py:198`, trocar:

```python
if filtro.get(campo) and not _pertence(ler_campo[campo](x), filtro[campo]):
```

por:

```python
if filtro.get(campo) and not (campo == 'empresa_id' and filtro.get('praca') and filtro.get('posto')) and not _pertence(ler_campo[campo](x), filtro[campo]):
```

RED previsto em `test_barra_e_tabela_no_navegador`, terceiro passo. A pílula apresentaria 35 em vez de 30. `app/colaboradores/tests/test_vincular_ui_filtros.py:258,290`

Execução do RED, mutante, suíte e navegador [nao verificado]. [nao verificado]

## 31/12 15:56 · sessao 7c193c9bf8d0 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: cabe | estimativa P45/55 e T116/120 | proximo: RED da gaveta e da rolagem | onde: app/templates/ponto/partials/painel_ausencia.html:23

**1. Censo das aberturas**

Referências desta seção relativas a `app/templates/`, salvo caminho explícito.

- **Ausências:** clique na linha, endereço `?registro=`, retorno de edição e `_abrir_volta`. Todos chegam ao mesmo partial. Existe ainda a coluna antiga, quando falta a gaveta comum. `ponto/ausencias.html:116-119,173-219`.
- **Folha:** Decidir ausência abre pela função comum, com `somente_decisao=1`. `folha/_retrato_o_que_fazer.html:78`, `app/chamados/services/tarefa_do_dia.py:964-966`.
- **Resolver:** gaveta própria, com formulários de decisão próprios. Não entrega o partial de ausência. `chamados/partials/_resolver_pessoa.html:165-188`, `app/chamados/services/resolver_caso.py:275-278`.
- **Histórico:** guia interna mostra anexos e leva à página anual. Esta volta à lista. `ponto/partials/painel_ausencia.html:182-265`, `ponto/historico_atestados.html:50-52`.
- **Endereço direto:** `/ponto/ausencias/<id>/painel/` entrega o partial solto, sem moldura. Calendário e chamados também chegam pela lista com `registro`. `app/ponto/urls.py:77`, `app/ponto/views.py:2105-2143`, `colaboradores/partials/_calendario_grade.html:110,156`, `app/ponto/services/ausencia.py:1014`.

**Demais chamadores de `abrirDrawer`, todos de outros conteúdos:**

- Chamados: Raio-X, arquivados, lote e HE. `chamados/painel_gestao.html:15,122,357,586`, `chamados/partials/_raiox_lente.html:5`, `_busca_arquivados.html:75`, `chamados/meu_atendimento.html:45`.
- Resolver pessoal: `chamados/resolver.html:148`, `chamados/partials/_resolver_pessoa.html:41,51,68,121`, `_js_resolver.html:318`, `_js_resolver_gaveta.html:330`.
- Escalas, holerites e férias: `escala/tipos_lista.html:105`, `holerite/historico_lotes.html:7`, `holerite/lista_dp.html:12`, `holerite/_quadrinho_celula.html:17`, `ferias/lista.html:81`.
- Ficha, posto, vínculo e diagnóstico: `core/_drawer_generico.html:128`, `colaboradores/partials/_lista_tabela.html:17`, `painel_posto.html:61`, `_gaveta_posto_script.html:31`, `_ps_linha.html:4`, `pendencias_disputa.html:10`, `colaboradores/vincular.html:124`, `beneficios_lista.html:86`.
- Uniformes e plantão: `colaboradores/uniformes/lista.html:20,44`, `ponto/partials/_troca_de_plantao_botao.html:3`.
- Supervisão, histórico e contas: `core/partials/_supervisores_script.html:584,700`, `_painel_campo_abrir.html:1`, `_painel_campo_dia.html:6`, `_painel_campo_historico.html:3`, `core/painel_campo.html:27`, `core/config/contas_setores.html:220`.
- Folha, demais conteúdos: `folha/_gestao_lista.html:36`, `_gestao_colunas.html:18`, `_retrato_lista.html:61`, `_retrato_raiox.html:70`, `_retrato_barra.html:75`, `folha/index.html:16,37`, `folha/gestao.html:56`.

**Escritores diretos da moldura:**

- GPS abre, escreve título e substitui corpo sem chamar `abrirDrawer`. Três sítios: `app/static/js/geo-colab-map.js:33-50`, `chamados/fio_colaborador.html:311-318`, `chamados/painel_gestao.html:531-538`.
- Título também é escrito por Quem usa e Contas e setores. `escala/tipos_lista.html:105-111`, `core/config/contas_setores.html:140-143`.
- Corpo atualizado diretamente: `chamados/partials/_meus_arquivados.html:62`, `_js_resolver.html:56,181,351,360`, `core/partials/_supervisores_script.html:597-608`, `colaboradores/vincular.html:143,147,191`.
- Corpo como alvo HTMX: `holerite/_lote_drawer.html:19`, `core/config/_contas_setores_conta.html:6`, `_contas_setores_modulo.html:14`, `ponto/partials/_troca_de_plantao.html:46`, `colaboradores/uniformes/_pecas.html:4,6,18`, `_pedir.html:4,9,15`. Nenhum desses é ausência.

**2. Cabeçalho compartilhado**

- Dois leitores: ficha passa `contador=total_batidas`, `contador_rotulo='batidas'` e contexto herdado. Ausência passa colaborador, escala e os quatro campos do distintivo. `app/templates/colaboradores/partials/painel_colaborador.html:8`, `app/templates/ponto/partials/painel_ausencia.html:24`.
- Escolha: envolver o include atual e as decisões num contêiner flexível exclusivo da ausência. Ações à direita, com quebra de linha. Custo zero no cabeçalho comum e na ficha. Alternativa possível: include condicional dentro do cabeçalho, antes do fechamento da primeira linha. `app/templates/colaboradores/partials/_cabecalho_drawer.html:17-35`.

**3. Forma nova desligada por padrão**

- Escolho **CSS `:has()` para a forma**, condicionado à presença de `data-aus-painel` diretamente no corpo e ao backdrop aberto. A marca já existe. `app/templates/ponto/partials/painel_ausencia.html:23`, `app/static/css/hasner-ponto.css:295`.
- Classe posta por JS exigiria retirada explícita no abrir, no fechar e nos escritores diretos. Há três aberturas GPS que escapam dessa função. `app/templates/core/_drawer_generico.html:13-34,87-93`, `app/static/js/geo-colab-map.js:33-44`.
- Fechar desliga o seletor pelo backdrop oculto. Abrir novamente retira a marca ao substituir o conteúdo por Carregando. GPS substitui todo o corpo, retirando a marca. `_drawer_generico.html:19,24,34,89`, `app/static/js/geo-colab-map.js:36-44`.
- Ressalva: `htmlPronto` conserva o corpo anterior até a microtarefa. Limpar sincronamente somente o conteúdo anterior de ausência. Proteger também contra resposta pendente de ausência que chegue depois de um GPS direto, verificando se o corpo de carregamento ainda pertence à abertura. `_drawer_generico.html:14-34`.
- Título real: após inserir o HTML, detectar a marca e escrever **Ausência** no título. No clique ainda aparece o título recebido do chamador. CSS puro poderia trocar apenas sua apresentação visual. `_drawer_generico.html:18,34`.
- Essa escolha altera o script comum e, portanto, os bytes da página que o inclui. A opção desligada autorizada pelo aval permite esse acréscimo. Comparar bytes dos partials alheios, marcação comum e comportamento efetivo. O diff do script deve conter somente a opção e suas guardas. `_drawer_generico.html:11-53`.

**4. Preso no alto**

- Hoje o aside tem `overflow-y:auto`, corpo tem `flex:1` com 16 px de padding e as guias têm overflow próprio. `_drawer_generico.html:4-9`, `app/templates/ponto/partials/painel_ausencia.html:23,61,182,267`.
- **Achado:** o fechamento da linha 180 encerra a raiz antes de Histórico, Auditoria e pé. Esses três são irmãos da raiz. Mover esse fechamento para depois da linha 353 custa zero entradas. `app/templates/ponto/partials/painel_ausencia.html:178-182,267,286-353`.
- Nas duas resoluções a largura calculada é 1100 px. Alturas externas 950 e 650. Descontando título estimado em 45–47 px e padding vertical de 32 px, sobram aproximadamente 871–873 e 571–573 px. Medidas efetivas [nao verificado]. `_drawer_generico.html:4-9,21-22`.
- A raiz ocupa 100% desse corpo e os irmãos acrescentam altura. Portanto o aside pode rolar. No Histórico e Auditoria falta inclusive o pai flex correto. `painel_ausencia.html:23,180-182,267,286`.
- Cura: aside com radius `12px 0 0 12px` e overflow oculto, título sem encolher, corpo sem padding e com `min-height:0`. Raiz contendo as três guias e pé. Cabeçalho sem encolher e guias com altura flexível. Sobram cerca de 903–905 e 603–605 px antes dos blocos fixos [nao verificado].
- Nessa forma o cabeçalho fica preso pelo flex. O título conserva `sticky;top:0` e o pé `sticky;bottom:0`. Se fosse mantida a rolagem externa, o top do cabeçalho teria de ser a altura efetiva da barra, cerca de 47 px. `_drawer_generico.html:5`, `painel_ausencia.html:286`.

**5. Decisões por estado**

| Estado | Alto | Pé | Fonte |
|---|---|---|---|
| Aguardando decisão | Aprovar e Rejeitar | Some | `painel_ausencia.html:320-352` |
| Aguardando documento | Aguardando o documento e Rejeitar | Some | `painel_ausencia.html:338-352` |
| Parte do dia aberta | Duas horas, Aprovar e Rejeitar | Some | `painel_ausencia.html:325-350` |
| Vários dias | Aprovar (N dias) e Rejeitar | Some | `painel_ausencia.html:335-350` |
| Aprovada parcial | — | Salvar periodo, duas horas obrigatórias | `painel_ausencia.html:310-319` |
| Rejeitada | — | Motivo obrigatório e Reverter rejeição | `painel_ausencia.html:293-308` |
| Aprovada integral | — | Some | `painel_ausencia.html:293-320` |
| Sem direito de decidir | — | Condições atuais por status | `painel_ausencia.html:293-320` |
| somente_decisao | Mesmas decisões permitidas | Mesmas condições | `app/ponto/views.py:2125-2126` |

A condição é o estado, não a simples existência do documento. `app/ponto/models.py:742-751`. Reverter e Salvar periodo hoje têm guardas de status no template e de permissão na porta. Preservar esse comportamento. `app/ponto/views.py:2792,2897`.

**6. Parte do dia e volta**

- Manter um único formulário de Aprovar, com CSRF, URL usando `raiz.pk` e ID próprio. Duas horas externas associadas pelo atributo `form=`, em linha de largura inteira. Colocar as horas antes dos botões na ordem do teclado. Rejeitar continua formulário irmão. `painel_ausencia.html:323-350`.
- Subir `id="ausencia-acoes-{{ a.pk }}" data-volta-ancora` para a raiz permanente. Reverter precisa encontrar esse ancestral mesmo quando seu pé desaparecer após a decisão. `painel_ausencia.html:23,286,294-296`.
- O leitor usa `closest`, ID, posições das guias e reabertura por `_abrir_volta`. Só Reverter possui hoje o campo explícito `contexto_volta` entre essas ações. `app/templates/core/_posicao_volta.html:54-95,109-132`, `app/templates/ponto/ausencias.html:189-193`.

**7. Quem cobra o lugar e a forma**

- `app/ponto/tests/test_drawer_ausencia_no_molde.py:79-113,156-232`: trocar a prova de rodapé, conferir pé condicional e ancestralidade das guias. Manter URLs, campos, cabeçalho compartilhado e allowlist quando usadas apenas classes existentes.
- `app/folha/tests/test_os6_botao_do_dia_c6.py:349-364`: adaptar somente a extração do bloco se seu delimitador mudar. Preservar permissões e dois POSTs.
- `app/chamados/tests/test_e3_r3_c11_sem_banco.py:338-374`: manter literais dos formulários e guarda de edição. `app/colaboradores/tests/test_volta_calendario_drawer.py:21-68`: manter três argumentos, processamento HTMX e retorno ao Espelho.
- Outros contratos: edição `app/core/tests/test_smoke_clique_ausencia_efeito.py:33-65`, resposta atrasada `test_smoke_drawer_resposta_atrasada.py:61-98`, título sticky `test_smoke_clique_feriado_vira_trabalho.py:588-612`, ficha `app/colaboradores/tests/test_retrato_no_drawer.py:169-192`.
- Retratos `_antes` são da barra, sem esta gaveta. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:48,510-535`. Golden específico e teto individual por template [nao verificado]. Painel atual tem 353 linhas.

**8. Estilo**

- `.hx-btn` já oferece ícone lateral, gap e letra 12,5. Usar `--hx-fs-base` de 13. O submit global impõe azul inclusive no hover, exigindo sobrescrita escopada à ausência. `app/static/css/hasner-ponto.css:8-14,351-405`.
- Branco sobre `--hx-success` (#16a34a) dá **3,30:1**, insuficiente. `--hx-success-text` (#166534) dá **7,13:1**. Vermelho `--hx-danger-text` (#991b1b) sobre branco dá **8,31:1**. Escolho esses tokens. `app/static/css/hasner-ponto.css:11-12`.

**9. Teto estimado [nao verificado por diff]**

- Produto: `_drawer_generico.html` +6, `hasner-ponto.css` +16, `painel_ausencia.html` +22, `ausencias.html` +1 para abrir por teclado. Cabeçalho comum +0. Total **45/55**. A linha atual abre somente por `onclick`. `app/templates/ponto/ausencias.html:116-119`.
- Teste: `test_drawer_ausencia_no_molde.py` +34, C6 +4, C11 +0, volta calendário +0, prova de navegador nova +70, comparação da ficha +8. Total **116/120**. Sem necessidade estimada de corte. [nao verificado]

**10. RED, navegador e oito defeitos**

- Provar nas duas cascas HTML `base.html` e `base_app.html`, ambas com a moldura. Ausências fixa a primeira. Folha Gestão usa casca variável. `app/templates/base.html:406`, `base_app.html:154`, `ponto/ausencias.html:1`, `folha/gestao.html:1`, `app/core/context_processors.py:200-216`.
- `saas_core` não serve esta tela: `app/config/urls_core.py:4-7`, `app/config/urls.py:28-36`. Usar o mecanismo de teste das duas cascas de `app/core/tests/test_smoke_drawer_resposta_atrasada.py:113-142`, em ambas as resoluções.
- RED e defeitos plantados: (1) devolver padding/radius antigo, (2) vazar forma para ficha ou GPS, (3) deixar cabeçalho rolar, (4) letra 10 ou verde sem contraste, (5) Aprovar sem documento exigido, (6) desassociar as horas do formulário, (7) renderizar pé vazio, (8) quebrar somente_decisao, URL ou âncora. Coberturas propostas sobre `painel_ausencia.html:23,286-353` e `_drawer_generico.html:13-53`. [nao verificado]
- Executar POSTs reais em dados de teste, Tab/Enter, X, Esc, clique fora e troca de guia. Fotos antes/depois e prova antes do pouso. `.claude/skills/front-ui/SKILL.md:15-17`. Execução [nao verificado].

**11. Riscos em ordem**

1. Horas perdidas no POST, ou formulário associado à ausência errada. `painel_ausencia.html:323-350`.
2. Resposta atrasada sobre GPS ou ficha. `_drawer_generico.html:14-34`.
3. Guia inacessível a 650 px, especialmente com descrição longa. `painel_ausencia.html:57,180,267`.
4. Retorno de Reverter perdendo âncora. `_posicao_volta.html:87-93`.
5. Regressão de contraste ou vazamento de CSS global. `app/static/css/hasner-ponto.css:377-397`.

A emenda de aparência está autorizada. `app/docs/LEIS-UI.md:203-227`, `app/docs/CORTES.md:693,4545-4567`. O anexo foi lido pelo texto fornecido, pois não existe como arquivo na cópia. Nenhuma alteração ou teste executado.

PERGUNTAS DE LEI: 0

## 31/12 15:55 · sessao 5051e8c65144 · SENHA-ERRADA-MEDE-O-LIMITE · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/signals.py:122

Construção concluída na cópia, dentro do teto. A análise sintática dos 14 arquivos passou. A execução dos testes e a certificação permanecem [nao verificado]. [nao verificado]

### L-1 a L-9

| Lei | Implementação |
|---|---|
| L-1 | Pedido encaminhado pelas três portas ao autenticador comum. `app/api/login_helpers.py:137`, `app/core/views.py:61`, `app/api/views_core.py:207`, `app/api/views.py:228` |
| L-2 | Tabela com referências escalares, HMACs e dois índices. Migration exclusivamente de criação. `app/core/models.py:386`, `app/core/migrations/0020_medida_de_entrada.py:4` |
| L-3 | Classificação e exclusões implementadas. `app/core/signals.py:101`, `app/core/credenciais.py:71` |
| L-4 | Medição posterior à autenticação, protegida por `engolir` e `atomic`. `app/core/signals.py:133`, `app/core/credenciais.py:72` |
| L-5 | Encerramento em 03/02/2027. `app/core/credenciais.py:64` |
| L-6 | Expurgo diário nos tenants, inclusive inativos, após o cálculo. `app/inteligencia/management/commands/calcular_metricas.py:60` |
| L-7 | Métrica registrada, com janela corrida de 60 minutos e detalhe agregado. `app/inteligencia/calculadores.py:359` |
| L-8 | Escritor declarado e marcas inventariadas. `app/core/portas.py:477`, `bin/sombra_regras_pessoais.py:187` |
| L-9 | Dez testes novos com gabaritos explícitos. `app/core/tests/test_medida_login.py:53`, `app/inteligencia/tests/test_command_metricas.py:79` |

A passada diária também calcula a métrica nova nos demais tenants antes do expurgo de cada um. `app/inteligencia/management/commands/calcular_metricas.py:60`

### Teto

Contagem de linhas acrescentadas por `git diff --numstat HEAD`, incluindo os arquivos novos mediante `git diff --no-index --numstat`.

| Categoria | Realizado | Teto |
|---|---:|---:|
| Produto | 179 | 180 |
| Testes | 236 | 250 | [nao verificado]

### Consultas adicionais

Contagem prevista pelo código em `app/core/credenciais.py:71`, com prova escrita em `app/core/tests/test_medida_login.py:166`.

| Caminho | SELECT adicional | Gravação |
|---|---:|---:|
| Credencial certa | 0 | 1 INSERT SELECT |
| Senha errada, conta ativa | 1 | 1 INSERT SELECT |
| Conta desconhecida | 1 | 1 INSERT |
| Conta bloqueada | 1 | 0 |
| Conta de campo identificada pela reserva | 0 | 0 |
| Conta de campo identificada pelo usuário | 0 no acerto, 1 no erro | INSERT SELECT sem linhas |
| Alias desligado, campo vazio, public, período encerrado ou sem pedido | 0 | 0 |

A contagem efetiva em execução, inclusive o custo transacional, permanece [nao verificado].

### Afirmações dos testes existentes [nao verificado]

Nenhuma afirmação foi substituída. A igualdade de consultas sem pedido continua exigida em `app/api/tests/test_login_campos.py:81`.

O gabarito do caso de origem exige três erros, um acerto e uma única conta. `app/core/tests/test_medida_login.py:53`

### Dez defeitos para plantar

Os resultados abaixo são os RED esperados, sujeitos à execução pelo Code.

| Trecho literal | Mutação | Testemunha que deve cair |
|---|---|---|
| `request=request` em `app/core/views.py:61` | Remover o argumento | `test_origem_tres_erros_um_acerto_mesma_conta`, `app/core/tests/test_medida_login.py:53` |
| `username, medir = _resolver_entrada(username)` | `medir = True` | `test_codigo_alias_admin_e_os_dois_kernels`, `app/core/tests/test_medida_login.py:67` |
| `elif conta[1]:` | `else:` | `test_excluidos_e_sem_pedido`, `app/core/tests/test_medida_login.py:81` |
| `'certa' if user else 'errada'` | `'errada'` | `test_certa_antes_da_recusa_por_cadastro`, `app/core/tests/test_medida_login.py:103` |
| `salted_hmac(f'medida-entrada:{schema}:{especie}', valor, algorithm='sha256').hexdigest()` | `valor` | `test_desconhecida_hmac_por_schema_e_sigilo`, `app/core/tests/test_medida_login.py:109` |
| `with transaction.atomic():` em `app/core/credenciais.py:78` | `with transaction.atomic(savepoint=False):` | `test_falha_da_escrita_preserva_erro_sessao_e_transacao`, `app/core/tests/test_medida_login.py:138` |
| `or timezone.localdate(instante) > MEDIDA_DE_ENTRADA_ATE` | Remover a condição | `test_prazo_encerrado`, `app/core/tests/test_medida_login.py:158` |
| `(user.pk, user.is_active) if user else User.objects.filter(username=nome).values_list('pk', 'is_active').first()` | Executar sempre a consulta ao usuário | `test_custo_select_acerto_recusa_e_sem_request`, `app/core/tests/test_medida_login.py:166` |
| `timedelta(hours=1)` em `app/inteligencia/calculadores.py:378` | `timedelta(hours=2)` | `test_janela_corrida_distribuicao_acerto_posterior_e_origem_por_dia`, `app/core/tests/test_medida_login.py:180` |
| `for chave in chaves:` em `app/inteligencia/management/commands/calcular_metricas.py:46` | Inserir o expurgo da passada normal antes do laço | `test_medida_publicada_antes_do_expurgo_e_so_na_passada_normal`, `app/inteligencia/tests/test_command_metricas.py:79` |

**LEI-AKITA** — origem em `app/core/signals.py:122`, testemunha em `app/inteligencia/metricas.py:36`, RED em `app/core/tests/test_medida_login.py:53`. Juízes novos: 0.

PERGUNTAS DE LEI: 0

## 31/12 15:54 · sessao 43c69a0f5c33 · - · - · origem=Ronald (tmux)

**Achado de estrutura:** o terceiro `</div>` de `painel_ausencia.html:178-180` fecha a raiz `data-aus-painel` de `:23`. Histórico (`:182`), Auditoria (`:267`) e rodapé (`:286`) ficam irmãos da raiz. Mover esse fechamento para depois de `:353` custa zero linhas pelo aval. O teste de balanceamento em `test_drawer_ausencia_no_molde.py:208-222` precisa também verificar a hierarquia DOM. [nao verificado]

**Alturas:** gaveta fixa em 950/650 px, largura 1100 px nas duas resoluções (`_drawer_generico.html:4,21-22`). Título aproximadamente 45–47 px, corpo nominal 871–873/571–573 px descontando padding vertical de 32 px. A raiz ocupa 100% e atualmente os irmãos excedem essa altura. Medidas finais de navegador [não verificado].

Escolher CSS `:has()` escopado ao conteúdo e ao backdrop aberto. Ao fechar, o backdrop passa a `display:none` (`_drawer_generico.html:87-93`). Abrir normalmente substitui o conteúdo (`:24,34,50`), assim como GPS (`geo-colab-map.js:40,44`). Atenção à abertura com `htmlPronto`, que mantém o conteúdo anterior até a microtarefa (`:24-34`).

No modo ausência, aplicar radius `12px 0 0 12px`, overflow hidden no aside, flex-shrink zero na barra, padding zero e min-height zero no corpo e guias. Após corrigir a hierarquia, as guias rolam e o cabeçalho fica fixo pelo flex. O pé mantém sticky bottom:0. O título mantém sticky top:0. Se o aside continuar rolando, o cabeçalho precisará de top igual à altura medida da barra.

Título real pode ser atualizado após `corpo.innerHTML = html` (`_drawer_generico.html:34`), a partir da marca. Isso altera a peça comum em todas as páginas, como opção desligada para as demais. CSS-only via pseudo-elemento preserva o script byte a byte, mas mantém o nome textual no DOM. Testar igualdade do partial servido e DOM/comportamento das outras gavetas e limitar o diff da peça comum à opção.

**Estilo:** ambas as cascas carregam `hasner-ponto.css` (`base.html:17,406`, `base_app.html:17,154`). `.hx-btn` é inline-flex, gap6 e 12,5px. `.hx-btn-primary`, `.hx-btn-sm`, `.hx-btn-pdf` existem (`hasner-ponto.css:351-405`). Submit global usa azul `!important` inclusive hover, exigindo cor/borda escopadas. `--hx-fs-base` é 13px. Branco sobre `--hx-success:#16a34a` dá 3,30:1; `--hx-success-text:#166534` dá 7,13:1, e `#15803d` usado em `_cabecalho_drawer.html:43` dá 5,02:1. Vermelho `--hx-danger-text:#991b1b` dá 8,31:1 sobre branco (`hasner-ponto.css:8-14`). 

**Estimativa:** P26–39/55 [não verificado], com CSS 8–12, moldura 2–3, cabeçalho 2–3, painel 4–6, partial de decisão 10–15 entradas alteradas. O fechamento movido e demais linhas intactas não contam.

## 31/12 15:53 · sessao 471a43b0bff0 · - · - · origem=Ronald (tmux)

**Testes e limites** [nao verificado]

- `app/ponto/tests/test_drawer_ausencia_no_molde.py:184-204,223-232`: atualizar a allowlist das variantes de botão e testar localização no alto, além das condições do rodapé. Preservar as provas das três guias e dos formulários.
- `app/folha/tests/test_os6_botao_do_dia_c6.py:349-364`: adaptar a extração do bloco de decisão; manter a renderização das duas permissões e as URLs.
- `app/chamados/tests/test_e3_r3_c11_sem_banco.py:338-374`: conservar `somente_decisao`, a expressão de permissão e os dois formulários. Pode ficar intacto.
- `app/colaboradores/tests/test_volta_calendario_drawer.py:21-68`: preservar a abertura com três argumentos, HTMX e retorno ao Espelho. CSS puro dispensa alteração.
- `app/templates/core/_posicao_volta.html:87-93,120-132`: mover a âncora para a raiz comum preserva o ID e a ancestralidade. `app/templates/ponto/ausencias.html:173-193` reabre o registro pelo contexto.
- `app/core/tests/test_smoke_drawer_resposta_atrasada.py:61-98,111-142`: prova da resposta aposentada e modelo de teste das duas cascas.
- `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:588-612`: protege a sobreposição do título sticky.
- Retratos `_antes` existentes pertencem à barra (`app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:48,510-535`). Manter intactos. Teto específico de linhas por template [não verificado].
- `app/colaboradores/tests/test_retrato_no_drawer.py:97-103,169-192`: modelo de comparação da ficha com somente CSRF normalizado. Congelar referência anterior antes da cura.
- CSS comum já emprega `:has()` (`app/static/css/hasner-ponto.css:295`). Alterá-lo pode modificar o endereço estático com hash (`app/config/settings/saas.py:109-111`). Comparar os bytes do parcial entregue, o script da moldura e o comportamento da gaveta alheia.

Estimativa de teste **110/120** [não verificado]. Lei de aparência autorizada pela frase do aval (`app/docs/LEIS-UI.md:203-227`). Prova de navegador nas duas cascas (`.claude/skills/front-ui/SKILL.md:15-17`).

## 31/12 15:52 · sessao 1981bbb21ff8 · - · - · origem=Ronald (tmux)

Censo concluído e enviado ao agente principal, incluindo chamadas da gaveta, escritas diretas, entradas da ausência, cascas e âncora de retorno. Referências principais em `app/templates/core/_drawer_generico.html:13-53`, `app/templates/ponto/ausencias.html:189-219`, `app/chamados/services/tarefa_do_dia.py:964-966` e `app/core/tests/test_smoke_chromium.py:16-21`.

## 31/12 15:51 · sessao be4a01121800 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registro e dossie | onde: app/docs/LEIS-UI.md:216

- **(1) Verde.** Os 16 px e o título repetido estão confirmados. A mudança de aparência foi expressamente autorizada. `app/templates/core/_drawer_generico.html:9`; `app/docs/LEIS-UI.md:217`.
- **(2) Verde.** Ausências e Folha usam a mesma gaveta. `app/templates/ponto/ausencias.html:205`; `app/templates/folha/_retrato_o_que_fazer.html:78`.
- **Obs. 1.** Há outros abridores diretos além do GPS citado. Incluí-los no censo. `app/templates/chamados/fio_colaborador.html:311`; `app/templates/chamados/painel_gestao.html:567`.
- **(3) Verde.** O cabeçalho é compartilhado com a ficha. `app/templates/colaboradores/partials/painel_colaborador.html:8`.
- **Obs. 2.** O selo de estilo ainda proíbe classes novas. Preservá-lo dentro da solução técnica. `app/ponto/tests/test_drawer_ausencia_no_molde.py:184`.
- **(4) Verde.** Tamanho e cores expressamente pedidos, compatíveis com L12. `app/docs/LEIS-UI.md:203`.
- **(5) Verde.** As condições e os formulários pedidos já existem. `app/templates/ponto/partials/painel_ausencia.html:293`.
- **Obs. 3.** Aprovar sem documento obrigatório continua impedido. O caso de teste precisa respeitar essa condição. `app/ponto/models.py:742`.
- **Obs. 4.** Reverter e Salvar período já aparecem sem guarda de permissão no template, embora as portas exijam edição. Dívida anterior relativa à L4. `app/templates/ponto/partials/painel_ausencia.html:293`; `app/ponto/views.py:2793`; `app/ponto/views.py:2897`.
- **(6) Verde.** Permissões, juiz do período e `somente_decisao` permanecem disponíveis. `app/ponto/views.py:2117`.
- **Obs. 5.** Preservar a âncora de retorno dos formulários deslocados. `app/templates/core/_posicao_volta.html:87`.
- **Obs. 6.** A linha de Ausências hoje abre por `onclick`, sem acesso próprio por teclado. Considerar isso no Pronto. `app/templates/ponto/ausencias.html:116`.
- **SO REGISTRAR — Verde.** A ampliação às demais gavetas fica condicionada à aprovação posterior. Anexo `x_1_aval.txt:12`. [nao verificado]
- **EMENDA — Verde.** Os quatro avais foram localizados e as mudanças estão delimitadas. `app/docs/CORTES.md:693`, `4545`, `4673`, `4703`.
- **ENTRADA — Verde.** Exceção expressa para produto solicitado, seguindo o precedente desta obra. `CLAUDE.md:255`; `app/docs/CORTES.md:4562`.
- **VEZ — Verde.** A alteração de precedência foi expressa e preserva os comboios montados. `app/docs/CORTES.md:4691`, `4719`.
- **CLIQUE — Verde.** Exceção expressa à L-072, com prova anterior nas duas cascas. `app/docs/LEIS.md:101`; anexo `x_1_aval.txt:18`.
- **TETO — Verde.** 55/120, uma volta e retorno ao Ronald se excedido. `CLAUDE.md:277`; anexo `x_1_aval.txt:17`. [nao verificado]
- **Rito — Verde.** Mão única, APROVA-DIFF, certificação e pouso conjunto. `bin/mao_unica.py:26`; `.claude/skills/suite-e-pistas/SKILL.md:47`.
- **Contradições internas:** nenhuma identificada nos itens do anexo.
- **Obs. 7.** Aval novo ausente como arquivo local. Conferido pelo anexo fornecido. Print, impacto real e comportamento no navegador [nao verificado].
- **Obs. 8.** Excedi a janela de leitura em `app/ponto/tests/test_drawer_ausencia_no_molde.py:81`, até a linha 240.

## 31/12 15:48 · sessao 5c6d324dff13 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: recuperar a prova da Empresa no navegador | onde: app/colaboradores/tests/test_vincular_ui_filtros.py:259

**B1 — Prova perdida.** Antes, escolher Empresa reduzia o total de 35 para 30 pessoas. Agora, Praça e Posto já restringem às 30 da primeira empresa, tornando a escolha da Empresa indistinguível na lista e nos contadores. O endereço continua sendo conferido, mas perdeu-se a prova do efeito cumulativo da Empresa no navegador, inclusive a 375. A contagem nova está matematicamente correta. `app/colaboradores/tests/test_vincular_ui_filtros.py:37-43,259,288-290`

**1. A conta.** Lista e oito pílulas usam o mesmo aplicador. Cada pílula substitui somente o filtro do próprio quadro. Os números antecedem a paginação. `app/colaboradores/views.py:124-139`

Refiz três combinações à mão, na ordem das oito pílulas:

- Praça original: 00, 30, 31 → **2,1,1,1,3,0,2,1**.
- Posto Azul: 30, 31 → **1,0,1,1,2,0,2,0**.
- Praça + Azul + Sem escala + Parcial + Revisar: 31 → **1,0,1,1,1,0,1,0**. Há um completo alternativo, a pessoa 30.

Os três resultados conferem com a fixture e as asserções. `app/colaboradores/tests/test_vincular_ui_filtros.py:32-56,149-156`

Vale o posto da ficha. A pessoa 00 tem A DEFINIR na ficha e Azul na escala. O filtro e a coluna Posto leem a ficha, com a apresentação especial da pílula A definir. `app/colaboradores/views.py:68-69,85-86; app/templates/colaboradores/partials/vinculo_row.html:23-29`

**2. Opções.** Todos os colaboradores ativos, inclusive vinculados a posto inativo. Deduplicação por PK, nomes iguais preservados, nome vazio ordenável como texto. `app/colaboradores/views.py:114-124,154-155; app/colaboradores/models.py:221`

**3. Endereços.** Entraram somente `praca` e `posto`. Os sete endereços antigos conservam as provas. Contexto, paginação e recarga carregam os novos campos. Cada select tem um único nome no formulário. `app/colaboradores/views.py:82-107,126-150; app/templates/colaboradores/vincular.html:34-36,83-100,131-134; app/colaboradores/tests/test_vincular_ui_filtros.py:118-137,163-171`

**4. Valores tortos.** Texto, PK inexistente, vírgula e `<script>` resultam em recorte vazio pela comparação textual exata. A opção indisponível usa escape do template e a URL recebe codificação e `escapejs`. `app/core/filtro.py:83-93,165-168,197-199,228-236; app/templates/core/_filtro_posto.html:5; app/templates/core/_filtro_campo_praca.html:5; app/templates/colaboradores/vincular.html:74`

**5. Outras telas.** A alteração depende de dois indicadores exclusivos do Vincular. Os dez hashes anteriores continuam exigidos. Identidade por bytes demonstrável pela leitura, execução [nao verificado]. `app/chamados/tests/test_central_filtro.py:40-59`

**6. Consultas.** Zero consultas adicionais pela leitura. `posto__praca` já está no `select_related`. A prova nova exige seis consultas com 1 e 60 pessoas, fortalecendo a medida de custo. `app/colaboradores/views.py:112-123; app/colaboradores/tests/test_vincular_ui_filtros.py:188-213`

**7. Testes.** Oito combinações, sete endereços, ordem de Tab e saída do recorte escritos. A perda identificada é B1. `app/colaboradores/tests/test_vincular_ui_filtros.py:118-177; app/core/tests/test_modelo_da_casa.py:92-99; app/colaboradores/tests/test_vincular_gaveta.py:211-215`

**8. Teto e Proibido.**

- Produto **14/60**, testes **100/100**, contando as adições do patch fornecido. Conferência independente por Git [nao verificado]. `app/docs/CORTES.md:4660`
- Gravação, recusa e perguntas do painel preservadas pelo diff fornecido. `app/colaboradores/views.py:82-165`
- Escala, posto e folga de pessoas preservados pelo diff de produto. `app/colaboradores/views.py:114-124`
- Aparência das demais telas preservada pelo opt-in. `app/templates/core/_filtro_posto.html:5; app/templates/core/_filtro_campo_praca.html:5`
- Lista e barra imóveis durante a gaveta, com prova após gravar. `app/colaboradores/tests/test_vincular_gaveta.py:70-79`
- Nenhuma alteração em ponto/, folha/ ou migrations no patch apresentado. Integridade do diff completo [nao verificado].

**Fila**

1. Cobrir postos homônimos e nome vazio na fixture. `app/colaboradores/tests/test_vincular_ui_filtros.py:139-169`
2. Cobrir vírgula e `<script>` no teste de valores indisponíveis. `app/colaboradores/tests/test_vincular_ui_filtros.py:179-186`
3. Exercitar a mudança individual dos selects no navegador. Hoje ambos são preenchidos antes do clique na pílula. `app/colaboradores/tests/test_vincular_ui_filtros.py:242`

RED, sete mutantes, suíte e navegador [nao verificado]. [nao verificado]

## 31/12 15:46 · sessao 6a6218eae2dd · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: executar os três testes, mutantes e suíte | onde: app/chamados/services/fio.py:357

1. **Imports corretos.** Todos os usos de `Batida` no explicador têm import local. `app/chamados/services/explicador.py:51,70,83,163,180,188,209`
   - `DisputaSupervisao` e `batidas_apuraveis` também estão cobertos em todas as funções consumidoras. `app/chamados/services/fio.py:142,148,150,154,357,358,444,459,2383,2389,2767,2770`
2. **Caminhos antigos.** A busca em `app/`, incluindo imports com apelidos e mocks, não encontrou consumidores dos três nomes removidos. Os testes encontrados usam as funções consumidoras ou os módulos de origem. `app/chamados/tests/test_conversa_em_lote.py:209`, `app/ponto/tests/test_veredito_view.py:405`
3. **Folga.** A marca é exclusiva do título imediatamente anterior ao formulário de `folga_calendario_id`. A condição de formulário sujo e o texto exibido permanecem iguais. `app/templates/colaboradores/partials/painel_vinculo.html:193-204`, `app/templates/colaboradores/vincular.html:180`
4. **Agenda.** O fragmento entrega modal e script adjacentes. Vínculo e agenda os inserem no `body`. O retrato preserva essa adjacência na gaveta. O seletor encontra o mesmo script. `app/templates/colaboradores/partials/agenda_edit_dia.html:140-142`, `app/templates/colaboradores/partials/agenda_modal.html:220-243`, `app/templates/folha/_retrato_o_que_fazer.html:79-83`
   - O guarda `isConnected` antecede a remoção, sem espera intermediária. Nos caminhos examinados, o pai é um elemento existente. `app/templates/colaboradores/partials/agenda_edit_dia.html:221-227`
5. **Escopo.** O patch fornecido contém somente os três ajustes pedidos, em cinco arquivos. Comparação independente pelo Git [nao verificado].

Nenhuma regressão identificada na leitura. Resultado efetivo das telas e da suíte [nao verificado]. Fila 3 herdada de `x_5_leitura_anterior.md:1`. [nao verificado]

_2624 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
