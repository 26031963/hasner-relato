# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 02:24** · publicado em **28/12/2026 02:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 02:24 · sessao 4ff38e5bba6a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | commit ae495a58908e5a7febc3fe56c7cb5ec8889f7652 | proximo: Ronald (teto da volta atingido) | onde: app/templates/chamados/painel_gestao.html:410

**Bloqueios pelo PRINCIPIO do 7b — CLAUDE.md:166-172**

1. **Espera sem prazo.** Trocar a empresa e perder a comunicação sem receber erro nem cancelamento deixa o pedido no `Set` indefinidamente. O HTMX usa `timeout:0`, e a Central não estabelece prazo. V2 simula manualmente o evento `timeout`, escondendo essa ausência. V2 exigindo prazo efetivo no transporte falharia. `app/templates/chamados/painel_gestao.html:410-437`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/core/tests/test_setas_voltar_origem.py:180-191`.

2. **O caso de origem ainda admite a empresa anterior.** Acender Cobrar na empresa A, selecionar B, receber primeiro a resposta de B e depois a de A. O último parcial restaura A, embora o seletor continue em B. Resolver libera e abre A. O endereço acompanha corretamente o parcial efetivo, mas o caso de origem permanece descumprido. V1 com a ordem das respostas invertida falharia. `app/templates/chamados/painel_gestao.html:188-190,393-423,519-541`, `app/core/tests/test_setas_voltar_origem.py:165-178`, `app/docs/CORTES.md:2932`.

3. **Abrir em outra aba pelo menu nativo contorna a espera.** Acender Cobrar, antes da resposta abrir o menu de contexto da pílula e escolher outra aba. O `href` anterior continua disponível e os únicos eventos interceptados são `click` e `auxclick`. V1 estendido à abertura pelo menu nativo falharia. Reprodução no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:256,410-446`, `app/core/tests/test_setas_voltar_origem.py:124-130,165-178`.

**Os três bloqueios anteriores**

- **1 — Cura parcial.** Clique comum durante pedidos em voo é recusado. Permanecem os três caminhos acima. `app/templates/chamados/painel_gestao.html:410-445`.
- **2 — Curado na origem.** Receber parcial sem marcador preserva o endereço e permite atualizar contador e aviso. V4 cobre essa sequência. Login completo no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:393-396,449-483`, `app/core/tests/test_setas_voltar_origem.py:206-214`.
- **3 — Curado na origem.** Cancelar a navegação e clicar novamente funciona, pois somente pedidos da lista desabilitam o link. V5 cobre a sequência. `app/templates/chamados/painel_gestao.html:411-446`, `app/core/tests/test_setas_voltar_origem.py:216-224`.

**Demais caminhos**

- **Término:** erro, cancelamento, timeout quando emitido e 500 liberam o pedido. Em 204, HTMX conserva a lista e emite `afterRequest`. A origem removida recebe o tratamento local. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/templates/chamados/painel_gestao.html:420-437`.
- **Voltar pelo navegador:** `pageshow` restaura o texto conforme os pedidos restantes. Restauração real com pedido pendente [nao verificado]. `app/templates/chamados/painel_gestao.html:446`.
- **Filtros:** pílula, empresa, praça, urgência, busca, pessoa e paginação convergem no parcial efetivo. `app/templates/chamados/painel_gestao.html:144-201,519-541,749-781`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:4-17`.
- **Sem pedido:** alterações locais de apresentação conservam o recorte efetivo. Atualização do endereço também ocorre em `aplicarFiltros`. `app/templates/chamados/painel_gestao.html:449-483,595-622`.
- **Ctrl, botão do meio e Enter:** o bloqueio precede a verificação dos modificadores e vale para `click` e `auxclick`. Execução real por teclado [nao verificado]. `app/templates/chamados/painel_gestao.html:438-445`.
- **Permissões:** predicado compartilhado entre a Central e a Resolver. Sem link, o registro dos eventos termina imediatamente. A quebra de linha da faixa também beneficia esses usuários. `app/chamados/views.py:47-54,852-857`, `app/chamados/views_resolver.py:40-43`, `app/templates/chamados/painel_gestao.html:205,253-260,407-408`.
- **Cascas:** Central continua em `base.html`. Resolver conserva `base_tpl`, e ambas as cascas carregam HTMX 1.9.10. `app/templates/chamados/painel_gestao.html:1`, `app/templates/chamados/resolver.html:1`, `app/templates/base.html:19`, `app/templates/base_app.html:19`.
- **Celular:** faixa com quebra de linha e largura máxima. V6 mede excesso horizontal a 390 px. Visibilidade individual dos botões e sobreposição vertical [nao verificado]. `app/templates/chamados/painel_gestao.html:142,205,271`, `app/core/tests/test_setas_voltar_origem.py:226-236`.

**Fila**

1. Dono Central/UI — paginação preexistente perde `colab_id`, modo e pode truncar busca com `&`. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.
2. Dono Central/UI — os caminhos antigos de `refresh` da lista apontam para wrapper sem `hx-get`. `app/templates/chamados/partials/_lista_chamados.html:135-137,170`, `app/templates/chamados/painel_gestao.html:272`.

**RED e escopo**

- V1–V5 têm quedas coerentes na BASE pelos motivos declarados no pedido. V6 mede largura, mas não testa todos os estados da faixa. `app/core/tests/test_setas_voltar_origem.py:165-236`.
- O transporte falso injeta os términos, omite cabeçalhos e entrega as respostas de V1 em ordem fixa. Essas limitações deixam escapar os bloqueios identificados. `app/core/tests/test_setas_voltar_origem.py:132-146,172-174`.
- Docstring corrigida. L2 e L3 mantêm a conferência da ida e da volta. `app/chamados/tests/test_resolver.py:125`, `app/core/tests/test_setas_voltar_origem.py:238-267`.
- Os 14 defeitos e a passagem do código certo na pista são dados recebidos. Execução independente e identidade Git da cópia [nao verificado].

## 28/12 02:24 · sessao 595851e2ac5a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 6 | fila 5 | commit 8af092ee400f28c9513ca0571c6d62b5d15af4d4 | proximo: voltar ao Ronald | onde: app/core/views_usuarios.py:96

## Bloqueios

1. **Escalada em dois passos.** C redefine a senha de T pela ficha da equipe, depois S promove T. A promoção grava somente `is_superuser`. A senha conhecida por C continua válida, permitindo acesso como superusuário. `app/core/credenciais.py:227-235`, `app/core/views_usuarios.py:96-97`, `app/api/login_helpers.py:145-158`. RED faltante: encadear RED59, RED10 e login, exigindo recusa da credencial anterior.

2. **Exclusão indireta de setor pelo Django Admin.** C com `delete_empresa` exclui empresa sem postos nem colaboradores, mas com setor e membros. A exclusão em cascata alcança Setor, cujo sinal elimina Group e seus vínculos. `app/colaboradores/admin.py:7-19`, `app/colaboradores/models.py:604-607`, `app/colaboradores/signals.py:32-43`. RED faltante: POST em `admin:colaboradores_empresa_delete`, exigindo preservação integral do setor e dos vínculos.

3. **Despareamento de superusuário pelo Django Admin.** C com permissão nativa de dispositivo pode alterar ou excluir aparelho vinculado a U. A proteção do reset de onboarding não alcança essa porta. `app/colaboradores/admin.py:74-97`, `app/core/credenciais.py:189-223`. RED faltante: estender RED19 aos POSTs individuais e em massa de `DeviceColaboradorAdmin`.

4. **Desligamento agendado interrompe o processamento comum.** S agenda desligamento de U, seguido de outro colaborador comum. Na data, o cron passa `user=None`, recebe `ContaProtegida` e interrompe o lote antes do próximo colaborador. `app/colaboradores/services/desligamento.py:174-186`, `app/core/credenciais.py:53-59`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:38-58`. RED22 de agendamento termina antes da efetivação (`app/core/tests/test_chave_contas.py:250`).

5. **CPF antigo regravado silenciosamente.** C inicia transferência de posto de colaborador ligado a U. S altera seu CPF e sincroniza o login. C prossegue com o objeto carregado anteriormente. `salvar_inteiro` restaura o CPF antigo, deixando cadastro e login divergentes. `app/colaboradores/views.py:1601-1606,1634-1662`, `app/colaboradores/services/colaborador.py:159-166`. RED faltante: variante concorrente do RED53 pelas duas portas reais.

6. **Inversão de travas no Admin.** O DELETE de usuário vinculado trava User primeiro e precisa atualizar `Colaborador.usuario` por `SET_NULL`. O desligamento concorrente trava Colaborador primeiro e espera User. Há ciclo possível. `app/core/admin.py:136-138,167-180`, `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:160-186`. RED faltante: exclusão administrativa concorrente com desligamento comum. Execução do deadlock [nao verificado].

## Conferência dos demais pontos

- As portas diretas de setor, quadro, criação da equipe e perfil receberam a chave. `app/core/views_usuarios.py:215,266,287,386`, `app/core/views_quadro.py:22`, `app/core/credenciais.py:168`.
- A exclusão do supervisor **relê a promoção sob trava**, depois da tentativa de mover postos. A recusa desfaz a transação externa, inclusive as alterações e a trilha dos postos. `app/core/views_supervisao_campo.py:232-264`, `app/colaboradores/services/estrutura.py:241-245,447-459`.
- A ordem posto → ligação → conta e o `FOR NO KEY UPDATE` estão presentes. O teste cobra a ordem ligação → conta. `app/colaboradores/services/estrutura.py:211-220,386,399,447-456`, `app/colaboradores/tests/test_ligacao_conta.py:153-163`.
- Nas portas de senha própria, web e ambos os kernels da API exigem senha atual. Recuperação por e-mail [nao verificado]. `app/core/views.py:286-300`, `app/api/views.py:2880-2916`, `app/api/views_core.py:1203-1239`.
- As contraprovas de leitura, senha, acesso, desligamento imediato, reativação e onboarding comuns continuam com ator comum. `app/core/tests/test_chave_contas.py:527-583,618-635`.
- O preparo superusuário deslocou parte da cobertura dos smokes, mas permanecem provas explícitas de ligação comum e releitura das permissões. `app/core/tests/test_smoke_supervisao_campo.py:1552-1568`, `app/core/tests/test_chave_contas.py:658-673`.

## Fila

1. **Gestão de campo:** antecipar a prova concorrente do RED28. A promoção entre a conferência inicial e a movimentação ainda permite tentar escrever postos, embora a transação seja desfeita. `app/core/views_supervisao_campo.py:232-264`, `app/core/tests/test_chave_contas.py:296-309`.
2. **Cadastro/UI:** a gaveta ainda oferece Reativar para colaborador desligado ligado a U. `app/templates/colaboradores/partials/painel_colaborador.html:163-169`.
3. **Contas/auditoria:** recusas sem trilha específica, edição de dados sem antes/depois e escritas administrativas por escritor distinto. `app/core/credenciais.py:57-58`, `app/core/views_usuarios.py:364`, `app/core/admin.py:157-173`.
4. **Infraestrutura:** seguem escritores de privilégio por comandos e criação direta de sessão pelo crawler. Acesso de conta comum a essas portas [nao verificado]. `app/core/management/commands/setup_grupos.py:16`, `app/core/management/commands/garantir_user_sistema.py:38`, `app/core/management/commands/health_crawl.py:78-99`.
5. **Testes:** RED57/58 repete os GETs já cobrados no RED56. Há oito linhas dispensáveis. O excesso total de 17 linhas e a mordida na BASE permanecem [nao verificado]. `app/core/tests/test_chave_contas.py:464-486,527-534`.

Identidade Git da cópia, matriz real das 27 contas e resultados de execução [nao verificado].

## 28/12 02:22 · sessao c3b95ef53806 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: verde | mesma classe: sim | decisao: reduzir | itens na volta 2: 2 | perguntas de lei: 0 | proximo: pedido fechado da ultima volta | onde: app/chamados/services/resolver_lavrado.py:130

## 1. Mesma classe?

- **B1 — sim.** x_1: “Duas abas podem perder a indicação de leitura viva.” x_2: “A última gravação da sessão pode eliminar a marca de S1.” O novo login é outra manifestação da perda dessa proteção. `app/chamados/services/resolver_lavrado.py:35–63,130–139`.
- **B4 — sim.** x_1: “S1 pode tomar empresa A e esperar B, enquanto S2 [...] toma B e espera A.” x_2: “O universo das empresas pode mudar entre a consulta e a propagação.” Continua sendo inversão de travas. `app/chamados/services/limbo_folgas.py:96–115`.
- O gatilho por classe dispara mesmo com redução da quantidade de bloqueios. `CLAUDE.md:221–234`.

## 2. Quanto afeta?

Números da sonda fornecida, sem conferência independente [nao verificado].

| Medida | Quantidade |
|---|---:|
| Modelos de escala com vínculo | 314 de 409 |
| Modelos em múltiplas empresas, qualquer vínculo | 52 |
| Modelos em múltiplas empresas, vínculo ativo | 29 |
| Edições de modelo em julho e agosto | 9 e 10 |
| Aceites de folga em agosto | 3 |
| Aceites em modelos multiempresa | 0 |
| Chamados de folga vivos | 101 |
| Com sugestão pronta | 25 |
| Em modelo multiempresa | 3 |
| Contas de gestão que entraram em 30 dias | 17 |
| Entradas dessas contas | 291 |
| Duas entradas da mesma conta em até 10 minutos | 7 |

- Sete entradas próximas são oportunidades de exposição ao B1. Três chamados são candidatos ao B4 multiempresa. Quantidade de colaboradores efetivamente afetados, minutos por competência e ocorrências concretas dos defeitos [nao verificado].
- B1, duas abas: quatro operações SQL precisam falhar para a decisão desprotegida, contando dois INSERTs, invalidação e auditoria. Se ambas as decisões percorrem as três tentativas, são pelo menos sete operações falhas no conjunto. `app/chamados/services/lista_resolver_lavrada.py:323–340,378–401`.
- B1, novo login: três operações falhas bastam, com auditoria bem-sucedida. `app/chamados/services/resolver_lavrado.py:130–139`.
- As operações podem compartilhar uma causa. Uma restrição de escrita nas tabelas de aviso e auditoria permite falhas SQL recuperáveis por savepoints e confirmação do ato. Ocorrência dessa condição em produção [nao verificado]. `app/core/observ.py:129–154`, `app/chamados/tests/test_avisos_resolver.py:49–96`.
- A exposição medida recomenda redução. A regra preserva os bloqueios obrigatórios, inclusive com impacto inferior a dez colaboradores. `CLAUDE.md:250–253`.

## 3. Bloqueia pelo princípio do 7b?

| Sequência | Resultado para a pessoa | Julgamento |
|---|---|---|
| B1, duas abas e auditoria falha | Sucesso no ato, seguido do reaparecimento do chamado na lista preparada. | **Bloqueia.** `lista_resolver_lavrada.py:323–340`, `resolver_lavrado.py:35–63` |
| B1, novo login | A decisão está gravada, mas a nova sessão apresenta a lista antiga. | **Bloqueia.** `app/core/signals.py:47–53`, `resolver_lavrado.py:130–139` |
| B4, transferência | Espera cruzada, com possibilidade de erro técnico durante a propagação. | **Bloqueia.** `limbo_folgas.py:96–115`, `app/escala/services/cadastro_tipo.py:440–469` |
| B4, vínculo novo | Espera entre a Empresa e a trava forte do modelo exigida pela FK. | **Bloqueia.** `limbo_folgas.py:96–107`, `app/escala/tests/test_cadastro_tipo_service.py:172–182` |

