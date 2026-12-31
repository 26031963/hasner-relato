# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 15:10** · publicado em **31/12/2026 15:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 15:10 · sessao 7a83e5d38b33 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO | onde: app/ponto/calculador/intrajornada.py:35

**Cura entregue**

- **I-1:** piso zero implica intervalo devido zero. `app/ponto/calculador/intrajornada.py:35`.
- **I-2:** B01 cobre ambas as escalas com cadastro de 60 minutos, preservando os quatro casos existentes. `app/ponto/tests/test_v3_intrajornada_julgada.py:55-57`.

**Teto conferido — `git diff --numstat HEAD`**

| Arquivo | Entram | Saem |
|---|---:|---:|
| `intrajornada.py:35` | 1 | 1 |
| `test_v3_intrajornada_julgada.py:55-57` | 3 | 3 |

Saldo líquido zero.

**Mutantes propostos para a linha 35**

Trecho vigente: `if trabalho and piso else 0`.

1. Trocar por `if trabalho else 0`. B01 deve falhar nas duas escalas.
2. Trocar por `if trabalho and (piso or not c.vinculo.tipo_escala.intervalo_indenizavel) else 0`. B01 deve falhar na escala não marcada.

Ambos detectáveis pela asserção em `app/ponto/tests/test_v3_intrajornada_julgada.py:57`. Execução dos mutantes e RED [nao verificado], conforme reservado ao Code.

Utilizado o x_1 fornecido no brief. Arquivo local ausente. Suíte não executada, conforme solicitado. Diff sem commit. [nao verificado]

## 31/12 15:10 · sessao e5df3183b007 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: cabe | estimativa 70/70 linhas de produto e 130/130 de teste [nao verificado] | proximo: abrir o RED sobre a peça 2 publicada | onde: app/chamados/services/painel.py:113

A leitura foi feita sobre a cópia indicada. Os dois anexos foram lidos pelo texto fornecido. Seus arquivos e a confirmação independente do HEAD estão [nao verificado].

## A. Censo do recorte

| Leitor | Mudança necessária |
|---|---|
| Entrada da Central | `painel_gestao` recebe `supervisor_id` e repassa ao contexto. `app/chamados/views.py:855` |
| Consulta comum | `montar_qs_filtrado` aplica o recorte pelo posto da ficha do colaborador. `app/chamados/services/painel.py:113` |
| Universo vivo | `qs_vivos` aceita e repassa o novo filtro. `app/chamados/services/painel.py:135` |
| Fila | `qs_na_fila` repassa o filtro ao universo vivo. `app/chamados/services/painel.py:158` |
| Lista por pessoa | `_ctx_resumo` recebe os chamados já recortados e publica `f_supervisor`. `app/chamados/services/painel.py:469,540` |
| Detalhada | `montar_contexto_painel` recorta antes da ordenação e paginação, e publica `f_supervisor`. `app/chamados/services/painel.py:200,361,456` |
| Contadores de estados | Herdam o queryset comum. `app/chamados/services/painel.py:218` |
| Pílulas | A partição recebe o queryset recortado. `app/chamados/services/painel.py:236` |
| Mensagens | A contagem de pessoas não lidas herda a partição recortada. `app/chamados/services/painel.py:237` |
| Equipe, resoluções humanas e automáticas | Herdam o queryset comum, pelas janelas de resolução. `app/chamados/services/painel.py:261,270,293` |
| Equipe, validações | `_valid_base` precisa receber expressamente o mesmo recorte através de `disputa__colaborador`. Hoje tem filtro próprio de empresa e praça. `app/chamados/services/painel.py:278–283` |
| Placar vivo, navegador | `atualizarPlacar` acrescenta `supervisor_id` aos campos lidos de `#filtros-efetivos`. `app/templates/chamados/painel_gestao.html:344,352` |
| Placar vivo, servidor | `placar_json` acrescenta o supervisor à tupla `filtros` e à chamada de contexto. `app/chamados/views.py:969,1015` |
| Marca de mudança, ETag | O supervisor entra na tupla que já alimenta o hash. Convém incluir também os postos efetivos, para distinguir redistribuição de postos no mesmo intervalo de tempo. `app/chamados/services/painel.py:79,91` |
| Gravado, página inteira | Acrescentar `f_supervisor` ao `not any(...)` que autoriza ler o gravado de Equipe. `app/chamados/services/painel.py:246` |
| Gravado, placar | A nova posição em `filtros` faz `_sem_filtro` ficar falso quando houver supervisor escolhido. `app/chamados/views.py:996` |
| Paginação por pessoa | Acrescentar supervisor aos dois `href` e aos dois `hx-get`, com valor codificado para URL. `app/templates/chamados/partials/_lista_resumo.html:12,17` |
| Paginação Detalhada | Mesma alteração. `app/templates/chamados/partials/_paginacao_chamados.html:6,11` |
| Recorte efetivo | Acrescentar `data-supervisor_id` e `supervisor_id` em `data-volta-filtros-pagina`, nos dois modos. `app/templates/chamados/partials/_lista_resumo.html:2,4` e `app/templates/chamados/partials/_lista_chamados.html:2,4` |
| Volta de contexto | Já mistura os parâmetros publicados pela lista. Receberá o novo campo automaticamente. `app/templates/core/_posicao_volta.html:65–66` |
| Memória de Mensagens | `chaveLista` ganha supervisor para trocar a memória de pessoas retidas quando muda o recorte. `app/templates/chamados/painel_gestao.html:298–299` |
| Pessoas retidas | A interseção com os grupos já recortados impede que um ID de outro supervisor volte à lista. `app/chamados/services/painel.py:352,505–508` |
| Contador ao abrir o fio | `recorteMensagens` envia `fio_supervisor_id`. `_resp_modal_full` recebe e passa ao contexto `so_mensagens=True`. `app/templates/chamados/painel_gestao.html:301,555` e `app/chamados/views.py:1050–1053` |
| Cobrar TODOS, navegador | `cobrarMassa` acrescenta `supervisor_id` ao corpo comum da prévia e do envio. `app/templates/chamados/painel_gestao.html:62,67,79` |
| Cobrar TODOS, servidor | `cobrar_massa` acrescenta o sexto valor aos filtros da Central. A prévia assina esse recorte e o envio reaplica a consulta. `app/chamados/views_cobrar.py:163,167,174,235–236` |
| Arquivar em lote | `arquivar_lote` recebe o supervisor no POST e repassa à consulta comum. `app/chamados/views_arquivar.py:135–142` |
| Busca, pedidos da lista | O `hx-include` canônico ganha `#f-supervisor`. `filtrosDaTela` já lê esse atributo da Busca. `app/templates/chamados/painel_gestao.html:151,454–460` |
| Troca Detalhada/Resumo, etiqueta e Limpar | Herdam `filtrosDaTela` ou `pedirLista`. `app/templates/chamados/painel_gestao.html:438,703,709` |

**O gravado do sistema inteiro** nasce em `lavrar_badge_navbar`, que chama o contexto sem filtros e grava `PlacarNavbar.payload_placar`. A peça 3 só restringe seus dois leitores na Central. `app/core/management/commands/lavrar_badge_navbar.py:40–42,93`.

O Raio-X continua com sua conta de aceite por empresa, conforme a exclusão do aval. `app/chamados/services/painel.py:316` e `app/chamados/services/verbos.py:287`.

## B. A conta única

Proposta de `recorte_supervisor(valor)` em `app/colaboradores/services/estrutura.py`, junto de `donos_dos_postos` e `recorte_gestao_campo`. `app/colaboradores/services/estrutura.py:242,441`.

| Valor recebido | Resultado da função |
|---|---|
| Vazio | Sem restrição, zero consultas. |
| ID válido | Conjunto dos postos cujo dono efetivo tem aquele ID. |
| `sem` | Conjunto dos postos ativos com dono, usado como exclusão. |
| ID desconhecido, sem postos ou torto | Conjunto vazio, usado como inclusão. |

A fonte para os conjuntos é `donos_dos_postos`, que já exige posto ativo, vínculo ativo, exclui dono desligado e resolve vínculos concorrentes pelo maior PK. `app/colaboradores/services/estrutura.py:242–257`.

**Custo estimado:** uma consulta para obter o mapa de donos, passando os IDs candidatos como subconsulta, à maneira do leitor móvel existente. Zero consultas para valor ausente ou sintaticamente inválido. `app/colaboradores/services/estrutura.py:248,446–449`.

A partir do conjunto:

- Supervisor escolhido: `Colaborador.objects.filter(posto_id__in=postos)`.
- Sem supervisor: `Colaborador.objects.exclude(posto_id__in=postos_com_dono)`. Inclui posto nulo, posto sem dono e posto inativo, pois nenhum deles aparece entre as chaves do mapa. `app/colaboradores/models.py:324` e `app/colaboradores/services/estrutura.py:242–257`.
- Usar os IDs desses colaboradores como subconsulta para chamados e validações. Materializar o recorte uma vez por requisição, inclusive quando o placar precisa do ETag. `app/chamados/services/painel.py:200,278–283` e `app/chamados/views.py:976`.

**A armadilha da praça:** `if f_praca.isdigit()` ignora o valor torto e deixa a consulta sem esse filtro, tanto nos chamados quanto nas validações. O supervisor precisa distinguir ausência de valor inválido. `app/chamados/services/painel.py:129–130,282–283`.

Preservar o valor inválido na tela, nos pedidos e nas URLs para que uma troca de página ou de pílula continue devolvendo zero pessoas. `app/templates/chamados/partials/_lista_resumo.html:2,12,17`.

## C. As pessoas do campo

`supervisores(postos_e_donos(), com_equipe=False, com_situacao=False)` é a chamada apropriada na abertura da página inteira.

| Leitura | Consultas estimadas |
|---|---:|
| Postos ativos | 1 — `app/core/views_supervisao_campo.py:26–30` |
| Donos dos postos | 1 — `app/core/views_supervisao_campo.py:31` |
| Ligações vivas de Campo e usuário | 1 — `app/core/views_supervisao_campo.py:66` |
| Motivos para receber postos | 1 — `app/colaboradores/services/estrutura.py:458–459` |
| Afastamentos, quando solicitados | 1 — `app/core/views_supervisao_campo.py:76` |
| Férias, quando solicitadas | 1 — `app/core/views_supervisao_campo.py:77` |

Total estimado de **4 consultas sem situação e 6 com situação**, podendo cair em universos vazios. Medição executada [nao verificado].

Dispensar equipe e situação elimina trabalho que o campo não exibe. A função ainda calcula motivos, mesmo com essas opções desligadas. `app/core/views_supervisao_campo.py:44–77`.

A lista deve aproveitar todos os nomes devolvidos por `supervisores`, ordenados por nome. A rota `lista` da gaveta tem permissão própria e exclui destinos com motivo de recusa. `app/core/views_supervisao_campo.py:56–90,111–119`.

**Quem abre a Central recebe os nomes**, inclusive sem direito à Gestão de campo. A função de leitura não recebe usuário nem consulta permissões. A autorização da Central continua em `_is_gestor`. `app/core/views_supervisao_campo.py:56` e `app/chamados/views.py:53,848–852`.

Carregar as opções depois do retorno antecipado HTMX mantém esse custo fora das trocas da lista. `app/chamados/views.py:870–874`.

## D. A tela

- Opção `fu.mostrar_supervisor`, desligada por ausência, na peça de filtro, com uma definição do campo. `app/templates/core/_filtro_campos.html:26,73`.
- Na ordem da peça 2, inserir Supervisor entre Praça e Urgência. Usar `id="f-supervisor"`, `name="supervisor_id"`, `autocomplete="off"` e título pequeno. `app/docs/CORTES.md:4594–4596` e `app/templates/chamados/painel_gestao.html:199`.
- Opções vazia, `sem` e IDs dos colaboradores devolvidos por `supervisores`. Para valor ausente das opções, acrescentar a opção selecionada **Supervisor fora da lista**, com o valor recebido preservado. `app/core/views_supervisao_campo.py:56–90`.
- Pessoa com conta de Campo ativa e zero postos continua aparecendo pelo nome. Escolhê-la devolve lista vazia. `app/core/views_supervisao_campo.py:67–72`.
- A opção desligada deve preservar inclusive os espaços e quebras de linha dos outros usos do componente. `app/docs/CORTES.md:4594`.

**Grade desktop estimada**

| Largura | Gaveta fechada | Gaveta aberta |
|---|---|---|
| 1920 | Cinco campos e ações na mesma linha | Cerca de 1448 px antes das margens, pode quebrar em duas linhas |
| 1366 | Cinco campos, ações podendo quebrar | Cerca de 894 px antes das margens, duas linhas previstas |

O desconto da gaveta é 472 px no painel esquerdo. `app/templates/chamados/painel_gestao.html:272,542,599`. A peça 2 já permite quebra nos espaços menores e mede a altura superior. `app/docs/CORTES.md:4597`. A grade final e suas larguras reais estão [nao verificado], pois a peça 2 ainda está em construção.

## E. Botão Resolver

Em `abrirResolver`, acrescentar `f-supervisor` à lista literal da linha 669. O laço já usa o nome do campo para substituir ou retirar o parâmetro no endereço da Central. `history.replaceState` efetiva a volta na linha 675. `app/templates/chamados/painel_gestao.html:669–675`.

O endereço de destino da Resolver continua sendo montado separadamente, pelas linhas 676–684, sem receber supervisor. `app/templates/chamados/painel_gestao.html:676`.

## F. Testes [nao verificado]

| Arquivo | Afirmação que ganha o supervisor |
|---|---|
| `app/chamados/tests/test_contract_filtros_painel.py:25–27` | Nono ID no canônico, sexto campo no placar. Cobrir a publicação nos dois modos, linha 67. |
| `app/chamados/tests/test_central_rapida.py:72,81` | Novos recortes no gabarito das pílulas e chamada de Mensagens. |
| `app/chamados/tests/test_central_rapida.py:176,185` | Retenção pelo supervisor e `fio_supervisor_id`. |
| `app/chamados/tests/test_central_rapida.py:263` | Acrescentar `f-supervisor` ao conjunto lido por Cobrar TODOS. |
| `app/chamados/tests/test_e5b_cobrar_massa.py:124,140` | Sexto campo `supervisor_id` no corpo esperado, na prévia e confirmação. |
| `app/chamados/tests/test_smoke_central_limpa.py:411,451` | Supervisor no endereço de troca de modo e conjunto permitido do placar. |
| `app/chamados/tests/test_smoke_central_abre_resolver.py:19,62,72–74` | Trocar A por B antes da resposta, verificar B na volta e ausência no destino. |
| `app/core/tests/test_contract_filtro_universal.py:290,350` | Provar ausência do campo nas telas antigas e funcionamento da opção ligada. |
| `app/core/tests/test_modelo_da_casa.py:87` | Prova da Central passa a medir cinco campos na peça. |
| `app/chamados/tests/test_f4_arquivar_lote.py:39` | Lote respeita supervisor e idade, inclusive recorte vazio. |
| `app/chamados/tests/test_selo_cadeia_placar.py:60,90` | ETag de A difere de B e muda quando muda seu conjunto de postos. |
| `app/core/tests/test_selo_placar_lavrado.py:99,135` | Supervisor ligado recomputa e estreita o resultado. |

