# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 01:25** · publicado em **29/12/2026 01:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 01:25 · sessao 28fac44fc9df · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | produto 12 linhas de 12, teste 274 de 320 no arquivo | proximo: resolver saldo de B1 e certificar REDs | onde: app/relatorios/cartao_pela_celula.py:439

### Bloqueios

| Bloqueio | Entrega |
|---|---|
| B1 | Cartão livre corrigido quando as datas de falta estão alcançadas pela vigência. Resta o recorte misto sem abono retirado. `app/relatorios/cartao_pela_celula.py:439` |
| B2 | Palavra do dia descontado usa o rateio da folha. `app/ponto/services/dia_decidido.py:555` |
| B3 | Mapa vazio de vigência por CNPJ, consultado na função existente. `app/folha/export.py:127` |

### Mutantes para o Code

- **B1, F6:** substituir `livre_alcancado or any(not desconta for _, _, _, desconta in parcelas)` por `any(not desconta for _, _, _, desconta in parcelas)`. RED esperado na contagem de dezembro. `app/folha/tests/test_falta_coberta_por_abono.py:172`
- **B2, F3:** substituir `minutos = _rateio_por_dia(ausencia, ausencia.data, ausencia.data).get(ausencia.data, 0)` por `minutos = ausencia.minutos`. RED esperado nas 8h das pontas. `app/folha/tests/test_falta_coberta_por_abono.py:118`
- **B3, F5:** substituir a atribuição de `horizonte` por `horizonte = HORIZONTE_FALTA_COBERTA`. RED esperado na empresa com vigência excepcional. `app/folha/tests/test_falta_coberta_por_abono.py:162`

### Saldo

O cartão recebe as horas de falta agregadas do motor. Para corrigir exclusivamente os dias alcançados em um recorte misto, preservando as horas históricas e evitando novas consultas, falta transportar os minutos por dia pelo vizinho `app/ponto/services/espelho.py:1354`. Esse arquivo está fora da lista autorizada.

### Conferência

- Quatro arquivos alterados, com 42 linhas de teste entrando e 42 saindo. [nao verificado]
- Sintaxe Python e `git diff --check` conferidos.
- REDs executados, mutantes mortos, suíte e medida de produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/export.py:95,127, testemunha=minutos_de_falta_por_dia e datas_falta_janela, RED=app/folha/tests/test_falta_coberta_por_abono.py:110,139,168, quem-mais-le=cartão, espelho, rescisão, férias e TXT, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:17 · sessao b3bb236cfefa · - · - · origem=Ronald (tmux)

Lotes 1 e 2 conferidos e referências enviadas ao coordenador. Pontos críticos adicionais:

- A migration deve invalidar fotografias da T2 tanto na ida quanto na volta. `app/colaboradores/services/contas_setores.py:496-513`.
- O teste antigo de migration precisa restaurar a folha 0063 ao terminar. `app/colaboradores/tests/test_contas_setores_migration.py:14-24`.
- Toda alteração funcional de `estrutura.py`, `contas_setores.py` e `credenciais.py` deve pertencer ao lote 2, inclusive as guardas de credenciais consumidas pelo lote 3.
- A ligação Campo bloqueada continua ocupando sua espécie e segurando a retirada do titular enquanto houver postos. `app/colaboradores/services/estrutura.py:336-340,492-516`.
- Os limites efetivos do diff e os tempos de execução permanecem [nao verificado].

## 29/12 01:17 · sessao 1e7351b6b246 · - · - · origem=Ronald (tmux)

Lote 3 conferido. As duas APIs e o site compartilham `autenticar_colaborador`; os dois refresh e JWT compartilham `confere`. Webview tem emissão e consumo independentes. `tem_acao` mantém as guardas e a disjunção atuais. `app/api/login_helpers.py:130-175`, `app/api/credencial.py:105-150,187-199`, `app/api/views.py:120,219,3021`, `app/api/views_core.py:170,199`, `app/core/views.py:47,1253`, `app/colaboradores/mixins.py:334-348`.

A fronteira recomendada coloca `app/core/credenciais.py` integralmente no lote 2. O lote 3 testa as recusas dos escritores e fecha as demais portas. A criação Campo precisa conservar `User/criar_usuario_adm`, sem senha ou marca, pois essa é a trilha que Atividades lê. `app/core/credenciais.py:338-355`, `app/core/atos_de_gestao.py:327,414`.

A árvore também admite autenticação por sessão na API e expõe `/admin/` no schema público, cuja lista de aplicativos exclui `colaboradores`. As novas guardas devem preservar esse caminho. `app/config/settings/base.py:34-41`, `app/config/urls_public.py:7`, `app/config/settings/saas.py:22-49`.

As referências, exceções, textos propostos e ajustes dos testes antigos foram encaminhados ao agente principal. Nenhum arquivo gravado, nenhuma suíte executada. [nao verificado]

## 29/12 01:17 · sessao 2352141a714f · - · - · origem=Ronald (tmux)

Conferência do lote 5 concluída em leitura. Remeter ao lote 2 o escritor canônico de postos e ligações, incluindo `motivos_para_receber_postos` e as travas. `app/colaboradores/services/estrutura.py:190-244,349-403`

**Achados que o contrato precisa incorporar:**

- O Desfazer de Soltar exige retirar a supressão explícita do ato no JavaScript e comparar os postos com o destino efetivamente selecionado. `app/templates/core/partials/_supervisores_script.html:178,197-202`
- A gaveta permanece aberta após Soltar quando a pessoa continua no quadro por ter Campo ativa. A linha permanece mesmo sem postos. `app/core/views_supervisao_campo.py:69-101`
- O filtro de destino de + Supervisor já aceita `?setor=CAMPO`. Preservar `app=1`. `app/core/views_contas_setores.py:395-401`
- O histórico já reúne os períodos de uma pessoa por conta. Acrescentar o código de cada ato, preservando o PK consumido por Atividades, e apresentá-lo em HTML e PDF. `app/core/atos_de_gestao.py:625-635,677-715`, `app/templates/core/partials/_painel_campo_dia.html:25`, `app/core/views_painel_campo.py:203-209`
- Os testes das rotas eliminadas também estão em `app/core/tests/test_chave_contas.py:484,511,816-818,960` e `app/colaboradores/tests/test_ligacao_conta.py:525,766-829`. Devem pertencer exclusivamente aos lotes anteriores, migrando os casos ainda pertinentes para os escritores da T1.
- Fixtures de postos adicionais precisam receber Campo em vez de depender da conta interna: `app/colaboradores/tests/test_gaveta_do_posto.py:90,98,114`, `app/core/tests/test_smoke_gaveta_do_posto.py:233`, `app/core/tests/test_painel_campo_postos.py:112,160,224,233`.
- A remoção da busca, escolha de conta e ligação pelo quadro inclui os estados JavaScript órfãos, o fragmento `_supervisores_pessoas.html` e as respectivas rotas. `app/core/urls.py:57,65-68`, `app/core/views_supervisao_campo.py:52-66,118-154,208-251`, `app/templates/core/partials/_supervisores_script.html:265-484`, `app/docs/LEIS.md:139`

Cabimento efetivo, REDs, navegador e contagem por diff [nao verificado].

## 29/12 01:16 · sessao 026451197f71 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | produto 190 de 190, teste 220 de 220 | proximo: sessão executar RED-CERTO e provas | onde: app/core/tests/test_gestao_campo.py:170

## Fatia 1/3 — Postos

Construção entregue na cópia, sobre a base solicitada.

- Recorte compartilhado pelo login pessoal, ligação válida e dono efetivo do posto. `app/colaboradores/services/estrutura.py:341`
- Lista, busca e detalhe territorialmente restritos, com equipe, escala vigente e turno aberto. `app/core/views_gestao_campo.py:22-52`
- Portas limitadas a GET e HEAD, protegidas pelo direito e carimbo existentes. `app/core/views_gestao_campo.py:11-42`
- Template compartilhado, com retorno do detalhe para Postos. `app/templates/core/gestao_campo.html:1-37`

### Diff entregue

| Arquivo | Entraram | Saíram |
|---|---:|---:|
| `estrutura.py` | 12 | 0 |
| `gestao_campo_exemplo.py` | 0 | 50 |
| `urls.py` | 1 | 0 |
| `views_gestao_campo.py` | 39 | 6 |
| `views_supervisao_campo.py` | 7 | 4 |
| `gestao_campo.html` | 33 | 38 |
| **Produto** | **92** | **98** |
| `test_gestao_campo.py` | 126 | 94 |
| **Total** | **218** | **192** |

Saldo disponível de **0 linhas de produto e 0 de teste**. Totais conferidos por `git diff --numstat`. [nao verificado]

## RED-CERTO

Testes escritos antes da alteração do produto. Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. [nao verificado]

A execução HTTP, a falha observada e a morte dos mutantes estão **[nao verificado]**, pois esta chamada proíbe acesso ao banco e execução da suíte pelo construtor. [nao verificado]

| RED | Defeito a plantar |
|---|---|
| R1 | Chamar `postos_com_equipe()` sem recorte. |
| R2 | Buscar o posto diretamente pelo PK. |
| R3 | Retirar a restrição de pessoas de `qs_colaborador`. |
| R4 | Reutilizar na sessão os IDs anteriormente autorizados. |
| R5 | Aceitar qualquer ligação vigente, inclusive conta desativada. |
| R6 | Devolver todos os postos na ausência de pessoa ou ligação. |
| R7 | Conceder visão integral ao superusuário. |
| R8 | Trocar `carimbo_app` por `modo_app` ou retirar `tem_acao`. |
| R9 | Retirar a guarda dos métodos de qualquer porta. |
| R10 | Inserir `LogAuditoria.objects.create()` durante GET. |
| R11 | Contar os postos antes da busca. |
| R12 | Eliminar postos sem integrantes. |
| R13 | Restringir turnos à data civil corrente. |
| R14 | Contar toda a equipe como presente. |
| R15 | Acrescentar `Completos 0` ou aba Semana. |
| R16 | Carregar equipes por posto ou escalas por pessoa. |
| R17 | Exibir incondicionalmente o posto da escala. |
| R18 | Retirar o link do detalhe ou impor largura superior a 375 px. |

Asserções correspondentes em `app/core/tests/test_gestao_campo.py:170-260`, incluindo 100 integrantes, captura de SQL, renderização das duas cascas e navegação.

## Inventário

- **Origem do recorte:** `app/colaboradores/services/estrutura.py:149-164,326-350`.
- **Leitores de equipe e escala:** `app/core/views_supervisao_campo.py:23-52`, `app/colaboradores/services/gaveta_posto.py:28-51`.
- **Consumidores administrativos:** `app/core/views_painel_campo.py:107,158`.
- **Escritores existentes:** atribuição e retirada de postos, `app/colaboradores/services/estrutura.py:167-305`. Ligação e troca de conta, `app/colaboradores/services/estrutura.py:420-480`. Privilégios, `app/core/admin.py:114-160`.

**ENTRADA-DE-OBRA** já registrada na base em `app/docs/RELATO.md:27843`.

## AVISO AO RONALD — preparado para o pouso [nao verificado]

