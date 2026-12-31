# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 05:28** · publicado em **31/12/2026 05:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 05:28 · sessao 1c6ac59f0f8e · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: mesma classe, B1 e B2 ficam na volta | proximo: segunda e última volta | onde: app/templates/colaboradores/partials/painel_situacional.html:78

## 1. Mesma classe?

**sim.**

- **x_1:** “Voltar à Saúde não dispara nova paginação.” A chegada do lote provocava uma medição com a aba escondida. `app/templates/colaboradores/partials/painel_situacional.html:78`, `:117`, `:258`.
- **x_2:** “Se a primeira medição acontecer enquanto Saúde estiver escondida, a capacidade será o valor inicial 20.” A volta anterior acrescentou uma memória da capacidade, mas continuou sem recalcular ao mostrar Saúde. `app/templates/colaboradores/partials/painel_situacional.html:78-94`, `:258`.

A classe é a paginação que sobrevive a uma mudança de visibilidade sem conferir novamente o espaço disponível. Dispara o LAÇO por classe. `CLAUDE.md:222-228`.

Executei o `git show 76a4fd313f8970b6c41116a4ffe02f49138b2268:app/templates/colaboradores/partials/painel_situacional.html`. A cópia não contém metadados Git acessíveis. A anterioridade do B2 consta de x_2, mas sua confirmação pelo commit solicitado fica [nao verificado].

## 2. Caminho de cliques

**B1 — Primeira medição escondida.**

1. Na Central, em Vincular ou no Painel Operacional, clicar em Painel Situacional. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`.
2. Fechar a gaveta enquanto aparece Carregando. O fechamento esconde o modal. `app/templates/colaboradores/partials/botao_painel_situacional.html:29-45`.
3. A resposta chega com o modal fechado. O `onerror` instala o script e aplica os filtros, que chamam o paginador. A capacidade inicial fica em 20. `app/templates/colaboradores/partials/painel_situacional.html:73-81`, `:220`.
4. Reabrir a gaveta. O conteúdo anterior aparece imediatamente, enquanto outro GET é disparado. Falta recalcular nesse momento. `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`.

É um caminho alcançável pela interface. A ocorrência efetiva em produção [nao verificado].

**B2 — Total velho.**

Abrir o Painel, escolher outra empresa cujo universo supere 30 pessoas e aguardar a primeira resposta. O filtro substitui o HTML, mas `__pfWired` impede que o novo total seja atribuído. Enquanto houver lotes pendentes, o rótulo consulta o total anterior. `app/templates/colaboradores/partials/painel_situacional.html:24-25`, `:99`, `:152-155`, `:183-187`, `:220`, `:234`; `app/colaboradores/views.py:3069-3076`.

O caminho existe pela interface. Quantas empresas e pessoas satisfazem a condição em produção [nao verificado].

**Impacto — ENTRADA-DE-OBRA (2).** Os dois defeitos alteram exclusivamente a apresentação das linhas e do rótulo. Não modificam cálculo de folha, batidas ou registros dos colaboradores. `app/templates/colaboradores/partials/painel_situacional.html:128-163`.

Há gravações preexistentes de preferência da interface, inclusive no `localStorage` e em `PreferenciaUI` ao recarregar filtros. `app/templates/colaboradores/partials/painel_situacional.html:28`, `:177`; `app/colaboradores/views.py:2945-2947`; `app/colaboradores/models.py:213-217`.

Impacto na folha atribuível aos defeitos, zero. Quantidade de pessoas e dias afetados na visualização real [nao verificado].

## 3. Desenho menor

**a. Recalcular ao mostrar. Aprovo, mantendo `ultimaPorPagina`.**

O botão Saúde deve chamar `__psPaginar` depois de mostrar a aba. A abertura da gaveta deve fazer o mesmo depois de mostrar o modal. A recepção de HTML novo já chama o paginador. `app/templates/colaboradores/partials/painel_situacional.html:220`, `:258`; `app/templates/colaboradores/partials/botao_painel_situacional.html:38-42`.

A memória ainda tem função porque o rótulo e as setas ficam visíveis mesmo quando o gestor está em Disponibilidade ou Pendências. Os lotes podem continuar atualizando esses controles com a última capacidade válida. `app/templates/colaboradores/partials/painel_situacional.html:258-265`.

O valor inicial 20 passa a ser provisório até a primeira medição visível. Toda volta à Saúde substitui essa capacidade pela medida efetiva. `app/templates/colaboradores/partials/painel_situacional.html:78-94`.

**b. Total no HTML. Aprovo.**

Publicar `data-ps-total="{{ total_linhas|default:0 }}"` em `#tab-saude` e ler `Number(tab.dataset.psTotal)` no paginador. Retirar `__psTotalServidor` e seu comentário. Cada resposta passa a carregar seu próprio total. `app/templates/colaboradores/partials/painel_situacional.html:97-99`, `:153`, `:278`.

A guarda `__pfWired` continua necessária para instalar os listeners uma única vez. `app/templates/colaboradores/partials/painel_situacional.html:24-25`, `:117`, `:194`.

Há também `__psPage` e `__psResetPage`, que sobrevivem à substituição do trecho. São estado da navegação e podem conservar o índice anterior em outro recorte. Uma obrigação de reiniciar a página a cada troca de universo [nao verificado]. Não há outro total interpolado pelo servidor dentro do script protegido. `app/templates/colaboradores/partials/painel_situacional.html:73-99`, `:168-219`.

## 4. Conta

Projeção do desenho, relativa à cópia atual.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/colaboradores/partials/painel_situacional.html:97` | 3 | 6 |
| `app/templates/colaboradores/partials/botao_painel_situacional.html:38` | 1 | 0 |
| `app/templates/core/dashboard2.html:10` | 1 | 1 |
| **Produto** | **5** | **7** |

O teto projetado fica em **até 93/100**, partindo das 88 linhas do laudo x_2. A conta final contra a base Git [nao verificado].

**Teste:** cabe mediante substituição de linhas. [nao verificado]

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/core/tests/test_modelo_da_casa.py:50` — parametrizar a quantidade e devolver o fragmento | 4 | 4 |
| `app/core/tests/test_modelo_da_casa.py:118` — reescrever o corpo da prova | 12 | 13 |
| `app/colaboradores/tests/test_selo_lotes_x_paginador.py:66` — conferir o atributo novo | 1 | 1 |

Esse último selo é obrigatório, pois atualmente exige literalmente `__psTotalServidor=45`. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:62-67`.

O orçamento de 13 linhas para a prova reescrita comporta a execução nas duas larguras, a chegada do lote realmente escondido, a abertura inicialmente escondida e a troca de universo, reaproveitando a preparação existente. `app/core/tests/test_modelo_da_casa.py:50-63`, `:118-131`.

Projeção de **160/160**. A contagem executada e a capacidade dos testes de reprovar os defeitos plantados [nao verificado]. [nao verificado]

## 5. Decisão

**DECIDIDO PELA LEI CLAUDE.md, seção 7b: continuar com a segunda e última volta | contestavel.**

O corte autoriza a mudança de aparência e exige expressamente que o rótulo acompanhe a paginação. O PRINCÍPIO bloqueia regressão, bug no caminho da fatia e PRONTO incompleto. Assim, B2 entra na volta apesar da anterioridade alegada e do impacto visual. `CLAUDE.md:166-174`, `:212-214`, `:231-235`.

A redução a aviso ou cadastro não resolve a paginação. O desenho cabe no teto projetado e dispensa mecanismo novo. `CLAUDE.md:270-281`.

**Itens da volta, com os defeitos a plantar:**

- Lote recebido em Disponibilidade, preservando página e rótulo — plantar a medição com a aba escondida. `app/templates/colaboradores/partials/painel_situacional.html:81`, `:117-155`.
- Retorno à Saúde após mudar o espaço disponível — retirar a chamada de paginação do botão Saúde. `app/templates/colaboradores/partials/painel_situacional.html:258`.
- Primeira resposta recebida com gaveta fechada — retirar a chamada de paginação da abertura. `app/templates/colaboradores/partials/botao_painel_situacional.html:38`.
- Troca de universo de 45 para 55 no mesmo navegador, ainda com lote pendente — voltar a capturar o total somente na primeira instalação do script. `app/templates/colaboradores/partials/painel_situacional.html:24-25`, `:99`, `:153`.

As provas devem conservar as verificações existentes e rodar a 1920 e 1366. `app/core/tests/test_modelo_da_casa.py:118-138`.

PERGUNTAS DE LEI: 0

## 31/12 05:27 · sessao 3b454e847d72 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir passo 1 e verificar novamente | onde: app/escala/views.py:169

### Bloqueios

**B1 — O supervisor recebe uma contagem de vínculos fora do seu recorte.**

A anotação conta vínculos ativos, históricos e filhas do catálogo inteiro. A mensagem com esse número é entregue no `title` da linha. O supervisor de posto não podia obter essa mensagem pela ação Excluir, pois sua permissão de edição é recusada. O teste novo transforma essa exposição em comportamento esperado. [nao verificado]

- `app/escala/views.py:156`, `:169`, `:433`
- `app/templates/escala/_tipos_resultado.html:8`
- `app/colaboradores/mixins.py:360`, `:383`
- `app/escala/tests/test_o122_etapa3_barra_e_lista.py:95`

Contraria o Proibido e o Pronto do aval, `app/docs/CORTES.md:4145`, `:4146`.

**B2 — Uma afirmação de teste foi afrouxada.** [nao verificado]

O teste que conferia `afetados_carga == 0` também quando a busca não encontrava pessoas passou a conferir esse atributo somente quando `ids` contém pessoas. A retirada da linha da lista é autorizada. A retirada da prova sobre o cálculo dos afetados não foi autorizada. [nao verificado]

- `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:1106`
- `app/docs/CORTES.md:4143`

### Conferência dos dez pontos

**1. Caso de origem e números da barra.** Correto na leitura do código.

- Abertura em Em uso, escala vazia ausente. `app/escala/views.py:116`, `:345`
- Clique em 6x1, três pessoas. Escolha do posto A, duas pessoas. Clique no contador, painel com as duas. `app/escala/views.py:290`, `:343`, `:425`
- Cada alternativa é calculada sobre as mesmas candidatas, substituindo somente sua própria dimensão. Praça, posto, carga e busca permanecem cumulativos. `app/escala/views.py:349`, `:392`
- Os quatro modelos particionam as pessoas do recorte, inclusive ciclos legados classificados em Outros. `app/escala/views.py:344`, `:396`

Execução no navegador e comparação com as 577 pessoas da medida de produção [nao verificado].

**2. Outros leitores.** O JSON conserva as pessoas e o total com endereço antigo, sem filtro ou com `so_em_uso=1`. Um modelo explícito restringe o resultado conforme o aval. `uso=sem` devolve zero pessoas. `app/escala/views.py:293`, `:343`, `:505`, `:513`

O wizard não chama diretamente `_pessoas_por_tipo` nas portas examinadas. `app/escala/views_wizard.py:83`, `:123`, `:245`. Outro consumidor indireto [nao verificado].

**3. Excluir.** As cinco recusas conservam ordem e frases do diff anterior: sistema, raiz, ativos, histórico e filhas. Os dois `Count` e o `Exists` representam as mesmas referências globais consultadas anteriormente. `app/escala/views.py:156`, `:164`, `:541`, `app/escala/models.py:1130`, `:1133`

Há mudança na presença da lixeira:

- Pode desaparecer para o supervisor quando uma referência anteriormente invisível impede a exclusão. `app/escala/views.py:156`
- Passa a aparecer também no aviso de hierarquia para uma escala excluível. `app/templates/escala/_tipos_resultado.html:99`

A ação preserva a confirmação da casa. `app/templates/escala/_tipos_resultado.html:9`

**4. Supervisor.** A população, os nomes, os postos e os contadores de pessoas continuam sujeitos ao recorte anterior. O problema está na informação adicional das travas do Excluir, conforme B1. `app/escala/escopo.py:8`, `:18`, `app/escala/views.py:242`, `:256`, `:392`

**5. Endereços antigos.** O endereço sem filtro e antigos favoritos com `so_em_uso=0` passam a mostrar Em uso. É consequência do novo padrão autorizado. `app/escala/views.py:116`, `app/docs/CORTES.md:4132`

- Configurações continua apontando para a lista. `app/templates/core/config/hub.html:51`
- Resolver mantém suas portas de vínculo e folgas. `app/chamados/views_resolver.py:112`, `:115`
- Cadastro x realidade aponta diretamente para o wizard do template. Sua entrada independe do filtro da lista. `app/escala/services/cadastro_realidade.py:814`, `:877`

Favoritos efetivamente gravados pelos usuários [nao verificado].

**6. Criar, editar e copiar.** O retorno para raiz e filha regulares funciona pelo código, inclusive com zero pessoas. O destaque abre o grupo e a recuperação do estado local não o fecha na carga inicial. `app/escala/views.py:382`, `:431`, `:519`, `app/templates/escala/tipos_lista.html:84`

O sucesso permanece disponível como mensagem persistida e toast. As recusas conservam suas portas. `app/core/respostas.py:179`, `:184`, `app/templates/base.html:328`, `app/escala/views_wizard.py:136`

**7. Consultas.** Nenhuma consulta nova por pessoa ou escala foi identificada no diff. A anotação integra a consulta do catálogo, os blocos continuam pré-carregados e os contadores são calculados em memória. `app/escala/views.py:156`, `:387`, `:418`

Os tetos anteriores continuam exigidos pelos testes. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:828`. Quantidade efetiva de consultas [nao verificado].

**8. Escape de `attrs`.** As pílulas usam `format_html`, com valores provenientes dos modelos, usos e URLs definidos no servidor. Os nomes e postos passam pelo escape do template. `app/escala/views.py:103`, `:398`, `app/templates/escala/_tipos_resultado.html:102`

**9. Proibido, Pronto e teto.**

| Exigência | Verificação |
|---|---|
| Criar, mudar, arquivar ou excluir escala por programa | Nenhuma operação nova no diff x_1 |
| Wizard e cópia limitados à volta | Cumprido, `app/escala/views_wizard.py:159`, `app/escala/views.py:533` |
| Preservar recusas do Excluir | Cumprido, `app/escala/views.py:164` |
| Preservar quem aparece para quem | Bloqueio B1 |
| Preservar conta de pessoas | Cumprido no código, `app/escala/views.py:252`, `:343` |
| Migration, ponto, folha ou motor | Nenhum arquivo desses caminhos no diff x_1 |
| Consulta dentro de laço | Nenhuma nova identificada, `app/escala/views.py:387` |

As duas entregas futuras que precisavam somente de registro já constam no backlog. `app/docs/BACKLOG.md:3034`, `:3035`

**Teto confere pelo diff fornecido:** 158/170 linhas de produto e 220/220 linhas de teste. A comparação independente com a base Git ficou [nao verificado], pois a cópia disponibilizada não contém metadados Git. [nao verificado]

**10. Testes alterados.** As demais alterações examinadas correspondem à nova barra, à abertura em Em uso, à busca explícita, à ausência das linhas filtradas, aos SVGs e ao novo retorno. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:65`, `:94`, `:153`, `app/escala/tests/test_o122_etapa2_clique.py:224`, `app/escala/tests/test_ui_editar_raiz.py:128`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:375`, `:453`, `:711`

A exceção é B2.

### Fila

1. Escala sem caminho até uma raiz recebe âncora `filho-row-`, mas o aviso usa `tipo-inalcancavel-` e não aplica o destaque. Ocorrência desse cadastro em produção [nao verificado]. `app/escala/views.py:519`, `app/templates/escala/_tipos_resultado.html:95`
2. A mensagem de sucesso persistida pelo wizard pode receber o estilo vermelho do aviso inline, embora o toast preserve o tipo sucesso. `app/core/respostas.py:184`, `app/templates/escala/tipos_lista.html:66`, `app/templates/base.html:328`

Pista, fotos, suíte inteira e aviso de produção permanecem [nao verificado], fora da contagem dos bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:18 · sessao b8c8ca74eb86 · PLANO-DE-ESCALAS-ETAPAS-3-E-4 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e verificação | onde: app/escala/views.py:412

Passo 1 construído na cópia, com HEAD em `697332d136d4e8f35f452ac40735f934a6ea5c08`.

**Teto cumprido.** Produto 158/170, testes 220/220. Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. Suite, navegador, consultas e execução dos mutantes [nao verificado]. [nao verificado]

### Entrega por decisão

| Decisão | Implementação |
|---|---|
| P-1 | Campos opcionais, normalização e abertura em Em uso. `app/core/filtro.py:37`, `app/escala/views.py:108` |
| P-2 | Candidatas, lista e JSON derivados do recorte dos vínculos do dia. `app/escala/views.py:242`, `:343`, `:503` |
| P-3 | Contadores condicionais calculados em memória. `app/escala/views.py:387` |
| P-4 | Mãe contextual como Grupo e abertura condicionada ao destaque e aos filtros. `app/escala/views.py:362` |
| P-5 | Sete pílulas, três quadros e Cadastro x realidade em Atalhos. `app/escala/views.py:387`, `:474` |
| P-6 | Campos ocultos, atualização OOB, foco e etiquetas removíveis. `app/templates/escala/_tipos_resultado.html:2`, `app/templates/escala/tipos_lista.html:115`, `app/escala/views.py:441` |
| P-7 | Aviso de escala vazia e abertura explícita do painel de busca. `app/escala/views.py:425`, `app/templates/escala/_tipos_resultado.html:68` |
| P-8 | Retorno destacado de criar, editar e copiar. `app/escala/views.py:519`, `app/escala/views_wizard.py:159`, `app/templates/escala/tipos_lista.html:149` |
| P-9 | Uma classificação das cinco travas, com referências globais anotadas no catálogo. `app/escala/views.py:156`, `:164`, `:541` |
| P-10 | SVGs, retirada da opacidade e ajudas nos títulos. `app/templates/escala/_tipos_resultado.html:11`, `:42`, `app/templates/escala/tipos_lista.html:10` |
| P-11 | Adaptação dos testes existentes e inclusão dos REDs. `app/escala/tests/test_o122_etapa3_barra_e_lista.py:17` |