O `core/filtro.py` não precisa ganhar outro aplicador. O corte da peça 2 adota só a peça visual e mantém a consulta própria da Central. `app/docs/CORTES.md:4594` e `app/core/filtro.py:34–36,68`.

**Teto de consultas a conferir**

- `app/chamados/tests/test_central_rapida.py:101` — 85 na página cheia, 65 no HTMX, além da igualdade entre tamanhos de frota. Previsão de +4 na página sem supervisor e +1 nos leitores com recorte.
- `app/chamados/tests/test_central_rapida.py:186,191` — diferença atual de quatro consultas em Mensagens. Com supervisor, previsão de cinco.
- `app/core/tests/test_selo_performance.py:118,145,153` — tetos de 36 para placar, 54 para Central e 92 para modal.
- `app/chamados/tests/test_selo_cadeia_placar.py:72` — conservar as duas consultas do marcador sem filtro.
- `app/chamados/tests/test_selo_teto_placar.py:46` — teto de 45. Acrescentar medição do caminho filtrado.
- `app/core/tests/test_supervisao_campo.py:428` — precedente para provar consultas constantes por posto e supervisor.

## G. Quatro contraexemplos

1. Pessoa sem posto, outra em posto solto e outra em posto inativo com vínculo antigo. As três entram em `sem`. `app/colaboradores/models.py:324` e `app/colaboradores/services/estrutura.py:248`.
2. Posto com dois vínculos ativos históricos para A e B. Vale o dono devolvido pela autoridade, inclusive seu desempate. `app/colaboradores/services/estrutura.py:245–257`.
3. ID torto ou supervisor com conta ativa e zero postos. Lista, pílulas, Equipe, prévia e lote devolvem zero. O caso da praça malformada evidencia o defeito a evitar. `app/chamados/services/painel.py:129,282`.
4. Escolher A, abrir Mensagens, trocar para B e clicar Resolver antes da resposta. Os retidos de A saem do recorte e a volta guarda B. `app/templates/chamados/painel_gestao.html:298,669` e `app/chamados/services/painel.py:508`.

## H. Teto estimado

São linhas acrescentadas ou substituídas, estimadas antes da construção [nao verificado].

| Produto | Linhas |
|---|---:|
| `app/colaboradores/services/estrutura.py:242` | 11 |
| `app/chamados/services/painel.py:113` | 18 |
| `app/chamados/views.py:855` | 12 |
| `app/chamados/views_cobrar.py:163` | 3 |
| `app/chamados/views_arquivar.py:135` | 1 |
| `app/templates/core/_filtro_campos.html:26` | 11 |
| Peça 2, ajuste do include canônico em Busca | 1 |
| `app/templates/chamados/painel_gestao.html:62` | 5 |
| `app/templates/chamados/partials/_lista_resumo.html:2` | 4 |
| `app/templates/chamados/partials/_lista_chamados.html:2` | 2 |
| `app/templates/chamados/partials/_paginacao_chamados.html:6` | 2 |
| **Total** | **70/70** |

Testes estimados nos arquivos do item F, na ordem em que aparecem, agrupando Central Rápida: 4 + 34 + 18 + 8 + 10 + 6 + 2 + 10 + 13 + 6 = 111. Mais 19 nas provas de navegador e combinações da peça 2. **130/130** [nao verificado]. [nao verificado]

Cabe no limite, sem folga. A estimativa pressupõe que a peça 2 concentre o `hx-include` em uma configuração compartilhada. Se mantiver quatro cópias literais, a conta sobe para pelo menos 73 linhas [nao verificado]. O excesso precisa voltar ao Ronald.

## I. Obras em voo e leis

- Peça 2 toca diretamente `_filtro_campos.html`, `painel_gestao.html`, `views.py`, os contratos de filtros e Central Rápida. O quadro Equipe entra nessa mesma peça. `app/docs/CORTES.md:4594–4601,4739`.
- Vincular, peça 2, reutilizará a grade de uma linha, com Posto. Supervisor precisa permanecer uma opção desligada nessa tela. `app/docs/CORTES.md:4648,4658`.
- Modelo da casa modifica a prova dos campos da Central. A peça 3 deve partir do teste já emendado. `app/docs/CORTES.md:4558,4601`.
- Conversa em um segundo pode coincidir em `modal_fio_colaborador`. Seu diff em construção está [nao verificado]. `app/docs/CORTES.md:4513,4735`.

**Divergências e limites:** a L6 prevê um contrato universal, porém o corte da peça 2 autoriza expressamente os nomes e o aplicador próprios da Central. `app/docs/LEIS-UI.md:68` e `app/docs/CORTES.md:4594`. Nenhuma divergência de lei encontrada. Equipe hoje aplica busca e urgência às resoluções, enquanto as validações aplicam empresa e praça. Acrescentar supervisor preservando essa diferença existente. `app/chamados/services/painel.py:200,261,278–283`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:242, testemunha=app/chamados/services/painel.py:113, RED=app/chamados/tests/test_central_rapida.py:66, quem-mais-le=item A, juízes novos=0, padrão=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 15:09 · sessao c2793834746f · UNIFORMES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registro e dossie | onde: CLAUDE.md:29 [nao verificado]

(1) Verde. `primeira_entrega` já existe no modelo e na migration original. A exclusão do celular está na porta de escrita e foi expressamente emendada. app/colaboradores/models.py:1183, app/colaboradores/services/uniformes.py:34,78.

(2) Verde. Agrupar a apresentação preservando pedidos, contadores e ordem respeita a L1. app/docs/LEIS-UI.md:12, app/colaboradores/services/uniformes.py:248.
Obs. 1 — A paginação atual corta por linha. Existe precedente da tabela `hx-table-modelo` sem paginação automática. Se tocar no JS comum, exige clique do Ronald nas duas cascas. app/static/js/hasner-table.js:304, app/docs/CORTES.md:4557, .claude/skills/front-ui/SKILL.md:15.

(3) Verde. A autoria continua identificada na origem, com alteração de apresentação autorizada. app/colaboradores/services/uniformes.py:220, app/docs/CORTES.md:4538.

(4) Verde. A medida pequena já existe. O feedback de envio continua obrigatório pela L5. app/static/css/hasner-ponto.css:405, app/docs/LEIS-UI.md:56.

(5) Verde. Respeita o filtro universal e o botão PDF da casa. app/docs/LEIS-UI.md:68,95.
Obs. 2 — Conferir a atualização do PDF ao filtrar e limpar, inclusive na troca da faixa por HTMX. app/templates/core/_filtro_universal.html:7, app/colaboradores/tests/test_smoke_uniformes.py:168.

(6) Verde. Segue a mesma porta de Voltar do Vincular e da Central. app/templates/colaboradores/vincular.html:22, app/templates/chamados/painel_gestao.html:11.
Obs. 3 — Preservar a origem durante filtros e ações. app/core/respostas.py:38, app/colaboradores/views_uniformes.py:117.

EMENDA — Verde. Os três cortes foram localizados e as alterações estão delimitadas. Nenhuma contradição interna encontrada. app/docs/CORTES.md:3844,4348,4538.
Obs. 4 — A pílula permanece no quadro Atalhos, conforme o corte posterior. app/docs/CORTES.md:4373.

ENTRADA — Verde. A exceção abaixo de dez colaboradores foi expressamente autorizada por Ronald. CLAUDE.md:270. [nao verificado]
Obs. 5 — Os números de produção foram informados no anexo, sem confirmação independente. [nao verificado]

TETO — Verde. Há limite de linhas e voltas. Os dois testes nominados correspondem às mudanças autorizadas. CLAUDE.md:280, app/colaboradores/tests/test_uniformes_pessoa.py:52,94.
Obs. 6 — Caber nas 70 linhas de produto e 120 de teste ainda precisa ser demonstrado. [nao verificado] [nao verificado]

## 31/12 15:04 · sessao 9b9c34e3fefe · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar conferencia e abrir a volta da fatia 6 | onde: CLAUDE.md:239 [nao verificado]

**(1) O280 — VERDE.** [nao verificado]

- Uma volta adicional, nos tetos 94 e 170, com subida conjunta das três fatias, está expressamente autorizada (anexo x_1_aval.txt:2).
- Refazer a fatia 7 sobre a 6, preservando seu conteúdo, é encaixe técnico permitido (.claude/skills/paradas-e-avais/SKILL.md:40).
- A saída pela opção (b) está autorizada. A fatia 8 recebe o achado como saldo, respeitando a autorização futura de construção (anexo x_1_aval.txt:2; app/docs/CORTES.md:4629).
- O piso zero até quatro horas está confirmado (app/escala/models.py:10-24).

**(2) SDF-CADASTRO — VERDE.** [nao verificado]

- A volta adicional, nos tetos 90 e 170, e a subida atrás do motor estão autorizadas (anexo x_1_aval.txt:3).
- A cura descrita atende à L-031. A saída pela opção (b), pela mesma causa, foi expressamente autorizada (app/docs/LEIS.md:81; anexo x_1_aval.txt:3).

**Observações**

1. Originais dos anexos, registro local do aval da tarde, código candidato, contagem efetiva de linhas e dados de produção [nao verificado].
2. A liberação automática do B3 exige classificação pertinente, opus independente e aprovação da árvore que efetivamente sobe, inclusive se a fatia 5 subir sozinha (.claude/skills/paradas-e-avais/SKILL.md:20-34).
3. Na saída excepcional da SDF, o rearme pelo Ronald continua obrigatório. Se houver migration ou outro caminho guardado, também será exigido o recibo APROVA-DIFF (bin/disjuntor.py:2576-2601,2651-2693). Presença desses caminhos [nao verificado].
4. A prova do dinheiro deve cobrir as competências 10/2026 a 01/2027, campo a campo, no mesmo banco e horário (app/docs/CORTES.md:3913). Resultado futuro [nao verificado].



## 31/12 15:04 · sessao 68b9e22de33e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registro e dossie, aguardar peca 2 no ar | onde: app/docs/CORTES.md:4594

(1) Verde. Componente unico, campo opcional e mudanca de aparencia expressamente autorizada. app/docs/LEIS-UI.md:68,216.

(2) Verde. A funcao existente inclui donos de postos e titulares de contas de Campo ativas, ordenados por nome. app/core/views_supervisao_campo.py:56-89.

(3) Verde. A fonte existente considera postos ativos e exclui donos desligados. app/colaboradores/services/estrutura.py:242-255.

(4) Verde. O recorte unico atende L1 e L2. Censo inicial da copia: [nao verificado]

- Lista, pilulas, Mensagens e Equipe: app/chamados/services/painel.py:113,198,238,244,280,350,454,536.
- Placar, ETag e lavrado: app/chamados/views.py:860,971,973,994,1012.
- Filtros, pedidos e retorno: app/templates/chamados/painel_gestao.html:62,151,328,425,627.
- Paginacao e recorte publicado: app/templates/chamados/partials/_lista_resumo.html:2,12,17; app/templates/chamados/partials/_lista_chamados.html:2; app/templates/chamados/partials/_paginacao_chamados.html:6,11.
- Cobrar TODOS e arquivar: app/chamados/views_cobrar.py:163,174; app/chamados/views_arquivar.py:135.

(5) Verde. Recorte vazio para valor invalido preserva a coerencia exigida pela L1. app/docs/LEIS-UI.md:12.

(6) Verde. Resolver ja separa endereco de volta e destino. app/templates/chamados/painel_gestao.html:625-642.

EMENDA: verde. As excecoes e alteracoes nomeadas sao suficientes. A busca e a praca continuam seguindo para Resolver. app/docs/CORTES.md:3871,4327,4594-4595.

ENTRADA: verde. Excecao de impacto expressa pelo Ronald, com precedente na mesma obra. CLAUDE.md:256-288; app/docs/CORTES.md:4602.

TETO: verde. As 70/130 linhas e duas voltas atendem ao requisito de apetite. CLAUDE.md:281-285. [nao verificado]

RITO: verde, sujeito à classificacao efetiva do diff e aos selos de front. CLAUDE.md:163-178; .claude/skills/front-ui/SKILL.md:15-17.

Nenhuma contradicao interna identificada no aval fornecido. [nao verificado]

Observacao 1. O ETag deve considerar mudanca de dono do posto durante o mesmo intervalo de atualizacao. app/chamados/services/painel.py:64-92.
Observacao 2. Provar tambem arquivamento com supervisor e a passagem da previa assinada ao envio. app/chamados/views_arquivar.py:135-145; app/chamados/views_cobrar.py:164-174.
Observacao 3. Preservar a emenda posterior do quadro Equipe, com seis numeros visiveis. app/docs/CORTES.md:4739-4748.
Observacao 4. Aval novo ainda ausente dos documentos da copia. Contagem de postos, impacto em producao e subida da peca 2 [nao verificado].

## 31/12 14:52 · sessao 7926a06aaec3 · O280 · leitura · origem=Code

RESUMO: carga semanal cadastrada e comparação diária disponíveis, com lacunas na atribuição de HE por período | proximo: rodar a sonda | onde: app/ponto/calculador/cadastro.py:54

