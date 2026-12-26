# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 13:40** · publicado em **26/12/2026 13:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 13:40 · sessao f67441185279 · FOLHA-GESTAO-ETAPA-2 · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: aguardar os tres pre-requisitos e abrir os RED da A1 | onde: app/docs/BACKLOG.md:3056

# Dossiê — FOLHA-GESTAO-ETAPA-2, parte A

A construção pode aproveitar o retrato existente, sua autoridade de recorte, os componentes da casa e as portas atuais do TXT. O principal trabalho da A1 é separar a leitura necessária aos contadores da montagem das linhas e dos detalhes individuais. A A2 aproveita leitores e operações que já existem. (app/folha/views_gestao.py:55, app/folha/views_retrato.py:132, app/folha/views.py:128)

O dossiê considera o impacto declarado de 581 colaboradores e a capacidade pretendida de 5.000. Tempos reais, distribuição atual dos motivos e resultados de execução dos testes estão [nao verificado]. (app/docs/CORTES.md:2193)

## 1. Mapa do aval

### A1 — Recolher e abrir

| Pedido | Existe hoje | Falta |
|---|---|---|
| Motivos com número, fechados | Seis motivos, com contagem e links | Apresentação recolhida com carregamento sob demanda. app/folha/retrato_folha.py:1034 |
| Pessoa numa linha | Nome, posto, motivo, responsável e dias | Seta de expansão e escala na linha. app/templates/folha/_gestao_lista.html:6 |
| Dias ao abrir a pessoa | Motivos diários com datas gravadas e alternativa textual | Carregar e apresentar somente quando a pessoa for expandida. app/folha/views_gestao.py:27 |
| Abrir até a pessoa com motivo escolhido ou busca | Recorte por `tipo` e busca universal `q` | Abrir automaticamente o nível das pessoas. app/folha/views_retrato.py:224 |
| Entram e Rescisão diretamente por pessoa | Baldes próprios e lista de pessoas | Paginação e apresentação direta desses baldes. app/folha/retrato_folha.py:126 |
| Paginação | Central pagina colaboradores em 25 e Resolver em 50 | A Folha materializa todas as linhas. app/chamados/services/painel.py:497, app/chamados/views_resolver.py:96, app/folha/views_gestao.py:65 |
| Igualdade entre motivo e pílula | Ambos usam o eixo `tipo` e o mapa de motivos da gestão | A apresentação agrupada precisa consumir essa mesma lista. app/folha/retrato_folha.py:1060 |
| Nome abre a gaveta atual | Já implementado, levando mês e ano | Preservar o clique independente da seta. app/templates/folha/_gestao_lista.html:10 |
| PDF completo do recorte | Já implementado | Manter independente da paginação e das expansões. app/folha/views_retrato.py:416 |

### A2 — O que falta do Fechamento

| Pedido | Situação da cópia |
|---|---|
| Escala | Já carregada em `_cadastro`, inclusive para o filtro e PDF. Falta expor na linha da Folha. app/folha/views_retrato.py:89 |
| Raio-X | Existe a rota `retrato_raiox`, que usa o mesmo recorte. Falta seu atalho na Folha. app/folha/views_retrato.py:517 |
| Legenda | Existe `legenda_dos_leds()` e seu partial. Falta incluir na Folha. app/folha/retrato_folha.py:1330, app/templates/folha/_retrato_barra.html:132 |
| Dias/Saldo | O parâmetro funciona. Falta o quadro que mostra e permite desligar a seleção. app/folha/retrato_folha.py:714, app/folha/retrato_folha.py:1095 |
| Trabalhadas, noturnas, extras e DSR | Os quatro campos existem no fechamento gravado e são apresentados na antiga. app/templates/ponto/_fech_linha.html:49 |
| Gerar TXT na gaveta | Atalho atual navega ao Exportar. Prévia, retidos, conferência e geração existem. app/folha/views_gestao.py:40, app/folha/views.py:340 |
| Recalcular e Reavaliar vazios | Existem como POST no Fechamento anterior. Permanecem lá. app/templates/ponto/fechamento.html:91 |
| Fechar e reabrir | Os formulários estão dentro de um bloco escondido. app/templates/ponto/fechamento.html:167, app/templates/ponto/fechamento.html:224 |

Há duas referências antigas distintas. O Fechamento do menu abre o Retrato. A tela anterior, em `ponto/fechamento.html`, contém os comandos de escrita e as colunas de horas. A Folha reaproveita principalmente o primeiro para leitura e a segunda como referência das horas gravadas. (app/templates/base.html:153, app/templates/folha/_retrato_barra.html:95, app/templates/ponto/_fech_linha.html:49)

## 2. Leitores, escritores e autoridades

### Dados

| Campo | Autoridade e escritor | Leitores relevantes |
|---|---|---|
| Universo mensal, `status`, `motivo` | `classificar_export`, publicado por `fora_da_folha` e `montar_linhas` | Retrato, Folha, PDF e Raio-X através de `_recorte_da_barra`. app/folha/export.py:881, app/folha/retrato_folha.py:1380, app/folha/views_retrato.py:132 |
| JSON do retrato | `lavrar_retrato_folha`, por empresa/mês/ano | `linhas_do_retrato`. app/folha/management/commands/lavrar_retrato_folha.py:77, app/folha/retrato_folha.py:135 |
| `tipo` | `_tipo_cru`, usando motivo e causa gravada | `tipo_da_linha`, `recortar`, `motivo_da_gestao`. app/folha/retrato_folha.py:422, app/folha/retrato_folha.py:542, app/folha/retrato_folha.py:1060 |
| `causa_espelho` | Escritor do fechamento, lido em lote pelo lavrador | `_causas_gravadas`. app/folha/retrato_folha.py:1348 |
| `dono` | Fio publicado pela fonte e gravado pelo lavrador | `fio_da_linha`, `dono_da_linha`, `responsavel_da_gestao`. app/folha/retrato_folha.py:1430, app/folha/retrato_folha.py:479, app/folha/retrato_folha.py:511 |
| `datas`, `dias`, `motivos_por_dia` | Dias publicados pelos retentores da folha | `no_periodo`, `motivos_diarios`, lista, PDF e gaveta. app/folha/retrato_folha.py:1380, app/folha/retrato_folha.py:1516, app/folha/retrato_folha.py:103 |
| `saldo` | `_saldo_cru`, gravado pelo lavrador e recortado por `no_periodo` | `saldo_da_linha` e `recortar`. app/folha/retrato_folha.py:436, app/folha/retrato_folha.py:552 |
| Nome, CPF, posto, praça | Cadastro do colaborador e posto do vínculo ativo | `_cadastro` e filtro universal. app/colaboradores/views.py:1551, app/colaboradores/views.py:1638, app/folha/views_retrato.py:89 |
| Escala | `EscalaColaborador`, incluindo escrita pela porta de vínculo | `_cadastro`, que escolhe vínculo ativo mais recente. app/colaboradores/services/vinculo.py:317, app/folha/views_retrato.py:104 |
| Horas e DSR | `FechamentoMensal`, escrito pelo serviço de fechamento | Tela anterior e seu painel individual. app/ponto/services/fechamento.py:1233, app/ponto/services/fechamento.py:1382, app/ponto/services/fechamento.py:1403, app/templates/ponto/partials/painel_fechamento.html:32 |

### Endereço e filtros

| Parâmetro | Quem escreve e quem lê |
|---|---|
| `empresa` | Seletor, links da barra e preferência do usuário. `_recorte_da_barra` lê e chama `PreferenciaUI.set_pref`. app/templates/folha/gestao.html:14, app/folha/views_retrato.py:156, app/colaboradores/models.py:212 |
| `mes`, `ano` | Seletor, setas e campos ocultos. Leitura sanitizada pelo recorte, com competência corrente dada por `janela_atual`. app/folha/views_retrato.py:179, app/templates/folha/gestao.html:21 |
| `f` | Pílulas dos três baldes, via `_pilula` e `_alterna`. Leitura por `ler_grupos` e `recortar`. app/folha/retrato_folha.py:899, app/folha/retrato_folha.py:930 |
| `tipo` | Pílulas de Motivo. Um motivo pode representar vários tipos. app/folha/retrato_folha.py:1034, app/folha/retrato_folha.py:1077 |
| `dono` | Pílulas de Responsável. Leitura por `dono_da_linha`. app/folha/retrato_folha.py:702, app/folha/retrato_folha.py:1089 |
| `saldo` | Links do quadro Dias no Fechamento, ou endereço digitado. Leitura atual já funciona na Folha. app/folha/retrato_folha.py:1020, app/folha/retrato_folha.py:714 |
| `q`, `de`, `ate`, `praca`, `posto`, `escala`, `estado`, `comp` | Contrato universal de filtros. `ler` normaliza, `aplicar` consome os campos pertinentes. app/core/filtro.py:34, app/core/filtro.py:68, app/core/filtro.py:159 |
| `de_data`, `ate_data` | Calendário universal. Na Folha são entregues a `no_periodo` para contar dias. app/templates/core/_filtro_campos.html:49, app/folha/views_retrato.py:225 |
| `parcial` | Pedido HTMX da lista. A view escolhe o template parcial e devolve a barra e os chips por OOB. app/folha/views_retrato.py:281, app/folha/views_gestao.py:61, app/templates/folha/_gestao_parcial.html:1 |

Paginação e identificação do fragmento a expandir serão parâmetros de apresentação. O conjunto filtrado continuará vindo de `_recorte_da_barra`. O precedente é `Paginator.get_page` na Resolver. (app/chamados/views_resolver.py:96, app/folha/views_retrato.py:132)

## 3. Contratos de entrada dos números

| Número exibido | Fonte | Unidade, universo e exclusões |
|---|---|---|
| Total Folha | `len(universo)` | Pessoas do retrato após empresa, competência e filtro universal. app/folha/retrato_folha.py:1091 |
| Falta resolver | `_balde == 'bloqueado'` | Pessoas retidas, excluídas Entram e Rescisão. app/folha/retrato_folha.py:126 |
| Entram | `_balde == 'entram'` | Pessoas cujo status gravado é `entra`. app/folha/retrato_folha.py:128 |
| Rescisão | `_balde == 'modulo_proprio'` | Pessoas com motivo `rescisao_modulo_proprio`. app/folha/retrato_folha.py:35, app/folha/retrato_folha.py:130 |
| Número do motivo | `len(recortar(...))` | Pessoas bloqueadas classificadas em um motivo, com a precedência do retrato. app/folha/retrato_folha.py:1042, app/folha/retrato_folha.py:1081 |
| Dias da pessoa | `dias` e `datas` gravados | Dias que retêm na competência ou período escolhido. Vazio quando a fonte carece de dias ou quando nenhum está na janela. app/folha/retrato_folha.py:1516 |
| Dias/Saldo | `saldo_da_linha` | Contagem de pessoas por faixa de 1, 2–5, 6 ou mais dias e Cadastro. Exclui Entram e Rescisão. app/folha/retrato_folha.py:312, app/folha/retrato_folha.py:465 |
| Trabalhadas | `FechamentoMensal.horas_trabalhadas` | Horas decimais da pessoa e competência. app/ponto/models.py:417 |
| Noturnas | `horas_noturnas` | Horas decimais gravadas. app/ponto/models.py:418 |
| Extras | `horas_extras` | Total gravado de horas extras. app/ponto/models.py:419 |
| DSR | `horas_reflexo_dsr` | Horas de reflexo DSR, campo usado pela antiga. app/ponto/models.py:472, app/templates/ponto/_fech_linha.html:52 |
| Entram e retidos da gaveta TXT | `dias_que_seguram` | Pessoas da empresa e competência, pelo veredito atual do Exportar. Aqui os retidos incluem rescisão. app/folha/views.py:358, app/folha/fora_da_folha.py:129 |

As quatro horas devem ser lidas da competência inteira, mesmo com o período de Dias selecionado. Ausência de `FechamentoMensal` deve aparecer como ausência de dado. Zero gravado é apresentado como zero. O modelo tem unicidade por colaborador/mês/ano. (app/ponto/models.py:417, app/ponto/models.py:490, app/docs/LEIS.md:95)

## 4. A1 — Custo e carregamento

### O que acontece hoje

1. `_recorte_da_barra` carrega os retratos completos da competência.
2. `_cadastro` enriquece todas as linhas.
3. O filtro universal e `no_periodo` constroem o universo.
4. `recortar` e `ordenar` produzem a lista.
5. `quadros_da_gestao` faz os recortes das pílulas.
6. `_linha` é chamada para cada pessoa visível e monta motivos diários, LED, responsável e detalhes.
7. O template renderiza todas as pessoas e datas.

(app/folha/views_retrato.py:198, app/folha/views_retrato.py:224, app/folha/views_gestao.py:27, app/folha/views_gestao.py:55, app/templates/folha/_gestao_lista.html:8)

### Consultas pela leitura estática

Sejam `E` o número de empresas visíveis e `C` o total de competências corrente/anterior dessas empresas, com `C ≤ 2E`.

| Operação | Consultas explícitas |
|---|---:|
| Empresas visíveis | 1 |
| Preferência | Variável conforme leitura, criação ou atualização |
| Empresa específica | Até 1 |
| Retratos da competência | 1 |
| Cadastro e escalas | 2 com pessoas, 0 sem pessoas |
| Frescor, nova leitura de empresas | 1 |
| Frescor, retrato e máximo de atualização do fechamento | 2 por empresa/competência |

(app/folha/views_retrato.py:89, app/folha/views_retrato.py:156, app/folha/views_retrato.py:198, app/folha/retrato_folha.py:1606, app/colaboradores/models.py:205)

Com pessoas, o subtotal do caminho explícito é `5 + 2C + consulta da empresa específica + operações da preferência`. Autenticação, permissões, contexto do template e infraestrutura podem acrescentar consultas. Total SQL da requisição medido em execução [nao verificado].

O teste existente compara o número de consultas com retrato cheio e reduzido. Ele cobra estabilidade por quantidade de pessoas, sem fixar um total absoluto. (app/folha/tests/test_gestao_folha.py:345)

### O que cresce com 5.000 pessoas

- Tamanho dos JSON recuperados, objetos de cadastro e vínculos carregados. (app/folha/models.py:383, app/folha/views_retrato.py:89)
- As passadas em memória dos filtros e dos contadores, e a ordenação da lista. (app/core/filtro.py:159, app/folha/retrato_folha.py:749, app/folha/retrato_folha.py:881)
- Leitura das datas para o período, quando ativo, e das tarefas publicadas ao desenhar responsáveis. (app/folha/retrato_folha.py:1516, app/folha/retrato_folha.py:612)
- Até 5.000 chamadas a `_linha`, com todos os motivos diários e respectivas datas indo para o HTML inicial. (app/folha/views_gestao.py:65, app/folha/retrato_folha.py:103)

### Carregamento mínimo

| Abertura | Trabalho necessário |
|---|---|
| Tela | Ler retrato, cadastro necessário aos filtros, recorte e contadores. Renderizar os cabeçalhos dos motivos. |
| Motivo | Ler o mesmo recorte com o eixo `tipo` correspondente, paginar e projetar somente as pessoas da página. |
| Pessoa, pela seta | Ler a linha pertencente ao recorte, os pares diários gravados e a alternativa textual. A A2 acrescenta uma consulta ao fechamento gravado. |
| Pessoa, pelo nome | Abrir a gaveta atual. |

Proposta baseada nos leitores existentes e na paginação da Resolver. (app/folha/views_retrato.py:132, app/folha/retrato_folha.py:1060, app/chamados/views_resolver.py:96, app/templates/folha/_gestao_lista.html:10)

A paginação pode ocorrer em memória, pois `RetratoFolha.linhas` é JSON. Com páginas de 50, um motivo de 5.000 pessoas teria 100 páginas e até 50 linhas projetadas por abertura. O universo necessário aos filtros continua sendo lido integralmente. A contagem de 50 é uma escolha técnica apoiada no precedente da Resolver. (app/folha/models.py:383, app/chamados/views_resolver.py:96)

### Molde da Central e do Exportar

A Central reúne chamados previamente filtrados por colaborador, pagina pessoas e busca objetos apenas para a página. A seta alterna o atributo `hidden`, portanto os detalhes da página já vieram no HTML. A Folha pode aproveitar o desenho visual e postergar também a obtenção dos detalhes. (app/chamados/services/painel.py:449, app/templates/chamados/partials/_lista_resumo.html:84)

O Exportar usa `<details>` e `<summary>`, com número igual ao tamanho da lista de retidos do motivo. Também monta os detalhes antecipadamente. (app/folha/views.py:421)

### Pílula, motivo e soma

Cada motivo corresponde a uma partição dos tipos gravados:

- Batida — `nao_bate`.
- Escala — `escala`, `folga`, `sem_escala`.
- Ausência — `falta`, `ferias`.
- HE — `hora_extra`.
- Cadastro — `cadastro`.
- Sem causa — `sem_causa`.

(app/folha/retrato_folha.py:1034)

O cabeçalho e a pílula devem consumir o mesmo resultado de `recortar` para o motivo. Cada pessoa bloqueada pertence a um único grupo. A soma desses grupos reproduz Falta resolver antes da paginação. (app/folha/retrato_folha.py:1042, app/folha/retrato_folha.py:1081, app/folha/tests/test_gestao_folha.py:131)

**Achado de borda:** com Entram ou Rescisão selecionado, o código atual conserva `f` ao contar os motivos. Isso zera e esconde essas pílulas, embora Falta resolver ainda tenha seu próprio número. Para cumprir literalmente a igualdade solicitada, inclusive nesses estados, as pílulas de motivo podem apontar para o recorte correspondente de bloqueados, enquanto a lista principal apresenta diretamente o balde selecionado. O filtro e a contagem continuam compartilhados. (app/folha/retrato_folha.py:899, app/folha/retrato_folha.py:1077)

Outro caso a preservar é `?tipo=escala`, que seleciona somente um tipo dentro do motivo Escala. Existe teste específico para esse endereço. A expansão automática deve respeitar o subconjunto selecionado. (app/folha/tests/test_gestao_folha.py:146)

## 5. A2 — Gerar TXT pela gaveta

### As portas existentes

| Porta | Permissão e função |
|---|---|
| `GET /folha/exportar/` | `editar_folha`. Desenha os seletores. app/folha/views.py:118 |
| `/folha/exportar/preview/` | `ver_folha`. Calcula a prévia atual e os retidos. app/folha/views.py:340 |
| `GET /folha/exportar/estado/` | `ver_folha`. Lê o estado da conferência. app/folha/views.py:322 |
| `POST /folha/exportar/gerar/` | `editar_folha`. Executa a geração real. app/folha/views.py:128 |
| Atalho da Folha | Tela exige `ver_folha` e `ver_saude_sistema`, atalho exige ainda empresa específica e `editar_folha`. app/folha/views_gestao.py:21, app/folha/views_gestao.py:47 |

Endereços registrados em `app/folha/urls.py:23`.

A gaveta do TXT deve reaproveitar a prévia existente, com a condição do atalho aplicada também no servidor ao abrir o fragmento. O componente `abrirDrawer` já faz a requisição ao ser chamado. (app/folha/views.py:340, app/templates/core/_drawer_generico.html:12)

### Onde está a conta pesada

A prévia chama `dias_que_seguram`, que chama `classificar_export` e reúne os dias de quem está retido. Depois agrupa todos os retidos e monta a tabela. É esse caminho que deve ficar atrás da abertura da gaveta. (app/folha/views.py:358, app/folha/fora_da_folha.py:129)

Existe ainda a atualização do estado da porta. Quando pronta e com a trava de HE habilitada, `bloco_do_estado` pode chamar `classificar_export` caso os itens estejam ausentes. Esse pedido também pertence ao conteúdo da gaveta. (app/folha/porta_export.py:1430)

### Sequência da geração que precisa ser conservada

| Passo | Verificação ou operação |
|---|---|
| 1 | Permissão, POST e sanitização da empresa/competência. app/folha/views.py:128 |
| 2 | Trava de entrega e conferência do carimbo. app/folha/views.py:163 |
| 3 | Carimbo verde vigente do dia e da tentativa correspondente. Estados restantes recusam ou aguardam medição. app/folha/porta_export.py:1377 |
| 4 | Configuração da integração Domínio. app/folha/views.py:169 |
| 5 | Existência de fechamento aberto ou aprovado. app/folha/views.py:180 |
| 6 | Recalcular em memória, com `somente_leitura=True`, e classificar pelo juiz atual. app/folha/views.py:204 |
| 7 | Aprovar os elegíveis que satisfazem as travas de aprovação. `conta_vazia` está dispensada do carimbo automático. app/folha/views.py:217, app/folha/export.py:875 |
| 8 | Montar linhas com os mesmos itens e fechamentos que produziram o veredito. app/folha/views.py:255 |
| 9 | Recusar arquivo vazio ou layout inválido. app/folha/views.py:259 |
| 10 | Montar conteúdo, nome canônico, auditoria, registro vigente e avisos. app/folha/views.py:281 |

O próprio comando de geração executa a apuração em memória. A restrição de cálculo ao abrir a tela é atendida ao manter essa operação no POST autorizado. (app/folha/views.py:204, app/docs/CORTES.md:2193)

### O destino da resposta

Há quatro saídas que a construção precisa considerar.

- Sucesso retorna arquivo `attachment` em resposta HTTP normal. O formulário convencional de download pode ser aproveitado dentro da gaveta. (app/folha/views.py:286, app/folha/views.py:301)
- Recusas comuns usam `recusou`, que aponta para Exportar com empresa, mês e ano. A origem Folha deve mudar esse destino para o recorte integral da Folha. (app/folha/views.py:148)
- Parâmetros inválidos têm retorno anterior à construção de `volta`. Precisam do destino apropriado quando a origem válida for Folha. (app/folha/views.py:142)
- A recusa especial quando todos estão retidos por HE devolve HTML com a lista de casos e link de volta. Deve conservar a mensagem e os links de HE na experiência da Folha, aproveitando o bloco atual da gaveta. Trocar apenas a variável `volta` seria insuficiente nesse ramo. (app/folha/views.py:262)

O envelope `contexto_volta` e `destino_volta` oferecem a base existente para preservar e validar a origem. O formulário da prévia hoje envia somente CSRF, empresa, mês e ano. A origem Folha precisa viaj

[truncado em 20000 de 36397 caracteres]

## 26/12 13:37 · sessao 439c0e4f8b90 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 10 | proximo: devolver as duas divergencias ao chat antes de consolidar o contrato | onde: app/docs/LEIS.md:109

