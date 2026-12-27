# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 19:33** · publicado em **27/12/2026 19:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 19:33 · sessao 384470ea9ff9 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | proximo: construir a F4 sobre a main, com os avisos por pessoa, a reconstrução integral e a leitura da tabela | onde: app/chamados/services/lista_resolver_lavrada.py:217

# CENTRAL-DE-ACAO-LISTA-F4

## Parecer de entrada

A tabela da F2 comporta a F4 sem migration. Já existem as identidades dos casos, os avisos por pessoa, os três estados das ocorrências e a linha de controle da publicação. A baixa pode usar os identificadores dos avisos encontrados na própria fotografia. `app/chamados/models.py:5625–5812`

Há três condições técnicas importantes.

1. As decisões feitas pelo calendário da gaveta atravessam também portas de `ponto/`. É possível aproveitar as transações e os sinais dessas portas com código em `chamados/`, mediante provas específicas dos ramos reais. `app/ponto/views.py:3580–3685`, `app/ponto/portas/celula.py:1726–1737`, `app/chamados/signals.py:279–291`
2. Uma falha simultânea da emissão e de todos os sinais persistentes deixa uma limitação de observabilidade entre processos. O item (6) do x_2 prevê a recuperação desse caso pela comparação. Na F4, a volta integral exerce essa recuperação, e a conta que realizou a decisão recebe a indicação imediata de leitura viva. `app/docs/CORTES.md:2500`, `app/core/observ.py:52–84`
3. A volta integral deve deixar de atualizar as linhas invariantes e agregar os diagnósticos repetitivos antes de entrar na grade. `app/chamados/services/lista_resolver_lavrada.py:156–215`, `app/chamados/services/materializacao.py:597–605`

O aval x_1 emenda os portões ainda registrados em `app/docs/BACKLOG.md:3061–3062`. A F4 tem vez própria, com a F2 em produção, conforme o dado fornecido. O registro do aval de 18:00 na árvore atual está [nao verificado].

Foram conferidas as regras de origem, leitor, escritor único, escopo literal, prova anterior ao código, mão única e papéis do Codex e do opus. `CLAUDE.md:8–63,163–177,203–207,327–334`, `.claude/skills/cura-e-selos/SKILL.md:11–54`, `.claude/skills/fila-e-dossie/SKILL.md:31–36`

A cópia disponível contém os arquivos da árvore, sem o diretório Git. Identidade do HEAD, estado dos diffs em outras cópias e execução de testes estão [nao verificado]. [nao verificado]

---

# PARTE A — CENSO

## 1. A tela de hoje

A entrada é `pagina`, que recebe o relógio, determina o período, lê a disponibilidade da HE, monta a fila, escolhe uma linha por pessoa, pagina e completa a apresentação. `app/chamados/views_resolver.py:242–302`

### Fonte de cada elemento

| Elemento | Função atual | Resposta pela tabela |
|---|---|---|
| Universo dos casos | `montar_casos`, `fila` | `tipo`, `chamado_id`, `colaborador_id`, `verbo`, `lado`, `motivo`, `folha_paga`. `app/chamados/services/resolver.py:128–177` |
| Pilulas Resolver e Cobrar | `_quadros` | Contagem de casos por `lado`, excluindo `folha_paga`. `app/chamados/views_resolver.py:196–238` |
| Pilulas de motivo | `por_motivo`, `_quadros` | Contagem de `motivo` no lado escolhido. Motivo ativo permanece disponível mesmo zerado. `app/chamados/services/resolver.py:199–201`, `app/chamados/views_resolver.py:202–238` |
| Folha já entregue | `fila`, `_quadros` | `folha_paga=True`, por lado, dentro do recorte. `app/chamados/services/resolver.py:168–177`, `app/chamados/views_resolver.py:228–235` |
| Empresa | `no_recorte` | `empresa_id`. `app/chamados/services/resolver.py:95–99` |
| Praça e posto | `locais_selecionados`, `no_recorte` | `praca_id`, `posto_id`. Catálogo visível permite conservar uma seleção legítima sem casos. `app/chamados/services/resolver.py:107–125` |
| Busca | `filtro.aplicar` | `colaborador_id` unido ao cadastro atual para nome e CPF. `app/core/filtro.py:159–205` |
| Período automático | `_leitura_get` | Consulta à janela atual das empresas e filtro de `dia`. `app/chamados/views_resolver.py:65–81` |
| Ver todos | `_leitura_get`, endereço gerado por `pagina` | Retira os limites de `dia`, incluindo casos sem dia. `app/chamados/views_resolver.py:65–81,278–280` |
| Ordem dos casos | `_antiguidade` | `dia` ou `abertura`; no empate, chamado antes da HE e PK do chamado. `app/chamados/services/resolver.py:180–184` |
| Ordem das pessoas | `ordem_pessoa`, `por_pessoa` | Dia ou abertura do caso principal, nome atual, PK da pessoa. `app/chamados/services/resolver.py:185–197` |
| Outros casos | `por_pessoa` | Quantidade de casos do quadro e motivo escolhidos, além do principal. `app/chamados/services/resolver.py:189–197` |
| Total de pessoas | `pagina` | Pessoas distintas após os filtros e a seleção de lado e motivo. `app/chamados/views_resolver.py:253,291` |
| Próxima e Anterior | `_marco`, `_vistas`, `pagina` | Conjunto assinado das pessoas vistas, lotes de 50, recuo pela ordem corrente. `app/chamados/views_resolver.py:86–107,253–267` |
| Contados enviados à gaveta | `_contados`, `_diferenca` | Identidades dos casos vivos do recorte da pessoa, incluindo os dois lados. `app/chamados/views_resolver.py:124–137,281–287` |

Campos da fotografia confirmados em `app/chamados/models.py:5625–5653`. A chave material do chamado e a da HE têm restrições próprias de unicidade. `app/chamados/models.py:5656–5660`

### Colunas de apresentação

| Coluna | Autoridade |
|---|---|
| Colaborador | Cadastro atual pela referência `colaborador_id`. `app/chamados/services/resolver.py:185–186` |
| Posto e praça | Referências conservadas na fotografia, com nomes lidos do cadastro. `app/chamados/services/lista_resolver_lavrada.py:99–105` |
| Supervisor | `donos_dos_postos`, resolvido em lote para a página. `app/chamados/services/resolver.py:246–251` |
| Motivo | Campo `motivo`. `app/chamados/models.py:5636` |
| O que falta | `frase_calculada` ou referência do ramo residual de `frase_origem` e `frase_ausencia_id`. `app/chamados/services/resolver_caso.py:152–182,395–461` |
| Resposta | `resposta_pergunta_id` e `resposta_em`; texto pela leitura composta da pergunta. `app/chamados/services/resolver.py:209–243` |
| Dia | `dia`; Pedido conserva sua abertura como dia mostrado. `app/chamados/services/resolver.py:85–92` |
| Esperando há | Calculado no GET com o relógio local. HE usa o dia; chamado usa abertura; caso Resolver não-Pedido com resposta usa `resposta_em`. `app/chamados/services/resolver.py:246–258` |
| Folha | `competencia_mes`, `competencia_ano`, apresentados no formato MM/AAAA. `app/chamados/services/resolver.py:259–263` |
| Chegou e viu | `pergunta_exibida_id`, consultando o estado do aparelho na origem. Só aparece em Cobrar. `app/chamados/services/pergunta_no_aparelho.py:59–87`, `app/templates/chamados/resolver.html:75–107` |

**Decisão técnica D-1.** Criar o leitor da fotografia em `chamados/services/`, adaptando seus campos à representação que a Resolver já utiliza. Reaproveitar seleção de locais, filtros, agrupamento, ordem, pilulas e paginação existentes. Com 7.739 linhas e leitura integral medida em 0,10 s no x_1, a primeira implementação dispensa uma segunda formulação SQL dos mesmos predicados. `app/chamados/services/resolver.py:95–125,168–201`

A apresentação preparada aplica-se somente à lista. A gaveta continua conferindo os fatos vivos pela porta `pessoa`. `app/chamados/views_resolver.py:304–370`

### Chave visual da HE

A fotografia admite duas HE legítimas da mesma pessoa e dia, em empresas ou competências distintas. A chave visual atual `he<dia>` colapsa essas identidades no dicionário de contados. Isso é o saldo da F2 mencionado no x_7. `app/chamados/services/resolver.py:64–82,284`, `app/chamados/tests/test_reconstruir_lista_resolver.py:491–510`

**D-2.** Usar a chave composta da F2 nas contagens e na diferença da lista. Conservar a navegação visual do calendário e a interpretação dos endereços antigos pelo leitor existente. Provar que duas linhas HE materiais não se fundem na contagem. `app/chamados/services/lista_resolver_lavrada.py:126–130`, `app/chamados/services/resolver_he.py:44–75`

---

## 2. Quem mais lê

| Leitor | Função que continua viva |
|---|---|
| Gaveta Resolver | `da_pessoa`, calendário, apresentação dos atos e `_diferenca`. `app/chamados/services/resolver.py:266–296`, `app/chamados/views_resolver.py:128–137,304–370` |
| Central | Universo e partição de verbos, inclusive categorias além da Resolver. `app/chamados/services/painel.py:135–153,198–235` |
| Badge navbar | Placar lavrado próprio e leitura viva nos casos previstos pelo leitor. `app/core/context_processors.py:59–118` |
| Placar JSON | Contagens da Central. `app/chamados/views.py:936–973` |
| Cobrar | Partição viva e envio pelas portas atuais. `app/chamados/views_cobrar.py:77–85` |
| Copiloto | Universo de chamados vivos e partição de verbos. `app/api/views_mensageria.py:403–408,465–466,1153–1168` |
| Ficha da pessoa | Chamados e seus estados atuais. `app/colaboradores/services/ficha.py:108,155` |
| Relatórios de HE | Retrato e decisões vigentes. `app/relatorios/views.py:33–52` |
| Folha | Decisão HE e autoridades da competência. `app/folha/porta_export.py:711–720`, `app/folha/export.py:1116–1137` |
| Escritor F2 | `fonte_lista_resolver` e partição global. `app/chamados/services/lista_resolver_lavrada.py:82–95` |
| Testes de autoridade | Partição, dia, resposta, competência e apresentação. `app/chamados/tests/test_resolver_lista_autoridades.py:132–235,534–711` |

`creditos_perguntas` depende do universo de chamados vivos para atribuir o crédito ao destino ou ao pai. Alterar sua entrada global indiscriminadamente pode modificar a resposta dos vários consumidores. `app/chamados/services/raiox.py:72–87`

**D-3.** A escolha da fonte preparada fica na entrada da lista Resolver. O leitor `resolver.fila` continua disponível para leitura viva e comparação. A fonte do escritor mantém a semântica global, expressamente cobrada pelo teste de crédito. `app/chamados/tests/test_lista_resolver_lavrada.py:274–292`

---

## 3. HE medida ou não

A entrada atual `_pendencia_de_he` aplica a permissão de ver folha ou autorizar HE. `app/chamados/views.py:846–858`

O leitor existente `pendentes_na_central` percorre as empresas e suas competências elegíveis, lê os retratos e cruza os dias com as decisões vigentes. `app/ponto/services/gestao_he.py:459–527`

Por empresa, há a competência corrente e, quando elegível, a anterior. Cada recorte consulta seu retrato por `ler`; quando há pessoas no retrato, consulta também os estados das decisões. `app/ponto/services/he_pendente_lavrado.py:313–346`, `app/ponto/services/gestao_he.py:475–493`

O x_1 informa 0,64 s para o resumo completo das empresas. O custo individual por empresa e competência está [nao verificado].

O tratamento da tela distingue:

- HE ausente, com indicação **não medida**.
- Parte medida, com o número identificado como **parcial**.
- Período sem recorte.
- HE indisponível para a conta sem permissão.
- HE medida, incluindo o zero efetivamente medido.

`app/chamados/views_resolver.py:140–238`

**D-4.** Conservar `_pendencia_de_he` e `_medicao_he` na abertura da lista preparada. Retirar as linhas HE da conta sem permissão antes de calcular qualquer contador ou página. `app/chamados/views.py:846–858`, `app/chamados/views_resolver.py:140–173`

Para o retrato que aparece depois da fotografia:

1. Consultar `ler` e o seu carimbo por recorte.
2. Se o recorte estiver ausente, aplicar a indicação atual de indisponibilidade.
3. Se o retrato tiver surgido ou sido relavrado depois da reconstrução integral, substituir as linhas HE desse recorte pela leitura da autoridade existente.
4. Aplicar o recorte de empresa, competência, dia e limite antes dos contadores.
5. Se a substituição coerente falhar, usar a leitura viva para o pedido inteiro.

`app/ponto/services/he_pendente_lavrado.py:238–258,287–346`, `app/chamados/services/resolver.py:64–82`, `app/chamados/views_resolver.py:140–173`

O carimbo serve aqui para reconhecer uma fotografia de HE mais recente. A baixa dos avisos tem critério próprio por identidade, estabelecido no item A6.

---

## 4. A decisão

### Portas dos atos

| Ato oferecido na Resolver | Porta atual | Lugar do aviso |
|---|---|---|
| Validar, corrigir hora, recusar resposta | `decidir` → `processar_post_fio` → `acoes_disputa` | Dentro do atomic da decisão ou da escrita composta efetiva. `app/chamados/views_resolver.py:393–423`, `app/chamados/services/fio.py:927–1090`, `app/chamados/services/acoes_disputa.py:19–113,368` |
| GPS aceitar, advertir, recusar | `processar_post_fio` → `acoes_chamado` | Atomic da decisão Resolver, após a alteração efetiva. `app/chamados/services/fio.py:901–924`, `app/chamados/services/acoes_chamado.py:221–341` |
| Responder, encerrar ou reabrir permitido | Porta do fio | Avisar se alterar existência ou classificação do caso. `app/chamados/services/fio.py:1114–1169`, `app/chamados/models.py:315–350` |
| Aprovar exceção de batida | `_aprovar_excecao` | Atomic já existente, com a guarda do contexto visto. `app/chamados/views_resolver.py:373–423` |
| HE autorizar e dar ciência | `resolver_he.decidir` → `ponto.portas.he.decidir_he` | Após sucesso da porta e antes de sair do atomic de `chamados/`. `app/chamados/services/resolver_he.py:140–165` |
| HE coletiva | `resolver_he.decidir` → `recusar_em_lote` | Em cada atomic de dia bem-sucedido. A parcialidade do lote já é parte do contrato. `app/chamados/services/resolver_he.py:91–135` |
| Recusar proposta de escala | Porta do fio e propositor | Ato 33 admissível por pessoa. A oferta da gaveta muda mesmo quando os campos da lista permanecem iguais. `app/chamados/services/fio.py:879–892`, `app/escala/services/propositor.py:693–741` |
| Aplicar proposta | Porta do fio e vínculo | Identidades realmente alteradas, na transação do fato. `app/chamados/services/fio.py:879–892`, `app/colaboradores/services/vinculo.py:478` |
| Aprovar ou rejeitar ausência | URLs diretas de `ponto/` | Escrita efetiva da ausência, alcançada pelo sinal síncrono circunscrito ao ato Resolver. `app/chamados/services/resolver_caso.py:252–256`, `app/ponto/views.py:2777–2846,2885–2928` |
| Aceitar folga coletiva | `detalhe_local` → `aceitar_sugestao` | Alteração do template e transições de chamados, nas respectivas transações. `app/chamados/views.py:458–464`, `app/chamados/services/limbo_folgas.py:66–104` |
| Corroborar régua e realocar | `detalhe_local` | Trecho transacional em `chamados/` que chama a autoridade existente e emite para os atingidos. `app/chamados/views.py:465–486`, `app/colaboradores/services/vinculo.py:1156–1188` |
| Resolver dia, inclusive coletivo | `veredito_celula_view` | Escritores efetivos de batida, ausência, célula e perguntas, por transação de dia. `app/ponto/views.py:3580–3685`, `app/ponto/services/veredito_celula.py:494–681` |
| Resolver horário pelo calendário | `resolver_horario` | Portas de validação, justificativa e materialização efetivamente percorridas. `app/ponto/services/veredito_celula.py:261–376` |
| Flip, retratar e desfazer retratação | Views de batida | Escrita de administração em `anotar`, que usa atomic e salva somente alteração efetiva. `app/ponto/views.py:3493–3533`, `app/ponto/registro_batida.py:337–430` |
| Confirmar e desfazer troca | Portas de troca e permuta | Trilha obrigatória da permuta, com as duas pessoas no mesmo atomic. `app/ponto/views_troca_de_plantao.py:92–132`, `app/ponto/portas/celula.py:1380–1399,1459–1476` |
| Cobrar dia | Porta de cobrança do dia | Emissão efetiva de pergunta/chamado. `app/chamados/views_cobrar.py:340–365`, `app/chamados/services/cobrar_dia.py:16–70` |
| Cobrar chamado ou nota pura | Porta de cobrança e nota | Aviso quando houver mudança de fato, classificação ou referência; nota pura conserva a fotografia. `app/chamados/views_cobrar.py:24–64`, `app/chamados/services/nota.py:75–123` |

