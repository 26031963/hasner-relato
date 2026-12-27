# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 10:38** · publicado em **27/12/2026 10:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 10:38 · sessao cb7c6e8aa092 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e declarar a casa do comando | onde: app/chamados/services/lista_resolver_lavrada.py:421

## Entrega — bloco 1 de 4

Implementação na cópia solicitada, sobre `e87dda4bc4bf844c51328bfc20bf11da1d117cf1`.

### Decisões

- **D-1** — Emissão, falha, consumo e retenção na porta proprietária das duas entidades. `app/core/portas.py:249-250`, `app/chamados/services/lista_resolver_lavrada.py:321`.
- **D-2** — Cinco novos escopos, referências escalares e restrições correspondentes. `app/chamados/models.py:5748,5816`.
- **D-3** — Horizonte do relógio, sequência, última comparação observada e registro agregado reservados para o B4. `app/chamados/models.py:5768-5804`.
- **D-4** — UUID fornecido pelo chamador, INSERT idempotente, dois savepoints e registro das duas possíveis falhas. `app/chamados/services/lista_resolver_lavrada.py:321-346`.
- **D-5** — Produtor independente da advisory, da montagem e de callbacks pós-commit. `app/chamados/services/lista_resolver_lavrada.py:321-346`.
- **D-6** — Fotografia `REPEATABLE READ`, relógio recebido e invalidação do catálogo nas duas extremidades. `app/chamados/services/lista_resolver_lavrada.py:240-252`.
- **D-7** — Seleções de 500 avisos, agrupamento de identidades e orçamento de 45 segundos, com timeout SQL e guarda antes do commit. Duração efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:26-29,430-446`.
- **D-8** — Tentativa contabilizada após rollback da publicação. Ocorrências anteriormente falhas passam a ser selecionadas individualmente, atingindo estado de falha na quinta tentativa. `app/chamados/services/lista_resolver_lavrada.py:401-414`.
- **D-9** — Retenção de sete dias pela data de confirmação. `app/chamados/services/lista_resolver_lavrada.py:416-418`.
- **D-10** — Censo dos escritores, prova de idempotência, matriz estrutural e inventário pessoal atualizados. `app/core/tests/test_contract_escritores_estado.py:28-38`, `app/chamados/tests/test_porta_chamado_e3.py:44`, `app/core/contratos_estruturais.py:505-510`, `bin/sombra_regras_pessoais.py:187-192`.
- **D-11** — Reutilização da trava, fechamento dos alcances, fonte, comparação, persistência e controle da F2. `app/chamados/services/lista_resolver_lavrada.py:33,66,255-277`.
- **D-12** — Confirmação exclusivamente dos IDs selecionados, dentro da mesma transação da publicação. `app/chamados/services/lista_resolver_lavrada.py:433-446`.
- **D-13** — Limite inicial de **500 pessoas** após fechamento dos alcances. Corresponde a até dez lotes de 50 pessoas da fonte e acompanha o limite inicial de avisos. Acima disso, ou no escopo frota, usa-se a publicação integral. Vazão [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:25-28,358,398`.
- **D-14** — Comando manual, simulação padrão e aplicação por `--apply`. `app/chamados/management/commands/consumir_avisos_resolver.py:11-26`.

## RED-CERTO

Os doze REDs estão escritos. A BASE carece das portas de emissão e consumo, portanto sua ausência impede alcançar as asserções comportamentais. Execução efetiva do RED na BASE [nao verificado].

| RED | Asserção esperada | Teste | [nao verificado]
|---|---|---|
| R-1 | Três emissões, duas identidades UUID. | `app/chamados/tests/test_porta_chamado_e3.py:44` |
| R-2 | Aviso presente dentro da transação. Fato e aviso ausentes após rollback. | `app/chamados/tests/test_avisos_resolver.py:52` |
| R-3 | Fato confirmado e aviso em `falha`. | `app/chamados/tests/test_avisos_resolver.py:69` |
| R-4 | Fato confirmado, duas operações registradas com SQLSTATE `22012`. | `app/chamados/tests/test_avisos_resolver.py:77` |
| R-5 | Uma chamada à fonte, três UUIDs confirmados e repetição idempotente. | `app/chamados/tests/test_avisos_resolver.py:87` |
| R-6 | Primeiro aviso confirmado. Excedente da seleção e aviso concorrente pendentes. | `app/chamados/tests/test_avisos_resolver.py:104` |
| R-7 | Retorno de ocupação na conexão reaproveitada e na concorrente. Aviso pendente. | `app/chamados/tests/test_avisos_resolver.py:128` |
| R-8 | Fotografia anterior íntegra, tentativa contabilizada e publicação correta no retry. | `app/chamados/tests/test_avisos_resolver.py:135` |
| R-9 | Ocorrência problemática em falha após cinco tentativas. Saudável confirmada. | `app/chamados/tests/test_avisos_resolver.py:160` |
| R-10 | Confirmação antiga excluída. Confirmação recente, falha, pendente e controle preservados. | `app/chamados/tests/test_avisos_resolver.py:176` |
| R-11 | Publicação no segundo schema enquanto o primeiro mantém sua trava e sua fotografia. | `app/chamados/tests/test_avisos_resolver.py:191` |
| R-12 | Catálogo atualizado dentro da nova fotografia e cache invalidado ao sair. | `app/chamados/tests/test_avisos_resolver.py:228` |

## Defeitos a plantar pelo Code

| RED | Trecho atual → mutação proposta |
|---|---|
| R-1 | `chave_evento=chave_evento` → `chave_evento=uuid4()`, importando `uuid4`. `app/chamados/services/lista_resolver_lavrada.py:325` |
| R-2 | `AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True)` → `transaction.on_commit(lambda: AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True))`. `app/chamados/services/lista_resolver_lavrada.py:333` |
| R-3 | Remover o primeiro `with transaction.atomic():` e desindentar o INSERT. Segundo mutante, substituir o segundo bloco de INSERT por `return`. `app/chamados/services/lista_resolver_lavrada.py:332-344` |
| R-4 | `registrar_engolido(__name__, 'sinal_aviso', causa, evento=chave_evento)` → `return`. `app/chamados/services/lista_resolver_lavrada.py:346` |
| R-5 | Substituir `pessoas = _pessoas_dos_avisos(avisos, agora)` e a publicação subsequente por um laço `for aviso in avisos:` que chama `_pessoas_dos_avisos([aviso], agora)` e publica a cada iteração. `app/chamados/services/lista_resolver_lavrada.py:439-441` |
| R-6 | `AvisoResolver.objects.filter(pk__in=ids).update(` → `AvisoResolver.objects.filter(colaborador_id__in=pessoas, aviso_estado='pendente').update(`. `app/chamados/services/lista_resolver_lavrada.py:443` |
| R-7 | No ramo `if not pegou:`, inserir antes de `return None` a atualização `AvisoResolver.objects.filter(aviso_estado='pendente').update(aviso_estado='confirmado', aviso_confirmado_em=agora)`. `app/chamados/services/lista_resolver_lavrada.py:428-429` |
| R-8 | Mover o bloco `if aplicar:` com a confirmação para antes de `_publicar_fotografia(agora=agora, pessoas=pessoas, integral=integral, aplicar=aplicar)`. O teste observa o estado dentro da publicação antes de provocar o rollback. `app/chamados/services/lista_resolver_lavrada.py:441-444` |
| R-9 | `return candidatos[:1]` → `return []`. `app/chamados/services/lista_resolver_lavrada.py:405` |
| R-10 | `aviso_confirmado_em__lte=agora - timedelta(days=7)` → `criado_em__lte=agora - timedelta(days=7)`. `app/chamados/services/lista_resolver_lavrada.py:418` |
| R-11 | `chave = (CHAVE_TRAVA_LISTA, cursor.fetchone()[0])` → `chave = (CHAVE_TRAVA_LISTA, 0)`. `app/chamados/services/lista_resolver_lavrada.py:38` |
| R-12 | Substituir `invalidar_cache()` por `pass`, separadamente na entrada e na saída da fotografia. `app/chamados/services/lista_resolver_lavrada.py:249-252` |

Provas adicionais para as restrições dos novos escopos, promoção para reconstrução integral e registro de comparação. `app/chamados/tests/test_avisos_resolver.py:248-270`.

**Queda efetiva dos mutantes [nao verificado].**

## Migration

DDL esperado para `chamados_avisoresolver`, por leitura de `app/chamados/migrations/0064_avisos_resolver.py:8-69`.

- `ALTER TABLE ... ALTER COLUMN escopo TYPE varchar(16)`.
- `ADD COLUMN` de três referências/sequências `bigint`, uma sequência adicional `bigint`, horizonte `timestamp with time zone` e resultado `jsonb`, todos anuláveis.
- Substituição das três restrições de identidade, escopo e erro.
- `CREATE UNIQUE INDEX aviso_resolver_comparacao` sobre `comparacao_sequencia`, condicionado ao estado `comparacao`.

A migration exige trava `ACCESS EXCLUSIVE` na tabela de avisos durante o DDL. A duração da trava e o SQL efetivamente emitido pelo Django estão [nao verificado].

## Contagem do diff

| Grupo | Adições | Remoções |
|---|---:|---:|
| Produção e declarações | 401 | 61 |
| Testes comportamentais | 280 | 0 | [nao verificado]
| **Total** | **681** | **61** |

Nove arquivos alterados ou criados. Contagem obtida por `git diff --numstat` e pelas linhas dos três arquivos novos.

## Achado para a sessão

O comando novo precisa de declaração pela sessão. O selo B6.1 exige que todo comando pertença à grade ou a `FORA_DE_PIPELINE`. A edição de `config/crons.py` está reservada à sessão pelo brief. `app/chamados/tests/test_contract_crons.py:238-246`, `app/config/crons.py:843`.

## Conferência e pendências

