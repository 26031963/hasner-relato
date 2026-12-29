# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 03:05** · publicado em **29/12/2026 03:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 03:05 · sessao 002b6869f8a1 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: classe mesma | sobe reduzida | pergunta de lei 0 | onde: CLAUDE.md:230

### 1. Mesma classe?

- **B1 — Sim.** x_2: «Cartão livre ainda tem duas contas». x_3: «Cartão livre perde a multiplicidade». Ambos divergem da fonte financeira no cartão livre. `app/relatorios/cartao_pela_celula.py:439-447`.
- **B2 — Sim.** x_2: «O rateio financeiro e a palavra do dia divergem». x_3: «A palavra do dia ainda pode omitir desconto». `app/ponto/services/dia_decidido.py:485-558`.
- **B3 — Sim.** x_2: «Vigência por empresa incompleta». x_3: «A exceção por empresa depende de preenchimento externo». `app/folha/export.py:126-136`.

### 2. Confronto com o código no ar

- **B1:** antes da obra, o motor contava três dias e o TXT quatro parcelas. A volta introduziu o `set`, reproduzindo a divergência anterior. Há regressão da volta quando havia abono e a primeira versão preservava a multiplicidade. Enquadra-se na divergência entre tela e folha. A sonda registra 0 pessoas e 0 minutos no caso de duas faltas em 12 e 01. Outros descontos sobrepostos e furos sem falta aprovada [nao verificado]. `app/ponto/motor_calculo_v2.py:3038`, `app/folha/export.py:265`, `app/relatorios/cartao_pela_celula.py:445`, x_4, x_6:47.
- **B2:** no ar, a palavra lê exclusivamente a ausência vencedora. Na reprodução, informa 8h quando a folha desconta 16h. Com declaração parcial vencedora, também omite a falta. Ambas são divergências preexistentes, sem regressão nesses casos específicos. Pessoas e minutos em 12 e 01: zero conforme x_6. `app/ponto/services/dia_decidido.py:485-558`, `app/folha/export.py:200`.
- **B2, efeito adicional comprovado:** a volta corrigiu o rateio da palavra sem condicionar a vigência. Em 12, são 3 pessoas, 8 dias e 3.900 minutos descontáveis. Em 11, são 5 pessoas, 15 dias e 7.340 minutos descontáveis cujas palavras também seriam alteradas. Esta última alteração contraria o item (5) do corte. `app/ponto/services/dia_decidido.py:555-557`, x_6:4-21,25-34.
- **B3:** no ar, a falta continua descontando independentemente do momento da entrega. A obra introduz o risco de alterar a conta da competência previamente entregue. A volta oferece a exceção necessária, inicialmente vazia. Em 12 e 01, sete empresas consultadas em cada competência, zero entregues. `app/folha/export.py:126-158,720`, x_5, x_6:23-46.

### 3. DECIDIDO PELA LEI — redução de escopo | contestável

«Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar» e «Lista ao DP [...] aviso simples [...] cabendo, e isso». Abaixo de dez pessoas, sem dinheiro errado exportado naquela classe, aplica-se a saída simples, respeitando os bloqueios. `CLAUDE.md:232-253,268-281`, `app/docs/CORTES.md:918,1088`.

- **B1 — retirar a alteração dos totais do cartão livre.** Preservar a fonte financeira na competência e na lavratura parcial. Retirar a generalização por `alcancados`, `so_motor`, a deduplicação e o acréscimo da palavra histórica. Redução líquida estimada de **13 linhas de produto e 6 de teste**. A multiplicidade no cartão livre fica na lista. `app/relatorios/cartao_pela_celula.py:439-453`, `app/ponto/services/espelho.py:1397-1400`, `app/folha/tests/test_falta_coberta_por_abono.py:171-185`.
- **B2 — retirar a correção global da palavra rateada.** São **3 linhas de produto e 2 de teste**. Preserva-se o rateio financeiro. A palavra dos registros de vários dias permanece como dívida anterior, inclusive os oito dias medidos em 12 sem abono vencedor. `app/ponto/services/dia_decidido.py:555-557`, `app/folha/tests/test_falta_coberta_por_abono.py:117-118`, x_6:25-34.
- **B3 — manter a exceção por empresa.** Zero linhas retiradas. O preenchimento no ato do pouso é cumprimento do item (5) do corte. A guarda e o horizonte já existem no produto. `app/folha/export.py:126-136`, x_1:9.
- **Saldo da redução:** 16 linhas de produto e 8 de teste retiradas. A prova da versão reduzida [nao verificado]. [nao verificado]
- **Dinheiro:** permanece a correção financeira dos dois dias da 12, **440 + 660 = 1.100 minutos**, condicionada às provas do corte. Encerrar a obra deixa esses descontos para tratamento humano. O valor em reais [nao verificado]. `app/folha/export.py:148-158,200-203,228-234`, x_6:30-31.
- Nenhum novo aval necessário para decidir a redução. A lei escrita responde. `CLAUDE.md:198-205,232-236`.

### 4. Portão no pouso e destino da lista [nao verificado]

- Repetir a sonda existente pelas funções reais de cobertura, rateio, palavra e entrega. Conferir multiplicidade, abono parcial, falta de vários dias, os dois dias integrais e todas as empresas. `app/ponto/turnos.py:2817-2834,2872`, `app/folha/export.py:95,200,720`.
- Empresa que entregou antes do pouso entra em `HORIZONTE_FALTA_COBERTA_POR_EMPRESA` com `2027-01`. O código oferece a exceção. O preenchimento é obrigação da sessão pelo corte, cuja execução está [nao verificado]. `app/folha/export.py:127-136`, x_1:9.
- **Parar:** pessoa nova na lista da 12, alteração adicional na 12 conforme o corte, divergência introduzida pela obra, retirada de falta sem abono integral ou alteração histórica/entregue. `x_1_corte.txt:11-16`, `CLAUDE.md:166-170`.
- A sobra estrutural de B1/B2 entra na lista do ESMERIL, com aviso ao DP pelos casos medidos. B3 pertence à sessão de pouso. `CLAUDE.md:172-174,250-253`. [nao verificado]

### 5. Filas dos laudos

- **Fila 5, de ambos — segura o pouso.** Medida na sombra, conferência da sonda, relavratura seletiva, fotografia e reversão são entregas expressas do corte. Realização [nao verificado]. `x_1_corte.txt:11-16`, `CLAUDE.md:167-168`. [nao verificado]
- **Fila 1 — segura se faltar prova obrigatória.** F1 reproduz falta de 440 minutos seguida de folga, em data diferente da origem. A reprodução literal permanece [nao verificado]. Os demais reforços de prova ficam na lista, respeitado o PRONTO. `app/folha/tests/test_falta_coberta_por_abono.py:22,53-95`, `x_1_corte.txt:16`.
- **Filas 2, 3 e 4 — lista.** Alertas antigos, desempenho e concordância da gaveta ainda carecem de medida. Violação concreta do corte nesses itens [nao verificado]. `app/inteligencia/management/commands/gerar_alertas.py:22`, `app/relatorios/cartao_pela_celula.py:447`, `app/chamados/services/resolver.py:356`.

A redução segue para leitura final. Se os bloqueios obrigatórios permanecerem, encerra-se pelo teto consumido. `CLAUDE.md:166-170,277-283`.

## 29/12 02:58 · sessao 1aa5c03ae597 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | commit fbbc2f3fdefd17657cfcdf9adc2308a5a3356103 | proximo: decisão do corte sobre os bloqueios da volta | onde: app/relatorios/cartao_pela_celula.py:444

### Bloqueios

**B1 — Cartão livre perde a multiplicidade. Mesma classe do B1 anterior.**