1. No Django Admin, em `/admin/auth/user/`, conceder ao login pessoal a permissão **Gestao de campo no app**. `app/core/admin.py:114-160`
2. Em `/gestao-de-campo/`, ligar a conta de gestão válida à pessoa e depois atribuir seus postos. `app/core/urls.py:49,62-65`
3. No aparelho, entrar pelo login pessoal e tocar **Gestão**, no painel Administração ou no quadro SUPERVISÃO de Chamados. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`

Medianas de dez aberturas, bateria, suíte inteira, parecer do verificador e pouso individual **[nao verificado]**. A fatia aguarda essas provas antes do APROVA-DIFF. [nao verificado]

## 29/12 01:11 · sessao 2014828ad923 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: nao cabe | produto 602 de 450, teste 568 de 550 | lotes 6 | perguntas de lei: 0 | onde: app/colaboradores/models.py:690

Os tamanhos são orçamentos de linhas incluídas mais excluídas, sem diff construído. [nao verificado]

## 1. Censo dos leitores

| Leitor | Pergunta de hoje → pergunta da fatia |
|---|---|
| app/colaboradores/services/desligamento.py:187 | Uma conta da pessoa → ambas. |
| app/colaboradores/services/estrutura.py:327 | Contas de gestão válidas → exclusivamente internas. |
| app/colaboradores/services/estrutura.py:336 | Ligações vivas, inclusive bloqueadas → ambas, com filtro no consumidor. |
| app/colaboradores/services/estrutura.py:349 | Pessoa com conta de gestão válida → pessoa com Campo ativa. |
| app/colaboradores/services/estrutura.py:379 | Ligações a travar por pessoa → ambas, conservando a ordem de trava. |
| app/colaboradores/services/estrutura.py:418 | Conta elegível para ligação → interna pelas regras atuais, Campo exclusivamente pelo ato autorizado da T1. |
| app/colaboradores/services/estrutura.py:429 | Pessoa livre de qualquer conta → livre da espécie pretendida. |
| app/colaboradores/services/estrutura.py:476 | Conta já ocupada ou pessoa já ligada → conta ocupada ou pessoa ligada à mesma espécie. |
| app/colaboradores/services/estrutura.py:490 | Postos impedem liberar conta de gestão → impedem liberar ou trocar titular de Campo. |
| app/core/views_supervisao_campo.py:69 | União dos donos de postos e pessoas ligadas a contas → união dos donos e titulares de Campo ativa. |
| app/core/views_supervisao_campo.py:118 | Contas de gestão livres → leitor sai com a escolha de conta. |
| app/core/views_supervisao_campo.py:137 | Destinos com conta de gestão válida → destinos com Campo ativa. |
| app/core/views_supervisao_campo.py:150 | Busca entre colaboradores → sai. |
| app/core/views_supervisao_campo.py:239 | Excluir supervisor e ligação → soltar postos, conservando as contas. |

**Leitores por usuário da conta.** Continuam singulares porque cada conta conserva um titular por vez. Abrangem admissão, troca, cobertura, retrato da lista, gaveta, histórico da conta e credencial. A busca de titulares da gaveta passa a receber a espécie da conta. `app/colaboradores/services/contas_setores.py:140,187,248,484`, `app/core/views_contas_setores.py:359,403,415,439,469`, `app/core/credenciais.py:459`.

**Donos dos postos.** A pergunta sobre propriedade continua independente de qualquer conta. Conferidos os consumidores em `app/colaboradores/mixins.py:229`, `app/colaboradores/views.py:724`, `app/chamados/services/resolver.py:270`, `app/escala/services/furos_diarios.py:144`, `app/core/views_supervisao_campo.py:27,239` e `app/colaboradores/services/estrutura.py:223,303,496`.

**Direito no celular.** Conservam a pergunta `tem_acao(user, 'gestao_campo')` o ícone da API e a página. O atendimento pessoal consome a mesma resposta. `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:9`, `app/chamados/views.py:740,758`, `app/templates/chamados/meu_atendimento.html:51`.

**Nome e identidade.** O login pessoal continua sendo `Colaborador.usuario`. O normalizador aceita texto como nome de usuário. A identificação de CAMPO01 vem de `ContaEquipe.setor_id`, sem depender do prefixo digitado. `app/colaboradores/models.py:351,751`, `app/core/identifiers.py:81`, `app/colaboradores/services/contas_setores.py:88`.

A tela antiga seleciona contas pelo `is_staff`. O `/admin/` alcança usuários diretamente e exige proteção própria. `app/core/views_usuarios.py:93,164,213,349`, `app/core/admin.py:139`.

**Retrato e trilha.** O retrato da T2 continua agrupado por usuário da conta. O histórico já reúne vínculos por pessoa e intervalo de tempo. Passa a apresentar também o código da conta em cada ato, no HTML e no PDF. `app/core/views_contas_setores.py:124,192,359`, `app/core/atos_de_gestao.py:595,604,655,698`, `app/core/views_painel_campo.py:203`.

O recorte das três futuras telas junta somente ligações Campo ativas e `donos_dos_postos`. Essa junção pertence à obra das três telas, conforme x_1(6), sobre as fontes de `app/colaboradores/services/estrutura.py:150,336`.

## 2. Onde mora a espécie

Uma coluna `especie`, obrigatória, em `LigacaoConta`, com valores `interna` e `campo`. A trava parcial passa a ser:

```python
UniqueConstraint(
    fields=['colaborador', 'especie'],
    condition=Q(fim__isnull=True),
    name='ligacao_conta_uma_conta_por_vez',
)
```

Conserva-se a unicidade de titular vivo por usuário. Campo exige colaborador, enquanto interna admite pessoa de fora. `app/colaboradores/models.py:670-700`.

O escritor `ligar_conta` deriva a espécie do setor de `ContaEquipe`. Conta antiga ainda sem classificação é interna. `ligar_externo` escreve exclusivamente interna. `app/colaboradores/services/estrutura.py:434,457`, `app/colaboradores/models.py:751`.

O banco confere os dois lados por gatilho:

- Inserção ou alteração da ligação confere o setor.
- Inserção ou exclusão da identidade da conta confere as ligações existentes.
- Ambos serializam a conferência pela mesma linha de `auth_user`. Aproveita-se a imutabilidade de setor já protegida pela 0060. `app/colaboradores/migrations/0060_contas_e_setores.py:101-119`.

**Migration 0063**, se a T2 terminar em 0062. Uma transação adiciona a coluna, preenche as ligações existentes como internas, instala a nova unicidade e os gatilhos. Conserva IDs, titulares, datas e todas as linhas. `app/colaboradores/migrations/0062_conta_praca.py:6`, `app/colaboradores/models.py:688-699`.

A volta imediata é possível. Depois de existirem duas ligações vivas por pessoa, a volta à restrição antiga deve recusar atomicamente até que a situação seja resolvida pelos escritores autorizados. `app/colaboradores/models.py:690`.

A sonda x_7 informa uma ligação. O preenchimento envolve esse pequeno universo, mas o tempo real de aquisição e duração das travas em produção é [nao verificado].

## 3. Quem responde `gestao_campo`

**Escolha: derivar a resposta no próprio `tem_acao`.**

Depois das guardas atuais de usuário ativo e superusuário, consultar uma ligação viva de espécie Campo cujo colaborador tenha o login pessoal consultado e cuja conta esteja ativa. Excluir `gestao_campo` da consulta de permissões nativas, preservando o OR quando forem pedidas outras ações. `app/colaboradores/mixins.py:334-348`.

| Saída | Consequência |
|---|---|
| Derivação pela ligação | Uma consulta `EXISTS` quando se pergunta pelo Campo. Nenhuma consulta adicional nas demais ações. |
| Gravar e retirar permissão | Exige sincronizar atribuição, liberação, troca, bloqueio, reativação e desligamento, além de tratar as concessões avulsas existentes. |

A primeira atende origem única, juiz único e escritor único. As duas fontes efetivas são o titular e o estado da própria conta. `CLAUDE.md:11-15,26-28`, `app/core/juizes.py:3-8`, `app/core/portas.py:471-474`.

A permissão avulsa já cadastrada permanece como registro inerte. Alterá-la no quadro antigo, em grupos ou no `/admin/` não concede nem retira acesso efetivo ao Campo. `app/core/views_quadro.py:17-48`, `app/core/admin.py:139,239`, `app/colaboradores/mixins.py:334`.

Pela sonda x_7, um login pessoal perde o acesso conferido exclusivamente por essa permissão. Os dez superusuários ativos conservam sua resposta. [nao verificado na produção após o pouso] [nao verificado]

## 4. A conta que não entra

Campo nasce ativa, sem senha utilizável, sem `is_staff`, sem `is_superuser` e sem grupos administrativos. `app/colaboradores/services/contas_setores.py:288-301`.

| Porta | Recusa proposta |
|---|---|
| Site e PWA | `autenticar_colaborador` recusa Campo explicitamente. `app/core/views.py:47`, `app/api/login_helpers.py:132`. |
| API e aplicativo | Mesma recusa, nos dois kernels. `app/api/views.py:219`, `app/api/views_core.py:199`. |
| Token existente e renovação | Recusa em `confere`, antes do ramo de token legado. `app/api/credencial.py:105,185`, `app/api/views.py:117`, `app/api/views_core.py:169`. |
| Entrada da webview | Recusa na emissão e antes de consumir o token que faz login direto. `app/api/views.py:3021`, `app/core/views.py:1253`. |
| `/admin/` | Sem senha e sem staff. Formulário administrativo recusa Campo explicitamente. Edição, senha e exclusão também recusadas. `app/config/urls.py:25`, `app/core/admin.py:139-229`. |
| Redefinir e exigir troca | Recusa no escritor de credenciais. `app/core/credenciais.py:329-395`. |
| Troca pelo titular | Recusa no escritor, compartilhada pelas três portas. `app/core/credenciais.py:500`, `app/core/views.py:291`, `app/api/views.py:2888`, `app/api/views_core.py:1194`. |

Senha inutilizável impede autenticação por senha. Tokens e a entrada direta da webview precisam das suas próprias guardas. `app/api/credencial.py:105`, `app/core/views.py:1267`.

`is_admin_user`, tanto na forma de objeto como na forma de filtro, exclui Campo pelo setor. `app/api/login_helpers.py:88-100`.

Porta autônoma de recuperação de senha esquecida não localizada. [nao verificado]

## 5. Os atos

| Ato | Escritor e mudança |
|---|---|
| Criar | `criar_conta` chama `_setor` permitindo Campo exclusivamente nessa porta, usa `_codigo`, não gera senha nem marca provisória. `app/colaboradores/services/contas_setores.py:69,88,288`. |
| Atribuir, trocar, liberar | `definir_pessoa` e o escritor de ligação, com disponibilidade por espécie. Recusa externo e alteração de titular Campo com postos. `app/colaboradores/services/contas_setores.py:303`, `app/colaboradores/services/estrutura.py:429,490`. |
| Bloquear | Escritor de credenciais, conservando os postos e a ligação Campo. `app/core/credenciais.py:412,445`. |
| Reativar | Mesmo escritor, permitindo Campo sem redefinir senha. Conserva a recusa para titular desligado. `app/core/credenciais.py:445-465`. |
| Praças | `definir_pracas`, com validação e trilha atuais. `app/colaboradores/services/contas_setores.py:303-399`. |

Redefinir, exigir, promover e rebaixar recebem recusa no escritor de credenciais. Cobrir recebe recusa tanto na origem como no destino Campo. Emprestar para Campo permanece recusado. `app/core/credenciais.py:329,466`, `app/colaboradores/services/contas_setores.py:411,489`, x_8, hunk `atos_da_concessao`.

Desligamento relê e bloqueia as duas contas dentro da transação existente, conserva as exceções de acesso integral, admin e sistema e junta os avisos. Falha na segunda trilha desfaz o ato inteiro. `app/colaboradores/services/desligamento.py:184,241,270`, `app/core/credenciais.py:412-426`.

## 6. Gestão de campo no computador

| Superfície | Contrato |
|---|---|
| Quadro Supervisores | Campo ativa com ou sem posto, mais donos sem acesso válido. Vermelho com **“Sem acesso de campo”** ou **“Acesso bloqueado”**. Sai o seletor de conta. `app/core/views_supervisao_campo.py:69`, `app/templates/core/partials/_supervisores_linha.html:2`. |
| Gaveta do supervisor | Código da conta, motivo no alto e Dar postos somente para pessoa elegível. `app/templates/core/partials/_supervisor_gaveta.html:1,19`. |
| Gaveta do posto e destinos | Apenas elegíveis pela mesma função de motivos. `app/core/views_supervisao_campo.py:137`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:221`. |
| + Supervisor | Superusuário vai a Contas e setores, filtro Campo. Para os demais, **“O acesso de campo se dá em Contas e setores.”** `app/templates/core/partials/_supervisores_quadros.html:21`. |
| Excluir | Vira **“Soltar”**, na linha e na gaveta. Transfere ou tira postos, conservando as contas. `app/core/views_supervisao_campo.py:225`, `app/templates/core/partials/_supervisor_gaveta.html:34`. |
| Desfazer | Oferecido quando a pessoa solta tem Campo ativa. A porta relê a validade, inclusive após bloqueio entre cliques. `app/colaboradores/services/estrutura.py:221-244`. |
| Histórico | Por pessoa, reúne as contas e apresenta o código de cada ato. `app/core/atos_de_gestao.py:595,655`, `app/core/views_painel_campo.py:203`. |

Saem os leitores de contas livres, a busca geral, a rota de ligar conta pelo painel e seus manipuladores JavaScript. `app/core/views_supervisao_campo.py:118,150,208,249`, `app/core/urls.py:56,64`, `app/templates/core/partials/_supervisores_script.html:161,265,349,387,458`.

A validação do destino em `por_postos_supervisor` e no desfazer passa pela função existente `motivos_para_receber_postos`, sob as travas de ligações e postos. `app/colaboradores/services/estrutura.py:221,349,379`.

## 7. Contas e setores

O filtro já contém Campo e `_equipe` já inclui contas classificadas sem depender de staff. A criação abre Campo. Classificar conta antiga e cobrir continuam com Campo recusado. `app/core/views_contas_setores.py:124,385`, `app/colaboradores/services/contas_setores.py:69,265,288,489`.

| Setor | Retirada do padrão de fábrica e atual |
|---|---|
| SUP | Minha equipe |
| GER | Minha equipe |
| Campo | Faltas, Férias, Escala e Postos |

A coluna Campo fica exclusivamente com Minha equipe e **“Só no celular”**. `app/colaboradores/migrations/0060_contas_e_setores.py:13-25`, `app/core/views_contas_setores.py:300-317`.

A migration guarda a fotografia dos níveis afetados, trava o quadro, desativa somente `concessao_fixa`, atualiza os níveis e reativa o gatilho dentro da mesma transação. A volta restaura a fotografia e o padrão anterior. `app/colaboradores/migrations/0060_contas_e_setores.py:61-87`.

Empréstimos internos existentes fora das concessões proibidas são conservados. Qualquer concessão atual indevida para Campo é zerada. O escritor de níveis impede sua recriação. `app/colaboradores/services/contas_setores.py:411,446,451`.

**Sobre a T2 de x_8:**

- `_fotografia` continua lendo por usuário e inclui Campo.
- `_contexto_modulo` inclui as contas Campo em Minha equipe.
- `atos_da_concessao` recusa todos os níveis proibidos.
- Os formulários novos de Cobrir e Encerrar não aparecem para Campo.
- Campo fica fora da comparação e da futura tabela da virada.

Pontos de encaixe na T1: `app/core/views_contas_setores.py:209,300,353,436`, `app/colaboradores/services/contas_setores.py:408,489`.