## DIVERGENCIA

**1. Identificação da pessoa pela matrícula Domínio.**

- Aval: “barra so quem esta no arquivo mensal vigente daquela competencia, lido do conteudo guardado, com o codigo Dominio” (`x_1_aval.txt:4`).
- Regra viva: “Chave de match SEMPRE CPF ou nome completo. NUNCA matricula” (`CLAUDE.md:126`, `app/docs/LEIS.md:109`).

Ler o código presente no arquivo é permitido. Usá-lo isoladamente para estabelecer a identidade da pessoa contraria a L-080, que o aval não emenda. O precedente do `classificar_export` também não dispensa essa lei (`app/folha/export.py:1122-1127`).

**2. Exibição de mensal substituído na tela.**

- Aval: “a tela diz qual arquivo e quando” (`x_1_aval.txt:5`).
- Regra viva: versões anteriores “NUNCA na UI -- consulta pelo HAIKU-EXPORT” (`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`).
- Corte O100: versões anteriores ficam “em silencio e fora da UI”; versão, data e hash ficam no registro interno (`app/docs/BACKLOG.md:1445`).

O TRES-RESPOSTAS dispensa o DINHEIRO item 3 para os arquivos de rescisão e preserva a regra do mensal. A exibição de metadados do mensal substituído exige explicitar essa exceção (`x_2_aval_emendado.txt:7`).

## OBSERVACAO

**1. K10 confirmado, inclusive a precedência das fontes.**

`competencia_ja_paga(..., fonte=True)` devolve uma única fonte:

- `'exportacao'`, se K6 reconhecer TXT vigente;
- `'paga_fora_do_sistema'`, se houver marca ativa;
- `None`, nos demais casos.

O `if/elif` confirma que o TXT prevalece quando ambos existem. (`app/folha/services/competencia_paga.py:23-63`).

A marca independente pode ser lida em `CompetenciaPagaForaDoSistema`, filtrando empresa, mês, ano e `ativo=True`. Seus escritores são `marcar` e `desfazer`. O aval preserva corretamente o K10 e esses escritores (`app/folha/models.py:77-99`, `app/folha/services/competencia_paga.py:94-137`).

**2. Como o `classificar_export` reconhece quem foi entregue.**

Essa leitura ocorre especificamente no tratamento da HE pendente, quando a empresa tem a trava e a janela de HE ativas. O código consulta `competencia_entregue(..., registro=True)`, percorre o conteúdo guardado, chama `partes_da_linha` e recolhe exclusivamente matrículas dos registros `10`. Compara-as ao código atual do colaborador preenchido com zeros até dez posições (`app/folha/export.py:1111-1134`).

A leitura fornece presença de um código no arquivo. O contrato precisa distinguir essa informação da identidade histórica da pessoa, conforme a L-080 (`app/docs/LEIS.md:109`).

**3. Casos de identificação no arquivo.**

| Caso | Resultado pelo código atual | O contrato precisa especificar |
|---|---|---|
| Pessoa com somente falta | Encontrada pelo registro `10` que antecede os registros `11`. | Reutilização do leitor existente. |
| Pessoa elegível sem nenhuma linha | Ausente do conteúdo, mesmo podendo ter recebido o carimbo de aprovação. | Distinguir elegibilidade, ausência de eventos e entrega efetiva. |
| Código alterado após o mensal | O código atual pode deixar de encontrar a entrega anterior. | Como comprovar a identidade histórica e tratar a ausência dessa prova. |
| Duas pessoas com o mesmo código | Ambas podem ser consideradas entregues pelo mesmo registro. | Tratamento explícito da ambiguidade. |
| Dois desligamentos da mesma pessoa com o mesmo código | O TXT mensal não identifica qual desligamento corresponde à linha. | Identidade estável por pessoa, desligamento, empresa e competência. |

Fundamento: `app/folha/export.py:215-255`, `app/folha/export.py:830-858`, `app/folha/export.py:1122-1127`, `app/folha/views.py:214-249`, `app/colaboradores/models.py:311-319`, `app/colaboradores/views.py:1574-1584`.

**4. Mensal substituído e mensal invalidado são estados distintos.**

Cada geração fica em `ExportacaoDominio`, com conteúdo, nome, hash, quantidade de linhas, data e responsável (`app/folha/models.py:105-132`, `app/folha/models.py:204-219`).

- **Substituído:** existe registro mais recente na mesma tripla, considerando data e PK. Pode não possuir `invalidada_em` nem `substituida_por` (`app/folha/models.py:151-171`, `app/folha/models.py:222-260`).
- **Invalidado:** passou pela porta `invalidar`, com motivo, data, trilha do responsável e eventual referência à substituta (`app/folha/models.py:173-201`).

Se o último arquivo foi invalidado sem substituta, K6 devolve `None`. O anterior não volta a valer (`app/folha/export.py:670-709`).

A frase do aval cobre expressamente o substituído. Falta definir o destino de quem consta exclusivamente de um arquivo invalidado sem substituta, cuja importação também pode ser desconhecida (`x_1_aval.txt:5`).

**5. Caminhos na competência do desligamento.**

Considerando satisfeitas as demais condições do contrato:

| Situação | Primeira geração | Correção de rescisão |
|---|---|---|
| Antes do mensal | Gera rescisão. | Com anterior própria e motivo. |
| Mensal vigente sem a pessoa | Gera rescisão. | Permitida nas mesmas condições. |
| Mensal vigente com a pessoa | Recusa. | Recusa. Destino indicado no aval é mensal novamente ou acerto no Domínio. |
| Pessoa somente no mensal substituído | Confirmação e motivo escrito. | Falta esclarecer se a confirmação também se aplica à correção. |
| Marca ativa de pagamento externo | Recusa. | Permitida com anterior própria e motivo, desde que ausente do mensal vigente. |
| Somente no mensal invalidado sem substituta | Indefinido. | Indefinido quanto ao tratamento desse histórico. |

Fonte das transições: `x_1_aval.txt:4-7`, `x_2_aval_emendado.txt:5-7`, `app/folha/export.py:704-709`.

**6. Competência anterior e resposta à pergunta 7.**

**Sim.** O `classificar_export` atual permite que uma pessoa desligada na competência seguinte entre no mensal anterior. A exclusão ocorre quando `data_demissao <= fim_janela`. Demissão posterior ao fim dessa janela não configura rescisão daquela competência (`app/folha/export.py:54-60`, `app/folha/export.py:981-990`).

O corte H12 estabelece precisamente esse comportamento (`app/docs/BACKLOG.md:2116`).

| Competência anterior | Destino pelo aval |
|---|---|
| Sem mensal | Mensal normal. |
| Mensal vigente sem a pessoa | Mensal gerado novamente. |
| Mensal vigente com a pessoa | Informa a entrega, sem nova geração para ela. |
| Marca externa ativa | Barra a geração. |
| Pessoa somente em versão substituída | Falta explicitar como a confirmação se relaciona com a regeneração mensal. |

A entrada no mensal permanece condicionada às demais verificações do export. Regenerá-lo não garante que a pessoa produza linhas (`app/folha/export.py:991-1109`, `app/folha/export.py:838-858`).

A correção da rescisão precisa limitar-se à competência do seu próprio registro. A competência anterior tem o caminho mensal definido pelo aval (`x_1_aval.txt:6-7`).

**7. Há caminhos possíveis de duplicação.**

- Mensal antigo contém a pessoa, foi importado e depois substituído por outro sem ela. A confirmação libera a rescisão, mas o lançamento antigo pode continuar no Domínio. O motivo escrito registra a decisão sem comprovar a retirada do pagamento anterior (`x_1_aval.txt:5`, `app/folha/models.py:204-219`).
- Rescisão gerada, seguida de reativação da pessoa. A porta de reativação limpa `data_demissao`; uma futura geração mensal pode voltar a considerá-la elegível (`app/colaboradores/services/desligamento.py:315-327`, `app/folha/export.py:54-60`).
- Geração concorrente com mensal ou marca externa. A unicidade da rescisão prevista no contrato protege contra duas rescisões vigentes, porém o mensal e a marca possuem portas próprias. A conferência precisa acontecer sob a trava de entrega existente (`x_3_contrato_antes.md:38`, `app/folha/export.py:601-622`, `app/folha/views.py:164`, `app/folha/services/competencia_paga.py:101-103`).

São casos de caminho possível pelo desenho, cuja ocorrência em produção está **[nao verificado]**.

**8. Data de início e competências 10 e 11.**

Há confirmação documental de que a 10 foi paga externamente e a 11 já foi paga (`app/docs/CORTES.md:760`, `app/docs/CORTES.md:1065`, `app/docs/CORTES.md:1350`).

O contrato precisa explicitar a aplicação da data de início também quando a competência anterior é examinada. A formulação antiga verifica apenas a data do desligamento. O recorte deve respeitar a janela da empresa (`x_3_contrato_antes.md:11-18`, `app/ponto/janelas.py:66-83`).

**9. Correção, fonte do dinheiro e cortes anteriores.**

A geração integral da pessoa, preservação da versão anterior, motivo escrito e aviso de retirada do lançamento anterior são coerentes com o escritor único e a trilha exigida pela casa (`x_2_aval_emendado.txt:7`, `CLAUDE.md:26-28`).

A correção deve exigir anterior do mesmo desligamento. Uma rescisão de outro desligamento da pessoa não comprova o direito à exceção (`x_3_contrato_antes.md:34-38`).

Os demais cortes relevantes foram localizados:

- K6 por empresa e competência (`app/docs/CORTES.md:604`).
- K10 e cadastro de pagamento externo (`app/docs/CORTES.md:748`, `app/docs/CORTES.md:760`).
- HE retém somente a pessoa, com a extensão para desligados autorizada pelo TRES-RESPOSTAS (`app/docs/CORTES.md:857`, `x_2_aval_emendado.txt:6`).
- Gerar TXT não fecha a competência para o administrador (`app/docs/CORTES.md:1047-1061`).