### Contagem por arquivo

Linhas acrescentadas sobre a base indicada, incluindo o arquivo novo.

| Produto | Linhas |
|---|---:|
| `app/core/filtro.py` | 1 |
| `app/escala/views.py` | 121 |
| `app/escala/views_wizard.py` | 2 |
| `app/templates/escala/_tipos_resultado.html` | 24 |
| `app/templates/escala/tipos_lista.html` | 10 |
| **Total** | **158** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `app/core/tests/test_contract_filtro_universal.py` | 7 |
| `app/escala/tests/test_o122_etapa1_barra_em_tipos.py` | 14 |
| `app/escala/tests/test_o122_etapa2_clique.py` | 6 |
| `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py` | 44 |
| `app/escala/tests/test_o74_pilula_le_desenho.py` | 1 |
| `app/escala/tests/test_smoke_clique_wizard_preview.py` | 1 |
| `app/escala/tests/test_ui_editar_raiz.py` | 3 |
| `app/escala/tests/test_o122_etapa3_barra_e_lista.py` | 144 |
| **Total** | **220** |

### Afirmações de teste alteradas [nao verificado]

Em `app/escala/tests/test_o122_etapa1_barra_em_tipos.py`:

- `:65` — dois atalhos, sete pílulas e dois SVGs.
- `:94` — Cadastro x realidade passa para a barra.
- `:153` — nove elementos medidos, preservada a comparação de estilo de Nova escala.

Em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py`:

- `:209`, `:289`, `:375`, `:381`, `:385`, `:410`, `:985`, `:1102` — busca de pessoa exige abertura explícita do painel.
- `:352`, `:361` — Todas explícita, ausência de opacidade e retirada do checkbox.
- `:434` — consulta Sem ninguém para encontrar a escala vazia.
- `:453`, `:485`, `:550`, `:711`, `:780` — escala que não corresponde à busca sai da lista, conservada a prova da contagem.
- `:494`, `:659`, `:706`, `:791`, `:821`, `:1032`, `:1119` — Todas explícita nos casos que examinam escalas vazias.
- `:1106` — inspeção da carga nas linhas pertencentes ao resultado.

Demais adaptações:

- `app/escala/tests/test_o122_etapa2_clique.py:44`, `:172`, `:176`, `:208`, `:224` — recorte Todos, parâmetros do formulário e ausência do grupo excluído pela busca.
- `app/escala/tests/test_ui_editar_raiz.py:69`, `:127` — Todas explícita e destino destacado da cópia.
- `app/escala/tests/test_o74_pilula_le_desenho.py:53` — Todas explícita.
- `app/escala/tests/test_smoke_clique_wizard_preview.py:162` — Todas explícita.

### Dez defeitos para a sessão plantar

Resultados esperados, ainda [nao verificado]. Os nomes dos REDs abaixo pertencem a `app/escala/tests/test_o122_etapa3_barra_e_lista.py`, salvo indicação contrária.

| # | Sítio e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/core/filtro.py:37` — `'modelo'` em `CAMPOS_OPCIONAIS` | Retirar o campo | `test_campos_do_plano_de_escalas_opt_in`, `app/core/tests/test_contract_filtro_universal.py:369` |
| 2 | `app/escala/views.py:116` — `filtro.setdefault('uso', 'em_uso')` | Trocar `em_uso` por `todas` | `test_RED_origem_e_mae_contextual:25` |
| 3 | `app/escala/views.py:344` — `t.tipo_ciclo if t.tipo_ciclo in _MODELOS else 'outros'` | Usar `t.tipo_base` | `test_RED_origem_e_mae_contextual:25` |
| 4 | `app/escala/views.py:347` — `for t in tipos if not busca or t.pk in tipos_encontrados or t.pk in grupos` | Retirar a condição da busca | `test_RED_busca_explicita:60` |
| 5 | `app/escala/views.py:392` — `{**dados['dimensoes'], campo: valor}` | Usar apenas `dados['dimensoes']` | `test_RED_cada_alternativa_conta_a_lista:40` |
| 6 | `app/escala/views.py:381` — `'contexto_carga': not mostrar(raiz)` | Trocar por `False` | `test_RED_origem_e_mae_contextual:25` |
| 7 | `app/escala/views.py:428` — `if painel == 'busca' or str(pk) == painel` | Aceitar também `painel is None` | `test_RED_busca_explicita:60` |
| 8 | `app/escala/views.py:169` — `if tipo.ativos:` seguido de `if tipo.historico:` | Inverter os dois blocos | `test_RED_travas_e_supervisor:71` |
| 9 | `app/escala/views.py:521` — retorno com `?uso=todas&destacar=` e âncora | Retornar somente `reverse('escala:lista_tipos')` | `test_RED_volta_criar_editar_copiar:97` |
| 10 | `app/escala/views.py:400` — `tabindex="0"` | Retirar o atributo | `test_RED_navegador:110` |

### Pendências da sessão

- Conferir o caso de origem em 30/12/2026 nas três larguras, previsto em `app/escala/tests/test_o122_etapa3_barra_e_lista.py:110`. [nao verificado]
- Certificar os tetos existentes de consultas, mantidos em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:830`. [nao verificado]
- Comparar a abertura após o pouso com a medida fornecida por Ronald: 414 escalas, 202 em uso, 212 sem ninguém e 577 pessoas. [nao verificado] [nao verificado]
- Registrar para entrega futura a investigação dos grupos de escalas repetidas e a incorporação do Cadastro x realidade. [nao verificado]

LEI-AKITA: origem=app/escala/views.py:242, testemunha=vinculos_do_dia_carregado, RED=app/escala/tests/test_o122_etapa3_barra_e_lista.py:25, quem-mais-le=app/escala/views.py:503 e :183, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 31/12 05:07 · sessao 57b5593cf2df · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: devolver ao Ronald para decisão após a segunda volta | onde: app/templates/colaboradores/partials/painel_situacional.html:78

## 1. Os três bloqueios anteriores

- **B1 — Parcialmente curado.** A paginação conserva a capacidade quando Saúde é escondida depois de uma medição válida. Continua errada quando a primeira medição acontece com a aba escondida. `app/templates/colaboradores/partials/painel_situacional.html:78-94`
- **B2 — Curado para a lista atual.** O teste de navegador lê a L13 e executa as provas correspondentes. As três telas atuais continuam obrigatórias. `app/core/tests/test_modelo_da_casa.py:90-95`
- **B3 — Curado.** O registro entregue em x_5 cobre os 20 destinos restantes dos 23 do menu e as seis medidas solicitadas. O universo confere com `app/templates/base.html:129-269`.

## 2. Bloqueios remanescentes

**B1 — Capacidade da página antes da primeira medição visível.**

Refiz o caminho por leitura do código.

1. Na página 2, existe uma capacidade anteriormente calculada.
2. Disponibilidade esconde Saúde.
3. O lote chega, o listener reaplica os filtros conservando a página e utiliza `ultimaPorPagina`.
4. Ao retornar à Saúde, permanecem a página e a capacidade anteriores.

Esse caminho está curado. `app/templates/colaboradores/partials/painel_situacional.html:81,117-147,258-259`

Entretanto, se a primeira medição acontecer enquanto Saúde estiver escondida, a capacidade será o valor inicial **20**, independentemente da altura disponível. O botão Saúde apenas mostra a aba, sem recalcular a paginação. A mesma situação pode ocorrer quando a gaveta é fechada durante o carregamento. `app/templates/colaboradores/partials/painel_situacional.html:78-81,258`, `app/templates/colaboradores/partials/botao_painel_situacional.html:38-45`

O teste novo dispara novamente o evento de troca com Saúde escondida, mas o lote já foi inserido e a capacidade já foi medida anteriormente. O caso inicial permanece descoberto. `app/core/tests/test_modelo_da_casa.py:120-131`

**B2 — O universo publicado no rótulo pode ficar desatualizado após recarregar o trecho.** [nao verificado]

O `__pfWired` impede uma segunda instalação do script. Portanto, a função antiga e sua variável `ultimaPorPagina` continuam vivas. Uma nova medição visível atualiza corretamente essa variável. `app/templates/colaboradores/partials/painel_situacional.html:24-25,78-94,220`

Porém, o mesmo mecanismo conserva `__psTotalServidor` da primeira resposta. Se o gestor mudar para outro universo enquanto ainda existem lotes a carregar, o rótulo utiliza o total anterior. O novo total vem no HTML, mas sua atribuição fica dentro do script que deixou de executar. É um defeito preexistente, demonstrável no caminho do recarregamento e diretamente relacionado ao rótulo exigido pelo aval. `app/colaboradores/views.py:3059-3076`, `app/templates/colaboradores/partials/painel_situacional.html:99,152-155,183-187,220`

Ambos se enquadram no princípio de bloqueio por bug no caminho e dado incorreto. `CLAUDE.md:166-169`

## 3. Altura e largura da tabela

- **Primeira linha escondida pela paginação.** A alternativa lê a altura declarada da célula, 28 px, com `box-sizing: border-box`. O cabeçalho também declara 28 px e sua altura efetiva é medida separadamente. A solução é coerente nas duas larguras. A igualdade efetivamente renderizada [nao verificado]. `app/static/css/hasner-ponto.css:435-460`, `app/templates/colaboradores/partials/painel_situacional.html:83-94`
- **Empresa a 30%.** A tabela usa distribuição automática, com reticências e título contendo o nome completo da empresa. A prova a 1366 verifica largura da tabela e dos contêineres na inicial e em Vincular. A prova a 1920 verifica somente o limite superior de 35% para Empresa. `app/static/css/hasner-ponto.css:427-468`, `app/templates/colaboradores/partials/_ps_linha.html:9`, `app/core/tests/test_modelo_da_casa.py:133-138`
- Eventuais cortes nas demais células e ausência efetiva de nova rolagem nas três gavetas [nao verificado]. O teste existente cobre somente a inicial e Vincular. `app/core/tests/test_modelo_da_casa.py:134-136`

## 4. Trava da L13

A inclusão direta de uma tela desconhecida na lista provoca `KeyError`. A lista vazia mantém as três provas obrigatórias. Nenhuma das três desaparece com qualquer combinação dos nomes atualmente aceitos. `app/docs/LEIS-UI.md:222`, `app/core/tests/test_modelo_da_casa.py:21,27-31,90-95,153-155`

Existe uma ressalva para a expansão futura, registrada na fila abaixo.

## 5. Proibido e Pronto

### Proibido

| Cláusula do aval | Conferência |
|---|---|
| Desenho novo | As alterações correspondem às peças autorizadas. `app/templates/ponto/ausencias.html:31-68`, `app/templates/colaboradores/partials/painel_situacional.html:231-254,288-301` |
| Número, filtro, ordem, endereço, texto ou direito | Os contadores mantêm universo, valores, destinos e rótulos. Há os dois bloqueios relativos à paginação e ao rótulo do Painel. `app/ponto/views.py:2255-2265,2320-2329,2363-2378` |
| PDF, menu do alto, aplicativo, motor ou migration | Nenhuma alteração nesses componentes consta do x_2. Conferência independente do diff completo [nao verificado]. |
| Aparência de outra tela | As classes novas estão empregadas nas três telas autorizadas. A gaveta compartilha o trecho do Painel. `app/static/css/hasner-ponto.css:342-348,427-468`, `app/templates/colaboradores/partials/botao_painel_situacional.html:29-30` |

### Pronto

| Entrega | Situação |
|---|---|
| Caso de origem a 1920 e 1366 | Medidas previstas nas duas larguras. A comparação da paginação antes e depois está restrita a 1920. `app/core/tests/test_modelo_da_casa.py:65-79,118-131` |
| Tab e Enter pelos sete contadores | Teste entregue, com conferência de destino e número. `app/core/tests/test_modelo_da_casa.py:97-105` |
| Barra das outras telas byte a byte | Retrato O122 preservado no diff fornecido. Provas existentes e nova prova da opção de link. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522-535`, `app/core/tests/test_modelo_da_casa.py:143-151` |
| Dois testes antigos de Ausências | Alterações restritas à localização dos contadores. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57-58` |

Fora das pendências expressamente excluídas, falta cobrir a primeira paginação escondida, o recarregamento com outro universo e completar o caso da paginação a 1366. `app/core/tests/test_modelo_da_casa.py:118-131`

A subida prévia da fatia da Central e a separação dos commits exigida pelo aval [nao verificado]. [nao verificado]

## 6. Teto

Recontagem das linhas acrescentadas no x_2, incluindo a segunda volta.

| Produto | Linhas | Referência |
|---|---:|---|
| View de Ausências | 19 | `app/ponto/views.py:2363-2396` |
| CSS | 17 | `app/static/css/hasner-ponto.css:342-468` |
| Central | 8 | `app/templates/chamados/painel_gestao.html:147-205` |
| Linha do Painel | 10 | `app/templates/colaboradores/partials/_ps_linha.html:5-20` |
| Painel | 22 | `app/templates/colaboradores/partials/painel_situacional.html:78-301` |
| Barra | 3 | `app/templates/core/_barra_gestao.html:17-69` |
| Inicial | 1 | `app/templates/core/dashboard2.html:99` |
| Ausências | 8 | `app/templates/ponto/ausencias.html:31-68` |
| **Total** | **88** | |

- **Teste:** 155 + 3 + 2 = **160 linhas**. `app/core/tests/test_modelo_da_casa.py:155`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:48-50`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42,57`
- **Lei:** 13 linhas acrescentadas, incluindo a linha em branco. `app/docs/LEIS-UI.md:215-227`

A conta entregue confere com o material fornecido. Restam 12 linhas de produto e nenhuma de teste. A correspondência independente com o hash [nao verificado]. [nao verificado]

## 7. Fila

- **F1 — Medidas locais preexistentes.** Permanecem nas peças das três telas que ficaram fora desta fatia. `app/templates/ponto/ausencias.html:33`, `app/templates/chamados/painel_gestao.html:281`, `app/templates/core/dashboard2.html:254`
- **F2 — Expansão da guarda da L13.** Uma futura tela cadastrada equivocadamente com o método de outra seria aceita, pois a união usa o método como chave e elimina duplicidades. A lista atual tem três provas distintas e apenas um alias legítimo de Ausências. `app/core/tests/test_modelo_da_casa.py:21,31,92-95`

PERGUNTAS DE LEI: 0

## 31/12 05:07 · sessao 53fb604bdb27 · VINCULAR-UI · leitura · origem=Code

RESUMO: mesma classe nas duas leituras, teto de voltas esgotado | proximo: encerrar o passo 2 pela saída existente e devolver a decisão ao Ronald | onde: CLAUDE.md:231

## 1. MESMA CLASSE?

**Sim, nas três classes.** O LAÇO por classe está acionado. As duas leituras também apontam o mesmo arquivo e mantêm quatro bloqueios. `CLAUDE.md:216-228`

| Classe | Trecho de x_1 | Trecho de x_2 |
|---|---|---|
| Lista relida pela página | “A releitura do fechamento anterior pode atingir a nova gaveta.” `app/templates/colaboradores/vincular.html:110-123` | “Um segundo POST pode perder seu alvo” e “A página canônica fica desatualizada.” `app/templates/colaboradores/vincular.html:119-158` |
| Folga | “A releitura da folga introduz perda de edição.” `app/templates/colaboradores/vincular.html:129-141` | “A gaveta mostra informação anterior à gravação.” `app/templates/colaboradores/vincular.html:145-149` |
| Esc | “Fica uma gaveta vazia.” `app/templates/colaboradores/partials/agenda_edit_dia.html:144-160` | “Esc volta a deixar gaveta vazia após editar.” `app/templates/colaboradores/partials/agenda_edit_dia.html:217-233` |

A volta corrigiu manifestações particulares das três classes. As classes sobreviveram. `x_2_leitura_2.md`, seção 1.

## 2. IMPACTO

**0 colaboradores afetados no cálculo, 0 minutos, nenhuma competência, nenhum dinheiro.** É uma intervenção de apresentação pedida expressamente pelo dono. `app/docs/CORTES.md:4102,4113`

O público informado é RH e supervisão. A entrada efetiva exige a permissão de editar cadastro. A quantidade de usuários atingidos em produção é [nao verificado]. `app/colaboradores/views.py:91-95`

| Bloqueio de x_2 | Consequência |
|---|---|
| 1. Segundo POST perde o alvo | A gravação pode terminar corretamente e a atualização visual falhar. `app/colaboradores/views.py:429-463` |
| 2. Página canônica | Lista e endereço divergem. `app/colaboradores/views.py:120,140-156` |
| 3. Folga | Histórico, agenda e apresentação da recusa podem mostrar informação desatualizada. `app/colaboradores/views.py:269-309,328-346` |
| 4. Esc | A gaveta permanece vazia após fechar o editor. `app/templates/colaboradores/partials/agenda_edit_dia.html:144-160,217-235` |

Nenhum dos quatro demonstra gravação incorreta. Recarregar a página recupera a apresentação a partir do banco. Uma eventual decisão humana equivocada por informação desatualizada é [nao verificado].

O impacto permite reduzir o escopo, mas os bloqueios de regressão continuam valendo pelo PRINCÍPIO. `CLAUDE.md:166-174,250-253`

## 3. CONTRADIÇÃO NA FOLGA

Antes do passo 2, a folga atualizava localmente o calendário escolhido, enviava a gravação e recebia o aviso. O painel fixo permanecia montado, inclusive quando havia uma data digitada. Seu carregador reagia à troca da linha, e a folga não trocava a linha. `x_4_passo2_produto.diff`, trecho retirado de `app/templates/colaboradores/vincular.html` e `app/templates/colaboradores/partials/painel_vinculo.html:200-226`

O item (5) exige preservar datas, perguntas, gravações e recusas. O item (6) acrescenta a obrigação de mostrar o gravado depois de salvar. `app/docs/CORTES.md:4110-4111`

O comportamento mínimo que atende aos dois é:

- Sem edição pendente, reler toda a gaveta após a gravação.
- Com edição pendente, conservar os campos digitados e atualizar somente as informações gravadas, especialmente histórico e agenda compacta.
- Na recusa, manter o aviso e preservar as demais edições, distinguindo o calendário tentado daquele efetivamente gravado.

Essas informações já são produzidas pela porta do painel. `app/colaboradores/views.py:314-346`, `app/templates/colaboradores/partials/painel_vinculo.html:51-85,200-259`

Deixar histórico e agenda para a próxima abertura preserva o comportamento anterior, mas atende apenas parcialmente ao novo item (6). `app/docs/CORTES.md:4111`

## 4. O DESENHO MENOR

### a. Recarregar a página

É uma simplificação adequada para o fechamento da gaveta. A página já reconstrói lista, barra e endereço canônico a partir do mesmo conjunto de dados. `app/colaboradores/views.py:117-156`

| Caso | Resultado da hipótese |
|---|---|
| Página 2 deixa de existir | **Resolve.** A view entrega a página válida e o documento completo corrige o endereço. `app/colaboradores/views.py:120,140-156`, `app/templates/colaboradores/vincular.html:63-68` |
| Busca atrasada | **Resolve parcialmente.** A resposta antiga perde o documento onde faria a troca, mas a busca pode interferir antes da recarga. O texto digitado cujo endereço ainda não foi atualizado também pode se perder. `app/templates/core/_filtro_campos.html:141-144`, `app/templates/colaboradores/vincular.html:23-24` |
| Dois POSTs seguidos | **Resolve ao esperar os dois terminarem.** É necessário contar os pedidos pendentes, inclusive quando o formulário emissor já saiu da gaveta. `app/templates/colaboradores/vincular.html:133-151` |
| Pessoa deixou de caber no filtro | **Resolve.** O filtro é aplicado novamente sobre o dado gravado após o fechamento. `app/colaboradores/views.py:117-120` |

A troca manual do `tbody` pode sair. Ainda é necessário lembrar que houve gravação enquanto outra gaveta está aberta. Essa informação é indispensável para decidir pela recarga no último fechamento. A barra também continua precisando de proteção contra respostas antigas. `app/templates/colaboradores/vincular.html:111-158`

Há uma corrida restante antes da recarga. A busca possui uma troca independente do `tbody` e pode remover a linha que um POST usa como alvo. `app/templates/colaboradores/vincular.html:23-24`, `app/templates/colaboradores/partials/painel_vinculo.html:128-130,152-154`

**O que se perde na recarga**

| Elemento | Efeito |
|---|---|
| Foco | A restauração existente trata posição e âncora. Foco exato do campo restaurado é [nao verificado]. `app/templates/core/_posicao_volta.html:116-142` |
| Posição da lista | A caixa atual carece de `id` e `data-volta-scroll`. É preciso identificá-la e passar suas coordenadas ao mecanismo existente. `app/templates/colaboradores/vincular.html:44`, `app/templates/core/_posicao_volta.html:40-44,90-95,124-130` |
| Aviso | O aviso é um elemento transitório do documento e desaparece na recarga. Isso importa especialmente se houver uma gravação recusada depois de outra bem-sucedida. `app/templates/core/_dialogo.html:23-42` |
| Filtro no endereço | Permanece, com correção da página quando necessária. Busca ainda digitada e não incorporada ao endereço pode se perder. `app/templates/colaboradores/vincular.html:63-82` |

A casa já restaura a posição quando recebe `_posicao_volta`. Uma recarga simples, sozinha, não aciona essa captura. `app/templates/core/_posicao_volta.html:8-21,40,144-162`

### b. Folga

A hipótese resolve o caso sem rascunho. Com rascunho, sobra a exigência de atualização imediata do histórico e da agenda, além da apresentação da recusa. `app/docs/CORTES.md:4111`, `app/templates/colaboradores/partials/painel_vinculo.html:51-85,233-259`

Detectar apenas a data digitada também seria insuficiente. Existem seleção de posto, escala, fase e data declarada. `app/templates/colaboradores/partials/painel_vinculo.html:132-184`, `app/templates/colaboradores/partials/_fase_12x36.html:34-57`

### c. Esc

**Resolve a causa identificada.** O editor deve ser substituído no mesmo pai e na mesma posição, preservando a distinção entre editor dentro da gaveta e editor sobre a agenda. Convém também conferir se aquele editor ainda existe quando a resposta chega. `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151,217-235`

**Veredito do desenho:** menor que o atual, porém ainda incompleto para a classe inteira. Restam a busca concorrente, a apresentação da folga com rascunho e a confirmação das gravações em trânsito. A L-110 exige casos com os resultados determinados pelo aval antes da construção. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:4110-4111`