A migration incrementa `RevisaoContas`, invalidando o Desfazer de uma fotografia anterior ao pouso. O escritor também confere os níveis a restaurar. O lote 1 da T2 ainda não apresenta o botão Desfazer, mas o escritor já existe. `app/colaboradores/services/contas_setores.py:461-481`.

## 8. Estado no minuto depois do pouso [nao verificado]

Segundo x_7, com as consequências previstas pelo contrato:

| Dado | Estado esperado |
|---|---|
| 1 ligação existente | Conservada, espécie interna. |
| 216 postos ativos | Conservados. |
| 5 postos com dono, 1 dono distinto | Mesmos pares posto e dono. A pessoa aparece com “Sem acesso de campo”. |
| 1 login pessoal com direito direto | Permissão registrada, resposta efetiva falsa enquanto não receber Campo ativa. |
| 10 superusuários ativos | Resposta de superusuário preservada. |
| Perfil Supervisor de Posto | Continua com zero pessoas. |

A identidade comum entre o titular da ligação, o dono dos postos e o login com direito direto é [nao verificado]. As consequências acima decorrem de `app/colaboradores/models.py:670-700`, `app/colaboradores/services/estrutura.py:150` e `app/colaboradores/mixins.py:334`.

**Sonda de pouso, somente leitura.** Antes e depois, chamar `donos_dos_postos` para todos os IDs de postos ativos. Comparar a lista ordenada dos pares `(posto_id, dono_id ou None)`, ou seu hash, incluindo os postos soltos. A igualdade exige os mesmos 216 IDs e os mesmos cinco pares com dono. `app/colaboradores/services/estrutura.py:150-164`.

## 9. Tamanho e lotes

Estimativa bruta, por arquivo, sobre a T2 fornecida. Os números representam **entrada/saída** e são [nao verificado].

| Produto | + | − |
|---|---:|---:|
| app/colaboradores/models.py | 5 | 2 |
| app/colaboradores/migrations/0063 (nova) | 95 | 0 |
| app/colaboradores/services/estrutura.py | 25 | 12 |
| app/colaboradores/services/contas_setores.py | 37 | 15 |
| app/colaboradores/services/desligamento.py | 5 | 5 |
| app/colaboradores/mixins.py | 7 | 1 |
| app/api/login_helpers.py | 7 | 2 |
| app/api/credencial.py | 3 | 0 |
| app/api/views.py | 2 | 0 |
| app/core/views.py | 3 | 0 |
| app/core/admin.py | 15 | 1 |
| app/core/credenciais.py | 12 | 3 |
| app/core/views_quadro.py | 3 | 1 |
| app/core/views_contas_setores.py | 15 | 10 |
| app/core/views_supervisao_campo.py | 16 | 86 |
| app/core/views_painel_campo.py | 2 | 4 |
| app/core/urls.py | 0 | 3 |
| app/core/atos_de_gestao.py | 4 | 1 |
| app/templates/core/config/_contas_setores_conta.html | 8 | 6 |
| app/templates/core/config/_contas_setores_contas.html | 2 | 1 |
| app/templates/core/partials/_supervisores_quadros.html | 3 | 23 |
| app/templates/core/partials/_supervisores_linha.html | 3 | 10 |
| app/templates/core/partials/_supervisor_gaveta.html | 3 | 4 |
| app/templates/core/partials/_supervisores_pessoas.html | 0 | 10 |
| app/templates/core/partials/_supervisores_script.html | 15 | 110 |
| app/templates/core/partials/_painel_campo_dia.html | 1 | 1 |
| **Total** | **291** | **311** |

Testes, arquivos sob os respectivos diretórios `tests/`: [nao verificado]

| Arquivo | + | − |
|---|---:|---:|
| test_supervisao_campo.py | 45 | 45 |
| test_smoke_supervisao_campo.py | 40 | 45 |
| test_ligacao_conta.py | 10 | 10 |
| test_chave_contas.py | 10 | 10 |
| test_contas_setores_catalogo.py | 6 | 6 |
| test_contas_setores_quadro.py | 20 | 8 |
| test_contas_setores_sombra.py | 10 | 12 |
| test_contas_setores_tela.py | 4 | 4 |
| test_painel_campo.py | 5 | 1 |
| test_contas_setores_migration.py | 52 | 0 |
| test_contas_setores_escritor.py | 45 | 8 |
| test_porta_posto_supervisor.py | 22 | 10 |
| test_desligamento_bloqueia_conta.py | 25 | 4 |
| test_gestao_campo.py | 28 | 14 |
| test_painel_do_app.py | 8 | 4 |
| test_app_35.py | 5 | 2 |
| test_credencial_por_estado.py | 20 | 0 |
| test_login_campos.py | 12 | 0 |
| test_contrato_trocar_senha.py | 10 | 0 |
| test_r15_token_por_credencial.py | 8 | 0 |
| **Total** | **385** | **183** |

**Ordem dos lotes**, com RED antes de cada implementação e um único pouso ao final. Durações [nao verificado]. [nao verificado]

| Lote | Minutos | Entrega |
|---|---:|---|
| 1 | 28 | Modelo, migration reversível, gatilhos, unicidade concorrente e padrão de fábrica. |
| 2 | 32 | Escritores, separação das espécies, atos permitidos e desligamento atômico. |
| 3 | 30 | Todas as portas de entrada e juiz `tem_acao`. |
| 4 | 30 | Contas e setores, sobre a T2, incluindo cobertura, quadro e Desfazer. |
| 5 | 32 | Gestão de campo, Soltar, destinos, gavetas e retirada dos caminhos órfãos. |
| 6 | 30 | Histórico, provas integradas das duas ordens de bloqueio e regressões de interface. |

Excesso estimado de **152 linhas de produto e 18 de teste**. Só a adaptação da Gestão de campo representa aproximadamente 290 linhas brutas, principalmente retiradas. `app/templates/core/partials/_supervisores_script.html:161-484`, `app/core/views_supervisao_campo.py:69-249`.

Podem ir para a lista acabamentos visuais do quadro antigo e melhorias de apresentação da trilha, desde que a origem do ato continue identificável. O corte deixa os demais achados que não bloqueiam o pouso para a lista da obra, conforme x_1, TETO. [nao verificado]

A retirada dos caminhos que perdem todos os chamadores é exigida pela L-111. Mesmo postergando esses acabamentos, o orçamento completo continua acima do teto. `app/docs/LEIS.md:139`.

## 10. Os testes que caem antes [nao verificado]

**REDs de origem e do corte:**

| Caso | Prova |
|---|---|
| Origem, ordem 1 | A possui SUP04 e CAMPO01. Bloquear Campo retira ícone e página na sessão pessoal já aberta, conserva SUP04 e os postos com aviso. |
| Origem, ordem 2 | Reativar Campo sem senha, bloquear SUP04 e confirmar que Campo e postos continuam válidos. Repetir partindo das duas ativas. |
| Pessoa B | Apenas DP01, sem posto. Fora do quadro, busca e destinos. Login pessoal recusado, inclusive com permissão direta legada. |
| (1) | Uma viva de cada espécie,

[truncado em 20000 de 24187 caracteres]

## 29/12 01:10 · sessao a959a2068d43 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: encerrar | falta: frescor dos atos externos e prova para afrouxar o relógio | produto 0, teste 0 | precisa do Ronald: sim | onde: app/docs/CORTES.md:2862

## 1. Por ato

- **I:** aviso gravado, pessoa e alcance relidos no próximo pedido da tela, antes dos filtros e contadores. `app/chamados/services/resolver_lavrado.py:30-46,104-130`
- **R:** próxima reconstrução, programada a cada 10 minutos. Uma rodada demorada ou pulada pode prolongar o atraso. `app/config/crons.py:431-432`
- As referências marcadas **F3** são as linhas de destino do patch fornecido em x_6.

| Ato | Dentro da Resolver hoje | Fora hoje | O que a F3 acrescenta |
|---|---|---|---|
| Batida nova | I se decorrente de porta reconhecida | R | Aviso pelo julgamento da célula, inclusive quando falta célula. F3 `app/ponto/signals.py:113-120` |
| Batida anulada ou ordem trocada | I | R | Aviso na alteração e exclusão. F3 `app/ponto/registro_batida.py:386-395,450-468` |
| Justificativa ou foto | I nos efeitos gravados pelas portas reconhecidas | R | Avisos indiretos de célula, vínculo e chamado. F3 `app/chamados/services/vinculos.py:88-105` |
| Resposta da pessoa | Sem porta direta identificada | R | Aviso pela escrita da resposta. F3 `app/chamados/models.py:5357-5370` |
| Chamado aberto, fechado ou reaberto | I | R | Aviso no nascimento e transição. F3 `app/chamados/signals.py:216-221`, `app/chamados/models.py:338-342` |
| Disputa | I | R | Aviso nas alterações e nas perguntas. F3 `app/chamados/signals.py:134-143,293-310` |
| Ausência decidida | I | R | Avisos pelos efeitos em células e chamados. F3 `app/ponto/portas/celula.py:1803-1808` |
| Célula editada | I | R | Aviso direto de edição e regeneração. F3 `app/ponto/portas/celula.py:403-406,805-808` |
| Folga | I | R | Avisos na permuta, desfazimento e regeneração. F3 `app/ponto/portas/celula.py:1396-1401,1476-1480` |
| Vínculo e escala | I nas portas reconhecidas | R | Aviso pelos efeitos da regeneração. F3 `app/ponto/portas/celula.py:403-406` |
| Feriado | I para feriado que vira trabalho | R | Efeitos indiretos nas células e chamados. F3 `app/ponto/portas/celula.py:805-808` |
| Hora extra decidida | Ao vivo no próximo pedido | Ao vivo no próximo pedido | Nenhuma emissão específica adicional demonstrada. `app/chamados/services/resolver_lavrado.py:48-56`; x_7_f3_arquivos.txt:1-62 |
| Desligamento | Porta direta não identificada | R | Efeitos indiretos nos chamados e perguntas. F3 `app/chamados/models.py:338-342,5357-5370` |
| Cron que muda caso | Não se aplica | R | Avisos nas portas comuns e lavras em lote. F3 `app/chamados/veredito_lavrado.py:245-262` |

A cobertura atual da tabela acima vem do reconhecimento da origem e dos sinais em `app/chamados/services/lista_resolver_lavrada.py:301-323`, `app/chamados/signals.py:408-489`, `app/chamados/services/limbo_folgas.py:97,130` e `app/chamados/services/resolver_he.py:133-134,167-168`.

A tela lê a lista pronta quando válida, relê as pessoas avisadas e monta a HE na hora. A gaveta é sempre viva. Com tabela inválida, aviso falho ou geração superior a 25 minutos, volta à leitura viva. `app/chamados/services/resolver_lavrado.py:20-56,104-130`; `app/chamados/views_resolver.py:327-370`.

## 2. O que ainda falta de verdade

- **Frescor externo:** os atos feitos fora da Resolver podem aguardar o relógio. Esse atraso foi expressamente aceito para a F4. `app/docs/CORTES.md:2863-2864`
- **Afrouxar o relógio:** ainda depende da cobertura dos atos externos e das 24 comparações previstas. `app/docs/CORTES.md:2518,2862`
- **Casos decididos:** uma decisão avisada pela Resolver fica protegida contra o retorno pela fotografia antiga. Uma decisão externa pode continuar aparecendo até a reconstrução, ou reaparecer transitoriamente por fotografia concorrente. `app/chamados/services/resolver_lavrado.py:30-46`; `app/chamados/services/lista_resolver_lavrada.py:445-479`
- **Cobrança:** a cobrança em massa revalida casos vivos sob trava; a lista atrasada pode omitir casos cobravelmente novos. A cobrança individual nasce da gaveta viva, mas sua porta tem uma proteção menor contra alterações concorrentes. Esse risco independe da F3. `app/chamados/views_cobrar.py:66-107,135-177`; `app/chamados/services/resolver_caso.py:362-366`

Cobrança efetivamente errada por atraso da tabela em produção: [não verificado].

## 3. Um escritor só

**Fica o emissor da F4.** Ele preserva a ocorrência, trata falha e invalida o controle quando necessário. Sai o emissor homônimo da F3, que tem outro contrato de retorno e outro tratamento de falha. `app/chamados/services/lista_resolver_lavrada.py:326-403`; F3 `app/chamados/services/lista_resolver_lavrada.py:365-405`; `CLAUDE.md:11-16,23-25`

| Parte da F3 | Aproveitamento |
|---|---|
| `avisos_resolver.py` | Interface de sinal reaproveitável futuramente, ligada ao emissor vigente. F3 `app/chamados/services/avisos_resolver.py:1-27` |
| `consumir_avisos_resolver` | Dispensável com a cadência atual. O relógio já publica e confirma. `app/chamados/services/lista_resolver_lavrada.py:445-479` |
| Campos novos do aviso | Reservados aos alcances gerais e comparações futuras. F3 `app/chamados/models.py:5769-5837` |
| Emissão nas portas de `ponto/` | Aproveitável quando houver novo pedido de frescor externo, preservando a transação e o custo da batida. `app/docs/CORTES.md:2520` |
| Migration 0064 | **Colide.** A `0064_origem_mensagem_dp.py` também sucede a 0063. Se necessária futuramente, a migration da F3 precisa suceder a já existente. `app/chamados/migrations/0064_origem_mensagem_dp.py:5`; F3 `app/chamados/migrations/0064_avisos_resolver.py:5` |

## 4. Junção mínima

