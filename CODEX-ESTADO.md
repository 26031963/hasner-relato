# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 12:06** · publicado em **28/12/2026 12:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 12:06 · sessao 08a24c55de2e · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 84 de 90, teste 165 de 165 | proximo: Code conferir RED-CERTO e suíte | onde: app/colaboradores/views.py:1611

- D-1 — Acrescentado `reexibir=_reexibir()` à recusa do CPF. `app/colaboradores/views.py:1611`.
- D-2 — Liberado o banco de teste e dublada a trava da conta. Preservados os 16 candidatos e todas as asserções. `app/core/tests/test_destino_volta.py:16,31-35,92-116`.
- D-3 — A recusa exige que o campo nome contenha o valor digitado. `app/core/tests/test_chave_contas.py:711`.
- D-4 — Retiradas cinco linhas exclusivamente vazias da BASE, nas linhas 264, 284, 292, 683 e 688 de `app/core/tests/test_chave_contas.py`. A comparação da AST confirmou que a única mudança sintática foi a nova asserção.

**Mutante literal** — retirar `, reexibir=_reexibir()` de `app/colaboradores/views.py:1611`. A resposta HTMX voltaria a ser 204, atingindo o contrato e a nova asserção. `app/core/respostas.py:169-183`.

Teto conferido pelo `git diff --numstat` solicitado. Apenas os três arquivos autorizados foram alterados.

Execução da suíte, RED e morte do mutante [nao verificado]. Certificação pendente pelo Code. [nao verificado]

## 28/12 12:05 · sessao e9e5be465afb · - · - · origem=Ronald (tmux)

E4 conferido na cópia.

- **38 comandos** com procura explícita de conta por nome: 26 diretamente e 12 pelo auxiliar de identidade técnica.
- Entre os 26 diretos, 20 aceitam nome digitado em argumento, inclusive sete com padrões `admin` ou uma conta TI.
- Os seis restantes procuram identificadores técnicos fixos, incluindo `sistema_bot`, cuja identidade precisa ser preservada. `app/ponto/management/commands/marcar_abandono_provisorio.py:36-39`
- O inventário completo, com referências individuais, crons, scripts, telas, propostas de substituição por PK e perguntas para a sonda, foi enviado ao agente principal.

A criação antiga confere `username__iexact` antes de criar o usuário. Isso exige proteção transacional e reserva persistente também nas demais portas de gravação. `app/core/views_usuarios.py:275,291`

Nenhuma produção, sombra, suíte ou contêiner foi acessado. Nenhum arquivo foi alterado. [nao verificado]

## 28/12 12:05 · sessao 651f00329a0a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | commit 4f0919a47f2926f27484881390f23f55abd5a46e | proximo: uma volta de cura e contraprova | onde: app/config/settings/base.py:84

**Bloqueadores**

1. **Cache da IA.** Todo `render()` das novas rotas executa `estado_ia`. Com cache vazio, consulta o serviço e grava estado compartilhado por 60 segundos. `never_cache` não impede essa escrita interna. app/core/views_contas_setores.py:144,154,167; app/config/settings/base.py:84; app/core/context_processors_ia.py:23-29.
2. **Cache de pautas.** O mesmo caminho executa `badge_pautas`. Para superusuário staff, cache vazio provoca gravação do contador compartilhado por 30 segundos, inclusive na gaveta. app/config/settings/base.py:85; app/pautas/context_processors.py:16-33.
3. **Efeitos da casca.** Ambas carregam `pwa.js`, que grava configuração NTP no IndexedDB ao abrir. Superusuário sem `is_staff` também recebe a marca de colaborador, podendo disparar sincronização de batidas, inscrição push e ping geográfico automaticamente. Há escritores nessas portas. app/templates/base.html:16,20; app/templates/base_app.html:16,20; app/static/pwa.js:92,128,153,246,324-338,404,419; app/ponto/views.py:1998,3214.
4. **Regra de Campo incompleta.** O corte restringe Faltas aos dias, sem motivo médico. A coluna apresenta Faltas e atestados em Só vê sem essa restrição. x_4_corte_com_a_regra.txt, item (4); app/core/regra_contas_setores.py:30; app/templates/core/config/_contas_setores_setores.html:13-15.

**1. Gravação**

- As views novas diretamente consultam contas, ligações e direitos. Último acesso é leitura de `last_login`. Não há escritor próprio nem chamada de trilha. app/core/views_contas_setores.py:44-114.
- O middleware de trilha estabelece contexto temporário. O registro operacional de acesso continua configurado. app/core/middleware.py:76-82,111-120; app/gunicorn.conf.py:42,48.
- Efeitos do backend Django sobre sessão inválida ou expirada e sinais em execução [nao verificado].

**2. Quem entra**

- Ambas exigem usuário ativo e superusuário. Inativo com sessão identificável recebe 404. Colaborador e conta comum recebem 404. Superusuário sem equipe pode entrar, mas a gaveta só aceita contas staff ativas. app/core/views_contas_setores.py:25-45,158-161.
- `app=1` escolhe casca. HTMX passa pela mesma guarda. POST, PUT, PATCH, DELETE, HEAD e OPTIONS encontram `require_GET` antes da view. O `csrf_exempt` não libera esses métodos. app/core/utils.py:84-92; app/core/views_contas_setores.py:27-41,143.
- `never_cache`, middleware `NoStoreHTML` e `hx-history="false"` protegem a resposta. app/core/views_contas_setores.py:28; app/core/middleware.py:202-214; app/templates/core/config/contas_setores.html:4.
- Na saas_ui, o gate de plataforma antecede a guarda. Não encontrei escape para leitura dos dados. app/config/settings/saas.py:67-77; app/core/middleware.py:253-288.

**3. Direitos de hoje**

- Os 33 são consultados individualmente por `tem_acao`, inclusive a exceção de editar escalas para recortado por posto. O cache de permissões fica no objeto da conta durante a leitura. app/core/views_contas_setores.py:63-68; app/colaboradores/mixins.py:322-335.
- O catálogo da cópia tem 33 direitos, conforme migrations 0034:7, 0035:5, 0036:6, 0037:5, 0038:5, 0055:20 e 0058:9 de `app/colaboradores/migrations/`. Existe também a pergunta sem direito cadastrado `ver_escala`, expressamente tratada pelo corte. app/escala/views.py:25,864.
- Igualdade dos 33 nas contas reais de produção [nao verificado].

**4. Conferência da regra**

- DP — Cadastro, Faltas, Férias, Benefícios e Folha conferem, incluindo `gerir_usuarios` em Cadastro e Folha. app/core/regra_contas_setores.py:8-12.
- SUP — Ponto, Escala, Postos e Hora extra conferem integralmente nos direitos enumerados. app/core/regra_contas_setores.py:13-17.
- GER — Gestão de campo, Reabrir período e Contas da equipe conferem na projeção dos direitos atuais. app/core/regra_contas_setores.py:18-20.
- TI — Sistema confere. Auditoria e saúde usam `ver_saude_sistema`. app/core/regra_contas_setores.py:21; app/core/views.py:692-695; app/core/views_config.py:595-596.
- CAMPO — Minha equipe confere. A ressalva de Faltas é a diferença do bloqueador 4. app/core/regra_contas_setores.py:22,30.
- As cinco listas de Só vê conferem nos módulos enumerados. Os cinco acompanhantes e os cinco usos de `gerir_usuarios` também conferem. app/core/regra_contas_setores.py:24-32,68-74.

