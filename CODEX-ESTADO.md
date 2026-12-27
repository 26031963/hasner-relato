# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 03:44** · publicado em **27/12/2026 03:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 03:44 · sessao 50d97fa1699b · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 0ecce68905fafb4e694ad0e89282e330cf77359e | proximo: volta 2 | onde: app/templates/core/partials/_supervisores_script.html:212

## BLOQUEIOS

**B3 — A releitura pode criar um botão de posto que não funciona.** Abra a página com `gerir_usuarios`, sem `ver_postos`. Outro administrador vincula sua conta ao setor TI. Ligue um supervisor e aguarde a releitura. Os postos passam a apresentar botões, mas `abrirPainelPosto` continua indefinida, pois seu script não entrou na página inicial.
- Porta e causa: `app/core/views_usuarios.py:191-206`, `app/core/views_painel_campo.py:121`, `app/templates/core/painel_campo.html:14`, `app/templates/core/partials/_supervisores_script.html:212-216,331`.
- RED proposto: ampliar `app/core/tests/test_painel_campo_postos.py:145` com smoke da concessão de permissão entre abertura e releitura, exigindo que o botão abra a gaveta.

**B4 — O Histórico pode apresentar dados anteriores à gravação em curso.** Inicie uma ligação de conta, retenha o POST antes da confirmação e abra Histórico pela barra. Após receber a lista, deixe o POST concluir. O novo supervisor aparece no quadro, mas permanece ausente do Histórico aberto.
- A barra está fora de `raiz.inert`, e o Histórico fica fora das regiões substituídas. `app/templates/core/painel_campo.html:9-11`, `app/templates/core/partials/_supervisores_script.html:167,189-216`, `app/core/atos_de_gestao.py:599-633`.
- RED proposto: ampliar `app/core/tests/test_smoke_supervisao_campo.py:756` com essa ordem, exigindo a atualização da lista aberta ou a indisponibilidade temporária do atalho.

## FILA

- **F1 residual — GESTAO-DE-CAMPO-PAGINA-UNICA:** a releitura substitui o seletor de conta focado e perde o foco durante a criação. `app/templates/core/partials/_supervisores_script.html:214-230`.
- **F2 nova — Cadastro de usuários/RBAC:** o perfil legado `dp_rh` pode descrever uma conta staff sem nenhuma permissão efetiva. A divergência antecede esta obra e o aval preserva o juiz de elegibilidade existente. `app/colaboradores/mixins.py:169-172,315-325`, `app/api/login_helpers.py:88-98`.

## RESPOSTAS 1 A 10

**1. Curas anteriores.**
- B1 curado para a praça, inclusive escolha manual e desaparecimento. A classe de releitura incompleta permanece em B3 e B4. `app/templates/core/partials/_supervisores_script.html:212-219`.
- B2 curado perante `get_perfil`, com leitura em lote para contas livres e ligadas. `app/core/views_supervisao_campo.py:52-65,80-83,117-123`.
- F1 curado no Cancelar, com perda de foco residual em outra sequência. F2 curado para conta livre, ocupada e busca em curso. `app/templates/core/partials/_supervisores_script.html:222-230,318-323`.
- F3 curado com eliminação do atributo. F4 curado por prazo aplicado a cada requisição. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/templates/core/partials/_supervisores_script.html:157`.

**2. Regiões.** Voltam `barra`, `contas-livres`, `pessoas`, `supervisores`, `pracas` e `postos`. `app/templates/core/painel_campo.html:9`, `app/templates/core/partials/_supervisores_quadros.html:29,42,49,70,79`.
- Fora ficam os filtros locais, criação aberta, molde de praça, cabeçalhos e estrutura estática. Listas visíveis, contadores, destino e botões são reconstruídos por `desenhar`. O aviso é atualizado por `dizer`. `app/templates/core/partials/_supervisores_script.html:28-140,144-153,198,220-230`.
- O script condicional da gaveta e o Histórico aberto podem envelhecer, conforme B3 e B4.

**3. Perfil e permissão.** Para objetos recém-carregados, antes e depois, por leitura: superusuário `admin_ti`/0 consultas, um ou vários setores/perfil prioritário/1, cadastro ligado/perfil cadastral/2, staff sem setor/`dp_rh`/2, conta comum/`colaborador`/2. Anônimo/`colaborador`/0, sem teste direto deste último caso. `app/colaboradores/mixins.py:110-172`, `app/core/tests/test_supervisao_campo.py:296-362`.
- A ausência da relação continua tolerada pelo `getattr`. Outras exceções passam a propagar. Dependência comprovada do engolimento dessas exceções [nao verificado].
- Chamadores diretos incluem dashboard, transições e reabertura de chamados, vínculo e troca de escala, além dos leitores de visibilidade. `app/core/views.py:173,352`, `app/chamados/models.py:146`, `app/chamados/services/trilha_reabertura.py:40`, `app/colaboradores/views.py:492`, `app/escala/regua_defesa.py:311`, `app/core/views_ia.py:981`, `app/colaboradores/services/troca_pelo_chat.py:72`, `app/colaboradores/mixins.py:202,240`.

**4. Divergência de perfil.** Sim. Uma conta criada como Supervisão sem setor ativo aparece como `DP / RH (sem setor)`, pois o leitor legado aplica o fallback staff. As permissões efetivas dependem dos grupos e permissões individuais. `app/core/views_usuarios.py:44-59,295-299`, `app/colaboradores/mixins.py:169-172,315-325`. Divergência registrada na fila.

**5. Criação aberta.** Respostas ultrapassadas são descartadas, buscas anteriores invalidadas e contas ocupadas retiradas. Dois cliques durante a gravação encontram `gravando`; concorrência entre contas encontra as restrições de unicidade. `app/templates/core/partials/_supervisores_script.html:166-167,209-269`, `app/colaboradores/services/estrutura.py:403-428`, `app/colaboradores/models.py:684-690`. Permanece a perda de foco da fila.

**6. Prazo.** A tela avisa “Não dá para saber se gravou” e relê o servidor. Se já gravou, apresenta o estado atualizado, sem Desfazer. Se repetir sobre uma leitura ainda antiga, a porta recusa a mudança de dono ou de conta, ou reconhece a mesma ligação. `app/templates/core/partials/_supervisores_script.html:183-199`, `app/colaboradores/services/estrutura.py:234-238,403-428`, `app/core/views_supervisao_campo.py:207-222`. A marcação pode permanecer e passar a oferecer a operação inversa. `app/templates/core/partials/_supervisores_script.html:43,115-119,179`.

**7. Comparação com o laudo anterior.** Mudam as respostas 1, 2, 4, 7, 8, 9 e 10 quanto às curas, perfil compartilhado, propagação de exceções e novos testes. As respostas 3, 5 e 6 conservam sua implementação. B3 e B4 são achados da releitura integral. `app/colaboradores/mixins.py:145-172`, `app/templates/core/partials/_supervisores_script.html:157,212-230,323`, `app/core/tests/test_supervisao_campo.py:296-418`.

**8. Escritores e leitores.** Cadastro escreve grupos e flags; a porta de credenciais escreve `Colaborador.perfil` e `is_staff`. Perfil oficial, competências e Gestão de campo leem esses valores, enquanto RBAC lê permissões efetivas. `app/core/views_usuarios.py:82,204-206,295-299`, `app/core/credenciais.py:126-147`, `app/colaboradores/mixins.py:110-172,315-325`.
- Praça vem dos postos ativos; seleção, regiões, conta escolhida e busca são estados do navegador. A ligação continua escrita exclusivamente pela porta existente. `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:212-269,337-361`, `app/colaboradores/services/estrutura.py:392-447`.

**9. Testes.** Os novos testes medem resultados concretos e crescimento de consultas. Faltam os adversariais B3/B4 e `get_perfil(AnonymousUser())`, pois o teste anônimo atual chama apenas `competencias_do_user`. `app/core/tests/test_supervisao_campo.py:333-354,383-418`.
- Não encontrei filha com `setUpTestData` ou `setUpClass` herdada de classe decorada. O mixin `Quadros` que prepara os dados não é decorado. `app/core/tests/test_supervisao_campo.py:53-64,126-127,519-520`.

**10. Mesma classe dos bloqueios anteriores?** **Sim, B1; não, B2.** O laudo anterior dizia que “a correção da praça não cobre a releitura”. Neste laudo, B3 e B4 demonstram outros componentes dinâmicos que ficam fora dela. `app/templates/core/partials/_supervisores_script.html:212-216`, `app/templates/core/painel_campo.html:14`. O perfil oficial de B2 foi compartilhado. `app/core/views_supervisao_campo.py:64-65`.

## NAO VERIFICADO

- Reprodução executada dos novos REDs. Os bloqueios foram demonstrados por leitura dos caminhos de produção.
- O anexo x_7 informa 22.130 testes verdes e os mutantes recusados. Execução independente [nao verificado]. [nao verificado]
- Tempos comparativos, quantidade de contas livres em produção por perfil, identidade Git e junção final com GAVETA e CENTRAL-DE-ACAO-LISTA [nao verificado].

## 27/12 03:43 · sessao 31f2ebec5b4d · GAVETA-CARREGA-UMA-VEZ-SO · leitura · origem=Code

RESUMO: achado | proximo: RED no navegador e retirada do ouvinte global apos o pouso da GAVETA | onde: app/templates/core/_drawer_generico.html:143

### (1) JA FAZ OU E PRODUCAO?

É defeito da classe de carregamento automático. O ouvinte reprocessa o elemento que acabou de receber a resposta. O x_1 demonstra três GETs por carregamento e o x_2 demonstra repetição em produção. `app/templates/core/_drawer_generico.html:139-145`, anexo `x_1_medida_no_navegador.txt:2-13`.

### (2) QUANTO AFETA?

| Rota | Aberturas | Pedidos | Excedentes | Tempo somado dos excedentes |
|---|---:|---:|---:|---:|
| disponibilidade | 113 | 342 | 229 | 2min15s |
| pendencias_disputa | 105 | 202 | 97 | 28min17s |
| calendario | 492 | 645 | 153 | 3min51s |
| preview_exportacao | 7 | 9 | 2 | [nao verificado] |
| fase_12x36 | 7 | 7 | 0 | 0 |

Fonte: anexo fornecido `x_2_producao.txt:2-6`. Total de 481 pedidos acima das 724 aberturas, com 34min23s de duração somada nas rotas cronometradas. Atribuição integral ao defeito, quantidade de colaboradores distintos e impacto financeiro [nao verificado]. A gaveta nova ainda estava fora do ar na medida.

**Censo dos 13 elementos com `load` na cópia**, todos GET. Caminhos relativos a `app/templates/`.

| Elemento e localização | Alvo | Troca | Pedidos por carregamento |
|---|---|---|---|
| `chamados/partials/_resolver_pessoa.html:158` | próprio div | innerHTML | 3, x_1 |
| `chamados/painel_gestao.html:17` | próprio span | innerHTML | 3 esperados [nao verificado] |
| `colaboradores/partials/painel_situacional.html:319` | próprio div | innerHTML | 98 triplas, 4 únicas, demais no x_2 |
| `colaboradores/partials/painel_situacional.html:323` | próprio div | innerHTML | 33 triplas, 62 únicas, demais no x_2 |
| `core/_painel_grid.html:6` | própria sentinela | outerHTML | 1 por offset esperado |
| `core/_painel_lote.html:8` | própria sentinela | outerHTML | 1 por offset esperado |
| `ponto/fechamento.html:281` | própria linha | outerHTML | 1 por offset esperado |
| `ponto/_fech_lote.html:9` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/painel_situacional.html:306` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/_ps_lote.html:12` | própria linha | outerHTML | 1 por offset esperado |
| `colaboradores/partials/painel_vinculo.html:172-173` | próprio div | outerHTML | 1, confirmado no x_2 |
| `folha/exportar.html:30` | `#preview-box` | innerHTML padrão | 1 esperado |
| `folha/index.html:96-99` | `#preview-exportacao` | innerHTML padrão | 1 esperado |

As seis sentinelas são substituídas e têm `delay:150ms`. A fase substitui o nó por um parcial sem `load`. Os seletores da folha conservam seu nó e carregam mediante empresa selecionada ou mudança. Contagens esperadas sem medição individual [nao verificado]. `app/templates/colaboradores/partials/_fase_12x36.html:3`, vendor HTMX:1.

### (3) SAÍDA EXISTENTE

Cabe obra curta de infraestrutura da interface. Lista ao DP, cadastro, aviso e bateria do motor não eliminam o reprocessamento nem os pedidos excedentes. `CLAUDE.md:261-272`, `app/templates/core/_drawer_generico.html:143-145`.

### (4) DEPENDE DE JUIZ EM OBRA?

Nenhuma dependência de juiz de domínio demonstrada. Existe conflito de arquivo com CENTRAL-DE-ACAO-GAVETA, em curso exclusivamente para pousar. Ela modificou `abrirDrawer` e `fecharDrawer`; a LISTA e HE-GAVETA-CABECALHO-LEGIVEL também dependem das respectivas telas. `app/docs/CORTES.md:2329,2426`, `app/docs/BACKLOG.md:3050-3053`. PS-UM-MONTADOR-SALDO está aberto (`app/docs/BACKLOG.md:3036`). Outros escritores simultâneos [nao verificado].

### (5) APETITE

Proposta de **1 fatia, até 2 voltas**. RED pela porta, cura na origem e conferência dos três caminhos de navegador. `CLAUDE.md:277-283`.

### (6) O OUVINTE AINDA TEM FUNÇÃO?

Conferido diretamente em `app/core/tests/vendor/htmx-1.9.10.min.js:1`:

- `m` insere e agenda `n.tasks.push(Oe(i))`. `Oe` executa `n(e,Q.config.addedClass);zt(e);Nt(e);qe(e);ce(e,"htmx:load")`. `zt` processa o nó e descendentes. [nao verificado]
- **innerHTML** — `Ue` chama `m(e,n,t,r)`. Processamento automático.
- **outerHTML** — `Ie` chama `m`; para BODY delega a `Ue`. Processamento automático.
- **afterbegin, beforebegin, beforeend, afterend** — `ke`, `Pe`, `Me`, `Xe` chamam `m`. Processamento automático; uso efetivo desses estilos na aplicação [nao verificado].
- **delete e none** — `De` remove o nó; `Fe` retorna diretamente para `none`. Sem inserção principal.
- **OOB** — `Ee` chama `Fe` com as mesmas tarefas de settle. Processamento automático, inclusive quando a troca principal é `none`.
- `hx-preserve` reaproveita o nó existente; `hx-disable` impede processamento. Vendor:1; exemplo `app/templates/core/_filtro_campos.html:106`.

O vendor emite `htmx:afterSwap` antes de `oe(n.tasks,function(e){e.call()})`. `_t` compara `initHash` com `Le`, que inclui atributos como `class`; `Ne` limpa os dados, inclusive `loaded`; `qt` dispara novamente o `load`. Isso confirma a causa do x_1. Vendor:1.

**Férias:** `#ferias-secao` e Corrigir usam `outerHTML`; o HTMX processa os novos formulários nativamente. `app/templates/ferias/_secao_colab.html:1,162-173`.

O HTML vindo de fetch já tem processamento explícito na abertura da gaveta, Espelho e Férias. `app/templates/core/_drawer_generico.html:26-41,180-199`. Há fetches manuais sem processamento explícito, mas também sem emissão de `afterSwap` (`_drawer_generico.html:120-126`). Caminho que dependa exclusivamente do ouvinte [nao verificado].

A emissão manual encontrada está em teste de rótulos, `app/chamados/tests/test_bo_rotulo_encerrado.py:215-229`. Emissor manual em produção [nao verificado].

### (7) MENOR CONSERTO NA ORIGEM

**Retirar o bloco 139-145**, preservando o processamento explícito dos fetches. Perde-se a possibilidade de processamento incidental por `afterSwap` manual. Guardar o ouvinte mediante marcador explícito para conteúdo inserido manualmente também seria possível, mas nenhum consumidor real dessa cobertura foi demonstrado. Filtrar apenas o elemento com `load` deixa o risco de reprocessar seus descendentes. Vendor:1.

Atualizar a referência histórica em `_drawer_generico.html:35-40` e `app/holerite/tests/test_selo_previa_lote.py:15-17`. A asserção desse selo protege o fetch, nas linhas 45-51. O ouvinte próprio da paginação situacional desempenha outra função (`app/templates/colaboradores/partials/painel_situacional.html:98-123`, `app/colaboradores/tests/test_selo_lotes_x_paginador.py:70-74`).

### (8) CONSEQUÊNCIA NO USO E NA GRAVAÇÃO

Sim, pode interromper uma edição. O calendário tem formulários e textarea dentro do popover; o observador fecha o popover quando seu gatilho é removido pela troca. `app/templates/colaboradores/partials/_calendario_grade.html:142`, `app/static/js/popover-acao.js:105-108,135-155`. Ocorrência em produção [nao verificado].

Nenhum `hx-post` com `load` no censo. `Ne` remove os antigos ouvintes HTMX antes de reinstalá-los, vendor:1. O x_1 mostra um POST de veredito e um de confirmação, atos distintos. Gravação duplicada [nao verificado].

As duas cascas incluem a gaveta (`app/templates/base.html:416`, `base_app.html:154`). A inclusão adicional da Central está dentro do título (`chamados/painel_gestao.html:3`, `base.html:7`). Dupla instalação executável [nao verificado].

### (9) RED PELA PORTA REAL

Usar `app/core/tests/navegador_com_portas.py:89-92,111-170`, que serve o HTMX local, usa Chromium e registra os pedidos atendidos pelo cliente Django.

- **Resolver:** ampliar `test_troca_e_calendario_por_dentro_da_gaveta`, hoje permissivo com `>=2` calendários. Exigir exatamente um GET de calendário por abertura e por releitura, após settle e quiescência, nas duas cascas. `app/core/tests/test_smoke_resolver_portas.py:92-120,956-1036`.
- **Painel Situacional:** abrir pelo `#btn-painel-sit`, esperar os dois conteúdos, contar exatamente um GET de disponibilidade e um de pendências; repetir ao reabrir. Conferir também um GET por offset. `app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `painel_situacional.html:306,319,323`.
- **Férias:** abrir ficha e aba Férias, executar uma correção que substitua `#ferias-secao`; depois clicar em Corrigir (admin) de outro agendamento e confirmar. Exigir um POST HX por ato, saldo, ausências e trilha corretos. `app/templates/ferias/_secao_colab.html:162-173`, `app/ferias/views.py:421-465`, `app/ferias/test_canc_admin_view.py:28-58`.
- Prova de sensibilidade: restaurar o ouvinte deve derrubar a contagem de pedidos; o roteiro de Férias protege a retirada contra regressão. Execução desses REDs [nao verificado].