Para manter a entrega aceita da F4, a junção mínima é **zero linhas**. `app/docs/CORTES.md:2863-2866`

| Arquivos | Produto | Teste | [nao verificado]
|---|---:|---:|
| Emissor, sinais e serviços de chamados | 0 | 0 |
| Portas de ponto | 0 | 0 |
| Comando, migration e cron | 0 | 0 |
| Testes correspondentes | 0 | 0 | [nao verificado]
| **F3 inteira** | **787** | **1.491** |

A F3 inteira representa 62 arquivos, 2.278 adições e 226 exclusões. A divisão acima é a contagem do patch fornecido, incluindo documentação e scripts em produto. `x_6_f3_produto.patch`; `x_7_f3_arquivos.txt:63`

Já existem testes de emissão dentro da Resolver, batida externa sem SQL adicional e decisões que permanecem fora da lista. `app/chamados/tests/test_avisos_resolver.py:212-285`; `app/chamados/tests/test_resolver_lavrado.py:826-858`

## 5. Decisão pela lei viva

**(c) Encerrar a F3, mantendo o relógio de 10 minutos e colocando o frescor externo na lista.** A ENTRADA-DE-OBRA permite encerrar pelo caminho existente quando se esgota o teto, e o MENOS-E-MAIS favorece a solução já disponível. `CLAUDE.md:179-183,255-281`

A saída custa zero linhas e nenhuma volta adicional. O x_2 autorizou 100 linhas de produto e 220 de teste exclusivamente para o bloco 2. O x_3 autorizou 15 e 40 exclusivamente para dois pontos determinados. Nenhum deles autoriza uma reconstrução geral da F3. `app/docs/CORTES.md:2846-2849`; `x_3_ultima_volta.txt:1`

**Precisa de palavra nova para encerrar definitivamente**, porque o corte da F4 manteve expressamente a entrega posterior da F3 e as comparações para afrouxar o relógio. `app/docs/CORTES.md:2862,2872`; `CLAUDE.md:27-28`

## 6. O que se perde

- **Juntar:** perde a economia de uma solução já implantada e reabre o custo de integrar dois emissores. `x_6_f3_produto.patch`; `CLAUDE.md:23-25`
- **Reduzir:** preserva parte do frescor externo, mas exige novo teto e delimitação das portas e provas restantes. `app/docs/CORTES.md:2518,2846`
- **Encerrar:** perde a atualização imediata por atos externos e a possibilidade prevista de afrouxar o relógio. `app/docs/CORTES.md:2862-2864`

### Não conferido

- Frequência e duração reais do atraso externo em produção. [não verificado]
- Entrega da competência 12/2026 nas três empresas. [não verificado]
- Resultado efetivo das 24 comparações e dos testes. [não verificado] [nao verificado]
- Custo da emissão da F3 na batida real após a junção. [não verificado]

## 29/12 01:09 · sessao deee1df14f93 · - · - · origem=Ronald (tmux)

- A LEI-AKITA exige origem, testemunha e escritor único (`CLAUDE.md:11-16,23-25`). F4 deve manter o gravador existente.
- A ENTRADA-DE-OBRA permite encerrar quando a solução existente atende, registrando o restante na lista (`CLAUDE.md:255-283`). MENOS-E-MAIS evita criar mecanismo desnecessário (`CLAUDE.md:179-183`).
- O atraso externo de uma volta foi aceito expressamente (`app/docs/CORTES.md:2863-2866`). As 24 comparações para afrouxar o relógio permanecem pendentes (`app/docs/CORTES.md:2862`).
- O teto x₂ autoriza apenas uma volta do bloco 2, 100 linhas de produto e 220 de teste (`app/docs/CORTES.md:2846-2849`). X₃ autoriza exclusivamente dois pontos, 15/40, conforme anexo fornecido. A junção ampla exige novo aval.
- A migração F3 0064 depende da 0063, assim como a 0064 existente (`app/chamados/migrations/0064_origem_mensagem_dp.py:5`). Há duas folhas concorrentes.
- F3 inteira, pelos anexos x₆/x₇, soma 787 adições de produto e 1.491 de teste, respectivamente 151 e 75 exclusões. [nao verificado]
- O atraso da lista sozinho não provoca cobrança errada, pois a gaveta consulta a pessoa novamente (`app/chamados/views_resolver.py:328-360`). Existe corrida independente entre abrir a gaveta e cobrar; a cobrança individual não reconfere o verbo vivo (`app/chamados/views_cobrar.py:66-108,135-140`). A F3 fornecida não altera essa porta.

## 29/12 01:09 · sessao b2a67cad9a9b · - · - · origem=Ronald (tmux)

F4 usa a lista pronta nas consultas da página e relê imediatamente as pessoas avisadas (app/chamados/views_resolver.py:263-268; app/chamados/services/resolver_lavrado.py:30-45). Atos externos aguardam a próxima fotografia, normalmente a cada 10 minutos (app/config/crons.py:431). A gaveta é viva e HE consulta decisões vigentes a cada leitura (app/chamados/views_resolver.py:340; app/ponto/services/gestao_he.py:489-502).

- Batidas novas materializadas pela decisão, flip e retratação: sinais F4 dentro da Resolver (app/chamados/signals.py:413,459-462). F3 estende aos atos externos, inclusive exclusões (x_6, alterações de ponto/signals.py e registro_batida.py).
- Justificativa, resposta, abertura, fechamento, reabertura e disputa: sinais F4 condicionados à origem (app/chamados/signals.py:424-474). F3 amplia a emissão nas portas e nas alterações externas (x_6, models.py, signals.py e serviços de chamados).
- Ausência, célula, folga, escala e feriado convertido em trabalho: cobertura F4 nas portas autorizadas (app/chamados/services/lista_resolver_lavrada.py:301-323; app/chamados/signals.py:451-489; app/chamados/services/limbo_folgas.py:130). F3 amplia células e seus eventos, inclusive os efeitos indiretos dos demais atos (x_6, ponto/portas/celula.py).
- HE decidida por qualquer tela já é lida vigente (app/ponto/services/gestao_he.py:489-502). Desligamento e cron externo não estão nas portas F4 (app/chamados/services/lista_resolver_lavrada.py:301-323). Não há emissão direta deles no patch fornecido da F3.
- F3 não traz emissão explícita completa para os 41 atos nem agendamento do consumidor (x_6, config/crons.py:846; app/chamados/models.py:5707-5748).
- A lista atrasada não determina a cobrança em massa: há confirmação viva sob trava (app/chamados/views_cobrar.py:66-90,169-177). Cobrança individual origina-se na gaveta viva (app/chamados/services/resolver_caso.py:362-366), porém sua POST não reverifica o verbo/status (app/chamados/views_cobrar.py:77-79,135-140). Uma gaveta já aberta pode cobrar um caso alterado, risco anterior e independente da tabela.
- F4 tem teste de decisões que não reaparecem e teste de batida externa sem aviso nem SQL adicional (app/chamados/tests/test_resolver_lavrado.py:826-858; app/chamados/tests/test_avisos_resolver.py:245-285). A abrangência da F3 implica refazer este último contrato de custo.

## 29/12 01:08 · sessao f24d0da13b1d · - · - · origem=Ronald (tmux)

**Modelo.** `LigacaoConta` ganha `especie`, com valores interna/campo, restrição de titular colaborador para Campo e unicidade parcial por `(colaborador, especie)`, conservando a unicidade por usuário (`app/colaboradores/models.py:670-700`). O escritor `estrutura.ligar_conta` deriva a espécie do setor sob trava do usuário (`app/colaboradores/services/estrutura.py:434-455`). Conta não classificada permanece interna. Triggers nos dois lados conferem a correspondência sob a mesma trava, aproveitando a imutabilidade de `ContaEquipe` (`app/colaboradores/migrations/0060_contas_e_setores.py:101-119`). A migration atômica 0063 reclassifica a linha existente como interna e troca a restrição; a volta imediata cabe com x7. Depois de duas ligações vivas coexistirem, voltar à restrição antiga sem perder períodos é impossível: a reversão deve recusar essa situação. Tempo real de trava [não verificado].

**Portas.**

- Site e aplicativo, ambos os kernels: `autenticar_colaborador` recusa explicitamente Campo. `is_admin_user` exclui Campo em ambas as formas, objeto e filtro (`app/api/login_helpers.py:88-100,132-173`; `app/core/views.py:47-80`; `app/api/views.py:219-238`; `app/api/views_core.py:199-218`).
- JWT access e refresh: guarda no início de `confere`, já compartilhado (`app/api/credencial.py:105,185-199`; `app/api/views.py:79-145`; `app/api/views_core.py:129-195`).
- Bridge: autenticação JWT na emissão e recusa explícita antes do login direto no consumo (`app/api/views.py:3021-3056`; `app/core/views.py:1253-1275`).
- `/admin/`: sem staff e sem senha utilizável, recusa antes do login. Proteger alteração de senha, privilégios, edição e exclusão de CAMPO na classe existente, e autenticação administrativa explicitamente se houver senha artificial (`app/core/admin.py:139-227`; `app/config/urls.py:25-26`).
- Troca de senha do dono e redefinição: guarda no escritor, inclusive caminhos administrativos (`app/core/credenciais.py:329-395,500-528`; `app/core/views.py:291-335`; `app/api/views.py:2888-2952`; `app/api/views_core.py:1194-1258`). Recuperação autônoma de senha [não verificado].

**Atos.** `_setor` recebe parâmetro permissivo apenas de `criar_conta`; criação Campo usa gerador existente, ativa, sem staff, sem senha, sem gerar marca de troca (`app/colaboradores/services/contas_setores.py:69-115,265-301`). `atos_da_conta` admite apenas os atos do corte e recusa pessoa de fora. `definir_pessoa` e `definir_pracas` continuam escritores. Reativação exclui Campo de `_em_preparacao` e passa sem redefinição. Cobertura recusa origem e destino Campo, inclusive os formulários novos da T2. Liberação e troca consultam postos exclusivamente para Campo (`app/colaboradores/services/contas_setores.py:180-242,303-399,482-510`; `app/core/credenciais.py:313-324,445-486`; `app/colaboradores/services/estrutura.py:492-518`). Desligamento substitui `.first()` pela lista relida das duas contas e chama `bloquear_conta_de_desligado` para ambas, juntando os avisos na mesma transação (`app/colaboradores/services/desligamento.py:187-200,241-246,270-272`; `app/core/credenciais.py:412-426`).

Estimativa incremental de produto, excluídos quadro e migration do padrão de fábrica [não verificado].

| Arquivo | Entra | Sai |
|---|---:|---:|
| `models.py` | 5 | 2 |
| Migration da espécie | 65 | 0 |
| `estrutura.py` | 25 | 12 |
| `contas_setores.py` | 25 | 12 |
| `credenciais.py` | 12 | 3 |
| `desligamento.py` | 5 | 5 |
| `api/login_helpers.py` | 5 | 2 |
| `api/credencial.py` | 3 | 0 |
| `api/views.py` | 2 | 0 |
| `core/views.py` | 3 | 0 |
| `core/admin.py` | 15 | 1 |
| `views_contas_setores.py` | 8 | 5 |
| `_contas_setores_conta.html` | 4 | 3 |

Mutantes adicionais: unicidade antiga `['colaborador']`; remoção da unicidade composta para corrida ORM em transações independentes; incompatibilidade da espécie `NEW.especie <> especie_conta` → `FALSE`; guarda de login Campo retorna `user,None,None` em vez da recusa, com senha forjada na fixture; remoção da guarda de JWT e do bridge; criação `password=None` → senha fixa; desligamento `list(...)` → `[:1]`; retirada da restrição de edição de Campo no admin. [não verificado]

## 29/12 01:08 · sessao d1d7390e963e · - · - · origem=Ronald (tmux)

Itens 6 e 7 enviados ao agente principal, com censo, alterações sobre T2, reversão da migration, mutantes e estimativas brutas.

A gestão de campo exige aproximadamente 290 linhas de alteração, incluindo remoção dos leitores e atos que ficam órfãos. `app/docs/LEIS.md:139`, `app/core/views_supervisao_campo.py:69-249`, `app/templates/core/partials/_supervisores_script.html:161-484`. Estimativa [não verificado].

A mudança do quadro exige invalidar o Desfazer anterior pela revisão e conservar os empréstimos dos setores internos. `app/colaboradores/services/contas_setores.py:461-481`, `app/colaboradores/migrations/0060_contas_e_setores.py:61-87`.

Nenhuma alteração ou teste executado. [nao verificado]

## 29/12 01:08 · sessao 5b9743f6836e · - · - · origem=Ronald (tmux)

Censo concluído, enviado ao agente principal com referências, escolha do juiz, pontos de adaptação da T2 e testes afetados. [nao verificado]

A recomendação é julgar `gestao_campo` diretamente pela ligação de campo viva e ativa em `app/colaboradores/mixins.py:334-348`, preservando o superusuário e ignorando concessões avulsas desse direito. A ligação permanece sob o escritor registrado em `app/core/portas.py:471`, conforme `CLAUDE.md:11-15,23-25`.

A latência real da migration em produção permanece [não verificado].

## 29/12 01:05 · sessao ca763a006184 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: escrever o contrato em leitura | onde: app/docs/JUIZES.md:56

**DIVERGENCIA:** nenhuma confirmada contra as regras vivas consultadas (CLAUDE.md:26 e :163; x_1_aval.txt:12).

**OBSERVACOES**

