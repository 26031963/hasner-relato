# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 02:21** · publicado em **29/12/2026 02:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 02:21 · sessao 5351e900c1b4 · DATA-DIGITADA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | commit eaa77654f71910fc47f7c798637e2579dec42b1e | proximo: proteger a edição contra resposta atrasada | onde: app/templates/colaboradores/partials/_fase_12x36.html:49

**BLOQUEIO 1 — A projeção anterior pode apagar a última data digitada.**

- Reprodução pela porta real, na fixture existente, com resposta retida. Digitar 15/12/2026, apertar Enter, digitar 16/12/2026 enquanto a projeção está pendente, liberar a resposta e clicar em Salvar. `app/colaboradores/tests/test_smoke_data_digitada.py:71-77,103-104`
- A segunda digitação não dispara consulta. A resposta da primeira substitui o campo inteiro e restaura 15/12. A guarda de Salvar encontra a data antiga já projetada e autoriza o POST. `app/templates/core/_data_digitada.html:1-7`, `app/templates/colaboradores/partials/_fase_12x36.html:49,63,86-95`
- A porta grava 15/12, embora a última data escrita tenha sido 16/12. `app/colaboradores/services/vinculo.py:98-102,328-330`
- Teste que falharia: acrescentar esse cenário ao `DataDigitadaTest`, exigindo 16/12 no campo, POST, vigência, âncora e histórico. `app/colaboradores/tests/test_smoke_data_digitada.py:88,112-119`. Reprodução executada [nao verificado].

**Conferência das seis perguntas**

1. **Origem:** teclado, Tab, Enter e clique direto estão cobertos nas duas cascas, inclusive POST e trilha. `app/colaboradores/tests/test_smoke_data_digitada.py:70-79,90-119`

2. **Data incompleta e apagada:** há guarda, mensagem e teste de ausência de POST. `app/templates/colaboradores/partials/_fase_12x36.html:88-91`, `app/colaboradores/tests/test_smoke_data_digitada.py:66-68`. Data inválida, ano curto e colagem no navegador [nao verificado].

3. **Projeção:** continua usando a data declarada como vigência e âncora, pela função existente de cálculo. `app/colaboradores/views_fase.py:86-110`, `app/escala/services/fase_na_tela.py:188-238`. O teste de calendário simula `change` e exige zero POST. A escolha nativa seguida de gravação [nao verificado]. `app/colaboradores/tests/test_smoke_data_digitada.py:62-65`

4. **Pedidos:** Histórico exige a sequência exata de três datas. Resolver tem guarda contra navegação concorrente e validação do formulário. `app/colaboradores/tests/test_smoke_data_digitada.py:110`, `app/templates/chamados/partials/_js_resolver.html:122-139,230-240`

5. **Atividades:** o teste exige exatamente a abertura, a sonda intermediária e uma busca com 15/12/2026, nas duas cascas. `app/colaboradores/tests/test_smoke_data_digitada.py:40-43,90-109`. A cópia contém ainda os outros 12 modos e suas conferências. Comparação integral com a versão anterior do teste [nao verificado].

6. **Parte 2:** Dia a dia continua com `onchange` imediato, que substitui a seção ou a gaveta. A pendência indicada no relato procede. `app/templates/core/partials/_painel_campo_dia.html:8-9`, `app/templates/core/partials/_supervisores_script.html:735-756`

**FILA — 6 itens, sem bloquear**

- F1 — Construtor da parte 2. Corrigir Dia a dia e cobrir teclado real. `app/core/tests/test_smoke_supervisao_campo.py:1058`
- F2 — Construtor. Cobrir calendário nativo seguido de Salvar nas duas cascas. `app/colaboradores/tests/test_smoke_data_digitada.py:62-65`
- F3 — Construtor. Cobrir 31/02, ano de dois dígitos e colagem. `app/templates/core/_data_digitada.html:1-7`
- F4 — Construtor. Conferir possível dupla busca em Atividades ao digitar e clicar diretamente em Buscar. Há submissão pelo blur e pelo botão. `app/templates/core/config/_contas_setores_atividades.html:10-12`. Duplicação efetiva [nao verificado].
- F5 — Construtor. Após falha da projeção, repetir Enter com a mesma data pode ser suprimido por `ultimaData`, que a rotina de falha não limpa. `app/templates/core/_data_digitada.html:7`, `app/templates/colaboradores/partials/_fase_12x36.html:73-77`
- F6 — Responsável pela obra. Pedir o print da tela relatada com início e fim, cuja identidade permanece [nao verificado].

Resultado da pista aceito conforme dado fornecido. Execução independente, suíte inteira e produção [nao verificado]. [nao verificado]

## 29/12 02:20 · sessao f658afa85381 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 115 de 120, teste 160 de 160 | proximo: juntar os cinco lotes e executar RED-CERTO | onde: app/colaboradores/services/estrutura.py:433

Construção entregue na base `336f89d0ffe2fd2a719fc20d5aa4a9d8290ad6cd`, dentro dos arquivos autorizados. Análise sintática por AST e `git diff --check` concluídas. Execução dos testes e mutantes [nao verificado].

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Espécie derivada do setor persistido e gravada na ligação. `app/colaboradores/services/estrutura.py:409,446` |
| D-2 | Elegibilidade delegada ao `is_admin_user` do lote 3. `app/colaboradores/services/estrutura.py:327` |
| D-3 | Ligações vivas abrangem ambas as espécies. `app/colaboradores/services/estrutura.py:336` |
| D-4 | Disponibilidade por espécie, incluindo ocupação bloqueada. `app/colaboradores/services/estrutura.py:428` |
| D-5 | Atribuição Campo mediante autorização de superusuário ativo. `app/colaboradores/services/estrutura.py:413` |
| D-6 | Pessoa externa exclusivamente interna. `app/colaboradores/services/estrutura.py:457` |
| D-7 | Ocupação por espécie, idempotência e releitura após `IntegrityError`. `app/colaboradores/services/estrutura.py:433,480` |
| D-8 | Unicidade consumida do modelo e revisão existente da T1. `app/colaboradores/models.py:689-693`, `app/colaboradores/services/contas_setores.py:178` |
| D-9 | Motivos **Sem acesso de campo** e **Acesso bloqueado**. `app/colaboradores/services/estrutura.py:349` |
| D-10 | Desfazer passa pela mesma validação de destinatários. `app/colaboradores/services/estrutura.py:179,230` |
| D-11 | Postos impedem liberar ou trocar Campo, inclusive por substituição. `app/colaboradores/services/estrutura.py:495-518` |
| D-12 | `_alvo_t1` trava as ligações vivas do titular antes dos usuários. `app/colaboradores/services/contas_setores.py:269-292` |
| D-13 | Criação Campo ativa, sem staff e sem provisória. `app/colaboradores/services/contas_setores.py:315`, `app/core/credenciais.py:350` |
| D-14 | Atos admissíveis e confirmações de Campo na projeção existente. `app/colaboradores/services/contas_setores.py:197-263` |
| D-15 | Recusa de senha nas cinco portas solicitadas. `app/core/credenciais.py:334,413,536` |
| D-16 | Recusa de promoção e rebaixamento. `app/core/credenciais.py:484-490` |
| D-17 | Bloqueio explícito, revogação e trilha estrita. `app/core/credenciais.py:443-469` |
| D-18 | Reativação Campo sem provisória, conservada a recusa de titular desligado. `app/core/credenciais.py:313,473-480` |
| D-19 | Encerramento do período correspondente e confirmação específica. `app/colaboradores/services/estrutura.py:503-522`, `app/colaboradores/services/contas_setores.py:250` |
| D-20 | Cobertura recusada nas duas pontas de Campo. `app/colaboradores/services/contas_setores.py:567-571` |
| D-21 | Níveis positivos proibidos retirados dos atos admissíveis e recusados pelo escritor. `app/colaboradores/services/contas_setores.py:459-493` |
| D-22 | Desfazer conserva releitura do ator, revisão e fotografia auditada, com a nova guarda de níveis. `app/colaboradores/services/contas_setores.py:535-555` |
| D-23 | Desligamento relê todas as ligações sob as travas existentes. `app/colaboradores/services/desligamento.py:187-198` |
| D-24 | Bloqueio de ambas as contas, por PK, e concatenação dos avisos. `app/colaboradores/services/desligamento.py:245` |
| D-25 | Descrições específicas de Campo na trilha de ligação. `app/colaboradores/services/estrutura.py:546-558` |
| D-26 | Escritores conservados nas portas existentes. Direito `gestao_campo` depende do lote 3. `app/core/portas.py:471-474`, `app/colaboradores/mixins.py:334` |

## RED-CERTO

Mutantes literais para a sessão plantar. Todos os resultados de execução permanecem **[nao verificado]**.

| RED | Mutante | Resultado esperado e localização do teste | [nao verificado]
|---|---|---|
| R2-01 | Retirar `especie=especie` da disponibilidade ou da conferência por colaborador. | Recusa indevida de coexistência ou disponibilidade incorreta. `app/colaboradores/tests/test_ligacao_conta.py:109` |
| R2-02 | Retirar `ligacao_conta_uma_conta_por_vez` do banco. | Dois cliques Campo concorrentes deixam de garantir uma ligação. O mesmo par e as espécies independentes têm provas próprias. `app/colaboradores/tests/test_ligacao_conta.py:503-516` |
| R2-03 | Retirar `not campo` das condições de senha e marcação em `marcar_conta_criada`. | CAMPO01 ganha senha ou marca indevida. `app/colaboradores/tests/test_contas_setores_escritor.py:299` |
| R2-04 | Suprimir as guardas de Campo em `ligar_externo`, `_setor`, `_recusar_senha_campo`, `alterar_super_de_sistema`, `alterar_ativo_de_sistema` e `iniciar_cobertura`. | Ato proibido admitido ou motivo incorreto. `app/colaboradores/tests/test_contas_setores_escritor.py:299-319,444`, `app/colaboradores/tests/test_contas_setores_quadro.py:253` |
| R2-05 | Bloquear também a outra conta viva da pessoa dentro do ato de bloqueio. | A fotografia da outra conta diverge. `app/colaboradores/tests/test_contas_setores_escritor.py:322` |
| R2-06 | Retirar `ligacao.especie == 'campo'` de `motivo_para_desligar_conta` ou sua chamada em `desligar_conta`. | Interna indevidamente retida ou Campo com postos liberada. `app/colaboradores/tests/test_ligacao_conta.py:138`, `app/colaboradores/tests/test_contas_setores_escritor.py:226,345` |
| R2-07 | Introduzir `PostoSupervisor.objects.filter(supervisor_id=colaborador_id).update(ativo=False)` durante o bloqueio. | Divergência dos donos dos postos. `app/colaboradores/tests/test_contas_setores_escritor.py:341` |
| R2-08 | Trocar `'campo'` por `'interna'` na seleção dos destinatários, omitir `is_active` ou a validação no Desfazer. | Destino inválido admitido ou lote restaurado indevidamente. `app/colaboradores/tests/test_porta_posto_supervisor.py:81-128` |
| R2-09 | Retirar `travar_ligacoes` da supervisão ou voltar à trava singular em `_alvo_t1`. | Corrida sem espera ou ligação adquirida depois do usuário. `app/colaboradores/tests/test_ligacao_conta.py:548-608`, `app/colaboradores/tests/test_contas_setores_escritor.py:350` |
| R2-10 | Trocar `list(ligacoes.order_by('usuario_id'))` por `list(ligacoes.order_by('usuario_id'))[:1]`. | Segundo bloqueio e segundo aviso ausentes. `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:40-61` |
| R2-11 | Trocar `estrito=True` por `estrito=False` na trilha de `_gravar_ativo_de_sistema`. | Falha da segunda trilha deixa de reverter o ato. `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:63` |
| R2-12 | Retirar as guardas `_nivel_proibido` de `_gravar_nivel` e `desfazer_quadro`. | Nível proibido recriado. `app/colaboradores/tests/test_contas_setores_quadro.py:200-230` |
| R2-13 | Retirar `_reler_ator_do_quadro(ator)` de `desfazer_quadro`. | Ator rebaixado ou bloqueado consegue desfazer. Selo já existente na BASE. `app/colaboradores/tests/test_contas_setores_quadro.py:403` |
| R2-14 | Redefinir a senha interna ao agir sobre Campo ou limpar `user_permissions` durante a ligação. | Divergência de hash, grupos, permissões ou direitos. `app/colaboradores/tests/test_contas_setores_escritor.py:322,670` |

## Testes antigos ajustados ou retirados [nao verificado]

- Fixtures de supervisão, gavetas e respectivos consumidores passam a contar com Campo. Os auxiliares internos de `Cadastro` continuam disponíveis. `app/colaboradores/tests/test_ligacao_conta.py:42`, `app/colaboradores/tests/test_gaveta_do_posto.py:31`, `app/core/tests/test_painel_campo_postos.py:223`
- A antiga troca de titular interno com postos passa a ser admitida. `app/colaboradores/tests/test_contas_setores_escritor.py:226`
- Foram retirados `ContaPelaTelaTest` e os testes concorrentes dependentes da antiga escolha de conta e do Excluir. As corridas de atribuição, encerramento, troca e Desfazer foram reaproveitadas pelos escritores sobreviventes. `app/colaboradores/tests/test_ligacao_conta.py:503-635`
- As expectativas do catálogo acompanham a fábrica da migration 0063. `app/colaboradores/tests/test_contas_setores_quadro.py:200-266`
- O smoke da gaveta recebe as fixtures por herança. `app/core/tests/test_smoke_gaveta_do_posto.py:16`

## Censo dos escritores e leitores

| Autoridade | Consumidores |
|---|---|
| Ligações e períodos — `app/colaboradores/services/estrutura.py:433-558` | Contas e setores, Gestão de campo e desligamento. `app/core/views_contas_setores.py:459`, `app/core/views_supervisao_campo.py:69`, `app/colaboradores/services/desligamento.py:187` |
| Elegibilidade e donos — `app/colaboradores/services/estrutura.py:150,349` | Atribuição de postos, Desfazer e destinos. `app/colaboradores/services/estrutura.py:190-249` |
| Contas e revisão — `app/colaboradores/services/contas_setores.py:178,197,371` | Porta T1 e gavetas. `app/core/views_contas_setores.py:484` |
| Quadro e cobertura — `app/colaboradores/services/contas_setores.py:459-583` | Projeção do módulo e configuração das contas. `app/core/views_contas_setores.py:308,371` |
| Credenciais — `app/core/credenciais.py:329-503` | Coordenador T1 e desligamento. `app/colaboradores/services/contas_setores.py:398`, `app/colaboradores/services/desligamento.py:245` |

## Dependências e pontos pendentes