- **F8-2:** `pontualidade_dos_julgados` declara indeterminado o desconto do dia misto, inclusive seu bruto. NAO MEDIDO. `app/ponto/calculador/pontualidade.py:125`.
- **F8-5:** `noturno_dos_julgados` exige cotas por período. A lavra agrega as extras por dia, perdendo essa atribuição. NAO MEDIDO. `app/ponto/calculador/noturno.py:110`, `app/ponto/services/dia_pago.py:187`.
- **F7-N:** `_jornada` e `_janela` permitem comparar a extensão noturna após um vão dentro da mesma jornada. `app/ponto/calculador/noturno.py:23`, `:46`.
- **F5-S:** `pontualidade_dos_julgados`, `_dia_encerrado_motivo_puro`, `perto_do_marco` e `DiaPago.horas_saida_antecipada`. Linha gravada ausente deixa a comparação indeterminada. `app/ponto/calculador/pontualidade.py:151`, `app/ponto/turnos.py:2208`, `app/escala/regua_defesa.py:440`, `app/ponto/models.py:340`.
- **F9-6:** carga semanal vigente de `CadastroDia.parametros['carga_semanal_min']`. Compara relógio e hora legal após retirar HE diária decidida. `app/ponto/calculador/cadastro.py:54`, `app/ponto/calculador/noturno.py:142`.
- **F9-7:** atribuição hipotética ao último dia trabalhado versus distribuição cronológica do excedente. As cotas diárias alimentam o cálculo. `app/ponto/calculador/noturno.py:88`, `app/ponto/motor_calculo_v2.py:3624`.
- **F9-8:** `datas_falta_janela` e os dois repousos cadastrados permitem medir alcance e diferença em descansos. A conversão da perda do repouso regular em minutos permanece [nao verificado]. `app/folha/export.py:239`, `app/ponto/calculador/cadastro.py:54`.
- **F9-9:** descanso trabalhado pela escala e trabalho julgado. Reflexo hipotético sobre a HE elegível gravada, condicionado à elegibilidade do DSR. `app/ponto/motor_calculo_v2.py:3094`.
- **F9-10:** crédito integral decidido por `carga_creditos_v3`. Compara os divisores com e sem os dias abonados. `app/ponto/calculador/pontualidade.py:20`, `app/ponto/turnos.py:2946`.
- **F9-11:** cadastro abrangente de remuneração horista ainda em aberto. NAO MEDIDO. `app/docs/FILA.md:52`, `app/folha/tests/test_inventario_folha.py:206`.
- A sonda usa semanas de segunda a domingo inteiramente contidas na união das competências. Em F9, `dias=N` significa semanas. `app/ponto/motor_calculo_v2.py:3050`, `app/ponto/janelas.py:66`.
- A alimentação em memória de `escala_vigente` evita a consulta individual por dia, preservando o juiz original. `app/escala/servico_jornada.py:39`, `app/escala/alimentacao.py:248`.
- Feriado coincidente com descanso de escala pode impedir sua classificação para F9-8/9. `app/escala/models.py:1336`.
- Os anexos foram utilizados conforme fornecidos no texto. Execução da sonda e números efetivos de produção [nao verificado].

