# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 04:57** · publicado em **23/12/2026 04:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 04:57 · sessao 55598530df48 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: construtor | onde: app/escala/folgas.py:262-284

A BASE já eliminou parte das inversões enumeradas em `x_1`. Permanecem ciclos entre escritores de vínculo, calendário, fotografia de folgas e regenerações em lote. A cura cabe nas raízes transacionais existentes. `app/escala/folgas.py:262-284,806-851`, `app/escala/services/cadastro_tipo.py:342-384`, `app/colaboradores/services/vinculo.py:198-367`.

## 1. CHAMADORES

**Legenda:** E = Empresa, C = Colaborador, V = EscalaColaborador, D = CelulaDia, F = FolgaDia, P = Posto. E e C são travados por `FOR NO KEY UPDATE`. `app/folha/export.py:601-621`, `app/chamados/models.py:3239-3307`.

As configurações examinadas de produção e SaaS não declaram `ATOMIC_REQUESTS`. As fronteiras abaixo são os atomics encontrados no código. Configuração efetiva do processo de produção [nao verificado]. `app/config/settings/prod.py:9-18`, `app/config/settings/saas.py:83-92`.

### 1.1. Cadastro futuro — três funções públicas

| Função | Chamadores diretos e comportamento |
|---|---|
| `alcance_celulas_geradas` | Vigia, somente leitura, em `app/ponto/services/vigia_cadastro_futuro.py:44`. Leitura por feriado em `app/ponto/services/cadastro_futuro.py:82`. Escrita futura trava D em `app/ponto/services/cadastro_futuro.py:54-57`. Sincronização de calendário trava V antes de chamar o alcance com trava em `app/escala/folgas.py:848-851`. |
| `regenerar_futuras_do_cadastro` | Signals de vínculo em `app/escala/signals.py:81,132`. Template em `app/escala/services/cadastro_tipo.py:372`. Folgas em `app/escala/folgas.py:464,486,597,898`. Vínculo em `app/colaboradores/services/vinculo.py:364,753,841,1012,1059,1134`. Correção retroativa em `app/colaboradores/management/commands/corrigir_escala_retroativa.py:243`. Feriado em `app/ponto/services/cadastro_futuro.py:95`. |
| `regenerar_futuras_por_feriado` | `post_save` e `post_delete` de Feriado. Agrupa células por geradora e percorre os grupos dentro da transação herdada. Pode alcançar várias empresas. `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:70-97`. |

**Distinção decisiva:** `regenerar_futuras_do_cadastro` seleciona exclusivamente D posteriores a hoje e chama a regeneração com `estender_horizonte=False`. Isso, por si só, não ativa `tem_cobranca`, cuja aquisição E → C exige alcance até hoje ou rejulgamento passado. `app/ponto/services/cadastro_futuro.py:24-34,52-67`, `app/ponto/portas/celula.py:267-298`.

Existe aquisição tardia de C pela marcação de cobrança órfã, inclusive sem filtro explícito de data passada. A existência de cobrança viva futura apta a esse ramo em produção está [nao verificado]. `app/ponto/portas/celula.py:386-391`, `app/ponto/management/commands/gerar_celulas.py:232-265`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`.

### 1.2. Folgas — raízes transacionais

| Raiz | Árvore, ordem atual e alcance |
|---|---|
| Plano individual e lote | Views atômicas → `_travar_correcao` → `lancar_folga`, `alterar_folga`, `aplicar_folgas_em_lote` → `_foto_do_dia`, `_relavrar_folgas_corrigidas`, `concluir_folgas_corrigidas`. E por PK → C por PK → V → F/D. Individual de uma E, lote de várias. `app/escala/views_plano_folgas.py:115-124,134-175,181-252`, `app/escala/folgas.py:491-653,1004-1054`. |
| Declaração avulsa | View IA → intake → `_escrever_folga` → `lancar_folga`. Uma E por ato. Já adquire E e C na entrada autônoma. `app/core/views_ia.py:154-162,770-795`, `app/core/intake.py:78`, `app/ponto/services/declarar_dia.py:203-221`. |
| Declaração pela pergunta | `_aceitar_a_folga` → `trava_na_ordem` → declaração. Uma E. Raiz entregue à fatia 1. `app/chamados/services/validacao.py:589-599`, `app/ponto/services/declarar_dia.py:203-221`. |
| Fotografia mensal comum | `gerar_foto_folgas` → trava V → `_gerar_foto_folgas_no_ato` → F → `relavrar_celulas_da_foto` → E/C condicionais. Chamadores `executar_vinculo` e calendário em lote. Uma E por chamada, várias no lote. `app/escala/folgas.py:251-358,479-487`, `app/colaboradores/services/vinculo.py:180-199`, `app/escala/views.py:642-655`. |
| Fotografia aditiva | Command `lavrar_foto_folgas` → `gerar_foto_folgas(aditiva=True)` → E → C → V → F/D. Uma E por transação de vínculo/mês. `app/escala/management/commands/lavrar_foto_folgas.py:161-167`, `app/escala/folgas.py:262-306`. |
| Aplicação de calendário por tipo | `aplicar_folga_calendario` abre atomic da coleção → `trocar_calendario_de_folga` → fotografia de dois meses → relavra. V antes de E/C. Pode alcançar várias E. `app/escala/views.py:611-655`, `app/colaboradores/services/vinculo.py:478-556`. |
| Edição do calendário | `editar_folga_calendario` → `salvar_calendario_de_folga`, atomic → grava calendário → `sincronizar_foto_futura_do_calendario`. V (`FOR UPDATE`) → todas D futuras do C → F → regeneração. Vínculos percorridos por `-data_inicio`. Pode alcançar toda a frota. `app/escala/views.py:551,591`, `app/escala/folgas.py:799-899`, `app/escala/models.py:1147-1150`. |
| Reparentamento | Signal de vínculo → `reparentar_folgas_do_colaborador` → `reparentar_folga`. Também command `reparentar_folgas`. Atualiza F antes da relavra, que pode pedir E/C. Uma E por pessoa. `app/escala/signals.py:189-211`, `app/escala/folgas.py:699-771`, `app/escala/management/commands/reparentar_folgas.py:20-34`. |
| Criação de calendário | Wizard → `criar_calendario_de_folga`, atomic próprio. Grava calendário e tamanhos, zero E de colaboradores alcançadas nesse ato. `app/escala/views_wizard.py:140-192`, `app/escala/folgas.py:903-920`. |

### 1.3. Gravação de vínculo

| Raiz | Ordem e universo |
|---|---|
| `executar_vinculo` | Atomic externo. Fecha/absorve vigências, grava V e regenera. O aceite pode pedir C posteriormente. Uma E. `app/colaboradores/services/vinculo.py:198-367,416-429`. |
| `encerrar_vinculo` | Atomic próprio → grava V → signals de vigência e folga. Uma E. `app/colaboradores/services/vinculo.py:917-944`. |
| `fechar_vigencia` e `reabrir_vigencia_impossivel` | UPDATE em V → alcance e trava D futuras. Uma E nos chamadores examinados. `app/colaboradores/services/vinculo.py:731-764,820-844`. |
| `absorver_vigencias_posteriores` | Atualiza V. Uma E por colaborador. Sem aquisição tardia demonstrada isoladamente. `app/colaboradores/services/vinculo.py:847-913`. |
| `trocar_calendario_de_folga` | No ramo humano, E → C → V, releitura da empresa e relavra. No ramo de lote, V antes da fotografia. `app/colaboradores/services/vinculo.py:478-556`. |
| `marcar_trabalha_em_feriado` | Atomic → V → regeneração passada e futura. E/C podem ser adquiridos tarde. Uma E. `app/colaboradores/services/vinculo.py:959-1018`. |
| Recusa do aceite de escala | Atomic de `acao_responder_escala` → `reverter_para_snapshot` → V → D → transição do chamado, que pede C. Uma E. `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`, `app/chamados/services/fecho_runtime.py:181-187`. |
| Desligamento | Atomic → coleção C por PK → entidades do fio → fechamento de V e regeneração futura. Pode alcançar várias E pelos donos do repasse. `app/colaboradores/services/desligamento.py:156-183,230-232`, `app/colaboradores/services/vinculo.py:946-956`. |
| ESCALA-AUTO | Atomic de aplicação/desfazimento → V → D. Desfazimento também tem aquisição explícita de todos os V por PK antes de D. Uma E. `app/escala/services/escala_auto_executor.py:101-114,144-151`, `app/colaboradores/services/vinculo.py:1203-1248`. |
| Correção retroativa | Command → criação/correção de V → regeneração passada e futura. Sem atomic externo abrangendo toda a sequência demonstrado. Uma E por caso. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-245`, `app/colaboradores/services/vinculo.py:1065-1082`. |
| Régua | `gravar_regua` atualiza os campos próprios de V. Sem signal pelo UPDATE. Uma E por vínculo. `app/colaboradores/services/vinculo.py:1149-1182`, `app/escala/regua_defesa.py:728-765`. |

**Subida até as entradas de produção:**

- `executar_vinculo` recebe tela de vínculo, proposta da lista, troca pelo chat e command de fase. `app/colaboradores/views.py:477-527`, `app/escala/views.py:675-741`, `app/escala/regua_defesa.py:283-329`, `app/colaboradores/services/troca_pelo_chat.py:64-75`, `app/ponto/management/commands/censo_fase_12x36.py:401-428`.
- Encerramento recebe a remoção pela tela de escala e o command de vínculos de desligados. `app/escala/views.py:491-504`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:33-60`.
- Correção de vigência recebe o command que chama reabertura, fechamento e absorção em passos separados. `app/escala/management/commands/corrigir_vinculo_vigencia.py:86-120`.
- Desligamento recebe tela e command de efetivação de agendados. `app/colaboradores/views.py:1623`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`.
- ESCALA-AUTO recebe o command de ajuste/desfazimento. `app/escala/management/commands/ajustar_escalas_auto.py:39,95`.
- Recusa de aceite recebe a view de chamados. `app/chamados/views.py:499`, `app/chamados/services/acoes_chamado.py:129-157`.

Os signals são descendentes do `save` de vínculo. Vigência e âncora regeneram, âncora também remove motivo de disputa podendo adquirir C, e nascimento/vigência reparentam folgas. A aquisição precisa anteceder o `save` no escritor. `app/escala/signals.py:18-83,86-134,158-211`, `app/chamados/models.py:2516-2523`.

O admin de EscalaColaborador é somente leitura. O admin de template tem escritor próprio. `app/escala/admin.py:24-49`, `app/core/admin.py:53-65`.

### 1.4. Template, transferência e três caminhos

| Raiz | Ordem atual e empresas |
|---|---|
| Template pelo wizard/limbo | `salvar_tipo`, atomic → grava template → regenera histórico pela ordem de C, adquirindo E sucessivamente → futuras por ordem dos vínculos. Várias E. `app/escala/views_wizard.py:98-108`, `app/chamados/services/limbo_folgas.py:66-84`, `app/escala/services/cadastro_tipo.py:142-143,309-373`. |
| Template pelo admin | `save_model` → `salvar_tipo_no_admin`, atomic → template → regenerações futuras na ordem padrão de V. Várias E. Atomic adicional do framework admin [nao verificado]. `app/escala/admin.py:24-28`, `app/escala/services/cadastro_tipo.py:362-384`. |
| Transferência/edição de empresa | View → `salvar_inteiro` → atomic da guarda → C → save. Até duas E, origem e destino. `app/colaboradores/views.py:1481-1514,1540-1578`, `app/colaboradores/services/colaborador.py:72-91,152-162`. |
| Feriado do posto | Command → `aplicar_marca` → atomic de propagação P → V → regeneração E/C. Uma pessoa por transação de propagação. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:104-124`, `app/colaboradores/services/feriado_do_posto.py:325-374`, `app/colaboradores/services/vinculo.py:959-1018`. |
| Sincronização de feriado administrativo | Command → `marcar_trabalha_em_feriado`. Atomic por V, uma E. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-74`. |
| Município do posto | Formulário/backfill → `atualizar_posto` ou `definir_municipio_posto`, atomic → UPDATE de P → `reavaliar_pela_troca_de_municipio` → regenerações por C. Pode alcançar várias E, pois o vínculo aponta para P e a empresa pertence a C. `app/colaboradores/views.py:978`, `app/colaboradores/management/commands/backfill_municipio_posto.py:87-93`, `app/colaboradores/services/estrutura.py:66-107`, `app/colaboradores/services/vinculo.py:1052-1061`, `app/escala/models.py:1007-1009`, `app/colaboradores/models.py:321`. |
| Calendário de feriados | Formulário atômico, importação atômica em lote e exclusão pela view → signals → `regenerar_futuras_por_feriado`. D por geradora, várias E. Atomic implícito da exclusão ORM [nao verificado na cópia]. `app/core/views_config.py:40-95,126-167,185-201`, `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:70-97`. |

### 1.5. Crons e comandos regeneradores

