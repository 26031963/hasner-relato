# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 15:45** · publicado em **28/12/2026 15:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 15:45 · sessao 97d0bd79e702 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 3 de 25, teste 58 de 60 | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/tests/test_resolver_cobrar_massa.py:100

**Construção concluída.** As 25 marcas foram resolvidas. `git diff --check` passou e o HEAD permanece na base solicitada. A contagem inclui linhas repetidas além das existentes nos dois lados. [nao verificado]

## Resolução das 25 marcas

Cada item indica a linha original, a decisão e a localização resultante.

1. `fio.py:259` — ambos os imports preservados. `fio.py:259`
2. `fio.py:1296` — origem `'pessoa'` e aviso à tabela. `fio.py:1294`
3. `validacao.py:1220` — cópia, guarda da confirmação. `validacao.py:1220`
4. `validacao.py:1279` — cópia, assinatura compatível com ambas as portas. `validacao.py:1276`
5. `views.py:18` — união dos imports, eliminando duplicação. `views.py:18`
6. `views.py:34` — ambos os imports preservados. `views.py:30`
7. `views_cobrar.py:12` — união dos imports. `views_cobrar.py:12`
8. `views_cobrar.py:131` — origem `'sistema'` do ar e aviso da Resolver. `views_cobrar.py:126`
9. `atos_de_gestao.py:354` — cópia, leitura da trilha da resposta. `atos_de_gestao.py:354`
10. `test_resolver_cobrar_massa.py:9` — união dos imports. `:9`
11. `test_resolver_cobrar_massa.py:23` — união dos imports. `:18`
12. `test_resolver_cobrar_massa.py:52` — cópia, acesso à tela. `:40`
13. `test_resolver_cobrar_massa.py:69` — ambos os pares de auxiliares, cada qual pela sua porta. `:54`
14. `test_resolver_cobrar_massa.py:108` — ar, origem da cobrança de sistema. `:96`
15. `test_resolver_cobrar_massa.py:119` — ambas as prévias e asserções. `:100`
16. `test_resolver_cobrar_massa.py:132` — confirmação também pela Resolver. `:111`
17. `test_resolver_cobrar_massa.py:140` — cópia, recorte integral. `:116`
18. `test_resolver_cobrar_massa.py:173` — ambas as portas exercitadas. `:141`
19. `test_resolver_cobrar_massa.py:216` — ambas as portas exercitadas. `:184`
20. `test_resolver_cobrar_massa.py:229` — cópia, equivalência das prévias sem DML. `:208`
21. `test_resolver_cobrar_massa.py:389` — interrupção testada pelas duas portas. `:362`
22. `test_resolver_cobrar_massa.py:583` — ambos os casos C11, incluindo vencimento diário. `:562`
23. `test_resolver_cobrar_massa.py:606` — ambos os casos C12. `:587`
24. `tenants/test_isolamento.py:53` — envelopes da Central e da Resolver testados. `:45`
25. `tenants/test_isolamento.py:74` — cópia, isolamento da conversa. `:71`

## Cobrança e testes [nao verificado]

| Revisão | Métodos |
|---|---:|
| Ar | 22 |
| Cópia | 24 |
| Resultado | **29** |

Todos os métodos originais e suas chamadas de asserção foram conferidos por AST. Três cenários comuns ganharam execuções independentes pela Resolver. `app/chamados/tests/test_resolver_cobrar_massa.py:145`, `:188`, `:366`.

A cobrança preserva a reserva sob trava do ar, a confirmação pelo envelope e acrescenta o aviso condicionado à origem Resolver. `app/chamados/views_cobrar.py:66`, `:126`, `:169`.

## Junções sem marca

- Corrigida a fixture de conversa para declarar a origem da mensagem humana do DP. `app/chamados/tests/test_resolver_conversa.py:32`
- Conferida a assinatura atual da leitura da tabela pronta, já corretamente integrada. `app/chamados/views_resolver.py:362`, `app/chamados/services/resolver_lavrado.py:104`
- Conferidas a origem da recobrança e a assinatura do escritor de notas. `app/chamados/services/disputa_emissao.py:2065`, `app/chamados/services/nota.py:75`
- A leitura estática dos 16 arquivos indicados passou, incluindo símbolos, imports e chamadas examinadas. [nao verificado em execução] [nao verificado]

## RED e mutantes para o Code

| Caso | Mutante a eliminar |
|---|---|
| C2 Resolver, releitura | Remover a guarda de área em `views_cobrar.py:189`. |
| C2 Resolver, confirmação | Aceitar destinatário ausente dos confirmados em `views_cobrar.py:220`. |
| C6 Resolver, interrupção | Remover o registro parcial em `views_cobrar.py:223`. |
| C11, aviso da tabela | Remover a emissão do aviso em `views_cobrar.py:131`. |
| C5, concorrência da Central | Remover a trava por colaborador em `views_cobrar.py:71`. |
| Isolamento | Remover a conferência do schema em `views_resolver.py:346` ou `views_cobrar.py:169`. |
| Validação confirmada | Remover a comparação da identidade em `validacao.py:1260`. |

**Pendente de certificação:** RED, execução dos mutantes, suite e caso de origem no navegador. [nao verificado] [nao verificado]