A gaveta oferece reautorizar HE anteriormente recusada. Uma revogação de HE independente pela própria Resolver está [nao verificado]. A porta externa de revogação consta de `app/ponto/portas/he.py:461–540`.

### Decisões feitas em rotas externas

O calendário, a troca e algumas ausências aparecem dentro da gaveta, mas seus POSTs usam rotas próprias. Os envios são centralizados pelo JavaScript da Resolver. `app/templates/chamados/partials/_resolver_pessoa.html:152–160`, `app/templates/chamados/partials/_js_resolver.html:608–648,756–806`

**D-5.** Aproveitar o contexto de requisição já instalado pela middleware, identificando tecnicamente os POSTs originados na Resolver. O marcador serve exclusivamente para selecionar a emissão de avisos. As permissões e guardas continuam nas portas reais. `app/core/middleware.py:57–83`, `app/core/observ.py:17–18`

O produtor em `chamados/` pode receber o alcance nos sinais síncronos dos escritores efetivos:

- Batida alterada por administrador, ausência e justificativa.
- `EventoCelula` criado dentro do atomic do julgamento.
- Chamado e pergunta nas respectivas portas, inclusive as escritas compostas.
- Trilha obrigatória da permuta, que contém os dois envolvidos.
- Alteração do template, expandindo os vínculos atingidos para avisos de pessoa.

`app/ponto/registro_batida.py:354–395`, `app/ponto/services/ausencia.py:1325–1331`, `app/ponto/services/justificativa.py:166,446,552,791`, `app/ponto/portas/celula.py:1726–1737,1380–1399`, `app/chamados/models.py:5303–5364`, `app/escala/services/cadastro_tipo.py:388–449`

Receivers precisam sair imediatamente quando não houver ato administrativo da Resolver. O registro de batida de chão permanece com zero gravação de aviso adicional. A ordem dos receivers existentes permanece sob o selo de origem. `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:78–109`

Há uma razão para evitar envolver genericamente toda view de `ponto/` num atomic exterior. O veredito coletivo confirma dias individualmente e reconcilia posteriormente. A troca entrega a propriedade dos anexos ao callback de commit de sua transação. Alterar a fronteira de commit pode modificar essas duas respostas. `app/ponto/views.py:3627–3685`, `app/ponto/services/troca_de_plantao.py:123–156`

A cobertura pelos sinais deve ser demonstrada pelos REDs das portas reais. Eventual ramo em que o fato seja gravado sem nenhuma dessas entradas precisa ser tratado no escritor já existente de `chamados/`, se houver. A completude experimental dessa cobertura está [nao verificado].

### Falha do aviso

O aviso entra em savepoint próprio. A falha desfaz apenas esse trecho. O produtor registra a causa e tenta gravar um sinal persistente, conforme detalhado no A14. O fato decidido permanece confirmado. `app/core/observ.py:129–145`, `app/chamados/models.py:5758–5802`

### Atos de fora da Resolver

A matriz x_6 continua sendo o censo da F3. Nesta F4, resposta do colaborador, batida de chão, alterações externas de cadastro, retrato, entrega da folha, ausência, alterações de competência, relatórios, decisões da Central e do copiloto entram pela reconstrução periódica. São fontes já existentes da montagem integral. `app/chamados/services/lista_resolver_lavrada.py:82–95`, `app/chamados/services/resolver.py:128–165`

A cobertura completa dos 41 atos pela F3 permanece [nao verificado].

---

## 5. Aviso pendente

O aviso é da pessoa inteira. Recusar uma pergunta pode trocar o lado do caso, eliminar esse caso, ou deixar outro caso da mesma pessoa como principal. Créditos também podem alcançar pai e destino. `app/chamados/services/raiox.py:72–87`, `app/chamados/services/lista_resolver_lavrada.py:51–79`

**D-6.** Na abertura da lista:

1. Ler os avisos pendentes visíveis na fotografia do pedido.
2. Reunir pessoas distintas e fechar os vínculos necessários.
3. Excluir as linhas antigas desses alcances.
4. Reler os casos atuais dessas pessoas em lote, incluindo os entregues.
5. Unir os demais casos da fotografia aos casos relidos.
6. Só então calcular filtros, pilulas, principais, Outros casos e páginas.

`app/chamados/services/lista_resolver_lavrada.py:51–95`, `app/chamados/services/resolver.py:128–201`

Essa sobreposição é uma leitura. A gravação da fotografia continua no escritor único, chamado pelo processo dedicado da reconstrução a cada dez minutos. `app/core/portas.py:249–2

[truncado em 20000 de 88774 caracteres]

## 27/12 19:31 · sessao a49e31f9802d · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e pista | onde: app/templates/core/partials/_supervisores_script.html:767

**Decisões**

- D-1. A releitura usa `value` ou, quando vazio, `defaultValue`. O Histórico conserva sua regra. `_supervisores_script.html:763-767`.
- D-2. Os modos `outro_dia` e `dia_vazio` cobrem as duas cascas, com conferência integral dos pedidos, contagem e dia apresentado. `test_smoke_supervisao_campo.py:1103-1168,577`.
- D-3. Os seis modos anteriores conservam suas cobranças. `test_smoke_supervisao_campo.py:1150-1168`.

**RED previsto — execução [nao verificado]**

- R-1. Na BASE, `outro_dia` pede DIA na releitura, contrariando a fila que exige ontem duas vezes. `_supervisores_script.html:767`, `test_smoke_supervisao_campo.py:1145-1156`.
- R-2. `dia_vazio` passa pela regra da BASE e deve cair no mutante que remove `defaultValue`, pois enviaria `?dia=`. `test_smoke_supervisao_campo.py:1103-1105,1157-1159`.

**Mutantes a plantar em `_supervisores_script.html:767`**

Antes, código entregue:

```javascript
    } else if (dia) atualizarAtividade(dia, urlDia(dia, dia.querySelector('input[type="date"]').value || dia.querySelector('input[type="date"]').defaultValue), false);
```

Depois, mutante R-1, pego por `outro_dia`:

```javascript
    } else if (dia) atualizarAtividade(dia, urlDia(dia, dia.querySelector('input[type="date"]').defaultValue), false);
```

Depois, mutante R-2, pego por `dia_vazio`:

```javascript
    } else if (dia) atualizarAtividade(dia, urlDia(dia, dia.querySelector('input[type="date"]').value), false);
```

**Linhas que entram**, medidas por `git diff --numstat`:

- Produto — **1/1**, `app/templates/core/partials/_supervisores_script.html:767`.
- Teste — **21/21**, `app/core/tests/test_smoke_supervisao_campo.py:1075-1167`.

`git diff --check` limpo. Suíte, navegador, RED executado, certificação dos mutantes e produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=_supervisores_script.html:767, testemunha=_painel_campo_dia.html:8-13, RED=test_smoke_supervisao_campo.py:1056, quem-mais-le=_supervisores_script.html:722-770, juizes novos=0, padrao=Single Source of Truth.

## 27/12 19:30 · sessao 50c737b62633 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 4 | observacoes 12 | proximo: devolver as quatro divergencias ao chat e seguir os itens verdes | onde: CLAUDE.md:255
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) vermelho | QUEM E COMO vermelho | VEZ verde | Proibido verde | Pronto vermelho. [nao verificado]

### DIVERGENCIA

1. **(3) Minha equipe no celular.** O aval atribui `gestao_campo` ao login pessoal. O GESTAO-DE-CAMPO-POSTOS-DO-SUPERVISOR determina que a habilitação do ícone fica para a fatia em que o celular ler posto real. Hoje a página ainda lê dados de exemplo. Correção mínima: condicionar a habilitação àquela fatia. `app/docs/CORTES.md:1668`, `app/core/views_gestao_campo.py:13-16`.

2. **(8) Virada sem teto.** O aval não fixa quantas voltas ela admite. A ENTRADA-DE-OBRA (5) determina: “sem teto escrito, nao abre”. Correção mínima: acrescentar o teto da virada. `CLAUDE.md:277-281`.

3. **QUEM E COMO — ENTRADA-DE-OBRA (2).** O aval declara “0 colabs, 0 min, comp nenhuma”. A regra exige impacto medido e determina a saída alternativa abaixo de dez colaboradores. Falta a dispensa expressa para este pedido de produto, como houve na abertura da Gestão de campo. Correção mínima: dispensar expressamente o item (2) para estas novas fatias. `CLAUDE.md:263-269`, `app/docs/CORTES.md:1395`.

4. **Pronto.** O caso JSP06 está escrito na abertura, mas não consta como prova obrigatória da entrega. A LEI-AKITA exige o CASO-DE-ORIGEM no PRONTO, como portão até o pouso. Correção mínima: incluir sua comprovação na virada. `CLAUDE.md:46-49`. [nao verificado]

### OBSERVACAO

1. **(1) Chave.** Restrição autorizada pelo próprio corte. O censo deve alcançar também os escritores de credenciais e as permissões nativas do Django Admin. `app/core/credenciais.py:185-207`, `app/core/views_usuarios.py:324-354`, `CLAUDE.md:26-28`.

2. **(2) TRAVA JUIZ-NOVO.** Setores, módulos e empréstimos podem ser dados de entrada de `tem_acao`, autoridade existente. Um segundo predicado independente de autorização na view, template, API ou serviço ultrapassaria a trava. Vale também para os novos direitos derivados de `gerir_usuarios`. `app/docs/JUIZES.md:56-57`, `CLAUDE.md:74-76`, `app/docs/LEIS-UI.md:23-25`.

3. A declaração da autoridade existente deve observar o rito de JUIZ ANTES DO SITIO, inclusive quando a função consta do mapa, mas falta no registro de juízes. Os juízes de alcance e de departamento continuam com suas perguntas próprias. `.claude/skills/paradas-e-avais/SKILL.md:40-44,62-63`, `app/colaboradores/mixins.py:193-258`, `app/chamados/utils.py:52-72`.

4. **(2), (5) e (6) LigacaoConta.** A pessoa de fora foi expressamente autorizada. Preservar as duas unicidades, o início no clique, o encerramento sem apagar e a atribuição dos atos pela pessoa ligada naquele instante. `app/docs/CORTES.md:1802-1803`, `app/colaboradores/models.py:670-690`, `app/core/atos_de_gestao.py:565-570`.

5. Trocar pessoa ou deixar vaga continua sujeito à recusa de tirar a conta de quem ainda tem postos. A pessoa de fora nunca ganha posto. Preservar a troca atômica e o escritor existente. `app/docs/CORTES.md:2235`, `app/colaboradores/services/estrutura.py:340-366,435-451`.

6. **(3) e (4) Catálogo.** Os 33 direitos cadastrados pelas migrations estão todos contemplados. Nenhum direito existente ficou ausente. `ver_escala` singular é a pergunta sem direito cadastrado. `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8-16`, `0035_catalogo_acoes_rbac_2.py:6-12`, `0036_acao_ver_relatorios.py:9`, `0037_acoes_folha_ferias_comunicados.py:6-10`, `0038_acoes_classe2_residuais.py:6-14`, `0055_acao_autorizar_he.py:21`, `0058_acao_gestao_campo.py:9`, `app/escala/views.py:24`.

7. Portas sem módulo explícito: carga semanal, citada no item (2) e ausente do (3), o hub Configurações e a listagem de usuários colaboradores. O contrato pode resolver pelo item (4). Auditoria já pede `ver_saude_sistema`. `app/core/views_config.py:37-39,475-485`, `app/core/services/carga_semanal.py:27`, `app/colaboradores/views.py:1713-1721`, `app/core/views.py:692-695`.

8. Revisão de batida exige Fazer Ponto **e** Fazer Escala. `tem_acao(user, *acoes)` hoje responde por qualquer uma das ações, portanto o contrato deve preservar a conjunção exigida pelo aval. `app/colaboradores/mixins.py:315-325`.

9. **Cortes das telas.** Registrar a mudança expressa do `gerir_usuarios` da Gestão de campo como emenda aos cortes anteriores. Conferir também a Resolver na virada, pois ela lê `ver_saude_sistema` e sua abertura a outros setores ficou reservada ao Ronald. `app/docs/CORTES.md:1801,2235,2087,2236`, `app/chamados/views_resolver.py:42`.

10. **(6) Tela.** O desenho textual cabe nas leis de UI, incluindo um juiz para tela e ação, botões condicionais, filtro cumulativo, feedback e gaveta da casa. Se tocar base ou JS compartilhado, permanece o smoke das duas cascas. `app/docs/LEIS-UI.md:23-93`, `.claude/skills/front-ui/SKILL.md:15-17`.

11. **(7), (8) e VEZ.** Campo conserva as 42 recusas, leitura exclusiva de escala, escolha individual e teto de duas voltas. Bases e demais leitores ficam registrados. `competencia_entregue` existe e responde por empresa, mês e ano, exigindo TXT vigente não invalidado. A virada exige as três respostas verdadeiras e o sim. A ordem proposta respeita as precedências da F4 e da janela do registro. `app/docs/CORTES.md:2397-2399,2434-2436,2851`, `app/folha/export.py:670-708`.

12. **ENTRADA-DE-OBRA e MENOS-E-MAIS.** (1) e (3) têm objeto de produto autorizado, com a insuficiência da matriz descrita no aval. (4) fica atendido pela dependência da fatia 1 e pelo reaproveitamento dos juízes. (5) tem tetos de 1/2/2 voltas para chave/miolo/tela, além das duas do Campo. A chave pode dispensar a espera pelo contrato do miolo, mantendo seu próprio dossiê. O rito anunciado é compatível com a mão única. `CLAUDE.md:179-184,260-281`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`, `.claude/skills/cura-e-selos/SKILL.md:38-54`.

### NAO VERIFICADO

- Contagens da sonda uac.py, composição das 27 contas, 69 leitores e permissões efetivas de produção [nao verificado].
- Entrega efetiva da competência 12/2026 nas três empresas [nao verificado].
- Desenho externo, estado posterior aos registros da cópia e eventuais cortes de 27/12 ausentes dela [nao verificado].

## 27/12 19:28 · sessao 86495c2e054e · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suíte; opus verificar | onde: app/colaboradores/mixins.py:332

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D-1 | Recusa centralizada em `tem_acao`. `app/colaboradores/mixins.py:332` | R1, R2 |
| D-2 | Caminho de escrita recortada removido e escritores restaurados conforme x_5. `app/escala/escopo.py:18` | R1, R4 |
| D-3 | Recorte de leitura preservado. `app/escala/escopo.py:8` | R3 |
| D-4 | Recusas do termômetro preservadas. `app/escala/views.py:788,830` | `test_vizinhas_regua_e_proposta:360` |
| D-5 | Juiz do defeito recebe as folgas carregadas. `app/escala/models.py:1508`, `app/escala/views_plano_folgas.py:125` | R5 |
| D-6 | Preservação das operações dos quatro perfis amplos coberta por testes. `app/escala/tests/test_escopo_do_supervisor.py:289,378` | R4 |

## REDs e mutantes

Todos os testes estão em `app/escala/tests/test_escopo_do_supervisor.py`.