```python
import datetime as dt
import json
from collections import defaultdict, Counter
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala import servico_jornada as SJ
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
)
from escala.regua_defesa import perto_do_marco, RAIO_DO_MARCO_MIN
from escala.utils import cadeia_do_dia
from folha.export import datas_falta_janela, minutos_de_falta_por_dia
from ponto.calculador import noturno as N
from ponto.calculador import pontualidade as P
from ponto.calculador.cadastro import cadastro_dos_dias
from ponto.calculador.dia_e_pares import carga_dia_e_pares
from ponto.calculador.intrajornada import intrajornada_dos_julgados
from ponto.calculador.regras import intermitente_do_tipo
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, DiaPago
from ponto.turnos import _q_cobertura, _dia_encerrado_motivo_puro

ANO = 2026
MESES = (11, 12)
EPS = 1e-6
UM = dt.timedelta(days=1)

AGORA = timezone.localtime(timezone.now())
print("INICIO|" + AGORA.isoformat())

PERGUNTAS = (
    "F8-2", "F8-5", "F7-N", "F5-S",
    "F9-6", "F9-7", "F9-8", "F9-9",
    "F9-10", "F9-11",
)

FIXOS = {
    "F8-2": (
        "classificacao normal/folga por bloco e bruto indisponiveis "
        "(pontualidade.py:125)"
    ),
    "F8-5": (
        "cotas HE por periodo indisponiveis; DiaPago agrega o dia "
        "(noturno.py:110; dia_pago.py:187)"
    ),
    "F9-11": (
        "sem cadastro abrangente de regime horista "
        "(app/docs/FILA.md:52)"
    ),
}

R = defaultdict(lambda: {
    "pessoas": set(),
    "casos": set(),
    "exemplos": [],
    "minutos": Counter(),
})
avaliados = Counter()
indeterminados = Counter()
sem_delta = Counter()
sem_split = Counter()


def soma(k, cid, dia, **numeros):
    r = R[k]
    chave = (cid, dia)
    if chave in r["casos"]:
        return
    r["pessoas"].add(cid)
    r["casos"].add(chave)
    r["minutos"].update(numeros)
    if len(r["exemplos"]) < 5:
        r["exemplos"].append((cid, dia.isoformat()))


def datas(ini, fim):
    return [ini + n * UM for n in range((fim - ini).days + 1)]


def semanas(ini, fim, competencia):
    seg = ini + dt.timedelta(days=(-ini.weekday()) % 7)
    while seg + 6 * UM <= fim:
        ds = datas(seg, seg + 6 * UM)
        if ds[-1] < AGORA.date() and all(d in competencia for d in ds):
            yield ds
        seg += 7 * UM


def grupos_do_dia(r, d, rs):
    grupos = defaultdict(list)
    for q in rs:
        identidade = (r.jornadas_por_bloco or {}).get((d, q.envelope[0]))
        grupos[identidade].append(q)
    return grupos


def retornos(d, c, p):
    internos = {
        m for tp, m in cadeia_do_dia(d, c.marcos, c.pausas)[1:-1]
        if tp == "E"
    }
    if p and p.tolerada:
        return {
            m + dt.timedelta(minutes=delta): m
            for m, delta in p.variacoes if m in internos
        }
    return {}


def cortes_de_vao(qs, pares):
    # Somente saidas e novas entradas dos pares efetivamente julgados.
    fechados = N._unir(
        (timezone.localtime(a), timezone.localtime(z))
        for a, z in pares
        if any(
            q.envelope[0] is not None
            and q.envelope[1] is not None
            and q.envelope[0] <= a < z <= q.envelope[1]
            for q in qs
        )
    )
    if len(fechados) < 2:
        return ()

    inicio, fim = fechados[0][0], fechados[-1][1]
    cortes = []
    for dia in datas(inicio.date(), fim.date() + UM):
        zero = timezone.make_aware(dt.datetime.combine(dia, dt.time.min))
        noite = zero - dt.timedelta(hours=2)
        cinco = zero + dt.timedelta(hours=5)
        sete = zero + dt.timedelta(hours=7)

        for (_, sai), (entra, _) in zip(fechados, fechados[1:]):
            if noite < sai < cinco and sai < entra < sete and cinco < fim:
                a = max(cinco, entra)
                if a < fim:
                    cortes.append((a, fim))

    return N._unir(cortes)


def medir_vao(cid, d, r, c, p, n, rs, pares):
    k = "F7-N"
    if not c or not c.cct:
        indeterminados[k] += 1
        return
    if not c.cct.prorrogacao_pos5h:
        avaliados[k] += 1
        return

    grupos = grupos_do_dia(r, d, rs)
    cortes = {
        identidade: cortes_de_vao(qs, pares)
        for identidade, qs in grupos.items()
    }
    if not any(cortes.values()):
        avaliados[k] += 1
        return

    if None in grupos or n is None or n.noturno_relogio_min is None:
        indeterminados[k] += 1
        return

    retorno = retornos(d, c, p)
    trabalhos = []
    janelas_com = []
    janelas_sem = []

    for identidade, qs in grupos.items():
        trabalho, _, janela = N._jornada(qs, c, retorno)
        trabalhos.extend(trabalho)
        janelas_com.extend(janela)
        janelas_sem.extend(N._fora(janela, cortes[identidade]))

    trabalho = N._unir(trabalhos)
    com = N._medida(N._dentro(trabalho, N._unir(janelas_com)))
    sem = N._medida(N._dentro(trabalho, N._unir(janelas_sem)))

    if abs(com - n.noturno_relogio_min) > EPS:
        indeterminados[k] += 1
        return

    avaliados[k] += 1
    fator = 1 if c.cct.hora_reduzida_afastada else 8 / 7
    soma(k, cid, d,
         com_relogio=com, sem_relogio=sem,
         delta_relogio=com - sem,
         com_legais=com * fator, sem_legais=sem * fator,
         delta_legais=(com - sem) * fator)


def linha_com_rubricas(x):
    if x is None:
        return False
    # Retrato criado sem lavratura tem rubricas preenchidas com zero.
    return (x.detalhe or {}).get("o_que") != (
        "retrato da competencia exportada: dia da grade sem linha de lavratura"
    )


def medir_saida(cid, d, c, p, pares, blocos, abertos, celulas, gravado):
    k = "F5-S"
    if not c or not c.vinculo or c.trabalha is None:
        indeterminados[k] += 1
        return

    cadeia = cadeia_do_dia(d, c.marcos, c.pausas)
    if not c.trabalha or len(cadeia) < 4 or not pares or d in abertos:
        avaliados[k] += 1
        return

    ultimo = timezone.localtime(max(z for _, z in pares))
    hf = cadeia[-1][1]

    ida = any(
        tp == "S"
        and perto_do_marco(marco, ultimo)
        and abs((ultimo - marco).total_seconds()) <= RAIO_DO_MARCO_MIN * 60
        for tp, marco in cadeia[1:-1]
    )

    if not ida or perto_do_marco(hf, ultimo):
        avaliados[k] += 1
        return

    if _dia_encerrado_motivo_puro(
        blocos, c.vinculo, d, AGORA, celulas=celulas
    ) is not None:
        avaliados[k] += 1
        return

    avaliados[k] += 1
    if p is None or p.antecipada is None:
        sem_delta[k] += 1
        soma(k, cid, d)
        return

    if not linha_com_rubricas(gravado):
        sem_delta[k] += 1
        soma(k, cid, d, novo_sem_par_gravado=p.antecipada)
        return

    antigo = 60 * float(gravado.horas_saida_antecipada)
    soma(k, cid, d,
         novo=p.antecipada,
         gravado=antigo,
         delta=p.antecipada - antigo)


def trabalho_do_dia(d, noturno):
    n = noturno.get(d)
    # A resposta N cobre os dias com pares, abertos ou pendencias.
    if n is None:
        return 0.0
    return n.trabalho_min


def saldo_do_dia(d, c, noturno):
    n = noturno.get(d)
    if n is None:
        return (0.0, 0.0, 0.0, 0.0)

    campos = (
        n.trabalho_min,
        n.noturno_relogio_min,
        n.noturno_legais_min,
        n.he50_min,
        n.he100_min,
        n.he50_noturna_min,
        n.he100_noturna_min,
    )
    if any(x is None for x in campos):
        return None

    he = n.he50_min + n.he100_min
    he_not = n.he50_noturna_min + n.he100_noturna_min
    rel = n.trabalho_min - he
    not_rel = n.noturno_relogio_min - he_not

    if min(rel, not_rel) < -EPS or not_rel > rel + EPS:
        return None

    rel = max(0.0, rel)
    not_rel = max(0.0, not_rel)
    fator = 1 if c.cct.hora_reduzida_afastada else 8 / 7

    return (
        rel,
        rel + not_rel * (fator - 1),
        not_rel,
        not_rel * fator,
    )


def plano_do_dia(d, r, c, p, intra, n, rs, creditado):
    grupos = grupos_do_dia(r, d, rs)
    if not grupos or None in grupos:
        return None

    retorno = retornos(d, c, p)
    partes = [N._jornada(qs, c, retorno) for qs in grupos.values()]
    trabalho, base, janela = (
        N._unir(t for ps in componente for t in ps)
        for componente in zip(*partes)
    )
    cotas = []

    if n.he50_min + n.he100_min > EPS:
        if len(grupos) != 1:
            return None
        cotas, _ = N._cotas(
            rs, c, p, intra, base,
            creditado or bool(p and (p.credito or any(p.cobertura or ())))
        )
        if cotas is None:
            return None

    he = N._he(base, janela, cotas)
    esperado = (
        n.he50_min, n.he100_min,
        n.he50_noturna_min, n.he100_noturna_min,
    )
    if he is None or any(abs(a - b) > EPS for a, b in zip(he, esperado)):
        return None

    fator = 1 if c.cct.hora_reduzida_afastada else 8 / 7
    return trabalho, base, janela, cotas, fator


def saldo_prefixo(plano, ate):
    trabalho, base, janela, cotas, fator = plano
    prefixo = ((trabalho[0][0], ate),)
    j_not = N._dentro(janela, prefixo)

    he = N._he(base, prefixo, cotas)
    he_not = N._he(base, j_not, cotas)

    rel = (
        N._medida(N._dentro(trabalho, prefixo))
        - he[2] - he[3]
    )
    not_rel = (
        N._medida(N._dentro(trabalho, j_not))
        - he_not[2] - he_not[3]
    )

    return rel, rel + not_rel * (fator - 1), not_rel, not_rel * fator


def prefixo_ate_carga(plano, alvo, unidade):
    trabalho = plano[0]
    lo, hi = trabalho[0][0], trabalho[-1][1]

    # Encontra a fronteira dentro do trecho efetivamente trabalhado.
    for _ in range(42):
        meio = lo + (hi - lo) / 2
        if meio == lo or meio == hi:
            break
        if saldo_prefixo(plano, meio)[unidade] < alvo:
            lo = meio
        else:
            hi = meio

    return saldo_prefixo(plano, hi)


def extras_gravadas(cid, ds, competencia, trabalho, gravadas, ajustes):
    if any((cid, competencia[d]) not in ajustes for d in ds):
        return None

    bruto = elegivel = 0.0
    for d in ds:
        x = gravadas.get((cid, competencia[d], d))
        if x is None:
            if trabalho[d] != 0:
                return None
            continue
        if not linha_com_rubricas(x):
            return None

        total = 60 * (x.horas_extras_50 + x.horas_extras_100)
        feriado = 60 * x.horas_extras_100_feriado
        if total < -EPS or feriado < -EPS or feriado > total + EPS:
            return None

        bruto += total
        elegivel += total - feriado

    return bruto, elegivel


def atribuicao(ds, saldos, carga, unidade, ultimo, obter_plano):
    acumulado = movidos = excedente_noturno = 0.0
    total = 0.0
    split_decidido = True

    for d in ds:
        saldo = saldos[d][unidade]
        antes = max(0.0, acumulado - carga)
        depois = max(0.0, acumulado + saldo - carga)
        parcela = depois - antes
        acumulado += saldo

        if parcela <= EPS:
            continue

        total += parcela
        if d != ultimo:
            movidos += parcela

        noturno = saldos[d][unidade + 2]
        if parcela >= saldo - EPS:
            excedente_noturno += noturno
        elif noturno > EPS:
            plano = obter_plano(d)
            if plano is None or not plano[0]:
                split_decidido = False
                continue

            fim = saldo_prefixo(plano, plano[0][-1][1])
            if abs(fim[unidade] - saldo) > EPS:
                split_decidido = False
                continue

            prefixo = prefixo_ate_carga(plano, saldo - parcela, unidade)
            excedente_noturno += max(0.0, noturno - prefixo[unidade + 2])

    return total, movidos, (
        excedente_noturno if split_decidido else None
    )


for e in Empresa.objects.filter(ativa=True).order_by("pk"):
    janelas = {mes: janela_fechamento(mes, ANO, e) for mes in MESES}
    ini = min(a for a, _ in janelas.values())
    fim = max(z for _, z in janelas.values())

    competencia = {
        d: mes
        for mes, (a, z) in janelas.items()
        for d in datas(a, z)
    }

    pessoas = list(
        Colaborador.objects.filter(empresa=e)
        .select_related("empresa")
        .order_by("pk")
    )
    ids = [c.pk for c in pessoas]
    ids_set = set(ids)
    if not ids:
        continue

    cad = cadastro_dos_dias(pessoas, ini, fim)
    classes = defaultdict(dict)
    cad_por_colab = defaultdict(dict)

    for (cid, d), c in cad.items():
        classes[cid][d] = (c.trabalha, d in c.feriados, None)
        cad_por_colab[cid][d] = c

    creditos = P.carga_creditos_v3(ids, ini, fim)

    # Alimentacao em lote do mesmo escala_vigente usado pelo juiz.
    celulas = celulas_do_periodo(ids, ini, fim)
    vinculos = escalas_do_periodo_por_colab(
        ids, ini, fim,
        mais=[
            cel.escala_geradora_id
            for cel in celulas.values()
            if cel.escala_geradora_id is not None
        ],
    )
    indice = {
        ec.pk: ec
        for vs in vinculos.values()
        for ec in vs
    }

    original = SJ.escala_vigente

    def vigente_alimentada(
        colaborador, data, celulas=None, *, escalas_por_id=None
    ):
        cid = getattr(colaborador, "pk", colaborador)
        if (
            celulas is None and escalas_por_id is None
            and cid in ids_set and ini <= data <= fim
        ):
            return original(
                colaborador, data,
                celulas=celulas_lote,
                escalas_por_id=indice,
            )
        return original(
            colaborador, data,
            celulas=celulas,
            escalas_por_id=escalas_por_id,
        )

    celulas_lote = celulas
    with patch.object(SJ, "escala_vigente", vigente_alimentada):
        lote = carga_dia_e_pares(
            ids, ini, fim, empresa=e, classificacao=classes
        )

    gravadas = {}
    ajustes = set()

    for x in DiaPago.objects.filter(
        colaborador_id__in=ids,
        ano=ANO,
        mes__in=MESES,
        versao="motor",
    ):
        if x.tipo == DiaPago.TIPO_DIA:
            gravadas[x.colaborador_id, x.mes, x.data] = x
        elif x.tipo == DiaPago.TIPO_AJUSTE:
            ajustes.add((x.colaborador_id, x.mes))

    faltas_registros = defaultdict(list)
    for a in Ausencia.objects.filter(
        colaborador_id__in=ids,
        tipo__in=descontam_vigentes(),
        status="aprovada",
    ).filter(_q_cobertura(ini, fim)).select_related("colaborador__empresa"):
        faltas_registros[a.colaborador_id].append(a)

    semanas_empresa = list(semanas(ini, fim, competencia))

    for pessoa in pessoas:
        cid = pessoa.pk
        r = lote[cid]
        cs = cad_por_colab[cid]
        inteiras, parciais, soltos = creditos[cid]

        pt = P.pontualidade_dos_julgados(
            r, cs,
            ausencias_inteiras_por_dia=inteiras,
            parciais=parciais,
            creditos_por_dia=soltos,
        )

        intra = intrajornada_dos_julgados(
            r, cs, jornadas_por_bloco=r.jornadas_por_bloco
        )

        creditados = (
            set(inteiras) | set(soltos)
            | {a.data - n * UM for a in parciais for n in (0, 1)}
        )

        noturno = N.noturno_dos_julgados(
            r, cs, pontualidade=pt, intrajornada=intra,
            dias_com_credito=creditados,
        )

        opcoes_falta = dict(
            empresa=e,
            dias_inteiros=inteiras,
            periodo_dias_inteiros=(ini, fim),
            registros=faltas_registros[cid],
        )

        faltas = set(datas_falta_janela(pessoa, ini, fim, **opcoes_falta))
        faltas_min = minutos_de_falta_por_dia(
            pessoa, ini, fim, **opcoes_falta
        )

        rs_dia = defaultdict(list)
        pares_dia = defaultdict(list)
        blocos_dia = defaultdict(list)

        for q in r.pausa_janela:
            rs_dia[q.dia].append(q)

        for a, z, d in r.pares:
            if z is not None:
                pares_dia[d].append((a, z))

        for b in r.blocos:
            blocos_dia[b.data_turno].append(b)

        abertos = {d for _, _, d in r.abertos}

        for d, pares in pares_dia.items():
            if d not in competencia:
                continue

            c = cs.get(d)
            p = pt.get(d)
            n = noturno.get(d)
            rs = tuple(dict.fromkeys(rs_dia[d]))

            medir_vao(cid, d, r, c, p, n, rs, pares)

            medir_saida(
                cid, d, c, p, pares, blocos_dia[d],
                abertos, celulas,
                gravadas.get((cid, competencia[d], d))
            )

        for ds in semanas_empresa:
            seg, dom = ds[0], ds[-1]

            if pessoa.data_admissao and pessoa.data_admissao > seg:
                continue
            if pessoa.data_demissao and pessoa.data_demissao < dom:
                continue

[truncado em 20000 de 29071 caracteres]

## 31/12 14:47 · sessao 4792014757d0 · - · - · origem=Ronald (tmux)

É possível manter o juiz original com `celulas` e `escalas_por_id` alimentados. Ambas as consultas por dia são evitadas, inclusive no dia sem célula. A vigência continua julgada pela função real. `app/escala/servico_jornada.py:39`, `app/escala/alimentacao.py:248`.

O cache das assinaturas continua operando por pessoa e competência. O caminho `so_escala=True` retorna antes do motor e nenhuma escrita foi identificada no caminho examinado. `app/escala/services/escala_certa.py:19`, `app/ponto/services/esmeril_espelho.py:94`, `app/ponto/turnos.py:1993`, `app/ponto/turnos.py:3290`.

## 31/12 14:46 · sessao 26d967509ba3 · - · - · origem=Ronald (tmux)

Mantenha a exclusão explícita de feriados. A célula congelada tem precedência sobre o parâmetro `feriados`. A exclusão pode deixar de contar semanas em que feriado e descanso coincidem. `app/escala/models.py:1336-1362,1640-1643`.

## 31/12 14:45 · sessao 26d967509ba3 · - · - · origem=Ronald (tmux)

Confirmado. O reflexo atual exclui a HE de feriado do numerador, mas conta os dias presentes em `resultado.periodos` no divisor. Quando `dsr_ok` é falso, não acumula reflexo naquela semana. `app/ponto/motor_calculo_v2.py:3058-3121`.

`c.parametros['repousos_semana']` vem da carga semanal geral. Exigir valor 2 consistente nos sete dias. `app/ponto/calculador/cadastro.py:54`, `app/core/regua_cct.py:346`.

## 31/12 14:45 · sessao 39c4c2dd0566 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: executar RED-CERTO, mutante e suíte | onde: app/chamados/tests/test_smoke_central_limpa.py:295

**1. Cobertura dos cartões**

- 25 → 25; 26 → 25+1; 51 → 25+25+1. Fatias consecutivas, sem omissão nem repetição. `_lista_resumo.html:111-115`
- O agrupamento e a retenção preservam a unicidade por colaborador. `services/painel.py:475-509`
- As respostas são reunidas e associadas pelo ID do colaborador, independentemente da ordem de chegada. `views.py:893-895`, `_lista_resumo.html:120-124`

**2. Falhas.** HTTP recusado, rejeição de rede ou JSON inválido acionam o aviso. Os sinais começam ocultos e só são atualizados após todas as respostas válidas. `_lista_resumo.html:73,108,120-126`

**3. Troca de lista.** A referência ao elemento original e `isConnected` impedem respostas antigas de alterar a lista nova. `_lista_resumo.html:111,119,124-125`, `painel_gestao.html:460`
- O HTMX restaura apenas `class`, `style`, `width` e `height`. `htmx-1.9.10.min.js:1`
- Tanto sucesso quanto falha concluída encerram `aria-busy`. `_lista_resumo.html:125-126`. Comportamento efetivo no leitor de tela [nao verificado].

**4. Teste RED/GREEN.** [nao verificado]

- Linha 292 aguarda a substituição da lista; 294 exige exatamente 26 cartões.
- Linha 295 aguarda conclusão ou aviso visível.
- Sem cura, a view devolve 400; o aviso libera a espera e a linha 296 falha. `views.py:891-892`
- Com cura, ambas as respostas válidas encerram `aria-busy` e a linha 296 passa. A navegação seguinte só começa na linha 297.
- A espera consulta a cada 10 ms, aguarda 30 ms após encontrar o elemento e falha ao atingir o prazo. `test_smoke_resolver_portas.py:51-62`. Determinismo em execução [nao verificado].

**5. Teto.** Recontagem do anexo integral x_1, incluindo x_2: **95/95 produto** (15+13+52+15) e **180/180 teste** (35+141+4). Conferência independente por Git [nao verificado]. [nao verificado]

**Fila desta volta**

1. Requisição indefinidamente pendente pode manter `aria-busy=true` e atrasar o aviso. `_lista_resumo.html:117-126`. Ocorrência real [nao verificado].
2. Smoke verifica ausência de falha, mas não exige todos os IDs pedidos nem os sinais corretos. `test_smoke_central_limpa.py:294-296`.
3. Precisão numérica dos IDs acima de 2⁵³, condição preexistente. `views.py:891`, `_lista_resumo.html:124`. IDs reais nessa faixa [nao verificado].

Nenhum bloqueio demonstrado pelo `CLAUDE.md:166-171`. Anexos x_2, x_3 e x_5 indisponíveis no disco; utilizados os fornecidos no texto. Nenhuma gravação ou suíte executada. [nao verificado]

## 31/12 14:44 · sessao caec4b4502b8 · - · - · origem=Ronald (tmux)

- F5-S pode ser medido por `pontualidade_dos_julgados` e leitura em lote de `DiaPago`, com `horas_saida_antecipada * 60`. O encerramento pode ser verificado por `_dia_encerrado_motivo_puro`, alimentado por `celulas_do_periodo` e pelos blocos já julgados. `app/ponto/turnos.py:2208`, `app/ponto/services/dia_pago.py:196`, `app/escala/alimentacao.py:54`.
- F8-2 não tem bruto decidido quando falta atribuição normal/folga por bloco. `app/ponto/calculador/pontualidade.py:125`, `app/ponto/tests/test_o280_bateria_da_lei.py:6939`.
- F8-5 não tem cotas gravadas por período. `DiaPago` agrega as extras por dia, e o calculador exige cotas por período. `app/ponto/services/dia_pago.py:187`, `app/ponto/calculador/noturno.py:110`.
- F9-6 e F9-7 devem preferir cotas diárias decididas pelo calculador. O modo antigo `semanal_44` grava a HE semanal no último dia, portanto a rubrica gravada pode misturar excedente semanal. `app/ponto/motor_calculo_v2.py:3583`, `app/ponto/motor_calculo_v2.py:3624`.

## 31/12 14:43 · sessao 26d967509ba3 · - · - · origem=Ronald (tmux)

- **F9-6/7** têm carga semanal real em `CadastroDia.parametros`: `carga_semanal_min`, `repousos_semana`, `carga_fonte`. Exigir sete dias decididos e carga vigente consistente. A comparação das alternativas é aritmética sobre minutos reais, pois a implementação semanal existente atribui o excedente de 44h ao último período trabalhado. `app/ponto/calculador/cadastro.py:42-54`, `app/core/regua_cct.py:316-350`, `app/ponto/motor_calculo_v2.py:3624-3655`.
- **F9-8/9** usam a escala julgada, o cadastro de repousos e `datas_falta_janela` com `registros`, `empresa`, `dias_inteiros` e `periodo_dias_inteiros` previamente carregados. Assim, a consulta de ausências não se repete por dia. `app/folha/export.py:149-171`, `app/folha/export.py:239-241`, `app/escala/models.py:1336-1362`.
- **F9-10** usa `inteiras` de `carga_creditos_v3`, que contém somente ausências aprovadas que abonam o dia integralmente. O reflexo atual divide HE elegível pelos dias trabalhados e multiplica pelos repousos. `app/ponto/turnos.py:2946-2957`, `app/ponto/motor_calculo_v2.py:3094-3118`.
- **F9-11** deve sair `NAO MEDIDO`. A data de admissão existe e a identificação cadastral abrangente de horistas permanece em aberto. `app/colaboradores/models.py:326`, `app/docs/FILA.md:52`, `app/folha/tests/test_inventario_folha.py:206-216`.

Dados efetivos das competências e execução da sonda [nao verificado]. Nenhum arquivo alterado.

## 31/12 14:43 · sessao 4792014757d0 · - · - · origem=Ronald (tmux)

- **F8-2 — NAO MEDIDO.** O julgador declara expressamente que um dia misto carece de classificação por bloco. O teste confirma que atraso e antecipada ficam indefinidos mesmo quando o trabalho real é conhecido. `app/ponto/calculador/pontualidade.py:125`, `app/ponto/tests/test_o280_bateria_da_lei.py:6936`. A lavra traz minutos pós-janela de trabalho e folga como agregados, insuficientes para reconstruir o desconto bruto ou ambos os tetos. `app/ponto/services/dia_pago.py:184`, `app/ponto/services/dia_pago.py:238`, `app/ponto/motor_calculo_v2.py:1400`.

- **F8-5 — NAO MEDIDO.** `noturno_dos_julgados` aceita cotas por período fornecidas externamente, mas a lavra diária acumula os percentuais sem conservar os períodos. `he_noturna` reparte proporcionalmente. A disputa pela mesma meia hora não pode ser demonstrada com esses agregados. `app/ponto/calculador/noturno.py:110`, `app/ponto/calculador/noturno.py:147`, `app/ponto/services/dia_pago.py:191`, `app/ponto/motor_calculo_v2.py:479`.

- A carga canônica contém uma consulta interna por dia de folga trabalhada, embora a assinatura de escala seja compartilhada por competência. `app/escala/services/escala_certa.py:19`, `app/escala/servico_jornada.py:15`, `app/ponto/services/esmeril_espelho.py:129`.

## 31/12 14:43 · sessao 6e17ea0d2929 · SDF-CADASTRO · leitura · origem=Code

RESUMO: B1 confirmado, cura de uma linha | proximo: pedir | onde: app/ponto/management/commands/gerar_celulas.py:132

**1. B1 é verdadeiro.**

- O intermitente devolve `False` mesmo quando a pessoa trabalha. A geração grava a célula sem `sdf`. `app/escala/models.py:1079-1082,1655` e `app/ponto/portas/celula.py:1691-1697`.
- O leitor toma a ausência da chave como `False`. O motor novo recebe esse valor. `app/escala/models.py:1520-1522` e `app/ponto/calculador/cadastro.py:88-89`.
- Com jornada julgada de 12 horas, pausa de 20 minutos e CCT aplicável, pode indenizar 40 em vez de zero. `app/ponto/calculador/intrajornada.py:36-46,71-82` e `app/docs/LEIS.md:81`.
- A sonda ainda encontra dúvida de classificação. `app/ponto/management/commands/diff_calculador.py:84` e `app/ponto/calculador/pausa_janela.py:62`.
- Três pessoas estão nas escalas intermitentes candidatas 466, 470 e 608. Marca efetiva e minutos afetados [nao verificado]. Anexo `x_3_medida.txt:9-17`.

**2. Cura na origem**

Em `app/ponto/management/commands/gerar_celulas.py:132-133`:

```python
    if getattr(te, 'intervalo_pago_na_parcela_sdf', False):
        dna['sdf'] = True