| Entrada | Fronteira e ordem |
|---|---|
| `gerar_celulas` | Atomic da frota → `_regenerar_hoje_existentes` por C → E/C condicionais → `gerar_celulas_periodo`. Pode adquirir E2 antes de E1. `app/ponto/management/commands/gerar_celulas.py:303-325,337-353`, `app/ponto/portas/celula.py:286-298,1465-1545`. |
| `lavrar_foto_folgas` | Uma transação por V/mês, pela fotografia aditiva. Já ordenado. `app/escala/management/commands/lavrar_foto_folgas.py:163-167`, `app/escala/folgas.py:262-285`. |
| `marcar_abandono_provisorio` | Atomic do command, todas E por PK antes do laço C. Par de ciclo próprio [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:22-23,41-79,104-112`. |
| `termometro_regua` | Grava régua e fotografia da lista, sem regeneração nesse percurso. `app/escala/management/commands/termometro_regua.py:35-48,92-95`, `app/escala/regua_defesa.py:728-765`, `app/escala/services/regua_na_lista.py:42-54`. |

Os crons de fotografia e geração são de frota, às 05:47 e 05:50, com dependência declarada. `app/config/crons.py:466-467,2024-2033`.

Outras entradas localizadas:

- `materializar_passivo_validado` → atomic por pessoa/competência → C e fio → plantio → `regenerar_em_exportada`. Pode pedir E depois de C. `app/chamados/management/commands/materializar_passivo_validado.py:67-84`, `app/chamados/services/passivo_validado.py:431-449,541-551`, `app/ponto/portas/regen_exportada.py:271-287`.
- `curar_residuo_bug115` e Resolver chamam `gerar_celulas_periodo`. O primeiro é avulso, o segundo pertence à fatia 1. `app/ponto/management/commands/curar_residuo_bug115.py:133-146`, `app/ponto/services/veredito_celula.py:514-522,634-637`.
- `aplicar_col900` opera por dia. `diff_col900` usa atomic de ensaio com rollback envolvendo várias empresas. `app/ponto/management/commands/aplicar_col900.py:173-203,227-241`, `app/ponto/management/commands/diff_col900.py:59-79`, `app/ponto/services/diff_frota.py:72-96`.

## 2. JA FAZ — retirar da construção

| Raiz ou ramo | Prova da ordem |
|---|---|
| Plano de folgas, individual e lote | E → C → V → F/D. `app/escala/views_plano_folgas.py:115-124,134-252`. |
| Cron de fotografia aditiva | E → C → V, com releitura da empresa e divergência. `app/escala/folgas.py:262-306`, `app/escala/management/commands/lavrar_foto_folgas.py:163-167`. |
| Troca individual de calendário, humana | E → C → V, com releitura. `app/colaboradores/views.py:261-262`, `app/colaboradores/services/vinculo.py:489-525`. |
| Declaração avulsa autônoma | E → C antes da folga. `app/ponto/services/declarar_dia.py:203-221`. |
| Restauração exata do previsto | E → C → fechamento mensal. `app/ponto/portas/regen_exportada.py:146-159`. |

A ordem do Plano está demonstrada. A certificação integral da corrida de mudança de titularidade permanece [nao verificado]. `app/escala/views_plano_folgas.py:115-124`.

## 3. CICLO REAL — pares demonstráveis pelo código

São contraexemplos estruturais com estados iniciais a montar no RED. A execução concorrente e a ocorrência em produção estão [nao verificado].

| Raiz A | Porta B que fecha o ciclo | Condição do contraexemplo |
|---|---|---|
| **C1. Executor de vínculo, encerramento, fotografia comum, calendário aplicado em lote e marca de feriado**. V → pede E/C. | Plano ou troca humana de calendário. E → C → pede V. | Mesmo vínculo com regeneração de passado/hoje e cobrança viva. `app/colaboradores/services/vinculo.py:198-367,933-937,959-1018`, `app/escala/folgas.py:262-356,479-487`, `app/escala/views.py:642-655`, `app/ponto/portas/celula.py:286-298`, `app/escala/views_plano_folgas.py:115-124`. |
| **C2. Recusa do aceite**. V → D → pede C. | Plano. E → C → pede V. | Snapshot e confirmação concorrentes da mesma pessoa. `app/chamados/services/acoes_chamado.py:144-157`, `app/colaboradores/services/vinculo.py:1116-1137`, `app/escala/views_plano_folgas.py:115-124`. |
| **C3. Template histórico, cron de células, lote de calendário e município**. E2 → C correspondente → pede E1. | Plano em lote. E1 → pede E2. | Duas empresas, com ordem de aquisição do primeiro laço inversa à dos PKs de E. `app/escala/services/cadastro_tipo.py:342-359`, `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`, `app/escala/views.py:642-655`, `app/colaboradores/services/vinculo.py:1052-1061`, `app/escala/views_plano_folgas.py:119-124`. |
| **C4. Feriado e propagação futura de template**. D2 → pede D1. | Plano em lote. D1 → pede D2. | Ordenar as duas pessoas inversamente pela chave usada no lote futuro e pelo PK de V do Plano. Independe de cobrança futura. `app/ponto/services/cadastro_futuro.py:53-67,82-96`, `app/escala/models.py:1147-1150,1991-1995`, `app/escala/services/cadastro_tipo.py:362-384`, `app/escala/views_plano_folgas.py:214-252`, `app/escala/folgas.py:595-598`. |
| **C5. Edição de calendário**. V novo → D futuras → pede V antigo. | Fechamento/reabertura de V antigo. V antigo → pede D futura. | Dois vínculos da mesma pessoa e do mesmo calendário. A sincronização trava todas as D alcançadas antes de filtrar cobertura. `app/escala/folgas.py:828-851`, `app/escala/models.py:1147-1150`, `app/colaboradores/services/vinculo.py:731-756,820-844`. |
| **C6. Desfazimento ESCALA-AUTO**. V antigo → pede V novo por PK. | Edição de calendário. V novo → pede V antigo pela data de início. | O ajuste herdou o calendário. `app/colaboradores/services/vinculo.py:1211-1218,1231-1238`, `app/escala/folgas.py:828-848`, `app/escala/models.py:1147-1150`. |
| **C7. Reparentamento**. Atualiza F → pede E durante relavra. | Plano. E → C → V → pede a linha/chave única de F. | Folga migrada para o destino onde o Plano tenta materializar a mesma data. `app/escala/folgas.py:741-753,480-487,548-562`, `app/escala/models.py:1761`, `app/escala/views_plano_folgas.py:115-124`. |
| **C8. Passivo validado**. C → fio → regeneração → pede E. | Plano. E → pede C. | Par exportado com regeneração que alcança cobrança viva. `app/chamados/services/passivo_validado.py:431-449,547-551`, `app/chamados/services/materializacao.py:2421-2428`, `app/ponto/portas/regen_exportada.py:271-287`, `app/ponto/portas/celula.py:286-298`. |

O C5 também alcança o fechamento efetuado pelo ESCALA-AUTO e pelo desligamento. Este último já adquire C antes de V, de modo que a serialização por C na edição do calendário elimina esse par com o desligamento. `app/colaboradores/services/vinculo.py:946-956,1209-1218`, `app/colaboradores/services/desligamento.py:156-183,230-232`.

Há um segundo contraexemplo para a edição de calendário. V travado com `FOR UPDATE` → D, contra `editar_dia` que trava D e altera sua FK para V. Exige D inicialmente com outra geradora ou sem geradora. A confirmação desta corrida FK no banco está [nao verificado]. `app/escala/folgas.py:848-851`, `app/ponto/portas/celula.py:780,794-801`, `app/escala/models.py:1850-1854`.

### Saldo

- **Transferência de empresa, B2.** A ordem incompleta existe, mas não encontrei aquisição de E posterior a C que feche o ciclo. O signal examinado usa `on_commit`. A trava de E é `NO KEY UPDATE`, compatível com a referência FK. Continua a dívida de titularidade e releitura. `app/colaboradores/services/colaborador.py:72-91,152-162`, `app/chamados/signals.py:302-314`, `app/folha/export.py:614-615`, `app/colaboradores/models.py:321`.
- **Abandono, B5.** Falta certificar a releitura integral do universo. Par de ciclo próprio [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-112`.
- **Correção retroativa avulsa.** Dívida de atomicidade do ato inteiro. Retenção simultânea de V seguida de aquisição reversa durante todo o command [nao verificado]. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-245`.
- **Absorção isolada, régua e criação de calendário.** Par demonstrado [nao verificado]. `app/colaboradores/services/vinculo.py:847-913,1149-1182`, `app/escala/folgas.py:903-920`.
- **Comandos avulsos e instrumentos de DIFF.** `diff_col900` admite inversão multiempresa no ensaio. Sua concorrência efetiva com escritores de produção está [nao verificado]. `app/ponto/mana

[truncado em 20000 de 32939 caracteres]

## 23/12 04:55 · sessao 48c2d0f13736 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e avaliar os dubles externos | onde: app/ponto/tests/test_resolver_passa_na_frente.py:169

### Entrega

- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:338,465-489` — autocommit verdadeiro, autoridades simuladas e lista única exigindo Empresa antes do Colaborador.
- `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:24,82,195` — autocommit falso e `travar_entrega.assert_not_called()`. Asserções anteriores preservadas.

### RED e mutantes

Os dois casos isolados passaram. Na BASE, ambos falharam por `AttributeError` em `app/ponto/portas/celula.py:738`.

- M2 — antecipar a trava do Colaborador inverte a lista e derruba a asserção em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:484`.
- M5 — tornar incondicional a guarda da trava da Empresa derruba a asserção em `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:195`.

### Censo externo

Dublê sem `get_autocommit` em `app/ponto/tests/test_resolver_passa_na_frente.py:169`, também utilizado por:

- `app/ponto/tests/test_resolver_f1a.py:64,796`
- `app/chamados/tests/test_fio_k6_sem_banco.py:15,88`
- `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:18,208`

Alcançam a validação com `somente_pergunta=True`, que dispensa a consulta ao autocommit:

- `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:173,183,243`
- `app/ponto/tests/test_resolver_f1a_grade.py:115,259`

Execução dos casos externos e certificação da suíte [nao verificado]. [nao verificado]

## 23/12 04:53 · sessao e09ba6db4e71 · - · - · origem=Ronald (tmux)

**Crons e sinais — achados da BASE**

- `gerar_celulas` abre atomic de frota, percorre colaboradores por PK e pode adquirir Empresas em ordem inversa. Ciclo com o plano de folgas, que adquire todas as Empresas por PK antes dos colaboradores. Antecipar as travas no atomic do command. `app/ponto/management/commands/gerar_celulas.py:316-325,345-353`, `app/ponto/portas/celula.py:286-298`, `app/escala/views_plano_folgas.py:119-124`.
- `lavrar_foto_folgas` **já faz**. Chama `gerar_foto_folgas(aditiva=True)` por vínculo/mês, com Empresa → Colaborador → vínculo e releitura da empresa e divergência. Excluir o cron da fatia. `app/escala/management/commands/lavrar_foto_folgas.py:163-167`, `app/escala/folgas.py:251-306`.
- Os dois crons são de frota, às 05:47 e 05:50, com dependência declarada. `app/config/crons.py:21,29-38,466-467,2024-2033`.
- `termometro_regua` grava exclusivamente os campos da régua por vínculo, com `update()` sem signals, e a fotografia da lista. Sem regeneração. `app/escala/management/commands/termometro_regua.py:35-48,92-95`, `app/escala/regua_defesa.py:728-765`, `app/colaboradores/services/vinculo.py:1167-1182`, `app/escala/services/regua_na_lista.py:42-54`.
- Abandono e sincronização de feriados são comandos sob ordem, fora do pipeline. Abandono já trava Empresas por PK, percorre colaboradores por PK, mas não relê todo o universo sob trava. Par de ciclo específico [nao verificado]. `app/config/crons.py:825,1519-1521`, `app/ponto/management/commands/marcar_abandono_provisorio.py:41-79,104-112`.

**Três caminhos**

- Feriado do posto → `aplicar_marca`, por vínculo num atomic → `marcar_trabalha_em_feriado`, que escreve vínculo antes da regeneração de passado/hoje, podendo pedir Empresa e Colaborador. Ciclo V → E/C contra plano E → C → V. Também alcançado por `sincronizar_feriado_admin`, cujo service abre o atomic por vínculo. `app/colaboradores/services/feriado_do_posto.py:364-372`, `app/colaboradores/services/vinculo.py:959-1015`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-47,70-74`, `app/escala/views_plano_folgas.py:119-124`.
- Município → formulário do posto ou backfill → atomic `atualizar_posto`/`definir_municipio_posto` → grava Posto → regenera sucessivos vínculos pelo PK do colaborador. Possível E2 → E1 contra plano E1 → E2 se houver vínculos de empresas diferentes no mesmo posto. Ocorrência desse universo em produção [nao verificado]. `app/colaboradores/views.py:978`, `app/colaboradores/management/commands/backfill_municipio_posto.py:87-93`, `app/colaboradores/services/estrutura.py:66-107`, `app/colaboradores/services/vinculo.py:1052-1061`.
- Signal de feriado → `form_feriado` atomic, importação atomic por lote, exclusão pela view → post-save/delete → futuras de todas as empresas. `app/core/views_config.py:39-44,65-95,126-152,184-204`, `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:70-97`. Futuras normalmente não pedem trava E/C da lavra (`app/ponto/portas/celula.py:286-298`), mas cobrança órfã pode adquirir C após célula. `app/ponto/portas/celula.py:367-391`, `app/ponto/management/commands/gerar_celulas.py:250-265`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`. Par inverso `editar_dia` C → célula. `app/ponto/portas/celula.py:754-780`. Existência de cobrança futura viva em produção [nao verificado].

**Outras entradas**

- Signals de vigência e âncora regeneram passado/hoje e futuro após save; o da âncora também revalida Disputa, e o de vigência/nascimento reparenta folgas. A cura sobe ao escritor do vínculo. `app/escala/signals.py:18-83,86-134,158-211`. Admin de vínculo somente leitura; admin de template delega ao service. `app/escala/admin.py:24-49`, `app/core/admin.py:53-65`.
- `gerar_celulas_periodo` é atomic e chamado pelo cron, Resolver e cura avulsa de BUG115. Resolver pertence à fatia 1. Cura avulsa gera antes de julgar em outro ato, sem ciclo comprovado. `app/ponto/portas/celula.py:1465-1545`, `app/ponto/services/veredito_celula.py:514-522,634-637`, `app/ponto/management/commands/curar_residuo_bug115.py:133-146`, `app/config/crons.py:1571-1572`.
- `regenerar_em_exportada` difere de `restaurar_previsto_exato`, que já trava E → C → mensal. O único chamador de produto localizado é o comando avulso `materializar_passivo_validado`, cujo atomic por par começa C → Disputa → Chamado → Pergunta, planta e regenera, podendo então pedir E. Par inverso plano E → C. A cura pode ficar na raiz `passivo_validado.py:431`, evitando os arquivos da DIA causa C. `app/ponto/portas/regen_exportada.py:146-159,271-287`, `app/chamados/services/passivo_validado.py:431-449,541-551`, `app/chamados/services/materializacao.py:2421-2428`, `app/config/crons.py:950-955`.
- `aplicar_col900` usa a porta de regeneração/reversão por dia, sem atomic externo. `diff_col900` usa o ensaio com rollback, num atomic de múltiplas empresas na ordem recebida, sujeito ao mesmo ciclo condicional multiempresa do cron. Comandos avulsos, saldo de instrumento. `app/ponto/management/commands/aplicar_col900.py:173-203,227-241`, `app/ponto/management/commands/diff_col900.py:59-79`, `app/ponto/services/diff_frota.py:72-96`, `app/config/crons.py:1004-1013,1062-1068`.

**Afeta.** Histórico de produção registra zero deadlocks nos 30 dias até 05/11. Existe RED de deadlock do Posto em teste, cuja correção já usa `no_key=True`. Há medida de espera de trava em sombra para batidas (0,2% em 68 batidas sem concorrência), e registro de `log_lock_waits` desligado no estudo das batidas lentas de 15/16 dezembro. Incidência efetiva dos ciclos desta fatia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:55435`, `app/docs/RELATO.md:16408,2712,13995`, `app/colaboradores/services/feriado_do_posto.py:321-326,365-372`.

Leitura exclusivamente em cópia. Uma solicitação de janela `celula.py:1314-1448` excedeu 120 linhas, com saída truncada antes do limite. Nenhum arquivo gravado.

## 23/12 04:52 · sessao 5a4ba96d3be6 · - · - · origem=Ronald (tmux)

**Recorte recomendado da família vínculo**

- `executar_vinculo`, `encerrar_vinculo`, `marcar_trabalha_em_feriado` e a recusa do aceite possuem ciclos estruturais demonstráveis com a troca individual de calendário ou o Plano de Folgas. Antecipar Empresa e Colaborador nas respectivas transações externas. `app/colaboradores/services/vinculo.py:198-367,489-503,933-936,959-1018,1116-1137`, `app/chamados/services/acoes_chamado.py:144-157`, `app/escala/views_plano_folgas.py:115-124`.
- A troca individual de calendário já segue Empresa → Colaborador → vínculo, com releitura. O lote continua escrevendo vínculo antes da regeneração. `app/colaboradores/views.py:261-262`, `app/colaboradores/services/vinculo.py:489-525`, `app/escala/views.py:625-655`.
- O suplemento futuro ordinário seleciona estritamente datas posteriores a hoje. A aquisição Empresa → Colaborador condicionada à cobrança histórica não alcança automaticamente esses dias. `app/ponto/services/cadastro_futuro.py:24,52-67`, `app/ponto/portas/celula.py:267-297`.
- A transferência de empresa permanece saldo de serialização e releitura. Trava Colaborador e grava cadastro. O signal examinado agenda seu efeito após commit. Empresa utiliza `FOR NO KEY UPDATE`, compatível com a trava de referência da FK. Ciclo Empresa × Colaborador efetivamente produzido pela transferência [nao verificado]. `app/colaboradores/views.py:1481,1509-1514,1556-1578`, `app/colaboradores/services/colaborador.py:72-91,152-162`, `app/chamados/signals.py:302-314`, `app/colaboradores/models.py:321`, `app/folha/export.py:614-615`.
- A correção retroativa pelo comando escreve em autocommit, sem transação externa demonstrada que retenha o vínculo durante toda a regeneração. Saldo de atomicidade. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:53-164,195-245`.
- Nenhuma alteração realizada. Execução concorrente e ocorrência em produção [nao verificado].

O censo completo dos chamadores, sinais, comandos, administração, pares de portas e saldos foi encaminhado ao agente principal.

## 23/12 04:52 · sessao ba1659065955 · - · - · origem=Ronald (tmux)

**Achados para a fatia 2**

- Fotos mensais não aditivas: vínculo → Empresa/Colaborador em relavra passada com cobrança viva. O Plano confirma Empresa → Colaborador → vínculo, fechando o ciclo. `app/escala/folgas.py:262-284,330-356,480-487`, `app/ponto/portas/celula.py:285-298`, `app/escala/views_plano_folgas.py:115-124`.
- Propagação histórica de template: Empresas adquiridas sucessivamente na ordem dos colaboradores, potencialmente inversa à ordem do Plano em lote. `app/escala/services/cadastro_tipo.py:142,310-359`, `app/escala/views_plano_folgas.py:115-124`.
- Lotes futuros de feriado e template: células agrupadas em ordens diferentes do Plano. Dois colaboradores com ordenações inversas permitem a espera D1 → D2 versus D2 → D1. `app/ponto/services/cadastro_futuro.py:53-67,82-96`, `app/escala/models.py:1147-1150,1991-1995`, `app/escala/services/cadastro_tipo.py:369-384`, `app/escala/views_plano_folgas.py:214-252`, `app/escala/folgas.py:595-598`.
- Calendário editado: vínculo `FOR UPDATE` → célula versus edição da célula → FK do novo vínculo. O RED precisa de célula cuja geradora anterior seja outra ou nula. `app/escala/folgas.py:806-851`, `app/ponto/portas/celula.py:780,796-801`, `app/escala/models.py:1850-1854`, `app/escala/migrations/0030_celuladia.py:28`. O mecanismo FK `KEY SHARE` versus `FOR UPDATE` tem precedente em `app/docs/RELATO.md:16387-16388`. A execução concorrente desta variante está [nao verificado].
- Reparentamento: atualização da FolgaDia → Empresa durante relavra passada. O Plano pode segurar Empresa e esperar pela chave única da folga migrada ao tentar criá-la. `app/escala/folgas.py:741-753,480-487,548-562`, `app/escala/models.py:1761`, `app/escala/views_plano_folgas.py:115-124`.

**Já fazem**

- Plano individual e lote. `app/escala/views_plano_folgas.py:115-124,134-175,181-252`.
- Cron de fotografia aditiva, uma empresa por unidade atômica. `app/escala/management/commands/lavrar_foto_folgas.py:161-167`, `app/escala/folgas.py:262-285`.
- Alteração individual do calendário por ato humano. `app/colaboradores/views.py:261-262`, `app/colaboradores/services/vinculo.py:489-556`.
- Declaração avulsa de folga, quando abre sua transação. A declaração pela pergunta pertence à fatia 1. `app/ponto/services/declarar_dia.py:203-221`, `app/chamados/services/validacao.py:589-599`.

O cadastro exclusivamente futuro não aciona por si o ramo `tem_cobranca`. O marcador de cobrança órfã pode adquirir Colaborador posteriormente, mas a existência de cobrança viva futura apta a esse caminho está [nao verificado]. `app/ponto/services/cadastro_futuro.py:23,53-67`, `app/ponto/portas/celula.py:285-298,391`, `app/ponto/management/commands/gerar_celulas.py:232-266`, `app/chamados/services/contexto.py:82-105`, `app/chamados/models.py:529-539`.

Nenhum arquivo alterado. Os RED concorrentes descritos estão [nao verificado].

## 23/12 04:51 · sessao ca4865210af3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED/verde e mutantes | onde: app/ponto/tests/test_dia_causa_c.py:47

### Entrega

- `app/ponto/tests/test_dia_causa_c.py:47` — base `turno_partido`. As variantes C5, C6, C9 e C17 passam pelo `save()` validado. Todas as asserções e chamadas `_confere` permanecem idênticas à BASE.
- `app/ponto/tests/test_resolver_f1a.py:754` — acrescentado `lavras_sem_dia=set()`.
- `app/folha/tests/_inventario_c3_mutantes.py:519` — carregadas as duas dependências de `_dia_de`.
- `app/ponto/tests/ramo2b_c2u_mutantes.py:17` — atualizado o teste renomeado e substituído o mutante superado.

### Rastro dos cadastros

| Create | Validações e motivo da aceitação |
|---|---|
| Empresa, teste `:38` | CNPJ com 14 dígitos, normalizado pelo `save()`. Corte 21 válido. `app/colaboradores/models.py:40,172`, `app/core/identifiers.py:46`, `app/ponto/janelas.py:63`. |
| Praça, teste `:41` | Campos textuais e defaults aceitos pela escrita ORM. `app/colaboradores/models.py:177`. |
| Posto, teste `:40` | FKs previamente criadas. Receiver de reativação retorna em `created=True`, geofence fica em `on_commit`. `app/colaboradores/models.py:219,230`, `app/colaboradores/signals.py:58`, `app/ponto/signals.py:330,346`. |
| Colaborador, teste `:42` | CPF normalizado para 11 dígitos. Matrícula gerada dentro de transação. Isenção falsa encerra o receiver. `app/colaboradores/models.py:294,319,415,427`, `app/core/identifiers.py:24`, `app/chamados/signals.py:304`. |
| TipoEscala, teste `:46` | Código explícito, nível zero, modo duração derivado, campos tipados e escolhas válidas. Ciclo 5x2, jornada bruta 480 min, intervalo declarado 60 min e piso 60 min. Base aceita a virada. Sem pai, HPD ou segunda pausa. `app/escala/models.py:46,109,162,356,370,386,594,680,734,782,837,899,934`, `app/ponto/juiz_batida.py:155`. |
| EscalaColaborador, teste `:50,66` | FKs existentes, inícios distintos, fim nulo nos creates. Vínculo anterior termina em D, novo começa em D+1. Os receivers de vigência e âncora retornam em criação; invalidam previsto, consultam folgas e recompõem o núcleo defensivamente. `app/escala/models.py:1007,1151,1185`, `app/escala/signals.py:18,54,111,137,162,189`, `app/ponto/signals.py:65,84`. |
| TipoEscala de `_troca`, teste `:62` | Comercial diurno 08–11 em C8 e 06–11 em C9. Pisos respectivos de 0 e 15 min, duração declarada de 60 min. Mesmas validações do cadastro principal. `app/escala/models.py:6,356,370,782,934`. |
| Células, teste `:69,172` | Chave colaborador/data única, geradoras existentes, origem válida, DNA serializável. Trabalho/folga responde pela célula; marcos recorrem ao tipo quando ausentes no DNA. `app/escala/models.py:1241,1271,1839,1855,1994`. |
| Ausência, teste `:56` | Declaração aprovada, minutos positivos, um dia, sem fim declarado. `save()` carimba aprovação e preserva minutos. Unicidade por colaborador/tipo/dia. Cartório defensivo e consumidor pós-commit. `app/ponto/models.py:675,766,842,883,892,908`, `app/ponto/signals.py:97,179,314`. |
| Feriado, teste `:188` | Data válida, abrangência nacional, campos territoriais vazios permitidos. Unicidade territorial/data. Regeneração retorna porque 10/12 antecede o relógio congelado em 23/01. `app/core/models.py:5,28`, `app/core/signals.py:14,28`, `app/ponto/services/cadastro_futuro.py:78`, `app/chamados/signals.py:358`. |

As variantes também atravessam o piso legal. C5 tem 720/60 min, C6 tem 780/300 min com pausa dentro do turno, C9 tem 240 min e piso zero, C17 tem 480/60 min (`app/ponto/tests/test_dia_causa_c.py:164,180,213,288`, `app/escala/models.py:6,594,660`).

O mapa publicado continua alimentado pelas mesmas identidades e datas, com fatias por vigência e corte 21 preservados (`app/ponto/tests/test_dia_causa_c.py:86,194,203`, `app/ponto/services/fechamento.py:280,440`, `app/ponto/janelas.py:22`).

### RED e mutantes

- **1.** Vermelho observado em x_2, `test_dia_causa_c.py:46`, pela recusa de `comercial` em `app/escala/models.py:372`.
- **3.** Na BASE, cai `test_resolver_f1a.py:754` pela expectativa incompleta da chamada (`app/ponto/services/fechamento.py:2355`).
- **4.** Na BASE, `_dia_de` levanta `NameError` ao alcançar `app/ponto/services/dia_pago.py:117`. Os mutantes de folga continuam visando a asserção de rubricas em `app/ponto/tests/test_inventario_escala.py:173,346`.
- **5.** Na BASE, o carregamento do teste em `ramo2b_c2u_mutantes.py:44` usa nome inexistente. O novo mutante troca `return None` por `continue` na guarda de `app/folha/porta_export.py:349`. A medição perde o motivo declarado e deve cair em `app/ponto/tests/test_ramo2b_c2u_export.py:32`.

**Conferência estática:** sintaxe AST dos quatro arquivos, preservação dos esperados e `git diff --check` conferidos. Execução dos testes, unicidade efetiva no banco e morte dos mutantes [nao verificado]. [nao verificado]

## 23/12 04:48 · sessao 7eafc2c295c4 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: vermelho | proximo: sessao ajustar os dubles externos, executar RED-CERTO e mutantes, encaminhar ao verificador | onde: app/ponto/tests/test_cadastro_futuro_sem_banco.py:338

LEI-AKITA: origem=portas escritoras, testemunha=travar_entrega e trava_na_ordem, RED=R1-R7, quem-mais-le=censo O-2, juizes novos=0, padrao=escritor unico (`app/docs/GLOSSARIO.md:12`).

### Cura entregue

- Edição avulsa adquire Empresa, Colaborador e reconsulta a entrega. `app/ponto/portas/celula.py:738-784`.
- Troca e permuta adquirem todas as Empresas por PK antes dos Colaboradores e conferem a titularidade relida. `app/ponto/portas/celula.py:930-950,1226-1255`.
- Aceite de folga adquire Empresa antes da primeira trava do plantio. Se a resposta virar aceite de folga durante a aquisição, devolve recusa explícita para reapresentação. `app/chamados/services/validacao.py:763-829`.
- Resolver adquire Empresa também nos atos ordinários que abrem transação. `app/ponto/services/veredito_celula.py:514-532`.

A declaração avulsa de folga e o Resolver de horário já cumpriam a ordem na BASE. `app/ponto/services/declarar_dia.py:208-219`, `app/ponto/services/veredito_celula.py:273-280`.

### Censo O-2

| Chamador | Classificação |
|---|---|
| `app/ponto/views.py:3737` | Edição avulsa, abre transação. |
| `app/escala/folgas.py:578` | Interna ao Plano de Folgas, com travas anteriores em `app/escala/views_plano_folgas.py:115-124,154,214`. |
| `app/ponto/portas/celula.py:972` | Edição interna à troca. |
| `app/ponto/portas/celula.py:899` | Entrada pública da troca. Nenhum chamador produtivo encontrado pelo censo textual. |
| `app/ponto/portas/celula.py:1310` | Troca interna à permuta. |

Chamadas dinâmicas [nao verificado].

### RED-CERTO e controles

Arquivo novo `app/ponto/tests/test_ordem_cadastro_oc1.py`, escrito antes da cura.

| Caso | Linha | Resultado esperado na BASE |
|---|---:|---|
| R1 | 148 | Escreve após resposta velha. |
| R2 | 157 | Colaborador primeiro. |
| R3 | 164 | Faltam as duas Empresas antes dos Colaboradores. |
| R4 | 173 | Mesmo defeito na permuta, preservada a recusa por CNPJ. |
| R5 | 187 | Plantio trava Colaborador primeiro. |
| R6 | 199 | Resolver ordinário trava Colaborador primeiro. |
| R7 | 210 | Aceita empresa alterada durante a espera. |
| K1 | 255 | Verde, edição interna ao Plano. | [nao verificado]
| K3 | 220 | Verde, repetição idempotente. | [nao verificado]
| K4 | 229 | Verde, rollback integral e rabo ausente. | [nao verificado]

Execução dos casos na BASE e na cura [nao verificado]. Concorrência implementada com `TransactionTestCase`, duas conexões, eventos e limite de 15 segundos. `app/ponto/tests/test_ordem_cadastro_oc1.py:108-145`.

K2 preservado no código. A tentativa de execução de c29/c30 encontrou `ModuleNotFoundError: django.db`. Resultado funcional [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:1497-1508`.

### Pendências constatadas

Dois dublês externos falharam por ausência de `get_autocommit`:

- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:338,476` — representar a transação avulsa e suas autoridades de trava.
- `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:22,184` — representar a transação externa do Plano.

Ambos ficaram pendentes conforme o limite de arquivos autorizado.

AST dos quatro arquivos alterados e `git diff --check` passaram. Tetos de consultas, RED funcional, controles verdes e morte dos mutantes [nao verificado].

### Mutantes para execução pela sessão

**M1 — R1, resposta velha.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -737,2 +737,4 @@
     _emp_id = _empresa_do_colab(_cid)
+    if not ato_humano and not apesar_da_lavra:
+        _exp = _competencias_exportadas(_emp_id, colaborador_id=_cid)
     abre_transacao = transaction.get_autocommit()
@@ -756,3 +758,2 @@
         if not ato_humano and not apesar_da_lavra:
-            _exp = _competencias_exportadas(_emp_id, colaborador_id=_cid)
             if any(a <= dia <= z for a, z, _m, _a in _exp):
```

**M2 — R2, R5 e R6, inversão Empresa × Colaborador.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -739,2 +739,3 @@
     with transaction.atomic():
+        PerguntaDisputa.trava_na_ordem(_cid)
         # Plano de Folgas e atos compostos já chegam com as travas (ou escritas) do ato maior.
@@ -743,6 +744,5 @@
             from folha.export import entregas_travadas, travar_entrega
-            if _emp_id is not None and _emp_id not in entregas_travadas() and not colaboradores_travados():
+            if _emp_id is not None and _emp_id not in entregas_travadas():
                 travar_entrega(_emp_id)
         # A mesma ordem da confirmação do Plano. A edição e a conferência do DIFF se serializam por colaborador.
-        PerguntaDisputa.trava_na_ordem(_cid)
         if abre_transacao or ato_humano:
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -765,2 +765,3 @@
     with transaction.atomic(), ExitStack() as escopo_do_plantio:
+        irmas_confirmadas = travar_o_ato_do_plantio(perg.disputa.colaborador_id, [perg])
         # O aceite declara folga dentro deste ato. A Empresa vem antes da trava do plantio.
@@ -773,3 +774,2 @@
         # leem a resposta, o dia e as batidas depois dessa reconferência.
-        irmas_confirmadas = travar_o_ato_do_plantio(perg.disputa.colaborador_id, [perg])
         perg.refresh_from_db()
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -516,2 +516,4 @@
     with transaction.atomic():
+        from chamados.models import PerguntaDisputa as _PD_ordem
+        _PD_ordem.trava_do_colaborador(colaborador.pk)
         if abre_transacao or ato_humano:
@@ -519,3 +521,3 @@
             from folha.export import entregas_travadas, travar_entrega
-            if empresa_id is not None and empresa_id not in entregas_travadas() and not colaboradores_travados():
+            if empresa_id is not None and empresa_id not in entregas_travadas():
                 travar_entrega(empresa_id)
@@ -524,4 +526,2 @@
             from ponto.services.fechamento import _so_a_data, competencia_do_fato, motivo_que_barra_ato_humano
-        from chamados.models import PerguntaDisputa as _PD_ordem
-        _PD_ordem.trava_do_colaborador(colaborador.pk)
         # Uma resposta pode ter sido gravada enquanto o Resolver esperava a trava.
```

**M3 — R3 e R4, Empresas na ordem dos Colaboradores.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -932,3 +932,3 @@
                 empresas = {cid: _empresa_do_colab(cid) for cid in sorted(set(_donos))}
-                for empresa_id in sorted(set(empresas.values()) - {None}):
+                for empresa_id in (e for e in dict.fromkeys(empresas.values()) if e is not None):
                     travar_entrega(empresa_id)
@@ -1228,3 +1228,3 @@
                 empresas = {cid: _empresa_do_colab(cid) for cid in sorted(_donos)}
-                for empresa_id in sorted(set(empresas.values()) - {None}):
+                for empresa_id in (e for e in dict.fromkeys(empresas.values()) if e is not None):
                     travar_entrega(empresa_id)
```

**M4 — R7, retirada da releitura.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -747,10 +747,2 @@
         PerguntaDisputa.trava_na_ordem(_cid)
-        if abre_transacao or ato_humano:
-            from chamados.services.trava_do_colaborador import empresa_relida_na_instancia
-            empresa_relida_na_instancia(colaborador, 'editar_dia')
-            if colaborador.empresa_id != _emp_id:
-                if barrados is not None:
-                    barrados.append({'dias': 1, 'de': dia, 'ate': dia,
-                                     'texto': 'A empresa do colaborador mudou. Recarregue o dia.'})
-                return 'mudou'
         if not ato_humano and not apesar_da_lavra:
```

**M5 — K1, aquisição tardia pela porta interna.**

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -740,6 +740,6 @@
         # Plano de Folgas e atos compostos já chegam com as travas (ou escritas) do ato maior.
-        if abre_transacao or ato_humano:
+        if True:
             from chamados.services.trava_do_colaborador import colaboradores_travados
             from folha.export import entregas_travadas, travar_entrega
-            if _emp_id is not None and _emp_id not in entregas_travadas() and not colaboradores_travados():
+            if _emp_id is not None:
                 travar_entrega(_emp_id)
```

Os cinco patches de mutação foram preparados para a sessão. Morte por asserção [nao verificado].

## 23/12 04:46 · sessao cf389e8ea58b · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: pergunta | onde: CLAUDE.md:263

### 1. Contagem de 22/12

Ordem dos campos conferida em `x_2_sonda.py.txt:183-202`. Contagem dos colabs por identificador distinto, dentro da competência do turno.

| Competência | Deslocadas / colabs | Defeito / colabs | Defeito entregue / colabs | Defeito aberto / colabs | Fonte x_1 |
|---|---:|---:|---:|---:|---|
| 07/2026 | 27 / 22 | 0 / 0 | 0 / 0 | 0 / 0 | :1-14 |
| 08/2026 | 109 / 54 | 14 / 12 | 6 / 6 | 8 / 6 | :15-43 |
| 09/2026 | 52 / 38 | 20 / 17 | 20 / 17 | 0 / 0 | :44-92,94 |
| 10/2026 | 61 / 35 | 15 / 15 | 0 / 0 | 15 / 15 | :93,95-148,150 |
| 11/2026 | 42 / 30 | 19 / 18 | 0 / 0 | 19 / 18 | :149,151-185 |
| 12/2026 | 18 / 10 | 3 / 3 | 0 / 0 | 3 / 3 | :186-202 |
| **Total global** | **309 / 127** | **71 / 54** | **26 / 22** | **45 / 38** | :1-202 |

**71 defeitos**, dos quais 26 entregues e 45 fora de competência entregue. `x_1_deslocadas.txt:1-202`.

### 2. Lista das absolvidas sem resposta

Para todas as perguntas abaixo, dia gravado e dia do turno **[nao verificado]**. A impressão suprimiu as datas individuais. A diferença comprovada é de um dia. `x_2_sonda.py.txt:196,229`.

**Turno hoje aberto — 71 perguntas**

- **08/2026 — entregue não:** 23252/col072, 3533/col110, 6055/col165, 9782/col094, 3686/col134, 5715/col134, 7642/col134, 9189/col127. `x_1_deslocadas.txt:15,23-24`.
- **08/2026 — entregue sim:** 23261/col499, 25262/col634, 35287/col865, 37081/col296, 9192/col344, 10104/col891. `x_1_deslocadas.txt:27-30,43`.
- **09/2026 — entregue sim:** 20900/col649, 21229/col425, 22275/col272, 22514/col747, 22518/col820, 23025/col067, 23344/col888, 25187/col499, 25561/col499, 25567/col820, 25832/col475, 26113/col332, 26178/col612, 26344/col331, 26346/col673, 26717/col331, 32655/col110, 33624/col241, 15980/col072, 16271/col478. `x_1_deslocadas.txt:44-92`.
- **10/2026 — entregue não:** 34753/col165, 36109/col938, 36061/col863, 38296/col396, 38608/col121, 38600/col841, 39002/col347, 39409/col960, 40234/col331, 42053/col340, 42809/col467, 44515/col451, 45740/col599, 55068/col496, 46463/col516. `x_1_deslocadas.txt:95-150`.
- **11/2026 — entregue não:** 49135/col496, 50394/col999, 50668/col976, 51001/col551, 51402/col490, 51404/col888, 51407/col999, 52139/col516, 52434/col876, 53269/col335, 53628/col407, 53376/col416, 53721/col332, 54170/col297, 54345/col1011, 54473/col612, 54449/col879, 57521/col992, 58977/col300. `x_1_deslocadas.txt:151-185`.
- **12/2026 — entregue não:** 64683/col566, 70089/col1052, 73151/col300. `x_1_deslocadas.txt:188,193,198`.

**Turno hoje fechado — zero defeitos.** `x_1_deslocadas.txt:1-202`.

### 3. Lei viva

- **Entregue:** lista textual ao DP. Alteração do gravado exige aval próprio. `app/docs/CORTES.md:719`, `CLAUDE.md:193-203`.
- **Aberta:** pergunta ressuscitada pertence ao ADMIN, que resolve ou cobra caso a caso. Resposta exige instante e texto. `app/docs/CORTES.md:719`, `app/docs/LEIS.md:153`.
- **ENTRADA-DE-OBRA:** agosto, setembro, outubro e novembro atingem 12, 17, 15 e 18 colabs afetados. O limite de menos de 10 não se cumpre. `x_1_deslocadas.txt:15-185`, `CLAUDE.md:263-272`. Dinheiro errado já exportado e minutos afetados [nao verificado].
- O migrador existente exclui órfãs materializadas. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169-170`.

### 4. Recomendação — pergunta

Com 71 defeitos, todos de turno aberto, e quatro competências acima do limiar, qual opção seguir? `x_1_deslocadas.txt:15-202`, `CLAUDE.md:263-272`.

- **A)** Encerrar com lista ao DP das 26 entregues e triagem individual pelo ADMIN das 45 abertas.
- **B)** Manter a obra para tratar as 45 abertas e encaminhar as 26 entregues ao DP. Custo do reparo [nao verificado].