1. Registrar a ENTRADA-DE-OBRA no RELATO e manter o teto aprovado (x_1_aval.txt:3 e :14).
2. Explicitar no contrato as proibições de converter espécies, atribuir Campo a pessoa de fora, redefinir, exigir, promover, cobrir ou emprestar (x_1_aval.txt:5-6).
3. Preservar a recusa de liberar ou trocar conta de campo com postos, o Desfazer condicionado à conta ativa e o histórico por pessoa, identificando a conta de cada ato (x_1_aval.txt:8).
4. Incluir o destino do + Supervisor, a retirada da busca geral de colaboradores, a nota Só no celular, a exclusão de Campo da tabela da virada e o registro do futuro login CAMPO no BACKLOG (x_1_aval.txt:7-9).
5. Manter o censo dos escritores, a trilha e os selos contra escrita paralela. O escritor registrado de LigacaoConta é estrutura.py (app/core/portas.py:467; CLAUDE.md:26).
6. Nas três telas, preservar os pousos separados, o recorte por posto, a leitura exclusiva e os limites de tempo do aval anterior (app/docs/CORTES.md:3517-3526).
7. Se o login pessoal passar por ser superusuário, o AVISO deve dizer que esse teste não prova a conta de campo (x_1_aval.txt:7). [nao verificado]

**NAO VERIFICADO:** o hash da T1, a migration 0060, o cabimento efetivo nos tetos e o número atual de logins com gestao_campo. O dado fornecido não contém essa contagem.

**3. Alcance das emendas:** os oito avais são alcançados nos pontos alterados. Nenhum trecho remanescente contrário foi identificado (x_1_aval.txt:12). A regra anterior de ligação neutra permanece aplicável às contas internas (app/docs/CORTES.md:1847).

**4. Juiz:** cabe no existente. A autoridade registrada para permissão de tela é `tem_acao` (app/docs/JUIZES.md:56; app/colaboradores/mixins.py:322). O ícone e a página já consultam essa função (app/api/painel_do_app.py:58; app/core/views_gestao_campo.py:10). A escolha da fonte da resposta é técnica, sujeita ao escritor único (CLAUDE.md:26).

## 29/12 01:01 · sessao 98c1622e5d29 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

RESUMO: verde | produto 1 de 8, teste 7 de 12 | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/services/veredito_celula.py:569

- D-1: teto 55 → 56, justificado ao lado do número. A leitura existente usa cache de 60 segundos, e a leitura fresca da grade é condicional e descarta a marca do botão. A consulta adicional é fixa. Medida fornecida: 56 consultas, 254 ms. `app/core/tests/test_selo_performance.py:260`, `app/ponto/catalogo/ausencias.py:249,261,308`, `app/escala/utils.py:1310`, `app/colaboradores/services/calendario.py:1045`.
- D-2: união de conjuntos com `|= set(...)`, preservando a leitura. `app/ponto/services/veredito_celula.py:569`.
- D-3: função registrada na classificação existente. `app/core/tests/test_medida_turno_do_par.py:362`.
- D-4: confirmado por contagem estática que o único campo adicional é `TipoAusencia.botao_no_resolver_dia`. CONSUMIDO passa a 46 e DECLARACAO a 73. `app/core/configuracao_efeito.py:132`, `app/core/tests/test_contract_configuracao_nao_mente.py:253`.

**Mutantes para reproduzir os quatro RED de x_9**

- `test_calendario`: restaurar `'colaboradores/N/calendario': 55,` — `app/core/tests/test_selo_performance.py:262`.
- `test_nenhum_escritor_fora_do_censo`: restaurar `abertas_antes.update(chamados_models.PerguntaDisputa.objects.filter(` — `app/ponto/services/veredito_celula.py:569`.
- `test_a_classificar_publicado_sem_entrar_como_criterio_amplo`: excluir `'colaboradores/services/calendario.py::abono_oferecido_no_dia',` — `app/core/tests/test_medida_turno_do_par.py:362`.
- `test_o_numero_do_E0_esta_de_pe`: restaurar `self.assertEqual(len(consumido), 45, 'o CONSUMIDO mudou de tamanho: %s' % sorted(consumido))` — `app/core/tests/test_contract_configuracao_nao_mente.py:254`.

Diff conferido, sintaxe válida nos quatro arquivos. Sem commit. [nao verificado]
Suite, execução dos mutantes e nova medição de consultas após a cura: [nao verificado]. [nao verificado]

## 29/12 00:59 · sessao 761f2ef797cc · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 2 de 2 | proximo: medida na sombra | onde: app/ponto/motor_calculo_v2.py:3244

### B2 — Ensaio da pausa

- **12x36:** `desconta_pausa = pre_assinalada or bool(intervalos) or _liq > 360`. (`app/ponto/motor_calculo_v2.py:3244`)
- **Comercial:** mesma mudança, mantendo o limite de 240. (`app/ponto/motor_calculo_v2.py:3712`)
- Ambas usam o recorte `intervalos` já calculado nas linhas 3238 e 3708.
- Diff conferido. Exatamente duas linhas substituídas, inclusive com os comentários preservados.

### Caso de origem — 19/12/2026

- Presença informada: 582,03 min.
- Antes, com a guarda falsa: 582,03 − 0 = **582,03 min**. (`app/ponto/motor_calculo_v2.py:2098`)
- Depois, com intervalo reconhecido no recorte: 582,03 − 58,40 = **523,63 min**. (`app/ponto/motor_calculo_v2.py:2096-2098`)
- Gabarito fornecido: 523,64 min. A diferença de 0,01 min e a janela efetivamente usada no caso estão [nao verificado].

### Leitores e guardas

- `desconta_pausa`: guardas nas linhas 3245 e 3713 e `_recuperar_entrada`, na linha 2095.
- `intra_descontada`: recuperação da entrada e teto de pontualidade (`app/ponto/motor_calculo_v2.py:1175-1185,2094-2098`), segmentação e releitura (`app/ponto/calculador/alimentacao.py:37,156`, `app/ponto/calculador/periodo.py:764`).
- `calcular_mes`: recebe o período na linha 2914. Leitores do resultado incluem fechamento, DiaPago, espelho e esmeril (`app/ponto/services/fechamento.py:419,1265,1472`, `app/ponto/services/espelho.py:1311`, `app/ponto/services/esmeril_espelho.py:208`).
- Dia curto sem pausa cadastrada ganha indenização por esta mudança? **Não.** As guardas internas permanecem nas linhas 3252 e 3721.

Quatro invariantes preservadas no diff. A medida por competência permanece [nao verificado]. (`app/docs/CORTES.md:1011`)

LEI-AKITA: origem=motor_calculo_v2.py:3244,3712 | testemunha=intervalos do juiz | RED=medida na sombra | juízes novos=0 | padrão=Single Source of Truth.

Ensaio entregue na cópia, sem commit e sem execução de testes. [nao verificado]

## 29/12 00:59 · sessao b337bf1128ff · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | commit 98cd73c2423c6c55ad9829de1b65d3e96be18ac8 | proximo: volta do construtor | onde: app/relatorios/cartao_pela_celula.py:439

### Bloqueios

**B1 — Cartão livre ainda tem duas contas.** A substituição dos números do motor depende de existir pelo menos uma falta retirada por abono. app/relatorios/cartao_pela_celula.py:439

- Reprodução: pedir cartão avulso de um único dia de trabalho em dezembro, sem batida nem ausência aprovada. O motor contabiliza falta, enquanto o TXT não recebe data descontável. app/relatorios/views.py:1160; app/ponto/motor_calculo_v2.py:3038; app/folha/export.py:228
- RED: estender `test_F6_rescisao_e_cartao_livre` para exigir zero faltas e um dia em aberto nesse recorte. app/folha/tests/test_falta_coberta_por_abono.py:166

**B2 — O rateio financeiro e a palavra do dia divergem.** A tela imprime os minutos integrais do registro em cada dia descoberto. app/ponto/services/dia_decidido.py:543

- Reprodução: lançar falta de três dias úteis, totalizando 1.440 minutos, e abonar integralmente o dia intermediário. A folha desconta 480 minutos em cada ponta, mas o espelho imprime «Falta (desconta 24h)» em cada uma. app/ponto/views.py:2583; app/folha/export.py:117; app/ponto/services/dia_decidido.py:255
- RED: acrescentar ao F3 a conferência de 8h na palavra de cada dia descoberto. app/folha/tests/test_falta_coberta_por_abono.py:119

**B3 — Vigência por empresa incompleta.** Existe apenas horizonte global. app/folha/export.py:126-134

- Reprodução: entregar dezembro de uma empresa pela porta vigente antes do pouso, mantendo outra empresa aberta. Após instalar este commit, ambas passam à regra nova, podendo alterar a conta anteriormente entregue. app/folha/views.py:311; app/folha/models.py:204; app/folha/export.py:134
- RED: estender F5 com duas empresas, uma entregue antes da ativação, exigindo respostas distintas em dezembro. Entrega anterior efetiva em produção [nao verificado]. app/folha/tests/test_falta_coberta_por_abono.py:146

### Conferência dos itens do corte

| Item | Veredito |
|---|---|
| (1) Exclusão e rateio | Cumprido na fonte financeira. DSR preservado pelo contrato existente. app/folha/export.py:148; app/folha/tests/test_falta_coberta_por_abono.py:231 |
| (2) Demais efeitos | Cumprido. A exclusão exige especificamente falta aprovada e abono integral vencedor. app/folha/export.py:158 |
| (3) Precedência | Cumprido. Maior data inicial, depois maior PK. app/ponto/turnos.py:2897 |
| (4) Férias | Cumprido. Seleção pela data inicial e exame do registro inteiro. app/ferias/models.py:145; app/folha/export.py:177 |
| (5) Vigência | Parcial. Competência e guarda respeitadas na fonte. Exceção por empresa e cartão livre têm os bloqueios acima. app/folha/export.py:129 |
| (6) Cancelamentos humanos | Execução [nao verificado]. |
| (7) Relavratura | Porta mensal e diária recebem o mapa corrigido. Aplicação seletiva, fotografia e reversão [nao verificado]. app/ponto/services/fechamento.py:1182; app/ponto/services/dia_pago.py:292 |

Falta descoberta continua descontando na fonte. Parcial, INSS e demais efeitos permanecem conforme o catálogo. Atestado e férias integrais vencedores retiram a falta alcançada. app/folha/export.py:158; app/ponto/turnos.py:2817

Duas faltas sobrepostas preservam as parcelas e multiplicidade quando descontáveis. Duas ausências abonadoras obedecem ao desempate existente. app/folha/export.py:148,228; app/ponto/turnos.py:2920

O cruzamento de competências recebe avaliação por dia, inclusive fechamento diferente por empresa. A rescisão limita as datas a dias encerrados. app/ponto/janelas.py:72; app/folha/tests/test_falta_coberta_por_abono.py:146; app/folha/services/rescisao.py:128

### Testes antigos [nao verificado]

As expectativas numéricas indicadas foram preservadas. Os ajustes acompanham a nova interface e os dublês de cobertura. O mutante de férias continua exigindo controle de uma falta e ausência de 8792 no gozo. app/folha/tests/_inventario_c3_mutantes.py:632,654; app/ponto/tests/test_razao_sobra_c11_sem_banco.py:279; app/ponto/tests/test_razao_sobra_fechamento.py:107; app/relatorios/tests/test_ramo2_c15_pdf.py:197; app/relatorios/tests/test_lavratura_parcial.py:35

### Fila — 5 itens

1. **Construtor:** provas diretas do atestado integral, férias sobre falta, duas faltas e dois abonos sobrepostos. F1 usa 09/12, enquanto o caso fornecido é de 06/12. app/folha/tests/test_falta_coberta_por_abono.py:24,109-144
2. **Inteligência:** resumo, scores e alertas novos passam pela fonte comum. Alertas já emitidos podem permanecer e o ranking conserva a contagem ampla de registros. app/inteligencia/resumo.py:45; app/inteligencia/management/commands/gerar_alertas.py:22,61; app/inteligencia/views.py:18
3. **Desempenho:** fechamento e espelho reaproveitam cobertura. Há consulta adicional por pessoa elegível nos contadores e por registro elegível no absenteísmo. TXT e rescisão também podem repetir cobertura. Custo medido de frota [nao verificado]. app/folha/export.py:154,176,901; app/relatorios/views.py:214; app/folha/services/rescisao.py:128
4. **Resolver/DP:** gaveta lê a grade lavrada e oferece acesso ao calendário, que lê a cobertura de folha. Concordância ponta a ponta após relavratura [nao verificado]. app/chamados/services/resolver.py:356; app/colaboradores/services/calendario.py:933
5. **Sessão:** registrar o caso excluído do atestado de vários dias, conferir a lista da sonda, executar a relavratura seletiva e guardar reversão. Resultado [nao verificado].

A sonda fornecida indica dois dias e 1.100 minutos potencialmente corrigíveis em dezembro, zero em janeiro. Medida posterior [nao verificado].

Leitura estática concluída. A cópia não possui metadados Git acessíveis para confirmação independente do hash [nao verificado].

## 29/12 00:57 · sessao 7416a1a6e9da · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 307 de 350, teste 285 de 310 | proximo: sessão executar RED-CERTO, mutantes e entregar ao lote 2 | onde: app/core/views_contas_setores.py:512

## 1. Entrega

Diff do lote 1 construído na cópia autorizada, dentro dos dois tetos.