- **Duração B1:** até a integral que enxergue a decisão ou a rejeição da fotografia com idade superior a 25 minutos. O relógio dispara a cada dez minutos. Prazo efetivo [nao verificado]. `app/config/crons.py:431–432`, `app/chamados/services/resolver_lavrado.py:20–27`.
- B1 mostra informação desatualizada com aparência de atualização. Dinheiro incorreto, alteração de exportada ou perda irreversível pela sequência de leitura [nao verificado]. `app/chamados/views_resolver.py:263–268`, `app/templates/chamados/resolver.html:27–30`.
- **Deadlock:** PostgreSQL escolhe uma vítima e devolve SQLSTATE `40P01`. A outra transação pode prosseguir. A espera efetiva [nao verificado].
- Se a exceção escapar do atomic exterior do Aceitar folga, suas escritas são revertidas. Atualmente não existe tratamento específico de `40P01` nessa porta, podendo resultar em erro HTTP. `app/chamados/services/limbo_folgas.py:95–124`, `app/chamados/views.py:464–467`.
- **Atenção:** há captura abrangente de exceções na regeneração histórica. Um deadlock recuperado por savepoint pode ser engolido, permitindo prosseguir com propagação incompleta. A garantia de ausência de gravação parcial exige RED específico. `app/escala/services/cadastro_tipo.py:431–444`, `app/ponto/portas/celula.py:122–139,274–301`.
- As guardas de competência exportada existem. Dinheiro incorreto efetivamente gravado por essas sequências [nao verificado]. `app/ponto/portas/celula.py:255–258,358`.
- **Main:** a espera cruzada entre empresas já era possível pelo atomic interno de `salvar_tipo`. A trava forte explícita do Aceitar folga acrescentou o caminho pela FK. Comparação independente com a árvore da main [nao verificado]. `app/escala/services/cadastro_tipo.py:388–396,455–469`, `app/chamados/services/limbo_folgas.py:96`.
- **Aval (4): descumprido nos dois B1.** B4 também o descumpre se houver confirmação parcial ou confirmação sem o aviso correspondente. Uma recusa íntegra e explícita cabe no aval. `app/docs/CORTES.md:2851`, `CLAUDE.md:166–172`.

## 4. Menor cura

### B1

Contagem proposta de linhas adicionadas e removidas, incluindo ajustes de assinatura. Diff efetivo [nao verificado].

| Alternativa | Entram | Saem | Resultado |
|---|---:|---:|---|
| A. Consultar falha pendente da conta | 1 | 3 | Cura novo login. |
| B. Consultar qualquer falha pendente, retirar marca e chave da sessão | 16 | 51 | Cura a dependência de sessão enquanto existir ocorrência durável. |

`app/chamados/services/resolver_lavrado.py:30–63,122–141`, `app/chamados/services/lista_resolver_lavrada.py:19,323–345`, `app/chamados/views_resolver.py:263–264`.

- A conserva a corrida quando a auditoria de emergência falha. B isoladamente perde inclusive a proteção de uma única aba nessa condição. `app/core/observ.py:138–154`, `app/chamados/services/lista_resolver_lavrada.py:329–340`.
- **Redução escolhida: B com proteção de emergência independente da sessão autenticada.** Reutilizar o armazenamento de sessões já existente para uma ocorrência de emergência por UUID, exclusivamente quando a auditoria falhar. A integral recolhe e baixa somente as ocorrências fotografadas. Eliminar o dicionário concorrente e o HMAC. Viabilidade e contagem final desse desenho [nao verificado]. `app/config/settings/base.py:143`, `app/chamados/services/lista_resolver_lavrada.py:452–478`.
- A proteção precisa sobreviver à invalidação das sessões de login. Se essa prova falhar, permanece bloqueio do item (4). `app/core/views.py:29–42`, `app/docs/CORTES.md:2851`.
- B2 conserva a releitura da HE pela autoridade atual. Os testes de concorrência e baixa por UUID continuam obrigatórios. Os testes que inspecionam o dicionário de sessão passam a verificar a ausência dos casos decididos e o retorno à tabela após a integral. `app/chamados/services/resolver_lavrado.py:66–75`, `app/chamados/tests/test_resolver_lavrado.py:416–497,719–733`.

### B4

| Alternativa | Julgamento |
|---|---|
| A. Travar e reconferir empresas | Exige estabilizar também colaboradores e vínculos. A igualdade numa releitura ainda permite mudança posterior. `app/colaboradores/services/colaborador.py:72–95`. |
| B. Retirar atomic exterior | Conserva a espera cruzada herdada. Emitir aviso junto de cada vínculo exigiria alcançar a propagação interna de `salvar_tipo`. `app/escala/services/cadastro_tipo.py:388–484`. |
| C. Recusa explícita por deadlock | Cabe no aval, desde que assegure rollback integral do ato da Resolver. `app/docs/CORTES.md:2851,2858`. |

**Escolho C.** Capturar exclusivamente SQLSTATE `40P01` em `limbo_folgas.py`, incluindo sua eventual captura interna pela regeneração, assegurar a reversão do atomic exterior e devolver “Tente novamente. Nada foi gravado.” Uma captura exterior isolada é insuficiente. `app/escala/services/cadastro_tipo.py:440–444`, `app/chamados/services/limbo_folgas.py:95–124`.

Se a vítima for o editor legado e sua regeneração engolir o erro, a integralidade desse outro ato permanece pendente de prova. `app/escala/services/cadastro_tipo.py:440–444`.

## 5. Lista fechada da volta 2

| Item | Arquivos | RED obrigatório | Teto produto/teste | [nao verificado]
|---|---|---|---:|
| B1 | `lista_resolver_lavrada.py:323`, `resolver_lavrado.py:35,130`, `views_resolver.py:263` | Duas abas, integral intermediária, falha SQL também na auditoria e novo login. Ato persistido, ausência do caso decidido, retorno à tabela somente após confirmação. `test_resolver_lavrado.py:440` | 40/100 |
| B4 | `limbo_folgas.py:95` | Transferência e vínculo concorrentes, deadlock escapado e engolido, recusa íntegra, repetição bem-sucedida. `test_resolver_decide.py:1634` | 20/100 |

**Teto proposto: 60 linhas adicionadas de produto e 200 de teste.** Contagem efetiva e execução [nao verificado]. [nao verificado]

- Preservar as provas B2, B3, rollback, exportada, paridade e desempenho. Uma volta restante, exclusivamente em `chamados/`, sem migration. `app/docs/CORTES.md:2854–2859`.
- Se qualquer bloqueio obrigatório sobreviver, encerrar sem pouso. `CLAUDE.md:277–281`. [nao verificado]
- Registrar no RELATO: `DECIDIDO PELA LEI CLAUDE.md, PARADA 3 e ENTRADA-DE-OBRA (5): reduzir | contestavel`, com números, alternativas e reversão. `CLAUDE.md:230–236`.
- Registrar a fila da linha secundária faltante no ESMERIL e atualizar o estado da F4. `app/chamados/tests/test_resolver_lavrado.py:660–670`, `app/docs/BACKLOG.md:3062`.

## 6. Perguntas de lei

**0.** A decisão está respondida pelo princípio, pelo teto e pelo aval específico. `CLAUDE.md:166–182,230–253`, `app/docs/CORTES.md:2851–2859`.

Somente leitura. Identidade independente do HEAD e execução das provas [nao verificado]. Uma janela de leitura excedeu o limite solicitado de aproximadamente 120 linhas.

## 28/12 02:22 · sessao aa8a3f00620d · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | procedem 11 de 11 | bloqueiam 10 | conserto 110 linhas de produto, 125 de teste [nao verificado] | proximo: construtor da volta 1, C5 fica na fila do deploy | onde: app/chamados/views_resolver.py:294

## 1. Julgamento dos bloqueios

A cópia não contém metadados Git acessíveis. A comparação exata com `3935de20b` e a execução dos REDs ficam [nao verificado]. A coluna Central distingue a herança indicada pelos anexos e pelas portas legadas presentes na cópia.

| Bloqueio | Julgamento | Central anterior e origem |
|---|---|---|
| V1 | **PROCEDE** | Central já aceita referências diretamente no POST. A obra criou a oferta assinada sem distinguir confirmação. `app/chamados/views_cobrar.py:426-468`; `app/chamados/views_resolver.py:260-309`. |
| V2 | **PROCEDE** | Central não exige identidade assinada. A omissão da data na nova identidade é da obra. `app/chamados/services/validacao.py:1212-1217`. |
| V3 | **PROCEDE** | O desacordo entre a lista lavrada e a nova âncora é da porta de marcação da Resolver. `app/chamados/views_resolver.py:266-284`. |
| V4 | **PROCEDE** | Central usa o executor sem `confirmados`; a impossibilidade de selecionar ambas as metades pela linha da Resolver nasceu nesta obra. `app/chamados/views_cobrar.py:466`; `app/chamados/services/validacao.py:1342-1350`. |
| V5 | **PROCEDE** | Central já tem o mesmo desenho de trilha após o retorno do executor. `app/chamados/views_cobrar.py:458-468`. |
| C1 | **PROCEDE** | A confirmação pelo novo envelope reduz o universo da partição. `app/chamados/views_cobrar.py:146-156,194`. |
| C2 | **PROCEDE** | A substituição dos filtros pelos IDs está no novo envelope. `app/chamados/views_cobrar.py:146-154`. |
| C3 | **PROCEDE** | O envelope introduzido pela obra pode ser reaproveitado em outro dia. `app/chamados/views_cobrar.py:79-92,194`. |
| C4 | **PROCEDE** | Os envelopes novos identificam o usuário pelo PK, sem schema. `app/chamados/views_resolver.py:327-330`; `app/chamados/views_cobrar.py:146-150`. |
| C5 | **PROCEDE MAS NAO BLOQUEIA** | Janela herdada do HUP do deploy e da cobrança anterior sem reserva, conforme x_3. `bin/deploy.sh:302-305,330-338`. |
| C6 | **PROCEDE** | O sumário coletivo obrigatório da obra pode faltar após envios consumados. `app/chamados/views_cobrar.py:175-196`. |

Nenhum dos 11 achados está inteiramente curado na cópia. V1–V5 e C1–C4/C6 atingem a entrega obrigatória dos itens 2, 3 e 6 do corte. `app/docs/CORTES.md:2933-2937`; `CLAUDE.md:166-171`.

### Sequências pelas portas de produção

- **V1.** GET `marcar=1` → formulário de prévia → POST direto em `resolver_validar` → executor. Sem JS, esse formulário envia para o escritor. Há formulários nativos na casa, inclusive login, com processamento do POST no servidor. O defeito é a autorização concedida pelo envelope da oferta, inclusive para uma referência elegível omitida da confirmação. `app/templates/chamados/resolver.html:89-110`; `app/chamados/views_resolver.py:297-309`; `app/templates/login.html:131-147`; `app/core/views.py:45-79`.
- **V2.** Marcar → prévia → `rechavear_data_evento` → confirmar envelope anterior. A identidade compara disputa, âncora, colaborador, instante e resposta, omitindo a data utilizada pelo plantio. `app/chamados/services/fio.py:1650-1721`; `app/chamados/services/validacao.py:1212-1217,1251-1253`; `app/chamados/services/materializacao.py:627,702`.
- **V3.** Lavrar → `reapontar_resolvedora` → GET de marcação sobre a lavra antiga → confirmar. A identidade passa a conter a âncora corrente sem verificar se coincide com o chamado da linha. `app/chamados/services/fio.py:1588-1598`; `app/chamados/services/resolver_lavrado.py:115-145`; `app/chamados/views_resolver.py:273-283`.
- **V4.** Duas metades A → uma pessoa na lista → uma referência marcável → servidor exige a irmã na confirmação. A autoridade já existe em `par_do_intervalo`; falta transportar o par na prévia. `app/chamados/services/resolver.py:198-204`; `app/templates/chamados/resolver.html:110`; `app/chamados/services/materializacao.py:198-265`; `app/chamados/services/validacao.py:1342-1350`.
- **V5.** Confirmar duas respostas → primeira transação concluída → segunda levanta exceção → não chega ao registrador coletivo. O teste existente demonstra a fronteira de rollback por item. `app/chamados/services/validacao.py:1320-1394`; `app/chamados/views_resolver.py:309-311`; `app/chamados/tests/test_a27_recusa_com_dono.py:441-473`.
- **C1.** Prévia com pai e destino vivos → envelope conserva apenas IDs Cobrar → confirmação reparte novamente → crédito do destino ausente pode cair no pai. `app/chamados/views_cobrar.py:152-156,194`; `app/chamados/services/raiox.py:178-187`; `app/chamados/services/disputa_emissao.py:434-479`.
- **C2.** Prévia por praça ou posto → transferência pela porta de cadastro → POST anterior. A seleção por ID sobrevive à mudança do filtro. A interseção por pessoa já existe, mas a segunda seleção está incompleta. `app/colaboradores/views.py:399-436`; `app/chamados/views_cobrar.py:146-154,175-181`.
- **C3.** Prévia → envio → reenvio no dia seguinte. A reserva consulta o novo dia e o envelope continua aceito. `app/chamados/views_cobrar.py:79-92,146-150,172,194`.
- **C4.** Prévia no schema A → autenticação no B com PK coincidente → confirmação anterior. A chave é global e a comparação é pelo PK. A casa já incorpora schema e usuário à identidade do ETag da Central, forma reaproveitável no envelope. `app/config/settings/base.py:7`; `app/config/settings/saas.py:67-74`; `app/chamados/views.py:961-962`; `app/chamados/services/painel.py:79-93`.
- **C6.** Primeira cobrança conclui → segunda reserva → falha na gravação do desfecho → exceção interrompe o laço → sumário ausente. `app/chamados/views_cobrar.py:59-117,175-196`.

### C5 — destino separado

O HUP permite terminar requisições antigas enquanto workers novos importam a árvore publicada. A janela vale para as portas atendidas por esses workers. `bin/deploy.sh:302-305,330-338`.

Segundo x_3, a Central anterior podia cobrar duas vezes pela consulta concorrente à ausência da nota, inclusive com dois cliques. A obra introduziu a reserva antes do push e curou a concorrência entre executores novos. `app/chamados/views_cobrar.py:59-94`; `app/chamados/tests/test_resolver_cobrar_massa.py:260-267`. A corrida contra o código antigo durante a recarga permanece [nao verificado] por execução.

A janela é de publicação de versões, com destino na fila do deploy pelo PRINCIPIO. A cura exigiria compatibilidade de publicação entre versões. `CLAUDE.md:166-178`; `bin/deploy.sh:302-338`. **Zero linhas nesta volta.**

## 2. Curas, na ordem MENOS-E-MAIS

Os trechos novos abaixo são propostas literais para o construtor, com integração e contagem de diff [nao verificado].

### Cura A — uma confirmação para C1, C2, C3 e C4

**Hoje**, `app/chamados/views_cobrar.py:146-156,194`:

```python
usuario, recorte, confirmados = signing.loads(envelope, salt=SALT_COBRANCA)
# ...
ids = [cid for cid, verbo in part['mapa'].items() if verbo == 'cobrar']
# envelope:
[request.user.pk, ids, destinatarios]
```

**Novo:** incorporar os filtros efetivos, o dia, o schema e a origem ao envelope. Conservar o universo necessário à partição e restringir os candidatos depois dela.

```python
usuario, cliente, dia_previa, origem, filtros, recorte, confirmados = signing.loads(
    envelope, salt=SALT_COBRANCA)
if (usuario, cliente, dia_previa, origem) != (
        request.user.pk, schema, hoje.isoformat(), da_resolver):
    return JsonResponse({'ok': False, 'erros': ['Abra a prévia novamente.']}, status=403)
```

