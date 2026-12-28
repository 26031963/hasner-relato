# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 12:01** · publicado em **28/12/2026 12:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 28/12 10:37 · sessao 386ae1f5d611 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 26 de 45, teste 78 de 130 | proximo: Code comprovar REDs, mutantes e suíte, seguido do opus verificador | onde: app/colaboradores/views.py:363

- **D-1.** Calendários direto e padrão passam pelo catálogo recortado com `vinculos_visiveis`. A ausência desses calendários não quebra o painel. `app/colaboradores/views.py:363`, `app/escala/escopo.py:25`.
- **D-2.** Carimbo antes da renderização, condicionado à recusa efetiva do aceite de folga. `app/chamados/views.py:987`, `app/chamados/services/fio.py:876`.
- **D-3.** Guardas de gravação indicadas consultam novamente as competências pelo juiz existente. `app/colaboradores/mixins.py:192`, `:145`.

### RED-CERTO

| RED | Defeito literal / mutante | Regra corrigida | Falha esperada |
|---|---|---|---|
| R1 | Restaurar `if recortado and escala_ativa:` com a união original dos calendários. | `calendarios = catalogo_visivel(request.user, catalogo, 'folga_calendario_id')` | Exposição do calendário alheio. `app/escala/tests/test_escopo_do_supervisor.py:243`. |
| R2 | Substituir a condição do carimbo por `if request.method != 'POST':` ou `if True:`. | `if not getattr(request, '_aceite_de_folga_recusado', False):` | Resposta comum permanece não lida ou aceite recusado carimba indevidamente. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:261`. |
| R3 | Restaurar `if recortado_por_posto(autor):`. | `if recortado_por_posto(autor, sem_cache=True):` | Permissão vencida aceita a folga após a retirada do setor DP. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:238`. |

Mordida dos mutantes e motivo efetivo dos REDs [nao verificado].

### Guardas de gravação

**Passaram a consultar novamente**

- Aceite de folga. `app/chamados/services/validacao.py:546`.
- Declaração em texto. `app/chamados/services/declaracao_texto.py:707`.
- Aceitar folga limbo, corroborar e realocar régua. `app/chamados/views.py:457`.

**Já consultavam na entrada das respectivas portas**

- Corroborar e realocar na lista do termômetro. `app/escala/views.py:790`.
- Aplicar proposta da lista. `app/escala/views.py:832`.

### Resultado vizinho

O caso de cadastro no posto próprio com vínculo de escala em posto alheio perde o calendário direto, conforme o recorte solicitado. A expectativa no próprio R1 foi atualizada. `app/escala/tests/test_escopo_do_supervisor.py:249`.

### Conferência pendente

- Consultas efetivas das telas e regressões dos perfis amplos [nao verificado].
- Suite, execução dos REDs e mutantes [nao verificado]. [nao verificado]

Construção entregue para certificação pelo Code e verificação final pelo opus.

## 28/12 10:36 · sessao d0dc3a99afe0 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | bloqueia 0 | fila 0 | commit ad6a151855f90ec1ae8046f56224591614b336df | proximo: comboio após suíte verde | onde: CLAUDE.md:175-176

1. **C8: correto.** A origem `sistema` reproduz a declaração da produção (app/chamados/views_cobrar.py:123-126) e satisfaz a guarda (app/chamados/services/nota.py:90-91). A prova de duplicidade e concorrência permanece íntegra (app/chamados/tests/test_resolver_cobrar_massa.py:333-361).
2. **E16: correto.** O token satisfaz o requisito da cobrança em massa (app/chamados/views_cobrar.py:215-227). Permanecem as verificações de envio, origem, autoria e chamada do push (app/chamados/tests/test_origem_mensagem_dp.py:65-68,234-241).
3. O patch fornecido contém somente os dois ajustes, ambos confirmados na cópia (app/chamados/tests/test_resolver_cobrar_massa.py:71-73; app/chamados/tests/test_origem_mensagem_dp.py:236-237). Diff integral entre commits [nao verificado], pois a cópia não contém `.git`.

Prova anexada: os dois testes reprovavam antes, os 40 passaram depois e os 3.375 testes adicionais passaram (x_3_prova.txt:2-5). Contagem dos 247 módulos e suíte integral [nao verificado]. [nao verificado]
Aval expresso para os dois ajustes (x_4_aval.txt:1).