- As cinco colunas apresentam os níveis persistidos, com cartões clicáveis e empréstimos destacados em amarelo. [Quadro](/home/ronald/wt-codex-escopo-por-base-003855/app/templates/core/config/_contas_setores_setores.html:17)
- A gaveta do módulo apresenta concessões, níveis de fábrica e contas que fazem ou veem. [Gaveta](/home/ronald/wt-codex-escopo-por-base-003855/app/templates/core/config/_contas_setores_modulo.html:9)
- Emprestar, retirar, definir níveis, restaurar, cobrir e encerrar passam pelos escritores existentes. [Despacho](/home/ronald/wt-codex-escopo-por-base-003855/app/core/views_contas_setores.py:512)
- Atividades reconhece os seis atos pela trilha existente. [Leitor](/home/ronald/wt-codex-escopo-por-base-003855/app/core/atos_de_gestao.py:400)

## 2. Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Guarda `tem_acao(usuario)` preservada. `app/core/views_contas_setores.py:104` |
| D-2 | GET do módulo com 404 para código inexistente. `app/core/urls.py:50`, `app/core/views_contas_setores.py:507` |
| D-3 | POST com CSRF e despacho explícito. `app/core/views_contas_setores.py:558-562` |
| D-4 | Quadro pelos níveis atuais e universo de contas da T1. `app/core/views_contas_setores.py:303-340` |
| D-5 | Cartão emprestado identifica o dono original. `app/templates/core/config/_contas_setores_setores.html:21-23` |
| D-6 | Gaveta apresenta os cinco setores e respectivos níveis. `app/core/views_contas_setores.py:354-361` |
| D-7 | Empréstimo chama o escritor canônico. `app/core/views_contas_setores.py:524-526` |
| D-8 | Concessão independente por destinatário. `app/colaboradores/services/contas_setores.py:401-425` |
| D-9 | Vedação de empréstimos protegidos, Campo e origem forjada. `app/colaboradores/services/contas_setores.py:411-425` |
| D-10 | Vê e Nada passam por `definir_leitura`. `app/colaboradores/services/contas_setores.py:477` |
| D-11 | Setor dono conserva Faz e fica sem controles. `app/colaboradores/services/contas_setores.py:401-408,428-430` |
| D-12 | Retirada recupera o nível de fábrica do destinatário. `app/colaboradores/services/contas_setores.py:470-473` |
| D-13 | Restauração integral das concessões na transação do coordenador. `app/colaboradores/services/contas_setores.py:485-492` |
| D-14 | Controles condicionais e operações idempotentes sem nova trilha. `app/colaboradores/services/contas_setores.py:428-439,453-460,485-492` |
| D-15 | Cobrir usa a PK da `ContaEquipe`. `app/core/views_contas_setores.py:599-604` |
| D-16 | Escritor valida setor, data, ligação e cobertura anterior. `app/colaboradores/services/contas_setores.py:524-542` |
| D-17 | Encerramento automático pertence à ligação. `app/colaboradores/services/estrutura.py:534-537` |
| D-18 | Data final exclusiva, explicitada na apresentação. `app/colaboradores/queries.py:107-111`, `app/templates/core/config/_contas_setores_conta.html:59` |
| D-19 | Maior nível conservado e exceção de Contas ao cobrir GER. `app/colaboradores/queries.py:140-156` |
| D-20 | Encerramento antecipado pelo escritor existente. `app/colaboradores/services/contas_setores.py:546-553` |
| D-21 | Listas Faz e Vê consomem `modulos_em_sombra`. `app/core/views_contas_setores.py:342-353` |
| D-22 | Código, titular, vaga, classificação pendente, bloqueio e acesso integral. `app/templates/core/config/_contas_setores_modulo.html:27-38` |
| D-23 | Origem compartilhada pelas gavetas, inclusive empréstimo recebido pelo setor coberto. `app/colaboradores/queries.py:149-156`, `app/templates/core/config/_contas_setores_modulo.html:1-2` |
| D-24 | Aviso obrigatório nas três superfícies. `app/templates/core/config/_contas_setores_setores.html:2`, `app/templates/core/config/_contas_setores_conta.html:58`, `app/templates/core/config/_contas_setores_modulo.html:7` |
| D-25 | Releitura do ator sob a revisão, respeitada a ordem da trava da ligação. `app/colaboradores/services/contas_setores.py:442-446,533-534,547-548` |
| D-26 | Revisão obsoleta recusada e fragmento atualizado. `app/colaboradores/services/contas_setores.py:161-177`, `app/core/views_contas_setores.py:512-539` |
| D-27 | Auditoria estrita pelo coordenador existente. `app/colaboradores/services/contas_setores.py:154-177` |
| D-28 | Frases dos seis atos e autoria histórica. `app/core/atos_de_gestao.py:400-408,612-635` |
| D-29 | Fechamento automático conserva sua trilha e fica fora da contagem de cliques. `app/colaboradores/services/cobertura_setor.py:31-43`, `app/core/atos_de_gestao.py:328` |
| D-30 | Confirmação da casa, inclusive setor e data escolhidos para Cobrir. `app/templates/core/config/contas_setores.html:133-138`, `app/templates/core/config/_contas_setores_modulo.html:16` |
| D-31 | Fragmentos atualizados, `app=1` e proteção da abertura aposentada. `app/core/views_contas_setores.py:531-539`, `app/templates/core/config/contas_setores.html:91-98,148-152` |
| D-32 | Rótulos dos atos de uma palavra. `app/colaboradores/services/contas_setores.py:428-439`, `app/core/views_contas_setores.py:481-488` |
| D-33 | Cartões e formulários utilizáveis por clique. Arrastar e Desfazer seguem para o lote 2. `app/templates/core/config/contas_setores.html:184-192`, `app/core/tests/test_contas_setores_sombra.py:458-461` |

## 3. RED-CERTO

Defeitos literais destinados à execução pela sessão. Resultado dos RED e morte dos mutantes [nao verificado].

| RED | Mutante a plantar | Resposta esperada e teste | [nao verificado]
|---|---|---|
| R1 | Omitir `escritor_ato(...)` no empréstimo. | JSP04 recebe Folha e aparece nas duas gavetas. `app/core/tests/test_contas_setores_tela.py:237` |
| R2 | Trocar `tem_acao(usuario)` por `tem_acao(usuario, 'gerir_usuarios')`. | Conta comum recusada. `app/core/tests/test_contas_setores_tela.py:278` |
| R3 | Substituir `@csrf_protect` por `@csrf_exempt`. | POST sem token recebe 403. `app/core/tests/test_contas_setores_tela.py:278` |
| R4 | Usar `c.nivel_fabrica` em `_colunas`. | Empréstimo aparece imediatamente no quadro. `app/core/tests/test_contas_setores_tela.py:237` |
| R5 | Usar `setor.pk` no lugar de `m.setor_dono_id` na origem. | Aparece DP como dono. `app/core/tests/test_contas_setores_tela.py:237` |
| R6 | Atualizar todas as concessões do módulo. | SUP e GER permanecem independentes. `app/core/tests/test_contas_setores_tela.py:301` |
| R7 | Retirar `origem != concessao.modulo.setor_dono_id`. | Reempréstimo recusado. `app/core/tests/test_contas_setores_tela.py:301` |
| R8 | Retirar a guarda de `emprestavel` ou de Campo. | Três módulos protegidos e Campo recusam Faz. `app/core/tests/test_contas_setores_tela.py:301` |
| R9 | Retirar a recusa do setor dono em `_concessao`. | Dono conserva Faz. `app/core/tests/test_contas_setores_tela.py:301` |
| R10 | Chamar `emprestar_modulo` no despacho de `nivel`. | Vê e Nada são persistidos conforme a escolha. `app/core/tests/test_contas_setores_tela.py:301` |
| R11 | Substituir `concessao.nivel_fabrica` por `'nada'` na retirada. | GER recupera Vê de fábrica. `app/core/tests/test_contas_setores_tela.py:301` |
| R12 | Incluir fechamento das coberturas em `voltar_fabrica`. | Contas, praças e coberturas preservadas. `app/core/tests/test_contas_setores_tela.py:337`, `app/colaboradores/tests/test_contas_setores_quadro.py:350` |
| R13 | Retirar `{% if quadro_alterado %}` ou as guardas de nível igual. | Sem Restaurar e sem trilha redundante. `app/core/tests/test_contas_setores_tela.py:301`, `app/colaboradores/tests/test_contas_setores_quadro.py:379` |
| R14 | Retirar a recusa de ligação inexistente ou setor próprio. | Vaga e setor próprio recusados. `app/core/tests/test_contas_setores_tela.py:337` |
| R15 | Retirar `data_fim <= hoje` ou a validação da data. | Datas vazias, inválidas ou vencidas recusadas. `app/core/tests/test_contas_setores_tela.py:337` |
| R16 | Fechar a cobertura vigente e abrir outra sem recusa. | Segunda cobertura recusada. `app/core/tests/test_contas_setores_tela.py:337` |
| R17 | Trocar `data_fim__gt=hoje` por `data_fim__gte=hoje`. | Contribuição encerra na data final, sem escrita. `app/core/tests/test_contas_setores_tela.py:369` |
| R18 | Retirar a exclusão `modulo_id == 'contas_equipe'`. | Cobertura GER conserva a exclusão. `app/core/tests/test_contas_setores_tela.py:369` |
| R19 | Executar `dado.update(origem)` incondicionalmente. | Ponto próprio continua Faz. `app/core/tests/test_contas_setores_tela.py:369` |
| R20 | Omitir `cobertura.save(update_fields=['fim_antecipado'])`. | Encerrar retira a contribuição imediatamente. `app/core/tests/test_contas_setores_tela.py:337` |
| R21 | Omitir `encerrar_cobertura_da_ligacao`. | Troca e liberação encerram o período antigo. `app/core/tests/test_contas_setores_tela.py:337` |
| R22 | Passar `coberturas={}` à projeção da gaveta do módulo. | Ambas as gavetas coincidem nos 14 módulos. `app/core/tests/test_contas_setores_tela.py:369` |
| R23 | Apresentar `linha.conta.username` como titular. | Colaborador, externo e vaga corretamente identificados. `app/core/tests/test_contas_setores_tela.py:237,337,369` |
| R24 | Retirar `linha.revisao != revisao`. | Segundo ato obsoleto recusado, com revisão atual. `app/core/tests/test_contas_setores_tela.py:301` |
| R25 | Retirar `select_for_update()` da revisão. | Dois superusuários disputam a mesma revisão, com apenas um ato confirmado. `app/colaboradores/tests/test_contas_setores_escritor.py:784` |
| R26 | Trocar `tem_acao(atual)` por `tem_acao(ator)` na releitura. | Ator rebaixado ou bloqueado não grava nenhum dos seis atos. `app/colaboradores/tests/test_contas_setores_quadro.py:389` |
| R27 | Trocar `estrito=True` por `estrito=False`. | Falha da auditoria desfaz a operação. `app/colaboradores/tests/test_contas_setores_quadro.py:305` |
| R28 | Omitir a regra de `emprestar_modulo` ou resolver autoria pelo titular atual. | Atividade apresenta empréstimo, horário e titular histórico. `app/core/tests/test_contas_setores_atividades.py:225` |
| R29 | Retirar `data-confirmar` de um formulário. | Selo da confirmação correspondente falha. `app/core/tests/test_contas_setores_tela.py:409-434` |
| R30 | Omitir o quadro OOB ou devolver a revisão anterior. | Fragmento apresenta quadro e revisão atualizados. `app/core/tests/test_contas_setores_tela.py:237,301` |
| R31 | Renderizar `Voltar ao padrão de fábrica` no rótulo do botão. | Selo exige uma palavra. `app/core/tests/test_contas_setores_tela.py:409` |
| R32 | Fazer `tem_acao` consultar `modulos_em_sombra`. | Permanecem iguais as 33 respostas e as 14 equivalências após cada ato. `app/core/tests/test_contas_setores_tela.py:237-276` |

## 4. Inventário dos leitores e escritores

**Leitores**

- Autoridade vigente — `app/colaboradores/mixins.py:334`.
- Universo, quadro e gavetas — `app/core/views_contas_setores.py:124,303,325,342,449`.
- Projeção compartilhada e período vigente — `app/colaboradores/queries.py:107-156`.
- Titular vivo e histórico — `app/colaboradores/services/estrutura.py:336-346`.
- Atividades, Gestão de campo e última atividade — `app/core/atos_de_gestao.py:637,677,718`.

**Escritores**

- Revisão, concessões e coordenação transacional — `app/colaboradores/services/contas_setores.py:29-36,154-177,453-492`.
- Cobertura — `app/colaboradores/services/cobertura_setor.py:20-43`.
- Encerramento do vínculo — `app/colaboradores/services/estrutura.py:534-537`.
- Auditoria — `app/core/observ.py:94-152`.

O registro dos escritores permanece em `app/core/portas.py:473-479`.

## 5. Selos antigos ajustados

- R7 passou a consumir a identificação do cartão juntamente com nome e nota. `app/core/tests/test_contas_setores_sombra.py:227`
- R8 admite o código `reabrir_periodo` exclusivamente no endereço da gaveta do módulo, pois coincide com o nome de um direito legado. `app/core/tests/test_contas_setores_sombra.py:246-249`
- U8 passa a exigir os 38 acionadores do quadro de fábrica, conservando a recusa de arrastar. `app/core/tests/test_contas_setores_sombra.py:441-461`
- A concorrência existente passa a disputar a revisão com dois superusuários distintos. `app/colaboradores/tests/test_contas_setores_escritor.py:784-838`