- Reprodução pela porta de produção: lançar falta de 09 a 11/12 e materializar outra falta em 11/12 pela resposta `FALTA_DIA`. Essa porta admite sobreposição quando as datas iniciais diferem. app/ponto/views.py:2583, app/chamados/services/materializacao.py:1176, app/ponto/services/ausencia.py:607
- O TXT conta quatro parcelas descontáveis. O cartão livre conta três, pois converte as datas em `set`, inclusive para quem nunca teve abono. app/folha/export.py:228, app/folha/export.py:265, app/relatorios/cartao_pela_celula.py:444
- RED: estender F6 para exigir quatro parcelas no cartão, em igualdade com o TXT. app/folha/tests/test_falta_coberta_por_abono.py:168

**B2 — A palavra do dia ainda pode omitir desconto. Mesma classe do B2 anterior.**

- Na reprodução acima, abonar integralmente 10/12. A folha desconta 480 minutos em 09/12 e 960 em 11/12, numa jornada diária de 480 minutos. A palavra de 11/12 informa somente 8h, relativas ao registro vencedor. app/folha/export.py:200, app/ponto/services/dia_decidido.py:485
- Também é possível lançar falta e depois declaração abonadora de 60 minutos. A falta continua descontando, mas a palavra apresenta somente a declaração. A porta admite esse lançamento. app/ponto/precedencia.py:136, app/ponto/turnos.py:2678, app/ponto/services/dia_decidido.py:543
- RED: estender F3 com a segunda falta e F4 com a conferência da palavra do dia parcialmente abonado. app/folha/tests/test_falta_coberta_por_abono.py:110,123

**B3 — A exceção por empresa depende de preenchimento externo. Mesma classe do B3 anterior.**

- Gerar o TXT de dezembro de uma empresa antes do pouso, deixando outra aberta. Neste commit, ambas recebem o horizonte 12/2026, pois o dicionário de exceções está vazio. app/folha/views.py:362, app/folha/export.py:126
- Quem declara a entrega é `competencia_entregue`, pela existência de TXT vigente e não revogado. O horizonte não consulta esse juiz. app/folha/export.py:720,135
- Empresa que entregar depois do pouso permanece na regra nova, corretamente. A distinção depende de preencher as exceções das empresas entregues anteriormente e conservá-las. Empresas efetivamente entregues antes do pouso [nao verificado]. [nao verificado]
- RED: estender F5 com entrega anterior ao pouso e duas empresas, sem injetar manualmente o horizonte que se pretende provar. app/folha/tests/test_falta_coberta_por_abono.py:139

### Conferência da volta

| Caso | Resultado |
|---|---|
| Dia único e período livre sem falta aprovada | Correção presente. app/relatorios/cartao_pela_celula.py:440 |
| Recorte atravessando competências | Preserva os furos históricos do motor e aplica a regra nova aos dias alcançados. app/relatorios/cartao_pela_celula.py:443 |
| Mês da competência e somente abono | Fonte financeira comum. app/folha/tests/test_falta_coberta_por_abono.py:71 |
| Período terminando hoje | A porta do cartão avulso recusa a emissão. app/relatorios/views.py:1154, app/relatorios/services.py:42 |
| Rateio de uma falta com abono intermediário | Corrigido para o registro isolado. app/folha/tests/test_falta_coberta_por_abono.py:110 |
| DSR, férias, precedência e demais efeitos | Sem regressão financeira identificada pela leitura. app/folha/export.py:158,176, app/folha/tests/test_falta_coberta_por_abono.py:123,193,235 |

### Fila — 5 itens

1. **Construtor:** completar as provas de atestado integral, férias sobre falta e rateio fracionário na palavra. app/ponto/services/dia_decidido.py:162, app/folha/tests/test_falta_coberta_por_abono.py:123
2. **Inteligência:** conferir alertas anteriormente emitidos e abrangência do ranking. app/inteligencia/management/commands/gerar_alertas.py:22, app/inteligencia/views.py:16
3. **Desempenho:** a volta introduziu consultas por dia histórico de `so_motor`, chamando o previsto sem alimentação de escala ou célula. O horizonte por empresa é calculado em memória. Custo de frota [nao verificado]. app/relatorios/cartao_pela_celula.py:447, app/escala/utils.py:2448, app/folha/export.py:135
4. **Resolver/DP:** concordância da gaveta após relavratura [nao verificado]. app/chamados/services/resolver.py:356
5. **Sessão:** conferir novamente a sonda, registrar o caso excluído de atestado e preparar relavratura seletiva com reversão. Execução [nao verificado].

A medida de produção posterior e a ausência de alterações fora da lista da sonda permanecem [nao verificado]. A leitura foi exclusivamente estática. Os três bloqueios pertencem às classes já apontadas antes da volta.

## 29/12 02:55 · sessao 1896fcae2d71 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: entregue | produto 5 linhas | testes 55 linhas | proximo: Code roda | onde: app/core/admin.py:150

**Decisões**

- D-1. `is_active` somente leitura para conta em preparação, inclusive para superusuário, usando `_em_preparacao` e respeitando o esquema público. app/core/admin.py:152.
- D-2. Ambas as travas usam `no_key=True`. Ordem por `pk` preservada. app/core/credenciais.py:82,88.
- D-3. POST pelo admin, confirmação de gravação do nome, conta inativa e login recusado. Inclui conta classificada que permanece editável. app/colaboradores/tests/test_contas_setores_escritor.py:458.
- D-4. Teste concorrente pelas duas portas reais, sincronizado por eventos, com fechamento das conexões. app/colaboradores/tests/test_contas_setores_escritor.py:661.
- D-5. Contrato de trava atualizado, preservando o contrato de ordem. app/core/tests/test_chave_contas.py:620,637.

**RED — defeitos a plantar**

| Arquivo e linha | Mutante | Teste que deve reprovar | [nao verificado]
|---|---|---|
| app/core/admin.py:154 | Trocar `campos += ('is_active',)` por `pass`. | `test_t1_r15_r19_preparacao_marcada_sem_reativacao` |
| app/core/admin.py:153 | Trocar `credenciais._em_preparacao(obj)` por `credenciais.ContaEquipe.objects.filter(usuario=obj).exists()`. | Mesmo teste, na conta classificada. |
| app/core/credenciais.py:82 | Trocar `select_for_update(no_key=True)` por `select_for_update()`. | `test_travar_usuario_exige_transacao` |
| app/core/credenciais.py:88 | Trocar `select_for_update(no_key=True)` por `select_for_update()`. | `test_t1_r23_ligar_e_redefinir_cruzados`, por deadlock. |
| app/core/admin.py:152 | Retirar a condição `getattr(connection, 'schema_name', None) != 'public'`. | `test_admin_salva_conta_e_senha_no_public` |

Sintaxe em memória conferida nos quatro arquivos. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

**Ficou de fora:** nenhum dos dois consertos pedidos. A fila de apresentação permanece fora desta volta (app/core/views_contas_setores.py:43,164).

LEI-AKITA: origem=app/core/admin.py:150 e app/core/credenciais.py:78, testemunha=_em_preparacao em app/core/credenciais.py:313, RED=mutantes acima, quem-mais-le=app/core/admin.py:171,235 e app/core/credenciais.py:92,297, juizes novos=0, padrao=Single Source of Truth.

## 29/12 02:50 · sessao 68781b4ba403 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: entregue | produto 6 linhas | testes 40 linhas (saldo da peça 550 de 550) | proximo: Code roda | onde: app/tenants/bootstrap.py:40

### Decisões