| RED | Motivo esperado da falha na BASE |
|---|---|
| R1 — linha 200 | A permissão individual permite entrar nas portas de edição, inclusive copiar uma escala visível. |
| R2 — linha 273 | `tem_acao` concede `editar_escalas` ao supervisor recortado. |
| R3 — linha 123 | O Plano apresenta `pode_editar=True`. |
| R4 — linha 289 | Teste de preservação. Deve passar também na BASE e reprovar o mutante que restringe os perfis amplos. | [nao verificado]
| R5 — linhas 401,479 | A consulta por vínculo 6x1 aumenta a contagem. O juiz também carece do parâmetro `folgas`. |

Execução e confirmação dos motivos dos REDs [nao verificado].

### M1 — Retirar a trava

`app/colaboradores/mixins.py:332`

Antes:

```python
    permitidas = alvo & user.get_all_permissions()
    if 'colaboradores.rbac_editar_escalas' in permitidas and recortado_por_posto(user):
        permitidas.remove('colaboradores.rbac_editar_escalas')
    return bool(permitidas)
```

Depois:

```python
    permitidas = alvo & user.get_all_permissions()
    return bool(permitidas)
```

Pega em R1, R2 e R3.

### M2 — Recusar também a outra ação

`app/colaboradores/mixins.py:334`

Antes:

```python
        permitidas.remove('colaboradores.rbac_editar_escalas')
```

Depois:

```python
        return False
```

Pega em R2, na ação composta.

### M3 — Recusar os perfis amplos

`app/colaboradores/mixins.py:333`

Antes:

```python
    if 'colaboradores.rbac_editar_escalas' in permitidas and recortado_por_posto(user):
```

Depois:

```python
    if 'colaboradores.rbac_editar_escalas' in permitidas and not recortado_por_posto(user):
```

Pega em R4.

### M4 — Retirar a alimentação das folgas

`app/escala/views_plano_folgas.py:125`

Antes:

```python
                       'sem_previsao': calculaveis == 0 or (te and ec.defeito_folga_nao_definida(dias[0], folgas=folgas)),
```

Depois:

```python
                       'sem_previsao': calculaveis == 0 or (te and ec.defeito_folga_nao_definida(dias[0])),
```

Pega em R5, na medição com cinco vínculos adicionais.

### M5 — Aceitar folga de outro mês

`app/escala/models.py:1518`

Antes:

```python
            return not any(d.year == data.year and d.month == data.month for d in folgas.get(self.pk, ()))
```

Depois:

```python
            return not bool(folgas.get(self.pk, ()))
```

Pega em R5, no caso com folga exclusivamente em novembro.

## Portas restauradas

Conferência textual contra os trechos fornecidos em x_5.

| Porta | Local | Igual ao x_5 |
|---|---|---|
| Copiar tipo | `app/escala/views.py:473` | Sim |
| Excluir tipo | `app/escala/views.py:488` | Sim |
| Remover pessoa | `app/escala/views.py:596` | Sim |
| Editar calendário | `app/escala/views.py:657` | Sim |
| Aplicar calendário | `app/escala/views.py:717` | Sim |
| Wizard GET | `app/escala/views_wizard.py:82` | Sim |
| Wizard salvar | `app/escala/views_wizard.py:122` | Sim |
| Wizard criar calendário | `app/escala/views_wizard.py:172` | Sim |
| Wizard prévia | `app/escala/views_wizard.py:244` | Sim |
| Toggle | `app/escala/views_plano_folgas.py:152` | Sim |
| Lote | `app/escala/views_plano_folgas.py:199` | Sim |

`_travar_correcao` foi restaurada literalmente, inclusive seus imports originais. `app/escala/views_plano_folgas.py:132`

## Testes retirados da BASE [nao verificado]

Linhas referentes à versão BASE de `app/escala/tests/test_escopo_do_supervisor.py`.

| Linha | Teste | Motivo | [nao verificado]
|---|---|---|
| 201 | `test_06_excluir_compartilhado_sem_contagens` | Recusa particular substituída pelo juiz central. |
| 220 | `test_07_toggle_recusa_previa_e_confirmacao` | R1 cobre ambas as fases. |
| 229 | `test_08_lote_misto_recusado_inteiro` | R1 cobre também o lote misto. |
| 244 | `test_celula_de_vinculo_invisivel_recusa_ambas_as_fases` | Escrita recortada eliminada. |
| 284 | `test_08_reconfere_depois_da_trava` | Reconferência eliminada. |
| 303 | `test_09_remove_fora_do_alcance` | Remoção recortada eliminada. |
| 318 | `test_10_aplicar_calendario_tipo_compartilhado` | Recusa centralizada. |
| 327 | `test_11_editar_calendario_compartilhado` | Recusa centralizada. |
| 337 | `test_12_wizard_compartilhado` | Recusa centralizada. |
| 486 | `test_compartilhados_reconferem_apos_travas` | Reconferência eliminada. |
| 566 | `test_recusa_tipo_e_calendario_sem_esperar_trava` | Travas do recorte eliminadas. |
| 583 | `test_editar_calendario_com_fk_da_troca_em_curso` | Escrita concorrente do supervisor eliminada. |

Dois testes mistos tiveram suas provas de leitura preservadas: [nao verificado]

- `test_05_calendarios_contagem`, linha 182 da BASE, agora linha 179.
- `test_tipo_exclusivo_e_portas_de_consulta_do_wizard`, linha 471 da BASE, preservado como `test_busca_de_tipos_respeita_recorte`, linha 494.

## Apetite

Contagem por `git diff --numstat`.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/colaboradores/mixins.py` | 4 | 1 |
| `app/escala/escopo.py` | 3 | 57 |
| `app/escala/models.py` | 5 | 2 |
| `app/escala/views.py` | 12 | 55 |
| `app/escala/views_plano_folgas.py` | 19 | 26 |
| `app/escala/views_wizard.py` | 11 | 37 |
| **Produção** | **54/55** | **178** |
| `app/escala/tests/test_escopo_do_supervisor.py` | **170/170** | **263** |

## Conferência pendente

Sintaxe dos sete arquivos conferida por AST. `git diff --check` sem ocorrências.

REDs executados, mutantes mortos, suíte, navegador, medição efetiva das consultas e igualdade dos resultados antes/depois [nao verificado]. Certificação reservada ao Code e ao opus. [nao verificado]

LEI-AKITA: origem=app/colaboradores/mixins.py:332 e app/escala/models.py:1508, testemunha=juízes existentes, RED=app/escala/tests/test_escopo_do_supervisor.py:200,273,401,479, quem-mais-le=portas da escala e consumidores de tem_acao e defeito_folga_nao_definida, juizes novos=0, padrao=Single Source of Truth.

## 27/12 19:28 · sessao c93f30a9eb2d · - · - · origem=Ronald (tmux)

A construção cabe no esquema atual quanto à emissão, confirmação, retenção e reconstrução. `app/chamados/models.py:5747-5812`.

A ressalva é a falha simultânea de todos os registros persistentes. Nesse cenário, a própria sessão pode recorrer à leitura viva e a reconstrução integral posterior restaura a igualdade. Garantir leitura viva imediata em outro processo exige um sinal compartilhado que tenha sobrevivido à falha. O contador existente é local ao processo, a auditoria pode falhar e a confirmação de publicação atual não identifica o ato que deixou de emitir aviso. `app/core/observ.py:52-84,94-110`, `app/core/auditoria.py:8-24`, `app/chamados/services/lista_resolver_lavrada.py:202-214`.

As ações diretas de `ponto/` oferecidas pela gaveta exigem atenção especial. A aprovação de ausência, o veredito individual e em lote, a inversão e retratação de batida, o desfazer e a permuta são atos efetivamente realizados dentro da Resolver. `app/chamados/services/resolver_caso.py:252-256`, `app/templates/chamados/partials/_resolver_pessoa.html:152-160`, `app/templates/colaboradores/partials/_calendario_grade.html:142,146`, `app/templates/ponto/partials/_troca_de_plantao.html:12,24`.

É possível implementar sua cobertura em `chamados/` mediante sinais síncronos circunscritos à requisição da Resolver e chamadas às portas atuais, preservando as fronteiras de transação. As provas de cada ramo e dos efeitos pós-commit são obrigatórias. `app/core/middleware.py:60-83`, `app/chamados/apps.py:9-11`, `app/ponto/registro_batida.py:354-395`, `app/ponto/services/ausencia.py:1156-1205`, `app/ponto/portas/celula.py:1726-1737,1380-1399,1459-1476`.

Não deve haver uma transação externa indiscriminada abrangendo toda a decisão de ponto: o lote possui fronteiras por dia e a troca possui gestão particular das fotos e callbacks pós-commit. `app/ponto/views.py:3580-3685`, `app/ponto/services/troca_de_plantao.py:107-158`.

Os detalhes, riscos, inventário de portas e propostas de RED foram encaminhados ao agente principal. Nenhum arquivo foi criado, alterado ou apagado.

## 27/12 19:27 · sessao 20873db559ba · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: achado | proximo: corrigir passo 2 e construir passo 3 de 4, volta 1 de 2 | onde: app/chamados/views.py:248

Os dois bloqueios de x_5 estão confirmados na cópia. Há um complemento necessário em A1: o detalhe GLPI também exclui as mensagens locais quando o titular é gestor. Corrigir somente o carimbo deixaria essas mensagens fora da conversa entregue. `app/chamados/views.py:249,291`

A identidade Git do commit está [nao verificado]. A leitura foi feita na cópia indicada, sem alterações ou execução de testes. [nao verificado]

## 1. Parte A — Correções do passo 2

### A1. Titular que também é gestor

**Como é hoje**

- A gaveta Arquivados consulta o universo da própria pessoa, inclusive quando ela é gestora. `app/chamados/views_arquivar.py:200-223`
- O detalhe local recebe o PK do chamado, exige ticket nulo, materializa as mensagens e renderiza a conversa. O carimbo ocorre depois da renderização. `app/chamados/views.py:387-396,576-582`
- O detalhe GLPI recebe o número do ticket, consulta o registro local correspondente e entrega o histórico remoto. Para gestores, descarta as mensagens locais. `app/chamados/views.py:257-302`
- O escritor do detalhe recebe os IDs materializados, mas a condição `not gestor` impede o carimbo das mensagens do próprio titular gestor. `app/chamados/views.py:248-253`

**Menor caminho**

- Fazer o carimbo depender de GET bem-sucedido, vínculo existente, chamado existente e pertencimento ao universo `chamados_do_colab`. Retirar o veto por perfil gestor. `app/chamados/views.py:248-253`, `app/chamados/services/janela_colab.py:49-53`
- No detalhe GLPI, entregar também as mensagens locais quando o gestor for titular de chamado desse universo. Conservar a consulta e os poderes administrativos existentes. `app/chamados/views.py:260-302`
- Usar o mesmo escritor `nota.marcar_lidas`, com os IDs materializados. Gestor alheio, gestor sem vínculo e chamado interno continuam sem carimbo do colaborador. `app/chamados/services/nota.py:132-139`

### A2. Abertura com ticket GLPI

**Como é hoje**

O POST cria o chamado local. Quando o GLPI responde com sucesso, `apontar_ticket_glpi` grava o número no banco e no objeto retornado. A abertura redireciona pelo PK local, mas esse detalhe exige `ticket_id_glpi__isnull=True`. Resultado pela consulta existente: 404. `app/chamados/services/abertura.py:112-122`, `app/chamados/services/vinculos.py:105-119`, `app/chamados/views.py:220,396`

**Menor caminho**

A escolha correta já está em `app/templates/chamados/partials/_meus_arquivados.html:29`:

- Com ticket, `chamados:detalhe`, passando `ticket_id_glpi`.
- Sem ticket, `chamados:detalhe_local`, passando `pk`.

Extrair essa escolha para uma função compartilhada em `app/chamados/utils.py`, com exposição fina pelo mecanismo de tags existente. Usá-la na abertura, na gaveta do titular e na busca de Arquivados administrativa, que sofre do mesmo destino local fixo. Preservar `next_para` e o envelope de volta. `app/chamados/views.py:220`, `app/chamados/templatetags/chamados_tags.py:17-22`, `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/core/templatetags/nav_extras.py:91-106`

## 2. Parte B — As portas do passo 3

| Porta | Como é hoje | Cura |
|---|---|---|
| GET `/api/chamados/v2/` | Titular autenticado, sem ID de chamado recebido. Entrega cartões da janela com seus followups, mas carimba todas as notas DP/RH do universo acessível antes de serializar. | Recolher os PKs das mensagens efetivamente serializadas e carimbar esse conjunto após materializar a resposta. `app/api/views.py:960-981,1004-1032,1114-1176` |
| `/chamados/local/<chamado_id>/lido/` | Titular autenticado, PK local na URL. Aceita GET e POST. Carimba todas as notas DP/RH daquele chamado e devolve `status: ok`. | Exigir POST com IDs das mensagens apresentadas. Conservar a guarda do chamado e intersectar com os IDs recebidos. GET devolve 405. `app/chamados/urls.py:53`, `app/chamados/views.py:1238-1247` |
| `/chamados/marcar-lidos/` | Recebe `ids` de chamados em POST. Carimba todas as notas DP/RH dos chamados autorizados e devolve `n`, quantidade de notas alteradas. | Receber `followup_ids`, IDs de mensagens, e fazer um único UPDATE no universo autorizado. `app/chamados/views.py:1250-1263` |
| Meu Atendimento | O servidor entrega as mensagens no HTML. O navegador recolhe IDs de chamados da aba e grava `chamLidos` antes de confirmar o POST. | Publicar os IDs das mensagens nas caixas já apresentadas, enviar os da aba aberta e confirmar após sucesso. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/templates/chamados/meu_atendimento.html:156-188` |

### A fotografia já existe

- O GET nativo já carrega os followups em lote. A ordenação padrão do modelo é `criado_em`. Aproveitar essa carga para serializar e recolher os IDs na mesma passagem. `app/api/views.py:1007,1116-1127`, `app/chamados/models.py:1923-1926`
- O cartão web já apresenta integralmente as mensagens DP/RH não lidas fora da conversa recolhida. Acrescentar `data-followup-id` nessa própria caixa dispensa consulta adicional. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/services/fio.py:587-596`
- O escritor existente aceita `pk__in`, restringe a atualização aos carimbos nulos e devolve a quantidade alterada. Nenhum escritor novo é necessário. `app/chamados/services/nota.py:132-139`

A chave `ids` anteriormente identificava chamados. Usar `followup_ids` evita interpretar um PK antigo de chamado como PK de mensagem. Requisição sem fotografia explícita não carimba nada. `app/chamados/views.py:1256-1262`

O predicado humano definitivo e o número global pós-carimbo pertencem ao passo 4. Nesta passada, preservar a autoria, serializar a novidade da fotografia anterior ao carimbo e manter legível o histórico apresentado. `app/chamados/models.py:1897-1903`, `app/api/views.py:1119-1127`, `app/docs/CORTES.md:2279`

### Android 34, iPhone, Android 35 e PWA

| Cliente | Caminho comprovado pelo servidor |
|---|---|
| Android 34 | Consome chaves antigas de `/api/me/`. Possui a porta antiga de justificativa. `app/docs/CORTES.md:1906-1913` |
| iPhone | Consome chaves antigas de `/api/me/`. `app/docs/CORTES.md:1906-1913` |
| Android 35 | `painel` → Chamados → Meu Atendimento → Arquivados. `app/api/painel_do_app.py:49-50`, `app/templates/chamados/meu_atendimento.html:45` |
| PWA | Ícone Chamados → Meu Atendimento → Arquivados. `app/templates/core/dashboard_colaborador_v2.html:80-83`, `app/templates/chamados/meu_atendimento.html:45` |

- Os dois kernels de `/api/me/` consomem a mesma projeção. `app/api/views.py:323-327,368-383`, `app/api/views_core.py:309-313,354-367`
- Existe a ponte autenticada `POST /api/webview/token/` com `next=/chamados/meu-atendimento/`, seguida de `/webview/entrar/`. `app/api/views.py:2997-3023`, `app/core/views.py:1241-1276`
- Qual porta de Chamados o Android 34 e o iPhone efetivamente chamam, e se possuem botão utilizável até Arquivados, estão [nao verificado]. O código dos aplicativos é externo. `app/docs/CORTES.md:1812`
- Quem não atualizar e utilizar o GET v2 receberá a correção pelo servidor, com a mesma estrutura JSON. Quem utilizar a página web receberá o JavaScript atualizado. `app/api/views.py:1173-1176`, `app/chamados/views.py:749-750`
- A supressão do número nos clientes legados sem percurso comprovado, preservando o badge de perguntas, fica no passo 4, conforme x_1 e x_3. `app/docs/CORTES.md:1906-1913,2279`

## 3. A corrida

Considere a mensagem M1 entregue na fotografia e M2 inserida depois dessa fotografia.

| Porta | Resultado exigido |
|---|---|
| Detalhe local | M1 carimbada após renderização 200. M2 permanece com carimbo nulo, inclusive para titular gestor. `app/chamados/views.py:248-253,579-582` |
| Detalhe GLPI | M1 local apresentada e carimbada. M2 permanece nula. O histórico remoto não fornece IDs ao escritor local. `app/chamados/views.py:291-302` |
| GET nativo | M1 consta do JSON e recebe carimbo. M2, ausente da fotografia, permanece nula. Os campos `novo` e `nao_lidos` descrevem a resposta materializada. `app/api/views.py:1114-1176` |
| Unitária | POST confirma o ID de M1 no chamado autorizado. M2 não está na lista recebida. `app/chamados/views.py:1239-1247` |
| Lote e navegador | POST confirma os IDs presentes no HTML da aba aberta. M2 chegará em outra fotografia e terá outro ID. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/views.py:1250-1263` |