## 27/12 03:42 · sessao c96506ad266f · - · - · origem=Ronald (tmux)

- **13 elementos** com `hx-trigger` contendo `load`, todos GET. Quatro autoalvos `innerHTML`, seis sentinelas `outerHTML`, uma fase `outerHTML` e dois seletores da folha com alvos separados.
- **Quatro sujeitos à repetição:** `_resolver_pessoa.html:158`, `painel_gestao.html:17`, `painel_situacional.html:319,323`.
- **Sete autoalvos substituídos:** `core/_painel_grid.html:6`, `core/_painel_lote.html:8`, `ponto/fechamento.html:281`, `ponto/_fech_lote.html:9`, `painel_situacional.html:306`, `_ps_lote.html:12`, `painel_vinculo.html:172-173`. Esperado um pedido por sentinela, não medido exceto fase (7/7 no x2).
- **Seletores com alvos distintos:** `folha/exportar.html:30` → `#preview-box`; `folha/index.html:96-99` → `#preview-exportacao`. Ambos `innerHTML` padrão. Um por load esperado, mudanças também pedem.
- **x2:** 481 pedidos acima das aberturas agrupadas, incluindo 229 de disponibilidade, 97 de pendências, 153 de calendário, 2 da prévia, 0 de fase. 2.062,67 segundos-pedido nas três primeiras rotas. Atribuição integral ao defeito [nao verificado].
- O calendário pode fechar a edição aberta porque o observador fecha o popover quando seu gatilho sai do DOM (`app/static/js/popover-acao.js:105-108,135-155`); o calendário contém formulários e textarea (`app/templates/colaboradores/partials/_calendario_grade.html:142`). Ocorrência durante uso real [nao verificado].
- Nenhum POST com load no censo. HTMX remove seus listeners antigos em `Ne` antes da reinicialização (`app/core/tests/vendor/htmx-1.9.10.min.js:1`). Instalação duplicada do ouvinte global em execução [nao verificado].
- A obra é de interface, com proposta de uma fatia e até duas voltas (`CLAUDE.md:255-283`). Coordenar com CENTRAL-DE-ACAO-GAVETA e CENTRAL-DE-ACAO-LISTA (`app/docs/BACKLOG.md:3052-3053`). O saldo do Painel Situacional está aberto (`app/docs/BACKLOG.md:3036`). Nenhuma dependência de juiz demonstrada.

## 27/12 03:42 · sessao ece1d6e4cd20 · - · - · origem=Ronald (tmux)

- **Causa confirmada:** o vendor 1.9.10 agenda `Oe` via `m` para cada nó inserido. `Oe` chama `zt`, que processa o nó e seus descendentes. `afterSwap` acontece antes das tarefas do settle. O reprocessamento manual altera `initHash`, limpa `loaded` e reativa `load`. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:139-145`.
- **Estilos:** `Fe` encaminha `innerHTML` a `Ue`, `outerHTML` a `Ie`, `afterbegin/beforebegin/beforeend/afterend` a `ke/Pe/Me/Xe`. Todos usam `m`. `none` retorna e `delete` chama `De`, sem inserção principal. OOB chama o mesmo `Fe` com as mesmas tarefas. `hx-preserve` reaproveita o nó existente, `hx-disable` impede processamento. Vendor:1.
- **Menor cura:** remover o ouvinte global. Preservar os `htmx.process` explícitos após fetch da gaveta, Espelho e Férias. `_drawer_generico.html:34-41,184-199`.
- **Férias:** a seção e o botão Corrigir são substituídos por `outerHTML`, portanto entram pelo processamento nativo. `_secao_colab.html:1,6,162,166`, `app/ferias/views.py:372-419,852-880`.
- Nenhum produtor manual de `afterSwap` em código de produção encontrado. O teste `app/chamados/tests/test_bo_rotulo_encerrado.py:215-229` simula o evento para conferir rótulos de seletores. Dependência funcional do ouvinte em produção [nao verificado].
- Fetches sem processamento explícito também não disparam `afterSwap`, portanto a manutenção do ouvinte não os sana diretamente. `_drawer_generico.html:120-126`, `app/templates/ponto/turnos_abertos.html:127-139`.
- A citação histórica do ouvinte está em `app/holerite/tests/test_selo_previa_lote.py:15-17`. A asserção protege especificamente o processamento após fetch, nas linhas 45-51.

## 27/12 03:42 · sessao b5bbafb59ecb · - · - · origem=Ronald (tmux)

- **Obra viva**: CENTRAL-DE-ACAO-GAVETA reaberta exclusivamente para pousar `1b7696348` (app/docs/BACKLOG.md:3052). O corte anterior modificou justamente a gaveta genérica para descartar respostas atrasadas (app/docs/CORTES.md:2329,2426). A LISTA aguarda seu pouso (app/docs/BACKLOG.md:3053).
- **Resolver**: aproveitar `test_troca_e_calendario_por_dentro_da_gaveta`, que admite dois ou mais pedidos de calendário (app/core/tests/test_smoke_resolver_portas.py:956,990-992). Exigir exatamente um GET por abertura/releitura, nas duas cascas (:92-120).
- **Painel Situacional**: abrir Central, clicar `#btn-painel-sit`, esperar conteúdo e settle. Contar um GET de disponibilidade e um de pendências por abertura, além de um por offset da paginação (app/templates/chamados/painel_gestao.html:17, app/templates/colaboradores/partials/botao_painel_situacional.html:3,30,41, painel_situacional.html:306,319,323).
- **Férias**: abrir a ficha, clicar aba Férias, corrigir um lançamento concluído, esperar substituição de `#ferias-secao`, clicar Corrigir (admin) de outro em gozo e confirmar. Exigir um POST por ação e conferir saldo, ausências e trilha (app/templates/core/_drawer_generico.html:191-199, app/templates/ferias/_secao_colab.html:162-173, app/ferias/test_corrigir_concluida.py:76-87, app/ferias/test_canc_admin_view.py:51-58).
- **Porta de teste**: `NavegadorComPortas` entrega HTMX local, atende pelo cliente Django e registra cada pedido (app/core/tests/navegador_com_portas.py:89-91,111-170). REDs novos ainda não executados [nao verificado].
- O selo de prévia cita o ouvinte, mas exige processamento explícito da injeção por fetch (app/holerite/tests/test_selo_previa_lote.py:15-17,40-49).

## 27/12 03:41 · sessao 8e0a15108df1 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/tests/test_aviso_abono_portas_f2.py:458

**C-1 — Corrigido.** As três asserções cobram `Já existe a ausência nº {existente.pk} desta pessoa:`, com o identificador consultado no banco pelo próprio teste. [nao verificado]

- `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:115-119`
- `app/ponto/tests/test_aviso_abono_portas_f2.py:449-464`

**C-2 —** Ambos os arquivos foram lidos integralmente. Nenhuma outra cobrança da frase antiga encontrada.

**C-3 —** A busca em `app/` e `bin/` identificou ocorrências que devem permanecer:

- `app/ponto/tests/test_recusa_diz_o_que_fazer.py:139` — contrato da API do colaborador.
- `app/colaboradores/tests/test_bug112_defeito_nao_vira_toast.py:39` — exceção simulada.
- `app/core/tests/test_selo_erro_com_mensagem.py:32` — resposta simulada.

**Mutantes para RED-CERTO**

- Restaurar `return str(erro)` em `app/ponto/services/ausencia.py:79`. Ambos os testes devem falhar pela ausência da frase nova.
- Substituir `{a.pk}` por `{a.pk + 1}` na linha 96. Ambos devem falhar pelo identificador incorreto.

Alterações restritas aos dois arquivos autorizados. Sintaxe AST e `git diff --check` conferidos. Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

## 27/12 02:53 · sessao a62e020ccb99 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/core/partials/_supervisores_script.html:201

## Decisões construídas

- **B1** — O seletor de praça entra na releitura. A praça escolhida permanece enquanto existir no seletor atualizado. `app/templates/core/partials/_supervisores_quadros.html:70`, `_supervisores_script.html:217-219`. Teste `app/core/tests/test_smoke_supervisao_campo.py:626`.
- **B2** — A resolução do perfil foi extraída de `get_perfil` e compartilhada com a tela, com carregamento em lote. `app/colaboradores/mixins.py:145-172`, `app/core/views_supervisao_campo.py:52-65,80-83,120`. Testes `app/core/tests/test_supervisao_campo.py:296,367,383` e `app/colaboradores/tests/test_ligacao_conta.py:601,641`.
- **F1** — Cancelar devolve o foco ao seletor da conta. `_supervisores_script.html:318-323`. Teste `test_smoke_supervisao_campo.py:790`. [nao verificado]
- **F2** — A releitura conserva a criação aberta, a conta disponível e a busca. Fecha quando a conta é ocupada ou a criação é gravada. `_supervisores_script.html:182,214-230`. Teste `test_smoke_supervisao_campo.py:945`. [nao verificado]
- **F3** — Removido `data-nome` das pessoas. Os testes leem o texto exibido. `_supervisores_pessoas.html:3`, `test_supervisao_campo.py:26-47,161-177`, `test_smoke_supervisao_campo.py:392`. [nao verificado]
- **F4** — `pedir` recebe prazo de 60 segundos. `_supervisores_script.html:156-157`. Teste `test_smoke_supervisao_campo.py:857`. [nao verificado]

## RED previsto por leitura

| Regra | Motivo da falha na Base |
|---|---|
| B1 | Litoral permanece no seletor depois da desativação do último posto. Os postos de Curitiba continuam excluídos. `test_smoke_supervisao_campo.py:661-678` |
| B2 | Os casos inativo, sem setor, DP criado pelo cadastro e contas em lote recebem `Sem setor`. `test_supervisao_campo.py:296-418` |
| F1 | O botão cancelado perde a visibilidade sem devolver o foco. `test_smoke_supervisao_campo.py:204-210` |
| F2 | A releitura fecha a criação mesmo com a conta disponível. `test_smoke_supervisao_campo.py:395-413` |
| F3 | O atributo eliminado ainda existe na Base. `test_supervisao_campo.py:172,177` |
| F4 | A requisição pendente não recebe sinal de aborto e a gravação permanece inerte. `test_smoke_supervisao_campo.py:34-38,339-357` |

## Mutantes a plantar pelo Code

Todos os trechos **antes** correspondem à cura entregue.

**B1 — retirar a praça da troca de regiões.** `_supervisores_quadros.html:70`

Antes

```html
<select data-regiao="pracas" data-filtro-praca aria-label="Praça" style="max-width:100%;">
```

Depois

```html
<select data-filtro-praca aria-label="Praça" style="max-width:100%;">
```

Adversarial da escolha manual em `_supervisores_script.html:218-219`.

Antes

```javascript
if (!Array.from(praca.options).some(opcao => opcao.value === estado.praca)) estado.praca = '';
praca.value = estado.praca;
```

Depois

```javascript
estado.praca = praca.value;
```

**B2 — omitir o perfil oficial.** `app/core/views_supervisao_campo.py:65`

Antes

```python
perfis[conta.pk] = f'{rotulos_perfil.get(perfil, perfil)} (sem setor)'
```

Depois

```python
perfis[conta.pk] = 'Sem setor'
```

Adversarial de consulta por conta em `app/core/views_supervisao_campo.py:64`.

Antes

```python
perfil = perfil_com_competencias(conta, competencias[conta.pk])
```

Depois

```python
perfil = perfil_com_competencias(conta, competencias_por_usuario([conta.pk])[conta.pk])
```

O teste de crescimento compara 2 e 20 contas livres e ligadas. `test_supervisao_campo.py:383-418`. [nao verificado]

**F1 — retirar a devolução do foco.** `_supervisores_script.html:322-323`

Antes

```javascript
alvo.hidden = true;
conta.focus({preventScroll: true});
```

Depois

```javascript
alvo.hidden = true;
```

**F2 — fechar a criação em toda releitura.** `_supervisores_script.html:222`

Antes

```javascript
if (criacaoAberta && (!contaEscolhida || (conta && Array.from(conta.options).some(opcao => opcao.value === contaEscolhida)))) {
```

Depois

```javascript
if (false) {
```

Adversarial da conta que saiu da lista, no mesmo sítio.

```javascript
if (criacaoAberta) {
```

**F3 — restaurar o atributo órfão.** `_supervisores_pessoas.html:3`

Antes

```html
<div data-pessoa="{{ pessoa.pk }}" style="display:flex;gap:6px;align-items:center;padding:5px 10px;border-top:1px solid #f1f5f9;">
```

Depois

```html
<div data-pessoa="{{ pessoa.pk }}" data-nome="{{ pessoa.nome }}" style="display:flex;gap:6px;align-items:center;padding:5px 10px;border-top:1px solid #f1f5f9;">
```

**F4 — retirar o prazo.** `_supervisores_script.html:157`

Antes

```javascript
const resposta = await fetch(url, {credentials: 'same-origin', ...opcoes, signal: AbortSignal.timeout(60000)});
```

Depois

```javascript
const resposta = await fetch(url, {credentials: 'same-origin', ...opcoes});
```

## Lote 5

A leitura ultrapassada continua descartada antes da troca de regiões. A promessa compartilhada continua resolvida ou recusada pela leitura mais recente. A gravação ainda aguarda essa promessa antes de liberar a tela. `_supervisores_script.html:189-239`. O adversarial existente permanece em `test_smoke_supervisao_campo.py:886`.

## Conferência pendente

- HEAD conferido pelo hash informado. Diff restrito aos oito arquivos autorizados.
- Sintaxe Python conferida por AST e `git diff --check` concluído.
- RED, mutantes, consultas efetivas, Chromium e suíte [nao verificado]. [nao verificado]
- Sintaxe JavaScript por Node e referência a `_js_resolver.html` [nao verificado].
- Dados de produção e tempos comparativos [nao verificado].

LEI-AKITA | padrao=Single Source of Truth | perfil em `app/colaboradores/mixins.py:150`, universo de praças em `app/core/views_painel_campo.py:109-119` e seletor atualizado em `_supervisores_script.html:217-219` | certificação pendente do Code e opus.

## 27/12 02:45 · sessao fba2fd950fb1 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suíte e verificação Opus | onde: app/folha/tests/test_gestao_txt.py:177

## Entrega A2.2

Construção nos seis arquivos autorizados, sobre a BASE `08c888fe0db2127576435b7ad9214ee7b62a63be`. A conferência estática por AST e `git diff --check` passou. Certificação funcional [nao verificado].

| Decisão | Implementação | Prova escrita |
|---|---|---|
| D1 | Mesmas portas, `app/folha/views.py:167` | R4 |
| D2 | Guardas de acesso, `app/folha/views.py:126` | R1 |
| D3 | Gaveta com endereço canônico, `app/folha/views_gestao.py:134` | R1, R8 |
| D4 | Prévia tardia, `app/folha/views.py:435` | R2, R9 |
| D5 | Formulário e PDFs, `app/folha/views.py:532` | R2 |
| D6 | Envelope de volta validado, `app/folha/views.py:135` | R3, R6 |
| D7 | Download, feedback e recusas, `app/templates/folha/gestao.html:42` | R8 |
| D8 | Sequência financeira conservada, `app/folha/views.py:215` | R4, R5 |
| D9 | Pontos de cruzamento com a PILHA, `app/folha/views.py:247`, `:256`, `:289` | R4 |
| D10 | Encaixe posterior conforme x_2. Diff da PILHA [nao verificado] | R4 |
| D11 | Atalho construído com o recorte disponível, `app/folha/views_gestao.py:127` | R9, R10 |

## Diff da porta mensal

| BASE | Cópia |
|---|---|
| Entrada e sanitização, linhas 139–151 | `app/folha/views.py:167–202` |
| Recusa especial de HE, linhas 274–275 | `app/folha/views.py:314–331` |
| Resposta de download, linhas 303–319 | `app/folha/views.py:358–381` |

Comparei literalmente os trechos financeiros da trava de entrega até a montagem e da validação do layout até o registro do TXT. Ambos permanecem idênticos à BASE. `app/folha/views.py:215`, `:312`, `:333`, `:354`.

## RED e mutantes

Falhas esperadas por leitura da BASE. Execução dos REDs e morte dos mutantes [nao verificado].

| RED | Falha esperada na BASE | Mutante |
|---|---|---|
| [R1](app/folha/tests/test_gestao_txt.py:177) | Atalho navega para Exportar | Retirar uma permissão ou aceitar Todas |
| [R2](app/folha/tests/test_gestao_txt.py:224) | Prévia na gaveta ausente | Pré-calcular na abertura, limitar ao recorte pessoal ou ocultar retidos |
| [R3](app/folha/tests/test_gestao_txt.py:262) | Recusa volta a Exportar | Dispensar carimbo, trocar competência ou devolver fragmento |
| [R4](app/folha/tests/test_gestao_txt.py:303) | Formulário da gaveta ausente | Ler gravado, filtrar pessoas, alterar rubrica, ordem, CRLF ou aprovação com turno aberto |
| [R5](app/folha/tests/test_gestao_txt.py:359) | Geração pela gaveta ausente | Sobrescrever histórico, alterar nome ou duplicar registro |
| [R6](app/folha/tests/test_gestao_txt.py:383) | Parâmetro inválido não devolve a Folha | Aceitar envelope externo, seleção adulterada ou fragmento |
| [R7](app/folha/tests/test_gestao_txt.py:441) | Recusa especial volta à Exportação | Oferecer geração sem elegíveis ou perder links da HE |
| [R8](app/folha/tests/test_smoke_gestao_folha.py:837) | Atalho sai da Folha | Duplicar POST, perder nome do arquivo, redirecionar incorretamente ou substituir a página pela recusa |
| [R9](app/folha/tests/test_gestao_folha.py:977) | Acionamento tardio na gaveta ausente | Pré-carregar a prévia em `_atalhos` |
| [R10](app/folha/tests/test_gestao_txt.py:462) | Percurso pela gaveta ausente | Acionar Recalcular ou Reavaliar vazios |

## Conservação financeira

R4 extrai os formulários reais, fixa o relógio e usa rollback entre as duas gerações. Exige igualdade linha a linha e byte a byte, hash, matrícula, rubricas, faltas, aprovações, valores gravados, registros, carimbo e auditoria. Há também um caso pela apuração real. `app/folha/tests/test_gestao_txt.py:303`, `:348`.

Resultados efetivos [nao verificado].

## Custo