A fonte lavrada permanece obrigatória pela L-002 e L-095. O arredondamento das diferenças de 0,6 minuto deve compartilhar a autoridade existente, conforme o contrato e a LEI-AKITA (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:115`, `app/folha/export.py:400-416`).

**10. Escopo, Proibido, Pronto, vez e teto.**

O aval da etapa 2 está disponível na cópia. Ele dispensa a medição da ENTRADA-DE-OBRA item 2 por ser pedido de produto, dispensa a espera pelo contador e condiciona a nova porta à aprovação do contrato (`app/docs/CORTES.md:2193`).

- **Proibido:** preservação do K10, do mensal e da vez está alinhada aos cortes e ao escopo literal do aval (`CLAUDE.md:31-32`, `app/docs/CORTES.md:2193`).
- **Pronto:** atualizar o contrato e marcar a parada como respondida é coerente com a etapa documental. A marca deve identificar o aval que respondeu (`.claude/skills/paradas-e-avais/SKILL.md:53-54`).
- **Vez e teto:** permanecem as duas fatias de duas voltas autorizadas no anexo anterior (`x_2_aval_emendado.txt:9`).
- **Antes do construtor:** continuam devidos o dossiê, o censo de escritores e leitores, a matriz de transições com RED e o rito de mão única (`.claude/skills/fila-e-dossie/SKILL.md:32-35`, `CLAUDE.md:163-177`).

O registro documental remanescente é compatível com `PROCUREI`, `OMITI`, `ATALHO` e a continuidade da fila. As duas divergências identificadas exigem a devolução prevista pelo próprio aval (`x_1_aval.txt:11-15`).

## NAO VERIFICADO

- Registro do RESCISAO-TRAVA-POR-PESSOA-2612-1315 e do TRES-RESPOSTAS-2612-1245 na documentação da cópia. Os textos foram examinados pelos anexos fornecidos.
- Conteúdo efetivamente importado no Domínio, pagamentos individuais, marcas atualmente ativas e ocorrência real de códigos duplicados ou alterados.
- Validação independente dos nove casos de divergência, do ensaio refeito com dados lavrados e do impacto declarado de zero minutos.
- Atualização do contrato e registro da parada das 13:05 como respondida.

Esses itens permanecem **[nao verificado]**.

## 26/12 13:37 · sessao 3c8cd27ef200 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e suite | onde: app/core/views_ia.py:1060

- **W-1** — Restauração imediata e porta exclusivamente POST. REDs `test_restaura_conversa_imediatamente_com_fetch_pendente` e `test_perguntar_so_aceita_post`. Mutantes: reintroduzir a restauração via fetch ou aceitar o GET da marca. app/templates/core/_copiloto.html:155, app/core/views_ia.py:986, app/core/tests/test_smoke_clique_ia_perguntar.py:272, app/core/tests/test_ia_catalogo_chat.py:760.
- **W-2** — Conversa preservada integralmente e consultas transitórias fora do armazenamento. Mutante: gravar incondicionalmente a pergunta e a resposta. app/core/tests/test_smoke_clique_ia_perguntar.py:313.
- **W-3** — TestCase com usuário real, JSON corrigido e auditoria conferida. **Achado:** a regra de produção já existe na BASE, portanto o teste atualizado não tem RED de produção contra ela. Mutantes: retirar `transitorio`, retirar a auditoria ou gravá-la na resposta normal. app/core/views_ia.py:1060, app/core/tests/test_ia_demora_nao_e_indisponivel.py:30.
- **W-4** — Aviso condicionado à falta de permissão. RED `test_link_do_conselho_chega_ao_json`. Mutante: retirar `if not pode_editar`. app/core/ia_catalogo.py:510, app/core/tests/test_ia_catalogo_chat.py:571.
- **W-5** — Expectativa corrigida para `['maria', 'João Reis']`. Mutante: guardar os termos originais em `_pedido_canonico`. app/core/tests/test_ia_catalogo.py:124, app/core/ia_catalogo.py:981.

REDs, mutantes e suite [nao verificado]. [nao verificado]

## 26/12 13:14 · sessao 7a94f80a1947 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e resolver incompatibilidade do selo externo ao lote A | onde: app/core/tests/test_ia_demora_nao_e_indisponivel.py:10,32,54,64

As alterações de V-1 a V-13 estão nos nove arquivos autorizados. A incompatibilidade remanescente está em um teste fora de `ARQUIVOS`, que exige o JSON anterior sem `transitorio` e usa `SimpleTestCase`, embora V-2 passe a exigir auditoria estrita com escrita no banco. [nao verificado]

## Decisões e RED-CERTO

| Decisão | Cura | RED esperado e mutante |
|---|---|---|
| V-1 | Permissão antes do desempate e busca restrita às referências ainda visíveis. `app/core/views_ia.py:946-982` | `test_ia_catalogo_chat.py:603,618`. Mutantes que antecipam a busca à permissão ou retiram o recorte de visibilidade. |
| V-2 | Auditoria estrita das falhas de interpretação, transporte, envelope e permissão. `app/core/views_ia.py:1000-1003,1059-1088` | `test_ia_catalogo_chat.py:633,667`. Mutantes que retiram a auditoria de cada fronteira ou sua propagação estrita. |
| V-3 | Recusa de arquivo conhecido reaproveita a montagem dos parâmetros auditáveis. `app/core/ia_catalogo.py:935-975`, `app/relatorios/views.py:1554-1571` | `test_ia_catalogo_arquivo.py:534`. Mutante que volta a registrar somente assunto e formato. |
| V-4 | O servidor declara `transitorio` e a tela decide a persistência por esse campo. `app/core/views_ia.py:942-943,1067-1074`, `app/templates/core/_copiloto.html:253-254` | `test_smoke_clique_ia_perguntar.py:272,343`. Mutantes que retiram a marca ou restauram a decisão pelo motivo. |
| V-5 | Limpeza do legado por arquivo ou marca obtida do servidor. As três chaves de sessão foram versionadas. `app/templates/core/_copiloto.html:156-184`, `app/core/views_ia.py:904-905,993-999`, `app/core/ia_catalogo.py:40` | `test_smoke_clique_ia_perguntar.py:272`, `test_ia_catalogo_chat.py:692,748`, `test_ia_catalogo_arquivo.py:562`. Mutantes que retiram a limpeza pela marca ou restauram qualquer chave antiga. |
| V-6 | Recortes desconhecidos ou invisíveis são recusados. Os reconhecidos usam valores cadastrais. Nomes resolvidos são canonizados e CPF ambíguo conserva apenas referências autorizadas para o desempate. `app/core/ia_catalogo.py:979-1008,1038-1051,1100-1109` | `test_ia_catalogo_chat.py:703,754,778`. Mutantes que guardam o recorte digitado, aceitam universo vazio ou conservam CPF na pendência. |
| V-7 | A validação recusa filtros nulos antes dos leitores. `app/core/ia_catalogo.py:845-865` | `test_ia_catalogo_chat.py:737`. Mutante que restaura o descarte silencioso de valores nulos. |
| V-8 | A frase informa quantos afastamentos estão abertos e até quando seus dias foram contados, independentemente das colunas. `app/core/ia_catalogo.py:219-242,283-287` | `test_ia_catalogo_arquivo.py:573`. Mutantes que retiram a declaração ou contam os dias futuros dos afastamentos abertos. |
| V-9 | A lista de assuntos depende de `diz_os_assuntos=True`. O teste anterior de 44h foi invertido. `app/core/views_ia.py:1100-1102` | `test_ia_catalogo_chat.py:546`. Mutantes que acrescentam a lista incondicionalmente ou ignoram a marca positiva. |
| V-10 | O link de leitura abre o vínculo analisado no plano de folgas, inclusive encerrado. `app/core/ia_catalogo.py:504-520` | `test_ia_catalogo.py:1398`. O teste segue o GET como usuário somente com `ver_escalas`. Mutante que restaura o link à lista de escalas vigentes. |
| V-11 | `pede_relatorio` reconhece o vocabulário solicitado e conserva a precedência da ação com anexo. `app/core/intake.py:212-221` | `test_ia_catalogo_chat.py:132,557`. Mutantes que retiram as palavras novas ou a distinção da ação com anexo. |
| V-12 | Varredura das fronteiras, leitores e valores persistidos, detalhada abaixo. | Testes de permissão, auditoria, canonização e persistência das V-1 a V-7. Seus mutantes exercitam cada fronteira. | [nao verificado]
| V-13 | Retirada de `avisos` da projeção de saldos. A antiga asserção desse campo saiu. `app/core/ia_catalogo.py:328-334`, `app/core/tests/test_ia_catalogo.py:391` | `test_ia_catalogo_chat.py:764`. Mutante que recoloca `avisos` na projeção. |

**Execução dos REDs, mutantes e suíte inteira:** [nao verificado]. [nao verificado]

## Varredura V-12

### Retornos das portas

| Caminho | Auditoria e persistência |
|---|---|
| Metadados da marca | GET autenticado com a permissão da IA. Não recebe pergunta. `app/core/views_ia.py:993-999` |
| Usuário sem ação da IA | Auditoria estrita e `transitorio=True`. `app/core/views_ia.py:1000-1003` |
| Pergunta vazia | Recusa 400. `app/core/views_ia.py:1004-1006` |
| Confirmação, cancelamento e lançamento anteriores | Conservam os caminhos das ações existentes, conforme item 4 do aval. `app/core/views_ia.py:1008-1051` |
| Desempate | Permissão e visibilidade reavaliadas, auditoria e retorno transitório. `app/core/views_ia.py:946-982` |
| Demora | Auditoria e retorno transitório. `app/core/views_ia.py:1063-1067` |
| Serviço fora | Auditoria e retorno transitório. `app/core/views_ia.py:1069-1070` |
| Envelope inválido | Auditoria e retorno transitório. `app/core/views_ia.py:1071-1074` |
| Catálogo sem pedido | Auditoria e retorno transitório. `app/core/views_ia.py:1075-1088` |
| Catálogo com pedido | Auditoria de resposta, recusa ou esclarecimento e retorno transitório. `app/core/ia_catalogo.py:1010-1137`, `app/core/views_ia.py:942-943,1089-1096` |
| Chat anterior | Resposta sem nova trilha do catálogo. `app/core/views_ia.py:1097-1105` |
| Arquivo sem permissão | Auditoria estrita antes do 403. `app/relatorios/views.py:1558-1566` |
| Arquivo desconhecido ou formato inválido | Auditoria estrita antes do 404. `app/relatorios/views.py:1567-1571` |
| Consulta recusada no clique | Auditoria pelo catálogo antes do 403. `app/relatorios/views.py:1573-1577` |
| PDF e CSV | Auditoria estrita anterior à geração e proteção `never_cache`. `app/relatorios/views.py:1547,1573-1584` |

### Leituras de pessoas

| Leitor | Universo |
|---|---|
| Resolução inicial | `get_colaboradores_visiveis` após autorização. `app/core/ia_catalogo.py:1025-1051` |
| Desempate | Visíveis cruzados com referências oferecidas. `app/core/views_ia.py:960-975` |
| Busca nominal e por referências | Queryset previamente autorizado. `app/core/ia_catalogo.py:991-1007` |
| Nomes parecidos | Mesmo queryset autorizado. `app/core/ia_catalogo.py:1093-1096` |
| Ausências | IDs das pessoas autorizadas. `app/core/ia_catalogo.py:190-214` |
| Férias | Pessoas autorizadas no leitor oficial. `app/core/ia_catalogo.py:299-302,328-329` |
| Escalas | IDs das pessoas autorizadas. `app/core/ia_catalogo.py:360-383` |
| Cadastro | Seleção sobre pessoas autorizadas. `app/core/ia_catalogo.py:448-451` |
| Conselho de escala | Propositor, diagnóstico e vínculo da pessoa autorizada. `app/core/ia_catalogo.py:475-477,504-505,547` |
| Conselho de férias | Leitor da própria pessoa e colegas novamente recortados por visibilidade. `app/core/ia_catalogo.py:569-586` |
| Arquivo | Reexecução da consulta com o usuário do clique. `app/relatorios/views.py:1573-1577` |

As buscas das ações e dos relatórios anteriores têm percursos próprios, inclusive leituras diretas de `Colaborador`. Estão fora da cura do catálogo pelo limite expresso do aval, item 4. `app/core/views_ia.py:269,354,484,567,632,690,766,814,847,892,1116,1138,1170,1199`, `app/relatorios/views.py:385,474,528,783,854,887,959,1156,1181,1270,1597`.

### Valores guardados e transportados

| Valor | Fechamento |
|---|---|
| Assunto | Chaves declaradas em `CATALOGO`. `app/core/ia_catalogo.py:831-842` |
| Tipo | Cadastro vigente ou categoria médica reconhecida. `app/core/ia_catalogo.py:657-671,1031-1036` |
| Situação | Valores declarados pelos assuntos. `app/core/ia_catalogo.py:41-44,861-865` |
| Dias | Inteiro na faixa declarada. `app/core/ia_catalogo.py:854-859` |
| Período | Datas resolvidas e serializadas. `app/core/ia_catalogo.py:47-114,876-877` |
| Saída | Enumeração fechada. `app/core/ia_catalogo.py:39,866-868` |
| Colunas | Seleção autorizada e disponível. `app/core/ia_catalogo.py:878-886` |
| Posto, praça e empresa | Nome cadastral ou ID reconhecido dentro do universo visível. `app/core/ia_catalogo.py:1038-1051` |
| Nome resolvido | Nome do cadastro. `app/core/ia_catalogo.py:979-985` |
| Nome ainda ambíguo | Palavras efetivamente utilizadas pela busca. CPF ambíguo conserva referências dos candidatos. `app/core/ia_catalogo.py:979-985,1100-1109`, `app/core/busca.py:63-64,143-150` |
| Escolhas e referências | IDs revalidados no recorte autorizado. `app/core/ia_catalogo.py:1052-1089` |
| Sessão e continuidade | Escritor único guarda o pedido canonizado e devolve esse pedido ao modelo. `app/core/views_ia.py:915-934,1052-1056` |
| Auditoria | Escritor único `_auditar`, com campos reconhecidos e `estrito=True`. `app/core/ia_catalogo.py:889-905,914-975` |
| Log técnico | Classe da exceção e duração. `app/core/views_ia.py:1063-1064` |
| Pergunta original | Segue pela ponte existente, com saneamento do histórico anterior marcado. A persistência no navegador depende do campo `transitorio`. `app/core/views_ia.py:78-112,1053-1056`, `app/templates/core/_copiloto.html:253-254` |

## Achado remanescente

`app/core/tests/test_ia_demora_nao_e_indisponivel.py:10,24,32,54,64` precisa acomodar duas exigências novas do aval:

- O retorno de falha contém `transitorio=True`.
- A auditoria estrita passa a ser obrigatória, inclusive nesses cenários simulados.

O arquivo está fora da lista autorizada. A incompatibilidade permanece para o Code, respeitando o teto desta última volta. O resultado efetivo da suíte está [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=portas do catálogo; testemunha=RBAC, leitores oficiais e auditoria existente; RED=testes acima; quem-mais-le=chat, arquivo, navegador e mensageria; juízes novos=0; padrão=Policy Enforcement Point. `app/docs/GLOSSARIO.md:33`

Conferência estática realizada com AST dos oito arquivos Python, análise sintática do JavaScript alterado e `git diff --check`. Certificação funcional e incidência em produção [nao verificado].

## 26/12 13:08 · sessao 46714c4e88f1 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda de confronto diario na sombra | onde: app/ponto/services/fechamento.py:1283-1289,1389-1506

## 1. As nove pessoas

A conta fecha em **nove pessoas com divergência nos eventos-horas do TXT**, sendo cinco na competência 10, duas na 11 e duas na 12. Fonte: x_1, linhas individuais abaixo, e x_3, seção de diferenças ainda sem explicação.

Os valores absolutos de D e M não foram impressos por x_2. O dado disponível é M menos D. Os valores absolutos ficam [a medir].

| Pessoa | Competência | Recorte | Rubrica | D (min) | M (min) | Linha de x_1 |
|---|---|---|---|---:|---:|---|
| col863 | 202610 | 21/09–16/10 | Atraso | [a medir] | D + 0,60 | `col863 ... DM.evento.atraso_diurno=0.60` |
| col946 | 202610 | 21/09–10/10 | Atraso e saída | [a medir] | D + 60,00 | `col946 ... DM.evento.atraso_diurno=60.00` |
| col963 | 202610 | 21/09–20/10 | Atraso e saída | [a medir] | D + 6,60 | `col963 ... DM.evento.atraso_diurno=6.60` |
| col963 | 202610 | 21/09–20/10 | Intrajornada | [a medir] | D − 120,00 | `col963 ... DM.evento.intrajornada_diurna=-120.0` |
| col855 | 202610 | 21/09–20/10 | Intrajornada | [a medir] | D − 120,00 | `col855 ... DM.evento.intrajornada_diurna=-120.0` |
| col951 | 202610 | 21/09–17/10 | HE feriado | [a medir] | D + 441,00 | `col951 ... DM.evento.hora_extra_feriado_diurna=441.00` |
| col909 | 202611 | 21/10–18/11 | Atraso | [a medir] | D + 0,60 | `col909 ... DM.evento.atraso_diurno=0.60` |
| col967 | 202611 | 21/10–10/11 | Atraso | [a medir] | D + 0,60 | `col967 ... DM.evento.atraso_diurno=0.60` |
| col924 | 202612 | 21/11–18/12 | Atraso | [a medir] | D + 0,60 | `col924 ... DM.evento.atraso_diurno=0.60` |
| col935 | 202612 | 21/11–15/12 | Atraso | [a medir] | D + 0,60 | `col935 ... DM.evento.atraso_diurno=0.60` |

São nove pessoas e dez ocorrências de divergência em eventos-horas, porque col963 tem duas. As referências são identificadas pelo conteúdo das linhas do anexo x_1 fornecido.

### Outros campos divergentes das mesmas pessoas

| Pessoa | Campo | M − D, minutos | Linha de x_1 |
|---|---|---:|---|
| col863 | Horas trabalhadas | +20,40 | `col863 ... DM.horas_trabalhadas=20.40` |
| col946 | Horas trabalhadas | −60,00 | `col946 ... DM.horas_trabalhadas=-60.0` |
| col946 | Atraso na entrada | +30,60 | `col946 ... DM.horas_atraso=30.60` |
| col946 | Saída antecipada | +29,40 | `col946 ... DM.horas_saida_antecipada=29.40` |
| col963 | Horas trabalhadas | −120,60 | `col963 ... DM.horas_trabalhadas=-120.60` |
| col963 | Saída antecipada | +6,60 | `col963 ... DM.horas_saida_antecipada=6.60` |
| col855 | Horas trabalhadas | −120,00 | `col855 ... DM.horas_trabalhadas=-120.00` |
| col951 | HE100 e seu subconjunto HE100 feriado | +441,00 cada | `col951 ... DM.horas_extras_100=441.00,DM.horas_extras_100_feriado=441.00` |

A divergência de col951 aparece em dois campos porque a HE de feriado integra a HE100 total. O exportador subtrai o subconjunto para obter a HE100 normal. `app/folha/export.py:437-457`.

Considerando todos os campos comparáveis de x_1, há **16 pessoas com algum DM diferente de zero**. As outras sete são col126, col457, col473, col576, col726, col746 e col954. Esta última possui divergência em falta posterior à demissão, tratada separadamente em x_3. Fonte: x_1, respectivas linhas individuais.

## 2. De onde nasce cada número

### D — dia lavrado

1. O fechamento reúne os períodos calculados pelo motor, a classificação das folgas trabalhadas, os órfãos, as faltas, os atrasos, os créditos e os mapas da grade. Entrega esses insumos ao escritor `lavrar()`. `app/ponto/services/fechamento.py:1469-1506`.
2. `lavrar()` distribui os valores pelo dia da jornada publicado pelo motor. Converte os minutos dos períodos em horas e acumula as rubricas em cada dia. `app/ponto/services/dia_pago.py:108-119,184-197,233-311`.
3. Constrói os objetos `DiaPago` e substitui as linhas existentes daquela competência e versão. O carimbo `lavrado_em` representa a última lavratura registrada. `app/ponto/services/dia_pago.py:354-383`; `app/ponto/models.py:385`.
4. A leitura rescisória determina o início da competência e a demissão inclusive. `soma_do_periodo()` soma os campos diários desse intervalo. `app/folha/services/rescisao.py:12-16`; `app/ponto/services/dia_pago.py:836-874`.

### M — fechamento em memória

1. `fechamento_lido()` chama `recalcular_fechamento_mes()` com `somente_leitura=True` e `retornar_objeto=True`. `app/ponto/services/fechamento.py:2277-2285`.
2. A apuração consulta a janela mensal, as batidas, as células, os vínculos, os feriados e as ausências do período. `app/ponto/services/fechamento.py:829-953`.
3. O resultado do motor alimenta os campos mensais, com arredondamento individual por campo. `app/ponto/services/fechamento.py:1233-1289`.
4. A leitura retorna o objeto mensal destacado, antes da persistência. A própria leitura pode devolver o gravado quando a competência está guardada. `app/ponto/services/fechamento.py:802-820,1389-1395`.

**D e M nascem das mesmas peças do motor quando apurados no mesmo ato.** A comparação feita por x_2 confronta a distribuição diária anteriormente persistida com uma leitura mensal realizada posteriormente. `app/ponto/services/fechamento.py:1463-1506`; x_2, funções `ler_diario()` e `ler_memoria()`.

### 2.1. Achado demonstrável — arredondamento da rubrica de atraso

A lavratura guarda os campos de horas com precisão de ponto flutuante. O leitor D soma esses campos sem arredondar cada dia. `app/ponto/models.py:331-342`; `app/ponto/services/dia_pago.py:184-197,869-874`.

M arredonda separadamente:

- `horas_atraso` para duas casas decimais.
- `horas_saida_antecipada` para duas casas decimais.

`app/ponto/services/fechamento.py:1286-1287`.

O evento 8069 soma os dois componentes. `app/folha/export.py:400-416,465-466`.

Consequentemente, x_2 confronta duas ordens de operação:

- D: arredondamento da soma dos dois componentes brutos.
- M: soma dos dois componentes previamente arredondados.

Fonte: x_2, funções `projetar_diario()`, `valores_da_fonte()` e `em_minutos()`.

Nas linhas de **col863, col909, col924, col935 e col967**, os componentes individuais não apresentam divergência na precisão comparada, mas o evento composto apresenta +0,60 minuto. Isso demonstra a diferença de ordem de arredondamento na representação agregada desses cinco eventos. A igualdade dos insumos brutos por dia permanece [a medir]. Fonte: x_1, cinco linhas individuais citadas.

O tamanho dessa diferença de composição pode chegar a 0,01 hora, ou **0,60 minuto**. A operação pode produzir o mesmo efeito em desligamentos novos. `app/ponto/services/fechamento.py:1286-1287`; `app/folha/export.py:416`.

### 2.2. Demais pontos de divergência

| Ponto | Como D e M podem divergir | Magnitude possível | Pode voltar em desligado novo? |
|---|---|---|---|
| Precisão | M arredonda campos mensais individualmente. D acumula a precisão diária. Existe também arredondamento em duas etapas de horas trabalhadas. `app/ponto/services/dia_pago.py:869-874`; `app/ponto/services/fechamento.py:1264-1269,1286-1289` | 0,60 min na composição do atraso ou no duplo arredondamento identificado. | Sim, pela mesma ordem de operações. |
| Corte na demissão | D exclui os dias posteriores. M ainda pesquisa órfãos e faltas pela janela mensal inteira. `app/folha/services/rescisao.py:12-16`; `app/ponto/services/fechamento.py:1048-1055,1181-1183` | Soma dos minutos apurados nos dias posteriores. x_1 mede, por exemplo, 439,80 min de falta posterior. | Sim, quando houver fatos posteriores dentro da competência. |
| Feriado | O motor lê o cadastro de feriados vigente na apuração. A classificação de folga também consulta `feriado_vira_folga()`. Uma alteração retroativa pode coexistir com a célula histórica. `app/ponto/services/fechamento.py:829-840,898-901`; `app/ponto/calculador/regras.py:418-450`; `app/ponto/services/cadastro_futuro.py:70-96` | Pode alterar a rubrica de toda a jornada. Os 441 min de col951 são compatíveis com essa magnitude. Causa específica [a medir]. | Sim, se houver mudança retroativa de calendário ou de sua classificação. |
| Célula regenerada | A regeneração reescreve o DNA e conserva somente a versão imediatamente anterior. A apuração posterior pode usar marcos diferentes daqueles existentes na lavratura. `app/escala/models.py:1855-1889`; `app/ponto/portas/celula.py:364-379,506-614` | Pode mudar minutos de pontualidade, HE, intervalo e a classificação de uma jornada inteira. | Sim, se houver regeneração entre os atos de apuração. |
| Ausência ou decisão posterior | O fechamento lê ausências aprovadas, justificativas, créditos por dia e decisões vigentes de HE. `app/ponto/services/fechamento.py:891-954,1283-1289`; `app/ponto/motor_calculo_v2.py:1640-1664,1685-1731` | Desde os minutos de um crédito parcial até a liberação ou supressão de um período inteiro. A intrajornada depende ainda do intervalo mínimo e do intervalo efetivamente considerado. `app/ponto/motor_calculo_v2.py:2129-2157,3198-3231` | Sim, se uma decisão posterior modificar os insumos antes de existir nova lavratura correspondente. |
| Turno que cruza a demissão ou meia-noite | A jornada pertence ao dia de início publicado pelo juiz. Uma mudança de pareamento ou atribuição pode deslocar a rubrica entre dias ou para fora do recorte. `app/docs/LEIS.md:119`; `app/ponto/motor_calculo_v2.py:2765-2851`; `app/ponto/services/dia_pago.py:108-119` | Até o valor integral do período cuja atribuição mudou. O limite específico depende das batidas e marcos. | Sim, nas jornadas que atravessam as fronteiras do recorte. |

O dado x_1 informa uma batida de cauda atribuída a jornada iniciada até a demissão, no universo de 363 pessoas. A identidade dessa pessoa e sua relação com os nove casos estão [a medir]. Fonte: x_1, `A_FATOS_POSTERIORES`.

### 2.3. Situação individual das causas

| Pessoa | Achado |
|---|---|
| col909, col967, col924, col935 | Ordem de arredondamento do evento composto demonstrada. Dia e igualdade dos minutos brutos [a medir]. |
| col863 | Mesmo efeito de arredondamento no atraso. A diferença adicional de +20,40 min trabalhados permanece [a medir]. |
| col946 | Alteração de 60 min trabalhados, acompanhada de 60 min de desconto de pontualidade. Dia e insumo responsável [a medir]. |
| col963 | Alteração de intrajornada, trabalho e saída antecipada. Dia e insumo responsável [a medir]. |
| col855 | Alteração simultânea de −120 min trabalhados e −120 min de intrajornada. Dia, intervalo e classificação responsável [a medir]. |
| col951 | Alteração de +441 min na classificação de HE feriado. Dia, calendário, célula e decisão responsável [a medir]. |

Fonte: x_1, linhas individuais das nove pessoas; `app/ponto/services/fechamento.py:1233-1289`.

Pela L-099, a atribuição de dono aos casos ainda pendentes depende de demonstrar se houve divergência estrutural ou alteração dos fatos de cadastro e batidas. `app/docs/LEIS.md:124`.

## 3. Sonda para a sombra

O objeto retornado por M possui totais mensais. Para obter os dias, a sonda captura os insumos da própria passada do fechamento e chama o escritor real `lavrar()`, interrompendo-o imediatamente antes da persistência. Assim obtém a projeção diária dos insumos de M e pode reconciliá-la com os valores mensais efetivamente retornados. `app/ponto/services/fechamento.py:1395,1470-1506`; `app/ponto/services/dia_pago.py:354-383`.

O cadastro `Feriado` carece de campo próprio de criação. A sonda consulta o carimbo da trilha de criação, quando existente, e informa sua ausência. `app/core/models.py:5-30,285-307`; `app/core/views_config.py:83-94,135-153`.

O envelope é o mesmo de x_2, com tenant `juliani`, banco `sombra`, role `leitor`, proteção somente leitura e código montado em modo `ro`. `bin/sonda_leitura.sh:142-180,235-240`.

A sonda está preparada para execução nesse envelope. Execução, duração efetiva e resultados [a medir].

```python
import contextlib
import datetime
import json
import linecache
import logging
import multiprocessing as mp
import signal
import sys
import time
from collections import defaultdict
from decimal import Decimal
from types import SimpleNamespace

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from chamados.models import DecisaoPergunta
from colaboradores.models import Colaborador
from core.feriados import feriados_do_colab
from core.models import Feriado, LogAuditoria
from escala.models import CelulaDia
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    _ciclo_do_colab,
    _feriado_no_mensal,
    datas_falta_janela,
    eventos_do_fechamento,
    eventos_do_fechamento_da_competencia,
    feriado_12x36_em_dobra,
)
from folha.services.rescisao import periodo_da_rescisao
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago,
    FechamentoMensal, Justificativa,
)
from ponto.services.dia_pago import (
    CAMPOS_DIA, CAMPOS_GRADE,
    lavrar, linhas_do_periodo, por_dia_da_grade, soma_do_periodo,
)
from ponto.services.fechamento import (
    fechamento_lido, recalcular_fechamento_mes,
)
from ponto.turnos import (
    _q_cobertura, ausencias_do_periodo, batidas_apuraveis,
    dia_das_batidas, turnos_do_colab,
)

# Escopo exclusivamente desta sonda:
# x_1, linhas individuais das nove pessoas.
ALVOS = {
    863: ("2026-09-21", "2026-10-16", 202610),
    946: ("2026-09-21", "2026-10-10", 202610),
    963: ("2026-09-21", "2026-10-20", 202610),
    855: ("2026-09-21", "2026-10-20", 202610),
    951: ("2026-09-21", "2026-10-17", 202610),
    909: ("2026-10-21", "2026-11-18", 202611),
    967: ("2026-10-21", "2026-11-10", 202611),
    924: ("2026-11-21", "2026-12-18", 202612),
    935: ("2026-11-21", "2026-12-15", 202612),
}

EVENTOS = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
    "folga_trabalhada_diurna",
    "adicional_noturno",
    "intrajornada_diurna",
    "atraso_diurno",
)

METRICAS = CAMPOS_DIA + tuple("evento." + e for e in EVENTOS)
ATRASO = "evento.atraso_diurno"

AGORA = timezone.now()
LIMITE = time.monotonic() + 590
LIMITE_PESSOA = 60
NAO_VERIFICADO = "[nao verificado]"


class Sumidouro:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def referencia(arquivo, linha):
    if arquivo.startswith("/app/"):
        return "app/" + arquivo[len("/app/"):] + f":{linha}"
    return arquivo.rsplit("/", 1)[-1] + f":{linha}"


def erro_seguro(exc):
    tb = exc.__traceback__
    ultimo = "sonda.py:0"
    ultimo_app = None
    while tb:
        ultimo = referencia(tb.tb_frame.f_code.co_filename, tb.tb_lineno)
        if ultimo.startswith("app/"):
            ultimo_app = ultimo
        tb = tb.tb_next
    return type(exc).__name__ + "@" + (ultimo_app or ultimo)


class RegistroSeguro(logging.Handler):
    def __init__(self):
        super().__init__()
        self.locais = []

    def emit(self, registro):
        if registro.exc_info or registro.levelno >= logging.ERROR:
            self.locais.append(
                referencia(registro.pathname, registro.lineno)
            )


# Mesmo tratamento de logs de x_2.
REGISTRO = RegistroSeguro()
for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True

raiz = logging.getLogger()
raiz.handlers.clear()
raiz.addHandler(REGISTRO)
raiz.setLevel(logging.WARNING)


def serializar(v):
    if isinstance(v, datetime.datetime):
        if timezone.is_aware(v):
            return timezone.localtime(v).isoformat()
        return v.isoformat()
    if isinstance(v, (datetime.date, datetime.time)):
        return v.isoformat()
    if isinstance(v, Decimal):
        return str(v)
    raise TypeError("tipo_de_saida_nao_permitido")


def emitir(dados):
    print(
        json.dumps(dados, default=serializar, ensure_ascii=False),
        flush=True,
    )


def bruto_minutos(campo, valor):
    """Unidade de exibição diária, sem arredondamento de centésimo de hora."""
    if valor is None:
        return None
    fator = 1 if campo in CAMPOS_GRADE else 60
    return round(float(valor) * fator, 6)


def minutos_x2(campo, valor):
    """Mesma precisão usada por x_2 para comparar os totais."""
    if valor is None:
        return None
    arredondado = Decimal(str(round(float(valor), 2)))
    if campo in CAMPOS_GRADE:
        return arredondado
    return arredondado * 60


def valores(objeto, leitor_eventos):
    if objeto is None:
        return {}
    v = {k: getattr(objeto, k, None) for k in CAMPOS_DIA}
    eventos = dict(leitor_eventos(objeto))
    v.update({
        "evento." + e: eventos.get(e, 0)
        for e in EVENTOS
    })
    return v


def namespace(c, mes, ano, campos):
    return SimpleNamespace(
        colaborador=c, mes=mes, ano=ano, **campos
    )


def leitor_diario_de_eventos(c, mes, ano):
    # Mesma escolha de eventos_do_fechamento_da_competencia.
    # app/folha/export.py:388-397,1192-1197
    if _feriado_no_mensal(mes, ano, c.empresa_id):
        return eventos_do_fechamento

    ciclo = _ciclo_do_colab(c, mes, ano)
    dobra = feriado_12x36_em_dobra(c, mes, ano)

    def ler(objeto):
        return eventos_do_fechamento(
            objeto,
            tipo_ciclo=ciclo,
            feriado_12x36_em_dobra=dobra,
        )

    return ler


def ler_D(c, ini, dem):
    # Mesma verificação de cobertura de x_2.
    # app/ponto/services/dia_pago.py:836-940
    somas, sem_lavra, sem_apuracao = soma_do_periodo([c], ini, dem)
    if c.pk in sem_lavra:
        return None, "sem_lavratura"
    if c.pk in sem_apuracao:
        return None, "sem_apuracao"
    if c.pk not in somas:
        return None, "sem_linha_diaria"

    grade = grade_da_celula(c, ini, dem)
    esperados = set().union(*(set(m) for m in por_dia_da_grade(grade)))
    esperados.update(datas_falta_janela(c, ini, dem))
    esperados.update(
        t.data_turno
        for t in turnos_do_colab(c, ini, dem, ate=AGORA)
        if t.entrada is not None
        and t.saida is not None
        and not t.aberto
    )
    presentes = set(linhas_do_periodo(c, ini, dem))

    if esperados - presentes:
        return None, "dia_esperado_sem_lavra"

    return somas[c.pk], None


