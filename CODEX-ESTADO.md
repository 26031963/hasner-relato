# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 15:51** · publicado em **29/12/2026 15:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 15:51 · sessao b053de46ee00 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit dce06dabbea8b974330fd590a8460e49c8037922 | proximo: suite inteira verde, bateria de selos e leitura final opus com APROVA-DIFF | onde: app/chamados/tests/test_resolver.py:593

**Veredito da primeira leitura:** nenhuma regressão demonstrada. A prova raspada registra 5.688 comparações, 4.428 com conteúdo e zero diferenças. A cópia não contém metadados Git, portanto a identidade do commit e o diff integral contra a base indicada permanecem [nao verificado]. (Anexo x_8:23-25). [nao verificado]

### 1. A lista

**Igual, por inspeção.** Antecipar o recorte conserva a igualdade textual e a ordem relativa das linhas selecionadas. A ordenação estável por maior excedente e nome, a ordem interna dos dias e as repetições permanecem. `app/ponto/services/gestao_he.py:379,429-435`.

- Número positivo, texto equivalente e texto com espaços selecionam a mesma pessoa.
- `None`, vazio, espaços e zero numérico selecionam todos. `"0"`, zero à esquerda e texto ilegível conservam a comparação textual.
- Pessoa ausente do retrato devolve lista vazia. Pessoa presente sem cadastro conserva seus dias.
- Busca por nome ou CPF permanece cumulativa com a seleção da pessoa.

`app/ponto/services/gestao_he.py:258-315,341-350,429-435`. O R3 cobra listas literais, inclusive repetições e essas distinções. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:166-189`.

O x_8 registra 1.858 comparações individuais sem diferença. (Anexo x_8:23-25).

### 2. Sem pessoa

**Igual.** Com `_so` vazio, o retrato inteiro chega ao enriquecimento. A ciência em lote mantém `so_acima=False`, busca e ordem dos itens. A consulta acima do limite mantém `so_acima=True`. `app/ponto/services/gestao_he.py:429-435`, `app/ponto/views.py:600-620`, `app/ponto/portas/he.py:306-322`.

O x_8 registra 12 comparações do universo completo sem diferença. (Anexo x_8:23-25).

### 3. Enriquecer

As dependências foram conferidas individualmente.

| Conta | Efeito do recorte |
|---|---|
| Cadastro | Consulta os IDs selecionados. `app/ponto/services/gestao_he.py:61-66` |
| Decisão vigente | Chave por pessoa e data, janela integral preservada. `app/ponto/services/gestao_he.py:92-108` |
| Minutos decididos | Agregados por pessoa e estado. `app/ponto/services/gestao_he.py:123-129` |
| Soma lavrada | Agrupada por pessoa. `app/ponto/services/dia_pago.py:869-875` |
| Cobertura | Competências determinadas por empresa, existência de fechamento e lavratura conferida por pessoa. Preserva evidência fora da janela exibida. `app/ponto/services/dia_pago.py:877-914` |
| Maior excedente | Máximo dos dias daquela linha. `app/ponto/services/gestao_he.py:325` |
| Padrão | Minutos, sentidos e denominador da própria pessoa. `app/ponto/services/gestao_he.py:207-231` |
| Calendário | Dias da pessoa, janela integral e escala fixa de 120 minutos. `app/ponto/services/gestao_he.py:58,132-205` |
| Limite | Total daquele dia comparado ao limite recebido. `app/ponto/services/gestao_he.py:299-301`, `app/ponto/portas/he.py:322` |

Os únicos resultados coletivos são os catálogos e totais do enriquecimento. A lista de pendências consome exclusivamente `colabs` e seus dias. `app/ponto/services/gestao_he.py:379-395,432-435`.

### 4. Nome de reserva

**Nenhuma alteração de texto encontrada.** `Posto` e `Praca` possuem campos `nome` carregados pelo cadastro. Nome vazio permanece vazio. Relação ausente continua sem opção no catálogo. `app/colaboradores/models.py:178-194,220-231,323`, `app/ponto/services/gestao_he.py:61-66,287-315`.

A Gestão recebe os mesmos catálogos e campos das linhas. O PDF utiliza o campo `posto` da linha, cuja atribuição permanece intacta. `app/ponto/views.py:966-980,817-823,853-866`.

### 5. A foto

**Íntegra.** O recorte cria outro dicionário e outra lista. `enriquecer` copia cada linha e cada dia antes de acrescentar estado, limite e apresentação. As pontas compartilhadas são lidas para montar a tira e o padrão. `app/ponto/services/gestao_he.py:294-301,132-177,207-231,431`.

O R4 compara o retrato original antes e depois da leitura individual seguida da coletiva, inclusive os metadados e a janela passada à soma. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:191-208`.

### 6. Todos os chamadores

Censo da árvore disponível.

| Leitor | Caminho |
|---|---|
| Resolver, lista viva | `app/chamados/services/resolver.py:73-94,151-182` |
| Resolver, gaveta | `app/chamados/services/resolver.py:301-311` |
| Resolver, calendário e decisão HE | `app/chamados/services/resolver_he.py:21-38`, `app/chamados/views_resolver.py:414,428,534` |
| Resolver, tabela pronta com HE viva | `app/chamados/services/resolver_lavrado.py:48-58,129` |
| Reconciliação dos avisos | `app/chamados/services/resolver_lavrado.py:43`, `app/chamados/services/lista_resolver_lavrada.py:138-155` |
| Escritor da tabela | `app/chamados/services/lista_resolver_lavrada.py:145,158-180,456-473` |
| Comando de reconstrução | `app/chamados/management/commands/reconstruir_lista_resolver.py:53-73` |
| Gestão de Campo | `app/core/views_gestao_campo.py:82-84` |
| Ciência em lote | `app/ponto/views.py:600-620` |
| Autorização por período | `app/ponto/views.py:639-679,709,751` |
| PDF | `app/ponto/views.py:817-823` |
| Gestão de HE | `app/ponto/views.py:966-980` |

A reconciliação por alcance fechado dispensa HE. A reconstrução que a inclui utiliza a leitura coletiva, mesmo quando restringe posteriormente as pessoas. `app/chamados/services/lista_resolver_lavrada.py:138-155`, `app/chamados/services/resolver.py:162-165`.

**Selo da prévia preservado.** Ambos os passos chamam `_pedido_de_periodo`, obtêm a mesma sequência de tuplas e passam pelo mesmo `_ato`. A confirmação continua desfazendo a transação quando o DIFF diverge. Os testes atuais cobram 100 minutos, cinco decisões e recusa do DIFF adulterado. `app/ponto/views.py:671-679,709-730,751-765`, `app/ponto/services/autorizacao_he_periodo.py:249-277,306-357`, `app/ponto/tests/test_o214_item2_autorizar_periodo.py:579-643`.

### 7. Testes [nao verificado]

**O novo custo constante tem fundamento no código.** O acesso à empresa pelo `Posto.__str__` foi eliminado quando existe `nome`. Posto com nome vazio também evita esse acesso. Pessoa sem posto pula o ramo. A consulta de cobertura restante depende das empresas e competências, agrupadas, e independe da quantidade de pessoas da mesma empresa. `app/colaboradores/models.py:277,323`, `app/ponto/services/gestao_he.py:61-66,287-293`, `app/ponto/services/dia_pago.py:877-897`.

O teste atual exige diferença zero entre três e doze pessoas. O anterior exigia nove, conforme x_4. Trata-se de uma exigência mais estrita na propriedade de desempenho. `app/chamados/tests/test_resolver.py:615-624`.

**Defeitos plantados:** as quedas registradas no x_5 correspondem às seguintes asserções.

| Defeito | Motivo da queda |
|---|---|
| m1 | IDs alheios no SQL e tamanho do retrato entregue. |
| m2 | Avaliação antecipada de `__str__`. |
| m3 | Seleção indevida com zero à esquerda. |
| m4 janela | Metadados, intervalo de soma e decisão vigente. |
| m4 foto | Alteração do retrato compartilhado. |
| m5 | Perda de ocorrência repetida. |
| m6 | Ordem literal divergente. |
| m7 | Perda da pessoa sem cadastro. |
| m8 | Perda das opções do enriquecimento direto. |
| m9 | Nome vazio ou nulo substituído pela reserva. |

`app/ponto/tests/test_selo_gestao_he_leitura_individual.py:93-208,237-296`, anexo x_5:9-18. Os tracebacks e o código efetivamente plantado permanecem [nao verificado].