Envelope novo:

```python
[request.user.pk, schema, hoje.isoformat(), da_resolver, filtros, ids, destinatarios]
```

Central reconstrói `montar_qs_filtrado(*filtros)`; Resolver usa os vivos das pessoas do recorte assinado para a partição. Em ambas:

```python
if recorte is not None:
    alvos = set(recorte)
    ids = [cid for cid in ids if cid in alvos]
```

Para os filtros da Resolver, reutilizar os leitores existentes:

```python
def _ids_no_recorte(ids, filtros):
    entradas, empresa, motivo = filtros
    casos = resolver.casos_de_chamado(dict.fromkeys(ids, resolver.COBRAR))
    resolver._com_dia(casos)
    return {c['chamado'].pk for c in resolver.do_quadro(
        resolver.no_recorte(casos, entradas, empresa), resolver.COBRAR, motivo)}
```

`app/chamados/services/resolver.py:56-61,86-105`; `app/chamados/services/painel.py:96-132`.

Na entrada `app/chamados/views_resolver.py:327-334,355-358`, assinar e conferir também `getattr(connection, 'schema_name', '')` e `[dados['entradas'], empresa, motivo]`. A origem permanece distinta. Preservar o POST legado da Central.

Em `app/chamados/views_cobrar.py:65-80`, reconferir o filtro da Resolver e o dia sob a trava já existente:

```python
if filtros_resolver is not None and not _ids_no_recorte([ch.pk], filtros_resolver):
    return 'fora_da_fila', 'O chamado saiu do recorte.'
if dia_previa is not None and dia_previa != hoje.isoformat():
    return 'fora_da_previa', 'Abra a prévia novamente.'
```

Preservar `pessoa not in confirmados` de `app/chamados/views_cobrar.py:178`. No fallback vivo, conservar `cobraveis` da mesma forma que a leitura lavrada. `app/chamados/services/resolver.py:172-185`; `app/chamados/services/resolver_lavrado.py:170`.

**Leitores/escritores e risco:** Central, Resolver, nota e reserva diária conservam as portas atuais. Pode aumentar a leitura no clique de prévia/confirmação, especialmente a resolução dos dias. Não chamar a fila inteira nem acrescentar juiz à abertura. `app/templates/chamados/painel_gestao.html:65-78`; `app/chamados/views_cobrar.py:34-118`; `app/chamados/services/resolver.py:86-100`.

| RED pela porta | Defeito literal a plantar |
|---|---|
| C1. Fixture de crédito no destino, prévia anuncia Ana e confirmação envia uma. `self.assertEqual(enviado['enviados'], 1)` | `qs = qs.filter(pk__in=recorte)` antes de `particionar_verbos`. |
| C2. Prévia Central por praça e Resolver por posto; transferir pela porta; ambos os envios com `self.assertEqual(r['enviados'], 0)` e `push.assert_not_called()` | `filtros = ['', '', '', '', '']` na Central; retirar `_ids_no_recorte` na Resolver. | [nao verificado]
| C3. Confirmar hoje e repetir envelope amanhã. `self.assertFalse(r['ok']); self.assertEqual(push.call_count, 1)` | Substituir `dia_previa` por `hoje.isoformat()` na comparação e retirar a guarda sob trava. | [nao verificado]
| C4. Dois tenants com PKs coincidentes. Recusar oferta A→B e confirmação A→B. `push.assert_not_called()` | Substituir `cliente` por `schema` na comparação. | [nao verificado]

Fixtures: `app/chamados/tests/test_creditos_perguntas_recorte.py:145-158`; `app/chamados/tests/test_resolver_cobrar_massa.py:75,99,151,319-347`; `app/tenants/test_isolamento.py:36-67`. Execução dos REDs [nao verificado].

### Cura B — uma prévia assinada para V1, V2, V3 e V4

**Hoje**, `app/chamados/views_resolver.py:273-284,307-309`:

```python
telas.append(t)
return _envelope_validacao(request, url_atual, telas)
# ...
confirmados = {pk: identidade for pk, identidade in itens if str(pk) in escolhidas}
```

**Novo:** separar oferta e confirmação pelo salt existente acrescido de `.oferta`. Vincular ambas ao schema. Na marcação conferir a âncora e transportar a irmã pelo leitor vigente.

```python
if p is None or p.disputa.colaborador_id != c['colab'].pk or not pergunta_viva(p):
    continue
if chamado_que_lista(p) != getattr(c['chamado'], 'pk', None):
    continue
```

Dentro do ramo elegível:

```python
grupo = [t]
q, _, _ = par_do_intervalo(p.disputa, p)
if q is not None and not DecisaoPergunta.composta(q).validada_em:
    if pergunta_viva(q) and validacao.classe_do_lote(q)[0] == validacao.LOTE_A:
        grupo.append(RespostaParaTela(q))
grupos[str(t.pk)] = [(u.pk, validacao.identidade_confirmada(u),
    f'{c["colab"].nome} · {u.data_evento} · {u.pergunta.pergunta} · {u.resposta_display}')
    for u in grupo]
```

Na identidade, `app/chamados/services/validacao.py:1216-1217`:

```python
return [tela.disputa_id, chamado_que_lista(tela.pergunta), tela.disputa.colaborador_id,
        str(tela.respondida_em), resposta_vista(tela), str(tela.data_evento)]
```

Na porta POST, após as guardas atuais:

```python
if previa:
    selecionados = [item for ref in escolhidas for item in itens.get(ref, [])]
    envelope = signing.dumps(
        [usuario, cliente, recorte, None, [(pk, ident) for pk, ident, _ in selecionados]],
        salt=SALT_VALIDACAO, compress=True)
    return JsonResponse({'ok': True, 'previa_validacao': envelope,
                         'texto': '\n'.join(txt for _, _, txt in selecionados)})
```

A confirmação da lista usa `confirmados = dict(itens)` do envelope seletivo. Uma oferta enviada diretamente à fase de escrita falha na assinatura. A gaveta integral conserva seu envelope de conteúdo apresentado, atualizado com schema e data. `app/chamados/views_resolver.py:260-312,471-478`; `app/templates/chamados/partials/_resolver_pessoa.html:143-154`.

Em `app/templates/chamados/resolver.html:91`, acrescentar:

```html
<input type="hidden" name="previa" value="1">
```

Em `app/templates/chamados/partials/_js_resolver.html:545,685-708`, reaproveitar a chamada de prévia da cobrança:

```javascript
if (resposta.ok && dados.previa_validacao)
  return {tipo: 'sucesso', msg: dados.texto, previaValidacao: dados.previa_validacao};
```

Mostrar o texto devolvido pelo servidor. No confirmar, `form.elements.previa.value = '0'` e substituir `envelope_validacao.value` pelo envelope seletivo.

**Leitores/escritores e risco:** marcação, gaveta integral, Central, IA e escritor individual compartilham os seletores existentes. A irmã inelegível continua com a recusa vigente; envelopes antigos serão recusados e a marcação poderá realizar consultas adicionais. `app/chamados/services/validacao.py:1234-1254,1328-1358`; `app/chamados/views_cobrar.py:330,466`; `app/core/views_ia.py:186`.

| RED pela porta | Defeito literal a plantar |
|---|---|
| V1. POST da oferta diretamente ao escritor → `self.assertEqual(r.status_code, 403); self.verificar()`. Prévia A e POST trocando A por B → B continua pendente. | `selecionados = [item for grupo in itens.values() for item in grupo]` |
| V2. Prévia → `rechavear_data_evento(p, DIA + timedelta(days=1), motivo='teste')` → confirmar → `self.verificar()` | Retirar `str(tela.data_evento)` da identidade. | [nao verificado]
| V3. Lavrar → `reapontar_resolvedora(p, outro_chamado)` → marcação → `self.assertNotContains(tela, f'name="refs" value="{p.pk}"')` | Retirar a comparação `chamado_que_lista(p) != getattr(c['chamado'], 'pk', None)`. |
| V4. Marcar uma linha com duas metades A; prévia contém ambas as horas; confirmar → `_assert_par_gravado()` | Retirar `grupo.append(RespostaParaTela(q))`. |

Fixtures: `app/chamados/tests/test_resolver_validacao_lote.py:65-78,127-176,296-309`; `app/chamados/tests/test_bug_par_projetado.py:136-179,265`. Execução [nao verificado].

### Cura C — o mesmo fechamento de trilha para V5 e C6

**Hoje**:

```python
resultado = validacao.validar_lote_classe_a(...)
registrar_validou_lote_tela(request, confirmados, resultado)
```

```python
estado, _ = _cobrar_pessoa(...)
# ... no fim:
evento('cobrar_massa', 'ChamadoColaborador', None, depois=resultado, ator=request.user, estrito=True)
```

`app/chamados/views_resolver.py:309-311`; `app/chamados/views_cobrar.py:181-195`.

**Novo:** um tratamento comum para a interrupção, preservando a exceção original.

```python
def com_trilha_parcial(ato, registrar_interrupcao):
    try:
        return ato()
    except Exception as falha:
        try:
            registrar_interrupcao()
        except Exception as falha_trilha:
            raise falha from falha_trilha
        raise
```

Em `app/chamados/services/validacao.py:1257,1296`, aceitar `parcial=None` e fotografar o resultado antes de cada novo item:

```python
if parcial is not None:
    parcial.update(validadas=len(aceitas | pelo_par), recusados=recusados.copy(),
                   nao_gravados=nao_gravados.copy(), ref_interrompida=ref)
```

Usar o mesmo fechamento para `validar_lote_tela` e `validar_confirmadas`. Em `app/chamados/views_cobrar.py:446-454`, substituir `registrar_log` por `evento(..., estrito=True)`, conservando ação, descrição, ator e resultado.

Na cobrança, extrair o dicionário existente de resultado para `sumario()` e envolver `_cobrar_pessoa` com `com_trilha_parcial`. No erro, registrar `cobrar_massa` com `sumario()`, `interrompido=True`, `pessoa_interrompida=pessoa` e o resultado incerto da tentativa. A reserva existente continua valendo.

**Risco:** falha da própria auditoria ainda pode impedir a linha; ambas as exceções ficam na cadeia. Uma transação global alteraria a fronteira por item e seria inadequada para push já enviado. `app/core/observ.py:94-110,137-152`; `app/chamados/services/validacao.py:1320`; `app/chamados/views_cobrar.py:59-118`.

- **RED V5:** primeiro escritor real, segundo `raise RuntimeError('segundo item')`. Exigir `self.verificar(a)` e `self.assertEqual((r['validadas'], r['interrompido']), (1, True))`. Mutante: retirar `registrar_interrupcao()` do tratamento comum. `app/chamados/tests/test_resolver_validacao_lote.py:176`.
- **RED C6:** primeira cobrança real com push simulado, falha ao registrar o desfecho da segunda. Exigir propagação do erro, duas reservas, uma nota e `self.assertEqual((r['enviados'], r['incertos'], r['interrompido']), (1, 1, True))`. Mesmo mutante. `app/chamados/tests/test_resolver_cobrar_massa.py:293,350`.

## 3. Apetite e fila

| Grupo | Produto | Teste | [nao verificado]
|---|---:|---:|
| A — C1–C4 | 39 | 56 |
| B — V1–V4 | 39 | 44 |
| C — V5/C6, fechamento comum | 27 | 22 |
| Fila barata | 5 | 3 |
| **Total previsto** | **110** | **125** |

Contagem de planejamento, com reaproveitamento dos blocos existentes. O diff efetivo fica [nao verificado]. O desenho com tratamentos de exceção separados ultrapassaria o teto; por isso a cura comum vem nesta volta.

**Entram agora:**

- Histórico. Após calcular `marcando`, publicar `url_atual` com `marcar=1` e reutilizar esse endereço em `url_marcar`. RED `self.assertIn('marcar=1', tela.context['url_atual'])`. `app/chamados/views_resolver.py:396-420`.
- Cobrança vazia. Omitir o botão da Resolver se `cobraveis` estiver vazio; após a prévia ao vivo, usar `if (!aviso.previa || !aviso.previa.a_enviar) return;`. O resultado zero continua visível no status. `app/chamados/views_resolver.py:423-425`; `app/templates/chamados/partials/_js_resolver.html:698-700`.

**Ficam registrados:**

- C5, transição de versões durante o deploy. `bin/deploy.sh:302-338`.
- Avisos redundantes da validação e devolução. Dono F4. `app/chamados/services/validacao.py:180,314`; `app/chamados/services/resolver_lavrado.py:34-66`.
- Prévia concorrente da Central e perda da resposta individual. `app/templates/chamados/painel_gestao.html:65-88`; `app/templates/chamados/partials/_js_cobranca.html:58`.
- Marca diária da Central na virada da meia-noite. `app/chamados/services/painel.py:353-359`; `app/chamados/tests/test_resolver_cobrar_massa.py:334-347`.
- Exceção do teste vizinho fora da raia. `app/core/tests/test_smoke_resolver_portas.py:184-187`.

## 4. PEDIDO DO CONSTRUTOR

**PAPEL: construir**  
**OBRA: CENTRAL-DE-ACAO-LISTA-F5**  
**APETITE: 110 linhas de produto; estimativa de 125 linhas de teste. Volta 1 de 2 dos itens (2) a (7).**   [nao verificado]
**BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).**

**CASO-DE-ORIGEM:** o admin marca três respostas A na Resolver, vê a prévia exata e confirma. As três saem da lista. Uma dupla de intervalo apresenta ambas as metades. Na cobrança filtrada por posto, somente os destinatários anunciados que continuam elegíveis recebem push. Uma interrupção técnica no segundo item conserva o resultado coletivo parcial. `app/docs/CORTES.md:2930,2933-2938`.

**ARQUIVOS**

- `app/chamados/views_cobrar.py:34-196,446-468`
- `app/chamados/views_resolver.py:260-334,353-425,471-478`
- `app/chamados/ser

[truncado em 20000 de 23319 caracteres]

## 28/12 02:20 · sessao 8b48e17c0bb2 · BOTAO-PRESO-NO-ENVIANDO · leitura · origem=Code

RESUMO: verde | e obra: nao | saida: cura local L5/ESMERIL | lugares iguais: 2 | perguntas de lei: 0 | proximo: RED de navegador nos dois botoes | onde: app/templates/holerite/_celula_lista.html:31

### 0. O mecanismo

- **Defeito confirmado.** No htmx, `or()` incrementa o contador do indicador e `sr()` incrementa o do desabilitado. Quando são o mesmo elemento, `lr()` decrementa de 2 para 1 ao verificar a classe e de 1 para 0 ao retirar `disabled`. A classe `htmx-request` permanece. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

| Botão | HTTP 500 | Queda de rede | Resposta boa com troca |
|---|---|---|---|
| Validar e enviar | Clicável, preso em **Enviando…** | Mesmo efeito | Botão renovado ou removido; envio grande mostra progresso |
| Reenviar | Clicável, preso em **Reenviando…** | Mesmo efeito | Botão renovado ou substituído pelo progresso |
| Abrir detalhes da Folha | Clicável, carregamento termina | Mesmo efeito | Lista renovada, seta atualizada |

Fontes da tabela: `app/templates/holerite/_celula_lista.html:27-41`, `app/templates/holerite/_drawer_celula.html:59-62`, `app/holerite/views.py:635-649`, `app/templates/folha/_gestao_lista.html:29-32`, `app/templates/folha/gestao.html:7-25`.

- **A Folha já está protegida.** Herda `hx-indicator="#gestao-carregando"` do ancestral. Indicador e botão são elementos distintos. `app/templates/folha/gestao.html:7,24`; `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- Em ambas as cascas há toast vermelho no 500 e aviso de conexão na queda de rede. `app/templates/core/_dialogo.html:61-77`; `app/templates/base.html:405`; `app/templates/base_app.html:145`.
- O segundo clique nos botões de holerite consegue disparar outro POST. Validar e enviar exclui os já avisados; Reenviar exclui os já lidos e os avisados nas últimas 24 horas. Retentativas continuam permitidas. `app/holerite/servicos.py:17,92-115,145-157`.
- A proteção contra repetição sequencial existe. Requisições concorrentes podem ler o mesmo estado antes do carimbo; a filtragem usa os objetos carregados. Ocorrência de duplicidade em produção [nao verificado]. `app/holerite/views.py:553-581,635-649`; `app/holerite/servicos.py:92-115`.