```

- Uma linha substituída, zero aumento líquido.
- Toda célula da escala marcada recebe a chave, inclusive folga e intermitente. A solução exclusiva para intermitente deixaria a folga descoberta. `app/docs/LEIS.md:81`.
- Consultar o cadastro vivo diante da chave ausente violaria o congelamento do dia. `app/docs/LEIS.md:71` e `app/escala/models.py:1520-1522`.
- Escalas desmarcadas conservam o DNA integral, inclusive a versão 2. Células antigas de escalas já marcadas podem apresentar divergência na comparação. Sua quantidade [nao verificado]. `app/ponto/management/commands/gerar_celulas.py:16,132` e `app/ponto/management/commands/tripwire_celulas.py:30`.

**3. Prova sem aumentar o teste** [nao verificado]

Em `app/escala/tests/test_sdf_cadastro.py`, substituir a linha 55 por `def test_dna_em_todo_dia_marcado(self):` e a linha 66 por:

```python
        self.assertEqual(montar_dna(ec, date(2026, 12, 13), False), dict(anterior, marcos=None, lampadas=None, sdf=True))
```

Em `app/ponto/tests/test_v3_intrajornada_julgada.py`:

- Linhas 52–55. Parametrizar os seis casos existentes para 12x36 em trabalho, 12x36 em folga e intermitente.
- Linhas 60–61. Salvar o tipo correspondente ao ciclo e atualizar o vínculo, mantendo os nomes usados para provar que texto não identifica SDF.
- Linha 63. `gravar_celula(ec, dia, trabalha=ec.eh_dia_trabalho_calculado(dia))`
- Linhas 69–70. Incluir `cad.trabalha` na comparação, exigindo `False` na folga e no intermitente.
- Preservar os resultados de indenização, a prova CLT e a precedência do cadastro por jornada das linhas 56–58,71–74.

Cabe por substituição, sem aumentar o número de linhas. Execução dos testes e contagem Git [nao verificado]. [nao verificado]

**4. Frase correta do commit** [nao verificado]

> Salvar pelo assistente propaga a marca às células geradas desde a competência anterior, respeitada a vigência do vínculo, e às futuras existentes. Preserva células editadas e períodos já lavrados.

`app/escala/services/cadastro_tipo.py:457-475` e `app/ponto/portas/celula.py:358-382`.

**5. DECIDIDO PELA LEI ENTRADA-DE-OBRA (5) — pedir mais uma volta.**

O PRINCIPIO e a LEI-AKITA 6 obrigam a tratar B1 como bloqueio, mas preservam o escopo literal do aval. `CLAUDE.md:24-25,162-176,277-281`.

A reprovação final exige nova volta de cura e verificação. As duas autorizadas estão gastas, conforme o enunciado. `.claude/skills/cura-e-selos/SKILL.md:44-51`.

Pedir uma terceira volta, mantendo os tetos de 90 e 170. O aval das 12:35 não inclui SDF-CADASTRO (`x_2_aval_1235.txt:2-8`, anexo fornecido).

PERGUNTAS DE LEI: 0

## 31/12 14:42 · sessao b6cacaad79df · O280 · leitura · origem=Code

RESUMO: B1 confirmado | proximo: pedir | onde: app/ponto/calculador/intrajornada.py:35

**1. B1 é verdadeiro.**

- Marcada, 08:00–11:00: trabalho/devido/gozado/suprimido/indenizado/devolução = **180/60/0/60/60/60**, causa vazia. `intrajornada.py:25-44,83-84`.
- Não marcada, sem ata: **180/60/0/60/None/None**, causa “pré-assinalação sem confirmação”. `intrajornada.py:43-44`.
- Pela regra, ambas devem resultar em **180/0/0/0/0/0**. Até quatro horas, o piso é zero. `app/escala/models.py:10-24`, anexo `x_3_aval_intervalo.txt:2`.
- Nenhuma exceção para dia efetivamente curto foi encontrada na regra específica. A fatia 3 já respeita esse limite. `pausa_janela.py:130-136`.
- Os dois casos reais constam do anexo `x_1_laudo.md:8`. Execução do motor novo sobre eles [nao verificado].

**2. Cura mínima na origem**

Substituir `app/ponto/calculador/intrajornada.py:35` por:

```python
    devido = max(piso, c.regua.intra_cadastrada_min) if trabalho and piso else 0
```

Uma linha substituída, zero linhas líquidas acrescentadas. Pelos números fornecidos, permanece em 92/94.

A porta direta é `diff_calculador.py:93-96`. O noturno consome a devolução em `noturno.py:68-74` e ainda possui uma verificação própria de pausa sem julgamento em `noturno.py:126-127`.

**3. Prova sem aumentar o teste** [nao verificado]

Substituir as três linhas 55–57 de `test_v3_intrajornada_julgada.py` por:

```python
            for c in (cadastro(previsto, declarado, 0, marcada=True),) + ((cadastro(marcada=True), cadastro()) if nome == 'B01' else ()):
                with self.subTest(caso=nome, cadastro=c):
                    self.assertEqual(numeros(self.conta(bloco('08:00', fim, devida=c.regua.intra_cadastrada_min), c)), esperado)
```

Três por três. Preserva todos os casos existentes e acrescenta ao B01 as duas marcas com cadastro de 60, exatamente no limite de quatro horas. `test_v3_intrajornada_julgada.py:19-35,47-59`. Permanece em 170/170. Execução [nao verificado].

**4. F1**

- Com identidade comum e cadastro de 60: **630/60/0/60/60/60**, sem causa. `intrajornada.py:25-35,59,83-84`, `diff_calculador.py:93`.
- Sem identidade: 630 trabalhados, demais valores em branco, com causa de identidade indisponível. `intrajornada.py:17-24,59`.
- Pela regra: **630/60/30/30/30/30**. `test_o280_bateria_da_lei.py:3963-3969`.
- F1 exige reconhecer o descanso entre blocos. A cura de B1 preserva o piso de 60 nessa jornada. Destino: fatia 8, conforme anexo `x_2_aval_1235.txt:6`.

**5. Mesma classe?**

Não. O anterior exigia reconhecer a falta de prova do ajuste individual. B1 tem dados suficientes e produz um valor contrário à regra já decidida. `intrajornada.py:29-35`, anexo `x_3_aval_intervalo.txt:2`.

**6. Decisão — (ii) pedir mais uma volta.**

DECIDIDO PELA LEI PRINCIPIO e LEI-AKITA 9.

A cura cabe no teto de linhas. Porém, a volta adicional informada já foi utilizada. A reprovação final exige nova volta de cura, conforme `.claude/skills/cura-e-selos/SKILL.md:44-51`.

O PRINCIPIO manda sobre a ENTRADA-DE-OBRA e mantém B1 como bloqueio (`CLAUDE.md:162-171,277-281`). Também preserva expressamente o escopo literal do aval (`CLAUDE.md:175-176,31-32`). A LEI-AKITA 6 determina a cura, cuja nova volta precisa de autorização.

Os quatro anexos foram lidos pelo texto fornecido. Seus arquivos locais não existem na cópia acessível [nao verificado quanto aos originais].

PERGUNTAS DE LEI: 0

## 31/12 14:36 · sessao 829e38fc1f7a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suíte | onde: app/templates/chamados/partials/_lista_resumo.html:113

Cura entregue na cópia.

- **P-1.** Pedidos em lotes de 25, com respostas reunidas antes da atualização dos sinais. O aviso de falha foi preservado. `_lista_resumo.html:113-126`
- **P-2.** Uma instrução por linha acrescentada. `_lista_resumo.html:113-126`
- **P-3.** O smoke aguarda `aria-busy="false"` ou o aviso visível. Sem a cura, o HTTP 400 torna o aviso visível e derruba a asserção, pois a espera impede a navegação prematura. `test_smoke_central_limpa.py:295-296`, `views.py:891-892`
- **P-4.** Todas as asserções anteriores foram preservadas. `test_smoke_central_limpa.py:294-316`

**Numstat conferido**

| Arquivo | Entraram | Saíram |
|---|---:|---:|
| `_lista_resumo.html:113` | 9 | 4 |
| `test_smoke_central_limpa.py:295` | 2 | 0 |

**Mutante:** substituir a divisão em lotes por um único lote contendo os 26 IDs. A view devolverá 400 e `test_decisoes_restauram_retencao_e_marca`, no caso `lotado`, deverá falhar na linha 296.

**CASO-DE-ORIGEM:** 26 pessoas → dois pedidos de 25 e 1, sem aviso de falha. Execução [nao verificado].

LEI-AKITA: origem=app/templates/chamados/partials/_lista_resumo.html:113, testemunha=app/chamados/views.py:887, RED=app/chamados/tests/test_smoke_central_limpa.py:295, quem-mais-le=lista Resumo da Central, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 14:32 · sessao ed54ef536bb2 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED e mutante | onde: app/chamados/tests/test_conversa_em_lote.py:213

- **N-1:** aplicado `pk__in` às dez perguntas. Todas têm data de turno, validação às 12h e ficam sem carimbo de materialização. Nenhuma outra condição as exclui do lote às 17h (`test_conversa_em_lote.py:193,213`, `fio.py:468`). [nao verificado]
- **N-2:** afirmação final preservada integralmente (`test_conversa_em_lote.py:217`).

**Mutante x_1:** substituir a condição de `fio.py:478` por `if False` mantém todas as cargas preenchidas. O `cargas.clear()` não dispara e a afirmação final deve falhar (`fio.py:479-481`, `test_conversa_em_lote.py:217`). Execução do mutante [nao verificado].

**Tamanho final:** 319 linhas. Diff de +1/-1, saldo zero. Somente `app/chamados/tests/test_conversa_em_lote.py:213` alterado.

Suíte e RED aguardam execução pela sessão [nao verificado]. [nao verificado]

## 31/12 14:31 · sessao ad54f1b476dc · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: trocar | onde: app/templates/chamados/partials/_lista_resumo.html:113

**1. A causa**

- O servidor pagina as 25 pessoas e depois reúne as retidas à página. O navegador recebe os 26 cartões já montados. `app/chamados/services/painel.py:505-509`
- O pedido de propostas recolhe todos os cartões e envia seus números. A view recusa acima de 25. `_lista_resumo.html:111-117`, `app/chamados/views.py:890-892`
- O dono reproduz entrando em Mensagens, abrindo uma pessoa, decidindo um chamado e deixando outro ativo. Se houver 25 outras pessoas não lidas, a lista refeita terá 26. `app/chamados/tests/test_smoke_central_limpa.py:276-294`
- Com somente 24 outras pessoas, cabem as 25. A troca de lista antes do `requestAnimationFrame` também pode impedir o pedido excedente. `_lista_resumo.html:114-115`. Motivo das aprovações anteriores [nao verificado].

**2. Bloqueia a subida?**

Sim. A retenção introduzida pela peça rompeu o limite que já existia no pedido de propostas. `x_1_peca.diff` (anexo), `app/chamados/services/painel.py:505-509`.

A reprodução ocorreu pela porta HTTP usada pela tela. O PRINCIPIO e a LEI-AKITA 6 obrigam a cura. `CLAUDE.md:24-25,166-171`.

**3. Cura na origem**

A pessoa retida precisa participar da conferência. O servidor não preenche `tem_proposta` na montagem dos grupos. `app/chamados/services/painel.py:475-554`, `_lista_resumo.html:73`.

Dividir o pedido em lotes de 25 preserva a retenção e o limite expressamente testado em `app/chamados/tests/test_central_rapida.py:231-241`.

Em `_lista_resumo.html:113`, substituir por

```javascript
    const lotes = [];
    for (let i = 0; i < linhas.length; i += 25) {
      lotes.push(new URLSearchParams(linhas.slice(i, i + 25).map(l => ['colab_id', l.dataset.colab]))); [nao verificado]
    }
```

Em `_lista_resumo.html:117-119`, substituir por

```javascript
        const respostas = await Promise.all(lotes.map(params => fetch(lista.dataset.propostasUrl + '?' + params)));
        if (respostas.some(r => !r.ok)) throw new Error('propostas');
        const dados = {propostas: (await Promise.all(respostas.map(r => r.json()))).flatMap(d => d.propostas)};