O R1 exige seis consultas das quatro tabelas especificadas, cada uma com o ID alvo. Exige também uma soma, uma leitura distinta de cobertura e igualdade do SQL e parâmetros entre as duas fotografias. Consultas às demais tabelas ficam fora desse contador. O R2 e o teste de custo integral complementam essa cobertura. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:93-136,138-164`, `app/chamados/tests/test_resolver.py:601-624`.

Nenhum afrouxamento observado no diff fornecido. Comparação integral dos testes existentes contra a base [nao verificado]. [nao verificado]

O x_5 registra o teste de avisos vermelho no grupo da base e verde isoladamente nas três árvores. A causa dessa diferença permanece [nao verificado]. `app/chamados/tests/test_avisos_resolver.py:385-405`.

### 8. Dinheiro

**Nenhuma mudança demonstrada de minuto, dia ou estado gravado.** Os itens preservam dias, minutos e decisões vigentes, e continuam alimentando as portas existentes. A reconstrução da tabela recebe os mesmos casos, com os mesmos campos de HE. `app/ponto/services/gestao_he.py:299-301,433-435`, `app/ponto/views.py:611-620,671-679`, `app/chamados/services/lista_resolver_lavrada.py:158-180`.

O x_8 sustenta a igualdade das leituras. Igualdade de gravações efetivamente executadas em produção [nao verificado].

### 9. Sobras

**Fila 1 — comentário desatualizado.** A descrição de `CustoTest` ainda declara uma exceção de custo por pessoa na leitura da Gestão de HE, justamente o custo removido e agora proibido pelo teste. `app/chamados/tests/test_resolver.py:593,615-624`.

Nenhuma função ou import órfão identificado nos trechos alterados. `app/ponto/services/gestao_he.py:285-315,426-435`.

**Pendência do pouso:** o x_9 registra 23.356 testes e uma falha, atribuída ao estático `js/contas-setores.js`. O caminho citado existe no template e está sujeito ao selo de publicação. A causa ambiental relatada permanece [nao verificado]. `app/templates/core/config/contas_setores.html:59`, `app/core/tests/test_contract_static_no_manifest.py:102-109`.

Segue para suíte inteira verde, bateria de selos e leitura final do opus. [nao verificado]

## 29/12 15:49 · sessao 4cb9422aab8b · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar conferencia e abrir construtor | onde: CLAUDE.md:239 [nao verificado]

**DIVERGENCIA**

Nenhuma. A volta adicional está expressamente autorizada em x_1_aval.txt:1.

**OBSERVACAO**

1. Construtor — adequado ao escopo e ao teto adicional autorizado. (CLAUDE.md:31-34)
2. Rito — correto, com RED pelo motivo certo, defeitos plantados e volta do meio antes do verificador. (CLAUDE.md:26,150-154)
3. Remontagem — permitida como decisão técnica. Certificar a árvore remontada e fazer os pousos próprios. (.claude/skills/paradas-e-avais/SKILL.md:40-42; app/docs/LEIS.md:135)
4. Suíte antiga — segurar sua execução atende à ordem expressa do aval. (x_1_aval.txt:1) [nao verificado]
5. Novo bloqueio — devolver ao autor do aval. Liberar as peças independentes após conferir as dependências. (x_1_aval.txt:1)
6. Limites preservados — manter as demais decisões pendentes e restringir o construtor aos arquivos autorizados. (CLAUDE.md:31-32; x_3_pedido.md:15-17)
7. O plano cumpre o aval integralmente. A remontagem e as provas são atos técnicos previstos pela lei. (.claude/skills/paradas-e-avais/SKILL.md:40-48)
8. Conferir as duas cascas no teste de front ou demonstrar pelo grafo de includes. (.claude/skills/front-ui/SKILL.md:16)

**NAO VERIFICADO**

- A cópia disponível antecede a peça descrita: a guarda `quadro_novo` e a chamada `configurarQuadro` não aparecem no trecho correspondente. (app/templates/core/config/contas_setores.html:54-69)
- Base 0841b606, suficiência das duas linhas, testes novos, dependências das peças 2–5 e paradas atuais [nao verificado].
- Registro efetivo do aval no repositório e recibos de execução [nao verificado].

**3. O QUE SEGURA O POUSO** [nao verificado]

- Conferência registrada e recibo válido antes do construtor, quando exigível. (CLAUDE.md:239-241)
- Teto respeitado e linha LEI-AKITA no corpo do commit. (x_3_pedido.md:7; CLAUDE.md:63-64) [nao verificado]
- Caso de origem atendido, RED correto e três defeitos plantados detectados. (CLAUDE.md:26,47-49; x_3_pedido.md:42-44)
- Volta do meio verde e verificador sem bloqueio. (CLAUDE.md:150-154,166-171) [nao verificado]
- Encaixe conferido e suíte inteira certificada na árvore que sobe. (.claude/skills/raias-e-pouso/SKILL.md:41-45)
- Bateria de host verde e leitura final independente aprovada, com APROVA-DIFF exigível. (app/docs/CORTES.md:3239,3158-3163)
- Ausência de regressão, entrega obrigatória faltante ou dúvida bloqueante. (CLAUDE.md:166-171)
- Merge e deploy no mesmo ato, seguidos de smoke. (app/docs/LEIS.md:112,135)

## 29/12 15:43 · sessao 8d92866593b7 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: mesma classe sim | decisao: perguntar | bloqueia 1 | fila 5 | onde: app/chamados/services/resolver.py:173

**1. Mesma classe — sim.**

- x_2: “O calendário ainda revela a data da pergunta interna pelo número do chamado comum.” `x_2_leitura_da_pessoa.md:3`.
- x_1: “Meu dia ainda revela informação pela contagem de casos.” `x_1_leitura.md:3`.
- x_3 já havia colocado a dependência dessa data na fila. O laço por classe vale mesmo com arquivos diferentes. `CLAUDE.md:222-226`.

**2. O fato se confirma por leitura do código.**

- Viva: o universo exclui internos próprios, mas `_com_dia` calcula datas sem recorte de visibilidade. O juiz da folha paga classifica os casos antes de separar os vivos. `app/core/views_gestao_campo.py:79-84`, `app/chamados/services/resolver.py:95-102,170-195`.
- O juiz considera perguntas pelo chamado que contém a disputa, independentemente do destino. A competência do fato mais recente determina o pagamento. `app/chamados/juizes.py:2812-2837`.
- Lavrada: a fotografia nasce do mesmo `montar_casos`, grava `folha_paga` e reutiliza essa classificação na separação dos vivos. `app/chamados/services/lista_resolver_lavrada.py:138-170`, `app/chamados/services/resolver_lavrado.py:77,129-136`.
- A data autorizada é corrigida depois da exclusão. Portanto, atravessar o corte entre competências com pagamentos diferentes pode fazer o caso comum desaparecer ou voltar, alterando a contagem. `app/core/views_gestao_campo.py:86-111`, `app/ponto/janelas.py:36-45`, `app/templates/core/_gestao_campo_meu_dia.html:23-29`.
- Reprodução executada [nao verificado].

**3. Segura o pouso — sim.** [nao verificado]

- Dos seis bloqueios do corte, o pertinente é o sigilo do titular: informação interna determina o conteúdo exibido, contrariando o item (3). Os números seguem a classificação da casa. Os outros bloqueios não foram demonstrados neste ponto. `app/docs/CORTES.md:3530-3533`.
- O PRINCIPIO exige reprodução pela porta de produção ou dado real. A dispensa exige demonstrar ausência de produtor nas portas pertinentes. Essa ausência [nao verificado]. Vale “Duvida bloqueia”. `CLAUDE.md:166-172`.
- Hoje são zero supervisores atingidos, zero minutos alterados, com 71 chamados dessa estrutura em 67 pessoas. `x_5_medida.txt:3-5`, `app/docs/CORTES.md:3526`.
- O limite de 10 pessoas reduz o escopo, respeitados os bloqueios vigentes. A medida não libera o sigilo. `CLAUDE.md:250-253`.

**4. Teto esgotado.**

- Redução possível: substituir as linhas 79-81 pelo universo da equipe excluindo o usuário titular. Retirar 87-88 e simplificar 105 para `dia = c['dia_do_fato'] or c['dia']`. `app/core/views_gestao_campo.py:79-105`.
- Os casos próprios sairiam das duas listas e dos totais, permanecendo na Pessoa. Ajustar as expectativas dos testes correspondentes. `app/core/views_gestao_campo.py:111,176-185,224`, `app/core/tests/test_gestao_campo.py:550-573`.
- Essa redução exige decisão do autor do corte: a exceção expressa nos números abrange somente os internos do titular. Alternativa prevista pela lei é encerrar a fatia sem pouso, usando a Pessoa existente. `app/docs/CORTES.md:3530-3533`, `CLAUDE.md:270-281`.

**5. Comboio:** sim, as peças 1 a 4 podem seguir sem alteração, conforme a independência informada em `x_7_fatos.txt:6`. A árvore separada precisa cumprir os portões de pouso. `.claude/skills/raias-e-pouso/SKILL.md:42-46`.

**6.** Não se aplica enquanto o bloqueio permanecer. `CLAUDE.md:171-172`.

## 29/12 15:42 · sessao 95a7de567cdf · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite; opus verificar | onde: app/core/media_protegida.py:107

Construção entregue na cópia, em uma volta. Certificação dos testes [nao verificado]. [nao verificado]

**Teto conferido pelo diff**, incluindo os dois arquivos novos, contados separadamente.

| Categoria | Postas | Tiradas | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 80 | 30 | 110 | 120 |
| Testes | 132 | 8 | 140 | 140 | [nao verificado]

Arquivos novos incluídos na contagem (`app/templates/core/_quadro_neutro.html:1`, `app/core/tests/test_smoke_quadro_neutro.py:1`). Nenhuma pendência de construção identificada.

### Decisões

- **A-1** — Origem consultada pelo modelo, ação e caminho completo na trilha. `app/core/media_protegida.py:117`
- **A-2** — Direito Sistema e anotação de órfãos pela guarda existente. `app/core/media_protegida.py:78`, `:100`, `:121`
- **A-3** — Cinco escritores usam schema, preservam nome e acréscimo e registram o caminho completo. `app/holerite/views.py:662`, `:1657`, `app/relatorios/lote_espelho.py:125`, `app/folha/porta_export.py:1495`, `app/chamados/services/competencia_trancada.py:318`
- **A-4** — Legados sujeitos à mesma consulta. `app/core/media_protegida.py:120`
- **A-5** — Separação entre logs e PDFs de cartões. `app/core/media_protegida.py:65`, `:110`
- **A-6** — Plano e raiz sem origem comprovável. `app/core/media_protegida.py:74`
- **A-7** — Quadro SVG embutido, com captura de erro nas duas cascas. `app/templates/core/_quadro_neutro.html:1`, `app/templates/base.html:89`, `app/templates/base_app.html:81`
- **A-8** — Preservação do `onerror` próprio e recuperação do texto alternativo ao trocar a imagem. `app/templates/core/_quadro_neutro.html:9`, `:18`
- **A-9** — Parcial embutido e contrato HTTP preservado. `app/templates/core/_quadro_neutro.html:1`, `app/core/media_protegida.py:138`
- **A-10** — Diff restrito aos 15 arquivos autorizados no brief.

### RED e mutantes a plantar

**R1 — Escritores.** Em cada linha, retirar `_schema, ` do trecho indicado. Em outro mutante, trocar `log media/%s` por `log/%s` na descrição daquele escritor.

| Trecho antes → depois | Teste que deve derrubar | [nao verificado]
|---|---|
| `LOG_ENVIO, _schema,` → `LOG_ENVIO,` | `test_log_do_envio` — `app/holerite/tests/test_selo_job_envio.py:81` |
| `LOG_JOB, _schema,` → `LOG_JOB,` | `test_log_do_lote` — `app/holerite/tests/test_selo_job_lote.py:74` |
| `LOG_LOTE, _schema,` → `LOG_LOTE,` | `test_log_do_caderno` — `app/relatorios/tests/test_selo_job_lote_espelho.py:168` |
| `LOG_DA_MEDICAO, _schema,` → `LOG_DA_MEDICAO,` | `test_log_da_medicao` — `app/folha/tests/test_porta_sem_beco.py:73` |
| `LOG_DIR, _schema,` → `LOG_DIR,` | `test_MORDE_competencia_grande_vai_para_processo_proprio` — `app/chamados/tests/test_competencia_trancada.py:79` |

Mutante adicional de direito: `autorizado = _direitos(u, direitos)` → `autorizado = True`. Os cinco testes devem falhar pela conta sem direito. `app/core/tests/test_media_protegida.py:20`

**R2 a R5 — Origem e classificação.**

| RED | Trecho antes → depois | Teste | [nao verificado]
|---|---|---|
| R2, origem alheia | `descricao__regex=r'log media/' + re.escape(path) + r'($\|\s\|\))'` → `descricao__contains='log media/'` | `test_pastas_de_sistema` — `app/core/tests/test_media_protegida.py:206` |
| R3, caminho incompleto | `r'($\|\s\|\))'` → `r''` | `test_legado_caminho_inteiro_e_par_da_trilha` — `app/core/tests/test_media_protegida.py:190` |
| R3, par incorreto | Retirar `modelo=consulta[0],` ou `acao=consulta[1],`, separadamente | Mesmo teste — `app/core/tests/test_media_protegida.py:190` |
| R4, plano e raiz | `if consulta and path.endswith('.log') and` → `if consulta is None or path.endswith('.log') and` | `test_pastas_de_sistema` — `app/core/tests/test_media_protegida.py:206` |
| R4, anotação | `_anotar_orfao(u, path)` → `pass`, no ramo de sistema | Mesmo teste — `app/core/tests/test_media_protegida.py:240` |
| R5, pasta inteira | `if pasta == 'cartoes_lote/' and path.endswith('.log'):` → `if pasta == 'cartoes_lote/':` | `test_cartoes_lote` — `app/core/tests/test_media_protegida.py:169` |

**R6 — Navegador.** Todos os mutantes abaixo devem derrubar `test_duas_cascas`, em `app/core/tests/test_smoke_quadro_neutro.py:26`.

- `{% include 'core/_quadro_neutro.html' %}` → linha vazia, em cada casca separadamente. `app/templates/base.html:89`, `app/templates/base_app.html:81`
- `}, true);` → `}, false);` para retirar a captura. `app/templates/core/_quadro_neutro.html:17`
- Retirar o bloco `if (url.origin !== location.origin || ... ) return;` para eliminar o filtro de endereço. `app/templates/core/_quadro_neutro.html:12`
- `else img.alt = alt;` → `else img.alt = texto;` para perder a recuperação do texto alternativo. `app/templates/core/_quadro_neutro.html:24`

Suite, execução do RED e morte dos mutantes reservadas à sessão. Resultados [nao verificado]. [nao verificado]

Perguntas de lei: 0.

## 29/12 15:41 · sessao 167c0fa98edf · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe sim | decisao: encerrar | bloqueia 1 | fila 1 | onde: app/templates/core/config/contas_setores.html:66

**1. Mesma classe.** Incompatibilidade entre versões durante a publicação. Antes: «a página cai com erro 500» (x_2_laudo_anterior.md:6). Agora: «o clique na conta não abre a gaveta» (x_1_leitura.md:5).

**2. Fato confirmado pela leitura.**
- Contas: a guarda da linha 66 impede registrar o clique da linha 200. A página permanece sem gaveta até ser recarregada (contas_setores.html:66-212).
- Setores: mostra o aviso de atualização, sem quadro (contas_setores.html:43-46).
- Atividades: segue pelo caminho independente da guarda, com funcionamento no intervalo [nao verificado] (contas_setores.html:47-48).

**3. Segura o pouso.** [nao verificado]
- No ar: a gaveta tem clique registrado (x_6_tela.patch, versão anterior de contas_setores.html:154).
- Antes da volta: erro 500. Depois: lista visível, gaveta indisponível. Houve melhora durante o intervalo (x_7_fatos.txt:5).
- A referência para regressão criada pela volta é a peça imediatamente anterior. Por esse critério, não houve piora funcional demonstrada (CLAUDE.md:167-168).
- Contudo, permanece indisponível uma entrega obrigatória, a gaveta. O PRINCÍPIO também bloqueia por esse motivo (app/docs/CORTES.md:3236; CLAUDE.md:168).
- A reprodução por porta de produção ou dado real exigida para provar o bug está [nao verificado]. A ausência de produtor também. «Duvida bloqueia» (CLAUDE.md:169-171).
- Impacto: duas contas fizeram 65 aberturas, intervalo de 14–17 segundos, nenhuma gravação errada. Quantas seriam atingidas [nao verificado] (x_7_fatos.txt:3-5).

**4. Teto esgotado.** A volta adicional foi consumida. Cabe reduzir ao que efetivamente possa pousar sem bloqueio ou encerrar esta peça (x_7_fatos.txt:2,7; CLAUDE.md:231-235,277-281).
Nenhuma redução suficiente foi demonstrada. Avisar antes do pouso não garante a eliminação do defeito. O merge seguido imediatamente do deploy já é a regra vigente (app/docs/LEIS.md:135).

**5. Fila 1 desta leitura.** Dono: verificação das trocas parciais com o código antigo (app/core/views_contas_setores.py:423). O bloqueio permanece registrado.

**6. Cura mínima.** Duas linhas de produto substituídas: permitir a inicialização de Contas na linha 66 e emitir `configurarQuadro` somente para Setores na linha 69. Suficiência por execução [nao verificado] (contas_setores.html:66-69).

**DECIDIDO PELA LEI 7b: encerrar | contestável** (CLAUDE.md:234-235,277-281).

## 29/12 15:39 · sessao d5f70c2e7cf1 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit ac1a481a5157f7e9e4db95a4b6334dabd9b21b88 | proximo: devolver Meu dia para corrigir o recorte da folha paga | onde: app/chamados/services/resolver.py:173

**B1 — Meu dia ainda revela informação pela contagem de casos.**

- A data é corrigida depois de a fila excluir os chamados de competência paga. Essa exclusão usa o juiz sem recorte de visibilidade. `app/core/views_gestao_campo.py:82-105`, `app/chamados/services/resolver.py:98-194`.
- Reprodução prevista na fixture existente: marcar dezembro como pago e janeiro como não pago, manter `self.pergunta_credito` destinada ao chamado interno e variar sua data entre 20/12 e 21/12. Abrir `/webview/gestao-campo/` como titular a cada alteração. O Pedido desaparece ou reaparece na contagem. `app/core/tests/test_gestao_campo.py:320-335`, `app/chamados/juizes.py:2813-2837`, `app/ponto/janelas.py:36-45`.
- A fotografia também herda essa classificação. `app/chamados/services/lista_resolver_lavrada.py:138-170`, `app/chamados/services/resolver_lavrado.py:77,136`.
- Teste que falharia: ampliar R5/R6 para comparar casos e contagens entre competências com pagamentos diferentes, tanto na leitura viva quanto na lavrada. O teste atual varia somente 03/01 e 04/01. `app/core/tests/test_gestao_campo.py:566-573`.

**Demais conferências**

1. O B1 de x_2 está fechado nas três grades da Pessoa, inclusive pela entrada originada de Meu dia. O calendário projeta somente data, status e falta. Os números restantes pertencem aos casos e históricos autorizados. `app/core/urls.py:27-30`, `app/core/views_gestao_campo.py:224-247`, `app/templates/core/_gestao_campo_pessoa.html:14,39-48`.

2. O comportamento padrão de `contexto_calendario` foi preservado, inclusive os números no calendário administrativo. `app/colaboradores/services/calendario.py:686-735`, `app/templates/colaboradores/partials/_calendario_grade.html:121`. Chamadores de produto sem o parâmetro:

   - Perfil — `app/colaboradores/views.py:2287`.
   - Gaveta — `app/colaboradores/services/drawer.py:142`.
   - Oferta de Resolver dia — `app/colaboradores/services/calendario.py:368`.
   - Feriado — `app/ponto/views.py:3754`.
   - Veredito — `app/ponto/services/veredito_celula.py:549`.
   - Relatório de furos — `app/relatorios/furos.py:184`.

3. Na janela merge–recarga, as referências a Pessoa e Postos nas páginas anteriores estão protegidas pelo `url ... as`. Os includes novos dependem dos respectivos contextos. Nenhum caminho adicional de exceção identificado nessa leitura. `app/templates/core/gestao_campo.html:7-22,29-38`. Execução com o código anterior [nao verificado].

4. A leitura única preserva os conjuntos usados no cálculo da data e a ordenação por posto, pessoa e chamado. As duas contagens continuam derivadas das listas. Persiste o B1 acima. `app/core/views_gestao_campo.py:87-111`.

5. Em x_4, p10a/p10b sobrevivem de forma compatível com a retirada do número da grade. A cobertura substituta verifica a ausência do número e a igualdade do calendário. O motivo exato das falhas dos mutantes [nao verificado]. `app/core/tests/test_gestao_campo.py:399-425`.

**Fila (5)**

- Calendário — consultas por dia e entrada, mantida de x_2 [nao verificado].
- Pessoa — rótulo de andamento e indicação de feriado. `app/ponto/status_dia.py:294`, `app/colaboradores/services/calendario.py:1024`.
- Chamados — perguntas de conversa omitidas. `app/chamados/juizes.py:2712`.
- Testes Pessoa — ampliar perda de posto nas quatro portas, ausência de escala, telefone e dia futuro. `app/core/tests/test_gestao_campo.py:350-381`.
- Testes Meu dia — conferir a leitura única diretamente, além do teto global de consultas. `app/core/tests/test_gestao_campo.py:606-618`.

Identidade Git da cópia, reprodução executada e ocorrência em produção [nao verificado]. Bateria, leitura final e pouso permanecem posteriores. [nao verificado]

## 29/12 15:37 · sessao 617da00befce · O280 · leitura · origem=Code

RESUMO: achado | fatias 13, produto 2010 linhas, teste 1950 linhas, voltas 22 | recomendacao: Fechar os casos pela regra antes de preparar a troca | proximo: juntar o papel | onde: app/docs/BACKLOG.md:1784

Os tamanhos e as voltas são estimados. [nao verificado]

## CORREÇÕES

- Regra 63 do item (2). A primeira leitura registra ausência de caso para o par de zero ou um minuto. Existem os casos A13 e A14. A prova de que a marca fica sobrando ainda precisa ser completada. `app/ponto/tests/test_o280_bateria_da_lei.py:2465-2519,4193-4220`

Os demais números da primeira leitura são mantidos.

## (5) O desenho

O destino é um calculador que recebe o dia, o turno, a pausa e a folga já julgados. Aplica a régua e entrega o dinheiro. `CLAUDE.md:11-16,39-45`

Para as referências abaixo:

- `C/` = `app/ponto/calculador/`
- `M` = `app/ponto/motor_calculo_v2.py`
- `J` = `app/core/juizes.py`
- `S/` = `app/ponto/services/`
- `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`
- `BL` = `app/docs/BACKLOG.md`

### 5.1 Onde o calculador ainda julga sozinho

| Lugar | O que ainda decide | Quem deve responder |
|---|---|---|
| `C/nucleo.py:140-236` | Monta pares pela sequência das batidas. Usa distância, ponto médio e data civil para escolher turno, pausa e dia. | Juízes de turno, períodos, intervalo e dia da jornada. `J:217,222,225,246,252,1224` |
| `C/nucleo.py:117-136` | Mesmo recebendo pares prontos, transforma o vão entre dois pares do dia em pausa. | `intervalos_do_turno` e `periodos_do_dia`. `J:217,225` |
| `C/periodo.py:750-771` | Decide qual cópia do par vale e a inclusão de pausa na borda. | Juiz dos períodos e juiz do intervalo. `J:217,225,1224` |
| `C/regras.py:276-288` | Decide pela proximidade se uma saída pertence à pausa. | Juiz de ocupação dos marcos. `J:223` |
| `C/alimentacao.py:508-548,607-624` | Completa por conta própria a resposta ausente sobre vínculo e dia de trabalho. | `vinculo_do_dia`, `eh_dia_trabalho` e `fatos_do_dia`. `J:193-196,1343` |
| `C/regras.py:481,518-522` | Deduz a folga quando falta resposta da autoridade. | `eh_dia_trabalho` e `folga_lancada_do_dia`. `J:193,213` |
| `C/regras.py:418-450,801-813` | Escolhe o tratamento da folga e do feriado a partir do regime e da escala. | Juízes do feriado, do vínculo e do dia. `J:196-197,323,1343` |
| `C/alimentacao.py:649-655` | Repete parte dessa escolha na alimentação avulsa. | Os mesmos juízes do dia e do feriado. `J:196-197` |

O registro específico do juiz que responde se a escala está certa ficou **NÃO VERIFICADO**.

Há duas partes do desenho que já estão corretas por leitura:

- O calculador recebe o mapa do dia da jornada e recusa calcular quando falta esse dia. Ainda recebe o mapa do v2. `C/alimentacao.py:96-106`, `C/periodo.py:616-620`
- A indenização de intervalo é uma conta legítima do calculador. A existência e a duração da pausa precisam chegar julgadas. Hoje há dois corpos dessa conta. `C/periodo.py:196-210,308-333`, `C/regras.py:845-895`

### 5.2 Quem já usa o código novo

Foram localizados **17 arquivos importadores diretos**, com 25 pontos de importação fora do calculador e dos testes. O uso efetivo em produção fica [nao verificado]. [nao verificado]

**Caminhos de produto**

| Importador | O que usa | Chega ao dinheiro? |
|---|---|---|
| `app/chamados/juizes.py:2241-2265` | Motivo pelo qual a pontualidade não é julgada. | Não. Explicação do chamado. |
| `app/ponto/janela_he.py:203-227` | Períodos do resultado para mostrar o recorte da HE. | Testemunha visual. |
| `S/esmeril_espelho.py:194-222` | Conferência dos dados produzidos pelo motor. | Auditoria. |
| `S/fechamento.py:346-348,1001-1002,1078-1079,1241-1265` | Conferência dos dados e partição da folga trabalhada. | **Sim.** A partição já entra no fechamento pago. |
| `S/fechamento.py:1525-1556` | Alimentação e cálculo das rubricas do oráculo. | Grava a versão lateral. |
| `S/espelho.py:1190-1234` | Conferência dos períodos e dados do motor. | Testemunha da folha. |
| `app/colaboradores/services/feriado_do_posto.py:420-426,447,489-490` | Regra da dobra de feriado por ciclo. | Prévia em transação desfeita. |
| `app/folha/porta_export.py:68-114,726-733` | Períodos para confronto entre espelho e DiaPago. | Testemunha do TXT. A divergência é publicada fora do total de falhas. |

**Instrumentos e comandos**

Os dez importadores seguintes completam a lista.

| Arquivo | O que pega | Chega ao dinheiro? |
|---|---|---|
| `app/ponto/management/commands/aplicar_09_corte_b.py:138,172,190,230` | Conferência dos dados do motor. | Pode gravar pelo modo de aplicação. |
| `app/ponto/management/commands/diff_reclassificar_partido.py:131,143,194,255` | Períodos. | Pode gravar pelo modo de aplicação. |
| `app/ponto/management/commands/desvio_o68b.py:69,84,94,192` | Períodos. | Tem caminho de restauração. |
| `app/ponto/management/commands/e6_oraculo.py:43,155-166,292` | Núcleo antigo de sequência. | Medida. |
| `app/ponto/management/commands/plano_b_no_dinheiro.py:59,85,109-110` | Períodos do resultado. | Ensaio desfeito. |
| `app/ponto/management/commands/folga_que_sumiu.py:42,60,69-70` | Dados do cálculo. | Ensaio. |
| `app/ponto/management/commands/diff_espelho_alimentacao.py:33,52-59` | Conferência dos dados. | Medida. |
| `app/relatorios/management/commands/diff_extrato_parcial.py:22,65-77` | Conferência dos dados. | Medida. |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:26,37,60` | Períodos. | Auditoria agendada. `app/config/crons.py:666` |
| `app/ponto/management/commands/diff_calculador.py:70-73,344` | Núcleo, regras, períodos e alimentação. | Medida de impacto. |