- **D-1:** bootstrap chama o escritor dentro da transação. A autorização de sistema foi ajustada exclusivamente para a criação sem autor, preservando a guarda de login pessoal. `app/tenants/bootstrap.py:40`, `app/core/credenciais.py:277-298`.
- **D-2:** bloqueio e reativação usam `estrito=True` na transação existente. `app/core/credenciais.py:373-383`.
- **D-3:** B1-public fica na lista da obra. `app/core/credenciais.py:286`.
- **D-4:** testes conferem senha original, marca sem autor, trilha, primeiro login e reversão do bloqueio e da reativação quando a auditoria falha. `app/tenants/tests.py:122-144`, `app/core/tests/test_u3c_ficha_acoes.py:39-51`.
- **D-5:** conferências existentes condensadas, mantendo o teto de 550 linhas. `app/core/tests/test_senha_da_conta_de_gestao.py:68`.

### RED — defeitos a plantar

| Arquivo e linha | Mutante | Teste que deve falhar | [nao verificado]
|---|---|---|
| `app/tenants/bootstrap.py:40` | Remover `credenciais.marcar_conta_criada(admin, None)` | `test_semeia_minimo_administrativo`, pela ausência da marca. |
| `app/core/credenciais.py:288` | Remover `, criacao=True` | Mesmo teste, pela recusa indevida da criação do superusuário. |
| `app/core/credenciais.py:380` | Remover `estrito=True,` | `test_toggle_ativo_e_guarda_self`, pela falha de auditoria absorvida. |

Sintaxe conferida em memória nos cinco arquivos. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/credenciais.py:285,374, testemunha=app/core/signals.py:82 e app/colaboradores/mixins.py:271, RED=app/tenants/tests.py:122 e app/core/tests/test_u3c_ficha_acoes.py:39, quem-mais-le=app/core/views_usuarios.py:369, juizes novos=0, padrao=Single Source of Truth.

## 29/12 02:50 · sessao 810d05b2b630 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 80 de 90, teste 300 de 150 | proximo: sessão decidir cabimento e executar RED-CERTO | onde: app/core/tests/test_supervisao_campo.py:257

**O diff provisório excede o teto de testes em 150 linhas.** A ampliação solicitada está pendente de autorização. A construção permanece na cópia, sem certificação. [nao verificado]

### Decisões implementadas

| Decisão | Referência |
|---|---|
| D-1 | Guardas de leitura e escrita preservadas. `app/core/views_painel_campo.py:90`, `app/core/views_supervisao_campo.py:178` |
| D-2 | Universo por ligação Campo ativa e donos de postos. `app/core/views_supervisao_campo.py:48` |
| D-3 | Motivos provenientes do juiz existente. `app/core/views_supervisao_campo.py:65` |
| D-4 | Código da conta carregado em lote. `app/core/views_supervisao_campo.py:58` |
| D-5 | Gaveta com código, motivo e Dar condicionado à elegibilidade. `app/templates/core/partials/_supervisor_gaveta.html:1` |
| D-6 | Destinos filtrados pelo motivo. `app/core/views_supervisao_campo.py:92`, `app/core/views_painel_campo.py:167` |
| D-7 | + Supervisor direcionado a Contas e setores, com filtro Campo. `app/templates/core/partials/_supervisores_quadros.html:28` |
| D-8 | Busca geral aposentada, busca dos postos preservada. `app/templates/core/partials/_supervisores_quadros.html:46` |
| D-9 | Soltar usa todos os postos da fotografia. `app/templates/core/partials/_supervisores_script.html:334` |
| D-10 | Soltar na gaveta, com destinos elegíveis. `app/templates/core/partials/_supervisor_gaveta.html:34` |
| D-11 | Confirmação pelo diálogo da casa. `app/templates/core/partials/_supervisores_script.html:337` |
| D-12 | Porta existente despacha `_soltar` para os escritores de postos. `app/core/views_supervisao_campo.py:154` |
| D-13 | Avisos de sucesso, vazio e fotografia vencida. `app/core/views_supervisao_campo.py:164` |
| D-14 | Desfazer condicionado ao juiz de restauração. `app/core/views_supervisao_campo.py:169` |
| D-15 | Consumo de `feito.ato`, fotografia pelo destino e marca de Campo ativa. `app/templates/core/partials/_supervisores_script.html:177`, `:321` |
| D-16 | Recusas dos escritores vigentes preservadas. `app/core/views_supervisao_campo.py:155`, `app/colaboradores/services/estrutura.py:179` |
| D-17 | Ordem de travas e conferência posterior dos donos preservadas. `app/core/views_supervisao_campo.py:160`, `app/colaboradores/services/estrutura.py:212` |
| D-18 | Autoria histórica por pessoa e período conservada. `app/core/atos_de_gestao.py:615` |
| D-19 | Código de cada ato no detalhe, HTML e PDF. `app/core/atos_de_gestao.py:721`, `app/core/views_painel_campo.py:202` |
| D-20 | Rotas, leitores, manipuladores e parcial aposentados. `app/core/urls.py:56`, `app/core/views_supervisao_campo.py:47` |
| D-21 | Consumo das autoridades entregues pelos lotes anteriores. `app/core/views_supervisao_campo.py:58`, `:65`, `:169` |
| D-22 | Preparação Campo pelos escritores autorizados. `app/core/tests/test_supervisao_campo.py:58` |

### RED-CERTO

Todos os resultados de execução e morte dos mutantes estão **[nao verificado]**.

| RED | Mutante literal | Teste preparado | [nao verificado]
|---|---|---|
| R5-01 | `especie='campo'` → `especie='interna'` | `test_supervisao_campo.py:257` |
| R5-02 | Inserir `PostoSupervisor.objects.filter(ativo=True).update(ativo=False)` em `supervisores` | `test_supervisao_campo.py:288` |
| R5-03 | Retirar `if not carga['motivo']` da lista JSON | `test_supervisao_campo.py:218` |
| R5-04 | Restaurar `_desligar_a_vista(conta, supervisor, ator, agora)` após mover os postos | `test_supervisao_campo.py:607` |
| R5-05 | Devolver `ato` incondicionalmente ou suprimir a conferência de motivos no Desfazer | `test_supervisao_campo.py:621` |
| R5-06 | Retirar `raise estrutura.SupervisaoRecusada(_GANHOU_POSTO)` | `test_supervisao_campo.py:687` |
| R5-07 | Reintroduzir a rota `supervisao_campo_ligar` | `test_supervisao_campo.py:301` |
| R5-08 | Restaurar `ato = solto ? null : feito.ato`, ou usar `campos.supervisor` na fotografia de Soltar | `test_smoke_supervisao_campo.py:711`, `:1644` |
| R5-09 | Atribuir a todos os atos o código da primeira conta | `test_painel_campo.py:278` |
| R5-10 | Trocar `editar_gestao_de_campo` por `gestao_campo`, ou retirar `@csrf_protect` | `test_supervisao_campo.py:724`, `:741` |

### Cabimento medido

Linhas adicionadas por `git diff --numstat`.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `core/views_supervisao_campo.py` | 21 | |
| `core/views_painel_campo.py` | 5 | |
| `core/atos_de_gestao.py` | 7 | |
| Templates alterados | 47 | |
| `test_supervisao_campo.py` | | 169 |
| `test_smoke_supervisao_campo.py` | | 97 |
| `test_painel_campo.py` | | 30 |
| `test_painel_campo_externo.py` | | 1 |
| `test_smoke_painel_campo.py` | | 3 |
| **Total** | **80** | **300** |

O teto conjunto dos lotes está [nao verificado].

### Conferências

- Análise sintática AST dos nove arquivos Python alterados e sintaxe JavaScript do parcial e de 33 roteiros de navegador concluídas. `git diff --check` sem apontamentos. `app/templates/core/partials/_supervisores_script.html:1`
- Censo por `rg` sem chamadores remanescentes dos nomes aposentados no código de `app/` e `bin/`. A lista JSON e a porta de Soltar permanecem. `app/core/urls.py:57-65`
- O caso de chave existente já contempla Soltar conservando Campo. `app/core/tests/test_chave_contas.py:527-538`
- RED, mutantes, suíte, bateria, navegador real, concorrência e APROVA-DIFF [nao verificado]. [nao verificado]
- A sonda de pouso continua devida pela sessão. O anexo registra 216 postos ativos, cinco com dono e um dono distinto. `x_6_producao.txt:7-9` [nao verificado]