## 23/12 04:45 · sessao 9b11a0d0a329 · - · - · origem=Ronald (tmux)

| Competência do turno | Deslocadas / colabs | Defeito / colabs | Entregues / colabs |
|---|---:|---:|---:|
| 07/2026 | 27 / 22 | 0 / 0 | 0 / 0 |
| 08/2026 | 109 / 54 | 14 / 12 | 6 / 6 |
| 09/2026 | 52 / 38 | 20 / 17 | 20 / 17 |
| 10/2026 | 61 / 35 | 15 / 15 | 0 / 0 |
| 11/2026 | 42 / 30 | 19 / 18 | 0 / 0 |
| 12/2026 | 18 / 10 | 3 / 3 | 0 / 0 |

309 deslocadas, 71 defeitos, 26 entregues e 45 fora. Todos os 71 turnos estão abertos. Fonte: x_1_deslocadas.txt:1–202, x_2_sonda.py.txt:183–201.

Os dias exatos são [nao verificado]. O anexo imprime somente pergunta, colab e destino (x_2_sonda.py.txt:229). A diferença é de um dia para todos os defeitos (x_1_deslocadas.txt:15–202).

## 23/12 04:45 · sessao 0ac0c4e0e717 · - · - · origem=Ronald (tmux)

- **Entregue:** pergunta ressuscitada de dia entregue ou pago fora vai à lista textual do DP. `app/docs/CORTES.md:719`.
- **Aberta:** pergunta ressuscitada pertence ao admin, que resolve ou cobra o colaborador pelo botão. `app/docs/CORTES.md:719`.
- **Entrada:** abaixo de 10 colabs e sem dinheiro errado exportado, lista DP ou cadastro. A saída existente prevalece quando resolve o caso. `CLAUDE.md:263-272`.
- **Passivo:** o migrador exclui expressamente `orfao_14h` materializada. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169-170`. O seletor atual exige materialização nula. `app/chamados/reconciliador.py:798-808`.

Recomendação de perguntar ao Ronald sobre o tratamento do passivo aberto acima do limiar, preservando a lista das entregues. Impacto financeiro [nao verificado].

## 23/12 04:44 · sessao f330c4020e54 · - · - · origem=Ronald (tmux)

71 perguntas com carimbo de absolvição e sem resposta, todas com turno aberto (x_1_deslocadas.txt:15–198).

| Competência | Perguntas | Colabs | Entregues | Colabs entregues |
|---|---:|---:|---:|---:|
| 07/2026 | 0 | 0 | 0 | 0 |
| 08/2026 | 14 | 12 | 6 | 6 |
| 09/2026 | 20 | 17 | 20 | 17 |
| 10/2026 | 15 | 15 | 0 | 0 |
| 11/2026 | 19 | 18 | 0 | 0 |
| 12/2026 | 3 | 3 | 0 | 0 |

Datas individuais gravadas e do turno [nao verificado]. A impressão registra somente o identificador da pergunta, do colab e do destino. Lista completa com referências individuais enviada ao agente principal.

## 23/12 04:43 · sessao 9cf743f5cdf7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão tratar pendências e certificar RED/verde | onde: app/ponto/tests/test_resolver_f1a.py:754

### Entrega e RED esperado

- `app/ponto/tests/test_o140_furo_lavrado.py:82` — sete lavraturas receberam o mapa dos próprios períodos. Asserções preservadas.
- `app/folha/tests/test_porta_do_export.py:503` — mapa dos dois períodos entregue. Asserções preservadas.
- `app/ponto/tests/test_ramo2b_c2u_export.py:31` — exige ausência de medição e motivo declarado. Na BASE, cai a antiga asserção da lista de divergências. Controle positivo em `:43`.
- `app/ponto/tests/test_juiz_unico_eventos.py:651` — corrigida a comparação de chamadas com `lavras_sem_dia=set()`. Única expectativa que exige essa alteração.

Nos dois primeiros arquivos, a BASE levanta `RecusaDeProcedencia` antes das asserções (`app/ponto/services/dia_pago.py:118`, `:185`).

### Mutantes

- Trocar `return None` por `return []` em `app/folha/porta_export.py:349` deve derrubar a asserção do motivo em `test_ramo2b_c2u_export.py:32`.
- Recusar incondicionalmente a medição deve derrubar o controle positivo em `:43`.

### Achados fora da lista

- `app/ponto/tests/test_resolver_f1a.py:754` — expectativa sem `lavras_sem_dia=set()`.
- `app/folha/tests/_inventario_c3_mutantes.py:519` — ambiente isolado carrega `_dia_de` sem sua nova dependência `sem_dia_da_jornada`.
- `app/ponto/tests/ramo2b_c2u_mutantes.py:17`, `:38` — referência ao teste renomeado e mutante superado pela guarda anterior à leitura da chave.

Sintaxe dos quatro arquivos, preservação das asserções dos itens 1 e `git diff --check` conferidos. Execução dos testes e mutantes [nao verificado]. [nao verificado]

## 23/12 04:43 · sessao 8ae76db79e30 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 14 | fila 11 | proximo: pergunta ao Ronald | onde: bin/registro_job.py:428

## 1. MESMA CLASSE? SIM.

O redesenho da a16 resolveu contraexemplos anteriores, mas conservou três classes de reprovação.

| Classe | a11, conforme x_4 | a15b | a16d |
|---|---|---|---|
| Interferência operacional | B4 — “Ordem da trava e rc 75” | B4 — “A espera do registro altera a ocupação de travas reais” | x_1 B3 — “O titular espera a trava local ANTES de fechar o descritor 8”. `bin/sombra.sh:608-624` |
| Cobertura incorreta | B7 — “Cobertura falsa” | B2 — “A identidade da tentativa continua insuficiente para medir cobertura” | x_3 B1 — “Registro dividido entre raízes”. `bin/volta_intermediaria.sh:43-45,112-117` |
| Verdade do registro | B9 — “RC bruto incorreto” | B7 — “A classe do RC bruto incorreto permanece” | x_1 B4 — “KILL depois do fato final pode deixar verde que o cron não recebeu”. `bin/registro_job.py:548-559` |

Os trechos da a11 constam da transcrição em x_4. O laudo original da a11 está [nao verificado].

**O LAÇO disparou novamente pela classe**, independentemente da redução da quantidade de bloqueios em cada laudo. `CLAUDE.md:222-227`, `app/docs/CORTES.md:901-905`.

## 2. TRIAGEM

O PRINCÍPIO manda bloquear regressão criada pela volta, bug provado por porta de produção e entrega contratual obrigatória incompleta. A dúvida bloqueia. `CLAUDE.md:162-170`.

### Bloqueios consolidados

São 18 apontamentos bloqueantes nos três laudos, consolidados em 14 defeitos. Separei a declaração de opções e a propagação de raiz, que x_2 B8 reuniu.

| Nº | Origem | Triagem pelo PRINCÍPIO |
|---|---|---|
| 1 | x_1 B1, x_2 B8 parcialmente, x_3 B1 | **BLOQUEIA.** A raiz do registro acompanha o módulo carregado. Chamadas entre cópias perdem o filho ou o registram em outro acervo. Produtor real na volta de pouso. `bin/registro_job.py:68-75,473-482`, `bin/volta_intermediaria.sh:43-45,115-117` |
| 2 | x_1 B2 | **BLOQUEIA.** O selo C5 disputa o inode global de `/tmp`. Existe caminho de execução pela régua sem o isolamento da bateria de host. Regressão que alcança jobs do cron. `bin/registro_job.py:428-435`, `bin/tests/test_registro_job.sh:1201-1208`, `bin/regua.sh:138-145` |
| 3 | x_1 B3, x_2 B4, x_3 B7 | **BLOQUEIA.** A contenção do registro prolonga a posse operacional da sombra, podendo negar a trava a outro job. `bin/registro_job.py:464-470,491-504,535-580`, `bin/sombra.sh:608-624`, `bin/sombra_trava.sh:26-36` |
| 4 | x_1 B4 | **BLOQUEIA.** O fato final verde antecede a recolha. KILL nessa janela pode produzir registro verde e impedir o `--bloco` do cron. `bin/sombra.sh:608-624`, `bin/registro_job.py:548-559`, `app/config/crons.py:385-387` |
| 5 | x_1 B5, x_2 B10 | **BLOQUEIA.** A reserva durável pode sobreviver à falha da pasta temporária. O recuperador abandona esse titular permanentemente. Recuperação obrigatória incompleta. `bin/registro_job.py:372-374,469-482,526-531` |
| 6 | x_2 B3 | **BLOQUEIA.** O aviso síncrono pode esperar por um pipe cheio depois do orçamento. Viola o prazo obrigatório pelas portas reais. `bin/registro_job.py:33-65,387-401`, `bin/acorda.py:273-283` |
| 7 | x_2 B7 | **BLOQUEIA.** A volta pode declarar decisão e evidência sem execução da etapa. Também permanece decisão anterior durante a preparação de nova tentativa de pista. `bin/volta_intermediaria.sh:79-83,144-162`, `bin/suite.sh:469,696-724` |
| 8 | x_2 B8 parcialmente | **BLOQUEIA.** `--volta-intermediaria` efetivamente muda a execução do selo, mas falta na declaração da bateria. `bin/suite_impacto.py:302-304`, `bin/suite_impacto_host.sh:35-38,75-77` |
| 9 | x_2 B11 | **BLOQUEIA.** Os arquivos auxiliares podem consumir o espaço necessário ao canal original de RC da suite. Regressão de diagnóstico sob ENOSPC. `bin/suite.sh:219-230,977-981,1014-1023` |
| 10 | x_3 B2 | **BLOQUEIA.** A volta em cópia pode produzir log válido que a própria medida classifica como descoberto. `bin/volta_intermediaria.sh:160-162`, `bin/registro_job.py:758-762` |
| 11 | x_3 B3 | **BLOQUEIA.** Existe rastro independente de tentativa perdida que a medida ignora. Produtor real no cron. `app/config/crons.py:385-387`, `bin/sombra_trava.sh:26-32`, `bin/registro_job.py:733-793` |
| 12 | x_3 B4 | **BLOQUEIA.** A medida compartilha um prazo de 1,8 s entre recuperação e varredura integral do acervo. R10 retira esse prazo na prova de volume. Entrega obrigatória sem prova sob crescimento. `bin/registro_job.py:795-838`, `bin/tests/test_registro_job.sh:338-352` |
| 13 | x_3 B5 | **BLOQUEIA.** O parser pode emitir argumento inválido antes da sanitização. O diagnóstico do interpretador também escapa à proteção do módulo. Violação do contrato D2. `bin/registro_job.py:851-854,892-893`, `bin/suite_impacto_host.sh:18-24` |
| 14 | x_3 B6 | **BLOQUEIA.** R22 pode reprovar código correto ao observar o arquivo de RC antes de seu conteúdo. Regressão introduzida no selo que participa da bateria. `bin/tests/test_registro_job.sh:862-884`, `bin/suite_impacto_host.sh:80-94` |

### Fila

Conservo os onze saldos dos verificadores. A materialização dos defeitos condicionais abaixo por produtor de produção está [nao verificado].

| Origem | Saldo |
|---|---|
| x_1 F1 | Colisão de UUID no transporte local. `bin/registro_job.py:464-482` |
| x_1 F2 | Prova permissiva de morte sob falha excepcional de `/proc`. `bin/registro_job.py:128-143` |
| x_1 F3 | Pasta temporária abandonada por KILL. `bin/sombra.sh:591-592`, `bin/registro_job.py:450-459` |
| x_2 F1 | Reutilização do caminho de insumo por outra tentativa. `bin/registro_job.py:738,756-762` |
| x_2 F2 | `comparar` avulso sem instrumentação própria. `bin/simular_folha.sh:139-151` |
| x_2 F3 | Validação permissiva de JSON terminado. `bin/registro_job.py:207-224` |
| x_3 F1 | Reescrita divergente do recibo com mesmo ID. `bin/registro_job.py:744-755` |
| x_3 F2 | Metadados com campos livres. `bin/registro_job.py:233-270` |
| x_3 F3 | Retenção do acervo durável. `bin/retencao_disco.py:385-405` |
| x_3 F4 | Tripwire insuficiente para provar escritor único. `bin/tests/test_registro_job.sh:326-336` |
| x_3 F5 | Protocolo adiado repetido em três scripts. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72` |