### 5.3 O que o novo pega emprestado do v2

Há cinco pontos de importação direta. `C/regras.py:35-36,340,526,957`, `C/periodo.py:160`

Os destinos abaixo são propostas de desenho.

| Empréstimo | Destino na troca |
|---|---|
| `minutos_noturnos`, `minutos_noturnos_dos_intervalos`, `he_noturna`, `noturna_no_trabalhado` e fator da hora noturna. `M:46,82,121,442,829` | **Mudam de casa.** Uma conta comum, incluindo a cura da prorrogação e do recorte longo. |
| Tolerâncias de HE e de intrajornada. `M:51,69` | **Mudam de casa.** Conservam a lei e passam a ler o cadastro aplicável. |
| `_cadastro_nao_descreve`, `aplicar_tolerancia` e `_aplicar_teto_pontualidade`. `M:1220,2356-2435` | **Mudam de casa.** A regra de pontualidade precisa de uma autoridade comum. O registro atual está em `J:226`. |
| `CICLOS_FERIADO_SIMPLES`, `_feriado_dobra_no_dia`, `eh_feriado`. `M:1028-1048,1087-1098,4118` | **Mudam de casa.** Ficam a regra do ciclo e a autoridade do feriado. |
| `_folga_pelo_dia_previsto`. `M:1067`, `C/regras.py:481,519` | **Some** do calculador quando a folga chegar julgada. |
| `_intra_real`. `M:2317-2337`, `C/periodo.py:770` | **Muda de casa.** Soma a duração da pausa entregue. |
| `_trabalhado_da_base_da_he`. `M:293`, `C/periodo.py:792` | **Muda de casa.** Conserva a leitura da base da HE. |
| Identidade das classes `Motor12x36` e `MotorIntermitente`. `C/regras.py:616-641` | **Some** como critério de decisão. O regime chega declarado. |
| Tipo `PeriodoCalculo`. `M:208`, `C/regras.py:402` | **Muda de casa.** Torna-se um contrato de dados compartilhado pelos leitores. |

**Empréstimos indiretos**

| Caminho | Destino |
|---|---|
| Alimentação → `core/regua_cct.py` → fábrica `get_motor`. `C/alimentacao.py:489`, `app/core/regua_cct.py:480-529` | **Fica** a resolução da CCT. Some a criação de um motor v2 para descobrir a régua. |
| Pontualidade → `escala/regua_defesa.py` → ocupação dos marcos → constantes e comparador do v2. `C/regras.py:231,276`, `app/escala/regua_defesa.py:457-493`, `app/escala/utils.py:300-307,400-441,636-641` | **Fica** o juiz dos marcos. As constantes e o comparador mudam de casa. |
| Alimentação → `dia_pago.dobra_da_folga_feriado` → `dobra_sem_o_suprimido`. `C/alimentacao.py:401,409`, `S/dia_pago.py:126-145`, `M:788` | **Muda de casa** a conta comum da dobra. |
| Fechamento e espelho → `apurar_por_fatia` → resultado do v2 → calculador. `S/fechamento.py:227,346,1243,1525-1531`, `S/espelho.py:1224-1234` | **Ficam** os fatos e a divisão por vínculo. Some a necessidade de calcular dinheiro pelo v2 para alimentar o novo. |
| Dados do resultado e carimbos do motor. `C/nucleo.py:303-385,391-458`, `C/alimentacao.py:35-39,96-195,297-348,574-584`, `C/periodo.py:750-820` | **Ficam** os contratos de dados. Mudam de origem os fatos. Somem as rubricas prontas do v2 como entrada da nova conta. |

O próprio registro do juiz do valor do período ainda aponta para o motor antigo. A troca precisa transferir essa autoridade no corte único. `J:1225`

## (6) O caminho

### 6.1 Fatias, ordem e tamanho

Proposta de 13 fatias. A troca do dinheiro ocorre na última. Cada anterior entrega uma parte completa do calculador ou de sua prova. `BL:1784,1795`

| Fatia e entrega | Depende de | Produto | Teste | Voltas | Se parar ali | [nao verificado]
|---|---|---:|---:|---:|---|
| 1. Completar a matriz pela regra e escrever os casos com resposta conhecida. `BL:1786,1795` | Mapa reunido | 0 | 180 | 1 | Bateria ampliada. |
| 2. Receber dia e períodos dos juízes, incluindo a eliminação da herança de seis horas. Lugares 298–301, 306 e 309. `M:595,1050,2835-2864` | 1 | 220 | 160 | 2 | Alimentação do dia preparada. |
| 3. Receber pausa e janela de HE já julgadas, incluindo entrada antecipada e cauda. `M:1946-2100,2194-2257` | 2 | 150 | 140 | 2 | Limites do trabalho e da HE disponíveis. |
| 4. Entregar vínculo, régua e feriados por dia, carregados previamente. O300 e O284-B. `BL:1792,1808`, `C/alimentacao.py:489-506` | 2 | 140 | 100 | 1 | Cadastro alimentado por vigência. |
| 5. Fechar pontualidade, duplicatas, créditos e tolerância diária. Lugares 304.1–304.5 e 305. `BL:1812,1824`, `C/regras.py:185-303` | 2–4 | 180 | 140 | 2 | Conta das duas pontas pronta. |
| 6. Unificar a conta da intrajornada, inclusive dia misto, pausa fixa e pausa suprimida. `C/periodo.py:308-333`, `C/regras.py:845-895` | 3–4 | 120 | 120 | 1 | Uma conta de intrajornada. |
| 7. Consolidar noturno, prorrogação e HE noturna. `BL:1135,1141` | 3–4 | 150 | 130 | 2 | Conta noturna completa. |
| 8. Completar HE diária, degrau cadastral, folga e feriado. `BL:1784`, `C/regras.py:899-968` | 4,6,7 | 180 | 130 | 2 | Rubricas diárias prontas. |
| 9. Completar excedente semanal, DSR e banco de horas. `M:3043-3120,3625-3653,3909-3990` | 4,8 | 220 | 150 | 2 | Ajustes da competência próprios. |
| 10. Lavrar dias sem pares, falta, abono e crédito parcial. `BL:1043,2116`, `S/dia_pago.py:280-350` | 2,5,8,9 | 150 | 120 | 2 | Dia coberto também tem lavratura. |
| 11. Compor as fatias do fechamento e os períodos órfãos pela autoridade do dia. Lugares 334,338,339. `S/fechamento.py:167,654,1048-1098` | 2,4,9,10 | 240 | 150 | 2 | Fechamento novo completo. |
| 12. Completar o instrumento de impacto e provar os leitores, incluindo TXT e rescisão. `app/ponto/management/commands/diff_calculador.py:81-115`, `app/folha/export.py:454-530` | 11 | 100 | 100 | 1 | Instrumento e leitores preparados. |
| 13. Fechar o esmeril, reapontar testes antigos e fazer a troca única de autoridade. `BL:1784,1795`, `app/docs/RELATO-ARQUIVO.md:1234-1238` | Todas, portão e `!` | 160 | 330 | 2 | Motor novo pagando. |
| **Total estimado** | | **2010** | **1950** | **22** | |

Até a fatia 12, o v2 continua sendo o escritor do dinheiro pago. Mudanças em funções compartilhadas exigem prova dos leitores que já as consomem. `BL:1784`, `CLAUDE.md:15-16`

**Como estimei.** Usei o tamanho dos corpos existentes, o número de regras afetadas, as novas entradas necessárias e os testes que precisam mudar de endereço. Para I25, o relato registra 51 testes mapeados e 33 guardas vivas. Uma volta representa uma tentativa de completar a fatia com sua prova. Os números são estimados, sem construção ou medição. `app/docs/RELATO-ARQUIVO.md:1234-1238`, `CLAUDE.md:150-154`

**Destino dos 26 abertos da primeira leitura**

| Abertos | Fatia ou destino |
|---|---|
| I19 | 1. Conferir o lastro das regras existentes. `app/docs/RELATO-ARQUIVO.md:762-765` |
| I16b, B27, V3-RETOMA-PERIODOS-DA-CELULA | 2. Teto do período, ordem das batidas e períodos da autoridade. `BL:1133,1824`, `B:2290-2320,5335` |
| I28 | 3. Janela e autorização da HE. `B:5223-5252` |
| O300, V3-RETOMA-FILA, O284-B | 4, 7, 8 e 11. Cadastro, regimes e eliminação das consultas repetidas. `BL:1145,1792,1808` |
| I17, O304, O316 | 2 e 5. Teto diário, duplicata e prova do par. `BL:1812,1824` |
| V3-HE-NOTURNA-POR-PECA, V3-NOTURNO-RECORTE-LONGO | 7. `BL:1135,1141` |
| V3-ALIMENTACAO-VAZIA, V3-LAVRAR-ATRASO-CREDITO | 10. `BL:1043,2116` |
| V3-AUTORIDADE2-DIVERGE, O-DIA-PAGO S5 | 11 e 12. Autoridade única e dinheiro completo. `BL:1304,2115` |
| I25 | 13. Reapontar ou retirar os testes dos corpos aposentados. `app/docs/RELATO-ARQUIVO.md:1234-1238` |
| O280, O287, V3-RETOMA, V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO | Acompanham as fatias e fecham na 13. `BL:1132,1784,1786,1795` |
| GESTAO-HE-FATIA-2-LOTE-E-LIMITE, HE-OCORRENCIA-COMO-LINHA, LOTE-ATRASO-ADMITIDO | Fora. São trabalhos posteriores ou próprios de gestão de HE. `BL:1467,1469,1482` |
| APOSENTA-ORACULO-1112-1645 | Fora. Aguarda corte próprio. `BL:2977` |

Assim, os 15 lugares que exigem trabalho explícito no item (4) ficam nas fatias 2, 5 e 11. Os outros dois, 302 e 303, saem pela alimentação da fatia 4. `app/docs/CORTES.md:3664`, `C/periodo.py:515-522`

### 6.2 Impacto por rubrica, uma vez

- **Onde:** na sombra, com a versão candidata completa. Existe `bin/sombra.sh:4-17`. A comparação fica fora da validação do motor. `CLAUDE.md:50-60`
- **Ferramenta:** `app/ponto/management/commands/diff_calculador.py:26-61`. Ela já compara rubricas, porém exclui parte dos ajustes mensais, competências guardadas e pessoas sem fechamento. A fatia 12 completa essa cobertura antes da rodada única. `app/ponto/management/commands/diff_calculador.py:81-115`
- **Competências:** todas as atingidas que estiverem abertas na data da troca. Há registro das competências 11 e 12/2026 e 01/2027. A condição atual de entrega de cada empresa está [nao verificado]. `app/docs/CORTES.md:1436-1445`
- **Entrega:** diferença individual por rubrica, em minutos, com valores anterior e novo e dono da divergência. O instrumento de classificação já existe em `app/ponto/management/commands/e6_oraculo.py:54-116,195-213`.
- **Dono:** ESTRUTURA fica com o código. CADASTRO e BATIDA vão à lista do DP ou administrador responsável. `app/docs/LEIS.md:124`

A regra e as propriedades certificam o cálculo. A rodada única informa quem muda de valor e quanto. `CLAUDE.md:39-60`

### 6.3 O que já roda em silêncio

Desde a competência 10/2026, o fechamento tenta gravar dois conjuntos de dinheiro diário, nas versões `motor` e `oraculo`. A escrita lateral tem transação própria e registro de falha. `S/fechamento.py:1501-1569`

**O que o oráculo calcula hoje**

- Horas trabalhadas, HE50, HE100, dobra, parcelas noturnas, intrajornada, folga, atraso e antecipada. `C/regras.py:529-548`
- Recebe do motor antigo os períodos, o dia, as bases de HE e as pausas julgadas. `C/alimentacao.py:350-362,553-584`
- Recebe do fechamento falta, abono, previsto, realizado, órfãos e ajustes de DSR e banco. `S/fechamento.py:1527-1554`

**O que falta**

Receber os fatos sem passar pela conta do v2. Produzir a conta semanal e mensal. Cobrir os dias sem pares. Publicar um fechamento completo pela nova autoridade. `C/regras.py:554-564`, `BL:1304,2116`

**Quem o lê**