## 28/12 10:32 · sessao ba0b61b7c693 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: verde | produto 56, teste 165 | proximo: Code certificar RED, mutantes e suite | onde: app/relatorios/cartao_pela_celula.py:262

## Implementação

- Esgotadas voltam à comparação financeira por `fechamento_lido`, reutilizando o mapeamento de rubricas. `app/relatorios/cartao_pela_celula.py:262`
- Apuração indisponível segue pelo caminho existente de erro da medida. `app/folha/porta_export.py:727`
- Recuperáveis são contadas pelo cadastro vigente, inclusive sem mensal ou DiaPago. `app/folha/porta_export.py:538`
- A competência inteira recebe contador próprio, abrangendo as empresas ativas. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:57`
- Os dois números chegam ao carimbo, à apresentação da tentativa vigente e ao somador. `app/folha/porta_export.py:838,1472`; `app/templates/folha/_estado_da_porta.html:1`; `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:149`
- Espelho e PDF compartilham mapa e instante da medida. `app/folha/porta_export.py:559,568`; `app/relatorios/pdf_espelho.py:325`
- O PDF qualifica explicitamente o resumo e o saldo mensal com a marca. `app/relatorios/pdf_espelho.py:453,528`

## RED e mutantes a plantar

| RED esperado | Antes → depois do defeito |
|---|---|
| Esgotada com 3h apuradas e 2h gravadas. Uma pessoa divergente, cartão marcado com 2h. `app/folha/tests/test_porta_conta_pendente.py:61` | Remover integralmente o ramo `if estado_conta == ESGOTADA:` de `divergencia`. |
| Recuperável excluída e comparação normal após baixa. `app/folha/tests/test_porta_conta_pendente.py:97` | `if estado_conta == RECUPERAVEL:` → `if estado_conta == ESGOTADA:`. |
| Apuração indisponível acusa erro. `app/folha/tests/test_porta_conta_pendente.py:114` | `raise ValueError('sem apuracao atual para col%s' % colab.pk)` → `return {}`. |
| Empresa com duas recuperáveis, uma sem dado financeiro. Competência inteira com três. `app/folha/tests/test_porta_conta_pendente.py:130` | Restabelecer `excluidos = set()`, `excluidos.add(it['colaborador_id'])`, `excluidos.update(_com_dado & recuperaveis)` e publicar `len(excluidos)`. |
| Pedidos duplicados contam uma pessoa. `app/folha/tests/test_porta_conta_pendente.py:139` | `Colaborador.objects.filter(pk__in=recuperaveis, empresa=empresa).count()` → `pedidos_financeiros_sem_baixa().filter(colaborador_id__in=Colaborador.objects.filter(pk__in=recuperaveis, empresa=empresa).values('pk')).count()`, importando a função existente. |
| Carimbo preserva 2 e 3, vinculados à tentativa vigente. `app/folha/tests/test_porta_conta_pendente.py:167` | Omitir `'contas_chegando_competencia'` de `lavrar`, ou trocar `r.get('contas_chegando_competencia')` por `r.get('contas_chegando')`. |
| Somador publica três recuperáveis globais e conserva o selo verde. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:204` | Retirar `'contas_chegando_competencia'` de `DA_COMPETENCIA`. |
| Uma e 300 pessoas recebem o mesmo mapa e instante. `app/folha/tests/test_porta_conta_pendente.py:143` | Remover `contas=pendencias` individualmente de cada uma das três chamadas. Separadamente, remover `contas=contas` do coletor mensal. |
| PDF apresenta resumo e saldo gravados com marca. `app/relatorios/tests/test_o48_passo3_cartao_le_online.py:136` | Restabelecer `Paragraph(r['conta_chegando'], style_small)` ou retirar `{marca_saldo}` da linha do banco de horas mensal. |

## Testes existentes alterados [nao verificado]