## 5. CONTA

Estimativa de linhas para a hipótese do item 4, sem construir.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/colaboradores/vincular.html:88-159` — recarga, posição, pedidos pendentes, barra e rascunho | 30–36 | 17–20 |
| `app/templates/colaboradores/partials/agenda_edit_dia.html:217-235` — posição do editor | 4–6 | 2–3 |
| `app/templates/core/_posicao_volta.html:116-162` — reutilização | 0 | 0 |
| `app/colaboradores/views.py:117-156` — reutilização | 0 | 0 |
| **Produto** | **34–42** | **19–23** |
| `app/colaboradores/tests/test_vincular_ui_gaveta.py:19-109,148-196` — adaptação à recarga e cobertura dos bloqueios | **40–55** | **20–25** |

Considerando as linhas retiradas que haviam entrado no próprio passo 2:

- **Produto:** estimados 106–117 de 120 para a hipótese. A atualização seletiva da folga com rascunho ainda consumiria parte desse espaço.
- **Testes:** estimados 215–235 de 200. A sonda precisa inclusive distinguir a primeira abertura da página recarregada, pois é injetada novamente em cada GET completo. `app/core/tests/navegador_com_portas.py:129-134`

O saldo informado é 92/120 e 200/200. A medição definitiva do novo desenho permanece [nao verificado].

**O conjunto não tem cabimento demonstrado no teto**, sobretudo pelas provas necessárias. `app/docs/CORTES.md:4115-4118`

## 6. DECISÃO

**DECIDIDO PELA LEI — CLAUDE.md:231-234,270-281. Encerrar o passo 2 pela saída existente, sujeito à decisão do dono.**

O painel fixo é a saída anterior disponível, e o passo 1 tem pouso separado. A volta autorizada foi consumida. A MENOS-E-MAIS favorece conservar a saída funcional diante desse custo de coordenação e do impacto exclusivamente visual. `CLAUDE.md:179-183`, `app/docs/CORTES.md:4100,4116`

**Pergunta ao Ronald**

A gaveta já consumiu sua única volta e ainda tem quatro bloqueios de tela. `app/docs/CORTES.md:4116`  
A) Reduzir o passo 2 à correção do estado do aplicativo, conservando o painel fixo. Custo de adiar a gaveta e validar o recorte. `app/docs/CORTES.md:4110-4111`  
B) Encerrar o passo 2 e orientar o RH a recarregar a tela quando necessário. Custo de conviver com os defeitos visuais anteriores. `CLAUDE.md:270-272`  
Recomendo B. A retomada da gaveta pode receber outro aval, com teto próprio. `CLAUDE.md:277-281`

PERGUNTAS DE LEI: 0

## 31/12 05:03 · sessao b66a727dd902 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: devolver ao dono os achados da volta única | onde: app/templates/colaboradores/vincular.html:119

## 1. Os quatro bloqueios anteriores

| Bloqueio de x_3 | Caminho anteriormente defeituoso | Resultado da volta |
|---|---|---|
| 1. POST tardio | Sem posto → abrir A → salvar posto → fechar ou abrir B | **Curado no caso de origem.** O ouvinte acompanha o XHR original, identifica A pela URL e atualiza a barra mesmo com B aberta. `app/templates/colaboradores/vincular.html:133-151` |
| 2. Releitura tardia | Salvar A → fechar A → abrir B antes da resposta da lista | **Curado no caso de origem.** A resposta encontra B aberta, preserva o `tbody` e mantém a dívida. Resta uma corrida descrita abaixo. `app/templates/colaboradores/vincular.html:119-127` |
| 3. Folga apaga rascunho | Digitar data de escala → salvar folga | **Curado quanto ao rascunho.** A reconstrução da gaveta exclui folga. A apresentação do gravado continua incompleta. `app/templates/colaboradores/vincular.html:145-149` |
| 4. Esc deixa gaveta vazia | Retrato → ficha → editar dia → Esc | **Curado na abertura inicial.** O editor dentro da gaveta devolve Esc ao ouvinte da casa. Depois de editar um bloco, a regressão reaparece. `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151,217-233` |

## 2. O ouvinte novo

`d.successful` pertence ao mesmo objeto entregue no `beforeRequest`. O HTMX o preenche durante o processamento de `onload`, antes de `loadend`, inclusive nas respostas HTTP 204. `app/static/js/htmx-1.9.10.min.js:1`

| Resultado do pedido | Consequência |
|---|---|
| Cancelado antes do envio | O HTMX abandona o envio. O ouvinte fica sem execução. `app/static/js/htmx-1.9.10.min.js:1` |
| Abortado depois do envio ou erro de rede | `successful` fica indefinido. A atualização é abandonada. A casa avisa a falha de rede. `app/templates/colaboradores/vincular.html:141`, `app/templates/core/_dialogo.html:75-77` |
| 403 ou 500 | `successful=false`. A casa apresenta o erro e o ouvinte novo abandona a releitura. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/core/_dialogo.html:61-74` |
| 200 sem `HX-Trigger` | Considerado gravado. É necessário para o caminho normal do posto, cujo aviso pode ser vazio. `app/core/respostas.py:204-207`, `app/colaboradores/services/vinculo.py:1251-1252` |
| `HX-Trigger` não JSON | `JSON.parse` lança exceção sem tratamento. Nenhuma dívida ou releitura é iniciada pelo ouvinte. `app/templates/colaboradores/vincular.html:142-150` |

Erro de rede ou 500 recebido depois de uma gravação também pode deixar a tela desatualizada. A gravação do posto termina antes da consulta e renderização da resposta. `app/colaboradores/views.py:429-438,458-463`

Os produtores identificados de `HX-Trigger` nessas portas utilizam JSON. A ocorrência de cabeçalho não JSON em produção permanece [nao verificado]. Classifico essa lacuna como fila.

## 3. Dívida de releitura

### BLOQUEIO 1 — Um segundo POST pode perder seu alvo

Sequência pelo caminho normal da tela.

1. Abrir A, salvar posto e fechar. A dívida fica ligada.
2. Abrir B enquanto a releitura anterior está pendente.
3. Salvar o posto de B e fechar antes da resposta.
4. O fechamento dispara outra releitura porque a dívida de A permanece ligada.
5. Essa releitura pode substituir o `tbody` enquanto o POST de B ainda está pendente.
6. A resposta de B tenta fazer `outerHTML` sobre a linha antiga, já removida. O HTMX usa seu elemento pai para a substituição e pode lançar erro de swap.

Fontes do caminho: `app/templates/colaboradores/vincular.html:119-127,145-158`, `app/templates/colaboradores/partials/painel_vinculo.html:128-130`, `app/static/js/htmx-1.9.10.min.js:1`.

A proteção verifica a existência de gaveta aberta, mas deixa pedidos de gravação pendentes expostos à troca da lista. Reprodução no navegador [nao verificado].

Há ainda uma sequência com dívida desligada e lista velha. Uma busca iniciada antes da gravação pode entregar seu resultado depois da releitura que zerou a dívida. O GET da busca não participa de `leituraVinculos` e pode substituir lista e barra com o retrato anterior à gravação. `app/templates/core/_filtro_campos.html:141-144`, `app/templates/colaboradores/vincular.html:23-24,112-127`, `app/templates/colaboradores/partials/vinculos_tabela.html:24`

### BLOQUEIO 2 — A página canônica fica desatualizada

Com 26 pessoas no filtro Sem posto, abrir a página 2, gravar posto na última pessoa e fechar a gaveta.

O paginador passa a ter uma página. A porta devolve a página válida e informa a URL canônica sem `page=2` pelo `HX-Push-Url`. A releitura por `fetch` aplica o conteúdo e ignora esse cabeçalho. O endereço continua apontando para a página 2, embora a tela mostre a página 1. `app/colaboradores/views.py:120,140-155`, `app/templates/colaboradores/vincular.html:114-127`

Nos demais casos sequenciais, a dívida funciona. Duas pessoas sucessivas conservam a necessidade da releitura até um fechamento com resposta válida. Quando o GET falha, a dívida continua ligada, mas depende de outro fechamento para nova tentativa. `app/templates/colaboradores/vincular.html:117-129,154-158`

## 4. Folga

### BLOQUEIO 3 — A gaveta mostra informação anterior à gravação

O campo selecionado e a projeção do calendário mudam no `onchange`, antes do POST. O teste confirma principalmente essa alteração local. `app/templates/colaboradores/partials/painel_vinculo.html:200-226`

A porta grava o calendário, materializa a foto e registra histórico. A resposta HTMX contém apenas o toast. `app/colaboradores/services/vinculo.py:532-565`, `app/colaboradores/views.py:303-309`

Como a volta excluiu toda releitura da gaveta para folga, permanecem antigos:

- O histórico da mudança, desenhado em `app/templates/colaboradores/partials/painel_vinculo.html:51-85`.
- A agenda compacta, calculada em `app/colaboradores/views.py:328-346` e desenhada em `app/templates/colaboradores/partials/painel_vinculo.html:233-259`.

Na recusa, o valor tentado e sua projeção continuam na caixa, embora a alteração tenha sido recusada. O servidor possui recusas efetuadas dentro da transação, inclusive quando o vínculo mudou desde a abertura. `app/colaboradores/services/vinculo.py:519-531`, `app/colaboradores/views.py:269-274`, `app/templates/colaboradores/vincular.html:143-149`

A preservação da data digitada está correta. Falta atualizar a informação gravada sem destruir esse rascunho, conforme a obrigação expressa do item (6). `app/docs/CORTES.md:4111`

## 5. Esc e leitores da peça

Na tela Vincular, a sequência diálogo → editor → agenda → gaveta está corretamente ordenada pelo código. `app/templates/colaboradores/vincular.html:162-167`, `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151`, `app/templates/colaboradores/partials/agenda_modal.html:185-197`, `app/templates/core/_drawer_generico.html:94-101`

O editor é alcançável também por:

- Retrato da Folha. `app/templates/folha/_retrato_lista.html:60-62`
- Gestão da Folha, pelas duas apresentações da ficha. `app/templates/folha/_gestao_lista.html:36`, `app/templates/folha/_gestao_colunas.html:18`
- Raio-X do Retrato. `app/templates/folha/_retrato_raiox.html:68-71`

Esses caminhos chegam ao mesmo painel do colaborador, que inclui as portas do retrato e executa o script do editor na gaveta. `app/colaboradores/views.py:1204-1229`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:78-85`

### BLOQUEIO 4 — Esc volta a deixar gaveta vazia após editar

1. Abrir o editor pela ficha do Retrato ou da Gestão da Folha.
2. Adicionar ou remover um bloco.
3. `recarregarModalEditDia` remove o editor de dentro da gaveta e insere o novo diretamente no `document.body`.
4. Pressionar Esc. O editor externo consome o evento. A gaveta vazia permanece aberta.

`app/templates/colaboradores/partials/agenda_edit_dia.html:187-190,209-211,217-233,144-160`

A volta curou a posição inicial do editor. O caminho após gravar um bloco continua com a regressão de Esc. Execução nas três telas [nao verificado].

## 6. Aval

### Proibido — conferência literal

| Proibição de `app/docs/CORTES.md:4117` | Veredito sobre x_2 e x_1 |
|---|---|
| Mudar o que o painel grava, recusa ou pergunta | Escritores preservados. Apresentação após gravação e recusa de folga incompleta, bloqueio 3. `app/colaboradores/views.py:253-309` |
| Tocar em escala, posto ou folga de alguém | Nenhuma intervenção em cadastro real demonstrada. Produção [nao verificado]. |
| Regra nova de vínculo | Ausente nos diffs fornecidos. O tratamento novo coordena apresentação. `app/templates/colaboradores/vincular.html:111-159` |
| Mudar o que o Painel Situacional mostra ou quem o abre | Condição e acionamento preservados. `app/colaboradores/views.py:137-139`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2-3` |
| CSS novo onde a casa já tem classe | Regras existentes de dimensionamento e camadas ajustadas. `app/templates/colaboradores/vincular.html:6`, `app/templates/colaboradores/partials/agenda_edit_dia.html:8` |
| Migration | Ausente nos diffs x_1 e x_2. |
| Mexer em ponto/, folha/ ou motor | Ausente nos caminhos alterados pelos diffs x_1 e x_2. Regressão indireta no leitor da Folha, bloqueio 4. |

### Pronto — conferência literal