### Quanto afeta

A unidade desta fatia é a tentativa de job. A referência histórica é de 393/942 linhas com causa identificada, aproximadamente 41,72%. A ACORDA tem 1.440 chamadas previstas por dia, representando até 2.880 novos arquivos diários do registro. `app/docs/CORTES.md:803`, `app/config/crons.py:346-347`, `bin/registro_job.py:88-100,184-199`.

Quantidade efetivamente registrada, colaboradores afetados, minutos, dinheiro, falhas reais de produção e ganho de consumo da sessão [nao verificado].

## 3. TETO

**SEM TETO ESCRITO PARA A FATIA A.**

- O aval original concede exceção à moratória de ferramenta e fixa três itens de PRONTO. Não fixa número de voltas da fatia a. `app/docs/CORTES.md:803`.
- O contrato x_6 fixa prazo por operação e janela de três dias para medir efeito, sem fixar apetite em voltas. `x_6_contrato.md:28-32`.
- O BACKLOG registra a construção e as dependências da fatia a, sem teto para ela. `app/docs/BACKLOG.md:3017`.
- O teto de **duas voltas de código** pertence expressamente à fatia b. `app/docs/CORTES.md:1332`.

A fatia chegou à **16ª volta na numeração, a16d**, conforme identificação desta leitura. As a8, a9 e a10 tiveram reprovação por teto de selo, e as a11 e a12 tiveram correções de montagem registradas. `app/docs/CORTES.md:908-909`. O total exato de voltas de código, descontadas repetições por infraestrutura e contadas as subdivisões da a16, está [nao verificado].

O item (5) determina literalmente “sem teto escrito, nao abre”. Outra construção depende de apetite explícito. `CLAUDE.md:277-281`.

## 4. O MENOR CORTE

### 4.1. Retirar somente o registro da chamada herdada

Esse corte é insuficiente para eliminar o transporte adiado.

| Bloqueio x_1 | Resultado |
|---|---|
| B1 — filha de outra raiz | Cai o contraexemplo específico. A filha deixa de procurar o titular. `bin/registro_job.py:473-482` |
| B2 — trava global de `/tmp` | Sobra. O próprio titular ainda adquire `_trava_local`. `bin/registro_job.py:462-470` |
| B3 — posse operacional prolongada | Sobra. O titular ainda chama `fecha-adiado` antes de fechar FD 8. `bin/sombra.sh:608-624` |
| B4 — verde antes do KILL | Sobra. Permanecem fato final e recolha posterior. `bin/registro_job.py:501-504,548-559` |
| B5 — titular durável sem pasta | Sobra. A abertura do titular ainda depende da criação do fato local. `bin/registro_job.py:469-482,526-531` |

### 4.2. Retirar todo o registro automático das três portas da sombra