Em todas as portas, o `pk__in` limita a escrita à fotografia e a condição de carimbo nulo preserva a idempotência. `app/chamados/services/nota.py:132-139`

## 4. Pedido integral do construtor

PAPEL: construir  
OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, passo 3 de 4, volta 1 de 2  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

APETITE: uma passada, primeiro A e depois B, com RED próprio para cada parte. Tetos propostos, contando entradas e saídas somadas.

| Parte | Produção | Testes | [nao verificado]
|---|---:|---:|
| A — Correções do passo 2 | 45 | 110 |
| B — Passo 3 | 160 | 270 |
| Total | 205 | 380 |

Cabimento efetivo [nao verificado]. O teto de B conserva o proposto em x_3. A obra inteira conserva o limite de duas voltas. `app/docs/CORTES.md:2279`, `CLAUDE.md:277-280`

CASO-DE-ORIGEM: titular gestor abre chamado próprio pela gaveta → mensagem entregue fica lida, abertura bem-sucedida no GLPI → detalhe correspondente 200, GET do app com uma mensagem entregue e outra fora da janela → somente a entregue fica lida, segunda mensagem no mesmo chamado → nova confirmação pela lista. `app/chamados/views.py:220,249,291`, `app/api/views.py:1032`, `app/templates/chamados/meu_atendimento.html:164-177`

**ARQUIVOS — A**

Produção:

- `app/chamados/views.py:220,248-302`
- `app/chamados/utils.py:32`
- `app/chamados/templatetags/chamados_tags.py:17-22`
- `app/templates/chamados/partials/_meus_arquivados.html:29`
- `app/templates/chamados/partials/_busca_arquivados.html:43`

Testes: [nao verificado]

- `app/chamados/tests/test_chamado_interno_colab.py:282-484`
- `app/chamados/tests/test_abrir_chamado_caracterizacao.py:106-130`
- `app/core/tests/test_selo_volta_ao_contexto.py:504-547`

**ARQUIVOS — B**

Produção:

- `app/api/views.py:1004-1176`
- `app/chamados/views.py:1238-1263`
- `app/templates/chamados/meu_atendimento.html:156-188`
- `app/templates/chamados/partials/_card_atendimento.html:61-66`

Testes: [nao verificado]

- `app/chamados/tests/test_chamado_interno_fatia2.py:130-182`
- `app/chamados/tests/test_views.py:209-214`
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:21-90`
- `app/folha/tests/test_os6_botao_do_dia_c6.py:302-326`, somente a fixture do serializador, se necessário.

leitores:

- A. Gavetas do titular e administrativa, detalhe local e detalhe GLPI. `app/chamados/views_arquivar.py:168-223`, `app/chamados/views.py:257-302,387-396`
- B. GET nativo, lista web e suas duas abas, com mensagens materializadas pelas cargas existentes. `app/api/views.py:1004-1018,1114-1176`, `app/chamados/views.py:670-738`
- C. Projeção compartilhada pelos dois kernels, reservada para o passo 4. `app/chamados/services/pergunta_no_app.py:131-162`

escritores:

- E1. Carimbo dos detalhes local e GLPI. `app/chamados/views.py:248-253`
- E2. Carimbo do GET nativo. `app/api/views.py:1031-1032`
- E3. Carimbo unitário e em lote. `app/chamados/views.py:1239-1263`
- E4. Escritor canônico único de leitura, `nota.marcar_lidas`. `app/chamados/services/nota.py:132-139`
- E5. Vínculo do ticket no objeto local, já entregue pelo serviço de abertura. `app/chamados/services/vinculos.py:105-119`

decisoes:

- A1. Autorizar carimbo pela titularidade no universo existente, com GET, resposta 200, vínculo e chamado existentes, IDs entregues e autor DP/RH. Incluir a entrega de notas locais no GLPI do titular gestor. `app/chamados/views.py:248-302`
- A2. Extrair a escolha correta de rota existente e compartilhá-la entre abertura e ambas as gavetas. Conservar `resposta_acao` e `next_para`. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:220`, `app/core/templatetags/nav_extras.py:91-106`
- B1. No GET nativo, eliminar o carimbo global anterior à serialização. Recolher os PKs locais dos followups DP/RH incluídos na resposta e chamar o escritor em lote, depois de montar o payload. Conservar a estrutura JSON. `app/api/views.py:1031-1032,1114-1176`
- B2. Na unitária, exigir POST, manter o PK do chamado na URL e receber `followup_ids`. Restringir aos IDs, ao chamado autorizado e ao autor DP/RH. `app/chamados/views.py:1238-1247`
- B3. No lote, exigir POST e aceitar `followup_ids` separados por vírgula ou repetidos. Usar a mesma interpretação da unitária. IDs vazios ou antigos IDs de chamados produzem zero carimbos. Manter `n` como quantidade de notas efetivamente alteradas. `app/chamados/views.py:1250-1263`
- B4. Acrescentar o ID às caixas de mensagens novas já entregues pelo servidor. `app/templates/chamados/partials/_card_atendimento.html:61-66`
- B5. Retirar `chamLidos`. Após tornar a aba visível, enviar os IDs das mensagens nela apresentadas. Confirmar somente com HTTP bem-sucedido e JSON `status: ok`. Falha conserva os IDs disponíveis para repetição. `app/templates/chamados/meu_atendimento.html:156-188`
- B6. Preservar a compatibilidade com Safari antigo, a restauração de aba, posição e abertura por URL. `app/templates/chamados/meu_atendimento.html:171-173,190-224`
- B7. Reutilizar a carga de mensagens existente e um UPDATE por lote. Preservar os limites de consultas. `app/api/views.py:1007`, `app/chamados/services/fio.py:587-596`, `app/chamados/services/nota.py:132-139`

### RED — A, antes de B

| RED | Valor esperado pela regra | Defeito a plantar |
|---|---|---|
| A-R1 | Titular gestor abre pelo link da própria gaveta, local e GLPI, recebe M1 humana no HTML e seu carimbo passa a preenchido. | Restaurar `not gestor` no escritor e, em mutante independente, `[] if gestor` na carga GLPI. `app/chamados/views.py:249,291` |
| A-R2 | Gestor alheio, gestor sem vínculo, seis internos, POST isolado e falha de renderização conservam carimbo nulo. | Retirar a guarda do universo, do GET ou da resposta bem-sucedida. `app/chamados/views.py:248-253` |
| A-R3 | Nos dois detalhes, inclusive titular gestor, M1 carimbada e M2 inserida imediatamente antes do escritor permanece nula. | Retirar `pk__in` da chamada do escritor. `app/chamados/tests/test_chamado_interno_colab.py:398-417` |
| A-R4 | POST de abertura GLPI bem-sucedido, seguido até o destino, retorna 200 com a conversa correta, inclusive colisão de ticket com PK local. GLPI indisponível abre detalhe local 200. | Restaurar `reverse('chamados:detalhe_local', args=[local.pk])` como destino fixo. `app/chamados/views.py:220` |
| A-R5 | Arquivados administrativo abre local ou ticket correspondente, preservando a origem de Voltar. | Restaurar o link fixo para detalhe local. `app/templates/chamados/partials/_busca_arquivados.html:43` |

### RED — B

| RED | Valor esperado pela regra | Defeito a plantar |
|---|---|---|
| B-R1 | GET nativo entrega M1, `novo=True`, carimba M1. Antigo, arquivado, encerrado ausente, interno e outro titular permanecem nulos. | Restaurar carimbo global anterior à serialização. `app/api/views.py:1032,1114-1127` |
| B-R2 | M2 inserida depois da fotografia do GET permanece nula. Falha na montagem da resposta deixa os carimbos intactos. | Carimbar pelo chamado inteiro ou antes de materializar a resposta. `app/api/views.py:1032,1173-1176` |
| B-R3 | Unitária GET 405, sem escrita. POST confirma somente M1 autorizada. M2 concorrente, outro chamado, interno e autor não DP ficam sem carimbo novo. | Restaurar aceitação do GET ou retirar `pk__in`. `app/chamados/views.py:1238-1247` |
| B-R4 | Lote com três mensagens DP/RH novas autorizadas retorna `n=3`. Repetição retorna `n=0`. IDs externos, internos, notas de outros autores e carimbos antigos são preservados. | Retirar a guarda do titular, o filtro pelos IDs ou a condição de carimbo nulo. `app/chamados/views.py:1250-1263`, `app/chamados/services/nota.py:138-139` |
| B-R5 | POST sem fotografia ou com o campo antigo `ids` carimba zero mensagens, inclusive quando IDs de chamados e followups coincidem. | Reinterpretar a chave antiga ou voltar ao carimbo do chamado inteiro. `app/chamados/views.py:1256-1262` |
| B-R6 | Navegador abre chamado, confirma M1 e recebe M2 no mesmo chamado após recarga. M2 produz novo POST. Erro HTTP ou falha de transporte permite tentar novamente. Somente os IDs da aba aberta são enviados. | Restaurar `chamLidos`, confirmar antes do sucesso ou coletar IDs das duas abas. `app/templates/chamados/meu_atendimento.html:156-188` |

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, escrita direta de `FollowupChamado`, segundo universo de titularidade, segundo juiz de rota, alteração da janela, reescrita histórica, desfazer carimbos antigos, alteração do predicado de contagem ou apresentação do número nesta passada, alterar poderes administrativos, Avisos, push, motor, ponto/ ou folha/. Import novo dentro de função, afrouxar ou pular teste, executar suíte ou navegador pelo construtor, criar `__pycache__`, usar `py_compile` ou commitar. `app/docs/CORTES.md:2274-2281`, `CLAUDE.md:11-32`, `.claude/skills/codex-e-agentes/SKILL.md:17-31`

ENTREGA: `r.md` com RESUMO na primeira linha, decisões e REDs de A separados dos de B, referências arquivo:linha, motivo esperado da queda na BASE, trecho literal antes/depois de cada mutante, teste que o mata, entradas e saídas de produção e testes contabilizadas separadamente para A e B. Sessão executa RED-CERTO, mutantes, volta intermediária e verificador. Suíte inteira e opus final com APROVA-DIFF antes do pouso integrado. Bloqueio na segunda volta retorna ao Ronald. `CLAUDE.md:150-177`, `app/docs/CORTES.md:2279-2281`, `.claude/skills/codex-e-agentes/SKILL.md:22-31`

LEI-AKITA: origem=app/chamados/views.py:248, app/api/views.py:1032, app/templates/chamados/meu_atendimento.html:164, testemunha=FollowupChamado e chamados_do_colab, RED=A-R1–A-R5 e B-R1–B-R6, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth e Single Writer Principle. `app/docs/GLOSSARIO.md:11-12`

## 5. Testes vizinhos [nao verificado]

### Expectativas que mudam de propósito

| Teste | Mudança autorizada | [nao verificado]
|---|---|
| `app/chamados/tests/test_chamado_interno_colab.py:437-484` | Atualmente espera carimbo nulo para gestor titular. Passa a exigir carimbo próprio, preservando gestor alheio. Aval: “abrir a conversa marca como lida”. `app/docs/CORTES.md:2279` |
| `app/chamados/tests/test_chamado_interno_fatia2.py:149-167` | Unitária e lote passam a confirmar IDs de mensagens. Conservam 404 dos internos, idempotência e carimbos antigos. Aval: “mensagem nova em chamado ja visto na lista tambem marca”. `app/docs/CORTES.md:2279` |
| `app/chamados/tests/test_chamado_interno_fatia2.py:169-182` | Atualmente exige carimbar antigos e arquivados ausentes do GET. Inverter essa expectativa. Aval: “o carimbo do GET do app valer so para o que ele entregou”. `app/docs/CORTES.md:2279` |
| `app/chamados/tests/test_views.py:209-214` | GET deixa de devolver sucesso de leitura e passa a 405. POST confirma fotografia explícita, conforme contrato x_1, seção 4. |

### Selos de fonte, linhas e dublês