- AST dos nove arquivos conferida.
- Quatro restrições da migration conferidas contra as expressões do modelo.
- Censo estático P13 dos seis campos ativos e quatro reservados conferido. `app/core/tests/test_contract_escritores_estado.py:28-38`.
- A declaração automática de idempotência agora alcança o novo R-1. A vinculação automática conjunta das provas anteriores da F2 permanece na fila indicada pelo verificador. `app/core/contratos_estruturais.py:505-510`.
- Suíte, execução dos REDs, mutantes, migration, concorrência efetiva e desempenho [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:321, testemunha=app/chamados/services/resolver.py:121, RED=app/chamados/tests/test_avisos_resolver.py:52 e app/chamados/tests/test_porta_chamado_e3.py:44, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:255, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:24 · sessao 667e4a2f13b7 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite, seguido do verificador | onde: app/chamados/services/resolver.py:184

Construção da última volta entregue sobre o HEAD `5f53bd00a63bec7d20730e5b2726a2a9dee5e5e2`, dentro dos sete arquivos autorizados. Teto respeitado.

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | A partição recolhe os instantes pelo juiz existente, inclusive com vitalidade confirmada. `app/chamados/services/raiox.py:151-167` |
| D-2 | A composição usa o instante recolhido e exclui perguntas lidas sem resposta. `app/chamados/services/resolver.py:184-195` |
| D-3 | Lista e gaveta usam seus respectivos dicionários. `app/chamados/views_resolver.py:250-268`, `app/chamados/services/resolver.py:246-269` |
| D-4 | Espera limitada a zero dia. `app/chamados/services/resolver.py:232` |
| D-5 | Os três caminhos de continuação carregam os IDs seguintes na ordem capturada. `app/templates/chamados/partials/_js_resolver.html:291,323,488,711` |
| D-6 | A primeira pessoa restante, se estiver gravando, gera o aviso existente. `app/templates/chamados/partials/_js_resolver.html:343-352` |
| D-7 | O fim é apresentado quando nenhum ID seguinte permanece na lista. `app/templates/chamados/partials/_js_resolver.html:343-358` |
| D-8 | Testes de intercalação temporal, gaveta, meia-noite, compatibilidade e consultas. `app/chamados/tests/test_resolver_lista_autoridades.py:89,132` |
| D-9 | Teste das duas decisões pendentes nas duas cascas. `app/core/tests/test_smoke_resolver_lista.py:372` |
| D-10 | As duas leituras iniciais toleram ausência da lista. `app/templates/chamados/partials/_js_resolver.html:25,27` |

## REDs esperados na base

Previsão por leitura estática. Execução dos REDs [nao verificado].

| Caso | Asserção que deve cair |
|---|---|
| Primeira resposta antes da partição | Resolver deve mostrar `Sim`, instante da resposta e espera zero. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Primeira resposta seguida de recusa depois da partição | A mesma asserção deve preservar a resposta lida. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Recusa antes da partição | Cobrar deve mostrar traço, instante `None` e dois dias. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Primeira resposta na gaveta | A mesma asserção de Resolver, pela porta da gaveta. `app/chamados/tests/test_resolver_lista_autoridades.py:123-128` |
| Meia-noite | Deve mostrar a resposta com zero dia. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Créditos com `lidas` | A base carece do parâmetro. Na implementação, o dicionário e a igualdade dos retornos são cobrados explicitamente. `app/chamados/tests/test_resolver_lista_autoridades.py:146-151` |
| Duas decisões e falha da navegação | Deve abrir C com a mensagem do ato de A. `app/core/tests/test_smoke_resolver_lista.py:427` |

Casos de proteção que, pela leitura, podem passar na base e devem permanecer:

- Resposta somente depois da partição, preservando Cobrar. `app/chamados/tests/test_resolver_lista_autoridades.py:128`
- B ainda gravando, com aviso para aguardar. `app/core/tests/test_smoke_resolver_lista.py:413`
- A e B removidas, com fim efetivo da lista. `app/core/tests/test_smoke_resolver_lista.py:431-433`

D-10 reaproveita os dois vermelhos comprovados no anexo x_3. `app/chamados/tests/test_resolver_decide.py:1279,1398`

## Defeitos a plantar

Cada alteração abaixo é um mutante independente. A morte efetiva dos mutantes [nao verificado].

| Decisão | Antes → depois para plantar | Testemunha |
|---|---|---|
| D-1 | `lidas[p[5]] = p[3] if respondeu else None` → `lidas[p[5]] = p[3]`. `app/chamados/services/raiox.py:167` | Pergunta com carimbo e texto branco deve constar como `None`. `app/chamados/tests/test_resolver_lista_autoridades.py:150` |
| D-2, ignorar leitura | `instante = lidas.get(p.pk, agora) if lidas is not None else agora` → `instante = agora`. `app/chamados/services/resolver.py:192` | Primeira resposta anterior à partição. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-2, permitir pergunta lida sem resposta | `if instante is None: continue` → `if instante is None: instante = agora`. `app/chamados/services/resolver.py:193-194` | Recusa antes da partição. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-2, horizonte errado | `agora=max(agora, instante)` → `agora=agora`. `app/chamados/services/resolver.py:195` | Primeira resposta posterior ao início da página. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-3, lista | Retirar `, lidas=lidas` da chamada de `com_resposta`. `app/chamados/views_resolver.py:268` | Primeira resposta na lista. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-3, gaveta | Retirar `, lidas=lidas` da chamada de `com_resposta`. `app/chamados/services/resolver.py:269` | Subcaso `gaveta`. `app/chamados/tests/test_resolver_lista_autoridades.py:123-128` |
| D-4 | `max(0, (hoje - (timezone.localdate(desde) if c['chamado'] else desde)).days)` → `(hoje - (timezone.localdate(desde) if c['chamado'] else desde)).days`. `app/chamados/services/resolver.py:232` | Subcaso `meia_noite`, espera zero. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-5 | Na continuação, `avancar(seguintes, aviso, secao)` → `avancar(seguintes.slice(0, 1), aviso, secao)`. `app/templates/chamados/partials/_js_resolver.html:340` | C deve abrir depois da remoção de B. `app/core/tests/test_smoke_resolver_lista.py:427` |
| D-6 | `const proxima = proximaPessoa(seguintes)` → `const proxima = proximaPessoa(seguintes.filter(id => !gravando.has(id)))`. `app/templates/chamados/partials/_js_resolver.html:343` | Deve aguardar B. `app/core/tests/test_smoke_resolver_lista.py:413` |
| D-7 | `if (proxima?.hasAttribute('data-pessoa'))` → `if (proxima?.hasAttribute('data-pessoa') && seguintes[0] === proxima.dataset.pessoa)`. `app/templates/chamados/partials/_js_resolver.html:344` | C permanece na lista, com abertura obrigatória. `app/core/tests/test_smoke_resolver_lista.py:427-429` |
| D-10 | Retirar independentemente o `?` de cada `telaLista()?.querySelector`, restaurando `telaLista().querySelector`. `app/templates/chamados/partials/_js_resolver.html:25,27` | Os dois testes existentes da gaveta isolada. `app/chamados/tests/test_resolver_decide.py:1279,1398` |

A igualdade da quantidade de consultas é cobrada no teste D-8 tanto para os leitores quanto para a página. `app/chamados/tests/test_resolver_lista_autoridades.py:143-159`

## Quem mais lê

- Painel e sininho. `app/chamados/services/painel.py:230`, `app/core/context_processors.py:90`
- Ficha e arquivamento. `app/colaboradores/services/ficha.py:155`, `app/chamados/views_arquivar.py:137`, `app/chamados/management/commands/arquivar_prescritos.py:50`
- Cobrança, fila e localização na fila. `app/chamados/views_cobrar.py:85`, `app/chamados/services/fila.py:55`, `app/chamados/services/na_fila.py:19`
- Juízes e mensageria. `app/chamados/juizes.py:1837`, `app/api/views_mensageria.py:408,466,1168`
- Medição do passivo com vitalidade confirmada. `app/chamados/management/commands/medir_passivo_slot_celula.py:206`
- Rótulo e botão Próxima pessoa. `app/templates/chamados/partials/_js_resolver.html:680,711`

## Teto

Contagem do diff por linhas adicionadas e removidas.

| Arquivo | + | − |
|---|---:|---:|
| `app/chamados/services/raiox.py:65` | 8 | 5 |
| `app/chamados/services/verbos.py:30` | 2 | 2 |
| `app/chamados/services/resolver.py:184` | 13 | 9 |
| `app/chamados/views_resolver.py:250` | 3 | 3 |
| `app/templates/chamados/partials/_js_resolver.html:25` | 19 | 26 |
| **Produção — teto 45** | **45** | **45** |
| `app/chamados/tests/test_resolver_lista_autoridades.py:89` | 73 | 1 |
| `app/core/tests/test_smoke_resolver_lista.py:372` | 69 | 0 |
| **Testes — teto 150** | **142** | **1** | [nao verificado]

## Verificação pendente

AST dos seis arquivos Python e `git diff --check` conferidos.

REDs executados, mutantes, quantidade efetiva de consultas, navegador, recuperação dos dois testes de x_3, suite e certificação final [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/raiox.py:163 e app/templates/chamados/partials/_js_resolver.html:337, testemunha=app/chamados/juizes.py:1769 e app/chamados/models.py:5157, RED=app/chamados/tests/test_resolver_lista_autoridades.py:89,132 e app/core/tests/test_smoke_resolver_lista.py:372, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:23 · sessao ac78e5530c49 · COPILOTO-CONVERSA-POR-SESSAO · leitura · origem=Code

RESUMO: achado | proximo: encerrar sem pouso e guardar a candidata | onde: app/templates/core/_copiloto.html:149-172
DECISAO: encerrar | bloqueiam: B1, B2, B3, B4, B5, B6 | fila: F1, F2, F3, F4 | lei: CLAUDE.md:166-171,231-234,277-283

## 1. Mesma classe

| x_3 | Mesma classe? | Trechos literais dos laudos |
|---|---|---|
| B1 | Sim, x_2 B1 | x_2: “A aba antiga ainda pode expor texto de outra conta”. x_3: “O texto de A permanece no DOM.” (`app/templates/core/_copiloto.html:166-172`) |
| B2 | Sim, x_2 B2 | x_2: “Respostas pendentes do botão de validação escapam de C-8”. x_3: “A conferência também pode envelhecer”. (`app/templates/core/_copiloto.html:156-164,265,288`) |
| B3 | Sim, x_2 B3 | x_2: “A própria invalidação pode destruir uma conversa válida”. x_3: “A destruição mudou de lugar”. (`app/templates/core/_copiloto.html:149-151`) |
| B4 | Sim, x_2 B3 | x_2: “A perda do DOM e da resposta pendente é consequência da volta atual.” x_3: “Perda de resposta e indisponibilidade do painel.” (`app/templates/core/_copiloto.html:219-221`) |
| B5 | Sim quanto à ação vencida, x_2 B2. Não quanto à nova perda de confirmação após escrita | x_2: “exposição residual de texto e ação de outra sessão.” x_3: “O lote pode ser executado e ficar sem confirmação, com o botão travado.” (`app/templates/core/_copiloto.html:283-293`) |
| B6 | Não | x_2: “O arquivo novo de testes tem 182 linhas, acima do teto original de 130.” x_3: “Entrega contratual incompleta e teto integral.” O excesso já fora registrado, mas ainda não era bloqueio. (`app/core/tests/test_copiloto_conversa_por_sessao.py:290`) |

O gatilho por classe disparou. Também disparou por arquivo e aumento da contagem, de três para seis bloqueios. `CLAUDE.md:216-227`

## 2. Quanto afeta

| Medida dos oito dias | Resultado |
|---|---:|
| Pares IP+navegador | 2.481 |
| Pares associados a múltiplas contas | 21 (0,85%) |
| POSTs do copiloto com HTTP 200 | 7 |
| Contas usuárias do copiloto | 4 |
| Pares usuários do copiloto associados a múltiplas contas | 1 de 4 |
| Linhas não lidas | 3 |

Fonte de todos os números: `x_6_medida.txt:1-6`.

- Quantidade de contas de gestão que efetivamente trocaram de dono no mesmo navegador físico: [nao verificado].
- Quantidade de navegadores com conversa guardada: [nao verificado].
- Caso consumado de exposição entre contas: [nao verificado].
- Colaboradores afetados, dias e minutos por competência: [nao verificado].

A associação IP+navegador demonstra possibilidade de compartilhamento. A condição para reduzir automaticamente por impacto inferior a dez colaboradores permanece sem prova. `x_6_medida.txt:6`, `CLAUDE.md:250-267`

## 3. Antes, depois e produtor real

A comparação abaixo usa o lado removido de x_5 como referência anterior à obra. A identidade desse lado com a main `64a3328cf` permanece [nao verificado], pois a cópia não contém metadados Git acessíveis.

**B1 — Melhor, com exposição residual.**

- Antes: armazenamento comum, restauração do histórico e envio das seis últimas mensagens. A mensageria recebia o histórico saneado. `app/templates/core/_copiloto.html:135-179` e `app/core/views_ia.py:926-936` (lado anterior de x_5).
- Depois: marca protege a restauração normal e o repasse à mensageria. A aba antiga pode continuar exibindo e enviando texto ao core antes da conferência. `app/templates/core/_copiloto.html:139-172,201-219`, `app/core/views_ia.py:933-938`.
- Produtor: painel administrativo → outra conta entra pela ponte `/webview/entrar/` → ciência de comunicados com `base_app.html` → aba antiga continua visível. `app/api/views.py:2997-3023`, `app/core/urls.py:24`, `app/core/views.py:1241-1276`, `app/comunicados/views.py:40-54`.
- Também existe retirada de setor pela ficha do usuário. `app/templates/core/config/_ficha_usuario.html:39`, `app/core/urls.py:87`, `app/core/views_usuarios.py:191-214`. Ocorrência efetiva das sequências em produção [nao verificado].

**B2 — Melhor parcialmente.**

- Antes: respostas atrasadas eram desenhadas diretamente, e o lote enviava somente as referências. `app/templates/core/_copiloto.html:185-197,226-262` (lado anterior de x_5).
- Depois: conferência reduz a janela de exposição, mas uma conferência produzida sob A pode chegar depois da troca para B. `app/templates/core/_copiloto.html:156-164,219,265,288`.
- Produtor: painel Haiku → Enviar ou Validar em lote → resposta pendente → troca de conta antes da chegada da conferência. As portas reais existem em `app/core/urls.py:18`, `app/chamados/urls.py:44-48`.
- Uma pergunta vencida também pode confirmar a proposta pendente da sessão vigente ou completar seu intake antes da comparação da marca. Esse caminho já existia. `app/core/views_ia.py:893-938` e lado anterior de x_5. Ordem adversarial efetivamente ocorrida [nao verificado].

**B3 — Pior. Regressão da obra.**

- Antes: a inicialização restaurava a conversa comum, sem substituir incondicionalmente seu conteúdo na chegada da página. `app/templates/core/_copiloto.html:135-158` (lado anterior de x_5).
- Depois: documento de A atrasado encontra a marca de B e grava uma lista vazia de A, apagando o histórico vigente de B. `app/templates/core/_copiloto.html:139-151`.
- Produtor: qualquer página administrativa com o include, por exemplo Glossário → atrasar a entrega do HTML de A → entrar como B e iniciar conversa → executar o HTML atrasado. `app/core/urls.py:30`, `app/templates/base.html:418`.
- O produtor é real. A ordem de entrega específica no navegador [nao verificado].

**B4 — Pior. Regressão da obra.**

- Antes: recebida a resposta da IA, ela era desenhada imediatamente e o envio liberado. `app/templates/core/_copiloto.html:185-197` (lado anterior de x_5).
- Depois: resposta já recebida é descartada se a segunda requisição falhar. Na retomada, o fio e o campo podem permanecer ocultos. Reabrir o painel não os recupera. `app/templates/core/_copiloto.html:156-172,219-235`.
- Produtor: painel Haiku → Enviar → resposta bem-sucedida → falha de rede somente na conferência. Existe também produtor real de HTTP 403 por CSRF. `app/core/urls.py:18`, `app/core/views.py:1227-1237`.
- O próprio teste exige o descarte da resposta. `app/core/tests/test_copiloto_conversa_por_sessao.py:198-204`. Ocorrência em produção [nao verificado].

**B5 — Melhor na guarda da escrita marcada, pior na confirmação.**

- Antes: `executarLote()` enviava `refs`, recebia o resultado e escrevia `Feito`. A porta aceitava as referências sob o usuário vigente. `app/templates/core/_copiloto.html:243-262`, `app/chamados/views_cobrar.py:287-298` (lado anterior de x_5).
- Depois: marca incompatível recebe 409. Pedido legado sem marca continua aceito. `app/chamados/views_cobrar.py:290-296`.
- **Regressão nova:** se a escrita termina e a conferência posterior falha, desaparece a confirmação do resultado e o botão permanece desabilitado. `app/templates/core/_copiloto.html:254,283-293`.
- Produtor: Validar em lote → proposta → Validar os N → escritor efetiva os casos → falha somente na última conferência. `app/chamados/urls.py:44-48`, `app/templates/core/_copiloto.html:260-293`, `app/chamados/services/validacao.py:1255-1279`.
- A aceitação do pedido sem marca também tem testemunha anterior à obra. `app/chamados/tests/test_validar_lote.py:81-106`. Escrita efetivamente ocorrida sem confirmação em produção [nao verificado].

**B6 — Pior como entrega contratual.**

- Teto de 40 linhas de produto, 130 de teste e duas voltas, sem renovação integral. `x_1_contrato.md:4-5`, x_4, item 7. [nao verificado]
- x_3 contabilizou 79 linhas acrescentadas de produto e 290 de testes. A cópia atual tem 290 linhas no teste novo, mais duas adições ao smoke, totalizando 292 de testes. `app/core/tests/test_copiloto_conversa_por_sessao.py:290`, `app/core/tests/test_smoke_clique_ia_perguntar.py:62,156`.
- B6 é bloqueio de contrato. Produtor em tela não se aplica. `CLAUDE.md:168,277-283`.

## 4. Pelo PRINCIPIO

| Bloqueios | Fundamento |
|---|---|
| B1 e B2 | Exposição e ações vencidas no caminho da fatia, com produtores reais. |
| B3 e B4 | Regressões que destroem estado ou resposta de sessão válida. |
| B5 | Regressão que deixa uma escrita consumada sem confirmação. |
| B6 | Teto excedido e entrega obrigatória incompleta. |

Todos bloqueiam a candidata integral conforme `CLAUDE.md:166-171`. Nenhum dos cinco bloqueios funcionais demonstrou ausência de produtor real que permitisse classificá-lo como simples reprodução em memória.

F1 a F4 seguem o saldo, nos termos de `CLAUDE.md:172-175`.

## 5. Decisão de redução ou encerramento

Examinei três reduções possíveis por retirada do restante.

- **Somente armazenamento marcado:** conservar `ler()`, `gravar()`, `guardar()` e `restaurar()`. Mantém B3. Retirar a inicialização também tira a possibilidade de persistir uma nova conversa, pois `guardar()` exige histórico da marca corrente. `app/templates/core/_copiloto.html:139-151,173-188`.
- **Somente C-7:** conservar a derivação e a comparação no servidor. Com armazenamento comum, o documento de B pode enviar a conversa de A com a marca válida de B. Sem adaptação dos consumidores, pedidos legados perdem continuidade. `app/core/views_ia.py:933-938`, `app/templates/core/_copiloto.html:201-209`.
- **Somente guarda do lote:** conservar `marca_conversa()`, a marca no contexto, o campo no JSON de `executarLote()` e a recusa 409. Há ganho real para pedidos marcados, mas documentos legados continuam comandando a mesma escrita sem marca. A cobertura integral desse caminho e a ausência de regressão do recorte independente permanecem [nao verificado]. `app/core/ia_acoes.py:72-78`, `app/core/context_processors_ia.py:32-33`, `app/templates/core/_copiloto.html:282-293`, `app/chamados/views_cobrar.py:290-296`.

Nenhuma dessas reduções está demonstrada como entrega autônoma apta ao pouso pelo PRINCIPIO. `CLAUDE.md:166-171` [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md:231-234,270-283: encerrar sem pouso | contestavel.** [nao verificado]

- Guardar como subsídio o commit `290c12298a151706771be85ec11d491a4c394c32`, os contratos, os laudos, a medida e os testes. Preservação efetiva da referência Git [nao verificado].
- Saída simples: aviso à gestão para utilizar perfis separados de navegador por conta, encerrar a conversa pelo ícone e fechar as abas antes de ceder o navegador. `app/templates/core/_copiloto.html:230-240`, `CLAUDE.md:179-183,270-272`.
- Lista nominal de incidentes consumados [nao verificado].

Menor pergunta ao Ronald, caso queira reabrir a construção: **Autoriza um novo corte exclusivamente para isolamento da conversa entre contas, com novo teto?** O encerramento já está decidido pela lei existente. `CLAUDE.md:197-207,277-283`

## 6. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

Precisa da proteção dos fatos administrativos que pretende acrescentar, pois `_aplicar_ausencia()` transforma `AusenciaInvalida` em resposta textual do copiloto, posteriormente persistida no navegador. `app/core/views_ia.py:1004-1026`, `app/templates/core/_copiloto.html:173-199`, `app/docs/BACKLOG.md:833`

- Se houvesse redução capaz de isolar integralmente a conversa, poderia seguir com os fatos adicionais.
- Com o encerramento, fica livre a dependência de arquivo, mas permanece a dependência de privacidade. A menor alternativa é limitar o enriquecimento às telas próprias de ausência e preservar a mensagem atual do copiloto, mediante definição desse escopo. `app/ponto/views.py:2501,2777,2970`, `app/docs/CORTES.md:687`.

## 7. Linhas propostas para o BACKLOG

- **COPILOTO-CONVERSA-POR-SESSAO** — ENCERRADA SEM POUSO; duas voltas gastas, B1–B6; candidata guardada como subsídio; aviso à gestão; reabertura somente por novo corte. `CLAUDE.md:277-283`. [nao verificado]
- **COPILOTO-CONTINUIDADE-ENTRE-ABAS** (F1) — Encerramento e escritas concorrentes entre abas da mesma sessão; medir antes de abrir. `app/templates/core/_copiloto.html:173-183`.
- **IA-DOMINIO-POR-FERRAMENTA** (F2) — Acrescentar o achado de autorização individual por ferramenta à linha existente. `app/docs/BACKLOG.md:832`, `app/core/ia_acoes.py:63-69`.
- **COPILOTO-RECUSA-409** (F3) — Aproveitar a mensagem específica da recusa, se o protocolo de marca voltar. `app/chamados/views_cobrar.py:291-292`, `app/templates/core/_copiloto.html:287-293`.
- **COPILOTO-CUSTO-DA-CONFERENCIA** (F4) — Medir consultas, volume de requisições e latência antes de retomar o desenho guardado. `app/templates/core/_copiloto.html:156-172`, `app/core/views_ia.py:888-892`.

**LEI-AKITA:** origem=`app/core/ia_acoes.py:72`, testemunha=`app/core/views_ia.py:938`, padrao=Single Source of Truth. RED adversarial e suíte da candidata [nao verificado].

## 27/12 10:21 · sessao f1a7ea4f2c00 · SMOKE-NAVEGADOR-NAO-FECHA · leitura · origem=Code

RESUMO: achado | proximo: certificar o escopo reduzido | onde: CLAUDE.md:231-235
DECISAO: reduzir | bloqueiam: nenhum dos tres por regressao comprovada | fila: dez itens de x_3 + B3.1, B3.2, B4-testemunha | lei: CLAUDE.md:166-178,222-235,277-281

## 1. Mesma classe

| Achado | Mesma classe? | Trecho literal de x_2 | Trecho literal de x_3 |
|---|---|---|---|
| B3.1 | SIM | “Perda do binding principal” | “O sinal principal ainda pode ser perdido” |
| B3.2 | SIM | “Documento trocado durante a leitura” | “A leitura ainda pode publicar um estado ultrapassado” |
| B4 | SIM | “Pedido necessário continua podendo ficar verde” | “A prova do pedido necessário retido ainda admite verde indevido” | [nao verificado]

Fontes: `x_2_segunda_leitura.md:29-32,42`, `x_3_terceira_leitura.md:5,25,39`.

O gatilho por CLASSE disparou nos três casos, independentemente da redução na contagem de bloqueios. `CLAUDE.md:222-227`.

## 2. Produtor real

**B3.1**

- O122, `test_recarregar_reabre_o_grupo_guardado`. Primeiro documento pendente → recarga → segundo documento publica → perda hipotética do binding → prazo estourado com a tela correta. `app/escala/tests/test_o122_etapa2_clique.py:28-36,113-121,185-189,219-221`.
- Geofence, `test_MORDE_o_markup_de_antes_da_cura_reprova`. Navegação deliberadamente provocada → desaparecimento da sonda → possível expiração em vez do `None` aceito. `app/core/tests/test_smoke_chromium_fio_geofence.py:181-203`.
- **A ordem denunciada não aconteceu nas 130 aberturas do Chromium real.** Foram 182 documentos, 156 sinais associados ao documento e 130 vereditos corretos, com dois níveis de paralelismo. `x_6_medida_e_provas.txt:1-17`.
- Ocorrência nos demais cenários, versões do Chromium ou durante toda a suíte [nao verificado]. [nao verificado]

**B3.2**

- A corrida é possível pelo código: avaliação → alteração no mesmo contexto → resposta anterior → publicação. `app/core/tests/smoke_feriado_chromium.js:78-95,270-276`.
- O Wizard republica a cada POST e cobra o último preview. É consumidor pertinente, mas a sonda inicia pendente e remove esse estado ao concluir. `app/escala/tests/test_smoke_clique_wizard_preview.py:48-71,178-198`.
- Uma segunda publicação exatamente durante a avaliação, capaz de produzir verde indevido nesse teste, permanece [nao verificado]. [nao verificado]
- A segunda sequência, substituição de documento com resposta CDP antiga definitivamente perdida, também permanece [nao verificado].
- x_6 demonstra a queda do mutante que aceita avaliação antiga (c2). O mutante `c12_contexto_velho_fica` sobreviveu. x_6 não certifica as duas corridas residuais. `x_6_medida_e_provas.txt:25-27`.

**B4**

- Existe um teste cuja prova pode ficar verde por causa errada: `test_MORDE_busca_de_colaborador_sem_resposta_nao_conclui`. Falha no lançamento ou na execução → prazo de oito segundos → exceção esperada → teste verde. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:202-204`, `app/core/tests/smoke_processo.py:19-33,54-77`.
- Contudo, o mutante c9 que faz a busca retida responder caiu precisamente nesse MORDE, no recorte fornecido. `x_6_medida_e_provas.txt:34`.
- Falso verde efetivamente ocorrido por falha de lançamento ou perda de binding [nao verificado]. [nao verificado]

## 3. Julgamento pelo PRINCÍPIO

A lei determina:

- “o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.” `CLAUDE.md:169`.
- “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo.” `CLAUDE.md:170`.
- “Duvida bloqueia.” `CLAUDE.md:171`.

Para esta ferramenta, a prova pertinente é o navegador real exercitando a porta comum e as sondas das telas. A capacidade de distinguir tela certa de tela quebrada é sua entrega obrigatória. `x_1_contrato.md:5-8`, `CLAUDE.md:167-170`.

| Achado | Destino decidido |
|---|---|
| B3.1 | Saldo. A ordem alegada está ausente da medição real fornecida. `x_6_medida_e_provas.txt:1-17`. |
| B3.2 | Saldo, sujeito à certificação final dos consumidores reais. As corridas residuais são deduções ainda sem reprodução no navegador real [nao verificado]. |
| B4 | Saldo quanto à especificidade da testemunha. A implementação e a prova discriminante de c9 sustentam a garantia no cenário contratado. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59,89-109,194-204`, `x_6_medida_e_provas.txt:34`. |

A dúvida que persistir sobre uma regressão concreta ou entrega obrigatória na certificação final segura o pouso. `CLAUDE.md:167-171`. [nao verificado]

## 4. Antes e depois

`M` = cópia identificada por `64a3328cf`. `H` = cópia identificada por `35b597cd7`. Identidade Git independente das cópias [nao verificado].

| Achado | Main (M) | Obra (H) | Julgamento |
|---|---|---|---|
| B3.1 | Aguarda o processo e extrai o DOM, independente de binding. `M/app/core/tests/test_smoke_chromium.py:115-125`. | Depende da associação entre contexto e documento. `H/app/core/tests/smoke_feriado_chromium.js:252-275`. | Pior na corrida hipotética. Regressão observada [nao verificado]. |
| B3.2 | Extrai a fotografia do DOM entregue pelo Chromium. `M/app/core/tests/test_smoke_chromium.py:117-125`. | Avalia o documento por CDP e verifica sua identidade antes de publicar. `H/app/core/tests/smoke_feriado_chromium.js:78-95`. | Pior quanto à nova possibilidade de corrida CDP. Regressão observada [nao verificado]. |
| B4 | Esperas fixas, clique e captura dos POSTs mesmo sem confirmação da resposta da busca. `M/app/pautas/tests/test_smoke_clique_pauta_escrever.py:74-95,178-182`. | Espera a mutação produzida pela resposta e conserva o veredito pendente. `H/app/pautas/tests/test_smoke_clique_pauta_escrever.py:72-109`. | Melhor. |

## 5. B4 — A garantia literal

**Cumprida no cenário contratado.**

O stub entrega uma promessa sem resolução. O comentário do datalist permanece, a sonda não chega ao Enviar, o veredito permanece pendente e o driver aguarda até o prazo. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59,72-109`, `app/core/tests/smoke_feriado_chromium.js:363-377`.

O positivo exige POST com a âncora correta. O defeito plantado c9 derruba o negativo. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:194-204`, `x_6_medida_e_provas.txt:34`.

Falta testemunhar diretamente a chegada do pedido retido com fixture e prazo equivalentes. Essa melhoria segue ao saldo. A fiscalização universal de recursos também permanece no saldo anterior. `app/core/tests/smoke_feriado_chromium.js:345-350`, `CLAUDE.md:169-174`.

## 6. Decisão dentro do teto

**DECIDIDO PELA LEI CLAUDE.md:231-235,277-281: reduzir | contestavel.**

- ENTRADA (2). O impacto medido é de 536 quedas e 17 h 52 min de espera da ferramenta. Impacto em colaboradores ou competências [nao verificado]. `app/docs/BACKLOG.md:3065`.
- ENTRADA (3). A cura cabe na porta comum existente e na bateria de testes existente. `app/core/tests/test_smoke_chromium.py:133-183`.
- **Sobe o commit 35b597cd786e64a9ed4222574076f79ef0268867 como está**, condicionado aos portões abaixo. Nenhuma terceira volta de construção. `CLAUDE.md:231-235,277-281`.
- MENOS-E-MAIS favorece concluir a cura demonstrável e registrar as ampliações residuais. `CLAUDE.md:179-183`.

**Ainda obrigatório antes do pouso:** [nao verificado]

1. Recorte v2/r1 concluído. As quatro baterias de cura registradas somam 310 testes verdes. `x_6_medida_e_provas.txt:35-38`. [nao verificado]
2. Resolver o julgamento de c12 na leitura final. O mutante sobreviveu. Sua exclusão do recorte exige demonstrar que pertence ao saldo reduzido. Enquanto houver dúvida sobre regressão real, o portão fica fechado. `x_6_medida_e_provas.txt:25`, `CLAUDE.md:169-171`.
3. Suíte inteira do comboio verde, incluindo os consumidores reais Geofence e O122. Resultado [nao verificado]. `CLAUDE.md:175-178`. [nao verificado]
4. Bateria de selos verde e leitura final favorável ao escopo reduzido. Resultados [nao verificado]. `CLAUDE.md:175-178`. [nao verificado]
5. Se algum portão revelar regressão comprovada que exija código novo, a alternativa dentro do teto passa a ser encerrar. `CLAUDE.md:280-281`.

## 7. Saldo — linhas propostas

Conservar os dez itens de x_3 e acrescentar três linhas, junto ao registro existente em `app/docs/BACKLOG.md:3065`.

| Item | Texto curto |
|---|---|
| B3.1 | Driver — conservar binding anterior à identificação do documento mediante produtor concreto. `app/core/tests/smoke_feriado_chromium.js:252-275`. |
| B3.2 | Driver — invalidar avaliação ultrapassada no mesmo contexto e tratar resposta antiga perdida. `app/core/tests/smoke_feriado_chromium.js:78-95,257-260`. |
| B4-testemunha | Pautas — testemunhar chegada da busca retida, com mesma fixture e prazo. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:194-204`. |

O mutante c12 sobrevivente fica explicitamente associado à pendência de certificação F5. `x_6_medida_e_provas.txt:25`.

Registro efetivo das novas linhas [nao verificado].

## 27/12 10:21 · sessao 94567d75581d · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite e mutantes | onde: app/core/tests/test_smoke_supervisao_campo.py:960

- T-1. Primeira busca `Ana` preservada. Releitura e valor esperado corrigidos para `ANA` (linhas 944, 960 e 962).
- T-2. Demais modos, contagens, prazos e asserções preservados (diff: linhas 960 e 962).
- Diff: 1 arquivo, 2 inserções e 2 remoções.
- RED original: duas falhas no modo pendente, conforme anexo x_1.
- Mutante 1: retirar `form.requestSubmit()` de `relerHistorico` (app/templates/core/partials/_supervisores_script.html:500).
- Mutante 2: retirar a atribuição de `historicoPendente` (mesmo arquivo:502).
- Suite verde e morte dos mutantes: [nao verificado]. Execução reservada ao Code. [nao verificado]

LEI-AKITA: origem=app/core/filtro.py:85, testemunha=app/core/views_painel_campo.py:93-99, RED=app/core/tests/test_smoke_supervisao_campo.py:883, quem-mais-le=ambas as cascas:933, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:20 · sessao f6aad913ec19 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suite, seguido do opus verificador | onde: app/ponto/services/ausencia.py:966

## Decisões

- **D-1:** pergunta única consumida pelo painel, pela gaveta e pelo POST. `app/ponto/services/ausencia.py:966`
- **D-2:** gate individual com tipo, autor e documento efetivo de cada linha. O empréstimo do documento ocorre em memória. `app/ponto/services/ausencia.py:975`
- **D-3:** estado impeditivo fecha a aprovação integral. `app/ponto/services/ausencia.py:971`, `app/ponto/views.py:2808`
- **D-4:** filha aberta permanece acessível quando a raiz está decidida. Formulários, horas e contagem usam a resposta comum. `app/templates/ponto/partials/painel_ausencia.html:319`
- **D-5:** consulta condicionada à permissão nas duas telas. `app/ponto/views.py:2098`, `app/chamados/services/resolver_caso.py:173`
- **D-6:** confirmação vinculada à identidade das linhas, datas, tipos e documentos. A trilha registra o motivo legível. `app/ponto/services/ausencia.py:983`, `app/ponto/views.py:2833`
- **D-7:** teste B4 adaptado para renderizar os formulários reais com ambos os estados de permissão. `app/folha/tests/test_os6_botao_do_dia_c6.py:349`
- **D-8:** aprovação direta com documento compartilhado preservada e cobrada pelos dois alvos. `app/ponto/tests/test_lost_update_ausencia.py:402`

## REDs e defeitos a plantar

| RED | Trecho correto | Mutante literal | Testemunha |
|---|---|---|---|
| R1 | `.filter(status__in=ABERTAS)` | `.filter(status__in=ABERTAS, documento__isnull=False).exclude(documento='')` | `app/chamados/tests/test_resolver_decide.py:838` |
| R2 | `all(l.pode_aprovar for l in linhas)` | `a.pode_aprovar and raiz.pode_aprovar` | `app/chamados/tests/test_resolver_decide.py:838` |
| R3 | `'ponto:aprovar_ausencia' pergunta.alvo.pk` | `'ponto:aprovar_ausencia' raiz.pk` | `app/chamados/tests/test_resolver_decide.py:858` |
| R4 | Guarda `if not pode_decidir: return True` antes da pergunta | Deslocar a guarda para depois de `pergunta = porta_ausencia.pergunta_aprovacao_intervalo(a)` | `app/chamados/tests/test_resolver_decide.py:929` |
| R5 | `{% if pode_decidir and a.esta_aberta %}` | `{% if a.esta_aberta %}` | `app/folha/tests/test_os6_botao_do_dia_c6.py:349` |
| R6 | `pergunta['motivo'] + ' \| ' + json.dumps(identidade)` | `pergunta['motivo']` | `app/ponto/tests/test_painel_aprova_com_confirmacao.py:154` |
| R7 | `confirmado=confirmado or _irmao.pk in pergunta['cobertas']` | `confirmado=_irmao.pk != a.pk or confirmado` | `app/ponto/tests/test_lost_update_ausencia.py:402` |
| R8 | `<div style="font-size:10px;color:#92400e;margin-bottom:4px;">{{ pergunta.motivo }}</div>` | Retirar esse elemento | `app/ponto/tests/test_painel_aprova_com_confirmacao.py:84` |
| R8, gaveta | `saida['aviso'] = pergunta['motivo']` | `saida['aviso'] = ''` | `app/chamados/tests/test_resolver_decide.py:853` |

Mutantes complementares:

- **D-1:** substituir `for _irmao in pergunta['linhas']:` por `for _irmao in [a]:`. R7 cobra a aprovação integral. `app/ponto/views.py:2822`
- **D-2:** substituir `foto.documento = (linha.documento or raiz.documento).name` por `foto.documento = linha.documento.name`. R7 cobra o documento compartilhado. `app/ponto/services/ausencia.py:977`

## Motivo esperado do RED na BASE

- R1 omitia a filha sem documento.
- R2 oferecia aprovação apesar da filha aguardando documento.
- R3 escondia os formulários da filha.
- R4 consultava o gate para quem somente visualizava.
- R5 corrige a incompatibilidade do teste B4. A guarda de permissão já existia na BASE. [nao verificado]
- R6 aceitava confirmação antiga quando a frase permanecia igual.
- R7 recusava o POST dirigido à filha sem documento próprio.
- R8 reforça uma propriedade já presente nos casos simples da BASE, cobrando agora o texto visível nos casos do intervalo.

Falhas efetivas na BASE e mortes dos mutantes **[nao verificado]**.

## Expectativas adaptadas

O teste de `app/ponto/tests/test_lost_update_ausencia.py:402` passa a exigir sucesso também pelo POST direto à filha, conforme D-2. Mantém a cobrança de aprovação de ambas e acrescenta ausência de documento gravado na filha e ausência de trilha de confirmação.

C13, C15, C16 e o painel de campo passam a enviar a confirmação fornecida pela resposta comum. `app/ponto/tests/test_lost_update_ausencia_c13.py:47`, `app/ponto/tests/test_lost_update_ausencia_c15.py:36`, `app/ponto/tests/test_lost_update_ausencia_c16.py:76`, `app/core/tests/test_painel_campo.py:352`

## Censo conferido por leitura

- `app/folha/tests/test_os6_botao_do_dia_c6.py:349`
- `app/chamados/tests/test_e3_r3_c11_sem_banco.py:370`
- `app/ponto/tests/test_drawer_ausencia_no_molde.py:225`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py:60`
- `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:144`
- `app/ponto/tests/test_anexar_documento.py:51`
- `app/ponto/tests/test_anexo_pelo_conteudo.py:102`
- `app/ponto/tests/test_ausencia_doc_na_tela.py:33`
- `app/ponto/tests/test_camada2_parcial.py:50`
- `app/ponto/tests/test_editar_minutos.py:50`
- `app/ponto/tests/test_hj091_ferias_derivadas.py:291`
- `app/core/tests/test_smoke_clique_ausencia_efeito.py:157`
- `app/core/tests/test_smoke_resolver_portas.py:326`
- `app/chamados/tests/test_resolver_decide.py:753`

## Contagem e pendências

Contagem local por `git diff --numstat`, relativa à BASE:

| Escopo | Inserções | Remoções | Saldo |
|---|---:|---:|---:|
| Produção | 67 | 47 | +20 |
| Testes | 111 | 41 | +70 | [nao verificado]
| **Total** | **178** | **88** | **+90** |

Adotei o teto de 90 linhas **líquidas adicionais**. A contagem bruta é de 266 linhas alteradas.

`git diff --check` e análise sintática dos 11 arquivos Python concluídos. Suíte, execução dos REDs, mutantes, comportamento do navegador e homologação independente **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:966, testemunha=gate_aprovacao_ausencia:945, RED=R1-R8, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:19 · sessao e77b5db70e7e · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: brief e censo, respeitada a vez | onde: app/docs/CORTES.md:2519
ITENS: 1 verde | 2 verde | 3 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

- **(1)** Verde. Formatação da foto gravada, conforme «TESTEMUNHA LE, NAO RECALCULA». A alteração do Fechamento foi expressamente autorizada. CLAUDE.md:14-16, app/docs/CORTES.md:2213.
- **(2) Vez e teto** Verde. Corte Ronald prevalece na ordem e no escopo. Teto escrito, encerramento expresso sem LACO e comboio permitido, respeitado o limite de 30 minutos. CLAUDE.md:212-215, 277-281, .claude/skills/raias-e-pouso/SKILL.md:41-49.
- **(3)** Verde. Registro de achado fora da fatia e posterior ENTRADA-DE-OBRA. O caso cadastral segue ao DP. CLAUDE.md:172-174, 255-283. [nao verificado]
- **Proibido** Verde. Preserva o gravado, o universo, a exportação e o juiz de frescor. CLAUDE.md:193-196, .claude/skills/dinheiro-e-exportacao/SKILL.md:36-50.
- **Pronto** Verde. Entrega de tela e registro no mesmo marco, com o rito de mão única obrigatório. CLAUDE.md:163-178, app/docs/LEIS.md:134.

**OBSERVACAO**

- O1. A construção futura da parte B pode seguir independentemente desta fatia, quando autorizada. O contrato atual da B continua sem construção. app/docs/CORTES.md:2213, app/docs/LEIS.md:764.
- O2. Congelar também os dois testes de `test_retrato_folha_tela2.py`, cujos carimbos são fixos em 25/09/2026. Os testes de frescor já congelam o relógio. app/folha/tests/test_retrato_folha_tela2.py:36-37, app/folha/tests/test_retrato_aviso_de_frescor.py:21-28.
- O3. No teste de todas as empresas, usar fotos de dias distintos e cobrir a virada do ano em hora local. Hoje as duas fotos têm o mesmo dia. app/folha/tests/test_retrato_folha_tela2.py:36-37.
- O4. Conferir também os fragmentos parciais e o espaço ocupado pela frase maior. Há selo Chromium para 1920, 1366 e 1024 pixels e exigência de cobertura das duas cascas. app/templates/folha/_gestao_parcial.html:2, app/templates/folha/_retrato_parcial.html:8, app/folha/tests/test_retrato_folha_smoke_chromium.py:271-280, .claude/skills/front-ui/SKILL.md:16.
- O5. Levar o CASO-DE-ORIGEM literal ao portão do Pronto e a linha do BACKLOG ao commit do marco. CLAUDE.md:46-49, app/docs/LEIS.md:134.

**RESPOSTAS**

**2.** Os seis endereços conferem integralmente na cópia.

- app/templates/folha/_gestao_barra.html:6 e app/templates/folha/_retrato_barra.html:23.
- app/folha/tests/test_retrato_folha_tela2.py:301 e :353.
- app/folha/tests/test_retrato_aviso_de_frescor.py:61 e :66.
- A busca textual encontrou esses quatro leitores da frase. A cobertura exaustiva de leitores indiretos fica [nao verificado].
- A Folha nova já possui teste específico do aviso vermelho. O PDF usa uma porta própria de emissão auditável. app/folha/tests/test_gestao_folha.py:196-201, app/folha/views_retrato.py:499-505.

**3.** Ambas as views usam `_recorte_da_barra`, que lê `timezone.now()` uma vez, converte para o dia civil local e devolve `hoje`. app/folha/views_retrato.py:186-187, 253-254.

- Gestão recebe `rec['hoje']`, mas precisa incluí-lo no contexto do template. app/folha/views_gestao.py:57-63.
- Fechamento recebe `_rec['hoje']`, mas também precisa incluí-lo em `_ctx`. app/folha/views_retrato.py:327, 341-348.
- O carimbo chega como datetime da lavra. A conversão local ocorre na apresentação pelo filtro `date`, com `USE_TZ=True` e fuso `America/Sao_Paulo`. Comparar o ano local da foto com o de `hoje`. app/folha/views_retrato.py:212, app/templates/folha/_retrato_barra.html:23, app/config/settings/base.py:94-96.

**4.** Sim. Dia e hora devem sair do mesmo `min(r.lavrado_em)`, o retrato mais antigo entre os existentes no recorte. app/folha/views_retrato.py:201-212.

**5.** As LEIS-UI L1 a L11 não prescrevem formato de data e hora. A regra transversal exige apresentação em UTC-3. app/docs/LEIS-UI.md:12-200, app/docs/LEIS.md:109.

**6.** Confirmado. `universo_da_competencia` exclui desligados anteriores ao início da janela da empresa. Não impõe limite superior à demissão nem filtro por admissão. app/ponto/services/fechamento.py:511, 561-572.
- Não encontrei registro do mesmo caso no BACKLOG. O48 e UI-RESCISAO-UNIVERSO-FM tratam de outros problemas do universo. app/docs/BACKLOG.md:1523, 2430.

**7.** Há sobreposição prevista em `_gestao_barra.html`, pela inclusão de Raio-X e legenda na parte A. O Fechamento estava excluído do aval anterior. A ordem expressa resolve o encaixe pela cópia posterior à parte A. app/docs/CORTES.md:2213, app/templates/folha/_gestao_barra.html:1-10, .claude/skills/raias-e-pouso/SKILL.md:36-38.

**NAO VERIFICADO**

- Presença do x_1 e do x_3 nos documentos versionados, identidade da cópia com a main atual e estado dos pousos. [nao verificado]
- Os números da sonda de produção, o corte cadastrado da empresa 2 e a data de admissão do col1076 foram fornecidos no anexo. Confirmação independente [nao verificado].

## 27/12 10:17 · sessao ecf1c77fdcb5 · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | commit 88fb1d77fd7fc43e687226a617135f2ff35010a1 | proximo: concluir provas do marco e seguir ao comboio | onde: app/relatorios/tests/test_pdf_quebra_linha.py:210

**1. Bloqueio anterior: curado.**

- O publicador grava `fio` e `dono` separadamente. A bancada agora reproduz os valores canônicos `nao_sei/sem_leitura_sistema` e `colab/colab`. `app/folha/portas_retencao.py:388-405` · `app/relatorios/tests/test_pdf_quebra_linha.py:210-217`
- O leitor prioriza o rótulo do fio e aplica o vocabulário da Gestão. A expectativa `Sem leitura (19)\nColaborador (1)` está correta. `app/folha/retrato_folha.py:225,624-646,1049`
- A bancada da Inteligência também foi corrigida, preenchendo o campo obrigatório `registrado_por`. `app/ponto/models.py:816-819` · `app/relatorios/tests/test_pdf_quebra_linha.py:298`

**2. Mutantes**

Os 25 morreram, todos declarados `certo=sim`, sem estouro de prazo. As falhas correspondem aos selos esperados. `x_7_provas.txt:5-29`

| Mutantes | Regra atingida | Selo |
|---|---|---|
| P01–P03 | Texto integral e confinamento no Retrato | `app/relatorios/tests/test_pdf_quebra_linha.py:186-229` |
| P04–P07 | Nome, posto, cortes e empresa nas férias | `app/relatorios/tests/test_pdf_quebra_linha.py:246-266` |
| P08–P11, P19 | Texto, aviso e largura fixa da HE | `app/relatorios/tests/test_pdf_quebra_linha.py:268-291` |
| P12–P15 | Inteligência e duas tabelas do Histórico | `app/relatorios/tests/test_pdf_quebra_linha.py:293-335` |
| P16–P17 | Palavra comprida e escape | `app/relatorios/tests/test_pdf_quebra_linha.py:34-38,105-129` |
| P18, P20–P23 | Largura do dono, cores, negrito e paginação | `app/relatorios/tests/test_pdf_quebra_linha.py:135-141,231-266,291` |
| P24–P25 | Totais e integridade das linhas | `app/relatorios/tests/test_pdf_quebra_linha.py:101-111,155-177,284-291` |

P17 produziu seis ERRORs. P22/P23 também têm selos estruturais explícitos. A exceção e a asserção exata que derrubaram cada mutante permanecem [nao verificado].

**3. Fila**

- F1–F7 permanecem na fila da obra. O aval restringe a cura às tabelas selecionadas. KPIs, corpo do Histórico, demais PDFs e escapes externos ficam fora do corte. `x_1_aval.txt:6-9`
- F8 — Lacuna de selos, destinada à mesma obra. Retirar o `select_related` das férias pode introduzir consultas por pessoa sem derrubar os testes apresentados. A regra está cumprida no produto atual. `app/relatorios/services.py:315` · `app/relatorios/tests/test_pdf_quebra_linha.py:246-266`
- Também podem escapar perda de espaços no desenho e perda da cor do cabeçalho da Inteligência. `app/relatorios/tests/test_pdf_quebra_linha.py:27-28,161-177,304-307`

**4. Provas fechadas e pendentes**

- x_7 documenta 672 testes verdes nas quatro baterias e 25 mutantes mortos. A execução dimensional, a paginação e a auditoria têm selos concretos. `x_7_provas.txt:1-29` · `app/relatorios/tests/test_pdf_quebra_linha.py:98-177`
- Construtor — anexar o RED anterior à cura, exercitar o maior posto real do cadastro, confirmar os dois testes obrigatórios nominalmente e completar os mutantes de auditoria. A bancada ainda usa 47 caracteres sintéticos. `CLAUDE.md:22` · `app/relatorios/tests/test_pdf_quebra_linha.py:36,149-156` · [nao verificado]
- Sessão — comprovar na sombra a competência, pessoa mascarada, imagem do caso de origem, totais antes/depois e impacto zero. `CLAUDE.md:46-49` · `x_1_aval.txt:4-11` · [nao verificado]
- Sessão — reabrir BACKLOG, registrar PROXIMO e censo no RELATO. `app/docs/BACKLOG.md:2213` · `x_1_aval.txt:14`
- Comboio e Opus — certificar a inteira na árvore de pouso, conferir o hash e realizar a leitura final obrigatória. `CLAUDE.md:162-178` · `.claude/skills/cura-e-selos/SKILL.md:50-54`

O bloqueio da volta anterior está resolvido. A autorização do pouso continua condicionada às provas pendentes. `CLAUDE.md:166-178` [nao verificado]

## 27/12 10:17 · sessao a7e18579b94b · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar caso e mutante | onde: app/core/tests/test_copiloto_conversa_por_sessao.py:136

T-1. Campo desabilitado e tentativa sem envio conferidos. `app/core/tests/test_copiloto_conversa_por_sessao.py:136-137`

T-2. Texto artificial retirado antes do segundo evento. `app/core/tests/test_copiloto_conversa_por_sessao.py:138`

T-3. Auxiliar `vencida` preservado integralmente. `app/core/tests/test_copiloto_conversa_por_sessao.py:57`

RED original: `'depois' !== ''`, conforme anexo `x_1_o_vermelho.txt:6`.

Mutante — `app/templates/core/_copiloto.html:163`

Antes:
```js
vencido=env.disabled=txt.disabled=true;if(btLote)btLote.disabled=true;
```

Depois:
```js
vencido=env.disabled=true;if(btLote)btLote.disabled=true;
```

Falha esperada na nova asserção da linha 136.

Diff: exclusivamente 2 inserções, 0 remoções, no arquivo autorizado. `git diff --check` limpo.

Suite e morte do mutante: [nao verificado], conforme proibição de execução. [nao verificado]

LEI-AKITA: origem=teste:132, testemunha=_copiloto.html:163, RED=teste:136, quem-mais-le=auxiliar vencida:57, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 27/12 10:17 · sessao 4d54815d1443 · EC141-JORNADA-42H-1012-1110 · sonda · origem=Code

RESUMO: verde | proximo: conferir os demais itens do Pronto | onde: app/escala/views.py:290-305

**1. Vigências** — As quatro leituras da produção conferem com o aval, segundo o envelope. A resolução inclui os limites das vigências. (app/core/regua_cct.py:322-341)

- 15/12/2026 — 44 h, 1 folga.
- 16/12/2026 — 42 h, 2 folgas.
- 15/12/2027 — 42 h, 2 folgas.
- 16/12/2027 — 40 h, 2 folgas.

**2. Totais** — Ambos os comparadores do envelope retornaram IGUAL.

- Pessoas fora da regra — 185 em ambos, com igualdade da contagem por tipo. (app/escala/views.py:205-209)
- Conjunto de tipos — 227 em ambos, dos quais 112 têm pessoas fora da regra do posto. (app/escala/views.py:290-305)
- População — 560 ativos, 6 sem vínculo, 554 com vínculo, 362 dentro, 7 sem medida e 185 fora. (app/escala/views.py:212-243)

**3. Independência** — Suficiente para o Pronto que exige a mesma soma.

- A tela calcula em lote, reaproveita julgamentos por tipo e posto, conta afetados e forma a união dos tipos. A sonda relê cada tipo e julga pessoa a pessoa, podendo detectar divergências na agregação. (app/escala/views.py:186-209,290-305; envelope x_2)
- Ambas compartilham a resolução dos vínculos, a soma nominal e o julgamento. (app/escala/views.py:216; app/escala/models.py:55-76,1008-1070)
- Ambas compartilham também a régua. A consulta individual chama a própria resolução em lote. (app/core/regua_cct.py:303-341)

**4. Número apresentado na tela**

- O contador deve mostrar **185 de 554**. (app/escala/views.py:385; app/templates/core/_filtro_ativos.html:11)
- Cada tipo apresenta corretamente o total de ativos fora da regra do posto. (app/templates/escala/_tipos_resultado.html:19,45,87)
- O contador de pessoas por escala inclui todos os vinculados aos tipos elegíveis, inclusive quem estiver dentro da regra particular do posto. Nesta medida, os totais coincidiram. (app/escala/views.py:293-300,344)
- Os 227 são tipos elegíveis. A árvore pode acrescentar raízes de contexto rotuladas como “Grupo”. (app/escala/views.py:308-330; app/templates/escala/_tipos_resultado.html:21-22)

**5. Limites da prova**

- Correção independente da soma, da régua e dos vínculos, bem como igualdade das pessoas individualmente identificadas [nao verificado].
- Renderização efetiva, filtros combinados, hierarquia e painel de pessoas [nao verificado].
- Trava do cadastro, casos de origem, medidas da competência 12 e ausência de alterações no motor [nao verificado].

## 27/12 10:17 · sessao aca5f9aace01 · TXT-RESCISAO-DOMINIO · sonda · origem=Code

RESUMO: achado | proximo: registrar a contagem no RELATO e discriminar DiaPago nos dias sem batida | onde: app/ponto/services/dia_pago.py:917

**1 e 2. Contagem e prévia prevista pelo corte**

Números do envelope de 27/12/2026, sem verificação independente da produção. [nao verificado]

| Estado | Todos | Desde 21/09 | Desde 21/11 | Prévia |
|---|---:|---:|---:|---|
| **Sem célula (total)** | **154** | **4** | **2** | Conforme abaixo |
| Sem célula, sem batida | 151 | 4 | 2 | Final, informação ao DP |
| Sem célula, com batida, sem conta | 3 | 0 | 0 | Parcial |
| Sem célula, com batida e conta | 0 | 0 | 0 | Final |
| Célula por julgar | 0 | 0 | 0 | Parcial |
| Célula julgada, sem batida | 267 | 110 | 28 | Final |
| Célula julgada, com batida, sem conta | 3 | 0 | 0 | Parcial |
| Célula julgada, com batida e conta | 26 | 19 | 7 | Final |
| Saída hoje ou depois | 1 | 1 | 1 | Parcial |
| Total com data | 451 | 134 | 38 | |

- Dos 154 sem célula, 3 têm batida. Nenhum desses 3 tem conta lavrada. A existência de conta nos 151 sem batida não foi discriminada pelo script. [nao verificado]
- Passariam pelo critério temporal e do dia da saída 444/133/37. O botão depende das demais condições contratuais. Impedimentos mostram o motivo no lugar do botão. [nao verificado — envelope, x_1 e x_2]

**3. Conferência do script**

- `esta_desligado(filtro=True)` é o juiz real e lê a situação gravada. `app/colaboradores/services/desligamento.py:27`
- `dia_das_batidas` é a autoridade de atribuição pelo dia do turno, inclusive na virada da meia-noite. Exclui retratadas e conserva batidas dos turnos do dia solicitado. `app/ponto/turnos.py:3022`, `:3041`, `:3242`
- `julgada_em` é o carimbo de julgamento do cartório. NULL significa célula na fila. `app/escala/models.py:1896`, `app/ponto/portas/celula.py:2053`
- `DiaPago`, tipo dia e versão motor, corresponde à leitura da conta diária lavrada. `app/ponto/services/dia_pago.py:939`
- Reativação limpa a situação e a data de demissão, excluindo a pessoa da medida. Duas células da mesma pessoa no mesmo dia são impedidas pela restrição de unicidade. `app/colaboradores/services/desligamento.py:315`, `app/escala/models.py:1994`
- O desligado com data hoje ou futura ficou corretamente separado para a parcial. Seu estado de célula ficou sem medir. [nao verificado — x_3]

**4. Leitor existente**

- O carimbo exato está disponível por `celulas_do_periodo`. O leitor único de status, `status_do_dia_lavrado`, considera também relógio, precedência e `status_dia`, portanto responde a outra pergunta. `app/escala/alimentacao.py:54`, `app/ponto/status_dia.py:201`, `:298`
- A rescisão já usa o espelho, que lê `grade_da_celula` e `linhas_do_periodo`. O informativo atual exclui a ausência de célula no próprio dia da demissão. `app/folha/services/rescisao.py:106`, `app/ponto/services/espelho.py:464`, `:545`, `app/folha/export.py:1472`

**5. Limites:** a medida exclui um desligado sem data e não prova a atualidade do julgamento, a completude financeira da competência, a elegibilidade contratual nem a quantidade efetiva de botões de geração. [nao verificado]

## 27/12 10:16 · sessao 9980ddcc0f30 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: ultima volta de correcao | onde: app/templates/folha/gestao.html:56
DECISAO: redesenhar | bloqueiam: B2, B6, B7 | fila: B4, F1 | lei: CLAUDE.md:166-172,223-241,279-281

## 1. Mesma classe

| x_3 | Mesma classe | Trechos literais dos laudos |
|---|---|---|
| B2 | **Sim, B2 de x_2** | x_2: “Empresa ou filtro exibido pode divergir da lista e do atalho TXT.” x_3: “Curado apenas nos exemplos. Ainda há divergência dos filtros e perda da busca.” |
| B4 | **Sim, B4 de x_2** | x_2: “A soma dos motivos diverge de Falta resolver com seleção múltipla de baldes.” x_3: “Soma curada na classe, mas permanece divergência com o Fechamento.” |
| B6 | **Sim, B2 de x_2** | x_2: “Empresa ou filtro exibido pode divergir da lista e do atalho TXT.” x_3: “Voltar/avançar ainda permite endereço e tela divergentes.” |
| B7 | **Não** | x_2, B5: “Recusa de geração pode aprovar fechamento sem produzir arquivo.” x_3, B7: “Erro intermediário da apuração pode gerar TXT incompleto.” |

B6 também compartilha com B1 o percurso de restauração do histórico. O efeito de B1 era duplicação de escrita. A classe de B6 é incoerência do recorte. Já B5 e B7 têm causas e condições de correção independentes. [anexos x_2 e x_3 fornecidos]

O gatilho por classe disparou, independentemente da queda de cinco para quatro bloqueios. CLAUDE.md:223-228.

## 2. Antes e depois

**Limite da prova:** a cópia veio sem metadados Git. O código do main `442d1ab8e` não está disponível para comparação direta. Identidade do HEAD e linhas específicas daquele commit [nao verificado]. O x_4 comprova o antes e depois da primeira volta, e o BACKLOG registra a etapa 1 no ar. app/docs/BACKLOG.md:3056-3059.

| Achado | Antes | Agora | Classificação |
|---|---|---|---|
| B2 | Antes da volta 1, o formulário permanecia fora do alvo, sem receber as opções normalizadas. x_4, diff de `gestao.html` | Recebe opções, mas preserva indevidamente a data focada e restaura a busca de forma incompatível com `changed`. app/templates/folha/gestao.html:56-78 | **A obra melhorou e não fechou.** Dois percursos defeituosos nasceram na volta. |
| B4 | A mesma função `_pilula` produzia o contador da seleção composta. x_4, diff de `retrato_folha.py` | Folha conta especificamente os bloqueados. Fechamento conserva a união. app/folha/retrato_folha.py:956,1094-1096 | **A obra melhorou a soma e introduziu divergência entre telas na seleção composta.** |
| B6 | Antes da volta 1 já existiam `hx-history="false"` e restauração HTMX. x_2, item 7 | Continua existindo restauração de documento por XHR, com tratamento adicional de login. app/templates/folha/gestao.html:7,51-55 | **Já era assim antes da volta 1.** No main [nao verificado]. |
| B7 | A porta mensal já consumia a apuração em leitura. x_4, diff de `views.py`; app/folha/tests/_celulas.py:78-99 | Continua consumindo a apuração parcial, embora aprove somente depois do layout válido. app/folha/views.py:255-261,327-359 | **Defeito herdado**, corroborado pelo histórico do código. Identidade exata com o main [nao verificado]. |

## 3. Produtor real

**B2 — Datas.** O DP escolhe 20/09 no início e 10/09 no fim. Os dois campos enviam GET. O servidor normaliza para 10/09–20/09. A atualização preserva o campo final focado, deixando visível 10/09–10/09. app/templates/core/_filtro_campos.html:43-51; app/core/filtro.py:96-99; app/templates/folha/gestao.html:56-70.

**B2 — Busca.** O DP cola PESSOA, perde a rede, recebe o aviso e o formulário é restaurado. Ao colar PESSOA novamente, `changed` pode suprimir o pedido porque o último valor conhecido pelo HTMX continua sendo PESSOA. app/templates/core/_filtro_campos.html:106-109; app/templates/folha/gestao.html:72-78; app/core/tests/vendor/htmx-1.9.10.min.js:1 (`lastValue`).

**B4 — Baldes compostos.**

- Cada clique numa pílula de Folha substitui o grupo `f` por um único valor ou o desliga. app/folha/retrato_folha.py:901-927.
- Links de competência, motivos e formulários conseguem **transportar** uma seleção composta previamente existente. Nenhum produtor inicial dessa combinação foi encontrado nos caminhos da Folha ou do Fechamento. app/folha/retrato_folha.py:891-898,1080-1088; app/folha/views_retrato.py:268-296; app/templates/folha/gestao.html:21.
- Um endereço digitado com `f=bloqueado,entram` é aceito pela porta. Portanto, a combinação é reproduzível por HTTP. app/folha/retrato_folha.py:716-744.
- Na fixture, os números antigos são Bloqueados 13, Entram 13 e Rescisão 1. Os novos são Falta resolver 10, Entram 13 e Rescisão 1. Os motivos somam 10 e a lista direta contém 13 pessoas. app/folha/tests/test_gestao_folha.py:540-554; app/folha/views_gestao.py:67-83.
- Os números efetivamente vistos pelo DP em produção e o uso de endereços compostos [nao verificado].

**B6 — Histórico.** Empresa A → empresa B por HTMX → Voltar. A URL muda para A. Como o histórico local foi desabilitado para a Folha, o HTMX tenta buscar o documento inteiro por XHR. Se a rede falhar, o documento de B pode permanecer. Dois voltar consecutivos podem produzir duas restaurações sem arbitragem da resposta vencedora. app/templates/folha/gestao.html:7,51-55,72-78; app/core/tests/vendor/htmx-1.9.10.min.js:1 (`ir`, `ar`, `onpopstate`). Reprodução efetiva no navegador [nao verificado].

## 4. B7 — O dinheiro

O caminho inteiro é comum às duas origens.

1. Exportar e a gaveta da Folha montam formulário para a mesma porta `gerar_txt`. app/folha/views.py:552-558.
2. A porta toma a trava da empresa, verifica o carimbo e a integração. app/folha/views.py:215-229.
3. Chama `recalcular_fechamento_mes` em leitura, com `retornar_objeto=True`, no modo padrão `propagar_falha=False`. app/folha/views.py:255-258; app/ponto/services/fechamento.py:654-657.
4. Uma exceção dentro do trecho protegido por colaborador é registrada pelo logger `ponto.services.fechamento`. O laço continua. A pessoa que falhou antes da publicação fica ausente do dicionário. app/ponto/services/fechamento.py:1116,1395,1586-1595.
5. A configuração SaaS encaminha esse erro ao `ponto.log` e ao console. app/config/settings/saas.py:158-183. Quem efetivamente acompanhou esses logs [nao verificado].
6. O retorno entrega apenas os objetos disponíveis. O classificador percorre esses objetos e a montagem gera as linhas dos elegíveis que recebeu. app/ponto/services/fechamento.py:1631-1634; app/folha/export.py:904-909,930,832-854.
7. Havendo linhas válidas dos demais, a porta aprova, audita e registra o arquivo. A auditoria conta os colaboradores restantes. app/folha/views.py:327-359.
8. Na origem antiga, o DP recebe o download e os eventuais avisos de retenção/reexportação. Na nova, também recebe “TXT gerado.” A omissão por falha de apuração não integra esses avisos. app/folha/views.py:360-381; app/templates/folha/gestao.html:102-114.

**O carimbo não protege esse caso.** A medição usa o classificador com o fechamento gravado, compara espelho e PDF e chama o contador `cartao_x_txt_divergentes`, que também trabalha a partir dos elegíveis do gravado. app/folha/porta_export.py:537-565,699-708; app/relatorios/management/commands/cartao_x_txt_divergentes.py:49-76; app/relatorios/cartao_pela_celula.py:240-244. O verde de hoje libera a porta antes da nova apuração do POST. app/folha/porta_export.py:834-847; app/folha/views.py:215-258.

**Conclusão:** o código da cópia permite gerar e registrar um TXT incompleto sem informar ao DP a perda de uma pessoa. A ocorrência efetiva no main ou em produção [nao verificado]. O defeito alcança diretamente o dinheiro exportado e bloqueia pelo PRINCÍPIO, mesmo sendo herdado. CLAUDE.md:166-172.

**A cura cabe em `app/folha`.** Já existe `propagar_falha=True`, que relança a exceção individual. Basta a porta mensal utilizá-lo e converter a falha em recusa explícita, com registro técnico e retorno à origem. Nenhum mecanismo novo no motor é necessário. app/ponto/services/fechamento.py:683,1587-1589; app/folha/views.py:201,255-258; app/core/respostas.py:167-193.

## 5. Histórico — três alternativas

| Alternativa | Linhas que saem e entram | Custo para o DP e contrato |
|---|---|---|
| **A. Documento inteiro ao voltar** | Retirar o ouvinte de histórico de `gestao.html:51-55`. Acrescentar `htmx.config.refreshOnHistoryMiss = true;`. Conservar `hx-history="false"` da linha 7. | Voltar/avançar recarrega o endereço inteiro. Perde o estado transitório de uma gaveta e o foco anterior. Preserva empresa, filtros, motivo, página e pessoa expressos na URL. |
| B. Toda troca desenhada como documento do endereço | Retirar a navegação parcial e sincronização em `gestao.html:7,39-78`, `_gestao_empresa.html:1-2`, `_gestao_lista.html:16-58` e rever `_gestao_parcial.html:1-8`. Entrariam GETs de documento por filtros e links. | A busca contínua perderia foco e cursor a cada navegação, contrariando o contrato do filtro da casa. app/templates/core/_filtro_universal.html:4-17. |
| C. Remendo por percurso | Conservar `gestao.html:39-78` e acrescentar controle de falha, cancelamento, ordem das restaurações, sincronização de datas e busca. | Preserva a navegação parcial do histórico, às custas de outra coordenação de estado e de mais casos para verificar. |

**Escolha A.** O HTMX 1.9.10 já implementa `refreshOnHistoryMiss` com `window.location.reload(true)`. A própria Folha já impede guardar o documento no cache HTMX. app/core/tests/vendor/htmx-1.9.10.min.js:1; app/templates/folha/gestao.html:7. A URL canônica já é produzida e a porta GET sabe reconstruir o documento. app/folha/views_gestao.py:43-83,158-190.

Dessa forma B1 e B6 compartilham uma solução de histórico. As trocas normais por HTMX continuam, e B2 exige somente corrigir a sincronização dos campos.

Quantidade estimada de linhas e funcionamento sob falha real da rede [nao verificado]. A prova será exigida na última volta.

## 6. O mutante v1_09

O transporte do R16 descarta previamente a resposta cancelada com `if (this.cancelado) return;`. O teste termina verde mesmo sem a guarda de `beforeSwap`. app/folha/tests/test_smoke_gestao_folha.py:169,780; app/templates/folha/gestao.html:45.

Menor asserção: depois de registrar dois pedidos no mesmo alvo, disparar deliberadamente o `htmx:beforeSwap` cancelável do pedido antigo e exigir `event.defaultPrevented === true`. Repetir para o vencedor e exigir que ele seja aceito. O mutante fornecido em x_6 cai por essa asserção. Execução [nao verificado].

A entrega artificial do evento é prova da guarda existente. Um produtor real que consiga entregar aquele XHR após abortado [nao verificado].

## 7. O que bloqueia pelo PRINCÍPIO

- **B2 bloqueia.** Regressão da volta, com controles e endereço incoerentes com a lista. app/templates/folha/gestao.html:56-78; CLAUDE.md:166-172.
- **B6 bloqueia.** Voltar é percurso normal da tela, inclusive para recuperar o recorte de uma empresa cujo TXT pode ser gerado. app/templates/folha/gestao.html:7,51-55; CLAUDE.md:166-172.
- **B7 bloqueia.** Omissão silenciosa potencial em arquivo financeiro registrado. app/folha/views.py:255-359; CLAUDE.md:166-172.
- **B4 segue o saldo.** D4 determinou expressamente a soma correta inclusive para baldes compostos, preservando os números antigos. Isso foi realizado. A comparação adicional do segundo laudo envolve uma combinação que a interface não inicia. app/folha/retrato_folha.py:901-927,1094-1096; app/folha/tests/test_gestao_folha.py:540-554.

A decisão sobre B4 considera o Pronto de igualdade entre telas nos recortes produzidos pela interface e a especificação adicional D4 para seleção composta. É uma **redução explícita do alcance da comparação**, contestável pela PARADA 3. A divergência do endereço composto é real e continua registrada. Se o Pronto for interpretado como igualdade também para toda combinação digitável, B4 permanece bloqueante. app/docs/CORTES.md:2212; CLAUDE.md:229-241,279-281.

## 8. Decisão dentro do teto

**DECIDIDO PELA LEI CLAUDE.md:223-241,279-281: redesenhar o histórico pela recarga inteira e aplicar duas correções na origem | contestavel.**

- (2) Impacto da obra declarado no corte: 581 colaboradores, zero minutos, parte A. Incidência individual de B2, B4, B6 e B7 [nao verificado]. Os 581 medem alcance da tela, conforme x_1.
- (3) A saída já existe para B7: recusa pela própria porta. Para B2/B6, aviso sozinho conservaria a divergência. app/core/respostas.py:167-193; CLAUDE.md:272-275.
- (5) Continuar remendando restaurações mantém o mecanismo que originou a classe. Reduzir retirando a geração na gaveta faria perder entrega obrigatória. O redesenho localizado usa a configuração existente do HTMX. CLAUDE.md:179-183,279-281; app/docs/CORTES.md:2212.

A segunda volta é a última. Novo bloqueio encerra a fatia nos termos do corte. app/docs/CORTES.md:2212.

## 9. Destino da fila

Linhas propostas para acrescentar ao saldo da obra, junto de app/docs/BACKLOG.md:3059.

- **B4 — FOLHA-GESTAO-SALDO:** seleção composta digitada na URL apresenta Falta resolver 10 contra Bloqueados 13 na fixture; harmonizar o significado dos contadores quando houver produtor ou necessidade medida. app/folha/retrato_folha.py:956,1094-1096.
- **F1 — FOLHA-GESTAO-SALDO:** empresa oculta aceita por URL ou preferência diverge do seletor visível e do atalho TXT; harmonizar as portas. app/folha/views_retrato.py:161-173; app/folha/views_gestao.py:133.

Incidência em produção dos dois saldos [nao verificado].

## 10. Pedido da volta 2

PAPEL: construir

OBRA: FOLHA-GESTAO-ETAPA-2 — parte A, volta 2.

APETITE: última volta. Teto proposto de 60 linhas de produção e 250 linhas de testes, somando inserções e exclusões. Dentro do limite de app/docs/CORTES.md:2212.

BASE: @H@

COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: DP troca empresa, consulta período e nome, volta pelo navegador e gera TXT pela gaveta → cada recorte corresponde ao endereço e às opções exibidas, e uma falha de apuração recusa o arquivo inteiro com aviso. app/templates/folha/gestao.html:39-78; app/folha/views.py:255-359.

ARQUIVOS

- app/templates/folha/gestao.html
- app/folha/views.py
- app/folha/tests/test_smoke_gestao_folha.py
- app/folha/tests/test_gestao_txt.py

leitores:
- Documento, lista, barra, filtros, paginação, gaveta e URL canônica. app/folha/views_gestao.py:61-186.
- Testes que renderizam o template alterado: app/folha/tests/test_gestao_folha.py:75, app/folha/tests/test_gestao_txt.py:165, app/folha/tests/test_smoke_gestao_folha.py:638,681,729,808,844,875,1103 e app/folha/tests/test_retrato_pdf.py:355.
- Apuração, classificador e montagem mensal. app/folha/views.py:255-302.

escritores:
- Histórico e estado dos controles da Folha. app/templates/folha/gestao.html:30-78.
- Aprovação canônica e auditoria da geração. app/folha/views.py:333-352; app/ponto/services/fechamento.py:1646.
- Registro da exportação. app/folha/models.py:204-218.

decisoes:
- D1. Configurar `htmx.config.refreshOnHistoryMiss = true;` somente no documento Folha. Retirar o ouvinte `htmx:historyCacheMissLoad`. Conservar a URL canônica e a guarda de instalação do ouvinte TXT. Adaptar R15 e R8 a navegações completas reais, usando o transporte HTTP existente e fases em `sessionStorage`. app/templates/folha/gestao.html:7,30-55; app/folha/tests/test_smoke_gestao_folha.py:407,529-535,1031,1209.
- D2. Aplicar valores normalizados aos campos de data mesmo focados. Preservar o campo de busca e a digitação em curso. Na Folha, configurar seu `hx-trigger` como `input delay:300ms, search` antes do processamento HTMX, permitindo repetir o valor após recusa. Preservar o componente compartilhado. app/templates/folha/gestao.html:56-78; app/templates/core/_filtro_campos.html:43-51,106-109.
- D3. Conservar a guarda de resposta antiga e comprová-la diretamente no evento cancelável. app/templates/folha/gestao.html:39-49.
- D4. Chamar a apuração com `propagar_falha=True`, dentro de savepoint. Capturar a falha fora dele, registrar a exceção com contexto de empresa/competência e usar a recusa existente, com mensagem clara de arquivo não gerado. Vale para ambas as origens. app/folha/views.py:201,235,255-258; app/ponto/services/fechamento.py:683,1587-1589.
- D5. Atualizar a assinatura da fixture `apuracao` para receber e conferir também `propagar_falha`. Limitar imports novos ao topo do arquivo, conforme app/docs/CORTES.md:2348; app/folha/tests/test_gestao_txt.py:188.

RED:
- R15, histórico: voltar com falha de rede e duas voltas consecutivas. Exigir navegação de documento para a entrada correta, sem instalação de resposta de histórico atrasada. Defeito plantado: trocar `htmx.config.refreshOnHistoryMiss = true;` por `htmx.config.refreshOnHistoryMiss = false;`. app/folha/tests/test_smoke_gestao_folha.py:529-535.
- R16, datas: foco na data final, início 20/09 e fim 10/09. Exigir os dois valores normalizados, URL, barra e lista coerentes. Defeito plantado: recolocar `if (campo !== document.activeElement) campo.value = valor;` no ramo de atualização. app/templates/folha/gestao.html:67.
- R16, busca: falhar PESSOA e repetir PESSOA, exigindo novo GET e recorte correspondente. Defeito plantado: trocar `input delay:300ms, search` por `input changed delay:300ms, search`. app/templates/core/_filtro_campos.html:109.
- R16, resposta antiga: exigir cancelamento do evento referente ao perdedor. Defeito plantado: retirar `if (target.gestaoPedido !== xhr) event.preventDefault();` e substituir `else if (xhr.responseURL` por `if (xhr.responseURL`. app/templates/folha/gestao.html:45-46.
- R8, ouvinte único: após voltar e avançar, executar novamente o script no mesmo documento e exigir um ouvinte, um POST e uma exportação. Defeito plantado: retirar `if (window.gestaoFolhaInstalada) return;`. app/templates/folha/gestao.html:37; app/folha/tests/test_smoke_gestao_folha.py:1090,1297-1308.
- R6 TXT, falha individual: preparar duas pessoas efetivamente elegíveis com eventos, comprovar ambas no arquivo saudável e provocar exceção em `minutos_de_falta_por_dia` de apenas uma delas, dentro da apuração real. Exigir recusa visível nas duas origens, ausência de arquivo e nenhuma aprovação ou auditoria financeira nova. Defeito plantado: trocar `propagar_falha=True` por `propagar_falha=False`. app/ponto/services/fechamento.py:1181-1183; app/folha/tests/test_gestao_txt.py:378-387,413-467.

perguntas de lei: 0

PROIBIDO: tocar motor ou ponto, alterar classificação mensal, corrigir saldo B4/F1 nesta volta, alterar Fechamento ou Exportar, construir parte B, criar segundo juiz, introduzir mecanismo de histórico próprio ou gastar terceira volta. app/docs/CORTES.md:2212; CLAUDE.md:179-183,279-281.

ENTREGA: RED anterior à cura e mutantes mortos pela asserção indicada, todos os leitores do template exercitados, conservação das provas da primeira volta, recorte de contratos, Folha e navegador, checador de imports tardios antes da VM, suíte inteira e leitura final obrigatória de mão única. Relatar o caso no navegador a 1366 e 1920, bytes iguais nas duas origens saudáveis e a recusa integral nas duas origens com falha individual. CLAUDE.md:163-178; app/docs/CORTES.md:2212,2348. Execução e resultados da volta 2 [nao verificado].

## 27/12 10:16 · sessao 919e4a530a3f · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 7dcff4892dae2490578afd51f09e3e9620de6d2a | proximo: devolver ao Ronald, teto atingido | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:166

## BLOQUEIOS

- **B5 — Cura incompleta.** Troque o supervisor, retenha o POST e, pelo teclado, abra o Histórico sem fechar o posto. O teclado alcança a página, conforme o próprio teste anterior. `app/core/tests/test_smoke_supervisao_campo.py:846`.
- A troca de gaveta não emite fechamento. `aberta` continua verdadeira e impede a emissão de `postos:mudaram` quando termina a gravação. O Histórico conserva a contagem antiga. `app/templates/core/_drawer_generico.html:13-24`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:27,166,243`.
- RED proposto: ampliar `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto` com abertura direta pelo teclado, exigindo a contagem nova. `app/core/tests/test_smoke_supervisao_campo.py:883-965`.

- **B6 — Cura incompleta.** Num posto com equipe, entre em Adicionar, digite, volte à aba Equipe e clique em Abrir na linha de um colaborador antes dos 250 ms. São controles existentes. `app/templates/colaboradores/partials/painel_posto.html:33-36,61,83`.
- A gaveta é substituída sem fechamento. O temporizador sobrevive e `buscar()` executa `querySelector` sobre raiz nula, reproduzindo a exceção de B6. `app/templates/core/_drawer_generico.html:129`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-74,262-265,294-295`.
- RED proposto: ampliar `test_fechar_o_posto_cancela_a_busca_antes_de_abrir_o_historico` com essa troca direta, exigindo zero erros e zero pedidos adicionais. `app/core/tests/test_smoke_gaveta_do_posto.py:289-311`.

## FILA

- **F1 — GESTAO-DE-CAMPO-PAGINA-UNICA-F2.** A releitura automática submete inclusive a busca ainda sendo digitada, substitui o campo e perde foco e cursor. Incômodo sem gravação. `app/templates/core/partials/_supervisores_script.html:499-501`, `app/templates/core/_drawer_generico.html:23-24`.
- **F2 — GESTAO-DE-CAMPO-PAGINA-UNICA-F2.** Falha da releitura automática destrói os filtros e a volta do detalhe, exibindo apenas o erro. A recuperação exige reabertura. `app/templates/core/_drawer_generico.html:48-51`.

## RESPOSTAS

**1.** Quando chega `postos:mudaram`, conteúdo carregado é relido pelos respectivos controles. Se ainda carrega, a pendência aguarda a abertura corrente. Chegadas simultâneas seguem uma dessas duas ordens. Dia, busca submetida e parâmetros de volta são reaproveitados. `app/templates/core/partials/_supervisores_script.html:494-519`, `app/templates/core/partials/_painel_campo_historico.html:2-13`, `app/templates/core/partials/_painel_campo_dia.html:5-9`.
- Outra abertura invalida a pendência anterior pelo número. Fechar limpa a pendência e reabrir consulta novamente. A exceção permanece quando a gravação termina após troca direta sem fechamento, conforme B5. `app/templates/core/_drawer_generico.html:14-16,89-93`, `app/templates/core/partials/_supervisores_script.html:504-510`.

**2.** Fechar cancela o temporizador ainda não disparado. Pedido já enviado continua, podendo registrar erro e escrever numa lista escondida ou destacada. Uma busca posterior invalida a resposta anterior pela série. Não há trava de busca para a próxima abertura. A troca direta conserva o defeito B6. `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-83,262-265,294-295`.

**3.** Pode interromper digitação e escolha de data. A pendência é consumida uma vez por abertura, mas notificações sucessivas podem gerar novos GETs. A validação de um formulário com data inválida também pode impedir a releitura. `app/templates/core/partials/_supervisores_script.html:494-519`, `app/templates/core/partials/_painel_campo_historico.html:7`.
- Outra gaveta é protegida pelos marcadores de conteúdo e pelo número da abertura. Em falha HTTP, aparece a mensagem vermelha da gaveta. `app/templates/core/_drawer_generico.html:14-51`.

**4.** `numeroAberturaDrawer` é escrito na abertura e no fechamento, lido pelo descarte de respostas e pela pendência do Histórico. `historicoPendente` é escrito, comparado e limpo exclusivamente pelo controlador de campo. `app/templates/core/_drawer_generico.html:12-16,89`, `app/templates/core/partials/_supervisores_script.html:494-510`.
- `drawer:fechou` nasce em `app/templates/core/_drawer_generico.html:93` e é lido em `app/templates/colaboradores/partials/_gaveta_posto_script.html:262`, `app/templates/core/partials/_supervisores_script.html:510` e `app/static/js/popover-acao.js:174`.
- `contexto-volta:conteudo` nasce em `app/templates/core/_drawer_generico.html:45,187`, `app/templates/chamados/partials/_js_resolver.html:277`, `app/templates/chamados/painel_gestao.html:583` e `app/templates/core/dashboard2.html:24`. Leitores em `app/templates/core/_posicao_volta.html:164`, `app/templates/chamados/partials/_js_resolver.html:464` e `app/templates/core/partials/_supervisores_script.html:504`. `postos:mudaram` nasce em `app/templates/colaboradores/partials/_gaveta_posto_script.html:243` e é lido em `app/templates/core/partials/_supervisores_script.html:513`.

**5.** As duas cascas incluem a mesma gaveta genérica. Os dois scripts entram na Gestão de campo e somente o do posto também entra no cadastro de Postos, que recebe o cancelamento do temporizador. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/painel_campo.html:21-22`, `app/templates/colaboradores/postos.html:61`.

**6.** Os novos testes exercitam os dois casos de origem, nas duas cascas, com respostas das views reais e requisições conferidas no Chromium. Cobram contagens, filtros, retorno, pedidos e console. `app/core/tests/test_smoke_supervisao_campo.py:466-509,883-965`, `app/core/tests/test_smoke_gaveta_do_posto.py:197-216,289-311`.
- Há uma incompatibilidade estática no cenário pendente: a porta normaliza `Ana` para `ANA`, mas o teste prepara a segunda requisição e espera o campo com `Ana`. Correção de teste da própria obra, sem consumir volta. `app/core/filtro.py:84-85`, `app/core/views_painel_campo.py:93-99`, `app/core/tests/test_smoke_supervisao_campo.py:960-962`. Resultado na pista [nao verificado].
- Nenhuma cobrança antiga afrouxada no diff fornecido. As novas cobram resultados concretos, mas deixam descobertas as trocas diretas de B5 e B6. `app/core/tests/test_smoke_supervisao_campo.py:898-925`, `app/core/tests/test_smoke_gaveta_do_posto.py:296-311`.

**7.** Nenhum proibido de x_2 identificado. As duas alterações de tela reutilizam as portas existentes e o fechamento da gaveta. `app/templates/core/partials/_supervisores_script.html:494-519`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:262-265`.

**8.** B5 e B6 param porque a mesma classe de defeito permanece por portas existentes. F1 e F2 seguem para GESTAO-DE-CAMPO-PAGINA-UNICA-F2 pelo aceite de incômodos sem gravação do item (2). Referências nos achados acima.

## NAO VERIFICADO

- Identidade Git independente e comparação integral dos commits. A cópia não contém `.git`. [nao verificado] [nao verificado]
- Execução dos REDs, mutantes, recorte, suíte, produção, tempos e leitura da junção com GAVETA e CENTRAL-DE-ACAO-LISTA. [nao verificado] [nao verificado]

## 27/12 10:16 · sessao 924bd0945a92 · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 4 | proximo: devolver ao LACO para decidir encerramento ou reducao dentro do teto | onde: app/templates/core/_copiloto.html:156

## 1. Os três bloqueios anteriores

| Bloqueio | Veredito | O que sobra |
|---|---|---|
| B1 — Exposição da conversa antiga | **Parcialmente curado** | A retomada consulta o servidor, mas uma aba continuamente visível ou inicialmente vazia pode escapar da conferência. O histórico antigo ainda pode chegar ao core. `app/templates/core/_copiloto.html:166-172,201-214` |
| B2 — Respostas e ações pendentes | **Parcialmente curado** | As três respostas passam pela conferência, mas ela própria pode chegar atrasada. A pergunta pode comandar uma escrita antes de qualquer conferência de atualidade. `app/templates/core/_copiloto.html:219,265,283-288`, `app/core/views_ia.py:897-938` |
| B3 — Documento antigo destrói conversa vigente | **Parcialmente curado** | Saiu a limpeza incondicional do login. Continua a sobrescrita incondicional durante a inicialização do copiloto. `app/templates/login.html:152`, `app/templates/core/_copiloto.html:149-151` |

### B1 — Exposição residual

Uma sequência continua aberta:

1. A tem uma conversa visível.
2. B assume a sessão pela ponte WebView e chega a uma página com `base_app.html`.
3. O armazenamento permanece com a marca de A.
4. A janela antiga permanece visível, sem evento de armazenamento ou mudança de visibilidade.

O texto de A permanece no DOM. A ponte e a casca alternativa possuem produtores reais. `app/core/views.py:1241-1276`, `app/comunicados/views.py:41-54`, `app/templates/core/_copiloto.html:166-172`

Há também um caminho de envio. `enviar()` lê as seis últimas mensagens e dispara o POST antes da conferência. C-7 descarta o histórico incompatível na passagem à mensageria, mas ele já chegou ao core. `app/templates/core/_copiloto.html:201-219`, `app/core/views_ia.py:933-938`

A ocorrência dessas sequências em produção permanece [nao verificado].

### B2 — A conferência também pode envelhecer

A sequência resposta de A → conferência produzida sob A → troca para B → chegada atrasada da conferência ainda permite desenhar a resposta de A. O código compara a marca devolvida com a marca fixa do documento. `app/templates/core/_copiloto.html:156-164,219,265,288`

Além disso, um documento vencido pode enviar `sim` ou completar um intake sob as credenciais vigentes. A porta processa esses caminhos antes de comparar a marca. O efeito pode estar consumado quando a conferência posterior mandar apagar o painel. `app/core/views_ia.py:897-938`

A ordem adversarial das respostas em navegador real permanece [nao verificado].

### B3 — A destruição mudou de lugar

Uma página de A produzida antes da troca pode executar seu script depois de B iniciar uma conversa válida. `ler()` encontra a marca de B, devolve `null`, e a inicialização grava uma conversa vazia de A e remove o estado aberto. `app/templates/core/_copiloto.html:139-151`

A conferência posterior de B pode confirmar corretamente sua sessão, mas não recupera as mensagens apagadas do armazenamento. `app/templates/core/_copiloto.html:160,166-169`

**B3 continua bloqueando.** A remoção do escritor do login curou somente aquele produtor. `app/templates/login.html:151-153`

## 2. Decisões C-11 a C-18

O pedido formal de x_2 enumera C-11 a C-14. C-15 a C-18 aparecem no desdobramento do construtor em x_4. A correspondência entre os dois documentos é a seguinte.

| Decisão | Veredito |
|---|---|
| C-11 | **Parcial.** A conferência respeita o RBAC, mas as três portas não identificam a autorização com que produziram suas respostas. `app/core/views_ia.py:888-892,951`, `app/chamados/views_cobrar.py:296-339` |
| C-12 | **Parcial.** Existe uma função comum. Ocultação por visibilidade, limpeza e conferência posterior foram implementadas. Faltam proteção anterior ao envio e tratamento das conferências concorrentes. `app/templates/core/_copiloto.html:156-221` |
| C-13 | **Parcial.** Retirada a limpeza do login. Permanece a possibilidade de documento desatualizado substituir a conversa vigente. `app/templates/login.html:152`, `app/templates/core/_copiloto.html:149-151` |
| C-14 | **Parcial.** C-7 foi preservada e há funcionamento com armazenamento bloqueado. A continuidade da sessão válida sofre regressões na indisponibilidade da conferência. `app/core/views_ia.py:938`, `app/templates/core/_copiloto.html:162,169,219-221` |
| C-15 | **Parcial.** A marca incompatível recebe 409. A ausência da marca continua aceita. `app/chamados/views_cobrar.py:290-296` |
| C-16 | **Parcial.** Implementados `visibilitychange` e `storage`. Abertura do painel e perda de foco sem mudança de visibilidade ficam sem conferência própria. `app/templates/core/_copiloto.html:166-172,223-237` |
| C-17 | **Cumprida.** Retirada a remoção das chaves pelo login. `app/templates/login.html:151-153` |
| C-18 | **Cumprida literalmente.** Retiradas `geracao` e `marcaVista`. A validade agora depende da resposta de uma conferência independente. `app/templates/core/_copiloto.html:155-172` |

## 3. A conferência no servidor

A porta exige autenticação, POST e `pode_usar_a_ia()`. A presença de `conferir` no POST devolve a marca antes de interpretar a pergunta, alterar a proposta pendente ou chamar a mensageria. `app/core/views_ia.py:882-911`

| Chamador | Ordem |
|---|---|
| `retomar()` | Oculta o fio e o campo → confere → restaura a visibilidade. `app/templates/core/_copiloto.html:166-172` |
| `enviar()` | Desenha pergunta → envia pergunta e histórico → recebe resposta ou erro → confere → desenha resposta. `app/templates/core/_copiloto.html:201-221` |
| `propor()` | Obtém proposta → confere → desenha texto e botão. `app/templates/core/_copiloto.html:260-280` |
| `executarLote()` | Confere → envia lote marcado → recebe resultado → confere novamente → desenha resultado. `app/templates/core/_copiloto.html:282-293` |

### Resultado da conferência

| Resultado | Consequência |
|---|---|
| 200 com marca igual | Autoriza a continuação, desde que `vencido` ainda seja falso. `app/templates/core/_copiloto.html:160` |
| Marca diferente, 401, 403 ou redirecionamento | Invalidação permanente, limpeza do DOM e rascunho, controles desabilitados. `app/templates/core/_copiloto.html:160-164` |
| 500, 404, erro de rede ou JSON inválido | Alerta e retorno falso. `app/templates/core/_copiloto.html:158-162` |
| Demora indefinida | Continua aguardando. O `fetch` não tem prazo próprio nem cancelamento. `app/templates/core/_copiloto.html:159,169,219-221` |

Todo 403 é interpretado como mudança de conta. Existe 403 real por CSRF e por restrição de plataforma, ambos produzidos fora do RBAC da IA. `app/core/views.py:1227-1237`, `app/core/middleware.py:268-287`

O código também interpreta qualquer redirecionamento como invalidação. A configuração da entrada e o decorador de autenticação sustentam esse caminho. `app/config/settings/base.py:107`, `app/core/views_ia.py:882`

### Conferências simultâneas

Podem devolver testemunhos de momentos diferentes. Uma conferência antiga pode restaurar a visibilidade enquanto outra, mais recente, ainda está pendente. Não há identificação da conferência correspondente ao último evento. `app/templates/core/_copiloto.html:156-172`

Uma invalidação já concluída impede que um sucesso posterior reabilite o documento, graças a `return !vencido`. A proteção começa somente quando a invalidação efetivamente chega. `app/templates/core/_copiloto.html:160-164`

## 4. Regressões na mesma conta

**B4 — Perda de resposta e indisponibilidade do painel.**

| Sequência | Consequência |
|---|---|
| Voltar à aba e imediatamente enviar | O clique é ignorado enquanto o fio estiver oculto. O rascunho permanece, mas o botão pode parecer disponível. `app/templates/core/_copiloto.html:168-169,202-204` |
| Perder a rede durante a retomada | Fio e campo continuam ocultos. O retorno da rede, sozinho, não dispara recuperação. `app/templates/core/_copiloto.html:162,166-172` |
| Receber a resposta e falhar somente a conferência | A resposta é descartada. A pergunta permanece e o botão volta a aceitar envios. `app/templates/core/_copiloto.html:204,219-221` |
| Fechar e reabrir após falha | `abrirPainel()` não repete a conferência nem restaura a visibilidade. `app/templates/core/_copiloto.html:223-235` |
| Receber 403 por CSRF | Pode perder DOM e rascunho da sessão válida, com aviso incorreto de mudança de conta. `app/core/views.py:1233-1237`, `app/templates/core/_copiloto.html:161-164` |
| Outra aba da mesma conta grava mensagens | Cada evento de `hxIaFio` provoca ocultação e nova conferência, mesmo que a marca seja a mesma. `app/templates/core/_copiloto.html:166-177` |

O próprio R7 cobra expressamente o descarte da resposta quando falha a conferência e aceita o painel oculto até outra alternância de aba. Confirma-se pelo código uma redução da continuidade prometida por C-14. `app/core/tests/test_copiloto_conversa_por_sessao.py:196-202`

O aviso de falha pode aparecer repetidamente. Cada conferência malsucedida chama `window.alert()` enquanto `vencido` for falso. `app/templates/core/_copiloto.html:156-162`

A manifestação desses casos no navegador real permanece [nao verificado].

## 5. O lote

**B5 — O lote pode ser executado e ficar sem confirmação, com o botão travado.**

O botão da proposta é desabilitado imediatamente no clique. Se a escrita for realizada e a conferência posterior falhar, o código retorna antes de escrever `Feito`, sem reabilitar o botão. `app/templates/core/_copiloto.html:254,283-293`

O servidor pode ter validado os casos, com o autor registrado, enquanto a pessoa recebe apenas o alerta de falha. `app/chamados/views_cobrar.py:296-302`, `app/chamados/services/validacao.py:1255-1279`

Quanto à origem das referências:

| Pedido | Resultado pelo código |
|---|---|
| Marca de A, sessão de B | 409 antes do escritor, se B passar pelo RBAC. `app/chamados/views_cobrar.py:282-296` |
| Sem marca, sessão de B | Segue para o escritor normalmente. `app/chamados/views_cobrar.py:291-296` |
| Marca de B com refs anteriormente obtidas por A | Pode validar. A marca identifica a sessão corrente, sem vincular as referências a quem montou a proposta. `app/chamados/views_cobrar.py:291-296,323-337` |

O pedido legado é um caminho real. O próprio teste antigo envia somente `refs` e cobra a validação no nome do usuário corrente. `app/chamados/tests/test_validar_lote.py:81-106`

Uma página aberta antes do pouso conserva esse formato. Se outra conta autorizada assumir o navegador, a porta aceita as referências antigas sob a identidade vigente. O escritor continua reclassificando os casos e aplicando suas guardas. `app/chamados/services/validacao.py:1235-1270`

**O que a pessoa lê:** a porta devolve `Conta mudou.` no JSON de erro 409. O navegador descarta o corpo e transforma o erro em `http 409`. Se a conferência confirmar a mudança, aparece `A conta mudou. Recarregue a pagina.`. Se confirmar a marca corrente, aparece `Nao consegui validar agora (http 409).` `app/chamados/views_cobrar.py:291-292`, `app/templates/core/_copiloto.html:164,287-293`

## 6. Censo de escritores e leitores

| Elemento | Escritores e leitores encontrados |
|---|---|
| Marca canônica | `marca_conversa()` deriva sessão, usuário e permissões ordenadas. `app/core/ia_acoes.py:72-78` |
| Marca do documento | `estado_ia()` entrega a marca ao HTML. `app/core/context_processors_ia.py:32-33`, `app/templates/core/_copiloto.html:138` |
| Marca recebida pelo servidor | Conferência, saneamento do histórico e validação do lote. `app/core/views_ia.py:891-892,933-938`, `app/chamados/views_cobrar.py:291` |
| `hxIaFio` | Inicialização, gravação, encerramento, restauração, envio e evento de armazenamento. `app/templates/core/_copiloto.html:138-209` |
| `hxIaAberto` | Inicialização, encerramento, abertura, restauração do painel e X. `app/templates/core/_copiloto.html:138-151,180-183,223-240` |
| `conferir` | Escritor no navegador e leitor na porta `ia_perguntar`. `app/templates/core/_copiloto.html:157`, `app/core/views_ia.py:891` |
| Consumidores de teste | Simulador Node, POST real da conferência e stub Chromium. `app/core/tests/test_copiloto_conversa_por_sessao.py:20-57,82-85`, `app/core/tests/test_smoke_clique_ia_perguntar.py:62,156` |

O significado da marca diverge entre três consumidores:

- No chat, marca ausente ou incompatível permite processar a pergunta, descartando o histórico. `app/core/views_ia.py:893-938`
- No lote, marca ausente permite escrever. Marca presente e incompatível impede a escrita. `app/chamados/views_cobrar.py:291-296`
- No navegador, marca igual na conferência permite desenhar a resposta. `app/templates/core/_copiloto.html:160,219`

Também existe uma diferença entre a autorização representada pela marca e a autorização contextual de chamados. A marca contém o conjunto de permissões, enquanto a porta de lote consulta competências departamentais. Uma mudança de competência pode preservar o mesmo conjunto de permissões. `app/core/ia_acoes.py:77-78`, `app/chamados/utils.py:47-83`, `app/colaboradores/mixins.py:126-151`

## 7. Consultas e pedidos adicionais

A leitura sustenta a ausência de consulta adicional pela derivação da marca nas páginas comuns. O usuário comum já passa por `get_all_permissions()` e o superusuário dispensa essa leitura. Existe teste específico de contagem com três tipos de conta. `app/core/context_processors_ia.py:32-33`, `app/colaboradores/mixins.py:322-332`, `app/core/ia_acoes.py:77`, `app/core/tests/test_copiloto_conversa_por_sessao.py:276-288`

| Operação | Pedidos adicionais |
|---|---:|
| Pergunta | 1 conferência após a resposta ou erro. `app/templates/core/_copiloto.html:213-221` |
| Proposta de lote | 1 após a proposta. `app/templates/core/_copiloto.html:263-280` |
| Execução de lote | 2, uma antes e outra depois. `app/templates/core/_copiloto.html:283-293` |
| Sair e retornar à aba com conteúdo | 1 na retomada. `app/templates/core/_copiloto.html:166-171` |
| Aba vazia e fechada | 0. `app/templates/core/_copiloto.html:167` |
| Gravação de mensagem em outra aba | 1 por aba que receba o evento e satisfaça a condição de retomada. `app/templates/core/_copiloto.html:166-177` |

Uma pergunta com resposta pode, portanto, gerar dois eventos adicionais de armazenamento nas demais abas, além da sua conferência própria. `app/templates/core/_copiloto.html:173-177,199,204,219`

Cada conferência paga uma requisição Django completa, com sessão no banco, autenticação, middleware, RBAC e derivação da marca. Ela retorna antes dos serviços de IA e da classificação do lote. `app/config/settings/base.py:54-67,143`, `app/core/views_ia.py:888-892`

Quantidade exata de SQL e latência por conferência [nao verificado].

## 8. Import entre apps

O novo import estabelece `chamados → core.ia_acoes`. A direção inversa já existe nas chamadas do chat ao escritor de chamados. `app/chamados/views_cobrar.py:13`, `app/core/views_ia.py:182-189`

Não há ciclo direto introduzido entre esses dois módulos pela leitura de `ia_acoes.py`, que mantém seu mapa e importa `tem_acao` e `salted_hmac` localmente. `app/core/ia_acoes.py:63-78`

Há uma divergência importante nos testes. O lote importa a função diretamente, enquanto contexto e chat consultam o atributo do módulo. O teste que substitui `core.ia_acoes.marca_conversa` por uma função que devolve vazio alcança o chat, mas não substitui a referência já importada pelo lote. `app/chamados/views_cobrar.py:13,291`, `app/core/views_ia.py:933`, `app/core/tests/test_copiloto_conversa_por_sessao.py:245-246`

A execução dos imports em conjunto permanece [nao verificado].

## 9. Testes e defeitos plantados [nao verificado]

As asserções abaixo possuem relação com os defeitos anunciados em x_9. O resultado efetivo de cada plantio permanece [nao verificado].

| Defeitos | Cobrança encontrada |
|---|---|
| M01, M08, M12 | Invalidação e ocultação na retomada. `app/core/tests/test_copiloto_conversa_por_sessao.py:142-153` |
| M02, M03, M04 | Descarte das três respostas atrasadas. `app/core/tests/test_copiloto_conversa_por_sessao.py:155-163` |
| M05 | 409 e ausência de validação com marca antiga. `app/core/tests/test_copiloto_conversa_por_sessao.py:169-187` |
| M06 | Botão vencido deixa de chamar a porta. `app/core/tests/test_copiloto_conversa_por_sessao.py:165-167` |
| M07 | Login atrasado preserva o armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:248-259` |
| M09 | Falha de rede impede desenho e preserva o guardado. `app/core/tests/test_copiloto_conversa_por_sessao.py:196-202` |
| M10, M14 | Conferência preserva proposta e respeita RBAC. `app/core/tests/test_copiloto_conversa_por_sessao.py:204-221` |
| M11 | Histórico de marca incompatível é descartado. `app/core/tests/test_copiloto_conversa_por_sessao.py:223-246` |
| M13 | JSON de execução contém a marca. `app/core/tests/test_copiloto_conversa_por_sessao.py:163` |

### Parte do contrato sem prova

- A troca pela ponte real e a retirada de setor pela porta real. R1/R2 usam login de teste, alteração direta de permissões e troca de índice no simulador. `app/core/tests/test_copiloto_conversa_por_sessao.py:87-90,142-153`
- Conferências atrasadas ou fora de ordem. O simulador resolve imediatamente a conferência e adia somente os pedidos de negócio. `app/core/tests/test_copiloto_conversa_por_sessao.py:34-42`
- Documento administrativo antigo executado depois da abertura da conversa vigente. R5 executa somente o script do login atrasado. `app/core/tests/test_copiloto_conversa_por_sessao.py:248-261`
- Lote legado de A executado por B sem marca. R4 sempre envia uma marca. `app/core/tests/test_copiloto_conversa_por_sessao.py:181-187`
- Escrita realizada seguida de falha da segunda conferência do lote. `app/core/tests/test_copiloto_conversa_por_sessao.py:155-163,196-202`
- CSRF real, 500, dois retornos concorrentes, perda de foco sem mudança de visibilidade e clique durante retomada [nao verificado]. O simulador dispõe de cookie vazio, conferência imediata e eventos manuais. `app/core/tests/test_copiloto_conversa_por_sessao.py:31-50`

### O teste antigo perdeu cobrança? [nao verificado]

O teste da aba velha ficou mais exigente ao proibir novos POSTs depois da invalidação. O teste de armazenamento perdeu a asserção de limpeza imediata e a segunda preparação de rascunho que existia em x_6. A invalidação agora é assíncrona e permanente. `app/core/tests/test_copiloto_conversa_por_sessao.py:122-140`

O smoke Chromium conserva a pergunta digitada, o POST real ao backend e a resposta. Entretanto, a conferência foi excluída do registro de pedidos e recebe sucesso incondicional do stub. O smoke continua provando o envio da pergunta, com cobertura parcial do novo protocolo. `app/core/tests/test_smoke_clique_ia_perguntar.py:59-74,194-211,231-242`

## 10. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

**Continua bloqueada.**

A porta de ausência já converte `AusenciaInvalida` em resposta textual do copiloto. A obra vizinha pretende enriquecer essa mensagem com número, tipo, período e situação da ausência conflitante. `app/core/views_ia.py:1004-1026`, `app/docs/BACKLOG.md:833`

O encaminhamento do histórico incompatível à mensageria está protegido por C-7. Permanecem a exposição no DOM antigo, a janela entre uma conferência e sua chegada e o envio anterior à conferência. `app/core/views_ia.py:938`, `app/templates/core/_copiloto.html:156-172,201-219`

Além disso, após logout ou invalidação, o guardado antigo permanece no armazenamento até outra inicialização que o substitua. Uma entrada pela casca sem copiloto não executa essa limpeza. `app/templates/login.html:152`, `app/templates/core/_copiloto.html:149-164`, `app/comunicados/views.py:53`

A medida registra sete POSTs bem-sucedidos, quatro contas usuárias e um par compartilhado entre os quatro pares usuários do copiloto. No universo geral, 21 de 2.481 pares eram compartilhados, aproximadamente 0,85%. `x_8_medida.txt:1-6`

Trocas efetivas de conta, exposições consumadas e quantidade de pess

[truncado em 20000 de 23785 caracteres]

## 27/12 10:15 · sessao cad6e36c63e4 · SMOKE-NAVEGADOR-NAO-FECHA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 10 | commit 35b597cd786e64a9ed4222574076f79ef0268867 | proximo: decidir pelo teto da obra e colher as certificacoes | onde: app/core/tests/smoke_feriado_chromium.js:271

## Bloqueios

### B3.1 — O sinal principal ainda pode ser perdido

A sequência abaixo permanece aberta:

1. Chega `Runtime.executionContextCreated`.
2. Chega o binding com o veredito.
3. Chega `Page.frameNavigated`.

O contexto é cadastrado, mas enquanto `documento` estiver indefinido, `contextoPrincipal` também estará. O binding é descartado. O observador conserva o texto em `anterior` e pode nunca republicá-lo. `app/core/tests/smoke_feriado_chromium.js:252-275,369-379`.

O novo dublê testa somente contexto → documento → binding. `app/core/tests/test_smoke_veredito_encerra.py:68-74,274-275`.

**Regressão possível:** na troca de documento, o sinal anteriormente aceito também é apagado pela mudança de contexto. Se o novo sinal for descartado, a leitura que antes ainda poderia consultar o documento corrente deixa de acontecer. `x_5_diff_da_volta_2.diff`, `app/core/tests/smoke_feriado_chromium.js:256-271`.

A ocorrência dessa ordem no Chromium real [nao verificado].

**Bloqueia:** a entrega do veredito ainda depende da ordem dos avisos.

**Menor correção:** conservar o sinal por contexto até identificar o documento principal. Acrescentar a sequência com binding anterior ao frame.

### B3.2 — A leitura ainda pode publicar um estado ultrapassado

A identidade do documento e do contexto é conferida antes e depois da avaliação. Entretanto, se o nó voltar a pendente durante a leitura, dentro do mesmo contexto, a resposta anterior continua autorizada a publicar. `app/core/tests/smoke_feriado_chromium.js:78-95`.

O observador, ao encontrar estado pendente, somente redefine `anterior`. Também não comunica a invalidação ao driver. Uma republicação final recebida durante a avaliação pode ser ignorada pela publicação do resultado anterior. `app/core/tests/smoke_feriado_chromium.js:274-276,372-377`.

Outra sequência permanece possível: avaliação em curso → documento substituído → novo binding → resposta da avaliação antiga nunca chega. `assentando` continua verdadeiro, impedindo nova leitura até o prazo externo. `app/core/tests/smoke_feriado_chromium.js:87-92,136,257-260`.

Ocorrência dessas sequências no navegador real [nao verificado].

**Bloqueia:** permanece incompleta a garantia de devolver o veredito corrente, especialmente quando a sonda volta a pendente.

**Menor correção:** comunicar a invalidação do veredito e conferir sua atualização durante a avaliação. Desvincular a espera da avaliação pertencente ao contexto destruído.

### B4 — A prova do pedido necessário retido ainda admite verde indevido [nao verificado]

O caso positivo tem uma testemunha adequada. Cria o colaborador, usa a resposta da busca real e exige exatamente um POST com tipo e identificador corretos. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:158-172,194-200`.

O negativo apenas exige uma exceção de prazo de oito segundos. Essa mesma exceção pode ocorrer:

- Antes de terminar a construção do processo. `app/core/tests/smoke_processo.py:19-33`.
- Depois de abrir o processo, sem executar a sonda ou alcançar a busca. `app/core/tests/smoke_processo.py:54-77`.
- Por perda do binding descrita em B3.1. `app/core/tests/smoke_feriado_chromium.js:271`.

O stub efetivamente oferece uma promessa sem resolução. Porém, o teste não exige evidência de que essa linha foi alcançada. Além disso, o caso positivo usa a fixture com colaborador e o prazo padrão, enquanto o negativo usa oito segundos e outra fixture. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59,194-204`.

**Bloqueia:** falta a prova específica da garantia literal de x_1, mantida obrigatória por x_3.

**Menor correção:** usar a mesma fixture e testemunhar o pedido efetivamente retido antes de aceitar a expiração. A infraestrutura existente já permite observar e reter pedidos. `app/core/tests/navegador_com_portas.py:139-179`.

## Conferência restante de B3

| Sequência | Resultado da leitura |
|---|---|
| Sinal antes da resposta de `Page.navigate` | Conservado quando o contexto principal já foi identificado. `app/core/tests/smoke_feriado_chromium.js:135,270-276,358-360` |
| Contexto depois do documento | Cadastrado e associado. `app/core/tests/smoke_feriado_chromium.js:233-254` |
| Contexto antes do documento | Corrigida a ordem do dublê. Persiste B3.1. |
| Troca durante a observação | Cancela a janela anterior e permite outra observação. `app/core/tests/smoke_feriado_chromium.js:140-149,257-260` |
| Troca durante a avaliação | Descarta resposta pertencente à identidade anterior. Persiste B3.2. `app/core/tests/smoke_feriado_chromium.js:78-95` |
| Documento carregando sem nó | Continua pendente até `readyState === 'complete'`. `app/core/tests/smoke_feriado_chromium.js:363-366` |
| Nó removido definitivamente | Publica ausência após sinal válido anterior. `app/core/tests/smoke_feriado_chromium.js:274-275,372-379` |
| Nó novamente pendente | Aguarda novo sinal se a avaliação encontrar a pendência. Persiste a corrida B3.2. |
| Republicação contínua | Os bindings não reiniciam a janela do mesmo documento. `app/core/tests/smoke_feriado_chromium.js:136-149,276` |
| Iframe antes ou depois | Observador restrito ao topo e binding filtrado pelo contexto principal. `app/core/tests/smoke_feriado_chromium.js:271,370` |
| Erro de avaliação após troca já conhecida | Descartado pelo tratamento da identidade obsoleta. `app/core/tests/smoke_feriado_chromium.js:144-147` |
| Publicação dupla | A guarda `encerrando` precede a publicação. `app/core/tests/smoke_feriado_chromium.js:58-71` |

O driver DOM depende do prazo externo. O helper encerra e confere o grupo de processos. Processo efetivamente sobrevivente [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:384-390`, `app/core/tests/smoke_processo.py:49-87,113-128`.

## B5 — Folga e assistente

**Fechado quanto às janelas solicitadas.**

- Folga: todas as chamadas de `clica` observam 4.000 ms. O submit atualiza `r.post` e republica o JSON mesmo após a conclusão inicial. `app/escala/tests/test_smoke_clique_folga_calendario.py:54-66,210-219`.
- As aberturas de repetição conservam zero ms e medem estado da grade e modal. `app/escala/tests/test_smoke_clique_folga_calendario.py:157-164,198,232-239`.
- Assistente: todas as aberturas observam 4.000 ms. Cada POST capturado atualiza o texto, e o leitor seleciona `posts[-1]`. `app/escala/tests/test_smoke_clique_wizard_preview.py:58-71,124-139,178-184`.
- A sonda da folga agora exige o envio de 1.500 ms. O novo teste do assistente exige ausência da quarta-feira no último preview após o segundo clique. `app/escala/tests/test_smoke_clique_folga_calendario.py:408-421`, `app/escala/tests/test_smoke_clique_wizard_preview.py:205-209`.

A prova do assistente ficaria mais discriminante se exigisse também o preview intermediário com quarta-feira marcada. Hoje cobra somente o último. `app/escala/tests/test_smoke_clique_wizard_preview.py:205-209`.

## Fidelidade do dublê e risco para as certificações

O dublê executa o observador verdadeiro em VM, mas simula explicitamente as mutações, o carregamento e a ordem dos eventos CDP. `app/core/tests/test_smoke_veredito_encerra.py:48-75`.

- R2, remoção do nó, é sincronizado com a avaliação. `app/core/tests/test_smoke_veredito_encerra.py:95-97,158`.
- Os casos de carregamento e iframe dependem da separação entre 200 e 800 ms. Máquina ocupada pode permitir que um mutante chegue à avaliação somente depois de `FINAL`. `app/core/tests/test_smoke_veredito_encerra.py:92,115-117,265-278`.
- A prova da segunda observação depende dos 150 ms contra a janela de 500 ms. O mesmo risco temporal existe. `app/core/tests/test_smoke_veredito_encerra.py:148-154,271-272`.
- A ordem real dos avisos do Chromium e a queda efetiva desses mutantes [nao verificado].

A menor correção das provas temporais é comandar as transições pelo diálogo CDP do próprio dublê, como já acontece na remoção do nó.

## Regressões fora dos arquivos alterados

- **Geofence:** o MORDE aceita legitimamente `None` quando a navegação leva a sonda embora. A perda de sinal de B3.1 pode transformar esse resultado esperado em expiração. `app/core/tests/test_smoke_chromium_fio_geofence.py:181-201`. Ocorrência na inteira [nao verificado].
- **O122:** a recarga é real, com `location.reload()`. O primeiro documento fica pendente e o segundo publica usando `window.name`. Continua com observação zero. O caminho funciona se o binding do segundo documento for aceito. Está exposto a B3.1. `app/escala/tests/test_o122_etapa2_clique.py:28-36,113-121,185-189,219-221`.
- **Recarga por GET interceptado:** permanece no modo sem `dom`, com controle próprio de loader, contexto, aceite do GET e medição. Não identifiquei mudança funcional nessa decisão. `app/core/tests/test_smoke_clique_ausencia_efeito.py:193-207`, `app/core/tests/smoke_feriado_chromium.js:156-158,241-244,262-277`.

## Asserções e declarações do construtor

Nenhuma asserção de negócio de Folga ou Wizard foi suprimida no diff fornecido. A asserção do envio tardio foi fortalecida. `app/escala/tests/test_smoke_clique_folga_calendario.py:418-421`.

Duas provas do dublê passaram da observação padrão de 4.000 ms para 200 ms, mantendo a comparação com `FINAL`. Essa mudança introduz a dependência temporal descrita acima. `app/core/tests/test_smoke_veredito_encerra.py:251-263`.

Em x_4:

- D-1, D-3, D-6, D-7, D-8 e D-10 são confirmados pelas condições e alterações citadas.
- D-2, D-4 e D-5 são parciais, conforme B3.1 e B3.2.
- D-9 confirma a construção dos dois cenários. A especificidade da prova negativa permanece incompleta, conforme B4.
- D-11 confirma a preservação textual examinada. A eficácia sob carga [nao verificado].

## Fila — dez itens do saldo

| Item | Destino e julgamento |
|---|---|
| B2 | Selo. As formas adicionais de argv seguem descobertas, agora com limitação declarada. `app/core/tests/test_selo_smoke_processo.py:1-4,481-494`. |
| B4/B6 | Pautas. Falha HTTP confundida com carga vazia e identidade da pauta. Preexistência registrada em x_3. `app/templates/core/_copiloto.html:360-364,513-525`. |
| B4 ampliação | Porta comum. Método de `/hora/` e fiscalização geral dos recursos. `app/core/tests/test_smoke_chromium.py:111-125`. |
| B7 | Console. Identidade individual dos erros esperados. `app/core/tests/test_smoke_chromium.py:186-196`. |
| B8 | Helper de processos. Vida útil do perfil durante lançamento tardio. `app/core/tests/smoke_processo.py:23-34,130-148`. |
| F1 | Sondas. Prazos internos. `app/core/tests/test_smoke_clique_excluir_feriado.py:61-68`. |
| F2 | Selo. Cobertura de JavaScript. `app/core/tests/test_selo_smoke_processo.py:1-4`. |
| F3 | Troca. Respostas invertidas e acessibilidade. `app/ponto/tests/test_o10d_troca_no_navegador.py:121-137`. |
| F4 | Manutenção. Comentários anteriores à migração. `app/core/tests/test_hx_nao_se_captura_no_load.py:126`. |
| F5 | Code. Certificação das provas temporais, mutantes, inteira e medida da obra. `CLAUDE.md:175-178`. |

Regressão adicional demonstrada nesses itens do saldo [nao verificado]. A garantia literal do pedido necessário continua bloqueando em B4.

A cópia contém o registro original em `app/docs/BACKLOG.md:3065`. A presença do registro separado do saldo nesta cópia [nao verificado].

## Encaminhamento

O recorte pode revelar os mutantes temporais sobreviventes ou o falso verde de B4. A inteira pode revelar perda de veredito especialmente em Geofence e O122, pelos caminhos citados. Resultados das duas execuções [nao verificado]. [nao verificado]

O teto de duas voltas foi atingido. Cabe decidir entre redução que efetivamente cumpra o contrato ou encerramento da obra, conforme `CLAUDE.md:231-235`.

## 27/12 10:15 · sessao e34042e9608c · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: emendar contrato e pedido da fatia 1, respeitada a vez | onde: CLAUDE.md:31 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | vez verde | proibido verde | pronto verde [nao verificado]

## DIVERGENCIA

Nenhuma regra viva contrariada sem autorização. O aval é compatível com o escopo literal exigido pelo CLAUDE.md:31.

## OBSERVACAO

1. **Item (1).** Respeita «Sem acao, sem botao» (app/docs/LEIS-UI.md:39). Escrever a parcial até `min(ontem, data da saída)`, inclusive para data registrada ainda sem efetivação. A gaveta já aplica esse limite em app/relatorios/cartao_pela_celula.py:37. Respeitar também o encerramento real do turno (.claude/skills/ponto-e-escala/SKILL.md:12).
2. **Item (2).** Cumpre «TESTEMUNHA LE, NAO RECALCULA» (CLAUDE.md:14) e L-095 (app/docs/LEIS.md:115). A tradução deve preservar a identidade da pessoa pelo cadastro, conforme L-080 (app/docs/LEIS.md:109).
3. **Item (3).** Cumpre «Tela e acao consultam a MESMA funcao» (app/docs/LEIS-UI.md:23). Comparar dentro da trava de entrega, incluindo linhas, exclusões e elegibilidade. O mensal e a marca externa já usam essa trava (app/folha/views.py:164 e app/folha/services/competencia_paga.py:101).
4. **Item (4).** Compatível com a segunda fatia. O total por pessoa deve sair das próprias linhas, conforme «CONTADOR == UNIVERSO» (app/docs/LEIS-UI.md:12). Guardar a empresa usada e a associação das linhas à pessoa para traduzir posteriormente arquivos coletivos (app/folha/pdf_export.py:69).
5. **Item (5).** A alteração cabe no ponto exato que fornece simultaneamente rótulo e título da gaveta (app/folha/views_gestao.py:40). O smoke que seleciona o texto precisa acompanhar a mudança (app/folha/tests/test_smoke_gestao_folha.py:83).
6. **Vez e teto.** Preservados. Considerar também a ordem atualizada de construção da parte A (app/docs/CORTES.md:2519) e o portão de pouso da parte B após a entrega da competência 12 nas três empresas (x_6_aval_gaveta_e_rescisao.txt:17).
7. **Proibido.** Compatível com L-095, L-080 e as zonas invioláveis (app/docs/LEIS.md:109,115 e CLAUDE.md:123). A decisão de HE continua pela porta existente (app/ponto/portas/he.py:178). A exceção ao DINHEIRO item 3 já foi autorizada (app/docs/CORTES.md:496).
8. **Pronto.** Acrescentar casos adversariais de batida sem lavratura, turno atravessando meia-noite, ausência de permissão, arquivo vazio e mudança somente nas exclusões. RED, censo e rito de mão única continuam exigidos (CLAUDE.md:21,163,177 e .claude/skills/fila-e-dossie/SKILL.md:34).

**Compatibilização dos textos herdados — pergunta 2:**

- x_2_contrato.md:14, «sem a conta do dia lavrada [...] não gera». Substituir pela definição do item (1b), preservando as demais condições do contrato.
- x_2_contrato.md:42, «com o link de hoje para decidir». Atualizar para decisão na própria gaveta, conforme x_6_aval_gaveta_e_rescisao.txt:11.
- Em x_1_aval.txt:7, explicitar que a marca de paga fora barra a primeira geração. A exceção da correção continua valendo conforme x_4_aval_trava_por_pessoa.txt:7.
- Em x_1_aval.txt:8, trocar «o que foi enviado» por «o que foi gerado». O arquivo guardado comprova sua geração. A importação pertence ao Domínio (.claude/skills/dinheiro-e-exportacao/SKILL.md:46).
- As emendas de identidade, guarda e trava por pessoa permanecem compatíveis (app/docs/CORTES.md:494-496).

## RESPOSTAS

**3. Dia da saída lavrado.** Existe o juiz D4, `status_do_dia_lavrado`, registrado em app/core/juizes.py:208 e implementado em app/ponto/status_dia.py:201. Distingue lavrado, relógio, ausência de célula e ausência de lavratura (app/ponto/status_dia.py:282-326).
- O carimbo do cartório é `CelulaDia.julgada_em`; NULL significa célula na fila (app/escala/models.py:1898-1903).
- A lavratura monetária é outra evidência, consultável por `linhas_do_periodo` (app/ponto/services/dia_pago.py:917). Não encontrei juiz único que reúna exatamente as condições do novo aval.
- A informação da rescisão atualmente suprime a ausência de célula no próprio dia da demissão (app/folha/export.py:1474-1486). O aval passa a exigir que ela apareça como informação quando também não houver batida, sem impedir a geração por esse motivo.

**4. Tradutor.** `traduzir_texto(conteudo, empresa_id, total_declarado=0)` aceita TXT recém-montado ou guardado, resolve rubricas da empresa e globais, quantidades e datas de falta (app/folha/pdf_export.py:69-140). Serve uma pessoa por chamada. Falta fornecer sua identidade diretamente, pois o tradutor atualmente procura o nome pelo código Domínio, sujeito a duplicidade ou alteração cadastral (app/folha/pdf_export.py:142-149).

**5. Montagem.** A rescisão possui atualmente emissão de PDF (app/folha/urls.py:11-17). A autoridade das linhas TXT é `montar_linhas_export` (app/folha/export.py:804), chamada pela geração mensal, PDF de validação, regerador, vigia e simulador (app/folha/views.py:261, app/folha/validacao_pdf.py:66, app/folha/management/commands/regerar_txt_dominio.py:90, app/folha/services/vigia_txt.py:232 e app/folha/management/commands/simular_folha.py:134).
- A montagem não grava, aceita fechamentos injetados, mas não aceita data final e busca faltas na competência inteira (app/folha/export.py:812-851).
- Já existem leitores por intervalo de dias lavrados e faltas decididas (app/ponto/services/dia_pago.py:621 e app/folha/export.py:169). São os pontos de reaproveitamento para o recorte.

**6. Comparação no clique.** Há precedente direto na autorização de HE por período. `confirmar` compara o DIFF mostrado com o produzido dentro da transação e desfaz integralmente o ato se divergir (app/ponto/services/autorizacao_he_periodo.py:330-356). O TXT também dispõe de serialização e hash canônicos (app/folha/export.py:553-570).

**7. Nome.** O rótulo alimenta a barra compartilhada (app/templates/core/_barra_gestao.html:67) e o título do drawer (app/templates/core/_drawer_generico.html:18). O smoke novo seleciona «Rescisão» literalmente (app/folha/tests/test_smoke_gestao_folha.py:83). A tela antiga tem texto próprio, assim como o chip da classificação e seus testes (app/templates/folha/index.html:16, app/folha/retrato_folha.py:353 e app/folha/tests/test_gestao_folha.py:123,176).

**8. Tamanho.** A fatia 1 ganha estados de prévia, recorte temporal, tradução, comparação concorrente, leitura da cópia guardada, comparação da correção e provas adicionais (x_1_aval.txt:5-15). O teto continua formalmente válido. Se a segunda volta bloquear, prevalece o encerramento previsto, conforme x_2_contrato.md:96 e CLAUDE.md:277-281. A suficiência prática das duas voltas é [nao verificado].

## NAO VERIFICADO

- Quantos desligados não têm célula especificamente no dia da saída. Os 6 casos sem dia lavrado do contrato não permitem deduzir essa quantidade.
- Registro local dos cortes RESCISAO-PREVIA-2712-0925 e GAVETA-E-RESCISAO-2712-0700. Conferidos pelos anexos fornecidos.
- Entrega da competência 12 nas três empresas, estado atual da fila e resultados das futuras provas. [nao verificado]

## 27/12 10:13 · sessao c5685f3e7e0f · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar o aval e abrir a terceira volta na vez autorizada | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma nas regras consultadas, respeitados os limites literais do corte Ronald. CLAUDE.md:212-216.

**OBSERVACAO**

1. **Teto e LACO.** A emenda expressa de 2 para 3 voltas e a dispensa do LACO são válidas nesta obra. A regra exige teto escrito, e há precedente de última volta excepcional. Permanecem os REDs de B4 e B6. CLAUDE.md:24-25,214-216,277-281; app/docs/CORTES.md:1311-1314.

2. **Aceite.** O item (2) é válido como aceite particular. Sua enumeração de paradas não esgota literalmente o PRINCIPIO, que também manda bloquear bug provado no caminho da fatia, dano sem volta, entrega obrigatória incompleta e dúvida. Esses portões continuam vigentes pela ressalva expressa do próprio aval. CLAUDE.md:26-27,166-174.

3. **Triagem.** Só recebe o aceite o achado efetivamente enquadrado nos limites do item (2). A sessão confere cada achado, registra classe, motivo, destino e referência. O destino CENTRAL-DE-ACAO-LISTA-DEPOIS já existe. .claude/skills/cura-e-selos/SKILL.md:42-45; app/docs/BACKLOG.md:3054.

4. **VEZ.** A prioridade da lista é compatível com x_4 e preserva o passo da página única em voo. Mantêm-se o limite de vagas e a guarda de arquivo comum. `estrutura.py` exige que a última obra a pousar se junte sobre a primeira. .claude/skills/fila-e-dossie/SKILL.md:35; app/docs/CORTES.md:2363,2520.

5. **Recorte.** Pode aproveitar as provas não afetadas. Refaz os testes e defeitos plantados atingidos, inclusive por dependência indireta, e passa pela volta do meio. A inteira certifica a árvore final do comboio. CLAUDE.md:150-154; .claude/skills/raias-e-pouso/SKILL.md:41-45; .claude/skills/suite-e-pistas/SKILL.md:46.

6. **Proibido.** Compatível com o escopo literal. Continuam exigíveis as autoridades únicas, a igualdade entre contador e universo e o feedback obrigatório. CLAUDE.md:13-15,30-31,33-34; app/docs/LEIS-UI.md:12-15,52-55.

7. **Pronto.** Acumula o Pronto anterior, as correções D1–D3, a leitura final exigível e a prova dos dois casos novos. Continua obrigatório o verificador de import tardio quando houver alteração de Python de produção. Nenhum outro corte localizado exige emenda para esta volta. app/docs/CORTES.md:2154-2157,2170-2174,2343-2350,2449,2472,2493.

8. Uma janela de leitura excedeu o limite solicitado de aproximadamente 120 linhas (CLAUDE.md:142-290).

**NAO VERIFICADO**

- Registro dos avais das 09:15 e 09:25 de 27/12 na cópia, estado efetivo das vagas, B3 e arquivos em voo. [nao verificado]
- Resultado do recorte v2/r1, REDs executados, defeitos plantados e registro dos cinco saldos do laudo x_3. [nao verificado]
- Impacto em produção, cura efetiva de B4/B6 e certificação do pouso. [nao verificado] [nao verificado]

## 27/12 09:23 · sessao 90147d4b099e · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs e mutantes, depois verificador | onde: app/templates/core/partials/_supervisores_script.html:494

### Decisões

- C-1 — Histórico e dia a dia reutilizam seus controles de abertura. `_supervisores_script.html:495-501`.
- C-2 — A releitura pendente aguarda o conteúdo da abertura corrente e é consumida uma vez. `_supervisores_script.html:502-508`.
- C-3 — O fechamento impede a releitura e limpa a pendência. `_supervisores_script.html:496,510`.
- C-4 — Sucesso, recusa e falha continuam pelo aviso comum. `_gaveta_posto_script.html:146-167,243`.
- C-5 — O fechamento cancela o temporizador da busca. `_gaveta_posto_script.html:263`.
- C-6 — A trava dos quadros permanece em sua porta original. `_supervisores_script.html:161-195`.

### REDs

Motivos previstos pela leitura estática, execução [não verificado].

- R1 — Na BASE, a contagem permanece antiga após a gravação. `test_smoke_supervisao_campo.py:921`.
- R2 — A lista atrasada permanece antiga quando chega. O teste exige também a preservação da busca. `test_smoke_supervisao_campo.py:910-925`. [nao verificado]
- R3 — Contraprova que deve passar na BASE e reprovar o mutante que atualiza a gaveta fechada. `test_smoke_supervisao_campo.py:915-919,954`.
- R4 — Na BASE, o temporizador executa `buscar()` sobre uma raiz ausente. `test_smoke_gaveta_do_posto.py:289-311`, `_gaveta_posto_script.html:70-74`.

### Mutantes a plantar separadamente

| Defeito | Antes | Depois | Quem pega |
|---|---|---|---|
| Histórico sem atualização | `if (form) form.requestSubmit();` | `if (form) return;` | R1 |
| Sem atualização pendente | `else if (esperar) historicoPendente = numeroAberturaDrawer;` | `else if (esperar) return;` | R2 |
| Atualizar fechada | `if (document.getElementById('drawer-geral-backdrop').style.display === 'none') return;` | `if (document.getElementById('drawer-geral-backdrop').style.display === 'none') {}` | R3 |
| Esquecer detalhe | `else if (dia) dia.dispatchEvent(new Event('change'));` | `else if (dia) return;` | Cenários `detalhe` e `linha` |
| Manter temporizador | `clearTimeout(espera);` | `espera = null;` | R4 |

Sítios dos mutantes em `_supervisores_script.html:496-502` e `_gaveta_posto_script.html:263`.

### Diff e conferência

- Tela — 20 linhas adicionadas.
- Testes — 109 adicionadas, uma removida. [nao verificado]
- Total — quatro arquivos, dentro do teto. `git diff --check` e análise sintática Python passaram.
- JavaScript, navegador, REDs executados, mutantes, suíte e produção [não verificado]. [nao verificado]

LEI-AKITA: origem=_supervisores_script.html:512-519 e _gaveta_posto_script.html:263, testemunha=_painel_campo_historico.html:2 e _painel_campo_dia.html:8, RED=test_smoke_supervisao_campo.py:883 e test_smoke_gaveta_do_posto.py:289, quem-mais-le=_drawer_generico.html:45-46, juizes novos=0, padrao=Single Source of Truth.

## 27/12 09:23 · sessao dee3f2e6c23f · PAINEL-APROVA-COM-CONFIRMACAO · leitura · origem=Code

RESUMO: achado | proximo: redesenhar a pergunta da aprovacao do intervalo na ultima volta | onde: app/ponto/services/ausencia.py:964
DECISAO: redesenhar | bloqueiam: B1, B2, B3, B4, F4 | fila: F1, F2, F3, F5, F6 | lei: CLAUDE.md:166-182,222-235,277-282

## 1. Mesma classe

| x_3 | Mesma classe de x_2 | Trechos literais |
|---|---|---|
| B1 | **Sim, B2.** | x_2: “Na propagação, cada irmã recebe `confirmado=True` independentemente da confirmação humana.” x_3: “A propagação aprova a filha com `confirmado=True`, embora inexista documento na raiz que a cubra.” |
| B2 | **Sim, B2.** | x_2: “Pode oferecer um botão que a porta recusará quando os estados divergirem.” x_3: “Estados divergentes deixam decisões inacessíveis ou oferecem botão que sempre recusa.” |
| B3 | **Não.** | x_2: “Quem somente visualiza não recebe o formulário nem o novo motivo.” x_3: “A gaveta entrega o motivo a quem somente vê.” O primeiro trecho examinava o painel. |
| B4 | **Não.** | x_2: “Os leitores examinados são compatíveis com a mudança”. x_3: “Teste existente incompatível com o template alterado.” | [nao verificado]

O gatilho por CLASSE disparou por B1 e B2, mesmo tendo mudado o arquivo do `onde:`. CLAUDE.md:222-228.

## 2. Antes e depois

**Limite da prova:** a cópia não contém `.git`. A comparação independente com a main `442d1ab8e` e a validação do HEAD são [nao verificado]. O lado anterior abaixo provém de x_1, x_2 e das linhas removidas em x_4, fornecidos no pedido.

| Bloqueio | Antes da obra | Agora | Classificação |
|---|---|---|---|
| B1 | A porta consultava o alvo e dispensava confirmação das irmãs. O painel aprovava pela raiz. A gaveta consultava somente a raiz. x_2, B2, `views.py:2823-2826`, `resolver_caso.py:177`. | As duas telas e o POST consultam o motivo composto, mas omitem filhas sem documento quando o alvo é a raiz. `app/ponto/services/ausencia.py:964-968`, `app/ponto/views.py:2100,2805-2824`, `app/chamados/services/resolver_caso.py:177`. | **Melhorou e não fechou.** |
| B2a | A porta recusava a irmã aguardando documento. O painel verificava a linha consultada e a gaveta verificava linha e raiz. x_2, B2, `painel_ausencia.html:320-345`, `resolver_caso.py:150-175`. | Ambas ainda ignoram o estado das demais irmãs ao oferecer Aprovar. A escrita recusa e desfaz tudo. `app/ponto/views.py:2803-2824`, `app/ponto/services/ausencia.py:1283-1290`. | **Já era assim**, parcialmente melhorado para divergência entre alvo e raiz. |
| B2b | O painel da filha aberta apontava para a raiz decidida, cujo POST recusava. A gaveta já encerrava a montagem pela raiz decidida. x_4, linhas antigas `painel_ausencia.html:320-323`, `resolver_caso.py:150-153`. | O painel esconde inclusive os formulários da filha. A gaveta permanece fechada à decisão. O POST direto da filha aberta é admitido. `app/templates/ponto/partials/painel_ausencia.html:320-323`, `app/chamados/services/resolver_caso.py:150-153`, `app/ponto/views.py:2791-2824`. | **Já era inacessível**, a obra trocou botão inválido por ausência de botão. |
| B3 | A gaveta calculava o motivo antes da guarda de edição. x_4, `resolver_caso.py:174-187`, lado removido. | Continua assim, agora podendo expor também motivos das filhas. O painel ganhou a guarda correta. `app/chamados/services/resolver_caso.py:177-187`, `app/ponto/views.py:2100`. | **Já era assim**, agravado na abrangência da informação. |
| B4 | O teste encontrava literalmente `{% if a.pode_aprovar %}`. x_4, `painel_ausencia.html:322`, lado removido. | A condição mudou e o contexto artificial do teste também ficou insuficiente. `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`, `app/templates/ponto/partials/painel_ausencia.html:320-322`. | **A obra piorou.** |

A troca de motivo textual e a trilha falsa de x_2 foram corrigidas. A confirmação agora depende da igualdade textual e a trilha contém o motivo confirmado. `app/ponto/views.py:2805-2807,2829-2832`.

## 3. Produtores reais

O vínculo entre raiz e filha é legado. Hoje a submissão cria um registro com range, expressamente em substituição aos registros diários vinculados. O nascimento atual não preenche `documento_referencia`. `app/ponto/views.py:2709-2721`, `app/ponto/services/ausencia.py:654-664`. O produtor histórico exato das duas filhas informadas é [nao verificado].

- **Tipos diferentes.** Sobre intervalo legado, DP abre uma linha, escolhe outro tipo e clica Salvar alterações. A edição altera exclusivamente aquela linha e preserva o vínculo. `app/templates/ponto/partials/painel_ausencia.html:145-176`, `app/ponto/views.py:3016-3027`, `app/ponto/services/ausencia.py:829-846`.
- **Raiz aguardando decisão, filha aguardando documento.** DP anexa à raiz e deixa a filha sem documento, ou edita a filha para tipo que exige documento. Anexo e rejulgamento operam por linha. `app/ponto/views.py:2164-2175`, `app/ponto/services/ausencia.py:862-879,1237-1244`.
- **Ambas aguardando decisão sem documento.** O escalonador passa cada linha cujo prazo venceu para aguardando decisão, preservando o tipo. Depois o DP pode editar somente a raiz para falta. `app/config/crons.py:783`, `app/ponto/services/ausencia.py:1432-1455,829-846`.
- **Raiz decidida, filha aberta.** DP marca os registros na lista, confirma Aprovar lote. A raiz falta sem documento passa. A filha falta com documento é bloqueada. Alternativamente, DP seleciona somente a raiz e anexa posteriormente à filha. `app/templates/ponto/ausencias.html:149-151,329-338`, `app/ponto/views.py:2387-2400,2164-2175`.
- **Documento próprio da filha.** DP abre a filha e clica Anexar. O formulário grava em `a.pk`, mesmo que a prévia leia a raiz. `app/templates/ponto/partials/painel_ausencia.html:71-94`, `app/ponto/views.py:2164-2175`.

São transições por portas de produção sobre vínculos existentes. A ocorrência de cada combinação nas duas filhas abertas informadas é [nao verificado]. O teste que simplesmente cria uma família no ORM prova comportamento, mas não seu nascimento atual. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:121-150`.

## 4. Uma regra só

Proposta de substituir a resposta atual de `motivo_aprovacao_intervalo` pela seguinte pergunta:

1. Escolher o alvo aberto e reunir todas as linhas abertas do intervalo.
2. Se qualquer delas não puder aprovar, responder indisponível e o estado impeditivo.
3. Em cada linha, consultar o gate com seu próprio tipo, autor e documento, usando o documento da raiz quando faltar documento próprio.
4. Retornar alvo, linhas autorizáveis e os motivos identificados pelos registros e dias a que se aplicam.
5. Sob a trava existente, aceitar somente aprovação direta ou confirmação coincidente com a resposta atual, gravando exclusivamente aquelas linhas.

Fundamento da proposta: `app/ponto/services/ausencia.py:943-968,1155-1159,1283-1298`, `app/ponto/views.py:2803-2824`, `CLAUDE.md:11-16`.

| Estado ou documento | Resposta proposta |
|---|---|
| Todas abertas aguardando decisão | Examinar o intervalo inteiro. |
| Alguma aguardando documento | Sem Aprovar, informar a espera. Documento compartilhado não muda estado por conta própria. |
| Raiz decidida, filha aguardando decisão | Alvo é a filha aberta. Examinar as abertas restantes. |
| Linha consultada decidida | Sem decisão sobre ela. |
| Nenhuma com documento | Gate individual de cada linha. Exigir confirmação de cada aprovação sem lastro pertinente. |
| Somente raiz com documento | Documento compartilhado. Examinar o tipo de cada linha, inclusive eventual desconto. |
| Somente filha com documento | Examinar a filha com sua peça. As demais seguem o gate sem documento. |
| Ambas com documento | Documento próprio prevalece em cada linha. |

As combinações decorrem do gate existente e da máquina de estados. `app/ponto/services/ausencia.py:926-961,1102-1112`, `app/ponto/models.py:737-746`.

Preservar a aprovação legítima do intervalo com documento na raiz, hoje protegida em `app/ponto/tests/test_lost_update_ausencia.py:402-418`. A expectativa específica do POST direto à filha sem peça precisa ser explicitamente compatibilizada com a nova pergunta única.

## 5. Segunda hipótese de B2

Hoje, a filha que passa pelo gate individual pode ser aprovada pelo lote. A filha falta com documento não dispõe de aprovação humana pelas telas examinadas. `app/ponto/views.py:2387-2400`, `app/templates/ponto/partials/painel_ausencia.html:320-323`, `app/chamados/services/resolver_caso.py:150-153`.

O menor caminho é abrir a própria filha na lista de ausências e oferecer a decisão apontando para ela quando a raiz estiver decidida. A listagem já oferece acesso por PK individual. `app/ponto/views.py:2222-2228`, `app/templates/ponto/ausencias.html:145-151,225-235`.

A gaveta deve consumir a mesma resposta quando o chamado referenciar aquela filha. `app/chamados/services/resolver_caso.py:138-150`.

## 6. O que bloqueia pelo PRINCIPIO

| Item | Destino e fundamento |
|---|---|
| B1 | **Bloqueia.** Aprovação sem confirmação exigida, com efeito potencial na folha. `app/ponto/views.py:2824`, `app/folha/export.py:138-143,193-206`. |
| B2 | **Bloqueia.** Porta e telas continuam divergindo em estados produzíveis pelos atos existentes. `app/ponto/services/ausencia.py:862-879,1283-1290`, `app/ponto/views.py:2387-2400`. |
| B3 | **Bloqueia.** Entrega obrigatória do RED de permissão de x_5 incompleta na gaveta modificada. `app/chamados/services/resolver_caso.py:177-187`. |
| B4 | **Bloqueia.** Regressão demonstrada por leitura. `app/folha/tests/test_os6_botao_do_dia_c6.py:355-365`. |
| F1 | Fila. Reabrir a gaveta permite obter a confirmação atual. `app/templates/chamados/partials/_js_resolver.html:351-367`. |
| F2 | Fila. Divergência expressamente aceita em P-4 de x_1. `app/ponto/services/ausencia.py:947-948`. |
| F3 | Fila. Comunicação do lote, excluída por P-5. `app/ponto/views.py:2413-2423`. |
| F4 | **Sobe a bloqueio.** Outro dia pode adquirir o mesmo motivo por anexo ou edição, mantendo a confirmação antiga válida pela deduplicação. É a validade incompleta da confirmação de x_2 B1. `app/ponto/services/ausencia.py:829-839,964-968,1237-1244`. |
| F5 | Fila. Defeito preexistente do leitor de documentos, sem filha aberta com documento próprio na medida informada. `app/ponto/views.py:2138-2145`, `app/templates/ponto/partials/painel_ausencia.html:71-94`. |
| F6 | Saldo. A edição injetada pelo mock depois da trava não demonstra uma corrida por porta de produção. Preservar as asserções legítimas já existentes sobre tipo e avisos. `app/ponto/tests/test_lost_update_ausencia_c13.py:50-83`, `app/ponto/services/ausencia.py:128-142`. |

O fundamento comum é `CLAUDE.md:166-174`. A hipótese de corrida de F6 segue especificamente o destino do saldo previsto na linha 170.

## 7. Decisão dentro do teto

**DECIDIDO PELA LEI CLAUDE.md:229-235,277-282: redesenhar | contestavel**

- **Impacto.** x_6_medida.txt:3-17 informa 228 raízes abertas, 92 recusadas em 58 colaboradores, das quais 84 aguardando decisão e oito aguardando documento. São 2.170 raízes aprovadas desde 16/09, nenhuma que hoje pediria confirmação. Minutos por competência, valor exportado errado e estratificação por colaborador [nao verificado].
- **Continuar** repetindo a composição exclusiva de motivos mantém a divergência entre conjunto consultado, estado permitido e conjunto escrito. `app/ponto/services/ausencia.py:964-968`, `app/ponto/views.py:2805-2824`.
- **Reduzir** a obra a uma lista ao DP mantém 84 raízes sem solução no painel e deixa ativa a exceção financeira na propagação. x_6_medida.txt:3-14, `app/ponto/views.py:2824`, `CLAUDE.md:250-272`.
- **Redesenhar** apenas a pergunta existente reúne estado, alvo, abrangência e confirmação. Cabe conceitualmente no MENOS-E-MAIS, sem nova autoridade registrada. `CLAUDE.md:179-184`.

A volta 2 é a última. Mantém-se o limite de 90 linhas adicionais do contrato x_1, com maioria de teste. A viabilidade quantitativa e o diff acumulado desde a main são [nao verificado]. Se o teto for estourado, aplica-se `CLAUDE.md:280-282`. [nao verificado]

## 8. Fila para registro no BACKLOG

Linhas propostas, sem escrita:

- **RESOLVER-CONFIRMACAO-VENCIDA** | Reabrir a decisão com motivo atualizado após recusa. `app/templates/chamados/partials/_js_resolver.html:351-367`.
- **AUSENCIA-ORIENTACAO-CORRIGIR** | Alinhar a orientação da porta ao comando existente. `app/ponto/services/ausencia.py:947-948`.
- **AUSENCIA-LOTE-RESULTADO** | Distinguir motivos de bloqueio e sucesso parcial. `app/ponto/views.py:2413-2423`.
- **AUSENCIA-PREVIA-FILHA** | Mostrar e servir documento próprio antes do compartilhado. `app/ponto/views.py:2138-2145`, `app/templates/ponto/partials/painel_ausencia.html:71-89`.
- **AUSENCIA-C13-TRILHA** | Separar teste de releitura do tipo e validade temporal da confirmação. `app/ponto/tests/test_lost_update_ausencia_c13.py:44-83`.

Há antecedentes relacionados em `app/docs/BACKLOG.md:3371-3372`.

## 9. Pedido da volta 2

PAPEL: construir  
OBRA: PAINEL-APROVA-COM-CONFIRMACAO  
APETITE: lote único, volta 2 de 2, última; teto de 90 linhas de diff adicionais, maioria teste, conforme x_1.   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)  
CASO-DE-ORIGEM: atestado sem documento aguardando decisão ou falta com anexo → DP vê a decisão realmente disponível para todo o intervalo, confirma o motivo vigente e a porta grava com trilha verdadeira. `app/ponto/views.py:2803-2832`

ARQUIVOS:

- `app/ponto/services/ausencia.py`
- `app/ponto/views.py`
- `app/templates/ponto/partials/painel_ausencia.html`
- `app/chamados/services/resolver_caso.py`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py`
- `app/chamados/tests/test_resolver_decide.py`
- `app/folha/tests/test_os6_botao_do_dia_c6.py`
- Testes já alterados na volta 1, estritamente para adaptar expectativas à resposta única. x_4. [nao verificado]

leitores:
- Painel. app/ponto/views.py:2085
- Formulários do painel. app/templates/ponto/partials/painel_ausencia.html:320
- Gaveta. app/chamados/services/resolver_caso.py:129

escritores:
- Pergunta única e gate. app/ponto/services/ausencia.py:943-968
- Aprovação sob trava. app/ponto/views.py:2803-2832
- Porta individual de estado. app/ponto/services/ausencia.py:1269-1298

decisoes:
- D1. A pergunta existente devolve alvo, conjunto aberto, possibilidade de aprovar e motivo. Telas e POST consomem essa resposta, sem recompor o conjunto. app/ponto/services/ausencia.py:964-968
- D2. Examinar cada linha escrita, com documento próprio ou compartilhado. Vincular os motivos a seus dias, registros e revisão da peça, usando dados existentes e o mesmo campo de confirmação. app/ponto/services/ausencia.py:943-968,1237-1244
- D3. Raiz decidida permite alvo filha aberta; nenhuma linha decidida volta à escrita. O formulário usa o alvo efetivo, inclusive horas e contagem. app/ponto/views.py:2808-2824
- D4. Quem somente vê não consulta nem recebe motivo de confirmação em ambas as telas. app/ponto/views.py:2100, app/chamados/services/resolver_caso.py:177-187
- D5. Corrigir o teste literal do template, conservando a cobrança dos dois formulários sob permissão. app/folha/tests/test_os6_botao_do_dia_c6.py:349-365
- D6. Manter trilha exclusivamente de confirmação efetiva e a recusa atômica. app/ponto/views.py:2803-2832

RED:

Os trechos plantados abaixo são os mutantes exigidos. O construtor deve registrar também os trechos novos efetivamente substituídos.

- **R1:** filha sem documento, raiz falta, filha atestado. Cobrar motivo nas duas telas, recusa sem confirmação e estados intactos. Plantar o filtro antigo `documento__isnull=False` seguido de `.exclude(documento='')` na seleção das filhas. app/ponto/tests/test_painel_aprova_com_confirmacao.py:121-135
- **R2:** raiz aguardando decisão, filha aguardando documento. Cobrar ausência de Aprovar nas duas telas e recusa do POST. Plantar a condição antiga `a.pode_aprovar and raiz.pode_aprovar` em lugar da resposta do intervalo. app/ponto/views.py:2100
- **R3:** aprovar raiz pelo lote e anexar à filha restante. Cobrar decisão humana da filha, raiz intacta e trilha correta. Plantar `raiz.pk` no lugar do alvo efetivo do formulário. app/templates/ponto/partials/painel_ausencia.html:323
- **R4:** falta com anexo, conta que somente vê. Cobrar ausência do motivo e nenhuma chamada ao gate. Plantar `if not ok:` no lugar da guarda que também exige `pode_decidir`. app/chamados/services/resolver_caso.py:178-180
- **R5:** renderizar o trecho real com e sem permissão e com contexto completo. Plantar a retirada de `pode_decidir and` da condição exterior. app/folha/tests/test_os6_botao_do_dia_c6.py:349-365
- **R6:** mudar o conjunto de dias ou a peça entre GET e POST mantendo a frase de gate. Cobrar recusa da confirmação antiga. Plantar `return ' '.join(dict.fromkeys(msg for _, msg in map(gate_aprovacao_ausencia, linhas) if msg))` como composição da confirmação. app/ponto/services/ausencia.py:968
- **R7:** documento compartilhado legítimo continua aprovando o intervalo, motivo alterado recusa, aprovação direta não gera trilha de confirmação. Plantar `confirmado=_irmao.pk != a.pk or confirmado` sem validação prévia integral. app/ponto/tests/test_lost_update_ausencia.py:402-418, app/ponto/views.py:2824

Censo de testes que leem ou renderizam o template alterado, para conferir e incluir na prova focalizada: [nao verificado]

- `app/folha/tests/test_os6_botao_do_dia_c6.py:349`
- `app/chamados/tests/test_e3_r3_c11_sem_banco.py:370`
- `app/ponto/tests/test_drawer_ausencia_no_molde.py:38,225`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py:60`
- `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:144`
- `app/ponto/tests/test_anexar_documento.py:51`
- `app/ponto/tests/test_anexo_pelo_conteudo.py:102`
- `app/ponto/tests/test_ausencia_doc_na_tela.py:33`
- `app/ponto/tests/test_camada2_parcial.py:50`
- `app/ponto/tests/test_editar_minutos.py:50`
- `app/ponto/tests/test_hj091_ferias_derivadas.py:291,304,311`
- `app/core/tests/test_smoke_clique_ausencia_efeito.py:157`
- `app/core/tests/test_smoke_resolver_portas.py:326`
- `app/chamados/tests/test_resolver_decide.py:753-925`

perguntas de lei: 0

PROIBIDO: novo juiz registrado, mecanismo novo de confirmação, novo campo, migration, alteração da aprovação em lote, permissões, frases do gate, motor, folha, competência exportada, terceira volta ou novo teste de navegador. Import de ponto em chamados permanece dentro da função. CLAUDE.md:166-184,277-282, app/chamados/services/resolver_caso.py:130-131.

ENTREGA: r.md no formato de x_1, decisões com arquivo:linha, REDs e mutantes com trechos literais, contagem do diff, censo conferido e pendências declaradas. Opus final e suíte verde antes do pouso, pela sessão. LEI-AKITA com `juizes novos=0` e `padrao=Single Source of Truth`. CLAUDE.md:62-63,175-178. [nao verificado]

## 27/12 09:20 · sessao f894ad9d69fd · CENTRAL-DE-ACAO-LISTA-F2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit e87dda4bc4bf844c51328bfc20bf11da1d117cf1 | proximo: liberar a construcao da F3 em copia | onde: app/chamados/services/lista_resolver_lavrada.py:245

## Respostas

1. **B1 curado na classe.** O alcance considera a união das fotografias gravada e viva, seleciona as pessoas pelo recorte e recompõe seus casos por chave. Funciona inclusive quando a pessoa aparece em somente uma fotografia. `app/chamados/services/lista_resolver_lavrada.py:235-250`
   - Chamado conserva a PK na troca de dono, empresa ou competência. HE conserva todas as chaves vivas, retira as obsoletas e insere as novas, inclusive na mudança de dia. `app/chamados/services/lista_resolver_lavrada.py:113-116,174-190`
   - Pessoa e chamado fecham os vínculos atuais e os testemunhados pela projeção anterior. As combinações aplicam os filtros sobre esse universo. `app/chamados/services/lista_resolver_lavrada.py:39-67,221-250`

2. **Comparação simétrica.** Chamado que entra ou sai do recorte é comparado pela mesma chave. HE que muda de chave conta uma falta e um excesso. A comparação antecede a publicação. Simulação padrão permanece em `REPEATABLE READ, READ ONLY`. `app/chamados/services/lista_resolver_lavrada.py:127-171,232-257`; `app/chamados/management/commands/reconstruir_lista_resolver.py:15-25`

3. **Junta preservada.** A lavratura chama `montar_casos` com entradas vazias, dispensando a consulta de locais visíveis por usuário. A tela continua passando a conta autenticada, com a mesma seleção de locais e guarda da HE. `app/chamados/services/lista_resolver_lavrada.py:70-75`; `app/chamados/services/resolver.py:107-175`; `app/chamados/views_resolver.py:249-252`; `app/chamados/views.py:846-858`

4. **Matriz estrutural.** O item 2 anterior permanece em fila. As provas novas existem e estão nomeadas na nota, mas a referência automática continua apontando para `IdempotenciaDaFamiliaChamado`. `app/core/contratos_estruturais.py:505-509`; `app/core/tests/test_selo_contratos_estruturais.py:119-137`; `app/chamados/tests/test_porta_chamado_e3.py:103-145`

5. **Imports corrigidos.** As duas dependências de ponto são importadas antes do uso nas respectivas funções. O comando manual alcança ambas pela porta única. `app/chamados/services/lista_resolver_lavrada.py:70-75,208-233,262-263`; `app/chamados/management/commands/reconstruir_lista_resolver.py:8,21-25`

6. **Tela.** Nenhuma alteração funcional de texto, número, permissão ou seleção identificada. Permanecem os leitores vivos e as mesmas frases. A F2 sequer consulta a projeção durante a GET. `app/chamados/services/resolver.py:167-175,207-238`; `app/chamados/services/resolver_caso.py:151-180`; `app/chamados/tests/test_lista_resolver_lavrada.py:280-295`

7. **Testes.** Há asserções que cobram transferência de HE nos dois sentidos, coexistência de retratos, troca de dono, comparação anterior ao reparo e desempate nas duas ordens de leitura. `app/chamados/tests/test_reconstruir_lista_resolver.py:404-501`; `app/chamados/tests/test_lista_resolver_lavrada.py:140-157`. Execução e queda efetiva dos mutantes [nao verificado].

8. **Proibido.** Nenhuma violação identificada no diff fornecido. Migration aditiva, escritor único, comando manual, referências de texto livre e leitores vivos preservados. `app/chamados/migrations/0063_lista_resolver.py:8,79`; `app/core/portas.py:249-250`; `app/config/crons.py:844-849`; `app/chamados/services/resolver_caso.py:151-180`

## Fila

- **F2:** vincular automaticamente as novas provas de idempotência à matriz, preservando as anteriores. `app/core/contratos_estruturais.py:505-509`
- **F2:** completar a cobertura dos recortes combinados. Retirar o alcance individual somente quando há filtros adicionais escaparia aos cenários apresentados. Falta também exercitar a mudança efetiva de dia da HE. `app/chamados/services/lista_resolver_lavrada.py:221-250`; `app/chamados/tests/test_reconstruir_lista_resolver.py:314-501`
- **F3:** robustez da trava de sessão com conexão reaproveitada. `app/chamados/services/lista_resolver_lavrada.py:26-36`
- **F4:** chave visual da HE. `app/chamados/services/resolver.py:82-84`; `app/chamados/views_resolver.py:280-286,321`

Os achados B4 e B6 de x_8 permanecem na lista de origem. Nenhum agravamento funcional identificado pela F2. `app/chamados/services/resolver.py:207-238`; `app/templates/chamados/partials/_js_resolver.html:335-575`

**[nao verificado]:** identidade Git da cópia, suíte do comboio, defeitos plantados, igualdade em sombra e produção, desempenho, reversão e portões do pouso. Esta leitura autoriza a sequência de construção prevista em x_1. A leitura final do pouso permanece pendente. [nao verificado]

_7489 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