### AVISO AO RONALD

1. Abrir **Contas e setores**, no setor Campo, e criar CAMPO01.
2. Atribuir a pessoa e escolher a praça.
3. Abrir **Gestão de campo** e dar os postos à pessoa.
4. Entrar pelo login pessoal no aplicativo e conferir o ícone Gestão.

Se o login pessoal for superusuário, esse teste não prova a ligação Campo. `x_1_corte.txt:5-8` [nao verificado]

A sessão registra a ENTRADA-DE-OBRA no RELATO e o futuro login próprio CAMPO no BACKLOG, conforme `x_1_corte.txt:3,7`.

**LEI-AKITA:** origem=app/colaboradores/services/estrutura.py:150-244,336-403, testemunha=app/core/views_supervisao_campo.py:48-99 e app/core/atos_de_gestao.py:678-721, RED=R5-01 a R5-10, quem-mais-le=quadros, gavetas, Histórico, PDF e Atividades, juizes novos=0, padrao=Single Source of Truth.

**Perguntas de lei: 0.** Cabimento dos testes pendente de decisão da sessão. [nao verificado]

## 29/12 02:47 · sessao 0b98b5559015 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 11e67b18a08febf8b4e43acfec607e7572389420 | proximo: suíte inteira, bateria e leitura final | onde: app/docs/CORTES.md:2974

**A1 — Testes pedidos** [nao verificado]

- W3 cobre as seis situações restantes, verificando a conservação e a mudança do filtro. Preservar exclusivamente Sem escala derrubaria o teste. `app/folha/tests/test_gestao_volta1.py:137-202`
- O desaparecimento da pessoa também está selado, inclusive lista restante, detalhe fechado e endereço canônico. `app/folha/tests/test_gestao_volta1.py:204-221`
- W5 acrescenta 0% vermelho e ausência de cálculo, conferindo célula, detalhe e tela anterior. Alterar essas apresentações derrubaria as respectivas asserções. `app/folha/tests/test_gestao_volta1.py:231-258`
- Execução dos defeitos plantados especificamente nesses testes [nao verificado]. [nao verificado]

**B1 — Troca e reversibilidade**

- Retrato e tela anterior conservam suas rotas e templates. `app/folha/urls.py:36`, `app/ponto/urls.py:29`, `app/folha/views_retrato.py:371`, `app/ponto/views.py:1207`
- Histórico dos commits, isolamento da troca em um commit e reversão independente [nao verificado]. A cópia não contém metadados Git. [nao verificado]

**B2 — Permissões**

- A leitura exige `ver_folha`, inclusive fragmentos e histórico, conforme o item (7). `app/docs/CORTES.md:2974`, `app/folha/views_gestao.py:31-34,297-298,371-407`
- Aprovar e reabrir continuam exigindo `editar_folha` e POST no servidor. Exportar pela Folha exige leitura e edição. `app/ponto/views.py:1487,1512`, `app/folha/views.py:127-133,169-175,410-424`
- O teste com leitor exclusivo verifica ausência dos atos, recusa das portas e preservação do estado gravado. `app/folha/tests/test_gestao_folha.py:247-279`

**B3 — Navegação**

- O menu administrativo abre Folha com o rótulo acessível correto. A casca do colaborador permanece sem esse item. `app/templates/base.html:126-156`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:179-185`
- Mais conserva os atalhos e suas guardas. Tela anterior conserva empresa, competência e retorno. `app/folha/views_gestao.py:256-294`, `app/folha/tests/test_gestao_atalhos.py:61-87`
- Há teste de clique no menu com leitor exclusivo e teste dos atalhos a 500 pixels nas duas cascas. `app/folha/tests/test_smoke_gestao_folha.py:613-639,941-970`

**B4 — Testes vizinhos** [nao verificado]

- O selo do menu conserva unicidade, rótulo, destinos proibidos e controle do próprio leitor. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:113-159`
- As mudanças de expectativa de acesso correspondem ao aval. As recusas de edição e de pertencimento continuam exigidas. `app/folha/tests/test_gestao_folha.py:97-118,247-279,665-690`
- Os testes do TXT conservam as guardas das portas antigas e a igualdade dos bytes entre as duas origens. `app/folha/tests/test_gestao_txt.py:206-254,338-380`

**C1 — Identidade da pessoa**

- Os seletores usam a mesma identidade publicada nas linhas. O recolhimento remove somente seu detalhe e aceita detalhe ausente. A abertura recolhe as demais pessoas. `app/templates/folha/gestao.html:67-90`, `app/templates/folha/_gestao_colunas.html:10,52`
- R15 desloca deliberadamente o detalhe e verifica abrir B, recolher A e depois recolher B. Os seletores por posição também são proibidos pelo selo estrutural. `app/folha/tests/test_smoke_gestao_folha.py:586-589`, `app/core/tests/test_selo_js_por_posicao.py:14-23`

**Fila — 4**

1. **Sessão:** comprovar isolamento e reversão do commit do menu no histórico Git. [nao verificado] [nao verificado]
2. **Construtor:** conferir destaque ativo do menu e oferta para staff sem `ver_folha`. Essa conta já recebia recusa pelo endereço anterior. `app/templates/base.html:126-156`, `app/folha/views_retrato.py:303-304`, `app/folha/views_gestao.py:33-34`
3. **Documentação:** o manual ainda instrui procurar o ícone Fechamento. O índice da folha também conserva um link explícito para a tela anterior, cuja nomenclatura deve ser conferida. `app/templates/core/manual.html:162`, `app/templates/folha/index.html:20-24`
4. **Construtor, testes:** ampliar R15 nas colunas para detalhe ausente, paginação e volta do navegador. O trecho acrescentado cobre a troca e o recolhimento em recorte filtrado e ordenado. `app/folha/tests/test_smoke_gestao_folha.py:586-589`

**Limites:** comparação dos números em produção, execução da pista, suíte e navegador [nao verificado]. A leitura foi somente de arquivos e anexos. Não há comprovação independente da igualdade exigida para a troca em produção. [nao verificado]

## 29/12 02:43 · sessao e4eda4404fec · ESCOPO-POR-BASE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 29/12 02:35 · sessao 379e1353cc84 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | commit 27fc88b17bbddfa573f45f4c43ce6d65b124eb12 | proximo: volta do construtor | onde: app/core/signals.py:83

**Bloqueios**

- **B1 — Gestão entra sem cumprir troca obrigatória.** No schema público, a criação dispensa a marca e o sinal de login dispensa o carimbo. Um superusuário em primeiro acesso entra pelo `/admin/login/` e alcança `/painel/`. O provisionamento pelo `/painel/novo/` também cria o superusuário do tenant sem marca. app/core/credenciais.py:285-287; app/core/signals.py:82-88; app/tenants/views.py:21-65; app/tenants/bootstrap.py:34-40.
  - Teste que falharia: estender `test_S6_admin_criacao` e `test_S3_toda_porta_de_sessao` ao public e ao tenant provisionado, exigindo troca antes de qualquer página. app/core/tests/test_senha_da_conta_de_gestao.py:88,178.
- **B2 — Bloqueio sem trilha pela tela antiga.** Conta comum ativa → POST `acao=toggle_ativo` em `/configuracoes/usuarios-ad/ficha/<uid>/acao/` → falha na inserção da auditoria → conta bloqueada e resposta de sucesso. A auditoria best-effort absorve a falha em transação própria. app/core/urls.py:101; app/core/views_usuarios.py:366-371; app/core/credenciais.py:374-383; app/core/auditoria.py:18-25; app/core/observ.py:110-152.
  - Teste que falharia: acrescentar falha de auditoria ao `test_toggle_ativo_e_guarda_self`, exigindo que a conta permaneça ativa. app/core/tests/test_u3c_ficha_acoes.py:38; app/colaboradores/tests/test_desligamento_bloqueia_conta.py:57.