def conferir_ganchos():
    # Guardas específicas da cópia lida.
    # Falha fechada se a posição do código mudar.
    arquivo_m = recalcular_fechamento_mes.__code__.co_filename
    arquivo_d = lavrar.__code__.co_filename

    if "leitura[colab.pk] = _forma_da_leitura" not in (
        linecache.getline(arquivo_m, 1395)
    ):
        raise RuntimeError("gancho_mensal_mudou")

    if linecache.getline(arquivo_d, 380).strip() != (
        "with transaction.atomic():"
    ):
        raise RuntimeError("gancho_lavra_mudou")

    if ".delete()" not in linecache.getline(arquivo_d, 381):
        raise RuntimeError("persistencia_lavra_mudou")


def ler_M(c, mes, ano):
    capturado = {}

    # app/ponto/services/fechamento.py:1389-1395
    codigo = recalcular_fechamento_mes.__code__

    def observar(frame, evento, arg):
        if evento == "line" and frame.f_lineno == 1395:
            if frame.f_locals["colab"].pk == c.pk:
                capturado.update(frame.f_locals.copy())
        return observar

    def selecionar(frame, evento, arg):
        if frame.f_code is codigo:
            return observar
        return None

    anterior = sys.gettrace()
    sys.settrace(selecionar)
    try:
        with transaction.atomic():
            mensal = fechamento_lido(c, mes, ano, agora=AGORA)
            transaction.set_rollback(True)

        if mensal is None:
            capturado.clear()

            # Fallback diagnóstico de x_2, ainda somente leitura.
            with transaction.atomic():
                mensal = recalcular_fechamento_mes(
                    mes, ano,
                    colaborador_ids=[c.pk],
                    somente_leitura=True,
                    retornar_objeto=True,
  

[truncado em 20000 de 41377 caracteres]

## 26/12 13:05 · sessao 5f12f09655ae · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: Ronald aprovar contrato e emenda da retenção individual | onde: app/ponto/registro_batida.py:229

## 1. HOJE

O caminho da batida possui cinco etapas.

| Etapa | Natureza e transação | Onde |
|---|---|---|
| Receber o toque | API valida e interpreta a marcação. | `app/api/views_core.py:386,654` |
| Gravar a batida | Fato. `registrar_batida` grava pelo escritor único, hoje sem atomic externo próprio. | `app/ponto/registro_batida.py:171,229` |
| Julgar turno e célula | Cálculo síncrono pelo núcleo e cartório, com transações próprias e travas de Empresa e Colaborador. | `app/ponto/signals.py:19,167,245` · `app/ponto/services/cartorio.py:1072,1090` |
| Calcular dinheiro do dia e mês | `on_commit` executado inline em autocommit. Mensal e rubricas diárias são lavrados pelo mesmo escritor, em transação própria. | `app/ponto/services/fechamento.py:1122,1465,2430,2457` |
| Foto e resposta | Foto é fato, anexado posteriormente à batida. Ainda há tratamento de anomalias, geofence e cobranças antes da resposta. O APK também pode enviar foto em POST separado. | `app/api/views_core.py:738-828` · `app/ponto/registro_batida.py:460` |

As duas cascas da API têm acesso ao escritor de batida. A porta web também delega o registro ao serviço existente. `app/api/urls.py:67` · `app/api/urls_core.py:14` · `app/ponto/views.py:366`

**Tempos disponíveis:**

- Medida histórica do mensal, por colaborador isolado: P50 de 122 ms e P95 de 243 ms, em 12 amostras. `app/ponto/services/fechamento.py:2311`
- Medida posterior do callback: 234–258 consultas e aproximadamente 250–320 ms por batida. `app/docs/BACKLOG.md:826`
- Medida da rajada de 26/12, conforme o aval fornecido: P95 da porta de registro de 11 s no jeito atual e 5 s no jeito fila. `x_1_aval.txt:10` (anexo).
- Tempos separados da gravação, cartório, foto e mensal nessa rajada [nao verificado].

**Lacuna do insumo:** o x_2 fornecido contém o roteiro prospectivo, o diff experimental e o programa de medida. Os resultados das seis rodadas estão ausentes do anexo. [nao verificado]

## 2. JUNTOS

Hoje existe uma janela de perda entre `Batida.objects.create` e o agendamento de `_fechamento_por_evento`. Uma queda nesse intervalo deixa a batida gravada. Mesmo depois do agendamento, o callback reside na memória do processo. Um reenvio pode encontrar a batida existente e retornar pelo dedup sem agendar novamente. `app/ponto/registro_batida.py:189,229,235,251,274` · `app/ponto/services/fechamento.py:2430`

O próprio experimento B do x_2 conserva uma janela entre os dois commits. [nao verificado] [nao verificado]

**Proposta de contrato:**

- A criação da batida e todos os pedidos das competências atingidas entram no mesmo atomic.
- Cada pedido guarda batida, pessoa, empresa, competência, dias atingidos, motivo e autoria.
- O INSERT passa exclusivamente por `emitir_evento_celula`.
- A baixa financeira ocorre no mesmo atomic da lavra completa ou do veto definitivo devidamente identificado.

Há precedente dessa atomicidade em `salvar_e_emitir` e `baixar_pedido_recalculo`. `app/ponto/portas/celula.py:1726-1745,1771-1789` · `app/docs/CORTES.md:680`

A nova transação precisa preservar a ordem Empresa → Colaborador e tratar falhas dos signals com savepoints adequados. Hoje esses signals são defensivos e alguns engolem exceções. `app/ponto/services/fechamento.py:2457-2475` · `app/ponto/signals.py:95-122`

A falha financeira, ausência de célula ou fila parada jamais deve recusar uma batida. Uma falha técnica do próprio INSERT do pedido exige retry da transação inteira. A capacidade de persistir durante indisponibilidade do banco está [nao verificado]. `app/docs/LEIS.md:78`

## 3. DIA SEM CÉLULA

O pedido financeiro existente nasce na regeneração. `_emitir_pedido_recalculo` escolhe o primeiro dia atingido de cada competência e busca uma `CelulaDia` naquela data. Sem a célula, o laço deixa de emitir o pedido, mesmo que outro dia da competência tenha célula. `app/ponto/portas/celula.py:429-446,1748-1768`

O modelo exige `celula_id`. O núcleo declara expressamente que dia sem célula não emite evento. `app/escala/models.py:2020` · `app/ponto/nucleo.py:87-94`

| Opção | Custo e limite |
|---|---|
| Procurar célula representante na competência | Sem migration. Resolve parte dos casos. |
| Manter inline quando faltar representante | Conserva a demora e a janela atual de perda do pedido. |
| **Permitir pedido financeiro sem célula no EventoCelula** | Uma migration para tornar `celula_id` anulável, adaptação do escritor e do consumidor. |

Viabilidade proposta a partir de `app/escala/models.py:2006-2035` · `app/ponto/portas/celula.py:1726-1768`.

**Recomendo a terceira opção.** O pedido financeiro usa pessoa, data e competência, e o consumidor identifica que não houve evento de lavra da célula. A célula verdadeira continua sendo o dado soberano da escala. `CLAUDE.md:127-134` · `app/chamados/reconciliador.py:1744-1769`

## 4. FILA PARADA OU ATRASADA

| Característica | Hoje |
|---|---|
| Consumidor | `app/chamados/reconciliador.py:1654` |
| Ritmo | A cada minuto. `app/config/crons.py:429` |
| Exclusividade | Advisory lock por schema. `app/chamados/reconciliador.py:1552-1577` |
| Lote | Até 500 eventos, ordenados por criação e PK. `app/chamados/reconciliador.py:1681` |
| Prazo | 45 s, verificados entre lotes. `app/chamados/reconciliador.py:1544,1738` |
| Falha | Até cinco tentativas. Depois, o evento sai da fila de vivos. `app/chamados/reconciliador.py:1542,1582,1724` |

Se o consumidor cair antes da confirmação financeira, o pedido permanece gravado. Se cair depois dela, a etapa seguinte pode retomar sem repetir essa lavra. `app/chamados/reconciliador.py:1699-1724,1753-1765`

O consumidor informa idade, quantidade pendente e mortos. O vigia de 15 minutos alarma mortos e outros resíduos. A idade hoje é apenas medida. `app/chamados/management/commands/consumir_eventos_celula.py:36-37` · `app/chamados/management/commands/reconciliar_chamados.py:128-143` · `app/config/crons.py:430`

**Proposta:** pedido financeiro sem baixa continua pendente para os leitores, inclusive quando esgota as tentativas. O vigia ganha idade financeira, quantidade, pessoas atingidas e possibilidade de rearmar pela porta auditada. `app/escala/models.py:2027-2028` · `app/chamados/reconciliador.py:1580-1599`

**Pior atraso financeiro medido:** [nao verificado]. A cadência de um minuto e o prazo de 45 s entre lotes não constituem garantia de prazo individual.

## 5. QUEM TEM DE ESPERAR

Proponho uma única consulta à pendência financeira por empresa, pessoa e competência, derivada dos pedidos duráveis sem conclusão. A verificação precisa acontecer sob a mesma ordem de travas que protege o ato financeiro. `app/escala/models.py:2027-2028` · `app/ponto/services/fechamento.py:2457-2475`

| Leitor | Risco da leitura antecipada | Proposta |
|---|---|---|
| Aprovação coletiva | Aprova pelo mensal antigo. | Pular somente as pessoas pendentes e aprovar as aptas. `app/ponto/views.py:1298-1395` |
| Aprovação individual | Deriva valor ao vivo, mas carimba o gravado. | Aguardar a lavra da pessoa. `app/ponto/views.py:1498-1544` |
| Escritor da aprovação | Pode gravar após uma checagem já vencida. | Revalidar sob trava no próprio escritor. `app/ponto/services/fechamento.py:1646-1687` |
| Classificador do TXT | Horas e turnos abertos podem estar defasados. | Retenção nominal temporária, inclusive pessoa ainda sem mensal. `app/folha/export.py:881,950,1015` |
| Gerar TXT | A rubrica deriva ao vivo, mas o carimbo usa também o gravado. | Exportar somente o conjunto apto e efetivamente conferido. `app/folha/views.py:179-260` |
| Medir porta do TXT | Mistura testemunhas diárias e mensais de instantes diferentes. | Medir o mesmo conjunto que sairá, registrar pessoas pendentes e cobertura por pessoa. `app/folha/porta_export.py:537,622,681,804` |
| Estado da porta | Hoje um carimbo por empresa/competência decide a liberação. | Preservar a validade da conferência dos aptos e identificar as pessoas ainda sem conferência válida. `app/folha/porta_export.py:1377-1417,1458` |
| Retrato da folha | Publica classificação e causas antigas. Seu frescor pode ignorar a fila. | Publicar pendência nominal e atualizar após a baixa. `app/folha/retrato_folha.py:1348-1467,1626-1648` |
| Reavaliar contas vazias | Pode reabrir por um zero antigo. | Esperar a pessoa. `app/ponto/views.py:1437-1452` |
| Trancar competência | Pode consolidar período ainda incompleto. | Aprovar as demais pessoas e deixar a tranca final para depois das pendências. `app/ponto/services/fechamento.py:1784-1814` |
| HE e pauta DP | Pode usar valor pago ou pendência de HE defasados. | Aguardar as testemunhas da pessoa. `app/folha/export.py:1118-1153` · `app/ponto/services/autorizacao_he_periodo.py:174` |
| Validação do PDF | Pode comparar contra valores antigos. | Identificar pessoa em apuração. `app/folha/validacao_pdf.py:29,61` |
| Rescisão | Pode ler saldo de banco anterior. | Esperar a lavra quando a competência afetada for a fonte do saldo. `app/folha/services/rescisao.py:74` |
| Alertas e scores | Pode produzir alerta ou classificação prematura. | Adiar apenas a pessoa. `app/inteligencia/management/commands/gerar_alertas.py:132` · `app/inteligencia/management/commands/calcular_scores.py:88` |
| Ausência e correção manual | O teto de invalidação pode ignorar competência nova pendente. | Incluir as competências enfileiradas e permitir o ato humano. `app/ponto/services/ausencia.py:220-247` |

Reabertura e correção continuam disponíveis para resolver o fato. `app/ponto/registro_batida.py:399-429` · `app/ponto/views.py:1469-1481`

**O corte precisa ser emendado.**

O POUSO-REGRAVA-2212-1900 revogou a retenção individual por divergência do desenho anterior e autorizou somente uma nova proposta de contrato. A retenção de HE continua vigente como regra específica. `app/docs/CORTES.md:1344-1351,857` · `app/docs/LEIS.md:117`

A emenda proposta deve autorizar expressamente a retenção temporária da pessoa por pedido financeiro pendente, incluindo o alcance da medição da porta. Deve nomear também a O1 COERENCIA-PORTAO e o PORTA-MEDE-O-MES-QUE-FECHA. `app/docs/BACKLOG.md:1448` · `app/docs/CORTES.md:1125-1134`

**Atenção ao TXT vigente.** Gerar novamente substitui o arquivo vigente da empresa. Omitir uma pessoa que constava do anterior pode retirar seus lançamentos do substituto. Esse é um ponto de decisão do Ronald. `app/folha/views.py:296-319`

## 6. O QUE CADA TELA MOSTRA

Regra proposta: fatos já gravados aparecem imediatamente. Valores financeiros em apuração recebem indicação explícita e ficam indisponíveis até a lavra correspondente, respeitando a L-095. `app/docs/LEIS.md:115`

| Tela | O que lê hoje e onde | Frase proposta |
|---|---|---|
| Bater ponto no app | Confirmação com horário. `app/api/views_core.py:802` | “Batida registrada. Horas em apuração.” |
| Espelho no app | Batidas, rubricas diárias e resumo. `app/api/views.py:1427,1504,1574,1647` | “Horas em apuração.” |
| Calendário | Horas e rubricas diárias. `app/colaboradores/services/calendario.py:509,871` | “Apuração do dia pendente.” |
| Espelho e cartão | DiaPago e mensal. `app/ponto/services/espelho.py:464,841,1372` · `app/relatorios/cartao_pela_celula.py:338,375` | “Dia em apuração.” |
| PDF e ficha | Números do espelho. `app/relatorios/pdf_espelho.py:538,565,615` · `app/colaboradores/services/ficha.py:200` | “Apuração pendente na emissão.” |
| Fechamento mensal | Resumos, números e situação. `app/ponto/views.py:1106,1163` · `app/ponto/services/fechamento_lista.py:89` | “Aguardando cálculo.” |
| Supervisão | Indicadores mensais. `app/core/views.py:421` | “N pessoas em apuração.” |
| Detalhe 360 | Fechamento. `app/colaboradores/services/detalhe.py:115` | “Fechamento em atualização.” |
| Inteligência e relatórios | Agregados, históricos e CSV. `app/inteligencia/views.py:113,360,521` · `app/relatorios/views.py:76,147,559` | “Total parcial. N pessoas em apuração.” |
| Gestão e ranking de HE | HE lavrada. `app/ponto/services/gestao_he.py:278` · `app/folha/services/ranking_he.py:111,209` | “HE em apuração.” |
| Prévia e gestão da folha | Classificação e pendências. `app/folha/previa.py:45` · `app/folha/fora_da_folha.py:151,335` | “Aguardando cálculo.” |
| Retrato da folha | Fotografia lavrada. `app/folha/views_retrato.py:202-222` | “Retrato de HH:mm. N pessoas em apuração.” |
| Conferência e geração do TXT | Estado da porta. `app/folha/porta_export.py:1377,1458` | “Conferido para N pessoas. M aguardam cálculo.” |
| Mensageria | Classificação financeira. `app/api/views_mensageria.py:292` | “Conta pendente do sistema.” |

Holerite publicado e PDF de exportação anterior continuam exibindo suas fotografias históricas. `app/holerite/views.py:1226,1396` · `app/folha/pdf_export.py:54`

**Impedimento a provar no app instalado:** o código diz que o app antigo ignora campos aditivos, incluindo o rótulo da fonte dos totais. A pendência APP-MOSTRA-MOTOR-SEM-ROTULO registra essa dificuldade. `app/api/views.py:1659-1664` · `app/docs/PENDENTES_RONALD.json:252-258`

A frase da confirmação pode usar o campo `mensagem` já existente. A apresentação e ocultação dos valores no espelho precisam ser demonstradas no cliente instalado. A compatibilidade com uma resposta temporária no GET do espelho, incluindo o comportamento do cache, está [nao verificado].

## 7. GANHO

| Métrica | Resultado disponível |
|---|---|
| P95 antes | 11 s |
| P95 com fila | 5 s |
| Redução do P95 | **6 s, aproximadamente 54,5%** |
| Redução do pior caso de 77 s | [nao verificado] |
| Pior tempo da fila | [nao verificado] |

Os valores de P95 constam no aval fornecido. `x_1_aval.txt:10` (anexo).

O BACKLOG registra 643 fotos perdidas, 223 colaboradores atingidos e 99% sem foto quando a resposta passou de 30 s. `app/docs/BACKLOG.md:826`

Ainda ficam na resposta a gravação, recomposição dos turnos, cartório, sinais, emissão durável e trabalhos posteriores da API. Outros saves, inclusive o da foto, também podem chamar o cartório. `app/ponto/signals.py:45,167,245` · `app/api/views_core.py:738-802` · `app/ponto/registro_batida.py:460`

O ganho integral do POST e o ganho após introduzir a atomicidade definitiva estão [nao verificado].

## 8. MESMO NÚMERO

A base da equivalência é conservar o escritor da batida, o juiz dos dias atingidos e o escritor financeiro `recalcular_fechamento_mes`. `app/ponto/registro_batida.py:229,274` · `app/ponto/turnos.py:3260-3306` · `app/ponto/services/fechamento.py:654`

| Risco | Condição proposta para equivalência |
|---|---|
| Ordem dos eventos | Recalcular pelos fatos vivos, preservando serialização e baixa individual. `app/chamados/reconciliador.py:1681,1744` |
| Duas batidas seguidas | Pedido novo permanece pendente mesmo que o anterior já esteja em processamento. `app/escala/models.py:2009-2011` |
| Retratação | Recalcular pelo universo apurável, que exclui a marca retratada. `app/ponto/turnos.py:2997` |
| Correção manual | Preservar a relavra no atomic da revisão e impedir baixa de pedido antigo sobre fato novo. `app/ponto/registro_batida.py:411-429` |
| Virada de competência | Registrar todas as competências dos dias julgados, incluindo jornadas que cruzam a borda. `app/ponto/services/fechamento.py:2010,2481` |
| Mudança de empresa ou cadastro | Relê-los sob travas e tratar a chave original do pedido. `app/ponto/services/fechamento.py:2457-2475` |
| Recusa da lavra diária | A contagem de mensais processados pode incluir recusa do DiaPago. A baixa precisa distinguir esse caso. `app/ponto/services/fechamento.py:1509,1574-1578` |
| Chamados e HE produzidos pelo consumidor | Conferir novamente os efeitos posteriores à etapa financeira. `app/chamados/reconciliador.py:1700-1718` |
| Passivo e exportada | Preservar motivo, trilha e guardas financeiras vigentes. `app/ponto/services/fechamento.py:1571,2405` · `app/docs/LEIS.md:160-161` |

A prova exige igualdade de `Batida`, `FechamentoMensal`, `DiaPago` por rubrica, estados de aprovação e efeitos financeiros após o dreno, além de casos concorrentes pela porta real. `app/docs/LEIS.md:159`

A igualdade efetiva das seis rodadas [nao verificado].

## 9. VOLTA

Proponho uma chave operacional por empresa em `ParametroSistema`, desligada por padrão e consultada em runtime. A casa já possui esse modelo e um precedente de switch consultado a cada chamada. `app/core/models.py:187-234` · `app/chamados/services/solicitacoes_no_app.py:10-21`

Ao desligar, novos registros retomam o cálculo inline de hoje. Os pedidos anteriores continuam sendo consumidos e protegendo as decisões financeiras até sua conclusão. A alteração fica auditada pela porta operacional. O modelo existente comporta a chave sem migration adicional. A implementação está [nao verificado].

## 10. TAMANHO E TETO

**Proposta: três fatias, duas voltas por fatia, seis voltas no máximo.** A exigência de teto consta em `CLAUDE.md:277-281`.

| Fatia | Arquivos principais previstos | Prova |
|---|---|---|
| 1. Fato e fila | `app/ponto/registro_batida.py`, `app/ponto/portas/celula.py`, `app/escala/models.py`, migration de escala, `app/chamados/reconciliador.py`, `app/ponto/services/fechamento.py`, signals e vigia existentes. | Queda entre operações, rollback, dedup, dia sem célula, retry, duas batidas concorrentes, switch OFF e dreno. |
| 2. Guardas financeiras | `app/ponto/views.py`, `app/folha/export.py`, `app/folha/views.py`, `app/folha/porta_export.py`, `app/folha/retrato_folha.py`, escritor do retrato e demais portas decisórias do item 5. | Uma pessoa pendente e outra pronta. Aprovação, medida, TXT e retrato coerentes. Teste da corrida entre batida, conferência e geração. |
| 3. Telas e ensaio | `app/api/views.py`, `app/api/views_core.py`, adaptadores e templates das telas do item 6. | Cliente instalado, nenhum valor antigo apresentado como atual, ensaio A/B, igualdade financeira e reversão em runtime. |

Lista e teto propostos [nao verificado]. O total exato de arquivos depende do censo dos adaptadores de apresentação.

- **Migration:** uma, na opção recomendada para pedido sem célula. `app/escala/models.py:2020`
- **Motor:** fora do escopo autorizado. `CLAUDE.md:123`
- **Padrão:** outbox. `app/docs/BACKLOG.md:826`
- **Construção:** a porta `ponto/portas/celula.py` está entre os arquivos vedados ao Codex construtor pelo rito vigente. A futura fatia precisa respeitar essa raia. `app/docs/LEIS.md:149`

A chave só pode ser ligada após a prova conjunta das três fatias. [nao verificado]

## 11. PERGUNTAS QUE SÓ O RONALD RESPONDE

**1. Aprova a emenda para retenção individual por cálculo pendente?**

- **(a) Recomendada:** reter temporariamente a pessoa, medir e emitir para as aptas.
- (b) Aguardar a conclusão da pessoa antes de gerar o arquivo, com possível demora para toda a empresa.
- (c) Calcular sincronamente no clique, com retorno da disputa de trava e latência financeira.

A opção (a) exige a emenda estreita dos cortes identificados no item 5. `app/docs/CORTES.md:1344-1348` · `app/docs/BACKLOG.md:1448`

**2. E quando a pessoa pendente já constava no TXT vigente?**

- **(a) Recomendada:** permitir a emissão conscientemente parcial, indicando pessoas omitidas e exigindo reemissão integral após a conclusão.
- (b) Aguardar a conta dessa pessoa antes de substituir o TXT vigente.

A opção (a) libera as demais pessoas, mas precisa de indicação inequívoca ao DP devido ao caráter substitutivo do arquivo. `app/folha/views.py:296-319`

**3. Se o app instalado não conseguir representar a pendência financeira?**

- **(a) Recomendada:** manter a ativação desligada até provar uma apresentação compatível com o cliente atual.
- (b) Fazer o GET dos números aguardar a lavra, transferindo parte da espera para o espelho.

A viabilidade das duas alternativas depende da prova no cliente instalado. [nao verificado] `app/api/views.py:1659-1664`

---

**Conclusão:** o desenho da fila existente comporta a separação. Os pontos determinantes do contrato são a atomicidade do pedido, a ausência

[truncado em 20000 de 20247 caracteres]

## 26/12 13:03 · sessao 832426d39f17 · - · - · origem=Ronald (tmux)

## Leitores financeiros e telas

A retenção proposta precisa ser apresentada como emenda expressa ao POUSO-REGRAVA-2212-1900. Ele revogou o desenho anterior de retenção individual por divergência e autorizou somente a elaboração de outro contrato. A retenção por cálculo pendente é uma condição distinta, que deve ter autorização explícita. `app/docs/CORTES.md:1344-1357`

| Leitor | Risco e proposta |
|---|---|
| Aprovação coletiva | Lê fechamento gravado e pode aprovar e trancar período com cálculo atrasado. Pular somente pessoas pendentes, inclusive as sem mensal gravado, e conservar a aprovação parcial. `app/ponto/views.py:1298-1393` |
| Aprovação individual | A guarda usa cálculo ao vivo em competências elegíveis, mas carimba a linha gravada. Esperar a lavra dessa pessoa. `app/ponto/views.py:1498-1544` |
| Reavaliar vazios | Pode reabrir por conta vazia antiga. Esperar a pessoa. `app/ponto/views.py:1437-1452` |
| Reabertura e correção | Leem estado do ato. Continuar permitindo correção e reabertura. `app/ponto/views.py:1469-1481,1548-1575` |
| TXT | Rubricas vêm de cálculo ao vivo, porém aprovação automática depende dos turnos abertos gravados. O conjunto efetivamente calculado, medido e exportado deve coincidir. `app/folha/views.py:179-260` |
| Medição do TXT | Compara mensal, diário, espelho, PDF e cartão. Excluir nominalmente pendentes de todas as testemunhas pertinentes, registrar cobertura e verificar sob mesma trava antes da emissão. A pessoa pendente precisa aparecer como não medida. `app/folha/porta_export.py:537-550,622-631,681-703,793-832,1377-1417` |
| Retrato da folha | Usa classificação e causas gravadas. A comparação de frescor pelo carimbo do mensal não detecta cálculo ainda na fila. Publicar estado pendente por pessoa e atualizar após o cálculo. `app/folha/retrato_folha.py:1348-1467,1626-1648`; `app/folha/management/commands/lavrar_retrato_folha.py:65-80` |
| HE | Classificação lê retrato de HE e decisões vigentes. Verificar também atualização desse retrato antes de quitar a pendência financeira. `app/folha/export.py:1118-1153`; `app/ponto/services/he_pendente_lavrado.py:287-321` |
| Pauta DP de HE | Usa lavratura para representar valor pago. Esperar valor coerente e preservar valor histórico entregue. `app/ponto/services/autorizacao_he_periodo.py:174-186` |
| Invalidação por ausência | Usa última competência derivada como teto. Incluir competências já enfileiradas, preservando o ato da ausência. `app/ponto/services/ausencia.py:220-247` |

As verificações de aprovação precisam alcançar o escritor real e a tranca comum, evitando a corrida entre consulta da pendência e gravação. `app/ponto/services/fechamento.py:1646-1687,1784-1814`

**App: bloqueio de desenho.** A API entrega batidas, rubricas lavradas e `fonte_dos_totais`; o próprio código declara que o app velho ignora o campo aditivo. A pendência registrada APP-MOSTRA-MOTOR-SEM-ROTULO confirma o problema histórico. A capacidade do cliente atualmente instalado de exibir a frase proposta **“Batida registrada. Horas em apuração.”** precisa ser demonstrada. Talvez seja possível usar uma resposta já compreendida pelo GET do espelho, sem tocar no POST da batida; a renderização e o comportamento do cache estão [nao verificado]. `app/api/views.py:1427-1438,1504-1529,1574-1593,1659-1664`; `app/docs/PENDENTES_RONALD.json:252-258`

**TXT vigente.** Gerar novamente substitui o arquivo anterior da empresa, conservando sua versão histórica. Reter temporariamente alguém que já constava do vigente pode retirar seus lançamentos do substituto. Ronald precisa autorizar o procedimento de reemissão integral após destravar a pessoa, com indicação inequívoca da cobertura parcial. `.claude/skills/dinheiro-e-exportacao/SKILL.md:45-48`; `app/folha/views.py:296-319`

## 26/12 13:03 · sessao 02140a89679d · - · - · origem=Ronald (tmux)

Lavratura e mensal compartilham o mesmo resultado do motor e os mapas por dia. D conserva valores completos e M arredonda campos mensais separadamente. A composição de atraso e saída antecipada pode produzir diferença de 0,60 minuto sem divergência nos insumos diários. `app/ponto/services/dia_pago.py:185-196,279-311,866-872`, `app/ponto/services/fechamento.py:1283-1289`, `app/folha/export.py:400-416`.

A sonda pode capturar os insumos da passada de M na linha 1389 e utilizar `lavrar()` em memória, interceptando exclusivamente os métodos de persistência das linhas. O cálculo diário permanece o original do sistema. `app/ponto/services/fechamento.py:1389-1395,1470-1506`, `app/ponto/services/dia_pago.py:353-383`.

A criação de feriado não possui carimbo no modelo. Existe trilha da criação pela porta manual, quando disponível. `app/core/models.py:5-30,285-306`, `app/core/views_config.py:83-96`. A causa dos 441 minutos permanece [a medir].

As demais referências, campos seguros da sonda e condições de recorrência foram encaminhados ao agente principal. Nenhum arquivo foi alterado.

## 26/12 13:03 · sessao 37489842d04c · - · - · origem=Ronald (tmux)

**2. Juntos.** Emissão pelo escritor único `emitir_evento_celula` no mesmo atomic do `Batida.objects.create`, incluindo os dias julgados pelo salvamento e o dia do turno. A batida hoje é criada antes de agendar o cálculo por `on_commit`, cujo callback não é durável. A duplicata retorna antes do agendamento, portanto o reenvio não recupera necessariamente o pedido perdido. `app/ponto/registro_batida.py:189-198,229-235,251-259,274-284`, `app/ponto/services/fechamento.py:2384-2431`, `app/ponto/portas/celula.py:1726-1737`.

**3. Sem célula.** A regeneração escolhe o primeiro dia de cada competência, buscando depois a célula desse dia. A ausência dessa célula faz o emissor omitir o pedido, inclusive quando existe outra célula na competência. `app/ponto/portas/celula.py:429-446,1748-1768`. A limitação está explícita em `app/ponto/nucleo.py:87-94`.

- Escolher representante real da mesma competência ajuda quando há outra célula, sem resolver a ausência total.
- Manter inline nesses casos preserva a latência atual e a fragilidade do callback.
- Recomendo permitir pedido financeiro puro na mesma fila, com `celula_id` anulável, migration e consumidor distinguindo pedido financeiro de lavra da célula. O ID atualmente é inteiro sem FK, mas obrigatório. `app/escala/models.py:2006-2035`. Proposta [nao verificado].

**4. Fila parada.** Cron de minuto, advisory lock por schema, lote 500 ordenado por criação/PK, 45 s conferidos entre lotes, até cinco tentativas. O corte da rodada reserva eventos posteriores. A baixa financeira ocorre em atomic durável com a lavra ou veto definitivo. Uma morte depois dessa baixa e antes da etapa de chamados permite retomar sem repetir a lavra. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1542-1599,1654-1769`. O consumidor imprime pendentes, idade e mortos. O vigia de 15 minutos alarma mortos e resíduos, mas idade é somente medida. `app/chamados/management/commands/consumir_eventos_celula.py:36-37`, `app/chamados/management/commands/reconciliar_chamados.py:115-143`, `app/config/crons.py:430`. Proposta de guarda financeira inclui mortos com pedido sem `recalculado_em`, pois o filtro atual os exclui. Pior atraso medido [nao verificado].

**8. Mesmo número.** Reusar a rotina de cálculo, os dias do salvamento e o universo de apuração. Preservar a ordem Empresa → Colaborador antes da leitura dos insumos, usada pelo TXT e pela batida. `app/ponto/services/fechamento.py:2384-2418,2457-2475`, `app/ponto/turnos.py:3260-3306`. Capturar competência e empresa do pedido para tratar cadastro que mude enquanto espera. A rotina pode contar uma lavra apesar de recusa do motor por ausência de dia, pelo que a baixa não pode depender apenas desse contador. `app/ponto/services/fechamento.py:1509,1574-1578`. Testar também a recusa do oráculo e as etapas posteriores à baixa, inclusive ponta pequena. `app/chamados/reconciliador.py:1700-1718`, `app/ponto/services/ponta_pequena.py:110-119`.

**9. Volta.** Há padrão de configuração persistente com `ParametroSistema`, e switch já consumido sem modificar settings de processo. A tela atual é somente leitura. Proposta de porta autorizada e auditada para a nova chave, que retorna novos registros ao inline preservando consulta, guarda e dreno de pedidos anteriores. `app/core/models.py:187-213`, `app/core/regua_cct.py:430-448`, `app/core/views_config.py:483-504`. Implementação [nao verificado].

## 26/12 13:03 · sessao ad75bfeb9008 · - · - · origem=Ronald (tmux)

- A origem dos cinco deltas de +0,60 minuto na rubrica de atraso inclui uma diferença comprovável na ordem do arredondamento. D conserva a soma bruta das horas de atraso e saída antecipada, enquanto M arredonda cada componente antes de compor o evento. Os componentes arredondados concordam nas cinco linhas individuais de x_1. A existência de mudanças nos minutos brutos por dia ainda está [a medir]. `app/ponto/services/dia_pago.py:23-24,278-283,836-872`, `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:401-417,465-466`.
- A decomposição diária dos insumos de M pode ser obtida em memória usando `sys.settrace` para capturar as variáveis do fechamento na linha 1395 e interromper `lavrar()` na linha 380, antes da transação persistente, com acesso aos objetos diários ainda não gravados em `novas`. Essa projeção usa a distribuição real e deve ser reconciliada com o M mensal, expondo separadamente eventual resíduo de arredondamento. `app/ponto/services/fechamento.py:1395,1469-1506`, `app/ponto/services/dia_pago.py:350-380`.
- O caminho histórico da competência 10 e o caminho de 11 em diante têm tratamentos distintos do feriado. A célula conserva o estado `trabalha`, enquanto a natureza do feriado é consultada no cadastro corrente. Mudanças retroativas podem modificar uma jornada inteira, inclusive 441 minutos. A causa de col951 permanece [a medir]. `app/ponto/calculador/regras.py:418-450`, `app/escala/models.py:1529-1554`, `app/ponto/services/cadastro_futuro.py:70-96`.
- O feriado não possui carimbo próprio de criação. Pode-se obter a data do registro de auditoria quando disponível. `app/core/models.py:5-27,285-316`, `app/core/views_config.py:75-94`.

## 26/12 13:03 · sessao fbda91bf691d · - · - · origem=Ronald (tmux)

- Batidas apuráveis e seu dia de jornada vêm de `batidas_apuraveis()` e `dia_das_batidas()`. A consulta por PK conserva a cauda do turno e permite exibir `timezone.localtime(timestamp)`. `app/ponto/turnos.py:2997-3028,3041-3069`; `CLAUDE.md:127-128`.
- Célula fornece `trabalha`, marcos pelo método `CelulaDia.marcos_presentes()`, `gerada_em`, `regenerada_em`, `editada_em` e `dna_anterior`. O DNA anterior representa somente a última versão substituída. `app/escala/models.py:1816-1889`.
- O cadastro `Feriado` carece de campo de criação. A data pode estar em `LogAuditoria`, filtrando por modelo, PK e ação `criar`, mas a importação automática usa `get_or_create()` sem essa trilha. Se ausente, a criação fica [nao verificado]. `app/core/models.py:5-30,285-315`; `app/core/views_config.py:83-95,135-153`.
- A alteração de feriado regenera somente células estritamente futuras, com `recalculo=False`. O recálculo de competência passada pode, portanto, consumir calendário atual junto a uma célula anterior. `app/core/signals.py:29-43`; `app/ponto/services/cadastro_futuro.py:70-96`; `app/core/feriados.py:135-169`.
- Ausências da folha vêm de `ausencias_do_periodo(c,dia,dia,para='folha')`. Datas, estado, minutos e intervalo podem ser impressos sem descrição. `app/ponto/turnos.py:2604-2630`; `app/ponto/models.py:749-778,815-829`.
- Decisões HE podem ser consultadas com suas datas de decisão, atualização e revogação. Atos da pergunta vinculada ao dia podem ser consultados por `pergunta__colaborador` e `pergunta__data_evento`, imprimindo `ato` e `ato_em`. `app/ponto/models.py:1352-1398`; `app/chamados/models.py:3026-3036,4816-4855`.
- D carrega a data da última lavratura, pois a operação exclui e recria suas linhas. G fornece `derivado_em`, `criado_em`, `atualizado_em`, `aprovado_em`. `derivado_em` é o carimbo específico do cálculo, podendo tornar-se nulo após invalidação. `app/ponto/services/dia_pago.py:379-381`; `app/ponto/models.py:385,459-484`.
- O mesmo envelope de x_2 usa role `leitor`, tenant `juliani`, montagem somente leitura e configuração da sombra. As proteções incluem GRANT SELECT e `default_transaction_read_only`. `bin/sonda_leitura.sh:142-180,235-240`.

## 26/12 13:02 · sessao e516b8f68a2c · - · - · origem=Ronald (tmux)

- **Retenção individual precisa de emenda expressa.** POUSO-REGRAVA revogou o desenho C e a retenção por divergência real, deixando somente a proposta de contrato autorizada. A retenção por HE permanece vigente. `app/docs/CORTES.md:1344,1348,857`; `app/docs/LEIS.md:117`.
- **Emendas necessárias:** POUSO-REGRAVA item 3, O1 COERENCIA-PORTAO e PORTA-MEDE-O-MES-QUE-FECHA, limitadas à pessoa com pedido financeiro durável pendente. A porta hoje deve recusar divergências de cartão/TXT e conservar seu veredito. `app/docs/BACKLOG.md:1448`; `app/docs/CORTES.md:1127-1130`.
- **Reversão proposta:** chave operacional no `ParametroSistema` existente, desligada por padrão, consultada em runtime. Desligar retoma o cálculo inline e mantém o consumidor responsável pelo estoque pendente. Escrita por comando auditado. Sem migration para a chave. `app/core/models.py:187-234`; `app/chamados/services/solicitacoes_no_app.py:10-21`; `app/chamados/management/commands/marcar_corte_sla.py:14-34`.
- **Teto proposto:** três fatias, duas voltas cada. Outbox e reversão; leitores financeiros e retenção; telas e ensaio integral. Abertura somente após aval. Prova por bateria, concorrência, falhas intermediárias, idempotência, igualdade dos leitores e DIFF de impacto. `CLAUDE.md:277-281`; `app/docs/LEIS.md:159`; `.claude/skills/fila-e-dossie/SKILL.md:34`.
- **Medição:** x_1 afirma P95 de 11 s para 5 s, ganho de 6 s ou 54,5%. x_2 contém roteiro prospectivo sem resultados, portanto pior atraso da fila, decomposição e redução dos 77 s ficam [nao verificado]. O histórico confirma 234–258 consultas e 250–320 ms por batida em medida anterior, além de 99% sem foto quando a resposta passa de 30 s. `app/docs/BACKLOG.md:826`.

A decisão exclusiva de Ronald é aprovar o alcance da emenda para conta pendente. Recomendo reter somente a pessoa identificada pelo pedido durável, com retorno automático ao conjunto elegível após lavra, mantendo as regras vigentes para divergência efetiva e os demais motivos de retenção. `app/docs/CORTES.md:857,1344-1348`; `app/docs/LEIS.md:140`.

## 26/12 12:50 · sessao bc15105bfc1e · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: devolver ao Ronald os saldos fora do lote e encaminhar os REDs ao Code | onde: app/core/tests/test_smoke_resolver.py:305

## Decisões

- **A-1 — B1:** predicado único exige módulo, ausência de GLPI, tipo e hora da tentativa. Oferta e POST compartilham o critério. `app/chamados/services/acoes_chamado.py:27`, `app/chamados/services/resolver_caso.py:247`, `app/chamados/views_resolver.py:272`. Testes em `app/chamados/tests/test_resolver_atos.py:39` e `:57`.
- **A-2 — B5:** HE avulsa reconfere estado e minutos vistos dentro da transação, após a trava do colaborador. Preserva decisões concorrentes. Invertida a expectativa defeituosa nas últimas linhas do teste do lote antigo. `app/chamados/services/resolver_he.py:85`, `app/chamados/services/resolver_he.py:144`, `app/chamados/tests/test_resolver_atos.py:391`.
- **A-3 — B13:** retirado `ausencia.dias`. O teste confere as datas abrangidas pelo documento. `app/chamados/services/resolver_caso.py:172`, `app/chamados/tests/test_resolver_decide.py:748`.
- **A-4:** retirados o atomic redundante do fio e a conferência duplicada do período. Os testes existentes cobrem rollback, fio legado e período da gaveta. `app/chamados/services/fio.py:1137`, `app/chamados/views_resolver.py:217`, `app/chamados/tests/test_resolver_decide.py:141`, `:183` e `:693`.
- **A-5:** primeiro callback da transação desarma a limpeza da foto após o commit. Acrescentado teste com `TransactionTestCase`. `app/chamados/views_resolver.py:295`, `app/chamados/tests/test_resolver_atos.py:132`.
- **A-6:** acrescentada a conferência do conteúdo visto nas decisões de pergunta, GPS e exceção. Retirados também os minutos sem leitor do conjunto de dias oferecidos para ciência em lote. `app/chamados/services/fio.py:922`, `:1007` e `:1036`, `app/chamados/services/resolver_he.py:42`. Testes em `app/chamados/tests/test_resolver_atos.py:166`, `:179`, `:195` e `:212`.

## Varredura dos atos

| Ato | Conferência no POST |
|---|---|
| Responder e encerrar | Chamado vivo, área e transição. `app/chamados/services/fio.py:1138` |
| Confirmar, corrigir e recusar pergunta | Alvo, resposta vigente e conteúdo visto. `app/chamados/services/fio.py:1007`, `:1036` |
| Aceitar GPS, advertir e recusar | Módulo, contexto visto e vínculo da batida. `app/chamados/services/fio.py:919`, `app/chamados/services/acoes_chamado.py:321` |
| Aprovar exceção | Predicado compartilhado e contexto visto. `app/chamados/views_resolver.py:272` |
| HE avulsa | Estado e minutos reconferidos sob trava. `app/chamados/services/resolver_he.py:144` |
| Ciência em lote | Período, universo e estado vigente, conforme o contrato existente. `app/chamados/services/resolver_he.py:106` |
| Aplicar ou recusar proposta | Assinatura e vínculo recalculados. `app/chamados/services/proposta_no_fio.py:96` |
| Troca de plantão | Conferência recalculada no POST. `app/ponto/views_troca_de_plantao.py:92` |
| Aprovar ou rejeitar ausência | A porta reconfere status e permissão. Os dias abrangidos podem mudar desde a abertura da gaveta. Saldo fora do lote. `app/ponto/views.py:2777`, `:2885` |
| Aceitar folga, corroborar e realocar | As portas antigas leem a sugestão ou o destino vigente. Falta vinculá-los ao que foi mostrado. Saldo fora do lote. `app/chamados/views.py:470`, `app/chamados/services/limbo_folgas.py:74` |
| Cobrar | Área, competência e limite diário conferidos. Falta reconferir o lado e a vigência do chamado. Saldo fora do lote. `app/chamados/views_cobrar.py:24` |

### Contexto e parâmetros

Os novos campos vistos têm leitores nos POSTs. Os campos genéricos dos formulários são consumidos pelo template. `app/chamados/views_resolver.py:274`, `:325`, `app/chamados/services/fio.py:1007`, `app/templates/chamados/partials/_resolver_pessoa.html:128`.

**Achado residual:** `diferenca` possui consumidores exclusivamente de teste. A produção consome `diferenca_json`. Sua retirada exige ajustar também um teste fora dos arquivos autorizados. `app/chamados/views_resolver.py:250`, `app/templates/chamados/partials/_resolver_pessoa.html:5`, `app/core/tests/test_smoke_resolver.py:379`.

## REDs e mutantes

Motivos previstos pela leitura da BASE. Execução dos REDs e mutantes **[nao verificado]**.

| Teste | Por que falha na BASE | Mutante a eliminar | [nao verificado]
|---|---|---|
| `app/chamados/tests/test_resolver_atos.py:39` | A oferta aceita o módulo com GLPI. | Retirar GLPI do predicado. |
| `app/chamados/tests/test_resolver_atos.py:57` | A abertura normal sem GLPI pode entrar na aprovação de batida. | Retirar a exigência de tipo ou hora. |
| `app/chamados/tests/test_resolver_atos.py:391` | Ciência avulsa substitui a autorização de outro admin. | Retirar a comparação do estado vigente. |
| `app/chamados/tests/test_resolver_atos.py:418` | Autorização avulsa substitui ciência ainda não vista. | Retirar a comparação do estado vigente. |
| `app/chamados/tests/test_resolver_atos.py:431` | A decisão grava os novos minutos sem que o admin os tenha visto. | Retirar a comparação dos minutos. |
| `app/chamados/tests/test_resolver_atos.py:444` | O formulário sem os campos vistos é aceito. | Retirar a guarda de página desatualizada. |
| `app/chamados/tests/test_resolver_atos.py:456` | O último dia decidido pode desaparecer do universo antes do clique repetido. | Retirar o retorno idempotente anterior à leitura dos minutos. |
| `app/chamados/tests/test_resolver_atos.py:475` | A autorização legítima funciona, mas o formulário não transporta o estado e os minutos vistos. | Retirar os campos ou impedir a autorização sobre ciência vista. |
| `app/chamados/tests/test_resolver_atos.py:132` | A exceção posterior ao commit executa a limpeza da foto gravada. | Retirar o primeiro callback de commit. |
| `app/chamados/tests/test_resolver_atos.py:166` | A aprovação utiliza a tentativa alterada após a leitura. | Retirar a comparação do contexto da exceção. |
| `app/chamados/tests/test_resolver_atos.py:179` | O GPS pode ser decidido sobre contexto alterado. | Retirar a comparação do contexto de GPS. |
| `app/chamados/tests/test_resolver_atos.py:195` | O despachante admite decisão de GPS em módulo incompatível. | Retirar a guarda de módulo. |
| `app/chamados/tests/test_resolver_atos.py:212` | O administrador decide sobre a nova resposta do colaborador usando o formulário anterior. | Retirar as comparações da resposta vista. |

## Bloqueio de integração

O smoke legado envia POSTs montados manualmente, sem copiar os campos ocultos da gaveta. A autorização de HE passará a ser recusada nessa condição, assim como as decisões de pergunta sem o conteúdo visto. Esse arquivo está fora da lista autorizada. `app/core/tests/test_smoke_resolver.py:305`, `:339`, `:373`, `:427`.

O percurso HE do smoke autorizado já exige os campos efetivamente enviados pelo navegador. `app/core/tests/test_smoke_resolver_portas.py:161`.

**Verificação local:** análise sintática dos nove arquivos modificados e `git diff --check` concluídos. Suíte, execução dos REDs, mutantes e certificação pelo opus **[nao verificado]**. [nao verificado]

## 26/12 12:48 · sessao f43a0fc28c19 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os REDs, mutantes e suíte | onde: app/templates/chamados/partials/_js_resolver.html:33

Construção de B9 e B10 concluída. A sintaxe Python e JavaScript foi conferida. REDs, mutantes e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## Decisões

| Decisão | Cura | Teste | [nao verificado]
|---|---|---|
| B-1 | Atualização coletiva pela URL aberta, em segundo plano, com descarte de resposta vencida. `app/templates/chamados/partials/_js_resolver.html:33` | `app/core/tests/test_smoke_resolver_portas.py:379`, `:430`, `:479` |
| B-2 | Conclusão da troca pelo `loadend` do próprio XHR, inclusive com a gaveta destacada. `app/templates/chamados/partials/_js_resolver.html:514` | `app/core/tests/test_smoke_resolver_portas.py:653` |
| B-3 | Resposta incerta exige releitura. Se falhar, mantém as decisões travadas e oferece Tentar de novo. `app/templates/chamados/partials/_js_resolver.html:268` | `app/core/tests/test_smoke_resolver_portas.py:554`, `:557`, `:560`, `:563` |
| B-4 | Marcador assinado por filtro e IDs visitados. Próxima seleciona os vivos ainda não mostrados. `app/chamados/views_resolver.py:152` | `app/chamados/tests/test_resolver_gaveta.py:160` |
| B-5 | Anterior retira os IDs da última página visitada. Numeração considera páginas percorridas e restantes. Saiu a paginação numérica por parâmetro `pagina=`. `app/chamados/views_resolver.py:159`, `app/templates/chamados/resolver.html:67` | `app/chamados/tests/test_resolver_gaveta.py:179`, `app/chamados/tests/test_resolver.py:337` |
| B-6 | Varredura das contagens, travas e navegação concluída na fonte. `app/templates/chamados/partials/_js_resolver.html:15`, `:334`, `app/chamados/views_resolver.py:157` | Certificação integral **[nao verificado]**. |

## Varredura

| Classe | Resultado na fonte |
|---|---|
| `listaMudou()` | Espera coletiva visível, com atualização manual disponível em caso de falha. `app/templates/chamados/partials/_js_resolver.html:15`, `:33` |
| Reconciliação individual | Pílulas recebem a diferença do servidor. Remoção, mudança de ordenação e fotografia incompatível levantam aviso sobre lista, números e páginas. `app/templates/chamados/partials/_js_resolver.html:183`, `:216`, `:246` |
| Gravação | Conclusão libera a pessoa. Resposta incerta mantém a oferta antiga protegida até a releitura. `app/templates/chamados/partials/_js_resolver.html:334`, `:356`, `:423`, `:523` |
| Próxima página | Cada GET seleciona o universo vivo do filtro excluindo os IDs visitados. `app/chamados/views_resolver.py:157` |
| Fim da página | Link da gaveta acompanha a paginação atualizada. `app/templates/chamados/partials/_js_resolver.html:169` |

## RED-CERTO

| Teste | Por que falha na BASE | Mutante a aplicar | [nao verificado]
|---|---|---|
| Folga coletiva, `test_smoke_resolver_portas.py:379` | O percurso anterior exigia expressamente os números velhos e o clique manual. BASE `app/core/tests/test_smoke_resolver_portas.py:409` | Retirar a chamada de atualização coletiva. |
| Decisão durante a busca, `test_smoke_resolver_portas.py:430` | A BASE não inicia a busca automática. BASE `app/templates/chamados/partials/_js_resolver.html:245` | Retirar a espera pelo POST concorrente ou a comparação de revisão. |
| Falha da busca coletiva, `test_smoke_resolver_portas.py:479` | A BASE não realiza o GET coletivo. BASE `app/templates/chamados/partials/_js_resolver.html:245` | Ocultar o aviso e o link quando a busca falhar. |
| Troca com resposta perdida, `test_smoke_resolver_portas.py:653` | O evento de conclusão depende do documento e pode deixar a pessoa em `gravando`. BASE `app/templates/chamados/partials/_js_resolver.html:381` | Recolocar a conclusão exclusiva no `htmx:afterRequest` do documento. |
| Resposta perdida, `test_smoke_resolver_portas.py:554` | Libera os botões sobre a fotografia antiga. BASE `app/templates/chamados/partials/_js_resolver.html:232` | Tratar resposta incerta como recusa definitiva. |
| Releitura perdida, `test_smoke_resolver_portas.py:557` | A BASE não oferece nova tentativa de releitura com a decisão protegida. BASE `app/templates/chamados/partials/_js_resolver.html:179` | Retirar `oferecerReleitura()`. |
| Resposta 5xx, `test_smoke_resolver_portas.py:560` | JSON de erro pode liberar a oferta antiga. BASE `app/templates/chamados/partials/_js_resolver.html:194` | Retirar a classificação antecipada de 5xx como resposta incerta. |
| Resposta ilegível, `test_smoke_resolver_portas.py:563` | A BASE identifica a incerteza e libera os botões. BASE `app/templates/chamados/partials/_js_resolver.html:232` | Retirar a releitura obrigatória da resposta incerta. |
| Troca bem-sucedida, `test_smoke_resolver_portas.py:571` | A BASE apresenta aviso e conserva a lista antiga. BASE `app/templates/chamados/partials/_js_resolver.html:397` | Desativar a atualização coletiva da troca. |
| Pessoa nunca visitada, `app/chamados/tests/test_resolver_gaveta.py:160` | A comparação de posição exclui quem passou para antes do marcador. BASE `app/chamados/views_resolver.py:157` | Restaurar o corte pela posição anterior. |
| Anterior após saídas, `app/chamados/tests/test_resolver_gaveta.py:179` | Anterior utiliza paginação numérica sobre a lista remanescente. BASE `app/chamados/views_resolver.py:188` | Restaurar o retorno por posição numérica. |

A verificação dos mutantes e dos motivos efetivos dos REDs permanece **[nao verificado]** até a execução pelo Code.

Não executei suíte, migration, commit ou operação de produção. Alterações restritas aos oito arquivos autorizados acima. [nao verificado]

## 26/12 12:48 · sessao fa59f3cd41c2 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: medir os 8 ids pelo classificador com a mesma entrada do gerador do TXT | onde: app/folha/views.py:204

## DIVERGENCIA

Nenhuma encontrada contra regra viva não dispensada pelo aval, nos trechos conferidos.

O item (3) autoriza somente o contrato. A alteração futura do veredito da porta do TXT ainda exige atenção às regras vigentes. (`app/docs/CORTES.md:1344-1348`)

## OBSERVACAO

**1. Item (1) — escala e vínculo.** A decisão respeita a PARADA item 2, que exige `!` para tocar dado de escala ou vínculo, inclusive retroativo. A sessão permanece em leitura. A cura estrutural continua depois do TXT da competência 12. (`CLAUDE.md:193-196`, `app/docs/BACKLOG.md:1946`)

**2. Item (1) — o classificador responde por pessoa.**

Assinatura em `app/folha/export.py:881`:

```python
classificar_export(empresa, mes, ano, fechamentos=None, *, abertos_gravados=None)
```

Devolve lista de dicionários com `colaborador_id`, `nome`, `codigo_dominio`, `status`, `motivo`, `detalhe` e `travas_aprovacao`. É uma função de leitura. (`app/folha/export.py:882-898`)

Lê:

- FechamentoMensal, cadastro e catálogo de rubricas. (`app/folha/export.py:899-913`)
- Desligamento, código Domínio, férias, batidas apuráveis e previsto. (`app/folha/export.py:985-1097`)
- Vereditos da célula e homologação das rubricas. (`app/folha/export.py:1098-1109`, `app/folha/export.py:1352-1360`)
- Retrato lavrado de HE e decisões vigentes. (`app/folha/export.py:1111-1153`, `app/ponto/services/gestao_he.py:83-95`)

**A medição precisa reproduzir a entrada utilizada pelo gerador.** A chamada simples lê o fechamento gravado. O Gerar TXT injeta a apuração em somente leitura e os turnos abertos gravados. O montador ainda verifica o status do fechamento e as rubricas emitíveis. (`app/folha/views.py:204-211`, `app/folha/export.py:828-859`)

Uma pessoa ausente do universo retornado precisa ser identificada como tal.

**3. Item (2) — K10 confirmado.** Está declarado em `app/core/juizes.py:367` e implementado em `app/folha/services/competencia_paga.py:23-63`.

`competencia_ja_paga(empresa_id, mes, ano, *, fonte=False)` devolve um booleano ou, quando solicitada a fonte, `exportacao`, `paga_fora_do_sistema` ou `None`.

| Competência | Evidência disponível |
|---|---|
| 10/2026 | Empresas 2, 3 e 4 pagas fora do sistema. O corte manda cadastr á-las como pagas. `app/docs/CORTES.md:760` |
| 11/2026 | Folha já paga, TXT destinado à homologação. `app/docs/CORTES.md:1065` |
| 12/2026 | Resposta efetiva do K10 por empresa [nao verificado]. |

A referência a `app/docs/CORTES.md:1350` confere literalmente: *“ela foi paga a mao e tem holerite publicado”*.

O K10 consulta TXT vigente ou marca externa ativa. O pagamento declarado no corte e a existência efetiva dessas linhas são fatos distintos. (`app/folha/services/competencia_paga.py:46-63`)

**4. Item (2) — HE do desligado.** Confirmado. O classificador exclui do crivo de HE quem o juiz `esta_desligado` reconhece como desligado. A rescisão da própria competência sai antes desse crivo. (`app/folha/export.py:985-990`, `app/folha/export.py:1126-1138`)

O teste existente cobre inclusive o desligado que ainda entra no mensal de competência anterior. (`app/folha/tests/test_he_retem_so_o_colab.py:339-351`)

A extensão expressa da LEI-DESLIGADO-NAO-TRAVA é compatível com a manutenção da L-097 sobre HE sem decisão. (`app/docs/CORTES.md:703`, `app/docs/LEIS.md:117`)

**5. Item (2) — fonte da rescisão.** A casa já possui leitura do intervalo até o desligamento, inclusive, e soma dos dias lavrados. (`app/folha/services/rescisao.py:12-16`, `app/ponto/services/dia_pago.py:836-860`)

A soma por intervalo exclui ajustes mensais de banco e DSR e distingue ausência de lavratura de ausência de apuração. Isso sustenta o contrato sob a L-002 e a L-095. (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:115`)