- A prova estrutural anterior conserva suas asserções em `test_exclusao_estrutural_preserva_coleta_he`. A prova financeira chama a medida real, com três jornadas de 9h líquidas sobre jornada prevista de 8h. `app/folha/tests/test_porta_conta_pendente.py:53,61`
- Testes do comando e do carimbo exigem os dois alcances, inclusive carimbo antigo e tentativa substituída. `app/folha/tests/test_porta_conta_pendente.py:121,167`; `app/folha/tests/test_porta_do_export.py:589`
- Dublês atualizados conforme o novo retorno do comando, preservando as asserções existentes. `app/folha/tests/test_he_retem_so_o_colab.py:114,227`; `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:23`
- O48 passa a conferir a apresentação gravada e marcada nos dois estados de pendência. `app/relatorios/tests/test_o48_passo3_cartao_le_online.py:122`

## Consultas adicionais estimadas

| Leitura | 1 pessoa | 300 pessoas |
|---|---:|---:|
| Abertura do carimbo | 0 | 0 |
| Contadores dos dois alcances | Até +2 | Até +2 |
| Perguntas repetidas ao juiz na medida | Eliminadas | Eliminadas |
| Apuração das esgotadas | Até 1 chamada | Até 300 chamadas |

Estimativa estática. `app/folha/porta_export.py:538,559,568,1472`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:57,75`; `app/relatorios/cartao_pela_celula.py:266`.

## Conferência e pendências

- Diff entregue na cópia, dentro dos tetos de 75 linhas de produto e 180 de teste. AST dos módulos alterados e `git diff --check` conferidos. Sem commit. [nao verificado]
- Resultado efetivo das 3h pela autoridade, execução dos RED, morte dos mutantes, suite, consultas reais e caso de produção col707 [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/relatorios/cartao_pela_celula.py::divergencia, testemunha=fechamento_lido e conta_pendente, RED=tabela acima, quem-mais-le=porta do TXT, carimbo e somador, juizes novos=0, padrao=Single Source of Truth.

## 28/12 10:30 · sessao f1707576c1ff · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: verde | produto 4 de 8, teste 80 de 80 | proximo: Code conferir RED-CERTO e suíte | onde: app/chamados/reconciliador.py:1728

## Cura

```python
if monotonic() - inicio >= prazo_s:
    pendentes = pendentes.filter(pedido_recalculo__tipo='batida')
```

A condição atua exclusivamente na releitura entre grupos já enfileirados. `app/chamados/reconciliador.py:1724-1729`.

### Por que a passada acaba

Após o prazo, somente pedidos de batida são incorporados. Eles não ampliam `por_colab`. Cada iteração retira um grupo ordinário e, quando o último sai, a condição de término existente encerra a passada. `app/chamados/reconciliador.py:1743-1756,1810-1811`.

### RED-CERTO

| RED | Defeito literal proposto para o mutante | Falha esperada |
|---|---|---|
| P7 | Remover `if monotonic() - inicio >= prazo_s:` e seu filtro | Entrega mais de dois grupos. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:168` |
| P8 | `pendentes.filter(pedido_recalculo__tipo='batida')` → `pendentes.none()` | Perde a prioridade da batida. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:176` |
| P9 | Antes do filtro, inserir `pendentes.exclude(pedido_recalculo__contains={'tipo': 'batida'}).update(processado_em=agora)` | A próxima passada perde uma regeneração. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:183` |
| P10 | Retirar o `if` e manter o filtro de batida incondicionalmente | Inverte a ordem esperada antes do prazo. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:194` |
| F7 | Desindentar `empresa.chave_fila_desatualizada = _gravar_chave_fila(empresa, batida_recalculo_na_fila, fila_mostrada, ator)` para fora do `atomic` | A chave permanece alterada apesar da falha da auditoria. `app/colaboradores/services/estrutura.py:40-47`, `app/colaboradores/tests/test_empresa_recalculo_fila.py:53` |
| F8 | `('%s: %s' % (type(exc).__name__, exc))[:500]` → `type(exc).__name__` | A trilha perde o texto original do erro. `app/chamados/reconciliador.py:1775`, `app/ponto/tests/test_batida_recalculo_fila.py:212` |

Execução dos REDs e mutantes [nao verificado].

## Testes existentes [nao verificado]

Os auxiliares de P1 a P6 passaram a aceitar quantidade de grupos e relógio simulado, preservando seus valores padrão e suas asserções. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:53-62`.

F7 e F8 ganharam exclusivamente testes. [nao verificado]

## Conferência