**Itens do corte**

1. **Marca:** parcial. Tabela própria, autor, instante, escritor registrado e retirada na troca pelo dono cumpridos. Criação fora das portas previstas em B1. app/core/models.py:386-390; app/core/portas.py:469; app/core/credenciais.py:271-301,408-417.
2. **Cobrança:** parcial. A sessão marcada do tenant recebe redirecionamento ou recusa, inclusive nas gavetas e no admin. Login, renovação JWT e emissão WebView consultam a marca. app/core/middleware.py:7-26; app/api/views.py:128,235,3044; app/api/views_core.py:178,215.
3. **Redefinir e Exigir:** cumpridos nas portas previstas da tela antiga e do serviço. Preservam último acesso, recusam login pessoal e Redefinir revoga sessões e tokens WebView pendentes. app/core/credenciais.py:277-335; app/templates/core/config/usuarios_ad.html:228.
4. **Senha nova:** cumprido nas três portas do tenant e na criação antiga. Gestão exige oito caracteres e diferença da atual na troca. A tela distingue gestão de colaborador. app/core/credenciais.py:57-68; app/core/views.py:298-339; app/api/views.py:2915-2939; app/api/views_core.py:1221-1245; app/core/views_usuarios.py:308-310.
5. **Desligamento:** cumprido no percurso normal, inclusive agendado, com trilha estrita, autoria, instante e mensagem no histórico. Conta protegida ou integral é poupada. Reativação conserva o bloqueio da gestão. app/core/credenciais.py:352-371; app/core/observ.py:126-152; app/core/models.py:371; app/colaboradores/services/desligamento.py:243-285,332-349.
6. **Itens 6–11:** reservados à T1/T2 e ao backlog, conforme x_1 [nao verificado].

**Conferências adicionais**

- **Portas:** `/media/`, downloads, endereços antigos e `/admin/` passam pela guarda Django do tenant. `urls_core` tem somente saúde e API. app/config/urls.py:24-41; app/config/urls_core.py:4-7; app/core/middleware.py:13-26.
- **SSE:** recusa o carimbo marcado na abertura e volta a consultar a existência da sessão durante o fluxo. app/sse_server.py:35-60,84-110.
- **Colaborador:** preservados flag pessoal, mínimo de seis caracteres, mensagens próprias e emissão/renovação de tokens no percurso normal. app/colaboradores/mixins.py:277-280; app/core/credenciais.py:57-59; app/core/views.py:301-328; app/api/views.py:235-252,2915-2952.
- **Tabela do token:** `CredencialUsuario` continua separada da marca e seu mecanismo de versão permanece no código. app/api/credencial.py:71-137; app/core/models.py:301,386. Alteração frente à base Git [nao verificado].
- **Sigilo:** os escritores examinados enviam à trilha somente mecanismo e metadados. A provisória aparece na resposta autorizada e na mensagem da interface administrativa. app/core/credenciais.py:298,306,332-335,415-417; app/core/views_usuarios.py:341,365; app/core/admin.py:198. Vazamento em logs de produção [nao verificado].
- **Falha no desligamento:** a falha da nova trilha desfaz o desligamento inteiro. É consequência da atomicidade exigida pelo item 5 e está expressamente prevista no teste. app/colaboradores/services/desligamento.py:158,245; app/colaboradores/tests/test_desligamento_bloqueia_conta.py:57-70.
- **Migration:** aditiva, reversível estruturalmente e com dependência de colaboradores. A tabela nova permite convivência estrutural com o modelo anterior. app/core/migrations/0019_troca_obrigatoria_da_conta.py:41-59. Tempo de trava em produção [nao verificado].

**Fila — sem segurar o pouso** [nao verificado]

- **F1 — Migration, construtor.** Registro anterior ao corte com último acesso vazio fica marcado. A contagem dos anteriores ao corte não é produzida pela migration. app/core/migrations/0019_troca_obrigatoria_da_conta.py:21-38; app/core/tests/test_senha_da_conta_de_gestao.py:319-320.
- **F2 — Deploy, responsável pelo pouso.** Entre semeadura e recarga, uma criação, redefinição ou troca pelo código anterior pode deixar a marca divergente. app/core/migrations/0019_troca_obrigatoria_da_conta.py:9-38; bin/deploy.sh:295-305.
- **F3 — Concorrência, construtor.** Trocar e Exigir serializam pela trava do usuário. Bloquear e entrar não têm a mesma proteção: login autentica antes de gravar a sessão, podendo gravá-la depois da revogação. O SSE aceita sessão existente sem conferir usuário ativo. app/core/credenciais.py:277,303,317,406; app/core/views.py:61-62; app/sse_server.py:35-60.
- **F4 — Ligação, construtor.** `ligar_conta` confere a situação antes de travar a conta; `desligar_conta` começa pela ligação. Há janela concorrente com o desligamento. app/colaboradores/services/estrutura.py:414-423,450-464; app/colaboradores/services/desligamento.py:187-197.
- **F5 — Sessões e portas, construtor.** O SSE pode transmitir até a próxima verificação. `/plano/*` é servido diretamente pelo Caddy. `/health/` recebe redirecionamento para namespace ausente em `urls_core`. app/sse_server.py:105-113; Caddyfile:8,34-36; app/config/urls_core.py:4-7; app/core/middleware.py:26.
- **F6 — Colaborador, construtor.** A falha ao limpar a flag pessoal depois de alterar a senha agora propaga exceção nas três portas. O comportamento excepcional anterior consta no diff fornecido. app/core/views.py:315-322; app/api/views.py:2939-2949; app/api/views_core.py:1245-1255.
- **F7 — Publicação e AVISO, responsável pelo pouso.** Confirmar recarga do SSE, pois o deploy enumera outros três processos. bin/deploy.sh:335-338. Contagens reais solicitadas [nao verificado].

**Limite da leitura:** somente código da cópia e anexos fornecidos. Identidade Git independente do commit, dados de produção e execução dos testes [nao verificado]. [nao verificado]

## 29/12 02:35 · sessao 52fd890b7d8c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit b462e51fbe9a473178f90cf83e38f57843e9ae0f | proximo: construtor corrigir | onde: app/core/admin.py:210

**Bloqueios**

1. **Conta em preparação pode entrar antes da virada.** Criar pela T1, guardar a provisória, abrir `/admin/auth/user/<id>/change/`, marcar a conta ativa e salvar. O admin grava diretamente, contornando a recusa de preparação. O login aceita a conta de gestão assim ativada. `app/colaboradores/services/contas_setores.py:303`, `app/core/admin.py:150`, `app/core/admin.py:210`, `app/core/credenciais.py:457`, `app/api/login_helpers.py:145`, `app/core/views.py:62`.
   - Teste que falharia: estender `test_t1_r15_r19_preparacao_marcada_sem_reativacao` com o POST pelo admin e a tentativa de login. `app/colaboradores/tests/test_contas_setores_escritor.py:458`.

2. **Inversão de travas entre duas portas de produção.** Com dois superusuários A e B, A.pk < B.pk, A liga B pela Supervisão de campo e segura a linha de B. B redefine A pela T1, trava A e espera B. A grava a trilha, cuja chave estrangeira referencia A. Fecha-se o ciclo de espera entre as transações. `app/core/urls.py:64`, `app/core/views_supervisao_campo.py:213`, `app/colaboradores/services/estrutura.py:406`, `app/colaboradores/services/estrutura.py:549`, `app/core/credenciais.py:85`, `app/core/models.py:359`.
   - Teste que falharia: concorrência entre essas duas portas, exigindo conclusão ou recusa controlada, conforme `test_t1_r23_bloquear_e_rebaixar_cruzados`. `app/colaboradores/tests/test_contas_setores_escritor.py:649`. Execução do cenário [nao verificado].