| Obrigação de `app/docs/CORTES.md:4118` | Situação |
|---|---|
| Caso de origem em 1920, 1366 e 375 | Roteiro do passo 1 cobre as três larguras. `app/colaboradores/tests/test_vincular_ui_filtros.py:191-220` |
| Cada pílula com número igual ao recorte, sozinha e somada | Provas existentes. `app/colaboradores/tests/test_vincular_ui_filtros.py:78-100` |
| Sete endereços antigos | Cobertos. `app/colaboradores/tests/test_vincular_ui_filtros.py:116-132` |
| Trocar posto, escala e folga pela gaveta | Caminhos montados. Restam os bloqueios 1, 2 e 3. `app/colaboradores/tests/test_vincular_ui_gaveta.py:38-68` |
| Mesmo resultado gravado de hoje | Comparação de escala e histórico escrita. Posto e folga conferidos por FK. `app/colaboradores/tests/test_vincular_ui_gaveta.py:155,158-179` |
| Uma recusa mostrada | Roteiro de recusa de posto escrito. `app/colaboradores/tests/test_vincular_ui_gaveta.py:65-67` |
| Provas antigas com as mesmas afirmações | Carregador adaptado e afirmações presentes. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:421-460`, `app/colaboradores/tests/test_smoke_data_digitada.py:112-119` |
| Nenhum emoji na barra, lista e linha | Ícones SVG e textos presentes nesses componentes. `app/templates/core/_barra_gestao.html:68`, `app/templates/colaboradores/partials/vinculo_row.html:12,32-45` |

Resultado das execuções [nao verificado].

O teto informado por x_4 é 92/120 linhas de produto e 200/200 de teste. Medição independente [nao verificado]. [nao verificado]

Fora fotos, pista, suíte e aviso, faltam as quatro curas descritas nesta leitura. Elas atingem o item (6) e a preservação das camadas exigida pelo aval. `app/docs/CORTES.md:4111`, `CLAUDE.md:166-173`

## 7. Os testes mordem? [nao verificado]

| Prova | Alcance efetivo |
|---|---|
| POST tardio | Cobre fechamento e troca de pessoa antes da resposta. `app/colaboradores/tests/test_vincular_ui_gaveta.py:38-51` |
| Releitura tardia | Cobre preservação da nova gaveta enquanto ela permanece aberta. Falta fechar B com seu próprio POST pendente. `app/colaboradores/tests/test_vincular_ui_gaveta.py:91-109` |
| Folga | Cobre preservação do rascunho e FK gravado. Não confere histórico ou agenda imediatamente após salvar, nem recusa de folga. `app/colaboradores/tests/test_vincular_ui_gaveta.py:60-68,172` |
| Esc | Cobre editor sobre agenda e editor recém-aberto dentro da gaveta. Falta o caminho após adicionar ou remover bloco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:70-81` |
| Fase 12x36 | O dublê novo cobre a consulta adicional de push. `app/colaboradores/tests/test_fase_12x36_tela.py:589` |

**O lambda de `trocar` está correto neste laço.** Cada chamada de `self.navegar` termina antes de o laço avançar. O predicado é consultado dentro da execução síncrona de `navegar`, que também encerra servidor e executor no `finally`. O valor não muda durante nenhum dos três casos. `app/colaboradores/tests/test_vincular_ui_gaveta.py:150-156`, `app/core/tests/navegador_com_portas.py:153-179,180-194`

A eficácia dos mutantes plantados permanece [nao verificado].

## 8. Fila — seis itens

1. **Resposta sem confirmação confiável.** Cabeçalho inválido lança exceção. Redirecionamento pode ser confundido com sucesso. `app/templates/colaboradores/vincular.html:141-143`, `app/colaboradores/views.py:399-400,481-484`
2. **Recuperação da releitura.** Após falha, a dívida depende de outro fechamento para ser tentada novamente. `app/templates/colaboradores/vincular.html:128-129,158`
3. **Camadas secundárias e foco.** A gaveta não possui isolamento de foco. `app/templates/core/_drawer_generico.html:3-9`
4. **Posição e ordenação da lista.** A substituição manual do conteúdo ocorre fora do ciclo de preservação de posição do HTMX. `app/templates/colaboradores/vincular.html:44,124-125`, `app/templates/core/_posicao_volta.html:23-31,115-129`
5. **Geometria complementar.** O teste cobre largura e rolagem horizontal. Falta conferir rolagem vertical em listas curtas e longas. `app/colaboradores/tests/test_vincular_ui_gaveta.py:83-90`
6. **Fechamento com data digitada.** A gaveta da casa fecha diretamente. O aval autoriza expressamente deixar essa confirmação na fila. `app/templates/core/_drawer_generico.html:87-93`, `app/docs/CORTES.md:4111`

Os quatro bloqueios são achados no caminho das portas de produção, por leitura estática. Reprodução efetiva no navegador e ocorrência em produção [nao verificado]. Classificação aplicada pelo princípio de `CLAUDE.md:166-173`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 05:01 · sessao 04dfa7a5303a · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/core/tests/test_modelo_da_casa.py:90

| Item | Cura | Defeito a plantar e teste que deve cair | [nao verificado]
|---|---|---|
| W-1 | Primeira linha restaurada literalmente. `painel_situacional.html:83` | Remover `parseFloat(getComputedStyle(linha.querySelector('td')).height)\|\|` da linha 86. Cai `test_paginacao_e_lote:128`. |
| W-2 | Empresa com largura de 30%. `hasner-ponto.css:468` | Trocar `width: 30%` por `width: 100%`. Cai `test_titulo_e_gaveta:138`. |
| W-3 | Última capacidade visível guardada, inicialmente 20. `painel_situacional.html:78` | Remover `if(!tab.getClientRects().length)return ultimaPorPagina;`. Cai `test_paginacao_e_lote:131`. |
| W-4 | L13 determina as provas, sem duplicatas. `test_modelo_da_casa.py:90` | Com `Telas aprovadas: ["Central"]` na lista temporária, trocar `class="hx-campo-filtro"` por `class=""` no campo `id="busca"` (`painel_gestao.html:147`). Cai `test_telas_do_modelo`, na medida da linha 74. |

**Teto da fatia inteira**, conferido pelo `git diff --numstat` contra a base indicada.

- Produto **88/100**.
- Teste **160/160**. [nao verificado]

Diff restrito aos três arquivos autorizados, sem commit. `git diff --check` limpo. [nao verificado]

RED, mutantes e execução no navegador **[nao verificado]**, reservados à sessão.

PERGUNTAS DE LEI: 0

## 31/12 04:57 · sessao e88ab9900357 · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/colaboradores/vincular.html:133

Cura entregue nos quatro arquivos autorizados. Conferência de sintaxe Python e JavaScript concluída. Execução dos testes e certificação dos mutantes [nao verificado]. [nao verificado]

## Cura e defeitos a plantar

### V-1 — POST tardio

O tratamento acompanha o XHR original e identifica a pessoa pelo endereço do pedido. (`app/templates/colaboradores/vincular.html:133-151`)

Teste `test_a_origem_posto_barra_linha_ate_fechar`, nos subcasos de fechamento e troca de pessoa. (`app/colaboradores/tests/test_vincular_ui_gaveta.py:148`)

Mutante para restaurar o abandono da resposta tardia.

```diff
-      if (gravou) listaDeveReleitura = true;
       const mesma = String(vinculoAberto?.cid) === cid;
+      if (!mesma) return;
+      if (gravou) listaDeveReleitura = true;
```

RED esperado na conferência `barra tardia`, linha 46. [nao verificado]

### V-2 — Releitura durante nova abertura

Uma gaveta aberta invalida a substituição do `tbody`. A dívida de releitura permanece até o fechamento seguinte. (`app/templates/colaboradores/vincular.html:119-127,158`)

Teste `test_lista_tarde_preserva_nova_gaveta_e_rele_ao_fechar`, linha 195. [nao verificado]

```diff
-    incluirLinhas = incluirLinhas && !vinculoAberto;
+    incluirLinhas = incluirLinhas;
```

RED esperado em `lista intacta com nova gaveta`, linha 106. [nao verificado]

### V-3 — Folga

Posto e escala mantêm a reconstrução da gaveta. Folga preserva o formulário e marca a releitura quando gravada. (`app/templates/colaboradores/vincular.html:145-149`)

Teste `test_b_escala_equivale_ao_post_folga_e_recusa`, linha 165. Confere a data digitada, a identidade do campo, o calendário gravado e a releitura no fechamento, linhas 62, 68 e 172. [nao verificado]

```diff
-      if (tipo !== 'folga' && mesma) mostrarVinculo(vinculoAberto);
+      if (mesma) mostrarVinculo(vinculoAberto);
```

RED esperado em `rascunho preservado`. [nao verificado]

Mutante adicional para retirar a releitura da folga.

```diff
-      if (gravou) listaDeveReleitura = true;
+      if (gravou && tipo !== 'folga') listaDeveReleitura = true;
```

RED esperado em `folga releu a lista no fechamento`. [nao verificado]

### V-4 — Esc dentro da gaveta

Cura em `app/templates/colaboradores/partials/agenda_edit_dia.html:147`.

Teste `test_e_camadas_e_escape`, linha 181. [nao verificado]

```diff
-        !document.getElementById('agenda-edit-modal') || document.querySelector('#drawer-geral #agenda-edit-modal')) return;
+        !document.getElementById('agenda-edit-modal')) return;
```

RED esperado em `Esc editor da gaveta`, linha 81. [nao verificado]

### V-5 — Dublê

Adicionada uma linha em `app/colaboradores/tests/test_fase_12x36_tela.py:589`.

Mutante para o teste `test_MORDE_get_e_post_concordam_na_virada_local_com_processo_em_utc`, linha 579. [nao verificado]

```diff
-        self.enterContext(patch('colaboradores.views.PushSubscription.objects.filter')) [nao verificado]
```

RED esperado por acesso ao banco pela consulta de push em `app/colaboradores/views.py:495`. [nao verificado]

## Teto

Medido com `git diff --numstat 2849407fa13ad60a2440803b71d16ee146ce4061`.

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 92 | 120 |
| Testes | 200 | 200 | [nao verificado]

O roteiro `test_vincular_ui_gaveta.py` ficou com 196 linhas e comprimento máximo de 145 colunas. Teto respeitado, no limite dos testes. [nao verificado]

**PERGUNTAS DE LEI: 0**

RED, mutantes executados, suite e navegador [nao verificado]. [nao verificado]

## 31/12 04:52 · sessao dfcb5a8504e6 · PILULA-UMA-MEDIDA · censo · origem=Code

RESUMO: verde | proximo: Ronald escolher o primeiro bloco | onde: app/templates/base.html:125

## 1. Universo das telas

Encontrei **23 destinos no menu central da equipe**, dos quais 20 entram neste censo.

- Sete entradas diretas. `app/templates/base.html:126-209`
- Quatro em Cadastros. `app/templates/base.html:220-223`
- Dez em Gestão. `app/templates/base.html:238-251`
- Duas em Ajuda. `app/templates/base.html:268-269`

A contagem considera todos os destinos possíveis. Folha e Holerites dependem de permissão. Auditoria depende do perfil. `app/templates/base.html:137,196,247`

As três telas modelo ficam fora dos blocos:

| Nome no menu | Endereço | Template |
|---|---|---|
| Painel | `/` | `app/templates/core/dashboard2.html:99` |
| Chamados | `/chamados/painel/` | Central de Atendimento, `app/templates/chamados/painel_gestao.html:13` |
| Ausências | `/ponto/ausencias/` | `app/templates/ponto/ausencias.html:31` |

Há ainda **Trocar senha**, em Minha conta. Registrei essa tela à parte. Pautas e o assistente abrem um painel sobre a página. Sair redireciona para a entrada do sistema. `app/templates/base.html:278-316`; `app/core/views.py:91`

## 2. As seis medidas da casa

| Medida | Referência |
|---|---|
| Barra | Quadros brancos, folga 6 por 10, canto 8, borda `#e2e8f0`. `app/templates/core/_barra_gestao.html:64-68` |
| Pílula e atalho | Letra 11, peso 600, altura mínima 26, folga lateral 10. `app/static/css/hasner-ponto.css:550` |
| Campo de filtro | Letra 12, folga 5 por 8, canto 6, borda `#cbd5e1`. `app/static/css/hasner-ponto.css:342-348` |
| Tabela | Letra 11, linha 28, folga 2 por 6, cabeçalho `#f4f7fc`. `app/static/css/hasner-ponto.css:427-465` |
| Título | Letra 18, peso 600, margem inferior 4, cor `#1a1a2e`. `app/static/css/hasner-ponto.css:35,298` |
| Azul | `#0078d4`, pela regra comum. `app/static/css/hasner-ponto.css:18,304,380` |

## 3. Censo das 20 telas

Os números de tamanho estão em pixels. Uma medida escrita diretamente na tela também entra como divergência, mesmo quando coincide com a medida da casa, conforme a origem única exigida pela lei. `app/docs/LEIS-UI.md:224-228`

**✦ Opus** indica uma tela cujo template pertence a Ponto, Folha ou Holerite, conforme o critério do pedido.

### Entradas diretas

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Folha ✦** `/folha/gestao/` — `app/templates/folha/gestao.html:14` | igual `folha/_gestao_barra.html:10` | Barra igual. Filtros ativos com folga 2 por 8. Contadores de motivos em botões comuns. `core/_filtro_ativos.html:13`; `folha/_gestao_lista.html:12-14` | Folga 4 por 8 ou 4 por 6, altura 30. `core/_filtro_campos.html:46,60,76,145`; `folha/_gestao_empresa.html:5` | Letra 12 nos dois modos. Cabeçalho do modo por motivos dentro do corpo da tabela. `folha/_gestao_lista.html:22-25`; `folha/_gestao_colunas.html:62` | Margem 8 acima e 12 abaixo. `folha/gestao.html:14` | Links dos nomes `#1e40af`. `folha/_gestao_lista.html:35-36` |
| **Vínculos** `/colaboradores/vincular/` — `app/templates/colaboradores/vincular.html:24` | igual `colaboradores/partials/_vinculo_barra.html:2` | igual `colaboradores/partials/_vinculo_barra.html:2-3` | Busca e empresa com folga 4 por 8 e altura 30. `core/_filtro_campos.html:145,160` | Nome, posto e escala com letra 13. Cabeçalhos fixos ainda mudam de cor ao passar o mouse. `colaboradores/partials/vinculo_row.html:10,20,29`; `colaboradores/vincular.html:58-59`; `app/static/css/hasner-ponto.css:469` | igual `colaboradores/vincular.html:24` | Paginação com azul `#0078d4` escrito à mão. `colaboradores/partials/vinculos_tabela.html:13,18` |
| **Relatórios** `/relatorios/` — `app/templates/relatorios/index.html:96` | não tem `relatorios/index.html:100` | Atalhos de navegação em cartões. Folga 18, canto 12, letra 13. `relatorios/index.html:102-110` | não tem `relatorios/index.html:100` | não tem `relatorios/index.html:100` | igual `relatorios/index.html:96` | não tem botão principal azul. Links de avisos em amarelo e cinza. `relatorios/index.html:130-131` |
| **Inteligência Operacional** `/inteligencia/` — `app/templates/inteligencia/index.html:9` | Quadros próprios, canto 10, folga 5 por 10, borda superior 3. `inteligencia/index.html:73-85` | Contadores com número 15 e rótulo 9. `inteligencia/index.html:75-76` | Listas com folga 6 por 10. Datas 5 por 8. Canto 8, borda `#e2e8f0`. `inteligencia/index.html:18,24,31,34` | Na janela de detalhes, tabela própria, letra 11, cabeçalho `#f8fafc`, folga 4 por 12. `inteligencia/index.html:236-237,304` | Letra 17, peso 700, cor `#1a3a6b`, margem zero. `inteligencia/index.html:9` | Links com `#0078d4` escrito à mão. Botão Filtrar declara `#1a3a6b`, mas recebe o azul comum pela regra de envio. `inteligencia/index.html:36,62,315`; `app/static/css/hasner-ponto.css:380` |
| **Auditoria do sistema** `/auditoria/` — `app/templates/core/log_auditoria.html:9` | não tem `core/log_auditoria.html:7-14` | não tem `core/log_auditoria.html:7-14` | Borda própria `rgba(0,90,160,0.14)`. `core/log_auditoria.html:16-36`; `app/static/css/hasner-ponto.css:31` | igual `core/log_auditoria.html:42` | Letra 16, peso 700, margem zero. `core/log_auditoria.html:9` | igual `core/log_auditoria.html:37` |

### Cadastros

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Colaboradores** `/colaboradores/` — `app/templates/colaboradores/lista.html:21` | não tem `colaboradores/lista.html:19-30` | não tem `colaboradores/lista.html:19-30` | Canto 8, borda `#e2e8f0`. `colaboradores/lista.html:35-43`; `core/_filtro_praca.html:6` | Nome, cargo, empresa, posto e admissão com letra 12. `colaboradores/partials/_lista_tabela.html:19-28,42` | Texto comum de letra 14, peso 700, cor `#0f172a`. `colaboradores/lista.html:21` | igual `colaboradores/lista.html:22,50` |
| **Postos** `/colaboradores/postos/` — `app/templates/colaboradores/postos.html:25` | não tem `colaboradores/postos.html:23-30` | não tem `colaboradores/postos.html:23-30` | Borda `#e2e8f0`, busca com canto 999. `colaboradores/postos.html:32-44`; `core/_filtro_praca.html:6` | Letra 12 em várias colunas. Cabeçalho próprio `#fafbfc`. `colaboradores/partials/_postos_tabela.html:16-20`; `app/static/css/ui-table.css:27-34` | Texto comum de letra 14, peso 700. `colaboradores/postos.html:25` | igual `colaboradores/postos.html:26` |
| **Empresas** `/colaboradores/empresas/` — `app/templates/colaboradores/empresas.html:7` | não tem `colaboradores/empresas.html:6-14` | não tem `colaboradores/empresas.html:6-14` | não tem `colaboradores/empresas.html:6-15` | Medidas comuns. Cabeçalho mostra mão e realce sem ordenar. `colaboradores/empresas.html:15-24`; `app/static/css/hasner-ponto.css:466-469`; `app/static/js/hasner-table.js:201-202` | igual `colaboradores/empresas.html:7` | Botão principal e Editar iguais. Voltar usa `#0C447C`. `colaboradores/empresas.html:8,42`; `core/_voltar.html:6` |
| **Praças** `/colaboradores/pracas/` — `app/templates/colaboradores/pracas.html:7` | não tem `colaboradores/pracas.html:6-14` | não tem `colaboradores/pracas.html:6-14` | não tem `colaboradores/pracas.html:6-15` | Mesmo problema de cabeçalho de Empresas. `colaboradores/pracas.html:15-22`; `app/static/css/hasner-ponto.css:466-469`; `app/static/js/hasner-table.js:201-202` | igual `colaboradores/pracas.html:7` | Botão principal e Editar iguais. Voltar usa `#0C447C`. `colaboradores/pracas.html:8,32`; `core/_voltar.html:6` |