O menor corte que elimina integralmente a classe do transporte adiado é retirar a instrumentação automática de `sombra.sh`, `simular_folha.sh` e `diff_janela_he_total.sh`, junto com o protocolo temporário. As operações originais dessas portas continuam disponíveis. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72`.

Nesse recorte:

- Caem os cinco contraexemplos de x_1, x_2 B4 e B10, x_3 B6 e B7. A raiz divergente da suite continua bloqueando. `bin/registro_job.py:428-593`, `bin/tests/test_registro_job.sh:845-892`, `bin/volta_intermediaria.sh:115-117`.
- Sobram **nove bloqueios consolidados** da tabela, números 1, 6, 7, 8, 9, 10, 11, 12 e 13. Os respectivos caminhos permanecem nas portas e na medida citadas na triagem.

**DESCOBERTO por porta tem uma limitação importante.** A trilha `sombra_espera.jsonl` fornece evidência das aquisições da trava, mas uma chamada herdada retorna antes de escrever essa trilha. A medida pode contar rastros comprovados e declarar nominalmente as portas excluídas. A quantidade exata das chamadas herdadas sem rastro é desconhecida. `bin/sombra_trava.sh:17-32`, `bin/registro_job.py:733-838`.

Inventar uma contagem ou instalar outro escritor durante a posse recriaria o problema que motivou o corte. `CLAUDE.md:179-183`, `app/docs/LEIS.md:59-61`.

### 4.3. Qual contrato perde a entrega

- `x_6_contrato.md:7,9,13` exige toda chamada de sombra, inclusive direta, com identidade própria.
- `x_6_contrato.md:10` exige censo fechado e zero DESCOBERTO.
- `x_7_desenho_a16.md:5` exige registro próprio inclusive das chamadas dentro de ocupação alheia.

O corte precisa alterar essas exigências expressamente.

### 4.4. Quem precisa dessa cobertura?

**Fatia b — a função do leitor dispensa os registros da sombra.** `_prova_censo` verifica wrapper vivo da raiz correta, UID, obra, papel e identidade do processo. Seu substituto precisa dos registros do wrapper para responder a essa mesma pergunta. `bin/hook_stop_fila1.py:867-908`, `app/docs/CORTES.md:1329-1330`.

**Orquestrador — precisa do registro e da fatia b pousada.** O aval manda ler o registro, despachar o próximo passo de cada obra e acordar a sessão quando houver decisão dela. A dependência particular de registros individuais de `--conferir`, `foto`, `par` e `diff` está [nao verificado]. `app/docs/CORTES.md:809-813,1333`.

Há um núcleo ainda menor, composto pelo escritor durável, suas transições, identidade, recuperação, entrada `executa` e a futura gravação do wrapper. Ele permitiria construir a prova de espera da fatia b. Retirar também a instrumentação automática de suite, volta, ACORDA e selos de host sacrificaria uma parcela maior do objetivo original. A suficiência desse núcleo para o orquestrador completo está [nao verificado]. `bin/registro_job.py:273-382,610-730`, `app/docs/CORTES.md:803,809-813`.

## 5. DECISÃO DO LAÇO

**Proposta ao Ronald — R, retirar o registro automático da sombra e limitar a fatia a a uma última volta.** O corte preserva o núcleo aproveitável e elimina a origem da classe de interferência recorrente. `CLAUDE.md:162-183,231-233`.

### Escopo exato, condicionado ao aval

| Arquivo | Sai ou fica |
|---|---|
| `bin/registro_job.py:428-593` | Sai o transporte adiado inteiro, sua trava local, pasta, fatos e recolha. Saem também os respectivos ramos da recuperação e da CLI. `:372-374,845-935` |
| `bin/sombra.sh:571-641` | Sai a instrumentação automática, titular e herdada. |
| `bin/simular_folha.sh:61-115,124-164` | Sai a instrumentação automática de foto, par e comparar. |
| `bin/diff_janela_he_total.sh:18-75,88-103` | Sai a instrumentação automática do diff. |
| `bin/registro_job.py:273-425,610-838` | Ficam escritor único, estados, recuperação comum, `executa` e medida. Corrigem-se aviso, segredo, evidência e cobertura. |
| `bin/suite.sh:38-72,219-238,692-724,977-1023` | Fica o registro da suite, com cura da decisão prematura e do transporte auxiliar. |
| `bin/volta_intermediaria.sh:35-45,79-162` | Fica o registro da volta, com raiz, decisão e evidência corretas. |
| `bin/suite_impacto_host.sh:18-38` | Fica o registro da bateria, com declaração completa e aviso seguro. |
| `bin/acorda.py:250-307` | Fica o registro da passagem e o lançamento direto do Bash. |
| `bin/tests/test_registro_job.sh:61-1283` | Selo das regras conservadas e das exclusões autorizadas. |

### Casos vermelhos e mutantes da última volta

Proposta textual, execução [nao verificado].

| Caso | Cobra | Mutante a derrubar |
|---|---|---|
| R21/R22 substitutivos | Sombra direta, herdada, entre raízes e descendente tardio preservam RC e posse, sem transporte adiado. `bin/tests/test_registro_job.sh:780-892` | Reintroduzir a abertura automática da sombra ou desbloqueio explícito de FD 8. |
| R4/R15/R18 | Pipe de aviso cheio, escritor indisponível e prazo vencido preservam a porta. `bin/tests/test_registro_job.sh:108,601,709` | Restaurar `print(..., flush=True)` bloqueante fora do prazo. |
| R17/C4 | Duas raízes sem variável previamente fornecida, raiz comum explícita e opção `--volta-intermediaria` declarada. `bin/tests/test_registro_job.sh:671,1082` | Retirar a propagação da raiz ou a declaração da opção. |
| R11/R20/R24 | Log inexistente, interrupção anterior à decisão e repetição de pista sem decisão herdada. `bin/tests/test_registro_job.sh:444,768,940` | Antecipar a decisão ou conservar a marca da tentativa anterior. |
| R7/R13 | Falha dos auxiliares da suite preserva o canal original, RC e diagnóstico. `bin/tests/test_registro_job.sh:211,509` | Voltar a escrever auxiliares que disputem o espaço indispensável ao `_RCF`. |
| R16/R10 | Log real da volta coberto e rastros disponíveis da sombra publicados como descobertos por porta. `bin/tests/test_registro_job.sh:616,338` | Restaurar a raiz fixa da evidência ou ignorar `sombra_espera.jsonl`. |
| R10 | Prazo ativo, resultado completo no caso normal e cobertura explicitamente indeterminada se a medição não terminar. `bin/tests/test_registro_job.sh:338-352` | Desativar o prazo ou apresentar resultado parcial como censo completo. |
| R8/R19 | Segredo no argumento inválido e diagnóstico de escritor indisponível. `bin/tests/test_registro_job.sh:309,734` | Restaurar diagnóstico cru do parser ou interpretador. |

R1–R20, R23, R24 e C4 conservam as provas pertinentes ao escopo restante. R7, R11 e R12 perdem exclusivamente a exigência de JSON da sombra. Retiram-se C1–C3 e C5–C7, cujos objetos são o protocolo eliminado. Retiram-se seus mutantes correspondentes e os mutantes M21/M22 da publicação adiada, substituídos pelas provas operacionais acima. `bin/tests/test_registro_job.sh:211-305,444-508,780-892,967-1276`.

**Teto proposto: uma volta de código.** Novo bloqueio ao final dessa volta encerra esta tentativa pela saída simples, conforme `CLAUDE.md:277-281`.

### A decisão exige Ronald

O aval literal obriga a peça cuja retirada proponho:

> “todo job da esteira ganha registro proprio e duravel”

Também exige que todo job lançado depois do pouso tenha registro final e causa, e proíbe mudar o fluxo dos jobs. `app/docs/CORTES.md:803`.

O corte posterior acrescenta a condição de a16c com cura do E1, volta e verificador verdes antes do construtor da b. `app/docs/CORTES.md:1330`.

O PRINCÍPIO e MENOS-E-MAIS justificam reduzir o mecanismo. A ENTRADA-DE-OBRA limita o apetite. Nenhuma dessas regras autoriza alterar unilateralmente o universo literal do aval. `CLAUDE.md:162-183,211-213,277-281`, `app/docs/LEIS.md:62,140`.

**Pergunta ao Ronald — qual corte autoriza?**

- **A — R:** retirar a instrumentação automática da sombra, aceitar seus descobertos e perdas sem rastro, redefinir o universo do PRONTO 1 e medir o PRONTO 2 nesse universo reduzido. Uma única volta para os nove bloqueios restantes. Custo: perde-se a identidade e o veredito individual das chamadas automáticas excluídas; preserva-se o caminho para a fatia b. `app/docs/CORTES.md:803,1329-1333`.
- **B — E:** encerrar a tentativa atual sem pouso, usando os avisos e trilhas existentes para a saída do item (3). Custo: perde-se o novo censo por tentativa e a migração da prova de espera. A fatia b e o orquestrador continuam travados pela ordem vigente. A referência de consumo permanece em 276 turnos e 1,208 ponto de cota, sem ganho posterior medido. `CLAUDE.md:272-274`, `app/docs/CORTES.md:809-813,1333`, `app/docs/BACKLOG.md:3017`.

Recomendo **A**, condicionada ao corte literal do Ronald. A próxima construção fica dependente dessa decisão. `CLAUDE.md:219-235`.

Execução dos REDs e mutantes, equivalência com a BASE, efeito em produção e economia efetiva [nao verificado]. Leitura realizada sem criação, edição ou remoção de arquivos.

## 23/12 04:41 · sessao b285984cbbfd · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: lista | onde: app/chamados/services/disputa_emissao.py:1333

## 1. Nascimentos depois da f21

**Zero perguntas comprovadamente nascidas com dia errado. Quatro candidatas, de três colaboradores, todas na competência 12/2026.** As quatro têm célula de trabalho no dia gravado, permitindo uma cobrança nominal legítima pela regra da seção 6 de `x_1_leitura9.md`. `x_4_nascidas.txt:8,10-12`, `app/chamados/services/disputa_emissao.py:954-987`

| Competência | Erros comprovados | Perguntas candidatas | Colaboradores candidatos |
|---|---:|---:|---:|
| 07/2026 | 0 | 0 | 0 |
| 08/2026 | 0 | 0 | 0 |
| 09/2026 | 0 | 0 | 0 |
| 10/2026 | 0 | 0 | 0 |
| 11/2026 | 0 | 0 | 0 |
| 12/2026 | 0 | 4 | 3 |

Fonte: `x_4_nascidas.txt:2-42`.

A sonda identifica um turno anterior pela coincidência da saída prevista com o dia gravado. Essa coincidência admite outra cobrança legítima. A quantidade real de nascimentos defeituosos permanece [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:109-127`

### Lista das quatro candidatas

| Pergunta | Colaborador | Dia gravado | Dia do turno candidato | Destino no nascimento | Produtor |
|---|---|---|---|---:|---|
| 73899 | col451 | 18/12¹ | 17/12¹ | 46110 | Fábrica ou repasse pela ata [nao verificado] |
| 75256 | col451 | [nao verificado] | Dia gravado − 1 | 46594 | [nao verificado] |
| 75259 | col673 | [nao verificado] | Dia gravado − 1 | 46593 | [nao verificado] |
| 75093 | col369 | [nao verificado] | Dia gravado − 1 | 46554 | [nao verificado] |

Fonte: `x_4_nascidas.txt:8,10-12`. ¹ Datas da leitura anterior, `x_1_leitura9.md`, seção 1, linha 73899. A confirmação dessas datas no nascimento permanece [nao verificado].

A nova sonda imprime a diferença entre os dias, mas omite seus valores absolutos e a origem usada para identificar o turno. `x_2_sonda.py.txt:86-108,176-202`

A pergunta 74709 apresenta diferença zero e turno fechado. Nenhuma das quatro candidatas recebeu o carimbo de absolvição pela célula. `x_4_nascidas.txt:8-12`

## 2. R1 e R3 na árvore atual

**R1 — vermelho pela porta real [nao verificado].**

A fábrica chamada pelo julgamento já retorna sem emitir quando a célula é de folga. Além disso, as entradas pendentes passam individualmente pelo juiz do dia da batida. `app/ponto/services/cartorio.py:1187-1189`, `app/chamados/services/fabrica_da_celula.py:110-113`, `app/chamados/services/disputa_emissao.py:280-303`

Subsiste uma abertura na emissão genérica caso o produtor entregue diretamente 11/12 como dia do fato. A porta aceita a chave MARCO e vincula a célula correspondente. Sua reprodução pelo produtor real de R1 permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:392-398,451-479`, `app/chamados/models.py:3534-3555`

**R3 — vermelho condicional pela porta real.**

O caminho que conserva o risco é:

`criar_disputa_a_partir_de_chamados_orfaos` → `_por_ata` → `_complementar_marcos_faltantes` → `_criar_pergunta_se_couber` → `PerguntaDisputa.abrir`. `app/chamados/services/disputa_emissao.py:1317-1342,978-987,938-948`

Nesse caminho, 18/12 vem da ata. A pergunta nominal de 18/12 é legítima. Se a cobrança efetivamente representar a saída da entrada de 17/12, a chave continua capaz de atravessar a porta como 18/12. O ramo que identifica a batida já consulta T1. `app/chamados/services/disputa_emissao.py:1333-1340,1363-1378`, `app/chamados/services/fio.py:2245-2255`

A execução de R1 e R3, incluindo FK, destino, idempotência e decisão do C6, permanece [nao verificado].

## 3. ENTRADA-DE-OBRA

1. **Já faz?** Parcialmente. A emissão com episódio identificado consulta T1. A emissão por data declarada ainda admite erro de origem. `app/chamados/services/disputa_emissao.py:1363,1394-1409`

2. **Quanto afeta?** Dezembro tem três colaboradores candidatos, abaixo do limite de dez. Os quatro casos pertencem a competência ainda não entregue. Minutos e dinheiro errado já exportado permanecem [nao verificado]. `x_4_nascidas.txt:8,10-12`, `CLAUDE.md:263-269`

3. **Cabe em saída existente?** Sim, lista ao DP para conferir a identidade das quatro cobranças. Confirmado o erro, existe a porta `rechavear_data_evento`, sujeita às guardas de identidade, célula e resolvedora. `CLAUDE.md:270-272`, `app/chamados/services/fio.py:1398-1415,1452-1463`

4. **Depende de juiz em obra viva?** A lista é independente. A causa H trata da supressão de cobrança de turno fechado na virada. Os quatro candidatos têm turno aberto. Existe sobreposição de arquivo registrada entre as obras. `app/chamados/services/disputa_emissao.py:786-814,858-882`, `x_4_nascidas.txt:8,10-12`, `app/docs/RELATO.md:1275`

## 4. Decisão

**Lista ao DP**, com as quatro perguntas da tabela, para conferência do turno efetivamente cobrado. A evidência disponível fica abaixo do limiar da ENTRADA-DE-OBRA e não comprova nova absolvição pela folga. `CLAUDE.md:268-272`, `x_4_nascidas.txt:8,10-12`

Leitura concluída em modo somente leitura.

## 23/12 04:37 · sessao b0cbb84ab0a2 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 5 | proximo: corrigir cobertura, prazo, canal de aviso, ordem de trava e selo | onde: bin/registro_job.py:733

## 6. MEDIDA

As contagens fecham somente sobre os registros legíveis selecionados pela janela:

`verde + CODIGO + AMBIENTE + SUPERADO + SEM CAUSA + sem_final` [nao verificado]

DONO MORTO integra `sem_final` e também DESCOBERTO. Os ilegíveis são contados antes do filtro temporal. Os rastros de uma mesma tentativa podem aparecer várias vezes em DESCOBERTO. Portanto, a soma geral não representa um universo de tentativas distintas. `bin/registro_job.py:795-838`

**B1 — BLOQUEIA — Registro dividido entre raízes.** Na chamada direta da volta com motivo `pouso OBRA`, a volta abre o registro na árvore instalada e executa a suite da candidata. Exporta ID e obra, mas omite `REGISTRO_JOB_RAIZ`. Sem essa variável previamente definida, a suite filha registra na candidata. A medida da árvore instalada perde essa tentativa. `bin/volta_intermediaria.sh:43-45,112-116`, `bin/registro_job.py:68-71,737`

**B2 — BLOQUEIA — Evidência de saída classificada incorretamente.** Uma volta executada numa cópia, com saída absoluta dentro dos próprios `logs/OBRA/` e sem `REGISTRO_JOB_RAIZ`, produz seu `.log` normalmente. O fechamento guarda a referência fixa `bin/volta_intermediaria.sh#decisao`. A medida considera aquela saída descoberta, embora a volta esteja registrada. `bin/volta_intermediaria.sh:143-162`, `bin/registro_job.py:758-762`

**B3 — BLOQUEIA — Perda com rastro independente ignorado.** O cron chama `sombra.sh --refazer`. Se a abertura do registro falhar por contenção da trava local, a operação prossegue e `trancar_sombra` escreve `logs/sombra_espera.jsonl`. A medida ignora essa trilha, apesar de existir um produtor real de tentativas descobertas. `app/config/crons.py:385-386`, `bin/sombra.sh:589-606`, `bin/sombra_trava.sh:26-32`, `bin/registro_job.py:733-793`

**B4 — BLOQUEIA — Medida sem resultado sob crescimento do acervo.** Recuperação, leitura integral dos JSONs, varredura dos logs e cruzamento das trilhas compartilham 1,8 segundo. Ao vencer, a CLI devolve 1 sem publicar medida parcial. O cron da ACORDA gera continuamente registros para esse acervo. R10 desativa precisamente o prazo na prova com 200 tentativas. O volume em que a medida deixa de caber no prazo está [nao verificado]. `bin/registro_job.py:47-65,367-385,795-838,931-935`, `app/config/crons.py:346`, `bin/tests/test_registro_job.sh:338-352`

| Recibo dentro da janela | Classificação |
|---|---|
| Sem `job=` ou vazio | DESCOBERTO |
| ID aberto, ilegível, inexistente ou com evidência de outro caminho | INDETERMINADO |
| ID terminado com evidência do mesmo caminho | Coberto |

`bin/registro_job.py:744-755`

**F1 — FILA — Recibo reescrito com conteúdo divergente.** Um recibo que conserve o ID e o caminho, mas troque `rc=0` por `rc=1`, continua coberto. Também falta conferir o tipo da tentativa associada. R16 prova a reescrita idêntica e o ID de outro caminho. Produtor real dessa reescrita divergente [nao verificado]. `bin/registro_job.py:750-755`, `bin/tests/test_registro_job.sh:616-648`

Os anexos fornecidos não apresentam os recibos reais de hoje necessários para classificá-los individualmente. Quantidades efetivas e incidência dos contraexemplos em produção [nao verificado].

## 7. SEGREDO

**B5 — BLOQUEIA — Diagnóstico anterior à sanitização.** A CLI executa `parse_args()` fora do tratamento que reduz os erros à classe da exceção. Contraexemplo pela entrada de produção `executa`, com `--paralelo=TOKEN-PRIVADO`: o argumento inválido chega ao diagnóstico do parser. As portas também encaminham diretamente ao descritor de aviso o diagnóstico do interpretador quando o módulo está ausente. R18 exige somente que esse aviso tenha conteúdo. `bin/registro_job.py:41-43,851-854,892-893`, `bin/suite_impacto_host.sh:18-24`, `bin/tests/test_registro_job.sh:720-731`

**F2 — FILA — Campos de metadados permissivos.** A árvore pedida entra como caminho relativo, inclusive com componentes livres. O titular adiado guarda o caminho absoluto da trava e o caminho temporário. Esses metadados chegam ao JSON ou fato local por portas reais. A presença efetiva de nome pessoal ou segredo nesses campos está [nao verificado]. `bin/volta_intermediaria.sh:36-44`, `bin/registro_job.py:233-270,450-482`

O comando opaco, no caminho normal de `executa`, vira rótulo fechado e contagem de argumentos. `bin/registro_job.py:610-619`

## 8. CUSTO

| Operação | Acréscimo estrutural |
|---|---|
| Job comum | 2 arquivos persistentes, 3 publicações, 6 `fsync` |
| Titular da sombra | Publicações duráveis e fatos temporários de abertura e fechamento |
| Filho adiado | 2 fatos locais, mais publicação durável na recolha |
| Suite VM | Até 2 arquivos temporários adicionais | [nao verificado]

`bin/registro_job.py:88-100,184-199,273-310,336-342,450-504,559-587`, `bin/colher_rc.py:66-83`, `bin/suite.sh:977-979,1018-1020`

A ACORDA está configurada para uma passagem por minuto. Isso representa até **1.440 jobs e 2.880 arquivos persistentes por dia**, pela ACORDA sozinha. `app/config/crons.py:346-347`

**F3 — FILA — Retenção.** O coletor remove os fatos locais publicados. Os JSONs duráveis e suas travas permanecem. A retenção examinada seleciona arquivos `.log`, deixando esses dois tipos fora. Retenção externa, bytes por dia e tempo efetivo adicional [nao verificado]. `bin/registro_job.py:583-587`, `bin/retencao_disco.py:385-405`

## 9. PÉTREA

O diff apresentado não toca diretamente nenhum dos 12 itens fechados. O selo novo também não contém os nomes pelos quais o juiz reconhece esses itens. `bin/codex_pergunta.sh:345-358`, `bin/tests/test_registro_job.sh:1`

Os três selos restaurados mantêm as seguintes provas na cópia:

| Selo | Prova preservada pela leitura |
|---|---|
| `test_suite_impacto_host_mundo.sh` | Entrega da montagem, RC e SHA da porta candidata. `bin/tests/test_suite_impacto_host_mundo.sh:135-162,651-675` |
| `test_suite_impacto.py` | Seleção da volta e propagação do RC da bateria. `bin/tests/test_suite_impacto.py:668-714` |
| `test_volta_intermediaria_rc.sh` | Precedência do veredito, tradução dos RCs e mutantes do Ruff. `bin/tests/test_volta_intermediaria_rc.sh:115-175` |