**6. Item (2) — cadastro, tabelas e migration.** Há cadastro de empresa com precedente de vigência em `DateField`. (`app/colaboradores/models.py:40-46`, `app/colaboradores/models.py:117-120`)

A tela exige `editar_cadastro` e chama `criar_empresa` ou `atualizar_empresa`, os escritores existentes. (`app/colaboradores/views.py:597-600`, `app/colaboradores/views.py:631-652`, `app/colaboradores/services/estrutura.py:15-24`)

As duas tabelas da rescisão cabem em `folha/`, com precedente de migration e referência à empresa em `app/folha/migrations/0014_competenciapagaforadosistema.py:53-82`. O campo de início exige também alteração do cadastro da empresa. Tudo isso pode ser feito sem editar `ponto/`.

**7. Item (2) — existe caso sem caminho de emissão.** As duas condições de entrada podem coexistir logicamente, porém deixam uma lacuna operacional.

Contraexemplo hipotético:

- Uma pessoa é desligada depois da data de início da funcionalidade.
- O mensal da empresa é gerado primeiro, excluindo essa pessoa pela rescisão.
- O TXT mensal vigente torna o K10 verdadeiro para toda a empresa naquela competência.
- O novo TXT de rescisão fica proibido pelo próprio aval, embora a pessoa não tenha entrado no mensal.