- `app/chamados/tests/test_c2_endpoints_janela.py:51-84` lê a fonte e exige `so_janela=True`, o juiz único no GET e ausência do antigo limite de 30 itens.
- `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:245-260` exige exatamente dois inclusores do cartão, nas linhas **131 e 148** de Meu Atendimento. Alterar o JavaScript depois dessas linhas conserva o selo.
- `app/chamados/tests/test_e4b_c12_selo.py:121-155`, `app/chamados/tests/e4b_c12_ast.py:18-29` e `app/chamados/tests/e4b_c12_verificar.py:144-163` selam identidades de escritores e linhas nominais. Nenhum ajuste previsto nos modelos.
- `app/core/tests/test_selo_volta_ao_contexto.py:510-547` usa chamados como dicts e substitui `

[truncado em 20000 de 24361 caracteres]

## 27/12 19:26 · sessao 9d70de6578a4 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar a conferencia e abrir a volta | onde: app/docs/CORTES.md:2824-2826

**DIVERGENCIA**

Nenhuma regra viva contrariada sem autorização expressa identificada. CLAUDE.md:208-242.

**OBSERVACAO**

1. «Opcao (a)»: responde diretamente ao PAREI ! das 19:20 e autoriza a cura de B7, regressão bloqueante pelo PRINCIPIO. x_4_pergunta_do_topo.txt:1; CLAUDE.md:166-171.
2. «Mais uma volta»: emenda suficientemente tanto as duas voltas originais quanto «a ultima» do corte anterior. Nenhuma emenda adicional necessária. app/docs/CORTES.md:2639,2824.
3. «So para essa linha e o teste dela»: preserva o escopo literal e o comportamento previsto para a troca de dia. CLAUDE.md:31-32; app/docs/CORTES.md:2631,2636.
4. «Os tetos [...] continuam»: registrar a soma das voltas 3, 4 e 5, contando somente entradas. Produto 17/40, teste previsto até 100/160. Excesso exclusivamente de teste vira registro no RELATO. app/docs/CORTES.md:2824-2826; x_4_pergunta_do_topo.txt:1.
5. «Bloqueio na leitura volta a mim»: o corte anterior já determina expressamente «sem LACO». A resposta ao `!` tem autoridade nos seus limites, inclusive para renovar o teto de voltas. CLAUDE.md:212-242,277-281; app/docs/CORTES.md:2826.
6. «Com pista e leitura»: cabe o rito proposto, com RED evidenciado primeiro, código certo e vizinhos verdes, contratos e defeitos plantados na cadeia que abre a leitura final. CLAUDE.md:22-23,150-154; app/docs/CORTES.md:900,2826.
7. Pouso: permanece exigida a leitura final por opus do corte original, após a inteira verde, além da bateria de host e da certificação da árvore que pousa. app/docs/CORTES.md:2638; .claude/skills/cura-e-selos/SKILL.md:50-57; .claude/skills/raias-e-pouso/SKILL.md:41-49.
8. «Segue a fila; PAREI so em lei ou !»: conforme a autonomia vigente. Marcar a parada RESPONDIDA, respeitar a precedência e guardar a cópia em caso de bloqueio. CLAUDE.md:191-202; app/docs/CORTES.md:2826-2829; .claude/skills/raias-e-pouso/SKILL.md:75.

**NAO VERIFICADO**

- Registro do novo aval de 19:22 nos documentos da cópia [nao verificado].
- A cópia disponível apresenta `relerHistorico` na linha 495, diferente da versão descrita no laudo. Confirmação independente de B7, do hash fd04bd56e, dos diffs acumulados, das provas de pista e do fechamento da janela [nao verificado]. app/templates/core/partials/_supervisores_script.html:495-503.

## 27/12 19:24 · sessao 7409bcd1d9dc · - · - · origem=Ronald (tmux)

**A7 — Relógio.** Usar `4,14,24,34,44,54 * * * *`, fase que evita a largada simultânea dos crons de minuto zero. Entrada contínua global, `--apply`, log próprio, sem dependência, papel `lavra`. Retirar de `FORA_DE_PIPELINE`, declarar inicialmente 90 s e atualizar `CRONS.md` no mesmo commit do opus. `app/config/crons.py:29-39,131-168,426-429,845-848,2414`; `app/docs/CRONS.md:7-10,24`.

A grade não compara cron contínuo com minutagem múltipla. Os orçamentos vigentes dos contínuos somam 3,379 processos-equivalentes de duração de parede. A reconstrução acrescenta 0,083 pela medida de 49,522 s fornecida, ou 0,15 pelo orçamento de 90 s. Isso não mede CPU. A folga real da VM, especialmente no pico, permanece [nao verificado]. `app/config/orcamento_cron.py:67-82`; `app/config/crons_duracao.json:4,15,18,25,30-31,37,45-47,61-62,71-76,107-110`; `app/config/crons.py:414-450,799-800`.

O comando roda em `saas_core`, disputando os quatro vCPU de produção com UI e banco. `app/config/crons.py:21,2039-2056`; `app/docs/INFRA.md:4-17,34-48`. Não há impedimento de grade que exija pular madrugada. Medir latência e concorrência antes de afirmar capacidade efetiva [nao verificado].

Compartilhar os campos da comparação existente, mapear a chave para a linha anterior, preservar PK e carimbo de linhas invariantes, atualizar diferenças semânticas ou versão/carimbo inválidos, inserir faltantes e excluir excedentes. Renovar sempre o controle integral. `app/chamados/services/lista_resolver_lavrada.py:126-215`.

Ocupação deve retornar RC 0 com JSON `OCUPADO`. Hoje o comando levanta `CommandError`. `app/chamados/management/commands/reconstruir_lista_resolver.py:24-29`. O envelope considera RC 0 e 2 corridas concluídas, podendo inclusive fechar uma pauta anterior. As três voltas do aval devem ser aferidas por JSON `APLICADO`. `bin/cron_run.sh:19-34`; `app/core/services/crons_quebrados.py:76-83`.

**A9 — Diagnóstico.** A divergência entre tipo do marco cobrado e tipo da ata é constatada e registrada mediante uma exceção sintética, distinta de uma exceção real ao carregar a ata. `app/chamados/services/materializacao.py:540-605`. O marco cobrado prevalece, mas a divergência pode impedir derivação do slot de um intervalo vinculado. `app/chamados/services/materializacao.py:742-769`; `app/docs/BACKLOG.md:814-815`.

O material fornecido representa 54.288 registros/dia se repetido 144 vezes. A classe está registrada desde pelo menos 05/10, e a tela Resolver já a disparava em 25/12. `app/docs/BACKLOG.md:1682,1763,1155,1027,3378`. Quantas perguntas efetivamente apresentam resultado incorreto entre as 377 está [nao verificado].

O menor ajuste proposto é agregar exclusivamente a divergência sintética na execução dedicada da reconstrução, conservando o contador de `registrar_engolido`, identificadores técnicos das divergências e distinção por motivo e direção. Publicar contagens agregadas, omitir horários declarados ou respostas, conservar todos os registros de exceções reais e o comportamento dos demais consumidores. `app/core/observ.py:44-84`; `app/chamados/services/materializacao.py:576-605`; `app/docs/BACKLOG.md:3378`.

Os leitores do juiz permanecem íntegros. A sentinela exige a divergência junto do resultado `PLANTIO_SEM_TS`; a mudança de observabilidade não pode alterar esse resultado. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:182-207`. O contador de engolidos também é lido em `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:198,259` e selos de `app/ponto/tests/test_selo_engolir_conta.py:46-85`.

Leitura concluída sem escritas. As provas de desempenho, concorrência e produção ainda estão [nao verificado].

## 27/12 19:24 · sessao eb6a420e7c2e · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: despachar B1d com a data de início explícita e resolver seu cadastro antes do B1e | onde: app/colaboradores/models.py:40

A cópia já oferece a guarda mensal do B1b e a montagem individual do B1c. O achado é que ainda falta o campo de início da rescisão no cadastro da empresa. É possível construir e provar o veredito sem alterar `app/colaboradores/`, recebendo essa data explicitamente. A integração com o cadastro será uma dependência da emissão. `app/folha/models.py:233-289`, `app/folha/services/rescisao_txt.py:44-125`, `app/colaboradores/models.py:40-175`.

O HEAD declarado foi usado como referência. A cópia não contém `.git`, portanto a identidade do commit por Git está [nao verificado]. [nao verificado]

## 1. A pergunta e quem já responde

| Pergunta | Autoridade existente | O que falta no B1d |
|---|---|---|
| Saiu no mensal vigente? | K6, `competencia_entregue`, com `registro=True`. `app/folha/export.py:670-708` | Cruzar a entrega vigente com `ExportacaoDominioParticipante`, pelo PK da pessoa. |
| Mensal antigo sem lista? | `lista_participantes_em`. `app/folha/models.py:134-142,233-245` | Distinguir lista desconhecida de lista completa sem aquela pessoa. |
| Saiu somente em mensal substituído? | `anotar_vigencia`, `so_vigentes`. `app/folha/models.py:293-330` | Ler a participação nas versões antigas e devolver nome, data e exigência de confirmação e motivo. |
| Mensal invalidado sem sucessor? | A mesma eleição de vigência. O último invalidado deixa a competência sem vigente. `app/folha/export.py:670-708` | Reconhecer a participação histórica sem ressuscitar versão anterior. |
| Marca de paga fora? | `CompetenciaPagaForaDoSistema`. `app/folha/models.py:78-103` | Ler a marca ativa diretamente. K10 prioriza a fonte TXT e, sozinho, não revela a coexistência da marca. `app/folha/services/competencia_paga.py:23-63` |
| Mudou de empresa? | `HistoricoVinculo`, com o marcador de mudança de CNPJ gravado na transferência. `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652` | Consultar a transferência formal na competência. Transferência entre postos da mesma empresa também usa o motivo `transferencia`. `app/colaboradores/tests/test_colab_views_s109.py:152-188` |
| Data de início? | Cadastro da empresa, por determinação de x_1 e L-006. `app/docs/LEIS.md:64` | O campo ainda precisa existir. `app/colaboradores/models.py:40-175` |
| Competência anterior? | K5, `janela_anterior`, e H12, `sai_pela_rescisao`. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006` | Aplicar a mesma leitura individual e devolver o destino mensal quando cabível. |
| Tem rescisão anterior própria? | `ExportacaoRescisaoParticipante`, por colaborador e data de demissão, com `substituido_por` nulo. `app/folha/models.py:261-289` | Encontrar o episódio vigente e distinguir primeira geração, segunda via e correção. |

A composição dessas respostas é o objeto do B1d. K2 continua classificando o mensal, K4 responde à tranca, K6 à entrega vigente, K9 ao fechamento para a célula e K10 ao pagamento registrado. Nenhum registro novo em `core/juizes.py` é necessário. `app/core/juizes.py:339-367`, `CLAUDE.md:74-76`.

## 2. O momento

O veredito deve devolver separadamente o momento, a possibilidade de gerar e os motivos. Uma prévia temporalmente final ainda pode estar impedida pelas demais condições de x_1. O B1c já devolve linhas, recusas, avisos, data final aplicada e exclusões. `app/folha/services/rescisao_txt.py:44-70,107-125`.

| Situação | Momento pela regra de x_1 e x_3 |
|---|---|
| Saída agendada ou somente data registrada | Parcial. `esta_desligado` lê o estado efetivado. `app/colaboradores/services/desligamento.py:27-49` |
| Hoje é a data da saída | Parcial, até ontem. `app/relatorios/cartao_pela_celula.py:37-39` |
| Saída passada, célula existente com `julgada_em` nulo | Parcial, até a véspera da saída. `app/escala/models.py:2018-2023` |
| Saída passada com batida e sem linha diária lavrada | Parcial, até a véspera. `app/ponto/services/dia_pago.py:917-940` |
| Saída passada em folga julgada | Final quanto ao momento. `app/escala/models.py:2023` |
| Saída passada com falta julgada | Final quanto ao momento. As recusas de cobertura do B1c continuam valendo. `app/folha/services/rescisao_txt.py:89-109` |
| Saída passada, sem célula e sem batida | Final, com o dia informativo. `app/folha/export.py:1488-1500`, ponto da emenda P-5. |
| Turno da saída ainda em curso | Parcial. O recuo aplicado pela montagem continua valendo. `app/folha/services/rescisao_txt.py:71-87` |
| Rescisão vigente do mesmo desligamento | Já gerada, pelo arquivo guardado. `app/folha/models.py:261-289` |

Leituras necessárias:

- `celulas_do_periodo([pk], saída, saída)` fornece a célula. O carimbo `julgada_em` responde se foi julgada. `app/escala/alimentacao.py:54-80`.
- D4, `status_do_dia_lavrado`, também considera relógio, natureza do dia e andamento. P-4 pede especificamente o carimbo de julgamento. `app/ponto/status_dia.py:201-221`.
- A existência de batida pertence ao dia da jornada. O mapa de `CargaDaJanela.dia_das_batidas(ate=agora)` também contempla marcas sem turno reclamante, evitando esquecer uma batida isolada. `app/ponto/turnos.py:3041-3069,3119-3127,3406-3409`.
- A conta é a linha diária da versão motor devolvida por `linhas_do_periodo`. `app/ponto/services/dia_pago.py:917-940`.
- O instante obrigatório vem da borda. `_hoje(agora)` usa a data civil local, com `America/Sao_Paulo` configurado. `app/chamados/veredito_lavrado.py:95-104`, `app/config/settings/base.py:93-96`.

O B1d deve chamar `montar_rescisao_txt` uma vez por prévia, com a data final determinada. Se o próprio montador recuar por turno em curso, o veredito respeita a data efetivamente aplicada. `app/folha/services/rescisao_txt.py:44-58,71-87`.

## 3. A trava

A ordem existente comporta a trava transversal, sem criar outro mecanismo de bloqueio. `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313`.

1. Dentro do `atomic` do futuro escritor, enumerar as empresas do grupo, inclusive inativas.
2. Adquirir `travar_entrega(empresa_id)` por PK crescente para todas elas.
3. Adquirir a linha da pessoa por `PerguntaDisputa.trava_na_ordem(colaborador_id)`.
4. Reler a pessoa, o cadastro, os mensais, suas listas, marcas, histórico, episódio, momento e montagem.
5. Manter as travas até o fim da futura gravação do B1e.

A aquisição ordenada de empresas tem precedente em `app/ponto/services/fechamento.py:794-800`. A ordem estipula todas as empresas antes do primeiro colaborador. `app/folha/export.py:632-667`.

Os escritores que precisam disputar essas mesmas linhas são:

- Mensal da tela. `app/folha/views.py:214-218`.
- Mensal do comando. `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136`.
- Marcar e desfazer paga fora. `app/folha/services/competencia_paga.py:93-137`.
- Edição cadastral e transferência formal, pela trava do colaborador em `salvar_inteiro`. `app/colaboradores/services/colaborador.py:72-90,152-162`, `app/colaboradores/views.py:1553-1584,1632-1652`.

Travar apenas a empresa atual deixaria descoberta uma emissão mensal concorrente em outra empresa. As linhas de participantes podem ainda nem existir, motivo pelo qual a trava de entrega é necessária. `app/folha/models.py:248-258`, `app/folha/export.py:601-621`.

Se o conjunto de empresas mudar durante a aquisição, recusar ou recomeçar a transação inteira. Há precedente para recusar uma empresa descoberta depois de adquirir o colaborador. `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.

A criação de empresa não usa uma trava global de catálogo. Garantias sobre escritores externos às portas examinadas estão [nao verificado]. `app/colaboradores/services/estrutura.py:17-26`.

A leitura da tela chama somente o veredito de leitura. O B1d prepara a entrada travada para o B1e, que será dono da transação completa.

## 4. A saída sem célula — P-5

O silêncio atual tem **duas causas**:

- A data sem célula e sem vínculo é descartada antes de examinar se é a saída. `app/folha/export.py:1488-1489`.
- A condição `not _dia_dem` exclui o dia da demissão do ramo sem célula. `app/folha/export.py:1490-1493`.

A alteração deve acontecer no produtor `_dias_sem_decisao`, usando seu próprio `_retem` para publicar `sem_celula` na saída passada de pessoa efetivamente desligada, inclusive quando não há vínculo naquele dia. O retentor dos ativos e agendados conserva sua regra. `app/folha/export.py:1396-1404,1472-1503`.

Convém importar o módulo `desligamento` no escopo do módulo e preservar os imports existentes dos dois embrulhos. Isso conserva os mocks e a guarda AST das portas. `app/folha/tests/test_lei_desligado_nao_trava.py:202-227`.

A isenção atual da auditoria permanece aplicável aos demais dias. Na saída sem célula e sem batida, o veredito informa a ausência de ato a lavrar, inclusive para o isento. A guarda existente do informativo do isento encontra-se em `app/folha/export.py:1413-1419`.

**Censo dos leitores de `informativo_rescisao`:**

- Raio-X individual, `o_que_segura`. `app/folha/fora_da_folha.py:367-375`.
- Retrato da folha. `app/folha/retrato_folha.py:1490-1518`.
- Posição da gaveta da rescisão. `app/folha/services/rescisao.py:96,136`.
- Montagem do TXT individual. `app/folha/services/rescisao_txt.py:107`.

Um teste existente do B1c deverá acompanhar a mudança aprovada. Ele espera somente `[ONTEM]` no informativo do efetivado e deverá esperar também a data passada da saída sem célula. `app/folha/tests/test_rescisao_txt.py:349-361`.

## 5. A data de início

A regra é comparar a data do desligamento com a data de início da empresa, inclusive ao consultar a competência anterior.

| Início cadastrado | Saída | Resultado pela regra de x_1 |
|---|---|---|
| Nulo | 27/12 | Recusa |
| 28/12 | 27/12 | Recusa |
| 27/12 | 27/12 | Satisfaz a condição inicial |
| 26/12 | 27/12 | Satisfaz a condição inicial |

A decisão precede as demais regras de geração, inclusive na correção. `app/docs/LEIS.md:763`, `app/docs/CORTES.md:2215-2216`.

**Encaixe necessário:** como o campo ainda inexiste e `app/colaboradores/` está expressamente fora do B1d, o serviço recebe uma data explícita, sem valor padrão. A futura porta de emissão terá de obtê-la do cadastro verdadeiro e relê-la sob trava. A criação e integração desse campo continuam pendentes. `app/colaboradores/models.py:40-175`, `app/docs/LEIS.md:64`.

## 6. PEDIDO PRONTO DO CONSTRUTOR

---

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1d, veredito, momento e trava por pessoa.

APETITE: 1 passada, até 400 linhas que entram, sendo no máximo 180 de produção e 220 de teste. Contar as inclusões separadamente. A fatia 1 inteira tem 2 voltas de correção. Teto proposto nesta leitura, conforme o apetite comum de x_2. [nao verificado]