Conta prevista pela leitura da A2.1, com `Q` representando as consultas da tela fechada. O atalho utiliza a lista de empresas já carregada. `app/folha/views_gestao.py:127`.

| Estado | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Fechada | Q | Q |
| Motivo aberto | Q | Q |
| Pessoa aberta | Q+1 | Q+1 |

SQL e tempos efetivos da tela, prévia, polling e POST [nao verificado]. Instrumentação em `app/folha/tests/test_gestao_folha.py:977` e `app/folha/tests/test_gestao_txt.py:462`.

## Navegador

A prova utiliza respostas do Client com corpos e cabeçalhos reais, servidas ao Chromium por uma fixture HTTP local. Inclui download e conferência do arquivo em disco, paginação, dupla submissão, recusas e falhas de transporte. `app/folha/tests/test_smoke_gestao_folha.py:837`.

| Casca | Largura | Resultado |
|---|---:|---|
| base.html | 1366 | [nao verificado] |
| base.html | 1920 | [nao verificado] |
| base_app.html | 1366 | [nao verificado] |
| base_app.html | 1920 | [nao verificado] |

**LEI-AKITA:** origem=portas mensais existentes, testemunha=app/folha/views.py:261 e :435, RED=app/folha/tests/test_gestao_txt.py:303, juízes novos=0, geradores novos=0, escritores novos=0, padrão=fonte única.

Pendente a certificação pelo Code e pelo Opus verificador, conforme `CLAUDE.md:175`.

## 27/12 02:43 · sessao b1bb2783f9dd · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus verificar | onde: app/core/tests/smoke_processo.py:80

### Decisões entregues

- **D-1** — Espera após o sinal final, inclusive na falha de partida. `smoke_processo.py:62,80`. Testes em `test_smoke_processo_prazo.py:139,150`. [nao verificado]
- **D-2** — Leitura de `pgrp`, estado e número de threads em `/proc`, com tratamento de desaparecimento e nomes com parênteses. `smoke_processo.py:85`. Testes em `test_smoke_processo_prazo.py:222,249`. [nao verificado]
- **D-3** — Teto independente de 5 s, com diagnóstico de cenário, PID, nome e estado. `smoke_processo.py:106`. Teste em `test_smoke_processo_prazo.py:161`. [nao verificado]
- **D-4** — Preservação da exceção original, encadeando eventual falha da espera. `smoke_processo.py:73,117`. Testes em `test_smoke_processo_prazo.py:181,206`. [nao verificado]
- **D-5** — Consulta repetida ao grupo até sua morte ou vencimento do teto. `smoke_processo.py:112`. Testes em `test_smoke_processo_prazo.py:139,150,161`. [nao verificado]
- **D-6** — Selo exige a espera incondicional após o sinal. `test_selo_smoke_processo.py:1027,1038`. Testes em `test_selo_smoke_processo.py:2266,2277`. [nao verificado]
- **D-7** — Igualdade integral atualizada com os dois campos vazios. `test_smoke_feriado_encerramento.py:137`.

### REDs previstos na BASE

| Teste | Motivo previsto da falha | [nao verificado]
|---|---|
| Veredito, `test_smoke_processo_prazo.py:139` | Descendente permanece vivo quando a porta devolve. |
| Prazo, `test_smoke_processo_prazo.py:150` | A exceção sobe enquanto o descendente permanece vivo. |
| Teto, `test_smoke_processo_prazo.py:161` | A porta devolve sem a `AssertionError` esperada. |
| Communicate, `test_smoke_processo_prazo.py:181` | A exceção do prazo substitui o erro original. |
| Prazo e erro da espera, `test_smoke_processo_prazo.py:206` | Falta a causa esperada da exceção. |
| Zumbis, `test_smoke_processo_prazo.py:222` | A consulta obrigatória a `/proc` não ocorre. |
| Zumbi com thread viva, `test_smoke_processo_prazo.py:249` | Falta a `AssertionError` esperada. |
| Selos, `test_selo_smoke_processo.py:2266,2277` | As chamadas de espera exigidas estão ausentes. |

Todos os REDs estão **[nao verificado]**. Os sinais tardios têm uma barreira por evento para que o RED não dependa da corrida dos 300 ms (`test_smoke_processo_prazo.py:99`).

### Mutantes a plantar

**D-1 e D-5** — `smoke_processo.py:79`. Remover a espera após o sinal.

Antes:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                _espera_grupo(processo.pid, cenario)
```

Depois:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
```

**D-2** — `smoke_processo.py:91,96,99`. Plantar separadamente os defeitos de leitura.

```diff
-            cabecalho, _, cauda = (pasta / 'stat').read_bytes().rpartition(b')')
+            cabecalho, _, cauda = (pasta / 'stat').read_bytes().partition(b')')
```

```diff
-        if int(campos[2]) != grupo:
+        if False:
```

```diff
-        if estado == b'X' or (estado == b'Z' and int(campos[17]) <= 1):
+        if estado in (b'X', b'Z'):
```

Para o desaparecimento:

```diff
-            continue  # O processo morreu entre listar e ler.
+            raise
```

**D-3** — `smoke_processo.py:114`. Apagar a falha por vencimento do teto.

```diff
-                raise AssertionError(f'Grupo ainda vivo no cenário {cenario} (pid, nome, estado): {vivos}')
+                return
```

**D-4** — `smoke_processo.py:73,120`. Plantar separadamente a substituição do erro original.

```diff
-                if (expirou.is_set() or monotonic() - inicio >= limite_s) and sys.exception() is None:
+                if expirou.is_set() or monotonic() - inicio >= limite_s:
```

```diff
-        raise erro_original from erro_espera
+        raise
```

**D-6** — `test_selo_smoke_processo.py:2266`. As fontes adversariais removem a espera, antecipam-na ao sinal e colocam-na em ramo condicional.

Antes:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                _espera_grupo(processo.pid, cenario)
```

Depois:

```python
                encerra_grupo()  # O grupo pode sobreviver ao líder que publicou o resultado.
                if opcao:
                    _espera_grupo(processo.pid, cenario)
```

A remoção da espera na falha de partida também está coberta em `test_selo_smoke_processo.py:2277`.

**D-7** — `test_smoke_feriado_encerramento.py:138`. Reverter a expectativa ao resultado anterior.

```diff
-                        'pronto': True, 'motivo': None, 'errosConsole': [], 'recursosBloqueados': [],
+                        'pronto': True, 'motivo': None,
```

### Entrega

Quatro arquivos autorizados alterados. Leitura sintática e `git diff --check` concluídos. Suite, navegador, REDs e mutantes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/tests/smoke_processo.py:80, testemunha=app/core/processo_grupo.py:9, RED=app/core/tests/test_smoke_processo_prazo.py:139, quem-mais-le=app/core/tests/test_smoke_chromium.py:139 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:567, juizes novos=0, padrao=n/a (instrumento).

## 27/12 02:40 · sessao e409170cf31e · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | fila 5 | commit d23539f22c89104fada56e3ce13ffd7640290990 | proximo: volta 1 | onde: app/core/views_supervisao_campo.py:40

## BLOQUEIOS

**B1 — Exposição de nomes fora do escopo da conta.** O quadro de permissões permite conceder `gerir_usuarios` a um setor de Supervisão. O juiz de visibilidade restringe essa conta à empresa do setor, mas a Gestão de campo envia os nomes de todas as equipes no HTML. A busca e o Histórico também consultam universos sem esse recorte. `app/core/views_quadro.py:23-45`, `app/colaboradores/mixins.py:239-263`, `app/core/views_supervisao_campo.py:40-49,120-124`, `app/core/views_painel_campo.py:65-79`, `app/templates/core/partials/_supervisores_quadros.html:80`.

RED necessário: duas empresas, usuário de Supervisão de uma delas com `gerir_usuarios`. Conferir página, busca e Histórico, preservando a permissão exigida pelo aval.

**B2 — O conserto da praça é parcial.** Abra a Gestão de campo filtrada por uma praça, desative seu último posto vazio em outra aba e grave uma troca de conta na primeira. O servidor normaliza a praça desaparecida, mas a releitura conserva o seletor e o estado antigos. O quadro fica vazio mesmo havendo postos disponíveis. `app/colaboradores/views.py:1066-1084`, `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_quadros.html:70-73`, `app/templates/core/partials/_supervisores_script.html:212-218`.

RED necessário: estender `test_endereco_antigo_normaliza_praca_e_estado` para conferir o seletor e os resultados depois da releitura. `app/core/tests/test_smoke_supervisao_campo.py:579`.

**B3 — Perdeu-se o clique no supervisor dentro do posto.** O aval anterior preservava esse acesso ao dia a dia. Na página nova, abra uma praça com supervisor e clique no nome dele dentro do posto. O nome virou texto sem ação. `app/docs/CORTES.md:1908`, `app/templates/core/partials/_supervisores_quadros.html:82`, `app/templates/core/partials/_supervisores_script.html:277-282`.

RED necessário: restaurar a conferência do clique dentro do posto em `test_o_supervisor_continua_abrindo_o_dia_a_dia`, que agora procura o botão em qualquer lugar da página. `app/core/tests/test_painel_campo_postos.py:154-158`.

## FILA

- F1 — GESTAO-DE-CAMPO-PAGINA-UNICA: cancelar escolha de conta esconde o botão focado sem devolver o foco. `app/templates/core/partials/_supervisores_script.html:304-308`.
- F2 — GESTAO-DE-CAMPO-PAGINA-UNICA: releitura vinda da gaveta interrompe a escolha de uma nova conta. `app/templates/core/partials/_supervisores_script.html:215-234`.
- F3 — GESTAO-DE-CAMPO-PAGINA-UNICA: atributo `data-nome` da escolha de pessoas ficou sustentado apenas pelos testes. Limpeza L-111. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155,159`.
- F4 — GESTAO-DE-CAMPO-SUPERVISORES-SALDO: leitor antigo de visibilidade usa vínculos ativos diretamente, enquanto o dono oficial desempata vínculos concorrentes. `app/colaboradores/mixins.py:223-226`, `app/colaboradores/services/estrutura.py:148-163`.
- F5 — GESTAO-DE-CAMPO-PAGINA-UNICA: requisição sem resposta mantém a gravação bloqueada sem prazo local de recuperação. `app/templates/core/partials/_supervisores_script.html:153-198`.

## RESPOSTAS 1–10

**1. AVAL.**
- (1) Página única, largura cheia, endereços antigos, barra e Histórico atendidos. (2) Empresa, equipe, turno, busca e agrupamento atendidos, ressalvados B1–B3. `app/core/views_painel_campo.py:85-124`, `app/templates/core/painel_campo.html:6-20`, `app/templates/core/partials/_supervisores_quadros.html:65-85`.
- (3) Elegibilidade, conta livre, recusa, motivos e legado preservado atendidos. (4) Excluir na linha com destino vazio e sem Desfazer atendido. `app/colaboradores/services/estrutura.py:214-237,340-367,431-448`, `app/templates/core/partials/_supervisores_script.html:263-273,313-314`.
- (5) Frase e confirmação explícita atendidas. (6) Histórico, detalhe, retorno e PDF atendidos, ressalvados B1 e B3. Pronto tem roteiro nas duas larguras e cascas. Medida comparativa de tempo e registro de cobertura temporária [nao verificado]. `app/templates/core/partials/_supervisores_script.html:302-328`, `app/core/views_painel_campo.py:152-177`, `app/core/tests/test_smoke_supervisao_campo.py:675-707`.

**2. Três consertos.** Praça parcial pelo B2. Preservação do lado corrigida na classe, inclusive busca combinada com praça. Releitura compartilhada resolve pela mais recente, incluindo erro e ordem invertida, com a ressalva F5. `app/templates/core/partials/_supervisores_script.html:34-51,204-225,309,411-417`, `app/core/tests/test_smoke_supervisao_campo.py:556,800`.

**3. Concorrência.** As cinco operações usam transações e ordem de postos por PK, depois ligações por PK. A troca relê a ligação nova e Excluir trava origem e destino. Nenhum impasse ou gravação parcial identificado nesses caminhos. A reativação do legado sem conta segue o resultado aceito na triagem. `app/colaboradores/services/estrutura.py:195-242,369-388,431-448`, `app/core/views_supervisao_campo.py:217-257`, `app/colaboradores/tests/test_ligacao_conta.py:346-547`.

**4. Escritores e leitores.** Dono e ligação têm escritor único em `estrutura`; gaveta, campo e Histórico usam suas portas. Motivo usa o mesmo juiz na lista e na recusa. Praça e estado passam por `filtro.ler`. Turno vem de `gaveta_posto.equipes` e `turnos_abertos_de`. Divergência preexistente de visibilidade em F4. `app/core/portas.py:462-463`, `app/core/views_supervisao_campo.py:23-90`, `app/core/views_painel_campo.py:109`, `app/colaboradores/services/gaveta_posto.py:28-36`.

**5. Histórico.** Preserva `atos.dia_a_dia`, agrupamento, contagem, PDF e permissão nominal. Retorno conserva dia e busca da lista. Rotas anteriores continuam presentes. B1 afeta o escopo e B3 perdeu um chamador. `app/core/views_painel_campo.py:65-79,92-101,126-177`, `app/core/urls.py:45-60`.

**6. Números.** Equipe usa ativos do posto cadastral, turno usa o leitor oficial em lote, posto inativo fica fora e dono duplicado desempata pelo maior PK válido. Com gente e totais de praça somam o recorte recebido. Não identifiquei segunda conta de turno ou equipe. `app/colaboradores/services/gaveta_posto.py:28-36`, `app/colaboradores/services/estrutura.py:148-163`, `app/templates/core/partials/_supervisores_script.html:34-58,92-96`.

**7. Tela.** Gravação repetida é travada, confirmação precede Excluir, erro de releitura recebe aviso e foco. Persistem B2, B3 e F1–F5. A gaveta genérica desta cópia ainda aceita resposta atrasada. Sua cura na junção com GAVETA fica para a leitura própria. `app/templates/core/partials/_supervisores_script.html:166-225,263-273`, `app/templates/core/_drawer_generico.html:20-39`.

**8. Permissão e dado pessoal.** Rotas de leitura e gravação conferem `gerir_usuarios`, gravações cobram POST e CSRF. Gaveta do posto exige suas duas permissões. Escapamento por template, `escapejs`, `textContent` e `new Option` conferido. Escopo nominal bloqueado por B1. `app/core/views_supervisao_campo.py:129-146,242-257`, `app/core/views_painel_campo.py:85-87,152-170`, `app/colaboradores/views.py:707-711`, `app/templates/core/partials/_painel_campo_abrir.html:1`.

**9. Desempenho.** Carga de equipe, contas, competências e atividade ocorre em lote. Existem testes de consultas com crescimento de postos, supervisores e Histórico. O HTML das opções de contas cresce com supervisores × contas livres. Tempo comparativo real [nao verificado]. `app/core/views_supervisao_campo.py:40-90`, `app/core/tests/test_supervisao_campo.py:391-431`, `app/core/tests/test_painel_campo.py:756-795`, `app/templates/core/partials/_supervisores_linha.html:9-10`.

**10. Testes.** Enfraquecimento comprovado em B3. Os testes de busca que passaram a conferir atributos têm cobertura complementar no Chromium. Nas classes tocadas conferidas, não identifiquei montagem de classe filha herdando classe congelada. `app/core/tests/test_painel_campo_postos.py:110-124,154-158`, `app/core/tests/test_smoke_supervisao_campo.py:517-621`, `app/core/tests/test_supervisao_campo.py:39-43,112-113,434-435`.

## NAO VERIFICADO

- O anexo x_7_provas.txt:2 informa suite inteira verde, 22.128 testes. Execução independente, mutantes dos lotes 1–3 e REDs dos bloqueios acima [nao verificado]. [nao verificado]
- Contas livres em produção por perfil antes da construção, desempenho comparativo na árvore de pouso e integração com GAVETA e CENTRAL-DE-ACAO-LISTA [nao verificado]. [nao verificado]
- A cópia fornecida não contém metadados Git acessíveis. Identidade independente do hash [nao verificado].

## 27/12 02:40 · sessao bd28e0aa04b2 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit d23539f22c89104fada56e3ce13ffd7640290990 | proximo: volta 1 | onde: app/templates/core/partials/_supervisores_script.html:212

## BLOQUEIOS

**B1 — A correção da praça não cobre a releitura.** Abra pelo endereço `?praca=A`, desative o último posto dessa praça em outra janela e ligue uma conta pela Gestão de campo. O servidor normaliza a praça para vazia, mas a releitura conserva o seletor antigo e `estado.praca=A`. A tela continua presa numa praça inexistente no universo atual. `app/colaboradores/views.py:1066`, `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:33-40,212-219`.
- **RED proposto:** ampliar `app/core/tests/test_smoke_supervisao_campo.py:579` com essa sequência, exigindo a atualização do seletor e dos postos exibidos.

**B2 — O perfil solicitado no item (3) não aparece para toda conta elegível.** Crie uma conta pelo cadastro com perfil DP numa instalação sem setor DP ativo. A conta é criada como staff, com o perfil escolhido, mas aparece em + Supervisor como “Sem setor”. O leitor oficial ainda reconhece o perfil legado `dp_rh`. O teste atual consagra a omissão. `app/core/views_usuarios.py:35-59,262-304`, `app/colaboradores/mixins.py:154-176`, `app/core/views_supervisao_campo.py:52-63,110-118`.
- **RED proposto:** ampliar `app/core/tests/test_supervisao_campo.py:279` criando a conta pela rota de cadastro e cobrando a identificação do seu perfil efetivo.

## FILA

- **F1 — GESTAO-DE-CAMPO-PAGINA-UNICA:** cancelar a escolha da conta esconde o botão focado sem devolver o foco ao seletor. `app/templates/core/partials/_supervisores_script.html:304-308`.
- **F2 — GESTAO-DE-CAMPO-PAGINA-UNICA:** uma releitura da gaveta fecha + Supervisor durante a escolha. `app/templates/core/partials/_supervisores_script.html:215-240`.
- **F3 — GESTAO-DE-CAMPO-PAGINA-UNICA:** `data-nome` das pessoas perdeu o leitor de produção. Sobram consumidores de teste. Limpeza de L-111 no mesmo commit, sem gastar volta. `app/templates/core/partials/_supervisores_pessoas.html:3`, `app/core/tests/test_supervisao_campo.py:155-159`, `app/core/tests/test_smoke_supervisao_campo.py:364`, `CLAUDE.md:172`.
- **F4 — GESTAO-DE-CAMPO-PAGINA-UNICA:** requisição que nunca termina conserva a tela inerte indefinidamente, até recarga manual. `app/templates/core/partials/_supervisores_script.html:155-198,201-225`.