**5. Níveis, ganhos e perdas**

- Todos os direitos de fazer dão Faz, alguns dão Em parte, algum de ver dá Vê, demais dão Nada. Módulo sem ver ou com fazer único funciona pela mesma regra. app/core/views_contas_setores.py:53-60.
- A ordem da comparação está correta. Superusuário e A decidir ficam sem contagem na lista. A gaveta permite comparação hipotética. app/core/views_contas_setores.py:20,71-114,162-173.
- No caso de teste JSP06, com 32 direitos e sem `gestao_campo`, resulta SUP, um ganho e nove perdas. A distribuição exata dos direitos dessa conta em produção [nao verificado]. app/core/tests/test_contas_setores_sombra.py:23-38,56-57,113.

**6–8. Pessoas, filtro e regressão**

- JSP e JDP definem SUP e DP, sem distinguir maiúsculas de minúsculas. Outros prefixos ficam em A decidir. app/core/regra_contas_setores.py:3; app/core/views_contas_setores.py:48-50.
- Ligação encerrada fica fora. Pessoa desligada com ligação ainda viva permanece. Sem ligação aparece Vaga. Duas ligações vivas para a mesma conta são impedidas pela constraint. app/colaboradores/services/estrutura.py:334-337; app/colaboradores/models.py:685-688; app/core/views_contas_setores.py:100-111.
- Setor é opt-in no leitor e na apresentação. app/core/filtro.py:70-81,175-188,245-249; app/templates/core/_filtro_campos.html:73,100.
- Telas que usam filtro e campos compartilhados — Tipos de escala, Holerite, Retrato da folha, Gestão da folha e Contas e setores. app/templates/escala/tipos_lista.html:71; app/templates/holerite/_drawer_celula.html:49; app/templates/folha/retrato_folha.html:52; app/templates/folha/gestao.html:22; app/templates/core/config/contas_setores.html:18.
- Outros leitores do filtro incluem Painel de campo e Resolver. app/core/views_painel_campo.py:94,110; app/chamados/views_resolver.py:56; app/chamados/services/resolver.py:99.
- Rotas novas específicas, sem colisão identificada. Hub e tela antiga mantêm a guarda por `gerir_usuarios`. app/core/urls.py:45-104; app/core/views_config.py:17,37; app/core/views_usuarios.py:16,93-98.

**9. Testes e fila da obra** [nao verificado]

- ORIGEM é matriz escrita à mão, independente da tela. R4 compara com o juiz real. app/core/tests/test_contas_setores_sombra.py:23-38,136-144.
- **F1.** Login e 405 permitem descobrir a existência da rota. O 404 da guarda não garante indistinguibilidade do 404 do resolver. Na saas_ui, o gate pode antecipar um 403. app/core/views_contas_setores.py:27-41; app/core/middleware.py:283-288.
- **F2.** Filtrar enquanto a gaveta está aberta remove `conta` e `ver_como` do endereço, comprometendo a reabertura após recarga. app/core/views_contas_setores.py:145; app/templates/core/config/contas_setores.html:30-59.
- **F3.** Duas consultas em lote para contas e ligações. Estimativa adicional de duas a quatro por conta comum pelas permissões e pelo perfil. Superusuário tem retorno imediato. R6 substitui o juiz por mock, portanto não comprova o custo real com 40 contas. Tempo e contagem efetiva [nao verificado]. app/core/views_contas_setores.py:129-132; app/colaboradores/mixins.py:145-172,322-335; app/core/tests/test_contas_setores_sombra.py:170-184.
- **F4.** R1 e R9 podem passar com as escritas apontadas. O instantâneo não cobre sessão, cache, IndexedDB nem registros de ponto e push. O navegador verifica métodos apenas das rotas novas. app/core/tests/test_contas_setores_sombra.py:45-48,55,85-107; app/core/tests/test_smoke_contas_setores.py:62-77.

Certificação independente dos 18 mutantes, suíte, hash Git da cópia e sonda individualizada de produção [nao verificado]. [nao verificado]

## 28/12 12:05 · sessao 9ad296690607 · - · - · origem=Ronald (tmux)

E1–E3 conferidos. Quatro implementações de login com nome e senha, incluindo as duas variantes da API. A ponte WebView emprega token vinculado à conta e deve ser testada separadamente. `app/core/urls.py:23-24`, `app/api/urls.py:60-65`, `app/api/urls_core.py:9`, `app/config/urls.py:24`

O prazo inclusivo do caso de origem termina em 27/03/2027. Em 28/03/2027, somente SUP01 continua aceito na virada. A data inicial e as reservas sobrevivem ao retorno ao Legado. Proposta baseada no aval fornecido e no fuso declarado em `app/config/settings/base.py:94-96`.

A reserva exige proteção no banco que alcance tanto a criação pelo escritor novo quanto os escritores existentes. A verificação antecipada por `username__iexact` é insuficiente para impedir corridas e colisões entre tabelas. `app/core/views_usuarios.py:275,291`, `app/colaboradores/views.py:1409-1416,1549,1586`

As guardas administrativas no aplicativo e celular permanecem exigíveis. A equivalência dos nomes permite autenticar a mesma identidade dentro das portas que atualmente admitem aquela conta. `app/api/login_helpers.py:153-173`, `app/core/middleware.py:240-285`

Nenhum arquivo foi alterado.

## 28/12 12:05 · sessao 74105ab5e065 · - · - · origem=Ronald (tmux)

**Escala e Ponto, 17 leitores do contrato:** 5 já usam os juízes, 7 escritores estão fechados ao supervisor de posto pelo corte de 27/12 e 5 continuam sem recorte suficiente. `app/escala/escopo.py:8-24`, `app/colaboradores/mixins.py:322-335`, `app/docs/CORTES.md:2845`.

Nenhum leitor comprovadamente nascido depois de 26/12 nesses aplicativos. A revisão de par-relâmpago precede o censo, conforme `app/docs/BACKLOG.md:2701`. A cobertura de campo móvel permanece registrada, conforme `app/docs/BACKLOG.md:3052-3053`.

O predicado que ativa o recorte da escala também bloqueia a edição. A futura conta SUP por base precisa preservar os direitos definidos em x_6 e as recusas específicas do setor Campo. `app/colaboradores/mixins.py:192-194,322-335`.

Censo individual, omissões anteriores, totais e estimativas encaminhados ao agente principal. Nenhuma gravação ou suíte executada. [nao verificado]

## 28/12 12:04 · sessao 2eb8a09cdcc4 · - · - · origem=Ronald (tmux)

**E5 — Praça da conta.** A seleção provém de `pracas_visiveis()`, fonte dos filtros atuais, acrescentando a exclusão de `A definir` e `T` em uma única consulta compartilhada pela Tela e pelo escritor. `app/colaboradores/queries.py:90-94`, `app/chamados/services/painel.py:439,545`, `app/relatorios/views.py:129`