```

Sete linhas acrescentadas de produto. A atualização dos sinais e o aviso de falha continuam nas linhas 120-121. Total estimado de 93/95 pelo anexo x_3. Contagem independente por Git [nao verificado].

**4. A prova**

O teste atual depende do instante do pedido. Trocar a linha 292 de `app/chamados/tests/test_smoke_central_limpa.py` por uma espera que também exija a consulta de todos os cartões após o POST.

```javascript
await esperar('Lista e propostas refeitas', () => !g.isConnected && (f.lotado || pessoa(f.id)) && !um('#resumo-chamado-'+f.a) && (!f.lotado || [...document.querySelectorAll('.hx-grp')].every(l => performance.getEntriesByType('resource').some(e => e.startTime >= performance.getEntriesByName(new URL(f.href, location.href).href).at(-1)?.responseEnd && new URL(e.name).pathname === um('#lista-resumo').dataset.propostasUrl && new URL(e.name).searchParams.getAll('colab_id').includes(l.dataset.colab)))));
```

Zero linhas adicionais no teste da peça. O erro 400 derruba a conferência do console existente. `app/chamados/tests/test_smoke_central_limpa.py:114`. Execução da troca [nao verificado].

**5. DECIDIDO PELA LEI-AKITA 6 — opção (i), trocar agora.**

A cura pertence à mesma volta, ainda sem prova verde. O defeito provado no caminho deve ser corrigido imediatamente, dentro do aval vigente. `CLAUDE.md:24-25,166-176,231-234`. O teto continua 95/180 pelo anexo `x_4_aval_1235.txt:2`. [nao verificado]

Nenhum arquivo alterado. Os três anexos solicitados estavam ausentes da cópia e foram consultados pelo texto fornecido.

PERGUNTAS DE LEI: 0

## 31/12 14:22 · sessao 146aadb3e9c9 · O280 · leitura · origem=Code

RESUMO: achado | proximo: corrigir os casos, responder as lacunas restantes e aprovar a divisão da fatia 9 | onde: app/docs/CORTES.md:2446,3859; app/docs/PROMPTS.md:215

O estudo tem um erro importante na pausa indenizada, perguntas que a lei já respondeu e referências deslocadas. Recomendo dividir a construção entre excedente semanal e descanso, mantendo a regra 52 aberta. `app/docs/PROMPTS.md:215–216,2956` e `app/docs/CORTES.md:2446,3859`.

Os anexos foram examinados pelo texto fornecido. Não houve alteração de arquivos. A identidade do hash e a execução dos testes ficaram [nao verificado]. [nao verificado]

# A. As quinze perguntas

## F9-1 — Competência da semana cortada

**DECIDIDO PELA LEI EC141-PA9-PA10-1112-1250.**

> “o conhecido apos dia 20 vai uma vez na folha seguinte marcado origem dezembro”

`app/docs/PROMPTS.md:3751`.

L-026 determina a janela da empresa e L-085 conserva o dia da jornada para a contagem semanal. A aplicação conjunta dessas regras responde ao B09.

A semana de 18 a 24/01 tem 2.700 minutos trabalhados e limite de 2.520. Os 180 minutos adicionais são conhecidos após o fechamento da primeira competência e entram uma vez na competência 02/2027, com sua origem identificada. O rateio de 108 e 72 minutos é dispensável. `app/docs/LEIS.md:77,119,125` e `app/docs/PROMPTS.md:3751`.

## F9-2 — Troca de vínculo ou escala dentro da semana

**DECIDIDO PELA LEI EC141-PELO-CADASTRO-2612-1715 e L-132.**

> “a lista por pessoa, com nome, empresa e minutos a pagar, descontado o que ja saiu como HE, folga trabalhada ou feriado”

`app/docs/CORTES.md:2446`.

> “jornada nao atravessa troca de vinculo”

`app/docs/LEIS.md:155`.

A separação das jornadas preserva o cadastro vigente de cada dia. A apuração semanal acompanha a mesma pessoa no emprego contínuo.

B11:

- Primeiro vínculo: `2 × 540 = 1.080`.
- Segundo vínculo: `3 × 510 = 1.530`.
- Excedente: `1.080 + 1.530 − 2.520 = 90 minutos`.

Criar dois tetos integrais eliminaria os 90 minutos. `app/docs/CORTES.md:2442,2446`.

## F9-3 — Admissão ou desligamento no meio da semana

**DECIDIDO PELA LEI EC141.**

> “42 h de 16/12/2026 a 15/12/2027”

`app/docs/CORTES.md:2442`.

O limite estabelecido é semanal. No B12, os três dias efetivamente trabalhados totalizam 1.584 minutos.

`max(0, 1.584 − 2.520) = 0 minuto de HE semanal.`

O documento citado pelo estudo em `app/docs/RELATO-ARQUIVO.md:45652` pergunta pela proporcionalidade dos dias previstos **no banco de horas**. A referência não fundamenta a criação de 72 minutos de HE semanal.

O recorte posterior ao desligamento tem zero semanas de DSR preservado ou perdido. `app/docs/FILA.md:21`.

## F9-4 — Fração da carga semanal mista

**DECIDIDO PELA LEI EC141-SOLTA-E-MEDE-2112-0155.**

> “teto da semana mista (42h34, C1 do DOSSIE_v2)”

`app/docs/CORTES.md:1186`.

O limite daquela semana é expressamente 2.554 minutos. No B10, o excedente é de **146 minutos**.

A composição da carga pelas vigências deve usar os sete dias da semana. Conservar a fração durante a conta e convertê-la uma única vez evita arredondamentos acumulados. A referência de dezembro já estabelece o resultado inteiro. `app/docs/CORTES.md:1186,2442`.

A carga própria do posto vem de `cargas_nas_datas`. A eventual diferença de arredondamento em outros postos precisa ser demonstrada antes de justificar outra decisão financeira. `app/core/regua_cct.py:316–349`.

## F9-5 — Tolerância na semana

**DECIDIDO PELA LEI TOLERANCIA-PELO-CADASTRO-0712-1445.**

> “atraso e HE leem a MESMA regra do cadastro Sindicato.tolerancia_marcacao_min e tolerancia_dia_min (Art.58 par.1); Sindicato sem valor = lei (5/10), nunca zero nem 10/20”

`app/docs/PROMPTS.md:3636`.

O resultado da tolerância diária precisa ser respeitado na composição dos minutos candidatos a HE semanal. A soma do trabalho físico permanece conhecida.

| Caso | HE diária | HE semanal adicional |
|---|---:|---:|
| B02 — 5 minutos tolerados | 0 | 0 |
| B03 — 6 minutos | 6 | 0 |
| B04 — 10 minutos tolerados | 0 | 0 |
| B05 — 11 minutos | 11 | 0 |

O corte de 31/12 reafirma esses limites para o motor novo. O multiplicador semanal do motor antigo não constitui uma segunda tolerância autorizada. `app/docs/CORTES.md:4616` e `app/ponto/motor_calculo_v2.py:3625–3653`.

## F9-6 — Unidade da HE semanal noturna

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-035 e L-036 definem a prorrogação e a hora noturna reduzida ou simples. Não fixam a unidade do excedente semanal. `app/docs/LEIS.md:85–86`.
- L-034 seleciona o regime aplicável. `app/docs/LEIS.md:84`.
- As convenções definem a conversão noturna conforme o regime. `app/docs/LEIS.md:998,1042`.
- EC141 fixa a carga e determina as deduções, sem explicitar a comparação semanal entre minutos legais e físicos. `app/docs/CORTES.md:2442,2446`.

**Situação:** quando alguém trabalha de noite, o limite da semana conta as horas do relógio ou as horas noturnas reduzidas?

- A. Relógio. B17 gera 120 minutos de HE.
- B. Minutos legais. B17 gera 222,857 minutos de HE.

**Recomendação:** B, quando incidir a hora reduzida. Todas as parcelas deduzidas precisam estar na mesma unidade. `app/docs/LEIS.md:85–86`.

**Medida:** pessoas e semanas elegíveis cujo excedente muda entre as duas contas, com a diferença em minutos. Resultado [nao verificado].

## F9-7 — Atribuição da HE semanal aos períodos

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-085 identifica o dia da jornada. `app/docs/LEIS.md:119`.
- L-035 identifica o noturno. `app/docs/LEIS.md:85`.
- O corte de ancoramento determina “no fim da jornada de CADA PERIODO”, mas pressupõe que se conheça o período de origem da HE. `app/docs/PROMPTS.md:344`.
- EC141 impede pagar novamente as parcelas remuneradas, sem escolher o período do excedente residual. `app/docs/CORTES.md:2446`.

**Situação:** quando sobram horas extras da semana, elas pertencem ao trabalho adicional do fim da semana ou são distribuídas entre os horários trabalhados?

- A. Atribuição cronológica aos últimos trechos elegíveis. B17 teria 120 minutos de HE, dos quais zero noturno.
- B. Distribuição proporcional. B17 teria os mesmos 120 minutos de HE, dos quais `120 × 720 ÷ 2.640 = 32,727` noturnos.

**Recomendação:** A, preservando os trechos de origem e excluindo os minutos já remunerados. `app/docs/CORTES.md:2446`.

**Medida:** pessoas com excedente semanal residual e combinação de trabalho diurno e noturno. Resultado [nao verificado].

## F9-8 — Falta em semana com dois repousos

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-039 define “FALTA TEM UM SIGNIFICADO = decidida”. `app/docs/LEIS.md:89`.
- L-088 exige dia previsto sem trabalho e sem justificativa. O furo permanece em aberto. `app/docs/LEIS.md:122`.
- L-091 determina o regime pelo desenho da escala. `app/docs/LEIS.md:126`.
- A suspensão “desconta a jornada prevista do dia + perde o DSR da semana”. `app/docs/CORTES.md:692`.
- EC141 estabelece dois repousos desde 16/12, sem determinar quantos deles uma falta elimina. `app/docs/CORTES.md:2442`.

**Situação:** quando uma pessoa tem dois descansos na semana e falta injustificadamente um dia, perde a remuneração dos dois descansos ou só de um?

- A. Perde ambos. Na referência ilustrativa de B13, 1.008 minutos de repouso e zero reflexo.
- B. Perde um. Na mesma referência, 504 minutos de repouso e conserva 15 minutos de reflexo.

**Recomendação:** B, enquanto falta fundamento expresso para retirar ambos. O valor efetivo do repouso depende do regime remuneratório. `app/docs/FILA.md:34–36,53`.

**Medida:** pessoas com dois repousos e falta ou suspensão decidida, encerrada e sem cobertura. Resultado [nao verificado].

## F9-9 — Juiz dos repousos remunerados

**PERGUNTA DE LEI.**

A identificação das datas já tem autoridade:

- `EscalaColaborador.eh_dia_trabalho` responde pelo dia conforme célula e escala. `app/core/juizes.py:193` e `app/escala/models.py:1336–1363`.
- `folga_lancada_do_dia` responde pela folga vigente da pessoa. `app/core/juizes.py:213` e `app/ponto/precedencia.py:244–271`.
- EC141 informa a quantidade geral de repousos. `app/docs/CORTES.md:2442`.

L-024, L-086 e REGRA-51-A disciplinam previsto, folga trabalhada e exclusão da dobra de feriado. Nenhuma dessas disposições define o multiplicador do reflexo quando um repouso previsto foi trabalhado. `app/docs/LEIS.md:75,120` e `app/docs/CORTES.md:3859`.

**Situação:** se a pessoa trabalha em um dos dois descansos previstos, sem outro descanso comprovado, o reflexo das extras considera um ou dois repousos?

- A. Um repouso. `120 ÷ 6 × 1 = 20 minutos`.
- B. Dois repousos. `120 ÷ 6 × 2 = 40 minutos`.

**Recomendação:** A. Quando faltar informação da compensação, o motor deve declarar a dúvida e encaminhar o cadastro ao DP, conservando os fatos conhecidos. `app/docs/LEIS.md:124`.

**Medida:** pessoas com dois repousos previstos, trabalho em um deles e situação da compensação identificada. Resultado [nao verificado].

## F9-10 — Divisor do reflexo com abono inteiro

**PERGUNTA DE LEI.**

Candidatas lidas:

- FALTA-COM-ABONO determina “O descanso semanal ja segue a cobertura”. Resolve a perda do descanso. `app/docs/CORTES.md:3359`.
- O catálogo considera o dia abonado cumprido. `app/ponto/catalogo/ausencias.py:9–19`.
- REGRA-51-A exclui a dobra de feriado da base. `app/docs/CORTES.md:3859`.
- F12 prova o divisor por dias trabalhados, sem caso equivalente de abono inteiro. `app/ponto/tests/test_o280_bateria_da_lei.py:1596–1628`.

**Situação:** um dia totalmente abonado entra na divisão das horas extras usadas para calcular o reflexo do descanso?

- A. Quatro dias efetivamente trabalhados. `60 ÷ 4 × 2 = 30 minutos`.
- B. Cinco dias cumpridos, incluindo o abonado. `60 ÷ 5 × 2 = 24 minutos`.

**Recomendação:** A, pelo critério de dias trabalhados da regra 51. `app/ponto/tests/test_o280_bateria_da_lei.py:1602`.

**Medida:** pessoas e semanas com HE, abono integral e repousos preservados. Resultado [nao verificado].

## F9-11 — Primeiro DSR do horista

**PERGUNTA DE LEI.**

Candidatas lidas:

- L-026 define a competência. `app/docs/LEIS.md:77`.
- L-095 define a autoridade da lavra. `app/docs/LEIS.md:115`.
- CMP-09, CMP-10 e CMP-11 registram expressamente a lacuna de base, divisor e arredondamento. `app/docs/FILA.md:34–36`.
- INVENTARIO-LEIS-2711-1935 destina esses casos para fora do TXT. `app/docs/PROMPTS.md:3170`.

**Situação:** como calcular o primeiro descanso remunerado de quem recebe por hora e começa a trabalhar na quarta-feira?

- A. Dividir pelos três dias do vínculo: `1.584 ÷ 3 × 2 = 1.056 minutos`.
- B. Dividir pelos cinco dias úteis da escala: `1.584 ÷ 5 × 2 = 633,6 minutos`.

**Recomendação:** A, confirmando o regime horista e a base remunerável. Esta questão pode permanecer aberta sem impedir a conta do excedente semanal. `app/docs/FILA.md:34–36`.

**Medida:** admissões de horistas no decorrer da semana, com diferença entre as duas bases. Resultado [nao verificado].

## F9-12 — Atraso parcial injustificado

**DECIDIDO PELA LEI PARCIAL-NAO-E-DIA-3012-1645, L-039 e L-088.**

> “ausencia aprovada de tipo atraso ou saida_antecipada nunca vira dia de falta nem minuto de falta”

> “As horas que faltaram saem pela pontualidade que o motor ja apura”

`app/docs/CORTES.md:4190`.

B20 tem seis minutos descontáveis de pontualidade, zero minuto de falta e zero perda de DSR **por falta**. O catálogo associa a perda à ausência que desconta como falta. `app/docs/LEIS.md:89,122` e `app/ponto/catalogo/ausencias.py:9–19`.

A L-091 trata da definição do regime pela geometria da escala e não estabelece consequência remuneratória para o atraso. `app/docs/LEIS.md:126`.

## F9-13 — Folga trabalhada na base do reflexo

**DECIDIDO PELA LEI REGRA-51-A-2912-2104 e L-095.**

> “A dobra do feriado nao entra na base do reflexo das extras no repouso”

`app/docs/CORTES.md:3859`.

A L-095 enumera HE50, HE100, HE de feriado e folga trabalhada como rubricas próprias. A EC141 também distingue expressamente “HE, folga trabalhada ou feriado”. `app/docs/LEIS.md:115` e `app/docs/CORTES.md:2446`.

Assim, o reflexo **das extras** usa os 120 minutos de HE comum do B07. A folga trabalhada conserva sua remuneração própria. O TXT confirma essa classificação no contrato de rubricas. `app/folha/export.py:519–523`.

Com um repouso reconhecido, o reflexo é `120 ÷ 6 = 20 minutos`. A quantidade de repousos continua sujeita à F9-9.

## F9-14 — Pausa indenizada, HE semanal e banco

**PERGUNTA DE LEI, exclusivamente quanto ao banco em dia comum.**

A parte da HE já está resolvida pelo corte BUG-HE-INTRA-DOBRADA:

> “no dia com intra suprimida indenizada o suprimido nao entra no excedente da HE”

> “nenhum minuto do dia pago em duas rubricas”

`app/docs/PROMPTS.md:215–216`.

A L-031 mantém a indenização e o corte de 31/12 conserva o intervalo indenizável no trabalho efetivo. `app/docs/LEIS.md:79–80` e `app/docs/CORTES.md:4571`.

A conta correta do B16 é:

- Trabalho: 2.580 minutos.
- Carga: 2.520 minutos.
- Indenização: 60 minutos.
- HE semanal residual: `max(0, 2.580 − 2.520 − 60) = 0`.

A recomendação do estudo de pagar outros 60 minutos de HE contraria o corte.

Quanto ao banco, FERIADO-C1-LEIS-2511 determina literalmente:

> “banco congela no dia em dobra (suprimido no dia comum vai a fila como pergunta)”

`app/docs/PROMPTS.md:2956`.

**Situação:** quando existe acordo de compensação, a hora da pausa trabalhada e já indenizada também gera crédito no banco de horas?

- A. Crédito adicional de 60 minutos.
- B. Crédito zero para essa parcela.

**Recomendação:** B. Manter a pergunta para quando a regra do banco for construída. `app/docs/PROMPTS.md:215–216,2956`.

**Medida:** pessoas com acordo comprovado, pausa indenizada em dia comum e diferença no saldo pelas duas opções. Resultado [nao verificado].

## F9-15 — Que banco de horas a fatia encerra?

**CADASTRO OU AVISO.**

A compensação convencional exige acordo e condições comprovadas. O simples cadastro da permissão sindical é insuficiente. `app/docs/LEIS.md:971,1012–1013,1074–1075` e `app/core/models.py:68–72`.

O destino do saldo atualmente exibido já tem decisões escritas:

> “Banco de horas segue como esta (sem lei; nao exportado)”

`app/docs/PROMPTS.md:1223`.

> “o banco de horas FICA como no main”

`app/docs/PROMPTS.md:3635`.

A rescisão deve ler o saldo gravado do último fechamento fechado, com indicação da competência. `app/docs/PROMPTS.md:3527`.

**Resposta do motor novo:** banco indeterminado, com a causa correspondente ao acordo ou às condições indisponíveis. A regra 52 fica aberta.

No B19, os 60 minutos de HE são devidos. O saldo aritmético pela carga contratual é zero, enquanto a referência fixa antiga produz −240 minutos. Sem acordo comprovado, esse último número não demonstra dívida do empregado. `app/ponto/motor_calculo_v2.py:3910–3942`.

O saldo ainda possui leitores:

| Leitor | Fonte |
|---|---|
| Fechamento | `app/ponto/services/fechamento.py:1384,1478,1544` |
| DiaPago e ajuste mensal | `app/ponto/services/dia_pago.py:42,371,578–591,613` |
| Rescisão | `app/folha/services/rescisao.py:108–123` |
| PDF e cartão | `app/relatorios/pdf_espelho.py:254,518–521` e `app/relatorios/cartao_pela_celula.py:111,187–188` |
| Painel e Gestão da Folha | `app/templates/ponto/partials/painel_fechamento.html:37–38` e `app/templates/folha/_gestao_pessoa.html:43` |

O uso efetivo desses leitores em produção está [nao verificado].

# B. O teto

## B.1. O menor recorte inteiro

O mapa fornecido, seção 6.1, prevê **220 linhas de produto, 150 de teste e duas voltas**. O estudo estima 295 e 210, uma diferença de 75 e 60 linhas. A contagem física da construção está [nao verificado]. [nao verificado]

Recomendo começar pela **regra 17 inteira**, o excedente semanal, condicionada às respostas F9-6 e F9-7.

Minha estimativa para esse recorte é:

| Entrega | Produto | Teste | [nao verificado]
|---|---:|---:|
| Conta semanal, unidade, deduções e origem | 95 | 90 |
| Alimentação e semanas completas | 45 | 30 |
| Porta de leitura e selo | 35 | 4 |
| **Total** | **175** | **124** |

Estimativa [nao verificado], apoiada nos corpos existentes de `app/ponto/calculador/dia_e_pares.py:73–107`, `app/ponto/calculador/noturno.py:88–159` e `app/ponto/management/commands/diff_calculador.py:69–101`.

Enquanto isso:

- Regra 50: perda de DSR ainda indeterminada.
- Regra 51: reflexo ainda indeterminado.
- Regra 52: banco indeterminado, conforme F9-15.

Esses ajustes continuam fora da nova conta até suas respectivas entregas. `app/ponto/calculador/regras.py:550–564`.

## B.2. O tamanho da fatia inteira

O código confirma que o problema ultrapassa a escrita de três fórmulas:

- A conta semanal antiga ocupa `app/ponto/motor_calculo_v2.py:3625–3653`.
- DSR e reflexo ocupam dois corpos, `app/ponto/motor_calculo_v2.py:3032–3120,3944–3990`.
- O saldo comercial tem outro corpo, `app/ponto/motor_calculo_v2.py:3910–3942`.
- A porta nova ainda precisa receber semanas completas e encerramento com horizonte uniforme. `app/ponto/calculador/dia_e_pares.py:73–86` e `app/ponto/turnos.py:2228–2277`.

Esses tamanhos sustentam a necessidade de um teto superior ao mapa, embora não comprovem a contagem exata proposta.

| Recorte | Regras | Produto | Teste | [nao verificado]
|---|---|---:|---:|
| Excedente semanal | 17 | 175 | 124 |
| Descanso e reflexo | 50 e 51 | 75 | 66 |
| Saldo informativo, sujeito à decisão própria | 52 | 45 | 20 |
| **Total** | | **295** | **210** |

Distribuição estimada [nao verificado]. O banco convencional completo exige outros cadastros e condições, portanto sua implementação integral não cabe asseguradamente nessas 45 linhas. `app/docs/LEIS.md:1012,1074`.

**Recomendação:** aprovar dois recortes de construção, totalizando provisoriamente 250 linhas de produto e 190 de teste. Deixar a regra 52 aberta. A separação permite provar a HE semanal antes de usá-la na base do reflexo. `app/docs/CORTES.md:2446,3859,3911`.

# C. O que depende da fatia 8

A fatia 9 precisa receber da 8:

- HE50 e HE100 definitivas, com o degrau aplicável, incluindo as extras declaradas. `app/ponto/calculador/noturno.py:56–86`.
- Separação entre HE comum, dobra de feriado e folga trabalhada, com os respectivos trechos. `app/ponto/calculador/noturno.py:58–63,110–111`.
- Unidade remuneratória e extensão física de cada parcela, para realizar as deduções sem misturar relógio e minutos legais. `app/ponto/calculador/noturno.py:88–108,144–159`.
- Identificação dos minutos já consumidos pelas cotas diárias. O distribuidor atual devolve totais e partes noturnas, porém não devolve os trechos consumidos necessários ao fechamento semanal independente. `app/ponto/calculador/noturno.py:88–108`.

Pode ser preparado antes da 8:

- Agrupamento de segunda a domingo pelo juiz existente e ampliação da janela de leitura. `app/escala/services/semana_do_posto.py:51–56` e `app/ponto/janelas.py:66–75`.
- Carga semanal por vigência e identificação do emprego contínuo. `app/core/regua_cct.py:316–349` e `app/colaboradores/models.py:326–327`.
- Alimentação das faltas decididas, coberturas e dias encerrados. `app/folha/export.py:149–213` e `app/ponto/turnos.py:2228–2277`.
- Casos da regra 50 que dependem somente dos dias obrigatórios, da falta decidida e da cobertura. `app/docs/LEIS.md:89,122` e `app/docs/CORTES.md:3359`.

A abertura antecipada da construção exige o corte do terceiro bloco. O corte anterior autoriza somente as fatias 5, 6 e 7 e mantém a corrente de dependências. `app/docs/CORTES.md:4611–4625`.

# D. Quatro contas refeitas à mão

## D.1. Semana mista de 14 a 20/12/2026 — B10

| Parcela | Minutos |
|---|---:|
| Dois dias pela carga de 44h | `2 × 2.640 = 5.280` |
| Cinco dias pela carga de 42h | `5 × 2.520 = 12.600` |
| Média pelos sete dias | `17.880 ÷ 7 = 2.554,2857` |
| Limite expressamente escrito | 2.554 |
| Trabalho | `5 × 540 = 2.700` |
| HE semanal | **146** |

**O estudo está certo.** A lei fixa expressamente 42h34 naquela semana. `app/docs/CORTES.md:1186,2442`.

## D.2. HE diária e semanal — B06

- Trabalho normal cadastrado: `5 × 528 = 2.640`.
- HE diária autorizada: 60.

[truncado em 20000 de 24418 caracteres]

## 31/12 14:20 · sessao dc2189630f1e · O280 · leitura · origem=Code

RESUMO: achado | proximo: dividir a fatia 8, acertar o teto da 10 e resolver duas perguntas de lei | onde: app/docs/BACKLOG.md:2976,3608; app/docs/PROMPTS.md:344,4215

**O280 — Conferência do bloco 3**

As dez perguntas dos estudos se reduzem a duas perguntas de lei. As demais têm resposta escrita, saída administrativa ou autoridade já existente.

Neste relatório, `D/` significa `app/docs/` e `C/` significa `app/ponto/calculador/`.

Os anexos foram lidos do pedido, pois os arquivos não existem na cópia. A confirmação independente do hash e a execução dos testes ficaram [nao verificado]. [nao verificado]

## A. As dez perguntas

### F8-1 — CADASTRO OU AVISO

O degrau da HE100 pertence ao cadastro da convenção. Já existe ordem expressa: “DEGRAU_HE_100_MIN vira cadastro por convencao, fila, nao trava a v3”. `D/PROMPTS.md:1702`.

Com 180 minutos de excedente e cláusula desconhecida, o motor novo informa os 180 minutos de HE devida, reserva a divisão entre HE50 e HE100 e encaminha a lacuna ao DP. A solução cadastral já está na fila. `D/BACKLOG.md:1056`; `D/LEIS.md:64`; `D/PROMPTS.md:1360`.

### F8-2 — PERGUNTA DE LEI

A folga trabalhada entra no teto da pontualidade do dia misto?

Candidatas lidas:

- L-093 usa “trabalhado do dia”, sem esclarecer a inclusão da folga trabalhada. `D/LEIS.md:113`.
- FOLGA-TRABALHADA-NAO-APAGA-RUBRICA preserva noturno e intrajornada e elimina a saída antecipada da própria folga. `D/PROMPTS.md:299`.
- Ronald retirou expressamente a afirmação de que 30 minutos eram a resposta da lei e encaminhou a pergunta ao BACKLOG. `D/PROMPTS.md:4215`.
- A decisão de 31/12 conserva o dia misto como dúvida até as fatias 8 e 11. `D/CORTES.md:4668`; `D/LEIS.md:896`.

**Situação:** uma pessoa chega meia hora atrasada ao plantão normal, mas trabalha sete horas adicionais durante sua folga no mesmo dia.

- **A:** contar todo o trabalho. `max(660 − 1.050, 0) = 0`. Desconto zero.
- **B:** contar somente o trabalho do plantão normal. `660 − 630 = 30`. Desconto de 30 minutos.

Recomendo A, pela redação diária da L-093. A pergunta permanece aberta em `D/BACKLOG.md:2976`.

**Medida:** contar pessoas com jornada normal incompleta, folga trabalhada no mesmo dia e desconto bruto positivo. Comparar os dois tetos. O BACKLOG registra zero mistos em 950 dias carimbados nas competências 11 e 12. A quantidade atual está [nao verificado].

### F8-3 — CADASTRO OU AVISO

Já existe resposta para a falta de classificação das jornadas: “o dia que mistura jornada normal e folga trabalhada como dúvida até as fatias 8 e 11”. `D/LEIS.md:896`.

A identidade da jornada já é fornecida. A classificação normal/folga ainda chega por dia. O motor conserva o trabalho conhecido e declara indeterminadas as rubricas dependentes da classificação por jornada. `C/dia_e_pares.py:41-49,98-106`; `C/pontualidade.py:123-126`.

Assim, B14 pode servir de teste com a classificação fornecida expressamente. A atribuição ausente fica em dúvida, sem presumir que os 420 minutos adicionais sejam HE ordinária. [nao verificado]

### F8-4 — CADASTRO OU AVISO

A L-097 manda pagar o feriado elegível pelo ciclo e preserva o tratamento específico do 12x36. A L-086 emendada condiciona a dobra à regra do ciclo. `D/LEIS.md:117,120`.

O caso excepcional já tem destino escrito: “aviso no cadastro do sindicato ao ligar a clausula, e so ai a pergunta vai ao Ronald”. `D/BACKLOG.md:3468`.

Enquanto isso, o motor novo conserva trabalho e noturno comprovados e reserva a classificação da folga-feriado. A fatia 7 já possui essa causa explícita. `C/noturno.py:151-159`.

### F8-5 — PERGUNTA DE LEI

Restrita ao empate genuíno entre cotas de **períodos independentes, válidos e comprovados**.

Candidatas lidas:

- O corte de 02/10 ancora a HE no fim de cada período e determina o uso da função `he_noturna`. `D/PROMPTS.md:344`.
- V3-HE-ANCORA determina o transbordo em ordem reversa dos períodos. `D/PROMPTS.md:1744,1754`.
- A L-110 exige resultado pela regra e independente da ordem dos dados. `D/LEIS.md:138`.

Essas regras não estabelecem prioridade entre dois períodos realmente simultâneos.

**Situação:** duas horas extras de percentuais diferentes disputam a mesma meia hora noturna.

- **A:** HE50 noturna de 30 minutos, HE100 noturna zero.
- **B:** HE50 noturna zero, HE100 noturna de 30 minutos.

Recomendo B, caso seja comprovada a existência das duas origens válidas. Até a resposta, a partição conflitante fica indeterminada.

**Atenção:** B20, como escrito, tem apenas um período físico. Nesse exemplo, o rateio já autorizado resolve tecnicamente a conta: `30 × 60/120 = 15` minutos para cada classe. `app/ponto/motor_calculo_v2.py:442-449,468-484`.

**Medida:** contar pessoas com duas identidades válidas de períodos autorizados, mesma saída, concorrência pelos mesmos minutos noturnos e diferença entre as duas prioridades. Ocorrência desse caso em produção [nao verificado].

### F10-1 — DECIDIDO PELA LEI ABONO-MOTOR-TETO-2611

“Parcial aprovada abate a ponta coberta; B = minutos do periodo declarado na ponta”. `D/PROMPTS.md:3031`.

O abono parcial é “limitado ao periodo parcial cadastrado”. A L-032 determina que “o intervalo CADASTRADO sempre sai da jornada”. `D/PROMPTS.md:3086`; `D/LEIS.md:82`.

- B14: abono de 60 minutos e atraso remanescente de 30.
- B15, variante 11h–13h: somente 60 minutos correspondem à jornada exigível. Restam 420 minutos descobertos.

O corte de 17/09 trata do crédito solto, sem período. Ele abate o atraso do próprio dia. O excedente continua registrado como abono, sem transferir crédito para outro dia. `app/ponto/services/credito_parcial.py:1-5,38-43,86-96`.

### F10-2 — DECIDIDO PELA LEI L-088

“Falta e dia previsto sem trabalho e sem justificativa (e custa o previsto DAQUELE dia)”. `D/LEIS.md:122`.

B18 custa 480 minutos no primeiro dia e 240 no segundo. A L-024 dá autoridade à grade e a L-091 manda ler o desenho efetivo da escala. `D/LEIS.md:75,126`.

O aval H06-FALTA-PELA-GRADE determina expressamente que a falta seja derivada da grade, inclusive em registros de vários dias. `D/PROMPTS.md:1861`.

O corte posterior que conserva a divisão dos minutos trata da retirada de uma parcela coberta por abono. Em B18, o abono do segundo dia deixa 480 minutos de falta. `D/CORTES.md:3359`.

### F10-3 — CADASTRO OU AVISO

O dia da parcial já tem autoridade: “parcial = instantes pela data civil, dia pelo _data_do_turno”. `D/PROMPTS.md:3074`.

Quando a jornada está identificada, o crédito pertence ao dia de início, inclusive atravessando competência. `D/LEIS.md:119,155`.

Se duas jornadas previstas disputarem os 120 minutos sem batidas que permitam identificar a jornada coberta, o motor conserva os 120 aprovados, declara o destino indeterminado e encaminha o caso ao DP. `D/CORTES.md:3501,4194`.

O registro CREDITO-PARCIAL-LE-O-DIA-DA-JORNADA confirma que o leitor deve consumir o dia publicado pelo juiz. Foi encerrado sem obra, com medida histórica de zero ocorrências. `D/BACKLOG.md:2401`.

### F10-4 — DECIDIDO PELA LEI JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO

“A justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto”. `D/CORTES.md:898`.

A pausa válida de 60 minutos sai da jornada pela L-032. Portanto, B20 apresenta:

- Realizado factual: 420.
- Trabalho financeiro: `420 − 60 = 360`.
- Abono: `480 − 360 = 120`.

As duas medidas já têm autoridades distintas. `D/LEIS.md:82`; `app/ponto/turnos.py:704-716`; `C/pausa_janela.py:127-149`.

### F10-5 — DECIDIDO PELA LEI L-039 e L-088

“FALTA TEM UM SIGNIFICADO = decidida” e “furo e marco nao cumprido, que e PERGUNTA em aberto e nao decisao”. `D/LEIS.md:89,122`.

B02 tem zero falta decidida, 480 minutos em dúvida e assiduidade semanal indeterminada.

Há precedente expresso da perda de cinco repousos decorrente de furos ainda sem decisão. Ronald determinou: “Primeiro o admin decide os 4 dias pela tela (Resolver dia); depois o FechamentoMensal [...] se recalcula”. `D/PROMPTS.md:1679`.

## B. O teto

Os números abaixo são estimativas de construção, conferidas contra os corpos existentes. A contagem efetiva permanece [nao verificado].

### Fatia 8

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Teto do mapa | 180 | 130 |
| Estudo integral | 278 | 218 |
| Excesso | 98 | 88 |
| Primeiro recorte proposto | 150 | 130 |

**Menor recorte inteiro:** HE diária de uma jornada ordinária CLT, em minutos de relógio.

Fecha as regras 13, 14 e 18 e a parte CLT das regras 15 e 24. Abrange extra declarada, autorização, negativa, consulta vazia ou falha, tolerância, devolução da pausa, HE acima de 120 minutos e atribuição noturna por período. `C/noturno.py:56-159`; `D/PROMPTS.md:1103,1360,1744`.

Estimativa do recorte:

- 90 linhas para completar as cotas de HE.
- 35 para integração e distribuição noturna.
- 10 para entrega dos fatos.
- 15 para a costura do comando.
- 130 de teste, aproveitando os cenários e o distribuidor existentes. [nao verificado]

[nao verificado]

Ficam para a segunda entrega o degrau CCT, o turno partido em minutos legais, folga, feriado, dia misto e partição definitiva do intermitente, abrangendo o restante das regras 15, 16, 24, 43–45 e 49. As rubricas afetadas permanecem indeterminadas com causa, preservando os valores já decididos. `C/noturno.py:56-65,140-159`.

**Fatia inteira:** as 278 linhas incluem 56 destinadas especificamente ao cadastro do degrau. O campo remuneratório ainda falta no sindicato e na saída da régua. `app/core/models.py:37-91`; `app/core/regua_cct.py:46-95`; `D/BACKLOG.md:1056`.

Recomendo **dividir a 8 em duas entregas**. A segunda tem saldo estimado de 128 linhas de produto e 88 de teste antes de recontar a integração. Caso se escolha construir tudo junto, o teto correspondente é 280/220. [nao verificado] [nao verificado]

### Fatia 10

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Teto do mapa | 150 | 120 |
| Estudo integral | 174 | 165 |
| Excesso | 24 | 45 |
| Primeiro recorte proposto | 150 | 120 |

**Menor recorte inteiro:** dias vazios, sem crédito parcial, e transporte da pontualidade líquida já conhecida nos dias pareados.

Fecha as regras 36, 37 e 42 e a parte administrativa das regras 38–41. Inclui falta decidida, abono integral vencedor, justificativa aprovada no dia vazio, dia encerrado sem decisão e respectiva causa. `C/pontualidade.py:86-151`; `app/folha/export.py:149-213`; `app/ponto/turnos.py:2208-2225`.

Deixa para completar o abono com trabalho, crédito parcial sem jornada identificada, complemento com pausa por duração e composição final das rubricas das fatias 8 e 9. Os respectivos saldos ficam em dúvida quando faltar autoridade. `D/CORTES.md:898,4194`; `D/PROMPTS.md:3074`.

Recomendo **uma única fatia 10**, com teto de **175/165**, aproveitando a carga e os juízes existentes. O acréscimo estimado é pequeno em relação ao custo de dividir novamente a lavratura diária. [nao verificado]

### O que os estudos precisam descontar da construção nova

| Proposta dos estudos | Já existente na cópia |
|---|---|
| F8, entrega da identidade da jornada | `C/dia_e_pares.py:41-49`. Falta transmitir a classificação individual. |
| F8, 12 linhas de janela | Declaração, decisão, base e trabalho exterior já estão em `C/pausa_janela.py:59-126`. |
| F8, 16 linhas de cadastro | Vínculo, previsto, régua e feriados já chegam por dia em `C/cadastro.py:51-88`. |
| F8, preparação de tolerância e créditos | `C/pontualidade.py:132-151`. |
| F8, partição da intrajornada | `C/intrajornada.py:49-89`. Falta ligar o cadastro por jornada no comando. |
| F8, 115 linhas de HE diária e 49 de noturno | `_cotas`, `_he` e a janela noturna já existem. Completar esses corpos ou extrair a conta sem duplicá-la. `C/noturno.py:56-159`. |
| F10, novo carregador de ausências | A fatia 5 já carrega ausências aprovadas, cobertura integral e parciais em lote. `C/pontualidade.py:20-41`. |
| F10, juiz do encerramento e realizado | Já existem em `app/ponto/turnos.py:2208-2225,704-769`. |
| F10, juiz da cobertura | `_cobertura_pura` em `app/ponto/turnos.py:3035-3053`. |

A carga administrativa da 10 deve aproveitar a mesma leitura de ausências e entregar os registros aos juízes existentes. O filtro de registros aprovados e descontáveis precisa acompanhar a injeção em `app/folha/export.py:149-170`.

## C. A ordem

O mapa fornecido, seção 6.1, estabelece:

| Fatia | Depende de | Entrega |
|---|---|---|
| 8 | 4, 6 e 7 | HE diária, folga, dobra, parcelas noturnas e suas causas. |
| 9 | 4 e 8 | Excedente semanal, DSR, reflexo e banco. |
| 10 | 2, 5, 8 e 9 | Composição diária completa, inclusive nos dias vazios. |

Referências do mapa local [nao verificado]. Os contratos de entrada estão em `C/cadastro.py:51-88`, `C/intrajornada.py:49-89` e `C/noturno.py:110-159`.

**A fatia 8 pode abrir primeiro.**

Há um cuidado com a fatia 9. Ela precisa conhecer faltas decididas, coberturas e assiduidade indeterminada antes de fechar o DSR. A fatia 10 pode disponibilizar essa alimentação administrativa antecipadamente. Depois, recebe da 9 os ajustes concluídos. `D/LEIS.md:89,122`; `D/CORTES.md:3359`; `D/PROMPTS.md:1679`.

A dobra do feriado precisa chegar identificada para que a 9 a exclua da base do reflexo, conforme a REGRA-51-A. `D/CORTES.md:3859`.

Recomendo a sequência **8 → alimentação administrativa da 10 → 9 → conclusão da 10**.

## D. Quatro casos refeitos à mão

### 1. F8 B01 — Extra declarada com atraso

- Ordinário: `180 + 180 = 360`.
- Extra declarada: 60.
- Trabalho total: `360 + 60 = 420`.
- HE50: 60.
- Noturno: 420.
- Noturno legal: `420 × 8/7 = 480`.
- Teto da pontualidade: `max(420 − 420, 0) = 0`.

**O estudo está correto.** A extra declarada tem autorização própria. A pontualidade segue o teto diário. `D/PROMPTS.md:1103`; `D/LEIS.md:85,113`.

A conta atual `420 − 420 − 0 = 0` para HE perde os 60 minutos declarados. `C/noturno.py:74-86`.

### 2. F8 B15 — Feriado em dobra com pausa suprimida

- Trabalho: 480.
- Diurno: 240.
- Noturno: 240.
- Intervalo indenizado: 60.
- HE100 de feriado: `480 − 60 = 420`.
- HE100 noturna: 240.
- Parcela diurna da dobra: `420 − 240 = 180`.

**O estudo está correto.** A supressão sai primeiro do diurno da dobra, conservando os 480 minutos trabalhados. `D/PROMPTS.md:2956`; `D/LEIS.md:79-82`.

Na variante integralmente noturna, restam 420 minutos de HE100 noturna e 480 minutos de adicional noturno sobre o trabalho.

### 3. F10 B14 — Crédito que contém trabalho

- Trabalho: `210 + 180 = 390`.
- Descoberto: `480 − 390 = 90`.
- Atraso bruto: 30.
- Saída antecipada bruta: 60.
- Parcial 15h30–17h: 90 minutos declarados.
- Interseção com a ponta descoberta 16h–17h: 60.
- Abono: 60.
- Atraso líquido: 30.
- Saída antecipada líquida: zero.

**A conta das pontas no estudo está correta.** A quantidade de abono também já está decidida pela lei. Os 30 minutos trabalhados entre 15h30 e 16h não podem abonar o atraso da manhã. `D/PROMPTS.md:3031,3086`.

### 4. F10 B18 — Falta em mudança de vínculo

- Primeiro dia: 480 minutos previstos.
- Segundo dia: 240 minutos previstos.
- Total: `480 + 240 = 720`.

Pela L-088, as parcelas são **480 e 240**. Com abono integral do segundo dia, restam 480 de falta.

**O estudo identificou corretamente a divergência, mas deixou uma pergunta que a lei já responde.** `D/LEIS.md:75,122,126`; `D/PROMPTS.md:1861`.

O rateio uniforme de 360/360 existente no código produziria a distribuição errada neste caso. `app/folha/export.py:99-128`.

## E. Erros e correções nos estudos

1. **F8 B20.** O teste fornece um único período físico. O resultado pela regra de rateio é 15/15. A prioridade entre períodos genuinamente independentes constitui outra situação, ainda sem caso válido demonstrado. `D/PROMPTS.md:344`; `app/ponto/motor_calculo_v2.py:442-449,468-484`.

2. **F8 B10.** O estudo mudou o horário do caso original de 22h–07h para 22h–06h, mantendo a pausa 05h30–06h30. Isso coloca parte da pausa fora dos marcos declarados. Recuperar o cadastro do caso escrito no aval. `D/CORTES.md:4614`.

3. **F8 B09.** A aritmética da HE legal confere sob a hipótese de limite diário de 480 minutos. A demonstração desse limite pela convenção aplicável ficou [nao verificado]. O estudo cita o corpo do motor antigo para fundamentar essa parte. A referência exigida é a regra da convenção. `D/LEIS.md:64,75,138`.

4. **F8 B17.** A porta do comando ainda considera indiscriminadamente a data anterior de cada parcial como dia de crédito. Isso pode reservar HE de jornada que a parcial jamais cobriu. `app/ponto/management/commands/diff_calculador.py:96`. Aplicar a autoridade do dia da jornada e a interseção conhecida. `D/PROMPTS.md:3074`; `D/BACKLOG.md:2401`.

5. **F10 B15 e B20.** As alternativas de 120 minutos abonados sobre apenas 60 exigíveis e de complemento de justificativa de apenas 60 devem ser corrigidas para 60 e 120, respectivamente. `D/LEIS.md:82`; `D/PROMPTS.md:3086`; `D/CORTES.md:898`.

6. **Suspensão.** A divergência apontada existe. A semente contém `SUPRIME`, enquanto o corte manda descontar a jornada prevista e perder o DSR. `app/ponto/catalogo/ausencias.py:89`; `D/CORTES.md:692`. Cadastro vigente de produção [nao verificado].

7. **Selo da porta única.** O selo das chamadas novas precisa cobrir atribuição indireta e captura de atributo. Há resolução existente que pode ser reaproveitada em `app/ponto/tests/test_s5b_porta_unica.py:627-660,1353-1393`. O saldo dessa deficiência está em `D/BACKLOG.md:3608`.

8. **A porta do dinheiro.** As funções das fatias 8 e 10 devem ser exercitadas pelo ramo exclusivo do `diff_calculador`. A versão lateral gravada pelo fechamento possui outra porta, que já alcança `DiaPago`. Uma alteração compartilhada pode atingir a folha atual. `app/ponto/management/commands/diff_calculador.py:69-102`; `app/ponto/services/fechamento.py:1525-1556`; `D/CORTES.md:3909`.

9. **Referências deslocadas.** Os estudos precisam acertar as seguintes linhas da cópia:

| Assunto | Referência correta |
|---|---|
| Justificativa completa até o previsto | `D/CORTES.md:898` |
| Parcial noturna | `D/CORTES.md:813` |
| Suspensão desconta jornada | `D/CORTES.md:692` |
| Noturno na folga recusada | `D/CORTES.md:1012` |
| Intervalo, duas lacunas | `D/CORTES.md:1077` |
| Falta coberta por abono | `D/CORTES.md:3355-3368` |
| Parcial deixa de ser falta | `D/CORTES.md:4186-4196` |
| Caso B17 da parcial na madrugada | `D/BACKLOG.md:1358` |

O dado fornecido relata zero ocorrências da combinação de extra declarada, autorizada e trabalho julgado nas três competências. O impacto das demais regras, a aprovação da bateria e a contagem real das linhas permanecem [nao verificado].

PERGUNTAS DE LEI: 2

_2575 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