**Fila**

- Dono: construtor T1. A view conserva catálogo de direitos, cálculo de níveis, classificação das pílulas, contagem de setores e frases de comparação. São regras de apresentação próprias da tela. `app/core/views_contas_setores.py:43`, `app/core/views_contas_setores.py:164`, `app/core/views_contas_setores.py:183`, `app/core/views_contas_setores.py:249`, `app/core/views_contas_setores.py:301`.

**Demais conferências**

- As cinco rotas têm guarda de superusuário ativo. Os métodos admitidos recusam conta comum com 404. CSRF inválido pode retornar 403 e método indevido, 405. `app/core/urls.py:46`, `app/core/views_contas_setores.py:105`, `app/core/views_contas_setores.py:459`, `app/core/tests/test_contas_setores_tela.py:97`.
- Os atos da T1 passam pelos escritores, com revisão e trilha estrita na mesma transação. Duplo envio da mesma revisão é recusado e o motivo volta à gaveta. `app/colaboradores/services/contas_setores.py:171`, `app/colaboradores/services/contas_setores.py:178`, `app/core/views_contas_setores.py:507`.
- `tem_acao` continua lendo permissões nativas. Classificação, ligação, praça e cobertura conservam essa fonte. Existe teste dos 33 direitos e 14 equivalências por ato. `app/colaboradores/mixins.py:334`, `app/colaboradores/tests/test_contas_setores_escritor.py:617`. Igualdade nas contas reais [nao verificado].
- Redefinir marca a troca, invalida sessões e tokens web e entrega a provisória na resposta. A própria conta é protegida. A trilha recebe somente a fotografia da credencial. `app/core/credenciais.py:287`, `app/core/credenciais.py:376`, `app/core/credenciais.py:383`, `app/templates/core/config/_contas_setores_conta.html:14`.
- A tela desabilita o histórico HTMX e remove o segredo ao sair. A resposta é servida sem cache. Logs externos e comportamento efetivo do navegador [nao verificado]. `app/templates/core/config/contas_setores.html:4`, `app/templates/core/config/contas_setores.html:160`, `app/core/middleware.py:230`.
- A busca usa o leitor da casa e devolve identificador e nome. Sem texto, lista até 50 pessoas ativas e livres, ordenadas por nome e identificador. `app/core/views_contas_setores.py:404`, `app/colaboradores/services/estrutura.py:429`, `app/templates/core/config/_contas_setores_conta.html:3`. Igualdade com a versão intermediária [nao verificado].
- A T1 protege o último superusuário. `app/core/credenciais.py:307`, `app/core/credenciais.py:450`, `app/core/credenciais.py:471`.
- As três pílulas principais particionam as contas ativas. Sem registro é sobreposta, e Bloqueadas completa o universo. Barra e gaveta compartilham a comparação. `app/core/views_contas_setores.py:267`, `app/core/views_contas_setores.py:198`, `app/core/views_contas_setores.py:427`.
- Atividades e Gestão de campo compartilham o leitor de atos. `app/core/atos_de_gestao.py:611`, `app/core/atos_de_gestao.py:651`, `app/core/views_painel_campo.py:79`.
- Nenhum import residual de `regra_contas_setores` encontrado na cópia. `app/core/tests/test_contas_setores_sombra.py:239`.
- Botões de gravação têm ação e rótulos de uma palavra. Há teste de navegador a 375 px. Resultado visual [nao verificado]. `app/core/views_contas_setores.py:432`, `app/templates/core/config/_contas_setores_conta.html:47`, `app/core/tests/test_smoke_contas_setores.py:261`.
- O filtro preserva a comparação escalar e acrescenta conjuntos. Os novos campos são condicionais. `app/core/filtro.py:165`, `app/core/filtro.py:204`, `app/templates/core/_filtro_campos.html:73`, `app/templates/core/_filtro_campos.html:100`.
- As alterações de estado da T1 dependem de atos explícitos. `app/colaboradores/services/contas_setores.py:385`. Execução automática no deploy, migrations e comandos [nao verificado].

**Limites:** a cópia está sem metadados Git, e o dado fornecido termina antes dos anexos x_6, x_7 e x_8. Hash, teto, estado de produção e execução dos testes [nao verificado]. [nao verificado]

## 29/12 02:34 · sessao d71f6f550580 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 5713b3455c00fdf308025557005d664500f20ae3 | proximo: corrigir imports do escritor | onde: app/colaboradores/services/contas_setores.py:27

**Bloqueio**

1. O escritor canônico usa dois modelos que não importou: `Praca` e `LigacaoConta`. Classificar ou criar conta com praça válida chega a `NameError` em `_pracas`. Iniciar ou encerrar cobertura chega ao mesmo erro em `_ligacao_para_cobertura`. Reprodução pela porta canônica registrada em `app/core/portas.py:473`. Falhariam R1 e Q5. `app/colaboradores/services/contas_setores.py:27,117,175,193,326` · `app/colaboradores/tests/test_contas_setores_escritor.py:59` · `app/colaboradores/tests/test_contas_setores_quadro.py:255`.

**Fila**

1. **Dono: tela de Contas.** O leitor `_pessoas` dereferencia `colaborador.nome` quando a ligação pode pertencer a pessoa externa. A produção desse registro pela tela desta cópia permanece [nao verificado]. `app/core/views_contas_setores.py:177,247,292`.
2. **Dono: miolo de Contas.** O banco garante a unicidade do nome normalizado entre reservas. A exclusividade perante `auth_user` depende do escritor. O comando que cria `sistema_bot` contorna essa conferência. Colisão efetiva com reserva em produção [nao verificado]. `app/colaboradores/migrations/0061_nome_reservado_conta.py:17` · `app/colaboradores/services/contas_setores.py:64` · `app/ponto/management/commands/marcar_abandono_provisorio.py:36`.
3. **Dono: Estrutura.** A elegibilidade da conta é conferida antes da trava do usuário. Após esperar por bloqueio concorrente da conta, a condição de atividade pode estar desatualizada. Vulnerabilidade já presente no caminho legado. `app/colaboradores/services/estrutura.py:417,430,432` · `app/core/credenciais.py:374`.

**Conferência dos demais itens**