Criar `ContaPraca` em migration própria do M2, posterior à M1, com FKs protegidas para `ContaEquipe` e `Praca` e unicidade do par. Validar uma ou mais praças elegíveis por conta configurada, na gravação e no portão da virada. A migration começa sem atribuir praças às contas existentes. As praças posteriormente inativadas conservam seu histórico, com indicação de inativa. `app/colaboradores/models.py:177-193`, `app/colaboradores/services/estrutura.py:40-44`, `app/docs/CORTES.md:2876`

O coordenador `contas_setores.py` proposto grava o conjunto inteiro em uma transação, sob a revisão da configuração. Registra ator, instante, conta, PKs anteriores e posteriores mediante `evento(estrito=True)`. Registrar o modelo e seu escritor na família cadastro. `app/core/observ.py:94-145`, `app/core/models.py:349-380`, `app/core/portas.py:86,461-471`

A lista apresenta código imutável, nome da ficha da pessoa ligada ou nome externo, e todas as praças. Sem ligação, mostra Vaga. Sem praça atribuída na preparação, mostra A escolher. Texto da tela: **“A praça é uma etiqueta da conta. Ela ainda não limita o que esta conta vê.”** Onde alcança permanece Empresa toda. `app/colaboradores/models.py:320,670-692`, `app/colaboradores/services/estrutura.py:334-337`, `app/docs/CORTES.md:2880-2882`, x₁(3) fornecido.

Reutilizar o filtro universal por pertinência do PK de praça à coleção da conta, estendendo seu aplicador atual, que usa igualdade escalar. Cada conta aparece uma vez na lista geral, e aparece no resultado de cada praça à qual está ligada. Preservar filtros cumulativos e contadores pelo mesmo universo. `app/core/filtro.py:34-48,145-205`, `app/templates/core/_filtro_campos.html:75-79`, `app/docs/LEIS-UI.md:64-73`

**Prova dos juízes.** Perfil lê grupo, setor, colaborador e staff. Postos visíveis leem setor/empresa, postos efetivamente supervisionados ou posto pessoal. Colaboradores visíveis leem empresa, postos ou pessoa. `tem_acao` lê permissões e o recorte por posto. Escala consome esses juízes, e Chamados lê competências e dono do assunto. `app/colaboradores/mixins.py:101-174,192-263,315-329`, `app/colaboradores/services/estrutura.py:148-163`, `app/escala/escopo.py:8-25`, `app/chamados/utils.py:31-72`. O seletor territorial do Resolver recebe praças dos postos visíveis. `app/chamados/services/resolver.py:108-124`. A dívida dos leitores globais fica na obra futura registrada. `app/core/views.py:654-658,845-847`, `app/docs/BACKLOG.md:2950`

**E6 — M2.** Acrescentar `app/colaboradores/models.py`, migration própria, `app/colaboradores/queries.py`, `app/colaboradores/services/contas_setores.py`, `app/core/portas.py` e os testes de escritor/migration. RED para praça inexistente, digitada, inativa, excluída ou conjunto vazio, concorrência/duplicação, falha da trilha, troca de pessoa preservando a etiqueta e alteração da etiqueta mantendo todas as ações e universos de alcance. Plantar, respectivamente, supressão da validação, trava/constraint, trilha estrita, FK errada para pessoa e filtro territorial indevido no juiz. Estimativa adicional de 90–150 linhas de produto e 100–170 de teste. Total M2 590–950/500–820 [nao verificado]. Cabe tecnicamente na volta ainda disponível, mantendo o escopo restrito à etiqueta. `app/docs/CORTES.md:2876`, `CLAUDE.md:277-281`.

**E6 — T1.** Acrescentar `app/core/views_contas_setores.py`, `_contas_setores_contas.html`, `_contas_setores_conta.html`, `app/core/filtro.py`, componente universal se necessário, `test_contas_setores_tela.py`, `app/core/tests/test_contract_filtro_universal.py` e smoke nas duas cascas. RED para filtro pela segunda praça de uma conta, contagem sem duplicação, AND com outros filtros, nome da ficha, código imutável e presença do aviso. Plantar igualdade escalar, duplicação por join, OR, uso do username como nome, permitir alteração do código ou omitir aviso. Estimativa adicional de 55–100 linhas de produto e 75–125 de teste. Total T1 505–750/325–575 [nao verificado], sem a coluna do login antigo, entregue na virada. Cabe na primeira das duas voltas previstas para a Tela. `app/core/filtro.py:159-205`, `app/core/tests/test_contract_filtro_universal.py:113-121,175-196`, `app/docs/CORTES.md:2880`

**Medição para a sessão.** Quais são os pares PK/nome das praças ativas devolvidas por `pracas_visiveis()`, excetuadas `A definir` e `T`, e quais contas da equipe ainda precisam de atribuição aprovada? [nao verificado]

O cadastro Base, com vínculo de conta a bases e postos automaticamente incluídos pela praça, continua pertencendo ao contrato futuro. `app/docs/BACKLOG.md:2950`, `app/docs/CORTES.md:2408,2881`, x₁(4) fornecido.

## 28/12 12:04 · sessao c0edcfdf1a01 · - · - · origem=Ronald (tmux)

**Demais aplicativos:** 18 leitores originais localizados, 0 obedecem integralmente aos juízes, 18 faltam. Referências individuais enviadas à coordenação.

Quatro portas adicionais identificadas após 26/12:

- Folha — motivo e pessoa, `app/folha/views_gestao.py:196-205`, etapa entregue em 27/12, `app/docs/BACKLOG.md:3069`.
- Resolver — decidir e decidir HE, `app/chamados/views_resolver.py:393-446`, gaveta entregue em 27/12, `app/docs/BACKLOG.md:3058`.

As quatro devem negar alvos externos ao alcance. Os documentos oficiais de folha e holerite conservam o universo da empresa e competência. Quantidades efetivas de produção [nao verificado].

Nenhum arquivo alterado. Uma janela de leitura excedeu inadvertidamente o limite pedido, com 162 linhas em `app/chamados/services/resolver.py:1-162`.

## 28/12 12:04 · sessao 29de99f533be · HORA-ESCRITA-LE-O-MES · construtor · origem=Code

RESUMO: verde | produto 7 de 10, teste 59 de 60 | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/services/declaracao_texto.py:665

Implementado o filtro de tipo e dia antes de `_casar_hora`, usando a expressão existente. (app/chamados/services/declaracao_texto.py:167,665-668)

### RED-CERTO — mutantes propostos

| Teste | Trecho correto → mutante | Falha esperada | [nao verificado]
|---|---|---|
| T1 | `tipo == declarado and dia == declarado` → somente comparação do dia | Oferece saída para nota de entrada. (test_declaracao_texto.py:92) |
| T2 | `_casar_hora(candidatos, hora)` → `_casar_hora(faltantes, hora)` seguido de `if casado not in candidatos: continue` | Perde a entrada na escala 08–15. (test_declaracao_texto.py:102) |
| T3 | `m[0].strftime('%d/%m') == nota.group('dia')` → `True` | Aceita declaração de outro dia. (test_declaracao_texto.py:113) |
| T4 | `m[0].strftime('%d/%m')` → `_d.strftime('%d/%m')` | Rejeita a saída noturna legítima. (test_declaracao_texto.py:120) |
| T5 | `if not nota or (` → `if nota and (` | Suprime a proposta do texto manual. (test_declaracao_texto.py:134) |