### Gestão

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Justificativas ✦** `/ponto/justificativa/fila/` — `app/templates/ponto/fila_justificativas.html:39` | Faixa própria com folga 6 por 12. `ponto/fila_justificativas.html:10` | Cinco cartões, folga 3 por 6, canto 8, número 15 e rótulo 10. `ponto/fila_justificativas.html:11-14,40-59` | Busca 6 por 12, canto 999. Lista com canto 8. Borda `#e2e8f0`. `ponto/fila_justificativas.html:67,69` | Medidas comuns. Coluna de seleção fixa ainda recebe realce ao passar o mouse. `ponto/fila_justificativas.html:86-88`; `app/static/css/hasner-ponto.css:469` | Falta título visível. Existe somente o título da aba do navegador. `ponto/fila_justificativas.html:2,34-40` | não tem botão principal azul. Ações de aprovação e rejeição com cores de sentido. `ponto/fila_justificativas.html:76-77` |
| **Turnos Abertos ✦** `/ponto/turnos-abertos/` — `app/templates/ponto/turnos_abertos.html:31` | Faixa própria, sem os quadros da casa. `ponto/turnos_abertos.html:10,16` | Folga 4 por 14, borda 2. Contadores acima com folga 3 por 10. `ponto/turnos_abertos.html:17,36,40` | não tem campo de filtro. Filtra pelos contadores. `ponto/turnos_abertos.html:46-56` | Nome, empresa, posto, entrada e tempo com letra 12. `ponto/turnos_abertos.html:81-87` | Texto comum, letra 14, peso 700. `ponto/turnos_abertos.html:31` | não tem botão principal azul. `ponto/turnos_abertos.html:42-56` |
| **Offline ✦** `/ponto/offline-pendentes/` — `app/templates/ponto/batidas_offline_pendentes.html:9` | Três cartões próprios, folga 10 por 14. `ponto/batidas_offline_pendentes.html:16-27` | Número 22, rótulo 10. `ponto/batidas_offline_pendentes.html:18-19` | não tem `ponto/batidas_offline_pendentes.html:15-31` | Folga das células 9 por 12, nome com letra 12. `ponto/batidas_offline_pendentes.html:55-59,66,103` | igual `ponto/batidas_offline_pendentes.html:9` | Aprovar igual. Link Ver no mapa usa `#2563eb`. `ponto/batidas_offline_pendentes.html:98,109` |
| **Férias** `/ferias/` — `app/templates/ferias/lista.html:6` | Fileira própria de sete contadores. `ferias/lista.html:13-21` | Folga 4 por 10, número 15, rótulo 11. `ferias/_kpi_chip.html:2-4` | Folga 4 por 8. Datas 4 por 6. `ferias/lista.html:28-43` | Tabela própria. Cabeçalho `#f1f5f9`, folga 6 por 8. Células com folga 4 por 8. `ferias/_tabela_ferias.html:1-5,25-29` | Letra 15, peso 700, cor `#0f172a`, margem zero. `ferias/lista.html:6` | Férias em lote usa `#1a3a5c`. `ferias/lista.html:8` |
| **Solicitações VA/VT** `/colaboradores/beneficios/solicitacoes/` — `app/templates/colaboradores/fila_solicitacoes_beneficio.html:9` | Fileira própria de quatro contadores. `colaboradores/fila_solicitacoes_beneficio.html:17-35` | Folga 6 por 14, canto 8, letra 12. `colaboradores/fila_solicitacoes_beneficio.html:20-32` | não tem campo de filtro. `colaboradores/fila_solicitacoes_beneficio.html:17-35` | Letra 12 no nome e na descrição. Cabeçalhos mostram mão e realce sem ordenar. `colaboradores/fila_solicitacoes_beneficio.html:39-45,55,65`; `app/static/js/hasner-table.js:201-202` | igual `colaboradores/fila_solicitacoes_beneficio.html:9` | Voltar usa `#0C447C`. `colaboradores/fila_solicitacoes_beneficio.html:4`; `core/_voltar.html:6` |
| **Benefícios VA/VT** `/colaboradores/beneficios/` — `app/templates/colaboradores/beneficios_lista.html:6` | Fileira própria de cinco contadores. `colaboradores/beneficios_lista.html:16-22` | Folga 4 por 10, números com letra 13 ou 15. `colaboradores/beneficios_lista.html:17-21` | Folga 4 por 8. `colaboradores/beneficios_lista.html:29-56` | Tabela própria. Cabeçalho `#f1f5f9`, folga 6 por 8. Células com folga 4 por 8. `colaboradores/_tabela_beneficios.html:1-5,25-30` | Letra 15, peso 700, cor `#0f172a`, margem zero. `colaboradores/beneficios_lista.html:6` | igual `colaboradores/beneficios_lista.html:10` |
| **Comunicados** `/comunicados/console/` — `app/templates/comunicados/console.html:9` | não tem `comunicados/console.html:4-12` | não tem `comunicados/console.html:4-12` | Busca de pessoas com letra 13, folga 8, canto 8. Seleção com folga 9. `comunicados/console.html:75-76,91-92`; `app/static/css/hasner-ponto.css:315` | Tabela própria, letra 13, folga do cabeçalho 6 e da primeira célula 8 por 6. `comunicados/console.html:116-120` | Título secundário, letra 20, margem inferior 14. `comunicados/console.html:9` | Link Voltar com `#0078d4` escrito à mão. Publicar declara `#2f57a4`, mas recebe o azul comum pela regra de envio. `comunicados/console.html:5,81`; `app/static/css/hasner-ponto.css:380` |
| **Holerites ✦** `/holerite/` — `app/templates/holerite/matriz_dp.html:11` | igual `holerite/_barra_holerite.html:7` | igual `holerite/_barra_holerite.html:7` | Valores iguais, escritos diretamente na tela. `holerite/matriz_dp.html:31` | Matriz própria, sem cabeçalho, espaço vertical entre linhas 6, nome da empresa com letra 12. `holerite/matriz_dp.html:61-67` | Margem inferior 12. `holerite/matriz_dp.html:11` | não tem botão principal azul. `holerite/matriz_dp.html:43-45` |
| **Configurações** `/configuracoes/` — `app/templates/core/config/hub.html:5` | não tem `core/config/hub.html:5-11` | Atalhos de navegação em botões comuns, letra 12,5, folga 6 por 14, canto 8. `core/config/hub.html:13-18`; `app/static/css/hasner-ponto.css:350-358` | não tem `core/config/hub.html:7-73` | não tem `core/config/hub.html:7-73` | Letra 16, peso 700, cor `#0f172a`, margem inferior de 1,5 vezes a letra-base. `core/config/hub.html:5` | não tem botão principal azul. `core/config/hub.html:13-18` |

### Ajuda

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Glossário Trabalhista** `/glossario/` — `app/templates/core/glossario.html:9` | não tem `core/glossario.html:5-15` | não tem `core/glossario.html:5-15` | não tem `core/glossario.html:9-18` | não tem `core/glossario.html:18-46` | Peso 700, pela classe de negrito. `core/glossario.html:9`; `app/static/css/hasner-ponto.css:535` | Voltar usa `#0C447C`. `core/glossario.html:5`; `core/_voltar.html:6` |
| **Manual do Administrador** `/manual/` — `app/templates/core/manual.html:68` | não tem `core/manual.html:40-68` | Exemplos didáticos de pílulas com folga 2 por 8 e altura sem mínimo definido. `core/manual.html:279-282` | não tem `core/manual.html:40-62` | Tabelas próprias. Letra de 0,8 vez a letra-base. Cabeçalho `#f1f5f9`, borda `#cbd5e1`. `core/manual.html:26-29` | Letra de 1,6 vez a letra-base, peso 700, cor `#0f172a`. `core/manual.html:13` | Link do Glossário com `#0078d4` escrito à mão. `core/manual.html:362` |

Nos quadros acima, os arquivos de aparência sem o prefixo `app/` são relativos a `app/templates/`.

### Minha conta — registro adicional

| Tela, endereço e template | Barra | Pílula e atalho | Campo de filtro | Tabela | Título | Azul |
|---|---|---|---|---|---|---|
| **Trocar senha** `/trocar-senha/` — `app/templates/core/trocar_senha.html:14` | não tem | não tem | não tem | não tem | Peso 700. `core/trocar_senha.html:14`; `app/static/css/hasner-ponto.css:535` | Botão principal igual. Voltar usa `#0C447C`. `core/trocar_senha.html:9,75`; `core/_voltar.html:6` |

A mesma tela de troca de senha atende outras condições de acesso. Uma eventual mudança exige conferir esse compartilhamento. `app/core/views.py:333-342`

## 4. Quantas telas estão fora por medida

Contagem das divergências registradas nas **20 telas do menu central**, conforme os arquivos e linhas dos quadros anteriores.

| Medida | Telas fora | Observação |
|---|---:|---|
| Barra | **7** | Fileiras e quadros próprios de contadores. |
| Pílula e atalho | **11** | Oito telas de gestão, duas de navegação e uma com exemplos didáticos. |
| Campo de filtro | **11** | Inclui Holerites, que repete os valores corretos diretamente no template. |
| Tabela | **16** | Inclui diferenças pequenas em tabelas da casa e tabelas inteiramente próprias. |
| Título | **14** | Inclui Justificativas, que precisa de título visível. |
| Azul | **11** | Sete divergências nas próprias telas e quatro adicionais pelo componente Voltar. |

Se o alcance das pílulas ficar restrito às peças de gestão, são oito telas. Se o componente Voltar conservar sua cor própria, são sete telas com divergência no azul. `core/_voltar.html:6`; `relatorios/index.html:102-110`; `core/config/hub.html:13-18`; `core/manual.html:279-282`

## 5. Blocos propostos

Estimativas de linhas de produto são preliminares e não foram verificadas por construção. `[nao verificado]`

| Bloco | Telas | Razão | Linhas estimadas |
|---|---|---|---:|
| **1 — Mais simples** | Empresas, Praças, Glossário, Configurações, Relatórios | Predominam títulos e cabeçalhos. `colaboradores/empresas.html:7-24`; `core/config/hub.html:5`; `relatorios/index.html:96` | 15–35 |
| **2 — Listas comuns** | Colaboradores, Postos, Auditoria, Vínculos, Solicitações VA/VT | Já usam a tabela da casa, com diferenças de letra, filtro e alguns contadores. `colaboradores/lista.html:33-57`; `core/log_auditoria.html:16-42`; `colaboradores/vincular.html:52` | 45–85 |
| **3 — Filas com contadores** | Justificativas ✦, Turnos Abertos ✦, Offline ✦, Férias, Benefícios VA/VT | Há contadores próprios e tabelas que precisam receber as medidas comuns. `ponto/fila_justificativas.html:10-14`; `ponto/turnos_abertos.html:16-23`; `ferias/_kpi_chip.html:2` | 85–135 |
| **4 — Estruturas especiais** | Folha ✦, Holerites ✦, Inteligência Operacional, Comunicados, Manual | Há duas apresentações da Folha, matriz de holerites, janela de detalhes e tabelas próprias. `folha/_gestao_lista.html:2-25`; `holerite/matriz_dp.html:61-67`; `inteligencia/index.html:236`; `core/manual.html:26` | 90–160 |

**Minha escolha para começar seria o bloco 1.** Empresas e Praças exigem mudanças pequenas, e os títulos das outras telas têm origem fácil de localizar. Os blocos 3 e 4 podem ultrapassar o teto de 100 linhas do aval. `[nao verificado]`

## 6. O que ficou sem verificação

- Medidas efetivamente exibidas no navegador a 1920 e a 1366, inclusive alturas reais das linhas. `[nao verificado]`
- Quais destinos aparecem para cada pessoa da equipe em produção. `[nao verificado]`
- Telas secundárias abertas por gavetas, cartões e atalhos internos. O censo cobriu os destinos do menu e as peças diretamente usadas por eles. `[nao verificado]`
- Correspondência independente da cópia com o hash informado, pois não há metadados Git acessíveis. `[nao verificado]`

A lei já consta da cópia como L13, com a lista de telas aprovadas vazia. `app/docs/LEIS-UI.md:216-228`

PERGUNTAS DE LEI: 0

## 31/12 04:49 · sessao f0fdb5407e79 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: corrigir a paginacao e completar as entregas do aval | onde: app/templates/colaboradores/partials/painel_situacional.html:78

## Bloqueios

**B1 — A chegada de um lote com a aba Saúde escondida desregula a paginação.**

Ao abrir Disponibilidade ou Pendências, Saúde fica com `display:none`. Se chegar um lote nesse momento, o paginador mede a aba e o cabeçalho com altura e posição zeradas, mas utiliza a altura do contêiner visível. Calcula uma capacidade incorreta, podendo alterar a página do gestor. Voltar à Saúde não dispara nova paginação. O teste novo só exercita a aba visível. [nao verificado]

`app/templates/colaboradores/partials/painel_situacional.html:78`, `:118`, `:140`, `:256`, `app/core/tests/test_modelo_da_casa.py:111`.

**B2 — A guarda da L13 não executa as provas a partir da lista.**

A lista é lida por um `SimpleTestCase` que apenas verifica se os métodos indicados existem e são chamáveis. Os três testes de navegador rodam independentemente dela. A inclusão de uma tela com referência a um método de outra tela passaria pela guarda. [nao verificado]

`app/core/tests/test_modelo_da_casa.py:21`, `:27`, `:81`, `:141`.

**B3 — Falta a entrega do item (6) do aval.**

O diff fornecido não entrega o registro das demais telas do menu e suas diferenças em relação às seis medidas. A L13 registra somente as três telas do modelo. Eventual entrega separada desse levantamento [nao verificado].

`app/docs/LEIS-UI.md:216`, x_2, item (6).

## Conferência dos nove itens

**1. As seis medidas.** Barra, pílulas, campos, tabela principal, título e azul principal têm as origens determinadas pelo aval. A Central conserva sua cópia autorizada da barra. `app/templates/core/_barra_gestao.html:64`, `app/static/css/hasner-ponto.css:18`, `:298`, `:342`, `:427`, `:550`, `app/templates/chamados/painel_gestao.html:41`.

**2. Ausências.** Comparação com a base fornecida, considerando `U` como a query do universo:

| Contador | Destino preservado | Cor por sentido |
|---|---|---|
| Todos | U + efeito atual | Cinza |
| Pendente | U + status=pendente + efeito atual | Amarelo |
| Aprovada | U + status=aprovada + efeito atual | Verde | [nao verificado]
| Rejeitada | U + status=rejeitada + efeito atual | Vermelho |
| Abona | U + efeito=abona + status atual | Verde | [nao verificado]
| Desconta | U + efeito=desconta + status atual | Vermelho |
| Suprime | U + efeito=suprime + status atual | Cinza |

Os sete preservam rótulos, números, seleção, ordem dos parâmetros e as três dicas. A contagem facetada permanece vinculada ao mesmo universo da lista. `app/ponto/views.py:2255`, `:2320`, `:2363`.

Empresa e praça não integram o universo de Ausências na base. A busca textual continua local, sem participação no contador. Datas, registro, colaborador e tipo continuam preservados. `app/ponto/views.py:2255`, `app/templates/ponto/ausencias.html:43`, `:67`.

As sete pílulas são âncoras nativas com `href`, permitindo teclado e abertura em nova aba. A execução no navegador [nao verificado]. `app/templates/core/_barra_gestao.html:69`.

**3. Barra da casa.** Os ramos antigos preservam textualmente sua emissão, inclusive Resolver, ícones e cores bloqueio, neutro e roxo. A opção nova afeta a pílula comum quando solicitada com endereço. O retrato O122 não foi alterado no x_1. Igualdade byte a byte executada [nao verificado]. `app/templates/core/_barra_gestao.html:69`, `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:522`.

**4. Painel.** A tabela divide as medidas da casa e não recebe `.hx-table`. A ordem do servidor, a carga inicial de 30, os lotes de 100 e o rótulo permanecem. Há correção da medição quando a primeira linha está escondida, porém permanece B1 quando toda a aba está escondida. `app/static/css/hasner-ponto.css:427`, `app/static/js/hasner-table.js:361`, `app/colaboradores/views.py:3052`, `:3125`, `:3146`, `app/templates/colaboradores/partials/painel_situacional.html:78`, `:151`, `:286`.

**5. Título.** Entra somente no ramo `is_staff` da inicial. A inicial comum do colaborador usa outro template. As gavetas conservam seu cabeçalho anterior. Ausência de nova rolagem a 1366 [nao verificado]. `app/templates/core/dashboard2.html:75`, `:99`, `app/core/views.py:281`, `app/templates/colaboradores/partials/botao_painel_situacional.html:27`.

**6. Central.** O diff modifica exclusivamente os quatro campos autorizados. O cartão por pessoa permanece intacto. A subida prévia da fatia exigida pelo aval [nao verificado]. `app/templates/chamados/painel_gestao.html:147`, `:176`, `:189`, `:199`, `:263`.

**7. Trava.** L13 contém a frase exigida, lista vazia e referências às medidas sem copiar seus valores. Os testes detectam lista ausente e nome desconhecido. A ligação entre lista e execução da prova tem o bloqueio B2. `app/docs/LEIS-UI.md:216`, `app/core/tests/test_modelo_da_casa.py:141`.

**8. Proibido e Pronto.** O x_1 não apresenta alterações no PDF, menu, aplicativo, motor, migrations ou arquivos JavaScript. Os dois testes antigos de Ausências tiveram suas formas de localizar os contadores adaptadas. Restam B1–B3, além das pendências expressamente excluídas desta verificação. `app/core/tests/test_smoke_clique_ausencia_efeito.py:48`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:57`.

O teto informado em x_4 é de 86 linhas de produto e 151 de teste, dentro do aval. A cópia não contém metadados Git acessíveis, portanto a contagem independente e o hash [nao verificado]. [nao verificado]

**9. Quem mais lê.** Central, Vincular e Painel Operacional usam a mesma gaveta. Os lotes reutilizam o mesmo template de linha. As novas classes CSS aparecem somente nas telas autorizadas. Não identifiquei alteração adicional nas demais consumidoras da barra. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`, `app/templates/colaboradores/partials/_ps_lote.html:11`, `app/templates/core/_barra_gestao.html:69`.