| Leitor | Uso |
|---|---|
| `app/ponto/management/commands/recalcular_fechamento.py:60,81-92,202,227` | Fotografa as duas versões. |
| `app/ponto/management/commands/lavrar_dias_pagos.py:52,125,142-144` | Aceita a versão como opção. |
| `app/chamados/services/foto_e4b.py:300` | Fotografa as linhas de DiaPago, incluindo a lateral. |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:56-79` | Consulta as versões para apuração de furos. |

Os leitores ordinários do dinheiro usam por padrão a versão `motor`. `S/dia_pago.py:621,764,836,917`

Uma falha do oráculo pode afetar o registro de completude da lavratura. `S/fechamento.py:1567-1580`

**Convivência com APOSENTA-ORACULO**

Existem o oráculo antigo de sequência de batidas, E6, e a versão lateral que o fechamento grava com rubricas. `app/ponto/management/commands/e6_oraculo.py:155-163`, `S/fechamento.py:1527-1547`

A contradição escrita é que `app/docs/BACKLOG.md:2569` manda retirar a versão `oraculo`, enquanto `app/docs/RELATO.md:8502` registra a sua conservação.

A aposentadoria permanece sem vez, esperando o corte próprio. `BL:2977`, `app/docs/CORTES.md:3664`

### 6.4 Como voltar no mesmo dia

A troca deve ter uma versão identificável do escritor e uma fronteira por competência e empresa. O modelo já dispõe de versão e carimbos de lavratura. `app/ponto/models.py:308-328`

O retorno proposto é:

1. Reverter o commit que transfere a autoridade. `CLAUDE.md:174` [nao verificado]
2. Regravar pelo v2 somente as competências atingidas e ainda não entregues, usando os fatos vigentes. `S/fechamento.py:575-592,1906-1927`
3. Conferir as rubricas e a integridade das competências entregues pela fotografia anterior e pelos hashes. `.claude/skills/dinheiro-e-exportacao/SKILL.md:19-44`

Existem instrumentos de fotografia e restauração de fechamento mensal e diário. Foram feitos para um recorte anterior. Precisam da delimitação da troca. `bin/snapshot_o263_comp10.py:92-155`, `bin/restore_o263_comp10.py:122-192`

Um retorno dedicado ao motor novo, pronto e provado, está **NÃO VERIFICADO**.

### 6.5 O portão

| Exigência | Situação |
|---|---|
| Bateria pela regra verde | [nao verificado]. `CLAUDE.md:50-60` | [nao verificado]
| Partes somam o total, idempotência, ordem independente, previsto independente do realizado e leitores com o mesmo número | Obrigatórias. `CLAUDE.md:39-45`, `B:5466-5614` |
| Zero item aberto da O287 | Obrigatório. `BL:1795` |
| Esmeril independente publicado | Obrigatório. `BL:1795` | [nao verificado]
| `!` do dono do sistema | Obrigatório no fim. `BL:1784,1795` |

**Casos ainda faltantes**

A tabela do item (2) tem 17 linhas marcadas como sem caso. São as regras 5, 25, 32, 37, 41, 44, 50–57, 59, 60 e 63. Fonte: x_2, item (2).

Com a correção da regra 63, ficam **16 regras sem caso específico localizado e uma com cobertura parcial**. `B:2465-2519,4193-4220`

Há ainda casos existentes com falha esperada, incluindo I16b, B27 e I28. O número total de testes necessários para deixar a bateria verde está [nao verificado]. `B:2290-2320,5223-5252,5282-5335` [nao verificado]

### 6.6 Recomendação única

Fechar os casos pela regra antes de preparar a troca. O caminho estimado tem **13 fatias, 2010 linhas de produto, 1950 de teste e 22 voltas**. O primeiro passo é juntar este papel à primeira leitura e completar a matriz pela lei existente. `BL:1784-1786,1795` [nao verificado]

## FORA:

- Os seis lugares restantes do contrato 20 continuam com seus donos anteriores, aguardando corte. O placar permanece 19/20. `app/docs/CORTES.md:3664`
- A aposentadoria do oráculo, os trabalhos posteriores de gestão de HE e qualquer lei nova. `BL:1467,1469,1482,2977`, `CLAUDE.md:74-76`
- Registro do mapa nos arquivos definitivos, construção, execução de testes e medida de impacto. Limite literal de x_1. [nao verificado]

## PERDIDO:

- Matriz original de outubro e catálogo completo do esmeril. `app/docs/RELATO-ARQUIVO.md:762-790,853`
- Mapa original dos 51 testes de I25. `app/docs/RELATO-ARQUIVO.md:1234-1238`
- Instrumento original de comparação e respectivos laudos de impacto. `app/docs/RELATO-ARQUIVO.md:1190-1200,1390`

Permanece a lista de arquivos perdidos da primeira leitura. A recuperação desses originais está [nao verificado].

## 29/12 15:37 · sessao 6d03946cf787 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 0841b60641f5ec683e4bd37fa1489795f2dd8220 | proximo: corrigir guarda de Contas | onde: app/templates/core/config/contas_setores.html:66

**Bloqueio 1 — Contas fica sem interação após a recarga do servidor.**

- Reprodução: entrar em `/configuracoes/contas-setores/?aba=contas` durante o intervalo, aguardar a recarga do servidor e clicar numa conta sem recarregar o navegador. A gaveta não abre, pois a guarda suprimiu o registro do evento de clique (`contas_setores.html:66`, `contas_setores.html:200`).
- Falharia `test_R9_U9_compara_e_recarrega_nas_duas_cascas` com a abertura inicial durante o intervalo, na espera pela gaveta (`app/core/tests/test_smoke_contas_setores.py:103`). Execução [nao verificado].

**Demais conferências**

- A guarda protege a inclusão do quadro e o carregamento do estático (`contas_setores.html:42`, `contas_setores.html:59`).
- Após nova abertura da página, a rota com parâmetro `x` é reversível e a guarda volta a ser verdadeira (`app/core/urls.py:50`).
- O teste novo simula a ausência da rota e do estático, cobrindo dois GETs completos (`app/core/tests/test_contas_setores_sombra.py:265`). A prova fornecida registra 58 testes verdes e três mutações detectadas (`x_3_provas.txt:1`, `x_3_provas.txt:4`).
- As conferências antigas foram preservadas nas reorganizações apresentadas (`x_2_o_que_mudou.patch` [nao verificado] quanto à execução).
- A volta ocupa seis linhas adicionadas e três removidas de produto, dentro do aval. O comportamento aprovado da gaveta exige a correção acima (`contas_setores.html:42`, `contas_setores.html:66`).

**Fila 1 — dono: verificação.** Confirmar as trocas parciais com o código velho efetivo. O GET HTMX de Setores possui renderização direta do fragmento na cópia atual (`app/core/views_contas_setores.py:423`). Sua existência e compatibilidade na versão anterior estão [nao verificado].

## 29/12 15:37 · sessao c8f0883b1164 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 9937d3d37424f71659fb7486bdfeb6d1177f44b1 | proximo: junção | onde: app/templates/core/gestao_campo.html:30

1. **Intervalo:** a rota ausente é protegida pelo `{% url ... as posto_url %}`. A volta não introduz dependência de contexto, filtro, etiqueta ou inclusão. Nenhum caminho de exceção adicional identificado. `app/templates/core/gestao_campo.html:30-31`. A compatibilidade integral com o código velho permanece [nao verificado].
2. **Após a recarga:** cada linha contém um posto persistido com chave primária inteira, compatível com a rota de detalhe. Nenhum caminho identificado para endereço vazio. `app/core/views_supervisao_campo.py:19-48`, `app/core/urls.py:26`.
3. **Legibilidade:** sem endereço, o cartão fica sem `href`, preservando nome, empresa, praça, município e contagens. `app/templates/core/gestao_campo.html:31-34`.
4. **Teste:** simula a ausência da rota mediante `patch`. A prova fornecida registra 13 testes verdes e um erro quando retirada a proteção. A navegação normal também possui teste próprio. `app/core/tests/test_gestao_campo.py:181-187,273-283`, `x_3_provas.txt:9-10`.
5. **Aval:** duas linhas de produto em Postos, mais oito linhas de proteção identificáveis no quadro, totalizando dez. O patch de Postos preserva o conteúdo aprovado. A confirmação do total pelo diff conjunto permanece [nao verificado]. `app/templates/core/gestao_campo.html:30-31`, `app/templates/core/config/contas_setores.html:42-46,50,59,66,238`.

**Fila sem bloqueio**

- Dono: testes. Esclarecer as duas falhas de asserção da janela Postos, que registrou zero exceções. `x_3_provas.txt:5`. [nao verificado]
- Dono: integração. Confirmar o orçamento conjunto e a preservação integral do aprovado pelo diff completo do quadro. [nao verificado].

Nenhuma sequência reproduzível de bloqueio identificada nesta leitura. O hash informado não pôde ser confirmado por metadados Git da cópia. [nao verificado].

## 29/12 15:36 · sessao a80371897c27 · - · - · origem=Ronald (tmux)

## Item (5).2 — Importadores

Foram encontrados 17 arquivos externos ao calculador e aos testes, com 25 pontos de importação. Uso efetivo em produção [nao verificado]. [nao verificado]

| Arquivo | O que recebe | Chega ao dinheiro? |
|---|---|---|
| `app/chamados/juizes.py:2241-2265` | Regimes que julgam pontualidade. | Frase da tela. |
| `app/ponto/janela_he.py:210-227` | Períodos e carimbos da janela de HE. | Exibição do recorte. |
| `app/ponto/services/esmeril_espelho.py:194-222` | Conferência da alimentação do motor. | Auditoria. |
| `app/ponto/services/fechamento.py:346-348,1001-1002,1078-1079` | Conferência da alimentação do motor. | Sim. |
| `app/ponto/services/fechamento.py:1241-1265` | Partição da folga trabalhada. | Sim, diretamente. |
| `app/ponto/services/fechamento.py:1525-1556` | Alimentação e rubricas do calculador. | Lavra paralela. |
| `app/ponto/services/espelho.py:1190-1234` | Conferência da alimentação. | Testemunha da folha. |
| `app/colaboradores/services/feriado_do_posto.py:447,489-490` | Regra de dobra do feriado. | Prévia sem apuração. |
| `app/folha/porta_export.py:68-114,726-733` | Conferência dos períodos contra dias pagos. | Testemunha do TXT. Seu contador está fora das falhas que travam. |

Comandos em `app/ponto/management/commands/`:

| Arquivo | Importado | Efeito |
|---|---|---|
| `aplicar_09_corte_b.py:138,172,190,230` | `exige_memos` | Pode gravar, sujeito à guarda. |
| `diff_reclassificar_partido.py:45-49,78,131,143,194,255-256` | `periodos_do_resultado` | Pode gravar, sujeito à guarda. |
| `desvio_o68b.py:47,69,84,94,192` | `periodos_do_resultado` | Ensaio e restauração. |
| `e6_oraculo.py:43,155-166,292` | `Veredito`, `minutos_do_oraculo` | Conferência por batida crua. |
| `plano_b_no_dinheiro.py:59,85,109-110` | `periodos_do_resultado` | Ensaio desfeito. |
| `folga_que_sumiu.py:42,60,69-70` | `periodos_do_resultado` | Ensaio desfeito. |
| `diff_espelho_alimentacao.py:33,52-59` | `exige_memos` | Comparação. |
| `vigiar_motor_autoridade.py:26,37,60` | `periodos_do_resultado` | Auditoria agendada em `app/config/crons.py:666`. |
| `diff_calculador.py:27,70-73,344` | Regras, partição FT, núcleo, períodos, alimentação. | Comparação por rubrica. |

Também `app/relatorios/management/commands/diff_extrato_parcial.py:22,65-77` importa `exige_memos` para comparação.

## Item (6).3 — Oráculo

A partir da competência 10/2026, após lavrar o motor, o fechamento tenta lavrar `DiaPago` versão `oraculo` em transação separada. A falha fica registrada e pode afetar o sinal de lavratura completa. `app/ponto/services/fechamento.py:1522-1569,1577-1580`.

Calcula trabalho, extras, dobra, noturno, parcelas noturnas das extras, intra, folga, atraso e antecipada. Usa períodos, pausas, dia e recortes fornecidos pelo v2. Recebe faltas, créditos, abonos, previsto, realizado, órfãos, furos, reflexo do DSR e banco do fechamento. `app/ponto/calculador/regras.py:529-564`, `app/ponto/calculador/alimentacao.py:350-362,553-584`, `app/ponto/services/fechamento.py:1539-1554`.

A lavra silenciosa chama `regras.do_dia`. O caminho de releitura por período ainda não tem chamador externo aos testes localizado. Falta integrar esse caminho, completar sua alimentação pelos juízes e concluir as regras semanais e mensais. `app/ponto/calculador/alimentacao.py:641-666`, `app/ponto/calculador/periodo.py:542,776-785`, `app/ponto/calculador/regras.py:554-564`.

Leitores da sombra gravada:

- Fotos antes e depois do recálculo, `app/ponto/management/commands/recalcular_fechamento.py:60,81-92,202,227`.
- Conferência por versão, `app/ponto/management/commands/lavrar_dias_pagos.py:52,142-144`.
- Foto de estado, `app/chamados/services/foto_e4b.py:300`.
- Conferência de furos por versão, `app/ponto/management/commands/apurar_furo_da_exportada.py:56-64,77-79`.

A aposentadoria trata do oráculo independente E6 e de seu papel como critério. A retirada aguarda corte próprio. `app/docs/PROMPTS.md:3766`, `app/docs/BACKLOG.md:2977`, `app/docs/CORTES.md:3664`.

Existe uma contradição registrada sobre a própria versão `oraculo` de `DiaPago`: o censo manda conservá-la, enquanto o complemento de feriado absorvido pela aposentadoria declara que ela não fica. `app/docs/RELATO.md:8502`, `app/docs/BACKLOG.md:2569`.

Os imports do comando E6 encontrados atualmente são dez, enquanto o censo de 11/12 registrava oito. `app/ferias/management/commands/listar_ferias_com_batida.py:31`, `app/escala/services/cadastro_realidade.py:220,534,1316`, `app/escala/services/previsto_cego.py:132`, `app/ponto/services/teto_na_lista.py:46`, `app/ponto/services/cxr_na_lista.py:56`, `app/ponto/management/commands/censo_fase_12x36.py:281`, `app/ponto/management/commands/pautas_discordantes.py:70`, `app/folha/portas_retencao.py:376`, `app/docs/RELATO.md:8502`.

Nenhum arquivo foi alterado e nenhuma conta executada. [nao verificado] quanto ao estado de produção.

## 29/12 15:35 · sessao 88f4d09ab22b · - · - · origem=Ronald (tmux)

### Impacto da troca

Uma rodada antecipada, na sombra, usando `diff_calculador` e os períodos reais do fechamento. O resultado identifica cada rubrica e sua diferença em minutos, sem servir de certificado. [CLAUDE.md:39-60] [bin/sombra.sh:4-17] [app/ponto/management/commands/diff_calculador.py:26-61,125-145,588-695]

O instrumento ainda exclui falta, reflexo do DSR e banco de horas, ignora competências guardadas e não inclui o dono no CSV. Essas limitações precisam ser resolvidas antes dessa rodada. [app/ponto/calculador/regras.py:554-564] [app/ponto/management/commands/diff_calculador.py:81-115,690-695]

Cada diferença recebe dono pelo juiz existente. ESTRUTURA fica com a obra. CADASTRO e BATIDA vão para a lista do administrador. [app/docs/LEIS.md:124] [app/ponto/management/commands/e6_oraculo.py:54-116,195-213]

A abrangência são todas as competências atingidas que estiverem abertas na troca. O registro de 22/12 cita 11, 12 e 01/2027, mantendo 09 guardada e 10 paga fora da regravação. A situação atual por empresa fica [nao verificado]. [app/docs/CORTES.md:1436-1445]

### Volta

Reverter o commit da troca e regravar pelo v2, com os fatos atuais, somente nas competências abertas. Conferir os marcos antes da regravação e preservar as entregues. [.claude/skills/dinheiro-e-exportacao/SKILL.md:19-44] [app/ponto/services/fechamento.py:1907-1931] [nao verificado]

Já existem instrumentos que fotografam mensal e diário e restauram ambos em transação. Eles recusam a guarda, mas precisam de delimitação adicional para cumprir a exclusão de toda competência entregue. [bin/snapshot_o263_comp10.py:92-155] [bin/restore_o263_comp10.py:122-192]

### Portão

- Bateria verde pela regra, com determinismo, idempotência, independência da ordem, contador igual ao universo, partes somando o total, previsto independente do realizado e leitores usando o mesmo número. [CLAUDE.md:39-60] [app/ponto/tests/test_o280_bateria_da_lei.py:5466-5614] [nao verificado]
- Esmeril publicado, zero aberto da O287 e `!` final. [app/docs/BACKLOG.md:1795] [nao verificado]
- Pela tabela original, 17 regras sem caso, números 5, 25, 32, 37, 41, 44, 50–57, 59, 60 e 63. São faltas de cobertura, não quantidade exata de testes. Aprovação da bateria [nao verificado]. [nao verificado]

### Correções

- Regra 63 já possui casos para o par de zero e de um minuto. A bateria também cobre a chegada do par de um minuto ao calculador. Restam, portanto, 16 regras sem caso localizado após essa correção. [app/ponto/tests/test_o280_bateria_da_lei.py:2465-2519,4193-4220]
- I17 tem decisão de criar o leitor do teto diário. O teste ainda registra dúvida sobre cobrar o excesso ou a totalidade quando ultrapassa o teto. Resposta posterior [nao verificado]. [app/ponto/tests/test_f0_conformidade.py:176-213] [nao verificado]

## 29/12 15:35 · sessao 787d31ecb3b5 · - · - · origem=Ronald (tmux)

Levantamento do item (5), listas 1 e 3, enviado ao agente principal. Nenhuma correção adicional à primeira leitura foi comprovada. A existência de 17 regras sem caso específico decorre da tabela fornecida em x_2. A aprovação dos casos existentes permanece [nao verificado].

## 29/12 15:32 · sessao 24bdf4bb568d · O280 · leitura · origem=Code

RESUMO: achado | faz igual 31, diferente 9, nao faz 18, nao da para dizer 6 | abertos que valem 26 de 50 | lugares que somem 2 de 17 | proximo: segunda leitura | onde: app/ponto/services/fechamento.py:1527

## (2) Regra por regra

A leitura distingue as regras que o calculador executa das decisões que ainda recebe prontas do v2. Quando ambos recebem o mesmo valor de um serviço comum, a igualdade indicada vale para a lavratura atual.

Convenções das tabelas:

- `M` = `app/ponto/motor_calculo_v2.py`.
- `C/` = `app/ponto/calculador/`.
- `S/` = `app/ponto/services/`.
- `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`.
- `T/` = `app/ponto/tests/`.
- `BL` = `app/docs/BACKLOG.md`.
- `GM` = `app/docs/GRADE-MESTRA.md`.
- `RA` = `app/docs/RELATO-ARQUIVO.md`.

A existência de um teste foi conferida por leitura. Sua aprovação nesta cópia fica **[nao verificado]**. Onde consta «não há», nenhum caso específico foi localizado nos arquivos da bateria consultados. [nao verificado]

| Nº | Regra | Onde mora hoje | Lei | Motor novo | Caso na bateria | Fonte do novo e do caso |
|---:|---|---|---|---|---|---|
| 1 | Turno sem saída não ganha horas inventadas. | M:3216-3221,3678-3683 | CLT art. 4 | FAZ IGUAL no período isolado. | `test_v3_turno_aberto_nao_recebe_hora_inventada` | C/periodo.py:335-354, B:3771 |
| 2 | A jornada pertence ao dia de início, mesmo atravessando a meia-noite. | M:2835-2864 | L-085 | NÃO DÁ PARA DIZER LENDO. Falta provar a origem do dia sem o v2. | `test_v3_F2_o_dia_cross_meia_noite_e_UM_e_a_v3_da_UMA_resposta` | C/alimentacao.py:96-106, C/periodo.py:610-620, B:3663 |
| 3 | Par invertido não produz tempo negativo. | M:3269,3731 | L-097, CLT art. 4 | FAZ IGUAL. | `test_v3_B_P4a_o_par_efetivo_INVERTIDO_nao_vira_hora_NEGATIVA` | C/alimentacao.py:141-153, C/periodo.py:710-714, B:4972 |
| 4 | A janela de HE obedece ao cadastro da empresa e à autorização do dia. | M:1914-2066 | L-097 | NÃO FAZ. Recebe os horários já julgados. | `test_v3_B_P4c_par_INTEIRO_antes_do_marco_base_invertida` | C/alimentacao.py:96-136, B:5042 |
| 5 | Entrada antes do marco, em turno que cruza a meia-noite, conta no trabalho e no noturno. | M:2034-2066,2089-2100 | L-097, emenda de 28/12 | NÃO DÁ PARA DIZER LENDO. Falta comprovar a formação dessa base sem o v2. | não há | C/alimentacao.py:42-47,130-135, C/periodo.py:766-797 |
| 6 | A saída depois do marco conta no trabalho e no noturno. A autorização decide a HE. | M:2023-2038,3219-3246 | L-097, emenda de 25/11 | NÃO DÁ PARA DIZER LENDO. Ainda recebe o recorte do v2. | `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE` | C/alimentacao.py:130-135, C/periodo.py:779-795, B:5234 |
| 7 | Só se desconta a parte da pausa contida no período efetivo. | M:2270-2315 | L-032 | FAZ IGUAL quando recebe a pausa julgada. | `test_v3_F7d_a_pausa_REAL_fora_do_marco_e_intrajornada` | C/periodo.py:288-305, C/alimentacao.py:35-39, B:3815 |
| 8 | Pausa batida deve sair do trabalho mesmo em jornada curta. | M:3242-3256,3710-3722 | L-032, CLT art. 71 | FAZ DIFERENTE. A releitura do novo retira a pausa que alguns ramos do v2 deixam no trabalho. A lei manda o desconto da pausa. | `test_v3_F7b_e_F7c_a_lei_nao_depende_do_RAMO` | C/periodo.py:763-777, B:3639 |
| 9 | Pausa fixa pré-assinalada é descontada quando o dia é elegível. | M:2194-2257,3242-3269 | L-031, L-032 | NÃO FAZ. Recebe a decisão financeira pronta. | `test_turno_cheio_conserva_desconto_da_pausa_pre_assinalada` | C/periodo.py:772-777, C/regras.py:884-894, T/test_v3_l084_turno_fechado.py:127 |
| 10 | O intervalo mínimo respeita o cadastro e o piso legal, considerando o fato quando falta previsto. | M:2184-2192 | L-031, CLT art. 71 | FAZ DIFERENTE. O novo inclui também o intervalo declarado do dia na comparação. A lei manda respeitar cadastro e piso. A precedência em caso de dois cadastros conflitantes está [nao verificado]. | `test_v3_F2b_PINADO_a_faixa_de_4h_6h_espera_a_DECISAO_DE_CADASTRO` | C/periodo.py:196-210, B:3682, app/docs/LEIS.md:79-82 |
| 11 | A duração da jornada determina a indenização da pausa. | M:3252-3261,3720-3724 | L-031, CLT art. 71 | FAZ DIFERENTE. O 12x36 usa duração bruta e o novo usa líquida. O piso de 15 minutos entre 4 e 6 horas está escrito. A questão de cadastro permanece pendente. | `test_F2b_PINADO_o_intervalo_de_15_min_da_faixa_4h_6h_e_suprimido` | C/periodo.py:308-333, B:1393 |
| 12 | Pausa suprimida até 10 minutos não indeniza. Acima disso, indeniza todo o suprimido. | M:69,3261-3262,3724-3725 | L-031, complemento de 21/12 | FAZ IGUAL. | `test_v3_F7_intervalo_dividido_em_dois` | C/periodo.py:331-333, C/regras.py:891-893, B:3709, app/docs/LEIS.md:80 |
| 13 | A HE devolve ao limite somente a pausa que o previsto já descontou. | M:2130-2165 | L-031, L-032 | FAZ IGUAL. | `test_FC5_FC6_dia_comum_o_excedente_segue_o_limite_com_suprimido` | C/regras.py:899-902, B:6277 |
| 14 | Excesso diário até 10 minutos não paga HE. Passou, paga integralmente. | M:3334-3335,3614-3621,3899-3906 | CLT art. 58, Súmula 366 | FAZ IGUAL nos ramos comparados. | `test_v3_F9b_a_tolerancia_do_Art58_tambem_e_da_HORA_EXTRA` | C/regras.py:901-903, B:3906 |
| 15 | A divisão de HE diária entre 50% e 100% usa hoje o degrau de 120 minutos. | M:3338-3343,3617-3622,3902-3907 | L-006, corte O280 de 23/10 | FAZ IGUAL no defeito. O corte manda buscar o degrau no cadastro. Para empresa CLT, aplica-se o percentual legal sem esse degrau. | `test_v3_A6_e_A6b_a_hora_acima_do_limite_legal_segue_DEVIDA` | C/periodo.py:375-387, C/regras.py:934-949, B:3931, BL:1784 |
| 16 | Turno partido pode calcular excedente por hora legal ou por relógio, conforme a régua. | M:3584-3614 | L-034, CCT | NÃO FAZ a divisão específica por regime. | `test_C4_regua_excedente_tem_3_valores_e_hoje_so_o_turno_partido_a_le` | C/periodo.py:390-420, C/regras.py:899-903, B:3225 |
| 17 | Turno partido com régua semanal calcula o excedente acima de 44 horas. | M:3625-3653 | CLT art. 59, CCT | NÃO FAZ a conta semanal. | `test_C4_regua_excedente_tem_3_valores_e_hoje_so_o_turno_partido_a_le` | C/periodo.py:390-420, C/regras.py:899-903, B:3225 |
| 18 | O limite diário do comercial com pausa pré-assinalada vem do previsto. | M:3859-3897 | L-032, corte INTERVALO-FECHA-2112-1652 | FAZ DIFERENTE. O novo usa o previsto em todos os dias. A autoridade do previsto é a grade. | `test_F1_previsto_do_mes_e_soma_dos_dias_nao_30_x_jornada` | C/periodo.py:515-522, C/regras.py:899-903, B:1339, CLAUDE.md:129 |
| 19 | Adicional noturno mede a janela 22h–5h e a prorrogação autorizada pelo regime. | M:82-119,1100-1124 | L-035, CLT art. 73 | FAZ IGUAL no par isolado. | `test_v3_F2_a_janela_do_art73_pelo_juiz_IMPORTADO` | C/regras.py:63-89, C/periodo.py:487-512, B:4391 |
| 20 | A pausa não deve eliminar a prorrogação noturna devida no restante do turno. | M:1100-1137 | L-035, Súmula 60-II | NÃO DÁ PARA DIZER LENDO. A releitura usa o par inteiro, mas a lavra usa segmentos que podem perder a prorrogação. | `test_S1_lei_prorrogacao_sobrevive_a_pausa` | C/periodo.py:487-512, C/alimentacao.py:156-185, T/test_v3_dobra_split_noturno_porta.py:230-238 |
| 21 | Hora noturna vale 52,5 ou 60 minutos conforme o regime. | M:1121-1124 | L-036, CCT | FAZ IGUAL para o mesmo cadastro. | `test_v3_F4c_a_cl38d_muda_o_FATOR_e_nao_o_relogio` | C/regras.py:88-89, B:4440 |
| 22 | O intervalo noturno é retirado pela mesma janela de prorrogação do turno. | M:121-173,2339-2351 | CLT art. 73, Súmula 60-II | FAZ IGUAL. Usa a função do v2. | `test_intervalo_na_prorrogacao_apos_5h_e_noturno` | C/regras.py:63,85-86, C/periodo.py:508-512, T/test_v3_parei_p5_parte_menor_que_todo.py:111 |
| 23 | A janela noturna longa pode zerar acima de 26 horas ou contar uma faixa duas vezes. | M:94-119 | CLT art. 73, Súmula 60-II | FAZ IGUAL no defeito, pela função compartilhada. | `test_recorte_de_24h_da_meia_noite_intervalo_2230` | C/regras.py:85, C/periodo.py:487-512, T/test_v3_parei_p5_parte_menor_que_todo.py:270 |
| 24 | HE noturna é repartida por período entre 50% e 100%. | M:411-484,1138-1162 | CLT art. 73, corte de 02/10 | FAZ IGUAL para os mesmos insumos. | `test_P5_HE50_noturna_pela_regra` | C/regras.py:957-968, C/alimentacao.py:128-135, T/test_v3_parei_p5_parte_menor_que_todo.py:68 |
| 25 | O recorte isolado da HE pode perder a prorrogação após 5h. | M:476-478 | Súmula 60-II | FAZ IGUAL no defeito. Usa a mesma função de HE noturna. | não há | C/regras.py:957-968 |
| 26 | A tolerância de pontualidade aplicada hoje é de 10 minutos por ponta. | M:60,2431-2435 | CLT art. 58, §1 | FAZ IGUAL. A insuficiência da regra continua compartilhada. | `test_i26_B3_a_fronteira_da_tolerancia_nos_DOIS_lados` | C/regras.py:115,289, B:5750 |
| 27 | Duas pontas a mais de três horas dos marcos acusam Cadastro x Realidade e não descontam pontualidade. | M:2358-2374,2411-2430 | L-084 | FAZ IGUAL no comparador. | `test_v3_F9c_a_L084_recusa_o_marco_e_as_horas_CONTAM` | C/regras.py:114-115,289, B:4094 |
| 28 | A pontualidade deve usar os marcos do dia da jornada. | M:2478,2518,2543,2623-2635 | L-084, L-085 | FAZ DIFERENTE. O novo ancora os marcos no dia publicado. O v2 ainda usa datas civis. A lei manda o dia da jornada. | `test_v3_B_I27a_e_b_o_marco_e_do_dia_da_JORNADA_nao_do_dia_da_BATIDA` | C/alimentacao.py:317-339, B:4244 |
| 29 | Ida e volta da pausa não são pontas de atraso ou saída antecipada. | M:2536-2543,2599-2603 | L-084, O271 | FAZ IGUAL quando recebe os mesmos marcos. | `test_C10_a_IDA_para_o_intervalo_se_perdoa_por_PROXIMIDADE_e_a_VOLTA_por_JUIZ` | C/regras.py:276-288, B:3468 |
| 30 | Entrada muito distante, sem marco de pausa, perde o previsto de entrada. | M:2543-2583 | Corte L-084-VENCE-O-T8 | FAZ IGUAL. | `test_v3_B_I27c_sem_intervalo_cadastrado_o_T8_derruba_o_marco_de_entrada` | C/regras.py:276-285, B:4271 |
| 31 | A soma dos descontos de pontualidade é limitada ao previsto menos o trabalho real. | M:1395-1436 | L-093 | FAZ IGUAL. Usa o mesmo teto e a mesma repartição proporcional. | `test_v3_F9_a_tolerancia_e_o_teto_pelo_juiz_IMPORTADO` | C/regras.py:116,300-303, C/periodo.py:469-477, B:4070 |
| 32 | Pausa batida por duração modifica o teto da pontualidade pelo valor declarado. | M:1164-1218,1395-1433 | L-093, corte de 22/12 | NÃO FAZ o julgamento de elegibilidade. Usa o valor carimbado pelo v2. | não há | C/alimentacao.py:345-348, C/regras.py:297-302 |
| 33 | Turno aberto ou par relâmpago não gera desconto de pontualidade. | M:1293-1341 | Teto temporal, corte de 01/10 | FAZ IGUAL. | `test_v3_B_O271b_uma_batida_so_da_zero_pelo_TETO_nao_por_omissao` | C/regras.py:116,297-302, B:4134 |
| 34 | Um par repetido só pode pagar uma vez. | M:745-749 | CLT art. 4, corte de 28/12 | NÃO DÁ PARA DIZER LENDO. A releitura elimina a cópia das rubricas, mas a alimentação da pontualidade ainda passa por cada período. | `test_v3_B_P4b_o_par_REPETIDO_paga_UM_turno_UMA_vez` | C/periodo.py:750-762, C/alimentacao.py:296-348, B:5363 |
| 35 | Em dia que o cadastro não descreve, a pausa presumida não deve retirar trabalho real. | M:1836-1901,2194-2233 | L-084, L-031 | NÃO FAZ o julgamento independente. Recebe a decisão da pausa. | `test_turno_cheio_conserva_desconto_da_pausa_pre_assinalada` | C/periodo.py:772-777, C/alimentacao.py:35-39, T/test_v3_l084_turno_fechado.py:127 |
| 36 | Falta descontada vem de ausência aprovada e é rateada pelos dias do registro. | app/folha/export.py:75-128,143-206, S/fechamento.py:1181-1184 | L-039 | FAZ IGUAL na lavratura pelo mapa comum. | `test_A1_zero_batidas_em_dia_previsto_e_falta_com_numero` | C/regras.py:554-555, S/fechamento.py:1475,1541, B:2211 |
| 37 | Desde 12/2026, falta coberta por abono inteiro vigente não desconta. | app/folha/export.py:130-165,232-234 | Corte FALTA-COM-ABONO-2812-1710 | FAZ IGUAL pelo mapa comum. | não há | S/fechamento.py:1475,1541, C/regras.py:555, app/docs/LEIS.md:839 |
| 38 | O abono cobre somente o previsto ainda descoberto pelo trabalho. | S/dia_pago.py:386-421, S/fechamento.py:1339-1361 | L-024, L-039, L-095, corte B21 | FAZ IGUAL pelo mapa comum. | `test_l2_B21_o_abono_se_CANCELA_no_dia_trabalhado` | S/fechamento.py:1482-1483,1545-1546, T/test_o287_leg2_absurdos_do_esmeril.py:276 |
| 39 | Justificativa aprovada deve completar até o previsto. | S/fechamento.py:913-919, S/dia_pago.py:412-415 | Corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO | FAZ IGUAL no defeito. A grade ainda entrega abono zero nesse caso. | `test_lei_col789_abona_440_e_mensal_confere_com_a_soma_dos_dias` | S/fechamento.py:1482,1545, T/test_v3_justificativa_ate_previsto.py:103-114 |
| 40 | Justificativa pendente ou rejeitada não paga. | S/dia_decidido.py:464-479, S/fechamento.py:913-918 | Mesmo corte | FAZ IGUAL pelo mapa comum. | `test_col428_justificativa_pendente_abona_zero` e `test_col428_justificativa_rejeitada_abona_zero` | S/fechamento.py:1482,1545, T/test_v3_justificativa_sem_aprovacao.py:71-74 |
| 41 | Crédito parcial abate atraso no próprio dia. | S/dia_pago.py:280-287 | Corte de 17/09, L-093 | FAZ DIFERENTE. A lavra nova pode substituir o atraso líquido pelo bruto. A regra manda conservar o abatimento. | não há | C/regras.py:296-302, S/dia_pago.py:341-350 |
| 42 | Dia previsto com furo só ganha o sinal após seu encerramento. | S/fechamento.py:453-499,1489-1498 | L-085, L-095 | FAZ IGUAL pela lista comum de furos. | `test_A1_zero_batidas_em_dia_previsto_e_falta_com_numero` | S/fechamento.py:1549-1552, S/dia_pago.py:297-303, B:2211 |
| 43 | Folga trabalhada com escala certa paga 100%. Sem escala certa, conserva a hora trabalhada. | S/fechamento.py:1241-1272, S/dia_pago.py:236-269 | L-007, corte de 27/09 | FAZ IGUAL pela mesma partição entregue à lavra atual. | `test_v3_a_folga_trabalhada_segue_a_familia_1` | C/regras.py:390-396,418-475, C/alimentacao.py:409-429, B:4624 |
| 44 | Feriado em folga e com escala certa pode pagar direto, respeitada a recusa vigente. | M:1704-1757 | L-097, emenda de 27/11 | NÃO FAZ o julgamento. Recebe o par já liberado ou bloqueado. | não há | C/alimentacao.py:568-579,652-655 |
| 45 | A dobra do feriado retira o intervalo suprimido da dobra e mantém o trabalho inteiro. | S/fechamento.py:1247-1262, S/dia_pago.py:126-145,248-261 | Corte FERIADO-SEM-LIMITE-DO-SUPRIMIDO | FAZ IGUAL pela conta compartilhada na lavra atual. | `test_FS4_partido_o_suprimido_do_dia_sai_da_dobra_do_dia` | C/alimentacao.py:399-440,584-587, C/regras.py:905-921, B:6161 |
| 46 | Dia com parte normal e parte de folga conserva a intra de ambas. | S/dia_pago.py:196-198,225-227,236-269 | L-031, corte de 30/09 | FAZ DIFERENTE. O novo pode substituir as duas parcelas por uma conta diária. A regra manda conservar ambas. | `test_lei_pre_assinalada_normal_conserva_intra_ft` | C/regras.py:845-896, S/dia_pago.py:341-350, T/test_v3_intra_dia_misto.py:77-85 |
| 47 | Empresa CLT recebe piso legal. Empresa CCT recebe a convenção aplicável, com piso legal na falta ou empate do cadastro. | app/core/regua_cct.py:190-223,404-433 | L-034, L-035, L-036 | FAZ IGUAL na resolução da régua para os mesmos argumentos. | `test_C3_as_tres_flags_da_cct_sao_do_motor_e_pelo_NOME` | C/alimentacao.py:489-506, B:3124 |
| 48 | A régua acompanha a vigência do vínculo, inclusive quando muda dentro do mês. | S/fechamento.py:989-1010 | L-021, L-034 | FAZ DIFERENTE. O novo resolve a CCT no início da janela. A lei manda considerar a vigência. | `test_S4_lei_fator_noturno_e_do_vinculo_do_dia` | C/alimentacao.py:489-506,659-666, T/test_v3_fator_noturno_vinculo.py:50-59 |
| 49 | Intermitente não usa calendário de feriados nesse cálculo. | M:4061,4076 | Corte S6-INTERMITENTE-FERIADO-CURA-A | FAZ IGUAL. | `test_v3_A11_o_intermitente_nao_tem_jornada_previa` | C/alimentacao.py:651-654, C/regras.py:386-388, B:4883 |
| 50 | Falta sem justificativa nos dias obrigatórios pode retirar o DSR da semana. | M:3043-3096,3953-3974 | Lei 605/49 | NÃO FAZ a conta semanal. | não há | C/regras.py:554-564, S/fechamento.py:1381-1383 |
| 51 | Reflexo de DSR usa as extras, os dias trabalhados e os repousos, sem duplicar a dobra. | M:3095-3120,3973-3990 | Súmula 172, Lei 605/49 | NÃO FAZ. Recebe o resultado mensal do v2. | não há | C/regras.py:561-562, S/fechamento.py:1543 |
| 52 | Banco de horas do comercial usa jornada proporcional e retira extras já pagas. | M:3909-3943 | CLT art. 59, §2 | NÃO FAZ. Recebe o ajuste mensal. | não há | C/regras.py:563-564, S/fechamento.py:1544 |
| 53 | Colaborador isento pelo art. 62 não emite evento de ponto no TXT. | app/folha/export.py:487-490 | CLT art. 62 | NÃO FAZ. Regra da exportação. | não há | C/regras.py:529-564 |
| 54 | TXT reúne atraso e antecipada e não duplica extras noturnas já contidas na HE. | app/folha/export.py:454-471,493-530 | L-095, corte de 24/09 | NÃO FAZ. Regra da exportação mensal. | não há | C/regras.py:529-564 |
| 55 | Férias com batida retêm o TXT porque o pagamento de férias tem módulo próprio. | app/folha/export.py:1069-1080 | L-089, corte de férias | NÃO FAZ. Regra externa. | não há | C/alimentacao.py:445-448,675 |
| 56 | Desligado não retém a folha por furo. Os dias pendentes ficam como informação ao DP. | app/folha/export.py:1446-1470 | Corte LEI-DESLIGADO-NAO-TRAVA | NÃO FAZ. Regra externa. | não há | C/alimentacao.py:640-675, app/docs/CORTES.md:795 |
| 57 | Rescisão sai pela porta própria, lendo dias pagos e a mesma falta descontada. | app/folha/export.py:58-65,1053-1058, app/folha/services/rescisao_txt.py:106-206 | CLT art. 477 | NÃO FAZ. A rescisão ainda lê a versão motor. | não há | C/regras.py:529-564, app/folha/services/rescisao_txt.py:151-157 |
| 58 | Trabalho no buraco entre vínculos entra em horas cruas, sem HE presumida. | S/fechamento.py:1022-1102 | L-007, L-099, O85 | FAZ IGUAL na lavra pelo mesmo mapa de órfãos. | `test_A10_batida_fora_da_vigencia_do_vinculo` | S/fechamento.py:1474,1540, S/dia_pago.py:287-290, B:2411 |
| 59 | HE acima do limite, sem decisão, retém somente a pessoa. | app/folha/export.py:1190-1222 | L-097, emenda de 17/12 | NÃO FAZ. Regra da porta de exportação. | não há | C/alimentacao.py:640-675, app/docs/LEIS.md:685 |
| 60 | A exibição do total pago reúne trabalho normal, folga paga e folga-feriado. | S/dia_pago.py:951-991 | L-095, O156 | NÃO DÁ PARA DIZER LENDO. Falta a integração dos leitores com a nova versão. | não há | C/alimentacao.py:409-429, S/dia_pago.py:248-261,341-350 |
| 61 | A ordem de entrega das batidas não deve alterar o dinheiro. | M:1011-1026,2776 | L-110, propriedade P3 | FAZ DIFERENTE. O novo ordena a entrada. O v2 ainda contém comparação de distância com sinal. A propriedade manda o resultado independente da ordem. | `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` | C/nucleo.py:84-106, B:5335 |
| 62 | Par acima do teto do dia fica aberto, salvo dobra com lastro. | app/ponto/turnos.py:74-86,1440-1458 | O276, O316 item 3 | NÃO FAZ esse julgamento. Recebe períodos formados pelo juiz. | `test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | C/alimentacao.py:96-115, B:2290-2320 |
| 63 | Par de zero ou um minuto é marca sobrando. | app/ponto/turnos.py:137-138,1493 | O316, B13/B14 | NÃO FAZ a decisão de formação do turno. | não há | C/alimentacao.py:96-115 |
| 64 | O teto diário de tolerância de pontualidade é de 20 minutos. | M:61,2431-2435 | CLT art. 58, O316 item 2 | FAZ IGUAL na omissão. O valor está declarado, mas falta seu exercício na conta. | `test_F9_a_tolerancia_tem_dois_numeros_e_o_segundo_e_diario` | C/regras.py:115,289, T/test_f0_conformidade.py:163-213, B:3366 |