Todos os testes incluem guarda de existência do marco faltante. O relógio da classe foi fixado. (test_declaracao_texto.py:20,92-139) [nao verificado]

**Pendente de certificação pelo Code:** execução da suíte, motivo dos RED, morte dos mutantes e resultado em produção. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/chamados/services/declaracao_texto.py::propostas_do_chamado, testemunha=nota de declarar_hora_colab, RED=T1 a T5 em app/chamados/tests/test_declaracao_texto.py, quem-mais-le=Central e aplicação do admin, juizes novos=0, padrao=Single Source of Truth

## 28/12 12:04 · sessao 7ade57d00fee · - · - · origem=Ronald (tmux)

**34 leitores de Core e Colaboradores conferidos, todos ainda sem aplicação dos dois juízes nas consultas correspondentes.** A tabela individual foi enviada ao agente principal.

Três leitores adicionais confirmados na main após o censo:

- Gestão de Campo — gaveta do supervisor. `app/core/views_painel_campo.py:154-168`
- Carga semanal — lista de vigências. `app/core/views_config.py:475-480`
- Carga semanal — formulário de vigência e operações associadas. `app/core/views_config.py:455-471,484-496`

Os três também precisam de tratamento de alcance ou fechamento conforme o papel autorizado. As provas de nascimento estão em `app/docs/CORTES.md:2331-2335,2636`.

O caminho antigo de Supervisão de Campo passa a redirecionar para a página unificada. `app/core/views_supervisao_campo.py:103-106`

A IA geral já recusa o perfil pessoal Supervisor de Posto, por guarda anterior à consulta. `app/core/ia_acoes.py:69-71`, `app/core/views_ia.py:881-888`

A praça de um posto é obrigatória no modelo atual. Postos efetivamente sem praça em produção estão [nao verificado]. `app/colaboradores/models.py:230`

## 28/12 12:02 · sessao aa71f8607d80 · EVENTO-PRESO-PELA-CONVERSA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 19667588721b921ca6b43bdc3074383fcfc9ffd1 | proximo: leitura final do pouso | onde: app/chamados/reconciliador.py:1842

**1. Bloqueio anterior — fechado**

- A pergunta de D segura exclusivamente o chamado de D+1 pelo destino. A condição nova mantém seu evento pendente. `app/chamados/reconciliador.py:1842-1845`
- O reuso por `PerguntaDisputa.abrir` continua emitindo somente para D nesse cenário. Na passada seguinte, o evento original de D+1 permanece disponível e permite a retratação. R1 exige exatamente essa sequência e uma única retratação. `app/chamados/models.py:3630,3664,3674`, `app/chamados/tests/test_evento_preso_pela_conversa.py:111-128`

**2. Matriz da conversa como único impedimento**

| Condição | Evento | Quem acorda depois |
|---|---|---|
| Origem própria | Baixa | Decisão ou escrita da pergunta |
| Só destino, mesmo dia | Baixa | Decisão ou reuso |
| Só destino, outro dia | Mantém | Próxima passada |
| Só destino, dia nulo | Mantém | Próxima passada |
| Várias perguntas | Mantém se qualquer uma satisfizer a guarda nova | Consumidor ou decisão humana |
| Vários chamados no grupo | Mantém o grupo se qualquer chamado exigir adiamento | Próxima passada |

Fundamento da matriz: `app/chamados/reconciliador.py:1724-1732,1842-1845`, `app/chamados/models.py:4025-4068,5361`.

- Se todas as decisões já estiverem registradas, mas adiantadas em relação ao relógio, o evento permanece pendente. `app/chamados/reconciliador.py:1842`, `app/chamados/tests/test_evento_preso_pela_conversa.py:75`
- Perguntas `conversa=True` ficam fora da guarda nova. Sua porta sempre cria uma pergunta, sem reuso por identidade de fato. `app/chamados/models.py:3450-3458,3555`

**3. Escritores**

- `abrir`: reaponta o destino mantendo a disputa original. A guarda nova cobre a perda do aviso anterior. `app/chamados/models.py:3630-3675`
- `reapontar_resolvedora`: captura os destinos anteriores; o receiver acorda os posteriores. A variante de religação do C2 parte do seletor de perguntas sem destino. `app/chamados/services/fio.py:1357-1424`, `app/chamados/reconciliador.py:1955-1976`, `app/chamados/signals.py:291`
- `rechavear_data_evento`: acorda a célula anterior e preserva o aviso aos destinos ligados. `app/chamados/services/fio.py:1526-1539`
- Migração de resolvedoras usa a costura; duplicatas passam pela retratação. `app/chamados/services/fio.py:2859-2867`
- A origem da disputa é atribuída no nascimento. Não localizei escritor de produção que transfira uma pergunta existente entre disputas. `app/chamados/services/disputa_emissao.py:643,1275,1534` Transferências fora dessas portas [nao verificado].
- Nenhuma outra sequência bloqueante demonstrada nas portas examinadas.

**4. Medida fornecida**

- 498 eventos de 11 colaboradores têm baixa prevista pelas duas versões. Os 120 restantes pertencem ao grupo com impedimento de cobrança órfã. Nenhuma retenção adicional aparece na medida. `x_6_medida.txt:7,16`
- Baixa efetivamente realizada em produção [nao verificado].

**5. Concorrência**

- A leitura das perguntas e o `exists()` ocorrem sob a trava da linha do colaborador, compartilhada pelos escritores examinados. `app/chamados/reconciliador.py:1704`, `app/chamados/models.py:3309,3510`
- A baixa ocorre depois, em atomic próprio, limitada aos PKs selecionados inicialmente. Uma escrita concorrente que emita novo evento fica fora dessa baixa. `app/chamados/reconciliador.py:1694,1724-1732`, `app/ponto/portas/celula.py:1737`

**6. Testes** [nao verificado]

- R1 e R4 falham com a condição anterior. R2 e R3 passam com ela, mas detectam retenção excessiva introduzida pela redução. `app/chamados/tests/test_evento_preso_pela_conversa.py:111-147`
- Os dublês representam os campos consultados. O teste isolado da guarda verifica somente a preservação do chamado; os REDs com banco verificam também a baixa. `app/ponto/tests/test_e4b_c5_sem_banco.py:209-213,507-526`, `app/chamados/tests/test_evento_preso_pela_conversa.py:26-29`
- **Fila 1 — dono: testes E4B.** Acrescentar testemunha combinando origem própria e destino cruzado entre perguntas do mesmo chamado, para provar a precedência do `exists()`. `app/chamados/reconciliador.py:1843-1845`

Identidade Git independente, logs da pista e execução dos mutantes [nao verificado].

## 28/12 12:01 · sessao 93c99f72d507 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 84434f72aeef763a8d83e3523a0fb20a9428b53f | proximo: devolver ao Ronald | onde: app/chamados/views.py:988