O caso decorre de `app/folha/export.py:54-60`, `app/folha/export.py:985-990` e `app/folha/services/competencia_paga.py:55-63`.

A mesma situação pode impedir uma correção posterior de rescisão. A ocorrência em produção está [nao verificado].

**8. Item (2) — vigência e correção.** A emenda ao DINHEIRO item 3 é expressamente limitada à rescisão. O mensal conserva a substituição do arquivo vigente por empresa e competência. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`)

O contrato precisa refletir a vigência por pessoa e desligamento, inclusive quando houver substituição de uma pessoa dentro de arquivo coletivo. Aplica-se a regra de escritor único e trilha do ato crítico. (`CLAUDE.md:26-28`)

A investigação das nove diferenças respeita a L-099. A causa estrutural pertence à obra dona, enquanto cadastro e batida têm destino próprio. (`app/docs/LEIS.md:124`)

**9. Item (3) — fila existente confirmada.**

- `EventoCelula` guarda pessoa, célula, data, pedido financeiro e baixa do recálculo. (`app/escala/models.py:2006-2028`)
- O escritor único é `emitir_evento_celula`. (`app/ponto/portas/celula.py:1726-1737`)
- `_emitir_pedido_recalculo` escolhe um dia representante por competência e só emite onde encontra célula. (`app/ponto/portas/celula.py:1748-1768`)
- O consumidor roda a cada minuto, processando o pedido financeiro antes da reconciliação dos chamados. (`app/config/crons.py:429`, `app/chamados/reconciliador.py:1699-1718`)

Hoje, em dia sem célula, o cartório retorna sem julgá-la. A batida permanece gravada e o fechamento segue pelo caminho de recálculo por evento, conforme os dias julgados. (`app/ponto/services/cartorio.py:2445-2447`, `app/ponto/registro_batida.py:229-237`, `app/ponto/registro_batida.py:274-284`)

**10. Item (3) — os sete pontos do contrato.**

| Ponto | Conferência |
|---|---|
| Gravação conjunta | Necessária. Hoje registro e recálculo são atos distintos. `app/ponto/registro_batida.py:229-237` |
| Dia sem célula | Lacuna real do emissor financeiro atual. `app/ponto/portas/celula.py:1760-1768` |
| Fila parada ou atrasada | Há limite de cinco tentativas e eventos mortos. `app/chamados/reconciliador.py:1542-1544,1579-1588` |
| Aprovação, TXT, porta e retrato | Precisam considerar a defasagem. `app/ponto/views.py:1285`, `app/folha/views.py:204-211`, `app/folha/porta_export.py:804`, `app/folha/retrato_folha.py:1366` |
| Telas durante a espera | A exigência de identificação do número desatualizado respeita a L-095. `app/docs/LEIS.md:115` |
| Redução dos 77 segundos | Quanto pode baixar permanece [nao verificado]. |
| Igualdade final e reversão | Devem integrar o contrato e sua futura prova. `CLAUDE.md:22-23,39-45` |

Não há contradição necessária com a batida nunca barrada, a L-095 ou a L-113, desde que o desenho preserve o escritor e a apuração pelo evento. (`CLAUDE.md:124-125`, `app/docs/LEIS.md:115,160`)

Há um corte adicional importante, **POUSO-REGRAVA-2212-1900**, que revogou o desenho anterior de retenção individual das divergências da porta e autorizou somente o estudo seguinte. O contrato deverá explicitar eventual emenda ao veredito vigente. O aval atual pede somente o desenho. (`app/docs/CORTES.md:1344-1348`, `app/docs/BACKLOG.md:1448`)

**11. VEZ e CODEX-VOLTOU-2612-0045.** O restante da ordem continua coerente ao retirar a PILHA de sua posição anterior, preservando a precedência da ORDEM VIVA, da PISTA-PESO, dos trabalhos em voo e do saldo da V3. (`app/docs/CORTES.md:2064-2067`, `app/docs/BACKLOG.md:8-10,1782`)

As leituras antecipadas cabem em vaga realmente sem passo, respeitando os trabalhos prioritários e a precedência da parte A da Folha. (`.claude/skills/fila-e-dossie/SKILL.md:16-35`, `app/docs/CORTES.md:2193`)

**12. TETO, Proibido e Pronto.**

- As duas fatias com duas voltas cada têm teto escrito. A dispensa de LAÇO é expressa. (`CLAUDE.md:277-281`)
- A construção em `folha/` segue mão única, com RED, verificador, suite inteira, mutantes e leitura final por opus. (`CLAUDE.md:163-178`) [nao verificado]
- As proibições respeitam as zonas invioláveis e o escopo literal. (`CLAUDE.md:31-32,122-125`)
- Marcar as três paradas respondidas segue a regra de registro `RESPONDIDA por <aval/hora>`. (`.claude/skills/paradas-e-avais/SKILL.md:53-54`)

## NAO VERIFICADO

- Classificação atual dos oito IDs, motivos individuais de retenção e presença efetiva no TXT da competência 12.
- Registros efetivamente ativos consultados pelo K10 nas competências 10, 11 e 12.
- As nove causas, os números de impacto e a execução das medidas na sombra.
- Ganho possível sobre os 77 segundos e equivalência financeira da futura implementação.
- Registro do aval TRES-RESPOSTAS-2612-1245 na cópia.

O contrato da rescisão e o contrato da batida podem seguir nos limites aprovados. O caso sem caminho de emissão da observação 7 precisa permanecer explícito antes da construção. (`CLAUDE.md:31-32,197-207`)

## 26/12 12:45 · sessao 937f3c4fdc02 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: bloqueia 11 | fila 2 | commit ee55034c822cff1fab8d13712d77907ef7112dc4 | proximo: volta 2, última permitida pelo aval, seguida dos portões pendentes | onde: mensageria/nucleo/catalogo.py:136

## 1. Bloqueio por bloqueio

A classificação segue o PRINCÍPIO 7b, considerando permissões, mistura silenciosa de dados, regressões e entregas obrigatórias. `CLAUDE.md:161-179`.

### B01 — Permissão pelo roteamento. Curado em parte

**Classe: bloqueio de permissão.**

A consulta reconhecida como catálogo agora antecede a busca global. O retorno `pedido:null` também encerra corretamente essa consulta. A cura desses dois caminhos foi na origem. `mensageria/nucleo/views.py:145-150`; `mensageria/nucleo/catalogo.py:193-228`.

Ainda existem perguntas do catálogo que escapam dessa proteção.

- «Arquivo de atestados» não encontra `arquivo` em `_LISTA` e pode seguir para o chat geral.
- «Relatório de atestados da Maria Silva do posto Ponto Azul» encontra `ponto` em `_SEGUE_COMO_HOJE`, antes de considerar o pedido de relatório.

Nos dois casos, a decisão decorre diretamente das expressões e da ordem do roteador. `mensageria/nucleo/catalogo.py:27-38,136-153`.

O segundo percurso pode carregar a pessoa e suas ausências pela API que utiliza a credencial do serviço e busca sem `visiveis`. `mensageria/nucleo/ferramentas.py:676-705`; `mensageria/nucleo/core_client.py:377-393`; `app/api/views_mensageria.py:1029-1102`.

Há também busca nominal no desempate pendente pelo conjunto de referências anteriormente oferecido, antes de conferir a autorização e a visibilidade atuais. A consulta posterior revalida esses direitos. `app/core/views_ia.py:941-962`; `app/core/ia_catalogo.py:994-1044`.

**Provas da cura parcial:** `mensageria/nucleo/tests/test_catalogo.py:165,213` e `app/core/tests/test_ia_catalogo_chat.py:253,410`.

**Destino:** volta 2. Fechar a precedência dos pedidos de relatório e a busca de desempate pela autorização vigente.

### B02 — Persistência no navegador. Curado em parte

**Classe: bloqueio de permissão e dado pessoal.**

Os novos turnos com motivo `catalogo_` ficam somente na conversa aberta. O teste de download, recarga e troca de administrador comprova esse percurso. `app/templates/core/_copiloto.html:230-237`; `app/core/tests/test_smoke_clique_ia_perguntar.py:369-478`.

Entretanto:

1. A limpeza do histórico legado identifica somente respostas que possuem `arquivos`. Uma contagem zero, um conselho ou um desempate gravado pela versão anterior sem botão continua sendo restaurado sob a chave compartilhada `hxIaFio`. `app/templates/core/_copiloto.html:142-163`.
2. Quando a mensageria devolve `pedido_ilegivel` ou `erro_transitorio`, o core conserva esse motivo. O navegador grava a pergunta inteira, com eventual nome ou CPF. O mesmo ocorre quando o core devolve HTTP 200 com `servico_fora` ou `demorou`. `mensageria/nucleo/catalogo.py:187-200`; `app/core/views_ia.py:1036-1067`; `app/templates/core/_copiloto.html:230-237`.
3. O erro capturado diretamente pelo `fetch` fica corretamente fora da persistência. `app/templates/core/_copiloto.html:237`.

O teste de legado representa exclusivamente uma resposta antiga com arquivo. `app/core/tests/test_smoke_clique_ia_perguntar.py:266-321`.

**Destino:** volta 2. Cobrir todos os desfechos da consulta e eliminar também os resultados legados identificáveis pela marca da consulta.

### B03 — CPF e texto médico. Curado em parte

**Classe: bloqueio de dado pessoal.**

O pedido canônico substitui o CPF resolvido pelo nome. A duplicação `pedido_original` foi retirada, e o diário deixou de copiar o JSON devolvido pelo modelo. `app/core/ia_catalogo.py:958-961`; `app/core/views_ia.py:910-929`; `mensageria/nucleo/catalogo.py:218-225`.

**Provas:** `app/core/tests/test_ia_catalogo_chat.py:310,336,347` e `mensageria/nucleo/tests/test_catalogo.py:188,199`.

Restam duas formas de persistência e transporte introduzidas pela obra.

- O pedido canônico copia o `recorte` original. Um campo como `posto` aceita qualquer texto não vazio. Uma consulta coletiva com esse campo contendo texto médico ou CPF, sem correspondência cadastral, pode responder zero pessoas e guardar esse valor na sessão e no pedido de arquivo. Na continuação, ele volta ao modelo. `app/core/ia_catalogo.py:835-853,958-961,1009-1018,1068-1088`; `app/core/views_ia.py:910-920,1031-1034`; `mensageria/nucleo/catalogo.py:165-173`.
- Um pedido anterior guardado pela primeira versão com CPF cru é encaminhado diretamente ao serviço. A sanitização acontece na construção de novos pedidos canônicos. `app/core/views_ia.py:1031-1034`; `app/core/ia_catalogo.py:958-961`. A existência desse estado em produção está [nao verificado].

O contrato x_3 aceita expressamente a pergunta original enviada ao modelo e a política anterior do diário. Essa decisão encontra respaldo nos itens (5) e (10) do aval. `app/docs/CORTES.md:2099,2104`.

**Destino:** volta 2. Canonizar também os valores persistidos dos filtros e tratar estados anteriores à cura.

### B04 — Auditoria. Curado em parte

**Classe: bloqueio de entrega obrigatória.**

A auditoria estrita foi centralizada nas consultas válidas, inválidas, recusadas e nos esclarecimentos. A emissão de arquivo passa novamente pela consulta autorizada. `app/core/ia_catalogo.py:877-955,981-1088`; `app/relatorios/views.py:1550-1582`.

Ainda faltam registros:

- `pedido_ilegivel` e `erro_transitorio` provenientes do interpretador do catálogo chegam ao retorno geral do core, sem `consultar` nem `recusar`. `mensageria/nucleo/catalogo.py:187-200,224-228`; `app/core/views_ia.py:1046-1067`.
- Envelope externo inválido termina em `servico_fora`, também sem auditoria. `app/core/views_ia.py:1044-1047`.
- A recusa inicial do usuário que perdeu todas as ações da IA precede qualquer registro da consulta. `app/core/views_ia.py:977-980`.
- No arquivo conhecido, recusado por perda de todas as permissões, a porta conhece o pedido guardado, mas registra somente assuntos, formato e ações faltantes. Período, seleção de colunas e pessoas solicitadas desaparecem da trilha. `app/relatorios/views.py:1555-1564`; `app/core/ia_catalogo.py:922-927`.

**Provas da cura parcial:** `app/core/tests/test_ia_catalogo.py:1104,1144,1162`; `app/core/tests/test_ia_catalogo_arquivo.py:180,330,396`; `app/core/tests/test_ia_catalogo_chat.py:421,470`.

A falha do escritor estrito impede a entrega dos dados e do arquivo. A exceção é propagada, conforme o contrato testado. `app/core/observ.py:94-110`; `app/core/tests/test_ia_catalogo_chat.py:470`; `app/core/tests/test_ia_catalogo_arquivo.py:396`.

**Destino:** volta 2. Completar a trilha nas fronteiras restantes e conservar os parâmetros auditáveis do arquivo conhecido.

### B05 — Ausência indeterminada. Curado em parte

**Classe: bloqueio de representação da conta.**

A conta passou corretamente a usar `dias_da_ausencia`, com o tipo vivo e a janela correspondente. O histórico conta os dias transcorridos até hoje. `app/core/ia_catalogo.py:237-241`; `app/ponto/turnos.py:2927-2944`.

A duração indeterminada, porém, aparece exclusivamente na coluna `data_fim`. A frase principal continua dizendo apenas a quantidade de dias, sem declarar que são transcorridos.

Se o usuário escolher somente `dias`, ou se o afastamento aberto estiver fora das dez primeiras linhas da conversa, o caráter indeterminado desaparece do texto apresentado. `app/core/ia_catalogo.py:180-187,264-288,756-777`.

A escolha das colunas deve ser respeitada, mas a frase precisa declarar o que a conta significa, como exige o item (3). `app/docs/CORTES.md:2097`.

**Provas da cura numérica:** `app/core/tests/test_ia_catalogo.py:1207` e `app/core/tests/test_ia_catalogo_arquivo.py:143`. Faixas fechadas e raízes legadas continuam cobertas em `app/core/tests/test_ia_catalogo.py:76,97,192,207`.

**Destino:** volta 2. Conservar a conta oficial e declarar na frase o alcance da duração indeterminada.

### B06 — Continuidade. Curado em parte

**Classe: bloqueio de mistura silenciosa.**

O período absoluto agora permanece no pedido canônico. O core reaproveita a escolha somente quando recebe `continua_pedido is True` e a lista de pessoas coincide. `app/core/ia_catalogo.py:958-961`; `app/core/views_ia.py:910-920,1050-1055`.

O metadado ainda pode ser incorreto:

- Depois de escolher um homônimo, «novembro?» não encontra assunto nem expressão de continuidade e segue para o chat antigo.
- O nome parcial «Li» é admitido pelo leitor oficial, que aceita palavras de duas letras. O roteador exige três. Após o desempate de uma consulta por Li, uma pergunta independente como «relatório de atestados de Li em PDF» pode receber `continua_pedido=True` pela presença de PDF e herdar a escolha anterior, se o modelo devolver novamente `["Li"]`. `app/core/busca.py:63-64,143-150`; `mensageria/nucleo/catalogo.py:56-58,90-121,136-162`; `app/core/views_ia.py:1050-1055`.

**Provas da cura parcial:** `app/core/tests/test_ia_catalogo_chat.py:278-309` e `mensageria/nucleo/tests/test_catalogo.py:269,277`. O primeiro teste atravessa a virada de dia com a sessão válida e conserva novembro.

**Destino:** volta 2. Corrigir o reconhecimento da dependência e alinhar o reconhecimento nominal ao contrato da busca oficial.

### B07 — Ordem e ações. Curado em parte

**Classe: bloqueio de regressão e divergência do aval.**

A correção de `troque ... arquivo anexado` está na origem, em `pede_relatorio`. O procedimento também passou a exigir uma expressão de solicitação. `app/core/intake.py:215-243`; `mensageria/nucleo/ferramentas.py:2165-2199`.

**Provas:** `app/core/tests/test_ia_catalogo_chat.py:139,554`; `mensageria/nucleo/tests/test_catalogo.py:125,301`.

Persistem os escapes de precedência descritos em B01. Além disso, o caso antigo `passou_de_44h` conserva o motivo, mas o core acrescenta uma lista de assuntos à resposta antiga. O teste foi escrito para exigir precisamente essa alteração. `eval/golden.py:309`; `app/core/views_ia.py:1061-1067`; `app/core/tests/test_ia_catalogo_chat.py:545-552`.

O aval manda conservar a resposta do caminho antigo. `app/docs/CORTES.md:2098,2107`.

**Destino:** volta 2. Preservar o contrato das perguntas antigas e limitar a nova recusa às perguntas a que ela efetivamente se destina.

### B08 — Combinações, históricos e arquivos. Curado

A escala coletiva lê desde o primeiro vínculo, inclusive quando o recorte é empresa ou praça. Os trechos são agrupados por vínculo e horário do dia lido pela autoridade existente. `app/core/ia_catalogo.py:354-439`.

O saldo de férias é projetado para todas as pessoas do recorte, inclusive sem agendamento. A seleção explícita de colunas de agendamento exclui a seção de saldo. `app/core/ia_catalogo.py:319-344,746-777,1077-1080`.

PDF e CSV explicitamente solicitados estão disponíveis também para conselhos vazios. O teto de 3.000 linhas foi retirado da consulta e do clique. `app/core/ia_catalogo.py:780-806`; `app/relatorios/views.py:1571-1582`.

**Provas:** `app/core/tests/test_ia_catalogo.py:407,455,1228,1310`; `app/core/tests/test_ia_catalogo_arquivo.py:295,318`.

Cura na origem dos leitores e da projeção. O prazo para arquivos arbitrariamente grandes permanece [nao verificado].

### B09 — Permissões do conselho de férias. Curado

O gate `ver_ausencias` antecede a leitura dos colegas. Sem essa ação, a quantidade fica indisponível. A oferta de agendamento exige a ação da intenção existente. `app/core/ia_catalogo.py:577-580,620-641`.

**Prova:** `app/core/tests/test_ia_catalogo.py:1363-1384`, inclusive com asserção de que o leitor de ausências não foi chamado.

Cura na origem.

### B10 — Correção dos conselhos. Curado em parte

**Classe: bloqueio de entrega obrigatória.**

O conselho recusa quantidade superior ao saldo. A escala vigente vem do carregador oficial, separada daquela que o diagnóstico analisou. `app/core/ia_catalogo.py:535-550,588-592`.

**Provas:** `app/core/tests/test_ia_catalogo.py:807,1385`.

O link para edição do modelo analisado está correto quando existe permissão e o modelo é editável. O caminho de leitura, contudo, aponta para a lista de escalas filtrada por nome. Essa tela reúne os vínculos vigentes de hoje. Se houve troca de vínculo, ela pode mostrar a escala nova, embora a proposta se refira à anterior. `app/core/ia_catalogo.py:498-509`; `app/escala/views.py:166-195,269-284`.

O propositor admite efetivamente vínculos encerrados dentro da janela elegível. `app/escala/services/propositor.py:420-464`.

O teste monta um vínculo anterior e outro vigente, mas confere somente a URL do link de leitura. Não demonstra que seu destino exiba o vínculo analisado. `app/core/tests/test_ia_catalogo.py:1396-1416`.

**Destino:** volta 2. Entregar o acesso de leitura ao objeto efetivamente analisado pelo conselho.

### B11 — Fórmula em CSV. Curado

A neutralização está na fronteira CSV do catálogo e alcança células, cabeçalhos, títulos e abertura. Inteiros, decimais e números negativos conservam seus tipos até o gerador. `app/core/ia_catalogo.py:143-146,791-806`; `app/relatorios/views.py:1515-1529`.

**Provas pela emissão:** `app/core/tests/test_ia_catalogo_arquivo.py:340,350,383`.

Os sete prefixos testados ficam protegidos. A interpretação efetiva em uma instalação do Excel está [nao verificado].

### B12 — Pedido malformado. Curado em parte

**Classe: bloqueio de validação e ampliação silenciosa do universo.**

Os cinco campos são obrigatórios, os tipos principais são validados e `{}` chega ao core para recusa. `app/core/ia_catalogo.py:818-874`; `mensageria/nucleo/catalogo.py:176-200,226-228`.

Restam dois contraexemplos diretos.

**Filtro nulo** — um pedido contendo `recorte:{"tipo":null}` perde esse filtro silenciosamente e pode devolver todas as ausências autorizadas. O mesmo vale para um posto nulo. `app/core/ia_catalogo.py:835-839,1003-1018,1074-1080`.

**Lista externa** — o interpretador extrai o texto entre a primeira `{` e a última `}`. Assim, uma resposta do modelo como

```json
[{"pedido":{"assunto":["ausencia"],"pessoas":[],"recorte":{},"periodo":null,"saida":["lista"]}}]
```

é convertida em pedido válido, embora o envelope seja uma lista. `mensageria/nucleo/catalogo.py:176-184`.

Os testes cobrem campos faltantes, `{}`, listas dentro do pedido e envelopes externos simples. Não exercitam esse envelope com objeto interno nem os filtros nulos. `app/core/tests/test_ia_catalogo.py:1177-1188`; `app/core/tests/test_ia_catalogo_chat.py:530-543`; `mensageria/nucleo/tests/test_catalogo.py:247-256`.

**Destino:** volta 2. Fechar a forma do envelope e dos filtros antes de consultar. O registro das falhas de interpretação integra B04.

### B13 — Veredito da madrugada. Curado em parte

**Classe: bloqueio de integridade do julgamento.**

Os cinco campos dos quatro pedidos golden agora estão presentes. Campos faltantes e tipos principais incorretos recebem julgamento determinístico. Falhas `erro_api` e `erro_parse` ficam fora do placar. `eval/golden.py:8-21`; `eval/juiz.py:232-267`; `eval/noturno.py:17-22,67-82`.

Ainda há falsos acertos:

1. `saida:["resposta","docx"]` pode receber `pedido_certo`, pois o juiz verifica apenas se a saída esperada está contida na recebida. O core recusa `docx`. `eval/juiz.py:261-262`; `app/core/ia_catalogo.py:854-856`.
2. `assunto:["AUSENCIA"]` pode ser considerado equivalente a `["ausencia"]`, porque a normalização destinada aos nomes também alcança o assunto. O core exige as chaves exatas. `eval/juiz.py:248-264`; `app/core/ia_catalogo.py:824-827`.
3. `julgado` aceita qualquer valor verdadeiro fora de `erro_api` e `erro_parse`, inclusive `?` e rótulos inventados. Eles entram no histórico e podem substituir a última classificação válida usada para comparação. `eval/juiz.py:34-39`; `eval/noturno.py:17-22,40-44`.

**Provas da cura parcial:** `eval/test_catalogo.py:48,71,79,100,125`; `eval/test_noturno.py:175`.

O próprio teste em `eval/test_catalogo.py:134` aceita `invencao` como veredito efetivo.

**Destino:** volta 2. Validar valores admitidos pelo pedido e reconhecer somente vereditos com significado declarado.

### B14 — Concorrência da madrugada. Curado em parte

**Classe: bloqueio de conservação do veredito.**

Duas execuções normais de `noturno` em processos distintos têm nomes próprios. O JSONL usa abertura exclusiva, o gerador recebe destino específico e o modelo recebe os casos pela entrada do processo. `eval/harness.py:96-120`; `eval/noturno.py:40-59`; `eval/juiz.py:117-130`; `eval/investigador.py:203-209`.

**Provas:** `eval/test_noturno.py:189,200,205,215,240`; `eval/test_catalogo.py:116,136`.

Contudo, a execução direta de `juiz.py` aceita uma rodada já julgada, inclusive selecionando a última automaticamente. Se a nova tentativa for incompleta, publica sobre o mesmo `_veredito.json`. O último veredito válido dessa rodada pode, portanto, ser apagado. A publicação atômica protege contra arquivo parcial, mas permite a substituição integral. `eval/juiz.py:42-47,391-419`.

**Destino:** volta 2. Conservar o último julgamento válido também quando houver rejulgamento da mesma rodada.

A ocorrência de rodadas simultâneas ou rejulgamentos em produção está [nao verificado].

## 2. Fila e código simples

| Item | Classe, prova e destino |
|---|---|
| F01 anterior | **Curado.** A projeção redundante `rotulos` saiu. O teste agora verifica os cabeçalhos efetivamente usados. `app/core/ia_catalogo.py:442-466`; `app/core/tests/test_ia_catalogo.py:523-540`. |
| F02 novo | **Fila.** O caminho de escala com horário repete a composição de carregadores cuja documentação declara um sítio único. Ambos ainda chamam os mesmos leitores. Simplificação no esmeril da obra. `app/core/ia_catalogo.py:375-384`; `app/escala/alimentacao.py:350-374`. |
| F03 novo | **Fila.** Os saldos carregam `avisos` e os transformam em texto. A conversa e a tabela de saldo descartam esse campo. O teste compara a projeção intermediária. Rever no esmeril, preservando os consumidores do leitor oficial. `app/core/ia_catalogo.py:325-329,746-777`; `app/core/tests/test_ia_catalogo.py:402`. |

## 3. Permissão, saúde e texto escrito por colaborador

A porta interna do catálogo julga todas as ações solicitadas antes dos leitores e restringe a busca às pessoas visíveis. Além dos caminhos apontados em B01, permanecem deliberadamente no chat anterior a ficha, a pergunta sobre um dia, os procedimentos e os casos antigos do golden. `app/core/ia_catalogo.py:994-1031`; `mensageria/nucleo/tests/test_catalogo.py:50-75`; `app/docs/CORTES.md:2098`.

| Destino do dado | Comportamento |
|---|---|
| Modelo | A pergunta original pode conter CPF, telefone, CID ou texto médico. Ela entra no prompt conforme o alcance aceito em x_3. `mensageria/nucleo/catalogo.py:165-173`; `mensageria/nucleo/ia.py:79-94`. |
| Diário | Aplica a máscara existente de CPF e conserva o demais texto da pergunta. A resposta registrada contém apenas os assuntos declarados. `mensageria/nucleo/diario.py:38,68-77,129-145`; `mensageria/nucleo/catalogo.py:218-225`. |
| Sessão | Conserva o pedido canônico, escolhas e parâmetros de arquivo. Restam as possibilidades descritas em B03. `app/core/views_ia.py:910-929`. |
| Auditoria | Registra identificadores, filtros reconhecidos, período e saída. Os tipos, nomes de assunto e motivos inválidos recebem tratamento próprio. Restam as omissões de B04. `app/core/ia_catalogo.py:877-955`. |
| Log técnico | O tratamento de falha de transporte do core registra classe da exceção e duração. A presença de dados pessoais em logs efetivos está [nao verificado]. `app/core/views_ia.py:1036-1043`. |

A descrição médica, o CID e o documento dos lançamentos ficam fora da projeção estruturada. `app/core/ia_catalogo.py:180-187`; `app/core/tests/test_ia_catalogo.py:226-243`.

No catálogo, as linhas dos colaboradores são lidas depois da interpretação do pedido. O modelo não recebe essas linhas como instruções. No escape ao chat antigo, títulos e assuntos de chamados podem entrar no contexto enviado ao modelo. A obediência indevida a esse texto em uma execução real está [nao veri

[truncado em 20000 de 31893 caracteres]

## 26/12 12:28 · sessao 008cb96ecefc · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | commit c62c7bcd443daca5d976ff907f1736276336c2ef | proximo: encerrar a obra pelo teto autorizado e devolver os achados ao Ronald, sem LACO | onde: app/chamados/services/resolver_he.py:122

## 1. Releitura dos 13 bloqueios

| Bloqueio | Veredito | Prova da cura e alcance |
|---|---|---|
| B1 — Exceção | **Curado em parte** | O POST agora confere GLPI, pessoa, área, papel, módulo e vigência. Os testes passam pela abertura da casa e pelo POST da Resolver. Resta a insuficiência do predicado da oferta. `app/chamados/views_resolver.py:263`, `app/chamados/tests/test_resolver_atos.py:32`. |
| B2 — Gravação parcial | **Curado** | A transação externa desfaz a correção, a nota e a trilha de negócio quando a resposta é erro. O teste comprova que a correção chegou a ser escrita antes da recusa. `app/chamados/views_resolver.py:293`, `app/chamados/tests/test_resolver_atos.py:91`. |
| B3 — Efeitos externos | **Curado em parte, saldo na fila** | Aviso da exceção e da recusa da pergunta aguardam commit. A foto recebe limpeza no rollback. Resta o efeito externo do cartório, conforme o recorte do aval. `app/chamados/services/acoes_chamado.py:84`, `app/chamados/services/validacao.py:1117`, `app/chamados/tests/test_resolver_atos.py:51`, `app/chamados/tests/test_resolver_atos.py:302`. |
| B4 — Fotografia vencida | **Curado** | Releitura sob a trava da casa, com recusa de estados terminais. Há quatro testes concorrentes pelo POST, inclusive com outro admin encerrando o chamado. `app/chamados/services/acoes_chamado.py:26`, `app/chamados/tests/test_resolver_atos.py:157`. |
| B5 — Ciência de HE | **Curado em parte** | O lote respeita período, decisão vigente e entradas inválidas. A ciência avulsa ainda pode sobrescrever autorização concorrente. `app/chamados/services/resolver_he.py:103`, `app/chamados/tests/test_resolver_atos.py:233`. |
| B6 — Mistura de casos | **Curado** | Resposta pelo chamado que a lista, proposta pelo chamado que resolve, conversa e ocorrências de GPS, HE decidida pelo recorte. Testes pela rota da gaveta. `app/chamados/services/resolver.py:225`, `app/chamados/services/resolver_caso.py:213`, `app/chamados/tests/test_resolver_gaveta.py:22`. |
| B7 — GPS ausente | **Encerrado pelo aval x_8** | Permanece registro sem verbo e fora da lista. A apresentação conservada oferece somente as duas autorizações. `app/chamados/catalogo/natureza.py:21`, `app/chamados/services/resolver_caso.py:105`. |
| B8 — Calendário da troca | **Curado** | A troca herda a identificação da gaveta e carrega o calendário no espelho. O percurso real decide pelo calendário e confirma a troca. `app/templates/ponto/partials/_troca_de_plantao.html:46`, `app/core/tests/test_smoke_resolver_portas.py:423`. |
| B9 — Lista e contagens | **Curado em parte** | Abertura antiga e POST individual concluído depois de fechar a gaveta reconciliam a pessoa original. A decisão coletiva continua deixando números vencidos. `app/templates/chamados/partials/_js_resolver.html:59`, `app/core/tests/test_smoke_resolver_portas.py:331`, `app/core/tests/test_smoke_resolver_portas.py:409`. |
| B10 — Paginação | **Curado em parte** | O marcador resolve as remoções da página anterior e impede repetir pessoas visitadas. Ainda exclui pessoas nunca visitadas que entram antes do marcador. `app/chamados/views_resolver.py:154`, `app/chamados/tests/test_resolver_gaveta.py:143`. |
| B11 — Apresentação | **Curado na fonte** | Resumo, espelho ao lado, feedback de gravação e espera das pílulas presentes. `app/templates/chamados/partials/_resolver_pessoa.html:9`, `app/templates/chamados/partials/_resolver_pessoa.html:152`, `app/templates/chamados/partials/_js_resolver.html:230`, `app/templates/chamados/partials/_js_resolver.html:342`. |
| B12 — Navegador real | **Curado na implementação dos testes** | Chromium conectado às portas Django, com conferência das escritas no banco de teste. `app/core/tests/navegador_com_portas.py:111`, `app/core/tests/test_smoke_resolver_portas.py:148`. |
| B13 — Resíduos | **Curado em parte** | Saíram `url`, `casos_contados`, o campo `caixa` e a docstring antiga. A volta deixou outro campo consumido exclusivamente por teste. `app/chamados/services/resolver.py:43`, `app/chamados/views_resolver.py:249`, `app/chamados/services/resolver_caso.py:171`. |

A execução dos testes e mutantes foi informada nos anexos. Sua confirmação independente é [nao verificado]. [nao verificado]

## 2. Bloqueios que permanecem

### B1 — O predicado de exceção ainda aceita chamados que não são pedidos de batida

**Classe:** bloqueio por possibilidade de gravação incorreta e oferta incompatível com a porta.

**Prova:** `eh_pedido_de_excecao()` verifica exclusivamente `modulo_origem`. A abertura normal de chamados aceita qualquer módulo pertencente ao catálogo, inclusive `batida_fora_horario`. `app/chamados/services/acoes_chamado.py:22`, `app/chamados/views.py:173`, `app/chamados/catalogo/modulos.py:184`.

Há dois caminhos concretos.

- Com GLPI disponível, a gaveta pode oferecer Aprovar para um chamado que seu próprio POST recusará. A oferta verifica o módulo, enquanto a porta exige também ausência de vínculo GLPI. `app/chamados/services/resolver_caso.py:259`, `app/chamados/views_resolver.py:268`.
- Com GLPI indisponível, a abertura conserva o chamado local sem esse vínculo. Seu contexto contém dados genéricos da abertura. A aprovação aceita o módulo e, na falta de tipo e horário, emprega entrada e hora corrente. `app/chamados/services/abertura.py:47`, `app/chamados/services/abertura.py:117`, `app/chamados/services/acoes_chamado.py:43`.

O teste novo comprova a recusa com GLPI preenchido. Ele deixa descoberta a segunda modalidade. `app/chamados/tests/test_resolver_atos.py:32`.

**Destino:** Ronald, pelo teto. A cura precisa compartilhar o predicado completo da oferta e da porta, distinguindo o chamado produzido pela tentativa efetiva de batida. `app/ponto/services/triagem_batida.py:353`, `app/ponto/services/triagem_batida.py:468`.

### B5 — A ciência avulsa conserva o problema financeiro do lote antigo

**Classe:** bloqueio por substituição indevida de decisão.

**Prova pela porta de produção:**

1. A gaveta oferece Dar ciência neste dia enquanto o dia está sem decisão. `app/chamados/services/resolver_he.py:81`.
2. Outro admin autoriza o mesmo dia.
3. O primeiro admin envia o formulário já aberto.
4. O POST de um único dia passa diretamente para `decidir_he`, que admite substituir a autorização por `nao`. `app/chamados/services/resolver_he.py:122`, `app/ponto/portas/he.py:218`.

O próprio teste novo comprova essa última operação. Depois de demonstrar que o lote preserva a autorização, envia ciência avulsa e exige que ela seja substituída. `app/chamados/tests/test_resolver_atos.py:248-253`.

A guarda sob trava curou a modalidade coletiva. O princípio da decisão vigente continua descoberto na modalidade avulsa.

**Destino:** Ronald, com a sequência acima. Preservar a possibilidade legítima de alterar decisões pela Gestão de HE, conforme a porta existente. `app/ponto/portas/he.py:218`.

### B9 — A lista continua exibindo contagens vencidas e pode impedir nova abertura

**Classe:** bloqueio de entrega obrigatória e L1, com regressão no controle de requisições da troca.

**Prova 1. Folga coletiva.** O servidor reconcilia chamados de outras pessoas do mesmo template. A releitura da Resolver transporta exclusivamente a diferença da pessoa aberta. O JS levanta um aviso e mantém as outras contagens. `app/chamados/services/limbo_folgas.py:90`, `app/chamados/views_resolver.py:205`, `app/templates/chamados/partials/_js_resolver.html:245`.

O teste novo exige expressamente duas linhas e dois casos quando apenas uma pessoa e um caso continuam vivos. Somente depois da atualização manual exige o número correto. `app/core/tests/test_smoke_resolver_portas.py:368-415`.

**Prova 2. Troca interrompida.** O controle novo insere a pessoa em `gravando` no `htmx:beforeRequest`. Se a gaveta for fechada, outra pessoa aberta e a requisição antiga terminar em erro de rede, o HTMX dispara o evento de erro no elemento original, já destacado do documento. O listener instalado no documento pode deixar de receber a conclusão. A pessoa continua no conjunto que impede sua abertura. `app/templates/chamados/partials/_js_resolver.html:60`, `app/templates/chamados/partials/_js_resolver.html:364`, `app/templates/chamados/partials/_js_resolver.html:381`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:20`.