### 1. Já faz ou é produção?

Defeito de interface presente na cópia, em dois botões ligados às portas de envio. Ambas as cascas carregam htmx 1.9.10. `app/templates/base.html:19`; `app/templates/base_app.html:19`; `app/templates/holerite/_celula_lista.html:27-41`. Ocorrências efetivas do botão preso em produção [nao verificado].

### 2. Quanto afeta?

- Sonda fornecida, 120 dias: **6 registros de `holerite_envio` e 1 de `holerite_envio_job`**. São eventos de serviço e disparo de job, podendo corresponder ao mesmo envio. `app/holerite/servicos.py:134-141`; `app/holerite/views.py:671-678`.
- Usuários distintos da equipe, cliques por botão, colaboradores efetivamente atingidos, falhas e minutos perdidos por competência [nao verificado].
- Efeito direto da cura sobre o cálculo da folha: **0 minutos e 0 colaboradores com valores alterados**, pela natureza da correção de interface. O efeito efetivo sobre entregas e retentativas em produção [nao verificado]. `app/folha/views_gestao.py:142-187`; `app/holerite/servicos.py:98-141`.
- O limite de dez colaboradores permanece sem medição suficiente. `CLAUDE.md:263-269`.

### 3. Cabe em saída existente?

- Sim, cura local. Nos dois botões, apontar o indicador para `#form-celula` e limitar a troca dos rótulos ao botão desabilitado, pois ambos compartilham o formulário. `app/templates/holerite/_celula_lista.html:31,39`; `app/templates/holerite/_drawer_celula.html:42,59-62`.
- O selo existente precisa acompanhar a cura: exige literalmente `hx-disabled-elt="this"` e `hx-indicator="this"`, combinação causadora do defeito. `app/holerite/tests/test_selo_feedback_envio.py:78-96`.
- Reaproveitar esse selo e o percurso navegador do anexo `x_1`, com RED para 204, 500, rede e segundo clique. Contrato geral que fiscalize a coincidência dos seletores em todos os templates [nao verificado].

### 4. Dependência de obra viva

- **FOLHA-GESTAO-ETAPA-3:** cruza a lista da Folha pelo escopo contratado, especialmente a pessoa aberta. O botão existente já usa indicador separado. Nenhuma fatia adicional necessária. `app/docs/BACKLOG.md:3089`; `app/docs/CORTES.md:2959-2960`; `app/templates/folha/gestao.html:7`.
- **HOLERITE:** as obras identificadas no BACKLOG estão pousadas ou fechadas. Outra obra viva escrevendo os dois templates [nao verificado]. `app/docs/BACKLOG.md:2012,2597-2598`.

### 5. Apetite

Sem obra independente. Cura local pelo ESMERIL, usando a L5 e seu selo existente, com zero juízes novos. `CLAUDE.md:172-184,270-284`; `app/docs/LEIS-UI.md:56-66`.

### 6. Censo da classe

**6 declarações de `hx-disabled-elt` e 5 de `hx-indicator`, em sete lugares**, conforme os sítios enumerados abaixo.

| Arquivo:linha | Indicador / desabilitado | Igual ao caso? |
|---|---|---|
| `app/templates/holerite/_celula_lista.html:31` | this / this | Sim |
| `app/templates/holerite/_celula_lista.html:39` | this / this | Sim |
| `app/templates/folha/_gestao_lista.html:30` | Indicador herdado / this | Não |
| `app/templates/folha/gestao.html:7` | #gestao-carregando / — | Não |
| `app/templates/folha/_rescisao_colaborador.html:3` | #rescisao-carregando / — | Não |
| `app/templates/chamados/resolver.html:31` | #espera-resolver / controles | Não |
| `app/templates/ponto/partials/_troca_de_plantao.html:12` | Formulário / #troca-desfazer | Não |
| `app/templates/ponto/partials/_troca_de_plantao.html:24` | Formulário / #troca-trava | Não |

A Resolver lê os dois atributos também em seu coordenador, com controles distintos do indicador. `app/templates/chamados/partials/_js_resolver.html:50-69`.

### 7. Perguntas de lei

**0.** A L5 exige trava e feedback. A MENOS-E-MAIS e a ENTRADA-DE-OBRA permitem encaminhar a cura pela saída existente. `app/docs/LEIS-UI.md:56-66`; `CLAUDE.md:179-184,270-284`.

## 28/12 02:19 · sessao a107c0155a87 · - · - · origem=Ronald (tmux)

C1–C4 **PROCEDEM** e bloqueiam. C5 **PROCEDE MAS NÃO BLOQUEIA**, conforme `CLAUDE.md:167-175`: a janela do HUP pertence ao deploy e a corrida sem reserva já existia na Central, segundo x_3. Ocorrência real [nao verificado]. [nao verificado]

A cura conjunta preserva os filtros assinados, recalcula o universo vivo completo antes de restringir os candidatos e mantém a interseção dos destinatários. Vincula também o envelope ao dia, schema, usuário e porta de origem. `app/chamados/views_cobrar.py:137-196`; `app/chamados/views_resolver.py:320-358`.

O padrão existente para identidade de schema e usuário está em `app/chamados/views.py:961-962` e `app/chamados/services/painel.py:79-93`. A comparação independente com a main 3935de20b permanece [nao verificado], pois a cópia não contém metadados Git.

Enviei ao agente principal os trechos literais propostos, REDs, mutantes, estimativas e referências. Nenhum arquivo foi alterado.

## 28/12 02:19 · sessao f69213f4ffd4 · - · - · origem=Ronald (tmux)

V5 e C6 procedem e bloqueiam a entrega da trilha coletiva (CLAUDE.md:166-171; x_1, item 6). A cura usa o saldo de cada ato e registra a interrupção antes de propagar a exceção. O erro do próprio registrador deve integrar a cadeia da exceção original.

- **V5:** `app/chamados/services/validacao.py:1257-1394`, `app/chamados/views_cobrar.py:446-468`, `app/chamados/views_resolver.py:294-312`. Aproximadamente 28 linhas de produto e 13 de teste.
- **C6:** `app/chamados/views_cobrar.py:175-196`. Aproximadamente 15 linhas de produto e 10 de teste.
- **Fila barata:** preservar `marcar=1` no endereço publicado (`app/chamados/views_resolver.py:396-420`) e evitar confirmação de cobrança com zero destinatários (`app/templates/chamados/partials/_js_resolver.html:698-700`, `app/chamados/views_resolver.py:353-358`). Aproximadamente cinco linhas de produto e duas de teste.

**Subtotal estimado:** 48 linhas de produto, 25 de teste [nao verificado]. Trechos literais e mutantes enviados ao agente principal. [nao verificado]

A identificação da main `3935de20b` permanece [nao verificado], pois esta cópia não possui metadados Git acessíveis. Nenhum arquivo foi alterado.

## 28/12 02:19 · sessao 257162c48b48 · - · - · origem=Ronald (tmux)

V1–V4 procedem e bloqueiam. A cura conjunta reaproveita a assinatura atual, separa oferta e confirmação por salt, assina exclusivamente a seleção exibida, inclui `data_evento`, rejeita a âncora divergente e incorpora a irmã pelo leitor existente `par_do_intervalo`. Estimativa de 43 linhas de produto e 45 de teste, com execução [nao verificado]. [nao verificado]

A Central atual aceita POST direto de validação com referências não assinadas (`app/chamados/views_cobrar.py:458-468`). A identificação da main `3935de20b` permanece [nao verificado], pois a cópia não contém metadados Git. Os trechos, REDs, mutantes e referências foram encaminhados ao agente principal.

## 28/12 02:14 · sessao 8a92f016ce69 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | commit f3b6fb37b9b7835de2ec94bf749d00594ce23670 | proximo: segunda volta do pedido 2 | onde: app/chamados/views_resolver.py:293

### Bloqueios

**B1 — Validação sem a prévia obrigatória.**
- Com JavaScript desabilitado, abrir «Validar várias», marcar uma resposta e apertar «Prévia da validação». O formulário envia diretamente ao escritor, que pode validar a resposta sem apresentar a confirmação. `app/templates/chamados/resolver.html:89-110`; `app/chamados/views_resolver.py:293-311`.
- O envelope assina todas as respostas elegíveis antes da seleção. Alterar as referências do POST permite validar outra resposta elegível que o modal não apresentou. `app/chamados/views_resolver.py:259-283,306-308`.
- RED faltante: enviar uma referência elegível sem confirmar a prévia e exigir ausência de gravação. V4 cobre referências fora da oferta, mas não esta sequência. `app/chamados/tests/test_resolver_validacao_lote.py:127`.

**B2 — A data apresentada pode mudar sem invalidar a confirmação.**
- Abrir a prévia, re-chavear a pergunta pela porta de reuso e enviar o envelope anterior. O re-chaveamento conserva PK, resposta, instante e carimbos. A identidade assinada omite `data_evento`, embora a prévia a apresente. `app/chamados/models.py:3611-3625`; `app/chamados/services/fio.py:1467-1485`; `app/chamados/services/validacao.py:1212-1217`; `app/templates/chamados/partials/_resolver_pessoa.html:135`.
- Se o novo dia satisfizer as guardas, a confirmação antiga passa e o plantio usa a data nova. `app/chamados/services/validacao.py:1252,1358`; `app/chamados/services/materializacao.py:627,702`.
- RED faltante: estender V5 à mudança de data pela porta real, conservando texto e instante. O resultado material desse cenário permanece [nao verificado].

**B3 — A marcação pode confirmar uma resposta reapontada para outro chamado.**
- Lavrar a lista, reapontar a pergunta para outro chamado do mesmo colaborador pela costura existente, sem aviso da Resolver, e abrir a marcação antes da próxima lavra. `app/chamados/services/fio.py:1406-1412`; `app/chamados/services/lista_resolver_lavrada.py:307-319`.
- A leitura lavrada conserva a associação antiga. A marcação confere colaborador, instante e texto, mas assina a âncora corrente, sem confrontá-la com o chamado apresentado na lista. `app/chamados/services/resolver_lavrado.py:34-45,128-144`; `app/chamados/views_resolver.py:265-283`; `app/chamados/services/validacao.py:1216`.
- RED faltante: lavrar, costurar pela porta existente, GET de marcação e POST. Exigir que o cartão antigo não autorize a validação reapontada. Execução [nao verificado].

**B4 — As duas metades do intervalo não cabem na marcação da lista.**
- A lista oferece uma linha por pessoa e uma pergunta por linha. O escritor recusa a metade cuja irmã não esteja entre as selecionadas. Portanto, mesmo com duas respostas A, é impossível confirmar ambas pela lista. `app/chamados/services/resolver.py:198-203`; `app/templates/chamados/resolver.html:110`; `app/chamados/services/validacao.py:1239,1342-1350`.
- A porta individual já aceita e grava o par inteiro. A prévia deve contemplar a irmã, conforme o contrato fornecido. `app/chamados/tests/test_bug_par_projetado.py:265`.
- RED faltante: levar a fixture de V10 à marcação real da Resolver e confirmar ambas as metades. V10 atualmente chama diretamente o serviço integral. `app/chamados/tests/test_resolver_validacao_lote.py:289-301`.

**B5 — A trilha coletiva pode faltar após gravação parcial.**
- Enviar duas respostas; a primeira comita e a segunda sofre uma exceção inesperada. O laço interrompe antes de registrar `validou_lote_tela`. A primeira decisão pode permanecer gravada com sua trilha individual, mas falta o resultado coletivo do ato. `app/chamados/services/validacao.py:1320-1393,925`; `app/chamados/views_resolver.py:308-310`.
- Além disso, o registrador de auditoria tolera falha da própria escrita. `app/core/auditoria.py:8-25`; `app/core/observ.py:94-150`.
- RED faltante: POST com sucesso no primeiro item e falha técnica no segundo, verificando a correspondência entre gravações, resultado parcial e trilha. V13 cobre recusa declarada, não exceção. `app/chamados/tests/test_resolver_validacao_lote.py:176`.

### Fila

- **F1 — Dono: Resolver/JS.** O endereço publicado no histórico perde `marcar=1`. Voltar ou avançar pode reconstruir a lista sem o modo de marcação. `app/chamados/views_resolver.py:395-398`; `app/templates/chamados/partials/_js_resolver.html:175-187,246`.
- **F2 — Dono: F4/avisos.** A validação seguida de devolução pode emitir dois avisos de decisão, embora o aceite final não tenha ficado. A reconciliação consulta o estado corrente, limitando o efeito à atualização redundante. `app/chamados/services/validacao.py:180,314`; `app/chamados/signals.py:431-438`; `app/chamados/services/resolver_lavrado.py:34-66`.

### Demais conferências

- **Identidade e reenvio.** Texto, instante, disputa, âncora e colaborador são reconferidos sob trava. Uma resposta que permanece validada é recusada no reenvio. `app/chamados/services/validacao.py:1212-1217,1320-1350`.
- **Permissões.** Ambas as modalidades exigem acesso à Resolver. A lista exige a guarda antiga do lote; a integral exige a guarda do inline e sua área. Outra conta é recusada. O recorte assinado é descartado na leitura e o envelope não tem prazo de validade. `app/chamados/views_resolver.py:293-308`; `app/chamados/views_cobrar.py:407-412`.
- **Classes.** A lista reclassifica principal e irmã para A antes da escrita. A integral conserva o universo da disputa aberta eleita e a recusa de implausibilidade. `app/chamados/services/validacao.py:1220-1254,1345-1358`.
- **Par e materialização.** O executor reutiliza a eleição e a ordem de trava existentes e chama o mesmo escritor individual, inclusive sua materialização de respostas anteriormente validadas. `app/chamados/services/materializacao.py:2421-2443`; `app/chamados/services/validacao.py:681-706,904-913,1328-1358`.
- **Resultado normal.** Recusas declaradas conservam motivo e os demais itens prosseguem. Reenvio integralmente já validado gera outra linha coletiva de auditoria, com zero novas validações. A integral conserva trilhas individuais. `app/chamados/services/validacao.py:1334-1393`; `app/chamados/views_resolver.py:309`; `app/chamados/views_cobrar.py:446-454`.
- **F4.** A rota reconhece avisos dentro do ato, a lista consolida os alcances e a reconstrução persistente segue pelo cron. V3 e V14 cobrem respectivamente baixa e aviso. `app/chamados/services/lista_resolver_lavrada.py:296,324-333`; `app/chamados/services/resolver_lavrado.py:34-66`; `app/config/crons.py:431`; `app/chamados/tests/test_resolver_validacao_lote.py:112,186`.
- **Portas antigas.** Fila antiga, lote da Central e IA continuam chamando o executor sem confirmação nova. O fio usa o escritor individual. O inline compartilha os mesmos seletores extraídos. `app/chamados/views_cobrar.py:218-275,330,466`; `app/core/views_ia.py:186`; `app/chamados/services/fio.py:1011`.
- **Custo.** A abertura normal acrescenta a guarda de permissão, sem chamar o classificador. A marcação classifica até 50 respostas principais. Tempos e consultas da página cheia [nao verificado]. `app/chamados/views_resolver.py:371,396-398`.
- **Cascas e volta.** Ambas incluem o diálogo; o JS fixa as caixas efetivamente apresentadas e verifica se continuam conectadas. O contexto de volta atravessa os novos formulários e a gaveta. Comportamento real em celular, teclado e HTMX [nao verificado]. `app/templates/base.html:405`; `app/templates/base_app.html:145`; `app/templates/chamados/partials/_js_resolver.html:693-700`; `app/chamados/views_resolver.py:287-288,478-499`.
- **Acerto da gaveta: procede.** Mantém a exclusão da resposta da Batida fora da caixa integral e exige sua presença dentro dela, coerente com a disputa eleita pelo inline. `app/chamados/tests/test_resolver_gaveta.py:37-53`; `app/chamados/services/validacao.py:1220-1231`.
- **Testes.** Os acertos de permissão e do símbolo importado corrigem preparação de teste. V12 fortalece a asserção do motivo específico. `app/chamados/tests/test_resolver_validacao_lote.py:90,309-315`; `app/chamados/tests/test_fila_validar_lote.py:62`. As quedas RED e a prova r_v3 foram informadas, mas não verificadas nesta leitura [nao verificado].