## 6. Pendências e conferência

- Conferência estática efetuada com `git diff --check` e `ast.parse` nos Python alterados.
- RED, mutantes, suíte inteira e verificação independente pela sessão [nao verificado]. [nao verificado]
- Cancelamento real, resposta atrasada e apresentação nas duas cascas em navegador [nao verificado].
- Arrastar, Desfazer e a prova de navegador do bloco completo ficam para o lote 2. O ponto de retorno do Desfazer existente é `app/colaboradores/services/contas_setores.py:496`.
- Caso JSP04 em execução e invariância das contas reais [nao verificado].

Saldo aritmético do teto conjunto da T2 após este lote de **273 linhas de produto e 255 de teste**. [nao verificado]

**LEI-AKITA:** origem=app/colaboradores/services/contas_setores.py:401-553, testemunha=app/colaboradores/queries.py:107-156 e app/colaboradores/mixins.py:334, RED=R1-R32, quem-mais-le=gaveta da conta, gaveta do módulo, quadro, Atividades e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 00:57 · sessao e34bf39fea85 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | produto 11 de 14, teste 26 de 30 | proximo: Code conferir RED, mutantes e suíte | onde: app/ponto/portas/he.py:153

- D-1. Função de leitura consulta `vigentes()` por subconsulta. `app/ponto/portas/he.py:153`
- D-2. Rescisão chama a porta e preserva a união ordenada das datas. `app/folha/services/rescisao_txt.py:87`
- D-3. Imports no topo, sem ciclo identificado na leitura estática. `app/folha/services/rescisao_txt.py:19`
- D-4. Escritor e testes anteriores preservados no diff. `app/ponto/portas/he.py:424`, `app/folha/tests/test_rescisao_txt.py:438`

### Mutantes para o RED-CERTO

| Defeito | Linha atual | Substituição mutante | Asserção que deve falhar |
|---|---|---|---|
| a | `sem_vigencia = decisoes.exclude(pk__in=DecisaoHE.objects.vigentes().values('pk'))` | `sem_vigencia = decisoes` | `app/folha/tests/test_rescisao_txt.py:446` |
| b | `sem_vigencia = decisoes.exclude(pk__in=DecisaoHE.objects.vigentes().values('pk'))` | `sem_vigencia = decisoes.filter(pk__in=DecisaoHE.objects.vigentes().values('pk'))` | `app/folha/tests/test_rescisao_txt.py:446` |
| c | `decisoes = DecisaoHE.objects.filter(colaborador=colaborador, data__range=(inicio, fim))` | `decisoes = DecisaoHE.objects.filter(colaborador=colaborador)` | `app/folha/tests/test_rescisao_txt.py:448` |
| d | `for data in sorted(set(fora) \| negadas \| set(revogadas)):` | `for data in sorted(set(fora) \| negadas):` | `app/folha/tests/test_rescisao_txt.py:459` |

Sintaxe AST conferida nos três arquivos. Diff restrito aos arquivos autorizados, sem commit. O x₂ permanece intacto. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:508`

**Pendente de certificação:** execução do RED, quantidade efetiva de consultas, importação em execução, morte dos mutantes e suíte inteira. [nao verificado] [nao verificado]

## 29/12 00:54 · sessao 361930624b40 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 15 linhas de 15, teste 60 de 60 | proximo: Code executar RED-CERTO e guardas | onde: app/chamados/services/disputa_emissao.py:796

**Entrega na cópia, sem commit.** [nao verificado]

- As duas portas passam pela mesma cerca e consultam `competencia_ja_paga`. `app/chamados/services/disputa_emissao.py:276,796,941`
- A retenção identifica a competência paga na virada e preserva a cobrança pela ata. `app/chamados/services/pergunta_no_app.py:217`
- R1 a R5 usam batidas gravadas pelo escritor de produção. `app/chamados/tests/test_guard_cross_meianoite.py:328`

**Mutantes propostos para certificação**

| Caso | Troca literal | Teste | [nao verificado]
|---|---|---|
| R1 | `_cf = _classificar_falta` → `from escala.servico_jornada import classificar_falta as _cf` | `test_hx_entradas_pendentes.py:20,22` |
| R2 | Retorno de `_classificar_falta` → `return _cf_a8(colab, data_evento)` | `test_guard_cross_meianoite.py:348` |
| R3 | Retorno de `competencia_ja_paga(...)` → `return True` | `test_guard_cross_meianoite.py:359` |
| R4 | `return False` da ausência de vizinho → `pass` | `test_guard_cross_meianoite.py:361` |
| R5 | Remover `not de.cobra_marcos_da_ata(ch) and` | `test_guard_cross_meianoite.py:366` |

**Conferência:** sintaxe dos quatro arquivos e `git diff --check` verdes. R1 é coletado pela classe em `test_guard_cross_meianoite.py:29`.

**[nao verificado]** Execução dos RED, mutantes, guardas, suíte e impacto em produção. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## 29/12 00:48 · sessao e865c0d97aea · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | produto 187 de 190, teste 218 de 220 | perguntas de lei: 0 | onde: app/core/views_gestao_campo.py:13

**O que existe e o que falta**

- A entrada do aplicativo existe, com direito `gestao_campo`, carimbo do aplicativo, 404 e proteção contra cache. Falta restringir os métodos HTTP. `app/core/views_gestao_campo.py:9-19`
- A tela ainda mostra 150 pessoas fictícias distribuídas em oito postos. Falta substituir integralmente esse universo. `app/core/gestao_campo_exemplo.py:13-50`
- O aplicativo 35 já recebe Administração → Gestão. O aplicativo anterior e o iPhone têm a entrada Chamados → Supervisão → Gestão. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`
- Ligação vigente, validade da conta de gestão e dono efetivo do posto têm leitores próprios. Falta reuni-los pelo login pessoal. `app/colaboradores/services/estrutura.py:149-164,326-339`
- A lista de postos com equipe e pessoas em turno já existe em lote. Falta aceitar o recorte do celular antes de carregar as equipes. `app/core/views_supervisao_campo.py:23-49`
- O detalhe já tem leitor de equipe, turno aberto e escala vigente. Falta a porta HTTP protegida e sua apresentação no celular. `app/colaboradores/services/gaveta_posto.py:28-51`
- O município está cadastrado no posto. Falta carregá-lo junto da empresa e praça. `app/colaboradores/models.py:219-231`
- Os testes atuais protegem a entrada, mas ainda exigem o exemplo e uma tela cujos postos não abrem. `app/core/tests/test_gestao_campo.py:73-229`
- Os três caminhos administrativos existem, sendo o direito concedido pelo Django Admin. `app/core/admin.py:114-160`, `app/templates/core/partials/_supervisores_quadros.html:27-43`
- A previsão de linhas acima inclui entradas e saídas. O tamanho efetivo do diff e o custo medido das consultas estão [nao verificado].

=== PEDIDO

# FATIA 1/3 — Entrada e Postos do supervisor no celular

PAPEL: construir

OBRA: GESTAO-DE-CAMPO-CELULAR.