- Diff restrito aos quatro arquivos autorizados.
- Sintaxe AST e `git diff --check` conferidos.
- Resultados da suíte, mutantes, comportamento em produção e medida de tempo [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/reconciliador.py::consumir_eventos_celula, testemunha=pedido gravado no evento, RED=P7 a P10, F7 e F8, quem-mais-le=app/chamados/management/commands/consumir_eventos_celula.py:31 e testes da fila, juizes novos=0, padrao=Transactional Outbox. [nao verificado]

## 28/12 10:29 · sessao 836e3b7432f2 · HORA-ESCRITA-LE-O-MES · leitura · origem=Code

RESUMO: achado | mesma classe sim | decisao encerrar | proximo: usar a resposta da pergunta | onde: app/chamados/services/declaracao_texto.py:664

**1. Mesma classe — sim.** O leitor transforma uma declaração em oferta incorreta.

- x_2: “A volta fabrica 07:00”. (x_2_leitura_2.md:45)
- x_1: “agora oferece 08:00 como ENTRADA, contrariando a declaração”. (x_1_leitura_3.md:5)

**2. Bloqueios.**

- Segundo: bloqueia pelo PRINCÍPIO. São 19 notas de 13 pessoas, com 18 propostas aplicáveis e uma recusada. (CLAUDE.md:166-169; x_3_medida_em_producao.txt:35-54)
- Primeiro: o erro é anterior à cura. A ausência de produtor, porém, não foi demonstrada. A porta aceita `\d`, o casamento usa `int` e o escritor conserva a hora recebida. Pelo PRINCÍPIO, permanece bloqueio do contrato integral. Seria saldo com ausência de produtor demonstrada. (app/chamados/views.py:1190-1196; app/chamados/services/declaracao_texto.py:148-150,328,462-464; CLAUDE.md:169-171)

**3. A redução por tipo.**

- Fecha o segundo bloqueio na classe. Casando primeiro e descartando o tipo oposto, mantém 78 ofertas corretas (49 aplicáveis, 29 recusadas), retira 19 incorretas e perde zero corretas **quanto a hora e tipo**. (x_3_medida_em_producao.txt:5-34)
- **Filtrar antes de casar é mais correto.** Com ENTRADA declarada às 10:00, faltando E às 08:00 e S às 10:00, o casamento atual escolhe S. Filtrando antes, oferece E às 10:00, dentro da tolerância. (app/chamados/services/declaracao_texto.py:26,154-162,663-668)
- Quantas ofertas adicionais esse filtro recuperaria em produção: [nao verificado].

**4. Dia declarado.**

Pode oferecer para outro dia. O escritor grava o dia do marco casado, mas o leitor ignora essa parte da nota. Os faltantes podem mudar para a véspera. (app/chamados/services/declaracao_texto.py:139-146,462-464,645-667)

Ocorrências em produção: [nao verificado]. Uma cura da classe completa precisa conferir também o `DD/MM` do marco candidato, preservando a saída noturna legítima. (app/chamados/services/declaracao_texto.py:139-146,168,463)

**5. DECIDIDO PELA LEI ENTRADA-DE-OBRA (5): encerrar | contestavel.**

- Impacto informado: 282 notas, 132 pessoas. O corte de dez pessoas não determina o encerramento. Minutos por competência e dinheiro afetado: [nao verificado]. (x_6_a_pergunta_respondida.txt:1; CLAUDE.md:263-269)
- O aval concedeu uma volta, já consumida. A redução exige outra alteração e outra leitura. A lei permite redução que caiba no teto disponível. (x_5_aval.txt:2; x_6_a_pergunta_respondida.txt:1; CLAUDE.md:231-242,277-281; app/docs/CORTES.md:1077; app/docs/LEIS.md:593)
- Existe saída pela validação da resposta da pergunta, conforme o dado fornecido. Encerra pela saída existente do item (3). (x_6_a_pergunta_respondida.txt:1; CLAUDE.md:270-272)

Identidade Git e execução dos testes: [nao verificado]. [nao verificado]

Dieta de leitura: excedi a janela pedida em CLAUDE.md:162-289 e app/chamados/services/declaracao_texto.py:13-173.

## 28/12 10:27 · sessao 29368ced1490 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: achado | lado B | proximo: pedir aval para os dois acertos | onde: CLAUDE.md:31-32

**1. A lei escrita**

- O item 4 autorizou literalmente uma volta limitada à linha do inventário. O aval do comboio preservou os tetos e as opções. x_3_a_pergunta_respondida.txt:1, x_5_aval_do_comboio.txt:8.
- O PRINCÍPIO considera regressão um bloqueio e exige suíte verde. CLAUDE.md:166-177. [nao verificado]
- O CODEX manda voltar à cura quando a leitura final reprova. A ENTRADA-DE-OBRA limita novas voltas ao teto autorizado. .claude/skills/cura-e-selos/SKILL.md:43-51, CLAUDE.md:277-281.
- A PARADA 2 preserva o escopo literal. A PARADA 3 permite decidir pela lei escrita. A PARADA 5 permite decidir o encaixe técnico. CLAUDE.md:193-215, .claude/skills/paradas-e-avais/SKILL.md:40-46.
- RAIAS E POUSO determina separar o comboio diante de vermelho ou conflito. O pouso pré-aprovado exige suíte verde. .claude/skills/raias-e-pouso/SKILL.md:41-50.
- Há precedentes expressos para acertos de testes dentro do teto e para refazer cópia sem consumir volta. São autorizações de obras específicas. app/docs/CORTES.md:1341,1862,2195,2460-2462.
- A frase de x_7 confirma a conduta anunciada. A obrigação decorre da lei e do limite do aval. x_7_o_que_a_sessao_disse_que_faria.md:23, CLAUDE.md:31-32.

**2. Os testes** [nao verificado]

- C8 preserva as asserções de cobrança única, reserva e concorrência. A origem `sistema` mantém válida a chamada à porta real. Ressalva: a nota criada agora tem origem preenchida, enquanto uma nota histórica pode ter origem nula. app/chamados/tests/test_resolver_cobrar_massa.py:65-74,333-359, app/chamados/views_cobrar.py:35-52.
- E16 preserva integralmente a prova de envio, autoria e origem da mensagem. O token torna a pessoa elegível à cobrança. app/chamados/tests/test_origem_mensagem_dp.py:65-69,234-241, app/chamados/views_cobrar.py:215-226.

**3. Outra saída**

- Mantendo ambos os testes intactos, não identifiquei saída legítima. Seria necessário contornar a guarda de origem ou a seleção de pessoas com aparelho. app/chamados/services/nota.py:90-95, app/chamados/views_cobrar.py:102-104,215.
- Resultado da suíte após os acertos: [nao verificado]. [nao verificado]

**4. Pergunta para aval**

- (a) Autorizar uma volta adicional limitada aos dois testes, quatro linhas, seguida de releitura, suíte, selos e leitura final. [nao verificado]
- (b) Encerrar a obra sem pousar, mantendo o comportamento atual.
- Custo de (a): uma nova rodada de provas. Tempo em minutos: [nao verificado]. Escopo e portões: CLAUDE.md:175-177,277-281.

## 28/12 10:24 · sessao bbce2112c54a · EVENTO-PRESO-PELA-CONVERSA · leitura · origem=Code

RESUMO: achado | decisao reduzir | proximo: recortar a baixa e provar os dois REDs | onde: app/chamados/reconciliador.py:1842

**1. Caminho de produção**

- Sim. O juiz admite destinos em dias consecutivos quando a jornada atravessa a meia-noite. `app/chamados/juizes.py:2629`
- A conversa é localizada tanto pela origem quanto pelo destino. A cura baixa o evento de D+1 quando só resta a decisão humana. `app/ponto/supra_juiz.py:719`, `app/chamados/reconciliador.py:1842`
- O emissor pode encontrar outro chamado em D e chamar `PerguntaDisputa.abrir`. O dedup anterior à chamada é por disputa. `app/chamados/services/disputa_emissao.py:220,420,471`
- A porta elege a pergunta existente pelo fato do colaborador, verifica o novo destino e o reaponta. `app/chamados/models.py:3573,3587,3639,3664`
- Captura somente a célula anterior da pergunta. O receiver lê os destinos depois da troca. O destino antigo, quando distinto da origem, perde o aviso. `app/chamados/models.py:3630,3674`, `app/chamados/signals.py:291`
- O consumidor seguinte examina o CSF nos dias do lote. Uma cobrança de intervalo sem lastro aceso pode escapar. `app/chamados/reconciliador.py:1822,1834,339`, `app/ponto/services/lastro.py:488`

**Resgate diário:** próxima execução programada, em até 24 horas, às 07:31, 07:34 ou 07:35, se as guardas permitirem. `app/config/crons.py:666`, `app/ponto/management/commands/supra_juiz.py:214`

A janela é a competência corrente, com idade máxima de 30 dias conforme o corte da empresa. Com o corte padrão 21, em 28/12 alcança 21/12, sete dias atrás. A competência anterior recebe somente alarme. O resgate após a virada é [nao verificado]. `app/ponto/janelas.py:22,72`, `app/config/crons.py:669`

**2. Redução possível**

Sim. Reter quando uma pergunta datada ainda impede o CSF, aponta para aquele chamado de outro dia e ele deixaria de ser alcançado após o reapontamento. A condição exata está no contrato abaixo. `app/chamados/reconciliador.py:1842`, `app/chamados/models.py:3664,4025`

Essa distinção preserva os testes cuja conversa atravessa dias pelo chamado de origem, que continua recebendo aviso. `app/ponto/tests/test_e4b_c12_conversa.py:65`

Dos 617 eventos, quantos permanecem retidos e quais colaboradores são afetados [nao verificado].

**3. Cura na origem**

Uma linha adicional antes de `app/chamados/models.py:3664`:
`_linhas_antes_reuso = cls.linhas_do_evento(cls.objects.filter(pk=ex.pk))`

Capturaria a pergunta, a origem e o destino anterior elegíveis. Poderia repetir avisos da pergunta e da origem já acordadas pelo receiver. O custo e a deduplicação completa [nao verificado]. `app/chamados/models.py:4035-4068`, `app/chamados/signals.py:291`

**4. DECIDIDO PELA LEI — reduzir | contestável**

Dado fornecido: 617 eventos, 12 colaboradores, até 21 dias, sem perda de dinheiro. Estratificação por competência e ocorrência de x_1 em produção [nao verificado].

O limite de dez colaboradores não obriga encerramento. O teto estourado permite reduzir. A regressão de produção bloqueia o pouso. `CLAUDE.md:166,228,266,277`, `app/docs/CORTES.md:907,1077`

A redução restringe a baixa nova aos casos seguros, preservando a reentrega existente. A cura do escritor alcançaria outros reusos. Aplicam-se o contrato do outbox, L-001, L-002, L-007 e L-130. `app/docs/CORTES.md:727`, `app/docs/LEIS.md:59,60,65,153`

**5. Contrato reduzido**

- Em `app/chamados/reconciliador.py:1814`, acrescentar `PerguntaDisputa` ao import.
- Em `app/chamados/reconciliador.py:1842`, conservar a condição atual e acrescentar:
  `or PerguntaDisputa.objects.filter(pk__in=perguntas_que_seguram_csf(ch, agora=agora), chamado_destino_id=ch.pk, conversa=False).exclude(disputa__chamado_id=ch.pk).exclude(data_evento=dia).exists()`
- RED 1: x_1 mantém evento pendente e, após reuso pela porta `abrir`, retrata uma única vez. Remover a guarda deve derrubá-lo. `app/chamados/models.py:3664`
- RED 2: conversa sozinha no mesmo dia baixa o evento e preserva o chamado. Restaurar `adiar = True` deve derrubá-lo. `app/chamados/reconciliador.py:1842`
- Preservar demais impedimentos, decisões, escritores, folha e HE. `app/ponto/supra_juiz.py:698`, `app/chamados/reconciliador.py:1798`
- REDs propostos, execução e custo efetivo [nao verificado].

## 28/12 10:24 · sessao 3a747ca8078b · HORA-ESCRITA-LE-O-MES · verificador · origem=Code

RESUMO: achado | bloqueia 2 | saldo 1 | onde: app/chamados/services/declaracao_texto.py:167

1. **BLOQUEIA 1.** O formulário aceita `hora=٠٨:٠٠` com `resposta_tocou=1`. A validação usa `\d` e o casamento usa `int`, mas a expressão nova exige dígitos ASCII. Em 14/12, o leitor continua devolvendo `12:08`. (app/chamados/views.py:1190-1196, app/chamados/services/declaracao_texto.py:148-150,168,328,462, app/chamados/services/disputa_emissao.py:1621)
   
   **BLOQUEIA 2.** Texto manual: `[Declaracao de horario] SAIDA de 14/12: 08:00 - Esqueci de bater`. A API aceita. Com único marco faltante de ENTRADA às 07:00, antes não oferecia nada; agora oferece 08:00 como ENTRADA, contrariando a declaração. Regressão alcançável pela porta, conforme CLAUDE.md:166-170. (app/api/views.py:977-983, app/chamados/services/declaracao_texto.py:148-160,650-675)

2. Sim. Fora do `fullmatch`, permanece integralmente o leitor anterior. (x_1_diff.patch, app/chamados/services/declaracao_texto.py:29-43)

3. Ordem correta. Os motivos precedem a compilação e a expressão é consultada na chamada da função. Nenhum import novo ou uso prematuro encontrado. (app/chamados/services/declaracao_texto.py:13-17,29-35,163-171)

4. Nenhum caractere mudou no formato gravado. O teste também compara a nota inteira. (x_1_diff.patch, app/chamados/services/declaracao_texto.py:165-166,462-464, app/chamados/tests/test_declaracao_texto.py:137)

5. Nenhum segundo extrator encontrado. A Central e a aplicação administrativa passam por `propostas_do_chamado`. (app/chamados/services/fio.py:671-672, app/chamados/services/declaracao_texto.py:650,690,703)

6. Os testes cobrem motivos, limites da hora, correspondência inteira, leitor anterior e proposta do formulário. **Saldo 1:** a asserção direta de `extrair_hora` no teste integrado é redundante com a matriz e a proposta. (app/chamados/tests/test_declaracao_texto.py:32-63,139)

Produção informada: 282 notas, 132 pessoas, todos os motivos reconhecidos. Ocorrência dos dois achados em produção, execução dos oito mutantes e identidade Git da cópia: [nao verificado]. (x_2_a_medida.md:8-14, x_4_motivos_em_producao.md:5-8)

## 28/12 10:24 · sessao 15baa97bc1fd · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 83 de 90, teste 165 de 165 | proximo: Code certificar os REDs e avaliar os vizinhos fora do escopo | onde: app/colaboradores/tests/test_editar_cpf.py:34

### Decisões

- **D-1** — A troca de senha trava a conta e confere o hash. As três portas tratam a recusa. `app/core/credenciais.py:303`, `app/core/views.py:301`, `app/api/views.py:2918`, `app/api/views_core.py:1240`.
- **D-2** — Emissão e consumo do link passam pela trava da conta. `app/api/views.py:3023`, `app/core/views.py:1259`.
- **D-3** — Promoção e reset compartilham o bloco com identificação da conta. A resposta atrasada tem guarda. `app/templates/core/config/usuarios_ad.html:111,127,201`.
- **D-4** — Data e motivo do desligamento são relidos sob trava. Nenhum dos três chamadores os altera. `app/colaboradores/services/colaborador.py:168`, `app/colaboradores/views.py:438,1606,1666`.
- **D-5** — O CPF mostrado acompanha o formulário. A gravação distingue edição ordinária, alteração intencional e conflito. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/services/colaborador.py:170`, `app/colaboradores/views.py:1610`.

### RED-CERTO

Nos trechos abaixo, `\n` representa quebra de linha.

| RED | Teste em `app/core/tests/test_chave_contas.py` | Antes → defeito a plantar |
|---|---|---|
| R1 | 228 | `if atual.password != user.password:\n        raise SenhaAlterada('Senha atual incorreta.')` → apagar ambas as linhas. |
| R2a | 261 | `if usuario.password != request.user.password:\n            return Response({'erro_msg': 'Credencial alterada. Entre novamente.'}, status=401)` → apagar ambas as linhas. |
| R2b | 277 | Mover `usuario = credenciais._travar_usuario(t.usuario_id)` de antes do cálculo de `agora` para imediatamente antes de `login(request, usuario)`. |
| R3a | 303 | `+ '<p><b>' + hxEsc(d.username) + '</b></p>'` → `+ ''`. |
| R3b | 303 | `.then(function(h){ if(atual === url) ficha.innerHTML = h; })` → `.then(function(h){ ficha.innerHTML = h; })`. |
| R4 | 680 | Retirar `'data_demissao', 'motivo_desligamento'` do conjunto `reservados`. |
| R5a | 702 | `_cpf_mostrado = request.POST.get('cpf_mostrado') or None` → `_cpf_mostrado = colaborador.cpf`. |
| R5b | 702 | `_cpf_mostrado = request.POST.get('cpf_mostrado') or None` → `_cpf_mostrado = request.POST.get('cpf_mostrado') or colaborador.cpf`. |

Queda efetiva dos REDs e dos mutantes [nao verificado].

### Vizinhos

Receberam o campo `cpf_mostrado` em `app/core/tests/test_chave_contas.py`:

- `test_red15_cpf_de_conta_protegida`, linha 369.
- `test_cpf_relido_nas_tres_portas`, linha 664.
- `test_red65_cpf_comum`, linha 839.

**Achados fora dos arquivos autorizados**, sem ajuste:

- `test_cpf_novo_atualiza_e_sincroniza_username` precisa enviar o campo novo para realizar a troca intencional. `app/colaboradores/tests/test_editar_cpf.py:34`.
- `test_editar_deixa_apagar_e_o_campo_vira_pendencia` envia um CPF diferente do cadastrado por meio do payload padrão. A nova regra deve recusar esse formulário. `app/colaboradores/tests/test_obrigatorios_cadastro.py:94,109,111`.

Resultado desses vizinhos em execução [nao verificado].

### LEI-AKITA

Origem e testemunha nas releituras sob trava. Juízes de acesso novos: zero. Padrão Single Writer Principle. `app/core/credenciais.py:303`, `app/colaboradores/services/colaborador.py:167`.

**Conferência:** os cinco casos couberam nos tetos. AST Python e `git diff --check` passaram. Suíte, navegador, mutantes e guardas de regressão [nao verificado]. Certificação reservada ao Code e ao opus verificador. [nao verificado]

## 28/12 10:23 · sessao 91dd9245f6fe · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir o comboio | onde: .claude/skills/raias-e-pouso/SKILL.md:41
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde [nao verificado]

1. Verde. A cobrança já armada conserva sua vez pelo aval, item (3). Nenhum trabalho precisa ser interrompido. x_1_aval.txt:7. [nao verificado]
2. Verde. Uma suíte e uma bateria por árvore certificada, com pousos sequenciais. x_1_aval.txt:5; .claude/skills/raias-e-pouso/SKILL.md:41-47.
3. Verde. Teto de 30 minutos, separação por vermelho e exclusão por conflito seguem a regra. .claude/skills/raias-e-pouso/SKILL.md:43-45.
4. Verde. A linha da sombra junto da migration está expressamente autorizada pelo item (2) do aval, como exceção à L-105. x_1_aval.txt:6; app/docs/LEIS.md:133.
5. Verde. Cada obra conserva seu rito. Na HORA, sendo mão dupla, a leitura final cabe ao Codex verificador, conforme CODEX-ASSUME-0312-1205. .claude/skills/cura-e-selos/SKILL.md:55-57; CLAUDE.md:357-358.
6. Verde. O registro por pouso contém os três dados exigidos pelo aval. x_1_aval.txt:10. [nao verificado]

DIVERGENCIA — nenhuma. O plano respeita a emenda e preserva os demais requisitos. x_1_aval.txt:1-11.

OBSERVACAO

- O pouso conserva o `cmp` arquivo a arquivo e o rito completo de merge e deploy. .claude/skills/raias-e-pouso/SKILL.md:41-49.
- A cobrança da F5 também exige opus final e APROVA-DIFF. app/docs/CORTES.md:2943.
- A expressão «leitura final de cada obra» está em O QUE NAO MUDA. O Pronto trata do registro dos pousos. x_1_aval.txt:8-10.
- A linha nova no RELATO soma-se às medidas por obra já exigidas. .claude/skills/cura-e-selos/SKILL.md:58.

NAO VERIFICADO

- Registro dos dois avais de 28/12 na documentação da cópia.
- Classificação efetiva do diff da HORA e seu contrato específico.
- Hashes, lançador, horários, resultados das provas, conflito resolvido e linha nova da sombra na árvore candidata.

_7950 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