**Limite da leitura:** a cópia disponibilizada não contém metadados Git acessíveis. O hash não pôde ser confirmado independentemente. Execução de testes e reprodução dos REDs faltantes [nao verificado]. [nao verificado]

## 28/12 02:13 · sessao adb62872c9cf · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | commit f3b6fb37b9b7835de2ec94bf749d00594ce23670 | proximo: devolver ao construtor | onde: app/chamados/views_cobrar.py:150

### Bloqueios

**B1 — A confirmação altera o universo do verbo Cobrar.**
A Central calcula a prévia sobre todos os vivos, mas assina somente os chamados em Cobrar. A Resolver também entrega somente esses chamados. A repartição posterior redistribui ao pai os créditos cujo destino ficou fora do recorte. `app/chamados/views_cobrar.py:150-154,194`; `app/chamados/services/raiox.py:178-187`.
- Reprodução: chamado pai com pergunta pendente e outro chamado-destino com resposta aguardando validação. Sem alteração entre prévia e confirmação, o pai pode passar de Cobrar para Validar. A emissão real admite perguntas destinadas a outros chamados. `app/chamados/services/disputa_emissao.py:434-479`.
- RED: estender C3 com a configuração já demonstrada em `app/chamados/tests/test_creditos_perguntas_recorte.py:145-158`. Prévia e envio devem conservar a mesma pessoa.

**B2 — Confirmação desconsidera filtros que deixaram de valer.**
- Reprodução: prévia da Central por praça, transferência do colaborador para outra praça pela porta `colaboradores:vincular_posto`, confirmação anterior. O envelope substitui os filtros por IDs e permite a cobrança fora da praça original. `app/colaboradores/views.py:399-436`; `app/chamados/views_cobrar.py:143-152`.
- RED: variante de C1/C2 com transferência entre prévia e confirmação, esperando zero push. `app/chamados/tests/test_resolver_cobrar_massa.py:75,99`.

**B3 — Reenvio da confirmação no dia seguinte produz outra cobrança.**
- Reprodução: confirmar uma massa hoje e repetir o mesmo POST amanhã, mantendo os chamados elegíveis. O envelope permanece válido e a reserva consulta o novo dia. `app/chamados/views_cobrar.py:80-93,146,192-194`.
- RED: repetir o envelope de C9 no dia seguinte, exigindo nova prévia para um novo ato. `app/chamados/tests/test_resolver_cobrar_massa.py:319-331`; `app/docs/CORTES.md:2934`.

**B4 — Envelope atravessa contas de tenants distintos com PK coincidente.**
- Reprodução: obter prévia no tenant A e confirmar no B, autenticado com gestor de mesmo PK e chamados/pessoas de IDs coincidentes. A assinatura usa a chave global e identifica a conta somente pelo PK. `app/config/settings/base.py:7`; `app/config/settings/saas.py:34-49,67-74`; `app/chamados/views_resolver.py:326-330`; `app/chamados/views_cobrar.py:146-150,194`.
- RED: variante de isolamento de dois tenants pela porta de cobrança, exigindo recusa e zero push no B. `app/tenants/test_isolamento.py:36-67`. Ocorrência em produção [nao verificado].

**B5 — A recarga permite cobrança duplicada entre worker antigo e novo.**
- Reprodução: worker antigo consulta a ausência da nota e inicia o envio; durante sua drenagem, worker novo reserva a mesma pessoa e envia antes da nota antiga. O antigo desconhece a reserva. `app/chamados/views_cobrar.py:24-63` (BASE, x_1); `app/chamados/views_cobrar.py:80-93`; `bin/deploy.sh:302-305,330-338`.
- RED: variante de C5 com as duas versões atendendo as portas simultaneamente, exigindo um push. `app/chamados/tests/test_resolver_cobrar_massa.py:189,260-267`.

**B6 — Massa interrompida perde o sumário do ato.**
- Reprodução: primeira pessoa recebe push e nota; falha ao gravar o desfecho da segunda. A exceção interrompe os demais destinatários e impede o evento `cobrar_massa`. Os sucessos anteriores permanecem gravados, porém desaparecem da trilha humana do lote. `app/chamados/views_cobrar.py:104-117,176-196`; `app/core/atos_de_gestao.py:350-353`.
- RED: combinar C6 com C10, falhando no segundo destinatário e conferindo o sumário dos envios anteriores e o resultado incerto. `app/chamados/tests/test_resolver_cobrar_massa.py:293,350`.

### Demais conferências

- **Concorrência entre workers novos:** reserva durável antes do push, trava na ordem global e releitura de área e folha. As três corridas têm testes com conexões distintas. `app/chamados/views_cobrar.py:59-93`; `app/chamados/models.py:3237-3259`; `app/chamados/tests/test_resolver_cobrar_massa.py:189-267`.
- **Resultado incerto:** reserva persistida mantém o bloqueio diário. Nota e desfecho compartilham transação. Falha genérica do FCM conserva a reserva, conforme D-4. `app/chamados/views_cobrar.py:34-52,95-117`; `app/chamados/tests/test_resolver_cobrar_massa.py:270-306`.
- **Permissões:** as portas reconferem acesso, usuário e área. O individual conserva a exceção de chamado sem data. A Central aceita POST legado sem envelope. `app/chamados/views_resolver.py:319-333`; `app/chamados/views_cobrar.py:69-78,122-152`.
- **Trilha e leitores:** placar de aceite e marca da Central leem notas reais. A trilha de gestão seleciona regras reconhecidas e a auditoria geral também exibe os registros técnicos. `app/chamados/services/verbos.py:287-311`; `app/chamados/services/painel.py:346-359`; `app/core/atos_de_gestao.py:517-539`; `app/core/views.py:711-746`.
- **Portas antigas:** fio e benefício consomem `ok`, `hora` e `erros`, preservados. A IA utiliza cobrança própria com prazo e retorno distinto. `app/templates/chamados/partials/_js_cobranca.html:46-60`; `app/core/views_ia.py:857-876`; `app/chamados/services/cobranca.py:173-196`.
- **Lista F4:** nota confirmada gera aviso na mesma transação. A Resolver solicita atualização da lista e das pílulas. `app/chamados/views_cobrar.py:104-117`; `app/templates/chamados/partials/_js_resolver.html:713-715`; `app/chamados/services/resolver_lavrado.py:34-62`.
- **Custo:** a abertura acrescenta seleção em memória, assinatura e leitura do texto do push. A cobrança acrescenta consultas à trilha por pessoa, com índice por modelo/objeto, sem índice declarado para os campos JSON consultados. `app/chamados/views_resolver.py:351-357`; `app/comunicados/services.py:85-96`; `app/chamados/views_cobrar.py:34-52`; `app/core/models.py:377-380`. Tempo efetivo [nao verificado].

### Fila

1. **Interface — dono Chamados:** botão aparece com zero destinatários e abre confirmação vazia. Central permite prévias concorrentes e o individual antigo informa falha quando perde a resposta. `app/templates/chamados/resolver.html:76-85`; `app/templates/chamados/painel_gestao.html:65-88`; `app/templates/chamados/partials/_js_cobranca.html:58`.
2. **Marca diária — dono Chamados:** na virada da meia-noite, a reserva pertence ao dia da tentativa, mas a marca da Central pertence ao dia da nota. `app/chamados/tests/test_resolver_cobrar_massa.py:334-347`; `app/chamados/services/painel.py:353-359`.
3. **Escopo do teste vizinho — dono sessão:** o teste E5b conserva cobertura do POST legado. O smoke compartilhado recebeu exceção de transação fora dos arquivos declarados no pedido. `app/chamados/tests/test_e5b_cobrar_massa.py:52-73`; `app/core/tests/test_smoke_resolver_portas.py:184-187`.

### Limites da leitura

Os testes existentes cobrem as corridas, a reserva perdida e a confirmação comum. Os REDs dos seis bloqueios acima são extensões ainda [nao verificado]. Teclado, celular, duração real, certificação C01–C17 e identidade Git da cópia [nao verificado]. [nao verificado]

## 28/12 02:13 · sessao 8a3aa38a396f · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit c053de445c96e85bc260507e6a56b3994ee161ad | proximo: segunda volta de conserto | onde: app/chamados/services/resolver_lavrado.py:135

## Bloqueios

**B1 — A classe permanece aberta.** Mesmo bloqueio de x_3, pela perda da proteção contra o reaparecimento de decisões. `CLAUDE.md:169–172`.

- S1 decide, falham aviso, invalidação e auditoria de emergência. S2 decide em outra aba da mesma sessão. A última gravação da sessão pode eliminar a marca de S1. Uma integral intermediária permite que o caso decidido reapareça. `app/core/observ.py:109–154`, `app/chamados/services/lista_resolver_lavrada.py:323–340`, `app/chamados/services/resolver_lavrado.py:35–61`.
- Mesmo com auditoria bem-sucedida, S1 decide e S2 entra por novo login da mesma conta. O marcador pertence à sessão anterior. A ocorrência continua pendente, mas o GET da nova sessão não a encontra. A lista antiga reaparece antes da próxima integral. `app/core/signals.py:47–53`, `app/core/views.py:29–42`, `app/chamados/services/resolver_lavrado.py:131–137`.
- RED faltante: ampliar `app/chamados/tests/test_resolver_lavrado.py:440` com falha da auditoria de emergência e, independentemente, novo login antes da integral. A ausência do caso decidido falharia.

**B4 — A classe permanece aberta.** Mesma classe de inversão de travas de x_3. `CLAUDE.md:169–172`.

- S1 fotografa empresas A/B. S2 transfere um vinculado para C, confirma e edita outro template que percorre C antes de A. S1 adquire A/B, encontra C na propagação e espera. S2 espera A. O universo das empresas pode mudar entre a consulta e a propagação. `app/colaboradores/views.py:1555–1585`, `app/chamados/services/limbo_folgas.py:96–115`, `app/escala/services/cadastro_tipo.py:455–469`.
- Há também ciclo pela vinculação. S2 vincula outra pessoa ao mesmo template e adquire Empresa durante a regeneração de cobrança viva. S1 toma `FOR UPDATE` do tipo e espera Empresa. S2, ao confirmar, espera a trava da FK do tipo. `app/colaboradores/views.py:535`, `app/colaboradores/services/vinculo.py:205–206,324–336,365–367`, `app/ponto/portas/celula.py:290–301`, `app/escala/tests/test_cadastro_tipo_service.py:172–182`.
- REDs faltantes: ampliar `app/chamados/tests/test_resolver_decide.py:1634` com transferência concorrente e vinculação ao mesmo tipo. Falharia a exigência de conclusão íntegra ou recusa antes da escrita.

## Conferência dos quatro consertos

**B1**