- **Acesso:** as equivalências continuam consultando `gerir_usuarios` pelo próprio `tem_acao`. Os módulos em sombra permanecem em consulta separada. Igualdade nas 27 contas reais [nao verificado]. `app/colaboradores/mixins.py:316,334` · `app/colaboradores/queries.py:107`.
- **Escritor único:** gravações diretas dos novos modelos concentradas nos módulos declarados, com semeadura inicial pela migration. `app/core/portas.py:473` · `app/colaboradores/migrations/0060_contas_e_setores.py:29`.
- **Cobertura:** troca, desligamento interno e externo convergem para `_encerrar_periodo`, que fecha a cobertura antes da ligação, dentro da transação. A fórmula de encerramento e a trilha estrita estão preservadas. `app/colaboradores/services/estrutura.py:483,503,517` · `app/colaboradores/services/cobertura_setor.py:33,40,46`.
- **Travas:** revisão antes das alterações do quadro, ligação antes do usuário no desligamento, usuários substitutos em ordem de PK. Praça consultada novamente após esperar pela trava. Ligações relidas após espera. Concorrência efetiva [nao verificado]. `app/colaboradores/services/contas_setores.py:49,117,158` · `app/colaboradores/services/estrutura.py:379,493`.
- **Importações:** a separação da cobertura não introduz ciclo direto entre os escritores. `app/colaboradores/services/cobertura_setor.py:12` · `app/colaboradores/services/estrutura.py:16` · `app/colaboradores/services/contas_setores.py:30`.
- **Praça:** somente ativa, excluindo A definir e T, mediante identificadores. Nenhum consumo dessa etiqueta em `tem_acao`. `app/colaboradores/queries.py:95,103` · `app/colaboradores/mixins.py:334`.
- **Externo:** identidade histórica pela PK da ligação, exclusão do quadro de supervisores e preservação da ocupação da conta. Ressalva da fila 1. `app/colaboradores/services/estrutura.py:342,349` · `app/core/views_supervisao_campo.py:80,120`.
- **Migrations:** 0061 e 0062 criam tabelas com restrições e operações reversíveis. A aprovação anterior de M1 não foi reaberta. Execução online, segundo esquema e convivência efetiva entre versões [nao verificado]. `app/colaboradores/migrations/0061_nome_reservado_conta.py:12` · `app/colaboradores/migrations/0062_conta_praca.py:8`.
- **Trilha:** atos do coordenador registram ator, fotografias e revisão dentro da transação. Falha estrita propaga e desfaz a escrita. `app/colaboradores/services/contas_setores.py:151` · `app/core/observ.py:94,139`.
- **REDs:** asserções de revisão obsoleta, encerramento da cobertura e rollback correspondem aos invariantes pedidos. O bloqueio acima impede atribuir falhas desta cópia exclusivamente aos mutantes. `app/colaboradores/tests/test_contas_setores_escritor.py:193,201,441` · `app/colaboradores/tests/test_contas_setores_quadro.py:255,304`.

Leitura estática somente. Execução dos testes e identidade Git da árvore fornecida [nao verificado]. [nao verificado]

## 29/12 02:34 · sessao 0fbacf893e20 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | produto 2 linhas | testes 0 linhas | proximo: Code roda | onde: app/templates/folha/gestao.html:68

**Decisões**

- D-1: localizar pelo número em `dataset.detalhe` e `dataset.pessoa` (`gestao.html:68,76`).
- D-2: preservar a remoção opcional do detalhe e buscar o link da própria pessoa (`gestao.html:69,76`).
- D-3: somente as duas linhas foram alteradas. Sintaxe JavaScript conferida em memória (`gestao.html:68,76`).

**Defeitos a plantar**

1. `gestao.html:76`: trocar a busca por `document.querySelector('#gestao-colunas tr[data-pessoa] [data-gestao-pessoa]')`. Seleciona a primeira pessoa.
2. `gestao.html:68`: trocar o lado direito da comparação por `String(Number(link.closest('tr[data-pessoa]').dataset.pessoa) + 1)`. Procura outro número.
3. `gestao.html:68`: trocar a busca por `link.closest('tr[data-pessoa]').nextElementSibling`. O selo deve acusar (`app/core/selo_js.py:23`).
4. Restaurar os seletores da BASE nas linhas 68 e 76. Reproduz os vermelhos fornecidos em `app/folha/tests/test_gestao_folha.py:453,492,745`.

**Ficou de fora:** execução dos testes, dos mutantes e do caso de origem no navegador. A mordida dos defeitos 1 e 2 pelos testes existentes permanece [nao verificado]. [nao verificado]

LEI-AKITA: origem=gestao.html:68,76, testemunha=_gestao_colunas.html:10,13,52, RED=test_gestao_folha.py:453,492,745 e test_selo_js_por_posicao.py:14, quem-mais-le=gestao.html:67-90, juizes novos=0, padrao=Single Source of Truth

## 29/12 02:32 · sessao f45558359edc · DATA-DIGITADA · construtor · origem=Code

RESUMO: entregue | produto 60 linhas | testes 120 linhas | proximo: Code roda | onde: app/templates/colaboradores/partials/_fase_12x36.html:69

**Decisões**