BASE: @H@ (B1c aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1: contrato, que manda. x_2: pedido anterior do B1d e matriz vermelha. x_3: emenda da prévia, P-4 a P-6. x_4: decisões da sessão. x_5: entrega do B1c. x_6: modelo de forma. x_7: esta leitura, especialmente o achado de cadastro e os testes vizinhos da seção 7. [nao verificado]

CASO-DE-ORIGEM: pessoa desligada após a data de início, com saída passada sem célula nem batida, 60 minutos de HE lavrados no recorte e demais condições satisfeitas → prévia final, 1,00 h, saída informativa, nenhuma falta criada e geração permitida. `app/folha/export.py:1488-1500`, `app/folha/services/rescisao_txt.py:89-125`.

ARQUIVOS: `app/folha/services/rescisao_veredito.py` (novo), `app/folha/export.py`, `app/folha/tests/test_rescisao_veredito.py` (novo), `app/folha/tests/test_rescisao_txt.py` (ajuste estritamente decorrente de P-5, em `:349-361`). O módulo próprio conserva a importação leve do serviço atual. `app/folha/services/rescisao.py:1-16`, `app/folha/tests/test_rescisao_periodo.py:35-75`.

leitores:
- `app/folha/export.py:670-708`, `app/folha/models.py:293-330` — K6, eleição e vigência do mensal.
- `app/folha/models.py:134-142,233-258` — carimbo da lista e participante pelo cadastro da pessoa.
- `app/folha/models.py:78-103`, `app/folha/services/competencia_paga.py:23-63` — marca externa ativa e precedência da fonte no K10.
- `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652` — transferência formal com mudança de empresa.
- `app/folha/models.py:261-289` — arquivo e participante da rescisão por episódio.
- `app/folha/services/rescisao.py:12-16`, `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006` — competência original, anterior e destino mensal.
- `app/colaboradores/services/desligamento.py:27-49` — desligamento efetivado.
- `app/chamados/veredito_lavrado.py:95-104`, `app/config/settings/base.py:93-96` — dia civil local.
- `app/escala/alimentacao.py:54-80`, `app/escala/models.py:2018-2023` — célula e carimbo.
- `app/ponto/turnos.py:3041-3069,3314-3353,3400-3409` — dia da batida e turno encerrado.
- `app/ponto/services/dia_pago.py:917-940` — linhas diárias lavradas.
- `app/folha/services/rescisao_txt.py:44-125` — montagem única, exclusões e recusas do B1c.
- `app/folha/export.py:1407-1419,1444-1503` — informativo.
- `app/colaboradores/models.py:40-175` — cadastro da empresa, com data de início ainda pendente.

escritores:
- Nenhum escritor novo de dinheiro, cadastro ou arquivo. `app/folha/services/rescisao_txt.py:44-125`.
- `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136` — mensal.
- `app/folha/services/competencia_paga.py:93-137` — marca externa.
- `app/colaboradores/services/colaborador.py:72-90,152-162`, `app/colaboradores/views.py:1553-1584,1632-1652` — cadastro e transferência.
- `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313` — portas existentes de trava que o B1d reutiliza.

decisoes:
- D-1. Uma resposta individual em memória, com identidade, saída, competência, momento, `pode_gerar`, motivos, confirmação exigida, referências aos arquivos e montagem do B1c. A leitura será compartilhada pela gaveta e emissão. `app/folha/models.py:261-289`, `app/folha/services/rescisao_txt.py:44-125`.
- D-2. A data inicial explícita da empresa é a primeira condição. Nula ou posterior à saída recusa. Igual satisfaz. Aplica-se à competência anterior e à correção. O campo persistido ainda falta na BASE e sua integração é dependência do B1e. `app/colaboradores/models.py:40-175`, `app/docs/LEIS.md:64,763`.
- D-3. Consultar os mensais da competência transversalmente às empresas. Usar K6 para vigência e a lista guardada para participação por PK. Presença vigente recusa, mesmo após mudança de código ou empresa e mesmo quando a pessoa entrou sem linhas. `app/folha/export.py:670-708`, `app/folha/models.py:233-258`.
- D-4. Lista sem carimbo significa desconhecida. Lista carimbada vazia ou sem a pessoa prova sua ausência apenas naquele arquivo. Regenerar resolve quem consta no vigente e preserva dúvida relativa ao legado antigo para quem ficou fora. `app/folha/models.py:134-142,233-245`.
- D-5. Participação somente em substituído ou invalidado, e mensal legado desconhecido, exigem confirmação e motivo escrito por pessoa. Devolver nome e data dos arquivos pertinentes. Invalidar o último mensal não reativa o anterior. `app/folha/models.py:182-201,293-330`.
- D-6. Marca externa ativa da empresa e competência barra a primeira geração, ainda quando há TXT vigente de outras pessoas. A correção do mesmo episódio conserva a exceção P-6. Participação mensal vigente continua barrando correção. `app/folha/models.py:78-103,270-289`, `app/folha/services/competencia_paga.py:23-63`.
- D-7. Transferência formal entre empresas na competência acrescenta incerteza e exige confirmação e motivo. Usar o histórico e o marcador existente de mudança de CNPJ. Mudança somente de posto não satisfaz esse predicado. `app/colaboradores/views.py:1632-1652`, `app/colaboradores/tests/test_colab_views_s109.py:152-188`.
- D-8. A competência anterior recebe a mesma leitura individual. Quando a pessoa não consta do vigente, indicar o caminho mensal conforme H12, conservando as informações de incerteza e marca de paga pertinentes. Se consta, indicar aquele arquivo. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006`.
- D-9. A rescisão anterior que habilita correção é a vigente da própria pessoa e do mesmo desligamento. Sem mudança, segunda via do arquivo guardado. A correção exige motivo e uma prévia nova. Outro episódio não habilita correção. `app/folha/models.py:261-289`.
- D-10. P-4. Agendado, somente data registrada ou saída na data civil de hoje são parciais. Usar `esta_desligado`, `_hoje(agora)` e o limite de ontem. `app/colaboradores/services/desligamento.py:27-49`, `app/chamados/veredito_lavrado.py:95-104`, `app/relatorios/cartao_pela_celula.py:37-39`.
- D-11. Passada a saída, célula existente sem julgamento ou batida da jornada sem linha lavrada tornam a prévia parcial até a véspera. Folga ou falta julgada satisfazem a condição de julgamento. Sem célula e sem batida, a saída passada é final e informativa. A inexistência de célula, sozinha, não cria exigência de lavratura. `app/escala/models.py:2023`, `app/ponto/services/dia_pago.py:917-940`, `app/ponto/turnos.py:3406-3409`.
- D-12. P-5. Publicar a saída sem célula pelo produtor `_dias_sem_decisao`, inclusive sem vínculo naquele dia, para desligado efetivado e data passada. Preservar o formato e o motivo `sem_celula`, usando `_retem`. Preservar os retentores e o informativo dos outros dias. `app/folha/export.py:1407-1419,1444-1503`.
- D-13. Chamar exclusivamente `montar_rescisao_txt` para a prévia. Respeitar a data final aplicada, turno ainda em curso, ausência de dia encerrado, recusas de código, número indisponível e arquivo vazio. HE pendente permanece informativa e fora do pagamento. `app/folha/services/rescisao_txt.py:44-125`.
- D-14. A terceira situação é `ja_gerada`, com arquivo, autoria e data guardados. A correção consulta adicionalmente o veredito e montagem atuais. Rescisões históricas de outros episódios continuam identificáveis para o aviso da futura gaveta. `app/folha/models.py:261-289`.
- D-15. Disponibilizar entrada travada para o B1e: dentro do atomic do chamador, `travar_entrega` para todas as empresas do grupo por PK crescente, depois `PerguntaDisputa.trava_na_ordem` para a pessoa e releitura completa. Catálogo alterado durante aquisição exige recomeçar ou recusar a transação. `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.
- D-16. A entrada de leitura da tela nunca adquire trava nem grava. A operação travada conserva a mesma função de veredito. `app/folha/tests/test_rescisao_txt.py:363-381`.

RED (`app/folha/tests/test_rescisao_veredito.py`):

Cada esperado vem das regras de x_1, x_2 e x_3, pela L-110. `app/docs/LEIS.md:138`.

- R-1. Mensal de outra pessoa vigente, desligado ausente da lista completa, demais condições satisfeitas. Esperado `pode_gerar=True`. Plantar: barrar pelo K10 booleano. `app/folha/services/competencia_paga.py:23-63`.
- R-2. Pessoa entrou no vigente com zero linhas. Esperada recusa com aquele arquivo. Repetir alterando empresa e código posteriormente. Plantar: pesquisar pela empresa atual, pelo código Domínio ou pelo conteúdo do TXT. `app/folha/models.py:233-258`.
- R-3. Duas pessoas com o mesmo código, somente uma participante. Esperada recusa exclusivamente para a participante. Plantar: identificar por código. `app/folha/tests/test_rescisao_esquema.py:105-114`.
- R-4. Mensal legado, regenerado com lista sem P e com Q. Esperado P continuar incerto, Q barrado. Lista completa vazia isolada permite ausência comprovada. Plantar: confundir lista desconhecida com vazia ou apagar a dúvida antiga. `app/folha/models.py:134-142,233-245`.
- R-5. P consta apenas de substituído ou invalidado. Esperada exigência de confirmação e motivo não vazio, com nome e data do arquivo

[truncado em 20000 de 31600 caracteres]

## 27/12 19:24 · sessao 4db177e86a96 · - · - · origem=Ronald (tmux)

**A1 confirmado.** A gaveta utiliza o universo do titular independentemente do perfil gestor. O detalhe veta o carimbo por `not gestor`, apesar de já restringir a escrita ao universo autorizado. O detalhe GLPI também exclui todas as notas locais quando `gestor=True`. Corrigir ambos os pontos para que o titular gestor receba e carimbe exatamente as próprias notas apresentadas. Proteger ausência de vínculo, registro local ausente, internos e outros titulares. `app/chamados/views_arquivar.py:200-223`, `app/chamados/views.py:248-253,257-302`, `app/chamados/services/janela_colab.py:49-53`.

**A2 confirmado.** O serviço atualiza o ticket no objeto local e no banco. A abertura ainda encaminha o PK à rota que exige ticket nulo. A escolha correta está em `_meus_arquivados.html:29`. Extrair essa escolha para uma função compartilhada por abertura e pelas duas gavetas, usando `next_para` para conservar o envelope. `app/chamados/services/abertura.py:112-122`, `app/chamados/services/vinculos.py:106-119`, `app/chamados/views.py:220,395-396`, `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/core/templatetags/nav_extras.py:91-106`.

**REDs próprios A:**

- Titular gestor abre pelo href da própria gaveta, local e GLPI. Nota humana presente no HTML, carimbo preenchido. Replantar `not gestor` e a supressão de notas locais do GLPI. Gestores alheios com e sem vínculo, internos, POST e falha de renderização conservam carimbos nulos. `app/chamados/tests/test_chamado_interno_colab.py:282-300,437-484`.
- Concorrência nos dois detalhes, inclusive titular gestor. Primeira mensagem carimbada, segunda inserida imediatamente antes do escritor permanece nula. Replantar remoção do filtro `pk__in`. `app/chamados/tests/test_chamado_interno_colab.py:398-417`.
- POST de abertura com sucesso GLPI seguido até a conversa correta, 200, inclusive colisão PK/ticket. GLPI indisponível segue para detalhe local 200. Replantar destino fixo local. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:106-130`.
- Link admin com ticket abre o GLPI e preserva Voltar. Replantar destino fixo local. `app/core/tests/test_selo_volta_ao_contexto.py:506-545`.

**Apetite A:** 45 linhas produção, 110 teste, entradas e saídas [nao verificado]. Arquivos de produção mínimos propostos `views.py`, `chamados/utils.py`, `chamados/templatetags/chamados_tags.py` e os dois partials Arquivados. Helper único recebendo PK e ticket distingue as rotas. Tag fina permite chamar o helper com os campos das fixtures dict do selo, mantendo `next_para`.

**Vizinhos:**

- `app/chamados/tests/test_chamado_interno_colab.py:437-484` altera a expectativa de carimbo nulo para próprio titular gestor pela frase do aval “abrir a conversa marca como lida”.
- `app/chamados/tests/test_chamado_interno_colab.py:533-570` conserva poderes administrativos em internos.
- `app/core/tests/test_selo_volta_ao_contexto.py:506-545` usa dict sem ticket nos testes de volta. Incluir as duas gavetas por ticket. `:608-615` inspeciona o primeiro `if` do detalhe GLPI, que deve continuar sendo o alias com `destino_volta`.
- `app/chamados/tests/test_rotulo_do_estado_um_nome.py:402-438` conserva a porta de resposta exclusiva ao titular comum. O ajuste do carimbo não modifica seus controles.
- `app/colaboradores/tests/test_volta_calendario_chamado.py:169-192` conserva alias, query, app e envelope GLPI.
- `app/chamados/tests/test_bo_rotulo_encerrado.py:313-340` conserva conteúdo administrativo com GLPI disponível e indisponível.
- `app/core/tests/test_selo_performance.py:406-417,424-428,538-554` conserva tetos. A seleção da rota utiliza dados já carregados e demanda zero consulta nova.

Nenhum arquivo alterado ou teste executado. Confirmação Git e execução [nao verificado]. [nao verificado]

## 27/12 19:23 · sessao 67bf6e6a287f · - · - · origem=Ronald (tmux)

**Parte B web conferida.**

- Unitária recebe PK do chamado pela URL, aceita GET e atualmente carimba todas as notas DP/RH do chamado autorizado. Deve exigir POST e IDs explícitos das mensagens materializadas. `app/chamados/views.py:1238-1247`
- Lote recebe PKs de chamados por POST e carimba todas as notas DP/RH desses chamados. Deve passar a receber `followup_ids`, conservando o filtro de titularidade e o escritor único. `app/chamados/views.py:1250-1263`, `app/chamados/services/nota.py:132-139`
- O cartão já apresenta as mensagens novas fora da conversa recolhida. Acrescentar seu PK nessa caixa permite ao navegador enviar exclusivamente os IDs apresentados na aba aberta, sem consulta adicional nem novo predicado. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/services/fio.py:587-596`
- Retirar `chamLidos`, confirmar somente mediante POST bem-sucedido e permitir repetição. Preservar compatibilidade JavaScript com Safari antigo e a restauração de aba por URL. `app/templates/chamados/meu_atendimento.html:156-188,206-224`, `app/chamados/tests/test_contract_js_colab_legado.py:12-23`
- Mensagem concorrente possui PK ausente da fotografia enviada e permanece com carimbo nulo. O escritor conserva a idempotência. `app/chamados/services/nota.py:132-139`

Testes diretamente afetados, selos estruturais, dublês, estimativa e REDs detalhados foram encaminhados ao agente principal. Execução dos testes e comportamento em binários antigos [nao verificado]. [nao verificado]

## 27/12 19:23 · sessao c93a32a250eb · - · - · origem=Ronald (tmux)

**GET nativo** — `/api/chamados/v2/` usa o titular autenticado, seleciona a janela e hoje carimba todo DP/RH acessível antes da serialização. Acumular os PKs dos followups efetivamente incluídos e passá-los ao escritor existente após materializar a resposta. Preservar `novo` e `nao_lidos` da fotografia anterior ao carimbo. `app/api/views.py:960-981,1004-1032,1114-1176`, `app/chamados/services/nota.py:132-139`

**RED** — mensagem entregue recebe carimbo, antiga ou arquivada ausente permanece nula, assim como outra nota inserida no mesmo chamado imediatamente antes da escrita. Plantar carimbo global, carimbo por chamado inteiro e carimbo anterior à serialização. `app/chamados/tests/test_chamado_interno_fatia2.py:170-182`, `app/api/views.py:1032`

**Vizinhos** — modificar intencionalmente a expectativa de leitura dos antigos e arquivados ausentes pelo aval B. Preservar os testes de juiz único, idempotência, ordenação, correção e teto de consultas. Adaptar o dublê AST da serialização para receber eventual novo acumulador. `app/docs/CORTES.md:2279`, `app/chamados/tests/test_c2_endpoints_janela.py:59-84`, `app/chamados/tests/test_porta_nota_do_fio.py:235-239`, `app/folha/tests/test_os6_botao_do_dia_c6.py:302-321`, `app/api/tests/test_rotulo_da_espera_no_app.py:261-320,437-450`, `app/ponto/tests/test_contract_no_batida_date.py:149-152`

**App 34/iPhone** — ambos leem chaves antigas de `/api/me/`, mediante os dois kernels. Qual porta de Chamados cada aparelho efetivamente chama e seu percurso físico até Arquivados estão [nao verificado]. Existe a ponte autenticada até Meu Atendimento, cujo destino já é entregue pelo painel 35. A correção do GET v2 beneficia qualquer cliente que o consuma sem exigir atualização. O número e sua supressão legada pertencem ao passo 4. `app/docs/CORTES.md:1812,1906-1913,2279`, `app/api/views.py:323-327,368-383,2997-3023`, `app/api/views_core.py:309-313,354-367`, `app/core/views.py:1241-1276`, `app/api/painel_do_app.py:49-50`

Leitura somente. Execução dos REDs, aplicativos e produção [nao verificado].

## 27/12 19:23 · sessao 30a11838264a · - · - · origem=Ronald (tmux)

Censo A1–A3, A8 e A10 concluído em leitura, com referências e decisões técnicas encaminhadas à sessão principal. Nenhum arquivo foi alterado.

Achados que merecem atenção especial:

- A leitura da HE deve consultar a medição atual, inclusive quando o retrato nasce depois da publicação. `app/ponto/services/he_pendente_lavrado.py:313-346`
- Uma pessoa pode ter HE do mesmo dia em dois retratos legítimos. A chave visual atual colapsa essas identidades. `app/chamados/services/resolver.py:80,284`, `app/chamados/tests/test_reconstruir_lista_resolver.py:491-510`
- A referência e o instante da resposta permitem recuperar texto histórico pelo leitor composto. Recusas empatadas no instante exigem retorno coerente à leitura viva quando a resposta histórica não puder ser recuperada. `app/chamados/models.py:5031-5071,5157-5171`
- O marcador de paginação deve incorporar a origem da leitura. Uma mudança de origem invalida o marcador e reinicia a sequência. `app/chamados/views_resolver.py:86-107,253-267`
- Existe molde para recortar o retrato HE antes de enriquecê-lo, aproveitável na sobreposição das pessoas pendentes. `app/chamados/services/resolver_he.py:20-37`
- O custo resultante para 1, 5 e 20 pessoas pendentes permanece [nao verificado].

## 27/12 19:23 · sessao 7e76127df0b5 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: completar dossie da F4 | onde: .claude/skills/fila-e-dossie/SKILL.md:32
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | 8 verde | vez verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma contradição demonstrada entre o aval e as regras vigentes examinadas.

**OBSERVACAO**

1. **Itens (1) e (3).** A LEI-AKITA 2 exige a mesma autoridade. A tabela já nasce da fonte comum `montar_casos`, e a gaveta consulta os mesmos juízes. A leitura ao vivo é compatível com essa lei. Preservar também o filtro universal e o recorte de permissões. CLAUDE.md:14-16; app/chamados/services/lista_resolver_lavrada.py:83-97; app/chamados/services/resolver.py:266-285; app/docs/LEIS-UI.md:68.

2. **Item (2).** O cron cabe no papel `lavra`, já atribuído ao `lavrar_placar_situacional`. A tabela é projeção reconstruível. O contrato de cinco linhas do rito atende à exigência, complementado pela idempotência, declaração do papel e medida da grade. .claude/skills/crons-e-tabuleiro/SKILL.md:14,31; .claude/skills/fila-e-dossie/SKILL.md:36; app/config/crons.py:426,2414.

3. **Itens (2) e (4).** O escritor já tem trava exclusiva e fotografia `REPEATABLE READ`. Hoje atualiza todas as linhas existentes e devolve `CommandError` quando ocupado. A entrega deve ajustar ambos os comportamentos e confirmar somente os avisos enxergados pela fotografia. app/chamados/services/lista_resolver_lavrada.py:183-200,217-249; app/chamados/management/commands/reconstruir_lista_resolver.py:21-26.

4. **Item (4) e Proibido.** Nem toda decisão passa por `chamados/`. O censo encontrou:
   - Perguntas, GPS e exceção passam pela transação de `chamados/views_resolver.py:405-413`; HE avulsa e coletiva têm transações próprias em `app/chamados/services/resolver_he.py:114,142`.
   - Folga de limbo e régua passam por `app/chamados/views.py:458-482`.
   - Aprovar e rejeitar ausência postam diretamente em `ponto/`. app/chamados/services/resolver_caso.py:252-256; app/ponto/views.py:2801,2902.
   - Resolver o dia, decidir justificativa e confirmar ou desfazer troca também alcançam portas de `ponto/`. app/templates/ponto/partials/_veredito_dia.html:15,47; app/ponto/services/veredito_celula.py:353-387; app/ponto/views_troca_de_plantao.py:92-132.
   - Há encaixe técnico sem editar `ponto/` ou `folha/`: observadores transacionais em `chamados/signals.py`, já carregado pelo aplicativo. Ausência, justificativa e célula têm gravações observáveis dentro do ato. app/chamados/apps.py:8-10; app/ponto/services/ausencia.py:1198; app/ponto/services/justificativa.py:446,791; app/ponto/portas/celula.py:805,1786.
   - O consumidor atual da ausência roda após o commit e, sozinho, seria insuficiente. O dossiê precisa fechar a cobertura dos observadores, dos atos coletivos e do sinal de falha antes de liberar o construtor. app/ponto/signals.py:289-311; CLAUDE.md:25.

5. **Item (5).** As medidas fornecidas sustentam deixar a reconstrução fora da espera do clique. O critério de duração da decisão continua obrigatório. x_1_aval.txt:10.

6. **Item (6).** São 377 ocorrências de divergência entre o marco cobrado e o marco da ATA. A função registra a discordância e conserva a precedência do primeiro. São 54.288 registros por dia em 144 voltas. A correção da medida amplia o trabalho, sem mudar o aval. Preservar erro novo e observar a L-062 caso haja silenciamento. x_7_rito_da_sessao.txt:12; app/chamados/services/materializacao.py:596-605; app/docs/LEIS.md:98.

7. **Item (7).** A prova corresponde à troca de leitura de uma projeção. A conferência da resposta recusada durante a abertura permanece expressamente incluída. app/docs/BACKLOG.md:3059; x_1_aval.txt:12.

8. **Item (8) e Pronto — condição herdada.** Permanece a prova com **5.000 pessoas e 46 mil casos sintéticos**, em passo próprio da pista, incluindo abertura, Ver todos, filtro e página seguinte. O aval emenda as 24 comparações, mas conserva expressamente o restante. Incluir essa medição no rito e no Pronto. app/docs/CORTES.md:2491,2501; x_1_aval.txt:5,13. Os 31 atos e os adicionais continuam pertencendo à F3. app/docs/CORTES.md:2550.

9. **QUEM E COMO e VEZ.** O rito contempla dossiê, RED, mutantes, Opus no cron, inteira certificada, leitura final e pouso. A dependência da F3 e as 24 comparações registradas no BACKLOG estão expressamente emendadas. CLAUDE.md:175-178,333-337; app/docs/BACKLOG.md:3062; x_7_rito_da_sessao.txt:2-11. Mantém-se o exame de arquivos em comum no dossiê. .claude/skills/fila-e-dossie/SKILL.md:34.

10. **Pronto.** As três voltas efetivas satisfazem a exigência de primeiro efeito real do cron, desde que registradas com arquivo e hora. .claude/skills/raias-e-pouso/SKILL.md:68-72.

**NAO VERIFICADO**

- Contrato original `contrato_lista/r.md` e `contrato_lotes.md`, herdados por x_3. Eventuais condições adicionais nesses documentos [nao verificado].
- Registro dos avais das 16:45, 17:40 e 18:00 no CORTES.md, estado do c10 e fechamento efetivo da janela do registro [nao verificado].
- Números de produção, capacidade da grade e cobertura integral dos avisos transacionais dependem das medidas e provas da sessão [nao verificado].

## 27/12 19:22 · sessao c3ea3248041b · - · - · origem=Ronald (tmux)

- P-5 deve conservar a emissão de `sem_celula` pelo `_retem`, dentro de `_dias_sem_decisao`, acrescentando a saída efetivada e passada antes do descarte por ausência de vínculo. O retentor de ativos mantém a regra atual. `app/folha/export.py:1394-1419,1444-1500`.
- Preservar os imports locais existentes dos dois leitores. Mover `esta_desligado` diretamente para o topo quebraria o mutante que substitui a função no módulo de origem. Um import do módulo no topo, consultado pelo novo ramo, preserva o mutante e o selo AST. `app/folha/tests/test_lei_desligado_nao_trava.py:202-227`, `app/colaboradores/services/desligamento.py:28-42`.
- O selo AST exige chamada única do produtor, retorno direto, códigos exatos e ausência de emissão paralela. `app/folha/tests/test_retrato_por_que_por_dia.py:949-984,1088-1105,1207-1227`.
- B1c contém um teste cujo esperado muda pela P-5. O informativo do efetivado passa a incluir a saída sem célula além da pendência anterior. `app/folha/tests/test_rescisao_txt.py:19-23,349-361`.
- Guardas de custo e pureza incluem `app/folha/tests/test_rescisao.py:841-879`, `app/folha/tests/test_export_vigente.py:85-97`, `app/folha/tests/test_he_retem_so_o_colab.py:553-579`, `app/folha/tests/test_gestao_folha.py:347-375`, `app/folha/tests/test_rescisao_txt.py:363-381`, `app/folha/tests/test_retrato_folha_quadros.py:1477-1485`, `app/folha/tests/test_retrato_por_que_por_dia.py:1464-1565`.
- K10 conserva duas consultas individuais ou em lote e prioridade da fonte TXT. `app/folha/tests/test_competencia_ja_paga.py:103-148,281-340`. Foto da lista mensal e selo AST dos dois escritores em `app/folha/tests/test_lista_do_mensal.py:231-271`.
- Guardas de fonte adicionais em `app/core/tests/test_selo_leitores_de_desligamento.py:183-216`, `app/core/tests/test_selo_bolha_nao_importa.py:27-44`, `app/ponto/tests/test_contract_no_batida_date.py:419-435`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:7-35`, `app/core/tests/test_medida_turno_do_par.py:528-572`, `app/folha/tests/test_e4_parte5_dinheiro.py:116-140`, `app/folha/tests/_inventario_c3_mutantes.py:98-165,237-281`.
- A catraca de medição permite deslocamento de linhas se identidade e quantidade de ocorrências permanecem iguais. `app/core/tests/test_medida_turno_do_par.py:558-572`. Outros testes com offsets literais específicos de `export.py` [nao verificado].
- Execução da suíte e contagem real de consultas [nao verificado]. [nao verificado]

## 27/12 19:20 · sessao 6ac1c8de7dd4 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 18015247e5ecd22d23f2297ad891266997065820 | proximo: corrigir passo 2 | onde: app/chamados/views.py:248

**Bloqueios**

1. O titular que também é gestor consegue abrir seus próprios Arquivados, mas a condição `not gestor` impede o carimbo. A conversa permanece não lida. Viola a entrega obrigatória pelo PRINCIPIO (CLAUDE.md:167; app/chamados/views_arquivar.py:205; app/chamados/views.py:248).
   - RED necessário: titular gestor abre uma mensagem humana pelo link de sua própria gaveta e o carimbo continua nulo. Ampliar app/chamados/tests/test_chamado_interno_colab.py:437.

2. A abertura de uma solicitação com sucesso no GLPI redireciona para o detalhe local, que exige ticket nulo e responde 404. Bug preexistente no caminho da fatia (CLAUDE.md:167; app/chamados/services/abertura.py:117; app/chamados/views.py:220,395).
   - RED necessário: seguir o redirecionamento em `test_glpi_ok_carimba_ticket` e exigir detalhe 200 com a conversa correta (app/chamados/tests/test_abrir_chamado_caracterizacao.py:115).

**Demais verificações**

- Titular comum: detalhe local e GLPI, inclusive encerrados, carimbam somente IDs materializados após renderização bem-sucedida. Mensagem concorrente permanece não lida (app/chamados/views.py:248,289,576).
- Outro titular recebe 404. Gestor e admin conservam a consulta administrativa sem carimbo novo (app/chamados/views.py:260,269,395).
- Casca e notificação conduzem à lista de atendimento. A abertura efetiva nos binários antigos e a exibição física da resposta estão [nao verificado]. (app/api/painel_do_app.py:50; app/chamados/services/acoes_chamado.py:366).
- Colisão PK/ticket: links da gaveta distinguem as rotas, e formulário e retorno do comentário usam o ticket correto (app/templates/chamados/partials/_meus_arquivados.html:29; app/templates/chamados/detalhe.html:131; app/chamados/views.py:338).
- Gaveta e contador compartilham o universo autorizado. Ainda existem `VIVOS`, contagem própria das abas e marcadores pelo predicado antigo (app/chamados/views_arquivar.py:207; app/chamados/services/pergunta_no_app.py:146; app/chamados/views.py:691).
- GET nativo ainda carimba mensagens ausentes da resposta. A porta unitária também aceita GET, e `chamLidos` permanece ativo. Pendências dos passos seguintes (app/api/views.py:1032,1114; app/chamados/views.py:1239; app/templates/chamados/meu_atendimento.html:164).

**RED**

Por inspeção, os novos testes falhariam no código anterior pelos motivos esperados: link incorreto, precedência do PK, action incorreta, ausência de mensagens locais e ausência de carimbo (app/chamados/tests/test_chamado_interno_colab.py:282,303,323,344,361,398). Execução independente [nao verificado].

**Fila 1 — ESMERIL**

- Arquivados administrativo conserva link local para chamados com ticket, sujeito ao mesmo 404 preexistente (app/templates/chamados/partials/_busca_arquivados.html:43; app/chamados/views.py:395).

Identidade Git da cópia e efeitos em produção [nao verificado].

## 27/12 19:20 · sessao 073bf9bacca7 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · leitura · origem=Code

RESUMO: achado | proximo: corrigir o transporte do vermelho no runner | onde: app/core/runner_quarentena.py:104

## 1. ENTRADA-DE-OBRA — ABRE

1. **Já faz?** Não. O runner delega a execução ao Django e as três falhas raspadas interromperam o transporte do resultado. É defeito da ferramenta de teste. `app/core/runner_quarentena.py:101-107`
2. **Quanto custa?** 13m24s + 12m39s + 13m00s = **39m03s perdidos**, além das repetições na pista3. Duração destas e impacto em produção [nao verificado]. `x_1_quedas.txt`, trechos c7, c9 e inteira_reg9.
3. **Cabe em saída existente?** Sim, no relatório normal do runner e nas portas de espera e encerramento existentes. A classificação de teste vermelho já existe. `bin/suite.sh:799-805`
4. **Depende de obra viva?** As três obras são consumidoras da ferramenta. A cura pode ficar no runner, no driver comum e na sonda da gaveta. Não há dependência de juiz de negócio identificada. Sobreposição efetiva dos arquivos nas cópias em construção [nao verificado]. `app/docs/BACKLOG.md:3062,3075,3081`
5. **Teto proposto:** um pouso, duas voltas, três curas delimitadas aos itens 2, 3 e 4. `CLAUDE.md:277-283` [nao verificado]

## 2. O resultado que não se envia

**O MagicMock nasce no próprio teste.** `CenaDaDecisao.setUp()` guarda `self.push = self.enterContext(patch(PUSH))`. A sonda herda essa classe e executa `self.subTest(casca=casca)`. O subteste transporta a referência ao teste que contém o mock. `app/chamados/tests/test_resolver_decide.py:33-37` e `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68,86`

A porta apenas recebe o teste. O traceback já tem tratamento próprio por `tblib`. `app/core/tests/navegador_com_portas.py:44-51` e `app/core/tests/test_contract_tblib_no_paralelo.py:35-49`

### Alcance da mesma combinação de mock e subTest

| Arquivo | Métodos candidatos |
|---|---:|
| `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:86,125,172,204,271` | 4 |
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py:127,145,156,163` | 3 |
| `app/core/tests/test_smoke_resolver_portas.py:840,926,932` | 3 |
| `app/core/tests/test_smoke_resolver_lista.py:333,385` | 2 |
| `app/chamados/tests/test_resolver_decide.py:109,172,237,338,459,572,896,1015,1120,1135,1179,1205,1218` | 13 |
| `app/chamados/tests/test_resolver_lista.py:112,172,193,218` | 4 |
| `app/chamados/tests/test_resolver_atos.py:80,214,230,254,487,520,534,587` | 8 |
| `app/chamados/tests/test_resolver_lista_autoridades.py:93,268` | 2 |
| **Total** | **39** |

São 39 candidatos da mesma família, sendo 12 smokes. O total de outras famílias vulneráveis e a ocorrência efetiva de falhas nesses 39 métodos são [nao verificado].

**O runner pode preservar o vermelho.** A proposta é transportar a falha por índice do teste, descrição do subteste e informação serializável da exceção. Assim a saída pode concluir com `FAIL/ERROR`, `Ran`, `FAILED` e rc 1, que a pista já reconhece. A implementação interna do resultado remoto do Django está [nao verificado]. `app/core/runner_quarentena.py:101-107` e `bin/suite.sh:799-805`

## 3. Os três segundos

A sonda aguarda uma **nova seção da mesma pessoa e do mesmo caso, com o aviso visível “Dia resolvido”**. Em seguida, exige calendário novo e ausência de pedidos HTMX pendentes. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:153-168`

Nesse intervalo:

- O servidor executa o veredito, reconcilia o dia e responde 204. `app/ponto/views.py:3633-3673`
- A Resolver relê os casos, o dia e a escala, renderizando a gaveta. `app/chamados/views_resolver.py:304-369`
- A nova seção dispara `contexto-volta:conteudo`, apresenta o aviso e carrega o calendário por HTMX. `app/templates/chamados/partials/_js_resolver.html:466-501` e `app/templates/chamados/partials/_resolver_pessoa.html:157-161`

**O sinal de conclusão já existe.** A identidade da nova seção e o aviso visível encerram a etapa. A casa já possui espera por predicado semântico com orçamento global de 110s, dentro dos 120s do processo, incluindo testes de resposta após quatro segundos e etapa que nunca termina. `app/core/tests/test_smoke_resolver_portas.py:51-61,85-94,119-143`

Os dois anexos mostram POST 204 e GETs 200 posteriores. O tempo individual das requisições e o instante da atualização do DOM são [nao verificado].

### Censo — sete sondas com teto curto de 10 ms por volta

- 300 — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:44`
- 300 — `app/core/tests/test_smoke_resolver.py:128`
- 200 — `app/core/tests/test_smoke_gaveta_do_posto.py:60`
- 200 — `app/core/tests/test_smoke_supervisao_campo.py:69`
- 150 — `app/core/tests/test_smoke_painel_campo.py:43`
- 200 — `app/chamados/tests/test_atalho_he_na_central.py:605`
- 200, recursivo — `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:344`

Duas variantes de 50 × 20 ms aparecem em `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:64` e `app/escala/tests/test_smoke_clique_wizard_preview.py:89`.

## 4. O zumbi

O driver publica o veredito, manda SIGTERM ao Chromium e encerra o Node sem aguardar a saída do navegador. O Python aplica SIGKILL ao grupo e espera até cinco segundos pelo encerramento. `app/core/tests/smoke_feriado_chromium.js:56-71` e `app/core/tests/smoke_processo.py:16,65-127`

A terceira queda demonstra que a leitura encontrou um líder em Z com mais de uma thread, condição explícita para incluí-lo entre os vivos. `app/core/tests/smoke_processo.py:92-110`

O mecanismo possível é o líder morrer antes das demais threads, com alguma delas ainda terminando ou retida em espera não interrompível no kernel. Qual dessas situações ocorreu e por que excedeu cinco segundos [nao verificado].

A distinção exige observar os estados e o progresso das threads individuais. A guarda atual descarta o zumbi solitário e mantém vermelho o líder Z com outra thread viva, deliberadamente. `app/core/tests/test_smoke_processo_prazo.py:245-284`

## 5. CURA — em ordem

1. **Transporte:** corrigir o resultado remoto para associar a falha serializável ao teste e ao subteste. `app/core/runner_quarentena.py:104`
2. **RED:** mock em atributo do teste, subteste deliberadamente falho e vizinho verde, exigindo execução paralela completa, identificação da falha e rc 1. `app/core/tests/test_contract_tblib_no_paralelo.py:35-49`
3. **Espera:** reutilizar o orçamento global e o predicado de conclusão da gaveta. `app/core/tests/test_smoke_resolver_portas.py:51-94`
4. **RED:** relógio controlado, resposta retida além de três segundos e liberada com DOM correto. Uma resposta nunca liberada deve vencer o prazo em vermelho. `app/core/tests/navegador_com_portas.py:139-176`
5. **Encerramento:** aguardar a confirmação de saída do Chromium no driver, dentro do orçamento existente, preservando a limpeza forçada do grupo. `app/core/tests/smoke_feriado_chromium.js:56-71`
6. **RED:** controlar o evento `exit` do filho e exigir que o Node o aguarde. Preservar o vermelho para descendente resistente e Z multithread persistente. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:511-543` e `app/core/tests/test_smoke_processo_prazo.py:272-284`
7. **Guarda comum:** preservar os vermelhos de tela travada, resposta incorreta, carga duplicada, erro de console e grupo ainda vivo. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:98-113` e `app/core/tests/smoke_processo.py:113-127`

Os REDs propostos ainda não foram executados. Resultado [nao verificado].

## 27/12 19:19 · sessao 552966365b5f · - · - · origem=Ronald (tmux)

A trava cabe na ordem existente. Para a emissão ou correção, no `atomic` do chamador:

1. Enumerar todas as empresas do grupo, inclusive inativas, e chamar `travar_entrega` por PK crescente. A participação mensal atravessa empresas e seus escritores já usam essa trava. `app/folha/export.py:601-621`, `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70`, `app/folha/services/competencia_paga.py:93-137`.
2. Chamar `PerguntaDisputa.trava_na_ordem(colaborador_id)`, travando somente o colaborador. Todas as empresas precedem o primeiro colaborador. `app/chamados/models.py:3246-3256,3300-3313`, `app/folha/export.py:632-667`.
3. Reler cadastro, listas, vigência, marca externa, episódio, momento e montagem. A edição cadastral e a transferência formal usam a trava do colaborador pela porta `salvar_inteiro`. `app/colaboradores/views.py:1553-1584,1632-1652`, `app/colaboradores/services/colaborador.py:72-90,152-162`.
4. Se o conjunto de empresas cresceu ou alguma desapareceu, recusar e repetir a transação inteira. A criação de empresa não usa trava global de catálogo. Há precedente de recusa quando aparece empresa sem trava depois da aquisição do colaborador. `app/colaboradores/services/estrutura.py:17-26`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.
5. O veredito da tela usa leitura simples. O B1d entrega a função de trava reutilizável pelo escritor B1e, mantendo a releitura e futura persistência na mesma transação. `app/folha/models.py:270-289`, `app/folha/export.py:601-621`, x_1 e x_3.

A ordenação deve ser testada com duas empresas, inclusive uma inativa, e o colaborador. Plantar aquisição apenas da empresa atual, inversão Empresa/Colaborador e veredito calculado antes das travas. Os precedentes de concorrência e ordem estão em `app/chamados/tests/test_e4c_f5_c4_red.py:1104-1202` e `app/folha/tests/test_competencia_ja_paga.py:394-411`. A catraca AST de trava única está em `app/chamados/tests/test_e1_v7_catracas.py:387-396`.

`ExportacaoDominio.invalidar` não adquire a trava por si. O chamador de produção localizado é o comando de regeneração que já tem a empresa travada. `app/folha/models.py:182-201`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,136`. Escritores fora dos caminhos normais [nao verificado].

A lei escrita responde. A exceção específica da rescisão ao DINHEIRO item 3 está em `app/docs/CORTES.md:2215-2216`, enquanto a regra geral está em `.claude/skills/dinheiro-e-exportacao/SKILL.md:43-48`. A identidade e o fuso são L-080, o juiz único L-002 e a proteção do gravado L-113. `app/docs/LEIS.md:109,60,160-161`. `CLAUDE.md:194-207` estabelece que a definição técnica de encaixe não é pergunta de lei.

Nenhuma alteração, execução de teste ou concorrência real conferida. [nao verificado] [nao verificado]

## 27/12 19:19 · sessao ae780e0a5a08 · - · - · origem=Ronald (tmux)

### Autoridades existentes

- Mensal vigente: `competencia_entregue(..., registro=True)` (K6) devolve o registro válido. A eleição por `anotar_vigencia` e `so_vigentes` resolve empate por `(gerado_em, pk)` e não reativa o anterior se o último foi invalidado. `app/folha/export.py:670-708`, `app/folha/models.py:293-330`.
- Participação histórica: `ExportacaoDominioParticipante` guarda a identidade pelo cadastro, incluindo quem entrou sem linhas. O serviço novo consulta todas as empresas da competência, por `colaborador_id`. `app/folha/models.py:233-258`.
- Legado: `lista_participantes_em` nulo significa lista desconhecida. Carimbo preenchido, inclusive lista vazia, permite afirmar ausência naquela versão. Regenerar resolve a participação comprovada no vigente, preservando a dúvida relativa aos outros arquivos legados. `app/folha/models.py:134-142,233-245`, `app/folha/tests/test_rescisao_esquema.py:117-134`.
- Marca externa: consultar `CompetenciaPagaForaDoSistema` ativa diretamente, pois K10 escolhe a fonte TXT antes da marca externa. Primeira geração barrada, correção própria permitida salvo participação vigente. `app/folha/services/competencia_paga.py:23-63`, `app/folha/models.py:78-103`, `app/docs/LEIS.md:763`.
- Transferência: `HistoricoVinculo`, no intervalo aplicável, com `motivo='transferencia'` e o marcador existente `[CNPJ mudou: ...]`. Uma transferência entre postos da mesma empresa também grava esse motivo, portanto somente o motivo não prova mudança de empresa. `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652`, `app/colaboradores/services/historico_vinculo.py:20-27`, `app/colaboradores/tests/test_colab_views_s109.py:152-188`.
- Competência anterior: `janela_anterior` (K5) e `sai_pela_rescisao` (H12). Ausência permite a via mensal, participação vigente identifica o arquivo e marca externa informa pagamento. A data de início continua sendo comparada à data da saída. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,988-1006`, `app/docs/LEIS.md:763`.
- Rescisão prévia própria: `ExportacaoRescisaoParticipante` pelo par `(colaborador, data_demissao)`, vigente quando `substituido_por` é nulo, com o arquivo guardado e autoria acessíveis pela FK. Histórico de PDF é outro acervo. `app/folha/models.py:261-289`, `app/folha/services/rescisao.py:56-70`.

### Achado da data de início

O campo aprovado para o cadastro da empresa ainda não existe na classe `Empresa`. O único `DateField` dela é `janela_he_desde`. `app/colaboradores/models.py:40-175`. A integração do Domínio também não contém essa data. `app/folha/models.py:336-347`.

Com `app/colaboradores/` fora do lote, a proposta é o B1d receber explicitamente a data do cadastro como parâmetro, sem valor padrão, recusar nulo ou posterior à demissão antes das demais regras e deixar sua integração ao campo persistido como dependência para o B1e. A integração ao cadastro está [nao verificado]. A lei de cadastro exige que esse campo seja efetivamente criado, com nome e leitor. `app/docs/LEIS.md:64`.

O contrato resolve as perguntas de lei. L-002 preserva fonte única, L-006 exige cadastro, L-080 preserva identidade por pessoa, L-095 dá a autoridade do dinheiro lavrado, L-097 rege HE, L-110 exige esperado pela regra e L-117 reserva lei nova ao corte literal. `app/docs/LEIS.md:60,64,109,115,117,138,140,762-764`. Nenhum juiz novo é necessário. `app/core/juizes.py:339-367`.

## 27/12 19:19 · sessao 02aedd5d52cd · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | commit fd04bd56efcac591da8713e0a381a5a25ce97cde | proximo: devolver ao Ronald pelo x_1 | onde: app/templates/core/partials/_supervisores_script.html:767

## BLOQUEIOS

**B7 — A nova releitura pode desmanchar a escolha do dia.** Regressão desta volta, bloqueante pelo `CLAUDE.md:166-174`.

- Pela porta real: transferir um posto → fechar enquanto o POST demora → abrir pela última atividade → escolher ontem → terminar a transferência enquanto a leitura de ontem está pendente. `_gaveta_posto_script.html:171-188`; `_supervisores_script.html:414-416,750-767`.
- A releitura automática pede o dia anterior do campo (`defaultValue`), incrementa `serieAtividade` e invalida a escolha do usuário. A resposta substitui a seção e o endereço do PDF. `_supervisores_script.html:722-737,767`; `_painel_campo_dia.html:8-13`.
- RED proposto: ampliar `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, modo `linha`, prendendo a leitura de ontem e cobrando sua permanência após liberar a transferência. Falharia nesta versão pela sequência acima, execução [nao verificado]. `test_smoke_supervisao_campo.py:1056-1154`.
- Mesma classe de B3, duas releituras concorrentes disputando o conteúdo vigente. `_supervisores_script.html:723-737,762-767`.

## FILA

1. Permanecem o aviso de falha recuperado pelo retorno e a omissão dos nomes dos postos mudados. `_supervisores_script.html:221,574,597-598`.
2. Permanece a perda do Desfazer válido quando falha uma releitura isolada da página. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1.** A cura alcança a abertura pela última atividade, inclusive durante o carregamento. O comportamento depende da origem registrada. `_supervisores_script.html:607-610,758-775`.

| Origem | Transferência termina antes | Durante a abertura | Depois da abertura |
|---|---|---|---|
| Nome ou carga da linha | GET novo | Pode conservar fotografia antiga | Só página relida |
| Dia a dia | GET novo | Releitura parcial pendente | Releitura parcial, com B7 |
| Nome em Postos | GET novo | Pode conservar fotografia antiga | Só página relida |
| Retorno pelo posto | GET novo | Depende da origem conservada | Depende da origem conservada |
| Histórico ou seu detalhe | GET novo | Releitura pendente | Releitura parcial |

`_supervisores_script.html:412-416,593-610,668-674,758-791`; `_gaveta_posto_script.html:13-23,188,289-295`.
As fotografias antigas das demais origens permanecem no caso raro aceito em x_3. A atividade também pode ficar antiga nelas. `_supervisor_gaveta.html:30-33`; `_supervisores_script.html:762`.

**2.** `guardarFoco` produz o seletor da linha pelo primeiro atributo `data-*`; `ondeEstaOFoco` produz os seletores dos postos. Apenas o botão da última atividade termina em ` [data-dia-a-dia]`. O foco é explicitamente colocado no gatilho. `_supervisores_script.html:78-87,314-335,607-609`; `_supervisores_linha.html:14`.

**3.** B3 retorna na concorrência descrita em B7. Permanecem as proteções de identidade, trava, Desfazer vencido, foco e nomes mudados relativas às leituras anteriores. `_supervisores_script.html:197-233,265,580-585,616-637,726`. Definição original de B1 e B2 [nao verificado].

**4.** As expectativas corrigidas conferem: dois quadros, três postos com supervisor e rota parcial da atividade. As demais cobranças e a comparação integral dos pedidos permanecem. `test_supervisao_campo.py:261-298`; `test_smoke_supervisao_campo.py:523-525,577,1145-1154,1763-1785`. Enter/Espaço e a espera limitada por animações corrigem o acionamento real. A espera ainda exige alvo atingível e resultado funcional. `test_smoke_supervisao_campo.py:71-77,124,892-945`. A prova instrumental fornecida em x_7 sustenta essa correção, sem certificação independente [nao verificado].

**5.** Confere pelos anexos x_3 e x_6: produto 15 + 1 = **16/40**, testes 73 + 6 = **79/160**. Diff acumulado independente [nao verificado]. [nao verificado]

**6.** Os dois itens seguem fila, sem agravamento identificado nesta volta. `_supervisores_script.html:140-148,221,574,597-598,785-790`.

## NAO VERIFICADO

Execução do RED de B7, certificação dos mutantes, HEAD independente, logs da pista e ocorrência em produção [nao verificado].

_7614 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