- A ocorrência acompanha o rollback do ato, pelo savepoint da auditoria dentro do atomic exterior. `app/core/observ.py:138–153`, `app/chamados/views_resolver.py:430–437`.
- A integral confirma exclusivamente as ocorrências vistas em REPEATABLE READ, por UUID e usuário. Falha da baixa estrita desfaz a publicação. `app/chamados/services/lista_resolver_lavrada.py:440–478`.
- Com sessão preservada e auditoria indisponível, a pessoa recebe sucesso do ato e leitura viva. As duas sequências bloqueantes acima comprometem essa proteção. `app/chamados/services/lista_resolver_lavrada.py:329–340`.
- O login novo perde a proteção anterior. A ocorrência antiga pode ser baixada normalmente pela integral. Prisão permanente no ao vivo por essa troca não identificada no fluxo de baixa e reconciliação. `app/chamados/services/lista_resolver_lavrada.py:452–478`, `app/chamados/services/resolver_lavrado.py:35–63`.
- A auditoria ganha dois registros por ocorrência confirmada. A limpeza desta entrega abrange somente `AvisoResolver`. Retenção externa e crescimento real [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:329–332,409–414,475–478`.

**B2 — Fechou na classe.**

- Cada GET descarta HE antiga e recompõe os casos pela mesma autoridade viva, dentro da mesma fotografia. Ordem, recorte, contagem e paginação convergem pelas funções compartilhadas. `app/chamados/services/resolver_lavrado.py:66–75,142–150`, `app/chamados/services/resolver.py:64–83,147–190`, `app/chamados/views_resolver.py:243–310`.
- Retrato ausente conserva «não medida» ou «parcial». Conta sem permissão fica sem HE antes dos contadores. `app/chamados/views_resolver.py:140–172,202–224`, `app/chamados/tests/test_resolver_lavrado.py:293–329`.
- Custo: resumo de todas as empresas, releitura e enriquecimento de cada recorte com pendentes, crescendo com pessoas, dias e decisões dos retratos. Acrescenta apresentação de todos os casos HE antes da página. `app/ponto/services/gestao_he.py:234–278,424–433,471–495`, `app/chamados/services/resolver_lavrado.py:66–75`. Tempo efetivo [nao verificado].
- Retrato novo, relavra individual e entrada de competência na virada continuam cobertos pela releitura atual. `app/ponto/services/he_pendente_lavrado.py:286–342`, `app/chamados/tests/test_resolver_lavrado.py:331,751`.

**B3 — Fechou na classe.**

- Publicação de outra conexão deixa de interferir na fotografia. INSERT, UPDATE ou DELETE de aviso pelo próprio ato continua proibido, inclusive para terceiros. A recusa depende do DML capturado na conexão do ato e da diferença contra as tabelas permitidas. `app/chamados/services/foto_e4b.py:18–27,97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:493–565`.
- O E4B não percorre a porta de emissão reservada aos POSTs da Resolver. `app/chamados/services/lista_resolver_lavrada.py:305–320`.

**B4 — Alcance efetivo.**

- Sem empresa ou com uma empresa, não há aquisição antecipada de Empresa. Com várias, a primeira espera e as demais usam NOWAIT em ordem crescente. A trava forte do tipo também prende a confirmação de vínculos novos pela FK. `app/chamados/services/limbo_folgas.py:96–115`, `app/escala/models.py:1130`.
- O editor do mesmo tipo serializa pelo tipo. A edição humana da célula adquire Empresa antes de Colaborador. A entrega TXT adquire Empresa. Ciclo direto adicional nessas duas últimas portas [nao verificado]. `app/escala/services/cadastro_tipo.py:395–396`, `app/ponto/portas/celula.py:759–784`, `app/folha/views.py:215–216`.

## Testes e saldo [nao verificado]

- B1, B2 e B3 exercitam os defeitos anteriores pelos motivos esperados. B4 acusa a ordem invertida e a ausência de recusa concorrente. As barreiras são explícitas, com relógio congelado e limites de espera de oito segundos. `app/chamados/tests/test_resolver_lavrado.py:331–362,440–497`, `app/chamados/tests/test_e4b_c4_orm.py:712–755`, `app/chamados/tests/test_resolver_decide.py:1634–1710`. Execução e morte dos 59 mutantes [nao verificado].
- **t04 equivalente:** a restrição exige instante nulo para controle incompleto. `_carimbo_valido` também o recusa. `app/chamados/models.py:5777–5782`, `app/chamados/services/lista_resolver_lavrada.py:187–188`, `app/chamados/services/resolver_lavrado.py:20–27`.
- **Fila 1 — ESMERIL, ESTRUTURA:** linha secundária faltante com controle completo. A reprodução disponível adultera diretamente a tabela. Produtor pelas portas de produção [nao verificado]. `app/chamados/tests/test_resolver_lavrado.py:660–670`, `app/chamados/services/resolver_lavrado.py:125–130`.

Identidade independente do HEAD, ocorrência em produção e desempenho [nao verificado].

## 28/12 02:11 · sessao 74cf757f9466 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 11 de 15, teste 32 de 40 | proximo: Code executar RED e mutantes | onde: app/folha/tests/test_rescisao_gaveta_he.py:103

- C-1. Removido `hx-indicator` dos três formulários, preservado `hx-disabled-elt` por id. `app/templates/folha/_rescisao_previa.html:41,55,68`
- C-2. Estilo único dos rótulos acompanha a prévia, inclusive na resposta avulsa da posição. `app/templates/folha/_rescisao_previa.html:3-8`, `app/folha/views_rescisao.py:166`
- C-3. Sonda confere rótulo, desabilitação, clique e retorno após 204 nos três formulários, nas duas cascas e três larguras. `app/folha/tests/test_rescisao_gaveta_he.py:191-231`

**Mutantes para o RED**

- `hx-disabled-elt="#rescisao-gerar-txt"` → `hx-disabled-elt="#rescisao-gerar-txt" hx-indicator="#rescisao-gerar-txt"`. `test_autoriza_relavra_e_corrige_na_porta` deve falhar após 204. `app/templates/folha/_rescisao_previa.html:68`
- `hx-disabled-elt="#rescisao-he-{{ forloop.counter }}"` → `hx-disabled-elt="#rescisao-he-{{ forloop.counter }}" hx-indicator="#rescisao-he-{{ forloop.counter }}"`. `test_autoriza_relavra_e_corrige_na_porta` deve falhar após 204 da HE. `app/templates/folha/_rescisao_previa.html:41`
- `:is(#rescisao-painel, [aria-label="TXT de rescisão"]) .rot-correndo { display: none; }` → vazio. `test_autoriza_relavra_e_corrige_na_porta` deve falhar pelos dois rótulos visíveis. `app/templates/folha/_rescisao_previa.html:4`
- `hx-target="#rescisao-conteudo" hx-disabled-elt="#rescisao-gerar-txt"` → `hx-target="#rescisao-conteudo"`. `test_autoriza_relavra_e_corrige_na_porta` deve falhar pelo botão habilitado durante o pedido. `app/templates/folha/_rescisao_previa.html:68`

`git diff --check` e análise sintática Python concluídos. Navegador, suíte, RED e mutantes [nao verificado]. [nao verificado]

## 28/12 02:07 · sessao 9f1d5357acd1 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | produto 96 de 105, teste 145 de 145 | proximo: Code ajustar fixtures legadas e colher RED, mutantes e suite | onde: app/colaboradores/services/estrutura.py:66

[Relatório completo r.md](/tmp/tmp.gpjR7VeCYe/r.md), com as sete decisões, os onze casos de RED e seus mutantes literais.

**Achado ao atingir o teto:** seis chamadas de testes antigos mudam o corte sem ator. Duas delas simulam a alteração após um mensal vigente, situação agora recusada pela regra A-2. As fixtures precisam de adequação preservando suas asserções. `app/chamados/tests/test_o317_b1_lavra_unica.py:460,543` · `app/colaboradores/services/estrutura.py:25-49`.

Conferência estática realizada nos oito arquivos. Suíte, RED executado, mutantes e certificação pelo opus [nao verificado]. [nao verificado]

## 28/12 02:04 · sessao 0c7ad58c5aa4 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 28 de 48, teste 128 de 150 | proximo: Code executar REDs, mutantes e suíte | onde: app/folha/services/rescisao_txt.py:106

**Decisões construídas**

- B-1. O marcador de criação do retrato determina a recusa por dia sem conta. `app/folha/services/rescisao_txt.py:106`
- B-2. Homologação compartilhada com o mensal, usando faltas recortadas. `app/folha/export.py:1184`
- B-3. Prévia inválida recusada após conferir acesso, com mensagem em português. `app/folha/services/rescisao_emissao.py:48` · `app/folha/views_rescisao.py:92`
- B-4. Prova concorrente pela porta mensal real, com conferência dos bytes e participantes. `app/folha/tests/test_rescisao_emissao.py:203`

**Mutantes para o Code**

| Antes → depois | Teste que deve cair | [nao verificado]
|---|---|
| `esperados - cobertos` → `esperados - lavrados.keys()` | `test_rescisao_recusa_buraco_diario` — `app/folha/tests/test_rescisao_txt.py:124` |
| Filtro por `linha.detalhe.get('o_que') != 'retrato da competencia exportada: dia da grade sem linha de lavratura'` → `linha.evento_origem != 'retrato'` | `test_retrato_atualiza_conta_sem_perder_cobertura` — `app/folha/tests/test_rescisao_txt.py:159` |
| `fora = _codigos_nao_homologados(...)` → `fora = []` | `test_rubrica_fora_do_catalogo_recusa_rescisao` — `app/folha/tests/test_rescisao_txt.py:178` |
| `faltas=faltas` → `faltas=None` | `test_catalogo_ignora_falta_depois_da_saida` — `app/folha/tests/test_rescisao_txt.py:190` |
| `if (not recibo or` → `if False and (not recibo or` | `test_previa_invalida_recusa_sem_gravar` — `app/folha/tests/test_rescisao_emissao.py:120` |
| Antes do acesso, inserir `if not recibo_da_previa(foto_apresentada, **opcoes): return dict(status='recusa')` | `test_previa_invalida_sem_acesso_recusa_acesso` — `app/folha/tests/test_rescisao_emissao.py:143` |
| `return colab.data_demissao is not None and colab.data_demissao <= fim_janela` → `return False` | `test_rescisao_concorrente_vence_mensal_real` — `app/folha/tests/test_rescisao_emissao.py:203` |

**Conferência:** sintaxe validada por AST e `git diff --check` limpo nos sete arquivos alterados.

Execução dos REDs, mutantes, suíte, consultas, igualdade de bytes e concorrência [nao verificado]. Certificação pendente pelo Code e pelo opus verificador. [nao verificado]

## 28/12 01:55 · sessao 90e5bca56686 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | mesma classe: nao | decisao: i | perguntas de lei: 0 | proximo: retriar a releitura e encaminhar ao opus final | onde: CLAUDE.md:166-177 [nao verificado]

### 1. Mesma classe?

**Não.**

- x_2: «regressão no registro de autoridades». Pendência órfã após a cura do cartão, agora retirada com nota de baixa. (app/core/juizes.py:830-832)
- x_1: «D-5, retirada prematura da lista». Deficiência na granularidade do selo de relógio, já registrada desde 06/11. (app/core/tests/test_selo_teste_sem_relogio.py:28-35; app/docs/BACKLOG.md:2324)

### 2. Os fatos de x_6 conferem?

- **Sim, o selo obriga a retirada.** Qualquer ocorrência textual de `freeze_time`, inclusive no import, faz `le_relogio_solto` retornar zero antes da análise AST. (app/core/tests/test_selo_teste_sem_relogio.py:28-45)
- Se qualquer uma das linhas voltar, `test_a_lista_so_encolhe` falhará, pois `curados = lista - soltos` deixará de ser vazio. (app/core/tests/test_selo_teste_sem_relogio.py:72-74)
- Conferem os relógios ainda soltos e o único método congelado em cada arquivo. (app/chamados/tests/test_c3_meus_arquivados.py:34-36,63-73; app/chamados/tests/test_meu_atendimento_caracterizacao.py:64,79,93,124)
- Contagem estática da lista atual: **426 entradas**, contra 428 informadas em x_6. Os dois nomes estão ausentes. (app/core/tests/testes_sem_relogio.txt:36-37,103-109)
- Os totais de 2.758, 800 e 72 arquivos vêm de x_6. Medição independente na main [nao verificado].
- Há uma divergência de contagem: x_6 situa os 72 na main entre arquivos já congelados e diz que os dois arquivos desta obra ainda não tinham congelamento naquela árvore. Portanto, a inclusão dos dois nos 72 [nao verificado].

### 3. Quanto afeta?

- **Achado D-5:** zero colaboradores, zero minutos por competência, zero alteração de tela, dado ou dinheiro. O comportamento afetado é o da classificação dos arquivos de teste. (app/core/tests/test_selo_teste_sem_relogio.py:48-74; x_6)
- A obra de produto tem impacto histórico registrado de 194 pessoas e 272 chamados fora da tela. (app/docs/BACKLOG.md:3041)

### 4. Bloqueios de pouso [nao verificado]

Aplicação individual do PRINCÍPIO (CLAUDE.md:166-174).

| Bloqueio | Resultado para D-5 |
|---|---|
| Dinheiro errado | Não. Selo de teste. (app/core/tests/test_selo_teste_sem_relogio.py:66-74) |
| Competência exportada | Não. Mesmo fundamento. (app/core/tests/test_selo_teste_sem_relogio.py:66-74) |
| Dado corrompido ou sem volta | Não. Lista textual de testes. (app/core/tests/testes_sem_relogio.txt:1-3) |
| Regressão criada pela volta | Não. A dispensa indevida já está no selo e antecede esta volta. (app/docs/BACKLOG.md:2324; x_6) |
| Bug provado por porta de produção ou dado real | Não. Possível falha do teste na virada do dia, reprodução [nao verificado]. (app/chamados/tests/test_c3_meus_arquivados.py:34,63-68) |
| Entrega obrigatória | **D-5 cumprido literalmente**, conforme pedido x_5 e lista atual. (app/core/tests/testes_sem_relogio.txt:36-37,103-109) |
| PRONTO da fatia | O achado não contradiz o resultado exigido de abrir a conversa e zerar o número, coberto pelo teste. (app/docs/CORTES.md:2279-2281; app/chamados/tests/test_chamado_interno_fatia2.py:386-402) |

O saldo de 426 confirma a redução líquida de duas entradas. A ausência de outras substituições na lista contra a BASE, sem acesso ao diff original, fica [nao verificado].

**Não há dúvida material sobre a classificação de D-5.** Suite inteira, identidade Git da cópia e prova efetiva do caso de origem permanecem [nao verificado] e sujeitos aos respectivos portões de pouso. (CLAUDE.md:46-49,175-178) [nao verificado]

### 5. Decisão

**DECIDIDO PELA LEI — PRINCÍPIO e ENTRADA-DE-OBRA (5): opção (i) | contestável.** O achado estrutural remanescente segue para a obra dona do selo, respeitando o teto esgotado. (CLAUDE.md:172-178,277-281)

A opção (ii) exigiria dois decoradores de classe, com duas linhas entrando e duas antigas saindo. Os arquivos estão fora do recorte autorizado em x_5 e a volta extra acabou. O aval literal x_3 não autoriza outra construção. (CLAUDE.md:31-32,231-242; app/chamados/tests/test_c3_meus_arquivados.py:19,72; app/chamados/tests/test_meu_atendimento_caracterizacao.py:19,93)

**Antes do pouso:** [nao verificado]

- A sessão deve conferir e retriar x_1 como `achado | bloqueia 0 | fila 2`, preservando a fila herdada, e registrar a triagem `descartado` quanto ao bloqueio. (.claude/skills/cura-e-selos/SKILL.md:42-50; .claude/skills/codex-e-agentes/SKILL.md:61-67)
- Anexar a decisão à leitura final do opus. A migration exige suite inteira verde e `APROVA-DIFF` da árvore correspondente antes do merge. (app/chamados/migrations/0064_origem_mensagem_dp.py:4-16; CLAUDE.md:163-177; bin/disjuntor.py:2684-2694)

### 6. Nome canônico existente

**SELO-SEM-RELOGIO-JULGA-ARQUIVO**, pertencente à **ESMERIL-V2**, aberto desde 06/11 e descrevendo precisamente o mesmo defeito. Registrar ali o saldo, incluindo os dois arquivos desta obra. (app/docs/BACKLOG.md:2324)

## 28/12 01:50 · sessao 61c8a0ba643d · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 679e8fd1de7a67399abf26dd9050f779638e0e8f | proximo: Ronald | onde: app/core/tests/testes_sem_relogio.txt:36

**Bloqueio — D-5, retirada prematura da lista.** Entrega obrigatória incompleta, conforme CLAUDE.md:167-173.

- `test_c3_meus_arquivados.py` conserva relógio solto em `_cria` e `test_filtro_por_periodo`. Apenas o teste da gaveta está congelado. (app/chamados/tests/test_c3_meus_arquivados.py:31-36,48-73)
- `test_meu_atendimento_caracterizacao.py` conserva relógio solto em três testes. (app/chamados/tests/test_meu_atendimento_caracterizacao.py:64,79,124)
- O selo passa indevidamente porque qualquer ocorrência de `freeze_time` dispensa a análise do arquivo inteiro. (app/core/tests/test_selo_teste_sem_relogio.py:28-35)
- `test_filtro_por_periodo` pode falhar na virada do dia, entre a criação e o cálculo da data pesquisada. Reprodução efetiva [nao verificado]. (app/chamados/tests/test_c3_meus_arquivados.py:34,63-71)

**Demais conferências**

1. **D-1/D-2 — fechados.** Baixa da pendência exata, com motivo e ponteiro existente. Contagem estática de 106 entradas, contra 107 inferidas na BASE pelo diff. Teto reduzido exatamente em uma unidade. (app/core/juizes.py:775-1066; app/chamados/tests/test_chamado_interno_fatia2.py:372; app/core/tests/test_contract_juiz_tela.py:88-93)
2. **D-3 — fechado.** Escritor e três leitores renomeados. Busca no app inteiro encontrou o nome antigo apenas em referências à pauta. Chaves das abas preservadas. (app/chamados/services/fio.py:625; app/chamados/views.py:696,739-740; app/templates/chamados/meu_atendimento.html:72,78)
3. **D-4 — fechado.** A migração compara fotografias do estoque. A segunda classe já herdava congelamento e agora troca o dia 23 pelo 27. As asserções de origem e identidade permanecem. (app/chamados/tests/test_origem_mensagem_dp.py:24-59,91-110; app/chamados/tests/test_resolver.py:38-44)
4. **Mapa.** Conferem 106 pendências, 35 sítios template/JS e nove entradas de `_TT8`. Os totais 212/187 das portas têm conferência independente [nao verificado]. (app/docs/MAPA.md:218-240; app/docs/ARQUITETURA.mmd:361; app/core/juizes.py:775-1066)
5. **Escopo.** O diff fornecido contém os cinco acertos e os dois documentos gerados. A renomeação preserva a expressão que calcula os números exibidos. (app/chamados/services/fio.py:625; app/chamados/views.py:696,739-740)

**Fila 1 herdada de x_2.** Exceção de fixture em app/ponto/tests/test_resolver_passa_na_frente.py:173. Situação atual [nao verificado].

Identidade Git da cópia, execução independente dos testes e comportamento efetivo em produção [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 28/12 01:49 · sessao 2a2292b09a1e · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: verde | mesma classe: sim | decisao: reduzir | itens na volta 2: 6 | perguntas de lei: 0 | proximo: reconferir e despachar o construtor da volta 2 | onde: CLAUDE.md:250 [nao verificado]

## 1. MESMA CLASSE?

| Bloqueio novo | Anterior em x_1 | Mesma classe? |
|---|---|---|
| x_2.1 — «PDF ainda mistura cadastros» | B1b — «lista mensal pode divergir do arquivo» | **Sim.** Fotografia cadastral incoerente. `app/folha/pdf_export.py:145-150` |
| x_2.2 — «correções com dias sobrepostos» | B1d/B1c — «dois desligamentos na mesma competência podem repetir dinheiro» | **Sim.** `app/folha/services/rescisao_veredito.py:133-145` |
| x_2.3 — «retrato pode encobrir dia sem conta lavrada» | B1c — «HE autorizada desaparece [...] sem incorporação ao dinheiro lavrado» | **Sim.** Retrato tomado como prova de lavratura monetária. `app/ponto/services/dia_pago.py:538-557` |
| x_3.1 — «dois arquivos vigentes podem pagar os mesmos dias» | B1d/B1c — «podem repetir dinheiro» | **Sim.** `app/ponto/services/dia_pago.py:869-874` |
| x_3.2 — «a correção pode escolher o anterior errado» | B1d/B1c — «uma correção da data da saída [pode ser] tratada como geração nova» | **Sim.** Vigência decidida pelo recorte errado. `app/folha/models.py:286-290` |
| x_3.3 — «prova obrigatória da ordem inversa ausente» | B1d/B1c — «dois desligamentos [...] podem repetir dinheiro» | **Não.** Falta de prova obrigatória, relacionada à duplicidade, cuja falha funcional permanece [nao verificado]. `app/folha/tests/test_rescisao_emissao.py:158-164` |

Dispara o laço por classe, com cinco dos seis bloqueios recorrentes. `CLAUDE.md:222-229`.

## 2. QUANTO AFETA?

Contagem de x_6, conforme o anexo fornecido:

| Competência | Desligados | Dias de retrato na rescisão | Dias de retrato nascidos sem conta | Pessoas atingidas |
|---|---:|---:|---:|---:|
| 09/2026 | 39 | 347 | 0 | 0 |
| 10/2026 | 44 | [nao verificado] | [nao verificado] | [nao verificado] |
| 11/2026 | 52 | [nao verificado] | [nao verificado] | [nao verificado] |
| 12/2026 | 37 | [nao verificado] | [nao verificado] | [nao verificado] |
| 07/2027 | 1 | [nao verificado] | [nao verificado] | [nao verificado] |

Fonte: `x_6_contagem_em_producao.md:6-14` (anexo). Total de 173 desligados e 9.844 linhas de retrato na competência 09/2026.

- **Corte:** sete empresas com corte 21, 724 registros de empresa, zero referências a mudanças do corte. Mudanças sem trilha [nao verificado]. `x_6_contagem_em_producao.md:6-7`.
- **Segunda saída:** sete pessoas entre 332 com saída no histórico, seis pares de saídas separados por até 45 dias. Distribuição por competência, dias sobrepostos e minutos duplicáveis [nao verificado]. `x_6_contagem_em_producao.md:8`.
- **PDF:** zero edições registradas do código desde 01/10 e quatro códigos repetidos na mesma empresa. Pessoas efetivamente apresentadas incorretamente, dias e minutos [nao verificado]. `x_6_contagem_em_producao.md:9-10`.
- **Dinheiro exportado pela obra:** zero colaboradores, zero dias pagos pelo novo TXT, zero minutos, nenhuma competência. O aval declara que nenhum arquivo rescisório foi gerado. `x_5_aval_segunda_saida.txt:3`.

**DECIDIDO PELA LEI LACO-MEDE-IMPACTO e ENTRADA-DE-OBRA (2)(3): reduzir | contestavel.** Os casos medidos comportam validação, aviso e lista ao DP. As lacunas da contagem permanecem explícitas. Os bloqueios de dinheiro e de entrega obrigatória continuam exigindo cura. `CLAUDE.md:166-182,250-274`.

## 3. TETO

O contrato determina literalmente «Duas fatias, 2 voltas de correção cada» e «Bloqueio na segunda volta encerra e volta ao Ronald». `x_4_contrato.md`, seção “Vez e teto” (numeração local [nao verificado]).

Resta uma volta na fatia 1. Depois dela, cabem redução ou encerramento. A fatia 2 tem seu próprio teto. `CLAUDE.md:232-234,277-281`.

## 4. DECISÃO DOS SEIS BLOQUEIOS

**(a) Três bloqueios, uma causa — mudança do corte.**

A edição altera o corte cadastral; as janelas passam a usar imediatamente o novo valor. A rescisão procura vigência por data ou competência, enquanto a soma usa datas civis. `app/colaboradores/services/estrutura.py:39-49` · `app/ponto/janelas.py:22-45` · `app/folha/services/rescisao_veredito.py:133-145` · `app/ponto/services/dia_pago.py:869-874`.

As quatro sequências que a cura precisa fechar:

- Corte 21→15, saídas 18/12 e 23/12, ambas corrigidas. O recorte comum inclui 15–18/12. `app/folha/services/rescisao_veredito.py:133-145` (x_2.2).
- Corte 28→21, rescisões de 27/12 e 29/12. Janeiro pode repetir a HE de 26/12. `app/folha/services/rescisao_txt.py:59-110` (x_3.1).
- Mensal vigente de dezembro, corte 28→21, rescisão de janeiro. A consulta mensal omite dezembro. `app/folha/services/rescisao_veredito.py:25-39` (x_3.1).
- Duas rescisões vigentes, corte 28→21 e correção para 27/12. Escolhe A pela data e disputa janeiro com B. A restrição física atual impede dois vigentes naquela competência, mas a prévia autoriza uma operação que termina em erro. `app/folha/services/rescisao_emissao.py:86-95` · `app/folha/models.py:286-290` (x_3.2).

| Saída | Consequência |
|---|---|
| **Recusar a mudança cadastral** | Fecha as quatro sequências na origem. Basta consultar a vigência existente antes de alterar o corte. `CLAUDE.md:179-182` |
| Recusar na geração | Exigiria descobrir quais arquivos anteriores foram atingidos pelo novo recorte, inclusive mensais legados sem lista ou corte histórico. Também deixaria aberta a mudança do cadastro que alimenta os demais leitores. `app/folha/models.py:125-140,248-280` · `app/ponto/janelas.py:48-76` |

**Escolhida a primeira saída.** Em `app/colaboradores/services/estrutura.py:39`, `atualizar_empresa`, travar a entrega também na edição do corte, reler o valor e recusar mudança efetiva havendo mensal ou participante rescisório vigente atingido. Usar a autoridade `competencia_entregue` e a vigência rescisória existente. Considerar também participantes identificados em outra empresa cujo recorte dependa do cadastro alterado. `app/folha/export.py:605-624,674-709` · `app/folha/models.py:286-290`.

A tela e o Django Admin devolvem aviso inteligível. Cadastro novo, edição sem mudança efetiva e empresa sem arquivo atingido continuam permitidos. Quem realmente precisar mudar o corte terá de acertar o acervo com o DP e trazer eventual mudança de regra ao Ronald. Na prática, um mensal histórico vigente pode impedir a alteração, pois o corte atual determina também janelas passadas. `app/colaboradores/views.py:599-647` · `app/colaboradores/admin.py:22-31` · `app/ponto/janelas.py:66-76` · `CLAUDE.md:196-207`.

Reler também a empresa após a trava em `gerar_dominio_txt`, fechando a corrida com edição que preceda a primeira entrega. **Teto: 70 linhas de produto.** RED: quatro sequências pelas portas reais, incluindo Admin, recusa sem alterar cadastro ou acervo e concorrência. `app/folha/views.py:193-216`.

**(b) PDF de validação.** A releitura pelo código já existia, conforme o próprio contrato descreve o tradutor de hoje. A execução no ar e a piora efetiva de incidência estão [nao verificado]. A volta estabilizou classificação e linhas, deixando a releitura do nome no tradutor. `app/folha/validacao_pdf.py:66-74` · `app/folha/pdf_export.py:145-150`.

Cura: fornecer ao tradutor a identidade materializada na classificação, buscar referências da célula por PK dessa fotografia e avisar quando um código identificar ambiguamente participantes. Os quatro códigos repetidos seguem ao DP. Recusa a associação silenciosa de valores de uma pessoa ao nome de outra. **Teto: 35 linhas.** RED em `test_pdf_valida_as_linhas_da_mesma_leitura`, conferindo nome, referência e ambiguidade. `app/folha/tests/test_lista_do_mensal.py:305-310`.

**(c) Retrato.** A origem cria uma linha sem conta, com rubricas zeradas e `detalhe` explícito de ausência de lavratura. O leitor aceita qualquer linha como cobertura. `app/ponto/services/dia_pago.py:538-550` · `app/folha/services/rescisao_txt.py:99-106`.

Cura em `montar_rescisao_txt`: excluir da cobertura comprovada as linhas com aquele marcador de criação, usando a recusa existente `dia_esperado_sem_lavra`. O marcador sobrevive às atualizações do retrato. Preservar a cobertura das linhas anteriormente lavradas. **Teto: 8 linhas.** RED: `test_rescisao_recusa_buraco_diario`, acrescentando retrato real antes da geração e controle positivo de linha legitimamente lavrada. `app/ponto/services/dia_pago.py:604-615` · `app/folha/tests/test_rescisao_txt.py:124-146`.

**(d) Ordem inversa.** O H12 já exclui do mensal o desligado até o fim da janela. Falta provar essa resposta pela porta real depois de uma rescisão vencedora. **Zero linhas de produto adicionais.** RED de entrega: rescisão vence, mensal espera, TXT mensal inclui outra pessoa elegível e exclui a desligada de suas linhas e lista. `app/folha/export.py:1003-1008` · `app/folha/tests/test_rescisao_emissao.py:116-134,158-164`.

## 5. FILA

- **Entra — rubrica não homologada.** Já existe a autoridade mensal. Reusar `_codigos_nao_homologados` com as faltas recortadas fornecidas pela rescisão. A cura fica junto da montagem do item (c). `app/folha/export.py:1184-1208` · `app/folha/services/rescisao_txt.py:117-130`.
- **Entra — fotografia malformada.** Validar a estrutura necessária ao recibo e devolver recusa inteligível, depois da conferência de acesso, sem gravação. `app/folha/services/rescisao_emissao.py:44-70` · `app/folha/services/rescisao_veredito.py:101-105`.
- **Registrado — `NOVO_` órfão.** Achado repetido, em outro escritor. Impacto efetivo [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:109-137`.
- **Registrado — `furo_apurado`.** Interseção com rescisões elegíveis [nao verificado]. `app/ponto/services/dia_pago.py:738-750`.

## 6. LISTA FECHADA PARA O CONSTRUTOR — VOLTA 2

Tetos propostos para esta volta, sob `CLAUDE.md:179-182,277-281`.

| Item | Arquivo e mudança | Teste exigido | Produto | Teste | [nao verificado]
|---|---|---|---:|---:|
| 1 | `colaboradores/services/estrutura.py:39`, `views.py:643`, `admin.py:22`, `folha/views.py:215` — guarda do corte e releitura sob trava | Quatro sequências, duas portas cadastrais e concorrência | 70 | 110 |
| 2 | `folha/validacao_pdf.py:59`, `pdf_export.py:69` — identidade da fotografia e aviso de código ambíguo | `test_lista_do_mensal.py:305` — nome e referência corretos | 35 | 35 |
| 3 | `folha/services/rescisao_txt.py:104` — retrato criado sem conta recusa | `test_rescisao_txt.py:124` — buraco antes/depois do retrato | 8 | 35 |
| 4 | `folha/tests/test_rescisao_emissao.py:158` — prova pela porta mensal real | Ordem inversa, H12 e ausência de duplicidade | 0 | 60 |
| 5 | `folha/export.py:1184`, `services/rescisao_txt.py:117` — mesma homologação e recorte | Rubrica mapeada fora do catálogo; falta posterior à saída | 20 | 30 |
| 6 | `folha/services/rescisao_emissao.py:52`, `rescisao_veredito.py:101` — recusa da fotografia inválida | Chave ausente, estrutura inválida, autorização e acervo intacto | 20 | 25 |
| | **Teto total** | | **153** | **295** |

Caminhos da tabela relativos a `app/`. Os REDs são especificações para o construtor, cuja execução permanece [nao verificado].

A lista cobre os seis bloqueios e a fila incorporável dos dois laudos. O resultado de `verif_e3c` ainda precisa ser colhido e incorporado antes do despacho definitivo [nao verificado].

## 7. PERGUNTAS DE LEI

**0.** O PRINCIPIO exige eliminar os bloqueios, MENOS-E-MAIS determina a trava cadastral, L-002 e L-095 determinam a fonte dos números, L-080 protege a identidade e o aval x_5.1 resolve a segunda saída sem conta de intervalo. `CLAUDE.md:166-182,200-207` · `app/docs/LEIS.md:60,109,115` · `x_5_aval_segunda_saida.txt:5`.

Leitura estática concluída. Hash independente do checkout, execução dos testes e estado efetivo de produção [nao verificado]. [nao verificado]

## 28/12 01:45 · sessao 814b276126f3 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: verde | mudancas de corte: 0 | pessoas com 2 saidas: 7 | dias de retrato com trabalho e sem conta: 0 | proximo: laco | onde: app/colaboradores/models.py:46

```text
sonda_leitura: sonda.py [332593f4d58fff33] no cpuset 4-7, lendo saas_hasner como leitor (LEITURA)

EMPRESAS por dia de corte [(21, 7)]
REGISTROS DE EMPRESA 724 CITAM O CORTE 0 COM VALOR DIFERENTE 0 DATAS []
PESSOAS COM SAIDA NO HISTORICO 332 COM 2 OU MAIS DATAS 7 PARES A ATE 45 DIAS 6 PRIMEIRO REGISTRO 2023-11-12
EDICOES DO CODIGO DOMINIO DESDE 01/10 0
CODIGOS REPETIDOS NA MESMA EMPRESA HOJE 4
LINHAS DE RETRATO POR COMPETENCIA [((2026, 9), 9844)]
DESLIGADOS DESDE 21/08 173 POR COMPETENCIA [((2026, 9), 39), ((2026, 10), 44), ((2026, 11), 52), ((2026, 12), 37), ((2027, 7), 1)]
NA JANELA DA RESCISAO: competencia, linhas de retrato, criadas sem conta, criadas com trabalho e rubrica zero, pessoas
   (2026, 9) 347 0 0 0
```

**Portas de edição**

- Configurações → Empresas → Editar ou Nova empresa. Campo de corte editável. `app/templates/colaboradores/empresa_form.html:53-55` · `app/colaboradores/urls.py:27-29`.
- Permissão `editar_cadastro`, concedida por padrão ao DP e TI, além de superusuários ativos. `app/colaboradores/views.py:597-600` · `app/colaboradores/mixins.py:322-335,374-386`.
- Essa tela salva o corte sem trilha específica de alteração. `app/colaboradores/services/estrutura.py:22-26`.
- Django Admin → Empresas também permite editar o corte, mediante permissões nativas do admin. `app/colaboradores/admin.py:7-19`. Gravação efetiva da trilha nativa em produção [nao verificado].

**Limite da contagem:** zero mudanças registradas no dado fornecido. Mudanças sem trilha e reexecução independente da sonda [nao verificado].

## 28/12 01:42 · sessao d542a97a10f8 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 351f7412c1a6dcb4bc5907de137f7525e8135f45 | proximo: volta B1e | onde: app/folha/services/rescisao_veredito.py:143

### Bloqueios

**1. Dois arquivos vigentes podem pagar os mesmos dias após mudança do corte da empresa.**

- Sequência: corte 28, saída em 27/12, emissão de dezembro com HE de 26/12. Reativar, mudar o corte para 21, desligar novamente em 29/12, com dia lavrado em 28/12. A geração de janeiro inclui novamente 26/12. Ambos os participantes ficam vigentes. `app/colaboradores/services/desligamento.py:315-339`, `app/colaboradores/views.py:643-647`, `app/ponto/janelas.py:22-45`.
- O veredito procura a data da saída ou a competência atual. A soma lê por intervalo civil, inclusive linhas lavradas sob a competência anterior. `app/folha/services/rescisao_veredito.py:133-145`, `app/ponto/services/dia_pago.py:869-874`.
- A mesma lacuna permite repetir dias de um mensal vigente de dezembro na rescisão de janeiro após mudança do corte. `_mensais` consulta exclusivamente o mês e ano atuais. `app/folha/services/rescisao_veredito.py:25-38`.
- Teste que falharia: emissão real das duas saídas, com mudança do corte, exigindo ausência de sobreposição. Variante com mensal vigente anterior. `app/folha/tests/test_rescisao_emissao.py:84-94` cobre somente competências sem esse recorte sobreposto.

**2. A correção pode escolher o anterior errado e terminar em IntegrityError.**

- Emitir A, saída 27/12, competência dezembro. Reativar e emitir B, saída 29/12, competência janeiro, ainda com corte 28. Alterar o corte para 21 e corrigir a saída para 27/12, com lavratura suficiente e motivo. Agora 27/12 pertence a janeiro, mas o veredito escolhe A pela data exata, ignorando B. `app/folha/services/rescisao_veredito.py:137-159`.
- A prévia permite gerar. O escritor substitui A e tenta liberar o sucessor em janeiro, onde B continua vigente. A restrição física impede o ato e o atomic desfaz a gravação. `app/folha/services/rescisao_emissao.py:86-95`, `app/folha/models.py:288-290`.
- Teste que falharia: ampliar o caso de preferência pela mesma data para executar a correção pela porta e exigir resposta de negócio conforme o aval. Hoje o teste encerra antes da escrita. `app/folha/tests/test_rescisao_veredito.py:218-228`, `x_4_aval_da_segunda_saida.txt:5`.

**3. Prova obrigatória da ordem inversa ausente.**

- Com cadastro estável, H12 exclui do mensal quem tem desligamento até o fim da janela. Contudo, a tela mensal carrega a empresa antes da trava de entrega. A conservação dessa resposta sob alteração concorrente do corte permanece [nao verificado]. `app/folha/export.py:1003-1008`, `app/folha/views.py:193-216`.
- O teste existente fabrica o mensal vencedor e verifica somente a espera da emissão rescisória. Falta emissão vencedora seguida da porta mensal real, conferindo H12 e ausência de duplicidade, conforme exigido no pedido E2b. `app/folha/tests/test_rescisao_emissao.py:158-164`, `app/folha/tests/test_rescisao_veredito.py:37-43`.
- Bloqueio por entrega obrigatória incompleta, nos termos de `CLAUDE.md:166-171`. Falha funcional da ordem inversa com cadastro estável [nao verificado].

### Demais verificações

- **Dobro:** dois operadores e correções sucessivas são serializados. Trocas de código e empresa preservam a identificação por PK no mensal da mesma competência. `app/folha/services/rescisao_veredito.py:25-38,148-159,233-247`.
- **Fotografia:** compara integralmente identidade, recorte, linhas ordenadas, exclusões, avisos, recusas, situação, referências mensais, marca e vigente. As linhas gravadas vêm da montagem relida, com CRLF da fonte única. `app/folha/services/rescisao_veredito.py:72-98`, `app/folha/services/rescisao_emissao.py:60-90`, `app/folha/export.py:571`.
- Histórico completo, instante da consulta e opções do ato ficam fora da fotografia. As opções são guardadas separadamente no recibo. Uma fotografia válida de outra pessoa diverge pelo PK. `app/folha/services/rescisao_veredito.py:78-105`.
- **Repetição:** a recomposição exige sucessor ainda vigente e vínculo com a versão-base. Motivo diferente sozinho permite a mesma cópia. `_mesmo_conteudo` compara identidade, recorte, linhas e informativos, após as guardas atuais. `app/folha/services/rescisao_veredito.py:148-161`, `app/folha/services/rescisao_emissao.py:27-31,60-77`.
- Correção sem mudança devolve `status='copia'`, sem novo arquivo ou trilha. B1f dispõe dessa resposta para informar o DP. `app/folha/services/rescisao_emissao.py:23-24,75-77`.
- **Vigência:** a troca intermediária respeita a restrição condicional. Falha no último passo ou na trilha desfaz toda a operação. O bloqueio 2 impede a conclusão da correção, mas preserva o acervo anterior. `app/folha/services/rescisao_emissao.py:34,86-101`.
- **Travas:** empresas por PK crescente, depois pessoa. Marca paga, cartório e HE seguem ordem compatível. A edição cadastral trava a pessoa antes do save. Nenhum ciclo adicional identificado nesses caminhos. `app/folha/services/rescisao_veredito.py:222-247`, `app/folha/services/competencia_paga.py:101`, `app/ponto/services/cartorio.py:1073-1099`, `app/ponto/portas/he.py:151-167`, `app/colaboradores/services/colaborador.py:152-161`.
- **Permissão e trilha:** conta inexistente, inativa, ação retirada ou pessoa invisível antes da releitura são barradas. Geração e correção registram ator, anterior, sucessor, recibo e motivo, com trilha estrita no atomic. `app/colaboradores/mixins.py:231-258,315-325`, `app/folha/services/rescisao_emissao.py:44-58,97-101`, `app/core/observ.py:110,137-152`.
- **Migration 0015:** aditiva sobre a 0014, com reversão de estado preservando acervo físico. Uma instalação física da versão antiga da 0015 seria recusada por falta do recibo ou divergência da restrição. Existência dessa instalação em produção [nao verificado]. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:12-51,74-143`.
- **Mensal e exportada:** o escritor novo grava exclusivamente as entidades rescisórias e a trilha. Conservação de linhas, bytes e hash tem teste próprio, cuja execução nesta leitura está [nao verificado]. `app/folha/services/rescisao_emissao.py:83-101`, `app/folha/tests/test_lista_do_mensal.py:240`.
- **Contrato B1f:** estão disponíveis recusa, prévia modificada, emissão e cópia, com dados para identificar o arquivo anterior e os dias a acertar. Os bloqueios 1 e 2 deixam decisões de vigência sem resposta segura do servidor. `app/folha/services/rescisao_emissao.py:35-101`, `app/folha/services/rescisao_veredito.py:195-204`.
- **Testes:** as asserções de identidade, unicidade, correção integral, repetição, permissão e rollback correspondem ao pedido. O conserto do relógio usa `montar_cena` nas classes vizinhas. RED executado e mutantes mortos, por conferência independente, [nao verificado]. `app/folha/tests/test_rescisao_emissao.py:64-198`, `app/folha/tests/test_rescisao_esquema.py:82-101`, `app/folha/tests/test_rescisao_txt.py:31-37`.

### Fila

- **B1f — fotografia malformada:** ausência de `rescisao_vigente` ou estrutura inválida pode levantar exceção antes da autorização e da resposta de negócio. Nenhuma gravação ocorre nesse caminho. A borda precisa devolver recusa inteligível. `app/folha/services/rescisao_emissao.py:51-58`, `app/folha/services/rescisao_veredito.py:101-105`.

Impacto em produção, quantidade de pessoas atingidas e minutos duplicáveis [nao verificado].

## 28/12 01:41 · sessao 4b1aec10cb1b · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit 332c0bef7bc6b521ca569799c24e16918993f20f | proximo: encerra a fatia e volta ao Ronald | onde: app/folha/validacao_pdf.py:70

**Bloqueios**

1. **B1b — PDF ainda mistura cadastros. Mesma classe do bloqueio 1 de x_4.** Abrir o PDF com Ana, código 127. Após a classificação, editar Ana para 456 e atribuir 127 a outra pessoa sem fechamento. O TXT conserva a linha de Ana, mas o tradutor consulta novamente o cadastro e apresenta o nome da outra pessoa junto dos valores e da referência de Ana. `app/colaboradores/views.py:1589-1598` · `app/folha/pdf_export.py:145-150` · `app/folha/validacao_pdf.py:66-74,103-118`.
   - RED: ampliar `test_pdf_valida_as_linhas_da_mesma_leitura` para conferir também nome e referência apresentados. Hoje o teste confere somente o texto entregue ao tradutor. `app/folha/tests/test_lista_do_mensal.py:305-310`.

2. **B1d — mudança do corte permite correções com dias sobrepostos. Mesma classe do bloqueio 4 de x_4.** Com corte 21, gerar saída de 18/12 na competência 12 e, após reativação, saída de 23/12 na competência 01. Mudar o corte para 15 e recalcular. Corrigir a saída de 18/12 substitui o primeiro arquivo, pela preferência da mesma data, e passa a emitir na competência 01. Corrigir depois a saída de 23/12 substitui o segundo arquivo e inclui novamente 15–18/12. Os dois participantes podem permanecer vigentes. `app/colaboradores/views.py:613-646,1683-1720` · `app/ponto/views.py:1254-1280` · `app/folha/services/rescisao_veredito.py:80-140` · `app/folha/models.py:286-289`.
   - RED: ampliar `test_mesma_data_em_outra_competencia` com os dois arquivos e as duas correções, havendo rubrica lavrada no intervalo comum. O aval não fecha essa combinação. Dúvida de dinheiro bloqueia. `app/folha/tests/test_rescisao_veredito.py:200-208` · `CLAUDE.md:166-172`.

3. **B1c — retrato pode encobrir dia sem conta lavrada. Mesma classe do bloqueio 3 de x_4.** Mensal entregue sem a pessoa desligada, com fechamento, batida e grade num dia sem lavratura. O comando `lavrar_dias_pagos` pode criar nesse dia uma linha de retrato com rubricas zeradas. A rescisão considera preenchida a cobertura pela existência da linha e, havendo outra rubrica emitível, libera o TXT. `app/ponto/management/commands/lavrar_dias_pagos.py:120-125` · `app/ponto/services/dia_pago.py:538-550` · `app/folha/services/rescisao_txt.py:93-125`.
   - RED: ampliar `test_rescisao_recusa_buraco_diario`, executando o retrato antes da montagem e mantendo a expectativa de recusa por dia sem lavratura. `app/folha/tests/test_rescisao_txt.py:120-142`.

**Fila**

- **B1b:** permanece o arquivo `NOVO_` em disco quando falha a gravação da lista. `app/folha/management/commands/regerar_txt_dominio.py:109-137`.
- **B1c:** permanece a emissão de rubrica mapeada fora do catálogo homologado. Efeito na importação [nao verificado]. `app/folha/export.py:1123-1129` · `app/folha/services/rescisao_txt.py:117-125`.
- **B1c:** `furo_apurado` ainda pode avançar o carimbo sem incorporar HE. Caso expressamente excluído da volta em x_5. A interseção com desligamentos elegíveis após retroceder a data de início está [nao verificado]. `app/ponto/services/dia_pago.py:738-750` · `app/folha/services/rescisao_txt.py:35-40`.

**Demais conferências**

- **Bloqueio 1:** fechou na montagem mensal e no escritor da lista, inclusive para participantes sem linha. Comando, PDF quanto às linhas, vigia e simulador compartilham os fechamentos materializados. A tela mensal já compartilhava a apuração. `app/folha/export.py:808-873` · `app/folha/views.py:268,311` · `app/folha/management/commands/regerar_txt_dominio.py:92-94` · `app/folha/services/vigia_txt.py:231-233` · `app/folha/management/commands/simular_folha.py:134-154`.
- **Bloqueio 2:** fechado na classe. Ausência em lista retrospectiva permanece desconhecida. Presença continua reconhecida. `app/folha/services/rescisao_veredito.py:34-39,93-106`.
- **Bloqueio 3:** fechado no caso original. Retrato conserva a HE excluída. Lavratura posterior retira a autorização do informativo, inclusive quando absorvida pela jornada normal. Retrato posterior a uma lavratura legítima também conserva o aviso de incorporação incerta, conforme x_5. `app/folha/services/rescisao_txt.py:33-43` · `app/folha/tests/test_rescisao_txt.py:325-365`.
- **Bloqueio 4:** fechado com corte estável. Outra saída recusa, devolve o participante vigente e informa o intervalo. Correção exige motivo, monta a pessoa inteira e continua sujeita ao mensal vigente. Mesma data conserva a preferência pela segunda via. `app/folha/services/rescisao_veredito.py:86-140`.
- **Mensal:** ordem SQL equivalente para competência fixa, mesmas rubricas, CRLF e SHA-256. O simulador ordena suas linhas e conserva seu hash próprio. Igualdade de bytes para empates de nome e para o acervo real [nao verificado]. `app/ponto/models.py:489` · `app/folha/export.py:557-584,808-873` · `app/folha/management/commands/simular_folha.py:142-154`.
- **Ordem dos itens:** Python pode alterar a associação de matrícula repetida no PDF e no motivo do vigia, pois ambos sobrescrevem a chave. Diferença efetiva de ordenação no banco [nao verificado]. `app/folha/export.py:924-926` · `app/folha/validacao_pdf.py:72-74` · `app/folha/services/vigia_txt.py:110-116`.
- **Anterior:** preservada a decisão pelo mensal e a busca da rescisão pela mesma data. Recebe legitimamente a correção da incerteza histórica. `app/folha/services/rescisao_veredito.py:80-116`.
- **E1:** edição pela permissão `editar_cadastro`. Aceita retroceder a data, registra ator, antes e depois, preserva campo omitido e limpa mediante vazio explícito. Falha da trilha desfaz a alteração. `app/colaboradores/views.py:599-602,630-665` · `app/colaboradores/services/estrutura.py:19-49`.
- **Admin:** nenhum campo editável do formulário foi perdido na criação. Os campos concretos presentes em `cleaned_data` seguem pela porta. Os dois campos protegidos conservam seus defaults. Migration aditiva, anulável e sem preenchimento retroativo. `app/colaboradores/admin.py:20-31` · `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:99-117` · `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py:4-12`.
- **Trava:** atualização da data e veredito travado usam a mesma trava da empresa. O leitor recebe o cadastro relido após as travas. `app/colaboradores/services/estrutura.py:39-49` · `app/folha/services/rescisao_veredito.py:148-161`.
- **Exportada:** nenhuma nova escrita monetária encontrada. A complementação dos metadados da lista legada permanece a exceção autorizada. `app/folha/models.py:233-245` · `app/folha/services/rescisao_veredito.py:60-140`.
- **Testes:** os REDs fornecidos cobram as respostas literais dos quatro casos originais, e o E1 cobre permissão, auditoria, omissão e precedência. As lacunas decisivas são as extensões indicadas nos três bloqueios. `app/folha/tests/test_lista_do_mensal.py:217-330` · `app/folha/tests/test_rescisao_veredito.py:73-87,141-229` · `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:49-198`.

Execução dos REDs, mutantes, produção e confirmação independente do commit [nao verificado]. Leitura somente, conforme solicitado. [nao verificado]

_7807 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