**Prova 3. Resposta incerta.** No POST comum, o erro de rede libera os botões e recomenda conferir o caso, conservando o conteúdo anterior. Uma resposta perdida depois do commit pode, portanto, deixar a oferta vencida disponível para novo envio. `app/templates/chamados/partials/_js_resolver.html:190`, `app/templates/chamados/partials/_js_resolver.html:232`.

O item 9 do aval exige que a diferença da decisão chegue às pílulas e às linhas. A lei L1 exige identidade entre contador e universo. `app/docs/LEIS-UI.md:12`.

**Destino:** Ronald. O teste de folga coletiva é a testemunha mais direta do saldo. [nao verificado]

### B10 — O marcador ainda pula pessoa viva

**Classe:** bloqueio de navegação obrigatória.

**Prova:** a próxima página exige simultaneamente que a pessoa nunca tenha sido visitada e que sua posição atual seja posterior à última posição da página anterior. `app/chamados/views_resolver.py:156`.

Uma pessoa ainda não visitada que ganha um chamado de dia anterior ao marcador passa para antes dele. O mesmo ocorre com uma pessoa cujo nome ou caso mais antigo muda sua posição para antes do marcador. Ela permanecerá fora das páginas seguintes, embora continue no universo vivo. A ordenação usa dia, nome e PK. `app/chamados/services/resolver.py:128`.