Igualdade byte a byte com a main e execução dos três selos nesta recomposição [nao verificado]. A cópia não disponibiliza o histórico Git para comparação independente.

## 10. SELO

O anexo x_5 informa controle verde e mutantes derrubados nas linhagens anteriores. A execução desses resultados no hash desta leitura está [nao verificado]. [nao verificado]

| Caso | Mordida conferida pela leitura |
|---|---|
| R1 | RC bruto e devolvido, inclusive 124 e morte por sinal. `bin/tests/test_registro_job.sh:61` |
| R2 | Exclusividade do ID entre concorrentes. `bin/tests/test_registro_job.sh:76` |
| R3 | Declaração imutável e fechamento divergente. `bin/tests/test_registro_job.sh:86` |
| R4 | Pasta indisponível e flock ocupado. `bin/tests/test_registro_job.sh:108` |
| R5 | Morte comprovada, executor vivo e recuperação pela medida. `bin/tests/test_registro_job.sh:125` |
| R6 | Vínculo parental e ausência de nova tentativa na subporta. `bin/tests/test_registro_job.sh:171` |
| R7 | Ordem, argv, tradução de RC e portas com dublês. `bin/tests/test_registro_job.sh:211` |
| R8 | Segredo sintético no executável e argumento. `bin/tests/test_registro_job.sh:309` |
| R9 | Tripwire textual, insuficiente como prova de escritor único. F4 abaixo. `bin/tests/test_registro_job.sh:326` |
| R10 | Denominador e cobertura. Prazo retirado na prova de volume, B4. `bin/tests/test_registro_job.sh:338` |
| R11 | TERM anterior à decisão. `bin/tests/test_registro_job.sh:444` |
| R12 | Decisão explícita nas saídas verdes. `bin/tests/test_registro_job.sh:456` |
| R13 | Bruto separado do RC final e segunda suite entrando antes da publicação. `bin/tests/test_registro_job.sh:509` |
| R14 | ACORDA com escritor indisponível, com passagem substituída por dublê. `bin/tests/test_registro_job.sh:556` |
| R15 | Ausência de escrita após prazo simulado. `bin/tests/test_registro_job.sh:601` |
| R16 | ID correto, aberto, ilegível, ausente e relance com falha. `bin/tests/test_registro_job.sh:616` |
| R17 | Obra, árvore e cadeia de IDs. A fixture fornece explicitamente a raiz, deixando escapar B1. `bin/tests/test_registro_job.sh:671,694-705` |
| R18 | Igualdade da decisão com escritor ausente e canal separado. `bin/tests/test_registro_job.sh:709` |
| R19 | Exec recusado versus retorno legítimo e causa sem decisão. `bin/tests/test_registro_job.sh:734` |
| R20 | Bruto anterior à tradução e ausência de nascimento. `bin/tests/test_registro_job.sh:768` |
| R21 | Identidades, quantidade de filhos e publicação da sombra. Falta a disputa descrita em B7. `bin/tests/test_registro_job.sh:780` |
| R22 | Descendente com posse retida ou devolvida. Possui corrida, B6. `bin/tests/test_registro_job.sh:845` |
| R23 | Repasse de TERM, INT e HUP mediante marcadores observados. `bin/tests/test_registro_job.sh:897` |
| R24 | Reinício do bruto entre pedidos e conservação dos IDs. `bin/tests/test_registro_job.sh:940` |
| C1 | Abertura tardia após remoção da pasta. `bin/tests/test_registro_job.sh:967` |
| C2 | Filho morto sem fato final. `bin/tests/test_registro_job.sh:1012` |
| C3 | Titular inexistente, pasta alheia e symlink. `bin/tests/test_registro_job.sh:1049` |
| C4 | Variante com três argumentos da volta. `bin/tests/test_registro_job.sh:1082` |
| C5 | Contenção observada dos dois lados e vencimento do prazo. Ainda compartilha a trava global de `/tmp`. `bin/tests/test_registro_job.sh:1093-1209` |
| C6 | Vida incerta preservada. `bin/tests/test_registro_job.sh:1211` |
| C7 | Modo inseguro e UID divergente. `bin/tests/test_registro_job.sh:1242` |

**B6 — BLOQUEIA — R22 pode reprovar código correto.** Na variante `retendo=False`, o filho abre `filho.rc` para escrita depois de já soltar o FD 8. O teste pode observar a existência do arquivo entre a abertura e o `echo`, passar pela condição de espera e encontrar conteúdo vazio na asserção seguinte. C1 utiliza também a condição de conteúdo não vazio. O vermelho desse selo derruba a bateria de host. `bin/tests/test_registro_job.sh:862-884,996-997`, `bin/suite_impacto_host.sh:80-94`

## 12. CLASSES

**B7 — BLOQUEIA — Ordem de trava operacional ainda vulnerável.** `_trava_local` é o flock do próprio `/tmp`. O novo titular conserva essa trava durante reserva e publicação durável. Enquanto isso, outro titular pode estar com a sombra presa e chamar `--conferir`, que precisa da mesma trava local.

Contraexemplo concreto: uma foto já detém a sombra. Outra chamada inicia a reserva de um titular e segura `_trava_local` durante a escrita durável. O `--conferir` da primeira foto espera pela escrita da segunda, prolongando a posse operacional e podendo consumir o prazo de uma terceira chamada. `bin/registro_job.py:428-435,462-482`, `bin/simular_folha.sh:125-128`, `bin/sombra_trava.sh:17-34`

R21 intercepta a aquisição de `_trava` e verifica a posse naquele instante. Seu comentário promete cobrar qualquer publicação durante a posse, mas a prova não cobre essa contenção entre titulares. `bin/tests/test_registro_job.sh:783-787`

C5 também utiliza o inode global de `/tmp`. Duas execuções literais concorrentes podem disputar a trava que C5c deliberadamente conserva até o prazo vencer. A bateria isolada monta seu próprio `/tmp`, mas a entrada avulsa continua sujeita à disputa. `bin/tests/test_registro_job.sh:1197-1209`, `bin/suite_impacto_host.sh:261-263`

**F4 — FILA — Tripwire de segundo escritor insuficiente.** R9 procura a palavra `registro_jobs`. Seu mutante acrescenta um comentário. Um segundo escritor que obtivesse o caminho por `registro_job.pasta()` escaparia dessa busca. Segundo escritor de produção identificado [nao verificado]. `bin/tests/test_registro_job.sh:326-336`, `bin/registro_job.py:74-75`