**BLOQUEIOS**

1. **Outra ação proibida passa a carimbar leitura.** O POST `aplicar_proposta_escala` é recusado por falta de permissão, mas o envelope grava `lido_dp_em`. A recusa contextual de um aceite de folga também pode ocorrer antes da criação do sinalizador. Regressão desta volta. `app/chamados/services/proposta_no_fio.py:136`, `app/chamados/services/fio.py:904`, `app/chamados/services/fio.py:963`, `app/chamados/views.py:988`.

2. **Permissão vencida ainda utilizável.** Em `/ponto/troca-de-plantao/confirmar/`, a guarda inicial preenche o cache do recorte. Retirado o setor administrativo, a guarda de `permutar_plantoes` reutiliza o mesmo cache por `tem_acao`. A cura da autorização vencida ficou incompleta. `app/ponto/views_troca_de_plantao.py:42`, `app/ponto/services/troca_de_plantao.py:35`, `app/ponto/portas/celula.py:1299`, `app/colaboradores/mixins.py:342`.

**RESPOSTAS**

1. Calendários exclusivos alheios saíram do catálogo e dos blocos HTML. Direto e padrão próprios permanecem disponíveis. As ausências são tratadas por `.get()`. `app/escala/escopo.py:12`, `app/colaboradores/views.py:363`, `app/colaboradores/views.py:375`, `app/templates/colaboradores/partials/painel_vinculo.html:213`.

2. Resposta comum grava a mensagem e carimba antes da construção do contexto. Aceite recusado especificamente pela guarda de perfil preserva a leitura. `app/chamados/services/fio.py:1129`, `app/chamados/views.py:991`, `app/chamados/services/validacao.py:546`.

3. Reconsultam explicitamente as competências:
   - Aceite de folga. `app/chamados/services/validacao.py:546`.
   - Declaração textual. `app/chamados/services/declaracao_texto.py:707`.
   - Aceite limbo, corroborar e realocar régua. `app/chamados/views.py:457`.
   - Lista do termômetro e aplicação de proposta consultam na entrada, usando o cache quando preenchido. `app/escala/views.py:790`, `app/escala/views.py:832`.
   - Admin e RBAC de edição continuam consumindo o cache. A regra central de perfil permanece única. `app/escala/admin.py:30`, `app/colaboradores/mixins.py:192`, `app/colaboradores/mixins.py:342`.

4. Perfis amplos conservam catálogo e autorização de escala. O instante do carimbo mudou também para eles. Uma declaração textual pode criar nota durante o POST e agora essa nota já sair lida. `app/escala/escopo.py:18`, `app/chamados/services/declaracao_texto.py:755`, `app/chamados/services/disputa_emissao.py:1784`, `app/chamados/views.py:991`. Consultas adicionais medidas [nao verificado].

5. Correto pelo recorte decidido. O cadastro próprio conserva sua visibilidade, mas o vínculo em posto alheio fica fora do catálogo. `app/escala/escopo.py:12`, `app/escala/tests/test_escopo_do_supervisor.py:250`.

6. Os três REDs principais têm asserções capazes de detectar os defeitos indicados. `app/escala/tests/test_escopo_do_supervisor.py:243`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:238`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:278`.

**FILA — dono Code**