### Contagem

| Resultado | Regras |
|---|---:|
| FAZ IGUAL | 31 |
| FAZ DIFERENTE | 9 |
| NÃO FAZ | 18 |
| NÃO DÁ PARA DIZER LENDO | 6 |
| **Total** | **64** |

## (3) Os abertos

### Pendências do esmeril de outubro

| Item | Destino | Motivo | Fonte |
|---|---|---|---|
| I9 | JÁ RESOLVIDO | O315 resolveu a distinção entre par quebrado, dia sem número e dia cujo número deve ser conservado. | BL:1823, RA:785 |
| I14 | JÁ RESOLVIDO | Régua de excedente restrita ao turno partido. Promessa da tela corrigida. | BL:1824, app/core/regua_cct.py:100-113 |
| I16b | AINDA VALE | A lei foi respondida. O teto do dia já aparece no fechament

[truncado em 20000 de 33453 caracteres]

## 29/12 15:28 · sessao 7f9408bf61c6 · - · - · origem=Ronald (tmux)

Item (3) concluído e encaminhado ao agente principal.

- 50 itens classificados.
- 26 AINDA VALE.
- 16 JÁ RESOLVIDO.
- 8 MORREU.

As fontes, dependências e registros perdidos foram incluídos nas duas partes da tabela.