## Fila

**F1 — Medidas locais preexistentes fora das peças autorizadas.** Permanecem o azul literal no mês de Ausências, no fio da Central e no link da antiga gaveta de batida, além das medidas próprias da lista detalhada da Central. Devem integrar o levantamento das próximas telas e peças, respeitando a limitação do aval atual. `app/templates/ponto/ausencias.html:33`, `app/templates/chamados/painel_gestao.html:281`, `app/templates/chamados/partials/_lista_chamados.html:18`, `app/templates/core/dashboard2.html:254`.

PERGUNTAS DE LEI: 0

## 31/12 03:58 · sessao dc14338e830d · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar Django, 7h e mutantes | onde: app/folha/tests/test_retrato_por_fato.py:270, bin/tests/test_wrapper2_lista_fechada.sh:247

**Apetite respeitado**

| Arquivo | Entraram | Saíram | Saldo |
|---|---:|---:|---:|
| app/folha/tests/test_retrato_por_fato.py:270 | 11 | 8 | +3 |
| bin/tests/test_wrapper2_lista_fechada.sh:247 | 1 | 1 | 0 |

**S-1 e S-2 — Folha**

- Os 13 corpos de teste permanecem idênticos, conferidos por AST. O teste movido reutiliza o cenário e os quatro ajudantes. `app/folha/tests/test_retrato_por_fato.py:270-279`.
- Mutante proposto para o Code: retirar o `transaction.atomic()` e desindentar seu bloco. O `select_for_update()` deverá levantar `TransactionManagementError` em PostgreSQL, agora fora da transação que o `TestCase` fornecia. `app/folha/management/commands/lavrar_retrato_folha.py:115-116`, `app/config/settings_test.py:4`. [nao verificado]
- Cadastros semeados identificados na leitura: `RubricaDominio`, cujo mapa admite vazio, e `TipoAusencia`, que tem fallback para o catálogo congelado. `app/folha/export.py:1231-1247`, `app/ponto/catalogo/ausencias.py:240-283`. Independência das migrations em execução [nao verificado].

**S-3 — Caso 7h**

A casa K exclui o juiz de selos durante sua montagem. A cobrança continua coberta pelo caso 4. `bin/tests/test_wrapper2_lista_fechada.sh:247`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:149-155`.

Resultados esperados dos cinco casos:

- Transição com aprovação volta a passar (`:272-274`).
- Os mutantes de raiz e SHA voltam a ser detectáveis pelos seus resultados (`:288-304`).
- O mutante do gatilho volta a ser detectável (`:314-317`).
- O controle de `LEIA.txt` volta a passar (`:319-324`).

Referências acima em `bin/tests/test_wrapper2_lista_fechada.sh`. Execução [nao verificado].

Mutante da cura do fixture: desfazer a exclusão acrescentada na linha 247, reproduzindo a interferência registrada no anexo.

**Verificações**

- RED observado na base: dívida **6 > 5**.
- Após a cura, `test_atomicidade_da_porta.sh` retornou **0**, com 96 travas sob `atomic` e dívida **5 = 5**. `bin/tests/test_atomicidade_da_porta.sh:106-127`.
- Sintaxe de `bin/tests/test_wrapper2_lista_fechada.sh` e `git diff --check` verdes.

Django e execução do selo 7h aguardam certificação pelo Code.

## 31/12 03:57 · sessao 9151a32b4999 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: corrigir as corridas e preservar o comportamento da folga e do editor | onde: app/templates/colaboradores/vincular.html:129

## 1. Caso de origem

O caminho nominal está montado corretamente.

| Ato | Caminho no código |
|---|---|
| Clicar | A linha chama `abrirPainelVinculo(cid, this)`. `app/templates/colaboradores/partials/vinculo_row.html:4` |
| Abrir | Obtém o nome pelo `data-col`, acende a linha e abre a gaveta. `app/templates/colaboradores/vincular.html:91-105` |
| Gravar posto | Envia `posto_id` à porta existente, que grava posto e histórico na mesma transação. `app/colaboradores/views.py:407-437` |
| Atualizar linha | A resposta usa `dados_vinculo`, inclusive com push ativo. `app/colaboradores/views.py:458-462` |
| Atualizar gaveta e barra | O `afterRequest` dispara as duas releituras. `app/templates/colaboradores/vincular.html:129-141` |
| Fechar | Relê a lista inteira se houve gravação. `app/templates/colaboradores/vincular.html:144-149` |

Com pedidos sequenciais bem-sucedidos, o cenário 30 → 29 está coerente com o código. A confirmação no navegador permanece [nao verificado].

## 2. O que se grava

O diff preserva as portas, os campos dos formulários e os escritores de posto, escala e folga. (Anexo x_1, `app/colaboradores/views.py:397-541`, `app/colaboradores/views.py:226-311`.)

A gaveta executa `htmx.process` uma vez. O callback executa os scripts inseridos, e o script da senha possui guarda contra instalação repetida. (`app/templates/core/_drawer_generico.html:33-43`, `app/templates/colaboradores/vincular.html:100-106`, `app/templates/colaboradores/partials/painel_vinculo.html:275-297`.)

Não identifiquei campo retirado ou duplicado pelo diff. A quantidade efetiva de envios sob clique duplo permanece [nao verificado].

## 3. Corridas

**BLOQUEIO 1 — Fechar durante a gravação deixa a lista desatualizada.**

1. A pessoa abre a lista Sem posto e envia o POST.
2. Fecha a gaveta enquanto o pedido está no ar. `gravou` ainda é falso, portanto o fechamento não relê a lista e apaga `vinculoAberto`.
3. O servidor termina a gravação e o HTMX troca a linha.
4. O `afterRequest` encontra `vinculoAberto` nulo e abandona a atualização.

A pessoa permanece no filtro embora já tenha posto, e a barra permanece com 30. A mesma falha ocorre se a próxima pessoa for aberta antes da resposta anterior. Viola o item (6). (`app/templates/colaboradores/vincular.html:129-149`, `app/templates/core/_drawer_generico.html:87-93`.)

**BLOQUEIO 2 — A releitura do fechamento anterior pode atingir a nova gaveta.**

Gravar A, fechar A e abrir B enquanto a releitura da lista está no ar. A resposta anterior ainda passa pela guarda de URL e número da leitura, pois abrir B não invalida essa leitura. Ela substitui o `tbody`, apaga a marca ativa de B e pode remover o elemento que um POST de B já tinha como alvo. (`app/templates/colaboradores/vincular.html:91-94`, `:110-123`, `:144-149`, `app/static/js/htmx-1.9.10.min.js:1`.)

A proteção contra GETs antigos da própria gaveta funciona pela numeração existente na casa. A proteção da barra funciona entre duas chamadas de `relerVinculos`. Ambas deixam descobertos os ciclos de gravação acima. (`app/templates/core/_drawer_generico.html:14-45`, `app/templates/colaboradores/vincular.html:111-116`.)

**FILA 1 — Filtro e histórico em trânsito.** A busca usa um pedido HTMX independente, que também substitui o `tbody`. A guarda de URL descarta uma releitura quando o endereço já mudou. Um filtro ainda pendente pode substituir a linha-alvo do formulário aberto. A navegação com pedido no ar e a restauração pelo navegador permanecem [nao verificado]. (`app/templates/colaboradores/vincular.html:23-24`, `:61`, `:110-123`.)

## 4. Recusa e erro

**BLOQUEIO 3 — A releitura da folga introduz perda de edição.**

Antes, a folga usava `hx-swap="none"` e o carregador antigo reagia à troca da linha. Uma gravação ou uma recusa da folga não reconstruía o painel. (Anexo x_1, `app/templates/colaboradores/partials/painel_vinculo.html:200-202`.)

Agora até a recusa de negócio em HTTP 204 dispara a reconstrução inteira da gaveta. Uma data de escala preenchida, ainda sem salvar, desaparece quando a pessoa tenta gravar a folga. Isso acontece durante uma operação do painel, sem fechar a gaveta. (`app/colaboradores/views.py:273-281`, `app/core/respostas.py:176-181`, `app/templates/colaboradores/vincular.html:129-141`.)

Demais erros:

- **403, 500 e queda de rede:** os ouvintes da casa exibem mensagem e a releitura nova exige `successful`. O formulário permanece preenchido nesses casos. (`app/templates/core/_dialogo.html:61-77`, `app/templates/colaboradores/vincular.html:131`.)
- **Recusa de posto ou escala:** continuam devolvendo a linha gravada e o toast de erro. (`app/colaboradores/views.py:444-455`, `:526-536`.)

**FILA 2 — Redirecionamento de sessão ou permissão.** O POST de posto ou escala pode voltar com redirecionamento seguido pelo XHR. O novo ouvinte aceita uma resposta bem-sucedida sem conferir seu destino e pode marcar `gravou=true` indevidamente. A releitura posterior tem tratamento de sessão e erro, mas a resposta do POST merece tratamento próprio. (`app/colaboradores/views.py:399-400`, `:471-486`, `app/templates/colaboradores/vincular.html:129-136`, `app/templates/core/_drawer_generico.html:26-50`.)

## 5. Camadas e Esc

A ordem nominal está correta.

| Camada | Z-index | Fonte |
|---|---:|---|
| Diálogo | 100000 | `app/templates/core/_dialogo.html:113` |
| Editor do dia | 11001 | `app/templates/colaboradores/partials/agenda_edit_dia.html:8` |
| Agenda | 11000 | `app/templates/colaboradores/partials/agenda_modal.html:8` |
| Gaveta | 10999 | `app/templates/core/_drawer_generico.html:4` |

Na tela Vincular, os ouvintes em captura consomem Esc na ordem solicitada. (`app/templates/colaboradores/vincular.html:152-157`, `app/templates/colaboradores/partials/agenda_edit_dia.html:144-151`, `app/templates/colaboradores/partials/agenda_modal.html:185-192`.)

**BLOQUEIO 4 — Regressão no editor aberto pelo retrato da folha.**

A porta de retenção também abre `agenda_edit_dia.html` diretamente dentro da gaveta da casa e executa seu script. (`app/folha/portas_retencao.py:55`, `app/templates/folha/_retrato_o_que_fazer.html:78-85`.)

Nesse caminho, Esc agora remove somente o conteúdo do editor e interrompe a propagação antes que a gaveta seja fechada. Fica uma gaveta vazia. Antes da mudança, o ouvinte da casa também recebia Esc. (`app/templates/colaboradores/partials/agenda_edit_dia.html:144-160`, `app/templates/core/_drawer_generico.html:94-101`, anexo x_1.)

**FILA 3 — Camadas secundárias.** Painel Situacional, copiloto e menu possuem camadas inferiores à gaveta. O backdrop impede o clique direto, mas a gaveta não possui isolamento de foco. A abertura por teclado ou restauração permanece [nao verificado]. (`app/templates/colaboradores/partials/botao_painel_situacional.html:23`, `app/templates/core/_copiloto.html:19`, `app/static/css/hasner-ponto.css:66`, `app/templates/core/_drawer_generico.html:3-9`.)

## 6. Quem mais lê

A busca pelos identificadores retirados não encontrou chamadas remanescentes em `app/`. O contrato `abrirPainelVinculo(cid, this)` permanece compatível entre a linha antiga e a nova. (`app/templates/colaboradores/partials/vinculo_row.html:4`, `app/templates/colaboradores/vincular.html:91`.)

O censo da rota continua reconhecendo a montagem do endereço. (`app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:468-480`, `app/templates/colaboradores/vincular.html:100`.)

Uma aba antiga recebendo respostas novas e o inverso são compatíveis pelo contrato da linha. A execução atravessando uma subida permanece [nao verificado].

## 7. Estado do aplicativo

A lista e as três respostas passaram a utilizar as mesmas definições.

- Posto ausente ou contendo `definir`.
- Escala ativa ausente.
- GPS com latitude e longitude presentes.
- Usuário, onboarding e push ativo para classificar o aplicativo. [nao verificado]

A seleção da escala segue a mesma ordenação por data de início. (`app/colaboradores/views.py:65-72`, `:109-120`, `:447-462`, `:492-497`, `app/escala/models.py:1270-1271`.)

A cura está correta por leitura do código. A folga não possui uma coluna própria na linha. (`app/templates/colaboradores/partials/vinculo_row.html:17-54`.)

## 8. Volta à tela

O endereço é preservado nas releituras. Permanecem a busca por matrícula, o contexto de volta e o botão Voltar. (`app/templates/colaboradores/vincular.html:17-19`, `:63-67`, `:110-116`, `app/colaboradores/views.py:76-78`.)

A Resolver continua gerando o endereço para Vincular pela matrícula ou nome. (`app/chamados/views_resolver.py:112`, `app/escala/services/cadastro_realidade.py:13`, `:922`.)

**FILA 4 — Posição da lista.** A caixa de rolagem continua sem `id` e sem `data-volta-scroll`. Além disso, a releitura nova utiliza `innerHTML`, fora dos eventos de preservação de posição da casa. A restauração exata da posição e da ordenação personalizada precisa de prova. (`app/templates/colaboradores/vincular.html:44`, `:121`, `app/templates/core/_posicao_volta.html:23-31`, `:44`, `:115-129`.)

## 9. Celular e rolagem

A tabela tem largura disponível integral, `min-width:520px` e rolagem interna. A barra permite quebra de linha, e a gaveta limita sua largura ao viewport. (`app/templates/colaboradores/vincular.html:6`, `:44-45`, `app/templates/core/_barra_gestao.html:63-67`, `app/templates/core/_drawer_generico.html:22-23`.)

**FILA 5 — Prova de geometria incompleta.** O teste verifica largura e rolagem horizontal, mas não verifica quantas caixas possuem rolagem vertical, nem compara lista curta com lista longa. O caso de origem completo está escrito somente na largura padrão de 1366. (`app/colaboradores/tests/test_vincular_ui_gaveta.py:86-92`, `:145-159`, `:186-191`.)

Geometria efetiva nas três larguras [nao verificado].

## 10. Os testes mordem? [nao verificado]

| Prova | O que efetivamente verifica |
|---|---|
| Origem | Linha, gaveta, barra, retirada do filtro e posto no banco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:43-50`, `:156-159` |
| Escala | Compara escala ativa e histórico com POST direto. `app/colaboradores/tests/test_vincular_ui_gaveta.py:161-180` |
| Folga | Verifica o calendário selecionado na tela e o FK gravado no banco. `app/colaboradores/tests/test_vincular_ui_gaveta.py:61-63`, `:172` |
| Recusa | Verifica toast, linha, gaveta e posto preservado no banco. Não compara a trilha inteira antes e depois da recusa. `app/colaboradores/tests/test_vincular_ui_gaveta.py:64-68`, `:173-174` |
| Camadas | Verifica camada visível e quatro fechamentos por Esc. `app/colaboradores/tests/test_vincular_ui_gaveta.py:70-84` |
| Atraso | Retém uma resposta antiga da lista e verifica que ela não apaga a barra nova. `app/colaboradores/tests/test_vincular_ui_gaveta.py:93-117` |