Diff entregue na cópia, sem commit e sem execução de suite ou migration. [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:304, testemunha=escritores existentes, RED=testes dos dois lados, quem-mais-le=Central, Resolver e trilha, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 28/12 15:45 · sessao 8cf512986836 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 326 de 420, teste 443 de 480 | proximo: Code verificar RED-CERTO, mutantes e suite, resolver a ligação da conta de preparação | onde: app/colaboradores/services/estrutura.py:333

## Decisões

- **D-1.** Escritor único com autorização por `tem_acao`, trava da revisão, transação, conferência de revisão, auditoria estrita e incremento. `app/colaboradores/services/contas_setores.py:126`
- **D-2.** Classificação expressa, código permanente, preservação do número nas famílias JSP/SUP e JDP/DP e conferência dos nomes existentes, inclusive inativos. `app/colaboradores/services/contas_setores.py:40,67,148`
- **D-3.** Conta de preparação criada inativa, com senha inutilizável e sem concessão de permissões. Campo recusado. `app/colaboradores/services/contas_setores.py:58,166`
- **D-4.** Reserva normalizada única, grafia, tipo e proprietária anulável na exclusão do usuário. `app/colaboradores/models.py:766`
- **D-5.** Conferência central da reserva nas quatro portas de escrita de nome. `app/colaboradores/services/contas_setores.py:29`
- **D-6.** Reserva e escrita de nome usam a mesma trava da revisão. `app/colaboradores/services/contas_setores.py:22`
- **D-7.** Conjunto de praças da conta, substituído integralmente e validado pela lista elegível. `app/colaboradores/services/contas_setores.py:89,178`, `app/colaboradores/queries.py:98`
- **D-8.** Pôr, trocar e retirar titular pelas operações existentes de `estrutura.py`, preservando os períodos e a recusa de quem tem postos. **Pendência:** as operações de ligação existentes exigem conta ativa. Isso impede associar titular a uma conta de preparação inativa. A restrição permanece respeitada. `app/colaboradores/services/contas_setores.py:186`, `app/colaboradores/services/estrutura.py:333,416,440,474`
- **D-9.** Duas migrations exclusivamente de criação de tabelas, reversíveis, sem atribuições iniciais ou permissões novas. `app/colaboradores/migrations/0061_nome_reservado_conta.py:12`, `app/colaboradores/migrations/0062_conta_praca.py:8`

**Decisão técnica contestável:** o número legado é preservado quando o setor expressamente escolhido corresponde à família antiga. Em outro setor escolhido, aplica-se a geração normal. `app/colaboradores/services/contas_setores.py:67`

## Escritores de username

| Escritor | Comportamento |
|---|---|
| Tela antiga | Consulta reserva antes de criar usuário. `app/core/views_usuarios.py:303` |
| Admissão pela ficha | Consulta reserva dentro da transação de criação. `app/colaboradores/views.py:1418` |
| Troca de CPF | Consulta reserva depois de reler e travar a conta vinculada. `app/colaboradores/views.py:1606` |
| Admin | Formulários de inclusão e edição consultam reserva, considerando a proprietária. `app/core/admin.py:115,177` |
| Escritor novo | Gera e reserva o código da preparação na mesma transação. `app/colaboradores/services/contas_setores.py:166` |
| Bootstrap | Exceção expressamente mantida. `app/tenants/bootstrap.py:34` |
| Usuário técnico | Exceção expressamente mantida. `app/core/utils.py:19`, `app/core/management/commands/garantir_user_sistema.py:13` |

**Caminhos adicionais fora da conferência:** criação de `sistema_bot` e usuários das fixtures do comando de smoke. Permanecem fora do recorte autorizado. `app/ponto/management/commands/marcar_abandono_provisorio.py:36`, `app/chamados/management/commands/smoke_chamados.py:69,164`

## RED-CERTO

Testes escritos. Execução dos RED, GREEN e mutantes pendente de certificação pelo Code. **[nao verificado]** [nao verificado]

| RED | Prova escrita | Mutante literal a aplicar |
|---|---|---|
| R1 | JSP06 conserva login, senha, grupos e as 33 respostas, reserva JSP06/SUP06 e recebe Curitiba. `app/colaboradores/tests/test_contas_setores_escritor.py:58` | Após `_reservar(codigo, usuario, 'codigo')`, inserir `usuario.username = codigo` e `usuario.save(update_fields=['username'])`. |
| R2 | Colisão com `sup01` inativo, salto para SUP02, GER01 e preservação do número JDP. `app/colaboradores/tests/test_contas_setores_escritor.py:83,95` | Retirar `if any(atual.casefold() == normalizado for atual in usuarios.values_list('username', flat=True).iterator()):` e seu retorno. |
| R3 | Duas criações concorrentes e disputa entre a reserva e a tela antiga. A revisão obsoleta exige nova tentativa. `app/colaboradores/tests/test_contas_setores_escritor.py:304,344` | `RevisaoContas.objects.select_for_update().get_or_create(pk=1)` → `RevisaoContas.objects.get_or_create(pk=1)`. |
| R4 | Recusa amigável nas quatro portas, incluindo inclusão e alteração no Admin. `app/colaboradores/tests/test_contas_setores_escritor.py:109,125,133,150` | Retirar, individualmente, os blocos condicionados a `erro_nome_reservado(username)`, `erro_nome_reservado(cpf_limpo)`, `erro_nome_reservado(_cpf_novo, colaborador.usuario_id)` e `erro_nome_reservado(nome, self.instance.pk)`. |
| R5 | Proprietária consegue salvar seu nome. `app/colaboradores/tests/test_contas_setores_escritor.py:162` | Retirar `if usuario_id is not None:` e `reservas = reservas.exclude(dona_id=usuario_id)`. |
| R6 | Reserva permanece após exclusão e recusa grafias diferentes. `app/colaboradores/tests/test_contas_setores_escritor.py:166` | `on_delete=models.SET_NULL` → `on_delete=models.CASCADE` na proprietária da reserva, com equivalente na migration. |
| R7 | Duas praças, substituição integral e recusa de cada entrada inválida. `app/colaboradores/tests/test_contas_setores_escritor.py:178` | `for pk in ids` → `for pk in ids[:1]`. Separadamente, retirar `or not ids`, a conferência de tipo, `if elegiveis != set(ids):`, `filter(ativa=True)`, `exclude(nome__iexact='A definir')` e `exclude(nome__iexact='T')`. |
| R8 | Segunda tela com revisão velha recusada. `app/colaboradores/tests/test_contas_setores_escritor.py:192` | Retirar `or linha.revisao != revisao`. |
| R9 | Falha da trilha desfaz usuário, classificação, reserva, praça, contador e revisão. `app/colaboradores/tests/test_contas_setores_escritor.py:200` | Retirar `@transaction.atomic` de `executar`, envolver as escritas em `with transaction.atomic():` e deslocar `observ.evento(...)` para depois desse bloco. |
| R10 | Troca entre titular de ficha e externo, histórico, praças, senha, sessão e recusa por postos. Retirada e rollback de troca inválida. `app/colaboradores/tests/test_contas_setores_escritor.py:216,240` | Inserir `ContaPraca.objects.filter(conta=conta).delete()` ao encerrar a ligação. Separadamente, retirar a chamada de encerramento do período anterior. |
| R11 | Comum com `gerir_usuarios` e superusuário inativo recusados em todos os atos. `app/colaboradores/tests/test_contas_setores_escritor.py:254` | Retirar `if not tem_acao(ator):` e seu `raise`. |
| R12 | Preparação sem privilégios e recusada no site, API e Admin, inclusive com senha conhecida plantada no teste. `app/colaboradores/tests/test_contas_setores_escritor.py:272` | `is_active=False` → `is_active=True`. |
| R13 | Ida, volta, ida, ausência de atribuições e restrições das tabelas novas. `app/colaboradores/tests/test_contas_setores_migration.py:13` | Individualmente, `operations = []`, retirada de `unique=True`, retirada de `UniqueConstraint` e acréscimo de `migrations.RunPython(migrations.RunPython.noop)` sem reversão. |

Prova complementar da trilha com ator, fotografias e revisão. Mutante: `ator=ator` → `ator=None` ou `antes=None`. `app/colaboradores/tests/test_contas_setores_escritor.py:292`

## Migrations e travas

- **0061:** índice único de `nome_normalizado` em `colaboradores_nomereservadoconta`, FK para `auth_user` e preservação da reserva por `SET_NULL` na exclusão pelo ORM. `app/colaboradores/migrations/0061_nome_reservado_conta.py:14`
- **0062:** unicidade do par conta/praça em `colaboradores_contapraca`, com ambas as referências protegidas. `app/colaboradores/migrations/0062_conta_praca.py:10`

A serialização entre escritores usa a linha única de `colaboradores_revisaocontas`. `app/colaboradores/services/contas_setores.py:22`

## Vizinhos para conferência

- `app/colaboradores/tests/test_contas_setores_catalogo.py:383,407` — o teste de reversão do M1 restaura somente 0060 em sua limpeza. Precisa restaurar também as migrations posteriores.
- `app/core/tests/test_chave_contas.py:524,833,955,993` — retrato das portas antigas, matriz dos 33 direitos e censo de privilégios. Precisa ser conferido diante do escritor acrescentado.
- `app/core/tests/test_censo_escritas.py:313,354` — conferência dos novos modelos e das portas declaradas em `app/core/portas.py:470`.
- `app/core/management/commands/gerar_diagrama.py:45`, `app/docs/ARQUITETURA.mmd:159`, `app/docs/MAPA.md:12` — incorporar o escritor à representação arquitetural.

## Conferência pendente

- Análise sintática dos 11 arquivos e `git diff --check` concluídos. Execução funcional dos testes, migrations, concorrência PostgreSQL e mutantes **[nao verificado]**. [nao verificado]
- Caso de origem em execução e igualdade dos 33 direitos em produção **[nao verificado]**.
- Associação de titular à preparação inativa pendente pela recusa existente de `estrutura.py`. `app/colaboradores/services/estrutura.py:333`

**LEI-AKITA:** origem=app/core/views_usuarios.py::_criar_usuario_sistema, testemunha=NomeReservadoConta e RevisaoContas, RED=R1 a R13, quem-mais-le=as quatro portas que escrevem username, juizes novos=0, padrao=Parallel Change.

## 28/12 15:44 · sessao 57474f05a30d · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | commit 26abb8c2d6e8d093ce338bf28d2455f49e4123ca | proximo: encerrar a segunda volta e devolver a Ronald | onde: app/folha/porta_export.py:540

## 1. Os seis bloqueios anteriores

- **B1 — parcial.** A esgotada sem mensal nem `DiaPago` agora impede o verde da porta. Entretanto, permanecem duas lacunas na medida da competência, descritas abaixo. app/folha/porta_export.py:538-542,825,1454.
- **B2 — fechou.** Selecionar A limpa com B pendente fora da seleção aprova A sem mencionar B. A busca dos nomes reconfere a empresa e a aprovação reconfere a pendência sob trava. app/ponto/views.py:1344-1384,1417,1441; app/ponto/services/fechamento.py:1670-1688.
- **B3 — fechou.** Intrajornada indenizada e turnos abertos recebem a marca, inclusive na página servida ao app. app/templates/ponto/espelho.html:88,93; app/api/painel_do_app.py:44.
- **B4 — fechou.** A pendente mostra as 13 evidências em HTML e PDF. A limpa conserva 12 e o aviso +1. app/templates/relatorios/furos.html:46; app/relatorios/furos_pdf.py:76-78; app/relatorios/tests/test_furos_pdf_vocabulario.py:201.
- **B5 — fechou.** Somente emissores efetivos identificam a seção do PDF. Duas emissoras com código igual recebem indicação expressa de ambiguidade e referências identificadas individualmente. app/folha/export.py:858-860; app/folha/validacao_pdf.py:103-117.
- **B6 — fechou.** Os filtros de estado e dono eliminam pessoas sem dias. HTML e PDF compartilham o produtor. app/ponto/services/gestao_he.py:378-379; app/ponto/views.py:818,977; app/ponto/tests/test_tela_gestao_he_filtros.py:339.

## 2. Bloqueios desta leitura

**1. Medida ainda falsamente verde.** CLAUDE.md:166-171. [nao verificado]

- Pela porta de produção `lavrar_dias_pagos`, é possível existir lavratura sem mensal. Após uma batida e cinco falhas, `referencias_ausentes` exclui essa pessoa porque existe `DiaPago`. O comando cartão × TXT também a exclui porque `classificar_export` parte dos mensais. A comparação adicionada para esse cenário fica inalcançada. app/ponto/management/commands/lavrar_dias_pagos.py:113-114; app/relatorios/cartao_pela_celula.py:221-233,271-285; app/folha/export.py:905-911; app/relatorios/management/commands/cartao_x_txt_divergentes.py:66-84.
- Mesmo no caso corrigido, sem qualquer referência, o comando publica zero divergências e o placar de produção descarta o contador de referências ausentes. app/relatorios/management/commands/cartao_x_txt_divergentes.py:92-95; bin/placar_code.sh:330-332.
- **RED que falharia:** ampliar app/folha/tests/test_porta_conta_pendente.py:143 com lavratura sem mensal divergente da apuração atual e conferir também a saída consumida pelo placar.

**2. Tranca perdida após selecionar todos.** Regressão da volta, CLAUDE.md:166-171.

- POST de aprovação com todos os mensais limpos selecionados carimba todos, mas não tranca. Novo POST sem seleção encontra zero abertos e retorna antes da tranca. O botão de fechar também deixa de satisfazer seu predicado. app/ponto/urls.py:33; app/ponto/views.py:1220,1321-1325,1396-1399,1441; app/templates/ponto/fechamento.html:223.
- Havia consequência operacional da tranca: retirar chamados e perguntas da fila. Esse disparo deixa de acontecer por aquela porta. app/ponto/services/fechamento.py:1854-1862; app/chamados/tests/test_competencia_trancada.py:68.
- **RED que falharia:** ampliar app/ponto/tests/test_recalculo_apaga_aprovacao.py:217 para selecionar todos, depois fechar o período por POST e conferir a tranca e a saída do chamado.
- O primeiro clique informa que o período permanece aberto. Depois, todos podem aparecer aprovados, sem advertência persistente. A ausência de tranca deixou de ser dívida do DP, mas o efeito operacional acima continua existente. app/ponto/views.py:1456; app/templates/ponto/fechamento.html:69-70,236; app/ponto/tests/test_tranca_sem_efeito_nao_e_defeito.py:1-6. Uso efetivo dessa seleção em produção [nao verificado].

## 3. Mesma classe e censo

- Central, gaveta, atalho de Relatórios, ranking de furos e pendências do espelho receberam as correções. app/ponto/services/gestao_he.py:533-557; app/relatorios/views.py:1761,1801-1826; app/relatorios/views_pend.py:101-107.
- Prévia TXT, Raio-X, retidos PDF e proposta HTML/CSV incluem a primeira conta ausente do mensal. app/folha/views.py:461,730,889,937; app/folha/retidos_pdf.py:53,74; app/folha/previa.py:68-73.
- A lista principal da Resolver mostra minutos de HE sem decisão de um dia. A exceção dada é compatível com a regra do total mensal e com o alcance financeiro da L-095. A redação geral da marca diária em x_1 e x_2 é mais ampla. app/docs/LEIS.md:115; app/chamados/services/resolver.py:75-83; app/chamados/services/resolver_caso.py:165; app/templates/chamados/resolver.html:88.
- Outro total mensal sem marca continua na pauta de dias em aberto. Trata-se de um ato pontual de deploy, destinado à fila abaixo. app/ponto/services/dias_em_aberto.py:115-141; app/pautas/management/commands/pauta_dia_em_aberto.py:34-51; app/config/crons.py:1390.

## 4. TXT, Gestão de HE e trava

- **TXT:** pelo diff, a instrumentação de emissores não altera os bytes. O gerador continua usando a apuração de leitura. O teste compara os bytes integrais sob a mesma tentativa, com rollback entre cliques, HE nova e mudança de veredito. app/folha/export.py:858-860; app/folha/views.py:263-315; app/folha/tests/test_txt_conta_pendente.py:145-224. Execução independente [nao verificado].
- **PDF:** com duas emissoras, as referências individuais são corretas e a seção das rubricas declara ambiguidade. A atribuição de cada rubrica a uma pessoa específica permanece indeterminada no arquivo Domínio. app/folha/validacao_pdf.py:103-128; app/folha/pdf_export.py:113-125.
- **Gestão de HE:** muda somente a disponibilidade do botão coletivo. Ele continua alcançando empresa, competência e busca, nos dois donos. O número anunciado corresponde ao universo do POST no mesmo estado dos dados. app/templates/ponto/gestao_he.html:63,80-85,349; app/ponto/views.py:600-603; app/ponto/services/gestao_he.py:413-416,455-460.
- **Trava:** mesmos predicados, mesma seleção por PK e mesma ordem Empresa → Colaborador → Evento. O `atomic(savepoint=False)` mantém a trava na transação exterior. app/chamados/reconciliador.py:1580-1584,1847-1854; app/ponto/services/fechamento.py:2531-2542. SQL executado [nao verificado].

## 5. Primeiro passo da subida

Provedores que precisam estar disponíveis antes dos consumidores, considerando também as interfaces ampliadas:

- `chamados.reconciliador`: `pedidos_financeiros_sem_baixa`, `dias_do_pedido`, `dias_da_obrigacao`; `ponto.registro_batida`: `obrigacoes_excepcionais`. app/ponto/services/conta_pendente.py:19-25.
- `ponto.services.conta_pendente`: `conta_pendente`, `RECUPERAVEL`, `ESGOTADA`. app/ponto/services/conta_pendente.py:4-8.
- `ponto.services.espelho`: `ROTULO_CONTA_CHEGANDO`, `marca_da_conta`, `contas_da_janela`, `conta_no_intervalo`, `conta_do_dia`. app/ponto/services/espelho.py:142-188.
- `folha.previa`: `contas_dos_itens`, `contas_da_competencia`; `folha.retrato_folha`: `linhas_com_conta`, `numero_do_retrato`, `contar_contas_do_retrato`. app/folha/previa.py:29-47; app/folha/retrato_folha.py:153-168.
- `relatorios.cartao_pela_celula`: `referencias_ausentes`, `divergencia` com novos argumentos; comando `cartao_x_txt_divergentes` com as opções novas. app/relatorios/cartao_pela_celula.py:221,236; app/relatorios/management/commands/cartao_x_txt_divergentes.py:16.
- Assinaturas compatíveis: `classificar_export`, `montar_linhas_export`, `aprovar_lote`, `espelho_do_colab`, `_coletar_dados_espelho_mes`, `contexto_calendario`, `saldo_banco_da_rescisao`. app/folha/export.py:804,883; app/ponto/services/fechamento.py:1658; app/ponto/services/espelho.py:1328; app/relatorios/pdf_espelho.py:316; app/colaboradores/services/calendario.py:365; app/folha/services/rescisao.py:73.

Estado efetivo dos módulos carregados no processo em produção [nao verificado].

## 6. Regressão, Proibido e fila

- Nenhuma infração adicional ao Proibido identificada no diff fornecido. A prova financeira reutiliza `fechamento_lido` e a montagem existente. app/relatorios/cartao_pela_celula.py:281-285; app/folha/views.py:263-315.
- Os cenários originais sem fotografia e sem pedido foram restaurados. A expectativa de tranca do teste vizinho foi substituída pela expectativa de período aberto, relacionada ao bloqueio 2. app/ponto/tests/test_tela_gestao_he.py:118; app/ponto/tests/test_tela_gestao_he_filtros.py:324; app/ponto/tests/test_recalculo_apaga_aprovacao.py:226-228.
- **Fila 1 — Code:** custo excepcional do juiz e dos calendários da auditoria. app/ponto/services/conta_pendente.py:65-73; app/relatorios/furos.py:169-193.
- **Fila 2 — Code:** conferência isolada PDF × espelho ainda sem declaração das contas pendentes. app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58-69,113-114.
- **Fila 3 — Code:** qualificar o passivo mensal da pauta de dias em aberto. app/ponto/services/dias_em_aberto.py:115-141.

Identidade Git independente, execução da pista, suíte e situação em produção [nao verificado]. [nao verificado]

## 28/12 15:44 · sessao ba17f149244a · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | fila 0 | commit 483f33d829567d47b5b85164ec7e13e5a9cc2a42 | proximo: RED-CERTO e mutantes | onde: app/chamados/tests/test_reconstruir_lista_resolver.py:204

**1. Mesmo retorno. SIM.** A conta, os recortes, a ordenação, o tratamento de retratos ausentes, empresas vazias e `hoje=None` foram preservados. `app/ponto/services/gestao_he.py:480-534` (comparação com x_1).
- A URL mantém a mesma rota, o mesmo `urlencode` e a ordem `empresa`, `mes`, `ano`, inclusive para identificadores inteiros grandes. `app/ponto/services/gestao_he.py:465-468`.

**2. Caminho inteiro.** Nenhuma dependência de rota ou template encontrada nos caminhos examinados.
- Montagem, partição e competência. `app/chamados/services/resolver.py:142-169`.
- Resposta composta e enriquecimento. `app/chamados/services/resolver.py:231-253`, `app/chamados/services/resolver_caso.py:395-448`.
- Os `reverse` da gaveta pertencem a outros caminhos. `app/chamados/services/resolver_caso.py:226,253,256,265,362`.
- Publicação, controle, confirmação e purga. `app/chamados/services/lista_resolver_lavrada.py:246-283,403-413,469-481`.
- A trilha eventualmente criada dispara um sinal que retorna na ausência de requisição POST. Nenhuma tarefa decorrente encontrada. `app/core/observ.py:152`, `app/chamados/signals.py:477-481`, `app/chamados/services/lista_resolver_lavrada.py:308-311`.

**3. Outros relógios.** Nenhum consumidor adicional encontrado. Os consumidores de produção identificados são a Central e Relatórios. `app/chamados/views.py:877-880`, `app/relatorios/views.py:46-52`.

**4. Leitores do campo `url`.** A tabela consome empresa, competência e pendências. Os templates continuam recebendo os endereços pelo serviço original. `app/chamados/services/resolver.py:70-84`, `app/templates/chamados/partials/_he_da_central.html:19`, `app/templates/relatorios/index.html:130-131`.

**5. O teste morde. SIM.** Executa o comando real com `--apply` nas duas URLconfs. Na base, a segunda execução alcançaria o `reverse` sem namespace `ponto`, reproduzindo x_2. Confere expressamente a linha de HE de 31 minutos, a igualdade dos campos gravados e o controle completo. `app/chamados/tests/test_reconstruir_lista_resolver.py:46-49,204-219`, `app/config/urls_core.py:4-7`.

**6. Entre merge e recarga.**
- A lista antiga consegue chamar o serviço novo pela assinatura preservada. Uma execução antiga do relógio no core continua sujeita à queda original. `app/ponto/services/gestao_he.py:459-468`.
- Lista nova com serviço antigo daria `AttributeError`. Contudo, a lista é carregada durante `AppConfig.ready()`, antes das chamadas preguiçosas ao serviço. Após o merge concluído, não identifiquei produtor dessa combinação nos processos inicializados. `app/chamados/apps.py:8-10`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:140-141`.
- A janela de escrita física dos arquivos durante o merge é [nao verificado].

**7. Testes vizinhos.** Nenhum afrouxamento identificado em x_1. Os dois dublês mudaram de função e conservaram as asserções. `app/chamados/tests/test_lista_resolver_lavrada.py:73-80`, `app/chamados/tests/test_resolver_lavrado.py:375-384`.

**Portão 7b:** nenhum achado bloqueante identificado. `CLAUDE.md:166-173`. Hash e base não conferidos independentemente por Git, execução dos testes, mutantes e resultado pós-publicação [nao verificado]. [nao verificado]

## 28/12 15:42 · sessao 91ed526cbb64 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: ajustar o rito da quarta volta | onde: .claude/skills/cura-e-selos/SKILL.md:52

**DIVERGENCIA 1:** O aval permite “mais uma volta em cópia” (x_1_aval.txt:1). A regra exige escalonar ao opus após três voltas Codex, em leitura distinta da final. A terceira já consta em app/docs/RELATO.md:27162.
Correção mínima: acrescentar o escalonamento ao opus, preservando o escopo dos três casos. .claude/skills/cura-e-selos/SKILL.md:51-54.

**OBSERVACOES**
1. Escopo, recusas, fila dos dois casos restantes, ordem e condição de subida conferem com o aval. x_1_aval.txt:1; x_2_a_pergunta.txt:1.
2. Reservar os mutantes para a cadeia que abre a leitura final. app/docs/CORTES.md:921.
3. Cumprir o censo obrigatório e o verificador de import tardio antes da reserva da VM. CLAUDE.md:177; app/docs/CORTES.md:2385-2386.
4. A suíte inteira pela volta_intermediaria exige `--motivo "pouso TXT-RESCISAO-DOMINIO"`; o APROVA-DIFF deve corresponder ao diff efetivo. bin/volta_intermediaria.sh:35-36; bin/disjuntor.py:2581.
5. A sonda registra 173 desligados inicialmente, depois 134 montagens e 38 erros, com 54 recusas entre as montagens. Conferir o universo e distinguir recusas legítimas de erros no dia da subida. x_4_as_medidas.txt:4,12-16.

**NAO VERIFICADO:** o aval de 15:40 e a pergunta de 15:33 nos documentos da cópia, o hash independente, o código da volta 3 e a incidência produtiva dos cinco casos. [nao verificado]

## 28/12 15:35 · sessao deeab5f23ec4 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | produto 10 de 10, teste 37 de 45 | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/services/gestao_he.py:470

1. Conta única por competência, sem URL. `app/ponto/services/gestao_he.py:470`
2. Endereço gerado pelo serviço, preservando os parâmetros e sua ordem. `app/ponto/services/gestao_he.py:459`
3. Relógio e dois dublês atualizados, com asserções preservadas. `app/chamados/services/lista_resolver_lavrada.py:141`, `app/chamados/tests/test_lista_resolver_lavrada.py:73`, `app/chamados/tests/test_resolver_lavrado.py:375`
4. Teste de reconstrução com HE real, igualdade das linhas publicadas e controle completo. Mutante: restaurar a chamada a `pendentes_na_central`, provocando `NoReverseMatch`. `app/chamados/tests/test_reconstruir_lista_resolver.py:204`
5. Teste de equivalência dos retornos e delegação da conta. Mutante: remover a atribuição da URL, provocando falha ao extrair o endereço. `app/chamados/tests/test_atalho_he_na_central.py:171`

Diff entregue nos seis arquivos autorizados, sem commit. [nao verificado]

Execução dos REDs, mutantes, suíte e comportamento em produção [nao verificado]. [nao verificado]

## 28/12 15:31 · sessao 99f6789fe255 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | produto 0 de 8, teste 0 de 45 | proximo: autorizar revisão do sétimo arquivo | onde: app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:103

O selo fora da lista autorizada exige expressamente o campo `url` no retorno do serviço. As linhas 103, 125 e 138–146 contradizem F4-30.

Parei conforme a restrição de escopo, com a cópia intacta.

**Outros `reverse` alcançados pelo relógio:** nenhum identificado na leitura estática de `app/chamados/services/lista_resolver_lavrada.py:138–153` e `app/chamados/services/resolver_caso.py:395–449`.

Suíte, RED e mutantes [nao verificado]. [nao verificado]

## 28/12 15:29 · sessao e6e081423b7a · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 90 de 220, teste 319 de 320 | proximo: Code executar REDs, mutantes e suíte | onde: app/colaboradores/services/estrutura.py:439

**Construção concluída dentro do teto.** Verde de construção estática. Certificação funcional [nao verificado]. [nao verificado]

### Decisões

- **D-1:** Escritores `ligar_externo` e `desligar_externo`, com validação, transação, trava e recusa de ocupação. `app/colaboradores/services/estrutura.py:439,495`
- **D-2:** Trilha estrita com nome externo e frases do Histórico adaptadas. `app/colaboradores/services/estrutura.py:510`, `app/core/atos_de_gestao.py:434`
- **D-3:** Conta ocupada recusa indicando o titular. `app/colaboradores/services/estrutura.py:459`
- **D-4:** Supervisores exclusivamente com ficha. Contas de externos continuam ocupadas. `app/core/views_supervisao_campo.py:80,120`, `app/colaboradores/services/estrutura.py:348`
- **D-5:** Identidade externa pela PK da ligação, com atribuição temporal dos atos, gaveta e PDF. `app/core/atos_de_gestao.py:571,605`, `app/core/views_painel_campo.py:131`
- **D-6:** Nome e horário do externo na visão da conta. `app/core/atos_de_gestao.py:641`
- **D-7:** Função comum `titular_da_ligacao` fornece nome e chave histórica. `app/colaboradores/services/estrutura.py:341`
- **D-8:** Nomes e vínculos consultados em lote. Contagem efetiva de consultas [nao verificado]. `app/core/views_painel_campo.py:66`, `app/core/atos_de_gestao.py:434,614`

### RED-CERTO

Mutantes prescritos para execução pelo Code. Os resultados abaixo ainda estão [nao verificado].

| RED | Teste | Trecho correto → defeito literal | [nao verificado]
|---|---|---|
| R1 | `app/core/tests/test_painel_campo_externo.py:35` | Restaurar `ligacoes_vivas = estrutura.ligacoes_vivas()`. Na base, a carga recebe `dono=None` em `app/core/views_supervisao_campo.py:85` e chega a `pessoa.situacao` em `app/colaboradores/services/estrutura.py:361`. |
| R2 | `app/core/tests/test_supervisao_campo.py:129` | `.filter(colaborador_id__isnull=False)` → retirar o filtro do quadro. |
| R3 | `app/core/tests/test_supervisao_campo.py:150` | `ligacoes_vivas().values('usuario_id')` → `ligacoes_vivas().filter(colaborador_id__isnull=False).values('usuario_id')`. |
| R4 | `app/core/tests/test_painel_campo_externo.py:68` | `('externo', ligacao.pk)` → `('externo', ligacao.nome_externo)`. |
| R5 | `app/core/tests/test_painel_campo_externo.py:83` | `if ligacao.inicio <= instante and (ligacao.fim is None or instante < ligacao.fim):` → `if ligacao.fim is None:`. |
| R6 | `app/colaboradores/tests/test_ligacao_conta.py:315` | Retirar ambas as chamadas `_conta_ja_e_dela(usuario_id, None)` de `ligar_externo`. |
| R7 | `app/colaboradores/tests/test_ligacao_conta.py:458,468` | `except IntegrityError:` com releitura e `raise` → `except IntegrityError: return None`. Para o clique serializado, engolir `SupervisaoRecusada` da primeira conferência e devolver `None`. |
| R8 | `app/colaboradores/tests/test_ligacao_conta.py:326` | Desindentar `_trilhar_conta(...)` para fora de `with transaction.atomic():`, nas duas funções. |
| R9 | `app/colaboradores/tests/test_ligacao_conta.py:340` | Retirar `_conferir_conta_protegida(...)` de cada função nova. |
| R10 | `app/colaboradores/tests/test_ligacao_conta.py:349` | Inserir `ligacao.usuario.user_permissions.clear()` antes do retorno de cada escritor. |
| R11 | `app/core/tests/test_painel_campo_externo.py:126` | Trocar o `in_bulk` dos externos por `LigacaoConta.objects.get(pk=pk)` individualmente. No quadro, acrescentar uma consulta individual por ligação externa. |

Selos complementares e seus mutantes:

- Normalização e período. `nome.strip()` → `nome`. `app/colaboradores/tests/test_ligacao_conta.py:276`
- Validação. Retirar a conferência de nome ou de `contas_de_gestao()`. `app/colaboradores/tests/test_ligacao_conta.py:298`
- Identidade inválida. `if nome is None: raise Http404` → `nome = nome or 'Sem nome'`. `app/core/tests/test_painel_campo_externo.py:111`
- Frase da trilha. `'nome': nome` → `'nome': None` na projeção de `LigacaoConta`. `app/core/tests/test_painel_campo_externo.py:120`

### Guarda dos vizinhos

- `app/core/portas.py:467` já identifica o escritor pelo módulo `estrutura.py`.
- `app/core/urls.py:47` já aceita tipo e PK no endereço existente.
- `app/core/management/commands/gerar_diagrama.py:45` possui lista explícita de portas que já omite os escritores de ligação. Regeneração e selo do diagrama [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:44`

### Conferência pendente

Sintaxe AST dos sete arquivos Python e `git diff --check` conferidos. Os oito arquivos autorizados compõem a entrega.

Execução dos REDs, mutantes, suíte, caso no navegador, igualdade dos 33 direitos e consultas efetivas [nao verificado]. Certificação pelo Code e opus pendente. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py::ligar_conta, testemunha=LigacaoConta por ligacoes_vivas, RED=R1 a R11, quem-mais-le=os seis leitores do brief, juizes novos=0, padrao=Parallel Change.

## 28/12 15:24 · sessao 2f30ee00e14d · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: verde | produto 5 de 6, teste 3 de 15 | proximo: Code provar RED e mutantes na pista | onde: app/chamados/services/lista_resolver_lavrada.py:463

1. Lista renomeada para `selecionados`. Consulta, ordem e retorno preservados. Mutante: restaurar a reutilização de `candidatos`, reproduzindo `?list`. `app/chamados/services/lista_resolver_lavrada.py:459-469`.
2. Os dois filtros passam a usar `colaborador_id` com o PK. Mutante: restaurar o campo anterior, provocando `FieldError`. `app/api/tests/test_api_bater_pwa.py:104` e `app/chamados/tests/test_avisos_resolver_chamados.py:130`.
3. Dublê oferece as duas funções. Mutante: retirar `avisar_resolver`, provocando `ImportError`. `app/ponto/tests/test_juiz_unico_eventos.py:146`.

**Fora da lista:** nenhum outro erro equivalente encontrado na busca textual por consultas diretas.

**[nao verificado]** Referências indiretas, execução dos testes, mutantes e comportamento em produção. Certificação pendente do Code e do opus. [nao verificado]

Diff entregue nos quatro arquivos autorizados, sem commit. [nao verificado]

## 28/12 15:24 · sessao 7496efa4ae7f · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | commit 38ae8436005b2ece3d9100e90d0a19bd27cdf538 | proximo: devolver ao Ronald | onde: app/colaboradores/services/estrutura.py:34

## Bloqueios

**1. B1 — Origem ainda escapa da guarda do corte.**
- Mensal com participante identificado está curado. Legado e marca externa dependem do nome histórico da origem. `app/colaboradores/services/estrutura.py:34-56`
- Reprodução: marcar dezembro como pago em A, corte 28. Transferir para B, também corte 28, fechar janeiro e desligar em 29/12. Renomear A e mudar B para corte 21. A guarda perde a origem e a rescisão alcança novamente 21–27/12. `app/folha/admin.py:49-56` · `app/colaboradores/views.py:646-648,1655-1670` · `app/ponto/janelas.py:22-45` · `app/folha/services/rescisao_veredito.py:25-39`
- Mesmo defeito pelo cadastro: o POST grava diretamente a empresa sem registrar aquela transferência. Nomes fantasia iguais também associam empresas alheias, podendo recusar um corte legítimo. `app/colaboradores/views.py:1573,1602` · `app/colaboradores/services/colaborador.py:152-161` · `app/colaboradores/models.py:41-43,165-166`
- RED que falharia: variantes de renomeação, homônimos e cadastro em `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:79-102`.

**2. B2 — A recusa impede a duplicação, mas o remédio pode ser inalcançável.**
- Reprodução inversa ao teste: corte 21, lavrar 26/12 em janeiro, mudar para 28 sem arquivo vigente, recalcular dezembro, desligar em 27/12. A rescisão acusa duas contas. Refazer dezembro conserva janeiro. Refazer janeiro exclui a pessoa, cuja saída antecede o novo início de 28/12. `app/ponto/views.py:1254-1281` · `app/ponto/services/fechamento.py:562-572,875` · `app/folha/services/rescisao_txt.py:119-129`
- Também há recusa de recálculo para setembro/2026 entregue e protegido. Sua incidência no duplicado da sombra é [nao verificado]. `app/ponto/services/fechamento.py:39-53,864-867,1951-1963`
- RED que falharia: inverter o sentido do corte em `app/folha/tests/test_rescisao_txt.py:396-412` e refazer após o desligamento.

**3. B3 — Folga desautorizada ainda pode sair com dinheiro.**
- Autorizar folga comum com escala certa, lavrar, trocar para ciência pela Gestão HE e ter falha na relavratura. O motor devido zera o par, mas o gravado conserva `horas_folga_trabalhada`, adicional noturno e intra. A nova comparação examina somente `horas_extras_*`. `app/ponto/views.py:508-551` · `app/ponto/services/fechamento.py:2419-2430` · `app/ponto/motor_calculo_v2.py:1698-1734` · `app/ponto/services/dia_pago.py:225-242`
- A montagem pode emitir essas rubricas indevidas. `app/folha/services/rescisao_txt.py:38,57-64,150-164` · `app/folha/export.py:464-466`
- RED que falharia: trocar o período normal por folga trabalhada no teste `app/folha/tests/test_rescisao_gaveta_he.py:63-84`.

**4. B3 — A comparação pode recusar dinheiro legitimamente lavrado.**
- Reprodução: ciência vigente em feriado que vira folga, desligar a janela de HE pelo Admin da empresa e recalcular. O motor passa a pagar a dobra legítima, lançada em HE100/feriado. A montagem descarta todos os períodos de folga da comparação e recusa mesmo após relavratura. `app/colaboradores/admin.py:33-38` · `app/ponto/motor_calculo_v2.py:1633-1638,1694-1695,2887-2888` · `app/ponto/services/dia_pago.py:248-256` · `app/folha/services/rescisao_txt.py:54-64`
- Autorização posterior sobre dia com HE legítima também recusa até relavrar. A decisão sobrevive à falha e repetir o mesmo ato retorna sem novo recálculo. Não há garantia de transitoriedade. `app/ponto/portas/he.py:217-250`
- RED que falharia: estender `app/folha/tests/test_rescisao_txt.py:339-348` ao feriado com decisão vigente e conta atualizada.

**5. B3 — Retrato pode fingir que uma autorização já entrou na conta.**
- Pessoa excluída do mensal por desligamento, com uma hora legítima já lavrada. Autorizar mais 30 minutos e falhar a relavra. Executar `lavrar_dias_pagos` na competência entregue: o retrato conserva a hora antiga e atualiza o carimbo. Qualquer HE positiva passa a comprovar a autorização. A rescisão pode emitir somente a hora antiga. `app/folha/export.py:58-64` · `app/ponto/management/commands/lavrar_dias_pagos.py:120-125` · `app/ponto/services/dia_pago.py:552-558,604-611` · `app/folha/services/rescisao_txt.py:45-52`
- RED que falharia: conservar HE legítima positiva ao retratar após a autorização em `app/folha/tests/test_rescisao_txt.py:445-471`.

## Demais conferências

- **B1 — Outras portas.** Admin do colaborador é somente leitura. Transferência por importação, comando ou API [nao verificado]. `app/colaboradores/admin.py:73` · `app/core/admin.py:59-75`
- **B2 — Duas linhas legítimas.** Os períodos do mesmo dia são agregados na lavratura. Ajuste e versão oráculo ficam fora da recusa. `app/ponto/services/dia_pago.py:178-197,364-377` · `app/folha/services/rescisao_txt.py:120-123`
- **B3 — Unidade.** Horas gravadas versus minutos/60 coincidem nas cinco rubricas ordinárias de HE. O arredondamento acontece depois da comparação. Sem decisão, a checagem alcança somente pendências acima do limite, deixando uma lacuna adicional abaixo dele. Incidência [nao verificado]. `app/ponto/services/dia_pago.py:191-195` · `app/folha/services/rescisao_txt.py:28-38,61-64,150-151`
- **Fotografia.** Ciência sem alteração monetária invalida a aba antiga. Recibo legado reconhecido admite a cópia nas condições testadas. Download lê os bytes guardados. `app/folha/tests/test_rescisao_emissao.py:121-144` · `app/folha/views_rescisao.py:328-333`
- **Mensal e leitores.** Nenhuma mudança direta na montagem mensal pelo diff fornecido. Igualdade geral dos bytes [nao verificado]. Os leitores encontrados de `he_dias` e `he_de_fora` pertencem à rescisão. `app/folha/views.py:260-270,363-367` · `app/folha/views_rescisao.py:107-113,151-172`
- **Custo.** Lista sem consultas adicionais por pessoa, com selo de três consultas. Montagem completa acrescenta uma consulta de decisões revogadas. Medida efetiva [nao verificado]. `app/folha/tests/test_rescisao_gaveta_he.py:182-186` · `app/folha/services/rescisao_txt.py:55-56`

## Testes e fila [nao verificado]

- Os cinco espelhos corrigidos preservam as expectativas monetárias. O teste da gaveta perdeu a composição de HE legítima no próprio dia autorizado ao deslocá-la para outro dia. `app/folha/tests/test_rescisao_gaveta_he.py:127-166`
- Por leitura, os RED de origem, duplicidade, troca para ciência, fotografia e retrato mordem os defeitos antigos. O teste da ciência sem HE protege contra recusa excessiva. Execução independente [nao verificado]. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:58-102` · `app/folha/tests/test_rescisao_txt.py:396-471` · `app/folha/tests/test_rescisao_emissao.py:121-154`
- **Fila 1 — dono: construtor.** O teste revoga diretamente uma autorização, enquanto a porta produtiva revoga exclusivamente recusas do sistema. Produtor daquela autorização revogada [nao verificado]. `app/folha/tests/test_rescisao_txt.py:414-421` · `app/ponto/portas/he.py:520-535`

Os bloqueios 1, 3 e 5 são da mesma classe monetária de x_4. Os bloqueios 2 e 4 são regressões de indisponibilidade introduzidas pelas recusas. Enquadram-se no princípio de `CLAUDE.md:166-171`.

A sombra fornecida registrou zero transferências, um dia duplicado sem desligamento e zero negativas posteriores com HE gravada. Incidência dos novos bloqueios em produção [nao verificado]. Hash independente [nao verificado].

## 28/12 15:23 · sessao 2f6d2516010b · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: verde | produto 5 de 8, teste 20 de 80 | proximo: Code conferir suite, RED e mutantes | onde: app/chamados/reconciliador.py:1580

1. PDFs em instantes congelados distintos. Mutante: retirar o congelamento interno. RED x_2. `app/ponto/tests/test_tela_gestao_he_filtros.py:353`
2. Quatro funções incluídas em `CLASSIFICAR`. Mutante: retirar qualquer inclusão. RED x_2. `app/core/tests/test_medida_turno_do_par.py:398`
3. Seleção espera aviso, mensagem exata e período aberto. Mutante: retirar `not _sel` de `app/ponto/views.py:1441`. Prova em `app/ponto/tests/test_recalculo_apaga_aprovacao.py:226`.
4. PDF confere ambos os emissores, respectivas horas e marca exclusiva. Mutante x_3: substituir `donos.items()` por `list(donos.items())[:1]`. `app/folha/tests/test_pdf_export_conservacao.py:409`
5. Critério único de pendência recebe as linhas de partida. Mutante: restaurar `eventos_pendentes().select_for_update()`. RED x_2. `app/chamados/reconciliador.py:1580` e `:1852`.
6. Dublê responde à trava da entrega e à consulta de contas pendentes. Mutante: retirar essas respostas. RED x_2. `app/chamados/tests/test_e4b_c4v14_memoria.py:72`
7. Contagem atualizada para 145, confirmada por leitura estática da AST. Mutante: restaurar 143. `app/chamados/tests/test_e4c_f5_duble_conforme.py:26`

**Datas lidas pelas quatro funções**

- `montar_previa` — dia civil da consulta, janela da competência e datas gravadas das células e perguntas. `app/folha/previa.py:65-109`
- `preview_exportacao` — dia civil da consulta e data da entrega registrada. `app/folha/views.py:458-494`
- `raiox_export` — dia civil da consulta e datas de retenção publicadas. `app/folha/views.py:727-758`
- `pendentes_na_central` — dia civil da consulta e datas do retrato de HE. `app/ponto/services/gestao_he.py:497-523`

Nenhuma das quatro funções decide a que dia pertence uma batida, conforme os trechos acima.

**Conferência pendente:** suite, execução dos mutantes e equivalência da consulta SQL [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 28/12 15:21 · sessao 168ce96d278a · EVENTO-PRESO-PELA-CONVERSA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 9507fbdeec4b828a32c9c51c7e56facb6271268a | proximo: pouso do passo 1 | onde: app/ponto/supra_juiz.py:675

**1. Decisão do sistema preservada.**
- Antes, literal `CSF_COM_CONVERSA_PRESERVADO`. Depois, constante com exatamente o mesmo valor. Guarda e lista de impedimentos equivalentes. `app/ponto/supra_juiz.py:675,714-716`
- Consumidor mantém o adiamento diante de qualquer impedimento. `app/chamados/reconciliador.py:1836-1845`
- Cron preserva contagem, decisão de retratar e alarme. `app/config/crons.py:671-678`, `app/ponto/management/commands/supra_juiz.py:214-248`
- As quatro asserções literais continuam válidas. `app/ponto/tests/test_e4b_c5_sem_banco.py:312`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:84`, `app/ponto/tests/test_o_outbox_celula.py:1039`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:335`
- Nenhuma ocorrência adicional do texto encontrada em templates, crons ou sondas de `app/` e `bin/`. Sondas externas à cópia [nao verificado].

**2. Compatibilidade do passo 1.** Nenhum import novo exigido pelo consumidor. A constante nasce antes da função que a utiliza. `app/chamados/reconciliador.py:1809-1817`, `app/ponto/supra_juiz.py:675-679`

**3. Compatibilidade do passo 2.** Todos os nomes de aplicação necessários ao leitor estão disponíveis após o passo 1.
- `CSF_COM_CONVERSA_PRESERVADO`, `conversas_csf_em_lote`, `perguntas_que_seguram_csf`, `motivo_retratacao_da_lavra`, `pode_executar_csf` — `app/ponto/supra_juiz.py:675,769,785,660,808`.
- `ChamadoColaborador`, `PerguntaDisputa` — `app/chamados/models.py:41,3016`.
- `FURO_MODULES`, `CelulaDia`, `janelas_de_regeneracao` — `app/chamados/catalogo/furo_modulos.py:15`, `app/escala/models.py:1916`, `app/escala/services/regeneracao.py:37`.
- `cache` e `Q` já são importados pelo leitor atual. `app/chamados/reconciliador.py:1809-1811`
- A condição de compatibilidade é que os processos tenham carregado o passo 1 antes da troca seguinte. Recarga efetiva [nao verificado].

**4. Getattr.** Pode mascarar ausência da constante no dublê, inclusive sob o leitor seguinte. Os testes que chamam o juiz real continuam capazes de detectar essa ausência. `app/ponto/tests/test_e4b_c5_sem_banco.py:110-116`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:82-84`

**Fila 1 — dono: testes E4B.** Retirar o fallback após o pouso dos dois passos e conferir a adaptação dos dublês ao import de `PerguntaDisputa` do passo 2. `app/ponto/tests/test_e4b_c5_sem_banco.py:98-116,477-489`

**5. Mutante correto.** A nova âncora coincide com a guarda atual e remove integralmente sua condição e seu efeito. O executor exige ocorrência única. `app/chamados/tests/e4b_c7_mutantes.py:81-82,346-354`, `app/ponto/supra_juiz.py:714-715`

O anexo x_3 informa os controles verdes e os três defeitos mortos. Execução independente, identidade Git da cópia e diff integral do passo 2 [nao verificado].

## 28/12 14:32 · sessao 125c692e7a82 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: encerra e volta | pioras confirmadas 5 de 18 | commit 7e13b7c1b64d62c345c7b815862eb5cf064fcc5e | proximo: devolver a lista | onde: app/ponto/turnos.py:1366

**1. Os 18 dias pela lei**

1. **col1109 21/12 — piora confirmada.** A jornada começou em 20/12 às 19:15. O dia 21 deve receber zero. A nova cria 395,1 min trabalhados e 60 pagos indevidamente. L-085, `app/docs/LEIS.md:119`.
2. **col879 26/09 — sem resposta da lei.** Três entradas concorrentes e duas possíveis saídas. O envelope permite 1.469,1 min, mas não determina qual marca fecha a jornada. L-087, `app/docs/LEIS.md:121`, `app/docs/CORTES.md:911`.
3. **col988 16/10 — cadastro.** Jornada cadastrada de 720 min contra marcos 07–15. A queda de 728,5 para zero não pode ser certificada como acerto. L-084, `app/docs/LEIS.md:118`.
4. **col820 28/10 — piora confirmada.** Devido 19:06–22:00 = 173,7 min pela janela do dia. A nova soma 436,7 min pertencentes ao dia 29, exatamente 480 menos 43,3 de pausa. L-085/L-097, `app/docs/LEIS.md:117-119`.
5. **col297 21/09 — ambas erram.** A jornada iniciada às 23:15 está sem fechamento comprovado. Hoje atribui-lhe o agrupamento errado, com zero trabalhado. A nova fica 1.100,4 min mais longe do zero comprovável e cria 620,1 de HE. L-085/L-087/L-132, `app/docs/LEIS.md:119,121,155`.
6. **col868 14/10 — piora confirmada.** As marcas matinais pertencem à jornada iniciada em 13/10 às 19:05. Devido no dia 14: zero. Nova: 293,3. `app/docs/LEIS.md:119`.
7. **col868 18/10 — piora confirmada.** Mesma figura, jornada iniciada em 17/10 às 18:59. Devido no dia 18: zero. Nova: 280,7. `app/docs/LEIS.md:119`.
8. **col924 13/09 — sem resposta da lei.** Sem célula, não está determinado se 23:01 encerra a jornada ou inicia outra. A nova incorpora trabalho até 14/09 às 21:23, acrescentando 74,4 de trabalhado e 134,4 de HE. `app/docs/LEIS.md:121,158`, `app/docs/CORTES.md:911`.
9. **col924 21/09 — sem resposta da lei.** Se a S das 13:04 do dia 22 realmente encerra o dia 21, o par cabe nas 26 h. Seu papel permanece indeterminado. A nova acrescenta 1.189,8 trabalhados e 845,9 de HE. A marca retratada não participa. `app/docs/LEIS.md:76,121`, `app/docs/CORTES.md:911`.
10. **col451 05/10 — sem resposta da lei.** A E das 06:56 pode pertencer ao plantão anterior ou iniciar o par de 24 h que a nova remunera. Falta pausa fechada para aplicar L-115. `app/docs/LEIS.md:158`.
11. **col451 23/10 — sem resposta da lei.** Mesma ambiguidade. Este dia já foi expressamente destinado à lista do admin. `app/docs/CORTES.md:908`.
12. **col788 24/09 — ambas erram.** Hoje inclui 57,9 min adicionais ao bloco de 480. A nova elimina esse acréscimo, mas indeniza 60 min apesar da pausa registrada superar 60 min. Fica 57,9 min mais perto no trabalhado e piora 60 na pausa paga. `app/docs/LEIS.md:79-82,117`.
13. **col788 30/09 — ambas erram.** Há pausa de 113,9 min e fechamento às 21:59. Pela janela 14–22, o trabalhado fica entre 419,2 e 479,2, conforme a incidência do desconto da pausa já fora da janela. A nova, 959,2, fica entre 54,4 e 174,4 min mais longe e cria 120 de pausa paga. Recorte exato [nao verificado]. `app/docs/LEIS.md:79-82,117`.
14. **col788 02/10 — sem resposta da lei sobre o agrupamento.** Se todas as pernas formassem uma jornada, 1.536,3 brutos menos 164,8 de pausas dariam os 1.371,5 da nova. A pertença do bloco iniciado às 00:02 ao dia anterior exige confirmação. Os 951,5 de HE não se justificam pelo teto. `app/docs/LEIS.md:117,119`, `app/docs/CORTES.md:911`.
15. **col820 05/10 — piora confirmada.** O par fechado comprovado é 20:14–21:22 = 68,9 min. A E isolada posterior não tem pausa fechada que autorize L-115. A nova acrescenta 1.228,2 trabalhados e 748,2 de HE. `app/docs/LEIS.md:119,158`.
16. **col879 16/10 — ambas erram.** 19:55:22–05:00 menos 60 = 484,6 min. Hoje: 480. Nova: 1.771,6, incluindo os 1.287 min do par seguinte. Fica 1.282,4 min mais longe e cria 747 de HE expressamente vedados neste dia. `app/docs/CORTES.md:916,967`.
17. **col302 06/12 — ambas erram na leitura fornecida.** Se a última S encerra o par, devido 1.441,4 − 60 = 1.381,4, pausa paga zero. A nova fica 1.321,4 min mais perto no trabalhado, mas paga 60 indevidos. Confirmação do fechamento [nao verificado]. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:908,911`.
18. **col627 17/12 — ambas erram.** Devido 660,4 min no dia 17 e 653,2 no dia 18. Hoje acumula os dois; a nova também funde as jornadas e fica mais 13 min distante. O segundo plantão já consta como jornada própria em `app/docs/CORTES.md:1078`. L-085, `app/docs/LEIS.md:119`.

**2. Causas agrupadas no produto x_2**

- **Dias 1, 6 e 7:** regressão na atribuição do dia. `papel_por_minuto_da_ata` passa a publicar donos também pelas luzes; `parear_turnos` interrompe o turno por dono diferente ou outra entrada; `_mk` privilegia esse dono. `app/ponto/turnos.py:1768,1199,1362-1369,301`.
- **Dias 4, 15, 16 e 18:** persiste a herança de até seis horas do motor, capaz de sobrepor o dia reconhecido pelo juiz. Já existia e o candidato amplia sua exposição. `MotorBase.calcular_mes`, `app/ponto/motor_calculo_v2.py:2819-2843`.
- **Dias 5, 8–14 e 17:** a combinação do fecho até 26 h com reconhecimento de continuidade e dispensa da ata curta amplia os pares aceitos. A remoção do teto antigo é autorizada. O agrupamento incorreto é o risco da implementação. `parear_turnos`, `app/ponto/turnos.py:1372-1432,1529,1568-1586`.
- `periodos_de_turnos` entrega `atas_curtas` como recusadas ao leitor do motor, embora preserve os períodos geométricos. Isso permite que a conta divirja dos turnos apresentados. `app/ponto/adaptador_motor.py:54-56`, `app/ponto/motor_calculo_v2.py:676,744-748`.
- A passagem exata de cada marca pelos ramos acima, sem a ata completa e sem rastreio da execução, permanece [nao verificado].

**3. Jornada de 24 horas**

- TETO-VIRA-AVISO: “o teto previsto+4h deixa de cortar o par e vira aviso; o corte de 26 h continua”. E “jornada longa vira aviso para conferir, nao HE automatica”. `app/docs/CORTES.md:911`.
- As 26 h continuam como limite de fecho. Dentro dele, a existência de um par ainda depende do papel das marcas. `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:367,1058-1066`.
- L-115 determina: “essa batida e a SAIDA do turno pela posicao, qualquer que seja o tipo GRAVADO”, depois de pausa fechada. Sem essa condição, não resolve a concorrência entre saída de ontem e entrada de hoje. `app/docs/LEIS.md:158`.

**4. Critério de fechamento**

**Encerra.** O x_1, item (4), exige “nenhum dia que hoje esta certo pela lei passa a errado” e determina “se ainda piora alguem [...] encerra e volta a mim com a lista”. `x_1_aval.txt:8`.

O caso de origem tem gabarito de 525 min trabalhados e zero pausa paga. Seu resultado específico nesta volta [nao verificado].

**5. Proibido**

- Catraca e placar: nenhum arquivo correspondente no diff x_2. Juiz novo independente não identificado. `app/ponto/turnos.py:1164,1601`.
- O diff altera reconhecimento de pausas, base de HE e releitura do calculador. Os limites numéricos das classes e o raio de 90 min são preservados. `app/ponto/turnos.py:891,1235,1601`, `app/ponto/motor_calculo_v2.py:838,3339,3997`.
- O alcance financeiro exclusivamente restrito à entrada antes do marco não está demonstrado. `reler`, `app/ponto/calculador/periodo.py:622,765-790`.

**6. Parte aproveitável e parte que carrega as pioras**

- Acertos observados na entrada antes do marco e preservação de sua base financeira. `app/ponto/motor_calculo_v2.py:2054-2079`, `app/ponto/calculador/alimentacao.py:182-187`.
- Acertos observados no reconhecimento de pausa e saída posicional. `app/ponto/turnos.py:840-843,1398-1413`.
- O aviso C9 é coerente com o corte. `app/ponto/turnos.py:173-194,1557-1564`.
- As pioras concentram-se na atribuição do dia, no fecho e na continuidade ampliados, com exposição da herança legada. `app/ponto/turnos.py:1366-1432`, `app/ponto/motor_calculo_v2.py:2819-2843`.
- A segurança de cada mudança isoladamente [nao verificado]. Os acertos foram medidos sobre o candidato conjunto.

## 28/12 14:27 · sessao ca1ff237c149 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 5 de 20, teste 50 de 60 | proximo: Code conferir C1 e C2 e levar o achado a Ronald | onde: app/templates/chamados/resolver.html:88

## Entrega

- **C1.** Pílula exibe o aviso no texto e no `title`, preservando o contador de dias. `app/templates/chamados/painel_gestao.html:119,121`.
- **C2.** A marca existente acompanha o calendário da competência até seu título. `app/chamados/services/resolver_he.py:35,73`, `app/templates/chamados/partials/_resolver_pessoa.html:22`.
- F2-15 respeitada. Nenhuma consulta, cálculo ou juiz acrescentado. `app/chamados/services/resolver_he.py:32-36`.

## RED-CERTO

| RED | Trecho curado | Defeito literal | Falha esperada |
|---|---|---|---|
| C1 | `{% if he_central.n_conta_chegando %} {{ he_central.n_conta_chegando }} pessoas com a conta chegando.{% endif %}` e `{% if he_central.n_conta_chegando %} &middot; {{ he_central.n_conta_chegando }} pessoas com a conta chegando{% endif %}` | Remover ambos os trechos. | Aviso ausente na pílula com zero dias a decidir. `app/chamados/tests/test_atalho_he_na_central.py:409` |
| C2 | `'marca_conta': cal['marca_conta'],` | Remover esse trecho do dicionário em `app/chamados/services/resolver_he.py:73`. | Título da competência pendente perde a marca. A prova também confere 122 minutos gravados e, após relavra e baixa, 149 minutos sem marca. `app/chamados/tests/test_resolver_gaveta.py:90,114-117` |

## Censo dos leitores de produção

| Leitor | Estado |
|---|---|
| Gestão de HE, HTML. `app/ponto/views.py:977`, `app/templates/ponto/gestao_he.html:100,125` | tem marca |
| Gestão de HE, PDF. `app/ponto/views.py:818,856-867` | tem marca |
| Central, pílula. `app/chamados/views.py:838,858`, `app/templates/chamados/painel_gestao.html:119,121` | tem marca |
| Central, gaveta. `app/chamados/views.py:865-869`, `app/templates/chamados/partials/_he_da_central.html:3,21` | tem marca |
| Relatórios, atalho. `app/relatorios/views.py:52`, `app/templates/relatorios/index.html:129,133` | tem marca |
| Resolver, calendário da pessoa. `app/chamados/services/resolver_he.py:35,73` | tem marca |
| Resolver, ato individual e coletivo. `app/chamados/views_resolver.py:442` | tem marca no calendário recebido |
| Gestão de HE, seleção para atos. `app/ponto/services/gestao_he.py:455-460`, `app/ponto/views.py:600,671` | falta na saída operacional, composta por dias e minutos |
| Resolver, lista e contadores. `app/chamados/services/resolver.py:70-83`, `app/chamados/views_resolver.py:174-194`, `app/templates/chamados/resolver.html:88` | falta |
| Resolver, fotografia da lista. `app/chamados/services/lista_resolver_lavrada.py:85,113-118` | falta |

## Achado fora da lista autorizada

A lista principal da Resolver também exibe a frase com os minutos gravados de HE sem a marca. O transporte perde a informação ao montar os casos. É outro leitor da mesma classe. `app/chamados/services/resolver.py:75-83`, `app/chamados/services/resolver_caso.py:165`, `app/templates/chamados/resolver.html:88`.

## Conferência

- AST dos três arquivos Python alterados conferida.
- Igualdade byte a byte do template-base conferida ao suprimir os dois ramos condicionais. `app/templates/chamados/painel_gestao.html:119,121`.
- Diff entregue nos cinco arquivos autorizados, sem commit. [nao verificado]
- Execução dos RED, mutantes, suíte, HTML renderizado e comportamento em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=`app/ponto/services/conta_pendente.py:8`, testemunha=`conta_pendente`, RED=C1 e C2, juízes novos=0, padrão=Single Source of Truth.

## 28/12 14:23 · sessao d6405c6ac598 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 5 | so B 9 | as duas 1 | nenhuma 2 | sem resposta 3 | proximo: conferir a chave | onde: app/docs/LEIS.md:117

```json
[
  {"i":1,"dia":"col922 2026-11-10","certa":"B","trab":409.6,"paga":0,"perto":null,"motivo":"Pausa incompleta pré-assinalada de 60 min, sem indenização. L-031/L-032, app/docs/LEIS.md:79-82."},
  {"i":2,"dia":"col130 2026-11-18","certa":"B","trab":669.0,"paga":0,"perto":null,"motivo":"Entrada e saída reais, menos 60 minutos. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":3,"dia":"col922 2026-11-26","certa":"A","trab":422.7,"paga":0,"perto":null,"motivo":"Pausa pré-assinalada e saída real pela RAMO2. app/docs/LEIS.md:79-82,117."},
  {"i":4,"dia":"col130 2026-12-16","certa":"A","trab":665.9,"paga":0,"perto":null,"motivo":"Entrada antecipada conta; pausa não completada desconta 60 minutos. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":5,"dia":"col302 2026-12-06","certa":"nenhuma","trab":1381.4,"paga":0,"perto":null,"motivo":"Última S encerra jornada inferior a 26 horas; desconta pausa cadastrada. app/docs/CORTES.md:911; app/docs/LEIS.md:79-82."},
  {"i":6,"dia":"col382 2026-10-26","certa":"A","trab":423.4,"paga":0,"perto":null,"motivo":"Pontas reais e pausa pré-assinalada. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":7,"dia":"col1109 2026-12-21","certa":"B","trab":0,"paga":0,"perto":null,"motivo":"Jornadas começam em 20/12 e 22/12; madrugada pertence ao plantão anterior. L-085, app/docs/LEIS.md:119."},
  {"i":8,"dia":"col988 2026-10-16","certa":"cadastro","trab":null,"paga":null,"perto":null,"motivo":"Cadastro de 720 minutos incompatível com marcos 07–15; pareamento indeterminado. L-084, app/docs/LEIS.md:118."},
  {"i":9,"dia":"col247 2026-10-24","certa":"B","trab":668.2,"paga":0,"perto":null,"motivo":"Antecipação integra trabalhado; pausa pré-assinalada de 60 minutos. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":10,"dia":"col382 2026-10-27","certa":"B","trab":423.9,"paga":0,"perto":null,"motivo":"Entrada e saída reais, menos pausa cadastrada. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":11,"dia":"col220 2026-11-10","certa":"B","trab":430.4,"paga":0,"perto":null,"motivo":"Pausa fechada de 55,6 minutos; última E é saída; supressão tolerada. L-031/L-115, app/docs/LEIS.md:80,158."},
  {"i":12,"dia":"col876 2026-11-08","certa":"cadastro","trab":null,"paga":null,"perto":null,"motivo":"Vigências sobrepostas, três marcas retratadas excluídas; resta entrada isolada. L-025/L-132, app/docs/LEIS.md:76,155."},
  {"i":13,"dia":"col220 2026-11-12","certa":"A","trab":421.4,"paga":0,"perto":null,"motivo":"Pausa fechada de 59,8 minutos; última E encerra jornada. L-031/L-115, app/docs/LEIS.md:80,158."},
  {"i":14,"dia":"col516 2026-11-21","certa":"B","trab":659.2,"paga":0,"perto":null,"motivo":"Antecipação conta e pausa incompleta desconta 60 minutos. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":15,"dia":"col130 2026-10-29","certa":"nenhuma","trab":671.9,"paga":0,"perto":null,"motivo":"Pausa fechada de 58 minutos; última E encerra jornada; supressão tolerada. L-031/L-115, app/docs/LEIS.md:80,158."},
  {"i":16,"dia":"col515 2026-11-30","certa":"A","trab":662.9,"paga":0,"perto":null,"motivo":"Entrada real e pausa pré-assinalada. app/docs/CORTES.md:916; app/docs/LEIS.md:79-82."},
  {"i":17,"dia":"col879 2026-09-26","certa":"sem resposta","trab":null,"paga":null,"perto":null,"motivo":"Três entradas possíveis; última marca pode iniciar outro plantão. app/docs/LEIS.md:118,121; app/docs/CORTES.md:1603-1606."},
  {"i":18,"dia":"col220 2026-12-19","certa":"B","trab":487.9,"paga":0,"perto":null,"motivo":"Pausa efetiva de 81,7 minutos e saída posicional. L-031/L-115, app/docs/LEIS.md:80,158."},
  {"i":19,"dia":"col262 2026-09-24","certa":"B","trab":677.9,"paga":0,"perto":null,"motivo":"Pontas reais e pausa pré-assinalada de 60 minutos. app/docs/CORTES.md:916; app/docs/LEIS.md:82."},
  {"i":20,"dia":"col489 2026-08-28","certa":"as duas","trab":839.3,"paga":0,"perto":null,"motivo":"Empate no trabalhado; B reconhece corretamente as duas pausas após troca de vínculo. L-132, app/docs/LEIS.md:155."}
]
```

**O que separa as contas**

- **1 e 3:** jornadas 23:07:19–06:56:53 e 23:03:26–07:06:05. A marca intermediária isolada exige pergunta; descontam-se 60 minutos, com indenização zero. L-031/L-032, app/docs/LEIS.md:79-82.
- **2, 4, 6, 9, 10, 14, 16 e 19:** a antecipação integra o trabalhado pela ENTRADA-IGUAL-SAIDA-V2; a prorrogação integra pela RAMO2. HE continua sujeita à decisão. app/docs/CORTES.md:916; app/docs/LEIS.md:117.
  - 2: 18:55:35–07:04:33; 4: 18:57:28–07:03:21; 6: 23:46:45–07:50:10. Pausa pré-assinalada de 60 minutos. app/docs/LEIS.md:82.
  - 9: 18:45:10–06:53:19; 10: 23:47:10–07:51:02; 14: 18:56:31–06:55:42. Pausa pré-assinalada de 60 minutos. app/docs/LEIS.md:82.
  - 16: 18:55:15–06:58:06; 19: 17:50:24–06:08:16. Pausa pré-assinalada de 60 minutos. app/docs/LEIS.md:82.
- **5:** 06/12 06:01:29–07/12 06:02:52. A última marca provavelmente encerra o plantão, descontados 60 minutos. O limite de 26 horas permite essa leitura; o caso exige confirmação administrativa. app/docs/CORTES.md:908,911.
- **7:** as marcas da madrugada de 21 pertencem à jornada iniciada em 20. As de 23 pertencem à iniciada em 22. L-085, app/docs/LEIS.md:119.
- **11, 13, 15 e 18:** quatro marcas, com pausa intermediária e última E exercendo papel de saída. L-087/L-115, app/docs/LEIS.md:121,158.
  - 11: 21:54:21–06:00:25, pausa 03:35:40–04:31:18. Supressão de 4,4 minutos, tolerada. app/docs/LEIS.md:80.
  - 13: 21:59:11–06:00:20, pausa 04:01:01–05:00:48. Supressão de 0,2 minuto, tolerada. app/docs/LEIS.md:80.
  - 15: 18:56:30–07:06:26, pausa 00:33:22–01:31:24. Supressão de 2 minutos, tolerada. Ambas perderam a saída. app/docs/LEIS.md:80,158.
  - 18: 21:30:36–07:00:15, pausa 03:08:25–04:30:08. Supressão zero. app/docs/LEIS.md:80.
- **20:** duas jornadas em 28/08, 00:00:38–08:00:01 e 22:00:24–06:00:12, com pausas de 59min57s e 59min55s. Empate aritmético; B acerta também o agrupamento e o desconto total de 119,9 minutos. L-132, app/docs/LEIS.md:155; app/docs/CORTES.md:908.

**Pontualidade:** diferenças brutas relevantes no dia 1, atraso de 7min19s e saída antecipada de 3min07s; dia 3, atraso de 3min26s; dia 9, saída antecipada de 6min41s; dia 14, de 4min18s. Aplicam-se tolerância e teto da L-093. app/docs/CORTES.md:754; app/docs/LEIS.md:113. O TETO-PAUSA-BATIDA trata especificamente da pausa cadastrada por duração. app/docs/CORTES.md:1119-1123.

**Onde a lei não basta**

- **8 e 12:** cadastro. No 12, excluídas as retratadas, resta a E isolada de 09/11 03:00, sem fechamento comprovado. app/docs/LEIS.md:76,118.
- **17:** 27/09 07:07:22 parece ser a entrada do plantão seguinte pelo padrão das marcas; a função dessa batida e a escolha entre as três entradas anteriores são [nao verificado]. app/docs/LEIS.md:121; app/docs/CORTES.md:1603-1606.
- **11, 13 e 15:** a conclusão numérica assume reconhecimento posicional da pausa fechada além do envelope de 90 minutos. A L-115 decide a saída após a pausa; o reconhecimento dessa pausa conserva margem de dúvida. app/docs/LEIS.md:82,158.
- Entrada real após meia-noite herda o dia do marco de início previsto mais próximo, observada a troca de vínculo. L-085/L-132, app/docs/LEIS.md:119,155; app/docs/CORTES.md:562.

Os dois casos de cadastro estão incluídos nos três sem resposta do resumo.

## 28/12 14:21 · sessao f7e3bc79f915 · - · - · origem=Ronald (tmux)

| Dia | Certa | Trab. | Paga | Fundamento |
|---|---|---:|---:|---|
| 15 | nenhuma | 671,9 | 0 | 18:56:30–07:06:26, pausa 58,0. L-031/L-115, LEIS.md:80,158; CORTES.md:2208. A identificação da pausa fora do envelope merece ressalva. |
| 16 | A | 662,9 | 0 | 18:55:15–06:58:06, pausa incompleta pré-assinalada de 60. LEIS.md:79,82,117; CORTES.md:916. |
| 17 | sem resposta | null | null | Três entradas possíveis. O padrão indica 27/07:07 como provável entrada seguinte, mas não determina o pareamento. LEIS.md:118,121; CORTES.md:911,1603–1606. |
| 18 | B | 487,9 | 0 | 21:30:36–07:00:15, pausa 81,7. A última E é saída posicional. LEIS.md:80,158; CORTES.md:916. |
| 19 | B | 677,9 | 0 | 17:50:24–06:08:16, pausa incompleta pré-assinalada de 60. LEIS.md:79,82,117; CORTES.md:916. |
| 20 | as duas | 839,3 | 0 | Duas jornadas em 28 após troca, pausas de 60,0 e 59,9. B agrupa corretamente ambas. Empate aritmético, perto=null. LEIS.md:119,155; CORTES.md:871. |

No dia 20, se a correção do agrupamento e do desconto de pausa também determinar o veredito, somente B está integralmente certa. O total de trabalho é idêntico nas duas contas.

## 28/12 14:21 · sessao 86cb9e76bbea · - · - · origem=Ronald (tmux)

| Dia | Certa | Trab | Paga | Fundamentação |
|---|---|---:|---:|---|
| 8 | cadastro | null | null | Cadastro de 720 minutos incompatível com marcos 07–15 e pausa de 60. LEIS:118,124. |
| 9 | B | 668,2 | 0 | Entrada e saída reais, 60 minutos pré-assinalados. LEIS:79,82,117; CORTES:916. |
| 10 | B | 423,9 | 0 | Entrada e saída reais, pausa sem par descontada. LEIS:79,82,117; CORTES:916. |
| 11 | B, condicional | 430,4 | 0 | Pausa de 55,6 minutos, supressão tolerada, última E como saída posicional. LEIS:80,121,158. |
| 12 | cadastro | null | null | Vínculos potencialmente sobrepostos e marcações retratadas excluídas. LEIS:71–76. |
| 13 | A, condicional | 421,4 | 0 | Pausa de 59,8 minutos, supressão tolerada, última E como saída posicional. LEIS:80,121,158. |
| 14 | B | 659,2 | 0 | Entrada e saída reais, pausa sem par descontada. LEIS:79,82,117; CORTES:916. |

Nos dias 11 e 13, a conclusão depende de reconhecer como pausa fechada as duas marcações intermediárias, mesmo fora do raio de 90 minutos. A L-115 rege a saída uma vez reconhecida a pausa, e CORTES:2228 registra perguntas em aberto sobre o trabalhado com pausa parcial. Portanto, a leitura estrita admite “sem resposta” para esses dois dias.

## 28/12 14:21 · sessao 2145ddd721d8 · - · - · origem=Ronald (tmux)

| Dia | Certa | Trabalhado | Pausa paga | Fundamentação |
|---|---|---:|---:|---|
| 1 | B | 409,6 | 0 | 23:07:19–06:56:53, descontados 60 minutos. |
| 2 | B | 669,0 | 0 | 18:55:35–07:04:33, descontados 60 minutos. |
| 3 | A | 422,7 | 0 | 23:03:26–07:06:05, descontados 60 minutos. |
| 4 | A | 665,9 | 0 | 18:57:28–07:03:21, descontados 60 minutos. |
| 5 | nenhuma | 1381,4 | 0 | 06:01:29–06:02:52 do dia seguinte, descontados 60 minutos. A última marca encerra a jornada. |
| 6 | A | 423,4 | 0 | 23:46:45–07:50:10, descontados 60 minutos. |
| 7 | B | 0 | 0 | As jornadas efetivas começam nos dias 20 e 22. Nenhuma pertence ao dia 21. |

As pontas reais contam conforme L-097 e ENTRADA-IGUAL-SAIDA-V2 (app/docs/LEIS.md:117; app/docs/CORTES.md:916). A pausa incompleta, com cadastro não indenizável, é preassinalada e demanda pergunta (app/docs/LEIS.md:79–82).

O dia 5 admite jornada longa inferior ao limite de 26 horas. Previsto mais quatro horas vira aviso. A separação exige vão de 11 horas (app/docs/CORTES.md:908,911).

O dia 7 segue a atribuição ao início da jornada, incluindo as marcas após meia-noite (app/docs/LEIS.md:119).

## 28/12 14:20 · sessao 461663844364 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 82, teste 286 | proximo: Code conferir os RED e devolver a Ronald os leitores fora da lista | onde: app/templates/chamados/painel_gestao.html:117

## Entrega por item

1. **Espelho:** os dois alertas separados recebem a marca da conta. `app/templates/ponto/espelho.html:88,93`.
2. **Auditoria:** HTML e PDF exibem todas as evidências da pendente. A limpa conserva o limite de 12 e o aviso de excedentes. `app/templates/relatorios/furos.html:46`, `app/relatorios/furos_pdf.py:76`.
3. **Gestão de HE:** os filtros operacionais excluem pessoas sem dias. O botão coletivo e sua confirmação contam as pessoas com dias sem decisão. `app/ponto/services/gestao_he.py:378,413`, `app/templates/ponto/gestao_he.html:85,349`.
4. **Central de HE — parcial:** o campo `n_conta_chegando` alimenta a gaveta e o atalho de Relatórios, preservando `pendentes`. A pílula principal está fora da lista autorizada. `app/ponto/services/gestao_he.py:534,557`, `app/templates/chamados/partials/_he_da_central.html:3`, `app/templates/relatorios/index.html:129`.
5. **Ranking:** composição corrigida, classificação pendente retirada e filtro compartilhado pelo HTML e PDF. `app/relatorios/views.py:1761,1801,1826`.
6. **Pendências do espelho:** inclusão da pendente sem fotografia ou furo, com quantidade vazia. `app/relatorios/views_pend.py:101`.
7. **Transação:** trava dentro de `transaction.atomic(savepoint=False)`. Varredor executado com **VIOLACAO=0**, 72 de 72 travas sob transação. `app/chamados/reconciliador.py:1849`, `bin/atomicidade_da_porta.py:97`.
8. **CSV:** escrita em buffer e um único `write`. `app/folha/views.py:884,913`.
9. **Botão fixo:** igualdade byte a byte de `index.html` com a versão de `6855bafea` conferida. Teste agora verifica a recusa do POST. `app/templates/folha/index.html:87`, `app/folha/tests/test_txt_conta_pendente.py:122`.
10. **Cenários:** IDs e resposta financeira acrescentados aos dublês, preservando as conferências existentes. `app/folha/tests/test_fechamento_para_folha.py:140,173`, `app/folha/tests/test_volta_do_fechamento.py:187`, `app/folha/tests/test_raiox_dias_deriva.py:68`.

## RED-CERTO

Defeitos propostos para o Code plantar. Execução dos testes e dos mutantes [nao verificado]. [nao verificado]

| RED | Trecho curado → defeito literal | Porta da prova |
|---|---|---|
| R1 | `{% if resumo_mes.conta_chegando %} {{ resumo_mes.marca_conta }}{% endif %}` → remover de qualquer um dos dois alertas. | `app/ponto/tests/test_espelho_conta_pendente.py:85`, `app/api/tests/test_conta_pendente_webview.py:11` |
| R2 | `fur = card['furos'] if card.get('conta_chegando') else card['furos'][:12]` → `fur = card['furos'][:12]`. No HTML, restaurar o `slice:':12'` incondicional. | `app/relatorios/tests/test_furos_pdf_vocabulario.py:201` |
| R3 | `if (estado in ESTADOS or dono in DONOS) and not linha['dias']:` → recolocar `if not linha['dias']:` dentro de `if len(linha['dias']) != _n_antes:`. | `app/ponto/tests/test_tela_gestao_he_filtros.py:339` |
| R4 | `totais.colabs_sem_decisao` → `totais.colabs` no botão e na confirmação. | `app/ponto/tests/test_tela_gestao_he_filtros.py:361` |
| R5 | `pessoas_esperando.update(cid for cid, _, _ in contas)` → `pessoas_esperando.update(cid for cid, m, a in contas if itens_empresa[(m, a)]['pendentes'] is not None)`. | `app/chamados/tests/test_atalho_he_na_central.py:361` |
| R6 | Remover `classe='conta_chegando'` de `l.update(...)`, deixando a pessoa na classe apurada. | `app/relatorios/tests/test_relatorios_conta_pendente.py:77` |
| R7 | `and (l['chave'], fim.month, fim.year) in contas` → acrescentar `and l['fur']`. | `app/relatorios/tests/test_pendencias.py:73` |
| R8 | Remover `'n_conta_chegando': 0` do retorno vazio de `enriquecer`. | `app/ponto/tests/test_tela_gestao_he.py:118`, `app/ponto/tests/test_tela_gestao_he_filtros.py:324` |
| R9 | `w = _csv.writer(buffer, delimiter=';')` → `w = _csv.writer(resp, delimiter=';')`, retirando o `resp.write(buffer.getvalue())`. | `app/folha/tests/test_previa_csv_uma_marca.py:14` |
| R10 | Retirar novamente `<form method="post" action="{% url 'folha:gerar_txt' %}">`, seu fechamento e botão. | `app/folha/tests/test_volta_do_fechamento.py:125`, `app/folha/tests/test_fechamento_para_folha.py:134` |

**S1:** o defeito é retirar o `with transaction.atomic(savepoint=False):` que envolve a trava. A versão entregue passou pelo varredor permitido. `app/chamados/reconciliador.py:1849`.

## Testes existentes ajustados [nao verificado]

- Webview: cenário com intrajornada e turno aberto, elevando a contagem esperada de cinco para sete marcas e preservando as conferências do JSON. `app/api/tests/test_conta_pendente_webview.py:11`.
- Ranking: ampliação da prova da composição, do filtro e da classificação pendente. `app/relatorios/tests/test_relatorios_conta_pendente.py:77`.
- Central: cenário sem banco responde à pergunta financeira. Teto anterior acrescido das três consultas financeiras em lote por empresa sem obrigação. `app/chamados/tests/test_atalho_he_na_central.py:167,501`.
- Folha: alteração da conferência do botão fixo para a recusa do POST, conforme item 9. Dublês dos três arquivos do item 10 completados. `app/folha/tests/test_txt_conta_pendente.py:122`, `app/folha/tests/test_raiox_dias_deriva.py:68`, `app/folha/tests/test_fechamento_para_folha.py:140`, `app/folha/tests/test_volta_do_fechamento.py:187`.
- Os dois testes preexistentes do CSV permanecem intactos. `app/folha/tests/test_retrato_conta_pendente.py:149,192`.

## Consultas adicionais

Contagem prevista por leitura do código, para uma empresa. Medição pela suíte [nao verificado]. [nao verificado]

| Caminho | 1 pessoa | 300 pessoas | Onde |
|---|---:|---:|---|
| Central, sem obrigação | +3 | +3 | `app/ponto/services/gestao_he.py:533`, `app/ponto/services/conta_pendente.py:33` |
| Central, pedidos materializados | +4 | +4 | `app/ponto/services/conta_pendente.py:33,42` |
| Pendências do espelho | +0 a +1 | +0 a +1 | `app/relatorios/pendencias.py:106`, `app/relatorios/views_pend.py:107` |
| Demais alterações | +0 | +0 | `app/ponto/services/gestao_he.py:378,413`, `app/relatorios/views.py:1801`, `app/folha/views.py:884` |

O cenário de custo para uma e 300 pessoas foi incorporado ao RED R5. `app/chamados/tests/test_atalho_he_na_central.py:391`. Custo das obrigações excepcionais [nao verificado].

## Lugares da mesma classe fora da lista

- **Pílula principal da Central:** recebe `he_central`, mas imprime exclusivamente o contador antigo. Falta consumir o novo campo. `app/templates/chamados/painel_gestao.html:117-121`.
- **Gaveta da Resolver:** `enriquecer` fornece a marca, mas o transporte do calendário conserva semanas e dias e descarta a marca da pessoa. O caso de HE continua exibindo os minutos da fotografia. `app/chamados/services/resolver_he.py:33-35,68-80`, `app/templates/chamados/partials/_resolver_pessoa.html:22`. Manifestação em produção [nao verificado].

Ambos estão fora da lista autorizada. Constituem o achado desta entrega.

## Conferência final

- Teto respeitado: 82/190 linhas de produto e 286/290 de teste. [nao verificado]
- Sintaxe Python conferida por AST, igualdade de `index.html` conferida e varredor com `VIOLACAO=0`. `app/templates/folha/index.html:87`, `bin/atomicidade_da_porta.py:97`.
- HEAD permanece em `7606791506f74880c046d65660d30ab3e7650753`. Diff entregue sem commit.
- Suíte, execução dos RED, mutantes, igualdade dos TXT em execução e comportamento em produção [nao verificado]. [nao verificado]

A certificação permanece com o Code e o verificador.

## 28/12 14:16 · sessao 9d0b936cedb8 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: E | mesma classe: B1 sim, B2 nao | regressao da volta: 1 | ja no ar hoje: 1 | perguntas de lei: 0 | onde: app/core/views.py:1259

### 1. Mesma classe?

- **B1 — Sim.** x_2: “S promove T depois da conferência da senha atual e antes da gravação.” x_3: “A primeira requisição prossegue e grava a flag como falsa.” Nos dois casos, um pedido iniciado antes da promoção altera credenciais depois dela. (`x_2_leitura_anterior.md:5`, `x_3_releitura_de_agora.md:5`)
- **B2 — Não.** x_2: “O bridge autentica com a conta já promovida.” x_3: “recebe `User.DoesNotExist` sem tratamento.” São, respectivamente, passagem indevida de privilégio e falha durante exclusão. (`x_2_leitura_anterior.md:7`, `x_3_releitura_de_agora.md:8`)

### 2. Comparação com o ar

| Achado | Ar (`db3409176`) | Volta (`7de94606`) |
|---|---|---|
| B1 | **Não existe pela promoção.** A promoção conserva a senha anterior. (`app/core/views_usuarios.py:82-89`) | Grava a provisória e marca a troca obrigatória. A requisição anterior apaga essa marca. (`app/core/credenciais.py:119-125,262-272`, `app/core/views.py:300-309`) |
| B2 | **Igual quanto ao erro 500.** A janela fica depois de marcar o link como usado. (`app/core/views.py:1255-1260`) | A janela passa a existir antes de marcar o link como usado. (`app/core/views.py:1255-1266`) |

**B1, passo a passo**

- Ar: troca a senha, promoção altera o nível, troca termina limpando a marca. A promoção nunca gravou provisória. Existe uma falha equivalente quando uma redefinição de senha ocorre nesse intervalo. (`app/core/credenciais.py:67-81,222-230`, `app/core/views_usuarios.py:82-83`, `app/core/views.py:300-307`)
- Volta: a senha é gravada sob trava, a trava termina, ocorre a promoção com provisória, a requisição antiga limpa a marca. As três portas conservam essa janela. (`app/core/credenciais.py:293-318`, `app/core/views.py:300-309`, `app/api/views.py:2917-2925`, `app/api/views_core.py:1239-1247`)

**B2, passo a passo**

- Ar: se a exclusão antecede a marcação, nenhuma linha é encontrada e o link é recusado. Se ocorrer depois da marcação, desaparece também o token. A consulta seguinte pode lançar `TokenAcessoWeb.DoesNotExist` ou, na leitura do usuário, `User.DoesNotExist`. Ambas ficam sem tratamento. (`app/core/views.py:1255-1260`, `app/core/models.py:394-396`)
- Volta: encontra o token, o Admin exclui a conta e seus tokens, a tentativa de travar o usuário desaparecido lança a exceção. A sequência anterior à marcação regrediu. (`app/core/views.py:1255-1266`, `app/core/admin.py:176-182`, `app/core/credenciais.py:57-62`)

### 3. Impacto

| | Frequência e produtor | Janela necessária |
|---|---|---|
| B1 | Uma promoção em 180 dias. Uma conta da equipe ligada a colaborador, nenhuma superusuária ligada. O titular inicia a troca e um superusuário promove. (`x_4_producao_hoje.txt:11-15`, `app/core/views_usuarios.py:84-105`) | Entre o retorno do escritor e a limpeza da marca. Duração [nao verificado]. (`app/core/views.py:300-309`) |
| B2 | Zero exclusões de contas pelo Admin no levantamento. Nenhuma conta comum tem `delete_user`. O aplicativo abre o link enquanto um superusuário exclui a conta. (`x_4_producao_hoje.txt:5,16`, `app/core/admin.py:131-135,176-182`) | Entre encontrar o token e travar a conta. O link válido dura 120 segundos. Duração da janela [nao verificado]. (`app/core/views.py:1255-1266`, `app/core/models.py:391`) |

Colaboradores efetivamente atingidos, frequência das coincidências e minutos por competência [nao verificado]. Os caminhos examinados gravam credenciais e tokens. (`app/core/credenciais.py:308-315`, `app/core/views.py:1263-1266`)

### 4. Classificação pelo PRINCÍPIO

- **B1 — Bloqueia.** O item obrigatório protege também os dados da conta promovida. A requisição antiga altera sua marca de segurança. O defeito já era alcançável em x_2, portanto antecede a última volta. Aplica-se “a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”. (`app/docs/CORTES.md:2871`, `CLAUDE.md:167-168`, x_2 `app/core/views.py:299-305`)
- **B2 — Bloqueia.** Aplica-se “a regressao criada pela volta”. A exclusão antes da marcação recebia recusa em x_2 e agora pode produzir 500. (`CLAUDE.md:167`, x_2 `app/core/views.py:1253-1258`, x_3 `app/core/views.py:1255-1266`)

Os dois laudos indicam sequências pelas portas de produção, mas os novos REDs ainda são propostos. Reprodução executada [nao verificado]. A lei exige reprodução pela porta de produção ou dado real e determina **“Duvida bloqueia”**. Nenhum dos dois está liberado como saldo de ESTRUTURA. (`CLAUDE.md:169-174`)

### 5. Decisão — E, parar com a cópia guardada

- **S:** vedada pelos bloqueios. O limite de impacto respeita os portões vigentes. (`CLAUDE.md:166-174,250-253`)
- **R:** o diff bruto entre x_2 e x_3 soma 96 linhas de produto acrescentadas, seis acima das 90 autorizadas. Retirar a última proteção economizaria sete em `app/core/credenciais.py:57-67` e cinco em `app/colaboradores/services/estrutura.py:399-403`, deixando seis disponíveis, mas retiraria a proteção comprovada pelo teste de transação. (`app/core/tests/test_chave_contas.py:982-990`). Redução segura [nao verificado].
- **E:** o teto de voltas terminou. A lei manda encerrar ou reduzir dentro do teto, sujeitos ao PRINCÍPIO. A decisão está respondida pela lei escrita. (`CLAUDE.md:231-236,277-283`, `x_5_a_parada_e_a_resposta.txt:1`)

### 6. As duas opções

**(a) Recomendada:** autorizar mais uma volta, limitada aos dois defeitos.  
B1 pede cerca de 12–18 linhas novas, B2 cerca de 4. Estimativa [nao verificado].  
O risco é mexer novamente na troca de senha e na entrada pelo aplicativo. (`app/core/credenciais.py:293-318`, `app/core/views.py:1255-1266`)  
**(b)** Encerrar com a cópia guardada, sem gastar mais linhas.  
As 16 contas comuns continuam com os poderes atuais. (`x_5_a_parada_e_a_resposta.txt:1`)

_8005 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