## 29/12 15:27 · sessao 77325fd54044 · - · - · origem=Ronald (tmux)

Entregues ao agente principal 37 regras do núcleo, com referências, leis, nomes dos testes e classificação. [nao verificado]

- FAZ IGUAL: 19.
- FAZ DIFERENTE: 6.
- NÃO FAZ: 7.
- NÃO DÁ PARA DIZER LENDO: 5.

Total de 37, sujeito à consolidação das regras compartilhadas com o fechamento. As contagens representam a classificação feita nesta leitura. Nenhum teste foi executado. [nao verificado]

## 29/12 15:26 · sessao 5e1c1763a58d · - · - · origem=Ronald (tmux)

Item (2), regras exteriores ao núcleo, entregue ao agente principal com **25 linhas**, sendo 11 FAZ IGUAL, 3 FAZ DIFERENTE, 10 NÃO FAZ e 1 NÃO DÁ PARA DIZER.

A comparação inclui as duas lavraturas em `app/ponto/services/fechamento.py:1473-1498` e `:1539-1552`, as regras declaradamente ausentes em `app/ponto/calculador/regras.py:554-564` e a substituição das rubricas em `app/ponto/services/dia_pago.py:341-350`.

Nenhum teste executado. [nao verificado]

## 29/12 15:16 · sessao 6079dd5f9371 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 6 | fila 4 | commit 982f7d24e9ff2e7f099b59fc237bd92029208671 | proximo: encerrar e voltar ao Ronald | onde: bin/runner_bancada/teste.py:950

### Os sete itens de x_7 e as decisões do pedido

1. **FECHADO — casos / D3.** O caso 07 disputa a vaga antes da saída do trabalho. M13 caiu em A07. `teste.py:345-366`, `defeitos_1.log:12-13`. [nao verificado]
2. **ABERTO — descoberta / D4.** Entraram preparo, escritas externas, pausa tardia e fases distintas. Ainda há caminhos de recuperação excluídos. Bloqueio 1. `teste.py:608-715,950`. [nao verificado]
3. **ABERTO — contagem e conferência / D5.** Melhoraram as conferências intermediárias e o destino ABERTURA_INCERTA. Restam problemas na identidade da morte e na abrangência das conferências finais. Bloqueios 1 e 2. `teste.py:171-199,225-239,942-950`. [nao verificado]
4. **FECHADO — abertura vencida / D1.** A transação exclusiva fecha a sequência do leitor SQLite. M17 e M24 caíram pelas asserções previstas. `trabalho.py:15-44`, `teste.py:477-505`, `defeitos_1.log:16-17`, `defeitos_2.log:23-24`. [nao verificado]
5. **FECHADO — erro do filho / D2.** O pai recolhe antes da recuperação e antes da reserva. A prova exige B ainda NOVA e sem lançamento. `orquestrador.py:300-333`, `teste.py:507-538`; M18 RED em `defeitos_2.log:17-18`. [nao verificado]
6. **FECHADO — reinicialização normal.** O identificador da inicialização continua determinando o vencimento. Reinicialização física [nao verificado]. `orquestrador.py:71-76,244-246`.
7. **FECHADO — grupo já recolhido.** Permanece a consulta a `poll()` antes da sinalização. M20 caiu em D7. `teste.py:200-208,553-558`, `defeitos_2.log:19-20`. [nao verificado]

- **D6 ABERTO.** M01 falhou no controle verde. Bloqueio 3. `teste.py:844-848`, `defeitos_1.log:1`. [nao verificado]
- **D7 ABERTO.** A prova do órfão passou, mas a limpeza alcança processos pela identidade ambiental herdada. Bloqueio 5. `teste.py:241-262,764-778`. [nao verificado]
- **D8 ABERTO.** O limite de 300 saiu. Os grupos foram separados, mas a descoberta e o encerramento ainda têm lacunas. Bloqueios 1 e 6. `teste.py:895-986`. [nao verificado]

### Os seis bloqueios

**1. Descoberta incompleta.** Em `misto`, derrubar A após o commit da abertura. A termina SEM_FIM e B prossegue. Os pontos de B já presentes na descoberta inicial são descartados, mesmo com o estado anterior diferente. As conferências finais genéricas também deixam F5–F7 para verificações específicas de alguns cenários. `teste.py:604-606,650-655,683-715,950`. [nao verificado]

**2. Contagem pode aceitar morte errada.** Uma saída antiga por SIGKILL, seguida de reutilização do PID de um filho do mesmo orquestrador, satisfaz `morte_confirmada` sem conferir o início daquele processo. O contador passa a aceitar a morte anterior. `teste.py:114-127,225-237`. Ocorrência efetiva [nao verificado]. [nao verificado]

**3. M01 sem controle verde.** A prova cria deliberadamente um segundo processo de trabalho. A conferência genérica rejeita seus dois nascimentos, inclusive com uma única abertura correta. O defeito anunciado fica sem RED válido. `teste.py:174-178,432-438,844-848`, `defeitos_1.log:1`. [nao verificado]

**4. Concorrência sem prova de sobreposição.** Se o primeiro orquestrador concluir enquanto o segundo aguarda execução, o grupo ainda passa. A asserção exige destinos e entradas únicas, sem testemunhar a disputa simultânea. `teste.py:468-475`. [nao verificado]

**5. Limpeza pode atingir outra rodada.** `BANCADA_GRUPO` aceita valor herdado. Duas chamadas com essa mesma identidade podem ter os processos de uma atingidos pelo encerramento da outra. A limpeza consulta todos os ambientes acessíveis em `/proc`. `teste.py:25-26,241-262,981`. [nao verificado]

**6. Teto incompleto.** Uma limpeza que demora além da margem de três segundos continua fora da vigilância do prazo. O laço não tem limite próprio e a conferência dos 600 segundos acontece depois dele. As duas partes também terminaram com milhares de provas pendentes. `teste.py:217-223,241-262,919,977-986`, `x_4_rodada.txt:2-3`. [nao verificado]

### Os 12 casos

- 01, 02, 03 e 04 passaram. `quedas_1.log:1-4`, `teste.py:274-317`. [nao verificado]
- 05, 06, 07 e 08 passaram. `quedas_1.log:5-8`, `teste.py:319-380`. [nao verificado]
- 09, 10, 11 e 12 passaram. `quedas_1.log:9-12`, `teste.py:382-425`. [nao verificado]
- O defeito antigo de liberação imediata da vaga agora cai no caso 07. Os demais defeitos antigos sem mutante correspondente [nao verificado]. `teste.py:816-817`, `defeitos_1.log:12-13`. [nao verificado]

### Contagem e grupos

- **Descoberta inicial:** 356 pontos anunciados em cada parte. A divisão depende da lista descoberta novamente em cada chamada. Igualdade das listas completas [nao verificado]. `quedas_1.log:13-30`, `quedas_2.log:1-18`, `teste.py:925-932`. [nao verificado]
- **FALTARAM:** 759 + 924 = **1.683 conhecidos faltantes**, com 1.684 ramos informados como não explorados. Os pontos excluídos pelo filtro do bloqueio 1 ficam fora dessa conta. `x_4_rodada.txt:2-3`, `teste.py:950-952,982-985`. [nao verificado]
- **Dois:** OK informado, prova insuficiente pelo bloqueio 4. `teste.py:468-475`, `dois_1.log:1`. [nao verificado]
- **Sem espaço:** OK, limite SQLite, erro 82, restauração e consumo histórico conferidos. `orquestrador.py:122-124`, `teste.py:560-596`, `sem_espaco_1.log:1`. [nao verificado]
- **Ocupado:** OK, disputa de escrita e erro 81 conferidos. Prazo estrito de um segundo ainda sem prova. `teste.py:568-577`, `ocupado_1.log:1`. [nao verificado]
- **Estragado:** OK nos dois modos, truncamento e alteração estrutural, erro 83 e restauração. `teste.py:581-596`, `estragado_1.log:1-2`. [nao verificado]

### Defeitos, regressões e proibido

- **27/28 defeitos pegos.** M02–M28 apresentaram o RED anunciado após controle verde. M01 falhou antes da mutação. `teste.py:842-875`, `defeitos_1.log:1-27`, `defeitos_2.log:1-28`. [nao verificado]
- A prova de F4 no cenário de reuso perdeu a exigência explícita de ausência de abertura de B. O destino RECUSADA sozinho não a substitui. `teste.py:692-696`, `x_8_esta_volta.patch` [nao verificado quanto à execução desse defeito]. [nao verificado]
- Violação operacional nova das sete regras, além das lacunas de prova descritas, [nao verificado].
- Os bancos e fontes mutantes ficam em pastas temporárias. Há leitura dos fontes da cópia e de `/proc` fora delas. Acesso efetivo à árvore viva ou sinalização de processo alheio [nao verificado]. `teste.py:241-267,849-871`, `orquestrador.py:62-87`. [nao verificado]

### Fila 4

- M03 pode cair pelo vermelho antigo de B sem chegar à conferência específica de A. `teste.py:412-425`. [nao verificado]
- M08 admite margem superior ao segundo contratado. `teste.py:573-574`. [nao verificado]
- Um hard link preexistente numa raiz artificialmente preparada permanece sem guarda. `orquestrador.py:62-68,96-98`.
- Ruff informou 12 ocorrências pendentes. `x_4_rodada.txt` [nao verificado independentemente].

**AVISO AO RONALD —** 651 pontos contabilizados, 650 OK, duas tentativas de ponto falhas e dois estouros de teto. 12 casos passaram, 0 falharam, 0 adiados. Cinco das oito chamadas verdes. 27/28 defeitos pegos. Código 489 linhas, teste 1.000, total 1.489. **Encerrar.** `x_4_rodada.txt:1-9`, `orquestrador.py:367`, `trabalho.py:122`, `teste.py:1000`. [nao verificado]

Identidade Git da cópia [nao verificado]. Nenhum teste executado nesta leitura. [nao verificado]

## 29/12 15:06 · sessao 6d581683043f · ESCOPO-POR-BASE · censo · origem=Code

RESUMO: censo | leitores 4 | escritores 6 | perguntas de lei 0 | cabe no teto sim | onde: app/core/media_protegida.py:52

O defeito central está nas sete entradas de sistema da tabela `_PASTAS`. Elas exigem o direito correto, mas ainda dispensam a comprovação da origem. (`app/core/media_protegida.py:66,108-111`)

O teto cabe como estimativa de construção. A contagem efetiva de linhas é [nao verificado].

## 1. Escritores

### Registros operacionais