- D-1. Cada pedido guarda o valor do campo na saída. Se ele mudou, a resposta é descartada e a intenção antiga de salvar é apagada. `_fase_12x36.html:63-81`
- D-2. O htmx 1.9.10 usa por padrão a fila `last`, que conserva o último pedido enfileirado. Este bloco usa `hx-sync="this:replace"`, que aborta o pedido anterior e permite o segundo Enter. `_fase_12x36.html:3`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`
- D-3. F5 incluído. A rotina de falha limpa `ultimaData`, permitindo repetir Enter com a mesma data. `_fase_12x36.html:77`
- D-4. Calendário imediato e opções de início preservados. `_fase_12x36.html:34-50`
- D-5. Modo `atrasada` acrescentado nas duas cascas, exigindo um único POST, vigência, âncora e histórico em 16/12/2026. `app/colaboradores/tests/test_smoke_data_digitada.py:65-72,92-119`

**Mutantes para o RED**

1. Retirar `evento.preventDefault()` da linha 76. O campo será substituído pela resposta antiga. O teste exige sua preservação na linha 71. [nao verificado]
2. Trocar `f.projecaoData.escrita` por `campo.defaultValue` na linha 75. A projeção legítima de 16/12 será descartada e o teste não obterá o POST esperado na linha 72. [nao verificado]
3. Retirar `limpar()` da linha 78. A variante `intencao` arma a intenção de salvar e modifica o valor sem disparar `input`, exercitando diretamente a guarda. O teste exige intenção apagada nas linhas 68-71. [nao verificado]
4. Retirar a limpeza de `ultimaData` da linha 77. A variante `falha` exige novo pedido após abortar e repetir Enter na linha 67.

Resultados dos RED e mutantes [nao verificado].

**Verificação e pendências**

Sintaxe Python e JavaScript conferida em memória. Os tokens Django permanecem iguais aos da base. Compilação pelo Django, navegador, suíte e segundo Enter concorrente [nao verificado]. [nao verificado]

O teto medido por `git diff --numstat dcba98e60` foi respeitado. BLOQUEIO 1 e F5 contemplados. F1–F4 e F6 ficam na fila da leitura fornecida.

LEI-AKITA: origem=_fase_12x36.html:69-78, testemunha=campo.value no instante do pedido, RED=test_smoke_data_digitada.py:65-72, quem-mais-le=_fase_12x36.html:82-97, juizes novos=0, padrao=Single Source of Truth

## 29/12 02:31 · sessao 7371d33a5b41 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 44 de 45, teste 35 de 35 | proximo: sessão conferir recusas do lote 2 e executar RED-CERTO | onde: app/colaboradores/services/contas_setores.py:591

## Decisões realizadas

| Decisão | Implementação |
|---|---|
| D-1 | Guarda, GET puro e CSRF preservados. `app/core/views_contas_setores.py:104,585` |
| D-2 | Campo disponível exclusivamente na criação. `app/templates/core/config/_contas_setores_conta.html:36` |
| D-3 | Universo por usuário e identidade persistida, incluindo bloqueadas. `app/core/views_contas_setores.py:124,332` |
| D-4 | Minha equipe com **Só no celular**, consumindo o quadro persistido. `app/core/views_contas_setores.py:321` |
| D-5 | Pessoa, praça, estado e histórico apresentados. `app/templates/core/config/_contas_setores_conta.html:7,93` |
| D-6 | Entrada pelo login pessoal explicitada. `app/core/views_contas_setores.py:292` |
| D-7 | Campo excluído da comparação da lista e gaveta, inclusive por `ver_como` forjado. `app/core/views_contas_setores.py:284,480` |
| D-8 | Seleção inicial e busca HTMX pela espécie. `app/core/views_contas_setores.py:459,479,577` |
| D-9 | Campo oferece somente pessoa da ficha. `app/templates/core/config/_contas_setores_conta.html:46` |
| D-10 | Atos oferecidos pelo escritor existente. `app/core/views_contas_setores.py:487` |
| D-11 | Formulários de cobertura suprimidos para Campo. `app/core/views_contas_setores.py:498` |
| D-12 | Gaveta de módulo mantém projeção persistida e atos autorizados. `app/core/views_contas_setores.py:356,372` |
| D-13 | Motivo de impedimento de liberação apresentado diretamente do escritor. `app/core/views_contas_setores.py:514` |
| D-14 | Confirmações consumidas do escritor. `app/core/views_contas_setores.py:495` |
| D-15 | Marcas de senha e segredo suprimidas para Campo. `app/core/views_contas_setores.py:269`, `app/templates/core/config/_contas_setores_conta.html:14` |
| D-16 | Atualização, revisão e retorno das recusas preservados. `app/core/views_contas_setores.py:531,636` |
| D-17 | Desfazer continua delegado ao escritor canônico. `app/colaboradores/services/contas_setores.py:535` |

O leitor duplicado de identidade Campo em credenciais foi removido. Suas chamadas usam `conta_de_campo` de mixins. `app/core/credenciais.py:49,330,351,459,484`

## RED-CERTO

Testes escritos antes das alterações de produto. Execução e morte dos mutantes [nao verificado]. [nao verificado]

| RED | Defeito literal a plantar | Testemunha |
|---|---|---|
| R4-1 | Trocar `especie=especie` por `especie='interna'`. | `app/core/tests/test_contas_setores_tela.py:97` |
| R4-2 | Trocar `{% if nova or codigo != 'CAMPO' %}` por `{% if codigo != 'CAMPO' %}`. Admitir Campo na lista de setores comparáveis. | `app/core/tests/test_contas_setores_tela.py:242`, `app/core/tests/test_contas_setores_sombra.py:169` |
| R4-3 | Trocar `'Só no celular'` por `'Só nos postos dele'`. | `app/core/tests/test_contas_setores_sombra.py:264` |
| R4-4 | Restaurar `if identidade and viva:` ou renderizar `name="nome_externo"` incondicionalmente. | `app/core/tests/test_contas_setores_tela.py:101` |
| R4-5 | Retirar `and setor != 'CAMPO'` de `comparar` ou restaurar a seção de comparação na gaveta Campo. | `app/core/tests/test_contas_setores_tela.py:101,111` |

O caso HTTP também verifica a presença de Campo bloqueada na gaveta Minha equipe, a atribuição interna posterior e a conservação dos direitos de JSP04. `app/core/tests/test_contas_setores_tela.py:107-111`

## Selos existentes ajustados

- R2, R3 e R5: ganhos, projeção DP e comparação interna. `app/core/tests/test_contas_setores_sombra.py:120-169`
- R7 e R10: matriz das cinco colunas e nota Campo. `app/core/tests/test_contas_setores_sombra.py:229,264`
- U1, U2, U5 e U7: SUP com quatro Faz, quatro Vê e seis Nada. `app/core/tests/test_contas_setores_sombra.py:277,303,399,428`
- U8: 32 cartões, 11 destinos de arraste e três módulos protegidos. `app/core/tests/test_contas_setores_sombra.py:437`
- R41/R44: Campo na criação e ausente da classificação e comparação internas. `app/core/tests/test_contas_setores_tela.py:225`
- Smoke: frase e blocos de JSP04 ajustados. `app/core/tests/test_smoke_contas_setores.py:101`

As fixtures antigas podem continuar usando o valor padrão `interna`, definido no modelo. `app/colaboradores/models.py:680`

## Achados na base

Há divergências entre os textos pedidos e os escritores entregues pelo lote 2.

- Classificação, cobertura, empréstimo e nível proibido possuem frases diferentes das previstas no brief. `app/colaboradores/services/contas_setores.py:91,448,492,570`
- `encerrar_cobertura` devolve a recusa genérica de ausência de cobertura ativa. A recusa específica de Campo ainda precisa ser conferida pela sessão. `app/colaboradores/services/contas_setores.py:591-598`
- O motivo de impedimento por postos e as três confirmações Campo também possuem redações diferentes. `app/colaboradores/services/estrutura.py:500`, `app/colaboradores/services/contas_setores.py:250-252`

A tela consome as frases vigentes dos escritores. `app/core/views_contas_setores.py:495,514,636`

## Contagem final

Linhas incluídas, medidas pelo `git diff --numstat`.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| core/views_contas_setores.py | 22 | |
| core/credenciais.py | 5 | |
| _contas_setores_conta.html | 14 | |
| _contas_setores_contas.html | 3 | |
| test_contas_setores_sombra.py | | 16 |
| test_contas_setores_tela.py | | 18 |
| test_smoke_contas_setores.py | | 1 |
| **Total** | **44/45** | **35/35** |

## Censo e pendências

**Leitores:** lista, filtros, quadro, gavetas, busca e Atividades. `app/core/views_contas_setores.py:124,264,305,332,356,379,406,459,466`

**Escritores:** coordenador, atos da conta, concessões e estrutura. `app/colaboradores/services/contas_setores.py:178,315,371,398,465,535,567`, `app/colaboradores/services/estrutura.py:433,457,503`

Conferidos estaticamente os cinco arquivos Python por AST, o balanceamento dos blocos dos dois templates e `git diff --check`.

Pendentes da sessão:

- REDs, mutantes, suíte, bateria, verificador e opus com APROVA-DIFF [nao verificado]. [nao verificado]
- Caso de origem completo de 29/12/2026, nas duas ordens de bloqueio, em navegador real [nao verificado].
- Renderização pelo Django, invariância dos direitos internos e igualdade dos pares posto/dono após o pouso [nao verificado]. [nao verificado]
- Exclusão de Campo da futura tabela da virada, prevista para apresentação pela sessão. `app/docs/CORTES.md:2893`

**LEI-AKITA:** origem=app/colaboradores/services/contas_setores.py:197,465 e app/colaboradores/services/estrutura.py:336,428, testemunha=app/core/views_contas_setores.py:264,305,466, RED=R4-1 a R4-5, quem-mais-le=lista, quadro, gavetas, busca e Atividades, juizes novos=0, padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 02:24 · sessao e29539d18b32 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | produto 3 linhas | testes 6 linhas | proximo: Code roda | onde: app/templates/folha/gestao.html:68

**Decisões**

- D-1. Os dois seletores usam o número da pessoa. `app/templates/folha/gestao.html:68,76`.
- D-2. Preservados o recolhimento, o endereço e as setas. `app/templates/folha/gestao.html:69-89`.
- D-3. R15 ampliado para conferir a troca de A por B e o recolhimento de B nas colunas. `app/folha/tests/test_smoke_gestao_folha.py:586-589,1091-1092`.
- D-4. Somente os dois arquivos autorizados foram alterados.

**Defeitos a plantar**

- Linha 68: voltar a `link.closest('tr').nextElementSibling`. Selo da posição, `app/core/tests/test_selo_js_por_posicao.py:21`, e R15, linha 588.
- Linha 68: acrescentar `+ '0'` ao número procurado. R15, linha 588, deve acusar o detalhe A restante.
- Linha 76: trocar o seletor por `#gestao-colunas tr[data-pessoa] [data-gestao-pessoa]`. R15, linha 588, deve acusar a pessoa aberta errada.
- Linha 76: voltar a `previousElementSibling`. Selo da posição, `app/core/tests/test_selo_js_por_posicao.py:21`.

**Verificação:** sintaxe Python e JavaScript conferida em memória. Suite, RED e mutantes aguardam certificação do Code [nao verificado]. [nao verificado]

**Fora:** comparação em produção e troca do menu [nao verificado].

LEI-AKITA: origem=app/templates/folha/_gestao_colunas.html:10,52, testemunha=app/templates/folha/gestao.html:68,76, RED=R15:588 e JS-CINTURAO:21, quem-mais-le=recolhimento:88, juizes novos=0, padrao=Single Source of Truth.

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

_8231 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