**F5 — FILA — Derivação paralela.** Sim, o protocolo shell está repetido integralmente nos três scripts. Uma futura correção do fechamento, da pasta adiada ou do descritor 8 precisaria ser replicada. Divergência atual entre essas três implementações [nao verificado]. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72`

O escritor durável permanece centralizado no módulo, que reutiliza a publicação de `colher_rc`. Os demais juízos de cobertura apresentam B1–B4. `bin/registro_job.py:184-199,227-230,733-838`

Há leitores efetivos no código, `recupera` e `medida`. O primeiro efeito real, a cobertura efetiva em produção e o cumprimento do percentual esperado estão [nao verificado]. `bin/registro_job.py:367,795`

## 23/12 04:37 · sessao 2cf77d209859 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED, mutantes, suíte e DIFF 10/11/12 | onde: app/ponto/tests/test_dia_causa_c.py:140

### Cura

- Crédito parcial e DiaPago passam a consumir o mapa publicado pelo motor. `app/ponto/services/credito_parcial.py:72`, `app/ponto/services/dia_pago.py:113`.
- A recusa `sem_dia_da_jornada` preserva o mensal válido e a lavra anterior, utilizando o savepoint existente. A falha técnica mantém o rollback. `app/ponto/services/fechamento.py:1508`, `app/ponto/services/dia_pago.py:380`.
- A sinalização de recusa alcança o evento e a REGEN, preservando a lavra anterior inclusive na passagem pelo retrato. `app/ponto/services/fechamento.py:2370`, `app/ponto/portas/regen_exportada.py:298`.
- Ambas as testemunhas declaram cobertura incompleta. O contador de divergências efetivamente medidas continua sendo cobrado. `app/folha/porta_export.py:108`, `app/folha/porta_export.py:596`, `app/folha/porta_export.py:728`.

**LEI-AKITA** — juízes novos=0, padrão=Single Source of Truth. `app/ponto/services/dia_pago.py:113`.

**Except/fallback novos no diff: 0, esperado no máximo 1.** Reutilizado o bloco de tratamento existente em `app/ponto/services/fechamento.py:1508`.

### RED

Testes escritos antes da cura. A execução Django ficou bloqueada por `ModuleNotFoundError: django.core`, em `app/manage.py:11`.

| Caso | BASE e asserção que deve cair |
|---|---|
| C1 | Líquido 30, esperado 0. `test_dia_causa_c.py:140` |
| C2 | Líquido 0, esperado 30. `test_dia_causa_c.py:145` |
| C3 | Líquido 50, esperado 20. `test_dia_causa_c.py:150` |
| C7 | Líquido 30, esperado 0. `test_dia_causa_c.py:189` [nao verificado] |
| C8 | Líquido 30, esperado 0 na composição A/B. `test_dia_causa_c.py:198` [nao verificado] |
| C12 | Ausência da recusa declarada, cobrada por `assertLogs`, e substituição indevida da lavra anterior. `test_dia_causa_c.py:218` [nao verificado] |
| C13 | Motivo de não medição ausente, cobrado por `assertEqual`. `test_dia_causa_c.py:301` [nao verificado] |

C1–C3 foram observados na execução isolada das funções da BASE e da cura, em memória. A execução integrada permanece [nao verificado].

Controles C4, C5, C6, C9, C14, C15, C16 e C17 escritos em `app/ponto/tests/test_dia_causa_c.py:158`, `:164`, `:177`, `:208`, `:244`, `:253`, `:269`, `:281`. [nao verificado]

### Mutantes para a sessão

| Mutante | Patch | Asserção que deve matar |
|---|---|---|
| M1 | Trocar `_dia_de(p, dia_da_jornada)` por `timezone.localtime(p.entrada).date()` em `credito_parcial.py:79`. | C1/C2, líquido mensal. |
| M2 | Somar `creditos.get(d + timedelta(days=1), 0)` ao crédito de D em `credito_parcial.py:93`. | C2, 30 minutos líquidos. |
| M3 | Acumular o excedente em saldo para o dia seguinte em `credito_parcial.py:91`. | C3, conservação dos 20 minutos. |
| M4 | Trocar `.update(...)` pela atribuição do último mapa em `fechamento.py:441`. | C8, processamento da composição. |
| M5 | Trocar a recusa por `return timezone.localtime(p.entrada).date()` em `dia_pago.py:118`. | C12, recusa e lavra anterior. |
| M6 | Remover o tratamento específico, executando sempre o rollback em `fechamento.py:1510`. | C12, mensal processado. |
| M7 | Substituir a condição da recusa por `True` em `fechamento.py:1510`. | C15, `assertRaises(RuntimeError)`. |
| M8 | Retirar `not recusou_motor` em `fechamento.py:1576`. | C12, `assertNotIn(chave, completas)`. |
| M9 | Retornar `([], None)` ou `[]` na ausência de cobertura em `porta_export.py:109`, `:349`. | C13, contadores de não medição. |

Execução dos nove mutantes pela sessão [nao verificado].

### C-4 e quem mais lê

O motor publica a chave antes de incluir o período. A composição mescla os mapas. Não encontrei produtor atual de período sem chave. `app/ponto/motor_calculo_v2.py:2879`, `:2911`, `:2913`, `:3146`, `app/ponto/services/fechamento.py:441`.

A partição FT exige a chave antes da dobra mensal. A fixture dessa pré-condição está em `app/ponto/tests/test_dia_causa_c.py:292`. Sua execução permanece [nao verificado].

O calculador já consome o mapa e declara ausência de resposta. O retrato lê o gravado e a grade. `app/ponto/calculador/alimentacao.py:399`, `:460`, `app/ponto/services/dia_pago.py:478`.

### Catracas

- Dívida J medida **25 → 23**. `app/ponto/tests/test_contract_no_batida_date.py:406`.
- Censo efetivo A1=6, A2=15, B1=42, B2=163, pareadores=9, derivações=45, ocorrências=95. `app/core/tests/test_medida_turno_do_par.py:38`, `:140`.
- Seis testes estruturais executados em memória com `unittest` passaram, segundo os selos em `app/core/tests/test_medida_turno_do_par.py:523`, `:553` e `app/ponto/tests/test_contract_no_batida_date.py:427`.

### Expectativas invertidas

- `test_o116_lavratura_le_o_dia_do_motor.py:61` — pela C-2, fornecer o mapa é obrigatório.
- `test_o116_lavratura_le_o_dia_do_motor.py:65` — pela L-007/L-085, mapa sem a chave exige recusa declarada.
- Fixtures em `test_dia_pago_soma.py:235`, `:262`, `:280` receberam a identidade publicada. [nao verificado]

### Dublês pendentes fora da lista autorizada

- `app/ponto/tests/test_o140_furo_lavrado.py:81`, `:97`, `:107`, `:157`, `:160`, `:171`, `:175` — fornecer mapa aos períodos sintéticos.
- `app/folha/tests/test_porta_do_export.py:502` — fornecer mapa aos dois períodos.
- `app/ponto/tests/test_ramo2b_c2u_export.py:22` — expectativa civil desmentida pela C-5. Deve exigir cobertura incompleta.
- `app/ponto/tests/test_juiz_unico_eventos.py:653` — atualizar a expectativa da chamada com a saída `lavras_sem_dia`.

### Pendências

Suíte Django, RED integrados, mutantes, contagem efetiva de consultas e DIFF das competências 10, 11 e 12 [nao verificado]. [nao verificado]

A construção está na cópia indicada, aguardando a sessão de certificação. Nenhum commit realizado. [nao verificado]

## 23/12 04:36 · sessao 0e26a87d7f69 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir contenção, prazo, verdade e declaração do registro | onde: bin/registro_job.py:535

## 1. Os dez bloqueios anteriores

| Nº | Resultado da leitura |
|---|---|
| 1 | **FECHADO pelo corte E2.** A medida conta somente `LANCADO`, uma linha por disparo. O registro dos lançadores ficou para a fatia b. `bin/acorda.py:244-248`, `bin/registro_job.py:779-781`. |
| 2 | **FECHADO para recibos identificados.** O vínculo exige ID, registro terminado e evidência correspondente. Existe ressalva F1 para insumos reutilizados. `bin/registro_job.py:736-758`. |
| 3 | **BLOQUEIA B3.** O arquivo de perdas saiu. O limite temporal continua vulnerável pelo canal de aviso. `bin/registro_job.py:33-65,387-401`. |
| 4 | **BLOQUEIA B4.** A suite retirou a publicação durável de dentro da vez. A sombra ainda pode prolongar sua posse esperando operações duráveis do registro. `bin/suite.sh:219-238,1018-1023`, `bin/registro_job.py:464-470,492,535`. |
| 5 | **FECHADO pelo corte E2.** O titular recebe diretamente o argv do Bash. O intermediário Python do disparo saiu. `bin/acorda.py:196-213`. |
| 6 | **FECHADO para a regressão anterior.** Descritor ausente ou fechado leva os avisos a `/dev/null`. A volta continua julgando a saída combinada da bateria. `bin/suite_impacto_host.sh:18-25`, `bin/volta_intermediaria.sh:47-60`. |
| 7 | **BLOQUEIA B7.** O bruto da tradução do host e a reinicialização do bruto da pista foram corrigidos. Permanecem decisões publicadas prematuramente. `bin/volta_intermediaria.sh:50,66,149-162`, `bin/suite.sh:724,787-788`. |
| 8 | **BLOQUEIA B8.** A suite passou a transmitir obra e árvore observada. Existem caminhos reais com declaração incompleta e registros distribuídos entre raízes. `bin/suite.sh:54-72`, `bin/suite_impacto_host.sh:35-38`, `bin/volta_intermediaria.sh:115-117`. |
| 9 | **FECHADO no texto.** O leitor de montagem voltou a exigir saída, RC e SHA da porta. R18 deixou de exigir a linha adicional do executor anterior. `bin/tests/test_suite_impacto_host_mundo.sh:135-154`, `bin/tests/test_registro_job.sh:709-731`. Igualdade byte a byte com a base [nao verificado]. |
| 10 | **BLOQUEIA B10.** `medida` voltou a recuperar órfãos, mas a recuperação de adiados abandona titulares sem pasta temporária. `bin/registro_job.py:526-531,795-797`. |

### Contraexemplos restantes

**B3 — BLOQUEIA — Aviso pode ultrapassar o prazo.**

Execute uma porta com descritor de aviso válido, ligado a um pipe cheio cujo leitor esteja temporariamente parado, e com a pasta do registro indisponível. `_aviso` executa `print(..., flush=True)` depois de sair do orçamento de abertura. O shell espera a conclusão do Python antes de prosseguir. O mesmo caminho existe nas seis portas Bash e na ACORDA. `bin/registro_job.py:33-44,387-401,931-934`, `bin/suite.sh:42-60`, `bin/acorda.py:274-283`.

**B4 — BLOQUEIA — A trava local transmite a contenção durável à posse da sombra.**

Um titular novo pode adquirir `_trava_local` e executar reserva e publicação durável enquanto outro titular ainda ocupa a sombra. Este último, ao fechar seu fato local, espera a mesma trava antes de fechar o FD 8. Uma terceira operação que já espera a sombra pode receber recusa por timeout quando, na base, teria recebido a posse. `bin/registro_job.py:464-470,492`, `bin/sombra.sh:608-623`, `bin/sombra_trava.sh:26-36`.

A mesma classe alcança foto, par e diff. A recolha também mantém `_trava_local` enquanto espera a trava durável do registro e publica os fatos. `bin/simular_folha.sh:98-115`, `bin/diff_janela_he_total.sh:55-72`, `bin/registro_job.py:535-580`.

**B7 — BLOQUEIA — AMBIENTE publicado com decisão e evidência inexistentes.** [nao verificado]

Chame a volta com um `OUT` sob `logs/OBRA/ausente/out`, cuja pasta intermediária inexista. A abertura do registro pode funcionar. O redirecionamento do grupo para `OUT.log` falha antes de executar ruff ou suite. O RC permanece 71 por inicialização. O instrumento escolhe `decisao=suite`, `causa=AMBIENTE` e aponta para o log inexistente. `_referencia` aceita sua sintaxe sem conferir a existência da evidência. `bin/volta_intermediaria.sh:79-83,144-162`, `bin/registro_job.py:239-251,313-326`.

Permanece também uma janela de classificação por decisão anterior na repetição da pista, examinada no item 5.

**B8 — BLOQUEIA — Declaração incompleta e raiz do filho divergente.**

- A chamada real de impacto entrega `--volta-intermediaria` à bateria. A opção altera os argumentos do selo de censo, mas a bateria declara somente a árvore e o nome da porta. `bin/suite_impacto.py:302-304`, `bin/suite_impacto_host.sh:36-37,75-77`.
- Na volta de pouso direta, sem `REGISTRO_JOB_RAIZ`, a suite é executada pelo `bin/` da candidata. A volta exporta o ID e a obra, mas omite a raiz do registro. O filho grava na candidata e a medida da raiz do pai procura somente seu próprio acervo. `bin/volta_intermediaria.sh:45,115-117`, `bin/registro_job.py:68-75,798-805`.
- R17 fornece explicitamente a raiz comum pela fixture. Esse caso não exercita a abertura entre duas raízes sem a variável. `bin/tests/test_registro_job.sh:205,671-708`.

**B10 — BLOQUEIA — Titular órfão fica aberto permanentemente quando perde a pasta local.**

Contraexemplo de ENOSPC em `/tmp`, com o registro durável disponível. `abre_adiado` consegue reservar e publicar `rodando`, mas falha ao criar o fato local. A porta tolera a falha e tenta remover a pasta vazia. Depois da morte do dono, toda recuperação retorna ao encontrar a pasta ausente, antes de verificar sua identidade ou a devolução da posse. `bin/registro_job.py:467-481,526-531`, `bin/sombra.sh:589-598`.

A cura C1–C7 permite a abertura tardia e recupera o filho morto cujo fato ainda existe. Essa variante continua fora da recuperação. `bin/registro_job.py:438-447,472-481,566-569`, `bin/tests/test_registro_job.sh:967,1012,1137,1211,1242`.

**B11 — BLOQUEIA — Os arquivos auxiliares da suite podem mudar sua saída sob ENOSPC.** [nao verificado]

A suite cria os irmãos `.bruto` e `.arvore` mesmo quando a abertura do registro falhou. Em um `TMPDIR` com espaço para apenas uma escrita adicional, esses arquivos podem consumir o espaço que permitiria à base gravar `_RCF`. A versão modificada passa pelo diagnóstico de falha da escrita e pelo aviso de fallback. O RC pode ser recuperado pelo `wait`, mas a saída mudou. `bin/suite.sh:219-230,978-980,1014-1023`.

### Fila

- **F1 — FILA.** `insumos` reúne caminhos de todas as tentativas. Um `lanca.sh` preparado novamente no mesmo caminho, sem recibo, pode ser dispensado por declaração antiga. Produtor efetivo desse relance [nao verificado]. `bin/registro_job.py:738,756-762`.
- **F2 — FILA.** `simular_folha.sh comparar` direto executa o container sem abertura própria. A modalidade herdada abre registro. A chamada avulsa pela sessão fora de `executa` [nao verificado]. `bin/simular_folha.sh:15-17,139-151`.
- **F3 — FILA.** `_le` aceita JSON terminado sem validar coerência entre RC, veredito e decisão. Produtor normal de JSON inconsistente por essa validação permissiva [nao verificado]. `bin/registro_job.py:207-224`.

## 2. Não muda o job

| Porta | Conferência estática |
|---|---|
| Suite | Mantém imagem, trava, argv Docker, tradução 3→1 e repasse dos três sinais. A reexecução normal com FD 9 evita outro registro. Reprovada por B11. `bin/suite.sh:76-84,225-238,944-1023`, `bin/trava_teste.sh:328-339`. |
| Volta | Mantém ordem ruff → testes, tradução do host e decisão composta. Conserva o RC inicial 71 se o log não abrir. `bin/volta_intermediaria.sh:47-69,79-146,162`. |
| ACORDA | Mantém GO, Bash e leitor do RC. Acrescenta abertura antes da passagem e retira o ID do ambiente do disparo, conforme E2. `bin/acorda.py:196-213,239-248,274-297`. |
| Sombra | Mantém os comandos e retornos normais, inclusive `--com-a-sombra`. Reprovada por B4. `bin/sombra.sh:643-706`. |
| Simular folha | Mantém fotos, conferências, comparação e RC composto do par. Reprovada por B4. `bin/simular_folha.sh:118-166`. |
| Diff janela | Mantém Docker, filtro, `pipefail` e guarda de cobertura. Acrescenta captura do bruto no ERR. Reprovada por B4. `bin/diff_janela_he_total.sh:12,75-103`. |
| Selos de host | Mantém a bateria, os tetos e RC 1 para bwrap ausente. `bin/suite_impacto_host.sh:42-77,337,469-486`. |

**Situações solicitadas**

- **Pasta sem escrita ou disco cheio.** As falhas de publicação são toleradas nos chamadores. Permanecem B3, B10 e B11. `bin/registro_job.py:184-200,387-401,418-425`, `bin/suite.sh:70-72`.
- **Trava do registro presa.** Existe alarme de 1,8 s. A contenção da sombra continua alcançando uma trava operacional por B4. `bin/registro_job.py:47-65,93-100,492,535`.
- **Python ausente.** As invocações adicionais das portas Bash toleram a falha do instrumento. A ACORDA já depende de Python. `bin/suite.sh:59-60`, `bin/volta_intermediaria.sh:43-44`, `bin/sombra.sh:587-604`, `app/config/crons.py:346`.
- **RC 75.** A suite mantém o retorno da espera. A volta mantém `VOLTA_SEM_VEZ` e RC 75. `bin/trava_teste.sh:173-175`, `bin/suite.sh:1014-1023`, `bin/volta_intermediaria.sh:132-134`.
- **Ambiente.** `CODEX_OBRA` permanece intacta. Há acréscimo das variáveis de registro e transporte dos fatos. Os comandos arbitrários de `--na-vez` e `--com-a-sombra` recebem essas variáveis. `bin/suite.sh:61-62,955`, `bin/sombra.sh:605,668`.

Equivalência integral da saída e dos sinais TERM e INT sob ENOSPC real, contenção concorrente e falha de Python [nao verificado].

## 5. Verdade

### Verde, CODIGO e AMBIENTE [nao verificado]

A API e a CLI exigem uma decisão para causas classificadas. Zero sem decisão vira `SEM CAUSA`, com `rc_job=null`. `bin/registro_job.py:313-326,403-408,916-926`.

A guarda confere a presença da palavra da decisão. A correspondência dessa palavra com a conclusão final depende de cada produtor. Além de B7, existem duas janelas relevantes.

- A suite marca `infra-pista` na primeira recusa, podendo iniciar a estimativa da segunda pista antes de limpar essa marca. TERM durante uma estimativa que termina com sucesso pode entregar zero ao EXIT com a decisão anterior ainda presente. `bin/suite.sh:469,696-706,724`, `bin/registro_job.py:403-408`.
- Foto e diff marcam sua decisão antes da gravação do carimbo e do encerramento da porta. Uma interrupção nesse intervalo encontra uma decisão já declarada. `bin/simular_folha.sh:134-137`, `bin/diff_janela_he_total.sh:100-103`.

A reprodução dessas duas janelas de TERM nesta cópia [nao verificado]. B7 já possui contraexemplo independente de sinal.

### RC bruto

- Suite VM captura o RC antes da tradução 3→1. `bin/suite.sh:225-233`.
- Volta somente-host conserva o RC anterior à tradução para 71. `bin/volta_intermediaria.sh:49-60,66-69`.
- Pista limpa o bruto a cada pedido e lê o RC do recibo identificado. `bin/suite.sh:723-724,787-788`.
- `executa` distingue falha comprovada de exec e retorno legítimo 126/127. Morte por sinal sem prova de nascimento deixa bruto nulo. `bin/registro_job.py:596-607,719-726`.
- Sombra `--rodar` pode registrar verde com bruto diferente de zero porque o RC final da porta continua sendo o do `echo`. É comportamento preservado da base fornecida. `bin/sombra.sh:697-706`.

### Vida e recuperação

| Situação | Estado resultante |
|---|---|
| Dono morto, executor local vivo | Aberto, contado como DONO MORTO. |
| PID reciclado | Identidade anterior considerada morta pela divergência de starttime. |
| Máquina reiniciada | Identidades anteriores consideradas mortas pela divergência de boot. |
| Dono, executor e grupo locais comprovadamente mortos | Terminado, SEM CAUSA, RC final nulo. |
| Executor externo ou identidade incerta | Permanece aberto. |
| Reserva órfã comprovadamente não nascida | Recuperável como SEM CAUSA. |

`bin/registro_job.py:128-177,354-382,812-824`.

Na sombra adiada, a recolha exige devolução da posse, conserva filhos vivos ou incertos e termina os filhos comprovadamente mortos sem fato final com ambos os RCs nulos. Se faltar a pasta local, permanece o bloqueio B10, inclusive após reinício. `bin/registro_job.py:526-587`.

**Veredito:** os caminhos examinados ainda contêm seis classes bloqueantes. A execução dos selos nesta cópia, a incidência dos contraexemplos em produção e o efeito real do registro estão [nao verificado].

## 23/12 04:33 · sessao fe3b1ec2a397 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir a trava local, a devolucao da sombra e a recuperacao dos fatos adiados | onde: bin/registro_job.py:428

## 4. TRAVAS DO REGISTRO

**Sem inversão entre as travas internas examinadas.**

- Dois processos disputando o mesmo id são serializados pelo flock de inode estável. O link exclusivo recusa a segunda reserva. `bin/registro_job.py:93-100,184-199,273-292`.
- A relação pai-filho comum guarda o id do pai sem adquirir sua trava. `bin/registro_job.py:260-270`.
- Titular e recuperador operam sobre o mesmo JSON sob a trava do id. O recuperador relê o estado antes de publicar. `bin/registro_job.py:336-351,367-382`.
- A publicação confere a versão anterior e substitui atomicamente o arquivo. `bin/colher_rc.py:54-83`.

**FILA 1 — Colisão de id no transporte local.** A abertura herdada gera um UUID e usa `os.replace` para publicar o fato inicial. Se duas filhas receberem o mesmo UUID, a segunda sobrescreve a primeira. O contraexemplo depende de colisão não observada ou UUID forçado. `bin/registro_job.py:450-482`.

## 11. CURA DO E1

### (a) Abertura tardia e remoção

A exclusão funciona entre operações concluídas dentro do prazo, na mesma raiz.

| Intercalação | Resultado |
|---|---|
| Titular recolhido antes da abertura | A filha consulta o titular durável e recria a pasta. `bin/registro_job.py:473-482` |
| Duas filhas tardias | As aberturas são serializadas pela trava local. `bin/registro_job.py:464-482` |
| Recuperador entre as duas | Recolhe a primeira e, se remover a pasta, a segunda pode recriá-la. `bin/registro_job.py:535-587` |
| Titular morto por KILL, posse devolvida e pasta existente | Recupera o titular com RCs nulos quando falta fato final e preserva os fatos das filhas. `bin/registro_job.py:546-584` |

**BLOQUEIA 1 — A cura perde a chamada herdada de outra raiz.**

Contraexemplo pela porta de produção `A/bin/sombra.sh --com-a-sombra ensaio -- bash B/bin/sombra.sh --conferir`, com duas cópias e `REGISTRO_JOB_RAIZ` ausente.

O titular exporta a pasta e seu id. A filha carrega o módulo de B, procura o titular em `B/logs/registro_jobs` e falha antes de aproveitar a pasta compartilhada. A conferência segue sem registro. `bin/sombra.sh:571,586-595,663-668`, `bin/registro_job.py:68-75,473-482`.

### (b) Alcance da trava local

**BLOQUEIA 2 — O selo pode provocar perda de registro de job real.**

O flock incide sobre o próprio inode de `/tmp`. Todas as raízes e usuários com acesso ao mesmo inode disputam essa trava. `bin/registro_job.py:428-435`.

Há dois executores de bateria com alcances diferentes:

- `suite_impacto_host.sh` monta um `/tmp` privado mediante bwrap. Nessa bateria, C5 disputa o inode do descartável. `bin/suite_impacto_host.sh:261-263,476-482`.
- `regua.sh` chama diretamente os selos de host, inclusive o novo. Existe também um chamador dessa régua no integrador. `bin/regua.sh:138-145`, `app/core/integrador_lote.py:367-375`.

**Contraexemplo concreto:** C5c prende `/tmp`. Uma chamada real do cron inicia sua abertura antes de o processo filho do C5 iniciar seu próprio prazo. O prazo da chamada real vence primeiro. Seu `_JOB_ID` fica vazio, e o cron executa `--refazer` sem registro. `bin/tests/test_registro_job.sh:1201-1208`, `bin/registro_job.py:47-65,462-464`, `bin/sombra.sh:589-606`, `app/config/crons.py:385-387`.

O mesmo conflito no fechamento pode eliminar o RC final observado pelo titular. `bin/sombra.sh:608-624`, `bin/registro_job.py:491-504,548-559`.

C5c mantém a trava no processo do teste durante toda a chamada da porta. O limite de 1,8 s pertence ao módulo filho. A espera da porta no teste tem teto de 10 s. `bin/tests/test_registro_job.sh:416-432,1201-1208`.

Sobre os demais concorrentes:

- Régua, trava da suite e vigia usam arquivos próprios em `/tmp`, que possuem inodes distintos do diretório. `bin/regua.sh:16`, `bin/trava_teste.sh:21`, `bin/vigia_arvore.sh:39`.
- Uso efetivo desse mesmo flock por systemd-tmpfiles, outros selos ou outros usuários da máquina [nao verificado].
- A trava é consultiva. A exclusão demonstrada vale entre participantes do protocolo. O comportamento da limpeza externa de `/tmp` está [nao verificado].

### (c) Ordem das travas

**A ordem interna está correta.**

| Caminho | Ordem |
|---|---|
| Abertura titular | Local → id, na reserva e na partida. `bin/registro_job.py:464-471` |
| Abertura e fechamento herdados | Local. `bin/registro_job.py:464-482,491-504` |
| Recolha | Local → id titular → id filho. `bin/registro_job.py:535,571` |
| Recuperação comum | Id isolado. `bin/registro_job.py:367-382` |

A recolha pode segurar a trava local enquanto espera a trava de um id, bloqueando operações de todas as demais raízes. O prazo nominal dessas operações é de 1,8 s. `bin/registro_job.py:47-65,535,571,590-593`.

Existe ainda a ordem **trava operacional da sombra → trava local**, decisiva para o bloqueio 3 abaixo. `bin/sombra.sh:614-620`.

### (d) Morte comprovada e imutabilidade

O coletor termina a filha sem fato final somente quando `vida(dono) == 'morto'`. Vida incerta conserva o fato aberto. `bin/registro_job.py:563-584`.

O titular já terminado permanece intacto, inclusive seu `adiados_abertos`. `bin/registro_job.py:548-560`.

**FILA 2 — Prova de morte permissiva em uma falha de `/proc`.** O `FileNotFoundError` também pode vir da leitura do boot. O tratamento retorna `morto` caso `/proc/self/stat` exista, mesmo sem estabelecer a ausência do PID. Produtor dessa condição na máquina [nao verificado]. `bin/registro_job.py:103-104,128-143`.

## 3. SOMBRA

**BLOQUEIA 3 — Confirmado o ponto levantado. O titular espera a trava local ANTES de fechar o descritor 8.**

A sequência efetiva é:

1. Executar `fecha-adiado` sincronicamente.
2. Esperar `_trava_local`, inclusive se outro job ou selo a ocupa.
3. Fechar o FD 8.
4. Executar `recolhe`.

A ordem aparece nas três portas. `bin/sombra.sh:608-624`, `bin/simular_folha.sh:98-115`, `bin/diff_janela_he_total.sh:55-72`.

A primeira espera pode consumir os 1,8 s nominais do módulo com a posse operacional ainda presa. A recolha pode consumir outro prazo depois da devolução. Teto de parede incluindo inicialização do Python e operações do sistema [nao verificado]. `bin/registro_job.py:47-65,491-492,590-593`.

**Contraexemplo:** B já espera a sombra. A termina sua operação quando falta um segundo para vencer a espera de B. C5 ou outra raiz prende `/tmp`. A espera pelo registro antes de devolver o FD 8 faz B receber a negativa da trava. A BASE encerrava a porta sem essa espera de fechamento introduzida pelo registro. `bin/sombra_trava.sh:18,26-35`, `bin/sombra.sh:608-624`, `x_1_diff.patch`, trecho de `bin/sombra.sh`.

O cron também passa por essa sequência em `--refazer` e `--bloco`. Uma negativa no primeiro impede a execução do segundo pelo `&&`. `app/config/crons.py:385-387`, `bin/sombra.sh:630,645,658`.

### Posse dos descendentes

- Descendente que conserva o FD 8 continua segurando a posse após o fechamento do descritor do titular.
- Chamada herdada deixa seu descritor ser fechado na saída normal.
- Descendente que fecha explicitamente o FD 8 mantém o comportamento anterior da marca herdada.

Esses caminhos usam fechamento de descritor, sem desbloqueio explícito do flock compartilhado. `bin/sombra_trava.sh:22-38`, `bin/sombra.sh:619-624`, `bin/tests/test_registro_job.sh:862-892`.

O comportamento efetivo de TERM em cada instante do novo EXIT está [nao verificado].

**BLOQUEIA 4 — KILL depois do fato final pode deixar verde que o cron não recebeu.** [nao verificado]

Contraexemplo: `--refazer` termina seu trabalho com zero, grava o fato final verde, fecha o FD 8 e recebe KILL enquanto aguarda a recolha. O processo da porta termina por sinal. O recuperador possui um fato local terminado e publica `rc_job=0`, embora o cron tenha recebido morte do processo e não execute `--bloco`. `bin/sombra.sh:608-624,704-706`, `bin/registro_job.py:501-504,548-559`, `app/config/crons.py:386`.

### Recuperação e limpeza

A repetição da recolha preserva os fatos já publicados. O destino existente é conferido, a conclusão divergente é recusada e o arquivo local terminado só é removido após a publicação. `bin/registro_job.py:571-587`.

**BLOQUEIA 5 — Registro durável pode ficar permanentemente aberto sem pasta.**

Contraexemplo pela abertura normal do cron:

1. `reserva` e `rodando` publicam o titular durável.
2. A escrita do fato local falha por ENOSPC ou pelo vencimento do prazo restante.
3. A CLI devolve erro e a porta remove a pasta vazia.
4. Depois da morte do titular, o recuperador encontra o registro durável, mas retorna imediatamente porque a pasta não existe.

O caminho genérico de recuperação é ignorado para registros com `adiado`. O titular fica sem conclusão recuperável por esse mecanismo. `bin/registro_job.py:372-374,469-482,526-531,933-935`, `bin/sombra.sh:591-598`.

**FILA 3 — A pasta temporária não tem remoção garantida.**

KILL entre `mktemp` e a criação da reserva pode deixar uma pasta sem referência durável. KILL durante `_fato_local` pode deixar um temporário sem extensão `.json`, impedindo o `rmdir` mesmo após a publicação dos fatos conhecidos. `bin/sombra.sh:591-592`, `bin/registro_job.py:450-459,585-587`. Crescimento efetivo e limpeza externa [nao verificado].

**Conclusão:** C1 e C2 cobrem os exemplos originais da cura. C5 demonstra a exclusão local, mas não cobre o prejuízo produzido pela imposição dessa trava a jobs reais concorrentes. `bin/tests/test_registro_job.sh:967-1046,1137-1208`.

Execução na cópia de medida, incidência em produção e comportamento efetivo de systemd-tmpfiles [nao verificado].

## 23/12 04:29 · sessao d771f8b1591a · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus verificador | onde: bin/tests/test_censo_antes_da_vaga.sh:270

LEI-AKITA: origem=certificado:270, testemunha=Git e recibos:277, RED=caso_copia:574, quem-mais-le=decidir:345 e pai:1000, juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11).

- **Cura:** recibos localizados na principal pelo diretório comum do Git. Entradas conferidas na candidata. (`bin/tests/test_censo_antes_da_vaga.sh:277`, `:352`)
- **BASE:** R1 devolveu vazio; R6 aceitou indevidamente o SHA. R2–R5 verdes. (`:574–606`)
- **Mutante 1:** restaura `raiz/logs`; morto pelas asserções de R1 e R6. (`:807`)
- **Mutante 2:** retira `entradas_iguais`; morto por R2 e R3. (`:809`)
- `_testa_prova_entrada` executado com `falhas=0`, rc 3 esperado. Incluídos controles de symlink, Git separado e repositório nu. (`:593–606`, `:994`)

Bateria de host, selo integral e tempo ≤ 200 s [nao verificado].

## 23/12 04:24 · sessao 29b6a33eb48c · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: devolver H ao chat pelo teto de uma volta | onde: app/chamados/services/disputa_emissao.py:820

## 1. Regra antes do teste [nao verificado]

R = regularizável pela guarda H. V = retirado da fábrica por turno fechado na virada. A referência é a jornada julgada, a identidade do fato cobrado e a existência de furo. `app/docs/LEIS.md:76,119,122,138,151,155`.

| Caso | Resposta pela regra | Conferência da asserção |
|---|---|---|
| H1 | V — jornada fechada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:114` |
| H2 | V — 468 min pertencem a D. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:108,118` |
| H3 | R — entrada sem saída. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:123` |
| H4 | R — saída sem entrada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:128` |
| H5 | R — novo turno independente. | Confere, inclusive sem carimbo. `app/chamados/tests/test_guard_cross_meianoite.py:134,139` |
| H6 | R — terceira marca continua aberta. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:143` |
| H7 | R — identidade ambígua, com furo existente. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:147` |
| H8 | V para o fechado, R para o aberto. | Confere com carimbos atuais. `app/chamados/tests/test_guard_cross_meianoite.py:151-152` |
| H9 | V — fonte legada única e fechada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:157-158` |
| H10 | R — saída órfã concorrente ou fonte ambígua. | Confere nos dois arranjos testados. `app/chamados/tests/test_guard_cross_meianoite.py:160-176` |
| H11 | V — jornada de 20/12, competência 12. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:185-186` |
| H12 | R — turno do novo vínculo aberto. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:196-198` |
| H13 | R — identidade desconhecida exige julgamento pelas demais autoridades. | Confere para carimbo inexistente. `app/chamados/tests/test_guard_cross_meianoite.py:200-204` |
| H14 | R — intervalo atravessado, saída final ausente. | Confere. `app/chamados/tests/test_cross_meianoite_nucleo.py:31-38` |
| H15 | R — guarda H inaplicável ao turno comercial. | Confere. `app/chamados/tests/test_cross_meianoite_nucleo.py:48-54` |
| H16 | Preservar encerramento, nunca bateu e marco nomeado pela ata. | Confere, condicionado ao relógio. `app/chamados/tests/test_guard_cross_meianoite.py:206-221` |
| H17 | R acima de 26h, V no limite, pelo contrato herdado. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:223-233` |

## 2. BLOQUEIA 1 — carimbo mutável usado como identidade do fato

O emissor guarda o instante da entrada no chamado. A regularização externa pode posteriormente corrigir o timestamp da **mesma PK de batida**. A guarda nova passa a exigir igualdade textual com o timestamp atual. `app/ponto/management/commands/processar_alertas_turno.py:338-352`; `app/chamados/services/regularizacao_ext.py:147-162`; `app/chamados/services/disputa_emissao.py:820-823`.

Contraprova pela regra:

- Entrada D 19:00, chamado emitido com esse carimbo, correção da entrada para D 19:05 e saída D+1 07:00. A jornada continua fechada, mas a fábrica devolve R. A BASE devolvia V pela virada física. `app/chamados/services/regularizacao_ext.py:157`; `app/chamados/services/disputa_emissao.py:816-824`.
- A mesma classe alcança H8 quando dois turnos coexistem e a entrada do fechado foi corrigida. O chamado do fechado perde o reconhecimento individual que a cura promete. `app/chamados/tests/test_guard_cross_meianoite.py:149-152`; `app/chamados/services/disputa_emissao.py:820`.
- O reconciliador reavalia a premissa após a batida. O fechamento pode ser recusado quando o dia continua furado e aquele chamado é a cobrança sobrevivente. Portanto existe caminho de produção que mantém o chamado vivo após o fato novo. `app/ponto/signals.py:245-257`; `app/chamados/models.py:812-857`.

Há também um problema na renovação da cobrança. O escritor `abrir` procura o chamado pela data e pode devolver o existente ou reabri-lo, conservando o contexto anterior. Um carimbo do primeiro turno pode sobreviver à cobrança posterior do mesmo dia. `app/ponto/management/commands/processar_alertas_turno.py:335-352`; `app/chamados/models.py:1005-1024,1093-1125`.

**Produtores reais:** cron de turno aberto, regularização externa e porta de reabertura. O efeito na elegibilidade é demonstrável pelo código. Pergunta efetivamente reemitida e quantidade de pessoas atingidas [nao verificado].

### Retratação, reapresentação e mudança do dia

A retratação exclui a entrada do universo apurável. A restauração da mesma marca preserva seu timestamp e pode recuperar o casamento. Uma correção de horário pode rompê-lo definitivamente. `app/ponto/turnos.py:2997-3030`; `app/ponto/registro_batida.py:392-422`.

`dia_do_fato` prioriza a célula vinculada e o contexto declarado. Uma nova geometria pode atribuir a marca a outro dia, mas a guarda exige também `t.data_turno == dref`, salvo a exceção de saída legada. A célula anteriormente vinculada permanece como primeira referência do chamado. `app/chamados/juizes.py:90-141`; `app/chamados/services/vinculos.py:93-104`; `app/chamados/services/disputa_emissao.py:822`.

H13 testa um carimbo artificialmente desconhecido. Falta o percurso de uma identidade anteriormente válida alterada por ato de produção. `app/chamados/tests/test_guard_cross_meianoite.py:200-204`.

## 3. FILA 1 — fuso dos carimbos

Os três escritores atuais identificados usam timestamps de batidas carregadas do banco. Um usa `str`, os demais `isoformat`. A configuração estabelece `USE_TZ=True`. `app/ponto/management/commands/processar_alertas_turno.py:76-80,350`; `app/ponto/management/commands/processar_alertas_avancados.py:59-66,136`; `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:89-105,128`; `app/config/settings/base.py:94-96`.

`chave_do_turno` troca `T` por espaço e corta aos 19 caracteres. Assim, `19:00:00-03:00` e `22:00:00+00:00`, representações do mesmo instante, produzem chaves diferentes. Um chamado antigo em hora local perderia o casamento com o próprio turno fechado. `app/chamados/juizes.py:2457-2464`; `app/chamados/services/disputa_emissao.py:820`.

Produtor histórico que gravasse esse formato local e presença dele no acervo [nao verificado]. A fixture força UTC, portanto não exerce essa possibilidade. `app/chamados/tests/test_guard_cross_meianoite.py:31`.

## 4. Chamado sem carimbo e aberto concorrente

A proteção H7 é conservadora conforme a L-088. Ela pode manter vivo o chamado do primeiro turno enquanto o segundo continua aberto. `app/docs/LEIS.md:122`; `app/chamados/services/disputa_emissao.py:805-808`.

Há testemunha da classe na própria triagem, com o caso histórico de dois turnos do mesmo dia. A saída que fecha um deles deixa de encerrar o chamado enquanto existe outro aberto. O encerramento posterior cabe ao reconciliador acionado pela batida ou pelo evento da célula. `app/ponto/services/triagem_batida.py:562-583`; `app/ponto/signals.py:245-254`; `app/chamados/reconciliador.py:1848-1877`.

A execução periódica de `reconciliar_chamados` está configurada como vigia por `--alarme`. `app/config/crons.py:430`.

Caso atual de cobrança indevida conservada especificamente pela mudança H [nao verificado].

## 5. FILA 2 — exceção legada possui uma brecha

A unicidade de `fontes_legadas` pode ser contornada pelo primeiro ramo do `or` da linha 822. Considere:

- S órfã fisicamente em D+1, atribuída pelo juiz a D.
- Outro turno fechado, julgado em D+1, com saída em D+2.
- Chamado legado `saida_sem_entrada` referindo-se ao dia físico D+1.

A saída órfã escapa da guarda da linha 806 porque seu dia julgado é D. O segundo turno satisfaz `t.data_turno == dref` e absolve a cobrança. `app/chamados/services/disputa_emissao.py:806-823`.

O juiz efetivamente admite saída órfã atribuída à véspera. A triagem possui produtor real dessa ocorrência, e a migração histórica reconhece perguntas gravadas no dia físico da saída. `app/ponto/turnos.py:302-325`; `app/ponto/services/triagem_batida.py:739-757`; `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:17-23,95-109`.

A migração documenta o acervo de perguntas. Um chamado legado de categoria `saida_sem_entrada` com essa combinação precisa de testemunha própria [nao verificado].

H10 testa a órfã cujo dia julgado coincide com `dref` e duas fontes fechadas atribuídas à véspera. Falta a combinação acima. `app/chamados/tests/test_guard_cross_meianoite.py:160-176`.

## 6. FILA 3 — custo do repasse

**Uma carga por avaliação da guarda. Duas avaliações por chamado admitido nos dois passes.** `app/chamados/services/disputa_emissao.py:803-808,1200-1202,1227-1229`.

Cada avaliação pode carregar:

- Histórico apurável de batidas. `app/ponto/turnos.py:3172-3182`.
- Células e vínculos, com consulta adicional para geradoras faltantes. `app/ponto/turnos.py:3205-3243`; `app/escala/alimentacao.py:54-82,150-162`.

O admin e os alertas também filtram antes de chamar o repasse. Isso pode acrescentar uma terceira avaliação. `app/chamados/services/acoes_disputa.py:249-252`; `app/ponto/management/commands/processar_alertas_turno.py:375-385`.

A duplicação entre passes já existia na BASE. H17 confirma uma carga por avaliação isolada. `app/chamados/tests/test_guard_cross_meianoite.py:228-230`.

Custo total medido e eventual aumento de consultas [nao verificado].

## 7. FILA 4 — alcance das provas

As três asserções antigas da guarda foram preservadas. As do núcleo receberam a nova assinatura, mantendo seus valores esperados. `app/chamados/tests/test_guard_cross_meianoite.py:49-67`; `app/chamados/tests/test_cross_meianoite_nucleo.py:31-54`.

O `bulk_create` tem consequência relevante para a certificação. Ele omite os efeitos de nascimento, junção com célula, recomputação, relavra e reconciliação acionados pelas portas normais. `app/chamados/tests/test_guard_cross_meianoite.py:28-48,80-91`; `app/chamados/models.py:1051-1079`; `app/chamados/signals.py:203-249`; `app/ponto/signals.py:45-51,167-179,245-257`.

O teste H16 depende de 20/11/2026 já estar no passado. A fábrica consulta o relógio real para a precedência dos marcos nomeados. O teste deve congelar esse instante. `app/chamados/tests/test_guard_cross_meianoite.py:15,206-221`; `app/chamados/services/disputa_emissao.py:845-852`.

O anexo X5 informa:

- Controle com 175 testes verdes. [nao verificado]
- RED com nove falhas de asserção e quatro erros de assinatura.
- Oito mutantes mortos por asserção.
- Suíte de 21.518 testes, zero vermelhos. [nao verificado]

`x_5_provas.txt:2-14`, dado fornecido. Reexecução nesta cópia [nao verificado].

Os mutantes cobrem os predicados principais. Permanecem descobertos carimbo corrigido, mudança posterior do dia julgado, fuso legado, ambiguidade descrita na fila 2 e efeitos completos do repasse. `app/chamados/tests/test_guard_cross_meianoite.py:130-233`.

## 8. FILA 5 — consumidores, lote e proteção do gravado

Os consumidores observam efeitos concretos da elegibilidade modificada:

- Modal e fio alteram a contagem e o desenlace da cobrança. `app/chamados/views.py:927-929`; `app/chamados/services/fio.py:759-761,832`.
- Admin, alertas e detector podem iniciar repasse. `app/chamados/services/acoes_disputa.py:249-252`; `app/ponto/management/commands/processar_alertas_turno.py:382-385`; `app/ponto/management/commands/detectar_ausencias.py:815-830`.
- O reparo em massa admite chamados que passem a `fabrica_nao_rodou`, caso satisfaçam ata, cobertura e deduplicação. O `--apply` executa o repasse por colaborador. `app/chamados/services/pergunta_no_app.py:186-206,284-303`; `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:20-32`.

A proteção explícita de competência entregue no segundo passe está condicionada ao ramo de `marco_sem_par_do_chamado`. Os caminhos ordinários admitem nascimento de perguntas, conforme a L-113. `app/chamados/services/disputa_emissao.py:1230-1245,1593-1598`; `app/docs/LEIS.md:160-161`.

**Há efeito indireto que merece prova.** O repasse pode fechar automaticamente uma disputa, acionando o receiver que retoma regularizações externas confirmadas. Estas podem corrigir batidas e disparar recálculo por evento. `app/chamados/services/disputa_emissao.py:1456-1466`; `app/chamados/signals.py:132-156`; `app/chamados/services/regularizacao_ext.py:147-162,214-230`; `app/ponto/registro_batida.py:381-388`.

Produtor real do efeito: regularização externa pendente retomada pelo fechamento da disputa. Alcance novo desta cadeia por H, proteção integral do gravado exportado e DIFF financeiro [nao verificado]. H11 verifica apenas a competência escolhida e o retorno da guarda. `app/chamados/tests/test_guard_cross_meianoite.py:178-186`.

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza T1 para a geometria e C12 para elegibilidade. `app/chamados/services/disputa_emissao.py:802-824,897-903` |
| Derivação paralela | Resta projeção civil na seleção da fonte legada, com a brecha da fila 2. `app/chamados/services/disputa_emissao.py:812-822` |
| Relógio | Fila 4, H16. `app/chamados/tests/test_guard_cross_meianoite.py:206-221` |
| Selo sem mordida | Os mutantes fornecidos mordem os predicados registrados. A catraca estrutural confere ocorrência, enquanto a classificação P depende da correção semântica. `app/ponto/tests/test_contract_no_batida_date.py:142,173,429-435` |
| Fallback | Exceção civil legada sob a ressalva da fila 2. `app/chamados/services/disputa_emissao.py:822` |
| Except que engula | O `except` de data inválida permanece herdado. `app/chamados/services/disputa_emissao.py:793-796` |
| Campo com dois significados | O legado admite dia físico e dia julgado no contexto de cobrança. `app/chamados/juizes.py:113-126`; `app/chamados/services/disputa_emissao.py:809-814` |
| Identidade do turno, jga6 | H6 e H8 verdes para carimbos atuais. BLOQUEIA 1 para a identidade alterada após emissão. `app/chamados/tests/test_guard_cross_meianoite.py:141-152,200-204` |

## 10. Frota e escopo

O diff fornecido alcança a guarda H e quatro arquivos de teste. O registro passa de dois J para um P, com B1 de duas para uma ocorrência. `app/chamados/services/disputa_emissao.py:786-824,888-891`; `app/ponto/tests/test_contract_no_batida_date.py:173`; `app/core/tests/test_medida_turno_do_par.py:267`.

A verificação independente dos hashes da cópia e da BASE ficou indisponível porque a cópia não contém metadados Git [nao verificado].

**X6 não foi fornecido.** Quantidade de chamados, colaboradores, competências, perguntas e minutos efetivamente alterados na frota [nao verificado].

A causa H fica bloqueada pela identidade mutável usada na decisão de cobrança. O retorno ao chat respeita o limite de uma volta do aval fornecido. `app/chamados/services/disputa_emissao.py:820`; `app/chamados/services/regularizacao_ext.py:157-162`.

Revisão entregue em texto, somente leitura.

_6649 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