| Pasta | Escritor e nome | Registro possível no banco |
|---|---|---|
| `envios/` | `disparar_job_envio`, `<envio.pk>.log` | `EnvioHolerite.pk` e `LogAuditoria`, ação `holerite_envio_job`, `objeto_id` e `descricao`. (`app/holerite/views.py:653-676`) |
| `lotes/` | `disparar_job_lote`, `<lote.pk>.log` | `LoteHolerite.pk` e `LogAuditoria`, ação `lote_holerite_job`, `objeto_id` e `descricao`. (`app/holerite/views.py:1641-1671`) |
| `cartoes_lote/` | `disparar`, `<lote.pk>.log` | `LoteEspelho.pk` e `LogAuditoria`, ação `cartao_lote_job`. O campo `arquivo` aponta para o PDF. (`app/relatorios/lote_espelho.py:116-146`, `app/relatorios/models.py:135`) |
| `porta_export/` | `disparar`, `emp<empresa>_<ano>-<mes>.log` | `MetricaSnapshot.chave`, `escopo_id`, `detalhe` e evento `porta_export_job`. (`app/folha/porta_export.py:953-955,1115-1121,1495-1514`) |
| `competencia_trancada/` | `disparar_no_ato`, `<empresa>_<mes>_<ano>.log` | `PeriodoFechado.empresa_id`, `mes`, `ano` e evento `disparar_encerramento_competencia_trancada`. (`app/ponto/models.py:962-987`, `app/chamados/services/competencia_trancada.py:305-332`) |
| Raiz | Comando `auditar_invariantes_chamados --html`, `invariantes_chamados.html` | Nenhum registro de origem do arquivo produzido pelo comando. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1882-1892`) |
| `plano/` | Escritor [nao verificado] | Registro [nao verificado]. |

Os cinco escritores de logs abrem os arquivos em modo de acréscimo. Essa característica importa para o isolamento entre clientes. (`app/holerite/views.py:666,1660`, `app/relatorios/lote_espelho.py:131`, `app/folha/porta_export.py:1498`, `app/chamados/services/competencia_trancada.py:324`)

### Todos os nomes do x_4

| Nomes | Registro correspondente possível |
|---|---|
| `envios/1.log` | `EnvioHolerite.pk=1`. (`app/holerite/views.py:662`) |
| `lotes/6.log` até `21.log`, inclusive | `LoteHolerite.pk` igual ao número de cada arquivo. (`app/holerite/views.py:1654`) |
| `cartoes_lote/8.log`, `9.log`, `90.log` até `99.log` | `LoteEspelho.pk` igual ao número de cada arquivo. (`app/relatorios/lote_espelho.py:125`) |
| `porta_export/emp2_2026-11.log` | Pedido de medição da empresa 2, 11/2026. (`app/folha/porta_export.py:953-955,1497`) |
| `porta_export/emp3_2026-11.log` | Pedido da empresa 3, 11/2026. (`app/folha/porta_export.py:1119,1497`) |
| `porta_export/emp4_2026-05.log`, `emp4_2026-06.log`, `emp4_2026-10.log`, `emp4_2026-11.log`, `emp4_2026-12.log` | Pedidos da empresa 4 nas respectivas competências. (`app/folha/porta_export.py:1119,1497`) |
| `competencia_trancada/` | Nenhum arquivo no levantamento. (`x_4_pastas_em_producao.txt:28`) |

A existência desses registros em produção e a correspondência com todos os bytes dos arquivos são [nao verificado].

| Nomes restantes | Origem |
|---|---|
| `plano/corte.html`, `deck.html`, `gantt2.html`, `gantt3.html`, `gantt4.html`, `gantt.html`, `gantt_print.html`, `mapa.html`, `plano.html` | Nenhum registro identificado. [nao verificado] |
| `invariantes_chamados.html` | Escritor identificado, sem referência gravada no banco pelo escritor. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1891`) |
| `perseguicao.html`, `smoke_lote_faltas.pdf`, `furos_preview.html`, `pendencias_ja_2026-07-18.csv`, `prontidao_ra.html`, `evolucao.html`, `painel.html`, `auditoria_folha_jun2026.html`, `auditoria_ra.csv`, `furos_batidas_2026-07-18.csv`, `adocao.html`, `teste_espelho.pdf`, `img_test.png`, `mapa_chamados_v1.html` | Escritor e referência no banco [nao verificado]. |

## 2. Leitores