Os testes cobrem a saída de 30 ou 50 pessoas e a mudança de posição de uma pessoa já visitada. Falta o caso da pessoa nunca visitada que passa para antes do marcador. `app/chamados/tests/test_resolver_gaveta.py:143`, `app/chamados/tests/test_resolver_gaveta.py:161`.

**Destino:** Ronald, pelo item 9 do aval.

### B13 — A volta deixou um campo cujo único consumidor restante é teste [nao verificado]

**Classe:** bloqueio de limpeza explícita pelo PRINCÍPIO 7b e L-111.

**Prova:** a ausência passou a entregar `datas`, que é o campo usado pelo template para mostrar os dias cobertos. O contexto continua transportando também `dias`, a coleção antiga de objetos. Seu consumidor restante encontrado é o teste que compara os PKs da raiz e do filho. `app/chamados/services/resolver_caso.py:171`, `app/templates/chamados/partials/_resolver_pessoa.html:88`, `app/chamados/tests/test_resolver_decide.py:740`.

A regra expressa para órfão deixado pela volta exige sua retirada no mesmo commit. `CLAUDE.md:174`. [nao verificado]

**Destino:** Ronald, junto aos demais achados.

## 3. A travessia das travas

A ordem canônica é Colaborador → Disputa → Chamado → Pergunta, com PK crescente em cada conjunto. `app/chamados/models.py:3247`.

| Caminho | Conferência |
|---|---|
| Resposta livre, GPS, exceção | `reler_chamado_vivo` trava colaborador e universo aberto antes da releitura. `app/chamados/services/acoes_chamado.py:26`. |
| Correção de resposta | Trava primeiro o colaborador, inventaria as perguntas ainda materializáveis e suas irmãs, depois toma a ordem completa. `app/chamados/services/acoes_disputa.py:435`, `app/chamados/services/materializacao.py:2421`. |
| Regularização | Trava colaborador e inventário das perguntas prontas antes de materializar. `app/chamados/services/fio.py:1040`. |
| Ciência coletiva | A trava do colaborador precede a releitura da decisão e a própria porta de HE. `app/chamados/services/resolver_he.py:114`, `app/ponto/portas/he.py:151`. |
| Resposta do colaborador | O escritor compartilhado também começa pelo colaborador. `app/chamados/services/disputa_emissao.py:1656`. |

Não encontrei inversão comprovada entre essas aquisições novas e a resposta concorrente do colaborador. O cartório possui tratamento específico para o ato que já tomou Colaborador antes de Empresa. `app/ponto/services/cartorio.py:2450`.

A cobertura integral de concorrência com batida do app, correção materializada e acesso simultâneo à folha é [nao verificado].

Os chamadores anteriores do fio conservam o padrão `estado_primeiro=False`. A correção segue pelo ramo anterior e a recusa da pergunta mantém aviso síncrono. `app/chamados/views.py:777`, `app/chamados/views.py:1068`, `app/chamados/services/fio.py:1028`, `app/chamados/services/validacao.py:1117`.

## 4. Efeitos que não se desfazem

| Ato oferecido | Efeito encontrado |
|---|---|
| Responder e encerrar | Estado e nota transacionais, aviso após commit. `app/chamados/services/fio.py:1128`. |
| Autorizar GPS | Nota, advertência quando aplicável e mudança de estado dentro da transação. `app/chamados/services/acoes_chamado.py:228`. |
| Recusar GPS | Retratação pela porta da batida, seguida por nota e estado. Alcança o cartório. `app/chamados/services/acoes_chamado.py:306`. |
| Aprovar exceção | Cria ou reutiliza batida, pode anexar foto e agenda aviso robusto após commit. `app/chamados/services/acoes_chamado.py:57`, `app/chamados/services/acoes_chamado.py:101`. |
| Corrigir e validar pergunta | Materialização pela autoridade existente, com possibilidade de escrever batida ou ausência. `app/chamados/services/acoes_disputa.py:475`, `app/chamados/services/validacao.py:878`, `app/chamados/services/materializacao.py:1108`. |
| Recusar pergunta | FCM adiado até o commit na Resolver. `app/chamados/services/validacao.py:1105`. |
| Proposta de escala | Porta de intenção existente, que chama o corretor de escala retroativa. `app/chamados/services/proposta_no_fio.py:150`, `app/escala/services/propositor.py:758`. |
| HE | Escrita pela porta única, relavra agendada após commit. `app/ponto/portas/he.py:228`, `app/ponto/services/fechamento.py:2428`. |

Ausência, cobrança, troca e as três ações do detalhe utilizam URLs das portas próprias. Estão fora do atomic de `views_resolver.decidir`. `app/chamados/services/resolver_caso.py:184`, `app/chamados/services/resolver_caso.py:192`, `app/chamados/services/resolver_caso.py:285`, `app/templates/ponto/partials/_troca_de_plantao.html:24`.

**Cartório:** alcançável pela escrita da batida, inclusive pela retratação. O signal chama `julgar_celula`, que pode chegar ao emissor de cobrança e ao push síncrono. Fica em F3, conforme o limite dado para esta releitura. `app/ponto/signals.py:168`, `app/ponto/services/cartorio.py:2136`, `app/ponto/management/commands/detectar_ausencias.py:790`.

**Regularizar e reabrir disputa:** não são construídos como atos pela gaveta. Continuam aceitos pelo despachante genérico do fio, inclusive com avisos síncronos. A comprovação de chamada por algum botão produtivo da Resolver é [nao verificado]. `app/chamados/services/resolver_caso.py:232`, `app/chamados/services/fio.py:932`, `app/chamados/services/acoes_disputa.py:151`, `app/chamados/services/acoes_disputa.py:319`.

## 5. A foto apagada

O caso ordinário de rollback está coberto. O código compara o nome anterior com o novo nome efetivamente armazenado, registra a limpeza e preserva arquivos anteriores. O storage configurado é `FileSystemStorage`. O teste coloca uma foto preexistente no mesmo diretório, provoca recusa depois do anexo e confere o conteúdo sobrevivente. `app/chamados/services/acoes_chamado.py:83`, `app/config/settings/saas.py:109`, `app/chamados/tests/test_resolver_atos.py:51`.

Há uma ressalva estrutural. O `pop_all()` ocorre depois da saída do atomic. Se algum callback não robusto levantar depois de o banco confirmar o commit, a limpeza poderá ser executada sobre a foto já referenciada pela batida gravada. `app/chamados/views_resolver.py:293-305`.

A casa possui solução explícita para essa distinção no escritor de ausência, com marcador de commit anterior aos demais callbacks. `app/ponto/services/ausencia.py:490-516`.

No caminho da aprovação de exceção, o aviso próprio é robusto, o cartório adiado também e os callbacks de fechamento examinados possuem tratamento de exceção. Uma falha pós-commit efetivamente alcançável que apague a foto ficou [nao verificado]. Por esse motivo, não acrescentei bloqueio autônomo. [nao verificado]

## 6. Páginas, filtro e navegação

- **Remoção das primeiras pessoas:** curada e coberta por POSTs reais de encerramento. `app/chamados/tests/test_resolver_gaveta.py:143`.
- **Pessoa visitada que muda de posição:** excluída pelo conjunto assinado de IDs. `app/chamados/views_resolver.py:156`.
- **Pessoa nova ou nunca visitada que passa para antes do marcador:** permanece o B10. `app/chamados/views_resolver.py:157`.
- **Filtro alterado:** a assinatura transporta a busca e o marcador deixa de valer quando a busca diverge. `app/chamados/views_resolver.py:154`.
- **Anterior:** ainda é link de paginação numérica sobre a lista corrente. Depois da retirada de 30 pessoas da primeira página, voltar pode incluir pessoas da página que se queria deixar. `app/chamados/views_resolver.py:188`, `app/templates/chamados/resolver.html:67`.
- **Número da página:** combina quantidade histórica de IDs visitados com páginas do universo remanescente. Pode divergir da posição numérica na lista viva. `app/chamados/views_resolver.py:166`, `app/chamados/views_resolver.py:187`.
- **Tamanho do endereço:** o marcador acumula IDs visitados e usa compactação. O dado fornecido informa 581 colaboradores, mas omite seus IDs reais e o limite efetivo do servidor HTTP. O tamanho máximo do endereço de produção é [nao verificado]. `app/chamados/views_resolver.py:170`.

## 7. Permissão, saúde e GPS ausente

A trava geral continua exigindo gestor e `ver_saude_sistema`. A autorização de atos continua dependente das portas correspondentes e da área do chamado. `app/chamados/views_resolver.py:38`, `app/chamados/services/resolver_caso.py:287`.

- Respostas e conversa passam a pertencer ao chamado selecionado. O detalhe anterior já disponibiliza as notas completas ao gestor. `app/chamados/services/resolver.py:236`, `app/chamados/services/resolver_caso.py:268`, `app/chamados/views.py:396`.
- O documento de ausência permanece condicionado a `ver_ausencias`. O teste guarda inclusive a supressão do texto de CID. `app/chamados/services/resolver_caso.py:156`, `app/chamados/tests/test_resolver_decide.py:732`.
- Os dias da ausência leem a grade e o intervalo coberto. Há teste para excluir o dia intermediário não abrangido pelo documento. `app/chamados/services/resolver_caso.py:160`, `app/chamados/tests/test_resolver_gaveta.py:102`.
- O calendário agora esconde Cobrar dia e as três opções F1A mediante os mesmos requisitos das portas. `app/colaboradores/views.py:2246`, `app/ponto/views.py:3610`, `app/chamados/views_cobrar.py:349`.

Não encontrei ampliação comprovada de acesso a documento médico. O conteúdo médico efetivo dos chamados de produção é [nao verificado].

### GPS ausente

B7 está encerrado pelo aval x_8. A lista exclui registros sem verbo, e o ramo conservado não desenha Recusar batida para GPS ausente. `app/chamados/catalogo/natureza.py:43`, `app/chamados/services/resolver.py:37`, `app/chamados/services/resolver_caso.py:118`.

Existe, contudo, uma permissividade preexistente na porta de recusa de GPS. Ela aceita um chamado `gps_ausente` produzido pelo emissor real se for enviado manualmente o POST de recusa com a batida correspondente. O detalhe anterior também despacha essa ação sem conferir o módulo. Registrei-a em F4, pelo escopo explícito de x_8. `app/ponto/services/geofence.py:344`, `app/chamados/services/acoes_chamado.py:280`, `app/chamados/views.py:580`.

## 8. Os outros consumidores

| Consumidor | Resultado da conferência |
|---|---|
| Fio e modal | Mantêm os argumentos padrão e a ordem anterior de nota, estado e aviso. `app/chamados/services/fio.py:1126`, `app/chamados/services/fio.py:1151`. |
| Detalhe | Mantém as chamadas antigas de aprovação e decisão. `app/chamados/views.py:465`

[truncado em 20000 de 29744 caracteres]

## 26/12 12:05 · sessao 208b501ec6f3 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar BASE e mutante x_2 | onde: app/ferias/test_a3_situacao_de_ferias.py:423

P3-1. Teste acrescentado com os dois horários, âncora do agendamento e conferência pelas duas portas (app/ferias/test_a3_situacao_de_ferias.py:423-457).

P3-2. RED esperado ao substituir `_instante(fim + datetime.timedelta(days=1))` por `_instante(fim)`, eliminando o aviso das 23:59 (app/ferias/situacao.py:196). Execução BASE e mutante [nao verificado].

P3-3. Somente o arquivo autorizado foi alterado. Nenhuma função captura variável do laço (app/ferias/test_a3_situacao_de_ferias.py:440-457). Ruff [nao verificado].

## 26/12 11:29 · sessao c6ecec6bc454 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e encaminhar ao verificador | onde: app/core/ia_catalogo.py:354

- **P2-1** — Lotes de 50 pessoas por bloco de 366 dias, com liberação das células ao terminar cada lote. `app/core/ia_catalogo.py:368`. RED `test_escala_lotes_de_pessoas_preservam_linhas_frase_e_soltam_celulas`. Na BASE, a carga reúne as três pessoas. Mutante: eliminar o lote de pessoas. `app/core/tests/test_ia_catalogo.py:1267`.
- **P2-2** — Parâmetro opcional `campos`, preservando a carga original por padrão. RED `test_escala_horario_congelado_e_carga_por_bloco`. Na BASE, a consulta inclui a geradora. Mutantes: restaurar o JOIN ou omitir o DNA, provocando consultas adicionais. `app/escala/alimentacao.py:54`, `app/core/tests/test_ia_catalogo.py:1228`.
- **P2-3** — Forma plural de férias e singular delegando à mesma autoridade. Batidas consultadas por lote de janelas de instante. RED `test_situacoes_em_lote_preservam_saldos_avisos_e_ancoras`. A BASE carece da porta plural. Mutantes: consultar batidas por agendamento, incluir retratadas ou canceladas, cruzar pessoas ou perder a tolerância a falhas na véspera. `app/ferias/situacao.py:133`, `app/ferias/test_a3_situacao_de_ferias.py:453`.
- **P2-4** — Catálogo chama a plural. RED `test_ferias_custo_do_saldo_sem_agendamentos` exige quatro consultas adicionais tanto para uma quanto para três pessoas, contra quatro e doze na BASE. Mutante: restaurar a chamada singular no laço. O teste de exclusão de saldo intercepta a nova porta. `app/core/ia_catalogo.py:321`, `app/core/tests/test_ia_catalogo.py:1310`, `app/core/tests/test_ia_catalogo.py:1322`.
- **P2-5** — Testes com 5.000 IDs, incluindo um registro real na última posição. Na BASE faltam as novas interfaces. Mutante: truncar a lista antes do último ID. `app/escala/tests/test_carregadores_contrato.py:114`, `app/ferias/test_a3_situacao_de_ferias.py:558`.

**Caminho sem horário:** carrega até 18.300 células completas por lote, com suas geradoras. A projeção poderia trazer somente `escala_geradora_id`, mas exigiria adaptar mocks fora dos arquivos autorizados. `app/escala/alimentacao.py:371`, `app/escala/models.py:1994`, `app/ponto/tests/test_juiz_unico_eventos.py:168`.

LEI-AKITA: origem=carregadores existentes, testemunha=vinculo_do_dia/marcos_do_dia/situacao_de_ferias, RED=P2-1 a P2-5, quem-mais-le=conselho e API de férias, juizes novos=0, padrao=Single Source of Truth. `app/core/ia_catalogo.py:573`, `app/api/views_mensageria.py:828`, `app/docs/GLOSSARIO.md:11`.

Checagem AST e `git diff --check` concluídas nos seis arquivos autorizados. Execução dos REDs, mutantes, suite e desempenho pós-cura [nao verificado]. [nao verificado]

## 26/12 10:17 · sessao c42458fe4eb2 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar REDs, mutantes, Ruff e suite integrada | onde: app/core/ia_catalogo.py:142

- **J-1:** Preservados `int`, `float` e `Decimal` nas tabelas, incluindo saldos. Booleanos continuam como texto. O PDF usa `str()`, preservando a representação decimal anterior. REDs em `app/core/tests/test_ia_catalogo_arquivo.py:350,383`. Mutante: restaurar `_texto_valor` na projeção das tabelas. `app/core/ia_catalogo.py:142,738,783`; `app/relatorios/views.py:1443,1515`.
- **J-2:** As quatro variáveis de `chave_trecho` foram vinculadas na definição. Mutante: retirar os parâmetros vinculados, reintroduzindo B023. `app/core/ia_catalogo.py:387`; `app/ruff.toml:6`.
- **J-3:** Ajustadas as asserções de saldo numérico e da frase de recusa. Os contratos de pedido canônico, formatos e links já estavam alinhados. `app/core/tests/test_ia_catalogo.py:424,1190,1295`; `app/core/tests/test_ia_catalogo_chat.py:432,568`. Mutantes correspondentes a J-1 e J-4.
- **J-4:** Todas as respostas do catálogo recebem a marca usada para sanear o histórico. RED cobre sucesso, desempate, recusa e CPF sem correspondência. Mutante: restaurar a marca somente nas respostas resolvidas e nos desempates. `app/core/views_ia.py:100,933`; `app/core/tests/test_ia_catalogo_chat.py:347`.
- **J-5:** Diff restrito a cinco arquivos autorizados.
- **J-6:** O teste avança 12 horas, atravessa a meia-noite e demonstra que a continuação conserva novembro mesmo quando a faixa relativa já apontaria dezembro. Mutante: guardar o período relativo. `app/core/tests/test_ia_catalogo_chat.py:278`; `app/config/settings/saas.py:108`.

AST e `git diff --check` conferidos. Ruff indisponível no ambiente. Execução dos testes, REDs, mutantes e certificação [nao verificado]. [nao verificado]

_7124 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