## RESPOSTAS 1 A 10

**1. Aval e Pronto**
- (1) Página única, endereços, barra e cascas atendidos. (2) Empresa, equipe, turno, busca, agrupamento e Com gente implementados, com ressalva B1. `app/core/views_painel_campo.py:48-122`, `app/templates/core/partials/_supervisores_quadros.html:63-85`.
- (3) Elegibilidade, recusa, troca atômica, legado e motivo da gaveta atendidos, salvo B2. (4) Excluir na linha ignora destino inferior e suprime Desfazer. (5) Escolha exige confirmação. (6) Histórico, PDF e retorno implementados. `app/colaboradores/services/estrutura.py:340-447`, `app/templates/core/partials/_supervisores_script.html:177,263-333`, `app/core/views_painel_campo.py:151-185`.
- Pronto: roteiro nas duas larguras e cascas presente. Suite verde informada no anexo x_7. Medida comparativa de tempo e inventário de contas livres antes da construção [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:675-708`.

**2. Os três consertos.** Praça/estado corrigidos na entrada, com reincidência B1 após releitura. Lado preservado durante busca ou praça. Releitura ultrapassada compartilha o resultado da mais nova, inclusive falha. `app/core/views_painel_campo.py:109-119`, `app/templates/core/partials/_supervisores_script.html:48-51,201-225,309`.

**3. Dois cliques.** Dar, tirar conta, trocar, Excluir e Desfazer convergem na ordem postos por PK, ligações por PK. A troca relê a ligação substituta, e Excluir tem transação externa abrangendo os dois estados. Não encontrei inversão nesses caminhos. `app/colaboradores/services/estrutura.py:207-237,369-447`, `app/core/views_supervisao_campo.py:217-255`.
- A reativação de posto devolve o dono legado sem conta, conforme triagem aceita, com saída pela ligação ou Exclusão. `app/core/tests/test_supervisao_campo.py:546-579`.

**4. Escritores e leitores.**
- Dono: `_gravar_supervisao` escreve, `donos_dos_postos` lê. Gaveta e quadros usam as mesmas portas. O leitor legado de autorização por `PostoSupervisor` admite vínculos múltiplos, sem a resolução do dono atual. `app/colaboradores/services/estrutura.py:148-163,266-315`, `app/colaboradores/mixins.py:223-227`, `app/core/portas.py:462-463`.
- Conta: `ligar_conta` e `desligar_conta` escrevem. Quadros, Histórico e motivo leem as ligações. A validade vem de `contas_de_gestao`, inclusive a regra vigente que aceita staff sem setor. `app/colaboradores/services/estrutura.py:324-447`, `app/core/atos_de_gestao.py:599-655`.
- Praça: cadastro escreve e página lê. Estado do filtro vem do endereço e do navegador. Turno vem da porta oficial de batidas e do juiz em lote. `app/colaboradores/services/estrutura.py:35-82`, `app/core/views_painel_campo.py:109-119`, `app/ponto/registro_batida.py:171`, `app/colaboradores/services/gaveta_posto.py:28-36`.

**5. Histórico.** Preserva `atos.dia_a_dia`, linhas, números, PDF e `gerir_usuarios`. Endereços e chamadores permanecem resolvidos. O ramo da tabela antiga saiu. Órfão identificado em F3. `app/core/views_painel_campo.py:65-100,126-185`, `app/core/urls.py:45-60`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:242-252`.

**6. Números.** Equipe usa ativos do posto cadastral, excluindo pessoa sem posto. Dois vínculos de escala não duplicam a pessoa. Posto inativo fica fora. Praça, supervisor e Com gente agregam a mesma equipe publicada. `app/core/views_supervisao_campo.py:23-92`, `app/colaboradores/services/gaveta_posto.py:28-36`, `app/templates/core/partials/_supervisores_script.html:32-47,91-95`.

**7. Tela.** Confirmação de conta, foco das marcações, recusa de clique repetido e avisos de erro presentes. Persistem B1 e F1–F4. A correção de respostas atrasadas do drawer depende da junção com GAVETA. `app/templates/core/partials/_supervisores_script.html:68-84,165-225,300-333`, `app/templates/core/_drawer_generico.html:12-39`.

**8. Permissão e dados.** Rotas de dados e gravação mantêm `gerir_usuarios`, com POST e CSRF na escrita. Nomes escapados nos atributos, valores JavaScript e títulos. `app/core/views_painel_campo.py:85-87,151-169`, `app/core/views_supervisao_campo.py:130-145,242-255`, `app/templates/core/partials/_painel_campo_abrir.html:1`.
- O HTML entrega nomes da equipe de todos os postos a quem tem `gerir_usuarios`. Essa é a permissão global do aval. Eventual restrição adicional por empresa aplicável a essa população [nao verificado]. `app/core/views_painel_campo.py:104-110`, `app/templates/core/partials/_supervisores_quadros.html:80`, `app/colaboradores/mixins.py:238-263`.

**9. Desempenho.** Carregamentos em lote e testes de crescimento das consultas presentes, inclusive para o Histórico parcial. A comparação temporal contra a soma das abas antigas permanece [nao verificado]. `app/core/tests/test_supervisao_campo.py:391-430`, `app/core/tests/test_painel_campo.py:756-794`.

**10. Testes.** Os testes de concorrência conferem espera efetiva, estado final e trilha. Os três consertos têm adversariais. Não identifiquei montagem de filha por `setUpTestData` ou `setUpClass` herdada das classes decoradas examinadas. `app/colaboradores/tests/test_ligacao_conta.py:248-291,346-546`, `app/core/tests/test_smoke_supervisao_campo.py:579-601,800-841`, `app/core/tests/test_supervisao_campo.py:43,112-113,434-435`.

## NAO VERIFICADO

- Identidade Git da cópia, pois a árvore disponibilizada não contém metadados Git acessíveis [nao verificado].
- Tempos comparativos, contas livres por perfil em produção, registro das coberturas temporárias e lista completa de testes alterados no RELATO [nao verificado]. [nao verificado]
- Junção com GAVETA e CENTRAL-DE-ACAO-LISTA e respectivas provas finais [nao verificado].

Verificação exclusivamente por leitura. Nenhum arquivo alterado, nenhuma suíte executada. [nao verificado]

## 27/12 02:37 · sessao 58bf9a23da17 · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit e0630d3cb404831001c31140ff7d6e3ab2531222 | proximo: suite inteira, bateria de selos, prova 12/01 na sombra e junção com a main | onde: app/escala/models.py:57,1052; bin/tests/test_inventario_pessoal_no_commit.sh:54

Os três bloqueios acolhidos na triagem estão sanados por leitura. Permanecem duas ocorrências na fila. A cópia veio sem metadados Git. A identidade do commit e a comparação independente com a main estão [nao verificado]. [nao verificado]

## 1. Dia curto — sanado

Para um dia com horário próprio, sem janela de pausa e com duração global de 60 minutos, a conta resulta em:

| Jornada bruta | Pausa descontada | Jornada líquida |
|---|---:|---:|
| 4h00 | 0 min | 4h00 |
| 4h01 | 15 min | 3h46 |
| 5h00 | 15 min | 4h45 |
| 6h00 | 15 min | 5h45 |
| 6h01 | 60 min | 5h01 |

Fonte da tabela: `app/escala/models.py:10-24,1049-1055`.

A regra respeita uma duração declarada menor que o piso. Uma pausa de 10 minutos em jornada de 5h continua descontando 10 minutos. O horário padrão conserva a duração declarada. `app/escala/models.py:1052-1055`.

A travessia da meia-noite funciona pela mesma geometria. Um dia próprio das 22h às 02h tem 240 minutos brutos e desconto zero. Das 22h às 04h, tem 360 minutos brutos e desconto de até 15 minutos. `app/escala/models.py:770-776,1051-1055`.

**Produção.** Entre os horários apresentados em x_6:

- Tipo 240: recupera 60 minutos na soma semanal.
- Tipo 357: conserva o desconto declarado de 15 minutos.
- Os demais horários explicitamente apresentados acima de 6h conservam o desconto anterior.
- Tipo 382: continua com horas indeterminadas.

`app/escala/models.py:1052-1069`.

Nenhuma soma incorreta foi identificada nos horários apresentados. X_6 contabiliza 15 tipos, mas apresenta somente 12 registros e amostras parciais de algumas grades. A conferência integral dos 15 tipos permanece [nao verificado].

A alteração está localizada em `carga_nominal()`. Seus leitores produtivos são o cadastro, a prévia, o catálogo e o aviso de vínculo. Marcos, células, previsto e motor continuam consultando suas autoridades anteriores. `app/escala/services/cadastro_tipo.py:381,388; app/escala/views_wizard.py:252; app/escala/views.py:172; app/colaboradores/services/vinculo.py:93; app/ponto/management/commands/gerar_celulas.py:90; app/escala/utils.py:2466; app/ponto/motor_calculo_v2.py:1198,2205`.

## 2. Folga conhecida com horas indeterminadas — sanado

Com uma folga conhecida, duas exigidas e minutos indeterminados, o resultado é `fora=True`, `exige_motivo=True`, `medivel=False`. O texto informa simultaneamente a insuficiência de folgas e a impossibilidade de medir as horas. `app/escala/models.py:57-65`.

| Porta | Comportamento | Fonte |
|---|---|---|
| Criar | Exige motivo | `app/escala/services/cadastro_tipo.py:392-403` |
| Editar jornada | Exige motivo | `app/escala/services/cadastro_tipo.py:392-403` |
| Filtro | Inclui o tipo | `app/escala/views.py:276-279` |
| Contador | Conta os ativos irregulares | `app/escala/views.py:169-192` |
| Prévia | Exibe texto e exigência de motivo | `app/templates/escala/_wizard_preview.html:5-7` |
| Vincular | Exibe aviso e permite seguir | `app/colaboradores/views_fase.py:53-58; app/colaboradores/services/vinculo.py:183,420` |

Os consumidores utilizam o julgamento e seu texto. A trilha admite `minutos=None`. Não identifiquei quebra ou ocultação causada pela combinação de minutos indeterminados com `fora=True`. `app/templates/escala/_tipos_resultado.html:18-19,44-45,87; app/escala/services/cadastro_tipo.py:396-403`.

O tipo antigo continua dispensado de motivo quando a fotografia da jornada permanece igual. A comparação inclui horários, duração da pausa, dias, folgas, calendário e ciclo. `app/escala/services/cadastro_tipo.py:321-362,392-403`.

Os testes novos cobrem criação, edição, trilha, filtro e contagem. `app/escala/tests/test_carga_do_tipo.py:218-255; app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939-967`.

A medida fornecida aponta 11 tipos e 10 pessoas atingidas. A igualdade entre a sonda e o filtro efetivamente executado permanece [nao verificado].

## 3. Edição sobre tela velha — fila 1

A triagem é coerente com o mecanismo atual. A trava de linha protege a leitura e a escrita durante a transação. A submissão continua reaplicando os horários recebidos da tela. `app/escala/services/cadastro_tipo.py:208-230,373-385; app/escala/views_wizard.py:21-79`.

A volta não introduz alteração nesse mecanismo, conforme o diff fornecido. A comprovação independente de que o defeito já existe na main permanece [nao verificado].

Mantida na fila `TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA`.

## 4. Fonte na máscara — sanado

A coluna `CargaSemanal.fonte` entrou no mesmo inventário de texto utilizado pela máscara e pelo selo. `bin/sombra_regras_pessoais.py:100`.

A máscara obtém o modelo Django, percorre seus registros pelo `_base_manager`, transforma os campos inventariados e grava as colunas por `bulk_update`. O selo posterior consulta essas mesmas colunas. Portanto, a fonte é alcançada no banco da sombra. `bin/sombra_mascara_pessoal.py:44-65; bin/sombra_selo_pessoal.py:74-80; bin/sombra.sh:397-400`.

A retirada de `fonte` do inventário derruba o novo caso pelos dois caminhos:

- Direto: a fonte sintética permanece legível e provoca saída 1.
- Isolado: o mesmo caso executa sobre as regras da candidata, antes da saída antecipada do ramo isolado.

`bin/tests/test_inventario_pessoal_no_commit.sh:18,38-79; bin/suite_impacto_host.sh:422-448`.

O resultado é determinado por leitura. A execução efetiva dos dois caminhos permanece [nao verificado].

## 5. Retirada de TypeError — conforme

Não identifiquei produtor de cadastro capaz de gerar `TypeError` dentro da soma.

- Os horários escalares são campos tipados e a gravação passa por `full_clean()`. `app/escala/models.py:106-112,984-991`.
- A duração é campo inteiro, e a porta da tela converte a entrada numérica. `app/escala/models.py:166; app/escala/services/cadastro_tipo.py:241-249`.
- Horários do JSON são convertidos em texto antes da interpretação. Valores ilegíveis produzem os erros de conversão tratados pela soma. Estruturas sem `.get()` produzem `AttributeError`, que permanece tratado. `app/escala/models.py:270-297,403-407,1056-1057`.
- A duração consumida pela soma é convertida por `int()`, e os pares de pausa são horários já interpretados. `app/ponto/juiz_batida.py:151-155`.

O teste novo comprova a intenção de propagar um `TypeError` interno. Os casos de cadastro ilegível continuam representados pelos testes anteriores e ampliados. `app/escala/tests/test_carga_do_tipo.py:127-144`.

A antiga ocorrência sobre tratamento de exceções sai da fila. A existência de valores anômalos adicionais em produção permanece [nao verificado].

## 6. Demais mudanças, segunda conta e órfãos

A volta acrescenta a cobertura dos casos curtos, da soma noturna, das folgas indeterminadas, dos horários ilegíveis e da máscara. `app/escala/tests/test_carga_do_tipo.py:36-144,211-255; app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939-967; bin/tests/test_inventario_pessoal_no_commit.sh:54-67`.

A condição `bruto <= 360` delimita o alcance da decisão da triagem. Os valores do intervalo continuam saindo da tabela única do Art. 71. Nenhuma segunda tabela de pisos foi introduzida. `app/escala/models.py:10-24,1052-1055`.

**Fila 2.** Permanece o segundo par de pausa dentro do horário próprio. A fotografia reconhece os marcos, mas a soma utiliza as pausas devolvidas por `pausas_do_dia()`, que ainda conhece somente o primeiro par do override. `app/escala/services/cadastro_tipo.py:349-361; app/escala/models.py:364-374`.

A triagem informa zero ocorrências entre 409 tipos. [nao verificado].

Nenhum órfão novo foi identificado nos leitores da soma alterada. A certificação integral contra a base permanece [nao verificado].

## 7. Dinheiro

**Nenhuma alteração financeira direta identificada nesta volta.**

A redução da pausa está confinada à soma nominal de cadastro. O motor continua obtendo seus intervalos pelas portas anteriores, e a fábrica continua excluindo a carga semanal da régua entregue ao motor. O leitor direto da folha continua consumindo a cláusula de dobra de feriado. `app/escala/models.py:1049-1055; app/ponto/motor_calculo_v2.py:1198,2205; app/core/regua_cct.py:510; app/folha/export.py:380`.

A igualdade efetiva de horas, HE, adicional, DSR, rubricas e TXT nas competências 11, 12 e 01 permanece [nao verificado].

## Próximo

X_5 informa 1.534 testes aprovados, 14 falhas esperadas, RED anterior à cura e dez mutantes mortos. Execução independente [nao verificado]. [nao verificado]

Portões pendentes:

- Suite inteira, bateria de selos e execução do caso da fonte pelos dois caminhos. [nao verificado] [nao verificado]
- Prova de neutralidade financeira nas competências 12 e 01 na sombra. [nao verificado]
- Junção com a main e leitura final com `APROVA-DIFF`. [nao verificado]
- Confirmação da igualdade entre filtro e sonda, das duas medidas exigidas no item (5) do aval e da medida de 05/01. [nao verificado]

**Volta 1 de 2 liberada para os próximos portões.** Permanecem duas ocorrências de fila e nenhum bloqueio identificado nesta releitura. `app/escala/models.py:57-77,1049-1057; bin/sombra_regras_pessoais.py:100`.

## 27/12 02:35 · sessao 755ab320d0e5 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_lista.py:65

## Entrega do lote 3

Construção entregue para as decisões 3.1 a 3.7 e para o coordenador de navegação D1 (`app/templates/chamados/partials/_js_resolver.html:100`).

**Achado T-1:** falta ao contexto um indicador de que o período foi aplicado automaticamente. A view entrega `periodo_abertura` mesmo quando recebeu datas explícitas. O molde distingue os endereços ordinários pelo parâmetro recebido e conserva a origem da abertura durante a navegação. Quando uma data inválida é descartada pelo servidor, o contexto não permite distinguir essa situação com precisão. Campo proposto: `periodo_aplicado_automaticamente`. Sítio: `app/chamados/views_resolver.py:67,283`.

## Decisões e REDs

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| 3.1 | Caixa com rolagem própria e cabeçalho fixo. `app/templates/chamados/resolver.html:47` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.2 / T-2 | Onze colunas, na ordem autorizada, e Chegou e viu em Cobrar. `app/templates/chamados/resolver.html:49` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| 3.3 / T-4 | Período, ver todos, Limpar e histórico do navegador. `app/templates/chamados/resolver.html:17,41`; `app/templates/chamados/partials/_js_resolver.html:156` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.4 / T-6 | Coordenador único de fotografia, indicador e controles desabilitáveis. `app/templates/chamados/partials/_js_resolver.html:23,100` | `app/core/tests/test_smoke_resolver_lista.py:160,218,435` |
| 3.5 | Validação da data completa pelo campo, dentro do intervalo aceito pelo servidor. `app/templates/chamados/resolver.html:18`; `app/templates/chamados/partials/_js_resolver.html:182` | `app/core/tests/test_smoke_resolver_lista.py:65` |
| 3.6 / T-7 | Dados completos do primeiro sobrevivente, inclusive cadastro, resposta, folha, idade e aparelho. `app/templates/chamados/partials/_resolver_pessoa.html:7`; `app/templates/chamados/partials/_js_resolver.html:345` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| 3.7 / T-3 | Número separado do texto da medição de HE e criação de novas pílulas na releitura. `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:369` | `app/core/tests/test_smoke_resolver_lista.py:255` |
| T-5 | Busca automática e atualização manual pelo endereço efetivo, com marco assinado. `app/templates/chamados/partials/_js_resolver.html:123` | `app/core/tests/test_smoke_resolver_lista.py:345` |
| D3 | Soma das linhas em páginas sucessivas, incluindo Outros casos. | `app/core/tests/test_smoke_resolver_lista.py:65` |

A largura `hx-view-full` já estava presente nas duas telas da BASE, conforme a emenda do corte LARGURA-CHEIA-VAI-JA. `app/templates/chamados/resolver.html:6`; `app/templates/core/painel_campo.html:6`; `app/docs/CORTES.md:2445,2448`.

A invalidação da abertura pendente reutiliza `fecharDrawer`, que já incrementava `numeroAberturaDrawer`. `app/templates/core/_drawer_generico.html:13,91`.

## Corridas D1

| RED | Prova |
|---|---|
| D1-A | Troca de lado enquanto a atualização manual está retida. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-B | Troca de motivo no mesmo lado enquanto a fotografia automática está retida. `app/core/tests/test_smoke_resolver_lista.py:160` |
| D1-C | POST gravado com resposta retida, navegação aguardando conclusão. `app/core/tests/test_smoke_resolver_lista.py:218` |
| D1-D | Troca de plantão com resposta interrompida no socket e filtro solicitado durante o XHR. `app/core/tests/test_smoke_resolver_lista.py:435` |
| D1-E | Tentativa de submissão e navegação concorrentes durante GET explícito. `app/core/tests/test_smoke_resolver_lista.py:160` |
| D1-F | Abertura atrasada da pessoa aposentada pela troca de recorte. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-G | Erro de releitura antiga entregue depois da instalação de novo recorte. `app/core/tests/test_smoke_resolver_lista.py:218` |
| D1-H | Falha explícita preservando aviso, endereço, fotografia e gaveta. `app/core/tests/test_smoke_resolver_lista.py:160,345` |
| D1-I | Folga coletiva em segunda página de ver todos, atualização manual pelo marco corrente. `app/core/tests/test_smoke_resolver_lista.py:345` |
| D1-J | Prova existente da segunda decisão durante busca coletiva, adaptada ao endereço efetivo. `app/core/tests/test_smoke_resolver_portas.py:535` |
| D1-K | Prova existente do fim recalculado, complementada pelo clique no próximo marco da gaveta. `app/core/tests/test_smoke_resolver_portas.py:502`; `app/core/tests/test_smoke_resolver_lista.py:65,345` |

A corrida D1-B foi instrumentada com Motivo. Período, página e busca têm provas próprias de troca e trava. A repetição da corrida com cada um desses controles permanece [nao verificado].

## Motivos de RED na BASE

Queda esperada pela leitura do contraste com a BASE. Execução [nao verificado].

- **65:** tabela com seis colunas, navegação de documento e ausência de caixa limitada.
- **160:** pílula executava navegação nativa e não havia identidade da navegação explícita.
- **218:** navegação não aguardava a conclusão do POST.
- **255:** faltavam as células novas, a atualização completa e a apresentação textual da medição.
- **345:** atualização manual sem preservação do marco efetivo e navegação nativa.
- **435:** mudança do filtro durante XHR não aguardava a resposta da troca.

Todos em `app/core/tests/test_smoke_resolver_lista.py`, nas linhas indicadas. D1-J e a parte automática de D1-K já possuíam as provas na BASE, conforme `app/core/tests/test_smoke_resolver_portas.py:502,535`.

## Mutantes para o Code plantar

Os trechos de origem abaixo pertencem aos arquivos entregues. Morte efetiva dos mutantes [nao verificado].

| Regra | Antes → depois |
|---|---|
| 3.1 — rolagem | `max-height:65vh;max-width:100%;` → `max-width:100%;`. `app/templates/chamados/resolver.html:47` |
| 3.1 — cabeçalho | `position:sticky;top:0;z-index:1;` → `position:static;`. `app/templates/chamados/resolver.html:49` |
| 3.2 — frase | `{{ c.frase }}` → `{{ c.resposta }}`. `app/templates/chamados/resolver.html:65` |
| 3.2 — Resposta | `{{ c.resposta_lista }}` → `{{ c.resposta }}`. `app/templates/chamados/resolver.html:66` |
| 3.3 — marca | `<input type="hidden" name="ver_todos" value="{{ filtros.ver_todos }}">` → linha removida. `app/templates/chamados/resolver.html:17` |
| 3.4 — feedback | `indicador.hidden = !ativo;` → `indicador.hidden = true;`. `app/templates/chamados/partials/_js_resolver.html:28` |
| 3.4 — trava | `controle.disabled = true;` → `controle.disabled = false;`. `app/templates/chamados/partials/_js_resolver.html:41` |
| 3.4 — links | `link.inert = ativo;` → `link.inert = false;`. `app/templates/chamados/partials/_js_resolver.html:49` |
| 3.5 — data | `if (navegando || !form.checkValidity()) return;` → `if (navegando) return;`. `app/templates/chamados/partials/_js_resolver.html:183` |
| 3.6 — recuperação | `tela.querySelector('[data-filtro-resolver]').reset();` → linha removida. `app/templates/chamados/partials/_js_resolver.html:167` |
| 3.7 — sobrevivente | `data-primeiro-resposta="{{ primeiro.resposta_lista }}"` → `data-primeiro-resposta="{{ primeiro.resposta }}"`. `app/templates/chamados/partials/_resolver_pessoa.html:8` |
| 3.7 — dica | `dica.title = 'Aberto em ' + dados.primeiroAbertura;` → linha removida. `app/templates/chamados/partials/_js_resolver.html:405` |
| 3.8 — texto de HE | `{{ it.numero_texto\|default:it.numero }}` → `{{ it.numero }}` no ramo optativo. `app/templates/core/_barra_gestao.html:67` |
| 3.8 — delta | `pilula.dataset.numero = atual;` → `pilula.dataset.numero = Number(numero.textContent) + delta;`. `app/templates/chamados/partials/_js_resolver.html:376` |
| 3.9 — marco | `const link = pagina.cloneNode();` → `const link = document.createElement('a'); link.href = tela.dataset.urlInicio;`. `app/templates/chamados/partials/_js_resolver.html:337` |
| D1-A/B | `const vigente = () => geracao === geracaoBusca;` → `const vigente = () => true;`. `app/templates/chamados/partials/_js_resolver.html:105` |
| D1-C/D | `if (explicita) while (gravando.size) await new Promise(resolve => liberarBusca.add(resolve));` → linha removida. `app/templates/chamados/partials/_js_resolver.html:120` |
| D1-E | `if (navegando \|\| !secao?.isConnected \|\| (confirmado && (!form.isConnected \|\| !gavetaVisivel(secao)))) return;` → retirar `navegando \|\|`. `app/templates/chamados/partials/_js_resolver.html:568` |
| D1-F | `fecharDrawer();  // também aposenta a abertura pendente` → linha removida. `app/templates/chamados/partials/_js_resolver.html:154` |
| D1-G | `if (recorteLido !== recorte) return;` → linha removida no tratamento de falha. `app/templates/chamados/partials/_js_resolver.html:450` |
| D1-H | `tela.querySelector('[data-filtro-resolver]').reset();` → linha removida. `app/templates/chamados/partials/_js_resolver.html:167` |
| D1-I | `destino \|\| tela.dataset.urlAtual` → `destino \|\| tela.dataset.urlInicio`. `app/templates/chamados/partials/_js_resolver.html:123` |
| D1-J | `if (versao !== revisao) continue;` → linha removida. `app/templates/chamados/partials/_js_resolver.html:143` |
| D1-K | `if (fim) preencherFim(fim);` → linha removida. `app/templates/chamados/partials/_js_resolver.html:92` |

## Testes antigos alterados [nao verificado]

- `app/core/tests/test_smoke_resolver.py:27` — substituição da captura do submit nativo pela observação das portas reais; em `:302`, ampliação da conferência da linha de HE.
- `app/core/tests/test_smoke_resolver_portas.py:92,122,407,455,502,535,584,956` — instrumento preparado para o endereço efetivo, contador numérico e navegação no mesmo documento.
- `app/core/tests/test_smoke_painel_campo.py:45,82` — conferência da largura e ausência de rolagem lateral.
- `app/chamados/tests/test_resolver_decide.py:383,394,514` — abertura das exceções sem dia em ver todos.
- `app/chamados/tests/test_resolver_atos.py:63,84,199` — mesmo ajuste nas exceções sem dia.
- `app/chamados/tests/test_resolver_lista_autoridades.py:84,199,204` — abertura dessas exceções em ver todos, pela função `comparar`.

## Verificação entregue

- Seis testes novos, com **12 aberturas de navegador previstas**, pelas duas cascas. `app/core/tests/test_smoke_resolver_lista.py:65,160,218,255,345,435`; `app/core/tests/test_smoke_resolver_portas.py:92`.
- AST dos sete arquivos Python alterados e sintaxe V8 do JavaScript de produção e das sondas novas conferidas. `app/templates/chamados/partials/_js_resolver.html:4`; `app/core/tests/test_smoke_resolver_lista.py:21`.
- RED executado, morte dos mutantes, renderização byte a byte dos demais usuários da barra e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html:100, testemunha=app/chamados/views_resolver.py:277 + primeiro enriquecido em :306, RED=app/core/tests/test_smoke_resolver_lista.py:65, quem-mais-le=lista + gaveta + barra compartilhada, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## 27/12 02:26 · sessao 272637039199 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e verificador decidir sobre o selo fora da fatia | onde: app/core/tests/test_smoke_feriado_encerramento.py:137

**Achado:** esse selo compara o resultado integral com `{'pronto': True, 'motivo': None}`. Os dois campos exigidos por C-2 e C-4 alteram essa igualdade. O selo está fora dos ARQUIVOS autorizados. A queda é prevista pela leitura, sem execução. `app/core/tests/smoke_feriado_chromium.js:56`

### Decisões construídas

- **C-1:** coleta de console, exceções e erros de Log pelo CDP. `app/core/tests/smoke_feriado_chromium.js:185` — E1, E2, E3 e E4.
- **C-2:** ambos os leitores consomem `errosConsole` do resultado. `app/core/tests/test_smoke_chromium.py:149`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:570` — E1 e E6.
- **C-3:** formatação com origem, argumentos e localização disponível. `app/core/tests/smoke_feriado_chromium.js:88` — E1 e E2.
- **C-4:** classificação por origem de rede, URL e código de falha. `app/core/tests/smoke_feriado_chromium.js:102` — E4, E6 e R11.
- **C-5:** acumulação durante toda a sessão, preservando ocorrências repetidas. `app/core/tests/smoke_feriado_chromium.js:36`, `:176` — R6, R9 e R11.
- **C-6:** a sonda do feriado registra o motivo. A asserção consome a lista do protocolo uma única vez. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:43`, `:579` — E6.
- **C-7:** R6 e R9 recebem eventos CDP do dublê. `app/core/tests/test_smoke_veredito_encerra.py:39`, `:92`, `:98`.

### Canais do protocolo

A conferência documental ficou pendente devido à proibição de rede. A documentação CDP não foi localizada na cópia.

| Canal | Contrato implementado | Referência para conferência |
|---|---|---|
| `Runtime.consoleAPICalled` | Chamadas da API console com seus argumentos | [Runtime.consoleAPICalled](https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#event-consoleAPICalled) |
| `Runtime.exceptionThrown` | Exceções JavaScript, incluindo rejeições de promessas | [Runtime.exceptionThrown](https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#event-exceptionThrown) |
| `Log.entryAdded` | Entradas de log do navegador, incluindo falhas de recursos | [Log.entryAdded](https://chromedevtools.github.io/devtools-protocol/tot/Log/#event-entryAdded) |

A ausência de duplicação entre esses canais permanece **[nao verificado]** no navegador real.

### RED esperado na BASE

| RED | Motivo previsto | Selo |
|---|---|---|
| E1 | Lista vazia, apesar do `console.error` | `test_smoke_chromium.py:242` |
| E2 | Lista vazia, apesar das duas exceções | `test_smoke_chromium.py:248` |
| E3 | Controle negativo integrado ao RED de E1–E4 | `test_smoke_chromium.py:254` |
| E4 | Ausência do erro local e do campo de recursos bloqueados | `test_smoke_chromium.py:256` |
| E5 | O filtro antigo não consome os eventos CDP do dublê | `test_smoke_veredito_encerra.py:206`, `:217`, `:234` |
| E6 | `_mede` não devolve o erro registrado pela página | `test_smoke_clique_feriado_vira_trabalho.py:615` |

Execução dos REDs **[nao verificado]**.

### Mutantes para o Code

**C-1 — apagar a captura de `console.error`.** `smoke_feriado_chromium.js:185`

```diff
-  if (method === 'Runtime.consoleAPICalled' && ['error', 'assert'].includes(params.type)) {
+  if (method === 'Runtime.consoleAPICalled' && params.type === 'assert') {
```

Mutantes adicionais independentes, nas linhas 189 e 294.

```diff
-  if (method === 'Runtime.exceptionThrown') {
+  if (false) {
```

```diff
-  await comando('Log.enable', {}, sessionId);
+  // Log desativado pelo mutante.
```

**C-1/E3 — aceitar mensagens informativas.** `smoke_feriado_chromium.js:185`

```diff
-  if (method === 'Runtime.consoleAPICalled' && ['error', 'assert'].includes(params.type)) {
+  if (method === 'Runtime.consoleAPICalled') {
```

**C-2 — restaurar a leitura antiga.** `test_smoke_chromium.py:149`

```diff
-    return resultado['veredito'], resultado['errosConsole']
+    return resultado['veredito'], [l for l in p.stderr.splitlines() if ':ERROR:CONSOLE' in l]
```

**C-3 — perder os argumentos seguintes.** `smoke_feriado_chromium.js:186`

```diff
-    errosConsole.push(linhaErro('console', params.args.map(argumentoConsole).join(' '), [nao verificado]
+    errosConsole.push(linhaErro('console', argumentoConsole(params.args[0]), [nao verificado]
```

**C-4 — perder a separação dos recursos bloqueados.** `smoke_feriado_chromium.js:196`

```diff
-    const destino = recursoBloqueado(entry) ? recursosBloqueados : errosConsole;
+    const destino = errosConsole;
```

**C-5 — descartar eventos durante a observação.** `smoke_feriado_chromium.js:176`

```diff
-    if (method && sessionId === sessao) recebeEvento(method, params);
+    if (method && sessionId === sessao && !assentando) recebeEvento(method, params);
```

**C-5 — apagar ocorrências do documento anterior.** `smoke_feriado_chromium.js:208`

```diff
   if (method === 'Page.frameNavigated' && !params.frame.parentId) {
+    errosConsole.length = 0;
```

**C-5 — deduplicar ocorrências legítimas.** `smoke_feriado_chromium.js:56`

```diff
-  veredito = {...veredito, errosConsole, recursosBloqueados};
+  veredito = {...veredito, errosConsole: [...new Set(errosConsole)], recursosBloqueados};
```

**C-6 — voltar a contar a lista duas vezes.** `test_smoke_clique_feriado_vira_trabalho.py:579`

```diff
-        self.assertEqual(erros, [], 'Erro de console durante o smoke')
+        self.assertEqual([*erros, *medidas['errosConsole']], [], 'Erro de console durante o smoke')
```

**C-7 — devolver o erro tardio ao stderr.** `test_smoke_veredito_encerra.py:92`

```diff
-        setTimeout(() => erroConsole(inicial.executionContextId, 'erro depois do veredito', 'file:///pagina.html'), 1000);
+        setTimeout(() => fs.writeSync(2, '[DUBLE:ERROR:CONSOLE] erro depois do veredito\n'), 1000);
```

### Entrega

Duas novas aberturas reais previstas pelos testes, uma compartilhada por E1–E4 e outra por E6. `test_smoke_chromium.py:215`, `test_smoke_clique_feriado_vira_trabalho.py:615` [nao verificado]

Os cinco arquivos autorizados foram editados. Validação estática Python e `git diff --check` concluídos. Sintaxe JavaScript, suite e mutantes **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=CDP (`app/core/tests/smoke_feriado_chromium.js:182`), testemunha=resultado do driver (`:56`), RED=E1–E6 e R11, quem-mais-le=abre_por_veredito e _mede, juizes novos=0, padrao=n/a (instrumento).

## 27/12 02:23 · sessao 336e6e7673c4 · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 29befa30ca25cbf9b58ac0a028cf0c37cca833aa | proximo: suite inteira e bateria de selos de host | onde: CLAUDE.md:150-154

Os seis arquivos conferem com os hashes de conteúdo do diff x_4. O commit e a base Git são [nao verificado], pois a cópia não contém `.git`. [nao verificado]

## 1. Fidelidade das quatro regras

| Regra | Laudo | Onde mora |
|---|---|---|
| Peça padrão | Conforme. O item (7) preserva o alcance e a obrigação de adotar a peça existente. | `CLAUDE.md:288-289` |
| Inteira de pre-opus | Conforme. Preserva a condição de pista cheia e exige os dois verdes da mesma volta. | `.claude/skills/suite-e-pistas/SKILL.md:28` |
| Fila livre | Conforme, incluindo as precedências e reservas aprovadas em x_3. | `.claude/skills/fila-e-dossie/SKILL.md:30` |
| Cancelamento | Conforme. Preserva a identidade da volta e acrescenta o host do aceite. | `.claude/skills/paradas-e-avais/SKILL.md:53` |

As quatro regras estão nos arquivos determinados pela tabela `ONDE MORA CADA BLOCO`. Não identifiquei ampliação ou redução textual indevida. `CLAUDE.md:105,113-116`

## 2. Compatibilidade com as regras vivas

Há sobreposições, resolvidas pelo alcance específico das novas regras.

- **Regra 1.** A L-123 exige nomear o padrão realizado pela cura. A pergunta (7) exige verificar se existe uma peça de mercado que possa ser adotada. São obrigações distintas. `app/docs/LEIS.md:146`, `CLAUDE.md:288-289`
- **Regra 2.** A VOLTA DO MEIO já exige recorte antes do verificador e da inteira. A nova regra condiciona também o despacho da inteira ao verificador verde quando as duas pistas estão cheias. `CLAUDE.md:150-154`, `.claude/skills/suite-e-pistas/SKILL.md:28`
- **Regra 3.** VAGA-NUNCA-OCIOSA manda puxar obra pronta na hora, e CODEX-ASSUME manda preencher as vagas livres. A ressalva local para pista cheia permite cumprir essas regras com entrada e dossiê. `.claude/skills/fila-e-dossie/SKILL.md:16-24,30`
- **Regra 4.** A autorização anterior já dizia “cancelar job na fila ou rodando de VOLTA SUPERADA da mesma obra”. O complemento torna obrigatório o ato imediato. Ambas estão na mesma linha. `.claude/skills/paradas-e-avais/SKILL.md:53`

O corte posterior manda expressamente seguir a PECA-E-PISTA como está, respeitando as reservas da ORDEM VIVA. `app/docs/CORTES.md:967,1007-1008`

## 3. ENTRADA-DE-OBRA

Conforme o diff x_4, os itens (1) a (6) permanecem letra por letra. O fechamento foi deslocado para depois do item (7). Os hashes das duas linhas deslocadas continuam presentes nas referências. `CLAUDE.md:260-291`, `bin/tests/claude_md_linhas.ref:55,628`

As remissões por número continuam corretas. Existe uma remissão histórica a `CLAUDE.md:233` que já estava desatualizada antes deste diff. `CLAUDE.md:251,263,281,284`, `app/docs/CORTES.md:991`

## 4. Significado de pista cheia

**Fila 1 — A medida de ocupação precisa ser conciliada com a PISTA-PESO.**

Os dois textos usam exatamente a mesma condição. Uma pista fora do ar não conta como ocupada, conforme a decisão registrada. `app/docs/RELATO.md:11357`, `.claude/skills/suite-e-pistas/SKILL.md:28`, `.claude/skills/fila-e-dossie/SKILL.md:30`

Hoje coexistem duas medidas:

- `bin/suite.sh` consulta `ping` e `estado` de cada host. Considera haver vaga quando `rodando + fila < 2`. `bin/suite.sh:496-516`
- O servidor da pista admite jobs pela soma dos pesos em relação aos núcleos disponíveis. Seu `ping` publica `nucleos`, `peso_voo` e `peso_fila`. `bin/pista.sh:85-101,178-185,309-315`

A PISTA-PESO foi registrada como instalada nas duas pistas em 24/12. `app/docs/CORTES.md:449,938`

Uma pista de dez núcleos com uma inteira de peso oito não comporta outra inteira de peso oito, embora o estimador antigo indique vaga. A interpretação registrada em 13/12 precisa ser atualizada para esse caso.

As consultas existentes são `ssh pista3 ping`, `ssh pista3 estado`, `ssh pista ping` e `ssh pista estado`. `bin/suite.sh:394,501-505,553`

O estado efetivo das pistas é [nao verificado].

## 5. Cancelamento

O comando `ssh <host-do-aceite> cancela <id>` atua sobre um pedido identificado individualmente.

- O aceite fornece host, ID e SHA. `bin/suite.sh:670-678`
- O servidor procura o ID exato. `bin/pista.sh:77-82,326-327`
- O cancelamento grava no diretório daquele pedido e, se estiver rodando, tenta matar apenas o container `pista_<id>`. `bin/pista.sh:254-273`

O comando não autentica a pertença do ID à obra. Cabe à sessão retirar o host e o ID do aceite da volta superada. Um `kill` sem confirmação conserva a reserva. `bin/pista.sh:257,269-273`

A primeira aplicação registrada cancelou o job `1213202749_4a743f01`, com rc 0, quando ainda estava na fila. `app/docs/RELATO.md:11340`

## 6. Listas de referência

**Conforme.** Recalculei os hashes das seis linhas afetadas, segundo a normalização do selo.

| Linha | Hash novo, abreviado |
|---|---|
| `CLAUDE.md:288` | `e106def1` |
| `CLAUDE.md:289` | `d049f0b0` |
| `suite-e-pistas/SKILL.md:28` | `94f6be4f` |
| `fila-e-dossie/SKILL.md:30` | `8f25dc9f` |
| `paradas-e-avais/SKILL.md:53` | `95c7bb53` |

Correspondem às cinco inclusões em `bin/tests/claude_md_linhas.ref:537,555,557,787,855`.

A única retirada, `169efc1b`, corresponde exatamente à redação anterior da linha de cancelamento. A lista de nomes ganhou somente `PECA-E-PISTA-1312-2100`. `bin/tests/claude_md_regras.ref:153`

Nenhuma regra antiga foi retirada pelo diff apresentado. O procedimento de atualização corresponde ao especificado pelo selo. `bin/tests/test_claude_md_regras_preservadas.sh:118-138,149-150`

## 7. Escritores e leitores

| Componente | Papel | Referência |
|---|---|---|
| Codex construtor | Escreve CLAUDE.md e skills pelo rito da pétrea. | `CLAUDE.md:350-355` |
| Wrapper | Transporta CLAUDE.md e aplica as guardas de escrita e classificação da pétrea. | `bin/codex_pergunta.sh:274-307,345-358` |
| Selo de preservação | Compõe CLAUDE.md e skills, lê os nomes e hashes, regenera a referência de linhas. | `bin/tests/test_claude_md_regras_preservadas.sh:54-68,93-96,122-138` |
| Hook Stop | Lê BACKLOG e identifica o topo da ORDEM VIVA. | `bin/hook_stop_fila1.py:227-242,266` |
| Disjuntor | Controla agentes, espera, polling e gravação do recibo de conferência. | `bin/disjuntor.py:3686-3738,4167,4290` |
| Gerador do ESTADO | Lê os medidores de raias e interrupções, compondo o documento publicado. | `bin/gerar_estado.py:195-218,398`, `bin/relato.sh:53` |

Os selos examinados procuram títulos, comandos, cláusulas específicas ou hashes. Nenhum dos leitores examinados depende da posição antiga de “Passou pelas perguntas = obra”. `bin/tests/test_suite_sh.sh:20-35`, `bin/tests/test_agente_no_modelo.sh:357-369`, `bin/tests/test_teto_construtores_fonte_unica.sh:15-19`, `bin/tests/test_segredo_fora_do_argv.sh:34-40`

**Fila 2 — Aplicação da regra 2 nas cadeias automáticas.** A ACORDA pode despachar uma inteira já armada assim que o passo anterior ficar verde, sem verificar a ocupação das pistas ou a conclusão do verificador. A sessão precisa evitar armar essa sequência incompatível com a nova condição. O wrapper permite escolher a ordem das etapas. `bin/acorda.py:85-102`, `bin/codex_pergunta.sh:637-644`

O anexo x_5 informa 12 selos verdes e quatro defeitos plantados corretamente recusados. Execução independente e bateria integral [nao verificado].

## 8. Completude do aval

**Fila 3 — Completar a descrição dos três baldes no BACKLOG.** A linha existente registra três baldes com horas, mas não nomeia “troca por padrão”, “necessário” e “morto”. Além disso, a condição de realizar a leitura depois do pouso da PAR-PELO-TURNO ficou pendente, pois a candidata foi encerrada sem pouso. `app/docs/BACKLOG.md:3406,2198`

**Fila 4 — Completar as provas de aplicação.** As primeiras aplicações das regras 3 e 4 estão registradas no RELATO. `app/docs/RELATO.md:11424,11340`

Primeiras aplicações das regras 1 e 2, contrato de instrumento de cinco linhas e recibo gravado pelo disjuntor [nao verificado]. São exigências de conclusão documentadas em `app/docs/BACKLOG.md:3406`, `app/docs/PISTA.md:174-179` e `CLAUDE.md:239-242`.

**Conclusão:** nenhuma das quatro redações constitui bloqueio identificado. Restam as quatro observações de fila acima, a suite inteira, a bateria integral de host e, posteriormente, o rito de leitura final da pétrea. `CLAUDE.md:150-154,354-357` [nao verificado]

## 27/12 02:15 · sessao 684b92d874a9 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite na pista | onde: app/folha/tests/test_gestao_folha.py:804

## Entrega A2.1

Construção realizada sobre `fa27ee84a1fef8bd6ac988d5b12d2aa2bcd993ab`, nos nove arquivos autorizados. Sintaxe Python conferida por AST e `git diff --check` limpo. Certificação funcional [nao verificado].

## Decisões implementadas

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D1 | Recorte compartilhado — `app/folha/views_gestao.py:142` | R2, R8, R9 |
| D2 | Coluna Escala — `app/templates/folha/_gestao_lista.html:25` | R1 |
| D3 | Raio-X integral — `app/folha/views_gestao.py:171` | R2 |
| D4 | Legenda da autoridade — `app/folha/retrato_folha.py:1341` | R3 |
| D5 | Quadro Dias e seleção cumulativa — `app/folha/retrato_folha.py:1102` | R4, R5 |
| D6 | Saldo do período — `app/folha/retrato_folha.py:1528` | R5 |
| D7 | Quatro horas gravadas, consultadas na expansão — `app/folha/views_gestao.py:97` | R6, R7 |
| D8 | Vocabulário do PDF por origem — `app/folha/views_retrato.py:438` | R8 |
| D9 | PDF integral e auditável — `app/folha/views_retrato.py:505` | R8, R12 da A1 |
| D10 | Quebra opcional da barra — `app/templates/core/_barra_gestao.html:63` | R10 |
| D11 | Sete colunas e horas no detalhe — `app/templates/folha/_gestao_lista.html:10` | R10 |
| D12 | Componentes existentes de LED, legenda e gaveta — `app/templates/folha/_gestao_barra.html:8` | R3, R10 |
| D13 | Paginação anterior à projeção e consulta mensal dirigida — `app/folha/views_gestao.py:83` | R9 |
| D14 | Atalhos operacionais da A1 — `app/folha/views_gestao.py:128` | R9 |

## RED e mutantes

Motivos esperados de falha por leitura da BASE. Execução e morte efetiva dos mutantes [nao verificado].

| RED | Falha esperada na BASE | Mutante a executar |
|---|---|---|
| [R1](app/folha/tests/test_gestao_folha.py:804) | Escala dentro de Posto | Escolher vínculo antigo ou inativo. Consultar escala individualmente. |
| [R2](app/folha/tests/test_gestao_folha.py:824) | Ausência do botão Raio-X | Omitir saldo do endereço ou limitar aos IDs da página. |
| [R3](app/folha/tests/test_gestao_folha.py:853) | Legenda ausente | Fixar cores no template ou retirar legenda do parcial. |
| [R4](app/folha/tests/test_gestao_folha.py:878) | Quadro Dias ausente | Contar datas, incluir Entram e Rescisão ou atribuir um dia ao bloqueado sem dias conhecidos. |
| [R5](app/folha/tests/test_gestao_folha.py:900) | Saldo direto sem pílula | Exigir balde bloqueado, ignorar período ou limpar os outros filtros. |
| [R6](app/folha/tests/test_gestao_folha.py:940) | Horas ausentes | Trocar pessoa, competência ou substituir o mensal por soma dos dias. |
| [R7](app/folha/tests/test_gestao_folha.py:956) | Apto sem expansão e horas ausentes | Transformar ausência em zero ou ler mensal antes de verificar pertencimento. |
| [R8](app/folha/tests/test_retrato_pdf.py:355) | PDF sem origem e com vocabulário antigo | Aplicar palavras novas globalmente, ampliar Folga para Escala ou limitar o PDF à página. |
| [R9](app/folha/tests/test_gestao_folha.py:973) | Ausência da consulta mensal individual | Carregar mensais da página, consultar escalas individualmente ou calcular Raio-X na abertura. |
| [R10](app/folha/tests/test_smoke_gestao_folha.py:619) | Coluna, legenda, Dias e Raio-X ausentes | Retirar quebra, aumentar largura mínima ou esconder Escala. |

## Custo

Conta estática prevista pelo contrato, com `Q = 5 + 2C + S + P`. A consulta adicional está em `app/folha/views_gestao.py:97`.

| Estado | BASE 1 | BASE 50 | A2.1 1 | A2.1 50 |
|---|---:|---:|---:|---:|
| Fechada | Q | Q | Q | Q |
| Motivo aberto | Q | Q | Q | Q |
| Pessoa aberta | Q | Q | Q+1 | Q+1 |

SQL efetivo e tempos nas duas modalidades de empresa, documento e parcial [nao verificado]. Instrumentados em `app/folha/tests/test_gestao_folha.py:973`.

## Geometria

| Casca | Largura | Medida |
|---|---:|---|
| base.html | 1366 | [nao verificado] |
| base.html | 1920 | [nao verificado] |
| base_app.html | 1366 | [nao verificado] |
| base_app.html | 1920 | [nao verificado] |
| Ambas | 500, Atalhos | [nao verificado] |

Sondas em `app/folha/tests/test_smoke_gestao_folha.py:299`, `:619` e `:665`.

Impacto declarado no aval de 25/12 de 581 colaboradores, zero minutos e nenhuma competência com dinheiro alterado — `app/docs/CORTES.md:2214`. Confirmação empírica [nao verificado].

**LEI-AKITA:** origem=RetratoFolha e FechamentoMensal gravados, testemunha=app/folha/views_gestao.py:97 e app/folha/views_retrato.py:132, RED=app/folha/tests/test_gestao_folha.py:804, quem-mais-le=Fechamento/PDF/Raio-X, juizes novos=0, padrao=CQRS e fonte unica.

Pendente a certificação pelo Code e Opus final, conforme `CLAUDE.md:175`.

## 27/12 02:12 · sessao a002df4a6e70 · SMOKE-NAVEGADOR-NAO-FECHA · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: construir lote 2A e seguir por app | onde: app/core/tests/test_smoke_chromium.py:120

## Censo fechado

As **31 portas de x_2 continuam presentes**, com os mesmos orçamentos virtuais. São 20 em core, 3 em chamados, 3 em escala, 4 em pautas e 1 em ponto. A porta comum já está disponível em `app/core/tests/test_smoke_chromium.py:120-149`. Os 31 lançamentos estão discriminados nos pedidos abaixo.

Convenção dos pedidos:

- **DIRETA** — o resultado termina no próprio evento ou a primeira escrita já é definitiva.
- **PENDENTE** — existe texto provisório antes da conclusão. A sonda precisa sinalizar expressamente quando terminou.
- **AGREGAR** — a porta comum devolve um nó, e o leitor atual precisa de várias medidas. A própria sonda deve reuni-las num veredito terminal.

A distinção decorre do protocolo em `app/core/tests/smoke_feriado_chromium.js:67-92,260-274`.

## Pedidos de construtor

<<<BRIEF 2A-CORE-CLIQUES-SINCRONOS

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2A  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote, dentro da única fatia de x_1.

ARQUIVOS: app/core/tests/test_smoke_clique_comunicado_confirmar.py, app/core/tests/test_smoke_clique_comunicado_criar.py, app/core/tests/test_smoke_clique_comunicado_encerrar.py, app/core/tests/test_smoke_clique_console_sininho.py, app/core/tests/test_smoke_clique_criar_setor_ad.py, app/core/tests/test_smoke_clique_criar_usuario_ad.py, app/core/tests/test_smoke_clique_feriado_form.py, app/core/tests/test_smoke_clique_grupo_criar.py, app/core/tests/test_smoke_clique_grupo_salvar.py, app/core/tests/test_smoke_clique_sindicato_p5h.py, app/core/tests/test_smoke_clique_vincular_setor_usuario.py

CASO-DE-ORIGEM:

- A sonda já capturou o gesto e o processo fica vivo. A leitura deve terminar pela porta de veredito existente. `app/core/tests/test_smoke_chromium.py:120-149`.

decisoes:

- Migrar as onze funções para `abre_por_veredito(caminho, id_veredito=VEREDITO, cenario=..., observacao_ms=0)`. Preservar o prazo, as montagens, os POSTs reais reenviados pelo Client e a decodificação existente. `app/core/tests/test_smoke_chromium.py:120-149`.
- As onze sondas escrevem mais de uma vez, mas completam a captura síncrona do gesto no evento de load. As Promises devolvidas pelos stubs de fetch são posteriores à captura do pedido. Conservar essa captura. `app/core/tests/test_smoke_clique_criar_setor_ad.py:43-63`, `app/templates/core/config/usuarios_ad.html:288-333`.
- Os onze leitores extraem somente o texto do nó final do DOM. Nenhum cobra console tardio. Todos os helpers admitem `None` se o nó estiver ausente, mas os testes cobram um veredito presente ou um texto negativo determinado. O desaparecimento do nó depois da publicação continua sendo tratado pela porta comum. `app/core/tests/smoke_feriado_chromium.js:67-74`.

leitores:

- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:66` — `clica` — DIRETA, 4000 ms virtuais, quatro aberturas. Lê action, método e campos do submit, nas duas cascas e com dois comunicados. Mutante: perder `app=1`, reprovado em `:131-153`.
- `app/core/tests/test_smoke_clique_comunicado_criar.py:65` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê o formulário de publicação e o bloqueio por título vazio. Mutante: omitir o título capturado, `:99-119`.
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:66` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê o POST do comunicado escolhido e `SEM-BOTAO`. Mutante: selecionar a outra linha, `:101-123`.
- `app/core/tests/test_smoke_clique_console_sininho.py:68` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê título, corpo, CSRF e voltar. Mutante: perder voltar, `:108-132`.
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:69` — `clica` — DIRETA, 4000 ms, três aberturas. Lê empresa, competência, nome e URL. Mutante: escolher sempre a primeira empresa, `:126-140`.
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:71` — `clica` — DIRETA, 4000 ms, quatro aberturas. Lê perfil, senha e demais campos. Mutante: postar sem perfil, `:124-151`.
- `app/core/tests/test_smoke_clique_feriado_form.py:69` — `clica` — DIRETA, 4000 ms, três aberturas. Lê criação, edição e base legal. Mutante: omitir fonte, `:119-143`.
- `app/core/tests/test_smoke_clique_grupo_criar.py:71` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê nome e membro marcado. Mutante: perder membro, `:113-135`.
- `app/core/tests/test_smoke_clique_grupo_salvar.py:77` — `clica` — DIRETA, 4000 ms, três aberturas. Lê nome, membros alterados e pré-marcados. Mutante: descartar membro pré-marcado, `:141-154`.
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:80` — `clica` — DIRETA, 4000 ms, duas aberturas. Lê o checkbox marcado/desmarcado. Mutante: sempre enviar `on`, `:139-168`.
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:64` — `clica` — DIRETA, 4000 ms, três aberturas. Lê o setor escolhido e impedimentos. Mutante: enviar setor vazio, `:108-128`.
- Os orçamentos de 4000 ms constituem a janela antiga para o DOM após os cliques. A necessidade individual de quatro segundos virtuais não aparece nesses escritores. `app/core/tests/test_smoke_clique_comunicado_criar.py:39-79`, `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:38-79`.

escritores:

- `app/core/tests/test_smoke_clique_comunicado_confirmar.py:44-60` — SEM-FORM, SEM-SUBMIT, SEM-BOTAO ou JSON no submit.
- `app/core/tests/test_smoke_clique_comunicado_criar.py:39-59` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_comunicado_encerrar.py:39-60` — SEM-LINHA, SEM-BOTAO, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_console_sininho.py:40-62` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_criar_setor_ad.py:40-63` — SEM-BOTAO, SEM-EMPRESA, SEM-POST ou JSON no fetch. A Promise propositalmente pendente impede reload. Preservá-la.
- `app/core/tests/test_smoke_clique_criar_usuario_ad.py:40-65` — SEM-BOTAO, SEM-POST ou JSON no fetch.
- `app/core/tests/test_smoke_clique_feriado_form.py:42-63` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_grupo_criar.py:42-65` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_grupo_salvar.py:44-71` — SEM-FORM, SEM-POST ou JSON no submit.
- `app/core/tests/test_smoke_clique_sindicato_p5h.py:53-74` — SEM-CONTROLE, SEM-POST, SEM-BOTAO ou JSON no submit.
- `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:38-58` — SEM-FICHA, SEM-POST, SEM-BOTAO ou JSON no fetch.

leis lidas:

- Origem única, RED e contraprova. `CLAUDE.md:11-23`.
- Prazo original de 120 s. `app/core/tests/smoke_processo.py:12`.
- Protocolo terminal e observação configurável. `app/core/tests/test_smoke_chromium.py:120-149`.
- Os testes de console tardio continuam com a observação padrão. `app/core/tests/test_smoke_veredito_encerra.py:187-192`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; codigo de producao; afrouxar, pular ou apagar teste; mudar o que cada teste cobra; repetir abertura; aumentar prazo; except novo que engula erro; rodar suite ou navegador; py_compile e __pycache__; commit. [nao verificado]

ENTREGA: uma linha por porta com arquivo:linha, o que mudou, o mutante que prova que o teste ainda morde e a contagem de aberturas. São 30 aberturas neste sublote pela contagem dos leitores acima. Execução e equivalência dos resultados aguardam a sessão. [nao verificado]

BRIEF>>>

<<<BRIEF 2B-CORE-CLIQUES-ASSINCRONOS-E-GEOMETRIA

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2B  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote.

ARQUIVOS: app/core/tests/test_selo_popover_acao.py, app/core/tests/test_smoke_clique_excluir_feriado.py, app/core/tests/test_smoke_clique_ficha_setor_acao.py, app/core/tests/test_smoke_clique_ficha_usuario_acao.py, app/core/tests/test_smoke_clique_ia_perguntar.py, app/core/tests/test_smoke_clique_quadro_setores_api.py, app/core/tests/test_smoke_retratar_1366.py, app/core/tests/test_tela_do_colab_navegador_chromium.py, app/core/tests/test_volta_ao_contexto_chromium.py

CASO-DE-ORIGEM:

- Encerrar o navegador depois da medição completa, inclusive quando a sonda atravessa eventos, Promises, modais, frames ou vários painéis. `app/core/tests/smoke_feriado_chromium.js:87-92,260-274`.

decisoes:

- Usar `abre_por_veredito` com ID, cenário, dimensões e prazo originais. Depois da conclusão explícita das sondas, usar `observacao_ms=0`. Os leitores abaixo cobram a medida produzida pela própria sonda. `app/core/tests/test_smoke_chromium.py:120-149`.
- Nas sondas com texto provisório marcar `data-smoke-pendente` antes de anexar o nó. Retirar a marca somente depois do último gesto, captura e etapa de observação necessários. Finalizar também os caminhos SEM-* legítimos. `app/core/tests/smoke_feriado_chromium.js:260-274`.
- Uma Promise necessária que deixou de resolver deve continuar derrubando o teste. Não confundir conclusão negativa observada com ausência de medição. `app/core/tests/test_smoke_veredito_encerra.py:172-196`.
- Priorizar os eventos já existentes. Quando a ausência de um efeito ou a expiração de um intervalo fizer parte da medida, conservar o checkpoint correspondente.

leitores:

- `app/core/tests/test_selo_popover_acao.py:156` — `_mede` — DIRETA, 3000 ms virtuais. Três aberturas. Geometria após `toggle`, dimensões 1366×768 e 1024×768. Exige medida presente. Mutante: componente ausente com painel cravado, `:174-199`.
- `app/core/tests/test_smoke_clique_excluir_feriado.py:71` — `clica` — PENDENTE, 4000 ms. Três aberturas. Confirmação, cancelamento e ausência de botão. Lê JSON ou SEM-*. Mutante: cancelar e postar, `:128-134`.
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:84` — `clica` — PENDENTE, 4000 ms. Seis aberturas. Renomear, ativar/desativar, excluir, cancelar. Mutante: cancelar e excluir, `:175-178`.
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:84` — `clica` — PENDENTE, 4000 ms. Seis aberturas. Dados, ativo e troca de senha. Mutante: cancelar e desativar, `:164-171`.
- `app/core/tests/test_smoke_clique_ia_perguntar.py:134` — `sonda_no_chromium` — PENDENTE, 6000 ms. Quatro aberturas. Pedido, bolhas, Enter durante espera, conclusão com sucesso/erro e novo Enter. Mutante: destravar antes de concluir, `:203-222`.
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:72` — `clica` — PENDENTE, 4000 ms. Cinco aberturas. Montagem do quadro, concessão, revogação, ausência de setor inativo e trilha. Mutante: inverter valor do checkbox, `:130-145`.
- `app/core/tests/test_smoke_retratar_1366.py:95` — `_abre` — DIRETA, 4000 ms. Duas aberturas. Lê todos os popovers percorridos, ações, bordas e scroll. Exige JSON. Mutante: retirar a marcação do painel de retratar, `:167-178`.
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:22` — `_rodar` — DIRETA, 2500 ms virtuais, prazo externo de **60 s**. Onze aberturas. Lê submit único, restauração, iframe recarregado, formulário sem script, conclusões de onboarding e quatro falhas recuperáveis. Mutante: manter botão desabilitado após recusa, `:395-412`.
- `app/core/tests/test_volta_ao_contexto_chromium.py:13` — `test_envio_nativo_e_programatico_preservam_o_recorte_e_o_scroll` — DIRETA, 2500 ms, prazo externo de **60 s**. Uma abertura. Lê scroll e três envelopes. Passar a URI `file:` inteira com query e fragmento, que a porta aceita. Mutante: omitir o envelope programático, `:81-95`.
- Todos leem a medida final. Os cinco helpers de clique podem devolver `None` quando ausente; seus testes exigem JSON ou texto negativo explícito. Os outros quatro exigem a presença da medida. `app/core/tests/test_smoke_clique_ia_perguntar.py:149-153,175-222`, `app/core/tests/test_selo_popover_acao.py:167-192`, `app/core/tests/test_smoke_retratar_1366.py:103-107`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:34-37`, `app/core/tests/test_volta_ao_contexto_chromium.py:78-95`.

escritores:

- `app/core/tests/test_selo_popover_acao.py:139-151` — escreve MEDIDA uma vez depois de `await toggle`. Já usa o evento correto. Nenhuma espera fixa necessária.
- `app/core/tests/test_smoke_clique_excluir_feriado.py:43-65` — SEM-BOTAO, SEM-CAIXA, SEM-POST e JSON no submit. Espera de 50 ms antes de responder à caixa. Pode conservar os 50 ms e concluir após a resposta e suas microtarefas. A caixa abre sincronamente e confirma por Promise. `app/templates/core/_dialogo.html:172-195,224-242`.
- `app/core/tests/test_smoke_clique_ficha_setor_acao.py:49-78` — textos SEM-* e JSON do fetch. Confirmações esperam 50 ms; renomear é imediato. Mesmo protocolo de modal.
- `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:47-78` — mesma sequência. Preservar captura de fetch e conclusão do Cancelar. Custo de até 50 ms por abertura com confirmação.
- `app/core/tests/test_smoke_clique_ia_perguntar.py:69-126` — publica SEM-COPILOTO inicialmente, depois da espera de 400 ms publica JSON; a segunda sonda atravessa a resposta adiada. Pode publicar pela conclusão real observada nas bolhas e no atributo `disabled` do botão. A cadeia real termina em `env.disabled=false`. `app/templates/core/_copiloto.html:173-191`. Para espaços, observar a ausência de envio. Se mantiver a espera, custa 1,6 s nas quatro aberturas.
- `app/core/tests/test_smoke_clique_quadro_setores_api.py:41-66` — SEM-BOTAO, SEM-CAIXA, SEM-POST e JSON; espera 300 ms pelo quadro. Pode observar `drawerBody` ser preenchido, inclusive quando concluído sem a caixa do setor inativo. `app/templates/core/config/usuarios_ad.html:341-378`. Espera preservada custa 1,5 s nas cinco aberturas.
- `app/core/tests/test_smoke_retratar_1366.py:43-83` — publica JSON uma vez, após percorrer todos os `details`, com 30 ms por painel. Trocar a espera pelo `toggle` de abertura e garantir o fechamento antes de avançar. O componente posiciona no próprio evento. `app/static/js/popover-acao.js:162-169`. Se mantiver a espera, custa 0,03 s por painel por abertura; quantidade renderizada [nao verificado].
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:104-190,226-247,299-306,363-391` — nó inicialmente vazio, uma escrita final por cenário. Usa MessageChannel, microtarefas, load de iframe e temporizadores controlados pelo teste. Não substituir essa simulação por espera real.
- `app/core/tests/test_volta_ao_contexto_chromium.py:39-64` — nó vazio, preenchido uma vez após executar os quadros agendados e três gestos. Preservar o controle de `requestAnimationFrame`.

leis lidas:

- `CLAUDE.md:11-23`.
- Conservação do primeiro sinal terminal e releitura do documento principal. `app/core/tests/test_smoke_chromium.py:120-149`.
- Veredito provisório, erro, prazo e navegação. `app/core/tests/test_smoke_veredito_encerra.py:168-216`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; codigo de producao; afrouxar, pular ou apagar teste; mudar o que cada teste cobra; repetir abertura; aumentar prazo; except novo que engula erro; rodar suite ou navegador; py_compile e __pycache__; commit. [nao verificado]

ENTREGA: uma linha por porta com arquivo:linha, o que mudou, quando fica terminal, o custo de espera ainda presente e o mutante que prova que o teste ainda morde. Total de 41 aberturas pelos leitores acima. [nao verificado]

BRIEF>>>

<<<BRIEF 2C-CHAMADOS

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2C  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote.

ARQUIVOS: app/chamados/tests/test_smoke_clique_regularizacao_add_item.py, app/chamados/tests/test_smoke_clique_regularizacao_criar.py, app/chamados/tests/test_smoke_clique_regularizacao_del_item.py

CASO-DE-ORIGEM:

- O navegador já capturou o formulário de regularização e a leitura depende da sua saída. Usar a porta terminal comum. `app/core/tests/test_smoke_chromium.py:120-149`.

decisoes:

- As três migrações são DIRETAS. O submit é capturado durante o gesto no load. Usar `id_veredito=VEREDITO`, `observacao_ms=0`, cenário e prazo originais. Manter o reenvio para a view real.
- As três usavam 4000 ms virtuais como janela antiga do dump. Nenhum escritor tem temporizador próprio. `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:38-86`, `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:39-79`, `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:40-76`.

leitores:

- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:72` — `clica`, três aberturas. Lê inclusão, validação de data e lote fechado. Mutante: permitir submit sem data, `:130-140`.
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:65` — `clica`, duas aberturas. Lê motivo e criação do lote. Mutante: permitir motivo vazio, `:120-125`.
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:62` — `clica`, três aberturas. Lê action da linha escolhida e remoção exclusiva daquele dia. Mutante: selecionar sempre o primeiro item, `:124-135`.
- Os três leitores extraem o nó final e devolvem `None` se ausente. Os testes positivos exigem o pedido e os negativos exigem texto SEM-* determinado. `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:85-86,113-140`, `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:78-79,108-125`, `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:75-76,113-135`.

escritores:

- `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:38-68` — SEM-FORM, SEM-SUBMIT, SEM-BOTAO, JSON no submit.
- `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:39-61` — mesmos estados, com preenchimento do motivo.
- `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:40-58` — mesmos estados, com clique do item escolhido.

leis lidas:

- `CLAUDE.md:11-23`.
- `app/core/tests/test_smoke_chromium.py:120-149`.
- `app/core/tests/smoke_processo.py:12`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; codigo de producao; afrouxar, pular ou apagar teste; mudar o que cada teste cobra; repetir abertura; aumentar prazo; except novo que engula erro; rodar suite ou navegador; py_compile e __pycache__; commit. [nao verificado]

ENTREGA: uma linha por porta com arquivo:linha, o que mudou e o mutante que prova que o teste ainda morde. Oito aberturas. [nao verificado]

BRIEF>>>

<<<BRIEF 2D-ESCALA

PAPEL: construir  
OBRA: SMOKE-NAVEGADOR-NAO-FECHA, lote 2D  
BASE: @H@. COPIA: @W@  
APETITE: uma passada neste sublote, após o pouso da EC141-JORNADA-42H quanto ao O122. [nao verificado]

ARQUIVOS: app/escala/tests/test_o122_etapa2_clique.py, app/escala/tests/test_smoke_clique_folga_calendario.py, app/escala/tests/test_smoke_clique_wizard_preview.py

CASO-DE-ORIGEM:

- Estas portas observam trocas HTMX, confirmações sucessivas e pedidos disparados por temporizadores. A conclusão deve representar a conclusão desses gestos. `app/escala/tests/test_o122_etapa2_clique.py:69-129`, `app/escala/tests/test_smoke_clique_folga_calendario.py:50-98`, `app/escala/tests/test_smoke_clique_wizard_preview.py:46-86`.

decisoes:

- O122 — manter pendente o nó `o122-veredito` até `registra`. A recarga acontece antes do primeiro veredito terminal. A espera de `htmx:afterSettle` já é por evento. Preservar a leitura do documento recarregado, a acusação de pedido inesperado e a distinção entre afterSwap e afterSettle. `app/escala/tests/test_o122_etapa2_clique.py:32-129`.
- Folga — AGREGAR. Hoje `_dom` devolve stdout completo, e `clica` extrai quatro nós. A porta comum devolve um só. Reunir na sonda um JSON terminal contendo veredito do POST, primeiro modal, segundo modal e grades visíveis. Preservar a assinatura e os valores devolvidos por `clica` e `repete`, inclusive os `None` internos. `app/escala/tests/test_smoke_clique_folga_calendario.py:192-244`.
- Na folga, terminar somente depois de todas as etapas agendadas. Capturar o primeiro POST não encerra a sonda. O teste da autorização barrada pelo required precisa medir o segundo modal. `app/escala/tests/test_smoke_clique_folga_calendario.py:79-96,380-392`.
- Wizard — PENDENTE. A sonda esc

[truncado em 20000 de 36425 caracteres]

## 27/12 02:12 · sessao f8ed6bdb79f0 · PECA-E-PISTA-1312-2100 · construtor · origem=Code

RESUMO: verde | proximo: verificador Codex e opus final com APROVA-DIFF | onde: CLAUDE.md:288 [nao verificado]

### Entrega

**P-1 — `CLAUDE.md:288-291`**

> (7) PECA PADRAO (PECA-E-PISTA-1312-2100)? Obra de bin/, .claude/, hook, wrapper, pista ou rito de pouso responde se ja existe peca padrao de mercado que faz isso. Existindo, a obra e adota-la. [nao verificado]

Fechamento deslocado literalmente para depois do item (7).

**P-2 — `.claude/skills/suite-e-pistas/SKILL.md:28`**

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a inteira de pre-opus so entra depois do recorte e do verificador Codex verdes da mesma volta. A inteira de pouso segue a regra propria. [nao verificado]

**P-3 — `.claude/skills/fila-e-dossie/SKILL.md:30`**

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a fila livre, respeitados o topo, as precedencias e as reservas da ORDEM VIVA vigente, segue com entrada e dossie no Codex, mas nao lanca construtor nem suite de obra nova. Obra em voo segue. [nao verificado]

**P-4 — `.claude/skills/paradas-e-avais/SKILL.md:53`**

> (declarada a volta superada, a suite dela que ainda roda se cancela no ato, pelo cancela da pista no host do aceite, PECA-E-PISTA-1312-2100) [nao verificado]

**P-5 — Referências**

- `bin/tests/claude_md_regras.ref:153` — inserido `PECA-E-PISTA-1312-2100` em ordem lexical.
- `bin/tests/claude_md_linhas.ref:537` — regenerado pelo selo existente. Cinco hashes acrescentados, um substituído pela alteração autorizada do P-4.

**P-6 —** Os três baldes constam em `app/docs/BACKLOG.md:3406`.

### RED-CERTO

| Arquivo | Base | Cura | Mutante |
|---|---:|---:|---:|
| `CLAUDE.md:288` | 0 | 1 | 0 |
| `suite-e-pistas/SKILL.md:28` | 0 | 1 | 0 |
| `fila-e-dossie/SKILL.md:30` | 0 | 1 | 0 |
| `paradas-e-avais/SKILL.md:53` | 0 | 1 | 0 |

Mutantes exercitados em memória por `grep -c`: retirada do item (7), retirada individual das duas linhas PISTA CHEIA e retirada do parêntese de cancelamento.

### Saída do selo

`bin/tests/test_claude_md_regras_preservadas.sh:138` e `:223`, executado com a cópia temporária do `CLAUDE.md`, rc 0.

```text
claude_md_linhas.ref: 941 linhas
/bin/grep: write error: Broken pipe
test_claude_md_regras: OK (207 nomes de regra preservados em CLAUDE.md+skills+PISTA.md; 16 skills com gatilho e no indice; 17 blocos de pista literais e com linha nos dois arquivos; ponteiros ancorados; 941 linhas de lei congeladas; 8 MORDE vermelhos)
```

O selo também emitiu o aviso informativo de nomes fora da referência (`bin/tests/test_claude_md_regras_preservadas.sh:149-150`).

Certificação final pelo Code e opus [nao verificado].

## 27/12 02:09 · sessao a2bb9c008d40 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir os testes antigos de exceção sem dia | onde: app/chamados/views_resolver.py:67

## Entrega

Construção do lote 2 concluída nos quatro arquivos abaixo, com 19 testes cobrindo os REDs 2.1 a 2.17. [nao verificado]

- `app/chamados/services/resolver.py:61`
- `app/chamados/views_resolver.py:67`
- `app/chamados/tests/test_resolver.py:161`
- `app/chamados/tests/test_resolver_lista.py:100`

Validação sintática por AST concluída. Execução dos REDs, mutantes, suíte e custo SQL efetivo [nao verificado]. [nao verificado]

## Achado para o Code

O período inicial autorizado também exclui, na gaveta, exceções de batida cujo contexto contém somente o tipo e a hora da tentativa, sem dia datado. Há testes anteriores, fora dos arquivos autorizados, que abrem essas exceções sem `ver_todos=1` e esperam encontrá-las. A compatibilidade dessas montagens precisa ser conferida pelo Code. [nao verificado]

- `app/chamados/tests/test_resolver_decide.py:511`
- `app/chamados/tests/test_resolver_lista_autoridades.py:180`
- `app/chamados/tests/test_resolver_atos.py:51,69,195`

A queda efetiva desses testes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | RED |
|---|---|---|
| 2.1 / L-4 | Menor início de `janela_anterior` das empresas visíveis, exclusivamente na leitura GET. `app/chamados/views_resolver.py:67` | `app/chamados/tests/test_resolver_lista.py:100,111,118,135,302` |
| 2.2 | Conservação de posto e praça existentes pelo cadastro, com `int_ou`. `app/chamados/services/resolver.py:104` | `app/chamados/tests/test_resolver_lista.py:147,160` |
| 2.3 / L-1 | Dia original preservado em `dia_do_fato`, competência da HE vinda do recorte e enriquecimento após a paginação. `app/chamados/services/resolver.py:78,87`; `app/chamados/views_resolver.py:109,260` | `app/chamados/tests/test_resolver_lista.py:229,294,327` |
| L-2 | Resposta e instante obtidos da mesma leitura composta, no corte da requisição. Idade calculada em dias. `app/chamados/services/resolver.py:176,207` | `app/chamados/tests/test_resolver_lista.py:206,229` |
| L-3 | Uma carga de supervisores pelo leitor `donos_dos_postos`. Nome curto composto pelo primeiro e último nome. `app/chamados/services/resolver.py:207` | `app/chamados/tests/test_resolver_lista.py:170,327` |
| 2.4 | Disponibilidade de HE por empresa e período, com número conhecido separado do texto de apresentação. `app/chamados/views_resolver.py:138,169,191` | `app/chamados/tests/test_resolver_lista.py:253` |
| 2.5 | Contagem dos casos no universo recortado, agrupados por pessoa. `app/chamados/services/resolver.py:119,157` | `app/chamados/tests/test_resolver_lista.py:271` |
| 2.6 / x_4 | Bitmap em base64 dentro do marco assinado, com salt novo e Anterior pela ordem vigente. `app/chamados/views_resolver.py:82,85,95,256` | `app/chamados/tests/test_resolver_lista.py:394,411,423` |
| 2.7 | Fotografia assinada de todos os casos vivos da pessoa e enriquecimento do primeiro sobrevivente. `app/chamados/views_resolver.py:268,306` | `app/chamados/tests/test_resolver_lista.py:187` |
| L-5 | Campos estáveis disponibilizados ao contexto da lista e da gaveta. `app/chamados/views_resolver.py:277,292` | `app/chamados/tests/test_resolver_lista.py:170,187,229,253` |
| L-6 | Enriquecimento limitado aos casos principais da página e leitura coletiva dos supervisores. `app/chamados/views_resolver.py:260`; `app/chamados/services/resolver.py:207` | `app/chamados/tests/test_resolver_lista.py:327,360` |

## Contrato para o lote 3

Campos de `pagina[].caso` e de `primeiro` na gaveta.

| Campo | Tipo e ausência | Fonte |
|---|---|---|
| `colab`, `posto`, `praca` | Objetos do cadastro. Posto e praça podem ser `None`. | `app/chamados/services/resolver.py:47` |
| `dia`, `abertura` | `date`. Dia pode ser `None`. | `app/chamados/services/resolver.py:82` |
| `frase` | `str`, conforme apresentador comum. | `app/chamados/services/resolver_caso.py:399` |
| `resposta_lista` | `str`, `-` para ausência, HE e Pedido. | `app/chamados/services/resolver.py:197` |
| `resposta` | `str`, apresentação usada pelos casos internos da gaveta. | `app/chamados/services/resolver.py:198` |
| `resposta_em` | `datetime` ou `None`. | `app/chamados/services/resolver.py:196` |
| `supervisor` | `str`, com fallback `sem supervisor`. | `app/chamados/services/resolver.py:207` |
| `esperando_desde` | `datetime` para chamado ou `date` para HE. | `app/chamados/services/resolver.py:215` |
| `esperando_dias` | `int`. | `app/chamados/services/resolver.py:219` |
| `competencia`, `folha` | Competência do apresentador ou `None`, acompanhada de texto `MM/AAAA` ou `-`. | `app/chamados/services/resolver.py:220` |
| `no_aparelho` | `str`, vazio quando inaplicável ou fora de Cobrar. | `app/chamados/services/resolver_caso.py:441`; `app/chamados/services/resolver.py:222` |

Contexto geral da página, em `app/chamados/views_resolver.py:277`:

- `filtros.de_data`, `filtros.ate_data` e `filtros.ver_todos`: strings, vazias quando inaplicáveis.
- `periodo_abertura`: `date` ou `None` sem empresas visíveis.
- `ver_todos_url`, `url_atual`, `limpar` e `busca`: strings de navegação.
- `proxima_pagina`, `pagina_anterior`: marcos assinados, vazios quando inaplicáveis.
- `he_medicao`: `medida`, `mista`, `ausente`, `sem_recorte` ou `sem_permissao`.
- `he_casos`: inteiro de casos conhecidos.
- `he_ausentes`: lista de nomes de empresas, possivelmente vazia.
- `quadros[].itens[].numero`: inteiro para contagens e deltas.
- `quadros` de Motivo, `itens[].numero_texto`: texto de apresentação da medição, em `app/chamados/views_resolver.py:198`.

A gaveta entrega `primeiro=None` quando esgotada e `diferenca` serializada, conforme `app/chamados/views_resolver.py:126,306,351`.

## REDs e mutantes

Os motivos de queda na BASE abaixo decorrem da leitura do código. A execução e a morte efetiva dos mutantes [nao verificado].

| RED | Motivo de queda esperado na BASE | Mutante a plantar na construção |
|---|---|---|
| 2.1 — `app/chamados/tests/test_resolver_lista.py:100` | Período ilimitado. | Em `views_resolver.py:78`, apagar `entradas['de_data'] = inicio.isoformat()`. |
| 2.2 — `app/chamados/tests/test_resolver_lista.py:111` | Ausência do início automático pelo menor corte visível. | Em `views_resolver.py:75`, calcular o mínimo somente pela empresa selecionada. |
| 2.3 — `app/chamados/tests/test_resolver_lista.py:118` | A marca `ver_todos` desaparece da busca. | Em `views_resolver.py:118`, retirar `'ver_todos': ver_todos`. |
| 2.4 — `app/chamados/tests/test_resolver_lista.py:135` | Ausência do contrato normalizado de `ver_todos`. | Em `views_resolver.py:77`, substituir `sem_data` por `'de_data' not in entradas`, preenchendo De apesar de Até explícito. |
| 2.5 — `app/chamados/tests/test_resolver_lista.py:147` | Objeto que perdeu seu caso volta a Todos. | Em `services/resolver.py:130`, retirar a inclusão das opções selecionadas pelo cadastro e recuperar o filtro pelas opções da fila. |
| 2.6 — `app/chamados/tests/test_resolver_lista.py:160` | Gaveta direta conserva filtro inexistente. | Em `services/resolver.py:109`, substituir `int_ou(..., minimo=1)` por `int(...)`. |
| 2.7 — `app/chamados/tests/test_resolver_lista.py:170,187` | Campos enriquecidos ausentes da linha e da fotografia. | Em `services/resolver.py:209`, substituir a autoridade por vínculos ativos sem excluir donos desligados. Em `views_resolver.py:306`, substituir `_enriquecer(casos[:1], agora)` por `casos[:1]`. |
| 2.8 — `app/chamados/tests/test_resolver_lista.py:206` | Resposta da lista sem o instante associado à apresentação. | Em `services/resolver.py:182`, retirar `agora=agora` de `DecisaoPergunta.composta`, permitindo resposta posterior ao corte. |
| 2.9 — `app/chamados/tests/test_resolver_lista.py:229` | Idade, folha e resposta específica da lista ausentes. | Em `services/resolver.py:216`, retirar a condição do lado Resolver. Em `:78`, substituir competência do recorte pelo mês civil do dia. Em `views_resolver.py:112`, passar o dia exibido ao C14. |
| 2.10 — `app/chamados/tests/test_resolver_lista.py:253` | Disponibilidade de HE ausente do contexto. | Em `views_resolver.py:159`, substituir o registro de recorte ausente por `medidos = True`. |
| 2.11 — `app/chamados/tests/test_resolver_lista.py:271` | Contagens de abertura incluem casos antigos e sem dia. | Em `services/resolver.py:139`, apagar o recorte pelo dia antes da contagem. |
| 2.12 — `app/chamados/tests/test_resolver_lista.py:294` | Frase comum ausente da página. | Em `services/resolver.py:44`, admitir os verbos `None` como Resolver, tornando `gps_ausente` acionável. |
| 2.13 — `app/chamados/tests/test_resolver_lista.py:302` | `ver_todos` ausente da busca da gaveta. | Em `views_resolver.py:432`, substituir `_leitura(request.POST)['entradas']` pela leitura GET que injeta período. A prova inspeciona as entradas do ato real e a recusa de minutos obsoletos. |
| 2.14 — `app/chamados/tests/test_resolver_lista.py:327,360` | Enriquecedor ainda não acionado pela lista. | Em `views_resolver.py:113`, chamar `enriquecer_casos` separadamente para cada caso. Em `services/resolver.py:209`, mover a consulta de supervisão para dentro do laço. |
| 2.15 — `app/chamados/tests/test_resolver_lista.py:394` | Busca assinada sem distinção de `ver_todos`. | Em `views_resolver.py:100`, retirar `if filtro_anterior == busca`. |
| 2.16 — `app/chamados/tests/test_resolver_lista.py:411` | Marco compacto e seu leitor ausentes. | Em `views_resolver.py:85,95`, restaurar a lista de PKs em lugar do bitmap, nos dois lados da serialização. |
| 2.17 — `app/chamados/tests/test_resolver_lista.py:423` | Anterior usa ordem histórica dos vistos, inclusive depois de alteração da ordem vigente. | Em `views_resolver.py:258`, substituir `[-recuo:]` por `[:recuo]`. |

## Consultas de 1 e 50 pessoas

Orçamento pela leitura do código, no cenário homogêneo autorizado.

| Componente | 1 pessoa | 50 pessoas |
|---|---:|---:|
| Enriquecedor do lote 1 | C | C |
| Supervisor | 1 | 1 |
| Idade e formatação da folha | 0 | 0 |
| Disponibilidade dos retratos de HE | K | K |

`C` corresponde à carga coletiva do apresentador e `K` às consultas de competência por empresa para distinguir os retratos ausentes dos atalhos de zero omitidos pela Central. Ambas são independentes da quantidade de linhas no cenário homogêneo. `app/chamados/services/resolver_caso.py:399`; `app/chamados/services/resolver.py:207`; `app/chamados/views_resolver.py:138`; `app/ponto/services/gestao_he.py:505`.

A prova captura as consultas do enriquecedor, do supervisor e da tela completa para 1, 50 e 51 pessoas, exigindo que somente 50 sejam enriquecidas. Há também comparação com motivos, empresas e competências misturados. `app/chamados/tests/test_resolver_lista.py:327,360`.

Totais absolutos e igualdade efetivamente medida [nao verificado].

## Testes existentes alterados pelo aval [nao verificado]

Exclusivamente os previstos na tabela de x_3, localizados em `app/chamados/tests/test_resolver.py:161,171,188,236,265,276,331,362,438,544,550`.

LEI-AKITA: origem=app/chamados/services/resolver.py:119 e app/chamados/views_resolver.py:67, testemunha=dias_do_fato + enriquecer_casos + DecisaoPergunta.composta + donos_dos_postos + janela_anterior, RED=app/chamados/tests/test_resolver_lista.py:100, quem-mais-le=lista e gaveta, juizes novos=0, padrao=Single Source of Truth / Clock Injection (app/docs/GLOSSARIO.md:11,20).

## 27/12 02:07 · sessao 5fa18e4db914 · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: verde | divergencias 0 | proximo: construtor Codex com as correcoes abaixo | onde: CLAUDE.md:255 [nao verificado]

## 1. As duas dúvidas

- **Pista fora:** resposta correta. O código distingue pista fora de pista ocupada. As regras 2 e 3 exigem ocupação confirmada nas duas pistas, com `rodando + na fila >= 2` em cada uma. `bin/suite.sh:504` `bin/suite.sh:514` `app/docs/RELATO.md:11357`
- **Topo da ORDEM VIVA:** resposta correta, observadas as precedências e reservas posteriores da ORDEM VIVA vigente. A aplicação à fila livre já foi registrada como decisão pela lei. `.claude/skills/fila-e-dossie/SKILL.md:25` `app/docs/RELATO.md:11358` `app/docs/CORTES.md:967` `app/docs/CORTES.md:1007`

## 2. As quatro regras

**(1) ENTRADA-DE-OBRA — aprovada com ajuste de posição.**

O número (7) está correto. Nesta cópia, porém, `Passou pelas perguntas = obra` aparece **antes** do item (6). Insira o texto proposto após `CLAUDE.md:289` e mova as duas linhas de fechamento, `CLAUDE.md:282–283`, para depois do (7), preservando seus textos. [nao verificado]

Os três baldes já constam na linha da obra no BACKLOG. A PAR-PELO-TURNO foi posteriormente encerrada sem pouso. Portanto, a condição original para realizar a leitura continua pendente. `app/docs/BACKLOG.md:3406` `app/docs/BACKLOG.md:2198`

**(2) Inteira de pre-opus — aprovada como proposta.**

Lugar e alcance corretos. Recorte e verificador verdes da mesma volta condicionam o despacho quando ambas as pistas estão cheias. `.claude/skills/suite-e-pistas/SKILL.md:20` `CLAUDE.md:150` `app/docs/PROMPTS.md:3906`

**(3) Fila livre — aprovada com ressalva explícita.**

Texto mínimo corrigido para inserir após `.claude/skills/fila-e-dossie/SKILL.md:29`:

> PISTA CHEIA (PECA-E-PISTA-1312-2100): com as vagas de pista3 e da pista 2 todas ocupadas, a fila livre, respeitados o topo, as precedencias e as reservas da ORDEM VIVA vigente, segue com entrada e dossie no Codex, mas nao lanca construtor nem suite de obra nova. Obra em voo segue. [nao verificado]

Fundamento em `.claude/skills/fila-e-dossie/SKILL.md:16`, `app/docs/CORTES.md:967` e `app/docs/CORTES.md:1007`.

**(4) Volta superada — aprovada com complemento literal.**

No item (a), em `.claude/skills/paradas-e-avais/SKILL.md:53`, usar o parêntese:

> (declarada a volta superada, a suite dela que ainda roda se cancela no ato, pelo cancela da pista no host do aceite, PECA-E-PISTA-1312-2100) [nao verificado]

A porta de cancelamento já existe e o host e job são identificados no aceite. `bin/pista.sh:254` `bin/suite.sh:678`

## 3. Compatibilidade com as regras vivas

| Regra | Resultado |
|---|---|
| VAGA-NUNCA-OCIOSA | Ressalva local resolve. `.claude/skills/fila-e-dossie/SKILL.md:16` |
| CODEX-ASSUME | Ressalva local resolve. `.claude/skills/fila-e-dossie/SKILL.md:22` |
| ROTA-PISTA3 | Compatível. A nova condição precede o despacho pela rota existente. `.claude/skills/suite-e-pistas/SKILL.md:16` |
| VOLTA DO MEIO | Compatível. `CLAUDE.md:150` |
| ORDEM-VIVA-1912-1012 | A ressalva proposta preserva as precedências e reservas. `app/docs/CORTES.md:967` |
| CORTES.md:1008 | Compatível. O item imediatamente anterior manda aplicar a PECA-E-PISTA como está. Trata-se de registrar conduta anteriormente aprovada. `app/docs/CORTES.md:1007` |

O CONTRATO-DE-INSTRUMENTO permanece exigível para regra de pista, inclusive com cinco linhas no RELATO. Cumprimento [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:36` `app/docs/PISTA.md:174`

A reconferência verde está prevista expressamente no rito do AVAL-CONFERIDO. `CLAUDE.md:237–241` [nao verificado]

## 4. Selos e referências

O selo principal dos quatro arquivos é `bin/tests/test_claude_md_regras_preservadas.sh:93`, que compõe CLAUDE.md e todas as skills.

Outros selos que leem esse conjunto:

- `bin/tests/test_teto_construtores_fonte_unica.sh:15`
- `bin/tests/test_agente_no_modelo.sh:357`
- `bin/tests/test_segredo_fora_do_argv.sh:34`
- `bin/tests/test_suite_sh.sh:20`

**Referências no mesmo commit** [nao verificado]

- `claude_md_linhas.ref` — regenerar pelo `--escrever-linhas`, incorporando as inserções e a linha alterada do item (a). Mover linhas intactas preserva seus hashes. `bin/tests/test_claude_md_regras_preservadas.sh:116–138`
- `claude_md_regras.ref` — acrescentar `PECA-E-PISTA-1312-2100` em ordem lexical. O selo informa nomes novos e orienta sua inclusão no commit. `bin/tests/claude_md_regras.ref:152–155` `bin/tests/test_claude_md_regras_preservadas.sh:149–150`
- `pista_blocos.ref` — nenhuma alteração necessária, pois os blocos de PISTA.md permanecem intactos. `bin/tests/test_claude_md_regras_preservadas.sh:76–85`

A bateria de host é exigível pelo escopo deste diff. `CLAUDE.md:150–153`

## 5. PRONTO e pendências

- **Regra 4:** o RELATO já registra o cancelamento da inteira_j1, na pista 2, job `1213202749_4a743f01`, com rc 0. Registra que estava na fila no momento do cancelamento. `app/docs/RELATO.md:11340`
- **Regra 3:** aplicação já registrada às 22:13. `app/docs/RELATO.md:11424`
- **Regras 1 e 2:** comprovação da primeira aplicação [nao verificado].
- Hash Git da cópia, estado atual das pistas, recibo da reconferência e resultado dos selos [nao verificado].

**Conclusão:** o texto pode seguir para construção com as correções indicadas, pelo rito integral da pétrea. `CLAUDE.md:348–357`

_7326 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