- A exclusão de Campo por `is_admin_user`, o juiz móvel, a disponibilidade na gaveta Campo e os novos leitores de supervisão dependem dos demais lotes. `app/api/login_helpers.py:88`, `app/colaboradores/mixins.py:334`, `app/core/views_contas_setores.py:459`, `app/core/views_supervisao_campo.py:69`
- Conferir a fixture compartilhada `Campo` na junção com o lote 5, evitando criar uma segunda ligação Campo para Ana. `app/core/tests/test_painel_campo.py:46`, `app/colaboradores/tests/test_gaveta_do_posto.py:36`
- R2-09 ainda pede a repetição das duas corridas diretas com ambas as espécies vivas. A prova de ordem da T1 usa as duas ligações. `app/colaboradores/tests/test_contas_setores_escritor.py:350`
- A mutação específica de alterar a credencial interna durante a atribuição de Campo ainda pede prova isolada. [nao verificado]
- Na efetivação com duas contas, limitei a observação histórica aos 400 caracteres do campo. Os avisos completos permanecem no retorno e o motivo completo na auditoria. `app/colaboradores/models.py:579`, `app/colaboradores/services/desligamento.py:245,279-287`
- Nenhum arquivo adicional fora da lista foi alterado. Suíte, mutantes, navegador, sonda e integração [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/colaboradores/services/estrutura.py:349-558 e app/colaboradores/services/contas_setores.py:178-583 e app/core/credenciais.py:329-503 e app/colaboradores/services/desligamento.py:187-287, testemunha=LigacaoConta e ContaEquipe e donos_dos_postos e LogAuditoria, RED=R2-01 a R2-14, quem-mais-le=Contas e setores, Gestão de campo, gaveta do posto, tem_acao e desligamento, juizes novos=0, padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 02:19 · sessao b49b73dae42f · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 73 de 75, teste 130 de 130 | proximo: integrar os escritores do lote 2 e conduzir RED-CERTO | onde: app/core/credenciais.py:329

## Construção

Alterações realizadas na cópia autorizada, dentro dos dois tetos individuais. A análise sintática dos 13 arquivos alterados e `git diff --check` passaram. A execução dos testes está [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Identidade persistida pelo setor CAMPO e espécie da ligação. `app/colaboradores/mixins.py:340,363` |
| D-2 e D-3 | Direito pela ligação viva e conta ativa, preservando superusuário, OR e recorte de escalas. `app/colaboradores/mixins.py:348` |
| D-4 | `conta_de_campo` em modo objeto e filtro, com tratamento do schema público. `app/colaboradores/mixins.py:340` |
| D-5 | Exclusão de Campo da classificação administrativa. `app/api/login_helpers.py:95` |
| D-6 | Recusa no autenticador compartilhado, com o catálogo solicitado. `app/api/login_helpers.py:36,156` |
| D-7 | Recusa de JWT Campo com motivo `token_invalido`. `app/api/credencial.py:114,195` |
| D-8 | Ambos os kernels consomem a recusa de `confere`. `app/api/views.py:121`, `app/api/views_core.py:170` |
| D-9 e D-10 | Guardas WebView sob a trava existente. `app/api/views.py:3043`, `app/core/views.py:1269` |
| D-11 | Formulário administrativo e acesso autenticado protegidos. `app/core/admin.py:140,278` |
| D-12 | Edição, senha e exclusão administrativa recusadas, com motivo na exceção. `app/core/admin.py:147,163,175` |
| D-13 | Provas preparadas para a recusa do escritor entregue pelo lote 2. `app/core/tests/test_chave_contas.py:957` |
| D-14 | Coluna legada retirada da oferta e POST recusado. `app/core/views_quadro.py:20,24` |
| D-15 | Consumidores atuais preservados. `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:10`, `app/chamados/views.py:758` |
| D-16 | Matriz e fixtures móveis atualizadas. `app/core/tests/test_chave_contas.py:992`, `app/core/tests/test_gestao_campo.py:43`, `app/api/tests/test_painel_do_app.py:62`, `app/core/tests/test_app_35.py:64` |
| D-17 | Provas pelas portas de Contas e setores e Soltar. `app/core/tests/test_chave_contas.py:501,528,819,970` |

## RED-CERTO

Os defeitos abaixo são os mutantes literais destinados à execução pela sessão. O motivo de cada RED e a morte dos mutantes estão **[nao verificado]**.

| RED | Mutante | Prova |
|---|---|---|
| R3-1 | `especie='campo'` → `especie='interna'` | Duas espécies, bloqueios independentes e pessoa somente DP. `app/core/tests/test_gestao_campo.py:86,94` |
| R3-2 | Retirar `usuario__is_active=True` | Página e ícone acompanham bloqueio e reativação. `app/core/tests/test_gestao_campo.py:94`, `app/api/tests/test_painel_do_app.py:90` |
| R3-3 | Retirar `alvo.discard('colaboradores.rbac_gestao_campo')` | Direitos legados e ligação encerrada. `app/core/tests/test_gestao_campo.py:86,94` |
| R3-4 | Trocar o `or` final por `and`, ou retirar `bool(permitidas)` | Matriz dos 33 direitos e ação combinada. `app/core/tests/test_chave_contas.py:992` |
| R3-5 | `return None, None, ERROS_LOGIN['conta_de_campo']` → `return user, None, None` | Site e dois kernels, com senha artificial válida. `app/api/tests/test_login_campos.py:37` |
| R3-6 | Retirar `~conta_de_campo(filtro=True)` ou `not conta_de_campo(user)` | Julgamento por objeto e filtro, inclusive conta bloqueada. `app/api/tests/test_login_campos.py:48` |
| R3-7 | `if conta_de_campo(user):` → `if False:` em `confere` | Access e refresh, carimbados e legados. `app/api/tests/test_r15_token_por_credencial.py:165` |
| R3-8 | `if conta_de_campo(usuario):` → `if False:` na emissão WebView | HTTP 403 e ausência de credencial criada. `app/core/tests/test_chave_contas.py:275` |
| R3-9 | Mesma mutação no consumo WebView | Redirecionamento, ausência de sessão, cookie e consumo. `app/core/tests/test_chave_contas.py:292` |
| R3-10 | Retirar a recusa do `LoginAdmin.confirm_login_allowed` | POST real do login administrativo. `app/core/tests/test_chave_contas.py:557` |
| R3-11 | Retirar `_permite_alterar_conta` de cada guarda administrativa, separadamente | Edição, senha, exclusões individual e coletiva. `app/core/tests/test_chave_contas.py:591,599,619,625` |
| R3-12 | Retirar a recusa de Campo dos escritores de senha do lote 2 | Exigir, redefinir, registrar redefinição e trocar pelas três portas. `app/core/tests/test_chave_contas.py:939` |
| R3-13 | Retirar `if codename == 'rbac_gestao_campo':` e seu retorno | Concessão e retirada recusadas, retrato preservado. `app/core/tests/test_chave_contas.py:121,127` |
| R3-14 | Subordinar o retorno de superusuário à existência da ligação Campo | Superusuário ativo abre Gestão e inativo perde a resposta. `app/core/tests/test_gestao_campo.py:134`, `app/core/tests/test_chave_contas.py:887` |

As 14 equivalências e a prova de recorte por posto continuam nos testes existentes. `app/colaboradores/tests/test_contas_setores_catalogo.py:119,167`, `app/escala/tests/test_escopo_do_supervisor.py:273`.

## Testes antigos ajustados [nao verificado]

- RED24–28, RED56 e RED71 adaptados às portas sobreviventes e às ligações por espécie. `app/core/tests/test_chave_contas.py:501,528,819,970`.
- RED70 conserva a troca válida nas três portas e ganha as recusas Campo. `app/core/tests/test_chave_contas.py:939`.
- As provas móveis conservam Android 35, iOS, navegador, cookie e ausência de sessão. `app/core/tests/test_app_35.py:72`, `app/core/tests/test_gestao_campo.py:86,127`.
- As provas antigas de credencial legada e carimbada continuam disponíveis. `app/api/tests/test_credencial_por_estado.py:46,77`.

## Censo dos leitores e escritores

| Superfície | Autoridade e consumidores |
|---|---|
| Direito efetivo | `app/colaboradores/mixins.py:348`, `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:10`, `app/chamados/views.py:758` |
| Identidade e equipe | `app/colaboradores/models.py:754`, `app/api/login_helpers.py:95`, `app/colaboradores/services/estrutura.py:327`, `app/core/atos_de_gestao.py:675` |
| Login e tokens | `app/api/login_helpers.py:137`, `app/core/views.py:60`, `app/api/views.py:121,227`, `app/api/views_core.py:170,206` |
| Ligação e titular | `app/colaboradores/services/estrutura.py:434,457,500`, `app/colaboradores/services/contas_setores.py:303,358,385` |
| Credenciais e desligamento | `app/core/credenciais.py:359,367,383,412,445,466,500`, `app/colaboradores/services/desligamento.py:245` |
| Administração | `app/core/admin.py:183,200,211,240,248`, `app/core/views_quadro.py:13` |
| Registro dos escritores | `app/core/portas.py:471,472` |

## Contagem de entradas

Medida pelo `git diff --numstat`.

| Produto | Linhas | Teste | Linhas | [nao verificado]
|---|---:|---|---:|
| `colaboradores/mixins.py` | 20 | `test_chave_contas.py` | 66 |
| `api/login_helpers.py` | 12 | `test_gestao_campo.py` | 24 |
| `api/credencial.py` | 6 | `test_login_campos.py` | 18 |
| `api/views.py` | 3 | `test_r15_token_por_credencial.py` | 12 |
| `core/views.py` | 3 | `test_painel_do_app.py` | 7 |
| `core/admin.py` | 25 | `test_app_35.py` | 3 |
| `core/views_quadro.py` | 4 | | |
| **Total** | **73/75** | **Total** | **130/130** |

## Pendências e registros para a sessão

- Integrar a recusa dos escritores do lote 2. A base ainda contém as versões anteriores de `_conta_sem_login_pessoal` e `trocar_senha_do_dono`. `app/core/credenciais.py:329,500`.
- Integrar Soltar do lote 5. A implementação de `_excluir` ainda encerra a ligação na cópia. `app/core/views_supervisao_campo.py:225`.
- Conferir a apresentação do motivo administrativo no HTTP 403. O texto foi definido na exceção. `app/core/admin.py:150`. Renderização [nao verificado].
- RED-CERTO, suíte, bateria, navegador real, verificador e APROVA-DIFF [nao verificado]. [nao verificado]

**RELATO e BACKLOG:** os dois registros abaixo estão preparados para a sessão. Os arquivos ficaram fora da lista fechada de escrita deste lote.

- **ENTRADA-DE-OBRA:** CAMPO-CONTA-PROPRIA-2912-0030, ESCOPO-POR-BASE. Impacto declarado pelo aval de zero colaboradores, zero minutos de cálculo e competência nenhuma. Alteração de acesso e tela. Teto conjunto de 450 linhas de produto e 550 de teste. `x_1_corte.txt:3,14`. [nao verificado]
- **BACKLOG:** futura entrada de código CAMPO01 no aplicativo, considerando o teclado exclusivamente numérico da versão atual, conforme `x_1_corte.txt:7`. As três telas móveis conservam entrega separada, leitura exclusiva e recorte por posto. `x_1_corte.txt:10,15`.

## Sonda e AVISO AO RONALD

A sonda fornecida registra um login pessoal ativo com direito direto, zero concessões de grupo, dez superusuários ativos e 216 postos ativos, dos quais cinco possuem dono. Identidade entre os conjuntos e resultado após o pouso [nao verificado]. `x_6_producao.txt:3-8`. [nao verificado]

Depois do pouso: [nao verificado]

1. Criar CAMPO01 no setor Campo, em Contas e setores.
2. Atribuí-la à sua pessoa e informar a praça.
3. Entrar no aplicativo com o login pessoal e abrir Gestão.
4. Bloquear e reativar CAMPO01 para conferir a retirada e a restituição do acesso.

Se o acesso decorrer de superusuário:

> Este teste não prova o acesso pela conta de campo, porque o login é superusuário. [nao verificado]

Referências: `x_1_corte.txt:6-8`, `app/colaboradores/mixins.py:348`.

**LEI-AKITA:** origem=ligação viva e estado da conta, testemunha=`app/colaboradores/mixins.py:348`, RED=R3-1 a R3-14, juízes novos=0, padrão=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 02:09 · sessao de360c3596ce · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: construtor corrigir os seletores | onde: app/core/tests/test_selo_js_por_posicao.py:21
DIVERGENCIA: nenhuma. O aval consta em app/docs/CORTES.md:3424 e app/docs/LEIS.md:846.
OBSERVACAO 1: a exceção cobre somente o aviso “Sem retrato”. Os demais campos dessas pessoas continuam na comparação, preservadas as três exceções anteriores. app/docs/CORTES.md:3351-3354.
OBSERVACAO 2: a troca do menu sem nova pergunta está autorizada após a comparação em produção, em pouso próprio e com todos os portões cumpridos. app/docs/CORTES.md:3353-3360.
OBSERVACAO 3: corrigir seletores por atributo e separar a Folha do comboio vermelho são decisões técnicas autorizadas. app/core/tests/test_selo_js_por_posicao.py:21; .claude/skills/raias-e-pouso/SKILL.md:45.
NAO VERIFICADO: as duas ocorrências posicionais nas linhas indicadas estão ausentes desta cópia. app/templates/folha/gestao.html:68 e :76.
NAO VERIFICADO: execução das provas, resultado da suíte e comparação em produção. [nao verificado] [nao verificado]

## 29/12 02:07 · sessao 5a1732a7774b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: marcar as paradas respondidas e montar a lista | onde: CLAUDE.md:191 [nao verificado]

**DIVERGENCIA:** nenhuma encontrada contra a lei viva. CLAUDE.md:162-179,261-272.

**OBSERVACAO**
1. O plano respeita o corte: lista ao DP, nenhuma obra nova, instalação pelo responsável e pouso próprio do instrumento. CLAUDE.md:261-272, app/docs/CORTES.md:3410-3417.
2. A comparação precisa preservar duas provas antes da instalação e duas depois, repetição se variarem mais de 15%, conferência da memória da pista3 e aviso final. app/docs/CORTES.md:3412-3418.
3. O rito inclui volta do meio, inteira, bateria e APROVA-DIFF. A prova anterior do RED permanece por conferir. CLAUDE.md:22,150-154, app/docs/LEIS.md:149.
4. Pasta cheia exige resultado vermelho e identificação da causa. O retorno do processo já é preservado, mas o selo apresentado simula falha genérica. app/docs/CORTES.md:3413, bin/pista_roda.sh:98-116.

**NAO VERIFICADO**
- Os três avais de 29/12, as duas paradas atualizadas e a fila ampliada da F5 só constam dos anexos. [nao verificado]
- A mudança x_8 ainda não aparece na cópia disponível. bin/pista_roda.sh:83-90, bin/tests/test_pista_admissao.sh:1110.
- Datas, competências, estado atual e desconto efetivo dos dez casos. [nao verificado]

**3. Destino dos defeitos**
- **17:** a cura dos cliques duplicados e a trilha já pertencem à F5. A conferência da fila viva no Cobrar individual fica como defeito adicional. app/docs/CORTES.md:2973-2976, app/chamados/views_cobrar.py:70-105.
- **1–3, 9–13, 21, 23–25, 32 e 33:** fila da F5, sem vez, conforme x_1 e x_6. [nao verificado na árvore viva]
- **26–31:** ficam registrados na fila, sem alteração dos botões, conforme x_1.
- **18–20:** janela anteriormente aceita e registrada para depois. app/docs/CORTES.md:2491-2493.

**4. Caso de origem**
- **28 e 31:** permitem lançar saída antecipada mesmo com entrada e saída existentes. **27 e 30:** permitem lançar falta, sujeita às guardas existentes. app/ponto/services/veredito_celula.py:622-647.
- **26 e 29:** podem gravar veredito de trabalhou mesmo com o dia completo. app/ponto/services/veredito_celula.py:546-551,244-247.
- Todos passam pela mesma porta, que conserva a tranca, a permissão e as demais recusas. app/ponto/views.py:3580-3585,3633-3641, app/ponto/services/veredito_celula.py:522-545.
- A oferta na tela depende de dia passado e status elegível. app/colaboradores/services/calendario.py:96-104.

**5. Cancelamento:** a porta aceita ausência aprovada com permissão de editar ausências. Competência entregue não veta o cancelamento; a guardada preserva o fechamento gravado. app/ponto/views.py:2938-2957, app/ponto/services/ausencia.py:1279-1291, app/ponto/services/fechamento.py:2170-2178.

**6. Pasta de 256 MB:** nenhum teste encontrado exige explicitamente mais que isso. O consumo do Chromium é variável, incluindo memória compartilhada em `/tmp`. O pico de uma execução futura continua [nao verificado]. app/core/tests/test_smoke_chromium.py:169-180, app/core/tests/smoke_feriado_chromium.js:23-26.

## 29/12 02:03 · sessao cdaac8d62d8b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: completar o rito da prova e liberar a lista | onde: CLAUDE.md:175-176

**DIVERGENCIA**

1. O plano enumera bateria, verificador, opus e pouso. A lei exige “suite verde antes de todo pouso”, sem dispensa neste aval. Acrescentar “suíte inteira verde antes da leitura final”. CLAUDE.md:175-176; .claude/skills/cura-e-selos/SKILL.md:49-51.

**OBSERVACAO**

- Marcar as duas paradas como RESPONDIDA está liberado. Manter os seis botões e encaminhar os casos ao DP respeita o corte. CLAUDE.md:191; x_1_aval.txt:5-10.
- A consulta única para completar a lista cabe no pedido de identificar a competência de cada caso. Não autoriza escrita em produção. x_1_aval.txt:5,9.
- O limite de 256 MB cabe na volta existente. Preservar o RED, o teto de linhas, o limite de 6 GB e o pouso próprio. app/docs/CORTES.md:3409-3417.
- A comparação exige duas provas antes da instalação e duas depois, repetição se variarem mais de 15%, memória livre da pista 3 se aprovada e AVISO com o resultado. app/docs/CORTES.md:3411-3418.

**NAO VERIFICADO**

- Os cortes de 29/12, as duas paradas recentes e os acréscimos à fila da F5 constam dos anexos. Sua presença na árvore viva está [nao verificado].
- Dia, pessoa, competência, situação atual e desconto efetivo de cada um dos dez casos [nao verificado].

**3. Destino dos botões**

- **17:** a cura dos dois cliques já pertence à F5. A conferência de fila viva no individual é saldo novo: hoje só acontece na massa. app/docs/CORTES.md:2973; app/chamados/views_cobrar.py:70-105.
- **Novos na fila:** 1–3, 9–13, 21, 23–25, 32 e 33. x_6_leitura_0140.md:18-50; app/docs/CORTES.md:2972-2978.
- **18–20:** defeito anteriormente aceito e registrado para depois. Manter sem vez. app/docs/CORTES.md:2491-2493; app/docs/BACKLOG.md:3072.
- **26–31:** manter sem alteração, registrando a decisão B. x_1_aval.txt:5; x_9_paradas_e_backlog.md:2.

**4. Caso de origem**

- Sim, os seis passam pela mesma porta de gravação, sem conferir novamente a oferta do dia. A saída antecipada propriamente dita entra pelos **28 e 31**. app/ponto/views.py:3633-3641; app/ponto/services/veredito_celula.py:522-647.
- Os botões 27 e 30 gravam falta. Os 26 e 29 podem registrar o veredito humano mesmo com o dia completo. app/ponto/services/veredito_celula.py:244-247,546-551,621-629.
- Continuam valendo as guardas de competência trancada, permissão, motivo e sobreposição. A oferta efetiva do botão naquele dia está [nao verificado]. app/ponto/services/veredito_celula.py:529-543; app/colaboradores/services/calendario.py:96-104.

**5. Cancelamento pelo DP**

- Competência entregue, por si só, não impede cancelar a ausência. A competência guardada preserva o fechamento gravado. app/ponto/views.py:2938-2964; app/ponto/services/fechamento.py:2169-2180; app/docs/LEIS.md:160.
- Exige permissão `editar_ausencias`, estado admissível e ausência que não seja derivada de férias. Os tipos informados nos dez casos admitem essa porta. app/ponto/services/ausencia.py:1260-1299; app/ponto/views.py:2943-2953.

**6. Pasta de 256 MB**

- Não encontrei escrita explícita superior a 256 MB. Há arquivos temporários e perfis de navegador de tamanho variável. O pico acumulado só pelo código está [nao verificado]. app/config/settings/ci.py:25-29; app/core/tests/test_smoke_chromium.py:165-177.
- O selo simula o Docker e o retorno vermelho. Ele não mede ocupação real da pasta. bin/tests/test_pista_admissao.sh:83-106.

## 29/12 02:00 · sessao 3db4745cd860 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 117 de 120, teste 75 de 75 | proximo: sessão executar RED-CERTO e abrir lotes 2 e 3 | onde: app/colaboradores/migrations/0063_conta_campo.py:90

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Espécie obrigatória, com default interna. `app/colaboradores/models.py:680` |
| D-2 | Unicidade do titular por conta preservada. `app/colaboradores/models.py:689` |
| D-3 | Unicidade por colaborador e espécie. `app/colaboradores/models.py:691` |
| D-4 | CHECK de espécie válida e titular obrigatório para Campo. `app/colaboradores/models.py:693` |
| D-5 | Gatilho de correspondência da ligação, com mensagem contratada e SQLSTATE 23514. `app/colaboradores/migrations/0063_conta_campo.py:6` |
| D-6 | Conferência inversa, inclusive dos períodos encerrados. `app/colaboradores/migrations/0063_conta_campo.py:28` |
| D-7 | Trava compartilhada em `auth_user`, por PK crescente. `app/colaboradores/migrations/0063_conta_campo.py:14,41` |
| D-8 | Preenchimento inicial e recuperação da espécie na reida. `app/colaboradores/migrations/0063_conta_campo.py:96` |
| D-9 | Fábrica corrigida nas 15 células afetadas. `app/colaboradores/migrations/0063_conta_campo.py:74` |
| D-10 | Níveis atuais corrigidos nas mesmas células. `app/colaboradores/migrations/0063_conta_campo.py:79` |
| D-11 | Fotografia persistente e suspensão exclusiva de `concessao_fixa` sob trava. `app/colaboradores/migrations/0063_conta_campo.py:61-81` |
| D-12 | Incremento da revisão na ida e na volta. A recusa existente permanece em `app/colaboradores/services/contas_setores.py:524`. |
| D-13 | Migration atômica e restauração da unicidade anterior na volta. `app/colaboradores/migrations/0063_conta_campo.py:83-113` |
| D-14 | Prova dos pares posto/dono, incluindo posto solto. `app/colaboradores/tests/test_contas_setores_catalogo.py:427,435` |
| D-15 | Fotografia dos usuários, grupos, permissões, associações e direitos internos. `app/colaboradores/tests/test_contas_setores_catalogo.py:435` |
| D-16 | Cinco entradas da fábrica, classificação SUP e revisão inicial ajustadas. `app/colaboradores/tests/test_contas_setores_catalogo.py:39,92,174` |
| D-17 | Percursos antigos incorporados ao teste da 0063 e cleanup R13 atualizado. `app/colaboradores/tests/test_contas_setores_catalogo.py:411`, `app/colaboradores/tests/test_contas_setores_migration.py:25` |
| D-18 | Retirada de `busca` reservada à junção do lote 5. `app/colaboradores/tests/test_contas_setores_catalogo.py:299` |

## RED-CERTO

| RED | Defeito literal a plantar | Resultado esperado |
|---|---|---|
| R1 | `fields=['colaborador', 'especie']` → `fields=['colaborador']`; depois → `fields=['colaborador', 'especie', 'usuario']` | O primeiro mutante recusa duas espécies distintas. O segundo aceita duas iguais. `test_contas_setores_catalogo.py:72` |
| R2 | Retirar a `UniqueConstraint` e usar exclusivamente `exists()` antes do INSERT. | Falha da prova concorrente, com duas conexões e espera observável. `test_contas_setores_catalogo.py:402` |
| R3 | `NEW.especie <> especie_conta` → `FALSE`; separadamente, retirar a conferência inversa. | Aceitação indevida da espécie divergente ou da identidade CAMPO sobre histórico interno. `test_contas_setores_catalogo.py:79,86` |
| R4 | Inserir `PostoSupervisor.objects.filter(ativo=True).update(ativo=False)` na migration mutante. | Divergência dos pares posto/dono. `test_contas_setores_catalogo.py:435,479` |
| R5 | Restaurar `nivel_atual = nivel_fabrica`; retirar o incremento da revisão na ida; omitir `ENABLE TRIGGER concessao_fixa`. | Divergência dos níveis, revisão ou aceitação de alteração da fábrica, respectivamente. `test_contas_setores_catalogo.py:473-484` |
| R6 | Omitir a recriação da unicidade anterior na volta. | Reversão indevidamente aceita com duas ligações vivas. `test_contas_setores_catalogo.py:487-491` |
| R7 | Acrescentar `Group.permissions.through.objects.all().delete()` à migration mutante. | Divergência da fotografia dos direitos internos. `test_contas_setores_catalogo.py:435,479` |

Execução dos REDs e morte dos mutantes **[nao verificado]**.

## Contagem

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/colaboradores/models.py` | 4 | — |
| `app/colaboradores/migrations/0063_conta_campo.py` | 113 | — |
| `app/colaboradores/tests/test_contas_setores_catalogo.py` | — | 74 |
| `app/colaboradores/tests/test_contas_setores_migration.py` | — | 1 |
| **Total** | **117/120** | **75/75** |

Conferidas a sintaxe por AST, a contagem das inclusões e a ausência de apontamentos em `git diff --check`, nos quatro arquivos acima.

## Encaixe dos lotes seguintes

- **Lote 2:** escritores da ligação, disponibilidade por espécie, concessões e desligamento. `app/colaboradores/services/estrutura.py:429`, `app/colaboradores/services/contas_setores.py:303,446,514`, `app/colaboradores/services/desligamento.py:187`.
- **Lote 3:** direito `gestao_campo` e portas da conta Campo. `app/colaboradores/mixins.py:334`, `app/api/login_helpers.py:88`.
- **Lote 4:** quadro e comparação da fábrica, inclusive os selos ainda baseados no catálogo anterior. `app/core/views_contas_setores.py:304`, `app/core/tests/test_contas_setores_sombra.py:227,266,294,445`.
- **Lote 5:** quadro de supervisores, destinos e retirada da busca. `app/core/views_supervisao_campo.py:69,150`, `app/colaboradores/tests/test_contas_setores_catalogo.py:299`.

O antigo R7 foi ampliado e renomeado para `test_0063_ida_volta_ida`, conservando seus percursos anteriores. `app/colaboradores/tests/test_contas_setores_catalogo.py:411-491`

A invalidação do Desfazer é coberta pelo incremento da revisão. A recusa direta de uma fotografia auditada e a prova isolada do DELETE da identidade CAMPO ficam **[nao verificado]**.

Suíte, migration executada, concorrência real, mutantes e sonda de pouso **[nao verificado]**, a cargo da sessão. [nao verificado]

**Perguntas de lei:** 0.

## 29/12 01:53 · sessao df30ab81e701 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | aparecem 4 de 4 | proximo: registrar o item (5) | onde: app/escala/services/cadastro_realidade.py:1138

Pela TELA da sonda de 28/12/2026, as quatro pessoas constam na lista. Nas assinaturas A, as datas abaixo indicam primeira aparição/início da sequência vigente.

- **col923 — aparece (posição 71).** A5 batida órfã recorrente (26/09–19/12) e A7 escala deslocada (28/10–28/10) → wizard do template. A6 hora extra idêntica (26/09–24/10) → juiz, sem botão. A10 cobrança repetida (03/10–24/10) → fio. C2 jornada declarada divergente e C7 escala incompatível → wizard. C12 horário real distante do cadastrado → regularização da batida ou wizard, conforme o dono. `app/escala/services/cadastro_realidade.py:807`
- **col382 — aparece (posição 4).** A2 trabalho na folga (25/12–25/12) e A8 turno completo sem marco previsto (09/12–09/12) → Plano de Folgas. A3 turno partido à meia-noite (19/12–19/12) e A6 hora extra idêntica (01/11–01/11) → juiz, sem botão. A5 órfãs recorrentes e A7 escala deslocada (ambas 10/10–24/10) → wizard. A10 cobrança repetida (04/10–04/11) → fio. C12 divergência de horário → regularização ou wizard. C7 escala incompatível → wizard. `app/escala/services/cadastro_realidade.py:807`
- **col820 — aparece (posição 523).** Somente C6 vínculo desativado sem data de fim → tela de vínculos, para declarar o fim ou reativá-lo. Suas últimas assinaturas A desapareceram em 01/12. `app/escala/services/cadastro_realidade.py:355` e `:864`
- **col788 — aparece (posição 3).** A2 trabalho na folga e A8 turno sem marco previsto (ambas 26/09–24/10) → Plano de Folgas. A4 pausa divergente (28/11–28/11), A5 órfãs recorrentes (26/09–24/10) e A7 escala deslocada (27/10–27/10) → wizard. A10 cobrança repetida (03/10–24/10) → fio. C12 divergência de horário → wizard. C6 vínculo desativado sem fim → tela de vínculos. `app/escala/services/cadastro_realidade.py:807`

A col820 consta pela leitura direta da C6, independentemente da lavra das assinaturas A. Sua carga está sem medida. `app/escala/services/cadastro_realidade.py:1070` e `:1147`

O motivo exato da perda de medida da col820 e as datas de primeira aparição das assinaturas C estão [nao verificado].

## 29/12 01:50 · sessao 228fb9e0c9ed · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: concluir parte (1) e executar a conta na sombra | onde: CLAUDE.md:260-283 [nao verificado]

**DIVERGÊNCIA**

Nenhuma demonstrada. O congelamento, a saída administrativa e o encerramento da cobrança pelo teto cabem nas regras vigentes. `CLAUDE.md:179-184,231-235,260-283`.

**OBSERVAÇÃO**

1. Explicitar os 9 dias da sonda mais os 37 da parte (2), excluindo os 6 da 09/2026. A tabela deve trazer também a conta pela lei. `x_1_aval.txt:7`.
2. Incluir no plano a recomposição das cópias que incorporaram a cobrança na virada. `x_1_aval.txt:13`.
3. Registrar o filtro do item (6) para contas futuras, preservando a prova da parte (1). O filtro não comprova ausência de defeitos estruturais. `x_1_aval.txt:10`, `app/docs/LEIS.md:124`.
4. Preservar a prova específica do par repetido, as três exceções autorizadas e a medição da porta depois da regravação. `app/docs/CORTES.md:3470-3473,1428`.
5. Na conta pela lei, considerar eventual intervalo de 30 minutos autorizado por ajuste individual. A existência desse ajuste nos casos selecionados está [nao verificado]. `app/docs/LEIS.md:80`.
6. Cadastro x Realidade já encaminha cadastro ao vínculo/template e batida à regularização. Caso estrutural aparece sem porta de correção administrativa. Preservar esse dono na lista. `app/escala/services/cadastro_realidade.py:845-854,897-911`.
7. O executor exige o script em `logs/sombra/`. `bin/sombra.sh:612-628`.
8. Registrar o congelamento também na ordem das raias e atualizar as esperas dependentes. O hook reconhece CONGELADA. `app/docs/BACKLOG.md:9`, `bin/hook_stop_fila1.py:103,180-187`.

**3. Obrigações anteriores ainda vivas**

- x_3, item (5), conserva a ficha: “antes de rodar qualquer medida”. Reutilizar a existente. `app/docs/CORTES.md:3433`.
- x_4, item (5), conserva a tabela das obras dependentes. Pode integrar o AVISO com o material existente. `app/docs/CORTES.md:3374`.
- x_7, item (4), conserva os casos da MOTOR na lista. Nenhuma construção ou medida nova da DIA além das expressamente autorizadas em x_1. `app/docs/CORTES.md:1044`, `x_1_aval.txt:5-15`.

**4. Dependências adicionais**

- DIA-ULTIMO-DIA-SALDO, DIA-GUARDA-E-PISO-SALDO, TOLERANCIA-SEM-LEITOR, APOSENTA-ORACULO, CAL09-FILA, E1-A2-VAZIO-MEDIR e JUIZ-DO-PAR-GRUPO-1 ficam sem vez. `app/docs/BACKLOG.md:804,953,962,1871,1951-1952,2975`.
- ESMERIL-V2, O243, VAO-DA-JORNADA-JUIZ e a etapa 3 do HAIKU-OPERADOR continuam esperando o 20/20. `app/docs/BACKLOG.md:1692,1966,2047,2443,2958`.
- FOLGA-TRABALHADA-RESOLVE e ATA-X-TURNO-PAUSA já encerraram. LOTE-CONHECE-A-IRMA já pousou. RESOLVER tem sua espera expressamente liberada. `app/docs/BACKLOG.md:1169,1964,2978`, `x_1_aval.txt:12`.

**5. Conta na sombra**

Cabe. Usar rollback efetivo por caso, chamar a porta real de cálculo e conferir a recomposição antes/depois. Se usar HTTP, observar a exigência adicional de banco lateral. `CLAUDE.md:130-135,158-159`, `app/ponto/services/fechamento.py:654-684`, `app/ponto/portas/celula.py:848-863`.

**NAO VERIFICADO**

x_1 e x_2 ausentes do CORTES da cópia. Parada efetiva, provas de c29, composição completa da ficha, resultados da conta e presença histórica das quatro pessoas na lavra [nao verificado]. O código permite consultar retratos diários existentes. `app/ponto/services/cxr_na_lista.py:142-163`.

## 29/12 01:49 · sessao 17d436bbc50f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | casos provados em 90 dias 10 (ausência sobre entrada e saída) | próximo: conferir oferta sob trava | onde: app/ponto/services/veredito_celula.py:522-545

**1. Números da sonda** (referências às linhas da saída anexa)
- 228.832 vereditos, 640 autores. `sonda.py (saída):4`
- Mesmo dia e pessoa, mesmo autor: 15.291 em 10 min, 10.165 em 1h, 74.297 depois. `sonda.py (saída):5`
- Outro autor: 1.979 em 10 min, 4.434 em 1h, 27.880 depois. Total das seis categorias: 134.046. `sonda.py (saída):5`
- 100 faltas e 35 justificados. Destes, 10 sobre entrada e saída existentes: 3 faltas, 6 justificados com batida antiga e 1 recente. Todos aprovados, sem outro administrador. `sonda.py (saída):6-7`
- 125 inversões, 20 repetições na mesma batida pelo mesmo autor, sendo 17 até 1h e 3 depois. `sonda.py (saída):18`
- 1.016 ocorrências de dois administradores no mesmo registro em 10 min. Perguntas: resposta→validação 152, emissão→fantasma 86, emissão→resposta 20. `sonda.py (saída):19`
- Chamados: silêncio→estado 139, estado→levantar silêncio 35, estado→reconciliação 23, estado→silêncio 14. `sonda.py (saída):19`
- Ausências: devolução→edição 109, edição→devolução 88, devolução→cancelamento 75, criação→edição 16. Célula: veredito→veredito 32. Demais ocorrências: 227. `sonda.py (saída):19`
- Um ato pode gerar duas trilhas de veredito. Quantidade efetiva de cliques obsoletos [nao verificado]. `app/ponto/portas/celula.py:1957`, `app/ponto/services/veredito_celula.py:675`

**2. Os dez casos e a lei do dia**
- 6350, 6056 e 5252 (falta): descontam se houver jornada prevista. A batida não derruba automaticamente a falta. `app/ponto/precedencia.py:67,621-626`, `app/ponto/catalogo/ausencias.py:88`
- 5078 e 5117 (saída antecipada): tipo descontante, admite desconto parcial. `app/ponto/precedencia.py:70`, `app/ponto/catalogo/ausencias.py:91`
- 6058 (folga abonada), 5196, 5194 e 5195 (folga): a folga precede trabalho. Efeito financeiro cadastrado [nao verificado]. `app/ponto/precedencia.py:46,80-81`
- 6478 (troca de plantão): a carta sozinha não vence o dia; vale o previsto resultante da troca. `app/ponto/precedencia.py:451-455`
- O catálogo é vivo. Valor efetivamente descontado e efeitos vigentes em produção [nao verificado]. `app/ponto/catalogo/ausencias.py:240-301`

**3. Sequências A que a sonda não comprova**
- A1–2: pergunta encerrada antes do clique; os pares de trilha não demonstram sua vitalidade anterior. `app/chamados/services/fio.py:992-1050`
- A9–13: sugestão, vínculo ou proposta superada; falta o estado exibido e o estado vigente. `app/chamados/services/limbo_folgas.py:86-137`, `app/chamados/services/proposta_no_fio.py:96-179`
- A18–20: retirada da pendência pelo cron entre leitura e trava. `app/chamados/services/resolver_he.py:102-168`
- A23–25 e A33: identidade da retratação, feriado, horário exibido e sentido da troca não constam da sonda. [nao verificado]
- A21 tem 20 repetições; A26–31 têm os vereditos e os 10 conflitos observados. Intenção, tela antiga e origem exata do clique [nao verificado].

**4. Menor conserto comum**
- Uma conferência de `resolver_dia_oferecido_nas_datas`, dentro da trava, serve aos **seis botões A26–31**, avulsos e em lote. `app/colaboradores/services/calendario.py:293-337`, `app/ponto/views.py:3633-3641`
- Entrada em `app/ponto/services/veredito_celula.py:545`, antes da escolha do escritor. Estimativa de **4–6 linhas de produto**.

## 29/12 01:47 · sessao be6eb8f9c3da · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | l2 produto 120, teste 160 | perguntas de lei: 0 | onde: app/colaboradores/services/contas_setores.py:243

=== PEDIDO 2

PAPEL: construir

OBRA: ESCOPO-POR-BASE — CAMPO-CONTA-PROPRIA-2912-0030, lote 2 de 5, escritores e desligamento.

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: em dados de teste, 29/12/2026, comp nenhuma. A tem SUP04 e recebe CAMPO01. As duas ligações ficam vivas. A recebe postos. Bloquear CAMPO01 conserva SUP04 e os postos, com motivo **Acesso bloqueado**. Reativar CAMPO01 e bloquear SUP04 conserva o acesso de campo e os postos. B, tendo somente DP01, recebe a recusa **Sem acesso de campo** ao tentar receber postos. A prova do ícone, da página e das listas completa-se nos lotes 3 e 5. `x_1_corte.txt:4-8`, `app/colaboradores/services/estrutura.py:221-244`

APETITE: até **120 linhas de produto e 160 de teste**, exclusivamente as que entram. O contrato previa 79 e 122, respectivamente [nao verificado]. O teto definitivo da fatia é 450/550. Abrir sobre o lote 1, em paralelo com o lote 3. [nao verificado]

ARQUIVOS:

- `app/colaboradores/services/estrutura.py`
- `app/colaboradores/services/contas_setores.py`
- `app/colaboradores/services/desligamento.py`
- `app/core/credenciais.py`
- `app/colaboradores/tests/test_ligacao_conta.py`
- `app/colaboradores/tests/test_contas_setores_escritor.py`
- `app/colaboradores/tests/test_contas_setores_quadro.py`
- `app/colaboradores/tests/test_porta_posto_supervisor.py`
- `app/colaboradores/tests/test_desligamento_bloqueia_conta.py`

leitores:

- `app/colaboradores/models.py:670-700,751-764` — titularidade, períodos, identidade e setor persistido.
- `app/colaboradores/services/estrutura.py:150-164,327-405,429-432,477-498` — donos, contas internas, ligações vivas, elegibilidade, disponibilidade e impedimentos.
- `app/colaboradores/services/contas_setores.py:138-152,180-241` — fotografia e atos admissíveis da T1.
- `app/colaboradores/services/contas_setores.py:411-440,449-451` — concessões, destinos admissíveis e fotografia do quadro.
- `app/core/credenciais.py:281-336,445-465` — estado, preparação, titular desligado e recusa de credenciais.
- `app/colaboradores/services/desligamento.py:184-195,270-274` — contas alcançadas e avisos do desligamento.
- `app/core/views_contas_setores.py:457-510,570-572` — consumidores da disponibilidade e dos atos admissíveis, lote 4.
- `app/core/views_supervisao_campo.py:69-101,137-147` — consumidores dos motivos de elegibilidade, lote 5.
- `app/colaboradores/mixins.py:334-348` — autoridade dos direitos, lote 3.

escritores:

- `app/colaboradores/services/estrutura.py:434-475,500-552` — ligação, troca, encerramento e trilha dos períodos.
- `app/colaboradores/services/estrutura.py:168-244,267-321` — atribuição, retirada e Desfazer de postos.
- `app/colaboradores/services/contas_setores.py:154-177,243-399` — revisão, classificação, criação, praça, titularidade e credenciais.
- `app/colaboradores/services/contas_setores.py:453-515,524-553` — níveis, empréstimos, fábrica, Desfazer e cobertura.
- `app/core/credenciais.py:329-403,412-493,500-537` — senha, criação, bloqueio, reativação e acesso integral.
- `app/colaboradores/services/desligamento.py:139-203,222-289` — desligamento imediato ou agendado.
- `app/core/portas.py:471-474` — registro dos escritores únicos.

decisoes:

- D-1. Dependência do lote 1. Consumir `LigacaoConta.especie`, obrigatória, com valores `interna` e `campo`, e `ligacao_conta_uma_conta_por_vez` sobre `['colaborador', 'especie']`. Conservar `ligacao_conta_uma_pessoa_por_vez`. A espécie deriva exclusivamente de `ContaEquipe.setor_id`, considerando interna a conta legada sem classificação. `app/colaboradores/models.py:670-700,751-764`, `x_1_corte.txt:5`

- D-2. `contas_de_gestao()` retorna exclusivamente contas internas pela elegibilidade vigente. CAMPO fica excluída mesmo se uma fixture lhe atribuir staff ou grupo administrativo. Consumir do lote 3 `is_admin_user(user=None, *, filtro=False)`, nas duas formas. `app/colaboradores/services/estrutura.py:327-334`, `app/api/login_helpers.py:88-100`

- D-3. `ligacoes_vivas(linhas=None)` continua trazendo todos os períodos vivos, inclusive contas bloqueadas, das duas espécies. Todo consumidor por pessoa seleciona explicitamente a espécie pertinente. `app/colaboradores/services/estrutura.py:336-340`

- D-4. Disponibilidade. Entregar `pessoas_livres_para_conta(especie='interna')`. Pessoa ativa com interna pode receber Campo e vice-versa. Uma ligação bloqueada continua ocupando a vaga da própria espécie. O lote 4 passa `especie='campo'` na busca da gaveta Campo. `app/colaboradores/services/estrutura.py:425-432`, `app/core/views_contas_setores.py:457-458`

- D-5. Ligação. `ligar_conta(usuario_id, colaborador_id, *, ator, agora, aceitar_preparacao=False)` deriva e grava `especie`. CAMPO só é admitida pelo caminho autorizado da T1, com `aceitar_preparacao=True` e superusuário ativo. Preservar a recusa **O colaborador precisa estar ativo para receber uma conta.** e a recusa de conta inelegível **Esta conta não pode ser ligada a um supervisor.**. Campo pode receber titular enquanto bloqueada, permanecendo bloqueada. `app/colaboradores/services/estrutura.py:417-455`, `app/colaboradores/services/contas_setores.py:321-337`

- D-6. Pessoa de fora. `ligar_externo` grava exclusivamente `especie='interna'`. Recusar CAMPO, inclusive na chamada direta, com **Conta de campo não pode ser ligada a uma pessoa de fora.** `app/colaboradores/services/estrutura.py:457-475`

- D-7. Ocupação. `_conta_ja_e_dela` confere titular da conta e ocupação da pessoa na mesma espécie. Preservar os textos **{pessoa} já usa a conta {conta}.** e **A conta {conta} já está com {pessoa}.**, o retorno idempotente do mesmo par e a releitura do vencedor depois de `IntegrityError`. Erro de banco alheio à corrida sobe inteiro. `app/colaboradores/services/estrutura.py:441-490`

- D-8. Concorrência. Duas atribuições a contas da mesma espécie para a mesma pessoa, ou da mesma conta a titulares diferentes, deixam somente a primeira confirmada, com uma trilha. Duas espécies distintas podem coexistir mesmo com o mesmo instante. Pelo coordenador T1, a segunda requisição com revisão vencida recebe **A configuração mudou. Por favor, atualize a tela e tente novamente.** e pode repetir com a revisão atual. A garantia da unicidade permanece no banco. `app/colaboradores/models.py:688-692`, `app/colaboradores/services/contas_setores.py:161-177`, `app/colaboradores/services/estrutura.py:434-475`

- D-9. Quem ganha postos. Manter `motivos_para_receber_postos(pessoas, *, ligacoes=None, restaurando=False)`. Considerar exclusivamente ligação viva `campo` e reler o estado da conta. Sem ligação Campo, devolver **Sem acesso de campo**. Com ligação Campo bloqueada, devolver **Acesso bloqueado**. Campo ativa admite postos mesmo sem interna. Preservar, para quem tem acesso válido, a recusa vigente por situação do colaborador. `app/colaboradores/services/estrutura.py:349-376`

- D-10. Desfazer. `desfazer_supervisao(ato, *, ator)` continua passando pela mesma função de motivos dentro de `_executar_supervisao`. Bloqueio ou liberação de Campo entre a retirada e o Desfazer recusa o lote inteiro, com o motivo de D-9. Preservar a restituição a posto solto, a regra de restauração para quem ainda está na empresa e as recusas de alteração superveniente do posto. `app/colaboradores/services/estrutura.py:179-266`

- D-11. Postos impedem liberar ou trocar titular exclusivamente de Campo. `motivo_para_desligar_conta(ligacao)` devolve **Esta pessoa ainda tem postos; solte os postos antes de trocar ou liberar a conta de campo.** para Campo com postos, ativa ou bloqueada. A mesma recusa vale na projeção `atos_da_conta`, em `definir_pessoa` e diretamente em `desligar_conta`, inclusive pela variante `substituta`. A substituição entre espécies recebe **Não é possível trocar uma conta por outra espécie.** A interna pode ser liberada ou trocada apesar dos postos. `app/colaboradores/services/estrutura.py:492-518`, `app/colaboradores/services/contas_setores.py:198-210,321-365`

- D-12. Ordem das travas. Conservar a revisão da T1, colaborador, ligações vivas por PK e usuários em ordem por PK. Em `_alvo_t1`, quando o titular é colaborador, adquirir suas duas ligações vivas antes da trava de usuários, aproveitando `travar_ligacoes(pessoas_ids)`. Isso permite a reentrada de `desligar_conta` sem adquirir a outra ligação depois do usuário. Para titular externo, conservar a trava singular. Na supervisão, postos por PK primeiro, depois ligações vivas por PK, depois releitura dos motivos. Preservar a recusa **A conta mudou durante a gravação; confira a linha novamente.** para nova ligação de PK anterior à já travada. `app/colaboradores/services/contas_setores.py:161-177,243-263`, `app/colaboradores/services/estrutura.py:212-244,379-404,500-518`, `app/core/credenciais.py:85-96`

- D-13. Criação. `_setor(codigo)` conserva Campo fechado para classificar e cobrir. Abrir exclusivamente a chamada de `criar_conta(setor_codigo, pracas_ids, *, ator, revisao)`, aproveitando `_codigo`. CAMPO01 e seguintes nascem ativas, sem senha utilizável, sem marca provisória, sem staff, superusuário, grupos ou permissões. Conservar reserva de código, praças, revisão e ambas as trilhas estritas da criação. O retorno continua `(ContaEquipe, revisao, senha)`, com `senha=None` para Campo. `app/colaboradores/services/contas_setores.py:69-113,285-301`, `app/core/credenciais.py:338-356`

- D-14. Atos. `atos_da_conta(ator, usuario)` reconhece Campo pelo setor persistido, conservando as guardas da própria conta, contas protegidas e login pessoal. Oferecer Atribuir, Trocar, Liberar, Bloquear, Reativar e praças conforme estado. Campo nunca oferece Classificar, Redefinir, Exigir, Promover ou Rebaixar. Para os dois atos de senha, motivo **Conta de campo não admite senha.** Para os dois de acesso integral, **Conta de campo não admite acesso integral.** Conservar os textos vigentes das demais recusas. `app/colaboradores/services/contas_setores.py:180-241`

- D-15. Senha. Cobrar a mesma recusa **Conta de campo não admite senha.** dentro de `exigir_troca_de_sistema`, `registrar_redefinicao_admin`, `resetar_senha_de_sistema`, `senha_de_promocao` e `trocar_senha_do_dono`, antes de qualquer alteração. Em `trocar_senha_do_dono`, reler a identidade depois de travar o usuário. Usar `ContaProtegida` nas recusas de Campo. Conservar as guardas de schema público. `app/core/credenciais.py:74-81,329-410,500-537`

- D-16. Acesso integral. `alterar_super_de_sistema` recusa Campo com **Conta de campo não admite acesso integral.**, tanto para promoção como para rebaixamento. Preservar integralmente a disciplina e o comportamento das contas internas. `app/core/credenciais.py:466-485`

- D-17. Bloquear Campo. Autorizar exclusivamente superusuário ativo pelo escritor existente. Gravar estado explícito, manter a ligação viva e todos os postos, conservar revogação e trilha `User/toggle_ativo_adm`. Confirmação de Campo: **A conta de campo será bloqueada. Os postos permanecem com a pessoa.** A marca na conta é **Bloqueada**; na Gestão de campo, **Acesso bloqueado**. `app/core/credenciais.py:428-462`, `app/colaboradores/services/contas_setores.py:215-230`, `app/templates/core/config/_contas_setores_conta.html:10`

- D-18. Reativar Campo. Excluir Campo do impedimento `_em_preparacao`. Conservar a exigência de titular elegível quando houver pessoa desligada, com a recusa **Escolha uma nova pessoa antes de reativar a conta.** A substituição continua atômica e sujeita à recusa de postos e de pessoa externa. Reativar sem gerar senha, sem marca de troca e sem modificar postos. Confirmação **A conta de campo será reativada, sem senha.** `app/core/credenciais.py:313-322,445-465`, `app/colaboradores/services/contas_setores.py:367-399`

- D-19. Liberar Campo encerra o período, preservando as demais ligações da pessoa. Confirmação **O acesso de campo desta pessoa será retirado.** A conta apresenta **Vaga**. Preservar a confirmação antiga de liberação das internas. As marcas **Pessoa desligada** e **Bloqueada** continuam derivadas do estado existente. Campo jamais apresenta **Provisória** pelos seus atos autorizados. `app/colaboradores/services/contas_setores.py:215-230,321-365`, `app/core/views_contas_setores.py:294`, `app/templates/core/config/_contas_setores_conta.html:9-11`

- D-20. Cobertura. `iniciar_cobertura(conta_id, setor_codigo, data_fim, *, ator, revisao)` recusa Campo na origem e no destino, com **Conta de campo não pode cobrir ou receber cobertura.** Aplicar a mesma restrição ao ato de cobertura apresentado pelo lote 4. Preservar os períodos e as coberturas internas autorizadas. `app/colaboradores/services/contas_setores.py:524-553`

- D-21. Concessões. `atos_da_concessao(concessao)` deixa sem destinos de alteração positiva os módulos de outros setores na coluna Campo e Minha equipe em SUP e GER. `definir_leitura` recusa recriar tais níveis, com **Este módulo não pode ser concedido a este setor.** Preservar a recusa vigente de empréstimo para Campo e os módulos protegidos. Consumir a fábrica corrigida do lote 1, com os níveis correspondentes atualizados. `app/colaboradores/services/contas_setores.py:411-440,477-493`, `app/colaboradores/migrations/0060_contas_e_setores.py:13-25`

- D-22. Desfazer do quadro. `desfazer_quadro(ato_id, *, ator, fotografia=None, revisao)` conserva a fotografia auditada como fonte, rejeita revisão anterior e níveis proibidos pela mesma restrição de D-21. Aplicar também `_reler_ator_do_quadro(ator)`, omitida na T2 entregue. Preservar a recusa **O quadro mudou desde este ato. Por favor, atualize a tela.** `app/colaboradores/services/contas_setores.py:442-447,496-515`, `app/core/tests/test_contas_setores_quadro.py:389-412`

- D-23. Desligamento. Em `executar_desligamento`, conservar a ordem atual do fecho, colaborador, disputas, chamados, perguntas e contas por PK. Sob as travas dos usuários, reler todas as ligações vivas da pessoa, comparar seus usuários com o conjunto travado e repetir pelo mecanismo existente se surgir usuário ainda não travado. Substituir a escolha singular de `gestao` pelo conjunto relido. Manter a disciplina atual de não adquirir a trava de ligação depois da conta. `app/colaboradores/services/desligamento.py:154-203`

- D-24. Efetivação. `_efetivar` chama `bloquear_conta_de_desligado(user, colaborador, ator)` para cada conta ligada, por PK, na mesma transação que desliga a pessoa e seu login pessoal. Juntar em `v['conta_gestao']`, separados por espaço, os avisos vigentes: **Conta {username} bloqueada.**, **Conta {username} já bloqueada.**, **Conta {username} mantida (conta protegida).**, **Conta {username} mantida (acesso integral).** e **Conta {username} mantida (login pessoal de colaborador).** Preservar a intenção agendada, a trilha do histórico e a ausência de reativação automática das contas ao reativar a pessoa. Falha na segunda trilha reverte o desligamento inteiro. `app/colaboradores/services/desligamento.py:177-203,241-289`, `app/core/credenciais.py:412-440`

- D-25. Trilha. Conservar `LigacaoConta/ligar_conta`, `LigacaoConta/desligar_conta`, os períodos históricos e `usuario` no antes/depois. Para Campo, usar as descrições **Conta de campo ligada ao colaborador** e **Conta de campo desligada do colaborador**. O lote 5 identifica cada ato pela conta correspondente. `app/colaboradores/services/estrutura.py:534-552`

- D-26. Direitos. Nenhum desses escritores grava ou apaga permissões, grupos ou perfil Supervisor de Posto. O lote 3 entrega `tem_acao(user, *acoes)` com `gestao_campo` derivado da ligação viva Campo ativa do login pessoal, preservando o passe de superusuário e os demais direitos. `app/colaboradores/mixins.py:334-348`, `app/core/portas.py:471-474`

RED, escrever antes da construção e plantar literalmente os defeitos:

| RED | Caso e defeito literal |
|---|---|
| R2-01 — Duas espécies independentes | Atribuir interna e Campo à mesma pessoa. Defeito: retirar `especie=especie` da disponibilidade ou da conferência por colaborador. `app/colaboradores/tests/test_ligacao_conta.py:105,493` |
| R2-02 — Duas atribuições simultâneas | Usar transações e conexões distintas, mesma pessoa, contas Campo diferentes. Defeito composto com o lote 1: retirar a `UniqueConstraint` e deixar somente a conferência anterior ao INSERT. Provar também o mesmo clique idempotente e duas espécies simultâneas válidas. `app/colaboradores/tests/test_ligacao_conta.py:454-498` |
| R2-03 — Campo sem senha | Criar CAMPO01, conferir estado ativo, senha inutilizável, nenhuma marca, nenhuma prerrogativa administrativa e retorno sem provisória. Defeito: executar `user.set_password(token_hex(12))` e `_marcar_troca(user, request)` também para Campo. `app/colaboradores/tests/test_contas_setores_escritor.py:282,458` |
| R2-04 — Recusas dos atos | Campo externa, classificação em Campo, redefinição, Exigir, promoção, rebaixamento, cobertura nas duas pontas e ator comum. Defeitos: suprimir cada guarda correspondente. `app/colaboradores/tests/test_contas_setores_escritor.py:264,392,472,556`, `app/colaboradores/tests/test_contas_setores_quadro.py:242` |
| R2-05 — Origem, duas ordens | A com SUP04 e CAMPO01. Bloquear Campo, reativar Campo, bloquear interna e repetir partindo das duas ativas. Conferir ligações, estados, senha, permissões e postos a cada ato. Defeito: bloquear todas as contas da pessoa ao bloquear somente uma. `app/colaboradores/tests/test_contas_setores_escritor.py:472,617` |
| R2-06 — Interna livre, Campo com postos protegida | Com ambas ligadas e postos, liberar ou trocar interna funciona; liberar ou trocar Campo recusa, inclusive bloqueada. Defeito: retirar a condição de espécie em `motivo_para_desligar_conta`, ou retirar a chamada desse motivo em `desligar_conta`. `app/colaboradores/tests/test_ligacao_conta.py:128-153`, `app/colaboradores/tests/test_contas_setores_escritor.py:226-248` |
| R2-07 — Postos independentes do estado | Comparar `donos_dos_postos` antes e depois dos atos de conta, incluindo bloqueio e reativação. Defeito: introduzir `PostoSupervisor.objects.filter(supervisor_id=colaborador_id).update(ativo=False)` no ato de bloqueio. `app/colaboradores/tests/test_porta_posto_supervisor.py:81-119` |
| R2-08 — Destino e Desfazer | Pessoa apenas interna recusa; Campo ativa aceita; Campo bloqueada ou liberada entre retirada e Desfazer recusa o lote inteiro. Defeitos: `especie='campo'` → `especie='interna'`; omitir `is_active`; omitir a validação de destinatários no Desfazer. `app/colaboradores/tests/test_porta_posto_supervisor.py:95-128,275-305` |
| R2-09 — Ordem das travas | Dar postos primeiro e tentar liberar Campo; liberar primeiro e tentar dar postos. Repetir com as duas espécies vivas. Defeito: retirar a trava das ligações de `_executar_supervisao` ou adquirir a segunda ligação depois de travar usuários em `_alvo_t1`. `app/colaboradores/tests/test_ligacao_conta.py:534-568`, `app/colaboradores/tests/test_porta_posto_supervisor.py:151-177` |
| R2-10 — Desligamento completo | Desligamento imediato e agendado de pessoa com duas contas. Defeito: `list(ligacoes)` → `list(ligacoes)[:1]`. Conferir dois avisos, duas trilhas, ambas bloqueadas e períodos preservados. `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:26-56` |
| R2-11 — Falha na segunda trilha | Plantar falha precisamente na segunda conta ligada. Defeito: trocar `estrito=True` por `estrito=False` na trilha do bloqueio. A pessoa, o login pessoal, ambas as contas, o histórico e a primeira trilha voltam ao estado inicial. `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:57-71`, `app/core/credenciais.py:428-440` |
| R2-12 — Quadro protegido | Tentar recriar Faltas, Férias, Escala ou Postos em Campo e Minha equipe em SUP/GER, inclusive por Desfazer. Defeito: retirar a guarda de níveis proibidos em `definir_leitura` e `desfazer_quadro`. `app/colaboradores/tests/test_contas_setores_quadro.py:200-216,

[truncado em 20000 de 27091 caracteres]

## 29/12 01:47 · sessao 3ec8ccedb328 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | l1 produto 120, teste 75 | perguntas de lei: 0 | onde: app/core/tests/test_smoke_contas_setores.py:101

=== PEDIDO 1

PAPEL: construir  
OBRA: ESCOPO-POR-BASE — CAMPO-CONTA-PROPRIA-2912-0030 — lote 1 de 5.  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: em dados de teste, 29/12/2026, comp nenhuma. A pessoa A tem SUP04 e recebe CAMPO01. O banco aceita as duas ligações vivas. Recusa uma segunda interna ou uma segunda de campo. Encerrar qualquer delas conserva a outra. Os postos permanecem com seus donos. As duas ordens de bloqueio e a prova pelo login pessoal completam o caso nos lotes seguintes. `x_1_corte.txt:4-5`, `app/colaboradores/models.py:670-700`.

APETITE: até **120 linhas de produto e 75 de teste**, contando exclusivamente as linhas que entram. Teto da fatia inteira de 450 e 550, respectivamente, e duas voltas depois da primeira leitura do verificador. Este lote abre primeiro. Os lotes 2 e 3 abrem juntos sobre ele. [nao verificado]

ARQUIVOS:

- `app/colaboradores/models.py`
- `app/colaboradores/migrations/0063_conta_campo.py`
- `app/colaboradores/tests/test_contas_setores_migration.py`
- `app/colaboradores/tests/test_contas_setores_catalogo.py`

leitores:

- `app/colaboradores/services/estrutura.py:327-349` — contas de gestão, ligações vivas e elegibilidade para postos.
- `app/colaboradores/services/estrutura.py:429-497` — disponibilidade, ocupação e impedimento por postos.
- `app/colaboradores/services/desligamento.py:187-197` — ligação da pessoa durante o desligamento.
- `app/core/views_supervisao_campo.py:69` — composição do quadro de supervisores.
- `app/core/views_contas_setores.py:303-350` — níveis persistidos, revisão e fotografia da T2.
- `app/colaboradores/queries.py:107-136` — projeção das concessões.
- `app/colaboradores/mixins.py:334-348` — autoridade dos direitos vigentes.
- `app/colaboradores/services/estrutura.py:150-164` — autoridade dos donos dos postos.

escritores:

- `app/colaboradores/services/estrutura.py:434-475,500-538` — abertura e encerramento dos períodos.
- `app/colaboradores/services/contas_setores.py:265-301` — identidade e criação de conta.
- `app/colaboradores/services/contas_setores.py:161-177,453-515` — revisão, concessões, restauração e Desfazer.
- `app/colaboradores/migrations/0060_contas_e_setores.py:29-43,61-119` — origem do catálogo e gatilhos vigentes.
- `app/core/portas.py:467-478` — registro dos escritores. Conservar os mesmos donos.

decisoes:

- D-1. Espécie. Acrescentar a `LigacaoConta` a coluna obrigatória `especie`, com valores literais `interna` e `campo`. Manter `interna` como default do modelo para os consumidores legados de ligações internas. O escritor canônico informará a espécie expressamente. A coluna não admite nulo, vazio ou terceiro valor. `app/colaboradores/models.py:670-700`, `app/colaboradores/services/estrutura.py:446,469`.

- D-2. Titular por conta. Conservar integralmente `ligacao_conta_uma_pessoa_por_vez`, inclusive para contas bloqueadas. `app/colaboradores/models.py:688-689`.

- D-3. Conta por pessoa. Substituir os campos da restrição `ligacao_conta_uma_conta_por_vez` por `['colaborador', 'especie']`, conservando `condition=Q(fim__isnull=True)` e o nome da restrição. Uma ligação bloqueada continua viva e ocupa a vaga da espécie. `app/colaboradores/models.py:690-691`.

- D-4. Pessoa de fora. Acrescentar CHECK que admite interna com o titular permitido hoje e campo exclusivamente com `colaborador_id` preenchido. Conservar `ligacao_conta_um_titular` e a validade dos intervalos. Identificar o CHECK novo por `ligacao_conta_especie_valida`. `app/colaboradores/models.py:692-699`.

- D-5. Correspondência da espécie. O gatilho de INSERT e UPDATE de `LigacaoConta` verifica a identidade em `ContaEquipe`: setor CAMPO implica `campo`; DP, SUP, GER, TI ou ausência de classificação implicam `interna`. Divergência produz `IntegrityError`, SQLSTATE `23514`, com a mensagem **“Espécie da ligação incompatível com o setor da conta.”** `app/colaboradores/models.py:751-764`, `app/colaboradores/migrations/0060_contas_e_setores.py:49-87`.

- D-6. Correspondência no sentido inverso. INSERT e DELETE de `ContaEquipe` verificam todas as ligações do usuário, inclusive as encerradas. Recusar identidade CAMPO sobre períodos internos e retirada de identidade CAMPO que tenha períodos de campo. Usar a mensagem da D-5. Conservar o gatilho `conta_fixa`, inclusive **“identidade da conta fixa”** e **“conta com cobertura histórica”**. `app/colaboradores/migrations/0060_contas_e_setores.py:101-119`.

- D-7. Serialização. Os dois sentidos da conferência usam a mesma linha de `auth_user`, com `FOR NO KEY UPDATE`, antes de consultar a identidade ou as ligações. Se um UPDATE envolver dois usuários, travá-los por PK crescente. Os gatilhos fazem a conferência depois da aquisição da trava, sem adquirir travas adicionais de ligações depois de travar usuários. A restrição parcial do banco decide a concorrência entre contas distintas da mesma espécie. `app/colaboradores/services/estrutura.py:379-414,434-455,500-515`.

- D-8. Migration de ida. Criar exclusivamente a 0063, dependente de `0062_conta_praca`. Adicionar a coluna, preencher os períodos existentes como internos, trocar a restrição e instalar as conferências. Preservar IDs, titulares, nomes externos, datas e períodos. Para uma reida posterior à reversão, recuperar a espécie das identidades CAMPO eventualmente já existentes pelo setor persistido. Nenhuma identidade será criada pela migration. `app/colaboradores/migrations/0062_conta_praca.py:5-6`, `app/colaboradores/services/contas_setores.py:69-74,265-301`.

- D-9. Padrão de fábrica. Fixar Minha equipe em `nada` para SUP e GER. Fixar todos os módulos de CAMPO, exceto `minha_equipe`, em `nada`. Minha equipe conserva `faz` no Campo. Conservar as 70 células, os 14 módulos, seus donos e sua condição de empréstimo. `app/colaboradores/migrations/0060_contas_e_setores.py:10-25,33-43`.

- D-10. Configuração atual. Aplicar `nada` também aos níveis atuais das células afetadas pela D-9, incluindo concessões indevidas eventualmente existentes para Campo. Conservar as demais células e os empréstimos internos permitidos. `app/colaboradores/models.py:734-747`, `app/colaboradores/services/contas_setores.py:453-493`.

- D-11. Fotografia e trava do catálogo. Guardar os dois níveis anteriores de cada célula afetada em fotografia persistente, exclusiva da migration e disponível para a volta em outro processo. Sob a linha de `RevisaoContas` e a trava da tabela de concessões, desativar exclusivamente `concessao_fixa`, atualizar a fábrica e o atual, e reativá-lo na mesma transação. `app/colaboradores/migrations/0060_contas_e_setores.py:61-87`, `app/colaboradores/services/contas_setores.py:31-36,161-177`.

- D-12. Revisão. Incrementar `RevisaoContas.revisao` na ida. Uma fotografia auditada de antes da 0063 deve cair na recusa existente **“O quadro mudou desde este ato. Por favor, atualize a tela.”** A volta também incrementa a revisão para impedir que uma fotografia aposentada volte a valer. `app/colaboradores/services/contas_setores.py:496-515`.

- D-13. Migration de volta. Reverter atomicamente os níveis pela fotografia, os gatilhos novos, a coluna e a restrição alterada. Restaurar a unicidade anterior por colaborador. Se houver duas ligações vivas da mesma pessoa, a volta recusa por `ligacao_conta_uma_conta_por_vez`, deixando íntegra a 0063. Nenhuma ligação pode ser encerrada automaticamente para permitir a reversão. `app/colaboradores/models.py:688-700`.

- D-14. Postos. Nenhuma operação da 0063 grava `Posto` ou `PostoSupervisor`. Comparar os pares ordenados de posto e dono, incluindo postos soltos, pela função vigente antes e depois da ida e da volta. `app/colaboradores/services/estrutura.py:150-164`.

- D-15. Direitos. Preservar os usuários, grupos, permissões, respectivas associações e respostas dos direitos internos, ressalvado exclusivamente `gestao_campo`, cuja resposta será alterada no lote 3. `app/colaboradores/mixins.py:334-348`, `app/colaboradores/tests/test_contas_setores_catalogo.py:70-146`.

- D-16. Selos existentes. Atualizar as cinco entradas do catálogo de fábrica e a revisão inicial no R4. O caso R1 conserva a prova dos direitos de uma conta interna, usando classificação SUP. O R6 continua provando as travas anteriores. `app/colaboradores/tests/test_contas_setores_catalogo.py:37-51,70-96,153-233`.

- D-17. Testes de migration. Conservar os percursos antigos e corrigir o cleanup do R13 para a folha final 0063. Usar os modelos históricos no trecho executado contra o schema 0062. `app/colaboradores/tests/test_contas_setores_migration.py:13-28`, `app/colaboradores/tests/test_contas_setores_catalogo.py:381-431`.

- D-18. Encaixe com o lote 5. Retirar do catálogo de portas somente o caso referente à função `views_supervisao_campo.busca`, quando sua retirada contratada entrar na junção. Conservar as demais provas de direitos. `app/colaboradores/tests/test_contas_setores_catalogo.py:251-279`.

RED:

| RED nomeado | Caso e defeito literal a plantar |
|---|---|
| R1 — `test_especies_no_banco` — independência | A mesma pessoa recebe interna e campo, encerra uma e conserva a outra; recusa duas internas e duas de campo. Mutante 1: `fields=['colaborador', 'especie']` → `fields=['colaborador']`. Mutante 2: `fields=['colaborador', 'especie']` → `fields=['colaborador', 'especie', 'usuario']`. |
| R2 — `test_duas_atribuicoes_concorrentes` | Duas conexões, mesma pessoa, mesma espécie, usuários diferentes. Enquanto a primeira transação está aberta, a segunda tenta inserir. Uma única gravação deve vencer. Mutante: retirar a `UniqueConstraint` e deixar exclusivamente a conferência por `exists()` antes do INSERT. |
| R3 — `test_especies_no_banco` — integridade | Recusar espécie incompatível, terceiro valor, nulo, campo com titular externo e identidade CAMPO sobre ligação interna histórica. Mutante: `NEW.especie <> especie_conta` → `FALSE`. No sentido inverso, retirar a conferência das ligações no gatilho de `ContaEquipe`. |
| R4 — `test_0063_ida_volta_ida` — postos | Criar posto com dono e posto solto antes da 0063. Comparar todos os pares posto/dono. Mutante: inserir `PostoSupervisor.objects.filter(ativo=True).update(ativo=False)` na migration de teste. | [nao verificado]
| R5 — `test_0063_ida_volta_ida` — fábrica e revisão | Níveis anteriores diferentes da fábrica, inclusive empréstimo interno permitido. Conferir a fábrica nova, o atual novo, a fotografia restaurada e a revisão incrementada. Mutantes: restaurar `nivel_atual = nivel_fabrica` na volta; retirar o incremento da revisão na ida; omitir a reativação de `concessao_fixa`. |
| R6 — `test_0063_ida_volta_ida` — reversão recusada | Após criar duas ligações vivas de espécies distintas, tentar voltar à 0062. Conferir a recusa e a integridade do schema e dos dados. Mutante: omitir a recriação da unicidade antiga na volta. |
| R7 — `test_0063_ida_volta_ida` — guarda dos direitos internos | Fotografar usuários, grupos, permissões, associações e respostas legadas cabíveis. Mutante: acrescentar à migration `Group.permissions.through.objects.all().delete()`. |

Os REDs aproveitam `app/colaboradores/tests/test_contas_setores_catalogo.py:70-96,153-233,381-431` e `app/colaboradores/tests/test_contas_setores_migration.py:13-48`. A prova concorrente precisa de conexões distintas e espera observável no banco, seguindo o padrão de `app/colaboradores/tests/test_ligacao_conta.py:401-442`. Agrupar as verificações para respeitar as 75 linhas.

GUARDA:

- Os RED R1/R2 seguram a independência das espécies e a concorrência. R4 segura os donos dos postos no pouso. R7 segura os direitos internos. `x_1_corte.txt:13-14`. [nao verificado]
- O lote 2 recebe `LigacaoConta.especie` e conserva `ligacoes_vivas(linhas=None)`, `travar_ligacoes(pessoas_ids)` e `motivos_para_receber_postos(pessoas, *, ligacoes=None, restaurando=False)`. Espera-se dele `pessoas_livres_para_conta(especie)`, `ligar_conta(usuario_id, colaborador_id, *, ator, agora, aceitar_preparacao=False)` e `ligar_externo(usuario_id, nome, *, ator, agora, aceitar_preparacao=False)`. `app/colaboradores/services/estrutura.py:336-475`.
- O lote 2 entrega ainda `motivo_para_desligar_conta(ligacao)`, `atos_da_conta(ator, usuario)`, `criar_conta(setor_codigo, pracas_ids, *, ator, revisao)`, `atos_da_concessao(concessao)` e `desfazer_quadro(ato_id, *, ator, fotografia=None, revisao)`. Impede recriar os níveis proibidos e cobra a validade da fotografia. Campo bloqueada conserva os postos. Liberar ou trocar seu titular com postos recebe recusa. Interna fica livre desse impedimento. `app/colaboradores/services/estrutura.py:492-515`, `app/colaboradores/services/contas_setores.py:180,285,428,496`.
- O desligamento do lote 2 relê as duas ligações, trava os usuários por PK e bloqueia ambas dentro da transação existente. Falha da segunda trilha desfaz o ato inteiro. Conservar a ordem vigente: revisão quando cabível, colaboradores, postos quando houver, ligações por PK e usuários por PK, respeitando os caminhos existentes de cada escritor. `app/colaboradores/services/desligamento.py:187-197,245`, `app/colaboradores/services/contas_setores.py:243-263`, `app/colaboradores/services/estrutura.py:212-235`.
- O lote 3 entrega `tem_acao(user, *acoes)` com a resposta de `gestao_campo` pela ligação viva de espécie campo e conta ativa. Superusuário conserva a resposta vigente. Nenhuma permissão será gravada ou apagada. `app/colaboradores/mixins.py:334-348`.
- O lote 4 consome `_fotografia(*, comparar=False)`, `_colunas(linhas, setores, quadro)` e `_contexto_modulo(request, alvo, foto)` com o catálogo corrigido. Marca obrigatória **“Só no celular”**. Campo fica fora da comparação e da tabela da virada. `app/core/views_contas_setores.py:303-357`, `x_1_corte.txt:9`.
- O lote 5 consome `supervisores(linhas, *, com_equipe=False)`, `por_postos_supervisor(vistos, supervisor_id, *, ator, tambem_travar=())` e `desfazer_supervisao(ato, *, ator)`. Os avisos são **“Sem acesso de campo”**, **“Acesso bloqueado”** e **“O acesso de campo se dá em Contas e setores.”** O ato chama-se **“Soltar”**. Desfazer relê a conta de campo ativa. Histórico por pessoa conserva o código de cada conta. `app/core/views_supervisao_campo.py:69,203-249`, `app/colaboradores/services/estrutura.py:168-244`, `x_1_corte.txt:8`.
- A sessão registra a ENTRADA-DE-OBRA no RELATO, impacto autorizado 0 colabs, 0 min, comp nenhuma. Registra no BACKLOG a futura entrada pelo código CAMPO no aplicativo. Conserva os pousos separados e a ordem das três telas do celular. `CLAUDE.md:255-280`, `x_1_corte.txt:3,7,10,15`.
- A sonda fornecida informa uma ligação, 216 postos ativos, cinco postos com dono, um dono distinto, um login pessoal com direito direto e dez superusuários ativos. Conferir os mesmos pares de posto e dono na sonda de pouso. Se o teste pessoal passar por superusuário, o AVISO explicitará que ele não prova a conta de campo. `x_6_producao.txt:3-8`, `x_1_corte.txt:7,17`. [nao verificado]

PROIBIDO: mudar o que qualquer conta interna pode, fora `gestao_campo`; apagar ligação ou posto; converter espécies; atribuir Campo a pessoa de fora; dar conta de campo a alguém pela sessão; redefinir, exigir, promover, cobrir ou emprestar Campo; ativar a virada; build nova do aplicativo; juiz novo; motor, batida ou folha. Proibido tocar arquivo fora da lista fechada, alterar migrations anteriores, enfraquecer gatilhos, criar escrita paralela, rodar suíte, migrate, contêiner, pista, sombra ou produção pelo construtor. Import novo dentro de função somente se o nome já existir no módulo vigente. Nome novo entra no topo. `x_1_corte.txt:5-6,16`, `CLAUDE.md:26-34`, `.claude/skills/codex-e-agentes/SKILL.md:22-32`.

ENTREGA:

Primeira linha do retorno:

`RESUMO: verde|achado | produto N de 120, teste N de 75 | proximo: <passo> | onde: arquivo:linha` [nao verificado]

Depois, cada decisão com seu arquivo:linha, os RED com defeito literal e resultado esperado, os testes antigos ajustados, a contagem das linhas acrescentadas e os vizinhos que precisam de alteração. [nao verificado]

A sessão executa RED-CERTO, mutantes, ida/volta/ida, suíte inteira, bateria, verificador e opus final com APROVA-DIFF. Há um único pouso da fatia inteira. `CLAUDE.md:21-22,176-188`, `x_1_corte.txt:13-17`. [nao verificado]

LEI-AKITA: origem=app/colaboradores/models.py:670-700 e app/colaboradores/migrations/0060_contas_e_setores.py:29-119, testemunha=integridade do banco e catálogo persistido, RED=R1-R7, quem-mais-le=estrutura, desligamento, tem_acao, Contas e setores e Gestão de campo, juizes novos=0, padrao=Single Source of Truth

perguntas de lei: 0

=== FIM

- Lote 2: ajustar também a expectativa antiga de Minha equipe em `app/colaboradores/tests/test_contas_setores_quadro.py:251`.
- Lote 3: a mudança de fonte permanece exclusivamente em `app/colaboradores/mixins.py:334`.
- Lote 4: atualizar os selos do catálogo anterior em `app/core/tests/test_contas_setores_sombra.py:231-237,296-305`.
- Lote 5: combinar a retirada de `busca` com o ajuste D-18, `app/core/views_supervisao_campo.py:150`.
- **Fora dos cinco lotes:** o smoke antigo cobra cinco módulos em Vê e Minha equipe em SUP. Precisa de dono e orçamento pela sessão. `app/core/tests/test_smoke_contas_setores.py:101-110`.
- **Fora dos cinco lotes:** o teste histórico externo consulta a lista de contas cujo leitor será retirado pelo lote 5. `app/core/tests/test_painel_campo_externo.py:45`.
- A árvore desmente a ressalva de x_2, seção 7: a T2 já apresenta Desfazer e o despacha ao escritor. `app/templates/core/config/_contas_setores_setores.html:11-17`, `app/core/views_contas_setores.py:538`, `app/colaboradores/services/contas_setores.py:496-515`.
- A referência de x_5 a `app/docs/CORTES.md:3517-3526` está ausente nesta cópia, que termina na linha 3185.
- Cabimento efetivo, execução dos RED, duração das travas, níveis atuais em produção e hash Git do arquivo exportado [nao verificado]. Os números do cabeçalho são os tetos autorizados.

## 29/12 01:47 · sessao 4a01d77a3aa9 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | l3 produto 75, teste 130 | perguntas de lei: 0 | onde: app/core/tests/test_chave_contas.py:986

=== PEDIDO 3

PAPEL: construir

OBRA: ESCOPO-POR-BASE — CAMPO-CONTA-PROPRIA-2912-0030 — lote 3 de 5.

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: dados de teste, 29/12/2026, competência nenhuma. A tem SUP04 e CAMPO01 simultaneamente. Entra com seu login pessoal e recebe Gestão no aplicativo. Bloquear CAMPO01 retira o ícone e recusa a página, inclusive na sessão pessoal já aberta, conservando SUP04. Reativar CAMPO01 e bloquear SUP04 conserva o acesso pessoal à Gestão. B, somente com DP01, entra no aplicativo de ponto, mas recebe 404 na Gestão e fica sem seu ícone, mesmo com a antiga permissão direta. CAMPO01 nunca autentica por si. `x_1_corte.txt:4-7`, `app/core/views_gestao_campo.py:9`, `app/api/painel_do_app.py:58`

APETITE: até **75 linhas de produto e 130 de teste**, exclusivamente as que entram. Teto conjunto da fatia de 450 e 550, respectivamente. Abre sobre o lote 1, simultaneamente ao lote 2. A construção das portas conta com os escritores deste último conforme o contrato. `x_1_corte.txt:14-15`, `app/colaboradores/services/contas_setores.py:285`

ARQUIVOS:

- `app/colaboradores/mixins.py`
- `app/api/login_helpers.py`
- `app/api/credencial.py`
- `app/api/views.py`
- `app/core/views.py`
- `app/core/admin.py`
- `app/core/views_quadro.py`
- `app/core/tests/test_chave_contas.py`
- `app/core/tests/test_gestao_campo.py`
- `app/api/tests/test_painel_do_app.py`
- `app/core/tests/test_app_35.py`
- `app/api/tests/test_credencial_por_estado.py`
- `app/api/tests/test_login_campos.py`
- `app/core/tests/test_contrato_trocar_senha.py`
- `app/api/tests/test_r15_token_por_credencial.py`

leitores:

- `app/colaboradores/mixins.py:334` — `tem_acao`, autoridade registrada de permissão de tela.
- `app/colaboradores/models.py:351` — identidade do login pessoal.
- `app/colaboradores/models.py:670` — período da ligação da conta com a pessoa.
- `app/colaboradores/models.py:751` — identidade persistida do setor da conta.
- `app/api/login_helpers.py:88,130` — classificação administrativa e autenticação comum.
- `app/api/views.py:120,226` e `app/api/views_core.py:170,206` — renovação e login dos dois kernels.
- `app/api/credencial.py:105,189` — validade da credencial JWT.
- `app/core/views.py:60,1268` — login do site e consumo da credencial WebView.
- `app/api/views.py:3041` — emissão da credencial WebView.
- `app/api/painel_do_app.py:58` — ícone Gestão.
- `app/core/views_gestao_campo.py:10` — página protegida.
- `app/chamados/views.py:758` — quadro Supervisão do atendimento pessoal.
- `app/core/views_contas_setores.py:192` — retrato das respostas vigentes.
- `app/colaboradores/services/estrutura.py:327` — contas de gestão.
- `app/core/admin.py:139` — administração de usuários do Django.

escritores:

- `app/colaboradores/services/estrutura.py:434,457,500` — ligação, ligação externa e encerramento do período.
- `app/colaboradores/services/contas_setores.py:285,340,367` — `criar_conta`, `definir_pessoa`, `agir_credencial`, conservando suas assinaturas e o argumento `revisao` do coordenador.
- `app/core/credenciais.py:359,367,383,466,500` — Exigir, redefinição administrativa, redefinição de sistema, alteração de acesso integral e troca pelo titular.
- `app/core/credenciais.py:412,445` — bloqueio por desligamento e alteração explícita de estado.
- `app/colaboradores/services/desligamento.py:184,245` — desligamento transacional.
- `app/core/views_quadro.py:43` — alteração legada das permissões de grupo.
- `app/core/admin.py:180,191,210,220,229` — edição, senha, gravação e exclusão administrativa.
- `app/core/portas.py:471-472` — registro dos escritores de ligação e marca de senha.

decisoes:

- D-1. Espécie. Consumir `LigacaoConta.especie`, obrigatória, com os valores `interna` e `campo` entregues pelo lote 1. A identidade da própria conta vem de `ContaEquipe.setor_id`, igual a `CAMPO`, independentemente do nome digitado. `app/colaboradores/models.py:670,751`
- D-2. Direito. Em `tem_acao`, conservar as guardas de usuário autenticado, ativo e superusuário. Para `gestao_campo`, consultar `LigacaoConta` com `especie='campo', fim__isnull=True, colaborador__usuario_id=user.pk, usuario__is_active=True`. A resposta vale imediatamente, inclusive sem posto. `app/colaboradores/mixins.py:334`
- D-3. Permissões combinadas. Retirar `colaboradores.rbac_gestao_campo` do conjunto consultado nas permissões nativas. Conservar o OR entre ações, o recorte de `editar_escalas`, as 14 equivalências e a resposta sem argumentos. A consulta adicional da ligação ocorre exclusivamente quando se pergunta `gestao_campo`. `app/colaboradores/mixins.py:316,343-347`
- D-4. Identidade compartilhada. Disponibilizar `conta_de_campo(user=None, *, filtro=False)` em `colaboradores.mixins`, como leitor da identidade persistida. O modo objeto e o modo `Q` consultam o mesmo setor. No schema `public`, o resultado corresponde à ausência de conta de campo, sem consultar tabelas de tenant. `app/colaboradores/models.py:751`, `app/config/settings/saas.py:22-49`
- D-5. Equipe. `is_admin_user(user=None, *, filtro=False)` exclui toda conta de campo, inclusive bloqueada ou com flags administrativas artificialmente preenchidas. Conservar o julgamento atual das internas. `contas_de_gestao()` consome o mesmo filtro. `app/api/login_helpers.py:88`, `app/colaboradores/services/estrutura.py:327`
- D-6. Login. Em `autenticar_colaborador`, depois da autenticação bem-sucedida e antes de qualquer ramo administrativo ou pessoal, recusar Campo. Catálogo de erro `conta_de_campo`, HTTP 403, mensagem **“Use seu login pessoal. A conta de campo não permite entrar.”**, dica **“Entre com o login pessoal do aplicativo de ponto.”**. Uma senha ausente ou incorreta conserva a resposta vigente. Site, PWA e ambos os kernels recebem o resultado comum. `app/api/login_helpers.py:130-173`, `app/core/views.py:60`, `app/api/views.py:226`, `app/api/views_core.py:206`
- D-7. Token. `confere(claim, user, hoje=None, iat=None)` recusa Campo antes do ramo com carimbo e antes de observar credencial legada. Retorna `(False, mensagem de D-6)`. O JWT responde 401 com `motivo='token_invalido'`. As demais causas de 401 conservam seus códigos. `app/api/credencial.py:105-150,185-199,244`
- D-8. Renovação. Ambos os `HasnerTokenRefreshView` recebem a recusa de `confere` com HTTP 401 e a mensagem de D-6 em `detail`. Nenhum token novo é emitido. A conta pessoal continua renovando pelas regras vigentes. `app/api/views.py:120-145`, `app/api/views_core.py:170-195`
- D-9. Emissão WebView. Reconsultar a identidade da conta sob a trava de usuário existente. Recusar Campo com HTTP 403 e a mensagem de D-6 em `erro` e `erro_msg`, antes de criar `TokenAcessoWeb`. `app/api/views.py:3021,3041-3047`
- D-10. Consumo WebView. Depois de `_travar_usuario(t.usuario_id)`, recusar Campo com o redirecionamento existente para `core:login`, antes de marcar `usado_em`, executar `login` ou emitir o cookie do portão. `app/core/views.py:1253-1293`
- D-11. Administração. O formulário de autenticação instalado no `admin.site` recusa Campo com a mensagem de D-6 mesmo diante de senha artificial válida e `is_staff=True`. O acesso administrativo já autenticado também respeita a mesma identidade. Preservar a política vigente do admin e seu funcionamento em `public`. `app/core/admin.py:41-55,259`, `app/config/urls.py:25`
- D-12. Alvo administrativo. Recusar edição, alteração de senha, exclusão individual e exclusão em lote de Campo, inclusive pelo superusuário. HTTP 403, com motivo **“Use Contas e setores para configurar a conta de campo.”**. A releitura de alvo ocorre sob as travas que o admin já adquire. A consulta permanece permitida pelas guardas vigentes. `app/core/admin.py:147-168,180-235`
- D-13. Escritor de senha. Consumir a recusa entregue pelo lote 2 em `exigir_troca_de_sistema`, `resetar_senha_de_sistema`, `registrar_redefinicao_admin` e `trocar_senha_do_dono`, com `ContaProtegida('Este ato não é permitido em conta de campo.')`, antes da primeira gravação e sob a trava atual. A troca forjada pelo titular recebe HTTP 403 nas três portas. `app/core/credenciais.py:329,359,367,383,500`, `app/core/views.py:314`, `app/api/views.py:2939`, `app/api/views_core.py:1245`
- D-14. Direito antigo. O registro `rbac_gestao_campo` permanece inerte. Nenhuma concessão é criada, retirada ou sincronizada por esta fatia. Retirar sua coluna da oferta de atos de `quadro_setores_api` e recusar POST desse codename, HTTP 403, com **“O acesso de campo se dá em Contas e setores.”**. As demais permissões conservam a escrita e trilha vigentes. Alterações manuais legadas pelo admin permanecem sem efeito sobre o acesso de campo. `app/core/views_quadro.py:17-58`, `app/core/admin.py:238`, `app/colaboradores/mixins.py:334`
- D-15. Testemunhas. Conservar `tem_acao(user, 'gestao_campo')` em todos os consumidores atuais. O aplicativo conserva **“Gestão”**, **“ADMINISTRAÇÃO”**, a ordem do quadro e o endereço `/webview/gestao-campo/`. Sem direito, o ícone desaparece e a página responde 404. Conservar a distinção de Android 35, iOS e navegador. `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:9-19`, `app/chamados/views.py:758`
- D-16. Provas antigas. Atualizar a matriz dos 33 direitos e as fixtures móveis que atualmente concedem `rbac_gestao_campo` diretamente. Preservar os testes positivos e negativos de plataforma, cookie, ausência de sessão e acesso integral. `app/core/tests/test_chave_contas.py:986`, `app/core/tests/test_gestao_campo.py:73-140`, `app/api/tests/test_painel_do_app.py:64`, `app/core/tests/test_app_35.py:66`
- D-17. Fronteiras da Chave. No arquivo `test_chave_contas.py`, adaptar os RED24–28, RED56 de supervisores e RED71 às portas sobreviventes. Atribuição, troca e liberação são provadas em `core:contas_setores_acao`, sob guarda de superusuário. Soltar prova a conservação da ligação e a validade do destino. Preservar as recusas dos alvos protegidos; retirar dependências das rotas e controles que o lote 5 elimina. `app/core/tests/test_chave_contas.py:480-515,791-829,958-973`, `app/core/urls.py:51`

RED — escrever antes da construção, cada qual com defeito literal e prova correspondente.

| RED | Defeito literal a plantar | Prova e arquivo |
|---|---|---|
| R3-1 — origem, independência das espécies | `especie='campo'` → `especie='interna'` | A nas duas ordens de bloqueio, com o mesmo login pessoal e a sessão aberta. Pessoa B somente DP. `app/core/tests/test_gestao_campo.py:73` |
| R3-2 — Campo bloqueada abre Gestão | Retirar `usuario__is_active=True` | Ícone desaparece e página responde 404 após bloqueio; ambos retornam com reativação. `app/core/tests/test_gestao_campo.py:81`, `app/api/tests/test_painel_do_app.py:93` |
| R3-3 — sem Campo abre Gestão | Reintroduzir `colaboradores.rbac_gestao_campo` no conjunto nativo | Permissão direta e por grupo inertes, ligação encerrada e conta vaga recusadas. `app/core/tests/test_gestao_campo.py:73` |
| R3-4 — perda de outro direito interno | Retirar o ramo de permissões nativas ou trocar seu OR por AND com a ligação Campo | Matriz das 33 respostas e 14 equivalências, incluindo ações combinadas e o recorte por posto. `app/core/tests/test_chave_contas.py:986` |
| R3-5 — Campo entra pelo site/API | `return None, None, erro` → `return user, None, None` | Conta Campo de teste com senha artificial válida, inclusive flags administrativas. Site e ambos os kernels recusam; login pessoal e interna admissível continuam entrando. `app/api/tests/test_login_campos.py:34` |
| R3-6 — classificação administrativa indevida | Retirar `~conta_de_campo(filtro=True)` ou a exclusão equivalente no julgamento por objeto | Conjuntos por objeto e filtro iguais; Campo fora de ambos, SUP dentro. `app/api/tests/test_login_campos.py:53` |
| R3-7 — JWT Campo carimbado ou legado | Trocar a guarda Campo de `confere` por `if False` | Access e refresh de teste recusados com 401, com e sem carimbo, nos dois kernels. `app/api/tests/test_credencial_por_estado.py:46,77`, `app/api/tests/test_r15_token_por_credencial.py:115,162` |
| R3-8 — emissão WebView indevida | Trocar a guarda Campo antes de `TokenAcessoWeb.objects.create` por `if False` | HTTP 403 e nenhuma credencial WebView criada. `app/core/tests/test_chave_contas.py:266` |
| R3-9 — consumo WebView indevido | Trocar a guarda Campo antes do `claimed` por `if False` | Redireciona ao login, sem sessão, cookie ou consumo da credencial. `app/core/tests/test_chave_contas.py:280` |
| R3-10 — Campo entra pelo admin | Retirar a recusa Campo do formulário administrativo | POST real de login com senha artificial e staff verdadeiro recusado. `app/core/tests/test_chave_contas.py:535` |
| R3-11 — admin altera Campo | Retirar as exclusões Campo de `has_change_permission` e `has_delete_permission`, uma por vez | Superusuário recebe 403 ao editar, redefinir ou excluir individualmente e em lote; retrato integral preservado. `app/core/tests/test_chave_contas.py:569-604` |
| R3-12 — Campo recebe senha | Retirar a recusa Campo de `_conta_sem_login_pessoal` ou de `trocar_senha_do_dono` entregue pelo lote 2 | Redefinir, Exigir e trocar pelo titular recusados, com hash, marca e trilha intactos. `app/core/tests/test_chave_contas.py:939`, `app/core/tests/test_contrato_trocar_senha.py:97` |
| R3-13 — quadro antigo concede Campo | Retirar a recusa do codename `rbac_gestao_campo` | POST direto de concessão e retirada recusados, permissões conservadas no banco. `app/core/tests/test_chave_contas.py:115-124` |
| R3-14 — superusuário perde acesso | Mover o retorno de `is_superuser` para depois da exigência da ligação | Superusuário ativo abre no aplicativo sem Campo; inativo não abre. `app/core/tests/test_gestao_campo.py:107-116` |

GUARDA:

- O lote 2 entrega `criar_conta(setor_codigo, pracas_ids, *, ator, revisao)` com Campo ativa, sem senha utilizável nem marca provisória. Entrega `definir_pessoa` e `agir_credencial` nas assinaturas atuais, com disponibilidade por espécie. Campo não admite pessoa externa, conversão de espécie ou atos de senha e acesso integral. `app/colaboradores/services/contas_setores.py:161,285,340,367`
- Campo bloqueada conserva os postos e a ligação. O lote 5 apresenta **“Acesso bloqueado”**. A ausência de ligação Campo apresenta **“Sem acesso de campo”**. Liberar ou trocar titular Campo com postos recusa com **“Esta pessoa ainda tem postos; solte os postos primeiro.”**; a mesma condição não segura a conta interna. O lote 2 concentra a recusa em `motivo_para_desligar_conta(ligacao)`. `app/colaboradores/services/estrutura.py:349,492`, `x_1_corte.txt:8`
- O lote 2 entrega `ligar_conta(usuario_id, colaborador_id, *, ator, agora, aceitar_preparacao=False)` distinguindo espécies. Duas atribuições simultâneas da mesma espécie deixam uma única viva; o lote 1 garante no banco pela restrição `ligacao_conta_uma_conta_por_vez`. Conservar a confirmação idempotente do mesmo par. `app/colaboradores/models.py:690`, `app/colaboradores/services/estrutura.py:434-455`
- O desligamento relê ambas as ligações e chama `bloquear_conta_de_desligado(user, colaborador, ator)` para as duas no mesmo ato atômico, com os avisos existentes por conta. Falha na segunda trilha reverte o ato inteiro. `app/colaboradores/services/desligamento.py:184-198,245,272`, `app/core/credenciais.py:412-438`
- O Desfazer de supervisão relê `motivos_para_receber_postos(pessoas, *, ligacoes=None, restaurando=False)` através de `desfazer_supervisao(ato, *, ator)` sob as travas. Campo bloqueada entre a apresentação e o clique recusa **“Acesso bloqueado”**. Soltar conserva as contas. `app/colaboradores/services/estrutura.py:179,212-244`
- Ordem das travas vigente. Nos atos de supervisão, postos por PK antes das ligações por PK. Nos atos T1, revisão, colaboradores, ligação, usuários por PK. No admin, colaborador antes de usuário. Na WebView, reler usuário sob a trava existente. No desligamento, conservar a disciplina atual de releitura da ligação após travar as contas. `app/colaboradores/services/estrutura.py:212,379`, `app/colaboradores/services/contas_setores.py:161,243-263`, `app/core/admin.py:164-168`, `app/core/views.py:1268`, `app/colaboradores/services/desligamento.py:187`
- Lotes 4 e 5 entregam **“Só no celular”**, **“Soltar”**, **“Sem acesso de campo”**, **“Acesso bloqueado”** e **“O acesso de campo se dá em Contas e setores.”**, retiram a busca geral e identificam no histórico a conta de cada ato. Campo fica fora da futura tabela da virada. `x_1_corte.txt:8-9`, `app/core/views_supervisao_campo.py:69,150,225`, `app/core/views_contas_setores.py:303`
- Nenhum novo import dentro de função, salvo nome já importado daquela forma no módulo que está no ar. Os demais entram no topo. Evitar circularidade com `core.credenciais`, que já importa `api.credencial`. `app/core/credenciais.py:48-50`, `app/colaboradores/services/desligamento.py:19`

PROIBIDO: mudar o que qualquer conta interna pode fora de `gestao_campo`; apagar ligação ou posto; converter espécies; dar conta de campo a alguém pela sessão; gravar ou apagar permissões para operar Campo; fazer build nova do aplicativo; juiz novo; motor, batida ou folha. Tocar arquivo fora da lista, rodar suíte, migrate, contêiner, pista, sombra ou produção pelo construtor. `x_1_corte.txt:5-16`, `CLAUDE.md:26`, `.claude/skills/codex-e-agentes/SKILL.md:19-45`

ENTREGA:

Primeira linha do r.md:

`RESUMO: verde|achado | produto N de 75, teste N de 130 | proximo: <passo> | onde: arquivo:linha` [nao verificado]

Depois, apresentar decisões implementadas, tabela de RED e mutantes literais, testes antigos ajustados, censo dos leitores e escritores, contagem das linhas que entram e pendências. A sessão conduz RED-CERTO, suíte inteira, bateria, verificador e leitura final opus com APROVA-DIFF, respeitando as duas voltas autorizadas. `x_1_corte.txt:13-14`, `.claude/skills/cura-e-selos/SKILL.md:31-57`

Registrar ENTRADA-DE-OBRA no RELATO, com impacto declarado de zero colaboradores e zero minutos de cálculo, competência nenhuma. Registrar a futura entrada por código CAMPO no BACKLOG. As três telas móveis conservam sua entrega separada, exclusivamente de leitura e com recorte por posto. `x_1_corte.txt:3,7,10,15`, `CLAUDE.md:255`

A sonda fornecida informa um login pessoal ativo com direito direto, zero concessões de grupo e dez superusuários ativos. Conferir no pouso a retirada do acesso efetivo legado, a conservação das demais respostas e dos mesmos pares de posto e dono. O AVISO explica como criar CAMPO01, atribuí-la e testar com login pessoal. Se o acesso decorrer de superusuário, escrever **“Este teste não prova o acesso pela conta de campo, porque o login é superusuário.”**. Identidade entre os conjuntos raspados e resultado após pouso [nao verificado]. `x_6_producao.txt:3-9`, `app/colaboradores/mixins.py:341`, `app/colaboradores/services/estrutura.py:150`

LEI-AKITA: origem=LigacaoConta viva e estado da conta, testemunha=app/colaboradores/mixins.py:334, RED=R3-1 a R3-14, quem-mais-le=app/api/painel_do_app.py:58; app/core/views_gestao_campo.py:10; app/chamados/views.py:758, juizes novos=0, padrao=Single Source of Truth

perguntas de lei: 0
=== FIM

- **Lotes 1 e 2:** espero `LigacaoConta.especie`, `criar_conta`, `definir_pessoa`, `agir_credencial`, `motivos_para_receber_postos` e as recusas nos escritores de senha; o lote 2 pode consumir `conta_de_campo(user)` do lote 3. `app/colaboradores/models.py:670`, `app/colaboradores/services/contas_setores.py:285,340,367`, `app/core/credenciais.py:329`
- **Lotes 4 e 5:** permanecem responsáveis pelas superfícies, destinos, histórico e Soltar. Os RED antigos dependentes das rotas retiradas estão no arquivo autorizado deste lote. `app/core/tests/test_chave_contas.py:480,791,958`
- **Contrato x_2:** as posições definitivas da T2 são `atos_da_concessao:428`, `desfazer_quadro:496` e `iniciar_cobertura:524` em `app/colaboradores/services/contas_setores.py`. O achado de releitura do ator 

[truncado em 20000 de 20911 caracteres]

## 29/12 01:47 · sessao c64da79aa07b · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | l5 produto 90, teste 150 | perguntas de lei: 0 | onde: app/core/views_supervisao_campo.py:69

=== PEDIDO 5

PAPEL: construir

OBRA: ESCOPO-POR-BASE

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: 29/12/2026, dados de teste, comp nenhuma. A possui SUP04 e recebe CAMPO01. Aparece em Gestão de campo e abre Gestão no aplicativo pelo login pessoal. Bloquear CAMPO01 conserva SUP04 e os postos, marcados **Acesso bloqueado**, e retira o acesso móvel. Reativar CAMPO01 e bloquear SUP04 conserva a supervisão e o acesso móvel. B, somente com DP01, fica fora do quadro, da busca de supervisores e dos destinos, e tem a Gestão móvel recusada. `x_1_corte.txt:4` [nao verificado]

APETITE: lote 5 da CAMPO-CONTA-PROPRIA-2912-0030. Até 90 linhas de produto e 150 de teste, contando exclusivamente as que entram. Teto conjunto de 450 e 550, respectivamente. Abre sobre a junção dos lotes 1, 2 e 3, em paralelo com o 4. Cabimento pelo diff [nao verificado]. [nao verificado]

ARQUIVOS:

- `app/core/views_supervisao_campo.py`
- `app/core/views_painel_campo.py`
- `app/core/urls.py`
- `app/core/atos_de_gestao.py`
- `app/templates/core/partials/_supervisores_quadros.html`
- `app/templates/core/partials/_supervisores_linha.html`
- `app/templates/core/partials/_supervisor_gaveta.html`
- `app/templates/core/partials/_supervisores_pessoas.html`
- `app/templates/core/partials/_supervisores_script.html`
- `app/templates/core/partials/_painel_campo_dia.html`
- `app/core/tests/test_supervisao_campo.py`
- `app/core/tests/test_smoke_supervisao_campo.py`
- `app/core/tests/test_painel_campo.py`

leitores:

- `app/core/views_supervisao_campo.py:23-40` — postos, donos e equipes.
- `app/core/views_supervisao_campo.py:69-99` — universo e motivos dos supervisores.
- `app/core/views_supervisao_campo.py:137-145` — destinos e motivos para a gaveta do posto.
- `app/core/views_painel_campo.py:88-128,158-173` — quadro, contadores e gaveta.
- `app/colaboradores/services/estrutura.py:150-164,336-376` — donos, ligações vivas e elegibilidade.
- `app/templates/colaboradores/partials/_gaveta_posto_script.html:221-244` — consumidor da lista de destinos.
- `app/templates/core/partials/_supervisores_script.html:161-202,228-346` — gravação, releitura e atualização.
- `app/core/atos_de_gestao.py:614-636,669-730` — autoria no instante do ato, histórico e última atividade.
- `app/core/views_contas_setores.py:385-389` — consumidor do PK da conta dos atos.
- `app/colaboradores/mixins.py:334` — `tem_acao`.
- `app/core/views_gestao_campo.py:9-19`, `app/api/painel_do_app.py:58` — consumidores móveis do direito.

escritores:

- `app/colaboradores/services/estrutura.py:168-244` — `por_postos_supervisor(vistos, supervisor_id, *, ator, tambem_travar=())`, `tirar_posto_supervisor(vistos, *, ator, tambem_travar=())`, `desfazer_supervisao(ato, *, ator)`.
- `app/colaboradores/services/estrutura.py:267-321` — gravação dos vínculos de posto e trilha estrita.
- `app/core/views_supervisao_campo.py:256-267` — porta HTTP, transação e recusa.
- `app/colaboradores/services/estrutura.py:434,457,500,520` — escritores de ligação, exclusivamente pelos atos autorizados.
- `app/colaboradores/services/contas_setores.py:161-177,285-301,340-399` — coordenador, criação, titular e credencial.
- `app/core/credenciais.py:412-465` — estado da conta.
- `app/core/portas.py:470-471` — registro dos escritores de PostoSupervisor e LigacaoConta.

decisoes:

- D-1. Guarda do computador. Preservar `tem_acao(request.user, 'ver_gestao_de_campo')` para leitura e `tem_acao(request.user, 'editar_gestao_de_campo')` para destinos e gravação. Preservar login, POST, CSRF, 403 e 409 nas portas existentes. `app/core/views_painel_campo.py:88,158`, `app/core/views_supervisao_campo.py:137,252-267`

- D-2. Universo. `supervisores` junta `donos_dos_postos` e titulares de ligações vivas `especie='campo'` com conta ativa. Campo bloqueada só aparece se a pessoa possuir posto. Todas as ligações Campo pertinentes ficam disponíveis para explicar o motivo dos donos. Uma linha por colaborador. `app/core/views_supervisao_campo.py:69-99`

- D-3. Marca. Dono sem Campo viva apresenta **Sem acesso de campo**. Dono com Campo viva bloqueada apresenta **Acesso bloqueado**. Usar o vermelho existente em ambos os casos. Com Campo ativa, permanece a regra de situação do colaborador, inclusive a frase `f'{pessoa.get_situacao_display()}: o colaborador precisa estar ativo para receber postos.'`. Esperar esses motivos de `motivos_para_receber_postos`. `app/colaboradores/services/estrutura.py:349-376`, `app/templates/core/partials/_supervisores_linha.html:2-4`

- D-4. Conta apresentada. Ler `ligacao.usuario.contaequipe.codigo`, carregando a relação em lote. Mostrar CAMPO01 ou o código correspondente, e **—** quando ausente. Retirar seletor, perfil, Escolha a conta, Confirmar e Cancelar. `app/colaboradores/models.py:751-755`, `app/core/views_supervisao_campo.py:79-99`, `app/templates/core/partials/_supervisores_linha.html:7-15`

- D-5. Gaveta. Mostrar o código e o mesmo motivo do quadro no alto. Dar postos aparece exclusivamente quando `carga.motivo` estiver vazio. Tirar postos continua disponível ao dono em vermelho. `app/templates/core/partials/_supervisor_gaveta.html:1-30`

- D-6. Destinos. Quadro Postos, arraste, gaveta do supervisor e JSON da gaveta do posto oferecem exclusivamente pessoas elegíveis por `motivos_para_receber_postos`. A gaveta do posto preserva a indicação desabilitada do dono atual inválido, acompanhada do motivo. `app/core/views_supervisao_campo.py:137-145`, `app/core/views_painel_campo.py:169`, `app/templates/core/partials/_supervisores_script.html:115-119,503-506`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:221-244`

- D-7. + Supervisor. Para superusuário ativo, abrir `{% url 'core:contas_setores' %}?setor=CAMPO`, preservando `&app=1` quando aplicável. Para os demais usuários autorizados ao quadro, apresentar exatamente **O acesso de campo se dá em Contas e setores.** `app/core/urls.py:46`, `app/core/views_contas_setores.py:404-446`, `app/templates/core/partials/_supervisores_quadros.html:21-46`

- D-8. Busca. Aposentar a busca geral de colaboradores para criar supervisor. Preservar a busca do quadro Postos, inclusive por colaborador da equipe, e a busca própria do Histórico. `app/core/views_supervisao_campo.py:128-155`, `app/templates/core/partials/_supervisores_quadros.html:66`, `app/core/views_painel_campo.py:93-104`

- D-9. Soltar na linha. Substituir Excluir por **Soltar**, oferecido quando houver postos. A linha manda todos os postos da pessoa para Sem supervisor, inclusive os ocultos pela busca ou por Com gente. `app/templates/core/partials/_supervisores_linha.html:14-15`, `app/templates/core/partials/_supervisores_script.html:386-397`

- D-10. Soltar na gaveta. Usar **Soltar** como título e verbo. Preservar **Os postos vão para** e a opção **sem supervisor**, com os demais destinos elegíveis. Retirar a guarda de conta protegida, pois o ato atua sobre postos. `app/templates/core/partials/_supervisor_gaveta.html:34-43`

- D-11. Confirmação. Usar o diálogo da casa, com título `Soltar os postos de {nome}?`, seguido de `1 posto vai ficar sem supervisor.` ou `{N} postos vão ficar sem supervisor.`, ou das formas correspondentes `1 posto vai para {destino}.` e `{N} postos vão para {destino}.`. Concluir com `A conta da pessoa não muda.` e `O cadastro da pessoa não muda.`. Verbo **Soltar**. `app/templates/core/partials/_supervisores_script.html:386-397`

- D-12. Escrita. Reaproveitar `core:supervisao_campo_desligar` como porta de Soltar, despachando para `_soltar`. Receber `supervisor`, `destino` e todos os `visto`. Delegar ao escritor vigente de postos, com `tambem_travar=(supervisor,)`. Campo bloqueada ou ausente permite Soltar. Preservar todas as ligações, contas, estados e credenciais. `app/core/urls.py:67-68`, `app/core/views_supervisao_campo.py:225-249`

- D-13. Resposta. Soltar bem-sucedido devolve `1 posto agora sem supervisor.`, `{N} postos agora sem supervisor.`, `1 posto agora com {nome}.` ou `{N} postos agora com {nome}.`. Pedido vazio, confirmado sem postos restantes, devolve `Os postos já estavam assim.` e `ato=null`. Manter a recusa de ganho de posto após a fotografia. `app/core/views_supervisao_campo.py:177-200,225-246`

- D-14. Desfazer. Após Soltar, devolver o identificador do ato exclusivamente quando a pessoa solta puder restaurar postos segundo `motivos_para_receber_postos(..., restaurando=True)`, que exige Campo ativa. Bloqueada ou sem Campo recebe `ato=null`, preservada a trilha do ato realizado. A porta `desfazer_supervisao` relê elegibilidade sob trava, inclusive quando o bloqueio ocorrer entre os cliques. Preservar a regra de restauração de afastado ou em férias e a recusa de desligado. `app/core/views_supervisao_campo.py:203-205,225-246`, `app/colaboradores/services/estrutura.py:179-244,250-265,349-376`

- D-15. Atualização. Consumir `feito.ato` no JavaScript. A fotografia esperada após Soltar usa `campos.destino`, inclusive destino vazio. Após releitura, retirar o Desfazer de Soltar se a origem perdeu Campo ativa, por marca do servidor. Fechar a gaveta quando a pessoa sair do universo. Quem conserva Campo ativa permanece na linha e na gaveta, com os números atualizados. `app/templates/core/partials/_supervisores_script.html:178-202,265,582`

- D-16. Recusas. Manter em Soltar, Dar, Tirar e Desfazer os textos vigentes aplicáveis:

  | Caso | Texto literal |
  |---|---|
  | Pedido inválido | O pedido chegou incompleto; nada mudou. Recarregue a página (F5) e tente de novo. |
  | Novo posto da origem | Esta pessoa ganhou um posto depois que a tela abriu; nada mudou. Confira os postos novamente. |
  | Dono mudou | Um posto mudou de supervisor depois que a tela abriu; nada mudou. Confira os postos novamente. |
  | Posto inativo | Um posto não está mais ativo. |
  | Nenhum posto para Dar ou Tirar | Escolha pelo menos um posto. |
  | Destinatário inexistente | O colaborador precisa estar ativo para receber postos. |
  | Destinatário sem Campo | Sem acesso de campo |
  | Destinatário com Campo bloqueada | Acesso bloqueado |
  | Desfazer desconhecido | A mudança para desfazer não foi encontrada. |
  | Posto alterado depois do ato | Este posto ja mudou de novo; nada foi desfeito |
  | Destinatário desligado durante a escrita | O supervisor foi desligado no meio da gravação; nada mudou. |
  | Dono anterior desligado | O supervisor de antes não está mais na empresa; nada foi desfeito. |
  | Ligação alterada durante a trava | A conta mudou durante a gravação; confira a linha novamente. |

  `app/core/views_supervisao_campo.py:177-179`, `app/colaboradores/services/estrutura.py:145-147,179-244,250-265,303-306,349-403`

- D-17. Concorrência. Preservar a ordem atual de travas do ato de supervisão, Posto por PK, depois LigacaoConta viva por PK. Nos escritores de conta que avançam para User, conservar a ordem por PK. Soltar e uma atribuição simultânea conferem o conjunto de postos restante antes do fechamento da transação. Se Soltar vencer primeiro, a pessoa com Campo ativa poderá receber posto novamente. `app/colaboradores/services/estrutura.py:212-244,379-403,503-512`, `app/core/views_supervisao_campo.py:239`

- D-18. Histórico. Conservar o agrupamento por pessoa e os períodos `[inicio, fim)`, reunindo interna e Campo, inclusive ligações encerradas e contas bloqueadas. Conservar também os períodos de pessoas de fora das internas. `app/core/atos_de_gestao.py:614-636,669-710`

- D-19. Código de cada ato. Acrescentar `codigo_conta` à projeção do detalhe, com consulta em lote por PK de `ato['conta']`. Usar `ContaEquipe.codigo`, ou `User.username` para conta legada ainda sem classificação. Preservar `ato['conta']` e `ato['frase']`. Apresentar a coluna **Conta** antes de **O que fez**, no HTML e PDF. `app/core/atos_de_gestao.py:627-636,687-717`, `app/core/views_painel_campo.py:197-206`, `app/templates/core/partials/_painel_campo_dia.html:24-28`

- D-20. Órfãos. Retirar `_perfis_das_contas`, `contas_livres`, `quem_pode_ser`, `busca`, `_ligar`, `_desligar_a_vista`, `_CONTA_MUDOU`, seus imports, contextos, manipuladores e os seletores correspondentes. Retirar as rotas `supervisao_campo_busca`, `supervisao_campo_ligar` e o parcial `_supervisores_pessoas.html`. Conservar os endereços antigos, `lista` e a porta reaproveitada por Soltar. Aplicar L-111 aos testes exclusivos dos caminhos retirados. `app/core/views_supervisao_campo.py:52,118-155,208-249`, `app/core/views_painel_campo.py:22-23,119-120,168`, `app/core/urls.py:56-68`, `app/templates/core/partials/_supervisores_script.html:161,265-304,349-375,418-484`, `app/docs/LEIS.md:139`

- D-21. Contrato com os lotes anteriores. Consumir, pelos nomes exatos, `LigacaoConta.especie` do lote 1, `ligacoes_vivas(linhas=None)` e `motivos_para_receber_postos(pessoas, *, ligacoes=None, restaurando=False)` do lote 2, `tem_acao(user, *acoes)` do lote 3 e `core:contas_setores` com filtro `setor=CAMPO` do lote 4. Nenhum juiz adicional de elegibilidade. `app/colaboradores/models.py:670-700`, `app/colaboradores/services/estrutura.py:336-376`, `app/colaboradores/mixins.py:334`, `app/core/urls.py:46`

- D-22. Preparação dos testes. Usar `criar_conta(setor_codigo, pracas_ids, *, ator, revisao)`, `definir_pessoa(conta_id, *, ator, revisao, agora, colaborador_id=None, nome_externo=None, usuario_id=None, setor_codigo=None, pracas_ids=None, acao=None)` e `agir_credencial(usuario_id, acao, *, ator, revisao, agora, colaborador_id=None, nome_externo=None, setor_codigo=None, pracas_ids=None)` do lote 2. Conservar as internas necessárias como autoras do histórico e acrescentar Campo nos casos de supervisão. Preservar o contrato dos fixtures compartilhados com outros arquivos. `app/colaboradores/services/contas_setores.py:161-177,285,340,367`, `app/core/tests/test_supervisao_campo.py:54-94`, `app/core/tests/test_painel_campo.py:46-67`

RED, escritos pela regra antes da construção:

| Caso nomeado | Defeito literal a plantar e resposta esperada |
|---|---|
| R5-01 — `test_origem_duas_ordens_de_bloqueio` | Trocar `especie='campo'` por `especie='interna'` em `supervisores`. A possui as duas espécies, Campo bloqueada conserva posto e aviso, SUP bloqueada conserva Campo, B com DP fica fora. Complementar o caso integrado chamando a porta móvel existente e conferindo ícone e página pela sessão pessoal. `test_supervisao_campo.py:242`, `app/core/tests/test_gestao_campo.py:73`, `app/api/tests/test_painel_do_app.py:99` |
| R5-02 — `test_posto_nao_muda_de_dono_sozinho` | Inserir `PostoSupervisor.objects.filter(ativo=True).update(ativo=False)` no leitor `supervisores`, exclusivamente como mutante de teste. Comparar todos os pares posto/dono, inclusive soltos, antes e depois dos GETs e de cada bloqueio. **Segura o pouso.** `app/core/tests/test_supervisao_campo.py:110-116,716` |
| R5-03 — `test_motivo_unico_da_linha_gavetas_e_porta` | Retirar a condição de elegibilidade da lista JSON, ou reincluir internas no universo. Conferir os dois motivos literais, conta apresentada, ausência de Dar postos e recusa 409 em destino forjado. `app/core/tests/test_supervisao_campo.py:242-290,694` |
| R5-04 — `test_soltar_conserva_as_duas_contas` | Reintroduzir `_desligar_a_vista(...)` e sua chamada antiga após mover os postos. Conferir todas as ligações, períodos e estados de ambas as contas antes e depois. Provar transferência e destino vazio. **Segura o pouso.** `app/core/tests/test_supervisao_campo.py:677-715` |
| R5-05 — `test_desfazer_soltar_rele_campo` | Devolver `ato` sem conferir a elegibilidade da origem, ou substituir a chamada a `motivos_para_receber_postos` no Desfazer por aceitação incondicional. Campo bloqueada no momento de Soltar recebe ato nulo. Bloqueio depois de Soltar produz 409 com **Acesso bloqueado**, sem mudança parcial. `app/core/tests/test_supervisao_campo.py:677-694`, `app/colaboradores/services/estrutura.py:221-244` |
| R5-06 — Fotografia vencida | Retirar a conferência de donos após o ato ou a recusa `_GANHOU_POSTO`. Posto recebido depois da abertura da tela causa recusa e rollback integral. `app/core/tests/test_supervisao_campo.py:751-775` |
| R5-07 — + Supervisor e portas aposentadas | Retornar a URL de busca antiga no + Supervisor ou reintroduzir a rota `supervisao_campo_ligar`. Conferir destino com filtro Campo para superusuário, aviso literal para conta comum e ausência das duas portas aposentadas. `app/core/tests/test_supervisao_campo.py:214-232,789-820`, `app/core/tests/test_smoke_supervisao_campo.py` [nao verificado linha do novo caso] |
| R5-08 — Soltar no navegador | Restaurar `ato = excluido ? null : feito.ato` ou calcular `vistosAtoPagina` com `campos.supervisor` no Soltar. O navegador perde o Desfazer válido. Provar confirmação, cancelamento, destino, atualização, origem bloqueada e posterior releitura. `app/templates/core/partials/_supervisores_script.html:178-202,386-397` |
| R5-09 — `test_historico_identifica_a_conta_de_cada_ato` | Atribuir a todas as linhas o `codigo_conta` da primeira conta da pessoa. Criar trilhas sintéticas das duas espécies em horários conhecidos. Conferir uma pessoa no Histórico e o código correspondente a cada ato no HTML e PDF, inclusive após troca de titular. `app/core/tests/test_painel_campo.py:140-168,264-345` |
| R5-10 — Guarda preservada | Trocar a guarda de edição por `tem_acao(request.user, 'gestao_campo')` ou omitir `@csrf_protect`. Recusar gravação forjada pelo login pessoal que possui Campo e conservar a porta de computador para quem já está autorizado. `app/core/tests/test_supervisao_campo.py:789-820` |

GUARDA:

- O lote 1 entrega unicidade viva por `(colaborador, especie)` e a prova da migration que conserva os postos. O lote 2 prova duas atribuições simultâneas, com uma única vencedora para contas distintas da mesma espécie e possibilidade de coexistência das espécies. A prova do mutante da migration `PostoSupervisor.objects.filter(ativo=True).update(ativo=False)` pertence ao lote 1. R5-02 cobre a mesma propriedade nas portas deste lote. `app/colaboradores/models.py:688-700`, `app/colaboradores/services/estrutura.py:434-455`, `x_2_contrato.md` §10 [nao verificado em execução].
- O lote 2 deve entregar a recusa de liberar ou trocar titular Campo com postos, inclusive com Campo bloqueada. Texto esperado **Esta pessoa ainda tem postos; solte os postos antes de liberar ou trocar a pessoa.** Interna deixa de ser impedida pelos postos. Bloquear Campo conserva postos e ligação. `app/colaboradores/services/estrutura.py:492-518`, `app/core/credenciais.py:428-465`, `x_1_corte.txt:8`
- Desligamento pertence ao lote 2. As duas contas são relidas e bloqueadas na mesma transação, com as exceções existentes de contas protegidas. Falha na segunda trilha reverte o ato inteiro. Preservar a disciplina de travas específica do desligamento. `app/colaboradores/services/desligamento.py:184-195,241,270`, `app/core/credenciais.py:412-426`
- Campo somente nasce por criação autorizada, sem senha utilizável. Conversão de espécie, pessoa de fora, Redefinir, Exigir, Promover, Cobrir e Emprestar Campo permanecem proibidos. O lote 3 responde `gestao_campo` exclusivamente pela ligação Campo ativa dentro de `tem_acao`, preservado o superusuário e sem escrita ou exclusão de permissões. `app/colaboradores/services/contas_setores.py:69,285-301,524`, `app/colaboradores/mixins.py:334`, `x_1_corte.txt:5-7`
- O lote 4 entrega a nota **Só no celular**, o filtro Campo e a exclusão das contas Campo da tabela da virada. As três telas móveis preservam obra, recorte por posto e pouso próprios, depois desta fatia. `app/core/views_contas_setores.py:300-324,404-446`, `app/docs/CORTES.md:3517-3526`, `x_1_corte.txt:9-10`
- Preservar trilha estrita, histórico, últimas atividades, quantidades, ausência de N+1, endereços antigos, filtros, foco, duas cascas e proteção de gaveta aposentada. Conservar as provas de postos, tirada, transferência e Desfazer existentes. `app/core/t

[truncado em 20000 de 24880 caracteres]

## 29/12 01:45 · sessao c7ea390c14b2 · ESCOPO-POR-BASE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 29/12 01:44 · sessao f1615be2d17d · - · - · origem=Ronald (tmux)

Leitura concluída, somente consulta.

- O lote pode retirar integralmente a busca geral, `quem_pode_ser`, `contas_livres`, `_ligar`, os seletores e `_supervisores_pessoas.html`. Preservar `supervisao_campo_lista`, que atende à gaveta de posto. `app/core/views_supervisao_campo.py:118-154`, `app/core/urls.py:57-68`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:221-244`.
- O + Supervisor deve levar a `core:contas_setores?setor=CAMPO`, conservando `app=1`. `app/core/views_contas_setores.py:404-446`, `app/colaboradores/models.py:707`.
- Soltar mantém as contas, usa todos os postos, conserva a conferência de donos e adapta o Desfazer já no JavaScript. Hoje o botão é suprimido incondicionalmente na exclusão e a gaveta fecha mesmo quando a pessoa continua elegível. `app/templates/core/partials/_supervisores_script.html:178-202,386-397`.
- O código da conta deve integrar cada ato sem modificar `ato['conta']` nem `ato['frase']`, consumidos por outros leitores. A mesma apresentação alimenta HTML e PDF. `app/core/atos_de_gestao.py:627-635`, `app/core/views_painel_campo.py:203-206`, `app/core/tests/test_contas_setores_atividades.py:91-92`.
- Dependências externas comunicadas ao responsável incluem `test_chave_contas.py:484`, `test_ligacao_conta.py:766`, `test_contas_setores_catalogo.py:278`, `test_gaveta_do_posto.py:90`, `test_smoke_gaveta_do_posto.py:233`, `test_painel_campo_postos.py:112` e `test_painel_campo_externo.py:45`.

Cabimento efetivo, RED, mutantes e navegador [nao verificado].

## 29/12 01:44 · sessao 783d33097fc2 · - · - · origem=Ronald (tmux)

Conferência concluída. Autoridade do lote 5 permanece nas portas e escritores existentes.

- Quadro, gavetas e destinos consomem a ligação Campo e `motivos_para_receber_postos`. `app/core/views_supervisao_campo.py:69-99,137-145`
- Soltar preserva as contas e verifica os postos ganhos durante a gravação. `app/core/views_supervisao_campo.py:225-246`
- O Desfazer precisa corrigir tanto a resposta condicionada pelo servidor quanto a supressão e identificação dos destinos no JavaScript. `app/templates/core/partials/_supervisores_script.html:178,197-202`
- A ordem vigente é postos por PK, ligações por PK e, nos escritores de conta que as adquirem, contas por PK. `app/colaboradores/services/estrutura.py:212-221,379-403,503-512`
- As dependências de testes externos e as divergências de referências do contrato foram encaminhadas ao agente principal. Nenhum arquivo alterado ou teste executado. [nao verificado em execução] [nao verificado]

## 29/12 01:43 · sessao 9b0c11c75a8c · - · - · origem=Ronald (tmux)

Histórico já agrega as duas espécies por pessoa e período. Preservar `app/core/atos_de_gestao.py:614-619,687-709` e acrescentar `codigo_conta` por ato, obtido em lote de `ContaEquipe.codigo`, com fallback para `User.username`. Preservar `ato['conta']` como PK, consumido por Atividades em `app/core/views_contas_setores.py:387`.

Exibir uma coluna Conta antes da frase no HTML e PDF, em `app/templates/core/partials/_painel_campo_dia.html:24-28` e `app/core/views_painel_campo.py:197-206`. Preservar a última célula, usada pelos smokes em `app/core/tests/test_smoke_supervisao_campo.py:228` e `app/core/tests/test_smoke_painel_campo.py:84`.

RED histórico: duas ligações simultâneas de espécies distintas, um ato sintético por conta, uma linha por pessoa e o código correto no HTML e PDF. Mutante literal: atribuir a todos os atos o código da primeira conta. Preservar os períodos mesmo após troca ou bloqueio, conforme `app/core/tests/test_painel_campo.py:283-299`. Preservar custo independente do número de atos e as nove consultas do parcial, em `app/core/tests/test_painel_campo.py:761-808`.

Dependências externas afetadas foram enviadas ao agente principal, incluindo o selo do lote 1 que chama a busca removida, em `app/colaboradores/tests/test_contas_setores_catalogo.py:278`, e testes de gavetas e CHAVE que dependem da antiga elegibilidade ou da rota de ligação.

Execução, contagem de diff e comportamento em produção [nao verificado].

## 29/12 01:42 · sessao 8668fb0b9780 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 1 linhas de 1, teste 3 de 4 | proximo: Code conferir RED, mutantes e suíte | onde: app/colaboradores/services/contas_setores.py:498

- **D-1:** Desfazer relê o ator antes de consultar a trilha. `app/colaboradores/services/contas_setores.py:498`
- **D-2:** Incluído o Desfazer com o PK do empréstimo, preservando as asserções de recusa e estado. `app/colaboradores/tests/test_contas_setores_quadro.py:393,403,406–408`
- **D-3:** A asserção procura `hx-confirm=`. A busca nos templates não encontrou esse atributo. `app/core/tests/test_contas_setores_tela.py:428`

**RED e mutantes**

- D-2: remover a releitura da linha 498 deve provocar recusa por revisão desatualizada, divergindo da mensagem esperada. `app/colaboradores/services/contas_setores.py:506–507`
- D-3: restaurar `hx-confirm` reproduz a queda x_2. Introduzir `hx-confirm="..."` no formulário do quadro deve derrubar a asserção corrigida. `app/templates/core/config/_contas_setores_setores.html:12`

Diff restrito aos três arquivos autorizados. Sintaxe conferida em memória. RED, mutantes, suíte e página renderizada [não verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/contas_setores.py:496, testemunha=_reler_ator_do_quadro, RED=test_t2_r26 com Desfazer, quem-mais-le=app/core/views_contas_setores.py:524, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:40 · sessao 6eeb8b200ffd · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | botoes 34, conferem 10, em parte 23, nao 1 | A: 21, B: 2, C: 1 | onde: app/ponto/services/veredito_celula.py:522-647

**Há caminhos que permitem gravar uma decisão de ponto errada depois de outro administrador ter resolvido o caso.** Por exemplo, lançar falta num dia cujas batidas já foram regularizadas. `app/ponto/services/veredito_celula.py:622-647`

## 1. Universo conferido

Busca com `rg -n` por `include|<form|<button|formaction|hx-post|fetch|submit`, seguindo os formulários dinâmicos, as inclusões e as respectivas rotas.

- Lista — nenhum botão de escrita. Cobrar todos está previsto na F5. `app/templates/chamados/resolver.html:31-114`, `app/docs/CORTES.md:2968`
- Gaveta — 17 botões de chamados e 3 de HE, agrupando variantes do mesmo formulário. `app/chamados/services/resolver_caso.py:97-370`, `app/chamados/services/resolver_he.py:79-87`
- Calendário e troca de plantão — 14 botões. `app/templates/colaboradores/calendario_partial.html:72-73`, `app/templates/colaboradores/partials/_calendario_grade.html:92-159`, `app/templates/ponto/partials/_veredito_dia.html:15-62`, `_veredito_lote_barra.html:10-13`, `_troca_de_plantao_conferencia.html:8`, `_troca_de_plantao.html:19`
- A confirmação de reenvio repete o formulário original. `app/templates/chamados/partials/_js_resolver.html:611-619`

## 2. Botão por botão

| Nº e botão | View | Escritor | Confere na hora? | Trava | Se já resolvido |
|---|---|---|---|---|---|
| 1. Confirmar resposta/horário, inclusive assim mesmo | `app/chamados/views_resolver.py:417` | `app/chamados/services/validacao.py:584-615,856-889` | Em parte. Confere resposta, mas vitalidade só na disputa fechada. `app/chamados/services/fio.py:992-1016` | Sim | Pode decidir novamente |
| 2. Gravar este horário | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_disputa.py:448-480` | Em parte. Confere resposta, sem exigir pergunta viva. `app/chamados/services/fio.py:1034-1050` | Sim | Pode gravar outra resposta |
| 3. Não aceitar e perguntar de novo | `app/chamados/views_resolver.py:417` | `app/chamados/services/validacao.py:1080-1128` | Em parte. Confere resposta e alguns estados. `app/chamados/services/validacao.py:1038-1081` | Sim | Pode reabrir e cobrar |
| 4. Aceitar a(s) batida(s) | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_chamado.py:275-285` | Sim. Estado e contexto. `app/chamados/services/fio.py:916-930` | Sim | Recusa com aviso |
| 5. Aceitar com advertência | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_chamado.py:245-285` | Sim. `app/chamados/services/fio.py:916-930` | Sim | Recusa com aviso |
| 6. Recusar a batida | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_chamado.py:303-341` | Sim. `app/chamados/services/fio.py:916-930` | Sim | Recusa com aviso |
| 7. Aprovar / Aprovar assim mesmo (ausência) | `app/ponto/views.py:2777` | `app/ponto/services/ausencia.py:1309-1331` | Sim. Ausência aberta. `app/ponto/services/ausencia.py:1148-1152,1260-1291` | Sim | Recusa com aviso |
| 8. Rejeitar (ausência) | `app/ponto/views.py:2885` | `app/ponto/services/ausencia.py:1309-1331` | Sim. `app/ponto/services/ausencia.py:1148-1152` | Sim | Recusa com aviso |
| 9. Aceitar folga | `app/chamados/views.py:471` | `app/escala/services/cadastro_tipo.py:389-405` | **Não.** Usa sugestão antiga. `app/chamados/services/limbo_folgas.py:86-137` | Template | Pode sobrescrever folga |
| 10. Confirmar: o cadastro está errado | `app/chamados/views.py:478` | `app/colaboradores/services/vinculo.py:1156-1184` | Em parte. Vínculo ativo e confirmação anterior. `app/escala/regua_defesa.py:648-675` | Vínculo | Pode suspender cobrança indevidamente |
| 11. Realocar para… | `app/chamados/views.py:499` | `app/colaboradores/services/vinculo.py:206-305` | Em parte. Confere destino e regras do vínculo. `app/escala/regua_defesa.py:283-336` | Sem trava na conferência | Pode trocar vínculo correto |
| 12. Aplicar (proposta) | `app/chamados/views_resolver.py:417` | `app/colaboradores/services/vinculo.py:1082-1089` | Em parte. Recalcula proposta. `app/chamados/services/proposta_no_fio.py:96-154` | Sem trava na conferência | Pode aplicar proposta superada |
| 13. Recusar (proposta) | `app/chamados/views_resolver.py:417` | `app/escala/services/propositor.py:705-720` | Em parte. Recalcula proposta. `app/chamados/services/proposta_no_fio.py:158-179` | Sem trava na conferência | Pode gravar recusa novamente |
| 14. Aprovar a batida (exceção) | `app/chamados/views_resolver.py:398-445` | `app/chamados/services/acoes_chamado.py:76-116` | Sim. Chamado e contexto. `app/chamados/services/acoes_chamado.py:47-54` | Sim | Recusa com aviso |
| 15. Responder e encerrar | `app/chamados/views_resolver.py:417` | `app/chamados/services/fio.py:1121-1165` | Sim. `app/chamados/services/fio.py:1147-1169` | Sim | Recusa com aviso |
| 16. Só responder | `app/chamados/views_resolver.py:417` | `app/chamados/services/fio.py:1121-1165` | Sim. `app/chamados/services/fio.py:1147-1169` | Sim | Recusa com aviso |
| 17. Cobrar | `app/chamados/views_cobrar.py:135` | `app/chamados/views_cobrar.py:106-131` | Em parte. Área, folha e limite diário, mas fila viva só em massa. `app/chamados/views_cobrar.py:70-105` | Sim, até reserva | Pode cobrar novamente |
| 18. Autorizar Xh | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:178-251` | Em parte. Decisão viva, minutos lidos antes da trava. `app/chamados/services/resolver_he.py:149-168` | Sim | Recusa/nada se decidido, pode autorizar pendência extinta |
| 19. Dar ciência neste dia | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:178-251` | Em parte. `app/chamados/services/resolver_he.py:149-168` | Sim | Recusa/nada se decidido, pode gravar ciência obsoleta |
| 20. Dar ciência nos N dias | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:254-294` | Em parte. `app/chamados/services/resolver_he.py:102-139` | Sim, por dia | Pula decididos, pode gravar pendência extinta |
| 21. Inverter tipo (E→S ou S→E) | `app/ponto/views.py:3493` | `app/ponto/registro_batida.py:386` | Em parte. Inverte tipo atual. `app/ponto/services/flip_batida.py:21-37,57-86` | Sim | Pode desfazer a correção |
| 22. Não foi trabalho (retratar) | `app/ponto/views.py:3510` | `app/ponto/registro_batida.py:399-408` | Sim. Relê retratação. `app/ponto/registro_batida.py:351-369` | Sim | Nada |
| 23. Desfazer retratação | `app/ponto/views.py:3522` | `app/ponto/registro_batida.py:337-386` | Em parte. Prazo e autoria antes da trava. `app/ponto/services/retratar_humano.py:200-220` | Só escritor | Pode desfazer outra retratação |
| 24. Tornar dia de trabalho | `app/ponto/views.py:3700` | `app/ponto/portas/celula.py:785-805` | Em parte. Feriado antes da trava, folga dentro. `app/ponto/views.py:3728-3743` | Sim | Recusa se já trabalha, pode editar feriado extinto |
| 25. Validar HH:MM | `app/ponto/views.py:3603-3624` | `app/chamados/services/validacao.py:769-889` | Em parte. Pergunta viva, sem comparar horário exibido. `app/ponto/services/veredito_celula.py:301-348`, `app/templates/ponto/partials/_veredito_dia.html:15-32` | Sim | Recusa/nada se encerrada, pode validar hora diferente |
| 26. Trabalhou no horário da escala | `app/ponto/views.py:3580` | `app/ponto/services/veredito_celula.py:546-619,244-247` | Em parte. Recalcula marcas, sem conferir oferta vigente. `app/ponto/services/veredito_celula.py:522-551` | Sim | Pode gravar novo veredito |
| 27. Não trabalhou (falta) | `app/ponto/views.py:3580` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. `app/ponto/services/veredito_celula.py:522-547` | Sim | Pode lançar falta |
| 28. Justificado | `app/ponto/views.py:3580` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. `app/ponto/services/veredito_celula.py:522-547` | Sim | Pode lançar ausência |
| 29. Trabalharam no horário da escala | `app/ponto/views.py:3635-3641` | `app/ponto/services/veredito_celula.py:546-619,244-247` | Em parte. Mesma porta do avulso | Sim, por dia | Pode gravar novo veredito |
| 30. Faltas | `app/ponto/views.py:3635-3641` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. Mesma porta do avulso | Sim, por dia | Pode lançar falta |
| 31. Justificados | `app/ponto/views.py:3635-3641` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. Mesma porta do avulso | Sim, por dia | Pode lançar ausência |
| 32. Cobrar este dia (pergunta no app) | `app/chamados/views_cobrar.py:419` | `app/chamados/services/cobrar_dia.py:35-60` | Em parte. Rejulga dia, mas separa julgamento e envio | Parcial | Pode informar cobrança inexistente |
| 33. Confirmar a troca | `app/ponto/views_troca_de_plantao.py:92-110` | `app/ponto/portas/celula.py:1310-1375` | Em parte. Confere par, porém recalcula quem cede. `app/ponto/services/troca_de_plantao.py:59-84,123-143` | Sim | Nada se mesma troca, pode trocar em sentido diferente do exibido |
| 34. Desfazer a troca | `app/ponto/views_troca_de_plantao.py:114-132` | `app/ponto/portas/celula.py:1434-1469` | Sim. Identidade da troca e alterações posteriores | Sim | Recusa com aviso |

## 3. Sequências que falham e menor conserto

**A — Decisão ou ponto**

- **1.** A abre resposta contestando a escala. B decide que a pessoa trabalhou, mantendo a disputa aberta por outro dia. A confirma a resposta antiga. Pode gravar folga sobre o dia decidido. Conserto — exigir `pergunta_viva` sob trava antes de validar. `app/chamados/services/fio.py:992-1016`, `app/chamados/services/validacao.py:584-615,813-815`
- **2.** A abre horário respondido. B resolve o dia, mantendo outra pergunta da disputa aberta. A grava outro horário. Pode ficar nova resposta e validação sobre a pergunta encerrada; alteração efetiva de batida [não verificado]. Conserto — exigir pergunta viva em `app/chamados/services/acoes_disputa.py:433-465`.
- **9.** A abre sugestão de folga na segunda. B corrige para terça. A aceita a sugestão antiga e o template volta para segunda. Conserto — conferir chamado e sugestão vigente sob trava do template. `app/chamados/services/limbo_folgas.py:86-137`
- **10.** A abre aviso de cadastro errado. B corrige o vínculo, mantendo o mesmo template. A confirma o aviso antigo. Ficam confiança zero e veto de cobrança. Conserto — revalidar aviso e diagnóstico sob trava. `app/chamados/views.py:478-494`, `app/escala/regua_defesa.py:648-675`
- **11.** A abre destino X sugerido. B corrige o vínculo para Y. A realoca para X. Fica o vínculo X. Conserto — conferir diagnóstico, vínculo e destino sob trava. `app/escala/regua_defesa.py:283-336`
- **12.** A clica Aplicar e o servidor recalcula a proposta. B corrige o vínculo antes da escrita de A. A aplica a proposta superada. Ficam template, âncora e vigência da proposta antiga. Conserto — travar antes de recalcular. `app/chamados/services/proposta_no_fio.py:96-154`, `app/colaboradores/services/vinculo.py:1082-1089`
- **13.** A e B clicam Recusar enquanto a mesma proposta está viva. Ambos passam pela conferência. Ficam duas decisões de recusa sobre a mesma proposta de vínculo; efeito direto no ponto [não verificado]. Conserto — serializar conferência e gravação. `app/chamados/services/proposta_no_fio.py:158-179`, `app/escala/services/propositor.py:705-720`
- **18, 19 e 20.** A inicia o clique com HE pendente. O cron publica retrato corrigido, retirando aquele dia, antes de A adquirir a trava. A autoriza ou dá ciência usando os minutos anteriores. Fica `DecisaoHE` de pendência extinta. Conserto — reler o retrato sob sua trava na ordem existente. **Esta janela já foi expressamente aceita e registrada para depois.** `app/chamados/services/resolver_he.py:102-168`, `app/ponto/services/he_pendente_lavrado.py:225-275`, `app/docs/CORTES.md:2486-2488`
- **21.** A e B veem E→S. B inverte para S. A clica na tela antiga e o servidor inverte S→E. Fica a batida errada novamente. Conserto — enviar e conferir tipo original sob trava. `app/ponto/services/flip_batida.py:57-86`
- **23.** A abre uma retratação. B desfaz e retrata novamente. A clica no Desfazer antigo. A retratação nova é desfeita. Conserto — conferir identidade, prazo e autoria daquela retratação sob trava. `app/ponto/services/retratar_humano.py:200-220`
- **24.** A confirma feriado de folga. Entre a conferência e a trava, B exclui o feriado. A grava dia de trabalho. Conserto — conferir feriado sob trava que serialize sua alteração. `app/ponto/views.py:3728-3743`, `app/ponto/portas/celula.py:753-805`
- **25.** A vê Validar 07:00. O colaborador corrige para 07:15. A clica no botão antigo e valida a resposta nova. Conserto — usar a mesma comparação `resposta_vista` da gaveta. `app/templates/ponto/partials/_veredito_dia.html:15-32`, `app/ponto/services/veredito_celula.py:301-348`
- **26 e 29.** A abre dia incompleto, avulso ou marcado no lote. B completa as marcas. A manda Trabalhou. Mesmo sem marcas faltantes, pode ficar novo veredito humano na célula. Conserto — conferir a oferta atual de Resolver dia dentro da trava. `app/ponto/services/veredito_celula.py:244-247,546-551`
- **27 e 30.** A prepara Falta. B regulariza todas as batidas do dia. A envia a decisão antiga, avulsa ou em lote. Pode ficar ausência do tipo falta aprovada e veredito humano. Conserto — mesma conferência dos números 26 e 29. `app/ponto/services/veredito_celula.py:622-647`, `app/ponto/precedencia.py:589-626`
- **28 e 31.** A prepara Justificado. B regulariza as batidas. A envia a decisão antiga. Pode ficar ausência aprovada e veredito justificado. Conserto — mesma conferência dos números 26 e 29. `app/ponto/services/veredito_celula.py:622-647`
- **33.** A lê quem cede e quem assume em dois dias. B altera as quatro células por outra porta, invertendo os papéis. A confirma a frase antiga. Se as demais guardas permitirem, grava-se a troca no sentido oposto ao que A confirmou. Conserto — conferir os quatro estados exibidos sob trava. `app/ponto/services/troca_de_plantao.py:59-84,123-143`

**B — Cobrança indevida**

- **3.** A abre resposta. B resolve o dia, deixando outra pergunta da disputa aberta. A recusa a resposta antiga. Pode ficar a reabertura e sair nova cobrança. Conserto — exigir pergunta viva sob trava antes da recusa. `app/chamados/services/validacao.py:1038-1128`
- **17.** A abre gaveta aguardando resposta. O colaborador responde. A clica Cobrar, ainda sem cobrança registrada naquele dia. Pode sair push e ficar ocorrência de cobrança. Conserto — aplicar a conferência de fila viva também no individual, antes da reserva. `app/chamados/views_cobrar.py:70-131`

**C — Mensagem na tela**

- **32.** A abre Cobrar este dia. O colaborador responde. A clica e o histórico da pergunta pode produzir mensagem de dia cobrado sem novo envio. Conserto — distinguir pergunta já respondida de envio novo. Possível cobrança concorrente entre cartório e fábrica [não verificado]. `app/chamados/services/cobrar_dia.py:35-60`, `app/chamados/services/pergunta_no_app.py:49-82,274-290`

Ocorrência efetiva desses cenários em produção, quantidade de pessoas afetadas e impacto financeiro [não verificado]. A contagem acima é de botões da cópia, com cada botão classificado pelo efeito encontrado.

_8217 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