- A agenda do painel ainda expõe dias de folga efetivamente materializados de vínculo alheio, por caminho anterior à volta. `app/colaboradores/views.py:349`, `app/escala/models.py:1582`, `app/templates/colaboradores/partials/painel_vinculo.html:243`.
- Admin de EscalaColaborador mantém listagem alheia. `app/escala/admin.py:46`.
- Botão de vincular escala e consulta de fase irrestrita permanecem. `app/templates/colaboradores/partials/painel_vinculo.html:151`, `app/colaboradores/views_fase.py:50`.
- Falta mordida específica para o cache nas guardas irmãs e o carimbo da recusa textual pelo modal. O teste textual usa a porta de detalhe. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:384`.

Identidade Git da cópia, execução dos REDs, suíte e prova da pista informada [nao verificado]. [nao verificado]

## 28/12 12:01 · sessao f84615dd11a4 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: despachar as duas leituras | onde: CLAUDE.md:325 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde [nao verificado]

**Conferência por item**

- (1) A regra única de entrada respeita a LEI-AKITA 1 e 2. A alteração do B5.1 é expressa. O prazo por data dispensa cron. CLAUDE.md:10-15, app/config/settings/base.py:94-96.
- (2) A troca de identificador preservando a conta respeita o corte anterior. app/docs/CORTES.md:2882.
- (3) Praça cadastrada, com trilha e escritor único, respeita as leis L-006 e L-007. A emenda ao item (7) é expressa. app/docs/LEIS.md:64-65, app/docs/CORTES.md:2881.
- (4) A abertura exclusiva para contrato é compatível com a ordem anterior e o rito de leitura. app/docs/CORTES.md:2409-2412, CLAUDE.md:325-330.

**DIVERGENCIA**

Nenhuma encontrada.

**OBSERVACAO**

1. **Plano de trabalho.** Está dentro do aval. Explicitar nos pedidos a reserva permanente dos nomes antigos, aviso após autenticação, lista de nomes ainda válidos, retorno e religação sem reiniciar prazo. Na fatia 3, incluir contas sem base, totais, quantidade de pousos e comparação das duas opções de cadastro. São exigências do anexo x_1, itens (1) e (4). CLAUDE.md:31-32.

2. **Portas de entrada.** Nenhuma quarta porta de nome e senha da equipe encontrada. Site e API compartilham `autenticar_colaborador`. O `/admin/` tem entrada própria. app/core/views.py:45-56, app/api/login_helpers.py:130-145, app/config/urls.py:24.
   A API tem duas implementações que precisam de prova, inclusive a servida pelo core. app/api/views.py:212-220, app/api/views_core.py:196-204, Caddyfile:8-9.
   WebView usa token. O schema público e a mensageria também possuem `/admin/`, em contextos próprios. app/core/views.py:1241-1258, app/config/urls_public.py:7, mensageria/config/urls.py:17, mensageria/config/settings.py:30-36.

3. **Credenciais.** Preservar as recusas atuais de gestão no celular e a lei ACESSO-NUNCA-EM-LOTE, incluindo a prova dos tokens válidos. app/api/login_helpers.py:150-174, app/api/credencial.py:57-69, app/docs/CORTES.md:554-560.

4. **Comandos.** Existem buscas pelo nome informado, além das contas reservadas. Exemplos: app/escala/management/commands/propostas_de_escala.py:53, app/folha/management/commands/regerar_txt_dominio.py:57, app/chamados/management/commands/validar_classe_a.py:105. O contrato deve censar todos.

5. **Alcance.** Nenhum juiz identificado mudaria o alcance apenas pela nova etiqueta. Perfil, grupos, competências, postos e permissões são as fontes atuais. app/colaboradores/mixins.py:123-258,322-335, app/chamados/utils.py:47-65. A lista de praças ativas já tem fonte própria em app/colaboradores/queries.py:90-94.

6. **M2 e T1.** Registrar a migration própria e a escrita auditada, incluindo filtro cumulativo por praça e conta com várias praças. A construção continua sujeita ao rito de mão única. CLAUDE.md:164-178, app/docs/LEIS-UI.md:68-75.

**NAO VERIFICADO**

- Registro dos cortes de 28/12 na cópia e estado atual das vagas. [nao verificado]
- Relação individual das 27 contas, colisões de nomes, entrega da competência 12/2026 e distribuição atual dos 69 leitores. [nao verificado]

## 28/12 11:12 · sessao b18bfec01636 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 185, teste 300 | proximo: Code certificar RED e mutantes, reconferir dublê fora da lista | onde: app/ponto/tests/test_botao_aprovar_le_o_juiz.py:250

Diff entregue na cópia, sem commit. Os dois tetos foram respeitados. [nao verificado]

**[r.md completo](</tmp/tmp.s7nCbWQqWo/r.md>)**, com os 13 cenários RED, trechos literais dos mutantes, testes ampliados e estimativas de consultas. [nao verificado]

### Implementação

- Aprovação cega inclui as pendentes sem mensal e conserva a reconferência sob trava. `app/ponto/views.py:1344,1374,1431`
- Validação, retidos, prévia, Raio-X e pendências recebem a projeção do juiz existente. `app/folha/validacao_pdf.py:113`, `app/folha/views.py:539,783,886`, `app/relatorios/views_pend.py:45`
- Auditoria contabiliza separadamente as pendentes e oculta suas quantidades individuais. `app/relatorios/furos.py:169,175`
- Espelho, calendário e rescisão qualificam os totais gravados. `app/templates/ponto/espelho.html:60,64`, `app/colaboradores/services/calendario.py:1046`, `app/templates/folha/_rescisao_posicao.html:32,35`
- Gestão de HE inclui pendentes ausentes da fotografia e preserva os dias das decisões reais. `app/ponto/services/gestao_he.py:267,285,392`
- Ordenação coloca ausências depois dos números, preservando o zero. `app/static/js/hasner-table.js:199,218`

### Achado para o Code

O dublê de um teste vizinho fora da lista fechada possui assinatura incompatível com o argumento `contas_pendentes` necessário à cura. Há previsão estática de `TypeError`. A execução e a certificação continuam [nao verificado]. `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:250`, `app/ponto/views.py:1351`

Checadas estaticamente a sintaxe Python e a estrutura dos templates alterados. Suite, RED executado, mutantes, consultas efetivas e caso de produção [nao verificado]. [nao verificado]

## 28/12 10:57 · sessao d6613ebd0b67 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 422 de 520, teste 357 de 380 | proximo: Code confere RED, mutantes, suíte e verificador | onde: app/core/views_contas_setores.py:63

### Decisões implementadas

| Decisão | Entrega | Onde |
|---|---|---|
| D-1 | Duas rotas GET, guarda compartilhada e `never_cache`. | `app/core/urls.py:46`, `app/core/views_contas_setores.py:25` |
| D-2 | Regra declarativa com 14 módulos e 33 direitos. | `app/core/regra_contas_setores.py:7` |
| D-3 | Projeção consultando `tem_acao` direito por direito. | `app/core/views_contas_setores.py:53` |
| D-4 | Comparação ordenada e direitos acompanhantes. | `app/core/views_contas_setores.py:79,167` |
| D-5 | Prefixos JSP e JDP, demais em A decidir. | `app/core/views_contas_setores.py:48` |
| D-6 | Acesso integral sem contagem de ganhos e perdas na lista. | `app/core/views_contas_setores.py:105` |
| D-7 | Busca, setor optativo, contador e último acesso local. | `app/core/views_contas_setores.py:123`, `app/core/filtro.py:70` |
| D-8 | Gaveta da casa, seletor e reabertura pelo endereço. | `app/templates/core/config/contas_setores.html:30` |
| D-9 | Cinco colunas dos setores. | `app/templates/core/config/_contas_setores_setores.html:1` |
| D-10 | Aviso de avaliação e controles de leitura. | `app/templates/core/config/contas_setores.html:5` |
| D-11 | Contas e ligações consultadas em lote. | `app/core/views_contas_setores.py:100,129` |

### RED-CERTO

Mutantes propostos para execução pelo Code.

| RED | Defeito literal a plantar | Trecho correto | Teste | [nao verificado]
|---|---|---|---|
| R1 | `if not usuario.is_active:` e remoção de `@require_GET` | `if not usuario.is_active or not usuario.is_superuser:` e `@require_GET` | `test_contas_setores_sombra.py:85` |
| R2 | `if setor == dono: return 'Vê'` | `if setor == dono: return 'Faz'` | `test_contas_setores_sombra.py:109` |
| R3 | `if any(direitos[d] for d in fazer): return 'Faz'` | `if all(direitos[d] for d in fazer): return 'Faz'` | `test_contas_setores_sombra.py:123` |
| R4 | `conta.has_perm('colaboradores.rbac_' + d)` | `tem_acao(conta, d)` | `test_contas_setores_sombra.py:136` |
| R5 | `PREFIXOS = {'SUP': 'SUP', 'DP': 'DP'}` | `PREFIXOS = {'JSP': 'SUP', 'JDP': 'DP'}` | `test_contas_setores_sombra.py:146` |
| R6 | `return CAMPOS` em `_campos`; leitura individual das ligações | Inclusão condicionada ao leitor e `ligacoes_vivas().filter(usuario_id__in=...)` | `test_contract_filtro_universal.py:340`, `test_contas_setores_sombra.py:170` |
| R7 | Retirar `'gerir_usuarios'` do fazer de Folha | `('editar_folha', 'gerir_usuarios')` | `test_contas_setores_sombra.py:186` |
| R8 | Inserir `gerir_usuarios` literalmente no HTML ou link para `/contas-setores/acao/` | Rótulos em português e controles de leitura | `test_contas_setores_sombra.py:242` |
| R9 | `history.replaceState(history.state, '', location.href)` | `history.replaceState(history.state, '', url)` | `test_smoke_contas_setores.py:59` |

**Função da sonda de produção** — `core.views_contas_setores.acesso_hoje(conta)`. Devolve `direitos` e `modulos`. `app/core/views_contas_setores.py:63`.

**Vizinhos examinados**

- Censo dinâmico de rotas autenticadas em `app/core/tests/test_rota_pede_sessao.py:235`.
- Censo de portas de escrita em `app/core/portas_da_tela.py:130`.
- Varredura dinâmica de imports em `app/core/tests/test_contract_import_local_resolve.py:64`.
- Nenhuma alteração adicional identificada nesses vizinhos pela leitura estática. Suíte [nao verificado]. [nao verificado]

**Conferência pendente**

AST dos sete arquivos Python conferido e `git diff --check` executado. RED, mutantes, suíte, navegador real, consultas e equivalência em produção aguardam certificação [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/views_contas_setores.py, testemunha=app/colaboradores/mixins.py::tem_acao, RED=R1 a R9, quem-mais-le=só esta tela, juizes novos=0, padrao=Single Source of Truth

## 28/12 10:46 · sessao 775823141db5 · HORA-ESCRITA-LE-O-MES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: construir no teto do aval | onde: app/chamados/services/declaracao_texto.py:654

- OBSERVACAO 1 — A volta adicional, os tetos de 10/60 linhas e o comboio seguinte respeitam o aval literal (x_1_aval.txt:1; CLAUDE.md:277-281).
- OBSERVACAO 2 — Filtrar tipo e dia antes do casamento respeita o formato gravado e preserva a saída noturna legítima (app/chamados/services/declaracao_texto.py:136-159,452-454).
- OBSERVACAO 3 — Mão dupla confirmada pela execução do juiz sobre o caminho declarado (bin/mao_unica.py:254-293).
- OBSERVACAO 4 — A ausência de produtor precisa ser demonstrada. A dúvida continua bloqueando (CLAUDE.md:166-171).
- OBSERVACAO 5 — A sonda registra 282 notas, 19 ofertas de tipo oposto e 2 de outro dia na cura. Com ambos os filtros, restam 77 ofertas de tipo e dia corretos (x_3_medida_em_producao.txt:3-18).
- OBSERVACAO 6 — Permanecem obrigatórios a volta intermediária, o verificador de import tardio e a conferência final do Codex (CLAUDE.md:150-154; app/docs/CORTES.md:2374-2376; .claude/skills/cura-e-selos/SKILL.md:55-57).
- NAO VERIFICADO — Pergunta original no topo do RELATO, registro do aval de 28/12, identidade Git da base e provas anteriores.
- NAO VERIFICADO — Minutos por competência, efeito financeiro e ocorrência real de texto manual idêntico ao formulário.

## 28/12 10:44 · sessao 7d22368fda60 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: completar o brief e abrir construtor | onde: app/docs/CORTES.md:2873
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde. [nao verificado]

**Conferência item por item**

- (1) Rota e guarda compatíveis com o contrato. app/core/urls.py:44; app/docs/CORTES.md:2876.
- (2) Fonte existente e arquivo temporário expressamente autorizado. app/colaboradores/mixins.py:322; app/colaboradores/services/estrutura.py:334.
- (3) Resumo dos direitos conforme a regra aprovada. app/docs/CORTES.md:2873.
- (4) Simulação sem gravação e filtro cumulativo permitidos. app/docs/LEIS-UI.md:64-73.
- (5) Cinco setores e 14 módulos conforme a distribuição aprovada. app/docs/CORTES.md:2873-2874.
- (6) Ausência de botões de escrita atende à L4. app/docs/LEIS-UI.md:40-52.
- (7) Antecipação da sombra e construção paralela do miolo expressamente liberadas pelo x_1. A ordem anterior permanece para a tela que grava. app/docs/CORTES.md:3009.

**DIVERGENCIA:** nenhuma identificada nas regras conferidas.

**OBSERVACAO**

1. O plano cabe no aval. Explicitar testes de POST recusado, conta comum, anônimo e superusuário inativo nas duas rotas, além do caso de origem no navegador. x_1_aval.txt:5,16. [nao verificado]
2. Preservar a comparação dos 33 direitos antes e depois do pouso e a contagem de contas com perfil Supervisor de Posto a cada pouso. app/docs/CORTES.md:2882,3009.
3. Manter a volta intermediária antes do verificador, os mutantes antes do opus final e a certificação da árvore que pousará. CLAUDE.md:150-153; app/docs/CORTES.md:910; .claude/skills/raias-e-pouso/SKILL.md:42-45.
4. O brief curto deve aproveitar o censo e os trechos de código do contrato, nomear o padrão e registrar as perguntas de entrada conforme a dispensa expressa. app/docs/CORTES.md:1023; CLAUDE.md:63-69,258-278.
5. Duas vagas conferidas em bin/codex_vagas.conf:1. Preservar também a leitura às cegas dos 30 dias do DIA antes do respectivo construtor, exigida pelo x_4_dez_respostas_0920.txt:10.
6. **33 direitos cobertos:** 27 exclusivos de módulo, `gerir_usuarios` em cinco módulos e cinco acompanhantes. Nenhum direito esquecido. app/docs/CORTES.md:2873; anexo x_5, A2.
   - A repetição autorizada é `gerir_usuarios` em Cadastro, Folha e convenção, Gestão de campo, Sistema e Contas da equipe. x_1_aval.txt:7.
   - Sem módulo próprio ficam `gerir_chamados`, `gerir_comunicados`, `ver_relatorios`, `ver_dashboard_gestao` e `ver_painel_situacional`. O aval manda apresentá-los em linha própria. x_1_aval.txt:7.
   - Usar o catálogo completo: `FAMILIAS_ACOES` da tela antiga omite `autorizar_he` e `gestao_campo`. app/core/views_usuarios.py:127-136; app/colaboradores/migrations/0055_acao_autorizar_he.py:21; app/colaboradores/migrations/0058_acao_gestao_campo.py:9.
7. **Filtro:** nenhuma obrigação de todas as telas adotarem todos os campos foi encontrada. Escala já seleciona os campos que utiliza. app/escala/views.py:101-103. O selo exige que campo ativo sem leitor correspondente esvazie a lista; preservar essa garantia e testar `setor` cumulativamente. app/core/tests/test_contract_filtro_universal.py:110-116,184-196.
8. Usar exatamente a equipe ativa da tela antiga, `ligacoes_vivas` para a pessoa e `tem_acao` individualmente. Último acesso vazio significa “Sem registro”. app/core/views_usuarios.py:98; app/colaboradores/services/estrutura.py:334-338; app/colaboradores/mixins.py:322-335; app/core/credenciais.py:188-189.

**NAO VERIFICADO:** registro dos cortes de 28/12 na cópia, hash Git, referência da chave, estado atual das vagas, resultado por conta dos 33 direitos e cinco contagens de produção. [nao verificado]

## 28/12 10:43 · sessao 1c84d098a3c1 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: releitura dos dois testes, seguida da suite inteira | onde: .claude/skills/cura-e-selos/SKILL.md:50-51

ITENS: 1 verde, 2 verde, 3 verde, 4 verde, 5 verde (x_1_aval.txt:1, x_5_primeira_conferencia.md:2). [nao verificado]

**DIVERGENCIA:** nenhuma no plano corrigido.

**OBSERVACAO**

- O acerto confere com o aval: 4 linhas adicionadas, 1 removida, saldo de 3. Somente testes, com as duas curas pedidas e as verificações preservadas. (x_4_as_linhas.patch:9-10,22-24) [nao verificado]
- A releitura restrita aos dois testes está expressamente autorizada. (x_1_aval.txt:1) [nao verificado]
- A divergência da primeira conferência está fechada no plano. A leitura final deve efetivamente ocorrer depois da inteira verde, começando pela conferência do caso de origem na sombra. O rascunho é preparatório. (.claude/skills/cura-e-selos/SKILL.md:50-51, CLAUDE.md:46-49)
- O laudo deve conter ERRO-BOBO da obra e APROVA-DIFF da árvore definitiva. (.claude/skills/paradas-e-avais/SKILL.md:24-27, .claude/skills/codex-e-agentes/SKILL.md:28-32)
- Antes do commit, conferir a igualdade da árvore e registrar o `cmp` e a linha LEI-AKITA no corpo do commit. (.claude/skills/raias-e-pouso/SKILL.md:41-45, CLAUDE.md:62-64)
- O pouso separado por conflito e o merge seguido imediatamente do deploy respeitam o rito. (.claude/skills/raias-e-pouso/SKILL.md:44-48, app/docs/LEIS.md:135)

**NAO VERIFICADO**

- Avais DEZ-RESPOSTAS e COMBOIO-PELA-REGRA de 28/12, inclusive a exceção à L-105 para o inventário. [nao verificado]
- Identidade das árvores e dos pais, conflito com F4, 40 testes verdes, cumprimento do verificador de import tardio, certificação, bateria e resultado em produção. [nao verificado] [nao verificado]

## 28/12 10:41 · sessao dedba144b573 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 4 de 25, teste 50 de 60 | proximo: Code executar RED-CERTO e mutantes | onde: app/folha/views_gestao.py:165

1. **B3** — Conserva a situação escolhida enquanto a pessoa pertence a ela. `app/folha/views_gestao.py:165`
2. **A74** — Exibe a razão social ou `—`. `app/templates/folha/_gestao_pessoa.html:25`
3. **A49** — Recupera as quatro cores e o destaque das etiquetas no parcial compartilhado. `app/templates/folha/_gestao_pessoa.html:7-11`

### RED-CERTO

| RED | Mutante literal (antes → depois) | Falha esperada |
|---|---|---|
| W1 | `if linha is not None and estado['situacao'] not in linha['situacoes']:` → `if linha is not None:` | Recarga troca Sem escala por Aprovados. `test_gestao_volta1.py:111` |
| W2 | Mesmo mutante de W1 | Retorno do ato perde Sem escala. `test_gestao_volta1.py:130` |
| W3 | Condição de W1 → `if False:` | V6 acusa ausência da troca em Total e Pendentes. `test_gestao_volta1.py:78` |
| W4 | `{{ r.colaborador.empresa.razao_social\|default:"—" }}` → `{{ r.colaborador.empresa }}` | Exibe o nome fantasia. `test_gestao_volta1.py:137` |
| W5 | `r.pront.pct >= 80` → `r.pront.pct > 80` | Cor incorreta aos 80%. `test_gestao_volta1.py:146` |
| W5 | `color:#7c3aed` → `color:#64748b` | Destaque incorreto nas duas etiquetas. `test_gestao_volta1.py:146` |