A contagem de quatro inclui a porta comum e três pontos que apresentam endereços de arquivos de sistema. (`app/config/urls.py:40`, `app/templates/core/log_auditoria.html:73`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1888-1892`)

| Pasta | Consumidor encontrado |
|---|---|
| `envios/` | A auditoria apresenta em texto o caminho do log. A tela de progresso consulta o registro do envio. (`app/holerite/views.py:671-699`, `app/templates/core/log_auditoria.html:73`) |
| `lotes/` | Caminho em texto na auditoria. (`app/holerite/views.py:1667-1671`, `app/templates/core/log_auditoria.html:73`) |
| `cartoes_lote/*.log` | Caminho em texto na auditoria. A porta de download do caderno entrega o PDF. (`app/relatorios/lote_espelho.py:141-146`, `app/relatorios/views.py:1372-1379`) |
| `porta_export/` | Endereço HTTP consumido por tela, comando ou API [nao verificado]. |
| `competencia_trancada/` | A descrição da auditoria informa a pasta e a competência. (`app/chamados/services/competencia_trancada.py:328-332`) |
| `plano/` | A porta pública consta na cópia, mas foi retirada no ar pelo patch fornecido. (`Caddyfile:34-36`, `x_5_caddy_no_ar.patch:5`) |
| Raiz | O comando anuncia `/media/invariantes_chamados.html`, cujo HTML aponta para `/media/mapa_chamados_v1.html`. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1888-1892`) |

Existência de outros consumidores externos [nao verificado].

## 3. Clientes

**Sim, números de clientes diferentes podem coincidir.** Os registros de negócio estão em schemas separados, enquanto o armazenamento usa a mesma raiz de mídia. (`app/config/settings/saas.py:34-50,68,109-112`, `app/config/settings/base.py:104`)

- O registro de um envio, lote ou caderno comprova que aquele pedido existiu no cliente consultado. Outro cliente pode ter produzido um log com o mesmo nome. (`app/holerite/views.py:662-666,1654-1660`, `app/relatorios/lote_espelho.py:125-131`)
- O mesmo vale para empresa e competência. O schema é passado ao processo, mas falta no nome do arquivo. (`app/folha/porta_export.py:1488-1498`, `app/chamados/services/competencia_trancada.py:318-324`)
- Um arquivo antigo pode conter acréscimos de dois clientes. Ocorrência efetiva desse caso em produção [nao verificado].

**Decisão proposta:** criar os próximos logs em caminhos exclusivos por disparo, por exemplo `envios/<uuid>/1.log`, e registrar o caminho completo em `LogAuditoria.valor_depois`, dentro do evento que o escritor já emite. A porta exige correspondência exata desse campo, da ação esperada e do cliente corrente. (`app/core/models.py:349-369`, `app/core/observ.py:94-106`)

Os logs antigos sem comprovação ficam recusados e preservados. A mera existência de um número correspondente no banco não resolve a origem compartilhada. (`app/holerite/views.py:662-666`, `app/core/media_protegida.py:93-111`)

## 4. Foto

### Censo das telas

| Tela ou script | Pode aparecer para conta recusada pela porta? |
|---|---|
| Feed do dashboard, inclusive HTML devolvido pelo polling | Sim. Dashboard exige `ver_dashboard_gestao`, enquanto a selfie exige `ver_inconsistencias`. (`app/core/views.py:1170,1187,1205`, `app/templates/core/_d2_feed.html:6`, `app/core/media_protegida.py:57`) |
| Gaveta da batida no dashboard | Sim, pela mesma diferença de direito. (`app/core/views.py:983-1020`, `app/templates/core/dashboard2.html:247-249`) |
| Ampliação da selfie no dashboard | Sim. Usa o endereço recebido pela gaveta. (`app/templates/core/dashboard2.html:202-203,327-329`) |
| Ficha do colaborador, tabela de batidas | Sim. A ficha exige `ver_cadastro` e a foto exige `ver_inconsistencias`. (`app/colaboradores/views.py:577-587`, `app/templates/colaboradores/detalhe.html:186`) |
| Edição cadastral | Sim, por diferença de direito ou alcance. (`app/colaboradores/views.py:1514-1518`, `app/templates/colaboradores/editar.html:32-35`) |
| Cabeçalho da gaveta cadastral | Sim, por alcance. A gaveta busca o colaborador por número. (`app/colaboradores/views.py:1169-1178`, `app/templates/colaboradores/partials/_cabecalho_drawer.html:19-22`) |
| Cabeçalho cadastral dentro da gaveta de ausência | Sim. A gaveta exige `ver_ausencias` e a foto cadastral exige `ver_cadastro`. (`app/ponto/views.py:2104-2116`, `app/templates/ponto/partials/painel_ausencia.html:24`) |
| Prévia do documento na gaveta de ausência | Sim, por alcance ou ausência de referência válida. (`app/ponto/views.py:2104-2113,2147-2160`, `app/templates/ponto/partials/painel_ausencia.html:80`) |
| Histórico de documentos na mesma gaveta | Sim. A miniatura consulta a porta do documento por número. (`app/templates/ponto/partials/painel_ausencia.html:228-234`) |
| Lightbox genérico de documentos | Sim. A imagem recebe o endereço solicitado pela gaveta. (`app/templates/core/_drawer_generico.html:59-81`) |
| Documento no Resolver | Sim, por alcance. A projeção exige `ver_ausencias` antes de fornecer a URL, mas a porta ainda confere os titulares. (`app/chamados/services/resolver_caso.py:223-227`, `app/templates/chamados/partials/_resolver_pessoa.html:94-98`) |

### Endereços oferecidos sem imagem exibida

- Cobertura oferece `foto_url`, porém os cartões atuais desenham nome, matrícula e posto. (`app/ponto/views.py:3341-3347`, `app/templates/core/painel_operacional.html:361-372`)
- O serviço da ficha fornece a URL da selfie no JSON do mapa. O código do mapa desenha tipo, horário e origem. (`app/colaboradores/services/detalhe.py:79-88`, `app/templates/colaboradores/detalhe.html:225-250`)
- O aplicativo recebe atalhos de telas e usa APIs de envio de foto e documento. Consumidor nativo de imagem protegida, sua autenticação e cache [nao verificado]. (`app/api/painel_do_app.py:41-60`, `app/api/urls.py:59,83`)

### Menor solução comum

| Caminho | Custo estimado | Efeito |
|---|---:|---|
| Responder imagem neutra pela porta quando `Sec-Fetch-Dest: image` | 15–25 linhas | Exige tratar `/media/` e documento de ausência. Um `200` substituto altera o contrato de recusa. Cliente antigo sem esse cabeçalho fica sem o tratamento. Leitor de tela conserva o texto original da foto. (`app/core/media_protegida.py:126-138`, `app/ponto/views.py:2147-2160`) |
| Manipulador único de erro nas duas cascas | 18–24 linhas | Preserva os códigos HTTP, atende imagens inseridas depois por AJAX e permite ajustar `alt` para “Imagem indisponível”. (`app/templates/base.html:83`, `app/templates/base_app.html:77`, `app/templates/core/dashboard2.html:181,248`) |
| Tratamento em cada imagem | 30–45 linhas | Repete o tratamento entre templates e scripts, inclusive as ampliações. (`app/templates/core/dashboard2.html:203,248`, `app/templates/core/_drawer_generico.html:70-79`) |

Custos e comportamento efetivo em navegador [nao verificado].

**Escolha:** manipulador comum instalado cedo no `<head>` das duas cascas, capturando erros de `<img>` de `/media/` e da porta do documento de ausência. Substituir a imagem por quadro neutro local, com texto alternativo e sem repetir a requisição recusada. A miniatura histórica já tem um `onerror` que esconde a imagem e precisa ser adaptado ao mesmo tratamento. (`app/templates/base.html:83`, `app/templates/base_app.html:77`, `app/templates/ponto/partials/painel_ausencia.html:230-234`)

## 5. Entrega e cache

- **Caddy.** Aplicar `header >Cache-Control "private, no-store"` dentro de `handle_response @accel`, onde ocorre a entrega final pelo `file_server`. Aplicar a mesma política às respostas normais das portas protegidas, incluindo recusas. O middleware atual abrange HTML, enquanto o handoff entrega os bytes pelo Caddy. (`Caddyfile:11-16`, `app/core/middleware.py:231-241`)
- **Plano.** Incorporar à cópia a retirada da porta pública já informada no x_5. (`Caddyfile:34-36`, `x_5_caddy_no_ar.patch:5`)
- **Service worker.** A mídia cai hoje no ramo de rede primeiro, com possibilidade de recuperar uma cópia antiga quando a rede falha. Acrescentar antes dos demais ramos o tratamento das portas de arquivos protegidos, com busca de rede usando `cache: 'no-store'` e sem recuperação do CacheStorage. (`app/static/sw.js:29-48,80-84`)
- **Cache anterior.** A ativação do novo service worker já elimina caches das versões anteriores. Existência de imagens guardadas fora desse mecanismo [nao verificado]. (`app/static/sw.js:17-23`)
- **Aplicativo.** As imagens abertas pelas cascas web recebem o tratamento comum. O comportamento do armazenamento nativo [nao verificado]. (`app/templates/base_app.html:77`, `app/api/painel_do_app.py:41-60`)

## 6. Teto e o que fica de fora

| Parte | Produto | Teste | [nao verificado]
|---|---:|---:|
| Origem e recusa na mídia | 32 | 25 |
| Cinco escritores e prova do caminho | 35 | 45 |
| Quadro neutro nas cascas | 24 | 27 |
| Service worker | 8 | 12 |
| Isolamento entre clientes | 0 | 18 |
| Entrega pelo Caddy | 10 | 8 |
| **Total estimado** | **109** | **135** |

Estimativa [nao verificado]. A faixa proposta respeita o teto de 120/140 e deixa 11/5 linhas de margem.

Ficam de fora:

- A recuperação de arquivos antigos cuja origem não possa ser comprovada, inclusive os relatórios soltos. Os arquivos ficam guardados e a porta os recusa. (`app/core/media_protegida.py:93-111`)
- A auditoria completa das leituras documentais autorizadas, reservada pelo contrato para outra obra. (`app/core/observ.py:94-106`)
- Alterações no aplicativo nativo e na fila offline da batida. Seus contratos são independentes do tratamento da imagem protegida. (`app/static/sw.js:109-115`, `app/api/views.py:847-868`)
- Migration. O campo JSON `LogAuditoria.valor_depois` já comporta o caminho exato. (`app/core/models.py:363`)

## 7. Testes existentes [nao verificado]

| Teste | Cobertura atual | [nao verificado]
|---|---|
| `app/core/tests/test_media_protegida.py:169-173` | Direito de Sistema. Atualmente aceita caminhos fictícios sem origem. Precisa ser corrigido nesta fatia. |
| `app/core/tests/test_media_protegida.py:192-220` | Órfão recusado ao superusuário, trilha única, preservação do arquivo, retirada de direito e conta inativa. |
| `app/core/tests/test_media_protegida.py:81-108` | Selfies e foto cadastral, incluindo acesso próprio. |
| `app/core/tests/test_media_portas_diretas.py:94-149` | Portas por número, titular autorizado, link assinado e alcance dos documentos coletivos. |
| `app/holerite/tests/test_selo_job_envio.py:80`, `app/holerite/tests/test_selo_job_lote.py:72` | Disparo dos jobs de holerite. |
| `app/relatorios/tests/test_selo_job_lote_espelho.py:165` | Disparo do caderno. |
| `app/folha/tests/test_porta_sem_beco.py:71,167` | Disparo e falha da medição de exportação. |
| `app/chamados/tests/test_competencia_trancada.py:78` | Processo próprio para competência grande. |
| `app/tenants/test_isolamento.py:28-39` | Isolamento dos registros entre schemas. |
| `app/ponto/tests/test_drawer_ausencia_no_molde.py:135-168`, `app/chamados/tests/test_resolver_decide.py:949` | Endereços e prévias dos documentos. |
| `app/core/tests/test_sw_offline_fallback.py:79-98` | Comportamento de rede e cache. |
| `app/core/tests/test_smoke_chromium.py:278-294` | Infraestrutura de teste das duas cascas no navegador. |

Prova específica de origem isolada dos logs, quadro neutro e cabeçalho efetivo do Caddy [nao verificado].

## decisoes:

- **A-1.** Completar o ramo reservado de `_PASTAS`. Exigir origem comprovada e `_direitos` com `ver_saude_sistema`. Manter `get_colaboradores_visiveis` na guarda dos documentos pessoais. (`app/core/media_protegida.py:53-90,100-123`)
- **A-2.** Fazer os cinco escritores criarem caminhos exclusivos por disparo e incluírem o caminho relativo completo no evento existente de auditoria. Conferir ação e caminho exatos no schema corrente. (`app/holerite/views.py:662,1654`, `app/relatorios/lote_espelho.py:125`, `app/folha/porta_export.py:1497`, `app/chamados/services/competencia_trancada.py:318`)
- **A-3.** Recusar e registrar arquivos de sistema sem referência comprovada, inclusive para superusuário, usando `_anotar_orfao`. Preservar os arquivos e os eventos de auditoria. (`app/core/media_protegida.py:93-98`, `app/core/observ.py:104-106`)
- **A-4.** Distinguir os logs dos PDFs de `cartoes_lote/`, inclusive nos caminhos exclusivos novos. (`app/core/media_protegida.py:64,103-104`)
- **A-5.** Instalar o tratamento visual único nas duas cascas, preservando as recusas HTTP atuais e o texto alternativo acessível. (`app/templates/base.html:83`, `app/templates/base_app.html:77`, `app/core/tests/test_media_protegida.py:45`, `app/ponto/tests/test_servir_documento.py:54`)
- **A-6.** Retirar as portas protegidas do fallback de cache do service worker. (`app/static/sw.js:29-48,80-84`)
- **A-7.** Entregar à sessão a política de cache do Caddy e incorporar a retirada de `/plano/*` já realizada no ar. (`Caddyfile:11-16,34-36`)
- **A-8.** Preservar acesso próprio, link assinado e anexo autorizado do chamado. (`app/core/tests/test_media_protegida.py:81-108`, `app/core/tests/test_media_portas_diretas.py:115-137`)

## ARQUIVOS:

Produto:

- `app/core/media_protegida.py:52`
- `app/holerite/views.py:650`
- `app/relatorios/lote_espelho.py:116`
- `app/folha/porta_export.py:1475`
- `app/chamados/services/competencia_trancada.py:305`
- `app/templates/base.html:83`
- `app/templates/base_app.html:77`
- `app/templates/ponto/partials/painel_ausencia.html:230`
- Novo partial comum de quadro neutro, incluído pelas duas cascas. (`app/templates/base.html:83`, `app/templates/base_app.html:77`)
- `app/static/sw.js:33`

Testes: [nao verificado]

- `app/core/tests/test_media_protegida.py:169`
- `app/holerite/tests/test_selo_job_envio.py:80`
- `app/holerite/tests/test_selo_job_lote.py:72`
- `app/relatorios/tests/test_selo_job_lote_espelho.py:165`
- `app/folha/tests/test_porta_sem_beco.py:71`
- `app/chamados/tests/test_competencia_trancada.py:78`
- `app/tenants/test_isolamento.py:28`
- `app/core/tests/test_smoke_chromium.py:278`
- `app/core/tests/test_sw_offline_fallback.py:79`

Com a sessão:

- `Caddyfile:11-16,34-36`

## leitores:

- Porta comum de mídia. (`app/config/urls.py:40`)
- Tela de auditoria, que apresenta os caminhos operacionais em texto. (`app/templates/core/log_auditoria.html:73`)
- Endereço anunciado pelo comando de invariantes. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1892`)
- Link do relatório de invariantes para o mapa. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1888`)

## escritores:

- Cinco escritores de logs operacionais. (`app/holerite/views.py:653,1641`, `app/relatorios/lote_espelho.py:116`, `app/folha/porta_export.py:1475`, `app/chamados/services/competencia_trancada.py:305`)
- Um escritor de relatório HTML solto, sem registro de origem do arquivo. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1891`)

## RED:

| Prova proposta | Defeito que deve pegar |
|---|---|
| Sistema com origem comprovada, três contas | Liberar sem direito ou exigir alcance pessoal para o registro operacional. (`app/core/media_protegida.py:72-90,108-111`) |
| Cada escritor grava caminho e referência correspondentes | Voltar ao nome compartilhado ou deixar de registrar o caminho exato. (`app/holerite/views.py:662,1654`, `app/relatorios/lote_espelho.py:125`, `app/folha/porta_export.py:1497`, `app/chamados/services/competencia_trancada.py:318`) |
| Dois schemas, mesmo número de pedido | Autorizar os bytes do outro cliente pelo número coincidente. (`app/tenants/test_isolamento.py:28-39`) |
| Legado, raiz e plano sem origem, inclusive superusuário | Liberar por prefixo, apagar o arquivo ou perder a trilha. (`app/core/media_protegida.py:93-111`) |
| Foto recusada nas duas cascas, inicial e inserida dinamicamente | Mostrar imagem quebrada, manter texto alternativo enganoso ou alterar a recusa HTTP. (`app/templates/core/dashboard2.html:181,248`, `app/core/tests/test_media_protegida.py:45`) |
| Imagem própria autorizada | Substituir por quadro neutro uma imagem que deveria abrir. (`app/core/tests/test_media_prote

[truncado em 20000 de 20572 caracteres]

## 29/12 14:59 · sessao db3bd108f9d2 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: ajustar o teto de testes | onde: app/core/tests/test_crons_na_documentacao.py:28

**1. Troca de cliente durante o pedido**

- As três cascas usam o middleware de tenant antes do middleware da trilha, com uma única conexão Django configurada. app/config/settings/saas.py:67-95; app/config/settings/base.py:60-62.
- A troca dentro de uma requisição encontrada é justamente o provisionamento pelo painel. O `tenant_context(cliente)` envolve a criação do administrador. app/tenants/views.py:52; app/tenants/bootstrap.py:20-40.
- As demais trocas encontradas pertencem a comandos, crons e conexões independentes de leitura. app/tenants/cron.py:25; app/sse_server.py:39-44.
- Nenhum caminho de clique comum que perderia o autor foi encontrado. A igualdade em produção permanece [nao verificado].

**2. Requisição sem tenant**

- Continua recuperando o usuário autenticado quando `schema` é `None`. app/core/observ.py:120-125.
- Admin público passa pelo middleware de tenant. O app por token autentica dentro da view, e o middleware guarda a requisição inteira. app/config/urls_public.py:7; app/core/middleware.py:96-110; app/api/credencial.py:186-199.
- Comando sem requisição conserva o ator do processo. Comportamento efetivo de views assíncronas [nao verificado]. app/core/observ.py:126-127.

**3. Leitores da trilha**

- **Fila 1:** a tela de auditoria mostra `—` para usuário vazio, ocultando `sistema:painel`. app/templates/core/log_auditoria.html:58.
- O relatório de atos de gestão reconhece o prefixo `sistema:` e seleciona atos por usuário. app/core/atos_de_gestao.py:316,534-543.
- O censo de portas e a tranca de atos humanos exigem usuário preenchido. app/core/portas_da_tela.py:179-181; app/chamados/juizes.py:1463-1465.
- O vigia de estados aceita o ator textual. O contador de crons seleciona somente atores correspondentes aos comandos cadastrados. app/chamados/services/vigia_loop.py:33,84-91.

**4. Duplicidade**

- **Fila 2:** sim, `unica=True` compara usuário e ator. Uma linha antiga com autoria diferente pode gerar outra. O provisionamento em questão usa o valor padrão `unica=False`. app/core/observ.py:94-95,143-158; app/core/credenciais.py:115-116.

**5. Outros escritores**

- A gravação permanece centralizada em `evento`. app/core/observ.py:158.
- **Fila 3:** `registrar_log` e `_trilha` de credenciais recuperam o usuário da requisição e o passam explicitamente. A célula também guarda o autor recuperado da requisição para uso posterior na trilha. app/core/auditoria.py:19-22; app/core/credenciais.py:112-119; app/ponto/portas/celula.py:1757-1759; app/ponto/services/fechamento.py:1618-1624.
- Uso desses caminhos com usuário de outro schema [nao verificado].

**6. Prova**

- M1 e M4 caíram no teste do provisionamento. M2 caiu no clique comum e M3 na precedência do autor explícito. x_4_prova.txt:2-5,10-11; app/tenants/test_control_plane.py:53; app/core/tests/test_trilha_com_contexto.py:66,81.
- M5 reproduziu as 12 falhas e erros. M6 e M7 caíram no selo dos horários. Os detalhes individuais das exceções permanecem [nao verificado]. x_4_prova.txt:6-8.
- O caso de origem passa pela view real, middleware da trilha, provisionamento e consulta dentro do cliente criado. O teste monta `request.tenant` manualmente e confere usuário vazio, ator e IP. A coincidência dos dois IDs não é afirmada pelo teste. app/tenants/test_control_plane.py:12,40-53.

**7. Teto — BLOQUEIA**

- Produto: **14/16** linhas.
- Testes: **22/20** linhas. São 10 da trilha, 10 do painel e 2 do selo de horários. x_1_cura.patch; app/docs/CORTES.md:3680.
- Contagem pelo diff fornecido. Conferência independente por `git diff --numstat` [nao verificado], pois a cópia está sem metadados Git.

**8. Importação e CORTES**

- A importação tardia evita acessar `connection` nos testes sem requisição. Em produção, a conexão já está configurada; nenhum efeito novo identificado. app/core/observ.py:109-127; app/config/settings/saas.py:83-93.
- **Fila 4:** a isenção abrange documentos com horários ainda vigentes, como o corte da madrugada de 26/12. A consulta oficial continua coberta pelo selo. app/docs/CORTES.md:2468-2469; app/docs/CRONS.md:35-42; app/core/tests/test_crons_na_documentacao.py:64-85,103-104.

## 29/12 14:54 · sessao 3a1d5e742958 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 6 | fila 4 | commit 982f7d24e9ff2e7f099b59fc237bd92029208671 | proximo: Ronald decidir o destino da obra | onde: bin/runner_bancada/teste.py:981

**AVISO AO RONALD:** 326 pontos OK informados, 2 falhas contabilizadas e 885 faltantes na parte 2. Parte 1 sem conta disponível. Quatro grupos com OK interno, oito chamadas sem saída verde, 27/28 defeitos pegos. Código 489 linhas, teste 1.000. Recomendação: encerrar. `x_4_rodada.txt:1-9`, `teste.py:1000`, `orquestrador.py:367`, `trabalho.py:122` [nao verificado]

### Os sete bloqueios anteriores

1. **FECHADO — caso 07.** Disputa a vaga com o trabalho vivo e sem saída da execução. M13 caiu em A07. `teste.py:345-366`, `defeitos_1.log` [nao verificado]
2. **ABERTO — descoberta.** Incluiu preparo, escritas e concorrentes distintos. A cobertura inteira continua sem demonstração. `teste.py:608-720` [nao verificado]
3. **ABERTO — contagem.** Melhorou a confirmação da morte e a conferência intermediária. Ainda há situações de contagem incorreta. `teste.py:114-128,225-239,942-954` [nao verificado]
4. **FECHADO — leitor impedindo commit da abertura.** A transação exclusiva precede a abertura e a conferência final do prazo. M24 caiu em D4_LEITOR. `trabalho.py:15-44`, `defeitos_2.log` [nao verificado]
5. **FECHADO — erro do filho.** O pai recolhe antes da recuperação e antes de reservar novamente. M18 caiu em D5. `orquestrador.py:318-333`, `defeitos_2.log`
6. **ABERTO — mutantes.** M01 falhou no próprio controle verde. `teste.py:432-438,177-178`, `defeitos_1.log:1` [nao verificado]
7. **ABERTO — limpeza.** O órfão anterior ao registro ganhou prova, mas a limpeza pode sinalizar processos de outra rodada. `teste.py:26,241-262,764-778` [nao verificado]

Reinicialização normal e grupo já recolhido continuam **FECHADOS**, pelas provas D6 e D7. Reinicialização física [nao verificado]. `teste.py:540-558`, `defeitos_2.log` [nao verificado]

### D1 a D8

| Pedido | Veredito | Evidência |
|---|---|---|
| D1 | FECHADO | `trabalho.py:15-44`, `orquestrador.py:148-159` |
| D2 | FECHADO | `orquestrador.py:300-333`, `teste.py:507-527` | [nao verificado]
| D3 | FECHADO | `teste.py:345-366` | [nao verificado]
| D4 | ABERTO | Descoberta interrompida e equivalência dos caminhos sem prova completa. `teste.py:704-715,925-954` | [nao verificado]
| D5 | ABERTO | Contagem e identidade da morte ainda vulneráveis. `teste.py:225-239,942-954` | [nao verificado]
| D6 | ABERTO | M01 sem controle verde. `teste.py:432-450,844-848` | [nao verificado]
| D7 | ABERTO | Identidade compartilhável e limpeza sem prazo próprio. `teste.py:26,241-262` | [nao verificado]
| D8 | ABERTO | Divisão implementada, cobertura e encerramento incompletos. `teste.py:925-986` | [nao verificado]

### Os seis bloqueios desta volta

- **B1 — descoberta incompleta.** Cada parte refaz sua descoberta independentemente. A parte 1 terminou rc=75 sem resumo. A parte 2 deixou 885 pontos conhecidos. Igualdade das listas iniciais [nao verificado]. `teste.py:925-933`, `x_4_rodada.txt:2-3` [nao verificado]
- **B2 — conta incorreta.** Se SIGALRM chegar após incrementar PONTOS e antes de retirar o ponto da fila, esse mesmo ponto entra também em FALTARAM. Se chegar após incrementar faltaram, pode contá-lo duas vezes. `teste.py:942-954,977-985` [nao verificado]
- **B2 — identidade da morte.** Um PID reutilizado por outro filho da mesma rodada pode aproveitar a saída SIGKILL anterior. A primeira conferência ignora o instante de nascimento e a identidade da autorização. `teste.py:225-228`, `orquestrador.py:306` [nao verificado]
- **B3 — M01.** O controle lança A normalmente e depois cria deliberadamente outro processo com o mesmo token. A conferência genérica reprova os dois nascimentos, mesmo quando a segunda abertura foi recusada corretamente. `teste.py:177-178,432-438,740-748` [nao verificado]
- **B4 — processo alheio.** Duas chamadas que herdem o mesmo BANCADA_GRUPO compartilham a identidade. Quando uma termina, sua limpeza pode matar a outra e seus descendentes. A leitura de `/proc/*/environ` também alcança processos alheios. `teste.py:25-26,241-262,981` [nao verificado]
- **B5 — teto.** Uma chamada pode ultrapassar 600 segundos durante a limpeza, pois SIGALRM fica bloqueado no fechamento e a última limpeza roda fora da vigia, sem limite de espera. `teste.py:217-223,241-262,919,980-986` [nao verificado]
- **B6 — provas incompletas.** O grupo dois pode passar com execuções sucessivas. Basta o primeiro terminar antes de o segundo disputar a vaga. A conferência final genérica também deixa F5, F6 e F7 dependentes de cenários específicos. `teste.py:171-199,468-475,693-700` [nao verificado]

### Casos, contagem e grupos

- **Caso 07:** pega a liberação imediata da vaga. Uma liberação indevida posterior às primeiras consultas dos recuperadores ainda pode escapar, porque a barreira é liberada logo depois delas. `teste.py:357-366` [nao verificado]
- **Doze casos:** controles verdes demonstrados para 01, 03, 04, 05, 07, 08, 09, 10, 11 e 12. Casos 02 e 06 [nao verificado]. Zero adiados. A conta formal da parte 1 [nao verificado]. `teste.py:792-839,844-874`, `x_4_rodada.txt:2,8-9` [nao verificado]
- **Quedas:** descoberta inicial da parte 2 soma 356 pontos. Seus 326 OK, uma tentativa com Prazo e uma falha de teto foram registrados. FALHARAM mistura falha de ponto e falha da rodada. O total das duas partes [nao verificado]. `quedas_2.log:1-23`, `teste.py:985` [nao verificado]
- **FALTARAM:** inclui a fila conhecida. Uma interrupção durante a descoberta inicial deixa modos ainda inexplorados apenas em RAMOS_SEM_EXPLORAR. `teste.py:916,926-933,982-985` [nao verificado]

| Grupo | Resultado informado | Conferência |
|---|---|---|
| dois | OK interno, rc137 | Simultaneidade insuficientemente provada. `teste.py:468-475` | [nao verificado]
| sem_espaco | OK interno, rc137 | Exige 82, diagnóstico e consumo preservado. `teste.py:565-596` | [nao verificado]
| ocupado | OK interno, rc137 | Exige 81 e nenhuma abertura nova. `teste.py:568-589` | [nao verificado]
| estragado | Dois OK internos, rc137 | Truncamento e alteração, restauração e abertura posterior. `teste.py:582-596` | [nao verificado]
| defeitos | 27/28, rc137 nas duas partes | 27 REDs aceitos após controle verde. `teste.py:842-875` | [nao verificado]

Saídas dos grupos em `x_4_rodada.txt:4-9`. Causa dos rc137 [nao verificado].

### Regressões, proibido e fila

A conferência de ABERTURA_INCERTA melhorou: exige ausência de abertura, consumo correspondente e execução. Regressão operacional adicional das sete regras [nao verificado]. `teste.py:183-195` [nao verificado]

**Fila 4**

- Prazo ocupado aceito pela prova até 1,5 segundo, acima do segundo contratado. `teste.py:569-574` [nao verificado]
- Reutilização explícita do boot-id antigo continua possível. `orquestrador.py:75-85,358`
- Hard link preexistente em raiz artificialmente marcada ainda permite escrita externa. `orquestrador.py:62-68,96`
- Ruff reportou 12 erros. `x_4_rodada.txt`, `teste.py:358,685,746,867` [nao verificado]

Identidade Git da cópia [nao verificado], pois não há metadados Git disponíveis. Nenhum teste executado ou arquivo alterado nesta verificação. [nao verificado]

_8448 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