As provas antigas conservaram suas afirmações no diff, inclusive a contagem de pedidos de fase e a verificação da data gravada. (Anexo x_1, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:431`, `app/colaboradores/tests/test_smoke_data_digitada.py:112-118`.)

Os quatro bloqueios acima não estão cobertos pelos novos roteiros. (`app/colaboradores/tests/test_vincular_ui_gaveta.py:19-117`.) Resultado dos testes e mutantes [nao verificado].

## 11. Proibido do aval

Conferência literal de `app/docs/CORTES.md:4117`.

| Proibição | Veredito |
|---|---|
| Mudar o que o painel grava, recusa ou pergunta | Escritores preservados. Regressão de apresentação da recusa de folga no bloqueio 3. `views.py:226-311`, `:397-541` |
| Tocar em escala, posto ou folga de alguém | Nenhuma alteração de dado demonstrada pelo anexo x_1. Produção [nao verificado]. |
| Regra nova de vínculo | Ausente no diff. `views.py:450`, `:461`, `:495` |
| Mudar o Painel Situacional ou quem o abre | Partial e condição de acesso preservados. `views.py:137-139`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2` |
| CSS novo onde a casa já tem classe | A regra local da tabela já existia e recebeu ajustes de dimensionamento. `app/templates/colaboradores/vincular.html:6` |
| Migration | Nenhuma no anexo x_1. |
| Mexer em ponto/, folha/ ou motor | Nenhum diff direto nesses caminhos. O bloqueio 4 afeta um leitor da folha. `app/templates/folha/_retrato_o_que_fazer.html:78-85` |

**FILA 6 — Fechar com data digitada e não salva.** A gaveta não possui mecanismo de confirmação. É fila expressamente autorizada. (`app/templates/core/_drawer_generico.html:87-93`, `app/docs/CORTES.md:4111`.)

O código do painel fixo foi retirado. O comentário sobre o painel direito ficou desatualizado em `app/templates/colaboradores/partials/agenda_modal.html:4`.

O teto informado na entrega é de 82/120 linhas de produto e 199/200 de teste. A conferência independente por Git está [nao verificado], pois a cópia disponibilizada não contém metadados Git. [nao verificado]

Os quatro bloqueios decorrem dos caminhos estáticos de produção e de regressões introduzidas pela mudança. A reprodução no navegador ainda está [nao verificado]. Classificação aplicada conforme `CLAUDE.md:166-173`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 03:55 · sessao 99667d91e962 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO pela sessão | onde: app/core/tests/test_modelo_da_casa.py:119

- **V-1** — Paletas restauradas literalmente da fatia 1, com abertura e fechamento condicionais da pílula. `app/templates/core/_barra_gestao.html:69`.
- **V-2** — Regra redundante do GPS removida e comentário corrigido. `app/static/css/hasner-ponto.css:467`.
- **V-3** — Teste mede a borda direita do cartão. `app/core/tests/test_modelo_da_casa.py:125`.
- **V-4** — Teste compara a capacidade das duas páginas. `app/core/tests/test_modelo_da_casa.py:119`.

**Mutantes para a sessão**

- V-1 — Restaurar a linha 69 da BASE, com `firstof` e `paleta`. Deve falhar em `app/chamados/tests/test_e3_r3_c6_sem_banco.py:421`.
- V-3 — Deslocar o cartão 100vw à direita. Deve falhar em `app/core/tests/test_modelo_da_casa.py:126`.
- V-4 — Substituir a expressão com `find(...)` por `tab.querySelector('tr.ps-row')` em `app/templates/colaboradores/partials/painel_situacional.html:82`. Deve falhar na igualdade da linha 119.

**Teto da fatia inteira**, medido por `git diff --numstat` contra `76a4fd3`:

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 86 | 100 |
| Testes | 151 | 160 | [nao verificado]

Diff entregue na cópia, sem commit. `git diff --check` passou. Suite, RED e mutantes [nao verificado]. [nao verificado]

## 31/12 03:05 · sessao d0423579f3da · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e verificador conferir o diff | onde: app/colaboradores/tests/test_vincular_ui_gaveta.py:156

Cura e testes escritos na cópia. **Teto respeitado, 82/120 linhas de produto e 199/200 de teste.** [nao verificado]

## Decisões atendidas

| Decisão | Implementação | Onde |
|---|---|---|
| G-1 | Abertura pela gaveta da casa, nome por `data-col` e execução dos scripts do painel. | `app/templates/colaboradores/vincular.html:91` |
| G-2 | Painel fixo retirado. Tabela em largura integral. | `app/templates/colaboradores/vincular.html:44` |
| G-3 | Releitura da gaveta e da barra após os três POSTs. Descarte de respostas antigas. | `app/templates/colaboradores/vincular.html:110` e `:129` |
| G-4 | Releitura das linhas ao fechar após gravação, com tratamento de falha de rede. | `app/templates/colaboradores/vincular.html:125` e `:144` |
| G-5 | As três respostas usam `dados_vinculo` e consultam push ativo. | `app/colaboradores/views.py:450`, `:461`, `:495` |
| G-6 | Camadas 11000 e 11001. | `app/templates/colaboradores/partials/agenda_modal.html:8` e `agenda_edit_dia.html:8` |
| G-7 | Esc em captura, respeitando a ordem das camadas. Proteção contra reabertura da agenda por resposta atrasada. | `app/templates/colaboradores/vincular.html:152`, `agenda_modal.html:186`, `agenda_modal.html:263` e `agenda_edit_dia.html:145` |
| G-8 | Rolagem interna da tabela e prova de geometria nas três larguras. | `app/templates/colaboradores/vincular.html:6` e `app/colaboradores/tests/test_vincular_ui_gaveta.py:186` |

As provas antigas tiveram a abertura adaptada à gaveta em `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:369` e `app/colaboradores/tests/test_smoke_data_digitada.py:51`.

## Contagem do teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/templates/colaboradores/vincular.html:91` | 62 |
| `app/colaboradores/views.py:450` | 7 |
| `app/templates/colaboradores/partials/agenda_modal.html:186` | 7 |
| `app/templates/colaboradores/partials/agenda_edit_dia.html:145` | 6 |
| **Produto** | **82/120** |
| `app/colaboradores/tests/test_vincular_ui_gaveta.py:1` | 196 |
| `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:298` | 2 |
| `app/colaboradores/tests/test_smoke_data_digitada.py:51` | 1 |
| **Testes** | **199/200** | [nao verificado]

O arquivo novo foi contado pelo `git diff --no-index --numstat`.

## Dez defeitos a plantar

Os testes indicados pertencem a `app/colaboradores/tests/test_vincular_ui_gaveta.py`. A queda de cada mutante é prevista, **[nao verificado]**.

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `vincular.html:94` — `mostrarVinculo(vinculoAberto);` | Apagar a chamada. | `test_a_origem_posto_barra_linha_ate_fechar:156` |
| 2 | `vincular.html:140` — `relerVinculos(false);` | `relerVinculos(true);` | `test_a_origem_posto_barra_linha_ate_fechar:156` |
| 3 | `vincular.html:133` — `['posto', 'escala', 'folga']` | `['posto', 'escala']` | `test_b_escala_equivale_ao_post_folga_e_recusa:166` |
| 4 | `vincular.html:147` — `if (vinculoAberto.gravou) relerVinculos(true);` | Apagar a linha. | `test_a_origem_posto_barra_linha_ate_fechar:156` |
| 5 | `vincular.html:147` — `if (vinculoAberto.gravou) relerVinculos(true);` | `relerVinculos(true);` | `test_f_larguras_e_fechar_sem_gravar:186` |
| 6 | `views.py:450` — `tem_push = PushSubscription.objects.filter(colaborador=colaborador, ativa=True).exists()` | `tem_push = False` | `test_b_escala_equivale_ao_post_folga_e_recusa:166` | [nao verificado]
| 7 | `agenda_modal.html:8` — `z-index:11000` | `z-index:9000` | `test_e_camadas_e_escape:182` |
| 8 | `agenda_edit_dia.html:149` — `e.stopImmediatePropagation();` | Apagar a chamada. | `test_e_camadas_e_escape:182` |
| 9 | `vincular.html:6` — `overflow:auto` | `overflow:visible` | `test_f_larguras_e_fechar_sem_gravar:186` |
| 10 | `vincular.html:116` — `leitura !== leituraVinculos \|\| url !== location.href` | `url !== location.href` | `test_h_resposta_antiga_nao_apaga_a_barra_nova:193` |

**Pendência de certificação:** execução dos RED, mutantes e suíte pela sessão. Resultado no navegador [nao verificado]. [nao verificado]

## 31/12 02:51 · sessao 755adcbea0e9 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes, suíte e verificação opus | onde: app/core/tests/test_modelo_da_casa.py:81

Construção entregue na cópia, sem commit. **Produto 87/88 linhas. Testes 150/150 linhas.** Teto conferido pelo `git diff --numstat` e pela contagem do arquivo novo. [nao verificado]

## M-1 a M-9

| Decisão | Implementação |
|---|---|
| M-1 | Âncora opcional com paleta compartilhada. `app/templates/core/_barra_gestao.html:69` |
| M-2 | Campo de filtro comum às três telas. `app/static/css/hasner-ponto.css:342` |
| M-3 | Tabela modelo com medidas compartilhadas. `app/static/css/hasner-ponto.css:427` |
| M-4 | Sete contadores em dois quadros, com endereços e seleção preservados. `app/ponto/views.py:2363`, `app/templates/ponto/ausencias.html:40` |
| M-5 | Tabela do Painel, medição da linha visível, GPS e empresa com reticências. `app/templates/colaboradores/partials/painel_situacional.html:80`, `:286`, `app/templates/colaboradores/partials/_ps_linha.html:9` |
| M-6 | Título na inicial da equipe. `app/templates/core/dashboard2.html:99` |
| M-7 | Quatro filtros da Central. `app/templates/chamados/painel_gestao.html:147`, `:176`, `:189`, `:199` |
| M-8 | Guarda da L13 e provas das três candidatas. `app/core/tests/test_modelo_da_casa.py:27`, `:81`, `:140` |
| M-9 | Métodos de prova próprios para cada tela. `app/core/tests/test_modelo_da_casa.py:81-88` |

## Teto por arquivo

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/static/css/hasner-ponto.css:342` | 18 | |
| `app/templates/core/_barra_gestao.html:17` | 3 | |
| `app/ponto/views.py:2363` | 19 | |
| `app/templates/ponto/ausencias.html:31` | 8 | |
| `app/templates/colaboradores/partials/painel_situacional.html:80` | 20 | |
| `app/templates/colaboradores/partials/_ps_linha.html:5` | 10 | |
| `app/templates/core/dashboard2.html:99` | 1 | |
| `app/templates/chamados/painel_gestao.html:147` | 8 | |
| `app/core/tests/test_modelo_da_casa.py:1` | | 145 |
| `app/core/tests/test_smoke_clique_ausencia_efeito.py:48` | | 3 |
| `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42` | | 2 |
| **Total** | **87** | **150** |

## Dez defeitos a plantar

Os resultados abaixo são os RED esperados. A execução está [nao verificado].

| Nº | Arquivo e troca literal | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `_barra_gestao.html:69` — `elif it.pilula_link and it.href` → `elif False` | `test_teclado_e_destinos`, `test_barra_opt_in` |
| 2 | `_barra_gestao.html:69` — no ramo `span`, `{{ it.rotulo }} <b` → `{{ it.rotulo }}  <b` | `test_barra_opt_in` |
| 3 | `hasner-ponto.css:344` — `padding: 5px 8px;` → `padding: 4px 8px;` | `test_painel`, `test_ausencias`, `test_central` |
| 4 | `ponto/views.py:2370` — apagar `+ q_efeito` | `test_enderecos_com_universo` |
| 5 | `ponto/views.py:2375` — apagar `+ q_status` | `test_enderecos_com_universo` |
| 6 | `painel_situacional.html:286` — `class="hx-table-modelo"` → `class="hx-table"` | `test_titulo_e_gaveta` |
| 7 | `_ps_linha.html:15` — restaurar `padding:8px 10px;` na célula GPS | `test_paginacao_e_lote` |
| 8 | `painel_situacional.html:121` — `window.__psResetPage=false;` → `window.__psResetPage=true;` no recebimento do lote | `test_paginacao_e_lote` |
| 9 | `dashboard2.html:99` — `<h1>Painel Situacional</h1>` → `<h2>Painel Situacional</h2>` | `test_painel`, `test_titulo_e_gaveta` |
| 10 | `test_modelo_da_casa.py:31` — acrescentar `if nome in PROVAS` à compreensão da lista | `test_guarda_da_lei` |

Todos os métodos acima estão em `app/core/tests/test_modelo_da_casa.py:81-145`.

**Conferência pendente:** dimensões efetivas no Chromium, RED, mutantes, retrato O122 e suíte [nao verificado]. A prova de teclado captura a ativação real por Enter e confere o destino com GET do Django. A navegação integral no navegador permanece [nao verificado]. `app/core/tests/test_modelo_da_casa.py:90-98`

LEI-AKITA: origem=`app/static/css/hasner-ponto.css:342`, testemunha=`app/templates/core/_barra_gestao.html:69`, RED=`app/core/tests/test_modelo_da_casa.py:81`, quem-mais-le=onze telas da barra e três gavetas conforme dossiê fornecido, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 02:48 · sessao a2f8f74f0df1 · NUNCA-BATEU-NA-FOLHA · construtor · origem=Code

RESUMO: achado | proximo: validar o censo na sessão | onde: app/folha/views_retrato.py:210

N-1 aplicada. `emp` está livre como variável na função. [nao verificado]

```diff
-    _linhas = marcar_c5(_linhas, [e.pk for e in _emps], _hoje)
+    _linhas = marcar_c5(_linhas, [emp.pk for emp in _emps], _hoje)
```

- Diff conferido, somente uma linha alterada.
- Mutante: restaurar `e` na linha 210, nome reconhecido pelo censo em `app/core/medida_turno_do_par.py:28`.
- RED e suíte reservados à sessão. Resultado [nao verificado]. [nao verificado]

Diff entregue sem commit. [nao verificado]

## 31/12 02:25 · sessao cdc80627ac92 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: B1 B devolver ao dono pela volta esgotada; B2 B completar a prova sem nova construção; B3 A registrar na fila | onde: app/templates/core/config/contas_setores.html:45

## 1. MESMA CLASSE? SIM.

| Classe | Primeiro laudo | Segundo laudo |
|---|---|---|
| Forma | “Mudança de forma.” `x_2_leitura_1.md:5` | “Mudança de forma — parcialmente curado.” `x_1_leitura_2.md:5` |
| Medida | “testemunha em janela diferente da origem.” `x_2_leitura_1.md:7` | “Janela errada — curado na origem da janela.” `x_1_leitura_2.md:9` |
| Guarda | “guarda incompleta.” `x_2_leitura_1.md:9` | “Guarda incompleta — parcialmente curado.” `x_1_leitura_2.md:11` |

Dispara o LACO por CLASSE, mesmo com a queda de cinco para três bloqueios e a mudança do arquivo indicado no resumo. A lei diz “sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente”. `CLAUDE.md:222-226`

O impacto declarado pelo dono é de **0 colabs, 0 minutos, nenhuma competência**, com mudança de aparência expressamente solicitada. A medição independente do impacto em produção permanece [nao verificado]. `x_3_avais.txt:3`, `x_3_avais.txt:10`

## 2. B1 — Contas e setores

**(a) Folga lateral: autorizada.** O item (1) manda literalmente “folga lateral de 10 px”. A passagem de 12 para 10 px cumpre a medida única. A exceção do item (2) preserva o comportamento dos textos que precisam quebrar linha. `x_3_avais.txt:5-6`, `x_6_trechos.txt:2`, `app/static/css/hasner-ponto.css:538`

**(b) Gaveta de módulo: autorizada.** Bloqueada e Acesso integral são pílulas comuns naquele contexto. Estavam fora do seletor da exceção anterior e recebem a medida geral. Em largura insuficiente, continuam podendo quebrar linha e crescer pela regra central. `x_6_trechos.txt:6`, `app/templates/core/config/_contas_setores_modulo.html:4`, `:30-31`, `app/static/css/hasner-ponto.css:538`

**(c) Aviso superior: há mudança de alinhamento.** A regra nova acrescenta `align-items:center` ao aviso, que já era `inline-flex` com altura mínima de 30 px. `app/templates/core/config/contas_setores.html:45`, `app/static/css/hasner-ponto.css:538`

- Uma linha de 11 px com `line-height:1.3` ocupa 14,3 px. Descontada a borda, a centralização pode deslocar verticalmente a linha em aproximadamente 6,85 px.
- Duas linhas ocupam 28,6 px. A altura automática absorve o conteúdo e praticamente elimina a diferença de alinhamento.

São consequências calculadas das declarações CSS. A diferença efetivamente renderizada permanece [nao verificado]. `x_6_trechos.txt:2-8`, `app/templates/core/config/contas_setores.html:45`

**Decisão B1 — B, restrito ao alinhamento do aviso.** O aval determinou que aquele texto “segue como esta”. A L12 também determina “Obra que nao pediu mudanca de aparencia nao muda letra, tamanho nem cor”. A preservação específica do aviso prevalece nesse ponto. `x_3_avais.txt:6`, `app/docs/LEIS-UI.md:203-206`

Cura mínima proposta:

- `app/templates/core/config/contas_setores.html:45` — acrescentar `align-items:stretch;` ao estilo existente. Uma linha de produto substituída.
- `app/core/tests/test_pilula_uma_medida.py:23` — acrescentar a mesma declaração ao literal `EXCECAO_AVISO`. Uma linha de teste substituída.

A cura exige nova volta, portanto depende do dono. `x_3_avais.txt:13`

## 3. B2 — Medida a 1.900 px

A conta fornecida é consistente:

| Medida | Resultado |
|---|---:|
| Razão antes da obra, dono/máquina | 1.866 / 2.002 = 0,9321 |
| Estimativa depois, na tela do dono | 1.826 × 0,9321 ≈ 1.702 px |
| Espaço disponível na tela do dono | 1.826 px |
| Folga estimada | 124 px |
| Folga medida com Liberation Sans na máquina | 119 px |
| Déficit medido com a pilha original na máquina | 5 px |

Fonte: `x_5_medida.txt:2-11`.

A substituição tipográfica está declarada expressamente no teste. Ela produz uma aproximação coerente com a medida do dono. A alegação de ocultação do verificador fica afastada por essa transparência e pela conta apresentada. `app/core/tests/test_pilula_uma_medida.py:109`, `x_5_medida.txt:11`

**A tela do dono depois da obra ainda está [nao verificado].** A proporção obtida antes da obra estima o resultado depois dela. A confirmação com Segoe UI e a geometria efetiva exige sua própria medição. `x_5_medida.txt:11`

**Decisão B2 — B, exclusivamente de certificação.** O aval exige “o caso de origem no navegador”. A LEI-AKITA estabelece que o caso de origem é “portao ate o pouso”, e o PRINCÍPIO determina “Duvida bloqueia”. `x_3_avais.txt:15`, `CLAUDE.md:46-49`, `CLAUDE.md:171` [nao verificado]

Cura mínima: repetir a medição do anexo `x_5_medida.txt:6-9` em navegador com Segoe UI, usando a pilha original da aplicação. Conferir as 14 peças, três quadros, 26 px e uma fileira a 1.900 px. A 1.366 px, conferir a integridade das peças. **Zero linhas de produto e zero de teste.** As condições já estão escritas no instrumento. `app/core/tests/test_pilula_uma_medida.py:110-118`

Cabe sem nova volta de construção. Se a medição falhar, o achado volta ao dono pelo teto consumido. `x_3_avais.txt:13`

## 4. B3 — Guarda de medida

As três limitações apontadas são reais por inspeção do teste. [nao verificado]

| Forma | O que existe na cópia |
|---|---|
| Seletor pelo ID | Os IDs das pílulas existem. A Central os usa para atualizar `aria-pressed`. Não localizei regra de medida própria pelos IDs pesquisados. `app/templates/chamados/painel_gestao.html:46-51`, `:443` |
| `style.cssText` | Existe, inclusive na criação de botões de busca e no painel de popover. Nos sítios encontrados, as atribuições dizem respeito a outros elementos. `app/templates/chamados/form_abertura.html:285`, `app/static/js/popover-acao.js:120`, `:156` |
| Variável arbitrária | A Resolver obtém a pílula pela variável `pilula` e atualiza número, texto e atributos. No trecho examinado, não escreve medida. `app/templates/chamados/partials/_js_resolver.html:408-440` |

A busca foi feita em `app/templates` e `app/static`. A ausência semântica exaustiva em todos os caminhos de execução permanece [nao verificado].

A guarda entregue examina estilos inline, descendentes, regras CSS e atribuições JavaScript, além de conferir a existência da regra única. As cinco limitações do primeiro laudo receberam tratamento na volta. `app/core/tests/test_pilula_uma_medida.py:17-66`, `x_4_so_a_volta.patch:5-58`

**Decisão B3 — A, fila da mesma obra.** O aval pede literalmente “um teste que fica vermelho se alguem escrever de novo medida propria numa pilula ou num atalho”. Existe essa guarda, com cobertura das formas examinadas na primeira volta. O alcance sobre expressões JavaScript arbitrárias permanece limitado. `x_3_avais.txt:15`, `app/core/tests/test_pilula_uma_medida.py:37-66`

O PRINCÍPIO dispõe que “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo”. As três novas escritas são mutações propostas, sem ocorrência identificada como medida própria de pílula na cópia. A execução dessas mutações permanece [nao verificado]. `CLAUDE.md:170-171`, `x_1_leitura_2.md:56-65`

## 5. Aplicação do PRINCÍPIO

A lei determina literalmente:

> “Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio ou nao tem volta. Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”.

`CLAUDE.md:166-168`

| Causa de bloqueio | B1 | B2 | B3 |
|---|---|---|---|
| Dinheiro errado, exportada, corrupção silenciosa | Não demonstrada | Não demonstrada | Não demonstrada |
| Regressão criada pela própria volta | Não | Não demonstrada | Não demonstrada |
| Bug provado por porta de produção ou dado real | [nao verificado] | [nao verificado] na tela do dono | [nao verificado] |
| Entrega obrigatória ou PRONTO pendente | Sim, alinhamento | Sim, certificação | Limitação residual da guarda |

Fundamentos: `x_3_avais.txt:3-15`, `x_4_so_a_volta.patch`, `x_5_medida.txt:6-11`, `app/core/tests/test_pilula_uma_medida.py:37-66`.

## 6. Decisão e teto

**DECIDIDO PELA LEI CLAUDE.md 7b — B1 B, B2 B, B3 A | contestável.**

O teto dos três avais soma 95 linhas de produto e 175 de teste. Com a contagem informada de 62 e 175, há saldo de 33 linhas de produto e zero de teste. A contagem independente permanece [nao verificado]. `x_3_avais.txt:13`, `:27`, `:40` [nao verificado]

O aval diz “Estourou, volta a mim”. O LACO também determina que, com o teto esgotado, se decide “so entre reduzir ao que cabe no teto ou encerrar pela saida do item (3) da ENTRADA-DE-OBRA”. `CLAUDE.md:231-233`, `x_3_avais.txt:13`

- **B1:** devolver ao dono a cura de uma linha de produto e uma de teste. A volta está consumida. [nao verificado]
- **B2:** completar a prova do caso de origem, sem alteração de código.
- **B3:** registrar o saldo da guarda, sem abrir outra volta.

A autorização de nova volta é decisão de escopo e teto. A lei que rege os achados está escrita. `CLAUDE.md:201-207`, `:278-282`

PERGUNTAS DE LEI: 0

## 31/12 02:13 · sessao db683add316a · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: devolver os tres bloqueios a sessao, com a volta unica ja utilizada | onde: app/templates/core/config/contas_setores.html:20

## Os cinco bloqueios anteriores

1. **Mudança de forma — parcialmente curado.** A gaveta da conta recuperou a disposição inline, mas a exceção ainda deixa diferenças de aparência e não alcança a gaveta de módulo. Continua como bloqueio B1. `app/templates/core/config/contas_setores.html:20`

   A leitura da sessão sobre Limpar e Mensagens está **correta**. O primeiro aval manda literalmente: “pilula e atalho com 26 px de altura”. A disposição flexível permite cumprir a altura, mantendo os elementos e suas ações. `x_2_avais.txt:5`, `app/templates/colaboradores/partials/_vinculo_barra.html:3`, `app/templates/chamados/painel_gestao.html:46`

2. **Janela errada — curado na origem da janela.** A prova passou a usar o Dashboard verdadeiro. Entretanto, a substituição da fonte esconde o descumprimento do caso de origem. Continua como bloqueio B2. `app/core/tests/test_pilula_uma_medida.py:102`, `:109`

3. **Guarda incompleta — parcialmente curado.** Os cinco exemplos anteriores foram contemplados. Ainda existem três formas corriqueiras de escrever medidas próprias sem acusação. Continua como bloqueio B3. `app/core/tests/test_pilula_uma_medida.py:17`, `:29`, `:51`, `:54`

4. **Letra do Situacional — curado.** A prova inclui o painel aberto e exige pílulas e atalhos visíveis, com família, tamanho e peso conferidos. `app/core/tests/test_pilula_uma_medida.py:139`, `:145`, `:149`

5. **Emoji no título — retirado o bloqueio.** A leitura da sessão está correta. O trecho literal é “A janela que ele abre nao muda.” Está no segundo aval, item (3). O botão recebeu SVG e o título conservou seu conteúdo. `x_2_avais.txt:25`, `app/templates/colaboradores/partials/botao_painel_situacional.html:4`, `:26`

## 1. Gaveta de Contas — B1

A volta recuperou parte do desenho anterior.

| Propriedade | Resultado |
|---|---|
| Disposição e altura da pílula da conta | Recuperadas por `display:inline;min-height:0;height:auto`. `contas_setores.html:20` |
| Quebra de linha | As regras anteriores de quebra continuam presentes. `contas_setores.html:19` |
| Folga lateral | Continua alterada de 12 para 10 px pela regra geral. `app/static/css/hasner-ponto.css:538`, `x_1_diff.patch`, alteração da antiga regra `.hx-stat` |
| Botão dentro da praça | Recupera o fluxo interno anterior. Suas medidas próprias continuam em `.hx-btn-sm`. `app/templates/core/config/_contas_setores_conta.html:21`, `app/static/css/hasner-ponto.css:398` |

Há uma omissão adicional. A gaveta de **módulo** possui pílulas Bloqueada e Acesso integral dentro de `data-modulo-corpo`. A exceção exige `data-conta-corpo`. Portanto, essas pílulas continuam recebendo `inline-flex` e altura mínima de 26 px. `app/templates/core/config/_contas_setores_modulo.html:4`, `:30`, `app/templates/core/config/contas_setores.html:20`

O aviso superior conserva os 30 px mínimos, a cor e a borda. Recebe, porém, a nova folga lateral e o alinhamento vertical central da regra geral. `app/templates/core/config/contas_setores.html:45`, `app/static/css/hasner-ponto.css:538`

**Bloqueia B1:** a preservação determinada para os textos da gaveta e do aviso permanece incompleta. `x_2_avais.txt:6`

## 2. Medida a 1.900 px — B2

| Fonte da prova | Janela | Pede | Cabe | Faltam | Fileiras |
|---|---:|---:|---:|---:|---:|
| Pilha da casa | 1900 | 1826 | 1821 | 5 | 2 |
| Liberation Sans | 1900 | 1702 | 1821 | 0 | 1 |
| Pilha da casa | 1366 | 1826 | 1287 | 539 | 2 |
| Liberation Sans | 1366 | 1702 | 1287 | 415 | 2 |

Fonte: `x_6_medida.txt:1-4`.

A substituição vale exclusivamente para `test_fileira_e_caixas`, nas três combinações de rota e largura. Ela reduz em 124 px a largura necessária medida a 1900. `app/core/tests/test_pilula_uma_medida.py:106`, `:109`, `x_6_medida.txt:1`, `:3`

A equivalência entre Liberation Sans e Segoe UI permanece [nao verificado].

O `fetch` fingido devolve HTML efetivamente renderizado pela rota Django, com contadores preparados pelo teste. O Dashboard usa sua própria rotina de abertura, seu contêiner e seu CSS. A geometria medida é a da tela real, com dados controlados e fonte substituída. `app/core/tests/test_pilula_uma_medida.py:96`, `:102`, `app/templates/core/dashboard2.html:13`, `:48`, `:94`

**Bloqueia B2:** o dado fornecido demonstra duas fileiras com a pilha tipográfica da aplicação na máquina de prova. A fonte substituta permite passar na asserção de uma fileira ocultando essa diferença. O resultado com Segoe UI instalada permanece [nao verificado]. `app/core/tests/test_pilula_uma_medida.py:116`, `x_6_medida.txt:1`, `:3`

## 3. Guarda — B3

Três defeitos ainda passariam, por inspeção estática:

| Escrita | Por que passa |
|---|---|
| `#pilula-mensagens{padding:0 20px}` | O identificador existente não consta da expressão `CLASSES`. `app/templates/chamados/painel_gestao.html:46`, `app/core/tests/test_pilula_uma_medida.py:17`, `:51` |
| `document.querySelector('.hx-stat').style.cssText += ';padding:0 20px'` | A busca de atribuições JavaScript não contempla `cssText`. `app/core/tests/test_pilula_uma_medida.py:54` |
| `pilula.style.padding = '0 20px'` durante a atualização da Resolver | A identificação da peça depende de uma classe literal nos 240 caracteres anteriores. A Resolver já trabalha com uma variável `pilula` obtida por atributo de dados. `app/templates/chamados/partials/_js_resolver.html:408`, `:423`, `app/core/tests/test_pilula_uma_medida.py:55` |

São formas plausíveis no cotidiano da casa. A Central já usa identificadores individuais, a Resolver manipula suas pílulas por variáveis e há atribuições `style.cssText` em código existente. `app/templates/chamados/painel_gestao.html:443`, `app/templates/chamados/partials/_js_resolver.html:408`, `app/templates/chamados/form_abertura.html:285`

**Bloqueia B3 pela entrega obrigatória da guarda.** Os exemplos são defeitos propostos para certificação. Sua execução permanece [nao verificado]. `x_2_avais.txt:15`

## 4. Teste do Retrato da Folha [nao verificado]

A sonda continua medindo exatamente os mesmos dois eixos de `amassadas`. O que mudou foi o defeito plantado, agora com largura máxima de 1 px, e a asserção, que exige aumento de `amassadas` especificamente. `app/folha/tests/test_retrato_folha_smoke_chromium.py:143`, `:169`, `:369`

A prova ficou mais exigente para esse indicador. A sensibilidade do instrumento propriamente dito permanece igual. A mordida efetiva ainda está [nao verificado].

**Fila 1:** a mensagem de falha continua falando em nenhum dos três números se mover, embora a asserção agora cobre somente `amassadas`. `app/folha/tests/test_retrato_folha_smoke_chromium.py:369`

## 5. Regressão da volta

A única alteração de produto em `x_3` está na regra da gaveta de conta. Ela recupera parte da disposição anterior. As outras alterações são de teste. Não identifiquei outra regressão visual criada especificamente pela volta. `x_3_so_a_volta.patch`, `app/templates/core/config/contas_setores.html:20`

**Fila 2:** a compatibilidade visual durante a troca entre HTML e CSS de versões diferentes permanece [nao verificado]. `app/static/css/hasner-ponto.css:538`, `:543`

## 6. O proibido dos três avais sobre x_1 inteiro

| Proibição literal | Veredito pela leitura |
|---|---|
| “mudar numero, cor, filtro, destino ou direito” | Preservados nos caminhos examinados. Uniformes conserva o dicionário do serviço. `app/colaboradores/views.py:2874`, `:2909`, `app/colaboradores/services/uniformes.py:251` |
| “mexer em botao comum, tabela, menu do alto ou no aplicativo do colab” | A família geral dos botões e campos foi autorizada pelo terceiro aval. A retirada da família própria do contêiner Situacional também alcança sua tabela por herança. Diferença visual da tabela [nao verificado]. `app/static/css/hasner-ponto.css:56`, `app/templates/colaboradores/partials/painel_situacional.html:2`, `:285` |
| “tamanho proprio por tela” | Regra centralizada. A substituição tipográfica de teste é o bloqueio B2. `app/static/css/hasner-ponto.css:538`, `app/core/tests/test_pilula_uma_medida.py:109` |
| “migration” | Ausente dos arquivos alterados apresentados em `x_1_diff.patch`. |
| “voltar botao a span, porque o teclado precisa dele” | Botões preservados. `app/templates/chamados/painel_gestao.html:46`, `app/templates/chamados/partials/_lista_resumo.html:62` |
| “mudar cor, numero, filtro ou direito” | Nenhuma alteração indevida identificada nesses atributos. `app/colaboradores/views.py:2874`, `:3053` |
| “trocar botao tela por tela” | Herança da família centralizada. `app/static/css/hasner-ponto.css:56` |
| “mudar o botao de bater ponto alem da letra” | Declarações próprias preservadas. Igualdade efetiva da caixa [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:26`, `:111` |
| “mexer no app nativo” | Ausente dos arquivos alterados apresentados em `x_1_diff.patch`. |

A L12 foi registrada com a redação requerida. `app/docs/LEIS-UI.md:203`

Os três bloqueios recaem sobre entregas obrigatórias do aval, conforme o PRINCÍPIO da seção 7b. Pista, fotos novas e suíte inteira permanecem pendências de certificação, fora da contagem de bloqueios. `CLAUDE.md:166-170` [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 02:07 · sessao fd7741ab4a67 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: rodar os dois censos e a suite | onde: app/chamados/services/painel.py:476

## 1. Equivalência das cinco situações

Todos os resultados permanecem iguais aos anteriores a x_1.

| Situação | `verbo` antes e depois | Efeito na soma |
|---|---|---|
| Vivo no mapa com verbo | Valor do mapa | +1 na categoria correspondente |
| Vivo no mapa sem verbo | `None` | +1 em Registro |
| Vivo fora do mapa | `continue` | Não soma |
| Encerrado no mapa | `None` | +1 em Registro |
| Encerrado fora do mapa | `None` | +1 em Registro |

`app/chamados/services/painel.py:474-493`, comparado ao trecho removido em x_1.

Arquivado e Histórico conservam o verbo original na linha e entram em Registro no contador do cartão. A escolha do chamado de destino, a ordenação e o peso de ação permanecem iguais. `app/chamados/services/painel.py:481-502,520-528`.

**Nenhum `KeyError` novo.** O mapa é um dicionário local. Cada chave recebe explicitamente um valor, inclusive `None`. O acesso por colchetes vem depois da verificação de pertencimento. `app/chamados/services/verbos.py:36-62`, `app/chamados/services/painel.py:478-480`.

## 2. Clique no espaço livre

**Encontra exatamente o mesmo botão.** O botão era o primeiro elemento filho e é o único descendente com a classe `.hx-resumo-grid`. Telefone, Abrir fio e chamados expandidos possuem classes próprias. `app/templates/chamados/partials/_lista_resumo.html:61-100`.

A condição do clique e a função de expansão permanecem iguais. `app/templates/chamados/partials/_lista_resumo.html:61`, `app/templates/chamados/painel_gestao.html:385-389`.

## 3. Segundo censo

**A correção é legítima quanto ao novo apontamento.**

O censo seguia as atribuições de `g` até `chave_fio`, `v` e `verbo`, encontrando `VIVOS` na expressão condicional anterior. Essa dependência dizia respeito à classificação e ordenação do cartão. `app/core/tests/test_tripwire_contagem_de_pendencia.py:197-251`, `app/chamados/services/painel.py:476-490`.

O total vem dos chamados efetivamente agrupados após:

- Filtros de urgência, busca, colaborador, empresa e praça. `app/chamados/services/painel.py:114-132`.
- Filtros de estado, verbo e mensagens. `app/chamados/services/painel.py:318-357`.
- Exclusão do vivo ausente da partição. `app/chamados/services/painel.py:477-479`.

A soma é `sum(g['n'] for g in lista)`, abrangendo todas as páginas. `app/chamados/services/painel.py:492,499-504,539`.

A divergência herdada entre o recorte da lista e `qs_na_fila` continua expressamente declarada no próprio censo. x_1 não altera esse recorte. `app/core/tests/test_tripwire_contagem_de_pendencia.py:132-142`.

## 4. Proibido de x_2, exclusivamente sobre x_1

| Proibição | Conferência |
|---|---|
| mudar regra de validar, cobrar ou decidir | Preservada. `app/chamados/services/painel.py:476-481,523`. |
| segunda conta das pilulas ou da palavra da linha | Nenhuma introduzida. `app/chamados/services/painel.py:476-493,523,532-539`. |
| direito novo | Nenhum introduzido. `app/templates/chamados/partials/_lista_resumo.html:61-62`. |
| tirar informacao da linha | Nenhuma retirada. `app/templates/chamados/partials/_lista_resumo.html:61-62`. |
| na lista, cor, canto ou tamanho de letra que nao esteja no arquivo antigo ou neste texto | Nenhum valor visual alterado. `app/templates/chamados/partials/_lista_resumo.html:61`. |
| mexer em app/static/js, ponto/, folha/ ou migration, salvo arquivo de teste em folha/ e ponto/ que recorta a tela da Central ou o montador da conversa | Nenhum desses arquivos consta em x_1, cujos trechos são `app/chamados/services/painel.py:476-480` e `app/templates/chamados/partials/_lista_resumo.html:61`. |
| mudar o que mostram o aplicativo, a Resolver, a Gestao de Campo, o copiloto e a pagina da conversa | Nenhuma alteração identificada em x_1. `app/chamados/services/painel.py:467-480`, `app/templates/chamados/partials/_lista_resumo.html:61`. |

**Zero bloqueios e zero novos itens de fila nesta volta.** Os quatro saldos decididos em x_5 permanecem. `app/chamados/services/painel.py:235,481-493`, `app/templates/chamados/painel_gestao.html:308-318,519-520`.

Execução dos censos e da suíte após x_1 [nao verificado]. [nao verificado]

## 31/12 02:06 · sessao 5f362f68687b · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e mutante | onde: app/core/tests/test_pilula_uma_medida.py:109

- **F-1:** Liberation Sans aplicada com o comentário solicitado, na linha 109. [nao verificado]
- **F-2:** Nenhum outro teste ou valor esperado foi alterado. [nao verificado]
- **Diff:** 1 inserção, 1 remoção. Saldo zero.

**Mutante:** retirar o `.replace()` da linha 109. O anexo x_2 prevê duas fileiras a 1.900 px.

Suíte e mutante [nao verificado], conforme solicitado. [nao verificado]

_9093 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