APETITE: uma chamada de até 32 minutos, teto de 190 linhas de produto e 220 de teste, contando adições **mais** remoções. Uma volta depois da primeira leitura do verificador, conforme x_1 fornecido. `CLAUDE.md:277-281` [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

Referências da cópia indicada pelo identificador `019df441ef3909e9cd5c26230da3d5180622e056`. Confirmar os sítios eventualmente deslocados na main de abertura. Hash Git efetivo [nao verificado].

CASO-DE-ORIGEM: em dados de teste, 28/12/2026, competência 01/2027, dois supervisores com logins pessoais, contas de gestão distintas, direito individual e 100 pessoas distribuídas em postos distintos. Incluir um posto próprio vazio, um com turno noturno atravessando a meia-noite e um posto inativo. Cada supervisor abre Gestão pelo aplicativo, encontra exclusivamente seus postos ativos, consulta suas equipes e recebe 404 ao trocar o endereço para posto alheio. Nenhuma gravação funcional. `app/colaboradores/services/estrutura.py:149-164,326-339`, `app/colaboradores/services/gaveta_posto.py:28-51`

ARQUIVOS:

- `app/colaboradores/services/estrutura.py`
- `app/core/views_supervisao_campo.py`
- `app/core/views_gestao_campo.py`
- `app/core/urls.py`
- `app/templates/core/gestao_campo.html`
- `app/core/gestao_campo_exemplo.py`
- `app/core/tests/test_gestao_campo.py`

**Distribuição prevista do teto**

| Produto | Linhas \+ e − |
|---|---:|
| Retirada do exemplo integral | 50 |
| Recorte em estrutura | 16 |
| Parametrização dos leitores de postos | 14 |
| Entrada, busca e detalhe | 38 |
| URL | 2 |
| Template compartilhado | 67 |
| **Total previsto** | **187** |

`app/core/gestao_campo_exemplo.py:1-50`, `app/colaboradores/services/estrutura.py:326-339`, `app/core/views_supervisao_campo.py:23-49`, `app/core/views_gestao_campo.py:1-19`, `app/core/urls.py:26`, `app/templates/core/gestao_campo.html:1-42`

Teste: reservar 100 linhas para retirar o exemplo, suas expectativas, nomes e imports, e 118 para preparação do caso, RED, guardas, consultas e navegador. Total previsto 218. `app/core/tests/test_gestao_campo.py:1-30,34-47,114-117,141-231`

Se exceder o teto, cortar primeiro acabamento visual adicional, busca por município e preservação cosmética do filtro na volta. Reusar um único template para lista e detalhe. Preservar integralmente a segurança, os dados obrigatórios e suas provas. Se ainda exceder, registrar o saldo e parar sem propor pouso incompleto. `CLAUDE.md:22-31,277-281`, `app/docs/LEIS-UI.md:12-27`

leitores:

- `app/core/views_gestao_campo.py:9-19` — portão e resposta sem cache.
- `app/core/utils.py:46-65,74-94` — carimbo e seleção da casca.
- `app/colaboradores/mixins.py:322-334` — direito `gestao_campo`.
- `app/colaboradores/models.py:322-323,351,670-695` — login pessoal, posto da pessoa e ligação da conta de gestão.
- `app/colaboradores/services/estrutura.py:149-164,326-339` — donos, contas válidas e ligações vigentes.
- `app/core/views_supervisao_campo.py:23-49` — identificação, equipe, nomes e total em turno.
- `app/colaboradores/services/gaveta_posto.py:28-51` — equipe, turno e escala.
- `app/ponto/turnos.py:2359-2452` — turno aberto em lote.
- `app/escala/alimentacao.py:332-372` — vínculo vigente em lote.
- `app/core/templatetags/hasner_filters.py:76-110` — rótulo da escala.
- `app/colaboradores/models.py:219-231` — empresa, praça e município.
- `app/core/busca.py:116-147,172-178` — busca da casa.
- `app/core/filtro.py:165-211` — filtragem da lista carregada.
- `app/api/painel_do_app.py:58-60` — ícone Gestão.
- `app/chamados/views.py:740-758`, `app/templates/chamados/partials/_quadro_supervisao.html:2-8` — entrada anterior pelo aplicativo.
- `app/core/context_processors.py:194-210`, `app/templates/core/_voltar.html:1-11` — cascas e retorno.

escritores:

- Nenhum escritor funcional será chamado pelas portas desta fatia. `app/core/views_gestao_campo.py:13-19`
- `app/colaboradores/services/estrutura.py:408-468` — escritores da ligação e troca da conta, usados pelo cadastro administrativo existente.
- `app/colaboradores/services/estrutura.py:167-178,266-305` — escritores da atribuição e retirada dos postos.
- `app/core/admin.py:114-160` — administração protegida dos privilégios.
- `app/core/views.py:1269` — sessão carimbada pelo portão existente.
- `app/core/observ.py:73-83` — registro de falha de leitor da casa.
- Lembretes comuns de página conforme x_1 e `app/docs/CORTES.md:3176`.

decisoes:

- D-1. A entrada permanece `/webview/gestao-campo/`, com o nome `core:gestao_campo` e o portão `gestao_campo_liberada` consumido por Chamados. `app/core/urls.py:26`, `app/core/views_gestao_campo.py:9-15`, `app/chamados/views.py:740-758`
- D-2. Criar em `app/colaboradores/services/estrutura.py` a função compartilhada `recorte_gestao_campo(usuario)`, recebendo exclusivamente a conta do login pessoal e devolvendo os IDs dos postos próprios ativos e o queryset das pessoas ativas desses postos. `app/colaboradores/models.py:322-323,351`, `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-3. O recorte compõe `ligacoes_vivas`, `contas_de_gestao` e `donos_dos_postos`. Selecionar os candidatos do cadastro e conservar somente os donos efetivos julgados pelo leitor existente, inclusive quando há vínculos antigos concorrentes. `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-4. Sem ligação vigente, devolver postos vazios e queryset de pessoas vazio. `app/colaboradores/services/estrutura.py:335-339`
- D-5. Ligação cuja conta esteja desativada, seja login de colaborador ou tenha perdido a condição de conta de gestão devolve o mesmo recorte vazio. `app/colaboradores/services/estrutura.py:326-339`
- D-6. A pessoa desligada recebe recorte vazio, conforme o julgamento já presente em `donos_dos_postos`. `app/colaboradores/services/estrutura.py:149-164`
- D-7. Login sem `Colaborador.usuario` correspondente recebe recorte vazio, mesmo que o teste simule carimbo válido. `app/colaboradores/models.py:351`, `app/api/login_helpers.py:149-163`
- D-8. O superusuário se submete ao mesmo recorte pelo login pessoal. Sem pessoa e ligação válida, recebe a resposta vazia. Nenhum tratamento de visão integral para teste. `app/colaboradores/mixins.py:322-334`, `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-9. Recalcular o recorte a cada abertura segundo a ligação vigente. A troca para outra conta válida conserva os postos próprios da pessoa. A perda da ligação válida elimina seu alcance. `app/colaboradores/services/estrutura.py:448-468`
- D-10. Conservar `get_postos_visiveis` e `get_colaboradores_visiveis` para todos os consumidores atuais. O novo leitor será consumido pelas três telas deste celular. `app/colaboradores/mixins.py:198-258`
- D-11. Ambas as portas respondem 404 a quem não tem o direito ou não possui carimbo de aplicativo. Parâmetro `app=1` e User-Agent sozinhos continuam insuficientes. `app/core/views_gestao_campo.py:9-15`, `app/core/utils.py:46-82`
- D-12. Acrescentar `/webview/gestao-campo/posto/<int:pk>/`, protegendo o detalhe pelo mesmo portão e selecionando o posto dentro do recorte ativo. Posto alheio, inativo e inexistente recebem o mesmo 404 genérico, sem revelar sua existência. `app/core/urls.py:26`, `app/colaboradores/services/estrutura.py:149-164`
- D-13. Ambas as portas aceitam GET e HEAD, mediante `require_safe` ou a guarda equivalente da casa. Qualquer método restante é recusado. Para cliente autorizado e requisição regular, POST recebe 405. `app/core/views_gestao_campo.py:13-19`
- D-14. Parametrizar `postos_e_donos` e `postos_com_equipe` com o universo autorizado opcional, mantendo o comportamento de quem os chama hoje sem argumento. Aplicar a restrição antes da carga dos postos, das equipes, da busca e de qualquer limite. `app/core/views_supervisao_campo.py:23-49`, `app/core/views_painel_campo.py:107-124`
- D-15. Exibir **Postos**, com **Todos N**, sendo N o tamanho da lista efetivamente apresentada, inclusive quando a busca está preenchida. `app/docs/LEIS-UI.md:12-20`
- D-16. Cada linha de posto apresenta nome, empresa, praça, município, quantidade de integrantes da equipe e quantidade em turno agora. O detalhe identifica nominalmente quem está em turno. `app/core/views_supervisao_campo.py:23-49`, `app/colaboradores/models.py:219-231`
- D-17. A busca por nome de posto ou pessoa encontra exclusivamente postos autorizados. Buscar pessoas pelo leitor `qs_colaborador` restrito ao queryset de pessoas do recorte antes da avaliação ou limite e reunir os resultados na lista de postos. Exibir cada posto correspondente uma única vez. `app/core/busca.py:116-147`, `app/core/views_supervisao_campo.py:34-49`
- D-18. A lista inclui o posto próprio sem integrantes, informando equipe vazia e zero pessoas em turno. Preservar a classificação da casa `sem_escala`, que não equivale a posto totalmente descoberto. `app/colaboradores/services/gaveta_posto.py:28-37`, `app/ponto/selecao_periodo.py:237-249`
- D-19. O detalhe apresenta nome e dados do posto, a equipe com nomes, escala vigente e indicação de turno aberto de cada integrante, consumindo `equipe_com_escala` uma vez por abertura do detalhe. `app/colaboradores/services/gaveta_posto.py:39-51`
- D-20. Apresentar a escala pelo rótulo da casa. Caso a escala pertença a outro posto, seu nome só pode aparecer se esse posto também pertencer ao recorte. `app/core/templatetags/hasner_filters.py:76-110`, `app/templates/colaboradores/partials/painel_posto.html:58`
- D-21. Turno aberto, inclusive o noturno iniciado no dia anterior, vem exclusivamente de `turnos_abertos_de`. Equipe cadastrada e presença agora são grandezas distintas. `app/colaboradores/services/gaveta_posto.py:28-37`, `app/ponto/turnos.py:2359-2452`
- D-22. **Falta gente**, **Completos**, **Dia**, **Noite**, **Folga**, **Semana** e seus números, filtros e barras ficam ausentes do HTML. `app/docs/LEIS-UI.md:39-54`, `app/colaboradores/services/gaveta_posto.py:53-70`, `app/docs/CORTES.md:3049-3065`
- D-23. Quem tem o portão liberado e está sem postos lê exatamente **“Você ainda não tem postos sob sua supervisão.”** Nenhum outro posto, pessoa ou total da empresa. Frase de x_2, seção 3. `app/colaboradores/services/estrutura.py:149-164,326-339`
- D-24. Postos lê cadastro de equipe, escala e turno. Nenhuma lista, número, marca ou texto de chamado integra esta fatia. Na Pessoa e no Meu dia, toda leitura de chamado do próprio titular partirá de `chamados_do_colab`, conforme x_1 e x_6. `app/colaboradores/services/gaveta_posto.py:28-51`, `app/chamados/services/janela_colab.py:49-54`
- D-25. Nenhuma gravação funcional em GET ou HEAD. Admite-se somente sessão, lembretes comuns de página e registro existente de falha de leitor. `app/docs/CORTES.md:3176`, `app/core/observ.py:73-83`
- D-26. Com 100 pessoas, prever de 10 a 12 consultas de produto na lista e de 11 a 13 no detalhe. Fixar no teste teto de **14 consultas na lista e busca e 15 no detalhe**, excluindo somente sessão, autorização e contexto comum de página. Capturar também as consultas da resposta HTTP inteira. A estimativa é estática e a medição efetiva está [nao verificado]. `app/colaboradores/services/estrutura.py:149-164,326-339`, `app/colaboradores/services/gaveta_posto.py:28-51`, `app/ponto/turnos.py:2359-2452`, `app/escala/alimentacao.py:332-372`
- D-27. As consultas de produto não podem crescer por posto nem por pessoa. Provar a lista com muitos postos e 100 integrantes e o detalhe com 100 integrantes no mesmo posto, incluindo escala personalizada e rótulos renderizados. Carregar município junto da empresa e praça. `app/core/tests/test_supervisao_campo.py:508-539`, `app/colaboradores/services/gaveta_posto.py:39-51`
- D-28. Usar um template compartilhado com `base_tpl`, `hx-view-sm`, cartões, campo de busca, lista de linhas que abrem o detalhe e o componente Voltar. `app/templates/core/gestao_campo.html:1,18-21`, `app/static/css/hasner-ponto.css:289,392`, `app/templates/core/_voltar.html:1-11`
- D-29. Voltar do detalhe leva a Postos. A prova de navegador a 375 px cobre abertura, busca, detalhe e retorno, sem rolagem lateral. Exercitar diretamente ambas as cascas por teste de renderização controlado, pois o acesso real carimbado escolhe `base_app.html`. `app/core/context_processors.py:194-210`, `app/core/tests/navegador_com_portas.py:111-159`
- D-30. Conservar os caminhos Gestão pelo painel do aplicativo 35 e pelo quadro SUPERVISÃO de Chamados nos anteriores e no iPhone. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`, `app/core/tests/test_app_35.py:76-96`
- D-31. Retirar o arquivo `gestao_campo_exemplo.py`, seus imports, testes dependentes e símbolos exclusivos, incluindo `PessoaExemplo`, `POSTOS_EXEMPLO`, `PESSOAS`, `resumir_pessoas`, `ROTULOS` e os identificadores do resumo fictício. Preservar os testes da permissão, carimbo e entradas reais. `app/core/gestao_campo_exemplo.py:6-50`, `app/core/tests/test_gestao_campo.py:141-260`

RED:

| Caso e resposta esperada | Defeito literal a plantar |
|---|---|
| R1. Supervisor A abre lista e número exclusivamente próprios. | Chamar `postos_com_equipe()` sem passar o recorte. |
| R2. O detalhe alheio, inativo e inexistente responde 404. | Buscar por `Posto.objects.get(pk=pk)` sem o recorte. |
| R3. Buscar nome exclusivo da equipe de B retorna lista vazia para A. | Fazer a busca de pessoas sobre `qs_colaborador(q)` sem restringi-la às pessoas do recorte. |
| R4. Após trocar a ligação durante o dia, a próxima abertura usa a ligação atual. | Guardar os IDs autorizados na sessão e reutilizá-los. |
| R5. Conta ligada desativada deixa a lista vazia. | Validar a existência da ligação somente por `ligacoes_vivas`. |
| R6. Sem conta, desligado e login sem pessoa recebem recorte vazio. | Usar todos os postos ativos quando não houver pessoa ou ligação. |
| R7. Superusuário sem pessoa vê a mesma resposta vazia. | Introduzir `if usuario.is_superuser: return todos_os_postos`. |
| R8. Navegador, aplicativo sem direito e parâmetro `app=1` respondem 404. | Substituir `carimbo_app` por `modo_app` ou retirar `tem_acao` do portão. |
| R9. GET e HEAD abrem, POST recebe 405 e os demais métodos são recusados. | Retirar a guarda de métodos de uma das duas portas. |
| R10. Nenhuma linha funcional criada, alterada ou excluída pelas leituras. | Inserir `LogAuditoria.objects.create(...)` em GET autorizado como registro de abertura. |
| R11. Todos coincide com a lista, inclusive após a busca. | Calcular o total antes de filtrar a lista. |
| R12. Posto vazio permanece na lista e não recebe classificação inventada de descoberto. | Filtrar postos pela existência de integrantes. |
| R13. Turno noturno aberto aparece em turno agora. | Considerar somente batida de entrada da data civil corrente. |
| R14. Contagem em turno corresponde aos integrantes marcados no detalhe. | Usar o tamanho da equipe como quantidade em turno. |
| R15. Não aparecem Falta gente, Completos, Dia, Noite, Folga e Semana. | Renderizar `Completos 0` ou uma aba Semana sem leitor nesta fatia. |
| R16. Consulta em lote mantém o teto e não cresce com postos ou integrantes. | Chamar `equipes([posto.pk])` em laço por posto, ou buscar escala individualmente. |
| R17. Caso de turno e escala de pessoa própria cujo vínculo aponta para posto alheio preserva o sigilo territorial. | Renderizar incondicionalmente `posto_da_escala.nome`. |
| R18. Postos e detalhe abrem e retornam corretamente a 375 px. | Retirar o link do detalhe ou impor largura mínima superior à viewport. |

Fundamento dos RED: D-1 a D-31, `app/core/tests/test_gestao_campo.py:49-138`, `app/core/tests/test_supervisao_campo.py:508-539`, `app/core/tests/test_smoke_contas_setores.py:125-148`, `CLAUDE.md:22-24`.

Os mutantes do contrato sobre posto parcialmente ocupado contado como totalmente descoberto, equipe contada como posições vagas, cobertura vencida e resposta do DP contada como pendência pessoal ficam para as fatias que entreguem essas leituras. Nesta fatia, o posto vazio e a igualdade dos números com suas listas têm RED próprio. `app/ponto/selecao_periodo.py:237-249`, `app/docs/CORTES.md:3049-3065`, x_2 seção 9.

O mutante de sigilo do chamado interno do próprio titular e os de tipo de ausência no assunto, texto livre e histórico ficam em Pessoa e Meu dia, conforme x_1 e x_6. `app/chamados/services/janela_colab.py:49-54`

GUARDA:

- RED antes pelo endereço HTTP real. Registrar a resposta esperada, a falha observada e o defeito plantado que o teste derruba. `CLAUDE.md:22-24` [nao verificado]
- Reusar a preparação de login carimbado dos testes existentes. Testar Android, iPhone, navegador sem carimbo, direito retirado e acesso após troca de ligação. `app/core/tests/test_gestao_campo.py:49-138`
- Preparar os dados e completar o login antes de fotografar o banco. Contar linhas das tabelas funcionais antes e depois de GET, HEAD, busca, detalhe autorizado, detalhe recusado e POST recusado. Comparar também os valores ou capturar SQL para derrubar UPDATE sem mudança de quantidade. Executar os callbacks da requisição. Excluir da comparação apenas as ressalvas expressas do x_1, identificadas pelo escritor existente. `app/core/tests/test_contas_setores_sombra.py:45-48`, `app/core/tests/navegador_com_portas.py:111-120`
- Provar o limite de consultas também com os rótulos de escala renderizados e iniciar o teste variando o número de postos e pessoas. `app/core/tests/test_supervisao_campo.py:508-539`
- No Chromium da casa, entrar pelo teste com carimbo real, abrir Postos, buscar, abrir detalhe, voltar e conferir `scrollWidth <= clientWidth` a 375 px. Provar `base.html` em render controlado e a recusa da rota pelo navegador comum. `app/core/tests/navegador_com_portas.py:111-159`, `app/core/tests/test_smoke_contas_setores.py:125-148`, `.claude/skills/front-ui/SKILL.md:14-17`
- Seguram o pouso vazamento territorial, gravação funcional, contador divergente, perda da guarda de entrada ou página quebrada. `CLAUDE.md:8-31`, `app/docs/LEIS-UI.md:12-27`
- A sessão mede na sombra, antes do pouso, lista e detalhe com 100 pessoas, no mínimo dez aberturas d

[truncado em 20000 de 25450 caracteres]

_8187 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