**B4:** registrado conforme o dado fornecido, zero pessoas em empresas inativas ou de teste nas competências 09–12/2026. Medição independente [nao verificado]. [nao verificado]

**Conferência pendente:** execução dos REDs, mutantes, suíte e navegador [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/folha/views_gestao.py:165, testemunha=fechamento gravado, RED=W1 a W5, quem-mais-le=retorno do ato e recarga da pessoa, juizes novos=0, padrao=Single Source of Truth.

## 28/12 10:40 · sessao 8f5997d6ccf1 · EVENTO-PRESO-PELA-CONVERSA · construtor · origem=Code

RESUMO: verde | produto 5 de 5, teste 80 de 80 | proximo: Code certificar REDs, mutantes e suite | onde: app/chamados/reconciliador.py:1842

**Condição**

A conversa isolada mantém o evento pendente quando uma pergunta que segura o CSF chega exclusivamente pelo destino e tem dia diferente ou nulo. A consulta reutiliza os IDs retornados pelo CSF sem corte de relógio. `app/chamados/reconciliador.py:1842-1845`

**Custo**

Uma consulta `exists()` adicional por chamado cujo único impedimento seja a conversa e cuja lista de perguntas pendentes seja não vazia. `app/chamados/reconciliador.py:1842-1845`

**RED-CERTO**

| RED | Trecho antes do mutante | Trecho depois | Falha esperada |
|---|---|---|---|
| R1 | Condição completa das linhas 1843-1845 | `adiar |= not perguntas` | Baixa prematura de D+1. `app/chamados/tests/test_evento_preso_pela_conversa.py:111` |
| R2 | `.exclude(disputa__chamado_id=ch.pk).exclude(data_evento=dia)` | `.exclude(data_evento=dia)` | Retenção indevida quando a origem é própria. `app/chamados/tests/test_evento_preso_pela_conversa.py:131` |
| R3 | `.exclude(data_evento=dia).exists()` | `.exists()` | Retenção indevida no mesmo dia. `app/chamados/tests/test_evento_preso_pela_conversa.py:138` |
| R4 | `.exclude(data_evento=dia).exists()` | `.exclude(data_evento=dia).exclude(data_evento__isnull=True).exists()` | Baixa indevida da pergunta sem dia. `app/chamados/tests/test_evento_preso_pela_conversa.py:145` |

**Testes existentes** [nao verificado]

- As expectativas da volta 1 foram preservadas. `app/chamados/tests/test_evento_preso_pela_conversa.py:31,75,78`
- Os dublês foram adaptados para representar os campos da consulta adicional. `app/ponto/tests/test_e4b_c5_sem_banco.py:103,212,507,1140`

**Conferência**

Diff entregue na cópia, sem commit. Análise sintática e `git diff --check` passaram nos três arquivos autorizados. [nao verificado]

Execução dos testes, resultado dos mutantes, suite e efeito em produção **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## 28/12 10:37 · sessao b510c5de37d8 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: acertar a ordem da suite e da leitura final | onde: .claude/skills/cura-e-selos/SKILL.md:50-51
ITENS: 1 verde (x_1_aval.txt:1), 2 verde (x_1_aval.txt:1), 3 vermelho (.claude/skills/cura-e-selos/SKILL.md:50-51), 4 verde (.claude/skills/raias-e-pouso/SKILL.md:41-48), 5 verde (CLAUDE.md:158).

**DIVERGENCIA**

- Item 3: a leitura final deve ocorrer depois da suíte inteira verde da árvore definitiva do comboio. O aval libera uma leitura nova, sem dispensar essa ordem. (.claude/skills/cura-e-selos/SKILL.md:50-51, x_1_aval.txt:1)

**OBSERVACAO**

- O acerto confere: 4 linhas adicionadas, 1 removida, saldo de 3. Somente testes, com as duas curas pedidas e nenhuma conferência afrouxada. (x_4_as_linhas.patch:9-10,22-24) [nao verificado]
- A releitura restrita aos dois testes está expressamente autorizada. (x_1_aval.txt:1) [nao verificado]
- A leitura final deve trazer `ERRO-BOBO` para liberar o B3 por ACHADO e `APROVA-DIFF` da árvore que efetivamente pousará. (.claude/skills/paradas-e-avais/SKILL.md:24-27, .claude/skills/codex-e-agentes/SKILL.md:28-32)
- O caso de origem também deve ser conferido na sombra antes da leitura final. (CLAUDE.md:46-49)

**NAO VERIFICADO**

- Os avais de 28/12 COMBOIO-PELA-REGRA e DEZ-RESPOSTAS não foram encontrados na cópia, inclusive a exceção específica à L-105 para o inventário. [nao verificado]
- Hash da junção, conflito com a F4, execução dos 40 testes, certificação, bateria e efeito em produção. [nao verificado] [nao verificado]

_7960 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
